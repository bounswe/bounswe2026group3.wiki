
This page documents the dynamic behavior of the **Neighborhood Accessibility Mapper** system. Each section below represents a core use case scenario modeled using UML Sequence Diagrams.

The diagrams illustrate the interaction between **Actors** (Users, Admins) and **System Components** (Objects, Services), focusing on the message flow and focus of control.

---

## 1. User Registration & Profile Creation

---

## 2. Route Calculation with Accessibility Filters
<img width="1205" height="1047" alt="image" src="https://github.com/user-attachments/assets/7911f4ff-64c9-404a-8752-46481997f4a1" />


### Refinement Notes & Assumptions

* **Constructor Definition:** The Sequence Diagram depicts the instantiation of `RouteRequest` using a `create(origin, destination)` message. The Class Diagram should be updated to include a constructor method: `+RouteRequest(origin: GeoPoint, destination: GeoPoint)`.
* **User-Profile Access:** `RouteRequest` requires access to the user's `MobilityProfile` to apply accessibility filters. We assumed `RegisteredUser` has a public accessor method like `+getMobilityProfile()`, which is currently implied but not explicitly defined in the Class Diagram interactions.
* **Search & Pin Return Values:** The `search()` and `dropPin()` methods in `MapView` are shown returning specific coordinate objects (`destination_point`, `origin_point`) to be used as inputs for the route request.
* **Internal Logic Abstraction:** The `calculate()` method logic is visualized using self-calls (`checkAccessibility`, `excludePathSegment`) to represent the internal filtering algorithms required by SRS 1.2.2. These should be considered as private helper methods within the `RouteRequest` class logic.
* **Database Abstraction:** Since no specific "Service" or "DAO" classes exist in the Class Diagram, a generic `Database` lifeline is used to represent the retrieval of `ObstacleReport` objects. `RouteRequest` acts as the controller managing this data retrieval.

---

## 3. Submitting a New Obstacle Report

---

## 4. Community Verification (Upvoting Logic)
<img width="1049" height="661" alt="image" src="https://github.com/user-attachments/assets/a38dd833-62ad-4f11-b83b-1ca4fc234107" />

---

## 5. Authority Issue Resolution
<img width="1114" height="920" alt="image" src="https://github.com/user-attachments/assets/01105f0d-a176-4f9b-b620-43c8a541227b" />


---

## 6. Admin Moderation & User Banning

---

## 7. Trust Score Update & Badge Awarding

<img width="1338" height="1502" alt="image" src="https://github.com/user-attachments/assets/834b8cd3-a98b-4ae0-9209-38468864235a" />

### Refinement Notes

* **RegisteredUser.incrementTrustScore()** — New method. The class diagram defines trustScore : Integer as an attribute but has no dedicated method to modify it. This method encapsulates the trust score increment logic.
* **Database lifeline** — Added to explicitly represent persistence operations. Not modeled in the class diagram but necessary to show where state changes (status, trustScore, badge, notifications) are committed.

