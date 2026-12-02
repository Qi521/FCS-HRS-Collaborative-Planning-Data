# Data dictionary

The table definitions below describe the release CSVs in their published column order. Record counts exclude headers.
Empty cells denote values that are unavailable, undefined, or inapplicable. A measured or modeled zero is kept as zero.
Binary, categorical, and identifier fields have no physical unit. A unit specified per row appears in that row's unit field.

Vehicle classes are EV (battery electric), HV (hydrogen), and GV (conventional). PN, HN, and TN denote the distribution, hydrogen, and traffic networks. FCS and HRS denote fast-charging and hydrogen-refueling stations. ESS denotes battery energy storage. P2H denotes electricity-to-hydrogen conversion. A one-based model hour h denotes [h-1, h).

Currency uses the archived case-study USD accounting convention. The unit consistency audit details the extent of available evidence on currency-year conversions.
Weighted operating results use the eight representative PV profiles. The annual weights apply once per scenario and sum to 365 days.

[Machine-readable column definitions](data_dictionary.csv)

| Release file | Data rows | Fields | Meaning of one record |
|---|---:|---:|---|
| [`data/dictionary/unit_consistency_audit.csv`](../../data/dictionary/unit_consistency_audit.csv) | 23 | 5 | Unit conversions, annualization and model/report accounting conventions |
| [`data/input/capex_crf.csv`](../../data/input/capex_crf.csv) | 7 | 10 | Purchase prices, asset lifetimes and capital recovery factors |
| [`data/input/hn_nodes.csv`](../../data/input/hn_nodes.csv) | 20 | 15 | Hydrogen node roles, demands, and pressure and supply bounds |
| [`data/input/hn_pipes.csv`](../../data/input/hn_pipes.csv) | 19 | 15 | Hydrogen pipe geometry, gas properties and Weymouth coefficients |
| [`data/input/hourly_tariffs.csv`](../../data/input/hourly_tariffs.csv) | 24 | 6 | Hourly model electricity tariffs, hydrogen price and ESS throughput charge |
| [`data/input/model_parameters.csv`](../../data/input/model_parameters.csv) | 58 | 4 | Scalar physical and economic model parameters |
| [`data/input/pn_branches.csv`](../../data/input/pn_branches.csv) | 32 | 9 | IEEE 33-bus distribution feeder branches and current limits |
| [`data/input/pn_bus_base_loads.csv`](../../data/input/pn_bus_base_loads.csv) | 33 | 6 | Bus base loads and voltage bounds |
| [`data/input/pn_hourly_loads.csv`](../../data/input/pn_hourly_loads.csv) | 792 | 8 | Hourly active and reactive bus demands |
| [`data/input/pv_eight_scenarios.csv`](../../data/input/pv_eight_scenarios.csv) | 192 | 6 | Hourly PV availability for eight representative days |
| [`data/input/pv_scenario_weights.csv`](../../data/input/pv_scenario_weights.csv) | 8 | 8 | Calendar-day weights and daily PV yield by scenario |
| [`data/input/site_network_mappings.csv`](../../data/input/site_network_mappings.csv) | 9 | 6 | Cross-network station, service arc, and equipment mappings |
| [`data/input/solver_and_acceptance_tolerances.csv`](../../data/input/solver_and_acceptance_tolerances.csv) | 29 | 4 | Solver settings and numerical acceptance thresholds |
| [`data/input/tn_arcs.csv`](../../data/input/tn_arcs.csv) | 88 | 10 | Directed transportation arcs, BPR parameters, and path-screening costs |
| [`data/input/tn_nodes.csv`](../../data/input/tn_nodes.csv) | 47 | 2 | Physical and auxiliary transportation nodes |
| [`data/input/tn_od_hourly.csv`](../../data/input/tn_od_hourly.csv) | 1152 | 8 | Base case hourly origin–destination demand by vehicle class |
| [`data/input/tn_path_incidence.csv`](../../data/input/tn_path_incidence.csv) | 842 | 95 | 842 retained paths with arc sequences and the 88-arc incidence matrix |
| [`figures_data/fig8_data.csv`](../../figures_data/fig8_data.csv) | 27 | 6 | Archived GBD lower and upper bounds, gaps and feasibility-cut flags |
| [`figures_data/figure_convergence.csv`](../../figures_data/figure_convergence.csv) | 27 | 6 | Figure series for the final GBD convergence plot in its single-column layout |
| [`figures_data/figure_hn_profiles.csv`](../../figures_data/figure_hn_profiles.csv) | 212 | 10 | Hydrogen pressure, flow and estimated inventory profile figure series |
| [`figures_data/figure_joint_operation.csv`](../../figures_data/figure_joint_operation.csv) | 1368 | 8 | Figure series for hourly coupled operation, with plotted-series flags |
| [`figures_data/figure_out_of_sample.csv`](../../figures_data/figure_out_of_sample.csv) | 365 | 9 | Figure series for 2018 accepted daily objective values and the planning reference |
| [`figures_data/figure_pn_profiles.csv`](../../figures_data/figure_pn_profiles.csv) | 258 | 10 | AC voltage, line and substation profile figure series |
| [`figures_data/figure_pv_availability.csv`](../../figures_data/figure_pv_availability.csv) | 192 | 6 | Figure series for representative PV capacity factors |
| [`figures_data/figure_tn_profiles.csv`](../../figures_data/figure_tn_profiles.csv) | 336 | 7 | Station utilization and representative-day wait figure series |
| [`figures_data/model_parameter_table.csv`](../../figures_data/model_parameter_table.csv) | 81 | 7 | Parameter and hourly tariff values used in the case-study table |
| [`figures_data/road_parameters.csv`](../../figures_data/road_parameters.csv) | 20 | 14 | Free-flow travel times and capacities of the 20 physical roads |
| [`figures_data/tn_annual_avg_wait_hourly.csv`](../../figures_data/tn_annual_avg_wait_hourly.csv) | 192 | 8 | Service- and scenario-weighted hourly annual-average waiting series used in the revised TN figure |
| [`figures_data/traffic_distribution.csv`](../../figures_data/traffic_distribution.csv) | 28 | 19 | Original and revised intraday demand shares and 24-hour class distributions |
| [`results/algorithm/convergence_v6i.csv`](../../results/algorithm/convergence_v6i.csv) | 27 | 15 | Final GBD bounds, counters, elapsed times, and cut statistics |
| [`results/algorithm/performance_runs.csv`](../../results/algorithm/performance_runs.csv) | 6 | 60 | Model sizes, performance, status and bound summaries for GBD and monolithic runs |
| [`results/algorithm/pso_runs.csv`](../../results/algorithm/pso_runs.csv) | 6 | 78 | Completed B1 PSO and PSO–GA benchmark runs with algorithm and validation metrics |
| [`results/operation/final_plan_profiles.csv`](../../results/operation/final_plan_profiles.csv) | 192 | 90 | Final plan hourly TN, PN, HN, ESS/PV and P2H indicators across eight scenarios |
| [`results/operation/operating_extrema.csv`](../../results/operation/operating_extrema.csv) | 23 | 8 | AC, hydrogen network and station operating extrema and annual summaries |
| [`results/operation/spring_high_tn_station_hourly.csv`](../../results/operation/spring_high_tn_station_hourly.csv) | 192 | 17 | Spring-high subset of the hourly station results |
| [`results/operation/tn_station_hourly.csv`](../../results/operation/tn_station_hourly.csv) | 1536 | 17 | Hourly station capacity, utilization, service and waiting time |
| [`results/out_of_sample/oos_daily.csv`](../../results/out_of_sample/oos_daily.csv) | 365 | 32 | 2018 daily operation under fixed investments, with numerical acceptance classifications |
| [`results/out_of_sample/oos_validation.csv`](../../results/out_of_sample/oos_validation.csv) | 8 | 33 | Initial eight representative-day evaluator verification records |
| [`results/out_of_sample/pv_2018_hourly.csv`](../../results/out_of_sample/pv_2018_hourly.csv) | 8760 | 13 | 2018 hourly PVGIS output and fixed-CET capacity factors |
| [`results/planning/case_comparison_costs.csv`](../../results/planning/case_comparison_costs.csv) | 3 | 10 | Annual planning objective and realized social cost components and AC minimum voltage by case |
| [`results/planning/case_plans.csv`](../../results/planning/case_plans.csv) | 20 | 7 | Station equipment and PV/ESS capacity by planning case |
| [`results/planning/final_plan.csv`](../../results/planning/final_plan.csv) | 8 | 7 | Final Case 3 build flags, equipment counts and site capacities |
| [`results/planning/sensitivity_plans.csv`](../../results/planning/sensitivity_plans.csv) | 8 | 94 | Demand and hydrogen price sensitivity, investment, accepted costs and checks |

## `data/dictionary/unit_consistency_audit.csv`

Unit conversions, annualization and model/report accounting conventions Data rows: 23.

Release exclusions from the archive columns: `code_source`.

| Field | Unit or type | Definition | Empty records |
|---|---|---|---:|
| `quantity` | identifier or text | Model quantity or accounting step audited | 0 |
| `model_unit` | unit label | Unit or scale in the optimization model or source calculation | 0 |
| `report_unit` | unit label | Unit or scale in reported engineering or economic results | 0 |
| `conversion_or_aggregation` | text | Description or expression for the corresponding unit conversion or cost aggregation | 0 |
| `audit_status` | category | Archived unit-audit status, including estimated or limited documentation | 0 |

## `data/input/capex_crf.csv`

Purchase prices, asset lifetimes and capital recovery factors Data rows: 7.

Release exclusions from the archive columns: `source`.

| Field | Unit or type | Definition | Empty records |
|---|---|---|---:|
| `asset` | identifier | Asset technology class | 0 |
| `parameter` | identifier | Source configuration key for the purchase cost | 0 |
| `purchase_input` | per row in unit | Unannualized investment cost per site, unit or nameplate capacity | 0 |
| `unit` | unit label | Unit for purchase_input | 0 |
| `real_discount_rate` | fraction/year | Real annual discount rate written as a decimal fraction | 0 |
| `lifetime_years` | year | Economic service life used in the recovery factor | 0 |
| `crf_per_year` | 1/year | Capital recovery factor converting purchase cost into an annual charge | 0 |
| `annual_unit_cost` | per row in annual_unit | Annualized cost per site, device or unit of installed capacity | 0 |
| `annual_unit` | unit label | Unit for annual_unit_cost | 0 |
| `status` | category | Status of the source cost as a case-study assumption | 0 |

## `data/input/hn_nodes.csv`

Hydrogen node roles, demands, and pressure and supply bounds Data rows: 20.

Release exclusions from the archive columns: `provenance`.

| Field | Unit or type | Definition | Empty records |
|---|---|---|---:|
| `node` | identifier | Hydrogen-network node number | 0 |
| `role` | category | Node role recorded in the synthetic node design | 0 |
| `physical_location_status` | text | Availability of verified physical coordinates for the model node | 0 |
| `candidate_hrs` | identifier (optional) | Mapped candidate HRS identifier H1–H4, blank when inapplicable | 16 |
| `p2h_injection` | Boolean | True at the P2H hydrogen injection node | 0 |
| `is_fixed_pressure_root` | Boolean | True at the external source with prescribed pressure | 0 |
| `unscaled_reference_kg_h` | kg/h | Original synthetic industrial base demand before the regional scaling factor | 0 |
| `base_demand_kg_h` | kg/h | Constant hourly industrial demand used in the revised planning case | 0 |
| `pressure_min_bar_g` | bar(g) | Nodal lower operating pressure, gauge | 0 |
| `pressure_max_bar_g` | bar(g) | Nodal upper operating pressure, gauge | 0 |
| `pressure_min_bar_a` | bar(a) | Nodal lower pressure in absolute units for hydraulic calculations | 0 |
| `pressure_max_bar_a` | bar(a) | Nodal upper pressure in absolute units for hydraulic calculations | 0 |
| `hrs_inlet_min_bar_g` | bar(g), optional | Minimum HRS inlet pressure on candidate HRS nodes only | 16 |
| `root_pressure_bar_g` | bar(g), optional | Fixed gauge pressure at the external source only | 19 |
| `root_external_supply_limit_kg_h` | kg/h, optional | External hydrogen supply limit on the source node | 19 |

## `data/input/hn_pipes.csv`

Hydrogen pipe geometry, gas properties and Weymouth coefficients Data rows: 19.

Release exclusions from the archive columns: `explicit_flow_cap_kg_h`, `source`.

| Field | Unit or type | Definition | Empty records |
|---|---|---|---:|
| `pipe` | identifier | Hydrogen pipe number | 0 |
| `from_node` | identifier | Tail of the prescribed pipe-flow orientation | 0 |
| `to_node` | identifier | Head of the prescribed pipe-flow orientation | 0 |
| `length_m` | m | Synthetic pipeline length adopted in the case | 0 |
| `inner_diameter_m` | m | Internal diameter used in the pressure-drop coefficient | 0 |
| `darcy_f` | dimensionless | Darcy friction factor | 0 |
| `compressibility_z` | dimensionless | Hydrogen compressibility factor used in the steady-state model | 0 |
| `temperature_K` | K | Nominal constant gas temperature | 0 |
| `specific_gas_constant_J_kg_K` | J/(kg K) | Specific gas constant of hydrogen, universal gas constant divided by molar mass | 0 |
| `weymouth_K_kg2_s2_Pa2` | (kg/s)^2/Pa^2 | Pressure-drop coefficient K with mass in kg/s and absolute pressure in Pa | 0 |
| `weymouth_K_kg2_h2_bar2` | (kg/h)^2/bar^2 | Pressure-drop coefficient K with mass in kg/h and absolute pressure in bar | 0 |
| `implied_pressure_box_flow_envelope_kg_h` | kg/h | Nonnegative pipe flow bound implied by the pressure box and conic constraint | 0 |
| `postcheck_velocity_screen_m_s` | m/s | Reference gas velocity for post-solve screening | 0 |
| `length_source` | category | Provenance class of the chosen case-study length | 0 |
| `diameter_source` | category | Provenance class of the chosen internal diameter | 0 |

## `data/input/hourly_tariffs.csv`

Hourly model electricity tariffs, hydrogen price and ESS throughput charge Data rows: 24.

Release exclusions from the archive columns: `source`.

| Field | Unit or type | Definition | Empty records |
|---|---|---|---:|
| `hour_1based` | index (1–24) | Model hour, one-based position within the representative day | 0 |
| `hour_0based` | index (0–23) | Zero-based hourly array index | 0 |
| `electricity_original_USD_kWh` | USD/kWh | Unscaled representative electricity price in the input shape | 0 |
| `electricity_applied_USD_kWh` | USD/kWh | Modeled electricity purchase tariff after rescaling the daily mean | 0 |
| `external_hydrogen_USD_kg` | USD/kg | Purchase price for external hydrogen supply | 0 |
| `ess_throughput_USD_MWh` | USD/MWh | ESS operating charge applied to both charge and discharge throughput | 0 |

## `data/input/model_parameters.csv`

Scalar physical and economic model parameters Data rows: 58.

Release exclusions from the archive columns: `provenance`.

| Field | Unit or type | Definition | Empty records |
|---|---|---|---:|
| `group` | category | Engineering, network, P2H or economic parameter group | 0 |
| `parameter` | identifier | Parameter key used in code or an explicit name for a derived value | 0 |
| `value` | per row in unit | Stored active or derived case-study parameter value | 0 |
| `unit` | unit label | Physical or numerical unit of value, defined separately for each row | 0 |

## `data/input/pn_branches.csv`

IEEE 33-bus distribution feeder branches and current limits Data rows: 32.

Release exclusions from the archive columns: `provenance`.

| Field | Unit or type | Definition | Empty records |
|---|---|---|---:|
| `branch` | identifier | In-service distribution branch number | 0 |
| `upstream` | identifier | Upstream distribution bus on the radial orientation | 0 |
| `downstream` | identifier | Downstream distribution bus on the radial orientation | 0 |
| `r_ohm` | Ω | Series branch resistance in physical units | 0 |
| `x_ohm` | Ω | Series branch reactance in physical units | 0 |
| `r_pu` | p.u. | Series branch resistance divided by the impedance base | 0 |
| `x_pu` | p.u. | Series branch reactance divided by the impedance base | 0 |
| `current_square_limit_pu2` | p.u.^2 | Upper limit on the squared branch current magnitude | 0 |
| `current_limit_A` | A | Physical branch current limit recovered from the squared per-unit limit | 0 |

## `data/input/pn_bus_base_loads.csv`

Bus base loads and voltage bounds Data rows: 33.

Release exclusions from the archive columns: `provenance`.

| Field | Unit or type | Definition | Empty records |
|---|---|---|---:|
| `bus` | identifier | Distribution-system bus number | 0 |
| `p_base_kW` | kW | Nominal active load before the hourly shape is applied | 0 |
| `q_base_kVAr` | kvar | Nominal reactive load before the hourly shape is applied | 0 |
| `voltage_min_pu` | p.u. | Lower bound on voltage magnitude | 0 |
| `voltage_max_pu` | p.u. | Upper bound on voltage magnitude | 0 |
| `fixed_root_voltage_pu` | p.u., optional | Prescribed voltage magnitude of the PN root only | 32 |

## `data/input/pn_hourly_loads.csv`

Hourly active and reactive bus demands Data rows: 792.

Release exclusions from the archive columns: `provenance`.

| Field | Unit or type | Definition | Empty records |
|---|---|---|---:|
| `hour_1based` | index (1–24) | One-based representative-day hour | 0 |
| `hour_0based` | index (0–23) | Zero-based hourly array index | 0 |
| `bus` | identifier | Distribution-system bus number | 0 |
| `load_shape_pu` | dimensionless | Common hourly multiplier of nominal active and reactive demand | 0 |
| `p_kW` | kW | Hourly active base load after applying the load shape | 0 |
| `q_kVAr` | kvar | Hourly reactive base load after applying the load shape | 0 |
| `p_pu` | p.u. | Hourly active base load on the model power base | 0 |
| `q_pu` | p.u. | Hourly reactive base load on the model power base | 0 |

## `data/input/pv_eight_scenarios.csv`

Hourly PV availability for eight representative days Data rows: 192.

Release exclusions from the archive columns: `from_csv_row`, `provenance`.

| Field | Unit or type | Definition | Empty records |
|---|---|---|---:|
| `scenario` | identifier | Normalized representative PV scenario identifier | 0 |
| `hour_1based` | index (1–24) | One-based hour within the representative day | 0 |
| `hour_0based` | index (0–23) | Zero-based hourly PV array index | 0 |
| `capacity_factor` | dimensionless | Available PV power divided by rated PV power at that hour | 0 |
| `availability_W_per_kWp` | W/kWp | Hourly available output per 1 kWp installed | 0 |
| `annual_weight_days` | days/year | Unrounded day count weight D_k, repeated for each hour of the same scenario | 0 |

## `data/input/pv_scenario_weights.csv`

Calendar-day weights and daily PV yield by scenario Data rows: 8.

Release exclusions from the archive columns: `provenance`.

| Field | Unit or type | Definition | Empty records |
|---|---|---|---:|
| `scenario` | identifier | Normalized representative PV scenario identifier | 0 |
| `source_label` | category | Original label in the archived PV weight table | 0 |
| `season` | category | Seasonal group used for clustering | 0 |
| `irradiance_class` | category | High/Low label ranked by total representative PV energy within the season | 0 |
| `sampled_days` | day count | Training days assigned to the representative cluster | 0 |
| `total_usable_days` | day count | Total valid days in the training pool across all clusters | 0 |
| `annual_weight_days` | days/year | Unrounded weight D_k = 365 × sampled_days / total_usable_days | 0 |
| `daily_energy_kWh_per_kWp` | kWh/kWp per representative day | Energy of the 24-hour centroid profile per installed PV capacity | 0 |

## `data/input/site_network_mappings.csv`

Cross-network station, service arc, and equipment mappings Data rows: 9.

Release exclusions from the archive columns: `source`.

| Field | Unit or type | Definition | Empty records |
|---|---|---|---:|
| `asset` | identifier | Candidate charging/refueling station identifier or the P2H interface | 0 |
| `direction_arc_1` | identifier (optional) | First directed TN service arc of the physical station | 1 |
| `direction_arc_2` | identifier (optional) | Reverse-direction TN service arc of the same physical station | 1 |
| `PN_node` | identifier | PN bus for charger/co-located PV/ESS, HRS auxiliary load, or P2H draw | 0 |
| `HN_node` | identifier (optional) | HN node for HRS withdrawal or P2H injection | 4 |
| `represented_equipment` | text | Description of the modeled equipment and coupling at the mapped asset | 0 |

## `data/input/solver_and_acceptance_tolerances.csv`

Solver settings and numerical acceptance thresholds Data rows: 29.

Release exclusions from the archive columns: `provenance`.

| Field | Unit or type | Definition | Empty records |
|---|---|---|---:|
| `group` | category | Solver, algorithm, original-model acceptance or postprocessing stage | 0 |
| `parameter` | identifier or text | Exact solver option, residual limit, or audit setting name | 0 |
| `value` | per row in unit | Archived numerical setting or threshold value | 0 |
| `unit` | unit label | Criterion-specific unit or solver-scale convention of value | 0 |

## `data/input/tn_arcs.csv`

Directed transportation arcs, BPR parameters, and path-screening costs Data rows: 88.

Release exclusions from the archive columns: `source`.

| Field | Unit or type | Definition | Empty records |
|---|---|---|---:|
| `arc` | identifier | Directed traffic arc identifier R1–R88 | 0 |
| `from_node` | identifier | Tail of the directed traffic arc | 0 |
| `to_node` | identifier | Head of the directed traffic arc | 0 |
| `optimization_arc_type` | category | Model role: BPR road, FCS service, HRS service, or connector/bypass | 0 |
| `physical_service_site` | identifier (optional) | Station F1–F4 or H1–H4 associated with a service arc | 72 |
| `active_BPR_capacity_veh_h` | vehicle/h, optional | Capacity used in the active BPR term for the specified road arc | 48 |
| `active_BPR_free_flow_min` | min, optional | Free-flow travel time used by the active BPR term, in minutes | 48 |
| `active_BPR_free_flow_h` | h, optional | The same active BPR free-flow travel time in hours | 48 |
| `route_screening_arc_cost` | nominal min per traversal | Fixed arc weight used by the route generator in the 1.5-times rule | 0 |
| `inherited_t0_min_for_reference` | min | Inherited V0 arc t0 listed for traceability; active BPR fields and final station parameters specify active operating terms | 0 |

## `data/input/tn_nodes.csv`

Physical and auxiliary transportation nodes Data rows: 47.

Release exclusions from the archive columns: `provenance`.

| Field | Unit or type | Definition | Empty records |
|---|---|---|---:|
| `node` | identifier | Traffic vertex identifier, T for original intersections or I for auxiliary vertices | 0 |
| `type` | category | Original intersection or auxiliary traffic-network vertex | 0 |

## `data/input/tn_od_hourly.csv`

Base case hourly origin–destination demand by vehicle class Data rows: 1152.

Release exclusions from the archive columns: `input_key`.

| Field | Unit or type | Definition | Empty records |
|---|---|---|---:|
| `scenario` | identifier | Regional traffic-demand case used by the final model | 0 |
| `vehicle_class` | category | E = EV requiring public charging; H = HV requiring public refueling; G = GV-type without public service in the TN | 0 |
| `od` | identifier | Class-specific directional origin–destination key joined to the path table | 0 |
| `hour_1based` | index (1–24) | One-based model hour within the daily OD profile | 0 |
| `hour_0based` | index (0–23) | Zero-based hourly index within the array | 0 |
| `demand_veh_h` | vehicle/h | Hourly calibrated demand for that class and ordered OD | 0 |
| `demand_pu` | p.u. | Demand expressed on the 1000 vehicle/h traffic base | 0 |
| `representative_day_hours` | h per time step | Length of one dispatch interval, one hour in this model | 0 |

## `data/input/tn_path_incidence.csv`

842 retained paths with arc sequences and the 88-arc incidence matrix Data rows: 842.

Release exclusions from the archive columns: `file`, `excel_row_1based`.

| Field | Unit or type | Definition | Empty records |
|---|---|---|---:|
| `od` | identifier | Class-specific directional origin–destination key | 0 |
| `vehicle_class` | category | E = EV; H = HV; G = GV-type | 0 |
| `path_index_0based` | index (0-based) | Zero-based route index within the source workbook/OD group | 0 |
| `ordered_arcs` | identifier list | Space-separated directed arc identifiers in travel order | 0 |
| `ordered_nodes` | identifier list | Space-separated nodes in travel order including origin and destination | 0 |
| `service_site` | identifier (optional) | Physical station identifier for route service; blank on GV-type routes | 170 |
| `screening_cost` | nominal min per route | Total fixed arc weight used in route filtering, with nominal service weights where applicable | 0 |
| `R1` | dimensionless binary (0/1) | Incidence of arc R1 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R2` | dimensionless binary (0/1) | Incidence of arc R2 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R3` | dimensionless binary (0/1) | Incidence of arc R3 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R4` | dimensionless binary (0/1) | Incidence of arc R4 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R5` | dimensionless binary (0/1) | Incidence of arc R5 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R6` | dimensionless binary (0/1) | Incidence of arc R6 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R7` | dimensionless binary (0/1) | Incidence of arc R7 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R8` | dimensionless binary (0/1) | Incidence of arc R8 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R9` | dimensionless binary (0/1) | Incidence of arc R9 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R10` | dimensionless binary (0/1) | Incidence of arc R10 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R11` | dimensionless binary (0/1) | Incidence of arc R11 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R12` | dimensionless binary (0/1) | Incidence of arc R12 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R13` | dimensionless binary (0/1) | Incidence of arc R13 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R14` | dimensionless binary (0/1) | Incidence of arc R14 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R15` | dimensionless binary (0/1) | Incidence of arc R15 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R16` | dimensionless binary (0/1) | Incidence of arc R16 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R17` | dimensionless binary (0/1) | Incidence of arc R17 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R18` | dimensionless binary (0/1) | Incidence of arc R18 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R19` | dimensionless binary (0/1) | Incidence of arc R19 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R20` | dimensionless binary (0/1) | Incidence of arc R20 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R21` | dimensionless binary (0/1) | Incidence of arc R21 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R22` | dimensionless binary (0/1) | Incidence of arc R22 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R23` | dimensionless binary (0/1) | Incidence of arc R23 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R24` | dimensionless binary (0/1) | Incidence of arc R24 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R25` | dimensionless binary (0/1) | Incidence of arc R25 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R26` | dimensionless binary (0/1) | Incidence of arc R26 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R27` | dimensionless binary (0/1) | Incidence of arc R27 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R28` | dimensionless binary (0/1) | Incidence of arc R28 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R29` | dimensionless binary (0/1) | Incidence of arc R29 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R30` | dimensionless binary (0/1) | Incidence of arc R30 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R31` | dimensionless binary (0/1) | Incidence of arc R31 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R32` | dimensionless binary (0/1) | Incidence of arc R32 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R33` | dimensionless binary (0/1) | Incidence of arc R33 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R34` | dimensionless binary (0/1) | Incidence of arc R34 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R35` | dimensionless binary (0/1) | Incidence of arc R35 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R36` | dimensionless binary (0/1) | Incidence of arc R36 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R37` | dimensionless binary (0/1) | Incidence of arc R37 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R38` | dimensionless binary (0/1) | Incidence of arc R38 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R39` | dimensionless binary (0/1) | Incidence of arc R39 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R40` | dimensionless binary (0/1) | Incidence of arc R40 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R41` | dimensionless binary (0/1) | Incidence of arc R41 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R42` | dimensionless binary (0/1) | Incidence of arc R42 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R43` | dimensionless binary (0/1) | Incidence of arc R43 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R44` | dimensionless binary (0/1) | Incidence of arc R44 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R45` | dimensionless binary (0/1) | Incidence of arc R45 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R46` | dimensionless binary (0/1) | Incidence of arc R46 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R47` | dimensionless binary (0/1) | Incidence of arc R47 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R48` | dimensionless binary (0/1) | Incidence of arc R48 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R49` | dimensionless binary (0/1) | Incidence of arc R49 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R50` | dimensionless binary (0/1) | Incidence of arc R50 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R51` | dimensionless binary (0/1) | Incidence of arc R51 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R52` | dimensionless binary (0/1) | Incidence of arc R52 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R53` | dimensionless binary (0/1) | Incidence of arc R53 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R54` | dimensionless binary (0/1) | Incidence of arc R54 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R55` | dimensionless binary (0/1) | Incidence of arc R55 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R56` | dimensionless binary (0/1) | Incidence of arc R56 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R57` | dimensionless binary (0/1) | Incidence of arc R57 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R58` | dimensionless binary (0/1) | Incidence of arc R58 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R59` | dimensionless binary (0/1) | Incidence of arc R59 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R60` | dimensionless binary (0/1) | Incidence of arc R60 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R61` | dimensionless binary (0/1) | Incidence of arc R61 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R62` | dimensionless binary (0/1) | Incidence of arc R62 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R63` | dimensionless binary (0/1) | Incidence of arc R63 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R64` | dimensionless binary (0/1) | Incidence of arc R64 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R65` | dimensionless binary (0/1) | Incidence of arc R65 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R66` | dimensionless binary (0/1) | Incidence of arc R66 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R67` | dimensionless binary (0/1) | Incidence of arc R67 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R68` | dimensionless binary (0/1) | Incidence of arc R68 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R69` | dimensionless binary (0/1) | Incidence of arc R69 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R70` | dimensionless binary (0/1) | Incidence of arc R70 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R71` | dimensionless binary (0/1) | Incidence of arc R71 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R72` | dimensionless binary (0/1) | Incidence of arc R72 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R73` | dimensionless binary (0/1) | Incidence of arc R73 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R74` | dimensionless binary (0/1) | Incidence of arc R74 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R75` | dimensionless binary (0/1) | Incidence of arc R75 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R76` | dimensionless binary (0/1) | Incidence of arc R76 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R77` | dimensionless binary (0/1) | Incidence of arc R77 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R78` | dimensionless binary (0/1) | Incidence of arc R78 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R79` | dimensionless binary (0/1) | Incidence of arc R79 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R80` | dimensionless binary (0/1) | Incidence of arc R80 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R81` | dimensionless binary (0/1) | Incidence of arc R81 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R82` | dimensionless binary (0/1) | Incidence of arc R82 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R83` | dimensionless binary (0/1) | Incidence of arc R83 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R84` | dimensionless binary (0/1) | Incidence of arc R84 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R85` | dimensionless binary (0/1) | Incidence of arc R85 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R86` | dimensionless binary (0/1) | Incidence of arc R86 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R87` | dimensionless binary (0/1) | Incidence of arc R87 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |
| `R88` | dimensionless binary (0/1) | Incidence of arc R88 in this path (1 present, 0 absent). Join to TN_ARCS.arc. | 0 |

## `figures_data/fig8_data.csv`

Archived GBD lower and upper bounds, gaps and feasibility-cut flags Data rows: 27.

A bound, gap or feasibility flag is empty if the trace did not record it for that iteration.

| Field | Unit or type | Definition | Empty records |
|---|---|---|---:|
| `master_iteration` | index | Master iteration number, with index 0 reserved for initialization. | 0 |
| `candidate_feasible` | Boolean | Recorded feasibility of the current master candidate. | 1 |
| `feasibility_cut_added` | Boolean | Whether a feasibility cut was added in this iteration. | 0 |
| `LB_USD_year` | USD/year | Lb. | 1 |
| `best_UB_USD_year` | USD/year | Best ub. | 0 |
| `relative_gap` | fraction | Relative optimization gap, reported as a fraction. | 1 |

## `figures_data/figure_convergence.csv`

Figure series for the final GBD convergence plot in its single-column layout Data rows: 27.

Release exclusions from the archive columns: `source`.

| Field | Unit or type | Definition | Empty records |
|---|---|---|---:|
| `master_iteration` | index | Master iteration number, with index 0 reserved for initialization. | 0 |
| `candidate_feasible` | Boolean | Recorded feasibility of the current master candidate. | 1 |
| `feasibility_cut_added` | Boolean | Whether a feasibility cut was added in this iteration. | 0 |
| `LB_USD_year` | USD/year | Lb. | 1 |
| `best_UB_USD_year` | USD/year | Best ub. | 0 |
| `relative_gap` | fraction | Relative optimization gap, reported as a fraction. | 1 |

## `figures_data/figure_hn_profiles.csv`

Hydrogen pressure, flow and estimated inventory profile figure series Data rows: 212.

Release exclusions from the archive columns: `selection`, `source`.

| Field | Unit or type | Definition | Empty records |
|---|---|---|---:|
| `panel` | identifier | Panel in the source plot or supplementary plot. | 0 |
| `metric_id` | identifier | Stable identifier of the physical or numerical metric. | 0 |
| `scenario` | identifier | Representative-day scenario identifier. | 0 |
| `hour_1based` | hour index | One-based model hour h for the interval [h-1, h). | 0 |
| `position` | identifier | Bus, pipe, station, or aggregate attached to the observation. | 192 |
| `value` | per row in unit | Physical, economic, or model value for the row. | 0 |
| `unit` | unit label | Unit used for the numerical value in this row. | 0 |
| `station` | station identifier | Station colocated with the plotted network node, where present. | 208 |
| `node_role` | category | Hydrogen node role in the plotted pressure profile. | 192 |
| `station_built` | Boolean | Whether the colocated station was built. | 208 |

## `figures_data/figure_joint_operation.csv`

Figure series for hourly coupled operation, with plotted-series flags Data rows: 1368.

Release exclusions from the archive columns: `source`.

| Field | Unit or type | Definition | Empty records |
|---|---|---|---:|
| `panel` | identifier | Panel in the source plot or supplementary plot. | 0 |
| `metric_id` | identifier | Stable identifier of the physical or numerical metric. | 0 |
| `scenario` | identifier | Representative-day scenario identifier. | 0 |
| `hour_1based` | hour index | One-based model hour h for the interval [h-1, h). | 0 |
| `position` | identifier | Bus, pipe, station, or aggregate attached to the observation. | 336 |
| `value` | per row in unit | Physical, economic, or model value for the row. | 0 |
| `unit` | unit label | Unit used for the numerical value in this row. | 0 |
| `plotted` | Boolean | Whether the datum is drawn in the corresponding release figure. | 0 |

## `figures_data/figure_out_of_sample.csv`

Figure series for 2018 accepted daily objective values and the planning reference Data rows: 365.

Release exclusions from the archive columns: `no_cost_marker_axes_y`, `source`, `planning_source`.

| Field | Unit or type | Definition | Empty records |
|---|---|---|---:|
| `date` | ISO 8601 date | Calendar day in fixed Central European Time (UTC+01:00). | 0 |
| `season` | category | Season of the representative day or calendar observation. | 0 |
| `classification` | category | Final daily feasibility or numerical-acceptance classification. | 0 |
| `accepted` | 0/1 | Whether the daily operating point passed the release acceptance check. | 0 |
| `Q_daily_usd` | USD/day | Daily operating objective, including the traffic potential cost. | 1 |
| `Q_plot_thousand_usd_day` | 10^3 USD/day | Daily operating objective in the units of the plot axis. | 1 |
| `planning_plot_usd_day` | USD/day | Planning plot. | 0 |
| `planning_unrounded_usd_day` | USD/day | Planning unrounded. | 0 |
| `plotted` | Boolean | Whether the datum is drawn in the corresponding release figure. | 0 |

## `figures_data/figure_pn_profiles.csv`

AC voltage, line and substation profile figure series Data rows: 258.

Release exclusions from the archive columns: `source`, `limits_source`.

| Field | Unit or type | Definition | Empty records |
|---|---|---|---:|
| `panel` | identifier | Panel in the source plot or supplementary plot. | 0 |
| `metric_id` | identifier | Stable identifier of the physical or numerical metric. | 0 |
| `scenario` | identifier | Representative-day scenario identifier. | 0 |
| `hour_1based` | hour index | One-based model hour h for the interval [h-1, h). | 0 |
| `position` | identifier | Bus, pipe, station, or aggregate attached to the observation. | 192 |
| `selection` | category | Criterion for selecting the observation, if applicable. | 192 |
| `value` | per row in unit | Physical, economic, or model value for the row. | 0 |
| `unit` | unit label | Unit used for the numerical value in this row. | 0 |
| `lower_limit` | per row in unit | Lower plotting or acceptance limit applying to this observation. | 96 |
| `upper_limit` | per row in unit | Upper plotting or acceptance limit applying to this observation. | 0 |

## `figures_data/figure_pv_availability.csv`

Figure series for representative PV capacity factors Data rows: 192.

Release exclusions from the archive columns: `source`, `weight_source`.

| Field | Unit or type | Definition | Empty records |
|---|---|---|---:|
| `scenario` | identifier | Representative-day scenario identifier. | 0 |
| `season` | category | Season of the representative day or calendar observation. | 0 |
| `light_class` | category | High- or low-irradiance class of the representative PV day. | 0 |
| `hour_1based` | hour index | One-based model hour h for the interval [h-1, h). | 0 |
| `value` | per row in unit | Physical, economic, or model value for the row. | 0 |
| `annual_weight_days` | as recorded | Recorded annual weight days. | 0 |

## `figures_data/figure_tn_profiles.csv`

Station utilization and representative-day wait figure series Data rows: 336.

Release exclusions from the archive columns: `selection`, `source`.

| Field | Unit or type | Definition | Empty records |
|---|---|---|---:|
| `panel` | identifier | Panel in the source plot or supplementary plot. | 0 |
| `metric_id` | identifier | Stable identifier of the physical or numerical metric. | 0 |
| `scenario` | identifier | Representative-day scenario identifier. | 0 |
| `hour_1based` | hour index | One-based model hour h for the interval [h-1, h). | 0 |
| `position` | identifier | Bus, pipe, station, or aggregate attached to the observation. | 0 |
| `value` | per row in unit | Physical, economic, or model value for the row. | 0 |
| `unit` | unit label | Unit used for the numerical value in this row. | 0 |

## `figures_data/model_parameter_table.csv`

Parameter and hourly tariff values used in the case-study table Data rows: 81.

Release exclusions from the archive columns: `parameter_source`, `archive_source`, `model_use`.

| Field | Unit or type | Definition | Empty records |
|---|---|---|---:|
| `category` | category | Parameter type or subject. | 0 |
| `parameter` | identifier | Model parameter or infrastructure decision identifier. | 0 |
| `label_zh` | as recorded | Recorded label zh. | 0 |
| `hour_1based` | hour index | One-based model hour h for the interval [h-1, h). | 57 |
| `value` | per row in unit | Physical, economic, or model value for the row. | 0 |
| `unit` | unit label | Unit used for the numerical value in this row. | 0 |
| `notes` | text | Explanation of any convention, caveat, or limit for the row. | 71 |

## `figures_data/road_parameters.csv`

Free-flow travel times and capacities of the 20 physical roads Data rows: 20.

Release exclusions from the archive columns: `final_arc_rows`, `physical_path_rows`, `road_topology_code`, `free_flow_code`, `capacity_code`, `model_integration`, `original_source`.

| Field | Unit or type | Definition | Empty records |
|---|---|---|---:|
| `physical_road` | road identifier | Bidirectional physical road identified by its two end nodes. | 0 |
| `from_node` | node identifier | Start node of the physical road. | 0 |
| `to_node` | node identifier | End node of the physical road. | 0 |
| `forward_bpr_arc` | arc identifier | Road link carrying forward BPR travel cost. | 0 |
| `reverse_bpr_arc` | arc identifier | Road link carrying reverse BPR travel cost. | 0 |
| `forward_through_arcs` | arc identifiers | Directed arc sequence traversed in the forward direction. | 0 |
| `reverse_through_arcs` | arc identifiers | Directed arc sequence traversed in the reverse direction. | 0 |
| `final_free_flow_min` | min | Final free flow. | 0 |
| `final_capacity_100_veh_h_per_direction` | 100 veh/h per direction | Final capacity. | 0 |
| `original_free_flow_min` | min | Original free flow. | 0 |
| `original_capacity_100_veh_h_per_direction` | 100 veh/h per direction | Original capacity. | 0 |
| `free_flow_difference_min` | min | Free flow difference. | 0 |
| `capacity_difference_100_veh_h` | 100 veh/h per direction | Capacity difference. | 0 |
| `changed_fields` | as recorded | Recorded changed fields. | 18 |

## `figures_data/tn_annual_avg_wait_hourly.csv`

Service- and scenario-weighted hourly annual-average waiting series used in the revised TN figure Data rows: 192.

The average is undefined if no service flow is available as a denominator.

Release exclusions from the archive columns: `station_archive_source`, `scenario_weights_source`.

| Field | Unit or type | Definition | Empty records |
|---|---|---|---:|
| `site` | identifier | Candidate FCS or HRS site identifier. | 0 |
| `hour_1based` | hour index | One-based model hour h for the interval [h-1, h). | 0 |
| `built` | Boolean | Whether the infrastructure site is built. | 0 |
| `annual_average_wait_min` | min | Annual average wait. | 24 |
| `weighted_service_flow_veh_per_year` | veh/year | Service flow accumulated with the annual scenario weights. | 0 |
| `weighted_wait_sum_min_veh_per_year` | min veh/year | Waiting minutes times the sum of scenario-weighted service counts. | 0 |
| `negative_flow_scenarios` | count | Number of scenarios with negative signed flow residue for this station-hour. | 0 |
| `definition_status` | category | Whether the weighted waiting statistic is defined or affected by numerical residue. | 0 |

## `figures_data/traffic_distribution.csv`

Original and revised intraday demand shares and 24-hour class distributions Data rows: 28.

Original-profile percentages and comparisons apply to period aggregate rows.

Release exclusions from the archive columns: `final_source`, `original_source`.

| Field | Unit or type | Definition | Empty records |
|---|---|---|---:|
| `row_type` | category | Whether the row describes a period aggregate or an individual hour. | 0 |
| `period` | category | Intraday demand period. | 0 |
| `hour_label` | time label | Clock-hour or interval label in the archived grouping. | 0 |
| `clock_hours_0based` | hour indices | Comma-separated zero-based clock hours included in the row. | 0 |
| `archive_hours_1based` | hour indices | Comma-separated one-based model hours included in the row. | 0 |
| `hourly_bins` | count | Number of hourly bins represented by the record. | 0 |
| `EV_trips` | veh per hourly bin or period | Number of ev trips. | 0 |
| `HV_trips` | veh per hourly bin or period | Number of hv trips. | 0 |
| `GV_type_trips` | veh per hourly bin or period | Number of gv type trips. | 0 |
| `all_trips` | veh per hourly bin or period | Number of all trips. | 0 |
| `EV_share_of_class_day_pct` | % | Ev share of class day. | 0 |
| `HV_share_of_class_day_pct` | % | Hv share of class day. | 0 |
| `GV_type_share_of_class_day_pct` | % | Gv type share of class day. | 0 |
| `all_share_of_day_pct` | % | All share of day. | 0 |
| `original_table_II_pct` | % | Corresponding percentage in the original four-period traffic profile. | 24 |
| `all_difference_vs_original_pp` | percentage points | All difference vs original. | 24 |
| `EV_difference_vs_original_pp` | percentage points | Ev difference vs original. | 24 |
| `HV_difference_vs_original_pp` | percentage points | Hv difference vs original. | 24 |
| `GV_type_difference_vs_original_pp` | percentage points | Gv type difference vs original. | 24 |

## `results/algorithm/convergence_v6i.csv`

Final GBD bounds, counters, elapsed times, and cut statistics Data rows: 27.

Initialization and unevaluated points leave unavailable bounds, gaps, times or candidate details empty.

Release exclusions from the archive columns: `master_solve_id`, `integer_plan_hash`, `full_plan_hash`, `source_solve_ids`, `elapsed_note`, `source_path`, `source_csv_line`.

| Field | Unit or type | Definition | Empty records |
|---|---|---|---:|
| `master_call` | index | Master solve index, with index 0 reserved for initialization. | 0 |
| `candidate_number` | index | Candidate evaluation index. | 2 |
| `point_role` | category | Role of the point in the decomposition history. | 0 |
| `integer_vector` | JSON array | Master investment vector in block order b_fcs, b_hrs, n_fcs, n_hrs, with four site entries per block. | 0 |
| `economic_calls` | count | Number of economic calls. | 0 |
| `conditional_reviews` | count | Number of conditional reviews within this evaluation. | 0 |
| `evidence_status` | category or JSON array | Supporting evidence or cut classification. | 0 |
| `LB_USD_year` | USD/year | Lb. | 1 |
| `UB_USD_year` | USD/year | Ub. | 0 |
| `absolute_gap_USD_year` | USD/year | Absolute gap. | 1 |
| `relative_gap` | fraction | Relative optimization gap, reported as a fraction. | 1 |
| `economic_cuts_cumulative` | count | Cumulative economic cuts in the run. | 0 |
| `ray_cuts_cumulative` | count | Cumulative ray-based feasibility cuts in the run. | 0 |
| `joint_optimizer_calls_cumulative` | as recorded | Recorded joint optimizer calls cumulative. | 0 |
| `elapsed_cumulative_s` | s | Elapsed cumulative. | 1 |

## `results/algorithm/performance_runs.csv`

Model sizes, performance, status and bound summaries for GBD and monolithic runs Data rows: 6.

A blank means that the statistic did not apply to the algorithm or was absent from the archived timing record.

Release exclusions from the archive columns: `source`, `source_log`, `size_source`.

| Field | Unit or type | Definition | Empty records |
|---|---|---|---:|
| `run` | identifier | Benchmark run or stochastic replicate identifier. | 0 |
| `case` | case label | Experiment or planning case identifier. | 0 |
| `algorithm` | category | Algorithm applied to the instance. | 0 |
| `model` | category | Model variant for this run. | 5 |
| `model_id` | identifier | Mathematical formulation identifier. | 0 |
| `paths` | count | Number of candidate traffic paths in the instance. | 0 |
| `ods` | count | Number of directed origin-destination pairs. | 0 |
| `scenarios` | count | Number of scenarios in the instance. | 0 |
| `terminal_status` | category | Recorded terminal status. | 0 |
| `native_UB_USD_year` | USD/year | Native ub. | 4 |
| `accepted_J_USD_year` | USD/year | Accepted j. | 1 |
| `own_LB_USD_year` | USD/year | Own lb. | 0 |
| `gap_rel` | fraction | Relative optimization gap. | 0 |
| `gap_context` | text | Basis and scope of the reported optimization gap. | 0 |
| `accepted_J_minus_LB_USD_year` | USD/year | Accepted j minus lb. | 2 |
| `total_search_wall_s` | s | Total search wall. | 0 |
| `additional_validation_wall_s` | s | Additional validation wall. | 4 |
| `sum_documented_phases_s` | s | Sum documented phases. | 5 |
| `build_s` | s | Build. | 2 |
| `first_compile_s` | s | First compile. | 3 |
| `native_mosek_s` | s | Native mosek. | 1 |
| `optimizer_call_wall_s` | s | Optimizer call wall. | 4 |
| `formal_MICP_calls` | count | Number of formal micp calls. | 4 |
| `separate_fixed_scenario_calls` | count | Number of separate fixed scenario calls. | 4 |
| `branch_nodes` | count | Number of branch nodes. | 4 |
| `original_operating_and_shared_scalars` | count | Number of original operating and shared scalars. | 4 |
| `original_total_scalars` | count | Number of original total scalars. | 4 |
| `original_scalar_equalities` | count | Number of original scalar equalities. | 2 |
| `original_scalar_inequalities` | count | Number of original scalar inequalities. | 2 |
| `original_plan_integers` | count | Number of original plan integers. | 1 |
| `SOC_count` | count | Number of second-order cone expressions. | 3 |
| `exponential_cones` | count | Number of exponential cones. | 3 |
| `native_scalar_variables` | count | Number of native scalar variables. | 2 |
| `native_rows` | count | Number of native rows. | 2 |
| `native_cones` | count | Number of native cones. | 2 |
| `native_integers` | count | Number of native integers. | 2 |
| `gate_note` | as recorded | Recorded gate note. | 0 |
| `successful_session_wall_s` | s | Successful session wall. | 5 |
| `initial_interrupted_stage_s` | s | Initial interrupted stage. | 5 |
| `validation_time_included_s` | s | Validation time included. | 5 |
| `master_native_runtime_s` | s | Master native runtime. | 4 |
| `master_wall_s` | s | Master wall. | 2 |
| `master_time_definition` | as recorded | Recorded master time definition. | 2 |
| `economic_wall_s` | s | Economic wall. | 2 |
| `master_calls` | count | Number of master calls. | 3 |
| `candidates` | count | Number of evaluated candidate plans. | 2 |
| `economic_calls` | count | Number of economic calls. | 2 |
| `restoration_calls` | count | Number of restoration calls. | 2 |
| `economic_cuts` | count | Number of economic cuts. | 3 |
| `ray_cuts` | count | Number of ray cuts. | 4 |
| `restoration_cuts` | count | Number of restoration cuts. | 4 |
| `original_expression_rows` | count | Number of original expression rows. | 4 |
| `master_variables` | count | Number of master variables. | 2 |
| `master_final_rows` | count | Number of master final rows. | 2 |
| `native_mosek_timed_calls` | count | Number of native mosek timed calls. | 5 |
| `restoration_wall_s` | s | Restoration wall. | 4 |
| `other_wall_s` | s | Other wall. | 4 |
| `standalone_diagnostics` | JSON or text | Archived standalone diagnostics. | 5 |
| `feasibility_cuts` | count | Number of feasibility cuts. | 5 |
| `quarantined_cuts` | count | Number of quarantined cuts. | 5 |

## `results/algorithm/pso_runs.csv`

Completed B1 PSO and PSO–GA benchmark runs with algorithm and validation metrics Data rows: 6.

Release exclusions from the archive columns: `best_solve_id`, `heuristic_own_LB_USD_year`, `heuristic_own_gap_fraction`, `run_source`, `configuration_source`, `candidate_records`, `best_validation_source`, `minimum_archived_native_calls`, `toy_score`.

| Field | Unit or type | Definition | Empty records |
|---|---|---|---:|
| `run` | identifier | Benchmark run or stochastic replicate identifier. | 0 |
| `evidence_class` | category | Whether the record is a completed benchmark, partial checkpoint summary, or synthetic test. | 0 |
| `algorithm` | category | Algorithm applied to the instance. | 0 |
| `seed` | integer | Random seed used by the heuristic. | 0 |
| `model_id` | identifier | Mathematical formulation identifier. | 0 |
| `case` | case label | Experiment or planning case identifier. | 0 |
| `paths` | count | Number of candidate traffic paths in the instance. | 0 |
| `scenarios` | count | Number of scenarios in the instance. | 0 |
| `season_profile` | identifier | PV season/day label used for the benchmark. | 0 |
| `representative_days` | days/year | Total annual weight of the modeled representative day or days. | 0 |
| `evaluator` | category | Method used to evaluate a candidate. | 0 |
| `configured_updates` | count | Configured maximum heuristic updates. | 0 |
| `completed_iteration` | count | Last heuristic update reached. | 0 |
| `termination` | category | Recorded algorithm termination reason. | 0 |
| `termination_rule` | text | Rule used to stop the search. | 0 |
| `population` | count | Number of candidate particles in the heuristic population. | 0 |
| `inertia_start` | particle-swarm coefficient | Initial coefficient on retained particle velocity. | 0 |
| `inertia_end` | particle-swarm coefficient | Final coefficient on retained particle velocity. | 0 |
| `cognitive` | particle-swarm coefficient | Coefficient on movement toward each particle's best position. | 0 |
| `social` | particle-swarm coefficient | Coefficient on movement toward the swarm's best position. | 0 |
| `velocity_fraction` | fraction | Recorded velocity fraction. | 0 |
| `use_ga` | Boolean | Whether genetic operators were enabled for the run. | 0 |
| `ga_fraction` | fraction | Recorded ga fraction. | 0 |
| `crossover_probability` | fraction | Recorded crossover probability. | 0 |
| `mutation_probability` | fraction | Recorded mutation probability. | 0 |
| `tournament_size` | count | Number of competitors in each genetic-algorithm tournament. | 0 |
| `coverage_aware_initialization` | Boolean | Whether the initial heuristic population accounts for service coverage. | 0 |
| `solver_threads` | count | Configured solver thread count. | 0 |
| `solver_time_limit_s` | s | Solver time limit. | 0 |
| `best_J_USD_year` | USD/year | Best j. | 0 |
| `search_wall_s` | s | Search wall. | 0 |
| `requests` | count | Candidate-evaluation requests, including cache hits. | 0 |
| `unique_candidates` | count | Distinct plans submitted for evaluation. | 0 |
| `unique_accepted` | count | Distinct plans with accepted evaluations. | 0 |
| `unique_unaccepted` | count | Distinct plans without accepted evaluations. | 0 |
| `unique_with_native_infeas_certificate` | count | Distinct plans with an archived infeasibility certificate. | 0 |
| `unaccepted_other_statuses_json` | JSON or text | Archived unaccepted other statuses json. | 0 |
| `native_optimizer_calls` | count | Number of native optimizer calls. | 0 |
| `recorded_candidate_cache_rows` | count | Number of recorded candidate cache rows. | 0 |
| `original_conic_primal_saved` | Boolean | Whether the stated run archived its conic primal for verification. | 0 |
| `post_search_audit_s` | s | Post search audit. | 0 |
| `validation_conic_solves` | count | Number of conic solves used to validate the selected solution. | 0 |
| `AC_converged_24` | Boolean | Whether the AC power flow converged for all 24 hours. | 0 |
| `AC_voltage_lower_status` | category | Recorded AC voltage lower status. | 0 |
| `HN_strict_input` | Boolean or acceptance label | Outcome of the strict hydrogen-network input check. | 0 |
| `Wardrop_strict_pass` | Boolean | Whether the stated Wardrop equilibrium check met its strict acceptance threshold. | 0 |
| `archived_SOC_absolute_gap_pu2` | p.u.^2 | Archived soc absolute gap. | 0 |
| `archived_Gan_label` | category | Recorded archived gan label. | 0 |
| `minus_B1_monolithic_native_incumbent_USD_year` | USD/year | Minus b1 monolithic native incumbent. | 0 |
| `relative_to_B1_monolithic_native_incumbent_fraction` | fraction | Recorded relative to b1 monolithic native incumbent fraction. | 0 |
| `minus_B1_V6K_GBD_accepted_USD_year` | USD/year | Minus b1 v6k gbd accepted. | 0 |
| `relative_to_B1_V6K_GBD_accepted_fraction` | fraction | Recorded relative to b1 v6k gbd accepted fraction. | 0 |
| `minus_B1_V6A_GBD_accepted_USD_year` | USD/year | Minus b1 v6a gbd accepted. | 0 |
| `relative_to_B1_V6A_GBD_accepted_fraction` | fraction | Recorded relative to b1 v6a gbd accepted fraction. | 0 |
| `b_fcs_1` | 0/1 | FCS build indicator at candidate site 1. | 0 |
| `b_fcs_2` | 0/1 | FCS build indicator at candidate site 2. | 0 |
| `b_fcs_3` | 0/1 | FCS build indicator at candidate site 3. | 0 |
| `b_fcs_4` | 0/1 | FCS build indicator at candidate site 4. | 0 |
| `b_hrs_1` | 0/1 | HRS build indicator at candidate site 1. | 0 |
| `b_hrs_2` | 0/1 | HRS build indicator at candidate site 2. | 0 |
| `b_hrs_3` | 0/1 | HRS build indicator at candidate site 3. | 0 |
| `b_hrs_4` | 0/1 | HRS build indicator at candidate site 4. | 0 |
| `n_fcs_1` | count | Installed FCS device count at candidate site 1. | 0 |
| `n_fcs_2` | count | Installed FCS device count at candidate site 2. | 0 |
| `n_fcs_3` | count | Installed FCS device count at candidate site 3. | 0 |
| `n_fcs_4` | count | Installed FCS device count at candidate site 4. | 0 |
| `n_hrs_1` | count | Installed HRS device count at candidate site 1. | 0 |
| `n_hrs_2` | count | Installed HRS device count at candidate site 2. | 0 |
| `n_hrs_3` | count | Installed HRS device count at candidate site 3. | 0 |
| `n_hrs_4` | count | Installed HRS device count at candidate site 4. | 0 |
| `pv_mw_1` | MW | Installed PV capacity at candidate site 1. | 0 |
| `pv_mw_2` | MW | Installed PV capacity at candidate site 2. | 0 |
| `pv_mw_3` | MW | Installed PV capacity at candidate site 3. | 0 |
| `pv_mw_4` | MW | Installed PV capacity at candidate site 4. | 0 |
| `ess_mwh_1` | MWh | Installed ESS energy capacity at candidate site 1. | 0 |
| `ess_mwh_2` | MWh | Installed ESS energy capacity at candidate site 2. | 0 |
| `ess_mwh_3` | MWh | Installed ESS energy capacity at candidate site 3. | 0 |
| `ess_mwh_4` | MWh | Installed ESS energy capacity at candidate site 4. | 0 |

## `results/operation/final_plan_profiles.csv`

Final plan hourly TN, PN, HN, ESS/PV and P2H indicators across eight scenarios Data rows: 192.

Release exclusions from the archive columns: `H1_utilization_pct`, `H1_davidson_wait_min`.

| Field | Unit or type | Definition | Empty records |
|---|---|---|---:|
| `scenario` | identifier | Representative-day scenario identifier. | 0 |
| `hour_1based` | hour index | One-based model hour h for the interval [h-1, h). | 0 |
| `hour_start_0based` | hour index | Start hour h-1 of the one-hour interval. | 0 |
| `scenario_weight_days_per_year` | days/year | Number of days per year represented by this scenario. | 0 |
| `pv_capacity_factor` | fraction | PV power divided by installed PV capacity. | 0 |
| `p2h_electrolysis_mw` | MW | P2h electrolysis. | 0 |
| `p2h_output_compression_mw` | MW | P2h output compression. | 0 |
| `p2h_total_electric_load_mw` | MW | P2h total electric load. | 0 |
| `p2h_kg_h` | kg/h | P2h. | 0 |
| `hn_external_kg_h` | kg/h | Hn external. | 0 |
| `hn_inventory_estimated_kg` | kg | Hn inventory estimated. | 0 |
| `socp_line1_current_a` | A | Socp line1 current. | 0 |
| `socp_line1_loading_pct` | % | Socp line1 loading. | 0 |
| `ac_line1_current_a` | A | Ac line1 current. | 0 |
| `ac_line1_loading_pct` | % | Ac line1 loading. | 0 |
| `socp_substation_mva` | MVA | Socp substation. | 0 |
| `socp_substation_loading_pct` | % | Socp substation loading. | 0 |
| `ac_substation_mva` | MVA | Ac substation. | 0 |
| `ac_substation_loading_pct` | % | Ac substation loading. | 0 |
| `socp_grid_import_mw` | MW | Socp grid import. | 0 |
| `socp_grid_reactive_mvar` | MVAr | Socp grid reactive. | 0 |
| `ac_grid_import_mw` | MW | Ac grid import. | 0 |
| `ac_grid_reactive_mvar` | MVAr | Ac grid reactive. | 0 |
| `ac_converged` | Boolean | Whether the independent AC power flow converged. | 0 |
| `pv_available_mw` | MW | Pv available. | 0 |
| `pv_dispatched_mw` | MW | Pv dispatched. | 0 |
| `pv_curtailment_mw` | MW | Pv curtailment. | 0 |
| `socp_voltage_min_pu` | p.u. | Socp voltage min. | 0 |
| `socp_voltage_min_pu_position` | node identifier | Node or bus at which the SOCP voltage min pu occurs. | 0 |
| `socp_voltage_max_pu` | p.u. | Socp voltage max. | 0 |
| `socp_voltage_max_pu_position` | node identifier | Node or bus at which the SOCP voltage max pu occurs. | 0 |
| `ac_voltage_min_pu` | p.u. | Ac voltage min. | 0 |
| `ac_voltage_min_pu_position` | node identifier | Node or bus at which the AC voltage min pu occurs. | 0 |
| `ac_voltage_max_pu` | p.u. | Ac voltage max. | 0 |
| `ac_voltage_max_pu_position` | node identifier | Node or bus at which the AC voltage max pu occurs. | 0 |
| `hn_relaxed_pressure_min_barg` | bar(g) | Hn relaxed pressure min. | 0 |
| `hn_relaxed_pressure_min_barg_position` | node identifier | Node or bus at which the HN relaxed pressure min barg occurs. | 0 |
| `hn_relaxed_pressure_max_barg` | bar(g) | Hn relaxed pressure max. | 0 |
| `hn_relaxed_pressure_max_barg_position` | node identifier | Node or bus at which the HN relaxed pressure max barg occurs. | 0 |
| `hn_reconstructed_pressure_min_barg` | bar(g) | Hn reconstructed pressure min. | 0 |
| `hn_reconstructed_pressure_min_barg_position` | node identifier | Node or bus at which the HN reconstructed pressure min barg occurs. | 0 |
| `hn_reconstructed_pressure_max_barg` | bar(g) | Hn reconstructed pressure max. | 0 |
| `hn_reconstructed_pressure_max_barg_position` | node identifier | Node or bus at which the HN reconstructed pressure max barg occurs. | 0 |
| `hn_pipe_01_kg_h` | kg/h | Signed mass flow through directed HN pipe 1. | 0 |
| `hn_pipe_02_kg_h` | kg/h | Signed mass flow through directed HN pipe 2. | 0 |
| `hn_pipe_03_kg_h` | kg/h | Signed mass flow through directed HN pipe 3. | 0 |
| `hn_pipe_04_kg_h` | kg/h | Signed mass flow through directed HN pipe 4. | 0 |
| `hn_pipe_05_kg_h` | kg/h | Signed mass flow through directed HN pipe 5. | 0 |
| `hn_pipe_06_kg_h` | kg/h | Signed mass flow through directed HN pipe 6. | 0 |
| `hn_pipe_07_kg_h` | kg/h | Signed mass flow through directed HN pipe 7. | 0 |
| `hn_pipe_08_kg_h` | kg/h | Signed mass flow through directed HN pipe 8. | 0 |
| `hn_pipe_09_kg_h` | kg/h | Signed mass flow through directed HN pipe 9. | 0 |
| `hn_pipe_10_kg_h` | kg/h | Signed mass flow through directed HN pipe 10. | 0 |
| `hn_pipe_11_kg_h` | kg/h | Signed mass flow through directed HN pipe 11. | 0 |
| `hn_pipe_12_kg_h` | kg/h | Signed mass flow through directed HN pipe 12. | 0 |
| `hn_pipe_13_kg_h` | kg/h | Signed mass flow through directed HN pipe 13. | 0 |
| `hn_pipe_14_kg_h` | kg/h | Signed mass flow through directed HN pipe 14. | 0 |
| `hn_pipe_15_kg_h` | kg/h | Signed mass flow through directed HN pipe 15. | 0 |
| `hn_pipe_16_kg_h` | kg/h | Signed mass flow through directed HN pipe 16. | 0 |
| `hn_pipe_17_kg_h` | kg/h | Signed mass flow through directed HN pipe 17. | 0 |
| `hn_pipe_18_kg_h` | kg/h | Signed mass flow through directed HN pipe 18. | 0 |
| `hn_pipe_19_kg_h` | kg/h | Signed mass flow through directed HN pipe 19. | 0 |
| `F1_service_veh_h` | veh/h | F1 aggregate vehicle service flow. | 0 |
| `F1_utilization_pct` | % | F1 service flow as a percentage of installed capacity. | 0 |
| `F1_davidson_wait_min` | min | F1 Davidson waiting time, excluding base service time. | 0 |
| `F2_service_veh_h` | veh/h | F2 aggregate vehicle service flow. | 0 |
| `F2_utilization_pct` | % | F2 service flow as a percentage of installed capacity. | 0 |
| `F2_davidson_wait_min` | min | F2 Davidson waiting time, excluding base service time. | 0 |
| `F3_service_veh_h` | veh/h | F3 aggregate vehicle service flow. | 0 |
| `F3_utilization_pct` | % | F3 service flow as a percentage of installed capacity. | 0 |
| `F3_davidson_wait_min` | min | F3 Davidson waiting time, excluding base service time. | 0 |
| `F4_service_veh_h` | veh/h | F4 aggregate vehicle service flow. | 0 |
| `F4_utilization_pct` | % | F4 service flow as a percentage of installed capacity. | 0 |
| `F4_davidson_wait_min` | min | F4 Davidson waiting time, excluding base service time. | 0 |
| `fcs_total_service_veh_h` | veh/h | Fcs total service. | 0 |
| `H1_service_veh_h` | veh/h | H1 aggregate vehicle service flow. | 0 |
| `H1_dispenser_kg_h` | kg/h | H1 signed hydrogen dispensing rate. | 0 |
| `H2_service_veh_h` | veh/h | H2 aggregate vehicle service flow. | 0 |
| `H2_utilization_pct` | % | H2 service flow as a percentage of installed capacity. | 0 |
| `H2_davidson_wait_min` | min | H2 Davidson waiting time, excluding base service time. | 0 |
| `H2_dispenser_kg_h` | kg/h | H2 signed hydrogen dispensing rate. | 0 |
| `H3_service_veh_h` | veh/h | H3 aggregate vehicle service flow. | 0 |
| `H3_utilization_pct` | % | H3 service flow as a percentage of installed capacity. | 0 |
| `H3_davidson_wait_min` | min | H3 Davidson waiting time, excluding base service time. | 0 |
| `H3_dispenser_kg_h` | kg/h | H3 signed hydrogen dispensing rate. | 0 |
| `H4_service_veh_h` | veh/h | H4 aggregate vehicle service flow. | 0 |
| `H4_utilization_pct` | % | H4 service flow as a percentage of installed capacity. | 0 |
| `H4_davidson_wait_min` | min | H4 Davidson waiting time, excluding base service time. | 0 |
| `H4_dispenser_kg_h` | kg/h | H4 signed hydrogen dispensing rate. | 0 |
| `hrs_total_service_veh_h` | veh/h | Hrs total service. | 0 |

## `results/operation/operating_extrema.csv`

AC, hydrogen network and station operating extrema and annual summaries Data rows: 23.

Release exclusions from the archive columns: `source`.

| Field | Unit or type | Definition | Empty records |
|---|---|---|---:|
| `metric_id` | identifier | Stable identifier of the physical or numerical metric. | 0 |
| `metric` | text | Display label of the summarized metric. | 0 |
| `value` | per row in unit | Physical, economic, or model value for the row. | 1 |
| `unit` | unit label | Unit used for the numerical value in this row. | 0 |
| `scenario` | identifier | Representative-day scenario identifier. | 0 |
| `hour_1based` | hour index | One-based model hour h for the interval [h-1, h). | 8 |
| `location` | identifier | Identifier or label for location. | 0 |
| `note` | text | Explanation of any convention, caveat, or limit for the row. | 6 |

## `results/operation/spring_high_tn_station_hourly.csv`

Spring-high subset of the hourly station results Data rows: 192.

Release exclusions from the archive columns: `mapping_source`, `source`.

| Field | Unit or type | Definition | Empty records |
|---|---|---|---:|
| `scenario` | identifier | Representative-day scenario identifier. | 0 |
| `hour_1based` | hour index | One-based model hour h for the interval [h-1, h). | 0 |
| `hour_start_0based` | hour index | Start hour h-1 of the one-hour interval. | 0 |
| `scenario_weight_days_per_year` | days/year | Number of days per year represented by this scenario. | 0 |
| `site` | identifier | Candidate FCS or HRS site identifier. | 0 |
| `site_type` | category | Station type, either FCS or HRS. | 0 |
| `built` | Boolean | Whether the infrastructure site is built. | 0 |
| `units` | count | Installed number of compatible charging or dispensing devices. | 0 |
| `unit_service_rate_veh_h` | veh/h | Unit service rate. | 0 |
| `capacity_veh_h` | veh/h | Capacity. | 0 |
| `base_service_min` | min | Base service. | 0 |
| `arc_1` | identifier | Identifier or label for arc 1. | 0 |
| `arc_2` | identifier | Identifier or label for arc 2. | 0 |
| `service_flow_veh_h` | veh/h | Service flow. | 0 |
| `utilization_pct` | % | Utilization. | 24 |
| `davidson_wait_min` | min | Davidson wait. | 24 |
| `total_station_time_min` | min | Total station time. | 24 |

## `results/operation/tn_station_hourly.csv`

Hourly station capacity, utilization, service and waiting time Data rows: 1536.

Utilization and waiting time can be undefined for unbuilt sites.

Release exclusions from the archive columns: `mapping_source`, `source`.

| Field | Unit or type | Definition | Empty records |
|---|---|---|---:|
| `scenario` | identifier | Representative-day scenario identifier. | 0 |
| `hour_1based` | hour index | One-based model hour h for the interval [h-1, h). | 0 |
| `hour_start_0based` | hour index | Start hour h-1 of the one-hour interval. | 0 |
| `scenario_weight_days_per_year` | days/year | Number of days per year represented by this scenario. | 0 |
| `site` | identifier | Candidate FCS or HRS site identifier. | 0 |
| `site_type` | category | Station type, either FCS or HRS. | 0 |
| `built` | Boolean | Whether the infrastructure site is built. | 0 |
| `units` | count | Installed number of compatible charging or dispensing devices. | 0 |
| `unit_service_rate_veh_h` | veh/h | Unit service rate. | 0 |
| `capacity_veh_h` | veh/h | Capacity. | 0 |
| `base_service_min` | min | Base service. | 0 |
| `arc_1` | identifier | Identifier or label for arc 1. | 0 |
| `arc_2` | identifier | Identifier or label for arc 2. | 0 |
| `service_flow_veh_h` | veh/h | Service flow. | 0 |
| `utilization_pct` | % | Utilization. | 192 |
| `davidson_wait_min` | min | Davidson wait. | 192 |
| `total_station_time_min` | min | Total station time. | 192 |

## `results/out_of_sample/oos_daily.csv`

2018 daily operation under fixed investments, with numerical acceptance classifications Data rows: 365.

Review fields are empty when a review was unnecessary. Accepted daily performance fields are empty for a day that failed numerical acceptance.

Release exclusions from the archive columns: `infeasibility_certificate_solve_ids`, `regular_evidence_directory`, `regular_solve_id`, `review_evidence_directory`, `review_solve_id`, `selected_solve_id`.

| Field | Unit or type | Definition | Empty records |
|---|---|---|---:|
| `date` | ISO 8601 date | Calendar day in fixed Central European Time (UTC+01:00). | 0 |
| `season` | category | Season of the representative day or calendar observation. | 0 |
| `regular_status` | category | Recorded regular status. | 0 |
| `regular_native_solution_status` | category | Recorded regular native solution status. | 0 |
| `regular_native_problem_status` | category | Recorded regular native problem status. | 0 |
| `regular_acceptance_status` | category | Recorded regular acceptance status. | 0 |
| `review_trigger` | category | Condition that triggered a review, when a review occurred. | 281 |
| `review_status` | category | Recorded review status. | 281 |
| `review_native_solution_status` | category | Recorded review native solution status. | 281 |
| `review_native_problem_status` | category | Recorded review native problem status. | 281 |
| `review_acceptance_status` | category | Recorded review acceptance status. | 281 |
| `classification` | category | Final daily feasibility or numerical-acceptance classification. | 0 |
| `acceptance_status` | category | Recorded acceptance status. | 0 |
| `math_primal_pass` | Boolean | Whether the documented numerical primal-feasibility check passed. | 0 |
| `reason` | text | Reason for the recorded acceptance outcome. | 364 |
| `Q_daily_usd` | USD/day | Daily operating objective, including the traffic potential cost. | 1 |
| `SC_daily_usd` | USD/day | Daily realized social operating costs. | 1 |
| `grid_electricity_mwh` | MWh | Grid electricity. | 1 |
| `h2_import_kg` | kg | H2 import. | 1 |
| `p2h_electrolysis_mwh` | MWh | P2h electrolysis. | 1 |
| `p2h_compression_mwh` | MWh | P2h compression. | 1 |
| `p2h_total_mwh` | MWh | P2h total. | 1 |
| `pv_available_mwh` | MWh | Pv available. | 1 |
| `pv_curtailment_mwh` | MWh | Pv curtailment. | 1 |
| `fcs_max_utilization_pct` | % | Fcs max utilization. | 1 |
| `hrs_max_utilization_pct` | % | Hrs max utilization. | 1 |
| `socp_line1_peak_pct` | % | Socp line1 peak. | 1 |
| `socp_substation_peak_pct` | % | Socp substation peak. | 1 |
| `failed_service_arc_diagnostics` | JSON or text | Archived failed service arc diagnostics. | 364 |
| `regular_actual_optimize_calls` | count | Number of regular actual optimize calls. | 0 |
| `review_actual_optimize_calls` | count | Number of review actual optimize calls. | 281 |
| `review_attempted` | Boolean | Whether a conditional review solve was attempted for this date. | 0 |

## `results/out_of_sample/oos_validation.csv`

Initial eight representative-day evaluator verification records Data rows: 8.

Only applicable validation fields are reported. Operating results can be empty for an unaccepted test.

Release exclusions from the archive columns: `date`, `season`, `solve_id`, `plan_hash`, `pv_capacity_factor_sha256`, `error`, `evidence_directory`.

| Field | Unit or type | Definition | Empty records |
|---|---|---|---:|
| `phase` | identifier | Evaluation phase in the fixed-plan replay. | 0 |
| `label` | identifier | Identifier or label for label. | 0 |
| `cvxpy_status` | category | Recorded cvxpy status. | 0 |
| `native_termination_code` | category | Terminal reason returned by the numerical optimizer. | 0 |
| `native_problem_status` | category | Recorded native problem status. | 0 |
| `native_solution_status` | category | Recorded native solution status. | 0 |
| `native_optimizer_s` | s | Native optimizer. | 0 |
| `actual_optimize_calls` | count | Number of actual optimize calls. | 0 |
| `acceptance_status` | category | Recorded acceptance status. | 0 |
| `raw_source_pass` | Boolean | Whether the archived raw-solution check passed. | 0 |
| `math_primal_pass` | Boolean | Whether the documented numerical primal-feasibility check passed. | 0 |
| `Q_daily_usd` | USD/day | Daily operating objective, including the traffic potential cost. | 1 |
| `SC_daily_usd` | USD/day | Daily realized social operating costs. | 1 |
| `grid_electricity_mwh` | MWh | Grid electricity. | 1 |
| `grid_peak_mw` | MW | Grid peak. | 1 |
| `h2_import_kg` | kg | H2 import. | 1 |
| `h2_import_peak_kg_h` | kg/h | H2 import peak. | 1 |
| `p2h_electrolysis_mwh` | MWh | P2h electrolysis. | 1 |
| `p2h_compression_mwh` | MWh | P2h compression. | 1 |
| `p2h_total_mwh` | MWh | P2h total. | 1 |
| `pv_available_mwh` | MWh | Pv available. | 1 |
| `pv_used_mwh` | MWh | Pv used. | 1 |
| `pv_curtailment_mwh` | MWh | Pv curtailment. | 1 |
| `fcs_max_utilization_pct` | % | Fcs max utilization. | 1 |
| `hrs_max_utilization_pct` | % | Hrs max utilization. | 1 |
| `socp_line1_peak_pct` | % | Socp line1 peak. | 1 |
| `socp_substation_peak_pct` | % | Socp substation peak. | 1 |
| `Q_reference_daily_usd` | USD/day | Archived daily operating-objective reference for this validation case. | 0 |
| `Q_difference_daily_usd` | USD/day | Daily operating objective minus its reference value. | 1 |
| `Q_relative_abs_difference` | fraction | Absolute relative deviation from the daily reference objective. | 1 |
| `S5_relative_Q_and_primal_pass` | Boolean | Boolean combination of the objective agreement and primal acceptance checks. | 0 |
| `compile_or_apply_s` | s | Compile or apply. | 0 |
| `wall_s` | s | Wall. | 0 |

## `results/out_of_sample/pv_2018_hourly.csv`

2018 hourly PVGIS output and fixed-CET capacity factors Data rows: 8760.

| Field | Unit or type | Definition | Empty records |
|---|---|---|---:|
| `time` | PVGIS timestamp | Original PVGIS UTC hour stamp. | 0 |
| `P` | W | PVGIS electrical power for the reference 1 kWp PV installation. | 0 |
| `G(i)` | W/m^2 | PVGIS global irradiance in the plane of the PV modules. | 0 |
| `H_sun` | degrees | Solar elevation reported by PVGIS. | 0 |
| `T2m` | degrees C | PVGIS outdoor air temperature at 2 m height. | 0 |
| `WS10m` | m/s | PVGIS wind speed at 10 m above ground. | 0 |
| `Int` | flag | PVGIS solar-radiation reconstruction indicator. | 0 |
| `timestamp_utc` | ISO 8601 timestamp | Timestamp in UTC. | 0 |
| `capacity_factor` | fraction | PV output divided by the nominal PV rating. | 0 |
| `timestamp_cet_fixed` | ISO 8601 timestamp | Timestamp at fixed UTC+01:00, without a seasonal time adjustment. | 0 |
| `local_date` | ISO 8601 date | Local date at fixed UTC+01:00. | 0 |
| `hour` | hour index | Zero-based clock-hour bin. | 0 |
| `model_hour_1based` | hour index | One-based model hour h covering [h-1, h) in fixed CET. | 0 |

## `results/planning/case_comparison_costs.csv`

Annual planning objective and realized social cost components and AC minimum voltage by case Data rows: 3.

| Field | Unit or type | Definition | Empty records |
|---|---|---|---:|
| `case` | case label | Experiment or planning case identifier. | 0 |
| `annual_investment_usd_year` | USD/year | Annual investment. | 0 |
| `annual_electricity_usd_year` | USD/year | Annual electricity. | 1 |
| `annual_hydrogen_usd_year` | USD/year | Annual hydrogen. | 1 |
| `annual_ess_usd_year` | USD/year | Annual ess. | 1 |
| `annual_tn_potential_usd_year` | USD/year | Annual tn potential. | 0 |
| `annual_tn_realized_usd_year` | USD/year | Annual tn realized. | 0 |
| `j_usd_year` | USD/year | Planning objective, including the traffic potential cost. | 1 |
| `sc_usd_year` | USD/year | Annual social cost using realized traffic cost. | 1 |
| `ac_minimum_voltage_pu` | p.u. | Lowest voltage magnitude in the archived AC check. | 0 |

## `results/planning/case_plans.csv`

Station equipment and PV/ESS capacity by planning case Data rows: 20.

Release exclusions from the archive columns: `case1_source`, `case2_source`, `case3_source`.

| Field | Unit or type | Definition | Empty records |
|---|---|---|---:|
| `parameter` | identifier | Model parameter or infrastructure decision identifier. | 0 |
| `label_zh` | as recorded | Recorded label zh. | 0 |
| `site` | identifier | Candidate FCS or HRS site identifier. | 0 |
| `unit` | unit label | Unit used for the numerical value in this row. | 0 |
| `case1` | per row in unit | Case 1 value for the stated site and parameter. | 12 |
| `case2` | per row in unit | Case 2 value for the stated site and parameter. | 0 |
| `case3` | per row in unit | Case 3 value for the stated site and parameter. | 0 |

## `results/planning/final_plan.csv`

Final Case 3 build flags, equipment counts and site capacities Data rows: 8.

PV and ESS attributes are applicable to electricity-side sites; cells are empty for HRS sites where those decisions do not apply.

| Field | Unit or type | Definition | Empty records |
|---|---|---|---:|
| `site` | identifier | Candidate FCS or HRS site identifier. | 0 |
| `site_type` | category | Station type, either FCS or HRS. | 0 |
| `built` | Boolean | Whether the infrastructure site is built. | 0 |
| `units` | count | Installed number of compatible charging or dispensing devices. | 0 |
| `pv_mw` | MW | Installed PV peak capacity. | 4 |
| `ess_mwh` | MWh | Installed ESS energy capacity. | 4 |
| `ess_power_mw` | MW | Installed ESS power capacity. | 4 |

## `results/planning/sensitivity_plans.csv`

Demand and hydrogen price sensitivity, investment, accepted costs and checks Data rows: 8.

Planning and operating metrics can be empty where no accepted incumbent was available.

Release exclusions from the archive columns: `source_plan_hash`, `source_solve_id`.

| Field | Unit or type | Definition | Empty records |
|---|---|---|---:|
| `name` | identifier | Scenario or test identifier. | 0 |
| `status` | category | Completion, feasibility, or acceptance status of the planning run. | 0 |
| `h2_price_usd_kg` | USD/kg | H2 price. | 0 |
| `gamma_e` | fraction | EV demand multiplier relative to baseline. | 0 |
| `gamma_h` | fraction | HV demand multiplier relative to baseline. | 0 |
| `gamma_g` | fraction | GV demand multiplier relative to baseline. | 0 |
| `J` | USD/year | Planning objective, including annualized investment and annual weighted operating costs. | 1 |
| `SC` | USD/year | Annual social cost using realized traffic cost. | 1 |
| `iterations` | count | Number of planning iterations reported for the scenario. | 1 |
| `candidates` | count | Number of evaluated candidate plans. | 1 |
| `wall_s` | s | Wall. | 1 |
| `master_calls` | count | Number of master calls. | 1 |
| `mosek_calls` | count | Number of mosek calls. | 1 |
| `master_native_s` | s | Master native. | 1 |
| `subproblem_total_s` | s | Subproblem total. | 2 |
| `certified_infeasible` | Boolean | Whether there is a certificate of infeasibility. | 1 |
| `UB` | USD/year | Accepted upper bound on the annual planning objective. | 1 |
| `LB` | USD/year | Recognized lower bound on the annual planning objective. | 1 |
| `absolute_gap` | USD/year | Upper bound minus lower bound. | 1 |
| `relative_gap` | fraction | Relative optimization gap, reported as a fraction. | 1 |
| `grid_electricity_mwh_year` | MWh/year | Grid electricity. | 1 |
| `h2_import_kg_year` | kg/year | H2 import. | 1 |
| `p2h_mwh_year` | MWh/year | P2h. | 1 |
| `p2h_utilization_pct` | % | P2h utilization. | 1 |
| `pv_curtailment_mwh_year` | MWh/year | Pv curtailment. | 1 |
| `fcs_max_utilization_pct` | % | Fcs max utilization. | 1 |
| `hrs_max_utilization_pct` | % | Hrs max utilization. | 1 |
| `line1_max_loading_pct` | % | Line1 max loading. | 1 |
| `substation_max_loading_pct` | % | Substation max loading. | 1 |
| `CAPEX_USD_year` | USD/year | Capex. | 1 |
| `traffic_ue_annual_usd` | USD/year | Traffic ue. | 1 |
| `pn_purchase_annual_usd` | USD/year | Pn purchase. | 1 |
| `hn_purchase_annual_usd` | USD/year | Hn purchase. | 1 |
| `ess_throughput_annual_usd` | USD/year | Ess throughput. | 1 |
| `traffic_realized_annual_usd` | USD/year | Traffic realized. | 1 |
| `J_relative_change` | fraction | Relative change in planning objective against the baseline. | 1 |
| `SC_relative_change` | fraction | Relative change in social cost against the baseline. | 1 |
| `scenarios_original_math_primal_pass` | count | Number of scenarios with original math primal pass. | 1 |
| `scenarios_soc_tightness_pass` | count | Number of scenarios with soc tightness pass. | 1 |
| `scenarios_ac_converged_all_hours` | count | Number of scenarios with AC converged all hours. | 1 |
| `scenarios_ac_voltage_lower_numeric_borderline` | count | Number of scenarios with AC voltage lower numeric borderline. | 1 |
| `scenarios_hn_strict_input_pass` | count | Number of scenarios with HN strict input pass. | 1 |
| `scenarios_wardrop_strict_pass` | count | Number of scenarios with wardrop strict pass. | 1 |
| `scenarios_gan_exact_by_theorem` | count | Number of scenarios with gan exact by theorem. | 1 |
| `hn_min_raw_hrs_kg_h` | kg/h | Hn min raw hrs. | 1 |
| `same_sites_as_baseline` | Boolean | Whether the sets of opened sites equal those of the baseline. | 1 |
| `b_fcs_1` | 0/1 | FCS build indicator at candidate site 1. | 1 |
| `change_b_fcs_1_vs_baseline` | change in build indicator | FCS build indicator at candidate site 1, minus the baseline value. | 1 |
| `b_fcs_2` | 0/1 | FCS build indicator at candidate site 2. | 1 |
| `change_b_fcs_2_vs_baseline` | change in build indicator | FCS build indicator at candidate site 2, minus the baseline value. | 1 |
| `b_fcs_3` | 0/1 | FCS build indicator at candidate site 3. | 1 |
| `change_b_fcs_3_vs_baseline` | change in build indicator | FCS build indicator at candidate site 3, minus the baseline value. | 1 |
| `b_fcs_4` | 0/1 | FCS build indicator at candidate site 4. | 1 |
| `change_b_fcs_4_vs_baseline` | change in build indicator | FCS build indicator at candidate site 4, minus the baseline value. | 1 |
| `b_hrs_1` | 0/1 | HRS build indicator at candidate site 1. | 1 |
| `change_b_hrs_1_vs_baseline` | change in build indicator | HRS build indicator at candidate site 1, minus the baseline value. | 1 |
| `b_hrs_2` | 0/1 | HRS build indicator at candidate site 2. | 1 |
| `change_b_hrs_2_vs_baseline` | change in build indicator | HRS build indicator at candidate site 2, minus the baseline value. | 1 |
| `b_hrs_3` | 0/1 | HRS build indicator at candidate site 3. | 1 |
| `change_b_hrs_3_vs_baseline` | change in build indicator | HRS build indicator at candidate site 3, minus the baseline value. | 1 |
| `b_hrs_4` | 0/1 | HRS build indicator at candidate site 4. | 1 |
| `change_b_hrs_4_vs_baseline` | change in build indicator | HRS build indicator at candidate site 4, minus the baseline value. | 1 |
| `n_fcs_1` | count | Installed FCS device count at candidate site 1. | 1 |
| `change_n_fcs_1_vs_baseline` | count | Installed FCS device count at candidate site 1, minus the baseline value. | 1 |
| `n_fcs_2` | count | Installed FCS device count at candidate site 2. | 1 |
| `change_n_fcs_2_vs_baseline` | count | Installed FCS device count at candidate site 2, minus the baseline value. | 1 |
| `n_fcs_3` | count | Installed FCS device count at candidate site 3. | 1 |
| `change_n_fcs_3_vs_baseline` | count | Installed FCS device count at candidate site 3, minus the baseline value. | 1 |
| `n_fcs_4` | count | Installed FCS device count at candidate site 4. | 1 |
| `change_n_fcs_4_vs_baseline` | count | Installed FCS device count at candidate site 4, minus the baseline value. | 1 |
| `n_hrs_1` | count | Installed HRS device count at candidate site 1. | 1 |
| `change_n_hrs_1_vs_baseline` | count | Installed HRS device count at candidate site 1, minus the baseline value. | 1 |
| `n_hrs_2` | count | Installed HRS device count at candidate site 2. | 1 |
| `change_n_hrs_2_vs_baseline` | count | Installed HRS device count at candidate site 2, minus the baseline value. | 1 |
| `n_hrs_3` | count | Installed HRS device count at candidate site 3. | 1 |
| `change_n_hrs_3_vs_baseline` | count | Installed HRS device count at candidate site 3, minus the baseline value. | 1 |
| `n_hrs_4` | count | Installed HRS device count at candidate site 4. | 1 |
| `change_n_hrs_4_vs_baseline` | count | Installed HRS device count at candidate site 4, minus the baseline value. | 1 |
| `pv_mw_1` | MW | Installed PV capacity at candidate site 1. | 1 |
| `change_pv_mw_1_vs_baseline` | MW | Installed PV capacity at candidate site 1, minus the baseline value. | 1 |
| `pv_mw_2` | MW | Installed PV capacity at candidate site 2. | 1 |
| `change_pv_mw_2_vs_baseline` | MW | Installed PV capacity at candidate site 2, minus the baseline value. | 1 |
| `pv_mw_3` | MW | Installed PV capacity at candidate site 3. | 1 |
| `change_pv_mw_3_vs_baseline` | MW | Installed PV capacity at candidate site 3, minus the baseline value. | 1 |
| `pv_mw_4` | MW | Installed PV capacity at candidate site 4. | 1 |
| `change_pv_mw_4_vs_baseline` | MW | Installed PV capacity at candidate site 4, minus the baseline value. | 1 |
| `ess_mwh_1` | MWh | Installed ESS energy capacity at candidate site 1. | 1 |
| `change_ess_mwh_1_vs_baseline` | MWh | Installed ESS energy capacity at candidate site 1, minus the baseline value. | 1 |
| `ess_mwh_2` | MWh | Installed ESS energy capacity at candidate site 2. | 1 |
| `change_ess_mwh_2_vs_baseline` | MWh | Installed ESS energy capacity at candidate site 2, minus the baseline value. | 1 |
| `ess_mwh_3` | MWh | Installed ESS energy capacity at candidate site 3. | 1 |
| `change_ess_mwh_3_vs_baseline` | MWh | Installed ESS energy capacity at candidate site 3, minus the baseline value. | 1 |
| `ess_mwh_4` | MWh | Installed ESS energy capacity at candidate site 4. | 1 |
| `change_ess_mwh_4_vs_baseline` | MWh | Installed ESS energy capacity at candidate site 4, minus the baseline value. | 1 |
