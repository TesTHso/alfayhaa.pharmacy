# موقع صيدلية الفيحاء (Cloudflare Pages)

## الملفات
- index.html : الصفحة الرئيسية
- admin.html : لوحة الإدارة (محمية بكلمة مرور)
- assets/logo.jpg : الشعار الرسمي (كما أرسلته، بدون أي تعديل)
- data/default.json : البيانات الافتراضية
- functions/api/* : واجهات الحفظ (Cloudflare Functions)

## تغيير الشعار
لوحة الإدارة > الشعار الرسمي > اختر صورة > رفع الشعار. (أو استبدل assets/logo.jpg بنفس الاسم).

## تعديل الأرقام والحسابات والعنوان والخريطة
admin.html > عدّل الحقول > حفظ التغييرات.
الحسابات الفارغة تظهر "قريباً" ولا تعمل حتى تضيف رابطها (يبدأ بـ https://).

## النشر من الهاتف
1. أنشئ حساباً في github.com وأنشئ مستودعاً (Repository) جديداً.
2. من المتصفح: Add file > Upload files، وارفع محتويات المشروع (يجب أن تبقى المجلدات functions و assets و data و js كما هي).
3. ادخل dash.cloudflare.com > Workers & Pages > Create > Pages > Connect to Git، اختر المستودع.
   Framework: None — Build command: فارغ — Output directory: /
4. بعد أول نشر: Workers & Pages > KV > Create namespace باسم fayhaa-settings.
5. مشروع Pages > Settings > Bindings > Add > KV namespace: الاسم SETTINGS واختر الـ namespace.
6. Settings > Variables and Secrets > Add: الاسم ADMIN_PASSWORD (نوع Secret) والقيمة كلمة مرور قوية.
7. Deployments > Retry deployment (لتفعيل الإعدادات).
8. افتح: https://اسم-مشروعك.pages.dev/admin.html

ملاحظة: كلمة المرور محفوظة كـ Secret في Cloudflare فقط، وليست في أي ملف.
