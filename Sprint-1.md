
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

## 1.2 Proposed Solution — ParchApp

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


ParchApp could also provide an **Activity Marketplace** where businesses, universities, and student organizations publish activities relevant to student groups. Examples include cultural events, sports activities, workshops, student events, and recreational experiences. Partners could pay through promoted listings, sponsored campaigns, or commissions on registrations and bookings.

---


### Privacy and Monetization

Although user data could theoretically become another source of revenue, ParchApp does **not** base its revenue model on selling individual calendar or behavioral information.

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

ParchApp's **North Star Metric (NSM)** is the number of group activities that successfully reach a confirmed state through the platform each month.

This metric represents the core value delivered by ParchApp: helping a group move from **coordination and uncertainty to an actual agreed plan**.


### Key Input Metrics

- **Activity confirmation rate:** percentage of created activities that become confirmed.
- **Time to confirmation:** average time from activity creation to group confirmation.
- **Participant response rate:** percentage of invited participants who respond.
- **Returning groups:** percentage of groups that organize another activity through ParchApp.

---
## 2. Problem–Alternative–Solution (PAS)

---

## PAS Diagrams JUAN DAVID GUZMÁN

### Group Event Participant
| Problem | Alternative | Solution |
| :--- | :--- | :--- |
| I struggle to find a common free time slot for group activities with my peers. | - I send multiple back-and-forth messages in group chats.<br>- I manually compare everyone's individual static calendars. | An automated scheduling assistant that cross-analyzes member availability and suggests optimal time slots. |
| I often miss event updates or forget to confirm my attendance on time. | - I rely on manual reminders sent by the organizer.<br>- I scroll through long chat histories to find event details. | An automated notification system with real-time RSVP status tracking and smart push alerts. |

## PAS Diagrams Gabriel Polania

### Group / Event Organizer
| Problem | Alternative | Solution |
| :--- | :--- | :--- |
| Organizers waste significant time chasing down members for event confirmations. | - Manually calling or messaging individual participants repeatedly.<br>- Keeping track of responses using personal notes or spreadsheets. | A centralized dashboard displaying real-time response statuses with automated follow-up nudges. |
| It is difficult to balance group budget preferences when selecting activity venues. | - Debating price limits across long messaging threads.<br>- Polling members manually using third-party survey forms. | An integrated voting feature with price-range filters and automatic total cost estimates during venue selection. |

---

## PAS Diagrams Gabriel R. Pinto

### Calendar/energy Mismatch
| Problem | Alternative | Solution |
| :--- | :--- | :--- |
| A free slot in my calendar does not always mean that I have enough energy, or willingness to participate, so I sometimes accept plans that I later cancel.| - I explain my personal restrictions repeatedly in each group chat.<br>- I create artificial busy blocks in my calendar to prevent others from suggesting inconvenient times. | Privacy-safe availability preferences that consider preferred hours, minimum notice, and maximum travel time when ranking possible activity slots. |
| I receive tentative invitations from different groups through separate chats, so I may commit to overlapping activities before any of them appears in my calendar.  | - I create provisional calendar events manually for every possible plan.<br>- I search through different chats and compare invitations before responding. | A centralized pending-invitations view that temporarily reserves proposed time slots and warns the user about conflicts before confirming attendance. |

---

## PAS Diagrams TATIANA PEREZ 

### Option 1: Transportation and Inclusion
| Problem | Alternative | Solution |
| :--- | :--- | :--- |
| When a venue is chosen, there is no visibility of who can actually reach it, so members without a car or who commute from outside Bogotá are excluded or drop out at the last minute. | - Asking one by one in the chat who has a car and who needs a ride.<br>- Defaulting to a central location even when it is inconvenient for most of the group. | A location view that estimates travel time and transport options per participant and flags members for whom the proposed venue is unreachable, before the activity is confirmed. |

### Option 2: Privacy in Schedule Sharing
| Problem | Alternative | Solution |
| :--- | :--- | :--- |
| Students avoid sharing their calendar because it exposes personal events they do not want the group to see, so availability stays hidden and coordination stalls. | - Sharing only a vague verbal summary of when they are free.<br>- Sending a screenshot of the calendar with parts cropped or hidden. | A comparison view that syncs the calendar but exposes only free/busy blocks, never event titles, locations or participants. |

---

## PAS Diagrams DAVID PEREZ
### Problem 1: User with Variable Availability

| Problem | Alternative | Solution |
| :--- | :--- | :--- |
| My schedule changes frequently, making it difficult to keep my availability updated. | - Manually report every change in the group chat.<br>- Check my calendar before each activity. | A dynamic calendar that automatically updates availability and notifies the group about changes. |

### Problem 2: Group Task Management

| Problem | Alternative | Solution |
| :--- | :--- | :--- |
| Group tasks are not clearly distributed, causing some responsibilities to be forgotten. | - Assign responsibilities through group chats.<br>- Use external lists or shared documents. | A centralized dashboard for assigning tasks, responsible members, deadlines, and progress status. |


### PAS Diagrams JHON VEGA

#### 1. Schedule-Bound Organizer

| Problem | Alternative | Solution |
|---|---|---|
| I schedule only the start time of an activity, so transport and preparation time stay invisible until they cause a delay. | - I mentally pad a few extra minutes as a guess.<br>- I just accept arriving late or rushing. | A plan builder that automatically adds estimated travel and prep time around each activity block. |
| When my own schedule slips, I feel it's entirely my fault, and the group only finds out once I'm already late. | - I message the group apologizing after the fact.<br>- I say nothing and hope no one notices. | An automatic "running behind" status that notifies the group the moment a personal conflict appears. |

#### 2. Stranded Participant

| Problem | Alternative | Solution |
|---|---|---|
| When a friend cancels minutes before an activity, I'm left with an empty block I can't use for anything else. | - I accept the lost time.<br>- I text other friends one by one to see who's free. | A one-tap "find a replacement plan" feature that surfaces other available friends within the same freed slot. |
| My personal calendar keeps me organized, but it doesn't talk to my friends' calendars, so coordination restarts from zero every time. | - I manually re-share my availability in the group chat every time. | A one-time calendar connection that keeps a standing, privacy-safe view of the group's overlapping free time. |


---

## 3. Context Canvas

### 3.1 Context Canvas

### 3.2 Context Canvas Description


---

## 4. Personas

### 4.1 Prospective Persona 1


![Revenue Model](https://raw.githubusercontent.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/main/Sprint-1/Evidence/Persona1.png)

#### Persona Description

Tomas usually receives invitations rather than creating plans himself, his main challenge is deciding whether he can realistically commit without creating conflicts with his schedule or disappointing the group later. He needs clear information about time, location, transportation, and plan status so he can respond quickly, avoid unnecessary coordination effort, and participate without losing control over his own time.

### 4.2 Prospective Persona 2


![Revenue Model](https://raw.githubusercontent.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/main/Sprint-1/Evidence/Persona2.png)

#### Persona Description

Mariana represents a university student with a demanding academic schedule who values spending time with friends but must constantly balance social activities with classes. She needs group coordination to require less effort, provide enough context in advance, and help her make confident participation decisions without sacrificing important responsibilities.

### 4.3 Prospective Persona 3
#### Persona Artifact
#### Persona Description

### 4.4 Analytics Persona
#### Persona Artifact
#### Persona Description


---

## 5. Empathy Maps

### 5.1 Empathy Map 1
#### Thinks
#### Sees
#### Feels
#### Does
#### Related Problems

### 5.2 Empathy Map 2
#### Thinks
#### Sees
#### Feels
#### Does
#### Related Problems

### 5.3 Empathy Map 3
#### Thinks
#### Sees
#### Feels
#### Does
#### Related Problems

### 5.4 Empathy Map 4
#### Thinks
#### Sees
#### Feels
#### Does
#### Related Problems


---

## 6. Business Questions

## Business Questions

The following Business Questions (BQs) define the information and knowledge that can be obtained from ParchApp's data through an analytics engine. Each question was formulated according to its intended purpose, considering technical performance, direct user experience improvement, feature analysis, potential benefits from data, and questions that combine multiple purposes.

## Business Questions

The following Business Questions (BQs) define the information and knowledge that can be obtained from the application's data through an analytics engine. Each question was formulated according to its intended purpose, considering technical performance, direct user experience improvement, feature analysis, potential benefits from data, and questions that combine multiple purposes.

| ID | Type | Business Question | Justification |
|---|---|---|---|
| **BQ1** | **Type 1 – App Telemetry** | What is the average response time of the availability engine when calculating common time slots for groups of different sizes? | This question evaluates the technical performance of one of the application's core components. The result can help the development team detect performance issues and optimize the availability engine. |
| **BQ2** | **Type 1 – App Telemetry** | What proportion of Calendar API synchronization attempts fail or time out, broken down by calendar provider and network type? | ParchApp depends on synchronized calendar information to calculate availability. Monitoring synchronization failures helps the development team detect whether reliability problems are related to a specific provider, connectivity conditions, or the synchronization process itself. |
| **BQ3** | **Type 2 – Direct User Experience Improvement** | What percentage of the time slots suggested by the recommendation engine are accepted by the organizer without being changed? | Since the application includes a recommendation engine that proposes common time slots, we want to understand how often users trust and accept those suggestions. This information can help us improve the recommendation algorithm so that future suggestions are more aligned with the real preferences and behavior of each group. |
| **BQ4** | **Type 2 – Direct User Experience Improvement** | How often are activity invitations accepted when one or more participants are marked as busy during the proposed time slot? | Since the application compares users' calendars to identify common availability, we want to understand whether a busy calendar block always represents a real scheduling restriction. By analyzing these cases, the availability engine could become more flexible and avoid unnecessarily discarding time slots that users would still be willing to accept. |
| **BQ5** | **Type 2 – Direct User Experience Improvement** | How does the average time required for all participants to respond to an activity invitation vary by group size? | Since the application manages invitations and participant responses, we want to understand how group size affects the coordination process. This information can be used to adapt the experience for larger or smaller groups, for example by adjusting reminder timing or the way pending responses are handled. |
| **BQ6** | **Type 2 – Direct User Experience Improvement** | At what time after an invitation is sent are pending participants most likely to respond to a reminder? | Since the application can notify participants about pending invitations, we want to understand when reminders are most effective. This information can help us improve the notification strategy by sending reminders at moments when users are more likely to respond, reducing unnecessary notifications and helping groups reach a decision faster. |
| **BQ7** | **Type 3 – Feature Analysis** | At which step do most users abandon the activity-creation process: time selection, place selection, activity details, or invitations? | This information allows the development team to identify friction in the activity-creation process and determine which step should be redesigned or simplified. |
| **BQ8** | **Type 3 – Feature Analysis** | Which core coordination functionalities are used least frequently during the process of organizing an activity? | Usage information can help the development team identify functionalities that may need to be redesigned, made more visible, improved, or potentially removed. |
| **BQ9** | **Type 3 – Feature Analysis** | What percentage of created activities use the travel-time and parking information before confirmation, and how does the confirmed-attendance rate differ between activities where it was consulted and activities where it was not? | Transportation was identified as an important contextual factor during the research. This question evaluates whether the travel-information feature is actually being used and whether its use is associated with better participation outcomes, supporting decisions about whether the feature should be maintained, redesigned, or made more visible. |
| **BQ10** | **Type 3 – Feature Analysis** | What proportion of groups connect at least one external calendar, which provider do they choose, and how does the quality of generated suggestions differ between fully synchronized and partially synchronized groups? | Calendar synchronization is a fundamental feature of ParchApp. Measuring its adoption and its relationship with recommendation quality can help the development team determine whether improvements are needed in calendar integration, privacy communication, or manual-availability alternatives. |
| **BQ11** | **Type 4 – Benefits from Data** | Which time periods and campus areas concentrate the highest number of confirmed student activities? | Aggregated activity patterns could provide useful information to third parties such as university organizations or campus services when deciding when and where to offer activities or resources. |
| **BQ12** | **Type 4 – Benefits from Data** | Which combinations of transport mode and origin zone are associated with the highest rate of last-minute cancellation in confirmed activities? | Aggregated and anonymized transportation patterns could provide useful information to universities, mobility services, or other institutional partners interested in understanding which mobility conditions make student participation more difficult. |
| **BQ13** | **Type 5 – Multiple Purposes** | Which recommended time slots achieve the highest confirmation rate, and how can these patterns be used to improve future time recommendations for similar groups? | This question combines direct user experience improvement and feature analysis. The resulting information can support better recommendations for users while also helping the development team refine the recommendation functionality. |
| **BQ14** | **Type 5 – Multiple Purposes** | How do notification volume and timing affect both invitation response rates and users' decisions to disable ParchApp notifications? | This question combines user experience improvement, feature analysis, and application behavior. It helps determine whether reminders improve coordination without creating excessive notification fatigue, allowing ParchApp to balance faster responses with a less intrusive user experience. |


---

## 7. Visualization–Data Map

### 7.1 Data Sources

### 7.2 Visualization–Data Map

### 7.3 VD Map Description


---

## 8. Functional Scenarios

### 8.1 Functional Scenario 01
#### User Action
#### System Response
#### Execution Context

### 8.2 Functional Scenario 02
#### User Action
#### System Response
#### Execution Context

### 8.3 Functional Scenario 03
#### User Action
#### System Response
#### Execution Context

### 8.4 Functional Scenario 04
#### User Action
#### System Response
#### Execution Context

### 8.5 Functional Scenario 05
#### User Action
#### System Response
#### Execution Context

### 8.6 Functional Scenario 06
#### User Action
#### System Response
#### Execution Context

### 8.7 Functional Scenario 07
#### User Action
#### System Response
#### Execution Context

### 8.8 Functional Scenario 08
#### User Action
#### System Response
#### Execution Context

### 8.9 Functional Scenario 09
#### User Action
#### System Response
#### Execution Context

### 8.10 Functional Scenario 10
#### User Action
#### System Response
#### Execution Context

### 8.11 Functional Scenario 11
#### User Action
#### System Response
#### Execution Context

### 8.12 Functional Scenario 12
#### User Action
#### System Response
#### Execution Context


---

## 9. Quality Scenarios

### 9.1 Quality Scenario 01
#### Scenario Name
#### Quality Attribute
#### App Status and Context
#### Change in Context
#### System Reaction

### 9.2 Quality Scenario 02
#### Scenario Name
#### Quality Attribute
#### App Status and Context
#### Change in Context
#### System Reaction

### 9.3 Quality Scenario 03
#### Scenario Name
#### Quality Attribute
#### App Status and Context
#### Change in Context
#### System Reaction

### 9.4 Quality Scenario 04
#### Scenario Name
#### Quality Attribute
#### App Status and Context
#### Change in Context
#### System Reaction

### 9.5 Quality Scenario 05
#### Scenario Name
#### Quality Attribute
#### App Status and Context
#### Change in Context
#### System Reaction

### 9.6 Quality Scenario 06
#### Scenario Name
#### Quality Attribute
#### App Status and Context
#### Change in Context
#### System Reaction

### 9.7 Quality Scenario 07
#### Scenario Name
#### Quality Attribute
#### App Status and Context
#### Change in Context
#### System Reaction

### 9.8 Quality Scenario 08
#### Scenario Name
#### Quality Attribute
#### App Status and Context
#### Change in Context
#### System Reaction

### 9.9 Quality Scenario 09
#### Scenario Name
#### Quality Attribute
#### App Status and Context
#### Change in Context
#### System Reaction

### 9.10 Quality Scenario 10
#### Scenario Name
#### Quality Attribute
#### App Status and Context
#### Change in Context
#### System Reaction

### 9.11 Quality Scenario 11
#### Scenario Name
#### Quality Attribute
#### App Status and Context
#### Change in Context
#### System Reaction

### 9.12 Quality Scenario 12
#### Scenario Name
#### Quality Attribute
#### App Status and Context
#### Change in Context
#### System Reaction


---

## 10. Design Process & Traceability

### 10.1 Research Process

### 10.2 From Observations to Insights

### 10.3 From Insights to Design Opportunities

### 10.4 Ideation Process

### 10.5 Innovation vs. Difficulty Matrix

### 10.6 Dot Voting & Final Selection

### 10.7 From Selected Ideas to Solution Features

### 10.8 Artifact Traceability