# Bug: API returns 500 on /v2/users endpoint

## Description

When calling the `/v2/users` endpoint with a valid bearer token, the server returns a 500 Internal Server Error instead of the expected user list.

## Steps to Reproduce

1. Authenticate with valid credentials
2. Send `GET /v2/users` with `Authorization: Bearer <token>`
3. Observe 500 response

## Expected Behavior

Should return 200 with user list.

## Actual Behavior

Returns 500 with `{"error": "internal_server_error"}`.

## Environment

- OS: Ubuntu 22.04
- API Version: 2.1.3
- Auth: OAuth2 Bearer Token

## Logs

```
2026-03-01T10:15:23Z ERROR [UserController] NullPointerException at UserService.java:142
2026-03-01T10:15:23Z ERROR [UserController] Failed to fetch users for tenant abc-123
```
