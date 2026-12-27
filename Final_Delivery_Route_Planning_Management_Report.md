# Delivery Route Planning & Last-Mile Optimisation
## Final Management Report & Portfolio Release

**Project type:** Independent synthetic e-commerce delivery simulation  
**Scope:** 24 customer stops, 48 parcels, 3 vehicles, 3 fixed delivery zones  
**Phases:** 4 of 4 completed

## Executive recommendation

Use the Phase 2 exact per-zone route sequences as the benchmark dispatch plan for this fixed three-zone simulation. Keep the time-window nearest-neighbour heuristic as a simpler operating fallback. Retain the current three-vehicle fleet with nominal capacity of 18 parcels each for this workload. Do not deploy routes live until geocoded road distances, time-dependent traffic, vehicle payload/cube, real service times, driver rules and actual cost-to-serve are validated.

## 1. Baseline vs optimised performance

| Strategy | Distance | Late stops | On-time | Operating cost | Total modelled cost |
|---|---:|---:|---:|---:|---:|
| Baseline ID order | 303.60 km | 12 | 50.0% | INR 10,452.40 | INR 39,806.40 |
| Time-window nearest neighbour | 202.90 km | 0 | 100.0% | INR 7,643.78 | INR 7,643.78 |
| Exact sequence optimisation | 202.45 km | 0 | 100.0% | INR 7,635.68 | INR 7,635.68 |

The exact plan reduces distance by 33.32% and operating-cost proxy by 26.95% versus the deliberately unoptimised baseline. The 80.82% reduction in total modelled cost also removes an illustrative INR 20 per late-minute impact proxy; it is not a realised saving.

### Exact route sequences

| Zone | Sequence | Distance | Return |
|---|---|---:|---:|
| North / R1 | C04 -> C08 -> C06 -> C02 -> C05 -> C01 -> C07 -> C03 | 66.25 km | 13:39 |
| East / R2 | C10 -> C14 -> C16 -> C12 -> C11 -> C15 -> C09 -> C13 | 71.69 km | 13:39 |
| Southwest / R3 | C18 -> C22 -> C24 -> C20 -> C19 -> C23 -> C17 -> C21 | 64.51 km | 13:42 |

The exact search evaluated 40,320 permutations per fixed zone, or 120,960 candidate sequences in total. The heuristic is only 0.45 km longer while preserving 100% on-time performance in the base case.

## 2. Scenario resilience

The 60-case grid varies average speed (26, 22, 18, 15, 12 km/h), additional detour (1.00, 1.10, 1.20, 1.30) and service-time multiplier (1.0, 1.2, 1.4). It yields 44 feasible combinations, or 73.33% of this designed grid. This is not a probability estimate. The routes are held fixed; no re-optimisation occurs for each scenario.

| Speed | Feasible combinations | Feasible share |
|---:|---:|---:|
| 26 km/h | 12/12 | 100% |
| 22 km/h | 12/12 | 100% |
| 18 km/h | 12/12 | 100% |
| 15 km/h | 7/12 | 58.33% |
| 12 km/h | 1/12 | 8.33% |

Critical disruption: 2 late stops, 10.05 late minutes and 20.91 minutes fleet overtime. Extreme disruption: 6 late stops, 203.52 late minutes, 346.32 total fleet overtime minutes and 142.78 minutes maximum single-route overtime.

## 3. Fleet and cost decisions

Retain the 3 x 18-parcel fleet as the current fixed-zone baseline: 54 nominal total capacity for 48 parcels, or 88.9% utilisation, with two parcels of headroom per vehicle. The 3 x 16 option has no parcel buffer. A fourth 18-parcel vehicle adds an illustrative INR 650/day and has no quantified service benefit without route reassignment. A two-vehicle pooled fleet cannot preserve one vehicle per each of the three fixed zones and requires a global VRP.

Cost model uses INR 18/km, INR 120/driver-hour, INR 650/vehicle-day and INR 20/late-minute proxies. The late-impact proxy is illustrative, not a contractual fine or verified customer cost. Supplier/cost decisions must use actual cost-to-serve before a commercial business case is made.

## 4. Management decisions

1. Use exact per-zone sequences as the benchmark and time-window nearest-neighbour as a fallback.
2. Retain three 18-parcel vehicles for the current workload, subject to payload and cubic-capacity verification.
3. Recalculate ETAs and test resequencing when speed approaches 15 km/h or additional detour reaches 20%; calibrate with GPS history.
4. Prioritise at-risk stops and notify customers before a promised window is missed.
5. Build a global multi-vehicle VRP before changing fleet count or pooling zones.
6. Report operating cost separately from the late-impact proxy.

## 5. Pre-deployment action plan

| Priority | Action | Owner |
|---|---|---|
| Critical | Geocode depot/stops and build a road-network distance/time matrix. | Route Planning Lead |
| Critical | Collect time-dependent GPS/telematics data. | Fleet Analytics |
| High | Validate vehicle payload/cube and parcel dimensions/weights. | Fleet Planner |
| High | Measure parking, handover and service-time distributions. | Last-Mile Operations |
| High | Include breaks, loading, depot processes and applicable shift rules. | Operations Compliance |
| High | Replace cost proxies with actual cost-to-serve and failure/reattempt costs. | Finance & Operations |
| High | Build a global multi-vehicle VRP with flexible stop assignment. | Route Optimisation Analyst |
| Medium | Pilot one bounded zone and compare planned vs actual. | Dispatch Manager |
| Medium | Review KPIs weekly and recalibrate policy. | Network Planning |

## 6. Critical data gaps

- Geographic addresses and real road-network distances.
- Time-dependent traffic and historical GPS travel-time distributions.
- Vehicle weight and cubic capacity; parcel dimensions and weight.
- Stop-level service/parking/handover time.
- Driver breaks, loading/unloading and depot operating rules.
- Actual fuel/energy, labour, maintenance, failed-delivery, reattempt and customer-impact costs.
- Global multi-vehicle assignment and route re-optimisation.

## Final release disposition

All four portfolio phases are complete. The final workbook contains 24 worksheets and retains all 20 Phase 3 worksheets. The exported workbook was re-imported and inspected; the formula-error scan returned zero detected matches. Previous Phase 1, Phase 2 and Phase 3 complete packages are preserved unchanged in the master archive. The project is **not approved for live dispatch** because critical operational data remain unavailable.

**Data provenance:** All stops, coordinates, promised windows, routes, traffic speeds and cost assumptions are synthetic. This is not Amazon internal data and does not represent live navigation or actual Amazon operating results.
