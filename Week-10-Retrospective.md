| WHAT WAS GOOD | WHAT WAS BAD |
| --- | --- |
| Other teams' reports were detailed, with screenshots, videos and reproduction steps, which made most issues quick to confirm and fix. | Testers found moderation and security gaps that our own tests missed: star-only ratings bypassed posting limits, new accounts could hide reviews, and login had no cooldown. |
| We fixed 17 reports in one sprint, covering search, filters, moderation, forum controls, mobile navigation and data persistence. | Several usability problems were only visible with the full dataset, such as indistinguishable shared-location labels and a discussion picker with thousands of options. |
| Every fix came with regression tests, and the suite grew to 380 passing tests. | Production HTTPS and secure cookies still depend on a deployment handoff, so that security fix is not live yet. |
| We evaluated suggestions against product scope and recorded clear decisions instead of implementing everything. | The latest fixes are verified on integration but not yet promoted to production. |

| IDEAS | TO-DO NEXT SPRINT |
| --- | --- |
| Test abuse and edge cases (rate limits, new accounts, bypasses) alongside the normal user journey. | Think like a tester: include misuse and edge-case checks in each story's acceptance criteria, not only the happy path. |
| Test with the full production dataset and at mobile widths before demos. | Do our own end-to-end pass on production before every demo or release instead of relying on integration checks alone. |
| Keep reporting duplicates against one main issue to keep triage manageable. | Promote verified fixes to production promptly so what users see matches what we have tested. |
| Write a short decision note for every report we don't implement. | Make hand-offs explicit: name an owner and a target date for anything that depends on one teammate, and check in on it at scrum. |