# Spring Data Redis 翻译

## 前言

spring-Data-Redis项目（简称SDR）对Redis的Key-Value数据存储操作提供了更高层次的抽象，类似于Spring Framework对JDBC支持一样。

## 1 新特性

### 1.1 Spring Data Redis 1.7

- 支持 RedisCluster 1.7就支持集群处理了

- 支持 抽象资源库

### 1.2 Spring Data Redis 1.6 

- 支持 ZRANGEBYLEX

- 增强ZSET的范围操作

- RedisCache 更早的连线释放，提高了性能优化

### 1.3 Spring Data Redis 1.5

- 添加支持Redis HyperLogLog 命令的PFADD PFCOUNT PFMERGE

- 可以使用Jackson基于RedisSerializer对Java类型序列化

- 使用PropertySource配置Redis Sentinel连接，目前仅Jedis客户端支持 

## 2. 要求

Spring Data Redis1.2.x要求JDK1.6+，Spring Framwork3.2.8+

Key-Value存储服务Redis 2.6.x+

## 5. Redis 支持

`Redis 是高级的键值对存储，它和memcached很相似，但是数据集是不一致的，还有值的存储方式不仅仅支持String，还能支持lists、sets还有ordered sets`

### 5.1

Spring Data Redis提供了四种Redis服务的Java客户端包的集成，分别是 Jedis ,JRedis , SRP and Lettuce

### 5.2 搭建环境

```
	<dependency>
      <groupId>org.springframework.data</groupId>
      <artifactId>spring-data-redis</artifactId>
      <version>1.5.0.RELEASE</version>
    </dependency>
   
    <dependency>
      <groupId>redis.clients</groupId>
      <artifactId>jedis</artifactId>
      <version>2.6.2</version>
    </dependency>
```

### 5.3 连接Redis

在Spring Data Redis中通过org.springframework.data.redis.connection包中的RedisConnection和RedisConnectionFactory类来获取Redis连接。

### 5.4 配置Jedis连接

```
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xmlns:p="http://www.springframework.org/schema/p"
  xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd">

  <bean id="jedisConnectionFactory" class="org.springframework.data.redis.connection.jedis.JedisConnectionFactory" p:host-name="server" p:port="6379" />

</beans>
```

配置Jredis,SRP,Lettuce的配置和上面配置类似，只需要配置对应的RedisConnectionFactory接口实现接口

## 5.5 Redis sentinel 哨兵支持

`注:当前版本只有Jedis和lettuce支持`

Sentinel主要功能有：

- 1.监控（Monitoring）： Redis Sentinel实时监控主服务器和从服务器运行状态。

- 2.提醒（Notification）：当被监控的某个 Redis 服务器出现问题时， Redis Sentinel 可以向系统管理员发送通知， 也可以通过 API 向其他程序发送通知。

- 3.自动故障转移（Automatic failover）： 当一个主服务器不能正常工作时， Sentinel 会开始一次自动故障迁移操作，它会将失效主服务器的其中一个从服务器升级为新的主服务器，并让失效主服务器的其他从服务器改为复制新的主服务器； 当客户端试图连接失效的主服务器时， 集群也会向客户端返回新主服务器的地址， 使得集群可以使用新主服务器代替失效服务器。
Redis Sentinel 是一个分布式系统， 你可以在一个架构中运行多个 Sentinel 进程（progress）， 这些进程使用流言协议（gossip protocols)来接收关于主服务器是否下线的信息， 并使用投票协议（agreement protocols）来决定是否执行自动故障迁移， 以及选择哪个从服务器作为新的主服务器。通过Redis Sentinel可以实现Redis零手工干预并且短时间内进行M-S切换，减少业务影响时间。

常用拓扑结构：

在两个服务器中分别都部署Redis和Redis Sentinel。当Master中的Redis出现故障时（Redis进程终止、服务器僵死、服务器断电等），由Redis Sentinel将Master权限切换至Slave Redis中，并将只读模式更改为可读可写模式。应用程序通过Redis Sentinal确定当前Master Redis位置，进行重新连接。根据业务模式，可以制定两种拓扑结构：单M-S结构和双M-S结构。如果有足够多的服务器，可以配置多M-S结构。

- 1.单M-S结构
单M-S结构特点是在Master服务器中配置Master Redis（Redis-1M）和Master Sentinel（Sentinel-1M）。Slave服务器中配置Slave Redis（Redis-1S）和Slave Sentinel（Sentinel-1S）。其中 Master Redis可以提供读写服务，但是Slave Redis只能提供只读服务。因此，在业务压力比较大的情况下，可以选择将只读业务放在Slave Redis中进行。


![](http://img.blog.csdn.net/20150416101348905?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQvemh1X3RpYW53ZWk=/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/Center)

- 双M-S结构的特点是在每台服务器上配置一个Master Redis，同时部署一个Slave Redis。由两个Redis Sentinel同时对4个Redis进行监控。两个Master Redis可以同时对应用程序提供读写服务，即便其中一个服务器出现故障，另一个服务器也可以同时运行两个Master Redis提供读写服务。缺点是两个Master redis之间无法实现数据共享，不适合存在大量用户数据关联的应用使用。

```
/**
 * jedis
 */
@Bean
public RedisConnectionFactory jedisConnectionFactory() {
  RedisSentinelConfiguration sentinelConfig = new RedisSentinelConfiguration() .master("mymaster")
  .sentinel("127.0.0.1", 26379) .sentinel("127.0.0.1", 26380);
  return new JedisConnectionFactory(sentinelConfig);
}

/**
 * lettuce
 */
@Bean
public RedisConnectionFactory lettuceConnectionFactory() {
  RedisSentinelConfiguration sentinelConfig = new RedisSentinelConfiguration().master("mymaster")
  .sentinel("127.0.0.1", 26379) .sentinel("127.0.0.1", 26380);
  return new LettuceConnectionFactory(sentinelConfig);
}
```

## 5.6 RedisTemplate支持

熟悉Spring的JdbcTemplate对象的话，应该大概能猜出来RedisTemplate的作用了，RedisTemplate对象对RedisConnection进行了封装，它提供了连接管理，序列化等功能，它对Redis的交互进行了更高层次的抽象。另外还提供了Redis操作命令的操作视图，这极大的方便和简化了Redis的操作。

下表是具体的操作视图接口类介绍：

key类型操作|  | 
----|------|
ValueOperations | String/value操作  | 
ListOperations  | List操作          | 
SetOperations   | set操作           | 
ZSetOperations  | Sort Set操作      |
HashOperation   | Hash操作          |
Value约束操作     |                 
BoundValueOperations|Redis String/Value key 约束|
BoundListOperations|	Redis List key 约束|
BoundSetOperations| Redis Set key 约束|
BoundZSetOperations| Redis Sort Set key 约束|
BoundHashOperations|Redis Hash key 约束|

## 5.7 配置RedisTemplate

```
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xmlns:p="http://www.springframework.org/schema/p"
  xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd">

  <bean id="jedisConnectionFactory" class="org.springframework.data.redis.connection.jedis.JedisConnectionFactory" p:use-pool="true"/>
  <!-- redis template definition -->
  <bean id="redisTemplate" class="org.springframework.data.redis.core.RedisTemplate" p:connection-factory-ref="jedisConnectionFactory"/>
  ...

</beans>

public class Example {

  // inject the actual template
  @Autowired
  private RedisTemplate<String, String> template;

  // inject the template as ListOperations
  @Resource(name="redisTemplate")
  private ListOperations<String, String> listOps;

  public void addLink(String userId, URL url) {
    listOps.leftPush(userId, url.toExternalForm());
  }
}

```

和其他的Spring模板一样，RedisTemplate和StringRedisTemplate允许开发者直接使用Redis通过RedisCallback接口。当使用StringRedisTemplate时，callback接收到的是StringRedisConnection的实例。

```
public void useCallback() {

  redisTemplate.execute(new RedisCallback<Object>() {
    public Object doInRedis(RedisConnection connection) throws DataAccessException {
      Long size = connection.dbSize();
      // Can cast to StringRedisConnection if using a StringRedisTemplate
      ((StringRedisConnection)connection).set("key", "value");
    }
   });
}
```

### 5.8 Serializers 序列化

Spring Data Redis提供了对Key-Value的序列号，在使用RedisTemplate对象是默认使用JdkSerializationRedisSerializer实现。还提供了其它的序列化实现如：Jackson2JsonRedisSerializer，JacksonJsonRedisSerializer，GenericToStringSerializer，StringRedisSerializer，OxmSerializer。

### 5.9 Redis 消息发布订阅

Spring Data 为Redis提供了消息整合。Redis 消息大致可以分为消息生产者和消息订阅者两部分。

#### 5.9.1 生产/发布消息

可以通过RedisConnection和RedisTemplate来发布数据。
RedisConnection的数据要求是byte的数组，而RedisTemplate可以随心所欲的传输对象。

```
// send message through connection RedisConnection con = ...
byte[] msg = ...
byte[] channel = ...
con.publish(msg, channel); // send message through RedisTemplate
RedisTemplate template = ...
template.convertAndSend("hello!", "world");
```

#### 5.9.2 接收/订阅消息

RedisConnection提供`subscribe`和`pSubscribe`方法给订阅者来接收各自的信息。同时，为了改变订阅者的连接和查询订阅者是否在监听中，RedisConnection提供了`getSubscription`和`isSubscribed`方法.

`注：订阅命令在Spring Data Redis是阻塞的，所以在连接中调用订阅方法将会为等待消息而造成阻塞，除非订阅者取消订阅。取消订阅，调用的方法是unsubscribe或者pUnsubscribe`

 为了订阅消息，需要实现`MessageListener`,每次当一条消息到达时，将会调用回调方法，订阅者就可以在`onMessage`方法里面获取。
 

##### Message Listener Containers

 如果订阅者连接后并且线程管理者为每个线程仅仅只分配一个监听者的话，是非常低效的，为了解决这个问题，Spring Data 提供了RedisMessageListenerContainer.
 
  RedisMessageListenerContainer 作为消息监听的容易，它用于从Redis通道接收消息并且注入MessageListener.这个监听容器负责所有的消息接待，并且分发到对应的监听者。
  
  为了协助异步的处理消息，容器要求一个`TaskExecutor`用于分发消息。
  
##### MessageListenerAdapter

 MessageListenerAdapter 作为Spring的异步消息支持，相对于MessageListener接口更加的简介。
 
 ```
 public interface MessageDelegate {
  void handleMessage(String message);
  void handleMessage(Map message); 
  void handleMessage(byte[] message);
  void handleMessage(Serializable message);
  // pass the channel/pattern as well
  void handleMessage(Serializable message, String channel);
 }
 ```
 
 下面是Redis的配置
 
 
 ```
 <?xml version="1.0" encoding="UTF-8"?>
 <beans xmlns="http://www.springframework.org/schema/beans"
   xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
   xmlns:redis="http://www.springframework.org/schema/redis"
   xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd
   http://www.springframework.org/schema/redis http://www.springframework.org/schema/redis/spring-redis.xsd">

<!-- the default ConnectionFactory -->
<redis:listener-container>
  <!-- the method attribute can be skipped as the default method name is "handleMessage" -->
  <redis:listener ref="listener" method="handleMessage" topic="chatroom" />
</redis:listener-container>

<bean id="listener" class="redisexample.DefaultMessageDelegate"/>
 ...
<beans>
 ```
 
 `注：监听主题可以是一个通道或者是一个模式 如：topic='chatroom' 或者 topic='*room'`
 
 ```
 <bean id="messageListener" class="org.springframework.data.redis.listener.adapter.MessageListenerAdapter">
  <constructor-arg>
    <bean class="redisexample.DefaultMessageDelegate"/>
  </constructor-arg>
</bean>

<bean id="redisContainer" class="org.springframework.data.redis.listener.RedisMessageListenerContainer">
  <property name="connectionFactory" ref="connectionFactory"/>
  <property name="messageListeners">
    <map>
      <entry key-ref="messageListener">
        <bean class="org.springframework.data.redis.listener.ChannelTopic">
          <constructor-arg value="chatroom">
        </bean>
      </entry>
    </map>
  </property>
</bean>
 ```
 
### 6.Redis Transactions 事务

redis对事务的支持目前还比较简单。redis只能保证一个client发起的事务中的命令可以连续的执行，而中间不会插入其他client的命令。由于redis是单线程来处理所有client的请求的所以做到这点是很容易的。一般情况下redis在接受到一个client发来的命令后会立即处理并 返回处理结果，但是当一个client在一个连接中发出multi命令有，这个连接会进入一个事务上下文，该连接后续的命令并不是立即执行，而是先放到一个队列中。当从此连接受到exec命令后，redis会顺序的执行队列中的所有命令。并将所有命令的运行结果打包到一起返回给client.然后此连接就 结束事务上下文。
  
#### 一、事务相关命令

- multi：标记一个事务块的开始。事务块内的多条命令会按照先后顺序被放进一个队列当中，最后由 EXEC 命令原子性(atomic)地执行。

- exec：执行所有事务块内的命令。假如某个(或某些) key 正处于 WATCH 命令的监视之下，且事务块中有和这个(或这些) key 相关的命令，那么 EXEC 命令只在这个(或这些) key没有被其他命令所改动的情况下执行并生效，否则该事务被打断(abort)。

- discard：取消事务，放弃执行事务块内的所有命令。如果正在使用 WATCH 命令监视某个(或某些) key，那么取消所有监视，等同于执行命令 UNWATCH 

- watch：监视一个(或多个) key ，如果在事务执行之前这个(或这些) key 被其他命令所改动，那么事务将被打断，watch不会开启事务。

- unwatch：取消 WATCH 命令对所有 key 的监视。如果在执行 WATCH 命令之后， EXEC 命令或 DISCARD 命令先被执行了的话，那么就不需要再执行 UNWATCH 了。因为 EXEC 命令会执行事务，因此 WATCH 命令的效果已经产生了；而 DISCARD 命令在取消事务的同时也会取消所有对 key 的监视，因此这两个命令执行之后，就没有必要执行 UNWATCH 了。


```
./bin/redis-cli -h 192.168.36.189 -p 6379  
192.168.36.189:6379> watch a  
OK  
192.168.36.189:6379> get a  
(nil)  
192.168.36.189:6379> multi  
OK  
192.168.36.189:6379> set a 2  
QUEUED  
192.168.36.189:6379> incr a  
QUEUED  
192.168.36.189:6379> exec  
1) OK  
2) (integer) 3  
192.168.36.189:6379>  

``` 
二、代码实例

```
package cn.slimsmart.redis.demo.transaction;  
  
import java.util.List;  
  
import redis.clients.jedis.Jedis;  
import redis.clients.jedis.Transaction;  
  
public class TransactionTest {  
  
    public static void main(String[] args) throws InterruptedException {  
        @SuppressWarnings("resource")  
        Jedis jedis = new Jedis("192.168.36.189", 6379);  
        Transaction t=jedis.multi();  
        t.set("key1", "aaa");  
        Thread.sleep(1000);  
        t.set("key2", "bbb");  
        List<Object> oList=t.exec();  
        System.out.println(oList);  
          
        jedis.watch("key1");  
        t = jedis.multi();  
        t.set("key2", "ccc");  
        t.set("key3", "ddd");  
        t.get("key3");  
        oList = t.exec();  
        System.out.println(oList);  
    }  
}  
```

+ 1.当事务执行t.exec()的时候，事务内的命令才会连续执行，并且中间不会插入其它client的命令。

+ 2.一个redis的jedis 只能开启一个事务，开启多个会抛异常。

+ 3.watch操作并不一定非要在事务内操作，也可以在事物外进行watch。

redis只能保证事务的每个命令连续执行，但是如果事务中的一个命令失败了，并不回滚其他命令，比如使用的命令类型不匹配。当事务的执行过程中，如果redis意外的挂了。很遗憾只有部分命令执行了，后面的也就被丢弃了。当然如果我们使用的append-only file方式持久化，redis会用单个write操作写入整个事务内容。即是是这种方式还是有可能只部分写入了事务到磁盘。发生部分写入事务的情况下，redis重启时会检测到这种情况，然后失败退出。可以使用redis-check-aof工具进行修复，修复会删除部分写入的事务内容。修复完后就能够重新启动了。参考：http://blog.csdn.net/freebird_lb/article/details/7734008

```
//execute a transaction
List<Object> txResults = redisTemplate.execute(new SessionCallback<List<Object>>() {
  public List<Object> execute(RedisOperations operations) throws DataAccessException {
    operations.multi();
    operations.opsForSet().add("key", "value1");
	operations.opsForSet().get("key");
    // This will contain the results of all ops in the transaction
    return operations.exec();
  }
});
System.out.println("Number of items added to set: " + txResults.get(0));
```

`说明`

- 在事务中的操作返回都是null，因此不能再execute中对操作的结果进行处理。比如这里get("key")的结果

- Set操作中如果字段存在则返回false（redis中是0），不存在返回true（redis中是1）与字段对应的值是否更新无关联

- exec()方法返回List<Obj>中的对象对应事务中执行的每条命令的返回结果

### 7. @Transactional 支持

 事务默认是不支持的，但是如果设置了setEnableTransactionSupport(ture)的话，RedisTemplate就能够支持。
 
 ```
 /** Sample Configuration **/
@Configuration
public class RedisTxContextConfiguration {
  @Bean
  public StringRedisTemplate redisTemplate() {
    StringRedisTemplate template = new StringRedisTemplate(redisConnectionFactory());
    // explicitly enable transaction support
    template.setEnableTransactionSupport(true);
    return template;
  }

  @Bean
  public PlatformTransactionManager transactionManager() throws SQLException {
    return new DataSourceTransactionManager(dataSource());
  }

  @Bean
  public RedisConnectionFactory redisConnectionFactory( // jedis, lettuce, srp,... );

  @Bean
  public DataSource dataSource() throws SQLException { // ... }
}
 ```
 
 ```
 /** Usage Constrainsts **/

// executed on thread bound connection
template.opsForValue().set("foo", "bar");

// read operation executed on a free (not tx-aware)
connection template.keys("*");

// returns null as values set within transaction are not visible
template.opsForValue().get("foo");
 ```
 
### 8. Pipelining

Redis提供支持管道可以支持发送多条命令到服务器而不需要等待响应并且一下子就可以读取回复。管道对于当你需要一次性发送多条命令的时候提供了性能，比如在相同的List中添加多个元素。

Spring Data Redis提供提供了多个RedisTemplate方法为了在一个管道中执行命令，如果你不关心管道操作的结果，你可以用标准的`execute`方法.

```
//pop a specified number of items from a queue
List<Object> results = stringRedisTemplate.executePipelined(
  new RedisCallback<Object>() {
    public Object doInRedis(RedisConnection connection) throws DataAccessException {
      StringRedisConnection stringRedisConn = (StringRedisConnection)connection;
      for(int i=0; i< batchSize; i++) {
        stringRedisConn.rPop("myqueue");
      }
    return null;
  }
});
```

### 9. Redis 脚本

```
@Bean
public RedisScript<Boolean> script() {
  DefaultRedisScript<Boolean> redisScript = new DefaultRedisScript<Boolean>();
  redisScript.setScriptSource(new ResourceScriptSource(new ClassPathResource("META-INF/scripts/checkandset.lua")));
  redisScript.setResultType(Boolean.class);
}
```

```
public class Example {
  @Autowired
  RedisScript<Boolean> script;
  public boolean checkAndSet(String expectedValue, String newValue) {
    return redisTemplate.execute(script, Collections.singletonList("key"), expectedValue, newValue);
  }
}
```



 



