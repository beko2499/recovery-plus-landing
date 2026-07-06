# Recovery Plus — صفحة الهبوط

صفحة هبوط ثابتة (Static) لتطبيق **ريكفري بلس** — لا تحتاج أي Build أو Backend.

## المحتويات

```
landing/
├── index.html          # الصفحة كاملة (HTML + CSS + JS في ملف واحد)
└── assets/img/         # لقطات شاشة التطبيق (WebP) + رموز QR للمتاجر
```

## التشغيل محليًا

```bash
cd landing
python -m http.server 4173
# ثم افتح http://localhost:4173
```

## النشر

ارفع مجلد `landing` كما هو على أي استضافة ثابتة:
- **Netlify / Vercel / Cloudflare Pages**: اسحب المجلد وأفلته.
- **استضافة عادية (cPanel)**: ارفع المحتويات إلى `public_html`.

## ملاحظات تقنية

- الخلفية ثلاثية الأبعاد في الهيرو مبنية بـ **Three.js** (CDN) — طريق ليلي متحرك بشبكة سلكية حمراء مع جزيئات متوهجة وتفاعل مع حركة الماوس.
- تتعطل الحركة تلقائيًا مع `prefers-reduced-motion` وعند إخفاء التبويب (توفير للبطارية).
- الخط: Cairo من Google Fonts. الاتجاه RTL بالكامل.
- روابط المتاجر:
  - App Store: https://apps.apple.com/ae/app/id6756879455
  - Google Play: https://play.google.com/store/apps/details?id=com.moharamradwanuae.recoveryplus
