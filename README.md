# 🛒 E-Commerce Backend API

![Java](https://img.shields.io/badge/Java-Spring%20Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-336791?style=for-the-badge&logo=postgresql&logoColor=white)
![Liquibase](https://img.shields.io/badge/Liquibase-Migrations-2962FF?style=for-the-badge&logo=liquibase&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-Wrapper-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)

> Enterprise-grade backend application developed with *Spring Boot, **PostgreSQL, **Liquibase, and **Docker*.  
> Designed around *Clean Architecture, **Domain-Driven Modularity, and **Classic & Behavioral Design Patterns* to handle catalog pricing, multi-step checkout, order fulfillment, state transitions, draft undo snapshots, and payment reporting.

---

## 📐 Project Architecture

The codebase is organized by *bounded functional domains* under it.giovanna.ecommerce, enforcing clear separation of concerns between REST interfaces, orchestration layers, domain models, and persistence.

text
┌─────────────────────────────────────────────────────────────────────────┐
│                             REST API Layer                              │
│  CatalogController · CheckoutController · FulfillmentController         │
│  OrderStatusController · OrderUndoController · PaymentReportController  │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │
┌────────────────────────────────────▼────────────────────────────────────┐
│                    Orchestration & Behavioral Layer                     │
│  Facade · Command · Chain of Responsibility · Strategy · Decorator      │
│  Mediator · Memento · Observer / Events · Visitor · Factory             │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │
┌────────────────────────────────────▼────────────────────────────────────┐
│                        Domain & Persistence Layer                       │
│  Spring Data JPA · Auditable Entities · Optimistic Locking (@Version)   │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │
┌────────────────────────────────────▼────────────────────────────────────┐
│                   PostgreSQL + Liquibase (v1.0 → v1.3)                  │
└─────────────────────────────────────────────────────────────────────────┘


### 🧱 Core Layers

* *Controller & DTO Layer*  
  Exposes clean RESTful endpoints while decoupling internal JPA entities from external API contracts via dedicated Request/Response objects and DTOs (CheckoutRequest, CheckoutResponse, FulfillmentRequest, OrderStatusRequest, ProductUpdateDTO, ProductSummaryView).

* *Service & Orchestration Layer*  
  Isolates business rules inside specialized domain services (CatalogService, ProductService, OrderStatusService, OrderUndoService, PaymentReportService, WarehouseService, InventoryService, BillingService).

* *Repository Pattern*  
  Handles relational persistence with PostgreSQL through Spring Data JPA repositories, tailored per domain context (CatalogProductRepository, FulfillmentOrderRepository, OrderStatusRepository, OrderDraftMementoRepository, PaymentReportRepository).

* *Global Exception Handling*  
  Centralizes error translation via GlobalExceptionHandler and OrderStateExceptionHandler (@ControllerAdvice), returning consistent HTTP error responses for domain and validation failures (CheckoutValidationException, OrderNotFoundException).

---

## 🧩 Design Patterns & Functional Modules

| Module | Package | Implemented Patterns & Key Components |
| :--- | :--- | :--- |
| *Catalog & Pricing* | catalog | *Strategy, **Decorator, **Factory* — Dynamic price calculation via PricingStrategyFactory (StandardPricingStrategy, VipPricingStrategy) wrapped with BlackFridayDecorator. |
| *Checkout Pipeline* | checkout | *Facade, **Command, **Chain of Responsibility* — CheckoutFacade and PlaceOrderCommand execute sequential validation steps (FraudCheckStep, InventoryStep) over OrderContext. |
| *Order Fulfillment* | fulfillment | *Mediator, **Factory* — FulfillmentMediatorImpl coordinates OrderService, InventoryService, WarehouseService, and BillingService, resolving ShippingZone via ShippingZoneFactory. |
| *Order State & Alerts* | orderState | *Observer / Event-Driven, **Metrics* — Publishes OrderShippedEvent handled asynchronously by EmailNotificationListener (EmailSender, SmsSender) with observability via OrderStateMetricsConfig. |
| *Draft Undo History* | undo | *Memento* — Captures and restores order draft states (OrderDraftMemento, OrderSnapshot, OrderLineItemSnapshot) via OrderUndoService. |
| *Payment Reporting* | report | *Visitor* — Traverses polymorphic Payment entities (CreditCardPayment, PayPalPayment) using PaymentVisitor and CsvExportVisitor to generate CSV exports. |
| *Core Domain Model* | model | *Inheritance & Auditing* — AuditableBaseEntity for creation/update timestamps, optimistic concurrency control (@Version), value objects (Money), and rich entities (PurchaseOrder, Product, Customer, Shipment). |

---

## 🗄️ Database Schema & Liquibase Migrations

Database evolution is fully version-controlled with *Liquibase* (src/main/resources/db/changelog/db.changelog-master.yaml), structured across four progressive releases:

| Version | Changelogs | Highlights |
| :--- | :--- | :--- |
| *v1.0* | 001 – 005, 0006 | Core relational schema creation, primary/foreign keys, check constraints, and unique order number rules. |
| *v1.1* | 006 – 0073 | Reference & development seed datasets, test fixtures, and polymorphic payment table setup. |
| *v1.2* | 008 – 016 | Product status enum migration, mandatory audit columns (created_at, updated_at), and @Version column for optimistic locking. |
| *v1.3* | 017 – 031 | Performance indexes, sequence synchronization, product stock tracking, mementos & shipping_zones tables, and order line item product links. |

---

## 📂 Repository Structure

text
ecommerce-project/
├── .mvn/wrapper/                    # Maven Wrapper configuration
├── src/
│   ├── main/
│   │   ├── java/it/giovanna/ecommerce/
│   │   │   ├── catalog/             # Catalog queries, pricing strategies & decorators
│   │   │   ├── checkout/            # Checkout facade, commands & validation chain
│   │   │   ├── config/              # JPA & auditing configuration
│   │   │   ├── dto/                 # Data Transfer Objects
│   │   │   ├── exception/           # Global REST exception handlers
│   │   │   ├── fulfillment/         # Mediator, warehouse, billing & shipping zones
│   │   │   ├── model/               # JPA entities, value objects & enums
│   │   │   ├── orderState/          # State transitions, domain events & notifications
│   │   │   ├── report/              # Visitor-based payment CSV reporting
│   │   │   ├── repository/          # Core Spring Data JPA repositories
│   │   │   ├── service/             # Core domain services
│   │   │   ├── undo/                # Memento snapshot & draft rollback logic
│   │   │   └── EcommerceApplication.java
│   │   └── resources/
│   │       ├── application.yaml
│   │       ├── application-local.yaml
│   │       ├── application-prod.yaml
│   │       └── db/changelog/        # Liquibase master & v1.0–v1.3 changelogs
│   └── test/
│       └── java/it/giovanna/Ecommerce/
│           ├── repository/          # Integration, concurrency & JPA callback tests
│           ├── service/             # Optimistic locking tests
│           ├── AdvancedBehavioralPatternsTest.java
│           ├── CrucibleSlicesTest.java
│           ├── OrderTransactionFailureTest.java
│           └── TestcontainersConfiguration.java
├── docker-compose.yml               # Local PostgreSQL infrastructure
├── mvnw / mvnw.cmd                  # Cross-platform Maven Wrapper
└── pom.xml                          # Project dependencies & build plugins


---

## 🚀 Getting Started

### Prerequisites

* *Java JDK* (as configured in pom.xml)
* *Docker* & *Docker Compose* (for local PostgreSQL and Testcontainers)
* *Maven* (optional — ./mvnw wrapper is included)

### 1. Clone the Repository

bash
git clone [https://github.com/Giovanna-creator496/ecommerce-project.git](https://github.com/Giovanna-creator496/ecommerce-project.git)
cd ecommerce-project


### 2. Start PostgreSQL with Docker Compose

bash
docker compose up -d


### 3. Run the Application

bash
# Linux / macOS
./mvnw spring-boot:run

# Windows
mvnw.cmd spring-boot:run


> [!NOTE]
> On startup, *Liquibase* automatically executes all pending changesets from db.changelog-master.yaml against your PostgreSQL instance.

### 4. Environment Profiles

Spring profiles are configured in src/main/resources/:
* application.yaml — Base application settings
* application-local.yaml — Local development overrides
* application-prod.yaml — Production environment configuration

bash
./mvnw spring-boot:run -Dspring-boot.run.profiles=local


---

## 🧪 Testing & Quality Assurance

The test suite leverages *JUnit 5, **Spring Boot Test Slices, and **Testcontainers* to verify real database behavior, transaction rollbacks, and concurrent updates:

* *AdvancedBehavioralPatternsTest* — End-to-end verification of Strategy, Decorator, Mediator, Memento, Visitor, and Chain of Responsibility workflows.
* *ProductOptimisticLockingTest* — Validates @Version concurrency conflict handling on product updates.
* *OrderTransactionFailureTest* — Ensures atomic rollback on checkout/order failures.
* *CrucibleIntegrationTests & CrucibleTestsConcurrencyAndCallbacks* — Repository integration, JPA lifecycle auditing callbacks, and concurrent persistence checks.

Run the full test suite:

bash
./mvnw test


---

## 👩‍💻 Author

*Giovanna* — [@Giovanna-creator496](https://github.com/Giovanna-creator496)
