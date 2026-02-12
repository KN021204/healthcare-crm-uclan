# Health Matters - Admin Service Module

## Overview

Health Matters is a healthcare administration system for the CO2007 university assignment. This module focuses primarily on **Service Management** and **Login/Authentication** functionality, with mock data for other features (patients, appointments, dashboard).

The module is designed to integrate with other team modules via RESTful APIs and a shared PostgreSQL database as part of a multi-team "Super group" project.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Technology**: Vanilla JavaScript with separate JS files per page module
- **Structure**: Multi-page application (MPA) with dedicated HTML pages for each section (login, dashboard, patients, appointments, services, users)
- **Styling**: Single CSS file with consistent design system using CSS variables and utility classes
- **State Management**: Uses localStorage for JWT token persistence; no complex state management library
- **Header/Banner**: Custom teal (#2b6777) header with Health Matters logo, search bar, "My Account" link, and user avatar. Navigation bar below with page links separated by vertical dividers. Logo image stored in `public/images/logo.png`.

### Backend Architecture
- **Technology**: PHP 8.4 with RESTful API endpoints
- **API Design**: Resource-based REST endpoints under `/api/` directory, each PHP file handles CRUD operations for its resource
- **Authentication**: JWT (JSON Web Token) based authentication with Bearer token header
- **Authorization**: Role-based access control with three roles: admin, staff, receptionist

### Data Storage
- **Database**: PostgreSQL
- **Schema Design**: Relational model with five core tables:
  - `roles` - Defines user permission levels
  - `users` - Staff authentication and profile data
  - `patients` - Patient demographic and medical information
  - `services` - Healthcare treatments/services catalog
  - `appointments` - Junction table linking patients to services with scheduling data

### Authentication Flow
1. User submits credentials to `/api/login.php`
2. Server validates and returns JWT token
3. Client stores token in localStorage
4. Subsequent API requests include `Authorization: Bearer <token>` header
5. Token expiration is validated client-side via payload parsing

### Frontend-Backend Communication
- All API requests use JSON content type
- Common `apiRequest()` utility function handles authentication headers and response parsing
- Error handling displays user-friendly messages in the UI

## External Dependencies

### Database
- **PostgreSQL**: Primary data store for all application data

### PHP Extensions Required
- JSON extension for API request/response handling
- PDO with PostgreSQL driver for database connectivity
- OpenSSL or equivalent for JWT signing/verification

### Third-Party Services
- None currently integrated; the application is self-contained

### Browser APIs Used
- Fetch API for HTTP requests
- localStorage for token persistence
- DOM manipulation for dynamic content rendering