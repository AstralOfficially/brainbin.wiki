SOC Dashboard

Continue your journey in the SOC dashboard! This time you will need it to write professional reports and practice in escalating the alerts. Open the attached website in a separate window by clicking on the SOC dashboard [link](https://static-labs.tryhackme.cloud/apps/socl1-alertreporting/) move on to the next task!

Alert Funnel
First, L1 analysts receive the alerts in a SIEM, EDR, or a ticket management platform. Most of the alerts are closed as False Positives or are handled on L1 level, but complex and threatening ones are sent to L2 that remediate most breaches. And to send the alerts further, you need to learn three new terms: reporting, escalation, and communication.

Alert Reporting
* Before closing or passing the alert to L2, you might have to report it. Depending on team standards and alert severity, instead of a short alert comment, you can be required to document your investigation in detail, ensuring all relevant evidence is included. This is especially important for True Positives, which require escalation.

Alert Escalation
* If the True Positive alert requires additional actions or deeper investigation, escalate it to the L2 analyst for further review following the agreed procedures. That's where your alert report comes in handy since L2 will use it to get the initial context and spend less on the analysis from scratch.

Communication
* You may also need to communicate with other departments during or after the analysis. For example, ask the IT team if they confirm granting administrative privileges to some users or contact HR to get more information about the newly hired employee.

`What is the process of passing suspicious alerts to an L2 analyst for review? -Alert Escalation` <br />
`What is the process of formally describing alert details and findings? -Alert Reporting`<br />

Reporting Guide
Before we move on, it is essential to clarify why anyone would want L1 analysts to write reports in addition to marking them as True or False Positives and why this topic can not be underestimated. Having L1 analysts write alert reports serves several key purposes:

<img width="1116" height="363" alt="image" src="https://github.com/user-attachments/assets/e03077ea-fc29-45b5-8124-dbd1099e110c" />

Report Format
An example of good, structured report following the 5Ws approach

Imagine yourself as an L2 analyst, a DFIR team member, or an IT professional who needs to understand the alert. What would you want to see in the report? We recommend you follow the [Five Ws](https://en.wikipedia.org/wiki/Five_Ws) approach and include at least these items in the report:

* Who: Which user logs in, runs the command, or downloads the file
* What: What exact action or event sequence was performed
* When: When exactly did the suspicious activity start and ended
* Where: Which device, IP, or website was involved in the alert
* Why: The most important W, the reasoning for your final verdict

<img width="1800" height="811" alt="image" src="https://github.com/user-attachments/assets/910d9f05-198a-44c2-89f4-a7b2a92f6dda" />
<hr />
## According to the [SOC dashboard](https://static-labs.tryhackme.cloud/apps/socl1-alertreporting/), which user email leaked the sensitive document?
<img width="1819" height="472" alt="image" src="https://github.com/user-attachments/assets/a3f83036-e724-46eb-a8a9-1624c5237dbf" />
`Answer: m.boslan@tryhackme.thm`

## Looking at the new alerts, who is the "sender" of the suspicious, likely phishing email?
<img width="1861" height="364" alt="image" src="https://github.com/user-attachments/assets/c99138a9-541f-4782-9a14-f27fe6711b74" />
`Answer:support@microsoft.com`

## Open the phishing alert, read its details, and try to understand the activity.<br />
## Using the Five Ws template, what flag did you receive after writing a good report?
<img width="1831" height="482" alt="image" src="https://github.com/user-attachments/assets/ea5bf6f6-c7e3-47cd-b597-d50b374e0b99" />

`Answer:THM{nice_attempt_faking_microsoft_support}`