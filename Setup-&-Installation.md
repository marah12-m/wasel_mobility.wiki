## Setup and Installation

- Prerequisites:
  - Node.js
  - npm
  - MySQL

- Step 1: Install Dependencies
  - npm install

- Step 2: Configure Environment Variables (.env)
  - PORT=3000
  - DB_HOST=127.0.0.1
  - DB_PORT=3306
  - DB_USER=root
  - DB_PASSWORD=
  - DB_NAME=wasel_mobility
  - JWT_SECRET=replace_me
  - JWT_EXPIRES_IN=1d
  - JWT_REFRESH_EXPIRES_IN_DAYS=30

- Step 3: Initialize Database
  - mysql -u your_user -p your_database < schema.sql

- Step 4: Run Application
  - Production: npm run start
  - Development: npm run dev

- Default URLs:
  - http://localhost:3000
  - http://localhost:3000/api/v1

- Docker (Optional):
  - Start: docker compose up --build
  - Stop: docker compose down