# Track Boss

Car community site sourcing agent, **nationwide** (the mandate began in
NY / CT / NJ and went national in v2.1; 23 metros screened). Program: a private
motorsport country club with an attached for-sale residential and
garage-condominium component.

**Governing test:** the 1.30× DSCR covenant holds, value / retained cost is
above 1.0×, and equity IRR is positive. The 6.50% gross-basis yield-on-cost
test is retired as the governing hurdle and reported as a secondary line
(see `CLAUDE.md`, "The gross-basis YoC test is retired").

Say **`run track radar`** to execute a full cycle.

**Confidential.** Internal research: acquisition targets and underwriting.
Every model input is `ASSUMED` unless marked otherwise.

---

## Quick start

```bash
pip install pyyaml openpyxl reportlab formulas python-pptx
npm ci                                  # deck dependency (pptxgenjs)

python3 -m pytest -q                    # full suite, 298 tests (2026-12-20)
python3 build/build_workbook.py      --parcels data/sites_targets.csv --out dist/
python3 build/build_business_plan.py --parcels data/sites_targets.csv --out dist/
python3 build/build_memo.py          --parcels data/sites_targets.csv --rank 1 --out dist/
python3 build/deck/export_data.py && node build/deck/make_deck.js dist/deck.pptx
```

`data/parcels.example.csv` contains **five synthetic fixture rows** (`SYNTH-*`,
all marked `confidence: Assumed`). They exercise the funnel and are not sourced
parcels. The 15 target profiles are in `data/sites_targets.csv`; real intake
goes in `data/parcels.csv`.

---

## What it does

**Sources** land across active listings, off-market and distressed channels,
and county GIS — biased hard toward parcels with an inherited noise floor
(quarries, airfields, capped landfills, existing motorsport, closed golf
courses).

**Screens** through five gates. Gate 1 is hard knockouts — acreage, excluded
jurisdictions, setback, constrained land, slope, legal access. Gate 2 is the
real filter: noise and entitlement viability. Expect 80–90% mortality.

**Underwrites** in two stacks and solves, for every parcel, the *maximum
supportable land price* — the price at which yield on cost lands exactly on
6.50%. That figure belongs to the retired gross-basis test and is reported as
a secondary line beside the governing verdict.

**Stress-tests** it four ways: correlated scenario bundles, break-evens, a
driver tornado, and a Monte Carlo — plus an internal-consistency audit that
catches pro formas which cannot be true.

**Delivers** a 17-tab Excel workbook with live formulas and a one-page IC memo.

---

## The mandate

| | |
|---|---|
| YoC basis | Compute gross **and** net; gross YoC is a secondary line, not the governing test |
| Hold structure | Merchant build — condos and homesites both sold |
| Acreage | Hard reject < 250 ac · 250–350 flagged `SUB-SCALE` · 350–700 target |
| Drive time | 120 min ceiling, 90 min prize |
| Minimum DSCR | **1.30×** confirmed (2026-08-03) |
| Capital stack | **Partial** — DSCR confirmed; 60% LTC, 7.25% coupon and 25-yr amortization assumed |
| Geography | Nationwide (2026-08-05) |

---

## Current state — v2.0 base case (build/deck/data.json, 2026-08-20)

All figures are model outputs on `ASSUMED` inputs, benchmark-derived and
internally consistent, not verified comps.

Lead site **TP-01-EPCAL** at a **$14.0M assumed ask** (no listing; derived from
the 2018 CAT contract, $40M / 1,644 ac = $24.3k/ac; $14.0M / 620 ac = $22.6k/ac):

| | |
|---|---|
| Equity IRR / multiple | 8.8% / 2.49× (12 operating years) |
| Peak equity | $98.1M in year 4 |
| Min DSCR from conversion | 2.02× vs a 1.30× covenant |
| Value / retained cost | 1.21× at a 7.25% exit cap |
| Plausibility audit | 0 FAIL, 0 WARN, 10 OK |
| Scenarios clearing | upside and base; downside and severe fail the covenant |
| Site score | EPCAL 67.8 vs TP-06-PINAL-303 65.3 |
| Max land at the 6.50% gross YoC line (secondary) | −$5.65M |

Open risks that gate the lead site are in `data/risk_register.csv`: the CAT
litigation and appeal (RR-04) and runway PFAS (RR-02). See `CLAUDE.md` for the
full findings.

The retired gross-basis diagnostic still reports infeasible, which is expected
(it charges the retained club with the cost of the sold product):

```bash
python3 -c "from model.two_stack import load_config, feasibility_diagnostic; \
print(feasibility_diagnostic(load_config())['verdict'])"
```

---

## Agents

`parcel-scout` · `jurisdiction-router` · `site-physician` · `comp-analyst` ·
`underwriter` · `risk-marshal` · `deliverable-smith`

See `.claude/agents/`. Full specification in `docs/SPEC.md`; working rules in
`CLAUDE.md`.

---

## Tests

```bash
python3 -m pytest -q                      # everything; per-file list in CLAUDE.md "Commands"
```

The analytics suite leans on identities rather than golden numbers: an
ad-valorem tax must equal adding τ to the yield, sources must equal uses, an
amortizing note must retire to zero at term, and a Monte Carlo with every
driver pinned at neutral must reproduce the base case to the cent.

The second one exists because the Excel formulas and the Python model once
disagreed: the sheet derived members at stabilization as `cap × 85%` while
Python used the actual ramp count in that year. Same concept, ~10% different
NOI, and nothing else would have caught it.
