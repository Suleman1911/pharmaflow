# PharmaFlow - Entity Relationship Design (ERD)

Version: 1.0

---

# Database Entities

## Role

- id
- name

Default Roles:

- ADMIN
- WHOLESALER
- RETAILER

---

## User

- id
- firstName
- lastName
- email
- password
- roleId
- isActive
- createdAt
- updatedAt

---

## Category

- id
- name
- description

---

## Product

- id
- name
- sku
- brand
- manufacturer
- description
- price
- categoryId
- createdAt
- updatedAt

---

## Inventory

- id
- productId
- quantity
- batchNumber
- expiryDate
- updatedAt

---

## Retailer

- id
- userId
- pharmacyName
- phone
- address

---

## Order

- id
- retailerId
- status
- totalAmount
- createdAt

Order Status:

- Pending
- Approved
- Rejected
- Dispatched
- Delivered

---

## OrderItem

- id
- orderId
- productId
- quantity
- price

---

# Relationships

Role
↓
User

User
↓
Retailer

Category
↓
Product

Product
↓
Inventory

Retailer
↓
Order

Order
↓
OrderItem

Product
↓
OrderItem

---

## Document Information

| Property | Value |
|----------|-------|
| Document | Entity Relationship Design |
| Version | 1.0 |
| Status | Approved |
| Owner | PharmaFlow Development Team |
| Last Updated | 2026-06-27 |