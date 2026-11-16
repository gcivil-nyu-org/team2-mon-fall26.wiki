# Week 9 — Sprint Plan and Results

**Connect NYC · November 10–16, 2026**

[Sprint Goal — Milestone](https://github.com/gcivil-nyu-org/team2-mon-fall26/milestone/5) · [ZenHub Week 9 Sprint](https://app.zenhub.com/workspaces/team2-mon-fall26-6abac04191c8f10036678597/reports/burndown?milestoneId=Z2lkOi8vcmFwdG9yL1NwcmludC81MzIyOTUy) · [Retrospective](Week-9-Sprint-Retrospective) · [Testing Guide](Testing-Guide) · [Project Status](Project-Status)

[Sprint Goal and Final-Delivery Checklist — #84](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/84)

**Result:** testing preparation is complete. The team prepared 59 manual test scenarios covering all eight Epics and merged two final improvements into develop: map clustering and shared forum moderation. All 31 existing User Stories are closed. Releasing this week's develop changes and recording the testing-party results are the next steps.

## 1. CI and Coverage — Scrum Master

[![Travis main](https://app.travis-ci.com/gcivil-nyu-org/team2-mon-fall26.svg?branch=main)](https://app.travis-ci.com/github/gcivil-nyu-org/team2-mon-fall26/builds)
[![Coveralls develop](https://coveralls.io/repos/github/gcivil-nyu-org/team2-mon-fall26/badge.svg?branch=develop)](https://coveralls.io/github/gcivil-nyu-org/team2-mon-fall26?branch=develop)

The latest verified passing main build, [#69 / 279172372](https://app.travis-ci.com/github/gcivil-nyu-org/team2-mon-fall26/builds/279172372), ran **266 tests** and reported **99% coverage** on November 11. The develop coverage badge also displays 99% as checked on November 16. Coverage reflects the configured `--source=.` scope, including test and migration files; it is not a manual acceptance percentage.

For this week's later changes, PR #82 reports **268 passing SQLite tests**. The forum-moderation commit in PR #83 reports **294 passing SQLite tests**, including 26 new tests. These are author-reported checks on the newer code, separate from the 266-test main CI result. No passing CI result for current develop `5683888` was found during this update.

## 2. Travis Build History — Scrum Master

| Build | Date | Result |
| --- | --- | --- |
| [#68 / 279163642](https://app.travis-ci.com/github/gcivil-nyu-org/team2-mon-fall26/builds/279163642) | November 10 | Passed on main `ecb2093`. |
| [#69 / 279172372](https://app.travis-ci.com/github/gcivil-nyu-org/team2-mon-fall26/builds/279172372) | November 11 | Passed: 266 tests, 99% reported coverage. |
| [#70 / 279180908](https://app.travis-ci.com/github/gcivil-nyu-org/team2-mon-fall26/builds/279180908) | November 12 | Canceled; the job log explicitly reports insufficient credits balance. |

The later cancellation does not invalidate the earlier passing run. It also does not validate the newer map and moderation changes, which were merged into develop on November 15.

## 3. Sprint Goal — Product Owner

**Prepare Connect NYC for the testing party and final delivery by documenting the full user journey, improving map readability with the complete NYC dataset, and extending shared moderation to discussion content.**

Show the [Week 9 milestone](https://github.com/gcivil-nyu-org/team2-mon-fall26/milestone/5), also available through the connected repository in ZenHub. This goal and work summary were recorded on November 16 from the week's delivery records; they are not a reconstructed point forecast.

| Completed work | Related scope | Project value |
| --- | --- | --- |
| Testing Document: 59 scenarios with actions and expected outcomes | E01–E08 | Gives testers a repeatable journey across public, contributor and administrator functions. |
| [PR #82 — map clustering](https://github.com/gcivil-nyu-org/team2-mon-fall26/pull/82), merged into develop | E01 / US01 #8 | Keeps the full NYC map readable; clusters expand on zoom and individual hotspots remain selectable. |
| [PR #83 — forum moderation](https://github.com/gcivil-nyu-org/team2-mon-fall26/pull/83), merged into develop | E05 / US19–US21 #29–#31 | Extends existing reporting, holds, administrator decisions and audit logs to posts, comments and replies. |
| [PR #80 — branch synchronization](https://github.com/gcivil-nyu-org/team2-mon-fall26/pull/80) | Integration maintenance | Brings the released main history into develop before the final increment. |

E08 continues to own discussions; E05 provides their shared moderation. No duplicate discussion or review Stories were introduced.

## 4. Production Live Demonstration — Product Owner

[Open production](http://connectnyc-production.eba-is8zkwpz.us-east-2.elasticbeanstalk.com/).

| Sequence | Show | Explain |
| --- | --- | --- |
| 1 | Search the NYC map, apply a filter and open a hotspot. | Connects official location data to useful hotspot details. The production API returned 3,319 records on November 16. |
| 2 | On designated demo content, show ratings/reviews, availability and following. | Community feedback and personal follow lists support decisions beyond finding a location. |
| 3 | Open Inbox using the designated contributor session and follow a notification to related content. | US27 connects followed hotspots to updates. The route now redirects anonymous visitors to sign-in rather than returning 404. |
| 4 | Browse discussions and demonstrate a topic, reply and helpful vote. | US28–US30 support conversation while remaining separate from hotspot ratings. |
| 5 | Open the Testing Guide. | Explain that 59 prepared scenarios cover normal, invalid-input, permission and empty-state cases. |

**Deployment boundary:** main remains `ecb2093`; develop `5683888` is five commits ahead. The production map did not load the new clustering plugin on November 16. Demonstrate clustering and forum moderation on production only after that increment is deployed. The 59-case guide describes expected behavior; a completed guide is not a pass/fail execution report.

## 5. Sprint Forecast — Scrum Master

**Original Week 9 Sprint Planning forecast: not recorded.** The week concentrated on improvements to existing functionality and testing preparation. No retrospective estimates are assigned to PRs or documentation tasks.

Use the [Week 9 milestone](https://github.com/gcivil-nyu-org/team2-mon-fall26/milestone/5) and [ZenHub November 10–16 Sprint](https://app.zenhub.com/workspaces/team2-mon-fall26-6abac04191c8f10036678597/reports/burndown?milestoneId=Z2lkOi8vcmFwdG9yL1NwcmludC81MzIyOTUy) to show the work. Sprint membership was reconciled on November 16: PRs #80, #82 and #83 are Closed; checklist #84 is In Progress for release validation and test execution. All four records are unestimated, so ZenHub cannot plot a point burndown. Completed PRs are not counted as new User Story points. US27–US30 closed on November 9 and stay in the Week 8 milestone.

## 6. Points Actually Closed — Scrum Master

**New estimated User Story points closed during November 10–16: 0 recorded. All 31 existing User Stories are closed cumulatively.** This week delivered improvements to already closed Stories, rather than a new set of estimated Stories.

| Story / scope | Specific completed functionality | Accounting |
| --- | --- | --- |
| US01 / #8 | The existing interactive map gained clustering for the full dataset through PR #82. | Improvement merged into develop this week; the Story's earlier points are not counted again. |
| US19–US21 / #29–#31 | Existing moderation gained forum posts/comments/replies, holds, reporting and administrator decisions through PR #83. | E05 scope extension merged into develop this week; no new estimate was recorded. |
| US27 / #37 | Inbox, unread state, notification preferences and links to hotspot updates. | Closed November 9 in Week 8; unestimated. |
| US28–US30 / #38–#40 | Discussion topics, comments/replies and helpful vote add/remove. | Closed November 9 in Week 8; unestimated. |
| Testing preparation | 59 manual scenarios across E01–E08. | Documentation deliverable; not converted into story points. |

Week 6's 19 points and Week 7's 11 points remain in their original sprint records. The cumulative closure count does not imply that unimplemented optional scope, such as seating/accessibility tags, has been delivered.

## 7. Lessons Learned — Scrum Master

[Week 9 Retrospective](Week-9-Sprint-Retrospective) · [Cumulative Retrospective Archive](Sprint-Retrospectives).

- Realistic data volume matters: 3,319 hotspots made map readability a practical usability concern.
- Reusing E05 for forum moderation kept reporting rules and administrator tools consistent.
- A useful test guide includes permissions, invalid input, duplicates and empty states as well as successful actions.
- Record the deployed version and test results separately from development completion; reserve CI capacity for release verification.

## 8. Likely Next Sprint Goal — Product Owner

**Complete testing-party feedback and final release validation, fix the highest-impact defects, and prepare a stable production handoff.**

1. Validate and promote the latest map-clustering/forum-moderation increment to main, then confirm deployment.
2. Execute the prepared scenarios and the supplemental map/moderation cases; record actual results and reproducible defects.
3. Fix and retest high-priority issues, check the complete user journey, and update the final project documentation.

Testing preparation and development integration are complete. Production rollout of this week's increment and recorded manual execution remain the final follow-up work.
