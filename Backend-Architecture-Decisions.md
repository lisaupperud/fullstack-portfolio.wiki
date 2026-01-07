### Backend Architecture Design – Motivation and Overview

The purpose of this project was to design a new portfolio architecture that builds upon the desing of a [previous portfolio](https://lisaupperud2.vercel.app/), while addressing architectural limitations in the earlier solution. The original portfolio was implemented entirely in Angular, resulting in a tightly coupled, front-end–driven architecture. As a consequence, even minor modifications or additions to project data required direct changes to the codebase, a Git push, and verification that the application had been redeployed. This made small content updates unnecessarily time-consuming and cumbersome. 

Following coursework in APIs and microservices that were completed after the deployment of the original portfolio, a backend-driven solution seemed as a more maintainable approach. Introducing a MongoDB database together with a REST API addressed the inefficiencies of a fully frontend-based architecture by decoupling data managment from presentation logic.

![ChatGPT Image 7 jan  2026 07_49_54](https://github.com/user-attachments/assets/9c682332-363f-449a-bed5-787d7b1d9bbb)

### Why MongoDB?

From earlier experience with relational databases, a different database was needed, as relational databases have rigid schemas of SQL tables which did not align well with the structure of the `Project` entity. Seeing that MongoDB allows documents within the same collection to vary in structure and fields, it seemed like a good match for this project. The flexibility proved beneficial for modeling project data, as the documents support embedded lists and more complex data strctures, which suited this project well since one of the entity's attributes is a `List<String>`. This reduced the need for complex relational mappings that would have been needed if a relational dataabase was used.

### Why REST?

With the introduction of a backend database, a REST API was selected as the interface for data access and manipulation. An API built according to the REST principles was a flexible and modern approach, since it supports a clear separation of concerns between client and server. REST APIs were also a newly introduced technique and gaining more knowledge of the architecture and process. This also enabled the portfolio to consist of a standalone backend and frontend, making troubleshooting and error-handling easier. 

Building the portfolio as separate projects also created an opportunity to gain knowledge in connecting backend and frontend. It also made it possible to experience and explore the challenges a developer might face when integrating multiple services and systems, like CORS configuration, IP-based access and general request-response handling.

Seeing as this project was also going to contain a separate front-end, gaining knowledge on how to connect a back-end service to a front-end service seemed interesting and a good way to learn the steps needed and the issues a developer might face with security like CORS, IP Adresses and so forth. 

### Why Spring?

Spring was selected as the backend framework due to its common use in Java-based backend development and its strong support for building RESTful APIs. As a well-documented framework containing support for multiple different dependencies, it facilitated the devleopment of a scalable and maintainable backend service. The big set of dependecies also makes the future implementations of new functions, if wanted, easier.

Spring Web plays a central role since it provides the tools required to expose the HTTP endponts and handle communication between the client and server, creating an API that follows the architectural principles of REST. Spring also provides a great way to integrate MongoDB thorugh Spring Data MongoDB. It simplifies database interaction through a repository and queries. As a result, the communication between backend and database doesn't require manual query handling which improves both readability and maintaiability.

Spring was also the primary framework used throughout relevant coursework, which made it a familiar and well-understood choice. This familiarity reduced the initial development overhead and allowed for early focus to be placed on building a stable architectural foundation, rather than framework-specific learning. As the project progressed, this foundation also supported further experimentation with layered architecture, REST principles, and future extensions such as authentication and authorization.


### Why an entire REST API for only one get?

Once the API was implemented, tested and verified, the development continued with the foundation of the frontend and its primary responsibility: consuming backend data. To do this, only one GET endpoint was needed - to get the entire list of projects. Additional endpoints were not actively used. 

At the time, the devleopment of the portfolio collided with coursework in microservices and Spring Security, meaning that the portfolio was put aside for the time being. When coming back to the portfolio once the coursework was done, the issue of how to implement the rest of the endpoints arose. Since just having studied Spring Security, one architectural option considered was to introduce an administrive layer with authenticated access to POST, PUT and DELETE operations, using a JWT-based authorization. However, due to time constraints and limited experience with Spring Security, this functionality was classified as a "nice to have" rather than a necessity for the MVP. Nevertheless, the existing API design is not redundant as it provides a foundation for implementing authentication and authorization in the future. The layered structure - controller, service and repository components - also enabled a hands-on experience with CRUD operations and backend layering principles.



