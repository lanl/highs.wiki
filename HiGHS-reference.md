HiGHS reference material
========================

The following information is accurate as of 2023-01-08.

Option keys
-----------

The following keys can be used in [`RawModel`](https://pkg.go.dev/github.com/lanl/highs#RawModel)'s option Get and Set methods (e.g., [`GetIntOption`](https://pkg.go.dev/github.com/lanl/highs#RawModel.GetIntOption) and [`SetIntOption`](https://pkg.go.dev/github.com/lanl/highs#RawModel.SetIntOption)):

| Key | Type | Range | Default | Advanced | Description |
| :-- | :--- | :---- | :------ | :------: | :---------- |
| allow_unbounded_or_infeasible | `bool` | [`false`, `true`] | `false` | ✓ | Allow ModelStatus::kUnboundedOrInfeasible |
| allowed_cost_scale_factor | `int` | [`0`, `20`] | `0` | ✓ | Largest power-of-two factor permitted when scaling the costs |
| allowed_matrix_scale_factor | `int` | [`0`, `30`] | `20` | ✓ | Largest power-of-two factor permitted when scaling the constraint matrix |
| cost_scale_factor | `int` | [`-20`, `20`] | `0` | ✓ | Scaling factor for costs |
| dual_feasibility_tolerance | `float64` | [`1e-10`, `+Inf`] | `1e-07` |  | Dual feasibility tolerance |
| dual_simplex_cost_perturbation_multiplier | `float64` | [`0`, `+Inf`] | `1` | ✓ | Dual simplex cost perturbation multiplier: 0 → no perturbation |
| dual_simplex_pivot_growth_tolerance | `float64` | [`1e-12`, `+Inf`] | `1e-09` | ✓ | Dual simplex pivot growth tolerance |
| dual_steepest_edge_weight_error_tolerance | `float64` | [`0`, `+Inf`] | `+Inf` | ✓ | Tolerance on dual steepest edge weight errors |
| dual_steepest_edge_weight_log_error_threshold | `float64` | [`1`, `+Inf`] | `10` | ✓ | Threshold on dual steepest edge weight errors for Devex switch |
| factor_pivot_threshold | `float64` | [`0.0008`, `0.5`] | `0.1` | ✓ | Matrix factorization pivot threshold |
| factor_pivot_tolerance | `float64` | [`0`, `1`] | `1e-10` | ✓ | Matrix factorization pivot tolerance |
| glpsol_cost_row_location | `int` | [`-2`, `2147483647`] | `0` |  | Location of cost row for Glpsol file: -2 → Last; -1 → None; 0 → None if empty, otherwise data file location; 1 ≤ n ≤ num_row → Location n; n > num_row → Last |
| highs_analysis_level | `int` | [`0`, `63`] | `0` |  | Analysis level in HiGHS |
| highs_debug_level | `int` | [`0`, `3`] | `0` |  | Debugging level in HiGHS |
| icrash | `bool` | [`false`, `true`] | `false` |  | Run iCrash |
| icrash_approx_iter | `int` | [`0`, `100`] | `50` |  | iCrash approximate minimization iterations |
| icrash_breakpoints | `bool` | [`false`, `true`] | `false` |  | Exact subproblem solution for iCrash |
| icrash_dualize | `bool` | [`false`, `true`] | `false` |  | Dualise strategy for iCrash |
| icrash_exact | `bool` | [`false`, `true`] | `false` |  | Exact subproblem solution for iCrash |
| icrash_iterations | `int` | [`0`, `200`] | `30` |  | iCrash iterations |
| icrash_starting_weight | `float64` | [`1e-10`, `1e+50`] | `0.001` |  | iCrash starting weight |
| icrash_strategy | `string` | N/A | `"ICA"` |  | Strategy for iCrash |
| infinite_bound | `float64` | [`1e+15`, `+Inf`] | `1e+20` |  | Limit on constraint bound: values larger than this will be treated as infinite |
| infinite_cost | `float64` | [`1e+15`, `+Inf`] | `1e+20` |  | Limit on cost coefficient: values larger than this will be treated as infinite |
| ipm_iteration_limit | `int` | [`0`, `2147483647`] | `2147483647` |  | Iteration limit for IPM solver |
| ipm_optimality_tolerance | `float64` | [`1e-12`, `+Inf`] | `1e-08` |  | IPM optimality tolerance |
| keep_n_rows | `int` | [`-1`, `1`] | `-1` | ✓ | For multiple N-rows in MPS files: delete rows / delete entries / keep rows (-1/0/1) |
| large_matrix_value | `float64` | [`1`, `+Inf`] | `1e+15` |  | Upper limit on matrix entries: values larger than this will be treated as infinite |
| less_infeasible_DSE_check | `bool` | [`false`, `true`] | `true` | ✓ | Check whether LP is candidate for LiDSE |
| less_infeasible_DSE_choose_row | `bool` | [`false`, `true`] | `true` | ✓ | Use LiDSE if LP has right properties |
| log_dev_level | `int` | [`0`, `3`] | `0` | ✓ | Output development messages: 0 → none; 1 → info; 2 → verbose |
| log_file | `string` | N/A | `""` |  | Log file |
| log_to_console | `bool` | [`false`, `true`] | `true` |  | Enables or disables console logging |
| lp_presolve_requires_basis_postsolve | `bool` | [`false`, `true`] | `true` | ✓ | Prevents LP presolve steps for which postsolve cannot maintain a basis |
| max_dual_simplex_cleanup_level | `int` | [`0`, `2147483647`] | `1` | ✓ | Max level of dual simplex cleanup |
| max_dual_simplex_phase1_cleanup_level | `int` | [`0`, `2147483647`] | `2` | ✓ | Max level of dual simplex phase 1 cleanup |
| mip_abs_gap | `float64` | [`0`, `+Inf`] | `1e-06` |  | tolerance on absolute gap of MIP, ub-lb, to determine whether optimality has been reached for a MIP instance |
| mip_detect_symmetry | `bool` | [`false`, `true`] | `true` |  | Whether symmetry should be detected |
| mip_feasibility_tolerance | `float64` | [`1e-10`, `+Inf`] | `1e-06` |  | MIP feasibility tolerance |
| mip_heuristic_effort | `float64` | [`0`, `1`] | `0.05` |  | effort spent for MIP heuristics |
| mip_lp_age_limit | `int` | [`0`, `32767`] | `10` |  | maximal age of dynamic LP rows before they are removed from the LP relaxation |
| mip_max_improving_sols | `int` | [`1`, `2147483647`] | `2147483647` |  | limit on the number of improving solutions found to stop the MIP solver prematurely |
| mip_max_leaves | `int` | [`0`, `2147483647`] | `2147483647` |  | MIP solver max number of leave nodes |
| mip_max_nodes | `int` | [`0`, `2147483647`] | `2147483647` |  | MIP solver max number of nodes |
| mip_max_stall_nodes | `int` | [`0`, `2147483647`] | `2147483647` |  | MIP solver max number of nodes where estimate is above cutoff bound |
| mip_min_cliquetable_entries_for_parallelism | `int` | [`0`, `2147483647`] | `100000` |  | minimal number of entries in the cliquetable before neighborhood queries of the conflict graph use parallel processing |
| mip_pool_age_limit | `int` | [`0`, `1000`] | `30` |  | maximal age of rows in the cutpool before they are deleted |
| mip_pool_soft_limit | `int` | [`1`, `2147483647`] | `10000` |  | soft limit on the number of rows in the cutpool for dynamic age adjustment |
| mip_pscost_minreliable | `int` | [`0`, `2147483647`] | `8` |  | minimal number of observations before pseudo costs are considered reliable |
| mip_rel_gap | `float64` | [`0`, `+Inf`] | `0.0001` |  | tolerance on relative gap, ub-lb/ub, to determine whether optimality has been reached for a MIP instance |
| mip_report_level | `int` | [`0`, `2`] | `1` |  | MIP solver reporting level |
| mps_parser_type_free | `bool` | [`false`, `true`] | `true` | ✓ | Use the free format MPS file reader |
| no_unnecessary_rebuild_refactor | `bool` | [`false`, `true`] | `true` | ✓ | No unnecessary refactorization on simplex rebuild |
| objective_bound | `float64` | [`-Inf`, `+Inf`] | `+Inf` |  | Objective bound for termination |
| objective_target | `float64` | [`-Inf`, `+Inf`] | `-Inf` |  | Objective target for termination |
| output_flag | `bool` | [`false`, `true`] | `true` |  | Enables or disables solver output |
| parallel | `string` | N/A | `"choose"` |  | Parallel option: `"off"`, `"choose"` or `"on"` |
| presolve | `string` | N/A | `"choose"` |  | Presolve option: `"off"`, `"choose"` or `"on"` |
| presolve_pivot_threshold | `float64` | [`0.0008`, `0.5`] | `0.01` | ✓ | Matrix factorization pivot threshold for substitutions in presolve |
| presolve_rule_logging | `bool` | [`false`, `true`] | `true` | ✓ | Log effectiveness of presolve rules for LP |
| presolve_rule_off | `int` | [`0`, `2147483647`] | `0` | ✓ | Bit mask of presolve rules that are not allowed |
| presolve_substitution_maxfillin | `int` | [`0`, `2147483647`] | `10` | ✓ | Maximal fillin allowed for substitutions in presolve |
| primal_feasibility_tolerance | `float64` | [`1e-10`, `+Inf`] | `1e-07` |  | Primal feasibility tolerance |
| primal_simplex_bound_perturbation_multiplier | `float64` | [`0`, `+Inf`] | `1` | ✓ | Primal simplex bound perturbation multiplier: 0 → no perturbation |
| random_seed | `int` | [`0`, `2147483647`] | `0` |  | random seed used in HiGHS |
| ranging | `string` | N/A | `"off"` |  | Compute cost, bound, RHS and basic solution ranging: `"off"` or `"on"` |
| rebuild_refactor_solution_error_tolerance | `float64` | [`-Inf`, `+Inf`] | `1e-08` | ✓ | Tolerance on solution error when considering refactorization on simplex rebuild |
| run_crossover | `string` | N/A | `"on"` |  | Run IPM crossover: `"off"`, `"choose"` or `"on"` |
| simplex_crash_strategy | `int` | [`0`, `9`] | `0` |  | Strategy for simplex crash: off / LTSSF / Bixby (0/1/2) |
| simplex_dual_edge_weight_strategy | `int` | [`-1`, `2`] | `-1` |  | Strategy for simplex dual edge weights: Choose / Dantzig / Devex / Steepest Edge (-1/0/1/2) |
| simplex_dualise_strategy | `int` | [`-1`, `1`] | `-1` | ✓ | Strategy for dualising before simplex |
| simplex_initial_condition_check | `bool` | [`false`, `true`] | `true` | ✓ | Perform initial basis condition check in simplex |
| simplex_initial_condition_tolerance | `float64` | [`1`, `+Inf`] | `1e+14` | ✓ | Tolerance on initial basis condition in simplex |
| simplex_iteration_limit | `int` | [`0`, `2147483647`] | `2147483647` |  | Iteration limit for simplex solver |
| simplex_max_concurrency | `int` | [`1`, `8`] | `8` |  | Maximum level of concurrency in parallel simplex |
| simplex_min_concurrency | `int` | [`1`, `8`] | `1` |  | Minimum level of concurrency in parallel simplex |
| simplex_permute_strategy | `int` | [`-1`, `1`] | `-1` | ✓ | Strategy for permuting before simplex |
| simplex_price_strategy | `int` | [`0`, `3`] | `3` | ✓ | Strategy for PRICE in simplex |
| simplex_primal_edge_weight_strategy | `int` | [`-1`, `2`] | `-1` |  | Strategy for simplex primal edge weights: Choose / Dantzig / Devex / Steepest Edge (-1/0/1/2) |
| simplex_scale_strategy | `int` | [`0`, `5`] | `1` |  | Simplex scaling strategy: off / choose / equilibration / forced equilibration / max value 0 / max value 1 (0/1/2/3/4/5) |
| simplex_strategy | `int` | [`0`, `4`] | `1` |  | Strategy for simplex solver 0 → Choose; 1 → Dual (serial); 2 → Dual (PAMI); 3 → Dual (SIP); 4 → Primal |
| simplex_unscaled_solution_strategy | `int` | [`0`, `2`] | `1` | ✓ | Strategy for solving unscaled LP in simplex |
| simplex_update_limit | `int` | [`0`, `2147483647`] | `5000` |  | Limit on the number of simplex UPDATE operations |
| small_matrix_value | `float64` | [`1e-12`, `+Inf`] | `1e-09` |  | Lower limit on matrix entries: values smaller than this will be treated as zero |
| solution_file | `string` | N/A | `""` |  | Solution file |
| solve_relaxation | `bool` | [`false`, `true`] | `false` | ✓ | Solve the relaxation of discrete model components |
| solver | `string` | N/A | `"choose"` |  | Solver option: `"simplex"`, `"choose"` or `"ipm"`. If `"simplex"`/`"ipm"` is chosen then, for a MIP (QP) the integrality constraint (quadratic term) will be ignored |
| start_crossover_tolerance | `float64` | [`1e-12`, `+Inf`] | `1e-08` | ✓ | Tolerance to be satisfied before IPM crossover will start |
| threads | `int` | [`0`, `2147483647`] | `0` |  | number of threads used by HiGHS (0: automatic) |
| time_limit | `float64` | [`0`, `+Inf`] | `+Inf` |  | Time limit (seconds) |
| use_implied_bounds_from_presolve | `bool` | [`false`, `true`] | `false` | ✓ | Use relaxed implied bounds from presolve |
| use_original_HFactor_logic | `bool` | [`false`, `true`] | `true` | ✓ | Use original HFactor logic for sparse vs hyper-sparse TRANs |
| write_model_file | `string` | N/A | `""` |  | Write model file |
| write_model_to_file | `bool` | [`false`, `true`] | `false` |  | Write the model to a file |
| write_solution_style | `int` | [`-1`, `3`] | `0` |  | Style of solution file Raw (computer-readable); Pretty (human-readable): 0 → HiGHS raw; 1 → HiGHS pretty; 2 → Glpsol raw; 3 → Glpsol pretty;  |
| write_solution_to_file | `bool` | [`false`, `true`] | `false` |  | Write the primal and dual solution to a file |

Information keys
----------------

The following keys can be used in [`RawSolution`](https://pkg.go.dev/github.com/lanl/highs#RawSolution)'s information Get methods (e.g., [`GetIntInfo`](https://pkg.go.dev/github.com/lanl/highs#RawSolution.GetIntInfo)):

| Key | Type | Description |
| :-- | :--- | :---------- |
| basis_validity | `int` | Model basis validity: 0 → Invalid; 1 → Valid |
| crossover_iteration_count | `int` | Iteration count for crossover |
| dual_solution_status | `int` | Model dual solution status: 0 → No solution; 1 → Infeasible point; 2 → Feasible point |
| ipm_iteration_count | `int` | Iteration count for IPM solver |
| max_dual_infeasibility | `float64` | Maximum dual infeasibility |
| max_integrality_violation | `float64` | Max integrality violation |
| max_primal_infeasibility | `float64` | Maximum primal infeasibility |
| mip_dual_bound | `float64` | MIP solver dual bound |
| mip_gap | `float64` | MIP solver gap (%) |
| mip_node_count | `int64` | MIP solver node count |
| num_dual_infeasibilities | `int` | Number of dual infeasibilities |
| num_primal_infeasibilities | `int` | Number of primal infeasibilities |
| objective_function_value | `float64` | Objective function value |
| primal_solution_status | `int` | Model primal solution status: 0 → No solution; 1 → Infeasible point; 2 → Feasible point |
| qp_iteration_count | `int` | Iteration count for QP solver |
| qp_iteration_count | `int` | Iteration count for QP solver |
| simplex_iteration_count | `int` | Iteration count for simplex solver |
| sum_dual_infeasibilities | `float64` | Sum of dual infeasibilities |
| sum_primal_infeasibilities | `float64` | Sum of primal infeasibilities |
