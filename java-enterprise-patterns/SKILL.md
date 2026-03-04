---
name: java-enterprise-patterns
description: Use when implementing enterprise Java features requiring distributed coordination, caching, transactions, or high-performance patterns
---

# Java Enterprise Patterns

## Overview

Production-proven patterns for enterprise Java development: distributed locking, multi-level caching, TCC transactions, and high-concurrency handling.

## Distributed Locking

### Redisson @DistributeLock Pattern
```java
/**
 * 分布式锁注解
 * 基于 Redisson 实现
 */
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface DistributeLock {
    String keyExpression();  // SpEL表达式
    String scene();          // 锁的场景标识
    long waitTime() default 5;    // 等待时间（秒）
    long leaseTime() default 30;  // 租约时间（秒）
}

// 使用示例
@Service
public class UserService {
    
    @DistributeLock(keyExpression = "#telephone", scene = "USER_REGISTER")
    @Transactional(rollbackFor = Exception.class)
    public UserOperatorResponse register(String telephone, String inviteCode) {
        // 同一手机号并发注册时，只有一个请求能执行
        // 锁的 key: LOCK:USER_REGISTER:{telephone}
    }
}
```

### Manual Lock Pattern
```java
@Service
public class InviteService {
    @Autowired
    private RedissonClient redissonClient;
    
    private void updateInviteRank(String inviterId) {
        RLock lock = redissonClient.getLock("inviteRank:" + inviterId);
        lock.lock();
        try {
            // 更新排行榜逻辑
        } finally {
            lock.unlock();
        }
    }
}
```

## Multi-Level Caching

### JetCache Configuration
```java
@Configuration
public class CacheConfiguration {
    
    @Bean
    public Cache<String, User> idUserCache(CacheManager cacheManager) {
        QuickConfig qc = QuickConfig.newBuilder(":user:cache:id:")
                .cacheType(CacheType.BOTH)           // LOCAL + REMOTE
                .expire(Duration.ofHours(2))
                .syncLocal(true)                      // 本地缓存同步
                .build();
        return cacheManager.getOrCreateCache(qc);
    }
}
```

### Cache Annotations
```java
@Service
public class UserService {
    
    /**
     * 查询缓存（自动缓存空值防止缓存穿透）
     */
    @Cached(
        name = ":user:cache:id:", 
        cacheType = CacheType.BOTH,
        key = "#userId",
        cacheNullValue = true
    )
    @CacheRefresh(refresh = 60, timeUnit = TimeUnit.MINUTES)
    public User findById(Long userId) {
        return userMapper.findById(userId);
    }
    
    /**
     * 更新时失效缓存
     */
    @CacheInvalidate(name = ":user:cache:id:", key = "#request.userId")
    @Transactional(rollbackFor = Exception.class)
    public UserOperatorResponse modify(UserModifyRequest request) {
        // 更新逻辑
    }
}
```

### Delayed Double Delete Pattern
```java
@Service
public class UserCacheDelayDeleteService {
    
    @Autowired
    private ThreadPoolExecutor delayDeleteExecutor;
    
    /**
     * 延迟双删策略
     * 解决数据库与缓存不一致问题
     */
    public void delayedCacheDelete(Cache<String, User> cache, User user) {
        String userId = user.getId().toString();
        
        delayDeleteExecutor.execute(() -> {
            try {
                Thread.sleep(500);  // 延迟500ms
                cache.remove(userId);
                log.info("Delayed cache delete success, userId={}", userId);
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
                log.error("Delayed cache delete interrupted", e);
            }
        });
    }
}

// 使用
@Service
public class UserService {
    public UserOperatorResponse freeze(Long userId) {
        // 第一次删除缓存
        idUserCache.remove(userId.toString());
        
        // 更新数据库
        updateDatabase(userId, UserStateEnum.FROZEN);
        
        // 第二次延迟删除（处理并发读导致的不一致）
        userCacheDelayDeleteService.delayedCacheDelete(idUserCache, user);
    }
}
```

## Bloom Filter

```java
@Service
public class UserCheckService {
    
    @Autowired
    private RedissonClient redissonClient;
    
    private RBloomFilter<String> nickNameBloomFilter;
    
    @PostConstruct
    public void init() {
        nickNameBloomFilter = redissonClient.getBloomFilter("nickName");
        if (!nickNameBloomFilter.isExists()) {
            // 预期数据量10万，误判率1%
            nickNameBloomFilter.tryInit(100000L, 0.01);
        }
    }
    
    /**
     * 检查昵称是否存在
     * 先查布隆过滤器，存在再查数据库
     */
    public boolean nickNameExist(String nickName) {
        if (nickNameBloomFilter != null && nickNameBloomFilter.contains(nickName)) {
            // 可能存在，二次确认
            return userMapper.findByNickname(nickName) != null;
        }
        return false;  // 一定不存在
    }
    
    public void addNickName(String nickName) {
        if (nickName != null) {
            nickNameBloomFilter.add(nickName);
        }
    }
}
```

## TCC Distributed Transaction

### TCC Interface Definition
```java
public interface InventoryTccService {
    /**
     * Try: 预留资源
     */
    boolean tryDecrease(InventoryRequest request);
    
    /**
     * Confirm: 确认扣减
     */
    boolean confirmDecrease(InventoryRequest request);
    
    /**
     * Cancel: 释放预留
     */
    boolean cancelDecrease(InventoryRequest request);
}
```

### TCC Implementation
```java
@Service
@Slf4j
public class InventoryTccServiceImpl implements InventoryTccService {
    
    @Autowired
    private InventoryMapper inventoryMapper;
    
    @Autowired
    private TransactionLogService transactionLogService;
    
    @Override
    @Transactional(rollbackFor = Exception.class)
    public boolean tryDecrease(InventoryRequest request) {
        String txId = request.getTransactionId();
        
        // 幂等性检查
        if (transactionLogService.exists(txId)) {
            return true;
        }
        
        // 1. 扣减可用库存
        int affected = inventoryMapper.decreaseAvailable(request.getGoodsId(), request.getQuantity());
        if (affected == 0) {
            return false;  // 库存不足
        }
        
        // 2. 增加预留库存
        inventoryMapper.increaseReserved(request.getGoodsId(), request.getQuantity());
        
        // 3. 记录事务日志
        transactionLogService.record(txId, "TRY", request);
        
        return true;
    }
    
    @Override
    @Transactional(rollbackFor = Exception.class)
    public boolean confirmDecrease(InventoryRequest request) {
        String txId = request.getTransactionId();
        
        // 幂等性检查
        if (transactionLogService.isConfirmed(txId)) {
            return true;
        }
        
        // 1. 扣减预留库存
        inventoryMapper.decreaseReserved(request.getGoodsId(), request.getQuantity());
        
        // 2. 更新事务日志状态
        transactionLogService.updateStatus(txId, "CONFIRMED");
        
        return true;
    }
    
    @Override
    @Transactional(rollbackFor = Exception.class)
    public boolean cancelDecrease(InventoryRequest request) {
        String txId = request.getTransactionId();
        
        // 幂等性检查
        if (transactionLogService.isCancelled(txId)) {
            return true;
        }
        
        // 1. 恢复可用库存
        inventoryMapper.increaseAvailable(request.getGoodsId(), request.getQuantity());
        
        // 2. 扣减预留库存
        inventoryMapper.decreaseReserved(request.getGoodsId(), request.getQuantity());
        
        // 3. 更新事务日志状态
        transactionLogService.updateStatus(txId, "CANCELLED");
        
        return true;
    }
}
```

### TCC Orchestration Pattern
```java
@Service
@Slf4j
public class TradeApplicationService {
    
    private static final int MAX_RETRY_TIMES = 2;
    
    @Autowired
    private InventoryTccService inventoryTccService;
    
    @Autowired
    private OrderTccService orderTccService;
    
    @Autowired
    private StreamProducer streamProducer;
    
    public OrderResponse normalBuy(OrderCreateRequest request) {
        // ========== Try Phase ==========
        boolean trySuccess = true;
        try {
            trySuccess = inventoryTccService.tryDecrease(request);
            Assert.isTrue(trySuccess, "Inventory try failed");
            
            trySuccess = orderTccService.tryCreate(request);
            Assert.isTrue(trySuccess, "Order try failed");
        } catch (Exception e) {
            trySuccess = false;
            log.error("Try phase failed", e);
        }
        
        // Try失败，发送取消消息异步补偿
        if (!trySuccess) {
            streamProducer.send("normalBuyCancel-out-0", 
                              request.getGoodsType().name(), 
                              JSON.toJSONString(request));
            return OrderResponse.fail(TCC_TRY_FAILED);
        }
        
        // ========== Confirm Phase ==========
        boolean confirmSuccess = false;
        int retryCount = 0;
        
        // 最大努力执行
        while (!confirmSuccess && retryCount < MAX_RETRY_TIMES) {
            try {
                confirmSuccess = inventoryTccService.confirmDecrease(request);
                confirmSuccess &= orderTccService.confirmCreate(request);
            } catch (Exception e) {
                retryCount++;
                confirmSuccess = false;
                log.error("Confirm failed, retry={}", retryCount, e);
            }
        }
        
        // Confirm失败，发送延迟检查消息
        if (!confirmSuccess) {
            streamProducer.send("normalBuyPreCancel-out-0",
                              request.getGoodsType().name(),
                              JSON.toJSONString(request),
                              DELAY_LEVEL_1_M);  // 延迟1分钟
            return OrderResponse.fail(TCC_CONFIRM_FAILED);
        }
        
        return OrderResponse.success(request.getOrderId());
    }
}
```

## Delayed Messages

```java
@Service
public class StreamProducer {
    
    // RocketMQ 延迟级别
    public static final int DELAY_LEVEL_1_S = 1;    // 1s
    public static final int DELAY_LEVEL_5_S = 2;    // 5s
    public static final int DELAY_LEVEL_10_S = 3;   // 10s
    public static final int DELAY_LEVEL_30_S = 4;   // 30s
    public static final int DELAY_LEVEL_1_M = 5;    // 1m
    public static final int DELAY_LEVEL_2_M = 6;    // 2m
    
    @Autowired
    private StreamBridge streamBridge;
    
    public void send(String binding, String tag, String payload, int delayLevel) {
        Message<String> message = MessageBuilder
                .withPayload(payload)
                .setHeader("TAGS", tag)
                .setHeader("DELAY", delayLevel)
                .build();
        
        streamBridge.send(binding, message);
    }
}

// 使用场景：订单超时取消
@Service
public class OrderService {
    public void createOrder(OrderRequest request) {
        // 创建订单
        orderMapper.insert(order);
        
        // 发送延迟消息（15分钟后检查）
        streamProducer.send("orderTimeout-out-0",
                          order.getOrderId(),
                          JSON.toJSONString(request),
                          DELAY_LEVEL_15_M);
    }
}

// 延迟消息监听
@Component
@Slf4j
public class OrderTimeoutListener {
    @StreamListener("orderTimeout-in-0")
    public void onMessage(String payload) {
        OrderRequest request = JSON.parseObject(payload, OrderRequest.class);
        
        // 检查订单状态，如果还是未支付则取消
        Order order = orderMapper.selectById(request.getOrderId());
        if (order.getStatus() == OrderStatus.UNPAID) {
            cancelOrder(order);
        }
    }
}
```

## BaseEntity Design

```java
@Data
public abstract class BaseEntity implements Serializable {
    private static final long serialVersionUID = 1L;
    
    @TableId(type = IdType.AUTO)
    private Long id;
    
    @TableLogic
    @TableField(fill = FieldFill.INSERT)
    private Integer deleted;
    
    @Version
    @TableField(fill = FieldFill.INSERT)
    private Integer lockVersion;
    
    @TableField(fill = FieldFill.INSERT)
    private Date gmtCreate;
    
    @TableField(fill = FieldFill.INSERT_UPDATE)
    private Date gmtModified;
}
```

## Common Mistakes

| Mistake | Correction |
|---------|------------|
| Lock without unlock | Always use try-finally |
| Cache without invalidation | Update DB → Invalidate Cache |
| TCC without idempotency | Check transaction log first |
| Bloom filter without DB check | Filter says "maybe" → DB confirms |
| Delayed message without handler | Must implement consumer |

## Quick Reference

```java
// Distributed lock
@DistributeLock(keyExpression = "#userId", scene = "ORDER_CREATE")

// Cache
@Cached(name = ":cache:", key = "#id")
@CacheInvalidate(name = ":cache:", key = "#id")

// TCC
public boolean tryXxx() { /* reserve resource */ }
public boolean confirmXxx() { /* commit */ }
public boolean cancelXxx() { /* rollback */ }

// Delayed message
streamProducer.send(binding, tag, payload, DELAY_LEVEL_1_M);
```
