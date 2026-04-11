flowchart TD
    client[Web / Mobile Client]
    express[Express App]

    routes[Routes]
    middleware[Middleware\nValidation + Auth + Error Handling]
    controllers[Controllers]
    services[Services]
    models[Models]
    mysql[(MySQL)]

    openRouteService[OpenRouteService]
    nominatim[Nominatim]
    openMeteo[Open-Meteo]

    client --> express
    express --> routes
    routes --> middleware
    middleware --> controllers
    controllers --> services
    services --> models
    models --> mysql

    services --> openRouteService
    services --> nominatim
    services --> openMeteo