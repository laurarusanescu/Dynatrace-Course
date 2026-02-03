# Dynatrace Essentials – 
---

## Introduction to Dynatrace Essentials

Dynatrace Essentials introduces the fundamentals of the Dynatrace observability platform.  
The course explains **why Dynatrace exists**, **how it works**, and **how it helps teams understand complex systems automatically and in real time**.

The lessons combine concepts, examples, and knowledge checks to reinforce learning.

---

## Lesson 1: Introduction to Dynatrace

### Why Does Dynatrace Exist?
Modern applications are:
- Distributed
- Cloud-native
- Highly dynamic
- Built from many dependent services

Traditional monitoring tools struggle to keep up with this complexity.  
Dynatrace exists to **automatically observe**, **analyze**, and **explain** what is happening across applications, infrastructure, and user experience—without heavy manual configuration.

### Real-World Analogy
The course uses examples (such as the *“telescope sale too big to handle”*) to show how:
- Small issues can cascade
- Lack of visibility makes troubleshooting difficult
- Automated observability is essential at scale

---

## Lesson 3: How Dynatrace Works at a High Level

At its core, Dynatrace helps users understand what is happening inside:
- Applications
- Infrastructure
- Digital user experiences

This understanding is delivered **automatically** and **in real time**.

### Data Collection in Dynatrace

To provide visibility, Dynatrace must first **collect data**.  
There are multiple ways Dynatrace can gather data, depending on the environment and use case.

---

### OneAgent

**OneAgent** is the primary and most common way Dynatrace collects data.

#### What Is OneAgent?
OneAgent is a Dynatrace-provided software component that:
- Automatically instruments applications and hosts
- Collects telemetry data without manual configuration

#### What Data Does OneAgent Capture?
- Logs
- Metrics
- Distributed traces
- Events
- Process and dependency information

#### How It Works
1. OneAgent is installed on a host or environment
2. It automatically detects running applications and services
3. Telemetry data is captured continuously
4. Data is sent securely to Dynatrace for analysis and visualization

#### Installation
- Download the OneAgent installer
- Follow platform-specific installation steps
- Once installed, the environment is immediately observable

No code changes or manual instrumentation are required in most cases.

---

## Key Takeaways
- Dynatrace focuses on **automatic observability**
- OneAgent is central to data collection
- Telemetry is captured in real time
- Minimal setup is needed to start gaining value

---

## Notes
These notes are intended as:
- A learning reference during the course
- A quick recap of core Dynatrace concepts
- A foundation for deeper Dynatrace topics later in the course
