# Task 3 — Internal Service Communication Layer

![Python](https://img.shields.io/badge/Python-3.7%2B-blue)
![Module](https://img.shields.io/badge/Module-Integration-green)
![Difficulty](https://img.shields.io/badge/Difficulty-Medium-yellow)
![Duration](https://img.shields.io/badge/Duration-1--2%20Weeks-orange)
![Server](https://img.shields.io/badge/Server-Not%20Required-red)

---

## Table of Contents

- [Overview](#overview)
- [Objective](#objective)
- [Project Structure](#project-structure)
- [Requirements](#requirements)
- [Installation](#installation)
- [Module Descriptions](#module-descriptions)
  - [Code 1 — Async Communication Layer](#code-1--async-communication-layer)
  - [Code 2 — Internal API Wrappers](#code-2--internal-api-wrappers)
  - [Code 3 — Request Abstraction Utilities](#code-3--request-abstraction-utilities)
  - [Code 4 — Communication Middleware](#code-4--communication-middleware)
- [How to Run](#how-to-run)
- [Test Scenarios](#test-scenarios)
- [Constraints & Edge Cases](#constraints--edge-cases)
- [Deliverables & Acceptance Criteria](#deliverables--acceptance-criteria)
- [Mock Mode](#mock-mode)

---

## Overview

| Field              | Details       |
|--------------------|---------------|
| Module             | Integration   |
| Difficulty         | Medium        |
| Estimated Duration | 1–2 Weeks     |
| Server Required    | ❌ No (Mock Mode) |
| Python Version     | 3.7+          |

---

## Objective

Enable **reliable communication between internal services and modules** using an asynchronous, middleware-driven architecture. All four modules work together to form a complete internal service communication layer without requiring any live server.

---

## Project Structure

```
task3-service-communication/
│
├── code1_async_layer.py          # Async Communication Layer
├── code2_api_wrappers.py         # Internal API Wrappers (Mock)
├── code3_request_abstraction.py  # Request Abstraction Utilities
├── code4_middleware.py           # Communication Middleware (Core)
└── README.md                     # This file
```

---

## Requirements

All modules use **Python standard library only**.

| Package    | Type     | Used In         |
|------------|----------|-----------------|
| `asyncio`  | Built-in | All codes       |
| `logging`  | Built-in | All codes       |
| `time`     | Built-in | Code 3, Code 4  |
| `uuid`     | Built-in | Code 3, Code 4  |
| `random`   | Built-in | Code 2, Code 3, Code 4 |
| `json`     | Built-in | Code 4          |
| `dataclasses` | Built-in (3.7+) | Code 3, Code 4 |
| `typing`   | Built-in | All codes       |

> ✅ No `pip install` required for Codes 2, 3, and 4.
> ⚠️ Code 1 (original version) uses `aiohttp` — install with `pip install aiohttp`

---

## Installation

```bash
# Clone or download the project
git clone https://github.com/your-repo/task3-service-communication.git
cd task3-service-communication

# (Optional) Only needed if running Code 1 original version
pip install aiohttp>=3.9.0
```

---

## Module Descriptions

---

### Code 1 — Async Communication Layer

**File:** `code1_async_layer.py`

The foundational layer responsible for making asynchronous HTTP requests with built-in timeout handling.

**Key Class:** `AsyncCommunicationLayer`

| Feature             | Description                              |
|---------------------|------------------------------------------|
| Async HTTP          | Non-blocking requests via `aiohttp`      |
| Timeout Handling    | Configurable per-request timeout         |
| Context Manager     | Auto session open/close via `async with` |
| Error Handling      | Catches timeout, HTTP, and client errors |

**Methods:**

```python
async def send(method, url, **kwargs) -> Dict
```

**Supported HTTP Methods:** `GET`, `POST`, `PUT`, `DELETE`

---

### Code 2 — Internal API Wrappers (Mock Mode)

**File:** `code2_api_wrappers.py`

Concrete service wrappers built on top of the communication layer. Provides a clean interface for each internal service without needing a live server.

**Key Classes:**

| Class                  | Base URL (Mock)    | Timeout |
|------------------------|--------------------|---------|
| `ServiceAPIWrapper`    | Base class         | Custom  |
| `UserServiceWrapper`   | `[UserService]`    | 5s      |
| `OrderServiceWrapper`  | `[OrderService]`   | 8s      |

**Available Operations:**

| Service  | Method         | Description          |
|----------|----------------|----------------------|
| User     | `get_user(id)` | Fetch user by ID     |
| User     | `create_user(data)` | Add new user    |
| User     | `list_users()` | List all users       |
| User     | `delete_user(id)` | Remove a user     |
| Order    | `get_order(id)` | Fetch order by ID   |
| Order    | `place_order(data)` | Create new order |
| Order    | `list_orders()` | List all orders     |
| Order    | `delete_order(id)` | Remove an order  |

**Mock Data:**

```python
MOCK_USERS = {
    1: {"id": 1, "name": "Alice", "email": "alice@example.com"},
    2: {"id": 2, "name": "Bob",   "email": "bob@example.com"},
    3: {"id": 3, "name": "Charlie", "email": "charlie@example.com"},
}

MOCK_ORDERS = {
    101: {"order_id": 101, "user_id": 1, "item": "Laptop",  "amount": 75000},
    102: {"order_id": 102, "user_id": 2, "item": "Phone",   "amount": 30000},
    103: {"order_id": 103, "user_id": 3, "item": "Tablet",  "amount": 45000},
}
```

---

### Code 3 — Request Abstraction Utilities

**File:** `code3_request_abstraction.py`

Provides a middleware pipeline with retry logic, timeout enforcement, and structured request/response data classes.

**Key Classes:**

| Class              | Purpose                                      |
|--------------------|----------------------------------------------|
| `ServiceRequest`   | Structured request with method, URL, headers |
| `ServiceResponse`  | Structured response with status, data, timing|
| `RequestAbstractor`| Middleware executor with retry logic         |

**ServiceRequest Fields:**

| Field     | Type   | Default | Description               |
|-----------|--------|---------|---------------------------|
| `method`  | str    | —       | HTTP method (GET/POST/...) |
| `url`     | str    | —       | Endpoint path             |
| `headers` | Dict   | `{}`    | Request headers           |
| `payload` | Dict   | `None`  | Request body              |
| `params`  | Dict   | `None`  | Query parameters          |
| `timeout` | int    | `5`     | Timeout in seconds        |
| `retries` | int    | `3`     | Max retry attempts        |

**Mock Endpoints Supported:**

| Method   | Endpoint       | Status |
|----------|----------------|--------|
| GET      | `/users/42`    | 200    |
| GET      | `/users/99`    | 200    |
| POST     | `/users`       | 201    |
| GET      | `/orders/10`   | 200    |
| POST     | `/orders`      | 201    |
| Any      | `/slow-service`| Timeout|

---

### Code 4 — Communication Middleware (Core)

**File:** `code4_middleware.py`

The most complete module — implements a full 6-layer middleware pipeline with caching, rate limiting, auth validation, and retry logic.

**Key Classes:**

| Class                    | Purpose                              |
|--------------------------|--------------------------------------|
| `CommunicationMiddleware`| Core middleware engine               |
| `ServiceRequest`         | Enriched request dataclass           |
| `ServiceResponse`        | Enriched response with cache/retry   |

**Middleware Pipeline (in order):**

| # | Middleware              | What It Does                             |
|---|-------------------------|------------------------------------------|
| 1 | `auth_middleware`       | Injects Bearer token, blocks bad tokens  |
| 2 | `logging_middleware`    | Logs method, URL, payload details        |
| 3 | `correlation_middleware`| Attaches unique UUID to each request     |
| 4 | `payload_middleware`    | Sets Content-Type for POST/PUT requests  |
| 5 | `rate_limit_middleware` | Max 5 requests per endpoint per 10s      |
| 6 | `cache_middleware`      | Returns cached GET response instantly    |

**Mock Endpoints:**

| Method   | Endpoint        | Status | Description             |
|----------|-----------------|--------|-------------------------|
| GET      | `/users/42`     | 200    | Fetch user Alice        |
| GET      | `/users/99`     | 200    | Fetch user Bob          |
| POST     | `/users`        | 201    | Create new user         |
| PUT      | `/users/42`     | 200    | Update user Alice       |
| DELETE   | `/users/42`     | 200    | Delete user 42          |
| GET      | `/orders/10`    | 200    | Fetch order             |
| POST     | `/orders`       | 201    | Place new order         |
| GET      | `/health`       | 200    | Health check            |
| GET      | `/restricted`   | 403    | Forbidden access        |
| GET      | `/server-error` | 500    | Internal server error   |
| GET      | `/slow-service` | —      | Simulates timeout       |

---

## How to Run

```bash
# Run Code 1 — Async Communication Layer
python code1_async_layer.py

# Run Code 2 — Internal API Wrappers (Mock)
python code2_api_wrappers.py

# Run Code 3 — Request Abstraction Utilities
python code3_request_abstraction.py

# Run Code 4 — Communication Middleware
python code4_middleware.py
```

---

## Test Scenarios

### Code 2 Tests

| # | Operation     | Expected Result              |
|---|---------------|------------------------------|
| 1 | List users    | Returns all 3 mock users     |
| 2 | Get user      | Returns Alice (id=1)         |
| 3 | Create user   | Adds Diana with new ID       |
| 4 | Delete user   | Removes Bob (id=2)           |
| 5 | List orders   | Returns all 3 mock orders    |
| 6 | Get order     | Returns Laptop order (101)   |
| 7 | Place order   | Creates Monitor order        |
| 8 | Delete order  | Removes Phone order (102)    |

### Code 3 Tests

| # | Test                  | Expected Result          |
|---|-----------------------|--------------------------|
| 1 | GET /users/42         | 200 Alice data           |
| 2 | POST /users           | 201 New user created     |
| 3 | PUT /users/42         | 200 Alice updated        |
| 4 | DELETE /users/42      | 200 Deleted message      |
| 5 | GET /orders/10        | 200 Laptop order         |
| 6 | GET /unknown          | 404 Not found            |
| 7 | GET /slow-service     | TimeoutError after retries |

### Code 4 Tests

| # | Test                  | Expected Result                  |
|---|-----------------------|----------------------------------|
| 1 | GET /users/42         | 200 success, data returned       |
| 2 | GET /users/42 again   | ⚡ Cache hit, instant response   |
| 3 | POST /users           | 201 user created                 |
| 4 | GET /restricted       | 403 Forbidden                    |
| 5 | GET /server-error     | 500 Internal Server Error        |
| 6 | Blocked token         | 401 Auth failure                 |
| 7 | GET /slow-service     | ❌ TimeoutError after retries    |
| 8 | GET /health           | 200 uptime ok                    |
| 9 | GET /unknown          | 404 Not found                    |

---

## Constraints & Edge Cases

| Constraint          | How It Is Handled                                     |
|---------------------|-------------------------------------------------------|
| Timeout             | `asyncio.wait_for()` enforces per-request timeout     |
| Retry on timeout    | Exponential backoff — waits `0.5 × attempt` seconds  |
| Blocked tokens      | `auth_middleware` raises `PermissionError` → 401      |
| Rate limiting       | Max 5 requests/10s per endpoint → 429 response        |
| Cache               | GET responses cached in memory, returned instantly    |
| 404 Unknown routes  | Returns graceful `{"error": "Endpoint not found"}`   |
| 403 / 500 errors    | Returned as `ServiceResponse` with `success=False`   |
| Missing payload     | `payload_middleware` skips Content-Type injection     |

---

## Deliverables & Acceptance Criteria

| Deliverable                      | Status | Location            |
|----------------------------------|--------|---------------------|
| Async communication layer        | ✅ Done | `code1_async_layer.py` |
| Internal API wrappers            | ✅ Done | `code2_api_wrappers.py` |
| Request abstraction utilities    | ✅ Done | `code3_request_abstraction.py` |
| Communication middleware         | ✅ Done | `code4_middleware.py` |
| Timeout handling                 | ✅ Done | All modules         |
| Retry logic with backoff         | ✅ Done | Code 3, Code 4      |
| Caching layer                    | ✅ Done | Code 4              |
| Rate limiting                    | ✅ Done | Code 4              |
| Mock mode (no server needed)     | ✅ Done | Code 2, 3, 4        |

---

## Mock Mode

All codes (2, 3, 4) are designed to run **without any live server**. Mock responses simulate:

- ✅ Successful responses (200, 201)
- ⚠️ Client errors (403, 404)
- ❌ Server errors (500)
- ⏳ Timeout scenarios
- ⚡ Cache hits
- 🚦 Rate limit breaches
- 🔒 Auth failures

To switch to a **real server**, replace `MockCommunicationLayer` / `mock_http_engine` with `aiohttp` HTTP calls and update the endpoint URLs accordingly.

---

> **Author:** Task 3 Implementation
> **Version:** 1.0.0
> **Last Updated:** May 2026
