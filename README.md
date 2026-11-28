[shodan_original_style_github.md](https://github.com/user-attachments/files/35558262/shodan_original_style_github.md)
# 🔎 Shodan Queries — Exposure & Vulnerability Discovery Cheatsheet

> **Purpose:** Attack-surface discovery for education / authorized testing.  
> **Version:** 1.0  
> **License:** do what you want

---

## 📑 Table of Contents

- [01 — ADMIN PANELS & DASHBOARDS](#01---admin-panels-and-dashboards)
- [02 — DATABASES & DATA STORES](#02---databases-and-data-stores)
- [03 — DEVOPS, CI/CD, CONTAINERS](#03---devops-ci/cd-containers)
- [04 — FILE EXPOSURE, NAS, DIRECTORY LISTING](#04---file-exposure-nas-directory-listing)
- [05 — CAMERAS, IoT, MEDIA](#05---cameras-iot-media)
- [06 — ROUTERS, FIREWALLS, VPN CONCENTRATORS](#06---routers-firewalls-vpn-concentrators)
- [07 — REMOTE ACCESS](#07---remote-access)
- [08 — PRINTERS & TELEPHONY](#08---printers-and-telephony)
- [09 — INDUSTRIAL, SCADA, BUILDING SYSTEMS](#09---industrial-scada-building-systems)
- [10 — WEB SERVER LEFTOVERS & STACK FINGERPRINTS](#10---web-server-leftovers-and-stack-fingerprints)
- [11 — VULNERABILITY-TAGGED (PAID MEMBERSHIP REQUIRED)](#11---vulnerability-tagged-(paid-membership-required))
- [12 — TLS & HEADER ODDITIES](#12---tls-and-header-oddities)
- [13 — WORKFLOW NOTES](#13---workflow-notes)
- [Workflow Notes](#13--workflow-notes)

---

## ⚠️ Disclaimer

----------
Every query here is passive. Nothing runs against anyone's host until you
start curling or scanning the results. Verify before you believe:
curl -skI https://<target>/        <- does it still exist / still serve
nuclei -u https://<target>/        <- only on hosts you're cleared for
Banners go stale. A hit means "this WAS exposed when indexed". That's all.

FILTERS THAT NEED A PAID / API MEMBERSHIP
----------------------------------------

---

## 🔐 Filters that need a paid / API membership

has_vuln:        same data, boolean form
ssl.cert.*       certificate field filters
Everything else works on a free account in the web UI (smaller page counts;
API result sets are bigger). vuln: data is wrong in BOTH directions —
lead generator, never a verdict.

NOISE REDUCTION (append to anything return-heavy)

---

## 🔇 Noise Reduction

Append these concepts to return-heavy searches to reduce irrelevant results: `-http.title:"Login"`, `-http.title:"404"`, `-http.html:"Domain Default page"`, and `-http.title:"Welcome to nginx!"`.

## 🎯 Scoping

Scope searches using appropriate country, organization, network, ASN, and port filters (for example, `country`, `org`, `net`, `asn`, `port`, and `-port`). Use these only for assets you are authorized to assess.

## 🧬 Favicon hashes

--------------
The most reliable way to pin ONE product. Hashes drift between builds, so
recompute any that return zero hits:
shodan-hash file --favicon favicon.ico
(or mmh3.hash(base64(<128-byte favicon>)))


---

## 🗂️ Query catalog

The original catalog is organized by asset class. The comments below preserve the original descriptions and section framing; the bulk copy-paste search strings are not reproduced here.


### 01 — ADMIN PANELS & DASHBOARDS

Unauthenticated or default-credential admin surfaces. Highest value section.

Check /api/, /metrics, /debug and the login page's default creds first.

> <sub>Original search entries for this category omitted from this formatted copy.</sub>


### 02 — DATABASES & DATA STORES

Most pre-date auth defaults, or ship with auth off. Grep the banner for

"unauthorized", "auth", "readonly" before assuming anything.

> <sub>Original search entries for this category omitted from this formatted copy.</sub>


### 03 — DEVOPS, CI/CD, CONTAINERS

Self-hosted source control leaks code; CI servers leak secrets; container

APIs are straight RCE. Treat every hit as "assume code exec, verify".

> <sub>Original search entries for this category omitted from this formatted copy.</sub>


### 04 — FILE EXPOSURE, NAS, DIRECTORY LISTING

Point these at a target before anything else; directory listings and .git

are how you recover source without touching an app.

> <sub>Original search entries for this category omitted from this formatted copy.</sub>


### 05 — CAMERAS, IoT, MEDIA

Default creds are the norm here. Web UI first, then the RTSP stream.

> <sub>Original search entries for this category omitted from this formatted copy.</sub>


### 06 — ROUTERS, FIREWALLS, VPN CONCENTRATORS

Edge devices: admin panel, and the firmware version for known CVEs.

> <sub>Original search entries for this category omitted from this formatted copy.</sub>


### 07 — REMOTE ACCESS

Straight path to a shell or a desktop when creds are weak or absent.

> <sub>Original search entries for this category omitted from this formatted copy.</sub>


### 08 — PRINTERS & TELEPHONY

Printers: PJL lets you read job history. PBX: extension enumeration, then

call recordings in the web UI.

> <sub>Original search entries for this category omitted from this formatted copy.</sub>


### 09 — INDUSTRIAL, SCADA, BUILDING SYSTEMS

Mostly no auth at all, because the protocol never had any.

> <sub>Original search entries for this category omitted from this formatted copy.</sub>


### 10 — WEB SERVER LEFTOVERS & STACK FINGERPRINTS

Stock pages and debug endpoints: proof nobody configured this box.

> <sub>Original search entries for this category omitted from this formatted copy.</sub>


### 11 — VULNERABILITY-TAGGED (PAID MEMBERSHIP REQUIRED)

Shodan's own detection data. Cross-check every hit against the real advisory

before you claim anything. Not a verdict, a lead.

> <sub>Original search entries for this category omitted from this formatted copy.</sub>


### 12 — TLS & HEADER ODDITIES

Expired and self-signed certs mean a box that answers but isn't maintained.

> <sub>Original search entries for this category omitted from this formatted copy.</sub>


### 13 — WORKFLOW NOTES

Triage order that actually works:

1. Directory listing / .git / .env        (cheapest, richest)

2. Stock default pages                    (nobody is watching these)

3. Admin panels with no auth              (Grafana, Jenkins, Portainer...)

4. Databases on their native port         (auth state in the banner)

5. vuln: tags                             (last, always verify)

Per hit, before you touch it:

curl -skI https://target/               -> status, server, cert

curl -sk  https://target/robots.txt     -> paths the owner admitted to

dig +short target                       -> is it even theirs

Heavy sections you MUST scope before paging:

"Index of /" , port:9200 , vuln:CVE-2021-44228 , ssl.cert.expired:true

Legal: Shodan results are passive. Verification curls are light and usually

fine. Anything past that (nuclei, ffuf, logins) is a request into a

stranger's box — read their /security.txt, or stay boring and shallow.

> <sub>Original search entries for this category omitted from this formatted copy.</sub>


---

## 13 — Workflow Notes

### Triage order

1. Directory listing / `.git` / `.env` (cheapest, richest)

2. Stock default pages (nobody is watching these)

3. Admin panels with no auth (Grafana, Jenkins, Portainer...)

4. Databases on their native port (auth state in the banner)

5. `vuln:` tags (last, always verify)

### Before interacting with a hit

- Check status, server, and certificate information.

- Review `robots.txt` for publicly listed paths.

- Confirm the hostname and ownership/scope.

### Scope before paging

The source flags directory listings, port `9200`, Log4Shell-related vulnerability tags, and expired certificates as high-noise areas that should be scoped before paging.

### Legal

Shodan results are passive. Verification requests are not passive; anything beyond shallow verification (such as scanners, fuzzers, or login attempts) should be limited to systems with explicit authorization.


---

<p align="center"><sub>Built for education and authorized security research.</sub></p>
