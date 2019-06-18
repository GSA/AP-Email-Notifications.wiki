## Appendix 1: Technical Configuration Guidelines and Best Practices

This appendix highlights common best practices which have been found outside the scope of the vendor provided training during the delivery and run phases of RPA projects. 

Often, in practice, there are numerous common areas which cause problems/inefficiencies on VM servers caused from continuous running of automation scripts, and these may cause a drop in “robot” performance/stability over time. By implementing these measures, this document attempts to aid developers in creating tasks which can run continuously and maintain performance. This section of the document will cover common resolutions to Windows, third party applications, and vendor-specific applications. 

## General 

### Environment Cleanup

Generally, it is recommended that the sequence calls an “environment clean-up” before and after each run where possible. In this clean up, the various best practices should be incorporated to make sure the runtime environment is stable, ensuring consistent performance. At a minimum, developers should close all instances of any application used in the process at the beginning and end of each process through the main process workflow. 

### Third-Party Applications - Disable AutoRecover of Files

When automating a process using a third-party application (e.g. Microsoft Suite, Adobe Suite), configure the application to not save AutoRecover files. This will prevent the application from opening slowly an unexpected/forced closure and will prevent the unwanted notifications from appearing, potentially derailing the sequence. As an example, Microsoft Excel is shown below. 

### Web Browsers

Browser Type
When accessing web pages, a specific browser type should be defined throughout the workflow. Unless otherwise specified, the latest version of Internet Explorer should be used to maximize compatibility with agency systems.

Browser Variable
A common problem with automation software is the interaction with multiple browser tabs/windows. When developing an automation using a web browser, it is advisable to attach browsers to a browser variable to maintain stability throughout the process. 

### Activity Timing

Sequences that interact with third party applications or web pages can be plagued by timeouts and other issues that prevent them from proceeding to the following step/activity. Before full implementation of any automated process, web pages or applications that open or load slowly should be identified and targeted with extra attention. The activities or workflows that interact with problem web pages or applications should be developed to wait until a page has fully loaded, a window has opened or closed, or until a certain image has appeared before proceeding.

As a last resort, time delays can be used to help prevent a sequence from crashing by allowing a website to fully load, waiting for an application/program to open, or preventing a sequence from starting until a pre-determined date or time. However, special care should be used using time delays as this introduces unnecessary wait times, and potential process crashes into the automation.

### Activity/Audit Logging

A customized audit log for each process is required to chronicle any issues that arise during the execution the process. 
The exact content and layout of these logs will vary depending on the automated process and the priorities of the process owners and stakeholders, but at minimum it should include information regarding a description of the task, when the task begins, what inputs it used (unclassified and no PII only), when the process completed, what outputs were created, and any output communications that were transmitted. 

The log should be constructed in the following delimited format:
Date/Time | Process/Sub-Process Name | Action Completed | Error Occurred, Process Details | Error Information
Error Logging

A customized error log for each process is required to chronicle any issues that arise during the execution the process. The log should be constructed in the following delimited format:
Date/Time | Process/Sub-Process Name | Error Occurred | Error Information | Exception Message | Bot Name | Action Completed (e.g. Handled, Skipped, Terminated)

### Triggers

Triggers are a helpful way of allowing stakeholders to control the start of a bot’s operation through their key strokes and mouse clicks. It is best practice to include a trigger at the onset of the first workflow so that the user can easily activate the bot without needing to open the RPA software tool. The exact trigger type (e.g. email, click, keyboard/hotkeys, element, image, etc.) should be agreed upon with the process SMEs and other stakeholders prior to development. Timed starts may also be used in place of a trigger.

### Variables

Developers should follow Microsoft’s Developer Network’s variable naming convention when establishing variable names. The below table contains a list of commonly used variables and their recommended naming convention. For more information, see Microsoft’s Developer Network’s guide to variable documentation.

Variables should follow the practice of “UpperCamelCase.” UpperCamelCase is the practice of writing compound words or phrases such that each word or abbreviation in the middle of the phrase begins with a capital letter, with no intervening spaces or punctuation (e.g. varReturnEmailAddress). This style assists developers and reviewers to quickly identify the purpose of a variable as they move through an unfamiliar code. 

Variables should be given names that describe the type of variable and content it will contain, including starting variables with “var” and arguments with “arg”. 

### Input/Output Storage

The folders (e.g., on a local machine, Google Drive, shared drive, etc.) in which the bot’s inputs and outputs are stored should be reserved for exclusive bot use and not be shared with regular human activities. This will help to minimize the possibility of human users deleting, moving, or changing the names of crucial input or output files that the automated process needs to function. The sequestration of bot inputs and outputs also helps to facilitate simpler auditability, as all of the bots activities are centrally located and more easily traced.

### Google Drive & Google Sheets

Any Google Drive folders or Google Sheets the bot needs to access must have shared access with either the bot’s credentials (if the bot has been provided standalone credentials for use during execution) or with any potential users of the automated process (if no separate bot credentials have been created). 
Any particular folder, file, or tab locking should also be removed before bot execution – or be included as part of the automated process – to be certain that the bot does not fail do to access failures. The bot will experience trouble accessing, opening, and using files with special protections and prevent it from completing its programmed tasks. Ideally, either the human user would unprotect and re-protect any files or folders before execution or this process would bookend the remainder of the automation. 

### File Naming and Directory Information

Standard File Naming

Each workflow used throughout the process should be given a descriptive name – both in the project and file path – that accurately and succinctly details the range of activities included within. This will make future references easily decipherable for an unfamiliar user/developer.

When naming automation files, the following naming convention should be used:

* Main Process File: MAIN_FileName_VersionNumber (e.g. MAIN_Process_01)

* Sub-Process File: SUB_FileName (e.g.SUB_Process) 

* Note: Sub-processes do not require a version number in the name as they will be executed through the main file.  However, special care should be taken when developing sub-processes and developers should practice common best practices for archiving these files during the development phase.

### Directory Information

When establishing automated workflows, the following directory locations should be used:

Shared Workflows: [INSERT SHARED FILE DIRECTORY INFORMATION]
Logs: [INSERT LOG FILE DIRECTORY INFORMATION]
Process Metrics: [INSERT PROCESS METRICS FILE INFORMATION]

### Process Architecture

**Segmentation**

In order to maintain control over the error handling, re-usability, and general organization of a sequence, components within the process should be broken out into multiple parts. Each section within the process should be set up as its own workflow, with each piece linked together to form a singular, continuous process. 
Each individual workflow will possess its own error handling and error response protocol, but still the same variable and activity naming conventions. The entire process should operate and look the same, regardless of which component workflow the user/developer is in.

The process should be broken out in a logical manner resulting from the detailed process assessment/mapping conducted before development begins. The segmentation of the process should align as closely if not exactly to the requirements and steps listed in the Process Design Document. This will serve as a checklist for developers to confirm all customer requirements have been met and provide reviewers with a logical guide to auditing the process. The exact number of sequence/workflow components will vary depending on the process, but it is generally best to segment the process based on systems and application functionality. 

The example below illustrates how separate workflows can be combined to form a single process. Each individual workflow can be developed, tested, and updated separately without affecting the functionality of the remaining components.

**Open and Exiting Windows and Applications**

The presence of multiple windows or applications on a screen can slow or even derail a sequence if not handled correctly. Therefore, only having windows or applications open when needed is crucial to maintaining an efficient and reliable process. It is best practice to open a program/window immediately before it is needed, and close it after it is needed. This is particularly helpful for windows that tend to have similarly labeled titles, such as browsers or web pages. 
One exception to this rule is if a sequence is looping through multiple instances of like tasks on the same program or web page. In this instance, closing and reopening the program or web page each time will add significant processing time to execution. Instead, the application or web page should be closed after the looped process. Additionally developers should understand standard system timeout procedures and build in automated processes that refresh the connection before the system times out. 

### UIPath Guidelines for Error Handling

**TryCatch**

Each component within a sequence – individual workflows in the total process as well as sub-parts within those workflows – must be encased in error handling via a TryCatch activity. The entire component should be placed within the ‘Try’ section. In the ‘Catch’, there should be – at minimum – a generic ‘Exceptions’ catch set up in which the error will be logged (see error logging). 

**Write Line**

The ‘Write Line’ activity is a helpful way to test and monitor a sequence without disrupting or stopping it. It is most helpful as a tool for tracking real time execution progress for items that do not need to be tracked within a separate runtime or error log. As such, it can be used throughout a process so that the changing value of a variable can be tracked throughout, an activity that creates an error can be quickly identified, and/or so that testing/validation is completed before syncing with other systems.

Note: Take special care when using Write Lines within loops as significant repeated logging will require additional memory that may crash the application

**Log Message**

The ‘Log Message’ activity is a helpful way to monitor Bot progress and identify errors in an automation after it is finished. The activity writes a provided diagnostic message at the specified level in both the machine’s log files and on the log page of Orchestrator. This activity should be used throughout a process at major intervals as well as in all error logs. 

### Commenting 

**Labeling Activities and Pinning Annotations**

When first placed into a workflow/sequence, activities retain their default naming in UiPath (e.g. the “Get Text” activity shows with a title of “Get Text”). To prevent the need to re-map the process or follow each step to determine how it all aligns to the manual process, activities should be renamed to describe the action. For example, instead of just ‘Click’ rename the activity to ‘Click Enter Button on Homepage’. The descriptions should allow the viewer to read through the automated process like a narrative without requiring detailed knowledge of how each UiPath activity functions.

**Pinning Annotations**

To provide additional information about the activity, add an annotation to the activity with all the information you would like to save with the activity and pin the annotation to the activity by clicking the pin icon on the annotation window. 

**Comments**

Comments are used to embed labels or instructions within a sequence. While the activity labeling (as described above) will detail each step for the user, comments strategically inserted within the sequence will assist in identifying broader process steps and other notes that should be included (for example, identifying when/where variables are created or how a decision point / IF activity is functioning). Comments are particularly helpful for expressing broader steps that the individual activities may not capture and for highlighting areas for review.
Comments should be scattered through the sequence to help complete the narrative started by the activity labeling. This way, the sequence will now read similarly to the process documentation.

Lastly, a comment should also be placed at the beginning of the workflow that discusses its overall purpose/intent, necessary input parameters, any resulting outputs (e.g. variables, files, actions, etc.), as well as the date of its last update and the name of its developer.
Design

**Sequence v. Flowchart Layout**

When laying out a process, the flowchart layout should be used for the MAIN workflow, while sequences should be used for each sub-process. This ensures the main processes flow is clearly understood and proper segmentation techniques are followed.  

**If v. Switch Activities**

When designing workflows with conditional outcomes, developers will utilize “If” and “Switch” activities. “If” activities should be used when there are bilateral outcomes (e.g. If the value is between 1 – 10 then do A, else do B). If there are multilateral outcomes (e.g. If the value is between 1-5 then do A, if it is between 6-10 do B, but if the value is 2 or 3 then do X in addition to A) the “Switch” activity should be used in place of the “If” activity. Nested “Ifs” can clutter workflows and make it difficult for less familiar reviewer to review. 

**‘Invoke Workflow’ Activity**

The ‘Invoke Workflow’ activity enables users to segment a process into multiple workflows for simplified and accelerated development and error handling. With this activity, each section within the sequence can be set up as its own workflow, with each piece linked together at the end to form a singular process (see Section 4.1 - Segmentation). 

Each individual workflow will possess its own error handling and error response protocol, but still the same variable and activity naming convention. The entire process should operate and look the same, regardless of which component workflow the user is in.

Each individual workflow usually require inputs, which should either come from source files (e.g. Excel workbooks, web pages, applications, etc.) or, ideally, from values retrieved or utilized within previous steps of the process. Inputs should only come from source files when it is the first instance or reference of that file within the entire process; the bot should not return to the same file unless the data it is retrieving has undergone updates or revisions during the execution of a prior workflow. 

The table below is from a sample process that employs this principle. The process is composed of nine separate workflows (represented by the green circles), intermingled with manual/human tasks (the blue rectangles). Note that some of the workflows are used multiple times throughout the process. This standardized segmentation has allowed the developer to create only nine workflows for eleven separate steps within the automated process. 

**Evaluating Automations**

Once automations have been developed and undergone initial user acceptance testing, they will be reviewed by DASA FIM for quality assurance and adherence to the development guideline standards. Newly developed automations will also be tested against existing automations to ensure they do not interfere with bots currently in production. Following the above guidelines will help minimize the level of rework required and streamline the review and integration processes. Automations will be evaluated against the following criteria: 

**Segmentation and Modularity**
* Separation of concerns with dedicated workflows allowing for granular development and testing
* Ability to extract, share, and reuse components workflows between projects 
* Number of applicable reused components or workflows from the DASA FIM Bot Squad thought asset library

Maintainability & Flexibility 
* Ease in which changes can be made when moving automation to different environments or machines, enabled by good structure and design
* Ease in which updates can be made due to fiscal and annual turnover as well as potential process updates, enabled by good structure and design
* Keep environment setting in external configuration files/Orchestrator making it easy to run automation in both testing and production environments

Readability
* Standardization in process structure
* Frequency and relevance of comments and annotations
* Meaningfulness of names for workflow files, activities, arguments, and variables 

Flexibility
* Ease in which changes can be made when moving automation to different environments or machines, enabled by good structure and design
* Ease in which updates can be made due to fiscal and annual turnover as well as potential process updates, enabled by good structure and design

Reliability
* Level of exception handling and error reporting 
* Inclusion of real time execution progress updates for customers and users
* Notifications and logging for audit purposes 




