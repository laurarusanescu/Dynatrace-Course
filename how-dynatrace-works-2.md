## How Dynatrace Works at a High Level

At its core, Dynatrace helps users understand what is happening inside their:
- Applications
- Infrastructure
- Digital experience

This insight is delivered **automatically** and **in real time**.

To achieve this, Dynatrace gathers telemetry data using multiple collection methods.

---

## Data Collection Options

### OneAgent

A common way to gather data and view it in Dynatrace is by installing a data collection component directly on the application or host.

Dynatrace provides this component as **OneAgent**.

#### What OneAgent Collects
Once installed, OneAgent automatically captures:
- Logs
- Metrics
- Distributed traces
- Events
- Additional runtime and dependency data

All captured data is sent to the Dynatrace platform for processing and visualization.

#### Installation
- Download the OneAgent installer
- Follow the provided installation steps
- Once installed, the application is immediately observable

No manual instrumentation is typically required.

---

### ActiveGate

After installing OneAgent, security becomes a key concern.

#### The Challenge
- Applications should not be publicly exposed
- Each OneAgent must send data securely to Dynatrace
- Firewall rules are required for every server running OneAgent

As environments scale to dozens, hundreds, or thousands of servers, managing firewall rules for each system becomes difficult.

---

### ActiveGate as a Secure Proxy

**ActiveGate** acts as a secure intermediary between OneAgent and Dynatrace.

Instead of:
OneAgent → Dynatrace 

The flow becomes:
OneAgent → ActiveGate → Dynatrace

---

### The Overseas Mail Analogy

Think of OneAgent as people sending mail overseas.

#### What If Everyone Mailed Letters by Plane?
- Every person needs direct access
- Traffic becomes overwhelming
- Security risks increase

#### The Post Office Model (ActiveGate)
- Everyone sends mail to a local post office
- The post office handles overseas delivery
- Fewer routes, better control, higher efficiency

ActiveGate works the same way for monitoring data.

---

### Benefits of Using ActiveGate

- **Keeps servers safe**  
  Only outbound, one-way traffic is allowed

- **Improves performance**  
  Less network traffic and reduced overhead

- **Easier to manage**  
  No need to open firewall rules for every system

- **You stay in control**  
  Centralized control over what data is sent and when

---

## Traces, Logs, and Metrics

Modern applications are complex, with many components working together.  
Observability relies on **three core pillars**:

### Metrics
- Numeric measurements (e.g. CPU, memory, response time)
- Used to track performance and trends

### Logs
- Detailed records of system and application events
- Useful for debugging and auditing

### Traces
Traces follow the path of a **single request** as it moves through an application.

Example:
- ✅ 1 second on the web server  
- ✅ 1 second on the middleware  
- ⚠️ 4 seconds on the database  

This makes it easy to see **where time is being spent** and identify abnormal behavior.

---

### Additional Data Collected by Dynatrace

Beyond metrics, logs, and traces, Dynatrace can also collect:
1. Security events
2. Business events
3. Deployment-related events

Together, these provide a complete picture of application performance and behavior.

---

## Root Cause Determination

Knowing that a system is slow is useful.  
Knowing **why** it is slow is critical.

Dynatrace includes built-in **root cause analysis** to identify the underlying reason behind problems.

### Why Root Cause Matters
Performance issues can be caused by:
1. A faulty deployment or bug
2. A sudden spike in traffic
3. Network or infrastructure issues

Dynatrace doesn’t just alert you that something is wrong — it shows **what caused it**.

---

### Example Scenario

A promotional campaign launches:
> *“Buy one telescope, get a free star map”*

Shortly after, Dynatrace reports that the website is slowing down.

Instead of guessing:
- Is the promotion broken?
- Should it be taken down?

Dynatrace reveals the real cause:
- A massive spike in traffic

With this insight, the solution is clear:
- Add more servers to handle the load

No panic. No guesswork. Just fast, confident action.

---

## Key Takeaways
- Dynatrace collects data automatically and in real time
- OneAgent captures telemetry data
- ActiveGate enables secure, scalable data routing
- Metrics, logs, and traces form the foundation of observability
- Built-in root cause analysis helps teams fix problems faster
