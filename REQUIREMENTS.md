# Communication Skills Tracker — Product Requirements Document (PRD)

## 1. Product Overview
A single-page HTML application to help users improve communication skills by tracking **Reading**, **Writing**, and **Speaking** practice against personal goals. No backend required — all data stored in browser localStorage.

---

## 2. Problem Statement
People who want to improve their communication skills often lack a simple way to:
- Set structured goals per skill area
- Track time spent practicing consistently
- Visualize progress to stay motivated

---

## 3. Goals & Success Metrics

| Goal | Metric |
|------|--------|
| Users can set and track skill goals | Goal is saved and displayed accurately |
| Users log sessions in under 30 seconds | Minimal form fields, fast interaction |
| Progress persists across sessions | Data survives browser close/reopen |
| Users feel motivated | Progress bars and % complete visible at a glance |

---

## 4. User Stories

- As a user, I want to **set hour goals** for Reading, Writing, and Speaking so I know what I'm working toward
- As a user, I want to **log a practice session** with skill, date, duration, and notes
- As a user, I want to **see my progress** as a visual bar against my goal
- As a user, I want to **review my session history** so I can reflect on my practice
- As a user, I want to **delete a session** if I made an error
- As a user, I want to **reset all data** if I want to start fresh

---

## 5. Features & Prioritization

### P0 — Must Have (MVP)
| # | Feature | Description |
|---|---------|-------------|
| 1 | Goal Setting | Set target hours for Reading, Writing, Speaking |
| 2 | Log Session | Log skill type, date, duration (hrs/mins), notes |
| 3 | Progress Dashboard | Progress bars showing hours done vs. goal per skill |
| 4 | Session History | List of all logged sessions with delete option |
| 5 | localStorage Persistence | Data survives page refresh and browser close |

### P1 — Should Have (Post-MVP)
| # | Feature | Description |
|---|---------|-------------|
| 6 | Filter History | Filter sessions by skill type or date range |
| 7 | Summary Stats | Total hours, % complete, hours remaining per skill |
| 8 | Color-coded Progress | Red / Yellow / Green based on % goal completion |
| 9 | Reset All | Clear all data with confirmation prompt |

### P2 — Nice to Have (Future)
| # | Feature | Description |
|---|---------|-------------|
| 10 | Weekly Chart | Bar chart of hours practiced per week |
| 11 | Streak Tracking | Count consecutive days practiced |
| 12 | CSV Export | Download session history as CSV |
| 13 | Dark Mode | Toggle light/dark theme |

---

## 6. UI Layout

```
+------------------------------------------------------+
|         Communication Skills Tracker                 |
+------------------------------------------------------+
|  SET GOALS                                           |
|  Reading: [__] hrs   Writing: [__] hrs               |
|  Speaking: [__] hrs            [Save Goals]          |
+------------------------------------------------------+
|  PROGRESS DASHBOARD                                  |
|  Reading  [==========>       ] 65%  6.5/10 hrs       |
|  Writing  [=====>            ] 40%  2/5 hrs          |
|  Speaking [===============>  ] 90%  4.5/5 hrs        |
+------------------------------------------------------+
|  LOG A SESSION                                       |
|  Skill: [Dropdown]  Date: [Date Picker]              |
|  Duration: [__] hrs  [__] mins                       |
|  Notes: [__________________________]  [Log Session]  |
+------------------------------------------------------+
|  SESSION HISTORY                  [Filter by: ___]   |
|  Date       | Skill    | Duration | Notes  | Delete  |
|  2026-03-10 | Reading  | 1.5 hrs  | Book   | [x]     |
|  2026-03-09 | Speaking | 0.5 hrs  | Call   | [x]     |
+------------------------------------------------------+
```

---

## 7. Technical Specs

| Item | Detail |
|------|--------|
| Technology | HTML5, CSS3, Vanilla JavaScript |
| Data Storage | localStorage |
| Dependencies | None |
| Deployment | Local file or GitHub Pages |
| Browser Support | Chrome, Firefox, Edge (modern versions) |

---

## 8. Roadmap

### Phase 1 — MVP (Week 1)
- [x] Define requirements
- [ ] Build HTML structure and CSS styling
- [ ] Implement goal setting with localStorage
- [ ] Implement session logging
- [ ] Build progress dashboard with progress bars
- [ ] Build session history table with delete
- [ ] Test end-to-end in browser

### Phase 2 — Enhanced (Week 2)
- [ ] Add filter by skill and date range
- [ ] Add color-coded progress bars
- [ ] Add summary stats cards
- [ ] Add reset all with confirmation
- [ ] Deploy to GitHub Pages

### Phase 3 — Future (Week 3+)
- [ ] Weekly chart visualization
- [ ] Streak tracking
- [ ] CSV export
- [ ] Dark mode toggle

---

## 9. Out of Scope (v1)
- User authentication
- Backend / database
- Mobile native app
- Push notifications / reminders
- Social sharing

---

## 10. Risks & Mitigations

| Risk | Mitigation |
|------|-----------|
| localStorage cleared by browser | Warn user; add CSV export in v2 |
| Data lost on device change | Out of scope for v1 |
| Complex UI overwhelming user | Keep it minimal, 3 sections only |
