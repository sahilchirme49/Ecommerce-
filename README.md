# E-Commerce Platform

This is a fully-featured e-commerce application offering both frontend (React/Tailwind CSS) and backend (Spring Boot) components. Designed with a RESTful architecture, it provides advanced functionality like image management, JWT security, HATEOAS links, pagination, sorting, search, and an admin interface.

---

## Table of Contents
- [Features](#features)  
- [Tech Stack](#tech-stack)  
- [Getting Started](#getting-started)  
  - [Prerequisites](#prerequisites)  
  - [Installation](#installation)  
- [API Endpoints](#api-endpoints)  
- [User Roles & Authentication](#user-roles--authentication)  
- [Functionalities](#functionalities)  
- [Admin Dashboard](#admin-dashboard)  
- [Usage Examples](#usage-examples)  
- [ER Diagram & UI Mockups](#er-diagram--ui-mockups)  
- [License](#license)

---

## Features
- **RESTful Endpoints** with CRUD operations via Spring Boot  
- **Secure Authentication** using JWT + Spring Security  
- **Role-Based Access Control** for customers and admin  
- **Image Handling**: upload, serve, and delete images for users, products, reviews, and feedback  
- **Data Validation**: request body validations powered by Hibernate Validator + custom exception handling  
- **Navigation via HATEOAS** for smoother user flows  
- **Rich Data Access** with pagination, searching, filtering, and sorting abilities  
- **Admin Dashboard** for managing users, orders, payments, products, and analytics  
- **Order System**: place, cancel, view, and track with statuses like delivery, pickup, return, replacement  
- **Payment Management**: admin can configure available payment methods  
- **Analytics & Reporting**: view top-selling, least-selling items, revenue by period, and more  

---

## Tech Stack
- **Backend**: Java, Spring Boot, Spring Security, Spring Data JPA, Hibernate  
- **Database**: MySQL  
- **Validation & Mapping**: Lombok, ModelMapper, Hibernate Validator  
- **Authentication**: JWT  
- **Frontend**: React.js, Tailwind CSS, Material UI + Icons, React Alice Carousel, Headless UI, Heroicons  
- **Deployment**: Vercel (frontend)  

---

## Getting Started

### Prerequisites
- **Java** (JDK 11 or higher)  
- **Maven**  
- **Node.js & npm**  
- **MySQL** server  

Great — I see what’s happening:
Right now your **Installation** and **API Endpoints** sections don’t render cleanly because of inconsistent markdown (e.g., triple backticks with `bash` inside numbered lists, table formatting not aligned).

Here’s a **fixed and polished version** that will render beautifully in GitHub preview:

---

````markdown
## 🚀 Installation

### 🔧 Backend Setup
1. **Clone the repository**
   ```bash
   git clone <your-repo-link>
   cd E-Commerce-Project/E-Commerce_Backend
````

2. **Configure Database & JWT**

   * Open `application.properties`
   * Update with your **MySQL credentials** and **JWT secret**

3. **Build & Run the Backend**

   ```bash
   mvn clean install
   mvn spring-boot:run
   ```

   👉 Backend will be running at: `http://localhost:8080`

---

### 🎨 Frontend Setup

1. **Navigate to the frontend folder**

   ```bash
   cd ../E-Commerce_Frontend
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

3. **Run the development server**

   ```bash
   npm run dev
   ```

   👉 Frontend will be running at: `http://localhost:5173` (default Vite port)

---

## 📌 API Endpoints

| Route                                                               | Method | Description                                   |
| ------------------------------------------------------------------- | ------ | --------------------------------------------- |
| `/api/auth/signup`                                                  | POST   | Register a new user (admin or customer)       |
| `/api/auth/login`                                                   | POST   | Authenticate user and receive JWT token       |
| `/api/products`                                                     | GET    | Retrieve paginated, filtered, sorted products |
| `/api/products/{id}`                                                | GET    | Get product details                           |
| `/api/products`                                                     | POST   | **Admin-only**: Add new product with image    |
| `/api/products/{id}`                                                | PUT    | **Admin-only**: Update product details        |
| `/api/products/{id}`                                                | DELETE | **Admin-only**: Remove a product              |
| *(Similar endpoints exist for reviews, feedback, orders, payments)* |        |                                               |

```
```
## User Roles & Authentication

* **Customer**: browse, purchase, manage carts & orders
* **Admin**: full control over products, payments, orders, and analytics
* Token expiration set to 20 minutes to enhance security

---

## Functionalities

### Customers:

* Browse products by category, tags (e.g., Best Choice, Discounts)
* View product details with images and descriptions
* Submit reviews and feedback with image uploads
* Place orders, cancel, and track the entire lifecycle—delivery, return, replacement
* Check order summaries, apply filters, and search

### Admin:

* Add and manage multiple payment methods
* View dashboards with:

  * Top-selling and least-selling products
  * Trend-based sales data (rating, price, time period)
  * Revenue reports by date range

---
