<div dir="rtl" align="center">

# تعريب روبوكويست — Roboquest

تعريب عربي لِـ Roboquest: 2,895 نصًا تشمل القوائم والإعدادات وبطاقات المهارات والقصة وأسماء الأسلحة والأعداء والترقيات، يُثبَّت بملف واحد دون تعديل أي ملف أصلي في اللعبة.

![الإصدار](https://img.shields.io/github/v/release/yumorgan34-netizen/Roboquest-Arabic?style=flat-square&label=version&color=2ea44f)
![المنصة](https://img.shields.io/badge/platform-Windows-0b6fc2?style=flat-square)
![المحرك](https://img.shields.io/badge/engine-Unreal%20Engine%204-6e40c9?style=flat-square)
![السعر](https://img.shields.io/badge/price-free-2ea44f?style=flat-square)

[**⬇️ تحميل التعريب v1.1**](https://github.com/yumorgan34-netizen/Roboquest-Arabic/releases/latest) · [سجل الإصدارات](https://github.com/yumorgan34-netizen/Roboquest-Arabic/releases) · [الإبلاغ عن مشكلة](https://github.com/yumorgan34-netizen/Roboquest-Arabic/issues/new) · [ملاحظات الحقوق](NOTICE.md)

</div>

<div dir="rtl">

## المحتويات

- [عن التعريب](#عن-التعريب)
- [ما الذي يشمله](#ما-الذي-يشمله)
- [قبل التثبيت](#قبل-التثبيت)
- [التثبيت](#التثبيت)
- [إذا لم تعمل اللعبة بعد التثبيت](#إذا-لم-تعمل-اللعبة-بعد-التثبيت)
- [التحقق من الحزمة](#التحقق-من-الحزمة)
- [الإزالة والاستعادة](#الإزالة-والاستعادة)
- [أسئلة شائعة](#أسئلة-شائعة)
- [لقطات من اللعبة](#لقطات-من-اللعبة)
- [حدود التعريب](#حدود-التعريب)
- [سجل التغييرات](#سجل-التغييرات)
- [الاعتمادات والحقوق](#الاعتمادات-والحقوق)

## عن التعريب

التعريب يغطي 2,895 نصًا: القوائم والإعدادات، شاشة الفئات وبطاقات المهارات وأوصافها، القصة والحوارات، أسماء الأسلحة وسماتها، أسماء الأعداء والمستويات، تفاعلات اللعب، وترقيات المخيم. الحزمة مبنيّة على حزمة اللعبة الحالية (بصمة `80aba185…0a9bc4`) وترفض التثبيت على أي نسخة أخرى بدل أن تخلط ملفات نسختين. ملف الفرق 2.5 م.ب فقط ويُطبَّق على حزمة نسختك نفسها بعد التحقق من بصمتها، ثم يُبنى ملف حزمة التعريب (نحو 66 م.ب) ويتحقق البرنامج منه قبل الاستخدام.

| | |
|---|---|
| **اللعبة** | Roboquest — روبوكويست |
| **المعرّف على Steam** | [692890](https://store.steampowered.com/app/692890) |
| **المنصة** | Steam · Windows |
| **المحرك** | Unreal Engine 4.26 |
| **الإصدار** | v1.1 — 2026-12-13 |
| **حجم التعريب** | 40.5 م.ب |
| **صيغة التوزيع** | حزمة ZIP — ملفات ترجمة فقط |

## ما الذي يشمله

**الواجهة والإعدادات**

- القوائم الرئيسية وقوائم الإيقاف والإعدادات.
- شاشة الفئات وبطاقات المهارات وأوصافها.
- شاشات المخيم والترقيات والمخزون.

**القصة والحوارات**

- الحوارات ونصوص القصة والشخصيات.
- أسماء المستويات والأعداء والزعماء.
- تفاعلات اللعب والرسائل الظاهرة على الشاشة.

**الأسلحة والعتاد**

- أسماء الأسلحة وسماتها وأوصافها.
- بطاقات الترقية والاختيارات بين الجولات.

## قبل التثبيت

- نسخة أصلية من **Roboquest** على Steam (رقم اللعبة 692890) — Windows 10 أو 11.
- أن تكون الحزمة الأصلية `RoboQuest\Content\Paks\RoboQuest-WindowsNoEditor.pak` هي المدعومة (البصمة `80aba185…0a9bc4`، 66,244,572 بايت).
- إغلاق اللعبة تمامًا قبل التثبيت.
- لا تحتاج Python ولا أي برنامج إضافي، ولا اتصال بالإنترنت.
- صلاحيات مدير مطلوبة فقط إذا كانت اللعبة مثبتة داخل `Program Files`.

> [!IMPORTANT]
> التعريب مُختبَر على نسخة Steam · Windows من اللعبة. إذا حدّثت اللعبة تحديثًا كبيرًا فقد يتوقف التعريب عن العمل؛
> في هذه الحالة ارفع بلاغًا بدل تعديل ملفات اللعبة يدويًا.

## التثبيت

1. أغلق اللعبة تمامًا، وتأكد من عدم وجود `RoboQuest.exe` في مدير المهام.
2. أبقِ مجلد الحزمة كاملًا: البرنامج و`manifest.json` ومجلد `payload` بجانب بعضها.
3. شغّل `RoboquestArabicPatch.exe`. يبحث البرنامج عن اللعبة في مكتبات Steam، وإن لم يجدها اضغط «استعراض…» واختر المجلد الذي يضم `RoboQuest.exe`.
4. اضغط «تثبيت التعريب». يتحقق البرنامج أولًا من أن حزمة اللعبة أصلية، ثم يبني حزمة التعريب (نحو 66 م.ب) ويتحقق من بصمتها قبل استخدامها.
5. شغّل اللعبة من Steam. إن لم تظهر العربية: الإعدادات ← اللغة ← **«فارسی / Persian»**.

> لماذا الفارسية؟ قائمة لغات اللعبة مبنية في الكود ولا تعرف ثقافة عربية مستقلة، وخانة الفارسية هي الوحيدة التي ترسم الحروف العربية متصلة ومن اليمين إلى اليسار بخط اللعبة العربي الأصلي، لذلك كُتبت نصوص التعريب داخل ملفات اللغة الفارسية.

> الحزمة لا تحوي أي ملف من ملفات اللعبة الأصلية؛ ملف الفرق يُطبَّق على حزمة نسختك نفسها بعد التحقق من بصمتها.

> الحزمة تعمل دون اتصال بالإنترنت، ولا تضيف أي ملف تنفيذي إلى مجلد اللعبة.

## إذا لم تعمل اللعبة بعد التثبيت

إن أُغلقت اللعبة فورًا، أو بقيت على شاشة سوداء بعد شعار الاستوديو، أو تجمّدت في شاشة التحميل، فالمشكلة عندنا لا عندك. الترتيب الصحيح:

1. أغلق اللعبة، ثم شغّل `RoboquestArabicPatch.exe` واضغط «إزالة التعريب» للعودة إلى نسخة سليمة.
2. من Steam ← خصائص اللعبة ← الملفات المثبّتة ← **التحقق من سلامة ملفات اللعبة**.
3. جرّب اللعبة بالإنجليزية: إن عملت فالمشكلة في التعريب وحده، ونستطيع إصلاحها في تحديث.
4. افتح [بلاغ عطل](https://github.com/yumorgan34-netizen/Roboquest-Arabic/issues/new?template=01-game-broken.yml) وأرفق buildid ونظام التشغيل وآخر 40 سطرًا من `RoboQuest.log` (تجده في `%LOCALAPPDATA%\RoboQuest\Saved\Logs`).

> [!WARNING]
> لا تحذف مجلد اللعبة لحل المشكلة. الإزالة أو التحقق من ملفات Steam يعيدان كل شيء، وملفات الحفظ لا تُلمس في الحالتين.

## التحقق من الحزمة

قد يصل التحميل ناقصًا إذا انقطع الاتصال، والحزمة كبيرة. قارن البصمة قبل التشغيل:

```bat
certutil -hashfile Roboquest_Arabic_v1.1.zip SHA256
```

البصمة الصحيحة لهذا الإصدار:

```text
04d1329e2460020e08c2b26f040bbed3610074ee233a7a31c9996c5ea3172072
```

أو استخدم السكربت المرفق ليتحقق من كل ملف في `SHA256SUMS.txt`:

```bat
python tools\verify_sha256.py "المسار\إلى\مجلد\الحزمة" --zip Roboquest_Arabic_v1.1.zip
```

## الإزالة والاستعادة

1. أغلق اللعبة.
2. شغّل `RoboquestArabicPatch.exe` واضغط «إزالة التعريب»، أو شغّل `إزالة_التعريب.cmd`.
3. يحذف البرنامج حزمة التعريب وحدها، ولا يُعدَّل أي ملف أصلي في اللعبة.

> بديل دائم: Steam ← خصائص اللعبة ← الملفات المثبّتة ← **التحقق من سلامة ملفات اللعبة**.

> ملفات الحفظ والإنجازات خارج نطاق التعريب تمامًا.

## أسئلة شائعة

| السؤال | الجواب |
|---|---|
| لماذا يرفض البرنامج التثبيت ويذكر بصمة؟ | لأن الحزمة مبنية على حزمة اللعبة الحالية. بعد أي تحديث من Steam تتغيّر ملفات الحزم، وتثبيت تعريب مبني على نسخة أخرى يُفسدها. انتظر تحديث الحزمة أو استخدم التحقق من ملفات Steam للعودة للأصل. |
| لماذا أختار «فارسی / Persian» بدل العربية؟ | قائمة اللغات في اللعبة مبنية في الكود ولا تحوي خانة عربية. خانة الفارسية هي التي ترسم الحروف العربية متصلة وباتجاه صحيح، فنصوص التعريب موضوعة داخلها؛ النص المعروض عربي بالكامل. |
| هل تتأثر ملفات الحفظ أو الإنجازات؟ | لا. التعريب يضيف ملف حزمة نصية واحدة إلى `Content\Paks`، ولا يقترب من ملفات الحفظ أو الإنجازات. |
| هل يعمل مع نسخة Epic أو Game Pass؟ | لا. الحزمة تتحقق من حزمة نسخة Steam المحددة وترفض غيرها بدل أن تتلفها. |
| لماذا يظهر تنبيه من برنامج الحماية؟ | مثبّتات PyInstaller تُنبّه عليها بعض البرامج زورًا. البصمة في `SHA256SUMS.txt` تتيح لك التحقق من كل ملف قبل التشغيل. |

## لقطات من اللعبة

الصور من داخل اللعبة بعد التعريب. اضغط على أي صورة لعرضها بالحجم الكامل.

<table>
<tr>
<td align="center" width="50%"><a href="docs/screenshots/01-main-menu.webp"><img src="docs/screenshots/01-main-menu.webp" width="420"></a><br><sub>القائمة الرئيسية وشاشة المخيم</sub></td>
<td align="center" width="50%"><a href="docs/screenshots/02-dialogue.webp"><img src="docs/screenshots/02-dialogue.webp" width="420"></a><br><sub>الحوارات ونصوص الشخصيات</sub></td>
</tr>
<tr>
<td align="center" width="50%"><a href="docs/screenshots/03-skills.webp"><img src="docs/screenshots/03-skills.webp" width="420"></a><br><sub>بطاقات المهارات وأوصافها</sub></td>
<td align="center" width="50%"><a href="docs/screenshots/04-upgrades.webp"><img src="docs/screenshots/04-upgrades.webp" width="420"></a><br><sub>اختيار الترقيات بين الجولات</sub></td>
</tr>
<tr>
<td align="center" width="50%"><a href="docs/screenshots/05-class-engineer.webp"><img src="docs/screenshots/05-class-engineer.webp" width="420"></a><br><sub>شاشة فئة المهندس وقدراته</sub></td>
<td align="center" width="50%"><a href="docs/screenshots/06-class-scout.webp"><img src="docs/screenshots/06-class-scout.webp" width="420"></a><br><sub>شاشة فئة الاستطلاع وقدراته</sub></td>
</tr>
</table>

## حدود التعريب

نذكرها صراحةً بدل أن تكتشفها في منتصف اللعبة:

- أسماء الأعلام وبعض علامات الاستوديو تبقى لاتينية عن قصد.
- الصور التي تحتوي نصًا مرسومًا داخل اللعبة تبقى كما هي لأنها ليست نصًا قابلًا للترجمة.
- خانة اللغة في القوائم تظهر باسم «فارسی / Persian» لأنها الخانة التي تُعرض فيها العربية.
- الترجمة غير رسمية، أُعدّت لهذه الحزمة من اللعبة؛ وأي تحديث من المطوّر يحتاج حزمة جديدة.
- التغطية 2,895 نصًا تمرّ عبر ملفات اللغة؛ أي نص يُبنى داخل الكود نفسه يبقى بالإنجليزية.

## سجل التغييرات

### v1.1 — 2026-12-13

- بناء جديد للحزمة والمثبّت، وبصمات محدَّثة في `SHA256SUMS.txt`.

### v1.0 — 2026-12-05

- الإصدار الأول: 2,895 نصًا عربيًا — القوائم والإعدادات وبطاقات المهارات والقصة وأسماء الأسلحة والأعداء وترقيات المخيم.
- مثبّت بواجهة عربية يتحقق من بصمة حزمة اللعبة قبل أي تعديل، ويبني حزمة التعريب من نسختك نفسها.
- إزالة كاملة بحذف حزمة التعريب وحدها، دون تعديل أي ملف أصلي.

## الاعتمادات والحقوق

- **اللعبة:** Roboquest — تطوير RyseUp Studios (النشر: Starbreeze Studios)
- **القناة:** The Missing Level — ألعبني بالعربي · [يوتيوب](https://www.youtube.com/@TheMissingLevel) · [ريديت](https://www.reddit.com/user/playonarabic/)
- **التوزيع:** مجاني، ويُمنع بيعه أو الانتفاع منه ماديًا.
- **البلاغات:** Issues في المستودع

> [!NOTE]
> أسماء اللعبة وشعارها وأصولها ملك لأصحابها وناشريها. هذا المستودع يوزّع ملفات ترجمة من إنتاجنا فقط،
> ولا يحتوي أي أصل من أصول اللعبة، ولا يتجاوز أي حماية تقنية. التفاصيل في [NOTICE.md](NOTICE.md).

</div>

---

## English

An Arabic localization for Roboquest: 2,895 strings covering menus, skill cards, story, weapons, enemies and camp upgrades, installed with a single tool that never edits your original game files.

Install: close the game, keep the pack folder intact (exe + `manifest.json` + `payload`), run `RoboquestArabicPatch.exe`, press install, then pick **Persian** in the in-game language menu (its slot renders the Arabic text). Uninstall with the same tool or `إزالة_التعريب.cmd`.

Download the latest pack from [Releases](https://github.com/yumorgan34-netizen/Roboquest-Arabic/releases).

- **Requirements:** an original Steam copy of Roboquest (app id 692890) on Windows 10/11, with the supported base pak.
- **Language slot:** the text lives in the game's **Persian** language slot, the only one that shapes Arabic correctly.
- **Uninstall:** run the same tool and press uninstall; it removes the added pak and leaves every original file untouched.
- **If the game stops working:** uninstall the patch first, then verify the game files in Steam. Do not delete the game folder.
- **Integrity:** compare the archive with `SHA256SUMS.txt`, or run `python tools/verify_sha256.py <folder> --zip Roboquest_Arabic_v1.1.zip`.
This pack contains translation files only — no game assets. The game and its assets belong to their owners.
Broken text or a black screen? Open an [issue](https://github.com/yumorgan34-netizen/Roboquest-Arabic/issues/new/choose) and we will fix it.
