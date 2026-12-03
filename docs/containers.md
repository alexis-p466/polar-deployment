# Catalog container builds

I built the layered Dockerfile twice, changing the ISBN mismatch message in BookController between builds.

## Build 1

```console
$ ./gradlew bootJar && docker build --progress=plain -t catalog-service:dockerfile .
#1 DONE 0.1s
#2 DONE 1.4s
#3 DONE 0.1s
#4 DONE 0.0s
#4 DONE 0.4s
#5 DONE 7.1s
#5 DONE 7.8s
#5 DONE 7.9s
#7 DONE 0.4s
#8 DONE 0.1s
#6 DONE 0.8s
#10 DONE 0.1s
#9 DONE 1.1s
#11 [stage-1 4/7] COPY --from=builder /builder/extracted/dependencies/ ./
#11 DONE 0.1s
#12 [stage-1 5/7] COPY --from=builder /builder/extracted/spring-boot-loader/ ./
#12 DONE 0.1s
#13 [stage-1 6/7] COPY --from=builder /builder/extracted/snapshot-dependencies/ ./
#13 DONE 0.1s
#14 [stage-1 7/7] COPY --from=builder /builder/extracted/application/ ./
#14 DONE 0.1s
#15 DONE 1.4s
```

## Build 2

```console
$ ./gradlew bootJar && docker build --progress=plain -t catalog-service:dockerfile .
#1 DONE 0.0s
#2 DONE 0.3s
#3 DONE 0.0s
#4 DONE 0.0s
#5 DONE 0.5s
#6 CACHED
#7 DONE 0.4s
#8 DONE 1.2s
#9 CACHED
#10 CACHED
#11 [stage-1 4/7] COPY --from=builder /builder/extracted/dependencies/ ./
#11 CACHED
#12 [stage-1 5/7] COPY --from=builder /builder/extracted/spring-boot-loader/ ./
#12 CACHED
#13 [stage-1 6/7] COPY --from=builder /builder/extracted/snapshot-dependencies/ ./
#13 CACHED
#14 [stage-1 7/7] COPY --from=builder /builder/extracted/application/ ./
#14 DONE 0.1s
#15 DONE 0.3s
```

```console
$ docker run --rm --entrypoint id catalog-service:dockerfile
uid=1001(spring) gid=1001(spring) groups=1001(spring)
```

Compose has no named database volume. After I ran docker compose down and docker compose up, PostgreSQL started with fresh storage. Northern Lights replaced Compose marker.
