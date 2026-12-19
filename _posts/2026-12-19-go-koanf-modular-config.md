---
layout: post
title: "[Golang] จัดการ Config ภาษา Go แบบ Modular และไม่พึ่ง Global State ด้วย knadh/koanf"
short_description: "แนะนำ knadh/koanf v2 ไลบรารีจัดการ Configuration สำหรับภาษา Go ที่แยก Provider และ Parser เป็นโมดูลอิสระ รองรับ Defaults, YAML/JSON, Env/v2, CLI Flags, StrictMerge, Unmarshal เข้า Struct และ Live Reload อย่างปลอดภัย"
date: 2026-12-19 20:59:00 +0700
categories: [golang]
tags: [golang]
cover_image: /assets/images/golang/28.png
author: "Devไปวันๆ"
---

เวลาพัฒนา Service หรือ CLI ด้วยภาษา Go เรื่องการจัดการ Configuration มักเริ่มจากง่าย ๆ อย่างการอ่าน Environment Variable แต่พอระบบโตขึ้น เราก็มักต้องการซ้อนหลายแหล่งข้อมูลเข้าด้วยกัน เช่น **ค่าเริ่มต้น (Defaults) -> ไฟล์ Config (YAML/JSON/TOML) -> Environment Variables -> CLI Flags** พร้อมแปลงเข้า Struct และทำ Live Reload เมื่อไฟล์เปลี่ยน

หลายทีมเลือกใช้ `spf13/viper` ซึ่งทำได้ครบ แต่มีข้อจำกัดที่หลายคนเจอคือขนาด dependency ค่อนข้างใหญ่ เพราะดึง remote backend ต่าง ๆ ติดมาด้วย รวมถึงการใช้งานผ่าน global singleton และความสับสนเรื่อง case-insensitive key เวลาเขียน unit test แบบขนาน

**`koanf`** (`knadh/koanf`) เป็นไลบรารีจัดการ Configuration สมัยใหม่สำหรับภาษา Go ที่ออกแบบมาให้เบา แยกโมดูล **Provider** และ **Parser** ออกจากแกนหลักอย่างชัดเจน ไม่มี Global State และควบคุมลำดับการ Merge ได้ตรงไปตรงมา

Repository: [github.com/knadh/koanf](https://github.com/knadh/koanf)

## knadh/koanf คืออะไร และจุดเด่นที่น่าสนใจ

สถาปัตยกรรมของ `koanf` แบ่งหน้าที่ออกเป็น 3 ส่วนชัดเจน ได้แก่ **Provider** (ดึงข้อมูลดิบ), **Parser** (แปลง bytes เป็น `map[string]any`) และ **Koanf Core** (จัดการ path delimiter, merge, query และ unmarshal):

- **Modular Dependencies แท้จริง**: แกนหลัก `github.com/knadh/koanf/v2` มีขนาดเล็กมาก ถ้าโปรเจคใช้แค่ YAML กับ Env ก็ `go get` เฉพาะ `parsers/yaml` และ `providers/env/v2` ไม่ต้องแบก dependency ของ Consul, Etcd หรือ S3 ติดมาด้วย
- **Zero Global State**: สร้าง instance แยกอิสระผ่าน `koanf.New(".")` ได้ตามต้องการ เหมาะทั้งกับ Multi-tenant service และการเขียน Unit Test แบบ `t.Parallel()`
- **Predictable Precedence**: แต่ละคำสั่ง `k.Load(provider, parser)` จะ merge ทับตามลำดับที่เรียกจริง ทำให้คาดเดาได้ว่าค่าไหนชนะค่าไหน
- **Delimiter ยืดหยุ่น**: กำหนดตัวคั่น path เองได้ เช่น `.` (`server.port`) หรือ `/` (`server/port`) รวมถึงรองรับ `StrictMerge` เพื่อป้องกันการเขียนทับข้ามชนิดข้อมูล (เช่น เดิมเป็น `int` แล้วเผลอทับด้วย `string`)
- **Env v2 ทดสอบง่าย**: แพ็กเกจ `providers/env/v2` มี `Opt.EnvironFunc` ให้ inject env mock เข้าไปใน test ได้โดยไม่ต้องแก้ `os.Setenv` ของทั้ง process
- **Unmarshal เข้า Struct และตัด Subtree ได้**: รองรับ tag `koanf:"..."` ผ่าน `mapstructure/v2` พร้อมแปลง `time.Duration` ให้อัตโนมัติ และมี `k.Cut("database")` สำหรับดึงเฉพาะกิ่งย่อยไปส่งต่อให้ package อื่น

## ติดตั้งและเตรียมโปรเจค

ตัวอย่างทั้งหมดในบทความนี้ทดสอบจริงด้วย **Go `1.26.4`** ร่วมกับโมดูลเวอร์ชันล่าสุดในตระกูล v2:

{% highlight shell %}
mkdir koanf_demo && cd koanf_demo
go mod init koanf_demo

go get github.com/knadh/koanf/v2
go get github.com/knadh/koanf/parsers/yaml
go get github.com/knadh/koanf/parsers/json
go get github.com/knadh/koanf/providers/confmap
go get github.com/knadh/koanf/providers/file
go get github.com/knadh/koanf/providers/env/v2
go get github.com/knadh/koanf/providers/basicflag
{% endhighlight %}

> หมายเหตุ: สำหรับ Environment Variable Provider ในเวอร์ชัน v2 ให้ใช้ `github.com/knadh/koanf/providers/env/v2` ซึ่งเปลี่ยน API จาก v1 มาเป็น `env.Provider(delim, env.Opt{...})` แทน

## 1. สร้างไฟล์ YAML และกำหนด Struct เป้าหมาย

เริ่มจากไฟล์ `config.yaml` ที่รวมค่าคอนฟิกของ Server, Database และ Feature Flags:

{% highlight yaml %}
server:
  host: "0.0.0.0"
  port: 8080
  read_timeout: "5s"

database:
  dsn: "postgres://localhost:5432/app?sslmode=disable"
  max_conns: 15
  debug: false

features:
  rate_limit: true
  allowed_origins:
    - "https://app.example.com"
    - "http://localhost:3000"
{% endhighlight %}

จากนั้นนิยาม Go Struct พร้อม struct tag `koanf:"..."` สังเกตว่า `ReadTimeout` ใช้ชนิด `time.Duration` ได้เลย:

{% highlight go %}
type ServerConfig struct {
	Host        string        `koanf:"host"`
	Port        int           `koanf:"port"`
	ReadTimeout time.Duration `koanf:"read_timeout"`
}

type DatabaseConfig struct {
	DSN      string `koanf:"dsn"`
	MaxConns int    `koanf:"max_conns"`
	Debug    bool   `koanf:"debug"`
}

type FeaturesConfig struct {
	RateLimit      bool     `koanf:"rate_limit"`
	AllowedOrigins []string `koanf:"allowed_origins"`
}

type AppConfig struct {
	Server   ServerConfig   `koanf:"server"`
	Database DatabaseConfig `koanf:"database"`
	Features FeaturesConfig `koanf:"features"`
}
{% endhighlight %}

## 2. ซ้อนหลายแหล่งข้อมูล: Defaults -> File -> Env v2 -> CLI Flags

หัวใจของ `koanf` คือการเรียก `k.Load(...)` เรียงตามลำดับความสำคัญจากต่ำไปสูง โดยแหล่งข้อมูลที่มาทีหลังจะเขียนทับค่าเดิมเฉพาะ key ที่ระบุ:

1. **`confmap.Provider`**: ใส่ค่า Default พื้นฐานจาก `map[string]any` (ไม่ต้องใช้ parser ส่ง `nil` ได้เลย)
2. **`file.Provider` + `yaml.Parser()`**: อ่านและ parse ไฟล์ `config.yaml`
3. **`env.Provider` (`providers/env/v2`)**: กรองด้วย `Prefix: "APP_"` และแปลงชื่อตัวแปรผ่าน `TransformFunc` เช่น ใช้ `__` เป็นตัวคั่นระดับชั้น (`APP_SERVER__READ_TIMEOUT` -> `server.read_timeout`) เพื่อไม่ให้ `_` ในชื่อ field อย่าง `read_timeout` หรือ `max_conns` ถูกแปลงผิดเป็นจุด
4. **`basicflag.Provider`**: รับค่าจาก Go standard `flag.FlagSet` พร้อมส่ง `&basicflag.Opt{KeyMap: k}` เพื่อให้ `koanf` รู้จัก key ที่มีอยู่และไม่นำค่า default ของ flag มาทับค่าจากไฟล์/env หากผู้ใช้ไม่ได้ส่ง flag นั้นเข้ามา

{% highlight go %}
package main

import (
	"flag"
	"fmt"
	"log"
	"os"
	"strings"
	"time"

	"github.com/knadh/koanf/parsers/json"
	"github.com/knadh/koanf/parsers/yaml"
	"github.com/knadh/koanf/providers/basicflag"
	"github.com/knadh/koanf/providers/confmap"
	env "github.com/knadh/koanf/providers/env/v2"
	"github.com/knadh/koanf/providers/file"
	"github.com/knadh/koanf/v2"
)

func LoadConfig(configPath string, args []string, environ func() []string) (*koanf.Koanf, AppConfig, error) {
	k := koanf.New(".")

	// 1. Default values ผ่าน confmap
	defaults := map[string]any{
		"server.host":         "127.0.0.1",
		"server.port":         3000,
		"server.read_timeout": "10s",
		"database.max_conns":  10,
	}
	if err := k.Load(confmap.Provider(defaults, "."), nil); err != nil {
		return nil, AppConfig{}, fmt.Errorf("load defaults: %w", err)
	}

	// 2. โหลดไฟล์ YAML (ถ้ามี)
	if configPath != "" {
		if err := k.Load(file.Provider(configPath), yaml.Parser()); err != nil {
			return nil, AppConfig{}, fmt.Errorf("load yaml %s: %w", configPath, err)
		}
	}

	// 3. Override ด้วย Environment Variables (เช่น APP_SERVER__PORT=9090 -> server.port)
	err := k.Load(env.Provider(".", env.Opt{
		Prefix: "APP_",
		TransformFunc: func(key, val string) (string, any) {
			trimmed := strings.TrimPrefix(key, "APP_")
			// ใช้ "__" แทนตัวคั่นระดับชั้น เพื่อรักษา "_" ในชื่อ field เช่น read_timeout
			normalized := strings.ReplaceAll(strings.ToLower(trimmed), "__", ".")
			return normalized, val
		},
		EnvironFunc: environ,
	}), nil)
	if err != nil {
		return nil, AppConfig{}, fmt.Errorf("load env: %w", err)
	}

	// 4. Override ด้วย CLI Flags (เฉพาะ flag ที่ถูกระบุจริง)
	fs := flag.NewFlagSet("app", flag.ContinueOnError)
	fs.Int("server.port", 0, "HTTP server port")
	fs.Bool("database.debug", false, "Enable SQL debug log")
	if err := fs.Parse(args); err != nil {
		return nil, AppConfig{}, fmt.Errorf("parse flags: %w", err)
	}
	if err := k.Load(basicflag.Provider(fs, ".", &basicflag.Opt{KeyMap: k}), nil); err != nil {
		return nil, AppConfig{}, fmt.Errorf("load flags: %w", err)
	}

	var cfg AppConfig
	if err := k.Unmarshal("", &cfg); err != nil {
		return nil, AppConfig{}, fmt.Errorf("unmarshal config: %w", err)
	}

	return k, cfg, nil
}
{% endhighlight %}

ทดลองเรียกใช้งานใน `main()` พร้อมสาธิต `k.Cut("database")` เพื่อดึงเฉพาะ subtree ของ database แล้ว `Marshal` ออกมาเป็น JSON:

{% highlight go %}
func main() {
	k, cfg, err := LoadConfig("config.yaml", os.Args[1:], os.Environ)
	if err != nil {
		log.Fatal(err)
	}

	fmt.Printf("Server: %s:%d (timeout=%s)\n", cfg.Server.Host, cfg.Server.Port, cfg.Server.ReadTimeout)
	fmt.Printf("DB MaxConns: %d, Debug: %v\n", cfg.Database.MaxConns, cfg.Database.Debug)
	fmt.Printf("RateLimit: %v, Origins: %v\n", cfg.Features.RateLimit, cfg.Features.AllowedOrigins)

	// Cut เฉพาะ subtree ของ database และ Marshal เป็น JSON
	dbKoanf := k.Cut("database")
	rawJSON, err := dbKoanf.Marshal(json.Parser())
	if err != nil {
		log.Fatal(err)
	}
	fmt.Printf("Database JSON:\n%s\n", string(rawJSON))
}
{% endhighlight %}

เมื่อลองรันจริงโดย override `APP_SERVER__PORT=9090` ผ่าน Env และ `-database.debug=true` ผ่าน CLI Flag:

{% highlight shell %}
APP_SERVER__PORT=9090 go run . -database.debug=true
{% endhighlight %}

ผลลัพธ์ที่ได้:

{% highlight text %}
Server: 0.0.0.0:9090 (timeout=5s)
DB MaxConns: 15, Debug: true
RateLimit: true, Origins: [https://app.example.com http://localhost:3000]
Database JSON:
{"debug":"true","dsn":"postgres://localhost:5432/app?sslmode=disable","max_conns":15}
{% endhighlight %}

> เกร็ดสำคัญ: สังเกตว่าใน `Database JSON` ค่า `"debug"` เป็น `"true"` (string) เพราะ `basicflag.Provider` ดึงค่าผ่าน `flag.Value.String()` แต่ตอนเรียก `k.Unmarshal("", &cfg)` ตัว `mapstructure/v2` ที่อยู่เบื้องหลังจะแปลง `"true"` และ `"5s"` ให้เป็น `bool` และ `time.Duration` ใน Struct อย่างถูกต้อง หรือหากต้องการค่า typed ใน raw map ตั้งแต่ต้นก็ใช้ `basicflag.ProviderWithValue` ได้

## 3. ป้องกัน Config ชนิดข้อมูลขัดแย้งด้วย `StrictMerge`

ในระบบที่โหลดไฟล์ config หลายชั้น (เช่น `base.yaml` + `prod.yaml`) หากมีไฟล์ใดเผลอใส่ `server.port: "not-an-int"` ทับค่า `8080` เดิมที่เป็น `int` โดยปกติ map merge ทั่วไปจะยอมทับไปเลย แต่ `koanf.NewWithConf` มีตัวเลือก `StrictMerge: true` ที่จะตรวจ type conflict และคืน error ทันทีตั้งแต่ตอน `Load`:

{% highlight go %}
k := koanf.NewWithConf(koanf.Conf{
	Delim:       ".",
	StrictMerge: true,
})

_ = k.Load(confmap.Provider(map[string]any{
	"server": map[string]any{"port": 8080},
}, "."), nil)

// โหลดค่าที่ชนิดข้อมูลไม่ตรงกัน (string ทับ int) จะคืน error ทันที
err := k.Load(confmap.Provider(map[string]any{
	"server": map[string]any{"port": "not-an-int"},
}, "."), nil)
{% endhighlight %}

## 4. ทำ Live Reload แบบ Thread-Safe ด้วย `file.Watch` + `atomic.Pointer`

`file.Provider` รองรับการเฝ้าดูไฟล์เปลี่ยนผ่าน `fsnotify` ด้วยเมธอด `Watch` และ `Unwatch` แต่จุดที่ต้องระวังคือ **`koanf.Koanf` ไม่ได้ออกแบบมาให้เขียนทับพร้อมกับอ่านข้าม goroutine โดยตรง**

วิธีที่สะอาดและปลอดภัยที่สุด (ผ่านการทดสอบด้วย `go test -race`) คือสร้าง `koanf.New(".")` ตัวใหม่ทุกครั้งที่ไฟล์เปลี่ยน Unmarshal เป็น Struct แล้วสลับ pointer ด้วย `atomic.Pointer[AppConfig]`:

{% highlight go %}
var current atomic.Pointer[AppConfig]

reload := func() error {
	next := koanf.New(".")
	if err := next.Load(file.Provider(cfgPath), yaml.Parser()); err != nil {
		return err
	}
	var cfg AppConfig
	if err := next.Unmarshal("", &cfg); err != nil {
		return err
	}
	current.Store(&cfg)
	return nil
}

f := file.Provider(cfgPath)
if err := f.Watch(func(event any, err error) {
	if err != nil {
		return
	}
	_ = reload()
}); err != nil {
	log.Fatal(err)
}
defer f.Unwatch()
{% endhighlight %}

## 5. ทดสอบ Config Precedence, StrictMerge และ Hot Reload

ข้อดีของ `env/v2` ที่รับ `EnvironFunc` และ `LoadConfig` ที่รับ `args` เข้ามาโดยตรง คือเราทดสอบลำดับชั้นทั้งหมดได้ใน `testing.T` โดยไม่กระทบ environment ของระบบ:

{% highlight go %}
func TestLayeringPrecedence(t *testing.T) {
	dir := t.TempDir()
	cfgPath := filepath.Join(dir, "config.yaml")
	yamlContent := `
server:
  host: "0.0.0.0"
  port: 8080
  read_timeout: "5s"
database:
  dsn: "postgres://localhost:5432/app"
  max_conns: 15
  debug: false
features:
  rate_limit: true
  allowed_origins:
    - "https://app.example.com"
`
	if err := os.WriteFile(cfgPath, []byte(yamlContent), 0o600); err != nil {
		t.Fatal(err)
	}

	fakeEnv := func() []string {
		return []string{
			"APP_SERVER__PORT=9090",
			"APP_SERVER__READ_TIMEOUT=15s",
			"APP_DATABASE__DEBUG=true",
			"OTHER_VAR=ignored",
		}
	}

	// CLI flag (-server.port=7070) ชนะค่าจาก Env (9090) และ YAML (8080)
	k, cfg, err := LoadConfig(cfgPath, []string{"-server.port=7070"}, fakeEnv)
	if err != nil {
		t.Fatalf("LoadConfig failed: %v", err)
	}

	if cfg.Server.Port != 7070 {
		t.Fatalf("expected flag override port 7070, got %d", cfg.Server.Port)
	}
	if cfg.Server.ReadTimeout != 15*time.Second {
		t.Fatalf("expected env read_timeout 15s, got %s", cfg.Server.ReadTimeout)
	}
	if !cfg.Database.Debug || !k.Bool("features.rate_limit") {
		t.Fatalf("unexpected boolean config values")
	}
}
{% endhighlight %}

รันทดสอบพร้อม race detector:

{% highlight shell %}
go test -v -race ./...
{% endhighlight %}

## เปรียบเทียบแนวทางการใช้งานกับไลบรารียอดนิยม

| คุณสมบัติ | `knadh/koanf` v2 | `spf13/viper` |
| --- | --- | --- |
| สถาปัตยกรรม | Modular แยก Core / Provider / Parser | Monolithic รวม provider ในตัวหลัก |
| Global State | ไม่มี (สร้างแยกได้อิสระ) | มี global instance เป็นค่าเริ่มต้น |
| Case Sensitivity | Case-sensitive ตรงตามจริง | ปกติ lowercase อัตโนมัติ (อาจชน key ชื่อคล้ายกัน) |
| Custom Delimiter | เลือกได้อิสระ (`.`, `/`, ฯลฯ) | ใช้ `.` เป็นหลัก |
| Env Testing | รองรับ `EnvironFunc` ใน `env/v2` | มักต้องพึ่ง `t.Setenv` / `os.Setenv` |

## สรุป

`knadh/koanf` เป็นตัวเลือกที่ลงตัวมากสำหรับงาน Go ยุคใหม่ที่ต้องการความเรียบง่าย ควบคุม dependency ได้สะอาด และทดสอบได้แบบ deterministic:

- **เริ่มต้นไว**: แยกแค่ `koanf/v2` + provider/parser ที่ใช้จริง
- **ลำดับชัดเจน**: วางชั้น `confmap` -> `file` -> `env/v2` -> `basicflag` ตามลำดับการเรียก `Load`
- **ปลอดภัยใน Production**: ใช้ `StrictMerge` ดัก type conflict และจับคู่ `file.Watch` กับ `atomic.Pointer` เพื่อทำ Live Reload แบบไร้ data race
