# Dash Drive — Backend API

RESTful backend service for **Dash Drive**, a full-stack Taxi and Cab Service Booking Platform engineered with Java 21, Spring Boot 4.0.3, Hibernate/JPA, and MySQL. Developed for the **SE1020 — Object-Oriented Programming** module (Year 1, Semester 2) at SLIIT Matara Center (**Group 23**, Batch `MTR-Y1S2-WD023`).

- **Frontend Repository:** [sliit-y1s2-oop-taxi-booking-frontend](https://github.com/Ravindukavi/sliit-y1s2-oop-taxi-booking-frontend)
- **Backend Repository:** [sliit-y1s2-oop-taxi-booking-backend](https://github.com/Ravindukavi/sliit-y1s2-oop-taxi-booking-backend)

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Core Modules & OOP Design](#core-modules--oop-design)
- [REST API Reference](#rest-api-reference)
- [Domain Enums](#domain-enums)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Configuration](#configuration)
- [Getting Started](#getting-started)
- [Testing](#testing)
- [Troubleshooting](#troubleshooting)
- [Security & Production Hardening Notes](#security--production-hardening-notes)
- [Team & Academic Context](#team--academic-context)

## Overview

Dash Drive coordinates end-to-end ride-hailing operations across three dedicated user roles: **Passengers**, **Drivers**, and **Super Administrators**. The backend exposes 35 RESTful API endpoints across six domain modules and models core business behavior—role profiles, ride dispatch timing, vehicle capacity, surge pricing, payment surcharges, and feedback/safety assessment handling—through Abstraction, Encapsulation, Inheritance, and Polymorphism.

## Architecture

The service follows a standard layered Spring Boot architecture under the base package `com.taxi_booking.taxi_booking_backend` (Maven artifact `com.taxi-booking:taxi-booking-backend:0.0.1-SNAPSHOT`).

```text
+-----------------------------------+
|   React / Vite Frontend Client    |
|     (HTTP / JSON, Port 5173)      |
+-----------------+-----------------+
                  |
                  v
+-----------------------------------+
|         Controller Layer          |
|    (@RestController, 6 APIs)      |
+-----------------+-----------------+
                  |
                  v
+-----------------------------------+
|           Service Layer           |
|   (@Service, OOP Business Rules)  |
+-----------------+-----------------+
                  |
                  v
+-----------------------------------+
|         Repository Layer          |
|        (Spring Data JPA)          |
+-----------------+-----------------+
                  |
                  v
+-----------------------------------+
|          MySQL Database           |
|           (taxi_db_v2)            |
+-----------------------------------+
```

## Tech Stack

| Layer | Technology | Version / Details |
| :--- | :--- | :--- |
| Language | Java | 21 (`source` & `target`) |
| Framework | Spring Boot | 4.0.3 (`spring-boot-starter-webmvc`, `spring-boot-starter-data-jpa`) |
| ORM / Bytecode | Hibernate / JPA & Byte Buddy | Byte Buddy `1.15.1` |
| Database | MySQL | `mysql-connector-j` (runtime scope) |
| Boilerplate Tooling | Lombok | Optional dependency, configured as Maven annotation processor |
| Testing | Spring Boot Starter Test | `spring-boot-starter-test` (test scope) |
| Build Tool | Apache Maven | Maven Wrapper `3.3.4` (`mvnw` / `mvnw.cmd`) |
| Version Control | Git & GitHub | Multi-branch team workflow |

## Core Modules & OOP Design

| Module | Layer Components | Domain Entities & OOP Highlights |
| :--- | :--- | :--- |
| User & Admin Management | `UserController`, `UserService`, `UserRepository`, `UserDto` | `User` base class extended by `Customer`, `Driver`, and `SuperAdmin`; role-based workflows, driver verification (`DriverStatus`), and polymorphic `getProfileDetails()`. |
| Booking & Dispatch Management | `BookingController`, `BookingService`, `BookingRepository`, `BookingDto` | `TaxiBooking` base class extended by `InstantRide` (0-min buffer) and `ScheduledRide` (30-min buffer) via `calculateDispatchBufferMinutes()`; trip lifecycle tracking (`BookingStatus`). |
| Vehicle & Fleet Management | `VehicleController`, `VehicleService`, `VehicleRepository`, `VehicleDto` | `Vehicle` hierarchy (`Bike`, `ThreeWheeler`, `MiniCar`, `Sedan`, `Van`) with `CarType`, `FuelType`, and `VehicleStatus` enums, encapsulated fleet attributes, and polymorphic `getPassengerCapacity()`. |
| Pricing & Fare Configuration | `PricingController`, `PricingService`, `FareConfigurationRepository` | Strategy-pattern fare configuration via `FareConfiguration`, `StandardPricing`, and `PeakHourPricing` (1.5x surge multiplier) using `computeTotalTripFare()`. Uses `FareConfiguration` directly in controller requests/responses. |
| Payment & Billing Management | `PaymentController`, `PaymentService`, `PaymentRepository`, `PaymentDto` | Invoice settlement, revenue ledger tracking, refunds, and `PaymentStatus`; `Payment` extended by `CashPayment` and `CardPayment` (2% digital surcharge via `calculateFinalTotal()`). |
| Review & Safety Assessment | `AssessmentController`, `AssessmentService`, `AssessmentRepository`, `AssessmentDto` | Abstract `DriverAssessment` base class with encapsulated state (`driverId`, `comments`, `status`), `ReviewStatus` enum, and polymorphic `processAssessment()` differentiating `StandardReview` (star ratings) from `SafetyReport` (flagging drivers for admin investigation). |

## REST API Reference

Base URL (default Spring Boot configuration): `http://localhost:8080`. All controllers currently enable CORS via `@CrossOrigin(origins = "*")`. Request bodies use `application/json`.

### Users & Administration (`/api/users`)

| Method | Endpoint | Parameters / Request Body | Response |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/users/register` | Body: `UserDto` | `200 OK` — `User` |
| `POST` | `/api/users/login` | Query: `email` (`String`), `password` (`String`) | `200 OK` — `User`; `401 Unauthorized` — error message |
| `GET` | `/api/users/{id}` | Path: `id` (`Long`) | `200 OK` — `User` |
| `GET` | `/api/users/admin/pending-drivers` | None | `200 OK` — `List<User>` |
| `PUT` | `/api/users/{id}/phone` | Path: `id` (`Long`), Query: `phoneNumber` (`String`) | `200 OK` — `User` |
| `PUT` | `/api/users/admin/driver/{id}/status` | Path: `id` (`Long`), Query: `status` (`DriverStatus`) | `200 OK` — `User` |
| `DELETE` | `/api/users/admin/driver/{id}` | Path: `id` (`Long`) | `200 OK` — confirmation message |
| `GET` | `/api/users/{id}/profile-summary` | Path: `id` (`Long`) | `200 OK` — `String` (`user.getProfileDetails()`) |

### Bookings & Dispatch (`/api/bookings`)

| Method | Endpoint | Parameters / Request Body | Response |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/bookings/request` | Body: `BookingDto` | `200 OK` — `TaxiBooking` |
| `GET` | `/api/bookings/passenger/{passengerId}` | Path: `passengerId` (`Long`) | `200 OK` — `List<TaxiBooking>` |
| `GET` | `/api/bookings/available` | None | `200 OK` — `List<TaxiBooking>` |
| `PUT` | `/api/bookings/{id}/status` | Path: `id` (`Long`), Query: `status` (`BookingStatus`) | `200 OK` — `TaxiBooking` |
| `DELETE` | `/api/bookings/{id}` | Path: `id` (`Long`) | `200 OK` — confirmation message |

### Vehicles & Fleet (`/api/vehicles`)

| Method | Endpoint | Parameters / Request Body | Response |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/vehicles/add` | Body: `VehicleDto` | `200 OK` — `Vehicle`; `403 Forbidden` — error message |
| `GET` | `/api/vehicles/driver/{driverId}` | Path: `driverId` (`Long`) | `200 OK` — `List<Vehicle>` |
| `PUT` | `/api/vehicles/{id}/status` | Path: `id` (`Long`), Query: `status` (`VehicleStatus`) | `200 OK` — `Vehicle` |
| `DELETE` | `/api/vehicles/{id}` | Path: `id` (`Long`) | `200 OK` — confirmation message |

### Pricing & Fare Configuration (`/api/pricing`)

| Method | Endpoint | Parameters / Request Body | Response |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/pricing/create` | Body: `FareConfiguration` | `200 OK` — `FareConfiguration` |
| `GET` | `/api/pricing/all` | None | `200 OK` — `List<FareConfiguration>` |
| `PUT` | `/api/pricing/update/{id}` | Path: `id` (`Long`), Optional Query: `newBase` (`Double`), `newPerKm` (`Double`) | `200 OK` — `FareConfiguration` |
| `DELETE` | `/api/pricing/delete/{id}` | Path: `id` (`Long`) | `200 OK` — confirmation message |
| `GET` | `/api/pricing/estimate` | Query: `vehicleType` (`String`), `distance` (`Double`), `isPeak` (`boolean`) | `200 OK` — `Double` |

### Payments & Billing (`/api/payments`)

| Method | Endpoint | Parameters / Request Body | Response |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/payments/record` | Body: `PaymentDto` | `200 OK` — `Payment` |
| `GET` | `/api/payments/history/{customerId}` | Path: `customerId` (`Long`) | `200 OK` — `List<Payment>` |
| `GET` | `/api/payments/admin/all` | None | `200 OK` — `List<Payment>` |
| `PUT` | `/api/payments/admin/{id}/refund` | Path: `id` (`Long`) | `200 OK` — `Payment` |
| `DELETE` | `/api/payments/admin/{id}/void` | Path: `id` (`Long`) | `200 OK` — confirmation message |

### Review & Safety Assessments (`/api/assessments`)

| Method | Endpoint | Parameters / Request Body | Response |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/assessments/submit` | Body: `AssessmentDto` | `200 OK` — `DriverAssessment` |
| `GET` | `/api/assessments/driver/{driverId}` | Path: `driverId` (`Long`) | `200 OK` — `List<DriverAssessment>` |
| `GET` | `/api/assessments/passenger/{passengerId}` | Path: `passengerId` (`Long`) | `200 OK` — `List<DriverAssessment>` |
| `GET` | `/api/assessments/admin/all` | None | `200 OK` — `List<DriverAssessment>` |
| `PUT` | `/api/assessments/edit/{id}` | Path: `id` (`Long`), Body: `AssessmentDto` | `200 OK` — `DriverAssessment` |
| `PUT` | `/api/assessments/admin/{id}/visibility` | Path: `id` (`Long`), Query: `status` (`ReviewStatus`) | `200 OK` — `DriverAssessment` |
| `DELETE` | `/api/assessments/admin/{id}` | Path: `id` (`Long`) | `200 OK` — confirmation message |
| `GET` | `/api/assessments/{id}/trigger-rule` | Path: `id` (`Long`) | `200 OK` — `String` (`assessment.processAssessment()`) |

## Domain Enums

Located in `src/main/java/com/taxi_booking/taxi_booking_backend/entity/enums/`:

- `BookingStatus`
- `CarType`
- `DriverStatus`
- `FuelType`
- `PaymentStatus`
- `ReviewStatus`
- `VehicleStatus`

## Project Structure

```text
sliit-y1s2-oop-taxi-booking-backend/
├── src/
│   ├── main/
│   │   ├── java/com/taxi_booking/taxi_booking_backend/
│   │   │   ├── TaxiBookingBackendApplication.java
│   │   │   ├── controller/
│   │   │   │   ├── AssessmentController.java
│   │   │   │   ├── BookingController.java
│   │   │   │   ├── PaymentController.java
│   │   │   │   ├── PricingController.java
│   │   │   │   ├── UserController.java
│   │   │   │   └── VehicleController.java
│   │   │   ├── dto/
│   │   │   │   ├── AssessmentDto.java
│   │   │   │   ├── BookingDto.java
│   │   │   │   ├── PaymentDto.java
│   │   │   │   ├── UserDto.java
│   │   │   │   └── VehicleDto.java
│   │   │   ├── entity/
│   │   │   │   ├── Bike.java, MiniCar.java, Sedan.java, ThreeWheeler.java, Van.java, Vehicle.java
│   │   │   │   ├── CardPayment.java, CashPayment.java, Payment.java
│   │   │   │   ├── Customer.java, Driver.java, SuperAdmin.java, User.java
│   │   │   │   ├── DriverAssessment.java, SafetyReport.java, StandardReview.java
│   │   │   │   ├── FareConfiguration.java, PeakHourPricing.java, StandardPricing.java
│   │   │   │   ├── InstantRide.java, ScheduledRide.java, TaxiBooking.java
│   │   │   │   └── enums/
│   │   │   │       ├── BookingStatus.java
│   │   │   │       ├── CarType.java
│   │   │   │       ├── DriverStatus.java
│   │   │   │       ├── FuelType.java
│   │   │   │       ├── PaymentStatus.java
│   │   │   │       ├── ReviewStatus.java
│   │   │   │       └── VehicleStatus.java
│   │   │   ├── repository/
│   │   │   │   ├── AssessmentRepository.java
│   │   │   │   ├── BookingRepository.java
│   │   │   │   ├── FareConfigurationRepository.java
│   │   │   │   ├── PaymentRepository.java
│   │   │   │   ├── UserRepository.java
│   │   │   │   └── VehicleRepository.java
│   │   │   └── service/
│   │   │       ├── AssessmentService.java
│   │   │       ├── BookingService.java
│   │   │       ├── PaymentService.java
│   │   │       ├── PricingService.java
│   │   │       ├── UserService.java
│   │   │       └── VehicleService.java
│   │   └── resources/
│   │       ├── application.properties
│   │       └── application.yaml
│   └── test/
│       └── java/com/taxi_booking/taxi_booking_backend/
│           └── TaxiBookingBackendApplicationTests.java
├── .gitignore
├── mvnw
├── mvnw.cmd
├── pom.xml
└── README.md
```

## Prerequisites

- **JDK 21** (configured on `PATH` / `JAVA_HOME`)
- **MySQL Server** listening on `localhost:3306` (e.g., standalone MySQL or XAMPP)
- **Git**
- **IntelliJ IDEA** (optional, for running from an IDE)

## Configuration

Database connection and JPA settings are defined in `src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/taxi_db_v2?createDatabaseIfNotExist=true
spring.datasource.username=root
spring.datasource.password=
spring.jpa.hibernate.ddl-auto=update
```

Application identity is defined in `src/main/resources/application.yaml`:

```yaml
spring:
  application:
    name: taxi-booking-backend
```

Because `createDatabaseIfNotExist=true` and `spring.jpa.hibernate.ddl-auto=update` are enabled, the `taxi_db_v2` schema and tables are typically created and synchronized automatically on startup. If your local MySQL server uses a different user, port, or non-empty password, update `application.properties` locally without committing personal credentials.

## Getting Started

1. **Clone the repository**

   ```bash
   git clone https://github.com/Ravindukavi/sliit-y1s2-oop-taxi-booking-backend.git
   cd sliit-y1s2-oop-taxi-booking-backend
   ```

2. **Start MySQL**

   Start your local MySQL service (for example, MySQL in XAMPP Control Panel) and confirm credentials match `src/main/resources/application.properties`.

3. **Run the application**

   - **Windows (Command Prompt / PowerShell):**

     ```bash
     mvnw.cmd spring-boot:run
     ```

   - **macOS / Linux:**

     ```bash
     ./mvnw spring-boot:run
     ```

   - **IDE Alternative:** Open the project in IntelliJ IDEA, let Maven import dependencies (with Lombok annotation processing enabled), and run `TaxiBookingBackendApplication`.

4. **Verify the server**

   By default, Spring Boot starts on `http://localhost:8080`. You can smoke-test a read endpoint such as `GET http://localhost:8080/api/pricing/all` or `GET http://localhost:8080/api/bookings/available`.

## Testing

Run the Maven test suite using the included wrapper:

- **Windows:** `mvnw.cmd test`
- **macOS / Linux:** `./mvnw test`

## Troubleshooting

- **MySQL Access Denied / Connection Refused:** Confirm MySQL is running on port `3306` and update `spring.datasource.username` / `spring.datasource.password` if your installation does not use `root` with an empty password.
- **Unsupported Java Version / `JAVA_HOME` Error:** Ensure JDK 21 is installed and referenced by `JAVA_HOME`.
- **Port `8080` Already in Use:** Stop the conflicting process or pass `--server.port=8081` when launching (and update the frontend API URL accordingly).

## Security & Production Hardening Notes

This repository is scoped as a Year 1 academic application. Before deploying to a production environment, consider the following hardening steps:

- **CORS Policy:** All controllers currently declare `@CrossOrigin(origins = "*")` for local development; restrict allowed origins to the deployed frontend domain.
- **Authentication & Authorization:** `spring-boot-starter-security` is not currently configured, so administrative routes (e.g., `/api/*/admin/**`) lack server-side authorization enforcement. Integrate Spring Security with JWT or session-based auth.
- **Credential Handling:** `POST /api/users/login` currently accepts `email` and `password` as query parameters (`@RequestParam`). Move login credentials to a JSON request body over HTTPS and store hashed passwords (e.g., BCrypt).
- **Externalized Secrets:** Replace local default database credentials in `application.properties` with environment variables or environment-specific Spring profiles.

## Team & Academic Context

- **Institution:** Sri Lanka Institute of Information Technology (SLIIT) — Matara Center
- **Program:** B.Sc. (Hons) in Information Technology
- **Module:** SE1020 — Object-Oriented Programming (February 2026 – May 2026)
- **Group:** Group 23 (`MTR-Y1S2-WD023`)

| Student ID | Name | Assigned Module |
| :--- | :--- | :--- |
| IT25103903 | Paramananda S.B. | User & Admin Management |
| IT25103900 | Wickramasinghe R. K. | Booking & Dispatch Management |
| IT25103896 | Dhananjaya D.L.J. | Vehicle & Fleet Management |
| IT25103897 | Dewmini N.V.C. | Payment & Billing Management |
| IT25103899 | Dilasha J.A. | Pricing & Fare Configuration |
| IT25103898 | Sachinthya K.N.G.T | Review & Safety Assessment |
