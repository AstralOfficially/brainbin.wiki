<HTML><HEAD></HEAD><BODY><!--StartFragment --><p>Here’s a clean, practical breakdown of <strong>SOC Workbooks and Lookups</strong> — the way an analyst actually uses them inside a SIEM like Microsoft Sentinel or Splunk. I’ll keep it actionable so it fits right into your workflow, Pearl.</p>
<hr />
<h1>📘 SOC Workbooks</h1>
<p>Workbooks are <strong>interactive dashboards</strong> used by SOC analysts to visualize, investigate, and correlate security data. Think of them as <strong>dynamic investigation canvases</strong> that pull together logs, alerts, threat intel, and entity data in one place.</p>
<h3>⭐ What Workbooks Are Used For</h3>
<ul>
<li><strong>Alert triage:</strong> View alert details, related entities, timelines, and correlations.</li>
<li><strong>Threat hunting:</strong> Query logs, pivot across data sources, and visualize patterns.</li>
<li><strong>Incident investigation:</strong> Map attacker behavior, MITRE ATT&amp;CK stages, and host/user activity.</li>
<li><strong>Reporting:</strong> Executive summaries, KPIs, SOC performance metrics.</li>
<li><strong>Environment health:</strong> Ingestion status, connector health, rule performance.</li>
</ul>
<h3>🧩 Common Workbook Types</h3>

Workbook Type | Purpose
-- | --
Security Operations Efficiency | SOC KPIs, alert volume, MTTR, rule performance
Identity & Access Workbook | Sign-in anomalies, MFA failures, privilege escalations
Threat Hunting Workbook | KQL-driven hunts, entity pivots, timeline views
Email & Collaboration Workbook | Phishing trends, spoofing, malware attachments
Endpoint Workbook | EDR alerts, process trees, lateral movement patterns


<h3>🛠️ Examples of Lookups in Action</h3>
<ul>
<li>A detection rule checks if a process is <strong>not</strong> in the “approved admin tools” lookup → triggers alert.</li>
<li>A workbook enriches an IP with a “threat score” from a lookup → analyst sees risk instantly.</li>
<li>A phishing alert cross-references a lookup of <strong>VIP users</strong> → escalates automatically.</li>
</ul>
<hr />
Identity Inventory
<img width="1141" height="793" alt="image" src="https://github.com/user-attachments/assets/8e3f6ba6-7706-4665-aa99-cc736917632f" />

Asset Inventory
<img width="1148" height="760" alt="image" src="https://github.com/user-attachments/assets/60b34f67-db8b-42c2-80c8-8662d0478e1b" />

Network Diagrams
<img width="1125" height="679" alt="image" src="https://github.com/user-attachments/assets/3d65b4cf-b06c-4c01-a516-6fe8c20edcdb" />
<hr />
According to the network diagram, which service is exposed on the TCP/10443 port?
<br / >Answer: VPN
Now, which subnet would the server behind 172.16.15.99 IP belong to?
<br / >Answer: Database Subnet
Finally, does the scenario look like a True Positive (TP) or False Positive (FP)?
<br / >Answer: TP

## Workbooks Theory
With asset inventory and network diagrams, you can get enough context about the user, host, or IP address. Next, your task is to make a verdict on whether the activity you see is safe or not. For some alerts, the analysis is simple, but some may require dozens of essential steps that must be followed to avoid missing vital details and confusing attack evidence. So, how can you ensure all the analysis steps are always followed?

SOC Workbooks
SOC workbook, also called playbook, runbook, or workflow, is a structured document that defines the steps required to investigate and remediate specific threats efficiently and consistently. Since L1 analysts are considered junior specialists and are not expected to triage every possible attack scenario perfectly, senior analysts often prepare workbooks to support their less experienced teammates. L1 analysts are recommended and sometimes even required to triage the alerts precisely according to workbooks to avoid mistakes and streamline the analysis.

Workbook Example
<img width="1068" height="603" alt="image" src="https://github.com/user-attachments/assets/71eb9392-11db-43e0-9809-f0d2e881402f" />

The diagram above is a typical example of an investigation workbook aimed to help L1 analysts triage alerts about atypical email, web, or corporate VPN login. Most workbook diagrams are supplemented with a detailed textual guide and links to the mentioned resources. Also, note how the workbook is divided into three logical groups. By following the steps in the correct order, you can guarantee high-quality alert triage and eliminate cases where the verdict is made without enough evidence:

1. Enrichment: Use Threat Intelligence and identity inventory to get information about the affected user
2. Investigation: Using the gathered data and SIEM logs, make your verdict if the login is expected
3. Escalation: Escalate the alert to L2 or communicate the login with the user if necessary
<hr />

`Which SOC role would use workbooks the most (e.g. SOC Manager)?<br />`
`Answer: SOC L1 Analyst`

`What is the process of gathering user, host, or IP context using TI and lookups?<br />`
`Answer: Enrichment`

`Looking at the workbook example, what platform is used as an identity inventory source?<br />`
`Answer: BambooHR`

[Link Lab](https://github.com/AstralOfficially/brainbin/wiki/SOC-Workbook-Labs)
<!--EndFragment --></BODY></HTML>