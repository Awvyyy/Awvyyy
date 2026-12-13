# Hi, I'm Mihhail

**Software engineer · Tallinn, Estonia**<br>
[LinkedIn](https://www.linkedin.com/in/mihhail-osipchik-733376358/) · [All repositories](https://github.com/Awvyyy?tab=repositories)

I build Java backends with Spring Boot and PostgreSQL. I'm especially interested in what happens when requests arrive at the same time or a client retries after a timeout.

## <img src="https://raw.githubusercontent.com/Awvyyy/seanss/main/frontend/public/favicon.svg" width="26" height="26" alt=""> Seanss · Tallinn cinema booking

[Try Seanss](https://seanss.eu/) · [Source code](https://github.com/Awvyyy/seanss) · [Architecture](https://github.com/Awvyyy/seanss/blob/main/docs/architecture.md)

I built a cinema booking demo in Estonian, English and Russian. Pick a screening, reserve seats for ten minutes and use a [test card](https://github.com/Awvyyy/seanss#accounts-and-test-data) to get a QR ticket. The React and TypeScript frontend talks to a Spring Boot API running on Java 25.

**What happens when four people pick the same seat?** A partial unique index in PostgreSQL allows only one active reservation per seat and screening. My [concurrency test](https://github.com/Awvyyy/seanss/blob/f7a90bcc68994084b0dc5feadfd88e0a699145a6/backend/src/test/java/ee/cinema/booking/BookingTest.java#L96-L138) starts four booking attempts together, then checks that exactly one succeeds and only one active reservation exists in the database.

## Experience

**Software Engineer · Eco Advice Kinnisvara**<br>
Oct 2026 – present · Contract<br>
Java development and API testing.

**Software Engineer Intern · RmIT**<br>
Jun – Sep 2026 · Information Technology Centre of the Ministry of Finance<br>
Built REST APIs with Spring Boot, PostgreSQL and Docker.

**Full Stack Engineer · Truck Center International Ltd**<br>
Dec 2025 – Feb 2026 · Contract<br>
Helped build internal Java tools for managing a truck parts catalog, customer records and orders.

## More backend projects

| Project | What I tested |
| --- | --- |
| [TuumBankMock](https://github.com/Awvyyy/TuumBankMock) | [Concurrent retries](https://github.com/Awvyyy/TuumBankMock/blob/main/src/test/java/org/example/tuumbankmock/TransactionIdempotencyIntegrationTest.java) with the same idempotency key produce a single withdrawal. |
| [Rootedz](https://github.com/Awvyyy/Rooted_API) | A [RabbitMQ consumer](https://github.com/Awvyyy/Rooted_API/blob/main/src/test/java/com/example/demo/messaging/idempotency/IdempotencyServiceTest.java) skips duplicate events and tracks retries after a failure. |
| [Marketplace API](https://github.com/Awvyyy/marketplaceAPI) | The [order service](https://github.com/Awvyyy/marketplaceAPI/blob/main/src/test/java/com/example/demo/service/OrderServiceTest.java) rejects invalid status changes and updates the seller’s balance when an order is complete. |

**Tools I use** · Java, Spring Boot, Spring Security, PostgreSQL, JPA, MyBatis, RabbitMQ, Docker, JUnit, Testcontainers and GitHub Actions.

**Languages** · Russian (native) · English (B2/C1) · Estonian (B1)
