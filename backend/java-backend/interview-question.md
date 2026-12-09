## 第二章 并发编程与多线程 (Concurrent Programming and multithread)
### 2.2 JUC和锁
#### 什么是AQS?()

#### 如何理解AQS的实现原理?()

#### AQS为什么要使用双向链表?()

#### 什么是CAS?()

#### 什么是乐观锁, 什么是悲观锁?()

#### 什么是条件下会产生死锁,如何避免死锁?()

#### synchronized和Lock的区别是什么?()

#### 什么是可重入锁, 它的作用是什么?()

#### ReentrantLock的实现原理是什么?()

#### ReentrantLock的如何实现锁的公平性和非公平性的?()

#### 说说你对行锁,间隙锁,临键锁的理解()

#### 如何理解Java中令人眼花缭乱的各种并发锁()

#### 阻塞队列被异步消费,怎么保持顺序()

#### 基于数组的阻塞队列ArrayBlockingQueue的实现原理是什么?()

### 2.2 多线程与线程池
#### Thread和Runnable的区别是什么 ()

#### 什么是守护线程,他有什么特点 ()

#### Block和waiting两种线程状态有什么区别? ()

#### 为什么启动线程不能直接调用run()方法, 调用两次start()方法会有什么后果? ()

#### 谈谈你对Java线程5种状态流转原理的理解()

#### 谈谈你对线程池的理解()

#### java有哪些实现线程池的方式()

#### 线程池是如何回收线程的()

#### 线程池是如何实现线程复用的?()

#### 线程池如何知道一个线程的任务已经执行完成?()

#### 当任务数超过线程池的核心线程数时,如何让任务不进人队列()

#### 什么是伪共享,如何避免伪共享?()

#### wait和notify为什么要写在synchronized代码块中?()

#### wait和sleep是否触发锁的释放及CPU资源释放?()

#### volatile关键字有什么用, 它的实现原理是什么?()

#### 说说你对CompletableFuture的理解()

#### 谈谈你对ThreadLocal实现原理的理解()

#### CountDownLatch对CyclicBarrier有什么区别?()

#### 谈谈你对Happen-Before的理解()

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
