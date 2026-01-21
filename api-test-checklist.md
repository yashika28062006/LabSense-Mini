# API / Backend Flow Test Checklist

## 1. API Response Validation
- API returns expected status codes (200, 400, 500)
- Response body contains required fields

## 2. Input Validation
- Backend rejects invalid prompts (empty, too long)
- Proper error messages returned

## 3. Error Handling
- On failure, system returns meaningful errors
- UI displays clear error message

## 4. Performance
- API response time is within acceptable limits
- No timeout issues

## 5. Data Persistence
- Lab progress and completion status saved correctly
- No data loss on refresh

## 6. Security / Authorization (Basic)
- API access should be protected (if needed)
- No unauthorized access to lab data
