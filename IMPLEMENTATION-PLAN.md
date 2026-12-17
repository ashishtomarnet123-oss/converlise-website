# Converlise Website — PDF Analysis & Implementation Plan

**Product By Xarwiz Technologies LLP**

---

## 1. Executive Summary & PDF Analysis

This implementation plan synthesises all three specification documents supplied for **Converlise** (*“Personalise Every Hello with Converlise.”*):

1. **`docs/Converlise-Platform-Blueprint.pdf` (33 pages — Product & Engineering Architecture)**
   - **Single Brand, Three Equal Services:** Converlise serves Indian businesses across **WhatsApp Marketing**, **RCS Messaging**, and **AI Voice Calling** on one shared customer timeline (Permissions, Campaigns, Human Support, Billing). Customers may start with one channel (e.g., WhatsApp alone) and enable RCS or AI Voice independently without losing contacts, team workflows, or billing history.
   - **Operating Entity:** **Xarwiz Technologies LLP** (explicitly identified on legal, about, compliance, and billing surfaces).
   - **Homepage 8-Section Order (`CV-001`):** `01 Header` → `02 Hero` (*“One conversation. Three channels.”*, equal WhatsApp/RCS/Voice controls, interactive Aarav Noida 3 BHK journey) → `03 Service proof` → `04 Journey` → `05 Solutions` → `06 Cost` → `07 Trust` → `08 Close`.
   - **Signature Noida Booking Scenario:** Aarav asks on WhatsApp about a 3 BHK under ₹75 lakh in Noida → chooses to compare two homes in Sector 150 (`Garden Residence`) and Sector 137 (`River Park`) on RCS (with permission check, unsupported-device chat fallback, and unknown-delivery pending handling) → requests a 4 pm IST AI callback (explicit AI disclosure, Saturday 11 am slot check, human handoff, reschedule, decline) → single confirmed booking reference (`BK-NOIDA-1104`) shared across Inbox, CRM, and Calendar without duplicates on replay.
   - **India-Specific Channel Controls:**
     - *WhatsApp:* 24-hour customer service window countdown, template approval/pause/rejection states, opt-in & suppression checks, separate delivery states (`accepted`, `sent`, `delivered`, `read`, `failed`).
     - *RCS:* Separate promotional vs. transactional senders (multi-use agents unavailable in India), 07:00–22:00 IST business initiation window, 28-day rolling per-user caps (2/4/8 by reputation), separate `supported` / `unsupported` / `unknown` reach states.
     - *AI Voice:* Explicit AI & business disclosure, inbound vs. outbound routing, allowlisted booking tools, human transfer, separate connected vs. billed seconds, and disposition states.
   - **Commercial & Trust Guardrails:** Integer paise calculations (`₹1,000` fixed + `1,000` WhatsApp × `₹0.90` + `400` RCS × `₹0.40` + `300` voice mins × `₹3.50` = `₹3,110` before extras/taxes); missing rates displayed as pending/quote-required; zero-denominator analytics guard (*“No confirmed outcomes”*); no fabricated testimonials, logos, live metrics, or guaranteed SLAs.
   - **166-Route Scope Split:** 55 Website templates (`CV-001`–`CV-055`) in scope for this local build; 111 Product & Support screens (`CV-056`–`CV-166`) in the application backlog.

2. **`docs/Converlise-Website-Guide.pdf` (59 pages — Visual System & 55 Page Briefs)**
   - **Design System:** Cobalt `#1454F5`, Ink Navy `#0A1D43`, Slate `#425674`, Pale `#F2F6FF`, White `#FFFFFF`; local `DM Sans` (400 & 700) with `swap` and Devanagari fallback; `1,200 px` max content width, 12-column desktop grid, 4-column mobile grid with `20 px` margins, `8 px` spacing scale, `64/68 px` desktop H1, `38/43 px` mobile H1, `18/28 px` lead, `16/25 px` body, `150–220 ms` transitions respecting `prefers-reduced-motion`.
   - **Navigation & Layouts:** White sticky header (`Channels`, `Platform`, `Solutions`, `Pricing`, `Resources`, prominent `Try the demo`, `Talk to us` → `/contact`), structured 5-group footer (`Products`, `Solutions`, `Resources`, `Company`, `Policies`), private minimal layout for `/preferences/[token]` (`noindex`, zero sales nav/analytics).
   - **55 Template Briefs:** Page-by-page headings, leads, ordered sections, visual treatments, primary CTAs, and pre-release honesty checks (`CV-001` through `CV-055`).

3. **`docs/Converlise-Screen-Guide.pdf` (57 pages — Backlog & `/demo` Workspace Panels)**
   - Guides the five interactive workspace preview views inside `/demo?view=...`:
     - `dashboard` (`CV-063`): summary metrics, channel activity in separate units, outstanding tasks, recent IST timeline.
     - `inbox` (`CV-065`/`066`): assigned threads, channel filter, interleaved chat/call/internal-note timeline, 24h reply window, teammate assignment.
     - `contacts` (`CV-067`/`069`): masked numbers, permission evidence (source/purpose/channel/time), linked booking timeline.
     - `campaigns` (`CV-074`–`076`): channel mix, budget vs. spend in INR, outcome funnel, blocked/skipped counts.
     - `analytics` (`CV-106`): unique reach deduplication, separate channel totals, confirmed outcomes, cost per confirmed outcome.

---

## 2. Technical Architecture (`website/`)

- **Stack:** Next.js App Router, TypeScript (strict), Tailwind CSS v4 (or v3), local assets only, zero third-party API keys or trackers.
- **Brand & Assets:**
  - `public/brand/Converlise-Logo.svg` (`1930x408` viewBox) & `Converlise-Logo.png` fallback
  - `public/brand/favicon.svg`, `favicon-32.png`, `favicon-180.png`, `favicon-192.png`, `favicon-512.png`, `public/favicon.ico`, and `public/manifest.webmanifest`
  - `public/fonts/DMSans_400Regular.ttf`, `DMSans_700Bold.ttf`, `OFL.txt`
- **Data & Fixtures (`src/data/`):** Strongly typed TypeScript modules separating public website fixtures from the `/demo` workspace fixtures (never exposing raw planning JSON or internal IDs in UI copy).
- **SEO & Sitemap:** Per-page unique `<title>`, single `<h1>`, meta description, OpenGraph/Twitter tags, `SITE_ORIGIN` env var defaulting to `http://localhost:3000`, `noindex` on preview builds & `/preferences/[token]`, production `sitemap.ts` limited to approved public pages (excluding private preferences, draft legal notices, and unapproved claims).

---

## 3. Complete 55-Template Implementation Checklist

### Batch 1 — Pilot Templates (9)
| ID | Route | Example URL | Batch |
|---|---|---|---|
| CV-001 | `/` | `/` | Pilot |
| CV-003 | `/channels/whatsapp` | `/channels/whatsapp` | Pilot |
| CV-004 | `/channels/rcs` | `/channels/rcs` | Pilot |
| CV-005 | `/channels/voice` | `/channels/voice` | Pilot |
| CV-006 | `/demo` | `/demo` | Pilot |
| CV-009 | `/contact` | `/contact` | Pilot |
| CV-041 | `/legal/privacy` | `/legal/privacy` | Pilot |
| CV-042 | `/legal/terms` | `/legal/terms` | Pilot |
| CV-043 | `/legal/acceptable-use` | `/legal/acceptable-use` | Pilot |

### Batch 2 — Launch Templates (25)
| ID | Route | Example URL | Batch |
|---|---|---|---|
| CV-002 | `/platform` | `/platform` | Launch |
| CV-007 | `/pricing` | `/pricing` | Launch |
| CV-008 | `/tools/cost-estimator` | `/tools/cost-estimator` | Launch |
| CV-010 | `/enterprise` | `/enterprise` | Launch |
| CV-012 | `/platform/inbox` | `/platform/inbox` | Launch |
| CV-013 | `/platform/automation` | `/platform/automation` | Launch |
| CV-014 | `/platform/crm` | `/platform/crm` | Launch |
| CV-015 | `/platform/campaigns` | `/platform/campaigns` | Launch |
| CV-016 | `/platform/analytics` | `/platform/analytics` | Launch |
| CV-024 | `/solutions` | `/solutions` | Launch |
| CV-025 | `/solutions/real-estate` | `/solutions/real-estate` | Launch |
| CV-026 | `/solutions/education` | `/solutions/education` | Launch |
| CV-027 | `/solutions/ecommerce` | `/solutions/ecommerce` | Launch |
| CV-028 | `/solutions/automotive` | `/solutions/automotive` | Launch |
| CV-029 | `/solutions/agencies` | `/solutions/agencies` | Launch |
| CV-036 | `/integrations` | `/integrations` | Launch |
| CV-037 | `/integrations/[slug]` | `/integrations/sample-crm` | Launch |
| CV-038 | `/about` | `/about` | Launch |
| CV-039 | `/security` | `/security` | Launch |
| CV-040 | `/compliance` | `/compliance` | Launch |
| CV-044 | `/legal/refunds` | `/legal/refunds` | Launch |
| CV-045 | `/legal/dpa` | `/legal/dpa` | Launch |
| CV-046 | `/preferences/[token]` | `/preferences/demo` | Launch |
| CV-047 | `/blog` | `/blog` | Launch |
| CV-048 | `/blog/[slug]` | `/blog/callback-measurement` | Launch |

### Batch 3 — Expansion Templates (21)
| ID | Route | Example URL | Batch |
|---|---|---|---|
| CV-011 | `/partners` | `/partners` | Expansion |
| CV-017 | `/channels/whatsapp/templates` | `/channels/whatsapp/templates` | Expansion |
| CV-018 | `/channels/whatsapp/click-to-chat` | `/channels/whatsapp/click-to-chat` | Expansion |
| CV-019 | `/channels/rcs/rich-cards` | `/channels/rcs/rich-cards` | Expansion |
| CV-020 | `/channels/rcs/verification` | `/channels/rcs/verification` | Expansion |
| CV-021 | `/channels/voice/inbound` | `/channels/voice/inbound` | Expansion |
| CV-022 | `/channels/voice/outbound` | `/channels/voice/outbound` | Expansion |
| CV-023 | `/languages` | `/languages` | Expansion |
| CV-030 | `/solutions/small-business` | `/solutions/small-business` | Expansion |
| CV-031 | `/solutions/healthcare` | `/solutions/healthcare` | Expansion |
| CV-032 | `/solutions/financial-services` | `/solutions/financial-services` | Expansion |
| CV-033 | `/solutions/insurance` | `/solutions/insurance` | Expansion |
| CV-034 | `/solutions/recruitment` | `/solutions/recruitment` | Expansion |
| CV-035 | `/solutions/hospitality` | `/solutions/hospitality` | Expansion |
| CV-049 | `/guides` | `/guides` | Expansion |
| CV-050 | `/guides/[slug]` | `/guides/test-reminder` | Expansion |
| CV-051 | `/case-studies` | `/case-studies` | Expansion |
| CV-052 | `/case-studies/[slug]` | `/case-studies/sample-noida-site-visits` | Expansion |
| CV-053 | `/compare` | `/compare` | Expansion |
| CV-054 | `/compare/[slug]` | `/compare/whatsapp-vs-rcs` | Expansion |
| CV-055 | `/careers` | `/careers` | Expansion |
