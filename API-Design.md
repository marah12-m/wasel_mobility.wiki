# API Design

## Principles

- RESTful design
- Versioned under /api/v1
- Separation of public and protected routes
- Early validation before controllers

## Layers

Routes → Middleware → Controllers → Services → Models

## Example Areas

- /auth
- /incidents
- /reports
- /alerts
- /checkpoints