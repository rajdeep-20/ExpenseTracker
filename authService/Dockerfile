FROM gradle:8.5-jdk21 AS build
WORKDIR /home/gradle/project
COPY --chown=gradle:gradle . .
RUN gradle :app:bootJar --no-daemon

FROM eclipse-temurin:21-jre
WORKDIR /app
COPY --from=build /home/gradle/project/app/build/libs/*.jar app.jar
EXPOSE 9811
ENTRYPOINT ["java", "-jar", "app.jar"]

