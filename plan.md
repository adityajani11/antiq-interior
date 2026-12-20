# Antique Interiors ERP — Project Plan & SRS

> **Instructions for Claude Code**
> This file is the single source of truth for building the Antique Interiors ERP.
> When this file is given to you, act as a **senior full‑stack developer** and follow the
> [Project Kick‑off Workflow](#0-project-kick-off-workflow-for-claude-code) below **before writing any code**.
> A visual reference mockup lives alongside this file at `mockup/index.html` (open it in a browser —
> login `admin` / `admin123`). Match its layout, information architecture, and UX patterns.

---

## Table of contents

0. [Project kick‑off workflow (for Claude Code)](#0-project-kick-off-workflow-for-claude-code)
1. [Introduction](#1-introduction)
2. [Users, roles & authentication](#2-users-roles--authentication)
3. [Functional requirements](#3-functional-requirements)
4. [Data model](#4-data-model)
5. [Business rules](#5-business-rules)
6. [Routes / screens](#6-routes--screens)
7. [REST API contract](#7-rest-api-contract)
8. [Design system (UI/UX)](#8-design-system-uiux)
9. [Non‑functional requirements](#9-non-functional-requirements)
10. [Project structure & conventions](#10-project-structure--conventions)
11. [Implementation phases & milestones](#11-implementation-phases--milestones)
12. [Acceptance criteria](#12-acceptance-criteria)
13. [Future scope — WhatsApp integration](#13-future-scope--whatsapp-integration)
14. [Glossary](#14-glossary)

---

## 0. Project kick‑off workflow (for Claude Code)

The tech stack is **intentionally not fixed**. Before scaffolding anything, Claude Code must:

### Step 1 — Ask the user these questions (use the AskUserQuestion tool, multiple-choice)

| # | Topic | Options to offer (first = recommended) |
|---|-------|----------------------------------------|
| 1 | **Frontend framework** | React + Vite (Recommended) · Next.js (App Router) · Vue 3 + Vite |
| 2 | **Backend framework** | NestJS (Recommended) · Node.js + Express · Next.js API routes (only if Next.js chosen) |
| 3 | **Database** | PostgreSQL (Recommended) · MySQL · MongoDB · SQLite (local/dev only) |
| 4 | **ORM / ODM** | Prisma (Recommended) · TypeORM · Drizzle · Mongoose (if MongoDB) |
| 5 | **Language** | TypeScript everywhere (Recommended) · JavaScript |
| 6 | **UI library** | Tailwind CSS + shadcn/ui (Recommended) · Tailwind only · MUI · Ant Design |
| 7 | **Color palette** | Keep mockup palette (Recommended) · Provide custom hex values |
| 8 | **Typography** | Keep mockup fonts — Inter + Cormorant Garamond (Recommended) · Custom |
| 9 | **Image storage** | Local disk `/uploads` for dev (Recommended) · AWS S3 · Cloudinary |
| 10 | **Package manager / repo layout** | pnpm monorepo `apps/web` + `apps/api` (Recommended) · Two separate folders · npm |
| 11 | **Currency & locale** | INR ₹, en‑IN, DD MMM YYYY (Recommended) · Other |
| 12 | **Deployment target (optional)** | Docker Compose (Recommended) · Vercel + Render · Decide later |

Ask in batches of ≤4 questions. If the user skips a question, use the recommended option and state it.

### Step 2 — Confirm a one‑screen summary
Echo back the chosen stack, palette and fonts in a short table. Proceed once the user confirms (or after
they say "go ahead").

### Step 3 — Scaffold & implement (in this order)
1. Monorepo / folder structure, linting (ESLint + Prettier), `.editorconfig`, `.env.example`, README.
2. Database schema + migrations + **seed script** (seed data mirrors the mockup: categories, ~12 products,
   ~6 customers, ~6 quotations with versions, default settings, admin user).
3. Backend: auth → settings → categories → products (+ images) → inventory → customers → quotations
   (+ versions, PDF) → notifications → exports.
4. Frontend: design tokens → layout shell (sidebar, topbar, notification bell, mobile drawer) → routing
   with auth guard → each module page matching the mockup.
5. Wire frontend to API with a typed client (e.g. TanStack Query + Axios/fetch), form validation
   (Zod + React Hook Form or equivalent), toasts, loading & empty states.
6. Tests: unit tests for quotation totals, versioning and notification scheduling; at least one e2e
   happy path (login → create product → create customer → create quotation → finalize → PDF).
7. Run lint, type‑check, tests, and start both apps; report how to run them.

Use a task list to track each phase. Commit logically sized chunks if git is available.

---

## 1. Introduction

### 1.1 Purpose
An internal ERP for **Antique Interiors** (antique furniture & décor business) to manage products,
stock, customers and — most importantly — **quotations**, with versioning, PDF generation and
delivery reminders. WhatsApp sharing of quotations is planned for the next phase.

### 1.2 Scope (Phase 1)
- Product management (with categories and 3–5 images per product)
- Inventory management (optional per product)
- Customer management (with quotation history, PDF & Excel export)
- Quotation management (core module: totals, optional tax, discount, statuses, versions, PDF)
- Notifications (configurable delivery reminders, low‑stock alerts)
- Settings (company profile, notification lead time, tax defaults, numbering)
- Simple authentication (single admin to start; roles ready for later)

### 1.3 Out of scope (Phase 1)
- WhatsApp sending (Phase 2 — see §13)
- Invoicing, payments, accounting, purchase orders, multi‑warehouse
- Public website (separate project; may sync from this ERP later)

---

## 2. Users, roles & authentication

| Role | Phase | Permissions |
|------|-------|-------------|
| **Admin** | 1 | Everything, including settings and user management |
| Staff | later | Products, inventory, customers, quotations; no settings |

- **Mockup:** static credentials `admin` / `admin123`, session in `sessionStorage`.
- **Real system:** email/username + password, bcrypt/argon2 hashing, JWT access token (15 min) +
  httpOnly refresh cookie (7 days), logout invalidates refresh token. Seed one admin from `.env`.
- Route guard: every route except `/login` requires auth; unauthenticated → redirect to `/login`.

---

## 3. Functional requirements

IDs are referenced in tests and commits (e.g. `feat(products): PRD-03 search`).

### 3.1 Product management (`PRD`)
| ID | Requirement |
|----|-------------|
| PRD-01 | Create, view, update, delete (soft‑delete / archive) products. |
| PRD-02 | Fields: **product code** (unique, e.g. `AI-CH-001`), **product name**, **category**, **price** (₹, 2 decimals), optional short notes/dimensions/material, **images (min 0, max 5; recommend 3–5)**. |
| PRD-03 | Organize products by **categories** (CRUD categories; a category with products cannot be deleted, only renamed). |
| PRD-04 | Quick **search** (code or name, debounced 250 ms) and **filters**: category, price range, stock status (in stock / low / out / not tracked). Sort by name, price, newest. |
| PRD-05 | Grid view (image cards) and table view toggle; pagination (20/page) or infinite scroll. |
| PRD-06 | Image upload: jpg/png/webp, ≤ 5 MB each, client‑side resize to max 1600 px; first image = cover; reorder & remove. |
| PRD-07 | While creating a product, an **optional "Track inventory"** toggle. If on: opening stock + low‑stock threshold. If off: product is saved with no inventory. |

### 3.2 Inventory management (`INV`)
| ID | Requirement |
|----|-------------|
| INV-01 | Track **current stock** per product that has inventory tracking enabled. |
| INV-02 | Enable tracking later for a product created without inventory. |
| INV-03 | **Adjust stock**: *Add* (stock in), *Remove* (stock out), *Set* (correction) with a quantity and a reason (Purchase, Sale, Damage, Correction, Other) + optional note. Stock can never go below 0. |
| INV-04 | Every adjustment creates a **stock movement** record (before, change, after, reason, user, timestamp). Show history per product. |
| INV-05 | Per‑product **low‑stock threshold** (default from settings). Filters: All · In stock · Low stock · Out of stock. Summary cards with counts. |
| INV-06 | Quotations do **not** reduce stock automatically in Phase 1 (approved quotations may later reserve stock — keep the design open). |

### 3.3 Customer management (`CUS`)
| ID | Requirement |
|----|-------------|
| CUS-01 | Create, view, update, delete (soft) customers. |
| CUS-02 | Profile: full name, company (optional), phone (required, with country code, used later for WhatsApp), alternate phone, email, GSTIN (optional), address line, city, state, pincode, notes. |
| CUS-03 | Quick search (name, phone, email, city). |
| CUS-04 | Customer detail page shows contact info and **quotation history** (number, date, total, status, final version). |
| CUS-05 | **Export customers** to **PDF** and **Excel (.xlsx)** — current filtered list or all. |
| CUS-06 | "New quotation" shortcut from the customer page (customer pre‑selected). |

### 3.4 Quotation management (`QUO`) — core module
| ID | Requirement |
|----|-------------|
| QUO-01 | Dedicated quotations area: list page, create page, detail page, edit page. |
| QUO-02 | Create a quotation by **selecting a customer** (searchable select, or quick‑add customer inline) and **adding products** (searchable picker showing image, code, price, stock). |
| QUO-03 | Line items: product snapshot (code, name, image, unit price at the time), quantity, editable unit price, line total. Remove / reorder lines. |
| QUO-04 | **Totals**: subtotal → discount (percent **or** flat ₹) → taxable amount → **tax optional** (toggle; rate % default from settings, e.g. 18% GST) → grand total. Rounded to 2 decimals; display rounded total. |
| QUO-05 | **Dates**: **Order date** defaults to today (editable); **Delivery date** is user‑selected and must be **≥ order date**. |
| QUO-06 | **Status**: `Draft` → `Sent` → `Approved` / `Rejected`. Status changes are logged with timestamp. |
| QUO-07 | **Versions**: saving an edit to a non‑draft quotation creates a new version `v2, v3, v4…`; earlier versions become read‑only history. Draft edits update the current version in place. |
| QUO-08 | Exactly **one version may be marked Final**. Marking another version final un‑marks the previous one. Approving a quotation requires a final version (auto‑mark latest if none). |
| QUO-09 | Version switcher on the detail page; compare a version against the previous one (changed lines highlighted) — *nice to have*. |
| QUO-10 | **Generate PDF** of any version (default: final, else latest): company header/logo, quotation no. + version, customer block, dates, item table with thumbnails (optional), totals, terms, signature area. |
| QUO-11 | Quotation numbering: `QT-{YYYY}-{0001}` (prefix & padding configurable in settings), unique, never reused. |
| QUO-12 | List page: search (number, customer), filter by status, date range, delivery due soon; sort by date/total. |
| QUO-13 | Duplicate a quotation (new number, v1, Draft). |
| QUO-14 | **Share on WhatsApp** button visible but disabled with "Coming soon" tooltip (Phase 2). |
| QUO-15 | Notes / terms & conditions (default text from settings, editable per version). |

### 3.5 Notifications (`NOT`)
| ID | Requirement |
|----|-------------|
| NOT-01 | Bell icon in the top bar with unread count badge; opens a panel (dropdown on desktop, full sheet on mobile). |
| NOT-02 | **Upcoming delivery**: for quotations not rejected, notify when `deliveryDate − today ≤ reminderDays` (configurable in settings, e.g. 2 or 3 days). |
| NOT-03 | **Overdue delivery**: delivery date passed and quotation is Approved (not yet marked delivered). |
| NOT-04 | **Low stock**: tracked product at or below threshold (toggle in settings). |
| NOT-05 | Mark one / all as read; click navigates to the related quotation or product. |
| NOT-06 | Real system: daily scheduler job (e.g. cron at 08:00 local) creates notification rows; also recompute on quotation save. De‑duplicate by `(type, entityId, triggerDate)`. |

### 3.6 Settings (`SET`)
- Company profile: name, address, phone, email, GSTIN, logo (used in PDFs).
- Notifications: delivery reminder lead time (days, 1–30), enable low‑stock alerts.
- Inventory: default low‑stock threshold.
- Quotations: number prefix, default tax enabled + default tax rate, default validity days, default terms.
- Account: change password (real system).

### 3.7 Dashboard (`DSH`)
- KPI cards: total products, low‑stock items, customers, open quotations (draft + sent), approved value this month.
- Upcoming deliveries (next 7 days) list, recent quotations, low‑stock list.

---

## 4. Data model

SQL‑style; adapt to the chosen ORM. All tables have `id` (UUID/cuid), `createdAt`, `updatedAt`;
business tables have `deletedAt` for soft delete.

```text
User            id, name, username(unique), email, passwordHash, role(ADMIN|STAFF), isActive
Category        id, name(unique), slug, sortOrder
Product         id, code(unique), name, categoryId→Category, price(decimal 12,2), notes,
                trackInventory(bool), isActive
ProductImage    id, productId→Product, url, sortOrder (0 = cover)            max 5 per product
Inventory       id, productId→Product(unique), currentStock(int ≥0), lowStockThreshold(int)
StockMovement   id, productId, type(ADD|REMOVE|SET), quantity, stockBefore, stockAfter,
                reason(PURCHASE|SALE|DAMAGE|CORRECTION|OTHER), note, userId
Customer        id, name, company, phone, altPhone, email, gstin, address, city, state,
                pincode, notes
Quotation       id, number(unique), customerId→Customer, status(DRAFT|SENT|APPROVED|REJECTED),
                orderDate(date), deliveryDate(date), currentVersionNo(int),
                finalVersionId→QuotationVersion (nullable), deliveredAt(nullable)
QuotationVersion id, quotationId, versionNo(int), subtotal, discountType(PERCENT|FLAT),
                discountValue, discountAmount, taxEnabled(bool), taxRate, taxAmount, total,
                notes, terms, createdById          unique(quotationId, versionNo)
QuotationItem   id, versionId→QuotationVersion, productId(nullable), codeSnapshot,
                nameSnapshot, imageSnapshot, unitPrice, quantity, lineTotal, sortOrder
QuotationStatusLog id, quotationId, fromStatus, toStatus, userId, at
Notification    id, type(DELIVERY_UPCOMING|DELIVERY_OVERDUE|LOW_STOCK), entityType, entityId,
                title, message, triggerDate, isRead, readAt      unique(type, entityId, triggerDate)
Setting         key(unique), value(JSON)      — or a single CompanySettings row
Counter         key(unique), value(int)       — atomic quotation number sequence per year
```

Indexes: `Product(code)`, `Product(name)` (trigram/full‑text if Postgres), `Customer(phone)`,
`Customer(name)`, `Quotation(status, deliveryDate)`, `Quotation(customerId)`.

---

## 5. Business rules

1. **Totals** (computed server‑side; client mirrors for live preview):
   ```
   subtotal       = Σ (unitPrice × qty)
   discountAmount = PERCENT ? subtotal × value/100 : min(value, subtotal)
   taxable        = subtotal − discountAmount
   taxAmount      = taxEnabled ? taxable × taxRate/100 : 0
   total          = taxable + taxAmount           (round half‑up to 2 dp)
   ```
2. Line items **snapshot** product code/name/price/image so later product edits never change old quotations.
3. **Versioning:** status `DRAFT` → edits overwrite the current version. Any other status → edit creates
   `versionNo + 1` (copy of previous, then changes). Old versions are immutable.
4. **Final version:** at most one per quotation (`Quotation.finalVersionId`). Approve ⇒ final required.
   Once `APPROVED` or `REJECTED`, editing requires "Reopen", which moves status back to `DRAFT` with a new version.
5. Delivery date ≥ order date (validated both sides). Order date defaults to today in business time zone (Asia/Kolkata).
6. Stock never negative; `SET` writes the difference as a movement.
7. Deleting a product used in quotations → archive only (soft delete); it disappears from pickers but old quotations keep snapshots.
8. Notification lead time change → recompute pending reminders immediately.

---

## 6. Routes / screens

| Route | Screen |
|-------|--------|
| `/login` | Login |
| `/` → `/dashboard` | Dashboard |
| `/products` | Product list (grid/table, search, filters) + create/edit drawer or modal |
| `/products/:id` | Product detail (images gallery, info, stock & movement history) |
| `/categories` | (or modal inside products) Manage categories |
| `/inventory` | Inventory list, summary cards, adjust stock modal |
| `/customers` | Customer list, search, export PDF / Excel |
| `/customers/:id` | Customer profile + quotation history |
| `/quotations` | Quotation list with status tabs |
| `/quotations/new` | Quotation builder |
| `/quotations/:id` | Quotation detail with version switcher, status actions, PDF, WhatsApp (disabled) |
| `/quotations/:id/edit` | Edit (creates new version when rule 3 applies) |
| `/settings` | Settings tabs: Company · Notifications · Quotations · Inventory · Account |

Layout: fixed left sidebar (collapsible) on ≥1024 px; top bar with page title, global search (optional),
notification bell, user menu. Mobile: top bar + slide‑in drawer navigation; tables become cards.

---

## 7. REST API contract

Base `/api/v1`, JSON, auth via `Authorization: Bearer`. Errors: `{ statusCode, message, errors? }`.
List endpoints accept `?q=&page=&limit=&sort=` and return `{ data, meta: { page, limit, total } }`.

```text
POST   /auth/login                 POST /auth/refresh            POST /auth/logout   GET /auth/me
GET    /categories                 POST /categories              PATCH/DELETE /categories/:id
GET    /products?categoryId=&stock=&minPrice=&maxPrice=
POST   /products                   GET/PATCH/DELETE /products/:id
POST   /products/:id/images (multipart, ≤5)   PATCH /products/:id/images/order   DELETE /products/:id/images/:imageId
GET    /inventory?status=low|out|in
POST   /inventory/:productId/enable          POST /inventory/:productId/adjust
GET    /inventory/:productId/movements
GET    /customers                  POST /customers               GET/PATCH/DELETE /customers/:id
GET    /customers/:id/quotations
GET    /customers/export?format=pdf|xlsx&q=
GET    /quotations?status=&from=&to=&customerId=&dueInDays=
POST   /quotations                 GET /quotations/:id           PUT /quotations/:id (versioning rule)
GET    /quotations/:id/versions    GET /quotations/:id/versions/:versionNo
POST   /quotations/:id/versions/:versionNo/final
POST   /quotations/:id/status      { status }
POST   /quotations/:id/duplicate
GET    /quotations/:id/pdf?version=
GET    /notifications?unread=true  POST /notifications/:id/read  POST /notifications/read-all
GET    /settings                   PATCH /settings
GET    /dashboard/summary
```

PDF generation server‑side (e.g. Puppeteer/Playwright HTML→PDF or pdfmake); Excel via ExcelJS.
Validate all DTOs (class‑validator for NestJS / Zod for Express).

---

## 8. Design system (UI/UX)

Mirror `mockup/index.html`. If the user picked a custom palette/typography in Step 1, map it onto these tokens.

### 8.1 Color tokens
| Token | Hex | Use |
|-------|-----|-----|
| `primary-700` | `#5E3A22` | Hover/pressed primary |
| `primary-600` | `#7A4B2C` | Primary buttons, active nav (walnut) |
| `primary-50`  | `#F7EFE8` | Active nav background, subtle fills |
| `accent-500`  | `#B08D57` | Brass accent, brand mark, highlights |
| `bg`          | `#FAF8F5` | App background (warm off‑white) |
| `surface`     | `#FFFFFF` | Cards, tables, modals |
| `border`      | `#E8E2DA` | Dividers, inputs |
| `ink-900`     | `#1F1A17` | Headings |
| `ink-700`     | `#3D3530` | Body text |
| `ink-500`     | `#7A7068` | Secondary text |
| `success`     | `#2F7D55` | Approved, in stock |
| `warning`     | `#B7791F` | Low stock, due soon |
| `danger`      | `#B83A32` | Rejected, out of stock, delete |
| `info`        | `#2F5F8A` | Sent |

Status pills: Draft = neutral gray, Sent = info, Approved = success, Rejected = danger. All text meets WCAG AA (≥4.5:1).

### 8.2 Typography
- **UI & body:** Inter (400/500/600), 14 px base on dense tables, 15–16 px for forms/body; line‑height 1.5.
- **Brand / page display only:** Cormorant Garamond 600 (logo wordmark, login headline, PDF header).
- Scale: 12 / 13 / 14 / 16 / 18 / 20 / 24 / 30 px. Numbers in tables use `tabular-nums`.

### 8.3 Layout & components
- 8‑px spacing grid; cards `rounded-xl`, 1 px border, very light shadow.
- Buttons: primary (filled walnut), secondary (outlined), ghost, danger. 40 px height (44 px on touch).
- Inputs with visible labels (no placeholder‑only labels), inline validation messages.
- Tables: sticky header, row hover, right‑aligned numbers; collapse to cards < 768 px.
- Modals/drawers for create/edit; confirm dialogs for destructive actions.
- Toasts bottom‑right (bottom‑center on mobile), auto‑dismiss 3 s.
- Empty states with icon + one‑line explanation + primary action.
- Skeleton loaders for lists.
- Icons: Lucide.

### 8.4 Motion
Subtle only: 150–200 ms ease‑out for hover, fade/scale(0.98→1) for modals, slide for drawers.
Respect `prefers-reduced-motion`. No bouncing, parallax or decorative looping animation.

### 8.5 Responsiveness
Breakpoints: 640 / 768 / 1024 / 1280. Test at 360 px, 768 px, 1280 px. No horizontal page scroll;
wide tables scroll inside their container.

---

## 9. Non‑functional requirements

- **Performance:** list pages < 300 ms API p95 with 10k products; images served resized/lazy‑loaded.
- **Security:** hashed passwords, rate‑limit login (5/min), Helmet/CORS, input validation, file‑type checks on upload, no secrets in repo.
- **Reliability:** DB transactions for quotation save/versioning and stock adjustments; atomic number counter.
- **Accessibility:** keyboard navigable, focus rings, ARIA on modals and notification panel.
- **Auditability:** status logs, stock movements, `createdBy` on versions.
- **i18n‑ready:** currency/date via `Intl` with `en-IN` defaults.
- **Backups:** document `pg_dump` (or equivalent) in README.

---

## 10. Project structure & conventions

Recommended (pnpm monorepo; adjust to chosen stack):

```text
antique-interiors-erp/
├─ apps/
│  ├─ web/                 # frontend
│  │  └─ src/
│  │     ├─ app/ or routes/        # pages per §6
│  │     ├─ components/ui/         # buttons, inputs, modal, table, badge, toast
│  │     ├─ components/layout/     # Sidebar, Topbar, NotificationBell, MobileDrawer
│  │     ├─ features/{products,inventory,customers,quotations,notifications,settings,dashboard}/
│  │     ├─ lib/ (api client, formatters, totals.ts shared logic)
│  │     └─ styles/ (tokens)
│  └─ api/                 # backend
│     └─ src/modules/{auth,users,categories,products,inventory,customers,quotations,
│                         notifications,settings,exports,dashboard}/
├─ packages/shared/        # shared types, zod schemas, totals calculator
├─ mockup/index.html       # visual reference (this mockup)
├─ docker-compose.yml      # db (+ api, web)
├─ .env.example
└─ plan.md
```

Conventions: Conventional Commits; feature folders; no business logic in controllers; shared
`calculateTotals()` used by both client and server with unit tests.

---

## 11. Implementation phases & milestones

| Phase | Deliverable |
|-------|-------------|
| **0** | ✅ Mockup (`mockup/index.html`) + this plan |
| **1a** | Setup, auth, layout shell, settings |
| **1b** | Categories, products (images), inventory |
| **1c** | Customers + exports |
| **1d** | Quotations (builder, totals, versions, final, status, PDF) |
| **1e** | Notifications + dashboard, polish, tests, README |
| **2** | WhatsApp integration (§13) |
| **3** | Website sync, staff roles, reports |

---

## 12. Acceptance criteria

- [ ] Can log in; protected routes redirect when logged out.
- [ ] Can create a product **without** inventory, and another **with** opening stock; both appear in lists.
- [ ] Product supports up to 5 images; 6th is rejected with a clear message.
- [ ] Search by code/name returns results while typing; category and stock filters combine.
- [ ] Stock adjust Add/Remove/Set works, never goes negative, and writes a movement.
- [ ] Low‑stock filter shows exactly the products at or below threshold.
- [ ] Customer list exports to both PDF and Excel with the current filter applied.
- [ ] Customer page shows that customer's quotations.
- [ ] Quotation totals correct for: no discount/no tax, % discount + tax, flat discount without tax.
- [ ] Order date defaults to today; delivery date before order date is blocked.
- [ ] Editing a Sent quotation creates v2; v1 remains viewable and read‑only.
- [ ] Only one version can be Final at a time.
- [ ] Status flow Draft → Sent → Approved/Rejected works and is logged.
- [ ] PDF downloads with company header, items and totals for the selected version.
- [ ] With reminder = 3 days, a quotation delivering in 3 days appears in notifications; with 2 days it does not.
- [ ] Notification badge count updates; mark all as read works.
- [ ] Fully usable at 360 px width.
- [ ] WhatsApp button is visible but disabled ("Coming soon").

---

## 13. Future scope — WhatsApp integration

**Goal:** one click on a quotation → PDF sent to the customer's WhatsApp.

- Provider: **WhatsApp Business Cloud API (Meta)** (or BSP like Twilio/Gupshup/Interakt).
- Flow: generate PDF → upload to media endpoint (or public signed URL) → send approved **template message**
  with document header to `customer.phone` → store message id → update quotation status to `Sent`.
- Webhooks for delivery/read receipts → show ✓✓ on quotation timeline.
- Settings tab: phone number ID, access token (encrypted), template name, test number.
- Fallback without API: `https://wa.me/<phone>?text=<encoded message with PDF link>`.
- Prepare now: store phones in E.164, keep a `MessageLog` table design ready, keep the disabled button.

---

## 14. Glossary

| Term | Meaning |
|------|---------|
| Version | An immutable snapshot of quotation items & totals (v1, v2…) |
| Final version | The single version agreed with the customer; used for PDF/approval by default |
| Tracked product | Product with inventory enabled |
| Lead time / reminder days | Days before delivery date to raise a notification |
