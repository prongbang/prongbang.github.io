---
layout: post
title: "[Flutter] ฐานข้อมูล NoSQL ความเร็วสูงและปลอดภัยข้าม Isolate ด้วย Hive CE (แทน Hive เดิม)"
short_description: "เจาะลึก hive_ce (v2.26.7) และ hive_ce_generator (v1.13.2) ฐานข้อมูล NoSQL แบบ Pure Dart ที่สานต่อ Hive v2 พร้อมฟีเจอร์ใหม่ @GenerateAdapters ลด Boilerplate, schema YAML, HiveRegistrar, AES-256 Encryption, LazyBox และ IsolatedHive ทดสอบจริงด้วย Dart 3.13.4"
date: 2026-12-27 11:40:00 +0700
categories: [flutter]
tags: [flutter]
cover_image: /assets/images/flutter/15.png
author: "Devไปวันๆ"
---

หลายคนที่เป็นสาย Flutter/Dart คงคุ้นเคยกับ **`Hive`** ในฐานะฐานข้อมูล NoSQL แบบ Key-Value ที่เร็วมากและไม่ต้องพึ่ง Native Dependency แต่หลังจากแพ็กเกจ `hive` v2 ต้นฉบับหยุดการพัฒนาไปเป็นเวลานาน และเกิดปัญหาเมื่อใช้งานร่วมกับ Dart 3 รวมถึงความเสี่ยงเรื่องข้อมูลพังเวลาเขียนข้าม Isolate (เช่น Background Task / Push Notification) ชุมชนนักพัฒนาจึงรวมตัวกันสร้าง **`Hive CE` (Community Edition)** ขึ้นมาเพื่อสานต่อและยกระดับให้พร้อมใช้งานจริงในยุคปัจจุบัน

**`hive_ce`** (`IO-Design-Team/hive_ce`) ใช้ Binary Format เดียวกับ `hive` v2 ทำให้สามารถ **ย้ายจาก `hive` เดิมมาได้โดยไม่เสียข้อมูลเดิมของผู้ใช้** แถมยังเพิ่มฟีเจอร์สำคัญอย่าง **`@GenerateAdapters`** ที่ลด Boilerplate การเขียน `@HiveType`/`@HiveField` ทีละคลาส, สร้างไฟล์ Schema YAML ไว้คุม `typeId` อัตโนมัติ, **`HiveRegistrar`** ลงทะเบียน Adapter ทั้งหมดในบรรทัดเดียว, **`IsolatedHive`** ที่ปลอดภัยเมื่อใช้งานข้าม Isolate และรองรับ WebAssembly (WASM)

Repository: [github.com/IO-Design-Team/hive_ce](https://github.com/IO-Design-Team/hive_ce) | pub.dev: [pub.dev/packages/hive_ce](https://pub.dev/packages/hive_ce)

## Hive CE ต่างจาก Hive v2 เดิมอย่างไร

| ความสามารถ | `hive` v2 (เดิม — หยุดพัฒนา) | `hive_ce` (`v2.26.7`) |
| --- | --- | --- |
| **การบำรุงรักษา & Dart 3** | หยุดอัปเดต มีปัญหา Dependency ชนกัน | **Active, รองรับ Dart 3+ และ Flutter WASM** |
| **Code Generation** | ต้องแปะ `@HiveType` และ `@HiveField` ทุก Model/Field | **มี `@GenerateAdapters` ประกาศรวมจุดเดียว พร้อมไฟล์ `.g.yaml` กัน `typeId` เลื่อน** |
| **ลงทะเบียน Adapters** | เรียก `Hive.registerAdapter(...)` ทีละตัว | **`Hive.registerAdapters()` จาก `hive_registrar.g.dart` บรรทัดเดียว** |
| **Multi-Isolate Safety** | เสี่ยง File Lock / Data Corruption | **มี `IsolatedHive` ทำงานผ่าน Dedicated Background Isolate** |
| **Built-in Types & Type ID** | ข้อมูลชนิด `Set`/`Duration` จำกัด, Type ID สูงสุด 223 | **รองรับ `Set`, `Duration` (ระดับ Microsecond) และ Type ID สูงถึง 65,439** |
| **DevTools Extension** | ไม่มี | **มี Hive CE Inspector เปิดดู/ค้นหาข้อมูลใน Box ผ่าน DevTools ได้** |

> **หมายเหตุเรื่อง License:** โค้ดดั้งเดิมก่อน commit `4eb0dbc7` ใช้ Apache-2.0 และส่วนที่พัฒนาเพิ่มภายหลังใช้ Permissive License ของผู้ดูแล `hive_ce` (ลักษณะคล้าย BSD 3-Clause)

## ติดตั้งและเตรียมโปรเจคทดสอบ

ตัวอย่างและ Unit Test ทั้งหมดในบทความนี้ทดสอบจริงกับ **Dart `3.13.4`**, **`hive_ce` `2.26.7`**, **`hive_ce_generator` `1.13.2`**, **`build_runner` `2.17.2`** และ **`test` `1.34.0`** ผ่าน `dart analyze` และ `dart test`

สำหรับโปรเจค **Flutter** ให้ติดตั้ง `hive_ce_flutter` เพิ่ม (แทน `hive_flutter`):

{% highlight shell %}
flutter pub add hive_ce hive_ce_flutter
flutter pub add --dev build_runner hive_ce_generator
{% endhighlight %}

ส่วนในโปรเจค **Pure Dart** (เช่น CLI, Backend หรือการรัน Unit Test) สามารถติดตั้งเฉพาะ `hive_ce` ได้ทันที:

{% highlight yaml %}
name: blog_verify_hive_ce
publish_to: none
environment:
  sdk: ^3.5.0

dependencies:
  hive_ce: ^2.26.7

dev_dependencies:
  build_runner: ^2.17.2
  hive_ce_generator: ^1.13.2
  test: ^1.34.0
{% endhighlight %}

## 1. สร้าง Model แบบ Plain Dart และ Gen Adapter ด้วย `@GenerateAdapters`

จุดเด่นที่สุดของ `hive_ce_generator` คือเรา **ไม่ต้องแก้ไขคลาส Model** ให้ผูกติดกับ Annotation ของ Database เลย จะเป็น Plain Dart Class, Enum, Freezed หรือแม้แต่คลาสจาก External Package ก็สามารถนำมา Gen Adapter รวมกันไว้ในไฟล์เดียวได้

เริ่มจากสร้างไฟล์ `lib/models/task_item.dart`:

{% highlight dart %}
enum TaskPriority { low, medium, high }

class TaskItem {
  final String id;
  final String title;
  final bool completed;
  final TaskPriority priority;
  final DateTime createdAt;

  const TaskItem({
    required this.id,
    required this.title,
    this.completed = false,
    this.priority = TaskPriority.medium,
    required this.createdAt,
  });

  TaskItem copyWith({
    String? title,
    bool? completed,
    TaskPriority? priority,
  }) {
    return TaskItem(
      id: id,
      title: title ?? this.title,
      completed: completed ?? this.completed,
      priority: priority ?? this.priority,
      createdAt: createdAt,
    );
  }
}
{% endhighlight %}

จากนั้นสร้างไฟล์รวมสเปคที่ `lib/hive/hive_adapters.dart`:

{% highlight dart %}
import 'package:hive_ce/hive_ce.dart';
import '../models/task_item.dart';

@GenerateAdapters([
  AdapterSpec<TaskPriority>(),
  AdapterSpec<TaskItem>(),
])
part 'hive_adapters.g.dart';
{% endhighlight %}

แล้วสั่งรัน `build_runner`:

{% highlight shell %}
dart run build_runner build
{% endhighlight %}

> **ข้อสังเกตจาก `build_runner 2.17.2`:** ปัจจุบันไม่ต้องใส่ Flag `--delete-conflicting-outputs` แล้ว เพราะ `build_runner` ถอดออกไปแล้ว (หากยังใส่อยู่จะขึ้น Warning `These options have been removed and were ignored: --delete-conflicting-outputs`)

เมื่อรันเสร็จจะได้ไฟล์ขึ้นมา 3 ไฟล์อัตโนมัติ:

1. **`lib/hive/hive_adapters.g.dart`** — โค้ด `TypeAdapter` สำหรับ `TaskPriority` และ `TaskItem`
2. **`lib/hive/hive_adapters.g.yaml`** — Schema เก็บ `typeId` และ `index` ของทุก Field (**ควร Commit ขึ้น Git** เพื่อป้องกัน `typeId` หรือลำดับ Field เลื่อนเมื่อแก้ไข Model ในอนาคต)
3. **`lib/hive/hive_registrar.g.dart`** — Extension สำหรับลงทะเบียน Adapter ทั้งหมดในครั้งเดียวทั้ง `Hive` และ `IsolatedHive`

ตัวอย่างไฟล์ `lib/hive/hive_adapters.g.yaml` ที่ได้จริง:

{% highlight yaml %}
# Generated by Hive CE
# Manual modifications may be necessary for certain migrations
# Check in to version control
nextTypeId: 2
types:
  TaskPriority:
    typeId: 0
    nextIndex: 3
    fields:
      low:
        index: 0
      medium:
        index: 1
      high:
        index: 2
  TaskItem:
    typeId: 1
    nextIndex: 5
    fields:
      id:
        index: 0
      title:
        index: 1
      completed:
        index: 2
      priority:
        index: 3
      createdAt:
        index: 4
{% endhighlight %}

และ `lib/hive/hive_registrar.g.dart` ที่สร้างทั้ง `HiveRegistrar` และ `IsolatedHiveRegistrar` ให้พร้อมใช้งาน:

{% highlight dart %}
extension HiveRegistrar on HiveInterface {
  void registerAdapters() {
    registerAdapter(TaskItemAdapter());
    registerAdapter(TaskPriorityAdapter());
  }
}

extension IsolatedHiveRegistrar on IsolatedHiveInterface {
  void registerAdapters() {
    registerAdapter(TaskItemAdapter());
    registerAdapter(TaskPriorityAdapter());
  }
}
{% endhighlight %}

## 2. การใช้งาน `Box`, `watch()` และ `LazyBox`

เมื่อมี `hive_registrar.g.dart` แล้ว การเริ่มต้นใช้งานในแอป Flutter หรือ Dart ทำได้ในไม่กี่บรรทัด (ควรเรียก `Hive.registerAdapters()` **เพียงครั้งเดียว** ตอนเปิดแอปหรือใน `setUpAll` ของเทสต์ เพราะถ้าเรียกซ้ำจะเจอ `HiveError: There is already a TypeAdapter for typeId ...`):

{% highlight dart %}
import 'package:hive_ce/hive_ce.dart';
import 'hive/hive_registrar.g.dart';
import 'models/task_item.dart';

// 1) Initialization (ใน Flutter ใช้ await Hive.initFlutter())
Hive
  ..init('./data')
  ..registerAdapters();

// 2) Basic CRUD กับ Box<T> (โหลดค่าทั้งหมดไว้ใน Memory เพื่ออ่านเร็วระดับ O(1))
final box = await Hive.openBox<TaskItem>('tasks');
await box.put(
  't-1',
  TaskItem(
    id: 't-1',
    title: 'Migrate legacy Hive to hive_ce',
    priority: TaskPriority.high,
    createdAt: DateTime.utc(2026, 12, 27, 10, 30, 0),
  ),
);

final current = box.get('t-1');
if (current != null) {
  await box.put('t-1', current.copyWith(completed: true));
}

// 3) Reactive Stream ด้วย watch()
final settings = await Hive.openBox<String>('settings');
final sub = settings.watch(key: 'theme').listen((event) {
  print('changed: key=${event.key}, value=${event.value}, deleted=${event.deleted}');
});
await settings.put('theme', 'dark');
await settings.delete('theme');
await sub.cancel();

// 4) LazyBox สำหรับข้อมูลขนาดใหญ่ที่ไม่ต้องการโหลดเข้า RAM ทั้งหมดพร้อมกัน
final archive = await Hive.openLazyBox<TaskItem>('archive_tasks');
await archive.put('old-1', task);
final item = await archive.get('old-1'); // อ่านจากดิสก์เฉพาะ key ที่ร้องขอ
{% endhighlight %}

## 3. เข้ารหัสข้อมูลสำคัญด้วย AES-256 (`HiveAesCipher`)

สำหรับข้อมูลที่มีความอ่อนไหว เช่น API Token, Session หรือ Cache ส่วนตัว `hive_ce` รองรับการเข้ารหัสระดับ **AES-256** ในตัวด้วย `HiveAesCipher` โดยสามารถสร้างคีย์ 256-bit ด้วย `Hive.generateSecureKey()` (ในแอปจริงควรเก็บคีย์นี้ไว้ใน `flutter_secure_storage` / Keychain / Keystore):

{% highlight dart %}
final key = Hive.generateSecureKey();

// เปิด Box แบบเข้ารหัส
final encrypted = await Hive.openBox<String>(
  'secrets',
  encryptionCipher: HiveAesCipher(key),
);
await encrypted.put('api_token', 'sk_live_example_12345');
await encrypted.close();

// หากเปิดด้วยคีย์ที่ผิด จะโยน HiveError ออกมาทันที
final wrongKey = Hive.generateSecureKey();
await Hive.openBox<String>(
  'secrets',
  encryptionCipher: HiveAesCipher(wrongKey),
); // throws HiveError
{% endhighlight %}

## 4. `IsolatedHive` — ใช้งานข้าม Isolate อย่างปลอดภัย

หากแอปของคุณมี Background Worker (เช่น `workmanager`), Push Notification Handler หรือ Desktop Multi-Window การใช้ `Hive` ปกติอาจเกิดปัญหา File Lock หรือข้อมูลเสียหายได้ `hive_ce` จึงแยก API **`IsolatedHive`** ออกมาเพื่อส่งคำสั่งอ่าน/เขียนทั้งหมดผ่าน Dedicated Background Isolate:

{% highlight dart %}
// ใน Flutter แนะนำให้ใช้ IsolatedHive.initFlutter() จากแพ็กเกจ hive_ce_flutter
// เพื่อตั้งค่า IsolateNameServer ให้อัตโนมัติ
await IsolatedHive.initFlutter();
IsolatedHive.registerAdapters();

final isoBox = await IsolatedHive.openBox<TaskItem>('iso_tasks');
await isoBox.put(
  'main-1',
  TaskItem(
    id: 'main-1',
    title: 'Written from main isolate',
    createdAt: DateTime.utc(2026, 12, 27),
  ),
);
final saved = await isoBox.get('main-1');
{% endhighlight %}

> **ข้อควรระวังสำคัญจากการทดสอบจริง:** หากเรียกใช้ `IsolatedHive.init(path)` ใน Pure Dart **โดยไม่ส่ง `IsolateNameServer` เข้าไปด้วย** ตัว `hive_ce` จะพิมพ์คำเตือน:
>
> `WARNING: HIVE MULTI-ISOLATE RISK DETECTED — Using IsolatedHive without an IsolateNameServer is unsafe.`
>
> ดังนั้นในแอป Flutter ให้ใช้ **`IsolatedHive.initFlutter()`** จาก `hive_ce_flutter` เสมอ ส่วนใน Pure Dart หรือ Backend ควร Implement และส่ง `IsolateNameServer` ของตัวเองเข้าไปเพื่อให้ทุก Isolate คุยกับ Background Worker ตัวเดียวกันจริง ๆ

## 5. แนวทางย้ายจาก `hive` v2 เดิมมา `hive_ce`

1. เปลี่ยน Dependency ใน `pubspec.yaml`:
   - `hive` → `hive_ce`
   - `hive_flutter` → `hive_ce_flutter`
   - `hive_generator` → `hive_ce_generator`
2. เปลี่ยน Import ทั้งโปรเจค:
   - `package:hive/hive.dart` → `package:hive_ce/hive_ce.dart`
   - `package:hive_flutter/hive_flutter.dart` → `package:hive_ce_flutter/hive_ce_flutter.dart`
3. ค่อย ๆ ย้าย Model มาใช้ `@GenerateAdapters` ใน `lib/hive/hive_adapters.dart` พร้อม Commit ไฟล์ `hive_adapters.g.yaml` ขึ้น Git เพื่อคง `typeId` เดิมไว้ให้ผู้ใช้เก่าไม่เสียข้อมูล
4. หากมี Background Task ที่แตะ Box เดียวกัน ให้เปลี่ยนมาใช้ `IsolatedHive.initFlutter()` แทน

## ผลลัพธ์การทดสอบจริง

ทดสอบครบทั้ง 5 เคส (`Box CRUD + persistence`, `watch()`, `LazyBox`, `AES-256 encryption + wrong key`, และ `IsolatedHive`) ผ่าน `dart analyze` และ `dart test -r expanded`:

{% highlight text %}
Analyzing blog-verify-hive-ce...
No issues found!
00:00 +0: test/hive_ce_test.dart: Box CRUD and persistence with @GenerateAdapters
00:00 +1: test/hive_ce_test.dart: watch() emits BoxEvent on put and delete
00:00 +2: test/hive_ce_test.dart: LazyBox reads large objects on demand
00:00 +3: test/hive_ce_test.dart: AES-256 encrypted box protects sensitive data
00:00 +4: test/hive_ce_test.dart: IsolatedHive shares box safely across isolates
00:00 +5: All tests passed!
{% endhighlight %}

## สรุป

`hive_ce` เป็นตัวเลือกที่ลงตัวมากสำหรับโปรเจค Dart/Flutter ที่ต้องการ **NoSQL Local Cache / Key-Value Storage** ที่เร็ว, น้ำหนักเบา, ทำงานได้บนทุกแพลตฟอร์มรวมถึง WebAssembly (WASM) และไม่ต้องเสี่ยงกับแพ็กเกจ `hive` เดิมที่หยุดพัฒนาไปแล้ว โดยเฉพาะ **`@GenerateAdapters` + `hive_adapters.g.yaml`** ที่ทำให้ Model สะอาดขึ้นและจัดการ Migration ง่ายกว่าเดิมมาก
