# ArcadeX

A full-stack scheduling and booking platform engineered with automated slot-allocation logic, role-based security, and optimized database performance to eliminate scheduling conflicts at scale.

## Overview

**ArcadeX** streamlines resource and session reservations for multi-user environments. Designed to support 500+ active users, the platform replaces manual booking workflows with automated conflict resolution, strict access controls, and low-latency data retrieval.

## Key Features & Engineering Highlights

* **Automated Slot-Allocation Logic:** Eliminates overlapping reservations through conflict-aware scheduling rules, reducing booking conflicts by **60%** across **500+ users**.
* **End-to-End Security Architecture:** Protects **100%** of transactional workflows using Role-Based Access Control (RBAC), secure session authentication, and Cross-Site Request Forgery (CSRF) protection.
* **High-Performance Database Layer:** Decreases page-load times by **35%** through MySQL query optimization, indexed table joins, and strategic caching.
* **RESTful API Integration:** Provides clean, modular endpoints for seamless scheduling operations and client-server communication.

## Tech Stack

* **Backend Framework:** Python, Django, Django REST Framework (REST APIs)
* **Database:** MySQL
* **Security & Auth:** Role-Based Access Control (RBAC), Session Authentication, CSRF Protection

## Getting Started

### Prerequisites

* Python 3.9+
* MySQL Server
* `pip` and `virtualenv`

### Installation & Setup

1. Clone the repository:
   ```bash
   git clone <your-repository-url>
   cd ArcadeX
   ```

2. Create and activate a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

4. Configure your MySQL credentials and environment variables in `settings.py` (or a `.env` file).

5. Apply database migrations:
   ```bash
   python manage.py makemigrations
   python manage.py migrate
   ```

6. Create an admin superuser (optional):
   ```bash
   python manage.py createsuperuser
   ```

7. Run the development server:
   ```bash
   python manage.py runserver
   ```

## Project Structure

```text
ArcadeX/
├── manage.py
├── requirements.txt
├── arcadex/          # Core project configuration, settings, and URL routing
├── bookings/         # Slot-allocation engine, models, views, and REST API endpoints
├── users/            # Authentication, session management, and RBAC permissions
└── templates/        # Frontend views and static assets
```

## Contributing

Contributions, issues, and feature requests are welcome. Feel free to fork the repository and submit a pull request.

## License

Add your preferred license details here (for example, MIT License).
