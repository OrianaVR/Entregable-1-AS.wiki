## 1. Logo
<img width="800" height="800" alt="logo_lume" src="https://github.com/user-attachments/assets/840f68ee-c911-48a1-8aab-66cf5938e83f" />

***

## 2. Defined verbal model

# LUMÉ — Project Overview

## What the project consists of

**LUMÉ** is a platform for a **skincare products** store, built in **Laravel**. It's a full web application covering the typical online store lifecycle: a customer can register, browse the catalog of products organized by category, add items to a cart, place an order with a delivery address and date, pay for it, receive a PDF receipt, and leave reviews on products they've purchased. On the administrative side, there's a panel where staff manage users, categories, products, and the status of orders and payments.

## Project Scope

### In scope

**Identity and access management**
- User registration and login.
- Role-based access control (customer / admin) via middleware.
- Profile management (users edit their own data).

**Catalog and browsing**
- Products with name, brand, price, description, stock, and image.
- Product categories.
- Public catalog view and individual product pages.

**Cart and purchasing**
- Session-based shopping cart (add/remove products, respecting available stock).
- Checkout with validation of address, order state, and delivery date.
- Order creation along with its line items, with corresponding inventory deduction.

**Payments**
- Recording of payment method and status (pending, confirmed, rejected).
- Admin confirmation/rejection of payments.
- PDF receipt generation.

**Reviews**
- Authenticated users can rate and comment on products in the catalog.
- Moderation: the review's author or an admin can delete it.

**Admin panel**
- CRUD for users, categories, products.
- Order listing and tracking.

**Internationalization**
- Multi-language support (English/Spanish) across several sections of the interface.

## Actors Involved

| Actor | Role in the system |
|---|---|
| **Guest / visitor** | Browses the public catalog, views products and informational pages (home, "about us", contact) without needing an account. |
| **Customer (authenticated user)** | Registers, manages their profile, adds products to the cart, places orders, views their order history, pays and downloads their receipt, and writes product reviews. |
| **Administrator** | Manages the catalog (products and categories), manages users, reviews and confirms/rejects payments, and oversees the overall status of orders. |
| **Development team** | Builds the system feature-by-feature (git feature branches), each member responsible for one "class"/module (login, order, review, payment, store integration), following a shared Laravel coding standard. |

## Benefits of the Proposal

- **For the business (LUMÉ brand):** having its own digital sales channel with centralized inventory, order, and payment management — without depending on a third-party marketplace — giving full control over brand experience and customer data.
- **For customers:** a simple, self-contained purchase flow (browse → cart → checkout → payment → receipt), access to their order history, and the ability to make informed decisions via other buyers' reviews before purchasing.
- **For the academic/technical team:** the project serves as a real-world case study of disciplined Laravel architecture — with strict separation of concerns (routes ↔ controllers ↔ FormRequests ↔ models), dependency inversion (the `ImageStorage` interface for image storage is a good example), and a collaborative feature-branch workflow.

***

## 3. Class diagram

<img width="1000" height="900" alt="LUMÉ_Store" src="https://github.com/user-attachments/assets/eb472244-867e-4631-8084-b06086db61a5" />

[Link of class diagram](https://lucid.app/lucidspark/3cc210e5-78fd-44b9-a920-b9f49bcaf92c/edit?viewport_loc=-2367%2C-660%2C4689%2C2331%2C0_0&invitationId=inv_260a2e95-1be9-49a7-9d78-ddf00e50f12b)

***

## 4. Architecture diagram

<img width="2000" height="1000" alt="LUMEdiagram" src="https://github.com/user-attachments/assets/7017b8d3-6e10-4d88-8dfe-8e3e5fd2a68d" />
