# Local Kubernetes checks

## Start the system

From this repository with JDK 21, Docker, minikube, and kubectl installed:

```bash
minikube start -p polar --driver=docker --cpus=4 --memory=6144 --keep-context
kubectl --context polar create configmap keycloak-realm-config --from-file=keycloak/realm-config.json --dry-run=client -o yaml | kubectl --context polar apply -f -
kubectl --context polar apply -f kubernetes/platform/development/services
for app in catalog-service edge-service; do
  (cd "../$app" && ./gradlew bootBuildImage)
  minikube -p polar image load "$app"
  kubectl --context polar apply -f "../$app/k8s"
  kubectl --context polar rollout status "deployment/$app"
done
```

Each application also has a Tiltfile. With the platform running, use tilt up --context polar in the app's directory for the edit/build/deploy loop. Use separate ports for Tilt's dashboard if running both at once.

## Pod replacement and health checks

After I deleted one of two catalog pods, its replacement joined the endpoints once ready.

| With PostgreSQL scaled to zero | Catalog readiness | Catalog restarts | Ready service endpoints | GET through the edge |
|---|---|---:|---|---|
| Database in readiness | 0/2 | 0 | None | 200, empty fallback |
| Database in liveness | Changing during restarts (1/2 at one sample) | 2 | None at the endpoint check | 200, empty fallback |

Readiness stopped routing traffic to the pods. Liveness needlessly restarted both pods during the database outage. I restored PostgreSQL, the readiness check and one catalog replica.

```bash
kubectl --context polar scale deploy/catalog-service --replicas=2
kubectl --context polar get pods -l app=catalog-service -w
kubectl --context polar scale deploy/polar-postgres --replicas=0
kubectl --context polar get endpoints catalog-service
curl -i localhost:9000/books
kubectl --context polar scale deploy/polar-postgres --replicas=1
```

## Persistent storage

GET still returned Atlas after the new PostgreSQL pod mounted the same catalog-data claim. Replacing Redis only required signing in again. Losing PostgreSQL data would erase books.

## Gateway API

```bash
kubectl --context polar apply --server-side -f https://github.com/envoyproxy/gateway/releases/download/v1.10.0/install.yaml
kubectl --context polar apply -f kubernetes/gateway.yml
minikube tunnel -p polar
# In another terminal:
kubectl --context polar get gateway,httproute
curl -i localhost:9000/books
```

The Gateway listens on port 9000. The HTTPRoute forwards requests to edge-service:80. The tunnel returned the catalog.
