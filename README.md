# 🏗️ System Design Roadmap

> A comprehensive, structured guide to designing large-scale distributed systems — from first principles to production-grade architecture.

This is a personal study reference and living document, organized as a progressive roadmap from foundational concepts to advanced distributed systems design.

---

## 📚 Table of Contents

1. [What is System Design?](#1-what-is-system-design)
2. [Core Properties of Distributed Systems](#2-core-properties-of-distributed-systems)
3. [Networking Fundamentals](#3-networking-fundamentals)
4. [DNS & Content Delivery](#4-dns--content-delivery)
5. [Load Balancing](#5-load-balancing)
6. [Caching](#6-caching)
7. [Databases](#7-databases)
8. [Replication & Sharding](#8-replication--sharding)
9. [Asynchronous Processing & Message Queues](#9-asynchronous-processing--message-queues)
10. [API Design](#10-api-design)
11. [Microservices Architecture](#11-microservices-architecture)
12. [Distributed Systems Concepts](#12-distributed-systems-concepts)
13. [Security Fundamentals](#13-security-fundamentals)
14. [Observability: Logging, Metrics & Tracing](#14-observability-logging-metrics--tracing)
15. [System Design Interview Framework](#15-system-design-interview-framework)
16. [Case Studies](#16-case-studies)

---

## 1. What is System Design?

System design is the process of defining the **architecture**, **components**, **interfaces**, and **data flow** of a system to satisfy specified requirements.

It is fundamentally about navigating **trade-offs** — no solution is universally optimal. Every architectural decision involves giving something up.

### Key Goals

| Dimension | Question to Ask |
|---|---|
| **Scalability** | Can the system handle 10x more load? |
| **Reliability** | Does it stay correct when things fail? |
| **Availability** | Is it up when users need it? |
| **Performance** | Is it fast and efficient? |
| **Maintainability** | Can engineers modify it without breaking things? |
| **Security** | Is user data safe from unauthorized access? |
| **Cost** | Does it do all of the above economically? |

### Functional vs. Non-Functional Requirements

- **Functional Requirements** — *What* the system does (e.g., "users can upload photos")
- **Non-Functional Requirements (NFRs)** — *How well* it does it (e.g., "photos load in under 200ms for 99% of users")

NFRs are often the hard part of system design. They define the quality bar and drive architectural choices.

---

## 2. Core Properties of Distributed Systems

### 2.1 Scalability

The ability to handle increased load by adding resources.

**Vertical Scaling (Scale Up)**
- Add more CPU, RAM, or storage to a single machine
- Simple but has a hard ceiling and creates a single point of failure
- Example: Upgrading a PostgreSQL server from 16GB RAM to 256GB RAM

**Horizontal Scaling (Scale Out)**
- Add more machines to distribute load
- Theoretically unbounded but introduces complexity (state management, coordination)
- Example: Running 50 stateless app servers behind a load balancer

**Key Insight**: Prefer stateless application layers (so any server can handle any request) and separate state into dedicated data stores.

---

### 2.2 Latency vs. Throughput

| Metric | Definition | Typical Target |
|---|---|---|
| **Latency** | Time to complete one operation | < 100ms for user-facing reads |
| **Throughput** | Operations completed per unit time | 10,000+ RPS for large-scale APIs |
| **P99 Latency** | 99th percentile — the worst 1% of requests | Critical for SLA design |

These are often in tension. Batching improves throughput but hurts latency. Generally:
- Aim for high throughput with acceptable latency
- Design for P99/P999 latency, not just averages

**Rough Latency Numbers (Commit to Memory)**

| Operation | Approximate Latency |
|---|---|
| L1 cache reference | 0.5 ns |
| L2 cache reference | 7 ns |
| RAM read | 100 ns |
| SSD random read | 150 μs |
| Network round trip (same datacenter) | 500 μs |
| Disk seek | 10 ms |
| Network round trip (cross-continent) | 150 ms |

---

### 2.3 Availability

**Availability** = uptime / (uptime + downtime), typically expressed as "nines."

| Availability | Downtime per Year | Downtime per Month |
|---|---|---|
| 99% (2 nines) | ~87.6 hours | ~7.3 hours |
| 99.9% (3 nines) | ~8.7 hours | ~43 minutes |
| 99.99% (4 nines) | ~52 minutes | ~4 minutes |
| 99.999% (5 nines) | ~5 minutes | ~26 seconds |

Achieving high availability requires:
- **Redundancy**: No single points of failure
- **Failover**: Automatic switching to backup when primary fails
- **Health checks**: Detect failures quickly
- **Graceful degradation**: Serve partial functionality when a dependency is down

---

### 2.4 CAP Theorem

In a distributed system, you can only guarantee **two** of the following three properties simultaneously:

```
         Consistency
            /\
           /  \
          /    \
         /      \
        /________\
  Availability  Partition Tolerance
```

| Property | Meaning |
|---|---|
| **Consistency (C)** | Every read returns the most recent write or an error |
| **Availability (A)** | Every request receives a (possibly stale) non-error response |
| **Partition Tolerance (P)** | System continues operating despite network partitions |

Since network partitions **always** occur in real distributed systems, you're really choosing between **CP** and **AP**:

- **CP Systems** (Consistency + Partition Tolerance): Return errors during partitions rather than stale data. Examples: HBase, Zookeeper, Etcd
- **AP Systems** (Availability + Partition Tolerance): Return potentially stale data rather than errors. Examples: Cassandra, DynamoDB, CouchDB

**Real-World Example**:
- A bank's balance check → prefer CP (never show a wrong balance)
- A social media "likes" counter → prefer AP (being off by a few for a second is fine)

---

### 2.5 BASE vs. ACID

**ACID** (traditional relational databases):
- **Atomicity**: All operations in a transaction succeed or all fail
- **Consistency**: Data always moves from one valid state to another
- **Isolation**: Concurrent transactions don't interfere
- **Durability**: Committed transactions survive crashes

**BASE** (most NoSQL / distributed systems):
- **Basically Available**: System guarantees availability
- **Soft state**: State may change over time without input (due to eventual consistency)
- **Eventually Consistent**: The system will *eventually* become consistent

---

## 3. Networking Fundamentals

### 3.1 TCP vs. UDP

| Feature | TCP | UDP |
|---|---|---|
| Connection | Connection-oriented (3-way handshake) | Connectionless |
| Reliability | Guaranteed delivery, ordered | No guarantees |
| Speed | Slower (overhead) | Faster (less overhead) |
| Use Cases | HTTP, email, file transfer | Video streaming, DNS, gaming, VoIP |

### 3.2 HTTP vs. HTTPS

- **HTTP/1.1**: One request per connection (keep-alive as an optimization)
- **HTTP/2**: Multiplexed requests over a single connection, header compression, server push
- **HTTP/3**: Built on QUIC (UDP-based), reduces latency especially on lossy connections
- **HTTPS**: HTTP over TLS — encrypts data in transit, authenticates server identity

### 3.3 WebSockets

A persistent, full-duplex communication channel over a single TCP connection.

- Used for: real-time chat, live dashboards, collaborative editing, multiplayer games
- Unlike HTTP polling (client asks repeatedly), WebSockets allow the server to **push** data
- Example: Slack, Figma, Discord all use WebSockets for real-time updates

### 3.4 Long Polling vs. WebSockets vs. SSE

| Method | How It Works | Best For |
|---|---|---|
| **Short Polling** | Client polls on an interval | Simple, infrequent updates |
| **Long Polling** | Client holds request open until server has data | Moderate real-time needs |
| **WebSockets** | Persistent bidirectional connection | True real-time, high-frequency updates |
| **SSE (Server-Sent Events)** | Server pushes to client over HTTP | Real-time feeds, notifications (server → client only) |

---

## 4. DNS & Content Delivery

### 4.1 DNS (Domain Name System)

DNS translates human-readable domain names (`www.example.com`) to IP addresses.

**Resolution Flow**:
1. Browser checks local cache
2. OS checks local resolver cache
3. Recursive resolver queries root nameserver
4. Root nameserver refers to TLD nameserver (`.com`)
5. TLD nameserver refers to authoritative nameserver
6. Authoritative nameserver returns IP

**TTL (Time to Live)**: Controls how long DNS records are cached. Low TTL enables fast failover; high TTL reduces DNS query load.

**DNS-based Load Balancing**: Return different IPs for the same domain to distribute traffic geographically (GeoDNS).

---

### 4.2 CDN (Content Delivery Network)

A globally distributed network of servers that caches and serves content from the **edge** (nearest location to the user).

**Why use a CDN?**
- Reduces latency by serving assets from a node geographically close to the user
- Offloads traffic from origin servers
- Provides DDoS protection and improved availability
- Enables faster static asset delivery (images, JS, CSS, videos)

**CDN Caching Strategies**:
- **Push CDN**: Operator pushes content to CDN proactively. Good for large static files that don't change often.
- **Pull CDN**: CDN fetches from origin on first request and caches. Simpler to manage; content is fetched on demand.

**Examples**: Cloudflare, AWS CloudFront, Fastly, Akamai

---

## 5. Load Balancing

A **load balancer** distributes incoming requests across multiple servers to maximize throughput, minimize response time, and avoid overloading any single server.

### 5.1 Load Balancing Algorithms

| Algorithm | How It Works | Best For |
|---|---|---|
| **Round Robin** | Cycle through servers in order | Uniform, stateless requests |
| **Weighted Round Robin** | Servers with more capacity get more traffic | Heterogeneous server fleets |
| **Least Connections** | Send to server with fewest active connections | Long-lived connections |
| **IP Hash** | Hash client IP to always route to same server | Session stickiness |
| **Random** | Pick a random server | Simple, low-overhead |

### 5.2 Layer 4 vs. Layer 7 Load Balancing

| Type | Operates At | Sees | Flexibility |
|---|---|---|---|
| **L4 (Transport)** | TCP/UDP level | IP + port only | Fast, low overhead |
| **L7 (Application)** | HTTP level | URL, headers, cookies, body | Flexible routing (e.g., route `/api` differently from `/static`) |

### 5.3 Active-Active vs. Active-Passive

- **Active-Active**: Multiple load balancers share traffic. Higher throughput.
- **Active-Passive**: One primary handles traffic; backup activates on failure. Simpler failover.

### 5.4 Health Checks

Load balancers continuously check backend health:
- **TCP health check**: Can the server accept a connection?
- **HTTP health check**: Does `GET /health` return 200?
- On failure, remove the server from the pool automatically

**Examples**: AWS ALB/NLB, NGINX, HAProxy, Caddy

---

## 6. Caching

Caching stores frequently accessed data in a fast storage layer to reduce latency and backend load.

### 6.1 Where to Cache

```
Browser → CDN Edge → Reverse Proxy → App Server (in-memory) → DB Query Cache → Database
  ↑          ↑              ↑                ↑
Client     Network        Network        Application
Cache       Cache          Cache           Cache
```

### 6.2 Caching Strategies

**Cache-Aside (Lazy Loading)**
```
1. App checks cache
2. Cache miss → app fetches from DB
3. App writes result to cache
4. App returns result
```
- Most common pattern
- Cache only contains requested data (no wasted space)
- First request always slow (cache miss)

**Write-Through**
```
1. App writes to cache
2. Cache synchronously writes to DB
3. Return success
```
- Reads are always fast (data in cache)
- Every write has DB latency
- Good for read-heavy with write consistency needs

**Write-Behind (Write-Back)**
```
1. App writes to cache
2. Cache asynchronously writes to DB later
3. Return success immediately
```
- Very fast writes
- Risk of data loss if cache fails before flush

**Read-Through**
- Cache sits in front of DB; cache is responsible for loading from DB on a miss (rather than the app)

### 6.3 Cache Eviction Policies

| Policy | Description | Use Case |
|---|---|---|
| **LRU** (Least Recently Used) | Evict least recently accessed item | General purpose |
| **LFU** (Least Frequently Used) | Evict least frequently accessed item | Frequency-skewed access patterns |
| **FIFO** | Evict oldest item | Simple, ordered data |
| **TTL** (Time to Live) | Evict after a fixed duration | Data with natural expiry |

### 6.4 Cache Invalidation

"There are only two hard things in Computer Science: cache invalidation and naming things." — Phil Karlton

Strategies:
- **TTL expiry**: Set a max lifetime; simplest approach, accepts some staleness
- **Event-driven invalidation**: When data changes, explicitly delete or update cache entries
- **Cache versioning**: Append version to cache keys; old versions are naturally abandoned

### 6.5 Cache Stampede (Thundering Herd)

When a popular cache key expires, many concurrent requests all miss and hit the DB simultaneously.

Solutions:
- **Mutex/Locking**: Only one thread fetches; others wait
- **Probabilistic early expiry**: Randomly expire slightly before TTL to pre-warm
- **Background refresh**: Asynchronously refresh before expiry

**Examples**: Redis, Memcached, Varnish

---

## 7. Databases

### 7.1 Relational Databases (SQL)

Data stored in tables with a fixed schema and relationships defined via foreign keys. Use ACID transactions.

**When to use SQL**:
- Structured data with well-defined relationships
- Complex queries with joins and aggregations
- Strong consistency required
- Examples: Financial transactions, user accounts, inventory

**Examples**: PostgreSQL, MySQL, SQLite, Oracle, SQL Server

**Indexes**:
- B-Tree index: Great for equality and range queries (default for most columns)
- Hash index: O(1) exact-match lookups; no range queries
- Composite index: Cover queries on multiple columns; column order matters
- Covering index: Index contains all columns needed by query (avoids table scan)

Rule of thumb: Index columns you filter, join, or sort on frequently. Every index slows writes.

---

### 7.2 Non-Relational Databases (NoSQL)

Flexible schema, horizontally scalable, optimized for specific access patterns.

| Type | Description | Examples | Use Case |
|---|---|---|---|
| **Document** | JSON-like documents; flexible schema | MongoDB, Firestore | User profiles, catalogs |
| **Key-Value** | Hash map; simple get/set | Redis, DynamoDB | Sessions, caches, carts |
| **Wide Column** | Tables with dynamic columns per row | Cassandra, HBase | Time-series, write-heavy |
| **Graph** | Nodes and edges | Neo4j, Amazon Neptune | Social networks, recommendations |
| **Time Series** | Optimized for timestamped data | InfluxDB, TimescaleDB | Metrics, IoT, analytics |
| **Search** | Full-text search engine | Elasticsearch, OpenSearch | Log search, product search |

---

### 7.3 SQL vs. NoSQL: When to Choose What

| Factor | SQL | NoSQL |
|---|---|---|
| Schema | Fixed, well-defined | Flexible, schema-less |
| Transactions | ACID | Eventually consistent (typically) |
| Scaling | Vertical (primarily) | Horizontal |
| Query flexibility | High (SQL is expressive) | Varies by type |
| Maturity / Tooling | Mature, excellent tooling | Varies |
| Read/Write patterns | Balanced | Optimized for specific patterns |

**Hybrid Approach**: Most production systems use both. For example: PostgreSQL for transactional data + Redis for caching + Elasticsearch for search.

---

## 8. Replication & Sharding

### 8.1 Database Replication

**Single Leader (Master-Slave)**:
- One primary accepts writes; replicas receive changes asynchronously
- Reads can be distributed across replicas (read scaling)
- Failover: promote a replica to primary if leader fails
- Risk: replication lag can cause stale reads

**Multi-Leader**:
- Multiple nodes can accept writes
- Useful for multi-datacenter deployments
- Conflict resolution required (last-write-wins, CRDTs, application logic)

**Leaderless (Quorum-based)**:
- Any node can accept writes; written to W nodes; read from R nodes
- System is consistent when W + R > N (total nodes)
- Examples: Cassandra, DynamoDB

### 8.2 Database Sharding (Horizontal Partitioning)

Split a large dataset across multiple databases ("shards"), each owning a subset of data.

**Sharding Strategies**:

| Strategy | How | Pros | Cons |
|---|---|---|---|
| **Range-based** | Shard by key range (e.g., A–M, N–Z) | Simple, range queries efficient | Hot spots if data skewed |
| **Hash-based** | `shard = hash(key) % num_shards` | Uniform distribution | Range queries span shards |
| **Directory-based** | Lookup table maps key → shard | Flexible | Lookup table is a bottleneck |
| **Geo-based** | Shard by geography | Compliance, latency | Cross-region queries complex |

**Challenges of sharding**:
- Cross-shard joins are expensive (denormalize or move to application layer)
- Re-sharding when adding shards is complex (consistent hashing helps)
- Transactions spanning shards require distributed transactions (2PC)

### 8.3 Consistent Hashing

Maps data to a ring; nodes own a segment of the ring. When a node is added/removed, only nearby keys need to be remapped (not all keys). Used in Cassandra, DynamoDB, Redis Cluster.

---

## 9. Asynchronous Processing & Message Queues

### 9.1 Why Async?

Synchronous request-response is simple but brittle under load:
- Long-running tasks block the response
- Downstream failures propagate upstream
- No natural rate limiting

Message queues **decouple** producers from consumers:
- Producer puts work on a queue and returns immediately
- Consumers process at their own pace
- Retry failed jobs without re-sending from the client

### 9.2 Message Queue Concepts

| Concept | Description |
|---|---|
| **Producer** | Publishes messages to the queue |
| **Consumer** | Reads and processes messages |
| **Queue** | Ordered buffer between producer and consumer |
| **Topic** | Named channel; multiple consumers can subscribe |
| **Acknowledgment (ACK)** | Consumer signals message was processed |
| **Dead Letter Queue** | Holds messages that repeatedly fail processing |
| **Backpressure** | Mechanism to slow producers when consumers are overwhelmed |

### 9.3 Delivery Guarantees

| Guarantee | Meaning | Trade-Off |
|---|---|---|
| **At-most-once** | May lose messages, never duplicate | Fast, simple |
| **At-least-once** | May duplicate, never loses | Safe; consumers must be idempotent |
| **Exactly-once** | No loss, no duplication | Hard; requires coordination overhead |

Most systems use **at-least-once** and design consumers to be **idempotent** (processing the same message twice has no additional effect).

### 9.4 Message Queue vs. Event Streaming

| Dimension | Message Queue (RabbitMQ) | Event Stream (Kafka) |
|---|---|---|
| Model | Work queue; message deleted after ACK | Log; messages retained for a period |
| Consumers | One consumer per message | Many consumer groups, each with independent offset |
| Replay | Not possible | Yes — replay from any offset |
| Ordering | Per-queue FIFO | Per-partition ordering |
| Use Cases | Task distribution, job queues | Event sourcing, audit logs, stream processing |

**Examples**: RabbitMQ, Amazon SQS (queues); Apache Kafka, AWS Kinesis (streams)

---

## 10. API Design

### 10.1 REST

Representational State Transfer — the dominant API style for web services.

**Principles**:
- Stateless: Each request contains all necessary information
- Uniform interface: Standard HTTP methods and status codes
- Resource-based: URLs identify resources (`/users/123`)

| Method | Action | Idempotent? |
|---|---|---|
| GET | Read | Yes |
| POST | Create | No |
| PUT | Replace (full update) | Yes |
| PATCH | Partial update | No |
| DELETE | Delete | Yes |

**Status Codes (Know These)**:
- `200 OK`, `201 Created`, `204 No Content`
- `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found`, `409 Conflict`, `429 Too Many Requests`
- `500 Internal Server Error`, `502 Bad Gateway`, `503 Service Unavailable`

### 10.2 GraphQL

Client specifies exactly what data it needs. Prevents over-fetching (getting too much) and under-fetching (getting too little, requiring multiple requests).

- **Pros**: Flexible, great for complex frontends, single endpoint
- **Cons**: Complex caching, N+1 query problem, higher learning curve
- Best for: BFF (Backend for Frontend) pattern, mobile apps with varying data needs

### 10.3 gRPC

Google's RPC framework using Protocol Buffers (binary serialization) over HTTP/2.

- Faster and smaller payload than JSON/REST
- Strongly typed contracts via `.proto` files
- Excellent for internal service-to-service communication
- Native streaming support (unary, server, client, bidirectional)

### 10.4 API Gateway

A single entry point for all clients, sitting in front of multiple backend services.

**Responsibilities**:
- Rate limiting and throttling
- Authentication and authorization
- Request routing to appropriate microservice
- Protocol translation
- SSL termination
- Logging and analytics

### 10.5 Rate Limiting

Prevent abuse and ensure fair usage.

**Algorithms**:

| Algorithm | Description |
|---|---|
| **Token Bucket** | Tokens added at fixed rate; requests consume tokens. Allows bursting. |
| **Leaky Bucket** | Requests enter a queue processed at fixed rate. Smooth output. |
| **Fixed Window** | Count requests per time window. Simple but can spike at window boundary. |
| **Sliding Window** | Rolling window; smoother than fixed. Higher memory cost. |

Rate limit headers: `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `Retry-After`

---

## 11. Microservices Architecture

### 11.1 Monolith vs. Microservices

| Dimension | Monolith | Microservices |
|---|---|---|
| Deployment | Single deployable unit | Independent per service |
| Scaling | Scale everything | Scale individual services |
| Team autonomy | Low — shared codebase | High — teams own services |
| Operational complexity | Low | High (networking, discovery, monitoring) |
| Development speed (early) | Fast | Slower setup |
| Development speed (at scale) | Slows down | Stays fast |
| Fault isolation | Poor — one bug can crash all | Good — failures contained |

**Rule of thumb**: Start with a monolith. Move to microservices when specific bottlenecks or team scaling demands it. Don't over-engineer early.

### 11.2 Service Communication

**Synchronous** (real-time response needed):
- REST/gRPC — service A calls service B and waits

**Asynchronous** (response not needed immediately):
- Message queue / event stream — service A publishes an event; service B reacts later

**Service Mesh** (e.g., Istio, Linkerd): Infrastructure layer that manages service-to-service communication — load balancing, mutual TLS, retries, circuit breaking, observability — transparently without code changes.

### 11.3 Service Discovery

Services need to find each other. Two patterns:

- **Client-side discovery**: Client queries a service registry and picks an instance
- **Server-side discovery**: Load balancer or router queries registry (client doesn't need to know)

Examples: Consul, etcd, AWS Route 53, Kubernetes DNS

### 11.4 Circuit Breaker Pattern

Prevents cascade failures when a downstream service is struggling.

```
States: Closed → Open → Half-Open

Closed:   Requests pass through. Track failures.
Open:     After N failures, stop calling. Return error immediately.
Half-Open: After timeout, allow a test request. If success → Closed. If fail → Open.
```

Implemented by libraries like: Hystrix (Netflix), Resilience4j, `opossum` (Node.js)

### 11.5 Saga Pattern (Distributed Transactions)

Since you can't use ACID transactions across microservices, Sagas coordinate multi-step operations.

- **Choreography**: Each service publishes events and other services react. Decentralized but hard to trace.
- **Orchestration**: A central saga orchestrator tells each service what to do. Easier to reason about.

On failure, compensating transactions undo previous steps.

---

## 12. Distributed Systems Concepts

### 12.1 Consensus Algorithms

How distributed nodes agree on a single value — critical for leader election, distributed locks, configuration management.

**Paxos**: Foundational but notoriously complex to implement.

**Raft**: Designed for understandability. Leader-based. Nodes are in one of three states:
- **Leader**: Handles all client requests, replicates to followers
- **Follower**: Passive; responds to leader
- **Candidate**: Requests votes to become leader

Used by: etcd (Kubernetes), CockroachDB, TiKV

### 12.2 Distributed Locks

When multiple services need exclusive access to a shared resource.

- **Redis-based (Redlock)**: Acquire lock with `SET key value NX PX ttl`; release by checking value before deleting
- **Zookeeper**: Ephemeral sequential nodes
- **Database-based**: Row-level locking with a heartbeat mechanism

Pitfalls: Clock skew, GC pauses, and network delays can cause locks to expire unexpectedly.

### 12.3 Idempotency

An operation is idempotent if performing it multiple times has the same effect as once.

Crucial for:
- At-least-once message delivery (consumers may process duplicates)
- Payment systems (charging twice is catastrophic)
- Retry logic (retries after failure must be safe)

Implementation: Use an **idempotency key** (client-generated unique ID per request). Server stores key → result mapping; if key seen before, return cached result.

### 12.4 Two-Phase Commit (2PC)

Protocol for distributed transactions across multiple participants.

**Phase 1 (Prepare)**: Coordinator asks all participants: "Can you commit?"
**Phase 2 (Commit/Abort)**: If all say yes → Coordinator sends commit. If any says no → Coordinator sends abort.

**Problems**: Blocking — if coordinator crashes after prepare but before commit, participants are stuck. Rarely used at high scale; prefer Sagas.

### 12.5 Event Sourcing & CQRS

**Event Sourcing**: Store the log of events that led to current state (not the state itself). State is derived by replaying events.
- Audit trail for free
- Can reconstruct any past state
- Complexity: event schema evolution, projection rebuilds

**CQRS (Command Query Responsibility Segregation)**: Separate the write model (commands) from the read model (queries). Optimize each independently.
- Example: Write to PostgreSQL; read from Elasticsearch (materialized view kept in sync via events)

---

## 13. Security Fundamentals

### 13.1 Authentication vs. Authorization

| Concept | Question | Example |
|---|---|---|
| **Authentication** | Who are you? | Username + password, OAuth token |
| **Authorization** | What are you allowed to do? | RBAC, ACL, permission scopes |

### 13.2 Common Auth Patterns

**Session-based Auth**: Server stores session state. Client holds session ID in cookie. Stateful — hard to scale horizontally without shared session store.

**JWT (JSON Web Tokens)**: Stateless — token contains claims, signed by server. Scalable (no server state). Can't invalidate individual tokens without a blocklist.

**OAuth 2.0**: Delegated authorization. "Login with Google" grants your app limited access to Google APIs without sharing credentials.

**OpenID Connect (OIDC)**: Identity layer on top of OAuth 2.0. Returns an ID token (JWT) that proves who the user is.

### 13.3 TLS / HTTPS

- TLS (Transport Layer Security) encrypts data in transit
- Prevents eavesdropping and man-in-the-middle attacks
- Always use HTTPS for any public-facing service
- HSTS (HTTP Strict Transport Security) forces HTTPS via browser header

### 13.4 Common Attack Vectors

| Attack | Description | Defense |
|---|---|---|
| **SQL Injection** | Malicious SQL in input fields | Parameterized queries, ORMs |
| **XSS** | Inject scripts into pages viewed by others | Escape output, Content Security Policy |
| **CSRF** | Trick authenticated user into submitting a request | CSRF tokens, SameSite cookies |
| **DDoS** | Overwhelm system with traffic | Rate limiting, CDN, WAF |
| **SSRF** | Server makes requests to internal services | Whitelist allowed URLs |
| **Broken Access Control** | Accessing resources you shouldn't | Enforce authz checks server-side |

### 13.5 Secrets Management

- Never hardcode API keys or passwords in source code
- Use environment variables for local development
- Production: Use a secrets manager (AWS Secrets Manager, HashiCorp Vault, GCP Secret Manager)
- Rotate secrets regularly; audit access logs

---

## 14. Observability: Logging, Metrics & Tracing

### 14.1 The Three Pillars of Observability

```
Observability
├── Logs       — "What happened?" (discrete events)
├── Metrics    — "How much / how fast?" (aggregated numbers)
└── Traces     — "Where did this request go?" (distributed call graph)
```

### 14.2 Logging

- **Structured logs**: JSON format with consistent fields (timestamp, level, service, request_id, user_id, message)
- **Log levels**: DEBUG < INFO < WARN < ERROR < FATAL
- **Centralized logging**: Aggregate logs from all services into a single searchable store

Tools: ELK Stack (Elasticsearch + Logstash + Kibana), Grafana Loki, AWS CloudWatch Logs

### 14.3 Metrics

Key metrics to track:

**The Four Golden Signals (Google SRE)**:
1. **Latency** — How long do requests take?
2. **Traffic** — How many requests per second?
3. **Errors** — What % of requests fail?
4. **Saturation** — How close to capacity? (CPU %, queue depth)

**RED Method** (for microservices): Rate, Errors, Duration

Tools: Prometheus (collection), Grafana (visualization), Datadog, AWS CloudWatch

### 14.4 Distributed Tracing

A trace follows a request across multiple services, recording timing for each span.

```
User Request
  └── API Gateway (50ms)
        └── Auth Service (10ms)
        └── Order Service (80ms)
              └── Inventory DB (30ms)
              └── Payment Service (40ms)
```

Enables pinpointing where latency or errors originate in complex service graphs.

Tools: Jaeger, Zipkin, AWS X-Ray, Datadog APM

**OpenTelemetry**: Vendor-neutral standard for instrumentation — instrument once, export to any backend.

### 14.5 Alerting

- Define SLOs (Service Level Objectives): "99.9% of requests respond in < 200ms"
- Set alerts on SLI (indicators) approaching SLO violation
- **Alert fatigue**: Too many low-signal alerts cause engineers to ignore them. Alert on symptoms, not causes.

---

## 15. System Design Interview Framework

Use this structured approach for any system design interview question.

### Step 1: Clarify Requirements (5 min)

Ask clarifying questions. Do not assume.

- Who are the users? What is the expected scale?
- What are the core features? What's out of scope?
- Read-heavy or write-heavy?
- Consistency requirements? (Can users see slightly stale data?)
- Geographic distribution?

### Step 2: Capacity Estimation (5 min)

Back-of-envelope math to drive architectural decisions.

**Example (Twitter-like system)**:
```
DAU: 100M users
Tweets per day: 100M × 5 = 500M tweets/day → 5,800 tweets/sec
Tweet size: 300 bytes → 500M × 300B = 150GB/day write throughput
Read:Write ratio = 100:1 → ~580,000 reads/sec
Storage (10 years): 150GB × 365 × 10 = 547TB
```

### Step 3: High-Level Design (10 min)

Draw the major components:
- Clients → Load Balancer → Application Servers → Cache → Database
- CDN for static assets
- Message queue for async processing
- Identify read path vs. write path

### Step 4: Deep Dive (15 min)

Pick 2-3 components to design in detail based on the interviewer's interest:
- Database schema and indexes
- Caching strategy
- API design
- Specific algorithm (e.g., feed generation, rate limiter)

### Step 5: Identify and Address Bottlenecks (5 min)

- Single points of failure?
- Hot spots in the data model?
- What happens at 10x scale?
- Monitoring and alerting strategy?

---

## 16. Case Studies

### 16.1 Design a URL Shortener (e.g., bit.ly)

**Requirements**: Shorten URLs, redirect, analytics. 100M URLs stored, 10K writes/sec, 100K reads/sec.

**Key decisions**:
- **ID generation**: Base62 encode a 7-char unique ID. Use distributed ID generator (e.g., Snowflake) to avoid collisions.
- **Storage**: Key-value store (Redis for hot URLs, DynamoDB for persistence). Schema: `short_code → {long_url, created_at, user_id}`
- **Redirect**: 301 (permanent, browser caches — less analytics) vs. 302 (temporary, every redirect hits server — better analytics)
- **Analytics**: Stream redirect events to Kafka → consumers aggregate click counts, geolocation, device type

---

### 16.2 Design a Rate Limiter

**Requirements**: Limit users to N requests per window. Distributed (multiple app servers).

**Key decisions**:
- **Storage**: Redis — atomic operations, fast, TTL support
- **Algorithm**: Sliding window log (most accurate) or sliding window counter (good trade-off)
- **Sliding window counter implementation**:
  ```
  key = user_id:minute_bucket
  INCR key → count
  EXPIRE key 60 → TTL
  if count > limit → reject
  ```
- **Response**: Return `429 Too Many Requests` with `Retry-After` header
- **Edge case**: What if Redis is down? Fail open (allow all) vs. fail closed (block all). Usually fail open with logging.

---

### 16.3 Design a Notification System

**Requirements**: Send push, email, SMS notifications to 100M users.

**Key decisions**:
- **Decoupling**: Services publish notification events to Kafka. Notification workers consume and dispatch.
- **Fan-out**: For broadcast notifications, fan out to user-specific queues asynchronously
- **Priority queues**: Separate queues for time-sensitive (OTP) vs. marketing notifications
- **Third-party providers**: Integrate with FCM (push), Twilio (SMS), SendGrid (email). Handle provider failures with fallback providers.
- **Deduplication**: Track notification IDs to prevent duplicates from retry logic
- **User preferences**: Check notification preferences before dispatching (opt-out support)

---

### 16.4 Design a Distributed Key-Value Store

**Requirements**: Highly available, eventually consistent. Think DynamoDB/Cassandra-style.

**Key decisions**:
- **Partitioning**: Consistent hashing across nodes. Virtual nodes for uniform distribution.
- **Replication**: Replicate each key to N=3 nodes. Write quorum W=2, Read quorum R=2 (W+R > N → strong consistency)
- **Conflict resolution**: Vector clocks to detect concurrent writes. Last-write-wins as a simple alternative.
- **Gossip protocol**: Nodes propagate membership and health information peer-to-peer (no central coordinator)
- **Hinted handoff**: If a target node is down, another temporarily stores the data and forwards when it recovers

---

### 16.5 Design a Web Crawler

**Requirements**: Crawl billions of web pages, store content, keep fresh.

**Key decisions**:
- **URL Frontier**: Priority queue of URLs to crawl, prioritized by PageRank/freshness signals
- **Deduplication**: Bloom filter to quickly check if URL already crawled (probabilistic, memory-efficient)
- **Politeness**: Respect `robots.txt`, rate-limit per domain to avoid overloading servers
- **Storage**: Raw HTML in object storage (S3); extracted data in a database; URL metadata in key-value store
- **Architecture**: Crawl workers pull from frontier, download pages, extract links, push new links back to frontier
- **DNS caching**: Cache DNS lookups locally to reduce latency; DNS is often a bottleneck at scale

---

## 📖 Further Reading

| Resource | Type |
|---|---|
| [Designing Data-Intensive Applications](https://dataintensive.net/) — Martin Kleppmann | Book (essential) |
| [System Design Interview Vol. 1 & 2](https://www.amazon.com/System-Design-Interview-insiders-Second/dp/B08CMF2CQF) — Alex Xu | Book |
| [The System Design Primer](https://github.com/donnemartin/system-design-primer) | GitHub |
| [High Scalability Blog](http://highscalability.com/) | Blog |
| [AWS Architecture Center](https://aws.amazon.com/architecture/) | Reference Architectures |
| [Google SRE Book](https://sre.google/sre-book/table-of-contents/) | Free Online |
| [roadmap.sh/system-design](https://roadmap.sh/system-design) | Interactive Roadmap |

---

## 🗺️ Learning Order Recommendation

```
Week 1–2:  Core Properties (CAP, ACID/BASE, Scalability, Latency)
Week 3:    Networking + DNS + CDN + Load Balancing
Week 4:    Caching (strategies, eviction, invalidation)
Week 5:    Databases (SQL/NoSQL, indexing, replication, sharding)
Week 6:    Message Queues + Async Patterns
Week 7:    API Design + Microservices + Service Mesh
Week 8:    Distributed Systems (Consensus, Locks, Event Sourcing)
Week 9:    Security + Observability
Week 10+:  Case Studies + Mock Interviews
```

---

*Built by [@PrimelPJ](https://github.com/PrimelPJ) · [primelj.dev](https://primelj.dev)*
