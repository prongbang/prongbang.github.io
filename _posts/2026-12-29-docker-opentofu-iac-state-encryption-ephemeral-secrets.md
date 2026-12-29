---
layout: post
title: "[Docker] ออกแบบ Infrastructure as Code ยุคใหม่ด้วย OpenTofu: State Encryption, Ephemeral Secrets, Early Evaluation และ Native S3 Locking"
short_description: "เจาะลึกสถาปัตยกรรม Infrastructure as Code ด้วย OpenTofu (v1.10–v1.12): เข้ารหัส State/Plan ฝั่ง Client ด้วย AWS KMS และ OpenBao, เก็บความลับเฉพาะใน Memory ด้วย Ephemeral & Write-Only (*_wo), ทำ Multi-Environment DRY ด้วย Early Evaluation, ล็อก State บน S3 ด้วย use_lockfile โดยไม่ต้องมี DynamoDB, แทนที่ count hack ด้วย lifecycle.enabled และเขียน Unit Test ผ่าน mock_provider"
date: 2026-12-29 09:45:00 +0700
categories: [docker]
tags: [docker, iac, opentofu, terraform, security, architecture, devops]
cover_image: /assets/images/docker/3.png
author: "Devไปวันๆ"
---

เวลาออกแบบระบบ Infrastructure as Code (IaC) ในระดับ Production ปัญหาที่ทีม Platform และ DevOps เจอซ้ำ ๆ มักไม่ใช่เรื่องการเขียน Resource ให้รันติด แต่เป็นเรื่อง **ความปลอดภัยของ State File**, **ความซ้ำซ้อนของไฟล์ Config ข้าม Environment (`dev` / `staging` / `prod`)**, และ **ความยุ่งยากของการดูแล Lock Table แยก** ในอดีตหลายทีมต้องพึ่ง Wrapper อย่าง Terragrunt หรือเขียนสคริปต์ Bash มาคอย Generate ไฟล์ `backend.tf` เพื่อแก้ข้อจำกัดของ HCL แบบดั้งเดิม แถมยังต้องยอมรับความเสี่ยงที่รหัสผ่าน Database หรือ API Token ไปนอนเป็น Plaintext อยู่ใน `.tfstate`

**OpenTofu** (โปรเจกต์ Open-Source ภายใต้ Linux Foundation / CNCF, MPL-2.0 License) ตั้งแต่เวอร์ชัน **1.7 ถึง 1.11+** ได้แก้ปัญหาเชิงโครงสร้างเหล่านี้ระดับ Core Engine โดยตรง ทั้ง **Client-Side State & Plan Encryption**, **Early Evaluation**, **Native S3 State Locking (`use_lockfile`)**, **Ephemeral Resources & Write-Only Attributes (`*_wo`)**, และ **`lifecycle.enabled`** ที่ทำให้โมดูลสะอาด ปลอดภัย และดูแลระยะยาวได้ง่ายขึ้นมากโดยไม่ต้องพึ่ง Wrapper ภายนอกเกินจำเป็น

Repository: [github.com/opentofu/opentofu](https://github.com/opentofu/opentofu) | Docs: [opentofu.org/docs](https://opentofu.org/docs/) | State Encryption: [opentofu.org/docs/language/state/encryption](https://opentofu.org/docs/language/state/encryption/)

---

## 1. ทำไม Plaintext State ถึงเป็นจุดอ่อนใหญ่ที่สุดของ IaC

ความเข้าใจผิดที่พบบ่อยที่สุดในการใช้ IaC ตระกูล HCL คือการคิดว่าใส่ `sensitive = true` บน Variable หรือ Output แล้วความลับจะปลอดภัย ความจริงคือ `sensitive = true` **ซ่อนค่าเฉพาะบนหน้าจอ CLI เท่านั้น** แต่ค่าจริงทั้งหมดยังคงถูกเขียนลงใน:

1. **State File (`.tfstate`)**: เก็บ Attribute ของ Resource เกือบทุกตัวแบบ Plaintext (เช่น `password` ของ RDS, Private Key ของ TLS, Access Token)
2. **Plan File (`.tfplan`)**: เมื่อรัน `tofu plan -out=tfplan` ใน CI แล้วอัปโหลดเป็น Pipeline Artifact ไฟล์นี้มีทั้งค่า Input และ Snapshot ที่อาจหลุดออกนอกระบบได้
3. **Server-Side Encryption ไม่พอสำหรับ Zero-Trust**: การเปิด S3 SSE-S3 หรือ SSE-KMS ช่วยป้องกันระดับดิสก์บน Cloud แต่ใครก็ตามหรือ Role ใดก็ตามที่มีสิทธิ์ `s3:GetObject` (เช่น CI Runner ทั่วไป หรือ Backup Job) ยังอ่านเนื้อหา Plaintext ใน State ได้ทันที

ทางแก้ที่แท้จริงต้องใช้แนวคิด **Defense in Depth** สองชั้นร่วมกันใน OpenTofu:
- **ชั้นที่ 1 (Ephemeral + Write-Only)**: ความลับที่สร้างหรือดึงมาใช้ชั่วคราวให้อยู่ **เฉพาะใน RAM** และไม่ถูกบันทึกลง State/Plan เลย
- **ชั้นที่ 2 (Client-Side Encryption)**: ข้อมูล State ที่จำเป็นต้องคงอยู่ ให้เข้ารหัสด้วย AES-GCM จากฝั่ง OpenTofu Engine ก่อนส่งขึ้น Remote Backend

---

## 2. ภาพรวมฟีเจอร์สถาปัตยกรรมของ OpenTofu (v1.8 – v1.12)

ตารางนี้สรุปความสามารถหลักที่เปลี่ยนวิธีออกแบบ IaC ของทีม Platform ในยุคปัจจุบัน:

| มิติการออกแบบ | รูปแบบ HCL ดั้งเดิม | OpenTofu (`v1.10` – `v1.12`) |
| --- | --- | --- |
| **State & Plan Security** | เก็บ Plaintext ใน `.tfstate` / `.tfplan` อาศัย S3 SSE อย่างเดียว | **Client-Side `encryption {}`** (AES-GCM ผ่าน `aws_kms`, `openbao`, `pbkdf2`) เข้ารหัสทั้ง State และ Plan ก่อนแตะ Storage |
| **Transient Secrets** | `random_password` และ `password` ถูกเขียนลง State | **`ephemeral` blocks + `*_wo` (Write-Only, v1.11+)** เก็บความลับเฉพาะใน Memory ระหว่าง Apply |
| **Multi-Env DRY** | `backend` และ `module.source` ห้ามใช้ `var.*` / `local.*` ต้องใช้ Wrapper | **Early Evaluation (v1.8+)** ใช้ `var.*` และ `local.*` ใน `backend`, `encryption` และ `module` ได้ตรง ๆ |
| **S3 State Locking** | ต้องสร้างและดูแล DynamoDB Table แยกต่างหาก | **`use_lockfile = true` (v1.10+)** ใช้ S3 Conditional Writes สร้างไฟล์ `.tflock` โดยไม่ต้องมี DynamoDB |
| **Conditional Resource** | ใช้ `count = var.enabled ? 1 : 0` แล้วต้องอ้างอิง `[0]` | **`lifecycle { enabled = var.flag }` (v1.11+)** ไม่ต้องใส่ `[0]` และ Migrate จาก `count` ได้โดยไม่พัง State |
| **Distribution & Test** | ดึงจาก Git/Registry แบบเดิม และมักข้าม Unit Test | รองรับ **OCI Registry (`oci://`, v1.10+)** และ **`tofu test` + `mock_provider`** รันออฟไลน์ใน CI ได้ |

---

## 3. Layer 1: Client-Side State & Plan Encryption และ Key Rotation

ใน OpenTofu บล็อก `encryption {}` ทำงานเป็น 3 ส่วนต่อกันชัดเจน:
1. **`key_provider`**: แหล่งที่มาของ Key (เช่น `aws_kms`, `openbao`, `gcp_kms`, `azure_vault`, `pbkdf2` หรือ `external`)
2. **`method`**: อัลกอริทึมเข้ารหัส (แนะนำ `aes_gcm`)
3. **Target (`state` และ `plan`)**: กำหนดว่าใช้ Method ใด และตั้ง `enforced = true` เพื่อบังคับไม่ให้อ่าน State/Plan ที่ไม่เข้ารหัส

### ตัวอย่าง A: เข้ารหัสด้วย AWS KMS พร้อม `fallback` สำหรับ Migrate จาก State เดิม

หากทีมมี `.tfstate` เดิมที่ยังไม่เข้ารหัสอยู่บน S3 ห้ามเปิด `enforced = true` ทันที เพราะ OpenTofu จะถอดรหัสไฟล์เดิมไม่ได้ วิธีมาตรฐานคือใช้ **`fallback {}`** ชั่วคราวใน `state` block:

{% highlight hcl %}
variable "kms_key_arn" {
  type        = string
  description = "AWS KMS key ARN for client-side state & plan encryption"
}

terraform {
  encryption {
    key_provider "aws_kms" "primary" {
      kms_key_id = var.kms_key_arn
      region     = var.aws_region
      key_spec   = "AES_256"
    }

    method "aes_gcm" "primary" {
      keys = key_provider.aws_kms.primary
    }

    # ใช้ชั่วคราวเฉพาะตอน Migrate จาก State เดิมที่ยังไม่เข้ารหัส
    method "unencrypted" "legacy" {}

    state {
      method   = method.aes_gcm.primary
      enforced = false

      fallback {
        method = method.unencrypted.legacy
      }
    }

    plan {
      method   = method.aes_gcm.primary
      enforced = true
    }
  }
}
{% endhighlight %}

ขั้นตอนการ Migrate แบบ Zero-Downtime คือ:
1. รัน `tofu apply` (หรือ `tofu refresh`) หนึ่งครั้ง — OpenTofu จะอ่าน State เดิมด้วย `method.unencrypted.legacy` แล้วเขียนทับกลับไปเป็นไฟล์ที่เข้ารหัสด้วย `aws_kms` + `aes_gcm`
2. ลบ `method "unencrypted" "legacy"` และบล็อก `fallback {}` ออก แล้วเปลี่ยน `enforced = true` เพื่อบังคับให้ทุกการรันหลังจากนี้ต้องเข้ารหัสเสมอ (ใช้รูปแบบเดียวกันนี้ตอน Key Rotation ได้เช่นกัน โดยเปลี่ยน `fallback` เป็น Key เก่าแทน)

### ตัวอย่าง B: ใช้ OpenBao Transit Engine (Self-Hosted / Multi-Cloud)

สำหรับองค์กรที่ไม่ต้องการผูก Key Management กับ Cloud เจ้าใดเจ้าหนึ่ง OpenTofu รองรับ **`openbao`** Key Provider โดยคุยกับ Transit Secrets Engine ของ OpenBao (Fork Open-Source ของ Vault) เพื่อ Generate/Unwrap Data Key:

{% highlight hcl %}
variable "openbao_address" {
  type    = string
  default = "https://bao.internal:8200"
}

variable "openbao_token" {
  type      = string
  sensitive = true
}

terraform {
  encryption {
    key_provider "openbao" "transit" {
      key_name            = "opentofu-prod-state"
      address             = var.openbao_address
      token               = var.openbao_token
      transit_engine_path = "/transit"
      key_length          = 32
    }

    method "aes_gcm" "default" {
      keys = key_provider.openbao.transit
    }

    state {
      method   = method.aes_gcm.default
      enforced = true
    }

    plan {
      method   = method.aes_gcm.default
      enforced = true
    }
  }
}
{% endhighlight %}

---

## 4. Layer 2: Ephemeral Resources, Write-Only (`*_wo`) และ `lifecycle.enabled`

ตั้งแต่ **OpenTofu v1.11** เป็นต้นมา เราสามารถแยกความลับออกจาก State ได้อย่างเด็ดขาดด้วย 2 กลไกใหม่ที่ทำงานร่วมกัน:

1. **`ephemeral` Block**: สร้างหรือดึงข้อมูลชั่วคราวระหว่าง Plan/Apply แล้ว **ลบทิ้งจาก Memory ทันทีหลังจบงาน** หากเผลอนำค่า Ephemeral ไปใส่ใน Attribute ปกติหรือ Root Output ตัว OpenTofu จะ Error ทันทีก่อนรันจริง
2. **Write-Only Attributes (`*_wo`)**: Attribute พิเศษฝั่ง Provider (เช่น AWS Provider `v5.88+`) ที่รับค่าเข้าไปสร้าง Resource บน Cloud แต่ **ไม่เขียนค่ากลับลง State** (เมื่ออ่าน State จะเห็นเป็น `null`) และใช้คู่กับ `*_wo_version` เพื่อคุมรอบการ Rotate รหัสผ่าน

นอกจากนี้ OpenTofu v1.11 ยังเพิ่ม **`lifecycle { enabled = ... }`** เพื่อแทนที่ท่า `count = var.enable ? 1 : 0` ที่ทำให้โค้ดอ่านยากและต้องคอยอ้างอิง Resource ด้วย Index `[0]`

มาดูตัวอย่างโมดูล `modules/service_db/main.tf` ที่รวมทั้ง Ephemeral Password, Write-Only RDS + Secrets Manager และ `lifecycle.enabled` สำหรับ Read Replica:

{% highlight hcl %}
variable "env" {
  type = string
}

variable "enable_read_replica" {
  type    = bool
  default = false
}

variable "secret_rotation_version" {
  type    = number
  default = 1
}

# 1. สร้างรหัสผ่านใน Memory เท่านั้น ไม่ลง State และ Plan
ephemeral "aws_secretsmanager_random_password" "db_pass" {
  password_length    = 32
  exclude_characters = "/@\" "
}

resource "aws_secretsmanager_secret" "db" {
  name = "${var.env}/orders/db-credentials"
}

# 2. บันทึกลง Secrets Manager ผ่าน secret_string_wo (ไม่เก็บค่าลง State)
resource "aws_secretsmanager_secret_version" "db" {
  secret_id = aws_secretsmanager_secret.db.id
  secret_string_wo = jsonencode({
    username = "orders_app"
    password = ephemeral.aws_secretsmanager_random_password.db_pass.random_password
  })
  secret_string_wo_version = var.secret_rotation_version
}

# 3. สร้าง RDS Primary ด้วย password_wo (รหัสผ่านไม่แตะ .tfstate)
resource "aws_db_instance" "primary" {
  identifier          = "orders-${var.env}-pg"
  engine              = "postgres"
  engine_version      = "17.4"
  instance_class      = var.env == "prod" ? "db.r7g.large" : "db.t4g.small"
  allocated_storage   = 50
  username            = "orders_app"
  password_wo         = ephemeral.aws_secretsmanager_random_password.db_pass.random_password
  password_wo_version = var.secret_rotation_version
  skip_final_snapshot = var.env != "prod"
}

# 4. Read Replica ใช้ lifecycle.enabled แทน count = ... ? 1 : 0
resource "aws_db_instance" "replica" {
  identifier          = "orders-${var.env}-pg-replica"
  replicate_source_db = aws_db_instance.primary.identifier
  instance_class      = "db.r7g.large"
  skip_final_snapshot = true

  lifecycle {
    enabled = var.enable_read_replica
  }
}

output "primary_endpoint" {
  value = aws_db_instance.primary.endpoint
}

# เมื่อ enable_read_replica = false ตัว aws_db_instance.replica จะเป็น null
output "replica_endpoint" {
  value = aws_db_instance.replica != null ? aws_db_instance.replica.endpoint : null
}
{% endhighlight %}

> **จุดสำคัญเรื่องการ Rotate ความลับ:** เพราะ OpenTofu ไม่เก็บ `password_wo` ไว้ใน State จึงตรวจ Diff ของรหัสผ่านไม่ได้โดยตรง เมื่อถึงรอบเปลี่ยนรหัสผ่าน ให้ขยับค่า `secret_rotation_version` (เช่นจาก `1` เป็น `2`) เพื่อให้ OpenTofu สั่ง Generate รหัสใหม่และอัปเดตทั้ง Secrets Manager และ RDS พร้อมกัน

---

## 5. Layer 3: Multi-Environment DRY ด้วย Early Evaluation และ Native S3 Locking

ในงาน Multi-Environment (`dev` / `staging` / `prod`) เราไม่ควรใช้ Terraform Workspace ปะปนกันโดยไม่แยก State Key หรือไม่ควร Copy ไฟล์ `backend.tf` ซ้ำหลายโฟลเดอร์ OpenTofu แก้ปัญหานี้ด้วย 2 ฟีเจอร์คู่กัน:

1. **Early Evaluation (v1.8+)**: อนุญาตให้ใช้ `var.*` และ `local.*` ใน `backend`, `encryption` และ `module.source`/`version` โดย Resolve ค่าตั้งแต่ขั้นตอน `tofu init`
2. **Native S3 State Locking (`use_lockfile = true`, v1.10+)**: ใช้ S3 Conditional Writes (`If-None-Match`) สร้างไฟล์ `.tflock` ข้าง ๆ State File ลดภาระและค่าใช้จ่ายของการสร้าง DynamoDB Lock Table

ตัวอย่างการตั้งค่า `backend_early_eval.tf`:

{% highlight hcl %}
variable "environment" {
  type        = string
  description = "Target deployment environment (dev, staging, prod)"
  validation {
    condition     = contains(["dev", "staging", "prod"], var.environment)
    error_message = "environment must be dev, staging, or prod."
  }
}

variable "state_bucket" {
  type        = string
  description = "Shared S3 bucket for remote state"
}

variable "aws_region" {
  type    = string
  default = "ap-southeast-1"
}

locals {
  state_key = "platform/${var.environment}/database.tfstate"
}

terraform {
  required_version = ">= 1.11.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.90"
    }
  }

  backend "s3" {
    bucket       = var.state_bucket
    key          = local.state_key
    region       = var.aws_region
    encrypt      = true
    use_lockfile = true
  }
}

provider "aws" {
  region = var.aws_region
}
{% endhighlight %}

สร้างไฟล์ `envs/prod.tfvars`:

{% highlight hcl %}
environment  = "prod"
state_bucket = "company-platform-tfstate-ap-southeast-1"
aws_region   = "ap-southeast-1"
{% endhighlight %}

แล้วสั่ง `init` และ `plan` แยก Environment ได้ทันทีจาก Root Code ชุดเดียวกัน:

{% highlight shell %}
tofu init -reconfigure -var-file=envs/prod.tfvars
tofu plan -var-file=envs/prod.tfvars -out=prod.tfplan
{% endhighlight %}

### ข้อจำกัดที่ต้องรู้ของ Early Evaluation & `use_lockfile`
- **ขอบเขต Early Evaluation**: ตัวแปรและ `locals` ที่ใช้ใน `backend` หรือ `encryption` **ต้องเป็นค่า Static** ห้ามอ้างอิง `data.*`, `resource.*`, `module.*` หรือ Provider Function เพราะตอนรัน `tofu init` ยังไม่มี State และยังไม่ได้ติดต่อ Cloud API
- **เงื่อนไขของ `use_lockfile = true`**: ต้องเปิด **S3 Bucket Versioning** ไว้ด้วยเสมอตามคำแนะนำของ OpenTofu และหากใช้ S3-Compatible Storage แบบ Self-Hosted (เช่น RustFS, MinIO, Ceph) ต้องตรวจสอบว่ารองรับ S3 Conditional Writes (`PutObject` with `If-None-Match`) อย่างสมบูรณ์ก่อนปิด DynamoDB

---

## 6. ทดสอบโมดูลแบบ Offline ใน CI ด้วย `tofu test` และ `mock_provider`

โมดูล IaC ที่มีเงื่อนไขซับซ้อน (เช่น เปิด/ปิด Read Replica, กำหนด Instance Class ตาม Environment) ไม่ควรรอจนถึง `apply` บน Cloud จริงแล้วค่อยรู้ว่า Logic ผิด เราสามารถเขียนไฟล์ `tests/service_db.tftest.hcl` เพื่อจำลอง Provider และทดสอบ Assertion แบบ Offline ได้เลย:

{% highlight hcl %}
mock_provider "aws" {
  alias = "mock"

  mock_resource "aws_secretsmanager_secret" {
    defaults = {
      id = "arn:aws:secretsmanager:ap-southeast-1:123456789012:secret:prod/orders/db-credentials"
    }
  }

  mock_resource "aws_secretsmanager_secret_version" {
    defaults = {
      secret_id  = "arn:aws:secretsmanager:ap-southeast-1:123456789012:secret:prod/orders/db-credentials"
      version_id = "v1-mock"
    }
  }

  mock_resource "aws_db_instance" {
    defaults = {
      identifier = "orders-dev-pg"
      endpoint   = "orders-dev-pg.mock.rds.amazonaws.com:5432"
    }
  }
}

run "dev_disables_replica" {
  command = apply

  providers = {
    aws = aws.mock
  }

  module {
    source = "./modules/service_db"
  }

  variables {
    env                 = "dev"
    enable_read_replica = false
  }

  assert {
    condition     = output.replica_endpoint == null
    error_message = "Dev environment must not provision a read replica."
  }
}
{% endhighlight %}

รันทดสอบได้ด้วยคำสั่งเดียวโดยไม่ต้องใช้ AWS Credentials:

{% highlight shell %}
tofu test
{% endhighlight %}

> **ทิปสำหรับ `*_wo` ใน `tofu test`:** เนื่องจาก Attribute แบบ Write-Only จะคืนค่าเป็น `null` เสมอหลัง Apply จึงไม่ควรเขียน `assert` เช็คค่า `password_wo` โดยตรง แต่ให้ Assert ที่ Output, Resource Identifier หรือตัวแปร Version แทน

*(หมายเหตุ: โค้ด HCL ทั้งหมดในบทความนี้ — `backend_early_eval.tf`, `encryption_kms_fallback.tf`, `encryption_openbao.tf`, `modules/service_db/main.tf`, `tests/service_db.tftest.hcl` และ `envs/prod.tfvars` — ผ่านการตรวจสอบ Syntax และ AST ผ่าน Go `github.com/hashicorp/hcl/v2 v2.26.0` แล้วว่าถูกต้อง 0 diagnostics)*

---

## 7. Trade-offs และ Production Checklist

แม้ OpenTofu จะแก้ pain point ใหญ่ของวงการ IaC ได้มาก แต่ก่อนนำขึ้น Production ควรประเมิน Trade-offs เหล่านี้:

- **Compatibility กับ Terraform CLI**: ฟีเจอร์ `encryption {}`, `early evaluation` ใน `backend`/`module` และ `lifecycle.enabled` เป็นความสามารถเฉพาะของ OpenTofu — หากเปิด State Encryption แล้ว ทีมต้องใช้ OpenTofu CLI เป็นหลัก (ไม่สามารถสลับกลับไปใช้ `terraform` binary บน State ที่เข้ารหัสได้จนกว่าจะถอดรหัสผ่าน Migration `fallback`)
- **ความเสี่ยง Key Loss ใน State Encryption**: หากใช้ `aws_kms` หรือ `openbao` แล้วเผลอลบ Key หรือทำ Key หาย จะถอดรหัส State ไม่ได้ตลอดกาล **ต้องเปิด Deletion Protection / Scheduled Deletion Window บน KMS Key และทำ Key Backup ตาม Policy เสมอ**
- **Blast Radius Separation**: แม้ Early Evaluation จะช่วยให้ใช้โค้ดชุดเดียวแยกหลาย Env ได้ง่าย แต่ยังคงควรแยก State ตาม **Environment × Domain** (เช่น `prod/networking`, `prod/database`, `prod/eks`) เพื่อจำกัด Blast Radius และเร่งความเร็วของ `tofu plan`

### Production Checklist ก่อนใช้งานจริง
1. **เปิด S3 Bucket Versioning + Public Access Block + `use_lockfile = true`** บน State Bucket ทุกตัว
2. **เปิด `state` และ `plan` Encryption ด้วย KMS หรือ OpenBao** และตั้ง `enforced = true` หลัง Migrate เสร็จ
3. **เปลี่ยน Resource ที่รับ Secret เป็น `ephemeral` + `*_wo`** และตรวจทาน `*_wo_version` สำหรับรอบ Rotate
4. **ตั้งค่า CI Gate**: รัน `tofu fmt -check`, `tofu validate`, `tofu test` (พร้อม `mock_provider`) และตรวจ Plan Diff ก่อน Merge ทุก PR
5. **ตั้ง Drift Detection Schedule**: รัน `tofu plan -detailed-exitcode` แบบ Read-only เป็นระยะ (Exit Code `2` = มี Drift) แจ้งเตือนเข้า Slack/Alerting ทันทีเมื่อมีคนแก้ Config ผ่าน Console

---

## สรุป

การยกระดับ IaC ให้พร้อมสำหรับระบบ Production ยุคใหม่ไม่ใช่แค่การแยก Module ให้สวย แต่คือการปิดช่องโหว่ตั้งแต่ต้นน้ำยันปลายน้ำ **OpenTofu** ช่วยให้ทีม Platform สร้างสถาปัตยกรรมที่ปลอดภัยแบบ **Zero-Trust State** ได้ครบในเครื่องมือเดียว: ใช้ **`ephemeral` + `*_wo`** กันความลับไม่ให้แตะไฟล์ State, ใช้ **`encryption {}`** เข้ารหัสทั้ง State และ Plan ฝั่ง Client, ใช้ **Early Evaluation + `use_lockfile = true`** ลดความซับซ้อนของ Multi-Env และ DynamoDB และใช้ **`lifecycle.enabled` + `tofu test`** ทำให้โค้ดโครงสร้างพื้นฐานทดสอบได้จริงไม่ต่างจาก Application Code
