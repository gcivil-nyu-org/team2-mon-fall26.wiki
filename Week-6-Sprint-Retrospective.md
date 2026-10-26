# Week 6 — Sprint Retrospective

**Connect NYC · October 20–26, 2026 · Account access and hotspot review contributions**

[Week 6 Sprint Plan and Results](Week-6-Sprint-Plan) · [Week 6 Milestone](https://github.com/gcivil-nyu-org/team2-mon-fall26/milestone/2)

On October 26, the team accepted and closed the E02/E03/E04 implementation using merged, reviewed code, local functional verification and 114 passing CI tests. The nine estimated stories closed **19 points**; the two additional E04 stories remain unestimated. Production verification was deferred separately and has not been marked passed.

| WHAT WAS GOOD | WHAT WAS DIFFICULT |
| --- | --- |
| E02 account access and E03 review contributions were integrated through reviewed PRs #52 and #53. Contributors can manage their own reviews, and administrator access is restricted. | E02 merged late on October 24 and E03 on October 26, concentrating integration and verification near the end of the sprint. |
| Shared account permission checks allowed E03 to reuse the sign-in and role checks. Public discovery continues to work without an account. | Existing review data needed an upgrade check before the new uniqueness constraint. Duplicate legacy rows could otherwise cause MySQL migration failure after partial schema changes. |
| The E02/E03 build passed 92 automated tests on MySQL 8.4, including two new migration regression tests. Browser checks exercised the contribution journey locally. | Merged code, local verification and production acceptance are separate steps. An earlier October 26 demo login check returned 404; the latest check returned HTTP 200. Route availability improved, but the full authenticated journey and production revision still require acceptance checks. |
| An isolated Docker environment supported local review without changing the existing demo database. | Sprint documents and workflow states lagged behind implementation; the previous next-sprint forecast summary did not match its story table. Automated CI was added only near the end of the sprint through PR #55. |
| PR #55 added Travis CI and branch-based deployment. Its PR build passed all 92 Django tests. After E04 merged, the main build passed all 114 tests and completed the production deployment step. | PR checks skip AWS deployment, while the main deployment configuration does not wait for AWS completion. Test success and deployment-command success do not replace deployed acceptance. |
| E04 reused administrator role checks and the official-data importer. Its retirement policy preserves hotspot records, reviews and votes. The branch passed 114 MySQL tests, including 22 new E04 tests, plus local browser and reimport checks. PR #54 merged after Kavya’s approval on October 26. | E04 added two unestimated stories on October 26. PR #54 initially waited for another team member’s approval because self-review could not satisfy branch protection. Its main pipeline passed and the implementation was accepted; production verification was deferred separately. |

| IDEAS | ACTIONS FOR THE NEXT SPRINT |
| --- | --- |
| Review and integrate smaller changes earlier in the sprint. | Open PRs as each story is ready and reserve time for integration and production acceptance before the presentation. |
| Check migrations against realistic existing data, not only empty test databases. | Keep both successful-upgrade and invalid-legacy-data regression cases; back up and resolve conflicting data explicitly. |
| Make the existing regression suite part of the regular delivery process. | Maintain the Travis CI tests added in PR #55, reuse the existing test helper for narrower database grants, and verify deployed behavior after the pipeline completes. Continue using Docker for local development and verification. |
| Maintain one consistent record of sprint scope and estimates. | Record estimates during Sprint Planning, reconcile totals, and update milestone membership and story status as work is accepted. |
| Verify the same build that will be demonstrated. | Record the deployed revision and run the account-to-review journey on the production instance before the live demo. |
| Decide how removing official data affects community contributions before changing records. | Preserve E04 retirement/reimport regression coverage and complete the deferred production checks for the accepted implementation. |

The proposed next product goal is recorded in the [Sprint Plan](Week-6-Sprint-Plan#6-likely-next-sprint-goal); these retrospective actions improve how that work is delivered.
