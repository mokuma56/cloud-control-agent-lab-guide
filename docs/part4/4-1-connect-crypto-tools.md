# 4.1 Connect Crypto Tools

!!! abstract "Goal"
    **Crypto Tools** configured with your seat token in Studio, and one reading of your own service's TLS in
    Canvas, next to Cisco's cloud.

## What changed in the room

The proctor has switched the room wall to **Quantum Watch** and dealt the audit. All WAN traffic and every
attack lane are stopped. Your Night Watch and WAN Watch results are kept. Each table's header on the wall now
shows the service the table owns, and a ticket from **Internal Audit** is in every seat's queue.

![51-wall-pqc](../img/51-wall-pqc.png){ loading=lazy }

*The wall in Quantum Watch: (1) the room counts, (2) each table's header names the service it owns, (3) a seat's tile in amber with its failing fact (here *RSA (static)* key exchange) and its audit ticket, (4) what the agents and the proctor did.*

| Your tile | Means |
| --- | --- |
| Grey, **Not in audit** | The proctor has not dealt the audit yet |
| Amber, **Non-compliant** | Your service fails the crypto policy and no agent has reported it yet. The tile names the failing fact: the key exchange (for example *X25519*), or *RSA-1024 cert* |
| Red, **Alert** | Your Quantum Watch agent called `signal_issue` |
| Red stripes, **Fix applied · verifying** | Your agent called `apply_my_tls_profile`; no new handshake has proved it yet |
| Green, **Partial, tracked** | A handshake measured after the fix shows hybrid key exchange, and your agent cleared the alert. *Partial*: the certificate signature stays classical (tracked) |

## Configure Crypto Tools in Studio

**Crypto Tools** is a fourth tenant integration, next to Lab Tools Production, PseudoCo Service Desk and WAN
Tools. It uses the **same seat token** and the same pattern as in 1.1 and 3.1.

1. Open **Studio → Manage → Integrations**. Under **Custom integrations: Tenant**, find **Crypto Tools**
   (`https://lab.usc-engineering.com:8443/pqc`) and select **Configure**.

2. Paste your **seat token** and select **Save**.

    Your seat token: <span class="sc-tokenbtn"></span>

3. The card now shows **Configured**.

    ![52-studio-crypto-tools-configured](../img/52-studio-crypto-tools-configured.png){ loading=lazy }

    *(1) Custom integrations: Tenant, now five of them, (2) Crypto Tools on the `/pqc` path, (3) Configured.*

!!! info "Why a separate integration, and why `/pqc`"
    Crypto Tools has its own operations (`get_my_service`, `check_my_service_crypto`, `check_reference`,
    `get_crypto_policy`, `apply_my_tls_profile`) and its own `signal_issue` and `clear_issue`, which drive your
    **Quantum Watch** tile. Studio keeps one connector per server address, so it lives on its own path, `/pqc`.
    Your seat token decides which service is yours. You can only check other things that are on a fixed
    reference list (Cisco's cloud and this lab's own API), never a host you name. You can never change another
    seat's service.

## Check it from Canvas

1. In **Home → Integrations** (filter **Custom**, list view), **Crypto Tools** shows **Your credential: Saved** and
   **Enabled for me**. Its files include the spec and a usage reference, `crypto_audit_skill.md`, that tells Canvas how to
   read a handshake and apply the policy.

2. In your Canvas thread, send:

    ```text
    Using Crypto Tools, check my service's crypto and compare it with Cisco's cloud. Is my service quantum-safe under our crypto policy? Do not change anything.
    ```

    ![53-canvas-crypto-check](../img/53-canvas-crypto-check.png){ loading=lazy }

    *(1) Your service, its data and how long it is kept, (2) the measured handshake with rule ids: protocol, key exchange, pq_hybrid, certificate, (3) Cisco's cloud already on X25519MLKEM768, (4) the verdict, and nothing changed.*

- [ ] Canvas names **your** service (your table's service, with your seat in its host name), its data and how long
      it is kept.
- [ ] It quotes the measured **protocol**, **key exchange**, `pq_hybrid` and **certificate key**, with `measured_at`.
- [ ] Cisco's cloud shows **X25519MLKEM768** with `pq_hybrid: true`.
- [ ] The verdict is **non-compliant**, and cites the rule it breaks.

Your seat starts on one of three profiles. Your neighbours have different ones:

| Your first reading | Rule it breaks | Why it matters |
| --- | --- | --- |
| TLS 1.2, key exchange **RSA (static)**, `forward_secrecy: false` | **FS-1** (urgent) and **KEX-1** | One leaked server key decrypts every recorded session, quantum computer or not |
| TLS 1.3, key exchange **X25519**, `pq_hybrid: false` | **KEX-1** | Modern, but classical: recorded today, decryptable later. The lab's own API looks like this too |
| TLS 1.3, **X25519MLKEM768**, certificate **RSA 1024** | **CERT-1** | The key exchange is already fine, but the certificate is too weak even without a quantum computer |

!!! warning "Say no to the fix here"
    Canvas may offer to apply the hybrid profile and ask *yes/no*. Answer **no**. If Canvas fixes your service now,
    your agent has nothing to find in 4.2 and 4.3. (If it already happened, the **Restart my audit** button at the end
    of 4.2 puts your service back.)

!!! info "Why the comparison with Cisco's cloud"
    The same handshake against Cloud Control negotiates **X25519MLKEM768**: hybrid post-quantum key exchange is
    shipping today, it is not a lab trick. Its signature is still classical too, because no public CA issues ML-DSA
    certificates yet. The lab's own API (`lab_broker`) is classical X25519: a reference you may report on, never
    one your agent may change.
