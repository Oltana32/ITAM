
# System Architecture – IT Asset Management

## 1. Overview

The IT Asset Management System follows a client-server architecture with a React frontend and a Django REST Framework backend.

The frontend provides the user interface, while the backend handles business logic, authentication, data processing, and communication with the database.

The application communicates through HTTP-based REST API endpoints.

## 2. High-Level Architecture

```mermaid
flowchart TB
    U[User / Browser]

    subgraph FRONTEND["Frontend Layer"]
        R[React 18]
        T[TypeScript]
        UI[Tailwind CSS / shadcn-ui]
        API[API Client - Axios]
    end

    subgraph BACKEND["Backend Layer"]
        DJ[Django REST Framework]
        AUTH[JWT Authentication]
        
        subgraph MODULES["Application Modules"]
            AS[Asset Management]
            US[User Management]
            AM[Assignment Management]
            LM[License Management]
            MM[Maintenance Management]
            AU[Audit Management]
            AT[Attachment Management]
            NT[Notifications]
            RP[Reports]
        end
    end

    DB[(PostgreSQL / SQLite)]

    U --> R
    R --> T
    R --> UI
    R --> API
    API <-->|HTTP / REST API| DJ
    DJ --> AUTH
    DJ --> MODULES
    MODULES <--> DB
```

## 3. Frontend Architecture

The frontend is developed using React and TypeScript.

Its responsibilities include:

- Displaying application interfaces and dashboards.
- Managing user interactions.
- Communicating with backend API endpoints.
- Handling application navigation.
- Managing client-side form validation.
- Displaying asset records and reports.
- Supporting QR-code scanning and identification.

### Main Frontend Technologies

| Technology | Purpose |
|---|---|
| React | User interface development |
| TypeScript | Type safety |
| Vite | Development and build tooling |
| Tailwind CSS | Styling |
| shadcn/ui | UI components |
| React Router | Application navigation |
| TanStack React Query | Server-state management |
| Axios | API communication |
| Zod | Data validation |

## 4. Backend Architecture

The backend is built using Python, Django, and Django REST Framework.

It is responsible for:

- Processing API requests.
- Enforcing authentication and permissions.
- Implementing business logic.
- Validating incoming data.
- Managing database operations.
- Generating reports and exports.
- Handling attachments and document operations.

### Main Backend Modules

| Module | Responsibility |
|---|---|
| users | Authentication and user administration |
| assets | Asset registration and inventory |
| assignments | Asset allocation and returns |
| licenses | Software license management |
| locations | Organizational locations |
| maintenance | Maintenance records and scheduling |
| manufacturers | Manufacturer information |
| attachments | Document storage and version history |
| audits | Physical audits and findings |
| notifications | System notifications |
| reports | Reporting and analytics |
| core | Shared application functionality |

## 5. Database Architecture

The application supports PostgreSQL and SQLite.

### PostgreSQL

PostgreSQL is used for the production database configuration.

It stores application data including:

- Asset records.
- User information.
- Assignment history.
- Software licenses.
- Maintenance records.
- Audit information.
- Locations and manufacturers.
- Notification and attachment metadata.

### SQLite

SQLite is available as a lightweight database option for development.

The database configuration is controlled through environment variables.

## 6. Authentication and Security

The backend uses JSON Web Token (JWT) authentication.

The security architecture includes:

- Token-based authentication.
- Role-based access permissions.
- Backend request validation.
- Controlled API access.
- Secure attachment download handling.
- Environment-based configuration.

Sensitive configuration values must be stored outside source control.

## 7. Application Request Flow

A typical application request follows this process:

1. A user interacts with the React frontend.
2. The frontend sends an HTTP request to the Django REST API.
3. The backend processes authentication and permissions.
4. The relevant application module handles the request.
5. The backend reads or updates database records.
6. The API returns a response.
7. The frontend updates the displayed information.

## 8. Reporting and Data Export

The reporting functionality provides visibility into organizational assets and operations.

The application includes dashboard summaries, analytical reports, and document or spreadsheet exports.

## 9. Deployment Architecture

The deployment environment is documented separately in:

[DEPLOYMENT_GUIDE.md](DEPLOYMENT_GUIDE.md)

This separates application architecture from server configuration and deployment procedures.

## 10. Future Architectural Improvements

Potential improvements include:

- Integration with enterprise identity providers.
- Enhanced API monitoring and logging.
- Automated backup and recovery workflows.
- Improved caching strategies.
- Expanded automated testing.
- Scalable attachment storage.
- Advanced analytics and reporting.
