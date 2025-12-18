v40 - 43
6/10 - 24/10

Creating projects
Add boilerplate + code foundation

Started with building the API with CRUD to fetch + manipulate data from the database. 
Also worked on wireframes for the UI, designing all components.

Once the API was functioning (tested with HTTP calls through Postman) and the foundational wireframes were designed, I started building the frontend (Vite + React).

Backend:

Build based on REST principles. 
Started with adding the database connection string to application.properties to set up the connection to the MongoDB database.
Adding the basic classes like Entity, Service, Repository and Controller.
Added attributes to the Entity with Lombok for getters, setters and constructors. 
Added DTO and mapper.
Added query methods in the Repository, implemented these in the service class to: handle possible errors, map the entity to the dto.
Added endpoints to the controller, calling to the service layer.
 