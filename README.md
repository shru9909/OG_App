# 🍽️ Order Get (OG) App

A restaurant order management system that handles dine-in and online orders (Swiggy/Zomato), prioritizes them, notifies kitchen staff, and generates bills.

---

# 🚀 Features

* 🔐 Login (Admin / Waiter / Chef)
* 📥 Order Management (Table + Online)
* ⚡ Order Prioritization
* 🔔 Real-time Notifications
* 💳 Billing System
* 🔗 Integration with Swiggy / Zomato

---

# 🏗️ High Level Design (HLD)

## 📌 Architecture

```
Client (Web / Mobile)
        │
        ▼
API Gateway
        │
 ┌──────┼──────────────┐
 │      │              │
 ▼      ▼              ▼
Auth   Order        Billing
Svc    Service      Service
        │
        ▼
   Priority Engine
        │
        ▼
 Notification Service
        │
        ▼
  Message Queue (RabbitMQ)
        │
        ▼
    Oracle DB
```

---

## 🔄 Order Flow

### 🧑‍🍳 Dine-in Order

```
Waiter → Create Order
       → Order Service
       → Priority Engine
       → Kitchen Notification
       → Chef prepares
       → Ready → Waiter notified
       → Billing
```

---

### 📦 Online Order (Swiggy/Zomato)

```
Swiggy API → Integration Service
           → Order Service
           → Priority Engine
           → Kitchen
```

---

# 🧠 ER Diagram (HLD)

```
USER (user_id, name, role, password)

TABLE (table_id, table_number, capacity)

ORDER (order_id, table_id, status, priority, created_time)

ORDER_ITEM (order_item_id, order_id, menu_item_id, qty, price)

MENU_ITEM (menu_item_id, name, price)

BILL (bill_id, order_id, total, tax, status)

NOTIFICATION (notification_id, user_id, message)
```

---

# 🧩 Low Level Design (LLD)

## 📦 Microservices

| Service              | Responsibility   |
| -------------------- | ---------------- |
| Auth Service         | Login & JWT      |
| Order Service        | Manage orders    |
| Billing Service      | Bill calculation |
| Notification Service | Alerts           |
| Integration Service  | Swiggy/Zomato    |
| Priority Service     | Order ranking    |

---

## 🔌 API Design

### 🔐 Login

```
POST /auth/login
```

Request:

```
{
  "username": "waiter1",
  "password": "1234"
}
```

---

### 📝 Create Order

```
POST /orders
```

```
{
  "tableId": 5,
  "items": [
    {"menuItemId": 1, "qty": 2},
    {"menuItemId": 2, "qty": 1}
  ]
}
```

---

### 📄 Get Orders

```
GET /orders
```

---

### 🔄 Update Order Status

```
PUT /orders/{id}/status
```

---

### 💳 Generate Bill

```
POST /billing/{orderId}
```

---

# 🗄️ Database Design

## ORDER TABLE

```
order_id (PK)
table_id (FK)
status
priority
created_at
```

---

## ORDER_ITEM TABLE

```
order_item_id (PK)
order_id (FK)
menu_item_id
quantity
price
```

---

## BILL TABLE

```
bill_id (PK)
order_id (FK)
subtotal
tax
total
status
```

---

# ⚙️ Tech Stack

## Backend

* Java
* Spring Boot
* Gradle

## Database

* Oracle SQL

## Messaging

* RabbitMQ (for async processing)

## Cache

* Redis

## DevOps

* Docker
* Kubernetes

## Version Control

* GitHub

---

# 🔔 Real-time Communication

* WebSockets for live updates
* Example:

  * Order ready → notify waiter
  * New order → notify kitchen

---

# 🤖 Future Enhancements

* AI-based order prioritization
* Voice-based order input
* Analytics dashboard
* Multi-restaurant support

---

# 📦 Deployment Architecture

```
Docker Containers
        ↓
Kubernetes Cluster
        ↓
Cloud (AWS / Azure)
```

---

# 📌 Summary

The OG App is a scalable microservices-based system designed to:

* Handle multiple order sources
* Optimize kitchen workflow
* Provide real-time updates
* Automate billing

---
