Project Management & User Stories (DiagAuto — Private Fleet Tool)

This project was managed using an **Agile methodology** tailored for a solo developer, following a **Personal Scrum/Kanban** framework. I used **Jira** as my central project management tool to plan, track, and prioritize all development tasks across **2 execution cycles (Sprints)**.

## 👤 Solo Developer Role & Workflow

Operating as a single developer meant wearing multiple hats. I managed the entire lifecycle of the application, balancing product definition, software architecture, UI/UX design, and full-stack technical execution:

-   **Product Owner & Scrum Master:** Defined features, wrote user stories, prioritized the backlog, and unblocked technical dependencies.
-   **Frontend Developer:** Built the Angular 19 client application, managed reactive state with Signals, and handled user-scoped API integration.

## ⚙️ My Development Process

I broke the project down into **2 Sprints**. The primary goal was to build a secure, personal agenda and availability board with a strict dual-role permission system: Regular Users can only manage their own cars, while the Admin can oversee the global fleet status.

## Task Organization

Each feature was created as a main User Story in Jira and split into distinct frontend sub-tasks to organize my coding sessions:

* `DAF-xx` — Main User Story or Frontend Implementation ticket (views, Angular components, Signals state, HTTP services).
* `DAB-xx` — Backend story (endpoint, validation, persistence).

## 🎯 Sprint Goals

| Sprint   | Goal                                                                                                                                                                                                            | Epics Closed                                                              |
| -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| Sprint 1 | **User Authentication & Private Vehicle Registry**: Setup the private user signup/login system and the core vehicle database (CRUD) where all uploaded cars are strictly scoped to the logged-in user.              | User Authentication, Angular Routing, Private Vehicle Catalog, API Setup. |
| Sprint 2 | **Interactive Fault Schedule & Personal Agenda**: Implement the visual breakdown toggles (Healthy vs. Faulty), the agenda list view to filter cars by status, and quick-action modals to toggle averías on the fly. | Fault Status Agenda, Status Filters, Quick Status Modals.                 |

## 📝 User Stories Examples

Example 1: Frontend - Personal Fault Status Dashboard (Agenda View)

**The User Story:**  
*"As a registered owner, I want to see a visual agenda of my private vehicles color-coded by their breakdown status, so that I can instantly identify which of my cars are broken and need attention today."*

**Acceptance Criteria:**

-   **Given** that I am logged into my account, **when** I open the main dashboard, **then** I only see the vehicles that I have registered (privacy boundary).
-   **Given** one of my vehicles has an active fault, **when** viewing my agenda, **then** its card must display a **Red Warning Indicator** and a brief description of the issue.
-   **Given** a vehicle has no faults, **when** viewing my agenda, **then** it must display a **Green "Operational" Indicator**.
-   **Given** that I want to clean up my view, **when** I toggle the "Show Faulty Only" filter, **then** the agenda must instantly hide all my healthy cars.

**Frontend Sub-Tasks (Jira):**

-   Design the responsive `VehicleAgendaComponent` using Tailwind CSS to act as the owner's personal command center.
-   Implement an **Angular Signal** to store the user's vehicles and a `computed` Signal to handle real-time local filtering.
-   Create a reusable status badge component (`StatusBadgeComponent`) with green/red states.
-   Write Jasmine unit tests to ensure the computed filter correctly updates the UI without triggering extra API requests.

**How I Solved It:**  
I implemented a dashboard focused on data privacy and visual immediacy. The frontend fetches the vehicles from an endpoint that implicitly filters by the authenticated user session. Instead of making repeated API requests when filtering the agenda, the application loads the user's vehicles array into an **Angular Signal** (`myVehicles`). I then created a `computed()` Signal named `filteredVehicles` that automatically re-calculates whenever the owner toggles the "Show Faulty Only" filter. This approach guarantees instantaneous UI rendering and a smooth user experience.

Example 2: Frontend - Single-Click Fault Status Toggle

**The User Story:**  
*"As an owner, I want to change a vehicle's status directly from my agenda view when an issue is fixed or detected, so that my personal schedule stays updated instantly without changing pages."*

**Acceptance Criteria:**

-   **Given** that I am looking at my vehicle list on the agenda, **when** I click the "Toggle Fault Status" button on a car, **then** a quick confirmation dialog appears.
-   **Given** that I confirm the action, **when** the API updates successfully, **then** the vehicle card immediately flips its state (e.g., transitions from **Red/Faulty** to **Green/Operational**) seamlessly.

**Frontend Sub-Tasks (Jira):**

-   Create the `PATCH /api/v1/vehicles/:id/toggle-fault` endpoint connector in `VehicleService`.
-   Build a lightweight, accessible confirmation modal component.
-   Update the specific vehicle node inside the Angular Signal state upon a successful server response.

**How I Solved It:**  
To prevent full-page refreshes that disrupt the owner's workflow on the agenda, the status switch triggers an asynchronous network call via Angular's `HttpClient`. Upon a successful response, the local `myVehicles` Signal updates only the specific vehicle's `hasFault` boolean property. Because of Angular's reactive nature, the UI instantly shifts that specific card's theme from a red warning state to a clean green operational state automatically, providing a snappy experience for the user.