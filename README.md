# تغليف تطبيق إدارة المخازن والمبيعات عبر GitHub Actions

هذا المشروع يجهز ملفات التطبيق (`POg_updated.html` و `xlsx.full.min.js`) لبناء نسخة سطح مكتب محمولة (Portable `.exe`) لنظام Windows تلقائياً عبر GitHub Actions دون الحاجة لتثبيت أدوات بناء على جهازك.

## طريقة الاستخدام

1. أنشئ مستودعاً جديداً (Repository) على GitHub.
2. ارفع جميع الملفات الموجودة في هذه الحزمة بالإضافة إلى ملفَي التطبيق الأصليين في المجلد الرئيسي للمستودع:
   - `POg_updated.html`
   - `xlsx.full.min.js`
   - `package.json`
   - `main.js`
   - `.gitignore`
   - `.github/workflows/build.yml`
3. ادخل إلى تبويب **Actions** في المستودع على GitHub.
4. سيبدأ البناء تلقائياً (أو اضغط **Run workflow** لتشغيله يدوياً).
5. بعد انتهاء البناء، اضغط على اسم العملية ثم حمّل الملف من قسم **Artifacts** (`InventoryManager-Windows-Portable`).

## ملاحظات
- التطبيق يعمل أوفلاين بالكامل ويحفظ بياناته داخل `localStorage` الخاص بنافذة البرنامج.
- لتغيير اسم البرنامج، عدّل `productName` و `artifactName` داخل `package.json`.
