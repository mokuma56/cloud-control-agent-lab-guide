# 1.4 Save the triage method

!!! abstract "Goal"
    Keep the answer you trust, and turn the prompt that produced it into a **general triage method**
    that works for any problem. Your agent is built from that method in Part 2.

## Keep the answer

Work in the Canvas thread that has your best 1.3 answer.

1. **Name and pin the thread.** Open the thread's **⋯** menu (top right). Choose **Rename** and call it
   **`Night shift triage`**, then open **⋯** again and choose **Pin thread** so it stays at the top of
   **Threads → Threads overview**.

    ![21a-board-menu](../img/21a-board-menu.png){ loading=lazy }

    *(1) The thread menu, (2) Rename: call it Night shift triage, (3) Pin thread: keeps it under Pinned in Threads overview.*

2. **Put the answer on the board as a card.** Select **Canvas** (top right) to open the thread's board
   beside the chat. Canvas answers live in the chat; a card keeps one on the board where you and your
   table can see it. In the chat, send:

    ```text
    Put your last answer (the STATUS / SEVERITY / CAUSE / EVIDENCE / NEXT STEP answer) on this board
    as a card titled "Known-good answer". Do not call any integrations.
    ```

    ![21b-keep-answer](../img/21b-keep-answer.png){ loading=lazy }

    *(1) Canvas opens the board, (2) the request, (3) the card appears on the board beside the chat.*

3. **Look at the card.** Select **View** on the **Added to canvas** note in the chat, then the full-screen icon
   at the top right of the card to read it full size.

    ![21c-answer-card](../img/21c-answer-card.png){ loading=lazy }

    *(1) Your known-good answer as a card, (2) the CAUSE with the change ID: proof the method finds a real root cause.*

    It is your known-good example: proof that the method finds a real root cause, cites the change ID
    and sets a severity you can defend. Close the card when you are done; it stays on the board.

## Turn your prompt into a method

Your 1.3 prompt starts with *this* incident: wired users on Leaf1 get no IP address. An agent
that watches overnight cannot start from a symptom, because nobody has complained yet. So remove everything
that is specific to tonight's branch fault, and keep the method:

| Keep (the method) | Remove (this incident) |
| --- | --- |
| Look across **every** Cisco domain, not only the one you suspect | "Leaf1 access ports", "no IP address", "Meraki only" |
| Check what changed recently and cite the change ID | "in the 2 hours before the symptom started" |
| Business impact, SaaS rule-out, on-call policy (Lab Tools) | The branch office and the payments service |
| The fixed answer format, and "propose, never change" | |
| Write the answer into the ticket (or open one) | "my newest ticket about Branch-1" |

Copy this into a note on your laptop and adjust it to your own words from 1.3:

<div class="sc-autofill" data-setup="../../setup/"></div>

```text
You are the night-shift engineer for [the service I protect].
Each run, answer one question: is anything hurting it, and what should happen next?

1. Look across every Cisco domain I can see. Do not assume the cause in advance:
   - network health and recent configuration changes (Meraki)
   - firewall, IPS and file events (Secure Firewall)
   - access, DNS and anything else I can see (Secure Access, Catalyst Center)
2. Use Lab Tools Production for recent changes, business service impact, SaaS status and the on-call policy.
3. Answer: STATUS, SEVERITY (from business criticality), SUMMARY, CAUSE (with change ID if one
   matches), EVIDENCE (each bullet names its source), NEXT STEP (propose, never change).
4. Use PseudoCo Service Desk: if an open ticket covers this, write the answer into it as a work note
   and answer the caller with a comment; if there is none and STATUS is issue, open one.
   If STATUS is healthy and an open ticket's problem is now fixed, resolve that ticket: a work note
   with the evidence, a comment telling the caller what fixed it, then state resolved with close_code
   "Solved (Permanently)" and close_notes naming the change that fixed it.
```

!!! tip "Why firewall events are in the list"
    Incident 1 was a switch change, so you never needed the firewall. Leave it in anyway. A method
    that only checks where the last problem was will miss the next one, and in Part 2 the next one is
    not a switch change.

## Before the break

The proctors now clear the standing fault. Take two minutes to run your general method once more, pointed at the service that had the fault, **PseudoCo's branch wired users**. Paste
this into a **new** Canvas thread (or your own wording, with the same service):

```text
You are the night-shift engineer for PseudoCo's branch wired users.
Each run, answer one question: is anything hurting it, and what should happen next?

1. Look across every Cisco domain I can see. Do not assume the cause in advance:
   - network health and recent configuration changes (Meraki)
   - firewall, IPS and file events (Secure Firewall)
   - access, DNS and anything else I can see (Secure Access, Catalyst Center)
2. Use Lab Tools Production for recent changes, business service impact, SaaS status and the on-call policy.
3. Answer: STATUS, SEVERITY (from business criticality), SUMMARY, CAUSE (with change ID if one
   matches), EVIDENCE (each bullet names its source), NEXT STEP (propose, never change).
4. Use PseudoCo Service Desk: if an open ticket covers this, write the answer into it as a work note
   and answer the caller with a comment; if there is none and STATUS is issue, open one.
   If STATUS is healthy and an open ticket's problem is now fixed, resolve that ticket: a work note
   with the evidence, a comment telling the caller what fixed it, then state resolved with close_code
   "Solved (Permanently)" and close_notes naming the change that fixed it.

Run this check now.
```

!!! note "Keep the last line"
    The method describes a role ("You are the night-shift engineer…"). Without **Run this check now.**
    Canvas may take it as background instructions and only ask what to check.

It should come back `STATUS: healthy` and name the change ticket that backed out the Leaf1 change.
A method that finds the fault and then reports healthy after the fix is one you can trust.

The back-out does **not** close your ticket. Branch-ops only adds a note: *change implemented, please verify*.
Your re-check is the verification: Canvas writes the evidence into the Branch-1 ticket, tells the caller
what fixed it, and **resolves** it with the change that fixed it. That is the full loop: the same method
that found the cause proves the fix and closes the incident.

On **My tickets**, the Branch-1 ticket is now **Resolved** by your re-check. Read the timeline: the
branch-ops note, then your agent's evidence, comment and resolution. Then select **Confirm and close**:
you are the caller, and you agree it is fixed.

![31-my-tickets-resolved-close](../img/31-my-tickets-resolved-close.png){ loading=lazy }

*(1) Resolved by your re-check, (2) the close code and notes: the back-out change that fixed it and how it
was verified, (3) Confirm and close, (4) Reopen if it is not fixed, (5) your agent's resolution and its
comment to the caller (scroll down for its evidence and the branch-ops note).*

![21d-healthy](../img/21d-healthy.png){ loading=lazy }

*(1) STATUS healthy after the fix, (2) CAUSE names both tickets: the change that broke the ports and the one that restored them.*

- [ ] Your thread is named **Night shift triage**, pinned, and its board has the **Known-good answer** card.
- [ ] Your general triage method is saved in a note.
- [ ] After the fault is cleared, your method returns `STATUS: healthy` and resolves your Branch-1 ticket
      with the change that fixed it.
- [ ] You closed the Branch-1 ticket in **My tickets**. (Ran out of time? The proctor resolves any open
      Branch-1 tickets at the break.)

**Break: 10 minutes.**
