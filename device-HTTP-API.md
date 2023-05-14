The `device` REST API provides access to manage tasks, jobs, etc.

The majority of these endpoints require authentication by including the header `Authorization: Bearer <access-token>`, the access token can be retrieved using the `user-service`.

The base path for all endpoints is `https://domestic.mammotion.com/device-server/v1/`.

The body for POST/PUT requests is JSON unless otherwise specified.

# Endpoints

## POST `/devices/version/check`

Requires authentication.

Body: `{ "deviceIds": [...] }`