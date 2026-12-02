# FCS–HRS Collaborative Planning Data

Supporting data for *Collaborative Planning of Fast Charging and Hydrogen Refueling Stations in Coupled Multi-Energy and Transportation Systems*, by Xiuchuan Sun, Stefan Östlund, and Qianwen Xu. IEEE Transactions on Transportation Electrification manuscript `TTE-Reg-2026-06-1872`, under review.

The 2030 planning example couples an adapted IEEE 33-bus distribution feeder, a 20-node hydrogen network, and a 15-node Nijmegen transportation network. The transportation CSVs also include auxiliary nodes and directed arcs used to model bypass and refueling choices. Eight PV representative days carry annual weights totaling 365 days. The three planning cases and the out-of-sample evaluation use the study definitions in the associated manuscript.

## Repository layout

- `data/input/` contains the network, traffic, PV, cost and model inputs.
- `data/dictionary/` contains a field-level data dictionary and unit reconciliation.
- `results/planning/` contains the final site-level plan, the three-case comparison and sensitivity analysis.
- `results/operation/` contains the final 192 scenario-hour operating records, AC and HN checks, and station-level results.
- `results/algorithm/` contains GBD traces, model sizes and computational performance results, and the completed PSO and PSO–GA benchmarks.
- `results/out_of_sample/` contains the 2018 PV series, the initial representative-day evaluator verification, and the separate full-year fixed-plan evaluation.
- `figures_data/` contains the numerical series used to produce manuscript and supplementary figures and tables.
- `README.md`, `CITATION.cff`, `LICENSE` and `CHECKSUMS.sha256` contain the release notes, citation metadata, data license and checksums. The SHA-256 manifest covers every tracked file other than the manifest itself. From the repository root, run `sha256sum -c CHECKSUMS.sha256`.

The [data dictionary](data/dictionary/data_dictionary.md) describes all retained columns, their units and the meaning of blanks. The [machine-readable dictionary](data/dictionary/data_dictionary.csv) has one record per retained data column. Counts below exclude the header.

| Released file | Original file | Rows | Purpose | Example fields |
|---|---|---:|---|---|
| [`data/dictionary/unit_consistency_audit.csv`](data/dictionary/unit_consistency_audit.csv) | `Revision_Final_Evidence/DATASET/UNIT_CONSISTENCY_AUDIT.csv` | 23 | Unit conversions, annualization and model/report accounting conventions | `quantity`, `model_unit`, `report_unit`, `conversion_or_aggregation` |
| [`data/input/capex_crf.csv`](data/input/capex_crf.csv) | `Revision_Final_Evidence/DATASET/CAPEX_CRF.csv` | 7 | Purchase prices, asset lifetimes and capital recovery factors | `asset`, `parameter`, `purchase_input`, `unit` |
| [`data/input/hn_nodes.csv`](data/input/hn_nodes.csv) | `Revision_Final_Evidence/DATASET/HN_NODES.csv` | 20 | Hydrogen node roles, demands, and pressure and supply bounds | `node`, `role`, `physical_location_status`, `candidate_hrs` |
| [`data/input/hn_pipes.csv`](data/input/hn_pipes.csv) | `Revision_Final_Evidence/DATASET/HN_PIPES.csv` | 19 | Hydrogen pipe geometry, gas properties and Weymouth coefficients | `pipe`, `from_node`, `to_node`, `length_m` |
| [`data/input/hourly_tariffs.csv`](data/input/hourly_tariffs.csv) | `Revision_Final_Evidence/DATASET/HOURLY_TARIFFS.csv` | 24 | Hourly model electricity tariffs, hydrogen price and ESS throughput charge | `hour_1based`, `hour_0based`, `electricity_original_USD_kWh`, `electricity_applied_USD_kWh` |
| [`data/input/model_parameters.csv`](data/input/model_parameters.csv) | `Revision_Final_Evidence/DATASET/MODEL_PARAMETERS.csv` | 58 | Scalar physical and economic model parameters | `group`, `parameter`, `value`, `unit` |
| [`data/input/pn_branches.csv`](data/input/pn_branches.csv) | `Revision_Final_Evidence/DATASET/PN_BRANCHES.csv` | 32 | IEEE 33-bus distribution feeder branches and current limits | `branch`, `upstream`, `downstream`, `r_ohm` |
| [`data/input/pn_bus_base_loads.csv`](data/input/pn_bus_base_loads.csv) | `Revision_Final_Evidence/DATASET/PN_BUS_BASE_LOADS.csv` | 33 | Bus base loads and voltage bounds | `bus`, `p_base_kW`, `q_base_kVAr`, `voltage_min_pu` |
| [`data/input/pn_hourly_loads.csv`](data/input/pn_hourly_loads.csv) | `Revision_Final_Evidence/DATASET/PN_HOURLY_LOADS.csv` | 792 | Hourly active and reactive bus demands | `hour_1based`, `hour_0based`, `bus`, `load_shape_pu` |
| [`data/input/pv_eight_scenarios.csv`](data/input/pv_eight_scenarios.csv) | `Revision_Final_Evidence/DATASET/PV_EIGHT_SCENARIOS.csv` | 192 | Hourly PV availability for eight representative days | `scenario`, `hour_1based`, `hour_0based`, `capacity_factor` |
| [`data/input/pv_scenario_weights.csv`](data/input/pv_scenario_weights.csv) | `Revision_Final_Evidence/DATASET/PV_SCENARIO_WEIGHTS.csv` | 8 | Calendar-day weights and daily PV yield by scenario | `scenario`, `source_label`, `season`, `irradiance_class` |
| [`data/input/site_network_mappings.csv`](data/input/site_network_mappings.csv) | `Revision_Final_Evidence/DATASET/SITE_NETWORK_MAPPINGS.csv` | 9 | Cross-network station, service arc, and equipment mappings | `asset`, `direction_arc_1`, `direction_arc_2`, `PN_node` |
| [`data/input/solver_and_acceptance_tolerances.csv`](data/input/solver_and_acceptance_tolerances.csv) | `Revision_Final_Evidence/DATASET/SOLVER_AND_ACCEPTANCE_TOLERANCES.csv` | 29 | Solver settings and numerical acceptance thresholds | `group`, `parameter`, `value`, `unit` |
| [`data/input/tn_arcs.csv`](data/input/tn_arcs.csv) | `Revision_Final_Evidence/DATASET/TN_ARCS.csv` | 88 | Directed transportation arcs, BPR parameters, and path-screening costs | `arc`, `from_node`, `to_node`, `optimization_arc_type` |
| [`data/input/tn_nodes.csv`](data/input/tn_nodes.csv) | `Revision_Final_Evidence/DATASET/TN_NODES.csv` | 47 | Physical and auxiliary transportation nodes | `node`, `type` |
| [`data/input/tn_od_hourly.csv`](data/input/tn_od_hourly.csv) | `Revision_Final_Evidence/DATASET/TN_OD_HOURLY.csv` | 1152 | Base case hourly origin–destination demand by vehicle class | `scenario`, `vehicle_class`, `od`, `hour_1based` |
| [`data/input/tn_path_incidence.csv`](data/input/tn_path_incidence.csv) | `Revision_Final_Evidence/DATASET/TN_PATH_INCIDENCE.csv` | 842 | 842 retained paths with arc sequences and the 88-arc incidence matrix | `od`, `vehicle_class`, `path_index_0based`, `ordered_arcs` |
| [`figures_data/fig8_data.csv`](figures_data/fig8_data.csv) | `R3C8_Evidence/FIG8_DATA.csv` | 27 | Archived GBD lower and upper bounds, gaps and feasibility-cut flags | `master_iteration`, `candidate_feasible`, `feasibility_cut_added`, `LB_USD_year` |
| [`figures_data/figure_convergence.csv`](figures_data/figure_convergence.csv) | `CaseStudy_Figures/FIG_CONVERGENCE_DATA.csv` | 27 | Figure series for the final GBD convergence plot in its single-column layout | `master_iteration`, `candidate_feasible`, `feasibility_cut_added`, `LB_USD_year` |
| [`figures_data/figure_hn_profiles.csv`](figures_data/figure_hn_profiles.csv) | `R3A4_Profiles/FIG_R4_2_HN_DATA.csv` | 212 | Hydrogen pressure, flow and estimated inventory profile figure series | `panel`, `metric_id`, `scenario`, `hour_1based` |
| [`figures_data/figure_joint_operation.csv`](figures_data/figure_joint_operation.csv) | `CaseStudy_Figures/FIG_D_OPERATION_DATA.csv` | 1368 | Figure series for hourly coupled operation, with plotted-series flags | `panel`, `metric_id`, `scenario`, `hour_1based` |
| [`figures_data/figure_out_of_sample.csv`](figures_data/figure_out_of_sample.csv) | `CaseStudy_Figures/FIG_E_OOS_DATA.csv` | 365 | Figure series for 2018 accepted daily objective values and the planning reference | `date`, `season`, `classification`, `accepted` |
| [`figures_data/figure_pn_profiles.csv`](figures_data/figure_pn_profiles.csv) | `R3A4_Profiles/FIG_R4_1_PN_DATA.csv` | 258 | AC voltage, line and substation profile figure series | `panel`, `metric_id`, `scenario`, `hour_1based` |
| [`figures_data/figure_pv_availability.csv`](figures_data/figure_pv_availability.csv) | `CaseStudy_Figures/FIG_B_PV_DATA.csv` | 192 | Figure series for representative PV capacity factors | `scenario`, `season`, `light_class`, `hour_1based` |
| [`figures_data/figure_tn_profiles.csv`](figures_data/figure_tn_profiles.csv) | `R3A4_Profiles/FIG_R4_3_TN_DATA.csv` | 336 | Station utilization and representative-day wait figure series | `panel`, `metric_id`, `scenario`, `hour_1based` |
| [`figures_data/model_parameter_table.csv`](figures_data/model_parameter_table.csv) | `CaseStudy_Figures/TABLE_III_PARAMETERS.csv` | 81 | Parameter and hourly tariff values used in the case-study table | `category`, `parameter`, `label_zh`, `hour_1based` |
| [`figures_data/road_parameters.csv`](figures_data/road_parameters.csv) | `CaseStudy_Figures/TABLE_I_ROADS.csv` | 20 | Free-flow travel times and capacities of the 20 physical roads | `physical_road`, `from_node`, `to_node`, `forward_bpr_arc` |
| [`figures_data/tn_annual_avg_wait_hourly.csv`](figures_data/tn_annual_avg_wait_hourly.csv) | `R3A4_Profiles/v2/TN_ANNUAL_AVG_WAIT_HOURLY.csv` | 192 | Service- and scenario-weighted hourly annual-average waiting series used in the revised TN figure | `site`, `hour_1based`, `built`, `annual_average_wait_min` |
| [`figures_data/traffic_distribution.csv`](figures_data/traffic_distribution.csv) | `CaseStudy_Figures/TRAFFIC_DISTRIBUTION.csv` | 28 | Original and revised intraday demand shares and 24-hour class distributions | `row_type`, `period`, `hour_label`, `clock_hours_0based` |
| [`results/algorithm/convergence_v6i.csv`](results/algorithm/convergence_v6i.csv) | `Revision_Final_Evidence/CONVERGENCE_V6I.csv` | 27 | Final GBD bounds, counters, elapsed times, and cut statistics | `master_call`, `candidate_number`, `point_role`, `integer_vector` |
| [`results/algorithm/performance_runs.csv`](results/algorithm/performance_runs.csv) | `Revision_Final_Evidence/PERFORMANCE_RUNS.csv` | 6 | Model sizes, performance, status and bound summaries for GBD and monolithic runs | `run`, `case`, `algorithm`, `model` |
| [`results/algorithm/pso_runs.csv`](results/algorithm/pso_runs.csv) | `Revision_Final_Evidence/PSO_RUNS.csv` | 6 | Completed B1 PSO and PSO–GA benchmark runs with algorithm and validation metrics | `run`, `evidence_class`, `algorithm`, `seed` |
| [`results/operation/final_plan_profiles.csv`](results/operation/final_plan_profiles.csv) | `Revision_Final_Evidence/FINAL_PLAN_PROFILES.csv` | 192 | Final plan hourly TN, PN, HN, ESS/PV and P2H indicators across eight scenarios | `scenario`, `hour_1based`, `hour_start_0based`, `scenario_weight_days_per_year` |
| [`results/operation/operating_extrema.csv`](results/operation/operating_extrema.csv) | `R3A4_Profiles/TABLE_R4_1.csv` | 23 | AC, hydrogen network and station operating extrema and annual summaries | `metric_id`, `metric`, `value`, `unit` |
| [`results/operation/spring_high_tn_station_hourly.csv`](results/operation/spring_high_tn_station_hourly.csv) | `R3A4_Profiles/SPRING_HIGH_TN_STATION_HOURLY.csv` | 192 | Spring-high subset of the hourly station results | `scenario`, `hour_1based`, `hour_start_0based`, `scenario_weight_days_per_year` |
| [`results/operation/tn_station_hourly.csv`](results/operation/tn_station_hourly.csv) | `R3A4_Profiles/TN_STATION_HOURLY.csv` | 1536 | Hourly station capacity, utilization, service and waiting time | `scenario`, `hour_1based`, `hour_start_0based`, `scenario_weight_days_per_year` |
| [`results/out_of_sample/oos_daily.csv`](results/out_of_sample/oos_daily.csv) | `Revision_Final_Evidence_B/S6/OOS_DAILY.csv` | 365 | 2018 daily operation under fixed investments, with numerical acceptance classifications | `date`, `season`, `regular_status`, `regular_native_solution_status` |
| [`results/out_of_sample/oos_validation.csv`](results/out_of_sample/oos_validation.csv) | `Revision_Final_Evidence_B/OOS_VALIDATION.csv` | 8 | Initial eight representative-day evaluator verification records | `phase`, `label`, `cvxpy_status`, `native_termination_code` |
| [`results/out_of_sample/pv_2018_hourly.csv`](results/out_of_sample/pv_2018_hourly.csv) | `Revision_Final_Evidence_B/PV_2018_HOURLY.csv` | 8760 | 2018 hourly PVGIS output and fixed-CET capacity factors | `time`, `P`, `G(i)`, `H_sun` |
| [`results/planning/case_comparison_costs.csv`](results/planning/case_comparison_costs.csv) | `V6L_Strategy_Comparison/CASE123_MACHINE_RESULTS.json` | 3 | Annual planning objective and realized social cost components and AC minimum voltage by case | `case`, `annual_investment_usd_year`, `annual_electricity_usd_year`, `annual_hydrogen_usd_year` |
| [`results/planning/case_plans.csv`](results/planning/case_plans.csv) | `CaseStudy_Figures/TABLE_IV_PLANS.csv` | 20 | Station equipment and PV/ESS capacity by planning case | `parameter`, `label_zh`, `site`, `unit` |
| [`results/planning/final_plan.csv`](results/planning/final_plan.csv) | `V6I_K8GBD/COMMON_PLAN.json` | 8 | Final Case 3 build flags, equipment counts and site capacities | `site`, `site_type`, `built`, `units` |
| [`results/planning/sensitivity_plans.csv`](results/planning/sensitivity_plans.csv) | `Revision_Final_Evidence_B/SENSITIVITY_PLANS.csv` | 8 | Demand and hydrogen price sensitivity, investment, accepted costs and checks | `name`, `status`, `h2_price_usd_kg`, `gamma_e` |
| [`data/dictionary/data_dictionary.csv`](data/dictionary/data_dictionary.csv) | `R3C8_Evidence/DATA_DICTIONARY.csv` | 808 | Updated field-level inventory for the release | File, column, definition, unit, missing count |
| [`data/dictionary/data_dictionary.md`](data/dictionary/data_dictionary.md) | `R3C8_Evidence/DATA_DICTIONARY.md` | 1265 text lines | Reader-friendly field and missing-data guide, rebuilt for the release | File, column, definition and unit |

The archived plotting tables in the main case-study directory supply the unchanged numerical series for the second-edition B, D and convergence layouts. The second-edition out-of-sample figure uses the released `plotted` flag. The second-edition station-wait panel uses the released scenario-weighted hourly annual-average CSV.

## Links to results in the paper

| Result by content | Relevant files |
|---|---|
| Road free-flow travel times and capacities | [Physical road comparison](figures_data/road_parameters.csv), [directed arcs](data/input/tn_arcs.csv) |
| Intraday traffic demand distribution | [Class and period shares](figures_data/traffic_distribution.csv), [OD-hour demand](data/input/tn_od_hourly.csv) |
| Model parameters and annualized investment | [Parameter table](figures_data/model_parameter_table.csv), [model parameters](data/input/model_parameters.csv), [capital recovery](data/input/capex_crf.csv) |
| Infrastructure planning results and annual cost under different cases | [Case station plans](results/planning/case_plans.csv), [cost and minimum AC voltage](results/planning/case_comparison_costs.csv), [final Case 3 plan](results/planning/final_plan.csv) |
| Representative PV availability | [Profiles](data/input/pv_eight_scenarios.csv), [scenario weights](data/input/pv_scenario_weights.csv) |
| Hourly coupled operation and physical checks | [Joint operating figure](figures_data/figure_joint_operation.csv), [hourly results](results/operation/final_plan_profiles.csv), [operating extrema](results/operation/operating_extrema.csv) |
| AC voltages, hydrogen pressures and station queues | [AC profiles](figures_data/figure_pn_profiles.csv), [hydrogen profiles](figures_data/figure_hn_profiles.csv), [station profiles](figures_data/figure_tn_profiles.csv), [annual-average waiting](figures_data/tn_annual_avg_wait_hourly.csv) |
| Convergence of the GBD algorithm | [Figure data](figures_data/figure_convergence.csv), [iteration statistics](results/algorithm/convergence_v6i.csv) |
| Exact and heuristic computational benchmarks | [Run statistics](results/algorithm/performance_runs.csv), [PSO and PSO–GA benchmark](results/algorithm/pso_runs.csv) |
| Demand composition and hydrogen price sensitivity | [Sensitivity plans](results/planning/sensitivity_plans.csv) |
| Fixed-plan out-of-sample evaluation | [Daily results](results/out_of_sample/oos_daily.csv), [hourly PV](results/out_of_sample/pv_2018_hourly.csv), [figure data](figures_data/figure_out_of_sample.csv) |

## Units and conventions

Electrical power is in MW and installed storage energy in MWh unless a field indicates otherwise. Hydrogen flow is in kg/h, pressure uses bar(g) or bar(a) as specified, and road/station flow uses veh/h. Shared model bases and SI conversions are in [the unit audit](data/dictionary/unit_consistency_audit.csv). Annual costs use USD/year, daily costs use USD/day, and elapsed times use seconds. Monetary fields are the numerical USD inputs and results of the study. The unit audit records the limits of the archived cross-source currency-year reconciliation.

One-based model hour `h` represents the interval `[h−1, h)` of the day. In the 2018 PV data, local timestamps use fixed CET (UTC+01:00, without daylight saving time), and the UTC timestamps are also retained. Scenario weights report equivalent days per year. A blank denotes an unavailable or inapplicable field. In the 2018 evaluation, 364 dates passed the acceptance checks. The cost fields for the date that failed the numerical checks are blank. Case 1 lacks an accepted full coupled operating cost. Case 2 annual costs and the reported AC minimum refer to its evaluated discrete plan and AC-checked dispatch. Both the planning objective (J) and the realized social cost (SC) are reported where available.

## Sources and licensing

- Solar inputs use the [Photovoltaic Geographical Information System (PVGIS), European Commission Joint Research Centre](https://joint-research-centre.ec.europa.eu/photovoltaic-geographical-information-system-pvgis_en), PVGIS 5.3 with CM SAF SARAH-3. Representative days use 2019–2023. The out-of-sample series is for calendar year 2018 in fixed CET. Study PV settings were 51.84° N, 5.85° E, 1 kWp crystalline silicon, 35° tilt facing south, and 14% system losses. The release includes site-level PVGIS outputs and their study transformations. See the [JRC use conditions](https://joint-research-centre.ec.europa.eu/photovoltaic-geographical-information-system-pvgis/general-information/usage-conditions-data-protection_en) and [Pfeifroth et al. (2023), CM SAF SARAH-3](https://doi.org/10.5676/EUM_SAF_CM/SARAH/V003).
- Demand calibration sources include [Statistics Netherlands ODiN 2024](https://www.cbs.nl/nl-nl/longread/rapportages/2026/onderweg-in-nederland--odin---2024-correctie-plausibiliteitsrapportage/4-gemiddeld-aantal-verplaatsingen-per-persoon-per-dag), [CBS StatLine population](https://www.cbs.nl/en-gb/figures/detail/85510ENG), [CBS passenger-car mileage](https://www.cbs.nl/nl-nl/cijfers/detail/85405NED), the [Nijmegen city monitor](https://swm2026-nijmegen.pcportal.nl/p62788/omvang-en-samenstelling), and the [Arnhem–Nijmegen metropolitan regional record](https://arnhem.bestuurlijkeinformatie.nl/Document/View/3911b1c2-6fe7-4647-ac23-4e0f33e8c058).
- Vehicle calibration references include the [ElaadNL Outlook](https://outlook.elaad.nl/rapport), the [RVO National Charging Survey 2024](https://www.rvo.nl/sites/default/files/2024-09/Samenvatting%20Nationaal%20Laadonderzoek%202024.pdf), and the [Dutch Government Strategy on Hydrogen](https://www.government.nl/binaries/government/documenten/publications/2020/04/06/government-strategy-on-hydrogen/Hydrogen-Strategy-TheNetherlands.pdf). The released demands are study inputs derived from aggregate statistics and assumptions.
- The feeder is based on the [Baran and Wu benchmark](https://doi.org/10.1109/61.25627). The road table contains discretized study inputs, including approximate free-flow travel times informed by [Google Maps](https://maps.google.com/help/terms_maps/). The hydrogen pipe geometry includes synthetic and literature-informed engineering design choices, identified in the pipe CSV.

The authors' released data are available under [Creative Commons Attribution 4.0 International](LICENSE). Third-party materials and rights remain subject to their original terms. Please retain the attribution to the original data providers as well as the citation to this release.

## Citation and contact

Suggested citation before acceptance: Xiuchuan Sun, Stefan Östlund, and Qianwen Xu. “FCS–HRS Collaborative Planning Data.” Supporting data for *Collaborative Planning of Fast Charging and Hydrogen Refueling Stations in Coupled Multi-Energy and Transportation Systems*, IEEE Transactions on Transportation Electrification, manuscript TTE-Reg-2026-06-1872 (under review). [Data repository](https://github.com/Qi521/FCS-HRS-Collaborative-Planning-Data).

Contact: xiuchuan@kth.se.
