# Marketplace Architecture


## C4 Container Diagram
- File: `docs/c4-container.mmd`

```mermaid
C4Container

title Marketplace - Container Diagram

Person(buyer, "Buyer", "Browses and purchases items")
Person(seller, "Seller", "Manages catalog and fulfills orders")

System_Boundary(marketplace, "Marketplace") {
  Container(web, "Web App", "SPA", "User and seller UI")
  Container(api, "API Gateway", "HTTP", "Single entrypoint")
  Container(user, "User Service", "Service", "Auth and profiles")
  Container(catalog, "Catalog Service", "Service", "Products and inventory")
  Container(feed, "Feed Service", "Service", "Personalized feed")
  Container(order, "Order Service", "Service", "Orders and status")
  Container(payment, "Payment Service", "Service", "Payments")
  Container(notification, "Notification Service", "Service", "Status notifications")
  ContainerDb(userdb, "User DB", "PostgreSQL", "Users")
  ContainerDb(catalogdb, "Catalog DB", "PostgreSQL", "Products")
  ContainerDb(orderdb, "Order DB", "PostgreSQL", "Orders")
  ContainerDb(paymentdb, "Payment DB", "PostgreSQL", "Payments")
}

Rel(buyer, web, "Browses, orders", "HTTPS")
Rel(seller, web, "Manages catalog", "HTTPS")
Rel(web, api, "Uses", "HTTPS")

Rel(api, user, "Auth, profile", "Sync")
Rel(api, catalog, "Search, product details", "Sync")
Rel(api, feed, "Feed request", "Sync")
Rel(api, order, "Checkout", "Sync")

Rel(feed, catalog, "Product data", "Sync")

Rel(catalog, catalogdb, "Read/write")
Rel(user, userdb, "Read/write")
Rel(order, orderdb, "Read/write")
Rel(payment, paymentdb, "Read/write")

Rel(order, payment, "Authorize/capture", "Sync")
Rel(order, notification, "Order status", "Async")
Rel(notification, buyer, "Order status updates", "Email/SMS/push")
Rel(notification, seller, "Order status updates", "Email/SMS/push")
```

## Domains and responsibilities
- User domain: registration, authentication, roles (buyer, seller), profile management
- Catalog domain: product data, inventory, pricing, seller catalog management
- Feed domain: personalized product ranking using user behavior signals
- Order domain: cart, order creation, order lifecycle, status transitions
- Payment domain: payment intent, capture, refunds, reconciliation
- Notification domain: order status notifications via email/SMS/push

## Domain to service mapping
- User domain -> User Service to isolate auth and account data.
- Catalog domain -> Catalog Service to support seller workflows and inventory scale
- Feed domain -> Feed Service to scale read-heavy personalization independently
- Order domain -> Order Service to keep order lifecycle consistent
- Payment domain -> Payment Service to isolate financial flows and compliance scope.
- Notification domain -> Notification Service to decouple delivery from core flows.

## Data ownership and responsibilities
| Service | Owns Data | Responsibilities |
| --- | --- | --- |
| User Service | Users, sellers, roles, auth tokens | Identity, access control, profiles |
| Catalog Service | Products, inventory, pricing | Catalog CRUD, seller management |
| Feed Service | Feed cache, features, ranking models | Personalized feed assembly |
| Order Service | Orders, line items, status history | Checkout, order state machine |
| Payment Service | Payment intents, captures, refunds | Payment processing and reconciliation |
| Notification Service | Templates, delivery logs | Email/SMS/push dispatch |

No shared databases between services. Each service owns its storage and exposes data via APIs or async messages

## service interactions (Sync vs Async)
| From | To | Purpose | Mode |
| --- | --- | --- | --- |
| API Gateway | User Service | Login, profile | Sync (HTTP/gRPC) |
| API Gateway | Catalog Service | Search, product details | Sync (HTTP/gRPC) |
| API Gateway | Feed Service | Feed request | Sync (HTTP/gRPC) |
| API Gateway | Order Service | Checkout, order status | Sync (HTTP/gRPC) |
| Order Service | Payment Service | Authorize/capture | Sync (HTTP/gRPC) |
| Feed Service | Catalog Service | Product data | Sync (HTTP/gRPC) |
| Order Service | Notification Service | Order status updates | Async (queue) |

## Personalization approach 
Feed Service consumes user behavior signals (views, clicks, purchases) from logs/events. It builds a ranked list using a simple scoring model and caches results internally. No business logic is implemented in this repository.

## Alternatives And Trade-offs

### Alternative A: Modular Monolith
Pluses
- Fastest delivery and simplest operations.
- Strong consistency with a single database.

Minuses
- Limited independent scaling for feed and catalog.
- Slower team autonomy and higher deployment coupling.

### Alternative B: Microservices With Shared Database
Pluses
- Separates API responsibilities by service.
- Faster initial build than full data separation.

Minuses
- Hidden coupling through shared tables.
- Harder to enforce ownership and schema evolution.

## Final Choice
Chosen architecture: domain-based services with independent data stores and async notifications for cross-domain updates. This matches marketplace requirements, keeps ownership clear, and allows scaling read-heavy feed workloads without impacting transactional services.

## Service Initialization

### Run With Docker Compose
```bash
docker compose up --build
```

### Health Check
```bash
curl -i http://localhost:8080/health
```

`200 OK`
