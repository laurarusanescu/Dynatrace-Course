## Dynatrace as a SaaS Platform

### What Is SaaS?

**SaaS** stands for **Software as a Service**.

It means:
- The software is hosted in the cloud
- It is accessed through the internet
- Nothing needs to be installed or maintained locally

The software provider takes care of:
- Updates
- Maintenance
- Security
- Infrastructure

This allows users to focus on **using the software**, not managing it.

### Everyday SaaS Examples
- Gmail
- Google Drive
- Spotify (web version)

These tools run entirely in the cloud, without requiring users to install or manage infrastructure.

Dynatrace follows the same SaaS model.  
All backend responsibilities—data storage, scaling, updates—are handled by Dynatrace.

---

## Grail: Dynatrace’s Data Platform

As observability data grows, Dynatrace must:
- Store massive amounts of data
- Retain it for different periods
- Query and analyze it quickly

This is where **Grail** comes in.

### What Is Grail?

According to Dynatrace:
> *“Grail is a causational data lakehouse with a massively parallel processing (MPP) analytics engine.”*

In practical terms, Grail enables Dynatrace to:
- Store vast amounts of observability data
- Query that data at high speed
- Correlate data across metrics, logs, traces, and events

### How Grail Works

When data is requested from Grail:
- Dynatrace uses dozens or even hundreds of helper servers
- These servers work in parallel to:
  - Find
  - Analyze
  - Organize
  - Display the requested data

This parallel approach allows Dynatrace to scale efficiently and respond quickly, even under heavy demand.

---

### The Telescope Store Analogy

Just like adding more workers helps process more orders faster,  
Grail scales by using more helper servers to handle larger data queries efficiently.

---

## Buckets in Grail

### What Are Buckets?

All monitoring data in Grail is organized into **buckets**.

Buckets help manage:
- How long data is retained
- Who can access the data
- How data is organized within Dynatrace

### Bucket Analogy

Think of buckets like **drawers in a filing cabinet**:
- Each drawer contains a specific type of data
- Some drawers require special keys (permissions)
- Only authorized users can access sensitive data

### Why Buckets Matter

Buckets allow Dynatrace to:
- Improve security by separating sensitive data
- Ensure teams only see relevant data
- Control data retention per use case

#### Example
- General logs stored for **35 days**
- Critical logs stored for **100 days** in a separate bucket

### Why Limit Data Retention?

1. **Cost control**  
   More retained data consumes more licenses

2. **Security**  
   Sensitive data must be separated and access-controlled

---

## Dynatrace Apps

**Dynatrace Apps** are interactive applications that run inside the Dynatrace platform.

They allow teams to:
- Visualize data
- Extend platform functionality
- Build custom workflows

### Types of Dynatrace Apps

#### Prebuilt Apps
- Provided out of the box by Dynatrace
- Ready to use immediately

#### Custom-Built Apps
- Built by you or your team
- Fully customizable
- Designed for specific business or technical needs

---

## OneAgent Monitoring Modes

Dynatrace OneAgent can operate in **three different monitoring modes**, each offering a different level of observability.

### 1. Foundation & Discovery Mode
- Most basic mode
- Captures:
  - Host-level metrics
  - Logs
- Does **not** capture:
  - Process-level data
  - Traces

Used when minimal visibility is sufficient.

---

### 2. Infrastructure-Only Mode
- Focuses on infrastructure monitoring
- Suitable for lower-priority systems
- Reduces data volume and cost

---

### 3. Full-Stack Mode
- Maximum observability
- Captures:
  - Metrics
  - Logs
  - Traces
  - Process and dependency data
- Recommended for business-critical applications

---

### Why Multiple Monitoring Modes Exist

Different applications have different priorities.

Using multiple OneAgent modes allows teams to:
- Balance visibility and cost
- Reduce unnecessary data collection
- Focus resources on critical systems

---

## Platform and Technology Support

Dynatrace OneAgent supports a wide range of platforms, including:
- Windows
- Linux
- AWS
- Azure
- Google Cloud Platform
- Kubernetes

Each platform has its own installation steps.

If unsure whether a platform is supported:
- Refer to the official Dynatrace documentation

---

## Lesson Summary

- Dynatrace is delivered as a SaaS platform
- Grail enables scalable, fast observability data analysis
- Buckets organize and secure monitoring data
- Dynatrace Apps extend platform functionality
- OneAgent offers flexible monitoring modes
- Broad platform support enables monitoring across environments
