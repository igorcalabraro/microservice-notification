# 📧 Notification Microservice

A lightweight Spring Boot microservice responsible for handling notification requests in a distributed microservices architecture. Currently implements console logging with extensibility for email, SMS, and push notifications.

## 🚀 Overview

The Notification Microservice provides a simple REST API endpoint to receive and process notification requests from other microservices. It's designed to be the central hub for all notification-related operations, enabling other services to delegate notification responsibilities through a clean, decoupled interface.

## ✨ Features

- **REST API**: Simple endpoint to receive notification requests
- **Service Discovery**: Integrates with Eureka for service registration and discovery
- **Centralized Configuration**: Uses Spring Cloud Config Server for configuration management
- **Lightweight**: Minimal dependencies for fast startup and low resource consumption
- **Extensible**: Ready to integrate email providers, SMS gateways, or push notification services
- **Microservices Ready**: Built with Spring Cloud for seamless integration

## 🏗️ Architecture

This microservice is part of a distributed system and communicates with:

- **Config Server** (`service-main`): Centralized configuration management
- **Eureka Server** (`service-main`): Service discovery and registration
- **Tasks Service** (`service-tasks`): Receives notification requests for due tasks

## 🛠️ Tech Stack

- **Java 21**
- **Spring Boot 3.5.7**
- **Spring Cloud 2025.0.0**
- **Spring Web** - REST API
- **OpenFeign** - Declarative REST client support
- **Netflix Eureka Client** - Service discovery
- **Maven** - Build and dependency management

## 📦 Dependencies

Key dependencies include:

- `spring-boot-starter-web` - REST API support
- `spring-cloud-starter-config` - Config server client
- `spring-cloud-starter-netflix-eureka-client` - Service discovery
- `spring-cloud-starter-openfeign` - Feign HTTP client support

## 🔧 Configuration

### Application Properties

The service runs on port **8082** and connects to:

- **Config Server**: `http://service-main:8888/config`
- **Eureka Server**: `http://service-main:8888/eureka`

### Environment Variables

The service can be configured through Spring Cloud Config Server. Check the `service-notification.properties` file in the config server repository.

## 🚦 API Endpoints

### Send Notification

```http
POST /notification
Content-Type: application/json

{
  "message": "Your task 'Complete project documentation' is due soon!",
  "email": "user@example.com"
}
```

**Response:**
```http
HTTP/1.1 200 OK
```

**Current Behavior:**
- Logs the notification message to the console
- Returns HTTP 200 OK status

**Console Output:**
```
Your task 'Complete project documentation' is due soon!
```

## 🏃 Running the Service

### Prerequisites

- Java 21 or higher
- Maven 3.6+
- Running Config Server (service-main)
- Running Eureka Server (service-main)

### Local Development

```bash
# Build the project
mvn clean install

# Run the application
mvn spring-boot:run
```

### Docker

```bash
# Build Docker image
docker build -t service-notification .

# Run container
docker run -p 8082:8082 service-notification
```

### Docker Compose

If using the project's docker-compose setup:

```bash
docker-compose up service-notification
```

## 📁 Project Structure

```
service.notification/
├── src/
│   ├── main/
│   │   ├── java/com/igorcalabraro/service/notification/
│   │   │   ├── Application.java              # Main application class
│   │   │   ├── NotificationController.java   # REST controller
│   │   │   └── NotificationRequest.java      # DTO record
│   │   └── resources/
│   │       └── application.properties         # Configuration
│   └── test/
├── Dockerfile                                 # Docker configuration
└── pom.xml                                    # Maven configuration
```

## 🔄 Service Communication Flow

1. **Request Received**: Another microservice (e.g., Tasks Service) calls the POST /notification endpoint
2. **Processing**: The notification request is received with message and email
3. **Action**: Currently logs the message to console (ready for extension)
4. **Response**: Returns HTTP 200 OK to confirm receipt

## 🔐 Service Discovery

The service registers itself with Eureka Server as `service-notification` and can be discovered by other microservices (like `service-tasks`) for inter-service communication.

## 📝 Data Model

### NotificationRequest

Java Record that encapsulates notification data:

```java
public record NotificationRequest(String message, String email) {}
```

**Fields:**
- `message` (String): The notification message content
- `email` (String): The recipient's email address

## 🐛 Health Check

The service provides Spring Boot Actuator endpoints (if enabled) for monitoring and health checks.

## 🚀 Future Enhancements

- [ ] **Email Integration**: Integrate with SMTP or email service providers (SendGrid, AWS SES, Mailgun)
- [ ] **SMS Notifications**: Add SMS gateway integration (Twilio, AWS SNS)
- [ ] **Push Notifications**: Mobile and web push notifications
- [ ] **Notification Templates**: Template engine for customizable messages
- [ ] **Notification History**: Store notification logs in database
- [ ] **Retry Mechanism**: Failed notification retry logic with exponential backoff
- [ ] **Rate Limiting**: Prevent notification spam
- [ ] **Multiple Channels**: Support for different notification channels (email, SMS, push)
- [ ] **Notification Preferences**: User preference management
- [ ] **Async Processing**: Queue-based notification processing (RabbitMQ, Kafka)
- [ ] **Delivery Status**: Track notification delivery status
- [ ] **Metrics**: Monitoring with Micrometer and Prometheus

## 💡 Integration Examples

### From Tasks Service (Feign Client)

```java
@FeignClient(name = "service-notification")
public interface NotificationClient {
    @PostMapping("/notification")
    void sendNotification(@RequestBody NotificationRequest request);
}
```

### From Any Service (RestTemplate)

```java
RestTemplate restTemplate = new RestTemplate();
NotificationRequest request = new NotificationRequest(
    "Your task is due!",
    "user@example.com"
);
restTemplate.postForEntity(
    "http://service-notification:8082/notification",
    request,
    Void.class
);
```

## 🔒 Security Considerations

For production deployment, consider:

- Add authentication/authorization (Spring Security, OAuth2)
- Validate email addresses
- Implement rate limiting
- Use HTTPS/TLS
- Sanitize message content
- Add API gateway for external access

## 📊 Monitoring

Monitor the service using:

- Eureka Dashboard: Service registration status
- Spring Boot Actuator: Health, metrics, and info endpoints
- Application logs: Console output for debugging

## 📄 License

This project is part of a Spring Boot microservices demonstration.

## 👤 Author

Igor Calabraro

## 🤝 Related Services

- [service.main](../service.main) - Config Server & Eureka Server
- [service.tasks](../service.tasks) - Tasks Management Service

---

Built with ☕ and Spring Boot

