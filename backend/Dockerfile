# Compila con el wrapper de Maven y corre sobre una imagen chica de Java 21.
FROM eclipse-temurin:21-jdk AS build
WORKDIR /app
COPY .mvn/ .mvn/
COPY mvnw pom.xml ./
RUN chmod +x mvnw && ./mvnw -B dependency:go-offline
COPY src/ src/
RUN ./mvnw -B -DskipTests package

FROM eclipse-temurin:21-jre
WORKDIR /app
COPY --from=build /app/target/*.jar app.jar
# El emulador avanza el reloj solo, asi que el servicio no puede dormirse.
ENV PUERTO=8080
EXPOSE 8080
ENTRYPOINT ["sh","-c","java -Dserver.port=${PUERTO} -jar app.jar"]
