# Architecture Diagram For Application

This page presents the architecture of the application and following a hexagonal architecture pattern. The diagram illustrates the key components, their interactions, and the data flow within the system.

---

## Introduction

The architecture of the application is designed to allow a user to interact with the application, allowing the user to view set goals, view them, earn rewards. The architexture also shows cloud deployments and app updates for maintainability.

![Untitled (9)](https://github.com/user-attachments/assets/ed7ddead-a4b0-4b4e-bf59-5a1767ffe1af)

---

## Component Descriptions

* **Actor:**
    * Represents the user or external system interacting with the application.
* **Application (Infrastructure) Layer - User Interface:**
    * This layer handles the user interface and interaction.
* **Domain Layer:**
    * This layer contains the core business logic of the application.
* **Database:**
    * This layer represents the database.
    * This layer handles the interaction between the Domain Layer and the Database.
* **Cloud Deployment:**
    * Represents the cloud environment where the application is deployed and updated.

---

## Data Flow

1.  The **Actor** interacts with the **User Interface** in the Application Layer.
2.  The **User Interface** communicates with the **Domain Layer** to process requests.
3.  The **Domain Layer** interacts with the **Database** through the **Data Access Layer**.
4.  Data is stored and retrieved from the **Database**.
5.  Application updates are managed through **Cloud Deployment**.