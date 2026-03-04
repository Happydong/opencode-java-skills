---
name: java-design-patterns
description: Use when refactoring repetitive code, solving common design problems, implementing creational/structural/behavioral patterns, or when code exhibits tight coupling and rigid hierarchies
---

# Java Design Patterns

## Overview

Design patterns are battle-tested solutions to recurring software design problems. This skill provides concrete Java implementations for Gang of Four patterns and modern Java-specific variants.

**Core principle:** Patterns solve coupling, composition, and communication problems—not syntax problems.

## When to Use

- Refactoring code with tight coupling or rigid inheritance
- Creating object families with varying implementations
- Implementing event-driven or reactive systems
- Building extensible plugin architectures
- Simplifying complex subsystems or APIs

**When NOT to use:**
- Over-engineering simple problems (YAGNI)
- Applying patterns without understanding the problem
- Using Singleton for everything "just in case"

## Creational Patterns

### Factory Method

**Problem:** Creating objects without specifying exact classes
**When:** Multiple product variants, framework extension points

```java
// Product interface
public interface DocumentParser {
    Document parse(InputStream input);
}

// Concrete products
public class PdfParser implements DocumentParser {
    @Override
    public Document parse(InputStream input) {
        return new PdfDocument(input);
    }
}

public class XmlParser implements DocumentParser {
    @Override
    public Document parse(InputStream input) {
        return new XmlDocument(input);
    }
}

// Factory with registration pattern
@Component
public class ParserFactory {
    private final Map<DocumentType, DocumentParser> parsers;
    
    public ParserFactory(List<DocumentParser> parserList) {
        this.parsers = parserList.stream()
            .collect(Collectors.toMap(
                this::getType, 
                Function.identity()
            ));
    }
    
    public DocumentParser getParser(DocumentType type) {
        return Optional.ofNullable(parsers.get(type))
            .orElseThrow(() -> new IllegalArgumentException(
                "No parser for type: " + type
            ));
    }
}
```

### Builder (Fluent API)

**Problem:** Constructing complex objects with many optional parameters
**When:** Objects have 4+ optional fields, need immutability

```java
@Value
public class HttpRequest {
    String method;
    String url;
    Map<String, String> headers;
    String body;
    int timeoutMs;
    boolean followRedirects;
    
    public static Builder builder() {
        return new Builder();
    }
    
    public static class Builder {
        private String method = "GET";
        private String url;
        private Map<String, String> headers = new HashMap<>();
        private String body = "";
        private int timeoutMs = 30000;
        private boolean followRedirects = true;
        
        public Builder method(String method) {
            this.method = method;
            return this;
        }
        
        public Builder url(String url) {
            this.url = url;
            return this;
        }
        
        public Builder header(String key, String value) {
            this.headers.put(key, value);
            return this;
        }
        
        public Builder body(String body) {
            this.body = body;
            return this;
        }
        
        public Builder timeout(int timeoutMs) {
            this.timeoutMs = timeoutMs;
            return this;
        }
        
        public HttpRequest build() {
            Objects.requireNonNull(url, "URL is required");
            return new HttpRequest(method, url, 
                Map.copyOf(headers), body, timeoutMs, followRedirects);
        }
    }
}

// Usage
HttpRequest request = HttpRequest.builder()
    .method("POST")
    .url("https://api.example.com/orders")
    .header("Authorization", "Bearer token")
    .header("Content-Type", "application/json")
    .body(jsonPayload)
    .timeout(5000)
    .build();
```

### Singleton (Modern Java)

**Problem:** Exactly one instance needed, global access point
**When:** Connection pools, configuration managers, caches

```java
// Enum-based (thread-safe, serialization-safe, reflection-safe)
public enum Configuration {
    INSTANCE;
    
    private final Properties props;
    
    Configuration() {
        this.props = loadProperties();
    }
    
    public String get(String key) {
        return props.getProperty(key);
    }
    
    private Properties loadProperties() {
        // Load from file
    }
}

// Usage
String dbUrl = Configuration.INSTANCE.get("database.url");
```

## Structural Patterns

### Adapter

**Problem:** Making incompatible interfaces work together
**When:** Integrating third-party libraries, legacy systems

```java
// Target interface we want to use
public interface PaymentProcessor {
    PaymentResult process(PaymentRequest request);
}

// Adaptee (third-party library we can't change)
public class LegacyPaymentGateway {
    public LegacyResult makePayment(LegacyPayment payment) {
        // Legacy implementation
    }
}

// Adapter
public class LegacyPaymentAdapter implements PaymentProcessor {
    private final LegacyPaymentGateway gateway;
    
    @Override
    public PaymentResult process(PaymentRequest request) {
        LegacyPayment legacyPayment = mapToLegacy(request);
        LegacyResult result = gateway.makePayment(legacyPayment);
        return mapFromLegacy(result);
    }
    
    private LegacyPayment mapToLegacy(PaymentRequest request) {
        return new LegacyPayment(request.amount(), request.currency());
    }
}
```

### Decorator

**Problem:** Adding responsibilities dynamically without subclassing
**When:** Cross-cutting concerns, layered functionality

```java
// Component interface
public interface DataSource {
    void write(String data);
    String read();
}

// Concrete component
public class FileDataSource implements DataSource {
    private final String filename;
    
    @Override
    public void write(String data) {
        Files.writeString(Path.of(filename), data);
    }
    
    @Override
    public String read() {
        return Files.readString(Path.of(filename));
    }
}

// Decorator base
public abstract class DataSourceDecorator implements DataSource {
    protected final DataSource wrapped;
    
    protected DataSourceDecorator(DataSource source) {
        this.wrapped = source;
    }
}

// Concrete decorators
public class CompressionDecorator extends DataSourceDecorator {
    @Override
    public void write(String data) {
        String compressed = compress(data);
        wrapped.write(compressed);
    }
    
    @Override
    public String read() {
        String compressed = wrapped.read();
        return decompress(compressed);
    }
}

public class EncryptionDecorator extends DataSourceDecorator {
    @Override
    public void write(String data) {
        String encrypted = encrypt(data);
        wrapped.write(encrypted);
    }
    
    @Override
    public String read() {
        String encrypted = wrapped.read();
        return decrypt(encrypted);
    }
}

// Usage - decorators can be stacked
DataSource source = new EncryptionDecorator(
    new CompressionDecorator(
        new FileDataSource("data.txt")
    )
);
```

### Facade

**Problem:** Simplifying complex subsystem interface
**When:** Multiple services needed for one operation

```java
@Service
@RequiredArgsConstructor
public class OrderProcessingFacade {
    private final InventoryService inventory;
    private final PaymentService payment;
    private final ShippingService shipping;
    private final NotificationService notification;
    
    @Transactional
    public OrderResult placeOrder(OrderRequest request) {
        // Simplified interface hiding complexity
        validateStock(request);
        PaymentResult paymentResult = processPayment(request);
        ShippingLabel label = arrangeShipping(request);
        sendConfirmation(request, label);
        
        return new OrderResult(paymentResult, label);
    }
    
    private void validateStock(OrderRequest request) {
        request.items().forEach(item -> 
            inventory.reserve(item.sku(), item.quantity())
        );
    }
}
```

## Behavioral Patterns

### Strategy

**Problem:** Varying algorithms that are interchangeable
**When:** Multiple ways to perform operation, avoiding switch statements

```java
// Strategy interface
public interface PricingStrategy {
    Money calculatePrice(Product product, Customer customer);
}

// Concrete strategies
@Component
public class RegularPricingStrategy implements PricingStrategy {
    @Override
    public Money calculatePrice(Product product, Customer customer) {
        return product.basePrice();
    }
}

@Component
public class VipPricingStrategy implements PricingStrategy {
    private static final BigDecimal VIP_DISCOUNT = new BigDecimal("0.20");
    
    @Override
    public Money calculatePrice(Product product, Customer customer) {
        if (customer.isVip()) {
            return product.basePrice().multiply(BigDecimal.ONE.subtract(VIP_DISCOUNT));
        }
        return product.basePrice();
    }
}

@Component
public class SeasonalPricingStrategy implements PricingStrategy {
    @Override
    public Money calculatePrice(Product product, Customer customer) {
        if (isInSeason(product)) {
            return applySeasonalDiscount(product);
        }
        return product.basePrice();
    }
}

// Context using strategy
@Service
@RequiredArgsConstructor
public class PricingService {
    private final List<PricingStrategy> strategies;
    
    public Money calculateFinalPrice(Product product, Customer customer) {
        return strategies.stream()
            .filter(s -> s.isApplicable(product, customer))
            .findFirst()
            .orElseThrow()
            .calculatePrice(product, customer);
    }
}
```

### Observer (Event-Driven)

**Problem:** Notifying multiple objects about state changes
**When:** Loose coupling between event producers and consumers

```java
// Modern Java: Use Spring Events instead of custom implementation

// Domain event
public record OrderPlacedEvent(
    OrderId orderId,
    CustomerId customerId,
    Money total,
    Instant occurredAt
) implements DomainEvent {}

// Publisher
@Service
@RequiredArgsConstructor
public class OrderService {
    private final ApplicationEventPublisher publisher;
    
    public Order placeOrder(CreateOrderCommand command) {
        Order order = createOrder(command);
        
        // Fire and forget - listeners are decoupled
        publisher.publishEvent(new OrderPlacedEvent(
            order.getId(),
            command.customerId(),
            order.getTotal(),
            Instant.now()
        ));
        
        return order;
    }
}

// Listeners (multiple, independent)
@Component
@RequiredArgsConstructor
public class OrderNotificationListener {
    private final EmailService emailService;
    
    @EventListener
    @Async  // Non-blocking
    public void onOrderPlaced(OrderPlacedEvent event) {
        emailService.sendOrderConfirmation(event.orderId(), event.total());
    }
}

@Component
@RequiredArgsConstructor
public class InventoryListener {
    private final InventoryService inventory;
    
    @EventListener
    public void onOrderPlaced(OrderPlacedEvent event) {
        inventory.reserveStock(event.orderId());
    }
}
```

### Command Pattern (with Undo)

**Problem:** Encapsulating requests as objects, supporting undo
**When:** Transactional operations, audit trails, undo/redo

```java
// Command interface
public interface Command<T> {
    T execute();
    void undo();
    String getDescription();
}

// Concrete command
public class TransferFundsCommand implements Command<Void> {
    private final AccountRepository accountRepository;
    private final AccountId from;
    private final AccountId to;
    private final Money amount;
    private TransferRecord record;
    
    @Override
    public Void execute() {
        Account fromAccount = accountRepository.findById(from);
        Account toAccount = accountRepository.findById(to);
        
        fromAccount.debit(amount);
        toAccount.credit(amount);
        
        record = new TransferRecord(from, to, amount, Instant.now());
        accountRepository.save(fromAccount);
        accountRepository.save(toAccount);
        
        return null;
    }
    
    @Override
    public void undo() {
        if (record != null) {
            Account fromAccount = accountRepository.findById(from);
            Account toAccount = accountRepository.findById(to);
            
            fromAccount.credit(amount);  // Reverse
            toAccount.debit(amount);      // Reverse
            
            accountRepository.save(fromAccount);
            accountRepository.save(toAccount);
        }
    }
    
    @Override
    public String getDescription() {
        return String.format("Transfer %s from %s to %s", amount, from, to);
    }
}

// Invoker with history
@Service
public class CommandExecutor {
    private final List<Command<?>> history = new ArrayList<>();
    
    public <T> T execute(Command<T> command) {
        T result = command.execute();
        history.add(command);
        return result;
    }
    
    public void undoLast() {
        if (!history.isEmpty()) {
            Command<?> command = history.remove(history.size() - 1);
            command.undo();
        }
    }
}
```

## Modern Java Patterns

### Optional for Null Safety

```java
// ❌ Bad
public Customer findCustomer(String id) {
    if (id == null) return null;
    return repository.findById(id);  // Could be null
}

// ✅ Good
public Optional<Customer> findCustomer(String id) {
    return Optional.ofNullable(id)
        .flatMap(repository::findById);
}

// Usage
findCustomer(id)
    .map(Customer::getEmail)
    .ifPresent(emailService::sendNewsletter);
```

### Functional Interface for Lambdas

```java
@FunctionalInterface
public interface Validator<T> {
    ValidationResult validate(T input);
    
    default Validator<T> andThen(Validator<T> other) {
        return input -> {
            ValidationResult result = this.validate(input);
            return result.isValid() ? other.validate(input) : result;
        };
    }
}

// Usage
Validator<Order> validator = new OrderAmountValidator()
    .andThen(new OrderItemValidator())
    .andThen(new CustomerStatusValidator());
```

## Pattern Selection Guide

| Problem | Pattern | Key Indicator |
|---------|---------|---------------|
| Creating related objects | Factory Method | Multiple product families |
| Complex object construction | Builder | 4+ optional parameters |
| Incompatible interfaces | Adapter | Third-party integration |
| Adding behavior dynamically | Decorator | Cross-cutting concerns |
| Simplifying complex API | Facade | Multiple service calls |
| Swappable algorithms | Strategy | Switch statements on type |
| State change notifications | Observer | Event-driven architecture |
| Recording operations | Command | Undo/audit requirements |

## Anti-Patterns

**Pattern Abuse:**
- Singleton for everything (use dependency injection)
- Abstract Factory for simple cases (over-engineering)
- Observer chains (memory leaks, debugging hell)

**Common Mistakes:**
- Tight coupling in pattern implementation
- Not using interfaces for flexibility
- Hard-coding concrete classes
