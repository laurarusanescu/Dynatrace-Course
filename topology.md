## Topology and Smartscape (Dynatrace Essentials Notes)

### What is Topology?

In computing, **topology** refers to how different devices or nodes (computers, servers, printers, etc.) are **arranged and connected**—in other words, a **map of how things communicate**.

#### Why it matters
Seeing relationships clearly helps you:
- Understand system dependencies
- Monitor performance more effectively
- Troubleshoot faster

In Dynatrace, **Smartscape** is the feature that turns this into a **real-time, interactive topology map** of your IT environment.

✅ **Knowledge check takeaway:**  
The office printer example illustrates **how system components connect and interact in an IT environment**, similar to how devices connect to a shared printer.

---

## Dynatrace Smartscape Topology

Smartscape automatically discovers components and visualizes **how they interact**, providing full-stack visibility:
- From user clicks
- Down through services and processes
- To infrastructure (hosts)
- Across dynamic, hybrid, and multi-cloud environments

### Smartscape Layers (5)
1. **Applications**
2. **Services**
3. **Processes**
4. **Hosts**
5. **Data centers** *(skipped for now in the course—represents locations of hosts)*

These layers form a dynamic, always-updating topology map that shows:
- Who is communicating with whom
- What depends on what
- What is impacted when an issue happens

The course explores these layers **bottom-up**, starting with Hosts.

---

## Hosts (Base Layer)

### What is a Host in Dynatrace?
A **host** is a physical, virtual, or cloud instance running an operating system.

Simplified:
- Any cloud/virtual/physical device that supports an application.

### OneAgent + Hosts
When OneAgent is installed on a host, it immediately begins collecting health/performance metrics like:
- CPU usage
- Memory consumption
- Disk activity
- Running processes

It sends that data to Dynatrace for viewing and analysis.

#### Doctor analogy
- A doctor checks heart rate, oxygen, blood pressure to assess health
- OneAgent checks the “vital signs” of a host

This helps answer:
- Is the host running normally?
- Is it overloaded or underperforming?
- Are there early warning signs of an issue?

---

## Processes

### What is a Process?
Dynatrace definition (technical): an instance of an executed computer program that can host services.

Simplified:
- A **running program** doing a job in the system (e.g., handling a login request).

#### Telescope store analogy
- A process is like a **sales associate** with responsibilities that keep the store running.

---

## Process Groups

### What is a Process Group?
Dynatrace definition (technical): a logical cluster of processes belonging to the same application/deployment unit performing the same function across multiple hosts.

Simplified:
- A **group of similar processes** doing the same job, often across different hosts.

#### Example
If a website uses multiple web servers:
- Dynatrace groups those similar web-server processes into a **process group**.

#### Telescope store analogy
- If one process is a sales associate,
- a process group is the **whole team of sales associates**.

Benefits:
- Reliability: if one process has issues, others can keep working
- Easier to manage and observe similar workloads

---

## Services

### What is a Service?
Dynatrace definition: **server-side code executed within a process group**.

Simplified:
- A **service is the work performed when requests come in**, grouped by request type.

When a process handles requests, Dynatrace organizes that request activity into **services**.
All request data handled by a process is visible in the services layer.

#### Example service types
- Loading a web page
- Processing payments
- Logging into a website
- API requests

Key idea:
- A service runs *inside a process*, but Dynatrace isolates service execution and shows:
  - How fast it responds
  - If it fails
  - What it depends on

#### Telescope store analogy
- Process = employee
- Service = the specific task performed when asked (retrieve item, process payment, etc.)

Important note:
- Services only show up when there are requests in the selected timeframe.
- If no requests occurred, there may be no service data.

---

## Databases in Dynatrace (as monitored entities)

Databases are **not a separate Smartscape layer**.
They are monitored as a **special type of service**.

Dynatrace provides database insights by tracing how the application interacts with the database.

### Key point about visibility
To capture database queries:
- OneAgent must be installed on the **application/middleware host** making calls to the database
- Not necessarily on the database host itself

This provides **code-level visibility**, such as:
- Which queries were made
- How long they took
- Whether errors occurred

#### Telescope store analogy
- Customer sees what was requested and how long it took
- Customer does not see what happened inside the stockroom
Similarly:
- Dynatrace shows query performance and errors
- But not “everything inside the database engine itself” from that perspective

*(The course later explores what can/cannot be monitored depending on where OneAgent is installed: app server, database, or both.)*

---

## Web Applications in Dynatrace

### What is a Dynatrace Web Application?
In Dynatrace, a web application is the **user-facing front-end** accessed via:
- A browser
- A mobile app

Dynatrace focuses on the **user’s experience**, such as:
- How long did the page take to load?
- Did images load correctly?
- Were there any errors?

To capture this type of data:
- OneAgent should be installed in **Full-Stack mode** on the web servers handling page requests.

### “Application” term clarification
- In general IT: “application” can mean any business-supporting software (databases, enterprise systems, etc.)
- In Dynatrace: “application” is narrower → **browser-based or mobile, user-facing interface**
  - Backend services without a UI are not considered “applications” in Dynatrace

---

## User Interaction Data (Web Applications)

Dynatrace can capture different types of user interaction data, including:

### User Actions
- Clicks or interactions (e.g., clicking a login button)
- Tracks performance, errors, and experience

### XHR Actions
- Interactions involving background requests (example from course matching: user clicks “Next” in a photo gallery)

### Custom Actions
- Actions that are manually tracked (example: downloading a PDF and tracking it manually)

✅ **Knowledge check examples**
- User clicks a login button → **User Action**
- User clicks Next in a photo gallery → **XHR Action**
- User clicks to download a PDF and it’s manually tracked → **Custom Action**
