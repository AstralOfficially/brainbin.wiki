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

## Escalation Guide
After you have made a verdict and written your alert report, you must choose whether to escalate the alert to L2. Again, the answer may differ from team to team, but the following recommendations would generally fit most SOC teams. You should escalate the alerts if:

1. The alert is an indicator of a major cyberattack requiring deeper investigation or DFIR
1. Remediation actions like malware removal, host isolation, or password reset are required
1. Communication with customers, partners, management, or law enforcement agencies is required
1. You just do not fully understand the alert and need some help from more senior analysts

Escalation Steps
* To escalate the alert, in most cases, all you have to do is to reassign the alert to the L2 on shift and ping them in corporate chat or in person. In some teams though, you may be required to create a formal written escalation request with dozens of required fields.

<img width="1108" height="343" alt="image" src="https://github.com/user-attachments/assets/4142a5fa-9a8d-4f06-826a-ce70b2cd25af" />

<br />No matter what the agreements are, L2 will eventually receive the ticket from you, read your report, and contact you in case of any questions. Once everything is clear, the L2 analyst will typically research the alert details further, validate if the alert is indeed a True Positive, communicate with other departments if needed, and, for major incidents, start a formal Incident Response process.

Requesting L2 Support
* It is generally fine for L1 to request senior support if something is unclear. Especially in your first months, it's always better to discuss the alert and clarify SOC procedures than to blindly close the alert you don't understand yourself. The procedures for requesting support may differ, but the flow generally looks like this:

<img width="1152" height="290" alt="image" src="https://github.com/user-attachments/assets/e09cc8a7-f81e-4842-9a1c-6fa04a476d99" />

<br />SOC Dashboard Escalation
* Write an alert report and provide your verdict; move the alert to In Progress status
Assign the alert to your L2 on shift. L2 will receive a notification and start from your report

Who is your current L2 in the [SOC dashboard](https://static-labs.tryhackme.cloud/apps/socl1-alertreporting/) that you can assign (escalate) the alerts to? - E.Fleming
<img width="682" height="498" alt="image" src="https://github.com/user-attachments/assets/6707f7a3-703c-4234-a2e9-24758b3371e8" />

What flag did you receive after correctly escalating the alert from the previous task to L2?
Note: If you correctly escalated the alert earlier, just edit the alert and click "Save" again

`Answer : THM{good_job_escalating_your_first_alert}`

Now, investigate the second new alert in the queue and provide a detailed alert comment.
Then, decide if you need to escalate this alert and move on according to the process.
After you finish your triage, you should receive a flag, which is your answer!

`Answer : THM{looks_like_webshell_via_old_exchange}`

<img width="666" height="474" alt="image" src="https://github.com/user-attachments/assets/fae88a2d-4b22-4262-aeec-0c2fb002589d" />

The escalation and reporting topics should sound straightforward and logical to you. But, as always, it's easier said than done, and you should be prepared for unexpected scenarios and know what to do in critical cases. In the best scenario, the SOC team has its own Crisis Communication procedures - the guides and processes to help you and your teammates resolve the issues. If not, you are advised to read the cases below and be prepared to handle them effectively.

Communication Cases
You need to escalate an urgent, critical alert, but L2 is unavailable and does not respond for 30 minutes.
Ensure you know where to find emergency contacts. First, try to call L2, then L3, and finally your manager.

* The alert about Slack/Teams account compromise requires you to validate the login with the affected user.
  Do not contact the user through the breached chat - use alternative contact methods like a phone call.

* You receive an overwhelming number of alerts during a short period of time, some of which are critical.
  Prioritise the alerts according to the workflow, but inform your L2 on shift about the situation.

* After a few days, you realise that you misclassified the alert and likely missed a malicious action.
  Immediately reach out to your L2 explaining your concerns. Threat actors can be silent for weeks before impact.

* You can not complete the alert triage since the SIEM logs are not parsed correctly or are not searchable.
  Do not skip the alert - investigate what you can and report the issue to your L2 on shift or SOC engineer.

Communication By L2

<img width="1127" height="374" alt="image" src="https://github.com/user-attachments/assets/e4f465f6-6869-4e90-9182-c6ba3f1a7c17" />

`Should you first try to contact your manager in case of a critical threat (Yea/Nay)? -Nay `<br />
`Should you immediately contact your L2 if you think you missed the attack (Yea/Nay)? -Yea`
