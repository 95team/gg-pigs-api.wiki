### Spring Boot Docker

> By https://spring.io/guides/topicals/spring-boot-docker/

**Base image**

```
FROM openjdk:8-jdk-alpine

# User privileges
RUN addgroup -S spring_group && adduser -S spring_user -G spring_group
USER spring_user:spring_group

ARG BUILD_FILE=build/libs/*.jar
COPY ${BUILD_FILE} /app.jar
ENTRYPOINT ["java","-jar","/app.jar"]
```

```
       "RootFS": {
            "Type": "layers",
            "Layers": [
                "sha256:6d626da635fcff8a8485691ff0156105a5fe75675870a779f0093a6aedce13f7",
                "sha256:e996d291de6279b17b2eb57adcbe3013f2a04b1eec6f701dd7c27d8b5f955fe7",
                "sha256:4a5a7c37ed83886f94598eb66ed4e566b5e182ce8052de3949cbc41649465b4e",
                "sha256:9e04301a9e725c67dbe22ba9b2799b2dacad836b17f4942f387c8328d3e13c05",
                "sha256:7bf47260223fd69304e321e11173954a59d7a68861fe4ce216a100cf258a9736"
            ]
        },
        "Metadata": {
            "LastTagTime": "2021-06-25T17:03:55.890006802Z"
        }
```

<br>

Better image (v1)

> _There are now 3 layers, with all the application resources in the later 2 layers. If the application dependencies don’t change, then the first layer (from BOOT-INF/lib) will not change, so the build will be faster, and so will the startup of the container at runtime as long as the base layers are already cached._

```
FROM openjdk:8-jdk-alpine

# User privileges
RUN addgroup -S spring_group && adduser -S spring_user -G spring_group
USER spring_user:spring_group

# Separation between dependencies and application resources
ARG DEPENDENCY=build/dependency

COPY ${DEPENDENCY}/META-INF /app/META-INF
COPY ${DEPENDENCY}/BOOT-INF/lib /app/lib
COPY ${DEPENDENCY}/BOOT-INF/classes /app
ENTRYPOINT ["java", "-cp", "app:app/lib/*", "com.gg_pigs.GGPigsApiApplication"]
```

```
...
        "RootFS": {
            "Type": "layers",
            "Layers": [
                "sha256:6d626da635fcff8a8485691ff0156105a5fe75675870a779f0093a6aedce13f7",
                "sha256:e996d291de6279b17b2eb57adcbe3013f2a04b1eec6f701dd7c27d8b5f955fe7",
                "sha256:4a5a7c37ed83886f94598eb66ed4e566b5e182ce8052de3949cbc41649465b4e",
                "sha256:9e04301a9e725c67dbe22ba9b2799b2dacad836b17f4942f387c8328d3e13c05",
                "sha256:554038050eba1da704e5280eef78294d12be44360863101e251259f4b3ec7fcb",
                "sha256:d6e74ff6a94cb7c3bc5a5a6bd4be7c75dcffd271a375ce23bbd9b31c122de524",
                "sha256:53ae38f7414abfa805f6ef7381c8d34565b002e027a3c2c1321fa22cb5ebd2bd"
            ]
        },
        "Metadata": {
            "LastTagTime": "2021-06-25T17:08:48.350974132Z"
        }
```
