---
layout: post
title: "[Flutter] จัดการ State และ Async Data ใน Flutter ยุคใหม่ด้วย Riverpod 3"
short_description: "แนะนำ rrousselGit/riverpod เวอร์ชัน 3 สำหรับจัดการ State ใน Flutter และ Dart แบบ Compile-Safe ใช้งาน Notifier และ AsyncNotifier ผ่าน @riverpod, Auto Retry, Ref.mounted, Pause/Resume Listener และทดสอบด้วย ProviderContainer.test()"
date: 2026-12-19 19:05:00 +0700
categories: [flutter]
tags: [flutter]
cover_image: /assets/images/flutter/13.png
author: "Devไปวันๆ"
---

เวลาพัฒนาแอป Flutter ที่มีทั้งข้อมูลแบบ Synchronous ในหน้าจอ (เช่น Filter, Form State) และข้อมูลแบบ Asynchronous จาก API หรือฐานข้อมูล หลายคนมักเริ่มจาก `StatefulWidget` หรือ `ChangeNotifier` แล้วพอโปรเจคโตขึ้นก็เริ่มเจอปัญหา Provider ผูกติดกับ `BuildContext`, ลืมจัดการ Loading/Error state, Async gap หลัง `await` หรือเขียน Unit Test แล้วต้องคอยตาม dispose `ProviderContainer` เองทุกเทส

`Riverpod` (`rrousselGit/riverpod`) เป็น State Management และ Reactive Caching Framework สำหรับ Dart และ Flutter ที่ออกแบบมาให้ **Compile-Safe**, ไม่ผูกติดกับ Widget Tree และทดสอบได้ง่าย ล่าสุดใน **Riverpod 3** ได้ปรับ API ให้กระชับขึ้นมาก พร้อมฟีเจอร์สำคัญอย่าง **Automatic Retry**, **`Ref.mounted`**, **Pause/Resume Listeners** และ **`ProviderContainer.test()`**

Repository: [github.com/rrousselGit/riverpod](https://github.com/rrousselGit/riverpod)

## Riverpod 3 มีอะไรใหม่และน่าสนใจ

แนวคิดของ Riverpod คือแยก State และ Business Logic ออกจาก UI อย่างชัดเจน แต่ยังคง Reactive เมื่อ dependency เปลี่ยน โดยใน Riverpod 3 (ทดสอบบน `riverpod` / `flutter_riverpod` เวอร์ชัน `3.5.0`) มีจุดเด่นที่ช่วยให้โค้ดสะอาดและปลอดภัยขึ้นดังนี้

- **รวม `Notifier`, `AsyncNotifier` และ `Ref` ให้เรียบง่าย**: ตัดความซ้ำซ้อนของ `AutoDisposeNotifier` / `FamilyNotifier` รวมถึง subclass อย่าง `FutureProviderRef` ออกไป เหลือ `Ref` ตัวเดียวที่ใช้งานเหมือนกันทุกจุด ส่วน `StateProvider`, `StateNotifierProvider` และ `ChangeNotifierProvider` ถูกจัดเป็น legacy
- **Automatic Retry พร้อม Exponential Backoff**: ถ้า Provider โหลดข้อมูลไม่สำเร็จ (เช่น เน็ตสะดุดชั่วคราว) Riverpod จะ retry ให้อัตโนมัติ โดยค่าเริ่มต้นเริ่มที่ `200ms` แล้วเพิ่มเป็น 2 เท่าสูงสุด `6.4` วินาที และสามารถเขียนฟังก์ชัน `retry` กำหนดเงื่อนไขหยุดเองได้
- **ตรวจสอบ Lifecycle ด้วย `Ref.mounted`**: คล้าย `BuildContext.mounted` ใน Flutter ใช้เช็กหลัง `await` ว่า Provider ยังไม่ถูก dispose ก่อนอัปเดต state หรือคืนค่า
- **Pause / Resume Listeners อัตโนมัติ**: เมื่อ Widget หลุดออกจากหน้าจอหรือไม่มีผู้ใช้งาน Listener สามารถหยุดชั่วคราวและกลับมาทำงานต่ออัตโนมัติ ช่วยประหยัดทรัพยากร
- **Testing API ที่สั้นลงชัดเจน**: มี `ProviderContainer.test()` ที่จัดการ `dispose()` ให้อัตโนมัติหลังจบเทส, `overrideWithBuild` สำหรับ mock เฉพาะ `build()` ของ Notifier และ `tester.container()` สำหรับดึง `ProviderContainer` ใน Widget Test
- **ฟีเจอร์เสริม (Experimental)**: Riverpod 3 ยังเปิดแนวทาง **Offline Persistence** ผ่าน `riverpod_sqflite` (`JsonSqFliteStorage`) และ **Mutations** สำหรับติดตามสถานะ side-effect บน UI อีกด้วย

## ติดตั้งและเตรียมโปรเจค

ตัวอย่างทั้งหมดในบทความนี้ทดสอบจริงกับ Flutter `3.47.5`, Dart SDK `3.13.4`, `flutter_riverpod` เวอร์ชัน `3.5.0`, `riverpod_annotation` เวอร์ชัน `4.0.8`, `riverpod_generator` เวอร์ชัน `4.0.10` และ `build_runner` เวอร์ชัน `2.17.2`

สร้างโปรเจค Flutter แล้วเพิ่ม package ที่จำเป็น:

{% highlight shell %}
flutter create riverpod3_demo
cd riverpod3_demo
flutter pub add flutter_riverpod riverpod_annotation
flutter pub add --dev riverpod_generator build_runner
{% endhighlight %}

ใน `pubspec.yaml` จะได้ dependency หลักประมาณนี้:

{% highlight yaml %}
dependencies:
  flutter:
    sdk: flutter
  flutter_riverpod: ^3.5.0
  riverpod_annotation: ^4.0.8

dev_dependencies:
  flutter_test:
    sdk: flutter
  riverpod_generator: ^4.0.10
  build_runner: ^2.17.2
{% endhighlight %}

## ออกแบบ State ด้วย `@riverpod`, `Ref.mounted` และ Custom `retry`

มาลองสร้างระบบจัดการรายการงาน (`TaskList`) ที่รวมทั้ง Repository, Filter แบบ synchronous, รายการงานแบบ asynchronous พร้อม retry เฉพาะกรณี และ Derived Provider ที่กรองข้อมูลให้อัตโนมัติ

สร้างไฟล์ `lib/task_state.dart`:

{% highlight dart %}
import 'package:riverpod_annotation/riverpod_annotation.dart';

part 'task_state.g.dart';

enum TaskFilter { all, pending, completed }

class Task {
  const Task({
    required this.id,
    required this.title,
    this.completed = false,
  });

  final String id;
  final String title;
  final bool completed;

  Task copyWith({String? id, String? title, bool? completed}) {
    return Task(
      id: id ?? this.id,
      title: title ?? this.title,
      completed: completed ?? this.completed,
    );
  }

  @override
  bool operator ==(Object other) =>
      identical(this, other) ||
      other is Task &&
          runtimeType == other.runtimeType &&
          id == other.id &&
          title == other.title &&
          completed == other.completed;

  @override
  int get hashCode => Object.hash(id, title, completed);
}

class TaskRepository {
  final List<Task> _tasks = [
    const Task(id: '1', title: 'อัปเกรดเป็น Riverpod 3'),
    const Task(id: '2', title: 'เขียน Unit Test ด้วย ProviderContainer.test', completed: true),
  ];

  Future<List<Task>> fetchTasks() async {
    await Future<void>.delayed(const Duration(milliseconds: 20));
    return List.unmodifiable(_tasks);
  }

  Future<Task> addTask(String title) async {
    await Future<void>.delayed(const Duration(milliseconds: 10));
    final trimmed = title.trim();
    if (trimmed.isEmpty) {
      throw ArgumentError('ชื่อ Task ต้องไม่ว่าง');
    }
    final task = Task(
      id: DateTime.now().microsecondsSinceEpoch.toString(),
      title: trimmed,
    );
    _tasks.add(task);
    return task;
  }

  Future<void> toggleTask(String id) async {
    await Future<void>.delayed(const Duration(milliseconds: 10));
    final index = _tasks.indexWhere((t) => t.id == id);
    if (index != -1) {
      final current = _tasks[index];
      _tasks[index] = current.copyWith(completed: !current.completed);
    }
  }
}

Duration? _taskRetry(int retryCount, Object error) {
  if (error is ArgumentError || retryCount >= 3) {
    return null;
  }
  return Duration(milliseconds: 100 * (1 << retryCount));
}

@riverpod
TaskRepository taskRepository(Ref ref) {
  return TaskRepository();
}

@riverpod
class ActiveFilter extends _$ActiveFilter {
  @override
  TaskFilter build() => TaskFilter.all;

  void setFilter(TaskFilter filter) {
    state = filter;
  }
}

@Riverpod(retry: _taskRetry)
class TaskList extends _$TaskList {
  @override
  Future<List<Task>> build() async {
    final repo = ref.watch(taskRepositoryProvider);
    return repo.fetchTasks();
  }

  Future<void> addTask(String title) async {
    final repo = ref.read(taskRepositoryProvider);
    final previous = state.value ?? const <Task>[];

    state = await AsyncValue.guard(() async {
      final created = await repo.addTask(title);
      if (!ref.mounted) return previous;
      return [...previous, created];
    });
  }

  Future<void> toggleTask(String id) async {
    final repo = ref.read(taskRepositoryProvider);
    final previous = state.value ?? const <Task>[];

    state = await AsyncValue.guard(() async {
      await repo.toggleTask(id);
      if (!ref.mounted) return previous;
      return [
        for (final task in previous)
          if (task.id == id) task.copyWith(completed: !task.completed) else task,
      ];
    });
  }
}

@riverpod
AsyncValue<List<Task>> filteredTasks(Ref ref) {
  final tasksAsync = ref.watch(taskListProvider);
  final filter = ref.watch(activeFilterProvider);

  return tasksAsync.whenData((tasks) {
    return switch (filter) {
      TaskFilter.all => tasks,
      TaskFilter.pending => tasks.where((t) => !t.completed).toList(),
      TaskFilter.completed => tasks.where((t) => t.completed).toList(),
    };
  });
}
{% endhighlight %}

จากโค้ดด้านบนมีจุดที่ควรสังเกต 3 อย่าง:

1. **ฟังก์ชัน `_taskRetry`**: เมื่อคืนค่า `Duration` ระบบจะรอแล้ว retry ให้อัตโนมัติ แต่ถ้าเป็น error จาก validation (`ArgumentError`) หรือครบ 3 ครั้งแล้ว เราคืน `null` เพื่อหยุด retry ทันที
2. **`if (!ref.mounted) return previous;`**: ช่วยกันกรณีผู้ใช้ออกจากหน้าหรือ Provider ถูก dispose ระหว่างรอ `await repo.addTask(title)`
3. **`filteredTasks(Ref ref)`**: รับแค่ `Ref` โดยตรงไม่ต้องระบุ generic หรือ type ย่อยเหมือนเวอร์ชันเก่า และใช้ `.whenData(...)` แปลงข้อมูลเฉพาะตอนมี data แล้ว

จากนั้นรัน Code Generator เพื่อสร้างไฟล์ `lib/task_state.g.dart`:

{% highlight shell %}
dart run build_runner build
{% endhighlight %}

หมายเหตุ: ใน `build_runner` เวอร์ชัน `2.17.x` ไม่จำเป็นต้องส่ง `--delete-conflicting-outputs` แล้ว เพราะ option นี้ถูกถอดออกและระบบจัดการให้อัตโนมัติ

## เชื่อมต่อกับ Flutter UI ด้วย `ProviderScope` และ `ConsumerWidget`

นำ Provider ที่สร้างไว้มาใช้ใน `lib/main.dart` โดยครอบแอปด้วย `ProviderScope` และใช้ Dart 3 pattern matching (`switch (tasksAsync)`) แยกสถานะ `AsyncData`, `AsyncError` และ loading:

{% highlight dart %}
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';

import 'task_state.dart';

void main() {
  runApp(
    const ProviderScope(
      child: MaterialApp(home: TaskPage()),
    ),
  );
}

class TaskPage extends ConsumerWidget {
  const TaskPage({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final tasksAsync = ref.watch(filteredTasksProvider);
    final filter = ref.watch(activeFilterProvider);

    return Scaffold(
      appBar: AppBar(title: const Text('Riverpod 3 Tasks')),
      body: Column(
        children: [
          SegmentedButton<TaskFilter>(
            segments: const [
              ButtonSegment(value: TaskFilter.all, label: Text('ทั้งหมด')),
              ButtonSegment(value: TaskFilter.pending, label: Text('ค้างอยู่')),
              ButtonSegment(value: TaskFilter.completed, label: Text('เสร็จแล้ว')),
            ],
            selected: {filter},
            onSelectionChanged: (selection) {
              ref.read(activeFilterProvider.notifier).setFilter(selection.first);
            },
          ),
          Expanded(
            child: switch (tasksAsync) {
              AsyncData(:final value) => ListView.builder(
                  itemCount: value.length,
                  itemBuilder: (context, index) {
                    final task = value[index];
                    return CheckboxListTile(
                      value: task.completed,
                      title: Text(task.title),
                      onChanged: (_) =>
                          ref.read(taskListProvider.notifier).toggleTask(task.id),
                    );
                  },
                ),
              AsyncError(:final error) => Center(child: Text('เกิดข้อผิดพลาด: $error')),
              _ => const Center(child: CircularProgressIndicator()),
            },
          ),
        ],
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: () =>
            ref.read(taskListProvider.notifier).addTask('งานใหม่จาก UI'),
        child: const Icon(Icons.add),
      ),
    );
  }
}
{% endhighlight %}

## ทดสอบด้วย `ProviderContainer.test()`, `overrideWithBuild` และ `tester.container()`

จุดที่ประทับใจมากใน Riverpod 3 คือการเขียนเทสทั้ง Unit Test และ Widget Test ที่สั้นลงชัดเจนใน `test/widget_test.dart`:

{% highlight dart %}
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:riverpod3_demo/main.dart';
import 'package:riverpod3_demo/task_state.dart';

class FlakyRepository extends TaskRepository {
  int attempts = 0;

  @override
  Future<List<Task>> fetchTasks() async {
    attempts++;
    if (attempts == 1) {
      throw Exception('temporary network error');
    }
    return const [Task(id: '99', title: 'โหลดสำเร็จหลัง retry')];
  }
}

void main() {
  test('ActiveFilter updates state with ProviderContainer.test', () {
    final container = ProviderContainer.test();

    expect(container.read(activeFilterProvider), TaskFilter.all);
    container.read(activeFilterProvider.notifier).setFilter(TaskFilter.pending);
    expect(container.read(activeFilterProvider), TaskFilter.pending);
  });

  test('filteredTasks filters mocked TaskList via overrideWithBuild', () async {
    final container = ProviderContainer.test(
      overrides: [
        taskListProvider.overrideWithBuild(
          (ref, notifier) async => const [
            Task(id: '1', title: 'งานค้าง'),
            Task(id: '2', title: 'งานเสร็จ', completed: true),
          ],
        ),
      ],
    );

    final allTasks = await container.read(taskListProvider.future);
    expect(allTasks, hasLength(2));

    container.read(activeFilterProvider.notifier).setFilter(TaskFilter.completed);
    final filtered = container.read(filteredTasksProvider).requireValue;
    expect(filtered.map((t) => t.id), ['2']);
  });

  test('TaskList retries automatically on transient error', () async {
    final flakyRepo = FlakyRepository();
    final container = ProviderContainer.test(
      overrides: [
        taskRepositoryProvider.overrideWithValue(flakyRepo),
      ],
    );

    final sub = container.listen(taskListProvider, (_, _) {});
    await Future<void>.delayed(const Duration(milliseconds: 250));

    expect(flakyRepo.attempts, 2);
    expect(sub.read().requireValue.single.title, 'โหลดสำเร็จหลัง retry');
  });

  testWidgets('TaskPage renders tasks and adds new task', (tester) async {
    await tester.pumpWidget(
      const ProviderScope(
        child: MaterialApp(home: TaskPage()),
      ),
    );

    await tester.pumpAndSettle();
    expect(find.text('อัปเกรดเป็น Riverpod 3'), findsOneWidget);

    await tester.tap(find.byIcon(Icons.add));
    await tester.pumpAndSettle();

    expect(find.text('งานใหม่จาก UI'), findsOneWidget);
    expect(tester.container().read(taskListProvider).requireValue, hasLength(3));
  });
}
{% endhighlight %}

รันตรวจวิเคราะห์โค้ดและเทสทั้งหมด:

{% highlight shell %}
flutter analyze
flutter test
{% endhighlight %}

ผลลัพธ์ที่ได้จากการรันจริง:

{% highlight text %}
No issues found! (ran in 4.7s)
00:00 +4: All tests passed!
{% endhighlight %}

## ข้อควรระวังในการใช้งานจริง

- **กำหนด `retry` ให้เหมาะกับประเภท Error**: พฤติกรรมเริ่มต้นของ Riverpod 3 จะ retry ทุก error ด้วย exponential backoff ดังนั้น error ประเภท `401 Unauthorized`, `404 Not Found` หรือ validation error ควรคืนค่า `null` ใน `retry` callback เพื่อไม่ให้ยิง request ซ้ำโดยไม่จำเป็น
- **อย่าลืม `ref.mounted` หลัง `await`**: โดยเฉพาะใน method ของ `AsyncNotifier` ที่ใช้เวลานานกว่า widget หรือ provider จะถูก dispose
- **ฟีเจอร์ Offline Persistence และ Mutations ยังเป็น Experimental**: หากนำไปใช้ใน production ควร lock version ใน `pubspec.yaml` และติดตาม changelog ของ `riverpod` / `riverpod_sqflite` ก่อนอัปเกรดรอบใหญ่
- **ย้ายจาก Legacy Provider ทีละส่วน**: โปรเจคเดิมที่ใช้ `StateProvider` หรือ `StateNotifierProvider` สามารถ import จาก `legacy.dart` ชั่วคราวระหว่างทยอยย้ายมาใช้ `Notifier` และ `AsyncNotifier` ได้

## สรุป

`Riverpod 3` ทำให้การจัดการ State ใน Flutter และ Dart ลงตัวมากขึ้นทั้งในแง่ความเรียบง่ายของ API และความปลอดภัยของ Lifecycle การรวม `Notifier` / `Ref` ให้เป็นมาตรฐานเดียว, ระบบ `retry` อัตโนมัติ, `Ref.mounted` รวมถึง `ProviderContainer.test()` และ `tester.container()` ช่วยลด boilerplate และทำให้โค้ดพร้อมทดสอบตั้งแต่ระดับ Unit ไปจนถึง Widget Test ได้สะอาดมากยิ่งขึ้น

รายละเอียดเพิ่มเติมและคู่มือ Migration สามารถดูได้ที่ [riverpod.dev](https://riverpod.dev)
