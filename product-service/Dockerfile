FROM eclipse-temurin:17-jre

WORKDIR /app

COPY target/product-service.jar app.jar

EXPOSE 9090

ENTRYPOINT ["java", "-jar", "app.jar"]
