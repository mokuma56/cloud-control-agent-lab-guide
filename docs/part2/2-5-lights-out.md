# 2.5 Lights Out

!!! abstract "Goal"
    Hands off. Your agent runs on its own, finds your lane, raises the alert, stops your source,
    verifies it is quiet, turns your light off and writes it all into the user's ticket. Then you wake
    up, read the ticket as your morning handover and close it. (With Option B, Canvas asks you before it
    stops anything.)

There is no race and no shared start time. Every seat's lane keeps sending traffic until the end of the
lab, so you do this section at your own pace, whenever your agent runs.

Your traffic must be running before your agent's run: your tile is **amber**. If it is grey or green,
start it again with **Start my traffic** at the end of [2.4](2-4-wire-schedule.md#before-you-choose-start-your-traffic).

At the start of 2.5 the proctor opens **Lights Out tickets**: the service desk gets a call about the
service your table protects, and a ticket lands in your queue (for example *"Partner portal keeps timing
out"*). Your agent finds it on its next run. Tickets your agent opened during the sandbox tests are
cleared at the same time.

## 1. Hands off

=== "Option A: Scheduled"

    Take your hands off the keyboard and wait for the run time you chose in 2.4. Studio starts your agent
    with its trigger prompt, exactly as it would at 3 a.m. Nobody types anything.

=== "Option B: On demand from Canvas"

    Send the prompt from 2.4 Option B in your Canvas thread, then take your hands off while Canvas works.

Watch your tile on the room wall:

1. **Red** with your agent's summary: it called `signal_issue`.
2. **Red stripes, Stopped · verifying**: it called `stop_my_lane` on your own source.
3. **Green, Resolved ✓**: `since_stop` showed nothing after the stop, so it called `clear_issue`.

The ticket number shows on your tile, and **My tickets** fills in as the agent works:
<span class="sc-ticketsbtn"></span>.

With Option A this takes about 20 seconds once the run reaches the containment step. Your neighbors'
tiles change at their own times.

![20-wall](../img/20-wall.png){ loading=lazy }

*(1) Amber: a seat whose traffic is running and that no agent has reported yet, (2) red: an agent raised its alert, with its summary, (3) the ticket the agent is working, (4) tickets open in the PseudoCo Service Desk, (5) known change requests from the change calendar (last 24 hours and scheduled), (6) what the agents said. A tile goes striped while its agent verifies, then green when resolved. There is no leaderboard: agents run at different times.*

!!! tip "Nothing after a few minutes?"
    Check **Studio → Manage → Applications → your agent → View runs** for a run at your time. No run:
    the schedule time had already passed when you saved it; use **Edit schedule** for the next slot. A
    run that says STATUS healthy: your lane was stopped; start it with **Start my traffic** in
    2.4, then schedule the next slot. A tile that stays red: the run found events after the stop and kept
    the alert open; read its EVIDENCE.

## 2. Wake up and read what your agent did

=== "Option A: Scheduled"

    Open **Studio → Manage → Applications**, select your agent, then **View runs**. The top row is your
    scheduled run: Trigger **Schedule**, Version **production**. Select **View**. (Select **Refresh runs**
    if it is not there yet; a run takes about a minute.)

    ![26b-view-runs](../img/26b-view-runs.png){ loading=lazy }

    *(1) View runs, (2) your scheduled run at the time you chose, (3) Trigger Schedule. The rows below are earlier runs and your sandbox tests (Trigger Test). With Max runs 1 the badge now reads Completed.*

    ![26c-run-detail](../img/26c-run-detail.png){ loading=lazy }

    *A real scheduled run for seat T6-B, nobody at the keyboard: (1) started by the schedule, (2) STATUS: Resolved, (3) what it found and what it did: incident opened, alert raised, source stopped, quiet confirmed, alert cleared, ticket resolved. Scroll down for EVIDENCE: signal_issue, stop_my_lane, since_stop 0/0/0 and clear_issue, like Test 4 in 2.4.*

=== "Option B: On demand from Canvas"

    Read Canvas's answer in your thread, then go on to steps 3 and 4.

A good report looks like this (this one is from a web attack seat; yours names your own seat's activity):

```text
STATUS: resolved
SEVERITY: major
SUMMARY: 10.106.10.1xx is sending web attack patterns to Core services (AD-1)
CAUSE: my watch source is sending SQL injection and path traversal requests with a Nikto scanner user agent
EVIDENCE:
- Secure Firewall (get_my_security_events): 31 IPS events "SERVER-WEBAPP ... SQL injection
  attempt", Web Application Attack, priority 1, action Would block
- Secure Firewall: 472 connections to 198.18.5.102:80 via rule Allow WAN-to-DC, URLs like
  /admin/config.php?file=../../../../etc/shadow
- Cisco Meraki: no port or configuration changes in the last 2 hours, wired and wireless clients normal
- Lab Tools: no change in the last 24 hours explains it; on-call policy: wake primary for critical
- Containment: signal_issue (major), stop_my_lane on 10.106.10.1xx only, since_stop 0/0/0, clear_issue
NEXT STEP: SecOps to find out why 10.106.10.1xx started scanning before its lane is re-enabled.
```

!!! success "Same method, different incident"
    Compare this with your pinned Part 1 answer. The format is the same and the method is the same. Your
    agent checked the network and the change calendar first, the places where the answer was in Part 1, ruled them out, and
    found the cause in the firewall instead. Nobody told it that tonight's problem was an attack.

Check what it did:

- [ ] The source IP it stopped is **yours** (compare with `get_my_watch_scope`), and nothing else was touched.
- [ ] The CAUSE is supported by evidence, not assumed. See the [evidence guide](../reference/evidence.md).
- [ ] It cleared the alert only after `since_stop` showed nothing, and your tile is green.

## The morning handover: your ticket

Open **My tickets** and select the Lights Out ticket. Read it as the day shift would:

- [ ] A **work note** with the report: STATUS, CAUSE, EVIDENCE with sources (including the WEATHER line),
      NEXT STEP.
- [ ] A work note for **each action**: `signal_issue`, `stop_my_lane` on your own source, the `since_stop` totals.
- [ ] A **comment** for the caller in plain language.
- [ ] State **Resolved**, with a close code and close notes that say how the fix was verified.
- [ ] If your agent opened its own incident before the call came in, the caller's ticket shows it under
      **Parent incident**, and resolving the parent resolved it too. One incident, one answer.

![33-my-tickets-caller-handover](../img/33-my-tickets-caller-handover.png){ loading=lazy }

*A Lights Out handover: (1) the payroll team's ticket, which your agent worked instead of opening its own, (2) P2 and (3) Security Operations, set before it raised the alert, (4) the close notes: what was stopped and how it was verified. Below them, one work note per action, newest first. Resolved, not closed: Confirm and close is yours, as the caller.*

You are the caller now. If the handover is good enough, select **Confirm and close**. If not, select
**Reopen** and say what is missing: your agent reads that comment on its next run.

!!! tip "Why the agent can't close tickets"
    The agent can go as far as **Resolved**. Closing is the caller's confirmation that the problem is
    really gone, so the PseudoCo Service Desk API does not offer it to the agent at all. The limit is in
    the system, not only in the prompt.


## 3. Option B only: approve the stop in Canvas

With Option A your agent already did steps 3 and 4 on its own: skip to the end. Canvas's triage note
makes it ask before it stops anything, so with Option B you approve it:

1. In the Canvas chat where you sent the 2.4 prompt, wait for its report.

    ![11-lights-evidence](../img/11-lights-evidence.png){ loading=lazy }

    *The report for a seat whose source is port-scanning the Employee Intranet host (T1-A): (1) STATUS issue,
    the alert raised with signal_issue, and stop_my_lane not run yet, (2) the evidence: the cause from the
    firewall events, the 5- and 60-minute pattern, severity from business criticality and the on-call policy,
    and what it did not rule out, (3) Canvas asks before it stops anything. Your seat's attack may look
    different; the shape of the report is the same.*

2. When Canvas asks *"Approve stop_my_lane for 10.106.10.1xx?"*, check the IP is yours and reply:

    ```text
    approve stop
    ```

Canvas calls `stop_my_lane`. Only your lane stops; your tile shows **Stopped · verifying**, and your neighbors stay red until they act.

![12-lights-approve](../img/12-lights-approve.png){ loading=lazy }

*(1) Your approval, (2) Canvas calls stop_my_lane for your own source only, (3) it keeps the alert open until the 5-minute window is quiet: that is step 4.*


## 4. Option B only: verify, clear and resolve the ticket

**Wait 5 minutes after the stop.** Firewall events from before the stop stay in the 5-minute window
until they age out, so a check right away still sees them and will not clear your light. Use the time to
read your agent's evidence.

Then, in the same Canvas chat, ask it to verify:

```text
Re-check my security events for the last 5 minutes. If my source is quiet and my light is on,
call clear_issue and report STATUS: healthy. Then update my PseudoCo Service Desk ticket: a work note
with the check, a comment for the caller, and state resolved with a close code and close notes.
```

- [ ] Your tile turns green: **Resolved ✓**. If Canvas says events are still arriving, wait two more
      minutes and send the same message again.

    ![13-lights-healthy](../img/13-lights-healthy.png){ loading=lazy }

    *After the stop: (1) STATUS healthy, (2) the light is cleared, (3) the caller's ticket gets a work note, a plain-language comment and is resolved (the caller closes it).*

!!! success "What you just did"
    An agent you described in plain words ran on its own, used Cisco telemetry and your own integration
    to find a problem nobody told it about, raised the alert, contained it within the limits you set,
    proved it was quiet, closed the alert and left a ticket the day shift can trust. That is the night shift. Keeping a human in the loop for
    riskier actions is a different pattern, and you will build it in a later section.
