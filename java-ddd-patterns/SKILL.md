---
name: java-ddd-patterns
description: Use when implementing Domain-Driven Design in Java, organizing business logic, or designing layered architectures
---

# Java DDD Patterns

## Overview

基于 微服务商城 项目的领域驱动设计（DDD）实践指南，提供分层架构、充血模型、错误处理等核心模式的可落地方案。

## 分层架构

```
mall-xxx/
├── controller/           # 表现层 - HTTP 接口入口
├── application/          # 应用层 - 应用服务，编排领域服务
├── domain/               # 领域层 - 核心业务逻辑（充血模型）
│   ├── entity/           # 领域实体（含业务行为方法）
│   │   └── convertor/    # 实体转换器（MapStruct）
│   ├── service/          # 领域服务
│   ├── event/            # 领域事件
│   └── statemachine/     # 状态机
├── facade/               # 门面层 - RPC 接口实现
├── infrastructure/       # 基础设施层
│   ├── mapper/           # MyBatis Mapper
│   ├── exception/        # 异常定义
│   └── config/           # 配置类
├── param/                # 请求参数对象
└── vo/                   # 视图对象
```

### 各层职责

| 层级 | 职责 | 依赖方向 |
|------|------|----------|
| Controller | 接收 HTTP 请求，参数校验，调用 Application Service | → Application |
| Application | 业务流程编排，事务控制，调用 Domain Service | → Domain |
| Domain | 核心业务逻辑，实体行为，领域规则 | → Infrastructure（抽象） |
| Infrastructure | 数据库访问，外部服务，技术实现 | 无 |

## 充血领域模型

**核心原则**：实体类包含业务行为方法，而非仅 getter/setter 的贫血模型。

### 示例：User 实体

```java
@Setter
@Getter
@TableName("users")
public class User extends BaseEntity {
    private String nickName;
    private String passwordHash;
    private UserStateEnum state;
    private String telephone;
    private Boolean certification;
    private String realName;
    private String idCardNo;
    private UserRole userRole;

    // 注册行为
    public User register(String telephone, String nickName, String password, 
                         String inviteCode, String inviterId) {
        this.setTelephone(telephone);
        this.setNickName(nickName);
        this.setPasswordHash(DigestUtil.md5Hex(password));
        this.setState(UserStateEnum.INIT);
        this.setUserRole(UserRole.CUSTOMER);
        this.setInviteCode(inviteCode);
        this.setInviterId(inviterId);
        return this;
    }

    // 实名认证行为
    public User auth(String realName, String idCard) {
        this.setRealName(realName);
        this.setIdCardNo(idCard);
        this.setCertification(true);
        this.setState(UserStateEnum.AUTH);
        return this;
    }

    // 激活账户行为
    public User active(String blockChainUrl, String blockChainPlatform) {
        this.setBlockChainUrl(blockChainUrl);
        this.setBlockChainPlatform(blockChainPlatform);
        this.setState(UserStateEnum.ACTIVE);
        return this;
    }

    // 业务规则判断
    public boolean canModifyInfo() {
        return state == UserStateEnum.INIT 
            || state == UserStateEnum.AUTH 
            || state == UserStateEnum.ACTIVE;
    }
}
```

### 充血 vs 贫血

```java
// ❌ 贫血模型 - 业务逻辑散落在 Service 中
public class UserService {
    public void register(User user, String telephone, String password) {
        user.setTelephone(telephone);
        user.setPasswordHash(DigestUtil.md5Hex(password));
        user.setState(UserStateEnum.INIT);
        // 业务逻辑泄露到服务层
    }
}

// ✅ 充血模型 - 业务逻辑内聚在实体中
public class User {
    public User register(String telephone, String password) {
        // 实体自己控制状态变更
        this.setTelephone(telephone);
        this.setPasswordHash(DigestUtil.md5Hex(password));
        this.setState(UserStateEnum.INIT);
        return this;
    }
}
```

## 错误码体系

### 统一错误码接口

```java
public interface ErrorCode {
    String getCode();
    String getMessage();
}
```

### 业务错误码枚举

```java
public enum UserErrorCode implements ErrorCode {
    DUPLICATE_TELEPHONE_NUMBER("DUPLICATE_TELEPHONE_NUMBER", "重复电话号码"),
    USER_NOT_EXIST("USER_NOT_EXIST", "用户不存在"),
    USER_STATUS_IS_NOT_INIT("USER_STATUS_IS_NOT_INIT", "用户状态不能进行认证"),
    USER_PASSWD_CHECK_FAIL("USER_PASSWD_CHECK_FAIL", "用户密码校验失败");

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
```

### 业务异常类

```java
public class UserException extends BizException {
    public UserException(UserErrorCode errorCode) {
        super(errorCode.getCode(), errorCode.getMessage());
    }
}

// 使用方式
if (user == null) {
    throw new UserException(USER_NOT_EXIST);
}
```

## 统一响应封装

### 单个对象响应

```java
public class SingleResponse<T> {
    private boolean success;
    private String responseCode;
    private String responseMessage;
    private T data;

    public static <T> SingleResponse<T> success(T data) { ... }
    public static <T> SingleResponse<T> error(String code, String message) { ... }
}
```

### 分页响应

```java
public class PageResponse<T> {
    private List<T> data;
    private long total;
    private long current;
    private long pageSize;
}
```

### Controller 层封装

```java
@RestController
@RequestMapping("user")
public class UserController {

    @GetMapping("/getUserInfo")
    public Result<UserInfo> getUserInfo() {
        String userId = (String) StpUtil.getLoginId();
        User user = userService.findById(Long.valueOf(userId));
        if (user == null) {
            throw new UserException(USER_NOT_EXIST);
        }
        return Result.success(UserConvertor.INSTANCE.mapToVo(user));
    }
}
```

## 对象转换（MapStruct）

### 定义转换器

```java
@Mapper(componentModel = "spring")
public interface UserConvertor {
    UserConvertor INSTANCE = Mappers.getMapper(UserConvertor.class);

    // Entity → VO
    UserInfo mapToVo(User user);

    // Param → Entity
    User mapToEntity(UserModifyParam param);

    // Entity → DTO
    UserDTO mapToDto(User user);
}
```

### 使用转换器

```java
// Controller 层
public Result<UserInfo> getUserInfo() {
    User user = userService.findById(userId);
    return Result.success(UserConvertor.INSTANCE.mapToVo(user));
}

// Application 层
public UserOperatorResponse auth(UserAuthRequest request) {
    User user = userRepository.findById(request.getUserId());
    user.auth(request.getRealName(), request.getIdCard());
    userRepository.save(user);
    return UserConvertor.INSTANCE.mapToResponse(user);
}
```

## 全局异常处理

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(BizException.class)
    public Result<Void> handleBizException(BizException e) {
        return Result.error(e.getCode(), e.getMessage());
    }

    @ExceptionHandler(Exception.class)
    public Result<Void> handleException(Exception e) {
        log.error("系统异常", e);
        return Result.error("SYSTEM_ERROR", "系统繁忙，请稍后重试");
    }
}
```

## Application Service 编排示例

```java
@Service
@Slf4j
public class PayApplicationService {

    @Autowired
    private PayOrderService payOrderService;

    @Autowired
    private OrderFacadeService orderFacadeService;

    @Autowired
    private GoodsFacadeService goodsFacadeService;

    @GlobalTransactional(rollbackFor = Exception.class)
    public boolean paySuccess(PaySuccessEvent paySuccessEvent) {
        // 1. 查询支付单
        PayOrder payOrder = payOrderService.queryByOrderId(paySuccessEvent.getPayOrderId());
        if (payOrder.isPaid()) {
            return true; // 幂等处理
        }

        // 2. 查询订单状态
        SingleResponse<TradeOrderVO> response = orderFacadeService
            .getTradeOrder(payOrder.getBizNo());

        // 3. 推进订单状态到支付成功
        OrderResponse orderResponse = orderFacadeService.paySuccess(
            getOrderPayRequest(paySuccessEvent, payOrder)
        );

        // 4. 扣减库存/创建藏品
        GoodsSaleResponse goodsSaleResponse = goodsFacadeService
            .paySuccess(getGoodsSaleRequest(tradeOrderVO));

        // 5. 推进支付状态
        Boolean result = payOrderService.paySuccess(paySuccessEvent);
        Assert.isTrue(result, () -> new BizException(PAY_SUCCESS_NOTICE_FAILED));

        return true;
    }
}
```

## 常见错误

### 1. 贫血模型

```java
// ❌ 实体只有 getter/setter
public class Order {
    private BigDecimal amount;
    private OrderStatus status;
    // 只有 getter/setter
}

// ❌ 业务逻辑在 Service
public class OrderService {
    public void pay(Order order) {
        if (order.getStatus() != OrderStatus.UNPAID) {
            throw new BizException(ORDER_STATUS_ERROR);
        }
        order.setStatus(OrderStatus.PAID);
        order.setPayTime(new Date());
    }
}

// ✅ 改进：业务逻辑移入实体
public class Order {
    public void pay() {
        if (this.status != OrderStatus.UNPAID) {
            throw new BizException(ORDER_STATUS_ERROR);
        }
        this.status = OrderStatus.PAID;
        this.payTime = new Date();
    }
}
```

### 2. 跨层调用

```java
// ❌ Controller 直接调用 Repository
@RestController
public class UserController {
    @Autowired
    private UserMapper userMapper; // 错误：跳过 Domain 层

    @GetMapping("/user")
    public User getUser(Long id) {
        return userMapper.selectById(id);
    }
}

// ✅ 正确调用链
Controller → Application Service → Domain Service → Repository
```

### 3. 错误码不规范

```java
// ❌ 硬编码错误信息
throw new RuntimeException("用户不存在");

// ✅ 使用统一错误码
throw new UserException(USER_NOT_EXIST);
```

## 快速参考

| 场景 | 推荐做法 |
|------|----------|
| 实体行为 | 方法定义在 Entity 内部 |
| 业务规则 | 实体内的判断方法（如 canModifyInfo） |
| 跨实体操作 | Domain Service 协调 |
| 事务控制 | Application Service 层 @GlobalTransactional |
| 对象转换 | MapStruct 接口定义 |
| 错误处理 | ErrorCode 枚举 + BizException |
| 响应封装 | SingleResponse / PageResponse |
| 参数校验 | Controller 层 @Valid |
