<div align="center">

# MTerm

**Fast SSH client for Android, Windows & iOS**<br>
Terminal, SFTP, port forwarding, snippets, one-tap 3X-UI / Marzban commands and fingerprint lock.

[![Latest release](https://img.shields.io/github/v/release/mojix4/mterm-releases?label=latest&color=2ea44f)](https://github.com/mojix4/mterm-releases/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/mojix4/mterm-releases/total?color=blue)](https://github.com/mojix4/mterm-releases/releases)
[![License: MIT](https://img.shields.io/badge/license-MIT-yellow.svg)](LICENSE)
[![Platforms](https://img.shields.io/badge/platforms-Android%20%7C%20Windows%20%7C%20iOS-555)](https://github.com/mojix4/mterm-releases/releases/latest)

### [⬇️ Download the latest version](https://github.com/mojix4/mterm-releases/releases/latest)

| 🤖 Android | 🪟 Windows (x64) | 🍏 iOS (unsigned) |
|:---:|:---:|:---:|
| [**`MTerm-vX.Y.Z.apk`**](https://github.com/mojix4/mterm-releases/releases/latest) | [**`MTerm-vX.Y.Z-windows-x64.zip`**](https://github.com/mojix4/mterm-releases/releases/latest) | [**`MTerm-vX.Y.Z-ios-unsigned.ipa`**](https://github.com/mojix4/mterm-releases/releases/latest) |

🌐 Website: **https://mojix4.github.io/mterm-releases/** · 💻 Source: **[mojix4/mterm](https://github.com/mojix4/mterm)**

[English](#english) · [فارسی](#فارسی)

</div>

---

## English

MTerm is a pocket SSH terminal for managing your own Linux servers, especially VPSes running panels such as 3X-UI or Marzban. Add a server once and connect with one tap. No account, no middle server: the app connects straight from your device to your server.

### Features

**Terminal**
- Full xterm-256color SSH terminal, several sessions at once with a session bar
- Customizable key bar (Esc, Ctrl, Alt, Tab, arrows, joystick, custom keys and macros) plus a full key panel
- Smart text selection: long-press selects a whole link, IP:port, path or e-mail; handles with a magnifier; Copy / Paste / Open link
- Command suggestions from your history and snippets, search in output, clickable links
- 10 colour schemes, bundled fonts, per-server theme and font size
- Auto-reconnect when the connection drops; Android keeps sessions alive in the background
- Windows: tab shortcuts (Ctrl+Tab, Ctrl+Shift+T / W), copy-on-select, right-click paste, split view

**Connecting**
- Password or SSH key login (paste a key, import key files or `~/.ssh/config`, generate Ed25519 keys and install your public key)
- ⚡ Quick Connect: type an address and password, connect, save the server afterwards if you like
- Saved servers and passwords, updated automatically when a server's password changes
- Keychain for shared keys, groups and tags, jump host, per-server SOCKS5 proxy, environment variables, startup command
- Host key verification to spot spoofed servers; clear error messages instead of endless loading

**Files & networking**
- SFTP file manager: browse, upload / download (also whole folders), rename, delete, permissions, built-in editor with find & replace
- Port forwarding: local, remote (-R) and dynamic SOCKS5

**Server tools**
- Live status (CPU, RAM, disks, network), processes, systemd and Docker services with logs, open ports
- Docker, Cron & systemd timers, Domains & SSL (nginx, certbot, expiry dates)
- One-tap security check (root login, password auth, firewall, fail2ban, updates, SSL, post-quantum SSH) with copyable fixes
- Run a command on several servers at once

**Commands**
- Ready-made command library for server admin, 3X-UI, Marzban, Kariz and BackPack, updated weekly; risky commands (installers, reboot) ask first
- Your own snippets with folders and `{{variables}}`, run with one tap

**Privacy & app**
- App lock with PIN or fingerprint, auto-lock; privacy mode hides addresses on screen
- Encrypted backup and restore (`.mterm` file)
- 9 languages: English, Persian, Arabic, Turkish, Russian, German, French, Spanish, Chinese
- Light, dark or system theme; built-in update check with "What's new"; updates install over the old version and keep your servers

### Install

| Platform | File | How to install |
|---|---|---|
| Android | `MTerm-vX.Y.Z.apk` | Open the file and allow installs from unknown sources |
| Windows (64-bit) | `MTerm-vX.Y.Z-windows-x64.zip` | Unzip and run `MTerm.exe` |
| iOS 15+ | `MTerm-vX.Y.Z-ios-unsigned.ipa` | Sideload with a tool such as Sideloadly or AltStore (a free Apple ID needs re-signing every 7 days) |

Files are on the [latest release](https://github.com/mojix4/mterm-releases/releases/latest) page. Inside the app, **Settings › About › Check for updates** finds new versions.

---

<div dir="rtl">

## فارسی

MTerm یه ترمینال SSH جیبیه برای مدیریت سرورهای لینوکسی‌تون، مخصوصاً VPS‌هایی که روشون پنل‌هایی مثل 3X-UI یا Marzban نصبه. سرورتون رو یه بار اضافه می‌کنید و از اون به بعد با یه لمس وصل می‌شید؛ بدون هیچ سرور واسطه‌ای و بدون ثبت‌نام. اتصال مستقیم از گوشی یا کامپیوتر شما به سرور خودتونه.

### امکانات

- **ترمینال کامل SSH** با چند نشست هم‌زمان، نوار کلید قابل شخصی‌سازی (Ctrl، Esc، Tab، جهت‌ها، جوی‌استیک، کلیدهای دلخواه) و پنل کامل کلیدها
- **انتخاب هوشمند متن**: با نگه داشتن انگشت، کل لینک، IP:پورت، مسیر یا ایمیل انتخاب می‌شه؛ دستگیره و ذره‌بین؛ کپی، چسباندن و باز کردن لینک
- **پیشنهاد دستور** از تاریخچه و دستورهای ذخیره‌شده، جست‌وجو در خروجی، لینک‌های قابل کلیک
- **۱۰ رنگ‌بندی ترمینال** و چند فونت، تم و اندازهٔ فونت جدا برای هر سرور
- **اتصال دوباره خودکار** وقتی اتصال قطع می‌شه؛ در اندروید نشست‌ها در پس‌زمینه زنده می‌مونن
- **ورود با رمز یا کلید SSH**: وارد کردن کلید از کلیپ‌بورد یا فایل، ساخت کلید Ed25519 و نصب کلید عمومی روی سرور
- **اتصال سریع ⚡**: فقط آدرس و رمز رو بزنید و وصل شید، بعد اگه خواستید سرور رو ذخیره کنید
- **ذخیرهٔ سرورها و رمزها**: اگه رمز سرور عوض شده باشه، رمز جدید جایگزین می‌شه
- **گروه و برچسب، Jump host، پروکسی SOCKS5 برای هر سرور**، متغیرهای محیطی و دستور شروع
- **مدیریت فایل (SFTP)**: آپلود و دانلود (حتی پوشهٔ کامل)، تغییر نام، حذف، دسترسی‌ها و ویرایشگر داخلی
- **Port forwarding**: محلی، معکوس (‎-R‎) و SOCKS5
- **ابزارهای سرور**: وضعیت زندهٔ CPU و رم و دیسک و شبکه، پردازش‌ها، سرویس‌ها و Docker، پورت‌ها، Cron، دامنه و SSL
- **بررسی امنیت با یه لمس** با راه‌حل آمادهٔ قابل کپی
- **اجرای یه دستور روی چند سرور** به‌صورت هم‌زمان
- **دستورات آماده**: کتابخونه‌ای از دستورهای پرکاربرد برای مدیریت سرور، 3X-UI، Marzban، کاریز و BackPack که هر هفته به‌روز می‌شه؛ دستورهای حساس مثل نصب یا ریبوت قبل از اجرا تأیید می‌گیرن
- **دستورات شخصی** با پوشه و متغیر، اجرا با یه لمس
- **امنیت کلید سرور**: اثر انگشت کلید هر سرور بررسی می‌شه تا اتصال جعلی شناسایی بشه
- **قفل برنامه** با PIN یا اثر انگشت و حالت حریم خصوصی برای مخفی کردن آدرس‌ها
- **پشتیبان‌گیری رمزنگاری‌شده** و بازگردانی
- **۹ زبان**: فارسی، انگلیسی، عربی، ترکی، روسی، آلمانی، فرانسوی، اسپانیایی و چینی
- **تم روشن، تیره یا هماهنگ با سیستم**
- **به‌روزرسانی بدون حذف**: نسخه‌های جدید روی قبلی نصب می‌شن و سرورها و رمزها سر جاشون می‌مونن

### دانلود و نصب

از صفحهٔ [آخرین نسخه](https://github.com/mojix4/mterm-releases/releases/latest) فایل مناسب رو بگیرید:

| پلتفرم | فایل | نصب |
|---|---|---|
| اندروید | `MTerm-vX.Y.Z.apk` | فایل رو باز کنید و «نصب از منابع ناشناس» رو اجازه بدید |
| ویندوز (۶۴ بیتی) | `MTerm-vX.Y.Z-windows-x64.zip` | زیپ رو باز کنید و `MTerm.exe` رو اجرا کنید |
| iOS 15 به بالا | `MTerm-vX.Y.Z-ios-unsigned.ipa` | با Sideloadly یا AltStore نصب کنید (با Apple ID رایگان هر ۷ روز باید دوباره امضا بشه) |

داخل برنامه هم از **تنظیمات › درباره › بررسی به‌روزرسانی** می‌تونید نسخهٔ جدید رو بگیرید.

</div>

---

## Links

- Website: https://mojix4.github.io/mterm-releases/
- Source code: https://github.com/mojix4/mterm
- `commands.json` in this repo is the Ready commands library the app downloads (updated automatically).

## Credits

MTerm's server tools (Docker, Cron, Domains & SSL, History and parts of the security check) re-implement in Dart command flows and checks from [ZentraDeck](https://github.com/CyberRhythm/ZentraDeck), MIT License, Copyright (c) 2026 Amir Hamrang (CyberRhythm).

## License

[MIT](LICENSE) © 2026 mojix4
