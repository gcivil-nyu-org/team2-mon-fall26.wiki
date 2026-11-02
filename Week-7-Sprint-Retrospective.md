# Week 7 — Sprint Retrospective

**Connect NYC · October 27–November 2, 2026 · Content moderation, availability and hotspot following**

[Week 7 Sprint Plan and Results](Week-7-Sprint-Plan) · [Week 7 Milestone](https://github.com/gcivil-nyu-org/team2-mon-fall26/milestone/3)

**Outcome:** E05 and E06 are integrated into `develop`; E07 US25/US26 reached `main`. The new production journeys have not completed acceptance. The current backlog has **3 closed E06 stories totaling 11 points** and **5 open E05/E07 stories**. The original Sprint Planning forecast was not recorded in the available records, so no forecast completion percentage is claimed.

| WHAT WAS GOOD | WHAT WAS DIFFICULT |
| --- | --- |
| The team integrated moderation, availability/reliability and following work through PRs #57, #60 and #61, then promoted E07 through #62. | Implementation, branch integration and production availability did not advance together. The November 2 production check did not show the newest follow or availability controls. |
| E05 review caught author edits overwriting moderation decisions and bulk removal bypassing confirmation. The teammate fixed both and added regression coverage. | Concurrent operations require explicit protection; a form that saves normally can unintentionally undo a moderator's decision or recreate removed content. |
| E07 release review preserved E04 routes while resolving the merge conflict and fixed the expired-session follow/unfollow login return. | Branch differences created a routing conflict. Login redirected to a POST-only endpoint and produced HTTP 405 until the continuation was corrected. |
| The reviewed E05 revision passed 184 MySQL tests; the E07 production candidate passed 126 MySQL tests. | Passing local tests did not establish deployment completion. The E06 author's SQLite results and independently run MySQL results cover different revisions and must remain distinguishable. |
| Existing stories provided clear product scope for the weekly delivery record. | The ZenHub sprint existed without story membership, and a contemporaneous planning forecast was not recorded. Late reconciliation cannot recover that missing baseline. |

| IDEAS | ACTIONS FOR THE NEXT SPRINT |
| --- | --- |
| Keep integration and production releases aligned. | Promote integrated E05/E06 work, synchronize the E07 login fix into `develop`, and record the revision running in production. |
| Test the complete user journey after deployment. | Verify contributor reporting, administrator decisions, availability updates and follow/unfollow on the production build before claiming acceptance. |
| Preserve regression tests for failures found during review. | Retain concurrent-edit, bulk-confirmation and login-return tests alongside the existing discovery, review and E04 checks. |
| Record scope and estimates when planning occurs. | Assign stories to the sprint and milestone during Sprint Planning, preserve the initial forecast, and identify additions separately. |
| Make the Definition of Done visible in workflow decisions. | Close stories using their acceptance criteria and deployed evidence; keep implementation, issue closure and production acceptance distinct. |
| Reduce late release surprises. | Integrate smaller PRs earlier and reserve time for configured CI, migration checks and production verification. |

The proposed next product goal is in the [Sprint Plan](Week-7-Sprint-Plan#6-likely-next-sprint-goal). Notifications and discussions remain planning candidates after the delivery gap is closed.
