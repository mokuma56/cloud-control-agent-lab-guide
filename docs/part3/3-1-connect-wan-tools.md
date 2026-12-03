# 3.1 Connect WAN Tools

!!! abstract "Goal"
    **WAN Tools** configured with your seat token in Studio, and one reading of your own WAN usage in Canvas.

## What changed in the room

The proctor has switched the room wall to **WAN Watch**. The security lanes from Part 2 are stopped, and
your Night Watch result is kept. Each seat now sends bulk traffic from its own source IP
(`10.106.10.111` to `.140`, the same IPs as your attack lanes) over the SD-WAN overlay to a server at Branch-1.

![40-wall-wan](../img/40-wall-wan.png){ loading=lazy }

*The wall in WAN Watch: (1) the branch link right now against the room's total budget, (2) the last 30 minutes, (3) your seat's tile with its current Mbps, (4) what the WAN agents and the proctor did.*

| Your tile | Means |
| --- | --- |
| Grey, **Quiet** | Your seat's WAN traffic has not started yet (the proctor starts one group at a time) |
| Amber, **Over budget** | Your seat is sending more than its 1 Mbps budget and no agent has reported it yet |
| Dashed outline, **reading in m:ss** | Your traffic is running, but the first full usage reading is not in yet: the countdown says when |
| Red, **Alert** | Your WAN agent called `signal_issue` |
| Red stripes, **QoS applied** | Your agent called `apply_my_qos`; the proof is not in yet (about 10 minutes, with the same countdown) |
| Green, **Resolved ✓** | A window that started after the QoS change shows you under budget, and your agent cleared the alert |

## Configure WAN Tools in Studio

**WAN Tools** is a third tenant integration, next to Lab Tools Production and PseudoCo Service Desk. It
uses the **same seat token** and the same pattern as in 1.1.

1. Open **Studio → Manage → Integrations**. Under **Custom integrations: Tenant**, find **WAN Tools**
   (`https://lab.usc-engineering.com:8443/wan`) and select **Configure**, as you did for Lab Tools Production in 1.1.

2. Paste your **seat token** and select **Save**: the same dialog as Lab Tools Production in 1.1.

    Your seat token: <span class="sc-tokenbtn"></span>

3. The card now shows **Configured**.

    ![42-studio-wan-tools-configured](../img/42-studio-wan-tools-configured.png){ loading=lazy }

    *(1) Custom integrations: Tenant, now four of them, (2) WAN Tools on the `/wan` path, (3) Configured.*

!!! info "Why a separate integration, and why `/wan`"
    WAN Tools has its own operations (`get_my_wan_usage`, `get_room_wan`, `apply_my_qos`) and its own
    `signal_issue` and `clear_issue`, which drive your **WAN** tile, not your Night Watch tile. Studio keeps one
    connector per server address, so WAN Tools lives on its own path, `/wan`. Your seat token still decides
    which seat you are: you can never read or change another seat's WAN traffic.

## Check it from Canvas

1. In **Home → Integrations** (filter **Custom**, list view), **WAN Tools** shows **Your credential: Saved** and **Enabled for
   me**. There is nothing to change.

    ![43-canvas-wan-tools](../img/43-canvas-wan-tools.png){ loading=lazy }

    *(1) WAN Tools (Canvas lists it as agentcore-wan-tools), (2) your credential is saved, (3) its files: the spec plus three usage references Canvas reads, such as how to read a WAN usage window.*

2. In your Canvas thread, send:

    ```text
    Using WAN Tools, what is my WAN usage? Show my watch scope and budget first. Do not change anything.
    ```

    ![44-canvas-wan-usage](../img/44-canvas-wan-usage.png){ loading=lazy }

    *(1) your watch scope: seat, source IP, WAN path, budget and whether QoS is on, (2) the 5-minute window that leaves out the last 3 minutes, with its Mbps against the 1.0 Mbps budget and the source, Cisco Secure Network Analytics. Here it is flagged partial: the traffic had only just started, so it is not proof yet. (3) Canvas changed nothing, and it would ask before applying QoS. Your Studio agent will not ask.*

- [ ] Canvas names your seat, your source IP and a budget of **1.0 Mbps**.
- [ ] It quotes a window, a rate in Mbps and the source **Cisco Secure Network Analytics**.
- [ ] If your group's traffic is running, the rate is about **1.3 Mbps** and `over_budget` is true. If it
      says *no data yet* or *window_partial*, your traffic started less than 10 minutes ago: that is expected.
      The reply says when the first full reading is in (`full_reading_at`, `full_reading_in_minutes`), and your
      tile on the wall counts down to it (**reading in m:ss**). Go on with 3.2 and ask again after that time:
      there is no need to keep re-sending the prompt.

!!! warning "Usage is late on purpose"
    The SD-WAN edges export flow records to Secure Network Analytics, and they land about 3 minutes late.
    `get_my_wan_usage` therefore reads a **settled** window: the 5 minutes that ended 3 minutes ago. Anything
    that happened in the last 3 minutes is not in it yet. After a change, the first window that proves it
    starts after the change, so about **10 minutes** later (`full_reading_at` gives the exact time). Your agent has to know this, or it will "fix" the
    same problem twice, or clear an alert too early.

!!! tip "Keep your Night Watch agent as it is"
    WAN traffic does not cross the data center firewall, so your Night Watch agent sees nothing to do and
    reports healthy if it runs. You need it again in Part 4 (Replay the night), so do not delete it.
