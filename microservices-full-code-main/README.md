
# E-Commerce Microservices Project

This project is an **E-Commerce platform** built using a **Microservices Architecture** with 
**Spring Boot 3**, **Spring Cloud**, and supporting tools such as **Kafka**, **MongoDB**, 
**Eureka Server**, and **Zipkin** for distributed tracing. The frontend is built with **Angular**, 
communicating with backend services via an **API Gateway**.

---

## Architecture Overview

The system is divided into several microservices, each responsible for a specific domain of the application. 
All services are containerized using **Docker** and communicate asynchronously via **Kafka** where applicable.

### Microservices Included:
- **Customer Service** - Manages customer-related operations. Data stored in MongoDB.
- **Product Service** - Handles product catalog and inventory management.
- **Order Service** - Manages customer orders and interactions with Product and Payment services.
- **Payment Service** - Processes payments and confirms transactions asynchronously.
- **Notification Service** - Sends notifications (email/alerts) after order/payment confirmation.
- **API Gateway** - Routes client requests to appropriate services.
- **Eureka Server** - Service discovery for microservices.
- **Config Server** - Centralized configuration management.
- **Kafka Message Broker** - Enables asynchronous communication between services.
- **Zipkin** - Provides distributed tracing and monitoring of requests.

---

## Workflow

1. The **Angular frontend** interacts with the backend through the **API Gateway** (`/customers`, `/products`, `/orders`).
2. Requests are routed to the appropriate microservices (Customer, Product, Order, Payment).
3. **Order Service** interacts with Product and Customer services to validate details before processing an order.
4. **Payment Service** handles payments and sends asynchronous confirmations via Kafka.
5. **Notification Service** consumes Kafka messages to notify customers of order/payment updates.
6. **Eureka Server** ensures dynamic service discovery and registration.
7. **Config Server** manages configurations for all microservices.
8. **Zipkin** collects distributed tracing data for debugging and monitoring performance.

---

## Tech Stack

- **Frontend**: Angular  
- **Backend**: Spring Boot 3, Spring Cloud  
- **Databases**: MongoDB, PostgreSQL  
- **Message Broker**: Apache Kafka  
- **Service Discovery**: Eureka Server  
- **Configuration Management**: Spring Cloud Config  
- **Monitoring & Tracing**: Zipkin  
- **Containerization**: Docker  

---

## Setup Instructions

### Prerequisites
- Java 17+  
- Maven  
- Node.js & Angular CLI  
- Docker & Docker Compose  

### Steps
1. Clone the repository.  
2. Start the **Config Server** and **Eureka Server**.  
3. Start all microservices (Customer, Product, Order, Payment, Notification).  
4. Ensure **Kafka** and **MongoDB/PostgreSQL** are running (via Docker or local setup).  
5. Start the Angular frontend.  
6. Access the system via the **API Gateway** endpoint.  

### Running with Docker Compose
```bash
docker-compose up --build
```

---

## Conclusion

This project demonstrates a production-ready **E-Commerce system** using microservices. 
It is scalable, fault-tolerant, and easy to extend with additional services. 
The system leverages asynchronous communication and centralized configuration, making it a robust choice for cloud-native applications.
