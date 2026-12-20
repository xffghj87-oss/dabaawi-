# نشر «ضبعاوي» مجانًا

الملفات: `index.html` (الموقع كله) و `firestore.rules` (قواعد الأمان).
كل الخطوات تتم من المتصفح، حتى من الموبايل. تحتاج حساب Google فقط.

## ١) إنشاء مشروع Firebase (الباقة المجانية Spark)
1. افتح console.firebase.google.com وأنشئ مشروعًا باسم `dabaawi`. يمكنك إيقاف Google Analytics.
2. من **Build ← Authentication ← Get started ← Email/Password**: فعّلها.
3. من **Build ← Firestore Database ← Create database**: اختر أقرب منطقة، ثم **Production mode**.
4. من تبويب **Rules** في Firestore: امسح الموجود والصق محتوى `firestore.rules` ثم **Publish**.

## ٢) ربط الموقع بالمشروع
1. من **Project settings ← Your apps ← Web (</>)** سجّل تطبيق ويب.
2. انسخ القيم الأربع (`apiKey`, `authDomain`, `projectId`, `appId`).
3. افتح `index.html` وابحث عن `YOUR_API_KEY` في أعلى الكود، وضع القيم الأربع مكانها.
   (قيم Firebase للويب ليست أسرارًا، حمايتها تتم بالقواعد في الخطوة ١.٤.)

## ٣) رفع الموقع مجانًا (اختر واحدة)
**GitHub Pages (يعمل من الموبايل):**
1. أنشئ حسابًا على github.com ثم مستودعًا عامًا (Public) جديدًا.
2. **Add file ← Upload files** وارفع `index.html`.
3. **Settings ← Pages ← Deploy from a branch ← main / root ← Save**.
4. بعد دقيقة يظهر رابط مثل `https://اسمك.github.io/اسم-المستودع`.

**أو Netlify Drop:** افتح app.netlify.com/drop من الكمبيوتر واسحب مجلد الموقع. يعطيك رابطًا فوريًا.

## ٤) آخر خطوة مهمة
في Firebase: **Authentication ← Settings ← Authorized domains ← Add domain**، وأضف نطاق موقعك
(مثل `اسمك.github.io`). بدونها لن يعمل تسجيل الدخول.

## ملاحظات
- **الصور** تُضغط وتُحفظ داخل المنشور نفسه (حوالي ٤٠–٨٠ كيلوبايت للصورة)، لأن Firebase Storage يحتاج الباقة المدفوعة.
  حد Firestore المجاني ١ جيجا، يكفي لآلاف المنشورات.
- **الإشعارات** تعمل والموقع مفتوح. الإشعار والموقع مغلق يحتاج خادمًا وFirebase Cloud Functions (باقة Blaze).
- **أرقام التليفون** تُحفظ ولا يراها غيرك. تراها من Firebase Console ← Firestore ← مجموعة `users`.
  لا يوجد تحقق بكود SMS لأنه مدفوع.
- **الإشراف:** يمكنك حذف أي منشور مخالف من Firebase Console ← Firestore ← `posts`.
