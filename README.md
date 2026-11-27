# Kisan Mitra — Phase 2

Kisan Mitra is a browser-based agriculture and farmer management demonstration application. Phase 2 converts the Phase 1 static interface into a JavaScript-powered application using HTML5, CSS3, JavaScript ES modules and LocalStorage.

## Run the application

This project has no build step, package installation or backend server. It uses browser ES modules and Web Crypto, so open it through a local static HTTP server rather than double-clicking an HTML file.

1. Extract the ZIP file.
2. Open the `KisanMitra` project folder in a terminal.
3. Run:

   ```bash
   python -m http.server 8000
   ```

4. Open `http://localhost:8000` in a modern browser.
5. Sign in using one of the demo accounts below, or register a new Farmer account.

A static server extension such as VS Code Live Server can also be used. No Node.js packages are required.

## Demo accounts

| Role | Email | Password |
|---|---|---|
| Admin | `admin@kisanmitra.demo` | `Admin@123` |
| Farmer | `farmer@kisanmitra.demo` | `Farmer@123` |

Farmer registration only creates a Farmer account. Admin access is restricted to the seeded demonstration administrator account; users cannot select Admin during public registration.

## Phase 2 modules

- **Authentication:** Farmer registration, login, logout, password hashing with Web Crypto PBKDF2, and role-aware navigation.
- **Farmer records:** Admin CRUD, duplicate-email checks, search, district/status filters, sorting and image previews. Farmers can view and update their own profile.
- **Crop library:** Admin CRUD and farmer browsing with search, category, season and status filters.
- **Equipment:** Admin CRUD, rental prices and availability status; farmer search and price filters.
- **Equipment rentals:** Date-based rental requests, inclusive duration and charge calculations, admin approval/rejection, active/returned status, and prevention of overlapping approved rental periods. Hourly equipment supports a selected number of operating hours per day.
- **Products and orders:** Admin product CRUD and stock management; farmer catalogue, category/price filters, cart quantity changes, checkout demonstration, order history and status management. Stock is deducted at checkout and restored when an order is cancelled.
- **Dynamic dashboards and reports:** Statistics and recent activity are derived from LocalStorage records; CSV report export is available.
- **Expense calculator:** Farmer expense CRUD, category/date filters, saved income estimate and profit/loss calculation.
- **Supporting features:** Light/dark mode, compressed image previews, responsive layouts, validation messages, confirmations and persistent browser data.

## Project structure

```text
KisanMitra/
├── index.html                  # Public entry page
├── pages/                      # Functional Phase 2 pages
├── js/
│   ├── config/                 # LocalStorage key names
│   ├── utils/                  # Storage, validation, helpers, image preview and guards
│   ├── modules/                # Authentication, seed data, CRUD, rental, cart, expenses and rendering
│   ├── main.js                 # Page event handling and initialization
│   └── theme.js                # Persistent theme management
└── agriculture-platform/
    ├── css/                    # Phase 1 styles + Phase 2 additions
    ├── images/                 # Existing Phase 1 illustrations
    └── assets/                 # Existing SVG icons
```

## LocalStorage keys

`agri_users`, `agri_session`, `agri_farmers`, `agri_crops`, `agri_equipment`, `agri_rentals`, `agri_products`, `agri_cart`, `agri_orders`, `agri_expenses`, `agri_theme` and `agri_activity`.

All structured records are serialized as JSON. Initial sample data is seeded automatically the first time the application runs in a browser profile. Data remains in that browser and origin after refresh and reopening.

## Important limitations

- This is a client-side academic/demo application. LocalStorage is not a secure database and data is not synchronized across browsers, devices or users.
- Authentication, page guards and role checks run in the browser and are not production-grade security. PBKDF2 hashing avoids storing raw passwords, but it does not make a browser-only authentication model secure.
- Clearing browser storage removes the application data. Export or separately back up any records that need to be retained.
- Product checkout is a demonstration only. No payment gateway, online payment, backend, email/SMS, remote API or cloud synchronization is included.
- LocalStorage has browser-specific size limits. Uploaded images are resized and compressed before saving; large sets of images may still fill storage.

## Phase 3 readiness

Business logic is separated into ES modules for storage, authentication, CRUD, rentals, cart/orders, expenses, rendering and theme state. This provides a starting point for migrating pages and reusable UI patterns to React in Phase 3.
