# 32篇技术博客

面向想深入机制层的 Java 后端工程师。每篇围绕一个机制、陷阱或设计决策：原理推导为主，带代码与场景，单篇 3000–5000 字。版本基准：Java 25 LTS、Spring Boot 4.x、Spring AI 1.x。

## 目录结构

```
内容/
├── README.md        ← 本文件，文章索引
├── 01-AI/           6篇
├── 02-Agent/        5篇
├── 03-分布式/        6篇
├── 04-微服务/        5篇
├── 05-Spring/       5篇
└── 06-Java/         5篇
```

## 文章目录

### 01-AI

1. [Transformer注意力机制：从Self-Attention到KV Cache](01-AI/01-注意力机制与KV-Cache.md)
2. [大模型推理优化：量化、批处理与投机解码](01-AI/02-大模型推理优化.md)
3. [Embedding与向量检索：文本怎么变成可搜索的向量](01-AI/03-Embedding与向量检索.md)
4. [RAG架构拆解：分块、检索、重排、生成](01-AI/04-RAG架构拆解.md)
5. [微调、RAG还是提示工程：选型决策树](01-AI/05-微调RAG还是提示工程.md)
6. [长上下文与记忆机制：窗口外的知识去哪了](01-AI/06-长上下文与记忆机制.md)

### 02-Agent

1. [Agent的本质循环：LLM+工具+观察](02-Agent/01-Agent的本质循环.md)
2. [Function Calling：工具调用的协议与陷阱](02-Agent/02-Function-Calling协议与陷阱.md)
3. [MCP：Agent接工具的USB-C协议](02-Agent/03-MCP协议拆解.md)
4. [多Agent系统：编排、通信与失败传播](02-Agent/04-多Agent系统编排.md)
5. [Agent记忆系统：上下文、会话与长期记忆](02-Agent/05-Agent记忆系统.md)

### 03-分布式

1. [CAP与BASE：分布式系统必做的选择题](03-分布式/01-CAP与BASE.md)
2. [一致性模型：线性一致、顺序一致与最终一致](03-分布式/02-一致性模型.md)
3. [Raft共识算法：选主、日志复制与安全性](03-分布式/03-Raft共识算法.md)
4. [分布式事务：2PC、TCC、Saga与本地消息表](03-分布式/04-分布式事务方案对比.md)
5. [分布式锁与幂等：并发正确性的两道闸](03-分布式/05-分布式锁与幂等.md)
6. [一致性哈希与数据分片：扩缩容时数据怎么动](03-分布式/06-一致性哈希与数据分片.md)

### 04-微服务

1. [服务拆分：拆错的代价大于不拆](04-微服务/01-服务拆分.md)
2. [注册中心与配置中心：Nacos的原理与取舍](04-微服务/02-注册中心与配置中心.md)
3. [熔断、限流、降级：故障的隔离与止损](04-微服务/03-熔断限流降级.md)
4. [可观测性：日志、指标、链路的三位一体](04-微服务/04-可观测性三位一体.md)
5. [API网关：流量统一的收益与瓶颈](04-微服务/05-API网关.md)

### 05-Spring

1. [IoC容器与Bean生命周期：循环依赖的三级缓存](05-Spring/01-IoC容器与Bean生命周期.md)
2. [AOP与代理机制：事务失效的根源](05-Spring/02-AOP与代理机制.md)
3. [Spring事务原理：传播机制与失效场景](05-Spring/03-Spring事务原理.md)
4. [Spring Boot自动配置：从@EnableAutoConfiguration到Starter](05-Spring/04-自动配置与Starter.md)
5. [内嵌容器与启动加速：从Tomcat到AOT](05-Spring/05-内嵌容器与启动加速.md)

### 06-Java

1. [JVM内存区域与GC演进：从分代到Region](06-Java/01-JVM内存与GC演进.md)
2. [Java并发核心：JMM、volatile与synchronized](06-Java/02-Java并发核心.md)
3. [虚拟线程：Java并发模型的换代](06-Java/03-虚拟线程.md)
4. [HashMap到ConcurrentHashMap：结构与并发演进](06-Java/04-HashMap到ConcurrentHashMap.md)
5. [Java语言演进：Java 8到25的关键特性地图](06-Java/05-Java语言演进地图.md)
