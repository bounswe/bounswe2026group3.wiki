# Final Demo Plan — AccessMap

## Demo Structure

| Time | Segment | Platform | Presenter |
|------|---------|----------|-----------|
| 0:00 – 1:30 | Introduction & project overview | Slides / Web | **A** |
| 1:30 – 4:00 | Scenario 1 — Onboarding & map exploration | Web | **B** |
| 4:00 – 7:30 | Scenario 2 — Reporting & community verification | Mobile | **C** |
| 7:30 – 10:30 | Scenario 3 — Authority resolution & re-routing | Web + Mobile | **D** |
| 10:30 – 12:30 | Scenario 4 — Admin moderation & trust system | Web | **A** |
| 12:30 – 14:00 | Cross-platform recap & architecture highlights | Slides | **B** |
| 14:00 – 15:00 | Wrap-up & Q&A readiness | — | **A** |

---

## User Scenarios

### Scenario 1 — New User Onboarding & Map Exploration
**User:** Ayse (wheelchair user, new student)

Ayse registers for AccessMap, sets up her mobility profile (electric wheelchair, avoids stairs, max slope 6%), saves her dormitory and faculty building as saved places, then opens the campus map to see existing obstacle markers near her faculty.

**What it demonstrates:** Registration, mobility profile configuration, saved places, map with obstacle markers, campus location search, passive obstacle toggle.

---

### Scenario 2 — Reporting an Obstacle & Community Verification
**Users:** Ayse (reporter), Mehmet (community member)

Ayse encounters a broken ramp near the Science building. She creates a report with a photo, category (Broken Ramp), and outdoor context. Mehmet, another user, sees the obstacle marker on his mobile app, opens the report detail, and upvotes it. After enough upvotes the report transitions to VERIFIED status, and Ayse receives a notification.

**What it demonstrates:** Report creation (with photo upload), obstacle appearing on map, report detail view, upvote interaction, automatic status transition (UNVERIFIED → VERIFIED), notification delivery.

---

### Scenario 3 — Authority Resolution & Accessible Routing
**Users:** Authority User (infrastructure staff), Ayse

The authority user views verified reports and marks the broken ramp as resolved. Ayse and all upvoters receive a REPORT_RESOLVED notification. Ayse then plans a route from her dormitory to the faculty — the route now goes through the previously blocked ramp area. We contrast this with a route calculated while the obstacle was still active to show obstacle avoidance in action.

**What it demonstrates:** Authority resolution endpoint, notification to stakeholders, accessible route calculation (OSRM), obstacle-aware routing, route display on map.

---

### Scenario 4 — Admin Moderation & Trust System
**Users:** Admin, a malicious reporter

An admin reviews the moderation queue, identifies a spam/malicious report, and deletes it. The malicious reporter's trust score decreases. Meanwhile, Ayse's trust score has increased from her verified report, and she is promoted to Trusted Contributor — visible on her profile with a badge.

**What it demonstrates:** Moderation queue, malicious report deletion, trust score system, automatic role promotion, trusted contributor badge.

---

## Script

### 0:00 – 1:30 | Introduction (A speaks)

> **A:** "Welcome to AccessMap — an accessibility-first navigation platform for Bogazici University campus. Our goal is to help students and staff with mobility challenges navigate campus safely by crowdsourcing obstacle reports and computing accessible routes."

- A opens the deployed web app (pre-loaded, already showing the landing/login page).
- A briefly points out the tech stack: "Django REST backend deployed on Render, Expo React Native frontend deployed on Vercel for web and built as an Android APK for mobile."
- A: "We'll walk through four real user scenarios to show the full lifecycle — from onboarding to obstacle resolution."

---

### 1:30 – 4:00 | Scenario 1: Onboarding & Map (B speaks, B drives web)

**1:30 – 2:00 (B):** "Let's start with Ayse, a new wheelchair-user student."
- B clicks **Register** on the web app.
- Fills in: `ayse@boun.edu.tr`, full name `Ayse Yilmaz`, password.
- Submits → redirected to login. Logs in.

**2:00 – 2:40 (B):** "First thing Ayse does is set up her mobility profile."
- B navigates to **Profile** tab.
- Sets mobility aid to **Electric Wheelchair**, toggles **Avoid stairs** on, sets max slope to **6%**.
- Saves. Profile card updates to show the preferences.

**2:40 – 3:20 (B):** "Now she saves her key campus locations."
- B opens **Saved Places**.
- Searches for "Kuzey Kampus Yurt" (North Campus Dormitory) → saves it.
- Searches for "ETA" (Faculty of Education) → saves it.
- Both appear in the saved places list.

**3:20 – 4:00 (B):** "Let's explore the map."
- B switches to the **Map** tab.
- Campus map loads with obstacle markers.
- B searches for "BM" (Computer Engineering building) using the search bar — map centers on it.
- B toggles **Show passive obstacles** to reveal decayed unverified reports in a different style.
- B: "Ayse can see 3 active obstacles near her faculty. Let's report a new one."

---

### 4:00 – 7:30 | Scenario 2: Reporting & Verification (C speaks, C drives mobile)

**4:00 – 4:30 (C):** "Now switching to the mobile experience. Ayse is on campus and spots a broken ramp."
- C shows the mobile app on a phone/emulator, already logged in as Ayse.

**4:30 – 5:30 (C):** "She creates a report."
- C taps the **Report** tab.
- Fills in: title "Broken ramp near BM building", category **Broken Ramp**, context **Outdoor**.
- Adds a photo from the gallery.
- Taps the map to set the obstacle location.
- Submits → success message.

**5:30 – 6:00 (C):** "The obstacle immediately appears on the map."
- C switches to the **Map** tab on mobile.
- The new obstacle marker is visible near BM building.
- C taps the marker → report detail screen opens showing the photo, description, and "Unverified" status.

**6:00 – 6:45 (C):** "Now, another community member Mehmet sees this and upvotes it."
- C switches to a **pre-loaded browser tab** already authenticated as Mehmet (web app).
- Mehmet navigates to the same obstacle on the map, opens the report detail.
- Clicks **Upvote**. The upvote count increments.
- C: "In our system, a report needs enough upvotes to become VERIFIED. We've pre-populated upvotes from other users so this vote pushes it over the threshold."

**6:45 – 7:15 (C):** "The report is now verified."
- The report detail now shows status **Verified**.
- C switches back to Ayse's mobile app.
- Opens **Notifications** tab → a notification appears: "Your report 'Broken ramp near BM building' has been verified."
- C taps the notification → it's marked as read.

**7:15 – 7:30 (C):** "This verification also increased Ayse's trust score — we'll see that reflected later."

---

### 7:30 – 10:30 | Scenario 3: Authority Resolution & Routing (D speaks)

**7:30 – 8:15 (D):** "Now the infrastructure authority gets involved."
- D opens a **pre-loaded browser tab** authenticated as the Authority user on the web app.
- D: "The authority can see verified reports that need attention."
- Navigates to the verified report for the broken ramp.
- Clicks **Resolve** → report status changes to RESOLVED_AWAITING_VALIDATION.

**8:15 – 8:45 (D):** "All stakeholders are notified."
- D switches to Ayse's mobile app → Notifications tab.
- A new notification: "Report 'Broken ramp near BM building' has been resolved."
- D: "Mehmet and all other upvoters also received this notification."

**8:45 – 10:00 (D):** "Now let's see how routing works with obstacles."
- D opens the web app as Ayse.
- Goes to the **Plan** / route planning screen.
- Sets origin: "Kuzey Kampus Yurt" (from saved places), destination: "BM".
- D: "Watch — the route avoids the area where an active obstacle was previously reported."
- Route displays on the map, showing a path that routes around known obstacles.
- D: "Now that the broken ramp is resolved, if we recalculate..."
- Recalculates route → the route now takes a more direct path through the ramp area.

**10:00 – 10:30 (D):** "The system integrates OSRM for real pedestrian routing with our obstacle data as penalties, giving mobility-impaired users the safest path."

---

### 10:30 – 12:30 | Scenario 4: Admin Moderation & Trust (A speaks, A drives web)

**10:30 – 11:15 (A):** "Not all reports are legitimate. Let's look at moderation."
- A opens a **pre-loaded tab** authenticated as the Admin user.
- Navigates to the **Moderation Queue**.
- Shows a spam report (pre-seeded): "asdfasdf" with nonsense description.
- A clicks **Delete as Malicious** → report is removed.
- A: "The reporter's trust score has been penalized."

**11:15 – 12:00 (A):** "Meanwhile, good contributors are rewarded."
- A switches to Ayse's profile (web app).
- Shows her trust score has increased from having a verified report.
- A: "Once a user exceeds the reputation threshold, they're automatically promoted to Trusted Contributor."
- Shows the **Trusted Contributor** badge on Ayse's profile card.
- A: "Trusted Contributors' reports carry more weight in the verification process."

**12:00 – 12:30 (A):** "This creates a self-sustaining ecosystem — good reports get verified faster, bad actors get penalized, and the map data stays reliable."

---

### 12:30 – 14:00 | Cross-Platform Recap (B speaks)

**12:30 – 13:15 (B):**
- B shows the web and mobile side by side (if possible).
- B: "Everything you've seen works across both platforms. The web app serves desktop users and the mobile app is for on-the-go reporting."
- Brief recap: "We demonstrated registration, mobility profiles, saved places, obstacle reporting with photos, community verification through upvotes, authority resolution, accessible routing, notifications, admin moderation, and the trust score system."

**13:15 – 14:00 (B):**
- B: "Under the hood: Django REST API with JWT auth, PostgreSQL on Supabase, OSRM for routing, Expo React Native for cross-platform mobile and web. The backend is deployed on Render, the web frontend on Vercel, and we have Android APK builds via EAS."

---

### 14:00 – 15:00 | Wrap-Up (A speaks)

- A: "AccessMap makes Bogazici campus more navigable for everyone with mobility challenges. Thank you."
- Ready for Q&A.

---

## Demo-Data Strategy

### User Accounts

| User | Email | Role | Purpose |
|------|-------|------|---------|
| Ayse Yilmaz | ayse@boun.edu.tr | REGISTERED_USER → TRUSTED_CONTRIBUTOR | Main protagonist, reporter |
| Mehmet Demir | mehmet@boun.edu.tr | REGISTERED_USER | Community verifier, upvoter |
| Campus Authority | authority@boun.edu.tr | INFRASTRUCTURE_AUTHORITY | Resolves reports |
| Admin | admin@boun.edu.tr | ADMINISTRATOR | Moderates content |
| Spam User | spammer@test.com | REGISTERED_USER | Submits a malicious report for moderation demo |
| Voter 1–5 | voter1@test.com – voter5@test.com | REGISTERED_USER | Pre-populated upvotes to bring reports near verification threshold |

### Pre-Populated Reports

| Report | Category | Location | Status | Purpose |
|--------|----------|----------|--------|---------|
| "Construction blocking wheelchair path" | ROAD_CONSTRUCTION | Near library | VERIFIED | Existing obstacle on map |
| "Elevator out of service — ETA building" | BROKEN_ELEVATOR | ETA building | VERIFIED | Indoor obstacle example |
| "Narrow sidewalk near cafeteria" | NARROW_SIDEWALK | South campus | UNVERIFIED | Shows unverified state |
| "Old pothole — fixed last month" | DAMAGED_SURFACE | Near gate | PASSIVE | Shows passive/decayed obstacle (toggle demo) |
| "asdfasdf" | OTHER | Random | UNVERIFIED | Malicious report for moderation demo |

### Pre-Populated Interactions

- Reports near BM building should have 5 pre-populated upvotes (from Voter 1–5) so that Mehmet's upvote during the demo pushes it to VERIFIED status.
- Ayse should have at least one previously verified report so her trust score is near the promotion threshold.

### Saved Places

- Pre-populate Ayse's saved places: "Kuzey Kampus Yurt" and "ETA" for the routing demo (or create them live during Scenario 1).

### Campus Data

- Run `seed_campus_locations` and `seed_campus_graph` management commands to populate the campus map with buildings, gates, and path edges.

---

## Role Assignments

| Role | Person | Responsibility |
|------|--------|----------------|
| **Presenter A** | _[fill in]_ | Introduction (0:00–1:30), Admin moderation (10:30–12:30), Wrap-up (14:00–15:00) |
| **Presenter B** | _[fill in]_ | Scenario 1 — web onboarding & map (1:30–4:00), Architecture recap (12:30–14:00) |
| **Presenter C** | _[fill in]_ | Scenario 2 — mobile reporting & verification (4:00–7:30) |
| **Presenter D** | _[fill in]_ | Scenario 3 — authority resolution & routing (7:30–10:30) |
| **Timekeeper** | _[fill in — assign to one of A/B/C/D]_ | Keeps a visible timer, signals at 12:00 and 14:00 |
| **Backup driver** | _[fill in]_ | Ready to take over screen sharing if primary presenter has tech issues |

---

## Backup Plan

| Failure | Mitigation |
|---------|------------|
| **Render backend is slow/cold-starts** | Hit the health endpoint (`/health/`) 5 minutes before the demo to warm up the server. Have a second warm-up request ready. |
| **Internet goes down** | Pre-record a 3-minute screen capture of the core flow (Scenarios 1–2) as a backup video. |
| **Mobile device/emulator fails** | Have the mobile screens pre-captured as screenshots. Switch to web-only demo — all features are accessible on web. |
| **A specific API call fails during demo** | Presenter acknowledges briefly ("Let me refresh") and retries once. If it fails again, move to the next scenario — do not debug live. |
| **Database is empty / seed data missing** | Run seed commands (`seed_campus_locations`, `seed_campus_graph`) and the data setup script at least 1 hour before the demo. Verify by opening the map. |
| **Photo upload fails** | Skip the photo step in the report creation — it's not critical to the narrative. |

---

## Pre-Demo Checklist

- [ ] All 6+ user accounts created on the deployed backend
- [ ] `seed_campus_locations` and `seed_campus_graph` commands executed
- [ ] 5 pre-populated reports with correct statuses seeded
- [ ] 5 upvotes pre-populated on the report Mehmet will verify
- [ ] Malicious report seeded for admin moderation demo
- [ ] Web app tabs pre-loaded and authenticated for: Ayse, Mehmet, Authority, Admin
- [ ] Mobile app logged in as Ayse
- [ ] Backend warmed up (hit `/health/` endpoint)
- [ ] Timer app ready
- [ ] Backup video recorded
- [ ] All presenters have rehearsed at least once
