# Build
FROM maven:3.10.0-eclipse-temurin-27 AS build
WORKDIR /build
COPY pom.xml .
RUN mvn -q -B dependency:go-offline
COPY src ./src
RUN mvn -q -B -DskipTests package

# Runtime
FROM eclipse-temurin:21-jre-alpine
RUN addgroup -S valtrea && adduser -S valtrea -G valtrea
USER valtrea
WORKDIR /app
COPY --from=build /build/target/valtrea-pay-api-*.jar app.jar
EXPOSE 8080
# Partida mais rápida com pouca CPU (0,1 no plano grátis): só o compilador C1 e o coletor Serial.
ENTRYPOINT ["java", "-XX:MaxRAMPercentage=75", "-XX:TieredStopAtLevel=1", "-XX:+UseSerialGC", "-jar", "app.jar"]
