The backend of the Wasel Mobility Incident API follows a layered architecture (MVC + Service Layer) to ensure separation of concerns, maintainability, and scalability.

Server Layer

The entry point of the application is server.js.
It is responsible for:

Initializing the Express application
Enabling JSON parsing
Mounting API routes
Registering global error handling middleware
Routes Layer

Located in src/routes/.
This layer defines all API endpoints and connects them with the appropriate middleware.

Responsibilities:

Mapping HTTP requests to controllers
Applying validation middleware
Applying authentication and authorization rules
Controllers Layer

Located in src/controllers/.
Controllers act as intermediaries between routes and services.

Responsibilities:

Receiving incoming requests
Calling the appropriate service functions
Returning responses to the client

Controllers are intentionally kept thin to avoid business logic duplication.

Services Layer

Located in src/services/.
This is the core business logic layer of the application.

Responsibilities:

Implementing business rules
Handling authentication workflows
Coordinating database operations
Integrating with external APIs
Models Layer

Located in src/models/.
Responsible for direct interaction with the database.

Responsibilities:

Executing SQL queries
Managing data persistence
Using mysql2/promise for database communication
Middleware Layer

Located in src/middleware/.

Responsibilities:

Request validation
Authentication (JWT verification)
Authorization (role-based access control)
Error handling
Views Layer

Located in src/views/.

Responsibilities:

Formatting API responses
Ensuring consistent JSON structure across the application
Summary

This layered design improves code organization, promotes reuse, and simplifies testing and maintenance.