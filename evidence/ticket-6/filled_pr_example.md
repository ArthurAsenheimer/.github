## What Problem This Solves

Users cannot export filtered reports to CSV without copying rows by hand.

## Description

Adds a `--format csv` flag to the report command so operators can export filtered rows directly.

## Related Issues

- Closes #42

## Requires Documentation Change

- [ ] No documentation change required
- [x] Documentation updated in this PR
- [ ] Documentation follow-up needed: #

## Evidence

| Criterion | Result | Evidence | What to look for | How to repeat | Tested commit |
| --- | --- | --- | --- | --- | --- |
| AC1: `--format csv` exports filtered rows with header and RFC-4180 quoting | Met | Collapsed transcript below (full log: `evidence/ac1-csv-export.txt`) | Exit code `0`, header row plus 2 filtered rows with quoted comma field, matching base vs head diff. | `report export --status open --format csv` | `7a1bbc2036496a9920535dbb0f44fa05f1674c26` (base `37e87b0a8a543448a52f713ef5ae095e2c95beba`) |
| AC2: Invalid `--format` value exits non-zero with allowed values listed | Not met | Collapsed transcript below (full log: `evidence/ac2-invalid-format.txt`) | Exits with code `2`, but omits `csv` from the allowed-values message. | `report export --format xml` | `7a1bbc2036496a9920535dbb0f44fa05f1674c26` |
| AC3: Exported CSV opens cleanly in LibreOffice Calc on macOS | Not verified — no macOS runner available in this environment | N/A | N/A — requires a macOS desktop check; counts as not met until verified. | Open `out.csv` in LibreOffice Calc on macOS and confirm columns align. | `7a1bbc2036496a9920535dbb0f44fa05f1674c26` |

<details>
<summary>AC1 and AC2 command transcripts (excerpt)</summary>

```text
$ report export --status open --format csv
id,title,status
101,"Fix, quoting",open
104,Add CSV flag,open
exit: 0

$ report export --format xml
error: unsupported format 'xml' (expected: json, table)
exit: 2
```

</details>

## Tests

- Scenarios added (by suite):
  - `tests/e2e/test_report_export.py`: standard filtered CSV export, comma/quote escaping edge case, invalid `--format` failure case
- Unit tests:
  - `tests/unit/test_csv_escape.py`: 8 pure-logic RFC-4180 escaping cases
- Commands run:
  - `pytest tests/e2e/test_report_export.py` — 2 passed, 1 failed (AC2)
  - `pytest tests/unit/test_csv_escape.py` — 8 passed

## Types of changes

- [ ] Bug fix
- [ ] Refactor
- [ ] Non-functional change (docs, templates, comments, config-only, or chore)
- [ ] Performance
- [x] New feature
- [ ] Breaking change

## Checklist

- [x] Related issue is linked and scope matches the issue
- [x] Appropriate existing labels are applied to this PR
- [x] Domain terms match the project's glossary, if any
- [x] No unrelated changes are included
- [x] Tests and evidence match the risk and changed behavior
- [x] CI-relevant checks are run or intentionally skipped with a reason
- [ ] PR is ready for review; it merges only through the project's gates

## Unexpected changes

- None

## Implementation Notes

- Design decisions: reused the standard library `csv.writer` instead of custom formatting.
- Deviations from spec: None.
- Review feedback changed scope: None.
- Tradeoffs: None.
- Scope boundaries / deferred work: Streaming export for >100k rows is deferred.
- Open questions: None.

## TL;DR

This PR adds `--format csv` export to the report command with scenario-based E2E tests and per-criterion evidence.
