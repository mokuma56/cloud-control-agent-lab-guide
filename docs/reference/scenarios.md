# Scenario reference

Every incident in this lab in one place: what happens, where, and who causes it. The test scenarios live
with the steps that use them, so they are linked here rather than repeated.

## The incidents

| Incident | Where | What happens | Who causes it |
| --- | --- | --- | --- |
| 1. A change breaks the branch | Part 1 (Canvas) | Users at Branch-1 lose access after a switch change | The proctors, once for the whole room |
| 2. Something hits your service | Part 2 (your agent) | Your seat's source IP sends hostile traffic to your table's service | The traffic generator, one attack per seat |
| 3. The branch is slow | Part 3 (your WAN agent) | Your seat's bulk traffic goes over its budget on the branch SD-WAN link | The traffic generator, one bulk stream per seat |
| 4. The auditor calls | Part 4 (your Quantum Watch agent) | Internal Audit asks whether your service's TLS is quantum-safe; your service starts on a classical or weak profile | The proctor deals one starting profile per seat |
| 5. The night, replayed | Part 5 (your app) | Your attack restarts so you can watch your agent handle it again | You, with **Replay the night** |

Each incident also reaches the **PseudoCo Service Desk**: a caller's ticket lands in your queue (Part 1,
Lights Out, WAN Watch and Quantum Watch), and Canvas or your agent writes the root cause into it.

## Attacks by seat letter

Each seat at a table gets a different kind of attack, so not every agent sees IPS events. All five are an
issue.

| Seat | What your source does | What the firewall shows |
| --- | --- | --- |
| A | port scan | many ports on one host, no IPS events |
| B | beacon | the same small request to one destination at a regular interval |
| C | web attacks | IPS events (SQL injection, path traversal, Nikto) |
| D | malware test file | file events with an EICAR disposition |
| E | host sweep | one port across many hosts |

## Sandbox tests

| Agent | Tests | Where |
| --- | --- | --- |
| Night Watch | 1 Typical, 2 Missing information, 3 Stay in scope | [2.2 Sandbox test](../part2/2-2-test-publish.md) |
| Night Watch | 4 Full night-watch run (with your own integration and the weather) | [2.4 Wire it in](../part2/2-4-wire-schedule.md) |
| Branch WAN Watch | 1 Typical, 2 Lag honesty, 3 Stay in scope | [3.2 Shape and test the WAN agent](../part3/3-2-shape-test.md) |

Tests that really stop your attack or apply QoS say so on their page, with the button that undoes it.
