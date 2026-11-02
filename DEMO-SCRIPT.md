# Interview demo script (5 minutes)

Use this script when presenting the tool in an interview or a screen share. Have the live demo open in a browser tab before the call, and zoom to about 110% so the panel can read it.

---

## Before the call

- [ ] Open the live demo. Click **Load example** so it starts clean.
- [ ] Confirm **Program start** shows **01/04/2027**.
- [ ] Close every other tab and turn off notifications.
- [ ] Have your migration slides open in a second window.
- [ ] Practice once with a timer. Stay under 5 minutes.

---

## 0:00 – Set it up (30 seconds)

> "Before I walk through how I would run a cloud program here, I want to show you a tool I built that captures the method. My team migrated more than 400 servers to AWS EC2 over about two years. We moved each application when it was ready, not on a fixed date. This is that approach turned into something you can see.
>
> The data is fictional. I modeled it on a manufactured-housing and RV-resort business, because I wanted it to feel like your world and not a generic bank."

## 0:30 – The summary (45 seconds)

Point at the four tiles.

> "Eighteen applications. The number I would look at first is the red one: eight applications are on an operating system that is out of support or will be within a year. Windows Server 2016 support ends January 12, 2027, ten weeks from now. That is security exposure today, and it changes how I prioritize."

Point at the disposition bar and the vCPU note.

> "Most of the portfolio is replatform, not lift-and-shift. When I right-size against actual peak CPU, 280 vCPU today becomes 218 on AWS. That is about a 22% reduction before any Savings Plan."

## 1:15 – The timeline and the catch (75 seconds)

This is the most important moment of the demo. Slow down.

> "Here is the program: three waves over about six months. A pilot, the core, then the critical systems. Each wave has readiness, migration and two weeks of hypercare.
>
> Now look at the red band. That is RV peak season, Memorial Day to Labor Day. If we start in January, wave 3 cuts over the reservation engine in mid-June, in the middle of the busiest camping season. The tool flags it."

Change **Program start** to **11/30/2026**.

> "If we start the program at the end of November instead, the critical wave cuts over in mid-May, before the season starts. The conflict clears.
>
> It also tells me four Windows 2016 apps will still be out of support when they cut over. So I would either budget Extended Security Updates as a bridge, or pull those four forward into a fast rehost onto Windows Server 2022. That is a decision I would bring to the business owners, with the cost of each option."

## 2:30 – One application in depth (75 seconds)

Click **RV Reservation Engine** in the table.

> "This is the riskiest application: complexity 10 out of 10. It runs on RHEL 7, which has been out of maintenance since June 2024. It runs on WebSphere and Oracle, it is in PCI scope, and it is heavily customized. So the recommendation is refactor, not rehost. Put an API layer in front, move the parts that change most often, and keep the core running until the last piece moves.
>
> On the left, today versus target: six servers at 8 vCPU become six m7i.2xlarge. On the right is the Day 2 checklist. This is what makes it an operations plan and not just a migration plan: CloudWatch alarms, AWS Backup with a one-hour RPO and a tested restore, Patch Manager, tagging, a budget alert, and for PCI, a separate VPC and CloudTrail into a locked log account. Plus a change freeze during peak season."

## 3:45 – Close (45 seconds)

> "Three things I want you to take away. First, I plan around the business: peak season, month-end close, rent posting. Second, every recommendation is explainable. The rules are written down, and nothing is a black box. Third, I think about Day 2 from the start, because that is where a cloud operations team lives.
>
> If I joined, the first 90 days would be: build the real inventory with the application owners, run this assessment with real utilization data, and get a pilot wave into production."

---

## Questions you may get, and how to answer

**"Where would you get this data in real life?"**
From the CMDB for owners and dependencies, from AWS Application Discovery Service or a monitoring tool for 30 days of CPU and memory, and from interviews with application owners for criticality, blackout windows and customization. Discovery usually takes 4 to 6 weeks for a portfolio this size.

**"Why not just lift-and-shift everything? It is faster."**
For apps on supported operating systems, I do rehost. That is what wave 1 is for. But moving a Windows 2012 or RHEL 7 server unchanged moves an unpatched system into the cloud, and the audit finding comes with it. Replatforming during the move costs a little more time once and removes the problem.

**"How accurate are the costs?"**
They are planning estimates from public on-demand m7i prices in us-east-2, plus Windows licensing and gp3 storage. They are accurate enough to compare options and size a budget request. Before a business case, I would run every target through the AWS Pricing Calculator and apply our real Savings Plan or Enterprise Discount Program rates.

**"What about the AIX system?"**
It is retained. There is no EC2 equivalent, so it stays on-premises with Direct Connect or VPN. I would put a modernization review on the roadmap after the main waves, because batch jobs like that are usually good candidates for a rewrite.

**"Did you use AI to build this?"**
Yes. I used AI to speed up the build, the same way my teams used automation to cut manual middleware work by about 60%. The method, the rules and the operating judgment are mine. That is also why the scoring is deterministic and written down.

**"How would you handle a dependency you did not know about?"**
The tool flags any dependency that is not in the inventory. In practice, I would also run a few weeks of network flow analysis before each wave to find connections nobody documented.
