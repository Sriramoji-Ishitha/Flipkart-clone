# Flipkart Clone (React + Spring Boot + MySQL)

## Stack
- Frontend: HTML, CSS, JavaScript, React.js (Vite)
- Backend: Java 27, Spring Boot 3.5.x, Maven 3.9.16, Spring Data JPA, Spring Security (JWT)
- Database: MySQL on port 3307

## Project structure
```
flipkart-clone/
├── backend/
│   ├── pom.xml
│   └── src/main/
│       ├── resources/application.properties
│       └── java/com/flipkartclone/
│           ├── FlipkartCloneApplication.java
│           ├── config/       SecurityConfig, DataSeeder
│           ├── security/     JwtUtil, JwtAuthFilter, CustomUserDetailsService
│           ├── entity/       User, Role, Category, Product, CartItem, Order, OrderItem, OrderStatus
│           ├── repository/   User, Category, Product, CartItem, Order repositories
│           ├── dto/          request/response records
│           ├── service/      AuthService, ProductService, CartService, OrderService
│           ├── controller/   AuthController, ProductController, CartController, OrderController
│           └── exception/    ApiException, GlobalExceptionHandler
└── frontend/
    ├── package.json, vite.config.js, index.html
    └── src/
        ├── main.jsx, App.jsx, index.css
        ├── api/client.js
        ├── context/      AuthContext, CartContext, ToastContext
        ├── components/   Navbar, CategoryStrip, ProductCard, Rating, ProtectedRoute, Footer
        ├── pages/        Home, Products, ProductDetail, Cart, Checkout, Orders, Login, Register, NotFound
        └── utils/format.js
```

## Run it
1. Start MySQL on port **3307** (user `root`, password `root1234`). The database `flipkart_clone` is created automatically.
2. Backend:
   ```
   cd backend
   mvn spring-boot:run
   ```
   API runs on http://localhost:8080. Demo data and users are seeded on first start.
3. Frontend:
   ```
   cd frontend
   npm install
   npm run dev
   ```
   Open http://localhost:5173 (Vite proxies `/api` to the backend).

Override DB credentials with env vars `DB_USERNAME`, `DB_PASSWORD`, and set `JWT_SECRET` (32+ chars) for real use.

## Demo logins
- User: demo@flipkart.com / Demo@123
- Admin: admin@flipkart.com / Admin@123

## REST API
| Method | Path | Auth |
|---|---|---|
| POST | /api/auth/register, /api/auth/login | public |
| GET | /api/auth/me | user |
| GET | /api/products?q=&categoryId=&minRating=&maxPrice=&sort=&page=&size= | public |
| GET | /api/products/{id}, /api/categories | public |
| GET/POST | /api/cart | user |
| PUT/DELETE | /api/cart/{itemId} (PUT takes ?quantity=) , DELETE /api/cart | user |
| POST/GET | /api/orders, GET /api/orders/{id}, PUT /api/orders/{id}/cancel | user |
| POST/PUT/DELETE | /api/admin/products[/{id}] | ADMIN |

## Notes
- Java 27 is newer than the versions Spring Boot 3.5.x is officially tested on. If you hit a class-file version error at startup, run the JVM on Java 25 (LTS) and set `java.version` / `maven.compiler.release` to 25 in `pom.xml`; nothing else changes.
- Payments are simulated. Product images use picsum.photos placeholders.
