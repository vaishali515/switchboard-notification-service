# 🔔 Switchboard — Notification Service

Pure event consumer — no HTTP endpoints exposed to clients. Listens on three Kafka topics and sends transactional emails via AWS SES or Gmail SMTP. Thymeleaf templates keep HTML email markup out of business logic. Switching email providers requires only a config change.

`Java 17` `Spring Boot 3.5.6` `Apache Kafka` `AWS SES` `Gmail SMTP` `Thymeleaf`

## Architecture

```mermaid
graph LR
    Auth["Auth Service"] -->|3 event types| Kafka["Apache Kafka"]
    Kafka -->|otp-notification| NS["Notification Service"]
    Kafka -->|user-created| NS
    Kafka -->|onboarding| NS
    NS --> SES["AWS SES or Gmail"]
    SES --> User["👤 User inbox"]
```

## Kafka Topics
| Topic | Event | Email Sent |
|---|---|---|
| `otp-notification` | `OTPNotificationEvent` | Login OTP |
| `user-created` | `UserCreatedEvent` | Account confirmation |
| `onboarding` | `OnboardingEvent` | Welcome email |

## Key Decisions
| Decision | Choice | Why |
|---|---|---|
| Integration | Kafka consumer only | Zero coupling to auth service; retryable on failure |
| Email provider | SES / Gmail (switchable) | `NotificationSender` interface, swap via config |
| Templating | Thymeleaf | Clean HTML emails without inline string building |

## Running
```bash
./mvnw spring-boot:run
# Needs: Kafka, AWS credentials (SES) or Gmail SMTP config
# Depends on: service-discovery :8761, config-server :8888
```
