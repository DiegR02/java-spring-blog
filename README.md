# Spring Blog App

A blog web application built with **Java** and **Spring Boot**, featuring a server-rendered HTML front-end. Developed as a portfolio project to demonstrate full-stack Java web development skills.

---

## Table of Contents

- [Overview](#overview)
- [Tech Stack](#tech-stack)
- [Features](#features)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Running the Application](#running-the-application)
- [Usage](#usage)
- [Project Status](#project-status)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

Spring Blog App is a lightweight blogging platform built on the Spring framework. It demonstrates core Spring concepts such as MVC architecture, dependency injection, and data persistence, wrapped in a clean HTML interface.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Java |
| Framework | Spring / Spring Boot |
| View Layer | HTML (Thymeleaf or JSP) |
| Build Tool | Maven / Gradle |
| Project Type | Web Application |

> **Note:** Update the table above to reflect the exact versions and tools confirmed in the source code.

---

## Features

- Create, read, update and delete blog posts
- Server-rendered HTML pages via Spring MVC
- Clean separation of concerns following MVC patterns
- Suitable as a portfolio demonstration of Java web development

---

## Getting Started

### Prerequisites

- Java 17+ (or the version targeted by this project)
- Maven 3.8+ or Gradle 7+
- A running database instance if persistence is configured (e.g., H2, MySQL, PostgreSQL)

### Installation

```bash
# Clone the repository
git clone https://github.com/DiegR02/java-spring-blog.git
cd java-spring-blog
```

> Review `src/main/resources/application.properties` (or `application.yml`) and update any database or environment settings before running.

### Running the Application

```bash
# With Maven
./mvnw spring-boot:run

# With Gradle
./gradlew bootRun
```

The application will start on `http://localhost:8080` by default.

---

## Usage

1. Open your browser and navigate to `http://localhost:8080`.
2. Browse existing blog posts on the home page.
3. Use the provided UI to create or manage posts.

> Add concrete screenshots or endpoint documentation here once the project entrypoint has been validated.

---

## Project Status

| Field | Value |
|---|---|
| Category | Portfolio Project |
| Priority | Medium |
| Portfolio Status | Presentable |
| Quality Signals | Has license |
| Pending Actions | Review test coverage |

---

## Contributing

This project is primarily a personal portfolio piece. Feedback and suggestions are welcome via [GitHub Issues](https://github.com/DiegR02/java-spring-blog/issues).

---

## License

Distributed under the terms of the license included in this repository. See [`LICENSE`](LICENSE) for details.
