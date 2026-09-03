# Sprint 1 – Deliverable Report

**Group 11 · ISIS-3510: Construcción de Aplicaciones Móviles · Universidad de los Andes**

This page is the consolidated Sprint 1 report. It describes the selected problem, the proposed solution **ParchApp**, its revenue model and value proposition, and the Context Canvas. The remaining artifacts are on their own pages, linked from the compliance table below.

See [[Sprint 1: Activity Description]] for the full assignment requirements.

## Team

| Sub-team | Members | Focus |
|---|---|---|
| 📱 Flutter | Gabriel Polania, Gabriel Pinto, Jhon Vega | Mobile app frontend & UI/UX |
| ☕ Java | Juan David Guzmán, Tatiana Pérez, David Alfonso Pérez | Native logic / backend architecture |

## Requirement compliance

| # | Requirement | Minimum (group of 6) | Delivered | Where |
|---|---|---|---|---|
| 1 | Problem, solution, revenue model, value proposition | — | ✔ | This page |
| 2 | PAS | 12 | **14** | [[Micro Sprint 4 – Integrating Analytics]] |
| 3 | Context Canvas | Full MS3-O1 template | ✔ | This page |
| 4 | Personas | 3 prospective + 1 analytics | **3 + 1** | [[Micro Sprint 3– Defining a solution]] · [[Micro Sprint 4 – Integrating Analytics]] |
| 5 | Empathy maps | 4 | **6** | [[Micro Sprint 3– Defining a solution]] |
| 6 | Business questions | 14, typed | **14** | [[Sprint 1: Business Questions and VD Map]] |
| 7 | VD Map | All 14 BQs | ✔ | [[Sprint 1: Business Questions and VD Map]] |
| 8 | Functional scenarios | 12 | **12** | [[Sprint 1: Functional and Quality Scenarios]] |
| 9 | Quality scenarios | 12 | **12** | [[Sprint 1: Functional and Quality Scenarios]] |

Research evidence supporting all of the above — interviews, What/How/Why/Who analyses, journey maps, brainstorming and idea selection — is documented in [[Micro Sprint 02 – Design Thinking]] and [[Micro Sprint 3– Defining a solution]].

---

## 1. Selected Problem

> **University students experience significant difficulties organizing group activities because identifying mutually available time slots is time-consuming and inefficient.** The fragmentation of schedules across lectures, commutes from neighbouring municipalities, study sessions and personal obligations leads to communication delays, reduced group productivity and decision fatigue.

The problem was selected from four candidates (group coordination, second-hand clothing, recycling points, content centralization) after validation interviews conducted under a Human-Centered Design methodology. Group coordination was retained because it affected every interviewee, produced the most consistent pain points across independent interviews, and was feasible within the scope of the project.

### What the research established

Five interviews across the empathy stage converged on findings that reframed our initial hypothesis. We assumed the problem was schedule misalignment. It is not — or not only.

| Finding | Evidence |
|---|---|
| **Availability is only one input to the decision.** Students weigh fatigue, transport, motivation, budget and academic load before agreeing to a plan. | Mariana (Medicine, 4th sem.); Laura (Environmental Eng., 5th sem.) |
| **Communication tools enable conversation, not coordination.** Plans are proposed in WhatsApp, where details get buried and simple decisions stretch past 48 hours. | All three Problem 1 interviews |
| **The organizing burden falls on one person.** A single member researches venues, times, food and parking, context-switching between 3+ apps, then pastes plain-text summaries into the chat. | Laura — "group mom" role; Felipe (Industrial Eng., 8th sem.) |
| **Transport asymmetry breaks plans at execution.** Non-drivers cancel on discovering 1h+ transit journeys; drivers lose 15–20 minutes searching for parking on arrival. | Laura; Gabriel Pinto's commuting analysis |
| **Individual scheduling is solved; collaborative scheduling is not.** Students maintain effective personal calendars but share nothing, so every coordination cycle restarts from zero. | Felipe |
| **Advance notice drives participation.** Students join plans scheduled ahead far more reliably than spontaneous ones. | Mariana |

---
## 2. Proposed Solution — ParchApp

**ParchApp** is a mobile application that centralizes the coordination of group activities among university students, replacing fragmented messaging and manual schedule comparison with a single flow: compare availability, propose, decide, confirm.

The four core features were selected by dot voting on an Innovation vs. Difficulty matrix during MS2, all from the *Most Likely to Delight* quadrant:

1. **Dedicated mobile availability solution** — a container for group coordination outside cluttered chat threads.
2. **Privacy-preserving calendar sync** — automatic detection of overlapping free blocks without exposing private event details.
3. **Quick voting with auto-lock** — date, time and place finalize themselves once the majority agrees.
4. **Agent-assisted activity creation** — generated activity drafts and binary join/skip invitations, removing organizer burnout.

### Modules

| Module | Responsibility |
|---|---|
| User & Preferences Engine | Profiles, recurring availability windows, privacy controls, notification parameters |
| Friend & Group Management | Relationships, groups, quorum configuration |
| Availability Engine | Calendar intersection, ranked common-slot computation |
| Event & Task Hub | Activity creation, invitations, responses, shared task board |
| Coordination & Matching Service | Optimal-slot recommendation, reminders, auto-confirmation |
| Analytics Engine | Telemetry, feature and behavioural analysis (see the VD Map page) |

### Technical layers

The application works across four layers. The **front-end** renders a visual calendar in which common free slots appear after comparing participants' schedules. Selecting a slot issues an API call to the **front interface layer**, which registers the vote and forwards it to the **backend**, where the availability engine computes optimal meeting times across all participants. The **data layer** persists the result and receives continuous schedule updates through Calendar API integrations (Google Calendar, Outlook). When an activity is viewed, the app additionally queries a Maps API for estimated travel time and nearby parking availability.

### Workflows

Four workflows are documented in detail in [[Micro Sprint 3– Defining a solution]]: **create an activity**, **respond to an activity**, **voting and confirmation**, and **compare a friend's schedule**. Each is expressed as concrete functional scenarios on the scenarios page.

---

## 3. Revenue Model

ParchApp is **free for individual students**. Charging students directly would suppress the network density the product depends on, and our interviews described a consistently budget-conscious population. Revenue comes from four tiers.

### 3.1 Freemium — ParchApp Plus (B2C)

The free tier covers everything needed to coordinate: unlimited groups, calendar sync, ranked suggestions, voting, auto-lock, basic transport estimates. **Plus** adds convenience rather than gating coordination:

- Multiple calendar accounts synced simultaneously (personal + university + work)
- Extended availability horizon beyond eight weeks
- Recurring activity templates
- Advanced preference rules (preferred hours, minimum notice, maximum travel time)
- Personal coordination statistics

*Rationale:* these features serve the organizer archetype — Felipe's profile — the segment with both the strongest pain and the highest willingness to pay. Nothing in the free tier is degraded to manufacture demand.

### 3.2 Organisation accounts (B2B, campus)

Paid seats for student organisations, clubs, sports teams and faculty programmes: multi-group dashboards, recurring event series, attendance history and export, branded event pages, role-based coordination. Priced per organisation per semester, aligned to how student groups actually receive budget.

### 3.3 Aggregated insights (B2B, institutional)

The data product defined by BQ11 and BQ12: anonymised, threshold-suppressed reports on when and where student activity concentrates, and which routes make plans fragile. Sold to universities and campus service providers.

**Constraints, stated as product policy:**

- No personal calendar content is ever available for sale, because none is stored.
- Reporting is aggregate only, with a minimum-count threshold per cell.
- No individual-level data is ever transferred to a third party.
- Users are told at onboarding what is aggregated, and can opt out without losing any coordination feature.

Our Problem 4 interview showed a user evaluating an application's data-handling policy, security measures and encryption before granting access. A revenue stream that quietly contradicted the privacy promise would destroy the trust the product runs on, so the constraint is architectural: **the data required to violate it does not exist in our stores.**

### 3.4 Contextual venue partnerships (opt-in, later stage)

When a group is choosing a venue, partner establishments near the confirmed area may appear as suggestions with group offers — clearly labelled as sponsored, ranked below organic results, never injected into confirmed plans, disableable in settings. Deferred until the user base makes it meaningful.

### Rollout

| Stage | Focus | Active revenue |
|---|---|---|
| Pilot (Semester 1) | Uniandes; adoption and retention | None, deliberately |
| Growth (Semester 2–3) | Multi-campus Bogotá | Plus, organisation accounts |
| Scale | Institutional partnerships | + aggregated insights |
| Mature | Ecosystem | + venue partnerships |

---
## 4. Value Proposition

> **ParchApp turns group coordination from a two-day negotiation into a two-tap decision.**

Students do not fail to meet because they lack interest. They fail because the **cost of coordinating exceeds the value of the plan**. ParchApp attacks that coordination cost directly, rather than improving the conversation around it.

### For the participant

- **Your calendar stays private.** Free/busy blocks are shared; titles, locations and attendees never leave your device as content. This answers the behaviour our research documented directly — students cropping calendar screenshots, or creating artificial busy blocks, rather than exposing a real calendar.
- **You answer one question, once.** Join or skip. No scrolling back through a thread to find what was decided.
- **You know the real cost before you commit.** Travel time from *your* origin by *your* transport mode, and parking near the venue — visible before you accept, not discovered on the day.

### For the organizer

- **No manual schedule cross-referencing.** The engine proposes ranked times that already work for the group.
- **No chasing people.** Response status is visible, reminders are automatic and capped, and the plan locks itself at quorum.
- **No unpaid project management.** Tasks are assigned and tracked on a shared board instead of living in one person's head.

### Why the alternatives fall short

| Alternative | Limitation |
|---|---|
| WhatsApp group chat | Communication without coordination. Details get buried; polls are flat and lack context. |
| Shared Google Calendar | Manual upkeep, and it exposes private event details — the exact barrier that stops adoption. |
| When2meet / Doodle | Manual availability entry every time, no persistent group, no transport or budget context, not mobile-native. |
| Availability spreadsheet | Highest friction; degrades as soon as one member stops updating it. |

None combines **persistent privacy-safe availability**, **automatic ranked suggestions**, and **per-participant transport reality** in one mobile flow. That combination is our defensible position.

---

## 5. Context Canvas

> ⚠️ **TODO for the team:** paste the Miro board link here and embed a rendered image of the board beneath this section, so the canvas is legible without leaving the wiki.

### Demographic trends

Colombia's higher-education population is concentrated in Bogotá, and a substantial share of students commute from surrounding municipalities — Chía, Cajicá, Soacha, La Calera — with journeys frequently exceeding an hour each way. Universities are largely commuter campuses rather than residential ones, so unstructured shared time is scarce and must be actively coordinated. The cohort is smartphone-first, WhatsApp-native and price-sensitive.

### Rules and regulations

- **Ley 1581 de 2012 (Habeas Data, Colombia)** governs personal data processing: explicit informed consent, purpose limitation, and rights to know, update and delete. Calendar and location data fall squarely within it.
- **GDPR** applies to exchange and EU-resident users, and sets the higher bar we design to.
- **Platform policy:** Google Calendar and Microsoft Graph API terms restrict how synced calendar data may be stored and used; app stores require explicit disclosure of data collection and documented justification for sensitive permissions.
- **University policy** governs any integration with the academic portal and any institutional data-sharing agreement.

Free/busy-only ingestion is a compliance strategy as much as a design one: **data never collected cannot be leaked, subpoenaed or mis-sold.**

### Economy and environment

Students operate under real budget constraints — transport cost was an explicit factor in the interviews, not an abstraction. Bogotá's congestion and the *pico y placa* restriction shape when driving is viable; transit capacity shapes when it is tolerable. Both make travel time a first-class scheduling variable rather than an afterthought, which is precisely what existing scheduling tools omit. Shared rides also carry an environmental benefit that resonates with this cohort.

### Technology trends

Near-universal smartphone penetration with widespread calendar-app use; mature, free-tier calendar APIs; maps and transit APIs with real-time Bogotá data; growing familiarity with assistants that *propose* rather than merely display. Running the other way: rising scepticism about data collection and permission requests. That last trend is the one that most constrains the design.

### Customer needs

Drawn directly from the empathy stage:

- See the group's real shared availability without exposing personal calendar contents
- Reach a decision quickly, without a 48-hour thread
- Distribute the organizing burden instead of concentrating it on one person
- Know travel time, transport options and parking **before** committing
- Understand the cost of a plan before agreeing to it
- Be reminded without being spammed
- Trust the application with calendar access

### Uncertainties

- **Adoption threshold** — what fraction of a friend group must join before ParchApp beats WhatsApp?
- **Calendar permission rate** — how many students will grant access? The manual-availability fallback exists because this is genuinely unknown.
- **Behavioural persistence** — will groups use a dedicated app, or drift back to the chat where their conversation already lives?
- **Availability accuracy** — do calendars reflect real availability, or aspirational availability? BQ4 exists to answer this.
- **Willingness to pay** in a price-sensitive segment.
- **Institutional appetite** for aggregated insight products, and their procurement timelines.

### Competition

| Category | Players | Limitation |
|---|---|---|
| **Direct** | When2meet, Doodle, Rallly | Availability polling with no persistence, no privacy model, no transport context |
| **Adjacent** | Google Calendar, Outlook, Calendly | Individual or professional 1:1 scheduling; group features expose full event detail |
| **Incumbent by default** | **WhatsApp** | The real competitor: free, universal, already holds the group's social context, zero adoption effort |
| **Potential entrant** | A platform incumbent adding native group-availability features | Main strategic risk |

### Trends in behaviour

Rising notification fatigue and active resistance to noisy apps; preference for asynchronous, low-pressure coordination over synchronous negotiation; privacy-preserving defaults becoming a selection criterion rather than a nice-to-have; and generational comfort with letting software propose a decision, provided the group retains the final say.

---

## Business Model summary

| Block | Content |
|---|---|
| **Customer segments** | Undergraduates coordinating recurring group activities (highest value: commuter students from Chía, Cajicá, Soacha); student organisations and teams; universities and campus services |
| **Channels** | Campus ambassadors, student-organisation partnerships, the invitation loop (every activity invites non-users), app stores |
| **Key resources** | Availability engine and ranking model; privacy-preserving ingestion pipeline; calendar, maps and transit integrations |
| **Key activities** | Slot computation, recommendation tuning, provider integration, analytics feedback loop (BQ13) |
| **Cost structure** | Cloud infrastructure scaling with activity volume; maps/transit API calls (largest variable cost, mitigated by venue-level caching); development and ambassador programme |
| **Growth logic** | Value rises with the fraction of a user's real social graph present, so growth is group-shaped, not individual-shaped. Acquisition targets whole friend groups; invited non-users respond through a lightweight web view and are prompted to install. |