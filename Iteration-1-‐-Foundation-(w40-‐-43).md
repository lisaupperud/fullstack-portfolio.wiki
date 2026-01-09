## 6/10 - 24/10

### Establishing the Techincal Foundation

The focus of this iteration was to get started on the portfolio project and lay a solid techincal foundation for the backend. Planning the iterations proved somewhat challenging, since regular coursework was running in parallell and the course associated with this project had not yet formally started. Despite this, once the overall idea of the portfolio was estabilshed and the required API endpoints had been identified, work could begin on setting up the foundational backend architecture.

The development started by initializing the backend project using [Spring Initilizr](https://start.spring.io/), configuring it with the appropriate technologies (Java Language Version 21 and Gradle) and dependecies. Based on previous experience with RESTful APIs, the core architectural layers were established and the classes were added, including repository, service and controller layers.

### Domain Modeling and Database Configuration

Designing the main domain entity was the next step, as this directly influenced the presentation of project data in the frontend. The entity structure largely mirroed the design of the projects from the [previous portfolio](https://lisaupperud2.vercel.app/), with attributes like `name`, `description`, `link`, `tags` and `iconKey`. 

Once the entity structure was defined, the database connection was configured. The repository layer extends `MongoRepository` through the Spring Data MonogDB dependency, while connection details such as the connection string and database credentials were defined in `application.properties`.

### API Endpoints, Layering and Error Handling

With the database connection in place, the necessary endpoints were implemented to support basic CRUD operations. These endpoints were tested using Postman by inserting test data via POST requests, retrieving data through GET requests, updating existing data with PUT and removing data using DELETE. This process ensured that communication bewteen the backend service and the database functioned as expected. 

After the core API functionality was verified, the additional layering was introduced to improve structure and maintainability. A Data Transfer Object (DTO) and a mapper class were added to avoid exposing the domain entity directly in client-server communication. This separation helped clarify responsibilites within the application and aligned with common backend practices and the Single Responsibility practice. Once this was implemented, new knowledge about the use of DTOs had been aquired, which led to a refactoring of the class to two separate DTOs - one for creation, and one for server repsonse. These classes, along with the domain model, were refactored into **records**, since they do not require constructor, getters and setters which meant less code. These previously used the `@Lombok` annotation-library to lessen the boilerplate code, but records seemed like a better, more modern solution.

To handle possible errors and exception, a global exception handler was introduced alongside a custom API error response class. This made it possible to gracefully and consistently handle communication errors and runtime exceptions. Endpoints were tested to identify where exceptions could occur, what types of exceptions were thrown, and why they happened, allowing these cases to be explicitly handled and returned as structured, clear responses. This also lead to the creation of custom exceptions were generic once were thrown.

Testing the endpoints to see where and exception might be thrown, what exception it is and why it happened so this could be protected against and a structured, clear response be returned.

### Frontend Integration and API Consumption

In parallel with backend development, work also began on UI wireframes. These wireframes outlined the structure and layout of frontend components, providing an initial visual reference that could later be implemented. 

During this iteration, the frontend application was also created and pushed to Git. Basic functionality for consuming athe backend API was implemented using the Axios dependency. A simple interface mirroring the domain entity was created to verify that data consumption from the API functioned correctly. This confimred that the fundamental intergation between the backend and frontend was working as intended.

By the end of this iteration, a complete request–response flow had been established across the full stack.

### Backend - Technical Summary

* Build according REST principles. 
* Configured MongoDB connection via `application.properties`
* Implemented core layers: Entity, Repository, Service and Controller.
* Used Lombok annotaions to reduce boilerplate code for constructors, getters and setters.
* Introduced DTO and mapper classes to decouple API contracts from domain entites.
* Added custom query methods in the repository and implemented them in the service layer.
* Handled potential errors and mapped entities to DTOs within the service layer.
* Exposed endpoints in the controller layer, delegating business logic to the service.

### Frontend - Technical Summary

* Created initial frontend application structure and pushed it to Git
* Designed UI wireframes to define component structure and layout
* Implemented API consumption using Axios
* Created a basic interface mirroring the backend domain entity
* Verified successful data retrieval from the backend API
* Confirmed end-to-end integration between frontend and backend services

 