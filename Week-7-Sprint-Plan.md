# Week 7 — Sprint Plan and Results

**Connect NYC · October 27–November 2, 2026 · Content moderation, availability and hotspot following**

[Week 7 Milestone](https://github.com/gcivil-nyu-org/team2-mon-fall26/milestone/3) · [ZenHub Milestone Goal](https://app.zenhub.com/workspaces/team2-mon-fall26-6abac04191c8f10036678597/reports/milestones) · [ZenHub Sprint Burndown](https://app.zenhub.com/workspaces/team2-mon-fall26-6abac04191c8f10036678597/reports/burndown?milestoneId=Z2lkOi8vcmFwdG9yL1NwcmludC81MzIyOTUw) · [Week 7 Retrospective](Week-7-Sprint-Retrospective) · [Previous Sprint Plan](Week-6-Sprint-Plan)

## 1. Sprint Goal

Give contributors a way to flag inappropriate hotspot reviews and administrators a protected workflow to inspect reports and remove content that violates the community guidelines.

This E05 goal follows the proposal recorded at the end of Week 6. The core stories are US21 / #31 (flag content), US19 / #29 (inspect content and flags), and US20 / #30 (remove violations). E06 availability/reliability and E07 following were additional work this week; they are tracked separately from the original goal. E08 discussions and E07 notifications remain outside this increment.

## 2. Delivered Increment and Production Demonstration

| Increment | Implementation and integration | Production status on November 2 |
| --- | --- | --- |
| E05 — Content moderation | [PR #60](https://github.com/gcivil-nyu-org/team2-mon-fall26/pull/60) merged into `develop`. Includes contributor flags, administrator queues, confirmed removal and moderation logs. Review fixes protect moderation decisions from concurrent author edits and require confirmation for bulk removal. | Not promoted to `main`; production acceptance remains outstanding. |
| E06 — Availability and reliability | [PR #61](https://github.com/gcivil-nyu-org/team2-mon-fall26/pull/61) merged into `develop`. The three E06 stories are closed in the backlog. | Not promoted to `main`; production acceptance remains outstanding. |
| E07 — Follow and personal list | [PR #57](https://github.com/gcivil-nyu-org/team2-mon-fall26/pull/57) integrated US25/US26. [PR #62](https://github.com/gcivil-nyu-org/team2-mon-fall26/pull/62) promoted them to `main`, preserved E04 routes and fixed login continuation for expired sessions. | The latest controls were not observed in the November 2 production check; deployment completion and acceptance remain outstanding. |

**Production application:** [Connect NYC](http://connectnyc-production.eba-is8zkwpz.us-east-2.elasticbeanstalk.com/).

The November 2 read-only production check still showed the earlier review interface. The signed-in session did not show **My followed hotspots**, the Bryant Park profile did not show a **Follow** button, and availability reporting was not visible. A merge or a local test result does not establish that the production instance is running that revision.

### Production Demo Journey

| Step | Behavior to demonstrate once the corresponding release is verified |
| --- | --- |
| Contributor reporting | Open another user's review and submit a content flag with a reason. |
| Administrator inspection | Open the moderation area and inspect the flagged content, reason and report information. |
| Moderation decision | Show removal confirmation, cancel without changing content, then use a designated demonstration item to show a confirmed decision and its log. |
| Availability feedback | Submit Working or Unavailable and show the report time, resulting reliability information and relevant sort option. |
| Personal following | Follow a hotspot, open My followed hotspots, return to its profile and unfollow it. |

The production demonstration is ready when these journeys are verified on the released build. Integration and local checks are recorded separately as implementation evidence.

### Validation

- The reviewed E05 revision passed **184 tests on isolated MySQL 8.4**. The independent regressions for concurrent editing and bulk confirmation passed after the teammate's fixes.
- The E07 production candidate passed **126 tests on isolated MySQL 8.4**, including existing E04 behavior and follow/unfollow login-return-retry regressions. Django system and migration consistency checks passed.
- The E06 author reported **204 tests on SQLite**. This is separate from the independently run MySQL results and does not verify a production deployment.
- PR #63 remains open; its CI work is not counted as completed delivery. Current deployment and CI results must be assessed for the actual release revision.

Each test result applies to the revision and environment identified above.

## 3. Sprint Forecast

**Original Sprint Planning forecast: not recorded in the available sprint records.**

The October 27–November 2 ZenHub sprint existed without story membership when the presentation records were reconciled. The Week 6 next-sprint proposal identified E05, but stated that final scope and estimates would be confirmed during Sprint Planning. A historical forecast cannot be reconstructed by treating work completed later as the original commitment.

The current backlog provides the following story-level record:

| Scope | Story | Recorded points | Current issue state |
| --- | --- | ---: | --- |
| E05 core goal | [US19 / #29 — Inspect content and flags](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/29) | Unestimated | Open |
| E05 core goal | [US20 / #30 — Remove violations](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/30) | Unestimated | Open |
| E05 core goal | [US21 / #31 — Flag inappropriate content](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/31) | Unestimated | Open |
| E06 additional work | [US22 / #32 — Report Working/Unavailable](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/32) | 3 | Closed |
| E06 additional work | [US23 / #33 — Reliability and report recency](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/33) | 5 | Closed |
| E06 additional work | [US24 / #34 — Sort by rating/reliability](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/34) | 3 | Closed |
| E07 additional work | [US25 / #35 — Follow/unfollow](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/35) | Unestimated | Open |
| E07 additional work | [US26 / #36 — My followed hotspots](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/36) | Unestimated | Open |

The three recorded E06 estimates total **11 points**; the five E05/E07 stories are unestimated. The eight stories are assigned to both the October 27–November 2 ZenHub sprint and the Week 7 milestone. The five open E05/E07 stories are in Review/QA; the three E06 stories retain their existing Closed state and estimates. This scope was reconciled from the week’s commits and PRs on November 2, not captured as an original planning baseline.

## 4. Points Closed and Sprint Outcome

| Measure | Verified record |
| --- | --- |
| Original planning forecast | Not recorded |
| Closed estimated points | **11 points**, from E06 #32, #33 and #34 |
| Closed stories | **3** |
| Open stories in this increment | **5**, covering E05 #29–#31 and E07 #35–#36 |
| Total implemented stories tracked | **8** |
| Goal outcome | E05 implementation is integrated, but production delivery and acceptance are not complete. |

**The Sprint Goal is not yet fully achieved as a production-delivery goal.** The team made substantial implementation progress, but the core E05 flow still needs a verified production release. Closed issue points describe backlog workflow; they do not by themselves prove deployed acceptance. A forecast completion percentage is not available without the original planning forecast. A report showing all 11 estimated points closed excludes the five unestimated open stories; it does not mean the whole increment is complete.

The [Definition of Done](Week-4-Sprint-Plan#5-definition-of-done) requires acceptance criteria, end-to-end behavior, relevant tests, reviewed/integrated code, configured CI checks and an accurately represented demonstration build. Existing Week 6 acceptance remains unchanged; this assessment concerns the new Week 7 increment.

## 5. Lessons Learned

The [Week 7 Retrospective](Week-7-Sprint-Retrospective) records the outcomes and improvements. Code review caught concurrency, confirmation and login-continuation defects before the associated release. The main delivery lessons are to synchronize branches earlier, verify the production revision, and record sprint scope and estimates during planning rather than at presentation time.

## 6. Likely Next Sprint Goal

**Proposed goal:** Complete production delivery and acceptance of the integrated community features, so contributors can report content and availability, administrators can moderate safely, and users can reliably manage followed hotspots.

Priorities are to promote the integrated E05/E06 increment, verify its CI/deployment and production journey, synchronize the E07 login fix back into `develop`, and reconcile story closure against acceptance. Keep the existing public discovery, account, review and E04 retirement behavior working.

After this delivery gap is closed, E07 notifications (US27 / #37) and the first E08 discussion story are candidates for planning. They are not commitments for the next sprint until scope, acceptance criteria and estimates are agreed.
