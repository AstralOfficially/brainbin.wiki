Explore key metrics driving SOC effectiveness and discover ways to improve them.

Core Metrics
To begin with, let's recall the main goal of a SOC - to protect the confidentiality, integrity, and availability of the organisation's digital assets. The SOC team performs its purpose by developing, receiving, and triaging alerts. The L1 analysts' role in this process is to reliably report True Positives to the higher level, to L2. This leads us to the first four metrics:

<img width="1121" height="302" alt="image" src="https://github.com/user-attachments/assets/ac4f7000-a8ae-4169-9585-ca98e97145bb" />

Alerts Count
* A magnifying glass searching for threats in an ocean of False Positives
Imagine starting your shift and seeing 80 unresolved alerts in the queue. That's definitely overwhelming and prone to missing real threats hiding behind the noise spam. On the other hand, consider a whole week without any alerts. Sounds better at first glance, but also concerning since a too low count of alerts may indicate an issue in the SIEM or lack of visibility, leading to undetected breaches. The ideal metric value depends on company size but in general, 5 to 30 alerts per day per L1 analyst is a good metric.

False Positive Rate
* If 75 out of 80 alerts (94%) were confirmed to be False Positives like system noise or typical IT activity - that's a bad signal for your team. With more noise, analysts tend to become less vigilant and more likely to miss the threat and treat all alerts just like "yet another spam". A False Positive rate of 0% is an unachievable ideal, but 80% or higher is a serious problem, usually fixed by a tool and detection rules tuning, often called "False Positive Remediation".

Alert Escalation Rate
* A magnifying glass pointed at a single threat while other threats are hidden because of issues in SIEM or lack of SOC experience
L2 analysts rely on L1 to filter out the noise and escalate only the actionable, threatening alerts. At the same time, as L1, you don't want to be overconfident and triage alerts you do not fully understand without a senior support. The alert escalation rate comes in handy to evaluate how experienced and independent the L1 analysts are and how often they decide to escalate the alert. It is usually aimed to be below 50%, or even better below 20%.

Threat Detection Rate
* Imagine that out of six attacks for 2025, your SOC team detected and prevented four attacks, missed the fifth because of the broken detection rule, and the sixth because one of the L1 analysts misclassified the breach as False Positive. The resulting metric is TDR = 4 / 6 = 67%, and this is a very bad result. The threat detection rate should always be at 100% since every missed threat can have devastating consequences, such as ransomware infection and data exfiltration.

`Is zero alerts for one month a good sign for your SOC team? (Yea/Nay) - Nay`<br />
`What is the False Positive Rate if only 10 out of 50 alerts appear to be real threats? - 80%`

Triage Metrics
ext, remember that an alert by itself will not stop the breach, and it is important to timely receive the alert, triage it, and respond to the attack before the attackers achieve their goals. The requirements to ensure a quick detection and remediation of the threat are commonly grouped into a Service Level Agreement (SLA) - a document signed between the internal SOC team and its company management, or by the managed SOC provider (MSSP) and its customers. The agreement usually requires quick threat detection (measured by MTTD), timely alert acknowledgement by L1 analysts (measured by MTTA), and finally, prompt response to the threat, like isolating the device or securing the breached account (measured by MTTR):

Reference Table
Note that different teams might have different definitions or formulas for the SOC metrics, depending on what they want to measure. For this and the following tasks, please use the illustration above and the reference table below to answer the questions.

<img width="1120" height="294" alt="image" src="https://github.com/user-attachments/assets/f6664059-afea-43a3-b6e7-2775b998e82b" />

`Imagine a scenario where the SOC team receives a critical alert on Saturday.`<br />
`If the team works 8/5, on which day of the week will they acknowledge the alert? - Monday`<br />
<br />
`Imagine a scenario where an employee was lured into running data stealer malware.`<br />
  `1. The SOC team received the "Connection to Redline Stealer C2" alert after 12 minutes.`<br />
  `2. One of the L1 analysts on shift moved the alert to In Progress 10 minutes later.`<br />
  `3. After 6 minutes, the alert was escalated to L2, who spent 35 minutes cleaning the malware.`<br />
`Provide the MTTD, MTTA, and MTTR via comma as your answer (e.g. 10,20,30).`<br />
`Answer: 12,10,51`<br />
<br />
`. MTTD = 12 min`<br />
`. MTTA = 10 min`<br />
`. MTTR = 10 + 6 + 35 = 51 min`

Improving Metrics
* Now that you know a lot about different metrics, why would it matter to you as an L1 analyst? First, you should understand that metrics were built to make the SOC more efficient and, therefore, to make the attacks far less successful. Second, the metrics are often used to evaluate your performance, and good results lead to career growth and a raise to more senior positions like L2 analyst. So, how can you improve the metrics?

Reference Table
<img width="1116" height="512" alt="image" src="https://github.com/user-attachments/assets/95fef545-1c64-418a-b8ce-05a1705b6d42" />

`What is the highest acceptable False Positive Rate for SOC teams? - 80%`<br />
`Should all SOC roles work together to keep metrics improving? (Yea/Nay) - Yea`

[Lab Link](https://github.com/AstralOfficially/brainbin/wiki/SOC-Metrics-Labs)