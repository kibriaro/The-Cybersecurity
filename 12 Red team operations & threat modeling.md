
# Red Team Operations & Threat Modeling

Red Team Operations & Threat Modeling: Simulating real cyber attacks and identifying possible threats to test and improve an organization's security.

Use (Attacker Side): Used by Red Teams and penetration testers to find security weaknesses before real attackers do.

Security Goal: Improve security, test defenses, and reduce attack risks.

Example: A Red Team performs a simulated attack to test whether the Blue Team can detect and stop it.

---------------------------------------

## Red Team Operations

Red Team Operations: An authorized cyber attack simulation that imitates real attacker behavior.

How it works: The Red Team performs reconnaissance, gains access, moves through the network, and attempts to achieve its objectives while avoiding detection.

Use: Test an organization's security controls and incident response.

Example: Simulating a ransomware attack against a company.

Security Benefit: Finds security weaknesses before real attackers exploit them.

---------------------------------------

## Threat Modeling

Threat Modeling: The process of identifying possible threats and attack paths in a system.

How it works: Security teams analyze a system to find where attackers could gain access or cause damage.

Use: Discover security risks before deployment or during security assessments.

Example: Finding that a publicly exposed admin panel could be abused by attackers.

Security Benefit: Helps fix security weaknesses before they become real problems.

#########################################################################################################

# Red Team vs Penetration Testing

Red Team vs Penetration Testing: Both are security assessments, but they have different goals, scope, and execution methods.

Use (Attacker Side): Used by security professionals to find and validate security weaknesses.

Security Goal: Improve an organization's security by identifying vulnerabilities and testing defenses.

Example: A penetration test finds vulnerabilities in a web application, while a Red Team engagement tests whether the organization can detect and stop a realistic attack.

---------------------------------------

## Penetration Testing

Penetration Testing: A focused security assessment that identifies and verifies vulnerabilities in specific systems or applications.

How it works: The tester follows a defined scope, finds vulnerabilities, exploits them (if authorized), and reports the findings.

Use: Discover and validate security weaknesses.

Example: Testing a company's web application for SQL Injection and XSS.

Security Benefit: Helps organizations fix vulnerabilities before attackers exploit them.

---------------------------------------

## Red Team Operations

Red Team Operations: A realistic attack simulation that tests an organization's people, processes, and technology.

How it works: The Red Team simulates real attackers, attempts to achieve specific objectives, and tries to avoid detection throughout the engagement.

Use: Evaluate the effectiveness of security monitoring and incident response.

Example: Simulating a phishing campaign to gain access to the internal network without being detected.

Security Benefit: Measures the organization's ability to detect, respond to, and recover from real-world attacks.

---------------------------------------

## Scope

Scope: The boundaries and objectives defined for the assessment.

Penetration Testing: Limited to specific systems, applications, or networks.

Red Team: Covers the entire organization, including people, processes, and technology.

---------------------------------------

## Objectives

Objectives: The expected outcome of the engagement.

Penetration Testing: Find and report vulnerabilities.

Red Team: Achieve realistic attack goals while remaining undetected and testing defensive capabilities.

---------------------------------------

## Reporting

Reporting: Documentation provided after the assessment.

Penetration Testing: Focuses on vulnerabilities, risk levels, and remediation.

Red Team: Focuses on attack paths, objectives achieved, detection gaps, and security improvements.

#########################################################################################################

# Command and Control (C2) Frameworks

Command and Control (C2) Frameworks: Platforms used by Red Teams to manage compromised systems, execute commands, and simulate real-world attacker operations during authorized security assessments.

Use (Attacker Side): Used by Red Teams and penetration testers during authorized engagements to emulate advanced attackers.

Security Goal: Test an organization's detection and response capabilities against realistic attack techniques.

Example: A Red Team uses a C2 framework to communicate with compromised test machines during an internal security assessment.

---------------------------------------

## Cobalt Strike

Cobalt Strike: A commercial C2 framework widely used for adversary simulation and Red Team engagements.

How it works: It manages compromised systems (beacons), executes commands, and supports post-exploitation activities.

Use: Simulate advanced attacker behavior during authorized Red Team operations.

Example: Managing multiple compromised hosts from a single C2 server.

Security Benefit: Helps organizations evaluate and improve their detection and response capabilities.

---------------------------------------

## Havoc

Havoc: An open-source Command and Control framework designed for Red Team operations.

How it works: It provides a central server to control agents running on compromised systems during security assessments.

Use: Simulate real-world attacks in authorized environments.

Example: Executing commands on multiple test systems through the Havoc server.

Security Benefit: Enables realistic security testing without using production malware.

---------------------------------------

## Sliver

Sliver: An open-source cross-platform C2 framework for Red Team engagements.

How it works: It allows operators to manage agents, execute commands, and perform post-exploitation tasks across different operating systems.

Use: Conduct authorized adversary simulations.

Example: Controlling Windows and Linux test machines from a single C2 server.

Security Benefit: Helps assess defensive monitoring across multiple platforms.

---------------------------------------

## Beacon / Agent

Beacon / Agent: A small program that runs on a compromised system and communicates with the C2 server.

How it works: The agent periodically contacts the C2 server, receives tasks, executes them, and returns the results.

Use: Maintain communication with compromised systems during Red Team operations.

Example: An agent checks in every few minutes to receive new commands.

Security Benefit: Helps security teams test detection of attacker communication.

---------------------------------------

## C2 Server

C2 Server: The central server that manages agents and coordinates Red Team activities.

How it works: It receives connections from agents, sends commands, and collects returned information.

Use: Control and monitor simulated attack operations.

Example: A single C2 server managing multiple agents across a test network.

Security Benefit: Enables realistic attack simulations for defensive testing.

#########################################################################################################

# Phishing Campaigns & Protection

Phishing Campaigns & Protection: The process of simulating phishing attacks to test user awareness and implementing security measures to prevent phishing attacks.

Use (Defender Side): Used by Red Teams to simulate phishing attacks and by Blue Teams to improve user awareness and email security.

Security Goal: Reduce the risk of credential theft, malware infection, and unauthorized access.

Example: A company conducts a phishing simulation to measure how many employees click a fake login link.

---------------------------------------

## Phishing Campaign

Phishing Campaign: A planned phishing attack that targets users with fake emails or messages.

How it works: Attackers or Red Teams send convincing emails containing malicious links or attachments to trick users into taking an action.

Use: Test user awareness or steal credentials during real attacks.

Example: Sending a fake Microsoft 365 password reset email.

Security Benefit: Helps organizations identify users who need additional security training.

---------------------------------------

## Social Engineering

Social Engineering: The manipulation of people into revealing sensitive information or performing unsafe actions.

How it works: Attackers exploit trust, urgency, or curiosity instead of technical vulnerabilities.

Use: Gain credentials, deliver malware, or obtain sensitive information.

Example: An email claiming, "Your account will be locked in 24 hours."

Security Risk: Credential theft, financial fraud, and unauthorized access.

---------------------------------------

## Credential Harvesting

Credential Harvesting: The theft of usernames and passwords through fake login pages or phishing emails.

How it works: Victims enter their credentials into a fake website, which sends them to the attacker.

Use: Gain unauthorized access to accounts.

Example: A fake Microsoft login page collecting user credentials.

Security Risk: Account takeover and privilege escalation.

---------------------------------------

## Phishing Protection

Phishing Protection: Security controls and user awareness practices that help prevent phishing attacks.

How it works: Organizations use email filtering, Multi-Factor Authentication (MFA), user training, and domain protection to reduce phishing success.

Use: Protect users and systems from phishing attacks.

Example: Blocking a phishing email before it reaches the user's inbox.

Security Benefit: Reduces the risk of successful phishing attacks and credential compromise.

#########################################################################################################

# AV/EDR Evasion & OPSEC Considerations

AV/EDR Evasion & OPSEC Considerations: The practice of understanding how antivirus (AV) and endpoint detection and response (EDR) systems detect threats, and following operational security (OPSEC) principles during authorized Red Team engagements.

Use (Attacker Side): Used by Red Teams during authorized security assessments to evaluate defensive controls without causing unnecessary detection or disruption.

Security Goal: Test an organization's detection capabilities while conducting safe and controlled security assessments.

Example: A Red Team modifies its testing approach after an EDR detects suspicious activity, then documents the detection for the Blue Team.

---------------------------------------

## Antivirus (AV)

Antivirus (AV): Security software that detects and blocks known malware.

How it works: AV scans files and compares them with known malware signatures and suspicious behavior.

Use: Protect systems from malware infections.

Example: Blocking a malicious executable before it runs.

Security Benefit: Prevents many common malware attacks.

---------------------------------------

## Endpoint Detection & Response (EDR)

Endpoint Detection & Response (EDR): Security software that continuously monitors endpoints for suspicious activity.

How it works: EDR collects system events, analyzes behavior, and alerts security teams about possible threats.

Use: Detect, investigate, and respond to attacks.

Example: Detecting unusual PowerShell activity on a workstation.

Security Benefit: Improves visibility and enables faster incident response.

---------------------------------------

## Operational Security (OPSEC)

Operational Security (OPSEC): The practice of protecting sensitive information and following strict rules during a security engagement.

How it works: Red Teams follow approved scope, avoid unnecessary actions, protect collected data, and document all activities.

Use: Ensure safe, controlled, and authorized testing.

Example: Stopping an assessment immediately after reaching an agreed objective.

Security Benefit: Reduces operational risk and protects production environments.

---------------------------------------

## Detection Validation

Detection Validation: The process of confirming whether security tools successfully detect simulated attack activities.

How it works: Red Teams perform approved attack simulations while Blue Teams verify alerts and detections.

Use: Measure the effectiveness of AV, EDR, and SIEM solutions.

Example: Confirming that the EDR generates an alert for suspicious credential access.

Security Benefit: Helps improve detection rules and security monitoring.

---------------------------------------

## Rules of Engagement (ROE)

Rules of Engagement (ROE): The agreed guidelines that define what is allowed during a Red Team engagement.

How it works: The organization and Red Team define the scope, objectives, timelines, and restrictions before testing begins.

Use: Ensure the assessment remains safe and authorized.

Example: Agreeing that production databases and business-critical systems will not be targeted.

Security Benefit: Prevents unintended business disruption and ensures responsible security testing.

#########################################################################################################

# Living Off the Land Binaries (LOLBins)

Living Off the Land Binaries (LOLBins): Legitimate operating system tools that can be abused by attackers to perform malicious actions without installing additional software.

Use (Attacker Side): Used by attackers and Red Teams during authorized engagements to blend in with normal system activity.

Security Goal: Understand how trusted system tools can be abused so defenders can detect and prevent misuse.

Example: An attacker uses a built-in Windows tool instead of uploading a custom program.

---------------------------------------

## Legitimate System Tools

Legitimate System Tools: Programs that are already installed with the operating system.

How it works: These tools are designed for system administration but can also be misused by attackers.

Use: Perform administrative tasks or simulate attacker behavior during Red Team engagements.

Example: Using PowerShell for system administration.

Security Benefit: Helps defenders monitor trusted tools for suspicious activity.

---------------------------------------

## Evasion

Evasion: The technique of avoiding detection by security tools.

How it works: Attackers use trusted system binaries instead of unknown executables to appear as normal system activity.

Use: Reduce the chance of triggering security alerts.

Example: Running built-in Windows utilities instead of custom malware.

Security Risk: Makes malicious activity more difficult to detect.

---------------------------------------

## Common LOLBins

Common LOLBins: Frequently abused built-in system tools.

Examples:
- PowerShell
- CMD
- WMIC
- MSHTA
- CertUtil
- Rundll32
- Regsvr32

Use: Perform administrative tasks or simulate attacker techniques during authorized testing.

Security Risk: These trusted tools may be abused to bypass weak security monitoring.

---------------------------------------

## Detection & Monitoring

Detection & Monitoring: The process of identifying suspicious use of legitimate system tools.

How it works: Security teams monitor process creation, command-line arguments, parent-child processes, and unusual behavior.

Use: Detect the misuse of LOLBins.

Example: Alerting when PowerShell launches with unusual encoded commands.

Security Benefit: Helps identify attacks that use trusted system tools.

#########################################################################################################

# Purple Teaming

Purple Teaming: A collaborative approach where the Red Team and Blue Team work together to improve an organization's security.

Use (Defender Side): Used by security teams to test, validate, and improve detection and response capabilities.

Security Goal: Strengthen security by finding detection gaps and improving defenses.

Example: The Red Team simulates an attack while the Blue Team monitors, detects, and improves its detection rules in real time.

---------------------------------------

## Red Team Collaboration

Red Team Collaboration: The Red Team shares attack techniques and objectives with the Blue Team during the exercise.

How it works: Instead of working secretly, both teams communicate and review each attack step together.

Use: Help the Blue Team understand attacker behavior.

Example: Explaining how a simulated phishing attack was performed.

Security Benefit: Improves security knowledge and teamwork.

---------------------------------------

## Detection Validation

Detection Validation: The process of confirming that security tools successfully detect simulated attacks.

How it works: The Red Team performs authorized attack techniques while the Blue Team checks whether alerts are generated.

Use: Verify the effectiveness of SIEM, EDR, and other security controls.

Example: Confirming that an EDR detects credential dumping activity.

Security Benefit: Ensures important attack techniques are properly detected.

---------------------------------------

## Detection Improvement

Detection Improvement: The process of updating security rules after identifying detection gaps.

How it works: The Blue Team creates or modifies detection rules based on Red Team findings.

Use: Increase detection coverage and reduce missed attacks.

Example: Adding a new Sigma rule after a Red Team exercise.

Security Benefit: Improves the organization's ability to detect future attacks.

---------------------------------------

## Security Assessment

Security Assessment: The evaluation of an organization's detection and response capabilities.

How it works: Purple Teams review attack results, detection performance, and response actions to identify areas for improvement.

Use: Measure the effectiveness of security controls.

Example: Reviewing which attack techniques were detected and which were missed.

Security Benefit: Strengthens overall security and incident response.

#########################################################################################################

# Threat Modeling

Threat Modeling: A structured process for identifying possible threats, attack paths, and security weaknesses before a system is attacked.

Use (Defender Side): Used by security engineers, architects, and Red Teams to design more secure systems.

Security Goal: Identify and reduce security risks before deployment or during system design.

Example: A company analyzes a new web application to find possible attack paths before releasing it.

---------------------------------------

## STRIDE

STRIDE: A threat modeling framework developed to identify common types of security threats.

How it works: It classifies threats into six categories and helps security teams analyze a system for each one.

Use: Identify security risks during system design.

Example: Checking whether an application is vulnerable to spoofing or privilege escalation.

Security Benefit: Helps discover security weaknesses early.

STRIDE Categories:
- S – Spoofing
- T – Tampering
- R – Repudiation
- I – Information Disclosure
- D – Denial of Service
- E – Elevation of Privilege

---------------------------------------

## Attack Trees

Attack Trees: A diagram that shows different paths an attacker could take to achieve a specific goal.

How it works: The attacker's objective is placed at the top, while different attack methods branch below it.

Use: Visualize and analyze possible attack scenarios.

Example: An attack tree showing multiple ways to gain administrator access.

Security Benefit: Helps prioritize security controls against the most likely attack paths.

---------------------------------------

## PASTA

PASTA (Process for Attack Simulation and Threat Analysis): A risk-based threat modeling methodology.

How it works: It analyzes business objectives, system architecture, threats, vulnerabilities, and attack scenarios to assess security risks.

Use: Identify high-risk threats and improve security planning.

Example: Evaluating how an attacker could compromise a cloud application and what business impact it would have.

Security Benefit: Helps organizations focus on the highest security risks.

---------------------------------------

## Risk Assessment

Risk Assessment: The process of evaluating the likelihood and impact of identified threats.

How it works: Security teams estimate how likely a threat is and how much damage it could cause.

Use: Prioritize security improvements.

Example: Identifying an exposed admin portal as a high-risk vulnerability.

Security Benefit: Ensures resources are focused on the most critical risks.

#########################################################################################################


