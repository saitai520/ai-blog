# Spring Boot自动配置：从@EnableAutoConfiguration到Starter

**结论先行**：自动配置的全部机制是三件事的组合——一份候选配置类清单（imports文件）、一组条件注解的求值过滤（@ConditionalOnClass等）、一套属性绑定规则（@ConfigurationProperties）。Starter在这个机制之上做纯工程封装：一个只管依赖聚合，一个提供自动装配，二者职责分离。理解了"`@ConditionalOnMissingBean`保证用户Bean优先"这一条覆盖规则，"为什么我的配置覆盖了默认行为""为什么加个依赖行为就变了"这两类日常问题都有了机械答案。

## 一、@SpringBootApplication的分解

```java
@SpringBootApplication
public class App { public static void main(String[] args) {
    SpringApplication.run(App.class, args);
}}
```

这一个复合注解等价于三个：

- **@SpringBootConfiguration**：`@Configuration`的语义化别名，标识配置类；
- **@ComponentScan**：扫描当前包及子包——"启动类必须放根包"的原因，扫描范围由包位置决定；
- **@EnableAutoConfiguration**：自动装配入口，本文主体。

关键分工：@ComponentScan装**你的类**，@EnableAutoConfiguration装**第三方starter的配置类**，两条通道互不重叠。边界：第三方jar里的组件不会因在classpath就被扫描到——无`@ComponentScan`覆盖的包，组件必须走自动装配通道。

## 二、候选清单：imports文件

自动配置不是扫classpath，是读一份显式清单。清单文件自Spring Boot 2.7起从`spring.factories`迁出，3.x/4.x一律使用：

```
META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports
```

文件内容是每行一个配置类的全限定名。以`spring-boot-autoconfigure`为例，这个文件列出了约140个自动配置类——它们**全部在classpath上，但绝大多数不会生效**。加载时机在应用启动刷新容器前的准备阶段：读清单、去重、排除（`spring.autoconfigure.exclude`）、交给条件求值器过滤，最终只注册条件满足的那一小部分。设计意图是**候选全量在场、生效按条件裁决**——"引入依赖即改变行为"的责任压到条件注解上，而非靠用户手动排除。

## 三、条件注解体系：自动配置的裁决逻辑

每个自动配置类都挂着条件注解，容器注册前逐个求值：

| 注解 | 生效条件 | 典型用途 |
|---|---|---|
| @ConditionalOnClass | classpath存在指定类 | 有这个依赖才装配 |
| @ConditionalOnMissingClass | classpath不存在指定类 | 与上者互补 |
| @ConditionalOnBean | 容器中存在指定Bean | 依赖用户或其他starter的Bean |
| @ConditionalOnMissingBean | 容器中不存在指定Bean | **允许用户覆盖** |
| @ConditionalOnProperty | 配置属性满足条件 | 开关，如`spring.flyway.enabled` |
| @ConditionalOnWebApplication | 是Web应用 | 按应用类型分支 |
| @ConditionalOnResource | classpath存在资源文件 | 存在配置文件才装配 |

求值有两个顺序约束：

**其一，@ConditionalOnBean依赖"前面的配置类已经处理完"**。Spring Boot按`@AutoConfigureOrder`、`@AutoConfigureBefore`、`@AutoConfigureAfter`把候选排序，保证"数据源自动配置在MyBatis自动配置之前求值"这类依赖。代价是**条件求值顺序敏感**：自动配置类上用`@ConditionalOnBean`判断用户Bean是脆弱的——用户Bean由@ComponentScan产生，注册时机晚于自动配置求值，可能永远判断为false。规则：自动配置尽量以classpath（依赖是否存在）为条件，而不是以容器Bean为条件。

**其二，条件不满足是静默跳过**。排查时启动加`--debug`参数（或设`debug=true`），条件求值报告（CONDITIONS EVALUATION REPORT）列出每个配置类的匹配与不匹配原因，是这类问题的第一现场工具。

## 四、属性绑定：@ConfigurationProperties与宽松绑定

自动配置的参数化靠`@ConfigurationProperties`：

```java
@ConfigurationProperties(prefix = "app.payment")
public class PaymentProperties {
    private long timeoutMillis = 3000;   // 超时毫秒数，默认3000
    private boolean retryEnabled = true; // 是否启用重试
    // getter/setter
}
```

```yaml
app:
  payment:
    timeout-millis: 5000    # 宽松绑定：yaml写中划线，绑定到camelCase字段
```

宽松绑定（relaxed binding）规则：`timeout-millis`、`timeoutMillis`、`TIMEOUT_MILLIS`（环境变量）都绑定到同一字段。注意**@Value不走宽松绑定**——`@Value("${app.payment.timeout-millis}")`要求键名精确匹配，混用两套绑定规则是配置读不到的常见原因。

属性绑定与自动配置的关系：自动配置类上通常挂`@EnableConfigurationProperties(PaymentProperties.class)`把Properties类注册成Bean再注入使用；元数据由注解处理器生成，IDE补全依赖它。

## 五、覆盖规则：用户Bean为什么赢

自动配置类几乎在每个`@Bean`方法上都挂`@ConditionalOnMissingBean`：

```java
@AutoConfiguration
@ConditionalOnClass(RestTemplate.class)
public class RestTemplateAutoConfiguration {
    @Bean
    @ConditionalOnMissingBean   // 用户定义过就不装
    public RestTemplate restTemplate(RestTemplateBuilder builder) {
        return builder.build();
    }
}
```

完整链路：**用户配置类（@ComponentScan通道）先于自动配置（imports通道）注册**，求值到自动配置的Bean方法时容器里已有同名Bean，条件不满足，自动配置让位。这就是"约定优于配置"的实现支点——约定只填空缺，用户显式声明永远优先。

边界：覆盖只在"Bean类型可判"时成立；`@ConditionalOnMissingBean`默认按类型匹配，两边声明的类型不一致时可能双双生效——覆盖失败先核对Bean类型声明。

## 六、自研Starter的完整路径

命名约定：官方叫`spring-boot-starter-xxx`，自研叫`xxx-spring-boot-starter`，避免混淆。

目录结构：

```
payment-spring-boot-starter/
├── pom.xml              ← 可选拆分时为聚合模块
├── starter/             ← （可选）空模块，只声明autoconfigure依赖
└── autoconfigure/
    └── src/main/java/.../PaymentAutoConfiguration.java
    └── src/main/resources/META-INF/spring/
        └── org.springframework.boot.autoconfigure.AutoConfiguration.imports
```

核心三件：

**1. 自动配置类**：

```java
@AutoConfiguration
@ConditionalOnClass(PaymentClient.class)
@EnableConfigurationProperties(PaymentProperties.class)
public class PaymentAutoConfiguration {

    @Bean
    @ConditionalOnMissingBean
    @ConditionalOnProperty(prefix = "app.payment", name = "enabled",
                           havingValue = "true", matchIfMissing = true)
    public PaymentClient paymentClient(PaymentProperties props) {
        return new PaymentClient(props.getTimeoutMillis(), props.isRetryEnabled());
    }
}
```

**2. imports文件**（一行）：

```
com.example.payment.PaymentAutoConfiguration
```

**3. 使用方**：引入依赖、写`app.payment.timeout-millis=5000`即可，无需`@Import`或扫描配置。

工程判断：拆两个模块（starter管依赖、autoconfigure管装配）的价值在版本管理复杂的多模块组织，内部使用单模块更省事；`@ConditionalOnProperty`开关建议默认给，`matchIfMissing=true`保持引入即生效。

常见误区收束：Starter不是普通依赖——类必须经imports注册且有条件注解裁决，缺一"引入即生效"不成立；自动配置类上不要用`@ComponentScan`——它把扫描范围强加给使用方。

## 结尾

- 自动配置 = imports候选清单 + 条件注解裁决 + @ConfigurationProperties绑定，三件事的完整链条；
- 清单文件为`META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`，候选全量在场、生效按条件裁决；
- 条件求值有顺序敏感：@ConditionalOnBean判断用户Bean不可靠，条件优先用classpath；
- `@ConditionalOnMissingBean` + 用户配置先注册 = 用户声明永远优先，这是"约定只填空缺"的实现支点；
- 自研Starter三件套：自动配置类（带条件注解）+ imports文件 + 属性元数据；命名`xxx-spring-boot-starter`；
- 排查"没生效"第一工具：`--debug`的条件求值报告。

下一篇看Spring Boot怎么把启动本身做快：内嵌Tomcat的启动流程、启动时间花在哪里，以及AOT与CRaC两条快启动路线（05-Spring/05-内嵌容器与启动加速.md）。
