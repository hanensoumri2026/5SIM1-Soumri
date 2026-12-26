# =============================================================================
#  Dockerfile – application Spring Boot
#  Le JAR est produit par Jenkins (mvn package) puis copié dans une image JRE
#  légère. Si vous voulez compiler DANS Docker, utilisez Dockerfile.multistage.
# =============================================================================
FROM eclipse-temurin:17-jre-alpine

LABEL maintainer="${STUDENT_FIRSTNAME} ${STUDENT_LASTNAME} – ${STUDENT_CLASS}" \
      project="Projet DevOps Spring Boot"

RUN addgroup -S spring && adduser -S spring -G spring
USER spring:spring

WORKDIR /app
ARG JAR_FILE=target/*.jar
COPY ${JAR_FILE} app.jar

ENV SERVER_PORT=8089 \
    JAVA_OPTS="-Xms256m -Xmx512m"

EXPOSE 8089
HEALTHCHECK --interval=30s --timeout=5s --start-period=60s --retries=3 \
  CMD wget -qO- http://localhost:${SERVER_PORT}/actuator/health | grep -q UP || exit 1

ENTRYPOINT ["sh", "-c", "java $JAVA_OPTS -jar /app/app.jar"]
