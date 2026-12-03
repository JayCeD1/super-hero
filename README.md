# Super Heroes — Event-Driven Microservices

A Java and Quarkus demonstration application that simulates fights between superheroes and villains, persists fight results, streams live statistics, and generates fight narrations using a large language model (LLM).

The repository uses the Quarkus Super Heroes workshop structure as a basis for exploring distributed systems, reactive persistence, service-to-service communication, event streaming, fault tolerance and AI integration.

## Architecture

```mermaid
flowchart LR
    UI["React UI :8080"] -->|"REST"| F["Fight service :8082"]
    F -->|"REST"| H["Hero service :8083"]
    F -->|"REST"| V["Villain service :8084"]
    F -->|"REST / narration"| N["Narration service :8086"]
    H --> HD[("Heroes database")]
    V --> VD[("Villains database")]
    F --> FD[("Fights database")]
    F -->|"Fight events"| K["Apache Kafka"]
    K --> S["Statistics service :8085"]
    S -->|"WebSocket updates"| D["Statistics dashboard"]
    N -->|"Semantic Kernel / OpenAI client"| AI["LLM"]
```

The three logical databases use PostgreSQL. Local infrastructure can run them on a shared PostgreSQL instance. The fight service coordinates the synchronous REST calls, while Kafka decouples fight processing from live statistics.

## Services

All modules below live under [`quarkus-super-heroes/super-heroes/`](quarkus-super-heroes/super-heroes/).

| Module | Port | Responsibility |
| --- | ---: | --- |
| [rest-heroes](quarkus-super-heroes/super-heroes/rest-heroes) | 8083 | Hero CRUD and random selection; reactive PostgreSQL access using Hibernate Reactive with Panache and Mutiny. |
| [rest-villains](quarkus-super-heroes/super-heroes/rest-villains) | 8084 | Villain CRUD and random selection; Hibernate ORM with Panache and JDBC. |
| [rest-fights](quarkus-super-heroes/super-heroes/rest-fights) | 8082 | Retrieves fighters via REST clients, determines a winner, persists the fight, publishes its event and delegates narration requests. |
| [rest-narration](quarkus-super-heroes/super-heroes/rest-narration) | 8086 | Generates text narration from structured fight data using Microsoft Semantic Kernel and an OpenAI-compatible client. |
| [event-statistics](quarkus-super-heroes/super-heroes/event-statistics) | 8085 | Consumes Kafka fight events and broadcasts team statistics and top-winner rankings over WebSockets. |
| [ui-super-heroes](quarkus-super-heroes/super-heroes/ui-super-heroes) | 8080 | React 18 frontend integrated with Quarkus through Quinoa. |
| [load-super-heroes](quarkus-super-heroes/super-heroes/load-super-heroes) | — | Scenario-based traffic generation for hero, villain and fight endpoints. |

## Technology stack

- **Backend:** Java 17, Quarkus 3.x, Jakarta REST, CDI, MicroProfile REST Client, SmallRye Fault Tolerance.
- **Data:** PostgreSQL 14 in local Compose, Hibernate ORM and Hibernate Reactive, Panache, Mutiny.
- **Messaging:** Apache Kafka, SmallRye Reactive Messaging, Jakarta WebSocket.
- **Frontend:** React 18, Axios, Quarkus Quinoa.
- **AI:** Microsoft Semantic Kernel for Java, OpenAI Java client integration (configured for `gpt-3.5-turbo` in the source).
- **Observability:** Micrometer/Prometheus and OpenTelemetry configuration in the hero service; health checks in the REST services.
- **Testing:** JUnit 5, REST Assured, Mockito, Pact consumer/provider contract tests, integration tests and React tests.
- **Infrastructure:** Maven, Dockerfiles for JVM and native builds, Docker Compose, Kubernetes manifests, Strimzi Kafka resources and Azure Container Apps deployment scripts.

## AI-assisted fight narration

The [narration implementation](quarkus-super-heroes/super-heroes/rest-narration/src/main/java/erenes/org/narration/SemanticKernelNarrationService.java) illustrates how an LLM can be integrated into a Java microservice:

1. A client submits a completed fight to the fight service's narration endpoint.
2. The fight service forwards the structured fight to the narration service through a typed REST client.
3. Semantic Kernel loads the [prompt template](quarkus-super-heroes/super-heroes/rest-narration/src/main/resources/NarrationSkill/NarrateFight/skprompt.txt) and binds the names, teams, powers and levels of the winner and loser.
4. The configured OpenAI client generates a short, family-friendly narrative from those inputs.
5. A 30-second timeout and fallback method provide a predefined narration if generation fails.

The implementation demonstrates contextual prompt construction and LLM API orchestration. It does **not** currently demonstrate a separate retrieval pipeline, embedding index or vector database; retrieval-augmented generation (RAG) would be a possible extension rather than an implemented feature.

## Running locally

### Prerequisites

- JDK 17 and a compatible Maven installation (Maven wrappers are included in the application modules).
- Docker with Docker Compose, or a compatible container runtime for local dependencies.
- Network access to download Java and frontend dependencies.
- A valid, supported OpenAI provider configuration for live narration; the fallback can return text without a successful model response.

### Start the infrastructure

```bash
git clone https://github.com/JayCeD1/super-hero.git
cd super-hero/quarkus-super-heroes/super-heroes
docker compose -f infrastructure/docker-compose.yaml up -d
```

The infrastructure-only Compose file defines PostgreSQL, Kafka, ZooKeeper and Prometheus. Review the [database initialization scripts](quarkus-super-heroes/super-heroes/infrastructure/db-init) before using existing data.

### Start the services

From the `super-hero/quarkus-super-heroes/super-heroes` directory, run each command in a separate terminal:

```bash
(cd rest-heroes && ./mvnw quarkus:dev)
(cd rest-villains && ./mvnw quarkus:dev)
(cd rest-fights && ./mvnw quarkus:dev -Dkafka.bootstrap.servers=localhost:9092)
(cd rest-narration && ./mvnw quarkus:dev)
(cd event-statistics && ./mvnw quarkus:dev -Dkafka.bootstrap.servers=localhost:9092)
(cd ui-super-heroes && ./mvnw quarkus:dev)
```

Quarkus development mode can provision database dependencies through Dev Services when no datasource is explicitly configured. To use the existing Compose PostgreSQL instance instead, configure each service's development datasource URL, username and password locally to match its logical database and driver (reactive for heroes, JDBC for villains and fights).

Open the UI at [http://localhost:8080](http://localhost:8080) and the statistics service at [http://localhost:8085](http://localhost:8085). Individual service configuration and Maven files are the source of truth for ports and dependencies.

### Configure narration safely

The current narration service reads `conf.properties` from its classpath, using the `client.openai.key` and `client.openai.organizationid` settings. Use local, untracked credentials only; never commit live keys. The service pins an older Semantic Kernel dependency and model ID, so a current provider or model may require configuration or dependency changes. Azure infrastructure scripts are also present, but a live Azure deployment is not required to explore the local architecture.

### Container-based deployment

[Local application Compose](quarkus-super-heroes/super-heroes/infrastructure/docker-compose-app-local.yaml) defines all six runtime services plus PostgreSQL and Kafka, referencing prebuilt local image tags. Build or obtain matching images before starting it. [Remote application Compose](quarkus-super-heroes/super-heroes/infrastructure/docker-compose-app-remote.yaml), JVM/native Dockerfiles, [Kubernetes manifests](quarkus-super-heroes/super-heroes/kubernetes) and [Azure deployment documentation](quarkus-super-heroes/super-heroes/infrastructure/README.adoc) provide additional deployment examples.

## API examples

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `http://localhost:8083/api/heroes` | List heroes |
| GET | `http://localhost:8083/api/heroes/random` | Select a hero |
| GET | `http://localhost:8084/api/villains` | List villains |
| GET | `http://localhost:8084/api/villains/random` | Select a villain |
| GET | `http://localhost:8082/api/fights/randomfighters` | Retrieve a fighter pair |
| POST | `http://localhost:8082/api/fights` | Simulate and persist a fight from a fighter pair |
| GET | `http://localhost:8082/api/fights` | List completed fights |
| GET | `http://localhost:8082/api/fights/{id}` | Retrieve a fight |
| POST | `http://localhost:8082/api/fights/narrate` | Generate narration for a completed fight |
| POST | `http://localhost:8086/api/narration` | Call the narration service directly |

Hero and villain resources also expose create, update and delete operations. OpenAPI-enabled services expose their API definitions at `/q/openapi`, and typically Swagger UI at `/q/swagger-ui` in development mode.

Example workflow (with services running and seeded data available):

```bash
curl -fsS http://localhost:8082/api/fights/randomfighters > fighters.json
curl -fsS -H 'Content-Type: application/json' \
  --data-binary @fighters.json http://localhost:8082/api/fights > fight.json
curl -fsS -H 'Content-Type: application/json' \
  --data-binary @fight.json http://localhost:8082/api/fights/narrate
```

The statistics service exposes `ws://localhost:8085/stats/team` for team statistics and `ws://localhost:8085/stats/winners` for the top-winner ranking.

## Engineering and testing

- **Service resilience:** fallback methods for hero and villain REST calls; timeout on random fighter selection; narration timeout and fallback.
- **Event-driven processing:** the fight service persists a result and sends it to Kafka, waiting for acknowledgement before returning. The statistics service processes the stream independently. This is not a transactional outbox or an exactly-once delivery guarantee.
- **Persistence approaches:** the hero service illustrates non-blocking reactive database access; villain and fight services use conventional ORM persistence.
- **Contract testing:** Pact tests validate the REST contract between fight and hero services.
- **Deployment:** service-specific Dockerfiles and infrastructure configuration demonstrate multiple packaging and orchestration approaches.

Run tests per module, for example:

```bash
cd quarkus-super-heroes/super-heroes/rest-fights
./mvnw test
./mvnw verify -DskipITs=false
```

Integration tests may need a container runtime, dependent services or test configuration. The root Maven assembly configuration is workshop-oriented; prefer individual service builds for this checkout.

## Development status and security

This repository is a demonstration/workshop application, not a hardened production system. The README describes the checked-in source; the full stack has not been execution-tested as part of this documentation update. Before deployment, review older dependencies, restrictive CORS settings, database schema generation (some services use `drop-and-create`), authentication, secret management, image tags and cloud costs. Do not use production data with the default development configuration.

## Acknowledgements

The repository follows the Quarkus Super Heroes workshop/sample application structure and uses its superhero domain to explore distributed Java application development. See [Quarkus](https://quarkus.io/) and [Microsoft Semantic Kernel](https://github.com/microsoft/semantic-kernel) for background on the frameworks.
