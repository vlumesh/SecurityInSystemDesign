# Security in System Design

> A practical architecture guide to protecting applications, APIs, distributed services, data, and infrastructure throughout the software lifecycle.

Security is not a feature to add just before release. It influences requirements, service boundaries, identity, data handling, infrastructure, deployment, and operations. This guide explains the core concepts, why they matter, and how to apply them in real system designs.

## Table of Contents

1. [Why Security Matters](#1-why-security-matters)
2. [Security in Distributed Systems](#2-security-in-distributed-systems)
3. [CIA Triad](#3-cia-triad)
4. [Threat Modeling with STRIDE](#4-threat-modeling-with-stride)
5. [Common Attack Vectors](#5-common-attack-vectors)
6. [Common Attacks and Defenses](#6-common-attacks-and-defenses)
7. [Security Across the SDLC](#7-security-across-the-sdlc)
8. [Architectural Security Principles](#8-architectural-security-principles)
9. [Practical Example: Secure Payment API](#9-practical-example-secure-payment-api)
10. [System Design Interview Questions](#10-system-design-interview-questions)
11. [Architecture Review Checklist](#11-architecture-review-checklist)
12. [Key Takeaways](#12-key-takeaways)

---

## 1. Why Security Matters

Security preserves customer trust and protects business operations. Users may not notice well-designed security controls, but breaches, fraud, data exposure, and outages can quickly damage a platform's reputation.

Security is a foundational **non-functional requirement** alongside reliability, scalability, performance, and maintainability. A service that is fast but vulnerable to unauthorized transactions or prolonged attacks is not a successful design.

### 1.1 What architects should protect

- **Sensitive information:** Personal data, payment records, credentials, and business documents.
- **Business operations:** Orders, payments, inventory changes, and administrative actions.
- **System availability:** Critical services during failures and hostile traffic.
- **Trust:** Users and partner systems must be able to rely on the identity, accuracy, and continuity of interactions.

### 1.2 Security is a design responsibility

Security decisions belong in architecture discussions: where trust boundaries exist, which identities can access resources, how data is encrypted, what happens if a component is compromised, and how an incident will be detected and contained.

> **Key takeaway:** Design systems to reduce the likelihood and impact of security failures, not merely to pass a final security checklist.

---

## 2. Security in Distributed Systems

Distributed applications have more communication paths than a single-process application. APIs, message brokers, service calls, databases, object stores, containers, and third-party integrations create additional points of exposure.

### 2.1 Understand the attack surface

An **attack surface** is the set of points through which an attacker may interact with or influence a system.

Typical examples:

- Public API endpoints and login pages.
- Administrative interfaces and remote access services.
- Service-to-service network connections.
- Message queues and event consumers.
- Databases, backups, and object storage.
- CI/CD pipelines, cloud permissions, and third-party dependencies.

Reduce unnecessary exposure. A database that only an application needs should generally not be publicly reachable.

### 2.2 Protect data in transit and at rest

- **In transit:** Use modern TLS for client-to-server and service-to-service connections. Validate certificates and hostnames.
- **At rest:** Encrypt sensitive database records, disks, object storage, and backups as appropriate to the threat model.
- **Keys:** Manage encryption keys separately from application code and restrict access to them.

Encryption helps protect data, but does not replace authorization or secure key management.

### 2.3 Authenticate and authorize every meaningful interaction

- **Authentication:** Establish who or what is making the request.
- **Authorization:** Decide whether that identity may perform the requested action on the specific resource.

An authenticated customer must still be prevented from accessing another customer's order or payment record. For service-to-service calls, use workload identities, scoped credentials, or mutual TLS where appropriate, and enforce authorization at the receiving service.

### 2.4 Secure the runtime environment

Use network segmentation, restricted ports, hardened hosts and containers, least-privilege cloud roles, patch management, and monitoring. Assume one component may eventually be compromised and design boundaries to limit lateral movement.

> **Key takeaway:** A private network is not automatically a trusted network. Verify identities and enforce access controls at each boundary.

---

## 3. CIA Triad

The **CIA triad** provides three core objectives for evaluating security: confidentiality, integrity, and availability.

| Principle | Meaning | Example controls |
| --- | --- | --- |
| **Confidentiality** | Prevent unauthorized disclosure of information | Encryption, access controls, MFA, data classification |
| **Integrity** | Prevent or detect unauthorized or unintended changes | Digital signatures, message authentication codes, database constraints, audit trails |
| **Availability** | Keep services and data accessible to legitimate users | Redundancy, failover, backups, DDoS protection, recovery plans |

### 3.1 Confidentiality

Only authorized identities should access sensitive information. Apply resource-level authorization even after login. Minimize data returned by APIs and avoid logging secrets or full payment details.

**Example:** A banking API checks that the authenticated user is authorized to view the requested account, not merely that a valid token is present.

### 3.2 Integrity

Data should remain accurate and protected from unauthorized modification. Cryptographic hashes can help detect changes when compared with a trusted value; digital signatures or message authentication codes additionally provide authenticity under the appropriate key model.

**Example:** A payment service must not accept an altered amount or recipient simply because the request came from another internal service.

### 3.3 Availability

Critical systems must withstand routine failures and relevant attacks. Use load balancing, redundancy, capacity headroom, backups, recovery procedures, and traffic protection. Autoscaling can help with legitimate spikes but is not sufficient DDoS protection on its own.

**Example:** A payment platform should continue processing requests when an application instance fails, provided dependent services remain available.

> **Key takeaway:** A system is not secure if it protects confidentiality but cannot preserve data integrity or remain available to legitimate users.

---

## 4. Threat Modeling with STRIDE

**Threat modeling** is a structured way to identify what could go wrong before implementation. It focuses security effort on important assets, trust boundaries, and realistic attack paths.

### 4.1 Questions to ask

1. What are the most valuable assets: money, credentials, customer data, or service continuity?
2. Who or what might attack the system?
3. Where can requests, messages, or users cross trust boundaries?
4. What could be spoofed, changed, disclosed, or made unavailable?
5. Which controls reduce the likelihood or impact?
6. What residual risk remains, and who accepts it?

### 4.2 STRIDE categories

| Category | Threat | Example | Possible control |
| --- | --- | --- | --- |
| **S** | Spoofing | Stolen token used to impersonate a user | Strong authentication, token validation, MFA |
| **T** | Tampering | Payment amount changed in a request | Server-side validation, integrity protection |
| **R** | Repudiation | Actor denies a sensitive operation | Protected audit trail, reliable identity attribution |
| **I** | Information disclosure | API returns another customer's data | Resource-level authorization, data minimization |
| **D** | Denial of service | Endpoint flooded with requests | Rate limits, traffic filtering, capacity protection |
| **E** | Elevation of privilege | Standard account gains admin capabilities | Least privilege, server-side authorization |

### 4.3 Practical threat-modeling workflow

1. Draw a data-flow diagram showing users, services, data stores, and external systems.
2. Mark trust boundaries, such as internet-to-API and service-to-database.
3. Identify important assets and entry points.
4. Apply STRIDE to each relevant component and flow.
5. Rate threats by impact and likelihood using a consistent method.
6. Assign mitigations, owners, and verification activities.
7. Revisit the model when integrations, privileges, or architecture change.

**Example:** For a payment API, investigate whether a user can alter the amount, replay a request, access another customer's transaction, or bypass authorization through a background worker.

> **Key takeaway:** Finding a weakness on a design diagram is usually easier and less costly than discovering it after production deployment.

---

## 5. Common Attack Vectors

An **attack vector** is a path an attacker uses to compromise a system. Attackers often exploit straightforward gaps rather than sophisticated vulnerabilities.

### 5.1 Insecure APIs

**Risks:** Missing object-level authorization, weak authentication, unsafe input handling, excessive data exposure, and unbounded requests.

**Controls:** Authenticate requests, authorize each resource and operation, validate inputs, limit response data, and apply appropriate rate limits.

### 5.2 Misconfigured infrastructure

**Risks:** Public cloud storage, exposed database ports, default credentials, excessive cloud roles, and unpatched hosts.

**Controls:** Secure baselines, configuration scanning, infrastructure-as-code reviews, private endpoints, and patching.

### 5.3 Weak identity and session management

**Risks:** Password reuse, missing MFA, insecure sessions, long-lived tokens, and credential leakage.

**Controls:** MFA, secure session cookies, short-lived scoped tokens, rotation, revocation mechanisms, and anomaly detection.

### 5.4 Unnecessary network exposure

**Risks:** Open administrative ports, unused services, broad security groups, and flat networks.

**Controls:** Close unused ports, segment networks, restrict management access, and use least-privilege connectivity.

### 5.5 Supply chain and secrets exposure

**Risks:** Vulnerable packages, compromised build pipelines, hardcoded API keys, and overly privileged deployment credentials.

**Controls:** Dependency scanning, controlled build permissions, secret scanning, protected pipelines, and centralized secret storage.

---

## 6. Common Attacks and Defenses

### 6.1 Distributed Denial-of-Service (DDoS)

**What it is:** An attacker overwhelms a service or its network capacity to disrupt legitimate traffic.

**Impact:** Primarily availability.

**Defenses:** DDoS protection providers, upstream traffic scrubbing, CDN and edge filtering, rate limiting, capacity planning, and tested incident runbooks.

**Architecture note:** Autoscaling alone may increase cost without stopping a large attack.

### 6.2 Man-in-the-Middle (MITM)

**What it is:** An attacker intercepts or modifies communication between parties.

**Impact:** Confidentiality and integrity.

**Defenses:** HTTPS/TLS, proper certificate and hostname validation, secure client configuration, and mTLS for selected service-to-service scenarios. Certificate pinning is a specialized choice with operational trade-offs, not a universal requirement.

### 6.3 Injection attacks

**What they are:** Untrusted input is interpreted as a command or query. SQL injection is a common example.

**Impact:** Potential confidentiality, integrity, and availability compromise.

**Defenses:** Parameterized queries, safe APIs, input validation, least-privilege database accounts, and a WAF as an additional layer rather than a substitute for secure coding.

**Avoid:** Building SQL by concatenating user-supplied strings.

### 6.4 Spoofing

**What it is:** Impersonating a trusted user, service, email sender, IP address, or DNS response.

**Impact:** Undermines identity and trust, often leading to disclosure or tampering.

**Defenses:** Strong identity verification, MFA for users, cryptographic workload identity, token validation, and protocol-specific protections.

### 6.5 Cross-Site Scripting (XSS)

**What it is:** Untrusted content executes as script in another user's browser.

**Defenses:** Context-aware output encoding, safe templating, sanitization when rich HTML is necessary, and Content Security Policy as defense in depth.

### 6.6 Broken access control

**What it is:** A user or service accesses resources or actions beyond its permissions.

**Defenses:** Deny-by-default authorization, object-level checks, least privilege, and tests for cross-user and cross-tenant access.

### Attack-to-control summary

| Attack | Main concern | Primary defenses |
| --- | --- | --- |
| DDoS | Availability | Edge filtering, DDoS mitigation, rate limits |
| MITM | Confidentiality and integrity | TLS, certificate validation |
| SQL injection | Data and system compromise | Parameterized queries, least privilege |
| Spoofing | Identity and trust | Strong authentication, identity verification |
| XSS | Browser-side compromise | Output encoding, safe rendering |
| Broken access control | Unauthorized actions or disclosure | Resource-level authorization |

---

## 7. Security Across the SDLC

**Shift left** means addressing security earlier in development, while continuing security activities after deployment.

| Phase | Security focus | Example activities |
| --- | --- | --- |
| **Requirements** | Define what must be protected | Data classification, compliance needs, risk requirements |
| **Design** | Eliminate architectural weaknesses | Threat modeling, trust boundaries, least privilege |
| **Development** | Avoid common vulnerabilities | Secure coding, code review, dependency hygiene |
| **Testing** | Verify controls and find weaknesses | SAST, DAST, SCA, fuzzing, penetration testing |
| **Deployment** | Protect runtime and delivery pipeline | Secret management, configuration checks, image scanning |
| **Operations** | Detect, respond, and improve | Monitoring, patching, incident response, access reviews |

### 7.1 Requirements and design

Identify sensitive assets, security objectives, data retention rules, and applicable compliance obligations. Map trust boundaries and decide where identity, encryption, and authorization controls belong.

### 7.2 Development

Use parameterized queries, validated inputs, safe output encoding, supported libraries, secure error handling, and peer reviews. Never hardcode credentials or store secrets in source control.

### 7.3 Security testing

- **SAST:** Analyze source or compiled code for security weaknesses.
- **DAST:** Test a running application from the outside.
- **SCA:** Identify vulnerable or risky third-party dependencies.
- **Fuzzing:** Exercise parsers and interfaces with unexpected inputs.
- **Penetration testing:** Assess realistic exploit paths under an authorized scope.

These methods complement rather than replace one another.

### 7.4 Deployment and operations

Use secure CI/CD identities, controlled approvals, managed secrets, hardened images, and configuration validation. After release, monitor security signals, patch vulnerabilities, rotate compromised secrets, and rehearse incident response.

> **Key takeaway:** Security is a continuous engineering and operational responsibility, not a one-time release gate.

---

## 8. Architectural Security Principles

### 8.1 Security by design

Make security requirements explicit during architecture, including data classification, trust boundaries, identity, and failure behavior.

### 8.2 Defense in depth

Apply independent controls so that one failure does not automatically compromise the entire system.

```text
Client
  |
  v
Edge protection / API gateway
  |
  v
Authentication + resource-level authorization
  |
  v
Service identity + network restrictions
  |
  v
Database permissions + encryption + audit logging
```

An API gateway does not replace authorization inside services.

### 8.3 Least privilege

Grant each user, workload, and administrator only the permissions necessary for the task. A reporting service with read-only needs should not have database write privileges.

### 8.4 Zero Trust

**Never trust implicitly; verify explicitly.** Evaluate identity, permissions, and relevant context for access decisions rather than trusting a request merely because it comes from an internal network.

### 8.5 Secure data handling

Encrypt sensitive data in transit and at rest, restrict access to encryption keys, minimize collected data, and define retention and deletion rules. Avoid putting credentials, tokens, or sensitive personal information into logs.

### 8.6 Secure input and output handling

Treat external inputs as untrusted. Validate input against expected formats and business rules; encode output according to its destination context. Input validation alone does not prevent every injection or XSS issue.

### 8.7 Monitoring, logging, and incident response

Collect useful authentication, authorization, configuration, and security events. Protect audit logs against unauthorized modification, alert on suspicious patterns, and maintain clear incident response procedures.

### 8.8 Resilience and recovery

Combine backups, tested restores, failover, bounded retries, timeouts, and DDoS protection. Security incidents can become availability incidents, so recovery planning belongs in security architecture.

---

## 9. Practical Example: Secure Payment API

Consider a payment platform with an API gateway, identity provider, payment service, database, and asynchronous notification worker.

### 9.1 Simplified architecture

```text
Customer / Client
      |
      v
HTTPS + Edge / API Gateway
      |
      v
Payment API -- verifies identity and resource permissions
      |
      +--> Payment database (restricted access, encrypted storage)
      |
      +--> Payment provider (authenticated TLS integration)
      |
      +--> Event queue --> Notification worker

Centralized logs, metrics, traces, and security alerts cover all components.
```

### 9.2 Main risks and controls

| Risk | Control |
| --- | --- |
| User views another customer's payment | Enforce ownership/resource-level authorization |
| Payment amount is manipulated | Validate amount and business rules server-side |
| Client retries and creates duplicate charges | Use an idempotency key and durable request state |
| Service credential is leaked | Managed secrets, scoped identity, rotation and revocation |
| Payment provider becomes unavailable | Timeouts, bounded retries, circuit breaker, reconciliation |
| Sensitive values appear in logs | Redaction, data minimization, logging reviews |
| API receives abusive traffic | Edge filtering, rate limits, anomaly detection |

### 9.3 Example request lifecycle

1. Client establishes a TLS connection.
2. Gateway and API validate the caller's credentials.
3. Payment API authorizes the specific operation and customer resource.
4. Server validates amount, currency, and other business rules.
5. Idempotency handling prevents duplicate processing of the same logical request.
6. Payment service communicates securely with the payment provider.
7. Transaction status is stored with appropriate consistency and audit records.
8. Notification is queued without exposing sensitive payment details.
9. Monitoring detects unusual failures, access patterns, or traffic spikes.

**Architectural trade-off:** Strong consistency is important for payment state, while notification delivery can often be asynchronous. These decisions should be driven by business requirements and failure scenarios.

---

## 10. System Design Interview Questions

A strong security answer explains **risk → architectural control → trade-off → monitoring/verification**.

### 10.1 How would you secure a distributed system?

Start with data classification and trust boundaries. Use authenticated and authorized APIs, workload identity, TLS, secrets management, least-privilege access, network restrictions, and centralized monitoring. Validate the design with threat modeling and security testing.

### 10.2 Authentication vs. authorization?

Authentication establishes identity; authorization decides what that identity can do. A valid token does not automatically grant access to every resource.

### 10.3 How would you secure microservice communication?

Use TLS, workload identity or mTLS where appropriate, per-service authorization, scoped permissions, and network restrictions. Plan certificate or credential rotation and trace cross-service calls.

### 10.4 How would you secure a public API?

Validate identity, authorize each resource, validate input, enforce rate limits, use TLS, minimize data exposure, and monitor suspicious traffic. Consider edge protection and abuse prevention.

### 10.5 How would you protect secrets?

Store secrets in a managed vault, restrict access by workload identity, rotate them, prevent logging, scan repositories, and define revocation procedures.

### 10.6 How would you approach threat modeling?

Draw data flows, identify assets and trust boundaries, apply STRIDE, prioritize risks, assign controls, and verify mitigations through testing and review.

### 10.7 How do you balance security and performance?

Start from the risk and required controls. Measure the impact of TLS, authorization, logging, and network boundaries. Optimize implementation without removing essential safeguards; document accepted residual risk.

### 10.8 How would you respond to a suspected breach?

Follow the incident response plan: detect and triage, contain affected access or workloads, preserve evidence, investigate, eradicate the cause, recover safely, and complete a post-incident review. Escalation and notification obligations depend on applicable policy and law.

---

## 11. Architecture Review Checklist

### Identity and access

- [ ] Users and workloads have appropriate authentication.
- [ ] Authorization is enforced per operation and resource.
- [ ] MFA is applied where appropriate.
- [ ] Roles and service identities follow least privilege.
- [ ] Tokens, sessions, and credentials have suitable lifetimes and revocation paths.

### APIs and communication

- [ ] TLS is used and certificates are validated.
- [ ] Public endpoints validate inputs and enforce appropriate limits.
- [ ] Internal calls do not rely solely on network location for trust.
- [ ] Error responses do not expose sensitive implementation details.
- [ ] Idempotency and replay risks are considered for sensitive operations.

### Data and secrets

- [ ] Sensitive data is classified and minimized.
- [ ] Encryption at rest is applied where required.
- [ ] Keys and secrets are managed securely.
- [ ] Backups and logs do not expose secrets or sensitive records.
- [ ] Retention and deletion requirements are documented.

### Infrastructure and delivery

- [ ] Unused ports and services are disabled.
- [ ] Network access and cloud permissions are restricted.
- [ ] Servers, containers, and dependencies are patched.
- [ ] CI/CD pipelines and deployment identities are protected.
- [ ] Security testing is integrated into delivery.

### Operations and resilience

- [ ] Logs, alerts, and audit trails cover critical security events.
- [ ] Incident response roles and runbooks are defined.
- [ ] Recovery, failover, and backup restores are tested.
- [ ] DDoS and abuse scenarios have been considered.
- [ ] Threat models and access permissions are reviewed after material changes.

---

## 12. Key Takeaways

1. **Security by design:** Include security from requirements and architecture onward.
2. **CIA triad:** Protect confidentiality, integrity, and availability together.
3. **Threat modeling:** Identify attack paths and trust boundaries before they become incidents.
4. **Defense in depth:** Use multiple independent controls and assume individual components can fail.
5. **Strong identity and authorization:** Verify callers and restrict each action and resource.
6. **Secure distributed communication:** Protect APIs, service calls, messages, and data stores.
7. **Shift left and operate securely:** Test early, monitor continuously, patch, and respond.
8. **Make trade-offs explicit:** Balance risk reduction with performance, cost, and maintainability.

> **Final thought:** Secure systems are built through consistent architectural decisions, secure engineering practices, and ongoing operational discipline. The objective is to reduce risk, limit impact, and recover effectively when something goes wrong.

---

## About this guide

Adapted and expanded from the earlier **Security in System Design** discussion into a GitHub-ready learning and architecture reference. The examples are illustrative; production controls should be selected through threat modeling and organizational requirements.
