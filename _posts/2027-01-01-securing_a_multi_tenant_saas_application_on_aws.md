---
title: "Securing a Multi-Tenant SaaS Application on AWS: The Two-Token Defense-in-Depth Architecture"
date: 2027-01-01 18:52:00 +0100
categories: [AWS, Security, Architecture]
tags: [aws, saas, multi-tenancy, cognito, kms, lambda-at-edge, dynamodb, spring-boot, postgresql]
toc: true
---
{% raw %}
## Table of Contents

- [Section 1: The Multi-Tenant Isolation Problem & Why One Token Isn't Enough](#section-1-the-multi-tenant-isolation-problem--why-one-token-isnt-enough)
  - [1.1 Authentication vs. Tenant Context](#11-authentication-vs-tenant-context)
    - [Example](#example)
  - [1.2 The Two-Token Mental Model](#12-the-two-token-mental-model)
    - [Example](#example-1)
- [Section 2: Edge Authentication & Trusted Context Enrichment](#section-2-edge-authentication--trusted-context-enrichment)
  - [2.1 Authenticating at the Edge with Cognito & Lambda@Edge](#21-authenticating-at-the-edge-with-cognito--lambdaedge)
    - [Example](#example-2)
  - [2.2 Enriching Context with DynamoDB](#22-enriching-context-with-dynamodb)
    - [Example](#example-3)
  - [2.3 Asymmetric Signing with AWS KMS (RS256)](#23-asymmetric-signing-with-aws-kms-rs256)
    - [Example](#example-4)
- [Section 3: Backend Cross-Checking & Database Verification](#section-3-backend-cross-checking--database-verification)
  - [3.1 Cross-Checking Both Tokens in Spring Boot](#31-cross-checking-both-tokens-in-spring-boot)
    - [Example](#example-5)
  - [3.2 Authoritative Confirmation in PostgreSQL](#32-authoritative-confirmation-in-postgresql)
    - [Example](#example-6)
- [Section 4: Perimeter Hardening & Private Backend Topology](#section-4-perimeter-hardening--private-backend-topology)
  - [4.1 Layering AWS WAF, API Gateway & Private Load Balancers](#41-layering-aws-waf-api-gateway--private-load-balancers)
    - [Example](#example-7)
  - [4.2 Failure Modes, Monitoring & Incident Containment](#42-failure-modes-monitoring--incident-containment)
    - [Example](#example-8)
- [Section 5: Architecture Interview Defense & Trade-Offs](#section-5-architecture-interview-defense--trade-offs)
  - [5.1 Delivering the End-to-End Request Narrative](#51-delivering-the-end-to-end-request-narrative)
    - [Example](#example-9)
  - [5.2 Defending Key Design Trade-Offs](#52-defending-key-design-trade-offs)
    - [Example](#example-10)

## Section 1: The Multi-Tenant Isolation Problem & Why One Token Isn't Enough

*Understanding why proving user identity only solves half the security equation in B2B SaaS platforms.*

### 1.1 Authentication vs. Tenant Context

In a B2B SaaS platform, knowing *who* a user is only solves half the problem. Every API request must also prove **which tenant** the user belongs to and **what** they are allowed to do inside that tenant.

Relying on a standard identity token alone leaves gaps when tenants get suspended, users switch organizations, or permissions change mid-session.

- **Prevents cross-tenant leakage:** Treats tenant isolation as a mandatory security boundary on every request.
- **Closes revocation gaps:** Avoids trusting stale identity claims when a tenant is deactivated.
- **Clear threat model:** Distinguishes authentication (*who you are*) from authorization (*what you can touch*).

#### Example

Spot the risk of relying on a single identity token in a multi-tenant app:

1. **User Signs In:** A user authenticates via Amazon Cognito and receives a valid JWT access token.
2. **Tenant Suspends:** Minutes later, the user's company fails billing and the tenant is marked inactive.
3. **Stale Token Replay:** The user's Cognito token is still cryptographically valid until it expires.
4. **Add Tenant Verification:** Introduce a trusted tenant-status check so suspended tenants are blocked immediately rather than waiting for token expiry.

### 1.2 The Two-Token Mental Model

The **two-token design** separates *identity* from *trusted runtime context*. Token 1 is the **Amazon Cognito access token** (proving identity). Token 2 is an **intermediate token** signed at the edge containing the user's identity, active tenant, groups, and permissions.

Because the backend requires **both tokens** and cross-checks them against each other, a single stolen or modified token is never enough to gain access.

- **Defense in depth:** Forces an attacker to compromise multiple independent trust layers simultaneously.
- **Tamper resistance:** Any altered tenant ID or permission claim invalidates the cryptographic signature.
- **Clean separation of concerns:** Cognito handles sign-in; the platform layer owns tenant authorization context.

#### Example

Map the two-token contract for an incoming SaaS request:

1. **Token 1 (Identity):** Carry the user's Cognito access token containing `sub` (user ID) and `client_id`.
2. **Token 2 (Context):** Mint a short-lived intermediate token carrying `sub`, `client_id`, `tenant_id`, `groups`, and `permissions`.
3. **Bind Both Together:** Send both tokens on every API call to the Spring Boot backend.
4. **Require Exact Match:** Reject the request immediately if either token is missing or their claims disagree.

## Section 2: Edge Authentication & Trusted Context Enrichment

*Verifying users and minting tenant-aware context at the network edge before requests ever reach the backend.*

### 2.1 Authenticating at the Edge with Cognito & Lambda@Edge

Verifying tokens at the **CloudFront edge** stops unauthenticated traffic before it consumes backend compute or hits databases.

**Amazon Cognito** handles user sign-in and issues tokens, while **Lambda@Edge** intercepts incoming requests to validate token signatures, issuers, and expiration before any content is served.

- **Zero wasted backend load:** Blocks invalid or expired tokens at the global edge.
- **Consistent security gate:** Protects both static frontend assets and downstream API routes uniformly.
- **Fast failure:** Returns `401 Unauthorized` or redirects to sign-in immediately.

#### Example

Verify a Cognito access token inside a Lambda@Edge function:

1. **Intercept Request:** Trigger Lambda@Edge on the CloudFront `viewer-request` event.
2. **Extract Token:** Read the Cognito access token from the `Authorization` header (or HTTP-only cookie).
3. **Validate Signature:** Verify the JWT signature against Cognito's JWKS public keys, issuer (`iss`), and expiration (`exp`).
4. **Fail Closed:** If validation fails, immediately return `401 Unauthorized` without forwarding to the origin.

### 2.2 Enriching Context with DynamoDB

Once Cognito confirms *who* the user is, Lambda@Edge must confirm their tenant is allowed to operate right now.

A low-latency lookup in **Amazon DynamoDB** verifies the tenant is active, then Lambda@Edge assembles the intermediate token containing the user's identity, tenant ID, groups, and fine-grained permissions.

- **Real-time tenant control:** Blocks suspended or offboarded tenants instantly at the edge.
- **Low-latency enrichment:** DynamoDB single-digit millisecond reads keep edge overhead minimal.
- **Authoritative claims:** Downstream services receive verified tenant context instead of trusting browser-supplied headers.

#### Example

Enrich a verified user request with active tenant context from DynamoDB:

1. **Read Tenant Key:** Extract the user's tenant identifier mapped to the verified Cognito `sub`.
2. **Query DynamoDB:** Fetch the tenant record and check `status == "ACTIVE"`.
3. **Reject Inactive Tenants:** Return `403 Forbidden` immediately if the tenant is suspended or deleted.
4. **Build Intermediate Payload:** Assemble the context JSON containing `sub`, `client_id`, `tenant_id`, `groups`, and `permissions`.

### 2.3 Asymmetric Signing with AWS KMS (RS256)

If you sign tokens with a shared symmetric secret (`HS256`), every API that verifies tokens also holds the power to *forge* them.

Signing the intermediate token with an **asymmetric AWS KMS key (`RS256`)** eliminates that risk. The **private key never leaves KMS**, and backend APIs only need the public key to verify signatures.

- **No shared signing secrets:** Eliminates secret distribution and accidental leakage across microservices.
- **Non-repudiation:** Only authorized Lambda@Edge IAM roles can invoke `kms:Sign`.
- **Stateless verification:** APIs verify signatures locally using the cached public key with zero KMS latency per call.

#### Example

Sign and verify the intermediate token using AWS KMS (`RS256`):

1. **Create KMS Key:** Provision an asymmetric RSA signing key (`SIGN_VERIFY`, `RSA_2048`) inside AWS KMS.
2. **Sign at the Edge:** Grant Lambda@Edge `kms:Sign` permission and sign the intermediate JWT header + payload using `RS256`.
3. **Publish Public Key:** Expose the corresponding KMS public key to the Spring Boot backend (or cache it at startup).
4. **Verify Downstream:** Confirm the API validates the intermediate token signature using only the public key.

## Section 3: Backend Cross-Checking & Database Verification

*Enforcing zero-trust validation inside the application tier rather than blindly trusting edge headers.*

### 3.1 Cross-Checking Both Tokens in Spring Boot

Never assume the edge cannot be bypassed or misconfigured. On every API request, **Spring Boot** validates *both* the original Cognito access token and the KMS-signed intermediate token.

Crucially, the filter verifies that the **user ID (`sub`)** and **client ID** match identically across both tokens—defeating token-swapping and replay attacks.

- **Stops token mixing:** Prevents an attacker from pairing one user's Cognito token with another user's context token.
- **Zero-trust API tier:** Enforces cryptographic verification directly inside the application service.
- **Centralized security filter:** Runs uniformly across every controller via Spring Security.

#### Example

Implement dual-token cross-checking in a Spring Security filter:

1. **Verify Both Signatures:** Validate the Cognito token against Cognito JWKS and the intermediate token against the KMS `RS256` public key.
2. **Check Expiration:** Reject the request if either token is expired.
3. **Cross-Check Claims:** Assert `cognito.sub.equals(intermediate.sub)` and `cognito.client_id.equals(intermediate.client_id)`.
4. **Reject Mismatches:** Log a high-severity security event and return `403 Forbidden` if any claim differs.

### 3.2 Authoritative Confirmation in PostgreSQL

Even after cryptographic checks pass, application databases hold the final source of truth for user-to-tenant membership.

Before applying permissions or running business queries, Spring Boot confirms the user's **email and tenant** directly in **PostgreSQL**—ensuring revoked users lose access immediately.

- **Immediate revocation:** Blocks removed users even before short-lived tokens expire.
- **Guaranteed tenant scoping:** Grounds every subsequent SQL query in a verified database record.
- **Audit consistency:** Ensures identity claims always match active relational records.

#### Example

Verify user email and tenant membership in PostgreSQL before executing an endpoint:

1. **Extract Verified Claims:** Pull `email`, `sub`, and `tenant_id` from the cross-checked tokens.
2. **Query Membership Table:** Run a parameterized lookup checking that the user exists, is active, and belongs to `tenant_id`.
3. **Apply Tenant Permissions:** Only after the row is confirmed, load the Spring Security context with the tenant-scoped permissions.
4. **Deny Orphaned Claims:** Return `403 Forbidden` if the user was removed or reassigned in PostgreSQL.

## Section 4: Perimeter Hardening & Private Backend Topology

*Ensuring attackers cannot bypass the edge or reach application servers directly.*

### 4.1 Layering AWS WAF, API Gateway & Private Load Balancers

Strong token verification is undermined if attackers can hit your Spring Boot servers directly over the public internet.

Placing **AWS WAF**, **Amazon API Gateway**, and a **private load balancer** in front ensures backends stay strictly inside private subnets—reachable only through hardened ingress paths.

- **Blocks automated attacks:** AWS WAF filters bots, SQLi, and rate-abuse spikes before API Gateway.
- **No public backend surface:** Spring Boot instances never hold public IP addresses.
- **Enforced edge path:** Prevents attackers from spoofing edge headers directly against app servers.

#### Example

Route multi-tenant API traffic cleanly through a private perimeter:

1. **Attach AWS WAF:** Protect the public API Gateway / CloudFront edge with managed OWASP and rate-based rules.
2. **Wire VPC Link:** Configure API Gateway to forward validated requests exclusively to a private internal Load Balancer.
3. **Isolate App Subnets:** Run Spring Boot tasks/pods in private subnets with security groups accepting traffic *only* from the internal Load Balancer.
4. **Verify Isolation:** Confirm direct internet requests to the backend fail completely.

### 4.2 Failure Modes, Monitoring & Incident Containment

Security layers must **fail closed**. If DynamoDB times out, KMS rejects a signing call, or PostgreSQL is unreachable, the system must deny access—never bypass the check.

Monitoring `sub`/client-ID mismatches and inactive-tenant attempts turns authentication logs into an early warning system for credential theft.

- **Fail-closed safety:** Eliminates accidental open-access bugs during partial AWS outages.
- **Fast threat detection:** Highlights token-tampering or replay attempts immediately.
- **Operational clarity:** Separates KMS/DynamoDB latency issues from application errors.

#### Example

Instrument alerts for the two-token security pipeline:

1. **Enforce Fail-Closed:** Catch exceptions in Lambda@Edge and Spring Boot security filters and return `401`/`403`/`503` without proceeding.
2. **Emit Structured Security Logs:** Log `sub_mismatch`, `client_id_mismatch`, and `inactive_tenant_blocked` with request correlation IDs.
3. **Set CloudWatch Alarms:** Alert on sudden spikes in mismatch events or elevated `kms:Sign` latency.
4. **Run Game-Day Test:** Simulate a suspended tenant in staging and confirm the edge blocks requests immediately.

## Section 5: Architecture Interview Defense & Trade-Offs

*Turning this two-token pattern into a crisp, senior-level system design narrative.*

### 5.1 Delivering the End-to-End Request Narrative

In system design interviews, clarity beats memorizing service trivia. Walk the interviewer through a single request from browser to database so every AWS component has a clear purpose.

- **Structured storytelling:** Follows the exact packet path from edge authentication to database confirmation.
- **Security fluency:** Demonstrates real-world mastery of asymmetric KMS signing (`RS256`) and dual-token binding.
- **Memorable takeaway:** One crisp diagram in words that interviewers can visualize effortlessly.

#### Example

Deliver a 60-second interview answer explaining this two-token architecture:

1. **Edge Auth & Context:** Explain that **Cognito** authenticates the user and **Lambda@Edge** verifies the token, checks **DynamoDB** for an active tenant, and mints an intermediate token with tenant, groups, and permissions.
2. **Asymmetric Signing:** Note that **AWS KMS (`RS256`)** signs the intermediate token so the private key never leaves KMS.
3. **Backend Cross-Check:** Explain that **Spring Boot** validates *both* tokens on every call, confirming `sub` and `client_id` match, and verifies email + tenant in **PostgreSQL**.
4. **Perimeter Defense:** Close by noting **AWS WAF**, **API Gateway**, and a **private load balancer** keep the backend completely off the public internet.

### 5.2 Defending Key Design Trade-Offs

Every strong security control carries a cost. Senior engineers earn credibility by naming **latency, operational complexity, and caching trade-offs** upfront.

- **Nuanced engineering judgment:** Shows you optimize for risk profile rather than blindly over-engineering.
- **Performance awareness:** Explains how caching public keys and short-TTL tenant records keeps p99 latency low.
- **Clear revocation math:** Balances database check cost against immediate tenant isolation guarantees.

#### Example

Address three common follow-up questions in an architecture interview:

1. **Why Not Put Tenant Claims Only in Cognito?** Explain that custom JWT claims can lag behind tenant suspension or permission changes, whereas the intermediate token + DynamoDB check enforces active status immediately.
2. **What About Latency?** Note that APIs cache the KMS public key locally (zero KMS call per API verify), and DynamoDB/PostgreSQL checks add only a few milliseconds in exchange for strong isolation.
3. **What If DynamoDB Fails?** Emphasize that the architecture fails closed—denying requests safely rather than serving unverified tenant traffic.
{% endraw %}
