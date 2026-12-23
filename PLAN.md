# PLAN.md: Virtual HCP Studio build plan

Client-ready demo for the Biogen Customer Market Insights team. The source of truth for content is `CONTEXT.md`, the build instructions are in `PROMPT.md`, and the extracted theme is in `DESIGN_NOTES.md`.

## Stack
React 18 · Vite 6 · TypeScript (strict) · Tailwind CSS 3 (with a `tailwind.config.ts`, as PROMPT.md asks) · React Router 6 · Recharts 3 · lucide-react · framer-motion (subtle transitions only) · Zustand (shared study state, persisted to localStorage; **Reset demo** clears it). No backend, no API keys. `vercel.json` has an SPA rewrite.

## Routes (one per tab, plus sub-views)
| Tab | Route(s) |
|---|---|
| 1 Setup | `/setup` (study list) · `/setup/objective` (objective form + research plan) · `/setup/sources` (knowledge base) |
| 2 Questionnaire | `/questionnaire` |
| 3 Panel & Interviews | `/panel` (quota, generation, persona grid, drawer, diversity) · `/panel/interviews` (fieldwork + interview viewer) |
| 4 QA Review | `/qa` |
| 5 Insights & Validation | `/insights` · `/insights/validation` |
| 6 Report & Audit | `/report` |

`/` redirects to `/setup`. Pages are lazy-loaded so each tab is its own chunk.

## Data files (`src/data`, plus generators in `src/lib`)
- `config/brand.ts`: the `BRAND` constant (name, partner line, tagline, logo path).
- `study.ts`: studies, countries, therapy classes, TPP, research-plan themes per study type, and the Patient Journey sample study.
- `sources.ts`: the 14 knowledge sources (CONTEXT §10.2).
- `questionnaire.ts`: all 26 ATU questions (type, static/dynamic, branch logic, country variants, source chips) plus the Patient Journey set.
- `personas.ts`: 300 personas from a **seeded PRNG** (mulberry32) using the §10.4 quotas, plus 9 hand-written featured personas with full 4-brain detail and a 30-persona Swiss panel (shown only when CH is on).
- `responses.ts`: a per-respondent answer dataset built by **quota assignment**: latent scores, sorted, then exact quotas. Unfiltered aggregates hit CONTEXT §10.7 exactly; filters recompute from rows, so segments differ in plausible ways.
- `interviews.ts`: 6 featured transcripts (DE-014 from §10.5 plus 5 more).
- `qa.ts`, `results.ts` (themes, quotes, country and marketing signals), `validation.ts` (§10.8).
- `lib/aggregate.ts`: filter-aware selectors for every chart and KPI. `lib/csv.ts`: client-side CSV export.

## Components (`src/components`)
- **UI primitives:** Button, Badge, Tooltip, SourceChip, ConfidenceBadge, Toggle, Checkbox chip, Segmented control, Select, Drawer, Modal, Toast, SectionHeader, StatTile, ChartCard (with Chart/Table toggle), EmptyState, AIWorking (step-text loader), ProgressBar, CountryFlag (inline SVG).
- **Layout:** AppHeader (brand row + CapeStart-style pill-nav stepper + QA badge + settings menu with Reset), AppFooter, PageHeader, SubNav, PageFooterNav (Back / Next).
- **Domain:** PersonaCard and PersonaDrawer (4 brains + Layer 2 toggle) in `components/persona`.
- **Charts:** in `components/charts`: InsightCharts, ValidationCharts, TargetBars, MiniBars and ChartTooltip.
- **Page-specific pieces** live in their page file: question row, logic view, transcript player, review queue, run strip, audit trail and report document.

## Chart palette (validated with the dataviz validator: all checks pass, light surface)
Categorical, fixed order: `#148BFF` blue · `#FF5C35` orange · `#009B7D` aqua · `#6A4CE2` violet.
- **Countries:** DE blue · JP orange · IN aqua · CH violet (passes all-pairs, since filters can make any two adjacent).
- **Therapy classes:** Intrathecal blue · Daily oral aqua · One-time gene therapy violet · Drug X orange.
- **Ordinal ramps:** reimbursement 50% → 100% `#7DBBFF → #0B6FD6`; runs 1–4 `#7DBBFF, #3F9CFF, #0F6FD1, #0A4E96`.
- Text never takes the series colour. Every chart has a table view.

## Decisions (confirmed with the user, or made sensibly and recorded here)
1. **Intent KPI (confirmed):** labelled **"Likely to prescribe (5–7) = 46%"**, not "top-2-box". With means of 4.9 / 4.3 / 4.6, a 6–7 share of 46% is impossible; 5+ is also the Q12b threshold. The real top-2-box (about 27%) appears in the intent chart's table.
2. **Ratio advisor (confirmed):** the headline is the 10:1 rule (overall 83% ≥ 80%). Underneath, a per-country plan: DE 10 · JP 20 (79% < 80%, override) · IN 10, giving a **next wave of 300 : 40 (≈ 7.5:1 blended)**. The threshold is adjustable, and the plan recomputes.
3. **No git (confirmed):** no repository is created.
4. **Completion rate 96%** = interviews that passed automated QA on the first pass (288 / 300). The 12 flagged ones go to human review, which matches the QA tab.
5. **Answers-stored counter** is computed from the generated dataset: one record per answered question. The dual-scale Q16 is one record that holds both values. The counter therefore equals the row count of the long-format CSV: **6,416** (18–24 per respondent, about 21.4 on average). It is not the illustrative 7,412 in §9; branch logic skips questions, so that number can't be reached with 26 questions and 300 respondents.
6. **Spearman ρ = 0.82** is computed live from the rank table. The real-study shares include two ties, because untied ranks of 8 items can only give 0.81 or 0.83. Top-5 overlap is 4/5. Story: virtual personas over-weight real-world evidence (rank 5 vs 8) and under-weight monitoring (8 vs 6), the "textbook vs practice" gap that Layer 2 targets.
7. **Switzerland** adds a small 30-persona panel (directional only, no hold-out benchmark). Turning it on adds CH sources, quota, personas, fieldwork bar, insights filters and a country card.
8. **Countries and specialties** in Setup scope the active panel everywhere downstream; all counts are computed, never hard-coded. Panel size per country is shown read-only (fixed at 100 for the demo dataset).
9. **Pre-seeded state:**
   - The questionnaire, panel, fieldwork and results exist from the start, so any tab can be shown cold.
   - The research plan starts un-generated, so the Setup flow can be shown live.
   - QA starts with 8 flags approved and 4 pending (the 4 CONTEXT examples). Following the AI recommendations ends at **9 approved · 3 re-run**.
   - Generation animations replay when their buttons are clicked.
10. **QA re-runs** show a corrected answer. Edit counts as approved (edited). Reject excludes the answer and is counted separately.
11. **Patient Journey** is covered by a selectable study type, which switches the research-plan themes, plus the completed sample study on the home list. That study opens in a read-only summary drawer with the PJ questionnaire and headline findings.
12. **Flags** are inline SVG (Windows can't render flag emoji). Country variants show the original-language wording (DE/JA) with an English back-translation.
13. **No brand drug names** anywhere in UI or data; competitors appear by class only; personas have IDs only; every result surface carries "Synthetic". Verified by grep before hand-off.
14. The **stepper** marks steps by position in the guided flow. Tabs stay freely clickable.
15. **The DE-014 transcript** keeps every turn from §10.5 but shows the Q8a follow-up ("asked because Q8 = 4") **before** Q9 instead of after it. That way the playback matches the questionnaire logic shown on Tab 2 (Q8 → Q8a → Q9). All six transcripts follow questionnaire order.

## Build order
1. Theme extraction → `DESIGN_NOTES.md` ✓
2. Scaffold (Vite, TS, Tailwind tokens, router, store, layout) ✓
3. Data layer and generators, with a verification script (`npm run verify:data`) that asserts the §10.7 aggregates ✓
4. Tabs in priority order: Setup → Questionnaire → Panel & Interviews → QA → Insights & Validation → Report & Audit ✓
5. `README.md`, `DEMO_SCRIPT.md` ✓
6. `npm run build` (zero warnings), grep the content rules, then screenshot every tab at 1440px and fix what's wrong ✓

## Status at hand-off
- **Type check and build:** `npm run build` type-checks and builds with no warnings.
- **Data checks:** `npm run verify:data` passes 390 of 390 checks.
- **Content rules:** grepping `src`, `index.html`, `public` and `dist` for brand drug names and "weekly" finds nothing.
- **Screenshots:** every tab was captured at 1440 px with no console errors or warnings. They are in `docs/screenshots/`.
- **Interactions exercised:**
  - the Layer 2 toggle in the drawer (86% High ↔ 61% Medium);
  - the QA re-run, which updates the counts, the nav badge and the toast;
  - the Insights country filter (excluding Japan gives n = 200, and every chart recomputes);
  - interview playback, including Skip animation;
  - the ratio-advisor threshold.
- **Not built (by design):**
  - PowerPoint export is a "Coming soon" tooltip.
  - The multi-LLM agreement check is shown as Planned.
  - Diseases other than SMA are previews.
  - Upload / Connect is simulated.
