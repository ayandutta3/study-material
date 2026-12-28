## 1. Core Java & Concurrency

### Q1. Abstract class vs. interface (post-Java 8, from a design perspective)
**A1.**
Think of an **interface** as a **skill or job contract** ("What can you do?"), and an **abstract class** as a **base blueprint with shared setup** ("What kind of thing are you, and what common work do you already have built in?").
Even though Java 8 allowed interfaces to have `default` and `static` methods (and Java 9+ allowed `private` helper methods inside interfaces), they still solve different design problems:
- **Why use an Interface?**
    - Suppose a `Dog`, a `Robot`, and a `BankAccount` are completely different things, yet all three can implement `Printable` or `Serializable`.
    - A class can implement **many interfaces** (`class SmartDevice implements WiFiEnabled, BluetoothEnabled`).
    - Interfaces are meant to describe **capabilities/roles**, not hold mutable object state (variables in an interface are `public static final` constants).
- **Why use an Abstract Class?**
    - Suppose `SavingsAccount` and `CurrentAccount` are both bank accounts. Both need an `accountNumber`, a `balance`, a constructor to set them up, and a common rule for withdrawing money, while each calculates interest differently.
    - A class can extend **only one** abstract class, because it represents its core identity/parent type.
    - It is great for the **Template Method** pattern: a `final` method defines the fixed step-by-step flow, and subclasses fill in the specific steps.

Java

```
// Interface: a capability that different classes can adopt
public interface Notifiable {
    void send(String message);
    // Default helper method built on top of send()
    default void sendUrgent(String message) {
        send("[URGENT] " + message);
    }
}
// Abstract class: shared fields, constructor, and a fixed workflow with customizable steps
public abstract class ReportGenerator {
    private final String reportTitle;
    protected ReportGenerator(String reportTitle) {
        this.reportTitle = reportTitle;
    }
    // 'final' prevents subclasses from changing the overall steps
    public final void generate() {
        System.out.println("Starting: " + reportTitle);
        fetchData();
        formatOutput();
    }
    protected abstract void fetchData();
    protected abstract void formatOutput();
}
```

### Q2. How does `HashMap` work internally?
**A2.**
Think of a `HashMap<K, V>` like a **row of numbered numbered lockers (called buckets)** in a room. When you store a `(key, value)` pair, `HashMap` decides which locker to put it in using the key's `hashCode()`.
Here is what happens step by step:
1. **Hashing and spreading (`hash(key)`):** Java asks the key for its `hashCode()` (if the key is `null`, `HashMap` uses `0` and puts it in bucket `0`). Then `HashMap` mixes the upper bits of the hash into the lower bits (`h ^ (h >>> 16)`) so keys are spread evenly across lockers instead of clumping together.
2. **Picking the locker (`(capacity - 1) & hash`):** `HashMap` keeps its bucket array size (`table.length`, default `16`) as a power of two. Bitwise AND with `capacity - 1` quickly picks a locker index from `0` to `capacity - 1`.
3. **Handling collisions (when two keys land in the same locker):**
    - Different keys can end up in the same locker. At first, items in that locker are kept in a **linked list** (`Node`), and `HashMap` checks keys one by one using `equals()`.
    - If a single locker gets crowded—reaching **`8` items** (`TREEIFY_THRESHOLD`) while the whole map has at least **`64` lockers** (`MIN_TREEIFY_CAPACITY`)—Java upgrades that locker's linked list into a **Red-Black Tree** (`TreeNode`). That makes searching that crowded locker take `O(log n)` steps instead of `O(n)`. If items are removed and drop to `6` or fewer, it turns back into a linked list.
4. **Resizing (`resize()`):** By default, `HashMap` has a load factor of `0.75`. With `16` lockers, once `16 * 0.75 = 12` entries are stored, `HashMap` doubles the number of lockers (`16 -> 32 -> 64...`) and re-places entries so lookups stay fast (`O(1)` average).
- **Golden rule for keys:** Always override both `equals()` and `hashCode()` together, and do **not** change fields used in `hashCode()` after putting a key into a `HashMap`—otherwise you won't be able to find the locker again.
### Q3. Fail-fast vs. fail-safe iterators and `ConcurrentModificationException`
**A3.**
An **iterator** is like a bookmark/pointer walking through a collection one item at a time.
- **Fail-fast iterators** (used by `ArrayList`, `HashMap`, `HashSet`):
    - The list keeps a change counter called `modCount` (every `add`, `remove`, or `clear` increases `modCount`). When you start looping, the iterator saves `expectedModCount = modCount`.  
    - Before moving to the next item, the iterator checks if `modCount` still equals `expectedModCount`. If someone changed the list behind its back (and didn't use `iterator.remove()`), it immediately throws **`ConcurrentModificationException`** so you don't read corrupted or skipped elements.
    - **Important catch:** "Concurrent" in the name does **not** mean only multi-threading causes it! Doing `list.remove(...)` inside a normal single-threaded `for-each` loop also throws `ConcurrentModificationException`. Also, fail-fast is a warning check, not a thread-safety lock.
- **Fail-safe / weakly consistent iterators** (used by `CopyOnWriteArrayList` and `ConcurrentHashMap`):
    - They do **not** throw `ConcurrentModificationException` when the collection changes while iterating.
    - `CopyOnWriteArrayList` makes a fresh copy of the internal array whenever an item is added or removed, while an existing iterator walks over the snapshot array it started with. That is great for mostly-read, small lists, but copying the whole array on every write is expensive for heavy writes.
    - `ConcurrentHashMap` uses weakly consistent iterators that safely walk buckets without throwing `ConcurrentModificationException`, reflecting elements present at or before iteration (and possibly some concurrent updates).

### Q4. `Optional` and Generics: `extends` vs. `super`
**A4.**
- **`Optional<T>`:** Instead of returning `null` (which often causes `NullPointerException` when callers forget to check), `Optional<T>` acts as a box that either holds a value or is empty. Methods like `.map()`, `.orElse("default")`, and `.orElseThrow()` make missing values explicit. Keep `Optional` for **return types**—avoid using it for class fields, method parameters, or lists.
- **Generics wildcards (`? extends T` vs. `? super T`):**
    - In Java, `List<Integer>` is **not** a subtype of `List<Number>` (generics are invariant) because if you could treat `List<Integer>` as `List<Number>`, someone could add a `Double` (`3.14`) into a list meant only for `Integer`s!
    - Wildcards solve this safely using the **PECS** rule (**P**roducer **E**xtends, **C**onsumer **S**uper):
        - **`? extends T` (Producer — safe to READ as `T`):** The list produces `T` (or a subtype of `T`). You can read items as `Number`, so `List<? extends Number>` accepts `List<Integer>` or `List<Double>`. You **cannot** add new items (except `null`) because the compiler doesn't know whether the actual list is `List<Integer>` or `List<Double>`.
        - **`? super T` (Consumer — safe to ADD/WRITE `T`):** The list consumes `T`. For example, `List<? super Integer>` can be a `List<Integer>`, `List<Number>`, or `List<Object>`. You can safely `.add(10)` because any of those lists can hold an `Integer`. When reading back, you only know the item is at least an `Object`.

Java

```
import java.util.List;
public class PecsBeginnerDemo {
    // Producer: only reads Number values, so List<Integer> or List<Double> works
    public static double sum(List<? extends Number> list) {
        double total = 0;
        for (Number n : list) {
            total += n.doubleValue();
        }
        return total;
    }
    // Consumer: writes Integer values, so List<Integer>, List<Number>, or List<Object> works
    public static void fillWithOnes(List<? super Integer> list) {
        list.add(1);
        list.add(1);
    }
}
```

### Q5. Synchronization, locking, `wait()`, `notify()`, and `notifyAll()`
**A5.**
- **Synchronization & locks:** Every Java object has a built-in lock (called a **monitor**). When a thread enters a `synchronized (obj)` block or `synchronized` method, it acquires `obj`'s lock so other threads trying to enter `synchronized` code on that same `obj` must wait until the lock is released. The same thread can re-enter `synchronized` blocks on the same lock (**reentrant**).
- **`wait()`, `notify()`, and `notifyAll()`:** These are methods on `Object` used for threads to coordinate (for example, a consumer waiting when a queue is empty, and a producer waking it up after adding an item).
    - You **must** hold the object's lock (`synchronized (lock)`) before calling `wait()`, `notify()`, or `notifyAll()`; otherwise Java throws `IllegalMonitorStateException`.
    - Calling `wait()` puts the current thread to sleep **and releases the lock** so other threads can run and change the state. When woken up, the thread must re-acquire the lock before continuing.
    - **Always put `wait()` inside a `while` loop** (not an `if`), checking the condition again after waking up, because a thread can wake up early ("spurious wakeup") or another thread may grab the item first.
    - Use **`notifyAll()`** instead of `notify()` when multiple threads are waiting on different conditions on the same object, so the right thread isn't missed and left sleeping forever.

Java

```
import java.util.LinkedList;
import java.util.Queue;
public class SimpleQueue<T> {
    private final Queue<T> queue = new LinkedList<>();
    private final int maxSize;
    public SimpleQueue(int maxSize) {
        this.maxSize = maxSize;
    }
    public synchronized void produce(T item) throws InterruptedException {
        while (queue.size() == maxSize) {
            wait(); // wait until space opens up
        }
        queue.add(item);
        notifyAll(); // wake waiting threads
    }
    public synchronized T consume() throws InterruptedException {
        while (queue.isEmpty()) {
            wait(); // wait until an item arrives
        }
        T item = queue.poll();
        notifyAll(); // wake waiting threads
        return item;
    }
}
```

### Q6. `ReentrantLock` vs. `ReentrantReadWriteLock`
**A6.**
- **`ReentrantLock`:** A more flexible explicit lock from `java.util.concurrent.locks` (instead of the `synchronized` keyword).
    
    - Why use it? You can try to get the lock with a **timeout** (`lock.tryLock(2, TimeUnit.SECONDS)`) so threads don't wait forever, allow **interrupting** a waiting thread (`lockInterruptibly()`), request **fairness** (longest-waiting thread gets the lock next), or create separate `Condition` queues.
        
    - Always call `lock.unlock()` inside a `finally` block so the lock is never left held if an exception happens.
        
- **`ReentrantReadWriteLock`:** Splits locking into two locks:
    
    - **Read lock:** Many threads can hold the read lock **at the same time** as long as no thread is writing (reading doesn't change data).
        
    - **Write lock:** Exclusive—only **one** thread can hold the write lock, and no readers or other writers can run at the same time.
        
    - It helps when reads are very common and take noticeable time compared to writes, though if writes are frequent or locking overhead outweighs the benefit, a simpler lock is often better. Also, a thread holding a read lock cannot directly upgrade to a write lock without releasing the read lock first.
        

### Q7. `Future` vs. `CompletableFuture`

**A7.**

  

- **`Future<V>`:** Represents a background task that will finish later. Its biggest limitation is that getting the result with `future.get()` **blocks** the current thread until the task finishes, and you cannot easily chain steps ("when step 1 finishes, run step 2, then combine with step 3, or handle errors cleanly").
    
- **`CompletableFuture<T>`:** Lets you build **asynchronous pipelines** using callbacks and chaining methods like:
    
    - `thenApply(...)` — transform the result when ready.
        
    - `thenCompose(...)` — chain another `CompletableFuture` step.
        
    - `thenCombine(...)` — combine results from two `CompletableFuture`s.
        
    - `exceptionally(...)` / `handle(...)` — catch and recover from errors in the pipeline.
        
    - Always pass your own `Executor` (like a `ThreadPoolExecutor`) for blocking tasks (such as HTTP or database calls) so you don't block the shared `ForkJoinPool.commonPool()`.
        

## 2. Spring Boot & Hibernate

### Q8. `@RestController` vs. `@Service` vs. `@Repository` vs. `@Component`

**A8.**

All four annotations tell Spring: _"Create and manage an object of this class for me in the Spring container (as a bean)."_ `@RestController`, `@Service`, and `@Repository` are specialized versions built on top of `@Component`:

  

- **`@Component`:** The general label for any Spring-managed helper, utility, or background component that doesn't specifically belong to the web, business, or database layer.
    
- **`@RestController`:** Combines `@Controller` and `@ResponseBody`. It handles incoming HTTP requests (like `@GetMapping`, `@PostMapping`) and sends data (usually JSON) directly back in the HTTP response body.
    
- **`@Service`:** Marks classes that hold **business logic** (like calculating discounts, placing orders, or checking payment rules). It makes code intent clear and makes AOP/transaction targeting clean.
    
- **`@Repository`:** Marks classes that talk to the **database** (like DAOs or Spring Data repositories). A key bonus in Spring is **exception translation**: it turns low-level database/JDBC/JPA errors into Spring's standard `DataAccessException` types.
    

### Q9. `@Component` vs. `@Configuration` vs. `@Bean`

**A9.**

  

- **`@Configuration` vs. `@Component`:** Both register a class as a Spring bean, but `@Configuration` is meant for **bean setup/wiring classes**. By default (`proxyBeanMethods = true`), Spring creates a CGLIB proxy around a `@Configuration` class so that if one `@Bean` method calls another `@Bean` method inside the same class, Spring intercepts it and returns the **same shared Spring bean** instead of accidentally creating a second copy.
    
- **`@Bean`:** Put on a **method** (inside a `@Configuration` or `@Component` class) when you want to write custom Java code to construct and configure an object—especially for **third-party classes** (like `ObjectMapper`, `RestClient`, or a custom `DataSource`) where you cannot add `@Component` directly to the source code.
    

Java

```
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
@Configuration
public class AppBeansConfig {
    @Bean
    public String appName() {
        return "OrderService";
    }
    @Bean
    public AuditLogger auditLogger() {
        // Calls appName(), which returns the Spring-managed singleton bean
        return new AuditLogger(appName());
    }
    public record AuditLogger(String serviceName) {}
}
```

### Q10. Implementing global exception handling

**A10.**

Instead of writing `try-catch` blocks in every controller method, you can write **one central error handler** using **`@RestControllerAdvice`** and **`@ExceptionHandler`** methods. Whenever an exception is thrown in a controller (or bubbles up from a service), Spring routes it to the matching `@ExceptionHandler` so every API error returns a clean, predictable status code and JSON body.

  

Java

```
import org.springframework.http.HttpStatus;
import org.springframework.http.ProblemDetail;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;
@RestControllerAdvice
public class ApiExceptionHandler {
    @ExceptionHandler(IllegalArgumentException.class)
    public ProblemDetail handleBadInput(IllegalArgumentException ex) {
        ProblemDetail detail = ProblemDetail.forStatusAndDetail(HttpStatus.BAD_REQUEST, ex.getMessage());
        detail.setTitle("Invalid Request");
        return detail;
    }
    @ExceptionHandler(Exception.class)
    public ProblemDetail handleEverythingElse(Exception ex) {
        ProblemDetail detail = ProblemDetail.forStatusAndDetail(HttpStatus.INTERNAL_SERVER_ERROR, "Something went wrong");
        detail.setTitle("Internal Server Error");
        return detail;
    }
}
```

### Q11. Filter vs. Interceptor

**A11.**

Both sit in the request path and let you run cross-cutting logic (like logging or auth checks), but at different layers:

  

- **Servlet `Filter` (`jakarta.servlet.Filter`):** Lives at the **web/Servlet container level**, running **before and after** Spring's `DispatcherServlet`. It sees raw HTTP requests/responses (`ServletRequest` / `ServletResponse`), making it great for CORS headers, request-ID generation, security filter chains, or wrapping request/response streams. It does not know about Spring controller methods.
    
- **Spring MVC `HandlerInterceptor`:** Lives **inside Spring MVC**, running around controller execution (`preHandle` before the controller runs, `postHandle` after the controller runs, and `afterCompletion` after the request finishes). It knows which Spring handler/controller method was matched.
    

### Q12. Hibernate second-level cache

**A12.**

  

- **First-level cache (`EntityManager` / `Session`):** Always on by default. It stores entities loaded within a **single transaction/session** so if you ask for the same entity by ID twice in the same transaction, Hibernate doesn't hit the database a second time.
    
- **Second-level cache (L2C):** Optional and lives at the **`SessionFactory` / `EntityManagerFactory` level** across **multiple sessions/transactions** (using cache libraries like Ehcache, Hazelcast, or Infinispan).
    
    - If Transaction 1 loads User `5`, and later Transaction 2 asks for User `5`, the second-level cache can serve it from memory without querying the database.
        
    - Be careful: if data changes often, if multiple app instances don't keep caches in sync, or if stale reads are unacceptable, caching can return outdated data.
        

### Q13. Understanding and resolving the N+1 query problem

**A13.**

Suppose you fetch **`10` orders** (`1` SQL query: `SELECT * FROM orders`), and each `Order` has a lazy list of `items` (`@OneToMany(fetch = FetchType.LAZY)`). As your code loops through all `10` orders and calls `order.getItems()`, Hibernate runs **`10` separate queries** (`SELECT * FROM order_items WHERE order_id = ?`)—`1` initial query + `10` extra queries = **`11` queries** (`1 + N`). In production with hundreds or thousands of rows, that creates massive database round-trip lag.

  

- **How to fix it:**
    
    1. **`JOIN FETCH` or `@EntityGraph`:** Fetch the parent and child data together in one query when you know you will need the child items (be careful with pagination and duplicate parent rows when joining collections).
        
    2. **DTO projection:** Query only the specific columns you need into a DTO instead of loading full entity graphs.
        
    3. **Batch fetching (`@BatchSize` or `hibernate.default_batch_fetch_size`):** Hibernate loads lazy collections/entities in batches of IDs (for example 20 IDs at a time) instead of one query per row.
        

## 3. Microservices & Resilience

### Q14. Saga pattern: orchestration vs. choreography

**A14.**

In microservices, each service usually has its own database, so you cannot easily use one classic database transaction across multiple services. A **Saga** splits a multi-step business process (like placing an order: Reserve Inventory -> Charge Payment -> Ship Order) into **local transactions**, where each step has a **compensating action** (undo step, like Refund Payment or Release Inventory) if a later step fails.

  

- **Choreography (event-driven, decentralized):** Services react to **events** published to a message broker. Example: Order Service publishes `OrderCreated` -> Inventory Service reserves stock and publishes `StockReserved` -> Payment Service charges card; if payment fails, it publishes `PaymentFailed` so Inventory releases stock. Great loose coupling, but tracing the full flow across many events can get tricky.
    
- **Orchestration (central coordinator):** A central **Orchestrator** service tells each service what step to do next and calls compensating steps if something fails. Easier to follow and manage complex flows, though the orchestrator itself must be reliable and scalable.
    

### Q15. Securing service-to-service communication

**A15.**

Even inside a private network or Kubernetes cluster, internal services should not blindly trust every caller:

  

- **mTLS (Mutual TLS):** Both the calling service and receiving service verify each other's certificates—encrypting traffic and proving identity on both sides.
    
- **Service tokens / workload identity:** Use short-lived tokens (such as OAuth 2.0 Client Credentials / JWTs) or workload identities (like SPIFFE/SPIRE) with clear scopes/audiences.
    
- **Authorization & network rules:** Check whether the caller is actually allowed to perform that action (least privilege), restrict traffic with firewall/network policies, and rotate keys/certificates regularly.
    

### Q16. Circuit Breaker, Retry, and Bulkhead patterns

**A16.**

  

- **Circuit Breaker:** Works like a home electrical breaker. If a downstream service keeps failing or timing out, the circuit opens and **fails fast immediately** instead of waiting on doomed requests and piling up load. After a pause, it lets a few test requests through (`HALF_OPEN`); if they succeed, it closes back to normal.
    
- **Retry:** Automatically tries a failed request again in case it was a brief glitch (like a momentary network hiccup or `503`). Always set a **maximum retry limit** and **timeout**, and only retry operations that are **idempotent** (safe to run more than once without charging twice or creating duplicate orders).
    
- **Bulkhead:** Named after watertight compartments on a ship. You give each downstream dependency its own separate thread pool, semaphore, or connection limit so if one slow service freezes up, it only fills its own compartment instead of starving the whole application.
    

### Q17. Exponential backoff and jitter

**A17.**

  

- **Exponential backoff:** Instead of retrying immediately every 10 milliseconds, you wait longer between retries—for example `100ms`, `200ms`, `400ms`, `800ms` (up to a maximum cap). That gives a struggling or restarting service breathing room to recover.
    
- **Jitter:** Adds a **random delay** to the backoff wait time. If 500 client threads all fail at the same second and all wait _exact_ `200ms`, all 500 will hit the server at the exact same moment again (**retry storm**). Random jitter spreads those retries out over time.
    

## 4. Apache Kafka

### Q18. Consumer groups, offsets, topics, and partitions

**A18.**

  

- **Topic:** A named category or stream of messages in Kafka (like `payment-events`).
    
- **Partition:** A topic is split into one or more **partitions**, which are ordered, append-only logs (like numbered notebooks). Kafka guarantees message order **within a single partition**, and partitions allow parallel reading/writing.
    
- **Offset:** Every message inside a partition gets a sequential number (`0, 1, 2, 3...`) called an **offset**. A consumer tracks its offset to remember which messages it has already processed.
    
- **Consumer group:** A team of consumer instances sharing the work of reading a topic. Each **partition** is handled by **only one consumer** inside a given consumer group at a time (so having more consumers in the same group than partitions leaves extra consumers idle). Different consumer groups can read the same topic independently with their own offsets.
    

### Q19. Dead Letter Queue (DLQ): when and why to use it

**A19.**

A **Dead Letter Queue (DLQ)** is simply another Kafka topic (such as `payment-events.dlq`) where you send messages that **cannot be processed** even after retries.

  

- **When and why:** Suppose one message has corrupted JSON, invalid data, or a bug that always crashes your consumer. If you keep retrying it forever or fail the batch, that bad message blocks progress on the partition. Sending it to a DLQ lets normal messages keep moving while saving the failed message (along with error details in headers) so engineers can inspect it, fix the issue, and replay it later.
    

### Q20. Producer acknowledgements (`acks`) and replication

**A20.**

Kafka copies (replicates) each partition across multiple brokers for fault tolerance. Brokers that are caught up with the partition leader form the **In-Sync Replicas (ISR)**.

The producer's `acks` setting controls how many brokers must confirm a write before the producer considers it successful:

  

- **`acks=0`:** Producer sends and does not wait for any broker confirmation. Fastest, but messages can be lost if a broker crashes or the network drops.
    
- **`acks=1`:** Leader broker writes to its local log and replies right away. Faster than `all`, but if the leader crashes right before followers copy the data, that message can be lost.
    
- **`acks=all` (`-1`):** Leader waits until **all** current **ISR** brokers confirm they saved the message. Combined with `min.insync.replicas` (for example replication factor `3` and `min.insync.replicas=2`), this gives strong durability against losing a broker.
    

## 5. SQL

### Q21. Indexing and composite indexes

**A21.**

  

- **Index:** A lookup structure (most commonly a **B-Tree**) on one or more columns—like an index at the back of a book. Instead of scanning every row in a huge table (`full table scan`), the database jumps straight to matching rows. The trade-off is extra disk space and slightly slower `INSERT`, `UPDATE`, and `DELETE` queries because the index must also be updated.
    
- **Composite index (`(col1, col2, col3)`):** An index on multiple columns. It follows the **leftmost prefix rule**: an index on `(country, status, created_at)` helps queries filtering by:
    
    - `country`
        
    - `country` and `status`
        
    - `country`, `status`, and `created_at`
        
    - However, a query that filters **only** on `status` or **only** on `created_at` generally cannot use that index from the start.
        

### Q22. Stored procedures vs. triggers

**A22.**

  

- **Stored procedure:** A saved block of SQL statements stored inside the database that your code **explicitly calls** when needed (for example `CALL calculate_monthly_bonus()`).
    
- **Trigger:** SQL code attached to a table that runs **automatically** whenever a specific event happens—such as `BEFORE INSERT`, `AFTER UPDATE`, or `AFTER DELETE`.
    
- **Practical note:** In modern backend systems, triggers are often kept minimal because automatic hidden actions in the database can make data changes surprising and harder to debug when troubleshooting application code.
    

### Q23. Query to find employees earning more than their managers

**A23.**

Here we join the `employees` table to itself: `e` represents the employee, and `m` represents that employee's manager (`e.manager_id = m.id`). Then we filter where `e.salary > m.salary`.

  

SQL

```
SELECT
    e.id         AS employee_id,
    e.name       AS employee_name,
    e.salary     AS employee_salary,
    m.id         AS manager_id,
    m.name       AS manager_name,
    m.salary     AS manager_salary
FROM employees e
INNER JOIN employees m
    ON e.manager_id = m.id
WHERE e.salary > m.salary;
```

## 6. Coding Problems

### Q24. Using Java Streams, sort integers in descending order, remove duplicates, and place odd numbers before even numbers

**A24.**

We first remove duplicates with `.distinct()` and sort descending with `.sorted(Comparator.reverseOrder())`. Then we take the odd numbers (`n % 2 != 0`, which also works for negative odd numbers) and concatenate the even numbers (`n % 2 == 0`) after them while keeping descending order in both groups.

  

Java

```
import java.util.Comparator;
import java.util.List;
import java.util.stream.Stream;
public class StreamSortOddEvenDemo {
    public static List<Integer> sortOddBeforeEvenDesc(List<Integer> numbers) {
        List<Integer> descUnique = numbers.stream()
                .distinct()
                .sorted(Comparator.reverseOrder())
                .toList();
        List<Integer> odds = descUnique.stream()
                .filter(n -> n % 2 != 0)
                .toList();
        List<Integer> evens = descUnique.stream()
                .filter(n -> n % 2 == 0)
                .toList();
        return Stream.concat(odds.stream(), evens.stream()).toList();
    }
    public static void main(String[] args) {
        List<Integer> input = List.of(5, 2, 8, 5, 1, 4, 9, 2);
        // Output: [9, 5, 1, 8, 4, 2]
        System.out.println(sortOddBeforeEvenDesc(input));
    }
}
```

### Q25. Validate balanced brackets (`()`, `[]`, `{}`): stack-based approach vs. without an explicit stack

**A25.**

- **Stack-based approach (`O(n)` time, `O(n)` space):**
    
    - Think of a stack as a pile of plates (Last-In, First-Out). Whenever you see an opening bracket (`(`, `[`, `{`), push its matching closing bracket (`)`, `]`, `}`) onto the stack.
        
    - Whenever you see a closing bracket, check that the stack isn't empty and pop the top item—it must match the closing bracket you just read, otherwise return `false`.
        
    - After scanning the whole string, return `true` only if the stack is empty (meaning every opening bracket was closed in the right order).
        
- **How to do it without an explicit stack:**
    
    - **String pair-removal loop:** Repeatedly replace `"()"`, `"[]"`, and `"{}"` with `""` until nothing changes; if the final string is empty, it's balanced. It uses no stack object, but creating new strings repeatedly takes **`O(n^2)`** worst-case time, so it's slow on big strings.
        
    - **Counter vs. recursion/array:** A single count variable only works for **one** bracket type (like only `(` and `)`). With three bracket types (`()`, `[]`, `{}`), you must track nesting order—either with an explicit stack (`ArrayDeque`, cleanest and `O(n)` time), recursion (which uses the call stack), or a manual index/array.
        

Java

```
import java.util.ArrayDeque;
import java.util.Deque;
public class BalancedBracketsDemo {
    public static boolean isBalanced(String str) {
        if (str == null) {
            return false;
        }
        Deque<Character> stack = new ArrayDeque<>();
        for (char c : str.toCharArray()) {
            if (c == '(') {
                stack.push(')');
            } else if (c == '[') {
                stack.push(']');
            } else if (c == '{') {
                stack.push('}');
            } else if (c == ')' || c == ']' || c == '}') {
                if (stack.isEmpty() || stack.pop() != c) {
                    return false;
                }
            }
        }
        return stack.isEmpty();
    }
    public static void main(String[] args) {
        System.out.println(isBalanced("{[()]}")); // true
        System.out.println(isBalanced("([)]"));   // false
    }
}
```