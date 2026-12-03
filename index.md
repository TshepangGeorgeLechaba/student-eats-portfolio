# Student Eats e-Portfolio

**Course:** Diploma in Information and Communication Technology (ICT) in Multimedia  
**Subject:** Project Presentation 3 (PRP370S / PRP372S)  
**Assessment:** Assessment 2 — Digital Portfolio (Project Presentation 3)  
**Institution:** Cape Peninsula University of Technology (CPUT)  
**Student Name:** Tshepang Lechaba  

---

## 📌 Project Overview
**Student Eats** is an Agile digital marketplace platform designed to connect CPUT residence food vendors with student buyers. The platform facilitates affordable meal ordering, real-time tracking, and residence delivery. 

This digital portfolio serves as a comprehensive **Portfolio of Evidence (PoE)** documenting our team's Agile workflows, social contracts, backlog prioritizing, sprint execution, and retrospectives.

---

## 🛠️ Technical Architecture & Stack
- **Frontend:** React, HTML5, CSS3, JavaScript (Vite)
- **Backend:** Node.js, Express API
- **Database:** MySQL
- **Agile Management Tools:** Trello (Kanban), GitHub Pages

---

## 🗂️ Portfolio Structure

1. 📜 **Section 1: Agile Team Charter** — Shared team purpose, core values, working agreements, and conflict protocol.
2. 📋 **Section 2: User Stories and Tasks** — End-user feature breakdowns (*As a... I want... So that...*) with developer tasks.
3. 🗃️ **Section 3: Product Backlog** — Prioritized list of all product features, bug fixes, and improvements.
4. 🏃 **Section 4: Sprint Backlog** — Real-time sprint task board, sprint goals, and task status tracking.
5. 📓 **Section 5: Agile Logbook** — Daily stand-up records, sprint planning notes, and retrospective logs.

---

# Section 1: Agile Team Charter

## 1. Evidence of Learning

> **Definition:** An Agile team charter is a living social contract created by the team at the start of a project. It sets out our shared purpose, team roles, working agreements, decision-making protocols, and Definition of Done (DoD) to align our daily execution and reduce friction.

### Project Overview: Student Eats
- **Project Goal:** Develop an organized online marketplace connecting student food vendors and buyers in CPUT housing and on campus to address informal residence selling and limited access to reasonably priced food.
- **Team Name:** Student Eats Dev Team
- **Team Members & Official Roles:**
  - **Tshepang George Lechaba:** Agile Lead *(Promotes Agile procedures, removes obstacles, guarantees team productivity)*
  - **Bradley Maelane:** Product Owner *(Creates platform features, manages documentation and content)*
  - **Lisakhanya Ndwandwa:** Designer *(Creates UI/UX, ensures platform accessibility and ease of use)*
  - **Luthando Ndlaku:** Developer *(Creates platform features, oversees content and documentation)*
  - **Thabo Dalisizwe Junior Tutu:** Tester / Presenter *(Evaluates system performance, updates stakeholders on developments)*

---

### Visual Evidence: Team Charter & Communication Agreement

![Agile Team Charter Document](./assets/team-charter-proof.png)
*Figure 1.1: Official signed Student Eats Agile Team Charter document and team working agreements.*

---

### Core Artifacts of Our Team Charter

#### A. Team Purpose & Success Definition
- **Mission:** To provide an organized digital platform where CPUT students can list, browse, and order homemade meals with designated pickup points across residences and campus.
- **Definition of Success:** Positive feedback from students and residence managers, consistent extra income for student vendors, and high active user engagement.

#### B. Ways of Working & Ceremonies (Kanban)
- **Agile Framework:** Kanban workflow.
- **Daily Stand-up:** 15 minutes daily to catch up on progress and flag any blockers.
- **Planning:** Weekly meetings to decide tasks and prioritize work.
- **Review & Demo:** Held at the end of meetings to showcase completed features and collect feedback.
- **Retrospective:** Held at the end of meetings to reflect on performance and identify process improvements.

#### C. Working Agreements & Communication Rules
- **Core Rules:** Show up prepared and on time, make decisions as a team, respect deadlines, give constructive feedback, and maintain honest, respectful communication.
- **Primary Channels:** 
  1. WhatsApp *(Quick daily communication & stand-ups)*
  2. Microsoft Teams *(Meetings & collaborative sessions)*
  3. Outlook *(Formal communication & project updates)*
- **Response Expectations:** Within 1–2 hours during working hours.
- **Decision-Making & Escalation:** Decisions made by consensus or team vote. If stuck, issues are escalated to Tshepang (Agile Lead) for resolution.

#### D. Definition of Done (DoD)
Work is strictly considered **"Done"** when:
1. Feature implementation is complete.
2. Design is finished and accepted.
3. Testing is executed and successful.
4. Documentation is updated.
5. Product Owner (Bradley) gives final approval for platform deployment.

#### E. Known Risks & Constraints
- **Known Risks:** Low student adoption, accommodation management restrictions, low seller participation.
- **Key Constraints:** Time constraints (academic workload), technical skill limitations, and internet/device access dependency.

---

## 2. Structured Reflection

### Reflecting on Team Alignment and Operational Rules

#### Situation
At the start of *Student Eats*, our five-person team had to build a marketplace for CPUT students and vendors while balancing academic workload, uneven technical skills, and limited time, all without shared rules for roles, communication, or what "finished" meant.

#### Task
As Agile Lead, I needed to help the team co-create a charter that defined our purpose, roles, communication channels, and Definition of Done so we could work with less friction from day one.

#### Action
To put this in place, we assigned clear roles across Agile Lead, Product Owner, Designer, Developer, and Tester/Presenter, chose WhatsApp for quick check-ins, Teams for meetings, and Outlook for formal updates with a one-to-two-hour response expectation, and wrote a five-point Definition of Done covering implementation, design, testing, documentation, and Product Owner approval. We also listed our risks and constraints honestly, including workload and skill gaps, and agreed that unresolved issues would escalate to me as Agile Lead.

#### Result
Because of that structure, miscommunication dropped and task handoffs between design, frontend, and backend stayed smooth. Nothing was marked complete until it had been tested and signed off by Bradley, and acknowledging our limits early kept our sprint scope realistic.

**Key lesson:** A social contract only works when the team agrees to it and actually follows it.

---

# Section 2: User Stories and Tasks

## 1. Evidence of Learning

> **Definition:** A user story in Agile describes a software feature from the perspective of the person using it (*As a... I want... So that...*). Breaking these stories into daily sub-tasks gives developers, designers, and testers a clear roadmap of what needs to be built and tested.

### Visual Evidence: Trello User Story Cards

![Trello User Stories and Acceptance Criteria](./assets/user-stories-trello.png)
*Figure 2.1: Trello cards showing user stories, acceptance criteria, and sub-task checklists.*

---

### Core User Stories & Task Breakdowns (Student Eats)

#### Story 1: Student Registration & Role Selection
- **User Story:** *As a CPUT student, I want to create an account using my university email address so that I can log in safely and order food or list my homemade meals.*
- **Acceptance Criteria:**
  - Email input must validate `@mycput.ac.za` or `@cput.ac.za` domain strings.
  - Passwords must be hashed securely before saving to the MySQL database.
  - Role selection flags must distinguish between `buyer` and `vendor` accounts.
- **Team Task Breakdown:**
  1. [Designer - Lisakhanya] Wireframe and layout the React registration screen UI.
  2. [Developer - Luthando / Tshepang] Create Express POST endpoint `/api/auth/register`.
  3. [Developer - Junior / Tshepang] Configure MySQL `users` table schema with role flags.
  4. [Tester - Junior] Test email domain validation and password length edge cases.

![Registration Page Interface](./assets/registration-page-screenshot.png)
*Figure 2.2: User Registration screen with CPUT email validation.*

---

#### Story 2: Marketplace Search & Residence Filtering
- **User Story:** *As a hungry student living in residence, I want to browse available homemade meals and filter by my building so I can quickly find food nearby.*
- **Acceptance Criteria:**
  - Render interactive meal cards displaying meal price, vendor name, and residence pickup location.
  - Filter listings dynamically based on residence dropdown selection (e.g., Freedom Square, Catsville).
- **Team Task Breakdown:**
  1. [Designer - Lisakhanya] Build responsive meal grid components and visual tags in React.
  2. [Developer - Luthando] Build Express GET endpoint `/api/products` with filter parameters.
  3. [Developer - Tshepang] Connect backend API responses to React state management.

![Marketplace Search and Filter Screenshot](./assets/marketplace-filter-screenshot.png)
*Figure 2.3: Student Eats marketplace meal discovery grid.*

---

#### Story 3: Cart Management & Pickup Checkout
- **User Story:** *As a buyer, I want to add meals to a shopping cart and pick my residence spot so I can confirm my order for pickup.*
- **Acceptance Criteria:**
  - Dynamic subtotal and total calculations when adding or removing items.
  - Checkout confirmation screen showing order summary, vendor details, and estimated pickup time.
- **Team Task Breakdown:**
  1. [Product Owner / Developer - Bradley] Design cart state logic and residence pickup selection.
  2. [Developer - Tshepang] Create Express POST endpoint `/api/orders` to persist order history.
  3. [Tester - Junior] Run end-to-end checkout flow checks to verify order data accuracy.

![Cart and Checkout Screenshot](./assets/checkout-page-screenshot.png)
*Figure 2.4: Shopping Cart and Checkout preview screen.*

---

## 2. Structured Reflection

### Reflecting on End-User Perspective and Feature Prioritization

#### Situation
Early in the project, we jumped straight into database tables and Express endpoints without clearly considering what CPUT students sitting in residence actually needed.

#### Task
I needed to help the team shift to a user-first approach by writing user stories with clear acceptance criteria and splitting them into tasks for each role.

#### Action
To do this, we wrote user stories in the *As a… I want… So that…* format covering registration, marketplace filtering, and cart checkout, and attached specific acceptance criteria such as validating `@mycput.ac.za` emails, hashing passwords, and filtering meals by residence. From there, we broke each story down by role so Lisakhanya wireframed the screens, Luthando and I built the API endpoints, and Junior wrote the test cases.

#### Result
As a result, the team stopped overlapping on work, and QA became much simpler because every story had clear criteria that Bradley could verify before signing off. Requiring university email addresses also built immediate trust between buyers and vendors on the platform.

**Key lesson:** Defining "done" before writing code saves time later.

---

# Section 3: Product Backlog

## 1. Evidence of Learning

> **Definition:** A product backlog is a single, prioritized list of every feature, fix, and task needed for the project. It gets updated continuously as priorities change and as the development team completes deliverables throughout the project lifecycle.

### Visual Evidence: Trello Product Backlog Board

![Trello Product Backlog Board](./assets/product-backlog-trello.png)
*Figure 3.1: Complete Product Backlog organized on Trello.*

---

### Student Eats Completed Backlog Table

We organized our Product Backlog on Trello using the MoSCoW method (Must have, Should have, Could have, Won't have), prioritizing core features for CPUT student buyers and vendors first. Every item in our product backlog has now been fully developed, tested, and marked as completed:

| Priority | Item ID | Feature / Module | User Story & Summary | Target Sprint | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Must Have** | PB-01 | Registration & Auth | Student CPUT email check, password encryption, role selection (`buyer`/`vendor`). | Sprint 4 & 5 | Completed |
| **Must Have** | PB-02 | Cart & Checkout | Shopping cart state, pickup residence selection, total price calculation. | Sprint 7 | Completed |
| **Must Have** | PB-03 | Vendor Dashboard | Seller screen to upload menu items, set prices, and update stock status. | Sprint 8 | Completed |
| **Should Have** | PB-04 | Marketplace Filter | Filter meal cards by residence venue and dietary preference. | Sprint 6 | Completed |
| **Should Have** | PB-05 | Order Status | Live order pipeline (`Placed` $\rightarrow$ `Preparing` $\rightarrow$ `Ready for Pickup`). | Sprint 7 | Completed |
| **Could Have** | PB-06 | System Docs & Testing | Final UI testing, bug fixes, and project documentation/slides. | Sprint 9 & 10 | Completed |

---

## 2. Structured Reflection

### Reflecting on Backlog Completion and Delivering the MVP

#### Situation
*Student Eats* had many possible features and a fixed deadline, and trying to build everything at once risked leaving us without a working product.

#### Task
The team needed to organize and prioritize the full backlog so that we delivered a working MVP first and used any remaining time on secondary features.

#### Action
To manage this, we built the backlog on Trello using the MoSCoW method, setting registration, cart and checkout, and the vendor dashboard as our **Must Haves**, the marketplace filter and order status tracking as **Should Haves**, and final testing and documentation as **Could Haves**. We also added technical chores, such as fixing CORS errors and setting up database tables, to the same backlog so backend work stayed visible alongside user-facing features.

#### Result
As a result, all six backlog items (PB-01 to PB-06) reached "Completed," and finishing our core features early left enough time for order tracking and documentation.

**Key lesson:** A backlog is a tool for accountability and realistic choices, and visible technical tasks help keep the backend healthy.

---

# Section 4: Sprint Backlog

## 1. Evidence of Learning

> **Definition:** A Sprint Backlog is an actionable plan created by developers during sprint planning. It breaks down larger features from the Product Backlog into specific, day-by-day tasks that the team commits to finishing during that sprint cycle.

### Our Sprint Backlogs in Action (Student Eats)

Below is the complete task breakdown and Trello evidence from our actual development workflow during Sprint 4 and Sprint 5:

#### Sprint 4: User Registration
- **Sprint Goal:** Build and test a complete registration flow so new student users can create accounts with their details.
- **Assigned Team Members:** Bradley Maelane (BM), Junior Tutu (JT), Luthando Ndlaku (LN), Tshepang Lechaba (TL)

![Sprint 4 Trello Card Details](./assets/sprint4-trello-card.png)
*Figure 4.1: Trello card breakdown for Sprint 4 (User Registration) showing 100% completion across Days 1–4.*

**Daily Breakdown & Tasks Completed:**
- **Day 1:**
  - [x] Create Registration page
  - [x] Add name field
  - [x] Add Email field
- **Day 2:**
  - [x] Add Password field
  - [x] Add residence selection
- **Day 3:**
  - [x] Create Users table
  - [x] Connect database
  - [x] Save user details
- **Day 4:**
  - [x] Test registration
  - [x] Fix bugs

---

#### Sprint 5: Login & User Authentication
- **Sprint Goal:** Allow registered students to log in securely, handle password recovery, and display clear feedback when errors happen.
- **Assigned Team Members:** Bradley Maelane (BM), Junior Tutu (JT), Luthando Ndlaku (LN), Tshepang Lechaba (TL)

![Sprint 5 Trello Card Details](./assets/sprint5-trello-card.png)
*Figure 4.2: Trello card breakdown for Sprint 5 (Login & User Authentication) showing 100% completion across Days 1–4.*

**Daily Breakdown & Tasks Completed:**
- **Day 1:**
  - [x] Create Login page
  - [x] Create Authentication flow
- **Day 2:**
  - [x] Validate login credentials
  - [x] Connect login to database
- **Day 3:**
  - [x] Add Forgot Password
  - [x] Display error messages
- **Day 4:**
  - [x] Test Login
  - [x] Resolve issues

---

## 2. Structured Reflection

### Reflecting on Daily Execution and Problem-Solving

#### Situation
Features like "User Registration" and "Login" initially felt too large to start, and without a clear daily plan, we risked uneven progress and a rush at the end of the cycle.

#### Task
For Sprints 4 and 5, we needed to turn each goal into small daily tasks that the whole team could track and finish within the sprint.

#### Action
To stay on pace, we broke each sprint into a four-day Trello checklist where everyone could see who was working on what. We covered the frontend fields and user flow on Days 1 and 2, handled the database connection alongside extras like Forgot Password and error messages on Day 3, and reserved Day 4 strictly for testing and bug fixing.

#### Result
Both sprints reached 100% completion, and reserving that final day for testing in Sprint 5 caught missing error feedback when a user entered the wrong password, allowing us to fix it before moving on.

**Key lesson:** Steady pacing and a dedicated testing day reduce last-minute stress, and small checkboxes remove the "what do I do next?" problem.

---

# Section 5: Agile Logbook

## 1. Evidence of Learning

> **Definition:** An Agile Logbook is a tracking tool used by project managers and development teams to record daily stand-ups, sprint plans, retrospective notes, identified blockers, and continuous process improvements.

### Visual Evidence: Daily Stand-Up Logs & Retrospective Notes

![Agile Logbook Notes](./assets/agile-logbook-notes.png)
*Figure 5.1: Excerpt from team stand-up logs and sprint retrospective meeting notes (October 2026).*

---

### Sample Sprint Logbook & Retrospective Entries (Student Eats)

Below are representative excerpts from our team's Agile Logbook documenting daily stand-up logs, technical blockers, and sprint retrospective reflections:

#### Log Entry 1: Daily Stand-up Notes
- **Date:** 12 October 2026
- **Attendees:** Tshepang Lechaba, Bradley Maelane, Junior Tutu, Luthando Ndlaku
- **Progress Updates:**
  - *Tshepang (Project Manager / Full-Stack):* Configured MySQL database tables for user roles and built Express registration endpoints.
  - *Bradley (Frontend Lead):* Completed React UI layout and form validation for the user registration screen.
  - *Junior (Backend Lead):* Set up database connection pool and environment configuration variables.
  - *Luthando (QA Lead):* Drafted unit test cases for CPUT email domain validation (`@mycput.ac.za`).
- **Blockers Identified:** CORS policy errors when attempting to connect the React frontend (running on Vite port 5173) to the Express backend (running on port 5000).
- **Resolution:** Updated Express middleware configuration using `cors()` and established standard environment variable files (`.env`).

#### Log Entry 2: Sprint Retrospective Summary
- **Date:** 19 October 2026
- **Sprint Reviewed:** Sprint 6 & 8 (Marketplace Development & Seller Dashboard)
- **What Went Well:** Frontend React component designs were delivered ahead of schedule and aligned cleanly with wireframe layouts.
- **What Could Be Improved:** Unclear REST API query parameters led to minor delays during frontend-backend endpoint integration.
- **Action Items for Next Sprint:** Establish clear API route parameters and payload contracts before starting frontend API integration hooks.

---

## 2. Structured Reflection

### Reflecting on Retrospectives and Continuous Improvement

#### Situation
During development we hit technical blockers, including CORS errors between the React frontend on port 5173 and the Express backend on port 5000, and in Sprints 6 and 8 unclear API parameters slowed down integration. Without a written record, those problems could easily have been repeated or forgotten across sprints.

#### Task
We needed a reliable way to record daily progress, flag blockers early, and use retrospectives to improve how we worked.

#### Action
To stay on top of this, we kept a logbook of our daily stand-ups and retrospectives. On 12 October 2026, we logged the CORS blocker and resolved it using the `cors()` middleware alongside standard `.env` files, and in our 19 October retrospective we noted that while frontend designs were ahead of schedule, unclear API query parameters caused integration delays. From that review, we set an action item to agree on API routes and payload contracts before starting frontend integration.

#### Result
Because we tracked these sessions consistently, blockers were raised and fixed quickly instead of stalling progress for days, and our frontend-to-backend integration ran much more smoothly. The logbook also doubled as a troubleshooting reference that sped up debugging in later sprints.

**Key lesson:** Reflective practice turns mistakes into process improvements.
