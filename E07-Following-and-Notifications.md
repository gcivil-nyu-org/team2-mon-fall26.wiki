# E07 — Following and Notifications

[Epic #7](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/7) · [US27 #37](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/37) · [Week 8 Results](Week-8-Sprint-Plan)

Following and the personal hotspot list (US25/US26) passed production acceptance on November 2. Notifications (US27) are implemented, reviewed and merged into main. The team closed US27 on November 9; all three E07 Stories are closed.

## Implemented user interactions

| Function | Interaction |
| --- | --- |
| Followed hotspots | Follow or unfollow from a profile and open the personal followed-hotspot list. Unfollowing removes only the relationship. |
| Inbox | Open the signed-in header's Inbox link, see the unread count, and filter All or Unread notifications. |
| Read and navigate | Select a notification to mark it read and open the relevant hotspot section or discussion. Missing content returns an explanation. |
| Mark all as read | Mark the current user's notifications read through a POST action. |
| Preferences | Switch routine review, availability-report, availability-alert and discussion updates on or off separately. |
| Activity summaries | New public reviews and availability reports are grouped into one unread summary per follower, hotspot and type. After it is read, subsequent activity starts a new summary. |
| Availability alerts | Notify on a change into a possible outage and on recovery, without repeatedly sending the same state alert. |
| Moderation and retirement | Notify the affected author/flagger about review decisions and followers when a hotspot is retired. Private moderator notes and flagger identities are not exposed. |

Notifications are in-app and created when eligible activity occurs. Held reviews notify followers only when approved; a review is counted once. A contributor does not receive followed-hotspot notifications for their own activity. Users can open only their own notifications.

The implemented alert thresholds are three distinct latest Unavailable reports within 24 hours, or reliability below 50%; recovery requires no such burst and reliability of at least 70%. These are community observations, not live connectivity guarantees. Full rules are in [docs/E07-NOTIFICATIONS.md](https://github.com/gcivil-nyu-org/team2-mon-fall26/blob/main/docs/E07-NOTIFICATIONS.md).

## Validation and release

PR #79 fixed duplicate unread summaries and duplicate outage alerts under simultaneous MySQL requests. The two regressions fail before the fix and pass afterward; the complete suite passes 266 tests. PR #79 CI passed, and PR #78 promoted the same file contents to main.

The earlier November 9 check returned 404 for the production Inbox. That observation is superseded: on November 16, `/inbox/` redirected anonymous visitors to the login page. Main build #69 passed 266 tests on November 11. Notification delivery and preferences are included in the final [Testing Guide](Testing-Guide); route availability alone is not a new end-to-end test result.

The November 15 forum-moderation increment in develop extends moderation notices to discussion content and delays follower announcements for held discussions until approval. Its production promotion is tracked in [Week 9 Results](Week-9-Sprint-Plan).
