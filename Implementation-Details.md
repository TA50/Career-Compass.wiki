# Tech Stack

## Backend:
  - Framework: ASP.NET Core Web API
  - Features:
    - RESTful API endpoints
    - Entity Framework Core for database interaction
    - MediatR: managing communications
    - AutoMapper: managing mapping.
  - Database: SQL Server

- **Frontend**:
  - Framework: Next.js (React-based)
  - Features:
    - Component-based architecture
    - State management using React Context or Redux
    - Responsive design with modern CSS frameworks with ShadCn and tailwind



# Backend Architecture


The backend solution will consist of a **layered architecture** following the clean architecture with the following projects:

---

#### **1. Application**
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

#### **2. Infrastructure**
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

#### **3. API**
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
