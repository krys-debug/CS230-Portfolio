# CS 230 - Operating Platforms Portfolio

This repository contains my completed software design document for **The Gaming Room**, developed through the CS 230 Operating Platforms course at Southern New Hampshire University. The document brings together the software requirements, domain model, evaluation of different operating platforms, and final architecture recommendations for *Draw It or Lose It*.

## Portfolio Artifact

[Completed Software Design Document (Word)](CS230_Project_Three_Software_Design_Krystan_Sheridan.docx)

## Project Reflection

### 1. Briefly summarize The Gaming Room client and their software requirements. Who was the client? What type of software did they want you to design?

The Gaming Room was the client for this project. They already had an Android game called *Draw It or Lose It* and wanted to make it available on other platforms through a web-based application. The game needed to support multiple games, teams, and players, with unique names to prevent duplicates. It also needed to deliver timed drawing clues consistently across devices. My job was to document a design that could meet those requirements while providing a practical path for expansion.

### 2. What did you do particularly well in developing this documentation?

I think I did a good job connecting the client's requirements to specific design decisions instead of only listing technologies. For example, the UML domain model shows how the `Entity`, `Game`, `Team`, `Player`, and `GameService` classes fit together, and my platform evaluation explains why a Linux-based server is a reasonable choice. As the course progressed, I was able to keep building on the same document rather than treating each project as unrelated work. That helped the final recommendations stay consistent with the original requirements.

### 3. What about the process of working through a design document did you find helpful when developing the code?

The design document helped me understand the responsibilities of each class before writing or changing the Java code. Working through the UML diagram made inheritance and the relationships between games, teams, and players easier to visualize. It also clarified where the singleton and iterator patterns belonged: `GameService` manages a single service instance within the application process, while iteration helps find existing names before adding new entries. Having that structure in front of me reduced guesswork when implementing and testing the prototype.

### 4. If you could choose one part of your work on these documents to revise, what would you pick? How would you improve it?

I would expand the Windows development tools portion of my platform evaluation. My instructor pointed out that the comparison should also have covered C#/.NET, VB.NET, ASP.NET, and Visual Studio. Including those options would have made the Windows discussion more complete and given the client a stronger basis for comparing development environments. I would also make it clearer which parts of the document describe the course prototype and which are recommendations for a production deployment.

### 5. How did you interpret the user's needs and implement them into your software design? Why is it so important to consider the user's needs when designing?

I started with what players and the client actually needed: a game that works across devices, supports teams and multiple players, enforces unique names, and responds quickly during timed rounds. Those needs led me toward a shared server-side game service and a browser-based client rather than separate implementations for every operating system. I also considered access control, consistent game state, and the size of the drawing library. Keeping the user's needs in view matters because even technically correct software can fail if it is difficult to use, slow, or unreliable.

### 6. How did you approach designing software? What techniques or strategies would you use in the future to analyze and design a similar software application?

I approached the project in stages: understand the requirements, map out the classes and relationships, implement the Java prototype, compare platform options, and document deployment recommendations. Testing the REST application in Eclipse and a browser made the security requirements more concrete; I saw authorized users retrieve data and a guest receive a `403` response when accessing a restricted endpoint. In the future, I would follow a similar process but add earlier acceptance tests, performance testing for multiple simultaneous games, and a more detailed security review. I would also test design assumptions about scaling before deciding on a final architecture, since a singleton inside one Java process is not the same as coordinating state across multiple servers.

## Key Design Takeaways

The proposed production direction is a Java-based service hosted on Linux, with a responsive web client, centralized persistent storage, and secure communication over HTTPS. The course application demonstrates core design patterns and REST authentication; additional work would be required for production-ready identity management, shared game state across servers, and large-scale performance testing.