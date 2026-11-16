# Week 9 — Sprint Retrospective

**Connect NYC · November 10–16, 2026**

[Sprint Results](Week-9-Sprint-Plan) · [Milestone](https://github.com/gcivil-nyu-org/team2-mon-fall26/milestone/5) · [Testing Guide](Testing-Guide) · [All Retrospectives](Sprint-Retrospectives)

**Outcome:** completed testing preparation and integrated the map-clustering and forum-moderation improvements into develop. The Testing Document contains 59 scenarios across all eight Epics. All 31 existing User Stories are closed in GitHub; US27–US30 closed in Week 8. Main CI passed 266 tests on November 11. The latest develop increment still requires production promotion and testing-party execution.

| WHAT WAS GOOD | WHAT WAS DIFFICULT |
| --- | --- |
| Prepared one testing document covering discovery, accounts, reviews, official data, moderation, availability, following, notifications and discussions. | A completed test guide describes expected outcomes; actual execution results still need to be collected. |
| Added map clustering so the full NYC dataset remains readable while individual hotspots stay selectable. | Thousands of records exposed a usability problem that a small demonstration dataset did not reveal. |
| Extended the existing moderation workflow to forum posts, comments and replies, keeping E05 and E08 responsibilities clear. | Moderation affects public visibility, replies, notifications and administrator decisions, so it needs checks across these functions. |
| Reconciled the closed Story records and prepared the weekly goal, retrospective and final-testing handoff. | Main and develop currently differ; the latest Travis run was canceled for insufficient credits, and Week 9's planning forecast was not recorded. |

| IDEAS | ACTIONS FOR FINAL DELIVERY |
| --- | --- |
| Use realistic data volumes during usability checks. | Test cluster expansion, selected hotspot visibility and shared-coordinate selection with the complete dataset. |
| Reuse shared services across community features. | Exercise forum reporting, held content, administrator decisions and resulting notifications together. |
| Keep test preparation, execution and release status explicit. | Run the 59 scenarios and supplemental cases; record Pass, Fail or Blocked with actual outcomes and the tested environment. |
| Reserve time and CI capacity for final verification. | Validate the latest develop revision, promote/deploy it, retest the production journey and resolve high-impact testing-party feedback. |

**Next goal:** deliver a stable, tested production version and complete the final project handoff.
