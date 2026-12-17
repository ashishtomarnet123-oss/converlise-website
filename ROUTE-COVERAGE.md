# Converlise Website — Route Coverage & QA Report

**Product By Xarwiz Technologies LLP**  
**Scope:** All 55 Website Route Templates (`CV-001` through `CV-055`)  
**Preview URL:** `http://localhost:3010`  

---

## Verification Summary

- **TypeScript (`npx tsc --noEmit`):** Passed (0 errors)
- **ESLint (`npm run lint`):** Passed (0 errors; 4 `<img>` advisory warnings for static SVG/PNG brand marks)
- **Production Build (`npm run build`):** Passed (61 static/SSG routes generated cleanly)
- **55-Route HTTP & SEO Crawl:** 55/55 returned HTTP `200`, exactly one `<h1>`, unique `<title>`, unique `<meta name="description">`, zero leaked `CV-0xx` IDs, zero literal `[slug]`/`[token]` brackets.
- **Asset Verification:** 13/13 assets returned HTTP `200` (`/favicon.ico`, `/brand/favicon.svg`, `favicon-32.png`, `favicon-180.png`, `favicon-192.png`, `favicon-512.png`, `Converlise-Logo.svg`, `Converlise-Logo.png`, `DMSans_400Regular.ttf`, `DMSans_700Bold.ttf`, `/manifest.webmanifest`, `/robots.txt`, `/sitemap.xml`).
- **404 Checks:** Unknown dynamic slugs (`/integrations/nonexistent-slug`, `/blog/missing-post`, `/guides/missing-guide`, `/case-studies/missing`, `/compare/missing`, `/preferences/invalid-token-999`) returned HTTP `404`.
- **Headless Google Chrome QA (360, 390, 768, 1024, 1440 px):**
  - 0 console errors, 0 failed HTTP requests, 0 external network calls, 0 horizontal overflows, 0 broken images.
  - Header `Channels` dropdown Escape & focus return verified.
  - `/demo`: RCS permission block, River Park carry-over, unsupported & unknown device states, single booking `BK-NOIDA-1104`, duplicate-click guard, Inbox sync, and zero-outcome Analytics guard verified.
  - `/tools/cost-estimator`: `₹3,110` default verified (`₹1,000 + 1000×₹0.90 + 400×₹0.40 + 300×₹3.50`), negative & fractional inline errors verified, reset verified.
  - `/contact`: empty/callback-phone validation and `"Preview only. Nothing was sent."` confirmation verified.
  - `/preferences/demo`: minimal private layout (no marketing nav), `+91 98XXX XX412`, Stop all, and expired-link toggle verified.
- **Skipped Check Note:** The MCP `chrome_devtools` subagent could not attach to a user-opened desktop Chrome (`DevToolsActivePort` absent); equivalent browser verification was executed via headless Google Chrome (`playwright-core`).

---

## Complete 55-Template Checklist

### Batch 1 — Pilot Templates (9)
| ID | Route | Example URL | Status | QA Result |
|---|---|---|---|---|
| CV-001 | `/` | `/` | Built | Pass (200, Chrome 360–1440, hero tabs & dropdown verified) |
| CV-003 | `/channels/whatsapp` | `/channels/whatsapp` | Built | Pass (200, Chrome 360–1440) |
| CV-004 | `/channels/rcs` | `/channels/rcs` | Built | Pass (200, Chrome 360–1440) |
| CV-005 | `/channels/voice` | `/channels/voice` | Built | Pass (200, Chrome 360–1440) |
| CV-006 | `/demo` | `/demo` | Built | Pass (200, Chrome 360–1440, all interactive branches & 5 views verified) |
| CV-009 | `/contact` | `/contact` | Built | Pass (200, Chrome 360–1440, validation & local preview verified) |
| CV-041 | `/legal/privacy` | `/legal/privacy` | Built | Pass (200, draft banner & noindex verified) |
| CV-042 | `/legal/terms` | `/legal/terms` | Built | Pass (200, draft banner & noindex verified) |
| CV-043 | `/legal/acceptable-use` | `/legal/acceptable-use` | Built | Pass (200, draft banner & noindex verified) |

### Batch 2 — Launch Templates (25)
| ID | Route | Example URL | Status | QA Result |
|---|---|---|---|---|
| CV-002 | `/platform` | `/platform` | Built | Pass (200, SEO & 1×H1 verified) |
| CV-007 | `/pricing` | `/pricing` | Built | Pass (200, Chrome 360–1440 verified) |
| CV-008 | `/tools/cost-estimator` | `/tools/cost-estimator` | Built | Pass (200, Chrome 360–1440, ₹3,110 & validation verified) |
| CV-010 | `/enterprise` | `/enterprise` | Built | Pass (200, SEO & 1×H1 verified) |
| CV-012 | `/platform/inbox` | `/platform/inbox` | Built | Pass (200, SEO & 1×H1 verified) |
| CV-013 | `/platform/automation` | `/platform/automation` | Built | Pass (200, SEO & 1×H1 verified) |
| CV-014 | `/platform/crm` | `/platform/crm` | Built | Pass (200, SEO & 1×H1 verified) |
| CV-015 | `/platform/campaigns` | `/platform/campaigns` | Built | Pass (200, SEO & 1×H1 verified) |
| CV-016 | `/platform/analytics` | `/platform/analytics` | Built | Pass (200, SEO & 1×H1 verified) |
| CV-024 | `/solutions` | `/solutions` | Built | Pass (200, SEO & 1×H1 verified) |
| CV-025 | `/solutions/real-estate` | `/solutions/real-estate` | Built | Pass (200, SEO & 1×H1 verified) |
| CV-026 | `/solutions/education` | `/solutions/education` | Built | Pass (200, SEO & 1×H1 verified) |
| CV-027 | `/solutions/ecommerce` | `/solutions/ecommerce` | Built | Pass (200, SEO & 1×H1 verified) |
| CV-028 | `/solutions/automotive` | `/solutions/automotive` | Built | Pass (200, SEO & 1×H1 verified) |
| CV-029 | `/solutions/agencies` | `/solutions/agencies` | Built | Pass (200, SEO & 1×H1 verified) |
| CV-036 | `/integrations` | `/integrations` | Built | Pass (200, SEO & 1×H1 verified) |
| CV-037 | `/integrations/[slug]` | `/integrations/sample-crm` | Built | Pass (200, unknown slug returns 404) |
| CV-038 | `/about` | `/about` | Built | Pass (200, Xarwiz Technologies LLP attribution verified) |
| CV-039 | `/security` | `/security` | Built | Pass (200, SEO & 1×H1 verified) |
| CV-040 | `/compliance` | `/compliance` | Built | Pass (200, SEO & 1×H1 verified) |
| CV-044 | `/legal/refunds` | `/legal/refunds` | Built | Pass (200, draft banner & noindex verified) |
| CV-045 | `/legal/dpa` | `/legal/dpa` | Built | Pass (200, draft banner & noindex verified) |
| CV-046 | `/preferences/[token]` | `/preferences/demo` | Built | Pass (200, Chrome 360–1440, private layout & Stop-all verified; unknown token 404) |
| CV-047 | `/blog` | `/blog` | Built | Pass (200, SEO & 1×H1 verified) |
| CV-048 | `/blog/[slug]` | `/blog/callback-measurement` | Built | Pass (200, unknown slug returns 404) |

### Batch 3 — Expansion Templates (21)
| ID | Route | Example URL | Status | QA Result |
|---|---|---|---|---|
| CV-011 | `/partners` | `/partners` | Built | Pass (200, SEO & 1×H1 verified) |
| CV-017 | `/channels/whatsapp/templates` | `/channels/whatsapp/templates` | Built | Pass (200, SEO & 1×H1 verified) |
| CV-018 | `/channels/whatsapp/click-to-chat` | `/channels/whatsapp/click-to-chat` | Built | Pass (200, SEO & 1×H1 verified) |
| CV-019 | `/channels/rcs/rich-cards` | `/channels/rcs/rich-cards` | Built | Pass (200, SEO & 1×H1 verified) |
| CV-020 | `/channels/rcs/verification` | `/channels/rcs/verification` | Built | Pass (200, SEO & 1×H1 verified) |
| CV-021 | `/channels/voice/inbound` | `/channels/voice/inbound` | Built | Pass (200, SEO & 1×H1 verified) |
| CV-022 | `/channels/voice/outbound` | `/channels/voice/outbound` | Built | Pass (200, SEO & 1×H1 verified) |
| CV-023 | `/languages` | `/languages` | Built | Pass (200, Hindi Devanagari & Hinglish verified) |
| CV-030 | `/solutions/small-business` | `/solutions/small-business` | Built | Pass (200, SEO & 1×H1 verified) |
| CV-031 | `/solutions/healthcare` | `/solutions/healthcare` | Built | Pass (200, SEO & 1×H1 verified) |
| CV-032 | `/solutions/financial-services` | `/solutions/financial-services` | Built | Pass (200, SEO & 1×H1 verified) |
| CV-033 | `/solutions/insurance` | `/solutions/insurance` | Built | Pass (200, SEO & 1×H1 verified) |
| CV-034 | `/solutions/recruitment` | `/solutions/recruitment` | Built | Pass (200, SEO & 1×H1 verified) |
| CV-035 | `/solutions/hospitality` | `/solutions/hospitality` | Built | Pass (200, SEO & 1×H1 verified) |
| CV-049 | `/guides` | `/guides` | Built | Pass (200, SEO & 1×H1 verified) |
| CV-050 | `/guides/[slug]` | `/guides/test-reminder` | Built | Pass (200, unknown slug returns 404) |
| CV-051 | `/case-studies` | `/case-studies` | Built | Pass (200, fictional preview & noindex verified) |
| CV-052 | `/case-studies/[slug]` | `/case-studies/sample-noida-site-visits` | Built | Pass (200, unknown slug returns 404) |
| CV-053 | `/compare` | `/compare` | Built | Pass (200, SEO & 1×H1 verified) |
| CV-054 | `/compare/[slug]` | `/compare/whatsapp-vs-rcs` | Built | Pass (200, unknown slug returns 404) |
| CV-055 | `/careers` | `/careers` | Built | Pass (200, honest no-openings state verified) |
