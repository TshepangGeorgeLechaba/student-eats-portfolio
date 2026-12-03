# Section 5: Agile Logbook

---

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

#### ⭐ Situation
 
During development we hit technical blockers, including CORS errors between the React frontend (port 5173) and the Express backend (port 5000). In Sprints 6 and 8, unclear API parameters also slowed integration. Without a record, these problems could have been repeated or forgotten.
 
#### 🎯 Task
 
We needed a reliable way to record daily progress, flag blockers, and use retrospectives to improve how we worked.
 
#### 🛠️ Action
 
- Kept a logbook of daily stand-ups and retrospectives.
- Logged the CORS blocker on 12 October 2026 and resolved it with the `cors()` middleware and standard `.env` files.
- Noted in the 19 October retrospective that frontend designs were ahead of schedule but unclear API query parameters caused delays.
- Set an action item to agree on API routes and payload contracts before frontend integration starts.
 
#### ✅ Result
 
Blockers were raised and fixed quickly instead of stalling progress for days, and our API integration improved. The logbook also became a knowledge base that sped up troubleshooting in later sprints.
 
**Key lesson:** Reflective practice turns mistakes into process improvements.
 
