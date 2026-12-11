#FROM eclipse-temurin:21
FROM public.ecr.aws/amazoncorretto/amazoncorretto:21-al2023-headless
WORKDIR /app
COPY target/*.jar /app/myapp.jar
EXPOSE 8080
VOLUME /app/data
ENTRYPOINT ["java", "-jar", "/app/myapp.jar"]