<div align="center" id="top">

# 🛒 SmartMarket POS — v1.3
### Enterprise Supermarket Point of Sale & Accounting System
#### نظام إدارة السوبرماركت ونقاط البيع والمحاسبة المتكامل

[![.NET](https://img.shields.io/badge/.NET-8.0%20Windows-512BD4?style=for-the-badge&logo=dotnet)](https://dotnet.microsoft.com/)
[![SQL Server](https://img.shields.io/badge/SQL%20Server-Express%20%7C%20Enterprise-CC2927?style=for-the-badge&logo=microsoftsqlserver)](https://www.microsoft.com/sql-server)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-0078D6?style=for-the-badge&logo=windows)](https://www.microsoft.com/windows)
[![Security](https://img.shields.io/badge/Security-RSA--2048%20%7C%20DPAPI%20%7C%20PBKDF2-10B981?style=for-the-badge)]()

<br/>

### 🧭 Quick Navigation • التنقل السريع
[**⚖️ Judges & Evaluators (EN)**](#-judges--evaluators-documentation-en) &nbsp;|&nbsp;
[**⚖️ لجنة التحكيم والمقيّمون (AR)**](#-توثيق-لجنة-التحكيم-والمقيمين-ar) &nbsp;|&nbsp;
[**🏪 Shop Owners Guide (EN)**](#-shop-owners--store-managers-guide-en) &nbsp;|&nbsp;
[**🏪 دليل أصحاب المحلات (AR)**](#-دليل-أصحاب-المحلات-والمستخدمين-ar)

</div>

---

<a id="judges--evaluators-documentation-en"></a>
## ⚖️ Judges & Evaluators Documentation (EN)

### 📋 Architectural Overview
**SmartMarket POS — v1.3** is a production-grade desktop Point of Sale (POS) and double-entry accounting system engineered with **C# (.NET 8 Windows Forms)** and **Microsoft SQL Server**. Designed to scale beyond **10 million records**, it integrates retail checkout speed, accounting integrity, hardware peripherals, **Google Gemini AI** automation, **Telegram Bot** reporting, and an embedded **LAN Web POS** server.

### ⚡ 2-Minute Evaluation Guide (Zero-Friction Setup)
1. **Launch & Auto-Provisioning:** Run `Supermarket_System.exe`. The startup engine (`DatabaseConfig.TryEnsureStartupConnection`) automatically detects local SQL Server (`localhost`, `.\SQLEXPRESS`, or `(localdb)\MSSQLLocalDB`) and provisions `SupermarketDB` with all tables and indexes from `Database_Setup.sql`—no manual `.env` setup required.
2. **Default Evaluator Credentials:**
   * **Username:** `admin`
   * **Password:** `0000`
3. **Optional API Keys (In-App UI):**
   * **Gemini AI & Admin Protection:** Open **Smart Assistant (Gemini AI) → ⚙️ Settings** to configure `GEMINI_API_KEY`, `HF_API_KEY`, `SUPERMARKET_DB_CONNECTION`, and `SUPERMARKET_ADMIN_KEY` (automatically encrypted locally via **Windows DPAPI**).
   * **Telegram Alerts:** Open **Advanced Management → Balances, Archiving, Telegram & Currencies** to configure `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID`.

### 🏗️ Software Architecture & Engineering Highlights
* **Modular Separation of Concerns:**
  * `BaseSmartLogForm.cs`: Unified base class for all 8 audit/log modules (`DoubleBuffered`, DPI scaling, centralized error logging).
  * `ThermalReceiptPaginator.cs` & `Form1.Printing.cs`: Dynamic pagination engine splitting long 80mm/58mm thermal receipts cleanly across `e.HasMorePages`.
  * `EnterpriseFeaturesService.cs`: Handles Weighted Average Cost (WAC), FEFO batch deduction, fiscal year archiving, and Islamic Zakat (2.5%) valuation.
  * `DatabaseConfig.cs` & `LicenseManager.cs`: Asymmetric **RSA-2048** hardware-locked licensing with anti-clock-tampering protection, **Windows DPAPI** secret/backup encryption, and `PBKDF2-HMACSHA256` (100,000 iterations) password hashing.
  * `AppLogger.cs`: Thread-safe structured logger with log rotation and automatic sensitive-data sanitization.
* **High-Concurrency & SARGable Queries:** Uses `async/await` with `CancellationTokenSource` to eliminate UI thread blocking, prefix-indexed (`SARGable`) directory searches, and `UPDLOCK/ROWLOCK` SQL transactions to prevent negative stock.

### 🛠️ Reproducible Build from Source
1. **Requirements:** Windows 10/11 (64-bit), [.NET 8.0 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/8.0), Visual Studio 2022, and SQL Server.
2. **Build (`Debug` or `Release`):**
   ```bash
   git clone https://github.com/YOUR_USERNAME/SmartMarket-POS-v1.3.git
   cd SmartMarket-POS-v1.3
   ```
   Open `Supermarket_System.sln` in Visual Studio 2022 and press `Ctrl+Shift+B`.
3. **Optional Release Obfuscation (`ConfuserEx`):**
   * Place `Confuser.CLI.exe` (and its `.dll` dependencies) inside `Tools\ConfuserEx\`.
   * Building in **`Release`** mode automatically generates the protected binary inside:
     ```text
     bin\Release
et8.0-windows10.0.19041.0\Protected     ```
   * *Note:* If `Confuser.CLI.exe` is not present, the MSBuild pipeline gracefully skips obfuscation with a non-blocking warning so evaluators can always compile cleanly.

<div align="right"><a href="#top">⬆️ Back to Top</a></div>

---

<div dir="rtl" lang="ar">

<a id="توثيق-لجنة-التحكيم-والمقيمين-ar"></a>
## ⚖️ توثيق لجنة التحكيم والمقيّمين (AR)

### 📋 نظرة هندسية عامة
**SmartMarket POS — v1.3** هو نظام سطح مكتب احترافي متكامل لإدارة نقاط البيع والمحاسبة والمخزون، مطوّر بتقنية **C# (.NET 8 Windows Forms)** وقاعدة بيانات **Microsoft SQL Server**. صُمم النظام ليتحمل أكثر من **10 ملايين سجل** بكفاءة عالية، جامعاً بين سرعة الكاشير، الدقة المحاسبية، تكامل الأجهزة الطرفية، أتمتة **Google Gemini AI**، تقارير **Telegram Bot**، وخادم **LAN Web POS** مدمج للهواتف.

### ⚡ دليل التقييم السريع في دقيقتين (تشغيل فوري دون تعقيد)
1. **التشغيل والتهيئة التلقائية:** شغّل ملف `Supermarket_System.exe` مباشرة؛ سيقوم محرك الإقلاع (`DatabaseConfig.TryEnsureStartupConnection`) باكتشاف خادم SQL Server المحلي تلقائياً وإنشاء قاعدة البيانات `SupermarketDB` بكافة جداولها وفهارسها من `Database_Setup.sql` دون الحاجة لإنشاء ملف `.env` يدوياً.
2. **بيانات الدخول الافتراضية للمقيّمين:**
   * **اسم المستخدم:** `admin`
   * **كلمة المرور:** `0000`
3. **تهيئة المفاتيح الاختيارية من داخل الواجهة:**
   * **الذكاء الاصطناعي وحماية الإدارة:** افتح **المساعد الذكي (Gemini AI) ← ⚙️ الإعدادات** لضبط `GEMINI_API_KEY`، `HF_API_KEY`، `SUPERMARKET_DB_CONNECTION`، و`SUPERMARKET_ADMIN_KEY` (تُشفّر محلياً تلقائياً عبر **Windows DPAPI**).
   * **تنبيهات تيليغرام:** افتح **الإدارة المتقدمة ← الأرصدة والأرشفة وتيليغرام والعملات** لضبط `TELEGRAM_BOT_TOKEN` و`TELEGRAM_CHAT_ID`.

### 🏗️ المعمارية البرمجية ونقاط القوة الهندسية
* **فصل المسؤوليات والنمطية (`Separation of Concerns`):**
  * `BaseSmartLogForm.cs`: كلاس أب موحّد لشاشات السجلات الثماني (`DoubleBuffered`، تحجيم DPI، وتسجيل مركزي للأخطاء).
  * `ThermalReceiptPaginator.cs` و`Form1.Printing.cs`: محرك تقسيم صفحات الطباعة الحرارية 80mm/58mm تلقائياً للكشوفات الطويلة عبر `e.HasMorePages`.
  * `EnterpriseFeaturesService.cs`: إدارة متوسط التكلفة المرجح (WAC)، خصم الدفعات حسب الصلاحية (FEFO)، إقفال وأرشفة السنوات المالية، وحاسبة الزكاة الشرعية (2.5%).
  * `DatabaseConfig.cs` و`LicenseManager.cs`: ترخيص غير متماثل **RSA-2048** مرتبط ببصمة الجهاز مع حماية ضد التلاعب بالتاريخ، تشفير الأسرار والنسخ الاحتياطية عبر **Windows DPAPI**، وتجزئة كلمات المرور بـ `PBKDF2-HMACSHA256` (100,000 دورة).
  * `AppLogger.cs`: نظام تسجيل منظم متعدد الخيوط مع تدوير الملفات وتنقية البيانات الحساسة تلقائياً.
* **الأداء العالي ومنع التضارب:** اعتماد `async/await` مع `CancellationTokenSource` لمنع تجمّد الواجهة، استعلامات بحث صديقة للفهارس (`SARGable`)، وأقفال معاملات SQL (`UPDLOCK/ROWLOCK`) لمنع البيع بالسالب.

### 🛠️ البناء من الكود المصدري (`Reproducible Build`)
1. **المتطلبات:** نظام Windows 10/11 (64-bit)، حزمة [.NET 8.0 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/8.0)، برنامج Visual Studio 2022، وخادم SQL Server.
2. **خطوات البناء:**
   ```bash
   git clone https://github.com/YOUR_USERNAME/SmartMarket-POS-v1.3.git
   cd SmartMarket-POS-v1.3
   ```
   افتح الحل `Supermarket_System.sln` في Visual Studio 2022 واضغط `Ctrl+Shift+B`.
3. **التشفير الاختياري للإنتاج (`ConfuserEx`):**
   * ضع `Confuser.CLI.exe` وملفات `.dll` المرافقة له داخل المجلد `Tools\ConfuserEx\`.
   * عند البناء بوضع **`Release`**، يُنتج النظام النسخة المحمية تلقائياً في المسار:
     ```text
     bin\Release
et8.0-windows10.0.19041.0\Protected     ```
   * *ملاحظة:* في حال عدم وجود `Confuser.CLI.exe`، يتجاوز البناء خطوة التشفير بسلاسة مع تنبيه بسيط لضمان نجاح البناء دائماً لدى لجنة التحكيم.

<div align="left"><a href="#top">⬆️ العودة للأعلى</a></div>

</div>

---

<a id="shop-owners--store-managers-guide-en"></a>
## 🏪 Shop Owners & Store Managers Guide (EN)

### 🌟 Why SmartMarket POS — v1.3 for Your Store?
**SmartMarket POS — v1.3** is built to run your supermarket or retail store smoothly, prevent cashier mistakes, and keep full control over cash, inventory, and profits—even without an internet connection.

### ✨ Key Everyday Features
* **🛒 Fast Checkout & Flexible Payments:** Supports Cash, Customer Credit (Debt), and Split Payments (Cash + CIB / Edahabia Card + Credit) on a single receipt, plus multi-unit barcodes (Piece, Pack, Carton) and electronic scale labels.
* **🛡️ Mistake-Proof Accounting:**
  * **Root-Level Undo:** Authorized managers can reverse an erroneous invoice, expense, or stock movement cleanly, restoring stock and cash balances automatically.
  * **Cash Drawer Counter:** Count banknotes and coins at shift closing with automatic shortage/surplus tracking.
* **📦 Smart Expiry & Stock Control (FEFO):** Automatically deducts items closest to expiration first and alerts you 30 days before expiry.
* **🤖 AI Invoice Reader & Voice Assistant:** Snap a photo of a supplier's paper invoice to import items and costs automatically using **Gemini AI**, or record transactions by voice.
* **📱 Mobile POS & Stocktaking via Wi-Fi:** Connect staff smartphones over your store's local Wi-Fi to scan barcodes, check prices, or perform stocktakes without internet.
* **📲 Daily Telegram Reports on Your Phone:** Receive end-of-day sales summaries, low-stock warnings, below-cost sale alerts, and encrypted backups directly on Telegram.
* **🕌 Automatic Zakat Calculator:** Calculates annual Zakat (2.5%) on cash, inventory value, and customer receivables minus supplier debts.

### 🚀 Easy First-Time Setup for Store Owners
1. **Start the Program:** Double-click `Supermarket_System.exe`. The database sets itself up automatically on the first run.
2. **Sign In:**
   * **Username:** `admin`
   * **Password:** `0000` *(Go to **Users & Permissions** right away to set your own private password).*
3. **Set Up Your Security & Smart Features (Optional):**
   * **Manager Reset Key & AI:** Open **Smart Assistant (Gemini AI) → ⚙️ Settings** to set your private **Manager Key (`SUPERMARKET_ADMIN_KEY`)** for protecting system resets, and paste your `GEMINI_API_KEY` if you want AI invoice scanning.
   * **Telegram Phone Alerts:** Open **Advanced Management → Balances, Archiving, Telegram & Currencies** and enter your `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID`.

<div align="right"><a href="#top">⬆️ Back to Top</a></div>

---

<div dir="rtl" lang="ar">

<a id="دليل-أصحاب-المحلات-والمستخدمين-ar"></a>
## 🏪 دليل أصحاب المحلات والمستخدمين (AR)

### 🌟 لماذا تختار SmartMarket POS — v1.3 لإدارة محلك؟
تم تصميم **SmartMarket POS — v1.3** ليجعل البيع اليومي سريعاً وسهلاً للكاشير، ويمنحك كصاحب محل رقابة كاملة على الصندوق، الديون، المخزون، والأرباح الصافية بدقة عالية ودون الحاجة للإنترنت.

### ✨ أبرز المزايا العملية لمحلك
* **🛒 بيع سريع وطرق دفع متنوعة:** يدعم البيع النقدي، الآجل (الديون)، والدفع المختلط (نقدي + بطاقة CIB / الذهبية + دين في فاتورة واحدة)، مع دعم باركود الحبة والحزمة والكرتون وملصقات الميزان الإلكتروني.
* **🛡️ حماية كاملة من أخطاء الإدخال:**
  * **التراجع من الجذور:** إمكانية إلغاء أي فاتورة أو مصروف خاطئ بصلاحية المدير لإعادة الكميات للمخزون وأرصدة الصندوق والزبائن بدقة.
  * **جرد الصندوق بالفئات النقدية:** عدّ الأوراق النقدية (2000، 1000، 500 دج...) عند إغلاق الوردية وكشف أي عجز أو فائض فوراً.
* **📦 مراقبة الصلاحية والمخزون (FEFO):** يبيع البضاعة الأقرب لانتهاء الصلاحية أولاً وينبّهك قبل انتهاء صلاحية السلع بـ 30 يوماً لتفادي الخسائر.
* **🤖 قراءة فواتير الموردين بالذكاء الاصطناعي:** صوّر فاتورة المورد الورقية ليقوم المساعد الذكي (**Gemini AI**) باستخراج الأصناف والأسعار وإدخالها للمخزون تلقائياً.
* **📱 البيع والجرد بالهاتف داخل المحل (Wi-Fi):** يتيح لعمالك استخدام هواتفهم عبر شبكة الواي فاي المحلية للمحل للجرد السريع أو البيع دون استهلاك الإنترنت.
* **📲 تقارير يومية على هاتفك عبر تيليغرام:** يصلك ملخص المبيعات اليومي، تنبيهات نفاد المخزون، تحذيرات البيع بأقل من سعر الشراء، ونسخة احتياطية مشفرة إلى حسابك في تيليغرام.
* **🕌 حاسبة الزكاة الشرعية:** تحسب زكاة أموال وبضائع المحل (2.5%) تلقائياً بدقة وسهولة.

### 🚀 خطوات التشغيل السريع لأصحاب المحلات
1. **تشغيل البرنامج:** افتح `Supermarket_System.exe`؛ سيقوم البرنامج بتجهيز قاعدة البيانات تلقائياً في أول تشغيل دون أي إعدادات معقدة.
2. **تسجيل الدخول الأول:**
   * **اسم المستخدم:** `admin`
   * **كلمة المرور:** `0000` *(يُنصح بتغييرها فوراً من شاشة **إدارة المستخدمين** لحماية حسابك).*
3. **تفعيل الحماية والميزات الذكية (اختياري):**
   * **كلمة مرور تصفير النظام والذكاء الاصطناعي:** افتح **المساعد الذكي (Gemini AI) ← ⚙️ الإعدادات** لتعيين **مفتاح المدير المخصص (`SUPERMARKET_ADMIN_KEY`)** لحماية تصفير النظام، وإدخال مفتاح `GEMINI_API_KEY` لتفعيل قراءة الفواتير بالذكاء الاصطناعي.
   * **تقارير تيليغرام على هاتفك:** افتح **الإدارة المتقدمة ← الأرصدة والأرشفة وتيليغرام والعملات** وأدخل `TELEGRAM_BOT_TOKEN` و`TELEGRAM_CHAT_ID`.

### 📄 الترخيص والحقوق (License)
هذا النظام محمي بموجب حقوق الملكية الفكرية. يُمنع إعادة توزيع الكود المصدري أو النسخ التنفيذية دون ترخيص رسمي من المطوّر.

<div align="left"><a href="#top">⬆️ العودة للأعلى</a></div>

</div>

