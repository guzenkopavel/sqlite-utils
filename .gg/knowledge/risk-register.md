# Risk Register

Auto-generated from project analysis. IDs are stable -- never renumber.

| ID | Severity | Category | Title |
|----|----------|----------|-------|
| R001 | High | Bus Factor | Single contributor for docs/ |
| R002 | Medium | Code Quality | No linter configured |
| R003 | High | Code Quality | No test framework detected |
| R004 | High | Change Risk | 4 files with high change risk score |

### R001: Single contributor for docs/

**Severity:** High  
**Category:** Bus Factor

Module `docs/` has only 1 contributor(s). Knowledge loss risk if that person leaves.

**Recommendation:** Cross-train team on `docs/`, add documentation, pair program.

### R002: No linter configured

**Severity:** Medium  
**Category:** Code Quality

No linting tools detected. Code style inconsistencies accumulate over time.

**Recommendation:** Add a linter appropriate for test(2) project.

### R003: No test framework detected

**Severity:** High  
**Category:** Code Quality

No testing infrastructure found. Changes cannot be verified automatically.

**Recommendation:** Add a test framework and start with critical path tests.

### R004: 4 files with high change risk score

**Severity:** High  
**Category:** Change Risk

Files with composite risk >5.0 (churn + coupling + bus factor): `.github/workflows/spellcheck.yml` (8.4), `.github/workflows/test-coverage.yml` (8.4), `.github/workflows/test.yml` (6.2). Changes here are most likely to cause regressions.

**Recommendation:** Add tests for high-risk files before modifying. Use grepai trace callers.
