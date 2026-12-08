# Investment Platform

A full-stack investment platform built with **Laravel 10 (PHP 8.2+)** for the backend and **React, Vite, and TypeScript** for the frontend. The platform connects investors with small business owners seeking funding.

Investors can review funding applications and approve or reject them. Business owners can submit applications and track their status. Administrators can monitor platform activity.

## Features

### Backend — Laravel 10

- **JWT Authentication:** Stateless authentication using `php-open-source-saver/jwt-auth`.
- **Role-Based Access Control:** Supports `admin`, `investor`, and `business_owner` roles.
- **Business Applications:** Business owners can submit funding applications containing business name, category, revenue, profit, funding amount, and an optional PDF pitch deck.
- **Investment Tracking:** Approved applications can generate investment records containing amount, date, status, and returns.
- **JSON Resources:** Laravel API resources provide consistent JSON responses.
- **Database Seeders:** Optional sample data for local development and testing.

### Frontend — React, Vite, and TypeScript

- TypeScript and Tailwind CSS.
- React Router v6 for client-side routing and protected pages.
- Context API for global authentication state.
- Axios with an authentication interceptor.
- Home, login, and registration pages.
- Investor and business owner dashboards.
- Business application submission and tracking.
- Investment tracking and profile pages.

## Project Structure

```text
project/
├── backend/
│   ├── app/
│   ├── bootstrap/
│   ├── config/
│   ├── database/
│   ├── public/
│   ├── routes/
│   ├── .env.example
│   └── composer.json
├── frontend/
│   ├── index.html
│   ├── package.json
│   ├── src/
│   │   ├── api/
│   │   ├── context/
│   │   ├── pages/
│   │   └── App.tsx
│   ├── tailwind.config.js
│   └── vite.config.ts
└── README.md
```

## Requirements

- PHP 8.1 or later with the required PDO database extension.
- Composer.
- Node.js 18 or later and npm.
- MySQL or SQLite.
- A compatible Laravel 10 environment.

## Setup Instructions

### Backend — Laravel

**1. Install dependencies**

```bash
cd backend
composer install
```

**2. Create the environment file**

```bash
cp .env.example .env
php artisan key:generate
```

**3. Configure MySQL**

Update your local `backend/.env` file with your MySQL configuration:

```env
APP_NAME="Investment Platform"
APP_ENV=local
APP_DEBUG=true
APP_URL=http://localhost:8000

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=investment_platform
DB_USERNAME=your_mysql_username
DB_PASSWORD=your_mysql_password

JWT_TTL=60
```

Replace the database name, username, and password with your local MySQL configuration. Keep the actual application key and JWT secret private.

**4. Create the MySQL database**

Run the following SQL statement in MySQL:

```sql
CREATE DATABASE investment_platform
CHARACTER SET utf8mb4
COLLATE utf8mb4_unicode_ci;
```

Ensure your MySQL user has the necessary database permissions.

**5. Generate the JWT secret**

```bash
php artisan jwt:secret
```

This generates the JWT signing secret and adds it to your local environment configuration.

**6. Run migrations and seeders**

```bash
php artisan config:clear
php artisan migrate --seed
```

**7. Start the backend server**

```bash
php artisan serve
```

The backend API will be available at `http://localhost:8000`.

### Alternative Database — SQLite

For a quick local setup, configure `backend/.env`:

```env
DB_CONNECTION=sqlite
DB_DATABASE=database/database.sqlite
```

Create the database file:

```bash
touch database/database.sqlite
```

Then run:

```bash
php artisan config:clear
php artisan migrate --seed
php artisan serve
```

### Frontend — React

**1. Install dependencies**

```bash
cd frontend
npm install
```

**2. Start the development server**

```bash
npm run dev
```

The frontend will normally be available at `http://localhost:5173`.

During development, configure `vite.config.ts` to proxy API requests to `http://localhost:8000`.

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/register` | Register an investor or business owner |
| POST | `/api/login` | Authenticate and receive a JWT |
| POST | `/api/logout` | Invalidate the current token |
| POST | `/api/refresh` | Refresh the current token |
| GET | `/api/user` | Retrieve the authenticated user's profile |
| GET | `/api/applications` | List applications according to user role |
| POST | `/api/applications` | Submit a funding application |
| GET | `/api/applications/{id}` | Retrieve a single application |
| PUT | `/api/applications/{id}/approve` | Approve an application |
| PUT | `/api/applications/{id}/reject` | Reject an application |
| GET | `/api/investments` | List investments accessible to the user |

All protected endpoints must enforce authentication, authorization, and application ownership on the server.

## Investment Workflow

1. A business owner registers and submits a funding application.
2. An authorised investor or administrator reviews the application.
3. The authorised user approves or rejects the application.
4. An approved application may generate an investment record.
5. Users can track relevant applications and investments according to their permissions.

The current workflow assumes the full requested funding amount is recorded as an investment when an application is approved. Partial investments require additional business logic.

## Authentication and Security

- Keep environment files and secret values private.
- Generate application keys and JWT secrets locally.
- Use HTTPS in production.
- Set `APP_DEBUG=false` in production.
- Enforce role-based access control on protected API endpoints.
- Validate uploaded PDF files and enforce upload size limits.
- Restrict CORS to trusted frontend origins in production.
- Apply rate limiting to authentication endpoints.
- Use database transactions and appropriate constraints to prevent duplicate investment records.
- Define secure token expiration, refresh, and revocation policies.
- Consider secure, HTTP-only cookies for browser authentication instead of storing JWTs in `localStorage`.
- Never use predictable passwords or public sample credentials for production administrator accounts.

If real credentials or keys have previously been exposed, rotate them. Removing a secret from the README does not invalidate an exposed key.

## Production Considerations

Before facilitating actual investments:

- Implement a funding allocation and investment confirmation process.
- Define how returns are calculated, recorded, and reported.
- Add audit logs for approvals, rejections, and investment changes.
- Implement appropriate validation, monitoring, backups, and error handling.
- Obtain legal and regulatory advice for the jurisdictions in which the platform operates.

## License

This project is licensed under the MIT License.
