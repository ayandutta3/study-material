**Question 1:** ThreadPoolExecutor with core size 10, max size 50 and an unbounded queue. Traffic spikes 10x. How many threads actually run?

**Answer:** At most **10 threads** (`corePoolSize`) actually run.
- **How `ThreadPoolExecutor` works:** When a task is submitted via `execute()` or `submit()`, Java's `ThreadPoolExecutor` follows a strict decision order:
    
    1. If fewer than `corePoolSize` (10) threads are running, it creates a **new thread** even if some threads are idle.
        
    2. Once 10 threads are active, incoming tasks are placed into the **work queue** (`BlockingQueue.offer()`).
        
    3. Only if the queue is **full** (`offer()` returns `false`) does the executor create extra threads up to `maximumPoolSize` (50).
- **What is a bounded queue vs. an unbounded queue:**
    - **Bounded queue:** A `BlockingQueue` configured with a **fixed maximum capacity** (for example `new ArrayBlockingQueue<>(20)` or `new LinkedBlockingQueue<>(100)`). Once that limit is reached, `offer()` returns `false`, prompting `ThreadPoolExecutor` to scale up to `maximumPoolSize`—and once both the max threads and queue are full, new tasks trigger the `RejectedExecutionHandler` (backpressure).
    - **Unbounded queue:** A `BlockingQueue` with **no fixed capacity limit** (for example `new LinkedBlockingQueue<>()`, whose default capacity is `Integer.MAX_VALUE`). Because it can practically hold endless tasks, `offer()` never returns `false` due to capacity limits, so `ThreadPoolExecutor` never creates threads beyond `corePoolSize` and never rejects tasks due to queue saturation.
- **Why an unbounded queue prevents scaling:** Because `offer()` always succeeds in `new LinkedBlockingQueue<>()`, tasks keep piling up in memory, the queue-full condition is never triggered, and threads 11 through 50 are never created.
- **Production impact of a 10x spike:** Under a 10x traffic surge, queued tasks wait longer (increasing latency), and unconsumed tasks can accumulate in the JVM heap until an `OutOfMemoryError` occurs.
- **How to fix it in production:** Use a **bounded queue** (for example `new ArrayBlockingQueue<>(20)` or `new ArrayBlockingQueue<>(500)`) paired with an explicit `RejectedExecutionHandler` (such as `AbortPolicy` or returning HTTP `429 Too Many Requests` / `503 Service Unavailable`) so the system applies backpressure and fails fast rather than running out of memory.
### Unbounded Queue Example (`UnboundedPoolDemo.java`)
Java

```
// Queue implementation used to buffer tasks waiting for an available worker thread
import java.util.concurrent.LinkedBlockingQueue;
// Configurable thread-pool implementation that manages core/max threads and work queues
import java.util.concurrent.ThreadPoolExecutor;
// Time unit used to specify how long excess idle threads stay alive before termination
import java.util.concurrent.TimeUnit;

// Sample program demonstrating why an unbounded queue prevents scaling past corePoolSize
public class UnboundedPoolDemo {

    // Main entry point that creates the executor and submits a burst of tasks
    public static void main(String[] args) {

        // Create ThreadPoolExecutor:
        // - corePoolSize = 10: keeps up to 10 threads active/ready
        // - maximumPoolSize = 50: upper thread ceiling, only reached when the work queue is full
        // - keepAliveTime = 60L SECONDS: idle time before non-core threads above 10 are reclaimed
        // - workQueue = new LinkedBlockingQueue<>(): unbounded queue (default capacity Integer.MAX_VALUE),
        //   so offer() always returns true and threads 11..50 never start
        ThreadPoolExecutor executor = new ThreadPoolExecutor(
                10,
                50,
                60L,
                TimeUnit.SECONDS,
                new LinkedBlockingQueue<>()
        );

        // Submit 100 tasks quickly to simulate a 10x traffic spike
        for (int i = 1; i <= 100; i++) {

            // Copy loop variable into a final local variable so each lambda captures its own task number
            final int taskId = i;

            // Submit the task to the executor:
            // - Tasks 1..10 trigger creation of 10 core threads immediately
            // - Tasks 11..100 are placed into the unbounded queue without spawning extra threads
            executor.execute(() -> {

                // Print which task is running and which worker thread is executing it (only 10 thread names appear)
                System.out.println("Task " + taskId + " running on " + Thread.currentThread().getName());

                try {
                    // Simulate blocking/processing work taking 500 ms per task
                    Thread.sleep(500);
                } catch (InterruptedException e) {
                    // Restore the interrupted flag instead of silently clearing it
                    Thread.currentThread().interrupt();
                }
            });
        }
    }
}
```
### Bounded Queue Example (`BoundedPoolDemo.java`)
Java

```
// Fixed-capacity queue implementation used to cap waiting tasks and trigger pool scaling
import java.util.concurrent.ArrayBlockingQueue;
// Exception thrown by AbortPolicy when both max threads and the bounded queue are full
import java.util.concurrent.RejectedExecutionException;
// Configurable thread-pool implementation that manages core/max threads and work queues
import java.util.concurrent.ThreadPoolExecutor;
// Time unit used to specify how long excess idle threads stay alive before termination
import java.util.concurrent.TimeUnit;

// Sample program demonstrating how a bounded queue scales up to maximumPoolSize and rejects excess tasks
public class BoundedPoolDemo {

    // Main entry point that creates a bounded-queue executor and submits 100 tasks
    public static void main(String[] args) {

        // Create ThreadPoolExecutor:
        // - corePoolSize = 10: first 10 tasks create 10 core threads
        // - maximumPoolSize = 50: once the 20-slot queue is full, up to 40 extra threads (total 50) can start
        // - keepAliveTime = 60L SECONDS: extra threads above 10 terminate after 60s idle
        // - workQueue = new ArrayBlockingQueue<>(20): bounded queue holding at most 20 waiting tasks
        // - handler = AbortPolicy(): throws RejectedExecutionException when threads=50 and queue=20 are full
        ThreadPoolExecutor executor = new ThreadPoolExecutor(
                10,
                50,
                60L,
                TimeUnit.SECONDS,
                new ArrayBlockingQueue<>(20),
                new ThreadPoolExecutor.AbortPolicy()
        );

        // Submit 100 tasks quickly to simulate a 10x traffic spike
        for (int i = 1; i <= 100; i++) {

            // Copy loop variable into a final local variable for lambda capture
            final int taskId = i;

            try {
                // Submit task:
                // - Tasks 1..10 -> run on 10 core threads
                // - Tasks 11..30 -> buffered in the 20-item ArrayBlockingQueue
                // - Tasks 31..80 -> queue is full (offer() returns false), so pool creates threads up to 50
                // - Tasks 81..100 -> pool at 50 threads and queue at 20 are full, triggering AbortPolicy
                executor.execute(() -> {

                    // Log task ID and active worker thread name (can scale up to pool-1-thread-50)
                    System.out.println("Task " + taskId + " running on " + Thread.currentThread().getName());

                    try {
                        // Simulate work taking 500 ms per task
                        Thread.sleep(500);
                    } catch (InterruptedException e) {
                        // Restore interrupt flag if interrupted while sleeping
                        Thread.currentThread().interrupt();
                    }
                });
            } catch (RejectedExecutionException ex) {

                // Handle rejected task cleanly (e.g., return HTTP 429/503 in a real web service)
                System.out.println("Task " + taskId + " rejected due to overload");
            }
        }
    }
}
```
**Question 2:** Concurrent transfers A to B and B to A hang indefinitely. How do you conclusively diagnose the root cause from a thread dump?
**Answer:** This is a classic **AB-BA deadlock**—a circular wait condition where Thread 1 acquires a lock on **Account A** and waits for a lock on **Account B**, while Thread 2 acquires a lock on **Account B** and waits for a lock on **Account A**. Neither thread can make progress, so both hang indefinitely.
- **How the deadlock happens:**
    1. Thread 1 starts `transfer(accountA, accountB, amount)` and locks `accountA`.
    2. Thread 2 starts `transfer(accountB, accountA, amount)` and locks `accountB`.
    3. Thread 1 now tries to lock `accountB`, which is already held by Thread 2—so Thread 1 blocks/parks.
    4. Thread 2 now tries to lock `accountA`, which is already held by Thread 1—so Thread 2 blocks/parks.
    5. Because neither thread releases its held lock while waiting for the other, the cycle is permanent unless intervened externally.
- **How to conclusively diagnose the root cause from a thread dump:**
    1. **Capture a thread dump:** Run `jstack <pid>` or `jcmd <pid> Thread.print` (or inspect a dump from your APM/container diagnostics). Taking two dumps a few seconds apart confirms the threads stay stuck in the exact same lock states.
    2. **Check the JVM deadlock summary (for intrinsic `synchronized` monitors):** For `synchronized` locks, `jstack` / `jcmd` scans monitor ownership cycles and prints a **"Found one Java-level deadlock:"** block near the end of the dump, listing each deadlocked thread, the lock it is waiting to enter (`- waiting to lock <0x00000007...>`), and the lock it already holds (`- locked <0x00000007...>`).
    3. **Trace lock ownership manually (especially for `ReentrantLock` / AQS locks):** `ReentrantLock` uses `AbstractQueuedSynchronizer` (AQS) rather than a Java object monitor, so threads often appear in `WAITING` or `TIMED_WAITING` with `parking to wait for <0x...>` and a stack frame inside `ReentrantLock` / `LockSupport.park`. Match:
        - Which thread holds lock **X** (for example `exclusiveOwnerThread` in the AQS/lock frame or call stack holding `lockA`), and
        - Which thread is waiting on lock **X** while holding lock **Y**.
    4. **Check if the hang is actually a database row/lock deadlock rather than a JVM lock:** If threads in the JVM dump are sitting in socket/JDBC reads (`SocketInputStream.read` / `PgConnection`), the contention may be at the database level (such as `SELECT ... FOR UPDATE` on rows in opposite order). In PostgreSQL, inspect `pg_locks` and `pg_stat_activity` (`wait_event_type = 'Lock'`) to confirm blocking PIDs.
- **Deadlock Prevention vs. Timed Acquisition (`lock()` vs. `tryLock()`):**
    - **Deterministic lock ordering (prevents AB-BA completely):** Always acquire locks in a consistent global order—for example, comparing account IDs (`Account first = a.getId().compareTo(b.getId()) < 0 ? a : b;`) so both `A -> B` and `B -> A` lock the lower ID first and the higher ID second.
    - **Timed `tryLock` with timeout & retry/backoff (avoids indefinite hang):** Use `tryLock(timeout, unit)` so a thread that cannot acquire the second lock within a timeout releases the first lock, backs off briefly, and retries or fails cleanly instead of hanging forever.
### Deadlocking Code Example (`DeadlockTransferDemo.java`)
Java

```
// Lock implementation supporting explicit acquisition and release
import java.util.concurrent.locks.Lock;
// Reentrant mutual-exclusion lock used here per account
import java.util.concurrent.locks.ReentrantLock;

// Demonstrates an AB-BA deadlock when two threads transfer in opposite directions
public class DeadlockTransferDemo {

    // Simple account model holding an ID, balance, and an explicit lock
    static class Account {
        private final String id;
        private int balance;
        private final Lock lock = new ReentrantLock();

        Account(String id, int balance) {
            this.id = id;
            this.balance = balance;
        }
    }

    // Unsafe transfer: acquires 'from.lock' first, then 'to.lock' without global ordering
    public static void unsafeTransfer(Account from, Account to, int amount) {

        // Step 1: Acquire lock on the source account ('from')
        from.lock.lock();
        try {
            // Pause briefly to make the race condition deterministic and reproducible
            try {
                Thread.sleep(100);
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }

            // Step 2: Acquire lock on the destination account ('to')
            // If another thread holds 'to.lock' and is waiting on 'from.lock', both hang here
            to.lock.lock();
            try {
                // Perform balance update only after both locks are acquired
                from.balance -= amount;
                to.balance += amount;
                System.out.println(Thread.currentThread().getName()
                        + " transferred " + amount + " from " + from.id + " to " + to.id);
            } finally {
                // Always release the second lock in 'finally'
                to.lock.unlock();
            }
        } finally {
            // Always release the first lock in 'finally'
            from.lock.unlock();
        }
    }

    // Entry point launching A -> B and B -> A concurrently to trigger deadlock
    public static void main(String[] args) {
        Account accountA = new Account("A", 1000);
        Account accountB = new Account("B", 1000);

        // Thread 1 transfers A -> B (locks A first, then B)
        Thread t1 = new Thread(() -> unsafeTransfer(accountA, accountB, 100), "Transfer-A-to-B");

        // Thread 2 transfers B -> A (locks B first, then A) -> circular wait with Thread 1
        Thread t2 = new Thread(() -> unsafeTransfer(accountB, accountA, 200), "Transfer-B-to-A");

        // Start both threads concurrently
        t1.start();
        t2.start();
    }
}
```
### Safe Lock-Ordered Code Example (`SafeOrderedTransferDemo.java`)
Java
```
// Lock implementation supporting explicit acquisition and release
import java.util.concurrent.locks.Lock;
// Reentrant mutual-exclusion lock used per account
import java.util.concurrent.locks.ReentrantLock;

// Demonstrates deadlock prevention by enforcing a consistent global lock order
public class SafeOrderedTransferDemo {

    // Account model with comparable ID so lock order is deterministic across all threads
    static class Account {
        private final String id;
        private int balance;
        private final Lock lock = new ReentrantLock();

        Account(String id, int balance) {
            this.id = id;
            this.balance = balance;
        }
    }

    // Safe transfer: always locks the account with the smaller ID first, then the larger ID
    public static void safeTransfer(Account from, Account to, int amount) {

        // Guard against self-transfer locking the same account twice
        if (from.id.equals(to.id)) {
            return;
        }

        // Determine deterministic lock order based on account ID
        Account firstLockAccount = from.id.compareTo(to.id) < 0 ? from : to;
        Account secondLockAccount = from.id.compareTo(to.id) < 0 ? to : from;

        // Step 1: Acquire the lower-ID lock first regardless of transfer direction
        firstLockAccount.lock.lock();
        try {
            // Step 2: Acquire the higher-ID lock second; circular AB-BA wait cannot form
            secondLockAccount.lock.lock();
            try {
                // Update balances safely under both locks
                from.balance -= amount;
                to.balance += amount;
                System.out.println(Thread.currentThread().getName()
                        + " transferred " + amount + " from " + from.id + " to " + to.id);
            } finally {
                // Release second lock first
                secondLockAccount.lock.unlock();
            }
        } finally {
            // Release first lock last
            firstLockAccount.lock.unlock();
        }
    }

    // Entry point running A -> B and B -> A concurrently without deadlock
    public static void main(String[] args) {
        Account accountA = new Account("A", 1000);
        Account accountB = new Account("B", 1000);

        // Both threads order locks ("A" before "B"), eliminating circular wait
        Thread t1 = new Thread(() -> safeTransfer(accountA, accountB, 100), "Transfer-A-to-B");
        Thread t2 = new Thread(() -> safeTransfer(accountB, accountA, 200), "Transfer-B-to-A");

        // Start both threads concurrently
        t1.start();
        t2.start();
    }
}
```
**Question 3:** A @Transactional method catches and logs the exception, yet the partial writes still commit. Why?
**Answer:** Spring's `@Transactional` behavior is managed by a **proxy** around your bean. By default, Spring rolls back a transaction only when an **unchecked exception (`RuntimeException` or `Error`) propagates out** of the `@Transactional` method to that proxy.
- **Why partial writes commit:** If your method catches the exception and only logs it without rethrowing—or without marking the transaction rollback-only—the proxy treats the method return as normal completion and **commits** whatever SQL statements have already executed in that transaction.
- **Important edge case (self-invocation):** Calling `this.innerTransactionalMethod()` from inside the same class bypasses the Spring proxy completely, so `@Transactional` on the inner method is not applied at all.
- **How to fix it:**
    - Rethrow the exception (`throw ex;`) after logging so the transaction proxy triggers a rollback.
    - Or explicitly mark the transaction for rollback when handling the exception locally:
Java
```
// Marks the active transaction so it cannot commit even if the method returns normally
TransactionAspectSupport.currentTransactionStatus().setRollbackOnly();
```
- Keep in mind that if an outer caller expects a commit while an inner/participating transaction marked rollback-only, Spring can throw `UnexpectedRollbackException` when committing.
Java
```
// Spring transaction status helper used to mark an active transaction rollback-only
import org.springframework.transaction.interceptor.TransactionAspectSupport;

// Example showing why swallowing an exception commits partial writes and how to prevent it
public class PaymentService {

    // Fix option 1: Rethrow the exception so the @Transactional proxy rolls back
    public void transferWithRethrow() {
        try {
            // Debit step executes and flushes/stages in the current transaction
            debitSourceAccount();
            // Credit step fails with an unchecked exception
            creditTargetAccount();
        } catch (RuntimeException ex) {
            // Log context for observability, then rethrow so Spring rolls back the debit
            System.err.println("Transfer failed, rolling back: " + ex.getMessage());
            throw ex;
        }
    }
    
    // Fix option 2: Handle/swallow the exception locally, but force rollback-only explicitly
    public void transferWithRollbackOnly() {
        try {
            debitSourceAccount();
            creditTargetAccount();
        } catch (RuntimeException ex) {
            // Log error and prevent commit even though the method returns normally
            System.err.println("Transfer failed, marking rollback-only: " + ex.getMessage());
            TransactionAspectSupport.currentTransactionStatus().setRollbackOnly();
        }
    }

    private void debitSourceAccount() {
        // Simulated debit write
    }

    private void creditTargetAccount() {
        // Simulated failure after partial write
        throw new IllegalStateException("Target account frozen");
    }
}
```

**Question 4:** A @Transactional method throws a checked exception. Does the transaction roll back?
**Answer:** **No**, not by default.
- **Why:** By default, Spring's `@Transactional` rolls back automatically only on **`RuntimeException`** (unchecked) and **`Error`**. Checked exceptions (subclasses of `java.lang.Exception` that do not extend `RuntimeException`, such as `IOException` or a custom checked `PaymentGatewayException`) do **not** trigger an automatic rollback unless configured.
- **How to fix it:** Specify `rollbackFor` on `@Transactional` to roll back on checked exceptions (`Exception.class` or a specific checked exception class), and use `noRollbackFor` if specific exceptions should still allow commit.
Java
```
// Spring annotation used to declare transaction boundaries and rollback rules
import org.springframework.transaction.annotation.Transactional;
// Example checked exception
import java.io.IOException;

// Demonstrates default vs. explicit rollback behavior for checked exceptions
public class InvoiceExportService {

    // Default behavior: throwing IOException (a checked exception) does NOT roll back by default
    @Transactional
    public void exportDefault(boolean fail) throws IOException {
        markExportStarted();
        if (fail) {
            // Transaction may still commit despite this checked exception
            throw new IOException("Storage write failed");
        }
    }

    // Explicit rollbackFor: rolls back on any Exception (including checked exceptions)
    @Transactional(rollbackFor = Exception.class)
    public void exportWithRollbackFor(boolean fail) throws IOException {
        markExportStarted();
        if (fail) {
            // Checked exception triggers transaction rollback
            throw new IOException("Storage write failed");
        }
    }

    private void markExportStarted() {
        // Simulated DB state update
    }
}
```

**Question 5:** Scaling from 5 to 20 pods causes Postgres to start rejecting connections. What is the cause?
**Answer:** Each application pod creates its own connection pool (for example, HikariCP). Total open connections to PostgreSQL equal `(number of pods) * (connections per pod)`—plus any other services, replicas, migrations, or monitoring/admin connections.
- **Why scaling from 5 to 20 pods causes rejections:** If each pod has `maximumPoolSize = 10`, scaling from **5 to 20 pods** jumps pool connections from **50 to 200**. If PostgreSQL's `max_connections` is `100` (a common default) or if memory/backend limits are reached, new connection attempts fail with `FATAL: sorry, too many clients already`.
- **Why simply raising `max_connections` is often not enough:** Each PostgreSQL connection uses a separate OS process/backend with per-connection memory (`work_mem`, temp buffers) and adds CPU scheduling and lock contention when too many backends run concurrently.
- **How to fix it:**
    - **Right-size `maximumPoolSize` per pod:** Keep per-pod pool sizes small and aligned with actual concurrency and DB CPU cores rather than guessing high numbers.
    - **Introduce a connection pooler like PgBouncer:** Use **transaction pooling** mode so many pod connections multiplex over a smaller pool of actual PostgreSQL connections.
YAML
```
# Example Spring Boot + HikariCP configuration per pod (tuned for horizontal scaling)
spring:
  datasource:
    url: jdbc:postgresql://pgbouncer.internal:6432/orders_db
    hikari:
      # Keep per-pod pool modest so 20 pods * 5 = 100 client connections (and fewer via PgBouncer)
      maximum-pool-size: 5
      minimum-idle: 2
      # Fail fast if no connection becomes available within 3 seconds instead of hanging threads
      connection-timeout: 3000
      # Recycle idle connections periodically to prevent stale connections behind proxies/firewalls
      max-lifetime: 1800000
```
**Question 6:** Adding partitions to a Kafka topic breaks per-customer ordering. Why?
**Answer:** Apache Kafka guarantees message ordering **only within a single partition**, not across an entire topic. When messages are produced with a customer key (for example `customerId = "CUST_42"`), Kafka's default key-based partitioner maps that key to a partition using the current partition count (conceptually `toPositive(murmur2(keyBytes)) % numPartitions`).
- **Why adding partitions breaks ordering:** When you increase partitions (for example from `6` to `12`), the modulo calculation `hash("CUST_42") % 12` can yield a **different partition** than `hash("CUST_42") % 6`.
    - Earlier events for `"CUST_42"` may still sit queued or in-flight on the old partition (say Partition `2`).
    - Newer events for `"CUST_42"` begin landing on a new partition (say Partition `9`).
    - Because consumers consume partitions independently and often concurrently, newer events can be processed before older events for the same customer.
- **How to handle this in production:**
    - **Size partitions upfront:** Estimate peak throughput, consumer concurrency, and retention needs before going live so you rarely need to expand partitions later.
    - **Handle out-of-order events or sequence explicitly:** If partition expansion is unavoidable, include an event sequence number or monotonic version/timestamp per customer, pause/drain producers if strict ordering is mandatory during rebalancing, or serialize/order per key in downstream processing.
Java

```
// Kafka producer and record classes used to publish keyed customer events
import org.apache.kafka.clients.producer.KafkaProducer;
import org.apache.kafka.clients.producer.ProducerRecord;
import java.util.Properties;

// Demonstrates keyed publishing where changing topic partition count alters hash(key) % numPartitions
public class CustomerOrderProducer {

    public static void main(String[] args) {
        Properties props = new Properties();
        props.put("bootstrap.servers", "localhost:9092");
        props.put("key.serializer", "org.apache.kafka.common.serialization.StringSerializer");
        props.put("value.serializer", "org.apache.kafka.common.serialization.StringSerializer");
        // Enable idempotence so retries within a single partition preserve order
        props.put("enable.idempotence", "true");

        try (KafkaProducer<String, String> producer = new KafkaProducer<>(props)) {
            String customerId = "CUST_42";

            // Event 1 and Event 2 share the same key; if partitions increase mid-stream,
            // subsequent events for CUST_42 may hash to a different partition than earlier ones
            producer.send(new ProducerRecord<>("customer-orders", customerId, "ORDER_CREATED"));
            producer.send(new ProducerRecord<>("customer-orders", customerId, "ORDER_PAID"));
            producer.flush();
        }
    }
}
```

**Question 7:** Redis hits its memory limit and writes begin failing. Which configuration governs this behavior?
**Answer:** Two Redis configuration parameters govern this behavior: **`maxmemory`** and **`maxmemory-policy`**.
- **`maxmemory`:** Sets the maximum amount of memory Redis may use for stored data (for example `maxmemory 2gb`). Once memory usage reaches this ceiling, Redis checks `maxmemory-policy` before accepting write operations that allocate additional memory.
- **`maxmemory-policy`:** Determines what Redis does when `maxmemory` is reached:
    - **`noeviction` (default):** Redis **does not evict keys**. Write commands that require extra memory (`SET`, `HSET`, `LPUSH`, `SADD`, `ZADD`, etc.) fail immediately with `OOM command not allowed when used memory > 'maxmemory'`. Read commands (`GET`, `HGET`) and `DEL` continue to succeed.
    - **Eviction policies (`volatile-*` and `allkeys-*`):** Redis evicts keys to free memory—using **LRU** (least recently used), **LFU** (least frequently used), **random**, or **TTL** (nearest expiration)—either only among keys with an expiration (`volatile-*`) or across all keys (`allkeys-*`).
- **How to choose in production:**
    - If Redis is a **cache**, set `maxmemory` and an eviction policy such as `allkeys-lru` or `allkeys-lfu`, and monitor `evicted_keys` so you know when to scale memory.
    - If Redis backs queues, rate limiters, or stateful data where silent eviction would corrupt state, keep `noeviction` (or appropriate bounds) and add monitoring/backpressure rather than silently dropping keys.
Code snippet

```
# Example redis.conf settings for a cache workload vs. a non-evicting store
maxmemory 2gb

# For a general cache: evict least-frequently-used keys across all keys when memory hits 2gb
maxmemory-policy allkeys-lfu

# For strict no-eviction behavior (writes fail with OOM once maxmemory is reached):
# maxmemory-policy noeviction
```

**Question 8:** A JWT remains valid for 30 minutes after user logout. Why, and what would you change?
**Answer:** Standard **JWTs (JSON Web Tokens)** are **stateless and self-contained**. Once issued and signed by the authorization/auth service, a resource server or API gateway verifies the cryptographic signature and checks the `exp` (expiration) claim locally—without querying a central session store on every request.
- **Why logout doesn't immediately invalidate the token:** Logging out on the client removes the token from browser/mobile storage, or sets a logout flag on the backend, yet any copy of that JWT remains cryptographically valid until its 30-minute `exp` timestamp passes.
- **What to change in production:**
    1. **Short-lived access tokens + rotating refresh tokens:** Keep access tokens short-lived (for example **5–15 minutes**) and issue a **refresh token** (stored in an `HttpOnly`, `Secure` cookie or secure store) that is tracked server-side and revoked on logout or rotation.
    2. **Token denylist / blocklist in Redis (`jti`):** On logout, password change, or suspected compromise, write the token's unique JWT ID (`jti`) into **Redis** with a **TTL equal to the token's remaining lifetime**. Authentication middleware checks whether `jti` is present in the denylist before accepting the request.
    3. **Trade-off:** A denylist adds a fast network/Redis lookup on protected requests, which is usually worth it for sensitive endpoints or logout guarantees.

Java

```
// Conceptual auth filter check using a Redis token denylist keyed by JWT ID ("jti")
import java.time.Duration;

public class TokenRevocationService {

    // Pseudocode/interface representing Redis operations
    interface RevocationStore {
        void put(String key, String value, Duration ttl);
        boolean exists(String key);
    }

    private final RevocationStore store;

    public TokenRevocationService(RevocationStore store) {
        this.store = store;
    }

    // Called on logout: store 'jti' only for the remaining lifetime of the JWT
    public void revokeToken(String jti, Duration remainingTtl) {
        if (!remainingTtl.isNegative() && !remainingTtl.isZero()) {
            store.put("revoked:jti:" + jti, "1", remainingTtl);
        }
    }

    // Called on incoming authenticated request before trusting the JWT
    public boolean isRevoked(String jti) {
        return store.exists("revoked:jti:" + jti);
    }
}
```

**Question 9:** A Spring Boot app takes 90 seconds to start and Kubernetes keeps restarting it. What is misconfigured?
**Answer:** Kubernetes is killing the container during startup because the **`livenessProbe`** failure window (`initialDelaySeconds` + `failureThreshold * periodSeconds`) expires before the 90-second Spring Boot startup finishes, and there is no **`startupProbe`** protecting the startup phase.
- **How Kubernetes probes work together:**
    - **`startupProbe`:** Runs first when the container starts. While `startupProbe` is still succeeding or within budget, **`livenessProbe` and `readinessProbe` are held back** until `startupProbe` passes once.
    - **`readinessProbe`:** Controls whether the pod receives traffic from a Kubernetes `Service`. Failing `readinessProbe` removes the pod from Service endpoints without restarting the container.
    - **`livenessProbe`:** Checks whether the container is alive/healthy. Failing `livenessProbe` `failureThreshold` times in a row causes `kubelet` to **restart the container**.
- **Why 90 seconds causes restarts:** If `livenessProbe` starts after `20s` and fails after `3` checks every `10s` (`20 + 30 = 50s`), Kubernetes restarts the pod around 50 seconds—before Spring Boot finishes initializing beans, opening database pools, or connecting to brokers/registries—creating a crash-restart loop.
- **How to fix it:**
    - Add a **`startupProbe`** whose maximum total time (`failureThreshold * periodSeconds`) exceeds 90 seconds (for example `150s`).
    - Ensure `livenessProbe` only checks basic container liveness (not transient downstream outages that shouldn't restart the pod).
    - Also profile and speed up startup (avoid heavy reflection/classpath scans, defer non-critical initialization, or check slow network calls during `@PostConstruct` / startup).
YAML

```
# Example Kubernetes pod probe configuration for a slow-starting (~90s) Spring Boot app
spec:
  containers:
    - name: order-service
      image: order-service:1.0.0
      startupProbe:
        httpGet:
          path: /actuator/health/liveness
          port: 8080
        # Up to 30 * 5s = 150s allowed for initial startup before liveness/readiness begin
        periodSeconds: 5
        failureThreshold: 30
      readinessProbe:
        httpGet:
          path: /actuator/health/readiness
          port: 8080
        periodSeconds: 5
        failureThreshold: 3
      livenessProbe:
        httpGet:
          path: /actuator/health/liveness
          port: 8080
        periodSeconds: 10
        failureThreshold: 3
```

**Question 10:** CompletableFuture.supplyAsync() invoked without an explicit executor. Which threads execute the task?
**Answer:** When you call `CompletableFuture.supplyAsync(supplier)` without passing an `Executor`, the task is submitted to **`ForkJoinPool.commonPool()`**—unless the JVM's common pool parallelism is `0` (for example `-Djava.util.concurrent.ForkJoinPool.common.parallelism=0`), in which case it spawns a new `Thread` per task.
- **Why relying on `commonPool()` is risky in production:**
    - **`ForkJoinPool.commonPool()` is shared JVM-wide:** Java parallel streams and other `CompletableFuture` calls without an explicit executor use the same pool.
    - **Limited thread count:** Its default parallelism is typically `Runtime.getRuntime().availableProcessors() - 1` (and inside containers, CPU limits/quotas affect available processors).
    - **Blocking I/O starves other work:** If you run blocking calls (database queries, REST/gRPC calls, file I/O) inside `commonPool()`, worker threads block waiting on I/O, starving parallel streams and other async tasks across the JVM.
- **Best practice:** Always pass a dedicated `Executor` (such as a properly sized `ThreadPoolExecutor` or virtual-thread executor on Java 21+) for production workloads, especially blocking I/O.
Java

```
// Executor classes for running CompletableFuture tasks on a dedicated pool
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

public class AsyncExecutorDemo {

    public static void main(String[] args) {
        // Uses ForkJoinPool.commonPool() (shared across the JVM; avoid for blocking I/O)
        CompletableFuture<String> defaultPoolFuture = CompletableFuture.supplyAsync(() -> {
            return "Ran on: " + Thread.currentThread().getName();
        });

        // Dedicated pool for I/O or service calls so commonPool() is not starved
        ExecutorService ioPool = Executors.newFixedThreadPool(10);
        try {
            CompletableFuture<String> customPoolFuture = CompletableFuture.supplyAsync(() -> {
                return "Ran on: " + Thread.currentThread().getName();
            }, ioPool);

            System.out.println(defaultPoolFuture.join());
            System.out.println(customPoolFuture.join());
        } finally {
            ioPool.shutdown();
        }
    }
}
```
**Question 11:** A shared static SimpleDateFormat returns incorrect dates under load. Why?
**Answer:** `java.text.SimpleDateFormat` is **not thread-safe**.
- **Why concurrent calls corrupt dates:** Unlike immutable date/time classes, `SimpleDateFormat` keeps mutable internal state—including an internal `Calendar` object and intermediate formatting/parsing fields—that gets modified during `format()` and `parse()`. When multiple threads share a `static` `SimpleDateFormat` instance under load, one thread overwrites the internal state while another thread is still formatting or parsing a date.
- **What happens in production:** Wrong dates, wrong years/months/days, garbled strings, `NumberFormatException`, or `ArrayIndexOutOfBoundsException`—often intermittently and only under concurrency.
- **How to fix it:** Replace `SimpleDateFormat` with **`java.time.format.DateTimeFormatter`** (introduced in Java 8), which is **immutable and thread-safe**, paired with `java.time` types such as `LocalDate`, `LocalDateTime`, `ZonedDateTime`, or `Instant`.

Java

```
// Thread-safe, immutable formatter and date/time types from java.time
import java.time.LocalDate;
import java.time.ZoneOffset;
import java.time.format.DateTimeFormatter;

public class SafeDateFormattingDemo {

    // DateTimeFormatter is immutable and safe to share across threads as a static constant
    private static final DateTimeFormatter ISO_DATE = DateTimeFormatter.ISO_LOCAL_DATE;

    public static void main(String[] args) {
        // Always pass an explicit ZoneId / ZoneOffset when converting instants to local dates
        LocalDate utcToday = LocalDate.now(ZoneOffset.UTC);
        String formatted = utcToday.format(ISO_DATE);
        LocalDate parsed = LocalDate.parse(formatted, ISO_DATE);

        System.out.println("Formatted: " + formatted + ", Parsed: " + parsed);
    }
}
```

**Question 12:** After switching to Stream.toList(), a subsequent list.add() throws an exception. Why?
**Answer:** `Stream.toList()` (introduced in Java 16) returns an **unmodifiable `List`**, whereas `.collect(Collectors.toList())` in standard JDK implementations returns a mutable `ArrayList` (though `Collectors.toList()` does not strictly guarantee mutability in its specification).
- **Why `list.add()` fails:** Because the list returned by `Stream.toList()` is unmodifiable, calling mutating operations such as `add()`, `remove()`, `set()`, or `sort()` throws **`UnsupportedOperationException`**.
- **Additional detail:** Unlike `List.of()`, `Stream.toList()` permits `null` elements if the stream yields `null`, while still returning an unmodifiable list implementation.
- **How to fix it:** When you need to modify the list afterward, wrap it in `new ArrayList<>(...)` or use `.collect(Collectors.toCollection(ArrayList::new))`.

Java

```
// Stream and collection classes for creating mutable vs. unmodifiable lists
import java.util.ArrayList;
import java.util.List;
import java.util.stream.Collectors;
import java.util.stream.Stream;

public class StreamToListDemo {

    public static void main(String[] args) {
        // Stream.toList() returns an unmodifiable list (Java 16+)
        List<String> unmodifiable = Stream.of("A", "B").toList();

        try {
            // Throws UnsupportedOperationException because the list cannot be structurally modified
            unmodifiable.add("C");
        } catch (UnsupportedOperationException ex) {
            System.out.println("Caught expected exception on Stream.toList(): " + ex);
        }

        // Fix: copy into a mutable ArrayList when add/remove/sort is required
        List<String> mutable = new ArrayList<>(Stream.of("A", "B").toList());
        mutable.add("C");
        System.out.println("Mutable list after add: " + mutable);

        // Alternative: collect directly into an ArrayList
        List<String> collectedMutable = Stream.of("A", "B")
                .collect(Collectors.toCollection(ArrayList::new));
        collectedMutable.add("D");
        System.out.println("Collected mutable list: " + collectedMutable);
    }
}
```

**Question 13:** Two Long IDs are equal via == in tests but not in production. Why?
**Answer:** On reference types such as boxed **`Long`**, the `==` operator compares **object references** (whether both variables point to the exact same object instance on the heap), not numeric value equality.
- **Why it passes in tests and fails in production:**
    - Java's `Long` class caches `Long` instances for values from **`-128` to `127`** (`LongCache`).
    - Unit tests often use small IDs (`1L`, `2L`, `10L`) inside `[-128, 127]`. When autoboxed (`Long.valueOf(...)`), these values return the **same cached `Long` instance**, making `a == b` accidentally evaluate to `true`.
    - In production, database primary keys or distributed IDs are usually greater than `127` (for example `100042L`). Autoboxing or deserialization outside `[-128, 127]` creates distinct `Long` objects, so `a == b` evaluates to `false` even when both hold the same number.
- **How to fix it:** Compare boxed `Long` values using **`Objects.equals(a, b)`** (null-safe) or **`a.equals(b)`** (when `a` is guaranteed non-null), or use primitive **`long`** when nullability is not needed.

Java
```
// Utility class for null-safe equality comparison of boxed objects
import java.util.Objects;

public class LongEqualityDemo {

    public static void main(String[] args) {
        // Inside [-128, 127]: Long.valueOf(100L) returns the same cached instance
        Long testId1 = 100L;
        Long testId2 = 100L;
        System.out.println("Cached range == : " + (testId1 == testId2)); // true by cache coincidence

        // Outside [-128, 127]: distinct Long instances are created
        Long prodId1 = Long.valueOf(100042L);
        Long prodId2 = Long.valueOf(100042L);
        System.out.println("Outside cache == : " + (prodId1 == prodId2)); // false!

        // Safe value equality check that works for any Long value and handles nulls safely
        System.out.println("Objects.equals   : " + Objects.equals(prodId1, prodId2)); // true!
    }
}
```

**Question 14:** After a Spring Boot upgrade, startup fails on a circular dependency that previously worked. What changed?
**Answer:** Starting in **Spring Boot 2.6** (and continuing into Spring Boot 3.x+), circular dependencies between Spring beans are **disabled by default** (`spring.main.allow-circular-references=false`).
- **Why Spring changed this:** In older Spring Boot versions, circular references (for example `ServiceA` injecting `ServiceB` and `ServiceB` injecting `ServiceA` via field or setter injection) were often allowed by handing out early/proxied bean references during container startup. That frequently masked tight coupling, caused subtle proxy/initialization bugs, and made startup order fragile.
- **How to fix it properly:**
    1. **Refactor to break the cycle:** Move shared logic into a third bean/component that one or both services depend on without forming a cycle.
    2. **Defer resolution if refactoring takes time:** Inject `ObjectProvider<BeanB>` or annotate one injection point with `@Lazy` so the dependency is resolved lazily rather than eagerly during bean creation.
    3. **Temporary migration flag:** Setting `spring.main.allow-circular-references=true` restores the legacy behavior during an upgrade, but should be treated only as a temporary stopgap while refactoring.

Java
```
// Spring annotations for lazy injection and deferred bean provider lookup
import org.springframework.beans.factory.ObjectProvider;
import org.springframework.context.annotation.Lazy;
import org.springframework.stereotype.Service;

@Service
class OrderService {

    private final ObjectProvider<BillingService> billingServiceProvider;

    // ObjectProvider defers lookup until billingServiceProvider.getObject() is called
    OrderService(ObjectProvider<BillingService> billingServiceProvider) {
        this.billingServiceProvider = billingServiceProvider;
    }

    public void createOrder() {
        billingServiceProvider.getObject().prepareInvoice();
    }
}

@Service
class BillingService {

    private final OrderService orderService;

    // @Lazy breaks the eager constructor/initialization cycle during startup
    BillingService(@Lazy OrderService orderService) {
        this.orderService = orderService;
    }

    public void prepareInvoice() {
        // Uses orderService when invoked at runtime
    }
}
```

**Question 15:** An @Value field is null inside the constructor. Why?
**Answer:** In Spring's bean creation lifecycle, **the constructor executes first to instantiate the object, and field injection happens afterward**.
- **Why the field is `null` in the constructor:**
    1. Spring first invokes `new PaymentGatewayClient(...)` to create the class instance. At that moment, field-level `@Value("${payment.gateway.url}")` has not been injected yet, so the field still holds its default value (`null` for reference types, `0` or `false` for primitives).
    2. Next, Spring populates field-level `@Value` and `@Autowired` annotations.
    3. Afterward, Spring invokes `@PostConstruct` lifecycle callbacks (where field-injected values are already set).
- **How to fix it:** Inject `@Value` into a **constructor parameter** so the property value is passed directly when the bean is constructed—or use a constructor-injected `@ConfigurationProperties` class for grouped configuration properties.

Java

```
// Spring annotations for property injection and component registration
import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Component;

@Component
public class PaymentGatewayClient {

    private final String gatewayUrl;

    // Injecting @Value via constructor parameter guarantees gatewayUrl is populated at construction time
    public PaymentGatewayClient(@Value("${payment.gateway.url}") String gatewayUrl) {
        this.gatewayUrl = gatewayUrl;
        // Safe to use gatewayUrl right here inside the constructor
        System.out.println("Initialized gateway client for: " + this.gatewayUrl);
    }
}
```
**Question 16:** `list.remove()` inside a for-each loop throws `ConcurrentModificationException` on a single thread. How?
**Answer:** Despite the name, `ConcurrentModificationException` in Java's collection iterators indicates **unexpected structural modification during iteration**, not necessarily multiple threads modifying a collection concurrently.
- **What happens internally:**
    - A Java enhanced for-loop (`for (String item : list)`) compiles down to using an **`Iterator`**.
    - A mutable list (such as `ArrayList`) tracks structural modifications (like `add` or `remove`) using an internal counter called `modCount`. When an `Iterator` is created, it snapshots that count into `expectedModCount`.
    - Calling `list.remove(...)` directly modifies the list and increments `modCount`, **without** updating `expectedModCount` on the active iterator.
    - On the next call to `iterator.next()` (or `iterator.hasNext()`), the iterator checks `modCount == expectedModCount`. Because they no longer match, it throws `ConcurrentModificationException` immediately (fail-fast behavior).
- **How to remove elements safely:**
    - Use **`Iterator.remove()`** when iterating via an explicit `Iterator`—it removes the current element and keeps `expectedModCount` in sync with `modCount`.
    - Or use **`list.removeIf(...)`** (Java 8+), which removes matching elements cleanly in a single pass.

Java

```
// Collection and iterator utilities for safe element removal during traversal
import java.util.ArrayList;
import java.util.Iterator;
import java.util.List;

public class SafeListRemovalDemo {

    public static void main(String[] args) {
        List<String> items = new ArrayList<>(List.of("KEEP", "REMOVE_ME", "OK"));

        // Unsafe: calling items.remove(...) directly inside for-each triggers ConcurrentModificationException
        try {
            for (String item : items) {
                if ("REMOVE_ME".equals(item)) {
                    items.remove(item);
                }
            }
        } catch (ConcurrentModificationException ex) {
            System.out.println("Caught expected exception: " + ex);
        }

        // Safe Option 1: use Iterator.remove()
        Iterator<String> iterator = items.iterator();
        while (iterator.hasNext()) {
            if ("REMOVE_ME".equals(iterator.next())) {
                iterator.remove();
            }
        }

        // Safe Option 2: use removeIf()
        items.removeIf("OK"::equals);
        System.out.println("Remaining items: " + items);
    }
}
```

**Question 17:** In try-with-resources, both the body and `close()` throw. Which exception propagates?
**Answer:** The exception thrown in the **`try` block body** propagates out of the statement.
- **What happens to `close()`'s exception:** When an exception is thrown inside the `try` block, Java closes the `AutoCloseable` resource(s) declared in the `try (...)` header in reverse order before exiting. If `close()` also throws an exception, Java **attaches it as a suppressed exception** to the primary exception thrown by the `try` body instead of letting it overwrite/hide the original failure.
- **How to inspect suppressed exceptions:** You can read any suppressed exceptions from the propagated exception via `primaryException.getSuppressed()`.
- **Edge case:** If the `try` body finishes **without** throwing an exception and `close()` throws one, then `close()`'s exception is the primary exception and propagates normally.
Java

```
// Exception handling and suppressed-exception inspection in try-with-resources
public class TryWithResourcesExceptionDemo {

    static class FlakyResource implements AutoCloseable {
        @Override
        public void close() throws Exception {
            // Throws during cleanup even after the try body already failed
            throw new IllegalStateException("Failure while closing resource");
        }
    }

    public static void main(String[] args) {
        try {
            runWithBothThrowing();
        } catch (Exception primaryEx) {
            // Primary exception from the 'try' body propagates here
            System.out.println("Propagated exception: " + primaryEx.getMessage());

            // Exception from close() is attached as a suppressed exception
            for (Throwable suppressed : primaryEx.getSuppressed()) {
                System.out.println("Suppressed exception: " + suppressed.getMessage());
            }
        }
    }

    private static void runWithBothThrowing() throws Exception {
        try (FlakyResource resource = new FlakyResource()) {
            // Primary failure inside the try block
            throw new RuntimeException("Primary failure in try body");
        }
    }
}
```

**Question 18:** `saveAll()` on 10,000 entities issues 10,000 individual `INSERT` statements. Why?
**Answer:** In Spring Data JPA / Hibernate, calling `repository.saveAll(entities)` persists each entity in the persistence context, but **JDBC batching** only groups multiple `INSERT` statements into fewer database round-trips when both Hibernate configuration and the primary key strategy allow it.
- **Why 10,000 separate `INSERT`s happen:**
    1. **No JDBC batch size configured:** Without `spring.jpa.properties.hibernate.jdbc.batch_size` set (for example `50`), Hibernate does not batch SQL statements effectively.
    2. **`GenerationType.IDENTITY` disables `INSERT` batching:** When an entity uses `GenerationType.IDENTITY` (such as `BIGSERIAL` / `IDENTITY` columns), Hibernate must execute each `INSERT` immediately to fetch the database-generated primary key so it can assign the ID to the entity—disabling JDBC `INSERT` batching.
    3. **Unordered inserts:** Without `spring.jpa.properties.hibernate.order_inserts=true`, inserts across different entity types can interleave and prevent batching.
- **How to fix it:**
    - Use **`GenerationType.SEQUENCE`** with a matching `allocationSize` (for example `allocationSize = 50`) instead of `GenerationType.IDENTITY` so Hibernate can allocate ID blocks in advance and batch `INSERT`s.
    - Enable Hibernate batching properties (`hibernate.jdbc.batch_size`, `hibernate.order_inserts=true`).
    - Process large imports (such as 10,000 rows) in chunks and call `entityManager.flush()` and `entityManager.clear()` periodically so the persistence context does not accumulate 10,000 managed entities in memory at once.

Java

```
// JPA annotations for sequence-based ID generation that supports JDBC batch inserts
import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.SequenceGenerator;

@Entity
class AuditLogEntry {

    @Id
    @GeneratedValue(strategy = GenerationType.SEQUENCE, generator = "audit_log_seq")
    // allocationSize matches hibernate.jdbc.batch_size so Hibernate batches INSERTs cleanly
    @SequenceGenerator(name = "audit_log_seq", sequenceName = "audit_log_seq", allocationSize = 50)
    private Long id;

    private String eventType;
}
```

Properties

```
# Example Spring Boot / Hibernate batch insert settings
spring.jpa.properties.hibernate.jdbc.batch_size=50
spring.jpa.properties.hibernate.order_inserts=true
spring.jpa.properties.hibernate.batch_versioned_data=true
```

**Question 19:** Disabling `open-in-view` triggers `LazyInitializationException`. Why, and what is the fix?
**Answer:** **Open Session in View (OSIV)** (`spring.jpa.open-in-view`, enabled by default in Spring Boot) keeps the Hibernate `Session` (and potentially the underlying database connection) open across the **entire HTTP request**, beyond the `@Transactional` service method boundary.
- **Why setting `spring.jpa.open-in-view=false` causes `LazyInitializationException`:**
    - Once the `@Transactional` service method returns, the transaction ends and the Hibernate `Session` is closed.
    - If controller code, a mapper, or Jackson JSON serialization later accesses an uninitialized `FetchType.LAZY` association (for example `order.getLineItems()`), Hibernate cannot lazily load it on the closed session and throws **`LazyInitializationException`**.
- **Why disabling OSIV is still recommended in production:** Keeping a session/connection open during JSON serialization or slow response rendering can tie up database connections under load and mask N+1 query issues in presentation/serialization code.
- **How to fix it:** Fetch or map everything needed **inside the active `@Transactional` service transaction** before returning to the controller:
    - Use **`JOIN FETCH`** or **`@EntityGraph`** in your repository query when loading entities needed for the response, or
    - Project/map directly into **DTOs** inside the transactional service layer.

Java 

```
// Spring Data JPA query example using JOIN FETCH to initialize an association within the transaction
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;
import java.util.List;
import java.util.Optional;

record OrderItemView(Long id, String sku, int quantity) {}
record OrderEntity(Long id, List<OrderItemView> items) {}

interface OrderRepository extends JpaRepository<OrderEntity, Long> {

    // Fetches the order and its items in a single query while the transaction is active
    @Query("SELECT o FROM OrderEntity o JOIN FETCH o.items WHERE o.id = :id")
    Optional<OrderEntity> findByIdWithItems(@Param("id") Long id);
}
```

**Question 20:** One Redis Cluster node runs at 100% CPU while the others stay idle. What is happening?
**Answer:** Redis Cluster partitions the key space across **16,384 hash slots** distributed among primary nodes. Even when hash slots are balanced evenly across nodes, one node hitting 100% CPU while others remain idle usually points to a **hot key**, a **hot shard**, or **expensive commands** executing on keys mapped to that node.
- **Common causes:**
    1. **Hot key:** A single high-traffic key (such as a popular configuration key, feature flag, or flash-sale/trending item key) hashes to a slot owned by that node and absorbs a huge share of reads or writes. Because all requests for that key map to the same slot, only that one node handles them.
    2. **Heavy `O(N)` commands or large collections/Lua scripts:** Running `KEYS *`, `SMEMBERS`, `HGETALL`, `LRANGE 0 -1` on large keys, or heavy Lua scripts against keys owned by that shard can spike CPU on that node.
- **How to diagnose and fix:**
    - Inspect hot keys using **`redis-cli --hotkeys`** (requires an LFU eviction policy such as `volatile-lfu` or `allkeys-lfu`) and check slow commands using **`SLOWLOG GET 20`**.
    - Add a **short-TTL local in-memory cache** (such as Caffeine) in the application layer in front of hot read keys to absorb repeated hits without hitting Redis every time.
    - If a single key is a bottleneck, consider **key salting/sharding** across multiple keys (for example `hot:item:0` through `hot:item:7`) and replace `O(N)` collection dumps with targeted lookups or cursor-based `SCAN`.