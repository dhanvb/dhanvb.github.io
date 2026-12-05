---
title: "Designing a Governed Enterprise Network Platform: Beyond Ingress and Network Policies"
date: 2026-12-05
permalink: /posts/designing-a-governed-enterprise-network-platform/
categories:
  - Platform Engineering
  - Architecture
tags:
  - Enterprise Architecture
  - Platform Engineering
  - Kubernetes
  - Container Networking
  - Network Governance
  - Network Security
  - Network Policy
  - Multi-Tenancy
  - Zero Trust
  - DevSecOps
  - JSON Schema
  - Python
excerpt: "Designing an enterprise network architecture that separates application connectivity intent, independent authorization, default-deny enforcement, service discovery, tenant isolation and effective network verification."
---

## 1. Introduction: A Running Workload Does Not Mean a Securely Connected Application

Consider an enterprise application that has successfully completed its onboarding, capacity assessment, software delivery and runtime admission processes.

The application has an accountable owner.

Its resource requirements have been declared.

Its intended release artifact has been identified.

Its runtime configuration satisfies the applicable reference policy.

The workload is now ready to execute within the platform.

However, an important security question remains unanswered.

**With whom should this application be permitted to communicate?**

Should it be able to access every other service running within the same infrastructure?

Should an application in the development environment be permitted to communicate directly with production services?

Should every workload have unrestricted outbound internet connectivity?

Should an application be publicly accessible simply because an ingress controller can expose it?

Should workloads trust other workloads merely because they reside within the same network?

These questions cannot be answered by successful workload deployment alone.

They require an independent network governance architecture.

This is the engineering problem I explored in the seventh architecture milestone of my [Enterprise Platform Reference Architecture project]({{ '/projects/enterprise-platform-reference-architecture/' | relative_url }}).

The objective is to establish a technology-independent architecture for governing application connectivity, network exposure, dependency access, tenant isolation and effective traffic verification.

---

## 2. The Problem with Starting Directly with Network Policies

Enterprise container networking discussions frequently begin with implementation technologies.

For example:

- Kubernetes networking.
- Container Network Interface implementations.
- Calico.
- Cilium.
- Ingress controllers.
- API gateways.
- Service meshes.
- Network firewalls.
- Load balancers.

These are important implementation mechanisms.

However, selecting a network policy engine does not independently establish a network governance architecture.

Before selecting products, the enterprise must determine:

- Which network communication is required?
- Who owns the connectivity requirements?
- Who is authorized to approve network access?
- Which isolation boundaries must be maintained?
- Which application dependencies are permitted?
- How should public exposure be governed?
- How should outbound connectivity be restricted?
- How are network policy changes reviewed and audited?
- How can the platform verify that effective connectivity matches authorized intent?

The fundamental requirement is not to install a particular networking product.

It is to establish a controlled, attributable and independently verifiable network communication model.

This continues the primary design principle established throughout the architecture series:

**Define the capability before selecting the product.**

---

## 3. Relationship to the Previous Architecture Milestones

A07 extends the architectural responsibilities established in the earlier milestones.

| Milestone | Architectural Responsibility |
|---|---|
| A01 | Define enterprise platform context and long-term design principles |
| A02 | Establish platform capabilities and technology evaluation criteria |
| A03 | Define application identity, ownership and declared requirements |
| A04 | Establish resource entitlement and capacity eligibility |
| A05 | Establish immutable release identity and promotion governance |
| A06 | Establish runtime admission, execution and placement governance |
| A07 | Establish network connectivity and traffic governance |

Each milestone addresses a separate architectural responsibility.

An eligible application declaration does not establish capacity commitment.

An eligible software release does not establish runtime admission.

An eligible runtime workload does not establish authorized application connectivity.

Similarly, an eligible network connectivity assessment does not establish that traffic restrictions are actually enforced.

The platform must establish and verify these responsibilities independently.

---

## 4. Defining the Enterprise Network Governance Problem

A modern enterprise application platform may contain:

- Multiple application teams.
- Shared runtime infrastructure.
- Dedicated workload environments.
- Development, staging and production environments.
- Internal business applications.
- Publicly accessible applications.
- Shared platform services.
- External service dependencies.
- Sensitive and regulated workloads.

These workloads require connectivity to perform their intended functions.

However, excessive connectivity increases the potential impact of application compromise, configuration mistakes and unauthorized access.

Consider a compromised application running inside a shared runtime environment.

If the network permits unrestricted communication, the compromised workload may be able to:

- Connect to unrelated application services.
- Reach another team's database.
- Access internal administrative endpoints.
- Communicate with workloads in other environments.
- Contact unauthorized external destinations.
- Attempt to impersonate legitimate dependencies.
- Transfer data outside approved communication boundaries.

The architecture must therefore address not only how connectivity is provided, but also how unnecessary connectivity is prevented.

---

## 5. Architectural Objectives

The proposed network platform must support:

1. Explicit application connectivity declarations.
2. Independent network policy assessment.
3. Governed application ingress.
4. Governed application egress.
5. Controlled east-west communication.
6. Controlled north-south communication.
7. Tenant and environment isolation.
8. Governed DNS and service discovery.
9. Applicable transport security.
10. Trusted network policy authorization.
11. Independently verified network enforcement.
12. Network policy reconciliation and lifecycle management.
13. Operational visibility and auditability.

These are architectural responsibilities rather than product-specific features.

The implementation mechanisms may change over the platform's operating lifecycle.

---

## 6. Network Traffic Classification

An enterprise network architecture must distinguish between different categories of application traffic.

### North-South Traffic

North-south traffic represents communication entering or leaving a governed runtime environment.

Examples include:

- External clients accessing an application gateway.
- Internal enterprise clients accessing a workload.
- Applications contacting approved external APIs.
- Applications connecting to external infrastructure services.

North-south traffic may require controlled gateways, routing, filtering, authentication and inspection.

### East-West Traffic

East-west traffic represents communication between applications and services within or across runtime environments.

Examples include:

- An order management service communicating with an inventory service.
- An application communicating with its database.
- A frontend communicating with a backend service.
- A workload accessing an approved shared platform service.

East-west traffic must not be implicitly trusted simply because it remains inside the enterprise infrastructure.

### Platform Traffic

Applications also require communication with selected shared platform services.

Examples include:

- DNS resolvers.
- Telemetry collectors.
- Approved identity services.
- Secret delivery mechanisms.
- Authorized operational endpoints.

Platform traffic requires governance and dependency management just as application traffic does.

---

## 7. Network Reachability Is Not Authorization

One of the most important architectural distinctions is the difference between reachability and authorization.

A network route may exist between two workloads.

A destination service may be discoverable through DNS.

A TCP connection may succeed.

None of these observations independently establishes that the caller is authorized to perform business operations on the destination application.

| Security Concern | Responsibility |
|---|---|
| Network reachability | Establishes whether communication is technically possible |
| Network authorization | Establishes whether a communication path is permitted |
| Transport security | Protects applicable data in transit |
| Workload authentication | Establishes the identity of the communicating workload |
| Application authorization | Determines whether the authenticated caller may perform an operation |

These responsibilities complement one another.

Network restrictions reduce unnecessary communication paths.

Authentication and application authorization establish separate security boundaries.

Network access must not be treated as a substitute for application-level authorization.

---

## 8. Architectural Decision 1: Explicit Default-Deny Connectivity

The first architectural decision addresses the default communication behavior of application workloads.

Three alternatives were considered.

| Alternative | Architectural Trade-off |
|---|---|
| Allow connectivity by default | Simple initial onboarding but excessive implicit trust and larger potential blast radius |
| Network segmentation only | Useful coarse-grained separation but potentially insufficient application-level granularity |
| Explicit default-deny connectivity | Greater dependency visibility and reduced communication exposure, with additional governance complexity |

The selected reference architecture adopts explicit default-deny application connectivity.

Application teams must declare their required communication flows.

The platform must independently assess whether those flows are permitted.

Connectivity that has not been independently authorized must not be introduced as an implicit fallback.

This does not mean that every packet requires a manual approval.

It means that the platform must establish approved communication intent and implement the necessary enforcement controls.

The decision also introduces operational responsibilities.

Incorrect or incomplete dependency declarations can disrupt legitimate application communication.

The platform therefore requires:

- Accurate dependency information.
- Controlled policy changes.
- Connectivity verification.
- Appropriate diagnostic capabilities.
- Accountable exception handling.

This decision is documented in:

[ADR-012: Explicit Default-Deny Network Connectivity](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/docs/adr/ADR-012-default-deny-connectivity.md)

---

## 9. Governed Application Ingress

Application exposure is already represented in the A03 onboarding declaration.

However, declaring an application as internal or public does not independently establish its actual network exposure.

The implementation must determine:

- Which gateway may expose the application?
- Which clients may reach the gateway?
- Which application listener is permitted?
- Which hostname or route is authorized?
- Where should transport protection terminate?
- Whether transport protection must continue beyond the gateway?
- Which applicable authentication and authorization controls are required?

Public application exposure introduces additional security and operational considerations.

A public-facing application may require independently verified routing, certificate management, external access controls and application security requirements.

The A07 executable reference demonstrator deliberately supports internal application exposure only.

Public exposure is denied rather than implicitly enabled.

This is a limitation of the reference evaluator, not a restriction imposed on the entire enterprise architecture.

A future implementation can support public exposure through independently authorized and verified mechanisms.

---

## 10. Governed Application Egress

Outbound connectivity is frequently underestimated in application platform design.

An application may legitimately require access to:

- Internal application dependencies.
- Databases.
- DNS resolvers.
- Identity providers.
- Approved external APIs.
- Object storage.
- Telemetry services.

However, outbound connectivity should not automatically include unrestricted access to every reachable destination.

For example, permitting all outbound traffic on TCP port 443 does not establish that an application may communicate only with its approved dependencies.

The port identifies a transport listener.

It does not identify an authorized service.

The proposed architecture associates outbound connectivity with explicitly identified logical peers, transport protocols and destination ports.

Potential implementation mechanisms include:

- Network policy enforcement.
- Controlled egress gateways.
- Approved application proxies.
- Service-aware network controls.
- Destination-specific firewall policies.
- DNS security mechanisms.

The appropriate implementation depends on the workload requirements and enforceable security boundaries.

The offline A07 evaluator checks logical dependency declarations against a supplied reference allowlist.

It does not resolve external destinations or implement packet filtering.

---

## 11. Tenant and Environment Isolation

A shared application platform must establish distinct isolation boundaries.

An application team should not automatically receive connectivity to other application teams merely because their workloads use the same infrastructure.

Similarly, development, staging and production environments must not be treated as one unrestricted communication domain.

The proposed architecture distinguishes between:

| Boundary | Architectural Purpose |
|---|---|
| Application | Restrict communication to approved application dependencies |
| Team or tenant | Prevent unauthorized communication across ownership boundaries |
| Environment | Govern communication between development, staging and production |
| Infrastructure | Establish appropriate network and execution separation |
| Administrative | Restrict modification of network policy and enforcement configuration |

These boundaries may require multiple complementary implementation mechanisms.

A namespace, network segment or service mesh should not independently be interpreted as proof of comprehensive tenant isolation.

The A07 evaluator checks selected application, team, environment and workload scope consistency.

Actual tenant isolation must be established through effective implementation controls and independently verified traffic tests.

---

## 12. DNS and Service Discovery

Service discovery allows an application to determine where a required service can be reached.

DNS is one of the mechanisms commonly used to provide this capability.

However, successful name resolution must not independently establish communication authorization.

An application may resolve the name of a service without being authorized to connect to it.

The production design must therefore consider:

- Approved DNS resolvers.
- Resolver availability and failure handling.
- Unauthorized resolver access.
- Service identity integrity.
- DNS-based data exfiltration.
- Unauthorized endpoint changes.
- Service discovery lifecycle management.

The A07 reference policy includes explicitly declared DNS connectivity over TCP and UDP port 53.

The evaluator checks whether these required connectivity declarations are present.

It does not establish DNS availability, resolver authenticity or actual DNS security.

Those properties require separate implementation and operational evidence.

---

## 13. Transport Security and Workload Identity

Network filtering and transport security address different security concerns.

A permitted connection may still require independently enforced encryption and authentication.

Potential implementation approaches include:

- TLS termination at an approved gateway.
- TLS re-encryption between gateway and application.
- End-to-end TLS.
- Mutual TLS between authenticated workloads.
- Centrally governed certificate issuance and rotation.

The required mechanism must be determined by the application's risk classification, applicable security policy and operational requirements.

Certificate lifecycle management must also consider issuance, renewal, expiration, revocation and failure handling.

A valid certificate does not independently establish that the authenticated caller is authorized to perform every application operation.

A07 establishes these concerns as architectural responsibilities.

The offline evaluator does not inspect certificates, TLS handshakes, cryptographic settings or authenticated workload identities.

Transport and identity enforcement will be addressed during the implementation series.

---

## 14. Reference Application and Connectivity Requirements

To maintain continuity across the reference architecture, A07 extends the existing orders-api application introduced in the earlier milestones.

The reference application operates within the production environment and declares internal application exposure on TCP port 8080.

A07 introduces an illustrative set of communication requirements.

| Direction | Logical Peer | Protocol | Destination Port | Required |
|---|---|---|---:|---|
| Ingress | internal-gateway | TCP | 8080 | Yes |
| Egress | platform-dns | UDP | 53 | Yes |
| Egress | platform-dns | TCP | 53 | Yes |
| Egress | inventory-api | TCP | 443 | No |

These peer identifiers represent illustrative logical destinations.

They are not verified network addresses or authenticated workload identities.

The inventory service is an example application dependency used to demonstrate destination-specific egress governance.

The distinction between permitted and required connectivity is intentional.

An application may be authorized to declare a particular dependency without being required to use it.

Conversely, the applicable policy may require certain platform connectivity declarations.

---

## 15. Logical Network Architecture

![Enterprise Network Governance Architecture]({{ '/assets/images/a07-network-governance.svg' | relative_url }})

The architecture separates the offline reference assessment from the proposed production control plane and network data plane.

The logical components establish independent responsibilities for:

| Component | Responsibility |
|---|---|
| Connectivity Contract Interface | Accept versioned application connectivity requests |
| Network Policy Authority | Maintain applicable approved network policies |
| Endpoint Catalog | Resolve approved logical peer identifiers |
| Network Policy Evaluator | Assess requested connectivity against supplied policy |
| Authorization Service | Authenticate and authorize exact network changes |
| Policy Translator | Translate authorized intent into implementation-specific configuration |
| Enforcement Engine | Enforce effective network restrictions |
| Ingress Gateway | Provide controlled inbound application access |
| Egress Gateway | Govern applicable outbound connectivity |
| Connectivity Verifier | Verify approved and prohibited communication paths |
| Reconciliation Engine | Detect and address unauthorized policy drift |
| Audit Service | Record attributable governance and operational evidence |

These are logical architectural responsibilities.

They do not necessarily require twelve independent products.

Multiple responsibilities may be implemented by a single component when doing so satisfies the applicable requirements and trust boundaries.

The diagram represents proposed architectural behavior, not observations from a deployed production network.

The editable Graphviz source is available in the architecture repository.

[Architecture Diagram Source](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/docs/assets/diagrams/src/08-network-governance.dot)

---

## 16. Architectural Decision 2: Separate Intent, Enforcement and Verification

The second architectural decision addresses the relationship between declared network configuration and effective network security.

A submitted policy may appear correct.

The platform may successfully generate an implementation-specific configuration.

The configuration may be accepted by a runtime API.

However, none of these events independently proves that the intended restrictions are effective.

Enforcement may be incomplete because of:

- Unsupported enforcement features.
- Incorrect peer selection.
- Overlapping policy rules.
- Configuration propagation failures.
- Incorrect endpoint mappings.
- Alternative communication paths.
- Unauthorized administrative changes.
- Enforcement component failure.

Three approaches were considered.

| Alternative | Architectural Limitation |
|---|---|
| Trust declared configuration | Does not independently establish effective traffic restrictions |
| Verify connectivity without authoritative intent | Establishes observations without determining whether they are authorized |
| Separate governance, enforcement and verification | Provides stronger assurance but introduces additional engineering responsibilities |

The selected approach maintains separate responsibilities for:

1. Connectivity declaration.
2. Policy assessment.
3. Authenticated authorization.
4. Enforcement configuration.
5. Effective connectivity verification.
6. Continuous reconciliation.

The production platform must establish both expected reachability and prohibited reachability.

Testing only successful connections is insufficient to demonstrate isolation.

This decision is documented in:

[ADR-013: Separate Network Intent, Enforcement and Verification](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/docs/adr/ADR-013-network-enforcement-and-verification.md)

---

## 17. Defining Machine-Readable Network Contracts

A07 introduces three versioned JSON Schema contracts.

### NetworkConnectivity

The NetworkConnectivity contract describes the connectivity requested by an application workload.

It captures:

- Application identifier.
- Owning team identifier.
- Target environment.
- Runtime workload identifier.
- Application declaration digest.
- Runtime workload digest.
- Referenced network policy version.
- Requested exposure.
- Requested network flows.

An individual flow is represented using four properties.

```json
{
  "direction": "egress",
  "peer": "inventory-api",
  "protocol": "TCP",
  "destinationPort": 443
}
```

The logical peer is deliberately separated from a specific IP address or implementation technology.

The production implementation must resolve the identifier through an authoritative endpoint source.

[NetworkConnectivity Schema](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/contracts/network/connectivity.schema.json)

### NetworkPolicy

The NetworkPolicy contract defines the supplied reference policy against which requested connectivity is assessed.

It captures:

- Policy version.
- Application and workload scope.
- Default policy action.
- Explicitly permitted connectivity rules.
- Whether a permitted flow is required.

For example:

```json
{
  "flow": {
    "direction": "egress",
    "peer": "platform-dns",
    "protocol": "UDP",
    "destinationPort": 53
  },
  "required": true
}
```

The default action is defined as deny.

A policy that attempts to replace the default action with allow does not satisfy the reference policy schema.

[NetworkPolicy Schema](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/contracts/network/policy.schema.json)

### NetworkDecision

The NetworkDecision contract records the outcome of the offline connectivity assessment.

It captures:

- Evaluation type.
- Application and workload scope.
- Network policy version.
- Evaluated input document digests.
- Upstream runtime advisory outcome.
- Network advisory outcome.
- Machine-readable denial reasons.

The evaluation type is explicitly defined as advisory.

An eligible decision must not contain denial reasons.

A denied decision must contain at least one denial reason.

The contract intentionally contains no production authorization field.

[NetworkDecision Schema](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/contracts/network/decision.schema.json)

---

## 18. Implementing the Offline Network Policy Evaluator

The A07 reference evaluator uses Python and JSON Schema to demonstrate selected network governance rules.

The evaluator reuses the earlier architecture contracts instead of treating network governance as an unrelated implementation.

It consumes:

- The A03 application declaration.
- The A05 promotion request.
- The A06 runtime workload.
- The A06 runtime policy.
- The A07 connectivity request.
- The A07 network policy.

The evaluator recomputes the A06 advisory runtime assessment.

It does not simply trust an externally supplied eligible runtime decision.

The logical evaluation sequence is:

```text
Load upstream application and runtime documents
        |
Validate network connectivity contract
        |
Validate reference network policy
        |
Recompute A06 runtime assessment
        |
Evaluate application and workload scope
        |
Evaluate document digest bindings
        |
Evaluate network policy version
        |
Evaluate exposure and ingress listener
        |
Evaluate requested connectivity
        |
Evaluate mandatory connectivity declarations
        |
Generate advisory network decision
        |
Validate decision schema
```

An eligible runtime assessment is one condition for an eligible network assessment.

However, it remains advisory.

Neither the A06 nor A07 evaluator establishes authenticated production deployment authorization.

[Python Network Policy Evaluator](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/contracts/network/evaluate.py)

---

## 19. Exact Connectivity Matching

The reference evaluator represents every requested communication flow as an exact-match tuple.

```python
(
    "egress",
    "inventory-api",
    "TCP",
    443,
)
```

The evaluator compares requested flows against the supplied permitted flows.

The fundamental policy operation is:

```python
unapproved_flows = requested_flows - allowed_flows
```

A non-empty result means that one or more requested flows are absent from the applicable reference allowlist.

The evaluator also checks whether all required flows are present.

```python
missing_required_flows = required_flows - requested_flows
```

A non-empty result means that one or more required connectivity declarations are missing.

Both conditions cause denial.

The model deliberately excludes wildcard matching, arbitrary CIDR matching and dynamic endpoint resolution.

Keeping the reference model small makes its selected policy behavior easier to review and test.

This is not intended to be a complete production network policy language.

---

## 20. Positive and Negative Policy Assessment Scenarios

The reference policy supports both positive and negative assessment scenarios.

| Scenario | Expected Advisory Result |
|---|---|
| Approved gateway accessing the declared application listener | Eligible |
| Required DNS connectivity declared | Eligible |
| Approved inventory service dependency | Eligible |
| Optional inventory dependency omitted | Eligible |
| Unapproved service requested on TCP 443 | Denied |
| Unapproved ingress gateway requested | Denied |
| Application ingress requested on TCP 22 | Denied |
| Required DNS declaration omitted | Denied |
| Public application exposure requested | Denied |
| Network policy associated with another team | Denied |
| Connectivity request associated with another environment | Denied |
| Runtime workload digest mismatch | Denied |
| Network policy version mismatch | Denied |
| Upstream runtime assessment denied | Denied |
| Wildcard peer identifier | Invalid input |
| Invalid destination port | Invalid input |

These scenarios assess selected properties of the supplied contracts.

They do not establish whether actual network connections are permitted or denied within Kubernetes or another runtime platform.

---

## 21. Advisory Decision and Denial Reasons

A reference request satisfying the selected network policy requirements produces an eligible advisory outcome.

The following is an abbreviated representation:

```json
{
  "evaluationKind": "advisory",
  "runtimeOutcome": "eligible",
  "outcome": "eligible",
  "reasons": []
}
```

Consider a request that also includes an unapproved outbound destination.

```json
{
  "direction": "egress",
  "peer": "unapproved-service",
  "protocol": "TCP",
  "destinationPort": 443
}
```

The expected advisory decision becomes:

```json
{
  "evaluationKind": "advisory",
  "runtimeOutcome": "eligible",
  "outcome": "denied",
  "reasons": [
    "FLOW_NOT_ALLOWED"
  ]
}
```

The full decision document additionally contains policy and input identity information.

Selected denial reason codes include:

| Reason Code | Meaning |
|---|---|
| REQUEST_SCOPE_MISMATCH | Requested connectivity belongs to an unexpected application or workload scope |
| POLICY_SCOPE_MISMATCH | Supplied policy belongs to an unexpected scope |
| ONBOARDING_DIGEST_MISMATCH | Application declaration binding failed |
| WORKLOAD_DIGEST_MISMATCH | Runtime workload binding failed |
| POLICY_VERSION_MISMATCH | Request references a different policy version |
| EXPOSURE_MISMATCH | Requested exposure is inconsistent with the application declaration |
| PUBLIC_EXPOSURE_UNSUPPORTED | Public exposure is outside the reference evaluator's supported scope |
| INGRESS_LISTENER_MISMATCH | Ingress protocol or destination port is inconsistent |
| DUPLICATE_POLICY_FLOW | Policy contains repeated flow definitions |
| FLOW_NOT_ALLOWED | Requested connectivity is absent from the supplied allowlist |
| REQUIRED_FLOW_MISSING | A mandatory connectivity declaration is absent |
| RUNTIME_NOT_ELIGIBLE | The recomputed upstream runtime assessment is denied |

Machine-readable denial reasons support repeatable testing, diagnostic workflows and future integration with platform interfaces.

---

## 22. Executing the Reference Evaluator

The evaluator can be executed from the root of the architecture repository.

Install the existing test dependencies:

```bash
python -m pip install \
  -r contracts/onboarding/requirements-test.txt
```

Execute the reference assessment:

```bash
python contracts/network/evaluate.py
```

The command-line interface distinguishes three outcomes.

| Exit Code | Meaning |
|---:|---|
| 0 | Valid eligible advisory assessment |
| 1 | Valid denied advisory assessment |
| 2 | Input, schema or processing error |

The distinction between denial and processing failure is important.

A valid policy denial is a successful assessment that identified a violation.

Invalid input means that a valid assessment could not be completed.

Neither condition should authorize new network configuration.

The evaluator also supports explicitly supplied contract paths and optional decision output.

The execution instructions are documented in:

[Network Contract Documentation](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/contracts/network/README.md)

---

## 23. Deterministic Decisions and Evidence Integrity

A07 continues the document digest approach established in the earlier architecture milestones.

The decision records SHA-256 content digests for the evaluated application declaration, promotion request, runtime workload, runtime policy, runtime decision, connectivity request and network policy.

These values establish a reproducible association between the decision and the supplied reference documents.

Identical input documents are intended to produce identical decision documents.

However, an important distinction must be maintained.

A content digest is not a digital signature.

A document digest can establish content consistency, but it cannot independently establish:

- Who created the document.
- Who approved the document.
- Whether the supplied policy is authoritative.
- Whether a document was retrieved from a trusted source.
- Whether its use was independently authorized.

Trusted document provenance, authenticated authorization and policy distribution remain separate production implementation requirements.

---

## 24. Negative Testing and Validation Strategy

The A07 validation suite is designed to examine both successful assessment behavior and failure conditions.

The validation scope includes:

- Valid and invalid connectivity contracts.
- Default-deny policy constraints.
- Application and workload scope consistency.
- Cross-team and cross-environment policy mismatch.
- Unauthorized ingress and egress declarations.
- Missing mandatory connectivity.
- Duplicate flow definitions.
- Invalid ports and protocols.
- Policy version mismatch.
- Document digest mismatch.
- Upstream runtime denial propagation.
- Deterministic advisory decisions.
- Decision schema invariants.
- Command-line exit codes.
- Architecture artifact and evidence consistency.

Execute the network contract tests:

```bash
python -m unittest discover \
  -s contracts/network \
  -p test_network.py \
  -v
```

Execute repository-level validation:

```bash
python -m pytest validation/tests -v
```

The GitHub Actions workflow also defines regression execution for the earlier architecture contract suites.

Actual test execution results, validation environment details and known limitations are maintained in the validation report.

[A07 Validation Report](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/validation/reports/A07-validation.md)

[GitHub Actions Validation Workflow](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/.github/workflows/a07-validation.yml)

These tests provide evidence of selected static contract behavior.

They do not constitute production network penetration testing, effective isolation verification or security certification.

---

## 25. Requirements Traceability and Architectural Risk

A07 defines sixteen architectural requirements, identified as A07-R01 through A07-R16.

The requirements address:

- Versioned connectivity contracts.
- Application and ownership binding.
- Runtime workload binding.
- Independent runtime assessment.
- Explicit default-deny policy.
- Ingress consistency.
- Approved egress dependencies.
- Required platform connectivity.
- Environment and tenant scope.
- Policy version and digest binding.
- Trusted authorization.
- Effective network enforcement.
- Transport and identity protection.
- Network verification and reconciliation.
- Operational evidence.
- Controlled policy lifecycle.

The traceability register separates requirements addressed through selected static verification from requirements that need an implemented network environment.

Ten requirements have selected static verification methods.

Six require future implementation or operational verification.

This distinction is not a measurement of production security coverage.

The architecture also documents sixteen risks, including unauthorized public exposure, cross-tenant lateral movement, DNS-related threats, workload identity impersonation, untrusted policy distribution and enforcement drift.

Architectural mitigations are proposed and mapped to future verification requirements.

A risk should not be marked resolved merely because a mitigation has been documented.

[Network Requirements Traceability](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/docs/decisions/network-traceability.csv)

[Network Architecture Risk Register](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/docs/decisions/network-risk-register.csv)

---

## 26. What Must Be Verified During Implementation?

The production implementation must establish that the designed network controls produce the intended behavior.

A proposed connectivity verification matrix is shown below.

| Verification Scenario | Required Observation |
|---|---|
| Approved gateway to orders-api | Connection permitted |
| Unapproved workload to orders-api | Connection denied |
| Orders-api to approved DNS resolver | Required DNS connectivity available |
| Orders-api to unapproved resolver | Connection denied |
| Orders-api to approved inventory service | Connection permitted |
| Orders-api to unauthorized destination | Connection denied |
| Unapproved cross-team access | Connection denied |
| Unapproved staging-to-production access | Connection denied |
| Invalid workload authentication | Authentication rejected |
| Unauthorized network policy modification | Modification rejected |
| Network enforcement configuration drift | Detected and handled according to policy |
| Policy authority unavailable | No new unverified changes authorized |

These are proposed verification activities.

They have not been presented as observed results from a deployed production network.

A meaningful implementation must also consider failure conditions.

For example:

- What happens when a gateway becomes unavailable?
- What happens when DNS resolution fails?
- What happens when the policy authority is temporarily unavailable?
- What happens when endpoint mappings change?
- What happens when an approved network rule is revoked?
- What happens when a policy update interrupts an existing connection?

The architecture defines the required responsibilities.

The implementation and operations series must establish how those responsibilities behave in an actual environment.

---

## 27. Architectural Trade-offs

The selected network architecture introduces several important trade-offs.

| Architectural Choice | Benefit | Operational Cost |
|---|---|---|
| Default-deny connectivity | Reduces unnecessary communication paths | Requires accurate dependency declarations |
| Destination-specific egress | Restricts unnecessary outbound access | Introduces endpoint lifecycle management |
| Independent authorization | Establishes accountable network changes | Requires a trusted authorization mechanism |
| Environment-scoped policies | Supports environment separation | Adds policy administration and verification |
| Transport and workload authentication | Supports stronger communication trust | Requires certificate and identity lifecycle management |
| Continuous reconciliation | Improves desired-state consistency | Requires controlled remediation and failure handling |
| Independent connectivity verification | Provides evidence beyond configuration submission | Requires test execution and maintained verification scenarios |

Architecture is not about eliminating every operational cost.

It is about making trade-offs explicit and assigning complexity to the appropriate architectural responsibility.

The final implementation must balance security, application availability, maintainability, performance and operational supportability.

---

## 28. What I Learned from This Architecture Exercise

The most important lesson from A07 is that enterprise network engineering involves more than connecting applications.

Several distinctions became particularly important.

### Connectivity and Authorization Are Different

A technically reachable service is not necessarily an authorized dependency.

The platform must distinguish network topology from approved communication intent.

### A Port Number Is Not a Service Identity

A connection using TCP port 443 does not establish which service is receiving the connection.

Destination-specific governance requires additional endpoint and identity controls.

### Network Isolation Requires Independent Evidence

A configured isolation policy does not independently prove that effective isolation exists.

Verification must evaluate both approved and prohibited communication paths.

### Transport Security and Network Filtering Complement Each Other

Encrypted communication is not necessarily authorized communication.

Network restriction, workload authentication and application authorization must remain distinct responsibilities.

### Default-Deny Introduces Operational Responsibilities

Restricting communication improves governance, but incomplete dependency information can cause genuine application failures.

Policy management must therefore include lifecycle controls, diagnostics and verification.

### Architecture Must Eventually Become Implementation

Documentation and offline contract tests are valuable because they establish explicit, reviewable engineering expectations.

However, an architecture portfolio cannot indefinitely substitute additional documents for working infrastructure.

The next stage must translate the documented requirements into concrete, enforceable and operationally verifiable platform capabilities.

---

## 29. Conclusion

An enterprise application platform must provide more than workload connectivity.

It must establish:

- Which applications require connectivity.
- Which teams own the workloads.
- Which communication paths are permitted.
- Which dependencies are mandatory.
- Which exposure boundaries apply.
- Which environment and tenant restrictions are required.
- How network changes are independently authorized.
- How approved connectivity is effectively enforced.
- How prohibited communication is independently verified.

A07 establishes the architectural foundation for answering these questions through explicit default-deny connectivity, versioned network contracts, deterministic advisory assessment, documented decisions, requirements traceability and supporting executable evidence.

The central architectural principles are:

**Network reachability is not authorization. DNS resolution is not permission. Policy assessment is not authenticated approval. Successful policy application is not proof of effective network isolation.**

A07 is the penultimate milestone of this architecture series.

A08 will conclude the architecture phase and consolidate the remaining requirements and implementation acceptance criteria.

The project will then transition into the Implementation series, where the documented architectural decisions will be translated into working platform components, deployment automation, enforced controls and observed technical evidence.

---

## Project and Supporting Technical Evidence

**[Enterprise Platform Reference Architecture: Project Overview]({{ '/projects/enterprise-platform-reference-architecture/' | relative_url }})**

The supporting A07 design and executable reference evidence are organized in the architecture repository.

### Architecture Specifications and Decisions

- [ARC-011: Enterprise Network Connectivity and Traffic Governance](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/docs/architecture/11-enterprise-network-governance.md)
- [HLD-006: Governed Enterprise Network Platform](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/docs/hld/HLD-006-network-platform.md)
- [LLD-001: Offline Network Policy Evaluator](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/docs/lld/LLD-001-network-policy-evaluator.md)
- [ADR-012: Explicit Default-Deny Connectivity](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/docs/adr/ADR-012-default-deny-connectivity.md)
- [ADR-013: Independent Network Enforcement and Verification](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/docs/adr/ADR-013-network-enforcement-and-verification.md)
- [Network Governance Architecture Diagram](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/docs/assets/diagrams/svg/08-network-governance.svg)
- [Editable Graphviz Diagram Source](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/docs/assets/diagrams/src/08-network-governance.dot)

### Technical Contracts and Reference Implementation

- [Network Contract Documentation](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/contracts/network/README.md)
- [NetworkConnectivity Contract](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/contracts/network/connectivity.schema.json)
- [NetworkPolicy Contract](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/contracts/network/policy.schema.json)
- [NetworkDecision Contract](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/contracts/network/decision.schema.json)
- [Offline Python Network Evaluator](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/contracts/network/evaluate.py)
- [Network Contract Tests](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/contracts/network/test_network.py)

### Reference Fixtures

- [Production Connectivity Request](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/contracts/network/examples/production-connectivity.json)
- [Production Network Policy](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/contracts/network/examples/production-policy.json)
- [Eligible Advisory Decision](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/contracts/network/examples/eligible-decision.json)
- [Denied Advisory Decision](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/contracts/network/examples/denied-decision.json)

### Governance and Validation

- [Network Requirements Traceability](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/docs/decisions/network-traceability.csv)
- [Network Architecture Risk Register](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/docs/decisions/network-risk-register.csv)
- [Repository Validation Tests](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/validation/tests/test_a07.py)
- [A07 Validation Report](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/validation/reports/A07-validation.md)
- [GitHub Actions Validation Workflow](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/.github/workflows/a07-validation.yml)
- [A07 Evidence Index](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/evidence/A07.md)

**[Explore the Enterprise Platform Reference Architecture Repository](https://github.com/dhanvb/enterprise-platform-reference-architecture)**
