---
title: "OWASP API Security Top 10: An Engineer's Guide to Architecture & Prevention"
date: 2026-12-30 08:54:00 +0100
categories: [Security, Backend Engineering]
tags: [api-security, owasp, architecture, authentication, authorization, devsecops]
toc: true
---
{% raw %}
## Table of Contents

- [Section 1: Broken Authorization & Identity Foundations](#section-1-broken-authorization--identity-foundations)
  - [1.1 Broken Object Level Authorization (BOLA)](#11-broken-object-level-authorization-bola)
    - [Example](#example)
  - [1.2 Broken Authentication & Token Hygiene](#12-broken-authentication--token-hygiene)
    - [Example](#example-1)
  - [1.3 Broken Function Level Authorization (BFLA)](#13-broken-function-level-authorization-bfla)
    - [Example](#example-2)
- [Section 2: Data Exposure & Business Logic Abuse](#section-2-data-exposure--business-logic-abuse)
  - [2.1 Broken Object Property Level Authorization](#21-broken-object-property-level-authorization)
    - [Example](#example-3)
  - [2.2 Unrestricted Access to Sensitive Business Flows](#22-unrestricted-access-to-sensitive-business-flows)
    - [Example](#example-4)
- [Section 3: Resource Exhaustion & Server-Side Risks](#section-3-resource-exhaustion--server-side-risks)
  - [3.1 Unrestricted Resource Consumption](#31-unrestricted-resource-consumption)
    - [Example](#example-5)
  - [3.2 Server-Side Request Forgery (SSRF)](#32-server-side-request-forgery-ssrf)
    - [Example](#example-6)
- [Section 4: Configuration, Inventory & Third-Party Trust](#section-4-configuration-inventory--third-party-trust)
  - [4.1 Security Misconfiguration](#41-security-misconfiguration)
    - [Example](#example-7)
  - [4.2 Improper Inventory Management](#42-improper-inventory-management)
    - [Example](#example-8)
  - [4.3 Unsafe Consumption of Third-Party APIs](#43-unsafe-consumption-of-third-party-apis)
    - [Example](#example-9)

## Section 1: Broken Authorization & Identity Foundations

*Why most critical API breaches happen when authentication succeeds, but authorization checks are missing.*

### 1.1 Broken Object Level Authorization (BOLA)

BOLA occurs when an API accepts a resource ID from the client (like `/api/invoices/1042`) and fetches it directly from the database without verifying whether the authenticated user actually owns that object.

Because attackers can simply increment sequential IDs or swap UUIDs, BOLA remains the single most common and severe API vulnerability in production systems.

* **Prevents horizontal privilege escalation:** Stops User A from reading or modifying User B's records.
* **Enforces tenant isolation:** Keeps multi-tenant SaaS data strictly separated at the query layer.
* **Reduces blast radius:** Even a valid logged-in session cannot enumerate other accounts.

#### Example

Fix a vulnerable invoice lookup endpoint by binding ownership directly into the database query:

1. **Identify the Flaw:** Spot queries like `SELECT * FROM invoices WHERE id = $1` that ignore the caller's identity.
2. **Extract Verified Identity:** Pull `user_id` exclusively from the verified JWT or session cookie—never from request headers or JSON bodies.
3. **Scope the Query:** Update the SQL to `SELECT * FROM invoices WHERE id = $1 AND owner_id = $2`.
4. **Return Consistent Errors:** Return `404 Not Found` if no row matches so attackers cannot probe which IDs exist.

### 1.2 Broken Authentication & Token Hygiene

Authentication APIs are constantly targeted by credential stuffing, weak JWT signing configurations, and leaked long-lived tokens.

When an engineer skips signature algorithm enforcement, allows `none` algorithms, or issues access tokens that never expire, attackers can forge identities or hijack sessions indefinitely.

* **Stops identity spoofing:** Guarantees tokens are cryptographically verified on every request.
* **Limits stolen token value:** Short-lived access tokens paired with rotated refresh tokens shrink exposure windows.
* **Resists brute-force attacks:** Slows down automated password guessing.

#### Example

Harden a JWT-based login and verification pipeline:

1. **Hash Passwords Properly:** Store passwords with `argon2id` or `bcrypt`—never fast hashes like SHA-256 or MD5.
2. **Enforce Short Lifetimes:** Issue access tokens valid for 15 minutes (`exp`) and store revocable refresh tokens in an `HttpOnly`, `Secure` cookie.
3. **Pin Verification Algorithms:** Explicitly pass `algorithms: ['RS256']` (or your chosen algorithm) when verifying JWTs to block algorithm-confusion attacks.
4. **Protect Login Endpoints:** Add progressive rate limiting and account lockout notices after repeated failed attempts.

### 1.3 Broken Function Level Authorization (BFLA)

BFLA happens when administrative or privileged endpoints (like `DELETE /api/users/99`) rely on frontend UI hiding instead of backend role enforcement.

Attackers routinely inspect JavaScript bundles or guess REST routes to invoke admin actions directly using a standard user token.

* **Prevents vertical privilege escalation:** Stops regular users from performing admin operations.
* **Centralizes policy checks:** Moves role enforcement into reusable middleware rather than ad-hoc `if` statements.
* **Secure by default:** Denies access unless a route explicitly declares the required permission.

#### Example

Protect an administrative endpoint using role-based middleware:

1. **Deny by Default:** Require every route under `/api/admin/*` to pass through an `authorizeRole('admin')` middleware.
2. **Verify Server-Side Claims:** Check the user's roles from the database or verified server-side session rather than trusting client-supplied flags like `isAdmin: true`.
3. **Return `403 Forbidden`:** Immediately reject unauthorized callers before executing any controller logic.
4. **Write Negative Tests:** Add an automated integration test asserting that a standard user token receives `403` on every admin route.

## Section 2: Data Exposure & Business Logic Abuse

*Protecting sensitive object fields and preventing automated abuse of legitimate application workflows.*

### 2.1 Broken Object Property Level Authorization

This vulnerability combines excessive data exposure (returning an entire database row, including internal fields) with mass assignment (allowing clients to overwrite protected fields like `role` or `account_balance`).

Relying on the frontend to "only display safe fields" or "only send editable fields" leaves the underlying JSON API completely exposed.

* **Eliminates data leaks:** Returns only explicit allowlisted fields to each client role.
* **Blocks mass assignment:** Prevents attackers from injecting `{"role": "admin"}` into a profile update request.
* **Decouples schema from API:** Lets internal database columns evolve without breaking external contracts.

#### Example

Replace raw ORM responses and updates with explicit Data Transfer Objects (DTOs):

1. **Define Input Schema:** Use a validator (like Zod or Pydantic) on `PATCH /api/profile` that accepts *only* `display_name` and `bio`.
2. **Strip Unknown Fields:** Reject or strip any extra properties like `is_verified` or `role` before passing data to the ORM.
3. **Define Output DTO:** Map database results explicitly to `{ id, display_name, bio }` before serializing the JSON response.
4. **Verify in Tests:** Confirm `PATCH` with `{"role": "admin"}` does not mutate the database column.

### 2.2 Unrestricted Access to Sensitive Business Flows

Even when an API has zero coding bugs, attackers can automate legitimate workflows—such as buying out limited concert tickets, spamming referral bonuses, or scraping pricing data—to cause severe business damage.

Engineering defenses require understanding the *business value* of each endpoint, not just its HTTP status codes.

* **Protects revenue:** Stops automated bots from draining inventory or promo codes.
* **Preserves fair UX:** Ensures real human customers can complete critical flows during traffic spikes.
* **Reduces fraud costs:** Adds friction selectively to high-risk actions without slowing down normal browsing.

#### Example

Defend a limited-stock checkout endpoint against scalping bots:

1. **Map Sensitive Flows:** Flag endpoints tied to money, inventory, or invitations (`POST /api/checkout`, `POST /api/coupons/redeem`).
2. **Apply Business-Aware Limits:** Limit checkout attempts per user ID *and* per shipping address/payment fingerprint—not just IP address.
3. **Add Step-Up Verification:** Trigger a CAPTCHA or one-time verification code when velocity spikes abnormally.
4. **Enforce Idempotency:** Require an `Idempotency-Key` header so replayed purchase requests never trigger duplicate charges.

## Section 3: Resource Exhaustion & Server-Side Risks

*Keeping your infrastructure available and isolating internal network services from untrusted URLs.*

### 3.1 Unrestricted Resource Consumption

Every API request consumes CPU, memory, database connections, or paid third-party quotas (like SMS gateways and LLM APIs).

Without strict limits on request rates, payload sizes, and pagination depth, a single client can degrade performance or trigger massive cloud bills.

* **Prevents denial of service:** Keeps API latency predictable under traffic spikes.
* **Caps cloud costs:** Stops runaway pagination or abusive SMS/email triggers.
* **Enforces fair usage:** Guarantees noisy neighbors cannot starve other customers.

#### Example

Add layered resource protection to a search and export API:

1. **Cap Payload Size:** Configure your HTTP server to reject JSON bodies larger than `1MB` with `413 Payload Too Large`.
2. **Enforce Max Pagination:** Clamp `limit` query parameters with `Math.min(requestedLimit, 100)` so nobody can request `limit=1000000`.
3. **Add Rate Limiting:** Apply a token-bucket limiter at the API gateway (e.g., 60 requests/minute per user) returning `429 Too Many Requests`.
4. **Set Timeouts:** Enforce strict query and outbound HTTP timeouts (e.g., 5 seconds) to free worker threads quickly.

### 3.2 Server-Side Request Forgery (SSRF)

SSRF occurs when an API fetches a URL supplied by a user—such as a webhook destination, avatar importer, or PDF generator—without validating where that URL resolves.

Attackers exploit this to make your server reach internal-only services like cloud metadata endpoints (`169.254.169.254`), internal Redis instances, or private admin panels.

* **Protects cloud credentials:** Blocks access to EC2/cloud metadata IAM tokens.
* **Shields private networks:** Prevents external users from scanning internal VPC microservices.
* **Secures outbound traffic:** Ensures servers only talk to expected, public destinations.

#### Example

Secure a webhook URL validation feature against SSRF:

1. **Allowlist Schemes & Ports:** Accept only `https://` URLs on port `443`.
2. **Resolve & Block Private IPs:** Resolve the domain's IP address *before* connecting and reject loopback (`127.0.0.0/8`), private RFC 1918 ranges, and link-local metadata IPs (`169.254.169.254`).
3. **Disable Redirects:** Turn off automatic HTTP redirects on the HTTP client so a public URL cannot redirect into your internal network.
4. **Isolate Egress:** Route outbound webhook fetches through a restricted proxy with firewall rules blocking internal subnets.

## Section 4: Configuration, Inventory & Third-Party Trust

*Eliminating operational blind spots, forgotten endpoints, and unvalidated external data.*

### 4.1 Security Misconfiguration

Secure code still fails when deployed with overly permissive CORS (`Access-Control-Allow-Origin: *` with credentials), verbose stack traces in production responses, or default cloud permissions.

Standardizing configuration as code ensures security headers and environment defaults remain consistent across deployments.

* **Eliminates information leaks:** Hides database versions, framework internals, and file paths from attackers.
* **Hardens browser boundaries:** Proper CORS and TLS settings prevent cross-origin data theft.
* **Repeatable security:** Automated checks catch drifted headers before code reaches production.

#### Example

Run a baseline production hardening pass on an Express/REST API:

1. **Disable Stack Traces:** Return generic JSON error bodies (`{ error: "Internal server error", requestId }`) when `NODE_ENV === 'production'`.
2. **Restrict CORS:** Replace wildcard origins with an explicit allowlist of your trusted frontend domains.
3. **Enable Security Headers:** Add `Strict-Transport-Security`, `X-Content-Type-Options: nosniff`, and `Cache-Control: no-store` on sensitive endpoints.
4. **Scan in CI:** Add an automated configuration check to block insecure defaults from merging.

### 4.2 Improper Inventory Management

Shadow APIs—forgotten `v1` endpoints, staging APIs left on the public internet, or undocumented debug routes—often lack modern authentication and rate limiting.

Attackers intentionally search for older versions because teams patch `v2` while leaving `v1` connected to the exact same production database.

* **Shrinks attack surface:** Retires unused endpoints before attackers discover them.
* **Improves governance:** Keeps OpenAPI specifications synchronized with live routes.
* **Enables faster incident response:** Teams immediately know which services expose sensitive data.

#### Example

Establish a lightweight API inventory and deprecation workflow:

1. **Generate OpenAPI Specs:** Export your live routes to an OpenAPI YAML file automatically on every build.
2. **Tag Lifecycle Status:** Label every API version as `active`, `deprecated`, or `retired`.
3. **Set Sunset Headers:** Add `Deprecation` and `Sunset` HTTP headers to `v1` endpoints and monitor traffic logs until usage hits zero.
4. **Decommission Cleanly:** Remove retired route handlers and gateway mappings rather than leaving them dormant.

### 4.3 Unsafe Consumption of Third-Party APIs

Developers often sanitize input from end users carefully, yet blindly trust JSON returned by payment processors, CRMs, or webhook partners.

If a third-party provider is compromised or changes a response format, unvalidated external data can trigger injections, crashes, or logic bypasses inside your own API.

* **Contains partner breaches:** Treats external API responses as untrusted input.
* **Improves resilience:** Fails gracefully when upstream services return malformed or slow responses.
* **Maintains data integrity:** Ensures external payloads conform to expected types before hitting your database.

#### Example

Harden an integration that consumes webhook events from an external SaaS partner:

1. **Verify Signatures:** Validate the provider's HMAC webhook signature before parsing the request body.
2. **Validate Schema:** Run the incoming JSON payload through a strict schema validator to confirm required fields and types match expectations.
3. **Enforce TLS & Timeouts:** Always call upstream APIs over verified HTTPS with explicit request timeouts.
4. **Isolate Failures:** Wrap external calls in a circuit breaker or retry queue so partner downtime never cascades across your core API.
{% endraw %}
