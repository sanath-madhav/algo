# System Design Interview Guide

A complete reference for system design interviews — from foundational components to advanced distributed patterns, with real-world case studies.

## Structure

| Level | Directory | Topics |
|-------|-----------|--------|
| Basics | `01-basics/` | Client-Server, DNS, Load Balancing, Caching, Databases, CDN |
| Intermediate | `02-intermediate/` | DB Scaling, Message Queues, Rate Limiting, API Gateway, Consistent Hashing, CAP Theorem |
| Advanced | `03-advanced/` | Microservices, Event-Driven, CQRS, Distributed Consensus, Saga, Circuit Breaker |
| Case Studies | `04-case-studies/` | URL Shortener, Twitter Feed, YouTube, Distributed Cache |

## How to Use

1. Work through `01-basics/` end-to-end before moving to intermediate
2. Each file has an **Interview Tips** section at the bottom — read these before any mock interview
3. Case studies tie multiple concepts together — treat them as practice problems before reading the solution

## Key Themes to Internalize

- **Scalability**: Horizontal vs Vertical; when each applies
- **Reliability**: Replication, redundancy, failure handling
- **Consistency vs Availability**: CAP/PACELC trade-offs
- **Latency vs Throughput**: Caching, async processing, batching
- **Observability**: Metrics, logging, tracing (comes up in every design)
