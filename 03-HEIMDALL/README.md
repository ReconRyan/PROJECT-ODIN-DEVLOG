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

A later socket summary showed fewer sockets. The saved counts cannot tell me which connections accounted for the increase or whether one listener replaced another. That gap led me to start saving socket states on December 29.

### Managing alerts

[![Operation Heimdall, From Detection to Investigation. ODIN flagged a listener change from NORMAL to WARNING. I tested the baseline, logged process checks, added AI briefing safeguards and acknowledged the first alert.](../images/Project%20Odin%20Security%20Lab.png)](../images/Project%20Odin%20Security%20Lab.png)

I linked each alert to the network assessment that triggered it. A unique assessment ID prevents duplicate alerts when I check the same history again. Separate assessments can still flag the same condition.

I used `/alerts` to review a warning and `/ack` to mark it as acknowledged. When I cancelled `/resolve`, the alert stayed acknowledged. That mattered because the listener matched a pattern I had seen before, but I could not confirm which process owned that particular socket.

I used a temporary database to test resolution and repeat attempts without closing the original alert. The `/alertstats` command summarizes the stored alerts by status and severity.

## Lessons learned

### December 29, 2026 | What broke and what I changed

The hardest question I ran into was also the simplest. **When ODIN went from 9 visible sockets to 30, what actually changed?** I had saved the total, so I could prove there was a spike. By the time I checked again, it had passed. I couldn't go back and see how many connections were active or closing.

I changed what ODIN saves on the Raspberry Pi. Each new assessment now includes counts by TCP state, with UDP sockets counted separately. I backed up the SQLite database and added a column for those counts. Older records stay readable. A blank field means I didn't collect that information. Recording a zero would have told a different story.

### A working report hid a failed database write

I saw ODIN print a complete briefing and almost missed the storage error above it. When I queried SQLite directly, the newest row still had an earlier timestamp. The report on screen was current, but the history was stale.

I found a trailing comma after the last column in the SQL statement. Python had accepted the statement as a string. SQLite caught the error when it tried to run it. After removing the comma, I queried the database again and confirmed the new row contained the socket counts.

I now check the timestamp and values in the saved record before I call a storage change successful.

### Troubleshooting across the system

| What I ran into | What I changed | What I learned |
| --- | --- | --- |
| My Mac couldn't resolve the Pi's hostname. | I connected the Pi over Ethernet, found its address in the router and configured an SSH shortcut using the saved host identity. | I can test name resolution separately from SSH authentication. The original WiFi issue remains unexplained. |
| The authorization rules listed a tool, but ODIN still rejected it as unregistered. | I registered the tool in the dispatcher and tested both approval and denial. | I need to verify that a tool exists, that the operator can decline it and that the audit log reflects the decision. |
| Python compiled successfully, but two commands failed when I ran them. | I traced one failure to a missing interface assignment and the other to a missing JSON import. | I now run the command that exercises each change after checking syntax. |
| The AI reported that listeners were missing while the collector showed them present. | I moved the factual network summary into Python and limited the model to choosing a predefined caveat. | I can check a claim against the measurements before showing it to the operator. I still need to validate numerical accuracy in hardware briefings. |

### What I verified

I ran `/changes` against assessments 6 and 7. Both had one established TCP connection, four TCP listeners and six UDP sockets. The comparison correctly showed no change. Both assessments still carried a warning. **An unchanged warning can still need investigation.**

My next test is to compare snapshots where the total stays the same but the mix of socket states changes. The new counts can help explain future spikes, although they can't reconstruct the original spike or identify the owner of a socket.

## Unattended hardware monitoring

**December 29, 2026**

I wanted to know whether ODIN would keep checking the Raspberry Pi after I closed my laptop or restarted the Pi. The most confusing result was seeing `inactive (dead)` beside a service that had just finished successfully.

### How I verified the timer

I configured a systemd timer to start a short health check every five minutes. The service runs once and exits. The timer waits for the next run. I learned to check both units and use the journal to confirm what actually ran.

I matched the first timer trigger to a saved SQLite assessment, then checked the journal after disconnecting SSH. Finally, I rebooted the Pi and left the service alone. The journal for that boot showed two successful runs **5 minutes and 10 seconds apart**. I saved both unit files in version control so I can rebuild the setup.

### What I let the scheduler do

I gave the scheduler its own audit label and allowed only hardware health checks. I tested the boundaries too. ODIN denied automated network and process checks and rejected an unregistered tool. The scheduled check uses the same thresholds as the interactive assessment without loading the AI model.

### One overheating incident, three observations

I used a temporary database to simulate two temperature warnings followed by a critical reading. Then I replayed the critical reading with the same timestamp. ODIN kept one open critical alert with three occurrences. That taught me to test two different cases separately. A new observation should count, while a retry of the same observation should leave the count alone.

### What happens if cleanup fails?

I tested a proposed 90 day retention policy with five simulated records. Cleanup removed two expired records and kept three. I reset the test and deliberately made audit logging fail just before the database commit. SQLite rolled back the deletion and all five records remained.

The timing of that failure matters. Once a commit succeeds, a later logging failure cannot undo it. I want to test that case separately before scheduling cleanup.

**Current scope.** Hardware checks, history and health alerts run automatically on the Pi. Network assessments still require operator approval. Retention cleanup remains unscheduled.

## First overnight review

On December 30, 2026, I queried the previous 24 hours of hardware history. **All 231 saved assessments were classified as normal.** The health alert table was empty.

| Measurement | Observed value |
| --- | ---: |
| CPU temperature range | 39.43 to 45.28 °C |
| Average CPU temperature | 42.78 °C |
| Peak CPU usage | 25.7% |
| Peak memory usage | 5.0% |
| Peak storage usage | 13.0% |

The most useful question was what those 231 rows could tell me. The window included setup checks from before the reboot, so counting rows alone couldn't tell me whether the timer missed a run. To check continuity, I need to compare consecutive timestamps since boot and check how recently the last reading arrived.
