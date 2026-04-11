# Architecture

## Architecture Diagram

```mermaid
flowchart TD
    client[Web / Mobile Client]
    express[Express App]
    middleware[Middleware\nValidation + Auth + Error Handling]
    routes[Routes]
    controllers[Controllers]
    services[Services]
    models[Models]
    views[Views]
    mysql[(MySQL)]
    ext[External Providers]
    ors[OpenRouteService]
    nom[Nominatim]
    meteo[Open-Meteo]

    client --> express
    express --> routes
    routes --> middleware
    middleware --> controllers
    controllers --> services
    services --> models
    models --> mysql
    controllers --> views
    services --> ext
    ext --> ors
    ext --> nom
    ext --> meteo