# Acquisitions API

A scalable backend API for managing users, authentication, and business listings. Built with Node.js, Express, Neon Postgres, and Drizzle ORM. Designed for easy deployment and robust security.

## Setup Instructions

### Requirements
- Node.js (v18+)
- npm
- Docker (optional)

### Installation
```bash
npm install
```

### Configuration
Create a `.env` file in the project root:
```env
PORT=3000
NODE_ENV=development
LOG_LEVEL=info

DATABASE_URL=postgresql://user:password@host/dbname?
ARCJET_KEY=your_arcjet_key_here

```

### Launch
Development:
```bash
npm run dev
```
Production:
```bash
npm start
```
Docker:
```bash
npm run dev:docker
```

## Key Features
- User authentication (JWT, cookies)
- Role-based access control
- Business listings CRUD
- Secure API endpoints (Arcjet, Helmet, CORS)
- PostgreSQL integration via Drizzle ORM
- Structured logging (Winston)

## Usage Examples
- Register a user: `POST /api/auth/signup`
- Login: `POST /api/auth/signin`
- Get user info: `GET /api/users/:id`
- Create listing: `POST /api/listings`

## Contributing
Pull requests are welcome. For major changes, please open an issue first to discuss what you would like to change.
