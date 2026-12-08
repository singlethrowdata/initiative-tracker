# ADR-0008: Deploy no longer counts toward an owner's WIP

## Status
Accepted

## Context
ADR-0006 limited each owner to N projects in Design/Build/Deploy at once and excluded QA
and Awaiting Approval, because neither ties up the owner's build bandwidth. The team
reported that this was confusing: a project in Deploy is also not being actively worked
on by its owner, so it was inflating the capacity chips (e.g. an owner with several
projects in Deploy showed as far over cap).

## Decision
`WIP_CAP_STATUSES` is now `['Design', 'Build']`. Everything derived from it follows:

- `drawByOwner` / capacity chips count only Design and Build projects.
- `fullInFlightWeeks()` (slot duration for queued items and the RICE effort denominator)
  is Design+Build only.
- The per-owner queue simulation frees a slot when Design/Build finish; Deploy, like QA
  and Awaiting Approval, only adds calendar time to `finishes_in_weeks` and to
  `nextOpening`.
- Target-date/variance math (`calcPhaseTargets`) and `IN_FLIGHT_STATUSES` (the Gantt
  "architect" label) are unchanged — Deploy is still real calendar time on the Gantt.

## Consequences
Capacity chips and queue ETAs drop for owners with work sitting in Deploy. RICE scores of
projects with a non-zero `deploy_wks` rise slightly (smaller effort denominator), which can
reorder the auto-inserted queue position of newly created projects.
