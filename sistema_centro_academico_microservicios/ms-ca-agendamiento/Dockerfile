FROM maven:3.9.9-eclipse-temurin-17 AS build
WORKDIR /workspace
COPY pom.xml .
COPY ms-ca-config/pom.xml ms-ca-config/pom.xml
COPY ms-ca-discovery/pom.xml ms-ca-discovery/pom.xml
COPY ms-ca-edge/pom.xml ms-ca-edge/pom.xml
COPY ms-ca-personas/pom.xml ms-ca-personas/pom.xml
COPY ms-ca-recursos/pom.xml ms-ca-recursos/pom.xml
COPY ms-ca-solicitudes/pom.xml ms-ca-solicitudes/pom.xml
COPY ms-ca-agendamiento/pom.xml ms-ca-agendamiento/pom.xml
COPY ms-ca-penalidades/pom.xml ms-ca-penalidades/pom.xml
COPY ms-ca-mensajes/pom.xml ms-ca-mensajes/pom.xml
COPY ms-ca-agendamiento ms-ca-agendamiento
RUN mvn -pl ms-ca-agendamiento -am clean package -DskipTests

FROM eclipse-temurin:17-jre-alpine
WORKDIR /app
COPY --from=build /workspace/ms-ca-agendamiento/target/*.jar app.jar
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
