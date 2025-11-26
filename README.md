# Spring Boot Learning

A simple Spring Boot application for learning purposes.

## Project Structure

```
springboot-learning/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/
│   │   │       └── example/
│   │   │           └── springboot/
│   │   │               ├── Application.java
│   │   │               └── controller/
│   │   │                   └── HelloWorldController.java
│   │   └── resources/
│   │       └── application.properties
│   └── test/
├── pom.xml
└── README.md
```

## Getting Started

### Prerequisites

- Java 17 or higher
- Maven 3.6 or higher

### Running the Application

1. Build the project:
```bash
mvn clean install
```

2. Run the application:
```bash
mvn spring-boot:run
```

Or run directly with Java:
```bash
java -jar target/springboot-learning-1.0.0.jar
```

### Testing the Endpoint

Once the application is running, you can test the Hello World endpoint:

```bash
curl http://localhost:8080/
```

Expected response: `Hello World`

## Endpoints

- `GET /` - Returns "Hello World"

## Configuration

The application runs on port 8080 by default. You can change this in `src/main/resources/application.properties`.
