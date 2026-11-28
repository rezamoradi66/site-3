# MoradiApp.ir v3.3.0 — گزارش تغییرات (CHANGELOG)

تاریخ انتشار سند: ۲۸ نوامبر ۲۰۲۶
نسخه مبنا: v3.2.0 (بسته Production cPanel، SHA-256: `ae44ba5e…5a9c8f8`)
مبنای اصلاحات: گزارش ممیزی جامع v3.2.0 (موارد P0 تا P3 و یافته‌های A/I)

---

## ۱) اصلاح کامل نقاط ضعف ممیزی

### موارد P0
| شناسه ممیزی | اقدام انجام‌شده | محل |
| --- | --- | --- |
| P0-01 | آزمون عملیاتی کامل در محیط واقعی (PHP 8.3 + MariaDB 11.8): نصب سه‌مرحله‌ای واقعی، CRUD کامل پنل، آپلود GD، چرخه کامل MFA با TOTP و کد بازیابی، فرم دمو، اعلان SMTP واقعی، Migration — همه به‌صورت رفتاری اجرا و پاس شد (۱۲۳ تست). تنها آزمون‌های وابسته به هاست واقعی مشتری (TLS/HSTS واقعی دامنه، Cron هاست، restore روی همان سرور) Blocked است | گزارش تست |

### موارد P1
| شناسه | اقدام انجام‌شده | محل |
| --- | --- | --- |
| P1-01 | یکسان‌سازی هویت بصری صفحات داخلی با صفحه اصلی: هدر مشترک با منوی واحد (خانه/محصولات/خدمات/درباره ما/تماس با ما)، دکمه‌های «ورود» و «ثبت‌نام» در همه صفحات، پالت آبی/طلایی روشن یکسان (حذف زمینه کرم قدیمی)، منوی موبایل برگر یکسان، بردکرامب، فوتر واحد | `assets/css/main.css`، `includes/partials/header.php`، `includes/partials/footer.php` |
| P1-02 | اتصال بخش‌های خالی «درباره ما»: صفحه مدیریت جدید `admin/about.php` برای تخصص‌ها/رویکرد/آمار؛ یکسان‌سازی کلید آمار؛ رفع I-02 و I-03 | `admin/about.php`، `about.php` |
| P1-03 | حذف دارایی‌های بلااستفاده از بسته: `logo.png` (۹۹۴KB)، `favicon.svg` (۹۲KB)، `BTitr.ttf`، کد مرده `hero-visual.php` با آمار ساختگی (رفع I-01)؛ کنترل‌های جدید validator برای جلوگیری از بازگشت | حذف از بسته، `tests/validate_release.py` |
| P1-04 | بهینه‌سازی LCP: تبدیل تصویر Hero به WebP بهینه (۷۵۸KB → ۱۱۵KB)، فونت‌ها به woff2 (BYekan ۱۹KB / BKoodak ۱۸KB)، `preload` فونت اصلی و تصویر Hero با `fetchpriority=high` | `index.php`، `assets/fonts/`، `assets/images/brand/hero-infinity.webp` |
| P1-05 | انتقال ~۲۴KB CSS صفحه اصلی از داخل `index.php` به فایل قابل‌کش `assets/css/home.css` با cache-busting | `assets/css/home.css` |
| P1-06 | مسدودسازی صریح `config.sample.php` در هر دو الگوی FilesMatch `.htaccess` (رفع A-03) | `.htaccess:84-93,123-131` |

### موارد P2
| شناسه | اقدام انجام‌شده | محل |
| --- | --- | --- |
| P2-01 | ثبت رویداد `login_failed` در activity_log با محدود نرخ نوشتن (حداکثر ۱۰ رکورد/۱۵ دقیقه) — رفع A-06 | `admin/includes/auth.php` |
| P2-02 | CSP: allowlist پیکربندی‌پذیر برای `img-src`/`frame-src` از config؛ مسیر حذف تدریجی `unsafe-inline` استایل مستند شد — رفع A-01/A-02 | `includes/bootstrap.php`، `config/config.sample.php` |
| P2-03 | اعلان ایمیلی درخواست دمو: کلاینت SMTP داخلی سبک (EHLO/STARTTLS/AUTH LOGIN)، تنظیمات از config امن، شکست ایمیل هرگز درخواست را حذف نمی‌کند، ثبت `sent/failed/skipped` در دیتابیس و `data/logs/mail.log` | `includes/mailer.php` |
| P2-04 | یکسان‌سازی منوی داخلی و رفتار موبایل با صفحه اصلی + افزودن دکمه‌های ورود/ثبت‌نام به هدر مشترک | `includes/partials/header.php` |
| P2-05 | Schema.org JSON-LD: Organization + WebSite در صفحه اصلی، BreadcrumbList در صفحات داخلی، SoftwareApplication در صفحه محصول، FAQPage در FAQ، NewsArticle در اخبار | صفحات عمومی |
| P2-06 | متای پویا از دسته‌های واقعی دیتابیس در فهرست محصولات (رفع I-08) | `products.php` |
| P2-07 | هماهنگ‌سازی مستندات: عنوان INSTALL-cPanel.md به v3.3.0، افزودن راهنمای ارتقای `UPDATE-v3.3.0-FA.md`، حذف رفرنس فونت‌های ناموجود از صفحات خطا (رفع I-04) و متن منسوخ «۵ سامانه» (رفع I-05)، هماهنگ‌سازی نسخه در مستندات (رفع I-06) | `docs/`، `500.php`، `install.php` |

### موارد P3 (طبق مأموریت v3.3.0 پیاده شد)
| شناسه | اقدام انجام‌شده | محل |
| --- | --- | --- |
| P3-02 | ماژول‌های محتوایی FAQ، اخبار و پروژه‌ها با جدول دیتابیس، پنل مدیریت کامل و صفحات عمومی (بدون هیچ محتوای نمونه) | `faq.php`، `news.php`، `news-single.php`، `projects.php`، سه جدول جدید |
| P3-04 | خروجی CSV درخواست‌های دمو (با BOM فارسی) + فیلتر وضعیت/تاریخ + نمودار روند واقعی | `admin/requests.php` |

### سایر یافته‌های امنیتی ممیزی
| شناسه | اقدام انجام‌شده | محل |
| --- | --- | --- |
| A-04 | پشتیبانی از پراکسی معتمد (`security.trusted_proxies` + `security.trusted_header`) برای تشخیص صحیح IP پشت Cloudflare/NAT | `includes/bootstrap.php` |
| A-07 | فعال‌سازی قفل حساب سطح دیتابیس (`locked_until` + `failed_attempts` با آستانه ۵ تلاش) در کنار rate limit فایل — ستون legacy واقعاً استفاده شد | `admin/includes/auth.php` |
| A-08 | اعتبارسنجی host در `full_url` مقابل `app.canonical_host` | `includes/helpers.php` |
| A-10 | کدهای بازیابی MFA یک‌بارمصرف (۸ کد، ذخیره هش‌شده، مصرف یک‌بار با حذف هش) | `admin/includes/auth.php`، `admin/security.php` |

---

## ۲) امکانات جدید نسخه ۳٫۳٫۰

### عمومی (سایت)
- صفحه `/faq` با آکاردئون، FAQPage JSON-LD و حالت خالی حرفه‌ای
- صفحه `/news` و `/news/{slug}` با NewsArticle JSON-LD، og:type=article و اتصال به محصول مرتبط
- صفحه `/projects` برای پروژه‌ها/مشتریان واقعی (اتصال به محصول + نمایش در درباره ما)
- صفحه `/track` پیگیری امن درخواست دمو: کد ۱۶ کاراکتری غیرقابل حدس، فقط وضعیت عمومی، محدودیت نرخ (۲۰/۱۰ دقیقه با فاصله ۴ ثانیه)، CSRF
- نمایش نسخه محصول، مخاطبان هدف، کاربردهای سازمانی، دکمه «ورود به سامانه» و ویدئوی معرفی در صفحه محصول

### پنل مدیریت
- `admin/about.php` — مدیریت محتوای درباره ما (رفع دو بخش خالی همیشگی)
- `admin/faq.php` — CRUD کامل + ترتیب + انتشار/غیرفعال
- `admin/news.php` — اخبار با تصویر، تاریخ انتشار، محصول مرتبط، سئو، پیش‌نویس/انتشار
- `admin/projects.php` — پروژه‌ها با تصویر، تاریخ، محصول مرتبط، وضعیت
- `admin/migrate.php` — اجرای امن و idempotent Migration نسخه ۳٫۳٫۰ از پنل
- `admin/security.php` — تولید کدهای بازیابی MFA
- فیلدهای جدید محصول: عنوان انگلیسی، مخاطبان هدف، کاربردهای سازمانی، نسخه، لینک ورود، ویدئو، سئو اختصاصی
- خروجی CSV + فیلتر تاریخ/وضعیت + نمودار روند درخواست‌ها
- ساعات پاسخ‌گویی و اطلاعات تماس کاملاً از پنل (حذف هاردکد `contact.php`)

### موشن‌گرافی (بخش ۸ مأموریت)
- ورود مرحله‌ای Hero (تیتر → زیرتیتر → نشان‌ها → دکمه‌ها → تصویر) با زمان‌بندی منظم
- خطوط ارتباطی مداری با نقاط آبی/طلایی، ترسیم خط SVG (lineDraw) و جریان داده (linkFlow/orbitSpin)
- لایه‌های Silk و Liquid قبلی حفظ و هماهنگ با عناصر جدید شد
- Scroll Animation با IntersectionObserver برای بخش‌ها/کارت‌ها + `in-view`، شمارنده‌های واقعی آمار
- Hover حرفه‌ای کارت‌ها (سایه عمیق‌تر، بالا آمدن جزئی، بدون جابه‌جایی محتوا)
- همه انیمیشن‌ها فقط transform/opacity، rAF و passive listeners؛ رعایت کامل `prefers-reduced-motion`؛ بدون کتابخانه خارجی

### امنیت
- قفل حساب واقعی سطح دیتابیس + ثبت شکست ورودها در لاگ پنل
- کدهای بازیابی MFA یک‌بارمصرف
- تشخیص IP پشت پراکسی معتمد
- تله زمانی فرم + honeypot + محدودیت ارسال دوسطحی (حفظ شده و تست مجدد شد)
- allowlist پیکربندی‌پذیر CSP برای منابع تصویر/iframe دمو

---

## ۳) اصلاحات عملکردی
- وزن صفحه اصلی: ~۱٫۳MB → **~۴۶۰KB** (هدف مأموریت: کمتر از ۰٫۷MB — محقق شد)
- LCP: PNG ۷۵۸KB → WebP ۱۱۵KB با preload و fetchpriority
- فونت‌ها: TTF ۱۵۴KB → woff2 ~۳۸KB با preload (حذف FOUT محسوس)
- CSS صفحه اصلی از HTML جدا و قابل کش شد
- ~۱٫۱MB دارایی بلااستفاده از بسته Production حذف شد

## ۴) اصلاحات SEO
- Schema.org (Organization/WebSite/SoftwareApplication/FAQPage/NewsArticle/BreadcrumbList)
- متای پویا از داده واقعی محصولات/اخبار
- Canonical، Open Graph و Twitter Card حفظ و برای صفحات جدید گسترش یافت
- sitemap داینامیک شامل مسیرهای جدید (faq/news/projects)

## ۵) مهاجرت دیتابیس
- `database/migrations/002-v330.sql` — کاملاً افزودنی و idempotent؛ هیچ داده‌ای حذف/بازنویسی نمی‌کند
- ستون‌های جدید: `products` (۸ ستون)، `demo_requests` (۳ ستون + ایندکس یکتای tracking)، `admin_users.recovery_codes`
- جدول‌های جدید: `faq_items`، `news_posts`، `projects`
- اجرا از پنل (سلامت سامانه) یا phpMyAdmin

## ۶) وضعیت شناخته‌شده باقی‌مانده
- `style-src 'unsafe-inline'` فعلاً برای سازگاری استایل‌های اداری پنل باقی است؛ مسیر حذف تدریجی مستند است
- آزمون TLS/HSTS واقعی، Cron هاست و restore روی سرور واقعی مشتری نیازمند دسترسی هاست است (Blocked در گزارش تست)
