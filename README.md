# Polar Bookshop deployment

This repository runs [Catalog Service](https://github.com/alexis-p466/catalog-service) and [Edge Service](https://github.com/alexis-p466/edge-service) with PostgreSQL, Redis and Keycloak. The realm and passwords are disposable development fixtures. Keep them on a local test machine.

## Run with Docker Compose

Use JDK 21, Docker with Compose, and three sibling checkouts named catalog-service, edge-service and polar-deployment. Start in polar-deployment. The build commands create the two local image names used by Compose.

```bash
docker compose -f docker/docker-compose.yml config -q
(cd ../catalog-service && ./gradlew bootBuildImage)
(cd ../edge-service && ./gradlew bootBuildImage)
docker compose -f docker/docker-compose.yml up -d
docker compose -f docker/docker-compose.yml ps
```

Wait for Keycloak to import the test realm and the gateway to start. The catalog should be ready and the gateway should return Northern Lights and Polar Journey.

```bash
curl -fsS http://localhost:9001/actuator/health/readiness
curl -fsS http://localhost:9000/books
```

The stack binds ports 5432, 6379, 8080, 9000 and 9001 on localhost. A standalone catalog database can occupy port 5432. For browser login, the browser must resolve polar-keycloak to 127.0.0.1. The containers already use this name internally.

To stop the stack and keep the containers, run docker compose -f docker/docker-compose.yml stop from this directory. Recreating the containers can lose test data because the database has no named volume.

## Practicum 3 evidence

- [Layer caching and database recreation](docs/containers.md)
- [Kubernetes startup, readiness, storage and Gateway API](docs/kubernetes.md)
- [Authorization, session recovery, rate limiting and audit rollout](docs/demo.md)
- [Bonus answers](docs/answers-p3.md)
