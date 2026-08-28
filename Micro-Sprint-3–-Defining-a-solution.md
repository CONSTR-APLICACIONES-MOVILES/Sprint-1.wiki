

## Objective

Describe the brainstorming process, the evaluation and selection of the final idea, the proposed solution, and the user-centered design artifacts (empathy maps and personas) developed during this microsprint.

---

# 1. Brainstorming Process
## Recap & Ideation Methodology
During MS2, our team conducted a structured Human-Centered Design (HCD) brainstorming session to address the scheduling, coordination, and administrative burden identified during the user research phase. The ideation was grounded in the pain points uncovered across user interviews, What How Why Who analyses, and the User Journey Maps (such as Laura’s experience managing group dynamics, transit friction from Chía to UniAndes, and communication overload).
* [Jour Map 1](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/blob/main/micro-sprints/MS2/Images/Journey%20Map.jpg)
* [Jour Map 2](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/blob/main/micro-sprints/MS2/Images/Journey_Map_2.jpg)


To map these concepts systematically, all generated ideas were evaluated on a two-axis matrix comparing Innovation vs. Implementation Difficulty:

The session yielded a wide array of solutions across four strategic quadrants:
* **The Rational Choice (Low Difficulty, Low Innovation)**:
  * Baseline workarounds like shared Google Calendars, WhatsApp polls, and fixed weekly meeting slots.
* **The Most Likely to Delight (Low Difficulty, High Innovation)**:
  * User-centric features addressing core friction points directly, including dedicated mobile availability views, carpool matchers, and automated decision lock-in.
* **The Long Shot (High Difficulty, High Innovation)**:
  * Advanced systems leveraging autonomous AI negotiation, real-time parking predictive sensors, and direct university API schedule syncs.

* **Unfeasible / Impossible (High Difficulty, Low Innovation)**:
  * High-cost or high-friction approaches like physical campus touchscreens, manual location check-ins, or rigid standing recurring time slots.

To select the features for low-fidelity prototyping (blueprints), the team conducted a Dot Voting session on the prioritization board. Team consensus concentrated heavily on four core post-its in the "Most Likely to Delight" quadrant:


Matriz de Priorización (Innovation vs. Difficulty) | Sesión de Dot Voting (Selección de Ideas)
-- | --
 <img width="1496" height="303" alt="How Now Wow Matrix" src="https://github.com/user-attachments/assets/dd0e75b0-6696-4ef7-90f3-0e13047d6895" /> |  ![Journey Map](https://raw.githubusercontent.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/main/micro-sprints/MS2/Images/brainstorming.jpg) 


### Selected Core Features from MS2:
Building directly upon the foundational features selected during MS2, the following Smart Features have been derived to enhance automation, reduce cognitive load, and streamline university group dynamics:

1. **Centralized Smart Calendar Integration Hub**
   * Derivation: Evolved from the Overlapping Free-Block Sync feature.
   * Functionality: Automatically aggregates schedule data across university course portals (Banner/Sistemas), personal Google Calendars, and Outlook accounts to highlight real-time overlapping free windows without exposing private event details.

2. **Smart Task & Group Scheduler Engine**
   * Derivation: Evolved from the Agent-Assisted Creation and Quick Voting Widgets.
   * Functionality: An automated recommendation engine that analyzes member availability to propose optimal meeting times, auto-assigns split workload tasks based on workload intensity, and triggers gentle push notifications for upcoming shared deadlines to avoid communication spam.

3. **AI-Powered Peer Matching & Micro-Study Groups**
   * Derivation: Evolved from the Smart Carpool / Group Commute Matcher concept.
   * Functionality: An intelligent algorithm that matches students enrolled in identical courses based on complementary study habits, shared commute windows (Chía-Bogotá routes), and mutual downtime to form spontaneous study sessions or shared trips.

4. **Interactive Shared Kanban & Live Status Tracker**
   * Derivation: Evolved from the Instant Attendance & Transit Status Tracker.
   * Functionality: A lightweight collaborative dashboard integrating live member availability statuses ("In Transit", "On Campus", "Busy") with task assignment boards for team projects, ensuring full transparency without requiring manual check-in messages.
---

# 2. Problem Description & Decision Process

**PROBLEM**

University students experience significant difficulties organizing group activities because identifying mutually available time slots is often time-consuming and inefficient. The fragmentation of schedules across lectures, commute times (e.g., traveling from neighboring towns), study sessions, and personal obligations leads to communication delays, reduced group productivity, and increased decision fatigue.

**DECISION PROCESS**


After completing the ideation phase, our team entered the convergence stage to determine which concepts would be developed into the semester project. During the brainstorming session, a wide variety of ideas were generated without evaluating their feasibility, encouraging creativity and allowing the exploration of both conventional and innovative approaches. These ideas were then organized using an Innovation vs. Difficulty Matrix, which helped visualize the solution space and group concepts according to their implementation complexity and level of innovation.

To select the final concept, we applied the Dot Voting technique. Each team member was assigned voting dots to evaluate the proposed ideas based on three main criteria: user impact, implementation feasibility, and alignment with the needs identified during the empathy stage. This collaborative process allowed the team to prioritize the concepts that provided the greatest value while remaining achievable within the scope of the project.

The ideas receiving the highest number of votes were combined to define the initial MVP. The selected concept is a dedicated mobile application for coordinating group activities, centered around four key features: automatic comparison of friends' schedules to identify overlapping availability, privacy-preserving calendar synchronization, quick voting mechanisms to confirm activities, and an intelligent assistant that simplifies the creation and coordination of events. 

---

# 3. Empathy Maps


## Empathy Map 1 (**Juan David Guzmán Casadiego**)
Laura’s Empathy Map synthesizes the experience and frustrations of an Environmental Engineering student attempting to coordinate group activities with her peers. Across its four quadrants, it highlights the stark contrast between her desire to relax during her free time and the heavy logistical reality of planning an outing: while under Thinks and Feels she experiences stress, migraines, and resentment from single-handedly taking on the exhausting, unacknowledged role of the "group mom," under Sees and Does she faces chaotic WhatsApp groups where information gets buried under stickers, forcing her to manually research movies, budgets, and parking options, or call people one by one to finalize a plan that often ends up being canceled at the last minute.

![Empathy Map 1](https://raw.githubusercontent.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/main/micro-sprints/MS3/images/EmpathyMapJuanDavid.png)

---

## Empathy Map 2

Mariana's Empathy Map helped us move beyond scheduling conflicts and better understand the person behind the problem. It revealed that students constantly balance academic responsibilities, social commitments, and personal well-being while trying to maintain meaningful relationships with their friends. Although they genuinely enjoy spending time together, the effort required to coordinate plans often leads to frustration, uncertainty, and disappointment. This exercise allowed us to recognize not only what students do, but also how they think and feel throughout the process, reinforcing the importance of designing solutions that reduce stress and make social coordination feel effortless.

![Empathy Map 2](https://raw.githubusercontent.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/main/micro-sprints/MS3/images/Empathy%20map%20gabriel%20polania.png)
---

## Empathy Map 3 (David Alfonso Perez Rojas)

This empathy map complements the previous analysis by focusing on the positive aspects of Mariana’s experience when organizing activities with her friends. It shows that planning ahead, having clear information, and considering everyone’s schedules and responsibilities can make coordination easier. As a result, students can feel more motivated, included, and comfortable participating in activities while enjoying meaningful time with their friends.

![Empathy Map 1](https://raw.githubusercontent.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/main/micro-sprints/MS3/images/EmpathyMapDavidPer.png)
---

## Empathy Map 4 (Jhon Gerardo Vega Medina)

Felipe's Empathy Map shows the experience of an eighth-semester Industrial Engineering student who usually ends up organizing the group plans, like going to the gym or planning a trip. In Thinks and Feels, he blames himself when he does not follow his own schedule, and he gets frustrated and guilty when a plan falls apart at the last minute. He also worries that his friends get disappointed with the plans he proposes, but he feels happy when everyone's time actually matches. In Sees and Does, he notices that his friends' schedules change all the time and that plans get canceled inside the same WhatsApp group. Because of this, he keeps his phone ready for any call, blocks his own calendar with reminders, and even has to think about what he is going to wear. When a friend cancels last minute, he goes to the activity alone or just postpones it.

![Empathy Map 4](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/blob/main/micro-sprints/MS3/images/Empathy_Map_Jhon_Vega.png)

---

## Empathy Map 5 (Tatiana Perez)
Laura's Empathy Map helped us see more than just problems with scheduling. It showed us the real person behind the problem. Laura usually feels responsible for making group plans work, even when it is difficult. She worries about leaving someone out if they do not have a car, and she spends a lot of time comparing prices and places before choosing one. Although she loves spending time with her friends, all this hard work makes her feel stressed, anxious, and tired of making decisions. This activity helped us understand not only what Laura does, but also what she thinks and feels. It also showed us how important it is to find ways to make group planning easier and less stressful for everyone.

![Empathy Map 5](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/blob/main/micro-sprints/MS3/images/EmpathymapTatianaPerez.png)



---


## Empathy Map 6 (Gabriel R. Pinto)

Here, it is represented a university student whose participation in group activities is strongly affected by transportation and travel time. Even when the student is technically available, distance, traffic, and mobility options may prevent participation. The map highlights the need to consider commuting conditions together with schedule availability when coordinating plans.

![Empathy Map 6](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/blob/main/micro-sprints/MS3/images/EmpathyMapGabrielPinto.png)
---

# 4. Personas

## Persona 1 LAURA

Laura’s Persona Map is based on user-centered design research conducted with university students. Laura represents the profile of a student with a highly dynamic lifestyle who faces constant challenges in time management and the coordination of her daily activities.

![Persona 1](https://raw.githubusercontent.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/main/micro-sprints/MS3/images/persona1.png)


---

## Persona 2

Mariana’s Persona Map represents the profile of a student with a demanding academic schedule who values spending time with friends but frequently struggles to coordinate group activities due to conflicting schedules, changing commitments, and the effort required to organize everyone.


![Persona 2](https://raw.githubusercontent.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/main/micro-sprints/MS3/images/persona2.png)

---

## Persona 3 
Felipe Rojas persona represents a highly organized university student who manages his personal schedule effectively but struggles when coordinating with other people’s changing availability. He relies on digital calendars and messaging apps and values solutions that reduce repetitive coordination, identify shared free periods, and minimize last-minute cancellations.

![Persona 3](https://raw.githubusercontent.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/main/micro-sprints/MS3/images/Persona%20TemplateGabriel%20Pinto.png)

---
# 5. Solution Description

The proposed solution is ParchApp, a mobile application designed to simplify the coordination of group activities among university students by centralizing the entire planning process within a single platform. Instead of relying on fragmented communication across multiple messaging applications and manually comparing individual schedules, SyncOp provides an integrated environment where users can manage availability, organize activities, and coordinate plans more efficiently.

The platform is composed of several interconnected modules that work together to support the complete coordination process. These include friend and group management, schedule synchronization and comparison, automatic common availability detection, activity creation and invitation management, and participant confirmation. In addition, the application incorporates intelligent features that enhance decision-making by automatically recommending the most suitable meeting times based on users' shared availability and contextual information.

Rather than focusing solely on scheduling, SyncOp is designed to support the entire lifecycle of organizing a group activity—from identifying the best opportunity to meet, to confirming participation and finalizing the event. By integrating these functionalities into a single user experience, the application reduces communication overhead, minimizes organizer effort, and enables students to spend less time coordinating and more time engaging in meaningful social and academic activities.

From a technical perspective, SyncOp works across four main layers. 
The front-end shows a visual calendar where common free slots appear 
after comparing participants' schedules. When a user selects a time, 
the app sends an API call to the front interface layer, which registers 
the vote and forwards it to the backend. The backend then runs an 
algorithm that calculates the optimal meeting times based on all 
participants' availability. Finally, the system data layer stores the 
results by updating the database, which also receives continuous 
schedule updates through Calendar API integrations like Google Calendar. 
When viewing an activity, the app additionally queries a Maps API to 
show estimated travel time and nearby parking availability.

![Draft](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/blob/main/micro-sprints/MS3/images/draftv1.1.jpeg)

The following workflows describe each of these functionalities in detail and explain how they collectively address the challenges identified throughout the user research process.

## Workflow 1: create an activity

This workflow illustrates the primary interaction between the organizer and the application. The process begins by selecting one or more friends whose schedules will be compared. The system automatically analyzes their availability and generates multiple common time slots ranked according to participant availability. The organizer can then review the suggested options, select the most convenient one, and create an activity by adding relevant details such as the title, location, and description. Finally, invitations are sent to all selected participants. This workflow eliminates the need for manually comparing schedules and significantly reduces the time required to organize group activities.

![Flow Chart create an activity](https://raw.githubusercontent.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/main/micro-sprints/MS3/images/Flow%20Chart%20create%20an%20activity.jpg)

## Workflow 2: Respond an activity

This workflow represents the experience of invited participants after an activity has been proposed. Users receive a notification containing the activity details, including the proposed date, time, location, and attendees. After reviewing the information, they can quickly respond by accepting or declining the invitation. Their response is automatically communicated to the organizer, allowing the planning process to continue without lengthy conversations or repeated follow-up messages. This interaction streamlines participation while keeping every member informed throughout the decision-making process.

![Flow Chart respond an activity](https://raw.githubusercontent.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/main/micro-sprints/MS3/images/Flow%20Chart%20respond%20an%20activity.jpg)

## Workflow 3: Voting and Confirmation

This workflow combines the perspectives of both the organizer and the participants to illustrate the complete coordination cycle. After creating and sending an activity proposal, the organizer waits for participants' responses while the invited users review the proposal and confirm their availability. Once enough participants have accepted the invitation, the activity is automatically confirmed and finalized. If participation is insufficient, the organizer can modify the proposal and initiate another coordination cycle. This collaborative workflow demonstrates how the application transforms a traditionally fragmented and time-consuming process into a structured, transparent, and efficient experience that minimizes communication overhead and improves group decision-making.

![Flow Chart Voting and Confirmation](https://raw.githubusercontent.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/main/micro-sprints/MS3/images/Flow%20Chart%20voting.jpg)

## Workflow 4: Compare a Friend's Schedule

This workflow illustrates how users can compare their schedule with one or more friends to quickly identify overlapping availability before proposing an activity. After selecting a friend or a group, the application displays a visual comparison of everyone's availability while preserving the privacy of personal calendar details. Users can browse different days or weeks, immediately identify common free time slots, and select one to initiate a new activity. By replacing manual schedule comparison with an intuitive visual interface, this workflow reduces the effort required to coordinate plans and enables users to make faster, more informed decisions when organizing group activities.

![Flow Chart Voting and Confirmation](https://raw.githubusercontent.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/main/micro-sprints/MS3/images/Flow%20Chart%20compare%20schedule.jpg)
---
## STITCH RECREATION:
[Visual representation of all the process](https://stitch.withgoogle.com/preview/13205330131433451771?node-id=a18a8e86fde44be18e7779d664ee672e)
