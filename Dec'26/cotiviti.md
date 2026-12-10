# Cotiviti – Java Backend Developer 5YOE

Interview questions covering Java, Spring Boot, Kafka, Microservices, SQL, Git, and Data Structures.

## Table of Contents

- [Theoretical Questions](#theoretical-questions)
- [Coding Questions](#coding-questions)
- [Java Output-Based Questions](#java-output-based-questions)

---

## Theoretical Questions

### 1. How can you prevent duplicate message processing in a Kafka consumer?

How can you ensure that a message from a Kafka topic is processed only once by the consumer?

### 2. Field Injection vs Constructor Injection

Which dependency injection approach is better and why?

### 3. What are the different types of ClassLoaders in Java?

### 4. What is the difference between `git reset` and `git rebase`?

### 5. What is the difference between `LEFT JOIN` and `LEFT OUTER JOIN`?

### 6. What is CORS, and how can you configure it in Spring Boot?

How can you allow requests from specific origins?

```java
@CrossOrigin(origins = "https://example.com")
@RequestMapping("/api")
```

### 7. What are functional interfaces and lambda expressions in Java?

### 8. Which classes implement the `List` interface in Java?

### 9. What is `ConcurrentHashMap`?

### 10. What are `Transaction Propagation` and `Isolation` in Spring?

### 11. What are Spring Boot Starter Dependencies and how do they work internally?

### 12. What is `Feign Client` and how does it work?

### 13. What is the difference between `CrudRepository` and `JpaRepository`?

### 14. What is the difference between `ApplicationContext` and `BeanFactory`?

### 15. What is the `Left Join` and `Left Outer Join`?

### 16. How do microservices communicate with each other?

What are the different synchronous and asynchronous communication mechanisms?

### 17. How do you handle failures in microservices?

Suppose Service 1 calls Service 2, and Service 2 calls Service 3 to complete a task.

```text
Service 1 --> Service 2 --> Service 3
```

What happens if one of these services becomes unavailable? How would you handle this failure?

---

## Coding Questions

### 1. Write a Spring Boot program to produce and consume messages using Kafka.

**Main application:**

```java
@SpringBootApplication
public class KafkaApplication {
    public static void main(String[] args) {
        SpringApplication.run(KafkaApplication.class, args);
    }
}
```

**Producer:**

```java
@Service
public class Producer {
    private final KafkaTemplate<String, String> kafkaTemplate;

    public Producer(KafkaTemplate<String, String> kafkaTemplate) {
        this.kafkaTemplate = kafkaTemplate;
    }

    public void send() {
        String name = "Deepak";
        kafkaTemplate.send("my-topic", name);
    }
}
```

**Consumer:**

```java
@Service
public class Consumer {
    @KafkaListener(topics = "my-topic", groupId = "123")
    public void listen(String message) {
        System.out.println(message);
    }
}
```

**Configuration (`application.properties`):**

```properties
spring.kafka.bootstrap-servers=localhost:9092
spring.kafka.producer.key-serializer=org.apache.kafka.common.serialization.StringSerializer
spring.kafka.producer.value-serializer=org.apache.kafka.common.serialization.StringSerializer
spring.kafka.consumer.key-deserializer=org.apache.kafka.common.serialization.StringDeserializer
spring.kafka.consumer.value-deserializer=org.apache.kafka.common.serialization.StringDeserializer
```

With the `spring-kafka` dependency, Spring Boot auto-configures `KafkaTemplate`. The example assumes a running Kafka broker and an available topic. Invoke `Producer.send()` from a controller or another component to publish a message. Imports are omitted for brevity.

### 2. Implement a Rate Limiter in Java.

- Allow a maximum of 100 requests per client per minute.
- Explain how rate limiting is implemented in real-world distributed systems.

### 3. Implement an LRU (Least Recently Used) Cache in Java.

### 4. Find the names of employees whose age is above 40 using Java Streams.

Given a `List<Employee>`, where each employee has a name and age:

```java
list.stream()
    .filter(employee -> employee.getAge() > 40)
    .map(Employee::getName)
    .forEach(System.out::println);
```

### 5. Find the third-highest salary in an organization using SQL.

Given two tables, `employee` and `salary`, find the third-highest distinct salary.

```sql
SELECT DISTINCT s.salary
FROM employee e
JOIN salary s ON e.id = s.e_id
ORDER BY s.salary DESC
LIMIT 1 OFFSET 2;
```

This query uses MySQL/PostgreSQL syntax. `DISTINCT` ensures duplicate salary amounts are not counted as separate ranks.

### 6. How can you call an API using RestTemplate?

```java
ResponseEntity<String> response = restTemplate.exchange(
    url,
    HttpMethod.GET,
    entity,
    String.class
);

response.getStatusCode();
response.getBody();
```

### 7. Write a custom Spring Security configuration and register a custom security filter.

**Security configuration (Spring Security 6 style):**

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {
    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http)
            throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/public/**").permitAll()
                .anyRequest().authenticated())
            .httpBasic(Customizer.withDefaults())
            .formLogin(Customizer.withDefaults());
        return http.build();
    }
}
```

This is a filter registration example, not a complete custom authentication implementation. Imports and user authentication configuration are omitted.

---

## Java Output-Based Questions

### 1. What will be the output when a null Integer is unboxed?

```java
public class Test {
    public static void main(String[] args) {
        Integer a = null;
        int b = a;
        System.out.println(b);
    }
}
```

**Output:**

```text
NullPointerException
```

**Explanation:** Automatic unboxing attempts to convert the null `Integer` to a primitive `int`, throwing a `NullPointerException` before the print statement executes.

### 2. What will be the output of the ternary operator with Integer and Double?

```java
public class Test {
    public static void main(String[] args) {
        Object o = true ? Integer.valueOf(10) : Double.valueOf(20.5);
        System.out.println(o.getClass());
    }
}
```

**Output:**

```text
class java.lang.Double
```

**Explanation:** Numeric promotion unboxes the operands and promotes the selected integer value to `double`. The result is then boxed as a `Double` when assigned to `Object`.

### 3. What will be the output of a parallel stream?

```java
public class Test {
    public static void main(String[] args) {
        List<Integer> list = Arrays.asList(1, 2, 3, 4, 5);
        list.parallelStream().forEach(System.out::print);
    }
}
```

**Possible output:**

```text
35421
```

**Explanation:** The order is not guaranteed because `forEach()` on a parallel stream may process elements in any order. Use `forEachOrdered()` to preserve encounter order.

### 4. What happens when an element is removed from an ArrayList while iterating?

```java
public class Test {
    public static void main(String[] args) {
        List<String> list = new ArrayList<>();
        list.add("A");
        list.add("B");
        list.add("C");

        Iterator<String> itr = list.iterator();
        while (itr.hasNext()) {
            String s = itr.next();
            if (s.equals("B")) {
                list.remove(s);
            }
        }
        System.out.println(list);
    }
}
```

**Output (with the standard ArrayList implementation):**

```text
[A, C]
```

**Explanation:** After removing `B`, the iterator cursor equals the new list size. `hasNext()` returns false, so iteration ends without another `next()` call to detect the modification. Element `C` is skipped during iteration.

Directly modifying a list while iterating is unsafe and can throw `ConcurrentModificationException` in other cases. Use `itr.remove()` instead.

### 5. Longest Substring Without Repeating Characters

Find the length of the longest substring without repeating characters.

**Input:**

```text
abcabcbb
```

**Output:**

```text
3
```

**Explanation:** One longest substring is `abc`, which has a length of 3.
