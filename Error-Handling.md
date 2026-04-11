## Error Handling

All API errors follow a unified response format:

```json
{
  "status": "error",
  "message": "Unauthorized access",
  "code": 401
}
Error Categories
400: Bad Request (validation errors)
401: Unauthorized (invalid or missing token)
403: Forbidden (role restrictions)
404: Not Found
409: Conflict (duplicate entries)
500: Internal Server Error


---

# ✅ 4. ER Diagram (إضافة للـ Architecture)

```md id="erd1"
## Database ER Diagram

The system is based on a relational MySQL schema.

```mermaid
erDiagram
USERS ||--o{ INCIDENTS : creates
USERS ||--o{ REPORTS : submits
INCIDENTS ||--o{ ALERTS : triggers
REPORTS ||--o{ REPORT_VOTES : receives  
Note

The full schema is defined in schema.sql

---

# ✅ 5. Testing (Unit + Integration)

```md id="test1"
## Testing Strategy

### Current Coverage

- Performance testing using k6
- Request validation
- Role-based authorization
- Database constraints

### Future Improvements

- Unit testing using Jest or Mocha
- Integration testing for full API flows
- Mocking external services for isolated tests













