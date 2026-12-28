# 4.3 Run it on the auditor's ticket

!!! abstract "Goal"
    One scheduled run of **Quantum Watch** that measures your service, gives a verdict with evidence, applies
    the hybrid profile, proves it with a new handshake and resolves the audit ticket. Your tile goes amber, red,
    *Fix applied* (striped), then green **Partial, tracked**.

## Why one run is enough this time

In WAN Watch the proof arrived about 10 minutes after the change, so the night shift needed two runs. A TLS
handshake is measured the moment you ask, so your agent can fix and prove in the **same run**: in the lab
tests, apply to clear took 12 to 16 seconds.

| Your agent sees | It does | Your tile |
| --- | --- | --- |
| Non-compliant reading, alert not open | `signal_issue`, work note on the audit ticket | Amber → **red** |
| Still non-compliant | `apply_my_tls_profile` hybrid, once | **Fix applied** (striped) |
| New reading: `after_fix`, `pq_hybrid: true`, not `measured_before_fix` | `clear_issue`, before/after note, comment to the auditor, ticket resolved | **Partial, tracked** (green) |

## Schedule the run

1. **Check your tile is amber.** You restarted your audit at the end of 4.2. If your tile is still green, select
   **Run** under *Restart my audit* in 4.2 again.
2. Select **Schedule** (top right of the builder, or **Studio → Manage → Applications → Quantum Watch**). In
   **Schedule Agent**, the same dialog as 2.4 and 3.3:
    - **Activation cadence**: **Daily**.
    - **Local run time**: the **next 5-minute slot at least 5 minutes away**. For example: it is 4:52, choose 5:00.
    - **Max runs**: `1`.
    - **Trigger prompt**: keep Studio's text. If the box is empty, paste:

        ```text
        Run the Quantum Watch check now: Internal Audit asked whether my service is quantum-safe. Check it and act on what you find, following your instructions.
        ```

    - Select **Schedule**. Saving takes up to half a minute.

    ![56-qw-scheduled](../img/56-qw-scheduled.png){ loading=lazy }

    *Saved: (1) the agent shows **Scheduled**, (2) **Edit Schedule** opens the same dialog if you need another
    run time, (3) the confirmation.*

    !!! tip "Schedule failed: The request failed. Try again."
        Close the message and select **Schedule** again. Check every field before you save: on the second try
        **Max runs** can come back empty, and the run time can reset to its default. In the lab test the second
        try saved.

3. Watch the wall. At your run time your tile turns **red**, then **Fix applied** (striped), then **green**,
   usually within a minute. The feed says *moved its service to hybrid key exchange*, then *re-checked: hybrid key exchange confirmed*.

    ![57-wall-pqc-states](../img/57-wall-pqc-states.png){ loading=lazy }

    *One tile through a run: (1) amber, non-compliant, with the failing fact and the audit ticket, (2) red, your agent raised a crypto alert, with its summary, (3) striped, hybrid applied and verifying, (4) green, Partial, tracked, (5) the legend at the bottom right of the wall.*

## Read the run

In **Studio → Manage → Applications → Quantum Watch → View runs**, open the run.

![58-qw-run](../img/58-qw-run.png){ loading=lazy }

*The scheduled run in **View runs**: (1) STATUS partial, with SIG-1 tracked and no "compliant", (2) the
before and after readings, each with its `measured_at` and rule id, (3) **Trigger: Schedule**. Below the
evidence the run lists the actions it took and the next step: the auditor closes the ticket. In the lab
test the run took 68 seconds, with 9 seconds from the fix to the proof.*

- [ ] STATUS **partial**, never compliant. SEVERITY matches your first reading (critical for RSA (static) or the
      RSA-1024 certificate, major for X25519).
- [ ] EVIDENCE quotes the **before** reading (what failed, with its rule id) and the **after** reading
      (`X25519MLKEM768`, `pq_hybrid: true`, `after_fix: true`), each with `measured_at`.
- [ ] If you started on the RSA-1024 profile: the after reading also shows the certificate is now **EC 256**.

## Close the ticket as the auditor

Select **Log in to Service Desk** on your seat card to open **My tickets**. The audit ticket is **Resolved**.

![59-qw-ticket-resolved](../img/59-qw-ticket-resolved.png){ loading=lazy }

*My tickets after the run: (1) the audit ticket is **Resolved**, not closed, (2) **Confirm and close** is yours
as the caller, (3) the agent's comment to the auditor in plain language, with SIG-1 tracked, (4) the internal
work note with the before and after readings and every action it took.*

- [ ] A work note per action, and one with both readings side by side.
- [ ] A comment to the auditor in plain words: key exchange is now hybrid post-quantum; the certificate signature
      stays classical until public CAs issue ML-DSA certificates, tracked under SIG-1.
- [ ] You are the caller: **Confirm and close**, or **Reopen** if the answer is not good enough.

!!! warning "Still striped after the run?"
    Open the run. If it ends with *re-check in 30 seconds* (`measured_before_fix`), the check after the fix hit a
    reading from before it. Your agent was right to stop. Schedule one more run: it does not apply the fix again,
    it measures, clears and resolves the ticket.

!!! info "What *applying the fix* really did"
    Every seat's service is one of four TLS listeners in a lab container (OpenSSL 3.5): legacy TLS 1.2 with RSA
    key exchange, TLS 1.3 with X25519, hybrid with an RSA-1024 certificate, and hybrid with an ECDSA P-256
    certificate. `apply_my_tls_profile` moved **your seat** to the last one. On a real server the same change is a
    TLS configuration change (offer the `X25519MLKEM768` group first, keep X25519 as a fallback) on an OpenSSL 3.5
    or newer stack. On Cisco gear, post-quantum key exchange for IPsec and IKEv2 is on the IOS XE and Secure
    Firewall roadmaps: check the release notes before you promise a date.

!!! success "What you just did"
    Your third agent answered an auditor with a measurement, not an opinion: it named the rule each fact breaks,
    fixed only what it owns, proved it with a new handshake, and said *partial* where *compliant* would have been
    the easy lie. Same pattern as Night Watch and WAN Watch: scope, evidence, one safe action, proof, clear.
