# Functional & Quality Scenarios — ParchApp

**Group 11 · Sprint 1 · Requirements 8 and 9**

Part of the [[Sprint 1: Deliverable]] report. Twelve functional and twelve quality scenarios are provided, as required for a group of six.

---

# Functional Scenarios

Each scenario uses the book's framework: **user action**, **system response**, **execution context**. Together they cover the four workflows defined in [[Micro Sprint 3– Defining a solution]] and the four core features selected by dot voting in [[Micro Sprint 02 – Design Thinking]].

## FS1 — Connect a personal calendar during onboarding

| | |
|---|---|
| **User action** | A newly registered user taps "Connect calendar", selects Google Calendar, and grants read access to free/busy information through the provider's consent screen. |
| **System response** | The system completes the OAuth exchange, imports only free/busy blocks for the next eight weeks, discards event titles, locations and attendee lists at ingestion, displays a confirmation showing the number of blocks imported and the date range covered, and registers a background sync job. |
| **Execution context** | First launch, on-campus Wi-Fi, user has an active Google account already signed in on the device. The user has been shown the privacy notice stating that event details are never stored. |

## FS2 — Import availability manually when no calendar is connected

| | |
|---|---|
| **User action** | A user who declined calendar access opens the availability editor and paints recurring free blocks onto a weekly grid. |
| **System response** | The system saves the blocks as a recurring availability template, marks the user's availability source as "manual", and immediately makes the user eligible for inclusion in group slot computation. |
| **Execution context** | Any time after onboarding. The user has explicitly refused provider access, which is a supported path and not an error state. |

## FS3 — Compare schedules with a friend before proposing anything

| | |
|---|---|
| **User action** | A user selects one friend from their contact list and taps "Compare schedules". |
| **System response** | The system intersects both users' free/busy blocks and renders a week view in which shared free windows are highlighted and each participant's busy time is shown as an unlabelled coloured band with no title, location or attendee information. The user can page forward and back by week. |
| **Execution context** | Both users have connected or declared availability; the viewing user has an accepted friend relationship with the other, which is the precondition for any availability visibility. |

## FS4 — Generate ranked common slots for a group

| | |
|---|---|
| **User action** | An organizer selects a group of five friends and requests suggested meeting times for the coming week, specifying a duration of two hours. |
| **System response** | The availability engine intersects all six calendars, applies each member's declared preferences (preferred hours, minimum notice, maximum travel time), and returns a ranked list of candidate slots. Each candidate shows the number of fully available members and the number with a soft conflict, without revealing what the conflict is. |
| **Execution context** | Mid-semester weekday, all members synced within the last 24 hours, request issued over mobile data from a campus building. |

## FS5 — Create an activity from a suggested slot

| | |
|---|---|
| **User action** | The organizer selects the top-ranked slot and completes the activity form with a title, a venue and an optional description, then taps "Create". |
| **System response** | The system persists the activity in draft state, resolves the venue against the maps provider to attach travel-time and parking context, generates one invitation per selected participant, dispatches them, and moves the activity to "awaiting responses" while displaying a live response tracker to the organizer. |
| **Execution context** | Organizer has an active connection; venue is within the Bogotá metropolitan area covered by the maps provider. |

## FS6 — Respond to an invitation

| | |
|---|---|
| **User action** | An invited participant opens the push notification and taps "Join" (or "Can't make it") on the invitation card. |
| **System response** | The system records the response with a timestamp, updates the organizer's tracker and every participant's activity view in near real time, provisionally reserves the slot in the participant's ParchApp availability on acceptance, and cancels any pending reminders for that participant. |
| **Execution context** | Participant is off campus on mobile data, responding from the lock-screen notification without opening the app to a specific screen. |
## FS7 — Automatic confirmation on reaching quorum

| | |
|---|---|
| **User action** | The final participant needed to reach the group's configured quorum accepts the invitation. |
| **System response** | The system transitions the activity from "awaiting responses" to "confirmed", locks the date, time and location against further modification, writes the confirmed block into every attending participant's availability, and notifies all members — including those who declined — that the plan is final. |
| **Execution context** | Quorum threshold was set at group creation. This transition occurs without any organizer action, which is the behaviour selected by dot voting in MS2 to eliminate decision paralysis. |

## FS8 — Re-propose after failing to reach quorum

| | |
|---|---|
| **User action** | The organizer opens an activity whose response window has closed below quorum and taps "Propose another time". |
| **System response** | The system re-runs the availability engine excluding the rejected slot, presents the next-ranked alternatives annotated with which members were unavailable last time, and on selection dispatches a new invitation round that preserves the responses already given by members whose availability has not changed. |
| **Execution context** | At least one participant declined or the response deadline elapsed. Second and subsequent rounds are capped to prevent the repeated-rescheduling loop identified in the Problem 1 interviews. |

## FS9 — Consult travel time and parking before confirming

| | |
|---|---|
| **User action** | An invited participant taps the venue on an activity card before responding. |
| **System response** | The system queries the maps provider and displays, for that participant's declared origin zone, the estimated travel time by their preferred transport mode, the available alternatives, and parking availability and price near the venue. Estimates are shown per participant, not shared with the group. |
| **Execution context** | Participant commutes from outside central Bogotá; the query runs at request time rather than at invitation dispatch so estimates stay current. |

## FS10 — Receive a reminder for a pending response

| | |
|---|---|
| **User action** | A participant takes no action on an invitation and the configured reminder interval elapses. |
| **System response** | The system sends a single push reminder containing the activity summary and inline Join / Can't-make-it actions, suppresses further reminders for that participant if the reminder cap is reached, and records dispatch, delivery and outcome for the notification analytics. |
| **Execution context** | Reminder cadence derives from the analysis in BQ6; the participant may have notifications batched or the device in do-not-disturb, in which case the reminder queues rather than being dropped. |

## FS11 — Warn about a conflicting pending invitation

| | |
|---|---|
| **User action** | A participant opens an invitation whose proposed slot overlaps a different activity they have already provisionally accepted. |
| **System response** | The system displays a conflict warning naming the overlapping ParchApp activity and its time, offers the choice to decline, to accept and release the earlier provisional hold, or to defer, and blocks silent double-booking. |
| **Execution context** | Multiple groups are proposing plans in the same week — the situation described in Gabriel Pinto's PAS on overlapping tentative invitations. |

## FS12 — Assign and track a task on the shared activity board

| | |
|---|---|
| **User action** | Within a confirmed activity, the organizer creates a task ("book the table"), assigns it to a participant, and sets a due time. |
| **System response** | The system adds the task to the activity's shared board, notifies the assignee once, exposes the task's status to all participants, and updates the board when the assignee marks it complete — without generating a message in any chat. |
| **Execution context** | Confirmed activity with two or more participants; addresses the organizer-burnout finding by making the distribution of work visible rather than implicit. |

---

# Quality Scenarios

Each scenario uses the book's framework: **scenario name**, **quality attributes**, **app status and context**, **changes in the context**, **system reaction**.

## QS1 — Slot computation under load

| | |
|---|---|
| **Quality attributes** | Performance, scalability |
| **App status and context** | Organizer requests suggested slots for a group of 8, each with a densely populated eight-week calendar, during the 18:00–20:00 peak. |
| **Changes in the context** | Concurrent requests rise to 500 per minute across the user base as the evening planning peak begins. |
| **System reaction** | The engine returns ranked slots within 2 s at the 95th percentile. Beyond that budget it serves the last cached intersection for the group, flags it as "computed N minutes ago", and completes the fresh computation in the background, updating the view when ready. It never blocks the UI thread. |

## QS2 — Eventual connectivity while commuting

| | |
|---|---|
| **Quality attributes** | Availability, reliability, offline operation |
| **App status and context** | A participant opens ParchApp on TransMilenio to check a confirmed activity and respond to a second invitation. |
| **Changes in the context** | The device loses network coverage entirely for four minutes inside a station, then reconnects on a weak mobile signal. |
| **System reaction** | Cached activities, invitations and availability render from local storage with an "offline" indicator. The response the user taps is queued locally with its original timestamp, and on reconnection is transmitted and reconciled server-side using that timestamp, so a response made offline is not treated as late. No user-visible error is shown for the outage itself. |
## QS3 — Calendar provider outage

| | |
|---|---|
| **Quality attributes** | Fault tolerance, interoperability, graceful degradation |
| **App status and context** | Background sync runs on schedule against Google Calendar and Outlook for all connected users. |
| **Changes in the context** | The Google Calendar API begins returning 5xx errors and continues for two hours. |
| **System reaction** | The sync client applies exponential backoff with jitter rather than retrying tightly. Affected users' availability is served from the last successful snapshot, labelled with its age. If the snapshot exceeds 48 hours, affected members are marked "availability stale" in slot computation and their blocks are treated as soft rather than hard constraints. Outlook users are unaffected. The failure is recorded against BQ2. |

## QS4 — Energy consumption during background sync

| | |
|---|---|
| **Quality attributes** | Energy efficiency, resource management |
| **App status and context** | The app is backgrounded on a participant's phone during a full academic day with the screen mostly off. |
| **Changes in the context** | Battery level falls below 20% and the operating system enters low-power mode. |
| **System reaction** | Sync frequency drops from every 30 minutes to opportunistic sync only — when charging, on unmetered Wi-Fi, or when the app is foregrounded. Location-derived travel estimates are suspended. Push notification delivery is unaffected, since a missed invitation is a worse outcome for the user than a marginal battery cost. |

## QS5 — Privacy of calendar contents

| | |
|---|---|
| **Quality attributes** | Confidentiality, privacy by design |
| **App status and context** | A user has synced a personal calendar containing private events, and is comparing schedules with a group. |
| **Changes in the context** | Another group member opens the comparison view, and separately an analytics query is issued against the availability store. |
| **System reaction** | The comparison view renders only unlabelled busy bands; no title, location, attendee or description is retrievable through any client API, because none is persisted — the ingestion pipeline discards them before write. The analytics store receives free/busy intervals only. Attempting to query event content returns no such field, rather than an empty or redacted value. |

## QS6 — Local storage growth and cache eviction

| | |
|---|---|
| **Quality attributes** | Resource management, performance |
| **App status and context** | A heavy user has six months of activity history, cached avatars and map tiles held on a device with limited free storage. |
| **Changes in the context** | Device free space drops below 500 MB and the OS signals storage pressure. |
| **System reaction** | The cache manager evicts in a fixed priority order — map tiles, then avatars, then activity history older than 60 days — while pinning upcoming activities, pending invitations and the current availability snapshot, which must remain available offline. Evicted history is re-fetchable on demand. Total on-device footprint stays under a declared ceiling. |

## QS7 — Concurrent responses on the quorum boundary

| | |
|---|---|
| **Quality attributes** | Data consistency, correctness under concurrency |
| **App status and context** | An activity requires four acceptances and currently has three. |
| **Changes in the context** | Two participants tap "Join" within the same 100 ms window from different devices. |
| **System reaction** | Quorum evaluation and the confirmed-state transition execute inside a single atomic operation. Exactly one transition to "confirmed" occurs, exactly one confirmation notification is dispatched per member, and both responses are recorded. No duplicate calendar block is written to any participant's availability. |

## QS8 — Notification volume and user attention

| | |
|---|---|
| **Quality attributes** | Usability, user retention |
| **App status and context** | A student belongs to five active groups, each coordinating a plan in the same week. |
| **Changes in the context** | Invitations, reminders and confirmations from all five groups would otherwise generate more than fifteen pushes in a single day. |
| **System reaction** | The notification service coalesces non-urgent items into a single digest per time window, enforces a daily per-user cap, and exempts only time-critical events (an activity confirming or being cancelled within the next two hours). The user can mute a group without leaving it. Opt-out events are recorded against BQ14. |

## QS9 — Maps provider latency

| | |
|---|---|
| **Quality attributes** | Responsiveness, graceful degradation |
| **App status and context** | A participant opens the travel-time and parking view for a venue before deciding whether to attend. |
| **Changes in the context** | The maps provider responds slowly, exceeding 3 s. |
| **System reaction** | The activity card renders immediately with the venue name and address; travel and parking data load progressively into placeholder rows. If the provider does not respond within 8 s, the view shows a straight-line distance estimate and a retry control instead of a spinner, and the user can still accept or decline without the estimate. Transport data never gates the response action. |

## QS10 — Scaling to campus-wide adoption

| | |
|---|---|
| **Quality attributes** | Scalability, modifiability |
| **App status and context** | The pilot runs with roughly 500 users across one faculty. |
| **Changes in the context** | Adoption grows to 15,000 users across the university within one semester, with activity volume growing faster than user count as group sizes rise. |
| **System reaction** | Slot computation scales horizontally because intersections are computed per group and are independent; group availability snapshots are cached with invalidation driven by sync events rather than a fixed timer. The analytics pipeline runs on aggregated batches rather than per request. The p95 latency budget in BQ1 holds without a change to the client. |

## QS11 — Authentication and session integrity

| | |
|---|---|
| **Quality attributes** | Security, integrity |
| **App status and context** | A user is signed in on a personal phone with an active session and stored provider refresh tokens. |
| **Changes in the context** | The device is lost, and the user signs in on a replacement device and revokes the old session. |
| **System reaction** | Provider tokens are held in the platform keystore, never in application-readable storage or logs. Session revocation invalidates the old device's tokens server-side on its next request, and the old device retains no readable availability cache after revocation. Calendar access can be withdrawn independently of the ParchApp account, and withdrawing it deletes the stored free/busy snapshot. |

## QS12 — Responsiveness of the availability grid on low-end devices

| | |
|---|---|
| **Quality attributes** | Usability, performance, multithreading |
| **App status and context** | A user on an entry-level Android device opens the group comparison view for six participants across a four-week range. |
| **Changes in the context** | The user scrolls rapidly through weeks while a background sync is writing new blocks to local storage. |
| **System reaction** | Intersection and rendering work runs off the main thread; the grid maintains smooth scrolling with no dropped-frame stutter perceptible to the user. Newly synced blocks are applied at a scroll-idle boundary rather than mid-gesture, so content does not shift under the user's finger. The view remains interactive throughout — it is never replaced by a blocking loading state. |

---

## Coverage summary

| Requirement | Minimum (group of 6) | Delivered |
|---|---|---|
| Functional scenarios | 12 | **12** (FS1–FS12) |
| Quality scenarios | 12 | **12** (QS1–QS12) |

Quality attributes covered across QS1–QS12: performance, scalability, availability, reliability, offline operation, fault tolerance, interoperability, graceful degradation, energy efficiency, resource management, confidentiality, privacy by design, data consistency, correctness under concurrency, usability, retention, responsiveness, modifiability, security, integrity and multithreading.