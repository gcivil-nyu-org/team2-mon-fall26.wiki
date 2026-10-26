# E04 — Official Data Management

**Owner: Boqing Xin ([jay-den-21](https://github.com/jay-den-21)) · Added October 26, 2026**

[Week 6 Sprint Plan](Week-6-Sprint-Plan) · [Week 6 Milestone](https://github.com/gcivil-nyu-org/team2-mon-fall26/milestone/2)

## Purpose and Scope

Allow authorized administrators to maintain the official hotspot records used by public discovery, while preserving the identity of each hotspot and its community contributions.

| Story | Increment | Status |
| --- | --- | --- |
| [US16 / #26 — Import and list official hotspots](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/26) | Manually upload a compatible official-data CSV and inspect the stored hotspot records in the administrator area. | Closed — implementation accepted on October 26 using merged code, local checks and CI; production verification deferred separately. |
| [US17 / #27 — Update or remove official hotspots](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/27) | Edit official fields or confirm retirement of a hotspot from public discovery. | Closed — implementation accepted on October 26 using merged code, local checks and CI; production verification deferred separately. |
| [US18 / #28 — Distinguish official information from community content](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/28) | Existing source labels separate official hotspot information from user contributions. | Already closed with E01; not counted again. |

US16 and US17 are assigned to Boqing (`jay-den-21`). They are additional, unestimated work added on October 26; they do not change the original Week 6 forecast of 19 points for E02/E03.

**Acceptance decision — October 26:** The team accepted the E04 implementation based on reviewed and merged code, the local administrator workflow checks and the 114-test passing main CI build. E04 and US16/US17 are closed. US18 was already closed with E01. Production verification remains a separate deferred follow-up and has not been recorded as passed.

## Administrator Workflow

1. Sign in with an administrator account and open official data management. Public visitors and ordinary contributors cannot access these operations.
2. Upload a compatible CSV manually. The importer validates the file and uses the stable `doitt_id` to update an existing hotspot or create a new one. The import is atomic: an unsuccessful import does not leave a partially applied batch.
3. Inspect the stored records and edit supported official fields. Editing preserves the record's stable identity and acquisition date.
4. To remove a hotspot from public use, review a confirmation before retiring it. Retirement hides it from public discovery and blocks its public profile and contribution routes.

## Data Retention and Import Policy

Retirement is non-destructive. The hotspot record, its reviews and helpful votes are retained in the database. They are not deleted merely because the official location is no longer publicly available. This preserves the relationship between official data and community contributions.

A later CSV import does not reactivate a retired hotspot. This increment supports manual CSV uploads, editing and retirement. Scheduled synchronization and restoring retired hotspots are outside its scope.

## Verification and Delivery

[PR #54 — E04 official hotspot data management](https://github.com/gcivil-nyu-org/team2-mon-fall26/pull/54) contains US16 and US17 on branch `boqing-E04-US16-17`. Implementation commit: [`2b73222`](https://github.com/gcivil-nyu-org/team2-mon-fall26/commit/2b73222). The reviewed head, [`2586a98`](https://github.com/gcivil-nyu-org/team2-mon-fall26/commit/2586a98), updates documentation only.

- The full suite passed **114 automated tests on MySQL 8.4**, including **22 new E04 tests**. Django system checks passed; no new database migration is required.
- Local browser checks verified administrator access, search, editing, cancellation and confirmation of retirement, and a 404 response from the retired hotspot's public profile. The checked retired record retained all four reviews and its helpful vote.
- A command-line reimport confirmed that the retired hotspot remained retired. The implementation reuses administrator role checks and the existing official-data importer.
- A separate self-review pass found no blocking issues. The review was recorded as a comment; it is not approval from another team member.

**Merge status:** PR #54 was initially blocked by the required independent approval. After Kavya approved the reviewed head, it merged into `main` on October 26 at [`6510446`](https://github.com/gcivil-nyu-org/team2-mon-fall26/commit/65104466b3b80b1b7a321832bd5c276a8b53ba99). The application code is unchanged from the locally verified version; the base had gained the Travis configuration from PR #55.

**Production status:** [Travis main build 279062478](https://app.travis-ci.com/github/gcivil-nyu-org/team2-mon-fall26/builds/279062478) passed for merge `6510446`, including all **114 tests** and the production deployment step. The configuration does not wait for AWS deployment completion, so this result does not establish that the deployed application is healthy or that its acceptance criteria are satisfied. US16 and US17 are closed under the October 26 implementation acceptance decision. The [deferred production checks](Week-6-Sprint-Plan#deferred-production-verification) remain open separately.
