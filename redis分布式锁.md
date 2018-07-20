## redis分布式锁

### 1、可靠性

a）互斥性。在任意时刻，只有一个客户端能持有锁。

b）不会发生死锁。即使有一个客户端在持有锁的期间崩溃而没有主动解锁，也能保证后续其他客户端能加锁。

c）具有容错性。只要大部分的Redis节点正常运行，客户端就可以加锁和解锁。

d）加锁和解锁必须是同一个客户端，客户端自己不能把别人加的锁给解了。
 
### 2、组件依赖

```
<dependency>
    <groupId>redis.clients</groupId>
    <artifactId>jedis</artifactId>
    <version>2.9.0</version>
</dependency>
```

### 3、加锁代码

正确姿势：

```
 /**
     * 释放分布式锁
     * @param jedis Redis客户端
     * @param lockKey 锁
     * @param requestId 请求标识
     * @return 是否释放成功
     */
    public static boolean releaseDistributedLock(Jedis jedis, String lockKey, String requestId) {

        String script = "if redis.call('get', KEYS[1]) == ARGV[1] then return redis.call('del', KEYS[1]) else return 0 end";
        Object result = jedis.eval(script, Collections.singletonList(lockKey), Collections.singletonList(requestId));

        if (RELEASE_SUCCESS.equals(result)) {
            return true;
        }
        return false;

    }
```

利用redis执行lua脚本的原子性来实现，将Lua代码传到jedis.eval()方法里，并使参数KEYS[1]赋值为lockKey，ARGV[1]赋值为requestId。eval()方法是将Lua代码交给Redis服务端执行，此时lua脚本被当成一个命令去执行，并且直到eval命令执行完成，Redis才会执行其他命令。

错误姿势：

```
public static void wrongReleaseLock1(Jedis jedis, String lockKey) {
    jedis.del(lockKey);
}

public static void wrongReleaseLock2(Jedis jedis, String lockKey, String requestId) {
        
    // 判断加锁与解锁是不是同一个客户端
    if (requestId.equals(jedis.get(lockKey))) {
        // 若在此时，这把锁突然不是这个客户端的，则会误解锁
        jedis.del(lockKey);
    }

}
```

第一种解锁方式没有判断现在持有的锁是不是自己的，有概率解锁其他客户端所持有的锁。

第二种方式分开两个命令执行，不具备原子性，有可能在获取锁执行完之后，锁突然超时，导致解锁其他客户端持有的锁。