# Final Milestone Deliverables

> Due dates: Software release **12.05.2026, 22:00** · Other deliverables **16.05.2026, 22:00**

> **Group Number:** 3

---

## 1. Meeting Notes

- [2026-02-18: Weekly Meeting #1](https://github.com/bounswe/bounswe2026group3/wiki/Weekly-Meeting-%231-Report)
- [2026-02-18: Customer Meeting #1](https://github.com/bounswe/bounswe2026group3/wiki/Customer-Meeting-%231-Report)
- [2026-02-25: Stakeholder Meeting](https://github.com/bounswe/bounswe2026group1/wiki/Meeting-with-%C3%96zlem-Han%C4%B1m)
- [2026-02-25: Weekly Meeting #2](https://github.com/bounswe/bounswe2026group3/wiki/Weekly-Meeting-%232-Report)
- [2026-03-04: Weekly Meeting #3](https://github.com/bounswe/bounswe2026group3/wiki/Weekly-Meeting-%233-Report)
- [2026-03-11: Weekly Meeting #4](https://github.com/bounswe/bounswe2026group3/wiki/Weekly-Meeting-%234-Report)
- [2026-04-01: Weekly Meeting #5](https://github.com/bounswe/bounswe2026group3/wiki/Weekly-Meeting-5)
- [2026-04-15: Weekly Meeting #6](https://github.com/bounswe/bounswe2026group3/wiki/Weekly-Meeting-6)
- [2026-04-22: Weekly Meeting #7](https://github.com/bounswe/bounswe2026group3/wiki/Weekly-Meeting-7)
- [2026-04-29: Weekly Meeting #8](https://github.com/bounswe/bounswe2026group3/wiki/Weekly-Meeting-8)
- [2026-05-06: Weekly Meeting #9](https://github.com/bounswe/bounswe2026group3/wiki/Weekly-Meeting-9)

---

## 2. Finalized Project Documentation

- **Final SRS:** [Software Requirements Specification](https://github.com/bounswe/bounswe2026group3/wiki/Software-Requirements-Specification-(SRS))
- **Final Design:**
  - [Class Diagram](https://github.com/bounswe/bounswe2026group3/wiki/Class-Diagram)
  - [Use Case Diagram](https://github.com/bounswe/bounswe2026group3/wiki/Use-Case-Diagram-(Final))
  - [Sequence Diagrams](https://github.com/bounswe/bounswe2026group3/wiki/Sequence-Diagrams)
- **Deployed Web App:** [bounswe2026group3-azure.vercel.app](https://bounswe2026group3-azure.vercel.app/)
- **Mobile Release (.apk):** [GitHub Release `final-milestone`](https://github.com/bounswe/bounswe2026group3/releases/tag/final-milestone)

---

## 3. Project Review

### 3.1 Executive Summary

#### 3.1.1 Project Status Summary

*[TODO] Provide a high-level summary of the overall project status at the Final Milestone. Cover: what was built, what works end-to-end, what is partially delivered, and what was descoped — written for a reader who has not seen the project before.*

#### 3.1.2 Status of Deliverables

*[TODO] For each major deliverable (web app, mobile app, backend API, SRS, design docs, test reports, release artifacts), state whether it is complete, partial, or missing. One row per deliverable; keep it factual.*

| Deliverable | Status | Notes |
| --- | --- | --- |
|  |  |  |

#### 3.1.3 Final Release Notes

*[TODO] Write the v1.0.0 release notes: headline features, notable improvements since MVP, known limitations, and the link to the GitHub release page. Mirror what is published under the `final-milestone` tag.*

#### 3.1.4 Process Changes Since Previous Milestones

*[TODO] Describe the concrete process changes the team adopted after the MVP (e.g. branching policy, PR review rules, stand-up cadence, testing gates), why they were introduced, and what measurable effect they had on the Final Milestone.*

#### 3.1.5 Final Milestone Demo Reflections

*[TODO] Reflections on the demo itself: what landed well, what feedback the instructors/customer gave, lessons learned, and what we would change in our demo approach. Distinct from 4.7 (which carries the raw notes).*

#### 3.1.6 What Could Have Been Done Differently at the Start

*[TODO] Honest retrospective: decisions made at the start of the project that we would now make differently, and the reasoning behind each. Aim for 3–5 concrete items, not generic platitudes.*

---

## 4. Progress Based on Teamwork

### 4.1 Team Member Contributions

> Sorted alphabetically by surname. Include only issues, documentation, and efforts that are **merged into the final product**.

| Member (Surname, Name) | Core Contributions | Related PRs | Related Issues |
| --- | --- | --- | --- |
| Akkaya, Ali |  |  |  |
| Aydemir, Bora |  |  |  |
| Delier, Ömer Belemir |  |  |  |
| Evren, Arif |  |  |  |
| Kemeç, Ulaş Sertan |  |  |  |
| Kılıç, Ekin |  |  |  |
| Önder, Baran |  |  |  |

### 4.2 Status of Requirements

> *Completed = implemented + tested + documented + deployed.*

#### 1.1.1 Registration & Authentication

| Requirement ID | Description | Status |
|---|---|---|
| 1.1.1.1 | Guest can browse the map without an account | ✅ Completed |
| 1.1.1.2 | Guest can view existing obstacle pins on the map | ✅ Completed |
| 1.1.1.3 | Register with valid email, full name, and birth date | ✅ Completed |
| 1.1.1.4 | Secure password required during registration | ✅ Completed |
| 1.1.1.5 | Registered user can log in with email and password | ✅ Completed |
| 1.1.1.6 | Registered user can log out | ✅ Completed |
| 1.1.1.7 | Request a password reset link via email | 🟡 Partial |

*Notes:* 1.1.1.3 — `birth_date` is captured at registration but is optional in the serializer rather than mandatory. 1.1.1.7 — token generation, expiry, and confirmation flow are implemented and tested, but `EMAIL_BACKEND` defaults to the console backend; real email delivery in the deployed environment depends on SMTP env configuration.

#### 1.1.2 Profile & Accessibility Preferences

| Requirement ID | Description | Status |
|---|---|---|
| 1.1.2.1 | Create a permanent Mobility Profile | ✅ Completed |
| 1.1.2.2 | Select primary mobility aid from predefined categories | ✅ Completed |
| 1.1.2.3 | Guest can set temporary routing preferences for one session | ✅ Completed |
| 1.1.2.4 | Save frequent destinations (Home/Work) to profile | ✅ Completed |
| 1.1.2.5 | View earned badges (e.g. Trusted Contributor) on profile | ✅ Completed |
| 1.1.2.6 | Enable/disable in-app notifications from profile settings | 🟡 Partial |

*Notes:* 1.1.2.6 — backend fully supports and respects `notifications_enabled` (recipients with it disabled are skipped) and it is exposed/updatable via the profile-update serializer, but there is no in-app profile toggle control wired in the frontend yet.

#### 1.1.3 Map Interaction & Discovery

| Requirement ID | Description | Status |
|---|---|---|
| 1.1.3.1 | Pan and browse the interactive map freely | ✅ Completed |
| 1.1.3.2 | Zoom in and out of the map | ✅ Completed |
| 1.1.3.3 | Click an obstacle marker to view details and photos | ✅ Completed |
| 1.1.3.4 | View indoor obstacle (POI) markers at high zoom | ✅ Completed |
| 1.1.3.5 | Toggle visibility of passive (stale/unverified) reports | ✅ Completed |
| 1.1.3.6 | Search for a location by text input | ✅ Completed |
| 1.1.3.7 | Manually select a location by dropping a pin | ✅ Completed |

#### 1.1.4 Route Planning

| Requirement ID | Description | Status |
|---|---|---|
| 1.1.4.1 | Manually select a starting point | ✅ Completed |
| 1.1.4.2 | Manually select a destination point | ✅ Completed |
| 1.1.4.3 | Request a route calculation | ✅ Completed |
| 1.1.4.4 | View the generated route as a static visual path | ✅ Completed |
| 1.1.4.5 | View textual route summary (total distance, estimated time) | ✅ Completed |

#### 1.1.5 Obstacle Reporting

| Requirement ID | Description | Status |
|---|---|---|
| 1.1.5.1 | Initiate a new report at current GPS location | ✅ Completed |
| 1.1.5.2 | Required Outdoor/Indoor context categorization | ✅ Completed |
| 1.1.5.3 | Optionally select an obstacle category | ✅ Completed |
| 1.1.5.4 | Required upload of at least one photo as evidence | ✅ Completed |
| 1.1.5.5 | Add a text description to the report | ✅ Completed |

#### 1.1.6 Verification & Community Moderation

| Requirement ID | Description | Status |
|---|---|---|
| 1.1.6.1 | Upvote (confirm) an unverified report | ✅ Completed |
| 1.1.6.2 | Flag a report as inaccurate or fake | ✅ Completed |
| 1.1.6.3 | Propose a solution by uploading a "Resolved" photo | ❌ Not Implemented |
| 1.1.6.4 | View the status timeline of an issue | ✅ Completed |

*Notes:* 1.1.6.3 — there is no citizen-facing "propose resolution with photo" flow; resolution-photo upload is handled exclusively by the Infrastructure Authority workflow (1.1.7.4), and citizens only cast "Confirm Resolution" votes.

#### 1.1.7 Infrastructure Authority Operations

| Requirement ID | Description | Status |
|---|---|---|
| 1.1.7.1 | Access a dedicated issue-management dashboard | ✅ Completed |
| 1.1.7.2 | Filter reports by status | ✅ Completed |
| 1.1.7.3 | Mark an issue as "Resolved – Awaiting Validation" | ✅ Completed |
| 1.1.7.4 | Required post-repair verification photo on status update | ✅ Completed |
| 1.1.7.5 | Append official repair notes to the issue | ✅ Completed |

#### 1.1.8 Administrator Operations

| Requirement ID | Description | Status |
|---|---|---|
| 1.1.8.1 | View system-wide queue of community-flagged reports | ✅ Completed |
| 1.1.8.2 | Permanently delete malicious reports | ✅ Completed |
| 1.1.8.3 | Suspend or ban abusive user accounts | ✅ Completed |

#### 1.2.1 General Visualization & User Interface

| Requirement ID | Description | Status |
|---|---|---|
| 1.2.1.1 | Render standard geographic base layers | ✅ Completed |
| 1.2.1.2 | Hide indoor markers until zoom exceeds High-Detail threshold | ✅ Completed |
| 1.2.1.3 | Render passive reports with a distinct semi-transparent style | ✅ Completed |

#### 1.2.2 Routing Engine Logic

| Requirement ID | Description | Status |
|---|---|---|
| 1.2.2.1 | Calculate routes on an outdoor street-network graph | ✅ Completed |
| 1.2.2.2 | Exclude all "Indoor" reports from routing | ✅ Completed |
| 1.2.2.3 | Exclude "Passive" reports from routing | ✅ Completed |
| 1.2.2.4 | Generate routes up to the building entrance of the destination | 🟡 Partial |

*Notes:* 1.2.2.2 / 1.2.2.3 — only `VERIFIED` outdoor obstacles are passed to Valhalla as exclusion polygons; indoor and passive reports are inherently excluded from the avoidance set. 1.2.2.4 — routes are generated to the user-selected destination coordinate; there is no dedicated building-entrance snapping.

#### 1.2.3 Report Lifecycle & State Management

| Requirement ID | Description | Status |
|---|---|---|
| 1.2.3.1 | Assign initial "Unverified" status to new reports | ✅ Completed |
| 1.2.3.2 | Auto-transition to "Passive" after a period with no interaction | 🟡 Partial |
| 1.2.3.3 | Auto-transition to "Confirmed" when upvotes reach the threshold | ✅ Completed |

*Notes:* 1.2.3.2 — implemented and tested as the `decay_unverified_reports` management command, but no scheduler/cron is configured to run it automatically in the deployed environment.

#### 1.2.4 Resolution & Validation Workflow

| Requirement ID | Description | Status |
|---|---|---|
| 1.2.4.1 | Marker is not removed when an authority marks it resolved | ✅ Completed |
| 1.2.4.2 | Status updated to "Resolved – Awaiting Validation" | ✅ Completed |
| 1.2.4.3 | Notify the original reporter | ✅ Completed |
| 1.2.4.4 | Notify users who previously upvoted the issue | ✅ Completed |
| 1.2.4.5 | Require N "Confirm Resolution" votes to transition to Closed | ✅ Completed |

#### 1.2.5 Trust & Gamification System

| Requirement ID | Description | Status |
|---|---|---|
| 1.2.5.1 | Maintain a Trust Score per registered user | ✅ Completed |
| 1.2.5.2 | Increment Trust Score when a submitted report is verified | ✅ Completed |
| 1.2.5.3 | Do not increment Trust Score for guest submissions | ✅ Completed |
| 1.2.5.4 | Grant "Trusted Contributor" role above the threshold | ✅ Completed |
| 1.2.5.5 | Lower verification threshold for Trusted Contributors | ✅ Completed |

*Notes:* 1.2.5.3 — enforced structurally: report submission requires authentication, so guests cannot create reports that would earn a score.

#### 1.2.6 Data Moderation & Alerts

| Requirement ID | Description | Status |
|---|---|---|
| 1.2.6.1 | Auto-flag accounts with high volume of unverified reports as spam | ❌ Not Implemented |
| 1.2.6.2 | Async notification to reporter on "Confirmed" transition | ✅ Completed |
| 1.2.6.3 | Async notifications to reporter + upvoters on "Resolved – Awaiting Validation" | ✅ Completed |
| 1.2.6.4 | Authenticated endpoint returning notifications, newest first | ✅ Completed |

*Notes:* 1.2.6.1 — moderation is report-level (a report reaching `SPAM_FLAG_THRESHOLD` flags enters the moderation queue); there is no account-level rate/volume detection that marks a *user* as "Potential Spam".

#### Non-Functional Requirements

##### 1. Availability

| Requirement ID | Description | Status |
|---|---|---|
| NFR-1.1 | Available and functional as a web application | ✅ Completed |
| NFR-1.2 | Available and functional as a mobile application | 🟡 Partial |

*Notes:* NFR-1.2 — Android APK is produced via an EAS CI workflow; iOS is runnable through Expo but there is no production iOS build pipeline.

##### 2. Performance

| Requirement ID | Description | Status |
|---|---|---|
| NFR-2.1 | Render map data/markers without perceptible delay | 🟡 Partial |
| NFR-2.2 | Compute routes within a reasonable time | 🟡 Partial |
| NFR-2.3 | Handle concurrent users without response-time degradation | 🟡 Partial |

*Notes:* Bbox-scoped queries, DB indexes, stale-while-revalidate caching, and `select_for_update` + atomic transactions address these, but there are no measured performance/load benchmarks proving the targets.

##### 3. Reliability

| Requirement ID | Description | Status |
|---|---|---|
| NFR-3.1 | Do not lose user-submitted reports on internal failure | ✅ Completed |
| NFR-3.2 | Validate all user-submitted data before public display | ✅ Completed |
| NFR-3.3 | Prioritize verified data over unverified in routing | ✅ Completed |
| NFR-3.4 | Recover from unexpected failures without manual intervention | 🟡 Partial |

*Notes:* NFR-3.1 — guaranteed via atomic writes to managed PostgreSQL. NFR-3.4 — relies on the hosting platform's auto-restart; no application-level self-recovery mechanism is implemented or tested.

##### 4. Usability

| Requirement ID | Description | Status |
|---|---|---|
| NFR-4.1 | Conform to WCAG 2.1 Level AA | 🟡 Partial |
| NFR-4.2 | Usable on desktop and mobile screen sizes | ✅ Completed |
| NFR-4.3 | Operable using screen readers on all platforms | 🟡 Partial |
| NFR-4.4 | First-time user can submit a report without training | 🟡 Partial |

*Notes:* NFR-4.1 / 4.3 — an accessibility-standards catalog exists for obstacle classification, but the app UI has only minimal `accessibilityLabel`/`accessibilityRole` usage and no formal WCAG audit. NFR-4.4 — the report flow is a guided step form, but no usability validation was performed.

##### 5. Security

| Requirement ID | Description | Status |
|---|---|---|
| NFR-5.1 | Authenticate users before submission/data modification | ✅ Completed |
| NFR-5.2 | Transmit all data over encrypted connections | ✅ Completed |
| NFR-5.3 | Enforce role-based access control across roles | ✅ Completed |

##### 6. Privacy

| Requirement ID | Description | Status |
|---|---|---|
| NFR-6.1 | Require explicit permission for device location | ✅ Completed |
| NFR-6.2 | Do not expose PII of users who report issues | 🟡 Partial |

*Notes:* NFR-6.2 — reporter identity in public obstacle data is limited to a UUID, but the public status-history serializer exposes the email of the actor who changed a status (`changedBy`), which is a PII leak that should be reduced to a display name/ID.

##### 7. Portability

| Requirement ID | Description | Status |
|---|---|---|
| NFR-7.1 | Function on all major modern browsers | ✅ Completed |
| NFR-7.2 | Support current and recent iOS and Android versions | 🟡 Partial |

*Notes:* NFR-7.2 — built on Expo SDK 54 / RN 0.81 (broad OS support), but only Android has a build pipeline and there is no tested device/OS-version matrix.

##### 8. Scalability

| Requirement ID | Description | Status |
|---|---|---|
| NFR-8.1 | Support multiple municipalities without degradation | ❌ Not Implemented |
| NFR-8.2 | Accommodate a growing number of reports and users over time | 🟡 Partial |

*Notes:* NFR-8.1 — there is no multi-tenant/municipality scoping; the system operates on a single shared dataset. NFR-8.2 — paginated, indexed PostgreSQL-backed design supports growth, but this is not validated by load testing.

### 4.3 API Endpoints

#### 4.3.1 API Documentation

*[TODO] Link to the live Swagger UI / OpenAPI documentation here. It must cover every endpoint available in the final release and be consistent with the Final SRS. Any endpoint deprecated since the previous milestone must be removed or clearly marked deprecated.*

- **Live API Docs:** *[TODO – paste deployed Swagger/OpenAPI URL]*

#### 4.3.2 Sample Usage Scenarios

> Provide **four** scenarios. At least **three must demonstrate new functionality** added after the previous milestone. Do **not** show simple data retrieval (e.g., "Get User Profile") — choose endpoints that involve logic (multi-step workflows, state transitions, validations, side effects).
>
> For each scenario, include: HTTP method + URL, a one-sentence description of what the user is achieving, a multi-line `curl` command (using `\` line continuations) with the request body and only essential headers, and the actual JSON response (truncate the middle of long lists but keep structure visible).

##### Scenario 1: [TODO – Name of Scenario]

- **Endpoint:** `[METHOD] /api/path`
- **Scenario Description:** *[TODO – one sentence: what the user is achieving]*
- **The Request:**

```bash
curl -X POST "https://api.example.com/path" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "field": "value"
  }'
```

- **The Response:**

```json
{
  "field": "value"
}
```

##### Scenario 2: [TODO – Name of Scenario]

- **Endpoint:** `[METHOD] /api/path`
- **Scenario Description:** *[TODO]*
- **The Request:**

```bash
curl -X POST "https://api.example.com/path" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "field": "value"
  }'
```

- **The Response:**

```json
{
  "field": "value"
}
```

##### Scenario 3: [TODO – Name of Scenario]

- **Endpoint:** `[METHOD] /api/path`
- **Scenario Description:** *[TODO]*
- **The Request:**

```bash
curl -X POST "https://api.example.com/path" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "field": "value"
  }'
```

- **The Response:**

```json
{
  "field": "value"
}
```

##### Scenario 4: [TODO – Name of Scenario]

- **Endpoint:** `[METHOD] /api/path`
- **Scenario Description:** *[TODO]*
- **The Request:**

```bash
curl -X POST "https://api.example.com/path" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "field": "value"
  }'
```

- **The Response:**

```json
{
  "field": "value"
}
```

### 4.4 User Interface / User Experience

#### Artifacts

- **Frontend Code (Web):** *[TODO – link to `bounswe2026group3/frontend` final commit / folder]*
- **Frontend Code (Mobile):** *[TODO – link to `bounswe2026group3/mobile` final commit / folder]*

#### Screenshots

> Provide screenshots of **only the new or significantly modified** web and mobile interfaces developed in this milestone. Pair each image with a short description.

- *[TODO – screenshot link]* — *[TODO – description]*
- *[TODO – screenshot link]* — *[TODO – description]*
- *[TODO – screenshot link]* — *[TODO – description]*

### 4.5 Utilized Standards

> Document the key W3C standards applied in the project.

#### Compliance Summary

*[TODO] One bulleted list of every W3C standard implemented in the final milestone release (e.g., WCAG 2.1, Activity Streams 2.0, JSON-LD, …).*

- *[TODO – Standard 1]*
- *[TODO – Standard 2]*
- *[TODO – Standard 3]*

#### Deep Dive

> For each standard listed above, repeat the block below.

##### Standard: *[TODO – name, e.g., WCAG 2.1]*

- **Evidence:** *[TODO – link to the relevant Issue or Pull Request that contains the source code]*
- **Code Coverage:** *[TODO – which file(s) / module(s) cover the standard]*
- **Reasoning:** *[TODO – describe clearly how the implementation fulfills the requirements or intent of the standard]*

##### Standard: *[TODO – name]*

- **Evidence:** *[TODO]*
- **Code Coverage:** *[TODO]*
- **Reasoning:** *[TODO]*

### 4.6 Testing & Quality Assurance

#### Test Execution Reports

> Verbose reports (HTML for humans, XML/JUnit for machines) for **all three layers**. Commit the report files to the repository (e.g., a `reports/` folder) or attach them to the wiki, then link here. The reports must show **all tests passing, including regressions from the previous milestone**.

- **Backend API:** [HTML Report]() · [XML Report]()
- **Web App:** [HTML Report]() · [XML Report]()
- **Mobile App:** [HTML Report]() · [XML Report]()

#### New Test Evidence

> Direct links to the **source code** of the new tests added in this milestone.

- **Integration Tests (new API & service interactions):** *[TODO – link to source]*
- **End-to-end (E2E) Tests (final user workflows):** *[TODO – link to source]*
- **UI/UX Tests (mobile & web interfaces):** *[TODO – link to source]*

#### Impact Analysis

> Reflect on the value the new tests provided. Do **not** dryly list every test case.

- **Coverage:** *[TODO – which critical new functionality is now fully covered by these tests?]*
- **Bug Detection:** Describe at least **two specific bugs or edge cases** these new tests caught and that we fixed before the final release.
  1. *[TODO – bug #1: what the test caught, what we fixed]*
  2. *[TODO – bug #2: what the test caught, what we fixed]*
- **Readiness:** *[TODO – how does this test suite confirm the system is stable enough for an Official Release?]*

### 4.7 Demo Reflections & Notes

#### Notes Taken During the Demo

*[TODO – link to wiki page containing raw demo notes, or paste them inline.]*

#### Reflections

*[TODO – link to wiki page containing post-demo reflections, or paste them inline. Distinct from 3.1.5: this is the raw note-taking; 3.1.5 is the executive-level reflection.]*

---

## 5. Individual Contributions

> Each member adds a subsection below. Subsections are **sorted alphabetically by surname**. Include **only contributions made since the previous milestone**. Every claim must be backed by a hyperlink to a GitHub PR or Issue.
>
> **Strict limits:** Top **3** issues per category (Code-Related, Non-Code-Related). Listing more than 3 per category incurs a grade penalty.

### Akkaya, Ali (Subgroup: [TODO])

1. **Responsibilities:** *[TODO – assigned role / "Job Description", e.g., "Backend Team Lead"]*
2. **Main Contributions:** *[TODO – execution summary: features, tasks, artifacts actually delivered this milestone]*
3. **Significant Issues (Top 3 per category):**
   - **Code-Related:**
     - [#TODO] – *[brief explanation]*
     - [#TODO] – *[brief explanation]*
     - [#TODO] – *[brief explanation]*
   - **Non-Code-Related:**
     - [#TODO] – *[brief explanation]*
     - [#TODO] – *[brief explanation]*
     - [#TODO] – *[brief explanation]*
4. **Pull Requests:**
   - [#PR – TODO] – *[description]* – *[conflict resolution, if applicable]*
   - [#PR – TODO] – *[description]*
5. **AI Transparency & Documentation:**
   - **Tool summary:**
     1. *[TODO – Tool 1, e.g., Cursor]:* *[functional role: debugging, design generation, brainstorming, …]*
     2. *[TODO – Tool 2, e.g., Claude]:* *[functional role]*
   - **Prompts:** *[TODO – link to the prompts log stored in the GitHub Wiki]*
6. **Individual Testing Efforts:**
   - *[Test name, commit #TODO]* – *[brief explanation]*
   - *[Test name, commit #TODO]* – *[brief explanation]*
7. **Additional Information:** *[TODO – any other significant task not captured above]*

---

### Aydemir, Bora (Subgroup: [TODO])

1. **Responsibilities:** *[TODO]*
2. **Main Contributions:** *[TODO]*
3. **Significant Issues (Top 3 per category):**
   - **Code-Related:**
     - [#TODO] – *[brief explanation]*
     - [#TODO] – *[brief explanation]*
     - [#TODO] – *[brief explanation]*
   - **Non-Code-Related:**
     - [#TODO] – *[brief explanation]*
     - [#TODO] – *[brief explanation]*
     - [#TODO] – *[brief explanation]*
4. **Pull Requests:**
   - [#PR – TODO] – *[description]* – *[conflict resolution, if applicable]*
   - [#PR – TODO] – *[description]*
5. **AI Transparency & Documentation:**
   - **Tool summary:**
     1. *[TODO – Tool 1]:* *[functional role]*
     2. *[TODO – Tool 2]:* *[functional role]*
   - **Prompts:** *[TODO – link to prompts log]*
6. **Individual Testing Efforts:**
   - *[Test name, commit #TODO]* – *[brief explanation]*
   - *[Test name, commit #TODO]* – *[brief explanation]*
7. **Additional Information:** *[TODO]*

---

### Delier, Ömer Belemir (Subgroup: [TODO])

1. **Responsibilities:** *[TODO]*
2. **Main Contributions:** *[TODO]*
3. **Significant Issues (Top 3 per category):**
   - **Code-Related:**
     - [#TODO] – *[brief explanation]*
     - [#TODO] – *[brief explanation]*
     - [#TODO] – *[brief explanation]*
   - **Non-Code-Related:**
     - [#TODO] – *[brief explanation]*
     - [#TODO] – *[brief explanation]*
     - [#TODO] – *[brief explanation]*
4. **Pull Requests:**
   - [#PR – TODO] – *[description]* – *[conflict resolution, if applicable]*
   - [#PR – TODO] – *[description]*
5. **AI Transparency & Documentation:**
   - **Tool summary:**
     1. *[TODO – Tool 1]:* *[functional role]*
     2. *[TODO – Tool 2]:* *[functional role]*
   - **Prompts:** *[TODO – link to prompts log]*
6. **Individual Testing Efforts:**
   - *[Test name, commit #TODO]* – *[brief explanation]*
   - *[Test name, commit #TODO]* – *[brief explanation]*
7. **Additional Information:** *[TODO]*

---

### Evren, Arif (Subgroup: [TODO])

1. **Responsibilities:** *[TODO]*
2. **Main Contributions:** *[TODO]*
3. **Significant Issues (Top 3 per category):**
   - **Code-Related:**
     - [#TODO] – *[brief explanation]*
     - [#TODO] – *[brief explanation]*
     - [#TODO] – *[brief explanation]*
   - **Non-Code-Related:**
     - [#TODO] – *[brief explanation]*
     - [#TODO] – *[brief explanation]*
     - [#TODO] – *[brief explanation]*
4. **Pull Requests:**
   - [#PR – TODO] – *[description]* – *[conflict resolution, if applicable]*
   - [#PR – TODO] – *[description]*
5. **AI Transparency & Documentation:**
   - **Tool summary:**
     1. *[TODO – Tool 1]:* *[functional role]*
     2. *[TODO – Tool 2]:* *[functional role]*
   - **Prompts:** *[TODO – link to prompts log]*
6. **Individual Testing Efforts:**
   - *[Test name, commit #TODO]* – *[brief explanation]*
   - *[Test name, commit #TODO]* – *[brief explanation]*
7. **Additional Information:** *[TODO]*

---

### Kemeç, Ulaş Sertan (Subgroup: [TODO])

1. **Responsibilities:** *[TODO]*
2. **Main Contributions:** *[TODO]*
3. **Significant Issues (Top 3 per category):**
   - **Code-Related:**
     - [#TODO] – *[brief explanation]*
     - [#TODO] – *[brief explanation]*
     - [#TODO] – *[brief explanation]*
   - **Non-Code-Related:**
     - [#TODO] – *[brief explanation]*
     - [#TODO] – *[brief explanation]*
     - [#TODO] – *[brief explanation]*
4. **Pull Requests:**
   - [#PR – TODO] – *[description]* – *[conflict resolution, if applicable]*
   - [#PR – TODO] – *[description]*
5. **AI Transparency & Documentation:**
   - **Tool summary:**
     1. *[TODO – Tool 1]:* *[functional role]*
     2. *[TODO – Tool 2]:* *[functional role]*
   - **Prompts:** *[TODO – link to prompts log]*
6. **Individual Testing Efforts:**
   - *[Test name, commit #TODO]* – *[brief explanation]*
   - *[Test name, commit #TODO]* – *[brief explanation]*
7. **Additional Information:** *[TODO]*

---

### Kılıç, Ekin (Subgroup: [TODO])

1. **Responsibilities:** *[TODO]*
2. **Main Contributions:** *[TODO]*
3. **Significant Issues (Top 3 per category):**
   - **Code-Related:**
     - [#TODO] – *[brief explanation]*
     - [#TODO] – *[brief explanation]*
     - [#TODO] – *[brief explanation]*
   - **Non-Code-Related:**
     - [#TODO] – *[brief explanation]*
     - [#TODO] – *[brief explanation]*
     - [#TODO] – *[brief explanation]*
4. **Pull Requests:**
   - [#PR – TODO] – *[description]* – *[conflict resolution, if applicable]*
   - [#PR – TODO] – *[description]*
5. **AI Transparency & Documentation:**
   - **Tool summary:**
     1. *[TODO – Tool 1]:* *[functional role]*
     2. *[TODO – Tool 2]:* *[functional role]*
   - **Prompts:** *[TODO – link to prompts log]*
6. **Individual Testing Efforts:**
   - *[Test name, commit #TODO]* – *[brief explanation]*
   - *[Test name, commit #TODO]* – *[brief explanation]*
7. **Additional Information:** *[TODO]*

---

### Önder, Baran (Subgroup: [TODO])

1. **Responsibilities:** *[TODO]*
2. **Main Contributions:** *[TODO]*
3. **Significant Issues (Top 3 per category):**
   - **Code-Related:**
     - [#TODO] – *[brief explanation]*
     - [#TODO] – *[brief explanation]*
     - [#TODO] – *[brief explanation]*
   - **Non-Code-Related:**
     - [#TODO] – *[brief explanation]*
     - [#TODO] – *[brief explanation]*
     - [#TODO] – *[brief explanation]*
4. **Pull Requests:**
   - [#PR – TODO] – *[description]* – *[conflict resolution, if applicable]*
   - [#PR – TODO] – *[description]*
5. **AI Transparency & Documentation:**
   - **Tool summary:**
     1. *[TODO – Tool 1]:* *[functional role]*
     2. *[TODO – Tool 2]:* *[functional role]*
   - **Prompts:** *[TODO – link to prompts log]*
6. **Individual Testing Efforts:**
   - *[Test name, commit #TODO]* – *[brief explanation]*
   - *[Test name, commit #TODO]* – *[brief explanation]*
7. **Additional Information:** *[TODO]*

---

## 6. Final Software Release & Setup

- **Release Tag:** `final-milestone`
- **Release Name:** `1.0.0` (Official release — **not** marked pre-release)
- **Live Deployment:** [bounswe2026group3-azure.vercel.app](https://bounswe2026group3-azure.vercel.app/)
- **README Instructions:** *[TODO – link to root `README.md` on `main` branch]*
- **Docker Setup:** *[TODO – link to `docker-compose.yml`]*
- **Mobile APK:** *[TODO – link to the `.apk` release asset on the `final-milestone` GitHub Release]*

### 6.1 Web Application Setup

> The root `README.md` must let a developer with no prior knowledge build, run, and seed the web app.

- **`docker-compose.yml`:** *[TODO – path/link]*
- **`.env.example`:** *[TODO – path/link – lists every required env var]*
- **Development & Production instructions:** *[TODO – sections in README]*
- **Data Seeding:** *[TODO – script or strict instructions to populate the database with essential mock data (categories, tags, sample content) so the app is not empty on launch]*
- **Default Credentials:**
  - Admin: *[TODO – email / password]*
  - Regular User: *[TODO – email / password]*

### 6.2 Mobile Application Setup

- **`.env.example`:** *[TODO – path/link – includes API endpoint(s)]*
- **Development & Production build instructions:** *[TODO – sections in README]*
- **Network Configuration:** *[TODO – explain how to point the mobile app at the backend (host machine IP, Docker Compose service name, etc.) so it does not fail on `localhost`]*
- **Release Artifact (.apk):** *[TODO – link to attached `.apk` on the `final-milestone` GitHub Release]*

> **Verification:** Setup instructions have been tested in a clean environment ([TODO – note when/where this was verified]).
