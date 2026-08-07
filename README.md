# Multi-Cloud Virtual Desktop Infrastructure

*An architecture for vendor independence and operational resilience*

## Why this exists

In 2024–2025, VMware customers discovered what vendor concentration costs: documented post-acquisition licence increases from 150% to 800–1,500%, with AT&T quoted 1,050% in litigation, and minimum purchases raised from 16 to 72 cores. None of it required the product to change — only that customers had nowhere to go.

This paper describes an architecture that gives enterprise VDI somewhere to go: desktops as ephemeral commodity compute, user state fully decoupled and portable, workloads distributable across Azure, AWS, Google Cloud, and on-premises capacity — with rehearsed evacuation of any one platform as a first-class capability. When the renewal quote arrives, the option to leave is real, and both parties know it.

## What's genuinely new here — and what isn't

Commercial multi-cloud brokers already exist (Citrix DaaS, Workspot, Dizzion Frame), and state decoupling is standard practice (Microsoft FSLogix). The paper says so, and positions on the two gaps the searches behind it found open:

1. **A vendor-neutral, open-source broker.** Every commercial broker is itself a vendor — orchestrating three clouds through one proprietary control plane relocates the lock-in rather than removing it. No community-governed cross-cloud desktop broker was found to exist. The paper proposes that project.
2. **User-bound state encryption.** Today's profile-container encryption attaches keys to storage accounts, not people. Binding encryption keys to the *user*, held in the organisation's identity infrastructure, makes every platform interchangeable ciphertext hosting — protected at rest and at exit. The paper states the honest limit too: it does not protect data in use against a session-host administrator.

## The six principles

Compute ephemerality · state portability · user-bound encryption (precisely bounded) · platform agnosticism · osmotic rebalancing (gradual, through natural logout cycles) · compliance boundary enforcement.

## Honest constraints

Warm multi-platform capacity costs more than committed-use discounts on one cloud; egress fees make evacuation measurably expensive; desktop licensing asymmetries may favour one vendor's cloud; latency-aware placement must outrank cost optimisation or users will feel every keystroke; and operating three platforms trades vendor risk for execution risk. An evacuation never rehearsed should be assumed not to work.

## Documentation

See [`MultiCloud_VDI_v2.0.pdf`](MultiCloud_VDI_v2.0.pdf) for the full paper.

## Contributing

The neutral broker is a community project waiting for a community: platform engineers, identity architects, procurement specialists, and VDI operators who know what survives a Monday morning login storm. Criticism welcome.

## License

MIT License — see [LICENSE](LICENSE).

## Contact

Aaron Garcia
aaron@garcia.ltd
