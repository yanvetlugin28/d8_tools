FROM maven:3.8.4-eclipse-temurin-11 AS builder
WORKDIR /app
COPY pom.xml .
RUN mvn -B dependency:go-offline
COPY src ./src
RUN mvn -B package -DskipTests


FROM eclipse-temurin:11-jre-focal
WORKDIR /app
COPY --from=builder /app/target/*.jar app.jar
COPY wait-for-it.sh .
RUN chmod +x wait-for-it.sh
CMD ./wait-for-it.sh postgres:5432 -- java -jar app.jar