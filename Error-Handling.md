## Error Handling

The system uses centralized error handling for consistency.

- Application Errors:
  - Handled using AppError class

- Database Errors:
  - Duplicate key → 409 Conflict
  - Invalid foreign key → 400 Bad Request

- Server Errors:
  - Unexpected issues → 500 Internal Server Error

- Error Flow:
  - Error occurs in any layer
  - Passed to error middleware
  - Converted to HTTP response

- Response Format Example:
  - {
      "status": "error",
      "message": "Invalid input"
    }

- Goals:
  - Consistent responses
  - Secure error handling
  - Better debugging