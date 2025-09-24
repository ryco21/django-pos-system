# Django POS System

A Point of Sale system built with Django featuring role-based access for admin, manager, and teller users.

## Features
- User authentication with different roles (Admin, Manager, Teller)
- Admin: User management capabilities
- Manager: Product management and sales reports
- Teller: POS system with transaction processing
- Responsive web interface

## Installation
1. Clone the repository
2. Create virtual environment: `python -m venv env`
3. Activate environment: `source env/bin/activate` (Linux/Mac) or `env\Scripts\activate` (Windows)
4. Install requirements: `pip install -r requirements.txt`
5. Run migrations: `python manage.py migrate`
6. Create superuser: `python manage.py createsuperuser`
7. Run server: `python manage.py runserver`

## Technology Stack
- Django 4.x
- SQLite (configurable for other databases)
- HTML/CSS/JavaScript
- Bootstrap (optional styling)

## Roles and Permissions
- **Admin**: Complete user management
- **Manager**: Product and sales management
- **Teller**: Point of sale operations