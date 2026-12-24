[README.txt](https://github.com/user-attachments/files/36806697/README.txt)
<div align="center">

# 🛒 SmartMarket POS — v1.5
### Enterprise Supermarket Point of Sale & Accounting System
#### نظام إدارة السوبرماركت ونقاط البيع والمحاسبة المتكامل

[![.NET](https://img.shields.io/badge/.NET-8.0%20Windows-512BD4?style=for-the-badge&logo=dotnet)](https://dotnet.microsoft.com/)
[![SQL Server](https://img.shields.io/badge/SQL%20Server-Express%20%7C%20Enterprise-CC2927?style=for-the-badge&logo=microsoftsqlserver)](https://www.microsoft.com/sql-server)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-0078D6?style=for-the-badge&logo=windows)](https://www.microsoft.com/windows)
[![Security](https://img.shields.io/badge/License-RSA--2048%20%7C%20DPAPI-10B981?style=for-the-badge)]()

[🇺🇸 English Documentation](#-english-documentation) • [🇩🇿 التوثيق باللغة العربية](#-التوثيق-باللغة-العربية)

</div>

---

## 🇺🇸 English Documentation

### 📋 Overview
**SmartMarket POS v1.5** is a high-performance desktop Point of Sale (POS) and comprehensive accounting solution built with **C# (.NET 8 Windows Forms)** and **Microsoft SQL Server**. Engineered to scale beyond **10 million records**, it combines retail speed, double-entry financial accuracy, hardware peripherals integration, **Gemini AI** automation, **Telegram Bot** alerts, and a built-in **LAN Web POS** for mobile devices.

### ✨ Key Features

#### 1. 🛒 High-Speed Point of Sale (POS)
* **Flexible & Split Payments:** Supports Cash, Customer Credit (Debt), and Split Payments (Cash + CIB/Edahabia Card + Credit) in a single invoice.
* **Multi-Unit & Multi-Barcode:** Link Piece, Pack, and Carton barcodes with distinct prices and automatic base-unit stock conversion.
* **Electronic Scale & Scanner Sanitization:** Parses weight/price scale barcodes and automatically normalizes `AZERTY`, `QWERTY`, and Arabic keyboard layout mismatches.
* **Automated Promotions & Loyalty:** Built-in quantity discounts, `Buy 2 Get 1 Free` bundles, and customer loyalty points earning/redemption.

#### 2. 📊 Accounting Engine & Fiscal Closing
* **Weighted Average Cost (WAC):** Automatically recalculates average purchase cost upon every supplier purchase invoice.
* **Root-Level Transaction Undo:** Atomically reverses any erroneous movement (sale, expense, transfer, damage) inside a SQL transaction, restoring stock quantities, cash balances, and party ledgers.
* **Cash Denomination Counter:** Built-in banknote/coin counter (2000, 1000, 500 DZD...) with automatic shortage/surplus posting.
* **Fiscal Year Closing & Archiving:** One-click year-end closing that archives historical invoices into `Sales_Archive` and carries forward closing balances.

#### 3. 📦 Inventory & FEFO Batch Tracking
* **Expiry Tracking (FEFO):** First-Expired, First-Out batch deduction with 30-day proactive expiration alerts.
* **Returns & Write-Offs:** Full Sales & Purchase Returns management with return receipt printing, plus authorized damaged-goods logging.

#### 4. 🤖 Gemini AI & Telegram Bot Integration
* **AI Invoice Scanner (OCR):** Scan supplier invoices via Gemini AI to extract items, costs, and quantities directly into inventory.
* **Financial Advisor & Voice Commands:** AI store analytics, voice-to-action cashier commands, and neural Text-to-Speech (TTS) audio feedback.
* **Telegram Bot Alerts:** Automated daily sales reports, below-cost sale warnings, low-stock alerts, and encrypted backup uploads.

#### 5. 📱 LAN Mobile POS & Stocktaking
* **Built-in Local Web Server:** Enables staff to use smartphones or browsers over local Wi-Fi for mobile sales and rapid stocktaking without internet access.

#### 6. 🕌 Islamic Zakat Calculator & Localization
* **Automated Zakat Calculation (2.5%):** Computes Zakat Nisab based on liquid cash, vault balances, inventory valuation, and receivables minus supplier payables, with automatic Hawl reminders.
* **Full RTL & Dark Mode:** Seamless Arabic RTL interface, global Dark Mode theme engine, and 80mm/58mm thermal + A4 reporting.

### 🛡️ Security & Architecture
* **Password Hashing:** `PBKDF2-HMACSHA256` (100,000 iterations) with unique per-user salts and automatic legacy hash upgrades.
* **Secret & Backup Encryption:** `.env` credentials and automated/manual XML backups encrypted via **Windows DPAPI**.
* **LAN Server Hardening:** Token-based manager authentication (`X-User-Token`), strict CORS policies, and `UPDLOCK/ROWLOCK` concurrency protection against negative stock.
* **Asymmetric Licensing:** Hardware-locked activation verified via **RSA-2048** digital signatures with anti-clock-tampering protection.

### 🛠️ Prerequisites
* **OS:** Windows 10 / Windows 11 (64-bit).
* **Runtime:** [.NET 8.0 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/8.0).
* **Database:** Microsoft SQL Server (Express / Standard / Enterprise) or LocalDB.
* **IDE (for building):** Visual Studio 2022 with `.NET desktop development` workload.

### 🚀 Quick Start
1. **Clone the repository:**
   ```bash
   git clone https://github.com/YOUR_USERNAME/SmartMarket-POS-v1.5.git
   cd SmartMarket-POS-v1.5
   ```
2. **Configure `.env`:**
   Create a `.env` file in the application output directory (next to the `.exe`):
   ```env
   SUPERMARKET_DB_CONNECTION=Data Source=localhost\SQLEXPRESS;Initial Catalog=SupermarketDB;Integrated Security=True;TrustServerCertificate=True;Encrypt=False;Pooling=True;Min Pool Size=0;Max Pool Size=200
   GEMINI_API_KEY=your_gemini_api_key_here
   TELEGRAM_BOT_TOKEN=your_telegram_bot_token_here
   TELEGRAM_CHAT_ID=your_chat_id_here
   ```
   > On first launch, the system automatically creates `SupermarketDB`, builds all tables/indexes, and encrypts sensitive `.env` secrets locally via DPAPI.
3. **Default Admin Login:**
   * **Username:** `المدير`
   * **Password:** `0000` *(Change immediately after first login)*

### 🏗️ Release Build & Obfuscation
1. Place `Confuser.CLI.exe` inside `Tools\ConfuserEx\`.
2. Open `Supermarket_System.sln` in **Visual Studio 2022**, select **`Release`**, and build (`Ctrl+Shift+B`) to generate the obfuscated binary inside the `Protected` directory.

---

<div dir="rtl" lang="ar">

## 🇩🇿 التوثيق باللغة العربية

### 📋 نظرة عامة
**SmartMarket POS v1.5** هو نظام سطح مكتب احترافي متكامل لإدارة نقاط البيع والمحاسبة والمخزون، مبني بتقنية **C# (.NET 8 Windows Forms)** وقاعدة بيانات **Microsoft SQL Server**. تم تصميمه لتحمل أكثر من **10 ملايين حركة** بكفاءة عالية، مع دمج **الذكاء الاصطناعي (Gemini AI)**، تنبيهات **تيليغرام**، ونقطة بيع وجرد عبر الهواتف على **الشبكة المحلية (LAN)**.

### ✨ أبرز الميزات والوظائف

#### 1. 🛒 نقطة بيع فائقة السرعة (POS)
* **طرق دفع متعددة ومختلطة:** دعم البيع النقدي، الآجل (الديون)، والدفع المختلط (نقدي + بطاقة CIB / الذهبية + دين آجل في فاتورة واحدة).
* **تعدد الوحدات والباركودات:** ربط (الحبة / الحزمة / الكرتون) بأسعار مختلفة وخصم الكمية المكافئة من المخزون تلقائياً.
* **دعم الميزان الإلكتروني وقارئ الباركود:** قراءة ملصقات الميزان (الوزن أو السعر) ومعالجة تعارض لوحات المفاتيح (`AZERTY` / `QWERTY` / العربية) تلقائياً.
* **العروض التلقائية ونقاط الولاء:** تفعيل خصومات الكميات وعروض `2+1 مجاناً`، واكتساب واستبدال نقاط العملاء مباشرة عند البيع.

#### 2. 📊 محرك محاسبي ومخزني متكامل
* **متوسط سعر الشراء المرجح (WAC):** إعادة احتساب تكلفة الشراء المرجحة تلقائياً مع كل فاتورة مشتريات.
* **التراجع والحذف من الجذور:** إمكانية التراجع عن أي حركة خاطئة (فاتورة، مصروف، تحويل، إتلاف) داخل معاملة SQL آمنة لإعادة الكميات للمخزون وأرصدة الصندوق والعملاء والموردين بدقة متناهية.
* **جرد الصندوق بالفئات النقدية:** عدّ الأوراق والقطع النقدية (2000، 1000، 500 دج...) وحساب الفارق (عجز / فائض) وترحيله محاسبياً.
* **إقفال وأرشفة السنوات المالية:** ترحيل الفواتير القديمة والأرصدة الختامية إلى جداول الأرشيف بضغطة زر.

#### 3. 📦 إدارة المخزون والصلاحية (FEFO)
* **تتبع الصلاحية والدفعات:** خصم البضاعة الأقرب انتهاءً تلقائياً (FEFO) مع تنبيهات استباقية للسلع التي تنتهي صلاحيتها خلال 30 يوماً.
* **المرتجعات والإتلاف:** إدارة كاملة لمرتجعات المبيعات والمشتريات وطباعة وصولات الإرجاع، وتسجيل الإتلاف بإذن إداري.

#### 4. 🤖 الذكاء الاصطناعي وتنبيهات Telegram
* **مسح فواتير الموردين (AI OCR):** تصوير فاتورة المورد وتحويل أصنافها وأسعارها إلى قاعدة البيانات تلقائياً عبر **Gemini AI**.
* **المساعد المالي والأوامر الصوتية:** تحليل أداء المتجر وتنفيذ قيود الكاشير صوتياً مع قراءة الردود صوتياً (TTS).
* **التكامل مع Telegram Bot:** إرسال ملخص المبيعات اليومي، تنبيهات البيع بأقل من التكلفة، نواقص المخزون، والنسخ الاحتياطية المشفرة لهاتف المدير.

#### 5. 📱 نقطة بيع وجرد بالهاتف عبر الشبكة المحلية (LAN Web)
* **خادم ويب محلي مدمج:** يتيح للعمال استخدام الهواتف الذكية أو المتصفح للبيع والجرد السريع عبر شبكة الواي فاي المحلية دون الحاجة لإنترنت خارجي.

#### 6. 🕌 حاسبة زكاة المال والمخزون
* **حساب النصاب الشرعي (2.5%):** احتساب الزكاة تلقائياً بناءً على السيولة النقدية في الصندوق والخزينة، قيمة البضاعة في المخزون، والديون المرجوة بعد خصم مستحقات الموردين، مع تنبيه تلقائي عند حلول الحول.

### 🛡️ الأمان وحماية البيانات
* **تشفير كلمات المرور:** استخدام خوارزمية `PBKDF2-HMACSHA256` (100,000 دورة) مع Salt عشوائي فريد لكل مستخدم.
* **حماية الأسرار والنسخ الاحتياطية:** تشفير ملفات `.env` والنسخ الاحتياطية التلقائية واليدوية عبر **Windows DPAPI**.
* **حماية خادم الشبكة (LAN):** مصادقة الجلسات عبر `X-User-Token`، تقييد `CORS`، ومنع البيع بالسالب على مستوى قاعدة البيانات.
* **نظام الترخيص الرقمي:** تفعيل مدى الحياة مرتبط ببصمة القرص الصلب وتوقيع غير متماثل **RSA-2048** مع حماية ضد التلاعب بساعة النظام.

### 🚀 خطوات التشغيل السريع
1. أنشئ ملف `.env` في مجلد التشغيل الرئيسي (بجانب الملف التنفيذي) وأضف سلسلة الاتصال ومفاتيح API كما في القسم الإنجليزي أعلاه.
2. عند أول تشغيل، يقوم النظام تلقائياً بإنشاء قاعدة البيانات `SupermarketDB` وكافة الجداول والفهارس.
3. **بيانات الدخول الافتراضية:** اسم المستخدم `المدير` وكلمة المرور `0000` *(يُنصح بتغييرها فوراً بعد الدخول)*.

### 📄 الترخيص والحقوق (License)
هذا المشروع محمي بموجب حقوق الملكية الفكرية. يُمنع إعادة توزيع الكود المصدري أو النسخ التنفيذية دون ترخيص رسمي من المطور.

</div>
