<div align="center">

# 🎮 تعريب لعبة GTA VI للكمبيوتر | GTA VI (PC) Arabic Localization Pack

[![Upstream](https://img.shields.io/badge/Upstream-Tetn5%2FGTA6--Arabic-blue?style=for-the-badge&logo=github)](https://github.com/Tetn5/GTA6-Arabic)
[![Strings](https://img.shields.io/badge/Translated-575%2C074%20Strings-brightgreen?style=for-the-badge)]()
[![Fonts](https://img.shields.io/badge/Arabic%20Fonts-4%20Selectable-orange?style=for-the-badge)]()
[![Platform](https://img.shields.io/badge/Platform-Windows%20PC-0078D6?style=for-the-badge&logo=windows)]()

**Unofficial Arabic localization pack for *Grand Theft Auto VI* (PC) with shaped RTL text, `575,074` localized UI & dialogue strings, 4 selectable Arabic fonts, and automatic runtime patching without modifying `.rpf` files.**

<p>
  <a href="https://github.com/Tetn5/GTA6-Arabic/releases/latest"><strong>⬇ Download Latest Release (Upstream)</strong></a>
  &nbsp;·&nbsp;
  <a href="#-معاينة-الخطوط-المتوفرة--font-preview">Font Preview</a>
  &nbsp;·&nbsp;
  <a href="#-خطوات-التركيب-والتشغيل">الدليل العربي</a>
  &nbsp;·&nbsp;
  <a href="#-english-guide">English Guide</a>
</p>

</div>

> [!NOTE]
> **Original Author & Upstream Repository:** Created and maintained by **Tetn_5** (GitHub: [Tetn5/GTA6-Arabic](https://github.com/Tetn5/GTA6-Arabic) · X: [@Tetn_5](https://x.com/Tetn_5)). This repository is a tracked fork.

---

<div dir="rtl">

## 📖 نبذة عن التعريب

تعريب شامل غير رسمي للعبة **Grand Theft Auto VI** لنسخة الحاسب الشخصي (PC)، يضم **575,074 سطراً مترجماً** (325,216 لواجهة المستخدم والقوائم + 134,771 لحوارات القصة) مع دعم كامل للخط العربي والكتابة من اليمين إلى اليسار (RTL) واختيار من بين 4 خطوط عربية مدمجة.

## ✨ المميزات

- **تغطية شاملة للنصوص:** الواجهة، القوائم، وحوارات القصة بالكامل.
- **4 خطوط عربية مدمجة:** اختر خط الترجمة المفضل لديك مع معاينة بصرية قبل التشغيل وإمكانية التبديل في أي وقت (`F`).
- **تثبيت وتشغيل آمن 100%:** ملفات بيانات صافية + سكربت `Play_Arabic.bat` مفتوح المصدر بدون أي ملفات `.exe` أو `.dll` خارجية.
- **دعم متعدد للبورتات:** يدعم بورت **`VODKA`** و **`LarpCity (larp)`** و **`Mandy / Leonida`** مع فحص ومزامنة تلقائية حتى بعد تحديث البورت.
- **بدون المساس بملفات اللعبة الأصلية (`.rpf`):** يتم تحميل التعريب ديناميكياً أثناء التشغيل فقط.

</div>

---

## 🎨 معاينة الخطوط المتوفرة | Font Preview

![معاينة خطوط تعريب GTA VI](assets/font_preview.png)

| # | Font Name / اسم الخط | Binary File |
| :-: | :--- | :--- |
| **1** | **IBM Plex Arabic** *(Default / الافتراضي)* | `fonts/ar_font_ibm_plex.bin` |
| **2** | **Thmanyah Sans** *(خط ثمانية)* | `fonts/ar_font_thmanyah_sans.bin` |
| **3** | **Thmanyah Serif** *(ثمانية سيريف)* | `fonts/ar_font_thmanyah_serif.bin` |
| **4** | **Tahoma** *(تاهوما الكلاسيكي)* | `fonts/ar_font_tahoma.bin` |

---

<div dir="rtl">

## 📥 خطوات التركيب والتشغيل

### الخطوة 1: التحميل وفك الضغط
1. حمّل آخر إصدار من صفحة **[Releases](https://github.com/Tetn5/GTA6-Arabic/releases/latest)** (ملف `GTA6-Arabic-v0.5.zip`).
2. **مهم:** فك الضغط عن **جميع** الملفات في مجلد واحد على جهازك (لا تشغّل السكربت من داخل برنامج الضغط مباشرة).
3. تأكد من وجود الملفات الأساسية داخل المجلد: `Play_Arabic.bat`، `ar_strings_packed.bin`، مجلد `fonts\`، مجلد `tools\`، و `font_preview.png`.

### الخطوة 2: التشغيل والإعداد لأول مرة
اضغط دبل كليك على **`Play_Arabic.bat`** واتبع الخطوات:
1. **اختيار مجلد البورت (`Step 1/3`):** اختر مجلد بورت **`VODKA`** أو **`LarpCity (larp)`** أو **`Mandy / Leonida`** (يعيد السكربت ربط التعريب تلقائياً بعد أي تحديث للبورت).
2. **اختيار مجلد اللعبة (`Step 2/3`):** اختر مجلد لعبة GTA VI (الذي يحتوي على `game_scarlett_master.exe`).
3. **اختيار الخط (`Step 3/3`):** اكتب رقم الخط (`1` إلى `4`) ثم اضغط `Enter` (أو اكتب **`P`** لمعاينة الخطوط أولاً).

### الخطوة 3: التشغيل في المرات القادمة
يحفظ السكربت إعداداتك تلقائياً:
- اضغط **`Enter`** لتشغيل اللعبة بالتعريب فوراً.
- اكتب **`F`** لتغيير الخط، **`P`** لمعاينة الخطوط، أو **`S`** لفتح الإعدادات وأدوات البورت.

### 💡 نصائح مهمة
- **Shader Cache:** في التشغيل الأول فقط قد ينتظر البورت ترجمة الشادرز؛ لاحقاً يتجاوزها `Play_Arabic.bat` تلقائياً لدخول سريع.
- **Windows SmartScreen:** عند ظهور رسالة حماية ويندوز على ملف `.bat`، اضغط **More info ← Run anyway**.
- **تغيير المسارات لاحقاً:** شغّل `Play_Arabic.bat` ← اكتب **`S`** ← اختر **`[5] Change saved Port / Game folders`**.

</div>

---

## 🇬🇧 English Guide

Unofficial Arabic localization pack for **Grand Theft Auto VI (PC)** featuring shaped RTL Arabic text (`575,074` localized rows), **4 selectable Arabic font patches**, automatic Rust hook syncing (`tools/arabic_hook.rs`), and smart shader-cache detection.

1. Download and extract **`GTA6-Arabic-v0.5.zip`** from [Upstream Releases](https://github.com/Tetn5/GTA6-Arabic/releases/latest) into a single folder.
2. Double-click **`Play_Arabic.bat`**:
   - **Step 1/3:** Select your **`VODKA`**, **`LarpCity (larp)`**, or **`Mandy / Leonida`** Port folder.
   - **Step 2/3:** Select your GTA VI Game folder (`game_scarlett_master.exe`).
   - **Step 3/3:** Pick a font (`1–4`), press `P` to preview fonts, or `S` for Port Tools.
3. On subsequent launches, simply press **Enter** to play.

---

## ⚠️ Disclaimer & Credits

- This repository contains **no original game files**, executables, or decryption keys. You must supply your own copy of the game and port.
- **Created by Tetn_5** — GitHub: [Tetn5](https://github.com/Tetn5) · X: [@Tetn_5](https://x.com/Tetn_5)
