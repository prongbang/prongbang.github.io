---
layout: post
title: "[Flutter] จัดการฐานข้อมูล SQLite แบบ Type-Safe และ Reactive ด้วย Drift"
short_description: "แนะนำ simolus3/drift ไลบรารี SQLite สำหรับ Dart และ Flutter ที่เช็ก Type ตอน Compile-Time รองรับ Reactive Stream, Join, Foreign Key, Migration และ Unit Test ด้วย NativeDatabase.memory()"
date: 2026-12-17 09:00:00 +0700
categories: [flutter]
tags: [flutter]
cover_image: /assets/images/flutter/12.png
author: "Devไปวันๆ"
---

เวลาพัฒนาแอป Flutter ที่ต้องเก็บข้อมูลแบบ Relational ลงเครื่อง (Local Persistence) หลายคนมักเริ่มต้นจาก `sqflite` แล้วต้องมานั่งเขียน SQL string เอง แปลง `Map<String, dynamic>` กลับเป็น Model เอง และต้องคอยเรียก `setState` หรือ reload ข้อมูลใหม่ทุกครั้งที่มีการ insert/update/delete

`Drift` (ชื่อเดิมคือ Moor) เป็นไลบรารีจัดการฐานข้อมูล SQLite สำหรับ Dart และ Flutter ที่ออกแบบมาเพื่อแก้ปัญหาเหล่านี้โดยเฉพาะ โดยให้ทั้ง **Compile-Time Type Safety**, **Reactive Stream (`.watch()`)** ที่ส่งข้อมูลใหม่อัตโนมัติเมื่อตารางเปลี่ยน และรองรับ SQL เต็มรูปแบบตั้งแต่ Join, Foreign Key, Transaction ไปจนถึง Schema Migration

Repository: [github.com/simolus3/drift](https://github.com/simolus3/drift)

## Drift คืออะไร

`Drift` สร้างครอบอยู่บน `sqlite3` พร้อมตัวช่วย generate โค้ดตอน compile-time ผ่าน `drift_dev` ทำให้เราเขียนคำสั่งฐานข้อมูลด้วยภาษา Dart หรือไฟล์ `.drift` (SQL) ได้อย่างปลอดภัยโดยไม่หลุด runtime error ง่าย ๆ

จุดเด่นที่ทำให้ Drift นิยมใช้ในแอป Flutter ขนาดกลางถึงใหญ่:

- **Compile-Time Type Safety**: สร้าง Data Class และ Companion Class ให้อัตโนมัติจาก Table definition ลดโอกาสพิมพ์ชื่อคอลัมน์หรือ type ผิด
- **Reactive Queries**: เปลี่ยน query ใด ๆ ให้เป็น `Stream` ด้วย `.watch()` ไม่ว่าจะเป็น query ตารางเดียวหรือ `join` หลายตาราง เมื่อข้อมูลในตารางที่เกี่ยวข้องเปลี่ยน UI ก็อัปเดตตามทันที
- **ยืดหยุ่นทั้ง Dart API และ SQL**: ใช้ Fluent Dart API สำหรับ query ทั่วไป หรือเขียน SQL แท้ ๆ (รวมถึง CTE, Window Functions) ในไฟล์ `.drift` แล้วให้ Drift generate method ที่ type-safe ออกมาให้
- **Schema Migration และ Foreign Key**: มี `MigrationStrategy` สำหรับจัดการ `onCreate`, `onUpgrade`, `beforeOpen` รวมถึงเครื่องมือ dump schema และสร้าง step-by-step migration
- **ทดสอบง่ายมาก**: แค่ส่ง `NativeDatabase.memory()` เข้า constructor ก็รัน unit test กับ SQLite จริงใน RAM ได้ทันทีโดยไม่ต้อง mock

## ติดตั้งและตั้งค่าโปรเจค

ตัวอย่างด้านล่างทดสอบจริงกับ Dart SDK `3.13.4`, `drift` เวอร์ชัน `2.36.0`, `sqlite3` เวอร์ชัน `3.9.3`, `drift_dev` เวอร์ชัน `2.36.0` และ `build_runner` เวอร์ชัน `2.17.2`

ติดตั้ง package สำหรับโปรเจค Dart (หรือเปลี่ยน `dart` เป็น `flutter` เมื่อใช้ในแอป Flutter):

{% highlight shell %}
dart pub add drift sqlite3
dart pub add -d drift_dev build_runner test
{% endhighlight %}

ไฟล์ `pubspec.yaml` ที่ได้จะมี dependency หลักดังนี้:

{% highlight yaml %}
dependencies:
  drift: ^2.36.0
  sqlite3: ^3.9.3

dev_dependencies:
  build_runner: ^2.17.2
  drift_dev: ^2.36.0
  test: ^1.34.0
{% endhighlight %}

หมายเหตุ: `sqlite3` เวอร์ชันใหม่ใช้ Dart native hooks (`code_assets`) ในตัว ทำให้รันบน macOS, Linux, Windows และ Flutter ได้สะดวกขึ้นโดยแทบไม่ต้องไล่ตั้งค่า native binary แยกเอง

## ออกแบบ Table, Foreign Key และ Database Class

หัวใจสำคัญที่ช่วยให้โค้ดทดสอบได้ง่ายคือการเปิด constructor ของ `AppDatabase` ให้รับ `QueryExecutor` (`AppDatabase(super.e)`) แทนการ hardcode path ไว้ข้างใน

สร้างไฟล์ `lib/database.dart`:

{% highlight dart %}
import 'package:drift/drift.dart';

part 'database.g.dart';

class Categories extends Table {
  IntColumn get id => integer().autoIncrement()();
  TextColumn get name => text().withLength(min: 1, max: 50).unique()();
}

class Tasks extends Table {
  IntColumn get id => integer().autoIncrement()();
  TextColumn get title => text().withLength(min: 1, max: 120)();
  BoolColumn get completed => boolean().withDefault(const Constant(false))();
  IntColumn get categoryId =>
      integer().nullable().references(Categories, #id, onDelete: KeyAction.cascade)();
  DateTimeColumn get createdAt => dateTime().withDefault(currentDateAndTime)();
}

class TaskWithCategory {
  final Task task;
  final Category? category;

  const TaskWithCategory({required this.task, this.category});
}

@DriftDatabase(tables: [Categories, Tasks])
class AppDatabase extends _$AppDatabase {
  AppDatabase(super.e);

  @override
  int get schemaVersion => 1;

  @override
  MigrationStrategy get migration {
    return MigrationStrategy(
      onCreate: (Migrator m) async {
        await m.createAll();
      },
      beforeOpen: (details) async {
        await customStatement('PRAGMA foreign_keys = ON');
      },
    );
  }

  Future<int> createCategory(String name) {
    return into(categories).insert(CategoriesCompanion.insert(name: name));
  }

  Future<int> createTask({required String title, int? categoryId}) {
    return into(tasks).insert(
      TasksCompanion.insert(
        title: title,
        categoryId: Value(categoryId),
      ),
    );
  }

  Future<bool> toggleTask(int id, bool completed) async {
    final affected = await (update(tasks)..where((t) => t.id.equals(id)))
        .write(TasksCompanion(completed: Value(completed)));
    return affected > 0;
  }

  Stream<List<TaskWithCategory>> watchTasksWithCategory() {
    final query = select(tasks).join([
      leftOuterJoin(categories, categories.id.equalsExp(tasks.categoryId)),
    ])
      ..orderBy([OrderingTerm.asc(tasks.id)]);

    return query.watch().map((rows) {
      return rows
          .map(
            (row) => TaskWithCategory(
              task: row.readTable(tasks),
              category: row.readTableOrNull(categories),
            ),
          )
          .toList();
    });
  }
}
{% endhighlight %}

รายละเอียดสำคัญในโค้ดชุดนี้:

- **`TasksCompanion.insert(...)`**: Drift แยกข้อมูลระหว่าง `Task` (ข้อมูลที่อ่านออกมา) กับ `TasksCompanion` (ข้อมูลสำหรับ insert/update) ทำให้ field ที่มี default อย่าง `id`, `completed` หรือ `createdAt` ไม่จำเป็นต้องส่งค่าเข้าไปตอนสร้าง หรือใช้ `Value(...)` เพื่อระบุเฉพาะ field ที่ต้องการแก้ตอน update
- **`beforeOpen` + `PRAGMA foreign_keys = ON`**: SQLite ปิดการทำงานของ Foreign Key เป็นค่าเริ่มต้นทุกครั้งที่เปิด connection ใหม่ การเปิด `PRAGMA foreign_keys = ON` ใน `beforeOpen` จะทำให้ `onDelete: KeyAction.cascade` ทำงานจริงเมื่อลบ `Category`

## สร้างโค้ดด้วย build_runner

รัน `build_runner` เพื่อสร้างไฟล์ `lib/database.g.dart` จาก schema ที่ประกาศไว้:

{% highlight shell %}
dart run build_runner build
{% endhighlight %}

หากกำลังพัฒนาและแก้ไข schema บ่อย ๆ สามารถใช้โหมด watch เพื่อ regenerate อัตโนมัติเมื่อไฟล์เปลี่ยน:

{% highlight shell %}
dart run build_runner watch
{% endhighlight %}

## Reactive Stream กับ Join ทำงานอย่างไร

ในเมธอด `watchTasksWithCategory()` เราใช้ `select(tasks).join([leftOuterJoin(...)])` แล้วต่อด้วย `.watch()`

สิ่งที่น่าสนใจของ Drift คือระบบ **Table Tracking** ภายใน:

1. Query นี้มีการอ้างถึงทั้งตาราง `tasks` และ `categories`
2. ทันทีที่มีการ `insert`, `update` หรือ `delete` บนตารางใดตารางหนึ่งในสองตารางนี้ Drift จะ re-run query และส่ง `List<TaskWithCategory>` ชุดใหม่เข้า Stream อัตโนมัติ
3. ในฝั่ง Flutter UI จึงสามารถนำ `db.watchTasksWithCategory()` ไปผูกกับ `StreamBuilder` หรือ `StreamProvider` (Riverpod) ได้เลยโดยไม่ต้องคอยยิง event refresh เอง

## ทดสอบ Database แบบเร็วและแยกอิสระด้วย NativeDatabase.memory()

ข้อดีของการรับ `QueryExecutor` ผ่าน constructor คือเราสามารถสร้างฐานข้อมูลในหน่วยความจำด้วย `NativeDatabase.memory()` สำหรับแต่ละ test case ได้เลย

สร้างไฟล์ `test/database_test.dart`:

{% highlight dart %}
import 'package:blog_verify_dart_drift/database.dart';
import 'package:drift/native.dart';
import 'package:test/test.dart';

void main() {
  late AppDatabase db;

  setUp(() {
    db = AppDatabase(NativeDatabase.memory());
  });

  tearDown(() async {
    await db.close();
  });

  test('creates tasks with category and reacts to updates via stream', () async {
    final workId = await db.createCategory('Work');

    final future = expectLater(
      db.watchTasksWithCategory(),
      emitsInOrder([
        isEmpty,
        predicate<List<TaskWithCategory>>(
          (items) =>
              items.length == 1 &&
              items.first.task.title == 'Write Drift blog post' &&
              items.first.category?.name == 'Work' &&
              !items.first.task.completed,
        ),
        predicate<List<TaskWithCategory>>(
          (items) => items.length == 1 && items.first.task.completed,
        ),
      ]),
    );

    await pumpEventQueue();
    final taskId = await db.createTask(
      title: 'Write Drift blog post',
      categoryId: workId,
    );

    await pumpEventQueue();
    final updated = await db.toggleTask(taskId, true);
    expect(updated, isTrue);

    await future;
  });

  test('joins category name and enforces foreign key cascade delete', () async {
    final workId = await db.createCategory('Engineering');
    await db.createTask(title: 'Setup build_runner', categoryId: workId);

    final initial = await db.watchTasksWithCategory().first;
    expect(initial, hasLength(1));
    expect(initial.first.category?.name, 'Engineering');

    await (db.delete(db.categories)..where((c) => c.id.equals(workId))).go();

    final afterDelete = await db.watchTasksWithCategory().first;
    expect(afterDelete, isEmpty);
  });
}
{% endhighlight %}

ข้อสังเกตจากการทดสอบจริงใน stream test:

- สร้าง category (`workId`) **ก่อน** เริ่ม `expectLater(db.watchTasksWithCategory(), ...)` เพราะถ้าสร้าง category หลังจาก subscribe stream แล้ว ตัว join stream จะ emit `[]` เพิ่มอีกรอบตอนที่ตาราง `categories` เปลี่ยน
- ใช้ `await pumpEventQueue()` เพื่อให้ event loop ประมวลผล emission ของ stream ทีละจังหวะอย่างแม่นยำ

รันตรวจสอบ static analysis และ unit test:

{% highlight shell %}
dart analyze && dart test
{% endhighlight %}

ผลลัพธ์ที่ได้คือผ่านทั้ง analysis และ test ทั้งหมดโดยไม่ต้องพึ่ง emulator หรือ device จริง:

{% highlight text %}
Analyzing blog-verify-dart-drift...
No issues found!
+2: All tests passed!
{% endhighlight %}

## การเชื่อมต่อในแอป Flutter จริงด้วย drift_flutter

เมื่อนำ `AppDatabase` ไปใช้งานจริงในแอป Flutter สามารถเพิ่ม `drift_flutter` และ `path_provider` เพื่อเปิดไฟล์ฐานข้อมูลให้รองรับทั้ง Android, iOS, Desktop และ Web:

{% highlight shell %}
flutter pub add drift_flutter path_provider
{% endhighlight %}

จากนั้นสร้าง `AppDatabase` ด้วย `driftDatabase(name: 'my_app_db')` แทน `NativeDatabase.memory()`:

{% highlight dart %}
import 'package:drift_flutter/drift_flutter.dart';

final db = AppDatabase(driftDatabase(name: 'my_app_db'));
{% endhighlight %}

เพียงเท่านี้โค้ด query, migration และ unit test ทั้งหมดก็ใช้ร่วมกันระหว่างแอป Flutter และ test suite ได้ทันที

## สรุป

`Drift` เหมาะมากสำหรับโปรเจค Dart และ Flutter ที่ต้องการเก็บข้อมูลแบบ Relational อย่างเป็นระบบ จุดแข็งที่สุดคือการผสาน **Type Safety ตอน Compile-Time**, **Reactive Stream สำหรับ UI**, และ **ความง่ายในการเขียน Unit Test ผ่าน `NativeDatabase.memory()`** เข้าด้วยกัน ช่วยลดบั๊กเรื่อง SQL และทำให้โครงสร้างข้อมูลของแอปดูแลต่อได้ง่ายในระยะยาว

ดูเอกสารเพิ่มเติมได้ที่ [drift.simonbinder.eu](https://drift.simonbinder.eu)
