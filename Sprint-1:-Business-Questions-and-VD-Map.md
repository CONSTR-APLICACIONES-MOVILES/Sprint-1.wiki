# Business Questions & VD Map — ParchApp

**Group 11 · Sprint 1 · Requirements 6 and 7**

These 14 Business Questions (BQs) define the information and knowledge extractable from ParchApp's data through the analytics engine. Each is classified by intended purpose and justified in terms of the decision it enables. The VD Map that follows connects every question to its data sources, processing and visualization.

Part of the [[Sprint 1: Deliverable]] report.

## Type coverage

| Type | Purpose | Required | Provided |
|---|---|---|---|
| Type 1 | App telemetry | ≥ 2 | **2** |
| Type 2 | Direct user experience improvement | ≥ 4 | **4** |
| Type 3 | Features analysis | ≥ 4 | **4** |
| Type 4 | Benefits from data | ≥ 2 | **2** |
| Type 5 | Multiple purposes | ≥ 2 | **2** |
| | | **14** | **14** |

---

## Type 1 — App Telemetry

### BQ1

**What is the average and 95th-percentile response time of the availability engine when calculating common time slots, segmented by group size (2–3, 4–6, 7+ members) and by calendar-density band?**

*Justification.* Slot computation is the core operation of the product and its cost grows with both the number of participants and the number of busy blocks per participant. Reporting the 95th percentile alongside the mean exposes the tail latency users actually perceive as "the app froze". Segmenting by group size and calendar density tells the development team whether to optimise the intersection algorithm, add server-side caching of computed windows, or cap group size, and gives a concrete performance budget to defend in the architecture.

### BQ2

**What proportion of Calendar API synchronisation attempts fail or time out, broken down by provider (Google Calendar, Outlook, university portal), network type (Wi-Fi / mobile data) and time of day?**

*Justification.* ParchApp's availability data is only as good as its last successful sync, and the app runs on mobile devices with intermittent connectivity — a condition our interviews surfaced repeatedly, with students moving between campus, transit and home. Measuring failure rates per provider isolates whether a problem is ours or the provider's; measuring by network type and time of day reveals whether failures cluster during commute windows, which would justify a more aggressive offline cache and a background retry policy rather than a change to the sync client.

---

## Type 2 — Direct User Experience Improvement

### BQ3

**What percentage of the time slots suggested by the recommendation engine are accepted by the organizer without modification, and how does this vary by how far in advance the slot falls?**

*Justification.* The recommendation engine exists to remove the organizer's manual comparison work identified in every Problem 1 interview. If organizers routinely override the top suggestion, the ranking does not reflect real group preference. Adding the advance-notice dimension tests an insight we recorded directly — that planning ahead significantly increases participation — so the engine can learn to weight lead time rather than only counting overlapping minutes.

### BQ4

**How often are activity invitations accepted when one or more participants are marked as busy during the proposed time slot?**

*Justification.* The availability engine currently treats a busy block as a hard constraint. Our interviews suggest calendars are noisy: students create artificial busy blocks to deter inconvenient proposals, and personal calendars contain flexible commitments. If invitations to nominally-conflicting slots are frequently accepted, the engine is discarding viable windows. This question determines whether busy blocks should be scored as soft constraints with a confidence weight instead of filtered out.

### BQ5

**How does the time required for *all* participants to respond to an invitation vary by group size, and at what group size does the median time-to-quorum exceed 24 hours?**

*Justification.* Our interviews described decisions stretching over 48 hours; the whole product promise is collapsing that window. Identifying the group size at which coordination breaks down tells us where to intervene — adjusting reminder cadence, lowering the quorum threshold for auto-lock, or splitting large groups into a core set — and gives us a headline metric to report against the original pain point.

### BQ6

**At what interval after an invitation is sent are pending participants most likely to respond to a reminder, and what is the marginal response rate of the second and third reminder?**

*Justification.* Notifications are the app's main intrusion into a user's attention, and our research showed students already suffer from high chat notification volume. Knowing when a reminder converts — and when an additional reminder stops converting — lets us send fewer, better-timed nudges. The marginal-rate component protects against the failure mode where the app solves coordination by becoming as noisy as the WhatsApp threads it replaces.

---
## Type 3 — Features Analysis

### BQ7

**At which step do users abandon the activity-creation flow: friend/group selection, time selection, place selection, activity details, or invitation dispatch?**

*Justification.* Activity creation is the longest funnel in the product and the point at which organizer burnout — the pain point named in three separate interviews — would reappear inside our own app. A per-step drop-off profile identifies which screen to simplify, merge or make optional, and distinguishes a data problem (no good slots found) from an interaction problem (the form is too long).

### BQ8

**Which core coordination functionalities are used least frequently during the process of organizing an activity, and what fraction of activities are completed without ever using them?**

*Justification.* Several MS2 features were selected on the strength of a small interview sample. Measuring which of them are bypassed entirely — and confirming that activities still complete without them — supports an evidence-based decision to redesign, surface more prominently, or remove a feature rather than carrying it as dead weight into later sprints.

### BQ9

**What percentage of created activities use the travel-time and parking view before confirmation, and how does confirmed-attendance rate differ between activities where it was consulted and activities where it was not?**

*Justification.* Transport visibility was one of the strongest and least expected findings of the empathy stage: non-drivers cancelled on discovering hour-long transit journeys, and drivers lost 15–20 minutes to parking searches. This question tests whether the feature we built from that insight actually changes the outcome it was designed to change. A consultation rate that is high but with no attendance difference means the feature informs without helping; a low rate with a large difference means it works but is not discoverable.

### BQ10

**What proportion of groups connect at least one external calendar, which provider do they choose, and how does the quality of generated suggestions differ between fully-synced and partially-synced groups?**

*Justification.* Calendar synchronisation is the technical foundation of every other feature, and it is also the feature our persona research flagged as a trust barrier — the Problem 4 interview showed users evaluating data-handling policies before granting access. Measuring adoption per provider alongside the degradation in suggestion quality when a group is only partially synced quantifies the cost of that hesitancy and tells us how much to invest in privacy messaging versus manual-availability fallbacks.

---

## Type 4 — Benefits from Data

### BQ11

**Which time periods and campus zones concentrate the highest number of confirmed student activities, in aggregate and anonymised form?**

*Justification.* Aggregated demand patterns have value beyond our own users. University organisations, student services, campus dining and event planners currently schedule offerings without visibility into when students are actually free and congregating. This is a genuine data product: reported at the level of zone and hour-block with a minimum-count threshold so no individual or small group is identifiable, it can be offered to institutional partners without exposing personal calendars.

**Data sources:** internal Activities DB (confirmed activities, timestamps, coarse location) joined to a **public** campus reference layer — the Universidad de los Andes published building/zone directory and OpenStreetMap campus geometry. No third-party personal data is ingested.

### BQ12

**Which combinations of transport mode and origin zone are associated with the highest rate of last-minute cancellation on confirmed activities?**

*Justification.* Cancellation attributable to travel burden is the most damaging failure in our problem space and the one our users could describe but not quantify. Aggregated across the user base, this produces a picture of which routes and modes make plans fragile in Bogotá — information of direct value to student welfare offices and transport-oriented partners, and internally the evidence base for prioritising the carpool matcher.

**Data sources:** internal Activities and Interactions DBs (cancellation events, declared transport mode, coarse origin zone) enriched with **publicly available** transit data (TransMilenio / SITP route and schedule feeds). Origins are stored and reported at zone granularity, never as precise coordinates.

---

## Type 5 — Multiple Purposes

### BQ13

**Which recommended time slots achieve the highest confirmation rate, and how can these patterns be fed back to improve future recommendations for structurally similar groups?**

*Justification.* This question serves three purposes at once. It is **UX improvement**, because better-ranked slots reduce the organizer's decision effort. It is **feature analysis**, because confirmation rate per suggestion rank is the direct effectiveness measure of the recommendation engine. And it is a **data benefit**, because the accumulated pattern of which slot shapes succeed for which group profiles becomes a reusable model asset that improves as the user base grows.

### BQ14

**How do notification volume and timing jointly affect both invitation response rate and app-uninstall or notification-disable rate?**

*Justification.* This question deliberately puts two opposing objectives in the same frame. Increasing reminders raises short-term response rate — a **UX and feature** win — while the same increase risks the disengagement our interviews described when tools become noisy, which is a **retention and telemetry** concern. Answering both sides together prevents the analytics engine from optimising a local metric at the cost of the product, and produces the notification policy that maximises coordination per unit of user attention spent.

---
# Visualization – Data Map (VD Map)

The VD Map connects each Business Question to the data required to answer it, the processing or aggregation applied, and the form in which the resulting information is presented.

## Data sources

All sources are either generated by ParchApp during normal operation or publicly available.

| ID | Source | Contents | Origin |
|---|---|---|---|
| **DS1** | Users & Groups DB | Profiles, group membership, group size, availability preferences, privacy settings | Internal |
| **DS2** | Calendar & Availability DB | Free/busy blocks, sync timestamps, provider, calendar density | Internal |
| **DS3** | Activities DB | Activities, proposed and final slots, invitations, responses, coarse location, confirmation and cancellation status | Internal |
| **DS4** | Recommendations DB | Suggested slots, rank order, score, organizer's final selection, modification flag | Internal |
| **DS5** | Interactions DB | Screen views, funnel step events, feature usage, session context | Internal |
| **DS6** | Notifications DB | Reminder dispatch and delivery timestamps, channel, open and response events, opt-out events | Internal |
| **DS7** | System Logs DB | Request traces, engine response times, sync errors, network type, device and OS | Internal |
| **DS8** | Campus reference layer | Building and zone directory, campus geometry | **Public** — Uniandes directory, OpenStreetMap |
| **DS9** | Transit reference layer | Route, stop and schedule feeds for TransMilenio / SITP | **Public** — open transit data |

## Mapping — all 14 business questions

| BQ | Type | Data sources | Processing / aggregation | Visualization |
|---|---|---|---|---|
| BQ1 | 1 | DS7, DS1, DS2 | Group latency traces by group-size band and calendar-density band; mean and p95 per bucket | Grouped bar chart of p95 latency by group size with mean overlaid; latency-over-time line for regression watch |
| BQ2 | 1 | DS7, DS2 | Failed ÷ total sync attempts, segmented by provider × network type × hour-of-day | Heatmap of failure rate (provider × hour); small-multiple lines split by network type |
| BQ3 | 2 | DS4, DS3 | Share of activities where the rank-1 suggestion was accepted unmodified, binned by lead time | Stacked bar of accepted / modified / rejected per lead-time bin |
| BQ4 | 2 | DS2, DS3 | Acceptance rate of invitations containing ≥1 busy participant, versus fully-free baseline | Paired bar chart: conflict-free vs soft-conflict acceptance, with confidence intervals |
| BQ5 | 2 | DS3, DS1 | Time from dispatch to last response per activity; median and IQR by group size | Box plot by group-size band with a 24-hour reference line |
| BQ6 | 2 | DS6, DS3 | Response rate by elapsed time since dispatch; marginal lift of reminder *n* | Response-curve line chart by hours elapsed; bar chart of marginal lift per reminder index |
| BQ7 | 3 | DS5, DS3 | Funnel counts and step-to-step drop-off across the five creation steps | Funnel chart plus drop-off table segmented by first-time vs returning organizer |
| BQ8 | 3 | DS5, DS3 | Usage frequency per feature; share of completed activities never invoking it | Horizontal bar chart of usage frequency sorted ascending, annotated with completion-without share |
| BQ9 | 3 | DS5, DS3 | Consultation rate of the transport view; confirmed-attendance rate split by consulted / not consulted | Two-panel comparison: adoption gauge and attendance-rate paired bars |
| BQ10 | 3 | DS2, DS1, DS4 | Share of groups by sync completeness; suggestion-quality score by completeness tier | Stacked bar of provider adoption; line of suggestion acceptance vs % of group synced |
| BQ11 | 4 | DS3, **DS8** | Confirmed activities aggregated by zone × hour-block, suppressed below a minimum count | Campus choropleth map with an hour-block time slider |
| BQ12 | 4 | DS3, DS5, **DS9** | Cancellation rate by origin zone × transport mode, joined to transit route coverage | Origin–mode matrix heatmap; ranked bar of highest-fragility routes |
| BQ13 | 5 | DS4, DS3, DS1 | Confirmation rate per suggestion rank, clustered by group profile; fed back as ranking weights | Confirmation-rate-by-rank chart faceted by group cluster; before/after ranking-model comparison |
| BQ14 | 5 | DS6, DS5, DS1 | Joint distribution of notification volume × timing against response rate and opt-out rate | Dual-axis chart (response rate vs opt-out rate over notification volume) with the optimum band shaded |

## Map diagram

```mermaid
flowchart LR
  subgraph INT["Internal sources — generated by ParchApp"]
    DS1[DS1 Users and Groups]
    DS2[DS2 Calendar and Availability]
    DS3[DS3 Activities]
    DS4[DS4 Recommendations]
    DS5[DS5 Interactions]
    DS6[DS6 Notifications]
    DS7[DS7 System Logs]
  end
  subgraph PUB["Public sources"]
    DS8[DS8 Campus reference]
    DS9[DS9 Transit reference]
  end
  subgraph ENG["Analytics engine — processing"]
    P1[Latency and error aggregation]
    P2[Acceptance and response-rate models]
    P3[Funnel and feature-usage analysis]
    P4[Geo-temporal aggregation with suppression]
    P5[Ranking feedback and trade-off analysis]
  end
  subgraph OUT["Business questions"]
    Q1[BQ1 BQ2 — Telemetry]
    Q2[BQ3 BQ4 BQ5 BQ6 — UX]
    Q3[BQ7 BQ8 BQ9 BQ10 — Features]
    Q4[BQ11 BQ12 — Data benefits]
    Q5[BQ13 BQ14 — Multiple]
  end
  DS7 --> P1
  DS2 --> P1
  DS2 --> P2
  DS3 --> P2
  DS4 --> P2
  DS6 --> P2
  DS5 --> P3
  DS3 --> P3
  DS4 --> P3
  DS1 --> P3
  DS3 --> P4
  DS5 --> P4
  DS8 --> P4
  DS9 --> P4
  DS4 --> P5
  DS6 --> P5
  DS1 --> P5
  P1 --> Q1
  P2 --> Q2
  P3 --> Q3
  P4 --> Q4
  P5 --> Q5
```

## Privacy constraints on the map

Two constraints apply across every path, and both trace directly to the empathy stage — the Problem 4 interviewee evaluating data-handling policy before granting access, and the Problem 1 finding that students avoid sharing calendars that expose event titles.

- **No event content leaves the device boundary as content.** The Calendar & Availability DB stores free/busy blocks only. Event titles, locations and participants are never persisted, so no BQ can be answered with them.
- **Aggregate outputs are suppressed below a minimum group count.** BQ11 and BQ12 are reported at zone and hour-block granularity with cells below the threshold withheld, so no individual's movements or plans can be reconstructed from a published view.