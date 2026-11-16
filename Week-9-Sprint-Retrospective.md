# Week 9 — Sprint Retrospective

**Connect NYC · November 10–16, 2026**

[Sprint Results](Week-9-Sprint-Plan) · [Milestone](https://github.com/gcivil-nyu-org/team2-mon-fall26/milestone/5) · [Google Testing Document](https://docs.google.com/document/d/1RbQKHzmnVlltGw1ojPHgFF4fweVBL6OCjVZ9zQqBzek/edit?usp=sharing) · [Testing Guide](Testing-Guide) · [All Retrospectives](Sprint-Retrospectives)

**Outcome:** completed the testing document, added clustering across the main map, and extended shared moderation to forum content. PR #85 promoted the improvements to main; PR #86 repaired the static-asset test. Main build #77 passes 294 tests, the main coverage badge reports 98%, and production displays clustering. The current Google document lists seven accounts and 57 scenarios across all eight Epics. All 31 existing User Stories are closed; account-readiness verification, recorded manual execution and testing-party feedback remain final follow-up work.

| WHAT WAS GOOD | WHAT WAS DIFFICULT |
| --- | --- |
| Prepared a Google testing document with application/repository links, seven test-account entries and scenarios across the complete user journey. | Account entries and expected outcomes require separate production sign-in checks and actual execution records. |
| Applied clustering to all plotted main-map locations: numbered groups expand on zoom, filtered results stay grouped, and users can reveal individual hotspots. | The full 3,319-record dataset exposed marker overlap that a small demonstration dataset did not reveal. |
| Extended the existing moderation workflow to forum posts, comments and replies, keeping E05 and E08 responsibilities clear. | Moderation affects public visibility, replies, notifications and administrator decisions, so it needs checks across these functions. |
| Fixed the static-asset regression and restored passing main CI while preserving script-order checks. | A test expected development filenames, but production asset collection adds hashes; matching CI settings matters. |
| Reconciled closed Story records and prepared the weekly goal, retrospective and final-testing handoff. | Week 9's original point forecast was not recorded; earlier credit limits also affected CI availability. |

| IDEAS | ACTIONS FOR FINAL DELIVERY |
| --- | --- |
| Use realistic data volumes during usability checks. | Test cluster expansion, selected hotspot visibility and shared-coordinate selection with the complete dataset. |
| Reuse shared services across community features. | Exercise forum reporting, held content, administrator decisions and resulting notifications together. |
| Keep test preparation, account readiness, execution and release status explicit. | Verify all seven accounts, then run the 57 online scenarios and six supplemental cases; record actual outcomes and the tested environment. |
| State testing boundaries and record estimates during planning. | Share what to test and what not to test; explain velocity using recorded estimates without adding retrospective points. |
| Test with production configuration and reserve CI capacity for verification. | Complete interactive production acceptance, synchronize the repair to develop, and resolve high-impact testing-party feedback. |

**Next goal:** deliver a stable, tested production version and complete the final project handoff.
