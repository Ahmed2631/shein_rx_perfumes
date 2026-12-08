# SHEIN RX Perfumes — Storefront & Operations Manager Dashboard

A bilingual (**Arabic RTL / English LTR**) luxury perfume e-commerce storefront and private **Operations Manager Admin Dashboard** built for **SHEIN RX** (*Your Daily Dose of Style*), styled in the brand's rose-gold, deep mauve (`#995663`), blush (`#D8A0A9`), and espresso (`#2A1419`) palette.

---

## Admin Access Credentials

Use these credentials to sign in to the private **Operations Manager Dashboard**:

- **Admin Email:** `MaiEsraa@SHEINRX.com`
- **Admin Password:** `Ahmed_Moustafa_99$$`

> **Security Note:** Customer records, order phone numbers, and wholesale cost/profit margins are hidden from the public storefront and accessible only after signing in with the admin credentials above.

---

## How to Use

### 1. Running the Website
`index.html` is a 100% self-contained single-file web application (all brand logos, product photography, styling, and application state are bundled inside).

- **Local Preview:** Double-click `index.html` to open it directly in any modern browser (Chrome, Edge, Safari, Firefox).
- **Web Hosting / GitHub Pages / Hostinger:** Upload `index.html` (and `README.md`) to your web root or repository and enable static hosting.

---

### 2. Customer Storefront Guide
- **Language & Theme:**
  - Click **AR / EN** in the header (or the floating **English / العربية** pill at the bottom-left) to switch between Arabic (RTL) and English (LTR).
  - Click the **crescent icon** in the header to toggle between Light and Dark mode.
- **Navigation & Submenu Drawer:**
  - Click **القائمة / Menu** on the right side of the header to open the slide-out submenu drawer (`الرئيسية`, `الأكثر مبيعا`, `عطور رجالية` with `صيفي/شتوي`, `عطور نسائية` with `صيفي/شتوي`, `عطور للجنسين` with `صيفي/شتوي`, `كل العطور`, `العروض`, and `آراء العملاء`).
- **Browsing, Filtering & Sizing:**
  - Click **تصفية وترتيب / Filter & Sort** to sort by featured, best-selling, alphabetical, or price, and filter by availability, season (`صيفي` / `شتوي`), or EGP price range.
  - Select bottle sizes (`30 ملي`, `50 ملي`, `100 ملي`) directly on each product card to see live EGP pricing.
  - Click **🧪 اعرف عطرك المناسب** for interactive scent recommendations, or click any product image/title for the **Quick View** modal.
- **Placing an Order Request (Phone Confirmation):**
  - Add items to your cart (`أضف للسلة`) or click **اطلب الآن / Order Now**.
  - Watch the top **Free Shipping Progress Bar** update toward the `1,900 EGP` threshold.
  - Apply promo codes `STAY100` (`100 EGP` off) or `SHEINRX20` (`20%` off) in the cart drawer.
  - Fill in your **Name**, **Mobile Number**, **Governorate**, and **Delivery Address** to submit an **Order Request**. No online payment is collected; the SHEIN RX operations team calls the customer's mobile number to confirm the order and delivery.
- **Customer Accounts:**
  - Regular customers can click **Sign in/up** in the header, switch to the **Sign Up** tab, and create a customer account to auto-fill their name and phone number at checkout.

---

### 3. Operations Manager & Admin Dashboard Guide
1. Click **Sign in/up** in the header (or inside the slide-out drawer) and sign in with `MaiEsraa@SHEINRX.com` and `Ahmed_Moustafa_99$$`.
2. Once signed in, you are routed to the **Operations Manager Dashboard** with four management tabs:
   - **📦 إدارة الطلبات والعمليات (Orders):**
     - View real-time KPIs: Total Sales Revenue (EGP), Wholesale COGS (EGP), Net Profit & Margin %, Pending Orders, and Low-Stock Alerts.
     - Filter/search orders by ID, customer name, mobile number, governorate, or status (`Pending`, `Processing`, `Shipped`, `Delivered`, `Cancelled`).
     - Update order statuses, assign couriers (`Bosta Express`, `Aramex`, `Mylerz`, `مندوب خاص المنصورة`), click **اتصال لتأكيد الطلب 📲** to follow up by phone, or open **الفاتورة والبوليصة** for a printable shipping waybill and per-order profit breakdown.
   - **🧴 الأصناف وأسعار البيع والجملة (Items):**
     - Add, edit, or delete perfumes with Arabic/English names, descriptions, olfactory notes, category, season, collection, stock count, **Wholesale Price (EGP)**, **Sale Price (EGP)**, and **Regular Price (EGP)** with live profit-margin calculation.
     - **Custom Product Image Upload (< 15 MB):** Upload a custom JPG, PNG, or WebP bottle image directly from your device (strictly validated to be under **15 MB**, with live preview, automatic optimization, and a one-click button to clear or revert to a preset bottle).
   - **🗂️ الأقسام والقائمة الفرعية (Categories & Submenu):**
     - Edit existing categories or add new ones with custom sub-items; changes immediately update the storefront's slide-out submenu drawer.
   - **⚡ إعدادات المتجر والشحن والخصم (Settings):**
     - Update the brand name, tagline, **Free Shipping Threshold (`1,900 EGP`)**, standard shipping fee (`75 EGP`), active promo code (`STAY100`), wholesale minimum bottle count, WhatsApp hotline, and hero title.
3. Click **🔒 تسجيل الخروج (Sign Out)** in the admin header to lock the dashboard and return to the public storefront.
