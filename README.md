# جدولي — النسخة المحسنة

## النشر على GitHub Pages
1. خذ نسخة احتياطية من بياناتك من قسم المزيد في النسخة الحالية.
2. فك ضغط الملف وارفع جميع الملفات إلى جذر المستودع الحالي (استبدل الملفات القديمة). لا ترفع المجلد المضغوط وحده.
3. من Settings > Pages اختر Deploy from a branch ثم main و / (root) إذا لم يكن النشر مفعلا.
4. افتح رابط GitHub Pages في Safari. قد تحتاج إلى إغلاق الصفحة وإعادة فتحها أو تحديثها بعد وصول النسخة الجديدة من عامل الخدمة.
5. أبق رابط الموقع الأصلي ونطاقه دون تغيير للاحتفاظ بالبيانات المحلية؛ لا تستخدم مسح بيانات الموقع إلا بعد أخذ نسخة احتياطية.

## ما تغير
- قائمة أقسام ثابتة أعلى الشاشة؛ التنظيم للمواعيد والملاحظات والتسوق والتذكيرات؛ الصحة للقياسات والماء؛ العبادة للمواقيت والأذكار والقبلة؛ المزيد للذاكرة والسجل واللغات والتحفيز والنسخ الاحتياطي وتخصيص الموقع.
- قسم رفيقتي: شخصية Chibi من مجسمات هندسية WebGL مرسومة برمجيا، مع مسار Canvas ثنائي الأبعاد يحاكي إسقاط العناصر ذات الإحداثيات ثلاثية الأبعاد إذا تعذر WebGL. اسحب الخدين، ربّت على الشعر، المس الوجه، استخدم أزرار العناية، أو اضغط تدوير. لا توجد أصول أو مكتبات خارجية للشخصية.
- وحدة الشخصية تقارب 12 كيلوبايت؛ تهيئتها عند فتح القسم فقط، وتتوقف حلقة الرسم عند الخروج أو إخفاء الصفحة. معدل مستهدف يقارب 30 إطارا في الثانية ودقة رسم محدودة.
- مفتاح التخزين المحلي القديم khatwati-v1 باق دون تغيير؛ بيانات المستخدم ليست مضمّنة في الملف. تم تحديث عامل الخدمة إلى v15.

## الاختبار والحدود
تم فحص صياغة JavaScript، واختبار التنقل والأزرار وسحب الخد والتربيت وتوقف حلقة الرسم في Chromium بمحاكاة شاشة هاتف، باستخدام نسخة اختبار محلية مع تخزين مؤقت. بيئة الاختبار حجبت WebGL والوصول المباشر إلى عنوان الخادم المحلي؛ اختُبر مسار الرسم الاحتياطي Canvas بنجاح. لم يُختبر WebGL الفعلي أو Safari على iPhone أو النشر على GitHub Pages. خدمات الطقس ومواقيت الصلاة الخارجية تحتاج الاتصال بالإنترنت. النموذج هندسي مبسط وليس شخصية احترافية ذات هيكل عظمي أو محاكاة فيزيائية كاملة.

## v21
- Slime loads on demand in slime.js; 48-point elastic contour, up to four touches, approximately 30 FPS, adaptive resolution, idle stop.
- Dhikr is rendered above the canvas; eight palettes and volume control.
- Slime audio uses filtered synthetic noise only (no bass oscillator); real ASMR recordings and natural human voices are not included.
- Existing khatwati-v1 storage key retained. Back up data before replacing files. Upload all files including slime.js and companion.js at the repository root.
- JS syntax checks passed. Browser navigation was blocked by the test environment; Safari performance and audio are not verified.

V22: companion name, skin, hair and eye customization saved locally.

V24: MP3 synthetic effects, direct playback on user gesture; cartoon head turn and tears. Upload audio folder too.
