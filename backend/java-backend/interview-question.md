## 第二章 并发编程与多线程 (Concurrent Programming and multithread)
### 2.1 JUC和锁
#### 什么是AQS? 如何理解AQS的实现原理?
https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/locks/AbstractQueuedSynchronizer.html
https://javaguide.cn/java/concurrent/aqs.html
https://cloud.tencent.com/developer/article/2576451
https://cloud.tencent.com/developer/article/2652078
#### AQS为什么要使用双向链表?()
https://cloud.tencent.com/developer/article/2460459
https://developer.aliyun.com/article/1625557
https://developer.aliyun.com/article/1320676
#### 什么是CAS?
https://howtodoinjava.com/java/multi-threading/compare-and-swap-cas-algorithm/
https://www.geeksforgeeks.org/java/java-program-to-implement-cas-compare-and-swap-algorithm/
https://cloud.tencent.com/developer/article/1110019
https://developer.cloud.tencent.com/article/1122595
#### 什么是乐观锁, 什么是悲观锁?(optimistic lock vs pessimistic lock)
https://howtodoinjava.com/java/multi-threading/compare-and-swap-cas-algorithm/#1-1-pessimistic-vs-optimistic-locking
https://javaguide.cn/java/concurrent/optimistic-lock-and-pessimistic-lock.html
https://developer.aliyun.com/article/1245313
https://www.baeldung.com/jpa-optimistic-locking
https://www.geeksforgeeks.org/dbms/difference-between-pessimistic-approach-and-optimistic-approach-in-dbms/
#### 什么是条件下会产生死锁,如何避免死锁?(what is deadlock and how to avoid it)
https://developer.aliyun.com/article/1635636
https://cloud.tencent.com/developer/article/2342681
https://www.baeldung.com/cs/os-deadlock
https://www.geeksforgeeks.org/operating-systems/introduction-of-deadlock-in-operating-system/
https://www.baeldung.com/java-deadlock-livelock
https://howtodoinjava.com/java/multi-threading/writing-a-deadlock-and-resolving-in-java/
https://www.geeksforgeeks.org/java/how-to-solve-deadlock-using-threads-in-java/
#### synchronized和Lock的区别是什么?(Difference between synchronized and lock)
https://cloud.tencent.com/developer/article/1497476
https://cloud.tencent.com/developer/article/2079146
https://www.geeksforgeeks.org/java/lock-framework-vs-thread-synchronization-in-java/
#### 什么是ReentrantLock(可重入锁), 它的作用是什么? ReentrantLock的实现原理是什么? 
#### (What is ReentrantLock?)
https://juejin.cn/post/7215885109967126586
https://cloud.tencent.com/developer/article/2492303
https://www.geeksforgeeks.org/java/reentrant-lock-in-java/
https://www.baeldung.com/java-binary-semaphore-vs-reentrant-lock#reentrantLock
#### ReentrantLock的如何实现锁的公平性和非公平性的?(ReentrantLock fairness)
https://cloud.tencent.com/developer/article/1751558
https://www.ggorantala.dev/java-reentrantlock/
https://www.javacodegeeks.com/2023/04/java-concurrency-reentrantlock-fairness.html
#### 说说你对行锁,间隙锁,临键锁的理解(Difference between Record Locks, Gap locks and Next-Key Lock)
https://global.php.cn/faq/1797092072.html
https://dev.mysql.com/doc/refman/8.4/en/innodb-locking.html
https://dev.to/eyochen/a-straightforward-guide-for-mysql-locks-56i1
https://developer.aliyun.com/article/1619503
#### 如何理解Java中令人眼花缭乱的各种并发锁()

#### 阻塞队列(BlockingQueue)被异步消费,怎么保持顺序
https://blog.51cto.com/knifeedge/5469458
https://blog.csdn.net/hekai7217/article/details/147266561
https://www.baeldung.com/java-blocking-queue
https://www.baeldung.com/java-concurrent-queues
https://howtodoinjava.com/java/multi-threading/how-to-use-blockingqueue-and-threadpoolexecutor-in-java/
#### 基于数组的阻塞队列ArrayBlockingQueue的实现原理是什么?()
https://cloud.tencent.com/developer/article/1803567
https://javaguide.cn/java/collection/arrayblockingqueue-source-code.html

### 2.2 多线程与线程池
#### Thread和Runnable的区别是什么 (Difference between Thread and Runnable)
https://howtodoinjava.com/java/multi-threading/java-runnable-vs-thread/
https://www.baeldung.com/java-runnable-vs-extending-thread
https://cloud.tencent.com/developer/article/2342037
#### 什么是守护线程,他有什么特点 (What is Daemon Thread?)
https://www.baeldung.com/java-daemon-thread
https://www.geeksforgeeks.org/java/daemon-thread-java/
https://howtodoinjava.com/java/multi-threading/daemon-threads/
https://www.51cto.com/article/798991.html
#### Block和waiting两种线程状态有什么区别? (Difference between Thread block and waiting)
https://www.javathinking.com/blog/difference-between-wait-and-blocked-thread-states/
https://developer.aliyun.com/article/193033
#### 为什么启动线程不能直接调用run()方法, 调用两次start()方法会有什么后果? (Thread.run() VS Thread.start(), What happened if call start() twice?)
https://www.geeksforgeeks.org/java/difference-between-thread-start-and-thread-run-in-java/
https://www.geeksforgeeks.org/questions/what-happens-if-start-is-called-twice-on-the-same-thread/
https://developer.aliyun.com/article/1649952
#### 谈谈你对Java线程5种状态流转原理的理解(Thread Lifecycle)
https://www.baeldung.com/java-thread-lifecycle
https://www.geeksforgeeks.org/java/lifecycle-and-states-of-a-thread-in-java/
https://cloud.tencent.com/developer/article/2195599
#### 谈谈你对线程池的理解(What is Thread Pool)
https://www.geeksforgeeks.org/java/thread-pools-java/
https://www.baeldung.com/thread-pool-java-and-guava
#### java有哪些实现线程池的方式(How to implement thread pool in java)
https://cloud.tencent.com/developer/article/2425754
https://cloud.tencent.com/developer/article/2724327
#### 线程池是如何回收线程的(Thread Pool Recycle)
https://cloud.tencent.com/developer/article/1738929
https://cloud.tencent.com/developer/article/2320467
https://dzone.com/articles/recycle-the-threads-and-save-the-resources-with-th
#### 线程池是如何实现线程复用的?(How thread pool reuse thread)
https://cloud.tencent.com/developer/article/1652672
https://cloud.tencent.com/developer/article/2026971
https://developer.aliyun.com/article/1687458
#### 线程池如何知道一个线程的任务已经执行完成?(How to Detect Completion of Thread Pool Tasks?)
https://cloud.tencent.com/developer/article/1967915
https://www.baeldung.com/java-executor-wait-for-threads
#### 当任务数超过线程池的核心线程数时,如何让任务不进入队列(Direct Handoff in Thread pool)
https://cloud.tencent.com/developer/article/2281027
https://www.cnblogs.com/myf008/p/18267326
https://howtodoinjava.com/java/collections/synchronousqueue-class/#4-synchronousqueue-in-thread-pools
https://www.baeldung.com/java-synchronous-queue
https://www.baeldung.com/java-executors-cached-fixed-threadpool
#### 什么是伪共享,如何避免伪共享?(What is false sharing and how to avoid it?)
https://cloud.tencent.com/developer/article/2197858
https://www.baeldung.com/java-false-sharing-contended
https://docs.kernel.org/kernel-hacking/false-sharing.html
#### wait和notify为什么要写在synchronized代码块中?(Why wait() and notify() requires synchronize?)
https://developer.aliyun.com/article/1023568
https://developer.cloud.tencent.com/article/1997223
https://www.baeldung.com/java-wait-necessary-synchronization
#### wait和sleep是否触发锁的释放及CPU资源释放?(Difference Between Wait and Sleep)
https://www.baeldung.com/java-wait-and-sleep
https://www.geeksforgeeks.org/java/difference-between-wait-and-sleep-in-java/
#### volatile关键字有什么用, 它的实现原理是什么?(Java volatile Keyword)
https://www.baeldung.com/java-volatile
https://www.w3schools.com/java/ref_keyword_volatile.asp
#### 说说你对CompletableFuture的理解(What is CompletableFuture?)
https://www.baeldung.com/java-completablefuture-threadpool
https://javaguide.cn/java/concurrent/completablefuture-intro.html
https://www.geeksforgeeks.org/java/completablefuture-in-java/
#### 谈谈你对ThreadLocal实现原理的理解(What is ThreadLocal?)
https://www.baeldung.com/java-threadlocal
https://howtodoinjava.com/java/multi-threading/when-and-how-to-use-thread-local-variables/
https://www.geeksforgeeks.org/java/java-lang-threadlocal-class-java/
#### CountDownLatch对CyclicBarrier有什么区别?(Difference between CyclicBarrier and CountDownLatch)
https://www.baeldung.com/java-cyclicbarrier-countdownlatch
https://www.geeksforgeeks.org/java/difference-between-countdownlatch-and-cyclicbarrier-in-java/
https://www.javathinking.com/blog/java-cyclicbarrier-vs-countdownlatch/
https://www.tutorialspoint.com/article/difference-between-countdownlatch-and-cyclicbarrier-in-java-concurrency
https://cloud.tencent.com/developer/article/1703081
#### 谈谈你对Happen-Before的理解(What is Happen-Before?)
https://www.geeksforgeeks.org/java/happens-before-relationship-in-java/
https://www.baeldung.com/java-volatile#happens-before
https://cloud.tencent.com/developer/article/1734515
### 2.3 线程安全
#### 谈谈你对线程安全的理解 (What is Thread Safe)
https://www.baeldung.com/java-thread-safety
https://www.geeksforgeeks.org/java/thread-safety-vs-non-thread-safety/
#### Java保证线程安全的方式有哪些 (Thread Safety and how to achieve it in Java)
https://www.baeldung.com/java-thread-safety
https://www.geeksforgeeks.org/java/thread-safety-vs-non-thread-safety/
#### 如何中断一个正在运行的线程 (Killing threads in Java)
https://www.baeldung.com/java-thread-stop
https://www.geeksforgeeks.org/java/killing-threads-in-java/
https://howtodoinjava.com/java/multi-threading/killing-java-threads/
#### SimpleDateFormat是线程安全吗 (Is SimpleDateFormat thread safe)
https://www.baeldung.com/java-simple-date-format
https://www.callicoder.com/java-simpledateformat-thread-safety-issues/
https://cloud.tencent.com/developer/article/2506306
https://developer.aliyun.com/article/786126
#### 并发场景中, ThreadLocal会造成内存泄漏吗? (Is SimpleDateFormat thread safe)
https://www.baeldung.com/java-memory-leaks#7-using-threadlocals
https://cloud.tencent.com/developer/article/2355282
https://cloud.tencent.com/developer/article/2560499

## 第三章 集合原理
### 3.2 HashMap
#### 单线程下HashMap工作原理是什么()

#### HashMap是如何解决Hash冲突的()

#### HashMap什么时候扩容, 如何自动扩容()

#### 为何HashMap会产生死循环()

#### HashMap和TreeMap的区别()

#### 为什么ConcurrentHashMap的Key不允许为null()

#### 谈谈你对ConcurrentHashMap地底层原理的理解()

#### ConcurrentHashMap是如何保持线程安全的()

## 第四章 JVM原理
### 4.1 JVM介绍(JVM introduction)
#### 如何理解java虚拟机, 它的结构是如何设计的(What is JVM)
https://javaguide.cn/java/jvm/jvm-intro.html
https://developer.aliyun.com/article/1172237
https://www.geeksforgeeks.org/java/how-jvm-works-jvm-architecture/
#### 什么是双亲委派机制 (JVM Parent Delegation)
https://javaguide.cn/java/jvm/jvm-intro.html
https://www.mentornxt.com/learn/java/jvm-internals/jvm-class-loading/parent-delegation
### 4.2 内存管理(Memory)
#### JVM如何判断一个对象可以被回收(how JVM judge an object is dead and can be recycle?)
https://www.baeldung.com/java-gc-cyclic-references
https://javaguide.cn/java/jvm/jvm-garbage-collection.html
#### 谈谈你对JVM中主要GC算法的理解(JVM Garbage Collectors)
https://javaguide.cn/java/jvm/jvm-garbage-collection.html
https://howtodoinjava.com/java/garbage-collection/revisiting-memory-management-and-garbage-collection-mechanisms-in-java/
https://www.baeldung.com/jvm-garbage-collectors
#### JVM分代年龄为什么是15次(Why JVM generations age is 15?)
https://blog.51cto.com/u_2325151/9293221
https://www.javathinking.com/blog/java-heap-terminology-young-old-and-permanent-generations/#3-1-tenuring-threshold-and-promotion
#### JVM为什么使用元空间替换永久代(Why JVM use Metaspace to replace PermGen?)
https://www.baeldung.com/java-permgen-metaspace
https://www.51cto.com/article/757133.html

## 第六章 设计模式(Design Pattern)
### 6.1 单列模式(Singleton Pattern)
#### 在Java中实现单列模式有哪些方法(Implement Thread safe singleton in Java)
https://cloud.tencent.com/developer/article/1535893
https://www.geeksforgeeks.org/system-design/singleton-design-pattern/
https://www.baeldung.com/java-implement-thread-safe-singleton
https://www.javathinking.com/blog/how-to-implement-a-thread-safe-singleton-in-java/
#### 哪些情况下的单列对象可能会被破坏(Different ways to break a singleton pattern)
https://www.geeksforgeeks.org/java/prevent-singleton-pattern-reflection-serialization-cloning/
https://www.javathinking.com/blog/what-are-the-different-ways-we-can-break-a-singleton-pattern-in-java/
https://www.baeldung.com/java-patterns-singleton-cons
https://developer.aliyun.com/article/1320459
#### 在DCL单列写法中,为什么主要做两次检查(Double-Checked Locking with Singleton)
https://www.javathinking.com/blog/double-checked-locking-with-singleton/
https://cloud.tencent.com/developer/article/2506153
https://www.baeldung.com/java-singleton-double-checked-locking
#### 哪些场景不适合使用单列模式(Drawbacks of the Singleton Design Pattern)
https://www.baeldung.com/java-patterns-singleton-cons
https://www.javathinking.com/blog/drawbacks-of-the-singleton-design-pattern/
### 6.2 代理模式(Proxy Pattern)
#### 什么是代理,为什么要用动态代理(What is Proxy, why we need dynamic proxy?)
https://refactoring.guru/design-patterns/proxy
https://www.baeldung.com/java-proxy-pattern
https://www.baeldung.com/java-dynamic-proxies
#### JDK动态代理为什么只能代理有接口的类(why dynamic proxy only supports interfaces?)
https://www.baeldung.com/jdk-com-sun-proxy
https://www.baeldung.com/java-dynamic-proxies
https://developer.aliyun.com/article/1023114
### 6.3 责任链模式(Chain of Responsibility)
https://refactoring.guru/design-patterns/chain-of-responsibility
https://www.baeldung.com/chain-of-responsibility-pattern
https://www.geeksforgeeks.org/system-design/chain-responsibility-design-pattern/

## 第九章 分布式与微服务 (Distributed System & Microservice)
### 9.4 分布式事务 (Distributed Transaction)
#### 如何区分Spring事务和分布式事务之间(Difference between spring transaction and distributed transaction)
https://blog.csdn.net/m0_47007151/article/details/153791303
https://blog.csdn.net/ashyyyy/article/details/146909808
https://www.baeldung.com/spring-vs-jta-transactional
https://www.infoworld.com/article/2177690/distributed-transactions-in-spring-with-and-without-xa.html
https://www.swiftorial.com/tutorials/backend_framework/spring_framework/spring_transactions/distributed_transactions/

#### 分布式事务的解决方案(Distributed transaction solutions/approaches)
https://www.cnblogs.com/12lisu/p/19024111
https://github.com/vlytsus/boot-jms
#### 谈谈你对Seata的理解 (What is Seata?)
https://seata.apache.org/zh-cn/docs/next/overview/what-is-seata
https://seata.apache.org/docs/overview/what-is-seata
###### (AT)
https://seata.apache.org/zh-cn/docs/next/user/mode/at
https://seata.apache.org/docs/user/mode/at
###### (TCC)
https://seata.apache.org/zh-cn/docs/next/user/mode/tcc
https://seata.apache.org/docs/user/mode/tcc
###### (Saga)
https://seata.apache.org/zh-cn/docs/next/user/mode/saga
https://seata.apache.org/docs/overview/what-is-seata
###### (XA)
https://seata.apache.org/zh-cn/docs/next/user/mode/xa
https://seata.apache.org/docs/user/mode/xa
#### 如何解决TCC中的悬挂问题 (TCC Hang)
https://zuiyl.blog.csdn.net/article/details/158422801
https://cloud.tencent.com/developer/article/2048776
https://cloud.tencent.com/developer/article/2715545

### 9.5 限流(Rate Limit)和鉴权(JWT OAuth)
https://zhengtianqi.github.io/posts/%E6%A1%86%E6%9E%B6/SpringCloud/Spring%20Cloud%20Gateway%20%E5%AE%9E%E6%88%98%EF%BC%9A%E8%B7%AF%E7%94%B1%E3%80%81%E9%99%90%E6%B5%81%E4%B8%8E%E9%89%B4%E6%9D%83.html
#### 常用的限流算法(Rate Limit Algorithms)
https://www.geeksforgeeks.org/system-design/rate-limiting-algorithms-system-design/
https://cloud.tencent.com/developer/article/2421523
https://cloud.tencent.com/developer/article/2614854
###### 固定窗口算法 (Fixed Window) / 计数器算法
###### 滑动窗口算法 (Sliding Window)
###### 漏桶算法 (Leaky Bucket)
###### 令牌桶算法 (Token Bucket)
#### 简述雪花算法的实现原理(SnowFlake Algorithm) - 分布式id生成算法(unique id generator in distributed system)
https://developer.aliyun.com/article/1320959
https://cloud.tencent.com/developer/article/2325450
https://www.callicoder.com/distributed-unique-id-sequence-number-generator/
#### 简述Sentinel组件里的滑动窗口算法(SnowFlake Algorithm)
https://juejin.cn/post/7017971399230767112
https://developer.aliyun.com/article/939609
https://developer.aliyun.com/article/905272
https://comate.baidu.com/zh/page/bwo6wdpetny
https://www.besthub.dev/articles/sliding-window-algorithm-in-sentinel-theory-implementation-and-code-walkthrough-bbe87735669c
#### 谈谈你对OAuth的理解
https://docs.spring.io/spring-security/reference/servlet/oauth2/index.html

## 第十章 MySQL数据库
### 10.2 事务
#### 如何理解MySQL的事务隔离级别 (mysql transaction isolation levels)
https://cloud.tencent.com/developer/article/2610065
https://cloud.tencent.com/developer/article/2355911
https://www.geeksforgeeks.org/dbms/transaction-isolation-levels-dbms/
https://dev.mysql.com/doc/refman/8.4/en/innodb-transaction-isolation-levels.html
#### MySQL的事务的实现原理/InnoDB如何保证ACID特性的
https://developer.cloud.tencent.com/article/1693232
https://developer.aliyun.com/article/1393369
https://cloud.tencent.com/developer/article/2559234
https://dev.mysql.com/doc/refman/9.7/en/optimizing-innodb-logging.html

#### 谈谈你对MVCC的理解
https://www.geeksforgeeks.org/dbms/what-is-multi-version-concurrency-control-mvcc-in-dbms/
https://dev.mysql.com/doc/refman/8.4/en/innodb-multi-versioning.html

#### MySQL的InnoDB如何解决幻读(How to solve phantom reading in innoDB in Mysql)
https://cloud.tencent.com/developer/article/1701996
https://cloud.tencent.com/developer/article/2181074
https://developer.aliyun.com/article/841557
https://dev.mysql.com/doc/refman/8.4/en/innodb-locking.html
https://global.php.cn/faq/550502.html

### 10.3 性能优化
#### 执行MySQL响应比较慢,你有哪些排查思路?
https://developer.aliyun.com/article/1320606
https://developer.cloud.tencent.com/article/2117169
https://developer.cloud.tencent.cn/article/2651099
