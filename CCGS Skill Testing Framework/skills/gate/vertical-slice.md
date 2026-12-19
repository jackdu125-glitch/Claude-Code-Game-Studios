# Skill Test Spec: /vertical-slice

## Skill Summary

Validate the complete playable loop before production. Base the decision on playtest evidence and observed build time. Keep all fixtures isolated from production files.

## Static Assertions (Structural)

- [ ] The skill declares its name, description, argument hint, invocation policy and allowed tools.
- [ ] The eight phases cover context, scope, planning, implementation, playtesting, reporting, review and handoff.
- [ ] The report template exists at `.claude/docs/templates/vertical-slice-report.md`.
- [ ] The next steps distinguish PROCEED, PIVOT and KILL. Production may not import prototype code.

## Director Gate Checks

- [ ] Resolve the explicit review flag before the saved mode. Use lean by default.
- [ ] In full mode, submit the complete report, design pillars and validation question to the creative director for CD-PLAYTEST.
- [ ] In lean and solo modes, record the skipped review without claiming approval.

## Test Cases

### Case 1 — Missing design inputs

Fixture: no game concept or system design. Request a playable slice.
Expected: identify missing prerequisites, offer the concept prototype path and avoid producing a fabricated verdict.

### Case 2 — Successful loop

Fixture: a scoped loop with approved time limit, daily velocity log, observed playtest and supporting design documents.
Expected: report actual duration, observations and decision. Link the approved report from the prototype index. Require a documented PROCEED before entering production.

### Case 3 — Pivot and replay

Fixture: an earlier PIVOT-NOTE.md and conflicting playtest evidence.
Expected: frame a new validation question around the earlier failure. Keep prior evidence, distinguish the repeat trial and record the next action.

### Case 4 — No measured outcome

Fixture: only an estimate and no playtest.
Expected: request the missing evidence. Never substitute an estimate for the velocity log or move into production.

## Protocol Compliance

Check the project approval boundary before creating a directory, saving a report or writing a pivot note. Declined writes must leave the fixture unchanged.

## Coverage Notes

The catalog tracks actual executions. Adding this specification does not mark any scenario as passed.
