# ITAM System
IT ASSET MANAGEMENT
1. Project Overview
Asset management is a full-stack IT Asset Management (ITAM) system that helps organizations track and manage technology assets throughout their lifecycle. It provides a centralized platform for inventory tracking, employee assignments, software licenses, maintenance, audits, attachments, notifications, and reporting.

The system consists of a React frontend and a Django REST API backend

2. Problem Statement
Organizations often manage assets using spreadsheets or disconnected systems. This can lead to:

Inaccurate asset records
Untracked hardware and software assignments
Missing purchase, warranty, or invoice documents
Inefficient maintenance and audit processes
Difficulties monitoring license compliance
Limited visibility into asset usage and cost
Slow report generation
Asset management addresses these problems by providing one centralized system for managing and monitoring organizational assets.
3. Key Features
Asset registration and lifecycle tracking
Hardware and software inventory management
Asset categories and manufacturer management
Asset assignment to users or locations
Assignment history and return processing
Software license and compliance management
Maintenance scheduling and maintenance history
Physical audits and variance reporting
Attachment management with version history
Secure file downloads and access logging
Location and facility management
User management and role-based permissions
Real-time notifications
Search, filtering, and pagination
Dashboard summaries and analytical reports
Excel and document exports
REST API with Swagger and ReDoc documentation
JWT-based authentication
4. Technology Stack
Frontend
React 18
TypeScript
Vite
Tailwind CSS
shadcn/ui
Radix UI
React Router
TanStack React Query
React Hook Form
Zod
Axios
Recharts
Vitest
html5-qrcode
qrcode.react
Backend
Python
Django 5
Django REST Framework
Simple JWT
django-filter
drf-spectacular
Pillow
Gunicorn
PostgreSQL / SQLite
Redis, with Redis caching support
pytest
OpenPyXL
Development and Deployment
Docker
Docker Compose
Nginx
Render
GitHub Actions
Make
Bandit
Black
isort
Flake8
mypy
5. System Architecture
The application uses a client-server architecture:
Browser
   │
   ▼
React + TypeScript Frontend
   │
   │ HTTP / REST API
   ▼
Django REST Framework Backend
   │
   ├── Authentication
   ├── Asset Management
   ├── Assignment Management
   ├── License Management
   ├── Maintenance Management
   ├── Audit Management
   ├── Attachment Management
   ├── Notification System
   └── Report Generation
   │
   ▼
PostgreSQL or SQLite Database

Main Backend Modules
users – authentication and user administration
assets – asset inventory
assignments – allocation and return tracking
licenses – license information
locations – organizational locations
maintenance – maintenance schedules
manufacturers – manufacturer information
attachments – document storage and versions
audits – physical audits and findings
notifications – system notifications
reports – reporting and analytics
core – shared functionality

7. Installation Instructions
Prerequisites
Python 3.10 or newer
Node.js 18 or newer
npm
PostgreSQL 14 or newer, if PostgreSQL is used
Git

