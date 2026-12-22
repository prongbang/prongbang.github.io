---
layout: post
title: "[Flutter] ทำระบบหลายภาษาแบบ Type-Safe เต็มรูปแบบใน Dart & Flutter ด้วย Slang"
short_description: "แนะนำ slang 4.19.4 และ slang_flutter 4.19.0 ระบบ i18n แบบ Type-Safe สำหรับ Dart และ Flutter ที่รองรับ JSON/YAML/CSV/ARB, Pluralization, RichText (TextSpan), Context Enum, Linked Translations, Currency/Date Formatting และ TranslationProvider พร้อมตัวอย่างและชุดทดสอบจริงบน Flutter 3.47.5"
date: 2026-12-22 13:15:00 +0700
categories: [flutter]
tags: [flutter]
cover_image: /assets/images/flutter/14.png
author: "Devไปวันๆ"
---

เวลาพัฒนาแอป Flutter ที่ต้องรองรับหลายภาษา (เช่น ภาษาไทยและภาษาอังกฤษ) หลายคนมักเริ่มต้นด้วย `flutter gen-l10n` กับไฟล์ `.arb` ของระบบมาตรฐาน แต่พอแอปโตขึ้นเรื่อย ๆ มักเริ่มเจอข้อจำกัดหลายอย่าง เช่น การจัดการไฟล์ `.arb` ขนาดใหญ่แบบ Nested JSON ไม่ได้, การทำ Rich Text ที่มีลิงก์หรือตัวหนาแทรกกลางประโยคทำได้ยาก, การใช้คำแปลนอก Widget Tree ที่ไม่มี `BuildContext` ลำบาก หรือการสลับภาษาแล้วอยากให้หน้าจอ Rebuild อัตโนมัติโดยไม่ต้องผูก State เพิ่มเอง

**`Slang`** (`slang` / `slang_flutter`) คือระบบ Internationalization (i18n) แบบ **Type-Safe ผ่าน Code Generation** สำหรับทั้ง Dart และ Flutter ที่ออกแบบมาให้เขียนง่าย อ่านสบาย รองรับ JSON, YAML, CSV และ ARB พร้อมฟีเจอร์อย่าง Pluralization, Context Enum, Linked Translations, RichText (`TextSpan`), Number/Date Formatting และ CLI สำหรับตรวจสอบคำแปลที่ขาดหรือไม่ได้ใช้งาน

Repository: [codeberg.org/Tienisto/slang](https://codeberg.org/Tienisto/slang) | Mirror: [github.com/slang-i18n/slang](https://github.com/slang-i18n/slang) | pub.dev: [pub.dev/packages/slang](https://pub.dev/packages/slang)

## Slang คืออะไร และต่างจาก `gen-l10n` อย่างไร

แนวคิดหลักของ `Slang` คือ **"Type-safe i18n for Dart and Flutter"** โดยอ่านไฟล์คำแปล (เช่น `.i18n.json` หรือ `.i18n.yaml`) แล้วสร้างไฟล์ Dart (`strings.g.dart`) ที่มี Method, Named Parameters และ Return Type ครบถ้วนตั้งแต่ตอน Compile

| ประเด็นเปรียบเทียบ | `flutter gen-l10n` (ARB) | `slang` + `slang_flutter` |
| --- | --- | --- |
| **รูปแบบไฟล์คำแปล** | `.arb` (Flat JSON เท่านั้น) | **JSON, YAML, CSV, ARB (รองรับ Nested Object)** |
| **เรียกใช้งานนอก `BuildContext`** | ทำได้ลำบาก (ต้องส่ง `AppLocalizations` ต่อ) | **เรียก `t.common.save` ได้จากทุกที่ (Service/Bloc/Test)** |
| **การสลับภาษาและ Rebuild UI** | ต้องผูก State / `MaterialApp` เอง | **มี `TranslationProvider` + `context.t` Rebuild ให้ทันที** |
| **RichText / `TextSpan` ในประโยค** | ไม่รองรับตรง ๆ (ต้องตัด String เอง) | **รองรับ `(rich)` สร้าง `TextSpan` และ Callback Builder ให้** |
| **Context / Enum Variants** | ไม่มี Built-in Modifier | **รองรับ `(context=UserRole)` สร้าง `enum` ให้อัตโนมัติ** |
| **เครื่องมือตรวจคำแปล** | พื้นฐาน | **มี CLI (`analyze`, `stats`, `normalize`, `clean`, `migrate`)** |

## จุดเด่นสำคัญของ Slang

- **Compile-Time Type Safety**: พิมพ์ชื่อ Key ผิด หรือส่ง Parameter ไม่ครบ Dart Analyzer จะฟ้อง Error ทันทีก่อนรันแอป
- **รองรับ Nested Keys, Lists และ Maps**: จัดหมวดหมู่คำแปลเป็นโครงสร้างต้นไม้ (`common.welcome`, `cart.itemCount`) หรือคืนค่าเป็น `List<String>` และ `Map<String, String>` ได้เลย
- **Linked Translations (`@:...`)**: อ้างอิงคำแปลจาก Key อื่นภายในไฟล์เดียวกัน เช่น `@:common.appName` ช่วยลดการพิมพ์คำซ้ำ
- **Built-in Formatting (`intl`)**: จัดรูปแบบเงินและวันที่ด้วย `currency(...)` หรือ `yMd` ในไฟล์คำแปลได้ทันที
- **Rich Text (`(rich)`)**: ฝัง Style หรือ `TapGestureRecognizer` ลงในบางคำของประโยคโดยยังสลับลำดับคำตามไวยากรณ์ของแต่ละภาษาได้ถูกต้อง
- **Standalone CLI (`dart run slang`)**: สร้างโค้ดเร็วในระดับหลักสิบมิลลิวินาที โดยไม่จำเป็นต้องพึ่ง `build_runner` หากไม่ต้องการ (หรือใช้ร่วมกับ `slang_build_runner` ก็ได้)

## ติดตั้งและตั้งค่าโปรเจค Flutter

ตัวอย่างโค้ดและชุดทดสอบทั้งหมดในบทความนี้ทดสอบจริงบน **Flutter `3.47.5`** / **Dart `3.13.4`** ร่วมกับ **`slang: 4.19.4`**, **`slang_flutter: 4.19.0`**, **`intl: 0.20.3`** และ **`flutter_localizations`** (จาก Flutter SDK)

สร้างโปรเจคและเพิ่ม Dependencies ด้วยคำสั่ง:

{% highlight shell %}
flutter create slang_demo
cd slang_demo
flutter pub add slang slang_flutter intl
flutter pub add flutter_localizations --sdk=flutter
# (ทางเลือก) หากต้องการใช้ผ่าน build_runner ให้เพิ่ม dev_dependencies
flutter pub add --dev slang_build_runner build_runner
{% endhighlight %}

จากนั้นสร้างไฟล์ตั้งค่า `slang.yaml` ที่ Root ของโปรเจคเพื่อกำหนดโครงสร้างโฟลเดอร์และพฤติกรรมการ Generate:

{% highlight yaml %}
base_locale: en
fallback_strategy: base_locale
input_directory: lib/i18n
input_file_pattern: .i18n.json
output_directory: lib/i18n
output_file_name: strings.g.dart
translate_var: t
enum_name: AppLocale
lazy: false
timestamp: false
{% endhighlight %}

คำอธิบายค่าสำคัญใน `slang.yaml`:

- `base_locale: en`: กำหนดภาษาหลัก (Source of Truth) ที่ใช้สร้าง Class โครงสร้างหลัก
- `fallback_strategy: base_locale`: หากภาษาอื่นยังแปล Key ไหนไม่ครบ ให้ Fallback กลับไปใช้ข้อความจาก `en` อัตโนมัติ
- `lazy: false`: โหลดคำแปลทุกภาษาแบบ Synchronous ทำให้เรียก `LocaleSettings.setLocaleSync(...)` และ `useDeviceLocaleSync()` ได้ทันทีโดยไม่ต้อง `await` (เหมาะกับ Mobile App ที่คำแปลไม่ได้ใหญ่มาก)
- `timestamp: false`: ปิดการใส่เวลาสร้างไฟล์ใน Comment เพื่อลด Git Diff ที่ไม่จำเป็นเวลาทีมช่วยกันแก้คำแปล

## 1. สร้างไฟล์คำแปล `en.i18n.json` และ `th.i18n.json`

สร้างไฟล์ภาษาหลัก `lib/i18n/en.i18n.json` โดยรวมฟีเจอร์ที่ใช้บ่อยในแอปจริง ทั้ง Linked Translations, Pluralization, Number/Date Formatting, Context Enum, List/Map และ RichText:

{% highlight json %}
{
  "common": {
    "appName": "ShopFlow",
    "welcome": "Welcome to @:common.appName, $name!",
    "save": "Save",
    "cancel": "Cancel"
  },
  "cart": {
    "itemCount(param=count)": {
      "zero": "Your cart is empty",
      "one": "1 item in your cart",
      "other": "$count items in your cart"
    },
    "total": "Total: ${amount: currency(symbol: 'USD ', decimalDigits: 2)}",
    "orderDate": "Order date: ${date: yMd}"
  },
  "profile": {
    "badge(context=UserRole)": {
      "guest": "Guest ($name)",
      "member": "Member: $name",
      "admin": "Admin: $name"
    },
    "tiers": [
      "Starter",
      "Pro",
      "Enterprise"
    ],
    "statusLabel(map)": {
      "pending": "Pending Verification",
      "active": "Active Account",
      "suspended": "Suspended"
    }
  },
  "legal": {
    "agreement(rich)": "By continuing, you agree to the ${terms(Terms of Service)} and ${privacy(Privacy Policy)}."
  }
}
{% endhighlight %}

และสร้างไฟล์ภาษาไทย `lib/i18n/th.i18n.json` ให้มีโครงสร้าง Key ตรงกัน:

{% highlight json %}
{
  "common": {
    "appName": "ShopFlow",
    "welcome": "ยินดีต้อนรับสู่ @:common.appName คุณ $name!",
    "save": "บันทึก",
    "cancel": "ยกเลิก"
  },
  "cart": {
    "itemCount(param=count)": {
      "zero": "ตะกร้าของคุณยังว่างอยู่",
      "one": "มีสินค้า 1 ชิ้นในตะกร้า",
      "other": "มีสินค้า $count ชิ้นในตะกร้า"
    },
    "total": "ยอดรวม: ${amount: currency(symbol: '฿', decimalDigits: 2)}",
    "orderDate": "วันที่สั่งซื้อ: ${date: yMd}"
  },
  "profile": {
    "badge(context=UserRole)": {
      "guest": "ผู้เยี่ยมชม ($name)",
      "member": "สมาชิก: $name",
      "admin": "ผู้ดูแลระบบ: $name"
    },
    "tiers": [
      "เริ่มต้น",
      "โปร",
      "องค์กร"
    ],
    "statusLabel(map)": {
      "pending": "รอการยืนยัน",
      "active": "บัญชีใช้งานอยู่",
      "suspended": "ถูกระงับชั่วคราว"
    }
  },
  "legal": {
    "agreement(rich)": "การดำเนินการต่อถือว่าคุณยอมรับ ${terms(ข้อกำหนดการใช้งาน)} และ ${privacy(นโยบายความเป็นส่วนตัว)}"
  }
}
{% endhighlight %}

> **ทิปส์สำคัญจากการทดสอบจริง**: ใน `currency(symbol: '...')` หลีกเลี่ยงการใส่เครื่องหมาย `$` ดิบ ๆ อย่าง `symbol: '$'` เพราะ Slang จะนำค่าภายในไปแทรกใน Dart single-quoted string (`symbol: '$'`) ซึ่งอาจทำให้ Dart ตีความเป็น String Interpolation ที่ผิดไวยากรณ์ได้ แนะนำให้ใช้รหัสสกุลเงินอย่าง `'USD '` หรือสัญลักษณ์อื่นเช่น `'฿'` แทน หรือเว้น `symbol` ไว้ให้ `NumberFormat.currency` ใช้ค่า Default ตาม Locale

## 2. Generate โค้ด Type-Safe ด้วย Slang CLI

รันคำสั่งสร้างไฟล์ Dart จากไฟล์ JSON:

{% highlight shell %}
dart run slang
{% endhighlight %}

Slang จะสร้างไฟล์ `lib/i18n/strings.g.dart`, `lib/i18n/strings_en.g.dart` และ `lib/i18n/strings_th.g.dart` ให้อัตโนมัติ โดยจะเกิดสิ่งที่พร้อมใช้งานทันที:

1. `enum AppLocale` ที่มี `AppLocale.en` และ `AppLocale.th`
2. `enum UserRole { guest, member, admin }` จาก Modifier `(context=UserRole)`
3. `TranslationProvider` และ Extension `context.t` สำหรับ Rebuild UI เมื่อเปลี่ยนภาษา
4. `LocaleSettings` สำหรับสลับภาษา, อ่านภาษาปัจจุบัน และตั้งค่า Plural Resolver

## 3. ตั้งค่า Flutter App, `TranslationProvider` และ Plural Resolver ภาษาไทย

จุดหนึ่งที่นักพัฒนา Flutter ไทยมักเจอเมื่อใช้งาน Pluralization ร่วมกับภาษาไทย (`th`) คือ Slang ไม่มี Built-in Cardinal Plural Resolver สำหรับภาษาไทยมาให้เป็นค่าเริ่มต้น หากไม่ตั้งค่าไว้จะเห็นข้อความแจ้งเตือน `Resolver for <lang = th> not specified!` ตอนรัน

เราสามารถลงทะเบียน `LocaleSettings.setPluralResolverSync(...)` ให้ `AppLocale.th` ตั้งแต่ใน `main()` เพื่อรองรับทั้ง `zero`, `one` และ `other` ได้อย่างเรียบร้อย

เขียนไฟล์ `lib/main.dart`:

{% highlight dart %}
import 'package:flutter/gestures.dart';
import 'package:flutter/material.dart';
import 'package:flutter_localizations/flutter_localizations.dart';
import 'i18n/strings.g.dart';

void main() {
  WidgetsFlutterBinding.ensureInitialized();
  LocaleSettings.setPluralResolverSync(
    locale: AppLocale.th,
    cardinalResolver: (n, {zero, one, two, few, many, other}) {
      if (n == 0 && zero != null) return zero;
      if (n == 1 && one != null) return one;
      return other ?? '';
    },
  );
  LocaleSettings.useDeviceLocaleSync();
  runApp(TranslationProvider(child: const ShopFlowApp()));
}

class ShopFlowApp extends StatelessWidget {
  const ShopFlowApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'ShopFlow i18n Demo',
      locale: TranslationProvider.of(context).flutterLocale,
      supportedLocales: AppLocaleUtils.supportedLocales,
      localizationsDelegates: GlobalMaterialLocalizations.delegates,
      home: const HomePage(),
    );
  }
}

class HomePage extends StatefulWidget {
  const HomePage({super.key});

  @override
  State<HomePage> createState() => _HomePageState();
}

class _HomePageState extends State<HomePage> {
  int _itemCount = 1;

  @override
  Widget build(BuildContext context) {
    final t = context.t;
    final currentLocale = LocaleSettings.currentLocale;

    return Scaffold(
      appBar: AppBar(
        title: Text(t.common.appName),
        actions: [
          TextButton(
            onPressed: () {
              final next = currentLocale == AppLocale.en
                  ? AppLocale.th
                  : AppLocale.en;
              LocaleSettings.setLocaleSync(next);
            },
            child: Text(currentLocale == AppLocale.en ? 'TH' : 'EN'),
          ),
        ],
      ),
      body: Padding(
        padding: const EdgeInsets.all(16),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            Text(
              t.common.welcome(name: 'Somchai'),
              style: Theme.of(context).textTheme.titleLarge,
            ),
            const SizedBox(height: 8),
            Text(t.cart.itemCount(count: _itemCount)),
            Text(t.cart.total(amount: 1490.5)),
            Text(t.cart.orderDate(date: DateTime(2026, 12, 22))),
            const SizedBox(height: 8),
            Text(t.profile.badge(context: UserRole.member, name: 'Somchai')),
            Text('Tiers: ${t.profile.tiers.join(", ")}'),
            Text('Status: ${t.profile.statusLabel["active"] ?? ""}'),
            const SizedBox(height: 12),
            Text.rich(
              t.legal.agreement(
                terms: (text) => TextSpan(
                  text: text,
                  style: const TextStyle(
                    color: Colors.blue,
                    decoration: TextDecoration.underline,
                  ),
                  recognizer: TapGestureRecognizer()..onTap = () {},
                ),
                privacy: (text) => TextSpan(
                  text: text,
                  style: const TextStyle(fontWeight: FontWeight.bold),
                ),
              ),
            ),
          ],
        ),
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: () => setState(() => _itemCount++),
        child: const Icon(Icons.add),
      ),
    );
  }
}
{% endhighlight %}

สังเกตข้อดีของ `context.t` คู่กับ `TranslationProvider`:

- เมื่อผู้ใช้กดปุ่มสลับภาษาและเรียก `LocaleSettings.setLocaleSync(next)` ตัว `TranslationProvider` จะแจ้งเตือนทุก Widget ที่อ้างอิง `context.t` หรือ `TranslationProvider.of(context)` ให้ Rebuild ทันที
- การส่ง Parameter อย่าง `t.cart.itemCount(count: _itemCount)` หรือ `t.legal.agreement(terms: ..., privacy: ...)` มีชื่อ Parameter และ Type ชัดเจน ถ้าลืมส่งตัวแปรใดตัวแปรหนึ่ง Compiler จะฟ้อง Error ทันที

## 4. เครื่องมือ CLI ช่วยดูแลคำแปลในทีม

นอกจากคำสั่ง `dart run slang` แล้ว Slang ยังมี CLI Utilities ที่ช่วยลดภาระการดูแลไฟล์คำแปลในโปรเจคใหญ่ได้มาก:

{% highlight shell %}
# 1. Watch mode: อัปเดต strings.g.dart อัตโนมัติทุกครั้งที่แก้ไฟล์ JSON/YAML
dart run slang watch

# 2. ดูสถิติจำนวน Key, คำ และตัวอักษรของทุกภาษา
dart run slang stats

# 3. ตรวจหา Key ที่ยังแปลไม่ครบหรือไม่ได้ถูกเรียกใช้ในโค้ด
dart run slang analyze --full

# 4. จัดเรียง Key ในไฟล์ภาษาอื่นให้เรียงลำดับตรงกับ base_locale
dart run slang normalize

# 5. ย้ายโปรเจคเดิมจากไฟล์ .arb มาเป็นโครงสร้างของ Slang
dart run slang migrate arb assets/l10n lib/i18n
{% endhighlight %}

ตัวอย่างผลลัพธ์จากการรัน `dart run slang stats` บนโปรเจคตัวอย่าง:

{% highlight text %}
Scanning translations...

[en]
 - 27 keys (including intermediate keys)
 - 19 translations (leaves only)
 - 55 words
 - 367 characters (ex. [,.?!'¿¡])
[th]
 - 27 keys (including intermediate keys)
 - 19 translations (leaves only)
 - 37 words
 - 404 characters (ex. [,.?!'¿¡])
{% endhighlight %}

## 5. เขียน Unit Test และ Widget Test

เพราะ Slang สร้างโค้ด Dart ปกติและรองรับ `LocaleSettings.setLocaleSync` โดยตรง เราจึงทดสอบทั้ง Business Logic ที่เรียก `t` และ Widget Tree ที่ใช้ `TranslationProvider` ได้ครบถ้วน

สร้างไฟล์ `test/widget_test.dart`:

{% highlight dart %}
import 'package:flutter/material.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:intl/date_symbol_data_local.dart';
import 'package:slang_demo/i18n/strings.g.dart';
import 'package:slang_demo/main.dart';

void main() {
  setUpAll(() async {
    await initializeDateFormatting();
    LocaleSettings.setPluralResolverSync(
      locale: AppLocale.th,
      cardinalResolver: (n, {zero, one, two, few, many, other}) {
        if (n == 0 && zero != null) return zero;
        if (n == 1 && one != null) return one;
        return other ?? '';
      },
    );
  });

  setUp(() {
    LocaleSettings.setLocaleSync(AppLocale.en);
  });

  test('type-safe translations, pluralization, context, and formatting', () {
    expect(t.common.welcome(name: 'Alice'), 'Welcome to ShopFlow, Alice!');
    expect(t.cart.itemCount(count: 0), 'Your cart is empty');
    expect(t.cart.itemCount(count: 1), '1 item in your cart');
    expect(t.cart.itemCount(count: 5), '5 items in your cart');
    expect(t.cart.total(amount: 1490.5), 'Total: USD 1,490.50');
    expect(t.cart.orderDate(date: DateTime(2026, 12, 22)), 'Order date: 12/22/2026');
    expect(
      t.profile.badge(context: UserRole.admin, name: 'Nok'),
      'Admin: Nok',
    );
    expect(t.profile.tiers, ['Starter', 'Pro', 'Enterprise']);
    expect(t.profile.statusLabel['active'], 'Active Account');

    LocaleSettings.setLocaleSync(AppLocale.th);
    expect(t.common.welcome(name: 'สมชาย'), 'ยินดีต้อนรับสู่ ShopFlow คุณ สมชาย!');
    expect(t.cart.itemCount(count: 3), 'มีสินค้า 3 ชิ้นในตะกร้า');
    expect(t.cart.total(amount: 1490.5), 'ยอดรวม: ฿1,490.50');
    expect(
      t.profile.badge(context: UserRole.member, name: 'สมชาย'),
      'สมาชิก: สมชาย',
    );
  });

  testWidgets('TranslationProvider rebuilds UI when locale switches', (
    tester,
  ) async {
    await tester.pumpWidget(TranslationProvider(child: const ShopFlowApp()));
    await tester.pumpAndSettle();

    expect(find.text('Welcome to ShopFlow, Somchai!'), findsOneWidget);
    expect(find.text('1 item in your cart'), findsOneWidget);

    await tester.tap(find.text('TH'));
    await tester.pumpAndSettle();

    expect(find.text('ยินดีต้อนรับสู่ ShopFlow คุณ Somchai!'), findsOneWidget);
    expect(find.text('มีสินค้า 1 ชิ้นในตะกร้า'), findsOneWidget);

    await tester.tap(find.byIcon(Icons.add));
    await tester.pump();
    expect(find.text('มีสินค้า 2 ชิ้นในตะกร้า'), findsOneWidget);
    expect(
      find.textContaining('ข้อกำหนดการใช้งาน', findRichText: true),
      findsOneWidget,
    );
  });
}
{% endhighlight %}

รันตรวจสอบ Static Analysis และ Test Suite ทั้งหมด:

{% highlight shell %}
dart run slang && flutter analyze && flutter test
{% endhighlight %}

ผลลัพธ์จากการรันจริง:

{% highlight text %}
Generating translations...

Translations generated successfully. (0.049 seconds)
Analyzing slang_demo...
No issues found! (ran in 2.7s)
00:00 +2: All tests passed!
{% endhighlight %}

## ข้อควรระวังในการนำไปใช้งานจริง

1. **เรียก `initializeDateFormatting()` ใน Unit Test**: หากใช้ `DateFormat` (เช่น `${date: yMd}`) ใน Pure Dart Test หรือ Widget Test ที่ไม่ได้รอ `MaterialApp` โหลด Locale Data ก่อน ควรเรียก `await initializeDateFormatting()` ใน `setUpAll`
2. **ตั้งค่า `setPluralResolverSync` สำหรับภาษาไทย**: ควรตั้งค่า Cardinal Resolver ของ `AppLocale.th` ใน `main()` ตั้งแต่เริ่มต้นเพื่อควบคุมการแสดงผล `zero`/`one`/`other` และป้องกัน Log แจ้งเตือน
3. **เลือก `lazy: true` สำหรับ Flutter Web หรือแอปที่มีภาษาจำนวนมาก**: ในตัวอย่างเราใช้ `lazy: false` เพื่อเรียก `setLocaleSync` แบบ Synchronous ได้สะดวก แต่ถ้าแอปต้องรองรับ 10+ ภาษาหรือเน้นขนาด Initial Bundle บน Web แนะนำให้ใช้ `lazy: true` (ค่าเริ่มต้นของ Slang) แล้วใช้ `await LocaleSettings.setLocale(...)` แทน
4. **ตัวแปรภายใน Context Enum**: หาก Key ภายใต้ `(context=...)` ใช้ตัวแปรต่างกันในแต่ละ Branch (เช่น `member` ใช้ `$year` แต่ `admin` ใช้ `$department`) Slang จะรวมทุกตัวแปรเป็น `required` Parameter ใน Method เดียวกัน การตั้งชื่อ Parameter ให้สอดคล้องกันหรือแยก Key จึงช่วยให้เรียกใช้งานสะอาดกว่า

## สรุป

`Slang` เป็นตัวเลือกที่ลงตัวมากสำหรับการทำระบบหลายภาษาใน Dart และ Flutter ยุคใหม่ เพราะให้ทั้งความเร็วในการ Generate โค้ด, Type Safety เต็มรูปแบบ, การจัดโครงสร้างไฟล์คำแปลแบบ Nested JSON/YAML ที่ทีมอ่านง่าย และเครื่องมืออย่าง `RichText`, `Context Enum`, `TranslationProvider` และ CLI วิเคราะห์คำแปลครบในตัวโดยไม่ต้องเขียน Boilerplate เอง
