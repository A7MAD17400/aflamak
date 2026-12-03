# Aflamak

**[🌐 aflamak.github.io](https://aflamak.github.io)** · **[العربي ↓](#أفلامك)**

**Your movies folder, turned into a real library.** Aflamak is a free Windows app for people who keep their films on their PC. Point it at a messy downloads folder and it recognizes every film, brings in posters, info and ratings, sorts the files into clean folders, and helps you decide what to watch tonight. In English or Arabic.

![Aflamak library](screenshots/en-library.png)

## What it does

- **It knows your films.** Even from names like `Dune.2021.1080p.WEB-DL.DDP5.1-CMRG.mkv`, it finds the right film and year, then adds the poster, genres, runtime, synopsis and rating. TV episodes, samples and extras are skipped.
- **It tidies up for you.** Films are sorted into folders such as Arabic, Anime, Animation, Indian, Korean & Asian, Plays and English & World, with clean names like `Inception (2010)`. You see the full plan first, nothing moves until you say so, and every move can be undone. Folders left empty are cleaned up; your files are never deleted.
- **Letterboxd ratings** for your films, kept up to date for new releases, with IMDb as a backup.
- **Pick something fast.** Filter by genre, language, year, length and stars, or let **Tonight** suggest a film that fits the time you have.
- **Continue watching** with VLC: pick up right where you stopped.
- **Subtitles** next to your films just work. Add your free OpenSubtitles key in Settings to search and download more.
- **Watch on another device** on the same Wi-Fi: share a film and its subtitles from the film page.
- **Your own lists and smart lists**, library **stats**, a **duplicates** finder and **backup**.
- **English and Arabic** interface, with a short tour on first launch.

## Screenshots

| Film details | Filters and stars |
|---|---|
| ![Film details](screenshots/en-film.png) | ![Filters](screenshots/en-filters.png) |

| Settings | Stats |
|---|---|
| ![Settings](screenshots/en-settings.png) | ![Stats](screenshots/en-stats.png) |

| Right-click for quick actions | First-run tour |
|---|---|
| ![Right-click menu](screenshots/en-context.png) | ![First-run tour](screenshots/en-tour.png) |

## Download

### [⬇ Download Aflamak for Windows (64-bit)](https://github.com/A7MAD17400/aflamak/releases/latest/download/Aflamak-Setup-Windows-x64.exe)

1. Run the installer and choose English or Arabic.
2. Click **Choose your films folder** and pick the folder where your films are.
3. Keep **organize** on to tidy the files (you will see a preview first), or turn it off to just browse your folder as it is.

> The installer isn't code-signed yet, so Windows may show "Windows protected your PC" or "Unknown publisher". Click **More info**, then **Run anyway**. Only download it from this page. If Windows Security names a threat or quarantines the file, don't run it, and tell us in [Issues](https://github.com/A7MAD17400/aflamak/issues).

**Updating:** Aflamak updates itself. It downloads new versions in the background and asks you to restart. On version 1.21 or older, install the new version over it once. Your library and settings stay.

## Requirements

- Windows 10 or 11, 64-bit.
- [VLC](https://www.videolan.org/vlc/) is recommended: it makes subtitles and continue-watching work best.

## Privacy

Your library, lists, watch progress and settings stay on your PC. Your OpenSubtitles key, if you add one, is stored encrypted on your computer. Aflamak only goes online to look up films (info, posters, ratings, subtitles) and to check for updates. No account, no tracking.

## Credits

- Letterboxd ratings: a public dataset by Titouan Mokrani ([CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/)), plus ratings for new releases from [Letterboxd](https://letterboxd.com).
- Film info from IMDb and Cinemeta, extra details from Wikidata.
- Subtitles via [OpenSubtitles](https://www.opensubtitles.com).

## FAQ

**Will it move or delete my files?** It only moves films after you approve the plan, and every move can be undone from the Activity log. It never deletes your files. Empty folders left after sorting are removed, and duplicates go to the Recycle Bin only if you ask.

**A film was recognized wrongly.** Open it and pick the right match from the suggestions.

**A film is in the wrong folder.** Right-click it and choose **Move to another section**. Its subtitles move with it.

**Can I just browse without sorting?** Yes. Turn organize off when you add your folder.

**Where is my data?** In your Windows user folder (AppData). Uninstalling keeps it, so reinstalling brings everything back.

**Found a bug or have an idea?** [Open an issue](https://github.com/A7MAD17400/aflamak/issues/new), or use **Report a problem** in the app.

---

<div dir="rtl">

# أفلامك

🌐 **الموقع:** [aflamak.github.io](https://aflamak.github.io/?lang=ar)

**فولدر أفلامك، بقى مكتبة بجد.** أفلامك برنامج مجاني لويندوز، معمول للناس اللي بتحتفظ بأفلامها على الكمبيوتر. بتختار فولدر الأفلام حتى لو متلخبط، والبرنامج بيتعرّف على كل فيلم، ويجيب البوستر والمعلومات والتقييم، ويرتّب الملفات في فولدرات نضيفة، ويساعدك تختار هتتفرج على إيه الليلة. بالعربي أو بالإنجليزي.

![مكتبة أفلامك](screenshots/ar-library.png)

## بيعمل إيه

- **بيعرف أفلامك.** حتى لو اسم الملف زي `Dune.2021.1080p.WEB-DL.DDP5.1-CMRG.mkv`، بيلاقي الفيلم والسنة الصح، ويضيف البوستر والنوع والمدة والقصة والتقييم. وحلقات المسلسلات وملفات الـ sample والإضافات بيتجاهلها.
- **بيرتّب لك.** الأفلام بتتقسم في فولدرات زي عربي، أنمي، أنيميشن، هندي، كوري وآسيوي، مسرحيات، وإنجليزي وعالمي، وبأسامي نضيفة زي `Inception (2010)`. بتشوف الخطة كلها الأول، ومفيش حاجة بتتحرك إلا لما توافق، وأي نقل تقدر ترجّعه. والفولدرات اللي بتفضى بتتشال، وملفاتك عمرها ما بتتمسح.
- **الأفلام العربي بأساميها العربي** في البرنامج وعلى الهارد، والبحث بيلاقيها بالعربي أو الإنجليزي.
- **تقييمات Letterboxd** لأفلامك، وبتتحدث للأفلام الجديدة، و IMDb لو مفيش.
- **اختار بسرعة.** فلتر بالنوع واللغة والسنة والمدة والنجوم، أو خلّي **سهرة الليلة** تقترح عليك فيلم على قد الوقت اللي معاك.
- **استكمل** مع VLC: كمّل الفيلم من مكان ما وقفت.
- **الترجمة:** ملفات الترجمة اللي جنب الفيلم بتشتغل على طول، ولو ضفت مفتاح OpenSubtitles المجاني في الإعدادات تقدر تدوّر وتنزّل ترجمات تانية، والعربي الأول لو حابب.
- **اتفرج على جهاز تاني** على نفس الواي فاي: شارك الفيلم وترجمته من صفحة الفيلم.
- **قوايمك وقوايم ذكية** بتملا نفسها، و**إحصائيات** عن مكتبتك، و**المتكرر**، و**نسخة احتياطية**.
- واجهة **عربي وإنجليزي**، وجولة قصيرة أول ما تفتحه.

## صور من البرنامج

| صفحة الفيلم | الفلاتر والنجوم |
|---|---|
| ![صفحة الفيلم](screenshots/ar-film.png) | ![الفلاتر](screenshots/ar-filters.png) |

| الإعدادات | الإحصائيات |
|---|---|
| ![الإعدادات](screenshots/ar-settings.png) | ![الإحصائيات](screenshots/ar-stats.png) |

| كليك يمين للأوامر السريعة | الجولة الأولى |
|---|---|
| ![قايمة الكليك يمين](screenshots/ar-context.png) | ![الجولة الأولى](screenshots/ar-tour.png) |

## التحميل

### [⬇ حمّل أفلامك لويندوز (64 بت)](https://github.com/A7MAD17400/aflamak/releases/latest/download/Aflamak-Setup-Windows-x64.exe)

1. شغّل المثبّت واختار عربي أو إنجليزي.
2. دوس **اختار فولدر أفلامك** واختار الفولدر اللي فيه أفلامك.
3. سيب **الترتيب** شغال لو عايز ملفاتك تترتّب، أو اقفله لو عايز تتصفح الفولدر زي ما هو.

> المثبّت لسه مش موقّع رقميًا، فممكن ويندوز يقولك "Windows protected your PC" أو "Unknown publisher". دوس **More info** وبعدين **Run anyway**. ونزّله من الصفحة دي بس. ولو **Windows Security** كتب اسم فيروس أو عزل الملف، ما تشغّلوش، وابعتلنا الرسالة في [Issues](https://github.com/A7MAD17400/aflamak/issues).

**التحديث:** أفلامك بيحدّث نفسه، بينزّل النسخة الجديدة في الخلفية ويطلب منك تعيد تشغيله. ولو نسختك 1.21 أو أقدم، سطّب النسخة الجديدة فوقها مرة واحدة. ومكتبتك وإعداداتك بتفضل زي ما هي.

## المطلوب

- ويندوز 10 أو 11، 64 بت.
- يُفضّل تنزّل [VLC](https://www.videolan.org/vlc/)، معاه الترجمة والاستكمال بيشتغلوا أحسن.

## الخصوصية

مكتبتك وقوايمك ومكان ما وقفت في كل فيلم وإعداداتك، كلها بتفضل على جهازك. ومفتاح OpenSubtitles لو ضفته بيتحفظ متشفّر على جهازك. البرنامج بيدخل على النت بس عشان يجيب بيانات الأفلام (المعلومات والبوسترات والتقييمات والترجمة) ويشوف لو فيه تحديث. من غير حسابات ومن غير تتبّع.

## المصادر

- تقييمات Letterboxd: بيانات منشورة من Titouan Mokrani ([CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/))، وتقييمات الأفلام الجديدة من [Letterboxd](https://letterboxd.com).
- معلومات الأفلام من IMDb و Cinemeta، وتفاصيل إضافية والأسامي العربي من Wikidata.
- الترجمة من [OpenSubtitles](https://www.opensubtitles.com).

## أسئلة شائعة

**هيحرّك أو يمسح ملفاتي؟** مبيحرّكش أي فيلم إلا لما توافق على الخطة، وأي نقل تقدر ترجّعه من سجل العمليات. ومبيمسحش ملفاتك أبدًا. الفولدرات اللي بتفضى بعد الترتيب بس هي اللي بتتشال، والمتكرر بيروح سلة المهملات لو انت طلبت ده بس.

**فيلم اتعرّف غلط.** افتحه واختار الفيلم الصح من الاقتراحات.

**فيلم في فولدر غلط.** دوس عليه كليك يمين واختار **انقل لقسم تاني**، وترجماته هتتنقل معاه.

**أقدر أتصفح من غير ترتيب؟** أيوه، اقفل الترتيب وانت بتضيف الفولدر.

**بياناتي فين؟** في فولدر المستخدم بتاعك على ويندوز (AppData). لو شلت البرنامج بتفضل موجودة، ولما تسطّبه تاني كل حاجة بترجع.

**لقيت مشكلة أو عندك فكرة؟** [ابعتها هنا](https://github.com/A7MAD17400/aflamak/issues/new)، أو من **بلّغ عن مشكلة** جوه البرنامج.

</div>
