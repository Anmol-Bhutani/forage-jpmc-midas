# JPMorgan Chase — Midas Core (Forage Program)

![Java](https://img.shields.io/badge/Java-17-orange)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.2.5-green)
![Kafka](https://img.shields.io/badge/Apache%20Kafka-3.6.2-blue)
![JPA](https://img.shields.io/badge/JPA%2FHibernate-Persistence-red)

## 🏦 Project Overview
**Midas Core** is a robust financial transaction processing microservice designed as part of the JPMorgan Chase Advanced Software Engineering Program. It simulates a high-scale banking ledger system that handles money transfers between users using modern event-driven architecture.

## 🚀 Key Features
- **Event-Driven Processing**: Uses **Apache Kafka** to handle transaction requests asynchronously, mimicking real-world bank scale.
- **Microservices Integration**: Communicates with an external **Incentive API** to apply reward bonuses dynamically.
- **Data Persistence**: Uses **Spring Data JPA** with an H2 in-memory database to store User balances and Transaction audit logs.
- **RESTful Interface**: Provides endpoints to query user account balances in real-time.
- **Robust Logic**: Includes validation for transaction integrity (insufficient funds, invalid users, etc.) with graceful error handling.

## 🏗️ Architecture
The system consists of:
1. **TransactionListener**: The core Kafka consumer that processes incoming transaction events.
2. **DatabaseConduit**: A persistence layer for managing user records and transaction history.
3. **BalanceController**: A REST API for external balance queries.
4. **Incentive API**: An external service (provided via JAR) for calculating transaction rewards.

## 🛠️ Tech Stack
- **Backend**: Java 17, Spring Boot 3.2.5
- **Messaging**: Apache Kafka (Spring Kafka)
- **Database**: H2 (In-memory), Hibernate/JPA
- **Testing**: JUnit 5, Embedded Kafka, RestTemplate

## 📋 Task Progression
1. **Task 1**: Application Bootstrapping and Environment Setup.
2. **Task 2**: Kafka Listener implementation and Message Observation.
3. **Task 3**: Core Transaction Processing and Balance Management.
4. **Task 4**: Integration with the External Incentive Service.
5. **Task 5**: REST API Development for Balance Queries.

## 🚦 How to Run
1. **Prerequisites**: Ensure you have Java 17 and Maven installed.
2. **Run the Incentive API**:
   ```bash
   java -jar services/transaction-incentive-api.jar
   ```
3. **Run Midas Core**:
   ```bash
   ./mvnw spring-boot:run
   ```
4. **Verify**: Use the included tests or call the REST endpoint:
   ```bash
   curl "http://localhost:33400/balance?userId=1"
   ```

---
*Created as part of the JPMorgan Chase & Co. Advanced Software Engineering Forage Virtual Internship.*
