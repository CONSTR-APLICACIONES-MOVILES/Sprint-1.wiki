
# 1. Business Overview

## 1.1 Selected Problem

University students frequently experience difficulties coordinating group activities because the planning process requires them to reconcile different schedules, academic responsibilities, transportation constraints, personal commitments, and changing availability.

Our initial hypothesis focused mainly on the difficulty of finding a common free time. However, the Human-Centered Design research conducted during the previous microsprints showed that the problem is broader. Students are often capable of organizing their individual schedules using calendars and reminders, but coordinating several people requires reconstructing everyone's availability through long conversations and repeated exchanges of information.

Current coordination commonly takes place through messaging applications such as WhatsApp. Although these tools are useful for communication, they do not provide structured mechanisms for comparing availability, consolidating decisions, tracking confirmations, or considering contextual factors that may affect participation.

The research revealed several recurring problems:

| Research Finding | Implication |
|---|---|
| **Availability is only one part of the decision.** | A free calendar slot does not necessarily mean that a student can realistically participate. Academic workload, fatigue, transportation, preparation time, and personal priorities may still prevent attendance. |
| **Communication does not necessarily provide coordination.** | Messaging applications allow users to communicate, but important scheduling information and decisions can become fragmented across long conversations. |
| **The coordination burden is frequently concentrated on one person.** | One participant often has to compare schedules, request responses, clarify activity information, and repeatedly follow up with the rest of the group. |
| **Transportation affects real availability.** | Distance, commuting time, traffic conditions, and mobility options can make an activity impractical even when the participant appears free. |
| **Group plans remain uncertain while responses are pending.** | Late responses or changes in availability can force the group to reconsider decisions that appeared to be settled. |
| **Advance notice facilitates participation.** | Students can make better participation decisions when activities are proposed with enough time to account for academic and personal responsibilities. |

Therefore, the selected problem is defined as:

> **University students lack an efficient and structured mechanism for coordinating group activities across different schedules and contextual constraints, forcing them to rely on fragmented communication and repetitive manual coordination.**

---

## 1.2 Proposed Solution  ParchApp

**ParchApp** is a mobile application designed to reduce the effort and uncertainty involved in coordinating group activities among university students.

Rather than replacing personal calendars or messaging applications, ParchApp works as a **coordination layer** that brings together the information and interactions required to transform individual availability into a group decision.

The solution was derived from the Human-Centered Design process carried out during the previous microsprints. After analyzing interviews, What–How–Why–Who situations, Journey Maps, and recurring user pain points, the team generated multiple possible solutions through brainstorming. These ideas were organized using an **Innovation vs. Difficulty Matrix** and later prioritized through **Dot Voting**, considering user impact, implementation feasibility, and alignment with the research findings.

The resulting solution combines several interconnected capabilities.

### Core Capabilities

| Capability | Purpose |
|---|---|
| **Friend and Group Management** | Allows users to create and maintain groups instead of rebuilding participant lists for every activity. |
| **Privacy-Preserving Calendar Integration** | Uses schedule availability while limiting unnecessary exposure of personal calendar information. |
| **Availability Engine** | Compares participants' schedules and detects overlapping free periods. |
| **Recommended Time Slots** | Ranks suitable alternatives according to participant availability and relevant scheduling information. |
| **Activity Creation** | Allows users to create proposals including date, time, location, participants, and activity details. |
| **Invitations and Responses** | Participants can quickly review and respond to activity proposals. |
| **Voting and Confirmation** | Provides a structured mechanism for reaching a group decision and clearly identifying when an activity has been confirmed. |
| **Notifications and Reminders** | Helps reduce the need for organizers to repeatedly contact participants with pending responses. |
| **Contextual Planning Information** | Where relevant, transportation, location, and travel information can help participants evaluate whether an activity is realistically feasible. |
| **Activity and Venue Recommendations** | Once the group has identified when it can meet, ParchApp can suggest relevant activities or venues according to the planning context. |

---
## 1.3 Value Proposition

> **ParchApp helps university students coordinate group activities with less effort and uncertainty by bringing shared availability, invitations, decisions, and relevant activity options into one structured mobile experience.**


### Value for Users

- **Less coordination effort:** reduces repetitive messages and manual schedule comparison.
- **Faster group decisions:** helps groups move from availability to confirmation in a structured way.
- **More realistic planning:** considers not only free time, but also factors such as location and transportation.
- **Lower organizer burden:** centralizes responses, reminders, and activity status.
- **Privacy-aware coordination:** allows availability comparison without unnecessarily exposing personal calendar details.
- **Relevant activity discovery:** helps groups find activities or venues that fit the time and context already agreed upon.

---
## 1.4 Revenue Model

ParchApp follows a **B2B2C revenue model**.

The core application remains free for university students, while revenue is generated through businesses, activity providers, venues, and organizations that benefit from connecting with groups that are actively planning an activity.

This model was selected because ParchApp depends on group participation. Requiring every student to pay before being able to coordinate would introduce additional friction and could reduce the number of group members willing to use the platform.

Instead, monetization occurs mainly after the application has already provided its primary value: helping a group identify when it can meet and begin deciding what activity to organize.

The general revenue flow can be represented as:

![Revenue Model](https://raw.githubusercontent.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/main/Sprint-1/Evidence/RevenueModel.png)


ParchApp can show **contextual sponsored activities, venues, and group offers** when users are deciding what to do. Examples include restaurants, cinemas, bowling alleys, sports centers, workshops, and other entertainment venues. Businesses pay for additional visibility or for promoting group-specific offers such as discounts, student packages, or low-demand-hour promotions.

Sponsored results would always be clearly identified and only shown when they are relevant to the group's selected time, location, and activity preferences.


ParchApp could also provide an Activity Marketplace where businesses, universities, and student organizations publish activities relevant to student groups. Examples include cultural events, sports activities, workshops, student events, and recreational experiences. Partners could pay through promoted listings, sponsored campaigns, or commissions on registrations and bookings.

---


### Privacy and Monetization

Although user data could theoretically become another source of revenue, ParchApp does not base its revenue model on selling individual calendar or behavioral information.

This decision is directly related to the nature of the application. ParchApp requires users to trust the platform with information related to their availability, groups, and potentially transportation context.

Therefore:

- Personal calendar contents are not sold.
- Individual schedules are not transferred to third parties.
- Sponsored recommendations do not require exposing private calendar details to businesses.
- Businesses receive opportunities to reach relevant groups without receiving the personal information of those users.
- Any future aggregated analytics must follow privacy, anonymization, consent, and ethical data-management principles.


---

## North Star Metric

### Successfully Confirmed Group Activities per Month

ParchApp's North Star Metric (NSM) is the number of group activities that successfully reach a confirmed state through the platform each month.

This metric represents the core value delivered by ParchApp: helping a group move from coordination and uncertainty to an actual agreed plan.


### Key Input Metrics

- **Activity confirmation rate:** percentage of created activities that become confirmed.
- **Time to confirmation:** average time from activity creation to group confirmation.
- **Participant response rate:** percentage of invited participants who respond.
- **Returning groups:** percentage of groups that organize another activity through ParchApp.

---
## 2. Problem–Alternative–Solution (PAS)

---

### Group Event Participant
| Problem | Alternative | Solution |
| :--- | :--- | :--- |
| I struggle to find a common free time slot for group activities with my peers. | - I send multiple back-and-forth messages in group chats.<br>- I manually compare everyone's individual static calendars. | An automated scheduling assistant that cross-analyzes member availability and suggests optimal time slots. |
| I often miss event updates or forget to confirm my attendance on time. | - I rely on manual reminders sent by the organizer.<br>- I scroll through long chat histories to find event details. | An automated notification system with real-time RSVP status tracking and smart push alerts. |


### Group / Event Organizer
| Problem | Alternative | Solution |
| :--- | :--- | :--- |
| Organizers waste significant time chasing down members for event confirmations. | - Manually calling or messaging individual participants repeatedly.<br>- Keeping track of responses using personal notes or spreadsheets. | A centralized dashboard displaying real-time response statuses with automated follow-up nudges. |
| It is difficult to balance group budget preferences when selecting activity venues. | - Debating price limits across long messaging threads.<br>- Polling members manually using third-party survey forms. | An integrated voting feature with price-range filters and automatic total cost estimates during venue selection. |


### Calendar/energy Mismatch
| Problem | Alternative | Solution |
| :--- | :--- | :--- |
| A free slot in my calendar does not always mean that I have enough energy, or willingness to participate, so I sometimes accept plans that I later cancel.| - I explain my personal restrictions repeatedly in each group chat.<br>- I create artificial busy blocks in my calendar to prevent others from suggesting inconvenient times. | Privacy-safe availability preferences that consider preferred hours, minimum notice, and maximum travel time when ranking possible activity slots. |
| I receive tentative invitations from different groups through separate chats, so I may commit to overlapping activities before any of them appears in my calendar.  | - I create provisional calendar events manually for every possible plan.<br>- I search through different chats and compare invitations before responding. | A centralized pending-invitations view that temporarily reserves proposed time slots and warns the user about conflicts before confirming attendance. |


### Transportation and Inclusion
| Problem | Alternative | Solution |
| :--- | :--- | :--- |
| When a venue is chosen, there is no visibility of who can actually reach it, so members without a car or who commute from outside Bogotá are excluded or drop out at the last minute. | - Asking one by one in the chat who has a car and who needs a ride.<br>- Defaulting to a central location even when it is inconvenient for most of the group. | A location view that estimates travel time and transport options per participant and flags members for whom the proposed venue is unreachable, before the activity is confirmed. |

### Privacy in Schedule Sharing
| Problem | Alternative | Solution |
| :--- | :--- | :--- |
| Students avoid sharing their calendar because it exposes personal events they do not want the group to see, so availability stays hidden and coordination stalls. | - Sharing only a vague verbal summary of when they are free.<br>- Sending a screenshot of the calendar with parts cropped or hidden. | A comparison view that syncs the calendar but exposes only free/busy blocks, never event titles, locations or participants. |

### User with Variable Availability

| Problem | Alternative | Solution |
| :--- | :--- | :--- |
| My schedule changes frequently, making it difficult to keep my availability updated. | - Manually report every change in the group chat.<br>- Check my calendar before each activity. | A dynamic calendar that automatically updates availability and notifies the group about changes. |

### Group Task Management

| Problem | Alternative | Solution |
| :--- | :--- | :--- |
| Group tasks are not clearly distributed, causing some responsibilities to be forgotten. | - Assign responsibilities through group chats.<br>- Use external lists or shared documents. | A centralized dashboard for assigning tasks, responsible members, deadlines, and progress status. |


#### Schedule-Bound Organizer

| Problem | Alternative | Solution |
|---|---|---|
| I schedule only the start time of an activity, so transport and preparation time stay invisible until they cause a delay. | - I mentally pad a few extra minutes as a guess.<br>- I just accept arriving late or rushing. | A plan builder that automatically adds estimated travel and prep time around each activity block. |
| When my own schedule slips, I feel it's entirely my fault, and the group only finds out once I'm already late. | - I message the group apologizing after the fact.<br>- I say nothing and hope no one notices. | An automatic "running behind" status that notifies the group the moment a personal conflict appears. |

#### Stranded Participant

| Problem | Alternative | Solution |
|---|---|---|
| When a friend cancels minutes before an activity, I'm left with an empty block I can't use for anything else. | - I accept the lost time.<br>- I text other friends one by one to see who's free. | A one-tap "find a replacement plan" feature that surfaces other available friends within the same freed slot. |
| My personal calendar keeps me organized, but it doesn't talk to my friends' calendars, so coordination restarts from zero every time. | - I manually re-share my availability in the group chat every time. | A one-time calendar connection that keeps a standing, privacy-safe view of the group's overlapping free time. |


---

## 3. Context Canvas

![context](https://raw.githubusercontent.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/main/Sprint-1/Evidence/ContextCanvas.jpg)


### Context Canvas Description

The Context Canvas places ParchApp in the environment where it will actually be used
and connects the four personas from section 4 with the features, external services and
backend components they depend on. Building it made three constraints explicit that now
shape the design. First, the app cannot assume a stable connection or a long session,
because students use it while travelling and between classes, so availability, upcoming
activities and pending invitations are kept on the device and push notifications become
the main channel. Second, availability has to be exchanged as free and busy blocks only,
which is what allows the app to compare timetables without exposing what the events are.
Third, the app depends on external services it does not control, such as Google Calendar,
Outlook, the university portal and Google Maps, so it has to keep working when a
permission is refused, a quota is reached or a provider is unavailable. These conditions
are the ones addressed by the quality scenarios in section 9.

---

## 4. Personas

### 4.1 Prospective Persona 1


![Persona 1](https://raw.githubusercontent.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/main/Sprint-1/Evidence/Persona1.png)

#### Persona Description

Tomas usually receives invitations rather than creating plans himself, his main challenge is deciding whether he can realistically commit without creating conflicts with his schedule or disappointing the group later. He needs clear information about time, location, transportation, and plan status so he can respond quickly, avoid unnecessary coordination effort, and participate without losing control over his own time.

### 4.2 Prospective Persona 2


![Persona 2](https://raw.githubusercontent.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/main/Sprint-1/Evidence/Persona2.png)

#### Persona Description

Mariana represents a university student with a demanding academic schedule who values spending time with friends but must constantly balance social activities with classes. She needs group coordination to require less effort, provide enough context in advance, and help her make confident participation decisions without sacrificing important responsibilities.

### 4.3 Prospective Persona 3
![Persona 3](https://raw.githubusercontent.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/main/Sprint-1/Evidence/personaRestaurant.png)
#### Persona Description
Rafael represents the business side of ParchApp's B2B2C model. He is not a user of the coordination features; he is the partner who pays for visibility when groups are deciding where to go.


### 4.4 Prospective Persona 4

![Persona 4](https://raw.githubusercontent.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/main/micro-sprints/MS3/images/persona1.png)

#### Persona Description
Laura represents a university student with a dynamic lifestyle who faces constant challenges in time management and coordination.

She frequently becomes responsible for organizing activities and must compare schedules, research venues, consider budgets and follow up with participants.

### 4.5 Analytics Persona
![Persona 5](https://raw.githubusercontent.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/main/Sprint-1/Evidence/PersonaAnalitica.png)

#### Persona Description

Camila Torres is a Product Manager at ParchApp who relies on analytics to understand how users interact with the platform. Her main challenge is identifying the reasons behind last-minute cancellations and determining whether the app is effectively improving group coordination. She needs access to clear, updated, and anonymized data about confirmation rates, attendance, feature engagement, and coordination time. This allows her to make evidence-based product decisions, prioritize valuable features, and improve the experience for students while protecting their privacy.

---

## 5. Empathy Maps

### 5.1 Empathy Map 1

![EM](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/blob/main/micro-sprints/MS3/images/Empathy_Map_Jhon_Vega_Updated.png)


### 5.2 Empathy Map 2

<div align="left">

<img src="https://raw.githubusercontent.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/main/micro-sprints/MS3/images/EmpathyMapJuanDavid.png" alt="Empathy Map 1">

</div>



### 5.3 Empathy Map 3

<div align="left">

<img src="https://raw.githubusercontent.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/main/micro-sprints/MS3/images/Empathy%20map%20gabriel%20polania.png" alt="Empathy Map 2">

</div>


### 5.4 Empathy Map 4

<div align="left">

<img src="https://raw.githubusercontent.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/main/micro-sprints/MS3/images/EmpathyMapDavidPer.png" alt="Empathy Map 3">

</div>



### 5.5 Empathy Map 5


![EmphatyMap](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/blob/main/micro-sprints/MS3/images/EmpathymapTatianaPerez.png)


### 5.6 Empathy Map 6

<div align="left">

<img src="https://raw.githubusercontent.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/main/micro-sprints/MS3/images/EmpathyMapGabrielPinto.png" alt="Empathy Map 6">

</div>


---

## 6. Business Questions

The following Business Questions (BQs) define the information and knowledge that can be obtained from ParchApp's data through an analytics engine. 


| ID | Type | Business Question | Justification |
|---|---|---|---|
| **BQ1** | **Type 1. App Telemetry** | What is the average response time of the availability engine when calculating common time slots for groups of different sizes? | The availability engine is one of ParchApp's core technical components. Measuring its response time helps detect performance problems and determine whether larger groups significantly affect calculation time. |
| **BQ2** | **Type 1. App Telemetry** | What percentage of activity creation requests fail or time out when users submit a new activity? | The prototype includes a complete activity creation flow. Monitoring failed or delayed submissions allows the development team to identify reliability problems that could prevent users from successfully creating plans. |
| **BQ3** | **Type 2. Direct User Experience Improvement** | What percentage of the time slots suggested by the recommendation engine are accepted by the organizer without being changed? | Understanding which recommendations users accept allows ParchApp to improve future suggestions and present alternatives that are better aligned with the actual behavior of groups. |
| **BQ4** | **Type 2. Direct User Experience Improvement** | How often are activity invitations accepted when one or more participants are marked as busy during the proposed time slot? | The prototype distinguishes between available and busy users. This information helps determine whether a busy calendar block should always be treated as a strict restriction or whether some users still accept activities during those periods. |
| **BQ5** | **Type 2. Direct User Experience Improvement** | How does the average time required for all participants to respond to an activity invitation vary by group size? | Groups of different sizes may require different amounts of time to reach a decision. This information can help ParchApp adapt how pending responses and expected coordination times are presented to organizers. |
| **BQ6** | **Type 2. Direct User Experience Improvement** | At what time after an invitation is sent are pending participants most likely to respond to a reminder? | This information can improve reminder timing so that users receive notifications when they are most likely to respond, reducing unnecessary notifications while helping groups reach decisions faster. |
| **BQ7** | **Type 3. Feature Analysis** | At which step do most users abandon the activity creation process: group selection, category selection, date and time selection, location, activity details, or review? | The prototype contains several inputs during activity creation. Identifying where users abandon the process can reveal unnecessary complexity and indicate which parts of the creation flow should be simplified or redesigned. |
| **BQ8** | **Type 3. Feature Analysis** | Which core coordination functionalities are used least frequently during the process of organizing an activity? | Comparing the use of features such as Groups, Compare Availability, Schedule, Invitations, and Alerts helps determine which functionalities provide value and which may need to be redesigned, made more visible, or removed. |
| **BQ9** | **Type 3. feature Analysis** | How often is the Compare Availability feature used before creating an activity, and how does its use affect the percentage of activities that reach Confirmed status? | Compare Availability is one of the central features represented in the prototype. This question evaluates whether users actually use it and whether activities supported by availability comparison are more likely to reach confirmation. |
| **BQ10** | **Type 3. Feature Analysis** | Which activity categories, study, sports, social, or other, are selected most and least frequently, and what percentage of activities in each category reach Confirmed status? | The activity-creation prototype includes a category selector. Analyzing its usage can help determine whether the current categories are useful, whether some should be prioritized, and whether new categories should be introduced. |
| **BQ11** | **Type 4. Benefits from Data** | Which time periods and campus areas concentrate the highest number of confirmed student activities? | Aggregated and anonymized activity patterns could provide useful information to universities, student organizations, and nearby businesses when deciding when and where to provide activities, services, or promotions. |
| **BQ12** | **Type 4. Benefits from Data** | Which combinations of activity category, group size, and time period concentrate the highest number of confirmed activities? | Aggregated demand patterns could help restaurants, activity providers, student organizations, and other partners understand what types of plans student groups organize, when they organize them, and the typical size of those groups. |
| **BQ13** | **Type 5. Multiple Purposes** | Which recommended time slots achieve the highest confirmation rate, and how can these patterns be used to improve future time recommendations for similar groups? | This question combines direct user experience improvement and feature analysis. Better historical knowledge can improve future recommendations while also measuring the effectiveness of the recommendation engine. |
| **BQ14** | **Type 5. Multiple Purposes** | Which reminder strategy leads groups to confirm activities faster while requiring the fewest notifications, and how does this vary by group size? | This question combines direct user experience improvement and feature analysis. It helps ParchApp identify reminder strategies that reduce the time needed to confirm an activity while avoiding unnecessary notifications. The result can improve the user experience by making reminders less intrusive and can also help the development team evaluate and refine the notification feature according to group size. |

---

## 7. Visualization Data Map


To define how the application's analytics engine will transform collected data into meaningful information, we will use a Visualization Data Map.This technique allows us to connect each Business Question with the data required to answer it, the necessary processing or aggregation, and the way the resulting information will be presented.

For the analytics engine, the application relies on several internal data sources that capture the information generated during normal use. These include the **Users/Groups DB**, which stores user and group information; the **Calendar & Availability DB**, which contains users' free and busy periods; the **Activities DB**, which records created activities, invitations, responses, locations, and confirmation status; the **Recommendations DB**, which stores suggested time slots and final selections; the **Interactions DB**, which tracks how users interact with the main features; the **Notifications DB**, which records reminders, notification timestamps, delivery status, and user responses after notifications; and the **System Logs DB**, which contains technical information such as requests, response times, and errors. Together, these databases provide the raw data required to answer the proposed Business Questions.

![VDM](https://raw.githubusercontent.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/main/Sprint-1/Evidence/VDM.png)
---

## 8. Functional Scenarios
Each scenario uses the book's framework: **user action**, **system response**, **execution context**. Together they cover the four workflows defined in [[Micro Sprint 3– Defining a solution]] and the four core features selected by dot voting in [[Micro Sprint 02 – Design Thinking]].

### 8.1: Connect a personal calendar during onboarding

| | |
|---|---|
| **User action** | A newly registered user taps "Connect calendar", selects Google Calendar, and grants read access to free/busy information through the provider's consent screen. |
| **System response** | The system completes the OAuth exchange, imports only free/busy blocks for the next eight weeks, discards event titles, locations and attendee lists at ingestion, displays a confirmation showing the number of blocks imported and the date range covered, and registers a background sync job. |
| **Execution context** | First launch, on-campus Wi-Fi, user has an active Google account already signed in on the device. The user has been shown the privacy notice stating that event details are never stored. |

### 8.2: Import availability manually when no calendar is connected

| | |
|---|---|
| **User action** | A user who declined calendar access opens the availability editor and paints recurring free blocks onto a weekly grid. |
| **System response** | The system saves the blocks as a recurring availability template, marks the user's availability source as "manual", and immediately makes the user eligible for inclusion in group slot computation. |
| **Execution context** | Any time after onboarding. The user has explicitly refused provider access, which is a supported path and not an error state. |

### 8.3: Compare schedules with a friend before proposing anything

| | |
|---|---|
| **User action** | A user selects one friend from their contact list and taps "Compare schedules". |
| **System response** | The system intersects both users' free/busy blocks and renders a week view in which shared free windows are highlighted and each participant's busy time is shown as an unlabelled coloured band with no title, location or attendee information. The user can page forward and back by week. |
| **Execution context** | Both users have connected or declared availability; the viewing user has an accepted friend relationship with the other, which is the precondition for any availability visibility. |

### 8.4: Generate ranked common slots for a group

| | |
|---|---|
| **User action** | An organizer selects a group of five friends and requests suggested meeting times for the coming week, specifying a duration of two hours. |
| **System response** | The availability engine intersects all six calendars, applies each member's declared preferences (preferred hours, minimum notice, maximum travel time), and returns a ranked list of candidate slots. Each candidate shows the number of fully available members and the number with a soft conflict, without revealing what the conflict is. |
| **Execution context** | Mid-semester weekday, all members synced within the last 24 hours, request issued over mobile data from a campus building. |

### 8.5: Create an activity from a suggested slot

| | |
|---|---|
| **User action** | The organizer selects the top-ranked slot and completes the activity form with a title, a venue and an optional description, then taps "Create". |
| **System response** | The system persists the activity in draft state, resolves the venue against the maps provider to attach travel-time and parking context, generates one invitation per selected participant, dispatches them, and moves the activity to "awaiting responses" while displaying a live response tracker to the organizer. |
| **Execution context** | Organizer has an active connection; venue is within the Bogotá metropolitan area covered by the maps provider. |

### 8.6: Respond to an invitation

| | |
|---|---|
| **User action** | An invited participant opens the push notification and taps "Join" (or "Can't make it") on the invitation card. |
| **System response** | The system records the response with a timestamp, updates the organizer's tracker and every participant's activity view in near real time, provisionally reserves the slot in the participant's ParchApp availability on acceptance, and cancels any pending reminders for that participant. |
| **Execution context** | Participant is off campus on mobile data, responding from the lock-screen notification without opening the app to a specific screen. |
### 8.7: Automatic confirmation on reaching quorum

| | |
|---|---|
| **User action** | The final participant needed to reach the group's configured quorum accepts the invitation. |
| **System response** | The system transitions the activity from "awaiting responses" to "confirmed", locks the date, time and location against further modification, writes the confirmed block into every attending participant's availability, and notifies all members, including those who declined, that the plan is final. |
| **Execution context** | Quorum threshold was set at group creation. This transition occurs without any organizer action, which is the behaviour selected by dot voting in MS2 to eliminate decision paralysis. |

### 8.8: Re-propose after failing to reach quorum

| | |
|---|---|
| **User action** | The organizer opens an activity whose response window has closed below quorum and taps "Propose another time". |
| **System response** | The system re-runs the availability engine excluding the rejected slot, presents the next-ranked alternatives annotated with which members were unavailable last time, and on selection dispatches a new invitation round that preserves the responses already given by members whose availability has not changed. |
| **Execution context** | At least one participant declined or the response deadline elapsed. Second and subsequent rounds are capped to prevent the repeated-rescheduling loop identified in the Problem 1 interviews. |

### 8.9: Consult travel time and parking before confirming

| | |
|---|---|
| **User action** | An invited participant taps the venue on an activity card before responding. |
| **System response** | The system queries the maps provider and displays, for that participant's declared origin zone, the estimated travel time by their preferred transport mode, the available alternatives, and parking availability and price near the venue. Estimates are shown per participant, not shared with the group. |
| **Execution context** | Participant commutes from outside central Bogotá; the query runs at request time rather than at invitation dispatch so estimates stay current. |

### 8.10: Receive a reminder for a pending response

| | |
|---|---|
| **User action** | A participant takes no action on an invitation and the configured reminder interval elapses. |
| **System response** | The system sends a single push reminder containing the activity summary and inline Join / Can't-make-it actions, suppresses further reminders for that participant if the reminder cap is reached, and records dispatch, delivery and outcome for the notification analytics. |
| **Execution context** | Reminder cadence derives from the analysis in BQ6; the participant may have notifications batched or the device in do-not-disturb, in which case the reminder queues rather than being dropped. |

### 8.11: Warn about a conflicting pending invitation

| | |
|---|---|
| **User action** | A participant opens an invitation whose proposed slot overlaps a different activity they have already provisionally accepted. |
| **System response** | The system displays a conflict warning naming the overlapping ParchApp activity and its time, offers the choice to decline, to accept and release the earlier provisional hold, or to defer, and blocks silent double-booking. |
| **Execution context** | Multiple groups are proposing plans in the same week, the situation described in Gabriel Pinto's PAS on overlapping tentative invitations. |

### 8.12: Assign and track a task on the shared activity board

| | |
|---|---|
| **User action** | Within a confirmed activity, the organizer creates a task ("book the table"), assigns it to a participant, and sets a due time. |
| **System response** | The system adds the task to the activity's shared board, notifies the assignee once, exposes the task's status to all participants, and updates the board when the assignee marks it complete, without generating a message in any chat. |
| **Execution context** | Confirmed activity with two or more participants; addresses the organizer-burnout finding by making the distribution of work visible rather than implicit. |


---

## 9. Quality Scenarios
Each scenario uses the book's framework: **scenario name**, **quality attributes**, **app status and context**, **changes in the context**, **system reaction**.

### 9.1: Slot computation under load

| | |
|---|---|
| **Quality attributes** | Performance, scalability |
| **App status and context** | Organizer requests suggested slots for a group of 8, each with a densely populated eight-week calendar, during the 18:00–20:00 peak. |
| **Changes in the context** | Concurrent requests rise to 500 per minute across the user base as the evening planning peak begins. |
| **System reaction** | The engine returns ranked slots within 2 s at the 95th percentile. Beyond that budget it serves the last cached intersection for the group, flags it as "computed N minutes ago", and completes the fresh computation in the background, updating the view when ready. It never blocks the UI thread. |

### 9.2: Eventual connectivity while commuting

| | |
|---|---|
| **Quality attributes** | Availability, reliability, offline operation |
| **App status and context** | A participant opens ParchApp on TransMilenio to check a confirmed activity and respond to a second invitation. |
| **Changes in the context** | The device loses network coverage entirely for four minutes inside a station, then reconnects on a weak mobile signal. |
| **System reaction** | Cached activities, invitations and availability render from local storage with an "offline" indicator. The response the user taps is queued locally with its original timestamp, and on reconnection is transmitted and reconciled server-side using that timestamp, so a response made offline is not treated as late. No user-visible error is shown for the outage itself. |
### 9.3: Calendar provider outage

| | |
|---|---|
| **Quality attributes** | Fault tolerance, interoperability, graceful degradation |
| **App status and context** | Background sync runs on schedule against Google Calendar and Outlook for all connected users. |
| **Changes in the context** | The Google Calendar API begins returning 5xx errors and continues for two hours. |
| **System reaction** | The sync client applies exponential backoff with jitter rather than retrying tightly. Affected users' availability is served from the last successful snapshot, labelled with its age. If the snapshot exceeds 48 hours, affected members are marked "availability stale" in slot computation and their blocks are treated as soft rather than hard constraints. Outlook users are unaffected. The failure is recorded against BQ2. |

### 9.4: Energy consumption during background sync

| | |
|---|---|
| **Quality attributes** | Energy efficiency, resource management |
| **App status and context** | The app is backgrounded on a participant's phone during a full academic day with the screen mostly off. |
| **Changes in the context** | Battery level falls below 20% and the operating system enters low-power mode. |
| **System reaction** | Sync frequency drops from every 30 minutes to opportunistic sync only when charging, on unmetered Wi-Fi, or when the app is foregrounded. Location-derived travel estimates are suspended. Push notification delivery is unaffected, since a missed invitation is a worse outcome for the user than a marginal battery cost. |

### 9.5: Privacy of calendar contents

| | |
|---|---|
| **Quality attributes** | Confidentiality, privacy by design |
| **App status and context** | A user has synced a personal calendar containing private events, and is comparing schedules with a group. |
| **Changes in the context** | Another group member opens the comparison view, and separately an analytics query is issued against the availability store. |
| **System reaction** | The comparison view renders only unlabelled busy bands; no title, location, attendee or description is retrievable through any client API, because none is persisted, the ingestion pipeline discards them before write. The analytics store receives free/busy intervals only. Attempting to query event content returns no such field, rather than an empty or redacted value. |

### 9.6: Local storage growth and cache eviction

| | |
|---|---|
| **Quality attributes** | Resource management, performance |
| **App status and context** | A heavy user has six months of activity history, cached avatars and map tiles held on a device with limited free storage. |
| **Changes in the context** | Device free space drops below 500 MB and the OS signals storage pressure. |
| **System reaction** | The cache manager evicts in a fixed priority order or map tiles, then avatars, then activity history older than 60 days while pinning upcoming activities, pending invitations and the current availability snapshot, which must remain available offline. Evicted history is re-fetchable on demand. Total on-device footprint stays under a declared ceiling. |

### 9.7: Concurrent responses on the quorum boundary

| | |
|---|---|
| **Quality attributes** | Data consistency, correctness under concurrency |
| **App status and context** | An activity requires four acceptances and currently has three. |
| **Changes in the context** | Two participants tap "Join" within the same 100 ms window from different devices. |
| **System reaction** | Quorum evaluation and the confirmed-state transition execute inside a single atomic operation. Exactly one transition to "confirmed" occurs, exactly one confirmation notification is dispatched per member, and both responses are recorded. No duplicate calendar block is written to any participant's availability. |

### 9.8: Notification volume and user attention

| | |
|---|---|
| **Quality attributes** | Usability, user retention |
| **App status and context** | A student belongs to five active groups, each coordinating a plan in the same week. |
| **Changes in the context** | Invitations, reminders and confirmations from all five groups would otherwise generate more than fifteen pushes in a single day. |
| **System reaction** | The notification service coalesces non-urgent items into a single digest per time window, enforces a daily per-user cap, and exempts only time-critical events (an activity confirming or being cancelled within the next two hours). The user can mute a group without leaving it. Opt-out events are recorded against BQ14. |

### 9.9: Maps provider latency

| | |
|---|---|
| **Quality attributes** | Responsiveness, graceful degradation |
| **App status and context** | A participant opens the travel-time and parking view for a venue before deciding whether to attend. |
| **Changes in the context** | The maps provider responds slowly, exceeding 3 s. |
| **System reaction** | The activity card renders immediately with the venue name and address; travel and parking data load progressively into placeholder rows. If the provider does not respond within 8 s, the view shows a straight-line distance estimate and a retry control instead of a spinner, and the user can still accept or decline without the estimate. Transport data never gates the response action. |

### 9.10: Scaling to campus-wide adoption

| | |
|---|---|
| **Quality attributes** | Scalability, modifiability |
| **App status and context** | The pilot runs with roughly 500 users across one faculty. |
| **Changes in the context** | Adoption grows to 15,000 users across the university within one semester, with activity volume growing faster than user count as group sizes rise. |
| **System reaction** | Slot computation scales horizontally because intersections are computed per group and are independent; group availability snapshots are cached with invalidation driven by sync events rather than a fixed timer. The analytics pipeline runs on aggregated batches rather than per request. The p95 latency budget in BQ1 holds without a change to the client. |

### 9.11: Authentication and session integrity

| | |
|---|---|
| **Quality attributes** | Security, integrity |
| **App status and context** | A user is signed in on a personal phone with an active session and stored provider refresh tokens. |
| **Changes in the context** | The device is lost, and the user signs in on a replacement device and revokes the old session. |
| **System reaction** | Provider tokens are held in the platform keystore, never in application-readable storage or logs. Session revocation invalidates the old device's tokens server-side on its next request, and the old device retains no readable availability cache after revocation. Calendar access can be withdrawn independently of the ParchApp account, and withdrawing it deletes the stored free/busy snapshot. |

### 9.12: Responsiveness of the availability grid on low-end devices

| | |
|---|---|
| **Quality attributes** | Usability, performance, multithreading |
| **App status and context** | A user on an entry-level Android device opens the group comparison view for six participants across a four-week range. |
| **Changes in the context** | The user scrolls rapidly through weeks while a background sync is writing new blocks to local storage. |
| **System reaction** | Intersection and rendering work runs off the main thread; the grid maintains smooth scrolling with no dropped-frame stutter perceptible to the user. Newly synced blocks are applied at a scroll-idle boundary rather than mid-gesture, so content does not shift under the user's finger. The view remains interactive throughout, it is never replaced by a blocking loading state. |


---

