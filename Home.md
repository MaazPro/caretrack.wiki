# CareTrack technical wiki

CareTrack is a MERN warranty claim application with customer and admin views. Customers submit a product issue and purchase receipt, then follow status changes. Admins review claims, inspect optional Gemini triage, write customer-visible notes, and manage a demonstration reimbursement pickup workflow. Gemini output is advisory; an admin makes the claim decisions.

This Wiki documents the implementation at the [`caretrack` source repository](https://github.com/MaazPro/caretrack/tree/main), including its routes, data model, UI, tests, and deployment settings. Start with [System Architecture](https://github.com/MaazPro/caretrack/wiki/System-Architecture) for the request and data flow, [Local Development](https://github.com/MaazPro/caretrack/wiki/Local-Development) to run it, or the [Source File Index](https://github.com/MaazPro/caretrack/wiki/Source-File-Index) to locate a specific file.

## Guides

| Area | Pages |
| --- | --- |
| Design | [System Architecture](https://github.com/MaazPro/caretrack/wiki/System-Architecture) · [Technology Stack](https://github.com/MaazPro/caretrack/wiki/Technology-Stack) · [Frontend Architecture](https://github.com/MaazPro/caretrack/wiki/Frontend-Architecture) · [Backend Architecture](https://github.com/MaazPro/caretrack/wiki/Backend-Architecture) |
| Behavior | [Authentication and Authorization](https://github.com/MaazPro/caretrack/wiki/Authentication-and-Authorization) · [Claim Lifecycle](https://github.com/MaazPro/caretrack/wiki/Claim-Lifecycle) · [Receipt Handling](https://github.com/MaazPro/caretrack/wiki/Receipt-Handling) · [Gemini Integration](https://github.com/MaazPro/caretrack/wiki/Gemini-Integration) · [Reimbursement Workflow](https://github.com/MaazPro/caretrack/wiki/Reimbursement-Workflow) |
| Contracts | [API Reference](https://github.com/MaazPro/caretrack/wiki/API-Reference) · [Database Models](https://github.com/MaazPro/caretrack/wiki/Database-Models) · [Validation](https://github.com/MaazPro/caretrack/wiki/Validation) · [Error Handling](https://github.com/MaazPro/caretrack/wiki/Error-Handling) |
| Operations | [Local Development](https://github.com/MaazPro/caretrack/wiki/Local-Development) · [MongoDB Atlas](https://github.com/MaazPro/caretrack/wiki/MongoDB-Atlas) · [Deploy to Render](https://github.com/MaazPro/caretrack/wiki/Deploy-to-Render) · [Deploy to Vercel](https://github.com/MaazPro/caretrack/wiki/Deploy-to-Vercel) · [Troubleshooting](https://github.com/MaazPro/caretrack/wiki/Troubleshooting) |
| Code review | [Frontend File Reference](https://github.com/MaazPro/caretrack/wiki/Frontend-File-Reference) · [Backend File Reference](https://github.com/MaazPro/caretrack/wiki/Backend-File-Reference) · [Tests and Configuration Reference](https://github.com/MaazPro/caretrack/wiki/Tests-and-Configuration-Reference) · [Coverage Report](https://github.com/MaazPro/caretrack/wiki/Coverage-Report) |

For statement-level, commit-pinned explanations, start at the [Code Walkthroughs](https://github.com/MaazPro/caretrack/wiki/Code-Walkthroughs-Home): [frontend](https://github.com/MaazPro/caretrack/wiki/Frontend-Code-Walkthroughs-Index), [backend](https://github.com/MaazPro/caretrack/wiki/Backend-Code-Walkthroughs-Index), and [tests and configuration](https://github.com/MaazPro/caretrack/wiki/Tests-and-Configuration-Walkthroughs-Index).

The collection address and payment handover in the reimbursement flow are demonstrations. The application does not email vouchers or transfer funds.
