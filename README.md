# Cloud Migration Readiness Scorer

**Live demo:** https://YOUR-USERNAME.github.io/cloud-migration-readiness-scorer/

A planning tool for moving an application portfolio to AWS. You load an application inventory, and the tool produces, for each application:

- **A disposition.** Rehost, replatform, refactor, repurchase, retire or retain (six of the AWS "7 Rs").
- **A complexity score (1–10) and a risk level.** The drivers behind the score are listed.
- **A right-sized AWS target.** It uses real m7i instance sizes and gives a monthly cost.
- **An operating-system support check.** It shows the dates support ended or will end.
- **A migration wave.** The wave respects application dependencies and business blackout windows.
- **A Day 2 operations checklist.** It covers monitoring, backup, patching, tagging, cost alerts, compliance controls and ownership.

![Overview](docs/overview.png)

A 5-minute walkthrough is in [docs/DEMO-SCRIPT.md](docs/DEMO-SCRIPT.md).

## Why I built this

I led a team that migrated more than 400 servers to AWS EC2 over about two years, while we kept more than 1,300 servers running across AWS, Azure and on-premises data centers for a regulated bank. The hardest part was never the copy itself. It was these four things:

1. Deciding **what each application should become**, and stopping a lift-and-shift from carrying old problems into the cloud.
2. **Sequencing.** An application cannot move before the systems it depends on.
3. **Timing.** Cutovers must stay out of business-critical windows.
4. **Day 2.** A migrated application that nobody monitors, patches or budgets for is a future incident.

This tool turns that experience into a repeatable method that anyone can inspect.

---

## How to use it

### 1. Open the tool

Open the live demo link, or download this repository and open `index.html` in any browser. There is no install, no server and no build step. **No data leaves your browser.** Everything is calculated locally, which matters when the inventory contains real hostnames and compliance scope.

The tool opens with an example inventory of 18 applications for a fictional manufactured-housing and RV-resort operator.

### 2. Read the summary row

| Tile | What it tells you |
|---|---|
| Applications assessed | Size of the portfolio in this inventory |
| Apps on unsupported or expiring OS | Security exposure today, and urgency. Shown in red when above zero |
| Est. AWS compute and storage per month | Run-cost estimate after right-sizing |
| Program length | Months from program start to the end of hypercare for the last wave |

Under **Disposition mix**, the bar shows how the portfolio splits across the six dispositions. The note on the right shows total vCPU today compared with total vCPU on AWS after right-sizing.

### 3. Check the program timeline

![Timeline](docs/timeline.png)

Each wave has three phases:

- **Readiness (3 weeks).** Landing zone checks, firewall rules, test plans, change approvals.
- **Migration.** Its length scales with the total complexity of the wave.
- **Hypercare (2 weeks).** Stabilization with the application team on standby.

The next wave starts when the previous wave enters hypercare.

The shaded band is **RV peak season** (Memorial Day to Labor Day). Red lines and the red notes underneath show problems the tool found:

- **Blackout conflicts.** For example, a reservation system cutover that lands in June.
- **Support ending before cutover.** For example, Windows Server 2016 apps whose support ends on January 12, 2027, before their wave cuts over.

Change **Program start** and the whole plan recalculates. With the example data, starting on November 30, 2026 instead of January 4, 2027 moves the wave 3 cutover to mid-May and clears the peak-season conflict.

### 4. Review the wave plan

Each wave card lists its applications, server count, monthly cost and cutover week:

- **Wave 1 (pilot):** low-risk applications that prove the tooling, network and runbook.
- **Wave 2 (core):** medium-risk applications.
- **Wave 3 (critical):** high-risk applications, PCI-scoped systems and anything that depends on wave 2.

An application is never placed earlier than an application it depends on. Select any application to open its detail.

### 5. Open an application's detail

![Application detail](docs/app-detail.png)

Click a row in the **Applications** table to see:

- **Why this disposition.** A plain-language rationale, including the exact OS support date.
- **Complexity drivers.** The specific factors that raised the score.
- **Today → AWS target.** Current servers, vCPU, RAM and peak CPU next to the right-sized instance and cost per server.
- **Warnings.** Missing dependencies, dependencies on retired or retained systems, blackout conflicts, support ending before cutover.
- **Day 2 operations checklist.** Tailored to the application: PCI apps get a separate VPC and CloudTrail controls, Windows apps get Active Directory integration, Oracle apps get a license check, and so on.

Use **Show** to filter the table to high-risk apps, PCI or PII scope, or unsupported operating systems. Click any column header to sort. **Copy wave plan** copies a plain-text plan you can paste into an email or a ticket.

### 6. Adjust the cost assumptions

| Setting | Default | Notes |
|---|---|---|
| EC2 m7i, $ per vCPU-hour | 0.0504 | m7i.large on-demand Linux in us-east-2 (Ohio) is $0.1008/hr for 2 vCPU |
| Windows license, $ per vCPU-hour | 0.046 | Added to Windows servers |
| gp3 storage, $ per GB-month | 0.08 | EBS gp3 |
| Target peak CPU after right-sizing | 60% | Lower is more conservative |
| Refactor run-cost factor | 0.6 | Refactored apps usually run on less infrastructure |
| Savings Plan discount | 0% | Set this to model a 1- or 3-year commitment |

Estimates cover compute and EBS storage only. They exclude RDS, data transfer, backup storage and SaaS subscriptions. Always confirm figures in the [AWS Pricing Calculator](https://calculator.aws/) before you use them in a business case.

### 7. Load your own inventory

1. Download [`data/inventory-template.csv`](data/inventory-template.csv). The full example is in [`data/sample-inventory.csv`](data/sample-inventory.csv).
2. Fill in one row per application. Most teams can export this from a CMDB, from AWS Application Discovery Service, or from a vulnerability scanner.
3. Click **Choose file** under **Inventory** and upload it, or paste it into the text box and click **Re-score**.

| Column | Example | Meaning |
|---|---|---|
| `name` | Resident Portal | Application name (must be unique) |
| `owner` | Digital | Owning team, used for on-call ownership |
| `business` | Manufactured housing | Business line. `Divested` adds context for retirement |
| `os` | Windows 2016, RHEL 7, AIX 7.2 | Operating system and version |
| `middleware` | Tomcat, Liberty, WebSphere, JBoss, IIS, None | Application server |
| `database` | SQL Server, Oracle, PostgreSQL, None | Database engine |
| `servers` | 4 | Number of servers or VMs |
| `vcpu` | 8 | vCPU per server today |
| `ram_gb` | 16 | RAM per server, GB |
| `disk_gb` | 300 | Disk per server, GB |
| `cpu_peak` | 22 | Peak CPU utilization, %, ideally the 95th percentile over 30 days |
| `criticality` | High, Medium, Low | Business criticality |
| `compliance` | PCI, PII, None | Regulatory scope |
| `dependencies` | Identity & SSO;Property Management | Other applications by name, separated by semicolons |
| `usage` | active, retiring | `retiring` means the app is decommissioned instead of moved |
| `saas_option` | yes, no | A SaaS product could replace it |
| `customized` | yes, no | Heavily customized code |
| `blackout` | rv-peak, month-end, rent-posting, or blank | Business windows when cutover is not allowed |

---

## How the scoring works

**Disposition rules, checked in this order:**

1. Usage is `retiring` → **Retire**
2. A SaaS product can replace it → **Repurchase**
3. Runs on AIX, Solaris or a mainframe → **Retain** (connected through Direct Connect or VPN)
4. Heavily customized WebSphere, JBoss or WebLogic with high criticality → **Refactor**
5. Unsupported or expiring OS, heavy middleware, or Tomcat/Liberty that fits a container → **Replatform**
6. Everything else → **Rehost**

**Complexity (1–10):** server count (up to +3), unsupported OS (+2), OS support ending within 12 months (+1), WebSphere/JBoss/WebLogic (+2), Oracle (+1), every two dependencies (+1), PCI (+2), PII (+1), high criticality (+1).

**Risk:** High at a score of 7 or more, or for any high-criticality PCI application. Medium is 4 to 6. Low is 3 or below.

**Right-sizing:** needed vCPU = current vCPU × peak CPU ÷ target peak, rounded up to the next m7i size. Memory is never reduced. When memory sets the size, the tool suggests also pricing an r7i (memory-optimized) instance.

**Operating-system support dates used:**

| OS | End of support |
|---|---|
| Windows Server 2008 | January 14, 2020 |
| Windows Server 2012 / 2012 R2 | October 10, 2023 |
| Windows Server 2016 | January 12, 2027 |
| Windows Server 2019 | January 9, 2029 |
| RHEL 7 | June 30, 2024 (end of maintenance; paid Extended Life Cycle Support available) |
| RHEL 8 | May 31, 2029 |

Sources: [Microsoft Lifecycle](https://learn.microsoft.com/en-us/lifecycle/products/), [Red Hat Enterprise Linux Life Cycle](https://access.redhat.com/support/policy/updates/errata), [Amazon EC2 On-Demand Pricing](https://aws.amazon.com/ec2/pricing/on-demand/), [Amazon EBS Pricing](https://aws.amazon.com/ebs/pricing/).

---

## What I would add next

- Import directly from AWS Application Discovery Service or Migration Evaluator exports
- Memory utilization as an input, so memory can be right-sized as well as CPU
- RDS sizing for database tiers
- Export of waves and checklists to Jira epics and stories
- AI-written executive summaries for each wave, generated from the deterministic scores so the model cannot invent findings

## Disclaimer

All application data in this repository is fictional example data and does not describe any real company's systems. Cost figures are planning estimates, not quotes.

## About

Built by [Your Name], technology leader with 18+ years in IT, including platform engineering, middleware, identity, and cloud migration in banking. [LinkedIn URL]
