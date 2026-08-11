# OpenCode Agent Instructions - KubeBench Dataset Conventions

When acting on the KubeBench codebase, you must adhere strictly to the following instructions regarding dataset lifecycle, naming conventions, and file imports.

## Task Dataset Naming Rules
1. **Never rename or modify previous versions**: Datasets under `data/tasks_v1/`, `data/tasks_v2/`, etc., represent fixed historical releases and benchmarks.
2. **Sequential Versioning**: Increment the version number (`v[N]`) sequentially for every new dataset release.
3. **Task Schema Integrity**: Ensure every task across any dataset release preserves these core fields:
   - `task_id`
   - `task_type`
   - `task_category`
   - `task_description`
   - `complexity_level`
   - `context_scenario`
