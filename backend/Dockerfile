FROM maven:3.9-eclipse-temurin-25 AS build

WORKDIR /src

COPY .mvn .mvn
COPY pom.xml ./

RUN printf '%s\n' \
    '<settings>' \
    '  <mirrors>' \
    '    <mirror>' \
    '      <id>google-central</id>' \
    '      <name>Google Maven Central</name>' \
    '      <url>https://maven-central.storage-download.googleapis.com/maven2/</url>' \
    '      <mirrorOf>central</mirrorOf>' \
    '    </mirror>' \
    '  </mirrors>' \
    '</settings>' > /src/settings.xml

RUN mvn -s /src/settings.xml -B dependency:go-offline

COPY src src

RUN mvn -s /src/settings.xml -B package -DskipTests

FROM eclipse-temurin:25-jre
WORKDIR /app
COPY --from=build /src/target/insurecare-backend-*.jar app.jar
EXPOSE 8080
# Leaves room for the JVM's own memory on small hosts (Render's free plan has 512 MB).
ENTRYPOINT ["java", "-XX:MaxRAMPercentage=70", "-XX:+UseSerialGC", "-Xss512k", "-jar", "app.jar"]
