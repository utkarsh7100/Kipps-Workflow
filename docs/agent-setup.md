# Agent setup

Inspected in Kipps.AI on 24 December 2026 (India time). Rechecked against the active Intake prompt, both function dialogs, both saved canvases and their displayed connections. This is a record of dashboard configuration, not proof of execution. The existing Intake prompt file exactly matches the active saved instructions. See [implementation status](implementation-status.md) for runtime evidence.

## Intake Agent

**Type** · Normal WhatsApp AI Agent. The [saved system prompt](../prompts/intake-agent.txt) asks Intake to use the customer's language, clarify an unclear issue one question at a time, and collect only missing details. It prohibits invented checks, fixes and requests for secrets.

| Jump to Flow function | When to use it | Target and landing node |
| --- | --- | --- |
| `jump_to_diagnostic_flow` | The telecom issue is clear. | Triage and Diagnostic Agent → Text Message (`node_2`), beginning “Thanks for contacting SignalSaathi.” This skips Conversation Start. |
| `jump_to_resolution_flow` | Confirmed findings have returned and need an explanation or customer confirmation. | Resolution Agent → Start (`start-1`). |

Both functions have **Execute the node immediately** enabled. Intake's automatic handover on inactivity and AI follow-up when a customer goes quiet were off. The prompt describes a prerequisite for Resolution that the current diagnostic flow cannot meet.

## Triage and Diagnostic Agent

**Type** · WhatsApp Flow Agent. Conversation Start connects to the welcome and safety message, then to “What do you need help with?” Each menu choice leads to one Text Input and then an Update Contact node that sets **Issue Category** to the menu label.

| Menu choice | Reply variable | Requested details |
| --- | --- | --- |
| Recharge or payment | `recharge_details` | Affected number, amount and payment time |
| Network or signal | `network_details` | Symptom and area |
| Data usage | `data_details` | Affected number and discrepancy |
| Billing or charges | `billing_details` | Unrecognised charge, amount and date if known |
| Plan or expiry | `plan_details` | Affected number and plan question |
| SIM, eSIM, or porting | `sim_porting_details` | Request type and description |
| Roaming | `roaming_details` | Affected number, location and symptom |
| Unwanted service | `unwanted_service_details` | Service and charge or message details |
| Something else | `other_issue_details` | Short description |

Verified canvas edges: start-1 → node_2 (welcome) → node_3 (menu). Recharge flows through node_4 → node_15; network through node_5 → node_16. Each of the nine detail-input branches reaches its corresponding category update, and all nine converge on shared Update Contact node_14 → Human Handoff node_13. It sets **Case status** to `Open — pending human review`, **Diagnostic summary** to `No diagnostic check performed; details collected for human review.` and **Follow-up status** to `Awaiting support review`. Human Handoff targets the workspace owner and tells the customer that no check ran. There is no API, Jump to AI, Resolution jump or separate timeout branch on this canvas.

## Resolution Agent

**Type** · WhatsApp Flow Agent. Conversation Start leads to two reply buttons.

- **Need support** explains that completed checks are unavailable, requests an issue description or reference, then captures `resolution_context` with a reminder to omit secrets. The open-case update leads to Human Handoff.
- **Confirm resolution** asks the customer to reply and states that no result was retrieved or action performed. Delay / Nudge waits five minutes. Any reply during this interval opens a second question, “Is your issue fixed now?” Silence leads to the open-case update.
- **Yes, fixed** sets **Case status** to `Closed — customer confirmed fixed` and **Follow-up status** to `Customer confirmed resolution`, then ends the chat.
- **No, still an issue** or the reply buttons' own **five-minute timeout** leads to the same open-case update as **Need support**.

Verified canvas edges: start-1 → node_5. Need support → node_2 → node_3 → node_11 → node_4. Confirm resolution → node_6 → node_8; user replied → node_7; no reply → node_11. Yes → node_10 → node_9 (End Chat); No and button timeout → node_11.

The open-case update sets **Case status** to `Open — pending human review` and **Follow-up status** to `Awaiting support review`, then routes to the workspace owner. The delay itself sends no reminder. No Resolution node writes a diagnosis, category or Case ID.

[Architecture](architecture.md) · [Test plan](test-plan.md)
