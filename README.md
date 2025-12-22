# SNHU-Portfolio
The Gaming Room was a client that wanted a web-based, cross-platform game management application. Their goal was to convert their existing Android game, Draw It or Lose It, into a scalable, cloud-accessible system so multiple teams and players could join, play rounds, and track scores in real time. They needed secure user authentication, unique game/session identifiers, centralized data management, and support for multiple operating environments.

One thing I did particularly well in the design documentation was clearly identifying the system architecture and using UML diagrams to map components and interactions. Documenting constraints early helped narrow technology choices and ensured that scalability and concurrency needs were addressed before coding.

Working through a design document forced me to plan before developing code. Defining classes, interfaces, and data flows ahead of time made implementation smoother and reduced rework. The process made dependencies visible and helped me communicate decisions clearly.

If I could revise one part, I would improve the technology comparison and hosting decision section by including more cost and performance analysis. Adding decision matrices and measurable criteria would make the justification more objective and defensible.

To translate user needs into the design, I reviewed functional requirements such as team creation, player uniqueness, shared game state, and session management, and mapped each to system components. It is essential to center user needs because software must solve real problems for actual users—misunderstood requirements lead to frustration, rework, and low adoption.

In approaching the design, I used modular architecture, separation of concerns, and design patterns such as Singleton for enforcing unique game instances. In the future, I would use user stories, risk analysis, and iterative prototyping earlier to validate assumptions, along with architecture diagrams and sequence diagrams to visualize data flow. These strategies provide clarity, reduce complexity, and support scalable design decisions.
