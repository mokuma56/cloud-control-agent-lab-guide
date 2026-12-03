# 3.3 Schedule it and watch

!!! abstract "Goal"
    Two scheduled runs of **Branch WAN Watch**: the first finds your seat over budget and applies QoS, the
    second proves it from a later window and clears. Your tile goes amber, red, *QoS applied* (striped),
    then green, and the branch ticket is resolved.

## Why two runs

Studio schedules agents **Hourly, Daily or Weekly**, and the proof of a QoS change arrives about 10 minutes
after it. One run cannot do both: it would have to wait, and an agent run is not meant to wait. So the
night shift runs twice:

| Run | Your agent sees | It does | Your tile |
| --- | --- | --- | --- |
| 1 | A settled window over budget, `marked: false` | `signal_issue`, `apply_my_qos`, work note on the ticket | Amber → red → **QoS applied* (striped)* |
| 2, at least 15 minutes later | A window with `window_after_qos: true`, under budget | `clear_issue`, work note with the proving window, comment to the caller, ticket resolved | **Resolved ✓** (green) |

## Run 1: detect and apply

1. **Note the time now.** You restarted your WAN test at the end of 3.2, and the usage needs about 10 minutes
   to show you over budget again (your tile counts down: **reading in m:ss**). Pick the **next 5-minute slot
   at least 10 minutes away**. For example: it
   is 4:07, choose 4:20.
2. Select **Schedule**: top right of the builder, or open **Studio → Manage → Applications → Branch WAN
   Watch**. In **Schedule Agent**:
    - **Activation cadence**: **Daily**.
    - **Local run time**: the slot from step 1.
    - **Max runs**: `1` (the dialog starts at 5).
    - **Trigger prompt**: keep Studio's text. If the box is empty (it is when you schedule from Manage),
      paste:

        ```text
        Run the Branch WAN Watch check now: check my seat's WAN usage against its budget and act on what you find, following your instructions.
        ```

    - Select **Schedule**. Saving takes up to half a minute.

    The dialog is the same as in 2.4.

    ![47-wan-scheduled](../img/47-wan-scheduled.png){ loading=lazy }

    *(1) the agent is **Scheduled**, (2) the button is now **Edit schedule** until the run has happened, (3) the run time in your local time.*

3. Watch the wall. At your run time your tile turns **red**, then **QoS applied* (striped)*. The event
   feed says *applied QoS to its own traffic (Bulk class)*.

    ![48-wall-wan-states](../img/48-wall-wan-states.png){ loading=lazy }

    *(1) amber: over budget, no agent has reported it yet, (2) red: the agent raised its WAN alert, (3) striped: QoS applied, verifying, (4) green: resolved, (5) the legend.*

4. In **Studio → Manage → Applications → Branch WAN Watch → View runs**, open the run. The report says
   STATUS **issue**, names the over-budget window and its source, and gives NEXT STEP *re-check after the
   settled window*.

    ![49-wan-run1](../img/49-wan-run1.png){ loading=lazy }

    *(1) STATUS issue: QoS applied, recovery not proven yet, (2) what the agent did, including the work note on
    the branch ticket, (3) the trigger is **Schedule**, not Test.*

    Scroll to **EVIDENCE** and **NEXT STEP**:

    ![49b-wan-run1-evidence](../img/49b-wan-run1-evidence.png){ loading=lazy }

    *(1) the settled SNA window it decided on, (2) `signal_issue` then `apply_my_qos`, once. NEXT STEP gives the
    time after which a window can prove the change.*

## Run 2: verify and clear

1. Back on the agent page, wait until run 1 has finished: the badge says **Completed** and the button is
   **Schedule** again (Max runs `1` is used up). Select **Schedule** and pick a slot **at least 15 minutes after
   run 1's time**. The dialog keeps your cadence, Max runs `1` and trigger prompt: change only the time and save.
2. At that time your agent reads a window that starts after the change. It shows your seat **well under
   budget**: your agent clears its alert and your tile turns **green**. When every seat at
   your table is resolved, **ALL CLEAR** pops up over your table.
3. Select **Log in to Service Desk** on your seat card to open **My tickets**. The branch ticket is **Resolved**, with a work note per action, the
   proving window, and a comment to the caller in plain words. Close it as the caller.

    ![50-wan-ticket-resolved](../img/50-wan-ticket-resolved.png){ loading=lazy }

    *(1) the branch ticket is **Resolved**, (2) at run 2's time, (3) the close notes give both windows, the source and
    the change, (4) you are the caller: **Confirm and close**, or **Reopen** if the handover is not good enough.*

- [ ] Run 1: red, then **QoS applied* (striped)*; the report asks for a re-check.
- [ ] Run 2: green, STATUS resolved, evidence from a window that starts after `qos_applied_at`.
- [ ] The branch ticket is resolved by your agent and closed by you.

!!! warning "Still striped after run 2?"
    Open run 2's report. If it says `window_after_qos` was **false**, run 2 came too early: schedule one more
    run 10 minutes later. Your agent does not apply QoS again, it waits for the proof. That is the behaviour you
    tested in 3.2, Test 2.

    If the report shows the proof (`window_after_qos` **true**, under budget) but says a tool *failed with
    [AIGW-60008]* and nothing was cleared, one call did not get through Cloud Control's agent gateway on that run.
    Your agent was right to stop. Schedule one more run: it finishes the job.

!!! info "What QoS really did"
    `apply_my_qos` changed nothing in SD-WAN Manager. Before the session, the lab team deployed one QoS policy on
    the data center edge: traffic marked **CS1** goes into the Bulk class, and the Bulk class is policed. Your
    agent only asked for **your seat's** packets to be marked CS1. The edge did the rest, and Secure Network
    Analytics, which reads flows from the edges, saw the result. The Bulk class is **shared**: one policed rate
    (0.8 Mbps) for every seat in it, so the more seats are in Bulk, the less each one gets. Your Mbps after QoS
    therefore depends on how many seats at the branch have been fixed, but it is always under your budget. A seat
    can only put its own traffic into Bulk, never another seat's.

## Coming soon: run when it happens

Scheduling is a guess at when something goes wrong. When Studio enables **agent webhooks**, the lab server can
call your agent the moment your seat goes over budget (the `wan_over_budget` event), and the schedule becomes a
fallback. The PseudoCo Service Desk already sends that event to a seat's webhook address when webhooks are
turned on.
