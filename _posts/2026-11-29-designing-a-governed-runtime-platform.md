---
title: "Designing a Governed Runtime Platform: Beyond Kubernetes Scheduling and Deployment"
date: 2026-11-29
permalink: /posts/designing-a-governed-runtime-platform/
categories:
  - Platform Engineering
  - Architecture
tags:
  - Enterprise Architecture
  - Platform Engineering
  - Kubernetes
  - Workload Orchestration
  - Runtime Governance
  - Runtime Security
  - Admission Control
  - Multi-Tenancy
  - GitOps
  - DevSecOps
  - JSON Schema
  - Python
excerpt: "Designing an enterprise runtime platform that separates workload policy eligibility, authenticated authorization, capacity commitment, isolation, placement, continuous reconciliation and observed runtime verification."
---

## 1. Introduction: A Successful Deployment Does Not Mean a Governed Workload

Consider an enterprise application team preparing to deploy a new version of a business-critical API into production.

The application has already been onboarded.

Its resource requirements have been declared.

The platform has evaluated the team's resource entitlement and available infrastructure capacity.

The software delivery pipeline has built and tested the application.

The intended release artifact has been identified using an immutable digest.

The release has satisfied the applicable promotion assessment requirements.

From a conventional DevOps perspective, the workload appears ready for deployment.

However, several important questions remain unanswered.

**Should the application be permitted to execute as root?**

**Should it be allowed to access the host operating system's filesystem?**

**Can the workload request more resources than were declared during onboarding?**

**Can it execute using another application's workload identity?**

**Can it be scheduled onto infrastructure reserved for another tenant?**

**What happens if someone modifies its runtime configuration after deployment?**

**How can the platform independently establish that the intended application is running correctly?**

Application onboarding, capacity assessment and software release governance do not independently answer these questions.

They establish important upstream conditions, but they do not replace runtime governance.

This is the engineering problem I explored in the sixth architecture milestone of my [Enterprise Platform Reference Architecture project]({{ '/projects/enterprise-platform-reference-architecture/' | relative_url }}).

The objective was to design a technology-independent runtime architecture that establishes clear boundaries between:

- Workload policy eligibility
- Authenticated deployment authorization
- Committed resource allocation
- Runtime admission
- Infrastructure placement
- Workload execution
- Continuous reconciliation
- Observed runtime verification

The architecture is supported by documented decisions, machine-readable contracts, a deterministic Python policy evaluator, negative tests, requirements traceability and an architectural risk register.

The current milestone demonstrates architectural design and executable offline policy assessment. It does not claim that a production runtime enforcement system has been implemented.

---

## 2. The Problem with Starting Directly with Kubernetes

When designing an enterprise application platform, it is tempting to start with a list of Kubernetes components.

A typical initial discussion might include:

- Kubernetes clusters
- Deployments and StatefulSets
- Namespaces
- ResourceQuota and LimitRange
- Admission controllers
- Network policies
- GitOps controllers
- Container security contexts
- Monitoring systems

These are useful implementation mechanisms.

However, selecting them does not independently establish the architecture.

Before choosing a particular admission controller, the enterprise needs to determine:

- What must be evaluated before a workload is admitted?
- Who controls the applicable runtime policy?
- Which identities are permitted to deploy workloads?
- Which deployment paths are authorized?
- What constitutes an acceptable isolation boundary?
- How should runtime policy exceptions be governed?
- What happens when mandatory policy services become unavailable?
- How should unauthorized runtime changes be detected and handled?

These are architectural questions rather than product configuration questions.

A Kubernetes deployment manifest describes an intended workload.

It does not, by itself, establish that the intended workload is authorized, secure, appropriately isolated or operationally healthy.

The architecture therefore begins with required capabilities and trust boundaries before mapping those requirements to implementation technologies.

---

## 3. Building on the Previous Architecture Milestones

Runtime governance is not an independent platform feature that can be designed without considering the preceding application lifecycle.

The previous architecture milestones establish the foundations required by A06.

### A01: Long-Lived Enterprise Platform Architecture

A01 established the architectural context, capability-first design principles and separation of application and platform responsibilities.

The objective was to design a platform whose architectural responsibilities could remain stable while implementation technologies evolve.

[Read A01: Designing a Long-Lived Enterprise Platform for Microservices Workloads]({{ '/posts/designing-a-long-lived-enterprise-platform-for-microservices-workloads/' | relative_url }})

### A02: Capability-Driven Technology Selection

A02 introduced a structured approach to evaluating platform technologies based on required capabilities, mandatory constraints and operational trade-offs.

It established that technology selection should follow architectural requirements rather than dictate them.

[Read A02: Defining Platform Capabilities Before Selecting Products]({{ '/posts/defining-platform-capabilities-before-selecting-products/' | relative_url }})

### A03: Application Onboarding

A03 established a declarative contract through which application teams describe:

- Application identity
- Ownership
- Target environment
- Workload resource requirements
- Network exposure
- Data classification
- Operational expectations

The application declaration establishes what the application requires.

It does not authorize execution.

[Read A03: Designing an Application Onboarding Contract]({{ '/posts/designing-an-application-onboarding-contract/' | relative_url }})

### A04: Platform Consumption and Capacity Admission

A04 introduced resource-demand calculations, team entitlements and environment capacity assessment.

It separates declared resource demand, capacity eligibility, committed allocation and actual resource consumption.

A successful capacity assessment does not create a resource reservation.

[Read A04: Policy-Based Platform Consumption and Capacity Admission]({{ '/posts/policy-based-platform-consumption-and-capacity-admission/' | relative_url }})

### A05: Enterprise Software Delivery and Release Governance

A05 established immutable release artifact identity, versioned promotion contracts, environment-specific policy assessment and independent authorization boundaries.

A successful build or eligible promotion decision does not authorize production deployment.

[Read A05: Designing Enterprise Software Delivery Beyond CI/CD Pipelines]({{ '/posts/enterprise-software-delivery-and-release-governance/' | relative_url }})

### A06: Runtime Workload Governance

A06 extends these foundations into the runtime environment.

| Milestone | Primary Architectural Question |
|---|---|
| A03 | What does the application require? |
| A04 | Can the platform accommodate those requirements? |
| A05 | Does the intended release satisfy promotion requirements? |
| A06 | Can the authorized workload execute within mandatory runtime constraints? |

Each stage contributes information and governance requirements to the next stage.

No stage automatically grants additional execution privileges.

---

## 4. The Reference Enterprise Scenario

The reference architecture considers an enterprise supporting multiple application teams across development, staging and production environments.

The enterprise operates shared infrastructure but must support workloads with different security, resource and isolation requirements.

For example:

| Workload | Potential Runtime Requirement |
|---|---|
| Internal business API | Standard shared runtime infrastructure |
| Customer-facing application | Controlled ingress and resource enforcement |
| Sensitive financial application | Dedicated infrastructure or stronger isolation |
| Data-processing workload | High-memory infrastructure and controlled data access |
| Machine learning inference workload | Hardware-aware placement and accelerator access |

These workload requirements cannot be addressed through a single unrestricted execution model.

At the same time, assigning dedicated infrastructure to every application may introduce unnecessary cost and operational complexity.

The platform therefore needs a governed execution model capable of supporting different workload classes without requiring every application team to manage its own infrastructure.

The workload examples describe architectural requirements, not workloads that have been deployed and benchmarked as part of A06.

---

## 5. Architectural Decision 1: Establish an Independent Runtime Admission Boundary

The first major architectural decision is to establish runtime admission as an independent platform control boundary.

A workload may satisfy application onboarding, capacity and release requirements while still violating mandatory runtime security policy.

For example, an application team could submit a workload that:

- Requests privileged container execution.
- Runs using an unauthorized operating system identity.
- Enables host networking.
- Requests access to host process namespaces.
- Mounts host filesystem paths.
- Exceeds the declared application resource requirements.

These characteristics are not necessarily evaluated by software build or release promotion systems.

Runtime admission must therefore evaluate execution-specific requirements independently.

The proposed production admission boundary must establish:

1. The application's identity and ownership.
2. The intended target environment.
3. Authenticated deployment authorization.
4. The intended immutable release artifact.
5. The intended configuration revision.
6. Applicable committed capacity.
7. Compliance with mandatory runtime policy.
8. Authorized workload identity and isolation requirements.

A workload must not be admitted merely because an upstream pipeline reported success.

### Why CI Validation Alone Is Insufficient

CI validation can provide early feedback and prevent many invalid deployment configurations from progressing.

However, CI is not necessarily the only path through which runtime changes can occur.

Changes may originate from:

- Deployment controllers
- GitOps reconciliation systems
- Platform automation
- Administrative operations
- Alternative deployment pipelines

Mandatory runtime controls must remain effective regardless of which authorized mechanism submits the execution request.

The selected architecture therefore combines early advisory assessment with independent runtime enforcement.

This decision is documented in:

[ADR-010: Independent Runtime Admission and Policy Enforcement](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/docs/adr/ADR-010-runtime-admission.md)

---

## 6. The Logical Runtime Architecture

The logical design separates application declarations, software release information, deployment authority, capacity authority, runtime policy and actual workload execution.

![Enterprise Runtime Workload Governance Architecture]({{ '/assets/images/a06-runtime-governance.svg' | relative_url }})

The architecture defines the following logical responsibilities.

| Component | Architectural Responsibility |
|---|---|
| Application Registry | Resolve application identity, ownership and declared requirements |
| Release Registry | Resolve immutable artifact and configuration identity |
| Capacity Authority | Establish applicable resource entitlement and committed allocation |
| Deployment Authority | Authenticate and authorize deployment intent |
| Runtime Policy Registry | Maintain independently governed execution policies |
| Runtime Admission | Evaluate and enforce mandatory workload constraints |
| Placement Engine | Identify infrastructure satisfying workload placement requirements |
| Runtime Controller | Manage workload creation, modification and termination |
| Reconciliation Engine | Compare authorized desired state with observed runtime state |
| Runtime Verifier | Evaluate observed workload identity, placement and health |
| Audit Service | Record attributable decisions and lifecycle outcomes |

These are logical architectural responsibilities.

They do not necessarily require eleven independently deployed products or microservices.

A particular implementation technology may satisfy several responsibilities, provided that the required trust and authorization boundaries remain effective.

The complete design is documented in:

[HLD-005: Governed Runtime Platform](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/docs/hld/HLD-005-runtime-platform.md)

---

## 7. Separating Eligibility, Authorization, Admission and Execution

One of the most important aspects of the architecture is the separation of different decision types.

| Decision or State | Meaning |
|---|---|
| Policy Eligible | Supplied workload properties satisfy the applicable evaluation rules |
| Authorized | A trusted authority has permitted the specific deployment change |
| Capacity Committed | Applicable infrastructure capacity has been allocated |
| Admitted | Mandatory execution controls have accepted the request |
| Scheduled | An eligible execution location has been selected |
| Running | The workload has entered an execution state |
| Verified | Required observations establish the expected runtime state |
| Degraded | Runtime health or compliance no longer satisfies defined expectations |

These states must not be represented as interchangeable.

For example:

- An eligible workload may not have deployment authorization.
- An authorized workload may fail runtime security admission.
- An admitted workload may remain unscheduled because eligible infrastructure is unavailable.
- A scheduled workload may fail to start.
- A running workload may fail application health verification.
- A previously verified workload may later become degraded.

The platform must maintain these distinctions throughout the workload lifecycle.

The offline A06 evaluator implements only selected policy eligibility checks.

It does not establish the subsequent authorization, admission or execution states.

---

## 8. Defining the Runtime Workload Contract

A06 introduces a machine-readable RuntimeWorkload contract.

The purpose is to describe proposed execution characteristics through a normalized interface rather than requiring the architecture to depend directly on a particular orchestrator's object format.

The contract includes:

| Contract Property | Purpose |
|---|---|
| workloadId | Identify the proposed workload |
| applicationId | Associate the workload with an application |
| teamId | Associate workload ownership |
| environment | Identify the intended execution environment |
| onboardingRevision | Bind the workload to an application declaration revision |
| onboardingSha256 | Correlate the application declaration content |
| releaseId | Associate the intended software release |
| artifactDigest | Identify the intended immutable artifact |
| configurationRevision | Identify the intended deployment configuration revision |
| policyVersion | Identify the requested reference policy version |
| replicas | Declare the desired replica count |
| resources | Declare normalized CPU and memory requirements |
| identity | Declare the intended workload identity |
| placement | Declare the requested isolation class |
| security | Describe proposed runtime security characteristics |
| health | Describe readiness configuration |

The contract is validated using JSON Schema Draft 2020-12.

The reference resource representation uses:

| Resource | Unit |
|---|---|
| CPU | Integer millicores |
| Memory | Integer KiB |
| Replicas | Positive integer |
| Artifact identity | SHA-256 digest |
| Configuration revision | 40-character Git revision in the reference profile |

These normalized values allow deterministic comparisons without introducing unnecessary floating-point ambiguity into resource calculations.

The contract deliberately rejects unknown properties.

For example, an applicant cannot add an arbitrary `approved` field and expect it to be interpreted as deployment authorization.

The complete schema is available here:

[RuntimeWorkload JSON Schema](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/contracts/runtime/workload.schema.json)

---

## 9. Defining the Runtime Policy Contract

The RuntimePolicy contract defines selected execution requirements for a particular environment.

A reference production policy is shown below.

```json
{
  "apiVersion": "platform.example.org/runtime/v1",
  "kind": "RuntimePolicy",
  "policyVersion": "a06-demo-v1",
  "environment": "production",
  "allowedIsolationClasses": [
    "shared-standard",
    "dedicated-pool"
  ],
  "maximumReplicas": 10,
  "requireNonRoot": true,
  "requireReadOnlyRootFilesystem": true,
  "requireReadiness": true
}
```

The policy defines:

- The applicable environment.
- Permitted isolation classes.
- A reference maximum replica count.
- Non-root execution requirements.
- Read-only root filesystem requirements.
- Readiness configuration requirements.

The evaluator also implements unconditional restrictions for the reference workload profile.

These include prohibitions on:

- Privileged execution
- Privilege escalation
- Host networking
- Host process namespace access
- Host IPC namespace access
- Host filesystem access

A real enterprise platform may require alternative governed profiles for trusted infrastructure components.

For example, certain networking, storage or node-management components may require host-level access.

Such exceptions must not be granted simply because an application requests them.

They require independently governed policies, appropriate isolation and accountable authorization.

The policy file used by the offline demonstrator is a local reference document.

Passing schema validation does not establish that the file represents an authentic production policy.

A production implementation must independently resolve the applicable policy from a trusted authority.

[RuntimePolicy JSON Schema](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/contracts/runtime/policy.schema.json)

---

## 10. Binding Runtime Execution to Application and Release Identity

The runtime evaluator correlates four inputs.

| Input | Source |
|---|---|
| Application declaration | A03 |
| Promotion request | A05 |
| Runtime workload | A06 |
| Runtime policy | A06 |

The evaluator checks consistency among:

- Application identifiers
- Owning team identifiers
- Target environments
- Application declaration revisions
- Application declaration digests
- Release identifiers
- Artifact digests
- Configuration revisions
- Runtime policy versions

Consider an application that has been assessed for production using a particular immutable artifact digest.

If the runtime workload subsequently references a different artifact digest, the evaluator produces a denied decision.

Similarly, if the application declaration changes after the promotion request was prepared, its content digest changes.

The evaluator can detect inconsistencies between the newly supplied declaration and the previously referenced declaration identity.

This establishes useful content correlation across the reference contracts.

However, content correlation is not equivalent to cryptographic authenticity.

A malicious or unauthorized actor could potentially alter multiple untrusted inputs consistently.

Production implementation must therefore independently resolve trusted application, release and policy records and authenticate the deployment authority.

The current evaluator does not verify digital signatures or independently authenticate supplied documents.

---

## 11. Resource Governance: Declared Requirements Are Not Unlimited Entitlements

A04 introduced capacity eligibility.

A06 introduces selected runtime resource consistency checks.

The reference application is `orders-api`, which is carried forward from the previous architecture milestones.

Its declared workload profile includes:

| Resource | Per Replica |
|---|---:|
| CPU request | 250 millicores |
| CPU limit | 1000 millicores |
| Memory request | 256 MiB |
| Memory limit | 1024 MiB |
| Declared replicas | 2 |

For two replicas, the corresponding reference workload resource totals are:

| Resource | Total |
|---|---:|
| CPU requests | 500 millicores |
| CPU limits | 2000 millicores |
| Memory requests | 512 MiB |
| Memory limits | 2048 MiB |

These totals describe the modeled application containers.

They do not include supporting containers, infrastructure overhead, storage requirements or other runtime allocation considerations.

The runtime reference policy permits a maximum of ten replicas.

However, the application declaration permits only two replicas.

The platform must satisfy both boundaries.

| Requested Replicas | Advisory Outcome |
|---:|---|
| 1 | Eligible if all other requirements are satisfied |
| 2 | Eligible if all other requirements are satisfied |
| 3 | Denied because the application declaration is exceeded |
| 11 | Denied because both application and policy boundaries are exceeded |

A policy ceiling is not an application entitlement.

The demonstrator also requires per-replica CPU and memory requests and limits to match the application declaration exactly.

This is an intentionally conservative reference governance choice.

Alternative implementations could support bounded resource ranges or independently authorized changes to workload resource profiles.

Actual resource enforcement and atomic capacity commitment remain implementation requirements.

---

## 12. Runtime Security and Execution Restrictions

An application running on shared infrastructure should not automatically receive administrative privileges over that infrastructure.

The reference workload profile therefore evaluates the following execution characteristics.

| Security Property | Reference Production Requirement |
|---|---|
| privileged | false |
| runAsNonRoot | true |
| allowPrivilegeEscalation | false |
| hostNetwork | false |
| hostPID | false |
| hostIPC | false |
| hostFilesystemAccess | false |
| readOnlyRootFilesystem | true |

These requirements establish an intentionally restrictive reference profile for application workloads.

They do not independently constitute a comprehensive container security standard.

For example, the current contract does not evaluate:

- Linux capability sets
- Seccomp profiles
- Mandatory access control profiles
- Runtime sandboxing mechanisms
- Container image vulnerabilities
- Kernel-level isolation
- Complete multi-container workload specifications

The production implementation must evaluate the actual effective workload configuration rather than relying on applicant-supplied Boolean values.

A declaration stating that privileged execution is disabled is not independent proof that the runtime prevents privileged execution.

That distinction is fundamental to the evidence boundary of A06.

---

## 13. Workload Identity Is Not Merely a Naming Convention

The reference workload identity follows an application-and-environment naming convention.

For the example application:

```text
orders-api-production
```

The evaluator checks whether the declared workload identity matches the expected application and environment.

If the workload instead requests an identity such as:

```text
platform-administrator
```

The evaluator produces a denied decision containing:

```text
WORKLOAD_IDENTITY_MISMATCH
```

This demonstrates a selected identity consistency rule.

It does not authenticate the actual workload.

A production workload identity architecture must independently establish:

- Which identities exist.
- Which authority provisions them.
- Which workloads may use them.
- Which permissions are assigned.
- How credentials are issued and rotated.
- How identities and credentials are revoked.
- How workload impersonation is prevented.

A correctly named identity is not necessarily an authorized identity.

---

## 14. Architectural Decision 2: Risk-Based Isolation and Placement

The second architectural decision addresses how workloads should be placed across infrastructure.

An enterprise must balance infrastructure utilization against security, compliance, reliability and workload-specific requirements.

Three alternatives were considered.

| Alternative | Architectural Trade-off |
|---|---|
| Unrestricted shared infrastructure | Efficient utilization but inadequate risk-based isolation |
| Dedicated infrastructure for every workload | Stronger infrastructure separation but potentially excessive cost and operational overhead |
| Risk-based isolation and constrained placement | Flexible infrastructure usage with greater placement and policy complexity |

The selected approach defines abstract isolation classes.

### Shared Standard

Eligible application workloads may share runtime infrastructure subject to independently enforced security, identity, network, storage and resource controls.

### Dedicated Pool

Workloads must execute on infrastructure assigned to an authorized isolation group.

This may be appropriate when workloads require stronger infrastructure separation or specialized execution characteristics.

### Dedicated Environment

Workloads require a separately governed runtime boundary.

Depending on the implementation and risk requirements, this may involve a separate cluster or another independently managed execution environment.

These classes represent architectural intent.

They are not independently verified security guarantees.

A namespace, node label or scheduling constraint does not, by itself, establish comprehensive tenant isolation.

The offline evaluator checks whether the requested isolation class is included in the supplied reference policy.

It does not perform actual infrastructure placement or establish entitlement to dedicated infrastructure.

The production implementation must independently enforce those requirements.

---

## 15. Placement Is More Than Finding Available CPU and Memory

A workload may have sufficient aggregate infrastructure capacity available while still having no eligible execution location.

For example:

- A sensitive workload may require dedicated infrastructure.
- A data-intensive workload may require storage locality.
- An inference workload may require a compatible accelerator.
- A high-availability workload may require separation across failure domains.
- A regulated workload may require a specific geographical or security boundary.

A capacity assessment must therefore be distinguished from placement feasibility.

The logical placement engine considers:

- Environment eligibility
- Authorized isolation classes
- Infrastructure availability
- Committed capacity
- Topology requirements
- Hardware compatibility
- Data locality
- Failure-domain constraints

If no eligible infrastructure is available, the workload must remain pending rather than bypass mandatory placement controls.

This behavior is particularly important as enterprise platforms expand beyond conventional microservices into data processing, machine learning and accelerator-based workloads.

The A06 demonstrator does not implement hardware-aware scheduling or actual node selection.

Those capabilities are future implementation and verification requirements.

---

## 16. Continuous Reconciliation of Desired and Observed State

Enterprise runtime governance must continue after the initial deployment.

A workload's observed runtime state may diverge from its authorized desired state because of:

- Manual administrative changes
- Infrastructure failure
- Incomplete deployment operations
- Unauthorized configuration changes
- Failed reconciliation attempts
- Application lifecycle changes

The architecture therefore maintains two distinct representations.

### Authorized Desired State

The approved configuration that the platform is expected to maintain.

### Observed Runtime State

The actual state reported by the runtime environment.

A reconciliation mechanism compares these representations and attempts to correct permitted deviations.

| Observed Condition | Proposed Architectural Behavior |
|---|---|
| Authorized workload missing | Recreate when appropriate and authorized |
| Unauthorized configuration drift | Reconcile or quarantine according to policy |
| Unexpected artifact identity | Report failure and investigate |
| No eligible infrastructure | Remain pending and escalate when required |
| Application health verification failure | Mark workload degraded |
| Repeated reconciliation failures | Rate-limit remediation and escalate |
| Application retirement | Remove resources according to authorized lifecycle and retention requirements |

Reconciliation must itself remain subject to applicable runtime and authorization controls.

A controller should not be permitted to bypass governance merely because it is attempting to restore desired state.

There is also a risk that an incorrect desired-state configuration may be continuously propagated.

Desired-state changes must therefore be governed independently.

Automatic reconciliation must not delete persistent application data without authorized lifecycle controls.

This decision is documented in:

[ADR-011: Policy-Constrained Placement and Continuous Reconciliation](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/docs/adr/ADR-011-placement-and-reconciliation.md)

---

## 17. A Running Workload Is Not Necessarily a Healthy Application

A runtime controller may successfully create a workload.

The scheduler may successfully assign it to infrastructure.

The workload may even report that its processes are running.

However, these observations do not independently establish application readiness or correct business behavior.

A production runtime verifier must consider the applicable verification requirements, potentially including:

- Observed artifact identity
- Effective deployment configuration
- Workload placement
- Replica availability
- Application readiness
- Dependency connectivity
- Applicable runtime policy compliance

The example application declares a readiness endpoint:

```text
/health/ready
```

The A06 evaluator checks whether the proposed readiness configuration matches the application declaration.

It does not contact the endpoint.

It does not verify whether the application is actually ready to serve requests.

Runtime verification requires observations from an implemented execution environment.

Detailed service-level objectives, business transaction validation, observability and operational reliability remain future engineering work.

---

## 18. Defining the RuntimeDecision Contract

The RuntimeDecision contract represents the outcome of the offline policy assessment.

The output records:

- Evaluation type
- Workload and application identifiers
- Target environment
- Release identity
- Artifact digest
- Configuration revision
- Application declaration digest
- Workload declaration digest
- Promotion request digest
- Runtime policy digest
- Policy version
- Advisory outcome
- Machine-readable reason codes

The evaluation type is explicitly defined as:

```json
{
  "evaluationKind": "advisory"
}
```

The two supported outcomes are:

| Outcome | Meaning |
|---|---|
| eligible | Selected reference policy requirements are satisfied |
| denied | One or more reference policy requirements are violated |

An eligible result is required to contain an empty reason array.

A denied result must contain at least one reason code.

The decision contract does not contain an authorization field.

This is deliberate.

An offline policy evaluation result must not be interpreted as an authenticated production deployment credential.

[RuntimeDecision JSON Schema](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/contracts/runtime/decision.schema.json)

---

## 19. Implementing the Offline Python Policy Evaluator

The A06 reference evaluator implements selected runtime governance rules using Python and JSON Schema.

Its evaluation sequence is:

```text
Load application declaration
        |
Load promotion request
        |
Load runtime workload
        |
Load runtime policy
        |
Validate input schemas
        |
Evaluate application and release binding
        |
Evaluate resource and replica boundaries
        |
Evaluate identity and isolation requirements
        |
Evaluate runtime security requirements
        |
Evaluate health declaration consistency
        |
Generate deterministic advisory decision
        |
Validate decision schema
```

The evaluator can be executed from the root of the architecture repository.

```bash
python -m pip install \
  -r contracts/onboarding/requirements-test.txt

python contracts/runtime/evaluate.py \
  --declaration contracts/examples/valid-production.json \
  --promotion contracts/delivery/examples/production-promotion.json \
  --workload contracts/runtime/examples/production-workload.json \
  --policy contracts/runtime/examples/production-policy.json
```

The command-line interface distinguishes three outcomes.

| Exit Code | Meaning |
|---:|---|
| 0 | Eligible advisory decision |
| 1 | Denied advisory decision |
| 2 | Invalid input or evaluation failure |

A policy violation is an expected governance outcome.

An invalid contract or evaluation failure is a processing error.

Neither should be treated as successful deployment authorization.

The evaluator also generates deterministic SHA-256 content digests using a documented reference JSON serialization convention.

These digests correlate the decision with the evaluated input documents.

They are not a digital signing or authentication protocol.

[Python Runtime Policy Evaluator](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/contracts/runtime/evaluate.py)

---

## 20. Worked Example: An Eligible Production Workload

The reference `orders-api` workload declares:

- Production as its target environment.
- Two replicas.
- The expected application and owning team identifiers.
- The expected onboarding revision and digest.
- The intended immutable artifact digest.
- The intended configuration revision.
- The expected workload identity.
- The shared-standard isolation class.
- Non-root execution.
- No privileged execution.
- No host resource access.
- A read-only root filesystem.
- The declared readiness configuration.

When evaluated against the corresponding application declaration, promotion request and reference production policy, the expected advisory result contains:

```json
{
  "evaluationKind": "advisory",
  "outcome": "eligible",
  "reasons": []
}
```

This is an abbreviated representation of the complete decision.

The committed fixture includes the evaluated identities, policy version and input content digests.

The local repository tests confirmed that the committed eligible fixture matches the evaluator's generated result.

It establishes that the supplied example satisfies the implemented reference rules.

It does not establish authenticated deployment authorization, actual resource allocation or verified runtime execution.

[View the production workload](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/contracts/runtime/examples/production-workload.json)

[View the complete eligible decision](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/contracts/runtime/examples/eligible-decision.json)

---

## 21. Negative Scenario: The Workload Requests Privileged Execution

Consider the same application, release and environment.

All other evaluated properties remain unchanged.

The workload's security configuration is modified to request privileged execution.

```json
{
  "privileged": true
}
```

This changes the proposed runtime execution characteristics without necessarily changing the application artifact.

The reference evaluator returns a denied advisory decision.

```json
{
  "evaluationKind": "advisory",
  "outcome": "denied",
  "reasons": [
    "PRIVILEGED_EXECUTION_FORBIDDEN"
  ]
}
```

The workload content digest also changes because the evaluated input has changed.

The local repository tests confirmed that the committed denied decision matches the evaluator's result.

This demonstrates why runtime governance cannot be replaced by software release assessment.

An identical application artifact can be proposed with different execution privileges.

Artifact identity alone does not establish acceptable runtime behavior.

[View the complete denied decision](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/contracts/runtime/examples/denied-decision.json)

---

## 22. Negative Testing and Failure Behavior

A governance system must be evaluated not only by its ability to accept valid input, but also by its ability to reject invalid or inconsistent input.

The A06 tests cover scenarios including:

| Test Scenario | Expected Reference Behavior |
|---|---|
| Incorrect application identity | Denied |
| Incorrect owning team | Denied |
| Target environment mismatch | Denied |
| Changed application declaration digest | Denied |
| Incorrect release identity | Denied |
| Artifact digest mismatch | Denied |
| Configuration revision mismatch | Denied |
| Mutable artifact reference | Schema validation failure |
| Excessive replica count | Denied |
| Incorrect CPU or memory declaration | Denied |
| Resource request greater than limit | Denied |
| Unexpected workload identity | Denied |
| Disallowed isolation class | Denied |
| Privileged execution | Denied |
| Privilege escalation | Denied |
| Host namespace access | Denied |
| Host filesystem access | Denied |
| Missing required readiness configuration | Denied |
| Unsupported policy version | Denied |
| Missing mandatory security properties | Schema validation failure |
| Applicant-supplied approval property | Schema validation failure |

The tests also evaluate deterministic decision generation, input digest binding and decision-schema invariants.

Malformed inputs cause evaluation failure rather than successful advisory decisions.

The architecture requires mandatory production admission controls to fail closed for new unauthorized execution requests.

However, the behavior of an actual runtime admission service during outages remains a future integration and operational testing requirement.

---

## 23. Validation Strategy and Observed Results

Local validation was completed using the following environment.

| Component | Executed Version |
|---|---|
| Operating system | Windows |
| Python | 3.11.0 |
| jsonschema | 4.26.0 |
| pytest | 9.2.0 |
| Graphviz | 16.1.0 |

The validation strategy includes contract tests, negative scenarios, repository consistency checks and regression testing of previous architecture milestones.

### Local Validation Results

| Validation Suite | Observed Result |
|---|---:|
| A03 application onboarding contract tests | 12 passed |
| A04 consumption contract tests | 13 passed |
| A05 delivery contract tests | 16 passed |
| A06 runtime contract tests | 47 passed |
| A02-A06 repository validation | 29 passed |

**Total non-duplicated test count: 117 passed locally.**

The A06-specific validation includes:

- 47 runtime contract tests.
- 11 A06 repository consistency tests.

The 11 A06 repository tests are included within the 29 repository validation tests and are not counted again in the overall total.

### Repository-Level Verification

The A06 repository tests verified:

- Required architecture artifact presence.
- JSON Schema validity.
- Requirements traceability completeness.
- Risk register integrity.
- Eligible decision fixture consistency.
- Denied decision fixture consistency.
- Diagram source and rendered output presence.
- Architecture decision index updates.
- Main repository documentation integration.
- Explicit evidence boundaries.
- Absence of authorization fields in advisory decisions.

The Graphviz architecture rendering command completed without a reported error.

The local repository was on the main branch, synchronized with origin/main, with a clean working tree.

### Continuous Integration

A GitHub Actions workflow is included to execute contract tests, regression checks, repository validation, architecture diagram rendering and patch whitespace checks.

Local validation and remote continuous integration are separate evidence categories.

The successful remote workflow execution should be independently verified and recorded in the validation report.

### Evidence Boundary

The observed local test results demonstrate selected static contract and policy behavior.

They do not establish:

- Actual runtime admission enforcement.
- Production workload security.
- Infrastructure isolation.
- Authenticated deployment authorization.
- Resource reservation.
- Successful workload reconciliation.
- Verified application availability.

The tests establish what was exercised, not the correctness of every aspect of the proposed enterprise platform.

[View the A06 Validation Report](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/validation/reports/A06-validation.md)

---

## 24. Architectural Requirements and Risk Traceability

A06 introduces sixteen architectural requirements and sixteen documented architectural risks.

The requirements connect the runtime design to verification activities.

Examples include:

| Requirement | Verification Approach |
|---|---|
| Application and environment identity binding | Static contract tests |
| Immutable artifact and configuration binding | Static contract tests and future runtime verification |
| Separation of eligibility and authorization | Architecture decision and future integration testing |
| Replica and resource boundaries | Static consistency checks and runtime enforcement tests |
| Execution privilege restrictions | Negative policy tests and future runtime enforcement |
| Placement constraints | Policy assessment and future scheduler verification |
| Desired-state reconciliation | Future implementation and operational tests |
| Network and storage isolation | Future runtime isolation testing |

The risk register considers scenarios such as:

- Unauthorized privileged workloads.
- Incorrect workload identity.
- Unauthorized host access.
- Runtime resource boundary violations.
- Artifact substitution.
- Unauthorized infrastructure placement.
- Admission service unavailability.
- Incorrect desired-state propagation.
- Unauthorized runtime configuration drift.
- Applicant-controlled policy substitution.
- Supporting containers bypassing normalized workload checks.
- Unauthorized removal of persistent application data.
- Indefinite policy exceptions.

The risk register deliberately distinguishes proposed mitigation from demonstrated risk treatment.

A successful offline policy test does not independently establish that a corresponding production risk has been eliminated.

The architecture must subsequently demonstrate that the proposed controls are implemented, effective and operationally sustainable.

[Requirements Traceability Register](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/docs/decisions/runtime-traceability.csv)

[Architectural Risk Register](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/docs/decisions/runtime-risk-register.csv)

---

## 25. Mapping the Architecture to Kubernetes

The architecture is intentionally capability-driven.

Kubernetes is a candidate implementation technology because it provides mechanisms that can contribute to several required runtime capabilities.

| Architectural Requirement | Candidate Kubernetes Mechanism |
|---|---|
| Workload execution | Deployments, StatefulSets and Jobs |
| Workload orchestration | Kubernetes controllers |
| Runtime admission | ValidatingAdmissionPolicy or admission webhooks |
| Baseline workload security | Pod Security Admission |
| Additional policy enforcement | Kyverno, Gatekeeper or equivalent mechanisms |
| Resource boundaries | ResourceQuota, LimitRange and container resource specifications |
| Workload identity | Service accounts and federated identity mechanisms |
| Infrastructure placement | Node affinity, selectors, taints and tolerations |
| Failure-domain distribution | Topology spread constraints |
| Tenant network restrictions | NetworkPolicy with a compatible network implementation |
| Desired-state reconciliation | Kubernetes controllers and GitOps systems |
| Runtime observation | Kubernetes APIs, status conditions and health probes |
| Auditability | Kubernetes audit logging and external evidence retention |

This mapping is illustrative.

It does not establish that enabling these features automatically satisfies the architecture.

For example:

- ResourceQuota does not independently implement enterprise-wide atomic capacity reservation.
- A dedicated node pool does not eliminate every shared-cluster security risk.
- A service account does not automatically have appropriately restricted permissions.
- NetworkPolicy requires a compatible enforcement implementation.
- Successful GitOps synchronization does not prove application health.
- Admission policies must evaluate the effective workload specification, including relevant supporting containers and applicable update paths.

Implementation technology selection and configuration must therefore remain connected to architectural requirements and verification criteria.

---

## 26. Architectural Trade-offs

Independent runtime governance introduces additional responsibilities and complexity.

| Design Choice | Benefit | Trade-off |
|---|---|---|
| Independent runtime admission | Consistent enforcement near execution | Additional availability and policy-management dependencies |
| Fail-closed mandatory controls | Prevents unauthorized new execution | May delay legitimate workload changes during failures |
| Strict resource declaration binding | Improves consistency and accountability | Requires controlled declaration updates |
| Risk-based isolation classes | Balances infrastructure utilization and security requirements | Increases placement complexity |
| Continuous reconciliation | Detects and corrects permitted drift | Incorrect desired state may be propagated |
| Independent runtime verification | Separates deployment from operational success | Requires additional observation and evaluation mechanisms |
| Versioned technical contracts | Supports repeatable evaluation and traceability | Requires schema lifecycle governance |
| Explicit policy exceptions | Supports legitimate specialized workloads | Requires accountable approval, expiration and compensating controls |

The architecture does not attempt to eliminate all complexity.

Its objective is to identify where complexity belongs, which responsibilities must remain independent and how the resulting controls should be verified.

---

## 27. What Remains for Production Implementation?

The A06 milestone establishes an architectural reference design and a static policy demonstrator.

A production implementation must still establish:

### Trusted Deployment Authorization

Authenticate deployment actors and independently authorize the exact application, artifact, configuration and environment change.

### Capacity Commitment

Establish committed resource allocation and prevent concurrent requests from exceeding available capacity.

### Effective Workload Admission

Evaluate actual runtime objects, including relevant containers, security configurations, mounts, identities and applicable update operations.

### Workload Identity Enforcement

Prevent identity impersonation and enforce appropriately restricted workload permissions.

### Infrastructure Placement

Enforce authorized environment, topology, hardware and isolation requirements.

### Network and Storage Isolation

Demonstrate effective isolation through independently implemented and tested controls.

### Continuous Reconciliation

Implement controlled drift detection, remediation, escalation and protection of persistent data.

### Policy Exception Governance

Implement scoped, authenticated, time-bound exceptions with accountable approval and compensating controls.

### Runtime Verification

Observe actual artifact identity, placement, readiness and applicable health requirements.

### Operational Failure Testing

Evaluate the behavior of the implemented platform during policy-service outages, infrastructure failures, resource pressure and reconciliation failures.

These are engineering requirements rather than claims of completed functionality.

---

## 28. What I Learned from This Architecture Exercise

The most important lesson from A06 is that enterprise workload orchestration involves more than scheduling containers.

Several distinctions became particularly important during the design.

### An Artifact and Its Execution Configuration Are Different Security Concerns

The same software artifact can execute with substantially different privileges, identities, resources and infrastructure access.

Artifact governance must therefore be complemented by independent runtime governance.

### Resource Assessment and Resource Enforcement Are Different

An application may satisfy a capacity assessment without having committed resources.

Even committed resources require effective enforcement within the runtime environment.

### Placement and Isolation Are Different

Scheduling a workload onto particular infrastructure is one element of isolation.

Comprehensive isolation also depends on security, identity, network, storage and infrastructure boundaries.

### Desired State Is a Powerful but Sensitive Control Interface

Continuous reconciliation can improve consistency.

However, incorrect or unauthorized desired state can also propagate incorrect changes.

The desired-state interface must itself be governed.

### Declarative Security Properties Are Not Security Evidence

A Boolean value declaring that privileged execution is disabled does not independently prove that the runtime enforces the restriction.

Executable contract tests are valuable, but actual security guarantees require implementation-level and runtime evidence.

### Architecture Should Remain Stable Across Technology Changes

The fundamental requirements for authorization, resource governance, workload identity, isolation, placement and operational verification are not exclusive to Kubernetes.

They are enterprise platform responsibilities.

Specific implementation mechanisms may evolve without invalidating those architectural responsibilities.

---

## 29. Conclusion

An enterprise application platform should not be evaluated only by its ability to deploy and schedule workloads.

It must also be able to establish:

- Which application is being executed.
- Which team owns the workload.
- Which immutable artifact and configuration are intended.
- Whether the deployment has been independently authorized.
- Whether applicable resources have been committed.
- Whether the effective workload satisfies mandatory runtime policy.
- Whether the workload is executing on authorized infrastructure.
- Whether the observed runtime state matches authorized desired state.
- Whether the application satisfies its applicable operational verification requirements.

A06 establishes the architectural foundation for answering these questions.

It introduces an independent runtime admission boundary, abstract isolation classes, policy-constrained placement, continuous reconciliation, versioned runtime contracts, a deterministic offline evaluator and traceable engineering evidence.

The current milestone was locally validated through 117 non-duplicated Python tests across the architecture repository, including 58 A06-specific contract and repository tests.

The central architectural principle is:

**A valid application declaration is not deployment authorization. Capacity eligibility is not committed allocation. Release eligibility is not runtime admission. Successful scheduling is not application health.**

Each responsibility must be established and verified independently.

The next engineering challenge is to translate these architectural boundaries into concrete platform implementations and operational evidence.

---

## Project and Supporting Technical Evidence

**[Enterprise Platform Reference Architecture: Project Overview]({{ '/projects/enterprise-platform-reference-architecture/' | relative_url }})**

The complete A06 architecture and executable reference evidence are available in GitHub.

### Architecture Specifications and Decisions

- [ARC-010: Runtime Workload Governance and Orchestration](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/docs/architecture/10-runtime-workload-governance.md)
- [HLD-005: Governed Runtime Platform](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/docs/hld/HLD-005-runtime-platform.md)
- [ADR-010: Independent Runtime Admission and Policy Enforcement](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/docs/adr/ADR-010-runtime-admission.md)
- [ADR-011: Policy-Constrained Placement and Continuous Reconciliation](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/docs/adr/ADR-011-placement-and-reconciliation.md)
- [Runtime Architecture Diagram](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/docs/assets/diagrams/svg/07-runtime-governance.svg)
- [Editable Graphviz Diagram Source](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/docs/assets/diagrams/src/07-runtime-governance.dot)

### Technical Contracts and Executable Evidence

- [Runtime Contract Documentation](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/contracts/runtime/README.md)
- [RuntimeWorkload Contract](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/contracts/runtime/workload.schema.json)
- [RuntimePolicy Contract](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/contracts/runtime/policy.schema.json)
- [RuntimeDecision Contract](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/contracts/runtime/decision.schema.json)
- [Offline Python Runtime Evaluator](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/contracts/runtime/evaluate.py)
- [Runtime Contract and Negative Tests](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/contracts/runtime/test_runtime.py)

### Reference Fixtures

- [Production Workload](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/contracts/runtime/examples/production-workload.json)
- [Production Runtime Policy](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/contracts/runtime/examples/production-policy.json)
- [Eligible Advisory Decision](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/contracts/runtime/examples/eligible-decision.json)
- [Denied Advisory Decision](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/contracts/runtime/examples/denied-decision.json)

### Governance and Validation

- [Requirements Traceability Register](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/docs/decisions/runtime-traceability.csv)
- [Architectural Risk Register](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/docs/decisions/runtime-risk-register.csv)
- [Repository Validation Tests](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/validation/tests/test_a06.py)
- [Validation Report](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/validation/reports/A06-validation.md)
- [GitHub Actions Validation Workflow](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/.github/workflows/a06-validation.yml)
- [A06 Evidence Index](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/evidence/A06.md)

**[Explore the Enterprise Platform Reference Architecture Repository](https://github.com/dhanvb/enterprise-platform-reference-architecture)**