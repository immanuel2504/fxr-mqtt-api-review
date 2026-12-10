# REST and MQTT API schema review

## Latest MQTT issue tracker

[MQTT Documentation Issue Tracker.xlsx](project/Issue%20Tracker/MQTT%20Documentation%20Issue%20Tracker.xlsx)

Tracks all 58 MQTT findings with six columns: finding, command, issue, status, remaining work, and response/update. Findings opens first; Summary is the second tab. Status means corrected in the working MQTT schema, using the published documentation as the starting point. Publication is a separate step.

## Latest REST review

[Download Unified REST API Schema Review - Developer Corrections.xlsx](project/Developer%20Requests/Unified%20REST%20API%20Schema%20Review%20-%20Developer%20Corrections.xlsx)

The workbook contains 13 REST review sheets and 158 review rows covering 25 endpoint operations: configuration, network, mode, region, certificates and OS, time and NTP, logs, status and version, cable compensation, and hostname. Each sheet includes the affected endpoint and schema location, numbered problems, current and proposed schemas, developer actions or questions, and a Developer response / update column. Applications are set aside for a separate review.

This workbook is the current consolidated REST review for the development team. Review proposals and questions require the corresponding developer corrections or confirmation; inclusion in the workbook does not mean an issue is resolved. MQTT review documents are tracked separately below.

## Complete project

The [project folder](project) contains the schemas, review workbooks, master trackers, group documents, source report, changes, and validation records.

| Files | Location |
|---|---|
| Developer review workbooks and requests | [Developer Requests](project/Developer%20Requests) |
| Master tracking workbooks | [Issue Tracker](project/Issue%20Tracker) |
| Approved documentation schemas | [Approved Schemas](project/Approved%20Schemas) |
| Developer source specification | [Developer Updates](project/Developer%20Updates) |
| Documentation team source | [Documentation Team Updates](project/Documentation%20Team%20Updates) |
| Corrected schema copies | [Corrected Schemas](project/Corrected%20Schemas) |
| Review documents and PDFs | [Review Documents](project/Review%20Documents) |
| Source report | [Source Reports](project/Source%20Reports) |
| Change records | [Changes](project/Changes) |
| Validation records | [Validation](project/Validation) |
| Original documentation project | [Original Project](project/Original%20Project) |

The latest REST review workbook is linked above. Earlier workbooks and group PDFs are retained in their existing folders. Pending technical questions remain open for developer confirmation.

## MQTT group reviews

All 58 service-check findings are organized into 11 groups. Each group PDF explains the current supplied schema, proposed corrections, examples and acceptance criteria.

The reviews compare the supplied OpenAPI JSON with the FXR MQTT API service-check report dated 24 November 2026. They identify differences between that report and the supplied copy, including items already corrected in that copy.

## Group PDFs

| Group | Topic | Findings | Document |
|---|---|---|---|
| 1 | Request fields IDs and error codes | ASC-9, ASC-13, ASC-14, ASC-15, ASC-50 | [PDF](pdfs/Group-1-MQTT-schema-ticket.pdf) |
| 2 | User application commands | ASC-12, ASC-39, ASC-40, ASC-41, ASC-42 | [PDF](pdfs/Group-2-user-application-schema-ticket.pdf) |
| 3 | Reader modes tag memory and tag events | ASC-6, ASC-7, ASC-8, ASC-16, ASC-24, ASC-29, ASC-33, ASC-34, ASC-57 | [PDF](pdfs/Group-3-reader-mode-and-tag-event-schema-ticket.pdf) |
| 4 | Network settings and hostname | ASC-1, ASC-17, ASC-18, ASC-27, ASC-28, ASC-30 | [PDF](pdfs/Group-4-network-and-hostname-schema-ticket.pdf) |
| 5 | Data connections batching retention and alerts | ASC-2, ASC-3, ASC-4, ASC-5, ASC-32 | [PDF](pdfs/Group-5-data-connections-and-event-settings-ticket.pdf) |
| 6 | Time zones NTP reader status and versions | ASC-19, ASC-22, ASC-23, ASC-31, ASC-43, ASC-51, ASC-55, ASC-56 | [PDF](pdfs/Group-6-time-ntp-and-reader-status-ticket.pdf) |
| 7 | GPIO and LED settings | ASC-20, ASC-44, ASC-52 | [PDF](pdfs/Group-7-GPIO-and-LED-schema-ticket.pdf) |
| 8 | Region channels and radio settings | ASC-21, ASC-53, ASC-54 | [PDF](pdfs/Group-8-region-and-channel-schema-ticket.pdf) |
| 9 | Antenna cable compensation | ASC-10, ASC-35, ASC-36 | [PDF](pdfs/Group-9-cable-compensation-schema-ticket.pdf) |
| 10 | Logging levels and side effects | ASC-11, ASC-37, ASC-45, ASC-58 | [PDF](pdfs/Group-10-logging-schema-ticket.pdf) |
| 11 | Certificates firmware and app installation | ASC-25, ASC-26, ASC-38, ASC-46, ASC-47, ASC-48, ASC-49 | [PDF](pdfs/Group-11-certificates-updates-and-installation-ticket.pdf) |

## Earlier ticket and editable documents

- [ASC-9 individual ticket PDF](pdfs/ASC-9-MQTT-schema-ticket.pdf)
- [ASC-9 editable Word ticket](documents/ASC-9-MQTT-schema-ticket.docx)
- [Group 1 editable Word document](documents/Group-1-MQTT-schema-ticket.docx)

## Validation and firmware decisions

The PDFs include selected local schema checks. Runtime reader behavior comes from the source review and requires confirmation against the applicable released firmware. Firmware-owner decisions and release differences are stated within the relevant group.

The documents propose specification and documentation changes. Reported firmware defects, asynchronous completion behavior, model-dependent capabilities and runtime-dependent limits require their corresponding implementation or device verification.
