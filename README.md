# Awesome-Geo-Distributed-Database
# Awesome-Geo-Distributed-Database

## Top Geo-Distributed Database Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Multi-Region Replication, Global Consistency, Low-Latency Edge Reads & Data Sovereignty*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Geo-Distributed Databases**. These databases span multiple geographic regions and availability zones, offering Raft/Paxos consensus, active-active multi-master replication, geo-partitioning for data residency compliance (GDPR/DPDP), and ultra-low-latency global reads and writes.



**Examples** include MongoDB Global Clusters, Google Cloud Spanner, CockroachDB Multi-Region, Azure Cosmos DB, YugabyteDB, PlanetScale, Fauna, Turso, TiDB Cloud, and DynamoDB Global Tables (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosted distributed SQL, multi-region NoSQL, edge SQLite replication, and active-active PostgreSQL — ideal for distributed systems engineers, architects, and developers building resilient, globally scaled applications without vendor lock-in.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Platform | Description | Starting Price | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- |
| **[MongoDB Atlas Global Clusters](https://mongodb.com)** | Managed cloud document database supporting zone sharding to pin data to specific geographic regions for low-latency local reads/writes and regulatory compliance. | Flex tier from ~$8/mo; Dedicated from ~$57/mo | **Free Forever (M0):** 512 MB storage, shared vCPU/RAM, 100 ops/sec |
| **[Google Cloud Spanner](https://google.com)** | Globally distributed, strongly consistent relational database utilizing TrueTime atomic clocks for external consistency and unlimited horizontal scale across continents. | ~$60–$75/mo (100 Processing Units) + $0.30/GB-mo storage | **90-day Free Trial:** Up to 10 GB storage on a Spanner Free Trial instance (plus $300 GCP trial credits for new accounts) |
| **[CockroachDB Cloud (Multi-Region)](https://cockroachlabs.com)** | Serverless and dedicated distributed SQL database featuring declarative multi-region abstractions, survival goals, and Raft-based consensus. | Basic Serverless from $0/mo (usage-based beyond free tier) | **Free Forever (Basic):** 50M Request Units (RUs)/mo and 10 GiB storage/mo |
| **[Azure Cosmos DB](https://microsoft.com)** | Turnkey globally distributed multi-model database offering active-active multi-region writes, five tunable consistency levels, and single-digit millisecond latency SLAs. | ~$5.84/mo (100 RU/s provisioned) or $0.25/1M RUs serverless + $0.25/GB-mo | **Free Forever (1/subscription):** 1,000 RU/s provisioned throughput and 25 GB storage |
| **[YugabyteDB Aeon](https://yugabyte.com)** | Managed PostgreSQL-compatible distributed SQL service supporting synchronous multi-region replication, xCluster async replication, and geo-partitioning. | Standard tier from $125/vCPU/mo | **Free Forever (Sandbox/Serverless):** 1 free cluster (up to 2 vCPU, 4 GB RAM, 10 GB storage; auto-pauses after 10 days of inactivity) |
| **[PlanetScale](https://planetscale.com)** | MySQL-compatible serverless database platform built on Vitess offering global read-only regions, non-blocking schema changes, and horizontal sharding. | $5/mo (PS-5 single-node); $15/mo (HA); $39/mo (MySQL Vitess) | **No permanent free tier** (discontinued; entry-level paid plans start at $5/mo) |
| **[Fauna](https://fauna.com)** | Serverless, globally distributed document-relational database providing strict serializability via Calvin consensus and native GraphQL/FQL APIs. | *Managed service shut down May 30, 2025* (historically $150/mo Startup) | *Service discontinued* (historically 1–5 GB storage, 100k read / 50k write ops) |
| **[Turso](https://turso.tech)** | Edge-hosted distributed database built on libSQL (open-source fork of SQLite) replicating data closer to users worldwide for sub-millisecond edge reads. | Developer plan from $4.99/mo (billed annually); Scaler from $29/mo | **Free Forever:** 100 databases, 5 GB total storage, 500M row reads/mo, 10M row writes/mo |
| **[TiDB Cloud](https://pingcap.com)** | Managed HTAP (Hybrid Transactional/Analytical Processing) MySQL-compatible database supporting multi-region placement rules and cross-cloud replication. | Starter Serverless from ~$0.10/1M RUs + $0.20/GiB-mo row storage | **Free Forever (Starter):** Up to 5 instances, 5 GiB OLTP + 5 GiB OLAP storage and 50M RUs/mo per instance |
| **[Amazon DynamoDB Global Tables](https://amazon.com)** | Fully managed multi-region, multi-active NoSQL key-value and document database delivering fast local read and write performance across AWS regions. | $0.095/RCU-mo & $0.475/WCU-mo (or $0.125/1M reads on-demand) + $0.25/GB-mo | **Always Free:** 25 GB storage, 25 RCUs, 25 WCUs, 25 replicated WCUs (2 regions), 2.5M stream reads/mo |





## Open-Source GitHub Projects



- **[CockroachDB](https://github.com)**  

  Cloud-native, PostgreSQL-compatible distributed SQL database built on Raft consensus with native geo-partitioning and survivable multi-region architectures.



- **[YugabyteDB](https://github.com)**  

  High-performance, 100% open-source (Apache 2.0) PostgreSQL-compatible distributed SQL database supporting synchronous multi-AZ/multi-region and async xCluster replication.



- **[TiDB (PingCAP)](https://github.com)**  

  Open-source distributed NewSQL database combining MySQL compatibility, Raft-based TiKV storage, and flexible Placement Rules in SQL for geographic data pinning.



- **[Vitess](https://github.com)**  

  CNCF graduated open-source clustering and horizontal sharding system for MySQL capable of scaling massive multi-region workloads across cloud providers.



- **[Citus (PostgreSQL Extension)](https://github.com)**  

  Open-source extension transforming PostgreSQL into a horizontally distributed database with distributed tables, shard rebalancing, and multi-region read replicas.



- **[libSQL (Turso Open Source)](https://github.com)**  

  Open-source, open-contribution fork of SQLite engineered for embedded replicas, HTTP/WebSocket remote access, and global edge synchronization.



- **[LiteFS (Fly.io)](https://github.com)**  

  FUSE-based distributed file system that transparently replicates SQLite databases across globally distributed application nodes for fast local reads.



- **[rqlite](https://github.com)**  

  Lightweight, open-source distributed relational database written in Go that uses SQLite as its storage engine and Raft for cross-region consensus.



- **[Dqlite (Canonical)](https://github.com)**  

  Embeddable, high-availability C-SQLite engine powered by C-Raft, designed for fault-tolerant, edge-to-cloud distributed clusters.



- **[Apache Cassandra](https://github.com)**  

  Battle-tested open-source wide-column NoSQL database featuring masterless ring architecture, tunable consistency, and native multi-datacenter replication.



- **[ScyllaDB](https://github.com)**  

  High-throughput, low-latency C++ rewrite of Apache Cassandra utilizing a shard-per-core architecture and multi-region active-active replication.



- **[Apache CouchDB](https://github.com)**  

  Open-source JSON document database renowned for its conflict-resolving multi-master replication protocol ideal for disconnected edge and geo-distributed nodes.



- **[PouchDB](https://github.com)**  

  Open-source JavaScript database that runs inside browsers and Node.js, syncing seamlessly with CouchDB clusters for offline-first, globally distributed apps.



- **[FerretDB](https://github.com)**  

  Open-source MongoDB wire-protocol proxy backed by PostgreSQL/DocumentDB, enabling self-hosted geo-distributed document workloads without proprietary licensing.



- **[pgEdge (Spock Multi-Master)](https://github.com)**  

  Open-source multi-master (active-active) logical replication extension for standard PostgreSQL enabling low-latency geo-distributed write nodes with conflict resolution.



- **[Neon](https://github.com)**  

  Open-source serverless PostgreSQL separating compute and storage with multi-region read replicas, copy-on-write branching, and scale-to-zero efficiency.



- **[SurrealDB](https://github.com)**  

  Open-source multi-model cloud and edge database supporting distributed TiKV/FoundationDB storage backends for multi-region deployments.



- **[FoundationDB](https://github.com)**  

  Open-source, distributed, transactional key-value store engineered for strict ACID guarantees across multi-region clusters and high fault tolerance.



- **[etcd](https://github.com)**  

  CNCF graduated distributed, reliable key-value store using Raft consensus for strongly consistent configuration and metadata coordination across regions.



- **[Dragonfly / KeyDB](https://github.com)**  

  Modern, multi-threaded open-source in-memory datastore compatible with Redis/Memcached APIs, supporting multi-region active-active replication (KeyDB) and high-throughput caching.



### Additional Strong Open-Source Options



- **[ElectricSQL & PowerSync](https://github.com)** for local-first Postgres-to-SQLite sync engines powering globally distributed client apps.

- **[Corrosion (Fly.io)](https://github.com)** for CRDT-based gossip state synchronization across globally distributed clusters.

- **[Apache Ignite](https://github.com)** for distributed in-memory computing and cross-datacenter transactional storage.

- **[CrateDB](https://github.com)** for distributed SQL analytics and time-series data across geographically dispersed nodes.

- Many community **PostgreSQL Logical Replication**, **Patroni**, and **KubeBlocks** operators for automated multi-region database orchestration on Kubernetes.



**Frameworks for building custom systems**: Combine **YugabyteDB** or **CockroachDB** (core geo-distributed SQL) with **libSQL / LiteFS** (edge read replicas), **KeyDB / Dragonfly** (distributed caching), and **KubeBlocks** or **CloudNativePG** for automated multi-region Kubernetes orchestration.



## How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

- Geo-distributed databases must be configured carefully to comply with regional data sovereignty and residency regulations (GDPR, India DPDP Act, HIPAA, CCPA).

- Self-hosted multi-region deployments require careful attention to cross-region network latency, clock synchronization (NTP/PTP), split-brain prevention, and CAP theorem trade-offs.



---



**Made for distributed systems architects, backend engineers, SREs, and open-source developers.**  

Let's make global data infrastructure more resilient, low-latency, and open.

## ⭐ Star History

<a href="https://star-history.com/#ishandutta2007/Awesome-Geo-Distributed-Database&Timeline" align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ishandutta2007_Awesome-Geo-Distributed-Database_growth.svg">
    <img alt="Star History Chart" src="assets/ishandutta2007_Awesome-Geo-Distributed-Database_growth.svg">
  </picture>
</a>
