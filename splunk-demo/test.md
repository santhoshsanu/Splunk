# Splunk Interview Notes

## What is Splunk?
Splunk is a **SIEM and log management platform** used to collect, index, search, monitor, and analyze machine-generated data in real time.

---

## Splunk Architecture

```
Data Sources
     │
     ▼
Forwarder
     │
     ▼
Indexer
     │
     ▼
Search Head
     │
     ▼
Dashboards & Alerts
```

---

## Core Components

### Universal Forwarder (UF)
- Collects logs
- Lightweight agent
- Sends data to Indexer

### Indexer
- Receives logs
- Parses and indexes data
- Stores events for searching

### Search Head
- Runs SPL queries
- Creates dashboards
- Generates reports and alerts

---

## Important Terms

### Index
A logical storage location where Splunk stores logs.

Example:
```spl
index=main
```

### Host
The machine sending the logs.

### Source
The location or file from which logs are collected.

### Sourcetype
Defines the format of incoming logs.

---

## Common SPL

Search all logs

```spl
index=main
```

Search errors

```spl
index=main error
```

Count events

```spl
index=main
| stats count
```

Top hosts

```spl
index=main
| top host
```

Time chart

```spl
index=main
| timechart count
```

---

## Features

### Real-Time Monitoring
- Continuous monitoring of logs
- Immediate visibility into security events
- Real-time dashboards and alerts

### Advanced Threat Detection
- Machine learning & behavioral analytics
- Detects anomalies and suspicious activities
- Helps identify advanced threats

---

## Interview Recap

- Splunk is a SIEM and log management tool.
- Forwarder collects logs.
- Indexer stores logs.
- Search Head searches logs.
- Index stores events.
- SPL is Splunk's query language.
- Supports real-time monitoring and threat detection.