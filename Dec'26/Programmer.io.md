# Programmers.io – Java Backend Developer Interview Questions 4.5YOE

## Theoretical Questions

### 1. Explain Java 8 features

### 2. What is a functional interface? How do you create and use one?

Explain how to create, implement and use custom and predefined functional interfaces, with examples.

### 3. Difference between @Controller and @RestController

| @Controller | @RestController |
|---|---|
| Typically used for MVC views | Typically used for REST APIs |
| String return value normally represents a view name | Return value is written to the response body |
| Use @ResponseBody to return data directly | Combines @Controller and @ResponseBody |

REST responses are serialized through HTTP message converters, commonly as JSON using Jackson.

### 4. Difference between HashMap and Hashtable

### 5. Difference between ArrayList and LinkedList

### 6. What is Spring Boot Actuator?

### 7. Explain eager and lazy loading

EAGER requires associated data to be fetched eagerly; LAZY permits deferred loading until needed (it is a hint in JPA).

| Association | JPA default fetch type |
|---|---|
| @OneToOne | EAGER |
| @ManyToOne | EAGER |
| @OneToMany | LAZY |
| @ManyToMany | LAZY |

Lazy loading outside an active persistence context can cause Hibernate's LazyInitializationException. Both strategies can lead to N+1 queries. Use fetch joins, entity graphs or suitable DTO projections for specific use cases. EAGER does not guarantee a SQL join.

### 8. Explain JPA relationship mappings

- One-to-one: one employee has one profile (`@OneToOne`).
- One-to-many: one department has many employees (`@OneToMany`).
- Many-to-one: many employees belong to one department (`@ManyToOne`).
- Many-to-many: employees can have multiple projects and projects can have multiple employees (`@ManyToMany`), typically using a join table.

```java
// Inside Employee entity (owning side)
@ManyToOne(fetch = FetchType.LAZY)
@JoinColumn(name = "department_id")
private Department department;

// Inside Department entity (inverse side)
@OneToMany(mappedBy = "department")
private List<Employee> employees = new ArrayList<>();
```

`mappedBy` refers to the Java field on the owning side. Cascade operations and fetch strategies are independent concepts.

### 9. Explain Dependency Injection and Inversion of Control

### 10. How do you inject dependencies in Spring Boot?

Spring supports constructor, setter and field injection. Constructor injection is generally preferred for mandatory dependencies, immutability and testability.

```java
@Service
class EmployeeService {
    private final EmployeeRepository repository;

    EmployeeService(EmployeeRepository repository) {
        this.repository = repository;
    }
}
```

`@Autowired` is optional when a Spring bean has a single constructor (Spring 4.3+). Use `@Qualifier` or `@Primary` when multiple candidate beans exist.

### 11. Difference between DELETE and TRUNCATE (MySQL/InnoDB)

```sql
DELETE FROM Employee;
TRUNCATE TABLE Employee;
```

| Feature | DELETE | TRUNCATE |
|---|---|---|
| SQL category | DML | DDL |
| WHERE clause | Supported | Not supported |
| AUTO_INCREMENT | Normally retained | Reset |
| Rollback | Possible before commit in a transaction | Implicit commit; not rollbackable by user |
| DELETE triggers | Fired for deleted rows | Not fired |
| Performance | Row-by-row deletion | Generally faster for clearing a table |

If IDs 1–10 were inserted sequentially and the next auto-increment value is 11, DELETE normally leaves the next value at 11; TRUNCATE resets it to the initial value (normally 1). Foreign-key constraints can prevent TRUNCATE. Behavior differs across database engines.

### 12. Difference between JPA and Hibernate

### 13. Explain profiles in Spring Boot

How do you configure different environments using Spring Boot profiles?

### 14. How does Spring Boot identify user roles in role-based access control (RBAC)?

### 15. Add a UNIQUE constraint to an existing email column

Given `Employee(id, name, departmentName, salary, email)`, add a UNIQUE constraint to the existing email column.

### 16. How do you write a native custom query in Spring Data JPA?

Explain how to execute a native custom query in Spring Data JPA.

## Coding and Practical Questions

### 1. Stream API: Group employees by department

Given an Employee class containing `id`, `name` and `department`, group all employees by department.

```java
import java.util.*;
import java.util.stream.Collectors;

class Main {
    public static void main(String[] args) {
        List<Employee> employees = Arrays.asList(
            new Employee(1, "Deepak", "IT"),
            new Employee(2, "Rahul", "HR"),
            new Employee(3, "Amit", "IT")
        );

        Map<String, List<Employee>> grouped = employees.stream()
            .collect(Collectors.groupingBy(Employee::getDepartment));

        grouped.forEach((department, list) ->
            System.out.println(department + ": " + list));
    }
}
```

Example output (map iteration order is not guaranteed):

```text
HR: [2: Rahul]
IT: [1: Deepak, 3: Amit]
```

Follow-up: count employees per department using `Collectors.groupingBy(Employee::getDepartment, Collectors.counting())`.

### 2. String coding questions

#### 2.1 Reverse each word without changing word order

Input: `My name is Deepak`

Output: `yM eman si kapeeD`


```java
class Main {
    public static void main(String[] args) {
        String name = "My name is Deepak";
        String[] words = name.trim().split(" ");
        StringBuilder result = new StringBuilder(name.length());

        for (String word : words) {
            if (result.length() > 0) result.append(' ');
            for (int i = word.length() - 1; i >= 0; i--) {
                result.append(word.charAt(i));
            }
        }
        System.out.println(result);
    }
}
```

#### 2.2 Reverse only words that do not contain vowels

**Input:** <code>My name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;is Deepak</code>

**Output:** <code>yM name is Deepak</code>

```java
class Main {
    public static void main(String[] args) {
        String name = "My name         is Deepak";
        String[] words = name.trim().split("\\s+");
        StringBuilder sb = new StringBuilder(name.length());

        for (String word : words) {
            if (sb.length() > 0) sb.append(' ');
            sb.append(reverse(word));
        }
        System.out.println(sb);
    }

    public static String reverse(String word) {
        StringBuilder result = new StringBuilder(word.length());
        for (int i = word.length() - 1; i >= 0; i--) {
            char ch = word.charAt(i);
            if ("aeiouAEIOU".indexOf(ch) >= 0) {
                return word;
            }
            result.append(ch);
        }
        return result.toString();
    }
}
```
