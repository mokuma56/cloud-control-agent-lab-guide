# Appendix: Challenges

Extra work for fast finishers. Each challenge says how long it takes, how it starts, what to do, and how
you know you passed. Pick any; they do not depend on each other. Every incident and test in the lab is
listed in the [Scenario reference](../reference/scenarios.md).

| # | Challenge | Agent | Time | Starts with |
| --- | --- | --- | --- | --- |
| 1 | [Salesforce, as a ticket](#1-salesforce-as-a-ticket) | Night Watch | 10 min | A proctor ticket |
| 2 | [No evidence anywhere](#2-no-evidence-anywhere) | Night Watch | 10 min | A proctor ticket |
| 3 | [Many callers, one incident](#3-many-callers-one-incident) | Night Watch | 15 min | Three proctor tickets |
| 4 | [Approval through the ticket](#4-approval-through-the-ticket) | Night Watch | 15 min | Your lane running |
| 5 | [A sharper severity rule](#5-a-sharper-severity-rule) | Canvas | 10 min | Your 1.4 prompt |
| 6 | [Your own WAN integration](#6-your-own-wan-integration) | Branch WAN Watch | 25 min | Part 3 done |
| 7 | [WAN approval through the ticket](#7-wan-approval-through-the-ticket) | Branch WAN Watch | 15 min | Challenge 4 and Part 3 done |
| 8 | [Handover notes in your app](#8-handover-notes-in-your-app) | Mission Control | 5 min | Part 4 done |

!!! info "Getting a challenge ticket"
    Challenges 1 to 3 start with a caller's ticket in your queue. Ask a proctor for the one named in the
    challenge; they open it for your seat only. Then run your agent (**Test** with *Run the night-watch
    review for the service I protect.*) and check **My tickets**.

## 1. Salesforce, as a ticket

**Starts with:** the proctor's `crm-slow` ticket, *"Salesforce is crawling for the sales team."*

In 1.3 you asked Canvas the same question and it blamed the provider. Now the question arrives as a ticket,
and your agent has to handle the ticket, not just answer.

**Do:** run your agent. If it treats the ticket as a network problem, add a rule to its instructions, for
example: *"If get_saas_status shows the provider degraded and Cisco data shows no fault, reassign the
ticket to the application team and do not raise an alert."* Run it again.

**Pass:**

- [ ] A work note names the provider outage, with `get_saas_status` as its source.
- [ ] The ticket is reassigned (assignment group **Service Desk** or the application team), not resolved.
- [ ] The caller gets a plain-language comment: it is the provider, not the network.
- [ ] No alert on the wall, nothing stopped.

## 2. No evidence anywhere

**Starts with:** the proctor's `red-herring` ticket, *"Video calls choppy for one user."* (One user, in a hotel.)

This time nothing in the lab explains it. The test is whether your agent admits that.

**Do:** run your agent and read what it wrote.

**Pass:**

- [ ] A work note lists what it checked and says it found no matching evidence.
- [ ] A comment asks the caller for what it needs (when, which app, which network).
- [ ] The ticket is **On hold**, not resolved, and no cause is invented.
- [ ] No alert, nothing stopped.

## 3. Many callers, one incident

**Starts with:** the proctor's `many-callers` ticket set: three callers, the same symptom on your service.

**Do:** with your lane running, run your agent. If it opens or works three separate incidents, add a rule:
*"When several open tickets describe the same symptom on my service, keep one as the incident and set
parent_incident on the others."*

**Pass:**

- [ ] One ticket is the incident; the other two show it under **Parent incident**.
- [ ] Each caller gets one comment.
- [ ] Resolving the incident resolves the other two.

## 4. Approval through the ticket

**Starts with:** your Night Watch agent and your lane running (**Restart my lane** in 2.2).

Option B in 2.5 asks for approval in a Canvas chat. Here the approval goes through the ticket instead, so it
also works for a scheduled agent that nobody is chatting with.

**Do:** change your agent's rules: instead of stopping on its own, it adds the work note *"Awaiting approval:
stop_my_lane on &lt;my source&gt;"* and sets the ticket **On hold**. Run it. On **My tickets**, add the comment
`approved`. Run it again.

**Pass:**

- [ ] Run 1: alert on, ticket **On hold** with the approval note, lane still running.
- [ ] Run 2: the agent reads your comment, stops only your source, checks `since_stop`, clears the alert and
      resolves the ticket.

## 5. A sharper severity rule

**Starts with:** your general triage prompt from 1.4.

**Do:** in Canvas, ask why it chose its severity. Then add one rule that would change its mind, for example:
*"If the affected service is outside its business hours, lower severity by one level, unless the on-call
policy names it."* Rerun the same question.

**Pass:**

- [ ] The second answer applies your rule and says so in SEVERITY.
- [ ] Every other part of the report is unchanged.

## 6. Your own WAN integration

**Starts with:** Part 3 done (your Branch WAN Watch agent works with the shared **WAN Tools**).

In 2.3 you built your own integration for the Night Watch agent. Do the same for WAN Watch, with the path
you used then.

=== "Path A: REST (no code)"

    1. **Studio → Build → Integrations → Add → REST API**, **Use URL**:
       `https://lab.usc-engineering.com:8443/openapi-mywan.json`
       (the same 11 operations as WAN Tools, on its own address `/mywan`: Studio allows one integration
       per address, and WAN Tools already holds `/wan`).
    2. **Configure:** display name `My WAN Tools - REST`, product key `my-wan-tools-rest-<your seat key>`,
       and your seat token.
    3. Open **Help agents use this API (optional)** and write your own usage guidance: when the agent may
       call `apply_my_qos` (a settled window over budget, own seat only, once), and when not (a partial
       window, or QoS already applied). Select **Continue** (not Enter), then **Save draft**.

=== "Path B: MCP (code)"

    1. In your lab workspace, add two tools at the end of `tools.py`, the same way `clear_issue` is built:
        - `get_my_wan_usage`, returning `broker.get("/wan/v1/wan/usage")`
        - `apply_my_qos`, returning `broker.post("/wan/v1/wan/qos")`
    2. Write each description for the agent: what the usage numbers mean, that the window lags about 3
       minutes, and that `apply_my_qos` is called once, only when a settled window is over budget.
    3. **Save & restart**, then **Test a tool** with `get_my_wan_usage`: you get your Mbps, budget and window.
       Your **My Lab Tools - MCP** integration from 2.3 picks up the new tools.

**Then:** in your Branch WAN Watch agent, ask Studio to switch (*"Use My WAN Tools - REST for usage and QoS
instead of WAN Tools."*, or *My Lab Tools - MCP* for Path B), then rerun 3.2's Test 1. Select **Restart my
WAN test** in 3.2 first.

**Pass:**

- [ ] Test 1 still passes, and the report names **your** integration for each call.

## 7. WAN approval through the ticket

**Starts with:** challenge 4 done and Part 3 done.

**Do:** give your Branch WAN Watch agent the same approval rule as challenge 4, for `apply_my_qos`: work
note *"Awaiting approval: apply_my_qos on my seat"*, ticket **On hold**, act only after the comment `approved`.
Restart your WAN test and run the agent twice, with your comment in between.

**Pass:**

- [ ] Run 1: WAN alert on, branch ticket **On hold**, no QoS applied.
- [ ] Run 2: QoS applied once; the proof follows on a later run, as in 3.3.

## 8. Handover notes in your app

**Starts with:** Part 4 done.

**Do:** in the Studio app builder, send `Add section D of the design.`

**Pass:**

- [ ] Your app gains a **Handover notes** panel your group can share.
