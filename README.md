![Mihhail · Java & Full-Stack Engineer · Tallinn, Estonia](assets/header.webp)

[LinkedIn](https://www.linkedin.com/in/mihhail-osipchik/) · Live demos: [Seanss](https://seanss.eu/) and [Rootedz](https://rootedz.eu/) · [Experience](#experience) · [AI workflow](#how-i-use-ai) · [All repositories](https://github.com/Awvyyy?tab=repositories)

I build full-stack applications with Java, Spring Boot, PostgreSQL and React. I’m particularly interested in database migrations, concurrent requests and what happens when a service goes offline.

## Featured projects

<table>
<tr>
<td width="50%" valign="top">
<a href="https://seanss.eu/"><img src="https://raw.githubusercontent.com/Awvyyy/seanss/main/docs/images/hero.jpg" width="100%" alt="Seanss showtimes and seat selection on desktop and mobile"></a>
<h3><a href="https://github.com/Awvyyy/seanss">Seanss</a> · Cinema booking</h3>

Book a seat in Tallinn and get a QR ticket. The demo supports three languages and uses [test cards](https://github.com/Awvyyy/seanss#accounts-and-test-data).

**Four buyers, one seat.** A partial unique index in PostgreSQL prevents double booking. My [concurrency test](https://github.com/Awvyyy/seanss/blob/f7a90bcc68994084b0dc5feadfd88e0a699145a6/backend/src/test/java/ee/cinema/booking/BookingTest.java#L96-L138) checks that only one buyer gets the seat.

</td>
<td width="50%" valign="top">
<a href="https://rootedz.eu/"><img src="https://raw.githubusercontent.com/Awvyyy/Rootedz/main/docs/images/hero.jpg" width="100%" alt="A Rootedz discussion on desktop next to the feed and a reply thread on phones"></a>
<h3><a href="https://github.com/Awvyyy/Rootedz">Rootedz</a> · Community forum</h3>

A React and Spring Boot forum where members create communities and mark helpful replies. Anyone can read it, and posting needs a confirmed email.

**RabbitMQ offline?** A PostgreSQL outbox keeps events for retry. A [real broker test](https://github.com/Awvyyy/Rootedz/blob/main/src/test/java/com/example/demo/messaging/RabbitDeliveryTest.java) checks retries and dead-letter delivery.

</td>
</tr>
<tr>
<td valign="top">

[Try Seanss](https://seanss.eu/) · [Architecture](https://github.com/Awvyyy/seanss/blob/main/docs/architecture.md)

<a href="https://github.com/Awvyyy/seanss/actions/workflows/ci.yml"><img src="https://github.com/Awvyyy/seanss/actions/workflows/ci.yml/badge.svg?branch=main" alt="seanss CI"></a>

</td>
<td valign="top">

[Try Rootedz](https://rootedz.eu/) · [Event delivery](https://github.com/Awvyyy/Rootedz#event-delivery)

<a href="https://github.com/Awvyyy/Rootedz/actions/workflows/ci.yml"><img src="https://github.com/Awvyyy/Rootedz/actions/workflows/ci.yml/badge.svg?branch=main" alt="Rootedz CI"></a>

</td>
</tr>
</table>

## Experience

### Software Engineer · Eco Advice Kinnisvara

Oct 2026 – present · Contract · Tallinn, Estonia

- Built a web app that brings competitor activity and public ads from the Meta Ad Library into one dashboard.
- Integrating AI into the team’s existing workflows and automating routine tasks.

### Software Engineer Intern · RmIT

Jun – Sep 2026 · IT Centre, Ministry of Finance of Estonia · Tallinn, Estonia

- Owned the schema redesign for an Oracle-to-PostgreSQL migration spanning **290+ tables** while the application stayed online.
- Ported PL/SQL routines to PL/pgSQL and adapted Hibernate and JPA mappings to remove Oracle-specific behavior.

### Full-Stack Engineer · Truck Center International Ltd

Dec 2025 – Feb 2026 · Contract · Tallinn, Estonia

- Replaced paid Shopify apps with custom features, cutting monthly Shopify costs by **about 87%**. Independently maintained the storefront using HTML, CSS and JavaScript.
- Built Java and SQL tools that replaced spreadsheets for parts tracking, inventory, customer records and order processing.

## How I use AI

I use AI coding agents to trace unfamiliar code, plan changes and investigate failing tests. I connect agents to repositories, browsers and other tools through the **Model Context Protocol (MCP)** and use **Skills** to give them repeatable workflows for code review, testing and documentation.

I built a [PostgreSQL MCP server](https://github.com/Awvyyy/postgres-mcp-server) with Java and Spring AI. An agent can document a table, find missing primary keys and run approved reports. I keep the SQL under the database owner’s control and [test the MCP protocol](https://github.com/Awvyyy/postgres-mcp-server/blob/main/scripts/smoke.mjs) against a disposable PostgreSQL instance.

## More backend work

| Project | A test worth reading | CI |
| --- | --- | --- |
| [TuumBankMock](https://github.com/Awvyyy/TuumBankMock) | [Concurrent retries](https://github.com/Awvyyy/TuumBankMock/blob/main/src/test/java/org/example/tuumbankmock/TransactionIdempotencyIntegrationTest.java) with the same idempotency key produce a single withdrawal. [k6 and JaCoCo results](https://github.com/Awvyyy/TuumBankMock/blob/main/docs/measurements.md) | [![CI](https://github.com/Awvyyy/TuumBankMock/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Awvyyy/TuumBankMock/actions/workflows/ci.yml) |
| [Marketplace API](https://github.com/Awvyyy/marketplaceAPI) | [Two buyers compete for the last item](https://github.com/Awvyyy/marketplaceAPI/blob/main/src/test/java/com/example/demo/service/OrderTransactionTest.java). PostgreSQL commits just one purchase. | [![CI](https://github.com/Awvyyy/marketplaceAPI/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Awvyyy/marketplaceAPI/actions/workflows/ci.yml) |

## Tools I use

<img src="https://raw.githubusercontent.com/devicons/devicon/v2.18.0/icons/java/java-original.svg" alt="Java" title="Java" height="31" width="31"> &nbsp; <img src="https://raw.githubusercontent.com/devicons/devicon/v2.18.0/icons/spring/spring-original.svg" alt="Spring" title="Spring" height="31" width="31"> &nbsp; <img src="https://raw.githubusercontent.com/devicons/devicon/v2.18.0/icons/postgresql/postgresql-original.svg" alt="PostgreSQL" title="PostgreSQL" height="31" width="31"> &nbsp; <img src="https://raw.githubusercontent.com/devicons/devicon/v2.18.0/icons/rabbitmq/rabbitmq-original.svg" alt="RabbitMQ" title="RabbitMQ" height="31" width="31"> &nbsp; <img src="https://raw.githubusercontent.com/devicons/devicon/v2.18.0/icons/docker/docker-original.svg" alt="Docker" title="Docker" height="31" width="31"> &nbsp; <img src="https://raw.githubusercontent.com/devicons/devicon/v2.18.0/icons/junit/junit-original.svg" alt="JUnit" title="JUnit" height="31" width="31"> &nbsp; <img src="https://raw.githubusercontent.com/devicons/devicon/v2.18.0/icons/react/react-original.svg" alt="React" title="React" height="31" width="31"> &nbsp; <img src="https://raw.githubusercontent.com/devicons/devicon/v2.18.0/icons/typescript/typescript-original.svg" alt="TypeScript" title="TypeScript" height="31" width="31">

Java · Spring Boot · Spring Security · PostgreSQL · JPA · MyBatis · RabbitMQ · Docker · JUnit · Testcontainers · GitHub Actions · React · TypeScript

**Languages** &nbsp; Russian (native) · English (B2/C1) · Estonian (B1)
