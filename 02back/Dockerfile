# Build stage
FROM gradle:8.12-jdk17 AS build
WORKDIR /app
COPY . .
RUN chmod +x gradlew
RUN ./gradlew bootWar --no-daemon -x test

# Run stage
FROM eclipse-temurin:17-jre
WORKDIR /app
COPY --from=build /app/build/libs/*.war app.war

# DB 연결 환경변수 (docker run -e 와 동일 효과) - docker-compose.yml에서 실행
# ENV SPRING_DATASOURCE_URL="jdbc:mysql://host.docker.internal:3306/security?allowPublicKeyRetrieval=true&useSSL=false&serverTimezone=Asia/Seoul&characterEncoding=utf8"
# ENV SPRING_DATASOURCE_USERNAME="root"
# ENV SPRING_DATASOURCE_PASSWORD="1234"

EXPOSE 8080

ENTRYPOINT ["java","-jar","app.war"]