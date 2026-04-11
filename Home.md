# Wasel Mobility Incident API Wiki

Node.js and Express REST API for a mobility incident platform.

## System Summary

The service manages:
- Authentication
- Incidents
- Community reports
- Checkpoints
- Alerts
- Moderation logs
- External location enrichment

## Key Features

- REST API under `/api/v1`
- JWT authentication + refresh tokens
- Role-based access control (admin, moderator, citizen)
- MySQL database
- External APIs integration (routing, geocoding, weather)
- k6 performance testing suite