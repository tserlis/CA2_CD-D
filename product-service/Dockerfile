# Stage 1: Build
FROM maven:3.9-eclipse-temurin-17 AS build

WORKDIR /src

COPY pom.xml .

RUN mvn -B -q dependency:go-offline

COPY src ./src

RUN mvn -B -q package -DskipTests


# Stage 2: Runtime
FROM eclipse-temurin:17-jre-alpine 

ARG APP_VERSION=dev
LABEL org.opencontainers.image.title="product-service" \
      org.opencontainers.image.version="${APP_VERSION}"

RUN addgroup -S -g 10001 app && adduser -S -u 10001 -G app app

WORKDIR /app

COPY --from=build /src/target/*.jar app.jar

USER 10001

EXPOSE 9090

ENTRYPOINT ["java", "-XX:MaxRAMPercentage=75", "-jar", "app.jar"]
