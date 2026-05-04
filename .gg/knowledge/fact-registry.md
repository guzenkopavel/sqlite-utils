# Fact Registry

Last compiled: 2026-05-04T04:28:40.846654+00:00

## Contributors

| Name | Commits | Last Active |
|------|---------|-------------|
| Simon Willison | 45 | 2025-12-16 |
| fry69 | 2 | 2025-11-23 |
| Copilot | 1 | 2025-11-24 |
| Benson Muite | 1 | 2025-11-23 |
| Alex Chan | 1 | 2025-10-01 |

## Most Changed Files (git)

| File | Git Changes | Agent Touches |
|------|-------------|---------------|
| sqlite_utils/cli.py | 16 | 0 |
| sqlite_utils/db.py | 13 | 0 |
| docs/changelog.rst | 11 | 0 |
| docs/cli.rst | 9 | 0 |
| docs/cli-reference.rst | 8 | 0 |
| docs/python-api.rst | 8 | 0 |
| setup.py | 8 | 0 |
| .github/workflows/test.yml | 7 | 0 |
| pyproject.toml | 7 | 0 |
| tests/test_cli.py | 7 | 0 |
| .github/workflows/publish.yml | 7 | 0 |
| tests/test_create.py | 6 | 0 |
| tests/test_cli_convert.py | 5 | 0 |
| .github/workflows/test-sqlite-support.yml | 5 | 0 |
| sqlite_utils/utils.py | 4 | 0 |
| tests/test_tracer.py | 4 | 0 |
| tests/test_cli_memory.py | 4 | 0 |
| .github/workflows/spellcheck.yml | 3 | 0 |
| .github/workflows/test-coverage.yml | 3 | 0 |
| docs/contributing.rst | 3 | 0 |

## Co-Changed Files

| File A | File B | Score |
|--------|--------|-------|
| .github/workflows/spellcheck.yml | .github/workflows/test-coverage.yml | 1.00 |
| .github/workflows/spellcheck.yml | .github/workflows/test-sqlite-support.yml | 0.60 |
| .github/workflows/test-sqlite-support.yml | .github/workflows/test-coverage.yml | 0.60 |
| .github/workflows/test.yml | .github/workflows/publish.yml | 0.56 |
| sqlite_utils/db.py | docs/python-api.rst | 0.50 |
| .github/workflows/spellcheck.yml | docs/contributing.rst | 0.50 |
| docs/contributing.rst | .github/workflows/test-coverage.yml | 0.50 |
| tests/test_tracer.py | tests/test_create.py | 0.43 |
| .github/workflows/test.yml | .github/workflows/spellcheck.yml | 0.43 |
| .github/workflows/test.yml | .github/workflows/test-coverage.yml | 0.43 |

## Commit Style

- **conventional_commits_pct**: 4.0
- **avg_message_length**: 40.0
- **top_types**: test(2)

## Code Ownership

| File | Owner | Ownership % | Contributors |
|------|-------|-------------|-------------|
| sqlite_utils/cli.py | Simon Willison | 88% | Simon Willison(14), Copilot(1), fry69(1) |
| sqlite_utils/db.py | Simon Willison | 92% | Simon Willison(12), Alex Chan(1) |
| docs/changelog.rst | Simon Willison | 100% | Simon Willison(11) |
| docs/cli.rst | Simon Willison | 100% | Simon Willison(9) |
| docs/cli-reference.rst | Simon Willison | 100% | Simon Willison(8) |
| docs/python-api.rst | Simon Willison | 100% | Simon Willison(8) |
| setup.py | Simon Willison | 88% | Simon Willison(7), Benson Muite(1) |
| .github/workflows/test.yml | Simon Willison | 100% | Simon Willison(7) |
| pyproject.toml | Simon Willison | 86% | Simon Willison(6), Copilot(1) |
| tests/test_cli.py | Simon Willison | 100% | Simon Willison(7) |
| .github/workflows/publish.yml | Simon Willison | 100% | Simon Willison(7) |
| tests/test_create.py | Simon Willison | 100% | Simon Willison(6) |
| tests/test_cli_convert.py | Simon Willison | 100% | Simon Willison(5) |
| .github/workflows/test-sqlite-support.yml | Simon Willison | 100% | Simon Willison(5) |
| sqlite_utils/utils.py | Simon Willison | 100% | Simon Willison(4) |

## Bus Factor Risk

Modules with single contributor:
- **docs**: 1 contributor(s)

## Code Churn

| File | Changes | +Lines | -Lines | Churn Ratio |
|------|---------|--------|--------|-------------|
| docs/cli-reference.rst | 8 | 0 | 0 | 0.0 |
| mypy.ini | 1 | 0 | 0 | 0.0 |
| sqlite_utils/cli.py | 16 | 0 | 0 | 0.0 |
| sqlite_utils/db.py | 13 | 0 | 0 | 0.0 |
| sqlite_utils/hookspecs.py | 1 | 0 | 0 | 0.0 |
| sqlite_utils/plugins.py | 2 | 0 | 0 | 0.0 |
| sqlite_utils/recipes.py | 2 | 0 | 0 | 0.0 |
| sqlite_utils/utils.py | 4 | 0 | 0 | 0.0 |
| tests/test_docs.py | 1 | 0 | 0 | 0.0 |
| tests/test_tracer.py | 4 | 0 | 0 | 0.0 |
| .github/workflows/test.yml | 7 | 0 | 0 | 0.0 |
| docs/conf.py | 1 | 0 | 0 | 0.0 |
| pyproject.toml | 7 | 0 | 0 | 0.0 |
| tests/conftest.py | 2 | 0 | 0 | 0.0 |
| tests/test_cli_convert.py | 5 | 0 | 0 | 0.0 |

## Change Risk Scores

Composite of churn, coupling, and bus factor:

| File | Risk Score |
|------|------------|
| .github/workflows/spellcheck.yml | 8.43 |
| .github/workflows/test-coverage.yml | 8.43 |
| .github/workflows/test.yml | 6.21 |
| .github/workflows/test-sqlite-support.yml | 5.01 |
| docs/contributing.rst | 3.84 |
| docs/python-api.rst | 3.75 |
| .github/workflows/publish.yml | 3.64 |
| sqlite_utils/db.py | 3.44 |
| docs/changelog.rst | 3.09 |
| sqlite_utils/cli.py | 3.00 |
| docs/cli.rst | 2.53 |
| docs/cli-reference.rst | 2.25 |
| setup.py | 2.25 |
| tests/test_create.py | 1.98 |
| pyproject.toml | 1.97 |

## Dormant Files (>6 months)

- docs/_static/img/tui.png (last changed: 2025-01-10)
- tests/test_upsert.py (last changed: 2025-05-08)

## Architectural Changes

| Date | Type | Message | Files |
|------|------|---------|-------|
| 2025-12-16 | large_change | More type annotations (#697) | 10 |
| 2025-12-16 | large_change | Type fixes now enforced by ty | 13 |
| 2025-12-11 | large_change | Database as a context manager, fixed many pytest w | 12 |
| 2025-12-11 | config_change | pip install . --group dev | 1 |
| 2025-12-11 | large_change | dependency-groups.dev and uv in docs (#691) | 10 |
| 2025-11-24 | dependency_change | Remove Sentinel workaround for Click 8.3.1+ (#685) | 2 |
| 2025-11-24 | dependency_change | Add pip as a dependency to ensure plugin installat | 1 |
| 2025-11-23 | config_change | Add 3.14 to the publish.yml workflow | 1 |
| 2025-11-23 | dependency_change | Release 4.0a1 | 1 |
| 2025-11-23 | large_change | Use REAL not FLOAT as SQLite column type (#680) | 9 |
| 2025-11-23 | large_change | Use double quotes not braces for tables and column | 20 |
| 2025-11-23 | dependency_change | Use uv in the Justfile, refs #674 | 3 |
| 2025-11-23 | large_change | Removed convert skip_false and --skip-false, close | 8 |
| 2025-11-23 | large_change | Port from setup.py to pyproject.toml | 11 |
| 2025-11-23 | config_change | Update GitHub Actions workflow cache configuration | 5 |
| 2025-10-01 | config_change | SQLite tests against Python 3.10 | 1 |
| 2025-10-01 | config_change | Run cog with --diff to show errors | 1 |
| 2025-10-01 | config_change | Test on 3.14 and 3.14t, drop 3.9 | 3 |
| 2025-05-07 | config_change | Test against multiple SQLite versions (#654) | 5 |
| 2024-11-23 | config_change | Drop Python 3.9, add Python 3.13 to all CI | 3 |

## Dependency History

| Date | Action | File | Commit |
|------|--------|------|--------|
| 2025-12-16 | modified | pyproject.toml | Type fixes now enforced by ty |
| 2025-12-11 | modified | pyproject.toml | dependency-groups.dev and uv in docs (#6 |
| 2025-11-24 | modified | pyproject.toml | Remove Sentinel workaround for Click 8.3 |
| 2025-11-24 | modified | pyproject.toml | Add pip as a dependency to ensure plugin |
| 2025-11-23 | modified | pyproject.toml | Release 4.0a1 |
| 2025-11-23 | modified | pyproject.toml | Use uv in the Justfile, refs #674 |
| 2025-11-23 | removed | pyproject.toml | Port from setup.py to pyproject.toml |

## Feature Velocity

| Month | Features | Fixes | Refactors | Tests | Other |
|-------|----------|-------|-----------|-------|-------|
| 2025-11 | 0 | 0 | 0 | 2 | 0 |

## Work Patterns (commits by hour)

  07:00  # (1)
  09:00  # (1)
  10:00  # (1)
  11:00  ### (3)
  12:00  ### (3)
  13:00  ###### (6)
  14:00  ######## (8)
  15:00  ##### (5)
  16:00  # (1)
  17:00  ### (3)
  19:00  ### (3)
  20:00  #### (4)
  21:00  ## (2)
  22:00  ######## (8)
  23:00  # (1)

## Timeline
- First commit: 2024-11-23
- Last commit: 2025-12-16
- Total commits: 50
- Total pipeline events: 0
