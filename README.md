# docker-springboot-app

## Steps to Create DockerFile for Springboot App:
#### Key Information & Parameters in a Dockerfile for Spring Boot
#### 1. Base Image
    - Choose a base image depending on how you want to package your app:
      JDK-based (for running directly from source JAR):
        FROM openjdk:17-jdk-slim
      JRE-based (lighter if you only need to run the JAR):
        FROM eclipse-temurin:17-jre
#### 2. Working Directory
    - Define where inside the container your app will live:
        WORKDIR /app
#### 3. Copy Application JAR or Files
    - Copy the built Spring Boot JAR file into the container:
          COPY target/myapp-0.0.1-SNAPSHOT.jar app.jar
#### 4. Expose Ports
    - Spring Boot apps usually run on port 8080 by default:
      EXPOSE 8080
#### 5. Environment Variables (optional)
    - For runtime configuration, you can pass environment variables like SPRING_PROFILES_ACTIVE, database URLs, etc.:
        ENV SPRING_PROFILES_ACTIVE=prod
#### 6. Entrypoint / Command
    - Define how the application is started:
        ENTRYPOINT ["java", "-jar", "app.jar"]

- Optionally, you can pass JVM arguments (e.g., memory settings):
    ENTRYPOINT ["java", "-Xms512m", "-Xmx1024m", "-jar", "app.jar"]
_______________________________________________________________________________________________________

### Minimal Example Dockerfile

#### 1. Use base image with JDK
    FROM eclipse-temurin:17-jre
#### 2. Set working directory
    WORKDIR /app
#### 3. Copy built JAR file
    COPY target/myapp-0.0.1-SNAPSHOT.jar app.jar
#### 4. Expose Spring Boot port
    EXPOSE 8080
#### 5. Run Spring Boot application
    ENTRYPOINT ["java", "-jar", "app.jar"]
______________________________________________________________________________________________________

#### Optional Enhancements
•	Multi-stage build (if you don’t want to ship Maven/Gradle + sources, only the final JAR):

#### Stage 1: Build the application
    FROM maven:3.9.3-eclipse-temurin-17 AS build
    WORKDIR /workspace
    COPY . .
    RUN mvn clean package -DskipTests
  
#### Stage 2: Run the application
    FROM eclipse-temurin:17-jre
    WORKDIR /app
    COPY --from=build /workspace/target/myapp-0.0.1-SNAPSHOT.jar app.jar
    EXPOSE 8080
    ENTRYPOINT ["java", "-jar", "app.jar"]
_________________________________________________________________________________________________________

✅ So, the required parameters in a Spring Boot Dockerfile are:

    • FROM (base image)
    • WORKDIR (container working directory)
    • COPY (your JAR file)
    • EXPOSE (port, usually 8080)
    • ENTRYPOINT (how to run the JAR)

###### Optional: ENV for configuration, multi-stage build for optimization, JVM options
 
## Multi-stage Docker build – build, package, and run a Spring Boot app within the same Dockerfile.

🔹 Why Multi-Stage?
    
    • Stage 1: Use a heavy image (like Maven or Gradle with JDK) to build the Spring Boot JAR.
    • Stage 2: Use a lightweight JRE image to run only the JAR.
    • This keeps your final image small, without bundling Maven/Gradle.
_____________________________________________________________________________________________________________

### 🔹 Example: Maven Project (Spring Boot)
#### Stage 1: Build the JAR
    FROM maven:3.9.3-eclipse-temurin-17 AS build
    WORKDIR /workspace
  ##### Copy pom.xml and source code
    COPY pom.xml .
    COPY src ./src
  ##### Build Spring Boot JAR (skipping tests for faster build)
    RUN mvn clean package -DskipTests

#### Stage 2: Run the JAR
    FROM eclipse-temurin:17-jre
    WORKDIR /app
  ##### Copy JAR from build stage
    COPY --from=build /workspace/target/*.jar app.jar
  ##### Expose Spring Boot default port
    EXPOSE 8080
  ##### Run Spring Boot application
    ENTRYPOINT ["java", "-jar", "app.jar"]
______________________________________________________________________________________________________________

### 🔹 Example: Gradle Project (Spring Boot)
#### Stage 1: Build
    FROM gradle:8.2.1-jdk17 AS build
    WORKDIR /workspace
    COPY build.gradle settings.gradle ./
    COPY src ./src
  ###### Build Spring Boot JAR
    RUN gradle bootJar --no-daemon

#### Stage 2: Run
    FROM eclipse-temurin:17-jre
    WORKDIR /app
    COPY --from=build /workspace/build/libs/*.jar app.jar
    EXPOSE 8080
    ENTRYPOINT ["java", "-jar", "app.jar"]
________________________________________________________________________________________________________________

### 🔹 Benefits of Doing It in One Dockerfile
    • No need to install Maven/Gradle locally — Docker builds everything.
    • Ensures a clean, reproducible build each time.
    • Produces a lightweight runtime image.
