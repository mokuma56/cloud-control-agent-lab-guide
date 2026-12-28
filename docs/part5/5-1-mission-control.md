# 5.1 Build Mission Control: an app for the morning after

!!! abstract "Goal"
    Build a Studio **app** from a design file, open it, and replay the night: play it back at 2x to 8x with a
    slider to rewind and jump ahead, then run it again live and watch your agent handle it, with a stopwatch.

!!! note "Back to Night Watch"
    Mission Control replays your **Night Watch** night (Part 2) and shows your **WAN Watch** night (Part 3) in
    its own panel. At the start of Part 5 the proctor switches the room wall back to Night Watch, so your tile
    shows Lights Out as it ended; your WAN Watch and Quantum Watch records are kept. Your Night Watch agent
    is the one that handles the live replay, so it must still be in Studio. **Run it live again** waits for the
    switch: before it, the app says the room is still in WAN Watch or Quantum Watch.

Your agent works at night. In the morning, the day shift wants to know three things: *what happened,
can I trust what the agent did, and what does it mean for the business?* An agent answers in a report. An
**app** answers on one screen, for anyone, every morning. Studio builds both: an agent decides and acts,
an app shows and lets people act.

| | Agent (Parts 2 to 4) | App (Part 5) |
| --- | --- | --- |
| Runs | On a schedule, by itself | When someone opens it |
| Decides | Yes: what is wrong, what to do | No: it shows data and offers buttons |
| Built from | A description in plain words | A **design file** (Markdown), so anyone can rebuild the same app |
| Here | Finds, stops and clears your attack, works your ticket | Shows the timeline, your tickets, the evidence, the business impact and your group |

## 1. Add the Night Watch Console integration

The app reads your seat's timeline from a small API made for it. You add it with the REST wizard, the
same way as Path A in 2.3 (if you took Path B, this is your first REST integration: follow the steps below):

1. **Studio → Build → Integrations → Add → REST API → Use URL** and paste:

    <div class="sc-copytable" markdown>

    | Value | |
    | --- | --- |
    | Night Watch Console spec URL | `<your Night Watch Console spec URL>` |

    </div>

2. **Review API**: 12 operations. Four are for the core app: `get_my_timeline`, `get_my_group_board`,
   `get_my_tickets` (your PseudoCo Service Desk queue, read-only) and `replay_my_attack`. Four more are
   read-only too: `get_my_security_events`, `get_business_services`, `get_oncall` and `get_recent_changes`,
   for sections B and C. The last two, `get_my_wan_timeline` and `get_room_wan`, read your WAN Watch night
   for section E. The last two, `get_my_crypto_timeline` and `get_room_crypto`, read your Quantum Watch audit;
   this design does not use them yet.
3. **Configure**:

    <div class="sc-copytable" markdown>

    | Field | Value |
    | --- | --- |
    | Display name | `Night Watch Console` |
    | Product key | `night-watch-console-<your seat key>` |
    | Bearer token | <span class="sc-tokenbtn"></span> |

    </div>

    The product key must be unique in the tenant: with the default (`night-watch-console`) only the first seat
    can save, and everyone else gets *This Product key is already in use*.
4. **Review and save → Save draft**, then click **Manage** in the pop-up.

!!! info "Why a separate integration"
    Your agent must never restart its own attack, so `replay_my_attack` lives only here, where only the app
    can use it. The four read-only operations are the same data your agent reads through Lab Tools Production,
    served on the standard HTTPS port: Studio apps reach APIs on port 443 only. The app never gets
    `stop_my_lane`, `signal_issue`, `apply_my_qos` or `apply_my_tls_profile`: containment, alerts, QoS and TLS
    changes stay with your agents (Lab Tools Production, your own My Lab Tools, WAN Tools and Crypto Tools). The WAN Watch panel reads the lab server's own
    record and the readings your agent got, so the app adds no load on Secure Network Analytics.

## 2. Download the design file

[Download NightWatch_Mission_Control.md](../app/NightWatch_Mission_Control.txt){ download="NightWatch_Mission_Control.md" .md-button }

It is plain Markdown: what the app is for, the rules it must follow, the **data contract** (the exact
fields each operation returns, so Studio does not have to guess), and five sections. Studio builds
**A** (your night: status, response times, a timeline that merges your attack with your Service Desk
tickets, your tickets, your group, and the **Replay the night** player), **B** (the evidence your agent
saw), **C** (business impact) and **E** (your WAN Watch night) in one go. **D** is an add-on you can ask for
afterwards. A
design file is how you make an app **repeatable**: the next person gets the same app from the same file.

## 3. Build the app from the file

1. **Studio → Build → App → Build**.
2. Click **+** in the box, attach `NightWatch_Mission_Control.md`, and type:

    ```text
    Build the attached design now, without asking questions. Use my integration Night Watch Console.
    ```

3. Send it and wait. Studio checks the integration and all ten operations the design names, builds the
   app, then runs its own checks (styling, types, tests) and fixes what fails. This takes about 5 minutes;
   do not send another message while it works.


4. **Name it yours.** Studio names the app after your prompt, so every app in the room starts with the same
   name. Select the **pencil** next to the title at the top. In **Edit App details**:

    <div class="sc-copytable" markdown>

    | Field | Value |
    | --- | --- |
    | (1) App name | `<your seat> Mission Control` |
    | (2) Description | `Night Watch Mission Control for seat <your seat>` |

    </div>

    (3) Select **Save changes**. The title at the top now shows your seat.

    ![Rename the app with your seat](../img/28f-app-rename.png)

!!! tip "Studio asks one question first"
    Before it builds, Studio's planner usually stops to confirm one detail (replay timing, the theme, a
    refresh rate). That is normal. Reply `Use your recommendation and build it.` and wait again. The one
    exception: if it offers to hide your seat or watch source, answer `Show them exactly as returned.`

!!! warning "If you see *This change didn't complete*"
    Studio restores the last good version. Send the same prompt again; if it fails twice, ask for
    `Build section A of the attached design.` first, then `Add sections B and C of the design.`, then
    `Add section E of the design.`

## 4. Open it and read your night

When the build finishes, the app opens in **Preview** on the right.

!!! warning "The app shows only your latest night"
    Mission Control shows what happened **since your attack last started**. If you restart your lane
    (**Restart my lane** in 2.2, **Start my traffic** in 2.4), the earlier night is gone:
    the app shows *No night recorded yet*, or only *Attack started* with every other step greyed, and the
    response times say *not yet*. The same happens after the proctor resets the lab.

    To get a night back: make sure your lane is running (**Replay the night → Run it live again** in the
    app, or **Start my traffic**), then **trigger your agent**: run it from **Test** in Studio, or wait for
    its next scheduled slot. When the card turns **Resolved**, the timeline, tickets and player fill in.

![The finished app: header, card state and response times](../img/28b-app-built.png)

1. **Header**: your seat, the service you protect and your watch source, with when it last refreshed.
2. Your card state.
3. **Refresh** and **Replay the night** (step 5).
4. **Response times**: Time to detect, Time to contain and Time to resolve, or *not yet*.

**Install** (top right of the builder) adds the app to your **Apps** menu (see the tip below).

!!! tip "Install it to keep it"
    **Install** opens a dialog: set **App name** to `<your seat> Mission Control` and select **Install**. After a
    minute the app is in your **Apps** menu and loads the same live data as the Preview. **Open full preview**
    (and the pop-out icon) can show *Try again later* for a few minutes before data loads; use the Preview
    pane or the installed app.

Scroll down:

- [ ] **Timeline**: when your attack started, your agent's alert in its own words, the stop and the clear,
      merged with your tickets: when each ticket opened, every note and action your agent wrote on it, and
      when it was resolved and closed. Steps that have not happened yet are greyed.
- [ ] **Tickets**: your PseudoCo Service Desk queue. Select a ticket to read its notes and comments.

    ![Your tickets in the app](../img/28l-app-tickets.png)

    (1) **First agent note**: how long after the ticket opened your agent wrote its first finding. *0:00*
    means the agent opened the ticket itself, with its finding in the first note. (2) **Resolve time**: from
    opened to resolved. (3) Tickets from test runs carry a grey **test** chip. The app only reads tickets;
    you still confirm and close them in **My tickets**.
- [ ] **My group**: the five seats in your group, yours marked **You**.

![The evidence your agent saw](../img/28d-app-evidence.png)

- [ ] **Evidence my agent saw**: (1) the top destinations your source talked to in the last hour, (2)
      connections, IPS and file events in the last 5 minutes. After your agent stops your attack, a green
      **Quiet since** badge appears.

![Business impact](../img/28e-app-business.png)

- [ ] **Business impact**: (1) your service: criticality, segment, apps and the impact if it goes down;
      (2) who is on call and the wake policy.

![Recent changes](../img/28g-app-changes.png)

- [ ] (1) **Recent changes** in the last 24 hours. (2) **same segment** marks a change on your service's
      segment: the first place to look when something breaks.

![WAN Watch: Branch-1 WAN in the app](../img/28n-app-wan.png)

- [ ] **WAN Watch: Branch-1 WAN**: your second agent's night. (1) The card state and budget, (2) Time to
      detect, Time to QoS, Time to resolve and QoS to proof for its latest run (the scheduled runs of 3.3, not
      the sandbox tests), (3) your Mbps minute by minute against the 1.0 Mbps budget, with the moment QoS was
      applied and the window that proved it, (4) every settled usage window read for your seat (by your agent,
      or by Canvas in 3.1) and what it showed, (5) the WAN events merged with the branch ticket. This panel loads
      when the app opens and on **Refresh** only: its night is over.

    !!! info "Two sources, on purpose"
        The chart uses the traffic generator's counters, one point a minute, so it is complete and cheap. Your
        agent decided on **Secure Network Analytics** windows: those are the rows in *Usage readings*. They
        agree within a few percent; the agent's rows are the ones that count.

## 5. Replay the night

**Replay the night** opens a player above the Timeline. It has two modes: **Playback** replays the night
you already had, at any speed, without touching anything; **Run it live again** restarts your attack so
your agent handles it again for real.

### Play it back

1. Select **Replay the night**. The player opens in **Playback** at **2x**.
2. Select **Play**. The night rebuilds itself: the card pill changes colour as each step is reached
   (amber, red, Verifying, green), the timeline fills in entry by entry with your ticket notes in between,
   and the response-time tiles count up.
3. Try the controls:

    ![The night player](../img/28k-app-player.png)

    | # | Control | Does |
    | --- | --- | --- |
    | 1 | **Play / Pause** | Starts and stops the playback |
    | 2 | **Back to start** | Rewinds to the moment your attack started |
    | 3 | **Night position** slider | Drag back to rewind, drag forward to jump ahead. Everything on screen shows the night *as of* that moment; entries after it are greyed |
    | 4 | **1x 2x 3x 4x 8x** | Playback speed. A 5-minute night takes under a minute at 8x |
    | 5 | Clock and **T+m:ss** | The time at the playhead, and how long after the attack started |
    | 6 | **Run it live again** | Restarts your attack for real (below). It is dark red on purpose: it changes your lab |

- [ ] Drag the slider to the moment your agent raised the alert: the pill turns red and the ticket your
      agent opened appears right next to it.
- [ ] Find the gap between *alert* and *contained*: that is how long your agent took to act once it knew.

Playback makes no calls to the lab. Nothing changes until you select **Run it live again**.

### Run it live again

1. In the player, select **Run it live again**. (1) Read what it does, then (2) confirm.

    ![Run it live again: confirmation](../img/28h-replay-confirm.png)

2. The app goes (1) amber, *Attack running, not reported yet*, and (2) **Live**, with a stopwatch.

    ![Live mode after the replay](../img/28i-replay-live.png)

3. In Studio, schedule your agent for the next 5-minute slot (Manage → your agent → **Schedule**, or **Edit schedule** if a run is still waiting),
   as in 2.4, or run it now from its **Test** tab (**Typical task → Run scenario**). Then hands off: when the run starts, the timeline fills in step by step (alert, ticket,
   contained, resolved) and the card goes **red**, then **Verifying**, then **green**.

    ![Your agent handled it](../img/28j-replay-resolved.png)

- [ ] (1) **Response times** fill in. In this run, from a schedule: 11:50 to detect (it includes the wait
      for the slot), 0:05 to contain, 12:22 to resolve. Run from the **Test** tab, detect takes a few minutes.
- [ ] (2) The **Timeline** shows each step, with your agent's alert in its own words and its ticket notes.

![My group after the run](../img/28m-app-group.png)

- [ ] (3) Your card in **My group** turns **Resolved**, with your agent's summary. In live mode the app
      also shows *"Your agent handled it in m:ss"*.
- [ ] When live mode ends, the new night loads into **Playback**: play it back at 4x to see the whole run.
- [ ] In **My tickets** (seat card → **Log in to Service Desk**), confirm and close the ticket your agent
      resolved. Back in the app, the ticket row shows **closed** on the next refresh.

## 6. Add-on: shift handover notes (if you have time)

```text
Add section D of the design.
```

A note box your whole group shares: what your agent found, for the day shift. Notes are stored in the
app, so everyone in your group sees them.

!!! success "What you just did"
    You built a second kind of Studio application from a file, on top of the same integrations your agent
    uses, and joined two systems on one screen: what happened on the network and what happened in the
    ticket queue. The agent does the night shift; the app is how people see and trust it. Change the design file
    (another panel, another integration) and build again: the file is the source code.
