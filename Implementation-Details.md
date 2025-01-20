# Tech Stack

## Backend
  - Framework: ASP.NET Core Web API
  - Features:
    - RESTful API endpoints
    - Entity Framework Core for database interaction
    - MediatR: managing communications
    - AutoMapper: managing mapping.
    - IdentityCore: managing authentication and user management.
  - Database: SQL Server

- **Frontend**
  - Framework: Next.js (React-based)
  - Features:
    - Component-based architecture
    - State management using React Context or Redux
    - Responsive design with modern CSS frameworks with ShadCn and tailwind



# Backend Architecture


The backend solution will consist of a **layered architecture** following the clean architecture with the following projects:

---

#### **Application**
- **Purpose**: Contains all the business logic of the project.
- **Key Responsibilities**:
  - Encapsulates business logic and application rules.
  - Defines domain models, use cases, and services.
  - Exposes abstractions (interfaces) for infrastructure implementations.
  - Handles application-specific behaviors (e.g., validation, rules enforcement).
- **Key Technologies**:
  - Domain-Driven Design (DDD) principles.
  - Mediator pattern via **MediatR** for communication between services and the application layer.

---

#### **Infrastructure**
- **Purpose**: Handles all persistence and infrastructure concerns.
- **Key Responsibilities**:
  - **Database Interaction**:
    - Entity Framework Core configuration, migrations, and repositories.
  - **Infrastructure Services**:
    - Sending emails.
    - Generating and validating JWT tokens.
    - Cryptographic services (e.g., hashing passwords).
    - **Search**:
      - Integrates with Elasticsearch for advanced search functionality.
      - Configures indices and mappings for efficient querying.
    - **Logging**:
      - Uses **Serilog** for structured logging.
      - Supports sinks like console, files, and Elasticsearch for centralized log management.
  - Implements abstractions defined by the application layer.
- **Key Technologies**:
  - **Entity Framework Core**: ORM for database interactions.
  - **Elasticsearch**: For implementing powerful and scalable search capabilities.
  - **Serilog**: For structured logging and centralized log storage.
  - Dependency Injection: Binds application-layer abstractions to infrastructure implementations.

---

#### **API**
- **Purpose**: The entry point for the application, providing endpoints for external clients.
- **Key Responsibilities**:
  - Exposes RESTful endpoints using ASP.NET Core controllers.
  - Implements the service layer and orchestrates requests to the application layer.
  - Includes middleware for:
    - Authentication and Authorization (JWT-based).
    - Error handling.
    - Request and response logging using **Serilog**.
    - Metrics and telemetry.
  - Supports search endpoints for querying scenarios and related data via Elasticsearch.
- **Key Technologies**:
  - ASP.NET Core Web API for building HTTP services.
  - Middleware for cross-cutting concerns like authentication, error handling, and logging.
  - **Serilog** for logging.
  - **Elasticsearch** for search-related APIs.

---

### Communication and Dependencies
1. **Service Layer and Application Layer**:
   - Communication between the service layer (API) and the application layer is mediated through **MediatR**, promoting clean separation and testability.
2. **Application Layer and Infrastructure Layer**:
   - The application layer defines abstractions (e.g., repositories, token generators, search services), which are implemented in the infrastructure layer.

---

### Search Functionality with Elasticsearch
- **Implementation**:
  - Configure indices and mappings for entities such as `Scenario` to support text-based and filtered searches.
  - Use Elasticsearch SDK (e.g., `Elasticsearch.Net` or `NEST`) to integrate with the infrastructure layer.
  - Implement an abstraction in the application layer to decouple Elasticsearch logic.
- **Search API**:
  - Provide endpoints to allow users to search scenarios by keywords, tags, or structured fields.

---

### Logging with Serilog
- **Implementation**:
  - Set up Serilog in the API project for centralized and structured logging.
  - Configure sinks for:
    - Console (for local development).
    - File-based logging (for persistent logs).
    - Elasticsearch sink (for integration with Elasticsearch).
  - Log important events, such as API requests/responses, errors, and user activity.
- **Benefits**:
  - Enhanced traceability for debugging and monitoring.
  - Centralized log management when integrated with Elasticsearch and Kibana.

---
### Frontend Architecture

The frontend will be built using **Next.js**, a React-based framework, to provide a modern, dynamic, and responsive user experience. It incorporates server-side rendering (SSR) and static site generation (SSG) to optimize performance and SEO.

---

#### **Key Features**
1. **Component-Based Architecture**:
   - Breaks the user interface into reusable and independent components to ensure modularity and reusability.
   - Examples:
     - `ScenarioList`: Displays a list of scenarios.
     - `ScenarioDetail`: Renders the details of a single scenario.
     - `ScenarioForm`: Handles the creation and editing of scenarios.
     - `SearchBar`: Provides search and filtering functionality.

4. **Routing**:
   - Built-in `App Routing` provided by Next.js.
   - Implements dynamic routing for entities such as scenarios:
     - `/scenarios`: Displays all scenarios.
     - `/scenarios/[id]`: Displays a specific scenario.
   - Nested routing for related features (e.g., `/projects` or `/tags`).

5. **Search Integration**:
   - Integrates with the backend's Elasticsearch-powered API endpoints.

6. **Responsive Design**:
   - Uses modern CSS frameworks (e.g., Tailwind CSS and ShadCn) to ensure the application is accessible and visually appealing across devices (desktop, tablet, mobile).

7. **Authentication**:
   - Implements **JWT-based authentication** with protected routes for user-specific pages.

8. **Error Handling**:
   - Provides centralized error handling with user-friendly messages.
   - Includes global error boundaries for React components.

---

#### **Folder Structure**
Organized for scalability and maintainability:
```
# All inside /src folder
/components
  /Scenario
    - ScenarioList.jsx
    - ScenarioDetail.jsx
    - ScenarioForm.jsx
  /Layout
    - Header.jsx
    - Footer.jsx
  /Common
    - SearchBar.jsx
/pages
  - index.js
  - scenarios/index.js
  - scenarios/[id].js
  - login.js
/context
  - AuthContext.js
  - ScenarioContext.js
/services
  - /api // Handles API calls
  - /auth // Authentication-related functions
/styles
  - global.css // Global styles
```

---

#### **Technologies Used**
1. **Framework**: Next.js
3. **Styling**: Tailwind CSS and ShadCn
4. **API Integration**: Axios or Fetch API for backend communication
5. **Authentication**: JWT-based with NextAuth.js or custom middleware
6. **Testing**:
   - Unit Testing: Vitest and React Testing Library
   - End-to-End Testing: Cypress



---


# Domain Models

## User (Aggregate Root)
Represents an individual using the application, leveraging **ASP.NET Identity Core** for authentication and user management. Supports multi-tenant functionality by associating users with their own fields and tags.

| **Attribute**     | **Type**              | **Description**                            |
|--------------------|-----------------------|--------------------------------------------|
| `Id`          | `UserId`              | Unique identifier for the user (Primary Key). |
| `Username`        | `string`              | User's chosen name (managed by Identity Core). |
| `Email`           | `string`              | User's email address (managed by Identity Core). |
| `PasswordHash`    | `string`              | Hashed password for authentication (managed by Identity Core). |
| `CreatedAt`       | `datetime`            | Timestamp when the user account was created. |
| `UpdatedAt`       | `datetime`            | Timestamp when the user account was last updated. |
| **Relationships** |                       |                                              |
| `ScenarioIds`     | `ICollection<ScenarioId>` | References to scenarios created by the user. |
| `TagIds`          | `ICollection<TagId>`      | References to tags defined by the user.      |
| `FieldIds`        | `ICollection<FieldId>`    | References to fields defined by the user.    |

---

## Scenario (Aggregate Root)
Represents a documented scenario that users create to store structured or free-form data about achievements or experiences.

| **Attribute**      | **Type**            | **Description**                            |
|---------------------|---------------------|--------------------------------------------|
| `Id`       | `ScenarioId`        | Unique identifier for the scenario (Primary Key). |
| `UserId`           | `UserId`            | Foreign key linking to the `User` who created the scenario. |
| `Title`            | `string`            | Brief title or name for the scenario.       |
| `Date`             | `datetime?`         | [Optional] Custom date related to the scenario, such as event date. |
| `CreatedAt`        | `datetime`          | Timestamp when the scenario was created.    |
| `UpdatedAt`        | `datetime`          | Timestamp when the scenario was last updated. |
| **Relationships**  |                     |                                             |
| `TagIds`           | `ICollection<TagId>` | References to tags associated with this scenario. |
| `ScenarioFields`   | `ICollection<ScenarioField>` | List of fields and their values in the scenario. |

### ScenarioField (Part of Scenario Aggregate)
Stores the values of fields for a specific scenario.

| **Attribute**      | **Type**           | **Description**                            |
|---------------------|--------------------|--------------------------------------------|
| `FieldId`          | `FieldId`          | Foreign key linking to the `Field`.         |
| `Value`            | `string`           | Content or value of the field.              |
---

## Tag (Aggregate Root)
Represents a keyword or category assigned to scenarios for better organization and searchability.

| **Attribute**     | **Type**           | **Description**                            |
|--------------------|--------------------|--------------------------------------------|
| `Id`           | `TagId`            | Unique identifier for the tag (Primary Key). |
| `UserId`          | `UserId`           | Foreign key linking to the `User` who owns the tag. |
| `Name`            | `string`           | (Unique) name of the tag (e.g., "Leadership").       |
| `CreatedAt`       | `datetime`         | Timestamp when the tag was created.         |
| `UpdatedAt`       | `datetime`         | Timestamp when the tag was last updated.    |

---

## Field (Aggregate Root)
Defines the structure of a scenario by representing individual components (e.g., "Situation", "Task", "Action", "Result"). Each field is scoped to a specific user.

| **Attribute**     | **Type**           | **Description**                            |
|--------------------|--------------------|--------------------------------------------|
| `Id`         | `FieldId`          | Unique identifier for the field (Primary Key). |
| `UserId`          | `UserId`           | Foreign key linking to the `User` who owns the field. |
| `Name`            | `string`           | (Unique) Name of the field (e.g., "Task").           |
| `CreatedAt`       | `datetime`         | Timestamp when the field was created.       |
| `UpdatedAt`       | `datetime`         | Timestamp when the field was last updated.  |

---

## UML Diagram
```mermaid
classDiagram
    class User {
        Id 
        Username
        Email
        PasswordHash
        CreatedAt
        UpdatedAt
        ScenarioIds
        TagIds
        FieldIds
    }

    class Scenario {
        Id
        UserId
        Title
        Date?
        CreatedAt
        UpdatedAt
        TagIds
        ScenarioFields
    }

    class Tag {
        Id
        UserId
        Name
        CreatedAt
        UpdatedAt
    }

    class Field {
        Id
        UserId
        Name
        CreatedAt
        UpdatedAt
    }

    class ScenarioField {
        FieldId
        Value
    }

    User --> Scenario : owns
    User --> Tag : defines
    User --> Field : defines
    Scenario --> Tag : references (Many-to-Many)
    Scenario --> ScenarioField : contains
    ScenarioField --> Field : references
