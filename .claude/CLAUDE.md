# KubeBench Public Guidelines

This file provides guidance to agents (e.g., Claude Code) when managing tasks and datasets in this repository.

## Dataset Naming Conventions
- **Directory Pattern**: Task datasets must be stored inside `data/tasks_v[N]/` where `[N]` is a sequential integer (e.g., `tasks_v1`, `tasks_v2`).
- **Do not overwrite existing versions**: Always create a new sequential version when releasing new tasks (e.g., v2 for READ/UPDATE/DELETE).
- **Subdirectory Structure**: Each task dataset directory must mirror the 8 core Kubernetes resources:
  - `clusterrole/`
  - `clusterrolebinding/`
  - `configmap/`
  - `namespace/`
  - `role/`
  - `rolebinding/`
  - `secret/`
  - `serviceaccount/`
- **File Structure**: Parquet files inside resource subdirectories are grouped by operation and difficulty (e.g., `C_basic.parquet`, `C_intermediate.parquet`, `C_advanced.parquet`).
