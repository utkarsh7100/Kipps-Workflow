# SignalSaathi architecture

SignalSaathi handles telecom complaints on WhatsApp. Intake can transfer a conversation to either of two Kipps flows. In the inspected configuration, triage ends with a person reviewing the case.

```mermaid
flowchart TD
    I["Intake Agent · WhatsApp AI"] -->|jump_to_diagnostic_flow| D["Triage and Diagnostic · WhatsApp Flow"]
    I -->|jump_to_resolution_flow; requires confirmed findings| R["Resolution · WhatsApp Flow"]
    D -->|Category and review state| C[("Kipps Contacts")]
    D -->|After updates| H["Human handoff"]
    R -->|Case and follow-up state| C
    R -->|Support, unresolved or timeout| H
    R -->|Customer confirms fixed| E["End chat"]
    D -.->|Planned: diagnostic lookup| B["Verified telecom result source"]
    B -.->|Planned: return verified findings| I
```

Solid arrows show dashboard-verified routes and writes; dashed arrows show planned connections, not configured routes. They do not establish that a conversation ran or that a Contact changed. See the [flow settings](agent-setup.md) and [implementation evidence](implementation-status.md).

## What a jump does

A **Jump to Flow** function transfers control from the AI agent to the selected flow at a specific node. Both functions have **Execute the node immediately** enabled.

- `jump_to_diagnostic_flow` starts at the welcome Text Message (node_2) after Intake identifies a telecom issue. The flow asks the customer to select a category, collects details, updates the Contact and hands the case to the workspace owner.
- `jump_to_resolution_flow` targets Conversation Start (start-1). The [Intake prompt](../prompts/intake-agent.txt) permits this only after confirmed findings come back and the customer needs an explanation or confirmation.

## Where automation stops

The diagnostic canvas has no lookup or Jump to AI node. There is no configured return to Intake or direct transfer to Resolution. The second function exists, but this diagnostic path cannot supply its prerequisite. A verified result source and a return route remain **planned** and are shown as dashed arrows in the diagram.

Kipps Contacts holds support fields on a contact. A flow variable holds a reply during the flow. Neither a captured reply nor a Contact status establishes that a ticket exists or a telecom account changed.
