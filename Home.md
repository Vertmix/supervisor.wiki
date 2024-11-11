# Supervisor Wiki

Welcome to the Supervisor Wiki! This guide will help you understand the different design principles and modules available in the Supervisor project, providing insights for enterprise-level plugin development for Bukkit, Bungee, Velocity, and beyond.

## Design Guide

### Model-View-Controller Pattern

- **Model**: Represents data objects, where data is stored and maintained. It defines the entities used within the plugin.
- **View**: Contains commands and menus that users interact with. These are the user-facing components.
- **Controller**: Acts as a barrier between the view and service layers, managing interactions and the flow of data between them.
- **Services**: Handles business logic, acts as listeners, and provides an intermediary barrier between controllers and repositories.
- **Repository**: Stores data and implements custom queries. It is responsible for all interactions with data storage systems.

This pattern allows for better modularization, easy testing, and separation of concerns, making development more organized and manageable.

## Modules

Below is the list of modules included in the Supervisor project. Only include the ones relevant to your development requirements. Each module serves a specific purpose, from item handling to configuration management and repository integration.

| Module                          | Group ID                   | Artifact ID                 | Stable Version | Dev Version       |
|---------------------------------|----------------------------|-----------------------------|----------------|-------------------|
| [Supervisor Bukkit Item](https://github.com/vertmix/supervisor/supervisor-bukkit-item) | com.vertmix.supervisor     | bukkit-item                 | 2.0.0          | 2.0.1-SNAPSHOT    |
| [Supervisor Bukkit Menu](https://github.com/vertmix/supervisor/supervisor-bukkit-menu) | com.vertmix.supervisor     | bukkit-menu                 | 2.0.0          | 2.0.1-SNAPSHOT    |
| [Supervisor Bukkit](https://github.com/vertmix/supervisor/supervisor-bukkit) | com.vertmix.supervisor     | bukkit                      | 2.0.0          | 2.0.1-SNAPSHOT    |
| [Supervisor Bungee](https://github.com/vertmix/supervisor/supervisor-bungee) | com.vertmix.supervisor     | bungee                      | 2.0.0          | 2.0.1-SNAPSHOT    |
| [Supervisor Configuration JSON](https://github.com/vertmix/supervisor/supervisor-configuration-json) | com.vertmix.supervisor     | configuration-json          | 2.0.0          | 2.0.1-SNAPSHOT    |
| [Supervisor Configuration TOML](https://github.com/vertmix/supervisor/supervisor-configuration-toml) | com.vertmix.supervisor     | configuration-toml          | 2.0.0          | 2.0.1-SNAPSHOT    |
| [Supervisor Configuration YAML](https://github.com/vertmix/supervisor/supervisor-configuration-yml) | com.vertmix.supervisor     | configuration-yml           | 2.0.0          | 2.0.1-SNAPSHOT    |
| [Supervisor Configuration](https://github.com/vertmix/supervisor/supervisor-configuration) | com.vertmix.supervisor     | configuration               | 2.0.0          | 2.0.1-SNAPSHOT    |
| [Supervisor Core](https://github.com/vertmix/supervisor/supervisor-core) | com.vertmix.supervisor     | core                        | 2.0.0          | 2.0.1-SNAPSHOT    |
| [Supervisor Loader](https://github.com/vertmix/supervisor/supervisor-loader) | com.vertmix.supervisor     | loader                      | 2.0.0          | 2.0.1-SNAPSHOT    |
| [Supervisor Reflection](https://github.com/vertmix/supervisor/supervisor-reflection) | com.vertmix.supervisor     | reflection                  | 2.0.0          | 2.0.1-SNAPSHOT    |
| [Supervisor Repository](https://github.com/vertmix/supervisor/supervisor-repository) | com.vertmix.supervisor     | repository                  | 2.0.0          | 2.0.1-SNAPSHOT    |
| [Supervisor Repository Bukkit](https://github.com/vertmix/supervisor/supervisor-repository-bukkit) | com.vertmix.supervisor     | repository-bukkit           | 2.0.0          | 2.0.1-SNAPSHOT    |
| [Supervisor Repository Bukkit Mongo](https://github.com/vertmix/supervisor/supervisor-repository-bukkit-mongo) | com.vertmix.supervisor     | repository-bukkit-mongo     | 2.0.0          | 2.0.1-SNAPSHOT    |
| [Supervisor Repository JSON](https://github.com/vertmix/supervisor/supervisor-repository-json) | com.vertmix.supervisor     | repository-json             | 2.0.0          | 2.0.1-SNAPSHOT    |
| [Supervisor Repository Mongo](https://github.com/vertmix/supervisor/supervisor-repository-mongo) | com.vertmix.supervisor     | repository-mongo            | 2.0.0          | 2.0.1-SNAPSHOT    |
| [Supervisor Velocity](https://github.com/vertmix/supervisor/supervisor-velocity) | com.vertmix.supervisor     | velocity                    | 2.0.0          | 2.0.1-SNAPSHOT    |

## Setup

To set up the Supervisor modules in your project, you can use Maven or Gradle, depending on your preference.

### Maven
Add the following dependencies to your `pom.xml` file:

```xml
<dependency>
  <groupId>com.vertmix.supervisor</groupId>
  <artifactId>bukkit</artifactId>
  <version>2.0.0</version>
</dependency>
```

### Gradle
Add the following dependency to your `build.gradle` file:

```gradle
implementation 'com.vertmix.supervisor:bukkit:2.0.0'
```

### Gradle (Kotlin DSL)
Add the following dependency to your `build.gradle.kts` file:

```kotlin
implementation("com.vertmix.supervisor:bukkit:2.0.0")
```

## Project Setup

Here's an example of how to structure a Spigot plugin using the described MVC pattern.

### Example Spigot Plugin Structure

```
myplugin/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/example/myplugin/
│   │   │       ├── MyPlugin.java        // Main plugin class (entry point)
│   │   │       ├── controller/
│   │   │       │   ├── ItemController.java
│   │   │       │   └── MenuController.java
│   │   │       ├── view/
│   │   │       │   ├── command/
│   │   │       │     ├── DummyCommand.java
│   │   │       │   ├── menu/
│   │   │       │     ├── DummyMenu.java
│   │   │       ├── model/
│   │   │       │   ├── CustomItem.java
│   │   │       ├── repository/
│   │   │       │   ├── ItemRepository.java
│   │   │       │   └── MenuRepository.java
│   │   │       └── service/
│   │   │           ├── ItemService.java
│   │   │           └── MenuService.java
│   └── resources/
│       └── plugin.yml                   // Plugin configuration file
```

- **MyPlugin.java**: Main entry point for the plugin. Initializes services and controllers.
- **controller/**: Handles commands and menu interactions.
- **model/**: Contains the data objects.
- **view/**: Objects displayed to a user
- **repository/**: Stores the data and handles any data queries.
- **service/**: Contains business logic, connecting the controller and repository layers.

This structure maintains separation of concerns, allowing the plugin to be easily maintained and extended.

## Contributing

If you're interested in contributing to the Supervisor project, feel free to submit pull requests or raise issues on GitHub. We welcome suggestions and improvements from the community.

## License

The Supervisor project is licensed under the MIT License. See the [LICENSE](https://github.com/vertmix/supervisor/blob/main/LICENSE) file for more information.

## Contact

For further questions or suggestions, contact us at [support@vertmix.com](mailto:support@vertmix.com).

Thank you for being part of the Supervisor community!

