# Week 8 — Sprint Plan and Results

**Connect NYC · November 3–9, 2026**

[Milestone — Sprint Goal](https://github.com/gcivil-nyu-org/team2-mon-fall26/milestone/4) · [ZenHub — Week 8 Sprint](https://app.zenhub.com/workspaces/team2-mon-fall26-6abac04191c8f10036678597/reports/burndown?milestoneId=Z2lkOi8vcmFwdG9yL1NwcmludC81MzIyOTUx) · [Retrospective](Week-8-Sprint-Retrospective) · [Current Project Status](Project-Status)

## 1. CI and Coverage — Scrum Master

**CI — main:** [![Travis main](https://app.travis-ci.com/gcivil-nyu-org/team2-mon-fall26.svg?branch=main)](https://app.travis-ci.com/github/gcivil-nyu-org/team2-mon-fall26/builds)

**Coverage — develop:** [![Coveralls develop](https://coveralls.io/repos/github/gcivil-nyu-org/team2-mon-fall26/badge.svg?branch=develop)](https://coveralls.io/github/gcivil-nyu-org/team2-mon-fall26?branch=develop)

The reviewed release passed **266 automated tests on MySQL 8.4**, plus Black, Flake8, Django system checks and migration consistency checks. The local notification-app coverage report was **99%**, including its tests and migration; this is not a whole-project production coverage figure. The live badges above identify their actual branches.

Subsequent Travis runs were canceled because of **insufficient credits**, so the current main badge must not be presented as a successful production deployment.

## 2. Travis Build History — Scrum Master

| Build | Result | Meaning |
| --- | --- | --- |
| [PR #79 branch build 279149048](https://app.travis-ci.com/github/gcivil-nyu-org/team2-mon-fall26/builds/279149048) | Passed | Validated the notification concurrency fix. |
| [PR #79 pull-request build 279149050](https://app.travis-ci.com/github/gcivil-nyu-org/team2-mon-fall26/builds/279149050) | Passed | Validated its integration into develop. |
| [PR #78 check 279149336](https://app.travis-ci.com/github/gcivil-nyu-org/team2-mon-fall26/builds/279149336) | Canceled: insufficient credits | This was a resource interruption, not a reported test failure. |
| [Main build 279149355](https://app.travis-ci.com/github/gcivil-nyu-org/team2-mon-fall26/builds/279149355) | Canceled: insufficient credits | Deployment of the new main release is not confirmed. |

PR #79 merged into develop and PR #78 merged into main after review. Main `ecb2093`, develop `0234449` and the tested fix have identical file contents. The resource limitation and validation basis are recorded in the PR review.

## 3. Sprint Goal — Product Owner

**Enable contributors to receive relevant in-app updates for followed hotspots and open the related review, availability report or discussion.**

Show [Week 8 milestone #4](https://github.com/gcivil-nyu-org/team2-mon-fall26/milestone/4). This implements the notification goal proposed at the Week 7 review. E08 production acceptance is carryover work.

| Scope | Delivered implementation | Acceptance state |
| --- | --- | --- |
| E07 US27 / [#37](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/37) | Inbox, unread count, All/Unread filters, mark-all-read, per-type preferences and links to related content. Review/report summaries, availability alerts, linked discussions, retirement and moderation notices. | Merged and tested; Review/QA pending deployment and production acceptance. |
| E08 US28–US30 / [#38](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/38), [#39](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/39), [#40](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/40) | Topics, comments/replies and helpful forum votes were implemented in Week 7. | Acceptance carryover; not counted as newly implemented Week 8 functionality. |

Delivery PRs: [#77 — notifications](https://github.com/gcivil-nyu-org/team2-mon-fall26/pull/77), [#79 — concurrency fixes](https://github.com/gcivil-nyu-org/team2-mon-fall26/pull/79), [#78 — promotion to main](https://github.com/gcivil-nyu-org/team2-mon-fall26/pull/78). These are implementation/review changes, not three additional User Stories.

**Goal assessment:** the notification implementation and integration goal is achieved. Full production delivery remains pending. On November 9, the production map and forum returned HTTP 200, but `/inbox/` returned HTTP 404.

## 4. Production Live Demonstration — Product Owner

Open the [production application](http://connectnyc-production.eba-is8zkwpz.us-east-2.elasticbeanstalk.com/). The current release must be deployed before demonstrating US27 as production functionality.

| Journey | Demonstration | Value |
| --- | --- | --- |
| Existing discovery and following | Open a hotspot and the personal followed-hotspot list. | Connects the increment to the existing user journey. |
| Notifications, after deployment | Using designated demo accounts, follow a hotspot; another contributor submits a review or availability report; open the follower's Inbox. | Users learn about changes without repeatedly searching for the same hotspot. |
| Content navigation | Open the notification and show the related review/report section; show that it becomes read. | Updates lead directly to relevant information. |
| Preferences | Change a followed-hotspot notification preference and verify subsequent delivery respects it. | Users control which routine updates they receive. |
| E08 carryover | Verify topic creation, replies and vote add/remove with designated demo content. | Completes acceptance of the already implemented discussion journey. |

Until deployment is complete, report the production limitation explicitly. A local or integration demonstration does not substitute for the assignment's production requirement.

## 5. Sprint Forecast — Scrum Master

Show the [November 3–9 Sprint report](https://app.zenhub.com/workspaces/team2-mon-fall26-6abac04191c8f10036678597/reports/burndown?milestoneId=Z2lkOi8vcmFwdG9yL1NwcmludC81MzIyOTUx). The four listed Stories are in Review/QA and unestimated.

**Original Sprint Planning forecast: not recorded.** Scope and membership were reconciled on November 9. The selected notification Story and E08 carryover Stories have no recorded point estimates; commits and PR counts are not converted into story points.

US25/US26 and the previous sprint's **11 closed points** remain in Week 7 and are not counted again.

## 6. Points Actually Closed — Scrum Master

| Story | Specific functionality | Current state |
| --- | --- | --- |
| US27 / #37 | Followed-hotspot notifications and Inbox interactions | Implementation complete; production acceptance pending. |
| US28 / #38 | Browse and create Wi-Fi discussion topics | Previously implemented; production acceptance pending. |
| US29 / #39 | Comments and threaded replies | Previously implemented; production acceptance pending. |
| US30 / #40 | Add/remove helpful forum upvotes | Previously implemented; production acceptance pending. |

**No newly closed estimated points are recorded for this sprint.** These four Stories remain open and unestimated. This does not mean no development was delivered: US27 and its concurrency fixes are merged, but accepted-story closure and numeric velocity cannot be inferred from that fact.

## 7. Lessons Learned — Scrum Master

Show the [Week 8 Retrospective](Week-8-Sprint-Retrospective), retained in the cumulative [Sprint Retrospectives archive](Sprint-Retrospectives).

- Concurrent submissions exposed duplicate summaries and repeated outage alerts that sequential tests missed; both now have regression tests.
- CI capacity is part of release readiness. Check available build capacity before the demonstration week ends.
- Keep implementation, merge, deployment and acceptance states separate in the board and Wiki.
- Record estimates and the initial forecast during planning, rather than reconstructing them afterward.

## 8. Likely Next Sprint Goal — Product Owner

**Restore the delivery pipeline, deploy the integrated notification release, and complete the E07/E08 production acceptance journeys.**

Priorities are to resolve Travis capacity, deploy the verified main revision, verify US27 end to end, and finish US28–US30 acceptance. Close the corresponding Stories only after their criteria pass. Preserve E03 review, E06 availability, E08 discussion and E05 moderation boundaries when selecting subsequent work.
