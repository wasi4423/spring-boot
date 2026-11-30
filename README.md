# spring-boot
GitHub Repo: https://github.com/<your-username>/<your-repo>

# Spring Boot Cognitive Skills Assessment

**Submitted by:** Isratul Bari Wasi

**Supervised by:** Dr. Ziaur Rahman

---

## Q1. Framework Basics (Main Class)

**Errors**

1. The `@SpringBootApplication` annotation is not there. So there is no component scan, no auto-config and no context setup.

2. The import `org.springframework.boot.SpringApplication;` is missing. The annotation import is missing too.

3. `Run(DemoApplication.class)` should also pass `args`.

**Fix**

```java

package com.example.demo;

import org.springframework.boot.SpringApplication;

import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication

class DemoApplication {

public static void main(String[] args) {

SpringApplication.run(DemoApplication.class, args);

}

}

```

---

## Q2. Annotation: Stereotypes

**Errors**

- `@Repository` sits on `OrderService`, which is a service. It should be `@Service`.

- `OrderRepository` has no stereotype all. So it is not a Spring bean. `@Autowired` will fail with `UnsatisfiedDependencyException` or `NoSuchBeanDefinitionException`.

**Fix**

```java

@Service

public class OrderService {

final OrderRepository orderRepository;

public OrderService(OrderRepository orderRepository) {

this.orderRepository = orderRepository;

}

public List<Order> findAll() {

return orderRepository.findAll();

}

}

@Repository

public class OrderRepository {

public List<Order> findAll() { return new ArrayList<>(); }

}

```

---

## Q3. Dependency Injection

**Error:** A `NullPointerException` shows up at `gateway.init()`. Spring builds the object by calling the constructor. Field injection only happens after that. So `gateway` is still `null` at that point.

**Fix 1: Constructor injection**

```java

@Service

public class PaymentService {

final PaymentGateway gateway;

public PaymentService(PaymentGateway gateway) {

this.gateway = gateway;

gateway.init();

}

}

```

**Fix 2: Lifecycle callback**

```java

@Service

public class PaymentService {

@Autowired

private PaymentGateway gateway;

@PostConstruct

public void init() {

gateway.init();

}

}

```

---

## Q4. DI: Ambiguity

**Exception:** `NoUniqueBeanDefinitionException` gets wrapped in `UnsatisfiedDependencyException`. Two beans (`emailNotifier`, `smsNotifier`) match the type `Notifier`, so Spring cannot pick one.

**Fix 1: `**

```java

@Component

@Primary

public class EmailNotifier implements Notifier {... }

```

**Fix 2: `@Qualifier`**

```java

@Service

public class AlertService {

private final Notifier notifier;

public AlertService(@Qualifier("emailNotifier") Notifier notifier) {

this.notifier = notifier;

}

}

```

---

## Q5. IoC: Bean Configuration

**Violation:** ` AppConfig().dataSource()` builds the object by hand. That skips the IoC container.

- Every `run()` call makes a unmanaged `HikariDataSource`, so a fresh connection pool. You get instances and a resource leak.

- It also skips the CGLIB proxy of `@Configuration`, the singleton scope, the lifecycle (init/destroy) and post-processing.

**Fix:** Let the container hand you the bean.

```java

@Service

public class ReportService {

final DataSource ds;

public ReportService(DataSource ds) {

this.ds = ds;

}

public void run() {

// use ds

}

}

```

---

## Q6. JPA: Entity Mapping

**Errors**

1. There is no `@Id` on `id`. This gives `AnnotationException: No identifier specified for entity`.

2. A semicolon is missing after ` String email`.

3. There is no `@GeneratedValue` for the auto key.

4. Getters and setters are missing. You need them for access and serialization.

5. Imports are missing (`jakarta.persistence.*`).

**Fix**

```java

import jakarta.persistence.*;

@Entity

public class Student {

@Id

@GeneratedValue(strategy = GenerationType.IDENTITY)

Long id;

private String name;

@Column(name = "email")

private String email;

public Student() {}

public Long getId() { return id; }

public void setId(Long id) { this.id = id; }

String getName() { return name; }

public void setName(String name) { this.name = name; }

public String getEmail() { return email; }

public void setEmail(String email) { this.email = email; }

}

```

---

## Q7. JPA: Repository

**Errors**

1. `Class... Extends` must be an `interface` instead. Spring Data writes the implementation for you.

2. `JpaRepository<Student>` is missing the ID type. It should be `JpaRepository<Student, Long>`.

3. `FindByNameAndAge(String name)` needs two parameters, one for each property.

4. `Student` has no `age` field. So the derived query fails with `PropertyReferenceException`. Add `age`.

5. `@Repository` is not needed on a Spring Data interface.

**Fix**

```java

// add to Student: Integer age; + getter/setter

public interface StudentRepository extends JpaRepository<Student, Long> {

List<Student> findByNameAndAge(String name, Integer age);

}

```

---

## Q8. JDBC

**Problems**

1. **SQL injection** happens because user input is glued into the query string (`city = "' OR '1'='1"`).

2. **Resource leak** happens because `Connection`, `Statement` and `ResultSet` are never closed.

**Fix 1: PreparedStatement + try-with-resources**

```java

List<String> getNames(String city) throws SQLException {

String sql = "SELECT name FROM users WHERE city = ?";

List<String> names = new ArrayList<>();

try (Connection conn = DriverManager.getConnection(url, user, pass);

PreparedStatement ps = conn.prepareStatement(sql)) {

ps.setString(1, city);

try (ResultSet rs = ps.executeQuery()) {

while (rs.next()) {

names.add(rs.getString("name"));

}

}

}

return names;

}

```

**Fix 2: JdbcTemplate**

```java

List<String> getNames(String city) {

return jdbcTemplate.queryForList(

"SELECT name FROM users WHERE city = ?", String.class, city);

}

```

---

## Q9. REST API: Controller

**Errors**

1. `@Controller` is used where `@RestController` belongs. With `@Controller`, return values are read as view names, not sent as the response body. That leads to a template resolution error or a 404 of JSON.

2. `GetUser(Long id)` has no `@PathVariable`. So `id` is bound as a request param, not from `/{id}` and it stays `null`.

3. `Create(User user)` has no `@RequestBody`. So the JSON body is not read. `User` gets bound from form or query params, which means fields.

4. Practice: POST should send `201 Created`.

**Fix**

```java

@RestController

@RequestMapping("/api/users")

public class UserController {

final UserService userService;

public UserController(UserService userService) {

this.userService = userService;

}

@GetMapping("/{id}")

public User getUser(@PathVariable Long id) {

return userService.findById(id);

}

@PostMapping

@ResponseStatus(HttpStatus.CREATED)

public User create(@RequestBody User user) {

return userService.save(user);

}

}

```

---

## Q10. REST API: HTTP Semantics and Error Handling

**Problems**

1. **Optional handling** is wrong. `FindById(id).get()` throws `NoSuchElementException`, which gives a `500` when nothing is found. It should give a `404`.

2. **HTTP method and URI convention** is off. `POST /delete/{id}` puts a verb in the URI. Uses the wrong method. Use `DELETE /api/products/{id}`.

3. **Status codes and response** are weak. It sends plain `"deleted"` with `200`. It should send `204 No Content` and `404` if the resource is not there.

**Fix**

```java

@RestController

@RequestMapping("/api/products")

public class ProductController {

final ProductRepository repo;

public ProductController(ProductRepository repo) {

this.repo = repo;

}

@GetMapping("/{id}")

public ResponseEntity<Product> get(@PathVariable Long id) {

return repo.findById(id)

.map(ResponseEntity::ok)

.orElse(ResponseEntity.notFound().build());

}

@DeleteMapping("/{id}")

public ResponseEntity<Void> delete(@PathVariable Long id) {

if (!repo.existsById(id)) {

return ResponseEntity.notFound().build();

}

repo.deleteById(id);

return ResponseEntity.noContent().build();

}

}

```
