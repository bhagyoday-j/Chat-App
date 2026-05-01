# Scalable Microservices Chat Application

A **real-time chat application** built using a **microservices architecture**.
Each service is independently deployed and communicates through **REST APIs**, **RabbitMQ**, and **WebSockets** to deliver a scalable and reliable messaging experience.

This system is designed to **orchestrate multiple backend services** such as authentication, messaging, email delivery, and the frontend client.

---

# Architecture Overview

The application follows a **microservices architecture** where each service has its own repository and responsibility.

Services communicate using:

* **REST APIs** for synchronous communication
* **RabbitMQ** for asynchronous message processing
* **Redis** for caching, OTP storage, and rate limiting
* **Socket.IO** for real-time messaging

---

## Architecture Diagram

![System Architecture](docs/HighLevelDesign.png)

---

# Repositories

This repository acts as the **main project hub** that links all microservices.

| Service          | Description                                                            |
| ---------------- | ---------------------------------------------------------------------- |
| **User Service** | Handles authentication, OTP login, JWT generation, and user management |
| **Chat Service** | Manages chat creation, messaging, real-time communication              |
| **Mail Service** | Processes OTP email requests from RabbitMQ and sends emails            |
| **Frontend**     | Next.js application providing the user interface                       |

### Live Repository Links

* **User Service**
  https://github.com/bhagyoday-j/bj-chat-aivo-user-service

* **Chat Service**
  https://github.com/bhagyoday-j/bj-chat-aivo-chat-service

* **Mail Service**
  https://github.com/bhagyoday-j/bj-chat-aivo-mail-service

* **Frontend**
  https://github.com/bhagyoday-j/bj-chat-aivo-frontend

---

### Working demo
* **See Live Demo**
  https://bj-chat-aivo-frontend.onrender.com/chat

---

# Core Technologies

## Backend

* Node.js
* Express.js
* TypeScript
* MongoDB
* Redis
* RabbitMQ
* JWT Authentication
* Socket.IO

## Frontend

* Next.js
* React
* TypeScript
* Tailwind CSS
* Axios
* Socket.IO Client

## Infrastructure

* CloudAMQP (RabbitMQ)
* Cloudinary (media storage)
* Gmail SMTP (email delivery)

---

# Key Features

### OTP Authentication

* Login with email
* 6-digit OTP verification
* Rate limiting using Redis
* Secure JWT token generation

### Real-time Messaging

* One-to-one chat
* Live message updates with Socket.IO
* Seen/unseen message tracking
* Message preview in chat list

### Event-driven Email System

* OTP email requests sent to RabbitMQ
* Mail service processes queue asynchronously
* Reliable email delivery via Gmail SMTP

### Scalable Microservices Design

* Independent services
* Loose coupling via messaging queue
* Easy horizontal scaling

---

# Microservices Overview

## User Service

Responsible for **authentication and user management**.

Main responsibilities:

* OTP login system
* JWT token generation
* User profile management
* Rate limiting with Redis
* Publishing OTP email tasks to RabbitMQ

Main endpoints:

```
POST /api/v1/login
POST /api/v1/verify
GET /api/v1/me
GET /api/v1/user/all
GET /api/v1/user/:id
PUT /api/v1/update/user
```

---

## Chat Service

Handles **chat creation, messaging, and real-time communication**.

Responsibilities:

* Create chats
* Send and receive messages
* Real-time updates with Socket.IO
* Track seen/unseen messages
* Fetch user details from User Service

Main endpoints:

```
POST /api/v1/chat/new
GET /api/v1/chat/all
POST /api/v1/message
GET /api/v1/message/:chatId
```

---

## Mail Service

A **background worker** responsible for sending OTP emails.

Responsibilities:

* Consume OTP email tasks from RabbitMQ
* Send emails using Gmail SMTP
* Acknowledge successful message processing

Queue used:

```
send-otp
```

---

## Frontend (Next.js)

Provides the **user interface for the chat application**.

Features:

* OTP login system
* Real-time messaging
* Chat list with unseen message counts
* Responsive UI with Tailwind CSS
* Toast notifications
* Secure token handling with cookies

---

# Event Flow Example

### Login with OTP

1. User enters email in frontend
2. Frontend calls **User Service**
3. User Service:

   * generates OTP
   * stores OTP in Redis
   * publishes email event to RabbitMQ
4. Mail Service consumes queue and sends email
5. User verifies OTP
6. User receives **JWT authentication token**

---

### Sending a Message

1. User sends message from frontend
2. Chat Service validates request
3. Message saved in MongoDB
4. Socket.IO emits real-time message to receiver
5. Seen status updated if receiver is online

---

# Project Goals

This project demonstrates:

* Building **scalable backend systems**
* **Microservices architecture**
* **event-driven communication**
* **real-time messaging systems**
* **production-ready backend patterns**

---

# Future Improvements

* Docker containerization
* Kubernetes deployment
* API Gateway implementation
* Message retry mechanisms
* Push notifications
* Group chat support

---

# Author

Bhagyoday Jadhav
Computer Engineering Student
MERN Stack Developer
