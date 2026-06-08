# E-Commerce Full Stack Application

## Overview

This is a Full Stack E-Commerce Application developed using React for the frontend and Spring Boot for the backend. The application allows users to view products, add products, update product information, delete products, and manage product inventory.

## Tech Stack

### Frontend

* React.js
* JavaScript
* Vite
* Axios
* CSS

### Backend

* Java
* Spring Boot
* Spring Data JPA
* Hibernate
* H2 Database
* REST APIs

### Tools

* IntelliJ IDEA
* VS Code
* Postman
* Git & GitHub

---

## Features

### Product Management

* View all products
* View product details
* Add new products
* Update existing products
* Delete products
* Search products

### Image Management

* Upload product images
* Display product images

### Backend APIs

* RESTful API architecture
* CRUD Operations
* Database integration using JPA

---

## Project Structure

```text
ecomProject
│
├── ecom-frontend-5
│   ├── src
│   ├── public
│   └── package.json
│
└── ecom-project-1
    ├── src
    ├── pom.xml
    └── application.properties
```

## Installation

### Clone Repository

```bash
git clone https://github.com/navneet2802/ecomProject.git
```

### Frontend Setup

```bash
cd ecom-frontend-5
npm install
npm run dev
```

Frontend runs on:

```text
http://localhost:5173
```

### Backend Setup

```bash
cd ecom-project-1
mvn spring-boot:run
```

Backend runs on:

```text
http://localhost:8080
```

---

## API Endpoints

### Get All Products

```http
GET /api/products
```

### Get Product By ID

```http
GET /api/product/{id}
```

### Add Product

```http
POST /api/product
```

### Update Product

```http
PUT /api/product/{id}
```

### Delete Product

```http
DELETE /api/product/{id}
```

### Search Product

```http
GET /api/products/search?keyword=
```

---

## Future Improvements

* User Authentication
* JWT Security
* Shopping Cart
* Order Management
* Payment Gateway Integration
* MySQL Database Deployment
* Cloud Deployment

---

## Author

**Navneet Kumar**

GitHub: https://github.com/navneet2802

---

### Learning Outcomes

Through this project, I gained hands-on experience with:

* React Development
* Spring Boot Development
* REST API Design
* Database Integration
* File Upload Handling
* CRUD Operations
* Git & GitHub Workflow
* Full Stack Application Development

```
```
