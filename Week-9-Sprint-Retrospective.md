# Week 9 — Sprint Retrospective

**Connect NYC · November 10–16, 2026**

[Sprint Results](Week-9-Sprint-Plan) · [Milestone](https://github.com/gcivil-nyu-org/team2-mon-fall26/milestone/5) · [Testing Guide](Testing-Guide) · [All Retrospectives](Sprint-Retrospectives)

**Outcome:** completed testing preparation, added clustering across the main map, and extended shared moderation to forum content. PR #85 promoted the improvements to main; PR #86 repaired the static-asset test. Main build #77 passes 294 tests with 98% reported coverage, and production now loads clustering. The Testing Document contains 59 scenarios across all eight Epics. All 31 existing User Stories are closed; recorded manual execution and testing-party feedback remain the final follow-up work.

| WHAT WAS GOOD | WHAT WAS DIFFICULT |
| --- | --- |
| Prepared one testing document covering discovery, accounts, reviews, official data, moderation, availability, following, notifications and discussions. | A completed test guide describes expected outcomes; actual execution results still need to be collected. |
| Applied clustering to all plotted main-map locations: numbered groups expand on zoom, filtered results stay grouped, and users can reveal individual hotspots. | The full 3,319-record dataset exposed marker overlap that a small demonstration dataset did not reveal. |
| Extended the existing moderation workflow to forum posts, comments and replies, keeping E05 and E08 responsibilities clear. | Moderation affects public visibility, replies, notifications and administrator decisions, so it needs checks across these functions. |
| Fixed the static-asset regression and restored passing main CI while preserving script-order checks. | A test expected development filenames, but production asset collection adds hashes; matching CI settings matters. |
| Reconciled closed Story records and prepared the weekly goal, retrospective and final-testing handoff. | Week 9's original point forecast was not recorded; earlier credit limits also affected CI availability. |

| IDEAS | ACTIONS FOR FINAL DELIVERY |
| --- | --- |
| Use realistic data volumes during usability checks. | Test cluster expansion, selected hotspot visibility and shared-coordinate selection with the complete dataset. |
| Reuse shared services across community features. | Exercise forum reporting, held content, administrator decisions and resulting notifications together. |
| Keep test preparation, execution and release status explicit. | Run the 59 scenarios and supplemental cases; record Pass, Fail or Blocked with actual outcomes and the tested environment. |
| Test with production configuration and reserve CI capacity for verification. | Complete interactive production acceptance, synchronize the repair to develop, and resolve high-impact testing-party feedback. |

**Next goal:** deliver a stable, tested production version and complete the final project handoff.
