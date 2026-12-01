# FXR MQTT API schema review

Reviews of the supplied FXR MQTT OpenAPI specification against the service-check report dated 24 November 2026.

Each PDF includes current and proposed schema rules, examples, local line references and acceptance checks. Schema checks were performed locally. Firmware-dependent behavior is identified for confirmation against the applicable released build.

| Group | Topic | Findings | PDF |
|---|---|---|---|
| 1 | Request fields, IDs and error codes | ASC-9, ASC-13, ASC-14, ASC-15, ASC-50 | [Read Group 1](pdfs/Group-1-MQTT-schema-ticket.pdf) |
| 2 | User application commands | ASC-12, ASC-39, ASC-40, ASC-41, ASC-42 | [Read Group 2](pdfs/Group-2-user-application-schema-ticket.pdf) |
| 3 | Reader modes, tag memory and tag events | ASC-6, ASC-7, ASC-8, ASC-16, ASC-24, ASC-29, ASC-33, ASC-34, ASC-57 | [Read Group 3](pdfs/Group-3-reader-mode-and-tag-event-schema-ticket.pdf) |
| 4 | Network settings and hostname | ASC-1, ASC-17, ASC-18, ASC-27, ASC-28, ASC-30 | [Read Group 4](pdfs/Group-4-network-and-hostname-schema-ticket.pdf) |

The reviews flag differences between the service-check report and the supplied specification, including findings already addressed in that copy.
