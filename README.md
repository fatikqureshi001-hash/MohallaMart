# MohallaMart – Frontend Website Prototype
**Buy Together. Save Smarter.**

A complete, multi-page, **frontend-only** prototype of a Pakistan-based neighbourhood grocery platform with two shopping modes:

* **Neighbourhood Group Buying** – join neighbours, choose your own quantity, unlock the group price when the target is reached.
* **Regular & Urgent Shopping** – buy individually at regular prices, with Standard / Express / Urgent delivery for express-eligible items.

Built with **HTML5, CSS3, Bootstrap 5 and vanilla JavaScript**. There is **no backend, no PHP, no MySQL and no API**. All data (users, products, groups, orders, cart, theme) is stored in the browser's **LocalStorage**. Everything is a frontend simulation.

---
## 1. How to open and test locally

**Internet is needed** the first time: Bootstrap, Bootstrap Icons and Chart.js load from the jsDelivr CDN, and the home-page hero photo loads from Unsplash (a dark gradient is shown if it cannot load).

| Option | Steps |
|---|---|
| **A. VS Code (recommended)** | Open the `MohallaMart` folder → install the *Live Server* extension → right-click `index.html` → *Open with Live Server*. |
| **B. Python** | In the folder run `python -m http.server 8000` and open `http://localhost:8000`. |
| **C. WAMP / XAMPP** | Copy the folder into `www` (or `htdocs`) and open `http://localhost/MohallaMart/`. |
| **D. Double-click** | Opening `index.html` directly works in Chrome / Edge. **Firefox** treats each local file as a separate origin, so the cart/login state may not carry between pages – use A, B or C instead. |

### Demo accounts (prototype testing only – NOT real authentication)
Shown on the Login page with one-click buttons.

| Role | Email | Password | Opens |
|---|---|---|---|
| Customer (Gulshan-e-Iqbal) | `customer@mohallamart.demo` | `Demo@123` | `customer/dashboard.html` |
| Admin | `admin@mohallamart.demo` | `Admin@123` | `admin/dashboard.html` |
| Supplier | `supplier@mohallamart.demo` | `Supplier@123` | `supplier/dashboard.html` |
| Delivery Rider | `rider@mohallamart.demo` | `Rider@123` | `delivery/dashboard.html` |

Other demo customers: `bilal@mohallamart.demo` (Johar Town), `sana@…` (G-11) – password `Demo@123`. You can also **Register** a new account.
**Reset everything:** Login page → *Reset demo data* (or Customer/Admin Settings).

---
## 2. Pages (78 HTML files)
**Public (21):** `index`, `group-deals`, `group-deal-details`, `shop`, `urgent-shopping`, `product-details`, `categories`, `search`, `how-it-works`, `about`, `contact`, `faq`, `blog`, `blog-details`, `login`, `register`, `forgot-password`, `cart`, `checkout`, `order-confirmation`, `order-tracking`
**Policies (4):** `policies/privacy-policy`, `terms`, `delivery-policy`, `refund-policy`
**SEO guides (6):** `guides/grocery-shopping-pakistan`, `wholesale-grocery-deals`, `neighborhood-group-buying`, `online-grocery-shopping`, `express-grocery-delivery`, `grocery-savings-tips`
**Customer (12):** `customer/` dashboard, profile (view + edit), orders, order-details, group-deals (joined / created), wishlist, addresses, notifications, coupons (+ rewards), savings, support, settings
**Admin (19):** `admin/` dashboard, products, add-product (also edit via `?id=`), categories, group-deals (+ participants), orders (+ order details dialog), customers, neighborhoods, suppliers, delivery (riders + assignments), coupons, reviews, faqs, blog, messages, analytics (sales/revenue, orders, delivery, group-buying tabs), notifications, settings (website, theme, SEO, profile)
**Supplier (9):** `supplier/` dashboard, products, add-product, stock, group-requests, wholesale-orders, earnings (sales reports), notifications, settings (profile)
**Delivery (8):** `delivery/` dashboard, assigned-orders, order-details, tracking, history (completed / failed), earnings, notifications, settings (profile)

Dashboard items from the brief that share a file (e.g. *Edit Profile*, *Group Participants*, *Order Details*, *Failed Deliveries*, *Revenue & Sales*) appear as tabs, dialogs or filters inside the page listed above.

---
## 3. What to try (quick test guide)
1. **Group buying:** Login as customer → *Group Deals* → *Join Group* → choose quantity → progress bar, count and "My Group Deals" update. Joining a group from another neighbourhood is blocked. *Start a Group* creates a group and a WhatsApp share link.
2. **Login-required checkout:** As a guest add items → Checkout (viewable) → *Place Order* → redirected to Login → after login you return to Checkout with the cart preserved.
3. **Urgent shopping:** *Urgent Shopping* → *Buy Now*. Urgent/Express delivery is selectable only when **every** cart item is express-eligible.
4. **Tracking:** after an order, *Track Order*. Use the clearly-labelled *Demo: advance status* button to move through the six steps (Cancelled / Refund states also supported).
5. **Admin:** change order status, assign riders, add/edit products, edit group-deal status (linked orders follow), block customers, manage FAQs/blog/coupons, view charts.
6. **Supplier:** accept/reject group requests (creates a wholesale order), update stock, add products (sent for admin approval).
7. **Rider:** mark orders Picked Up → Out for Delivery → Delivered, or Failed with a reason.
8. **Dark mode:** toggle in the header, footer and every dashboard; the choice is stored under `mohallamart-theme` and used on every page.

---
## 4. Branding and placeholders you should replace
* **Logo:** replace `assets/img/mohallamart-logo.png` (temporary placeholder).
* **Favicon:** replace `assets/img/mohallamart-favicon.png` (temporary placeholder).
* **Product images:** generated placeholder SVGs in `assets/img/products/` (one per product). Replace with real photos and update the `img` paths (Admin → Products, or `assets/js/demo-data.js`).
* **Contact details:** phone, email, address, hours are placeholders – edit in Admin → Settings → Website (saved in LocalStorage) and in the HTML footer/contact page for permanent values.
* **Social links:** footer icons use generic URLs (`facebook.com`, `instagram.com`, `tiktok.com`, `youtube.com`, `wa.me/923000000000`, `x.com`). Replace with your profile URLs (search for them in the HTML files).
* **Domain / SEO:** canonical, Open Graph and sitemap use the placeholder `https://www.example.com/`. Replace it with your real domain in all HTML files, `sitemap.xml` and `robots.txt`.
* **Policies, testimonials, blog authors/dates** are demo text and must be reviewed (policies need legal review).

---
## 5. Theme
Ogani-inspired grocery layout. Colours (CSS variables in `assets/css/style.css`): brand green `#7FAD39`, charcoal `#1C1C1C`, muted `#6F6F6F`, borders `#EBEBEB`. Dark mode uses green-tinted charcoal surfaces (`#151A15`, `#1D241D`) rather than plain black.

**Accessibility note on button colour:** white text on `#7FAD39` has only ~2.7 : 1 contrast. Primary buttons therefore keep the exact brand green but use **dark charcoal text** (≈ 6.4 : 1). Green *text* on white uses the darker `#4F7A1B` (≈ 5 : 1). Change `--brand-ink` / `--brand-text` in `style.css` if you prefer another combination.

---
## 6. Data, storage and security
* LocalStorage keys start with `mm_` (`mm_users`, `mm_products`, `mm_groups`, `mm_orders`, `mm_cart`, …); theme is `mohallamart-theme`. Login uses `sessionStorage`/`localStorage` (`mm_session`).
* **Authentication is a demo.** Passwords are stored in plain text in the browser. Never use real passwords or real personal data. Real security needs a server.
* Payments (Cash on Delivery, Easypaisa, JazzCash, Bank Transfer), delivery times, delivery charges, prices, reviews and all customers/orders are **simulated demo values**.
* Frontend role guards redirect wrong roles, but they can be bypassed by anyone with developer tools – a backend is required for real protection.

---
## 7. SEO
Semantic HTML, one `h1` per page, unique `<title>` and meta description on every page (78/78), canonical placeholders, Open Graph and Twitter Card tags, breadcrumbs + `BreadcrumbList` JSON-LD, `Organization`, `WebSite` + `SearchAction` (home), `FAQPage` (FAQ – generated from the same data as the visible accordion), dynamic `Product` (product page) and `Article` (blog/guides) JSON-LD. No ratings, reviews or addresses are published as structured data. `robots.txt` and `sitemap.xml` are placeholders. Private pages (cart, checkout, dashboards) are `noindex`.
Limitation: product, group-deal and blog-details pages are filled by JavaScript, so search engines see less content there than on the static pages.

---
## 8. Quality check performed
Automated checks in headless Chromium (real browser, local server):
* All **78 pages** load with **no JavaScript errors**; no horizontal overflow at 375 px (public and admin).
* **3,842** internal links/assets checked – **0 broken**; every page has a unique title.
* **80 interaction checks passed**, including: light/dark toggle and persistence after navigation and refresh, product search/filter/sort, cart add/quantity/coupon, login-required checkout with return and cart preserved, order creation and tracking, group join (progress updates, other-neighbourhood block), start group + WhatsApp link, urgent-delivery eligibility rule, registration validation, FAQ accordion, profile edit, role access control and logout, admin product/order/group/customer/blog/settings actions, supplier request/stock/product actions, rider pickup/delivery/failed flow, mobile hamburger and dashboard sidebar.
Not verified automatically: how the Chart.js charts *look* (the test environment had no internet, so charts were checked only for creation), real Bootstrap Icons rendering, and testing on real phones/other browsers.

---
## 9. Folder structure
```
MohallaMart/
├── index.html … (public pages)        ├── customer/ admin/ supplier/ delivery/ (dashboards)
├── policies/  guides/                 ├── robots.txt  sitemap.xml  README.md
└── assets/
    ├── css/  style.css  dashboard.css  responsive.css
    ├── js/   theme.js app.js auth.js cart.js products.js group-buying.js checkout.js seo.js
    │         dashboard.js (customer) admin.js supplier.js delivery.js demo-data.js
    ├── data/ demo-data.js (copy of the seed data)
    └── img/  mohallamart-logo.png  mohallamart-favicon.png  products/*.svg
```
Script order on every page: Bootstrap → `demo-data.js` → `app.js` (core) → feature scripts → role script.
