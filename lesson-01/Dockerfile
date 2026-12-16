FROM maven:3.9-eclipse-temurin-25 AS build
WORKDIR /work
COPY pom.xml .
COPY src src
RUN mvn -B -ntp clean verify
FROM eclipse-temurin:25-jre
WORKDIR /app
COPY --from=build /work/target/lesson-01-1.0.0.jar app.jar
USER 10001
ENTRYPOINT ["java", "-jar", "app.jar"]
