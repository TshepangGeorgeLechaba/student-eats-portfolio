# Section 2: User Stories and Tasks

---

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

#### ⭐ Situation
 
Early in the project, we jumped straight into database tables and Express endpoints without clearly considering what CPUT students sitting in residence actually needed.
 
#### 🎯 Task
 
I needed to help the team shift to a user-first approach by writing user stories with acceptance criteria and splitting them into tasks for each role.
 
#### 🛠️ Action
 
- Wrote user stories in the *As a… I want… So that…* format for registration, marketplace filtering, and cart checkout.
- Added acceptance criteria to each story, such as validating `@mycput.ac.za` emails, hashing passwords, and filtering meals by residence.
- Split each story into tasks for the designer, developers, and tester.
- Divided the work by role: Lisakhanya wireframed the screens, Luthando and I built the API endpoints, and Junior wrote the test cases.
 
#### ✅ Result
 
The team stopped overlapping on work, and QA became simpler because every story had clear criteria. Bradley could sign off against those criteria. Requiring university emails also built trust between buyers and vendors.
 
**Key lesson:** Defining "done" before writing code saves time later.
 
