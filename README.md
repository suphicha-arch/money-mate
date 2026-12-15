# MONEY MATE — Finance Tracker

แอปบันทึกรายรับ–รายจ่าย พัฒนาด้วย Flutter และ Supabase

## ความสามารถในเวอร์ชันนี้

- สมัครสมาชิกและเข้าสู่ระบบด้วยอีเมล/รหัสผ่าน
- บันทึกรายรับและรายจ่ายลง Supabase
- แสดงยอดรายรับ รายจ่าย และยอดคงเหลือ
- ดูรายการล่าสุดและลบรายการ
- ดึงข้อมูลเฉพาะบัญชีที่เข้าสู่ระบบ โดยใช้ Supabase Row Level Security (RLS)

## สิ่งที่ต้องมี

- Flutter SDK ที่รองรับ Dart SDK `^3.14.0`
- Android Studio หรือ Android SDK สำหรับ build Android
- VS Code (แนะนำ)
- บัญชี Supabase และโปรเจกต์ที่ตั้งค่าตาราง `profiles`, `categories`, `transactions`, `budgets`, `savings_goals` พร้อม RLS policies แล้ว

## เริ่มต้นใช้งาน

1. แตกไฟล์ ZIP และเปิดโฟลเดอร์ `finance_tracker` ใน VS Code
2. ตรวจสอบการตั้งค่า Supabase ที่ `lib/config/supabase_config.dart`
3. ติดตั้ง dependencies:

   ```bash
   flutter pub get
   ```

4. ตรวจสอบโค้ดและทดสอบ:

   ```bash
   flutter analyze
   flutter test
   ```

5. เปิดแอปบนอุปกรณ์ที่เชื่อมต่อ:

   ```bash
   flutter devices
   flutter run
   ```

## Build APK

```bash
flutter build apk --release
```

ไฟล์ APK จะอยู่ที่ `build/app/outputs/flutter-apk/app-release.apk`

## ตั้งค่า Supabase

ค่าการเชื่อมต่ออยู่ใน `lib/config/supabase_config.dart` โดยใช้ Supabase Publishable Key ซึ่งออกแบบมาสำหรับ client application ห้ามนำ Secret Key หรือ Service Role Key มาใส่ในแอปเด็ดขาด

ต้องเปิดใช้ RLS และ policies ที่จำกัดการเข้าถึงข้อมูลด้วย `auth.uid()` ทุกตารางที่เก็บข้อมูลส่วนบุคคล ห้ามปิด RLS เพื่อแก้ปัญหาการเชื่อมต่อ

หากเปิด Email Confirmation ใน Supabase ผู้ใช้ต้องยืนยันอีเมลก่อนเข้าสู่ระบบ

## โครงสร้างหลัก

```text
finance_tracker/
├── photo/logo.png
├── lib/
│   ├── config/supabase_config.dart
│   └── main.dart
├── test/widget_test.dart
├── pubspec.yaml
└── README.md
```

## ข้อจำกัดของเวอร์ชันนี้

เวอร์ชันปัจจุบันเป็น MVP สำหรับเริ่มใช้งานและพัฒนาต่อ ยังไม่มีหน้าจอแก้ไขรายการ รายงานกราฟ งบประมาณ และเป้าหมายการออม แม้ฐานข้อมูลจะเตรียมตารางสำหรับฟีเจอร์เหล่านั้นไว้แล้ว

## GitHub

ก่อน push ให้ตรวจสอบว่าไม่มีรหัสผ่าน, Supabase Secret Key, Service Role Key หรือข้อมูลส่วนบุคคลอยู่ใน repository

## App launcher icon (MONEY MATE)

The launcher icon is generated from `photo/app_icon.png`, based on the same MONEY MATE logo as `photo/logo.png`.

After opening the project on your computer, run:

```bash
flutter pub get
dart run flutter_launcher_icons
```

This generates the launcher icons for Android, iOS, web, and Windows. Then build the Android APK with:

```bash
flutter build apk --release
```

The APK will be created at `build/app/outputs/flutter-apk/app-release.apk`.
