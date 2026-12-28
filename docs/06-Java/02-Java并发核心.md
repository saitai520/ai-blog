# Java并发核心：JMM、volatile与synchronized

**结论先行**：并发程序的一切诡异行为可以归结为三件事——可见性（一个线程的写，另一个线程看不看得到）、有序性（代码顺序是不是执行顺序）、原子性（操作会不会被中间打断）。Java内存模型（JMM）不直接保证这三件事，它只定义了一组**happens-before规则**：凡是规则链搭起来的读写对，后者可见前者的结果；链外的则没有保证。volatile是可见性+有序性钥匙，synchronized是三件事全包的粗粒度工具，AQS则把"一个int状态+一个等待队列"提炼成整个并发工具箱的模板。读懂happens-before，并发正确性就从"感觉"变成"推导"。

## 一、JMM：为什么需要这个抽象

问题的物理起点：CPU各核心有私有缓存，写操作先进缓存后（可能延迟）刷回内存；编译器和CPU还会重排序指令以打满流水线。多核下，"另一个核心什么时候看到我的写"没有天然保证。

JMM是Java给出的**内存可见性契约**：抽象出主内存与工作内存——每个线程对共享变量的读写走自己的工作内存副本，何时同步回主内存由规则决定。这个抽象不对应具体硬件结构，是一套判定语言：**规定哪些读写顺序必须被观察到，其余顺序允许优化**。它既约束JVM实现（不许过度重排），也约束程序（要保证就必须建立happens-before链）。

边界：JMM只管**多线程间的共享变量可见性**。局部变量在栈上线程私有，不在模型管辖内——没有可见性问题。

## 二、happens-before：并发正确性的判定语言

happens-before不是"时间上先发生"，是**可见性承诺**：若A happens-before B，则A的结果（写入的值、释放的锁）对B可见，且A不会被重排到B之后影响结果。核心规则：

1. **程序顺序规则**：单线程内，前面的操作happens-before后面的；
2. **监视器锁规则**：解锁happens-before后续对同一锁的加锁；
3. **volatile规则**：写volatile变量happens-before后续对同一变量的读；
4. **线程启动规则**：`Thread.start()`happens-before新线程中的任何操作；
5. **线程终止规则**：线程中的所有操作happens-before`join()`的返回；
6. **传递性**：A hb B且B hb C，则A hb C。

推论用法示范。经典的双检锁单例：

```java
public class Singleton {
    private static volatile Singleton instance;   // volatile不可省

    public static Singleton getInstance() {
        if (instance == null) {                    // ① 第一次读
            synchronized (Singleton.class) {
                if (instance == null) {
                    instance = new Singleton();    // ② 写
                }
            }
        }
        return instance;                           // ③ 第二次读
    }
}
```

没有volatile时的问题不是"对象没写进去"，是**有序性**：`new Singleton()`编译为分配内存→初始化→引用赋值三步，赋值可被重排到初始化之前。另一线程在③读到非null引用，对象却还没初始化完——拿到半成品。volatile写②与volatile读③之间建立happens-before，禁止这个重排，①③的判定才可靠。

再用传递性做一个推导：线程A写`data=1`（普通写）后写`flag=true`（volatile写）；线程B读`flag==true`后读`data`。链条：A写data hb A写flag（程序顺序）hb B读flag（volatile规则）hb B读data（程序顺序）。传递性闭合，**B看到的data必然是1**——"volatile发布"惯用法正确的完整证明。把flag换成普通变量，链条断，B可能看到旧值。

可见性的失效案例则常是漏了线程启动规则：主线程写值后`new Thread(...)`，子线程读到的值**有保证**（规则4）；但线程池复用线程，首次提交后的新写入不再有这条链——**线程池任务间通过普通字段传状态是错的**，必须用队列/锁/volatile。

## 三、volatile：可见性担保的最小工具

volatile写/读在JVM层插入内存屏障：

- volatile写前插StoreStore（确保之前的普通写先落）、写后插StoreLoad（立即对其他处理器可见，最贵的屏障）；
- volatile读后插LoadLoad+LoadSeq（禁止后续读提前）。

硬件层这些屏障最终落到缓存一致性协议（如MESI）：一个核心写volatile会使其他核心的对应缓存行失效，后续读强制取最新值。所以volatile的可见性不是"绕过缓存直写内存"，是**借助一致性协议强制其他副本失效**。

volatile能做什么、不能做什么：

| 保证 | 说明 |
|---|---|
| 可见性 | 写立即对后续读可见 |
| 禁止重排 | 写不能提前，读不能延后 |
| **单变量读写原子性** | long/double的volatile读写也原子（32位JVM上普通long可能撕裂） |
| **复合操作：无** | `count++`（读-改-写）不原子，volatile计数是错的 |

`count++`的错法值得展开：两个线程各执行一万次`count++`，volatile修饰下结果仍少于两万——三步之间可插入对方的操作，丢失更新。修法三选一：`AtomicInteger`（CAS）、synchronized、`LongAdder`（高竞争首选，分段累加）。

volatile的正确姿势都是"一写多读"型：状态标志、发布引用、DCL单例。多写竞争场景volatile不合适。

## 四、synchronized：锁升级路径与现状

synchronized的字节码层是monitorenter/monitorexit（代码块）或方法ACC_SYNCHRONIZED标志，锁信息存在对象头Mark Word里。JDK 6引入的锁升级路径：

```
无锁 → 偏向锁 → 轻量级锁（CAS自旋） → 重量级锁（OS互斥量）
```

- **偏向锁**：单线程反复获取时Mark Word记录线程ID，加锁零成本；
- **轻量级锁**：出现竞争，栈上Lock Record + CAS抢Mark Word，抢不到自旋；
- **重量级锁**：自旋失败，膨胀为monitor（OS mutex），线程挂起，内核态切换。

**偏向锁的现状是重要边界**：偏向锁的维护成本（撤销需要STW、与CAS类硬件指令的收益此消彼长）已超过收益，JDK 15默认禁用并废弃（JEP 374），后续版本彻底移除。今天实际路径是从无锁直接到轻量级锁。"偏向锁"出现在较老代码分析里仍要认识，新代码的性能推理里要按"已移除"处理。

synchronized与显式Lock（ReentrantLock）的边界：synchronized自动释放（异常也释放）、无公平/可中断/超时选项；ReentrantLock反之。**新代码默认synchronized**（JVM持续优化、代码更短），需要可中断/超时/公平/多条件才上ReentrantLock。

## 五、AQS：一个state加一个队列的模板

AbstractQueuedSynchronizer是ReentrantLock、Semaphore、CountDownLatch、ReentrantReadWriteLock的共同底座，设计极简：

- **state（volatile int）**：语义由子类定义——ReentrantLock里是重入次数，Semaphore里是剩余许可，CountDownLatch里是倒计数；
- **CLH变体等待队列**：获取失败者入双向队列挂起，头节点释放时唤醒后继；
- **模板方法**：AQS管排队挂起唤醒，子类只实现`tryAcquire`/`tryRelease`（独占）或`tryAcquireShared`/`tryReleaseShared`（共享）。

以ReentrantLock非公平加锁为例：

```java
final boolean nonfairTryAcquire(int acquires) {   // 子类钩子
    int c = getState();               // AQS的volatile state
    if (c == 0) {
        if (compareAndSetState(0, acquires))  // CAS抢state
            setExclusiveOwnerThread(currentThread());
        return true;
    }
    else if (currentThread() == getExclusiveOwnerThread()) {
        setState(c + acquires);       // 重入：改state即可
        return true;
    }
    return false;                     // 失败 → AQS框架入队挂起
}
```

CAS改state成功=获得锁；失败则框架把线程包装成节点入队、`LockSupport.park()`挂起。释放反向：改state，成功后`unpark`后继节点。

**独占与共享模式的区别**在于唤醒传播：独占（ReentrantLock）一次只唤醒一个后继；共享（Semaphore/读锁）成功后**级联唤醒**后续共享节点—— Semaphore一次release可能连环放行多个等待者。

非公平与公平的差异在此清晰：非公平锁先CAS抢、抢不到才排队——插队成功率高吞吐好，代价是队列线程可能饥饿；公平锁先查有无前驱，有则不抢。**默认非公平是正确的默认**：多数场景吞吐收益大于饥饿风险。

## 六、CAS与ABA

CAS是基础原语：`compareAndSet(expected, new)`由CPU的cmpxchg指令实现，期望值匹配才更新。它的问题：

**1. ABA**：值从A改到B又改回A，CAS检查通过但中间状态被跳过。对计数器无影响，对"检查-使用"依赖状态的逻辑有影响——无锁栈的top指针被弹出又压回，CAS误判无并发。解法：`AtomicStampedReference`加版本戳，或改用锁。

**2. 自旋开销**：竞争激烈时CAS反复失败空转。`LongAdder`的解法是降竞争——base加Cell数组，不同线程hash到不同Cell累加，`sum()`时汇总，用读时聚合的代价换写时无竞争。

**3. 单变量原子性**：多变量一致更新CAS做不了，用锁或不可变对象+`AtomicReference`。

## 结尾

- 并发bug只有三种：可见性、有序性、原子性；JMM用happens-before规则给出判定语言，链条闭合才有保证；
- happens-before实战靠传递性推导：程序顺序+volatile读写链可以给普通变量的发布做正确性证明；
- volatile=可见性+禁止重排+单变量原子性，复合操作（`count++`）不原子——计数用AtomicInteger/LongAdder；
- synchronized锁升级：偏向锁已随JDK 15+移除，实际路径无锁→轻量级（CAS）→重量级；新代码默认synchronized，需要可中断/超时/公平才上ReentrantLock；
- AQS=volatile state+CLH队列+两个模板钩子，独占唤醒单个、共享级联唤醒；默认非公平锁是吞吐与饥饿的正确折中；
- CAS三边界：ABA用版本戳防、高竞争用LongAdder降、多变量用锁封。

下一篇看并发模型的换代：虚拟线程怎么把"阻塞"从占住内核线程变成只挂起continuation，以及它为什么不该进线程池（06-Java/03-虚拟线程.md）。
