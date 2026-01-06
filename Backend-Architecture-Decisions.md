### Backend Architecture Design – Motivation and Overview

The purpose of this project was to design a new portfolio architecture that builds upon the desing of a [previous portfolio](https://lisaupperud2.vercel.app/), while addressing architectural limitations in the earlier solution. The original portfolio was implemented entirely in Angular, resulting in a tightly coupled, front-end–driven architecture. As a consequence, even minor modifications or additions to project data required direct changes to the codebase, a Git push, and verification that the application had been redeployed. This made small content updates unnecessarily time-consuming and cumbersome. 

Following coursework in APIs and microservices that were completed after the deployment of the original portfolio, a backend-driven solution seemed as a more maintainable approach. Introducing a MongoDB database together with a REST API addressed the inefficiencies of a fully frontend-based architecture by decoupling data managment from presentation logic.

### Why MongoDB?

From earlier experience with relational databases, a different database was needed, as relational databases have rigid schemas of SQL tables which did not align well with the structure of the `Project` entity. Seeing that MongoDB allows documents within the same collection to vary in structure and fields, it seemed like a good match for this project. The flexibility proved beneficial for modeling project data, as the documents support embedded lists and more complex data strctures, which suited this project well since one of the entity's attributes is a `List<String>`. This reduced the need for complex relational mappings that would have been needed if a relational dataabase was used.

### Why REST?

With the introduction of a backend database, a REST API was selected as the interface for data access and manipulation. An API built according to the REST principles was a flexible and modern approach, since it supports a clear separation of concerns between client and server. REST APIs were also a newly introduced technique and gaining more knowledge of the architecture and process. This also enabled the portfolio to consist of a standalone backend and frontend, making troubleshooting and error-handling easier. 

Building the portfolio as separate projects also created an opportunity to gain knowledge in connecting backend and frontend. It also made it possible to experience and explore the challenges a developer might face when integrating multiple services and systems, like CORS configuration, IP-based access and general request-response handling.

Seeing as this project was also going to contain a separate front-end, gaining knowledge on how to connect a back-end service to a front-end service seemed interesting and a good way to learn the steps needed and the issues a developer might face with security like CORS, IP Adresses and so forth. 


### Why entire REST API for only one get?

Once the API was built, tested and functioning I moved on to building the foundation of the front-end and the most important function - consuming the API. Once I saw that the test data from the database was being shown on the front-end localhost, the realization of it only using one of the Get Mappings was being used. All other mapping in the API were unnecessarry. At the time, we were studing microservices and Spring Security. 

I figured that one solution to this issue could be to create an admin which had access to the POST, PUT and DELETE mappings through a login and token. This would also be a good way to add och edit data. However, seeing as I lacked experience in Spring Security this was placed in a 'Nice to Have' column in the board, as it was not needed to create the MVP and there was not enough time to include it considering my lack of experience with Spring Security. 

But the code is not unnecessarry, as it makes further development, like the implementation of Spring Security. And I've gained more experience in working with different CRUD operations through a respository and a service layer, being called by the controller. 

Why Spring?