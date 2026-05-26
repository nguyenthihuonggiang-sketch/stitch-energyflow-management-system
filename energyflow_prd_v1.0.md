# PRD EnergyFlow v1.0 — Full Specification

## EnergyFlow: Work smarter with your energy, not against it.

**Platform:** Web App (Desktop-first)
**Target User:** Knowledge Workers (Dev, Designer, PM)
**Status:** Ready for Stakeholder Review

---

### SECTION 1: Overview & Goals
**Problem:** Knowledge workers struggle to match task difficulty with their fluctuating mental energy, leading to evening burnout and procrastination.
**Goals:**
- Reduce wasted time by 40%.
- Achieve 70% check-in habit.
- Increase completion of 'High Energy' tasks.

### SECTION 2: User Stories
1. **Daily Energy Check-in:** Log energy in <10s to get recommendations.
2. **Task Creation:** Tag tasks with High/Medium/Low energy requirements.
3. **Smart Queue:** View top 7 tasks curated by current energy & urgency.
4. **Task Completion:** Mark done with quick micro-feedback on actual energy used.
5. **Insights:** Review productivity patterns and streaks.

### SECTION 3: Functional Requirements
- **Must-have:** Energy Check-in, Task CRUD, Smart Queue Algorithm, Completion Flow, Basic History, Email Auth.
- **Should-have:** Energy History Log, Estimated Time, Deadline Reminders, Dark Mode, Google Auth.

### SECTION 4: Smart Queue Algorithm (Scoring)
- **Energy Match:** Perfect (+3), 1-level diff (+1), Mismatch (0, dimmed).
- **Urgency:** <24h (+2), 24-72h (+1).
- **Type Bonus:** Deep Work + High Energy (+1), Admin + Low Energy (+1).

### SECTION 5: Technical & UI/UX
- **Stack:** React + TS + Vite (FE), Node.js + Fastify (BE), PostgreSQL + Redis (DB).
- **Style:** Deep Forest Green (#2D6A4F), Mint Green (#52B788), Warm Amber (#F4A261).
- **Personality:** Calm, Intelligent, Empowering, Professional, Fast.
