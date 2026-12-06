# AgriFlow BMS 🌾

**Mobile-first PWA for agricultural wholesalers, seed / fertilizer / pesticide distributors and agri-input manufacturers.**

AgriFlow BMS centralises employee operations, financial accounting, distributor networks (CRM), order processing and GST‑compliant invoicing into a single touch‑friendly, offline‑capable interface. Built as a **zero‑build static PWA** — open `index.html` and it runs; deploy to any static host (Vercel, Netlify, GitHub Pages).

---

## ✨ Features

### Modules (every entity supports full CRUD + soft‑delete + audit trail)
| Module | Highlights |
| --- | --- |
| **Dashboard** | KPI carousel (today's sales, pending orders, receivables, field staff, low stock), needs‑attention alerts, recent orders, quick‑action FAB, daily‑sales bar chart + sparkline |
| **Orders** | Filter chips, swipe / kebab edit‑delete, multi‑item cart, barcode Scan button, live credit‑limit warning, sticky total bar, status workflow (Draft → Pending → Confirmed → Dispatched → Delivered / Cancelled) |
| **Distributors (CRM)** | Agency + owner + GSTIN/PAN + Seed/Fertilizer/Pesticize licences with expiry alerts, credit limit & period, GPS, outstanding progress bar, phone/WhatsApp quick actions |
| **Invoices** | 1‑click convert from order, CGST+SGST / IGST auto‑split, round‑off, amount‑in‑words, **A4 & Thermal 3‑inch** preview, **Download PDF** (print‑optimized), **Email** (mailto), Share‑on‑WhatsApp, Print |
| **Accounts & Ledger (Khata)** | Per‑distributor running ledger, payment receipts (Cash/UPI/NEFT/RTGS/Cheque with clearance status), expense tracker with categories, Daybook, **P&L, GSTR‑1/3B summary, outstanding aging (0‑30/31‑60/60+)** |
| **Employees** | Directory + **Attendance** (GPS check‑in/out, today's roster) + **Payroll** (base salary + 2% commission on delivered/confirmed orders + advances/loans → net payable) + **Leave** (request + Super Admin/Accountant approve/reject) |
| **Inventory** | Product catalogue (Seeds/Fertilizer/Pesticides/Micronutrient), batch/lot, expiry, pack size, GST slab, **stock adjust (in/out with reason)**, reorder‑level alerts |
| **Reports** | P&L statement, GST summary, outstanding aging, sales trend |
| **More** | Role switcher, **permissions matrix** (CRUD per role), audit log, company/seller settings, data export/reset |

### Cross‑cutting
- **RBAC**: Super Admin / Owner, Accountant, Sales Manager / Field Officer, Employee / Staff — enforced per module & operation. The sidebar **hides modules a role can't read**; the Employee role auto‑lands on Attendance. A full **CRUD permissions matrix** is shown in *More*.
- **Universal Edit & Delete UX**: every list card has a `⋮` kebab menu + swipe‑left revealing **Edit (blue)** / **Delete (red)**; delete opens a bottom‑sheet confirmation; all edits/deletes are written to an immutable **audit log** (user, timestamp, device). Soft‑delete for employees; distributor delete blocked if unpaid invoices exist.
- **Mobile‑first PWA**: thumb‑friendly bottom nav, swipeable KPI carousel, collapsible cards; **offline capable** via service worker; installable.
- **Responsive**: 320px → 1920px. Mobile = bottom nav + FAB + card lists; **Desktop ≥ 1024px = fixed grouped sidebar + compact topbar + data tables + multi‑column dashboard** (KPI strip, sales chart, recent‑orders table, needs‑attention side panel).
- **Local‑first data**: everything persists in `localStorage`, so the demo is fully functional with no backend.

---

## 🚀 Run locally

It is a static site — just open the file:

```bash
# Option A: open directly
open index.html        # macOS
xdg-open index.html    # Linux

# Option B: serve (recommended so the service worker / PWA install works)
python3 -m http.server 8080
# then visit http://localhost:8080
```

> The service worker only registers over http(s) (not `file://`), so use Option B to test offline / install.

---

## ☁️ Deploy to Vercel (from GitHub)

1. Push this repo to GitHub.
2. Go to <https://vercel.com/new> → **Import Git Repository** → pick the repo.
3. Vercel auto‑detects a static site: **Framework Preset = Other**, **Build Command = none**, **Output Directory = ./** (root). Just click **Deploy**.
4. Your app is live on `https://<project>.vercel.app`. Push new commits → Vercel auto‑redeploys.

`vercel.json` is included for clean URLs, security headers and correct service‑worker caching.

---

## 🧱 Tech

- Single self‑contained `index.html` (vanilla JS + inline CSS, **no build step**).
- `manifest.json` + `sw.js` for PWA install & offline.
- Hash‑based router (`#/orders`) — deep links work on any static host with no server config.
- `localStorage` persistence (swap for a real API by replacing the `store.*` calls).

## 🎨 Design

Forest‑green `#1D5B38` brand, amber `#F0B429` accent, sage page `#F2F4EC`, Poppins/Inter typography, 20–24px card radii, soft shadows — matched 1:1 to the supplied mobile UI screens.

## 🔐 Note on credentials

This repository contains **no secrets**. Any deployment tokens are configured in your Vercel/GitHub account, never committed.
