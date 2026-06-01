# Inventory & Order Management System

## Overview

The Inventory & Order Management System is a full-stack web application developed to manage products, customers, orders, and inventory efficiently. The project consists of a FastAPI backend, a React frontend, and a PostgreSQL database. It provides a simple and responsive interface for inventory tracking while enforcing important business rules such as unique product SKUs, unique customer emails, inventory validation, and automatic stock updates.

## Features

### Product Management

* Create, view, update, and delete products.
* Maintain unique product SKUs.
* Store product details including name, SKU, price, and stock quantity.
* Track available inventory levels.

### Customer Management

* Create and manage customer records.
* Enforce unique customer email addresses.
* View customer information through a user-friendly interface.

### Order Management

* Create customer orders.
* Automatically reduce product stock when an order is placed.
* Prevent order creation when available inventory is insufficient.
* Track order quantity and total order value.

### Dashboard

* Display total number of products.
* Display total number of customers.
* Display total number of orders.
* Display low-stock product information.

## Technology Stack

### Frontend

* React.js
* React Router
* Axios
* Vite

### Backend

* FastAPI
* SQLAlchemy
* Pydantic
* Python

### Database

* PostgreSQL

### Containerization

* Docker
* Docker Compose

## Project Structure

```text
inventory-management-system/
│
├── backend/
│   ├── main.py
│   ├── models.py
│   ├── schemas.py
│   ├── database.py
│   ├── requirements.txt
│   └── Dockerfile
│
├── frontend/
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── Dockerfile
│
├── docker-compose.yml
└── README.md
```

## Business Rules Implemented

* Product SKU values must be unique.
* Customer email addresses must be unique.
* Orders cannot be placed when stock is insufficient.
* Product inventory is automatically updated after successful order creation.
* Data validation is performed on both frontend and backend.

## Docker Support

The application is fully containerized using Docker and Docker Compose.

### Backend Docker Image

A backend Docker image has been successfully created and exported as:

```text
backend-image.tar
```

### Running with Docker

```bash
docker compose up --build
```

This command builds and starts the frontend and backend services.

## API Documentation

FastAPI automatically generates API documentation.

Swagger UI:

```text
http://localhost:8000/docs
```

The API documentation allows users to test endpoints directly from the browser.

## Future Enhancements

* User authentication and authorization.
* Advanced reporting and analytics.
* Inventory alerts and notifications.
* Search and filtering capabilities.
* Cloud deployment and CI/CD integration.

## Conclusion

This project demonstrates the development of a complete full-stack inventory management solution using modern technologies. It integrates frontend, backend, database management, API development, and Docker containerization while implementing real-world business rules required for inventory and order processing.
