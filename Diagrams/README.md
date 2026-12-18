# Project ODIN architecture

## Operation Heimdall process tree

[![GUNNER enters commands in the Python console, which routes requests to local AI, SQLite memory or the tool dispatcher. Tool requests pass through authorization and audit logging.](../images/OPERATION%20PROCESS%20TREE.png)](../images/OPERATION%20PROCESS%20TREE.png)

*This early design shows ODIN before console integration. The `/network` shortcut is now available, and `/netassess` can request a separate process inspection.*

## Current command flow

```mermaid
flowchart TD
  G[Operator] --> C[Python console]
  C --> M[SQLite memory]
  C --> O[Local AI engine]
  C --> D[Tool dispatcher]
  D --> S[Authorization gateway]
  D --> L[Audit log]
  S --> L
  S -->|Denied| X[Skip requested tool]
  S -->|Preapproved| H[Hardware collector]
  S -->|Approved| N[Network collector]
  S -->|Separately approved| P[AI process inspection]
  H --> T[System assessment]
  T --> A[AI briefing]
  N --> B[Listener baseline comparison]
  B --> R[Network report]
  P --> R
```

For `/netassess`, declining process inspection still allows an approved network report to finish. Matching a process name and executable path does not establish which socket the process owns.

[Read the Heimdall investigation](../03-HEIMDALL/README.md) · [Return to the development journal](../README.md)
