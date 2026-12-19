# Persian Academic DOCX

## از متن فارسی تا یک Word واقعی، مرتب و آماده ارائه

یک اسکیل رایگان و متن‌باز برای **Claude** که متن فارسی را به سند حرفه‌ای Microsoft Word تبدیل می‌کند و فایل‌های DOCX فارسی را بررسی می‌کند؛ چه برای پایان‌نامه و مقاله باشید و چه برای گزارش اداری، قرارداد یا جزوه آموزشی.

<p align="center">
  <a href="https://github.com/yasamansaffarii/persian-word-assistant-SKILL/releases">
    <img src="https://img.shields.io/github/v/release/yasamansaffarii/persian-word-assistant-SKILL?style=for-the-badge&label=نسخه" alt="Latest release">
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/license-MIT-green?style=for-the-badge" alt="MIT License">
  </a>
  <a href="https://github.com/yasamansaffarii/persian-word-assistant-SKILL/issues">
    <img src="https://img.shields.io/github/issues/yasamansaffarii/persian-word-assistant-SKILL?style=for-the-badge&color=orange" alt="GitHub Issues">
  </a>
</p>

> بدون تنظیم دستی RTL، فونت، نیم‌فاصله، ارقام و فرمول‌ها؛ خروجی را در Word بررسی کنید و استفاده کنید.

## چرا از این اسکیل استفاده کنید؟

| قابلیت | خروجی واقعی |
|---|---|
| **راست‌چین حرفه‌ای** | پشتیبانی RTL در سند و جدول‌ها |
| **قالب‌بندی متن فارسی** | نیم‌فاصله، علائم نگارشی، ارقام و واژه‌های فارسی |
| **فونت ترکیبی هوشمند** | بی‌نازنین ۱۴ برای متن فارسی و Times New Roman ۱۲ برای واژه‌های لاتین |
| **معادلات قابل ویرایش** | تبدیل LaTeX به معادلات واقعی OMML و شماره‌گذاری خودکار |
| **شماره‌گذاری و ارجاع** | کپشن شکل و جدول، فهرست‌ها و Cross-reference واقعی در Word |
| **پانویس اصطلاحات** | معادل انگلیسی اصطلاحات فنی در نخستین کاربرد |
| **کنترل کیفیت DOCX** | گزارش مشکلات رایج یک فایل فارسی و پیشنهاد اصلاح |
| **خروجی Word** | فایل `.docx` سازگار با Microsoft Word |

## مناسب چه کسانی است؟

- 🎓 دانشجویان، برای پایان‌نامه، رساله و پروپوزال
- 🔬 پژوهشگران، برای مقاله، گزارش و مستندات علمی
- 🏛️ دانشگاه‌ها و مؤسسات آموزشی، برای قالب‌های استاندارد و جزوه
- 🏢 مدیران و متخصصان، برای گزارش و مستندات رسمی
- ✍️ نویسندگان و مترجمان، برای آماده‌سازی متن نشر
- ⚖️ حقوقی‌ها و مشاوران، برای قراردادها و گزارش‌های حرفه‌ای

## نمونه‌ها

### قبل و بعد

فایل‌های نمونه موجود در مخزن را مقایسه کنید:

- [سند نمونه قبل از قالب‌بندی](Skll-test-Before.docx)
- [سند نمونه بعد از قالب‌بندی](Skll-test-After.docx)

## نصب و شروع

### نصب در Claude

1. فایل [persian-academic-docx (1).skill](persian-academic-docx%20(1).skill) را دانلود کنید.
2. وارد Claude شوید و به `Settings` → `Capabilities` بروید.
3. بخش `Skills` را باز کنید و `Upload skill` را انتخاب کنید.
4. فایل را آپلود کنید و کلید اسکیل را فعال کنید.
5. یک گفت‌وگوی جدید شروع کنید و متن فارسی یا فایل DOCX را ارسال کنید.

> اگر Claude فایل `.skill` را نپذیرفت، پسوند آن را موقتاً به `.zip` تغییر دهید.

### فعال‌سازی اجرای کد

برای ساخت و بررسی خودکار فایل Word، در Claude گزینه **Code execution and file creation** را در بخش `Capabilities` فعال کنید.

## چند درخواست آماده

```text
این پایان‌نامه را در Word و با قالب استاندارد فارسی بساز.
فهرست مطالب، فهرست شکل‌ها و جدول‌ها را هم ایجاد کن.
```

```text
این فایل DOCX را بررسی کن.
مشکل‌های RTL، فونت، نیم‌فاصله، اعداد و شماره‌گذاری را گزارش بده
و سپس آنها را اصلاح کن.
```

```text
این متن را به یک گزارش مدیریتی حرفه‌ای و راست‌چین تبدیل کن.
جدول‌ها، تیترها و بخش‌های اصلی را قالب‌بندی کن.
```

```text
این مقاله را به قالب Word فارسی تبدیل کن.
فرمول‌های LaTeX را معادل OMML و قابل ویرایش بساز،
کپشن‌ها و ارجاع‌های متقابل را اضافه کن.
```

## استفاده از خط فرمان

محتویات ابزار و اسکریپت‌ها درون فایل `.skill` قرار دارند. ابتدا آرشیو را استخراج کنید و سپس از خط فرمان استفاده کنید:

```bash
pip install -r requirements.txt

python3 scripts/md2docx.py assets/example.md -o thesis.docx
python3 scripts/lint_docx.py thesis.docx
```

پیش‌نیازها:

- Python 3
- Pandoc نسخه ۳ یا بالاتر
- دو بسته Python: `python-docx` و `lxml`
- انتخابی: LibreOffice برای پیش‌نمایش PDF

نمونه‌های Markdown و راهنمای ساختار در آرشیو اسکیل قرار دارند.

## امکانات فنی

- تبدیل متن Markdown فارسی و فرمول‌های LaTeX به DOCX
- به‌کارگیری بی‌نازنین ۱۴ برای فارسی و Times New Roman ۱۲ برای واژه‌های لاتین
- اصلاح ارقام فارسی، علائم نگارشی، نیم‌فاصله و نقل قول‌ها
- نگهداری ارقام و زبان لاتین در فرمول‌ها و شناسه‌های فنی
- معادلات Word OMML قابل ویرایش
- کپشن و جدول‌فهرست سازگار با ساختار سند
- ارجاع‌های متقابل واقعی از طریق Bookmark و فیلدهای `REF`
- واژه‌نامه فارسی–انگلیسی و پانویس خودکار در نخستین کاربرد
- بررسی و گزارش مشکلات فایل‌های DOCX فارسی

## نکات مهم

- برای نمایش صحیح بی‌نازنین، فونت باید روی رایانه شما نصب باشد.
- بعد از باز کردن خروجی در Microsoft Word، برای به‌روزرسانی فهرست‌ها و فیلدها روی **Yes** بزنید.
- قالب نهایی بسته به شیوه‌نامه دانشگاه یا سازمان قابل تنظیم است.
- خروجی برای انتشار، دفاع، چاپ یا استفاده رسمی باید نهایی و توسط انسان بررسی شود.

## اسکیل یا برنامه؟

این مخزن یک **اسکیل Claude** و مجموعه ابزارهای خط فرمان است؛ برنامه مستقل وب یا دسکتاپ نیست.

## مشارکت

ایده دارید؟ با [Issue جدید](https://github.com/yasamansaffarii/persian-word-assistant-SKILL/issues/new) کمک کنید پروژه بهتر شود:

- گزارش خطا یا مشکل قالب‌بندی
- پیشنهاد قالب برای رشته یا سازمان خاص
- افزودن واژه‌های تخصصی به واژه‌نامه
- بهبود اسکریپت‌ها و نمونه‌ها
- پیشنهاد قابلیت‌های DOCX جدید

Pull Request هم خوش‌آمد است.

## مجوز

این پروژه تحت مجوز **MIT** منتشر شده است. برای جزئیات، [LICENSE](LICENSE) را ببینید.

اگر برای شما مفید بود، با یک ⭐ از آن حمایت کنید؛ ساده‌ترین راه برای دیده شدن و توسعه پروژه است.

---

<details>
<summary><strong>English summary</strong></summary>

**Persian Academic DOCX** is a free, open-source Claude Skill and CLI toolkit for creating and auditing professional Persian Microsoft Word documents. It supports RTL layout, mixed Persian/Latin fonts, Persian digits and punctuation, editable Word equations, automatic-style captions, real cross-references, Persian–English technical-term footnotes, and DOCX quality checks.

The repository includes a ready-to-upload `.skill` package plus Persian and English usage examples.

</details>
