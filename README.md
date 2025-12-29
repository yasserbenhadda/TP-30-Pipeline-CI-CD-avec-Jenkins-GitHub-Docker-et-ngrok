# Microservices Architecture Project

This project demonstrates a Microservices Architecture using the Spring Boot and Spring Cloud ecosystem. It consists of multiple independent services that communicate with each other, managed by a central discovery server and accessible through an API gateway.

## Services Overview

The project is composed of the following microservices:

*   **Eureka Server (`server_eureka`)**:
    *   Acts as the Service Registry and Discovery server.
    *   All other services register themselves here, allowing them to discover each other dynamically.
    *   Port: `8761` (Standard Eureka port).

*   **Gateway Service (`gateway`)**:
    *   Implements the API Gateway pattern using Spring Cloud Gateway.
    *   Serves as the single entry point for all client requests.
    *   Routes requests to the appropriate microservices (Car or Client) based on the request path.
    *   Uses Eureka to locate service instances.

*   **Client Service (`client`)**:
    *   A functional microservice responsible for managing Client entities.
    *   Built with Spring Boot, Spring Data JPA, and Spring Data REST.
    *   Uses MySQL (or H2 in dev) as the database.
    *   Registers with Eureka.

*   **Car Service (`car`)**:
    *   A functional microservice responsible for managing Car entities.
    *   Built with Spring Boot, Spring Data JPA, and Spring Data REST.
    *   Uses MySQL (or H2 in dev) as the database.
    *   Registers with Eureka.

## Technology Stack

*   **Java**: 17
*   **Spring Boot**: 3.2.0
*   **Spring Cloud**: 2023.0.0
    *   Spring Cloud Netflix Eureka
    *   Spring Cloud Gateway
*   **Database**: MySQL / H2
*   **Build Tool**: Maven

## Architecture & Screenshots

<img width="922" height="459" alt="image" src="https://github.com/user-attachments/assets/3cd9f783-3d51-450c-b04c-be046a05073e" />

<img width="1613" height="340" alt="image" src="https://github.com/user-attachments/assets/0249a242-cd08-4653-bb7e-5aa0ae18ab6a" />

<img width="923" height="459" alt="image" src="https://github.com/user-attachments/assets/ef95114b-9c9d-4511-98db-6625ddbeca8c" />

<img width="963" height="315" alt="image" src="https://github.com/user-attachments/assets/5e0b1764-4a99-42a1-957f-b3f8d4ba98c6" />
