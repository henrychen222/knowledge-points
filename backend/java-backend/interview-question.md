## 分布式 (Distributed System)
### 分布式事务 (Distributed Transaction)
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

### 限流(Rate Limit)和鉴权(JWT OAuth)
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