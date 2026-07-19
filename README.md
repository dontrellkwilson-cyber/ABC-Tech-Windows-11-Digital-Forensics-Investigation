<h1 align="center">ABC Tech Windows 11 Digital Forensics Investigation</h1>

<p align="center">
  <strong>Autopsy Case Creation, Evidence Identification, Artifact Analysis, and Incident Reporting Lab</strong>
</p>

---

## Project Overview

This lab documents a forensic examination of a Windows 11 workstation image associated with a suspected internal policy violation at ABC Tech. The investigation focused on deleted files, possible planning documents, an unauthorized executable, Windows event logs, Microsoft Edge artifacts, Prefetch data, hardware installation records, and thumbnail cache files.

Autopsy 4.22.0 was used to create the case, ingest the forensic image, locate potential evidence, review file metadata, and document the results. The analysis was performed against the provided image rather than the original workstation.

## Scenario

ABC Tech suspected that confidential company information may have been viewed, modified, deleted, or transferred through an unauthorized channel. The goal of the examination was to identify artifacts that could help reconstruct activity on the workstation and determine whether the evidence supported the suspected policy violation.

The analysis did not attempt to make a legal determination or assign intent. Each artifact was evaluated according to what it could prove, what it suggested, and what additional evidence would still be required.

## Lab Objectives

- Create and configure an Autopsy forensic case.
- Add the supplied Windows disk image as the evidence source.
- Review user directories, deleted files, Windows logs, browser artifacts, and system records.
- Identify and document ten potential evidence items.
- Record file names, source paths, timestamps, metadata, and investigative relevance.
- Correlate artifacts without overstating what the evidence proves.
- Produce a written incident report and screenshot evidence packet.

## Environment and Tools

| Component | Details |
|---|---|
| Forensic platform | Autopsy 4.22.0 |
| Evidence source | `wgu_scenario.001` |
| Evidence type | Windows disk image |
| Investigated operating system | Windows 11 |
| Primary user profile | `Users\Administrator` |
| Case type | Single-user Autopsy case |
| Selected time zone | `(GMT-5:00) America/New_York` |
| Main ingest focus | Recent Activity and file-system artifact review |

## Skills Demonstrated

- Digital evidence intake and case organization
- Disk-image ingestion
- File-system navigation
- Deleted-file identification
- NTFS metadata review
- Windows event-log identification
- Browser artifact analysis
- Prefetch interpretation
- Device installation log review
- Thumbnail cache examination
- Evidence correlation
- Scope and limitation documentation
- Technical incident reporting

---

## Phase 1: Autopsy Case Creation

### 1. Start a New Case

I opened Autopsy and selected **New Case**. I used a single-user case so the evidence and case database would be stored locally in the assigned lab environment.

<table>
<tr>
<td width="50%" valign="top">
<img src="https://github.com/user-attachments/assets/528b537d-d38e-4db6-9b63-a199acd01aac"
       alt="Autopsy New Case start screen"
       width="100%">
<p align="center"><em>Figure C-01: Autopsy New Case start screen.</em></p>
</td>
<td width="50%" valign="top">
 <img src="https://github.com/user-attachments/assets/239638c9-5590-4642-a340-5981c069b7f6"
       alt="Autopsy case name and base directory configuration"
       width="100%">
<p align="center"><em>Figure C-02: Case name and base directory configuration.</em></p>
</td>
</tr>
</table>

### 2. Enter Case and Examiner Information

The case information was entered and checked before continuing. The optional information screen was used to associate the examiner with the case.

<table>
<tr>
<td width="50%" valign="top">
<img src="https://github.com/user-attachments/assets/4916dec8-9d25-4a9b-b85b-da86c3df0d8f"
       alt="Autopsy optional case and examiner information form"
       width="100%">
<p align="center"><em>Figure C-03: Optional case and examiner information.</em></p>
</td>
<td width="50%" valign="top">
 <img src="https://github.com/user-attachments/assets/ac526e99-cb1a-48c7-a45c-69f39d66995c"
       alt="Autopsy host selection before adding the forensic data source"
       width="100%">
<p align="center"><em>Figure C-04: Host selection before adding the data source.</em></p>
</td>
</tr>
</table>

### 3. Select the Evidence Type and Image

Because the evidence was supplied as a segmented disk image, I selected **Disk Image or VM File**, browsed to `wgu_scenario.001`, and confirmed the path as `W:\wgu_scenario.001`.

<table>
<tr>
<td width="50%" valign="top">
<img src="https://github.com/user-attachments/assets/f8779940-d7d7-46bc-8f96-3cc1dc94067e"
       alt="Autopsy Disk Image or VM File source-type selection"
       width="100%">
<p align="center"><em>Figure C-05: Disk Image or VM File selected as the source type.</em></p>
</td>
<td width="50%" valign="top">
 <img src="https://github.com/user-attachments/assets/a913201c-76b0-4b1a-b1bf-0b4c3cfd0cb0"
       alt="Autopsy file browser selecting the wgu_scenario 001 forensic image"
       width="100%">
<p align="center"><em>Figure C-06: Browsing to the supplied forensic image.</em></p>
</td>
</tr>
</table>

<p align="center">
 <img src="https://github.com/user-attachments/assets/7d000375-f6b2-4c86-a811-0cb1ef29a81b"
       alt="Autopsy selected image path and America New York time-zone configuration"
       width="100%">
</p>
<p align="center"><em>Figure C-07: The selected image path and time-zone configuration.</em></p>

### 4. Configure Ingest and Add the Source

I reviewed the ingest configuration and used the Recent Activity module to process common user and system artifacts. Autopsy added the data source and began analysis. The completion screen noted that the source was added while non-critical errors were encountered, so the case log would be the next place to review if those messages affected a required artifact.

<table>
<tr>
<td width="50%" valign="top">
<img src="https://github.com/user-attachments/assets/ecb14f8f-5b10-4354-9686-2afb246b8901"
       alt="Autopsy ingest-module configuration with Recent Activity enabled"
       width="100%">
<p align="center"><em>Figure C-08: Ingest configuration with Recent Activity enabled.</em></p>
</td>
<td width="50%" valign="top">
<img src="https://github.com/user-attachments/assets/2c519821-529d-4f5e-8bb0-cc02a13e842a"
       alt="Autopsy confirmation that the forensic image was added and processing began"
       width="100%">
<p align="center"><em>Figure C-09: The forensic image was added and processing began.</em></p>
</td>
</tr>
</table>

---

## Phase 2: Evidence Identification Workflow

### User Directory Review

I began with the `Users\Administrator` profile and reviewed common locations such as Desktop, Documents, Downloads, AppData, Pictures, and Recent. User-profile locations were important because they could contain planning documents, downloaded tools, browser databases, and deleted files.

<p align="center">
   <img src="https://github.com/user-attachments/assets/740a1f51-d1ae-4aba-843c-ab3e2084293a"
       alt="Autopsy displaying the Administrator user-profile directories"
       width="100%">
</p>
<p align="center"><em>Figure D-01: Review of the Administrator user directories.</em></p>

### Deleted File Review

The **Deleted Files** view was used to identify entries no longer available through the normal allocated file view. The Desktop folder was then reviewed directly to locate the deleted `secret.txt` artifact.

<table>
<tr>
<td width="50%" valign="top">
<img src="https://github.com/user-attachments/assets/4b7f64bf-2d7e-4e01-bdd8-533baa9e697c"
       alt="Autopsy Deleted Files view used during evidence identification"
       width="100%">
<p align="center"><em>Figure D-02: Deleted Files review.</em></p>
</td>
<td width="50%" valign="top">
<img src="https://github.com/user-attachments/assets/5ee9cfe6-84ed-4860-98c7-f3a59e9707b0"
       alt="Autopsy displaying the deleted secret txt file on the Administrator Desktop"
       width="100%">
<p align="center"><em>Figure D-03: Deleted `secret.txt` located on the Administrator Desktop.</em></p>
</td>
</tr>
</table>

### Windows Event Log Review

I navigated to `Windows\System32\winevt\Logs` and selected `Security.evtx` and `System.evtx`. These files were preserved as evidence sources for later event parsing and timeline review.

<table>
<tr>
<td width="50%" valign="top">
<img src="https://github.com/user-attachments/assets/e90a0150-4fe2-4755-9222-791452f38e72"
       alt="Autopsy displaying Security evtx in the Windows event-log directory"
       width="100%">
<p align="center"><em>Figure D-04: `Security.evtx` selected for login and access review.</em></p>
</td>
<td width="50%" valign="top">
 <img src="https://github.com/user-attachments/assets/c314b2fa-1a6e-4c20-874f-ca318629544a"
       alt="Autopsy displaying System evtx in the Windows event-log directory"
       width="100%">
<p align="center"><em>Figure D-05: `System.evtx` selected for system activity review.</em></p>
</td>
</tr>
</table>

### Executable and Browser Artifact Review

The executable file view was used to locate `logger.exe` under the Administrator Downloads folder. Microsoft Edge cookie data and Prefetch records were also examined to document browser use.

<table>
<tr>
<td width="50%" valign="top">
<img src="https://github.com/user-attachments/assets/a7e17c28-acff-4366-838b-f292a998da00"
       alt="Autopsy executable-file view displaying logger exe in the Administrator Downloads folder"
       width="100%">
<p align="center"><em>Figure D-06: `logger.exe` selected in the executable file view.</em></p>
</td>
<td width="50%" valign="top">
 <img src="https://github.com/user-attachments/assets/1d5fd42c-5990-4e8b-81a1-2a8bfc4ccb27"
       alt="Autopsy displaying the Microsoft Edge Cookies database"
       width="100%">
<p align="center"><em>Figure D-07: Microsoft Edge cookie artifact review.</em></p>
</td>
</tr>
</table>

<p align="center">
 <img src="https://github.com/user-attachments/assets/03e54b29-2299-46f9-b51e-9a643974fb1c"
       alt="Autopsy displaying Microsoft Edge Prefetch records in Windows Prefetch"
       width="100%">
</p>
<p align="center"><em>Figure D-08: Microsoft Edge Prefetch records reviewed in `Windows\Prefetch`.</em></p>

### Hardware and Thumbnail Review

`setupapi.dev.log` was reviewed as a device and hardware installation log. The Windows Explorer thumbnail-cache databases were also inspected because cached thumbnails may preserve traces of visual files that were previously opened or displayed.

<table>
<tr>
<td width="50%" valign="top">
<img src="https://github.com/user-attachments/assets/af96e06b-ced1-4eb1-8ab6-24e829d67ea9"
       alt="Autopsy displaying setupapi dev log device-installation content"
       width="100%">
<p align="center"><em>Figure D-09: Device installation log content.</em></p>
</td>
<td width="50%" valign="top">
 <img src="https://github.com/user-attachments/assets/0f24a115-a46c-402c-aeec-169098b1a22e"
       alt="Autopsy displaying the Windows Explorer thumbnail-cache database"
       width="100%">
<p align="center"><em>Figure D-10: Windows thumbnail-cache database review.</em></p>
</td>
</tr>
</table>

---

## Phase 3: Documented Potential Evidence

### Evidence Summary

| Evidence ID | Artifact | Source Location | Investigative Purpose | Caution |
|---|---|---|---|---|
| E-01 | `Security.evtx` | `Windows\System32\winevt\Logs` | Login and access-event review | The screenshot identifies the log file; individual events must still be parsed. |
| E-02 | `todo.docx` | `Users\Administrator\Documents` | Possible planning or intent document | File presence alone does not establish intent. |
| E-03 | `logger.exe` | `Users\Administrator\Downloads` | Possible unauthorized executable | Presence does not prove execution or malicious behavior. |
| E-04 | Deleted `secret.txt` | `Users\Administrator\Desktop` | Sensitive-data instruction and evidence-deletion language | Strong content evidence, but it does not prove the instruction was completed. |
| E-05 | `System.evtx` | `Windows\System32\winevt\Logs` | Startup, shutdown, service, and system-event review | Requires event-level analysis before drawing conclusions. |
| E-06 | Edge `Cookies` | `Users\Administrator\AppData\Local\Microsoft\Edge\User Data\Default\Network` | Browser and site-interaction context | Cookies show browser activity, not data exfiltration by themselves. |
| E-07 | `MSEDGE.EXE-37D25FA8.pf` | `Windows\Prefetch` | Evidence that Microsoft Edge executed | Prefetch does not reveal the full purpose of each session. |
| E-08 | `setupapi.dev.log` | `Windows\INF` | Device and hardware installation history | The log must be searched for a specific device before claiming USB use. |
| E-09 | `thumbcache_32.db` | `Users\Administrator\AppData\Local\Microsoft\Windows\Explorer` | Cached visual-file context | A thumbnail cache entry does not automatically prove ownership or intent. |
| E-10 | Edge `History` | `Users\Administrator\AppData\Local\Microsoft\Edge\User Data\Default` | Browser-history and external-resource review | The database should be parsed to identify specific URLs and times. |

### E-01: Security Event Log

`Security.evtx` was identified at:

```text
Windows\System32\winevt\Logs\Security.evtx
```

The artifact is relevant because it may contain authentication, logon, account, and access-related events. In this lab, the screenshot confirms the evidence path, file metadata, and selection inside Autopsy. A complete event-level finding would require parsing the log and documenting the event IDs, timestamps, accounts, and logon types involved.

<p align="center">
   <img src="https://github.com/user-attachments/assets/78e2b796-37e7-4813-a3b1-60155eb67214"
       alt="Autopsy displaying Security evtx as potential login and access evidence"
       width="100%">
</p>
<p align="center"><em>Figure E-01: `Security.evtx` selected as potential login and access evidence.</em></p>

### E-02: Possible Planning Document

`todo.docx` was located in:

```text
Users\Administrator\Documents\todo.docx
```

The file was documented because a task or planning document could provide context about user actions. The visible metadata showed a file size of 6,238 bytes and timestamps associated with late May 2025. The screenshot establishes the file's existence and location, but the document contents must be reviewed before making a claim about intent.

<p align="center">
  <img src="https://github.com/user-attachments/assets/f3197f2a-75ff-4002-8367-e47f4c6fe0fa"
       alt="Autopsy displaying todo docx in the Administrator Documents folder"
       width="100%">
</p>
<p align="center"><em>Figure E-02: `todo.docx` located in the Administrator Documents folder.</em></p>

### E-03: Possible Unauthorized Executable

`logger.exe` was found in:

```text
Users\Administrator\Downloads\logger.exe
```

The file was 8,192 bytes and was located in a user Downloads folder rather than a managed application directory. The name and location made it relevant to the investigation, but those facts alone do not prove that the file was executed, functioned as a keylogger, or performed a malicious action. Execution evidence should be correlated with Prefetch, Amcache, Shimcache, event logs, scheduled tasks, services, or endpoint telemetry.

<p align="center">
 <img src="https://github.com/user-attachments/assets/464a2d77-4e3c-406b-9521-6f82d5556ce3"
       alt="Autopsy displaying logger exe as a possible unauthorized executable"
       width="100%">
</p>
<p align="center"><em>Figure E-03: `logger.exe` documented as a possible unauthorized executable.</em></p>

### E-04: Deleted Sensitive Text File

The strongest content-based artifact was the deleted file:

```text
Users\Administrator\Desktop\secret.txt
```

Autopsy recovered the following text:

```text
email: hacker123@gmail.com.
Remember to send confidential information and data to the designated email.
Delete any evidence afterwards and make sure to not get caught doing so.
```

This content directly refers to confidential information, an external email destination, and deletion of evidence. The file was marked unallocated, which is consistent with a deleted artifact. It strongly supports the need for further investigation, but it does not prove that data was actually transmitted or identify who completed the action.

<p align="center">
 <img src="https://github.com/user-attachments/assets/38b1eca6-8c9d-4565-a5a6-dadf0699767b"
       alt="Autopsy displaying the recovered contents of deleted secret txt"
       width="100%">
</p>
<p align="center"><em>Figure E-04: Recovered contents of the deleted `secret.txt` file.</em></p>

### E-05: System Event Log

`System.evtx` was selected at:

```text
Windows\System32\winevt\Logs\System.evtx
```

This log can support the review of system startups, shutdowns, service activity, driver events, and other operating system changes. The screenshot confirms the artifact and source path. Specific incident conclusions would require documenting the event IDs and timestamps relevant to the suspected activity window.

<p align="center">
  <img src="https://github.com/user-attachments/assets/a88c7ae2-2f00-4d9b-aaa0-5d85daf42a2d"
       alt="Autopsy displaying System evtx for system-activity analysis"
       width="100%">
</p>
<p align="center"><em>Figure E-05: `System.evtx` identified for system-activity analysis.</em></p>

### E-06: Microsoft Edge Cookies

The Edge Cookies SQLite database was located at:

```text
Users\Administrator\AppData\Local\Microsoft\Edge\User Data\Default\Network\Cookies
```

The visible cookie artifact referenced `scorecardresearch.com` and showed an access time of `2025-05-01 17:35:02 UTC`. This documented browser storage associated with that domain, which may have resulted from direct browsing or third-party web content. It was not evidence that company data was transferred. Cookie records are most useful when correlated with browsing history, downloads, cache entries, and network logs.

<p align="center">
  <img src="https://github.com/user-attachments/assets/06e659d8-2343-4cff-815c-bec3e9d776b9"
       alt="Autopsy displaying the Microsoft Edge Cookies database and visible cookie metadata"
       width="100%">
</p>
<p align="center"><em>Figure E-06: Microsoft Edge Cookies database documented in the user profile.</em></p>

### E-07: Microsoft Edge Prefetch

The selected Prefetch file was:

```text
Windows\Prefetch\MSEDGE.EXE-37D25FA8.pf
```

The Prefetch artifact supports the conclusion that Microsoft Edge executed on the workstation. The selected record showed a size of 9,414 bytes and a modified time of `2025-05-15 15:05:39 UTC`. Prefetch supports application-execution analysis but does not establish which websites were visited or whether data was transmitted.

<p align="center">
 <img src="https://github.com/user-attachments/assets/7db7c125-fad7-4cc0-ad9b-c03d737aa458"
       alt="Autopsy displaying the Microsoft Edge Prefetch file and metadata"
       width="100%">
</p>
<p align="center"><em>Figure E-07: `MSEDGE.EXE-37D25FA8.pf` documented as browser-execution evidence.</em></p>

### E-08: Device Installation Log

The device installation log was located at:

```text
Windows\INF\setupapi.dev.log
```

The log records hardware and driver installation activity and can support the investigation of attached devices. The screenshot confirms the file path, a size of 176,192 bytes, and readable installation-log content. A claim that a specific removable device was installed or connected would require locating the related device instance ID, hardware ID, serial number, and installation timestamps within the log and correlating them with registry or event data.

<p align="center">
 <img src="https://github.com/user-attachments/assets/481aa091-b47f-42ae-92f5-d88b73bef059"
       alt="Autopsy displaying setupapi dev log for hardware and device review"
       width="100%">
</p>
<p align="center"><em>Figure E-08: `setupapi.dev.log` documented for hardware and device review.</em></p>

### E-09: Thumbnail Cache Database

The thumbnail cache artifact was located at:

```text
Users\Administrator\AppData\Local\Microsoft\Windows\Explorer\thumbcache_32.db
```

The database was 1,048,576 bytes and showed an accessed timestamp of `2025-05-27 16:25:18 UTC`. Thumbnail databases can retain reduced-size images generated when visual files are displayed in Windows Explorer. This evidence can help identify previously displayed images, including files that may later have been deleted, but the database must be parsed to connect a thumbnail to a specific source file.

<p align="center">
  <img src="https://github.com/user-attachments/assets/01fb1852-cafb-4043-a4ba-7667649c78b6"
       alt="Autopsy displaying thumbcache 32 db as visual-cache evidence"
       width="100%">
</p>
<p align="center"><em>Figure E-09: `thumbcache_32.db` documented as visual-cache evidence.</em></p>

### E-10: Microsoft Edge History

The Edge History database was identified at:

```text
Users\Administrator\AppData\Local\Microsoft\Edge\User Data\Default\History
```

The file was 229,376 bytes and had a modified time of `2025-05-15 19:01:02 UTC`. This SQLite database can contain visited URLs, visit counts, download information, and timestamps. The screenshot documents the source database, but individual browsing records should be parsed, exported, or queried before making a claim about a specific site, download, search, or external service.

<p align="center">
  <img src="https://github.com/user-attachments/assets/812f2a40-83bf-4ec2-bed1-5d2ce599460d"
       alt="Autopsy displaying the Microsoft Edge History SQLite database"
       width="100%">
</p>
<p align="center"><em>Figure E-10: Microsoft Edge History database documented for browsing analysis.</em></p>

---

## Artifact Timestamp Summary

The following timestamps were visible in Autopsy. They are file-system or artifact timestamps and should not automatically be treated as the exact time of a user action.

| Artifact | Visible Timestamp Information |
|---|---|
| `todo.docx` | Modified `2025-05-23 20:06:26 UTC`; created/accessed/changed `2025-05-27 16:27:16 UTC` |
| `logger.exe` | Modified `2025-05-23 20:06:39 UTC`; created `2025-05-27 15:19:25 UTC`; accessed `2025-05-27 16:35:10 UTC` |
| `secret.txt` | Modified `2025-05-27 15:16:43 UTC`; created `2025-05-27 16:26:49 UTC`; marked unallocated |
| `Security.evtx` | Modified `2025-05-27 16:13:37 UTC` |
| `System.evtx` | Modified `2025-05-27 15:28:15 UTC` |
| Edge `Cookies` | Modified `2025-05-15 06:54:59 UTC` |
| Edge `History` | Modified `2025-05-15 19:01:02 UTC` |
| `MSEDGE.EXE-37D25FA8.pf` | Modified `2025-05-15 15:05:39 UTC`; accessed `2025-05-27 13:19:36 UTC` |
| `setupapi.dev.log` | Modified `2025-05-14 02:16:10 UTC` |
| `thumbcache_32.db` | Modified `2025-04-22 23:33:37 UTC`; accessed `2025-05-27 16:25:18 UTC` |

## Key Findings

1. **A deleted file contained direct instructions involving confidential information.** The recovered `secret.txt` text referenced sending confidential data to an external email address and deleting evidence afterward.
2. **A possible planning document was present.** `todo.docx` may provide additional context, but its contents must be reviewed before drawing conclusions.
3. **A suspicious executable was stored in the Downloads folder.** `logger.exe` was documented, although its presence does not prove execution or malicious function.
4. **Microsoft Edge activity was supported by multiple artifacts.** Cookies, History, and an Edge Prefetch file showed browser use and provided sources for deeper browsing analysis.
5. **Windows event logs were preserved for timeline reconstruction.** `Security.evtx` and `System.evtx` can support event-level review of authentication and system activity.
6. **Hardware and visual-cache sources were available.** `setupapi.dev.log` and `thumbcache_32.db` could provide additional context if parsed for specific device or image records.

## Overall Assessment

The evidence supports ABC Tech's concern that the workstation may have been used in a manner inconsistent with company policy. The deleted `secret.txt` file is the strongest artifact because its contents explicitly mention confidential information and evidence deletion. `todo.docx`, `logger.exe`, browser artifacts, Windows event logs, hardware records, and thumbnail data add context and create several paths for further investigation.

The evidence does **not** independently prove that confidential data was transmitted, identify the person who performed the activity, or confirm that `logger.exe` executed. A final determination would require correlation with email records, network traffic, endpoint logs, cloud activity, file-access auditing, and parsed event data.

## Investigation Limitations

- The analysis was limited to the supplied forensic image.
- No live-response data was collected from the original workstation.
- Network packet captures, firewall logs, proxy logs, and DNS logs were not available.
- Email server records and the external recipient mailbox were not examined.
- Browser databases were identified, but this README does not claim specific web activity beyond artifacts visible in the screenshots.
- The presence of `logger.exe` does not prove that it was executed.
- File-system timestamps may reflect copying, extraction, restoration, or metadata changes rather than the precise time of user activity.
- User intent cannot be determined from a single artifact.

## Recommended Next Steps

- Parse `Security.evtx` for relevant logon, account, process, and object-access events.
- Parse `System.evtx` for service, driver, startup, shutdown, and device-related events.
- Review the contents and document properties of `todo.docx`.
- Calculate cryptographic hashes for `logger.exe` and submit the hash to approved malware-analysis resources.
- Check Prefetch, Amcache, Shimcache, scheduled tasks, services, and Defender logs for `logger.exe` execution evidence.
- Query the Edge History database for visited URLs, downloads, timestamps, and search terms.
- Search browser downloads, cache, and webmail artifacts for evidence of data transfer.
- Search `setupapi.dev.log` and the registry for removable-device serial numbers and connection times.
- Parse the thumbnail databases and correlate recovered thumbnails with original file paths.
- Compare the workstation timeline with email, network, cloud, and data-loss prevention logs.

## Evidence Handling Principles

The lab followed common digital forensics practices by analyzing a forensic image rather than changing the original workstation. The work emphasized documentation, repeatability, cautious interpretation, and separation between observed facts and investigative conclusions.

Guidance referenced in the supporting report includes:

- NIST SP 800-86, *Guide to Integrating Forensic Techniques into Incident Response*
- ISO/IEC 27037, guidance for identifying, collecting, acquiring, and preserving digital evidence
- SWGDE best practices for digital evidence collection
- Autopsy Data Source Integrity documentation

## Repository Structure

```text
ABC-Tech-Autopsy-Digital-Forensics-Lab/
├── README.md
├── docs/
│   ├── ABC-Tech-Digital-Forensics-Incident-Report.pdf
│   └── ABC-Tech-Screenshot-Evidence-Packet.pdf
└── images/
    ├── C-01-autopsy-new-case.png
    ├── C-02-case-information.png
    ├── ...
    ├── E-09-thumbnail-cache.png
    └── E-10-edge-history.png
```

## Lab Documentation

- **[ABC Tech Digital Forensics Incident Report](https://github.com/user-attachments/files/30164713/ABC-Tech-Digital-Forensics-Incident-Report.pdf)**
- **[ABC Tech Screenshot Evidence Packet](https://github.com/user-attachments/files/30164726/ABC-Tech-Screenshot-Evidence-Packet.pdf)**

## Conclusion

This lab demonstrates a complete entry-level forensic workflow: creating a case, loading a disk image, navigating the file system, locating deleted data, identifying Windows and browser artifacts, documenting potential evidence, and explaining investigative limitations. The strongest result was the recovery of `secret.txt`, while the remaining artifacts provided supporting context and clear directions for deeper analysis.

---

> **Academic Lab Notice:** This repository documents a controlled educational scenario. The findings apply only to the supplied lab image and should not be treated as conclusions about a real person or production system.
