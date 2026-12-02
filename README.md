# Zero Hour Reforged — على أندرويد

**محرك Reforged الحقيقي كاملًا على هاتفك** — لعبة *Command & Conquer: Generals — Zero Hour*
بنسخة [Reforged](https://github.com/olcayseygan/CnCGeneralsZH-Reforged) (المحرك مثبّت على
الإصدار العلوي v4.3.2) تعمل أصلًا (Native) على أندرويد: نفس المحرك، نفس بيانات اللعبة —
مع تحكّم لمسي مصمَّم للعبة من الصفر، ودعم عربي كامل داخل اللعبة، وطبقة رسوم بمستوى
نسخة الويندوز على الهواتف القوية، ونظام سلاسة يكيّف الجودة لحظيًا كي تبقى الإطارات عالية.

> هذا ليس مود بيانات فوق محرك آخر: محرك Reforged نفسه (`libmainrfxgame.so`) مُترجَم ومبنيّ
> خصيصًا لأندرويد (arm64)، ويُطلَق من المشغّل عبر نشاط اللعبة الخاص به.

### [⬇️ تحميل أحدث إصدار](https://github.com/louay0khaled/zero-hour-reforged-android-mod/releases/latest)

---

## التثبيت

1. حمّل `ZeroHourReforged.apk` من [صفحة الإصدارات](https://github.com/louay0khaled/zero-hour-reforged-android-mod/releases).
2. ثبّته — التثبيت فوق أي إصدار سابق يحافظ على بياناتك وإعداداتك.
3. افتح التطبيق واختر مجلد لعبة Zero Hour الأصلية على هاتفك (التطبيق يبحث عنه تلقائيًا أيضًا،
   ويخبرك إن وجد أكثر من مجلد).
   تحتاج نسختك القانونية من ملفات اللعبة — هذا المشروع لا يتضمّن أي أصول من اللعبة.
4. اختر اللغة ومعيار الرسومات من المشغّل، واضغط «تشغيل اللعبة».

بياناتك تعيش في مجلد خاص بالتطبيق `ZeroHourReforged/` على ذاكرة الهاتف — حفظك وإعداداتك تبقى
حتى لو حذفت التطبيق وأعدت تثبيته. سجلّ التشغيل يُكتب هناك تلقائيًا أيضًا (ويمكن إيقافه من الإعدادات).

## المزايا

- **المحرك الحقيقي** — Reforged مبنيّ أصلًا لأندرويد 64-بت؛ محاكاة اللعبة بخطواتها الأصلية
  (30 خطوة/ثانية) مع حركة سلسة (Smooth Motion) تعرض حتى 120 إطارًا/ثانية على الشاشات
  120 هرتز، ومباريات كاملة حتى النصر مُختبَرة على هواتف ضعيفة مثل Redmi 14C.
- **تحكّم لمسي كامل** — تحديد باللمس والسحب، كاميرا بإصبعين، أوامر بالضغط المطوّل، أزرار أوضاع
  (هجوم قسري، نقاط مسار، انتشار، تشكيلات)، وعمود جيش: مجموعات تحكّم 0–9 واختيار الكلّ حسب
  النوع (الشاشة / الخريطة / الطائرات / الحوّامات / القوات البرية).
- **شريط تحكّم يكبر كقطعة واحدة** — منزلق حجم الواجهة (حتى 300٪) يكبّر شريط التحكّم كله
  بعناصره وزر النجمة معًا وبنسبة موحّدة مستقلة عن دقة الشاشة، حتى تلتقي أجزاؤه (~1.25× على
  الشاشات العريضة 20:9). القوائم والحوارات تكبر حتى حدودها الخاصة، وشريط القوى يستقر على
  الحافة العلوية الحقيقية للشريط المكبّر.
- **سلاسة تكيّفية** — العرض يستخدم وضع Mailbox عند تفعيل VSync فيختفي التقطيع المتدرّج
  (120 ← 60 ← 30) على الشاشات عالية التردد، و«حاكم جودة» يراقب زمن الإطار فيخفّض درجة
  المؤثرات ثم الجسيمات ثم دقة العرض عند الازدحام ويعيدها عند خفّته — بلا خروج من اللعبة.
  إيقاع المحاكاة يُحسب من تردد شاشتك الفعلي لا من رقم ثابت.
- **رسوم بمستوى الويندوز** — على الهواتف القوية: توهّج (Bloom)، تنعيم حواف (FXAA)، حدّة
  (Sharpen)، إطباق محيطي (AO)، ضباب (Haze) وإضاءة لكل بكسل. من المشغّل بأربعة معايير:
  ضعيف / متوسط / قوي / خارق (مع حالة «تلقائي» صادقة تُظهر ما اختارته اللعبة لهاتفك).
  الهواتف الضعيفة (مثل Mali-G52) تأخذ ملفًا خفيفًا تلقائيًا كي تبقى اللعبة سلسة.
  حزم خامات HD اختيارية (حتى ~7.5 غيغابايت) تُنزَّل من المشغّل مع استئناف عند الانقطاع.
- **عربي كامل داخل اللعبة** — ترجمة كاملة تشمل إضافات Reforged نفسها، بخط «ثمانية» — إضافة
  إلى الإنجليزية والتركية والألمانية والأوكرانية والروسية والفرنسية. واجهة المشغّل بـ13 لغة،
  ومنزلق حجم النص يصل فعلًا إلى نصوص القوائم والحوارات.
- **لعب شبكي محلي (LAN)** — مكدّس شبكة اللعبة الأصلي بين أجهزة أندرويد، مع صف تشخيص في
  المشغّل يعرض عنوانك المحلي وينسخه بلمسة. (اللعب عبر الإنترنت واللعب المشترك مع الويندوز
  ما يزال هدفًا قادمًا.)
- **مشغّل نظيف وصادق** — ثلاث صفحات (الرئيسية / الإعدادات / المساعدة وحول)، سجلّ تشغيل
  تلقائي مع مفتاح إيقاف، تنبيه عند توفّر تحديث، ولا يدّعي اختيارًا لم يحدث. مجاني وبلا إعلانات.

## إعدادات الواجهة والأداء

من صفحة الإعدادات في المشغّل (تسري من التشغيل القادم):

- **حجم الواجهة** حتى 300٪ — يكبّر شريط التحكّم كقطعة واحدة والقوائم والحوارات حتى حدودها.
- **حدّ ارتفاع الشريط** — سقف لنمو الشريط كنسبة من ارتفاع الشاشة.
- **دقة العرض** 100٪ / 85٪ / 75٪ / 50٪ — خفضها يرفع الإطارات على الهواتف الأضعف.
- **حجم النص** — يكبّر نصوص القوائم والحوارات (بسقف يحمي من فيضان النص عن أزراره).
- **معيار الرسومات** — ضعيف / متوسط / قوي / خارق، أو اتركه تلقائيًا.

هدف الأداء المعلن: 120 إطارًا/ثانية في المشاهد العادية ومتوسطة الازدحام على الهواتف القوية،
وتدهور رشيق (تخفّ المؤثرات وتبقى اللعبة) بدل الانهيار عند الازدحام الشديد. سجلّ التشغيل يحمل
سطور `[bench]` و`[governor]` لقياس ذلك على جهازك.

## الحالة وحدود معروفة

المشروع قيد التطوير النشط، واللعبة قابلة للعب من البداية إلى النهاية. الإصدار الحالي 1.31.1
(رقم البناء 62). حدود موثّقة بصراحة:

- قاعة المباراة (اللوبي) تبقى بحجمها الأصلي — صفوف مقاعدها صغيرة على اللمس، وإعادة توزيعها
  جولة تصميم قادمة.
- واجهة الشريط الجانبي البديلة لا تكبر بمنزلق الحجم بعد (الشريط الكلاسيكي يفعل).
- اللعب عبر الإنترنت واللعب المشترك مع الويندوز لم يصلا بعد.

## البناء

كل إصدار يُبنى آليًا عبر GitHub Actions (`build-apk.yml`، تشغيل يدوي برقم إصدار صريح):
تنزيلات موثّقة البصمة مع روابط احتياطية، بوابة فشل سريع تطبّق سلسلة الباتشات كاملة قبل أي
ترجمة، فحص إطار ذاتي (frame selfcheck) كبوابة بناء، ثم تجميع APK ونشره كأصل إصدار.
البناء في CI موقّع بمفتاح تصحيح؛ الإصدارات الرسمية يعيد المطوّر توقيعها محليًا بمفتاحه الخاص.

سجلّ الإصدارات الحديثة: 1.30.22 (تشرين الثاني 2026) ← 1.31.0 ← **1.31.1** (نمو موحّد لشريط
التحكّم، عرض Mailbox، حاكم جودة، وإصلاحات مراجعة واجهة كاملة للتطبيق).

## الاعتمادات

- **المطوّر: لؤي خالد** — نقل وتكييف Reforged إلى أندرويد
- **olcayseygan** — مطوّر مود Reforged الأصلي
- **MYSOREZ** — بورت الأندرويد الأساسي وواجهة التشغيل
- **رضا فايز (RedaF12)** — اختبار ودعم تقني ومجتمعي

اللعبة والبيانات الأصلية © Electronic Arts؛ شيفرة Generals / Zero Hour أصدرتها EA برخصة GPL v3 (انظر `LICENSE.md`).

## الرخصة

GNU GPL v3 — انظر `LICENSE.md`. مشروع معجبين مستقل وغير تجاري؛ لا يحتوي أي أصول من اللعبة (لا نماذج ولا خامات ولا صوت) — يجب أن تملك اللعبة لاستخدامه.

---

# Zero Hour Reforged — on Android (English)

**The real Reforged engine, in full, on your phone** — *Command & Conquer: Generals — Zero Hour*
running [Reforged](https://github.com/olcayseygan/CnCGeneralsZH-Reforged) (engine pinned to
upstream v4.3.2) natively on Android: the same engine, the same game data — with touch controls
designed for the game from scratch, full in-game Arabic, a Windows-level graphics layer on
strong phones, and a smoothness system that adapts quality in real time to keep frame rates high.

> This is not a data mod on top of someone else's engine: the Reforged engine itself
> (`libmainrfxgame.so`) is compiled and built specifically for Android (arm64), launched from
> the launcher through its own game activity.

### [⬇️ Download the latest release](https://github.com/louay0khaled/zero-hour-reforged-android-mod/releases/latest)

## Install

1. Download `ZeroHourReforged.apk` from the [Releases page](https://github.com/louay0khaled/zero-hour-reforged-android-mod/releases).
2. Install it — installing over any previous version keeps your data and settings.
3. Open the app and pick your original Zero Hour game folder on the phone (the app also
   auto-scans for it, and tells you if it finds more than one).
   You need your own legally owned copy of the game files — this project ships **no game assets**.
4. Choose the language and a graphics preset in the launcher, and press **Play**.

Your data lives in the app's own `ZeroHourReforged/` folder on shared storage — saves and
settings survive even an uninstall/reinstall. The automatic run log is written there too
(it can be switched off in Settings).

## Features

- **The real engine** — Reforged built natively for 64-bit Android; the game's own simulation
  rate (30 steps/second) with Smooth Motion presenting up to 120 FPS on 120 Hz panels, and
  full matches played to victory on weak phones such as the Redmi 14C.
- **Full touch controls** — tap and drag selection, two-finger camera, long-press orders, mode
  buttons (force attack, waypoints, scatter, formations), and an army column: control groups
  0–9 plus select-all-by-type (screen / map / planes / helicopters / ground).
- **A control bar that grows as one piece** — the interface-size slider (up to 300%) grows the
  whole control bar, star button included, by one uniform factor independent of display
  resolution, until its panels meet (~1.25× on wide 20:9 phones). Menus and dialogs grow to
  their own limits, and the generals' powers bar rests on the grown bar's real top edge.
- **Adaptive smoothness** — presentation uses MAILBOX mode under VSync, removing the
  120 → 60 → 30 quantization stutter on high-refresh panels, and a quality governor watches
  frame time and steps down post effects, then particles, then render scale under crowding —
  and steps back up when it clears — instead of the game exiting. Simulation pacing is derived
  from your panel's real refresh rate, not a hardcoded number.
- **Windows-level graphics** — on strong phones: bloom, FXAA, sharpen, ambient occlusion, haze
  and per-pixel lighting, via four launcher presets (Low / Medium / High / Ultra) with an honest
  Auto state that shows what the game picked for your phone. Weak GPUs (e.g. Mali-G52)
  automatically get a light profile so the game stays smooth. Optional HD texture packs
  (up to ~7.5 GB) download from the launcher with resume on interruption.
- **Full in-game Arabic** — a complete translation including Reforged's own additions, in the
  Thmanyah typeface — plus English, Turkish, German, Ukrainian, Russian and French. The
  launcher speaks 13 languages, and the text-size slider really reaches menu and dialog text.
- **LAN multiplayer** — the game's original LAN stack between Android devices, with a launcher
  diagnostic row that shows your local address and copies it on tap. (Online play and cross-play
  with Windows remain a future goal.)
- **A clean, honest launcher** — three pages (Home / Settings / Help & About), an automatic run
  log with an off switch, update notifications, and controls that never claim a choice nobody
  made. Free, no ads.

## Interface & performance settings

From the launcher's Settings page (they apply from the next launch):

- **Interface size** up to 300% — grows the control bar as one piece, and menus/dialogs to their limits.
- **Bar height limit** — a cap on bar growth as a share of screen height.
- **Render scale** 100% / 85% / 75% / 50% — lowering it raises frame rates on weaker phones.
- **Text size** — grows menu and dialog text (capped so text cannot overflow its buttons).
- **Graphics preset** — Low / Medium / High / Ultra, or leave it on Auto.

Stated performance target: 120 FPS in normal and moderately crowded scenes on strong phones,
and graceful degradation (effects step down, the game stays) instead of collapse under extreme
crowding. The run log carries `[bench]` and `[governor]` lines so you can measure it on your device.

## Status & known limits

Actively developed, and playable end to end. Current version: 1.31.1 (build 62). Honest limits:

- The match lobby keeps its authored size — its seat rows are small touch targets, and
  redistributing them is a future design round.
- The alternative sidebar HUD does not yet grow with the size slider (the classic bar does).
- Online play and cross-play with Windows have not landed yet.

## Building

Every release is built automatically with GitHub Actions (`build-apk.yml`, manual dispatch with
explicit version inputs): integrity-verified downloads with fallback mirrors, a fail-fast gate
that applies the whole patch chain before any compilation, a frame selfcheck as a build gate,
then APK packaging published as a release asset. CI builds are debug-signed; official releases
are re-signed locally by the developer with his own keystore.

Recent versions: 1.30.22 (Nov 2026) → 1.31.0 → **1.31.1** (uniform control-bar growth, MAILBOX
presentation, quality governor, and full-app UI review fixes).

## Credits

- **Developer: Louay Khaled** — Reforged ported and adapted to Android
- **olcayseygan** — creator of the original Reforged mod
- **MYSOREZ** — the base Android port and launcher shell
- **Reda Fayez (RedaF12)** — testing, technical and community support

The game and original data © Electronic Arts; the Generals / Zero Hour source was released by EA
under the GPL v3 (see `LICENSE.md`).

## License

GNU GPL v3 — see `LICENSE.md`. An independent, non-commercial fan project containing no game
assets (no models, textures or audio) — you must own the game to use it.
