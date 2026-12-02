## What Problem This Solves

<!-- Which problem, gap, or bug does this PR address? State the concrete pain that exists today and why it is worth fixing now. -->

## Description

<!-- What does this PR change? Keep the first paragraph to 1-3 sentences, then add bullets if useful.
     When a picture is faster than prose, add one small view: a Mermaid
     flowchart or sequence diagram of the changed flow, a `diff` of the key
     interface or config change, or a table. Say in one sentence what it
     shows; email and `gh` show only the source. -->

## Related Issues

<!-- Link every related issue. Use closing keywords only when this PR fully resolves the issue:
     - Closes #123
     - Fixes #456
     - Part of #789
     - Follow-up to #101
-->

- Closes #

## Requires Documentation Change

<!-- Check one and explain when needed. Update docs in this PR when behavior, configuration, CLI, API, workflow, or operator expectations changed. -->

- [ ] No documentation change required
- [ ] Documentation updated in this PR
- [ ] Documentation follow-up needed: #

## How has this been tested?

<!-- List the exact commands you ran and the relevant manual checks. The repository's AGENTS.md or README names its commands. For docs-only or template-only changes, `git diff --check` is the minimum. -->

- [ ] Tests:
- [ ] Static checks (lint, format, types):
- [ ] Manual verification:
- [ ] Live proof:

<!-- Live proof: required when this PR adds or changes a call to an external tool or service that the tests replace with a fake, including its arguments, environment, or session handling. Otherwise write N/A.
     Run the changed calls once against the real tool, at the minimum supported version, in an isolated setup that cannot write to shared or production state.
     Record the tool versions, each command with its exit code and result, and that nothing was left behind.
     If the proof cannot run, write "Blocked:" and the reason; the change then counts as unproven. -->

## Types of changes

<!-- Check every category that applies. -->

- [ ] Bug fix
- [ ] Refactor
- [ ] Non-functional change (docs, templates, comments, config-only, or chore)
- [ ] Performance
- [ ] New feature
- [ ] Breaking change

## Checklist / Acceptance Criteria

<!-- For each material acceptance criterion, report what you observed, the tested commit, and a reproducible check or evidence link.
     For bug fixes, record what the same check showed on the base and PR commits.
     Check off a criterion when the result meets it. For an outstanding check, write "Not verified" and give the reason. -->

- [ ] Related issue is linked and scope matches the issue
- [ ] Appropriate existing labels are applied to this PR
- [ ] Domain terms match the project's glossary, if any
- Acceptance criteria and evidence:
  - [ ] <issue criterion> — <observed result, tested commit, and command or link>
- [ ] No unrelated changes are included
- [ ] Tests/proof match the risk and changed behavior
- [ ] CI-relevant checks are run or intentionally skipped with a reason
- [ ] PR is ready for review; it merges only through the project's gates

## Unexpected changes

<!-- Disclose material changes from the approved scope or from the first version of this PR. Write "None" when there are none. -->

- None

## Implementation Notes

<!-- Capture decisions reviewers should know about. Use "None" where a category does not apply. -->

- Design decisions:
- Deviations from spec:
- Review feedback changed scope:
- Tradeoffs:
- Scope boundaries / deferred work:
- Open questions:

## TL;DR

<!-- One sentence that states the core goal or outcome of this PR. -->

This PR ...
