# Splunk Configuration Files: A Complete Guide

A detailed reference on Splunk's `.conf` file system — what each file does, how they work together.

---

## Table of Contents

1. [Why Configuration Files Matter](#why-configuration-files-matter)
2. [How Splunk Configuration Works (Layering & Precedence)](#how-splunk-configuration-works-layering--precedence)
3. [Core Configuration Files](#core-configuration-files)
   - [inputs.conf](#1-inputsconf)
   - [outputs.conf](#2-outputsconf)
   - [props.conf](#3-propsconf)
   - [transforms.conf](#4-transformsconf)
   - [indexes.conf](#5-indexesconf)
   - [server.conf](#6-serverconf)
4. [Other Important Configuration Files](#other-important-configuration-files)
5. [Interview Deep-Dive](#interview-deep-dive)

---

## Why Configuration Files Matter

Splunk has almost no graphical "settings panel" that controls everything — nearly all of its behavior (what data gets collected, how it's parsed, where it's stored, how the cluster communicates, how users authenticate) is driven by plain-text `.conf` files using a simple INI-style `[stanza]` / `key = value` format.

This matters because:

- **Everything is version-controllable.** Since configs are text files, they can be checked into Git, code-reviewed, and deployed via CI/CD — a huge deal in regulated environments like banking and healthcare.
- **Behavior is layered, not hardcoded.** Splunk merges settings from multiple locations (system defaults, apps, local overrides) at runtime, which gives fine-grained control over exactly which host, index, or app a setting applies to.
- **They are the actual interface for automation.** Deployment Servers, Ansible playbooks, and Terraform modules for Splunk all work by shipping `.conf` files — not by clicking through the UI.
- **Misconfiguration is the #1 cause of data problems.** Wrong timestamp parsing, incorrect line-breaking, or bad routing almost always trace back to `props.conf` or `transforms.conf` — so understanding these files is core to troubleshooting.

---

## How Splunk Configuration Works (Layering & Precedence)

Before diving into individual files, it's important to understand **where** they live and **how conflicts are resolved** — this is a very common interview trap.

Configuration files can exist in multiple layers:
```
$SPLUNK_HOME/etc/system/default/     ← Splunk's built-in defaults (never edit)
$SPLUNK_HOME/etc/system/local/       ← Instance-wide overrides
$SPLUNK_HOME/etc/apps/<app>/default/ ← App-shipped defaults
$SPLUNK_HOME/etc/apps/<app>/local/   ← App-specific overrides (highest priority per app)
```

**Precedence order (highest to lowest, roughly):**
1. `etc/system/local/`
2. `etc/apps/<app>/local/`
3. `etc/apps/<app>/default/`
4. `etc/system/default/`

Within apps, precedence is also affected by alphabetical app name order and by whether the context is for a specific user, app, or system-wide — Splunk merges stanzas from all applicable files rather than a single file "winning" entirely. If the same `[stanza]` and `key` exist in multiple layers, the higher-precedence file wins for that key; unrelated keys from lower layers still apply. You can always verify the effective merged config using:
```bash
./splunk btool inputs list --debug
```
`btool` is one of the most useful troubleshooting commands in Splunk and is frequently asked about in interviews.

---

## Core Configuration Files

### 1. `inputs.conf`
**Purpose:** Defines *what data* Splunk collects and *from where*.

Used on forwarders (and indexers with local inputs) to declare monitored files, directories, network ports, scripted inputs, or Windows Event Logs.

```ini
[monitor:///var/log/nginx/access.log]
index = web
sourcetype = nginx_access
disabled = false

[tcp://9514]
sourcetype = syslog
index = network
```

**Common stanza types:** `[monitor://<path>]`, `[tcp://<port>]`, `[udp://<port>]`, `[script://<path>]`, `[WinEventLog://<log_name>]`, `[splunktcp://<port>]` (for forwarder-to-indexer receiving).

---

### 2. `outputs.conf`
**Purpose:** Defines *where* a forwarder sends its data.

Configured on forwarders to point to one or more indexers (or an intermediate Heavy Forwarder), including load balancing across multiple indexers.

```ini
[tcpout]
defaultGroup = primary_indexers

[tcpout:primary_indexers]
server = idx1.company.com:9997, idx2.company.com:9997
compressed = true
```

Key concepts to know: **`autoLB` (auto load balancing)**, **`useACK`** (acknowledgment for guaranteed delivery), and **indexer discovery** (used with indexer clustering so forwarders auto-discover cluster peers instead of hardcoding IPs).

---

### 3. `props.conf`
**Purpose:** Controls *how data is parsed* — this is arguably the most important and most frequently misunderstood file.

It governs:
- Line-breaking (`LINE_BREAKER`, `SHOULD_LINEMERGE`)
- Timestamp recognition (`TIME_PREFIX`, `TIME_FORMAT`, `MAX_TIMESTAMP_LOOKAHEAD`)
- Event breaking rules for multi-line events (e.g., Java stack traces)
- Field extractions at search time (`EXTRACT-`, `REPORT-`)
- Sourcetype-level behavior overrides

```ini
[nginx_access]
SHOULD_LINEMERGE = false
TIME_PREFIX = ^
TIME_FORMAT = %d/%b/%Y:%H:%M:%S
MAX_TIMESTAMP_LOOKAHEAD = 30
EXTRACT-fields = ^(?<client_ip>\S+) \S+ \S+ \[(?<timestamp>.*?)\] "(?<method>\S+) (?<uri>\S+)
```

**Interview point:** `props.conf` can apply at **parsing time** (on the indexer or Heavy Forwarder, before data is written) or purely at **search time** (field extraction rules that run when a search executes). Knowing the difference between the two is a strong signal of real hands-on experience.

---

### 4. `transforms.conf`
**Purpose:** Works together with `props.conf` to define *regex-based transformations* — field extractions, routing, masking, and index-time field creation.

```ini
[mask_ssn]
REGEX = (\d{3})-(\d{2})-(\d{4})
FORMAT = XXX-XX-$3
DEST_KEY = _raw

[extract_user]
REGEX = user=(?<user>\w+)
FORMAT = user::$1
WRITE_META = true
```

`transforms.conf` is where you'd implement things like:
- **Data masking** (e.g., redacting SSNs or credit card numbers before indexing — highly relevant for banking/healthcare compliance).
- **Index-time field extraction** for high-value fields.
- **Conditional routing** of events to different indexes based on content (paired with `props.conf`'s `TRANSFORMS-` setting).

**Relationship to `props.conf`:** `props.conf` says *which sourcetype/source this applies to*; `transforms.conf` says *what regex/transformation to actually run*. They're almost always used as a pair.

---

### 5. `indexes.conf`
**Purpose:** Defines the indexes themselves — where data is physically stored and how long it's retained.

```ini
[security]
homePath = $SPLUNK_DB/security/db
coldPath = $SPLUNK_DB/security/colddb
thawedPath = $SPLUNK_DB/security/thaweddb
maxDataSize = auto_high_volume
frozenTimePeriodInSecs = 15552000   # 180 days retention
```

Key settings to know: `homePath` (hot/warm bucket location), `coldPath` (cold bucket location), `frozenTimePeriodInSecs` (retention before archiving/deletion), `maxTotalDataSizeMB` (size cap per index), and `repFactor` (used in indexer clustering to mark an index for replication).

---

### 6. `server.conf`
**Purpose:** Controls instance-level and cluster-level settings — this is more "infrastructure" than "data" configuration.

Covers:
- General server settings (server name, ports)
- **Indexer clustering** (`[clustering]` stanza — cluster label, mode: manager/peer/searchhead, replication factor)
- **Search Head Clustering** settings
- SSL/TLS settings for inter-Splunk communication
- License manager configuration

```ini
[general]
serverName = idx01

[clustering]
mode = peer
manager_uri = https://cm.company.com:8089
pass4SymmKey = ********
```

`server.conf` is the file most closely tied to **HA, DR, and clustering** discussions in interviews.

---

## Other Important Configuration Files

| File | Purpose |
|---|---|
| **`authorize.conf`** | Defines roles and capabilities (RBAC) — what actions/permissions a role has. |
| **`authentication.conf`** | Configures authentication methods (LDAP, SAML, native auth). |
| **`limits.conf`** | Sets performance/resource limits — max search concurrency, memory limits for subsearches, max result sizes. Frequently touched during performance tuning. |
| **`web.conf`** | Configures Splunk Web (the UI) — port, SSL, session settings. |
| **`deploymentclient.conf`** | Configures a forwarder/instance to check in with a Deployment Server. |
| **`serverclass.conf`** | Defines deployment server "server classes" — which apps go to which group of forwarders. |
| **`savedsearches.conf`** | Stores saved searches, scheduled reports, and alerts (usually generated via UI but editable directly). |
| **`macros.conf`** | Defines reusable SPL macros for consistent, DRY search logic. |
| **`eventtypes.conf`** | Defines reusable named search filters (event types) that can be referenced in other searches. |
| **`tags.conf`** | Associates tags with field/value pairs — heavily used in Splunk Enterprise Security's Common Information Model (CIM). |
| **`alert_actions.conf`** | Configures what happens when an alert fires (email, script, webhook, etc.). |

---

## Interview Deep-Dive

### How to structure your answer when asked "What Splunk config files do you know?"

Don't just list files — group them by **function**, and it immediately signals structured thinking:

> "I'd group them into three categories: **data collection and routing** — `inputs.conf` and `outputs.conf`; **data parsing and transformation** — `props.conf` and `transforms.conf`; and **storage and infrastructure** — `indexes.conf` and `server.conf`. Beyond that, `limits.conf` and `authorize.conf` come up a lot in performance tuning and access control conversations."

### Common interview questions on this topic

**Q: What's the difference between `props.conf` and `transforms.conf`?**
> `props.conf` defines *which* sourcetype, source, or host a rule applies to, and references transform stanzas by name. `transforms.conf` defines the *actual regex logic* — extraction, masking, or routing. Give the masking example (SSN redaction) since it demonstrates a real use case, not just textbook knowledge.

**Q: Where do you place a custom `inputs.conf` — system/local or an app's local directory?**
> Best practice is always inside a **custom app's `local/` directory**, not `system/local/`. This keeps configuration modular, makes it easy to push/version via the Deployment Server, and avoids collisions when multiple apps need to modify similar settings. Mention `btool` here — it shows you know how to verify precedence in practice.

**Q: How would you troubleshoot a sourcetype that isn't extracting timestamps correctly?**
> Structure the answer as a diagnostic sequence:
> 1. Check `props.conf` for `TIME_FORMAT`, `TIME_PREFIX`, and `MAX_TIMESTAMP_LOOKAHEAD` on that sourcetype.
> 2. Run `btool props list <sourcetype> --debug` to see the effective merged config and confirm which file is actually being applied.
> 3. Use `index=_internal sourcetype=splunkd` to check for parsing errors like `DateParserVerbose`.
> 4. Test the regex/format against a sample raw event before deploying.

**Q: How do you mask or redact sensitive data before it's indexed?**
> Explain the `transforms.conf` + `props.conf` `SEDCMD` or regex-based `DEST_KEY = _raw` approach, and where it should run — ideally on a **Heavy Forwarder**, so sensitive data never reaches the indexer or leaves the source environment unmasked. This ties directly back into compliance requirements (HIPAA/PCI) which is strong context for banking/healthcare roles.

**Q: What is `limits.conf` used for, and when have you needed to touch it?**
> Explain that it controls resource ceilings — e.g., `max_mem_usage_mb` for subsearches, concurrent search limits, or `maxresultrows`. A good answer ties it to a real scenario: "I've had to raise subsearch limits when a correlation search was silently truncating results due to the default subsearch row cap."

### Advanced/senior-level talking points

- **Configuration bundle deployment:** Explain how indexer cluster configuration changes (like new `indexes.conf` stanzas) must be pushed via the **Cluster Master's configuration bundle**, not edited directly on peer nodes — a subtlety that separates junior from senior-level understanding.
- **`btool` as a debugging habit:** Mentioning that you routinely use `btool` to verify effective configuration (rather than guessing based on file order) is a strong signal of real production experience.
- **Version control & CI/CD for configs:** Since all configs are text-based, mention that in mature environments, `.conf` files for apps are stored in Git and deployed through a pipeline (or via the Deployment Server / Cluster Master bundle push) rather than manually edited on live servers — this is a good place to connect your own Terraform/IaC background to Splunk configuration management.

---