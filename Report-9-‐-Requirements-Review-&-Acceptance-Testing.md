# Lab 9 Report

## Requirements Review

After the MVP milestone, we revisited our original requirements and decided which ones to prioritize for the final delivery. The core flows (registration, login, map view, obstacle reporting, and route planning) are already in place, so for this phase we focused on the requirements that make the platform feel like a real community-driven accessibility tool rather than just a basic reporting app.

### Requirements we will cover for final delivery

- **Infrastructure Authority role** — A dedicated dashboard and resolve flow for authority users, so reported obstacles can be marked as "Resolved – Awaiting Validation" with a post-repair photo.
- **Richer obstacle reports** — More detailed report fields, including indoor context with building name and floor information for indoor obstacles.
- **Upvote and flag system** — Authenticated users can upvote reports they confirm and flag ones they suspect are spam. Reports auto-confirm once they reach the upvote threshold.
- **Trust Score and badges** — Users gain trust score when their reports get confirmed and lose it when their reports are deleted as spam. The "Trusted Contributor" badge is shown on the profile, and trusted contributors hit the auto-confirm threshold faster.
- **Spam reporting and moderation** — Flagged reports above a threshold appear in an admin moderation queue where they can be reviewed and deleted.
- **Passive reports and lifecycle** — Reports with no activity decay to PASSIVE automatically, and resolved reports move to CLOSED after community confirmation. The map filters these out by default.
- **Account suspension and banning** — Admins can suspend or ban accounts that abuse the system, with optional reason notes.
- **Push and in-app notifications** — Users get notified when their report is confirmed or marked as resolved by an authority.
- **Password reset** — Carried over from the MVP backlog, the full forgot-password and reset flow.

### Requirements we are deprioritizing

We are scoping down a few things to keep the timeline realistic. Real push delivery via FCM/APNs will likely stay as a stretch goal — for the final demo, in-app notifications stored in the backend should be enough to demonstrate the flow. Indoor obstacle support will be display-only (distinct icons, zoom-gated), since indoor reports are already excluded from routing on the backend and full indoor routing is out of scope.

### Plan to address remaining work

We split the remaining requirements into weekly chunks across the GitHub issues we opened:

— Password reset, trust score logic, and the trusted contributor threshold. These are foundational and unblock other features.
— Upvote and flag endpoints, the matching UI on the obstacle detail screen, indoor report fields, and the auto-decay job for stale reports. The authority resolve and list endpoints also start here.
— Authority dashboard UI, community resolution confirmation, indoor markers on the map, admin moderation API, and account suspend/ban endpoints.
— Admin moderation UI, notification system, CLOSED report exclusion from the map and routing, default active-only map view, and the test work (E2E smoke tests plus frontend coverage for auth and map).

Each issue has clear acceptance criteria and is assigned by area (backend, frontend, mobile). Backend items that other features depend on (like trust score and the upvote endpoint) are scheduled first so the frontend work in later weeks does not get blocked. We also added an E2E smoke test suite in the final week to catch integration issues before the demo rather than during it.
## Acceptance Testing Strategy
[Write your acceptance testing strategy]

## Data Strategy
[Write your data strategy]

## Example Acceptance Tests
[Write your acceptance tests]

## Individual Contributions

### Ekin Kılıç

- **Requirements Review** — I wrote the requirements review section for the milestone. I went through our original requirements together with the issue list we opened for this phase, decided which ones we will realistically cover for the final delivery (authority role, upvote/flag, trust score and badges, spam moderation, passive reports, suspend/ban), and noted the ones we are scoping down (real push delivery, full indoor routing). 

- **Example Acceptance Test** — I wrote my acceptance test in the format introduced in the lecture.
