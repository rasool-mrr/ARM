🌐 [English](README.md) | **فارسی**

<div dir="rtl">

# ARM

**ARM** مخفف **Account Record Manager** (مدیر سوابق حساب) است.

یک برنامه‌ی دسکتاپ ساده برای ویندوز (نوشته‌شده با پایتون و [CustomTkinter](https://github.com/TomSchimansky/CustomTkinter)) که ابزار خط فرمان `windscribe-cli` را در یک رابط گرافیکی قرار می‌دهد. این برنامه فهرستی از اطلاعات حساب‌ها را نگه می‌دارد، با یک کلیک وارد حساب می‌شود، و می‌تواند وضعیت محلی‌ای را که کلاینت Windscribe در رجیستری کاربر فعلی ذخیره می‌کند بازنشانی کند.

## دانلود

آخرین نسخه را از [صفحه‌ی Releases](../../releases/latest) دریافت کنید، یا از لینک‌های مستقیم استفاده کنید:

| پلتفرم | دانلود |
|---|---|
| ویندوز ۱۰/۱۱ | [ARM-windows.exe](../../releases/latest/download/ARM-windows.exe) |
| لینوکس | [ARM-linux.tar.gz](../../releases/latest/download/ARM-linux.tar.gz) |
| مک‌او‌اس | [ARM-macos.zip](../../releases/latest/download/ARM-macos.zip) |

> **پلتفرم پشتیبانی‌شده ویندوز است.** ARM به ابزارهای ویندوز (`reg`، `tasklist`، `taskkill`، `sc`) و فایل `windscribe-cli.exe` وابسته است؛ بنابراین در لینوکس و مک پنجره باز می‌شود اما دکمه‌های Clean و Open کار نمی‌کنند.
>
> **نسخه‌های آماده امضای دیجیتال ندارند.** ممکن است ویندوز (SmartScreen) هشدار نشان دهد: روی **More info ← Run anyway** بزنید. در مک روی برنامه راست‌کلیک کنید و **Open** را انتخاب کنید. برخی آنتی‌ویروس‌ها فایل‌های ساخته‌شده با PyInstaller را مشکوک تشخیص می‌دهند (هشدار اشتباه رایج است)؛ در صورت تمایل می‌توانید برنامه را از روی سورس اجرا کنید (توضیح در ادامه). نسخه‌ی ویندوز هنگام اجرا دسترسی مدیر (Administrator) می‌خواهد که برای توقف سرویس Windscribe در دکمه‌ی Clean لازم است.

## امکانات

- **انتخاب پوشه‌ی CLI** – پوشه‌ای را که `windscribe-cli.exe` در آن است انتخاب کنید؛ مسیر ذخیره می‌شود و با نقطه‌ی سبز/قرمز وضعیتش نمایش داده می‌شود.
- **Open** – اگر Windscribe بسته باشد، برنامه (و سرویس ویندوزی آن) را اجرا می‌کند.
- **Clean** – Windscribe و همه‌ی پردازش‌های پس‌زمینه‌ی مرتبط را می‌بندد و سپس دو کلید رجیستری زیر را حذف می‌کند.
- **Logout** – دستور `windscribe-cli logout` را اجرا می‌کند.
- **فهرست حساب‌ها** – هر تعداد ردیف (نام کاربری / رمز عبور / ایمیل) که بخواهید اضافه یا حذف کنید. هر تغییر بلافاصله ذخیره می‌شود.
- **Login** – دکمه‌ی هر ردیف، همان حساب را با `windscribe-cli` وارد می‌کند.
- **بخش Output** – هر دستوری که اجرا شده و خروجی آن را نشان می‌دهد.

## دکمه‌ی Clean چه کاری انجام می‌دهد؟

به ترتیب:

1. سرویس ویندوزی `WindscribeService` را متوقف می‌کند.
2. همه‌ی پردازش‌های در حال اجرا که نامشان شامل `windscribe`، `wsappcontrol` یا `wstunnel` است را به‌اجبار می‌بندد.
3. دو دستور زیر را با ۲ ثانیه وقفه بین آن‌ها اجرا می‌کند:

```bat
reg delete "HKCU\Software\Microsoft\Windows\CurrentVersion\NetControlPort" /f
reg delete "HKCU\Software\Windscribe\Windscribe2" /f
```

این کلیدها در `HKEY_CURRENT_USER` هستند، یعنی فقط تنظیمات کاربر فعلی تغییر می‌کند. دفعه‌ی بعد که Windscribe اجرا شود مانند یک نصب تازه رفتار می‌کند (تنظیمات و وضعیت ورود آن کاربر پاک شده است).

## اجرا از روی سورس

### پیش‌نیازها

- ویندوز ۱۰/۱۱
- پایتون ۳.۹ یا بالاتر
- برنامه‌ی دسکتاپ Windscribe نصب‌شده (فایل‌های `windscribe-cli.exe` و `Windscribe.exe` را فراهم می‌کند)

```bash
pip install -r requirements.txt
```

### نحوه‌ی استفاده

```bash
python arm_ctk.py
```

1. روی **windscribe-cli** کلیک کنید و پوشه‌ی نصب Windscribe را انتخاب کنید (پیش‌فرض: `C:\Program Files\Windscribe`).
2. با **＋ Add account** ردیف حساب‌ها را پر کنید و روی **Login** ردیف موردنظر بزنید.
3. در صورت نیاز از **Clean**، **Logout** و **Open** استفاده کنید.

> **برای Clean با دسترسی مدیر اجرا کنید.** سرویس Windscribe و برخی پردازش‌های آن محافظت‌شده‌اند و متوقف کردنشان معمولاً به ترمینال با دسترسی بالا نیاز دارد. بدون آن، کلیدهای رجیستری باز هم حذف می‌شوند، اما بخش Output هشدار می‌دهد که برخی پردازش‌ها هنوز در حال اجرا هستند.

## دستور Login

ARM ابتدا `windscribe-cli login <user> <password>` را امتحان می‌کند. اگر با خطا تمام شود، نام کاربری و رمز عبور را به پرسش‌های تعاملی CLI می‌دهد. اگر نسخه‌ی CLI شما آرگومان‌های دیگری می‌خواهد، تابع `_login` را در `arm_ctk.py` ویرایش کنید.

## داده‌ها و امنیت

حساب‌ها و پوشه‌ی CLI به‌صورت **متن ساده** در فایل `arm_data.json` کنار اسکریپت ذخیره می‌شوند. این فایل در `.gitignore` قرار دارد؛ **هرگز آن را commit یا منتشر نکنید.** برای امنیت بیشتر می‌توانید ذخیره‌سازی را با Windows Credential Manager (مثلاً با بسته‌ی `keyring`) جایگزین کنید.

## سلب مسئولیت

این پروژه برای اهداف پژوهشی و آموزشی منتشر شده است — مستندسازی اینکه یک سازوکار تشخیص سمت کلاینت چگونه وضعیت را روی دستگاه خودتان ذخیره می‌کند و چگونه می‌توان آن را بررسی و بازنشانی کرد. رعایت شرایط استفاده‌ی Windscribe (Terms of Service) بر عهده‌ی خود شماست. این پروژه به Windscribe وابسته نیست و مورد تأیید آن نیست. هیچ تضمینی وجود ندارد؛ با مسئولیت خودتان استفاده کنید.

</div>

<details>
<summary>Original English disclaimer</summary>

Published for research and educational purposes — documenting how a client-side detection mechanism stores state on your own machine, and how to inspect and reset it. Complying with Windscribe's Terms of Service is your responsibility. Not affiliated with or endorsed by Windscribe. No warranty; use at your own risk.

</details>
