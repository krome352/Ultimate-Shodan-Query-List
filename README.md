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

🔎 Shodan Exposure Query Masterlist

    220+ copy-paste queries for surfacing exposed admin panels, databases, CI/CD, storage, cameras, edge devices and known-CVE hosts. Built for OSINT and authorized attack-surface discovery.

Shodan
Markdown
Purpose
Scope
📑 Table of Contents

    Overview
    Rules of Engagement
    Noise Reduction & Scoping
    Favicon Hash Workflow
    Admin Panels & Dashboards
    Databases & Data Stores
    DevOps, CI/CD & Containers
    File Exposure, NAS & Directory Listing
    Cameras, IoT & Media
    Routers, Firewalls & VPN
    Remote Access
    Printers & Telephony
    Industrial, SCADA & Building Systems
    Web Server Leftovers & Stack Fingerprints
    Vulnerability-Tagged Queries
    TLS & Header Oddities
    Triage Workflow
    Important Notes
    Further Reading

📖 Overview
Shodan indexes banners from internet-facing services — HTTP titles, TLS certs, protocol fingerprints, product strings. Every query below targets configuration exposure: a box answering with something it probably shouldn't.
Each table gives a query and what a hit tells you. Queries are unnumbered so they grep and pipe cleanly.
What these are: leads. What they are not: proof. Banners are stale by design — a hit means this was exposed when Shodan last crawled it, which may be months ago.

    Shodan's free web UI shows small page counts per query; API result sets are larger. Every query here works on a free account.

⚖️ Rules of Engagement
		
1. Query	Run filters in the web UI or API	None — passive
2. Verify	curl -skI https://target/	One request, light
3. Probe	curl -sk https://target/robots.txt	One request, light
4. Scan	nuclei -u https://target/	Active, thousands of requests
5. Test	Login attempts, payloads	Minimal, but now you're touching

    Discovery is passive and free of consequence. Anything from step 4 onward is a request into someone else's machine — check their security.txt first, or stay boring and shallow.

🔇 Noise Reduction & Scoping
Sections 1, 2 and 14 alone return hundreds of thousands of raw hits. Scope before you page.
Append to cut junk:

Text

-http.title:"Login" -http.title:"404" -http.html:"Domain Default page" -http.title:"Welcome to nginx!"

Prepend or append to scope:

Text

country:DE
org:"Deutsche Telekom"
asn:AS3320
net:203.0.113.0/24
port:443
-port:80

Combined example:

Text

http.title:"Grafana" org:"Example Corp" -http.title:"Login"

🧬 Favicon Hash Workflow
A title match breaks the moment someone rebrands a panel. The favicon hash survives it — the most reliable way to pin one specific product.

Bash

# Recompute a hash if a listed one returns zero hits
shodan-hash file --favicon favicon.ico

Or manually: mmh3.hash(base64.b64encode(<first 128 bytes of favicon>)). Hashes drift between builds and majors, so treat a zero-hit hash as version drift, not a dead product.
🛠️ Admin Panels & Dashboards
Highest-value section. Unauthenticated or default-credential admin surfaces. Probe /api/, /metrics, /debug and the login page's default creds before moving on.
	
http.title:"Grafana"	Dashboards; /api/ and /metrics often open
http.favicon.hash:2123863676	Grafana, branding-proof
http.title:"Kibana"	Elastic front end; /_cat/indices lists everything
http.title:"Dashboard [Jenkins]"	Script console — RCE when unauthenticated
http.favicon.hash:81586312	Jenkins, branding-proof
http.title:"Jenkins" "Manage Jenkins"	Manage page visible without a login
http.headers:"X-Jenkins"	Version leak in the response header
http.title:"Jupyter Notebook"	Tokenless instance = code execution
http.title:"Portainer"	Docker UI, full container control
http.title:"Rancher"	Cluster manager
http.title:"SonarQube"	Public projects = source code
http.title:"Nexus Repository Manager"	Artifact repository
http.title:"Artifactory"	Same class
http.title:"Tomcat Manager"	WAR deployment
http.title:"Webmin"	Root-level admin, long CVE history
http.title:"Zabbix"	Monitoring; DB creds in the config
http.title:"Netdata"	Host metrics, routinely wide open
http.favicon.hash:-1399433489	Prometheus; /api/v1/targets
http.title:"Consul by HashiCorp"	Service registry, readable K/V store
http.title:"RabbitMQ Management"	Queue contents, message bodies
http.title:"RabbitMQ Management" ssl:"RabbitMQ"	Same over TLS
http.title:"Apache Airflow"	DAG source and stored connections
http.title:"Metabase"	BI tool wired into databases
http.title:"Apache Superset"	Same class
http.title:"MinIO"	Object storage console
http.title:"Open WebUI"	LLM front end, chat history
http.title:"n8n"	Workflow automation, third-party creds stored
http.title:"Uptime Kuma"	Status pages
http.title:"Home Assistant"	Home automation, device control
http.title:"Node-RED"	Flow editor; function nodes execute code
http.title:"Rundeck"	Job runner, scheduled commands
http.title:"Traefik"	Reverse proxy dashboard, routing map
http.title:"Kubernetes Dashboard"	Cluster control when tokenless
🗄️ Databases & Data Stores
Many predate auth defaults or ship with auth off. Read the banner for unauthorized, auth, readonly before assuming anything.
	
port:27017 "MongoDB over HTTP on the native driver port"	Unauthenticated MongoDB
product:MongoDB -"unauthorized"	Mongo without auth
port:9200 "You Know, for Search"	Open Elasticsearch
port:9200 "cluster_name"	Elasticsearch with cluster fingerprint
port:6379 product:Redis	Redis — INFO, KEYS *, CONFIG GET
port:11211 product:Memcached	Cache dump via stats items
port:5984 "Welcome"	CouchDB admin party, /_all_dbs
port:8086 "InfluxDB"	Time-series database
port:7474 "Neo4j"	Graph database browser
port:8529 "ArangoDB"	Multi-model database
port:28015 "RethinkDB"	Admin console
port:9042 "Cassandra"	No auth by default
port:2379 "etcd"	Cluster state, frequently holds secrets
port:5432 "PostgreSQL"	Direct DB port
port:3306 "MySQL"	Direct DB port
port:1433 "MSSQL"	Direct DB port
port:1521 "Oracle"	Oracle listener
port:5601 http.title:"Kibana"	Index listing on the default port
port:9000 "MinIO"	S3-compatible API
port:7001 "WebLogic"	Java app server, historic RCE chains
🚀 DevOps, CI/CD & Containers
Source control leaks code, CI leaks secrets, container APIs are straight RCE. Assume code execution and go verify.
	
http.title:"GitLab"	/explore lists projects, /api/v4 more
http.favicon.hash:1265477436	GitLab, branding-proof
http.title:"Gitea"	Same class
http.title:"Bitbucket"	Repositories
http.title:"Drone"	Pipeline configuration
http.title:"TeamCity"	Build server
http.favicon.hash:-1944119648	TeamCity, branding-proof
http.title:"Argo CD"	GitOps; repo creds often plaintext
http.title:"Concourse"	CI server
http.title:"Woodpecker"	CI server
port:2375 "Docker"	Unauthenticated Docker API — /containers, /images
port:2375 "+/version"	API version endpoint
port:2376 http.title:"Docker"	Daemon over TLS
http.title:"Docker Registry"	Pull every image, then look inside
port:6443 "kube-apiserver"	Anonymous auth frequently enabled
port:10250 "kubelet"	/pods and /exec
port:10255 "kubelet"	Read-only kubelet port
product:Kubernetes	Broad cluster fingerprint
port:8500 "Consul"	Consul HTTP API
port:8200 "Vault"	Seal state at /v1/sys/health
port:9411 "Zipkin"	Trace data, internal service map
port:3000 "Grafana"	Grafana on its default port
http.html:"Jenkins-Crumb"	CSRF crumb page exposed
http.title:"Apache Mesos"	Scheduler UI
port:8080 http.title:"Hadoop"	Cluster UI
port:9870 "NameNode"	HDFS — browse the whole filesystem
http.title:"SeaweedFS"	Object store
📂 File Exposure, NAS & Directory Listing
Point these at a target first. Directory listings and .git recover source without touching an app.
	
http.title:"Index of /"	Apache directory listing
http.title:"Directory listing for"	Same on other servers
http.html:"Index of /.git"	Full source recovery
http.html:"Index of /.env"	DB creds, API keys
http.title:"Index of /backup"	Backups
port:21 "230 Login successful"	Anonymous FTP accepted
port:21 "anonymous"	FTP advertising anonymous access
product:vsftpd	Version fingerprint for CVE correlation
port:873 "@RSYNCD"	rsync module listing, no auth
port:2049 "NFS"	World-readable exports
product:Samba	SMB shares
http.title:"DiskStation"	Synology DSM
http.title:"QNAP"	QNAP QTS, long CVE history
http.title:"TrueNAS"	NAS admin
http.title:"OpenMediaVault"	NAS admin
http.title:"Nextcloud"	Cloud storage
http.title:"Seafile"	File sync
http.title:"Paperless"	Scanned documents
📹 Cameras, IoT & Media
Default creds are the norm. Web UI first, then the stream.
	
http.title:"Network Camera"	Generic IP camera
product:"Hikvision IP Camera"	Hikvision ISAPI
http.html:"Netsurveillance"	Hikvision web UI
http.title:"DVR"	DVR panel
http.title:"NVR"	NVR panel
http.title:"Blue Iris"	Windows NVR software
http.html:"mjpg-streamer"	Raw MJPEG, unauthenticated stream
product:"GoAhead WebServer"	Embedded server, huge IoT share
http.title:"AXIS"	Axis cameras
port:37777 "Dahua"	Dahua SDK port
http.title:"webcamXP"	Camera server
http.title:"IPCam"	Generic
http.title:"Frigate"	NVR web UI
http.title:"ZoneMinder"	Linux NVR
http.title:"Shinobi"	NVR UI
port:554 "RTSP"	RTSP banner
http.title:"Reolink"	Reolink cameras
http.title:"Amcrest"	Amcrest cameras
http.title:"TP-LINK" "Camera"	TP-Link cameras
http.title:"Prusa"	3D printer control
🛡️ Routers, Firewalls & VPN
Edge devices — admin panel plus firmware version for known CVEs.
	
http.title:"RouterOS"	MikroTik
http.title:"MikroTik"	MikroTik, alternate title
http.title:"EdgeOS"	Ubiquiti EdgeRouter
http.title:"UniFi"	Ubiquiti controller
http.favicon.hash:-1199763420	pfSense
http.title:"OPNsense"	OPNsense
http.title:"FortiGate"	Fortinet admin
http.favicon.hash:-1028703694	Fortinet
http.title:"Sophos"	Sophos XG
http.title:"Cisco IOS"	IOS web UI
http.title:"ASUS" http.html:"router"	ASUS home router
http.title:"Zyxel"	Zyxel gear
http.title:"DrayTek"	DrayTek
http.title:"Aruba"	Aruba access points
http.title:"Ruckus"	Ruckus access points
http.title:"NETGEAR"	Netgear
http.title:"D-Link"	D-Link
http.title:"F5 BIG-IP"	BIG-IP admin
http.title:"Citrix Gateway"	NetScaler VPN
http.title:"GlobalProtect"	Palo Alto VPN portal
http.title:"Pulse Secure"	Pulse VPN
http.html:"/dana-na/"	Pulse / Ivanti path fingerprint
http.title:"SonicWall"	SonicWall
http.title:"VMware"	vSphere / vCenter
http.favicon.hash:1621371862	vSphere
🖥️ Remote Access
A direct path to a shell or desktop when creds are weak or absent.
	
port:3389 product:"Remote Desktop"	RDP
port:5900 "RFB"	VNC — no password is alarmingly common
http.title:"noVNC"	Browser VNC gateway
http.title:"Guacamole"	Apache Guacamole gateway
port:4711 "Apache Guacamole"	guacd backend
http.title:"MeshCentral"	Remote management panel
port:22 product:"OpenSSH"	SSH version fingerprint
port:23 "Telnet"	Telnet, plaintext
http.title:"Tailscale"	Tailscale admin console
http.title:"Shell In A Box"	Web shell
🖨️ Printers & Telephony
Printers leak job history via PJL. PBX panels allow extension enumeration and often expose call recordings.
	
port:9100 "PJL"	Raw print port, @PJL INFO STATUS
http.title:"CUPS"	CUPS admin
product:CUPS	CUPS banner
http.html:"HP LaserJet"	HP embedded web server
http.favicon.hash:905744673	HP EWS
http.title:"Xerox"	Xerox CentreWare
http.title:"RICOH"	Ricoh WIM
http.title:"Brother"	Brother printer
port:5060 "SIP"	Extension and user enumeration
http.title:"FreePBX"	Call recordings often unauthenticated
http.title:"3CX"	3CX PBX
http.title:"Asterisk"	Asterisk
🏭 Industrial, SCADA & Building Systems
Mostly no authentication at all — the protocols never had any.
	
port:502 "Modbus"	Read/write PLC registers
product:Modbus	Broad fingerprint
port:102 "S7"	Siemens S7
http.title:"Siemens"	Siemens HMI
http.title:"SCADA"	Generic SCADA panel
http.title:"Ignition Gateway"	Inductive Automation
http.title:"Niagara"	Tridium / TAC
port:47808 "BACnet"	Building automation
port:20000 "DNP3"	Utility protocol
http.title:"HMI"	Generic HMI panel
🧱 Web Server Leftovers & Stack Fingerprints
Stock pages and debug endpoints — proof nobody configured the box.
	
http.title:"phpinfo()"	Full config, absolute paths, modules
http.html:"phpinfo()"	Same, body match
http.title:"Welcome to nginx!"	Untouched nginx default page
http.html:"Test Page for the Apache HTTP Server"	Untouched Apache default page
http.title:"Apache2 Ubuntu Default Page"	Untouched Ubuntu host
http.title:"IIS Windows Server"	Stock IIS page
http.html:"Whitelabel Error Page"	Spring Boot — probe /actuator
http.title:"XAMPP"	XAMPP welcome page
http.title:"Swagger UI"	API docs, then call endpoints live
http.html:"swagger-ui.html"	Same, path match
http.html:"graphiql"	GraphQL introspection
server:"nginx" http.title:"Default"	Default vhost on a real hostname
http.component:"WordPress"	CMS fingerprint
http.html:"wp-content/plugins"	Plugin paths, version comparison
http.component:"Drupal"	Drupal fingerprint
http.html:"Joomla"	Joomla fingerprint
http.html:"/owa/"	Outlook Web Access
http.title:"Exchange"	Exchange — ProxyShell / ProxyLogon surface
http.headers:"X-Powered-By: PHP"	PHP header leak
🐞 Vulnerability-Tagged Queries

    Paid or API membership required. These read Shodan's own detection data, which is wrong in both directions. Cross-check every hit against the real advisory. A lead, never a verdict.

	
vuln:CVE-2021-44228	Log4Shell
vuln:CVE-2021-44228 -http.title:"Login"	Log4Shell, less login noise
vuln:CVE-2022-22965	Spring4Shell
vuln:CVE-2021-34473	ProxyShell
vuln:CVE-2021-26855	ProxyLogon
vuln:CVE-2022-26134	Confluence OGNL injection
vuln:CVE-2022-1388	F5 iControl REST auth bypass
vuln:CVE-2023-4966	CitrixBleed
vuln:CVE-2023-34362	MOVEit
vuln:CVE-2024-3400	PAN-OS command injection
vuln:CVE-2021-21972	vCenter arbitrary file upload
vuln:CVE-2023-46604	ActiveMQ OpenWire RCE
vuln:CVE-2024-1709	ScreenConnect auth bypass
vuln:CVE-2019-0708	BlueKeep
vuln:CVE-2020-1472	Zerologon
vuln:CVE-2021-43798	Grafana path traversal
has_vuln:true http.title:"Grafana"	Grafana with any known CVE
vuln:CVE-2024-23897	Jenkins CLI file read
vuln:CVE-2023-22515	Confluence privilege escalation
vuln:CVE-2022-0185	Linux kernel container escape
🔐 TLS & Header Oddities

    ssl.cert.* filters need a paid membership.

Expired and self-signed certs mean a box that answers but isn't maintained.
	
ssl.cert.expired:true	Expired certificate
ssl.cert.expired:true http.status:200	Expired cert, still serving
ssl.cert.self_signed:true http.status:200	Internal box on the public internet
ssl.version:"TLSv1"	Legacy TLS still offered
ssl.version:"TLSv1.1"	Legacy TLS still offered
ssl.cert.subject.cn:"localhost"	Never properly configured
ssl.cert.subject.cn:"*.local"	Internal naming scheme leaked
ssl.cert.subject.cn:"admin"	Hostname states its purpose
ssl.cert.issuer.cn:"Let's Encrypt" http.title:"Admin"	Admin panel behind LE
ssl:"jenkins"	Certificate text names the product
🧪 Triage Workflow
Cheap and rich first, expensive and ambiguous last:

    Directory listing, .git, .env
    Stock default pages — nobody watches these
    Unauthenticated admin panels
    Databases on native ports — read the auth state in the banner
    vuln: tags — always verify independently

Per hit, before touching it:

Bash

curl -skI https://target/          # status, server, cert
curl -sk  https://target/robots.txt # paths the owner admitted to
dig +short target                   # is it even theirs

Sections that must be scoped before paging: Index of /, port:9200, vuln:CVE-2021-44228, ssl.cert.expired:true.
⚠️ Important Notes

    Shodan indexes observations; results go stale. Verify before believing.
    Filter availability differs by product, dataset and account tier — a Search filter may not exist in Trends.
    vuln: and has_vuln: are heuristic tags, not confirmations.
    Version and banner matches never prove exploitability; check config, patch level and applicability.
    Favicon hashes drift between builds — recompute on zero hits.
    Keep API keys in environment variables, never committed.
    Discovery queries are passive. Verification requests are not — stay shallow unless you have clearance.

📚 Further Reading
	
Shodan Search Filters
	Live filter reference
Search Query Fundamentals
	Syntax and filter behavior
Shodan Book: Query Syntax
	Multi-filter composition
Shodan REST API
	Programmatic use, filter discovery
Shodan Datapedia
	Banner fields and metadata
filter discovery endpoint
	Authoritative filter list for your key

