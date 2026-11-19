🇬🇧 English · [🇭🇺 Magyar](README.hu.md)

# SM home dekor Planner

> An installable, offline-first order log and bookkeeping helper for a small craft business: orders, expenses, profit and tax-office income statements in one phone-friendly app.

![Demo](docs/demo.gif)

![License: MIT](https://img.shields.io/badge/license-MIT-b86f76) ![Last commit](https://img.shields.io/github/last-commit/strattila90-hue/sm-home-app) ![Repo size](https://img.shields.io/github/repo-size/strattila90-hue/sm-home-app) ![PWA](https://img.shields.io/badge/PWA-installable-5a0fc8) ![No build step](https://img.shields.io/badge/build-none-brightgreen)

SM home dekor Planner was built for a macramé workshop, but nothing in it is specific to macramé. It is a plain static web app (a PWA) that you can host anywhere. The UI is in Hungarian, and the tax statement follows the Hungarian NAV format.

## Features

- **Order log** with a calendar view (by order date or by deadline). Each order can hold several items, each with its own type, quantity, unit price, material cost and working time. Orders are colour-coded: done and paid, in progress, unpaid, overdue.
- **Profit at a glance:** monthly and yearly revenue, material cost, other expenses and net profit, with an optional monthly revenue target.
- **Expenses** with categories and recurring fixed costs.
- **Tax-office income statement (NAV):** built from completed orders by payment date, with invoice number and payment method. It warns about missing invoice numbers, supports a print / save-as-PDF view and a CSV export for your accountant. Handles VAT-exempt and VAT-registered setups.
- **Photo inventory:** shelf and grid views, colour detection from the photo (56 cord colours in 15 groups), product-type suggestions, and similarity matching against products you added earlier. An optional on-device CLIP model can recognise the product type (one-off download of about 150 MB).
- **Business profile and document store** for the papers you need at hand.
- **Offline-first:** changes are saved on the device and sync automatically when the connection is back. Photos taken offline are uploaded later.
- **Cloud sync (optional):** Supabase with e-mail and password login and row-level security, so every account sees only its own data.
- **Local mode:** leave `config.js` empty and the app runs entirely on the device with no account and no network.
- Backup and restore as JSON, tablet layout with a side menu.

## Screenshots

The screenshots show invented sample data in local mode.

| Home | Calendar | Expenses | NAV statement |
|---|---|---|---|
| ![Home](docs/screenshot-home.png) | ![Calendar](docs/screenshot-calendar.png) | ![Expenses](docs/screenshot-expenses.png) | ![NAV statement](docs/screenshot-nav.png) |

## Run it locally

There is no build step and no package manager.

```bash
git clone https://github.com/strattila90-hue/sm-home-app.git
cd sm-home-app
```

1. Open `config.js` and set both `supabaseUrl` and `supabaseAnonKey` to empty strings (`""`). The app then runs in local mode and stores everything in your browser.
2. Serve the folder over HTTP (the service worker does not work from `file://`):

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

To use cloud sync instead, create a free Supabase project, run `schema.sql` in its SQL editor, and put your own project URL and anon (publishable) key into `config.js`. Never put a `service_role` key in the app. The full step-by-step setup (Supabase, Vercel, install on a phone) is in the [Hungarian README](README.hu.md).

## Tech

- Vanilla JavaScript, HTML and CSS: `index.html`, `app.js`, `sw.js`. No framework, no bundler.
- Progressive Web App: web manifest and a service worker for offline use.
- [Supabase](https://supabase.com) (Postgres, auth, storage) for the optional cloud sync; the schema is in `schema.sql`.
- Photo processing runs in a Web Worker; colour clustering in Lab colour space.
- Deployed as a static site on Vercel (`vercel.json`).

## Contributing

Contributions are welcome, see [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE)

---

⭐ If you like it, please give it a star — it really helps!
