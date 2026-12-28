# Part 4: Quantum Watch, an agent for the crypto audit

**Incident 4: the auditor calls.** The branch is fast again. Now the proctor switches the room to **Quantum
Watch**, and a ticket from **PseudoCo Internal Audit** lands in your queue: *is your customer-facing service
quantum-safe?*

The threat is called **harvest now, decrypt later**. Anyone can record encrypted traffic today and keep it.
If the key exchange is classical (RSA, or elliptic curves such as X25519), a large enough quantum computer
will be able to decrypt that recording later. Payment and customer data kept for ten years has to be
protected **now**. The answer that exists today is a **hybrid post-quantum key exchange**:
**X25519MLKEM768**, which combines classical X25519 with **ML-KEM** (NIST FIPS 203). Cisco Cloud Control
already negotiates it.

Each table owns one customer-facing service (*PseudoCo Payments API* at table 1, *Customer Portal* at table 2,
and so on), and each seat audits its own copy of it. Every seat starts with a finding. You build a **third agent** with the same pattern as Parts 2 and 3: scope first,
evidence from a live measurement, one safe action on your own service, and proof before it clears the alert.
The evidence is a real **TLS handshake** against your service. The action is to move your service to the
hybrid profile. The proof is a new handshake that shows `pq_hybrid: true`.

!!! info "The honest end state is *Partial*"
    No public certificate authority issues post-quantum (**ML-DSA**, FIPS 204) certificates yet. So even after
    the fix, your service's certificate signature stays classical. Your agent must say **Partial, tracked**,
    never *Compliant*. That is the answer customers need to hear today: safe from harvest-now traffic
    decryption, not yet post-quantum end to end.

| Module | Min | You finish with |
| --- | --- | --- |
| [4.1 Connect Crypto Tools](4-1-connect-crypto-tools.md) | 10 | Crypto Tools configured with your seat token; your service's first handshake reading next to Cisco's cloud |
| [4.2 Shape and test the Quantum Watch agent](4-2-shape-test.md) | 15 | A third agent: description, three tests passed, Schedule unlocked |
| [4.3 Run it on the auditor's ticket](4-3-run-audit.md) | 10 | Your tile goes amber, red, *Fix applied* (striped), then green; the audit ticket resolved with before and after evidence |

```mermaid
sequenceDiagram
  autonumber
  participant A as Your Quantum Watch agent
  participant C as Crypto Tools
  participant S as Your service (TLS)
  participant D as PseudoCo Service Desk
  A->>C: get_my_service, get_crypto_policy
  C-->>A: my one service, policy SEC-CRYPTO-07
  A->>C: check_my_service_crypto
  C->>S: live TLS handshake
  S-->>A: TLS 1.3, X25519, pq_hybrid false
  A->>C: signal_issue
  Note over C: your tile turns red on the room wall
  A->>C: apply_my_tls_profile hybrid (my service only)
  Note over C: your tile shows Fix applied, verifying
  A->>C: check_my_service_crypto again
  C->>S: new handshake
  S-->>A: X25519MLKEM768, pq_hybrid true
  A->>C: clear_issue
  A->>D: before/after notes, comment to the auditor, resolved
  Note over C: your tile turns green: Partial, tracked
```

Nothing real changes in this part. Your service is one of four TLS listeners in a lab container. "Applying the
fix" points **your** seat at the hybrid listener; nobody else's service, and no Cisco device, is touched.
