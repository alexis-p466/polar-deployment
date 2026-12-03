# Practicum 3 demo

I started the system using [the Kubernetes steps](kubernetes.md). The edge used the Envoy tunnel. For the other two services I ran these in separate terminals:

```bash
kubectl --context polar port-forward svc/polar-keycloak 8080:8080
kubectl --context polar port-forward svc/catalog-service 9001:80
```

## Catalog permissions

```bash
issuer=http://polar-keycloak:8080/realms/PolarBookshop
token() {
  curl --resolve polar-keycloak:8080:127.0.0.1 -fsS "$issuer/protocol/openid-connect/token" \
    -d client_id=polar-test -d grant_type=password -d username="$1" -d password=password |
    python3 -c 'import json,sys; print(json.load(sys.stdin)["access_token"])'
}
book='{"isbn":"0132350882","title":"Atlas","author":"Polar","price":10,"publisher":"Polarsophia"}'
# Start with this ISBN absent. Run the successful create last.
curl -i localhost:9001/books -H 'Content-Type: application/json' -H "Authorization: Bearer $(token bjorn)" -d "$book"
curl -i localhost:9001/books -H 'Content-Type: application/json' -d "$book"
curl -i localhost:9001/books -H 'Content-Type: application/json' -H "Authorization: Bearer $(token isabelle)" -d "$book"
```

Bjorn got 403, the anonymous request got 401, and Isabelle got 201. I decoded the test JWT locally. Its issuer was http://polar-keycloak:8080/realms/PolarBookshop, its subject was 26372009-7cee-4950-b0be-42a5cc1e649f, its expiration was 1796314145 (Unix seconds), and its roles were employee and customer. Atlas's createdBy matched that subject.

## Gateway checks

Chrome could browse /books anonymously. GET /user returned 401 before login, and POST /books without a CSRF token returned 403. The rate-limit headers reported a burst capacity of 20 and a refill rate of 10. A concurrent burst of 40 requests produced 20 responses with status 429.

After login at /oauth2/authorization/keycloak, /user showed Isabelle Dahl as employee and customer. The replacement edge pod read the session and authorized client from Redis, so I stayed signed in. Replacing Redis cleared the session and /user returned 401. For this port-forward, map polar-keycloak to 127.0.0.1 on the browser machine.

I refreshed /user in the same tab after each replacement:

```bash
kubectl --context polar delete pod -l app=edge-service
kubectl --context polar rollout status deploy/edge-service
kubectl --context polar delete pod -l app=polar-redis
kubectl --context polar rollout status deploy/polar-redis
```

With the catalog offline, 21 GET requests returned the empty 200 fallback. The edge log showed catalogCircuitBreaker going from CLOSED to OPEN and rejecting the next call.

## Audit migration

In practicum3-audit-release-1, V4 sets missing auditors to unknown. After the rollout, V5 fills any remaining gaps and adds NOT NULL. Applying the constraint earlier would reject writes from older replicas.
