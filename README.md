# First REST API Spring

A Spring Boot RESTful web service for managing products, developed as **Task 2** for the Java / Spring Framework course at **Vistula University**.

## Technologies Used
- **Java** & **Spring Boot 4.0.10**
- **Spring Web** (REST Controllers & JSON serialization)
- **Spring Data JPA** & **Hibernate**
- **H2 In-Memory Database** (`jdbc:h2:mem:testdb`)
- **SpringDoc OpenAPI (Swagger UI)**
- **Maven**

## Project Architecture
The project follows a layered architecture under `pl.edu.vistula.firstrestapispring`:
- `product.api` — `ProductController` exposing REST endpoints (`/api/v1/products`) and DTOs (`request` / `response`)
- `product.domain` — `Product` JPA entity mapped to the `products` table
- `product.repository` — `ProductRepository` extending `JpaRepository`
- `product.service` — `ProductService` containing CRUD business logic
- `product.support` — `ProductMapper`, `ProductExceptionSupplier`, `ProductExceptionAdvisor` (`@ControllerAdvice` for `404 Not Found` handling)
- `shared.api.response` — `ErrorMessageResponse` for standardized error payloads

## API Endpoints

| HTTP Method | Endpoint | Description | Success Status |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/v1/products` | Create a new product | `201 Created` |
| `GET` | `/api/v1/products` | Retrieve all products | `200 OK` |
| `GET` | `/api/v1/products/{id}` | Retrieve a product by ID | `200 OK` / `404 Not Found` |
| `PUT` | `/api/v1/products/{id}` | Update an existing product | `200 OK` / `404 Not Found` |
| `DELETE` | `/api/v1/products/{id}` | Delete a product by ID | `204 No Content` / `404 Not Found` |

## How to Run
1. Clone the repository:
   ```bash
   git clone [https://github.com/DanyloH7/first-rest-api-spring.git](https://github.com/DanyloH7/first-rest-api-spring.git)
   Open the project in IntelliJ IDEA via pom.xml and run FirstRestApiSpringApplication.
   ```

Access the interfaces in your browser:

Swagger UI: http://localhost:8080/swagger-ui/index.html

H2 Console: http://localhost:8080/console/ (JDBC URL: jdbc:h2:mem:testdb, User: sa, Password: empty)

Use Cases & Testing Screenshots
### 1. Update Product (PUT /api/v1/products/{id}) 

<img width="1470" height="956" alt="Знімок екрана 2026-11-27 о 16 15 48" src="https://github.com/user-attachments/assets/ace9b5de-e9ab-4170-affe-adcf8004d355" />
<img width="1470" height="956" alt="Знімок екрана 2026-11-27 о 16 15 22" src="https://github.com/user-attachments/assets/bd374bf5-6c55-4be1-8fae-192d9c163aef" />
### 2. Find Product by ID (GET /api/v1/products/{id} — 200 OK)
<img width="1470" height="956" alt="Знімок екрана 2026-11-27 о 16 16 36" src="https://github.com/user-attachments/assets/3d3da447-58ae-4c6a-8333-904f227004c8" />

### 3. Find Product by ID (GET /api/v1/products/{id} — 200 OK)
<img width="1470" height="956" alt="Знімок екрана 2026-11-27 о 16 16 48" src="https://github.com/user-attachments/assets/bfb81e61-4b6c-4c4a-a313-57c90471135c" />

### 4. Handle Non-Existent Product (GET /api/v1/products/99 — 404 Not Found)
<img width="1470" height="956" alt="Знімок екрана 2026-11-27 о 16 17 43" src="https://github.com/user-attachments/assets/683ccf00-f860-4314-8900-c75f624bf9ff" />

### 5. Retrieve All Products (GET /api/v1/products)
<img width="1470" height="956" alt="Знімок екрана 2026-11-27 о 16 17 43" src="https://github.com/user-attachments/assets/3c0d8069-0856-461d-a964-f737e3e15f67" />

6. Database Verification in H2 Console (SELECT * FROM PRODUCTS)
<img width="1470" height="956" alt="Знімок екрана 2026-11-27 о 16 18 14" src="https://github.com/user-attachments/assets/623d5670-deab-4757-9be7-76ca4517db39" />

