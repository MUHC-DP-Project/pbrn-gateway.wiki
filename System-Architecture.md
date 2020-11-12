# System Architecture

The project is following a microservices architecture, with five different services classified as follows:
1. muhc-gateway : This is the main backend for our frontend that will route all the calls from our frontend to the appropriate microservice.
2. muhc-projects: This is the backend for everything related to the research projects (team 2 will own this)
3. muhc-users: This is the backend for everything related to users (team 1 will own this)
4. muhc-auth: This is the shared backend for everything related to user authentication 
5. muhc-ui : This is our main shared frontend project.

![Microservices Architecture](https://i.imgur.com/vInxp1M.png)