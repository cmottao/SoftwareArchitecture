# SoftwareArchitecture

Practices developed during the "Software Architecture" course. Its purpose is to organize and document the laboratories and the final exam where theoretical concepts were applied in a practical way, including architectural structures and properties, components and connectors, architectural styles and patterns, quality attributes, and design decisions.

Each folder contains the statement (`laboratory-N.md` or `final-exam.md`) and the solution (`README.md`), along with its diagrams and code when applicable.

## Laboratory 1: Architectural Design

This laboratory builds, deploys, and tests a small monolithic web application for managing student grades. It uses Flask for the web application, MySQL for persistence, and Docker Compose for deployment. The solution analyzes the system properties (functionality, fault tolerance, maintainability, performance, and portability) and the layered structure of the application: templates, controllers, services, repositories, and models.

## Laboratory 2: Components and Connectors

This laboratory implements a simple distributed system with multiple components that communicate through different connectors. The architecture includes a GraphQL service (FastAPI + Strawberry) backed by MongoDB and a REST service (Flask) backed by MySQL. The solution documents the system using a component and connector (C&C) view.

## Laboratory 3: Structural Architectural Patterns

This laboratory designs and deploys a system based on the **Broker** architectural pattern. A RabbitMQ broker acts as the central connector between a FastAPI producer and a Python worker that stores the received messages in MongoDB. The solution explains how asynchronous communication through the broker decouples the components in space and time.

## Final Exam: Digital Fare Collection System (TuRuta)

The final exam is a written assignment that designs the architecture of TuRuta, a digital fare collection system for a city bus network with 1,200 buses and around 25,000 validations per minute at peak hour. The system integrates an external payment gateway and a legacy subsidy system that cannot be modified.

The solution covers:

| Part | Description |
|------|-------------|
| Part I — Architectural design | C&C view, service-based style with asynchronous messaging, structural patterns (API Gateway, Message Queue, Anti-Corruption Layer, Circuit Breaker, Database per Service), and deployment view. |
| Part II — Reliability | Quality scenario for lost validator responses, idempotency keys and Transactional Outbox as improvements, and their tradeoffs. |
| Part III — Selected attribute and decisions | Performance & Scalability scenario and tactics, the conflict between Reliability and Performance, and the decision log. |
