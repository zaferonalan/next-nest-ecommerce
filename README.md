
# Full-Stack E-Commerce Platform

![Status](https://img.shields.io/badge/Status-In%20Development-orange)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?logo=nestjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Nx](https://img.shields.io/badge/Nx-143055?logo=nx&logoColor=white)

## Overview

A full-stack e-commerce platform built with Next.js, NestJS,
and PostgreSQL using an Nx monorepo architecture.

The project focuses on modular architecture, secure authentication,
reusable packages, type-safe API communication, and maintainable
full-stack development practices.

## Project Status

This project is currently under active development.
Some features and user interfaces are not yet complete.

## Tech Stack

### Frontend

- Next.js
- React
- TypeScript
- Tailwind CSS
- shadcn/ui
- TanStack Query

### Backend

- Node.js
- NestJS
- TypeScript
- RESTful API
- Passport.js
- JWT Authentication
- Zod
- Swagger / OpenAPI

### Database

- PostgreSQL
- Prisma ORM

### Architecture & Development Tools

- Nx Monorepo
- pnpm Workspaces
- Docker
- Docker Compose
- Git & GitHub

## Features

### Authentication & Authorization

- User registration and login
- JWT access and refresh tokens
- HttpOnly cookie-based authentication
- Refresh token rotation
- Password and refresh token hashing with Argon2
- Role-based access control (RBAC)
- Protected API endpoints
- Request rate limiting

### User Management

- User profile retrieval
- Profile updates
- Password updates
- Account deletion
- Admin user management

### Product & Category Management

- Product CRUD operations
- Category CRUD operations
- Product search and filtering
- Pagination
- Role-based admin operations

### Order Management

- Order creation
- Order history
- Order status management
- Stock validation
- Transaction-based inventory management

### Frontend Integration

- Reusable UI components
- Shared validation schemas
- TanStack Query integration
- Centralized API client
- Automatic access token refresh
- Authentication state management

## Project Structure

    next-nest-ecommerce/
    └── my-app/
        ├── apps/
        │   ├── api/         # NestJS backend
        │   └── web/         # Next.js frontend
        ├── packages/
        │   ├── database/    # Prisma and database access
        │   ├── schemas/     # Shared Zod schemas
        │   ├── ui/          # Shared UI components
        │   └── config/      # Shared configuration
        ├── nx.json
        ├── package.json
        └── pnpm-workspace.yaml

## Architecture

The project uses an Nx monorepo to manage frontend,
backend, and shared packages within a single repository.

- The Next.js application handles the user interface.
- The NestJS application manages business logic and REST APIs.
- Prisma provides type-safe database access.
- Shared Zod schemas provide consistent data validation.
- Shared UI components improve reusability.
- Docker Compose provides a containerized application environment.

## Getting Started

### Prerequisites

- Node.js
- pnpm
- Docker and Docker Compose
- PostgreSQL

### Clone the Repository

```bash
git clone https://github.com/zaferonalan/next-nest-ecommerce.git
cd next-nest-ecommerce/my-app
```

### Install Dependencies

```bash
pnpm install
```

### Environment Variables

Configure the required environment variables before
starting the application.

The application requires configuration for:

- PostgreSQL database connection
- JWT access token secret and expiration
- JWT refresh token secret and expiration
- API port
- Frontend API URL

Never commit sensitive environment variables or production
credentials to the repository.

### Run with Docker

After configuring the required environment variables,
start the containerized application:

```bash
docker compose up --build
```

### Local Development

```bash
pnpm nx serve api
```

In a separate terminal:

```bash
pnpm nx dev web
```

## Roadmap

- [x] Nx monorepo architecture
- [x] Database schema and Prisma integration
- [x] Authentication and authorization
- [x] User management
- [x] Product and category management
- [x] Order management
- [x] Shared validation schemas
- [x] API documentation
- [x] Docker configuration
- [ ] Complete storefront
- [ ] Shopping cart management
- [ ] Checkout flow
- [ ] Payment gateway integration
- [ ] Complete admin dashboard
- [ ] Automated testing
- [ ] CI/CD pipeline
- [ ] Production deployment

## Author

**Zafer Günay Önalan**

Full-Stack Developer

- GitHub: [zaferonalan](https://github.com/zaferonalan)
- LinkedIn: [zafergunayonalan](https://www.linkedin.com/in/zafergunayonalan/)

---

This project is being developed as a portfolio project
to demonstrate full-stack software engineering practices
and real-world e-commerce application architecture.
