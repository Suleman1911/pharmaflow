# PharmaFlow - Software Requirements Specification (SRS)

Version: 1.0
Status: Approved

---

# 1. Introduction

PharmaFlow is a B2B Pharmaceutical Distribution Platform designed to streamline the medicine distribution process between wholesalers and retailers.

The platform centralizes inventory management, order processing, retailer management, and reporting into one secure system.

---

# 2. Problem Statement

Currently, many pharmaceutical distributors manage their business using:

- Excel Sheets
- WhatsApp
- Phone Calls

This causes several problems:

- Lost Orders
- Incorrect Inventory
- Duplicate Data
- Manual Reporting
- Slow Business Operations

---

# 3. Proposed Solution

Develop a centralized web-based platform that allows:

- Admin to manage the complete system.
- Wholesalers to manage inventory and orders.
- Retailers to place and track medicine orders.

---

# 4. User Roles

## Admin

Responsibilities:

- Login
- Dashboard
- Manage Products
- Manage Categories
- Manage Users
- Manage Retailers
- Reports

---

## Wholesaler

Responsibilities:

- Login
- Dashboard
- Inventory Management
- Stock Updates
- Order Approval
- Order Dispatch

---

## Retailer

Responsibilities:

- Login
- Dashboard
- Browse Medicines
- Search Medicines
- Add to Cart
- Place Orders
- View Orders

---

# 5. Applications

- Website
- Admin Portal
- Wholesaler Portal
- Retailer Portal
- API Server

---

# 6. Technology Stack

## Frontend

- Next.js
- TypeScript
- Material UI

## Backend

- Express.js
- TypeScript

## Database

- PostgreSQL

## ORM

- Prisma

## Authentication

- JWT

---

# 7. Functional Requirements

Admin can:

- Manage Products
- Manage Categories
- Manage Users
- Manage Retailers

Wholesaler can:

- Manage Inventory
- Approve Orders
- Dispatch Orders

Retailer can:

- Browse Medicines
- Place Orders
- View Order History

---

# 8. Out of Scope (Version 1)

- Online Payments
- SMS Notifications
- Email Notifications
- Supplier Portal
- Customer Portal
- Mobile Application

---

# 9. Future Scope

- Payment Gateway
- Notifications
- Supplier Portal
- Mobile App
- Analytics Dashboard

---

## Document Information

| Property | Value |
|----------|-------|
| Document | Software Requirements Specification |
| Version | 1.0 |
| Status | Approved |
| Owner | PharmaFlow Development Team |
| Last Updated | 2026-06-27 |