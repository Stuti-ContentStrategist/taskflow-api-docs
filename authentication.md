# Authentication

The TaskFlow API uses API key authentication. Every request must include your API key.

## Header Format

Authorization: Bearer YOUR_API_KEY

Example:

curl -H "Authorization: Bearer abc123xyztoken" \
https://api.taskflow.com/v1/tasks

## Notes

- Keep API keys secure.
- Keys can be regenerated.
- Rate limits apply per account plan.
- API keys must not be shared publicly.
