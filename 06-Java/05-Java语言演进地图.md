# Java语言演进：Java 8到25的关键特性地图

**结论先行**：Java 8以来的十多年不是特性堆叠，是三条主线的持续推进——**声明式**（Java 8函数式与Stream，改怎么表达逻辑）、**值语义**（record/sealed/模式匹配，让数据类回到数据本位）、**并发换代**（Loom虚拟线程与结构化并发，改阻塞的成本结构）。Java 25 LTS的18个JEP（2025年9月发布）是这三条主线的增量收敛：Compact Object Headers补内存效率、Compact Source Files与Flexible Constructor Bodies补语言便利性、Scoped Values正式化补并发上下文。读版本演进的方式不是记特性清单，是认出每条主线解决什么问题、走到哪一步。

## 一、主线一：声明式——Java 8的奠基

Java 8（2014）一次给了三件武器：lambda、Stream API、Optional。共同指向一件事：**把"怎么算"的循环控制交给库，代码只描述"算什么"**。

```java
// 命令式：说怎么遍历、怎么累加、怎么装
List<String> result = new ArrayList<>();
for (Order o : orders) {
    if (o.amount() > 1000) result.add(o.userId());
}

// 声明式：说筛选和映射本身
List<String> result = orders.stream()
    .filter(o -> o.amount() > 1000)
    .map(Order::userId)
    .toList();
```

这条主线的真实价值不在语法糖，在**可组合**：filter/map/reduce是标准件，并行化（parallelStream）、收集器（groupingBy）、惰性求值都是标准件之间的正交组合。代价与边界同样清楚：Stream对简单遍历有额外对象分配开销（热路径上的单次循环，for未必输）；调试栈不可读；有副作用的lambda（在forEach里改外部状态）让声明式退化成难读的命令式——Stream的正确用法是纯转换管道，终点用collect收口。

Optional是同一哲学的分支：把"可能没有"编码进类型，替代隐式的null约定。它设计意图是**返回值**语义，不当字段、不当参数——这两个位置用它反而制造新的null问题。

## 二、主线二：值语义——record、sealed与模式匹配

Java 16~21补齐了数据建模的三块拼图，三块要连着看。

**record（JDK 16正式）**：一行声明不可变数据载体：

```java
public record Money(long cents, Currency currency) { }
```

自动获得构造器、访问器、equals/hashCode/toString，全部派生自组件列表。

**record与Lombok的本质区别**：Lombok是**样板代码消除器**——注解处理器生成方法，类仍是可变的普通类，`@Data`+`@Setter`可把不可变性整个丢掉；record是**语义声明**——"值由组件唯一决定"写进类型系统，不可变性由语言保证，且可做模式匹配解构（Lombok类不行）。前者省代码，后者改语义。需要可变builder时record照样配，但它默认给出的答案是值语义。

**sealed（JDK 17正式）**：封闭继承树：

```java
public sealed interface PaymentResult
    permits Success, Failure, Retry { }
public record Success(Order order) implements PaymentResult { }
public record Failure(String code) implements PaymentResult { }
public record Retry(Duration after) implements PaymentResult { }
```

sealed解决的问题是**穷举的可能性集合**：没有sealed时，接口的实现类集合开放，任何代码路径都可能出现未知实现，分支处理永远要留default兜底；sealed把集合锁定，编译器知道全部可能性——这是代数数据类型（ADT）的Java落地，配合模式匹配才有"穷举不加default"的编译期保障。record（数据）+sealed（封闭集合）+switch模式匹配（解构分发）三者合体，业务状态机的表达力质变：

```java
String msg = switch (result) {
    case Success s -> "完成: " + s.order().id();
    case Failure f -> "失败: " + f.code();
    case Retry r   -> "重试于 " + r.after();
    // 无default——编译器证明已穷举
};
```

新增一个实现类（如`Cancelled`），**所有漏分支的switch直接编译报错**——把运行时的遗漏（走default被吞）变成编译期错误。这是这组特性的核心收益：分支完整性从约定升级为类型系统检查。

模式匹配本身按JDK推进：switch模式匹配JDK 21正式，record解构在其后版本继续细化。

## 三、主线三：并发换代——Project Loom

第三条主线在本系列03篇已深挖，这里只定位它在地图上的坐标：

- **虚拟线程（JDK 21正式）**：改的是阻塞的成本结构——"一个请求一个线程"在万级并发重新成立，响应式编程的主流性被釜底抽薪；
- **结构化并发（JDK 25第五预览，JEP 505，Joiner API形态）**：海量子任务的生命周期绑定——父作用域退出前子任务必须终结、失败级联取消；
- **Scoped Values（JDK 25正式，JEP 506）**：ThreadLocal的继任——不可变、作用域限定、随结构化并发自动向子任务传递。

Loom的持续输出还在继续（虚拟线程调优、相关API打磨），以官方路线图为准。这条主线与Spring生态的交汇点：Spring Boot对虚拟线程的开关（`spring.threads.virtual.enabled=true`，以官方文档为准）让Servlet栈按需切换执行单元——三条主线都不动存量业务逻辑，迁移友好是共同取向。

## 四、Java 25 LTS：主线上的增量收敛

Java 25（2025年9月，LTS，18个JEP）没有单点大特性，是一批增量的集合，按主线归类：

**内存与性能线**：

- **JEP 519 Compact Object Headers（正式）**：对象头从96/128位压缩到64位。压缩前每个对象固定负担12~16字节，海量小对象场景（如大HashMap的Entry）头开销占比可观；压缩后小对象整体内存占用可降10%~20%量级（以负载实测为准）。JDK 24实验（JEP 450）、JDK 25转正；
- **JEP 521 Generational Shenandoah**：低延迟收集器补齐分代——与分代ZGC（JEP 439，JDK 21）殊途同归，再次验证分代假说；
- **JEP 514/515 AOT方法性能分析与命令行易用性**：AOT缓存（Project Leyden方向）持续降低启动/预热成本。

**语言便利线**：

- **JEP 512 Compact Source Files & Instance Main（正式）**：

```java
// 完整的可运行程序，无需类声明样板
void main() {
    println("Hello, Java 25");
}
```

入门样板进一步压缩（JEP 445→495→512三代演进），对教学场景友好，对存量工程无影响——样板代码的减少不影响既有语法；
- **JEP 511 Module Import Declarations（正式）**：`import module java.base;`整模块导入，减少import清单噪音；
- **JEP 513 Flexible Constructor Bodies（正式）**：构造器体内允许在`super(...)/this(...)`之前执行语句（前提是不访问this实例字段）——参数校验、派生计算终于可以放在父类构造之前，修复了"校验必须在构造后已经太迟"的老问题。

**API与预览线**：

- **JEP 510 Key Derivation Function API（正式）**：标准化的密钥派生（HKDF等）；
- **JEP 506 Scoped Values（正式）**：见主线三；
- **JEP 505 Structured Concurrency（第五预览）**：仍需`--enable-preview`；
- 其他：PEM API、Stable Values、Vector API等按各自节奏预览/孵化，以官方JEP列表为准。

读这一批增量的方式：每一项都能指回三条主线之一——这不是发散的特性堆，是收敛的路线执行。

## 五、升级路线：8→17→25的踩点

从Java 8直接跳25（跳过11/17作为过渡停留点）是多数团队的现实路径。踩点清单按破坏性排序：

**8→11**：模块系统（JDK 9）开始拆分JDK——`javax.annotation`等Java EE模块移除，依赖的库必须显式引入；内部API开始被警告（`--illegal-access`的演变自此开始）；G1成为默认GC。

**11→17**：**强封装（JDK 16起默认）**——JDK内部API反射访问直接抛`InaccessibleObjectException`，老框架（反射重度用户）在此集中报错；sealed/record/模式匹配等新语法只有升到17才能用；CMS在JDK 14已移除。

**17→25**：偏向锁移除的版本区间（JDK 15禁用，后续移除），并发调优的老假设要更新；synchronized pinning在JDK 24修复，虚拟线程迁移到25比21省一轮审计；JDK 25新语法按需启用。

迁移策略：先**编译兼容**（依赖升级、处理内部API封装报错），再**运行验证**（GC行为变化实测P99），最后**语言升级**（record/sealed/模式匹配按模块渐进重写）。工具侧：jdeps扫描JDK内部API使用、编译器告警是迁移的第一现场工具。

## 结尾

- 三条主线：声明式（Java 8，lambda/Stream/Optional，改逻辑表达）、值语义（16~21，record/sealed/模式匹配，改数据建模——record是语义声明而Lombok是样板消除，sealed提供穷举可能集）、并发换代（21~25，虚拟线程/结构化并发/ScopedValue，改阻塞成本结构）；
- sealed+switch模式匹配的合体收益：分支完整性从运行时约定升级为编译期检查，新增实现类即触发全部漏分支报错；
- Java 25 LTS（18个JEP）是主线的增量收敛：JEP 519紧凑对象头（小对象内存账）、JEP 512紧凑源文件、JEP 513灵活构造器体、JEP 506 Scoped Values正式、JEP 505结构化并发第五预览、JEP 521分代Shenandoah；
- 升级踩点：8→11注意EE模块移除、11→17注意内部API强封装（老框架集中报错处）、17→25注意偏向锁移除与synchronized pinning修复；策略是编译兼容→运行验证→语言渐进；
- 版本特性细节以各版本官方发布说明为准，本文给出的是主线坐标而非API手册。

Java系列至此收束：内存与GC（01）是地基、并发与JMM（02）是规则、虚拟线程（03）是换代、HashMap与ConcurrentHashMap（04）是结构设计样本、本篇（05）是这三层之上的语言地图。回到05-Spring系列，可以看到框架层如何把这三层地基封装成日常开发的面貌。
