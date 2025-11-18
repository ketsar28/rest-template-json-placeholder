# 🚀 REST Template JSON Placeholder

![Java](https://img.shields.io/badge/Java-11-orange.svg)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-2.7.16-brightgreen.svg)
![MySQL](https://img.shields.io/badge/MySQL-8.0-blue.svg)
![Maven](https://img.shields.io/badge/Maven-3.6+-red.svg)
![License](https://img.shields.io/badge/License-MIT-yellow.svg)

A professional Spring Boot REST API application that integrates with JSONPlaceholder API and manages blog posts data with local MySQL database synchronization. This project demonstrates modern enterprise-level practices including external API consumption, data persistence, and RESTful web services development.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Technologies](#technologies)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Configuration](#configuration)
- [API Endpoints](#api-endpoints)
- [Project Structure](#project-structure)
- [Running the Application](#running-the-application)
- [Testing](#testing)
- [Connect With Me](#connect-with-me)
- [Copyright](#copyright)

---

## 🎯 Overview

REST Template JSON Placeholder is a Spring Boot application that serves as a bridge between the JSONPlaceholder mock API and a local MySQL database. The application provides a complete REST API for managing blog posts, including fetching data from external sources, storing locally, and providing unified access to both data sources.

### Key Capabilities:
- ✅ Consume external REST APIs using RestTemplate
- ✅ CRUD operations with MySQL database
- ✅ Data synchronization between external API and local storage
- ✅ Clean architecture with MVC pattern
- ✅ RESTful API endpoints
- ✅ JPA/Hibernate ORM integration

---

## ✨ Features

### 🔗 External API Integration
- Fetch all posts from JSONPlaceholder API
- Retrieve specific post by ID
- Get comments for specific posts
- Real-time data consumption

### 💾 Database Management
- Persistent storage with MySQL
- Automated schema generation
- CRUD operations on local posts data
- Data synchronization capabilities

### 🌐 REST API Endpoints
- Comprehensive REST endpoints for posts management
- Combined data retrieval from multiple sources
- JSON response formatting
- Error handling and validation

### 🏗️ Clean Architecture
- Separation of concerns (Controller, Service, Repository)
- Dependency injection with Spring
- Entity mapping with JPA
- DTO pattern for responses

---

## 🛠️ Technologies

### Core Framework
- **Java 11** - Programming language
- **Spring Boot 2.7.16** - Application framework
- **Maven** - Dependency management and build tool

### Spring Boot Modules
- **Spring Web** - REST API development
- **Spring Data JPA** - Data persistence layer
- **Spring Boot DevTools** - Development utilities

### Database
- **MySQL** - Relational database
- **Hibernate** - ORM framework

### Additional Libraries
- **Lombok** - Code generation (getters, setters, constructors)
- **MySQL Connector Java** - JDBC driver
- **JUnit Jupiter** - Testing framework

### External Services
- **JSONPlaceholder API** - Mock REST API for testing

---

## 📦 Prerequisites

Before running this application, ensure you have the following installed:

- ☕ Java JDK 11 or higher
- 🗄️ MySQL 8.0 or higher
- 📦 Maven 3.6+ (or use included Maven wrapper)
- 🔧 Git (for cloning the repository)
- 💻 IDE (IntelliJ IDEA, Eclipse, or VS Code recommended)

---

## 🚀 Installation

### 1. Clone the Repository

```bash
git clone https://github.com/ketsar28/rest-template-json-placeholder.git
cd rest-template-json-placeholder
```

### 2. Create MySQL Database

```sql
CREATE DATABASE enigmacamp;
```

### 3. Configure Database Connection

Update the `src/main/resources/application.properties` file with your MySQL credentials:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/enigmacamp
spring.datasource.username=your_username
spring.datasource.password=your_password
```

### 4. Build the Project

Using Maven wrapper (recommended):

```bash
./mvnw clean install
```

Or using installed Maven:

```bash
mvn clean install
```

---

## ⚙️ Configuration

### Application Properties

The application can be configured through `application.properties`:

```properties
# MySQL Configuration
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
spring.datasource.url=jdbc:mysql://localhost:3306/enigmacamp
spring.datasource.username=root
spring.datasource.password=yourpassword

# Hibernate Configuration
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true

# External API Configuration
external.api.url=https://jsonplaceholder.typicode.com
```

### Database Schema

The application automatically creates the following table structure:

```sql
m_post (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    title VARCHAR(255),
    body TEXT,
    user_id INTEGER
)
```

---

## 🔌 API Endpoints

### Base URL: `http://localhost:8080/api/posts`

| Method | Endpoint | Description | Response |
|--------|----------|-------------|----------|
| **GET** | `/api/posts` | Retrieve all posts from JSONPlaceholder API | List of posts |
| **GET** | `/api/posts/{id}` | Get a specific post by ID | Single post |
| **GET** | `/api/posts/comment{postId}` | Fetch comments for a specific post | List of comments |
| **POST** | `/api/posts` | Create a new post (saves to local database) | Created post |
| **GET** | `/api/posts/getAllData` | Get combined data from API and local database | Combined response |

### Example Requests

#### Get All Posts
```bash
curl -X GET http://localhost:8080/api/posts
```

#### Get Post by ID
```bash
curl -X GET http://localhost:8080/api/posts/1
```

#### Create New Post
```bash
curl -X POST http://localhost:8080/api/posts \
  -H "Content-Type: application/json" \
  -d '{
    "title": "My New Post",
    "body": "This is the content of my post",
    "userId": 1
  }'
```

#### Get All Data (Combined)
```bash
curl -X GET http://localhost:8080/api/posts/getAllData
```

---

## 📁 Project Structure

```
rest-template-json-placeholder/
├── src/
│   ├── main/
│   │   ├── java/com/enigma/resttemplate/
│   │   │   ├── RestTemplateApplication.java      # Main application class
│   │   │   ├── controller/
│   │   │   │   └── PostsController.java          # REST controller
│   │   │   ├── service/
│   │   │   │   └── PostsService.java             # Business logic layer
│   │   │   ├── repository/
│   │   │   │   └── PostsRepository.java          # Data access layer
│   │   │   ├── entity/
│   │   │   │   └── Posts.java                    # JPA entity
│   │   │   └── model/response/
│   │   │       ├── PostsResponse.java            # Response DTO
│   │   │       └── GetAllDataPostsResponse.java  # Combined response DTO
│   │   └── resources/
│   │       └── application.properties            # Configuration file
│   └── test/
│       └── java/com/enigma/resttemplate/
│           └── RestTemplateApplicationTests.java # Unit tests
├── pom.xml                                       # Maven dependencies
├── mvnw                                          # Maven wrapper (Unix)
├── mvnw.cmd                                      # Maven wrapper (Windows)
└── README.md                                     # Project documentation
```

---

## ▶️ Running the Application

### Option 1: Using Maven Wrapper

```bash
./mvnw spring-boot:run
```

### Option 2: Using Maven

```bash
mvn spring-boot:run
```

### Option 3: Using JAR File

```bash
# Build JAR
./mvnw clean package

# Run JAR
java -jar target/rest-template-0.0.1-SNAPSHOT.jar
```

### Option 4: Using IDE

1. Import project as Maven project
2. Wait for dependencies to download
3. Run `RestTemplateApplication.java` as Java Application

The application will start on **http://localhost:8080**

---

## 🧪 Testing

Run the test suite:

```bash
./mvnw test
```

Or:

```bash
mvn test
```

---

## 🌟 Connect With Me

I'm always open to interesting conversations and collaboration opportunities!

<div align="center">

[![GitHub](https://img.shields.io/badge/GitHub-ketsar28-181717?style=for-the-badge&logo=github)](https://github.com/ketsar28/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Ketsar_Ali-0077B5?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/ketsarali/)
[![Instagram](https://img.shields.io/badge/Instagram-ketsar.aaw-E4405F?style=for-the-badge&logo=instagram)](https://www.instagram.com/ketsar.aaw/)
[![HuggingFace](https://img.shields.io/badge/HuggingFace-ketsar-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)](https://huggingface.co/ketsar)
[![Streamlit](https://img.shields.io/badge/Streamlit-ketsar28-FF4B4B?style=for-the-badge&logo=streamlit)](https://share.streamlit.io/user/ketsar28)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-Contact_Me-25D366?style=for-the-badge&logo=whatsapp)](https://api.whatsapp.com/send/?phone=6285155343380&text=Hi%20Ketsar!)

</div>

### 💬 Let's Connect!

Feel free to reach out for:
- 🤝 Collaboration opportunities
- 💡 Project ideas and discussions
- 🐛 Bug reports or feature requests
- 📚 Knowledge sharing and learning
- ☕ Just a friendly chat!

---

## 📄 Copyright

**© 2025 Ketsar Ali. All Rights Reserved.**

This project and its contents are the intellectual property of Ketsar Ali.

### License Information

This project is licensed under the MIT License. You are free to:
- ✅ Use the code for personal and commercial projects
- ✅ Modify and distribute the code
- ✅ Use it for educational purposes

**Conditions:**
- 📌 Attribution must be given to the original author (Ketsar Ali)
- 📌 The copyright notice must be included in all copies
- 📌 The software is provided "as is" without warranty

---

<div align="center">

**Made with ❤️ by [Ketsar Ali](https://github.com/ketsar28/)**

⭐ If you find this project useful, please consider giving it a star!

![Visitor Count](https://visitor-badge.laobi.icu/badge?page_id=ketsar28.rest-template-json-placeholder)

</div>
