<!-- Template file for README.md for LEIC-ES-2023-24 -->
# OpenClass Development Report

Welcome to the documentation pages of OpenClass!

This Software Development Report, tailored for LEIC-ES-2024-25, provides comprehensive details about OpenClass, from high-level vision to low-level implementation decisions. It’s organised by the following activities. 

* [Business modeling](#Business-Modelling) 
  * [Product Vision](#Product-Vision)
  * [Features and Assumptions](#Features-and-Assumptions)
  * [Elevator Pitch](#Elevator-pitch)
* [Requirements](#Requirements)
  * [User stories](#User-stories)
  * [Domain model](#Domain-model)
* [Architecture and Design](#Architecture-And-Design)
  * [Logical architecture](#Logical-Architecture)
  * [Physical architecture](#Physical-Architecture)
  * [Vertical prototype](#Vertical-Prototype)
* [Project management](#Project-Management)
  * [Sprint 0](#Sprint-0)
  * [Sprint 1](#Sprint-1)
  * [Sprint 2](#Sprint-2)
  * [Sprint 3](#Sprint-3)
  * [Sprint 4](#Sprint-4)
  * [Final Release](#Final-Release)

Contributions are expected to be made exclusively by the initial team, but we may open them to the community, after the course, in all areas and topics: requirements, technologies, development, experimentation, testing, etc.

Please contact us!

Thank you!

* João Pedro Sousa, up202304607@up.pt
* Afonso Caetano, up202303614@up.pt
* Gonçalo Ferreira, up202304562@up.pt
* Daniel Marques, up202306365@up.pt
* Dinis Noronha, up202306120@up.pt
* Emilie Kernivinen, up202306154@up.pt

---
## Business Modelling

Business modeling in software development involves defining the product's vision, understanding market needs, aligning features with user expectations, and setting the groundwork for strategic planning and execution.

### Product Vision

OpenClass connects FEUP students in a collaborative space to share study materials, ask questions, and assess contributions, fostering an engaged and supportive academic community.

<!-- 
Start by defining a clear and concise vision for your app, to help members of the team, contributors, and users into focusing their often disparate views into a concise, visual, and short textual form. 

The vision should provide a "high concept" of the product for marketers, developers, and managers.

A product vision describes the essential of the product and sets the direction to where a product is headed, and what the product will deliver in the future. 

**We favor a catchy and concise statement, ideally one sentence.**

We suggest you use the product vision template described in the following link:
* [How To Create A Convincing Product Vision To Guide Your Team, by uxstudioteam.com](https://uxstudioteam.com/ux-blog/product-vision/)

To learn more about how to write a good product vision, please see:
* [Vision, by scrumbook.org](http://scrumbook.org/value-stream/vision.html)
* [Product Management: Product Vision, by ProductPlan](https://www.productplan.com/glossary/product-vision/)
* [How to write a vision, by dummies.com](https://www.dummies.com/business/marketing/branding/how-to-write-vision-and-mission-statements-for-your-brand/)
* [20 Inspiring Vision Statement Examples (2019 Updated), by lifehack.org](https://www.lifehack.org/articles/work/20-sample-vision-statement-for-the-new-startup.html)
-->


### Features and Assumptions

* Study Notes Access- A comprehensive library of study notes, enabling students to find and review materials for their courses and subjects.
* Course and Subject Navigation - Allowing students to specify their interests and have easy access to the desired study materials.
* Community Note Sharing - Empowering students to contribute their own materials and support the learning of their peers.
* Commenting and Discussion on Notes - Providing students with a space to exchange ideas, ask questions, and improve shared content.
* Discussion Forums for Subjects - Enabling students to engage in specific topic conversations and clarify doubts with the community.
* Peer Rating of Notes - Helping students identify high-quality content and promote valuable contributions within the platform.
* User Profiles - Displaying each student’s shared notes, ratings, and participation.
* Favorite Notes Bookmarking - Allowing students to save important notes for quick and easy future access.
<!-- 
Indicate an  initial/tentative list of high-level features - high-level capabilities or desired services of the system that are necessary to deliver benefits to the users.
 - Feature XPTO - a few words to briefly describe the feature
 - Feature ABCD - ...
...

Optionally, indicate an initial/tentative list of assumptions that you are doing about the app and dependencies of the app to other systems.
-->

### Elevator Pitch
<!-- 
Draft a small text to help you quickly introduce and describe your product in a short time (lift travel time ~90 seconds) and a few words (~800 characters), a technique usually known as elevator pitch.

Take a look at the following links to learn some techniques:
* [Crafting an Elevator Pitch](https://www.mindtools.com/pages/article/elevator-pitch.htm)
* [The Best Elevator Pitch Examples, Templates, and Tactics - A Guide to Writing an Unforgettable Elevator Speech, by strategypeak.com](https://strategypeak.com/elevator-pitch-examples/)
* [Top 7 Killer Elevator Pitch Examples, by toggl.com](https://blog.toggl.com/elevator-pitch-examples/)
-->

## Requirements

### User Stories

https://github.com/orgs/LEIC-ES-2024-25/projects/52


<!-- 
In this section, you should describe all kinds of requirements for your module: functional and non-functional requirements.

For LEIC-ES-2024-25, the requirements will be gathered and documented as user stories. 

Please add in this section a concise summary of all the user stories.

**User stories as GitHub Project Items**
The user stories themselves should be created and described as items in your GitHub Project with the label "user story". 

A user story is a description of a desired functionality told from the perspective of the user or customer. A starting template for the description of a user story is *As a < user role >, I want < goal > so that < reason >.*

Name the item with either the full user story or a shorter name. In the “comments” field, add relevant notes, mockup images, and acceptance test scenarios, linking to the acceptance test in Gherkin when available, and finally estimate value and effort.

**INVEST in good user stories**. 
You may add more details after, but the shorter and complete, the better. In order to decide if the user story is good, please follow the [INVEST guidelines](https://xp123.com/articles/invest-in-good-stories-and-smart-tasks/).

**User interface mockups**.
After the user story text, you should add a draft of the corresponding user interfaces, a simple mockup or draft, if applicable.

**Acceptance tests**.
For each user story you should write also the acceptance tests (textually in [Gherkin](https://cucumber.io/docs/gherkin/reference/)), i.e., a description of scenarios (situations) that will help to confirm that the system satisfies the requirements addressed by the user story.

**Value and effort**.
At the end, it is good to add a rough indication of the value of the user story to the customers (e.g. [MoSCoW](https://en.wikipedia.org/wiki/MoSCoW_method) method) and the team should add an estimation of the effort to implement it, for example, using points in a kind-of-a Fibonnacci scale (1,2,3,5,8,13,20,40, no idea).

-->

### Domain model

<!-- 
To better understand the context of the software system, it is useful to have a simple UML class diagram with all and only the key concepts (names, attributes) and relationships involved of the problem domain addressed by your app. 
Also provide a short textual description of each concept (domain class). 

Example:
 <p align="center" justify="center">
  <img src="https://github.com/FEUP-LEIC-ES-2022-23/templates/blob/main/images/DomainModel.png"/>
</p>
-->

- **Student**: Represents a FEUP student who can create notes, participate in discussions, and interact with comments.
- **Course**: Represents an academic course at the university. Each course contains multiple subjects.
- **Subject**: Represents a subject within a course. Subjects group related study notes and discussions.
- **Note**: Represents a study note authored by a student, linked to a subject. Notes can receive comments, ratings, and discussions.
- **Comment**: Represents a comment made on a note or within a discussion, linked to a student. Comments allow students to provide feedback, ask questions, or contribute to discussions.
- **Discussion**: A forum-like feature where students discuss topics related to study notes or general subject doubts. Discussions contain multiple comments.
- **Rating**: Represents an evaluation of a note or discussion by a student, storing a score. This allows users to assess the quality and relevance of content.

<p align="center" justify="center">
  <img src="images/DomainModel.png" alt="Domain Model">
</p>


## Architecture and Design
<!--
The architecture of a software system encompasses the set of key decisions about its organization. 

A well written architecture document is brief and reduces the amount of time it takes new programmers to a project to understand the code to feel able to make modifications and enhancements.

To document the architecture requires describing the decomposition of the system in their parts (high-level components) and the key behaviors and collaborations between them. 

In this section you should start by briefly describing the components of the project and their interrelations. You should describe how you solved typical problems you may have encountered, pointing to well-known architectural and design patterns, if applicable.
-->


### Logical architecture
<!--
The purpose of this subsection is to document the high-level logical structure of the code (Logical View), using a UML diagram with logical packages, without the worry of allocating to components, processes or machines.

It can be beneficial to present the system in a horizontal decomposition, defining layers and implementation concepts, such as the user interface, business logic and concepts.

Example of _UML package diagram_ showing a _logical view_ of the Eletronic Ticketing System (to be accompanied by a short description of each package):

![LogicalView](https://user-images.githubusercontent.com/9655877/160585416-b1278ad7-18d7-463c-b8c6-afa4f7ac7639.png)
-->
- **OpenClass UI**: represents the interface for students to interact with the app, such as viewing courses, accessing discussions, reading comments, and performing other actions in the application.
- **OpenClass Business Logic**:  Handles the core functionality and decision-making processes of the app. It processes data inputs (like discussion posts or notes uploads), applies business rules (such as user permissions), and coordinates the flow of information between the UI and the database.
- **OpenClass DataBase Scheme**:  It organizes and stores the data needed by the application, such as user profiles, course information, discussion posts, and comments. 
- **OpenClass FireBase**: Firebase is used for real-time data synchronization, authentication, and hosting. This handle tasks like managing user authentication, real-time updates (e.g., new discussion posts).
<br>
<p align="center">
<img src="images/Class Diagram ES-Logical Architecture.drawio (3).png" alt="Logical Architecture">
</p>


### Physical architecture
<!--
The goal of this subsection is to document the high-level physical structure of the software system (machines, connections, software components installed, and their dependencies) using UML deployment diagrams (Deployment View) or component diagrams (Implementation View), separate or integrated, showing the physical structure of the system.

It should describe also the technologies considered and justify the selections made. Examples of technologies relevant for ESOF are, for example, frameworks for mobile applications (such as Flutter).

Example of _UML deployment diagram_ showing a _deployment view_ of the Eletronic Ticketing System (please notice that, instead of software components, one should represent their physical/executable manifestations for deployment, called artifacts in UML; the diagram should be accompanied by a short description of each node and artifact):

![DeploymentView](https://user-images.githubusercontent.com/9655877/160592491-20e85af9-0758-4e1e-a704-0db1be3ee65d.png)
-->
This UML diagram represents the physical architecture of the OpenClass application, detailling the interaction between different elements:
- **User Smartphone**: each user runs the OpenClass app, then consequently store some data in local storage and, when opening the app, it contains the application user interface (UI) and its events that are controlled by the Business Local Services, all this done in FlutterFlow and also connected to the firebase in the **Web Server**;
- **Web Server**: it hosts the firebase that it is utilized in the OpenClass application. 
<br>
<p align="center">
<img src="images/PhysicalArchitecture.png" alt="Physical Architecture">
</p>


### Vertical prototype

<p align="center">
  <img src="images/verticalPrototype.png" width="30%">
  <img src="images/verticalPrototype1.png" width="30%" >
  <img src="images/verticalPrototype2.png" width="30%" >
</p>


<!--
To help on validating all the architectural, design and technological decisions made, we usually implement a vertical prototype, a thin vertical slice of the system integrating as much technologies we can.

In this subsection please describe which feature, or part of it, you have implemented, and how, together with a snapshot of the user interface, if applicable.

At this phase, instead of a complete user story, you can simply implement a small part of a feature that demonstrates thay you can use the technology, for example, show a screen with the app credits (name and authors).
-->

## Project management
<!--
Software project management is the art and science of planning and leading software projects, in which software projects are planned, implemented, monitored and controlled.

In the context of ESOF, we recommend each team to adopt a set of project management practices and tools capable of registering tasks, assigning tasks to team members, adding estimations to tasks, monitor tasks progress, and therefore being able to track their projects.

Common practices of managing agile software development with Scrum are: backlog management, release management, estimation, Sprint planning, Sprint development, acceptance tests, and Sprint retrospectives.

You can find below information and references related with the project management: 

* Backlog management: Product backlog and Sprint backlog in a [Github Projects board](https://github.com/orgs/FEUP-LEIC-ES-2023-24/projects/64);
* Release management: [v0](#), v1, v2, v3, ...;
* Sprint planning and retrospectives: 
  * plans: screenshots of Github Projects board at begin and end of each Sprint;
  * retrospectives: meeting notes in a document in the repository, addressing the following questions:
    * Did well: things we did well and should continue;
    * Do differently: things we should do differently and how;
    * Puzzles: things we don’t know yet if they are right or wrong… 
    * list of a few improvements to implement next Sprint;

-->

### Definitions:

* **Done**
  * User story provides Acceptance Tests;
  * User story has been implemented;
  * User story passes the provided Acceptance tests;

* **Accepted**
  * User story implemeted approved by the professor;

You can find below information and references related with the project management:

* **Backlog management**: Product backlog and Sprint backlog in a [Github Projects board](https://github.com/orgs/LEIC-ES-2024-25/projects/52);
* **Release management**: [Sprint 0](https://github.com/LEIC-ES-2024-25/2LEIC15T2/releases/tag/sprint0); [Sprint 1](https://github.com/LEIC-ES-2024-25/2LEIC15T2/releases/tag/sprint1);[Sprint2](https://github.com/LEIC-ES-2024-25/2LEIC15T2/releases/tag/sprint2);
* **Changelog managment**: The changes made to the app during the sprints can be found here [ChangeLog](https://github.com/LEIC-ES-2024-25/2LEIC15T2/blob/main/CHANGELOG.md)


### Sprint 0

<h3><b>Retrospective</b></h3>

**Did well:**
- The organization was effective, and we successfully met the deadlines set by each member.
- We held weekly meetings to discuss progress and improve our workflow.

**Do differently:**
- We should have defined a structured approach in FlutterFlow from the beginning.

**Puzzles:**
- The authentication system is still a bit uncertain

**Improvements for the next Sprint:**
- Establish a clear FlutterFlow structure before starting development.

> <p align="center">
> <b>Board at the End of Sprint 0</b><br>
> </p>

<p align="center" justify="center">
  <img src="images/Sprint0-end.png" alt="Domain Model">
</p>

### Sprint 1


> <p align="center">
> <b>Board at the Start of Sprint 1</b><br>
> </p>

<p align="center" justify="center">
  <img src="images/Inicio-Sprint1.png">
</p>

<h3><b>Retrospective</b></h3>

**Did well:**
- We were able to meet the deadline with no setbacks.
- We held weekly meetings to discuss progress and improve our workflow.

**Do differently:**
- We should have treated the design of the app with more care.

**Puzzles:**
- The best layout in order to create the desired design.

**Improvements for the next Sprint:**
- Try to balance both the design and the functionalities during development.


> <p align="center">
> <b>Board at the End of Sprint 1</b><br>
> </p>

<p align="center" justify="center">
  <img src="images/Fim-Sprint1.png">
</p>

### Sprint 2


> <p align="center">
> <b>Board at the Start of Sprint 2</b><br>
> </p>

<p align="center" justify="center">
  <img src="images/Sprintbacklog1.png"> <br>
  <img src="images/Sprintbacklog2.png">
</p>

<h3><b>Retrospective</b></h3>

**Did well:**
- The CRUD functionality for the notes is responsive, and the overall design is well-executed.

**Do differently:**
- Improve team communication to avoid conflicts, particularly around design decisions.

**Puzzles:**
- We’re still facing difficulties aligning certain text and widgets properly within the design.

**Improvements for the next Sprint:**
- Focus on identifying and resolving the alignment issues affecting text and widgets to enhance visual consistency.

> <p align="center">
> <b>Board at the End of Sprint 2</b><br>
> </p>

<p align="center" justify="center">
  <img src="images/Sprintbacklog4.png"> <br>
  <img src="images/Sprintbacklog3.png">
</p>
<br>
<br>

> <p align="center">
> <b>Happiness meter of Sprint 2</b><br>
> </p>

<p align="center" justify="center">
  <img src="images/Happiness_Meter_2.png">
</p>

### Sprint 3

### Sprint 4

### Final Release
