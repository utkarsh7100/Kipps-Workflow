# SignalSaathi — AI-powered telecom support on WhatsApp

**Kipps.AI Hackathon · Customer Support track**

SignalSaathi is a WhatsApp customer-support prototype that classifies telecom issues, collects structured details, records case state in Kipps Contacts and routes unresolved issues to human support. It is designed to avoid fabricated diagnoses, false promises and premature case closure.

## The problem

Telecom customers frequently need help with failed recharges, missing plan benefits, poor connectivity, unexpected charges and account requests. Repeated questions and incomplete handoffs make support slow and frustrating. SignalSaathi aims to collect the right information once and provide support staff with clearer case context.

## How we used Kipps.AI

| Agent | Type | Configured responsibility |
| --- | --- | --- |
| Intake Agent | WhatsApp AI Agent | Understands the complaint, clarifies missing information and routes eligible requests. The saved prompt supports English, Hindi and Hinglish. |
| Triage and Diagnostic Agent | WhatsApp Flow Agent | Presents a nine-category menu, captures relevant information, configures Contact updates and hands cases to a person when automated checks are unavailable. |
| Resolution Agent | WhatsApp Flow Agent | Provides support and confirmation choices, Contact status updates, five-minute wait/timeout paths, End Chat and human handoff. |

### Verified routing configuration (24 December 2026)

| Intake Jump to Flow function | Target | Landing node | Immediate execution |
| --- | --- | --- | --- |
| `jump_to_diagnostic_flow` | Triage and Diagnostic Agent | Welcome Text Message (`node_2`) | Enabled |
| `jump_to_resolution_flow` | Resolution Agent | Conversation Start (`start-1`) | Enabled |

The functions and destinations are saved in the dashboard. This does not establish that a real conversation has invoked them successfully. The Intake prompt requires confirmed diagnostic findings before invoking Resolution; the current triage flow ends with human handoff and has no return to Intake. The complete three-agent journey is therefore not established.

### Configured workflow

1. Intake identifies the complaint and is instructed to invoke the diagnostic flow.
2. The diagnostic welcome message warns against sharing OTPs, PINs or passwords; the customer selects a category: recharge/payment, network/signal, data, billing, plan/expiry, SIM/eSIM/porting, roaming, unwanted services or other.
3. Each category leads to a specific Text Input and Issue Category update. All branches converge on an open-case update and Human Handoff. The fallback explicitly states that no diagnostic check was performed.
4. Resolution is configured separately: Need support goes to an open-case update and handoff. Confirm resolution waits five minutes for a reply; a reply opens Yes/No confirmation buttons with their own five-minute timeout.
5. Yes, fixed is the only configured closure path. No, still an issue, no reply or confirmation timeout keeps the case open and hands off to support.

See the [Mermaid architecture diagram](docs/architecture.md) and [exact agent setup and flow connections](docs/agent-setup.md).

## Kipps Contacts

All five custom fields exist as Text fields.

| Field | Configured use |
| --- | --- |
| Issue Category | Selected diagnostic category |
| Case ID | Reserved for a reference; no generation or writer observed |
| Case status | Open — pending human review, or Closed — customer confirmed fixed |
| Diagnostic summary | No diagnostic check performed; details collected for human review. |
| Follow-up status | Awaiting support review, or Customer confirmed resolution |

These are Contact fields, not a separate ticketing system. Flow nodes are configured to write four of them; actual Contact changes and Case ID generation are not verified.

## Implementation and evidence

| Status | What it means |
| --- | --- |
| **Configured in dashboard** | Three saved agents, both Jump to Flow functions and their targets/settings, nine connected diagnostic branches, Contact schema and update nodes, Human Handoff, resolution confirmation, timers and closure paths were inspected. |
| **Test verified** | Partial video evidence: a recharge complaint reaches the diagnostic welcome/menu, Recharge or payment selection, details prompt, demo reply and honest human-review fallback message. Function log, Contact writes and actual assignment are not verified. No complete test case is confirmed. |
| **Planned / blocked** | Telecom API integration, verified diagnostic results, diagnostic return to Intake, Case ID generation and end-to-end verification. |

Neither inspected flow contains an API / Webhook or Jump to AI node. No backend recharge/payment, outage, account, plan or billing check, ticket creation, refund, or correction was demonstrated. The Test WhatsApp Agent controls were disabled during inspection; current integration readiness and successful message delivery remain unverified. This repository documents a dashboard-built prototype, not a locally runnable custom backend.

Full evidence matrix: [implementation status](docs/implementation-status.md). Runtime scenarios: [test plan](docs/test-plan.md).

## Setup

1. In Kipps.AI, create Intake as an AI WhatsApp Agent and Triage and Diagnostic plus Resolution as Flow WhatsApp Agents.
2. In Contacts → Custom Fields, add the five Text fields listed above.
3. Apply the [saved Intake prompt](prompts/intake-agent.txt), then configure both Jump to Flow functions with the targets and immediate execution shown above.
4. Build and connect the category input, Contact updates and human handoff using the [agent setup guide](docs/agent-setup.md). Implement Resolution's support, confirmation, wait, timeout, open and closed paths.
5. Configure an authorized WhatsApp integration and associate the entry conversation with Intake. Use only synthetic demo data; never include credentials in the repository.
6. Execute the [test plan](docs/test-plan.md) using a designated test contact; capture privacy-reviewed evidence. For full automation, first implement a verified result source and return path; do not invent API endpoints.

## Demo and screenshots

- **Final YouTube demo (privacy-reviewed):** TODO — add a redacted replacement link before submission. The existing 4:06 walkthrough shows a visible phone number and private email, so its link is withheld from the current README. Its partial recharge-path evidence is documented without personal details in the [test plan](docs/test-plan.md).
- Aim for a 4–5 minute walkthrough of saved configuration, actual demo results if available, and current limitations.
- **Screenshots:** pending privacy-safe replacements for the three-agent list, Intake function settings, diagnostic canvas, Resolution canvas, Contacts custom fields and actual test evidence. The previous agent-list image contained a readable private email and is not embedded here.

Do not publish the original recording containing visible phone numbers. Redact customer numbers, private emails, secrets and unrelated conversations from all submitted evidence.

## Repository guide

- [Architecture](docs/architecture.md)
- [Agent configuration](docs/agent-setup.md)
- [Implementation status](docs/implementation-status.md)
- [Test plan](docs/test-plan.md)
- [Actual saved Intake prompt](prompts/intake-agent.txt)
