# Spring事务原理：传播机制与失效场景

**结论先行**：`@Transactional` 不是魔法，它是三层的组合——AOP拦截器负责入口、ThreadLocal负责"当前事务"的传递、数据库连接负责真正的回滚语义。七大传播机制在底层只归结为两种物理动作：挂起当前事务另取连接（REQUIRES_NEW），或在同一连接内设保存点（NESTED）。而全部失效场景，一半出在代理（自调用、非public），一半出在异常规则（默认只回滚RuntimeException与Error、异常被吞、跨线程无绑定）。把这层结构拆开，失效问题可以从症状直接推回原因。

## 一、事务的三层结构：拦截器、ThreadLocal、数据库

先明确各层的职责边界：

| 层 | 组件 | 职责 |
|---|---|---|
| 入口层 | TransactionInterceptor（AOP） | 开启事务、按传播机制决定"加入还是新建"、异常时回滚 |
| 传递层 | TransactionSynchronizationManager | 用ThreadLocal把"当前事务的连接"绑定到线程 |
| 执行层 | JDBC Connection / 数据库 | 真正执行 `SET autocommit=0`、`ROLLBACK`、`SAVEPOINT` |

以`DataSourceTransactionManager`为例，事务开启时做的事：

```java
// 摘自事务开启路径的核心逻辑（简化）
Connection con = dataSource.getConnection();
if (con.getAutoCommit()) {
    con.setAutoCommit(false);   // 事务的物理起点
}
// 把 ConnectionHolder 绑定到当前线程
TransactionSynchronizationManager.bindResource(
    obtainDataSource(), txObject.getConnectionHolder());
```

这个结构解释了一个重要边界：**事务上下文是线程私有的**。同一个线程内经过Spring的所有数据访问，取到的都是这条绑定连接；而子线程从`getConnection()`开始另起炉灶——多线程事务失效不是bug，是设计（见第五节）。

拦截器本身是标准的AOP环绕通知。方法调用被代理捕获后进入`invokeWithinTransaction`：开启事务→反射调用目标方法→捕获异常决定回滚→提交。没有注解的bean没有这个拦截器，这就是"代理类失效问题"的全部根源。

## 二、传播机制：枚举背后只有两种物理动作

七种传播行为：

| 传播行为 | 当前有事务 | 当前无事务 | 底层动作 |
|---|---|---|---|
| REQUIRED（默认） | 加入 | 新建 | 复用连接或新开连接 |
| REQUIRES_NEW | 挂起旧的，新建 | 新建 | **挂起+另取连接** |
| NESTED | 设保存点，加入 | 新建（同REQUIRED） | **同一连接内SAVEPOINT** |
| SUPPORTS | 加入 | 非事务运行 | 无 |
| NOT_SUPPORTED | 挂起旧的 | 非事务运行 | 挂起 |
| MANDATORY | 加入 | 抛异常 | 无 |
| NEVER | 抛异常 | 非事务运行 | 无 |

真正值得深挖的是REQUIRED、REQUIRES_NEW、NESTED三者，它们对应三种不同的物理语义：

**REQUIRED（加入）**：两个方法共用一条连接，外层回滚则内层一起回滚，内层抛异常标记rollback-only后，外层即使catch住也必然回滚——这是经典的`UnexpectedRollbackException`场景。原因：内层方法返回时，拦截器发现事务被标记为rollback-only，提交请求被数据库拒绝，Spring只能抛出异常告诉外层"你以为提交了，实际回滚了"。

**REQUIRES_NEW（挂起另开）**：物理动作是把当前事务的连接从ThreadLocal解绑挂起，从连接池再取一条新连接，新事务完全独立——内层回滚不影响外层已做的操作，外层回滚也不影响内层已提交的。代价有两笔：一是连接占用翻倍（两个事务各占一条连接），嵌套深时连接池可能耗尽；二是**数据库层面的锁竞争**：外层事务持有某行的锁未释放，内层事务在另一条连接上更新同一行，自己锁自己，直接死锁。REQUIRES_NEW只适合"日志、审计、通知"这类与主业务不共享行数据的操作。

**NESTED（保存点）**：物理动作是在**同一条连接**上执行`SAVEPOINT sp1`。内层回滚执行`ROLLBACK TO SAVEPOINT sp1`，只撤销保存点之后的操作，外层事务照常继续；外层回滚则内层一并消失。它不占额外连接、没有跨连接死锁问题，但边界也清楚：**数据库不支持保存点时（或用JpaTransactionManager时行为不同）不可用**，且内层"部分提交"不是真提交——外层失败，内层跟着蒸发。

一个数字算例区分REQUIRES_NEW与NESTED。订单方法内扣库存，库存方法分别用两种传播：

- REQUIRES_NEW：库存扣减在独立事务中**立即生效**；订单因后续步骤失败回滚，但库存已经扣了——数据不一致，除非这正是你要的语义（如独立扣减配额）。
- NESTED：订单回滚时库存扣减一并回滚——一致；但代价是扣库存的锁持有时间与整个订单事务等长，高并发下热点行竞争加剧。

选型的判据就一条：**内层结果的生效时机是否必须早于外层的成败**。必须→REQUIRES_NEW；否则NESTED或REQUIRED。

## 三、失效场景清单：从症状推原因

失效场景可以全部归因到前面三层结构上。逐条给出机制与修法：

**1. 自调用失效（最常见的误解源）**。同类中`methodA()`直接调用带`@Transactional`的`methodB()`，事务不生效。原因：`this.methodB()`走的是目标对象自身引用，不经过代理，拦截器根本没有机会介入。修法按优先级：拆到另一个bean（推荐，顺带解决职责问题）；注入自身代理（`@Lazy`自注入或`AopContext.currentProxy()`，后者需`exposeProxy=true`）；改用`TransactionTemplate`编程式事务。注意一个反向边界：**同类内的自调用失效，跨类调用（注入的bean）一定走代理、一定生效**——排查时先确认调用路径是否经过代理。

**2. 非public方法失效**。Spring的`@Transactional`默认只对public方法生效。机制原因：AOP拦截器的切入点匹配与事务属性的解析在默认配置下只识别public方法（protected/package可见方法加了注解被静默忽略）。Spring Framework 6.0起，**类级别的`@Transactional`可以作用于protected/package可见方法，但方法级别的注解仍只认public**——所以不是所有"非public失效"的说法都成立，具体以所用的Spring版本与代理方式（JDK代理/CGLIB）为准。

**3. 异常被吞失效**。事务方法内try-catch吃掉异常且不抛出，拦截器看不到异常，照常提交。回滚的触发信号是"异常穿越了拦截器边界"，被catch住的异常从未到达边界。修法：要么让异常抛出，要么手动`TransactionAspectSupport.currentTransactionStatus().setRollbackOnly()`。

**4. rollbackFor默认规则**。默认只对`RuntimeException`和`Error`回滚，受检异常（如`IOException`、自定义checked异常）**提交不回滚**。这条规则的设计逻辑：受检异常在Java的设计意图中是"调用方应当预期并处理的业务分支"（例如余额不足），视为正常业务结果而非系统错误；运行时异常则代表程序缺陷或不可预期的状态，回滚才是安全的默认。代价是这个默认与很多业务直觉相反——"扣款失败"往往就是业务分支，但你恰恰希望回滚。实践中的一致性做法：项目级约定所有事务注解显式写`rollbackFor = Exception.class`，把决策权从框架默认值收回。

**5. 多线程失效**。事务方法内开子线程执行数据库操作，子线程的异常不会触发主事务回滚，子线程的操作也不在主事务内。机制在第一节已说明：连接绑定在ThreadLocal，子线程取到的是新连接、新事务（且不在任何事务管理下，自动提交）。跨线程的"事务"只能用编程式事务分别管理，或改用消息表/事件机制达成最终一致——ThreadLocal结构决定了框架层无解。

**6. 代理方式相关的边界**。final方法：CGLIB通过子类继承覆写实现代理，final方法无法覆写，注解静默失效；private方法两种代理都无法增强。另外bean必须由Spring管理且通过代理调用，`new`出来的对象上注解自然是死的。

排查这类问题有一条机械路径：先确认调用走代理（跨bean？），再确认方法可见性与final修饰（能被覆写？），再确认异常是否穿越边界（catch了？异常类型在回滚规则内？），最后确认线程模型（子线程？）。四步走完，绝大多数"事务不生效"都定位了。

## 结尾

- `@Transactional` = AOP拦截器（入口）+ ThreadLocal连接绑定（传递）+ 数据库事务（执行），三层各自解释一类失效；
- 七种传播机制归结为两种物理动作：REQUIRES_NEW挂起并另取连接（隔离但连接翻倍、可能自锁），NESTED同连接保存点（省资源但非真提交）；
- 内层结果必须早于外层成败→REQUIRES_NEW，否则REQUIRED/NESTED；
- 自调用走`this`不过代理、final/private不可增强、异常必须穿越拦截器边界、默认只回滚RuntimeException与Error、子线程天然在事务外——五条机制覆盖常见失效场景；
- rollbackFor默认值的设计逻辑是"受检异常=业务分支"，与多数业务直觉相反，建议项目级显式声明。

下一篇进入Spring Boot的约定层：`@EnableAutoConfiguration`怎么把几百个配置类按条件装配进容器，以及自研Starter的完整路径（05-Spring/04-自动配置与Starter.md）。
