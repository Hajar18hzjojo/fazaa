<div align="center">

<img src="media/cover.jpg" alt="فزعة: درون وقائي وإغاثي" width="100%">

# فزعة · Fazaa

**درون وقائي وإغاثي: يمسح الأودية في الأوقات العادية، وينقذ الناس وقت السيول.**<br>
*A preventive and rescue drone: it scans valleys on normal days and saves people during floods.*

[🌐 الموقع التفاعلي · Live demo](https://hajar18hzjojo.github.io/fazaa/) ·
[📽️ العرض التقديمي · Presentation (PDF)](https://drive.google.com/file/d/1D2ZD2T0TQfG13N_gQum6bGtotKrlER6a/view) ·
[🎬 فيديو العرض · Demo video](media/demo.mp4)

<img src="media/preview.gif" alt="محاكاة وضع الطوارئ: رصد حراري ثم مسار آمن لسيارة الدفاع المدني" width="560">

</div>

---

<div dir="rtl">

## عن المشروع

مشروع **فزعة** قدّمه فريقنا في تحدي **Drone Challenge 360°** ضمن معسكر **Drone Engineering Bootcamp** الذي نظّمه نادي طويق بجامعة الملك عبدالعزيز. يمرّ المشروع بمراحل التحدي الثلاث: تحديد المشكلة، ثم اقتراح الحل، ثم البروتوتايب.

## المشكلة

- **خطر صامت:** آبار مكشوفة وانهيارات أرضية في المناطق البرية تسبب حوادث سقوط، ولا يُعرف مكانها غالبًا إلا بعد وقوع الحادثة. تلقّت وزارة البيئة والمياه والزراعة **6,464 بلاغًا** عن آبار مكشوفة من بداية 2025 حتى منتصف 2026.
- **خطر مفاجئ:** السيول تحتجز المركبات والأشخاص في الأودية، وتحتاج فرق الدفاع المدني وقتًا لتحديد مواقعهم وإيجاد طريق آمن إليهم. في أسبوع واحد من سيول أبريل 2016 احتُجزت **858 مركبة**، واحتاج **915 شخصًا** إلى الإنقاذ.

## الحل: درون واحد بوضعين

| الوضع الوقائي (المسح الدوري) | وضع الطوارئ (أثناء السيول وبعدها) |
|---|---|
| يمسح الأودية والمناطق البرية بمسار منتظم | يبدأ تلقائيًا عند صدور تنبيهات الأرصاد |
| يكتشف الآبار المكشوفة والانهيارات الأرضية | يمسح مجاري السيول ويقيس منسوب المياه |
| يرسل الإحداثيات إلى الأمانات والبلديات لتسويرها ومعالجتها | يرصد العالقين والمركبات بالكاميرا الحرارية |
| | يحدد أقرب مسار آمن ويرسله لفرق الدفاع المدني |

## آلية العمل

```mermaid
flowchart TD
    A([تشغيل الدرون والنظام]) --> B{هل صدر تنبيه سيول من الأرصاد؟}
    B -- لا --> C[مسح دوري للمناطق البرية والأودية]
    C --> D[اكتشاف الآبار المكشوفة والانهيارات<br>LiDAR + GPS]
    D --> E[إرسال الإحداثيات للأمانات والبلديات]
    B -- نعم --> F[مسح مجاري السيول وقياس منسوب المياه]
    F --> G[رصد العالقين والمركبات بالكاميرا الحرارية]
    G --> H[تحديد أقرب مسار آمن وتوجيه الدفاع المدني]
    E --> Z([تحديث البيانات وحفظ الأرواح])
    H --> Z
```

## البروتوتايب: الموقع التفاعلي

صفحة واحدة تعمل على الجوال والكمبيوتر، وفيها نموذجان ثلاثيّا الأبعاد:

1. **محاكاة تلقائية:** وادٍ صحراوي يعرض الوضعين خطوة بخطوة، مع لوحة جانبية تشرح ما يفعله الدرون في كل مرحلة ولماذا.
2. **تجربة تحكم:** يقود الزائر الدرون بلوحة المفاتيح أو بجويستك على الجوال، في مهمة وقائية لاكتشاف المخاطر المخفية، أو مهمة طوارئ فيها سيل يتطور: رصد حراري للعالقين، وإسقاط طوق نجاة، وتوجيه سيارة الدفاع المدني، وبلاغ عاجل أثناء اللعب.

ويدعم الموقع اللغتين العربية والإنجليزية، والوضعين الفاتح والداكن.

| الوضع الوقائي | السيل |
|---|---|
| <img src="media/sim-preventive.jpg" alt="الدرون يكتشف بئرًا مكشوفة ويرسل إحداثياتها"> | <img src="media/sim-flood.jpg" alt="ارتفاع الماء في مجرى الوادي مع المطر"> |
| **الرصد الحراري** | **المسار الآمن** |
| <img src="media/sim-thermal.jpg" alt="الكاميرا الحرارية تكشف العالقين"> | <img src="media/sim-safe-route.jpg" alt="سيارة الدفاع المدني على المسار الآمن"> |

## المكوّنات التقنية المقترحة

- **كاميرا حرارية** لرصد العالقين في المطر والظلام.
- **GPS / GNSS** لإحداثيات دقيقة ومسار طيران مبرمج.
- **ليدار أو حساس مسافة** لقياس التضاريس ومنسوب المياه.
- **اتصال 4G/LTE مع راديو احتياطي** لإرسال البلاغات للجهات المختصة.

## التقنيات المستخدمة في الموقع

HTML وCSS وJavaScript في ملف واحد، مع [Three.js r128](https://threejs.org/) وOrbitControls للمشاهد ثلاثية الأبعاد. لا يحتاج الموقع إلى أي تثبيت.

## التشغيل

- افتح `index.html` في المتصفح مباشرة (يحتاج اتصالًا بالإنترنت لتحميل Three.js).
- أو زر النسخة المنشورة على GitHub Pages من الرابط أعلاه.

## الفريق

هاجر الحرز · سهام ال عوض · أثير الجعيد · جوري الحربي · ليان السويد

## المصادر

الأرقام تقريبية ومنقولة من تقارير صحفية عن جهات رسمية:

- [صحيفة الوطن (يونيو 2026)](https://www.alwatan.com.sa/article/1182441): بلاغات الآبار المكشوفة لدى وزارة البيئة والمياه والزراعة.
- [وزارة البيئة والمياه والزراعة](https://www.mewa.gov.sa/ar/MediaCenter/News/Pages/News3762020.aspx): مشروع ردم الآبار المهجورة.
- [صحيفة المدينة (أبريل 2016)](https://www.al-madina.com/article/443115): إحصائية الدفاع المدني للسيول.
- [Drone Efficacy Study, EENA و DJI (2018)](https://enterprise.dji.com/whitepaper/drone-efficacy-study-eena-dji-sar): أثر الدرون في البحث والإنقاذ.

</div>

---

## English

**Fazaa** is our team's project for the **Drone Challenge 360°**, part of the **Drone Engineering Bootcamp** organized by Tuwaiq Club at King Abdulaziz University.

### The problem
- **A silent hazard:** uncovered wells and landslides in open land cause falls, and their locations are often known only after an accident. The Ministry of Environment, Water and Agriculture received **6,464 reports** of uncovered wells from early 2025 to mid-2026.
- **A sudden hazard:** flash floods trap vehicles and people in valleys, and Civil Defense teams need time to locate them and find a safe way in. In one week of floods in April 2016, **858 vehicles** were trapped and **915 people** needed rescue.

### The solution: one drone, two modes
- **Preventive mode:** routinely scans valleys and open land, detects uncovered wells and landslides, and sends their coordinates to municipalities so they can be fenced or fixed.
- **Emergency mode:** triggered by weather alerts, it scans flood channels, measures water levels, finds stranded people with a thermal camera, and sends Civil Defense teams the nearest safe route.

### Prototype
A single-page interactive website (Arabic/English, light/dark) with two 3D models built in Three.js:
1. **Automatic simulation** of both modes with a side panel explaining each stage.
2. **Flight game** where you pilot the drone: find hidden hazards, or run a full flood rescue with thermal search, life-ring drops, Civil Defense dispatch and an urgent mid-mission report.

**Run it:** open `index.html` in a browser (an internet connection is needed to load Three.js), or visit the GitHub Pages link above.

### Team
Hajar Alharz · Siham Al Awadh · Atheer Aljuaid · Jouri Alharbi · Layan Alsuwaid
