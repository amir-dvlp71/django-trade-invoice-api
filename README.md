# Django Trade Invoice API

## Overview
A full-featured invoicing system for small export businesses.
Built with Django, Django REST Framework (DRF), and JWT authentication.
Supports Customers, Products, and Invoices with multi-item functionality.

## Features
- JWT Authentication (login & refresh token)
- Customer management (CRUD)
- Product management (CRUD)
- Invoice creation with multiple items
- Auto-calculated total price
- Role-based permissions
- REST API endpoints for all operations

## Tech Stack
- Python 3.11+
- Django 4.x
- Django REST Framework
- PostgreSQL (or SQLite for testing)
- JWT Authentication (djangorestframework-simplejwt)
- Docker (optional)

## Setup Instructions
1. Clone the repository
   ```bash
   git clone https://github.com/YOUR_USERNAME/django-trade-invoice-api.git
   cd django-trade-invoice-api
