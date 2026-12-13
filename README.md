![Mihhail · Java Software Engineer · Tallinn, Estonia](assets/tallinn.svg)

[LinkedIn](https://www.linkedin.com/in/mihhail-osipchik-733376358/) · [Live demo](https://seanss.eu/) · [Experience](#experience) · [AI workflow](#how-i-use-ai) · [All repositories](https://github.com/Awvyyy?tab=repositories)

I build Java backends with Spring Boot and PostgreSQL. I focus on how APIs handle concurrent requests, retries and failures across services.

## Featured projects

<table>
<tr>
<td width="50%" valign="top">
<a href="https://seanss.eu/"><img src="https://raw.githubusercontent.com/Awvyyy/seanss/main/docs/images/hero.jpg" width="100%" alt="Seanss showtimes and seat selection on desktop and mobile"></a>
<h3><a href="https://github.com/Awvyyy/seanss">Seanss</a> · Cinema booking</h3>

Browse Tallinn screenings, choose seats and get a QR ticket in Estonian, English or Russian. Checkout uses [test cards](https://github.com/Awvyyy/seanss#accounts-and-test-data).

**Four buyers, one seat.** A PostgreSQL partial unique index prevents double booking. My [concurrency test](https://github.com/Awvyyy/seanss/blob/f7a90bcc68994084b0dc5feadfd88e0a699145a6/backend/src/test/java/ee/cinema/booking/BookingTest.java#L96-L138) starts four requests together and checks that exactly one active reservation is stored.

[Try Seanss](https://seanss.eu/) · [Architecture](https://github.com/Awvyyy/seanss/blob/main/docs/architecture.md)

<a href="https://github.com/Awvyyy/seanss/actions/workflows/ci.yml"><img src="https://github.com/Awvyyy/seanss/actions/workflows/ci.yml/badge.svg?branch=main" alt="seanss CI"></a>
</td>
<td width="50%" valign="top">
<a href="https://github.com/Awvyyy/Rootedz"><img src="https://raw.githubusercontent.com/Awvyyy/Rootedz/main/docs/images/feed.png" width="100%" alt="Rootedz community feed with a discussion about photography in Tallinn"></a>
<h3><a href="https://github.com/Awvyyy/Rootedz">Rootedz</a> · Community forum</h3>

Start a community, publish a post and mark helpful replies. The React frontend talks to a Spring Boot API.

**What if RabbitMQ goes offline?** I store events in PostgreSQL alongside the changes that triggered them. The publisher retries delivery, and the [email consumer](https://github.com/Awvyyy/Rootedz/blob/main/src/test/java/com/example/demo/messaging/idempotency/IdempotencyServiceTest.java) checks for duplicates.

[Screenshots](https://github.com/Awvyyy/Rootedz#readme) · [Event delivery](https://github.com/Awvyyy/Rootedz#event-delivery)

<a href="https://github.com/Awvyyy/Rootedz/actions/workflows/ci.yml"><img src="https://github.com/Awvyyy/Rootedz/actions/workflows/ci.yml/badge.svg?branch=main" alt="Rootedz CI"></a>
</td>
</tr>
</table>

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

## How I use AI

I use AI coding agents to trace unfamiliar code, plan changes and investigate failing tests. I connect agents to development tools through the **Model Context Protocol (MCP)** and use **Skills** to give them repeatable workflows for code review, testing and documentation.

For a booking change, I ask the agent to follow a request from the controller to the database and identify where two buyers could race. I then review the diff and verify the outcome with a concurrency test that checks the stored rows.

## More backend work

| Project | A test worth reading | CI |
| --- | --- | --- |
| [TuumBankMock](https://github.com/Awvyyy/TuumBankMock) | [Concurrent retries](https://github.com/Awvyyy/TuumBankMock/blob/main/src/test/java/org/example/tuumbankmock/TransactionIdempotencyIntegrationTest.java) with the same idempotency key produce a single withdrawal. [Design notes](https://github.com/Awvyyy/TuumBankMock/blob/main/Thoughts.md) | [![CI](https://github.com/Awvyyy/TuumBankMock/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Awvyyy/TuumBankMock/actions/workflows/ci.yml) |
| [Marketplace API](https://github.com/Awvyyy/marketplaceAPI) | [Completing an order](https://github.com/Awvyyy/marketplaceAPI/blob/main/src/test/java/com/example/demo/service/OrderServiceTest.java) credits the seller and refunds any outstanding listing deposit. | [![CI](https://github.com/Awvyyy/marketplaceAPI/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Awvyyy/marketplaceAPI/actions/workflows/ci.yml) |

## Tools I use

<img src="https://raw.githubusercontent.com/devicons/devicon/v2.18.0/icons/java/java-original.svg" alt="Java" title="Java" height="31" width="31"> &nbsp; <img src="https://raw.githubusercontent.com/devicons/devicon/v2.18.0/icons/spring/spring-original.svg" alt="Spring" title="Spring" height="31" width="31"> &nbsp; <img src="https://raw.githubusercontent.com/devicons/devicon/v2.18.0/icons/postgresql/postgresql-original.svg" alt="PostgreSQL" title="PostgreSQL" height="31" width="31"> &nbsp; <img src="https://raw.githubusercontent.com/devicons/devicon/v2.18.0/icons/rabbitmq/rabbitmq-original.svg" alt="RabbitMQ" title="RabbitMQ" height="31" width="31"> &nbsp; <img src="https://raw.githubusercontent.com/devicons/devicon/v2.18.0/icons/docker/docker-original.svg" alt="Docker" title="Docker" height="31" width="31"> &nbsp; <img src="https://raw.githubusercontent.com/devicons/devicon/v2.18.0/icons/junit/junit-original.svg" alt="JUnit" title="JUnit" height="31" width="31"> &nbsp; <img src="https://raw.githubusercontent.com/devicons/devicon/v2.18.0/icons/react/react-original.svg" alt="React" title="React" height="31" width="31"> &nbsp; <img src="https://raw.githubusercontent.com/devicons/devicon/v2.18.0/icons/typescript/typescript-original.svg" alt="TypeScript" title="TypeScript" height="31" width="31">

Java · Spring Boot · Spring Security · PostgreSQL · JPA · MyBatis · RabbitMQ · Docker · JUnit · Testcontainers · GitHub Actions · React · TypeScript

**Languages** &nbsp; Russian (native) · English (B2/C1) · Estonian (B1)
