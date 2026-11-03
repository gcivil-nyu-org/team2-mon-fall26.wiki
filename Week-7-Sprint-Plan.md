# Week 7 — Sprint Plan and Results

**Connect NYC · October 27–November 2, 2026**

[Milestone — Sprint Goal](https://github.com/gcivil-nyu-org/team2-mon-fall26/milestone/3) · [ZenHub Sprint](https://app.zenhub.com/workspaces/team2-mon-fall26-6abac04191c8f10036678597/reports/burndown?milestoneId=Z2lkOi8vcmFwdG9yL1NwcmludC81MzIyOTUw) · [Production application](http://connectnyc-production.eba-is8zkwpz.us-east-2.elasticbeanstalk.com/)

## 1. CI and Coverage — Scrum Master

**CI — main:** [![Travis CI main](https://app.travis-ci.com/gcivil-nyu-org/team2-mon-fall26.svg?branch=main)](https://app.travis-ci.com/github/gcivil-nyu-org/team2-mon-fall26/builds)

**Coverage — develop:** [![Coveralls develop](https://coveralls.io/repos/github/gcivil-nyu-org/team2-mon-fall26/badge.svg?branch=develop)](https://coveralls.io/github/gcivil-nyu-org/team2-mon-fall26?branch=develop)

The verified main build passes, and the develop coverage badge reports **98%**. Coverage uses the repository's configured `--source=.` scope, including tests and migrations. A separate main coverage badge currently returns unknown, so coverage is labeled with its actual branch.

## 2. Travis Build History — Scrum Master

Open the [Travis build history](https://app.travis-ci.com/github/gcivil-nyu-org/team2-mon-fall26/builds), then [main build 279108564](https://app.travis-ci.com/github/gcivil-nyu-org/team2-mon-fall26/builds/279108564).

- Revision: `5953300`, merged through [PR #71](https://github.com/gcivil-nyu-org/team2-mon-fall26/pull/71).
- Result: **passed; 223 automated tests**. Black, Flake8 and the configured MySQL test/coverage steps are part of the pipeline.
- The main build completed its configured production deployment stage. Pull-request checks skip deployment; develop targets integration and main targets production.
- After PR #71, main and develop have identical file contents. Main has two additional merge-history commits.

Build success supports the release. Acceptance also checks the running application's behavior.

## 3. Sprint Goal — Product Owner

**Enable contributors to flag inappropriate hotspot reviews and administrators to inspect and remove guideline violations, while preserving public hotspot discovery and role-based access.**

Show this goal on [Week 7 milestone #3](https://github.com/gcivil-nyu-org/team2-mon-fall26/milestone/3) in GitHub/ZenHub. This preserves the E05 goal proposed at the Week 6 review.

E06 availability/reliability, E07 following, E08 discussions and CI improvements were additional work delivered during the period. They do not replace the original goal or establish a missing planning forecast.

| Scope | Stories | Current result |
| --- | --- | --- |
| E05 — Moderation | US19–US21 / [#29](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/29), [#30](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/30), [#31](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/31) | Reviewed, merged into main and all three Stories closed. Production moderation pages and controls are visible. |
| E06 — Availability and reliability | US22–US24 / [#32](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/32), [#33](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/33), [#34](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/34) | Merged into main; owner closed all three Stories (11 points). Production availability controls are visible. |
| E07 — Following | US25–US26 / [#35](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/35), [#36](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/36) | Merged into main; production follow/unfollow, personal-list, profile-link and empty-state acceptance passed on November 2. Both Stories are closed. |
| E08 — Discussions (additional delivery) | US28–US30 / [#38](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/38), [#39](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/39), [#40](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/40) | Merged through [PR #64](https://github.com/gcivil-nyu-org/team2-mon-fall26/pull/64); public forum is available. Stories remain open. Tracked separately from the eight-story Week 7 milestone. |
| CI and release integration | [#63](https://github.com/gcivil-nyu-org/team2-mon-fall26/pull/63), [#66](https://github.com/gcivil-nyu-org/team2-mon-fall26/pull/66), [#67](https://github.com/gcivil-nyu-org/team2-mon-fall26/pull/67), [#68](https://github.com/gcivil-nyu-org/team2-mon-fall26/pull/68), [#70](https://github.com/gcivil-nyu-org/team2-mon-fall26/pull/70), [#71](https://github.com/gcivil-nyu-org/team2-mon-fall26/pull/71) | Quality/coverage checks, regression fixes and branch synchronization merged. No extra story points assigned to PRs. |

## 4. Production Live Demonstration — Product Owner

Use the [production application](http://connectnyc-production.eba-is8zkwpz.us-east-2.elasticbeanstalk.com/). The main journey demonstrates the E05 goal; the remaining journeys show the additional increment.

| Journey | Actions in the application | How it moves the project forward |
| --- | --- | --- |
| Public discovery | Search/filter the map and open a hotspot profile. | Confirms that existing public discovery still works alongside the contribution features. |
| E05 contributor reporting | On another user's written review, select **Flag**, choose a reason and submit a designated demonstration report. | Contributors can identify inappropriate content for administrator review. |
| E05 administrator moderation | Open **Admin → Open moderation**. Inspect the flagged item and reasons, review the confirmation for a justified decision, then show the moderation log and public result. | Administrators can enforce community guidelines through restricted actions and recorded decisions. |
| E06 availability | Open **Availability reports**. Submit a designated **Working** or **Unavailable** report, show its timestamp and explain the reliability display. | Users can distinguish recent availability feedback from overall experience ratings. |
| E07 following | Follow a hotspot, open **My followed hotspots**, return to the profile and unfollow it. | Users can return to frequently used locations. Notifications are still future scope. |
| E08 discussions | Open **Discussions**; show a topic, reply and helpful upvote using designated demonstration content. | Wi-Fi questions and conversations have a separate space from hotspot ratings and reviews. |

**Production acceptance:** on November 2, the existing signed-in administrator followed Bryant Park, saw it in the personal list, opened the correct profile from that list and unfollowed it. The profile returned to Follow hotspot; the list returned to its helpful empty state. The hotspot remained available and its review-section content was unchanged. This restored the account’s original following state and completes US25/US26 acceptance. Earlier observations of availability, flagging, moderation and the forum were read-only; those write/decision journeys were not repeated during this following check.

**Demo data:** the forum currently has no topics. Bryant Park currently has one availability reporter; the reliability percentage requires at least three different reporters within the recent reporting window. Explain the insufficient-data state unless suitable genuine or clearly designated demonstration reports exist.

**Goal assessment:** all eight Stories in the milestone are closed. E05/E06 closure is recorded in the existing Story records; US25/US26 are now also accepted through the production journey above. E08 remains additional implementation outside this milestone, with acceptance still open.

## 5. Sprint Forecast — Scrum Master

**Original Sprint Planning forecast: not recorded.**

The week's scope was reconstructed from commits, merged PRs and existing Stories. Sprint/milestone membership was reconciled on November 2. This delivery record cannot recover the original number of points committed during planning.

| Stories | Existing estimates | State |
| --- | --- | --- |
| E05 US19–US21 | Not estimated | Closed |
| E06 US22 | 3 | Closed |
| E06 US23 | 5 | Closed |
| E06 US24 | 3 | Closed |
| E07 US25–US26 | Not estimated | Closed after production acceptance |

The **11 recorded points** are the current estimated scope, not a reconstructed historical forecast. E08's three open, unestimated Stories are listed as additional delivery outside the milestone count.

## 6. Points Actually Closed — Scrum Master

Show the [ZenHub Week 7 Sprint Burndown](https://app.zenhub.com/workspaces/team2-mon-fall26-6abac04191c8f10036678597/reports/burndown?milestoneId=Z2lkOi8vcmFwdG9yL1NwcmludC81MzIyOTUw).

| Measure | Current record |
| --- | --- |
| Recorded points closed | **11** (US22: 3 + US23: 5 + US24: 3) |
| Recorded estimated points remaining | **0** |
| Milestone Stories closed | **8 of 8 (100%)** |
| Milestone Stories still open | **0** |
| Original forecast completion rate | Unavailable because the original forecast was not recorded |

ZenHub now shows **100% of the recorded estimated points and 100% of the eight milestone Stories closed**. The five unestimated Stories, including US25/US26, add no points. E08 acceptance and US27 notifications are outside this milestone.

## 7. Lessons Learned — Scrum Master

Show the [Week 7 Retrospective](Week-7-Sprint-Retrospective) directly in the Wiki. It contains the sprint outcome, what went well, difficulties, ideas and actions for the next sprint. The [Sprint Retrospectives archive](Sprint-Retrospectives) keeps all weekly reports together, with a separate page for each sprint.

- Review found concurrency, confirmation, login-return and discussion edge cases; retain the regression tests added for these failures.
- Keep CI configuration, coverage attribution and production acceptance distinguishable. Verify the branch behind each reported result.
- Integrate smaller PRs earlier, keep main/develop aligned and reserve time for the production journey.
- Record estimates and the original forecast during planning. Keep later additions explicit and update workflow states when acceptance is complete.

## 8. Likely Next Sprint Goal — Product Owner

**Enable contributors to receive relevant updates for followed hotspots and open the related report or review directly.**

The likely next product increment is **E07 US27 / [#37](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/37)**. Groom its acceptance criteria and estimate it before planning. Complete E08 acceptance as carryover work. US25/US26 following and personal-list acceptance are complete. Preserve the shared E05 moderation boundary when planning forum moderation integration.

Initial E08 implementation and main/develop synchronization are already delivered, so they are not presented as new implementation goals. The next Sprint's dates, estimates and commitment will be recorded during planning.
