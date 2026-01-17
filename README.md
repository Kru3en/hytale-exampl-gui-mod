# Hytale Example GUI Plugin

An example project that demonstrates how to create and manage Custom UIs in Hytale!

> **⚠️ Warning: Early Access**    
> The game Hytale is in early access, and so is this project! Features may be
> incomplete, unstable, or change frequently. Please be patient and understanding as development
> continues.

## Introduction
This project contains a Gradle project that can be imported into IDEA and used
as the foundation for custom Hytale plugins. The template will add the Hytale
server to your classpath and create a run configuration that can be used to
run your plugin on the server.

## Features
- **Custom UI**: Demonstrates how to open and manage custom user interfaces.
- **Commands**: 
  - `/ui` - Opens the Custom GUI menu.
  - `/uiplugin` - Checks if the plugin is loaded correctly ("UiPlugin ok").

## Requirements
Please ensure all the requirements are met before getting started.

1. Download Hytale using the official launcher.
2. Have Intellij IDEA installed. Community edition is fine.
3. Download Java 21+ (Java 25 recommended for Hytale) and set it as the SDK in IDEA.

## Installation & Building
1. Clone this repository.
2. Open in IntelliJ IDEA.
3. Run `./gradlew build` to compile the plugin.
4. The output jar will be in `build/libs`.

## Configuring Template
### 1: Project Name
Set the name of the project in `settings.gradle`. This should be the name of
your plugin.

### 2: Gradle Properties
Review the properties defined in `gradle.properties`. You should change the 
`maven_group` to match your project.

### 3: Manifest
The manifest file (`src/main/resources/manifest.json`) provides important information about your plugin to Hytale.
Ensure `Main` points to `com.example.hytale.UiPlugin`.

## Connecting to Server
Once the server is running in IDEA you should be able to connect to 
`Local Server` using your standard Hytale client. If the server does not show
up automatically, add the IP as `127.0.0.1` manually.

### You MUST authenticate your test server!
In order to connect to the test server, you must authenticate it with Hytale using `auth login device` in the console.

## Verifying The Plugin
You can verify the plugin has loaded by running the `/uiplugin` command 
<img width="117" height="35" alt="image" src="https://github.com/user-attachments/assets/de083c24-ced4-4c2b-8858-bfcd85cab6c0" />

in game. It will print "UiPlugin ok". To see the GUI, run `/ui`.
<img width="952" height="668" alt="image" src="https://github.com/user-attachments/assets/c6997c0b-b6f9-413a-84e9-e8dd3c23a3e2" />

---
**Updated by Kru3en**
