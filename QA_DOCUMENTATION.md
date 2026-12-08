# QA Documentation — Kazakh Restaurant API & Web Application
This document outlines the manual testing strategy, API verification checklist, detailed functional/security test cases, and bug reports for the **Kazakh Restaurant Management System** (`kazakh-restaurant-backend`).

> **Postman Collections:** Executable API test collections covering authentication, menu CRUD, reviews, orders, and RBAC (`Kazakh_Menu_API_Final_Project.postman_collection.json` and `Final Project(Admin Promotion).postman_collection.json`) are available in the repository root.

---

## 1. API & Functional Testing Checklist

| ID | Module | Endpoint / Feature | Test Scenario | Expected Result | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **CHK-01** | Auth | `POST /api/auth/register` | Register a new user with valid `name`, `email`, and `password` | `201 Created`; returns JWT token and user object (password excluded) | Pass |
| **CHK-02** | Auth | `POST /api/auth/register` | Attempt registration with an already registered `email` | `400 Bad Request`; duplicate email error returned | Pass |
| **CHK-03** | Auth | `POST /api/auth/login` | Log in with valid credentials vs. wrong password | `200 OK` with JWT for valid input; `401 Unauthorized` for invalid credentials | Pass |
| **CHK-04** | Auth | `GET /api/auth/me` | Access current user profile without `Authorization` header | `401 Unauthorized`; access denied | Pass |
| **CHK-05** | Menu | `GET /api/menu-items` | Retrieve menu items with query filters (`?category=Main Courses&minPrice=1000&maxPrice=5000`) | `200 OK`; returns filtered JSON array matching criteria | Pass |
| **CHK-06** | Menu (RBAC) | `POST /api/menu-items` | Attempt to create a new dish using a regular `user` JWT token | `403 Forbidden`; `requireAdmin` middleware blocks request | Pass |
| **CHK-07** | Menu (RBAC) | `POST /api/menu-items` | Create a new dish (*Beshbarmak*, `3500` KZT) using an `admin` JWT token | `201 Created`; dish saved to MongoDB and returned in response | Pass |
| **CHK-08** | Menu | `POST /api/menu-items` | Boundary check: submit dish with negative price (`-100`) or 1-char name | `400 Bad Request`; Mongoose schema validation fails | Pass |
| **CHK-09** | Reviews | `POST /api/reviews` | Submit a review (`rating: 5`) for a dish as an authenticated user | `201 Created`; review linked to `user` and `menuItem` ObjectIds | Pass |
| **CHK-10** | Reviews | `POST /api/reviews` | Submit a second review for the **same dish** by the **same user** | `400 Bad Request`; unique compound index enforces one review per dish per user | Pass |
| **CHK-11** | Reviews | `PUT /api/reviews/:id` | Attempt to update another user's review using a non-admin token | `403 Forbidden`; ownership check blocks modification | Pass |
| **CHK-12** | Orders | `POST /api/orders` | Create an order with multiple items and quantities | `201 Created`; `totalAmount` auto-calculated; item price snapshot stored | Pass |
| **CHK-13** | Orders | `GET /api/orders` | Fetch orders as `user` vs. `admin` | `user` receives only own orders; `admin` receives all system orders | Pass |
| **CHK-14** | Orders | `PUT /api/orders/:id` | Update order status (`pending` → `confirmed`) as `admin` vs. `user` | `200 OK` for `admin`; `403 Forbidden` for `user` | Pass |
| **CHK-15** | Admin | `POST /api/admin/promote` | Promote regular user (`user2@test.com`) to `admin` role | `200 OK`; user role updated to `admin` in database | Pass |

---

## 2. Detailed Test Cases

### TC-01: Role-Based Access Control (RBAC) Enforcement on Menu CRUD
* **Priority:** High
* **Preconditions:** 
  * Two registered accounts exist: `user@test.com` (`role: "user"`) and `admin@test.com` (`role: "admin"`).
  * Valid JWT tokens are obtained via `POST /api/auth/login` for both accounts.
* **Test Steps:**
  1. Send `POST /api/menu-items` with header `Authorization: Bearer <user_token>` and valid dish payload (`name: "Kazy"`, `description: "Traditional horse meat delicacy"`, `price: 3500`, `category: "Main Courses"`).
  2. Verify the HTTP status code and response message.
  3. Repeat the exact same `POST /api/menu-items` request with header `Authorization: Bearer <admin_token>`.
  4. Send `GET /api/menu-items` without any `Authorization` header.
* **Expected Result:**
  * Step 1 returns `403 Forbidden` (regular user cannot modify menu).
  * Step 3 returns `201 Created` with the newly created dish object and `_id`.
  * Step 4 returns `200 OK` including the newly added dish (public read access).
* **Actual Result:** Behaved as expected; `authenticate` and `requireAdmin` middlewares properly enforce RBAC boundaries.
* **Status:** Pass

### TC-02: Order Price Snapshot Integrity
* **Priority:** High
* **Preconditions:** 
  * A menu item exists with `price: 3500` KZT.
  * Authenticated user places an order for `quantity: 2` of this dish (`totalAmount: 7000` KZT).
* **Test Steps:**
  1. Log in as `admin` and send `PUT /api/menu-items/<menu_item_id>` updating `price` from `3500` to `4500`.
  2. Retrieve the previously placed order via `GET /api/orders/<order_id>`.
  3. Inspect `items[0].price` and `totalAmount` in the returned order JSON.
* **Expected Result:** The historical order retains the original snapshot price (`3500` KZT) and `totalAmount` (`7000` KZT), unaffected by subsequent menu price updates.
* **Actual Result:** Price snapshot preserved accurately in the `Order` document.
* **Status:** Pass

### TC-03: Boundary Value Analysis on Schema Validation
* **Priority:** Medium
* **Preconditions:** Valid `admin` and `user` JWT tokens are available.
* **Test Steps:**
  1. Send `POST /api/menu-items` (Admin) with `name: "A"` (1 character; minimum required is 2).
  2. Send `POST /api/menu-items` (Admin) with `price: -1` (minimum allowed is 0).
  3. Send two separate `POST /api/reviews` requests (User): one with `rating: 6` and another with `rating: 0` (allowed range is 1–5).
  4. Send `POST /api/reviews` (User) with `comment: "Good"` (4 characters; minimum required is 5).
* **Expected Result:** All 5 requests are rejected with `400 Bad Request` and descriptive Mongoose validation error messages.
* **Actual Result:** Boundary violations caught cleanly before database insertion.
* **Status:** Pass

---

## 3. Bug Reports

### BUG-01: Empty Items Array Accepted on Order Creation
* **Severity:** Major
* **Priority:** High
* **Environment:** Node.js / Express API (Postman v11, Render Deployment)
* **Steps to Reproduce:**
  1. Authenticate as a regular user via `POST /api/auth/login`.
  2. Send `POST /api/orders` with header `Authorization: Bearer <user_token>` and body `{"items": []}`.
* **Actual Result:** API returns `201 Created` and saves an order record with an empty `items` array and `totalAmount: 0`.
* **Expected Result:** API should reject empty order payloads with `400 Bad Request` (`"Order must contain at least one item"`).
* **Status:** Fixed (Added array length validation in `orderController.js`)

### BUG-02: Orphaned Reviews Remain After MenuItem Deletion
* **Severity:** Minor
* **Priority:** Low
* **Environment:** Node.js / Express + MongoDB Atlas
* **Steps to Reproduce:**
  1. Create a dish and submit a review for it via `POST /api/reviews`.
  2. Delete the dish as Admin via `DELETE /api/menu-items/:id`.
  3. Fetch all reviews via `GET /api/reviews`.
* **Actual Result:** The review associated with the deleted dish remains in the collection with `menuItem: null` upon population.
* **Expected Result:** Deleting a menu item should either cascade-delete associated reviews or handle `null` references gracefully in the UI.
* **Status:** Known Limitation (Documented in `README.md` under Database Schema Relationships)
