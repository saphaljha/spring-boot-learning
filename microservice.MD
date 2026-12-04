# Spring Boot Microservices

## 1. What are Microservices?
**Microservices** is an architectural style where a large, complex application is broken down into a collection of small, autonomous, and loosely coupled services. Each service is responsible for a specific business capability, runs in its own process, and can be developed, deployed, and scaled independently.

### Real-World Example (E-Commerce Application)
Instead of building one giant e-commerce application, we split it into independent Spring Boot applications:
* **User Service:** Handles registration, login, and user profiles.
* **Product Service:** Manages product catalogs, pricing, and details.
* **Order Service:** Processes new orders and tracks order history.
* **Payment Service:** Handles UPI, card, and net-banking transactions.
* **Notification Service:** Sends order confirmation emails and SMS.

---

## 2. Monolithic vs. Microservices Architecture

| Feature | Monolithic Architecture | Microservices Architecture |
| :--- | :--- | :--- |
| **Structure** | Entire application resides in a single codebase. | Divided into multiple small, independent services. |
| **Database** | All modules share a single centralized database. | Each service has its own dedicated database (Database-per-Service pattern). |
| **Deployment** | A small change requires rebuilding and redeploying the entire app. | Only the modified service needs to be redeployed. |
| **Scalability** | Must scale the entire application together. | Individual services can be scaled independently based on traffic. |
| **Fault Isolation** | A bug or memory leak in one module can crash the whole app. | Failure in one service does not bring down the entire system. |
| **Setup & Workspace** | Single project running on a single port. | Separate Spring Boot projects (or multi-module projects) running on different ports. |

> **Note:** Combining multiple services into a single Spring Boot application running on one port makes it a **Monolith** (or Modular Monolith), not Microservices.

---

## 3. Core Components of Spring Boot & Spring Cloud

Building production-ready microservices requires **Spring Cloud**, which provides essential infrastructure tools:

1. **API Gateway (`Spring Cloud Gateway`):**
   * Acts as the single entry point for all client requests.
   * Routes incoming requests to the appropriate microservice and handles cross-cutting concerns like authentication, rate limiting, and logging.
2. **Service Registry & Discovery (`Netflix Eureka`):**
   * Acts like a phonebook for microservices.
   * Services register their dynamic IP addresses and ports with Eureka so they can find each other by service name (e.g., `PRODUCT-SERVICE`) rather than hardcoded URLs.
3. **Centralized Config Server (`Spring Cloud Config`):**
   * Manages `application.properties` / `application.yml` files for all microservices in one central location (such as a Git repository).
4. **Load Balancer (`Spring Cloud LoadBalancer`):**
   * Distributes incoming network traffic evenly across multiple instances of a microservice to prevent overload.
5. **Circuit Breaker (`Resilience4j`):**
   * Prevents cascading failures. If a downstream service (like Payment Service) is down, it stops sending repeated requests and returns a fallback response gracefully.

---

## 4. Inter-Service Communication

Microservices communicate with each other using two primary approaches:

### A. Synchronous Communication (Request-Response)
The calling service sends a request and waits for an immediate response (similar to a phone call).
* **REST APIs (HTTP/JSON):** Most common approach.
  * **OpenFeign (Feign Client):** Declarative REST client; developers only write a Java interface, and Spring handles the HTTP call automatically.
  * **RestClient / WebClient:** Modern Spring HTTP clients used for synchronous and reactive non-blocking calls (replacing older `RestTemplate`).
* **gRPC:** High-performance binary protocol developed by Google for ultra-fast internal service communication.

### B. Asynchronous Communication (Event-Driven)
The calling service sends a message to a **Message Broker** and continues its work without waiting for a response (similar to sending a message).
* **Tools:** **Apache Kafka**, **RabbitMQ**.
* **Example Flow:** `Order Service` publishes an `"OrderPlaced"` event to Kafka. `Notification Service` and `Inventory Service` consume this event asynchronously to send emails and update stock.

### Comparison: Synchronous vs. Asynchronous

| Aspect | Synchronous (REST / Feign) | Asynchronous (Kafka / RabbitMQ) |
| :--- | :--- | :--- |
| **Best Use Case** | When immediate data is required (e.g., fetching product price). | Background tasks (e.g., sending emails, generating invoices). |
| **Coupling** | Tighter temporal coupling; both services must be online. | Loose coupling; messages stay safely in the queue if a service is down. |
| **Latency** | Client waits until all downstream calls finish. | Client receives an immediate acknowledgment. |

---

## 5. Practical Code Example (Product & Order Service)

### Service 1: Product Service (`Port: 8081`)

**`application.properties`**
```properties
server.port=8081
spring.application.name=product-service
```

**`ProductController.java`**
```java
package com.example.productservice;

import org.springframework.web.bind.annotation.*;
import java.util.Map;

@RestController
@RequestMapping("/products")
public class ProductController {

    @GetMapping("/{id}")
    public Map<String, Object> getProduct(@PathVariable int id) {
        return Map.of(
            "id", id,
            "name", "iPhone 15",
            "price", 70000
        );
    }
}
```

### Service 2: Order Service (`Port: 8082`)

**`application.properties`**
```properties
server.port=8082
spring.application.name=order-service
```

**`OrderServiceApplication.java`**
```java
package com.example.orderservice;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Bean;
import org.springframework.web.client.RestTemplate;

@SpringBootApplication
public class OrderServiceApplication {

    public static void main(String[] args) {
        SpringApplication.run(OrderServiceApplication.class, args);
    }

    @Bean
    public RestTemplate restTemplate() {
        return new RestTemplate();
    }
}
```

**`OrderController.java`**
```java
package com.example.orderservice;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.*;
import org.springframework.web.client.RestTemplate;
import java.util.Map;

@RestController
@RequestMapping("/orders")
public class OrderController {

    @Autowired
    private RestTemplate restTemplate;

    @GetMapping("/place/{productId}")
    public Map<String, Object> placeOrder(@PathVariable int productId) {
        String productUrl = "http://localhost:8081/products/" + productId;
        Map product = restTemplate.getForObject(productUrl, Map.class);

        return Map.of(
            "orderId", 101,
            "status", "Order Placed Successfully!",
            "productDetails", product
        );
    }
}
```

### Testing the Flow
1. Start **Product Service** (`8081`) and **Order Service** (`8082`).
2. Send a `GET` request to `http://localhost:8082/orders/place/1`.
3. `Order Service` fetches product details from `Product Service` and returns the combined JSON response.

---

## 6. Key Advantages of Microservices
* **Independent Scaling:** Scale only high-traffic services without wasting server resources on low-traffic ones.
* **Technology Agnostic (Polyglot):** Different services can use different tech stacks (e.g., Java/Spring Boot for Orders, Python for AI recommendations).
* **Faster Development & CI/CD:** Small teams can own, test, and deploy their specific microservices independently.
