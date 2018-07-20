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

### 3、实现原理

a）获取锁

lua脚本：

```
"if (redis.call('exists', KEYS[1]) == 0) then "
                    + "redis.call('hset', KEYS[1], ARGV[2], 1); "
                    + "redis.call('pexpire', KEYS[1], ARGV[1]); "
                    + "return nil; "
                    + "end; "
                    + "if (redis.call('hexists', KEYS[1], ARGV[2]) == 1) then "
                    + "redis.call('hincrby', KEYS[1], ARGV[2], 1); "
                    + "redis.call('pexpire', KEYS[1], ARGV[1]); "
                    + "return nil; "
                    + "end; "
                    + "return redis.call('pttl', KEYS[1]);";
```

b）释放锁

```
"if (redis.call('exists', KEYS[1]) == 0) then "
                    + "redis.call('publish', KEYS[2], ARGV[1]); "
                    + "return 1; "
                    + "end;"
                    + "if (redis.call('hexists', KEYS[1], ARGV[3]) == 0) then "
                    + "return 0;"
                    + "end; "
                    + "local counter = redis.call('hincrby', KEYS[1], ARGV[3], -1); "
                    + "if (counter > 0) then "
                    + "redis.call('pexpire', KEYS[1], ARGV[2]); "
                    + "return 0; "
                    + "else "
                    + "redis.call('del', KEYS[1]); "
                    + "redis.call('publish', KEYS[2], ARGV[1]); "
                    + "return 1; "
                    + "end; "
                    + "return 0;";

```

注意事项：

```
//解锁
jedis.del(lockKey)
```

当持有锁的客户端执行操作导致锁超时时，执行解锁操作时，可能会导致释放其他客户端持有的锁。

```
//解锁
if （“value”.equals(jedis.get(lockKey))） {
    //此时锁突然超时，可能会导致解锁其他客户端持有的锁
    jedis.del(lockKey);
}
```

第一步执行完，如果锁突然超时，可能会导致客户端解锁其他客户端持有的锁。

