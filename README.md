# Ilya-PS Labs Portal

<div align="center">
  <img src=".github/assets/banner.svg" alt="Ilya-PS Labs Banner" width="100%" />
</div>

المستودع الرسمي لواجهة منظمة **Ilya-PS Labs** وموقعها التعريفي الثابت، مع أتمتة نشر كاملة عبر **GitHub Actions** إلى **GitHub Pages**.

## هيكل المشروع

```text
ilya-ps-labs-portal/
├── .github/
│   ├── assets/
│   │   └── banner.svg          # بنر المنظمة الرسمي (1200x320)
│   ├── profile/
│   │   └── README.md           # واجهة صفحة منظمة GitHub
│   └── workflows/
│       └── deploy.yml          # سير عمل النشر التلقائي على GitHub Pages
├── .gitignore
├── CONTRIBUTING.md             # إرشادات المساهمة
├── LICENSE                     # رخصة MIT
├── README.md                   # دليل المستودع والتشغيل
├── SECURITY.md                 # سياسة الإبلاغ الأمني
└── site/
    ├── assets/
    │   └── banner.svg          # نسخة البنر للاستخدام في الموقع ووسوم المشاركة
    ├── favicon.svg             # أيقونة الموقع
    ├── index.html              # الصفحة التعريفية الرئيسية (RTL + JSON-LD + SEO)
    ├── robots.txt              # إعدادات الزحف لمحركات البحث
    └── sitemap.xml             # خريطة الموقع
```

## المعاينة المحلية

يمكنك معاينة الموقع محلياً بدون أي حزم خارجية:

```bash
python3 -m http.server 8080 --directory site
```

ثم افتح `http://localhost:8080` في المتصفح.

## النشر على GitHub Pages

1. أنشئ منظمة على GitHub باسم `ilya-ps-labs` (أو الاسم المتاح لك)، ثم أنشئ مستودعاً عاماً باسم `ilya-ps-labs-portal`.
2. إذا غيّرت اسم المنظمة أو المستودع أو ربطت نطاقاً مخصصاً، حدّث الرابط الأساسي في الملفات التالية:
   - `site/index.html` (`canonical`, `og:url`, وبيانات `JSON-LD`)
   - `site/robots.txt`
   - `site/sitemap.xml`
   - `.github/profile/README.md`
3. ارفع الملفات إلى الفرع الرئيسي `main`:

```bash
git init
git add .
git commit -m "feat: initial Ilya-PS Labs portal and org docs"
git branch -M main
git remote add origin https://github.com/ilya-ps-labs/ilya-ps-labs-portal.git
git push -u origin main
```

4. من إعدادات المستودع: **Settings → Pages → Source** اختر **GitHub Actions**.
5. أضف رابط الموقع في **Google Search Console** وأرسل `sitemap.xml`.

## النشر البديل عبر Cloudflare Pages

- اربط المستودع بحساب Cloudflare Pages.
- اجعل **Build output directory** هو `site` مع ترك أمر البناء فارغاً.

## الرخصة

هذا المشروع مرخص بموجب [رخصة MIT](LICENSE).
