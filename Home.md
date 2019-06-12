General Services Administration (GSA)
Office of the Chief Financial Officer
Robotics Process Automation (RPA) 
Guide
2019
Table of Contents

Introduction	3
Purpose [Ready for review]	3
Scope [Revisit after Guide is complete]	4
Intended Program Outcomes	4
What is RPA?	5
What is a Bot? [Ready for Review]	5
Three Types of GSA Bots	6
Benefits	6
Overview of OCFO’s RPA Program	7
High Level Organizational Structure - [Mandy - Feb 15]	8
RPA Program Management	10
Approach to Program Management [Ready for Review]	10
RPA Roadmap	11
Scope of RPA Program Management	12
RPA Program Management Office Functions	12
Implementation Guidelines and Oversight [Ready for Review]	12
Infrastructure, in Partnership with IT [TBD]	12
Training & Certifications [Ready for Review]	13
Financial & Contract Management [Section TBD]	13
Outreach and Communication	15
Training [TBD]	16
Staff Onboarding	16
Bot Maintenance [TBD]	16
RPA Implementation Process [Feb 12]	16
Level Zero (High Level) Process Map [Ready For Review]	17
Level 1 Process Map:  Step 1:  Intake [Ready For Review]	17
Level 1 Process Map:  Step 2:  Prioritization [Ready for Review]	18
Level 1 Process Map:  Step 3: Process Optimization [Ready for Review]	20
Level 1 Process Map:  Step 4. Design [Outstanding]	21
Level 1 Process Map: Step 5. Configure, Develop and Internal Test	21
Level 1 Process Map: Step 6. Security & Privacy Review/Approval [Feb 21]	23
Level 1 Process Map: Step 7. User Acceptance Testing[Feb 26]	23
Level 1 Process Map: Step 8. Bot Deployment[Feb 26]	23
Level 1 Process Map: Step 9. Operate and Maintain[Feb 28]	23
Appendix X: IT Platform	27
Hardware Requirements	27
Software Requirements	27
IT Process	27
Implementation	30
Process Design Documentation	30
environment configuration	30
Development training	30
Appendix 1: Technical Guidelines and Best Practices	30
General	31
Environment Cleanup	31
Third-Party Applications - Disable AutoRecover of Files	31
Web Browsers	31
Activity Timing	32
Activity/Audit Logging	32
Error Logging	32
Triggers	32
Variables	33
Input/Output Storage	33
Google Drive & Google Sheets	34
File Naming and Directory Information	34
Standard File Naming	34
Directory Information	34
Process Architecture	34
Segmentation	34
Open and Exiting Windows and Applications	35
UIPath Guidelines	36
Error Handling	36
Commenting	36
Design	38
Evaluating Automations	42
Developer testing	43
Security Concept Diagram	43
Appendix 2: Organizational Roles and Responsibilities	45
[This section will provide a list of the key roles and responsibilities]	45
Appendix X: Links to Templates, Tools, and Artifacts	47
Glossary of Terms	48
Robotic Process Automation: Naming Conventions <DRAFT>	50
System Account Name <Note: Sequence number will increase as bots are added.>	50
VDI Desktop Name	50
Email Group/Address	50
Robot/Automated Process Name	51



Introduction
Purpose
This document serves as a handbook for both RPA Program Management and Project Management processes. This guide sets standards and best practices that RPA teams can follow to assess, build, test, deploy, and maintain automated ‘bots’. The guide covers both programmatic and project-level processes, roles, deliverables, and duties.
Scope [Revisit after Guide is complete]
This guide includes:
A primer on RPA to give context for the guidelines that follow.
A high-level view of programmatic and project management functions and responsibilities.
Descriptions of each programmatic function, which will evolve over time as a OCFO establishes a Center of Excellence (Or PMO?).
Guidelines for project implementation, including project management processes, artifacts, and tools. Project management guidelines are based on lessons learned from OCFO’s RPA projects to date.
Technical Guidelines and Best Practices
Authority to Operate (ATO) process
Appendices with checklists by project phase, and by role.
RPA and its Benefits [Approved]
Robotic Process Automation (RPA) uses software to replicate a user’s tasks on a computer, typically through the Graphic User Interface (GUI). It is a business process automation technology that combines various components to execute routine processes automatically.  
At the most basic level, RPA automates tasks with structured data and rules-based logic. As an example, an RPA bot can capture, aggregate, and manipulate in and between multiple applications. More recently, RPA tools have evolved to also handle unstructured data, as well. For example, bots can receive an email containing a non-standard  invoice or handwritten document, extract the data, and then enter that data into a system of record.  

RPA allows for less programming from IT and involves more of the business and finance units in the implementation process. Traditional software is programmed to automate tasks using application programming interfaces (APIs) to integrate various systems. RPA does not require interfaces or application changes, which makes it a great solution when traditional integrations would be too costly or time consuming. Where APIs or scripts would be used RPA reduces the overall lead time and cost. 
With RPA, employees have the opportunity to move away from routine tasks to focus on more challenging activities. 

 
What is a Bot? [APPROVED]
OCFO considers one bot to be the equivalent of one automated task, which can be run attended or unattended. 
In some cases, multiple distinct tasks, each with its own business rules, must be automated as prerequisites to a full process automation.
A bot is defined as code that accomplishes a specific task, which may be a complete process or part of a process.  A bot is either initiated manually or per a schedule, and runs to completion.  If a process requires a person to review results or approve results before a subsequent bot in the process is initiated, the process is comprised of at least two task automations (bots).  A bot will be designed to complete as much of a process as possible before completion or, in other words, a process will be automated with as few task automations (bots) as possible while maintaining the accuracy and integrity of the process.

A license used to run multiple task and process automations over a 24 hour period does not equate to a bot.  It is simply a license used to run multiple task automations (bots).
Three Types of GSA OCFO Bots
GSA OFCO manage implementations of three types of bots, which follow the same implementation steps, except as noted. These are:
1) Bots that OCFO builds and runs, which may or may not interact with Pegasys. These bots follow the GSA ATO process.
2) Bots built by CGI and run by CGI or USDA that support financial management operations performed for GSA that GSA pays for.  These bots run on the same cloud platform as Pegasys.  (Pegasys is on the GSA network, but is owned by USDA as an asset and USDA contracts with CGI for O&M and enhancements. Two bots are live, one for annual user recertification and one for user administration. These follow ATO processes set by USDA, not GSA.
3) Bots built under contract to USDA that are run from a USDA platform operated by the National Information Technology Center, a unit of USDA that provides hosting services to other USDA units.  These bots interact with Pegasys, but not with GSA systems. These follow ATO processes set by USDA, not GSA.
Overview of OCFO’s RPA Program [Pending Leadership Review]
OCFO’s RPA program is organized into two levels of responsibility, and four stakeholder groups,  and as shown in the figure to the right.
The groups are as follows.
RPA Executive Board, which is chaired by the Performance Improvement Officer. The board provides oversight and strategic management. Their involvement includes:
Sets strategic direction
Ensures GSA-wide engagement
Establishes funding model 
Approves policies, practices and standards proposed by the RPA Management Group
The RPA Management Group 
Reviews policies, practices, and standards developed by membership and the PMO, and recommends the same for approval by the RPA Executive Board
Oversees RPA implementations and operations 
The RPA Program Management Office
Proposes policies, practices, standards, and templates to the RPA Management Group.
With OAS, develops GSA-wide RPA contracts for services and software
Manages software licenses
Defines and manages implementation and operations SOPs
Contractor or staff development (if requested by business units)
Business Units
Assessing and prioritizing candidate processes for automation
Funding development, licenses and share of platform cost and licenses 
Development by contractor or staff (if not requested of PMO)
Monitoring and quality control (‘Bot Custodian’ role)
RPA IT Platform and Operations (OCIO)
Platform design, build, operation, capacity management
Platform and orchestration software configuration and configuration management
Security and privacy approvals (ATO process)
RPA Program Management
Approach to Program Management
OCFO’s goal for our robotics program is to create staff capacity for higher-value activities by automating routine, repetitive tasks.  This repurposing of resources will advance OCFO’s and GSA’s strategic goals and increase staff job satisfaction. 
Our approach is based on the following principles:
Obtain ideas for process automation from staff through our intake form found here.
Vett process candidates thoroughly for suitability, review alternative means of automation, and optimize processes as needed prior to automation (do not automate bad processes).
Use trained OCFO staff supported by expert contractors to develop applications. 
Collaborate closely with OCIO to obtain security approvals, and develop and test in a virtual environment that required no investment cost.
Maximize use of common code components across applications to reduce development time and cost.
Ensure secure and safe production operations.
Advocate adoption within GSA and by other agencies – share and learn.
RPA Roadmap
As shown in our RPA Roadmap, Figure X, OCFO has taken a phased approach to pilot RPA quickly and deliver initial solutions within the first six months. As the program advances through the roadmap, we will scale our automation capabilities and infrastructure. As of January 2019, OCFO was implementing Phase 2 of the roadmap. 
Scope of RPA Program Management
 This guide will describe each of the following PMO functions in more detail:
Implementation guidelines and oversight
Outreach and Communication
Infrastructure, in partnership with IT
Financial & Contract Management
Authority to Operate, in partnership with IT
Audit and Control Documentation
Governance
Maintenance
Bot Help Desk
Change Control
Training and Certifications
Staff Onboarding
License Management
RPA Program Management Office Functions
Implementation Guidelines and Oversight [Ready for Review]
The PMO established implementation guidelines and ensures that project teams follow them. This guide establishes those guidelines in the  “RPA Implementation Process” section. The PMO assigns project coordinators to implement the steps of the implementation process. 
Infrastructure, in Partnership with IT 
The PMO partners with IT to ensure access to and availability of technical infrastructure and related processes
License Management
Procure licenses
Manage and control license keys
Ensure optimum usage of licenses, and bandwidth to scale
Bot Operations and Maintenance 
Bot Operations and Maintenance functions of the PMO are evolving as the PMO scales. Over time, the PMO responsibilities will scale to include:
Reporting
Monitoring
Sunsetting
Metrics
Proactive Bot Maintenance and SDLC monitoring
Update and fix as needed for OCFO developed bots
Change control
Environment/deployment rules

Training & Certifications [Ready for Review]
The RPA PMO will ensure that the GSA develops and maintains the skills to deploy and maintain bots. Training responsibilities will include:
Developing and maintaining training requirements for bot developers
Procuring, scheduling, and offering training
Maintaining records of training and certifications
The training tracker can be found here.
Financial & Contract Management
The RPA PMO will participate in oversight of financial and contract management. This function is evolving as the PMO scales. 
Contract management responsibilities will include:
RFI, RFP
Contractor onboarding and offboarding
Invoice review/approval
Spend tracking
Authority to Operate
The ATO is delivered as a single letter, which is managed at the program level. It specifies a limit of the total automations which may run under the authority. When individual bots are approved, they are added to the ATO. This occurs during project implementation. The PMO, in partnership with IT, oversees the ATO process at the program level. The project level process is described in the Implementation Guidelines section of this document.
The latest version of this letter can be found here: 
Requirements for the Program Level ATO.
Audit trail be traced back to the bots.  A bot is a digital employee and should have its own ID. 
15 RPA developers in GSA VDI BF2 pool.
10+ Bot Custodians/Stewarts in GSA VDI BF2 pool 
Sign-in to GSA Google Apps and other subsystems when using SSO/SecureAuth. 
ATO is dependent on following specific guidelines from IT. For account configuration and security management details, go to: 

Audit and Control Documentation
The RPA PMO will facilitate audits in the following ways:
Ensuring that the RPA project management methodology encompasses audit requirements.
Engaging with auditors before and during the audit to align expectations.
Continuously monitoring the implementation of projects, to ensure documentation and processes follow guidelines set in this manual.
Providing training and support to RPA Project Managers in the RPA project management methodology. 
Serving as the single point of contact for auditors during the audit process.
Conducting a lessons learned after each audit and applying improvements to the next cycle.
Conducting a two internal audits before the external audit, as described in the table below.


Internal Review 1
Internal Review 2
External Audit
Responsible Party (Conducting Audit)
RPA Program Management Team
Office of Financial Management and Internal Auditors  (Ernst and Young)
KPMG
Audit Scope Summary
All projects that have gone live in the past 12 months, + projects in implementation, that have been developed by the OCFO RPA development team. Projects developed by the USDA team will be exempt from some audit requirements. 
OFM will conduct a study - which will be a sample - to confirm that live bot project(s) have followed appropriate procedures and are documented according to standards.
Overarching Bot processes and controls, as well as testing a sample of live bots.
Timeframe
January - February
January- March
April - [TBD]
Link to Audit Plan / Check Lists
RPA PMO Documentation Compliance Audit and Checklist [Draft]
[TBD]
Unavailable

Outreach and Communication
The PMO has both internal and external communication responsibilities.
Internal communication functions include:
Executive Communication to A-Suite
Stakeholder Engagement across CXO’s and CIO
Change management
External communication and outreach encompasses:
Public speaking engagements
Informational meetings with other agencies
Organizing / facilitating Federal RPA events
Submitting papers to conferences
Supporting a cross-government RPA Executive Committee
Hosting an RPA Community of Practice for Federal employees
Necessary approvals for speaking / papers, etc. 
Training [TBD]
The PMO will set standards for training, especially for RPA developers. In addition… [TBD]
Staff Onboarding
The PMO is responsible for onboarding RPA technical staff. 
The Onboarding checklist for RPA developers provide the basic steps to complete onboarding for an RPA developer.
Onboarding Checklist: Onboarding Checklist Template
RPA Developer Orientation
RPA developers must go through an orientation to ensure they are able to  access the various GSA systems and leverage established processes to successfully support automation within GSA.
Ensure access to GSA VMWare
Ensure access to GSA Google Apps (Gmail, Hangouts, Calendar, Google Drive ) to support online real time collaboration 
Ensure understanding of the RPA Naming Convention 
Other standards and expectations
RPA Implementation Process
The RPA PMO establishes implementation guidelines in the sections that follow. 



Level Zero (High Level) Process Map [Ready For Review]
   Below is the Level Zero Process Map for the OCFO RPA Program.  The map summarizes the 9-phase implementation process, beginning with the intake and evaluate process, ending with operations and maintenance. Each step is described in detail in the sections that follow.





Level 1 Process Map:  Step 1:  Intake [Ready For Review]
   Below is the Level 1 Process Map for Step 1: Intake.   The purpose of this step is to evaluate whether a candidate process is appropriate for an RPA implementation. It is not the approval of the project, which occurs in step 2. 

During the Intake phase, stakeholders identify a process candidate and objectively evaluate the feasibility of a bot project candidate. To begin, a candidate process is brought to the attention of the RPA program manager. This can occur formally through a candidate submission form. However, in practice, it is more likely that the RPA program manager is notified of the candidate process informally, through meetings, emails, and direct conversation.
Once the candidate process is nominated, then the RPA program management office (the manager or staff) will work with the process owner of the candidate to complete the initial assessment. This typically occurs during a meeting, in which the RPA program staff (specifically, a process expert) will complete the evaluation form on behalf of the process owner.
As a best practice, a representative from IT is involved in the intake process. The IT representative will ensure there are no other more viable alternatives to an RPA project. 
The process owner, RPA program manager, and the IT representative will sign the evaluation form to confirm they agree that the Candidate appropriate for RPA implementation.  This represents the official approval of the project.
Level 1 Process Map:  Step 2:  Prioritization [Ready for Review]
   Below is the Level 1 Process Map for Step 2: Prioritization.    This map depicts the Prioritization process for sequencing and scheduling RPA Candidates for implementation.

After the Candidate process has been deemed appropriate for RPA implementation, the RPA Program Office completes the prioritization phase. RPA program staff will add the Candidate process to the “New Candidate List” found here. 
The RPA PM schedules meeting with OCFO leadership and presents a recommendation for the approval and prioritization RPA Candidates. OCFO leadership can veto Candidates, in which case, the name of the project will be moved to a rejected list. OCFO leadership can also approve the Candidate, but de-prioritize it. In which case, the Candidate will be moved to the “Potential List”. In most cases, however, the candidate will remain on the “Candidate List” and prioritized for implementation.
Level 1 Process Map:  Step 3: Process Optimization [READY FOR REVIEW]
In this phase, a process experts assigned by the PMO will meet with the process owner, as well as an IT representative and a bot technical lead, to capture the as-is process. In this session, the team will also identify areas where the process might be improved in the automated future state. If issues are identified during the process optimization phase that cannot be overcome, then the project will be canceled.  
Level 1 Process Map:  Step 4. Design [Outstanding]
   Below is Process Map for Step 4. Design. The map below…

[Mention code review by tech lead.]


Level 1 Process Map: Step 5. Configure, Develop and Internal Test 
Below is Process Map for Step 5. Configure, Develop and Internal Test.  

In this phase, the development team completes the development and internal testing of the bot. Key documentation is also completed, including the Process Design Document (PDD) and the security questionnaire. This step lays the foundation for Step 5: Security and Privacy Review and Approval. The developer will also prepare a test plan, to be used in internal testing, as well as User Acceptance Testing (Step 7.) 
The staff work in teams supported by expert contractors.  The team approach allows the developers to share information, accelerate learning, divide responsibilities and work projects in parallel, and back each other up in the event that code changes or fixes are needed.  
 The developers review the existing process documentation and expand it to the level of detail needed to develop.  
All development is in the single, secure virtual environment (VDI) supported by OCIO specifically for robotics.  
The developers create test plans and test the automation before demonstrating it to the process owner and IT Security, and then hand it over to the process owner for User Acceptance testing in the virtual environment.  The developers fix errors and make changes as needed during the course of UAT.
For more specific guidance for this phase, go to the Technical Guidelines and Best Practices section of this document. 

Level 1 Process Map: Step 6. Security & Privacy Review/Approval [Feb 21 - outstanding - need process map]

Level 1 Process Map: Step 7. User Acceptance Testing [Awaiting Process Map]


Level 1 Process Map: Step 8. Bot Deployment [Awaiting process map]
[Map Pending]
In the Bot Deployment phase, the developer will change bot configuration so that the bot will access the production environments and data.  The Technical Lead will review the work to ensure it has been deployed correctly.
Level 1 Process Map: Step 9. Operate and Maintain [Awaiting process map]
[Map Pending]
The process owner or designee has the role of ‘Bot Custodian,’ monitoring the accuracy of results and identifying needed changes due to changes in the systems the bot touches or other reasons.  The process owner also periodically reviews the control logs and activity logs produced by the robotics software.  
The Bot Custodian or process owner may initiate a change request with the OCFO RPA program, to gain access to a developer to make changes.
The OCFO development teams maintain backup developers who can step in the event that the primary developer is unavailable.  
The OCFO Program Manager ensures that bot operations are monitored for quality and accuracy and that any issues are addressed.  



Appendix X: IT Platform
Hardware Requirements
Currently operating in VDI 
Proposals for Enterprise Servers
Server leasing initiative
Software Requirements
Depending on process
UiPath 
G-Suite
Shared Drive
Appendix X: IT Security and Privacy Process for ATO
[Link to Debra’s Document]
Appendix X: RPA Identity & Credential Management
A bot should use its own Service Accounts to access to GSA Google Drive, GSA LAN drive, and subsystems. 
Bot Identity & Credential Concept:  
Bot steward login to VDI with his/her ENT account, the bot use the service account credential  to access to the LAN shared folders and Google documents.  (this concept is not working yet due to GSA’s SecureAuth & SSO).  See diagram
Bot steward login to VDI with his/her ENT account,  the bot uses the steward credential to access to the LAN shared folders and Google documents.   (this one is proved out)
Bot steward login to VDI  with the bot's service account,  the bot use the service account credential  to access to the LAN shared folders and Google documents.  (This one need Tom’s approval for using service account to login to VDI BF2 pool)  


Bot Identity Storage Concept in Pilot & Phase 1
Approach - Storing login information in the Windows Credential Manager.  This is based on UiPath’s recommendation.  (Not proved out yet)
Limitation - Windows Credential Manager is per Windows User Profile.  When a bot has 2  Bot Stewards, both Stewards need to have the bot’s Service Accounts configure in their Windows Credential Manager.    
Bot Identity Storage Concept in Enterprise (TBD)
Using UiPath Orchestrator Assets.  UiPath Studio has two activities, Get Asset and Get Credential, that the Robot can use to extract information from assets stored in the Orchestrator database.
Source Code Management (WIP)
RPA repos in GSA GitHub.  
See GSA Standards in GitHub to request access.  
Financial Management Repos:
FM-RPA - private repo for RPA FM projects. FM = Financial Management.
FM-RPA OSS - this public repository is for RPA Open Source Software projects.


Testing 
UAT Readiness Checklist (TBD)
Production Deployment
Deployment Checklist (TBD)
The RPA developers use GSA Google Team Drive to hand over the production version of UiPath Studio project files to Bot Steward.
Once development is complete, developer will upload bot project file to Google Drive
Bot Steward logs into VDI (through VDI - BF2 pool) and downloads bot project file from Google Drive (one time action)
Bot Stewards open UiPath (through VDI - BF2 pool) and runs bot project file through UiPath (one time unless bot project file has been changed)
Resources:
RPA OCFO Pre-Prod Staging 
RPA FAS Pre-Prod Staging 


Project Closeout
The following must be completed in order to close out an RPA effort.
References
Email handling: RPA SMTP Relay Server Approval Security Questions
See Glossary in Annex

	
Appendix 1: Technical Configuration Guidelines and Best Practices

Environments Management as of 2/26/2019:
[Need to add this…re: BF2 and BF3, where to find license keys]
This appendix highlights common best practices which have been found outside the scope of the vendor provided training during the delivery and run phases of RPA projects. 
Often, in practice, there are numerous common areas which cause problems/inefficiencies on VM servers caused from continuous running of automation scripts, and these may cause a drop in “robot” performance/stability over time. By implementing these measures, this document attempts to aid developers in creating tasks which can run continuously and maintain performance. This section of the document will cover common resolutions to Windows, third party applications, and vendor-specific applications. 
General 
Environment Cleanup
Generally, it is recommended that the sequence calls an “environment clean-up” before and after each run where possible. In this clean up, the various best practices should be incorporated to make sure the runtime environment is stable, ensuring consistent performance. At a minimum, developers should close all instances of any application used in the process at the beginning and end of each process through the main process workflow. 
Third-Party Applications - Disable AutoRecover of Files
When automating a process using a third-party application (e.g. Microsoft Suite, Adobe Suite), configure the application to not save AutoRecover files. This will prevent the application from opening slowly an unexpected/forced closure and will prevent the unwanted notifications from appearing, potentially derailing the sequence. As an example, Microsoft Excel is shown below. 



Web Browsers
Browser Type
When accessing web pages, a specific browser type should be defined throughout the workflow. Unless otherwise specified, the latest version of Internet Explorer should be used to maximize compatibility with agency systems.

Browser Variable
A common problem with automation software is the interaction with multiple browser tabs/windows. When developing an automation using a web browser, it is advisable to attach browsers to a browser variable to maintain stability throughout the process. 
Activity Timing
Sequences that interact with third party applications or web pages can be plagued by timeouts and other issues that prevent them from proceeding to the following step/activity. Before full implementation of any automated process, web pages or applications that open or load slowly should be identified and targeted with extra attention. The activities or workflows that interact with problem web pages or applications should be developed to wait until a page has fully loaded, a window has opened or closed, or until a certain image has appeared before proceeding.
As a last resort, time delays can be used to help prevent a sequence from crashing by allowing a website to fully load, waiting for an application/program to open, or preventing a sequence from starting until a pre-determined date or time. However, special care should be used using time delays as this introduces unnecessary wait times, and potential process crashes into the automation.

Activity/Audit Logging
A customized audit log for each process is required to chronicle any issues that arise during the execution the process. 
The exact content and layout of these logs will vary depending on the automated process and the priorities of the process owners and stakeholders, but at minimum it should include information regarding a description of the task, when the task begins, what inputs it used (unclassified and no PII only), when the process completed, what outputs were created, and any output communications that were transmitted. 
The log should be constructed in the following delimited format:
Date/Time | Process/Sub-Process Name | Action Completed | Error Occurred, Process Details | Error Information
Error Logging
A customized error log for each process is required to chronicle any issues that arise during the execution the process. The log should be constructed in the following delimited format:
Date/Time | Process/Sub-Process Name | Error Occurred | Error Information | Exception Message | Bot Name | Action Completed (e.g. Handled, Skipped, Terminated)
Triggers
Triggers are a helpful way of allowing stakeholders to control the start of a bot’s operation through their key strokes and mouse clicks. It is best practice to include a trigger at the onset of the first workflow so that the user can easily activate the bot without needing to open the RPA software tool. The exact trigger type (e.g. email, click, keyboard/hotkeys, element, image, etc.) should be agreed upon with the process SMEs and other stakeholders prior to development. Timed starts may also be used in place of a trigger.
Variables
Developers should follow Microsoft’s Developer Network’s variable naming convention when establishing variable names. The below table contains a list of commonly used variables and their recommended naming convention. For more information, see Microsoft’s Developer Network’s guide to variable documentation.

Variable Type
Variable Content
Recommended Naming Convention
String
Text
“str” + Descriptive Name
Int32
Numbers / Integers
“int” + Descriptive Name
DataTable
Excel/CSV Arrays
“tbl” + Descriptive Name
Net.MailMessage
Outlook Messages
“mail” + Descriptive Name + “Mail”
Boolean
True or False
“bln” + Descriptive Name
List <T>
List or Array
“list” + Descriptive Name

Variables should follow the practice of “UpperCamelCase.” UpperCamelCase is the practice of writing compound words or phrases such that each word or abbreviation in the middle of the phrase begins with a capital letter, with no intervening spaces or punctuation (e.g. varReturnEmailAddress). This style assists developers and reviewers to quickly identify the purpose of a variable as they move through an unfamiliar code. 
Variables should be given names that describe the type of variable and content it will contain, including starting variables with “var” and arguments with “arg”. 
Input/Output Storage
The folders (e.g., on a local machine, Google Drive, shared drive, etc.) in which the bot’s inputs and outputs are stored should be reserved for exclusive bot use and not be shared with regular human activities. This will help to minimize the possibility of human users deleting, moving, or changing the names of crucial input or output files that the automated process needs to function. The sequestration of bot inputs and outputs also helps to facilitate simpler auditability, as all of the bots activities are centrally located and more easily traced.
Google Drive & Google Sheets
Any Google Drive folders or Google Sheets the bot needs to access must have shared access with either the bot’s credentials (if the bot has been provided standalone credentials for use during execution) or with any potential users of the automated process (if no separate bot credentials have been created). 
Any particular folder, file, or tab locking should also be removed before bot execution – or be included as part of the automated process – to be certain that the bot does not fail do to access failures. The bot will experience trouble accessing, opening, and using files with special protections and prevent it from completing its programmed tasks. Ideally, either the human user would unprotect and re-protect any files or folders before execution or this process would bookend the remainder of the automation. 
File Naming and Directory Information
Standard File Naming
Each workflow used throughout the process should be given a descriptive name – both in the project and file path – that accurately and succinctly details the range of activities included within. This will make future references easily decipherable for an unfamiliar user/developer.
When naming automation files, the following naming convention should be used:
Main Process File: MAIN_FileName_VersionNumber (e.g. MAIN_Process_01)
Sub-Process File: SUB_FileName (e.g.SUB_Process) 
Note: Sub-processes do not require a version number in the name as they will be executed through the main file.  However, special care should be taken when developing sub-processes and developers should practice common best practices for archiving these files during the development phase.
Robotic Process Automation: Naming Conventions
Naming conventions are set by IT and can be found here: 
https://docs.google.com/document/d/1iqjyz97_PpXwYkFre2NG41agQ2izly9jSPBMn2kwvks/edit#heading=h.8fm1oguhfdjs
System Account Name <Note: Sequence number will increase as bots are added.>
Can this be easily modified? Yes.  

ENT account format: 3lettersserviceorganizationabbreviation + rpa_testorprod + sequence number  

ENT account id examples: 
cforpa_testbot1
Fasrpa_prodbot1
cforpa_faschargeback_prodbot1 
VDI Desktop Name
Can this be easily modified? No. GSA VDI already estimated the naming standard.  The team assign BF2 pool for RPA prod. 

The following are the floating VDI desktop (for prod.) names based on GSA Standard. <Note: ’BF2’ is the VDI pool related to UiPath Bots>

I04TCC-BF2001 - xxx
I07R7C-BF2001 - xxx
Email Group/Address
Can this be easily modified? Yes. Contact GSA Google Team first before change the group name and group email address to avoid duplicate in GSA. 
Email group (mailing list) <Note: the key is to manage the email group distro list and subject line>

OCFO RPA PBS Chargeback
FAS RPA PSS New Offer
PBS RPA ProcessName

Email address used in a bot to deliver email notification.  Example: rpaprd01_gsa_rpa01.noreply@gsa.gov.  GSA Google team can only use @gsa.gov domain name to create account. 

Robot/Automated Process Name
Can this be easily modified? Yes. 

Format: businessprocessname_serviceorganizationabbreviation
OR
Format: serviceorganizationabbreviation_businessprocessname

Examples: 
FAS_chargeback_CFO
PSS_newoffer_FAS
OR
CFO_FASChargeback
FAS_PSSNewOffer

The project team documents process business name, bot name, service account names in RPA Service Accounts List in addition to capture the info. In TDD.  The inventory list is a consolidate list to crosswalk business process, bots, and service accounts.  

Directory Information
When establishing automated workflows, the following directory locations should be used:
Shared Workflows: [INSERT SHARED FILE DIRECTORY INFORMATION]
Logs: [INSERT LOG FILE DIRECTORY INFORMATION]
Process Metrics: [INSERT PROCESS METRICS FILE INFORMATION]
Process Architecture

Segmentation
In order to maintain control over the error handling, reusability, and general organization of a sequence, components within the process should be broken out into multiple parts. Each section within the process should be set up as its own workflow, with each piece linked together to form a singular, continuous process. 
Each individual workflow will possess its own error handling and error response protocol, but still the same variable and activity naming conventions. The entire process should operate and look the same, regardless of which component workflow the user/developer is in.
The process should be broken out in a logical manner resulting from the detailed process assessment/mapping conducted before development begins. The segmentation of the process should align as closely if not exactly to the requirements and steps listed in the Process Design Document. This will serve as a checklist for developers to confirm all customer requirements have been met and provide reviewers with a logical guide to auditing the process. The exact number of sequence/workflow components will vary depending on the process, but it is generally best to segment the process based on systems and application functionality. 
The example below illustrates how separate workflows can be combined to form a single process. Each individual workflow can be developed, tested, and updated separately without affecting the functionality of the remaining components. 



Open and Exiting Windows and Applications
The presence of multiple windows or applications on a screen can slow or even derail a sequence if not handled correctly. Therefore, only having windows or applications open when needed is crucial to maintaining an efficient and reliable process. It is best practice to open a program/window immediately before it is needed, and close it after it is needed. This is particularly helpful for windows that tend to have similarly labeled titles, such as browsers or web pages. 
One exception to this rule is if a sequence is looping through multiple instances of like tasks on the same program or web page. In this instance, closing and reopening the program or web page each time will add significant processing time to execution. Instead, the application or web page should be closed after the looped process. Additionally developers should understand standard system timeout procedures and build in automated processes that refresh the connection before the system times out. 
UIPath Guidelines
Error Handling
TryCatch
Each component within a sequence – individual workflows in the total process as well as sub-parts within those workflows – must be encased in error handling via a TryCatch activity. The entire component should be placed within the ‘Try’ section. In the ‘Catch’, there should be – at minimum – a generic ‘Exceptions’ catch set up in which the error will be logged (see error logging). 
Write Line
The ‘Write Line’ activity is a helpful way to test and monitor a sequence without disrupting or stopping it. It is most helpful as a tool for tracking real time execution progress for items that do not need to be tracked within a separate runtime or error log. As such, it can be used throughout a process so that the changing value of a variable can be tracked throughout, an activity that creates an error can be quickly identified, and/or so that testing/validation is completed before syncing with other systems.
Note: Take special care when using Write Lines within loops as significant repeated logging will require additional memory that may crash the application
Log Message
The ‘Log Message’ activity is a helpful way to monitor Bot progress and identify errors in an automation after it is finished. The activity writes a provided diagnostic message at the specified level in both the machine’s log files and on the log page of Orchestrator. This activity should be used throughout a process at major intervals as well as in all error logs. 
Commenting 
Labeling Activities and Pinning Annotations
When first placed into a workflow/sequence, activities retain their default naming in UiPath (e.g. the “Get Text” activity shows with a title of “Get Text”). To prevent the need to re-map the process or follow each step to determine how it all aligns to the manual process, activities should be renamed to describe the action. For example, instead of just ‘Click’ rename the activity to ‘Click Enter Button on Homepage’. The descriptions should allow the viewer to read through the automated process like a narrative without requiring detailed knowledge of how each UiPath activity functions.



Pinning Annotations
To provide additional information about the activity, add an annotation to the activity with all the information you would like to save with the activity and pin the annotation to the activity by clicking the pin icon on the annotation window. 


The resulting activity includes the pinned annotation below the activity title:






Comments
Comments are used to embed labels or instructions within a sequence. While the activity labeling (as described above) will detail each step for the user, comments strategically inserted within the sequence will assist in identifying broader process steps and other notes that should be included (for example, identifying when/where variables are created or how a decision point / IF activity is functioning). Comments are particularly helpful for expressing broader steps that the individual activities may not capture and for highlighting areas for review.
Comments should be scattered through the sequence to help complete the narrative started by the activity labeling. This way, the sequence will now read similarly to the process documentation.



Lastly, a comment should also be placed at the beginning of the workflow that discusses its overall purpose/intent, necessary input parameters, any resulting outputs (e.g. variables, files, actions, etc.), as well as the date of its last update and the name of its developer.
Design
Sequence v. Flowchart Layout

When laying out a process, the flowchart layout should be used for the MAIN workflow, while sequences should be used for each sub-process. This ensures the main processes flow is clearly understood and proper segmentation techniques are followed.  
If v. Switch Activities
When designing workflows with conditional outcomes, developers will utilize “If” and “Switch” activities. “If” activities should be used when there are bilateral outcomes (e.g. If the value is between 1 – 10 then do A, else do B). If there are multilateral outcomes (e.g. If the value is between 1-5 then do A, if it is between 6-10 do B, but if the value is 2 or 3 then do X in addition to A) the “Switch” activity should be used in place of the “If” activity. Nested “Ifs” can clutter workflows and make it difficult for less familiar reviewer to review. 
See below for an example of a multilateral workflow using an “If” activity and the same workflow streamlined with a “Switch” activity. 
If Activities (Nested) Example

Switch Activity Example


‘Invoke Workflow’ Activity
The ‘Invoke Workflow’ activity enables users to segment a process into multiple workflows for simplified and accelerated development and error handling. With this activity, each section within the sequence can be set up as its own workflow, with each piece linked together at the end to form a singular process (see Section 4.1 - Segmentation). 
Each individual workflow will possess its own error handling and error response protocol, but still the same variable and activity naming convention. The entire process should operate and look the same, regardless of which component workflow the user is in.



Each individual workflow usually require inputs, which should either come from source files (e.g. Excel workbooks, web pages, applications, etc.) or, ideally, from values retrieved or utilized within previous steps of the process. Inputs should only come from source files when it is the first instance or reference of that file within the entire process; the bot should not return to the same file unless the data it is retrieving has undergone updates or revisions during the execution of a prior workflow. 
The table below is from a sample process that employs this principle. The process is composed of nine separate workflows (represented by the green circles), intermingled with manual/human tasks (the blue rectangles). Note that some of the workflows are used multiple times throughout the process. This standardized segmentation has allowed the developer to create only nine workflows for eleven separate steps within the automated process. 



Evaluating Automations

Once automations have been developed and undergone initial user acceptance testing, they will be reviewed by DASA FIM for quality assurance and adherence to the development guideline standards. Newly developed automations will also be tested against existing automations to ensure they do not interfere with bots currently in production. Following the above guidelines will help minimize the level of rework required and streamline the review and integration processes. Automations will be evaluated against the following criteria: 
Segmentation and Modularity
Separation of concerns with dedicated workflows allowing for granular development and testing
Ability to extract, share, and reuse components workflows between projects 
Number of applicable reused components or workflows from the DASA FIM Bot Squad thought asset library
Maintainability & Flexibility 
Ease in which changes can be made when moving automation to different environments or machines, enabled by good structure and design
Ease in which updates can be made due to fiscal and annual turnover as well as potential process updates, enabled by good structure and design
Keep environment setting in external configuration files/Orchestrator making it easy to run automation in both testing and production environments
Readability
Standardization in process structure
Frequency and relevance of comments and annotations
Meaningfulness of names for workflow files, activities, arguments, and variables 
Flexibility
Ease in which changes can be made when moving automation to different environments or machines, enabled by good structure and design
Ease in which updates can be made due to fiscal and annual turnover as well as potential process updates, enabled by good structure and design
Reliability
Level of exception handling and error reporting 
Inclusion of real time execution progress updates for customers and users
Notifications and logging for audit purposes 
Developer testing
Security Concept Diagram


Appendix 2: Organizational Roles and Responsibilities
[This section will provide a list of the key roles and responsibilities]
Program Manager
Business Analyst (Business Case Owner)
Implementation Lead
Process Owner / Bot Steward
Developer
Technical Lead (Environment and Configuration Support)
Program Manager
Serves as an advocate in the Office of the Chief Financial Officer on automation matters and, serves as a change agent for initiatives concerned with improving the effectiveness and efficiency of the organization. 

Works collaboratively within OCFO and other GSA organizations to identify impediments to the successful and effective accomplishment of agency mission and goals.

Conceives and recommends projects or studies to advance the state of robotics. Plans and conducts pioneering work in robotics and automation across GSA.

Coordinates technical elements of the organization's program(s) with related activities of other government agencies, promoting mutual cooperation in areas which can be combined for more effective results.

Develops comprehensive and detailed project plans, client strategies and resource requirements.

Directs and performs budget planning and execution to support project development and delivery. 

Establishes evaluation criteria and measurement to assess projects on an ongoing basis.  

Oversees project reviews, adjustments in funding and timeliness. 

Resolves problems or conflicts impeding progress, assuring that contractor and agency staff work effectively as a team to complete the projects within established timelines.

Monitors technical aspects of broad programmatic issues to ensure successful completion, recommending changes or solutions to problems or redirection of effort as required.

Supervises and directs employees engaged in the various aspects of program management and business development. Ensures timely performance of a satisfactory quality and quantity of work.
Process Owner 
Serves as the subject matter expert for the candidate process. Produces initial/existing process documenting, liaises with business unity; optimizes process for automation. Shares ownership of monitoring and sampling of outputs. Ensures updates are made as policies, source systems, and/or data change. 
PMO Support Staff
Supports program manager in areas such as: project management standards, risk management, auditing/documentation tracking, license management, team communications, security and other approvals
Project Coordinator (Note: role could be combined with Process Expert)
Responsible for project outcomes. Creates and manages schedules, project level risks, assigns and tracks tasking, troubleshoots non-technical blockers/issues. Responsible for tracking required project-level documentation.
Process Expert
Responsible for assessing appropriateness of RPA candidates, as well as current state process documentation. Estimates benefits of RPA solution.
Technical Lead
Works with process architect to optimize an RPA solution for each project. Develops or oversees technical solution writing. Coaches developers. Performs code reviews to ensure quality.
Developer
Specializes in development and testing the RPA solution. Writes test plans and coaches business owner through UAT. May also write technical solutions (Future State) documentation as assigned.)
[Need to add IT roles]



Appendix X: Links to Templates, Tools, and Artifacts

Implementation Step
Key Links
Step 1: Intake 
Intake Form
Evaluation Form
Program Management Workbook
Step 2: Prioritization
Step 3: Process Optimization
Process Design Document Template
Step 4: Design
Step 5: Configure, Develop and Internal Test
Test Plan Template (Only necessary if not included in PDD)
Step 6: Security and Privacy Review and Approval 
Security Questionnaire (Within Program Management Workbook)
Privacy Threshold Assessment
PIA Assessment
Bot Custodian Form Template
System/ Data Owner Access Form Template
Link to e-Sign
Step 7: User Acceptance Testing
Test Plan Template or PDD
Step 8: Bot Deployment
Formal Acceptance Letter (sample)
Step 9: Operate and Maintain
Process Design Document, Operations and Maintenance Plan


Glossary of Terms
Automated Process
General term used to describe a process being automated through the use of computers and software
Attended bots
Type of bot that requires human trigger. Some properties of an attended bot:
Reside on a workstation
Triggered by humans
Idea for processes that require human interaction

Bot
Short for “robots” that are generally designed/developed by the RPA developer. Bots are configurable software set up to perform assigned tasks assigned (think Digital workforce).
2 types of bots: Attended and Unattended bots













GSA Business Process Owner (GSA-BPO)
Subject matter experts of their respective process areas. They work closely with the RPA Practitioners to prioritize, define, translate, test, and implement automated processes. BPOs are the ultimate authority on the process being automated.
Robotics Process Automation (RPA)
Automation of a manual process that is largely rules based, structured, and repetitive using software robots, also called bots. An RPA tool maps a process for a robot to follow so that the bot can operate in place of a human.
RPA Governance Board (RPA-GB)
Group consisting of members across GSA (both technical and business POCs) who aim to develop a single RPA management program that addresses technologies, best practices, and overall support business organizations looking to automate legacy manual processes. RPA-GB supports the resolution of automation related issues and works with the RPA-PG and business lines to solve challenges. RPA-GB also reviews and prioritizes resources/funding and enterprise level development projects being worked on by the RPA-PG.
RPA Practitioner Group (RPA-PG)
Group consisting of those who develop and implement business projects that leverage RPA tools in order to support GSA, our customers, stakeholders, and business line partners. They do so by taking inventory of and analyzing existing manual processes, and communicating guidance on automation and automation results in order to reduce manual labor costs to support the processes, and increase efficiencies. Ultimately the practitioners ensure manual processes that can be automated are automated using best practices, including applying consistency in bot development, accuracy in execution of processes, and ensuring automation is of high value to the business.
Unattended bots
Type of bot that does not require human trigger and are like batch processes on the Cloud. They are ideal for reducing work of back-office employees. Some properties of an unattended bot:
Can be deployed to physical or virtual environments
Operate without human touch
Can run in batch mode
Can be accessed remotely, with scheduling, workload management, reporting, auditing, and monitoring centralized
Complete a data processing task in the background

Workflow
Workflow is the definition, execution and automation of business processes where tasks, information or documents are passed from one participant to another for action, according to a set of procedural rules.


