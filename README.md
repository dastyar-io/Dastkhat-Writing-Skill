<div dir="rtl">

<div align="center">

<img src="docs/cover.png" alt="دستخط، قدرت نوشتن فارسی" width="100%">

# دستخط: قدرت نوشتن فارسی

**فارسی درست و آدم‌وار، برای هر هوش مصنوعی.**

[![Version](https://img.shields.io/badge/version-2.2.2-1F8A5B)](CHANGELOG.md)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![Claude Skill](https://img.shields.io/badge/Claude-Skill-cc785c)](SKILL.md)
[![Works with any agent](https://img.shields.io/badge/agents-any-lightgrey)](AGENTS.md)

**فارسی** · [English](README.en.md)

</div>

---

<!-- fa-lint-ignore-next-line -->
متن فارسی هوش مصنوعی را از دور می‌شود شناخت: «لازم به ذکر است»، «می‌باشد»، «از اهمیت ویژه‌ای برخوردار است»، نیم‌فاصله‌های جاافتاده، «ي» و «ك» عربی و فایل Word که چپ‌چین باز می‌شود. دستخط یک مهارت (Skill) است که این مشکل‌ها را در خود مدل حل می‌کند: لحن را درست انتخاب می‌کند، املا را طبق دستور خط فرهنگستان می‌نویسد و سند راست‌چین درست تحویل می‌دهد.

دستخط را [دستیار](https://dastyar.io) منتشر کرده و بر پایهٔ پروژهٔ متن‌باز [persian-writing](https://github.com/ali2000hos/persian-writing) ساخته شده است.

<img src="docs/before-after.png" alt="قبل و بعد از دستخط" width="100%">

## فهرست

- [سه سبک نوشتن](#سه-سبک-نوشتن)
- [چه کارهایی می‌کند](#چه-کارهایی-میکند)
- [نصب](#نصب)
- [استفاده بدون هوش مصنوعی](#استفاده-بدون-هوش-مصنوعی)
- [ساختار پروژه](#ساختار-پروژه)
- [مشارکت](#مشارکت)
- [سازندگان و مجوز](#سازندگان-و-مجوز)

## سه سبک نوشتن

اگر سبکی نگویید، دستخط **خودمونی** می‌نویسد. کافی است در درخواست بگویید «معمولی بنویس» یا «رسمی بنویس».

| سبک | شبیه به | نمونه |
|---|---|---|
| **خودمونی** (پیش‌فرض) | پیام به دوست، پست و کپشن | فایل رو برات فرستادم. یه نگاه بنداز و اگه مشکلی داشت بگو. |
| **معمولی** | روزنامه، وبلاگ، راهنما | فایل را برایتان فرستادم. لطفاً بررسی کنید و اگر مشکلی بود خبر بدهید. |
| **رسمی** | نامهٔ اداری، گزارش، قرارداد | با سلام و احترام؛ فایل درخواستی به پیوست ارسال می‌شود. |

برای متن‌هایی که آشکارا رسمی‌اند (قرارداد، نامهٔ اداری، مقاله) و سبکی برایشان گفته نشده، دستخط اول یک سؤال کوتاه می‌پرسد تا قرارداد خودمونی نوشته نشود. قواعد کامل در [references/styles.md](references/styles.md) است.

## چه کارهایی می‌کند

| بخش | جزئیات |
|---|---|
| **لحن طبیعی** | حذف ۱۸ نشانهٔ متن ماشینی (می‌باشد، «در راستای»، سه‌تایی‌های تکراری، خط تیره و…) با نمونهٔ قبل و بعد |
| **املای فرهنگستان** | پیوسته‌نویسی و جدانویسی، همزه، تنوین، هٔ یا ه‌ی، غلط‌های رایج مثل گذاشتن و گزاردن |
| **نشانه‌گذاری** | نیم‌فاصله، «ی» و «ک» فارسی، عدد فارسی، «گیومه»، هکسره |
| **مستندنویسی** | راهنما، README، متن رابط کاربری و پیام خطا به زبان ساده و خنثی؛ عدد و واحد و تاریخ درست |
| **اسناد راست‌چین** | Word، PDF، PowerPoint، HTML، Excel و تصویر؛ با اسکریپت بررسی خروجی |
| **محتوا** | سئو و کپی‌رایتینگ، تلگرام و اینستاگرام، نگارش علمی و پایان‌نامه |
| **فونت** | [دستخط بار](https://github.com/dastyar-io/dastkhat-font) برای عنوان، تیتر و طرح‌های تصویری؛ وزیرمتن برای متن اصلی. هر دو همراه مهارت‌اند |
| **ابزار خط فرمان** | پاک‌سازی و غلط‌یابی با فرهنگ ۴۵۳ هزار واژه‌ای، بدون نیاز به نصب کتابخانه |

## نصب

**نصب در Claude Code**

</div>

```bash
git clone https://github.com/dastyar-io/Dastkhat-Writing-Skill ~/.claude/skills/dastkhat-writing
```

<div dir="rtl">

یا به‌شکل پلاگین:

</div>

```
/plugin marketplace add dastyar-io/Dastkhat-Writing-Skill
```

<div dir="rtl">

**Claude.ai**: فایل `dastkhat-writing.skill` را از بخش [Releases](../../releases) بگیرید و در Claude باز کنید.

**دستیارهای دیگر مثل Cursor و Codex**: مخزن را در پروژه کپی کنید و این خط را به قواعد دستیار اضافه کنید:

</div>

```
For any Persian/Farsi task, read skills/dastkhat-writing/SKILL.md and follow it.
```

<div dir="rtl">

**چت‌بات‌هایی مثل ChatGPT و Gemini**: فایل [`universal/dastkhat-writing-universal.md`](universal/dastkhat-writing-universal.md) را به‌عنوان دانش (Knowledge) بارگذاری کنید. کل مهارت در همین یک فایل است.

## استفاده بدون هوش مصنوعی

اسکریپت‌ها فقط به Python 3.8 نیاز دارند:

</div>

```bash
python3 scripts/persian_cleanup.py --edit --spellcheck draft.txt   # اصلاح و غلط‌یابی
python3 scripts/fa_lint.py --check draft.txt                       # بررسی سبک خودمونی
python3 scripts/fa_lint.py --check --style rasmi letter.txt        # بررسی سبک رسمی
python3 scripts/verify_docx.py out.docx --fix --sanitize           # بررسی و اصلاح Word
python3 scripts/verify_pdf.py out.pdf --expect-font Vazirmatn      # بررسی PDF
```

<div dir="rtl">

## ساختار پروژه

</div>

```
SKILL.md              نقطهٔ شروع: انتخاب سبک، قواعد اصلی، راهنمای مسیر
references/           styles، imla-academy، neutral-documentation، writing-style،
                      orthography، academic، seo-copywriting، social-channels، ...
scripts/              persian_cleanup، fa_lint، verify_docx، verify_pdf، ...
assets/               فونت دستخط بار، وزیرمتن و لاله‌زار، فرهنگ واژه‌ها
universal/            نسخهٔ تک‌فایلی برای چت‌بات‌ها
```

<div dir="rtl">

## مشارکت

اگر جایی دستخط اشتباه نوشت، یک [Issue](../../issues) باز کنید و متن ورودی و خروجی را بگذارید. Pull Request هم خوشحالمان می‌کند. پیش از ارسال، [CONTRIBUTING.md](CONTRIBUTING.md) را بخوانید. تاریخچهٔ تغییرات در [CHANGELOG.md](CHANGELOG.md) است.

## سازندگان و مجوز

- منتشرشده توسط [دستیار](https://dastyar.io)، سازندهٔ [هوشنگ](https://hooshang.ai) و [فونت دستخط](https://github.com/dastyar-io/dastkhat-font).
- بر پایهٔ [persian-writing](https://github.com/ali2000hos/persian-writing) از ali2000hos و همکاران، که از حمایت [پارس‌پک](https://parspack.com/) بهره برده است.
- ابزار پاک‌سازی: ترکیب [paknevis](https://github.com/afshin-ir/paknevis) و [davat](https://github.com/mh-salari/davat). فرهنگ واژه‌ها از [Persian-Words-Database](https://github.com/shahind/Persian-Words-Database).
- منابع املا و مستندنویسی: دستور خط فارسی فرهنگستان زبان و ادب فارسی، راهنمای سبک فارسی مایکروسافت، [CLDR](https://cldr.unicode.org/translation/language-specific/persian)، [Persian-HIG](https://github.com/shervinafshar/Persian-HIG) و [W3C alreq](https://www.w3.org/TR/alreq/).
- مجوز کد و متن: [MIT](LICENSE). فونت‌های همراه (دستخط بار، وزیرمتن، لاله‌زار) تحت SIL OFL 1.1 هستند.

</div>
