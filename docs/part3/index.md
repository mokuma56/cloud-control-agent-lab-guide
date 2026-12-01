# Part 3: WAN Watch, a second agent for the branch link

**Incident 3: the branch is slow.** Your security agent's night is over. Now the proctor switches the room
to **WAN Watch**. Every seat starts sending bulk traffic from its own source IP over the SD-WAN link
between the data center (SITE-106) and Branch-1. Each seat has a **budget of 1 Mbps** on that link, and
each seat sends about 1.3 Mbps. A few minutes later a branch manager calls the service desk: *Webex calls at
the branch keep freezing, uploads crawl*.

You build a **second agent** with the same pattern as Part 2: watch scope first, evidence from Cisco
telemetry (this time **Cisco Secure Network Analytics** flow data from the SD-WAN edges), one safe action on
your own seat, and proof before it clears the alert. The action is **QoS**: your agent moves your seat's
traffic into the SD-WAN **Bulk** class, which the edge polices, and then proves from a later window that you
are back under budget.

| Module | Min | You finish with |
| --- | --- | --- |
| [3.1 Connect WAN Tools](3-1-connect-wan-tools.md) | 10 | WAN Tools configured with your seat token; your first WAN usage reading in Canvas |
| [3.2 Shape and test the WAN agent](3-2-shape-test.md) | 20 | A second agent: description, three tests passed, Schedule unlocked |
| [3.3 Schedule it and watch](3-3-schedule-watch.md) | 15 | Your tile goes amber, red, *QoS applied* (striped), then green; the branch ticket resolved |

```mermaid
sequenceDiagram
  autonumber
  participant A as Your WAN agent
  participant W as WAN Tools
  participant S as Secure Network Analytics
  participant E as SD-WAN edge (SITE-106)
  participant D as PseudoCo Service Desk
  A->>W: get_my_watch_scope
  W-->>A: my seat, my source IP, budget 1.0 Mbps
  A->>W: get_my_wan_usage
  W->>S: flows from my source IP only (settled 5-minute window)
  S-->>A: 1.3 Mbps, over budget
  A->>W: signal_issue
  Note over W: your tile turns red on the room wall
  A->>W: apply_my_qos (my seat only)
  W->>E: my traffic marked Bulk (DSCP CS1), policed at the edge
  Note over W: your tile shows QoS applied, verifying
  A->>D: work notes on the branch ticket, in progress
  A->>W: next run: get_my_wan_usage (window_after_qos true)
  S-->>A: well under budget
  A->>W: clear_issue
  A->>D: resolve the ticket with the proving window
```

!!! info "Why a second use case"
    Part 2's agent found an attack in firewall events. This one finds a capacity problem in flow data, on a
    different network, with a different action. The **method** is the same: scope, evidence with its source,
    one bounded action on your own seat, proof, then clear. That is what lets one pattern cover many
    night-shift jobs.
