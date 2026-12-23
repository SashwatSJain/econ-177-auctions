![Econ 177 Auction Lab](docs/readme/banner.png)

A web app for running economics experiments live in class. Students bid on their phones, and the instructor watches the results come in against the theory.

It is a classroom replication of Prof. Rod Garratt's auction experiments for Econ 177 at UC Santa Barbara.

![Next.js](https://img.shields.io/badge/Next.js-16-000000?style=flat) ![TypeScript](https://img.shields.io/badge/TypeScript-5-3178c6?style=flat) ![Supabase](https://img.shields.io/badge/Supabase-Postgres_and_Auth-1f7a54?style=flat) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-0f766e?style=flat)

## What it does

- **Six experiments**, from sealed-bid auctions to all-pay and common-value auctions.
- **Live instructor dashboard** with bids, winners, bid/value ratios and Nash equilibrium overlays.
- **Results for students**, each compared with the equilibrium prediction.
- **Attendance** by code word, with GPS set to off, optional or required.
- **Quarters.** Start a new one, export the old data to Excel and keep the archive.
- **Charts are hand-written SVG**, with no charting library.

## The experiments

### Experiment 1 — Sealed-Bid Auctions
Students submit bids across multiple rounds. The instructor dashboard shows all bids, per-round winners, bid/value ratios, and the Nash equilibrium prediction for each auction format.

Eight treatment variants:

| Treatment | Format | Bidders | Variant |
|-----------|--------|---------|---------|
| `second-2` | Second-price | 2 | Baseline |
| `second-5` | Second-price | 5 | Baseline |
| `second-2-reserve50` | Second-price | 2 | Reserve price $50 |
| `second-2-entry25` | Second-price | 2 | Entry fee $25 |
| `first-2` | First-price | 2 | Baseline |
| `first-5` | First-price | 5 | Baseline |
| `first-2-reserve50` | First-price | 2 | Reserve price $50 |
| `first-2-entry25` | First-price | 2 | Entry fee $25 |

### Experiment 2 — Risk Aversion
Students complete a certainty-equivalent elicitation task (9 indifference-probability questions). The instructor dashboard displays individual CRRA alpha estimates and a class-level aggregate histogram.

### Experiment 3 — Seller Reserve Price
Students play the role of a seller setting a reserve price in a second-price auction over 20 rounds. Four treatments vary bidder count (2 vs 5) and seller value (0 vs 30):

| Treatment | Bidders | Seller Value | Optimal Reserve |
|-----------|---------|--------------|-----------------|
| Exp 3.1   | 2       | 0            | $50             |
| Exp 3.2   | 5       | 0            | $50             |
| Exp 3.3   | 2       | 30           | $65             |
| Exp 3.4   | 5       | 30           | $65             |

The instructor dashboard includes:
- Per-round class averages for reserve price, profit, and sale rate
- Auto-zoomed charts so learning dynamics are clearly visible
- **"Show Together"** button on the Avg Reserve Price chart — overlays the paired treatment (3.1↔3.2 and 3.3↔3.4) on a single dual-line chart for side-by-side comparison
- Fullscreen chart view (Esc to close)
- Top/bottom earner stats per treatment
- Excel export

### Experiment 4 — Penny Jar (Common Value)
Students estimate the number of kernels in a jar, then bid in three sealed-bid common-value auctions against 2, 10, and 100 competing bidders. The instructor dashboard plots estimate vs. bid scatter with winner's curse analysis.

### Experiment 5 — Oil Well Auction
Students receive a private signal (half-value) and bid in a common-value oil well auction. Two variants:

| Variant | Signal Type |
|---------|-------------|
| `integer` | Half-values drawn as integers ($0 or $3) |
| `continuous` | Half-values drawn from a uniform distribution |

The instructor dashboard shows empirical bid CDFs overlaid against the Nash equilibrium CDF.

### Experiment 6 — All-Pay Auction
Students bid for a $100 bill in an all-pay auction — everyone pays their bid, but only the highest bidder wins. Three group sizes:

| Variant | Bidders |
|---------|---------|
| `/exp6/2` | 2 |
| `/exp6/5` | 5 |
| `/exp6/10` | 10 |

The instructor dashboard shows bid CDF distributions for each group size compared to the Nash equilibrium.

## Getting started

You need a Supabase project.

1. Run the SQL files in `supabase/` in the Supabase SQL editor: the schema files first (`schema.sql`, `attendance-schema.sql`, `beta-cv-auction-schema.sql`, `experiment3-schema.sql`, `experiment4-schema.sql`, `experiment6-schema.sql`, `risk-aversion-schema.sql`, `settings-schema.sql`), then `quarters-migration.sql`, then `quarter-fixes-migration.sql`.
2. Create `.env.local` with:

   ```
   NEXT_PUBLIC_SUPABASE_URL=
   NEXT_PUBLIC_SUPABASE_ANON_KEY=
   SUPABASE_SERVICE_ROLE_KEY=
   ```

3. Install and run:

   ```bash
   npm install
   npm run dev      # http://localhost:3000
   npm test
   ```

The instructor dashboard is at `/instructor` and needs a Supabase Auth user.

## Project layout

| Path | What is in it |
|---|---|
| `src/app/` | Student pages, instructor pages and API routes |
| `src/components/` | Experiment flows and dashboard charts |
| `src/lib/` | Auction settings, results and Supabase clients |
| `supabase/` | SQL schema files |

## More

- [All pages](docs/pages.md): student routes and the instructor dashboard
