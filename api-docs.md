# API Documentation

## Authentication

Our API uses JWT-based authentication. To authenticate, send a POST request 
to `/api/v1/login` with your credentials.

Once authenticated, tokens are valid for **1 hour** and must be renewed 
using the `/api/v1/refresh` endpoint before they expire.

Include the token in the `X-Auth-Token` header for all API requests.
