# Week 9 — Sprint Plan and Results

**Connect NYC · November 10–16, 2026**

[Sprint Goal — Milestone](https://github.com/gcivil-nyu-org/team2-mon-fall26/milestone/5) · [ZenHub Week 9 Sprint](https://app.zenhub.com/workspaces/team2-mon-fall26-6abac04191c8f10036678597/reports/burndown?milestoneId=Z2lkOi8vcmFwdG9yL1NwcmludC81MzIyOTUy) · [Retrospective](Week-9-Sprint-Retrospective) · [Testing Guide](Testing-Guide) · [Project Status](Project-Status)

[Sprint Goal and Final-Delivery Checklist — #84](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/84)

**Result:** the team prepared 59 manual test scenarios across all eight Epics, added clustering across the main map, and extended shared moderation to forum content. These improvements reached main through PR #85; PR #86 fixed the static-asset test that blocked CI. Main build #77 passes all 294 tests, and the production map now loads clustering. All 31 existing User Stories are closed. Recording testing-party results and resolving feedback are the final follow-up work.

## 1. CI and Coverage — Scrum Master

[![Travis main](https://app.travis-ci.com/gcivil-nyu-org/team2-mon-fall26.svg?branch=main)](https://app.travis-ci.com/github/gcivil-nyu-org/team2-mon-fall26/builds)
[![Coveralls develop](https://coveralls.io/repos/github/gcivil-nyu-org/team2-mon-fall26/badge.svg?branch=develop)](https://coveralls.io/github/gcivil-nyu-org/team2-mon-fall26?branch=develop)

The latest verified passing main build, [#77 / 279201816](https://app.travis-ci.com/github/gcivil-nyu-org/team2-mon-fall26/builds/279201816), ran **294 tests** and reported **98% coverage** on November 16 at main `66c8c12`. Both PR #86 checks also passed. Coverage reflects the configured `--source=.` scope, including test and migration files; it is not a manual acceptance percentage. The develop badge reflects that branch's separately reported coverage.

The release repair was also checked locally on isolated MySQL 8.4: all 294 tests, Black, Flake8, Django checks, migration consistency and static-file collection passed. The map asset test now resolves Django's actual static URLs, supporting both hashed production filenames and development filenames.

## 2. Travis Build History — Scrum Master

| Build | Date | Result |
| --- | --- | --- |
| [#68 / 279163642](https://app.travis-ci.com/github/gcivil-nyu-org/team2-mon-fall26/builds/279163642) | November 10 | Passed on main `ecb2093`. |
| [#69 / 279172372](https://app.travis-ci.com/github/gcivil-nyu-org/team2-mon-fall26/builds/279172372) | November 11 | Passed: 266 tests, 99% reported coverage. |
| [#70 / 279180908](https://app.travis-ci.com/github/gcivil-nyu-org/team2-mon-fall26/builds/279180908) | November 12 | Canceled; the job log explicitly reports insufficient credits balance. |
| [#71 / 279201629](https://app.travis-ci.com/github/gcivil-nyu-org/team2-mon-fall26/builds/279201629) and [#72 / 279201700](https://app.travis-ci.com/github/gcivil-nyu-org/team2-mon-fall26/builds/279201700) | November 16 | PR #85 and main each failed one map asset test because it expected unhashed filenames. |
| [#74 / 279201775](https://app.travis-ci.com/github/gcivil-nyu-org/team2-mon-fall26/builds/279201775) and [#75 / 279201779](https://app.travis-ci.com/github/gcivil-nyu-org/team2-mon-fall26/builds/279201779) | November 16 | Both checks passed for repair PR #86. |
| [#77 / 279201816](https://app.travis-ci.com/github/gcivil-nyu-org/team2-mon-fall26/builds/279201816) | November 16 | Passed on main `66c8c12`: 294 tests and 98% reported coverage. |

The November 16 test failure was fixed in PR #86. It is separate from the earlier November 12 credit-related cancellation.

## 3. Sprint Goal — Product Owner

**Prepare Connect NYC for the testing party and final delivery by documenting the full user journey, improving map readability with the complete NYC dataset, and extending shared moderation to discussion content.**

Show the [Week 9 milestone](https://github.com/gcivil-nyu-org/team2-mon-fall26/milestone/5), also available through the connected repository in ZenHub. This goal and work summary were recorded on November 16 from the week's delivery records; they are not a reconstructed point forecast.

| Completed work | Related scope | Project value |
| --- | --- | --- |
| Testing Document: 59 scenarios with actions and expected outcomes | E01–E08 | Gives testers a repeatable journey across public, contributor and administrator functions. |
| [PR #82 — map clustering](https://github.com/gcivil-nyu-org/team2-mon-fall26/pull/82), promoted to main in #85 | E01 / US01 #8 | Groups nearby markers across the full NYC map; users zoom in to explore individual locations. |
| [PR #83 — forum moderation](https://github.com/gcivil-nyu-org/team2-mon-fall26/pull/83), promoted to main in #85 | E05 / US19–US21 #29–#31 | Extends existing reporting, holds, administrator decisions and audit logs to posts, comments and replies. |
| [PR #80 — branch synchronization](https://github.com/gcivil-nyu-org/team2-mon-fall26/pull/80) | Integration maintenance | Brings the released main history into develop before the final increment. |
| [PR #85 — main promotion](https://github.com/gcivil-nyu-org/team2-mon-fall26/pull/85) and [PR #86 — CI repair](https://github.com/gcivil-nyu-org/team2-mon-fall26/pull/86) | Release validation | Integrates the week's improvements and restores passing checks with production static-file handling. |

E08 continues to own discussions; E05 provides their shared moderation. No duplicate discussion or review Stories were introduced.

### Map Clustering — E01 / US01

**All plotted locations on the main map now participate in clustering.** With 3,319 hotspot records in the full NYC dataset, this makes dense areas easier to browse and select.

- At a citywide zoom level, nearby map markers appear as numbered clusters.
- Clicking a cluster or zooming in expands it into smaller groups and individual location pins. Zooming out groups nearby pins again.
- Search and filters determine which hotspots appear; clustering applies to those matching results.
- Selecting a hotspot from the chooser reveals its marker and opens its popup, connecting the map to the correct hotspot details.
- Locations shared by multiple hotspot records retain a popup listing the separate records. A hotspot profile keeps its single-location map.

**User journey:** open Explore map → select a numbered cluster → zoom in → choose a hotspot → open its profile. Apply a borough or provider filter to explore a smaller set of clustered results.

This improves the existing US01 map experience and does not create a new estimated Story or duplicate its earlier points.

## 4. Production Live Demonstration — Product Owner

[Open production](http://connectnyc-production.eba-is8zkwpz.us-east-2.elasticbeanstalk.com/).

| Sequence | Show | Explain |
| --- | --- | --- |
| 1 | Open the full NYC map, expand a numbered cluster, select a hotspot, then apply a filter and open a profile. | Clustering makes 3,319 hotspot records easier to explore while preserving selection, search, filters and access to official details. |
| 2 | On designated demo content, show ratings/reviews, availability and following. | Community feedback and personal follow lists support decisions beyond finding a location. |
| 3 | Open Inbox using the designated contributor session and follow a notification to related content. | US27 connects followed hotspots to updates. The route now redirects anonymous visitors to sign-in rather than returning 404. |
| 4 | Browse discussions and demonstrate a topic, reply and helpful vote. | US28–US30 support conversation while remaining separate from hotspot ratings. |
| 5 | Open the Testing Guide. | Explain that 59 prepared scenarios cover normal, invalid-input, permission and empty-state cases. |

**Release check, November 16:** main `66c8c12` includes clustering, forum moderation and the CI repair; main build #77 passed. The production map now serves the clustering script and stylesheet, and its API returns 3,319 hotspots. Full interactive acceptance and the 59-case manual execution record remain separate from these read-only checks.

## 5. Sprint Forecast — Scrum Master

**Original Week 9 Sprint Planning forecast: not recorded.** The week concentrated on improvements to existing functionality and testing preparation. No retrospective estimates are assigned to PRs or documentation tasks.

Use the [Week 9 milestone](https://github.com/gcivil-nyu-org/team2-mon-fall26/milestone/5) and [ZenHub November 10–16 Sprint](https://app.zenhub.com/workspaces/team2-mon-fall26-6abac04191c8f10036678597/reports/burndown?milestoneId=Z2lkOi8vcmFwdG9yL1NwcmludC81MzIyOTUy) to show the work. Sprint membership was reconciled on November 16: PRs #80, #82 and #83 are Closed; checklist #84 is In Progress for release validation and test execution. All four records are unestimated, so ZenHub cannot plot a point burndown. Completed PRs are not counted as new User Story points. US27–US30 closed on November 9 and stay in the Week 8 milestone.

## 6. Points Actually Closed — Scrum Master

**New estimated User Story points closed during November 10–16: 0 recorded. All 31 existing User Stories are closed cumulatively.** This week delivered improvements to already closed Stories, rather than a new set of estimated Stories.

| Story / scope | Specific completed functionality | Accounting |
| --- | --- | --- |
| US01 / #8 | All plotted map locations now participate in clustering through PR #82, including filtered results and selected-hotspot reveal. | Promoted to main in #85; the Story's earlier points are not counted again. |
| US19–US21 / #29–#31 | Existing moderation gained forum posts/comments/replies, holds, reporting and administrator decisions through PR #83. | Promoted to main in #85; no new estimate was recorded. |
| US27 / #37 | Inbox, unread state, notification preferences and links to hotspot updates. | Closed November 9 in Week 8; unestimated. |
| US28–US30 / #38–#40 | Discussion topics, comments/replies and helpful vote add/remove. | Closed November 9 in Week 8; unestimated. |
| Testing preparation | 59 manual scenarios across E01–E08. | Documentation deliverable; not converted into story points. |

Week 6's 19 points and Week 7's 11 points remain in their original sprint records. The cumulative closure count does not imply that unimplemented optional scope, such as seating/accessibility tags, has been delivered.

## 7. Lessons Learned — Scrum Master

[Week 9 Retrospective](Week-9-Sprint-Retrospective) · [Cumulative Retrospective Archive](Sprint-Retrospectives).

- Realistic data volume matters: 3,319 hotspots made map readability a practical usability concern.
- Reusing E05 for forum moderation kept reporting rules and administrator tools consistent.
- A useful test guide includes permissions, invalid input, duplicates and empty states as well as successful actions.
- Test with production static-file settings: asset URLs include content hashes after collection, so checks must resolve the actual URLs.
- Record the deployed version and test results separately from development completion; reserve CI capacity for release verification.

## 8. Likely Next Sprint Goal — Product Owner

**Complete testing-party feedback and final release validation, fix the highest-impact defects, and prepare a stable production handoff.**

1. Complete interactive production acceptance of clustering and forum moderation, and synchronize the CI repair back to develop.
2. Execute the prepared scenarios and the supplemental map/moderation cases; record actual results and reproducible defects.
3. Fix and retest high-priority issues, check the complete user journey, and update the final project documentation.

Testing preparation, main integration and automated validation are complete. The production map serves clustering; recorded interactive acceptance, manual test execution and feedback resolution remain the final follow-up work.
