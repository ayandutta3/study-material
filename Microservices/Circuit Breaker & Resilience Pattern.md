**Tags:** `#Microservices` `#SpringBoot` `#Resilience4j` `#Architecture` `#InterviewPrep`

**Primary Goal:** Prevent cascading failures, protect caller resources, and keep distributed systems responsive when downstream services become slow or unavailable.

---

## 1. Why Resilience Patterns Are Needed

Microservices communicate over networks. A request handled by one service may depend on several other services.

Example:

```text
Client
  |
  v
Order Service
  |------> Inventory Service
  |------> Payment Service
  |------> Shipping Service
```

Suppose the Inventory Service becomes slow:

1. Order Service sends an HTTP request to Inventory Service.
2. The request waits until it succeeds or times out.
3. More incoming requests create more outstanding calls.
4. Request-processing threads and HTTP connections become occupied.
5. Order Service becomes slow or unavailable.
6. Other services depending on Order Service may also degrade.

This is called a **Cascading Failure**: a failure in one service spreads to other healthy services.

### Important distinction

A circuit breaker does not fix the failing downstream service. It protects the caller by stopping calls that are unlikely to succeed.

It should be combined with timeouts, retries, bulkheads, monitoring, and well-designed fallback mechanisms.

---

## 2. What Is a Circuit Breaker?

A **Circuit Breaker** is a resilience design pattern that monitors calls to a downstream service and temporarily blocks calls when failures exceed a configured threshold.

It works similarly to an electrical circuit breaker:

- **Closed:** Requests are allowed.
- **Open:** Requests are blocked.
- **Half-Open:** A limited number of trial requests are allowed to check whether the service has recovered.

### Benefits

- Prevents repeated calls to an unhealthy service.
- Reduces unnecessary network traffic.
- Helps prevent thread and connection exhaustion.
- Allows downstream services time to recover.
- Provides graceful degradation through fallback mechanisms.
- Helps prevent cascading failures.

### Circuit Breaker vs Timeout

| Timeout | Circuit Breaker |
|---|---|
| Limits how long one request waits | Controls whether requests are allowed based on recent outcomes |
| Applies to an individual operation | Uses a rolling window of call outcomes |
| Does not stop repeated calls by itself | Can reject calls while a dependency is unhealthy |
| Prevents indefinite waiting | Prevents repeated calls from amplifying an outage |

A circuit breaker should generally be paired with a timeout.

---

## 3. The Three States of a Circuit Breaker

### 3.1 Closed — Normal Operations

- Requests are allowed to reach the downstream service.
- The circuit breaker monitors the success and failure of calls.
- It maintains a sliding window of recent call outcomes.
- Once the minimum number of calls is reached, it calculates the failure rate.
- If the configured failure threshold is reached or exceeded, it transitions to Open.

**Example:**

- Sliding window size: 10 calls
- Failure threshold: 50%
- Failed calls: 6
- Successful calls: 4

Failure rate:

`(6 / 10) × 100 = 60%`

Since 60% exceeds the configured 50% threshold, the circuit breaker opens, assuming the minimum-call requirement has also been met.

**Important:** Resilience4j uses `minimum-number-of-calls` before evaluating failure rates. Setting only the sliding-window size does not mean the breaker evaluates after every call.

### 3.2 Open — Failing Fast

- All calls are rejected immediately.
- Requests are not sent to the downstream service.
- Resilience4j throws `CallNotPermittedException`.
- The configured fallback method can handle the rejection.
- The circuit remains Open for the configured wait duration.

Instead of waiting for a downstream timeout, the caller fails fast.

For example:

If the downstream service normally takes 5 seconds to time out, an Open circuit can reject the call almost immediately.

This protects the caller from unnecessary waiting.

### 3.3 Half-Open — Testing Recovery

After the configured Open-state wait duration:

- The circuit transitions to Half-Open.
- A limited number of trial requests are allowed.
- These requests check whether the downstream service has recovered.
- If the configured success criteria are met, the circuit transitions to Closed.
- If the failure criteria are met, it transitions back to Open.

**Example:**

- Open-state wait duration: 10 seconds
- Permitted calls in Half-Open: 3

If the trial calls meet the configured success criteria, the circuit closes.

If the failure-rate threshold is reached, the circuit opens again and the wait duration restarts.

**Important:** Half-Open does not automatically generate three requests. It permits up to the configured number of calls when requests arrive.

### State Transition Diagram

```text
                 Failure rate reaches threshold
          +------------------------------------------+
          |                                          |
          v                                          |
       CLOSED ------------------------------------> OPEN
          ^                                          |
          |                                          |
          | Recovery criteria met                    |
          |                                          |
          +------------------------------------ HALF-OPEN
                                                     |
                                                     |
                                      Failure criteria met
                                                     |
                                                     v
                                                    OPEN
```

---

## 4. Important Resilience4j Configuration Properties

| Property | Description |
|---|---|
| `sliding-window-type` | COUNT_BASED or TIME_BASED |
| `sliding-window-size` | Number of calls or time buckets in the sliding window |
| `minimum-number-of-calls` | Minimum calls required before failure-rate evaluation |
| `failure-rate-threshold` | Failure percentage that opens the circuit |
| `slow-call-rate-threshold` | Slow-call percentage that opens the circuit |
| `slow-call-duration-threshold` | Duration after which a call is considered slow |
| `wait-duration-in-open-state` | Time spent in Open state |
| `permitted-number-of-calls-in-half-open-state` | Maximum trial calls allowed in Half-Open |
| `automatic-transition-from-open-to-half-open-enabled` | Enables automatic state transition after the wait duration |
| `record-exceptions` | Exceptions counted as failures |
| `ignore-exceptions` | Exceptions excluded from failure calculation |

### Count-Based Sliding Window

Evaluates the most recent configured number of calls.

```yaml
sliding-window-type: COUNT_BASED
sliding-window-size: 10
```

### Time-Based Sliding Window

Evaluates calls within the most recent configured number of seconds.

```yaml
sliding-window-type: TIME_BASED
sliding-window-size: 10
```

Choose the window type based on application traffic patterns.

---

## 5. Spring Boot + Resilience4j Implementation

### 5.1 Dependencies

For Spring Boot 3, add the following Maven dependencies:

```xml
<dependencies>

    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>

    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-actuator</artifactId>
    </dependency>

    <dependency>
        <groupId>io.github.resilience4j</groupId>
        <artifactId>resilience4j-spring-boot3</artifactId>
    </dependency>

</dependencies>
```

For Spring Boot 2, use the compatible Resilience4j Spring Boot 2 starter.

Use dependency versions compatible with your Spring Boot and Resilience4j release train.

### 5.2 Configuration — application.yml

```yaml
resilience4j:
  circuitbreaker:
    instances:
      inventoryCircuitBreaker:

        register-health-indicator: true

        sliding-window-type: COUNT_BASED
        sliding-window-size: 10
        minimum-number-of-calls: 10

        failure-rate-threshold: 50

        wait-duration-in-open-state: 10s
        permitted-number-of-calls-in-half-open-state: 3

        automatic-transition-from-open-to-half-open-enabled: false

        slow-call-rate-threshold: 50
        slow-call-duration-threshold: 2s
```

**Configuration explanation:**

| Configuration | Value | Meaning |
|---|---:|---|
| `sliding-window-type` | COUNT_BASED | Evaluates a fixed number of recent calls |
| `sliding-window-size` | 10 | Evaluates the last 10 calls |
| `minimum-number-of-calls` | 10 | Requires at least 10 calls before calculating failure rate |
| `failure-rate-threshold` | 50 | Opens when failure rate reaches 50% |
| `wait-duration-in-open-state` | 10s | Waits 10 seconds before Half-Open |
| `permitted-number-of-calls-in-half-open-state` | 3 | Allows 3 trial calls |
| `slow-call-rate-threshold` | 50 | Opens when slow-call rate reaches 50% |
| `slow-call-duration-threshold` | 2s | Considers calls slower than 2 seconds as slow |

The instance name `inventoryCircuitBreaker` must match the name used in the Java annotation.

### 5.3 Service Layer — Target Service

This is where the actual downstream API call and fallback logic reside.

```java
package com.example.orders.service;

import io.github.resilience4j.circuitbreaker.annotation.CircuitBreaker;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Service;
import org.springframework.web.client.RestTemplate;

@Service
public class InventoryService {

    private static final Logger log =
            LoggerFactory.getLogger(InventoryService.class);

    private final RestTemplate restTemplate;

    public InventoryService(RestTemplate restTemplate) {
        this.restTemplate = restTemplate;
    }

    @CircuitBreaker(
        name = "inventoryCircuitBreaker",
        fallbackMethod = "inventoryFallback"
    )
    public String checkInventoryAvailability(String productId) {

        log.info(
            "Fetching inventory for product: {}",
            productId
        );

        String inventoryUrl =
            "http://inventory-service/api/inventory/" + productId;

        return restTemplate.getForObject(
            inventoryUrl,
            String.class
        );
    }

    // Fallback method
    public String inventoryFallback(
            String productId,
            Throwable throwable) {

        log.error(
            "Inventory lookup failed for product {}. Reason: {}",
            productId,
            throwable.toString()
        );

        return "Inventory status temporarily unavailable.";
    }
}
```

### Fallback Method Rules

- The fallback method must be in the same class as the annotated method.
- It must have the same return type.
- It must accept the original method parameters in the same order.
- It must then accept a compatible exception parameter, commonly `Throwable`.
- The fallback signature must be unambiguous.
- Fallback logic should preserve business correctness.

**Important:** Never return a fake success response from a fallback. For example, do not report that inventory is available when the actual inventory status is unknown.

### 5.4 Controller Layer — Caller

```java
package com.example.orders.controller;

import com.example.orders.service.InventoryService;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/orders")
public class OrderController {

    private final InventoryService inventoryService;

    public OrderController(InventoryService inventoryService) {
        this.inventoryService = inventoryService;
    }

    @GetMapping("/{productId}/inventory")
    public ResponseEntity<String> checkInventory(
            @PathVariable String productId) {

        String response =
            inventoryService.checkInventoryAvailability(productId);

        return ResponseEntity.ok(response);
    }
}
```

The controller calls the Spring-managed `InventoryService` bean.

The call passes through the Spring proxy, allowing the Resilience4j aspect to apply the circuit breaker.

### 5.5 Configure HTTP Client Timeout

A circuit breaker does not replace HTTP client timeouts.

Configure finite connection and response/read timeouts.

Example using a compatible `RestTemplateBuilder` API:

```java
@Configuration
public class RestClientConfig {

    @Bean
    public RestTemplate restTemplate(RestTemplateBuilder builder) {

        return builder
            .setConnectTimeout(Duration.ofSeconds(1))
            .setReadTimeout(Duration.ofSeconds(2))
            .build();
    }
}
```

Imports and timeout APIs may vary depending on the Spring Boot version.

---

## 6. Critical Spring AOP Proxy Gotcha — Self-Invocation

Spring uses AOP proxies to implement annotation-driven behavior such as:

- `@CircuitBreaker`
- `@Retry`
- `@Bulkhead`
- `@RateLimiter`

Conceptually:

```text
Caller
  |
  v
Spring Proxy
  |
  | Applies Circuit Breaker Logic
  |
  v
InventoryService Method
  |
  v
Downstream API
```

### The Problem

When Method A calls Method B inside the same class, the call does not pass through the external Spring proxy.

Example:

```java
@Service
public class InventoryService {

    public String getInventory(String productId) {

        // Self-invocation: proxy is bypassed
        return callInventoryApi(productId);
    }

    @CircuitBreaker(
        name = "inventoryCircuitBreaker",
        fallbackMethod = "fallback"
    )
    public String callInventoryApi(String productId) {

        return "...";
    }

    public String fallback(
            String productId,
            Throwable ex) {

        return "Inventory temporarily unavailable";
    }
}
```

In this example, `getInventory()` calls `callInventoryApi()` directly on the same object.

Therefore, the circuit breaker annotation may not execute.

### Why Does This Happen?

Spring AOP works through proxies.

External calls enter through the proxy, where the circuit breaker logic is applied.

Internal calls using `this` do not cross the proxy.

### Recommended Fixes

1. Move the annotated method into another Spring-managed bean.
2. Invoke the method through an injected proxied bean where appropriate.
3. Use programmatic Resilience4j APIs when explicit control is preferable.

**Interview Point:** The issue is whether the invocation crosses the Spring proxy. It is not simply a matter of whether the method is public or private.

---

## 7. Other Important Resilience Patterns

Circuit Breaker is one component of a broader resilience strategy.

### 7.1 Timeout Pattern

Defines the maximum time a caller is willing to wait for a downstream response.

Example:

- Inventory API timeout: 2 seconds.
- If the API does not respond within 2 seconds, the request fails.

**Benefit:** Prevents requests from waiting indefinitely.

**Caution:** A client-side timeout does not always mean the remote operation has stopped processing.

### 7.2 Retry Pattern

Retries a failed operation, usually for transient failures.

Example:

- Retry count: 2.
- Retry after a short delay.
- Use exponential backoff and jitter where appropriate.

**Use cases:**

- Temporary network failures.
- Selected HTTP 5xx responses.
- Transient availability issues.

**Avoid blindly retrying:**

- Validation failures.
- Most HTTP 4xx responses.
- Non-idempotent operations without idempotency protection.
- Requests to a dependency already known to be failing.

### 7.3 Bulkhead Pattern

Separates resources used by different downstream services.

Example:

```text
Order Service
    |
    +---- Inventory Thread Pool
    |
    +---- Payment Thread Pool
    |
    +---- Shipping Thread Pool
```

If Inventory Service becomes slow, its isolated resource pool can become exhausted without consuming all resources reserved for Payment or Shipping.

Resilience4j supports:

- Semaphore Bulkhead
- Thread Pool Bulkhead

### 7.4 Rate Limiter Pattern

Restricts the number of requests allowed during a specific time period.

Example:

Allow a maximum of 100 requests per second to a downstream service.

**Purpose:** Protects services from excessive request volume.

### 7.5 Fallback Pattern

Provides alternative behavior when the primary operation fails or is rejected.

Examples:

- Return cached product information.
- Return a clearly labelled stale availability estimate.
- Return a limited read-only response.
- Queue a non-urgent operation for later processing.
- Return a controlled HTTP 503 response.

Fallback behavior should never compromise business correctness.

### Pattern Comparison

| Pattern | Main Purpose |
|---|---|
| Circuit Breaker | Stop calls to a failing dependency |
| Timeout | Limit waiting time |
| Retry | Reattempt transient failures |
| Bulkhead | Isolate resource consumption |
| Rate Limiter | Control request rate |
| Fallback | Provide alternative behavior |

---

## 8. Combining Resilience4j Patterns

A common conceptual composition:

```text
Incoming Request
      |
      v
Rate Limiter
      |
      v
Bulkhead
      |
      v
Circuit Breaker
      |
      v
Retry
      |
      v
Timeout / HTTP Client Timeout
      |
      v
Downstream Service
```

The exact decorator order depends on the required behavior.

For example, placing Retry inside or outside the Circuit Breaker changes whether individual retry attempts or the overall retried operation are recorded by the breaker.

### Best Practices

- Always configure finite network timeouts.
- Retry only transient and safe-to-repeat operations.
- Use exponential backoff and jitter.
- Avoid large retry counts.
- Avoid retry chains across multiple services.
- Use bulkheads to control concurrent dependency calls.
- Make fallback behavior explicit.
- Monitor circuit breaker state transitions.
- Consider an overall request deadline for nested service calls.

### Retry + Circuit Breaker Example

Suppose a request can cause three attempts.

If every attempt is counted by the circuit breaker, the breaker may open faster than if it counts only the final result of the retried operation.

Choose the composition based on what you want the circuit breaker to measure.

---

## 9. Exception Classification

Not every exception should count as a downstream failure.

| Exception / Response | Usually Count as Failure? |
|---|---|
| Connection refused | Yes |
| Connection timeout | Yes |
| Read timeout | Yes |
| HTTP 500 | Usually yes |
| HTTP 503 | Usually yes |
| HTTP 404 | Often no |
| HTTP 400 | Usually no |
| Local validation exception | No |
| CallNotPermittedException | Rejected call, not a new downstream attempt |

Use the following configuration properties when necessary:

- `record-exceptions`
- `ignore-exceptions`

For example:

```yaml
resilience4j:
  circuitbreaker:
    instances:
      inventoryCircuitBreaker:
        record-exceptions:
          - org.springframework.web.client.HttpServerErrorException
          - java.net.SocketTimeoutException
```

Exception classification depends on how the HTTP client maps responses and exceptions.

For example, `RestTemplate` commonly throws exceptions for HTTP 4xx and 5xx responses. Decide which exceptions represent actual dependency failures.

---

## 10. Monitoring and Observability

A circuit breaker is useful only when teams can understand its state and behavior.

### Important Metrics

- Current state: Closed, Open, Half-Open.
- Failure rate.
- Slow-call rate.
- Successful calls.
- Failed calls.
- Calls not permitted.
- Downstream response time.
- Timeout count.
- Fallback invocation count.
- Bulkhead rejections.
- Retry attempts.

### Spring Boot Actuator Configuration

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics,prometheus

  endpoint:
    health:
      show-details: when_authorized
```

Resilience4j integrates with Micrometer and Spring Boot Actuator when the required dependencies and configuration are present.

### Monitoring Tools

- Prometheus — Metrics collection.
- Grafana — Dashboards and visualization.
- ELK Stack — Centralized logging.
- Splunk — Log analysis and alerting.
- Zipkin / Jaeger — Distributed tracing.

### Operational Best Practices

- Export metrics to Prometheus.
- Create dashboards in Grafana.
- Alert when a circuit remains Open.
- Track fallback invocation rates.
- Use correlation IDs and distributed tracing.
- Avoid logging sensitive request data.

---

## 11. Common Mistakes and Best Practices

| Common Mistake | Better Approach |
|---|---|
| No HTTP timeout | Configure connection and response timeouts |
| Retrying every failure | Retry only transient failures |
| Treating HTTP 404 as an outage | Classify business errors separately |
| Returning fake success from fallback | Return safe degraded data or a clear error |
| Ignoring Spring self-invocation | Ensure calls cross the Spring proxy |
| Setting a tiny sliding window | Select an appropriate window and minimum call count |
| Using only Circuit Breaker | Combine with Timeout and Bulkhead |
| Applying breaker to every method | Apply around remote or failure-prone dependencies |
| No monitoring | Monitor states, failures, slow calls, and fallbacks |
| Assuming Open means service recovery | Investigate and restore the downstream service |

---

## 12. Real-World Example — E-commerce Order Service

Consider an Order Service that checks inventory before accepting an order.

### Normal Operation

1. Customer submits an order.
2. Order Service calls Inventory Service.
3. Inventory Service returns availability.
4. Order Service continues the business workflow.

### Inventory Service Degradation

1. Inventory Service starts responding slowly.
2. Calls exceed the configured timeout.
3. Circuit Breaker records failures.
4. Once the failure threshold is reached, the circuit opens.
5. New calls are rejected immediately.
6. Order Service executes fallback logic.

Possible fallback:

```text
Inventory status temporarily unavailable.
Please try again later.
```

### Recovery

1. Open-state wait duration expires.
2. Circuit transitions to Half-Open.
3. A limited number of trial requests are allowed.
4. Successful trial calls allow the circuit to close.
5. Normal traffic resumes.

**Business Consideration:** If inventory confirmation is mandatory, do not accept an order as confirmed based only on a fallback. Keep it pending, return a temporary-unavailable response, or use a reservation workflow.

---

## 13. Circuit Breaker vs Load Balancer vs Health Check

| Feature | Circuit Breaker | Load Balancer | Health Check |
|---|---|---|---|
| Main Purpose | Stop calls to an unhealthy dependency | Distribute traffic | Report application health |
| Scope | Caller view of a dependency | Multiple service instances | Application/component |
| Decision Basis | Recent call outcomes | Routing algorithm and endpoint availability | Health indicators |
| Retry | No, not by itself | Not necessarily | No |
| Replaces Other Patterns? | No | No | No |

A service may pass its health check but still be slow for a particular operation.

A Circuit Breaker monitors actual calls from the caller's perspective and can detect problems that a basic health check may miss.

---

## 14. Interview Questions and Answers

### Q1. What is the Circuit Breaker pattern?

It is a resilience pattern that monitors calls to a downstream dependency and blocks further calls temporarily when failures or slow calls exceed configured thresholds.

It prevents repeated calls from worsening an outage.

### Q2. What are the three states of a Circuit Breaker?

- Closed: Requests are allowed and monitored.
- Open: Requests are rejected immediately.
- Half-Open: A limited number of trial requests are allowed.

### Q3. What is the difference between Open and Half-Open?

Open blocks calls completely.

Half-Open allows limited trial calls to determine whether the downstream service has recovered.

### Q4. What is a Sliding Window?

It is the collection of recent call outcomes used to calculate failure and slow-call rates.

It can be:

- Count-Based
- Time-Based

### Q5. What is minimum-number-of-calls?

It defines the minimum number of calls that must be recorded before the circuit breaker evaluates failure or slow-call rates.

It prevents decisions based on too few samples.

### Q6. Does Circuit Breaker replace Timeout?

No.

Timeout limits how long an individual request waits.

Circuit Breaker prevents repeated calls to an unhealthy dependency.

Both should be used together.

### Q7. What happens when the circuit is Open?

Calls are rejected without invoking the downstream service.

Resilience4j throws `CallNotPermittedException`.

A configured fallback can handle the rejection.

### Q8. What is a Fallback Method?

It is an alternative method executed when the protected operation fails or is rejected, provided the fallback signature is compatible.

It should provide safe degraded behavior or an appropriate error.

### Q9. What is the Spring Self-Invocation Problem?

An internal method call on the same object does not cross the Spring AOP proxy.

As a result, annotation-driven behavior such as `@CircuitBreaker` may not execute.

### Q10. How can you fix Self-Invocation?

Move the annotated method into another Spring-managed bean and invoke it through dependency injection.

Alternatively, use an appropriate proxied invocation or programmatic Resilience4j APIs.

### Q11. What is the difference between Retry and Circuit Breaker?

Retry attempts an operation again after selected failures.

Circuit Breaker blocks calls when a dependency is unhealthy.

Uncontrolled retries can make an outage worse.

### Q12. What is the Bulkhead Pattern?

It isolates resources such as thread pools or concurrent-call limits so that one slow dependency cannot consume all resources required by other operations.

### Q13. What is a Slow Call?

A call whose duration exceeds the configured `slow-call-duration-threshold`.

Resilience4j can open a circuit based on the percentage of slow calls, even when those calls eventually succeed.

### Q14. Does Half-Open automatically send probe requests?

Not necessarily.

It permits a configured number of calls when requests arrive.

Automatic transition from Open to Half-Open is a separate configuration option. The circuit breaker does not generate business requests itself.

### Q15. Should HTTP 404 count as a Circuit Breaker failure?

Usually not when it represents a valid business outcome, such as a missing product.

Exception classification should distinguish business responses from dependency failures.

### Q16. Can a Circuit Breaker be shared across all service instances?

A typical Resilience4j circuit breaker is local to the application instance.

Each instance maintains its own circuit breaker state unless a separate distributed coordination mechanism is implemented.

### Q17. Difference between Circuit Breaker and Rate Limiter?

Circuit Breaker reacts to failures and slow calls.

Rate Limiter controls the number of calls allowed within a time interval.

### Q18. Can Fallback Logic also fail?

Yes.

Fallback methods need their own error handling and monitoring.

A fallback that calls the same failing dependency defeats the purpose.

### Q19. How would you tune a Circuit Breaker in production?

Consider:

- Traffic volume.
- Downstream latency.
- Timeout configuration.
- Failure patterns.
- Business criticality.
- Sliding window size.
- Minimum number of calls.
- Failure threshold.
- Open-state wait duration.

Validate the configuration using load testing and fault-injection testing.

### Q20. What is the biggest risk of combining Retry and Circuit Breaker?

The combination can multiply traffic and change what the circuit breaker measures.

Excessive retries may overload an already struggling service.

Keep retry counts low, use backoff and jitter, and choose decorator order carefully.

---

## 15. Useful Resilience4j Concepts and APIs

| Concept | Resilience4j API |
|---|---|
| Circuit Breaker | `CircuitBreaker`, `@CircuitBreaker` |
| Retry | `Retry`, `@Retry` |
| Rate Limiter | `RateLimiter`, `@RateLimiter` |
| Bulkhead | `Bulkhead`, `@Bulkhead` |
| Time Limiter | `TimeLimiter`, `@TimeLimiter` |
| Fallback | `fallbackMethod` |
| State Inspection | `getState()` |
| Metrics and Events | Event Publisher and Micrometer |

### Programmatic Circuit Breaker Example

```java
CircuitBreaker circuitBreaker =
    circuitBreakerRegistry.circuitBreaker(
        "inventoryCircuitBreaker"
    );

Supplier<String> decoratedSupplier =
    CircuitBreaker.decorateSupplier(
        circuitBreaker,
        () -> inventoryClient.getInventory(productId)
    );

String result = Try.ofSupplier(decoratedSupplier)
    .recover(
        CallNotPermittedException.class,
        ex -> "Inventory temporarily unavailable"
    )
    .recover(
        ex -> "Inventory lookup failed"
    )
    .get();
```

This example illustrates the programmatic API approach.

It uses Vavr's `Try`. Include the relevant dependency if using it, or use standard Java exception handling.

---

## 16. Hands-On Practice

1. Create two Spring Boot applications: Order Service and Inventory Service.
2. Implement an Inventory endpoint that returns product availability.
3. Call Inventory Service from Order Service using a configured HTTP client timeout.
4. Add Resilience4j `@CircuitBreaker` with a fallback.
5. Configure a count-based sliding window and minimum call count.
6. Stop Inventory Service and send repeated requests to Order Service.
7. Observe the circuit transition from Closed to Open.
8. Wait for the Open-state duration.
9. Restart Inventory Service.
10. Send trial requests and observe Half-Open to Closed.
11. Add Retry and Bulkhead.
12. Compare behavior under load.
13. Expose metrics and inspect state changes and fallback counts.

### Useful Commands for Testing

```bash
# Start Inventory Service
./mvnw spring-boot:run

# In another terminal, call Order Service
curl http://localhost:8080/api/orders/1001/inventory

# Stop Inventory Service and call the Order endpoint repeatedly.
# Observe timeout behavior, breaker state, and fallback response.
```

Use the actual ports and endpoint paths configured in your applications.

---

## 17. Quick Revision Sheet

| Topic | Remember |
|---|---|
| Primary Goal | Prevent cascading failures |
| Closed | Calls flow; outcomes are monitored |
| Open | Calls are rejected immediately |
| Half-Open | Limited trial calls test recovery |
| Sliding Window | Recent outcomes used for rate calculations |
| Minimum Calls | Minimum samples before threshold evaluation |
| Failure Threshold | Failure percentage that opens the breaker |
| Timeout | Bounds an individual call's wait |
| Retry | Reattempts selected transient failures |
| Bulkhead | Isolates concurrent resource usage |
| Fallback | Provides alternative behavior |
| Self-Invocation | Same-object call bypasses Spring proxy |
| Observability | Track state, failures, slow calls, rejections, and fallbacks |

---

## 18. Final Takeaways

1. Circuit Breaker protects a caller from repeatedly invoking an unhealthy dependency.
2. Closed, Open, and Half-Open are the three core states.
3. Configure `minimum-number-of-calls`; do not rely on window size alone.
4. Always configure finite HTTP timeouts.
5. Use fallbacks that preserve business correctness.
6. Understand Spring AOP proxy behavior and avoid self-invocation for annotated methods.
7. Combine Circuit Breaker with Retry, Bulkhead, Rate Limiter, and monitoring where appropriate.
8. Validate configuration through realistic failure and recovery tests.

### Interview One-Liner

A Circuit Breaker in Resilience4j monitors downstream call outcomes and temporarily rejects calls when failure or slow-call thresholds are exceeded, allowing the dependency to recover while protecting the caller from cascading failures.