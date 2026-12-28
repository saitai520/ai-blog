# AOP与代理机制：事务失效的根源

**结论先行**：Spring的AOP是**运行期代理**——容器给你的不是原对象，是实现同接口（JDK动态代理）或继承同类型（CGLIB）的子类/壳对象，切面逻辑织入在代理对原对象的**调用转发**路径上。这一句话解释了Spring一半的"失效"问题：**凡是不经过代理的调用——this自调用、final/private方法、new出来的对象——切面全部不存在**。@Transactional、@Async、@Cacheable的失效场景，本质都是"代理没拦到那次调用"。理解代理的拦截模型，失效问题从"背清单"变成"推导"。

## 一、两种代理：选择逻辑与真实差异

**JDK动态代理**：运行期用反射生成实现目标接口的类（`Proxy.newProxyInstance`），所有方法调用转发到一个`InvocationHandler`。硬约束：**必须有接口**——代理类的父类是`java.lang.reflect.Proxy`，只能用实现接口的方式对齐类型。

**CGLIB**：运行期用字节码生成（Spring 6+ 内部已内置自己的字节码引擎，不再依赖外置CGLIB，概念上沿用此名）目标类的**子类**，覆写非final方法织入拦截。硬约束：**类和被拦截方法不能是final**——final类无法继承，final方法无法覆写；private方法子类不可见，同样无法拦截。

Spring Boot的默认选择：**优先CGLIB**（`proxyTargetClass=true`是默认），没有接口的类也能代理、类型转换不报错。JDK代理的优势场景：代理接口本身就是编程契约时（如基础设施组件），以及反射调用链的性能——现代版本两者差距已小，以JDK当前版本基准为准，**选型问题已经被Boot的默认值终结，剩下的只有约束边界**：

| 边界 | 后果 |
|---|---|
| final方法 | CGLIB静默不拦截（走原方法），**无任何警告** |
| private方法 | 同上，静默跳过 |
| final类 | 启动报错（无法生成子类） |
| static方法 | 代理无从拦截，永远不走切面 |

"静默不拦截"是最危险的边界：不报错、逻辑直通、事务悄然丢失。

## 二、代理对象的生成时机与拦截模型

代理在Bean初始化完成后生成（上一篇的`getEarlyBeanReference`是循环依赖时的提前例外）。`AbstractAutoProxyCreator`在postProcessAfterInitialization里：按切点表达式（AspectJ表达式）匹配当前Bean的方法，命中则包装成`ProxyFactory`生成代理，**代理替换原对象放入一级缓存**——容器里、你注入到手里的，都是代理。

调用时的拦截链模型（以CGLIB为例，`DynamicAdvisedInterceptor`）：

```java
// 代理方法的真实执行逻辑（简化）
List<Object> chain = this.advised.getInterceptorsAndDynamicInterceptionAdvice(method, targetClass);
if (chain.isEmpty()) {
    return invokeTarget(target, args);        // 无切面命中：直接反射调原方法
}
return new CglibMethodInvocation(target, method, args, chain).proceed();
```

**proceed()是责任链**：每个拦截器执行自己的before逻辑，调`proceed()`放行到下一个，返回后执行after逻辑。事务拦截器`TransactionInterceptor`就在这条链上：proceed之前开事务（获取连接、setAutoCommit(false)），链路正常走完提交、抛RuntimeException则回滚。

多个切面命中同一方法时的顺序：`@Order`控制，数字越小越外层。典型组合——自定义日志切面order=1、事务order=2，则日志在外层、事务在内层：日志能记录到事务提交后的最终结果；反过来事务在外层时，日志记录发生在事务内，记录了但事务可能随后回滚——**切面顺序决定了"谁看到的是最终事实"**。

## 三、this自调用：为什么绕过代理

失效之王，机理一句话：**代理只拦截"别人从外面调代理对象"的调用；对象内部this指向原始对象，不是代理**。

```java
@Service
public class OrderService {
    @Transactional
    public void createOrder(Order o) { ... }

    public void batchCreate(List<Order> orders) {
        for (Order o : orders) {
            this.createOrder(o);   // 失效！this是原始对象，不经代理，事务拦截器不在路径上
        }
    }
}
```

`this.createOrder(o)`编译后就是普通虚方法调用，落到原始对象上——没有代理壳、没有拦截链、没有事务。而且**性能上还丢了反射转发的开销，所以它"能跑"，只是语义丢了**——比报错更隐蔽。

三种修法，按推荐排序：

1. **自注入**（最小改动）：

```java
@Service
public class OrderService {
    @Autowired @Lazy
    private OrderService self;          // 注入的是代理

    public void batchCreate(List<Order> orders) {
        for (Order o : orders) self.createOrder(o);   // 走代理，事务生效
    }
}
```

2. **拆类**：把带切面注解的方法移到另一个Bean，依赖注入调用——结构最干净，也符合"切面方法通常是独立关注点"的直觉；
3. **AopContext**：`exposeProxy=true`后`((OrderService) AopContext.currentProxy()).createOrder(o)`——侵入小但依赖ThreadLocal与全局开关，新代码不建议。

同理推导@Async失效：`this.asyncMethod()`不经代理，任务在当前线程同步执行——你以为异步了，其实是同步，接口响应时间照旧。@Cacheable自调用同理，缓存注解形同虚设。

## 四、注解失效全家桶：统一归因

所有失效场景都可以归因到三个问题之一：**代理没拦到（调用路径）**、**拦截了但语义没生效（异常/线程模型）**、**对象根本不是代理（创建方式）**。

**归因一：调用路径不经代理**

- this自调用（上文）；
- **方法非public**：CGLIB覆写不了private；Spring 6起@Transactional对非public方法直接启动报错（早版本是静默失效——易错点：protected/package-private在不同版本行为不同，以Spring官方当前文档为准）；
- **final方法**：静默直通；
- **new出来的对象**：不走容器，没有代理。`new OrderService()`再调它的@Transactional方法，事务不存在；
- **static方法**：无实例无代理。

**归因二：拦截了但事务语义没生效**

- **异常被吞**：

```java
@Transactional
public void pay() {
    try {
        deduct();
    } catch (Exception e) {
        log.error("扣款失败", e);   // 吞掉！拦截链没看到异常，正常提交
    }
}
```

事务回滚的判定在`TransactionInterceptor`的链路出口，异常被方法内部catch，拦截器只看到正常返回——**提交了一个失败了一半的事务**。正确姿势：catch后`throw`重新抛出，或`TransactionAspectSupport.currentTransactionStatus().setRollbackOnly()`标记回滚；

- **rollbackFor默认规则**：默认只回滚`RuntimeException`和`Error`。受检异常（如`IOException`）抛出，事务**照常提交**——这是让EJB迁移过来的人最意外的一条。约定：写@Transactional显式带`rollbackFor = Exception.class`，把默认规则从心智负担变成固定姿势；
- **多线程**：事务绑定在ThreadLocal的连接上（第03篇Spring事务的主角），子线程里的DB操作用的是自己的连接，不在父事务内——父事务回滚不影响已提交的子线程写入；

**归因三：传播语义的边界**

- `REQUIRES_NEW`里外层异常回滚不影响内层已提交的新事务——但**内层执行时外层的连接与锁还占着**，内层如果操作同一行，等着的就是死锁或超时。失效归失效，代价归代价。

## 五、从代理机制看切面的边界

最后给一张"什么时候AOP救不了你"的清单，全部可从拦截模型推导：

- **同一次调用内的字段访问不走代理**——代理拦的是方法入口，字段读写永远直达；
- **代理对象无法被 instanceof 原类之外的类型区分**——JDK代理只实现接口，注入具体类时Boot默认CGLIB保证类型兼容，但序列化框架对代理类（含Cglib的字段拷贝）的处理要额外注意（如Jackson需处理代理的advised字段）；
- **切面是运行期织入**——意味着所有切面在启动期可配、可关（profile控制），这是相对编译期织入（AspectJ）的灵活性优势；代价是**只能拦截方法边界**，构造器、字段、对象创建都拦不到——需要更细粒度织入时，AspectJ编译期织入是另一套工具链，Spring只提供有限的@LoadTimeWeaving支持。

## 结尾

- AOP=运行期代理：JDK代理靠接口，CGLIB靠继承（Boot默认）；final/private静默直通是最大暗坑；
- 拦截模型：代理方法→拦截器责任链→proceed()转发原对象；事务拦截器在链上开/提交事务；
- this自调用失效的物理原因：对象内部this指向原始对象不经代理；修法排序：拆类>自注入>AopContext；
- 失效三归因：调用路径不经代理（new/static/final/private）、拦截了但异常被吞或rollbackFor默认只回RuntimeException、多线程连接不共享；
- 切面只能拦方法边界——运行期织入的灵活性换来的是织入点的窄边界。

下一篇把事务这条线走到底：@Transactional背后是AOP+ThreadLocal+数据库事务的三层配合，七大传播机制里REQUIRES_NEW与NESTED的底层差异——挂起与保存点，才是传播机制的真正分水岭。
