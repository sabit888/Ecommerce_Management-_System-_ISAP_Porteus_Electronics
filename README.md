# Online E-Commerce System — Spring Boot (REST API + Thymeleaf UI)

Spring Boot implementation of the OOAD project report (`ISAP_OOAD_Project_Report.docx`).
Every entity, relationship and use case from the report's class/sequence/collaboration
diagrams is implemented here as real, runnable code — **both** as a REST API (for
Postman/mobile/etc.) **and** as a browser-based UI (Thymeleaf), sharing the same
database, services and login.

- Java 17, Spring Boot 3.2.5, Spring Data JPA, Spring Security, Thymeleaf, H2 (in-memory)
- Layered architecture: `controller` / `web` (Presentation) → `service` (Business Logic)
  → `repository` (Data Access) → `model` (Domain), as described in Task 5.1 of the report.

---

## 1. VS Code Setup (one-time)

1. Install **Java 17 (or newer) JDK** — check with `java -version` in a terminal.
2. In VS Code, install:
   - **Extension Pack for Java** (Microsoft)
   - **Spring Boot Extension Pack** (VMware / Microsoft)
3. Open this folder (`ecommerce-backend`) in VS Code: `File → Open Folder…`
4. VS Code detects `pom.xml` and auto-imports the Maven project. Wait for
   "Java: Building workspace" to finish.
5. **First run needs internet** so Maven can download dependencies (Spring Boot,
   JPA, Security, Thymeleaf, H2, Lombok, etc.) and the wrapper needs internet the
   very first time to fetch the actual Maven distribution too (see below).

> **Lombok note:** if `@Getter`/`@Setter`/etc. show red squiggly lines, run
> `Java: Clean Java Language Server Workspace` from the Command Palette.

---

## 2. Run the project

**Option A — Terminal (uses the included Maven Wrapper, no local Maven install needed):**
```bash
./mvnw spring-boot:run        # macOS/Linux
mvnw.cmd spring-boot:run      # Windows
```
The first time you run `mvnw`, it downloads Maven itself + your dependencies —
needs internet, only happens once.

**Option B — Spring Boot Dashboard:** Spring icon in the sidebar → `ecommerce-backend` → ▶ Run.

**Option C — Run/Debug directly:** open `EcommerceApplication.java` → click "Run"
above `main()`, or press `F5` (`.vscode/launch.json` is already set up).

App starts on **http://localhost:8080**. On every startup it seeds:
- Admin login: `admin@ecommerce.com` / `admin123`
- 2 categories (Electronics, Accessories) + 3 sample products with stock

---

## 3. Using the Browser UI (Thymeleaf)

Open **http://localhost:8080** in a browser:

| Page | URL | Notes |
|---|---|---|
| Home / Browse products | `/` | search box, product grid |
| Product detail | `/products/{id}` | reviews, add-to-cart, write review |
| Register | `/register` | creates a Customer |
| Login | `/login` | form login (session-based) |
| Cart | `/cart` | requires login |
| Checkout | `/checkout` | places the order (runs the full Order flow) |
| My Orders | `/orders`, `/orders/{id}` | history + track/cancel |
| Admin — products | `/admin/products`, `/admin/products/add` | requires ADMIN role |
| Admin — orders | `/admin/orders` | mark shipped/delivered |

Login with the seeded admin (`admin@ecommerce.com` / `admin123`) to see the Admin Panel link in the navbar.

---

## 4. Using the REST API

Same backend, same database — REST endpoints are unchanged and live under `/api/**`,
authenticated separately via **HTTP Basic** (not the browser session).

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| POST | `/api/auth/register` | Public | Register a new customer |
| GET | `/api/products` | Public | List/search products (`?search=`, `?categoryId=`) |
| GET | `/api/products/{id}` | Public | Product detail |
| GET | `/api/categories` | Public | List categories |
| GET | `/api/reviews/product/{productId}` | Public | Reviews for a product |
| GET | `/api/cart` | Customer (Basic) | View my cart |
| POST | `/api/cart/items` | Customer (Basic) | Add item `{productId, quantity}` |
| DELETE | `/api/cart/items/{cartItemId}` | Customer (Basic) | Remove item |
| POST | `/api/orders` | Customer (Basic) | Place order `{shippingAddress, paymentMethod}` |
| GET | `/api/orders` | Customer (Basic) | Order history |
| GET | `/api/orders/{id}` | Customer (Basic) | Track order |
| POST | `/api/orders/{id}/cancel` | Customer (Basic) | Cancel order |
| POST | `/api/reviews` | Customer (Basic) | Submit review |
| POST | `/api/admin/categories?name=` | Admin (Basic) | Add category |
| POST/PUT/DELETE | `/api/admin/products/**` | Admin (Basic) | Manage products |
| GET | `/api/admin/orders` | Admin (Basic) | View all orders |
| POST | `/api/admin/orders/{id}/ship` \| `/deliver` | Admin (Basic) | Update order status |

```bash
curl -X POST http://localhost:8080/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"name":"Rafiul Islam","email":"rafiul@test.com","password":"pass123","address":"Mirpur, Dhaka","phone":"01711000000"}'

curl -X POST http://localhost:8080/api/cart/items -u rafiul@test.com:pass123 \
  -H "Content-Type: application/json" -d '{"productId":1,"quantity":2}'

curl -X POST http://localhost:8080/api/orders -u rafiul@test.com:pass123 \
  -H "Content-Type: application/json" \
  -d '{"shippingAddress":"House 12, Road 4, Mirpur, Dhaka","paymentMethod":"CARD"}'
```

**How the two auth modes coexist:** `SecurityConfig` defines two filter chains —
`/api/**` uses stateless HTTP Basic; every other path uses classic session +
form login (`/login`). Both read from the same `CustomUserDetailsService`, so a
Customer/Admin's email+password works identically in curl/Postman and in the browser.

---

## 5. Database

H2 in-memory by default — zero setup, resets every restart.
- Console: http://localhost:8080/h2-console — JDBC URL `jdbc:h2:mem:ecommercedb`, user `sa`, no password

**To switch to MySQL:** uncomment `mysql-connector-j` in `pom.xml`, then follow the
commented block in `src/main/resources/application.properties`.

---

## 6. Project structure

```
ecommerce-backend/
├── mvnw, mvnw.cmd, .mvn/wrapper/     Maven Wrapper (no local Maven install needed)
├── .vscode/                          launch.json + settings.json for VS Code
├── pom.xml
└── src/main/
    ├── java/com/dip/ecommerce/
    │   ├── model/        Domain classes (renamed from "entity"): User, Customer,
    │   │                  Admin, Product, Category, Cart, CartItem, Order,
    │   │                  OrderItem, Payment, Inventory, Delivery, Invoice, Review
    │   ├── repository/    Spring Data JPA repositories
    │   ├── service/        Business logic interfaces + impl/
    │   ├── controller/    REST controllers (/api/**, JSON, HTTP Basic)
    │   ├── web/            Thymeleaf view controllers (HTML pages, form login)
    │   ├── dto/            Request/response objects
    │   ├── config/         SecurityConfig (dual filter chains), CustomUserDetailsService, DataSeeder
    │   └── exception/      Centralized error handling
    └── resources/
        ├── templates/       Thymeleaf pages (index, cart, checkout, orders, ...)
        │   ├── admin/       productlist.html, addproduct.html, orders.html
        │   └── fragments/   layout.html (shared navbar/footer)
        ├── static/css/      style.css
        └── application.properties
```

## 7. Suggested next steps

- Swap HTTP Basic (API) for JWT if you need stateless mobile-app auth
- Re-enable CSRF for the web forms (`_csrf` hidden field) before any real deployment
- Add pagination to `GET /api/products` and the `/` product grid
- Add an admin sales-report page/endpoint (aggregate `OrderRepository` data)
- Write unit tests for `OrderServiceImpl.placeOrder()` (the most important flow)
