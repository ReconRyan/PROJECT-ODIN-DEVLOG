# Operation Heimdall

In progress.

Implemented live hardware telemetry with psutil, an allowlisted dispatcher, deterministic health thresholds, /health and /assess commands, and AI intelligence briefings. Tested normal, warning, critical and unknown classifications and audit failure handling.

Built and tested a read-only local network collector for interfaces, connections, TCP listeners and cumulative traffic. 

## December 17, 2026 | Network reporting

I added `/network` to the console and verified that it appears in `/help`. The report shows interface status, visible socket counts, TCP listener counts, cumulative traffic and error counters.

I tested both permission decisions through the dispatcher. When I declined, the audit log recorded the denial with no execution start. When I approved, the log recorded the request, approval, start and successful completion. I then approved a request from the console and confirmed the report displayed.

Socket visibility can be incomplete. A single snapshot cannot establish a traffic rate or rule out a security issue.

### Testing independent permissions

I added `/netassess` to compare visible TCP listeners with a baseline. Network collection and AI process inspection each require a separate decision through the same dispatcher.

| Test | Network collection | Process inspection | Audit events |
| --- | --- | --- | --- |
| Partial approval | Completed | Denied, no execution recorded | 6 |
| Full approval | Completed | Completed | 8 |

I checked all 14 events against the console output. Declining process inspection still produced a network report. Each approved tool recorded its request, approval, execution start and success.

### Investigating a changing listener

An extra loopback listener disappeared when the model unloaded. I loaded the model again and observed a new listener on a different port. A manual check linked that socket to a model runner whose parent was Ollama.

ODIN can compare the process owner, executable path and parent with expected values. Under its usual permissions it could not link the socket to a process. I kept the warning in place. Seeing a legitimate runner alongside an unexpected listener is insufficient to establish ownership.

### Correcting a misleading briefing

The model claimed listeners were absent even though the collector had observed them. Python now writes the network findings. The model can select one of two predefined caveats. If the response is invalid or unavailable, Python supplies a fallback. The displayed caveat alone does not reveal which path ran.

### Comparing saved assessments

I added a separate SQLite database on the Raspberry Pi for authorized network snapshots. `/history` shows the ten most recent assessments. `/changes` compares the latest two across six fields: listener baseline, visibility, socket count, TCP listener count and the incoming and outgoing error counters.

| Test | Result |
| --- | --- |
| Compare the first two snapshots | All six fields matched. |
| Load the local model and repeat the assessment | The baseline changed from NORMAL to WARNING. The visible socket count rose by 21 and the TCP listener count rose by one. |

A later socket summary showed fewer sockets. The saved counts cannot tell me which connections accounted for the increase or whether one listener replaced another. I plan to capture socket states in future assessments to help investigate short spikes.

### Managing alerts

[![Operation Heimdall, From Detection to Investigation. ODIN flagged a listener change from NORMAL to WARNING. I tested the baseline, logged process checks, added AI briefing safeguards and acknowledged the first alert.](../images/Project%20Odin%20Security%20Lab.png)](../images/Project%20Odin%20Security%20Lab.png)

I linked each alert to the network assessment that triggered it. A unique assessment ID prevents duplicate alerts when I check the same history again. Separate assessments can still flag the same condition.

I used `/alerts` to review a warning and `/ack` to mark it as acknowledged. When I cancelled `/resolve`, the alert stayed acknowledged. That mattered because the listener matched a pattern I had seen before, but I could not confirm which process owned that particular socket.

I used a temporary database to test resolution and repeat attempts without closing the original alert. The `/alertstats` command summarizes the stored alerts by status and severity.

## Lessons learned

The initial AI briefing invented thresholds and overstated security. Deterministic classification now separates hardware health from cybersecurity status. AI numerical fidelity still needs validation. Resolved a dispatcher syntax error caused by joined lines.
