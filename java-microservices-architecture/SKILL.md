---
name: java-microservices-architecture
description: Use when designing or implementing Java microservices systems, choosing between monolith/microservices, defining service boundaries, or making technology stack decisions for scalable distributed applications
---

# Java Microservices Architecture

## Overview

Design principles and implementation patterns for building scalable, maintainable Java microservices systems based on proven enterprise practices (Spring Cloud Alibaba + Dubbo ecosystem).

## When to Use

- Designing service decomposition strategy
- Choosing between monolith and microservices
- Defining inter-service communication patterns
- Implementing service discovery and configuration
- Setting up distributed tracing and monitoring
- Handling distributed transactions

## Core Architecture

### Module Structure (DDD + Microservices)

```
parent-project/
├── gateway/                    # API Gateway (Spring Cloud Gateway)
├── auth/                       # Authentication service
├── business/                   # Business services aggregate
│   ├── user-service/
│   ├── order-service/
│   ├── pay-service/
│   └── goods-service/
├── admin/                      # Admin management service
├── check/                      # Data reconciliation service
└── common/                     # Shared infrastructure
    ├── api/                    # RPC interface definitions
    ├── base/                   # Base exceptions, responses
    ├── web/                    # Web utilities, filters
    ├── datasource/             # Sharding, multi-datasource
    ├── cache/                  # Redis, distributed cache
    ├── mq/                     # Message queue abstraction
    ├── lock/                   # Distributed locks
    ├── seata/                  # Distributed transaction
    └── rpc/                    # Dubbo configuration
```

### Technology Stack Reference

| Layer | Technology | Version |
|-------|-----------|---------|
| JDK | Java LTS | 21+ |
| Framework | Spring Boot | 3.2.x |
| Cloud | Spring Cloud | 2023.0.x |
| Alibaba | Spring Cloud Alibaba | 2023.0.x |
| RPC | Apache Dubbo | 3.2.x |
| Registry | Nacos | 2.x |
| Database | MySQL + MyBatis-Plus | 8.x |
| Cache | Redis + JetCache | 7.x |
| MQ | RocketMQ | 5.x |
| Distributed Tx | Seata + TCC | 1.7.x |

## Service Communication Patterns

### 1. Synchronous (Dubbo RPC)

```java
// Interface definition in api module
public interface UserFacadeService {
    SingleResponse<UserInfo> getUserById(Long userId);
}

// Implementation
@Service
public class UserFacadeServiceImpl implements UserFacadeService {
    @Override
    public SingleResponse<UserInfo> getUserById(Long userId) {
        // Implementation
    }
}

// Consumer
@Component
public class OrderService {
    @DubboReference
    private UserFacadeService userFacadeService;
}
```

### 2. Asynchronous (MQ)

```java
// Producer
@Service
@Slf4j
public class StreamProducer {
    public void send(String binding, String tag, String payload) {
        // Send with transaction or delay
    }
}

// Consumer
@Component
@Slf4j
public class OrderListener {
    @StreamListener("order-in-0")
    public void handleOrderMessage(Message<String> message) {
        // Process message
    }
}
```

## Configuration Management

### Hierarchical Config Structure

```yaml
# application.yml
spring:
  config:
    import:
      - nacos:base.yml        # Shared base config
      - nacos:datasource.yml   # Database config
      - nacos:cache.yml        # Redis config
      - nacos:rpc.yml          # Dubbo config
```

### Service-Specific Config

```yaml
# Per-service application.yml
server:
  port: ${SERVICE_PORT:8080}

spring:
  application:
    name: ${SERVICE_NAME:user-service}
  cloud:
    nacos:
      discovery:
        server-addr: ${NACOS_SERVER:localhost:8848}
      config:
        server-addr: ${NACOS_SERVER:localhost:8848}
        file-extension: yml

# Dubbo configuration
dubbo:
  application:
    name: ${spring.application.name}
  registry:
    address: nacos://${NACOS_SERVER:localhost:8848}
  protocol:
    name: dubbo
    port: ${DUBBO_PORT:-1}
```

## Distributed Transaction Patterns

### Pattern 1: TCC (Try-Confirm-Cancel)

```java
@Service
@Slf4j
public class TradeApplicationService {
    
    public OrderResponse normalBuy(OrderCreateRequest request) {
        boolean isTrySuccess = true;
        
        // Try phase
        try {
            boolean result = inventoryService.tryDecrease(request).getSuccess();
            Assert.isTrue(result, "inventory try failed");
            
            result = orderService.tryOrder(request).getSuccess();
            Assert.isTrue(result, "order try failed");
        } catch (Exception e) {
            isTrySuccess = false;
            log.error("try failed", e);
        }
        
        // Try failed - async cancel
        if (!isTrySuccess) {
            streamProducer.send("cancel-out-0", payload);
            return OrderResponse.fail(...);
        }
        
        // Confirm phase with retry
        boolean isConfirmSuccess = false;
        int retryCount = 0;
        while (!isConfirmSuccess && retryCount < MAX_RETRY) {
            try {
                isConfirmSuccess = inventoryService.confirmDecrease(request);
                isConfirmSuccess = orderService.confirmOrder(request);
            } catch (Exception e) {
                retryCount++;
                log.error("confirm failed, retry: {}", retryCount, e);
            }
        }
        
        // Confirm failed - delayed cancel check
        if (!isConfirmSuccess) {
            streamProducer.send("precancel-out-0", payload, DELAY_1M);
            return OrderResponse.fail(...);
        }
        
        return OrderResponse.success(orderId);
    }
}
```

### Pattern 2: SAGA (Event-driven)

```java
// Step 1: Create order
@Service
public class OrderService {
    @Transactional
    public Order createOrder(CreateOrderRequest request) {
        Order order = new Order();
        order.create(request);
        orderRepository.save(order);
        
        // Publish event for next step
        eventPublisher.publish(new OrderCreatedEvent(order));
        return order;
    }
}

// Step 2: Handle event, deduct inventory
@Component
public class InventoryHandler {
    @EventListener
    @Transactional
    public void onOrderCreated(OrderCreatedEvent event) {
        inventoryService.decrease(event.getOrderId(), event.getItems());
        eventPublisher.publish(new InventoryDeductedEvent(event.getOrderId()));
    }
    
    @EventListener
    public void onInventoryDeductFailed(InventoryDeductFailedEvent event) {
        // Compensating transaction
        orderService.cancelOrder(event.getOrderId());
    }
}
```

## Service Decomposition Guidelines

### By Business Domain (Vertical Slicing)

```
✅ Good:
├── user-service      (user management, auth)
├── order-service     (order lifecycle)
├── pay-service       (payment processing)
├── goods-service     (product catalog)
└── inventory-service (stock management)

❌ Bad (Horizontal by layer):
├── controller-service
├── business-service
└── data-service
```

### Service Granularity

| Granularity | Size | Examples |
|-------------|------|----------|
| Fine-grained | 1-2 entities | SMS service, File service |
| Medium | 3-5 entities | User service, Pay service |
| Coarse | 6+ entities | Trade service (orchestration) |

**Rule**: Start coarse, split when teams conflict or scaling needs differ.

## Inter-Service Data Consistency

### Anti-Corruption Layer Pattern

```java
// In consumer service, don't use provider's entity directly
@Service
public class UserService {
    @DubboReference
    private UserFacadeService userFacade;
    
    // Transform to local domain model
    public User getLocalUser(Long userId) {
        UserInfo info = userFacade.getUserById(userId).getData();
        return UserConverter.INSTANCE.toDomain(info);
    }
}
```

### Event Sourcing for Critical Data

```java
@Entity
public class UserOperateStream {
    private Long userId;
    private UserOperateTypeEnum operateType;
    private String operateDesc;
    private Date operateTime;
}

@Service
public class UserService {
    @Transactional
    public void updateUser(UserUpdateRequest request) {
        // 1. Update main entity
        userRepository.update(request);
        
        // 2. Record stream for audit/replay
        streamService.record(new UserOperateStream(...));
    }
}
```

## Common Mistakes

| Mistake | Problem | Solution |
|---------|---------|----------|
| Shared database | Couples services | Each service owns its data |
| Synchronous chains | Cascading failures | Async messaging, circuit breakers |
| Distributed monolith | No independent deploy | Clear API contracts, versioned interfaces |
| No distributed tracing | Can't debug cross-service | SkyWalking, Sleuth + Zipkin |
| Ignoring network latency | Slow performance | Caching, eventual consistency |

## Observability Setup

```yaml
# Metrics (Prometheus)
management:
  endpoints:
    web:
      exposure:
        include: prometheus,health,info
  metrics:
    tags:
      application: ${spring.application.name}

# Tracing (SkyWalking)
skywalking:
  agent:
    service_name: ${spring.application.name}
    collector:
      backend_service: ${SW_AGENT_COLLECTOR_BACKEND_SERVICES:localhost:11800}
```

## Migration Path

```
Phase 1: Extract Common Infrastructure
  └── Create common modules (api, base, web)

Phase 2: Extract API Layer  
  └── Move RPC interfaces to api module

Phase 3: Extract One Service at a Time
  └── Start with least coupled service
  └── Keep database shared temporarily

Phase 4: Database Per Service
  └── Migrate tables gradually

Phase 5: Add Distributed Infrastructure
  └── MQ, distributed cache, tracing
```
