# 💳 MyBank – Secure Banking Web Application

MyBank is a modular, full-stack banking application built with **Spring Boot**, **Spring Security**, **Thymeleaf**, and **Docker**. It provides secure user authentication, credit simulation, and account management through a clean and extensible architecture.

---

## 📦 Project Structure

MyBank/
├── backend/                     # Spring Boot + Spring Security
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/mybank/
│   │   │   │   ├── controller/     # REST endpoints (e.g. /api/auth, /api/credit)
│   │   │   │   ├── service/        # Business logic and orchestration
│   │   │   │   ├── repository/     # JPA interfaces for DB access
│   │   │   │   ├── model/          # Entity classes mapped to database tables
│   │   │   │   ├── dto/            # Data Transfer Objects for clean API contracts
│   │   │   │   ├── config/         # Spring Security, Swagger, CORS configuration
│   │   │   │   ├── utility/        # Helper classes: mappers, validators, formatters
│   │   │   │   └── exception/      # Custom exceptions and global error handling
│   │   └── resources/
│   │       ├── application.properties  # App configuration (DB, ports, security)
│   ├── Dockerfile                # Containerization for backend
│   └── pom.xml                   # Maven build configuration
│
├── frontend/                    # Thymeleaf (integrated) or React/Vue (separate)
│   ├── templates/               # Thymeleaf HTML views (e.g. login.html, dashboard.html)
│   ├── static/                  # CSS, JavaScript, images
│   ├── src/                     # For React/Vue: components, pages, services
│   ├── Dockerfile               # Containerization for frontend
│   └── package.json             # Frontend dependencies and scripts
│
├── docker-compose.yml           # Multi-container orchestration (backend + frontend)
└── README.md                    # Project documentation and setup instructions


---

## 🔐 Features

- ✅ **User authentication** with Spring Security
- 🔒 **Role-based access control** (`USER`, `ADMIN`)
- 💰 **Credit simulation** and application form
- 📊 **Account dashboard** with balance and transactions
- 🧾 **Secure form handling** with CSRF protection
- 🐳 **Dockerized deployment** for easy setup

---