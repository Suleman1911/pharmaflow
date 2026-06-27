# PharmaFlow - System Architecture

Version: 1.0

---

# Architecture Style

Monorepo Architecture

---

# Applications

apps/

- website
- admin
- wholesaler
- retailer
- api

---

# Shared Packages

packages/

- ui
- types
- utils

---

# Frontend

- Next.js
- TypeScript
- Material UI
- Axios
- React Hook Form
- Zod

---

# Backend

- Express.js
- TypeScript
- Prisma ORM
- PostgreSQL
- JWT Authentication

---

# Communication Flow

Frontend

↓

Axios

↓

Express API

↓

Prisma ORM

↓

PostgreSQL

---

# Shared Libraries

packages/ui

Reusable UI Components

packages/types

Shared TypeScript Types

packages/utils

Reusable Helper Functions

---

# Future Packages

- config
- hooks
- constants

---

## Document Information

| Property | Value |
|----------|-------|
| Document | System Architecture |
| Version | 1.0 |
| Status | Approved |
| Owner | PharmaFlow Development Team |
| Last Updated | 2026-06-27 |