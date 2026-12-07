# Spring Boot on Heroku

![Java](https://img.shields.io/badge/Java-8-orange)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-2.7.1-6DB33F)
![Maven](https://img.shields.io/badge/Build-Maven-C71A36)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

A minimal Spring Boot 2.7.1 web starter built to test zero-configuration deployment of a Java/Maven service to Heroku. Instead of adding a custom `Procfile` or `system.properties`, it relies on Heroku's default Java buildpack conventions by pinning the compiler target to Java 8 in `pom.xml`.

> Archived 2022 experiment — Spring Boot starter deployed to Heroku. The Heroku deployment is no longer live (Heroku ended its free tier in November 2022).

## Overview

This repository was created in June 2022 as a small proof-of-concept for packaging a Spring Boot web application with Maven and deploying it to Heroku via Git push.

- The application boots an embedded Apache Tomcat server and exposes a single root endpoint (`/`) returning `"Hello World!"` to verify end-to-end build, startup, and HTTP routing.
- The commit history captures the Heroku compatibility adjustments: generated initially with Java 18 from Spring Initializr, stepped down to Java 17, and finally pinned to Java 1.8 (`<java.version>1.8</java.version>` and `maven-compiler-plugin`) so Heroku's default OpenJDK 8 buildpack could compile and launch the fat JAR without extra configuration files.

## Features

- **Single-class Spring Boot web service**: `SpringboottoherokuApplication` serves as both the `@SpringBootApplication` entry point and the MVC `@Controller`.
- **Root HTTP endpoint**: maps `/` with `@RequestMapping("/")` and returns plain-text `"Hello World!"` via `@ResponseBody`.
- **Executable fat JAR packaging**: builds a self-contained JAR (`springboottoheroku-0.0.1-SNAPSHOT.jar`) with embedded Tomcat using `spring-boot-maven-plugin`.
- **Zero-config Heroku buildpack alignment**: targets Java `1.8` in `pom.xml` so Heroku's default Java buildpack detects Maven, compiles the JAR, and infers the `web` dyno command without a `Procfile` or `system.properties`.
- **Context smoke test**: includes a JUnit 5 `@SpringBootTest` verifying that the Spring application context loads cleanly.

## Architecture

### Application request flow

The app intentionally has no service or persistence layer—requests go directly from the embedded Tomcat servlet container into the controller method on the main class.

```mermaid
flowchart LR
    CLIENT["HTTP Client"] -->|"GET /"| TOMCAT["Embedded Tomcat<br/>(Spring Web MVC)"]
    TOMCAT --> CTRL["SpringboottoherokuApplication<br/>(@Controller)"]
    CTRL -->|"home()"| RESP["@ResponseBody<br/>Plain text: Hello World!"]
    RESP -->|"200 OK"| CLIENT
```

### Heroku deployment path

Because neither `Procfile` nor `system.properties` is present in the repository, deployment relied entirely on Heroku's default `heroku/java` buildpack conventions:

```mermaid
flowchart LR
    PUSH["git push heroku main"] --> BP["Heroku Java Buildpack<br/>(detects pom.xml)"]
    BP --> JDK["Default OpenJDK 8<br/>(no system.properties)"]
    JDK --> MVN["Maven build<br/>(spring-boot-maven-plugin)"]
    MVN --> JAR["Executable fat JAR<br/>(target/springboottoheroku-0.0.1-SNAPSHOT.jar)"]
    JAR --> DYNO["Heroku Web Dyno<br/>(auto-generated web process, no Procfile)<br/>binds -Dserver.port=$PORT"]
```

| Component | Role |
|---|---|
| `SpringboottoherokuApplication` | `@SpringBootApplication` entry point and `@Controller` handling `/` |
| `pom.xml` | Declares Spring Boot `2.7.1`, Java `1.8` compiler settings, `spring-boot-starter-web`, Lombok `1.18.24` (`provided`), and `spring-boot-maven-plugin` |
| `application.properties` | Empty (uses Spring Boot defaults; port `8080` locally or overridden via `-Dserver.port=$PORT`) |
| `SpringboottoherokuApplicationTests` | `@SpringBootTest` smoke test validating context startup |

## Tech stack

| Layer | Technology |
|---|---|
| Language | Java 8 (`1.8` source and target) |
| Web framework | Spring Boot 2.7.1 (`spring-boot-starter-web`, embedded Apache Tomcat) |
| Build & packaging | Apache Maven (`pom.xml`, `maven-compiler-plugin`, `spring-boot-maven-plugin`) |
| Compile-time utilities | Project Lombok 1.18.24 (`provided` scope in `pom.xml`) |
| Testing | JUnit 5 (`spring-boot-starter-test`) |
| Deployment target (archived) | Heroku (`heroku/java` buildpack, web dyno) |

## Getting started

### Prerequisites

- **JDK 8+** (the project compiles with `1.8` source/target)
- **Apache Maven 3.x** installed locally

> Note: `mvnw` and `mvnw.cmd` are committed in the repo root, but `.mvn/wrapper/` metadata was not included in the original upload. Use a local `mvn` installation directly, or run `mvn wrapper:wrapper` once to restore the Maven wrapper.

### Run locally

```bash
git clone https://github.com/benedetto597/SpringBoot_Heroku.git
cd SpringBoot_Heroku

# Run directly with Maven
mvn spring-boot:run

# Or restore the Maven wrapper once, then run with the wrapper
mvn wrapper:wrapper
./mvnw spring-boot:run      # Windows (CMD/PowerShell): .\mvnw.cmd spring-boot:run
```

Once started, verify the endpoint:

```bash
curl http://localhost:8080/
# Hello World!
```

### Build and run the fat JAR

To run the packaged artifact the same way a Heroku web dyno launched it:

```bash
mvn clean package
java -Dserver.port=8080 -jar target/springboottoheroku-0.0.1-SNAPSHOT.jar
```

## Testing

```bash
mvn test        # or ./mvnw test (Windows: .\mvnw.cmd test) after restoring the wrapper
```

Runs `SpringboottoherokuApplicationTests#contextLoads()`, a `@SpringBootTest` smoke test confirming that the Spring context initializes cleanly.

## Project structure

```text
SpringBoot_Heroku/
├── pom.xml                                            Maven config (Spring Boot 2.7.1, Java 1.8, Lombok)
├── mvnw / mvnw.cmd                                    Maven wrapper scripts (requires .mvn/ wrapper metadata)
├── HELP.md                                            Spring Initializr reference links
├── LICENSE                                            MIT license
└── src/
    ├── main/
    │   ├── java/io/benedetto/springboottoheroku/
    │   │   └── SpringboottoherokuApplication.java     Entry point and "/" @Controller endpoint
    │   └── resources/
    │       └── application.properties                 Default (empty) Spring Boot properties
    └── test/
        └── java/io/benedetto/springboottoheroku/
            └── SpringboottoherokuApplicationTests.java Spring Boot context-load smoke test
```

## Roadmap

If reviving this starter for modern deployment:

- Upgrade from Spring Boot 2.7.1 / Java 8 to Spring Boot 3.x on Java 17 or 21 LTS.
- Add a `Dockerfile` or explicit buildpack configuration to deploy on a current container PaaS (e.g., Cloud Run, Fly.io, or Render) now that Heroku's free tier is discontinued.
- Commit `.mvn/wrapper/`, add a `@WebMvcTest` asserting the `GET /` response body, and wire up a GitHub Actions workflow to run `mvn test`.

## License

[MIT](LICENSE) © 2022 Edgar Benedetto
