## Authentication
Our API uses JWT-based authentication. Users obtain a token via 
POST /api/v2/auth/login and must include it as a Bearer token in 
the Authorization header for all subsequent requests. Tokens expire 
after 24 hours and can be refreshed via POST /api/v2/auth/refresh.
