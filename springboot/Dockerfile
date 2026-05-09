# 【正确】JDK21 + Maven3.8 镜像
FROM maven:3.8-eclipse-temurin-21 AS builder
WORKDIR /app

COPY pom.xml .
RUN mvn dependency:go-offline -Dmaven.test.skip=true

COPY src ./src
RUN mvn clean package -DskipTests

# 运行环境 JDK21
FROM eclipse-temurin:21-jre
WORKDIR /app
COPY --from=builder /app/target/*.jar app.jar

ENTRYPOINT ["java", "-jar", "app.jar"]
