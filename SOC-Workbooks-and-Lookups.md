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
<h1>🧠 How Workbooks + Lookups Work Together</h1>
<p>This is where the magic happens.</p>
<ul>
<li>Workbooks <strong>visualize</strong></li>
<li>Lookups <strong>enrich</strong></li>
</ul>
<p>Example:<br />
A workbook shows a spike in <code>Get-ADUser</code> commands.<br />
A lookup identifies the host as <strong>critical</strong> and the user as <strong>non-admin</strong>.<br />
→ The workbook highlights it as <strong>high-risk</strong>.</p>
<p>This is exactly the kind of correlation you used in your earlier escalations.</p>
<hr />

<!--EndFragment --></BODY></HTML>