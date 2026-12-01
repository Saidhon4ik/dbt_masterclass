# dbt Masterclass

A hands-on learning repository focused on **dbt Core**, SQL transformations, and analytics engineering practices using **DuckDB**.

## Learning objectives

- Understand dbt project structure and workflow.
- Build modular SQL transformation models.
- Organize transformations into staging, intermediate, and mart layers.
- Add data tests and generate model documentation.
- Practise incremental models and snapshots.
- Explore maintainable development workflows with Git.

## Technology stack

- Python
- uv
- dbt Core
- DuckDB
- SQL
- Git and GitHub

## Learning path

| Stage | Focus |
|---|---|
| Fundamentals | dbt project structure, sources, refs and basic models |
| Intermediate | Layered modelling, tests, macros, incremental models and snapshots |
| Advanced topics | Project architecture, CI/CD concepts and production-oriented practices |

## Getting started

Create and activate the project environment using uv, then use the dbt commands configured for this project:

```bash
uv sync
uv run dbt debug
uv run dbt run
uv run dbt test
uv run dbt docs generate
```

## Scope

This is a learning and practice repository. The README describes the topics being explored; consult the project files to see which stages and features are currently implemented.
