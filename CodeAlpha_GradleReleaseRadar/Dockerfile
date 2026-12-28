FROM gradle:8.12-jdk21 AS build
WORKDIR /workspace
COPY . .
RUN gradle --no-daemon test jar
FROM eclipse-temurin:21-jre-alpine
WORKDIR /app
RUN apk upgrade --no-cache && adduser -D -u 10001 appuser
COPY --from=build /workspace/build/libs/release-radar-*.jar app.jar
USER appuser
EXPOSE 8080
HEALTHCHECK --interval=20s --timeout=3s CMD wget -qO- http://localhost:8080/healthz || exit 1
ENTRYPOINT ["java", "--add-modules=jdk.httpserver", "-jar", "app.jar"]
