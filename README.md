# Converlise Website

**Product By Xarwiz Technologies LLP**  
*“Personalise Every Hello with Converlise.”*

This directory contains the responsive Next.js App Router frontend for **Converlise**, implementing all **55 Website route templates (`CV-001` through `CV-055`)** plus the interactive Noida 3 BHK multi-channel demo and five sample workspace panels (`/demo?view=dashboard|inbox|contacts|campaigns|analytics`).

## Folder Structure

- `website/`: Next.js 16 App Router, TypeScript, Tailwind CSS v4, and Framer Motion (`MotionConfig reducedMotion="user"`) frontend
- `brand/`: Extracted Converlise logo (`Converlise-Logo.svg`, `Converlise-Logo.png`) and favicons (`favicon.svg`, `favicon.ico`, `favicon-32.png`, `favicon-180.png`, `favicon-192.png`, `favicon-512.png`)
- `fonts/`: Local `DMSans_400Regular.ttf`, `DMSans_700Bold.ttf`, and `OFL.txt`
- `docs/`: Reference specification PDFs (`Converlise-Platform-Blueprint.pdf`, `Converlise-Website-Guide.pdf`, `Converlise-Screen-Guide.pdf`)
- `IMPLEMENTATION-PLAN.md`: Initial PDF analysis and build plan
- `ROUTE-COVERAGE.md`: 55-template checklist and QA report

## Design & Brand Color Alignment

- Color system derived directly from the Converlise mark (`#1454F5` Electric Cobalt and `#0A1D43` Ink Navy) blended with Sapphire (`#1D6BFF`), Clear Sky (`#0EA5E9` / `#38BDF8`), and Pale Ice (`#F2F6FF`), alongside semantic emerald status accents.
- Enforces zero em dashes (`—`) across source code, SVG/manifest assets, and rendered HTML, full keyboard and screen-reader navigation, `44 px` minimum touch targets, `1,200 px` desktop grid, and `prefers-reduced-motion: reduce` support.

## Run Commands

```bash
cd website
npm install
npm run dev          # Development server at http://localhost:3000
```

To run the production build locally:

```bash
cd website
npx tsc --noEmit
npm run lint
npm run build
npx next start -p 3010
```

Environment variables (optional):
- `NEXT_PUBLIC_SITE_ORIGIN` / `SITE_ORIGIN`: Defaults to `http://localhost:3000`
- `NEXT_PUBLIC_PREVIEW_BUILD`: Defaults to preview `noindex`; set to `"false"` only when approved for production indexing.

## Local Assets & Attribution

- Brand artwork (`Converlise-Logo.png` 1930×408 and cropped smile marks) was extracted from `Converlise-Platform-Blueprint.pdf` and wrapped in `Converlise-Logo.svg` (`viewBox="0 0 1930 408"`).
- `DMSans_400Regular.ttf`, `DMSans_700Bold.ttf`, and `OFL.txt` are bundled locally inside `website/public/fonts/`.

## Known Limitations & Approvals Required for Production

1. **No Live Messaging, Calls, or Payments:** All WhatsApp, RCS, AI voice, CRM, and workspace panels in `/demo` use fictional Noida data (`Aarav Sharma`, `BK-NOIDA-1104`). Contact submissions remain in component memory (`"Preview only. Nothing was sent."`).
2. **Illustrative Pricing:** Starter/Growth/Enterprise plan fees and unit rates (`₹0.90` WA, `₹0.40` RCS, `₹3.50` Voice) in `/pricing` and `/tools/cost-estimator` are fictional inputs pending finance approval and signed India supplier rate cards.
3. **Draft Legal Policies:** `/legal/privacy`, `/legal/terms`, `/legal/acceptable-use`, `/legal/refunds`, and `/legal/dpa` are marked **Draft: Requires Legal Review** and excluded from the production sitemap until counsel signs off on Xarwiz Technologies LLP entity details, DPDP commencement dates, retention windows, and subprocessor lists.
4. **Provider & Language Verification:** RCS India network coverage, voice provider agreements, TRAI TCCCPR declarations, and Hindi/Hinglish voice recordings require live sandbox testing before removing preview disclaimers.
5. **Case Studies & Leadership:** `/case-studies` and `/about` team details contain no invented customer endorsements or fabricated statistics; replace only with written customer/leadership approval.
6. **Headless Chrome Verification:** `chrome_devtools` MCP was unavailable without an attached desktop Chrome `DevToolsActivePort`, so browser checks executed cleanly against headless Google Chrome via `playwright-core`.
