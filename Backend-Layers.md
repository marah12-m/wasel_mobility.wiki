## Backend Layers

The backend follows a layered architecture (MVC + Service Layer) to ensure clear separation of concerns.

- Server Layer:
  - Entry point (server.js)
  - Initializes Express
  - Parses JSON requests
  - Mounts routes
  - Handles global errors

- Routes Layer:
  - Defines API endpoints
  - Connects routes to controllers
  - Applies validation and authentication middleware

- Controllers Layer:
  - Receives requests
  - Calls service layer
  - Returns responses
  - Keeps logic minimal (thin controllers)

- Services Layer:
  - Contains business logic
  - Handles authentication workflows
  - Communicates with database
  - Integrates external APIs

- Models Layer:
  - Executes SQL queries
  - Interacts with MySQL using mysql2/promise

- Middleware Layer:
  - Handles validation
  - Verifies JWT authentication
  - Enforces role-based authorization
  - Manages errors

- Views Layer:
  - Formats responses
  - Ensures consistent JSON output

- Summary:
  - Improves maintainability, scalability, and code organization