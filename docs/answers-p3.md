# Bonus answers

1. Deleting the file leaves the secret in an earlier image layer.
2. Kubernetes gives clients a stable service name. Eureka lets clients choose a replica.
3. The ID token identifies the user to Edge Service. The access token authorizes requests to Catalog Service.
4. The Redis session shares the authorized client. Otherwise, a second replica lacks the access token to relay.
5. Catalog checks tokens locally, so a token works until expiry (five minutes after issuance, plus clock skew).
6. The authentication entry point returns 401 for a missing or invalid token. The access-denied handler returns 403 for insufficient permissions.
