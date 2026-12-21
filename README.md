# Official Gazettes Year Management

<img width="1065" height="937" alt="year_management" src="https://github.com/user-attachments/assets/9e39021c-80f0-4aa1-a4ab-fbacbc45075b" />

📌 **Project Type:** Internal Business Automation

💻 **Platform:** Windows Desktop

🐍 **Language:** Python

⚙️ **Application:** Desktop GUI

✅ **Status:** Production Use

## Overview

Official Gazettes Year Management is a centralized Python-based desktop application designed to automate annual publication-year transitions within an existing official gazette monitoring and quality assurance platform.

The application monitors the availability of new publication years across 35 independent official gazette sources and provides centralized control over the year configuration used by 70 production and QA scripts.

Each publication source can transition independently to a new monitoring period, allowing the system to accommodate different publication schedules without requiring manual modifications to individual automation scripts.

The project extends the existing Official Gazettes Monitoring & QA platform by introducing a dedicated configuration and maintenance layer.

## Business Problem

Official gazette publishers do not transition to a new publication year simultaneously.

Some institutions make the new publication year available immediately, while others introduce it weeks or months later. Publications belonging to the previous year may also remain relevant after the calendar year has changed.

A fixed calendar-based transition would therefore create a risk of missed publications, incomplete monitoring, or attempts to access publication years that are not yet available.

Previously, annual transitions required manual modifications to individual production and QA scripts. As the monitoring platform expanded to 35 publication sources and 70 source-specific automation scripts, this approach became increasingly time-consuming and difficult to maintain consistently.

A centralized solution was needed to detect new publication years, manage transitions independently for each source, preserve monitoring of the previous year, and eliminate repetitive annual script modifications.

## Challenges Solved

The application was developed to address operational and maintenance challenges within an established production automation environment.

Major challenges included:

- Managing annual transitions across 35 independent publication sources with different publication schedules.
- Detecting the availability of new publication years across heterogeneous website structures.
- Supporting delayed publication-year transitions without interrupting existing monitoring workflows.
- Preserving access to publications belonging to the previous year.
- Reducing the risk of premature activation of unavailable publication years.
- Synchronizing year configurations across 70 production and QA scripts.
- Eliminating repetitive manual modifications to individual automation scripts.
- Maintaining independent production and QA verification layers while ensuring consistent monitoring periods.
- Providing persistent, source-specific transition states.
- Separating automatic availability detection from user-controlled activation.
- Preserving existing production functionality while introducing centralized configuration management.

## Solution

The desktop application provides a dedicated control layer for managing publication-year transitions throughout the existing monitoring platform.

The **Target Year** field allows the user to specify the publication year to be checked, making the application reusable for future annual transitions without requiring changes to its underlying logic.

The **CHECK FOR NEW YEAR** action launches source-specific verification routines that inspect the configured publication websites and determine whether the target publication year is available.

Only sources that have not yet transitioned to the target year are included in subsequent verification runs, eliminating redundant website checks and progressively reducing the verification workload as more sources complete their annual transitions.

The verification process runs in a background thread, keeping the desktop interface responsive. Configuration controls are temporarily disabled during execution to prevent conflicting changes.

The application provides a real-time execution log and a color-coded final report, distinguishing between:

- Confirmed availability of the target publication year.
- Absence of newly available publication years among the checked sources.
- Verification failures caused by connectivity issues, unexpected website structures, or inconsistent publication data.

The final report includes execution time, while a Windows taskbar notification alerts the user when verification is complete.

### Source-Specific Transition Control

Each of the 35 publication sources has an individual checkbox representing its active transition state.

These checkboxes are functional configuration controls rather than simple visual status indicators.

Once the availability of a new publication year has been verified, the user can activate the transition for the corresponding source through its checkbox and confirmation dialog.

The confirmed selection updates the centralized year configuration used by the associated production and QA scripts.

Both automation layers then monitor the newly activated publication year and the preceding year, while sources that have not yet transitioned retain their existing monitoring periods.

This approach allows different publication sources to operate with different active year configurations during the same calendar period.

Transitions are reversible. The user can deactivate a previously confirmed transition through the same checkbox interface, restoring the preceding active publication year.

Configuration changes are applied by the production and QA scripts during their next execution, without requiring modifications to their source code or rebuilding the existing applications.

### Centralized Configuration Management

The shared configuration also incorporates calendar-aware year filtering, automatically excluding obsolete publication years from monitoring.

For example, during the transition from 2026 to 2027:

| Calendar Year | Active Publication Year | Monitoring Period |
| --- | --- | --- |
| 2026 | 2026 | 2025–2026 |
| 2027 | 2026 | 2026 |
| 2027 | 2027 | 2026–2027 |

This mechanism preserves monitoring continuity while automatically excluding publication years that are no longer operationally relevant.

### Configuration Integrity & Data Protection

The centralized configuration mechanism includes several safeguards to maintain configuration integrity:

- Validation of configuration structure and publication-year values.
- Automatic backup of the previous JSON configuration before saving changes.
- Temporary-file-based saving with atomic file replacement.
- Error handling for configuration loading and saving failures.
- Support for separate production and testing configuration files.

These safeguards reduce the risk of configuration corruption and support safer testing and maintenance of the production environment.

## System Integration & Maintenance Automation

Official Gazettes Year Management extends the existing monitoring platform without replacing its established production or QA functionality.

The integrated system consists of three complementary layers:

| Layer | Responsibility |
| --- | --- |
| Production Monitoring | Detection of newly published official gazette issues |
| Independent QA Verification | Detection of structural changes, irregularities, and monitoring discrepancies |
| Year Management | Centralized publication-year configuration and controlled annual transitions |

The integration required adapting 35 production scripts and 35 QA scripts to use a shared year configuration while preserving their source-specific monitoring and verification logic.

This architecture separates recurring configuration changes from individual script implementation.

Future annual transitions can therefore be managed through the desktop interface rather than through repeated source-code maintenance.

The verification layer uses a hybrid web data extraction architecture, combining lightweight HTTP requests and HTML parsing with browser automation where dynamic website content requires it.

Source-specific validation routines examine publication-year indicators, archive structures, issue identifiers, publication dates, document links, and file naming patterns, depending on the characteristics of each website.

Unexpected structures and inconsistent publication data are reported as verification failures rather than being silently interpreted as unavailable publication years.

The project represents an additional level of automation: automating the maintenance of an already automated business workflow.

## Business Impact

- Eliminated repetitive annual modifications across 70 production and QA scripts.
- Centralized publication-year management for 35 independent sources.
- Reduced the risk of missed publications during annual transitions.
- Preserved monitoring continuity across consecutive publication years.
- Enabled independent transitions based on actual publication-year availability rather than fixed calendar dates.
- Reduced the risk of inconsistent year settings between production and QA scripts.
- Simplified recurring system maintenance through centralized configuration management.
- Improved visibility into the transition status of individual publication sources.
- Preserved user control over configuration changes through explicit activation and confirmation.
- Improved the long-term scalability and maintainability of the existing automation platform.

## Key Features

- Centralized desktop GUI
- Configurable target publication year
- Automated publication-year availability checks across 35 sources
- Source-specific transition controls
- Confirmation dialogs for transition activation
- Persistent transition states
- Shared JSON configuration
- Dynamic monitoring of up to two consecutive publication years
- Synchronized year settings across 70 production and QA scripts
- Independent source-specific verification routines
- Real-time execution log
- Publication-year availability and source-unavailability reporting
- Reusable annual transition mechanism
- Calendar-aware monitoring period calculation
- Selective verification of sources awaiting transition
- Reversible publication-year transitions
- Hybrid HTTP and browser-based verification
- Website structure and publication metadata validation
- Background thread execution
- Thread-safe GUI communication through queues
- Temporary configuration control locking
- Execution time reporting
- Windows taskbar completion notification
- Configuration validation
- Automatic configuration backups
- Atomic configuration file replacement
- Separate production and testing configuration support

## Technologies

- Python
- Tkinter
- JSON-based configuration management
- pathlib
- Selenium WebDriver
- BeautifulSoup
- Requests
- Regular Expressions
- Browser automation
- Windows Desktop Automation
- lxml
- XPath
- CSS Selectors
- Unicode Normalization
- Threading
- Thread-safe Queues
- ctypes / Windows API
- Atomic File Operations

The application combines source-specific website verification routines with centralized configuration management to support recurring annual transitions across an established production automation environment.

## Related Project

[Official Gazettes Monitoring & QA](https://github.com/milena-stankovic/official_gazette_monitoring_qa)

Official Gazettes Year Management was developed as an extension of this platform, providing centralized annual configuration management for its production and independent QA layers.

## Notes

This project was developed for internal business workflow automation and operates in conjunction with source-specific production and QA modules.

The repository intentionally excludes source code because it contains organization-specific business logic, internal configuration structures, and automation workflows.

Screenshots and documentation are provided to demonstrate the application's functionality, configuration architecture, integration model, and business impact.

## Portfolio

This project is part of a broader portfolio focused on business process automation, document processing, quality assurance, workflow optimization, and automation system maintainability using Python.
