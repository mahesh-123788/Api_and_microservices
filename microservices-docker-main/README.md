# Microservices Architecture with Docker

## Project Overview

This project demonstrates a simple Microservices Architecture using Node.js, Express.js, Docker, and Docker Compose. The application is divided into two independent microservices:

- User Service
- Product Service

Each service runs inside its own Docker container and communicates independently.

---

# Technologies Used

- Node.js
- Express.js
- Docker
- Docker Compose
- Git & GitHub

---

# Project Structure

```text
microservices-docker
│
├── user-service
│   ├── app.js
│   ├── package.json
│   ├── Dockerfile
│
├── product-service
│   ├── app.js
│   ├── package.json
│   ├── Dockerfile
│
├── docker-compose.yml
└── README.md
