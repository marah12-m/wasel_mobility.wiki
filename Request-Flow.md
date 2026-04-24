## Request Flow

This describes how a request moves through the system.

- Step 1: Client Request
  - Client sends request (e.g., GET /api/v1/incidents)

- Step 2: Route Matching
  - Request is matched in src/routes/

- Step 3: Middleware Execution
  - Validate request (body, params, query)
  - Authenticate using JWT
  - Authorize based on roles

- Step 4: Controller
  - Receives request
  - Passes data to service layer

- Step 5: Service Layer
  - Executes business logic
  - Performs database operations
  - Calls external APIs if needed

- Step 6: Model Layer
  - Runs SQL queries on MySQL

- Step 7: View Layer
  - Formats response into JSON

- Step 8: Response Sent
  - Response returned to client

- Step 9: Error Handling
  - Errors passed to global error middleware

- Summary Flow:
  - Client → Route → Middleware → Controller → Service → Model → View → Response