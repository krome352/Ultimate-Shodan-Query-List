# 🔎 Shodan Filter Masterlist

> A structured reference to Shodan search filters, query syntax, network metadata, HTTP, SSL/TLS, SSH, and defensive attack-surface discovery.

![Shodan](https://img.shields.io/badge/Shodan-Search%20Reference-1f6feb?style=for-the-badge)
![Markdown](https://img.shields.io/badge/Format-GitHub%20Markdown-181717?style=for-the-badge)
![Purpose](https://img.shields.io/badge/Focus-OSINT%20%26%20Asset%20Discovery-238636?style=for-the-badge)

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Query Syntax](#-query-syntax)
- [General Filters](#-general-filters)
- [Network and Location Filters](#-network-and-location-filters)
- [Software and Vulnerability Filters](#-software-and-vulnerability-filters)
- [HTTP Filters](#-http-filters)
- [SSL/TLS Filters](#-ssltls-filters)
- [SSH Filters](#-ssh-filters)
- [Screenshot Filters](#-screenshot-filters)
- [Useful Search Queries](#-useful-search-queries)
- [Filter Discovery Through the API](#-filter-discovery-through-the-api)
- [Important Notes](#-important-notes)
- [Official Documentation](#-official-documentation)

---

## 📖 Overview

Shodan indexes information collected from internet-connected services. Its search engine lets you query service banners and associated metadata using filters.

A filter follows this general format:

```text
filter:value
```

Example:

```text
port:443 country:US
```

This query combines two conditions: port `443` and country code `US`.

**Important:** Shodan has multiple products and datasets. A filter available in Shodan Search may not be available in Shodan Trends. The reference below separates documented Trends filters from other commonly used Search filters.

---

## 🧠 Query Syntax

| Syntax | Example | Purpose |
|:---|:---|:---|
| `filter:value` | `port:443` | Filter by a specific property |
| `"..."` | `org:"Example Corporation"` | Quote values containing spaces |
| `,` | `product:Apache,nginx` | Match alternative values for a filter |
| `>` | `port:>1024` | Numeric greater-than comparison |
| `<` | `port:<1024` | Numeric less-than comparison |
| `>=` | `port:>=1024` | Numeric greater-than or equal comparison, where supported |
| `<=` | `port:<=1024` | Numeric less-than or equal comparison, where supported |

Multiple filters can be combined to narrow results:

```text
country:US port:443 product:nginx
```

Shodan's documented syntax supports comma-separated alternatives and numeric ranges. Check the official query guide for additional syntax details.

---

## 🌐 General Filters

| Filter | Example | Description |
|:---|:---|:---|
| `all` | `all:"example"` | Search across supported indexed fields |
| `asn` | `asn:AS15169` | Autonomous system number |
| `city` | `city:"Atlanta"` | City |
| `country` | `country:US` | Two-letter country code |
| `cpe` | `cpe:"cpe:/a:vendor:product"` | Common Platform Enumeration identifier |
| `has_ipv6` | `has_ipv6:true` | IPv6-related metadata |
| `hash` | `hash:123456789` | Service banner hash |
| `hostname` | `hostname:example.com` | Hostname |
| `ip` | `ip:203.0.113.10` | IP address |
| `isp` | `isp:"Example ISP"` | Internet service provider |
| `net` | `net:203.0.113.0/24` | Network range in CIDR notation |
| `org` | `org:"Example Organization"` | Organization |
| `os` | `os:Linux` | Identified operating system |
| `port` | `port:443` | Service port |
| `product` | `product:nginx` | Detected product |
| `region` | `region:"California"` | Region, where supported |
| `state` | `state:CA` | State metadata, where supported |
| `tag` | `tag:cloud` | Shodan tag |
| `version` | `version:1.2.3` | Detected software version |
| `has_ssl` | `has_ssl:true` | SSL-related metadata |
| `has_screenshot` | `has_screenshot:true` | Results with screenshot data |
| `vuln` | `vuln:CVE-2024-0000` | Match a specified vulnerability identifier, where supported |
| `has_vuln` | `has_vuln:true` | Vulnerability-related metadata |

---

## 📍 Network and Location Filters

| Filter | Example | Description |
|:---|:---|:---|
| `ip` | `ip:203.0.113.10` | Match an IP address |
| `net` | `net:203.0.113.0/24` | Match a CIDR range |
| `asn` | `asn:AS15169` | Match an autonomous system |
| `org` | `org:"Example Corporation"` | Match an organization |
| `isp` | `isp:"Example ISP"` | Match an ISP |
| `hostname` | `hostname:example.com` | Match a hostname |
| `country` | `country:GB` | Match a country code |
| `city` | `city:"London"` | Match a city |
| `state` | `state:NY` | Match state metadata |
| `region` | `region:"New York"` | Match region metadata |

### Common port reference

| Port | Common service |
|---:|:---|
| `21` | FTP |
| `22` | SSH |
| `25` | SMTP |
| `53` | DNS |
| `80` | HTTP |
| `110` | POP3 |
| `143` | IMAP |
| `443` | HTTPS |
| `445` | SMB |
| `587` | SMTP submission |
| `993` | IMAPS |
| `995` | POP3S |
| `1433` | Microsoft SQL Server |
| `3306` | MySQL |
| `3389` | RDP |
| `5432` | PostgreSQL |
| `5900` | VNC |
| `6379` | Redis |
| `8080` | Alternate HTTP |
| `8443` | Alternate HTTPS |
| `9200` | Elasticsearch, commonly |

> A port number alone does not prove which service is running. Validate the returned banner and protocol metadata.

---

## 🧩 Software and Vulnerability Filters

| Filter | Example | Description |
|:---|:---|:---|
| `product` | `product:OpenSSH` | Match a detected software product |
| `version` | `version:9.0` | Match a reported software version |
| `os` | `os:Linux` | Match operating-system metadata |
| `cpe` | `cpe:"cpe:/a:vendor:product"` | Match a CPE identifier |
| `vuln` | `vuln:CVE-2024-0000` | Search for vulnerability-related records |
| `has_vuln` | `has_vuln:true` | Match records with vulnerability metadata |

### Example queries

```text
product:nginx
```

```text
product:OpenSSH version:9.0
```

```text
cpe:"cpe:/a:vendor:product"
```

```text
has_vuln:true
```

**Interpretation note:** A reported version or vulnerability match is not proof that a device is exploitable. Confirm the software, configuration, patch status, and applicability before drawing conclusions.

---

## 🌍 HTTP Filters

| Filter | Example | Description |
|:---|:---|:---|
| `http.component` | `http.component:WordPress` | Detected web component |
| `http.component_category` | `http.component_category:CMS` | Web component category |
| `http.favicon.hash` | `http.favicon.hash:123456789` | Favicon hash |
| `http.html_hash` | `http.html_hash:123456789` | Indexed HTML hash |
| `http.robots_hash` | `http.robots_hash:123456789` | `robots.txt` hash |
| `http.securitytxt` | `http.securitytxt:true` | Security.txt-related metadata |
| `http.status` | `http.status:200` | HTTP status code |
| `http.title` | `http.title:"Login"` | Page title |
| `http.waf` | `http.waf:Cloudflare` | Detected web application firewall |

### Example queries

```text
http.title:"Login"
```

```text
http.status:403
```

```text
http.component:WordPress
```

```text
http.waf:Cloudflare
```

```text
http.securitytxt:true
```

---

## 🔐 SSL/TLS Filters

| Filter | Example | Description |
|:---|:---|:---|
| `ssl` | `ssl:example.com` | Search supported SSL/TLS fields |
| `ssl.alpn` | `ssl.alpn:h2` | Application-Layer Protocol Negotiation |
| `ssl.version` | `ssl.version:TLSv1.3` | Reported TLS version |
| `ssl.cert.fingerprint` | `ssl.cert.fingerprint:abcdef123456` | Certificate fingerprint |
| `ssl.cert.issuer.cn` | `ssl.cert.issuer.cn:"Example CA"` | Certificate issuer common name |
| `ssl.cert.subject.cn` | `ssl.cert.subject.cn:example.com` | Certificate subject common name |
| `ssl.cert.serial` | `ssl.cert.serial:123456789` | Certificate serial number |
| `ssl.jarm` | `ssl.jarm:examplehash` | JARM fingerprint |
| `ssl.ja3s` | `ssl.ja3s:examplehash` | JA3S fingerprint |

### Example queries

```text
ssl.cert.subject.cn:example.com
```

```text
ssl.cert.issuer.cn:"Example CA"
```

```text
ssl.version:TLSv1.3
```

```text
ssl.alpn:h2
```

> Certificate and fingerprint matching depends on indexed metadata and the exact filter implementation.

---

## 🔑 SSH Filters

| Filter | Example | Description |
|:---|:---|:---|
| `ssh.fingerprint` | `ssh.fingerprint:"SHA256:example"` | Match an SSH host-key fingerprint |

Example:

```text
ssh.fingerprint:"SHA256:example"
```

Use fingerprints for authorized asset correlation and inventory work. A fingerprint match alone does not establish the identity or trustworthiness of a host.

---

## 🖼️ Screenshot Filters

| Filter | Example | Description |
|:---|:---|:---|
| `has_screenshot` | `has_screenshot:true` | Find records with screenshot data |
| `screenshot.label` | `screenshot.label:desktop` | Match a screenshot classification label |

Example:

```text
has_screenshot:true
```

Screenshot availability and supported labels depend on the relevant Shodan product and dataset.

---

## 🔎 Useful Search Queries

The following are examples for learning query composition and conducting authorized inventory research. Replace example values with assets you own or are permitted to assess.

### 1. Search by hostname

```text
hostname:example.com
```

### 2. Search by domain

```text
domain:example.com
```

### 3. Search by organization

```text
org:"Example Organization"
```

### 4. Search HTTPS services

```text
port:443
```

### 5. Search for a web technology

```text
product:nginx
```

### 6. Search HTTP metadata

```text
http.title:"Dashboard"
```

### 7. Search certificate metadata

```text
ssl.cert.subject.cn:example.com
```

### 8. Combine multiple filters

```text
hostname:example.com port:443
```

### 9. Search screenshot-bearing records

```text
has_screenshot:true
```

### 10. Search vulnerability metadata

```text
has_vuln:true
```

---

## 🧰 Filter Discovery Through the API

**This is the authoritative way to obtain the live filter list for your account and the selected Shodan API product.**

Shodan documents the Search API endpoint:

```text
GET https://api.shodan.io/shodan/host/search/filters?key=YOUR_API_KEY
```

The Trends API has its own filter endpoint:

```text
GET https://trends.shodan.io/api/v1/search/filters?key=YOUR_API_KEY
```

These endpoints return filter names, not a complete tutorial for every filter. Use the corresponding product's documentation to learn each filter's supported values.

### Retrieve the main Search API filter list

Using `curl` with an API key stored in an environment variable:

```bash
curl -sS \
  "https://api.shodan.io/shodan/host/search/filters?key=${SHODAN_API_KEY}"
```

Set `SHODAN_API_KEY` in your local environment before running the command. Do not commit API keys to GitHub.

### Retrieve the Trends filter list

```bash
curl -sS \
  "https://trends.shodan.io/api/v1/search/filters?key=${SHODAN_API_KEY}"
```

> **Important:** The main Search API and Trends API expose different filter sets. Do not combine their results and label the combined list as universally supported.

---

## ⚠️ Important Notes

- Shodan indexes observed service information; results may be outdated.
- Filter availability can differ by product, dataset, and account permissions.
- A filter name appearing in one API does not guarantee that it works in every Shodan interface.
- Software version matches are not proof of vulnerability.
- Use Shodan responsibly for defensive research and authorized asset discovery.
- Never publish API keys, private tokens, or sensitive organization data in a public repository.

---

## 📚 Official Documentation

| Resource | Purpose |
|:---|:---|
| [Shodan Search Filters](https://www.shodan.io/search/filters) | Main search filter reference |
| [Search Query Fundamentals](https://help.shodan.io/the-basics/search-query-fundamentals) | Query syntax and filter behavior |
| [Shodan Book: Query Syntax](https://book.shodan.io/getting-started/query-syntax/) | Search syntax guide |
| [Shodan REST API](https://developer.shodan.io/api) | API endpoints and filter discovery |
| [Shodan Trends Filters](https://trends.shodan.io/search/filters) | Trends-specific filter reference |
| [Shodan Datapedia](https://datapedia.shodan.io/) | Banner fields and metadata |

---

<p align="center">
  <sub>Built for learning, OSINT, defensive security, and authorized attack-surface discovery.</sub>
</p>


################################################################################
#  SHODAN QUERIES — EXPOSURE & VULNERABILITY DISCOVERY CHEATSHEET
#
#  Purpose : Attack-surface discovery for education / authorized testing.
#  Author  : -
#  Version : 1.0
#  License : do what you want
#
#  DISCLAIMER
#  ----------
#  Every query here is passive. Nothing runs against anyone's host until you
#  start curling or scanning the results. Verify before you believe:
#    curl -skI https://<target>/        <- does it still exist / still serve
#    nuclei -u https://<target>/        <- only on hosts you're cleared for
#  Banners go stale. A hit means "this WAS exposed when indexed". That's all.
#
#  FILTERS THAT NEED A PAID / API MEMBERSHIP
#  ----------------------------------------
#    vuln:            CVE tags from Shodan's own detection
#    has_vuln:        same data, boolean form
#    ssl.cert.*       certificate field filters
#  Everything else works on a free account in the web UI (smaller page counts;
#  API result sets are bigger). vuln: data is wrong in BOTH directions —
#  lead generator, never a verdict.
#
#  NOISE REDUCTION (append to anything return-heavy)
#  -------------------------------------------------
#    -http.title:"Login" -http.title:"404" -http.html:"Domain Default page"
#    -http.title:"Welcome to nginx!"
#
#  SCOPING (prepend or append)
#  ---------------------------
#    country:DE
#    org:"Deutsche Telekom"
#    net:203.0.113.0/24
#    asn:AS3320
#    port:443
#    -port:80
#
#  FAVICON HASHES
#  --------------
#  The most reliable way to pin ONE product. Hashes drift between builds, so
#  recompute any that return zero hits:
#    shodan-hash file --favicon favicon.ico
#    (or mmh3.hash(base64(<128-byte favicon>)))
#
#  HOW THIS FILE IS ORGANIZED
#  --------------------------
#  Section by asset class. Higher section number does not mean rarer or better.
#  "Comments" (' prefix) explain what a hit gives you. Queries are unnumbered
#  so they grep and pipe cleanly.
################################################################################


################################################################################
# 01 — ADMIN PANELS & DASHBOARDS
# Unauthenticated or default-credential admin surfaces. Highest value section.
# Check /api/, /metrics, /debug and the login page's default creds first.
################################################################################

' Grafana — dashboards, often open /api/ and /metrics
http.title:"Grafana"

' Grafana, hash-based (title gets replaced by custom branding)
http.favicon.hash:2123863676

' Kibana — Elastic front end, index listing at /_cat/indices
http.title:"Kibana"

' Jenkins — script console = RCE if unauthenticated
http.title:"Dashboard [Jenkins]"

' Jenkins, hash-based
http.favicon.hash:81586312

' Jenkins manage page directly visible
http.title:"Jenkins" "Manage Jenkins"

' Jenkins response header leak
http.headers:"X-Jenkins"

' Jupyter Notebook — tokenless = code exec
http.title:"Jupyter Notebook"

' Portainer — Docker UI, full container control
http.title:"Portainer"

' Rancher — cluster manager
http.title:"Rancher"

' SonarQube — public projects = source code
http.title:"SonarQube"

' Nexus Repository Manager — artifact repos
http.title:"Nexus Repository Manager"

' JFrog Artifactory — same class
http.title:"Artifactory"

' Tomcat Manager — WAR deploy
http.title:"Tomcat Manager"

' Webmin — root-level admin, historic CVEs
http.title:"Webmin"

' Zabbix — monitoring, DB creds sit in the config
http.title:"Zabbix"

' Netdata — host metrics, routinely wide open
http.title:"Netdata"

' Prometheus — metric and label dumps, /api/v1/targets
http.favicon.hash:-1399433489

' Consul — service registry, K/V store readable
http.title:"Consul by HashiCorp"

' RabbitMQ management — queue contents, message bodies
http.title:"RabbitMQ Management"

' RabbitMQ over TLS
http.title:"RabbitMQ Management" ssl:"RabbitMQ"

' Apache Airflow — DAG source code + stored connections
http.title:"Apache Airflow"

' Metabase — BI tool, reaches into databases
http.title:"Metabase"

' Apache Superset — same class
http.title:"Apache Superset"

' MinIO console — object storage
http.title:"MinIO"

' Open WebUI — LLM front end, chat history
http.title:"Open WebUI"

' n8n — workflow automation, stored third-party creds
http.title:"n8n"

' Uptime Kuma — status pages
http.title:"Uptime Kuma"

' Home Assistant — home automation, full device control
http.title:"Home Assistant"

' Node-RED — flow editor, function nodes run code
http.title:"Node-RED"

' Rundeck — job runner, scheduled commands
http.title:"Rundeck"

' Traefik — reverse proxy dashboard, routing map
http.title:"Traefik"

' Kubernetes Dashboard — cluster control if tokenless
http.title:"Kubernetes Dashboard"


################################################################################
# 02 — DATABASES & DATA STORES
# Most pre-date auth defaults, or ship with auth off. Grep the banner for
# "unauthorized", "auth", "readonly" before assuming anything.
################################################################################

' MongoDB native port banner
port:27017 "MongoDB over HTTP on the native driver port"

' MongoDB without auth
product:MongoDB -"unauthorized"

' Elasticsearch — the classic, "You Know, for Search"
port:9200 "You Know, for Search"

' Elasticsearch with cluster fingerprint
port:9200 "cluster_name"

' Redis — INFO, KEYS *, CONFIG GET
port:6379 product:Redis

' Memcached — cache dump via stats/items
port:11211 product:Memcached

' CouchDB — admin party, /_all_dbs
port:5984 "Welcome"

' InfluxDB — time series
port:8086 "InfluxDB"

' Neo4j browser — graph DB
port:7474 "Neo4j"

' ArangoDB — multi-model
port:8529 "ArangoDB"

' RethinkDB admin console
port:28015 "RethinkDB"

' Cassandra — no auth by default
port:9042 "Cassandra"

' etcd — cluster state, frequently holds secrets
port:2379 "etcd"

' PostgreSQL direct port
port:5432 "PostgreSQL"

' MySQL direct port
port:3306 "MySQL"

' MSSQL direct port
port:1433 "MSSQL"

' Oracle listener
port:1521 "Oracle"

' Kibana on its default port
port:5601 http.title:"Kibana"

' MinIO S3-compatible API (not the console)
port:9000 "MinIO"

' WebLogic — Java app server, historic RCE chains
port:7001 "WebLogic"


################################################################################
# 03 — DEVOPS, CI/CD, CONTAINERS
# Self-hosted source control leaks code; CI servers leak secrets; container
# APIs are straight RCE. Treat every hit as "assume code exec, verify".
################################################################################

' GitLab — /explore lists projects, /api/v4 leaks more
http.title:"GitLab"

' GitLab, hash-based
http.favicon.hash:1265477436

' Gitea
http.title:"Gitea"

' Bitbucket — repos
http.title:"Bitbucket"

' Drone CI — pipeline config
http.title:"Drone"

' TeamCity — build server
http.title:"TeamCity"

' TeamCity, hash-based
http.favicon.hash:-1944119648

' Argo CD — GitOps, repo creds often plaintext
http.title:"Argo CD"

' Concourse CI
http.title:"Concourse"

' Woodpecker CI
http.title:"Woodpecker"

' Docker API, unauthenticated — /containers, /images
port:2375 "Docker"

' Docker API version endpoint
port:2375 "+/version"

' Docker daemon over TLS
port:2376 http.title:"Docker"

' Docker Registry — pull every image, then look inside
http.title:"Docker Registry"

' kube-apiserver — anonymous auth often enabled
port:6443 "kube-apiserver"

' kubelet — /pods and /exec
port:10250 "kubelet"

' kubelet read-only port
port:10255 "kubelet"

' Broad Kubernetes fingerprint
product:Kubernetes

' Consul HTTP API
port:8500 "Consul"

' HashiCorp Vault — check seal state at /v1/sys/health
port:8200 "Vault"

' Zipkin — trace data, internal service map
port:9411 "Zipkin"

' Grafana default port
port:3000 "Grafana"

' Jenkins CSRF crumb page
http.html:"Jenkins-Crumb"

' Apache Mesos scheduler UI
http.title:"Apache Mesos"

' Hadoop cluster UI
port:8080 http.title:"Hadoop"

' HDFS NameNode — browse the whole filesystem
port:9870 "NameNode"

' SeaweedFS object store
http.title:"SeaweedFS"


################################################################################
# 04 — FILE EXPOSURE, NAS, DIRECTORY LISTING
# Point these at a target before anything else; directory listings and .git
# are how you recover source without touching an app.
################################################################################

' Classic Apache directory listing
http.title:"Index of /"

' Generic listing on other servers
http.title:"Directory listing for"

' Exposed .git directory — full source recovery
http.html:"Index of /.git"

' Exposed .env — DB creds, API keys
http.html:"Index of /.env"

' Exposed backups directory
http.title:"Index of /backup"

' Anonymous FTP login accepted
port:21 "230 Login successful"

' FTP advertising anonymous access
port:21 "anonymous"

' vsftpd version fingerprint -> check against CVE list
product:vsftpd

' rsync module listing, no auth
port:873 "@RSYNCD"

' NFS exports, world-readable
port:2049 "NFS"

' Samba shares
product:Samba

' Synology DSM
http.title:"DiskStation"

' QNAP QTS — long CVE history
http.title:"QNAP"

' TrueNAS admin
http.title:"TrueNAS"

' OpenMediaVault admin
http.title:"OpenMediaVault"

' Nextcloud — cloud storage
http.title:"Nextcloud"

' Seafile — file sync
http.title:"Seafile"

' Paperless — scanned documents
http.title:"Paperless"


################################################################################
# 05 — CAMERAS, IoT, MEDIA
# Default creds are the norm here. Web UI first, then the RTSP stream.
################################################################################

' Generic IP camera
http.title:"Network Camera"

' Hikvision ISAPI
product:"Hikvision IP Camera"

' Hikvision web UI
http.html:"Netsurveillance"

' Generic DVR panel
http.title:"DVR"

' Generic NVR panel
http.title:"NVR"

' Blue Iris (Windows NVR software)
http.title:"Blue Iris"

' Raw MJPEG stream, no auth on the stream itself
http.html:"mjpg-streamer"

' GoAhead embedded server (huge IoT share)
product:"GoAhead WebServer"

' Axis cameras
http.title:"AXIS"

' Dahua SDK port
port:37777 "Dahua"

' webcamXP server
http.title:"webcamXP"

' Generic IPCam string
http.title:"IPCam"

' Frigate NVR UI
http.title:"Frigate"

' ZoneMinder NVR
http.title:"ZoneMinder"

' Shinobi NVR
http.title:"Shinobi"

' RTSP banner
port:554 "RTSP"

' Reolink cameras
http.title:"Reolink"

' Amcrest cameras
http.title:"Amcrest"

' TP-Link cameras
http.title:"TP-LINK" "Camera"

' Prusa 3D printer control
http.title:"Prusa"


################################################################################
# 06 — ROUTERS, FIREWALLS, VPN CONCENTRATORS
# Edge devices: admin panel, and the firmware version for known CVEs.
################################################################################

' MikroTik RouterOS
http.title:"RouterOS"

' MikroTik, alternate title
http.title:"MikroTik"

' Ubiquiti EdgeRouter
http.title:"EdgeOS"

' Ubiquiti UniFi controller
http.title:"UniFi"

' pfSense, hash-based
http.favicon.hash:-1199763420

' OPNsense
http.title:"OPNsense"

' Fortinet FortiGate admin
http.title:"FortiGate"

' Fortinet, hash-based
http.favicon.hash:-1028703694

' Sophos XG
http.title:"Sophos"

' Cisco IOS web UI
http.title:"Cisco IOS"

' ASUS home router
http.title:"ASUS" http.html:"router"

' Zyxel gear
http.title:"Zyxel"

' DrayTek
http.title:"DrayTek"

' Aruba access points
http.title:"Aruba"

' Ruckus access points
http.title:"Ruckus"

' Netgear
http.title:"NETGEAR"

' D-Link
http.title:"D-Link"

' F5 BIG-IP admin
http.title:"F5 BIG-IP"

' Citrix Gateway / NetScaler
http.title:"Citrix Gateway"

' Palo Alto GlobalProtect
http.title:"GlobalProtect"

' Pulse Secure VPN
http.title:"Pulse Secure"

' Pulse / Ivanti path fingerprint
http.html:"/dana-na/"

' SonicWall
http.title:"SonicWall"

' VMware vSphere / vCenter
http.title:"VMware"

' vSphere, hash-based
http.favicon.hash:1621371862


################################################################################
# 07 — REMOTE ACCESS
# Straight path to a shell or a desktop when creds are weak or absent.
################################################################################

' RDP
port:3389 product:"Remote Desktop"

' VNC — no password is alarmingly common
port:5900 "RFB"

' noVNC browser gateway
http.title:"noVNC"

' Apache Guacamole gateway
http.title:"Guacamole"

' guacd backend
port:4711 "Apache Guacamole"

' MeshCentral remote management
http.title:"MeshCentral"

' SSH version fingerprint -> correlate with CVEs
port:22 product:"OpenSSH"

' Telnet — plaintext
port:23 "Telnet"

' Tailscale admin console
http.title:"Tailscale"

' Shell In A Box — web shell
http.title:"Shell In A Box"


################################################################################
# 08 — PRINTERS & TELEPHONY
# Printers: PJL lets you read job history. PBX: extension enumeration, then
# call recordings in the web UI.
################################################################################

' Raw print port, "@PJL INFO STATUS"
port:9100 "PJL"

' CUPS admin
http.title:"CUPS"

' CUPS banner
product:CUPS

' HP LaserJet embedded web server
http.html:"HP LaserJet"

' HP EWS, hash-based
http.favicon.hash:905744673

' Xerox CentreWare
http.title:"Xerox"

' Ricoh WIM
http.title:"RICOH"

' Brother printer
http.title:"Brother"

' SIP — extension and user enumeration
port:5060 "SIP"

' FreePBX — call recordings often unauthenticated
http.title:"FreePBX"

' 3CX PBX
http.title:"3CX"

' Asterisk
http.title:"Asterisk"


################################################################################
# 09 — INDUSTRIAL, SCADA, BUILDING SYSTEMS
# Mostly no auth at all, because the protocol never had any.
################################################################################

' Modbus — read/write PLC registers
port:502 "Modbus"

' Broad Modbus fingerprint
product:Modbus

' Siemens S7
port:102 "S7"

' Siemens HMI
http.title:"Siemens"

' Generic SCADA panel
http.title:"SCADA"

' Ignition Gateway (Inductive Automation)
http.title:"Ignition Gateway"

' Tridium Niagara / TAC
http.title:"Niagara"

' BACnet building automation
port:47808 "BACnet"

' DNP3 utility protocol
port:20000 "DNP3"

' Generic HMI panel
http.title:"HMI"


################################################################################
# 10 — WEB SERVER LEFTOVERS & STACK FINGERPRINTS
# Stock pages and debug endpoints: proof nobody configured this box.
################################################################################

' phpinfo() — full config, absolute paths, module list
http.title:"phpinfo()"

' phpinfo() in the body
http.html:"phpinfo()"

' Untouched nginx default page
http.title:"Welcome to nginx!"

' Untouched Apache default page
http.html:"Test Page for the Apache HTTP Server"

' Untouched Ubuntu Apache page
http.title:"Apache2 Ubuntu Default Page"

' Stock IIS Windows Server page
http.title:"IIS Windows Server"

' Spring Boot whitelabel error -> probe /actuator
http.html:"Whitelabel Error Page"

' XAMPP welcome page
http.title:"XAMPP"

' Swagger UI — API docs, then call the endpoints live
http.title:"Swagger UI"

' swagger-ui.html path
http.html:"swagger-ui.html"

' GraphiQL — GraphQL introspection
http.html:"graphiql"

' nginx serving a default vhost on a real hostname
server:"nginx" http.title:"Default"

' WordPress fingerprint
http.component:"WordPress"

' WordPress plugin paths -> version comparison
http.html:"wp-content/plugins"

' Drupal fingerprint
http.component:"Drupal"

' Joomla fingerprint
http.html:"Joomla"

' Outlook Web Access
http.html:"/owa/"

' Exchange (ProxyShell / ProxyLogon surface)
http.title:"Exchange"

' X-Powered-By PHP header leak
http.headers:"X-Powered-By: PHP"


################################################################################
# 11 — VULNERABILITY-TAGGED (PAID MEMBERSHIP REQUIRED)
# Shodan's own detection data. Cross-check every hit against the real advisory
# before you claim anything. Not a verdict, a lead.
################################################################################

' Log4Shell
vuln:CVE-2021-44228

' Log4Shell, less login noise
vuln:CVE-2021-44228 -http.title:"Login"

' Spring4Shell
vuln:CVE-2022-22965

' ProxyShell (Exchange)
vuln:CVE-2021-34473

' ProxyLogon (Exchange)
vuln:CVE-2021-26855

' Confluence OGNL injection
vuln:CVE-2022-26134

' F5 iControl REST auth bypass
vuln:CVE-2022-1388

' CitrixBleed
vuln:CVE-2023-4966

' MOVEit transfer
vuln:CVE-2023-34362

' PAN-OS command injection
vuln:CVE-2024-3400

' vCenter arbitrary file upload
vuln:CVE-2021-21972

' ActiveMQ OpenWire RCE
vuln:CVE-2023-46604

' ScreenConnect auth bypass
vuln:CVE-2024-1709

' BlueKeep (RDP)
vuln:CVE-2019-0708

' Zerologon
vuln:CVE-2020-1472

' Grafana path traversal
vuln:CVE-2021-43798

' Grafana, any known CVE
has_vuln:true http.title:"Grafana"

' Jenkins CLI arbitrary file read
vuln:CVE-2024-23897

' Confluence privilege escalation
vuln:CVE-2023-22515

' Linux kernel container escape
vuln:CVE-2022-0185


################################################################################
# 12 — TLS & HEADER ODDITIES
# Expired and self-signed certs mean a box that answers but isn't maintained.
################################################################################

' Expired certificate
ssl.cert.expired:true

' Expired certificate, still serving 200
ssl.cert.expired:true http.status:200

' Self-signed cert on a live host -> internal box on the public internet
ssl.cert.self_signed:true http.status:200

' Legacy TLSv1 still offered
ssl.version:"TLSv1"

' Legacy TLSv1.1 still offered
ssl.version:"TLSv1.1"

' Cert CN is "localhost" -> never properly configured
ssl.cert.subject.cn:"localhost"

' Cert CN is a .local name -> internal naming scheme leaked
ssl.cert.subject.cn:"*.local"

' Cert CN says "admin"
ssl.cert.subject.cn:"admin"

' Admin panel behind Let's Encrypt
ssl.cert.issuer.cn:"Let's Encrypt" http.title:"Admin"

' Certificate text mentions Jenkins
ssl:"jenkins"


################################################################################
# 13 — WORKFLOW NOTES
#
# Triage order that actually works:
#   1. Directory listing / .git / .env        (cheapest, richest)
#   2. Stock default pages                    (nobody is watching these)
#   3. Admin panels with no auth              (Grafana, Jenkins, Portainer...)
#   4. Databases on their native port         (auth state in the banner)
#   5. vuln: tags                             (last, always verify)
#
# Per hit, before you touch it:
#   curl -skI https://target/               -> status, server, cert
#   curl -sk  https://target/robots.txt     -> paths the owner admitted to
#   dig +short target                       -> is it even theirs
#
# Heavy sections you MUST scope before paging:
#   "Index of /" , port:9200 , vuln:CVE-2021-44228 , ssl.cert.expired:true
#
# Legal: Shodan results are passive. Verification curls are light and usually
# fine. Anything past that (nuclei, ffuf, logins) is a request into a
# stranger's box — read their /security.txt, or stay boring and shallow.
################################################################################
# END
