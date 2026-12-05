# Lesson 3 — Windows Application Management

## Project

Small Business IT Support & Cloud Operations Lab

Company: Desert Bay Trading LLC

Phase: Windows Desktop Support and PowerShell

Classification: Implemented / Lab practice / Concept studied

## Objective

Develop practical Windows application administration,
software inventory, installation, removal, repair
and incident troubleshooting skills.

## Environment

- Windows 11 Home Single Language
- Windows PowerShell 5.1
- Windows Package Manager (WinGet)
- Windows Installer
- Ubuntu WSL
- Docker Compose
- GLPI Helpdesk

## Section 1 — Application Management Fundamentals

Topics covered:

- Win32 desktop applications
- Microsoft Store applications
- Portable applications
- EXE, MSI and MSIX installation formats
- Application dependencies
- Per-user and system-wide installations
- Application installation directories
- Windows Registry
- User Account Control
- Windows Installer service

Verified the Windows application environment,
installation directories, WinGet availability
and Windows Installer service configuration.

## Section 2 — Application Inventory

Practiced:

- Installed application discovery using WinGet
- Registry-based software inventory
- Application name, version and publisher inspection
- AppX and MSIX package inventory
- PowerShell object filtering
- CSV software inventory report generation

The inventory report was stored outside the Git
repository to avoid publishing personal software data.

Completion: Operator-confirmed.

## Section 3 — Application Installation and Updates

Test application: Notepad++

Package ID: Notepad++.Notepad++

Installed version: 8.9.9.1

Installation format: MSI (x64)

Package source: WinGet

Verified results:

- Application was not installed before the test.
- Installer downloaded successfully.
- Installer hash verification succeeded.
- Installation completed successfully.
- Installation exit code: 0.
- Installed executable was present.
- Product and file versions matched.
- Authenticode signature status: Valid.
- Application launch and document test reported successful.

Software update inspection identified 22 available
application upgrades at the time of testing.

No unrelated applications were upgraded.

Silent installation and automated deployment
were covered as concepts.

## Section 4 — Application Removal and Repair

Practiced:

- Application repair option inspection
- Windows Installer registration inspection
- WinGet repair workflow
- Application functionality verification
- Application uninstallation
- Post-uninstallation inventory verification
- Executable and registry verification
- User data preservation checks

Concepts covered:

- Repair versus reset versus reinstall
- MSI product codes
- Installation and uninstallation failures
- Application dependencies
- Windows compatibility issues
- MSI error codes and diagnostic logging

Completion: Operator-confirmed.

The exact repair result and removal exit code
were not supplied for independent review.

## Section 5 — Application Troubleshooting

Tools used:

- Windows Event Viewer
- Reliability Monitor
- Get-WinEvent
- Get-Process
- PowerShell COM objects
- Windows shortcut inspection
- GLPI Helpdesk

### Workplace Incident — GLPI Ticket 16

Title: Notepad++ application will not open

Requester: Hassan Rahman

Department: Sales

Priority: Medium

Classification: Controlled lab simulation

### Symptoms

The application failed to launch through
an intentionally misconfigured lab shortcut.

### Troubleshooting

- Checked application installation status.
- Checked the actual application executable.
- Inspected the shortcut target.
- Identified the incorrect executable path.
- Corrected the shortcut configuration.
- Tested application launch and document access.

### Root Cause

The simulated shortcut referenced a nonexistent
application executable.

### Resolution

Corrected the shortcut target and working directory.

The operator reported successful completion of
the troubleshooting exercise and GLPI ticket closure.

Ticket status: Closed (operator-confirmed).

No additional problems were reported.

## Screenshot Evidence

| Number | Filename |
|---|---|
| 43a | 43-windows-application-environment-a.png |
| 43b | 43-windows-application-environment-b.png |
| 44 | 44-winget-application-inventory.png |
| 45 | 45-registry-software-inventory.png |
| 46 | 46-packaged-application-inventory.png |
| 47 | 47-software-inventory-report.png |
| 48 | 48-application-installation-verification.png |
| 49 | 49-application-removal-verification.png |
| 50 | 50-application-troubleshooting-incident.png |

All nine screenshot files were confirmed present
and non-empty through terminal output.

Screenshot contents were not independently inspected.

## Skills Developed

- Windows application administration
- Software asset inventory
- PowerShell software discovery
- Package management using WinGet
- Software installation and removal
- Digital signature verification
- Application troubleshooting
- Windows event log analysis
- Incident management and documentation

## Limitations

- All workplace activities were performed in a lab.
- Actual application crashes were not deliberately induced.
- The shortcut failure was simulated safely.
- Silent installation and actual software upgrades
  were studied rather than executed.
- Some practical results were operator-confirmed
  without complete terminal output verification.

## Lesson Status

- Practical activities: Completed as reported
- Screenshot availability: Verified (9/9)
- GLPI incident: Closed as reported
- Documentation: Prepared
- Git publication: Pending
- Interview assessment: Pending
