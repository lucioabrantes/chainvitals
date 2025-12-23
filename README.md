# ChainVitals

> Vital signs for your blockchain infrastructure

**ChainVitals** is an open-source, self-hosted Web3 infrastructure health analyzer focused on **monitoring the real health of blockchain RPCs and nodes**, beyond simple uptime checks.

The project is designed for **Web3 infrastructure teams and individual developers** who need early signals when blockchain infrastructure is unhealthy, inconsistent, or lagging behind the network.

---

## Why ChainVitals?

In Web3, infrastructure can be **online** and still be **broken**.

Common failure modes include:
- RPC endpoints returning outdated block data
- Nodes silently lagging behind the network
- Inconsistent state across multiple providers
- Issues that are invisible to traditional Web2 monitoring tools

ChainVitals focuses on **blockchain-native health signals**, helping teams detect problems **before they impact production systems**.

---

## Project Status

🚧 **Early development — initial commit**

This repository represents the initial definition of the project:
- Clear problem statement
- Defined MVP scope
- Architecture and execution plan

Core implementation will be added incrementally, with a strong focus on execution quality and simplicity.

---

## MVP Scope (Planned)

The initial MVP will focus on a **small but solid feature set**:

- Monitor Ethereum-compatible RPC endpoints
- Collect blockchain health signals:
  - Block height
  - Block lag
  - Sync status
  - Peer count
- Measure RPC latency and availability
- Expose metrics via a **Prometheus-compatible** `/metrics` endpoint
- Provide a ready-to-use **Grafana dashboard**
- Basic alerting via webhooks (Slack, Discord, etc.)
- Fully self-hosted and provider-agnostic

---

## Execution Strategy

ChainVitals is being developed using a **phased and execution-first approach**.

The focus is on:
- Strong upfront definition of scope and architecture
- Incremental, well-scoped deliveries
- Visible progress toward a production-ready MVP
- Sustainable development pace over short-term velocity

---

## Technology Stack

- **Go (Golang)** — core collector and exporter
- **Prometheus** — metrics scraping and alerting
- **Grafana** — dashboards and visualization
- **Docker / Docker Compose** — local and production setup

---

## Non-Goals (Initial Phase)

To keep the project focused and executable, the following are **explicitly out of scope** for the MVP:

- Custom UI
- Transaction, wallet, or financial analytics
- Machine learning or advanced anomaly detection
- Non-EVM blockchains
- Long-term historical data storage

---

## Getting Started

Coming soon.

Setup instructions and configuration examples will be added alongside the first functional components.

---

## Contributing

Feedback, ideas, and discussions are welcome.

The project is in an early stage, and architectural decisions are intentionally documented and open for iteration.

---

## License

MIT

