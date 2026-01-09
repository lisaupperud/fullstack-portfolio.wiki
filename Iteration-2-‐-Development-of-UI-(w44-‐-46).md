## 27/10 - 30/11

### Admin Login with Spring Security
During this iteration, an admin feature was planned to enable managment of project data through the existing backend endpoints. This would have added an additional technical layer to an otherwise simple application, as well as introduced a security aspect involving authentication and controlled access.

Initial preparations were made by adding the Spring Security dependecy and configuring a separate relational database for user data using PostgreSQL. A relational database was chosen for this purpose, as it is better suited for structured user data than the document-based MongoDB database used for project content. 

Due to limited time and the fact that this work ran parallel with an intensive course, the scope of the iteration had to be carefully prioritized and the implementation had to be paused. After consultation with the supervisor and a discussion around the core goals of the project, the admin functionality was assessed as a _nice-to-have_ rather than a requirement for the MVP. The feature was therefore postponed in favor of focusing on delivering a stable, well-structured MVP, aligned with the project's primary purpose.

### API Configuration and DRY principle
The CORS configuration was refactored to restrict API access to the frontend application only. During early development, the API was configured to allow all origins and methods to quickly verify that data fetching worked as expected. As development progressed, this configuration was tightened to improve structure and security.

The configuration was updated to:

* Allow only requests from the frontend URL
* Restrict allowed HTTP methods to GET requests

Since the frontend only consumed data and did not perform any write operations, limiting the allowed request types reduced unnecessary exposure. Previously, the `@CrossOrigin` annotation had been used directly on controller methods. To avoid repetition and establish a more scalable solution, a dedicated CORS configuration class was introduced. This resulted in cleaner code and a more maintainable setup for future development.

### UI Foundation and Component Structure
Based on the wireframes, the necessary components were added, including `navbar`, `home` and `projects`. To create a clean starting point, the default CSS provided by React was removed. A foundational styling layer was then established for the entire application, forming a consistent base to build upon.

A custom-designed background image was intended to be part of the layout. However, due to limitations in the image's original format and dimensions, achieving a proper fit proved challenging and led to questioning parts of the design. The placement of components and cards relied heavily on the background image. After several adjustments, a size and position were found that aligned with the intended visual expression. In hindsight, further research into background image design and formatting would have reduced implementation time and avoided unnecessary friction during development. 

### Components
#### About
A short personal presentation was initially included, providing background on the motivation for studying to become a fullstack Java developer. After UX feedback, this component was removed, as it did not contribute to the primary goal of the portfolio: showcasing programming skills, technical knowledge, and development competence rather than personal background.

#### Projects
The Projects component was intended to let the projects tell a story of skill and knowledge development throughout the program. Initially, this meant including all course-related projects, each presented with a title, description, icon, and tags. The tags were designed to allow visitors to filter projects based on techniques, frameworks, and topics, with projects displayed as cards.

After UX review, this approach was refactored. The design was perceived as cluttered and lacking clear hierarchy, and including all projects was considered unnecessary. Several projects were small or basic and did not effectively demonstrate development progress or technical depth. The refined approach focused on highlighting a smaller selection of projects with larger codebases and clearer demonstrations of relevant skills.

The tags attribute was also reassessed. With fewer projects displayed, filtering functionality was no longer needed. However, the tags gained a new purpose in later iterations when project descriptions were shortened based on feedback. In this context, tags became an important way to communicate the technologies, topics, and techniques used in each project.

#### Work

The Work component presents a concise overview of previous work experience, focusing on skills, knowledge, and competencies gained through employment and how these translate into professional strengths as a developer.

#### Contact

The Contact component provides a clear and accessible way to get in touch through common channels such as social media and email.

### Design Refactoring Based on UX Feedback
Midway through the iteration, UX students were consulted to review and provide feedback on the visual design of the application. This external perspective proved valuable, as it highlighted design issues that were not immediately apparent during development.

After discussions around the purpose and target experience of the application, a new deisgn concept was established. The design shifted from a scattered, multi-colored layout with limited contrast to a cleaner, more structured, and visually cohesive expression. The updated design improved readablility, reduced cisual noise, and created a more pleasnt user experience overall.

The process highlighted the importance of feedback in development work. Seeing the application through the perspective of others emphasized how user experience can differ significantly from the original intent, and how collaboration can lead to cleaner, more effective design decisions. 


At around the middle of this iteration, UX students were consulted to recieve feedback on and improve the visual design of the application. This was very helpful as the design was seen in a new perspective from a group with knowledge in the field. After a discussion about the purpose of the application, a new design conpect was established, turning the design from scattered, mulit-colored with little contrast to a clearer, cleaner and structured concept - more visually pleasing and easier on the eyes. 

The placement of components/sections was also refactored, from having an about and previous work section first and having to scroll to the projects page to having the projects section at the top, directly under the landing page to show the most important information first. This was to create an instant interest and easy navigation - seeing as that is what a recruiter possibly could be the most interested in. This also, once again, aligned better with the goal and purpose of the project. 

The revised design also introduced new interactive functionality, such as toggleable sections (open/close), automatic scrolling, and swipeable cards on smaller screens. These additions improved usability and made the interface more adaptable to different screen sizes and interaction patterns.

Meeting with the UX students showed the weight of feedback in a project, getting some new ideas and not being stuck in your own head. Understanding how different people experience your product, and how that understanding can really differ from your own, was a great insight that will stay with me for the rest of my carrier and also in life.

**Before:**

<img width="801" height="794" alt="Skärmbild 2026-01-07 160719" src="https://github.com/user-attachments/assets/8ea855b8-28b7-4d2e-a751-981899d384f5" />

<img width="737" height="637" alt="Skärmbild 2026-01-08 220214" src="https://github.com/user-attachments/assets/e4632b96-4354-446f-afcb-c3179825d8d2" />

<img width="735" height="476" alt="Skärmbild 2026-01-08 220756" src="https://github.com/user-attachments/assets/5aaf5239-f138-46db-8fd6-f762586f040a" />

**After:**

<img width="434" height="653" alt="Skärmbild 2026-01-08 220045" src="https://github.com/user-attachments/assets/6b74dab6-457a-4a45-b791-6395adc34768" />

<img width="644" height="695" alt="Skärmbild 2026-01-08 220153" src="https://github.com/user-attachments/assets/c20c735c-a462-4e5f-b31c-0530fa4f65a2" />

<img width="613" height="499" alt="Skärmbild 2026-01-08 220733" src="https://github.com/user-attachments/assets/27d82860-9940-4dbd-9ec8-290abbe8283c" />

<img width="607" height="484" alt="Skärmbild 2026-01-08 220744" src="https://github.com/user-attachments/assets/92138fc7-a177-4486-91c2-68781ae4a9f5" />

### Backend - Technical Summary

* Updated CORS configuration to restrict access to the frontend application
* Limited allowed HTTP methods to GET requests
* Replaced method-level @CrossOrigin annotations with a centralized configuration class
* Improved maintainability and reduced repetition through configuration-based CORS handling

### Frontend - Technical Summary
* Implemented core UI components based on wireframes
* Removed default React styling to establish a clean styling baseline
* Added global CSS to define a consistent visual foundation
* Verified data retrieval and rendering from the backend API
* Refactored UI design based on structured UX feedback