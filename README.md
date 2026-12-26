# Xanh Mart — Supermarket Management System (Backend)

A modular **Java 17** RESTful backend for mini-supermarket / convenience store operations (**Xanh Mart**), built with **pure Jakarta Servlet 6.0**, **Hibernate ORM 6.5 (JPA)**, **PostgreSQL**, **HikariCP**, **JWT + RBAC security**, **VNPay QR payments (HMAC-SHA512)**, **Apache POI Excel reporting**, and **Docker**.

> 📄 Full 107-page Software Requirements Specification (SRS), personas, IEEE 829 test cases, and QA bug analysis: **[docs/SRS.pdf](docs/SRS.pdf)**

---

## Why This Project Exists (Pain Points Solved)

Small and medium convenience stores relying on manual logs or disconnected legacy POS tools face four recurring operational failures:

| Operational Pain Point | Engineering Solution |
| --- | --- |
| **Inventory drift & stock loss** from unlinked sales and receiving logs | Layered **3-tier modular backend** (12 modules, 16 JPA entities) with **ACID database transactions** keeping invoices, stock deduction, cancellations, returns, and loyalty points consistent. |
| **Inconsistent access checks & credential exposure** across internal APIs | Centralized **`SecurityMiddleware`** verifying **Bearer JWT Access Tokens**, **RBAC per route**, **`jBCrypt`** password hashing, and **`HttpOnly; Secure; SameSite=Strict`** refresh-token cookie flow to mitigate XSS. |
| **Tampered payment callbacks & manual reconciliation errors** | **VNPay QR** checkout and **IPN webhook** signed/verified with **HMAC-SHA512**, plus automated **`.xlsx` revenue exports** via **Apache POI**. |
| **Connection exhaustion & *"works on my machine"* deployments** | **`HikariCP`** connection pooling with multi-DBMS JDBC support (**PostgreSQL** & **SQL Server**), externalized env vars, and a **multi-stage `Dockerfile`** (Maven → Tomcat 10.1) for reproducible cloud deployment on **Microsoft Azure** and Render. |

---

## Tech Stack

- **Language & Runtime:** Java 17, Jakarta Servlet API 6.0, Apache Tomcat 10.1
- **Persistence & Pooling:** Hibernate Core 6.5.0 (JPA 3.0), HikariCP 5.1.0, PostgreSQL JDBC 42.7.8 (tested with PostgreSQL 16 / Neon), Microsoft SQL Server JDBC 12.6.1
- **Security:** JJWT 0.12.5 (`jjwt-api`, `jjwt-impl`, `jjwt-jackson`), `jBCrypt` 0.4, centralized `SecurityMiddleware` & `CorsFilter`
- **Serialization & Integrations:** Google Gson 2.10.1, VNPay Payment Gateway (HMAC-SHA512), Apache POI (`poi-ooxml` 5.2.5)
- **Configuration & Build:** Apache Maven 3.9 (`war` packaging), `dotenv-java` 3.2.0
- **Testing:** JUnit 5.10.2, Mockito 5.11.0 (Surefire 3.2.5)
- **Containerization & Cloud:** Docker (multi-stage build), Microsoft Azure, Render (`render.yaml`)

> *Note:* Building directly on **Jakarta Servlet** instead of Spring Boot was an intentional academic decision to master the full HTTP request lifecycle, filter chains, JPA `EntityManager` management, and connection pooling under the hood.

---

## Architecture & Project Structure

Requests pass through `CorsFilter` → `SecurityMiddleware` (JWT + RBAC) → Feature Controller → Service (business logic & transactions) → Repository (JPA/Hibernate) → Database via HikariCP.

```text
market/
├── Dockerfile                                        # Multi-stage build (Maven 3.9 -> Tomcat 10.1 JDK 17)
├── render.yaml                                       # Render web-service blueprint
├── docs/
│   ├── SRS.pdf                                       # Full 107-page SRS & IEEE 829 QA report
│   ├── ERD.jpg                                       # Entity-Relationship Diagram
│   ├── class_diagram.jpg                             # Class Diagram
│   ├── Authentication_Flow.png                       # Login / Refresh / Logout flow
│   ├── Checkout_Invoice_Creation.png                 # Invoice & transaction flow
│   ├── Payment_Webhook_IPN.png                       # VNPay IPN webhook flow
│   ├── Purchase_Receipt.png                          # Receiving / stock-in flow
│   └── Return_Receipt.png                            # Return & refund flow
└── QuanLySieuThi/
    ├── pom.xml
    └── src/
        ├── main/
        │   ├── java/com/mycompany/quanlysieuthi/
        │   │   ├── config/                           # CorsFilter, DatabaseConfig, JpaUtil
        │   │   ├── middleware/                       # SecurityMiddleware (JWT + RBAC)
        │   │   ├── common/                           # Shared helpers / base components
        │   │   ├── entity/                           # 16 JPA entity classes
        │   │   ├── util/                             # JwtUtil, PasswordUtil, CookieUtil, VnPayUtil, PageMeta, etc.
        │   │   └── modules/                          # 12 domain modules (Controller/Service/Repository/DTO)
        │   │       ├── auth/
        │   │       ├── category/
        │   │       ├── customer/
        │   │       ├── disposalreceipt/
        │   │       ├── employee/
        │   │       ├── feedback/
        │   │       ├── invoice/
        │   │       ├── payment/
        │   │       ├── product/
        │   │       ├── purchasereceipt/
        │   │       ├── report/                       # Includes RevenueRepository & ReportExcelExporter
        │   │       └── returnreceipt/
        │   ├── resources/META-INF/persistence.xml    # Persistence unit: SupermarketPU
        │   └── webapp/WEB-INF/web.xml                # Filter mappings (CorsFilter, SecurityMiddleware)
        └── test/java/com/mycompany/quanlysieuthi/modules/
            ├── invoice/InvoiceServiceTest.java       # 20 unit tests
            ├── product/ProductServiceTest.java       # 19 unit tests
            ├── purchasereceipt/PurchaseReceiptServiceTest.java  # 22 unit tests
            └── returnreceipt/ReturnReceiptServiceTest.java      # 23 unit tests
```

---

## Roles & API Overview (RBAC)

Three roles are enforced by `SecurityMiddleware` (`HTTP 401` on missing/invalid Bearer JWT, `HTTP 403` on insufficient permissions):

- **`STORE_OWNER`** — Full administrative access across employees, categories, reports, feedback, inventory, and sales.
- **`CASHIER`** — Counter sales, customers, invoices, returns, and payments.
- **`INVENTORY_MANAGER`** — Stock receiving, disposal, inventory audits, and stock reports.

| Module | Base Route(s) | Methods | Access Policy (`SecurityMiddleware`) |
| --- | --- | --- | --- |
| **Auth** | `/api/auth/*` (`/login`, `/logout`, `/refresh`) | `POST` | Public |
| **Category** | `/api/category`, `/api/categories` (`/*`) | `GET`, `POST`, `PUT`, `DELETE` | `GET`: Any authenticated role; mutations: `STORE_OWNER` only |
| **Product** | `/api/product` (`/*`, `/low-stock/alerts`) | `GET`, `PUT` | Authenticated roles |
| **Customer** | `/api/customer` (`/*`) | `GET`, `POST` | `STORE_OWNER`, `CASHIER` |
| **Employee** | `/api/employee`, `/api/employees` (`/*`) | `GET`, `POST`, `PUT`, `DELETE` | `STORE_OWNER` (self-profile `GET /:id` allowed) |
| **Invoice** | `/api/invoice` (`/*`) | `GET`, `POST`, `DELETE` | Authenticated roles |
| **Payment** | `/api/payment` (`/process`, `/cashier`, `/history/`, `/transactions`, `/summary`, `/vnpay-return`, `/vnpay-ipn`) | `GET`, `POST` | `STORE_OWNER`, `CASHIER`; `vnpay-return` & `vnpay-ipn` are public callbacks |
| **Purchase Receipt** | `/api/purchase-receipt` (`/*`) | `GET`, `POST` | `STORE_OWNER`, `INVENTORY_MANAGER` |
| **Return Receipt** | `/api/return-receipt` (`/*`) | `GET`, `POST` | Authenticated roles |
| **Disposal Receipt** | `/api/disposal-receipt` (`/*`) | `GET`, `POST` | Authenticated roles |
| **Report** | `/api/report` (`/revenue`, `/stock-discrepancy`, `/excel`, `/export-excel`) | `GET`, `POST` | `STORE_OWNER`, `INVENTORY_MANAGER` |
| **Feedback** | `/api/feedback` (`/*`) | `POST`, `GET` | `POST`: Public; `GET`: `STORE_OWNER` only |

---

## System Diagrams

| Entity-Relationship Diagram | Class Diagram |
| --- | --- |
| ![ERD](docs/ERD.jpg) | ![Class Diagram](docs/class_diagram.jpg) |

| Authentication Flow | Checkout & Invoice Creation |
| --- | --- |
| ![Authentication Flow](docs/Authentication_Flow.png) | ![Checkout Invoice Flow](docs/Checkout_Invoice_Creation.png) |

| VNPay Payment Webhook (IPN) | Purchase Receipt | Return Receipt |
| --- | --- | --- |
| ![Payment Webhook IPN](docs/Payment_Webhook_IPN.png) | ![Purchase Receipt](docs/Purchase_Receipt.png) | ![Return Receipt](docs/Return_Receipt.png) |

---

## Environment Configuration

Create a `.env` file inside `QuanLySieuThi/` (alongside `pom.xml`) — **never commit `.env` to Git** — or provide the same keys as OS/container environment variables (`DatabaseConfig` checks `System.getenv` → `System.getProperty` → `.env` on classpath):

```env
# Database (required — PostgreSQL or SQL Server JDBC URL)
DATABASE_URL=jdbc:postgresql://localhost:5432/quan_ly_sieu_thi
DATABASE_USERNAME=postgres
DATABASE_PASSWORD=your_password

# Runtime port (used by Docker / cloud hosts)
PORT=8080

# VNPay integration (optional overrides for sandbox/production)
VNP_TMN_CODE=your_tmn_code
VNP_HASH_SECRET=your_hash_secret
VNP_URL=https://sandbox.vnpayment.vn/paymentv2/vpcpay.html
VNP_RETURN_URL=https://your-backend-host/api/payment/vnpay-return
FRONTEND_URL=https://your-frontend-host
```

---

## Getting Started

### Option 1 — Run Locally with Maven & Tomcat 10.1+

**Prerequisites:** JDK 17, Apache Maven 3.9+, Apache Tomcat 10.1+, PostgreSQL (or SQL Server).

```bash
git clone https://github.com/taichi2006/market.git
cd market/QuanLySieuThi

# Build WAR package (runs compilation and packaging)
mvn clean package -DskipTests
```

Deploy `target/QuanLySieuThi-1.0-SNAPSHOT.war` to **Apache Tomcat 10.1+** (or run directly from IntelliJ IDEA / NetBeans with a Tomcat 10 Run Configuration).

### Option 2 — Run with Docker (Multi-stage Build)

From the repository root (`market/`):

```bash
docker build -t quanlysieuthi-be .
docker run --rm -p 8080:8080 \
  -e DATABASE_URL="jdbc:postgresql://host.docker.internal:5432/quan_ly_sieu_thi" \
  -e DATABASE_USERNAME="postgres" \
  -e DATABASE_PASSWORD="your_password" \
  quanlysieuthi-be
```

The container deploys both `/` (`ROOT.war`) and `/QuanLySieuThi` (`QuanLySieuThi.war`) and dynamically binds Tomcat to `${PORT}` (default `8080`), ready for **Microsoft Azure App Service / Container Apps** or **Render** (via [`render.yaml`](render.yaml)).

---

## Testing & QA Summary

### Automated Unit Tests (JUnit 5 + Mockito)

**84 unit tests** across 4 core business services:

```bash
cd QuanLySieuThi
mvn test
```

| Test Class | Test Cases |
| --- | :---: |
| `InvoiceServiceTest` | 20 |
| `ProductServiceTest` | 19 |
| `PurchaseReceiptServiceTest` | 22 |
| `ReturnReceiptServiceTest` | 23 |
| **Total** | **84** |

### System Test Report (IEEE 829 — from [docs/SRS.pdf](docs/SRS.pdf))

- **Executed:** 36 test cases across Happy Path, Boundary Value, Negative, and Alternative flows
- **Result:** **34 PASS / 2 FAIL (94.4% pass rate)**
- **Documented Defects & Root-Cause Fixes:**
  - **`BUG-N1-001` (Critical — `TC-06-01`):** Creating a purchase receipt for an existing product inserted a new `Product` record instead of accumulating stock quantity → fix: branch on `productId` (`em.find` + `em.merge` vs `em.persist`).
  - **`BUG-N1-002` (High — `TC-06-05`):** `supplier_name` exceeding 20 characters threw PostgreSQL `PSQLException` (`HTTP 500`) → fix: validate length in `PurchaseReceiptService` and widen `VARCHAR(20)` to `VARCHAR(100)`.

---

## Known Limitations & Roadmap

- Fix `BUG-N1-001` & `BUG-N1-002` identified in the SRS test report.
- Add pessimistic/optimistic locking checks for high-concurrency low-stock checkouts.
- Expand automated **expiry-date alerts** (batches expiring within 30 days) alongside low-stock alerts (`/api/product/low-stock/alerts`).
- Migrate/compare architecture with **Spring Boot** & add CI/CD pipeline automation.
- Future analytics: demand forecasting and market-basket cross-selling recommendations.

---

## Authors & Course Info

- **Group 7** — Software Engineering / Web Programming Project (Instructor: **MSc. Võ Quang Phúc**)
- **Repository:** [github.com/taichi2006/market](https://github.com/taichi2006/market)
- **Full Specification:** [docs/SRS.pdf](docs/SRS.pdf)
