# ReleaseRadar

Java 21 HTTP service that reports release version and commit on `/healthz`. Gradle runs the unit tests, JaCoCo report, and JAR build. The container image uses a Java 21 runtime and a non-root user.

This is a small JDK `HttpServer` app, not a Spring project. Dependency versions live in `gradle/libs.versions.toml`. There is no dependency lockfile in this project.

## Run

```bash
./gradlew test jacocoTestReport run
# Windows: .\gradlew.bat test jacocoTestReport run
curl http://localhost:8080/healthz
```

Container:

```bash
docker build -t release-radar .
docker run --rm -p 8080:8080 release-radar
```

## CI

Root GitHub Actions builds this project with `./gradlew clean test jacocoTestReport build` and builds the Docker image. The workflow does not publish the image to a registry.

## Notes

- Unit tests cover the health JSON without starting the server.
- The runtime image includes a `/healthz` health check.
