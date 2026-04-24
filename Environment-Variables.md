## Environment Variables

The application requires the following environment variables:

### Database Configuration
- DB_HOST: Database host
- DB_USER: Database username
- DB_PASSWORD: Database password
- DB_NAME: Database name

### Authentication
- JWT_SECRET: Secret key for access tokens
- JWT_REFRESH_SECRET: Secret key for refresh tokens
- JWT_EXPIRES_IN: Access token expiration
- JWT_REFRESH_EXPIRES_IN_DAYS: Refresh token lifespan

### External APIs
- OPENROUTE_SERVICE_API_KEY: API key for routing service
- NOMINATIM_USER_AGENT: Identifier for geocoding service
- Ope wether map api