FROM gradle:9.2.1-jdk21-corretto AS build
WORKDIR /home/gradle/project
COPY --chown=gradle:gradle . .
RUN gradle bootJar --no-daemon

FROM eclipse-temurin:21-jre
WORKDIR /app
COPY --from=build /home/gradle/project/build/libs/*.jar app.jar
EXPOSE 9820
ENTRYPOINT ["java", "-jar", "app.jar"]

