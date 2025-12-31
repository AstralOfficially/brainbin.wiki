# SOC Level 1 
* The Security Operations Center (SOC) is a central hub for securing many large organizations, and junior analysts are among the most numerous and demanding roles in a SOC. In the analyst role, you will work with logs, triage and prioritize alerts, collaborate with your teammates and other departments, and be the first line of defense in reacting to cyber incidents. This comprehensive path covers the necessary technical and operational skills to make you a qualified, universal SOC analyst.

Prerequisites

* You need a basic understanding of network fundamentals and operating systems. If you do not already have this knowledge, complete the [Pre-Security Pathway](https://tryhackme.com/path/outline/presecurity) and [Cyber Security 101](https://tryhackme.com/path/outline/cybersecurity101), or be prepared to research new concepts as you progress.

## Junior Security Analyst Journey
As a Junior Security Analyst, also called a SOC Level 1 Analyst, you work in a 24/7 SOC team and mostly review the security alerts together with your colleagues. To do it efficiently, you will need practice and skills learned through this path. During your work shift, you would typically:

* Monitor and investigate various security alerts
* Participate in SOC brainstorms and workshops
* Cooperate with other teams to keep your company safe
* Constantly learn and discover new attacks and defenses

SOC and Your Team
Your Daily Duties
Are you inspired by your colleagues' work and wish to advance to their roles? Cyber security is a broad field, and with time you'll find the path that excites you most. But before that, you need to gain work experience as a Junior Security Analyst. Along the way, you'll have many lessons and challenges, where you may:

* Detect and prevent a data stealer infection on a coworker's laptop
* Analyze and stop a phishing campaign targeting the finance team
* Participate in a bigger incident, such as a full-scale ransomware attack
* Team up with your teammates to build detection rules and automations
* Go beyond cyber and understand how companies operate from the inside

Being a Security Analyst
Being in the defensive frontline is not easy, as you have to constantly learn new things. During a busy 8-hour shift, you might be buried under a mountain of "tickets" - the alerts and tasks that you need to resolve in a timely manner. Still, the job is fun and rewarding, especially after you stop a real threat from damaging your organization. Even better, it is fascinating to know how the attacks you hear about in the news actually happen in the real world.

## [SOC Role in Blue Team](https://github.com/AstralOfficially/brainbin/wiki/SOC-Role-in-Blue-Team)

Learning Objectives
* Understand the concept and purpose of the Blue Team
* Explore a place of the SOC within the company structure
* Find out about your career path as a SOC L1 analyst

Prerequisites
* Complete the Junior Security Analyst Intro
* Remind yourself of SOC Roles and Processes

## [Humans as Attack Vectors](https://github.com/AstralOfficially/brainbin/wiki/Humans-as-Attack-Vectors)

Learning Objectives
* Learn the role of the human element in cyber security
* Understand the SOC role in detecting and mitigating attacks
* Practice the acquired knowledge in two realistic scenarios

Prerequisites
* Complete the Junior Security Analyst


## [Systems as Attack Vectors](https://github.com/AstralOfficially/brainbin/wiki/Systems-as-Attack-Vectors)

Continue exploring the SOC role in protecting the digital world, now focusing on systems as attack vectors. In this room, you will learn what the systems are, why and how threat groups target them, and what you can do as a SOC analyst to keep your company secure.

Learning Objectives
* Learn the role of a system in a modern digital world
* Explore a variety of real-world attacks targeting systems
* Practice the acquired knowledge in two realistic scenarios

Prerequisites
* Complete the Junior Security Analyst
* Complete the Humans as Attack Vectors

# SOC Team Internals
## SOC L1 Alert Triage
An alert is a core concept for any SOC team, and knowing how to handle it properly ultimately decides whether a security breach is detected and prevented, or missed and devastating. This is an entry level but essential room for SOC L1 analysts to understand the concept and lifecycle of alerts, from event generation to correct resolution.

Learning Objectives
* Familiarise with the concept of SOC alert
* Explore alert fields, statuses, and classification
* Learn how to perform alert triage as an L1 analyst
* Practice with real alerts and SOC workflows
* Prepare for SOC Simulator and SAL1 certification

 Prerequisites
* Understand common attacks on networks, Windows, and Linux
* Know SOC roles and duties, especially of L1 analysts

SOC Dashboard
You were granted access to the SOC dashboard in the TryHackMe SIEM, and you will need it to complete most of the tasks. Open the attached website in a separate window, familiarise yourself with it, and move on to the next task!

## [SOC L1 Alert Reporting](https://github.com/AstralOfficially/brainbin/wiki/SOC-L1-Alert-Reporting)
Learning Objectives
* Understand the need for SOC alert reporting and escalation
* Learn how to write alert comments or case reports properly
* Explore escalation methods and communication best practices
* Apply the knowledge to triage alerts in a simulated environment
* Feel more confident in SOC Simulator and during SAL1 certification

Prerequisites
* Complete the preceding SOC L1 Alert Triage
* Have a basic understanding of common attacks
* Know the responsibilities of SOC L1 analysts

## [SOC Workbooks and Lookups](https://github.com/AstralOfficially/brainbin/wiki/SOC-Workbooks-and-Lookups)
Alert triage is a complex process that often requires analysts to gather additional information about affected employees or servers. This room explores SOC workbooks designed to streamline alert triage and explains various lookup methods to quickly retrieve user and system context.

Learning Objectives
* Familiarise yourself with SOC investigation workbooks
* Learn where to find and how to use asset inventory in SOC
* Understand the importance of corporate network diagrams
* Practice workflow building inside an interactive interface

Prerequisites
* Complete the SOC L1 Alert Triage and Alert Reporting
* Have practice with investigating common attack chains
* Understand the fundamental networking concepts
* Preferably, be familiar with the concept of SOAR playbooks

## [SOC Metrics and Objectives](https://github.com/AstralOfficially/brainbin/wiki/SOC-Metrics-and-Objectives)
As with any other department, the efficiency of the SOC team can be measured using different indicators and metrics. This room explores the most common evaluation approaches like MTTD and MTTR and describes both methods to improve the metrics and potential consequences of ignoring them.

Learning Objectives
* Discover the concepts of SLA, MTTD, MTTA, and MTTR
* Understand the importance of the False Positive rate
* Learn why and how to improve the metrics as an L1 analyst
* Practice with managing SOC team performance metrics

Prerequisites
* Complete the preceding [SOC Workbooks and Lookups](https://tryhackme.com/room/socworkbookslookups) room
* Understand key alert properties like severity or verdict
* Know the difference between in-house and managed SOC

Core SOC Solutions
* Understanding security solutions is key for SOC analysts. This module covers SIEM, EDR and SOAR, the core security solutions used in a SOC.

[Introduction to EDR](https://github.com/AstralOfficially/brainbin/wiki/Introduction-to-EDR)
* Learn the fundamentals of EDR and explore its features and working.

Endpoint Detection and Response (EDR) is a security solution designed to monitor, detect, and respond to advanced threats at the endpoint level. As a SOC analyst, it is essential for you to understand how the EDR works since it is a widely adopted solution in organizations to protect their endpoints. In this room, we will see how an EDR differs from a traditional antivirus and what data it collects from the endpoints. We will also discuss the detection and response capabilities it provides.

Learning Objectives
* Understand the basics of EDR and how it works
* Differentiate EDR from traditional Antivirus solutions
* Examine the architecture of an EDR solution
* Analyze the types of telemetry it collects from endpoints
* Understand the detection and response capabilities of an EDR
* Investigate a realistic alert in the EDR

Room Prerequisites
* Basic knowledge of different endpoints (Windows, Linux, Mac) and the common attacks on them
* Awareness of the role of the SOC team

Security Information and Event Management system (SIEM) is the core security solution that a SOC analyst uses in the security operations center. In this room, we will learn how different devices in a network generate logs and why it's essential to have a centralized solution to collect, normalize, and correlate these logs.  

# SIEM
Learning Objectives
* Understand the different types of log sources
* Identify the limitations of working with isolated logs
* Recognize the importance of a SIEM solution
* Explore the features of a SIEM solution
* Learn various types of log sources and their ingestion in the SIEM
* Understand the process behind alerting and alert analysis
