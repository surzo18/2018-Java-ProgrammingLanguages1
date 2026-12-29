# Java coursework and JavaFX Pong

**Coursework archive · 2018** · Java programming labs, file handling and a semester project. The original course description and reading list are in the [Czech syllabus](SYLLABUS.md).

## Inside the JavaFX project

The project separates the application entry point, shared state and three screens. Follow the source in this order.

```mermaid
flowchart LR
    Welcome[Welcome screen] --> Court[Game court] --> End[End screen]
```

| Part | Source |
|---|---|
| Application startup | [PongApplication.java](PONG-semestral/src/main/java/min/pong/PongApplication.java) |
| Shared context | [PongContext.java](PONG-semestral/src/main/java/min/pong/PongContext.java) |
| Screens | [Welcome](PONG-semestral/src/main/java/min/pong/scene/WelcomeScene.java) · [Court](PONG-semestral/src/main/java/min/pong/scene/CourtScene.java) · [End](PONG-semestral/src/main/java/min/pong/scene/EndGameScene.java) |

Import [PONG-semestral/pom.xml](PONG-semestral/pom.xml) as a Maven project in a Java IDE. The original compiler target is Java 8. Use a Java environment that includes JavaFX and start the application from the entry point above.

## Other exercises

[Java labs](PJ2%202018%20labs/) · [Working with files](Work%20with%20FILES/)

These are historical course files. Some examples depend on the original IDE and runtime setup.
