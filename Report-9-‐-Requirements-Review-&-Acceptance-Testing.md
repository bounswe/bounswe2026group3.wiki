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

## 3. Data Strategy

### 3.1 Test Data Accumulation Strategy

The test data strategy is layered across three sources, each serving a different testing need:

#### 3.1.1 Pre-Seeded Synthetic Data (Primary)

Before running tests, a team member will manually populate the database with a representative set of users, reports, and obstacles to ensure the necessary pre-conditions are in place. This includes accounts covering all defined roles and reports spanning all obstacle categories and lifecycle states.

For data that does not depend on real-world photos — such as user accounts with varying Trust Score values or reports already in a specific lifecycle state — it may be feasible to generate these programmatically to save time. However, for obstacle reports specifically, since the system requires at least one real photograph as evidence, a fully automated approach is unlikely to be practical. In that case, team members will manually submit a set of representative reports through the app using real photos taken in the field, and these will serve as the baseline test dataset.

#### 3.1.2 Live Data from Dev Team Contributions

During the weeks before the final milestone demo, all team members will actively use the deployed app to submit real obstacle reports using their own devices and GPS locations across a wider area. This produces organic, realistic data that reflects actual usage patterns — including varied photo quality, real GPS coordinate precision drift, and natural obstacle distribution across different urban environments.

#### 3.1.3 Automated Test Fixtures

For the automated backend test suite, each test module creates its own isolated fixtures using framework-level scoping. This prevents test interference and ensures tests remain fully independent of one another.

---

### 3.2 Synthetic vs. Existing Datasets

Synthetic data is the primary approach because accessibility obstacle data, by definition, must be crowdsourced and cannot be sourced from a pre-existing dataset. The routing engine uses OpenStreetMap data for the street network, which is the one real-world dataset incorporated directly. All obstacle, user, and interaction data is generated specifically for the test environment to guarantee coverage of edge cases and lifecycle states that may not appear organically in a short testing window.

To test the community verification and Trust Score flows, team members will manually log in as separate test user accounts and upvote reports one by one until the verification threshold is reached. This manual approach ensures the behavior of the system is observed as a real user would experience it. For simpler data attributes — such as pre-assigning a user a specific reputation score — direct database edits or a helper script may be used to set up the required state without going through the full interaction flow each time.

---

### 3.3 Test Data Validation Methodologies

The following methods are used to validate that test data reflects realistic usage scenarios:

- **Coordinate validation:** All seeded obstacle coordinates are manually verified against satellite imagery to ensure they fall on actual pathways, ramps, or building entrances rather than in the middle of buildings or off-road areas.
- **Category and role completeness:** Every defined obstacle category and every user role must have at least one representative entry in the seed dataset. Tests that depend on a specific category or role will fail at setup rather than silently pass on missing data.
- **Lifecycle state coverage:** At least one report exists in every lifecycle state so that tests exercising state transitions always have a valid pre-condition.
- **Photo fixture authenticity:** Test photos are real photographs rather than placeholder images, ensuring the photo upload and storage pipeline tests exercise realistic file sizes and MIME types.
- **Geographic distribution check:** Seeded obstacle coordinates are reviewed to confirm they are spread across different sub-areas of the test region, avoiding artificial clustering that would not reflect real-world usage.

## Example Acceptance Tests
[Write your acceptance tests]

## Individual Contributions

### Ekin Kılıç

- **Requirements Review** — I wrote the requirements review section for the milestone. I went through our original requirements together with the issue list we opened for this phase, decided which ones we will realistically cover for the final delivery (authority role, upvote/flag, trust score and badges, spam moderation, passive reports, suspend/ban), and noted the ones we are scoping down (real push delivery, full indoor routing). 

- **Example Acceptance Test** — I wrote my acceptance test in the format introduced in the lecture.

### Ömer Belemir Delier
- **Data Strategy** — Together with Bora Aydemir, I wrote the data strategy section. I outlined our approach to test data accumulation, discussed the trade-offs around manual versus programmatic data generation, and defined the validation methodologies to ensure test data reflects realistic usage scenarios.