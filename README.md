
# IT Asset Management System

A full-stack IT Asset Management (ITAM) system designed to help organizations manage technology assets throughout their lifecycle. The platform centralizes asset inventory, assignments, software licenses, maintenance, audits, document management, notifications, and reporting.

Built with **React, TypeScript, Django REST Framework, and PostgreSQL**.

---

## Project Overview

Organizations need an effective way to track, manage, and monitor their IT assets. This system provides a centralized platform for managing hardware and software assets, monitoring assignments, maintaining asset records, and improving visibility into IT operations.

The application follows a client-server architecture consisting of a React frontend and a Django REST API backend.

## Problem Statement

Managing organizational assets through spreadsheets or disconnected systems can result in:

- Inaccurate and outdated asset records.
- Untracked hardware and software assignments.
- Missing purchase, warranty, and invoice documents.
- Inefficient maintenance and audit processes.
- Difficulties monitoring software license compliance.
- Limited visibility into asset utilization and costs.
- Time-consuming report generation.

This system addresses these challenges by providing a centralized solution for asset tracking and lifecycle management.

## Key Features

### Asset and Inventory Management
- Asset registration and lifecycle tracking.
- Hardware and software inventory management.
- Asset categories and manufacturer management.
- Asset assignment to employees or locations.
- Assignment history and asset return processing.

### Maintenance and Auditing
- Maintenance scheduling and history.
- Physical asset audits.
- Audit findings and variance reporting.

### Software and Document Management
- Software license and compliance management.
- Attachment management with version history.
- Secure file downloads and access logging.
- Purchase, warranty, and invoice documentation.

### Administration and Reporting
- User management and role-based permissions.
- Location and facility management.
- System notifications.
- Search, filtering, and pagination.
- Dashboard summaries and analytical reports.
- Excel and document exports.

### API and Security
- REST API architecture.
- JWT-based authentication.
- Swagger and ReDoc API documentation.

## Technology Stack

### Frontend
- React 18
- TypeScript
- Vite
- Tailwind CSS
- shadcn/ui and Radix UI
- React Router
- TanStack React Query
- React Hook Form and Zod
- Axios
- Recharts
- Vitest
- html5-qrcode and qrcode.react

### Backend
- Python
- Django 5
- Django REST Framework
- Simple JWT
- django-filter
- drf-spectacular
- Pillow
- Gunicorn
- OpenPyXL

### Database and Infrastructure
- PostgreSQL
- SQLite (development option)
- Redis (caching support)

### Development and Deployment Tools
- Docker and Docker Compose
- Nginx
- GitHub Actions
- Make
- Black, isort, Flake8, mypy, and Bandit
- pytest

*Technology listings reflect the documented project stack; individual integrations and tools should be verified against the current implementation.*

## System Architecture

The application follows a client-server architecture.

```text
                 USER
                   |
                   v
          React + TypeScript
              Frontend
                   |
             HTTP / REST API
                   |
                   v
          Django REST Framework
                Backend
                   |
       +-----------+-----------+
       |           |           |
       v           v           v
 Authentication  Business   Reporting
                 Modules
       |           |           |
       +-----------+-----------+
                   |
                   v
            Database Layer
                   |
              PostgreSQL
            or SQLite
```

### Main Backend Modules

| Module | Responsibility |
|---|---|
| users | Authentication and user administration |
| assets | Asset inventory management |
| assignments | Asset allocation and return tracking |
| licenses | Software license management |
| locations | Organizational locations |
| maintenance | Maintenance schedules and records |
| manufacturers | Manufacturer information |
| attachments | Document storage and version management |
| audits | Physical audits and findings |
| notifications | System notifications |
| reports | Reporting and analytics |
| core | Shared application functionality |

## Screenshots

Application screenshots will be added here to demonstrate the main features and user interface.
### Dashboard
![ITAM Dashboard](screenshots/DASHBOARD.png)
### Asset Inventory
![Asset Inventory](screenshots/ASSETS.png)

### Asset Details
![Asset Details](screenshots/ASSET_DETAIL.png)

### Assignments
![Asset Assignments](screenshots/ASSIGNMENT.png)

### Maintenance
![Maintenance Management](screenshots/MAINTENANCE.png)

### Reports
![ITAM Reports](screenshots/REPORTS.png)

###ASSET REPORT GENERATION
![ITAM REPORT GENERATION](screenshots/ASSET_REPORT_GENERATION.png)

## Installation Instructions

### Prerequisites

- Python 3.10 or newer
- Node.js 18 or newer
- npm
- Git
- PostgreSQL 14 or newer (if using PostgreSQL)

### 1. Clone the Repository

```bash
git clone https://github.com/Oltana32/ITAM.git
cd ITAM
```

### 2. Set Up the Backend

Navigate to the backend directory:

```bash
cd django-backend
```

Create and activate a virtual environment.

**Windows:**

```powershell
python -m venv venv
venv\Scripts\activate
```

**Linux/macOS:**

```bash
python3 -m venv venv
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Create a `.env` file using the project's environment configuration.

Run database migrations:

```bash
python manage.py migrate
```

Create an administrator account:

```bash
python manage.py createsuperuser
```

Start the backend:

```bash
python manage.py runserver
```

Backend: `http://localhost:8000`

API documentation: `http://localhost:8000/api/docs/swagger/`

### 3. Set Up the Frontend

Open a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Frontend: `http://localhost:5173`

Configure `VITE_API_URL` according to your backend URL and the project's frontend configuration.

## Project Documentation

- [Architecture](ARCHITECTURE.md)
- [Quick Start Guide](QUICK_START.md)
- [Deployment Guide](DEPLOYMENT_GUIDE.md)
- [API Endpoints](API_ENDPOINTS.md)

## Future Improvements

- Mobile application for asset scanning and management.
- Automated asset discovery.
- Integration with identity providers and directory services.
- Integration with procurement and finance systems.
- Enhanced analytics and customizable dashboards.
- Workflow approvals.
- Offline asset audits.
- Automated database backups.
- Expanded automated test coverage.
- Performance optimization for large asset inventories.

---

**Project:** IT Asset Management System  
**Repository:** [Oltana32/ITAM](https://github.com/Oltana32/ITAM)
