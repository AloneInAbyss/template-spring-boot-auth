# a **TEMPLATE** for **SPRING BOOT AUTH**

---

This project is a **ready-to-use**, **production-ready** template for implementing **authentication and authorization** with *Spring Boot*, *MongoDB* and *Redis*.

If you want a simple setup for:
- **Registering** a user with *email*, *username* and *password*
- **Storing** credentials in *MongoDB*
- **Caching** and token blacklisting with *Redis*
- **2FA** using email
- **Features** login, logout, forgot password, password reset, change password and logout

Then you are in the right place!

---

## How does it work?

RESTful endpoints are provided for the required actions.

User's credentials are stored on MongoDB after they register.

It sends HTTP-only cookies for saving the JWT for later access to secured pages.

JWTs are saved on Redis so they can be blacklisted when invalidated.

---

## Implementation details

The project consists in the following REST endpoints:

### **POST** /auth/register

### **GET** /auth/login

### **POST** /auth/forgot-password

### **POST** /auth/reset-password

### 🔒 **POST** /auth/change-password

### 🔒 **GET** /auth/logout

---

## Running the project

You will need Docker installed to run MongoDB and Redis alongside the project.

> Before starting, copy the `.env.example` file in this project's root folder to another file named `.env` and change the values accordingly.

First, start the containers using:

`docker compose up`

Then run the project using:

`./mvnw clean spring-boot:run`

You can see if the app is running accessing:

[localhost:8080/health](localhost:8080/health)
