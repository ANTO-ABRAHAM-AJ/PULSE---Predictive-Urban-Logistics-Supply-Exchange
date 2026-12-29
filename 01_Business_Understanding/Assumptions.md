# PULSE — Assumptions Log

**Status:** final (v1.0). Written before the data generator and extended in
Phases 10–11 (O-08, O-09, E-04 to E-08). Every rule the synthetic city follows
is listed here. Numeric values live in `config/`;
this file explains *why* each value exists and where it is used.

**How to use this file**
- Each assumption has an ID (e.g. `D-03`). Code comments and docs refer to it by ID.
- Values marked *illustrative* are reasonable placeholders, not market data.
  They are calibrated in Stage 5 and stress-tested in Phase 11.
- If an assumption changes, update it here **first**, then the config.

---

## 1. Marketplace model

| ID | Assumption | Rationale |
|----|-----------|-----------|
| M-01 | PULSE is one super-app operator running mobility and food delivery on a shared partner pool. | The locked business model; makes shared-supply allocation a real decision. |
| M-02 | Two partner types: **two-wheeler** (mobility + food) and **four-wheeler cab** (mobility only). | Eligibility becomes an explicit optimization constraint. |
| M-03 | Two-wheeler mobility means bike-taxi rides. This is a modeling assumption, not a statement about current Karnataka regulation. | Keeps the shared-pool trade-off; flagged so it isn't read as a market claim. |
| M-04 | Partners serve one service at a time and are assigned per planning period. | Matches the LP's period-level decision. |
| M-05 | A ride request can be served by either vehicle type; the fare depends on the vehicle that is dispatched. Real customers choose bike or cab up front — this simplification is deliberate. | Keeps mobility a single service, exactly as the optimizer models it. |

## 2. City, zones and travel

| ID | Assumption | Rationale |
|----|-----------|-----------|
| C-01 | The city is **Bengaluru**, split into ~24 operating zones built from well-known localities. | Real geography recruiters recognize; small enough to optimize and explain. |
| C-02 | Each zone has one type: `office`, `residential`, `mixed`, `restaurant_cluster`, or `transit_hub`. | Zone type drives demand shape (§4). |
| C-03 | Zone geometry comes from public boundary data (ward/locality boundaries); zones are clusters of these. Exact source is recorded in `03_Data_Engineering/Data_Generation_Framework.md`. | Real shapes for the Power BI maps. |
| C-04 | Road distance = straight-line distance between zone centroids × **1.4** detour factor (*illustrative*). | Simple, transparent proxy without a routing engine. |
| C-05 | Average speed depends on hour: **15 km/h** at peak (8–11, 17–21 weekdays), **25 km/h** otherwise (*illustrative*). | Bengaluru peak congestion matters for ETAs and repositioning reach. |
| C-06 | Repositioning is allowed only if travel time ≤ **20 minutes** (τ), so reach shrinks at peak. *Implemented in the optimizer as a 12 km move limit (see `10_Optimization/01`).* | Replaces the toy's fixed 4 km limit with a time-based rule. |
| C-07 | Kempegowda Airport is beyond repositioning reach of every other zone, so its supply must come from partners already there or incentives. | Real-city equivalent of the toy's isolated Zone E; a deliberate bottleneck for Phase 10B/11. |
| C-08 | **Restaurants**: 1,035 across zones (120 per restaurant cluster down to 10 per transit hub), each with a cuisine and a lognormal popularity, so a few restaurants take most orders. | Needed for `Dim_Restaurant`; restaurant concentration drives food pressure. |
| C-09 | **Customers**: ~60,000, split across zones by demand; lognormal activity, so a minority of customers generate most rides and orders. | Needed for `Dim_Customer`; realistic repeat behaviour. |

Zone list (24 zones; ids and approximate centroids in `config/bengaluru/zones.yaml`):

| Type | Zones |
|------|-------|
| office | Whitefield, Manyata Tech Park, Electronic City, Bellandur–ORR, CBD (MG Road) |
| restaurant_cluster | Koramangala, Indiranagar, HSR Layout |
| residential | Jayanagar, JP Nagar, Banashankari, Rajajinagar, Malleshwaram, Yelahanka, BTM Layout, Basavanagudi |
| mixed | Marathahalli, Hebbal, Sarjapur Road, KR Puram, Yeshwanthpur, Bannerghatta Road |
| transit_hub | Majestic (KSR / Kempegowda Bus Station), Kempegowda Airport (KIA) |

## 3. Time

| ID | Assumption | Rationale |
|----|-----------|-----------|
| T-01 | Planning period = **1 hour**. | Matches the LP and forecasting grain. |
| T-02 | Simulation horizon = **16 weeks**: 12 weeks of history (weeks 1–8 to learn, 9–12 to validate and tune) + 4 holdout weeks (13–16) simulated once for the final results. | Enough weekly cycles for forecasting backtests, and a clean test set. |
| T-03 | Demand exists 24 hours but is near zero 01:00–06:00. | Keeps the time dimension complete for SQL and Power BI. |

## 4. Demand rules (the patterns the analytics must later rediscover)

Expected demand per **Zone × Hour × Service** =
`base rate(zone type, service) × hour profile(day type, service) × day effects × noise`

| ID | Rule |
|----|------|
| D-01 | **Weekday mobility** peaks 08–10 and 17–20 (commute). |
| D-02 | **Food** peaks 12–14 (lunch) and 19–22 (dinner) every day. |
| D-03 | **Office zones**: strong weekday lunch food and evening mobility out; weekend demand drops to ~30%. |
| D-04 | **Residential zones**: morning mobility out, dinner-heavy food; weekends higher than weekdays. |
| D-05 | **Restaurant clusters**: highest food density (restaurants are there); late-night food and weekend nights strongest. |
| D-06 | **Transit hubs**: mobility-heavy, flatter through the day, spikes early morning and late evening. |
| D-07 | **Weekends**: mobility shifts later (leisure, 11–14 and 18–23); food dinner peak grows ~25%. |
| D-08 | **Rain days**: food +30%, mobility +15%, two-wheeler supply −20% (*illustrative*). More likely June–October. |
| D-09 | **Noise**: Poisson counts around the expected rate, plus a hidden day-level multiplier (lognormal, σ ≈ 0.10) not given to any model. Prevents forecasting from being trivial. |
| D-10 | A small number of **event nights** (e.g. stadium matches near CBD) add a local mobility + food spike. Dates are generated, not real fixtures. |

## 5. Supply rules

| ID | Assumption |
|----|-----------|
| S-01 | Partners have a **home zone**, weighted toward residential and peripheral zones. Supply starts where partners live, not where demand is — this creates the repositioning problem. |
| S-02 | Partners work **shifts**: morning, lunch–dinner split, evening, or full day, with daily log-in probability < 1. |
| S-03 | Fleet: **850 partners** at the default scale, roughly **70% two-wheelers / 30% four-wheelers** (*illustrative*). Sized so the city has roughly enough partners overall; shortages come from location and timing. |
| S-04 | Rain reduces two-wheeler log-ins (see D-08); four-wheeler supply is unaffected. |
| S-05 | Partner states: `offline`, `available`, `assigned`, `on_trip`, `delivering`, `repositioning`. Idle = available with no job. |

## 6. Operations

| ID | Assumption |
|----|-----------|
| O-01 | Planning capacity: one partner completes **2 rides** or **3 deliveries** per hour. The event simulation uses real trip durations; it measured ~27 busy minutes per ride and ~17 per delivery, which is consistent with this ratio at full utilization. |
| O-02 | Restaurant prep time: 10–30 minutes, longer at peak. |
| O-03 | Pickup ETA = pickup distance ÷ hour-specific speed (C-05). |
| O-04 | If no partner can arrive within **20 minutes** of a ride request, or within **20 minutes** of food being ready, the job is cancelled (`no partner`). Otherwise the customer may still cancel, with probability rising with waiting time (logistic curve). Restaurants reject 3% of orders. |
| O-05 | **Status-quo dispatch** (what history contains): each job goes to the free, online, eligible partner who can arrive earliest, within 8 km; no repositioning. Food partners are dispatched just-in-time to reach the restaurant around ready time. |
| O-06 | Partners start each day in their home zone, end each job where it ends, and a job running past midnight keeps them busy into the next day. |
| O-07 | Ride destinations follow time-of-day attraction by zone type (offices in the morning, homes in the evening) with distance decay (5 km). |
| O-08 | **Dispatch reach in the optimizer** (Phase 10): a partner can serve a nearby zone without moving — rides within the 20-minute reach at the hour's speed, food within the 8 km pickup limit — at 60% (rides) / 80% (food) of a partner-hour's capacity, because of the pickup drive. Without this, the LP paid to move partners into zones dispatch already covered. |
| O-09 | **Repositioning mechanics** (Phase 10): at the start of each hour only idle partners who stay online next hour may be moved; a moved partner is unavailable while driving (zone-centroid road km at the hour's speed) and is paid per km (E-06). |

## 7. Economics (all INR, *illustrative*, calibrated in Stage 5)

| ID | Item | Initial assumption |
|----|------|--------------------|
| E-01 | Mobility fare | Base + per-km rate; four-wheeler fares higher than two-wheeler. |
| E-02 | Food order value | Average order ~₹400, platform commission ~20%, plus a delivery fee. |
| E-03 | Partner payout | Per-trip / per-delivery base + per-km component. |
| E-04 | **Contribution per unit** = platform revenue − partner payout − variable cost. Toy: `config/economics.yaml`. Bengaluru (Phase 10): platform revenue per completed job in the history weeks, read from the warehouse — about ₹27 per ride and ₹49 per order. |
| E-05 | **Unserved penalty** = lost contribution proxy for future churn. It is a business judgement: Phase 10 reports ₹0 (profit policy) and ₹20 (service policy) and derives the break-even value. |
| E-06 | **Repositioning cost** = per-km cost by vehicle type (fuel + partner time compensation): ₹6/km two-wheeler (equal to the food payout per km), ₹12/km cab. `config/bengaluru/policy.yaml`. |
| E-07 | **Incentives** (Phase 11): modelled as a guaranteed-hour bonus — extra two-wheeler partners secured in a target zone-hour, paid whether or not they get jobs, additional to normal log-ins. The price needed to secure them is unknown, so programmes are tested at ₹40, ₹60 and ₹80 per partner-hour (`config/bengaluru/policy.yaml`). Diminishing returns emerge in the simulation: each extra partner in a zone-hour serves fewer new jobs than the last. |
| E-08 | **Stress scenarios** (Phase 11): rain every day (D-08 and S-04 applied to dry days), festival evening (+40% demand 17:00–22:00), partner shortage (15% of partner-days lost), demand surge (+20%). Integer demand is scaled by binomial thinning or Poisson additions with a fixed seed. |

## 8. Planted truths for validation

The Stage 5 exit check confirms the generated data shows these, and later
phases must rediscover them **without being told**:

1. Weekday lunch food shortage in office zones (Whitefield, Manyata, Electronic City).
2. Weekday evening mobility pressure leaving office zones.
3. Dinner food pressure in residential zones; supply concentrated in the wrong places at the wrong hours.
4. Rain days create two-wheeler shortages across food-heavy zones.
5. Weekend restaurant-cluster night peaks.

## 9. Open items (X-01 and X-02 resolved in Phase 10)

These are known gaps, recorded so they are not forgotten. None affects the
work completed so far.

| ID | Item | Resolution planned |
|----|------|--------------------|
| X-01 | ~~Two baselines exist.~~ **Resolved in Phase 10:** every policy, including the status quo, is replayed through `optimization/simulation.py` with common random numbers; the status-quo replay reproduces the historical completion rates. | — |
| X-02 | ~~Optimizer economics are still toy values.~~ **Resolved in Phase 10:** contribution per job is read from the warehouse (`10_Optimization/sql/05_economics_inputs.sql`, history weeks). | — |
| X-03 | **Shortages may be on the strong side.** Office-zone weekday-evening ride completion is ~21.5% and partner utilization ~47%. | **Addressed in Phases 10–11:** every uplift is reported as a model-based estimate with daily 95% ranges, settings were tuned on validation weeks only, and holdout results were simulated once. Calibration remains synthetic. |
| X-04 | **One test range was widened.** After the fleet rose from 650 to 850, the citywide dinner-balance test changed from 0.8–1.3 to 0.6–1.1. | Justified by the simulation (effective capacity is lower than the planning ratio); recorded here for transparency. |

## 10. Known limitations

- Synthetic data: results are **model-based estimates**, not real-world causal impact.
- Travel times use a detour factor, not real road routing.
- Economic values are illustrative; conclusions are reported with sensitivity ranges.
- Partner behavior (acceptance, log-in, incentive response) is rule-based, not learned from real partners.
