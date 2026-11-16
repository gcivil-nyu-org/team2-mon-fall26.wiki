# Week 9 — Testing Party Preparation and Sprint Demo

**Connect NYC · November 10–16, 2026**

[Testing Document — Google Docs](https://docs.google.com/document/d/1RbQKHzmnVlltGw1ojPHgFF4fweVBL6OCjVZ9zQqBzek/edit?usp=sharing) · [Testing Guide and Scope](Testing-Guide) · [Sprint Goal in ZenHub](https://app.zenhub.com/workspaces/team2-mon-fall26-6abac04191c8f10036678597/issues/gh/gcivil-nyu-org/team2-mon-fall26/84) · [Retrospective](Week-9-Sprint-Retrospective)

**Format:** 12-minute presentation and 3-minute Q&A. The Product Owner presents the product and testing instructions. The Scrum Master assists and presents the sprint metrics and retrospective.

**Outcome:** the current Google document lists seven test accounts and 57 scenarios across all eight Epics. Clustering and forum moderation are in main. Main build #77 passes 294 tests, the main coverage badge reports 98%, and production displays numbered map clusters. The testing party focuses on executing scenarios and recording feedback.

## Presentation order

| Step | Presenter | Content | Page to show |
| --- | --- | --- | --- |
| 1 | Product Owner | Green default-branch CI badge | [GitHub main README](https://github.com/gcivil-nyu-org/team2-mon-fall26/tree/main#readme) |
| 2 | Product Owner | Main coverage badge; minimum 85% | [Coveralls — main](https://coveralls.io/github/gcivil-nyu-org/team2-mon-fall26?branch=main) |
| 3 | Product Owner | Production release and main build history | [Main build #77](https://app.travis-ci.com/github/gcivil-nyu-org/team2-mon-fall26/builds/279201816), [Travis history](https://app.travis-ci.com/github/gcivil-nyu-org/team2-mon-fall26/builds), [production](http://connectnyc-production.eba-is8zkwpz.us-east-2.elasticbeanstalk.com/) |
| 4 | Product Owner | How the sprint moves the project forward | Section 4 below |
| 5 | Product Owner | Sprint Goal in ZenHub | [Week 9 goal card](https://app.zenhub.com/workspaces/team2-mon-fall26-6abac04191c8f10036678597/issues/gh/gcivil-nyu-org/team2-mon-fall26/84) |
| 6 | Product Owner | Live production demonstration | [Production application](http://connectnyc-production.eba-is8zkwpz.us-east-2.elasticbeanstalk.com/) |
| 7 | Product Owner | Connect the demonstration to the Sprint Goal | Section 7 below |
| 8 | Product Owner | Testing-party focus: what to test and what not to test | [Google Testing Document](https://docs.google.com/document/d/1RbQKHzmnVlltGw1ojPHgFF4fweVBL6OCjVZ9zQqBzek/edit?usp=sharing), [Wiki Testing Guide](Testing-Guide) |
| 9 | Scrum Master | Sprint Forecast | [Nov 10–16 Sprint](https://app.zenhub.com/workspaces/team2-mon-fall26-6abac04191c8f10036678597/reports/burndown?milestoneId=Z2lkOi8vcmFwdG9yL1NwcmludC81MzIyOTUy) |
| 10 | Scrum Master | Points Actually Closed and completed functions | The same Sprint, then section 10 below |
| 11 | Scrum Master | Team Velocity report | [ZenHub Team Velocity](https://app.zenhub.com/workspaces/team2-mon-fall26-6abac04191c8f10036678597/reports/velocity) |
| 12 | Scrum Master | Lessons Learned | [Week 9 Retrospective](Week-9-Sprint-Retrospective) |
| 13 | Product Owner | Likely next Sprint Goal | Section 13 below |

## 1. Green CI Badge — Product Owner

[![Travis main](https://app.travis-ci.com/gcivil-nyu-org/team2-mon-fall26.svg?branch=main)](https://app.travis-ci.com/github/gcivil-nyu-org/team2-mon-fall26/builds/279201816)

The repository's default branch is **main**. Its badge is passing, and verified main build #77 passed all **294 automated tests**. Open the main README and its build link.

## 2. Main Coverage — Product Owner

[![Coveralls main](https://coveralls.io/repos/github/gcivil-nyu-org/team2-mon-fall26/badge.svg?branch=main)](https://coveralls.io/github/gcivil-nyu-org/team2-mon-fall26?branch=main)

The **main** coverage badge reports **98%**, above the course requirement of **85%**. This uses the project's configured `--source=.` scope, including tests and migrations. Automated coverage and manual scenario results measure different things.

## 3. Production Release and Main Build History — Product Owner

| Release reference | Evidence |
| --- | --- |
| Main revision | [`66c8c12`](https://github.com/gcivil-nyu-org/team2-mon-fall26/commit/66c8c12465eae4a56c078333cb1d6272350d5e97), containing the week's feature integration and CI repair. |
| Passing main build | [#77 / 279201816](https://app.travis-ci.com/github/gcivil-nyu-org/team2-mon-fall26/builds/279201816), November 16: 294 tests, 98% coverage, deployment stage run, final exit code 0. |
| Production instance | [Connect NYC production](http://connectnyc-production.eba-is8zkwpz.us-east-2.elasticbeanstalk.com/); the map renders numbered clusters across the 3,319-record dataset. |
| Release changes | [#82 — clustering](https://github.com/gcivil-nyu-org/team2-mon-fall26/pull/82) and [#83 — forum moderation](https://github.com/gcivil-nyu-org/team2-mon-fall26/pull/83), promoted by [#85](https://github.com/gcivil-nyu-org/team2-mon-fall26/pull/85); CI repair [#86](https://github.com/gcivil-nyu-org/team2-mon-fall26/pull/86). |

Show the passing main build and its deployment stage alongside production. The earlier #71/#72 asset-test failure was repaired in #86; both repair-PR checks and the subsequent main build passed.

## 4. How This Sprint Moves the Project Forward — Product Owner

- **Testing preparation:** the Google document gives classmates the application URL, repository URL, seven test accounts, and 57 scenarios with expected outcomes.
- **Discovery at city scale:** clustering makes the full NYC map easier to explore while preserving search, filters and individual hotspot selection.
- **Consistent moderation:** E05's workflow now covers discussion posts, comments and replies; E08 continues to own discussions.
- **Release validation:** the production static-file test was repaired and main CI passes, providing an automated baseline for manual testing.

## 5. Sprint Goal — Product Owner

**Prepare Connect NYC for the testing party and final delivery by documenting the full user journey, improving map readability with the complete NYC dataset, and extending shared moderation to discussion content.**

Show [Sprint Goal #84 in ZenHub](https://app.zenhub.com/workspaces/team2-mon-fall26-6abac04191c8f10036678597/issues/gh/gcivil-nyu-org/team2-mon-fall26/84). The same goal is recorded in the [Week 9 milestone](https://github.com/gcivil-nyu-org/team2-mon-fall26/milestone/5).

Testing-party readiness includes seven usable production accounts: one for the professor, one for the TA, and five for classmates. Credentials are in the Google document. Verify production sign-in for each account before use and record the result.

## 6. Production Live Demonstration — Product Owner

Use the [production application](http://connectnyc-production.eba-is8zkwpz.us-east-2.elasticbeanstalk.com/) and designated test content.

| Journey | Live actions | Expected behavior |
| --- | --- | --- |
| Discovery and clustering | Expand a numbered cluster, select a hotspot, search/filter, and open a profile. | Less marker overlap; consistent selection, filters and hotspot details. |
| Accounts and contributions | Sign in, submit/edit a review, mark another user's review helpful, and report availability. | Validation, ownership and visible feedback work; ratings remain separate from availability. |
| Following and notifications | Follow a hotspot; generate an eligible event with a second test account; open Inbox and its notification. | The correct user receives an update and reaches the related content. |
| Discussions and moderation | Create a topic/comment, flag designated content, and show the decision using an authorized administrator session. | Shared moderation controls visibility and records decisions. |

### Map Clustering — E01 / US01

**All plotted locations on the main map participate in clustering.** With 3,319 hotspot records, this makes dense areas easier to browse and select.

- Nearby markers appear as numbered clusters at citywide zoom levels.
- Clicking a cluster or zooming in expands it into smaller groups and individual pins; zooming out groups nearby markers again.
- Search and filters control displayed results; clustering applies to those matching locations.
- Choosing a hotspot reveals its marker and opens its popup.
- Shared-coordinate popups retain separate hotspot choices; the profile retains its single-location map.

## 7. Demonstration Results and the Sprint Goal — Product Owner

The clustered map demonstrates the goal of making the complete dataset usable. Shared forum moderation demonstrates consistent handling of community content. The testing document turns these features into repeatable tasks, including successful actions, invalid input, permissions and empty states.

Development integration, the testing document and automated checks are complete. Account-readiness verification and manual execution supply the remaining readiness checks and feedback for final delivery.

## 8. Testing-Party Focus — Product Owner

Open the [Google Testing Document](https://docs.google.com/document/d/1RbQKHzmnVlltGw1ojPHgFF4fweVBL6OCjVZ9zQqBzek/edit?usp=sharing) and [Wiki Testing Guide](Testing-Guide). The online document has **57 scenarios**; the Wiki adds six clustering/forum-moderation cases.

**What to test:** discovery and clustering; account validation and sign-in; review creation/editing/deletion and helpful votes; availability and reliability; following and notifications; discussion topics/replies/votes; administrator data maintenance and moderation using authorized accounts and designated records. Include invalid input, ownership restrictions, duplicates, empty states and navigation between related features.

**What not to test:** physical Wi-Fi speed or connectivity; completeness or real-time accuracy of third-party source data; unimplemented seating/accessibility tags, scheduled synchronization, and email/SMS/push notification channels. Load testing and automated security scanning are outside this classroom functional session.

Use your own test contributions. Administrator import, editing, retirement and removal scenarios use team-designated test records. Record steps, expected versus actual outcomes, and the affected page for defects. One team member shares the Google document link with the class; this Wiki supplies supplemental scope and release information.

## 9. Sprint Forecast — Scrum Master

**Week 9 focused on preparing Connect NYC for the testing party through map usability improvements, shared moderation, release integration and testing preparation.**

- **Map clustering — E01 / US01:** applied clustering to all plotted main-map locations in the 3,319-record dataset. Nearby hotspots appear as numbered groups, reducing marker overlap while preserving search, filters and individual hotspot selection. Delivered through [PR #82](https://github.com/gcivil-nyu-org/team2-mon-fall26/pull/82) and promoted to main in [PR #85](https://github.com/gcivil-nyu-org/team2-mon-fall26/pull/85).
- **Shared forum moderation — E05 / US19–US21:** extended the existing workflow to discussion posts, comments and replies through [PR #83](https://github.com/gcivil-nyu-org/team2-mon-fall26/pull/83).
- **Release stability:** integrated the improvements into main and repaired the production static-asset test through [PR #86](https://github.com/gcivil-nyu-org/team2-mon-fall26/pull/86).
- **Testing preparation:** completed the Google testing document with 57 scenarios across all eight Epics and added Wiki guidance for clustering and forum moderation.

**Forecast record:** these improvement, release and testing items were tracked without a numerical story-point forecast recorded during planning. The [Nov 10–16 Sprint](https://app.zenhub.com/workspaces/team2-mon-fall26-6abac04191c8f10036678597/reports/burndown?milestoneId=Z2lkOi8vcmFwdG9yL1NwcmludC81MzIyOTUy) contains unestimated PR/checklist items, so it has no point burndown. The delivered scope above is reported separately from planning estimates.

## 10. Points Actually Closed — Scrum Master

**This week delivered full-map clustering, expanded forum moderation, main release integration, a CI repair and the testing-party document.** Across the project, all 31 existing User Stories are closed.

| Story / scope | Completed this week | Delivery reference |
| --- | --- | --- |
| US01 / #8 | Clustering across all plotted main-map locations, filtered clusters and selected-hotspot reveal. | [#82](https://github.com/gcivil-nyu-org/team2-mon-fall26/pull/82), promoted to main by [#85](https://github.com/gcivil-nyu-org/team2-mon-fall26/pull/85). |
| US19–US21 / #29–#31 | Shared moderation extended to forum posts, comments and replies. | [#83](https://github.com/gcivil-nyu-org/team2-mon-fall26/pull/83), promoted to main by #85. |
| Release integration and CI | Main promotion and repair of the manifest-hashed static-asset test. | [#85](https://github.com/gcivil-nyu-org/team2-mon-fall26/pull/85), [#86](https://github.com/gcivil-nyu-org/team2-mon-fall26/pull/86); main build #77 passes 294 tests with 98% coverage. |
| Testing-party preparation | Google document with 57 scenarios across all eight Epics, plus Wiki guidance for testing scope and the new improvements. | [Testing document](https://docs.google.com/document/d/1RbQKHzmnVlltGw1ojPHgFF4fweVBL6OCjVZ9zQqBzek/edit?usp=sharing), [Testing Guide](Testing-Guide). Scenario preparation is complete; manual execution and account verification are tracked separately. |

**Story-point accounting:** 0 newly estimated Story points were recorded this week because these deliveries were tracked as unestimated enhancements and release/testing work. Earlier Story estimates are not counted again. US27–US30 closed on November 9 and remain part of Week 8's results.

## 11. Team Velocity — Scrum Master

Show [ZenHub → Reports → Team Velocity](https://app.zenhub.com/workspaces/team2-mon-fall26-6abac04191c8f10036678597/reports/velocity), followed by the delivery summary below.

**Report scope:** the five consecutive weekly implementation sprints from October 13 to November 16, with **Closed** as the completed pipeline. Display Sprint columns without the duplicate Milestone columns. The earlier two-week analysis cycle and future empty sprints are outside this implementation comparison; Weeks 8 and 9 remain visible.

**Read the chart correctly:** ZenHub's current Velocity view includes **assumed estimates** for unestimated items. In this workspace, those items contribute one default unit each. These display values are not estimates recorded during Sprint Planning. The Sprint Burndown still identifies the items as **Not estimated**.

| Sprint | Recorded estimated points closed | ZenHub displayed closed value | Completed delivery |
| --- | ---: | ---: | --- |
| Week 6 | 19 | 21, including two assumed units | All 11 Stories closed: account access, review contributions and official-data administration. |
| Week 7 | 11 | 16, including five assumed units | All eight milestone Stories closed: moderation, availability/reliability, sorting and hotspot following. |
| Week 8 | 0 recorded | 4 assumed units | All four Stories closed: US27 notifications and US28–US30 discussion topics, replies and helpful votes. |
| Week 9 | 0 recorded | See the live report; tracked unestimated PRs use assumed units. | Map clustering, forum moderation, release integration, the CI repair and testing-party preparation. |

**Delivery position:** all **31 existing User Stories are closed**. This week's five merged PRs are **#80, #82, #83, #85 and #86**; they are integration and improvement records, not five new User Stories. Main build #77 passes **294 tests**, the main coverage badge reports **98%**, and the online testing document contains **57 scenarios**. Account verification, recorded manual execution and testing-party feedback remain follow-up work in #84.

The point-based chart and the delivery summary together show the transition from core feature implementation to refinement, testing and release preparation. Preserve the original forecast records and capture estimates for future work during planning.

## 12. Lessons Learned — Scrum Master

Show the [Week 9 Retrospective](Week-9-Sprint-Retrospective), retained in the [retrospective archive](Sprint-Retrospectives).

- Realistic data volumes exposed map overlap and motivated clustering.
- Shared moderation needs checks across visibility, replies, notifications and administrator decisions.
- Production static-file settings exposed the hashed-filename mismatch in the test.
- Test preparation, account readiness and recorded execution are separate deliverables. Capture estimates during planning so velocity is meaningful.

## 13. Likely Next Sprint Goal — Product Owner

**Use testing-party feedback to fix and retest the highest-impact defects, complete production acceptance, and prepare a stable final handoff.**

Execute the scenarios and supplemental cases, record actual outcomes, prioritize defects by user impact, verify fixes on production, and finish project documentation. Synchronize the main CI repair back to develop as release maintenance.
