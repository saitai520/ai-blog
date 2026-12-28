# IoC容器与Bean生命周期：循环依赖的三级缓存

**结论先行**：Bean的生命周期是一条流水线——**BeanDefinition加载→实例化→属性填充→初始化回调→使用→销毁回调**，流水线被刻意切成"实例化"和"属性填充"两阶段，就是为了给循环依赖留一个解法窗口：**对象实例一旦new出来，引用就是稳定的，属性晚一点填不影响别人先拿到"半成品"引用**。三级缓存的存在是这个设计的直接推论，而第三级缓存（工厂）只为一件事服务：让AOP代理的生成时机延后到真正被依赖的那一刻。构造器注入无解、Boot 2.6+默认禁止循环依赖，都是同一个判断的体现：**循环依赖是设计问题，Spring的解法是止血带不是健康证明**。

## 一、从BeanDefinition到Bean：流水线全貌

容器启动分两大步：

1. **扫描注册**：`@ComponentScan`（或自动配置）扫出候选类，解析成**BeanDefinition**（类名、scope、依赖、lazy等元数据）注册进`BeanDefinitionRegistry`。此时没有任何对象被创建——BeanDefinition是"图纸"，不是"房子"；
2. **实例化流水线**：按依赖关系对BeanDefinition逐个执行创建。getBean触发的单例创建流程：

```
getBean("a")
 ├─ getSingleton("a")           // 一级缓存查成品
 ├─ createBeanInstance("a")     // 实例化：调构造器，new A()
 ├─ populateBean("a")           // 属性填充：注入b、@Value等
 ├─ initializeBean("a")
 │    ├─ Aware回调              // BeanNameAware/ApplicationContextAware...
 │    ├─ BeanPostProcessor#postProcessBeforeInitialization
 │    ├─ @PostConstruct         // CommonAnnotationBeanPostProcessor反射调用
 │    └─ afterPropertiesSet() → 自定义init-method
 └─ addSingleton("a")           // 放入一级缓存，清掉中间缓存
```

`BeanPostProcessor`是整条流水线的扩展点，**AOP代理、@Autowired注入、@PostConstruct执行全部由不同的PostProcessor实现**——理解"Spring的功能=一组流水线钩子"比背流程重要。销毁侧对称：容器关闭时`@PreDestroy`→`DisposableBean.destroy()`→自定义destroy-method。

## 二、实例化与属性填充为什么切成两阶段

阻塞循环依赖解法的唯一关键设计：**构造器调用之后，对象引用已经可用**。

```java
A a = new A();     // 此刻 a 引用稳定，虽然 a.b 还是 null
a.setB(b);         // 之后随时可以补上
```

Java的引用语义保证了这个合法性：持有a引用的任何对象，之后通过引用看到的属性都是最新的。所以只要在"new完"和"填完属性"之间把半成品引用暴露出去，B就能拿着A的半成品继续走自己的创建流程，回头A再填上完整的B——环就解开了。

构造器注入解不开的原因也在这里：构造器注入把"拿依赖"的动作压进了构造器调用，**new A() 必须先有 b 才能完成实例化**，而创建b又需要a——两个构造器互相等待，没有任何窗口可以插入"半成品"。这不存在工程技巧能绕：**引用还没诞生，不存在的东西无法被共享**。`@Lazy`能"破"环的原理是把构造器里的实依赖换成代理占位：注入一个未初始化的代理，第一次真正调用方法时才触发目标Bean的创建——环还在，只是被延迟到使用时，使用时环通常已经闭合了。

## 三、三级缓存各存什么，两级为什么不够

`DefaultSingletonBeanRegistry`的三个Map：

| 缓存 | 内容 | 生命周期 |
|---|---|---|
| 一级 singletonObjects | 完成品Bean | 初始化完成后放入 |
| 二级 earlySingletonObjects | 提前暴露的半成品（或代理） | 有人取过引用就放这，成品入一级时移除 |
| 三级 singletonFactories | 生成半成品的**工厂**（ObjectFactory） | 实例化后放入，工厂被调用后移除 |

**为什么不是两级**——如果只有"成品缓存+半成品缓存"，实例化后直接把半成品放进二级缓存，看似也行。问题出在**AOP**：Spring要求单例Bean的代理对象在正常流程下是初始化完成后才生成的（`AbstractAutoProxyCreator`的postProcessAfterInitialization）。但循环依赖里，B在A初始化完成之前就要拿A的引用——**如果此时把A的代理造出来放进二级缓存，而后续A又因为某条件不代理了，B手里的引用就和一级缓存里的成品不一致**。

三级缓存的工厂就是给这个矛盾留的决策点：

```java
// 实例化后放入的工厂（简化，实际在 doCreateBean 中）
addSingletonFactory("a", () ->
    getEarlyBeanReference(a, "a"));   // 询问所有 SmartInstantiationAwareBeanPostProcessor
```

`getEarlyBeanReference`的含义：**"如果A确实需要代理，现在（被依赖的此刻）就生成代理并记住（earlyProxyReferences），之后正常流程不会再重复生成"**。没有循环依赖时，工厂永远不被调用，A走标准流程初始化后代理——**第三级缓存实现了"代理生成时机的惰性决策"：只有真被提前依赖了才提前生成，且保证只生成一次**。两级缓存要么放弃这个保证，要么把代理无条件提前——设计上的取舍点全在第三级。

注意边界：**代理提前生成只发生在一个方向上**。环上被提前依赖的那个Bean拿的是代理，主动getBean的那个拿的是成品自己——引用一致性由一级缓存兜底，但"环上对象谁先谁后"决定了哪个对象是代理半成品，这个不对称是某些隐蔽bug的来源。

## 四、Boot 2.6+为什么默认禁止循环依赖

`spring.main.allow-circular-references=true`是打开旧行为的开关——默认关闭意味着：**构造器循环依赖和setter循环依赖（有AOP时）统统启动失败**。这不是技术退化，是治理决策：

1. 循环依赖掩盖设计问题：A依赖B、B依赖A，说明边界没划对（呼应微服务篇的分布式单体），Spring的解法让坏设计能跑，掩盖了重构信号；
2. 三级缓存+提前代理是**容器内部的精巧补丁**，依赖它工作的代码在任何DI框架移植时都会碎；
3. 默认禁止后，出问题的是启动期（fail fast），不是运行期的某个诡异NPE——错误的暴露时机前移。

遇到禁止报错的处理顺序：**先重构拆环**（提取第三个类承接公共依赖，环变链）；拆不开用`@Lazy`占位并留TODO；万不得已才开`allow-circular-references`——开了等于全局宣布"这个项目依赖止血带"。

## 五、生命周期时序的两个易错点

**易错点一：@PostConstruct里能不能拿到注入的依赖？** 能。注入（populateBean）在初始化回调之前完成，`@PostConstruct`执行时属性已就绪。但**不能在@PostConstruct里通过getBean回调自己**并依赖完整代理——此时代理可能尚未生成（BeanFactory后处理阶段未完成），拿到的是原始对象或触发提前代理。事务、缓存等基于代理的注解在`@PostConstruct`里的自调用同样不生效（自调用问题见下一篇）。

**易错点二：scope不是singleton时没有循环依赖支持。** 三级缓存只服务单例。prototype的循环依赖直接报错——容器无法为每次请求缓存"进行中"的prototype实例。`@Lazy`是唯一出路。

**易错点三（常被忽略）：BeanPostProcessor自身及它依赖的Bean会提前初始化**，这些"启动期Bean"的创建时机在普通Bean之前，在它们的生命周期回调里打日志/发消息可能遇到"容器还没就绪"的时序问题——`ApplicationRunner`/`CommandLineRunner`才是容器就绪后的正确钩子。

## 结尾

- 生命周期流水线：BeanDefinition→实例化→属性填充→初始化（Aware→BPP before→@PostConstruct→afterPropertiesSet）→使用→销毁；扩展点是BeanPostProcessor；
- 两阶段设计（实例化/填充分离）是循环依赖可解的物理基础：引用先于属性稳定；
- 三级缓存：成品/半成品/工厂——第三级的唯一职责是AOP代理生成时机的惰性决策，保证"不循环不提前、循环只提前一次"；
- 构造器注入无解：实例化即需要依赖，无半成品窗口；@Lazy用代理占位延迟破环；
- Boot 2.6+默认禁止循环依赖是治理决策：fail fast，逼你拆环而不是依赖止血带；
- @PostConstruct时属性已注入但代理逻辑未就绪，prototype循环依赖无解。

下一篇接着代理这条线深挖：上面反复出现的"AOP代理"到底怎么织进你的调用——JDK动态代理与CGLIB的选择、this自调用为什么绕过代理，以及一半Spring"失效"问题的共同根源。
