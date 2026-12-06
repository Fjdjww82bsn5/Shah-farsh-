پروژه اندروید شهر فرش — ساخت APK

این پوشه سورس Android Studio است. فایل APK باینری در این محیط ساخته نشده، چون Android SDK و Gradle نصب نیستند.
برای ساخت خودکار APK بدون نصب Android Studio روی گوشی:

روش ساخت از GitHub Actions:
1) فایل ZIP را استخراج کن.
2) کل محتویات پوشه android را در یک مخزن GitHub جدید بارگذاری کن (مخزن Private هم کافی است).
3) مطمئن شو فایل .github/workflows/build-apk.yml نیز بارگذاری شده است.
4) وارد زبانه Actions مخزن شو و workflow با نام Build Shahr-e-Farsh APK را اجرا کن.
5) بعد از پایان موفق، در همان اجرای workflow بخش Artifacts را باز کن و فایل shahr-e-farsh-debug-apk را دانلود کن.
6) ZIP دانلودشده را باز کن؛ فایل app-debug.apk داخل آن است. آن را روی گوشی نصب کن.

ساخت با Android Studio:
1) Android Studio سازگار با Android Gradle Plugin 8.7.3 را نصب کن.
2) پوشه android را باز کن.
3) Android SDK Platform 35 و Build Tools را نصب کن.
4) از منوی Build گزینه Build APK(s) را بزن.
5) خروجی debug در app/build/outputs/apk/debug/app-debug.apk قرار می‌گیرد.

پیش‌نیاز دستگاه:
- Android 6 یا بالاتر
- WebView به‌روز با پشتیبانی WebGL 2 / OpenGL ES 3
- اجرای بازی در حالت افقی و تمام‌صفحه است.

محدودیت فعلی:
- فایل APK نهایی هنوز کامپایل نشده است.
- workflow بالا ساخت APK را روی runner گیت‌هاب انجام می‌دهد؛ این پروژه به‌تنهایی APK نیست.
