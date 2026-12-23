# NZXT-ESC - أفضل تكامل ويب لأجهزة NZXT

### محرر تخطيط تخصيص الشاشة المتقدم لأجهزة NZXT Kraken AIO

خصّص شاشة LCD في NZXT Kraken بتخطيطات السحب والإفلات، ودرجات حرارة CPU/GPU وبيانات النظام، ورسومات المستشعرات، والطقس المباشر، والصور، وملفات GIF، والفيديو، والساعات، والتواريخ، والعدّ التنازلي، والتشغيل الحالي، وصور الأغلفة، والمصورات الصوتية عبر **NZXT CAM Web Integration**. ويمكنك الآن أيضًا [تشغيل الألعاب على شاشة Kraken LCD](#games).

[![Latest Release](https://img.shields.io/github/v/release/mrgogo7/nzxt-esc?style=flat-square&label=release&color=8b5cf6)](https://github.com/mrgogo7/nzxt-esc/releases/latest)
[![NZXT CAM](https://img.shields.io/badge/NZXT%20CAM-Web%20Integration-8b5cf6?style=flat-square)](https://nzxt-esc.com/)
[![Languages](https://img.shields.io/badge/languages-25-22c55e?style=flat-square)](#languages)
[![License](https://img.shields.io/badge/license-CC%20BY--NC%204.0-lightgrey?style=flat-square)](#license)

[الفتح في NZXT CAM](https://cam-redirect.nzxt.com/action/load-web-integration?url=https://nzxt-esc.com/)
· [فتح المعاينة المباشرة](https://nzxt-esc.com/)
· [الألعاب](#games)
· [أجهزة Kraken المدعومة](#supported-nzxt-kraken-lcd-models)
· [المزايا](#features)
· [البدء السريع](#quick-start)
· [الأسئلة الشائعة](#faq)

  <img src="https://github.com/mrgogo7/nzxt-esc/blob/main/docs/nzxt-esc-editor.png"
       alt="NZXT-ESC drag-and-drop NZXT Kraken LCD layout editor"
       width="70%" />

> [!NOTE]
> **NZXT-ESC مشروع مجتمعي مستقل.** وهو غير تابع لشركة NZXT، ولا تدعمه أو ترعاه أو تُقرّه الشركة.

إذا حسّن NZXT-ESC من إعدادك، يمكنك دعم استمرار تطويره:

[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-support-ffdd00?style=for-the-badge)](https://buymeacoffee.com/mrgogo)

## تخصيص شاشة NZXT Kraken LCD دون تخطيطات ثابتة

يحوّل NZXT-ESC شاشة NZXT Kraken إلى لوحة تصميم حرة. ضع كل مستشعر أو رسم أو ساعة أو عنصر طقس أو صورة أو وسائط في المكان الذي تريده تمامًا. غيّر الحجم وأدِر العناصر ورتّبها وأعد تسميتها واقفلها ونسّقها مباشرة على المعاينة، وشاهد النتيجة مباشرة عبر NZXT CAM.

لا يتطلب المحرر الأساسي **حسابًا** ولا **تثبيتًا منفصلًا لدى المستخدم**. تبقى الإعدادات المسبقة والوسائط المحلية في تخزين المتصفح. تستخدم عناصر التراكب الموسيقية الاختيارية تطبيق [NowPlaying.WebSocket](https://github.com/mrgogo7/NowPlaying.WebSocket) المحلي لنظام Windows.

<a id="games"></a>

## العب على شاشة NZXT Kraken LCD

<a href="https://nzxt-esc.com/">
  <img src="https://github.com/mrgogo7/nzxt-esc/blob/main/docs/NZXT-ESC-Block-Breaker-v6.12.23.webp"
       alt="لعبة Block Breaker على شاشة Kraken LCD في مبرد AIO دائري، بمكعبات مقوسة وليزر وقنابل وكومبو، تُلعب عبر NZXT-ESC"
       align="left"
       width="36%" />
</a>

تستطيع شاشة مبرد AIO لديك أن تفعل أكثر من عرض درجات الحرارة. العب **Block Breaker** مباشرة على Kraken: تعمل اللعبة على شاشة LCD الدائرية، وتصبح نافذة NZXT-ESC في NZXT CAM وحدة التحكم الخاصة بك.

صُممت اللعبة للشاشة الدائرية: حافة الشاشة هي الجدار، والمكعبات على شكل أقواس، والمضرب يتحرك على طول الحافة. التقط التعزيزات، واصنع سلاسل الكومبو، وأطلق الليزر والقنابل، واكتشف إلى أي مدى تصل بينما تزداد المراحل صعوبة.

للبدء، افتح بطاقة NZXT-ESC في NZXT CAM، واختر **Configure**، ثم اضغط **لعبة** بجوار **استكشاف**. العب بالفأرة أو بالمفتاحين <kbd>A</kbd> / <kbd>D</kbd>. وهناك ألعاب أخرى ضمن الخطة.

<sub>تتطلب اللعبة معدل إطارات لا يقل عن 20 FPS في Web Integration ضمن NZXT CAM، لذلك لا تعمل على شاشات سلسلة Kraken Z (Z53 وZ63 وZ73).</sub>

<br clear="left" />

<a id="supported-nzxt-kraken-lcd-models"></a>

## أجهزة NZXT Kraken LCD المدعومة

يدعم NZXT-ESC مبردات NZXT Kraken AIO السائلة ذات شاشات LCD والمزوّدة بدعم NZXT CAM Web Integration، بما في ذلك أجيال Kraken Elite وKraken Plus وKraken وKraken Z الحالية والسابقة.

NZXT Kraken Elite (2024)
NZXT Kraken Elite 240
NZXT Kraken Elite 360
NZXT Kraken Elite 240 RGB
NZXT Kraken Elite 280 RGB
NZXT Kraken Elite 360 RGB
NZXT Kraken Elite 420 RGB
NZXT Kraken Plus (2025)
NZXT Kraken Plus 240
NZXT Kraken Plus 280
NZXT Kraken Plus 360
NZXT Kraken Plus 240 RGB
NZXT Kraken Plus 360 RGB
NZXT Kraken Elite (2023)
NZXT Kraken Elite 240 (2023)
NZXT Kraken Elite 280 (2023)
NZXT Kraken Elite 360 (2023)
NZXT Kraken Elite 240 RGB (2023)
NZXT Kraken Elite 280 RGB (2023)
NZXT Kraken Elite 360 RGB (2023)
NZXT Kraken (2023)
NZXT Kraken 240
NZXT Kraken 280
NZXT Kraken 360
NZXT Kraken 240 RGB
NZXT Kraken 280 RGB
NZXT Kraken 360 RGB
NZXT Kraken Z Series
NZXT Kraken Z53
NZXT Kraken Z63
NZXT Kraken Z73
NZXT Kraken Z53 RGB
NZXT Kraken Z63 RGB
NZXT Kraken Z73 RGB

يعمل NZXT-ESC على تكييف التخطيط تلقائيًا مع دقة شاشة Kraken LCD وحجمها وشكلها، كما تُبلَغ عبر واجهة برمجة NZXT CAM، ما يتيح عرض التخطيطات المخصصة، وعناصر تراكب المستشعرات، والخلفيات المتحركة، والرسوم البيانية، والوسائط عبر NZXT CAM Web Integration.

<a id="quick-start"></a>
## البدء السريع

### الفتح مباشرة داخل NZXT CAM

[![Open NZXT-ESC in NZXT CAM](https://img.shields.io/badge/Open%20NZXT--ESC%20in-NZXT%20CAM-8b5cf6?style=for-the-badge)](https://cam-redirect.nzxt.com/action/load-web-integration?url=https://nzxt-esc.com/)

1. انقر على **Open NZXT-ESC in NZXT CAM**.
2. اسمح لمتصفحك بفتح NZXT CAM.
3. أكّد **Load Web Integration**.
4. افتح بطاقة Web Integration الجديدة واختر **Configure**.
5. أنشئ تخطيطك؛ تُزامَن التغييرات مع شاشة Kraken.

<details>
<summary><strong>الإعداد اليدوي داخل NZXT CAM</strong></summary>

1. افتح **NZXT CAM**.
2. انتقل إلى **Lighting → Kraken → LCD Display**.
3. اختر **Web Integration**.
4. افتح إعدادات **Custom Web Integration**.
5. أدخل:

   ```text
   https://nzxt-esc.com/
   ```

6. اختر **Apply** ثم **Add as Card**.
7. افتح البطاقة الجديدة واختر **Configure**.

<p align="center">
  <img src="https://github.com/user-attachments/assets/40ddafa3-77b9-4320-b50a-9df137cfd4e7"
       alt="NZXT CAM Web Integration setup screen"
       width="48%" />
  <img src="https://github.com/user-attachments/assets/445b8470-219a-45b2-b4e4-b10ba034ee99"
       alt="Add NZXT-ESC as an NZXT CAM Web Integration card"
       width="48%" />
</p>

</details>

## شاهده أثناء العمل

<p align="center">
  <img src="https://github.com/mrgogo7/nzxt-esc/blob/main/docs/newdemo1.gif"
       alt="Custom NZXT Kraken LCD preset created with NZXT-ESC"
       width="48%" />
  <img src="https://github.com/mrgogo7/nzxt-esc/blob/main/docs/newdemo2.gif"
       alt="Animated NZXT Kraken display layout in NZXT-ESC"
       width="48%" />
</p>
<p align="center">
  <img src="https://github.com/mrgogo7/nzxt-esc/blob/main/docs/demo-live1.gif"
       alt="Live NZXT CAM sensor overlay on a Kraken LCD"
       width="48%" />
  <img src="https://github.com/mrgogo7/nzxt-esc/blob/main/docs/demo-live2.gif"
       alt="Custom animated Kraken LCD screen running through NZXT CAM"
       width="48%" />
</p>

<a id="features"></a>
## المزايا

| الإمكانية | ماذا تمنحك |
|---|---|
| **محرر تخطيط حر الشكل** | اسحب كل عنصر وغيّر حجمه ودوّره وبدّل طبقاته واقفله وأعد تسميته وحدد موضعه بدقة. |
| **تعديل سريع على المعاينة** | انقر نقرًا مزدوجًا على أي عنصر لتغيير مظهره في مكانه، أو استخدم شريط الأدوات الذي يظهر بجوار العنصر المحدد. |
| **بيانات مستشعرات NZXT CAM الحية** | أنشئ عروضًا مخصصة للمعالج وكرت الشاشة والذاكرة وحرارة السائل والطاقة والتردد وسرعة المروحة. |
| **رسومات مستشعرات بأنماط كثيرة** | اجمع الرسومات الشعاعية والشريطية والدائرية والمثلثية ومخططات السجل في تخطيط واحد. |
| **ألوان تتبع مستشعراتك** | اجعل النصوص والقيم والأيقونات والرسومات تغيّر لونها كلما ارتفعت الحرارة والحمل. |
| **الطقس المباشر** | اعرض الأحوال الحالية ودرجة الحرارة وتوقعات لعدة أيام لمدينتك. |
| **الساعات والتواريخ والمؤقتات** | ساعات رقمية وتناظرية، وتنسيقات تاريخ مخصصة، وعدّ تنازلي وتصاعدي. |
| **خلفيات متحركة** | استخدم الألوان والتدرجات والصور المحلية وملفات GIF وفيديو MP4 وGIPHY وروابط الوسائط المباشرة وYouTube وPinterest. |
| **تكامل التشغيل الحالي** | اعرض صورة الغلاف ومعلومات المقطع وتقدّمه ومؤثرات تتفاعل مع الصوت من عميل Windows محلي. |
| **ألعاب على شاشة Kraken** | العب [Block Breaker](#games) على شاشة المبرد الدائرية، مع نافذة NZXT CAM كوحدة تحكم. |
| **الاستكشاف والمكتبة** | تصفّح إعدادات المجتمع المسبقة، وأعجب بما تحب، وعدّل كل جزء، واحتفظ بمجموعتك الخاصة. |
| **شارك مع المجتمع** | أرسل تخطيطك للمراجعة وشاهده منشورًا في Explore وفي معرض الإعدادات المسبقة. |
| **تخزين محلي أولًا** | تستخدم الإعدادات المسبقة LocalStorage؛ وتُخزَّن الوسائط المحلية في IndexedDB وتبقى على جهازك. |
| **محرر متعدد اللغات** | استخدم الواجهة بـ 25 لغة مدعومة. |

### عناصر التراكب

تجمع قائمة إضافة تراكب العناصر في أربع فئات واضحة:

| المحتوى | البيانات | الوقت | الصوت |
|---|---|---|---|
| نص | مستشعر | ساعة | صورة الغلاف |
| شكل | الطقس | ساعة تناظرية | نص التشغيل الحالي |
| أيقونة | رسم بياني شعاعي | تاريخ | رسم بياني للتقدم |
| ملصق | رسم بياني شريطي | عدّ تنازلي | مصور الأعمدة |
| صور وGIF | رسم بياني دائري | عدّ تصاعدي | مصور الموجة |
|  | مخطط المستشعر |  | مصور الدائرة |
|  | رسم بياني مثلثي |  |  |

- **نص** عناوين وتسميات وتعليقات مع Google Fonts وتعبئة متدرجة وحدود وظلال.
- **شكل** لوحات وفواصل وإطارات مع تعبئة وتدرج وحدود وإضاءة ناعمة.
- **أيقونة** مكتبة أيقونات كبيرة قابلة للبحث.
- **ملصق** ابحث عن ملصقات متحركة من GIPHY وضعها في التصميم.
- **صور وGIF** استخدم صورة كخلفية بملء الشاشة أو كصورة أمامية حرة الموضع.
- **مستشعر** أي قيمة عتاد مباشرة مع تحكم كامل في الوحدات والتنسيق.
- **الطقس** درجة الحرارة، والأحوال، والإحساس الفعلي، والعظمى والصغرى، والرطوبة، والرياح، واحتمال المطر، ومؤشر الأشعة فوق البنفسجية، والضغط، والشروق والغروب، للآن أو اليوم أو الغد أو الأيام القادمة.
- **الرسوم البيانية الشعاعية والشريطية والدائرية والمثلثية** مؤشرات مستشعرات مباشرة بأنماط كثيرة، مع تدرجات وحدود وظلال وأجزاء قابلة للضبط.
- **مخطط المستشعر** مخطط مباشر لسجل المستشعر.
- **العدّ التنازلي والتصاعدي** الوقت المتبقي حتى تاريخ معيّن (أو تكراره التالي) والوقت المنقضي منذ تاريخ بدء.
- **صورة الغلاف** غلاف المقطع قيد التشغيل بخمسة أنماط، مع مؤثرات وحلقة.
- **رسم بياني للتقدم** تقدّم المقطع قيد التشغيل بأنماط كثيرة.
- **مصور الأعمدة والموجة والدائرة** طيف صوتي في الوقت الفعلي.

يستخدم كل عنصر نفس أسلوب العمل المرئي حيثما أمكن: حدده في المعاينة أو في قائمة الطبقات، ثم اضبط موضعه وحجمه ودورانه وترتيبه ونمطه وإعداداته الخاصة بنوعه. وتسهّل لوحة الطبقات المخصصة العثور على كل العناصر والخلفية وإظهارها وإخفاءها وإعادة ترتيبها.

### ألوان تتبع مستشعراتك

يمكن لعناصر النص والمستشعر والأيقونة والرسومات أن تأخذ لونها من قيمة مستشعر مباشرة. اختر مقياسًا جاهزًا مثل كلاسيكي أو جليد ونار أو من الأبيض إلى الأحمر أو نيون، أو أنشئ مقياسك الخاص: أضف نقاط ألوان، واسحبها إلى مكانها، واختر انتقالًا سلسًا أو متدرجًا. بهذا تبقى قراءة CPU زرقاء جليدية في وضع الخمول وتتحول إلى الأحمر تحت الحمل، دون أي إعداد إضافي.

### مراقبة العتاد

أنشئ تخطيطات حية باستخدام بيانات مراقبة NZXT CAM المتاحة، بما في ذلك:

`حرارة المعالج` · `حمل المعالج` · `تردد المعالج` · `طاقة المعالج` · `سرعة مروحة المعالج` · `حرارة معالج الرسومات` · `حمل معالج الرسومات` · `تردد معالج الرسومات` · `طاقة معالج الرسومات` · `سرعة مروحة معالج الرسومات` · `استخدام الذاكرة` · `حرارة السائل` · `طاقة CPU + GPU` · `أسماء CPU وGPU`

يمكن للأنظمة متعددة معالجات الرسومات اختيار المعالج النشط تلقائيًا أو استخدام معالج رسومات محدد. كما يوفّر محرر المتصفح قيمًا تجريبية عند تعذّر الوصول إلى واجهة برمجة NZXT CAM، ما يتيح تصميم التخطيطات ومعاينتها رغم ذلك.

### الخلفيات والوسائط

استخدم لونًا صلبًا أو تدرجًا كأساس، ثم أضف وسائط من:

- ملفات PNG أو JPG أو GIF أو WebP أو MP4 محلية
- صور GIF متحركة من GIPHY
- روابط صور وفيديوهات مباشرة
- فيديوهات YouTube
- روابط وسائط Pinterest
- تصاميم جاهزة من Explore

يمكن تحديد موضع وسائط الخلفية وتحجيمها وملاءمتها ودمجها مع أي تخطيط تراكب. تُخزَّن الملفات المحلية في IndexedDB ولا يرفعها NZXT-ESC إلى أي مكان.

### الإعدادات المسبقة، استكشاف، والمكتبة

- احفظ ونظّم حتى **20 إعدادًا مسبقًا مخصصًا** في المكتبة المحلية.
- أنشئ كل إعداد مسبق بحد أقصى **40 عنصر تراكب**.
- استورد وصدّر ملفات الإعدادات المسبقة القابلة للتعديل للنسخ الاحتياطي أو المشاركة.
- اكتشف تخطيطات المجتمع في **Explore** مع اختيارات الرائج والشائع.
- أعجب بالتصاميم التي تحبها وافتح العرض التفصيلي قبل إضافتها.
- أضف إعدادًا مسبقًا من Explore، وخصّص كل جزء منه، واجعله خاصًا بك.
- **شارك مع المجتمع:** أرسل إعدادك المسبق للمراجعة وتابع حالته من قائمة إرسالاتك.
- اكتشف تصاميم قابلة للتنزيل في [معرض إعدادات NZXT Kraken LCD المسبقة](https://nzxt-esc.com/gallery/).
- حافظ على تزامن التعديل وعرض Kraken بين عرضَي NZXT CAM.

### إرشادات مدمجة

نصائح قصيرة بعنوان "طريقة الاستخدام" ودروس تعليمية موجودة داخل المحرر ومرتبطة بالعنصر المحدد، لتتعلم كل أداة أثناء التصميم.

## التشغيل الحالي والمصور الصوتي

يعمل عميل [NowPlaying.WebSocket](https://github.com/mrgogo7/NowPlaying.WebSocket) الاختياري لنظام Windows محليًا، ويرسل بيانات جلسة الوسائط وطيف الصوت إلى NZXT-ESC عبر اتصال WebSocket محلي.

استخدمه لإضافة:

- **صورة الغلاف** غلاف المقطع الحالي بخمسة أنماط، مع مؤثرات وحلقة
- **نص التشغيل الحالي** العنوان أو الفنان أو الألبوم مع تمرير النصوص الطويلة
- **رسم بياني للتقدم** تقدّم المقطع قيد التشغيل بأنماط كثيرة
- **مصور الأعمدة والموجة والدائرة** مؤثرات طيف وشكل موجي قابلة للتخصيص في الوقت الفعلي

وهو غير مقتصر على Spotify. يقرأ التطبيق المساعد جلسات وسائط Windows المدعومة ومخرجات الصوت من المتصفحات ومشغلات الوسائط والتطبيقات الأخرى.

<a id="languages"></a>
## اللغات

يدعم المحرر حاليًا:

`English` · `Türkçe` · `Español` · `Deutsch` · `Português` · `Français`
· `Italiano` · `日本語` · `ไทย` · `Polski` · `Svenska` · `Nederlands`
· `한국어` · `Русский` · `हिन्दी` · `Bahasa Indonesia` · `Čeština`
· `Filipino` · `العربية` · `Bahasa Melayu` · `Ελληνικά` · `繁體中文` · `Tiếng Việt` · `Українська` · `Magyar`

**الوثائق المترجمة:**
[English](../README.md) ·
[Türkçe](README.tr.md) ·
[Español](README.es.md) ·
[Deutsch](README.de.md) ·
[Português-BR](README.pt-BR.md) ·
[Français](README.fr.md) ·
[Italiano](README.it.md) ·
[日本語](README.ja.md) ·
[ไทย](README.th.md) ·
[Polski](README.pl.md) ·
[Svenska](README.sv.md) ·
[Nederlands](README.nl.md) ·
[한국어](README.ko.md) ·
[Русский](README.ru.md) ·
[हिन्दी](README.hi.md) ·
[Bahasa Indonesia](README.id.md) ·
[Čeština](README.cs.md) ·
[Filipino](README.fil.md) ·
[العربية](README.ar.md) ·
[Bahasa Melayu](README.ms.md) ·
[Ελληνικά](README.el.md) ·
[繁體中文](README.zh-TW.md) ·
[Tiếng Việt](README.vi.md) ·
[Українська](README.uk.md) ·
[Magyar](README.hu.md)

## الخصوصية والتخزين المحلي

صُمم NZXT-ESC حول التخزين المحلي للمتصفح:

- تُخزَّن إعدادات الإعدادات المسبقة في **LocalStorage**.
- تُخزَّن الصور والفيديوهات المحلية في **IndexedDB**.
- لا تُرسَل قراءات مستشعرات NZXT CAM ولا الإعدادات المسبقة التي ينشئها المستخدم إلى أنظمة التحليلات.
- لا يجمع التطبيق عمدًا أي معلومات تعريف شخصية.

يستخدم الموقع الإنتاجي **Google Tag Manager** و**Google Analytics 4** لتحليلات منتج مجهولة الهوية اختيارية. تدير **CookieYes** موافقة المستخدم عند الحاجة، وتُفعَّل ملفات تعريف ارتباط Google Analytics وفقًا لخيارات موافقة المستخدم.

يستخدم الموقع المنشور أيضًا **Cloudflare Web Analytics**، المفعّل عبر Cloudflare Pages والعامل بشكل مستقل عن Google Tag Manager. يوفّر هذا تحليلات لحركة الموقع وأدائه تراعي الخصوصية دون استخدام ملفات تعريف الارتباط أو LocalStorage.

### المساهمة

نرحّب بالمساهمات وطلبات السحب المركّزة. قبل إجراء تغييرات معمارية، اقرأ:

- [CONTRIBUTING.md](../CONTRIBUTING.md)
- [ميثاق السلوك](../CODE_OF_CONDUCT.md)
- [سياسة الأمان](../SECURITY.md)

<a id="faq"></a>
## الأسئلة الشائعة

<details>
<summary><strong>هل أحتاج إلى تثبيت NZXT-ESC؟</strong></summary>

لا يتطلب المحرر الأساسي تثبيتًا منفصلًا. افتحه عبر NZXT CAM Web Integration. فقط عناصر التراكب الموسيقية الاختيارية تتطلب عميل NowPlaying.WebSocket المحلي لنظام Windows.

</details>

<details>
<summary><strong>هل يعمل NZXT-ESC دون NZXT CAM؟</strong></summary>

يمكن فتح المحرر في متصفح عادي، ويستخدم قيم مستشعرات تجريبية للتصميم. تتطلب المراقبة الحية للعتاد والعرض على شاشة Kraken وجود NZXT CAM Web Integration.

</details>

<details>
<summary><strong>ما أجهزة NZXT Kraken المدعومة؟</strong></summary>

يدعم NZXT-ESC مبردات **NZXT Kraken Elite، وKraken Plus، وKraken (2023)، وسلسلة Kraken Z** المزوّدة بشاشة LCD والتي توفّر وضع عرض NZXT CAM Web Integration.

راجع القائمة الكاملة في [أجهزة NZXT Kraken LCD المدعومة](#supported-nzxt-kraken-lcd-models).

</details>

<details>
<summary><strong>أين تُخزَّن الإعدادات المسبقة والوسائط المحلية؟</strong></summary>

تُخزَّن الإعدادات المسبقة في LocalStorage الخاص بالمتصفح، بينما تُخزَّن الصور والفيديوهات المحلية في IndexedDB. صدّر إعداداتك المسبقة المهمة بانتظام عند الانتقال إلى متصفح آخر أو تثبيت Windows آخر أو جهاز كمبيوتر آخر.

</details>

<details>
<summary><strong>هل تتطلب ميزة التشغيل الحالي تطبيق Spotify؟</strong></summary>

لا. يستخدم NowPlaying.WebSocket جلسات وسائط Windows المدعومة وصوت النظام، لذا يمكنه العمل مع المتصفحات والتطبيقات الأخرى المتوافقة.

</details>

<details>
<summary><strong>هل يمكن تعديل الإعدادات المسبقة من المجتمع؟</strong></summary>

نعم. الإعدادات المسبقة المستوردة من استكشاف قابلة للتعديل بالكامل بعد إضافتها إلى المكتبة.

</details>

<details>
<summary><strong>هل يمكنني مشاركة تخطيطي الخاص؟</strong></summary>

نعم. استخدم **شارك مع المجتمع** في المحرر لإرسال إعدادك المسبق للمراجعة. تظهر التصاميم المعتمدة في Explore وفي [معرض الإعدادات المسبقة](https://nzxt-esc.com/gallery/).

</details>

<details>
<summary><strong>من أين يحصل عنصر الطقس على بياناته؟</strong></summary>

أضف عنصر الطقس وأدخل مدينتك مرة واحدة. بعدها يعرض NZXT-ESC الأحوال الحالية والتوقعات لتلك المدينة على شاشة Kraken.

</details>

<details>
<summary><strong>كيف ألعب على شاشة NZXT Kraken LCD؟</strong></summary>

افتح NZXT-ESC عبر NZXT CAM Web Integration، واختر **Configure**، ثم اضغط **لعبة** بجوار **استكشاف**. تظهر Block Breaker على شاشة Kraken وتصبح نافذة NZXT-ESC وحدة التحكم. تُلعب اللعبة على شاشة Kraken، ولذلك لا تعمل في متصفح عادي.

</details>

<details>
<summary><strong>ما مبردات Kraken التي تشغّل Block Breaker؟</strong></summary>

طرازات Kraken المزودة بشاشة LCD التي يتيح فيها NZXT CAM ضبط معدل إطارات Web Integration على 20 FPS أو أكثر، مثل Kraken Elite وKraken Plus وKraken (2023). أما شاشات سلسلة Kraken Z فلا تبلغ هذا المعدل.

</details>

<details>
<summary><strong>كيف يعمل وصول الداعمين؟</strong></summary>

يُطوَّر NZXT-ESC ويُصان بشكل مستقل. وبعد أن تحصل على وقت كافٍ لتجربة المشروع بشكل حقيقي، قد يسألك NZXT-ESC عمّا إذا كنت ترغب في دعم تطويره المستمر أو منح نفسك وقتًا إضافيًا لاتخاذ القرار.

ليس من الضروري أن يكون الدعم ماليًا. فالملاحظات، وتقارير الأخطاء، والأفكار، ومشاركة المشروع، ومساعدة الآخرين على اكتشافه، وغيرها من المساهمات المجتمعية الهادفة، كلها تساعد NZXT-ESC على النمو.

تتوفر رموز وصول الداعمين لداعمي المشروع، ويمكن أيضًا منحها لأعضاء المجتمع الذين يساهمون بشكل ملموس في NZXT-ESC.

يُحتسَب وقت الاستخدام فقط أثناء تشغيل NZXT-ESC فعليًا على شاشة Kraken.

</details>

<a id="license"></a>
## الترخيص

يُصدَر NZXT-ESC بموجب ترخيص **المشاع الإبداعي نَسب المُصنَّف - غير تجاري 4.0 دولي (CC BY-NC 4.0)**.

**المسموح به:** استخدام NZXT-ESC ومشاركته وتعديله لأغراض غير تجارية، مع نسبه بوضوح إلى المشروع الأصلي وإضافة رابط إلى الترخيص.

**الاستخدام التجاري:** البيع أو التجميع أو التأجير أو الدمج في منتج مدفوع أو أي استخدام آخر بهدف الربح لا يشمله الترخيص، ويتطلب إذنًا كتابيًا مسبقًا من مالك المشروع.

**الاسم والشعار:** لا يشمل الترخيص اسم NZXT-ESC وشعاره. لا يجوز تقديم النسخ المعدلة أو المُشارَكة على أنها المشروع الرسمي أو أنها معتمدة منه.

راجع [LICENSE](../LICENSE) و[النص الكامل للترخيص](https://creativecommons.org/licenses/by-nc/4.0/legalcode).

## الدعم والمجتمع

- **الموقع الإلكتروني:** [nzxt-esc.com](https://nzxt-esc.com/)
- **YouTube:** [@nzxt-esc](https://youtube.com/@nzxt-esc)
- **Instagram:** [@nzxtesc](https://www.instagram.com/nzxtesc/)
- **آخر إصدار:** [GitHub Releases](https://github.com/mrgogo7/nzxt-esc/releases/latest)
- **الإبلاغ عن الأخطاء والأفكار:** [GitHub Issues](https://github.com/mrgogo7/nzxt-esc/issues)

تابع NZXT-ESC على YouTube وInstagram للاطلاع على العروض والميزات الجديدة والدروس وإعدادات المجتمع وتحديثات المشروع.

إذا احتلّ NZXT-ESC مكانًا في إعدادك، فهناك طرق عديدة لدعم المشروع: شارك ملاحظاتك وأفكارك، أبلغ عن الأخطاء، ساعد الآخرين على اكتشاف NZXT-ESC، ساهم في المجتمع - أو ببساطة اشترِ لي فنجان قهوة.

كل نوع من المساهمة يساعد NZXT-ESC على المضي قدمًا، بينما يساعد دعم القهوة على تغطية تكاليف الخادم وواجهة البرمجة والاستضافة والصيانة.

[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-support-ffdd00?style=for-the-badge)](https://buymeacoffee.com/mrgogo)

طوّره **جوكهان أكغول (mRGogo)** - مدعومًا بالقهوة وجداول نوم مثيرة للشك.

