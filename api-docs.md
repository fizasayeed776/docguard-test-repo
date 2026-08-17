# API Reference

## Authentication

JWT access tokens are issued by the auth service and expire after 1 hour. After expiration, clients must re-run POST /api/v2/auth/login and then refresh via POST /api/v2/auth/refresh before continuing.

Only the Authorization header with the Bearer token is accepted for protected endpoints.
