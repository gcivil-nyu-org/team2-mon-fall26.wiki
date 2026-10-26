# Week 6 — Sprint Plan and Results

**Connect NYC · October 20–26, 2026 · E02 account access and E03 hotspot reviews**

[Week 6 Milestone](https://github.com/gcivil-nyu-org/team2-mon-fall26/milestone/2) · [ZenHub Sprint Burndown](https://app.zenhub.com/workspaces/team2-mon-fall26-6abac04191c8f10036678597/reports/burndown?milestoneId=Z2lkOi8vcmFwdG9yL1NwcmludC81MzIyOTQ5) · [Week 6 Retrospective](Week-6-Sprint-Retrospective) · [Previous Sprint Plan](Week-5-Sprint-Plan)

## 1. Sprint Goal

Enable visitors to become contributors: users can sign up, log in and log out, then rate a hotspot, write a review, edit or delete their own contribution, and mark other reviews as helpful. Public hotspot discovery remains available without signing in, and administrator access is restricted to authorized accounts.

The sprint covers E02 (US06–US10) and the E03 contribution stories (US11, US13–US15). Existing average-rating behavior (US12) is integrated and regression-tested; it is not counted again as new sprint work. E01 discovery, the October 19 closeout work, discussions, moderation, availability reports and following hotspots are outside this sprint's new implementation scope.

On October 26, two E04 official-data management stories were added as separate, unestimated implementation work assigned to Boqing (`jay-den-21`). This addition does not change the original E02/E03 Sprint Goal or its 19-point forecast; see the [E04 scope and data-retention policy](E04-Official-Data-Management).

## 2. Delivered Increment and Production Verification

- [PR #52 — E02 implementation](https://github.com/gcivil-nyu-org/team2-mon-fall26/pull/52) merged on October 24: account registration, login/logout, sign-in and return, contributor access checks, administrator roles and the protected administrator area.
- [PR #53 — E03 implementation](https://github.com/gcivil-nyu-org/team2-mon-fall26/pull/53) merged on October 26: ratings and optional written reviews, editing/deleting owned contributions, helpful-review upvotes, database constraints and migration checks. Merge commit: [`1be9329`](https://github.com/gcivil-nyu-org/team2-mon-fall26/commit/1be932911dde4d068bbb668d1f0fe97d63d8fbc3).
- Review added a preflight check that detects legacy duplicate reviews before MySQL schema changes. It preserves existing content and requires an explicit data decision instead of deleting duplicates automatically.
- All **92 automated tests passed on isolated MySQL 8.4**. Django system checks and migration consistency checks also passed. Local browser checks covered registration and return, validation with preserved input, review creation/editing, updated averages, helpful-vote add/remove, and deletion confirmation/cancellation. Actual deletion and ownership enforcement are covered by automated tests.

### CI and Deployment Automation — October 26

[PR #55 — Travis CI and branch-based deployment](https://github.com/gcivil-nyu-org/team2-mon-fall26/pull/55), contributed by Xiao Qi Lee (`xiaoqilee`), was reviewed, approved and merged into `main` at [`730d427`](https://github.com/gcivil-nyu-org/team2-mon-fall26/commit/730d4273d7e6e48ac5d4288e3b4ad7b6b97dc006). [Travis PR build 279060202](https://app.travis-ci.com/github/gcivil-nyu-org/team2-mon-fall26/builds/279060202) built the Docker application and passed all **92 Django tests**. The review found no blocking issues; reusing the existing test helper to restrict database grants is a follow-up improvement.

The configuration targets `connectnyc-integration` from `develop` and `connectnyc-production` from `main`. Pull-request builds skip deployment, so the passing PR check establishes build/test success only. After the subsequent E04 merge, [Travis main build 279062478](https://app.travis-ci.com/github/gcivil-nyu-org/team2-mon-fall26/builds/279062478) passed for revision `6510446`: all **114 tests** passed, and the production deployment step exited successfully. The integration provider was correctly skipped on `main`. Because the configuration does not wait for AWS deployment completion, remote application health and acceptance remain separate checks. The merge and CI result are evidence for the October 26 implementation acceptance recorded below; they do not establish production acceptance or add story points.

[PR #56](https://github.com/gcivil-nyu-org/team2-mon-fall26/pull/56) synchronized the pre-E04 `main` into `develop`, merged by `xiaoqilee` on October 26 at [`f36759b`](https://github.com/gcivil-nyu-org/team2-mon-fall26/commit/f36759be28040ada510efd34268c0f6139ee8ea2). [Travis develop build 279062394](https://app.travis-ci.com/github/gcivil-nyu-org/team2-mon-fall26/builds/279062394) passed; the integration deployment result has not been verified from its log. That synchronization occurred before PR #54 merged and does not establish that E04 is on `develop`.

**Integration demo:** [Connect NYC](http://connectnyc-integration.eba-is8zkwpz.us-east-2.elasticbeanstalk.com/)

**Deployed verification:** The latest October 26 read-only check of the integration demo returned **HTTP 200** for `/accounts/login/`, resolving the earlier missing-route result. This confirms that the login page is available; it does not verify the authenticated account-to-review journey. The production revision, environment health and authenticated production journeys remain unconfirmed. The team accepted the implementation using local and CI evidence and deferred these production checks separately; the course requirement to demonstrate the running production application still applies.

The production demonstration follows the same user journey:

| Step | Behavior to demonstrate |
| --- | --- |
| Public discovery | Open a hotspot while signed out; existing information and reviews remain readable. |
| Account access | Choose to contribute, sign up or log in, and return to the hotspot. |
| Create a review | Submit a 1–5 star rating with optional text; the contribution and updated average appear on the profile. |
| Manage own content | Edit the user's own rating/review, then show deletion confirmation and the resulting updated profile. |
| Helpful feedback | Upvote another user's review and remove the upvote; helpful votes do not change the star average. |
| Access control | Show logout and sign-in requirements. Demonstrate the protected administrator area using an administrator account. |

### Additional E04 Work — October 26

| Story | Scope | Owner | Estimate | Delivery status |
| --- | --- | --- | --- | --- |
| [US16 / #26](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/26) | Administrator CSV upload and listing of official hotspot records. | Boqing Xin (`jay-den-21`) | Unestimated | Closed — implementation accepted on October 26 using merged code, local checks and CI; production verification deferred separately. |
| [US17 / #27](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/27) | Administrator editing and confirmed, non-destructive retirement. | Boqing Xin (`jay-den-21`) | Unestimated | Closed — implementation accepted on October 26 using merged code, local checks and CI; production verification deferred separately. |

The [E04 policy](E04-Official-Data-Management) retains reviews and votes when a hotspot is retired, hides retired records from public routes, and prevents later imports from silently restoring them. US18 / #28 was already closed with E01 and is not additional work in this increment. [PR #54](https://github.com/gcivil-nyu-org/team2-mon-fall26/pull/54) implements both stories and passed the full 114-test suite on MySQL 8.4, including 22 new E04 tests. Django system checks passed, and no new migration is required. Local browser checks covered administrator access, search, edit and retirement, including confirmation/cancellation, public-profile blocking and retained reviews/votes; command-line reimport preserved retirement. A separate self-review pass found no blocking issues. The 92-test result above remains the earlier E02/E03 verification result.

PR #54 was initially blocked pending independent approval. Kavya subsequently approved the reviewed head, and the PR merged into `main` on October 26 at [`6510446`](https://github.com/gcivil-nyu-org/team2-mon-fall26/commit/65104466b3b80b1b7a321832bd5c276a8b53ba99). The 114-test application code is unchanged; the base gained the Travis configuration from PR #55. The main CI build passed all 114 tests and completed its production deployment step. The team accepted the E04 implementation on October 26; production verification remains a separate deferred follow-up.

## 3. Sprint Forecast

**Recorded forecast:** 19 points across nine user stories.

The estimate source is the previous sprint's next-backlog table, cross-checked against ZenHub. The nine previously documented estimates total 19 points (E02: 10; E03: 9). The previous summary of 18 points was an arithmetic error; no individual estimate was changed. These existing stories and estimates were added to the October 20–26 ZenHub sprint at the end of the sprint. Therefore, this is the documented forecast, not a contemporaneous ZenHub Sprint Planning baseline.

| Epic | Story | Recorded points | Implementation |
| --- | --- | ---: | --- |
| E02 | [US06 / #16 — Sign up](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/16) | 5 | Merged in PR #52 |
| E02 | [US07 / #17 — Log in](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/17) | 2 | Merged in PR #52 |
| E02 | [US08 / #18 — Log out](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/18) | 1 | Merged in PR #52 |
| E02 | [US09 / #19 — Sign in for contributions](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/19) | 1 | Merged in PRs #52 and #53 |
| E02 | [US10 / #20 — Administrator access](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/20) | 1 | Merged in PR #52 |
| E03 | [US11 / #21 — Rate and review a hotspot](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/21) | 5 | Merged in PR #53 |
| E03 | [US13 / #23 — Edit my own rating or review](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/23) | 2 | Merged in PR #53 |
| E03 | [US14 / #24 — Delete my own rating or review](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/24) | 1 | Merged in PR #53 |
| E03 | [US15 / #25 — Upvote helpful reviews](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/25) | 1 | Merged in PR #53; MLP feature included in this sprint |

## 4. Points Closed and Sprint Outcome

**Team acceptance decision — October 26:** The team accepted the completed E02/E03/E04 implementation using the reviewed and merged code, existing local functional verification and the 114-test passing main CI build. All 11 current-sprint stories and the three Epic containers are closed. Production URL/revision, environment health and authenticated production acceptance were explicitly deferred to the follow-up below; closure does not record those checks as passed.

| Measure | Result |
| --- | --- |
| Recorded forecast | 19 points |
| Closed estimated points | 19 points |
| Remaining estimated points | 0 points |
| Original forecast stories accepted and closed | 9 of 9 |
| Additional unestimated work | 2 E04 stories accepted and closed; excluded from point totals |
| Sprint Goal outcome | Achieved for the accepted implementation scope; production verification is deferred separately. |

The nine estimated E02/E03 stories account for all 19 closed points. The two additional E04 stories are closed but remain unestimated and excluded from point totals. Epic containers, merged PRs and previously closed US12/US18 do not add points. The closure reflects the team’s implementation acceptance decision, not a new production acceptance result.

### Deferred Production Verification

The following checks remain open separately from the accepted sprint implementation. They carry no additional story points in this record.

- [ ] Confirm the production URL, deployed revision and AWS environment health.
- [ ] Verify the authenticated account-to-review journey on production, including sign-up/login/logout, review creation/editing/deletion, helpful votes and ownership restrictions.
- [ ] Verify production administrator access, CSV import, editing and retirement, including public-route restrictions and retention of reviews/votes.
- [ ] Confirm the deployed build is suitable for the required live production demonstration.


## 5. Lessons Learned

The [Week 6 Retrospective](Week-6-Sprint-Retrospective) records what worked, difficulties and follow-up actions. The main improvements are to integrate and deploy earlier, test upgrades with existing data, automate the regression suite, and keep estimates and workflow records synchronized with delivery.

## 6. Likely Next Sprint Goal

**Proposed goal:** Give contributors a way to flag inappropriate hotspot reviews and administrators a protected workflow to inspect and remove guideline violations.

This builds on the account roles and review contributions delivered this sprint. The first candidates are [US21 / #31 — Flag inappropriate content](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/31), [US19 / #29 — Review content and flags](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/29), and [US20 / #30 — Remove violations](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/30), all within E05. The shared reporting workflow can support E08 content when that feature becomes available; discussion features are not duplicated here.

Track the deferred production verification separately. Maintain the Travis CI workflow merged in PR #55, verify the deployed application after successful builds, and keep the deployed build aligned with reviewed code. E04 administrator import/listing and edit/retirement work (#26–#27) was started separately on October 26. Its data-retention policy is now defined: preserve reviews and votes, hide retired hotspots from public routes, and do not reactivate them during reimport. Retain the production checks as an explicit follow-up to the accepted E04 implementation.

Final scope and estimates will be confirmed during the next Sprint Planning.
