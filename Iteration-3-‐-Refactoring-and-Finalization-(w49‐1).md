## 1/12 - 4/1
## Backend

### Enviorment Variables
At this stage, the backend functionality was largely complete. However, insights gained from a recently finished course led to an improvement in how sensitive configuration data was handled. Database connection details were moved from the git-ignored application.properties file to environment variables, which were then referenced within the configuration file.

This change added an additional layer of security by preventing sensitive credentials from being stored directly in the codebase. It also aligned the application more closely with common backend development practices and industry standards.

### API Deployment
The backend API was deployed using Render, a free hosting service previously used in coursework and therefore familiar to work with. The initial plan was to containerize the application using Docker and deploy it through a Docker image. However, repeated build failures related to Gradle and database connectivity made this approach more time-consuming than anticipated.

Due to time constraints, deployment was instead handled directly from the main branch of the Git repository. While Docker remains a valuable tool, this experience highlighted the importance of planning for sufficient time for research, experimentation, and troubleshooting when working with new deployment strategies. 

## Frontend

### Minor Design Fixes and Non-Functional Design
During this iteration, the final version of the wireframes was completed, shifting focus to polishing the visual design and aligning the implementation with the planned layout. This involved detailed adjustments to spacing, alignment, imagery, and smooth scrolling behavior. Although time-consuming, this work contributed significantly to a refined user experience which was in alignment with the projects visual goal.

### Further Refactoring Based on Feedback
Additional feedback from the supervisor and peers resulted in several final design improvements. Key suggestions included introducing subtle animations to increase engagement and refining the structure of the project section to better guide the user’s attention.

One particularly insight concerned the amount of text displayed, especially within the projects section. Since large blocks of text are often overlooked, the project descriptions were shortened to only a few key lines. The tags attribute, which was originally intended for filtering, was repurposed to clearly communicate technologies and subject areas for each project, improving clarity. 

### Media Queries and Mobile Adaptation
With the core design in place, the focus shifted to responsiveness across different screen sizes. Media queries were implemented to ensure usability on smaller devices. AI assistance was used to speed up the process, saving valuable time toward the end of the iteration.

On smaller screens, text content was reduced further to improve readability. The projects and work sections were adapted from column-based layouts to swipeable card rows, minimizing excessive scrolling and improving the mobile browsing experience.

### Deployment
The final step involved deploying the frontend application. The backend API URL was updated in the data-fetching logic, and the frontend was deployed to **Vercel** directly through the Git repository. The nwely generated frontend URL was then added to the backend CORS configuration.

Choosing Git-based deployment for the backend proved time-efficient, as it removed the need to rebuild and redeploy Docker images for small configuration changes. While Docker is a powerful tool, this iteration emphasized the importance of deeper setup knowledge and testing time before relying on it in a production workflow.

### Summary
By the end of this iteration, the project had reached a stable and complete state. The backend was securely configured and deployed, the frontend was fully responsive and visually refined, and the integration between all parts of the system was verified. This iteration marked the transition from active development to final delivery, with a strong focus on usability, stability, and maintainability.