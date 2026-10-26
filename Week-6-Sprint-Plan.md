# Week 6 — Sprint Plan and Results

**Connect NYC · October 20–26, 2026 · E02 account access and E03 hotspot reviews**

[Week 6 Milestone](https://github.com/gcivil-nyu-org/team2-mon-fall26/milestone/2) · [ZenHub Sprint Burndown](https://app.zenhub.com/workspaces/team2-mon-fall26-6abac04191c8f10036678597/reports/burndown?milestoneId=Z2lkOi8vcmFwdG9yL1NwcmludC81MzIyOTQ5) · [Week 6 Retrospective](Week-6-Sprint-Retrospective) · [Previous Sprint Plan](Week-5-Sprint-Plan)

## 1. Sprint Goal

Enable visitors to become contributors: users can sign up, log in and log out, then rate a hotspot, write a review, edit or delete their own contribution, and mark other reviews as helpful. Public hotspot discovery remains available without signing in, and administrator access is restricted to authorized accounts.

The sprint covers E02 (US06–US10) and the E03 contribution stories (US11, US13–US15). Existing average-rating behavior (US12) is integrated and regression-tested; it is not counted again as new sprint work. E01 discovery, the October 19 closeout work, discussions, moderation, availability reports and following hotspots are outside this sprint's new implementation scope.

## 2. Delivered Increment and Production Verification

- [PR #52 — E02 implementation](https://github.com/gcivil-nyu-org/team2-mon-fall26/pull/52) merged on October 24: account registration, login/logout, sign-in and return, contributor access checks, administrator roles and the protected administrator area.
- [PR #53 — E03 implementation](https://github.com/gcivil-nyu-org/team2-mon-fall26/pull/53) merged on October 26: ratings and optional written reviews, editing/deleting owned contributions, helpful-review upvotes, database constraints and migration checks. Merge commit: [`1be9329`](https://github.com/gcivil-nyu-org/team2-mon-fall26/commit/1be932911dde4d068bbb668d1f0fe97d63d8fbc3).
- Review added a preflight check that detects legacy duplicate reviews before MySQL schema changes. It preserves existing content and requires an explicit data decision instead of deleting duplicates automatically.
- All **92 automated tests passed on isolated MySQL 8.4**. Django system checks and migration consistency checks also passed. Local browser checks covered registration and return, validation with preserved input, review creation/editing, updated averages, helpful-vote add/remove, and deletion confirmation/cancellation. Actual deletion and ownership enforcement are covered by automated tests.

**Production instance:** [Connect NYC](http://connectnyc-integration.eba-is8zkwpz.us-east-2.elasticbeanstalk.com/)

**Production verification:** The production instance does not yet expose the new account flow: `/accounts/login/` returned 404 on October 26. E02/E03 code is merged and locally verified, but production deployment and acceptance are pending. Deployment is being handled by the team. The live demonstration must use the updated production build after deployment.

The production demonstration follows the same user journey:

| Step | Behavior to demonstrate |
| --- | --- |
| Public discovery | Open a hotspot while signed out; existing information and reviews remain readable. |
| Account access | Choose to contribute, sign up or log in, and return to the hotspot. |
| Create a review | Submit a 1–5 star rating with optional text; the contribution and updated average appear on the profile. |
| Manage own content | Edit the user's own rating/review, then show deletion confirmation and the resulting updated profile. |
| Helpful feedback | Upvote another user's review and remove the upvote; helpful votes do not change the star average. |
| Access control | Show logout and sign-in requirements. Demonstrate the protected administrator area using an administrator account. |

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

| Measure | Result |
| --- | --- |
| Recorded forecast | 19 points |
| Closed estimated points | 0 points |
| Remaining estimated points | 19 points |
| Stories with code merged | 9 of 9 |
| Sprint Goal outcome | Partially achieved: all planned code is reviewed, merged and locally verified; production deployment and acceptance remain pending. |

All nine stories remain open in Review/QA pending deployment and production acceptance. Closed points follow the sprint's accepted and closed stories in ZenHub; a merged PR alone does not establish production delivery. The Epic containers, merged PRs and US12 are not counted as additional story points.

## 5. Lessons Learned

The [Week 6 Retrospective](Week-6-Sprint-Retrospective) records what worked, difficulties and follow-up actions. The main improvements are to integrate and deploy earlier, test upgrades with existing data, automate the regression suite, and keep estimates and workflow records synchronized with delivery.

## 6. Likely Next Sprint Goal

**Proposed goal:** Give contributors a way to flag inappropriate hotspot reviews and administrators a protected workflow to inspect and remove guideline violations.

This builds on the account roles and review contributions delivered this sprint. The first candidates are [US21 / #31 — Flag inappropriate content](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/31), [US19 / #29 — Review content and flags](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/29), and [US20 / #30 — Remove violations](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/30), all within E05. The shared reporting workflow can support E08 content when that feature becomes available; discussion features are not duplicated here.

Complete any remaining production verification first. Add GitHub Actions to run the existing test suite on pull requests, and keep the deployed build aligned with reviewed code. E04 administrator data-import/listing and update/removal stories (#26–#27) remain separate backlog candidates; the policy for reviews on removed hotspots must be decided before #27 is implemented.

Final scope and estimates will be confirmed during the next Sprint Planning.
