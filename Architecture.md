## Architecture

The system is built using a layered RESTful architecture.

- Technology Stack:
  - Node.js
  - Express.js
  - MySQL

- API Design:
  - Resource-based endpoints:
    - /api/v1/incidents
    - /api/v1/reports
    - /api/v1/alerts

- Versioning:
  - All APIs under /api/v1

- Architectural Pattern:
  - MVC (Model-View-Controller)
  - Service Layer for business logic

- Authentication:
  - JWT-based access tokens

- Authorization:
  - Role-based:
    - Admin
    - Moderator
    - Citizen

- Validation:
  - All requests validated before processing

- External Integrations:
  - Routing
  - Reverse geocoding
  - Weather services

- Key Characteristics:
  - Scalable
  - Maintainable
  - Modular
  - Secure