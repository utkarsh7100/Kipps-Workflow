# Kipps-Workflow
# SignalSaathi

A WhatsApp telecom customer-support prototype built with Kipps.AI for the Customer Support hackathon track.

**Demo video**

Add the YouTube demo link here before submitting. The walkthrough should be no longer than five minutes.

**The problem**

Telecom customers need help with failed recharges, missing plan benefits, poor connectivity, unexpected charges, and account requests. Repeated questions and incomplete handoffs make support frustrating. SignalSaathi organises issue collection, case records, and escalation so a support person can continue with the information already gathered.

**How we used Kipps.AI**

We configured three WhatsApp agents in the Kipps.AI dashboard.

| Agent | Type | Responsibility |
| --- | --- | --- |
| Intake Agent | WhatsApp AI Agent | Understands the complaint and invokes the configured flow-routing functions. Its prompt supports English, Hindi, and Hinglish. |
| Triage and Diagnostic Agent | WhatsApp Flow Agent | Collects details by issue category, updates Contact fields, and hands the case to a person when automated checks are unavailable. |
| Resolution Agent | WhatsApp Flow Agent | Provides confirmation choices, updates the case status, and includes a waiting branch and human handoff. |

The Intake Agent has two Jump to Flow functions named `jump_to_diagnostic_flow` and `jump_to_resolution_flow`. Each function must be configured with its intended target flow and landing node. Function creation alone does not prove that the entire conversation works across all three agents.

**Contacts and case information**

Five Text custom fields were created in Kipps Contacts.

- Issue Category
- Case ID
- Case status
- Diagnostic summary
- Follow-up status

The diagnostic flow contains Update Contact nodes for the category and review status. The resolution flow contains updates for customer-confirmed closure or pending human review. Case ID generation has not been verified.

**Current workflow**

The diagnostic flow contains a welcome message, a category menu, relevant text inputs, Contact updates, and a Human Handoff node. Categories include recharge, network, data usage, billing, plans, SIM/eSIM/porting, roaming, unwanted services, and other telecom issues.

The resolution flow contains support and confirmation choices, a five-minute waiting step, Contact updates, End Chat, and Human Handoff. The intended closure rule is that a customer must confirm the issue is fixed before the conversation is marked resolved.

**Backend and implementation status**

This prototype was configured through the Kipps.AI dashboard. No custom telecom backend or API-based recharge, outage, ticket-creation, or account-correction endpoint was verified in the inspected flows. The diagnostic fallback explicitly tells the customer that an automated check could not be performed and transfers the case for human review.

Live WhatsApp testing was blocked when inspected because the test control requested WhatsApp integration configuration. Complete message delivery, timed follow-up behavior, and the full three-agent journey remain to be verified. A diagnostic return to the Intake AI is needed before that AI can invoke the Resolution flow.

**Setup outline**

1. Create one WhatsApp AI Agent and two WhatsApp Flow Agents in Kipps.AI.
2. Add the five Text custom fields listed above in Contacts.
3. Configure the Intake instructions and both Jump to Flow functions.
4. Build the category, input, Contact update, and handoff nodes in the diagnostic flow.
5. Build confirmation, Contact update, waiting, closure, and handoff paths in the resolution flow.
6. Complete the WhatsApp integration and associate the entry conversation with Intake.
7. Verify routing and Contact updates using a demo conversation before claiming a working end-to-end result.

**Test checklist**

- Send a recharge complaint and verify that the diagnostic flow starts.
- Select the recharge category, enter demo details, and inspect the Contact updates.
- Verify that missing diagnostic data produces an honest explanation and human handoff.
- Test a network complaint and an unclear complaint.
- In the Resolution flow, test both customer-confirmed closure and unresolved escalation.
- Wait for the configured timeout and verify its actual outcome. Silence must not be recorded as customer-confirmed resolution.
- Verify that the agent does not invent a payment result, outage, ticket number, or completed correction.

**Submission evidence**

Add screenshots of the three-agent list, Intake functions, diagnostic canvas, resolution canvas, and Contact custom fields. Include an actual test conversation and its resulting Contact updates when available. Use demo records or redact personal details in screenshots.

The recording should show the configured UI and explain the backend limitation accurately. Update this README with any newly completed integrations and observed test results before submission. <img width="1335" height="646" alt="image" src="https://github.com/user-attachments/assets/e9c16ce8-7215-4eb2-9aa3-95b7c437b626" />
https://youtu.be/9vA2N3fvY8I?si=Bs9dt9p-fb7f8dI6
