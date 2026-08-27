Description
[MS4-Activity description.pdf](https://github.com/user-attachments/files/31373991/MS4-Activity.description.pdf)

## 1. Problem and Solution

### Problem
Across many academic and social environments, individuals struggle to coordinate group activities, track shared availability, or maintain consistent engagement without overwhelming manual effort. This lack of centralized coordination leads to scheduling conflicts, missed deadlines, and fragmented communication across disconnected chat groups and static tools.

### Solution
The platform streamlines activity management and group coordination by integrating dynamic scheduling tools, real-time availability tracking, and automated reminders. Users can set preferences, coordinate group events, and visualize schedules without back-and-forth messaging.

The application consists of three main parts:
1. **User & Preferences Engine:** Allows users to register profiles, define recurring availability windows, set privacy controls, and customize notification parameters.
2. **Event & Task Hub:** Enables users to create, search, and manage shared events or tasks, specifying details such as locations, deadlines, required roles, and participant limits.
3. **Automated Coordination & Matching Service:** Analyzes participant availability and preferences to propose optimal activity time slots and automatically notify relevant members.

### Revenue Model
Our revenue model relies on a freemium structure. Core scheduling, event creation, and basic notifications are free for individual users. Premium tiers are available for organizations, offering advanced team analytics, custom branding, unlimited integrations, and priority automated scheduling.

---

## 2. Analytics Persona

To ensure **SyncOp** evolves through objective insights rather than just assumptions, we introduce **Camila Torres** as our *Analytics Persona*. Unlike our prospective end-users, Camila is a Product Manager focused on the platform's performance metrics. Her primary goals are to analyze behavioral data, identify the root causes of last-minute cancellations, and monitor feature engagement. Incorporating Camila's perspective guarantees that future product iterations are guided by data-driven decisions, maximizing user value without compromising data privacy.

<img width="1236" height="1600" alt="WhatsApp Image 2026-08-27 at 10 09 02" src="https://github.com/user-attachments/assets/32f8311d-49f3-4c35-9a8a-5b2a021b2173" />


---

# 3. Problem-Alternative-Solution (PAS) Hypotheses

---

## PAS Diagrams JUAN DAVID GUZMÁN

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

------

## Context Canvas
 [Ver tablero en Miro](https://miro.com/app/board/uXjVHuQEt7Q=/?share_link_id=433059784090)

![Context](https://raw.githubusercontent.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/main/micro-sprints/MS4/context.png)

------

## Business Questions
# Business Questions

The following Business Questions (BQs) define the information and knowledge that can be obtained from the application's data through an analytics engine. Each question was formulated according to its intended purpose, considering technical performance, direct user experience, feature analysis, potential benefits from data, and questions that combine multiple objectives.

| ID | Type | Business Question | Justification |
|---|---|---|---|
| BQ1 | **Type 1 – App Telemetry** | What is the average response time of the availability engine when calculating common time slots for groups of different sizes? | This question evaluates the technical performance of one of the application's core components. The information can help the development team identify performance issues and optimize the availability engine. |
| BQ2 | **Type 2 – Direct User Experience Improvement** | Which recommended time slots are most likely to be accepted by the selected group based on their previous scheduling decisions? | Historical scheduling behavior can be used to rank the available alternatives and directly present the most relevant recommendations to the organizer. |
| BQ3 | **Type 2 – Direct User Experience Improvement** | How many of the recommended time slots satisfy the availability of all selected participants? | The analytics engine can evaluate the generated recommendations against the participants' availability and directly inform the organizer which alternatives are conflict-free for the entire group. |
| BQ4 | **Type 2 – Direct User Experience Improvement** | Which recommended time slots have previously resulted in the highest activity confirmation rate for groups with similar characteristics? | Historical activity outcomes can be used to prioritize current recommendations, helping users identify the alternatives that are more likely to result in a successfully confirmed activity. |
| BQ5 | **Type 2 – Direct User Experience Improvement** | Which recommended time slot best matches the selected participants' usual availability patterns and the required activity duration? | The system can analyze availability patterns and activity requirements to provide a personalized recommendation directly to the organizer during the scheduling process. |
| BQ6 | **Type 3 – Features Analysis** | At which step do most users abandon the activity-creation process: time selection, place selection, activity details, or invitations? | This information allows the development team to identify friction in the activity-creation feature and determine which step should be redesigned or simplified. |
| BQ7 | **Type 3 – Features Analysis** | What percentage of system-suggested time slots are accepted without being manually changed by the organizer? | This question evaluates the effectiveness of the automatic time-suggestion feature and can support decisions about whether its recommendation logic should be maintained or improved. |
| BQ8 | **Type 3 – Features Analysis** | Which core coordination functionalities are used least frequently during the process of organizing an activity? | Usage information can help the development team identify functionalities that may need to be redesigned, made more visible, improved, or potentially removed. |
| BQ9 | **Type 4 – Benefits from Data** | Which time periods and campus areas concentrate the highest number of confirmed student activities? | Aggregated activity patterns could provide useful information to third parties such as university organizations or campus services when deciding when and where to offer activities or resources.|
| BQ10 | **Type * – Multiple Purposes** | Which recommended time slots achieve the highest confirmation rate, and how can these patterns be used to improve future time recommendations for similar groups? | This question combines Type 2 and Type 3 objectives. The resulting knowledge can improve future recommendations presented to users while also helping the development team evaluate and refine the recommendation functionality. |
