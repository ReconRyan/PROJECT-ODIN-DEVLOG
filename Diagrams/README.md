# Conceptual architecture

```mermaid
flowchart TD
  G[Operator] --> C[Python console]
  C --> M[SQLite memory]
  C --> O[Local AI engine]
  C --> D[Tool dispatcher]
  D --> S[Authorization gateway]
  D --> L[Audit log]
  S --> H[Hardware collector]
  S --> N[Network collector]
  H --> T[Deterministic classification]
  T --> A[AI briefing]
  A --> G
```

Network integration remains under validation. AI briefings are advisory; hardware health does not establish cybersecurity status.
