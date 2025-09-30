# Botanic Hotel Online Booking System — Combined Specification

This single spec merges the original BRD/SRD/SDD-derived specification with the surgical addendum and stack decision. It is now the **source of truth** for future work.

## Purpose

The purpose of the Botanic Hotel Online Booking System is to replace the hotel’s manual Excel/Word-based reservation process with a modern, web-based booking platform.

It will:

Streamline reservations by allowing guests to check availability and book rooms online in real time.

Reduce booking errors and check-in delays.

Improve occupancy rates and revenue by enabling flexible pricing and direct bookings (reducing reliance on third-party platforms).

Provide management with accurate reporting and insights for decision-making.

## Target Audience

Primary Users (External):

Hotel Guests (tourists, business travellers, corporate clients) who want to view hotel information, check availability, and book rooms easily online from any device.

Primary Users (Internal):

Reception Staff – manage bookings, confirm or amend reservations, assist walk-ins.

Hotel Manager – set room rates, view reports, and make data-driven decisions.

Secondary Users (Future Iterations):

Marketing Manager – access guest mailing lists for promotions.

Housekeeping/Maintenance Managers – plan schedules based on occupancy.

Finance/Accounts – query financial reports.

## Success Metrics

The project will be considered successful if it achieves the following measurable outcomes within the first 6–12 months of launch:

📉 Error Reduction: Reduce booking errors by at least 80% compared to the manual Excel process.

⏱️ Check-in Efficiency: Cut average guest check-in time from ~20 minutes to under 5 minutes.

📈 Revenue Growth: Increase direct bookings by 30%, reducing reliance on third-party booking platforms.

😀 Customer Satisfaction: Achieve a guest satisfaction score ≥90% (via post-stay surveys and online reviews).

🌐 Uptime & Performance: Maintain system uptime ≥99.5% and page load time under 3 seconds for 95% of transactions.

## Information Architecture (Phased)

- **Public (R1/MVP):** Home, Rooms, Booking, Booking Confirmation, Contact
- **Back office (R2+):** Booking Management, Rate Management, Reports Dashboard
- **Compliance:** Terms & Conditions (footer link), Privacy Policy (footer link)

## Features

- Online Booking Engine (Real-time availability checking and room reservations)
- Responsive Design
- Payments (R2+): Stripe Checkout/Elements with tokenized card data only; booking confirmation via webhook.
- Automated Email Confirmations (Booking details sent instantly to guests and reception)
- Room Rate Management(HM can update seasonal rates and promotions)
- Admin Dashboard (staff can view/manage bookings and generate reports)
- Reporting Tools(occupancy revenuee booking trend insights)
- Guest Data Collection (store guest details securely for repeat bookings and marketing)
- Scalable CMS Platform (built on Django CMS for easier content management and future expansion)
- Transactional emails via Postmark/SendGrid with SPF/DKIM and branded templates.

## Design

- **Style:** Modern
- **Colors:** Soft Greens, warm neutrals, white space
- **Typography:** Headings – serif font (e.g., Playfair Display) to convey sophistication.  Body – sans-serif (e.g., Nunito Sans) for readability and friendliness.

## Accessibility

WCAG 2.1 AA compliance across all pages and flows.

Keyboard-only navigation: logical tab order, visible focus states, no keyboard traps.

Contrast ratios: text/background ≥ 4.5:1 (normal text) and 3:1 (large text/icons).

Semantic HTML with proper landmarks (header, nav, main, footer, section, aside).

Forms: explicit labels, descriptive placeholders, associated help text, accessible error messages, ARIA aria-describedby where needed.

Media: alt text for images; captions/transcripts for any videos; avoid auto-play audio.

Motion & animation: respect prefers-reduced-motion; avoid essential info conveyed only by animation/color.

Responsive zoom: support up to 200% zoom without loss of functionality.

Skip links to bypass repetitive navigation.

Assistive tech compatibility: test with screen readers (NVDA/JAWS/VoiceOver).

**Verification:**
- Run axe-core/Lighthouse; 0 critical/serious issues.
- Keyboard QA: Tab through Nav → Rooms → Booking; visible focus; ESC closes any open menu; focus returns to trigger.

## Tech & Stack

- **Stack (summary):** HTML5/CSS3/JS (R1), Django + HTMX (+Alpine) (R2+)
### Phasing
- **R1:** HTML5/CSS/JS + optional React island via CDN for a single feature (deferred load).
- **R2+:** Django server-rendered templates with HTMX/Alpine; React remains optional for targeted components.

## Hosting & Integrations

- **Hosting:** Self‑hosted
- **Integrations:**
  - Payments: Stripe (PCI-DSS compliant
  - tokenized card data
  - webhooks for payment status).  Email: Transactional email via Postmark or SendGrid (DKIM/SPF set up
  - templates for confirmation/cancellation).  Analytics: Privacy-aware web analytics (Plausible/GA4) with cookieless mode where possible.  Maps: Static map embed (OpenStreetMap/Leaflet or Google Maps) on Contact page.  CDN/Storage: S3-compatible object storage (Backblaze/AWS S3) + CDN for media assets.  (Future) Accounting: Read-only export to Xero/QuickBooks (CSV or API).  (Future) CRM/Email Marketing: Mailchimp list sync for opted-in guests.

## Performance Targets

TTFB: ≤ 200 ms (95th percentile) for cached pages; ≤ 500 ms uncached.

Page Load (LCP): ≤ 2.5 s on 4G (p95).

INP (Interaction): ≤ 200 ms (p95).

CLS: ≤ 0.1.

API latency: ≤ 300 ms (p95) for availability/rate queries.

Throughput: Sustain 50 RPS baseline; burst to 200 RPS for promos.

Uptime: ≥ 99.5% monthly.

Images: Next-gen formats, responsive srcset, lazy loading.

Caching: CDN edge for static/media; server-side cache for read-heavy routes.

**Practical budgets (mobile, p95):**
- Home: ≤ 180 KB critical CSS/JS; hero ≤ 140 KB (WebP/AVIF).
- Rooms: ≤ 220 KB total JS; defer non-critical scripts.
- Booking/Contact: ≤ 120 KB critical; validation JS ≤ 20 KB.
- Images: Use responsive srcset/sizes and loading='lazy' below the fold.

## SEO

Metadata: Unique titles (≤60 chars), meta descriptions (≤160 chars), canonical URLs.

Structured Data: Hotel / HotelRoom / BreadcrumbList schema where applicable.

Clean URLs: Human-readable, hyphenated slugs (/rooms/deluxe-king).

Sitemaps & Robots: XML sitemap auto-generated; robots.txt permissive for public pages.

Performance: Core Web Vitals within targets; preconnect to critical origins (CDN, fonts).

Content: Descriptive room pages with amenities, policies, FAQs; alt text on images.

Internationalization: Locale-ready (en-NZ baseline); currency formatting NZD.

Mobile-first: Responsive design verified with Google Mobile-Friendly Test.

Accessibility: WCAG 2.1 AA (helps SEO and UX).

Local SEO: NAP consistency, Google Business Profile link, embedded map, opening hours.

**Extras:**
- Open Graph & Twitter Card tags on Home/Rooms.
- LocalBusiness/Hotel schema with consistent Name-Address-Phone (NAP).

## Acceptance Criteria (extract)

### Booking Form (R1)

- Block submit on any required field missing; show inline, labelled errors.
- Email must match basic format; focus moves to first failing field.
- Check‑in date must be earlier than Check‑out; show specific date error otherwise.
- Terms checkbox must be checked.
- Only a valid form navigates to the Booking Confirmation page.

## Traceability (Mini RTM)

| Business Need | Feature/Page | Acceptance/Metric |
|---|---|---|
| Reduce booking errors | Booking | R1 ACs; success only on valid form |
| Improve occupancy | Rooms + Booking | LCP ≤2.5s; clear CTA; fast TTFB |
| Faster check-in | Confirmation + Admin (R2+) | Email content; Admin booking view |
| Secure payments | Stripe (R2+) | Tokenized cards; webhook confirmation |

## Risks & Constraints

- **Risks:** Third‑party outages (payments/email); Image weight regressions affecting performance
- **Constraints:** Budget; Content availability (room photography); Timeline

## Sources (for audit)

- Original JSON: `web-page-spec-2025-09-30.json`
- Original MD: `web-page-spec-2025-09-30.md`
- Addendum: `Spec-Addendum-Botanic.md`
- Stack Decision: `Stack-Decision-Botanic.md`
