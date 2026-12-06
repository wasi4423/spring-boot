
Spring Boot Cognitive Skills Assessment

Submitted by: Isratul Bari Wasi

Supervised by: Dr. Ziaur Rahman

Q1. Framework Basics (Main Class)

Errors

1. The annotation @SpringBootApplication is missing. This means Spring will not scan components, will not auto-configure and will not set up the application context.

2. The import org.springframework.boot.SpringApplication; is missing, along with the annotation import.

3. The call SpringApplication.run(DemoApplication.class) should also pass the args array.

Fix

package com.example.demo;

import org.springframework.boot.SpringApplication;

import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication

class DemoApplication {

public static void main(String[] args) {

SpringApplication.run(DemoApplication.class, args);

}
}

Q2. Annotation: Stereotypes

Errors

- The annotation @Repository is placed on OrderService, which's a service class. It should be @Service instead.

- OrderRepository has no stereotype annotation, so it is not registered as a Spring bean. When @Autowired is used, Spring throws UnsatisfiedDependencyException or NoSuchBeanDefinitionException.

Fix

@Service

public class OrderService {

final OrderRepository orderRepository;

public OrderService(OrderRepository orderRepository) {

this.orderRepository = orderRepository;
}
public List<Order> findAll() {

return orderRepository.findAll();
} }

@Repository

public class OrderRepository {
public List<Order> findAll() { return new ArrayList<>(); }

}

Q3. Dependency Injection

Error: A NullPointerException occurs at gateway.init(). Spring creates the object by calling the constructor field injection happens after construction, so gateway remains null.

Fix 1: Constructor injection

@Service

public class PaymentService {

final PaymentGateway gateway;

public PaymentService(PaymentGateway gateway) {

this.gateway = gateway;

gateway.init();
}
}




Fix 2: Lifecycle callback

@Service

public class PaymentService {

@Autowired

PaymentGateway gateway;

@PostConstruct

public void init() {

gateway.init();

}

}

Q4. DI: Ambiguity

Exception: NoUniqueBeanDefinitionException (wrapped in UnsatisfiedDependencyException). Two beans (emailNotifier, smsNotifier) match the type Notifier, so Spring cannot decide.

Fix 1: @Primary

@Component

@Primary

public class EmailNotifier implements Notifier { /* implementation */ }


Fix 2: 

@Service

public class AlertService {

final Notifier notifier;

public AlertService(@Qualifier("emailNotifier") Notifier notifier) {

this.notifier = notifier;

}

}

Q5. IoC: Bean Configuration

Violation: The code new AppConfig().dataSource() creates the object manually, bypassing the IoC container.

- A new, unmanaged HikariDataSource ( connection pool) is created on every run() call, leading to multiple instances and a resource leak.

- This approach bypasses the CGLIB proxy of @Configuration, the singleton scope, the lifecycle (init/destroy) and post-processing.

Fix: Let the container inject the bean.

@Service

public class ReportService {

final DataSource ds;

public ReportService(DataSource ds) {

this.ds = ds;

}

public void run() {

}

}

Q6. JPA: Entity Mapping

Errors

1. No @Id on id, which causes AnnotationException: No identifier specified for entity.

2. Missing semicolon after String email.

3. No @GeneratedValue for the auto-generated key.

4. No getters/setters, which are needed for access and serialization.

5. Missing imports (jakarta.persistence.*).

Fix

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





Q7. JPA: Repository

Errors

1. The class... Extends should be an interface, because Spring Data generates the implementation automatically.

2. JpaRepository<Student> is missing the ID type; it should be JpaRepository<Student, Long>.

3. FindByNameAndAge(String name) needs two parameters (one for each property).

4. I think Student does not have an age field → derived query fails with PropertyReferenceException; add age.

5. I think @Repository annotation is unnecessary on a Spring Data interface.

Fix

// add to Student: Integer age; + getter/setter

public interface StudentRepository extends JpaRepository<Student, Long> {

List<Student> findByNameAndAge(String name, Integer age);

}

Q8. JDBC

Problems

1. I think SQL injection occurs when we concatenate user input into a query, e.g., city = "' OR '1'='1".

2. I think Resource leak happens because Connection, Statement and ResultSet are never closed.

Fix 1: PreparedStatement + try-with-resources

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

Fix 2: JdbcTemplate

List<String> getNames(String city) {

return jdbcTemplate.queryForList(

"SELECT name FROM users WHERE city = ?", String.class, city);

}

Q9. REST API: Controller

Errors

1. I think @Controller is used of @RestController; return values are treated as view names, not written to the response body, causing template resolution error or 404 instead of JSON.

2. I think getUser(Long id) lacks @PathVariable, so id is bound as a request parameter of from /{id}; the id will be null.

3. I think create(User user) lacks @RequestBody, so JSON body is not deserialized; user is bound from form or query parameters, resulting in fields.

4. Practice: POST should return 201 Created.

Fix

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

Q10. REST API: HTTP Semantics and Error Handling

Problems

1. I think Optional handling is wrong: findById(id).get() throws NoSuchElementException, leading to 500 error when not found. Should return 404.

2. I think HTTP method/URI convention is wrong: POST /delete/{id} includes a verb in the URI. Uses the wrong method. Use DELETE /api/products/{id}.

3. I think status codes/response are wrong: returns deleted" with HTTP 200. Should return 204 No Content or 404 if resource does not exist.

Fix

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

ResponseEntity<Void> delete(@PathVariable Long id) {

if (!repo.existsById(id)) {

return ResponseEntity.notFound().build();

}

repo.deleteById(id);

return ResponseEntity.noContent().build(); }
}
