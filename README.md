# EcoPulse Equity — AI-Assisted Community Sustainability & Social Impact Planner

**Hackathon Track:** Take Off With GenXCode – Day 2 | Problem Statement #2: **AI for Social Impact and Sustainability**

EcoPulse Equity is a responsive, WCAG 2.2 AA–accessible web application that helps municipalities, NGOs, campus sustainability teams, and neighborhood cooperatives allocate limited climate budgets across sustainability initiatives—balancing **carbon abatement efficiency**, **water and green-job co-benefits**, and **social equity uplift** for heat-vulnerable and underserved communities.

---

## Key Features

- **Explainable Multi-Criteria AI Scoring (`src/domain/scoringEngine.ts`)**: Evaluates every initiative per \$10,000 invested across CO2e abatement, water conservation, local green jobs, household reach, and neighborhood equity need (0–100), generating human-readable ranking rationales instead of opaque scores.
- **Real-Time Budget & Equity Portfolio Optimizer (`src/domain/portfolioOptimizer.ts`)**: Interactive sliders for total budget (\$25k–\$2M), Social Equity Priority Weight (0%–100%), and planning horizon (1–10 years) dynamically rank, fund/defer projects, and compute cumulative multi-year impact trajectories.
- **Strategic AI Social Impact Brief (`src/domain/advisorEngine.ts` + `netlify/functions/impact-advisor.ts`)**: Synthesizes funded outcomes, equity-risk warnings, and UN SDG coverage (SDGs 6, 7, 11, 13, 15). Runs deterministically offline with optional serverless Cloud AI enrichment via a Netlify Function proxy (never exposing API keys to the client).
- **Interactive Data Visualization & Accessible Data Table (`src/components/planner/PortfolioChart.tsx`)**: Zero-dependency SVG impact trajectory chart paired with a keyboard-accessible HTML data table toggle.
- **Validated Community Proposal Form (`src/components/planner/InitiativeForm.tsx`)**: Sanitized input fields, inline accessible error messaging, and instant portfolio re-optimization.
- **Injection-Safe CSV Export (`src/domain/csvExport.ts`)**: Generates RFC 4180 CSV reports with spreadsheet formula-injection neutralization.
- **Light, Dark, and System Theme Support (`src/hooks/useTheme.ts`)**: Honors `prefers-color-scheme` and `prefers-reduced-motion` while maintaining ≥ 4.5:1 text contrast.

---

## Tech Stack

- **Frontend:** React 19, TypeScript (strict mode), Vite
- **Serverless Proxy:** Netlify Functions (Web Standard `Request`/`Response`)
- **Quality & Formatting:** ESLint (`strictTypeChecked`, `jsx-a11y`, `react-hooks`), Prettier
- **Testing & Accessibility Verification:** Vitest, React Testing Library, User Event, `axe-core`, `@vitest/coverage-v8`

---

## Project Structure

```text
├── .env.example
├── .gitignore
├── .prettierrc.json
├── eslint.config.js
├── index.html
├── LICENSE
├── netlify.toml
├── package.json
├── tsconfig.json
├── tsconfig.node.json
├── vite.config.ts
├── vitest.config.ts
├── public/
│   ├── favicon.svg
│   └── robots.txt
├── netlify/
│   └── functions/
│       └── impact-advisor.ts
└── src/
    ├── App.tsx
    ├── main.tsx
    ├── components/
    │   ├── layout/
    │   ├── planner/
    │   └── ui/
    ├── constants/
    ├── domain/
    ├── hooks/
    ├── services/
    ├── styles/
    ├── tests/
    ├── types/
    └── utils/
```

---

## Installation & Local Setup

```bash
npm install
cp .env.example .env
npm run dev
```

Open the local Vite URL printed in your terminal (typically `http://localhost:5173`).

> **Note:** No API key is required to run EcoPulse Equity. All scoring, portfolio optimization, and local explainable AI briefs operate deterministically in the browser. To enable optional Cloud AI synthesis through the Netlify Function proxy, configure `AI_API_KEY` on Netlify (never prefix server secrets with `VITE_`).

---

## Verification Scripts

```bash
npm run typecheck      # Strict TypeScript validation
npm run lint           # Zero-warning ESLint + jsx-a11y check
npm run format:check   # Prettier formatting check
npm run test           # Unit, integration, serverless, and axe-core tests
npm run test:coverage  # V8 coverage report
npm run build          # Production TypeScript + Vite bundle
npm run check          # Runs all checks sequentially
```

---

## Security & Accessibility Notes

- **Security:** All text and numeric inputs are sanitized (`src/utils/sanitize.ts`); JSON parsing blocks prototype-pollution keys (`__proto__`, `constructor`, `prototype`); CSV export neutralizes formula triggers (`=`, `+`, `-`, `@`); zero usage of `dangerouslySetInnerHTML`, `innerHTML`, or `eval`; `netlify.toml` enforces strict CSP, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy`, and `Permissions-Policy`.
- **Accessibility (WCAG 2.2 AA):** Semantic landmarks (`header`, `nav`, `main`, `section`, `footer`), skip-to-content link, visible `:focus-visible` outlines, explicit `<label>` and `aria-describedby` associations, `aria-live="polite"` announcements, companion data table for SVG chart, and `prefers-reduced-motion` support.

---

## Deployment on Netlify

1. Push this repository to GitHub.
2. Import the repository into Netlify (Build command: `npm run build`, Publish directory: `dist`, Functions directory: `netlify/functions` — configured automatically via `netlify.toml`).
3. _(Optional)_ In **Site configuration → Environment variables**, set `AI_API_KEY`, `AI_API_BASE_URL`, and `AI_MODEL` for optional Cloud AI narrative enrichment.

---

## How This Meets the Problem Statement and Judging Criteria

1. **Problem Statement Alignment (AI for Social Impact & Sustainability):** Directly empowers local planners and communities to balance carbon reduction, water resilience, green job creation, and equitable investment in vulnerable neighborhoods, mapped to UN SDGs 6, 7, 11, 13, and 15.
2. **Code Quality:** Modular architecture separating pure domain engines (`src/domain`), validation/sanitization (`src/utils`), custom hooks (`src/hooks`), and reusable accessible UI primitives (`src/components/ui`), enforced with strict TypeScript, ESLint (`max-warnings 0`), and Prettier.
3. **Security:** Input validation, prototype-pollution-safe JSON parsing, CSV formula-injection protection, server-only API key isolation via Netlify Functions, strict security headers in `netlify.toml`, and zero `npm audit` vulnerabilities.
4. **Efficiency:** Zero heavy third-party charting or UI libraries, lazy-loaded modal code splitting, immutable asset caching, and minimal production bundle size.
5. **Testing:** Comprehensive Vitest suite covering scoring math, portfolio optimization, sanitization, CSV security, Netlify function validation, and end-to-end UI flows.
6. **Accessibility:** Verified against WCAG 2.2 AA using `axe-core` automated audits, keyboard-only interaction tests, high-contrast dual themes, and headless Chrome DOM/contrast verification.

---

## Verified Local Audit Snapshot

- **TypeScript (`npm run typecheck`):** 0 errors (`strict`, `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`)
- **ESLint (`npm run lint`):** 0 errors, 0 warnings (`--max-warnings 0`, `strictTypeChecked`, `jsx-a11y`)
- **Prettier (`npm run format:check`):** 100% formatted
- **Vitest + Coverage (`npm run test:coverage`):** 8/8 test files, 26/26 tests passed; 94.00% statements, 93.77% lines, 95.26% functions, 80.32% branches
- **Dependency Audit (`npm audit --audit-level=moderate`):** 0 vulnerabilities
- **Production Bundle (`npm run build`):** Built in 275ms (`dist/assets/index-*.js` 83.13 kB gzipped, lazy `MethodologyModal` chunk 1.00 kB gzipped, CSS 2.88 kB gzipped)
- **Headless Chrome + `axe-core` WCAG 2.2 AA (Light & Dark themes):** 0 violations (27 rules passed in each theme), 0 console errors, 0 failed network requests, 0 horizontal overflow on 1280px desktop and 375px mobile
