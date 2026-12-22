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

## Evidence

### Proof for the captain

<!-- Per acceptance criterion: a mark (✅ / ❌ / ⚠️), one plain sentence, and the proof visible without a click — before/after images side by side (with the prototype baseline as a third image when the issue links one), a silent GIF of about 10 s or less, or a three-line before/after excerpt.
     For a change visible on a screen, also link a narrated video that plays with controls (play/pause, seek bar, current/total time) where the project's instructions say, with captions in their own high-contrast bordered strip outside the picture and callouts beside screenshots.
     Media are for the captain only; agents check them by text and never load images or videos into context. -->

- ✅ **_Criterion_:** _One plain sentence on what changed and what the proof shows._
  - _Inline proof: before/after images side by side (baseline, after, before when the issue links a prototype baseline), a silent GIF (~10 s or less), or a three-line before/after excerpt._
- _Narrated video (changes visible on a screen): link to video with player controls._

<details>
<summary>Evidence record (for agents and reviewers)</summary>

<!-- One row per acceptance criterion. Green CI is a precondition, never evidence on its own.
     - Result: Met, Not met, or `Not verified` with the reason (counts as not met).
     - Evidence: embed images or short silent GIFs from a named evidence branch that stays after merge, give the changed-pixel share and the changed regions (each named by its element) of head against each linked prototype baseline, link any narrated video and its text check report, or put text evidence (transcripts, data extracts) inline in a collapsed `<details>` block with the full log linked. Use scratch, fixture, or isolated setups with no credentials or personal data. State the reason if the evidence form differs from the plan.
     - Tested commit: actual full head SHA (plus base SHA for comparisons and bug fixes; never a placeholder or command). -->

| Criterion | Result | Evidence | What to look for | How to repeat | Tested commit |
| --- | --- | --- | --- | --- | --- |
| _Acceptance criterion_ | _Met / Not met / Not verified (reason)_ | _Embedded artifact or link_ | _One sentence on what the artifact proves_ | _Exact command or steps_ | _Full head SHA (and base SHA if compared)_ |

</details>

## Tests

<!-- List the scenarios added per suite (end-to-end, integration, regression), list unit tests separately, and record the exact commands run (including static checks; the repository's AGENTS.md or README names its commands). Write "None" where a category does not apply. -->

- Scenarios added (by suite):
  - _Suite_: _scenarios added (standard, edge, failure, or regression cases)_
- Unit tests:
  - _None, or pure-logic cases covered_
- Commands run:
  - _command_ — _result_

## Types of changes

<!-- Check every category that applies. -->

- [ ] Bug fix
- [ ] Refactor
- [ ] Non-functional change (docs, templates, comments, config-only, or chore)
- [ ] Performance
- [ ] New feature
- [ ] Breaking change

## Checklist

- [ ] Related issue is linked and scope matches the issue
- [ ] Appropriate existing labels are applied to this PR
- [ ] Domain terms match the project's glossary, if any
- [ ] No unrelated changes are included
- [ ] Tests and evidence match the risk and changed behavior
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
