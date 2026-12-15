# موقع محمود حسن — متخصص SEO للمتاجر الإلكترونية

موقع شخصي ثابت (HTML + CSS) بدون أي أدوات بناء، جاهز للنشر على Vercel.

## الهيكل

```
index.html          الصفحة الرئيسية (المحتوى + الـ SEO + Schema)
404.html            صفحة الخطأ
assets/css/style.css  كل التنسيقات
assets/img/         الصور بصيغة WebP + og.jpg لمعاينة المشاركة
vercel.json         إعدادات Vercel: headers أمنية، كاش، روابط نظيفة
robots.txt, sitemap.xml, favicon.svg
```

## النشر على Vercel

1. ارفع محتويات المجلد على ريبو GitHub.
2. في vercel.com اختر **Add New ← Project** ثم استورد الريبو.
3. سمّ المشروع `mahmoud-hassan-seo`، واترك **Framework Preset: Other** وأي إعدادات Build فارغة، ثم **Deploy**.

## بعد أول نشر

الدومين المكتوب في الملفات هو `https://mahmoud-hassan-seo.vercel.app`. لو الدومين الفعلي مختلف (أو ربطت دومين خاص)، بدّله في الملفات الثلاثة:

- `index.html` (canonical وog:url وog:image وبيانات Schema)
- `robots.txt`
- `sitemap.xml`

ثم أضف الموقع في Google Search Console وأرسل `sitemap.xml`.

## التعديل

- **النصوص والأرقام:** داخل `index.html`.
- **الألوان والخطوط:** أول `:root` في `assets/css/style.css`.
- **الصور:** استبدل الملف في `assets/img/` بنفس الاسم.
