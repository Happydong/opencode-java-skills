---
name: java-code-style
description: Use when writing Java code and need to follow consistent naming, formatting, and defensive programming conventions
---

# Java Code Style

## Overview

Consistent code style conventions for Java enterprise development based on proven practices from large-scale projects.

## Naming Conventions

### Class Names
- **PascalCase**, noun-based, descriptive
- Examples: `UserService`, `OrderController`, `GlobalWebExceptionHandler`

### Method Names
- **camelCase**, verb-first, action-oriented
- Examples: `register()`, `decreaseInventory()`, `findById()`

### Variable Names
- **camelCase**, meaningful, avoid abbreviations
- Examples: `userId`, `orderItems`, `transactionLog`

### Constants
- **UPPER_SNAKE_CASE**, descriptive
- Examples:
```java
private static final int MAX_RETRY_TIMES = 2;
private static final String DEFAULT_NICK_NAME_PREFIX = "藏家_";
```

### Package Names
- **lowercase**, reverse domain, organized by module and layer
- Pattern: `cn.hollis.nft.turbo.{module}.{layer}`
- Examples:
```
cn.hollis.nft.turbo.user.domain.service
cn.hollis.nft.turbo.order.infrastructure.mapper
cn.hollis.nft.turbo.web.handler
```

## Code Organization

### Class Structure Order
```java
@Slf4j
@Service
public class UserService extends ServiceImpl<UserMapper, User> implements InitializingBean {
    // 1. Static constants
    private static final String DEFAULT_PREFIX = "USER_";
    
    // 2. Instance fields with @Autowired
    @Autowired
    private UserMapper userMapper;
    
    @Autowired
    private RedissonClient redissonClient;
    
    // 3. Lifecycle methods (if needed)
    @PostConstruct
    public void init() { }
    
    // 4. Public business methods
    public UserOperatorResponse register(String telephone) { }
    
    // 5. Private helper methods
    private boolean validatePhone(String phone) { }
}
```

## Defensive Programming

### Assert Usage (Hutool)
```java
// Good - with supplier for lazy evaluation
Assert.notNull(user, () -> new UserException(USER_NOT_EXIST));
Assert.isTrue(user.getState() == UserStateEnum.AUTH, 
              () -> new UserException(USER_STATUS_IS_NOT_AUTH));

// Avoid - immediate object creation (always creates exception object)
Assert.notNull(user, new UserException(USER_NOT_EXIST));
```

### Null Handling
```java
// Use Optional for nullable returns
public Optional<User> findById(Long userId) {
    return Optional.ofNullable(userMapper.selectById(userId));
}

// Early return pattern
public void process(User user) {
    if (user == null) {
        return;
    }
    // process logic
}
```

## Logging Standards

### Logger Declaration
```java
@Slf4j
public class TradeApplicationService {
    // Lombok @Slf4j generates: private static final Logger log = LoggerFactory.getLogger(...)
}
```

### Log Levels
| Level | Usage |
|-------|-------|
| ERROR | Exceptions, failures requiring immediate attention |
| WARN | Unexpected conditions, recoverable errors |
| INFO | Business operations, state changes |
| DEBUG | Detailed diagnostics (development only) |

### Log Content
```java
// Good - contextual information
log.info("开始执行购买流程, userId={}, goodsId={}", userId, goodsId);
log.error("订单创建失败, orderId={}, error={}", orderId, e.getMessage(), e);

// Avoid - vague messages
log.info("开始");
log.error("出错了");
```

## Exception Handling

### Custom Exception Pattern
```java
// ErrorCode interface
public interface ErrorCode {
    String getCode();
    String getMessage();
}

// Module-specific enum
public enum UserErrorCode implements ErrorCode {
    USER_NOT_EXIST("USER_NOT_EXIST", "用户不存在"),
    DUPLICATE_PHONE("DUPLICATE_PHONE", "手机号已存在");
    
    private final String code;
    private final String message;
    
    UserErrorCode(String code, String message) {
        this.code = code;
        this.message = message;
    }
    
    @Override
    public String getCode() { return code; }
    
    @Override
    public String getMessage() { return message; }
}

// Custom exception
public class BizException extends RuntimeException {
    private final ErrorCode errorCode;
    
    public BizException(ErrorCode errorCode) {
        super(errorCode.getMessage());
        this.errorCode = errorCode;
    }
}
```

## Annotations Style

### Class-Level Annotations
```java
@Slf4j
@Service
@Transactional(rollbackFor = Exception.class)
public class UserService { }
```

### Method-Level Annotations
```java
@CacheInvalidate(name = ":user:cache:id:", key = "#userId")
@Transactional(rollbackFor = Exception.class)
public UserOperatorResponse modify(UserModifyRequest request) { }
```

### Field-Level Annotations
```java
@Autowired
private UserMapper userMapper;

@DubboReference
private OrderFacadeService orderFacadeService;
```

## Comments Style

### Class Comment
```java
/**
 * 用户服务
 * 处理用户注册、认证、状态管理等核心业务
 *
 * @author hollis
 */
public class UserService { }
```

### Method Comment (for public APIs)
```java
/**
 * 用户注册
 *
 * @param telephone 手机号
 * @param inviteCode 邀请码（可选）
 * @return 操作结果
 */
public UserOperatorResponse register(String telephone, String inviteCode) { }
```

### Inline Comments
```java
// 1、扣减Redis库存
inventoryFacadeService.decrease(request);

// 2、创建订单
orderFacadeService.create(orderRequest);
```

## Common Mistakes

| Mistake | Correction |
|---------|------------|
| `log.error("error" + e)` | `log.error("error", e)` - Pass exception as parameter |
| `Assert.notNull(obj, new Exception())` | `Assert.notNull(obj, () -> new Exception())` - Use supplier |
| `if (user != null && user.getName() != null)` | Use Optional or early return |
| `String userId` for Long type | Match type: `Long userId` |
| `List list = new ArrayList()` | `List<String> list = new ArrayList<>()` - Use generics |

## Quick Reference

```java
// Constants
private static final int MAX_COUNT = 100;

// Logger
@Slf4j
public class MyService {
    // Autowired fields
    @Autowired
    private UserMapper userMapper;
    
    // Assert validation
    Assert.notNull(user, () -> new BizException(USER_NOT_EXIST));
    
    // Log with context
    log.info("Processing userId={}", userId);
    log.error("Failed", exception);
}
```
