# Meeting Notes — ORYN Campus Hub

*Recorded by:* Medhani Niwoda (Project Manager)  
*Module:* 5CS024 | *Sprint:* 1

> All stand-up meetings, planning sessions, and retrospectives are recorded here. This serves as the official team communication log for Sprint 1.

---

## 📅 Sprint 1 — Kick-off Meeting

*Date:* [Insert date]  
*Attendees:* Medhani, Pulindu, Saduni, Dewmi, Udara, Ginuka  
*Platform:* [In-person / WhatsApp / Basecamp]

### Agenda
1. Agree on project scope for Sprint 1
2. Assign roles and responsibilities
3. Set up tools (GitHub, Jira, Trello, Basecamp)
4. Agree on Git branching strategy

### Decisions Made
- ✅ MVP scope: Registration API + Login UI + Booking UI + core pages
- ✅ Backend: Node.js + Express + MySQL
- ✅ Frontend: Vanilla HTML/CSS/JS
- ✅ Branching strategy: main → dev → feature/[name]
- ✅ Communication: Basecamp for formal updates, WhatsApp for quick messages
- ✅ Task tracking: Jira for sprint management, Trello for daily Kanban

### Action Items
| Action | Owner | Due |
|--------|-------|-----|
| Set up GitHub repository | Medhani | [date] |
| Set up Jira sprint board | Medhani | [date] |
| Design MySQL schema | Udara | [date] |
| Set up Node.js server | Pulindu | [date] |
| Begin Register.html page | Saduni | [date] |
| Draft requirements doc | Ginuka | [date] |

---

## 📅 Week 1 — Stand-up

*Date:* [Insert date]  
*Attendees:* All members  
*Duration:* 15 minutes

### What did everyone do?
| Member | Update |
|--------|--------|
| Medhani | Set up GitHub repo, created Jira board, distributed tasks |
| Pulindu | Installed Node.js, set up Express server skeleton |
| Saduni | Started Register.html page structure |
| Dewmi | Reviewed project requirements, prepared test cases |
| Udara | Designed initial MySQL schema for students table |
| Ginuka | Completed user stories and requirements document |

### Blockers
- Pulindu: CORS issue when frontend tries to call backend → *Resolution:* Install cors npm package (resolved same day)

### Decisions
- Agreed on API field names for /register endpoint (see [API Documentation](API-Documentation))

---

## 📅 Week 2 — Stand-up

*Date:* [Insert date]  
*Attendees:* All members  
*Duration:* 15 minutes

### Updates
| Member | Update |
|--------|--------|
| Medhani | Updated Trello board, sent Google Form check-in, monitored GitHub PRs |
| Pulindu | Completed /register endpoint — tested with Postman ✅ |
| Saduni | Register.html, student-login.html, Booking.html complete |
| Dewmi | Tested registration flow end-to-end — found 2 bugs |
| Udara | Finalised students table schema, added UNIQUE constraints |
| Ginuka | Updated business requirements based on team feedback |

### Bugs Found (Dewmi — QA)
| Bug ID | Description | Status |
|--------|-------------|--------|
| BUG-01 | Registration form submits with empty fields | Fixed by Pulindu |
| BUG-02 | Duplicate username causes server crash (no error message) | Fixed by Pulindu |

### Decisions
- Agreed to freeze MVP scope — Marketplace, Rewards, Careers deferred to Sprint 2 backlog
- GitHub Issues created for BUG-01 and BUG-02

---

## 📅 Week 3 — Stand-up

*Date:* [Insert date]  
*Attendees:* All members  
*Duration:* 15 minutes

### Updates
| Member | Update |
|--------|--------|
| Medhani | Resolved scope creep discussion — confirmed Sprint 1 freeze list |
| Pulindu | Bug fixes complete, server stable with connection pooling |
| Saduni | All 16 HTML pages complete and linked from home.html |
| Dewmi | Final QA pass complete — all critical bugs resolved |
| Udara | Database tested with 10 registration records |
| Ginuka | Completed MVP pitch narrative for video |

### Blockers
- None this week

---

## 📅 Sprint 1 — Retrospective

*Date:* [Insert date]  
*Attendees:* All members  
*Format:* Start / Stop / Continue

### 🟢 Continue (What worked well)
- Daily stand-ups kept everyone aligned
- Basecamp for formal decisions was effective
- GitHub Issues for bug tracking worked well
- Clear role separation meant no overlap

### 🔴 Stop (What didn't work)
- Running parallel Trello and Jira boards — caused duplication
- Committing directly to main branch (happened twice early on)
- Informal WhatsApp-only decisions that weren't documented

### 🔵 Start (What to try in Sprint 2)
- Single task management tool (Jira only)
- Mandatory PR review before merging
- Definition of Done checklist per task
- Automated testing (Jest + Supertest)

### Sprint 2 Goals Agreed
1. JWT authentication + bcrypt password hashing
2. Booking API (POST + GET endpoints)
3. Student dashboard
4. Automated test suite

---

## 📊 Google Forms Check-in Summary (Week 2)

Responses collected via weekly Google Form — sent by Medhani Niwoda

| Member | Progress (1–5) | Blockers | Availability next week |
|--------|---------------|----------|----------------------|
| Pulindu | 4 | CORS (resolved) | Full |
| Saduni | 5 | None | Full |
| Dewmi | 4 | Waiting for backend | Full |
| Udara | 5 | None | Full |
| Ginuka | 4 | None | Partial (exam week) |

---

All meeting notes maintained by: Medhani Niwoda (Project Manager) 