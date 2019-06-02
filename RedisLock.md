```java
public class RedisLockTest{
 public static void main(String[] args) {
     JedisPool jedisPool = ...
     Lock lock = new RedisLock(jedisPool, "LOCK_KEY_TEST", 5);
 
//启动线程1
        new Thread(() -> {
            lock.lock();
            System.out.println("1111获得锁");
            try {
                Thread.sleep(1000);
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
            lock.unlock();
        }).start();
//启动线程2
        new Thread(() -> {
            lock.lock();
            System.out.println("222获得锁");
            try {
                Thread.sleep(2000);
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
            lock.unlock();
        }).start();
 }
}
```