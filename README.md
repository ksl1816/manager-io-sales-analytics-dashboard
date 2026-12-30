# 📊 Manager.io — Sales Analytics Dashboard

> A free, self-contained extension for [Manager.io](https://www.manager.io) that turns your sales invoice data into a fully interactive daily analytics dashboard — no backend, no setup, just install and use.

![Manager.io Extension](https://img.shields.io/badge/Manager.io-Extension-blue?style=flat-square)
![License](https://img.shields.io/badge/License-Free-green?style=flat-square)
![Currency](https://img.shields.io/badge/Currency-Auto--detected-orange?style=flat-square)
![No Dependencies](https://img.shields.io/badge/Dependencies-Chart.js%20only-lightgrey?style=flat-square)

---

## ✨ Features

- **Day-by-day sales breakdown** — see exactly how much was sold on every single day of any month
- **Multi-month comparison** — overlay and compare any two or more months side-by-side, day by day
- **KPI summary cards** — grand total, average per month, average per day, best month, and active days at a glance
- **Interactive charts** — line charts per month and an overlay comparison chart powered by Chart.js
- **Smart insights** — automatically generated analysis including trend detection (upward / declining / volatile), best and worst months, and consistently strong or weak days across months
- **Flexible filters** — filter by year, individual months, or a custom date range
- **Auto currency conversion into base currency** — converts foreign-currency invoice line totals into base currency using invoice exchange rates when available
- **Table / Chart / Both toggle** — switch views per month without losing your place
- **Best and worst day highlighting** — 🏆 best day and ⚠ worst day are visually marked in every monthly table
- **Fully paginated data fetch** — loads every invoice across all API pages; never misses a record

---

## 📌 Maintenance Notice

This extension is in **maintenance mode**. Bug fixes and critical improvements will be applied as needed, but no new features are planned.

---

## 🖼️ Screenshots

> <img width="1482" height="576" alt="image" src="https://github.com/user-attachments/assets/67bc00b1-131f-472a-b63d-edd0486183d3" />

> <img width="1477" height="657" alt="image" src="https://github.com/user-attachments/assets/e38430f0-47ee-474b-b896-5d4c22a6433e" />

> <img width="1483" height="668" alt="image" src="https://github.com/user-attachments/assets/dac5a436-b4a2-4094-b0f9-887b6dda99b9" />

><img width="1463" height="468" alt="image" src="https://github.com/user-attachments/assets/7733e4d1-3724-4ff9-874f-2e2eab56118b" />

---

## 🚀 Installation

### Option 1 — Install directly from GitHub Pages

1. Enable GitHub Pages on this repo *(Settings → Pages → Deploy from main branch)*
2. Your extension URL will be:
   ```
   https://ksl1816.github.io/manager-io-sales-analytics-dashboard/
   ```
3. In Manager.io go to **Settings → Extensions → Add Custom Extension**
4. Paste the URL above and save

### Option 2 — Download and host yourself

1. Download `index.html` from this repository
2. Host it on any static hosting service:
   - **GitHub Pages** — upload to any public repo and enable Pages
   - **Netlify** — drag and drop the file at [netlify.com](https://netlify.com)
   - **Vercel** — drag and drop at [vercel.com](https://vercel.com)
3. Copy the public URL and add it as a custom extension in Manager.io

---

## 🧭 How to Use

Once installed inside Manager.io:

1. Click **⬇ Load All Records** — the extension fetches all your sales invoice data automatically across all pages
2. Use the **filter panel** to select a year, specific months, or a custom date range
3. Click **Apply Filters** to refresh the dashboard
4. Switch between **Table**, **Chart**, and **Both** views for each month
5. Scroll down to see the **Month-to-Month Comparison** (appears when 2+ months are loaded) and the **Insights & Analysis** section

---

## ⚙️ Technical Details

| Property | Detail |
|---|---|
| File type | Single self-contained `.html` file |
| External library | [Chart.js 4.4.1](https://www.chartjs.org/) via CDN |
| API used | `GET /api4/sales-invoice-batch` (the extension pages the Manager.io batch endpoint to fetch all sales invoices)
| Pagination | Full — loops all pages via `next_page_token` |
| Currency | Auto-detected and converted from invoice data. The extension computes invoice line totals in base currency using per-invoice exchange values (fields used include `exchangeRate` and `exchangeRateTradingDifference`)
| Framework | Vanilla HTML / CSS / JavaScript — no build step required |
| Manager.io communication | `postMessage` API (standard extension protocol) |

---

## 🌍 Currency Support

This extension **does not hardcode any currency**. On load, it reads the currency code directly from your Manager.io invoice data when present and converts foreign-currency invoice line totals into your base currency automatically. If an invoice doesn't carry a usable exchange rate, it falls back to line totals as-recorded.

Only invoices of customers that have a foreign currency are converted. Invoices of base-currency customers are never converted, even if an old exchange rate is still saved on them.

---

## 📝 Changelog

### v2.7.1 — 2026-12-30 (README and version number only)
- **Added:** the KSL Solutions website, kslsolutions.net, under Author.
- **Fixed:** the Disclaimer section was missing its heading.
- **Version:** the version shown in the extension is now v2.7.1. Nothing else changed in the extension.

### v2.7 — 2026-12-15 (design only)
- **New look for the opening page:** when the link is opened outside Manager.io (in a normal browser tab), the install steps now use the KSL Solutions standard design. The steps, the Copy Link button and the WhatsApp help are the same. Nothing changes inside Manager.io.
- **Website link updated:** the "Visit Our Website" button now points to kslsolutions.net.

### v2.6 — 2026-12-14 (link only)
- **New:** the opening page (shown when the link is opened outside the program) now links to kslsolutions.net. Nothing else changed.

### v2.5 — 2026-12-01 (optional setting, nothing changes by default)
- **New, optional:** a third Totals option, **Incl. tax**. It shows every line with tax included — tax is added to lines entered as tax-exclusive, using each line's own tax code. **Gross stays the default and is unchanged.**

### v2.4 — 2026-12-01 (bug fix, Net (P&L) only)
- **Fixed:** in Net (P&L) mode, tax is now also removed from cash receipts. Manager treats receipt amounts as tax-inclusive unless "amounts are tax exclusive" is ticked; the dashboard now does the same. Gross is unchanged.

### v2.3 — 2026-12-01 (bug fixes)
- **Fixed (Itemised Analysis):** invoice lines with a price but an empty quantity were counted as 0. They now count as 1 unit, the same as Manager and the Overview total. Itemised totals may rise to match.
- **Fixed (Net (P&L) only):** only one top-level P&L group is now treated as income (the first one named like Income / Revenue / Sales), so a separate group such as "Other income" is no longer added. Gross is unchanged.

### v2.2 — 2026-12-01 (optional setting, nothing changes by default)
- **New, optional:** a **Totals: Gross | Net (P&L)** switch in the top bar. **Gross is the default and works exactly as before.**
- **Net (P&L)** matches Manager's Profit & Loss statement: only lines posted to income accounts are counted (client funds, recharged fees and expense lines are left out) and tax is removed from tax-inclusive lines using each line's own tax code.
- Income accounts are found automatically: top-level P&L groups named like Income / Revenue / Sales (otherwise the first top-level group).
- Your choice is remembered in your browser. If tax codes or P&L groups cannot be loaded, the switch is simply hidden.

### v2.1 — 2026-12-01 (bug fixes)
These fixes bring the dashboard totals closer to Manager's own sales figures. **Your totals may change after updating** — this is expected.

- **Fixed:** invoices of base-currency customers were multiplied by a leftover exchange rate saved on the invoice, which could inflate totals many times over. Now only foreign-currency customers' invoices are converted.
- **Fixed:** credit notes are now subtracted from sales (as in Manager's reports). They reduce revenue but are not counted as invoices.
- **Fixed:** invoice line discount % and lines with an amount but no unit price are now included in invoice totals (receipts already handled these).

No other behaviour, layout or filter has changed.

---

## ⚠️ Disclaimer

This extension is an independent, community-built tool and is **not officially affiliated with or endorsed by Manager.io**. It is provided free of charge, as-is. Always verify financial figures against your Manager.io instance before relying on any output or reporting.

This extension only **reads** data — it makes no write, edit, or delete calls to the Manager.io API.

---

## 🛠️ Built With

This extension was built using the **[Manager.io Developer Toolkit](https://github.com/ksl1816/manager-developer-toolkit-extenstion)** — and AI tools a companion extension that lets you explore any Manager.io endpoint, design schemas, and prompt-engineer ready-to-use extensions.

---

## 📄 License

Free to use, modify, and share. Attribution appreciated but not required.

---

## 👤 Author

**ksl1816** — [github.com/ksl1816](https://github.com/ksl1816)

**Website:** [kslsolutions.net](https://kslsolutions.net/) — KSL Solutions, custom Manager.io extensions and support

*Contributions, bug reports, and feature suggestions are welcome — open an issue or pull request.*
