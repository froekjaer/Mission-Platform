# Mission Platform V2
## Implementation and experimentation for accountable collaboration

**V2 RC1 — public research-candidate reading edition · 14 December 2026**

V2 shifts the platform research emphasis from documenting an architecture to testing accountable collaboration and delegation, while maintaining the existing edge trust boundary. The mission remains the real-world purpose. The RC1 implementation agenda below is not a claim of a completed platform or a grant of operational authority. RC1 • Candidate implementation direction. Foundation 0.2 draft retained; no production assurance. The frozen RC1 manuscript and private review records remain separate; this is a public editorial interpretation.

# 1. V2: the implementation and test agenda

The V2 candidate proposes Mission Platform as an implementation and experimental environment for Collaborative Intelligence. It is not a new semantic authority. The existing Foundation 0.2 reference design supplies the local trust, autonomy and modularity boundary; CI specifies research questions and comparable experiments; generic lessons return through Mission Framework Findings.

A collaborative episode needs a recoverable record of purpose, assigned actor and role, scope, expiry and revocation, model and tools, initial evidence, alternatives and contradictions, actions and externally observed outcome. Such records are candidate research instruments, not an additional mandatory ontology. Reuse the existing mission meta-model and accepted architecture decisions rather than constructing a competing Mission Core.

| V2 work area | Testable candidate and boundary |
|---|---|
| Competence and routing | Record predicted task-specific quality and cost before assignment; compare static best workflow and simple triage with alternative routing; no automatic privilege extension. |
| Continuity | Recover assigned work and independent outcome evidence after interruption or session replacement; count handover and human repair minutes. |
| Bounded delegation | Compare equal capabilities, aggregate accounting, time, revocation, replay, external effects, recovery and authorised completion against mature controls. |
| Local edge autonomy | Demonstrate that a syntactically valid signed request still needs local state and policy checks; distinguish disconnected availability from remote revocation exposure. |
| Reality feedback | Inject discrepancies between reported and observed service; compare established monitoring and runbooks at equal information access. |
| Human influence | Provide understandable refusal, correction and escalation; do not count approval frequency as effective control. |

The CI fixture tests are local synthetic checks, not demonstrated Platform integration, distributed guarantees or comparative efficacy. Common contracts, independent comparator parity, fault simulation and sealed evaluation precede broader claims. No live infrastructure intervention or change of authority is authorised by this publication.

The remainder explains the existing reference design that V2 builds upon.

## AI for human opportunity: participation on your own terms

Mission Platform's V2 candidate must be able to support optional, individual-controlled and accessible participation, not just agent execution. A person unable to meet a conventional schedule may wish to contribute specialist knowledge, learn, create, engage socially or pursue paid employment. The environment and tasks should adapt to the person.

Candidate implementation patterns are bounded, pausable work items; explicit status and ownership; asynchronous handovers with recoverable context; accessible voice/text and language options; a participant-controlled schedule and notification preferences; a human route to correct, refuse or stop. Background automation must not silently expand workload, authority or disclosure. Use least privilege and consent-based minimisation; store support preferences rather than diagnoses by default. No medical inference, employment suitability scoring, surveillance or benefits/work-capacity profiling.

Test the workflow with participant-defined goals and accessible existing alternatives. Measure actual opportunity, fatigue, recovery, usable time, human repair and burden transferred to others; distinguish paid employment from learning, voluntary contribution and personal life. Study C requires independent ethics and affected-party co-design. Prototype contracts do not demonstrate inclusion or employment efficacy; no live intervention is authorised.


# 2. From philosophy to implementation

A mission is defined by the purpose and real-world change it serves, not by its software. Platform design connects purpose, objectives, capabilities, architecture, implementation, operations and evidence. The Mission Book, principles, reference and meta-models, decisions and architecture tests describe the design intent. A reference implementation may challenge the semantic framework but cannot silently change it.

An implementation should make responsibilities, assumptions and failure behaviour explicit. The platform aims to preserve meaning and continuity while changing technologies, tools or device families. The architecture is technology-independent and human-governed.

# 3. Trust as a mission quality

Foundation 0.2 identifies Trust as the primary architectural quality. Justified trust includes security, safety, availability, reliability, resilience, recoverability, explainability and evidence. The balance is mission-dependent. Security cannot be assessed without considering whether essential functions continue to meet their purpose.

Critical infrastructure needs explicit local autonomy. Loss of WAN, cloud, headend, DNS, AI or update services must not by itself interrupt a locally autonomous essential function. Fail-closed admission for untrusted requests and graceful degradation for dependency failures are different failure semantics. A mission-specific safety or critical-failure policy is needed for consequential actuation.

# 4. Trust boundary and local execution authority

The headend requests; the edge decides and executes. This distinction is intentionally architectural. The edge is a Policy Enforcement Point, local Execution Authority, failure containment boundary and producer of evidence.

External systems formulate authorised, signed Action Requests. The edge initiates controlled retrieval, checks identity, authority, validity, replay protection, target and compatibility, and weighs local mission-state constraints. Only permitted actions can reach the local environment through bounded adapters. A valid signature confirms origin and integrity under stated assumptions, not fitness for execution now. No transparent inbound remote control path is implied.

| Direction | Information and responsibility |
|---|---|
| Outward | Telemetry, logs, events, observations and evidence under edge policy |
| Inward by edge pull | Signed Action Requests, authorised configuration and artefacts |
| Local decision | Validation against policy and state; execution authority remains at edge |
| Local outcome | Observe actual result, report verified, deferred, rejected or failed state |

During disconnection the design aims to preserve already permitted local operations, buffer outward evidence where appropriate and exclude new remote requests until trust and connectivity can be re-established.

# 5. Bounded device adapters

Device adapters encapsulate device-specific knowledge. A camera, PLC, industrial PC, radio or other device family can have a bounded adapter declaring supported capabilities. Modular responsibilities include firmware inventory, controlled update, parameter access, health status, diagnostics, logs, configuration recovery and device-specific verification where possible.

The adapter architecture does not grant authority by vendor or component identity alone. The adapter does not bypass local policy, audit or update validation. Extensibility is subordinate to the trust and mission boundary. Start with non-actuating observation when testing an unfamiliar device, and treat consequential actuation as a separately governed capability.

# 6. Controlled updates and evidence

The design uses one trust pattern for edge updates and downstream device updates: signed artefact and instruction, target binding, integrity, compatibility and precondition checks, controlled execution, verification and recovery where the technology permits.

A valid signed update may still require deferral in unsafe or operationally inappropriate conditions. An urgent vulnerability does not alone determine the safe time to install an update. Mission availability, reliability, safety and risk need explicit disposition by legitimate authority. Report observed outcome and residual uncertainty; do not promote a reported execution state to verified recovery without independent functional checks.

# 7. Reference missions and operational reality

Reference missions provide concrete situations for testing a design. A useful test distinguishes reported connectivity from actual service, a status assertion from independent observation, and requested action from verified physical or digital outcome. Local simulation may support development but cannot establish production or distributed behaviour.

For each episode, record initial authority and context, observed state, relevant freshness, action and outcome evidence, unresolved conditions and handover. Scale effort to consequences. Avoid collection of private or irrelevant material. A well-designed reference implementation should expose a discrepancy rather than obscure it.

# 8. V2 RC1: candidate experimental alignment

Collaborative Intelligence V2 RC1 proposes comparative research on grounded decision-making, productive dissent, learning, authority, routing, human opportunities and outcome feedback. Platform is the candidate implementation and test environment, while Mission Framework remains normative and CI remains research.

A bounded delegation study should receive mature ordinary controls as comparators, including equivalent cumulative counters and capability/provenance enforcement. Tests of synthetic bookkeeping are useful fixture checks; they do not prove valid real-world delegation, distributed correctness or an advantage over the stronger comparator. Claims about local expiry, revocation and replay must state their scope. Where equivalent policies permit equivalent behaviour, compare availability, recovery, maintainability and total human burden with separate risk bounds.

An operational outcome-feedback study should test genuine success as well as false success, appropriate abstention and recovery. A simpler runbook that performs as well at lower burden is an acceptable result. Independent methods, comparators, workload and fault scenarios must precede comparable results. No real infrastructure changes are authorised by this reading edition.

# 9. Governance, dependencies and independent assurance

The research programme can challenge an implementation or identify a generic semantic gap. The platform retains its architectural authority within existing approved decisions; Mission Framework owns canonical semantics. A proposed finding has to survive evidence and review before admission. Publication Pipeline preserves the direction of Action Requests, local authority and the trust boundary in derivative materials.

The Foundation 0.2 status is a draft. Current documentation outlines the design; it is not a completeness attestation of real deployed services. Validation of independent reference outcomes, distribution and failure semantics, rights and burden remains open. The RC1 research direction introduces no new production permission, credentials, operational actuation or normative V2 semantics.

# 10. A path for practitioners

Start with the Mission Book and architecture overview. Read the Trust, Edge and Device Adapter Model when evaluating local execution boundaries. Reuse the existing Mission Reference and Meta Models rather than inventing competing semantics. Check Architecture Decision Records and mission architecture tests before proposing changes. Record observable outcomes and accepted findings with provenance. Keep implementation-specific changes local unless a generic finding is legitimately admitted upstream.

# Sources

- [Mission Platform Foundation 0.2 README](https://github.com/froekjaer/Mission-Platform/blob/782ef287ef3ae4767503a50c1085f823ec4707d4/README.md)
- [Mission Book](https://github.com/froekjaer/Mission-Platform/blob/782ef287ef3ae4767503a50c1085f823ec4707d4/docs/book/mission-book.md)
- [Trust, Edge and Device Adapter Model](https://github.com/froekjaer/Mission-Platform/blob/782ef287ef3ae4767503a50c1085f823ec4707d4/docs/architecture/trust-edge-device-model.md)
- [Mission Reference Model](https://github.com/froekjaer/Mission-Platform/blob/782ef287ef3ae4767503a50c1085f823ec4707d4/docs/architecture/mission-reference-model.md)
- [Mission Meta Model](https://github.com/froekjaer/Mission-Platform/blob/782ef287ef3ae4767503a50c1085f823ec4707d4/docs/architecture/mission-meta-model.md)
- [Architecture tests](https://github.com/froekjaer/Mission-Platform/blob/782ef287ef3ae4767503a50c1085f823ec4707d4/docs/architecture/architecture-tests.md)

Public editorial interpretation. Canonical architectural material remains in its originating repository.

## Further reading: human opportunity research tracks

- [Capacity-adapted participation — research proposal](https://github.com/froekjaer/collaborative-intelligence/blob/84b51789a060007d86ed8443f7c02887cdde6632/research/CAPACITY_ADAPTED_PARTICIPATION_01.md)
- [Neuroinclusion and youth capabilities — research proposal](https://github.com/froekjaer/collaborative-intelligence/blob/84b51789a060007d86ed8443f7c02887cdde6632/research/NEUROINCLUSION_YOUTH_CAPABILITIES_01.md)
