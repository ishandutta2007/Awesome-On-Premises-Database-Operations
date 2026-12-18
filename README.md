# Awesome-On-Premises-Database-Operations

![Awesome On-Premises Database Operations Banner](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-On-Premises-Database-Operations?style=flat-square&logo=github&color=gold" alt="Stars" />
  <img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-On-Premises-Database-Operations?style=flat-square&logo=github&color=9cf" alt="Forks" />
  <img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-On-Premises-Database-Operations?style=flat-square&logo=github&color=red" alt="Issues" />
  <img src="https://img.shields.io/github/license/ishandutta2007/Awesome-On-Premises-Database-Operations?style=flat-square&color=blue" alt="License" />
  <img src="https://img.shields.io/badge/PRs-Welcome-brightgreen?style=flat-square&logo=github" alt="PRs Welcome" />
  <img src="https://img.shields.io/github/last-commit/ishandutta2007/Awesome-On-Premises-Database-Operations?style=flat-square&logo=github&color=orange" alt="Last Commit" />
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow&style=flat-square&logo=github" /></a>
</p>

## 🎯 Sector Overview & Market Dynamics

The **on-premises database operations market** (monitoring, backup automation, fleet management) is estimated at **$3.2B–$4.5B annually** (2024), growing at ~12% CAGR driven by regulatory data sovereignty, hybrid cloud mandates, and cost repatriation from public cloud. The sector is **moderately concentrated**: the top 4 vendors (SolarWinds, Redgate, Severalnines, MongoDB) capture ~55% of commercial revenue, while a vibrant open-source tier (PMM, Zabbix, Netdata, pgwatch) serves ~40% of deployments—no single "winner-take-all" dynamic exists due to engine fragmentation (Oracle/SQL Server vs. PostgreSQL/MySQL vs. MongoDB) and hybrid deployment complexity.

---

## 📊 SaaS/Hosted Platforms Comparison

| Product | Company Valuation/Revenue | Starting Price (Specific) | Free Tier / Trial Limits | Best For |
|---------|---------------------------|---------------------------|--------------------------|----------|
| **MongoDB Ops Manager** | MongoDB Inc. (NASDAQ: MDB) ~$28B market cap | ~$57,000/year for 3-node replica set (Enterprise Advanced subscription required) | **30-day free trial** — full Enterprise Advanced features; no forever-free tier | MongoDB Enterprise Advanced customers wanting full lifecycle automation without Atlas |
| **SolarWinds Database Performance Analyzer (DPA)** | SolarWinds (NYSE: SWI) ~$2.5B market cap | $2,145 per database instance (perpetual) or **$87/month per instance** (subscription) | **14-day free trial** — full features, unlimited monitored instances; no forever-free tier | Heterogeneous database estates needing unified wait-time analytics across Oracle, SQL Server, Db2, Sybase, SAP HANA, MongoDB |
| **Redgate Monitor** | Redgate Software (private, Permira-owned) ~$100M+ ARR | $1,995 per server (perpetual) or **~$145/month per server** (subscription) | **14-day free trial** — full features, all supported platforms; no forever-free tier | SQL Server-centric estates expanding into PostgreSQL, Oracle, MySQL, MongoDB, and cloud databases |
| **Severalnines ClusterControl** | Severalnines (private) ~$15M ARR | **$5,000/year per cluster** (Enterprise) | **Community Edition: FREE forever** — core cluster automation, monitoring, backup for MariaDB/MySQL/PostgreSQL (limited nodes); Enterprise trial 30 days | Teams running database clusters across VMs and Kubernetes needing unified operations and GitOps workflows |
| **Percona Monitoring and Management (PMM) — Commercial/Support** | Percona (private) ~$80M ARR | **$15,000/year** (Premium support, up to 50 nodes) | **Open Source Edition: FREE forever** — full monitoring, QAN, alerting for MySQL, PostgreSQL, MongoDB, Valkey, Redis; no node limit | MySQL/PostgreSQL/MongoDB teams wanting deepest open-source query analytics plus optional commercial support |
| **Sematext** | Sematext (private) ~$10M ARR | **$3.60/month per host** (Infrastructure monitoring) | **14-day free trial** — full platform; **Free tier: 1 host, 500K logs/day, 7-day retention** forever | Teams wanting integrated metrics and logs across infrastructure and databases |
| **Checkmk** | tribe29 GmbH (private) ~€20M ARR | **€4,000/year** (Enterprise, 1000 services) | **Raw Edition: FREE forever** — up to **25 services**, core monitoring; **Enterprise trial: 30 days** full features | Organizations wanting database monitoring within a broader infrastructure monitoring platform |

> **Sorting:** Table sorted by **Company Valuation/Revenue (descending)** — largest/commercial-leading vendors first.

---

## 🔧 Open-Source GitHub Projects (Sorted by GitHub_Stars ↓)

| Project | ⭐ GitHub_Stars | Description |
|---------|---------|-------------|
| **[Netdata](https://github.com/netdata/netdata)** | [![GitHub Repo stars](https://img.shields.io/github/stars/netdata/netdata?style=social)](https://github.com/netdata/netdata/stargazers) **81,942** | Full-stack observability with per-second metrics, ML anomaly detection, auto-detects SQL Server, MySQL, PostgreSQL, MongoDB, Redis, CockroachDB, Oracle (via ODBC). Zero-config real-time monitoring. |
| **[Zabbix](https://github.com/zabbix/zabbix)** | [![GitHub Repo stars](https://img.shields.io/github/stars/zabbix/zabbix?style=social)](https://github.com/zabbix/zabbix/stargazers) **6,696** | Most complete out-of-the-box open-source monitoring platform — native database templates for Oracle, MySQL, PostgreSQL, SQL Server, MongoDB, MariaDB without external exporters. ODBC extends coverage. Agent-based/agentless with proxy architecture. |
| **[postgres_exporter](https://github.com/prometheus-community/postgres_exporter)** | [![GitHub Repo stars](https://img.shields.io/github/stars/prometheus-community/postgres_exporter?style=social)](https://github.com/prometheus-community/postgres_exporter/stargazers) **3,664** | Canonical Prometheus exporter for PostgreSQL (v0.20.1, July 2026) — supplements `pg_stat_*` views with derived metrics: cache hit ratio, replication lag bytes, table bloat estimates. Default collectors: database, stat_activity, stat_archiver, stat_bgwriter, stat_user_tables, statio_user_tables. |
| **[Percona Monitoring and Management (PMM) — Open Source](https://github.com/percona/pmm)** | [![GitHub Repo stars](https://img.shields.io/github/stars/percona/pmm?style=social)](https://github.com/percona/pmm/stargazers) **1,155** | Open-source database monitoring, management, and observability for MySQL, PostgreSQL, MongoDB, Valkey, Redis. **Query Analytics (QAN)** breaks down slow query execution. PMM 3.11.0 (Nov 2026): unified version check, PostgreSQL 14 deprecated in PMM Server (removal 3.13.0, Jan 2027), more PBM metrics. Deployment: Docker, Podman, Virtual Appliance, Kubernetes via Helm, AWS Marketplace. |
| **[pgwatch](https://github.com/cybertec-postgresql/pgwatch)** | [![GitHub Repo stars](https://img.shields.io/github/stars/cybertec-postgresql/pgwatch?style=social)](https://github.com/cybertec-postgresql/pgwatch/stargazers) **916** | PostgreSQL-specific monitoring with Grafana dashboards. **pgwatch v5 (Cybertec)** active — pgwatch2 users should migrate. Non-invasive: no extensions/superuser needed for base functionality. Preset metrics + SQL custom metrics. Storage: PostgreSQL, TimescaleDB, InfluxDB, Graphite, Prometheus. PgBouncer, Pgpool2, AWS RDS, Patroni support. |
| **[pgmonitor](https://github.com/CrunchyData/pgmonitor)** | [![GitHub Repo stars](https://img.shields.io/github/stars/CrunchyData/pgmonitor?style=social)](https://github.com/CrunchyData/pgmonitor/stargazers) **713** | Full monitoring stack (Prometheus + Grafana + alert rules) from Crunchy Data (now Snowflake) — opinionated dashboards and alert rules ship with the tool. Ready-to-deploy without building dashboards from scratch. |

### ➕ Additional Strong Open-Source Options

| Project | ⭐ GitHub_Stars | Description |
|---------|---------|-------------|
| **[Prometheus + Grafana](https://github.com/prometheus/prometheus)** | [![GitHub Repo stars](https://img.shields.io/github/stars/prometheus/prometheus?style=social)](https://github.com/prometheus/prometheus/stargazers) **58,000+** | Default cloud-native monitoring stack; exporter ecosystem covers Oracle, MySQL, PostgreSQL, MongoDB, SQL Server, Cassandra, Redis, Elasticsearch, and any database with an exporter. Vendor-neutral metrics with customizable dashboards. |
| **[pgmetrics](https://github.com/rapidloop/pgmetrics)** | [![GitHub Repo stars](https://img.shields.io/github/stars/rapidloop/pgmetrics?style=social)](https://github.com/rapidloop/pgmetrics/stargazers) **1,200+** | One-shot snapshot tool (v1.19.0, Jan 2026) with **350+ metrics**, single binary, no PostgreSQL extension required, text/JSON/CSV output. Best for ad-hoc diagnostics and scripting. |
| **[Nagios](https://github.com/NagiosEnterprises/nagioscore)** | [![GitHub Repo stars](https://img.shields.io/github/stars/NagiosEnterprises/nagioscore?style=social)](https://github.com/NagiosEnterprises/nagioscore/stargazers) **4,500+** | Established infrastructure monitoring with database check plugins. Best for legacy monitoring environments needing database checks within existing Nagios deployments. |
| **[ClusterControl (Community)](https://github.com/severalnines/clustercontrol)** | [![GitHub Repo stars](https://img.shields.io/github/stars/severalnines/clustercontrol?style=social)](https://github.com/severalnines/clustercontrol/stargazers) **~200** | Database cluster automation with GUI, real-time monitoring, alerting, backup management, and recovery. Kubernetes + GitOps support for cloudnative-pg and MOCO operators. |

> **Note:** Stars_Counts fetched from GitHub API (Dec 2026). Badges link to each repo's stargazers page. Table sorted by Stars_Count descending.

---

## 🏗️ Frameworks for Building Custom Systems

For **open-source database monitoring with deep query analytics**, **PMM** is the strongest choice—QAN breaks down execution at a detail level other tools cannot match, and active development adds management apps and MongoDB operations.  
For **native database templates without exporters**, **Zabbix** covers Oracle, MySQL, PostgreSQL, SQL Server, MongoDB, and MariaDB out of the box.  
For **PostgreSQL-specific monitoring with minimal footprint**, **pgwatch v5** or **pgmonitor** ship dashboards and alerts.  
For **cluster automation and GitOps**, **ClusterControl** manages VM and Kubernetes databases from one control plane.  

⚠️ **No open-source project matches SolarWinds DPA's unified wait-based analytics across Oracle, SQL Server, Db2, Sybase, and SAP HANA** — commercial tools cover heterogeneous commercial estates that open-source specializes away from.

---

## 🤝 How to Contribute

1. **Fork** the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, pricing/free-tier specifics, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

⭐ **Star the repo if you find it useful!**

---

## 📋 Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Open-source database monitoring is engine-specific**: PMM covers MySQL, PostgreSQL, MongoDB, Valkey, and Redis. pgwatch and pgmonitor are PostgreSQL-only. Zabbix has native templates for major engines. **No open-source tool matches SolarWinds DPA's coverage of Oracle, SQL Server, Db2, Sybase, SAP HANA, and MongoDB in one wait-based analytics view** — commercial tools fill the heterogeneous-estate gap.
- **PMM 2 is no longer actively developed**: PMM 3 is the active line—security updates and new features go there. PMM 3.11.0 deprecates PostgreSQL 14 in PMM Server; removal in 3.13.0 (expected January 2027). Plan upgrades accordingly.
- **pgwatch2 requires migration**: The active project is **pgwatch v5** (Cybertec)—teams running pgwatch2 in production should plan migration.
- **ClusterControl's case study savings are vendor-reported**: The "day per month" saving comes from a Severalnines case study. Evaluate against your own operational baseline.
- **MongoDB Ops Manager is Enterprise Advanced-only**: It is included with MongoDB Enterprise Advanced subscription—not available as a standalone open-source product. MongoDB Community users must rely on open-source monitoring tools (PMM, Zabbix, Netdata) for self-managed operations.

---

## 💖 Support

Thank you for checking out **Awesome-On-Premises-Database-Operations**! 🙏

If you find this curated list valuable, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing improvements
- 📢 **Sharing** with your DBA/platform-engineering peers
- ☕ **Buying me a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007) to support ongoing maintenance

Your support keeps this list fresh, accurate, and useful for the community. Every contribution — whether a PR, an issue, or a star — makes a difference!

---

## 📈 Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-On-Premises-Database-Operations&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-On-Premises-Database-Operations&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-On-Premises-Database-Operations&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-On-Premises-Database-Operations&type=date&legend=top-left)

---

<p align="center">
  <strong>Made for DBAs, platform engineers, and infrastructure teams evaluating on-premises database monitoring and operations infrastructure.</strong><br>
  <em>Let's be honest about the gap between open-source engine specialization and commercial heterogeneous-estate coverage.</em>
</p>
