# DB-Schema-Design-and-Programming

![Java](https://img.shields.io/badge/Java-17-blue)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.2-green)
![Docker](https://img.shields.io/badge/Docker-Container-blue)
![MongoDB](https://img.shields.io/badge/MongoDB-DocumentDB-brightgreen)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-RelationalDB-blue)
![Redis](https://img.shields.io/badge/Redis-Cache-orange)

## Overview
This project is a comprehensive **database schema design and programming application**. It demonstrates advanced DB concepts using **MongoDB**, **PostgreSQL**, and **Redis** with a Spring Boot backend, fully containerized via **Docker**. The application emphasizes correct schema design, efficient queries, caching, and session management.

## Features
- **Database Design & Management**
  - MongoDB for document-oriented storage
  - PostgreSQL for relational data, constraints, and transaction management
  - Redis for session management and caching
- **User Management**
  - User login with session handling via Redis
  - Last login timestamps stored and displayed
- **Logging & Analytics**
  - Logs all queries and actions with timestamps and execution metrics
  - Ensures reliable transactional logging
- **Error Handling**
  - Default error pages for authentication or DB errors
  - Error logs stored in the database with descriptive codes
- **Dockerized Setup**
  - Separate containers for each DB and application
  - Easy deployment and testing

## Tech Stack
- **Backend:** Spring Boot (Java), Spring Data Redis
- **Databases:** MongoDB (document storage), PostgreSQL (relational data)
- **Cache/Session:** Redis
- **Containerization:** Docker
- **Build Tools:** Maven

## Setup
1. Clone the repository:
   ```bash
   git clone <repo-url>
   cd db-schema-design-and-programming
Build and start Docker containers:

bash
Copy
Edit
docker-compose up --build
Access the app at http://localhost:8080

Default login credentials:

User 1: user1 / password1

User 2: user2 / password2

License
All Rights Reserved. Copying or redistribution of code or content is prohibited.

Contact
For questions or support, please contact the project owner.
