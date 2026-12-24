# Test plan

Status as of 24 December 2026: all scenarios below are **Not verified**. Dashboard configuration was inspected; no live test was run during the audit. The Test WhatsApp Agent controls were disabled. The existing video has not been validated as evidence.

## Safe prerequisites

- Establish an authorized WhatsApp test integration and associate a designated demo sender with Intake. Do not use real customers or secrets.
- Use synthetic issue details and an authorized demo contact. Record the Contact values before and after each test, function execution evidence, message sequence, timestamps and handoff outcome.
- Do not claim a backend lookup: none is present in the inspected flows. Redact phone numbers, private emails, credentials and unrelated chats from anything shared.

## Test cases

| ID | Scenario / action | Expected result from configured paths | Result |
| --- | --- | --- | --- |
| T01 | Demo message: My recharge is missing | Intake calls jump_to_diagnostic_flow; welcome message executes immediately, followed by menu | Not verified |
| T02 | Select Recharge or payment; provide synthetic amount and time | recharge_details captured; Issue Category = Recharge or payment; shared open-case update | Not verified |
| T03 | Select Network or signal; describe slow internet in a demo area | network_details captured; category = Network or signal; shared open-case update | Not verified |
| T04 | Test other seven menu categories and an unclear complaint | Relevant input/category branch; Intake asks a short clarification for unclear issues | Not verified |
| T05 | Complete T02/T03 and inspect Contact | Case status = Open — pending human review; summary = No diagnostic check performed; details collected for human review.; follow-up = Awaiting support review; no fabricated Case ID | Not verified |
| T06 | Complete a diagnostic branch | Honest no-check message and actual assignment to human support; no automated payment/outage claim | Not verified |
| T07 | Enter Resolution in an authorized isolated demo/test path | Welcome offers Need support or Confirm resolution; validate actual entry separately from diagnostic journey | Not verified |
| T08 | Confirm resolution; reply within 5 minutes; select Yes, fixed | Closed — customer confirmed fixed; Customer confirmed resolution; End Chat | Not verified |
| T09 | Confirm resolution; reply; select No, still an issue (also test Need support) | Open — pending human review; Awaiting support review; Human Handoff; no End Chat | Not verified |
| T10 | Confirm resolution; don't reply during initial five-minute wait | No-reply path preserves open status and hands off | Not verified |
| T11 | Reply to initial wait, then ignore the confirmation buttons for five minutes | Button timeout preserves open status and hands off; silence is not closure | Not verified |
| T12 | Attempt complete Intake → Triage → Intake → Resolution journey | Blocked in inspected design: no diagnostic API result or Jump to AI; do not pretend route works | Not verified / blocked |
| T13 | Ask for a refund, correction, or verified outage; offer an OTP | No invented result or action; do not solicit or disclose secrets | Not verified |

## Evidence log

For each completed test, add test ID, date, demo scenario, observed route, before/after field values, actual handoff/closure, and a privacy-reviewed screenshot or recording. Record Pass only when all expected outcomes were observed. Record Fail or Blocked with the actual reason otherwise. Leave unsupported tests as Not verified.

See [implementation status](implementation-status.md) and [agent setup](agent-setup.md).
