<div align="center">

# 🎓 EduGuru: E-learning Platform

### Courses, quizzes and learners in one full-stack platform.

A full-stack e-learning system with a **Spring Boot** REST backend, **MySQL**, and two **Angular** frontends: an admin portal for managing courses and quizzes, and a learner portal for browsing, studying and taking quizzes.

![Java](https://img.shields.io/badge/Java-Spring%20Boot-6DB33F?logo=springboot&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-frontends-DD0031?logo=angular&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-database-4479A1?logo=mysql&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)

</div>

---

## 🧭 Architecture

```
angular-frontend-4200-admin  ──┐
                               ├──► springboot-backend (REST) ──► MySQL (eduguru)
angular-frontend-4201-user   ──┘
```

## ✨ Features

- **Courses:** create, view, update, list and search
- **Quizzes and questions:** build quizzes and add questions to courses
- **Users:** registration and login
- **Two portals:** admin on port 4200 and learners on port 4201

## 🚀 Run it

```bash
# 1. Database
mysql -u root -p -e "CREATE DATABASE eduguru;"

# 2. Backend (set your DB credentials in src/main/resources/application.properties)
cd springboot-backend && ./mvnw spring-boot:run

# 3. Frontends
cd "angular-frontend-4200-admin" && npm install && ng serve --port 4200
cd "angular-frontend - 4201-user" && npm install && ng serve --port 4201
```

## 📁 Backend layout

`model/` (Course, Quiz, Question, User) · `repository/` (Spring Data JPA) · `controller/` (REST endpoints)