# خريطة الملفات

```
index.html, login.html, register.html, forgot-password.html, guide.html
shop/       index (الكتالوج) · shops · product
customer/   home · new-request · matching · engineer · requests · request · invoice · notifications · profile · cart · orders · order
engineer/   home · requests · request · earnings · notifications · profile · shop · products · product-form · inventory · shop-orders · shop-order
admin/      home · engineers · requests · matching · services · users · shops · orders · disputes · refunds · reviews · finance · audit · notifications
css/techfix.css           نظام التصميم الموحد
js/techfix.js             النواة: الحالة (localStorage)، الإجراءات TF.A، الواجهة العامة، القشرة
js/commerce.js            المتجر والمخزون والاستردادات والنزاعات والماليات المشتقة (TF.C / TF.fin) والمحادثة
js/shared.js              مكونات مشتركة: الرأس، الإشعارات، بوابة الدفع المحاكاة، بطاقة المحادثة
js/public.js              صفحات الزائر
js/customer.js, engineer.js, admin.js     صفحات كل دور
js/extended.js            رحلات المتجر (عام/عميل/مهندس)
js/extended-admin.js      صفحات الإدارة الموسعة والماليات
js/icons.js               الأيقونات
docs/                     هذه الوثائق
```
ترتيب التحميل في كل صفحة: icons → techfix → shared → commerce → (public | customer | extended…) → ملف الدور. مفتاح الحالة `tf.release1` (الإصدار 4).
