# PROJECT_STATE.md (آخر تحديث: 2026-12-10 — الإصدار 44)
 
## Overview & Stack
- **App:** نورما للسياحة — إدارة مكتب تذاكر طيران (حجوزات، استفسارات، عملاء، موردون، دفعات، إيصالات). مستخدم واحد (المالك)، بلا ميزات موظفين، بلا واتساب Business API.
- **Frontend:** ملف HTML واحد RTL `index.html` (بلا framework) | **Hosting:** GitHub Pages، مستودع عام `abdelazez-alam/office` (يُرفع فقط `index.html`, `config.js`, `ask.html`) — https://abdelazez-alam.github.io/office/
- **Backend:** Supabase (ref `nfsqsvhoepcclhnmcyvs`) | **Auth:** Email+Password للمالك، التسجيل العام مغلق، دخول مجهول فقط لـ `ask.html` + Cloudflare Turnstile (السر داخل Supabase فقط). **المصادقة الثنائية (2FA) مفعّلة من المالك على GitHub وSupabase — لا تُطلب منه مرة أخرى.**
 
## DB & RLS (تحقق 2026-12-10)
- 13 جدولًا في public، كلها RLS=ON: bookings, clients, expenses, gifts, inquiries, leads, payments, rewards, settings, suppliers, taskdone, tickets, trash. + storage.objects (`tickets_staff_all`، bucket `tickets` خاص).
- كل جدول: سياسة `staff_all` عبر `is_staff()` (بريد المالك في JWT، `search_path=public, auth, pg_temp`). `inquiries` فيها أيضًا `anon_user_insert` (INSERT فقط، يتطلب is_anonymous + قيود طول).
- الصلاحيات: 0 TRUNCATE/TRIGGER/REFERENCES؛ لا صلاحيات جداول لـ anon.
- دوال: `keep_alive()` (عامة عمدًا)، `admin_db_stats()` جديدة (SECURITY DEFINER، قراءة فقط، تتحقق من `is_staff()`، execute لـ authenticated فقط؛ anon/public لا).
- مستخدم حقيقي واحد (المالك)، 0 مستخدم مجهول، لا buckets عامة.
- البيانات: leads=20، bookings=0، clients=7 (بيانات إضافية فقط)، حجم القاعدة 12MB من 500MB.
- ملاحظة: `inquiries.travel` من نوع date — لا تستخدم `coalesce(travel,'')`.
- تحذيرات advisors المتبقية متوقعة: دخول مجهول (ask.html)، `keep_alive`/`admin_db_stats` SECURITY DEFINER، حماية كلمات المرور المسرّبة (تتطلب Pro). أداء: `anon_user_insert` يستدعي `auth.jwt()` دون select (أثره معدوم بحجم بياناتك).
 
## Files
- المنشور: `index.html` (v44)، `ask.html`، `config.js`.
- **مصدر v37–v43 ضاع** (استُبدلت الحاوية؛ الحزمة القديمة v36). v44 مبني بحقن وحدة على `index.html` v43: `admin44.js` + `admin44.css` + `inject.py` + `base-v43.html` (نسخة v43 المنشورة) — تُحفظ في حزمة v44-source.zip التي أُرسلت للمالك. أي إصدار قادم يُبنى بنفس الطريقة (أو يُعاد بناء مصدر كامل).
- SQL (لا يُرفع إلى GitHub أبدًا): `security-hardening.sql` (مُطبَّق)، `admin-stats.sql` (مُطبَّق)، `setup.sql` للتركيب الأول فقط — لا يُشغَّل على القاعدة الحالية.
 
## Features الحالية
- v43: شريط سفلي في الجوال + ＋ إضافة سريعة، لوحة اليوم أولًا، تراجع بعد الحذف، سحب الصفوف، حالات (تحميل/أوفلاين/فراغ)، وضع داكن، وصول.
- v44 صفحة «🛠 الإدارة» (القائمة الجانبية ← الإدارة): (1) نسخ احتياطي + تنبيه تأخر + استرجاع بمعاينة ونسخة أمان تلقائية، (3) السلة (حذف الأقدم من 30 يومًا/تفريغ) + سجلات عملاء يتيمة + اشتباه تكرار، (4) حالة النظام (اتصال/ping، حجم القاعدة والملفات، مقارنة الخادم بالمتصفح)، (6) اختصارات الإعدادات + مدة تنبيه النسخ.
 
## Status & Next
- **Done:** v44 منشور على GitHub + SQL مطبّق + فحص Supabase سليم + 2FA مفعّلة.
- **Next (اختياري):** حذف صف العميل اليتيم `201096197721` إن أراد (من صفحة الإدارة)؛ سجل النشاط (يحتاج جدولًا)؛ فحص الأمان بنقرة؛ بصمة الدخول.
- **Rules:** الرد بالعربية. لا مفاتيح secret/service_role في أي ملف. لا تقترح تفعيل 2FA (مفعّلة). التحديث: GitHub ← Add file ← Upload files ← `index.html` فقط ← Commit ← دقيقة ← Ctrl+F5 ← تأكد من رقم الإصدار أسفل القائمة.
 