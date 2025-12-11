# SmileCare - Dental Clinic Management System

> An Object-Oriented Analysis and Design (OOAD) Case Study for a simple dental clinic appointment system.

## Project Overview

This project represents the analysis and design phase for **SmileCare**, a lightweight, internal management system for a small dental clinic. The primary goal is to move from manual, paper-based appointment and patient tracking to a streamlined digital solution. The system is designed for use by clinic staff (Receptionists and Doctors) to manage daily operations efficiently.

This repository serves as an academic exercise to demonstrate proficiency in Object-Oriented Analysis and Design (OOAD). It intentionally focuses on the design artifacts rather than implementation code.

## Core Features

The system is designed to support the following key functionalities:

- **Patient Management:** Allows receptionists to register new patients.
- **Appointment Scheduling:** Enables creating, modifying, canceling, and viewing appointments.
- **Doctor Availability:** The system automatically checks for doctor availability and prevents scheduling conflicts.
- **Personalized Schedules:** Doctors can view their own daily and upcoming schedules.
- **Visit & Treatment Records:** Doctors can document the details of each patient visit, including notes and treatments performed.
- **Payment Tracking:** Receptionists can record the payment status for each visit.
- **Automated Reminders:** The system provides internal notifications to staff before appointments.
- **Walk-in Support:** Functionality to handle immediate appointments for walk-in patients.

## Project Scope & Methodology

This repository **does not contain implementation code**. It is an exercise in applying OOAD principles to a real-world problem. The process followed these steps:

1.  **Requirements Gathering:** Analyzing a Statement of Work (SOW) to extract functional and non-functional requirements.
2.  **Use Case Analysis:** Identifying system actors and their interactions with the system.
3.  **System Design:** Creating a Class Diagram that models the system's domain, relationships, and behaviors.

## System Actors

- **Receptionist:** Manages patients and the appointment schedule.
- **Doctor:** Manages their personal schedule and records clinical information for patient visits.
- **System:** Handles automated tasks like checks and notifications.

## Use Case Diagram

The following diagram illustrates the interactions between the actors and the system's core functionalities.

_(Here you will add your Use Case Diagram image)_
`![Use Case Diagram](/SmileCare%20usecase%20diagram.png)`

## Class Diagram

The class diagram models the static structure of the system, including the main classes, their attributes, methods, and the relationships between them.

_(Here you will add your Class Diagram image)_
`![Class Diagram](/Smilecare%20class%20diagram_.drawio.png)`

## Key Object-Oriented & Design Concepts Applied

This design intentionally demonstrates several core OO concepts and architectural decisions:

### Design Principles & Patterns

- **Factory Pattern / Static Factory Methods:** I restricted direct object instantiation (using `new`) and instead implemented creation methods (e.g., inside `ClinicManagement` or static methods on entities). This encapsulates the creation logic, ensuring that objects are always initialized in a valid state and allowing for more descriptive method names.
- **SRP (Single Responsibility Principle):** Classes are designed with a single focus. For example, `ClinicManagement` handles the business logic coordination, while entity classes like `Appointment` manage their own state and data integrity.
- **Delegation:** Instead of embedding complex logic inside actor classes (like `Receptionist`), the design delegates these tasks to the service layer. The actors simply trigger the actions.
- **Encapsulation:** Entities protect their internal state. For instance, `ClinicManagement` validates business rules, but the actual state update is handled securely inside the entity class itself.

### Architectural Decisions & Refactoring

- **Avoiding the "Middle Man" Smell:** Initially, one might consider creating wrapper methods inside the `Receptionist` class just to call the service layer (e.g., `Receptionist.addPatient()` calling `ClinicManagement.addPatient()`). I avoided this anti-pattern by passing the `ClinicManagement` object directly to the actors. This allows the actors to interact with the service layer directly without creating unnecessary pass-through methods in the class definition.
- **Preventing "Message Chains":** By properly structuring the relationships and passing necessary dependencies (like the management service), the design avoids long, brittle navigation chains (e.g., `objectA.getObjectB().getObjectC().doSomething()`), ensuring cleaner and more maintainable code.

### OO Relationships

- **Generalization:** The design accounts for a potential `User` superclass from which `Doctor` and `Receptionist` inherit common attributes, promoting code reuse.
- **Composition:** Strong "part-of" relationships are enforced, such as `Payment` being strictly tied to the lifecycle of a `Visit`.
- **Dependency:** The service layer (`ClinicManagement`) depends on domain entities to perform operations, illustrating a clean separation of concerns.
- **Association:** The system models standard interactions between independent entities. For example, a **Patient** is associated with an **Appointment** (a patient books an appointment), and a **Doctor** is associated with an **Appointment** (a doctor attends the appointment). The lifecycle of one does not rigidly depend on the other.
- **Aggregation:** Represents a "has-a" relationship where the child can exist independently of the parent. This is observed in the **ClinicManagement** system, which maintains registries (lists) of **Patients** and **Doctors**. While the system groups them, a doctor or patient is an independent entity that exists regardless of the list.

### General Philosophy (KISS, DRY, YAGNI)

- **KISS:** The scope was intentionally kept small, focusing only on core clinic needs.
- **DRY:** Business logic is centralized in the service layer rather than scattered across different classes.
- **YAGNI:** Features like insurance integration were explicitly excluded as they were not part of the requirements.

## Tools Used

- **UML Modeling:** Draw.io (or similar tool).
