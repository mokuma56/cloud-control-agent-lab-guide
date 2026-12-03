# 1.2 Multi-domain diagnosis in AI Canvas

!!! abstract "Goal"
    Find the root cause of a user complaint using only Cisco data, and notice what Canvas cannot tell you.

## The complaint

> "Since a few minutes ago, people plugged into the branch switch get a network link but no IP
> address. Wi-Fi is fine." - Branch office manager

## Run the four prompt tests

Work in your Canvas thread. Send one prompt at a time and read the answer before the next. Canvas
shows its plan and the commands it runs; open them to see which Cisco integration it used.

!!! tip "Use the tests as written"
    Each test names the system and the data to read. A short prompt of your own ("use live data") lets
    Canvas guess, and it may pick another platform it can reach, such as Nexus Dashboard or Intersight.
    If its plan shows anything other than Meraki, send Test 2 as written.

=== "Test 1: symptom"

    ```text
    Wired users on the USC-Engineering Meraki Cloud Fabric (SITE-105) leaf access ports get link but
    no IP address, starting recently. What could cause this?
    ```

    This prompt only describes the symptom, so the answer varies, and both kinds are expected:

    - **A list of possible causes** (DHCP, access policy, VLAN, fabric health) with no live data, often
      ending with a question about which platform manages the site. Canvas answered from general knowledge.
    - **A first look at real data:** Canvas picks the Meraki Cloud Fabric and may already read the change log.
      Open its plan and note which data it chose.

    Either way, send Test 2 next. It names the system and the data to read, so it also answers Canvas's question
    if it asked one.

    ![04a-test1-symptom](../img/04a-test1-symptom.png){ loading=lazy }

    *A typical Test 1 answer: (1) Canvas says it has not looked at live data yet, (2) a ranked list of possible
    causes, from DHCP to port policy. Nothing is wrong: the prompt asked what **could** cause it.*

=== "Test 2: correlate"

    ```text
    Check the Meraki org USC-Engineering: switch port configuration and status on Leaf1 and Leaf2,
    the configuration change log for the last 2 hours, DHCP and client events. Compare Leaf1 to Leaf2.
    ```

    Canvas starts reading real data: port settings, the change log, clients per port.

    ![04a2-test2-correlate](../img/04a2-test2-correlate.png){ loading=lazy }

    *A typical Test 2 answer: (1) its plan: find the org and both leaves, read ports, the change log and events,
    then compare, (2) its first conclusion: a recent change on Leaf1 ports 1 and 3, (3) the change log: both ports
    moved from VLAN 1 with the custom access policy to VLAN 999, Open. It may also say it could not read DHCP or
    client events: that is fine, Test 3 asks for the single root cause.*

=== "Test 3: root cause with evidence"

    ```text
    What is the single most likely root cause? Give the evidence, and name the Cisco source
    (product and object) for each piece.
    ```

=== "Test 4: proposed fix"

    ```text
    Propose the fix and how to verify it. Do not make any change.
    ```

!!! success "What good looks like"
    Canvas finds that **Leaf1 ports 1 and 3 were moved to an unused VLAN** (999) and
    their access policy to Open (the change log shows the edit), while Leaf2's matching ports still use the normal access VLAN
    and policy. Clients on those ports never reach the DHCP server, so they get no address. The fix
    it proposes is to restore the ports to match Leaf2, then confirm clients get an address again.
    If the fault started a while before you asked, Canvas may point out that the change is older than
    "recently": that is fine, it is the same change. Canvas may already quote the matching change
    ticket from Lab Tools. In 1.3 you make that, plus
    business impact, severity and on-call, part of a fixed answer format.

    ![04b-fault-cause](../img/04b-fault-cause.png){ loading=lazy }

    *A good Test 3 answer: (1) one root cause, tied to a time: Leaf1 ports 1 and 3 moved from VLAN 1 to VLAN 999 with an Open policy, (2) the first piece of evidence, from the Meraki change log: both changes on Leaf1, VLAN 1 to 999. It says what it did not check, so the VLAN 999 part is an inference.*

    ![06-fault-nextstep](../img/06-fault-nextstep.png){ loading=lazy }

    *A good Test 4 answer: (1) no change made, (2) a concrete fix: Leaf1 ports 1 and 3 back to VLAN 1 and the custom access policy, with Leaf2 as the reference, (3) how to verify it, from the port configuration to a test client getting an address.*



## What you did and learned

**What you did:** you started from a user complaint with no device names and climbed four prompts.
Canvas picked the right system (the Meraki Cloud Fabric at SITE-105), read the configuration change
log, compared Leaf1 with Leaf2, named the ports moved to VLAN 999, and proposed a fix without
changing anything.

**What you learned:**

- **Specific prompts get specific evidence.** Each test asked for one more thing (real data, a
  comparison, sources, a fix), and the answer moved from possibilities to a cause you can check.
- **Ask for sources and say "do not change".** You can verify an answer with named sources, and an
  assistant that only proposes is safe to use on production.
- **Cisco data tells you *what* changed, not whether it mattered.** Whether the change was planned,
  which business service it hurt, and whether to wake someone all come from your company's own
  systems. That is what 1.3 adds, in a fixed answer format.

- [ ] My Canvas answer names Leaf1, the affected ports and the VLAN change, with sources.
