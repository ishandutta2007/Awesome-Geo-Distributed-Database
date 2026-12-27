<p align="center">
  <img src="assets/banner.svg" alt="Awesome Geo-Distributed Database — Multi-Region Replication, Global Consistency, Edge Reads & Data Sovereignty" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Geo-Distributed-Database/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Geo-Distributed-Database?style=flat-square&logo=github&color=gold" alt="GitHub_Stars" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🌍 Awesome Geo-Distributed Database

**Curated List of Geo-Distributed Databases, Multi-Region SaaS Platforms & Open-Source Distributed SQL/NoSQL Projects**  
*Focused on Multi-Region Replication, Raft/Paxos Consensus, Global Consistency, Low-Latency Edge Reads & Data Sovereignty (GDPR / DPDP)*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Geo-Distributed Databases**. These databases span multiple geographic regions and availability zones, offering Raft/Paxos consensus, active-active multi-master replication, geo-partitioning for data residency compliance, and ultra-low-latency global reads and writes.

> **SEO Keywords:** Geo-Distributed Database, Multi-Region Database, Distributed SQL, NewSQL, Active-Active Replication, Edge SQLite, Raft Consensus, Data Sovereignty, Cloud Spanner Alternatives, CockroachDB, YugabyteDB, TiDB, Turso, libSQL.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)

---

## 📊 Sector Overview & Market Dynamics

The global distributed database market is estimated at **$14.7B–$17.9B in 2026** (with broader cloud-distributed data architectures exceeding $25B) and is projected to reach **$60B–$93B by the early-to-mid 2030s** (15%–22.5% CAGR), driven by low-latency edge workloads, multi-cloud resilience, and strict data sovereignty laws (GDPR, DPDP). The sector is **moderately fragmented**: hyperscalers (AWS, Google, Microsoft) hold strong share within their native cloud ecosystems, while specialized distributed SQL/NoSQL vendors (MongoDB, Cockroach Labs, PingCAP, Yugabyte, Turso) compete aggressively on multi-cloud portability, developer experience, and open-source adoption.

---

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Company Size (Revenue / Valuation) | Starting Price | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- | :--- |
| **[Amazon DynamoDB Global Tables](https://amazon.com)** | Fully managed multi-region, multi-active NoSQL key-value and document database delivering fast local read and write performance across AWS regions. | **~$2.9T+ Market Cap** (~$650B–$710B+ annual revenue) | $0.095/RCU-mo & $0.475/WCU-mo (or $0.125/1M reads on-demand) + $0.25/GB-mo | **Always Free:** 25 GB storage, 25 RCUs, 25 WCUs, 25 replicated WCUs (2 regions), 2.5M stream reads/mo |
| **[Google Cloud Spanner](https://google.com)** | Globally distributed, strongly consistent relational database utilizing TrueTime atomic clocks for external consistency and unlimited horizontal scale across continents. | **~$3.56T Market Cap** (~$360B–$403B annual revenue) | ~$60–$75/mo (100 Processing Units) + $0.30/GB-mo storage | **90-day Free Trial:** Up to 10 GB storage on a Spanner Free Trial instance (plus $300 GCP trial credits for new accounts) |
| **[Azure Cosmos DB](https://microsoft.com)** | Turnkey globally distributed multi-model database offering active-active multi-region writes, five tunable consistency levels, and single-digit millisecond latency SLAs. | **~$3.44T Market Cap** (~$270B annual revenue) | ~$5.84/mo (100 RU/s provisioned) or $0.25/1M RUs serverless + $0.25/GB-mo | **Free Forever (1/subscription):** 1,000 RU/s provisioned throughput and 25 GB storage |
| **[MongoDB Atlas Global Clusters](https://mongodb.com)** | Managed cloud document database supporting zone sharding to pin data to specific geographic regions for low-latency local reads/writes and regulatory compliance. | **~$22.7B–$24.5B Market Cap** (~$2.5B annual revenue) | Flex tier from ~$8/mo; Dedicated from ~$57/mo | **Free Forever (M0):** 512 MB storage, shared vCPU/RAM, 100 ops/sec |
| **[CockroachDB Cloud (Multi-Region)](https://cockroachlabs.com)** | Serverless and dedicated distributed SQL database featuring declarative multi-region abstractions, survival goals, and Raft-based consensus. | **$5B Valuation** (~$100M–$160M+ ARR) | Basic Serverless from $0/mo (usage-based beyond free tier) | **Free Forever (Basic):** 50M Request Units (RUs)/mo and 10 GiB storage/mo |
| **[TiDB Cloud](https://pingcap.com)** | Managed HTAP (Hybrid Transactional/Analytical Processing) MySQL-compatible database supporting multi-region placement rules and cross-cloud replication. | **$3B Valuation** (PingCAP) | Starter Serverless from ~$0.10/1M RUs + $0.20/GiB-mo row storage | **Free Forever (Starter):** Up to 5 instances, 5 GiB OLTP + 5 GiB OLAP storage and 50M RUs/mo per instance |
| **[YugabyteDB Aeon](https://yugabyte.com)** | Managed PostgreSQL-compatible distributed SQL service supporting synchronous multi-region replication, xCluster async replication, and geo-partitioning. | **$1.3B Valuation** (~$45M–$110M annual revenue) | Standard tier from $125/vCPU/mo | **Free Forever (Sandbox/Serverless):** 1 free cluster (up to 2 vCPU, 4 GB RAM, 10 GB storage; auto-pauses after 10 days of inactivity) |
| **[PlanetScale](https://planetscale.com)** | MySQL-compatible serverless database platform built on Vitess offering global read-only regions, non-blocking schema changes, and horizontal sharding. | **~$565M+ Peak Valuation** (~$10M–$15M ARR) | $5/mo (PS-5 single-node); $15/mo (HA); $39/mo (MySQL Vitess) | **No permanent free tier** (discontinued; entry-level paid plans start at $5/mo) |
| **[Turso](https://turso.tech)** | Edge-hosted distributed database built on libSQL (open-source fork of SQLite) replicating data closer to users worldwide for sub-millisecond edge reads. | **~$10M–$27M Valuation** (~$3M+ ARR) | Developer plan from $4.99/mo (billed annually); Scaler from $29/mo | **Free Forever:** 100 databases, 5 GB total storage, 500M row reads/mo, 10M row writes/mo |
| **[Fauna](https://fauna.com)** | Serverless, globally distributed document-relational database providing strict serializability via Calvin consensus and native GraphQL/FQL APIs. | *Managed service shut down May 30, 2025* | *Service discontinued* (historically $150/mo Startup) | *Service discontinued* (historically 1–5 GB storage, 100k read / 50k write ops) |

---

## 🛠️ Open-Source GitHub Projects

Sorted by GitHub Stars_Count (descending):

- **[etcd](https://github.com/etcd-io/etcd)** <a href="https://github.com/etcd-io/etcd/stargazers"><img src="https://img.shields.io/github/stars/etcd-io/etcd?style=social&color=white" alt="etcd stars"></a>  
  CNCF graduated distributed, reliable key-value store using Raft consensus for strongly consistent configuration and metadata coordination across regions.

- **[ClickHouse](https://github.com/ClickHouse/ClickHouse)** <a href="https://github.com/ClickHouse/ClickHouse/stargazers"><img src="https://img.shields.io/github/stars/ClickHouse/ClickHouse?style=social&color=white" alt="ClickHouse stars"></a>  
  High-performance, column-oriented distributed SQL database management system supporting multi-region replication and real-time analytical queries at petabyte scale.

- **[TiDB (PingCAP)](https://github.com/pingcap/tidb)** <a href="https://github.com/pingcap/tidb/stargazers"><img src="https://img.shields.io/github/stars/pingcap/tidb?style=social&color=white" alt="TiDB stars"></a>  
  Open-source distributed NewSQL database combining MySQL compatibility, Raft-based TiKV storage, and flexible Placement Rules in SQL for geographic data pinning.

- **[SurrealDB](https://github.com/surrealdb/surrealdb)** <a href="https://github.com/surrealdb/surrealdb/stargazers"><img src="https://img.shields.io/github/stars/surrealdb/surrealdb?style=social&color=white" alt="SurrealDB stars"></a>  
  Open-source multi-model cloud and edge database supporting distributed TiKV/FoundationDB storage backends for multi-region deployments.

- **[CockroachDB](https://github.com/cockroachdb/cockroach)** <a href="https://github.com/cockroachdb/cockroach/stargazers"><img src="https://img.shields.io/github/stars/cockroachdb/cockroach?style=social&color=white" alt="CockroachDB stars"></a>  
  Cloud-native, PostgreSQL-compatible distributed SQL database built on Raft consensus with native geo-partitioning and survivable multi-region architectures.

- **[Dragonfly](https://github.com/dragonflydb/dragonfly)** <a href="https://github.com/dragonflydb/dragonfly/stargazers"><img src="https://img.shields.io/github/stars/dragonflydb/dragonfly?style=social&color=white" alt="Dragonfly stars"></a>  
  Modern, multi-threaded open-source in-memory datastore compatible with Redis/Memcached APIs, engineered for high-throughput distributed caching.

- **[Dolt](https://github.com/dolthub/dolt)** <a href="https://github.com/dolthub/dolt/stargazers"><img src="https://img.shields.io/github/stars/dolthub/dolt?style=social&color=white" alt="Dolt stars"></a>  
  Git-like versioned SQL database (MySQL-compatible) supporting distributed cloning, branching, merging, and multi-region replication.

- **[Neon](https://github.com/neondatabase/neon)** <a href="https://github.com/neondatabase/neon/stargazers"><img src="https://img.shields.io/github/stars/neondatabase/neon?style=social&color=white" alt="Neon stars"></a>  
  Open-source serverless PostgreSQL separating compute and storage with multi-region read replicas, copy-on-write branching, and scale-to-zero efficiency.

- **[Vitess](https://github.com/vitessio/vitess)** <a href="https://github.com/vitessio/vitess/stargazers"><img src="https://img.shields.io/github/stars/vitessio/vitess?style=social&color=white" alt="Vitess stars"></a>  
  CNCF graduated open-source clustering and horizontal sharding system for MySQL capable of scaling massive multi-region workloads across cloud providers.

- **[rqlite](https://github.com/rqlite/rqlite)** <a href="https://github.com/rqlite/rqlite/stargazers"><img src="https://img.shields.io/github/stars/rqlite/rqlite?style=social&color=white" alt="rqlite stars"></a>  
  Lightweight, open-source distributed relational database written in Go that uses SQLite as its storage engine and Raft for cross-region consensus.

- **[PouchDB](https://github.com/pouchdb/pouchdb)** <a href="https://github.com/pouchdb/pouchdb/stargazers"><img src="https://img.shields.io/github/stars/pouchdb/pouchdb?style=social&color=white" alt="PouchDB stars"></a>  
  Open-source JavaScript database that runs inside browsers and Node.js, syncing seamlessly with CouchDB clusters for offline-first, globally distributed apps.

- **[libSQL (Turso Open Source)](https://github.com/tursodatabase/libsql)** <a href="https://github.com/tursodatabase/libsql/stargazers"><img src="https://img.shields.io/github/stars/tursodatabase/libsql?style=social&color=white" alt="libSQL stars"></a>  
  Open-source, open-contribution fork of SQLite engineered for embedded replicas, HTTP/WebSocket remote access, and global edge synchronization.

- **[TiKV](https://github.com/tikv/tikv)** <a href="https://github.com/tikv/tikv/stargazers"><img src="https://img.shields.io/github/stars/tikv/tikv?style=social&color=white" alt="TiKV stars"></a>  
  CNCF graduated distributed transactional key-value database powered by Raft consensus, serving as the distributed storage engine for TiDB and other cloud-native systems.

- **[FoundationDB](https://github.com/apple/foundationdb)** <a href="https://github.com/apple/foundationdb/stargazers"><img src="https://img.shields.io/github/stars/apple/foundationdb?style=social&color=white" alt="FoundationDB stars"></a>  
  Open-source, distributed, transactional key-value store engineered for strict ACID guarantees across multi-region clusters and high fault tolerance.

- **[ScyllaDB](https://github.com/scylladb/scylladb)** <a href="https://github.com/scylladb/scylladb/stargazers"><img src="https://img.shields.io/github/stars/scylladb/scylladb?style=social&color=white" alt="ScyllaDB stars"></a>  
  High-throughput, low-latency C++ rewrite of Apache Cassandra utilizing a shard-per-core architecture and multi-region active-active replication.

- **[Citus (PostgreSQL Extension)](https://github.com/citusdata/citus)** <a href="https://github.com/citusdata/citus/stargazers"><img src="https://img.shields.io/github/stars/citusdata/citus?style=social&color=white" alt="Citus stars"></a>  
  Open-source extension transforming PostgreSQL into a horizontally distributed database with distributed tables, shard rebalancing, and multi-region read replicas.

- **[FerretDB](https://github.com/FerretDB/FerretDB)** <a href="https://github.com/FerretDB/FerretDB/stargazers"><img src="https://img.shields.io/github/stars/FerretDB/FerretDB?style=social&color=white" alt="FerretDB stars"></a>  
  Open-source MongoDB wire-protocol proxy backed by PostgreSQL/DocumentDB, enabling self-hosted geo-distributed document workloads without proprietary licensing.

- **[YugabyteDB](https://github.com/yugabyte/yugabyte-db)** <a href="https://github.com/yugabyte/yugabyte-db/stargazers"><img src="https://img.shields.io/github/stars/yugabyte/yugabyte-db?style=social&color=white" alt="YugabyteDB stars"></a>  
  High-performance, 100% open-source (Apache 2.0) PostgreSQL-compatible distributed SQL database supporting synchronous multi-AZ/multi-region and async xCluster replication.

- **[ElectricSQL](https://github.com/electric-sql/electric)** <a href="https://github.com/electric-sql/electric/stargazers"><img src="https://img.shields.io/github/stars/electric-sql/electric?style=social&color=white" alt="ElectricSQL stars"></a>  
  Local-first Postgres-to-SQLite sync engine powering globally distributed, reactive client applications.

- **[Apache Cassandra](https://github.com/apache/cassandra)** <a href="https://github.com/apache/cassandra/stargazers"><img src="https://img.shields.io/github/stars/apache/cassandra?style=social&color=white" alt="Apache Cassandra stars"></a>  
  Battle-tested open-source wide-column NoSQL database featuring masterless ring architecture, tunable consistency, and native multi-datacenter replication.

- **[Apache CouchDB](https://github.com/apache/couchdb)** <a href="https://github.com/apache/couchdb/stargazers"><img src="https://img.shields.io/github/stars/apache/couchdb?style=social&color=white" alt="Apache CouchDB stars"></a>  
  Open-source JSON document database renowned for its conflict-resolving multi-master replication protocol ideal for disconnected edge and geo-distributed nodes.

- **[Apache Ignite](https://github.com/apache/ignite)** <a href="https://github.com/apache/ignite/stargazers"><img src="https://img.shields.io/github/stars/apache/ignite?style=social&color=white" alt="Apache Ignite stars"></a>  
  Distributed in-memory computing platform and transactional database supporting cross-datacenter replication.

- **[LiteFS (Fly.io)](https://github.com/superfly/litefs)** <a href="https://github.com/superfly/litefs/stargazers"><img src="https://img.shields.io/github/stars/superfly/litefs?style=social&color=white" alt="LiteFS stars"></a>  
  FUSE-based distributed file system that transparently replicates SQLite databases across globally distributed application nodes for fast local reads.

- **[CrateDB](https://github.com/crate/crate)** <a href="https://github.com/crate/crate/stargazers"><img src="https://img.shields.io/github/stars/crate/crate?style=social&color=white" alt="CrateDB stars"></a>  
  Distributed SQL database for real-time analytics and time-series data across geographically dispersed nodes.

- **[Dqlite (Canonical)](https://github.com/canonical/dqlite)** <a href="https://github.com/canonical/dqlite/stargazers"><img src="https://img.shields.io/github/stars/canonical/dqlite?style=social&color=white" alt="Dqlite stars"></a>  
  Embeddable, high-availability C-SQLite engine powered by C-Raft, designed for fault-tolerant, edge-to-cloud distributed clusters.

- **[Tarantool](https://github.com/tarantool/tarantool)** <a href="https://github.com/tarantool/tarantool/stargazers"><img src="https://img.shields.io/github/stars/tarantool/tarantool?style=social&color=white" alt="Tarantool stars"></a>  
  High-performance in-memory computing platform and distributed NoSQL/SQL database with Lua application server and multi-master replication.

- **[Corrosion (Fly.io)](https://github.com/superfly/corrosion)** <a href="https://github.com/superfly/corrosion/stargazers"><img src="https://img.shields.io/github/stars/superfly/corrosion?style=social&color=white" alt="Corrosion stars"></a>  
  CRDT-based gossip state synchronization service built on SQLite for globally distributed clusters.

- **[pgEdge (Spock Multi-Master)](https://github.com/pgEdge/spock)** <a href="https://github.com/pgEdge/spock/stargazers"><img src="https://img.shields.io/github/stars/pgEdge/spock?style=social&color=white" alt="pgEdge Spock stars"></a>  
  Open-source multi-master (active-active) logical replication extension for standard PostgreSQL enabling low-latency geo-distributed write nodes with conflict resolution.

---

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit a PR with a short explanation.

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Geo-distributed databases must be configured carefully to comply with regional data sovereignty and residency regulations (GDPR, India DPDP Act, HIPAA, CCPA).
- Self-hosted multi-region deployments require careful attention to cross-region network latency, clock synchronization (NTP/PTP), split-brain prevention, and CAP theorem trade-offs.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Geo-Distributed-Database&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Geo-Distributed-Database&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome-Geo-Distributed-Database**! 🙌  
If you found this curated list helpful, please consider:
- ⭐ **Starring** the repository
- 🍴 **Forking** and contributing new projects
- 📢 **Sharing** it with fellow distributed systems engineers and architects

<a href="https://github.com/sponsors/ishandutta2007">
  <img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-Sponsor%20on%20GitHub-ea4aaa?style=for-the-badge&logo=githubsponsors&logoColor=white" alt="Sponsor on GitHub" />
</a>

---

**Made for distributed systems architects, backend engineers, SREs, and open-source developers.**  
Let's make global data infrastructure more resilient, low-latency, and open. 🌐

## ⭐ Star History

<a href="https://star-history.com/#ishandutta2007/Awesome-Geo-Distributed-Database&Timeline" align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ishandutta2007_Awesome-Geo-Distributed-Database_growth.svg">
    <img alt="Star History Chart" src="assets/ishandutta2007_Awesome-Geo-Distributed-Database_growth.svg">
  </picture>
</a>
