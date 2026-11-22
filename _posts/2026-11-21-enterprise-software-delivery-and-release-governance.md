---
title: "Designing Enterprise Software Delivery Beyond CI/CD Pipelines"
date: 2026-11-21
permalink: /posts/enterprise-software-delivery-and-release-governance/
categories:
  - Platform Engineering
  - Architecture
tags:
  - Enterprise Architecture
  - Platform Engineering
  - Software Delivery
  - Release Governance
  - CI/CD
  - GitOps
  - Supply Chain Security
  - DevSecOps
  - Kubernetes
  - JSON Schema
  - Python
excerpt: "Why successful CI/CD pipelines are not sufficient proof of release integrity or production authorization, and how I designed an enterprise software delivery architecture using immutable artifact identity, promotion contracts, independent trust boundaries and executable validation."
---

## 1. Introduction: A Successful Pipeline Does Not Mean a Safe Production Release

Consider an enterprise application team preparing a new release of a business-critical API.

The developers commit their changes.

The CI/CD pipeline starts automatically.

The application builds successfully, unit tests pass, the container image is published, and the deployment pipeline reports success.

From the perspective of the pipeline, everything looks successful.

But several questions remain unanswered.

**Is the container image deployed in production the same artifact that was tested?**

**Can the organization prove which source revision and build execution produced that artifact?**

**Were the validation results genuine and associated with the exact artifact being deployed?**

**Was the production change independently authorized?**

**Did the running application reach the intended state?**

A successful pipeline does not automatically answer any of these questions.

This becomes more important as an enterprise moves from a handful of applications to dozens of development teams managing independently released microservices.

Delivery automation improves speed and consistency, but automation without clearly defined trust and authorization boundaries can simply make uncontrolled changes happen faster.

This is the engineering problem I explored in the fifth architecture milestone of my [Enterprise Platform Reference Architecture project]({{ '/projects/enterprise-platform-reference-architecture/' | relative_url }}).

The objective was to design a technology-independent software delivery model connecting:

**Source Revision → Build Execution → Artifact Identity → Release Evidence → Promotion Assessment → Production Authorization → Desired-State Deployment → Runtime Verification**

The current work defines the architecture, technical contracts, decisions, policy demonstrator and automated static checks.

It does not claim that a production delivery system or release-authorization service has been implemented.

---

## 2. Building on the Earlier Platform Architecture

Enterprise software delivery does not exist in isolation.

A platform needs to establish which applications it supports, who owns them, which resources they require and which environments they may consume before deciding how their software should be released.

The preceding milestones addressed those foundations.

### Application Onboarding: A03

A03 established a declarative application onboarding contract.

It captures application identity, ownership, environment, resource requirements, network exposure, data classification and operational expectations.

The central question was:

**What information must an application team provide before the platform can evaluate its requirements?**

The design separated structural validation, policy evaluation, authorization, provisioning and runtime verification.

A valid application declaration was deliberately not treated as deployment authorization.

The design is explained in [Designing an Application Onboarding Contract Between Developers and Platform Engineering]({{ '/posts/designing-an-application-onboarding-contract/' | relative_url }}).

### Platform Consumption: A04

A04 introduced resource-entitlement governance and capacity eligibility.

It addressed:

**Can the platform accommodate the application's declared resource requirements within team entitlements and available environment capacity?**

The model distinguished declared demand, capacity eligibility, committed allocation, runtime enforcement and observed consumption.

A capacity-eligible decision did not create a resource reservation.

The design is explained in [Designing Capacity Admission and Resource Governance for Enterprise Platforms]({{ '/posts/policy-based-platform-consumption-and-capacity-admission/' | relative_url }}).

### Software Delivery: A05

A05 addresses the next architectural question:

**How should the platform identify, evaluate, authorize, deploy and verify a software release?**

The architecture introduces release artifacts, promotion requests, evidence references, environment policies and independent production-authorization boundaries.

These milestones establish an important separation:

| Milestone | Primary Question | What It Does Not Grant |
|---|---|---|
| A03 | Is the application declaration structurally valid and suitable for evaluation? | Deployment authorization |
| A04 | Does requested capacity fit the supplied entitlement and capacity constraints? | Committed capacity reservation |
| A05 | Does a proposed release satisfy selected promotion requirements? | Production authorization or runtime success |

Each milestone contributes a distinct architectural contract.

None should silently assume authority that belongs to another platform component.

---

## 3. The Reference Enterprise Scenario

The reference architecture considers an enterprise with approximately:

- 20 application development teams
- 100 deployable services
- Development, staging and production environments
- Shared platform infrastructure
- Central security and governance requirements
- Independent application release schedules

These numbers are illustrative design assumptions, not observations from a live enterprise deployment.

Each application team needs enough autonomy to build and release software without waiting for a platform engineer to execute routine commands.

At the same time, the enterprise needs consistent controls over what enters production.

That creates a design tension.

If every development team receives unrestricted production deployment credentials, the platform loses meaningful central governance.

If every release requires manual platform intervention, delivery becomes a bottleneck.

The architecture must enable controlled autonomy.

Application teams should be responsible for preparing releasable software.

The platform should provide standardized mechanisms for evaluating release eligibility, verifying evidence, enforcing authorization and reconciling approved deployment state.

Those responsibilities need explicit boundaries.

---

## 4. Why a Conventional CI/CD Pipeline Is Not Enough

A common CI/CD workflow looks like this:

```text
Source Code
    |
    v
Build
    |
    v
Unit Tests
    |
    v
Publish Container Image
    |
    v
Deploy to Production
    |
    v
Pipeline Success
```

There is nothing inherently wrong with this sequence.

The problem arises when its success is interpreted as proof of controls that the pipeline has not actually performed.

Consider five possible failure scenarios.

### Scenario 1: Mutable Artifact Tags

An image is tested under the tag:

`registry.example.org/orders-api:v1.2.0`

The same tag is later overwritten with different content.

The deployment continues referencing `v1.2.0`.

The version label has not changed, but the underlying software may have.

A successful earlier test cannot establish that the newly resolved artifact was the artifact originally tested.

### Scenario 2: Rebuilding Between Environments

The application is built in staging.

A separate build job runs for production using the same source commit.

The two builds may have different dependency versions, timestamps, base images or other inputs.

The source revision matches, but the resulting artifacts may not.

### Scenario 3: Pipeline-Controlled Production Credentials

The same pipeline responsible for building an application also possesses unrestricted production deployment credentials.

A compromised pipeline configuration could potentially bypass intended promotion checks and deploy directly.

A YAML approval step is not an independent security boundary if the same actor can modify the workflow and control the deployment credentials.

### Scenario 4: Unverified Release Evidence

A release record contains a URL claiming that integration tests passed.

The URL is structurally valid.

But no trusted system retrieves or verifies the referenced test result.

The record proves that someone submitted a claim, not that the tests actually ran successfully.

### Scenario 5: Deployment Success Without Runtime Verification

A deployment controller reports that its synchronization operation completed.

The application may still fail readiness checks, crash repeatedly or run an unintended artifact.

A successful synchronization event does not independently establish business functionality or application health.

These scenarios demonstrate why software delivery needs more than an automated sequence of tasks.

It needs explicit identity, evidence, authorization and verification models.

---

## 5. Architectural Decision 1: Identify the Artifact, Not Just Its Version

The first significant design decision was to use immutable artifact identity as the basis for release promotion.

A human-readable release version is useful for communication.

A source revision is useful for traceability.

A build execution identifier is useful for investigating how software was produced.

But none of those identities independently establishes the exact content of the deployable artifact.

For an OCI container artifact, a content digest provides a stronger identity.

A digest-pinned reference looks like:

```text
registry.example.org/orders-api@sha256:<artifact-digest>
```

The digest must come from the actual published artifact.

A digest-pinned OCI reference identifies particular registry content rather than relying solely on a mutable tag.

However, even a correct digest is not proof that the artifact was produced by a trusted builder or that its dependencies are secure.

It establishes artifact identity, not comprehensive supply-chain trust.

### Distinguishing the Different Identities

| Identity | What It Represents |
|---|---|
| Source revision | The source code revision used for the build |
| Build execution | The specific process execution that produced the artifact |
| Artifact digest | The content-addressed identity of the artifact |
| Release identifier | The logical enterprise release record |
| Configuration revision | The deployment configuration selected for a target environment |
| Deployment execution | The attempt to apply authorized desired state |
| Observed runtime identity | The artifact and configuration observed after deployment |

These identifiers form a traceability chain.

They should not be substituted for one another.

This design is documented in [ADR-008: Immutable Release Artifact Identity](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/docs/adr/ADR-008-release-artifact-identity.md).

---

## 6. Build Once, Promote the Same Artifact

The selected architecture favors a build-once, promote-the-same-artifact model.

```text
Source Revision
      |
      v
Controlled Build
      |
      v
Artifact Digest A
      |
      v
Development Validation
      |
      v
Staging Verification
      |
      v
Production Authorization
      |
      v
Production Deployment of Digest A
```

The important invariant is that the application artifact remains the same.

The enterprise should not treat a new production build as equivalent to an earlier staging build simply because both refer to the same source commit.

If rebuilding is necessary, the resulting artifact must be independently identified and evaluated.

### What About Environment-Specific Configuration?

Development, staging and production commonly require different configuration.

Examples include environment endpoints, resource settings, replicas, feature flags and secret references.

These differences should not require rebuilding the application artifact.

The architecture therefore separates:

**Application artifact identity** from **deployment configuration revision**.

The same artifact digest may be used in multiple environments, while each environment has its own governed configuration revision.

A change to production configuration can be security-relevant even when the application artifact remains unchanged.

That is why production approval must ultimately bind to both the artifact and the exact configuration being deployed.

---

## 7. The Logical Software Delivery Architecture

The A05 design identifies the principal components required for governed software delivery.

![Enterprise Software Delivery and Release Governance]({{ '/assets/images/a05-release-promotion.svg' | relative_url }})

*Figure: A05 logical architecture separating application-controlled inputs, offline release assessment and future trusted production controls.*

The architecture defines the following responsibilities.

| Component | Primary Responsibility |
|---|---|
| Source Repository | Maintain identifiable source revisions and change history |
| Build Service | Execute controlled builds and produce artifact metadata |
| Artifact Registry | Store and retrieve content-addressed software artifacts |
| Release Registry | Associate release identity with source, build, artifact and evidence |
| Evidence Verifier | Authenticate and validate required release evidence |
| Promotion Evaluator | Assess a release against environment policy |
| Authorization Service | Verify identities, permissions and approval requirements |
| Desired-State Repository | Maintain governed deployment configuration revisions |
| Deployment Controller | Reconcile authorized desired state with the runtime |
| Runtime Verification and Audit | Compare intended and observed deployment outcomes |

The design intentionally does not require a particular CI/CD or GitOps product.

GitHub Actions, GitLab CI/CD, Jenkins or other build technologies could potentially implement the build capability.

Argo CD, Flux or other reconciliation technologies could implement desired-state deployment.

But the architecture does not assume that adopting one of these products automatically satisfies the enterprise's security and governance requirements.

The product is replaceable.

The responsibility remains.

The complete component design is documented in [HLD-004: Enterprise Software Delivery](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/docs/hld/HLD-004-software-delivery.md).

---

## 8. Architecture Decision 2: Separate Eligibility from Authorization

The second major decision was to distinguish four operations that are often combined in deployment pipelines:

1. Structural contract validation
2. Release and promotion policy assessment
3. Independent production authorization
4. Deployment reconciliation and runtime verification

These operations answer different questions.

### Structural Validation

Does the request conform to the expected contract?

For example, does it include an artifact digest, release identifier, target environment and configuration revision?

### Policy Assessment

Does the supplied release metadata satisfy the applicable promotion rules?

For example, do the release and promotion artifact digests agree, and are the required types of evidence claims present?

### Authorization

Is the authenticated requester entitled to initiate the change, and have the required independent approvals been obtained?

### Runtime Verification

Did the approved change result in the intended software and configuration becoming operational?

A system can pass one stage while failing another.

For example, a release may satisfy every declared policy rule but still lack an authorized production approver.

Similarly, an authorized change may be correctly approved but fail during runtime reconciliation.

An architecture that reports all these states as a single boolean `success` loses essential information.

[ADR-009: Separate Promotion Eligibility, Authorization and Deployment](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/docs/adr/ADR-009-promotion-and-authorization.md) records this separation.

---

## 9. Defining the ReleaseRecord Contract

To make the design testable, I introduced machine-readable contracts.

The first contract is the `ReleaseRecord`.

Its purpose is to describe the identity of a candidate software release.

A simplified extract from the reference fixture is:

```json
{
  "apiVersion": "platform.example.org/v1",
  "kind": "ReleaseRecord",
  "releaseId": "orders-api-2026-11-20",
  "applicationId": "orders-api",
  "source": {
    "repository": "https://github.com/example/orders-api",
    "revision": "bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb"
  },
  "build": {
    "builderId": "https://ci.example.org/builders/controlled-1",
    "runId": "synthetic-run-1001"
  },
  "artifact": {
    "reference": "registry.example.org/orders-api@sha256:aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
    "digest": "sha256:aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"
  }
}
```

This excerpt omits the required provenance reference, evidence entries and creation timestamp for readability. The complete fixture conforms to the published schema.

All identifiers and evidence references in this example are synthetic.

The repeated hexadecimal characters are not measurements of a real build or the digest of an actual published container.

### Why These Fields Matter

The `releaseId` provides a logical enterprise release identifier.

The `source.revision` identifies the source revision associated with the build.

The `build.runId` identifies a build execution.

The `artifact.digest` identifies the expected artifact contents.

The `evidence` records refer to claimed validation results associated with the release.

These relationships are essential for later verification.

But the ReleaseRecord itself remains an untrusted declaration until a separate trusted system verifies the artifact, builder and evidence.

**A field named `provenanceRef` is not proof of provenance.**

That distinction prevents the architecture from confusing well-formed metadata with trusted evidence.

The [complete ReleaseRecord JSON Schema](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/contracts/delivery/release.schema.json) defines the required structure.

---

## 10. Defining the PromotionRequest Contract

The second contract describes a proposed environment promotion.

It identifies the release and artifact that the requester wants to deploy.

It also identifies the target environment, deployment configuration and applicable application declaration.

A simplified example is:

```json
{
  "apiVersion": "platform.example.org/v1",
  "kind": "PromotionRequest",
  "requestId": "promote-orders-prod-001",
  "releaseId": "orders-api-2026-11-20",
  "applicationId": "orders-api",
  "targetEnvironment": "production",
  "artifactDigest": "sha256:aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "configurationRevision": "cccccccccccccccccccccccccccccccccccccccc",
  "onboarding": {
    "revision": 1,
    "sha256": "04432adedf04b017ce33a7a83416cdbd88d35beb003f4d829c72041a52b658f5"
  },
  "policyVersion": "a05-demo-v1",
  "requesterId": "user:release-requester",
  "changeRef": "CHG-2026-001",
  "requestedAt": "2026-11-20T09:00:00Z"
}
```

The promotion request binds several identities together:

- Application
- Release
- Artifact digest
- Target environment
- Configuration revision
- Onboarding declaration revision and digest
- Evaluation policy version
- Claimed requester and change reference

The architecture requires these identities to remain traceable.

The offline implementation checks selected relationships between these fields.

The `configurationRevision` is recorded but is not independently resolved against a trusted configuration repository.

Likewise, `requesterId` is not authenticated by the demonstration.

Those are explicit future integration requirements.

### Why the Contract Does Not Contain an Approval Flag

The request deliberately has no `approved: true` property.

An application-controlled JSON document must not authorize its own production deployment.

Real approval must come from an independently authenticated authorization system.

The [PromotionRequest schema](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/contracts/delivery/promotion-request.schema.json) rejects unknown fields, including an applicant-supplied approval flag.

---

## 11. Defining the PromotionDecision Contract

The third contract records the outcome of the offline policy assessment.

The evaluator returns one of two advisory outcomes:

- `eligible`
- `denied`

A successful example includes:

```json
{
  "kind": "PromotionDecision",
  "evaluationKind": "advisory",
  "outcome": "eligible",
  "reasons": []
}
```

This is an illustrative extract from the complete result.

The full decision also includes the release, request, application, artifact, environment, configuration, onboarding digest and policy version.

The key field is:

`"evaluationKind": "advisory"`

This prevents the result from being mistaken for an authorization token.

A successful offline evaluation means that the supplied documents satisfy the selected demonstration rules.

It does not mean:

- The build was trustworthy.
- The artifact exists in a registry.
- Test results were independently verified.
- An approver authorized deployment.
- Resources were reserved.
- The desired state was committed.
- The application is operational.

The [complete PromotionDecision schema](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/contracts/delivery/decision.schema.json) defines the output interface and its reason codes.

---

## 12. Environment-Specific Promotion Rules

Not every environment requires the same release controls.

Development environments often prioritize rapid feedback.

Staging environments provide controlled validation before production.

Production requires stronger trust, authorization and operational safeguards.

The offline reference policy uses the following illustrative evidence requirements.

| Environment | Required Evidence Claims |
|---|---|
| Development | Passing unit-test claim |
| Staging | Passing unit-test and integration-test claims |
| Production | Passing unit-test, integration-test and staging-verification claims |

This example is intentionally limited.

A real enterprise would likely require additional policy inputs depending on workload sensitivity and organizational requirements.

Possible requirements include verified build provenance, security scanning, vulnerability exceptions, artifact signatures, change approval, release windows and stronger separation-of-duties controls.

These are not implemented in the current reference evaluator.

### The Important Trust Distinction

The evaluator checks whether evidence entries are present, whether their declared results say `passed`, and whether their subject digests match the release.

It does not contact the systems referenced by the evidence URIs.

Therefore, passing the example policy cannot establish that the tests actually ran.

This is a deliberate boundary between **declared evidence consistency** and **trusted evidence verification**.

A production policy service should consume verified evidence from controlled systems rather than treating arbitrary applicant-provided JSON as authoritative.

---

## 13. Implementing the Offline Python Evaluator

The repository includes a small Python evaluator that consumes three inputs:

1. ReleaseRecord
2. PromotionRequest
3. Existing A03 application declaration

The evaluator first validates all three documents against their corresponding JSON Schemas.

It then applies selected identity and evidence consistency checks.

One important rule compares the requested artifact digest with the artifact digest recorded in the release:

```python
deny_if(
    request["artifactDigest"] != release["artifact"]["digest"],
    "ARTIFACT_DIGEST_MISMATCH"
)
```

Another rule verifies that the release artifact reference is consistent with its declared digest:

```python
deny_if(
    not release["artifact"]["reference"].endswith(
        "@" + release["artifact"]["digest"]
    ),
    "ARTIFACT_REFERENCE_MISMATCH"
)
```

The evaluator also checks relationships involving:

- Release identifiers
- Application identifiers
- Onboarding revision
- Onboarding declaration digest
- Target environment
- Required declared evidence
- Declared evidence subject digests
- Duplicate evidence types

### Reusing the A03 Declaration

The evaluator does not create a second application onboarding model.

It reuses the canonical A03 schema and declaration.

This is important because introducing an unrelated application-identity contract in every architecture milestone would create inconsistencies across the platform.

The A05 demonstrator uses the same Python JSON digest encoding method established in A04.

This produces repeatable hashes within the reference implementation.

It is not a standardized interoperable canonical-JSON signature format.

A production protocol would need a precisely defined serialization standard and independent authentication of the declaration.

### A Deliberate Simplification

The current evaluator requires the promotion request's target environment to match the supplied A03 declaration's target environment.

Therefore, evaluating the same artifact for another environment requires an applicable declaration for that environment.

The artifact can remain unchanged while the target declaration and deployment configuration differ.

In a production design, this relationship must be governed by an authoritative application/environment configuration source.

The evaluator demonstrates consistency checks, not a complete environment promotion controller.

The implementation is available in [contracts/delivery/evaluate.py](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/contracts/delivery/evaluate.py).

---

## 14. Worked Example: An Eligible Production Promotion

The synthetic reference scenario uses an application named `orders-api`.

The release record identifies an artifact using the following illustrative digest:

```text
sha256:aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
```

The promotion request identifies the same artifact digest.

The application ID and release ID agree.

The A03 declaration revision and digest match the supplied application declaration.

The requested environment is production.

The release record contains passing unit-test, integration-test and staging-verification claims bound to the declared artifact digest.

Run the evaluator from the repository root:

```bash
python contracts/delivery/evaluate.py \
  --release contracts/delivery/examples/release.json \
  --request contracts/delivery/examples/production-promotion.json \
  --declaration contracts/examples/valid-production.json
```

The result contains:

```json
{
  "evaluationKind": "advisory",
  "targetEnvironment": "production",
  "policyVersion": "a05-demo-v1",
  "outcome": "eligible",
  "reasons": []
}
```

This is the expected advisory result for the supplied reference inputs.

The CLI returns exit code `0`.

It is important not to overinterpret this result.

The input records contain synthetic test evidence references.

No actual production deployment occurred, and no trusted release verifier authenticated the records.

The result demonstrates selected internal contract consistency.

Nothing more should be inferred from it.

---

## 15. Negative Scenario: The Artifact Digest Changes

Negative tests are particularly useful in architecture work because they expose whether the declared boundaries have executable meaning.

Consider a promotion request where the release record identifies:

```text
sha256:aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
```

But the promotion request identifies:

```text
sha256:dddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddd
```

The two digests differ.

Even if every test-evidence entry claims success, the proposed promotion no longer identifies the artifact recorded by the release.

The evaluator returns:

```json
{
  "evaluationKind": "advisory",
  "outcome": "denied",
  "reasons": [
    "ARTIFACT_DIGEST_MISMATCH"
  ]
}
```

The CLI returns exit code `3` for a structurally valid but denied request.

This demonstrates a useful invariant:

**A promotion request must not silently substitute another artifact while retaining the same release identity.**

### Other Negative Scenarios

The test suite also evaluates:

- Mutable container references such as `latest`
- Incorrect release identifiers
- Incorrect application identities
- Modified onboarding declarations
- Missing required evidence claims
- Failed required evidence claims
- Evidence subject digest mismatches
- Duplicate evidence types
- Unsupported policy versions
- Unrecognized applicant approval fields

Malformed requests are rejected without issuing an eligibility decision.

This is a different outcome from a valid request that fails an applicable policy rule.

The distinction matters when designing reliable interfaces for future platform integration.

---

## 16. Why Production Authorization Must Remain Independent

A major architectural risk occurs when the same system can generate the release, declare evidence, approve the release and deploy it.

Such a design may appear automated, but it offers limited protection against compromise of that system.

The A05 architecture separates build and release assessment from production authorization.

A future authorization service must establish:

- The authenticated identity of the requester
- The requester's permitted application and environment scope
- The required approver identities and roles
- Applicable separation-of-duties requirements
- Approval validity, expiry and revocation
- The exact release and artifact being approved
- The approved deployment configuration revision
- The applicable policy version and change reference

An approval for one artifact must not be reusable for a different artifact.

An approval for one configuration revision must not silently authorize another configuration revision.

An approval for staging must not automatically become production authorization.

### Restricting Deployment Credentials

The deployment system should be able to apply only changes that have passed the applicable governance boundaries.

A general-purpose application build job should not possess unrestricted production deployment credentials.

GitOps may help enforce a separation between build automation and runtime reconciliation.

However, GitOps alone is insufficient if application teams can directly modify protected production desired state or bypass the controller using separate privileged credentials.

The authorization boundary depends on repository protection, trusted identity, controller privileges and enforcement architecture.

Those controls remain future implementation requirements in this project.

---

## 17. Deployment Success Is Not Runtime Success

Suppose a production deployment was correctly authorized.

The deployment controller applies the intended configuration.

Its reconciliation operation finishes successfully.

Is the release successful?

Not necessarily.

The intended container might fail to start.

The application may run but fail readiness checks.

The container may resolve to an unexpected artifact.

The application may respond to health checks while failing critical business functions.

These conditions require different verification mechanisms.

The architecture distinguishes three outcomes.

| Outcome | Meaning |
|---|---|
| Authorization successful | The change was permitted by the applicable controls |
| Reconciliation successful | The deployment controller applied or synchronized intended state |
| Runtime verification successful | The observed workload met defined artifact identity and operational acceptance criteria |

These outcomes should be recorded separately.

For example, a production release could be authorized and successfully reconciled but fail readiness verification.

That should be reported as a deployment/runtime problem, not as an entirely successful release.

The current A05 reference implementation documents these requirements but does not deploy or inspect a live workload.

---

## 18. Rollback Is a New Controlled Change

Rollback is often treated as simply reapplying an older image tag.

That approach ignores the fact that the surrounding environment may have changed.

A previous artifact may depend on an older configuration, database schema, API contract or external service behavior.

Restoring a previously successful artifact does not automatically make the complete application state safe.

The architecture therefore treats rollback as a new governed deployment action.

The intended rollback should identify:

1. The previous artifact digest
2. The compatible configuration revision
3. The applicable application declaration
4. Current policy and authorization requirements
5. Relevant data compatibility constraints
6. The expected runtime verification criteria

Historical release records must remain unchanged.

Rollback should not erase evidence of the failed release or the recovery decision.

Data recovery, destructive schema rollback and restoration of persistent state require additional operational controls.

These are not solved by selecting an older container image.

---

## 19. Architecture Decisions and Trade-offs

The reference architecture records two primary decisions.

### ADR-008: Immutable Artifact Identity

The selected approach is to identify release artifacts through immutable digests and preserve artifact identity across environment promotion.

The alternatives included mutable tags, source-commit-only deployment references and independent per-environment rebuilds.

The decision improves traceability but introduces requirements for artifact retention, trusted registry access and provenance verification.

### ADR-009: Independent Promotion Authorization

The selected approach separates advisory promotion assessment from authenticated production authorization and deployment reconciliation.

Alternatives included allowing a single application pipeline to build and deploy directly, treating successful tests as implicit authorization and relying on desired-state reconciliation without independent change governance.

The decision provides clearer responsibility boundaries but requires additional identity, policy, approval and audit integrations in production.

These are deliberate trade-offs.

A more controlled architecture has more components and interfaces to operate.

The objective is not to maximize the number of services.

It is to establish independently enforceable guarantees where the enterprise requires them.

The decisions are recorded in the repository's [Architecture Decision Records](https://github.com/dhanvb/enterprise-platform-reference-architecture/tree/main/docs/adr).

---

## 20. Validation Strategy and Observed Results

A05 includes an executable reference implementation rather than relying only on architecture diagrams.

The static validation covers three areas.

### Contract Validation

JSON Schema Draft 2020-12 checks the structure of release records, promotion requests and advisory decisions.

Selected malformed documents are rejected.

### Policy Behavior

Python tests exercise positive and negative scenarios involving identity relationships, artifact digests, evidence claims and environment-specific rules.

### Repository Consistency

Repository-level tests verify the presence of required architecture artifacts, requirement mappings, risk records and documentation links.

The architecture diagram is maintained as editable Graphviz DOT and rendered to SVG.

### Local Test Results

The local validation results recorded during the A05 implementation were:

| Test Group | Result |
|---|---|
| A05 release and promotion contract tests | 16 passed |
| A02–A05 repository validation tests | 18 passed |
| A03 onboarding contract regression | 12 passed |
| A04 consumption contract regression | 13 passed |
| A05 rendered SVG presence check | Confirmed |

**Total Python test executions: 59 passed locally.**

The A05 code was committed to the GitHub repository in commit [`648e3537a701413d718617a2e85ac4edcfdc0b3f`](https://github.com/dhanvb/enterprise-platform-reference-architecture/commit/648e3537a701413d718617a2e85ac4edcfdc0b3f).

The committed validation report must be updated with the verified GitHub Actions run result before a successful CI baseline is claimed.

Local test execution and a pushed Git commit are not substitutes for that record.

### What the Tests Establish

The tests provide evidence that selected schemas and policy checks behave as expected for the tested inputs.

They demonstrate request binding, negative-case handling and repeatable offline outcomes.

They do not prove that external build evidence was authentic or that production authorization and deployment controls function.

That separation is essential to the credibility of the engineering evidence.

---

## 21. What Is Still Missing for Production Implementation?

The current A05 architecture identifies the platform components and contracts, but several important guarantees require real integration.

### Trusted Software Provenance

A release must be associated with verifiable information about how it was built and by which trusted builder.

An application-provided URL or builder name is not sufficient.

Future integration should examine build attestations, their artifact subjects and the applicable trust roots.

### Artifact Registry Verification

The release registry must resolve the exact published artifact and enforce appropriate storage, access and retention requirements.

### Trusted Evidence Assessment

Test evidence must be retrieved or verified from authorized systems.

Production policy should not rely entirely on an applicant's claim that tests passed.

### Identity and Authorization

Production changes require authenticated identities, authorization policies and independently enforceable approval decisions.

### Protected Desired-State Changes

Approval must bind to an exact deployment configuration revision.

Repository protection and reconciliation-controller permissions must prevent bypassing the promotion process.

### Capacity Admission Integration

The platform should integrate with A04's future authoritative capacity and allocation controls.

Advisory capacity eligibility is not sufficient to commit new production resource allocations.

### Runtime Verification

The platform must compare intended and observed artifact identity, check readiness and record release outcomes.

### Recovery and Audit

Deployment and recovery operations require attributable decisions, durable audit records and tested rollback procedures.

These are implementation and operational work items.

They should not be reported as completed simply because architecture contracts exist.

---

## 22. Architectural Risks and Traceability

A05 records fourteen architecture requirements, A05-R01 through A05-R14.

They cover software identity, evidence references, promotion binding, independent authorization, desired-state governance, runtime verification, rollback and auditability.

Each requirement is mapped to either design evidence, a static test or a future integration/runtime verification activity.

The accompanying risk register identifies concerns including:

- Mutable artifact references
- Forged build metadata
- Unverified test evidence
- Applicant self-approval
- Approval replay after configuration changes
- Production deployment credential bypass
- Staging/production artifact mismatches
- Reconciliation failures reported as success
- Incompatible rollback
- Lost or modified audit records

A risk register is not evidence that the risk has been mitigated in production.

Its purpose here is to make the expected control, verification activity and outstanding gap explicit.

The complete records are available in the [A05 Requirements Traceability Register](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/docs/decisions/delivery-traceability.csv) and [A05 Risk Register](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/docs/decisions/delivery-risk-register.csv).

---

## 23. What I Learned from This Architecture Exercise

The most important outcome of A05 was not the Python evaluator.

It was establishing which software delivery responsibilities must remain independent.

Before those boundaries are defined, it is easy to assume that a single successful CI/CD workflow represents a successful and authorized production release.

The architecture demonstrates why that assumption is incomplete.

Artifact identity, release evidence, eligibility, approval, deployment and runtime health represent distinct claims.

A successful result in one domain does not establish the others.

The exercise also highlighted limits in machine-readable contracts.

A JSON Schema can reject an invalid artifact digest format.

A Python evaluator can detect that two digest strings are different.

Neither mechanism proves that the artifact exists in a trusted registry or that its build was secure.

Similarly, a promotion request can identify a configuration revision, but that identity is not authoritative until the configuration is retrieved and checked through a trusted mechanism.

These limitations are not reasons to avoid contracts.

They explain where contracts end and where authenticated, independently enforced platform controls must begin.

---

## 24. Conclusion

An enterprise software delivery platform should not be evaluated only by how quickly it builds and deploys applications.

It should also be able to answer:

- Which exact artifact was built?
- Which source and build execution produced it?
- Which evidence was required and independently verified?
- Which artifact and configuration were proposed for production?
- Who authorized that exact change?
- What desired state was applied?
- What artifact and application state were observed after deployment?
- How can the organization investigate or recover from a failed release?

A05 establishes the architectural foundation for answering these questions.

It introduces digest-bound release identities, versioned promotion contracts, a deterministic offline policy evaluator, documented trust boundaries, architecture decisions, negative tests and traceable requirements.

The central architectural principle is:

**A successful build is not a verified release. An eligible release is not an authorized deployment. A successful deployment operation is not proof of application health.**

The current milestone is a documented and locally tested reference design.

The next engineering challenge is to implement the independent trust, authorization, desired-state and runtime controls needed to turn that design into a production-capable software delivery system.

---

## Project and Supporting Technical Evidence

**[Enterprise Platform Reference Architecture: Project Overview]({{ '/projects/enterprise-platform-reference-architecture/' | relative_url }})**

The complete A05 architecture and executable evidence are available in GitHub.

### Architecture and Decisions

- [ARC-009: Enterprise Software Delivery and Release Governance](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/docs/architecture/09-enterprise-software-delivery.md)
- [HLD-004: Software Delivery](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/docs/hld/HLD-004-software-delivery.md)
- [ADR-008: Immutable Release Artifact Identity](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/docs/adr/ADR-008-release-artifact-identity.md)
- [ADR-009: Promotion and Authorization](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/docs/adr/ADR-009-promotion-and-authorization.md)
- [Software Delivery Architecture Diagram](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/docs/assets/diagrams/svg/06-release-promotion.svg)

### Technical Contracts and Validation

- [ReleaseRecord Contract](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/contracts/delivery/release.schema.json)
- [PromotionRequest Contract](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/contracts/delivery/promotion-request.schema.json)
- [PromotionDecision Contract](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/contracts/delivery/decision.schema.json)
- [Offline Python Evaluator](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/contracts/delivery/evaluate.py)
- [Contract and Negative Tests](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/contracts/delivery/test_delivery.py)
- [GitHub Actions Workflow](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/.github/workflows/a05-validation.yml)

### Governance and Evidence

- [Architecture Requirements Traceability](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/docs/decisions/delivery-traceability.csv)
- [Architectural Risk Register](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/docs/decisions/delivery-risk-register.csv)
- [Validation Report](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/validation/reports/A05-validation.md)
- [A05 Evidence Index](https://github.com/dhanvb/enterprise-platform-reference-architecture/blob/main/evidence/A05.md)

**[Explore the Enterprise Platform Reference Architecture Repository](https://github.com/dhanvb/enterprise-platform-reference-architecture)**