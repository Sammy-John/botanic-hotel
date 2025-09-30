# Botanic Hotel — Roadmap (from the Combined Spec)

This roadmap is driven by the **Botanic-Hotel-Spec-COMBINED** (Markdown + JSON). It is split into **R1 (Public MVP)** and **R2+ (Back-Office & Payments)** with clear tasks, dependencies, and exit criteria.

---

# 🛠️ Track 0 — Project Foundations Roadmap  

This is the setup work you must complete before and during development. Treat it as your checklist.  

---

## 🔀 Branch Setup  
- [ ] Create **`main`** branch → clean, portfolio-ready code.  
- [ ] Create **`r1-public`** branch → public-facing site (Home, Rooms, Booking, Contact).  
- [ ] Create **`r2-backoffice`** branch → admin/back-office features (Django, Stripe, DB).  
- [ ] Always create new feature branches off `r1-public` or `r2-backoffice` and merge back in.  

---

## 🏷️ Labels  
- [ ] Add GitHub labels for issues/PRs:  
  - `a11y` → Accessibility  
  - `perf` → Performance  
  - `seo` → Search Engine Optimisation  
  - `ui` → Visual/Styling/Layout  
  - `validation` → Form rules & error handling  
  - `react` → React islands/components  
  - `backend` → Django/HTMX/database  
  - `ops` → CI/CD, deployment, infrastructure  

---

## ✅ Continuous Integration (CI)  
- [ ] Add **HTML, CSS, JS linting** check.  
- [ ] Add **Lighthouse (mobile) performance test**:  
  - Fail build if score < **90**.  
  - Enforce budgets (e.g., Home ≤ 180 KB critical, Booking ≤ 120 KB critical).  
- [ ] Add **axe-core accessibility scan**:  
  - Fail build if any **critical/serious** issues found.  

---

## 📂 Documentation Folders  
- [ ] Create `/docs/spec/` → Specs & requirements.  
- [ ] Create `/docs/qa/` → Test plans, screenshots, Lighthouse/axe reports.  
- [ ] Create `/docs/architecture/` → Diagrams, ERDs, system decisions.  
- [ ] Create `/docs/ops/` → Deployment notes, configs, monitoring info.  

---

## 📋 Definition of Ready (DoR) & Done (DoD)  
- [ ] **Add to README**:  
  - **DoR**: Every story/PR has clear **acceptance criteria** + design reference.  
  - **DoD**:  
    - axe-core = **0 critical/serious issues**  
    - Lighthouse mobile ≥ **90**  
    - All ACs pass  

---

⚡ **Once this checklist is complete, you’ll have:**  
- Clean branching strategy.  
- Labels to organise work.  
- Automated quality gates.  
- Structured documentation.  
- Clear Ready/Done rules for every story.  

---

## R1 — Public MVP (static, portfolio edition)

### R1.1 Information Architecture & Design Tokens
**Tasks**
- Scaffold `/src` and pages: `index.html`, `rooms.html`, `booking.html`, `contact.html`, `success.html`, `contact-success.html`
- Create `/styles/tokens.css` (colors, spacing, radius, typography) and `/styles/main.css`
- Add semantic landmarks and **Skip to content** link

**Exit criteria**
- All pages render with tokens; keyboard can reach `main` via skip link

---

### R1.2 Accessibility Baseline
**Tasks**
- Proper `<label for>` + `id` pairs; visible focus styles for links/controls
- Alt text on all images (decorative = `alt=""`); respect `prefers-reduced-motion`
- Nav/hamburger: tab order logical; **ESC** closes; focus returns to trigger

**Exit criteria**
- axe-core/Lighthouse: **0 critical/serious** a11y issues

---

### R1.3 Rooms Data & (Optional) React Island
**Tasks**
- Create `/src/data/rooms.json` (id, name, fromPrice, img, blurb)
- Render Rooms grid from JSON
  - Option A (lean): vanilla JS template (progressive enhancement-friendly)
  - Option B (optional): **React island** via CDN for `RoomCard` grid (deferred load)
- Ensure keyboard order flows card → CTA in reading order

**Exit criteria**
- Rooms list renders from JSON; no blocking scripts; tab order correct

---

### R1.4 Booking & Contact — Client-Side Validation
**Tasks**
- `validate-booking.js`: required fields, email regex, **check-in < check-out**, terms required
- Inline, labelled error messages (`aria-describedby`); focus moves to first error
- Valid submit → `success.html`; invalid submit is **blocked**
- Mirror validation for `contact.html` (no date logic)

**Exit criteria (from spec ACs)**
- All five booking ACs pass; contact form blocks invalid submissions

---

### R1.5 Performance Budgets & Images
**Tasks**
- Enforce budgets (mobile, p95):
  - Home ≤ **180 KB** critical CSS/JS; hero ≤ **140 KB**
  - Rooms ≤ **220 KB** total JS
  - Booking/Contact ≤ **120 KB** critical; validation JS ≤ **20 KB**
- Implement `srcset`/`sizes`; `loading="lazy"` below fold; explicit width/height
- Preconnect fonts/CDN; minify CSS; defer non-critical JS

**Exit criteria**
- Lighthouse (mobile) ≥ **90** for Performance & Best Practices; budgets met

---

### R1.6 SEO & Analytics
**Tasks**
- Unique `<title>` + meta description per page; canonical if needed
- Open Graph/Twitter Cards (Home/Rooms)
- Schema.org `Hotel`/`HotelRoom`; NAP on Contact
- Privacy-friendly analytics (e.g., Plausible)

**Exit criteria**
- Rich results test passes; OG/Twitter previews verified

---

### R1.7 QA, Docs, and Release
**Tasks**
- Test Plan table (ID, Steps, Expected, Actual, Pass/Fail) with screenshots:
  - Nav, rooms render, booking/contact validation, success pages, keyboard-only flow
- Commit axe & Lighthouse screenshots to `/docs/qa/`
- Deploy static site (Netlify/GitHub Pages); add badge & live URL in README

**Exit criteria**
- DoD met: axe 0 critical/serious, Lighthouse (mobile) ≥ 90 Perf/A11y/Best/SEO, ACs pass, live URL in README

---

## R2+ — Back-Office, Payments, Email (full-stack MVP)

### R2.1 Architecture & ERD
**Tasks**
- ERD: Guest, RoomType, Room, Booking, PaymentIntent
- Sequence: availability → tentative booking → payment → webhook confirm → email
- Update mini RTM in docs

**Exit criteria**
- ERD + sequence diagrams committed; RTM updated

---

### R2.2 Django Project & Admin
**Tasks**
- Scaffold Django app; configure Postgres; baseline templates
- Django Admin for RoomType/Room/Booking/Rate
- Seed script for demo data

**Exit criteria**
- Admin users manage rooms & rates; seed runs cleanly

---

### R2.3 Public Pages (Server-Rendered) + HTMX
**Tasks**
- Port R1 HTML into Django templates; keep tokens.css/main.css
- HTMX for availability check & rate preview (no SPA)
- Keep optional React island for Rooms **or** replace with HTMX to reduce JS

**Exit criteria**
- Parity with R1 UX; server-rendered pages pass a11y baseline

---

### R2.4 Payments (Stripe) & Email
**Tasks**
- Stripe Checkout/Elements (tokenized); webhook marks Booking confirmed
- Transactional email via Postmark/SendGrid with SPF/DKIM; branded templates
- Test cards, webhook verification, idempotency keys

**Exit criteria**
- E2E happy path: book → pay (test) → email confirm → booking visible in Admin

---

### R2.5 Ops, Security & Observability
**Tasks**
- Deploy on Render/Railway; managed Postgres; S3-compatible storage + CDN
- HTTPS, HSTS, CSRF, security headers; rate limiting on POSTs
- Logs/metrics; uptime check; DB backups (daily, retain 30 days)
- `.env.example`, setup docs, runbook in `/docs/ops/`

**Exit criteria**
- HTTPS + security headers; backups configured; runbook present

---

### R2.6 QA, NFRs & Release
**Tasks**
- Repeat a11y/perf/SEO checks; confirm budgets still met
- Playwright sanity tests (happy booking path; admin login + rate edit)
- Update case study with R1 → R2 improvements and diagrams

**Exit criteria**
- All NFR targets met; live URL and demo admin credentials (read-only) documented

---

## Phase Gates (Definition of Done)

**R1 Gate**
- Booking & Contact ACs pass
- axe-core: 0 critical/serious; Lighthouse (mobile) ≥ 90 Perf/A11y/Best/SEO
- Budgets met; public demo live; QA docs committed

**R2 Gate**
- ERD/sequence delivered; Admin usable
- Stripe test checkout + webhook confirmation + transactional email
- HTTPS + backups + logs; updated case study & RTM

---

## Risk Log (actions tied to tasks)
- Third-party outages (payments/email): retries + status banners; fallback note for phone bookings
- Image weight regressions: pre-compress; CI check for oversized assets
- A11y regressions: run axe in CI; block merges on critical/serious issues

---

## Backlog (copy/paste)
**R1**
- [ ] IA & tokens; semantic landmarks; skip link
- [ ] A11y baseline (labels, alt, focus, ESC/focus-return)
- [ ] Rooms from JSON (+ optional React island)
- [ ] Booking/contact validation (all ACs)
- [ ] Perf budgets & images (srcset, lazy)
- [ ] SEO (OG/Twitter, schema, NAP)
- [ ] QA docs; deploy static; README badge

**R2**
- [ ] ERD + sequence; RTM update
- [ ] Django + Admin + seed
- [ ] Server-rendered public pages + HTMX
- [ ] Stripe + webhooks; Postmark/SendGrid
- [ ] Hosting, HTTPS, headers, backups, logs
- [ ] A11y/perf/SEO pass; Playwright; case study update
