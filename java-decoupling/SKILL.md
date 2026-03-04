---
name: java-decoupling
description: Use when code has tight coupling between modules, hard-coded dependencies, circular references, or when testing requires extensive mocking of unrelated components
---

# Java Decoupling

## Overview

Decoupling reduces dependencies between components, making code more testable, maintainable, and evolvable. This skill provides practical techniques for breaking tight coupling in Java applications.

**Core principle:** Depend on abstractions, not concretions. Program to interfaces.

## When to Use

- Classes instantiate dependencies directly with `new`
- Unit tests require mocking unrelated components
- Changes in one module cascade to unrelated modules
- Circular dependencies between packages
- Hard to test in isolation

**Symptoms of tight coupling:**
- Constructor has 5+ parameters
- Tests need `@Mock` for 10+ unrelated classes
- Changing a database field breaks UI code
- Can't reuse business logic without bringing the entire framework

## Dependency Injection (The Foundation)

### Constructor Injection (Preferred)

```java
// ❌ Tightly coupled
public class OrderService {
    private final OrderRepository repository = new OrderRepository();
    private final PaymentGateway gateway = new StripePaymentGateway();
    private final EmailService email = new EmailService();
    
    public Order process(OrderRequest request) {
        // Implementation
    }
}

// ✅ Loosely coupled
@Service
@RequiredArgsConstructor  // Lombok generates constructor
public class OrderService {
    private final OrderRepository repository;
    private final PaymentGateway gateway;
    private final EmailService emailService;
    
    public Order process(OrderRequest request) {
        // Implementation uses interfaces
    }
}

// Test is easy - pass mocks
@Test
void shouldProcessOrder() {
    OrderService service = new OrderService(
        mock(OrderRepository.class),
        mock(PaymentGateway.class),
        mock(EmailService.class)
    );
    // Test logic
}
```

### Interface Segregation

```java
// ❌ Fat interface
public interface UserService {
    User createUser(CreateUserRequest request);
    User updateUser(UpdateUserRequest request);
    void deleteUser(UserId id);
    User findById(UserId id);
    List<User> searchUsers(SearchCriteria criteria);
    void sendWelcomeEmail(UserId id);
    void resetPassword(UserId id);
    void uploadProfilePicture(UserId id, InputStream image);
}

// ✅ Segregated interfaces
public interface UserRepository {
    User save(User user);
    Optional<User> findById(UserId id);
    List<User> search(SearchCriteria criteria);
    void delete(UserId id);
}

public interface UserRegistrationService {
    User register(CreateUserRequest request);
    void sendWelcomeEmail(UserId id);
}

public interface UserProfileService {
    User updateProfile(UserId id, UpdateProfileRequest request);
    void uploadProfilePicture(UserId id, InputStream image);
}

public interface PasswordService {
    void resetPassword(UserId id);
    void changePassword(UserId id, ChangePasswordRequest request);
}

// Implementation depends only on what's needed
@Service
@RequiredArgsConstructor
public class UserRegistrationServiceImpl implements UserRegistrationService {
    private final UserRepository userRepository;  // Only dependency needed
    private final EmailService emailService;
    
    @Override
    public User register(CreateUserRequest request) {
        // Only uses userRepository and emailService
    }
}
```

## Breaking Circular Dependencies

### Problem

```java
// Service A depends on Service B
@Service
public class OrderService {
    @Autowired
    private PaymentService paymentService;  // Circular!
}

// Service B depends on Service A
@Service
public class PaymentService {
    @Autowired
    private OrderService orderService;  // Circular!
}
```

### Solution 1: Event-Driven Decoupling

```java
// OrderService fires event instead of calling PaymentService directly
@Service
@RequiredArgsConstructor
public class OrderService {
    private final OrderRepository repository;
    private final ApplicationEventPublisher publisher;
    
    public Order createOrder(CreateOrderRequest request) {
        Order order = Order.create(request);
        repository.save(order);
        
        // Fire event - no direct dependency on PaymentService
        publisher.publishEvent(new OrderCreatedEvent(order.getId()));
        return order;
    }
}

// PaymentService listens to event
@Service
@RequiredArgsConstructor
public class PaymentService {
    private final PaymentGateway gateway;
    
    @EventListener
    @Async
    public void onOrderCreated(OrderCreatedEvent event) {
        gateway.processPayment(event.orderId());
    }
}
```

### Solution 2: Interface Extraction

```java
// Extract interface for the dependency
public interface PaymentProcessor {
    PaymentResult process(OrderId orderId, Money amount);
}

// OrderService depends on interface
@Service
@RequiredArgsConstructor
public class OrderService {
    private final PaymentProcessor paymentProcessor;  // Interface, not concrete
    
    public Order confirmOrder(OrderId id) {
        Order order = getOrder(id);
        paymentProcessor.process(id, order.getTotal());
        return order.confirm();
    }
}

// Implementation injected later
@Service
@RequiredArgsConstructor
public class PaymentService implements PaymentProcessor {
    private final PaymentGateway gateway;
    private final OrderService orderService;  // Can still access if needed
    
    @Override
    public PaymentResult process(OrderId orderId, Money amount) {
        // Uses gateway, not direct OrderService dependency
        return gateway.charge(orderId, amount);
    }
}
```

### Solution 3: Mediator Pattern

```java
// Mediator coordinates between services
@Service
@RequiredArgsConstructor
public class OrderProcessingMediator {
    private final OrderRepository orderRepository;
    private final PaymentGateway paymentGateway;
    private final InventoryService inventoryService;
    private final NotificationService notificationService;
    
    @Transactional
    public OrderResult processOrder(CreateOrderRequest request) {
        // Orchestrates without circular dependencies
        Order order = createOrder(request);
        reserveInventory(order);
        processPayment(order);
        sendNotification(order);
        return new OrderResult(order);
    }
}

// Services become simple, focused
@Service
@RequiredArgsConstructor
public class OrderService {
    private final OrderRepository repository;
    
    public Order create(CreateOrderRequest request) {
        return repository.save(Order.create(request));
    }
}

@Service
@RequiredArgsConstructor
public class PaymentService {
    private final PaymentGateway gateway;
    
    public PaymentResult process(Order order) {
        return gateway.charge(order.getId(), order.getTotal());
    }
}
```

## Ports and Adapters (Hexagonal Architecture)

```
┌─────────────────────────────────────────────────────────┐
│                    Application Core                     │
│  ┌─────────────────┐    ┌───────────────────────────┐  │
│  │   Domain        │    │   Application Services    │  │
│  │   (Pure Java)   │    │   (Use Cases)             │  │
│  │                 │    │                           │  │
│  │  - Entities     │◄──►│  - OrderService           │  │
│  │  - Value Objects│    │  - PaymentOrchestrator    │  │
│  │  - Domain Events│    │                           │  │
│  └─────────────────┘    └───────────┬───────────────┘  │
│                                     │                   │
└─────────────────────────────────────┼───────────────────┘
                                      │
                    ┌─────────────────┴──────────────────┐
                    │              Ports                  │
                    │  (Interfaces - Domain defines)     │
                    │                                     │
                    │  OrderRepository (interface)       │
                    │  PaymentGateway (interface)        │
                    │  NotificationSender (interface)    │
                    └─────────────────┬──────────────────┘
                                      │
          ┌───────────────────────────┼───────────────────────────┐
          ▼                           ▼                           ▼
┌─────────────────────┐  ┌─────────────────────┐  ┌─────────────────────┐
│     Adapter 1       │  │     Adapter 2       │  │     Adapter 3       │
│   (Infrastructure)  │  │   (Infrastructure)  │  │   (Infrastructure)  │
│                     │  │                     │  │                     │
│  JpaOrderRepository │  │ StripePaymentAdapter│  │ SmsNotificationAdapter
│                     │  │                     │  │                     │
│  - Uses Spring Data │  │  - Uses Stripe SDK  │  │  - Uses Twilio SDK  │
│  - Maps entities    │  │  - Maps to domain   │  │  - Maps to domain   │
└─────────────────────┘  └─────────────────────┘  └─────────────────────┘
```

**Implementation:**

```java
// Port - Defined in domain, implemented by infrastructure
public interface OrderRepository {
    Order save(Order order);
    Optional<Order> findById(OrderId id);
    List<Order> findByCustomer(CustomerId customerId);
}

// Domain has NO dependencies on infrastructure
public class Order {
    private OrderId id;
    private CustomerId customerId;
    private List<OrderLine> lines;
    
    public void cancel() {
        if (isShipped()) {
            throw new IllegalStateException("Cannot cancel shipped order");
        }
        this.status = Status.CANCELLED;
    }
}

// Adapter - Infrastructure implements port
@Repository
@RequiredArgsConstructor
class JpaOrderRepository implements OrderRepository {
    private final JpaOrderDao jpaOrderDao;
    private final OrderMapper mapper;
    
    @Override
    public Order save(Order order) {
        OrderEntity entity = mapper.toEntity(order);
        OrderEntity saved = jpaOrderDao.save(entity);
        return mapper.toDomain(saved);
    }
    
    @Override
    public Optional<Order> findById(OrderId id) {
        return jpaOrderDao.findById(id.value())
            .map(mapper::toDomain);
    }
}
```

## Dependency Inversion in Practice

### Before (Tightly Coupled)

```java
public class ReportGenerator {
    private final DatabaseConnection db = new DatabaseConnection();
    private final PdfEngine pdf = new PdfEngine();
    private final SmtpClient email = new SmtpClient();
    
    public void generateAndSendReport() {
        // Direct database query
        ResultSet data = db.executeQuery("SELECT * FROM sales");
        
        // Direct PDF generation
        PdfDocument pdf = pdf.create(data);
        
        // Direct email sending
        email.send("manager@company.com", pdf);
    }
}
```

### After (Loosely Coupled)

```java
// Abstractions defined by business needs
public interface DataSource {
    ReportData fetch(ReportCriteria criteria);
}

public interface ReportRenderer {
    byte[] render(ReportData data, ReportFormat format);
}

public interface NotificationService {
    void sendReport(String recipient, byte[] report, ReportFormat format);
}

// Business logic depends only on abstractions
@Service
@RequiredArgsConstructor
public class ReportGenerator {
    private final DataSource dataSource;
    private final ReportRenderer renderer;
    private final NotificationService notificationService;
    
    public void generateAndSendReport(ReportRequest request) {
        ReportData data = dataSource.fetch(request.criteria());
        byte[] rendered = renderer.render(data, request.format());
        notificationService.sendReport(request.recipient(), rendered, request.format());
    }
}

// Infrastructure provides implementations
@Repository
public class JpaDataSource implements DataSource {
    @Override
    public ReportData fetch(ReportCriteria criteria) {
        // JPA implementation
    }
}

@Component
public class PdfReportRenderer implements ReportRenderer {
    @Override
    public byte[] render(ReportData data, ReportFormat format) {
        // PDF generation
    }
}

@Component
public class EmailNotificationService implements NotificationService {
    @Override
    public void sendReport(String recipient, byte[] report, ReportFormat format) {
        // Email sending
    }
}
```

## Test-Driven Decoupling

**If you can't test it easily, it's not decoupled.**

```java
// Easy to test = well decoupled
@ExtendWith(MockitoExtension.class)
class OrderServiceTest {
    @Mock
    private OrderRepository orderRepository;
    
    @Mock
    private PaymentGateway paymentGateway;
    
    @Mock
    private InventoryService inventoryService;
    
    @InjectMocks
    private OrderService orderService;
    
    @Test
    void shouldProcessOrder() {
        // Given - Only mock immediate dependencies
        OrderRequest request = new OrderRequest(/* ... */);
        when(inventoryService.isAvailable(any())).thenReturn(true);
        when(paymentGateway.process(any())).thenReturn(PaymentResult.success());
        
        // When
        OrderResult result = orderService.process(request);
        
        // Then
        assertThat(result.isSuccess()).isTrue();
        verify(orderRepository).save(any(Order.class));
    }
}
```

## Package Structure for Decoupling

```
com.company.product/
├── domain/                    # No external dependencies
│   ├── order/
│   │   ├── Order.java
│   │   ├── OrderId.java
│   │   ├── OrderRepository.java     # Port
│   │   └── OrderService.java        # Domain service
│   └── shared/
│       ├── Money.java
│       └── DomainEvent.java
│
├── application/               # Orchestrates use cases
│   ├── order/
│   │   ├── CreateOrderUseCase.java
│   │   ├── CancelOrderUseCase.java
│   │   └── dto/
│   └── config/
│       └── UseCaseConfig.java
│
└── infrastructure/            # Adapters, frameworks
    ├── persistence/
    │   ├── JpaOrderRepository.java
    │   └── entity/
    ├── web/
    │   └── OrderController.java
    └── external/
        ├── StripePaymentGateway.java
        └── SendGridEmailService.java
```

## Common Decoupling Mistakes

| Mistake | Problem | Solution |
|---------|---------|----------|
| `new` in business logic | Hard to test | Constructor injection |
| Static methods | Can't mock | Instance methods + DI |
| Service locator | Hidden dependencies | Constructor injection |
| Leaking persistence | JPA entities everywhere | Map to DTOs at boundary |
| Transaction in controller | Wrong layer | Keep in service layer |
| Direct HTTP calls | Hard to test | Extract interface |

## Quick Reference

| Technique | When to Use | Coupling Level |
|-----------|-------------|----------------|
| Constructor Injection | Always | Low |
| Interface Segregation | Fat interfaces | Low |
| Event-Driven | Circular dependencies | Very Low |
| Mediator | Complex orchestration | Low |
| Port/Adapter | Clean architecture | Very Low |
| Dependency Inversion | Framework independence | Very Low |

## Anti-Patterns to Avoid

**Service Locator (Anti-pattern):**
```java
// ❌ Don't do this
public class OrderService {
    private final PaymentService payment = ServiceLocator.get(PaymentService.class);
}

// ✅ Do this instead
public class OrderService {
    private final PaymentService payment;
    
    public OrderService(PaymentService payment) {
        this.payment = payment;
    }
}
```

**Field Injection (Avoid):**
```java
// ❌ Hard to test, hidden dependencies
@Service
public class OrderService {
    @Autowired
    private PaymentService payment;
}

// ✅ Explicit dependencies
@Service
@RequiredArgsConstructor
public class OrderService {
    private final PaymentService payment;
}
```

**Leaky Abstractions:**
```java
// ❌ JPA annotations in domain
@Entity
public class Order {
    @Id
    @GeneratedValue
    private Long id;  // Leaky!
}

// ✅ Pure domain, JPA in adapter
public class Order {
    private OrderId id;  // Domain type
}
```
