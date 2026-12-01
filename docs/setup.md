# Before you start

!!! abstract "Goal"
    Find your seat card, log in to Cisco Cloud Control, and know the one rule that keeps 30 people
    from stepping on each other.

## Your seat card

Everything personal to you is on your seat card, not in this guide. Keep it private.
Your proctor either hands you a printed card or opens card pickup. Then type your seat ID below
(it is on your table, for example `T3-C`) and click **Get my card**. Each **Copy** button puts one value
on your clipboard, ready to paste.

<div id="seat-card" class="seat-card"><p><em>Loading the card form…</em></p></div>

!!! note "Got the wrong card, or changed laptop?"
    Each seat can be picked up once, and this browser keeps your card for the whole lab. If you see
    "already picked up" or you move to another browser, ask a proctor to release your seat.

What the card holds:

| Field | Example | Used in |
| --- | --- | --- |
| Seat | `T3-C` (table 3, seat C, purple) | everywhere |
| Cloud Control login | `lab13@usc-engineering.com` | 1.1 |
| **Seat token** | a long random string | 1.3, 2.3 |
| Lab Tools MCP URL | `https://<lab host>:9443/mcp` | 2.3 |
| Lab Actions spec URL | `https://<lab host>:8443/table/openapi-light.json` | 2.3 (REST path) |
| Lab Context spec URL | `https://<lab host>:8443/openapi-context.json` | 2.3 (REST path) |
| Your MCP workspace | `https://<lab host>:9443/seat/<your seat>/` | 2.3 (Path B) |
| Room wall | `https://<lab host>:8443/` (also on the room screen) | 2.3, 2.5 |
| **Log in to Service Desk** button | opens your PseudoCo Service Desk ticket queue (**My tickets**) in a new tab | 1.1, 1.3, 2.5 |

!!! warning "Your seat token is a password"
    It identifies your seat to every Lab Tools and Service Desk call. Paste it only into the credential fields named
    in this guide. Never paste it into a prompt, a Canvas chat, or an agent description: those are
    stored as plain text and can show up in run logs.

## The one rule

**You may troubleshoot anything, but the only thing you may change is your own lane.**

Everyone shares one Cisco Cloud Control tenant and one lab network (POD-45). Your login can read the
network; it cannot reconfigure it. Your agent's only action on the network is `stop_my_lane`, which
stops traffic from *your* source IP and nothing else, and only after you approve it.

## Log in

1. If your seat card shows a **Log in to Cloud Control** button, click it. Cloud Control opens in a new tab,
   already signed in as your seat. No password needed. Otherwise open **https://cloud.cisco.com** and sign in
   with the login on your seat card.

    !!! note "Signed out, or the button says seat login is closed?"
        Click **Log in to Cloud Control** on your card again. It only works in the browser where you picked up
        your card, and only while the session is running. If it still fails, ask a proctor.
2. Check the organization picker at the top shows **USC-Engineering**.

    ![01-canvas-boards](img/01-canvas-boards.png){ loading=lazy }

    *Cloud Control Home: (5) the organization picker must show USC-Engineering. (1) Home, (2) Threads and (3) Integrations are used in 1.1.*

3. Keep this guide open in a second window or on your second screen.

- [ ] I can see the Cloud Control home page with **USC-Engineering** selected.
- [ ] My seat card is next to my keyboard, token side down.

Next: read the [Introduction](introduction.md): tonight's two incidents, how the lab is built, the agenda, the PseudoCo Service Desk and the room wall.
