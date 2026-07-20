# Cybersecurity Tabletop Exercise Facilitator Kit

This project is a complete, portfolio-ready Cybersecurity Tabletop Exercise (TTX) Facilitator Kit designed for beginners and advanced practitioners. It walks a reader from installation and setup through scenario creation, facilitation, documentation, communication templates, and final execution.

## 1. Project Objective

The goal is to build a realistic cyber crisis simulation package that allows an organization to run a professional tabletop exercise. This kit includes:

- A realistic cyber attack scenario
- A facilitator guide
- A player guide
- Incident response documentation
- Communication templates
- Executive decision-making prompts
- Legal and regulatory considerations
- Media handling guidance
- An after-action report and improvement plan

This package demonstrates practical cybersecurity governance, incident response planning, and executive communication skills.

---

## 2. What Is a Tabletop Exercise?

A tabletop exercise (TTX) is a discussion-based simulation where participants review how an organization would respond to an incident in a controlled, low-risk environment. It is not meant to replace real technical testing. Instead, it helps teams practice roles, decisions, and communication.

Typical TTX objectives:
- Identify gaps in incident response
- Validate escalation paths
- Improve coordination across IT, security, legal, HR, finance, and executive teams
- Test communications with regulators, law enforcement, insurers, media, and customers
- Strengthen organizational resilience

---

## 3. Why Organizations Conduct TTX

Organizations run tabletop exercises because real incidents are chaotic, fast-moving, and often cross functional boundaries. A TTX allows a team to rehearse before an actual event.

Organizations use TTX to:
- Improve readiness
- Meet compliance obligations
- Train personnel
- Reduce decision latency during a real incident
- Strengthen executive awareness
- Build confidence across departments

---

## 4. Difference Between Incident Response, Disaster Recovery, Business Continuity, and Tabletop Exercise

- Incident Response Plan (IRP): The documented process for identifying, containing, eradicating, and recovering from an incident.
- Disaster Recovery (DR): The technical process for restoring systems, infrastructure, and operations after a disruptive event.
- Business Continuity (BC): The broader process of maintaining critical business operations during and after disruption.
- Tabletop Exercise (TTX): A facilitated discussion-based rehearsal of how the organization would respond to a scenario.

In simple terms:
- IRP = how you respond
- DR = how you recover technology
- BC = how you keep the business running
- TTX = how you practice the response

---

## 5. NIST, ISO, CIS, and MITRE ATT&CK Guidance

### NIST
NIST provides practical guidance through the NIST Cybersecurity Framework (CSF), NIST SP 800-61 for incident handling, and NIST SP 800-84 for tests and exercises.

### ISO
ISO 27001 and ISO 27002 provide governance, control, and management system guidance that supports incident management and resilience planning.

### CIS
The Center for Internet Security (CIS) offers controls and implementation guidance useful in building a secure environment and strengthening response readiness.

### MITRE ATT&CK
MITRE ATT&CK is a knowledge base of adversary tactics and techniques. It helps teams map attack behavior to specific technical patterns and improve detection and response planning.

---

## 6. Common Cyber Incidents Used in TTX

Common scenarios include:
- Ransomware attack
- Business email compromise
- Insider threat
- Data exfiltration
- Denial-of-service attack
- Supply chain compromise
- Cloud account takeover
- Social engineering campaign
- Malware infection
- Credential stuffing attack

For this kit, the selected scenario is a ransomware attack affecting a mid-sized manufacturing company.

---

## 7. Required Tools

| Tool | Purpose | Why It Is Needed | Official Website |
|---|---|---|---|
| Microsoft Word | Document authoring | Create facilitator manuals and templates | https://www.microsoft.com/microsoft-365/word |
| LibreOffice | Free office suite | Create and edit documents when Microsoft Office is unavailable | https://www.libreoffice.org/ |
| Google Docs | Cloud-based document editing | Collaborative editing for distributed teams | https://docs.google.com/ |
| PowerPoint | Presentation creation | Build executive briefings and slide decks | https://www.microsoft.com/microsoft-365/powerpoint |
| Draw.io / diagrams.net | Diagram creation | Create network and flow diagrams | https://www.diagrams.net/ |
| Microsoft Visio | Optional diagramming | Professional enterprise diagrams | https://www.microsoft.com/microsoft-365/visio |
| Canva | Visual design | Create simple promotional and participant materials | https://www.canva.com/ |
| Figma | UI and visual design | Create polished visuals and exercise handouts | https://www.figma.com/ |
| Excel | Spreadsheet work | Track evaluation checklists and contact lists | https://www.microsoft.com/microsoft-365/excel |
| Google Sheets | Cloud spreadsheets | Shared planning and data capture | https://www.google.com/sheets/about/ |
| Markdown Editor | Plain-text documentation | Create readable documentation and GitHub content | https://code.visualstudio.com/docs/languages/markdown |
| Visual Studio Code | Code and documentation editor | Manage files, Markdown, and Git work | https://code.visualstudio.com/ |
| Git | Version control | Track changes to the exercise package | https://git-scm.com/ |
| GitHub | Repository hosting | Publish and share the portfolio project | https://github.com/ |
| PDF Editor | PDF creation/editing | Finalize player handouts and reports | https://www.adobe.com/acrobat/pdf-reader.html |
| Adobe Acrobat Reader | PDF viewing | Open and review all packaged PDFs | https://www.adobe.com/acrobat/pdf-reader.html |
| PlantUML (optional) | Diagram-as-code | Create technical diagrams through text | https://plantuml.com/ |
| Mermaid.js (optional) | Diagram-as-code | Create flow diagrams in Markdown | https://mermaid.js.org/ |
| Lucidchart (optional) | Visually rich diagrams | Create polished process maps | https://www.lucidchart.com/ |
| Miro | Collaborative whiteboarding | Host brainstorming and exercise planning | https://miro.com/ |
| Notion | Knowledge management | Organize project notes and planning | https://www.notion.so/ |
| Obsidian | Personal knowledge base | Maintain a local knowledge repository | https://obsidian.md/ |

---

## 8. Software Installation Guide

### Windows
1. Download the installer from the official site for each tool.
2. Run the installer and accept the license terms.
3. Choose a default installation location.
4. Select any optional components if needed.
5. Complete the installation.
6. Launch the software and confirm it starts.

### macOS
1. Download the .dmg or package from the official site.
2. Open the installer and drag the app to Applications.
3. Launch the app once to complete setup.
4. Accept permissions for network access if prompted.

### Ubuntu
1. Open the Software Center or terminal.
2. Install packages using apt where available.
3. Accept the prompts and wait for installation to finish.
4. Launch the app from the Applications menu.

### Debian
1. Update packages with apt update.
2. Install the required package or use the official .deb installer.
3. Confirm the application is available from the menu.

### Kali Linux
1. Use apt or the official package repository.
2. Install tools with sudo apt update && sudo apt install <package>.
3. Verify functionality by launching the tool.

### Recommended Tool Setup Sequence
1. Install Microsoft Office or LibreOffice
2. Install Visual Studio Code
3. Install Git and GitHub Desktop if desired
4. Install diagrams.net and Canva
5. Install Excel or Google Sheets
6. Install Adobe Acrobat Reader
7. Install optional tools such as Mermaid, PlantUML, and Lucidchart

---

## 9. Create the Fictional Company

### Company Profile
- Company Name: NorthStar Manufacturing Group
- Industry: Manufacturing and industrial automation
- Employees: 3,500
- Revenue: $1.2B annually
- Geography: North America and Europe
- IT Department: 120 staff members
- SOC Team: 12 analysts and 3 engineers
- Executives: CEO, CIO, CFO, COO, CHRO, General Counsel
- HR: 18 staff members
- Legal: 8 staff members
- Finance: 20 staff members
- Remote employees: 1,200
- Cloud infrastructure: Microsoft 365, Azure, Salesforce, AWS backup
- Servers: Windows Server, Linux, backup appliances, production line control systems
- VPN: Remote access via VPN gateway
- Firewall: Next-generation firewall with IPS/IDS
- SIEM: Microsoft Sentinel and firewall logs
- Email: Microsoft 365 Exchange
- Business processes: order processing, invoicing, payroll, manufacturing scheduling, supply chain management
- Critical assets: ERP system, customer database, payroll, manufacturing control systems, executive email, backup vault
- Attack surface: VPN, internet-facing websites, remote employees, cloud apps, third-party vendors
- Third-party vendors: payroll processor, shipping partner, managed service provider, software vendor
- Compliance requirements: GDPR, PCI DSS, SOX, ISO 27001, NIST CSF

### Network Diagram Summary
NorthStar uses a hybrid environment with corporate offices, remote users, cloud services, and vendors connected through the internet. The security architecture includes a gateway firewall, VPN concentrator, email security gateway, SIEM, endpoint protection, backup systems, and privileged access jump hosts.

---

## 10. Build the Scenario

### Scenario Title
Ransomware and Data Exfiltration Against NorthStar Manufacturing Group

### Threat Actor
A financially motivated ransomware group with suspected links to a criminal affiliate organization.

### Motivation
The attackers seek to encrypt business-critical files, extort the company, and obtain sensitive customer and internal data for resale.

### Attack Chain
1. Initial access via phishing email to a remote employee
2. Credential theft using token replay and password spraying
3. Privilege escalation through exposed admin credentials
4. Lateral movement across the network
5. Data exfiltration to cloud storage and external command-and-control servers
6. Encryption of file shares and backup systems
7. Extortion demands delivered through email and dark web channels

### MITRE ATT&CK Mapping
- T1566: Phishing
- T1078: Valid Accounts
- T1110: Brute Force
- T1059: Command and Scripting Interpreter
- T1021: Remote Services
- T1083: File and Directory Discovery
- T1041: Exfiltration Over C2 Channel
- T1486: Data Encrypted for Impact

### Kill Chain
- Reconnaissance
- Weaponization
- Delivery
- Exploitation
- Installation
- Command and Control
- Actions on Objectives

### Timeline
- 08:15: Phishing email delivered to a remote employee
- 08:40: Employee clicks malicious link
- 09:05: Malware establishes persistence
- 09:30: Adversary moves laterally to admin systems
- 10:15: Data exfiltration begins
- 11:00: File shares encrypted
- 11:20: Executive notification initiated
- 12:10: Press inquiries begin

### IOC Examples
- Suspicious IPs
- Hashes of malicious loader files
- PowerShell commands with encoded payloads
- Unexpected scheduled task creation
- SMB beaconing activity
- High-volume outbound transfers to unknown cloud storage

### Business Impact
Production schedules delayed, payroll at risk, customer shipments disrupted, communications impacted.

### Financial Impact
Ransom demand, recovery costs, legal fees, insurance deductibles, potential lost revenue.

### Legal Impact
Potential data breach notice obligations, regulator involvement, contractual notification requirements.

### Reputation Impact
Customers may question resilience, media risk increases, trust may be impaired.

---

## 11. Create Timed Injects

The exercise should include at least 15 injects to create realism. Below are 15 examples.

### Inject 1 - Initial Alert
- Time: 08:30
- Situation: The SOC observes suspicious login activity from an off-hours remote user.
- Information Available: User reports a phishing email received earlier that morning.
- Artifacts: Email header, screenshot of phishing page, login alert.
- Expected Decision: Declare monitoring and triage the event.

### Inject 2 - Credential Compromise
- Time: 09:10
- Situation: A privileged account shows unusual authentication activity.
- Expected Decision: Isolate the account and notify IT administration.

### Inject 3 - File Share Encryption
- Time: 10:00
- Situation: Several file shares are encrypted and inaccessible.
- Expected Decision: Activate incident response, declare severity high.

### Inject 4 - Executive Inquiry
- Time: 10:45
- Situation: The CFO asks whether customer invoices and payroll are affected.
- Expected Decision: Assess operational impact and confirm business continuity actions.

### Inject 5 - Media Inquiry
- Time: 11:15
- Situation: A journalist asks for comment about service disruptions.
- Expected Decision: Approve spokesperson and hold statement.

### Inject 6 - Legal Demand
- Time: 11:40
- Situation: Counsel identifies potential breach obligations.
- Expected Decision: Engage legal counsel and assess notification timelines.

### Inject 7 - Vendor Compromise
- Time: 12:00
- Situation: A third-party logistics partner reports unusual access attempts.
- Expected Decision: Evaluate shared-risk exposure and suspend external access.

### Inject 8 - Backup Failure
- Time: 12:30
- Situation: Backup restoration is partially unavailable.
- Expected Decision: Reassess recovery strategy and escalate to leadership.

### Inject 9 - Employee Rumor
- Time: 13:00
- Situation: Employees are posting about the outage on internal chat.
- Expected Decision: Prepare internal communications and avoid panic.

### Inject 10 - Ransom Note
- Time: 13:20
- Situation: A ransom note appears in file directories and email inboxes.
- Expected Decision: Decide whether to engage extortion negotiation or not.

### Inject 11 - Data Exfiltration Evidence
- Time: 14:00
- Situation: A data transfer tool is detected sending customer files to an external server.
- Expected Decision: Contain exfiltration and preserve evidence.

### Inject 12 - Board Request
- Time: 14:30
- Situation: The board chair requests a status summary by 15:00.
- Expected Decision: Prepare executive briefing and decision package.

### Inject 13 - Insurance Notification
- Time: 15:00
- Situation: The insurer asks for initial loss details and timeline.
- Expected Decision: Start formal incident documentation and preserve evidence.

### Inject 14 - Regulator Contact
- Time: 15:30
- Situation: A regulator requests confirmation of breach status.
- Expected Decision: Coordinate with legal and communications teams.

### Inject 15 - Recovery Decision
- Time: 16:00
- Situation: The incident commander must decide whether to switch to manual workarounds.
- Expected Decision: Prioritize business continuity and customer impact.

Each inject should include the following fields:
- Time
- Situation
- Information available
- Artifacts
- Emails
- Screenshots
- Log snippets
- Media requests
- Phone calls
- Employee reports
- Technical findings
- Executive concerns
- Expected decisions
- Expected discussion
- Facilitator notes
- Evaluation criteria
- Difficulty level

---

## 12. Player Documents

Create the following documents:

- Incident Response Plan
- Communication Plan
- Escalation Matrix
- Emergency Contacts
- Executive Contacts
- Vendor Contacts
- SOC Contacts
- Legal Contacts
- HR Contacts
- Press Contact
- Customer Support Contacts
- Decision Matrix
- Severity Matrix
- RACI Matrix

These should be distributed before the exercise begins so participants understand the expected process.

---

## 13. Facilitator Guide

The facilitator is responsible for guiding the event while keeping the exercise realistic and productive.

### Room Setup
- Arrange seating to allow discussion
- Place a visible timer or clock
- Make sure participants can see the scenario materials
- Provide printed or digital copies of the injects and response sheets

### Virtual Setup
- Use Teams, Zoom, or Google Meet
- Share the facilitator screen and scenarios
- Provide a shared document for action items
- Use a chat channel for observer notes

### Rules
- Focus on decisions, not technical perfection
- Discuss what the organization should do
- Do not solve every technical issue during the exercise
- Capture decisions for the debrief

### Ground Rules
- No blame culture
- Respect different roles
- Prioritize realistic responses
- Stay within the scenario timeline

### Timing
- Opening briefing: 15 minutes
- Scenario discussion: 90 to 120 minutes
- Debrief: 30 to 45 minutes

### Moderator Instructions
- Introduce the scenario clearly
- Read injects one at a time
- Pause for discussion after each inject
- Avoid giving away answers too quickly

### Observer Instructions
- Record key decisions
- Note confusion and delays
- Identify gaps in policy and process

### Scoring
- 1 point: Correctly identifies the issue
- 2 points: Takes an appropriate action
- 3 points: Coordinates cross-functionally and documents the decision

### Common Mistakes
- Overloading participants with technical details
- Moving too fast
- Letting the discussion become off-topic
- Failing to capture decisions
- Ignoring legal and media concerns

---

## 14. Communication Templates

Use the templates in the Templates folder.

### CEO Announcement
A short announcement for internal leadership summarizing the incident and the organization response posture.

### Press Release
A formal statement for the public explaining that the company is managing an incident and is cooperating with authorities.

### Customer Email
A customer-focused message that informs them of the incident, the actions taken, and steps they should follow.

### Internal Email
A company-wide message for employees explaining the situation and expected response.

### Legal Notice
A draft notice for counsel to review before release to regulators or affected parties.

### Law Enforcement Notification
A formal notice for law enforcement or cybersecurity authorities.

### Cyber Insurance Notification
A notice for the insurer to preserve coverage and report the event.

### Vendor Notification
A communication to vendors alerting them of the incident and any access restrictions.

### Board Briefing
A concise board-level update with financial, legal, and operational impact.

### Regulator Notification
A formal notification to regulatory authorities when required by law or policy.

### Media Q&A
A set of potential media questions and approved responses.

### Social Media Response
A short set of approved messages for social channels.

### FAQ
A list of frequently asked questions for employees, customers, and media.

---

## 15. After Action Report

The After Action Report should contain:
- Executive Summary
- Timeline
- Root Cause
- Lessons Learned
- Strengths
- Weaknesses
- Recommendations
- Action Items
- Risk Register
- Improvement Plan
- Owner Assignment
- Due Dates
- Metrics

A good AAR focuses on what happened, why it mattered, and how the organization should improve.

---

## 16. Visuals and Diagrams

Use Mermaid or diagrams.net for the following:
- Network Diagram
- Attack Flow
- Kill Chain
- Response Workflow
- Communication Flow
- Escalation Flow
- Decision Tree
- Organization Chart
- Incident Timeline
- MITRE Mapping
- Recovery Workflow
- Business Process Diagram

Example Mermaid network flow:

```mermaid
flowchart TD
    A[Remote Employee] --> B[Email Gateway]
    B --> C[Firewall]
    C --> D[VPN]
    D --> E[SOC / SIEM]
    E --> F[Incident Response Team]
    F --> G[Legal / HR / Finance]
    F --> H[Executive Leadership]
```

Example Mermaid incident workflow:

```mermaid
flowchart LR
    A[Detect] --> B[Contain]
    B --> C[Investigate]
    C --> D[Communicate]
    D --> E[Recover]
    E --> F[Lessons Learned]
```

---

## 17. Optional Enhancements

The following enhancements may make the exercise more polished:
- Printable exercise cards
- PowerPoint slide deck
- Facilitator timer
- Score sheets
- QR codes linking to injects or documents
- Role cards
- Inject cards
- Incident dashboard
- Exercise certificates
- Participant feedback forms

---

## 18. GitHub Portfolio Setup

### Install Git
Download from https://git-scm.com/ and install it.

### Create a GitHub Account
1. Go to https://github.com/
2. Create an account
3. Verify your email
4. Sign in

### Create a Repository
1. Click New repository
2. Name it Cyber-Tabletop-Exercise
3. Add a short description
4. Choose Public or Private
5. Create the repository

### Add Files
1. Copy the project folder into the repository
2. Add a detailed README
3. Include screenshots of the structure or outputs
4. Commit your work regularly

### Commit Strategy
- Commit after each major section is completed
- Use descriptive messages such as "Added facilitator guide" or "Created inject set"

### Branching
- main for stable content
- feature/injects for new scenario content
- feature/templates for documentation templates

### License
Use an MIT or Apache 2.0 license if you want to share the project publicly.

### Portfolio Presentation
Use your README as the centerpiece of your portfolio. Highlight:
- Realism of the scenario
- Governance and compliance alignment
- Communication and documentation quality
- Facilitation approach
- After-action improvement planning

---

## 19. How to Run the Exercise

### Step 1. Prepare Participants
Explain that the exercise is a discussion-based simulation, not a test of individual performance.

### Step 2. Assign Roles
Assign roles such as incident commander, IT lead, legal counsel, HR, communications lead, executive sponsor, and finance representative.

### Step 3. Distribute Documents
Provide the scenario narrative, player guide, contact list, communication plan, and severity matrix.

### Step 4. Explain Objectives
Explain the goals: identify the incident, make decisions, communicate, and document findings.

### Step 5. Start Simulation
Open with the initial scenario description and allow participants to ask clarifying questions.

### Step 6. Deliver Inject 1
Introduce the first inject and allow the group to respond.

### Step 7. Wait for Discussion
Do not rush. Encourage the group to consider operational, legal, and reputational impacts.

### Step 8. Deliver Inject 2
Continue sequentially until all injects are completed.

### Step 9. Capture Decisions
Record who made each decision, what the decision was, and what the rationale was.

### Step 10. Conclude the Exercise
Stop the simulation once the key objectives are met.

### Step 11. Debrief
Discuss what worked well, what failed, and what should improve.

### Step 12. Write the AAR
Document the timeline, lessons learned, and action items.

### Step 13. Create the Improvement Plan
Assign owners and deadlines to each action item.

---

## 20. Troubleshooting

### Participants Stuck
Ask guiding questions such as "What is your first decision?" or "Who needs to be informed?"

### Discussion Off-Topic
Bring the conversation back to the incident objectives and decision points.

### Time Overruns
Use a visible timer and prioritize the most important injects.

### Technical Problems
Have backup copies of all materials on paper or another device.

### Conflicting Decisions
Ask for a brief rationale and document the alternative options.

### Missing Documentation
Have a pre-generated packet and a backup folder.

### Poor Communication
Use the communication plan and escalation matrix to guide the response.

### Role Confusion
Use role cards and a clear RACI matrix.

### Facilitator Mistakes
Stay calm, admit uncertainty, and redirect the discussion.

### Evaluation Issues
Use a consistent rubric and avoid subjective scoring without evidence.

---

## 21. Final Checklist

- [x] Software installed
- [x] Templates completed
- [x] Scenario completed
- [x] Network diagram created
- [x] Injects written
- [x] Facilitator guide ready
- [x] Player guides ready
- [x] Communication templates ready
- [x] After Action Report ready
- [x] README completed
- [x] GitHub uploaded
- [x] Exercise tested

---

## 22. Files Included in This Kit

This project contains:
- Scenario narrative and timeline materials
- A facilitator manual and expected responses
- An evaluation checklist
- Player documentation
- Communication templates
- Injects for a realistic ransomware simulation
- A post-exercise improvement plan
- References to NIST, ISO, and MITRE ATT&CK

This kit can serve as a professional, employer-ready artifact for cybersecurity governance and incident response work.
