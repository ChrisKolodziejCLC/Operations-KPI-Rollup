# Snapshot data contract

The renderer accepts one immutable JSON document with `schema_version` set to `operations-kpi-snapshot/v1`. A report can always be regenerated from that document without querying QPTS again.

## Top-level fields

| Field | Type | Purpose |
|---|---|---|
| `schema_version` | string | Contract identifier. |
| `report_date` | ISO date | Operational day represented by the headline cards. |
| `generated_at` | ISO timestamp | Time the snapshot was produced. |
| `scope` | object | Human label, timezone, method version, and history boundary. |
| `daily` | array | One row per calendar date in the displayed report week. |
| `periods` | array | Separate weekly, monthly, and quarterly aggregate rows. |
| `painters` | array | Painter/booth throughput rows; the committed fixture uses aliases. |
| `shipping` | array | Date and exclusive FUKA, Fairings, Bumpers, N71-6164, and optional Other piece counts. N71-6164 takes precedence over its underlying Bumper description in this display split. |
| `top_defects` | array | Aggregate step, defect description, and count. |
| `chart_series` | object | Aggregate-only, refresh-owned chart series. Method v23 includes Loaded, Staged, Painted, Repaint, and Finesse contracts described below. |
| `attention` | object | Reviewed exceptions suitable for the report. |
| `data_quality_notes` | array | Method limitations shown to the reader. |

## Daily and period metric fields

| Field | Meaning |
|---|---|
| `production_day` | Whether the date participates in production-day averages. |
| `calendar_days` | Calendar dates in a period, including no-production dates. |
| `data_days` | Represented production days with reportable activity. |
| `parts_loaded` / `carts_loaded` | Loaded piece events (including repaint loads) and distinct non-null loaded carts. |
| `unique_pieces_loaded` | Distinct QPTS Part IDs represented by load events on that report date. For aggregate periods, this is the sum of the represented daily distinct counts, not a cross-day deduplication. |
| `production_parts_loaded` / `bv_parts_loaded` / `service_parts_loaded` | Loaded piece events split into ordinary production, BV (`N33` or `N71-6171`), and QPTS `Model = Service`. Service takes precedence over BV; the three fields sum to `parts_loaded`. |
| `n71_6164_parts_loaded` | Retained audit subset of N71-6164 loaded piece events within `production_parts_loaded`. It is not displayed separately on the Pieces Loaded card. |
| `production_carts_loaded` / `bv_carts_loaded` / `service_carts_loaded` | Distinct loaded carts under the same classes. Cart precedence is Service, then BV, then Prd so each cart is counted once and the three fields sum to `carts_loaded`. |
| `n71_6164_carts_loaded` | Retained audit subset of loaded carts in the Prd class that contain N71-6164. Service and BV cart precedence remains unchanged; the subset is not displayed separately on Pieces Loaded. |
| `paint_carts` / `paint_pieces_processed` | Distinct paint carts and oven-exit pieces under the approved scope. |
| `unique_pieces_processed` | Distinct QPTS Part IDs represented by paint oven-exit events on that report date. For aggregate periods, this is the sum of the represented daily distinct counts, not a cross-day deduplication. |
| `production_paint_carts` / `bv_paint_carts` / `service_paint_carts` | Distinct oven-exit carts split into Prd, BV, and Svc using the same exclusive cart precedence. |
| `n71_6164_paint_carts` | Retained audit subset of oven-exit carts in the Prd class that contain N71-6164. It is not displayed separately on the Pieces Painted card. |
| `production_paint_pieces_processed` / `bv_paint_pieces_processed` / `service_paint_pieces_processed` | Oven-exit piece events split into Prd, BV, and Svc. |
| `n71_6164_paint_pieces_processed` | Retained audit subset of N71-6164 oven-exit piece events within `production_paint_pieces_processed`; the displayed Prd value includes this subset. |
| `staged_carts` / `staged_pieces` | Current Paint Prep queue as of the selected report-date cutoff. Eligible Origin F rows come from `EDI Data Table`, have no booth scan in `tblCarts_Paint`, have a nonblank color, exclude `Arc%` paint blocks, and have a null or Repaint line-end disposition. The normal queue includes the selected day and prior two days; active repaint carts include the selected day and prior six days. Cart groups use paint-block prefix plus cart ID, matching the deployed Paint Prep Wallboard. |
| `production_staged_*` / `bv_staged_*` / `service_staged_*` | Exclusive Prd, BV, and Svc splits for staged cart groups and pieces. Cart precedence is Service, then BV, then Prd; each cart-group and piece total must reconcile to its staged headline. |
| `paint_decision_pieces` / `ppy_approved` | All physical GP paint passes, and passes with a resolved non-repaint outcome under the GP-local repaint contract. Their ratio is Repaint PPY. The matching `production_`, `bv_`, and `service_` fields retain each class numerator and denominator. |
| `ppy_repaint_count` / `repaint_ppy_pending_count` | GP paint passes classified as repaint failures, and passes whose GP-local repaint outcome is unresolved. Together with `ppy_approved`, they reconcile to all physical GP paint passes. |
| `paint_fty_total` / `paint_fty_approved` | GP initial passes, and GP initial passes with a resolved non-repaint outcome. For BV-origin parts, the first physical GP oven exit is the GP initial pass regardless of Brownsville history. Their ratio is Repaint FTY. |
| `paint_fty_repaint_count` / `repaint_fty_pending_count` | GP initial passes that require a later GP paint pass or have a GP-local Repaint/Direct Repaint disposition, and unresolved GP initial passes. The ratio of `paint_fty_repaint_count` to `paint_fty_total` is the standalone Repaint %. |
| `fuka_paint_fty_repaint_count` / `bumper_paint_fty_repaint_count` / `fairing_paint_fty_repaint_count` | Aggregate product-family split of `paint_fty_repaint_count`, displayed in FUKA / Bumpers / Fairings order. Families use normalized EDI `Description`: `Fender` = FUKA, `Bumper` = Bumpers, and `Chassis Fairing` = Fairings. These fields expose no part-level rows and do not change the Repaint % formula. |
| `paint_fty_repair_count` | GP-paint first-pass Repair outcomes. It combines with `finesse_repair_count` in the Finesse Effectiveness numerator. |
| `fuka_paint_fty_repair_count` / `fairing_paint_fty_repair_count` / `bumper_paint_fty_repair_count` | Aggregate product-family split of `paint_fty_repair_count`; these fields feed the displayed combined repair-family detail. |
| `reject_ppy_total` / `reject_ppy_approved` | All physical paint passes, and passes with an Approved EOL outcome. Their ratio is Reject PPY. |
| `reject_ppy_rejected_count` / `reject_ppy_pending_count` | All EOL Repair, Repaint, Direct Repaint, or Reject outcomes for those passes; and passes with no EOL outcome yet. |
| `reject_fty_total` / `reject_fty_approved` | Initial passes under the unchanged Master/RepaintCount reject-outcome lineage, and those passes with an Approved preserved first EOL disposition. Their ratio is Reject FTY. From method v18 forward this denominator is intentionally independent from the GP-local `paint_fty_total` repaint denominator. |
| `reject_fty_rejected_count` / `reject_fty_pending_count` | Non-approved and pending EOL outcomes restricted to initial physical passes. |
| `receiving_total` / `receiving_approved` | Parts with a first receiving decision and those approved first pass. |
| `receiving_bumper_total` / `receiving_bumper_approved` / `receiving_fairing_total` / `receiving_fairing_approved` | Receiving first-decision totals and approvals split by normalized EDI `Description` into all Bumpers and all Chassis Fairings. Parts with any other Description (for example a Center Fairing) count in the overall Receiving FTY fields only (the procedure Other bucket): the family fields may fall short of the overall fields by that remainder, never exceed them. |
| `finesse_rejected_count` | Parts whose first Receiving decision is reject. The cohort is fixed before any later repaint changes current Origin, so Origin B parts are not filtered out. It equals `receiving_total - receiving_approved`. |
| `finesse_repair_count` / `finesse_repaint_count` / `finesse_pending_count` | Outcomes for the first-Receiving-reject cohort. `repair_disposition = Repaired` is completed Finesse repair; `repair_disposition = WFP` or current line-end disposition Repaint is repaint; all other outcomes remain pending. The three fields sum to `finesse_rejected_count`. |
| `bumper_finesse_repair_count` / `fairing_finesse_repair_count` / `other_finesse_repair_count` | Description-based product-family split of completed Finesse repairs. These fields sum to `finesse_repair_count`. |
| `receiving_quantity` | Distinct non-service parts dated by `insp_receive_stamp`. |
| `final_total` / `final_approved` | Parts with a first final decision and those approved first pass. |
| `final_fuka_total` / `final_fuka_approved` / `final_bumper_total` / `final_bumper_approved` / `final_fairing_total` / `final_fairing_approved` | Final-inspection first-decision totals and approvals split by normalized EDI `Description` into FUKA, all Bumpers, and all Chassis Fairings. Parts with any other Description count in the overall Final FTY fields only: the family fields may fall short of the overall fields by that remainder, never exceed them. |
| `final_quantity` | Distinct non-service parts dated by `insp_final_stamp`. |
| `eol_inspected` | End-of-line inspections under the approved event-count rule. |
| `painted_parts_shipped` | Non-service Origin F pieces shipped. This is a paint-flow metric and intentionally remains Origin-based; it is not a Fairings product-family count. |
| `bumpers_shipped` / `parts_shipped` | All non-service pieces whose normalized EDI `Description` is `Bumper`, including N71-6164; and all non-service pieces shipped. The shipping-mix array displays N71-6164 separately instead. |
| `complete_assy_sets` | Four-piece N33/Chassis Fairing sets dated by the latest `AssembledDate` among the set's pieces. `mic_complete_assy_sets` counts sets whose four pieces all have normalized `Color = MIC`; `painted_complete_assy_sets` counts the remaining non-MIC sets. The current source window has no mixed/blank sets, and the two detail fields sum to the headline. |
| `assembled_bumper_count` | N71-6171 parts dated by `AssembledDate`. `mic_assembled_bumper_count` uses normalized `Color = MIC`; `painted_assembled_bumper_count` is the non-MIC complement. |
| `trailers_prepared` | Prepared trailers as of the snapshot cutoff. `fuka_trailers_prepared`, `bumper_trailers_prepared`, `fairing_trailers_prepared`, and the internal `other_trailers_prepared` integrity bucket sum to this total. Trailers have no service category. Mixed historical trailers are classified by dominant piece type. |
| `trailers_shipped` | Completed physical departures recorded by nonblank `dbo.DriverLog.TrailerID`, dated by `TimeOut`. The tile compares this departure count with `trailers_prepared`; it does not infer shipping from QPTS preparation state. |
| `racks_shipped` | Distinct nonblank physical `Rack` values on shipped, non-service pieces, grouped by ship date. `fuka_racks_shipped`, `bumper_racks_shipped`, `n71_6164_racks_shipped`, `fairing_racks_shipped`, and the internal `other_racks_shipped` integrity bucket sum to this total. Rack contents use normalized EDI `Description`, with N71-6164 taking display precedence. Mixed racks are counted once under their dominant family with deterministic N71-6164, FUKA, Bumpers, then Fairings tie order. Rack IDs are not included in the snapshot. |
| `pieces_scheduled` / `hours_scheduled` / `paint_hours` | Inputs to the provisional paint-plan composite. |

Every ratio is calculated by the renderer from a saved numerator and denominator. A zero denominator renders as `No Data`, not `0.0%`.

## Loaded chart and performance series (method v21)

`chart_series.loaded.hourly` contains exactly 24 ordered clock-hour buckets for the selected `report_date`. `chart_series.loaded.weekly_13` contains 13 ordered Sunday-start weeks ending with the selected week. Each aggregate row retains total pieces, exclusive Prd/BV/Svc piece splits, unique pieces, total carts, and exclusive Prd/BV/Svc cart splits. Hourly piece events stay in their actual load-event hour; each distinct piece or cart is assigned to its first load-event hour so the 24 buckets reconcile to the daily card.

Daily procedure rows also contain aggregate loading-window fields: `first_cart_loaded_at`, `last_cart_loaded_at`, `load_span_minutes`, `lunch_allowance_minutes`, `net_loading_minutes`, and `performance_scored`. Net time runs from the first distinct-cart load through the last. Completed historical days spanning at least six hours receive the approved 30-minute lunch allowance. The current partial day is displayed but is not scored.

`chart_series.loaded.performance_model` freezes the reviewed 2026-09-08 through 2026-11-15 baseline: 46 completed loading days, 4,787 carts, 14,214 pieces, and 34,591.218 net minutes. Those denominators produce baseline rates of 8.3033 carts/hour and 24.6548 pieces/hour. The long-term Loaded goals are 12 carts/hour and 36 pieces/hour. Each interim target is `baseline + 0.25 × (goal - baseline)`, or 9.2274 carts/hour and 27.4911 pieces/hour. The separate future Carts / Pieces Painted contract retains goals of 10 carts/hour and 30 pieces/hour.

`chart_series.loaded.selected_day` exposes aggregate window/rate fields plus net-time-adjusted expected target and goal counts only when the day is scored. Weekly rows expose represented production days, performance days, net loading minutes, actual rates, and average target/goal counts. A week is comparable only when every represented day is scorable; partial or mixed-completeness weeks retain activity bars but have null target/goal comparison values and are excluded from performance trend calculations.

The validator recomputes the frozen baselines, target formula, selected-day rates, expected counts, weekly comparison values, category reconciliation, and hourly-to-card totals. No part IDs, cart IDs, employees, DriverLog rows, or other detail records are present in the browser JSON contract.

## Extended chart series (method v23)

Result set 14 is metric-keyed. Each of `loaded`, `staged`, `painted`, `repaint`, and `finesse` supplies 24 ordered hourly buckets plus the exact daily source range needed for 13 Sunday-start weeks. The service owns the SQL refresh, converts daily rows to weekly aggregates, saves them in the immutable snapshot, and serves tile selection from cache without a database query.

`chart_series.staged` treats every hourly value as a point-in-time queue snapshot, not additive throughput. Its weekly values average close-of-day snapshots over represented production days. The frozen baseline is 7 carts and 7 pieces over 53 represented days; interim targets are 3.0991 carts and 9.0991 pieces, with minimum goals of 12 carts and 36 pieces.

`chart_series.painted` uses paint-exit events. Pieces stay in their actual exit hour and each distinct cart is assigned to its first exit hour. Net painting time runs from first to last distinct-cart exit with the approved completed-day lunch rule. The frozen 46-day baseline is 4,529 carts and 13,560 pieces over 31,482.434 net minutes; interim targets are 8.9736 carts/hour and 26.8822 pieces/hour against goals of 10 and 30.

`chart_series.repaint` and `chart_series.finesse` retain `quality_numerator`, `quality_denominator`, and a recomputable weighted `rate_percent` in every hourly and weekly row. Repaint freezes 975 / 12,446 (7.8338%), targets 6.8754%, and has a 4% at-or-below goal. Finesse freezes 1,034 / 2,527 (40.9181%), targets 53.1886%, and has a 90% at-or-above goal. A zero denominator produces a null rate, never a false zero.

The validator reconciles Staged's final available hourly snapshot, Painted's sum of hourly events, and each quality numerator/denominator sum to the selected daily card. Unavailable pre-September 8 periods remain null and the partial selected week is displayed but excluded from trend calculations.

## Derived values

- `average per production day = period total / data_days`
- `parts_loaded = production_parts_loaded + bv_parts_loaded + service_parts_loaded`
- `carts_loaded = production_carts_loaded + bv_carts_loaded + service_carts_loaded`
- `paint_carts = production_paint_carts + bv_paint_carts + service_paint_carts`
- `paint_pieces_processed = production_paint_pieces_processed + bv_paint_pieces_processed + service_paint_pieces_processed`
- Pieces Loaded and Pieces Painted display their full Prd values; retained N71-6164 fields are audit subsets and are not subtracted.
- `staged_carts = production_staged_carts + bv_staged_carts + service_staged_carts`
- `staged_pieces = production_staged_pieces + bv_staged_pieces + service_staged_pieces`
- `complete_assy_sets = mic_complete_assy_sets + painted_complete_assy_sets`
- `assembled_bumper_count = mic_assembled_bumper_count + painted_assembled_bumper_count`
- `0 <= unique_pieces_loaded <= parts_loaded`
- `0 <= unique_pieces_processed <= paint_pieces_processed`
- legacy class splits remain auditable, but the wallboard displays overall exit-day yield because a narrow class can have repaint exits without initial exits on that day
- `trailers_prepared = FUKA + Bumpers + Fairings + internal Other`
- `racks_shipped = fuka_racks_shipped + bumper_racks_shipped + n71_6164_racks_shipped + fairing_racks_shipped + other_racks_shipped`
- `Repaint PPY = ppy_approved / paint_decision_pieces`
- `Repaint FTY = paint_fty_approved / paint_fty_total`
- `Repaint % = paint_fty_repaint_count / paint_fty_total`
- `fuka_paint_fty_repaint_count + bumper_paint_fty_repaint_count + fairing_paint_fty_repaint_count = paint_fty_repaint_count`
- `Finesse Effectiveness = (finesse_repair_count + paint_fty_repair_count) / (finesse_rejected_count + reject_fty_rejected_count)`; this combines the governed first-Receiving and GP-paint first-pass reject cohorts, and unresolved Receiving rejects remain in the denominator
- `finesse_rejected_count = receiving_total - receiving_approved`
- `finesse_repair_count + finesse_repaint_count + finesse_pending_count = finesse_rejected_count`
- `bumper_finesse_repair_count + fairing_finesse_repair_count + other_finesse_repair_count = finesse_repair_count`
- Displayed repaired-family totals combine the Receiving repair split with `fuka_paint_fty_repair_count`, `bumper_paint_fty_repair_count`, and `fairing_paint_fty_repair_count`; they reconcile to the combined Finesse numerator
- `Reject PPY = reject_ppy_approved / reject_ppy_total`
- `Reject FTY = reject_fty_approved / reject_fty_total`
- `Receiving FTY = receiving_approved / receiving_total`
- `receiving_total = receiving_bumper_total + receiving_fairing_total + other`, where other (parts whose Description is neither Bumper nor Chassis Fairing) is zero or more; the same holds for approvals, and the other approvals cannot exceed the other totals
- `Final FTY = final_approved / final_total`
- `final_total = final_fuka_total + final_bumper_total + final_fairing_total + other`, where other is zero or more; the same holds for approvals, and the other approvals cannot exceed the other totals
- `Preliminary OEE = min(paint pieces / scheduled pieces, 1) × ((paint FTY total - repaint count) / paint FTY total) × min(active paint hours / scheduled hours, 1)`; this is the unchanged provisional paint-plan composite, not standard OEE

Every pass and its outcome is attributed to the physical oven-exit date. For non-BV parts, Item History supplies part/cart lineage for `paint_oven_exited` and `load_line_repaint`, Master Data Table supplies the preserved first EOL disposition, `RepaintCount` controls repaint ordinals, and current EDI supplies the latest completed repaint outcome. For BV-origin parts, Brownsville paint history is excluded from the GP repaint decision: the first physical GP oven exit is the GP initial pass, a later physical GP oven exit proves the preceding GP pass required repaint, and the latest pass uses its same-cart GP EOL history with a timestamp-gated current-EDI fallback. A pending outcome is not silently classified as good or repaint; its GP-local pending count remains visible and a later refresh can restate that oven-exit day. Reject/Finesse fields retain their separate existing outcome contract. The hourly report groups by inspection time and is a reconciliation source rather than the wallboard date grain. Period rows use their summed numerator and denominator.

The last value is an inherited proxy and must not be renamed OEE without a separate approved definition for runtime, ideal cycle time, and good count.

## Required live-extractor behavior

The live SQL adapter is read-only and emits this contract. It must:

1. declare the timezone and a single inclusive/exclusive cutoff convention;
2. declare whether service parts are included for each metric;
3. order decisions by an approved event timestamp and stable tie-breaker;
4. count only physical paint passes and assign each pass to its oven-exit date; a repaint designation alone is not a paint event;
5. distinguish event counts, distinct pieces, and distinct carts in both field names and documentation;
6. derive `production_day` from an approved calendar or activity rule;
7. snapshot mutable trailer and disposition values at generation time;
8. exclude or separately secure part-level and employee-level detail;
9. record the query/method version in `scope.method_version`;
10. validate aggregate invariants before writing the snapshot.

## Validation invariants

- Reject and repaint count fields are non-negative integers.
- `ppy_approved + ppy_repaint_count + repaint_ppy_pending_count = paint_decision_pieces`.
- `paint_fty_approved + paint_fty_repaint_count + repaint_fty_pending_count = paint_fty_total`.
- `fuka_paint_fty_repaint_count + bumper_paint_fty_repaint_count + fairing_paint_fty_repaint_count = paint_fty_repaint_count` for every daily and aggregate metric row.
- `fuka_paint_fty_repair_count + fairing_paint_fty_repair_count + bumper_paint_fty_repair_count = paint_fty_repair_count`, and repairs cannot exceed `reject_fty_rejected_count`.
- `finesse_rejected_count = receiving_total - receiving_approved`.
- `finesse_repair_count + finesse_repaint_count + finesse_pending_count = finesse_rejected_count`.
- `bumper_finesse_repair_count + fairing_finesse_repair_count + other_finesse_repair_count = finesse_repair_count`.
- `reject_ppy_approved + reject_ppy_rejected_count + reject_ppy_pending_count = reject_ppy_total`.
- `reject_fty_approved + reject_fty_rejected_count + reject_fty_pending_count = reject_fty_total`.
- From method v18 forward, `reject_fty_total` and `paint_fty_total` are separate governed denominators and are not required to equal one another.
- Every displayed rate retains a denominator greater than or equal to its numerator where the outcome classes are exclusive.
- Receiving and final family totals and approvals reconcile exactly to their overall first-decision fields.
- Staged Prd/BV/Svc cart-group and piece splits reconcile exactly to their staged totals.
- `data_days <= calendar_days` for period rows.
- Daily rows include the exact `report_date`.
- Period grains are not combined into one trend series.
- A snapshot is immutable after a report build; corrections create a new method version and snapshot.

## Drill-down snapshot (separate from the aggregate contract)

The painter, repaint, and Finesse drill-down is a separate snapshot validated by the reviewed detail contract (`classification` `restricted-operational`, which labels the sensitivity of the content, not the audience). It is served only under `/drilldown/` and `/api/drilldown/*`, stored under `snapshots/drilldown`, and never appears in the aggregate `/api/snapshot` response. It carries painter-day rows, repaint contributions and part-level repaint events, and Finesse worker summaries and part-level events. Since contract 2.0 (method `operations-kpi-restricted-v2`) people are identified by their QPTS employee ID (`painter_id`, `worker_id`, and the label of the painter repaint dimension) instead of by name, the scope flags are `contains_named_people: false` and `contains_employee_ids: true`, and the validator rejects any snapshot with name fields. Multi-day collections cover twelve prior calendar months plus the current month, clipped to the 2026-09-08 history start, so week-grouped and month-grouped charts are always complete.

## Open decisions before live automation

- Service-part scope by section.
- Production-day calendar and shift cutoff.
- True OEE versus continued use of the provisional composite.
- Prepared-trailer date semantics.
- Approved recipients, schedule, and retention period. Employee-detail visibility was decided on 2026-11-18: an unrestricted standard drill-down view for now, with Active Directory group restrictions later.
