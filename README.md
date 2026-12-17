# Awesome-On-Premises-Database-Operations

# Top On-Premises Database Operations Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Self-Managed Database Monitoring, Backup Automation & Fleet Operations*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **On-Premises Database Operations**. These tools help DBAs and platform teams monitor database health, automate backups and failover, manage cluster topology, and troubleshoot performance—all within infrastructure they control, without handing data or credentials to a cloud vendor.

**Examples** include MongoDB Ops Manager, Percona Monitoring and Management (PMM), Severalnines ClusterControl, SolarWinds DPA, Redgate Monitor, Sematext, Zabbix, Checkmk, Nagios, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine open-source presence**, led by **Percona Monitoring and Management (PMM)**—an open-source solution for MySQL, PostgreSQL, MongoDB, Valkey, and Redis with Query Analytics (QAN) that breaks down query execution at a detail level general-purpose monitors cannot match . **Zabbix** provides native database templates without requiring external exporters . **pgwatch** (v5, Cybertec) offers PostgreSQL-specific monitoring with Grafana dashboards and agentless collection . **ClusterControl** (Severalnines) automates database cluster deployment, backup scheduling, and failover across VM and Kubernetes environments . The gap versus commercial tools is **broad multi-database coverage with deep query analytics**—SolarWinds DPA supports Oracle, SQL Server, Db2, Sybase, SAP HANA, and MongoDB in a single wait-based analytics view , while open-source tools tend to specialize.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[MongoDB Ops Manager](https://www.mongodb.com/products/ops-manager)**  
  **Enterprise-grade self-managed MongoDB operations**—automates deployment, upgrades, backup, scaling, and monitoring on your own infrastructure . **Performance Advisor** identifies slow queries and recommends indexes and schema improvements; **Data Explorer** lets you view data directly from Ops Manager . **Backup**: cluster-wide snapshots and continuous incremental backups with **point-in-time recovery** . **REST API** for programmatic access; **Kubernetes Operator** for deployment . **Best for**: MongoDB Enterprise Advanced customers wanting full lifecycle automation without Atlas.

- **[SolarWinds Database Performance Analyzer (DPA)](https://www.solarwinds.com/database-performance-analyzer)**  
  **Wait-based analytics** that identify and prioritize issues causing the most wait time for end users . **Agentless architecture** uses less than 1% of production resources . **Coverage**: Oracle, SQL Server, Db2, Sybase, MySQL, MariaDB, PostgreSQL, SAP HANA, AWS RDS/Aurora, Azure SQL, Google Cloud SQL, and **MongoDB 7.0/8.0 (Tech Preview)** . **Table advisors** identify inefficient queries; **index advisors** identify missing indexes . **Best for**: heterogeneous database estates needing unified wait-time analytics across commercial and open-source engines.

- **[Redgate Monitor](https://www.redgate.com/products/monitor/)**  
  **Cross-database monitoring** evolving from SQL Server specialist to multi-platform: PostgreSQL (2023), Oracle, MySQL, MongoDB (2025), Google Cloud SQL (2026) . **CIS compliance templates** certified to run checks accurately against SQL Server instances . **Cloud migration advice** recommends AWS instance sizes based on workload history—one customer cut sizing time by 75%+ . **PostgreSQL depth**: wait statistics, Query Plan Compare, Configuration advice tab, pgBackRest backup monitoring with RPO view, Aurora PostgreSQL and AlloyDB coverage . **Best for**: SQL Server-centric estates expanding into PostgreSQL and cloud databases.

- **[Severalnines ClusterControl](https://www.severalnines.com/clustercontrol/)**  
  **Database cluster automation** for MariaDB Galera, MySQL, PostgreSQL, and more—GUI for centralized node management, real-time performance monitoring, alerting, backup management, and recovery . **Case study**: APAC payment gateway team saved **at least a day per month** using ClusterControl's GUI and automation; resolved resource-intensive queries via observability suite . **Kubernetes + GitOps** (GA): manage cloudnative-pg (PostgreSQL) and MOCO (MySQL) operators from one control plane with Argo CD integration . **Best for**: teams running database clusters across VMs and Kubernetes needing unified operations and GitOps workflows.

- **[Percona Monitoring and Management (PMM) — Commercial/Support](https://www.percona.com/software/database-tools/percona-monitoring-and-management)**  
  Open-source core with commercial support options. **Query Analytics (QAN)** identifies slow queries and breaks down execution—"a level of detail that the other tools do not match" . **PMM 3** adds **database management apps**: run MySQL backups and send diagnostic results to Percona Support directly from PMM without SSH access . **Operations for MongoDB** (early access): single view of all MongoDB clusters, services, and nodes; install Percona Server for MongoDB on empty nodes without SSH . **Best for**: MySQL/PostgreSQL/MongoDB teams wanting the deepest open-source query analytics plus optional commercial support.

- **[Sematext](https://sematext.com/)**  
  Monitoring and logging platform with database integrations. **Best for**: teams wanting integrated metrics and logs across infrastructure and databases.

- **[Checkmk](https://checkmk.com/)**  
  Unified infrastructure monitoring with database checks. **Best for**: organizations wanting database monitoring within a broader infrastructure monitoring platform.

## Open-Source GitHub Projects

- **[Percona Monitoring and Management (PMM) — Open Source](https://github.com/percona/pmm)**  
  **Open-source database monitoring, management, and observability** for MySQL, PostgreSQL, MongoDB, Valkey, and Redis—on-premises, cloud, or hybrid . **Query Analytics (QAN)**: slow query identification and execution breakdown . **PMM 3.11.0** (November 2026): unified version check per database (MySQL, MongoDB, PostgreSQL) replacing separate EOL/CVE/unsupported checks; **PostgreSQL 14 deprecated** in PMM Server (removal in 3.13.0, January 2027); more **Percona Backup for MongoDB (PBM)** metrics . **Deployment**: Docker, Podman, Virtual Appliance, Kubernetes via Helm, AWS Marketplace . **Resource requirements**: ~1 GB storage per monitored node per week retention (default 30 days); 2 GB RAM per node minimum (20 nodes handled with 16 GB) . **Best for**: database teams wanting the strongest open-source query analytics and active development.

- **[Zabbix](https://github.com/zabbix/zabbix)**  
  **Most complete out-of-the-box open-source monitoring platform**—unlike Prometheus, **native database templates** handle Oracle, MySQL, PostgreSQL, SQL Server, MongoDB, and MariaDB without external exporters . **ODBC interface** extends coverage to almost anything else. **Agent-based and agentless** options with proxy architecture for large deployments; **multi-level alerting** with escalations, dependencies, and maintenance windows . **Best for**: teams wanting database monitoring without building exporter pipelines—native templates cover major engines.

- **[pgwatch](https://github.com/cybertec-postgresql/pgwatch)**  
  **PostgreSQL-specific monitoring** relying on Grafana dashboards for UI . **Active project**: pgwatch v5 (Cybertec) at github.com/cybertec-postgresql/pgwatch—teams running pgwatch2 should plan migration . **Non-invasive setup**: no extensions or superuser rights required for base functionality—unprivileged users can get good overview of database activities . **Preset metric configurations** covering performance-critical PostgreSQL Statistics Collector data; **SQL-based custom metric definitions** . **Storage options**: PostgreSQL, TimescaleDB, InfluxDB, Graphite, or Prometheus scraping . **PgBouncer, Pgpool2, AWS RDS, Patroni support** with automatic member discovery . **Best for**: PostgreSQL teams wanting deep, extensible monitoring with minimal database-side footprint.

- **[pgmonitor](https://github.com/CrunchyData/pgmonitor)**  
  **Full monitoring stack** (Prometheus + Grafana + alert rules) from Crunchy Data (now Snowflake)—**opinionated dashboards and alert rules** ship with the tool . **Best for**: PostgreSQL teams wanting a ready-to-deploy monitoring stack without building dashboards from scratch.

- **[postgres_exporter](https://github.com/prometheus-community/postgres_exporter)**  
  **Canonical Prometheus exporter for PostgreSQL** (v0.20.1, July 2026)—supplements `pg_stat_*` views with derived metrics: cache hit ratio, replication lag bytes, table bloat estimates . **Default-enabled collectors** include database, stat_activity, stat_archiver, stat_bgwriter, stat_user_tables, statio_user_tables . **Best for**: teams already on Prometheus/Grafana wanting standardized PostgreSQL metrics collection.

- **[ClusterControl (Community/Open Source)](https://github.com/severalnines/clustercontrol)**  
  **Database cluster automation** with GUI, real-time monitoring, alerting, backup management, and recovery . **Kubernetes + GitOps** support for cloudnative-pg and MOCO operators . **Best for**: teams wanting open-source cluster operations across MariaDB Galera, MySQL, and PostgreSQL.

### Additional Strong Open-Source Options

- **Netdata** — Per-second metrics with on-device anomaly detection and automatic baselining; auto-detects databases including SQL Server, MySQL, PostgreSQL, MongoDB, Redis, Memcached, CockroachDB, Oracle (via ODBC) . **Best for**: zero-configuration real-time monitoring with ML anomaly detection.
- **Prometheus + Grafana** — Default cloud-native monitoring stack; exporter ecosystem covers Oracle, MySQL, PostgreSQL, MongoDB, SQL Server, Cassandra, Redis, Elasticsearch, and any database with an exporter . **Best for**: teams wanting vendor-neutral metrics with customizable dashboards.
- **pgmetrics** — One-shot snapshot tool (v1.19.0, January 2026) with **350+ metrics**, single binary, no PostgreSQL extension required, text/JSON/CSV output . **Best for**: ad-hoc diagnostics and scripting.
- **Nagios** — Established infrastructure monitoring with database check plugins. **Best for**: legacy monitoring environments needing database checks within existing Nagios deployments.

**Frameworks for building custom systems**: For **open-source database monitoring with deep query analytics**, **PMM** is the strongest choice—QAN breaks down execution at a detail level other tools cannot match , and active development adds management apps and MongoDB operations . For **native database templates without exporters**, **Zabbix** covers Oracle, MySQL, PostgreSQL, SQL Server, MongoDB, and MariaDB out of the box . For **PostgreSQL-specific monitoring with minimal footprint**, **pgwatch v5** or **pgmonitor** ship dashboards and alerts . For **cluster automation and GitOps**, **ClusterControl** manages VM and Kubernetes databases from one control plane . **No open-source project matches SolarWinds DPA's unified wait-based analytics across Oracle, SQL Server, Db2, Sybase, and SAP HANA** —commercial tools cover heterogeneous commercial estates that open-source specializes away from.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Open-source database monitoring is engine-specific**: PMM covers MySQL, PostgreSQL, MongoDB, Valkey, and Redis . pgwatch and pgmonitor are PostgreSQL-only . Zabbix has native templates for major engines . **No open-source tool matches SolarWinds DPA's coverage of Oracle, SQL Server, Db2, Sybase, SAP HANA, and MongoDB in one wait-based analytics view** . Commercial tools fill the heterogeneous-estate gap.
- **PMM 2 is no longer actively developed**: PMM 3 is the active line—security updates and new features go there . PMM 3.11.0 deprecates PostgreSQL 14 in PMM Server; removal in 3.13.0 (expected January 2027) . Plan upgrades accordingly.
- **pgwatch2 requires migration**: The active project is **pgwatch v5** (Cybertec)—teams running pgwatch2 in production should plan migration .
- **ClusterControl's case study savings are vendor-reported**: The "day per month" saving comes from a Severalnines case study . Evaluate against your own operational baseline.
- **MongoDB Ops Manager is Enterprise Advanced-only**: It is included with MongoDB Enterprise Advanced subscription—not available as a standalone open-source product . MongoDB Community users must rely on open-source monitoring tools (PMM, Zabbix, Netdata) for self-managed operations.

---

**Made for DBAs, platform engineers, and infrastructure teams evaluating on-premises database monitoring and operations infrastructure.**  
Let's be honest about the gap between open-source engine specialization and commercial heterogeneous-estate coverage.
