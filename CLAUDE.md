# CLAUDE.md

Guidance for working in this repository.

## What it is
`mpc_planner`: C++/ROS (1 and 2) model predictive motion planner for robots among moving people. It holds the code of
"Topology-Driven Parallel Trajectory Optimization in Dynamic Environments" (T-RO, DOI 10.1109/TRO.2024.3475047).
T-MPC++ finds up to P guidance trajectories of different homotopy classes (package `guidance_planner`, separate
repository), optimises one MPC per class in parallel, adds one non-guided MPC and takes the cheapest feasible result.

## Layout
- `solver_generator/`, `mpc_planner_modules/scripts/`: Python (CasADi) that writes the Acados or Forces Pro solver and some C++ glue.
- `mpc_planner_modules/src/`: run-time side of each cost/constraint; `guidance_constraints.cpp` is T-MPC.
- `mpc_planner/src/planner.cpp`: one MPC step; `experiment_util.cpp`: log for experiments.
- `mpc_planner_solver/`: Acados and Forces wrappers. `mpc_planner_<system>/`: node, config, launch and solver script per robot.
- `mpc_planner_jackalsimulator/`: Gazebo Jackal with pedestrians, used for the paper's simulations.

## Build and run (upstream)
Clone the companion repositories of the README, run `python3 switch_to_ros.py 1` in each (it rewrites tracked files),
generate a solver with `mpc_planner_jackalsimulator/scripts/generate_jackalsimulator_solver.py`, then
`catkin build mpc_planner_jackalsimulator`. `config/settings.yaml` chooses solver, weights and recording.

## Methods of the paper by settings (no new solver needed)
- T-MPC++: `t-mpc/use_t-mpc++: true`, `homotopy/n_paths: 4` (default). T-MPC: `use_t-mpc++: false`.
- LMPCC: `n_paths: 0` with `use_t-mpc++: true` (the paper's P = 0).
- `configuration_lmpcc` in the solver script follows a goal, not the path: it is not the LMPCC of the paper.

## Docker (replication files, not upstream)
- `docker/Dockerfile`: Noetic, Acados and companions at fixed commits, ROS 1 switch, solver, build. Forces Pro is not used.
- `docker/patch_clock.py`: applied in the image only; scales the solver's wall-time budget when Gazebo is slowed.
- `docker/demo/`: `run_demo.sh` (default command), `run_cell.sh METHOD PEDS RUNS RTF OUT [social]`, `corridor.launch`,
  `recorder.py` (independent recording), `analyse.py`, `check_demo.py`.
- Solver times in the log are seconds, although the warnings print "ms". On 2 cores use factor 0.3; factor 1.0 overruns there.
