## Project Structure

This project follows a layered MVC architecture.

```text
wasel_mobility/
├── performance-tests/    # k6 test scenarios
├── reports/              # test reports and results
├── src/                  # main source code
│   ├── config/           # configuration files
│   ├── controllers/      # request handlers
│   ├── middleware/       # auth & validation logic
│   ├── models/           # database queries
│   ├── routes/           # API routes
│   ├── services/         # business logic
│   ├── utils/            # helper functions
│   ├── validators/       # input validation schemas
│   └── views/            # response formatting
├── schema.sql            # database schema
└── server.js             # application entry point