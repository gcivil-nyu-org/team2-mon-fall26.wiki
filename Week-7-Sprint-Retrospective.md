# Week 7 — Sprint Retrospective

**Connect NYC · October 27–November 2, 2026**

[Sprint Plan and Results](Week-7-Sprint-Plan) · [Milestone](https://github.com/gcivil-nyu-org/team2-mon-fall26/milestone/3) · [Cumulative Sprint Retrospectives — Week 7 tab](https://docs.google.com/spreadsheets/d/1420b1DwvdfyisvdteebHwq0M5TEYmajqVbHRS9CEH_Q/edit#gid=2040261828)

**Outcome:** moderation, availability/reliability, following and discussions are merged into main. Main and develop have identical file contents after PR #71. The main CI build passed **223 tests**, and the new production interfaces are visible. The eight-story milestone records **6 closed Stories, 2 in Review/QA and 11 closed points**. Full production write/decision acceptance is still to be completed for this increment. The original Sprint Planning forecast was not recorded. E08 is additional delivered implementation outside the eight-story milestone.

| WHAT WAS GOOD | WHAT WAS DIFFICULT |
| --- | --- |
| Integrated E05 moderation, E06 availability/reliability, E07 following and E08 discussions into main while retaining public discovery and account access. | Several changes reached different branches before they were brought together, concentrating integration near the end of the sprint. |
| Review found concurrent-edit and bulk-confirmation defects, expired-session login returns and discussion edge cases. Fixes added regression coverage. | A successful individual form submission did not cover concurrent changes, session expiry or deeply nested discussions. |
| Travis now runs formatting, linting and MySQL tests with coverage reporting. Main build 279108564 passed all 223 tests. | Coveralls' main badge still reports unknown. The working 98% coverage badge belongs to develop and must be labeled correctly. |
| Synchronized main and develop through PRs #66, #67 and #71. Production pages now show following, availability, moderation and discussions. | Passing CI and visible controls do not complete the production write/decision journey. The discussion forum still needs suitable demonstration content. |
| Reconciled the eight-story milestone: six closed Stories and 11 recorded closed points. | The original planning forecast is missing and five milestone Stories have no estimates. Point completion alone hides unestimated open work. |

| IDEAS | ACTIONS FOR THE NEXT SPRINT |
| --- | --- |
| Integrate small changes earlier and reserve time for acceptance. | Review PRs as Stories become ready, keep branches aligned and complete production journeys before the demonstration. |
| Test transitions and interactions, not only successful submissions. | Retain concurrency, confirmation, session-expiry, vote-counting and nested-discussion regressions. |
| Treat CI, coverage and deployed acceptance as separate checks. | Verify the reported branch and deployed build; resolve main coverage attribution and exercise the production contribution/moderation flows. |
| Record scope and points when planning occurs. | Estimate selected Stories, preserve the initial forecast and label additions separately. Close remaining Stories after acceptance. |
| Build on the delivered following and discussion features. | Groom E07 US27 notifications, complete E07/E08 acceptance and plan shared E05 forum moderation where required by the Stories. |

The likely next product goal is recorded in [Sprint Plan section 8](Week-7-Sprint-Plan#8-likely-next-sprint-goal--product-owner).
