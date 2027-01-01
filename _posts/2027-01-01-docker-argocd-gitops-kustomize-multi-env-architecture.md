---
layout: post
title: "[Docker] ออกแบบ Kubernetes GitOps ระดับ Production ด้วย Argo CD v3.4: ApplicationSet RollingSync, ServerSideDiff และ Multi-Tenant Isolation"
short_description: "เจาะลึกสถาปัตยกรรม Kubernetes GitOps ด้วย Argo CD v3.4 และ Kustomize: เปรียบเทียบ App-of-Apps กับ ApplicationSet RollingSync, ป้องกัน Drift Loop ด้วย ServerSideDiff + RespectIgnoreDifferences, แยกสิทธิ์ Multi-Tenant ด้วย AppProject และ sourceNamespaces, จัดการ Lifecycle ด้วย PreDelete Hook และหยุด Reconcile ระดับ Cluster ด้วย skip-reconcile"
date: 2027-01-01 09:05:00 +0700
categories: [docker]
tags: [docker, kubernetes, gitops, argocd, kustomize, iac, architecture, devops, security]
cover_image: /assets/images/docker/5.webp
author: "Devไปวันๆ"
---

หลายทีมเริ่มต้น Deploy แอปขึ้น Kubernetes ด้วยการให้ CI Runner (เช่น GitHub Actions หรือ GitLab Runner) ถือ `kubeconfig` สิทธิ์ `cluster-admin` แล้วรัน `kubectl apply -f` แบบ Push-based วิธีนี้ดูง่ายในวันแรก แต่พอขยายเป็นหลาย Environment (`dev` / `staging` / `prod`) หรือหลาย Cluster ปัญหาเชิงโครงสร้างจะเริ่มตามมาทันที:

1. **Credential Blast Radius**: ตัว CI Runner ภายนอกต้องถือ Token ที่มีสิทธิ์แก้ Cluster ตรง ๆ หาก Pipeline หรือ Third-Party Action ถูกเจาะ ผู้โจมตีเข้ายึด Production Cluster ได้ทันที
2. **Configuration Drift มองไม่เห็น**: เมื่อมีคนแก้ `kubectl edit` หรือ `kubectl scale` หน้างานตอนเกิด Incident ตัว Git Repository กับสถานะจริงบน Cluster จะเริ่มไม่ตรงกัน และ CI จะไม่รู้เลยจนกว่าจะมีการ Deploy รอบถัดไป
3. **Partial Rollout & Sync Loop**: การยิง `kubectl apply` ทับหลาย Environment พร้อมกันไม่มีกลไก Progressive Rollout และมักชนกับฟิลด์ที่ Kubernetes Controller ภายในแก้ตลอดเวลา (เช่น HPA `spec.replicas` หรือ Mutating Admission Webhook)

**Argo CD** (โปรเจกต์ CNCF Graduated, Apache-2.0 License) ใช้แนวคิด **Pull-based GitOps** ที่ Controller ทำงานอยู่ *ภายใน* Cluster เพื่อเทียบ Desired State ใน Git กับ Live State ใน Kubernetes APIServer อย่างต่อเนื่อง บทความนี้จะเจาะลึกการออกแบบสถาปัตยกรรม GitOps ระดับ Production บน **Argo CD v3.4** (`v3.4.3`) ร่วมกับ **Kustomize** โดยเน้นรูปแบบสถาปัตยกรรมจริง, การป้องกัน Drift Loop ด้วย `ServerSideDiff`, การคุมลำดับ Release ด้วย `ApplicationSet RollingSync`, Multi-Tenant Security ด้วย `AppProject` + `sourceNamespaces` และความสามารถ Day-2 Operations ที่เพิ่มเข้ามาใน v3.3–v3.4

Repository: [github.com/argoproj/argo-cd](https://github.com/argoproj/argo-cd) | Docs: [argo-cd.readthedocs.io](https://argo-cd.readthedocs.io/en/stable/)

---

## 1. Push CI/CD vs Pull-based GitOps: ทำไมสถาปัตยกรรมถึงต่างกัน

ในการออกแบบ Platform Engineering การแยกบทบาทระหว่าง **CI (Build & Test & Push Image)** กับ **CD (Reconcile State into Cluster)** คือกุญแจสำคัญของการลด Attack Surface และป้องกัน Drift

| มิติเปรียบเทียบ | Push-based CI (`kubectl apply` ใน CI) | Pull-based GitOps (`Argo CD`) |
| --- | --- | --- |
| **ขอบเขตสิทธิ์ของ CI Runner** | ต้องถือ `kubeconfig` / Cluster Token จากภายนอก | **ไม่ต้องถือสิทธิ์เข้า Cluster** CI ทำแค่ Push Image + แก้ Git Manifest |
| **การตรวจจับ Drift** | รู้เฉพาะตอน Trigger Pipeline | **Reconcile Loop ต่อเนื่อง** (ค่าเริ่มต้น `timeout.reconciliation: "180s"` + Git Webhook) |
| **Self-Healing หน้างาน** | ไม่มี ถ้าคนแก้สดผ่าน `kubectl` ค่าจะเพี้ยนถาวร | เปิด `selfHeal: true` ให้ Controller ดึงกลับตรง Git อัตโนมัติ (หรือปิดเฉพาะตอน Incident) |
| **Rollout Across Environments** | เขียน Bash / Workflow Matrix เองใน CI | ใช้ **`ApplicationSet` + `RollingSync`** รอให้ Stage ก่อนหน้า `Healthy` ก่อนขยับไปขั้นถัดไป |
| **Audit & Rollback** | กระจายอยู่ใน Job Logs ของ CI | ผูกตรงกับ **Git Commit SHA** ทั้งประวัติการ Sync และ `git revert` |

### โครงสร้างการทำงานของ Argo CD Control Plane

ภายใน Namespace `argocd` มีองค์ประกอบหลักที่ทำงานแยกหน้าที่กันชัดเจน:

1. **`argocd-repo-server`**: ทำหน้าที่ Clone Git Repository / Pull Helm Chart / Render Kustomize Manifest ให้ออกมาเป็น Plain Kubernetes YAML แล้ว Cache ไว้ (Isolated จากสิทธิ์ Kubernetes API)
2. **`argocd-application-controller`**: หัวใจของ Reconciliation Loop คอยเทียบ Manifest จาก Repo Server กับ Live Resource บน `kube-apiserver` ทุก ๆ `timeout.reconciliation` (ค่าเริ่มต้น `180s`) และสั่ง Sync เมื่อสถานะเป็น `OutOfSync`
3. **`argocd-applicationset-controller`**: อ่าน `ApplicationSet` (Generator เช่น `list`, `git`, `clusters`, `matrix`) เพื่อสร้าง/อัปเดต `Application` ลูกหลาย Environment อัตโนมัติ
4. **`argocd-server`**: ให้บริการ UI, gRPC/REST API สำหรับ CLI และจัดการ OIDC/SSO + RBAC

---

## 2. การตัดสินใจเชิงสถาปัตยกรรม: App-of-Apps vs ApplicationSet และ Client Diff vs ServerSideDiff

### 2.1 App-of-Apps vs ApplicationSet (`RollingSync`)

| เกณฑ์พิจารณา | App-of-Apps (Root `Application` ชี้โฟลเดอร์ `apps/`) | `ApplicationSet` (`RollingSync` + `goTemplate`) |
| --- | --- | --- |
| **กลไกการสร้าง App ลูก** | ต้องสร้างไฟล์ YAML `Application` แยกทุก Env/Cluster ด้วยมือ | ใช้ **Generators** (`list`, `git`, `clusters`, `matrix`) Render จาก Template เดียว |
| **ลำดับการ Deploy ข้าม Env** | จัดลำดับยาก (Sync พร้อมกันหมด หรือต้องพึ่ง Sync Wave แบบอ้อม) | มี **`strategy.type: RollingSync`** คุมทีละ Step (`dev` → `staging` → `prod`) รอ `Healthy` จริง |
| **ความเสี่ยง Cascade Delete** | ถ้าเผลอลบ Root App พร้อม Finalizer อาจกวาด App ลูกหายทั้งแผง | คุม `deletionOrder` และ `preserveResourcesOnDeletion` ได้ชัดเจนกว่า |
| **ความเหมาะกับการใช้งาน** | Bootstrapping Cluster Add-ons ที่แต่ละตัวสเปกต่างกันมาก | **แนะนำสำหรับ Multi-Env / Multi-Cluster Workloads** ที่โครงสร้างเหมือนกัน |

### 2.2 Client-Side 3-Way Diff vs `ServerSideDiff` + `ServerSideApply`

ปัญหาคลาสสิกของ Argo CD ใน Production คือ **False-Positive `OutOfSync`** (ทั้งที่ไม่มีใครแก้ Git แต่อยู่ดี ๆ สถานะขึ้น `OutOfSync` หรือ `selfHeal` วนลูป) สาเหตุมักมาจาก Client-side 3-Way Merge จำลองค่า Default ของ Kubernetes APIServer หรือผลของ Mutating Admission Webhook ไม่ตรงกับความจริง รวมถึง Annotation `kubectl.kubernetes.io/last-applied-configuration` ที่ใหญ่เกิน 256 KB เมื่อใช้ CRD ขนาดใหญ่

วิธีแก้ที่เป็นมาตรฐานปัจจุบันคือเปิดคู่กันทั้ง 3 ส่วน:
- **`ServerSideApply=true`** (ใน `syncOptions`): ให้ `kube-apiserver` เป็นผู้จัดการ Field Ownership (`managedFields`) แทน Annotation ฝั่ง Client
- **`argocd.argoproj.io/compare-options: ServerSideDiff=true`**: ให้ Argo CD ยิง `ServerSideApply` แบบ **Dry-Run** ไปที่ `kube-apiserver` เพื่อคำนวณ Diff จริง (ผ่าน Mutating/Validating Webhook ด้วย) ลดอาการ Phantom Diff ลงได้แทบทั้งหมด
- **`ignoreDifferences` + `RespectIgnoreDifferences=true`**: สำหรับฟิลด์ที่ Controller ภายนอกเป็นเจ้าของจริง ๆ เช่น `.spec.replicas` เมื่อเปิด Horizontal Pod Autoscaler (HPA) **ต้องใส่ `RespectIgnoreDifferences=true` ใน `syncOptions` เสมอ** ไม่อย่างนั้นตอนกด Sync ตัว Argo CD จะยังเขียนทับ `replicas` กลับไปเท่า Git อยู่ดี

---

## 3. ลงมือวางโครงสร้าง Multi-Environment Kustomize + ApplicationSet (ตรวจสอบสคีมาจริง)

ตัวอย่างด้านล่างผ่านการ Render ด้วย `kubectl kustomize` (`Kustomize v5.6.0` / `kubectl v1.33.9`) และตรวจสอบสคีมาแบบ Strict OpenAPI v3 กับ Official CRD ของ **Argo CD `v3.4.3`** (`appproject-crd.yaml`, `applicationset-crd.yaml`, `application-crd.yaml`) เรียบร้อยแล้ว

### 3.1 โครงสร้าง Repository

{% highlight text %}
orders-gitops/
├── k8s/
│   ├── base/
│   │   ├── kustomization.yaml
│   │   ├── deployment.yaml
│   │   ├── service.yaml
│   │   └── predelete-backup-job.yaml
│   └── overlays/
│       ├── dev/kustomization.yaml
│       ├── staging/kustomization.yaml
│       └── prod/kustomization.yaml
└── gitops/
    ├── appproject.yaml
    ├── applicationset.yaml
    ├── application-prod.yaml
    └── argocd-rbac-cm.yaml
{% endhighlight %}

### 3.2 `k8s/base/` — Workload พร้อม SecurityContext, Sync Wave และ `PreDelete` Hook

ฟีเจอร์สำคัญตั้งแต่ **Argo CD v3.3+** คือ **`PreDelete` Hook** (`argocd.argoproj.io/hook: PreDelete`) ที่เปิดทางให้รัน Job สำหรับ Drain Connection, Deregister Load Balancer หรือ Archive Audit Snapshot *ก่อน* ที่ Argo CD จะลบ Resource ของ Application ทิ้ง (ถ้า Job นี้ Fail การลบจะถูกบล็อกไว้เพื่อความปลอดภัย)

`k8s/base/kustomization.yaml`:

{% highlight yaml %}
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - deployment.yaml
  - service.yaml
  - predelete-backup-job.yaml
{% endhighlight %}

`k8s/base/deployment.yaml` (ตั้ง Hardened Pod/Container `securityContext` และ `sync-wave: "1"`):

{% highlight yaml %}
apiVersion: apps/v1
kind: Deployment
metadata:
  name: orders-api
  annotations:
    argocd.argoproj.io/sync-wave: "1"
spec:
  replicas: 2
  selector:
    matchLabels:
      app: orders-api
  template:
    metadata:
      labels:
        app: orders-api
    spec:
      securityContext:
        runAsNonRoot: true
        seccompProfile:
          type: RuntimeDefault
      containers:
        - name: orders-api
          image: ghcr.io/example-org/orders-api:1.4.2
          ports:
            - containerPort: 8080
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop: ["ALL"]
          resources:
            requests:
              cpu: "100m"
              memory: "128Mi"
            limits:
              cpu: "500m"
              memory: "256Mi"
{% endhighlight %}

`k8s/base/predelete-backup-job.yaml`:

{% highlight yaml %}
apiVersion: batch/v1
kind: Job
metadata:
  name: orders-api-predelete-drain
  annotations:
    argocd.argoproj.io/hook: PreDelete
    argocd.argoproj.io/hook-delete-policy: HookSucceeded
spec:
  backoffLimit: 1
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: drain
          image: busybox:1.37
          command: ["sh", "-c", "echo 'draining connections and archiving audit snapshot'"]
{% endhighlight %}

และ `k8s/overlays/prod/kustomization.yaml` (แยก `namespace` และ Patch เฉพาะค่าต่างกันต่อ Env เช่น `dev=1`, `staging=2`, `prod=6`):

{% highlight yaml %}
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: orders-prod
resources:
  - ../../base
patches:
  - target:
      kind: Deployment
      name: orders-api
    patch: |-
      - op: replace
        path: /spec/replicas
        value: 6
{% endhighlight %}

### 3.3 `gitops/applicationset.yaml` — `RollingSync` + `ServerSideDiff` + `RespectIgnoreDifferences`

ตัวอย่างนี้ใช้ `goTemplate: true` พร้อม `strategy.type: RollingSync` เพื่อบังคับลำดับ Release จาก `dev` → `staging` → `prod` และใช้ `templatePatch` เปิด `automated` sync เฉพาะ `dev` กับ `staging` ส่วน `prod` ให้ทีมตรวจ Diff ก่อนกด Sync หรือคุมผ่าน Change Window (หมายเหตุ: ต้องเปิด `--enable-progressive-syncs` ที่ `argocd-applicationset-controller` ด้วย):

{% raw %}
{% highlight yaml %}
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: orders-api-progressive
  namespace: argocd
spec:
  goTemplate: true
  goTemplateOptions: ["missingkey=error"]
  generators:
    - list:
        elements:
          - env: dev
            namespace: orders-dev
            autoSync: "true"
          - env: staging
            namespace: orders-staging
            autoSync: "true"
          - env: prod
            namespace: orders-prod
            autoSync: "false"
  strategy:
    type: RollingSync
    rollingSync:
      steps:
        - matchExpressions:
            - key: env
              operator: In
              values: ["dev"]
        - matchExpressions:
            - key: env
              operator: In
              values: ["staging"]
        - matchExpressions:
            - key: env
              operator: In
              values: ["prod"]
  template:
    metadata:
      name: 'orders-api-{{.env}}'
      labels:
        env: '{{.env}}'
      annotations:
        argocd.argoproj.io/compare-options: ServerSideDiff=true
    spec:
      project: orders-platform
      source:
        repoURL: https://github.com/example-org/orders-gitops.git
        targetRevision: main
        path: 'k8s/overlays/{{.env}}'
      destination:
        server: https://kubernetes.default.svc
        namespace: '{{.namespace}}'
      ignoreDifferences:
        - group: apps
          kind: Deployment
          jqPathExpressions:
            - .spec.replicas
      syncPolicy:
        syncOptions:
          - CreateNamespace=true
          - ServerSideApply=true
          - RespectIgnoreDifferences=true
  templatePatch: |
    {{- if eq .autoSync "true" }}
    spec:
      syncPolicy:
        automated:
          prune: true
          selfHeal: true
    {{- end }}
{% endhighlight %}
{% endraw %}

---

## 4. สถาปัตยกรรมความปลอดภัย (Multi-Tenancy) และ Day-2 Operations ใน Argo CD v3.4

จุดอันตรายที่สุดของการ Deploy Argo CD แบบค่าเริ่มต้นคือ Project `default` เปิดอนุญาต `sourceRepos: ["*"]` และ `destinations: ["*"]` ทำให้ใครก็ตามที่สร้าง `Application` ได้สามารถดึง Repo อะไรก็ได้มาลง Namespace ไหนก็ได้บน Cluster

### 4.1 Hardening `AppProject` + `sourceNamespaces`

แนวทางที่ปลอดภัยสำหรับ Multi-Tenant คือ:
1. **ล็อก `default` Project ให้ว่างเปล่า** (`sourceRepos: []`, `destinations: []`, `namespaceResourceBlacklist` ทุก Group/Kind)
2. **สร้าง `AppProject` แยกตามทีม/Platform** จำกัด `sourceRepos`, `destinations`, บล็อก Cluster-scoped Resources (`clusterResourceWhitelist: []`) และใช้ **`sourceNamespaces`** เพื่อให้ทีม Dev จัดการ `Application` CR ใน Namespace ของตัวเอง (`orders-gitops-*`) โดย**ห้ามใส่ `argocd`** ลงใน `sourceNamespaces` เด็ดขาด:

{% highlight yaml %}
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: orders-platform
  namespace: argocd
spec:
  description: Multi-tenant boundary for orders platform workloads
  sourceRepos:
    - https://github.com/example-org/orders-gitops.git
  sourceNamespaces:
    - orders-gitops-*
  destinations:
    - namespace: "orders-*"
      server: https://kubernetes.default.svc
  clusterResourceWhitelist: []
  namespaceResourceBlacklist:
    - group: ""
      kind: ResourceQuota
    - group: ""
      kind: LimitRange
{% endhighlight %}

โดยฝั่ง Control Plane ต้องเปิดรายชื่อ Namespace ที่อนุญาตใน `argocd-cmd-params-cm` ด้วยคีย์ `application.namespaces` (หรือ Flag `--application-namespaces`)

### 4.2 Hardening RBAC (`argocd-rbac-cm`) + OIDC

ตั้ง `policy.default: ""` เพื่อปฏิเสธสิทธิ์โดยปริยายสำหรับผู้ใช้ที่ยังไม่มี Role และผูก OIDC Group เข้ากับ Project Role แทนการแจก `role:admin` หรือ `role:readonly` แบบ Global (และตั้งแต่ Argo CD v3.3+ มี OIDC Background Token Refresh ช่วยต่ออายุ Session อัตโนมัติโดยไม่เด้งหลุดกลางคัน):

{% highlight yaml %}
apiVersion: v1
kind: ConfigMap
metadata:
  name: argocd-rbac-cm
  namespace: argocd
data:
  policy.default: ""
  policy.csv: |
    g, platform-admins, role:admin
    g, orders-developers, proj:orders-platform:developer
  scopes: "[groups]"
{% endhighlight %}

### 4.3 Day-2 Incident Control ใน Argo CD v3.4: หยุด Reconcile ระดับ Cluster

ในอดีตเวลาเกิด Incident ระดับ Production ที่ทีมต้องเข้าแก้ Live Manifest ชั่วคราวหรือกำลัง Upgrade Control Plane ของ Cluster หากลืมปิด `selfHeal` ทุก App ตัว Argo CD จะสั่งทับแก้กลับทันที ใน **Argo CD v3.4** รองรับการสั่ง **Pause Reconciliation ระดับ Cluster** ด้วย Annotation `argocd.argoproj.io/skip-reconcile: "true"` บน **Cluster Secret** โดยไม่ต้องลบ Cluster หรือไล่แก้ทีละ `Application`:

{% highlight shell %}
# หยุด Reconciliation ทั้ง Cluster ชั่วคราวระหว่าง Incident / Maintenance
kubectl -n argocd annotate secret prod-cluster-secret argocd.argoproj.io/skip-reconcile=true

# กลับมา Reconcile ตามปกติเมื่อจบ Maintenance
kubectl -n argocd annotate secret prod-cluster-secret argocd.argoproj.io/skip-reconcile-
{% endhighlight %}

*(หมายเหตุ: การตรวจสอบ CLI `argocd v3.4.3` พบว่า `argocd cluster` มีคำสั่ง `add / get / list / rm / rotate-auth / set` ซึ่งสามารถใช้ `kubectl annotate` หรือ `argocd cluster set <NAME> --annotation argocd.argoproj.io/skip-reconcile=true` ได้เช่นกัน)*

---

## 5. Trade-offs, ข้อควรระวัง และ Production Checklist

### Trade-offs ที่ต้องชั่งน้ำหนักก่อนใช้งาน
- **ภาระ API Server จาก `ServerSideDiff`**: แม้ `ServerSideDiff=true` จะแม่นยำกว่า Client Diff มาก แต่ทุก Reconcile Cycle จะยิง Dry-Run `PATCH` ไปยัง `kube-apiserver` ของ Cluster เป้าหมาย หากมี Application หลักพันตัวควรคุม `timeout.reconciliation` คู่กับ Git Webhook และตั้ง `ServerSideDiff` เฉพาะ App ที่มี Webhook/CRD ซับซ้อน หรือปรับ Resource ของ `argocd-application-controller` ให้เหมาะสม
- **อย่าเก็บ Plaintext Secret ใน Git**: GitOps ไม่ได้อนุญาตให้ Push `Secret` แบบ Base64 Plaintext ขึ้น Git ต้องจับคู่กับ **External Secrets Operator (ESO)**, **Sealed Secrets** หรือ **SOPS + age** เสมอ
- **Progressive Syncs เป็นฟีเจอร์ที่ต้องตั้งสติเรื่อง Health Check**: หาก Deployment ไม่มี `readinessProbe` หรือ Application ลูกค้างสถานะ `Progressing` / `Degraded` ตัว `RollingSync` จะหยุดรอไม่ขยับไป Step ถัดไปจนกว่า Step ปัจจุบันจะ `Healthy`

### Production Checklist
- [ ] ล็อก `default` `AppProject` ให้ว่าง และแยก `AppProject` + `sourceNamespaces` รายทีม (ไม่ใส่ `argocd` ใน `sourceNamespaces`)
- [ ] ตั้ง `policy.default: ""` ใน `argocd-rbac-cm` และใช้ SSO/OIDC Group Mapping แทน Local User สำหรับคน
- [ ] เปิด `ServerSideApply=true`, `ServerSideDiff=true` และใส่ `RespectIgnoreDifferences=true` คู่กับ `ignoreDifferences` สำหรับฟิลด์ของ HPA/Webhook
- [ ] ใช้ `PreDelete` hook กับ Workload ที่มี State/External Resource เพื่อ Drain และ Snapshot ก่อนลบ
- [ ] ทดสอบ Render Kustomize Overlays (`kubectl kustomize k8s/overlays/prod`) และตรวจ Schema/Policy (เช่น Kyverno/Conftest) ใน CI Pipeline ก่อน Merge เข้า `main` เสมอ

---

## สรุป

การยกระดับจาก Push-based `kubectl apply` มาเป็น **Pull-based GitOps ด้วย Argo CD v3.4 + Kustomize** ช่วยแก้ปัญหาทั้ง Security Blast Radius, Configuration Drift และการควบคุมลำดับ Release ข้าม Environment ได้พร้อมกัน เมื่อออกแบบร่วมกับ **`ApplicationSet RollingSync`**, **`ServerSideDiff` + `RespectIgnoreDifferences`**, **`AppProject` Isolation**, **`PreDelete` Hook** และ **`skip-reconcile` ระดับ Cluster** ทีม Platform จะได้ระบบ Deploy ที่คาดเดาได้ ตรวจสอบย้อนกลับได้ทุก Commit และรับมือเหตุฉุกเฉินใน Production ได้อย่างมั่นใจครับ

### เอกสารอ้างอิง
- Argo CD Official Repository: [github.com/argoproj/argo-cd](https://github.com/argoproj/argo-cd)
- Argo CD Documentation — ApplicationSet Progressive Syncs: [argo-cd.readthedocs.io/en/stable/operator-manual/applicationset/Progressive-Syncs/](https://argo-cd.readthedocs.io/en/stable/operator-manual/applicationset/Progressive-Syncs/)
- Argo CD Documentation — Server-Side Diff & Sync Options: [argo-cd.readthedocs.io/en/stable/user-guide/diff-strategies/](https://argo-cd.readthedocs.io/en/stable/user-guide/diff-strategies/)
- Argo CD Documentation — AppProjects & Applications in Any Namespace: [argo-cd.readthedocs.io/en/stable/operator-manual/app-any-namespace/](https://argo-cd.readthedocs.io/en/stable/operator-manual/app-any-namespace/)
