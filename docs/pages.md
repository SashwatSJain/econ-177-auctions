# Pages

Back to the [README](../README.md).

## Student Pages

| Route | Description |
|-------|-------------|
| `/` | Home — experiment selection tabs (Exp 1–6) |
| `/exp1/[type]` | Sealed-bid auction (8 treatment variants) |
| `/exp2` | Risk aversion elicitation |
| `/exp3` | Seller reserve price auction |
| `/exp4` | Penny jar common-value auction |
| `/exp5/[variant]` | Oil well auction |
| `/exp6/[numBidders]` | All-pay auction |
| `/results` | Personal results and Nash equilibrium comparisons |
| `/class-results` | Aggregate class data visualizations |
| `/attendance` | Class attendance sign-in (GPS + code word) |
| `/export` | Download personal experiment data (CSV/JSON) |

## Instructor Dashboard

Route: `/instructor` (requires Supabase auth)

- **Exp 1–6 dashboards** — real-time charts, Nash overlays, bid/CDF distributions
- **Participation tracker** — student-by-student matrix of which experiments each student completed
- **Attendance log** — timestamped records with GPS verification, filterable by date and perm number
- **Class schedule settings** — configure meeting times and infer class dates from submission patterns
- **Quarter management** — create new quarter, bulk data export, data reset
