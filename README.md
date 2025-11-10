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
