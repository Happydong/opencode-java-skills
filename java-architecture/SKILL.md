---
name: java-architecture
description: Use when designing enterprise Java systems, choosing between monolith/microservices, defining module boundaries, or making technology stack decisions for scalable Java applications
---

# Java Architecture

## Overview

Enterprise Java architecture decisions determine system maintainability, scalability, and team productivity. This skill provides battle-tested patterns for designing robust Java systems from the ground up.

**Core principle:** Architecture is about boundaries and trade-offs, not frameworks.

## When to Use

- Designing new Java systems or refactoring existing ones
- Deciding between monolith, modular monolith, or microservices
- Defining module/package boundaries and dependencies
- Choosing persistence strategies (JPA, JDBC, NoSQL)
- Setting up cross-cutting concerns (logging, security, metrics)

**When NOT to use:**
- Simple CRUD applications without complex domain logic
- Throwaway prototypes or proof-of-concepts
- When team lacks operational maturity for distributed systems

## Architecture Decision Framework

```dot
digraph architecture_decision {
    "Complex Domain?" [shape=diamond];
    "Team Size > 8?" [shape=diamond];
    "Independent Deploy Needs?" [shape=diamond];
    "Modular Monolith" [shape=box];
    "Microservices" [shape=box];
    "Classic Monolith" [shape=box];
    "Separate Teams/Products?" [shape=diamond];

    "Complex Domain?" -> "Team Size > 8?" [label="yes"];
    "Complex Domain?" -> "Classic Monolith" [label="no"];
    "Team Size > 8?" -> "Independent Deploy Needs?" [label="yes"];
    "Team Size > 8?" -> "Modular Monolith" [label="no"];
    "Independent Deploy Needs?" -> "Separate Teams/Products?" [label="yes"];
    "Independent Deploy Needs?" -> "Modular Monolith" [label="no"];
    "Separate Teams/Products?" -> "Microservices" [label="yes"];
    "Separate Teams/Products?" -> "Modular Monolith" [label="no"];
}
```

## Layered Architecture Pattern

**Standard Enterprise Layers:**

| Layer | Responsibility | Frameworks | Testing |
|-------|---------------|------------|---------|
| Presentation | HTTP/API handling | Spring MVC, WebFlux | @WebMvcTest |
| Application | Use cases, workflows | Spring Service | @SpringBootTest |
| Domain | Business logic, entities | Pure Java | Unit tests |
| Infrastructure | Persistence, external APIs | JPA, RestTemplate | @DataJpaTest |

**Critical Rules:**
- Dependencies point inward (Domain has no external dependencies)
- Domain layer contains business invariants
- Application layer orchestrates, doesn't contain business rules
- Infrastructure is replaceable

## Package Structure by Feature

```
com.company.product/
├── order/
│   ├── Order.java              # Entity
│   ├── OrderRepository.java    # Interface
│   ├── OrderService.java       # Use cases
│   ├── OrderController.java    # API
│   └── dto/
├── customer/
│   ├── Customer.java
│   └── ...
└── shared/
    ├── exception/
    └── config/
```

**NOT by layer:**
```
❌ com.company.product/
   ├── controller/     # All controllers
   ├── service/        # All services
   └── repository/     # All repositories
```

## Module Dependencies (Enforced)

```java
// module-info.java
module order.module {
    requires customer.module;  // Explicit dependency
    requires spring.data.jpa;
    
    exports com.company.order.api;  // Only API package public
    exports com.company.order.dto;
}
```

## Hexagonal Architecture (Ports & Adapters)

```
┌─────────────────────────────────────────┐
│           Primary Adapters              │
│  ┌─────────────┐    ┌──────────────┐   │
│  │ REST API    │    │ CLI Command  │   │
│  └──────┬──────┘    └──────┬───────┘   │
└─────────┼──────────────────┼───────────┘
          │                  │
          ▼                  ▼
┌─────────────────────────────────────────┐
│         Application Layer               │
│    Use cases, transaction boundaries    │
└─────────┬──────────────────┬───────────┘
          │                  │
          ▼                  ▼
┌─────────────────────────────────────────┐
│           Domain Layer                  │
│   Entities, Value Objects, Domain Events│
│   Domain Services (business logic)      │
└────┬─────────────────────────────┬──────┘
     │                             │
     ▼                             ▼
┌─────────────────────────────────────────┐
│        Secondary Adapters               │
│  ┌─────────────┐    ┌──────────────┐   │
│  │ JPA Repo    │    │ External API │   │
│  └─────────────┘    └──────────────┘   │
└─────────────────────────────────────────┘
```

## Technology Stack Decisions

| Concern | Options | Decision Criteria |
|---------|---------|-------------------|
| Web Framework | Spring MVC / WebFlux | MVC for CRUD, WebFlux for high concurrency |
| Persistence | JPA / JDBC / jOOQ | JPA for domain complexity, JDBC for raw performance |
| Build Tool | Maven / Gradle | Gradle for flexibility, Maven for convention |
| Testing | JUnit 5 + AssertJ + Mockito | Standard stack, don't innovate here |
| API Documentation | OpenAPI / SpringDoc | OpenAPI first, generate code |

## Anti-Patterns to Avoid

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| Anemic Domain Model | Entities have no behavior | Push logic into domain objects |
| God Service | 2000-line service class | Split by use case, use domain services |
| Leaky Abstraction | JPA entities in API layer | Map to DTOs at boundary |
| Transaction Script | All logic in service methods | Rich domain model |
| Layer Bypass | Controller calling repository | Enforce layer boundaries |

## Code Example: Clean Architecture

```java
// Domain - Pure Java, no framework dependencies
public class Order {
    private OrderId id;
    private CustomerId customerId;
    private List<OrderLine> lines;
    private Money total;
    
    public static Order create(CustomerId customerId, List<OrderLine> lines) {
        var order = new Order(OrderId.generate(), customerId, lines);
        order.calculateTotal();
        return order;
    }
    
    public void cancel() {
        if (status == Status.SHIPPED) {
            throw new IllegalStateException("Cannot cancel shipped order");
        }
        this.status = Status.CANCELLED;
        registerEvent(new OrderCancelledEvent(id));
    }
    
    private void calculateTotal() {
        this.total = lines.stream()
            .map(OrderLine::getSubtotal)
            .reduce(Money.ZERO, Money::add);
    }
}

// Application - Orchestrates use cases
@Service
@RequiredArgsConstructor
public class OrderService {
    private final OrderRepository orderRepository;
    private final EventPublisher eventPublisher;
    
    @Transactional
    public OrderId createOrder(CreateOrderCommand command) {
        var order = Order.create(
            command.customerId(),
            command.lines()
        );
        orderRepository.save(order);
        eventPublisher.publish(order.getDomainEvents());
        return order.getId();
    }
}

// Infrastructure - Implementation details
@Repository
@RequiredArgsConstructor
class JpaOrderRepository implements OrderRepository {
    private final JpaOrderDao jpaOrderDao;
    private final OrderMapper mapper;
    
    @Override
    public Order save(Order order) {
        var entity = mapper.toEntity(order);
        var saved = jpaOrderDao.save(entity);
        return mapper.toDomain(saved);
    }
}
```

## Common Mistakes

**Mistake:** Starting with microservices for small teams
**Fix:** Start with modular monolith, extract services when boundaries are clear

**Mistake:** Sharing database between services
**Fix:** Each service owns its data; use events for cross-service communication

**Mistake:** Anemic domain model with all logic in services
**Fix:** Rich domain objects encapsulating business rules

**Mistake:** Premature abstraction layers
**Fix:** Concrete implementations first, abstract when you have 3+ variants

## Cross-Cutting Concerns

**Logging:** Use MDC for correlation IDs
```java
@Component
public class CorrelationIdFilter implements Filter {
    @Override
    public void doFilter(Request request, Response response, FilterChain chain) {
        MDC.put("correlationId", UUID.randomUUID().toString());
        try {
            chain.doFilter(request, response);
        } finally {
            MDC.clear();
        }
    }
}
```

**Metrics:** Micrometer with custom timers
```java
@Timed(value = "order.processing", 
       description = "Time taken to process orders")
public Order processOrder(OrderId id) {
    // processing logic
}
```

**Security:** Method-level authorization
```java
@PreAuthorize("hasRole('ADMIN') or @securityService.isOwner(#orderId)")
public void cancelOrder(OrderId orderId) {
    // cancellation logic
}
```
