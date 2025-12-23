# Humanoid Project

A Django-based project with Celery, Redis, PostgreSQL, and multiple apps for monitoring and management.

## Features
- Django 5.0.1
- Celery for background tasks
- PostgreSQL database
- Redis as message broker
- Multiple Django apps

## Apps
- accounts
- api
- dashboard
- cyber_physical
- infrastructure_monitor
- zero_trust

## Setup
1. Clone repository
2. Create virtual environment: `python -m venv venv`
3. Activate: `source venv/bin/activate`
4. Install requirements: `pip install -r requirements.txt`
5. Set up environment variables in `.env`
6. Run migrations: `python manage.py migrate`
7. Start Celery: `celery -A humanoid_core worker -l info`
8. Run server: `python manage.py runserver`
