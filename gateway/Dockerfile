# --- build ---
FROM eclipse-temurin:21-jdk AS build
WORKDIR /app
COPY . .
RUN chmod +x gradlew && ./gradlew bootJar -x test --no-daemon

# --- runtime ---
FROM eclipse-temurin:21-jre-alpine
RUN addgroup -S kontia && adduser -S kontia -G kontia
WORKDIR /app
COPY --from=build /app/build/libs/gateway-0.0.1-SNAPSHOT.jar app.jar
USER kontia
EXPOSE 8090
ENTRYPOINT ["java", "-jar", "app.jar"]
