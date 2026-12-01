# زكاة مالك — تحويل التطبيق إلى APK عبر PWABuilder

هذا المجلد تطبيق PWA كامل وجاهز. اتبع الخطوات الثلاث لتحصل على ملف APK حقيقي.

## الخطوة 1 — ارفع الملفات إلى GitHub
1. ادخل github.com (حسابك: `mustafafakhouri`) → **New repository**.
2. سمِّ المستودع: `zakat-malak` → اجعله **Public** → **Create**.
3. في صفحة المستودع: **Add file ▸ Upload files** → اسحب **محتويات هذا المجلد كلها** (index.html و manifest.webmanifest و sw.js ومجلد icons) → **Commit changes**.

> لا ترفع المجلد نفسه، بل ما بداخله، بحيث يكون `index.html` في جذر المستودع.

## الخطوة 2 — فعِّل الاستضافة المجانية (GitHub Pages)
1. داخل المستودع: **Settings ▸ Pages**.
2. تحت **Source** اختر الفرع **main** والمجلد **/ (root)** → **Save**.
3. انتظر دقيقة، وسيظهر رابط موقعك:
   `https://mustafafakhouri.github.io/zakat-malak/`
4. افتح الرابط للتأكد أن التطبيق يعمل.

## الخطوة 3 — وَلِّد الـAPK من PWABuilder
1. افتح **https://www.pwabuilder.com**.
2. ألصق رابط موقعك من الخطوة السابقة → **Start**.
3. سيفحص الموقع التطبيق (يُفترض أن يعطي درجة جيدة للأيقونة والـmanifest وservice worker).
4. اضغط **Package For Stores ▸ Android**.
5. اختر **Signed APK / Test package** → **Generate** → **Download**.
6. انقل ملف الـAPK إلى هاتفك وثبّته (فعّل «تثبيت من مصادر غير معروفة» إن طُلب).

## ملاحظات
- ملف الـAPK الناتج **موقَّع للاختبار والتثبيت المباشر**. للنشر على Google Play احتفظ بملف مفتاح التوقيع (signing key) الذي يعطيك إياه PWABuilder في حزمة الأندرويد.
- أسعار الذهب/الفضة داخل التطبيق تقريبية وقابلة للتعديل (النموذج لا يجلب الأسعار لحظياً بعد).
- للتحديث لاحقاً: عدّل الملفات على GitHub، ثم أعِد توليد الـAPK من PWABuilder.
