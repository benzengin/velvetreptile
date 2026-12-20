---
title: "Kubernetes Traffic Encryption with cert-manager, Let's Encrypt, and Internal TLS"
description: "A practical guide to TLS, automated certificate management, HTTPS Ingress, internal encryption, and mutual TLS in Kubernetes."
author: "Your Name"
date: 2026-12-20
categories: [Kubernetes, Security, DevOps]
tags: [kubernetes, tls, cert-manager, lets-encrypt, https, certificates, mtls, pki, security]
toc: true
comments: true
---

# Kubernetes Traffic Encryption with cert-manager, Let's Encrypt, and Internal TLS

## Introduction

Security is a fundamental requirement for modern Kubernetes environments. Applications communicate with users, external systems, databases, APIs, and other services inside the cluster. Without proper encryption, sensitive information can be exposed while travelling across networks.

Transport Layer Security (TLS) provides encryption, authentication, and integrity protection for network communication. It is the technology behind HTTPS and is widely used to protect communication between distributed systems.

However, implementing TLS in Kubernetes involves more than creating a certificate and mounting it into a container. Engineers must understand certificate authorities, private keys, certificate signing requests, trust chains, certificate renewal, Ingress controllers, internal service communication, and application-level TLS configuration.

This is where **cert-manager** becomes valuable.

cert-manager is a Kubernetes-native certificate management solution. It automates certificate issuance, renewal, and lifecycle management by integrating with certificate authorities such as Let's Encrypt or an organization's internal PKI.

This ebook provides a practical journey from TLS fundamentals to enterprise-grade Kubernetes encryption architectures.

## What you will learn

By completing this course, you will be able to:

- Understand TLS, HTTPS, certificates, and public key infrastructure.
- Explain how certificates establish trust between communicating systems.
- Install and configure cert-manager.
- Create Issuer and ClusterIssuer resources.
- Obtain publicly trusted certificates using Let's Encrypt.
- Configure HTTP-01 and DNS-01 ACME challenges.
- Secure Kubernetes Ingress and Gateway resources.
- Implement internal TLS for service-to-service communication.
- Understand mutual TLS and certificate-based authentication.
- Manage certificate renewal, rotation, and trust distribution.
- Troubleshoot certificate issuance and TLS connectivity.
- Design an enterprise certificate management architecture.

## The learning environment

The examples use a hypothetical application platform:

| Component | Purpose |
|---|---|
| Kubernetes cluster | Runs the application workloads |
| Ingress controller | Receives external HTTP and HTTPS traffic |
| cert-manager | Automates certificate management |
| Let's Encrypt | Issues publicly trusted certificates |
| Internal CA | Issues certificates for private services |
| Kubernetes Secrets | Store certificate and private key material |
| trust-manager | Distributes trusted CA certificates |
| OpenSSL | Inspects and validates certificates |
| kubectl and Helm | Kubernetes administration and deployment |

The examples assume that you have:

- A working Kubernetes cluster.
- Administrative access to the cluster.
- Helm installed.
- A configured Ingress controller for the Ingress exercises.
- A domain name that you control for the Let's Encrypt exercises.
- DNS records pointing to the appropriate public endpoint.

Some exercises can be completed without a public domain by using a local or internal certificate authority.

### Understanding the traffic encryption architecture

Before configuring anything, distinguish three communication paths:

1. **External client to Ingress:** HTTPS protects traffic between a browser or external client and the cluster's entry point.
2. **Ingress to backend application:** This connection may be plaintext or HTTPS, depending on the Ingress controller configuration.
3. **Internal service to service:** Applications can use TLS or mutual TLS to protect communication between workloads.

These are separate security boundaries. Enabling HTTPS at the Ingress does not automatically encrypt every connection inside the cluster.

---

# Part I — Foundations of TLS and Certificate Management

## 1. Understanding TLS and HTTPS

### 1.1 What TLS is and why it matters

Transport Layer Security (TLS) is a cryptographic protocol designed to protect communication between two systems.

TLS provides three important security properties:

- **Confidentiality:** Encrypts communication so unauthorized parties cannot read the transmitted data.
- **Integrity:** Protects data against undetected modification during transmission.
- **Authentication:** Allows communicating parties to verify the identity of the other endpoint.

HTTPS is HTTP communication protected by TLS.

In Kubernetes, TLS is commonly used for public application endpoints, internal APIs, database connections, and communication between microservices.

Without encryption, network traffic may expose sensitive information such as authentication tokens, session cookies, API credentials, and application data.

**Value of this subsection**

- Understand the security objectives of TLS.
- Recognize why encryption is necessary in distributed systems.
- Identify where unencrypted communication can introduce security risks.

#### Example: Understanding the risk of plaintext HTTP

Imagine an application running in Kubernetes that accepts login requests over HTTP.

A user sends credentials to:

```text
http://app.example.com/login
```

The communication is not protected by TLS.

A simplified investigation looks like this:

1. Identify the application endpoint.
2. Check whether it uses HTTP or HTTPS.
3. Examine the network path between the client and the server.
4. Identify whether sensitive information is transmitted.
5. Enable HTTPS using a valid certificate.
6. Verify that the application is reachable through HTTPS.
7. Redirect or reject insecure HTTP requests where appropriate.

The objective is to ensure that credentials and other sensitive information are protected during transmission.

### 1.2 How TLS establishes a secure connection

TLS uses cryptographic techniques to establish a secure communication channel.

During a TLS handshake, the client and server negotiate security parameters, authenticate the server using its certificate, and establish shared session keys.

Modern TLS versions use asymmetric cryptography for authentication and key establishment, while symmetric cryptography protects the actual application data.

The certificate allows the client to verify the server's identity. The private key proves possession of the identity associated with that certificate.

**Value of this subsection**

- Understand the purpose of the TLS handshake.
- Learn how certificates participate in authentication.
- Distinguish asymmetric cryptography from symmetric encryption.

#### Example: Inspecting a TLS connection

Use OpenSSL to inspect the TLS handshake of a public endpoint:

```bash
openssl s_client \
  -connect example.com:443 \
  -servername example.com
```

Follow the output:

1. Identify the server certificate.
2. Inspect the certificate subject and issuer.
3. Review the negotiated TLS protocol.
4. Identify the cipher suite.
5. Check the certificate verification result.
6. Confirm whether the certificate chain is trusted.

The `-servername` option sends the hostname through Server Name Indication (SNI). This is important when multiple HTTPS services share one IP address.

### 1.3 Understanding certificates, public keys, and private keys

A TLS certificate binds an identity, such as a DNS name, to a public key.

A certificate typically contains:

- Subject information.
- Issuer information.
- Public key.
- Validity period.
- Subject Alternative Names (SANs).
- Key usage and extended key usage.
- Digital signature from the issuing authority.

The private key must remain confidential. It is used by the certificate holder during cryptographic operations and must never be distributed as part of the public certificate chain.

In Kubernetes, certificate and private key material is commonly stored in a TLS Secret.

**Value of this subsection**

- Understand the relationship between certificates and key pairs.
- Learn why private key protection is critical.
- Recognize the role of SANs in hostname verification.

#### Example: Inspecting a certificate

Suppose you have a certificate file named `tls.crt`.

Inspect it:

```bash
openssl x509 \
  -in tls.crt \
  -text \
  -noout
```

Review these fields:

1. Subject — identifies the certificate owner.
2. Issuer — identifies the certificate authority.
3. Validity — shows the start and expiration dates.
4. Subject Alternative Name — lists the DNS names or IP addresses covered by the certificate.
5. Public Key — identifies the public key type and size.
6. Key Usage — describes permitted cryptographic operations.
7. Extended Key Usage — indicates whether the certificate is suitable for server or client authentication.

For modern TLS hostname verification, the SAN extension is particularly important.

---

## 2. Public Key Infrastructure and Certificate Authorities

### 2.1 Understanding Public Key Infrastructure

Public Key Infrastructure (PKI) is the framework used to create, issue, distribute, validate, and revoke digital certificates.

A PKI normally consists of certificate authorities, registration processes, certificate repositories, private keys, and trust relationships.

A Certificate Authority (CA) is responsible for signing certificates and establishing trust in the identities represented by those certificates.

Kubernetes environments may use public CAs, private enterprise CAs, or self-signed certificates for controlled testing scenarios.

**Value of this subsection**

- Understand how certificates are issued and trusted.
- Learn the responsibilities of a CA.
- Distinguish public PKI from private enterprise PKI.

#### Example: Understanding a certificate trust chain

Imagine a browser connecting to:

```text
https://app.example.com
```

The server presents a certificate issued by a public CA.

The validation workflow is:

1. The browser receives the server certificate.
2. It checks the certificate's hostname.
3. It checks the validity period.
4. It verifies the certificate signature.
5. It follows the issuer chain.
6. It verifies that the chain leads to a trusted root certificate.
7. It establishes the authenticated TLS connection.

If the chain is incomplete, expired, or untrusted, the browser may reject the connection.

### 2.2 Root, intermediate, and leaf certificates

PKI commonly uses a hierarchy of certificates.

A root CA is the trust anchor. Intermediate CAs are signed by a root or another intermediate CA and can issue certificates to end systems. Leaf certificates are issued to servers, clients, or other endpoints.

Separating root and intermediate responsibilities helps reduce the exposure of the root private key.

For enterprise Kubernetes environments, a private PKI may use an offline root CA and one or more intermediate CAs to issue internal workload certificates.

**Value of this subsection**

- Understand certificate hierarchy.
- Learn why root CA private keys require strong protection.
- Design a manageable internal certificate authority structure.

#### Example: Mapping an enterprise PKI hierarchy

Consider an organization operating several Kubernetes clusters.

Its PKI design might look like this:

```text
Enterprise Root CA
       |
       +-- Infrastructure Intermediate CA
       |       |
       |       +-- Kubernetes API certificates
       |       +-- Internal infrastructure certificates
       |
       +-- Application Intermediate CA
               |
               +-- API service certificates
               +-- Backend service certificates
               +-- Internal application certificates
```

The implementation workflow is:

1. Establish a protected root CA.
2. Create an intermediate CA for infrastructure services.
3. Create another intermediate CA for application services if required.
4. Configure certificate issuance policies.
5. Distribute trusted CA certificates to authorized clients.
6. Protect CA private keys through appropriate key management controls.
7. Establish renewal and disaster recovery procedures.

This structure provides separation between infrastructure and application certificate issuance.

### 2.3 Public certificates versus private certificates

Public certificates are issued by CAs trusted by common operating systems and browsers.

Let's Encrypt is a widely used public CA that provides certificates through the ACME protocol.

Private certificates are issued by an organization's internal CA. They are useful for internal services, private APIs, databases, and service-to-service communication.

The important difference is trust distribution. A certificate issued by an internal CA is not automatically trusted by browsers or applications outside the organization.

**Value of this subsection**

- Select the appropriate certificate type for each communication path.
- Understand the trust requirements of private certificates.
- Avoid exposing internal service names through unnecessary public certificates.

#### Example: Choosing a certificate authority

An organization operates the following endpoints:

| Endpoint | Recommended certificate approach |
|---|---|
| `app.example.com` | Public CA such as Let's Encrypt |
| `api.example.com` | Public CA or enterprise CA, depending on access |
| `database.internal` | Private CA |
| `orders.namespace.svc.cluster.local` | Private CA |
| Internal monitoring API | Private CA |

Decision workflow:

1. Identify the endpoint's consumers.
2. Determine whether the endpoint must be publicly trusted.
3. Determine whether the DNS name is publicly resolvable.
4. Select a public or private CA.
5. Define the trust distribution mechanism.
6. Document renewal and ownership requirements.

A public certificate should not be the default choice for every internal Kubernetes service.

---

## 3. Certificate Lifecycle Management

### 3.1 Certificate issuance and Certificate Signing Requests

Certificate issuance begins with a request for a certificate.

A Certificate Signing Request (CSR) contains the public key and identity information that an applicant wants a CA to certify.

The CA validates the request according to its issuance policy and signs the certificate if the request is approved.

In Kubernetes, cert-manager automates much of this workflow through its Certificate and CertificateRequest resources.

**Value of this subsection**

- Understand how certificates are requested and issued.
- Learn the purpose of CSRs.
- Connect traditional PKI concepts with Kubernetes-native certificate management.

#### Example: Creating a certificate request with OpenSSL

Generate a private key:

```bash
openssl genrsa \
  -out server.key 2048
```

Create a CSR:

```bash
openssl req -new \
  -key server.key \
  -out server.csr \
  -subj "/CN=app.example.com"
```

Inspect the request:

```bash
openssl req \
  -in server.csr \
  -text \
  -noout
```

Workflow:

1. Generate the private key.
2. Create the CSR using the private key.
3. Specify the requested identity.
4. Add SANs when required through an appropriate OpenSSL configuration.
5. Submit the CSR to the CA.
6. Receive the signed certificate.
7. Install the certificate and its private key in the application environment.

The private key remains with the applicant and should not be sent to the CA.

### 3.2 Certificate expiration and renewal

Certificates have a defined validity period.

When a certificate expires, clients may reject the connection. This can cause application outages even when the underlying Kubernetes workloads are healthy.

Manual certificate replacement is difficult to manage across many applications and clusters.

Automated renewal is therefore a core requirement of a reliable certificate management strategy.

**Value of this subsection**

- Understand the operational impact of certificate expiration.
- Learn why automated renewal is essential.
- Develop a certificate lifecycle management process.

#### Example: Checking certificate expiration

Inspect a certificate:

```bash
openssl x509 \
  -in tls.crt \
  -noout \
  -dates
```

You can also inspect the certificate presented by a server:

```bash
echo | openssl s_client \
  -connect app.example.com:443 \
  -servername app.example.com 2>/dev/null \
  | openssl x509 -noout -dates
```

Follow this workflow:

1. Identify certificates used by applications.
2. Collect their expiration dates.
3. Identify the certificate owner.
4. Establish a renewal policy.
5. Automate renewal where possible.
6. Alert before expiration.
7. Validate that renewed certificates are actually being served.

A certificate stored in a Kubernetes Secret can be renewed without necessarily updating the running application automatically. Some applications must reload their certificates or restart before using the new material.

### 3.3 Certificate revocation and key compromise

Certificate revocation is the process of invalidating a certificate before its scheduled expiration.

This may be necessary when a private key is compromised, a service is decommissioned, or a certificate was issued incorrectly.

Certificate revocation mechanisms include Certificate Revocation Lists (CRLs) and Online Certificate Status Protocol (OCSP), depending on the CA and client ecosystem.

Revocation handling should be part of an organization's incident response and PKI governance strategy.

**Value of this subsection**

- Understand the consequences of private key compromise.
- Learn the purpose of certificate revocation.
- Include certificate incidents in security response procedures.

#### Example: Responding to a compromised TLS private key

Assume a service's private key has been exposed.

The response workflow is:

1. Identify the affected certificate and private key.
2. Identify the applications and endpoints using it.
3. Restrict access to the affected Secret.
4. Generate a new private key.
5. Request a replacement certificate.
6. Deploy the new certificate.
7. Revoke the old certificate if supported and appropriate.
8. Investigate how the private key was exposed.
9. Review RBAC, backup, and secret-management controls.
10. Document the incident and preventive actions.

The response must include both certificate replacement and remediation of the underlying security weakness.

---

# Part II — cert-manager Architecture and Installation

## 4. Introduction to cert-manager

### 4.1 What cert-manager is and why Kubernetes needs it

cert-manager is a Kubernetes-native certificate management solution.

It automates certificate issuance and renewal by introducing custom Kubernetes resources such as:

- Issuer
- ClusterIssuer
- Certificate
- CertificateRequest
- Order
- Challenge

Instead of manually creating and distributing certificates, administrators define the desired certificate configuration through Kubernetes resources.

cert-manager reconciles these resources and communicates with the configured certificate authority.

**Value of this subsection**

- Understand why certificate management should be automated.
- Learn how cert-manager fits into Kubernetes.
- Recognize the benefits of declarative certificate management.

#### Example: Understanding manual versus automated certificate management

Imagine an organization operating 40 Kubernetes applications.

Without automation:

1. An administrator generates a private key.
2. The administrator requests a certificate.
3. The certificate is manually stored as a Kubernetes Secret.
4. The application is configured to use it.
5. The process is repeated during renewal.

With cert-manager:

1. The administrator creates an Issuer or ClusterIssuer.
2. The administrator creates a Certificate resource.
3. cert-manager requests the certificate.
4. The resulting certificate and private key are stored in a Secret.
5. cert-manager monitors expiration and renews the certificate.

The second approach makes certificate management declarative and easier to scale.

### 4.2 Understanding cert-manager architecture

cert-manager operates through Kubernetes controllers and custom resources.

The controllers continuously observe the desired state and reconcile it with the actual state.

For example, when a Certificate resource is created, cert-manager checks whether a suitable certificate exists. If not, it generates a private key and creates a CertificateRequest.

Depending on the Issuer type, cert-manager then communicates with a CA or external certificate service.

**Value of this subsection**

- Understand the controller-based architecture.
- Learn how cert-manager reconciles certificate resources.
- Identify the resources involved in certificate issuance.

#### Example: Following a Certificate resource through cert-manager

Imagine a Certificate resource requesting a certificate for `app.example.com`.

The workflow is:

1. An administrator creates the Certificate resource.
2. cert-manager observes the resource.
3. cert-manager generates a private key.
4. cert-manager creates a CertificateRequest.
5. The configured Issuer processes the request.
6. The CA signs the certificate.
7. cert-manager stores the certificate and key in a Kubernetes Secret.
8. The Certificate resource becomes ready.

Inspect the resources:

```bash
kubectl get certificates -A
kubectl get certificaterequests -A
kubectl get secrets -A
```

This provides visibility into the certificate lifecycle.

### 4.3 Issuer versus ClusterIssuer

An Issuer defines how cert-manager obtains certificates.

An Issuer is namespaced and can issue certificates only within its namespace.

A ClusterIssuer is cluster-scoped and can be referenced by Certificate resources across namespaces.

Both resources can represent different certificate authority types, including ACME, CA, and SelfSigned issuers.

Choosing between them is an architectural decision involving ownership, access control, and operational responsibilities.

**Value of this subsection**

- Understand namespace-scoped and cluster-scoped certificate issuance.
- Learn when to use Issuer or ClusterIssuer.
- Design certificate management boundaries.

#### Example: Choosing an Issuer scope

Assume a platform has three application namespaces:

```text
frontend
backend
monitoring
```

The platform team wants a common Let's Encrypt issuer.

A suitable design is:

1. Create a ClusterIssuer in the cluster.
2. Restrict who can create Certificate resources.
3. Allow approved application namespaces to reference the ClusterIssuer.
4. Define naming and certificate policies.
5. Monitor certificate requests across namespaces.

For a team that needs its own isolated certificate authority, a namespace-scoped Issuer may be more appropriate.

Remember that a ClusterIssuer does not automatically mean every namespace should have unrestricted certificate issuance permissions.

---

## 5. Installing and Configuring cert-manager

### 5.1 Preparing the Kubernetes environment

Before installing cert-manager, verify that the Kubernetes environment is healthy.

The cluster must support the required custom resource definitions and admission webhooks. Network connectivity must also allow cert-manager to communicate with external certificate authorities when using ACME.

A working DNS and Ingress configuration is necessary for many public certificate issuance workflows.

**Value of this subsection**

- Understand the prerequisites for cert-manager.
- Identify dependencies before installation.
- Reduce troubleshooting caused by infrastructure problems.

#### Example: Preparing the cluster

Start by checking the cluster:

```bash
kubectl get nodes
kubectl get pods -A
```

Verify Helm:

```bash
helm version
```

Identify the Ingress controller:

```bash
kubectl get pods -A
kubectl get ingressclass
```

Then:

1. Confirm all worker nodes are ready.
2. Verify cluster DNS.
3. Identify the public Ingress endpoint.
4. Confirm outbound HTTPS connectivity.
5. Verify the DNS records for the intended application domain.
6. Review existing certificate management components.

This preparation ensures that cert-manager can be tested independently of unrelated cluster problems.

### 5.2 Installing cert-manager with Helm

Helm is a convenient way to install cert-manager.

The official Jetstack Helm repository provides the cert-manager chart.

A standard installation includes the controller, webhook, and CA injector components.

CRDs must be installed as part of the deployment. Follow the official installation documentation for the exact chart version and supported Kubernetes version.

**Value of this subsection**

- Install cert-manager using a repeatable deployment method.
- Understand its primary components.
- Establish a reliable baseline for certificate management.

#### Example: Installing cert-manager

Add the Helm repository:

```bash
helm repo add jetstack https://charts.jetstack.io
helm repo update
```

Create the namespace:

```bash
kubectl create namespace cert-manager
```

Install cert-manager:

```bash
helm install cert-manager jetstack/cert-manager \
  --namespace cert-manager \
  --set crds.enabled=true
```

For production, pin a tested chart version instead of always installing the latest release.

Verify the installation:

```bash
kubectl get pods -n cert-manager
```

Check the custom resource definitions:

```bash
kubectl get crds | grep cert-manager
```

Verify that the main components are running:

```bash
kubectl get deployments -n cert-manager
```

Expected components include:

- cert-manager controller
- cert-manager webhook
- cert-manager cainjector

### 5.3 Verifying the installation and understanding the controllers

A successful Helm installation does not automatically guarantee that certificate issuance works.

The cert-manager controllers must be healthy, the webhook must be available, and the required CRDs must be registered.

Administrators should validate the installation before creating production certificates.

**Value of this subsection**

- Confirm that cert-manager is operational.
- Understand how to inspect its components.
- Establish a baseline for troubleshooting.

#### Example: Validating cert-manager

Run:

```bash
kubectl get pods -n cert-manager
```

Inspect the controller logs:

```bash
kubectl logs \
  -n cert-manager \
  deployment/cert-manager
```

Inspect the webhook:

```bash
kubectl logs \
  -n cert-manager \
  deployment/cert-manager-webhook
```

Then:

1. Confirm all components are ready.
2. Review logs for configuration errors.
3. Verify that the CRDs exist.
4. Confirm that Kubernetes can create cert-manager resources.
5. Proceed with a test Issuer.

Do not troubleshoot Let's Encrypt before verifying that cert-manager itself is healthy.

---

# Part III — Let's Encrypt and Automated Public Certificates

## 6. Understanding Let's Encrypt and ACME

### 6.1 What Let's Encrypt is

Let's Encrypt is a public certificate authority that provides TLS certificates through an automated process.

It uses the Automated Certificate Management Environment (ACME) protocol to validate domain ownership and issue certificates.

cert-manager integrates with ACME servers, allowing Kubernetes administrators to request and renew public certificates through declarative resources.

Let's Encrypt certificates are publicly trusted by common browsers and operating systems.

**Value of this subsection**

- Understand the purpose of Let's Encrypt.
- Learn how ACME automates certificate issuance.
- Identify where public certificates fit into Kubernetes architecture.

#### Example: Understanding automated public certificate issuance

Imagine an application available at:

```text
https://app.example.com
```

The organization wants a publicly trusted TLS certificate.

The workflow is:

1. Configure DNS for `app.example.com`.
2. Create an ACME Issuer or ClusterIssuer.
3. Request a certificate using a Certificate resource.
4. cert-manager creates an ACME order.
5. Let's Encrypt validates domain ownership.
6. The CA issues the certificate.
7. cert-manager stores it in a Kubernetes Secret.
8. The Ingress controller uses the certificate.

This removes the need to manually request and install certificates.

### 6.2 Understanding the ACME protocol

ACME is a protocol for automating interactions between certificate clients and certificate authorities.

An ACME client registers an account, creates certificate orders, completes domain validation challenges, and retrieves issued certificates.

cert-manager implements this process through its ACME Issuer integration.

The challenge mechanism proves that the applicant controls the domain for which a certificate is requested.

**Value of this subsection**

- Understand the major steps of ACME issuance.
- Learn the purpose of ACME accounts and orders.
- Connect ACME resources with cert-manager.

#### Example: Following an ACME order

Assume a Certificate requests:

```text
app.example.com
```

The workflow is:

1. cert-manager references an ACME ClusterIssuer.
2. The ACME account is registered or reused.
3. cert-manager creates an ACME order.
4. The CA requests proof of domain control.
5. cert-manager creates a Challenge resource.
6. The selected solver completes the challenge.
7. The CA validates the challenge.
8. The certificate is issued and stored.

Inspect the resources:

```bash
kubectl get orders -A
kubectl get challenges -A
kubectl get certificaterequests -A
```

These resources provide valuable evidence when certificate issuance fails.

### 6.3 Let's Encrypt staging and production environments

Let's Encrypt provides separate staging and production ACME environments.

The staging environment is designed for development and testing. Its certificates are not publicly trusted by normal browsers.

The production environment issues publicly trusted certificates and has stricter rate limits.

Using staging during initial configuration is important because repeated failed requests to production can consume certificate issuance capacity.

**Value of this subsection**

- Understand the difference between staging and production.
- Avoid unnecessary production certificate requests.
- Establish a safe certificate testing workflow.

#### Example: Preparing a staging issuer

Create `letsencrypt-staging.yaml`:

```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-staging
spec:
  acme:
    email: admin@example.com
    server: https://acme-staging-v02.api.letsencrypt.org/directory
    privateKeySecretRef:
      name: letsencrypt-staging-account-key
    solvers:
      - http01:
          ingress:
            ingressClassName: nginx
```

Replace the email address and ingress class with values appropriate for your environment.

Apply it:

```bash
kubectl apply -f letsencrypt-staging.yaml
```

Check the status:

```bash
kubectl get clusterissuer letsencrypt-staging
kubectl describe clusterissuer letsencrypt-staging
```

Once the complete workflow succeeds, create a separate production issuer.

Do not use production for repeated experimentation.

---

## 7. ACME Domain Validation: HTTP-01 and DNS-01

### 7.1 Understanding HTTP-01 challenges

HTTP-01 validation proves domain ownership through an HTTP endpoint.

The ACME server attempts to retrieve a challenge response from a predefined path under the requested domain:

```text
http://app.example.com/.well-known/acme-challenge/<token>
```

cert-manager creates temporary challenge resources and configures the selected Ingress or Gateway integration to serve the expected response.

HTTP-01 is useful when the domain points to a publicly reachable endpoint and traffic on port 80 can reach the challenge solver.

**Value of this subsection**

- Understand how HTTP-01 proves domain ownership.
- Identify the network requirements.
- Learn when HTTP-01 is the simplest solution.

#### Example: Using HTTP-01 with an Ingress controller

Assume:

- `app.example.com` resolves to the public Ingress endpoint.
- An NGINX Ingress controller is installed.
- HTTP traffic can reach the cluster.

Use a ClusterIssuer with an HTTP-01 solver:

```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-staging
spec:
  acme:
    email: admin@example.com
    server: https://acme-staging-v02.api.letsencrypt.org/directory
    privateKeySecretRef:
      name: letsencrypt-staging-account-key
    solvers:
      - http01:
          ingress:
            ingressClassName: nginx
```

Workflow:

1. Confirm the DNS record.
2. Verify that port 80 reaches the Ingress controller.
3. Apply the ClusterIssuer.
4. Request a certificate.
5. Inspect the temporary solver resources.
6. Review the Challenge status.
7. Confirm that the ACME validation succeeds.
8. Verify that the certificate is stored in the expected Secret.

A default-deny NetworkPolicy must allow the required challenge traffic, including access to the temporary solver resources.

### 7.2 Understanding DNS-01 challenges

DNS-01 validation proves domain ownership through a DNS TXT record.

The ACME server checks for a specific TXT record under:

```text
_acme-challenge.example.com
```

cert-manager can create the TXT record automatically when configured with supported DNS provider credentials and permissions.

DNS-01 is especially useful for wildcard certificates because HTTP-01 cannot validate wildcard identifiers.

It is also useful when the application is not publicly reachable through an HTTP endpoint.

**Value of this subsection**

- Understand how DNS ownership validation works.
- Learn why DNS-01 supports wildcard certificates.
- Identify the importance of DNS API permissions.

#### Example: Planning a DNS-01 challenge

Assume an organization wants a certificate for:

```text
*.example.com
```

The workflow is:

1. Select a supported DNS provider.
2. Create a restricted API credential.
3. Store the credential in a Kubernetes Secret.
4. Configure a DNS-01 solver in the ACME ClusterIssuer.
5. Request the wildcard certificate.
6. cert-manager creates the required TXT record.
7. The DNS provider publishes the record.
8. Let's Encrypt validates the record.
9. cert-manager retrieves the issued certificate.

Use narrowly scoped DNS API permissions. A credential capable of modifying every DNS zone in an organization creates unnecessary risk.

The exact solver configuration depends on the DNS provider.

### 7.3 Choosing between HTTP-01 and DNS-01

Both challenge types prove control of a domain, but their infrastructure requirements differ.

HTTP-01 is generally straightforward when a domain is publicly routed to an Ingress controller.

DNS-01 is more flexible for wildcard certificates and environments where HTTP validation is not possible.

The correct choice depends on DNS ownership, network exposure, provider support, and security requirements.

**Value of this subsection**

- Compare the two ACME validation methods.
- Select an appropriate validation strategy.
- Understand the operational trade-offs.

#### Example: Selecting an ACME challenge

Consider three certificate requirements:

| Requirement | Suitable challenge |
|---|---|
| Public application behind an Ingress | HTTP-01 |
| Wildcard certificate for `*.example.com` | DNS-01 |
| Internal application without public HTTP access | DNS-01, if the public DNS zone can be controlled |

Decision workflow:

1. Determine whether the requested DNS name is publicly validatable.
2. Check whether public HTTP access is available.
3. Check whether a wildcard certificate is required.
4. Review DNS provider API support.
5. Evaluate the permissions needed by the solver.
6. Select the appropriate challenge.
7. Test with the staging ACME environment.

Do not expose an internal service publicly just to make HTTP-01 validation work if DNS-01 is a better fit.

---

## 8. Creating Certificates with cert-manager

### 8.1 Understanding the Certificate resource

A Certificate resource describes the desired certificate.

It defines the requested DNS names, the Secret where the certificate should be stored, the issuer reference, and other certificate properties.

cert-manager reconciles the resource and requests the certificate from the referenced Issuer or ClusterIssuer.

The resulting TLS Secret contains the certificate and private key.

**Value of this subsection**

- Understand declarative certificate management.
- Learn how certificate requests are represented in Kubernetes.
- Connect Certificate resources with TLS Secrets.

#### Example: Creating a public certificate

Create `app-certificate.yaml`:

```yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: app-example-com
  namespace: default
spec:
  secretName: app-example-com-tls
  issuerRef:
    name: letsencrypt-staging
    kind: ClusterIssuer
  dnsNames:
    - app.example.com
```

Apply it:

```bash
kubectl apply -f app-certificate.yaml
```

Inspect the Certificate:

```bash
kubectl describe certificate app-example-com
```

Check the Secret:

```bash
kubectl get secret app-example-com-tls
```

The Secret should eventually contain:

```text
tls.crt
tls.key
```

The certificate is ready only when cert-manager reports successful issuance.

### 8.2 Understanding TLS Secrets

Kubernetes uses Secrets to store sensitive information.

A TLS Secret normally has the type:

```text
kubernetes.io/tls
```

It contains the certificate under `tls.crt` and the private key under `tls.key`.

These Secrets can be referenced by Ingress resources and mounted into application Pods.

However, a Kubernetes Secret is not automatically a secure external secret-management solution. Access control, encryption at rest, backup handling, and secret distribution must also be considered.

**Value of this subsection**

- Understand how Kubernetes stores TLS material.
- Learn how applications consume certificates.
- Recognize the security requirements of private key storage.

#### Example: Inspecting a certificate Secret

List the Secret:

```bash
kubectl get secret app-example-com-tls
```

Inspect its metadata:

```bash
kubectl describe secret app-example-com-tls
```

Decode the certificate:

```bash
kubectl get secret app-example-com-tls \
  -o jsonpath='{.data.tls\.crt}' \
  | base64 -d \
  | openssl x509 -noout -text
```

Inspect the private key metadata without printing the key itself:

```bash
kubectl get secret app-example-com-tls \
  -o jsonpath='{.data.tls\.key}' \
  | base64 -d \
  | openssl pkey -check -noout
```

Avoid copying private keys into terminal logs, tickets, or source repositories.

### 8.3 Automating certificate renewal

cert-manager monitors Certificate resources and renews certificates before they expire, according to the configured certificate lifecycle and renewal policy.

The controller can generate a new private key when required, request a replacement certificate, and update the target Secret.

Applications must still be able to reload the updated certificate.

**Value of this subsection**

- Understand automated renewal.
- Reduce manual certificate maintenance.
- Design application reload procedures.

#### Example: Verifying automated renewal configuration

Inspect the Certificate:

```bash
kubectl describe certificate app-example-com
```

Review:

- Ready condition.
- Not Before.
- Not After.
- Renewal Time.
- Issuer reference.

Then:

1. Confirm the Certificate resource remains present.
2. Verify that cert-manager can communicate with the issuer.
3. Confirm that the target Secret is updated when renewal occurs.
4. Check whether the application reloads its certificate.
5. Verify the certificate served by the application.

Avoid deleting and recreating production certificates simply to test renewal. Use a staging environment or a dedicated short-lived test certificate.

---

# Part IV — Securing External Kubernetes Traffic

## 9. HTTPS with Kubernetes Ingress

### 9.1 Understanding Ingress and TLS termination

Ingress exposes HTTP and HTTPS services outside the Kubernetes cluster.

An Ingress controller watches Ingress resources and configures the corresponding network entry point.

TLS termination commonly happens at the Ingress controller. The controller presents the certificate to the client and decrypts incoming HTTPS traffic.

A critical detail is that traffic from the Ingress controller to the backend Service may still use plaintext HTTP.

**Value of this subsection**

- Understand where HTTPS terminates.
- Learn the relationship between Ingress and TLS Secrets.
- Recognize the difference between external and internal encryption.

#### Example: Understanding TLS termination

Consider this architecture:

```text
Browser
   |
   | HTTPS
   |
Ingress Controller
   |
   | HTTP
   |
Kubernetes Service
   |
   |
Application Pod
```

Workflow:

1. The browser connects to the public application domain.
2. The Ingress controller presents its TLS certificate.
3. The browser validates the certificate.
4. The TLS connection is established.
5. The Ingress controller forwards the request to the backend Service.
6. The backend receives HTTP traffic.

This is a common architecture, but it does not provide end-to-end encryption between the Ingress controller and the application.

### 9.2 Configuring an HTTPS Ingress

An Ingress resource can reference a TLS Secret through its `spec.tls` configuration.

The referenced Secret must exist in the same namespace as the Ingress.

The hostname in the TLS configuration should match the hostname in the Ingress routing rules.

**Value of this subsection**

- Configure HTTPS for Kubernetes applications.
- Understand TLS Secret references.
- Connect cert-manager certificate issuance with Ingress configuration.

#### Example: Creating an HTTPS Ingress

Assume a Service named `web-service` exposes port 80.

Create the Ingress:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web-ingress
  namespace: default
spec:
  ingressClassName: nginx
  tls:
    - hosts:
        - app.example.com
      secretName: app-example-com-tls
  rules:
    - host: app.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: web-service
                port:
                  number: 80
```

Apply it:

```bash
kubectl apply -f web-ingress.yaml
```

Verify the configuration:

```bash
kubectl get ingress web-ingress
kubectl describe ingress web-ingress
```

Test the endpoint:

```bash
curl -Iv https://app.example.com
```

A successful TLS handshake confirms that the endpoint presents a certificate acceptable to the client, subject to hostname and trust validation.

### 9.3 Automatically creating certificates from Ingress resources

cert-manager can integrate directly with Ingress resources.

Using the appropriate annotations, cert-manager can create a Certificate resource for the hostname and store the resulting certificate in the referenced TLS Secret.

This reduces the amount of certificate configuration that application teams need to manage manually.

**Value of this subsection**

- Automate certificate creation from Ingress resources.
- Reduce duplicated YAML configuration.
- Establish consistent HTTPS deployment patterns.

#### Example: Using a cert-manager Ingress annotation

Add the issuer annotation:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web-ingress
  namespace: default
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-staging
spec:
  ingressClassName: nginx
  tls:
    - hosts:
        - app.example.com
      secretName: app-example-com-tls
  rules:
    - host: app.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: web-service
                port:
                  number: 80
```

Workflow:

1. Apply the annotated Ingress.
2. cert-manager detects the issuer annotation.
3. cert-manager creates or manages the corresponding Certificate resource.
4. The ACME solver completes domain validation.
5. The certificate is stored in the referenced Secret.
6. The Ingress controller uses the Secret.

Check the Certificate:

```bash
kubectl get certificates
```

This integration is convenient, but explicit Certificate resources can provide more control in complex environments.

---

## 10. Advanced Kubernetes Entry Points and TLS

### 10.1 Understanding Gateway API

Kubernetes Gateway API is a newer, more expressive approach to managing network traffic.

It introduces resources such as GatewayClass, Gateway, and HTTPRoute.

Compared with the frozen Ingress API, Gateway API provides more structured separation between infrastructure responsibilities and application routing configuration.

TLS can be configured at the Gateway level, and cert-manager supports certificate automation for compatible Gateway API implementations.

**Value of this subsection**

- Understand the evolution of Kubernetes traffic management.
- Learn the responsibilities of Gateway API resources.
- Prepare for modern Kubernetes networking architectures.

#### Example: Mapping Gateway API responsibilities

Consider a platform where the infrastructure team manages external entry points and application teams manage routing.

The responsibility model is:

1. Infrastructure administrators install a Gateway controller.
2. The platform team defines a GatewayClass.
3. The platform team creates a Gateway.
4. Application teams create HTTPRoute resources.
5. TLS certificates are associated with the appropriate Gateway listener.
6. cert-manager automates certificate issuance when configured for the selected integration.

This separation improves governance in multi-team Kubernetes environments.

### 10.2 Configuring TLS with Gateway API

Gateway API supports TLS configuration through Gateway listeners.

A Gateway can reference a Kubernetes TLS Secret containing the certificate and private key.

cert-manager can integrate with Gateway API through supported annotations and configuration.

The Gateway controller must support the required Gateway API features.

**Value of this subsection**

- Understand TLS listener configuration.
- Learn how certificates are associated with Gateways.
- Identify controller compatibility requirements.

#### Example: Creating a TLS-enabled Gateway

The following example assumes that Gateway API CRDs and a compatible Gateway controller are installed:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: public-gateway
  namespace: default
spec:
  gatewayClassName: example-gateway-class
  listeners:
    - name: https
      protocol: HTTPS
      port: 443
      hostname: app.example.com
      tls:
        mode: Terminate
        certificateRefs:
          - kind: Secret
            name: app-example-com-tls
      allowedRoutes:
        namespaces:
          from: Same
```

Workflow:

1. Verify that the Gateway controller supports the required API version.
2. Create the Gateway resource.
3. Create or request the TLS certificate.
4. Ensure the TLS Secret is in the appropriate namespace.
5. Apply an HTTPRoute referencing the Gateway.
6. Test the HTTPS endpoint.

The Gateway API resource structure and supported features should be checked against the installed controller's documentation.

### 10.3 HTTP-to-HTTPS redirection and secure endpoint policies

Serving HTTPS is only part of a complete web security configuration.

Organizations often redirect HTTP traffic to HTTPS and apply appropriate security policies at the application or edge layer.

Policies may include secure cookies, HSTS, suitable TLS versions, and restrictions on insecure protocols.

These controls depend on the Ingress or Gateway implementation and the application architecture.

**Value of this subsection**

- Improve the security of public endpoints.
- Understand the role of HTTPS redirection.
- Establish consistent web security policies.

#### Example: Enforcing HTTPS for a public application

Assume an application is accessible through both HTTP and HTTPS.

The workflow is:

1. Verify that the HTTPS endpoint works.
2. Configure HTTP-to-HTTPS redirection in the selected Ingress controller.
3. Verify that HTTP requests are redirected.
4. Confirm that the application uses secure cookies.
5. Review the TLS protocol and cipher configuration.
6. Consider HSTS after confirming that HTTPS is consistently available.
7. Test the application using browser developer tools and command-line clients.

Do not enable long-lived HSTS policies until all required application endpoints support HTTPS correctly.

---

# Part V — Internal TLS and Service-to-Service Encryption

## 11. Understanding Internal TLS in Kubernetes

### 11.1 Why internal traffic should be encrypted

Kubernetes provides network connectivity between Pods and Services, but network connectivity does not automatically mean that traffic is encrypted.

Applications communicate over the cluster network using protocols such as HTTP, database protocols, messaging protocols, and custom APIs.

Depending on the environment, internal traffic may cross shared infrastructure, multiple network segments, or nodes managed by different teams.

Internal TLS helps protect sensitive information and authenticates the communicating endpoints.

**Value of this subsection**

- Understand the limitations of relying on cluster networking alone.
- Identify which internal connections require encryption.
- Design security boundaries between workloads.

#### Example: Identifying plaintext service communication

Imagine an application with three services:

```text
Frontend
   |
   v
Backend API
   |
   v
Database
```

The frontend communicates with the backend using HTTP, while the backend connects to the database using an unencrypted database connection.

A security review should:

1. Identify all communication paths.
2. Identify the protocol used by each connection.
3. Determine whether sensitive data is transmitted.
4. Identify the TLS capabilities of each application.
5. Define certificate and trust requirements.
6. Implement encryption on the required connections.
7. Validate that clients reject untrusted certificates.

The objective is to protect internal traffic, not simply external application access.

### 11.2 Internal certificate authorities

Internal TLS commonly uses a private certificate authority.

cert-manager supports CA and SelfSigned issuers.

A SelfSigned issuer can be used to bootstrap a private PKI. A CA issuer can then sign certificates for internal services.

Certificates issued by an internal CA are not automatically trusted by browsers or other applications. Clients must receive the appropriate CA certificate through a secure trust distribution mechanism.

**Value of this subsection**

- Understand how private certificates are issued.
- Learn how cert-manager supports internal PKI.
- Recognize the importance of trust distribution.

#### Example: Bootstrapping an internal CA

For a lab environment, generate a root CA key and certificate:

```bash
openssl req -x509 \
  -newkey rsa:4096 \
  -keyout rootCA.key \
  -out rootCA.crt \
  -days 3650 \
  -nodes \
  -subj "/CN=Example Internal Root CA"
```

Create a Secret for cert-manager:

```bash
kubectl create secret tls internal-root-ca \
  --cert=rootCA.crt \
  --key=rootCA.key \
  -n cert-manager
```

Create a ClusterIssuer:

```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: internal-ca-issuer
spec:
  ca:
    secretName: internal-root-ca
```

Apply it:

```bash
kubectl apply -f internal-ca-issuer.yaml
```

Verify:

```bash
kubectl get clusterissuer internal-ca-issuer
```

This is a learning example, not a recommended production root CA deployment. In production, protect root CA keys outside the cluster and use an appropriately managed intermediate CA for issuance.

### 11.3 Internal DNS names and certificate SANs

Kubernetes Services have DNS names that applications use for internal communication.

A Service can commonly be addressed through:

```text
service-name.namespace.svc.cluster.local
```

Certificates used for internal TLS must contain the DNS names clients use to connect.

If a client connects to `orders.backend.svc.cluster.local`, the server certificate must include that name in its SAN extension.

**Value of this subsection**

- Understand Kubernetes internal DNS naming.
- Learn how SANs support hostname validation.
- Avoid certificate hostname mismatch errors.

#### Example: Issuing a certificate for an internal Service

Assume a Service named `orders` exists in the `backend` namespace.

Create a Certificate resource:

```yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: orders-internal
  namespace: backend
spec:
  secretName: orders-internal-tls
  issuerRef:
    name: internal-ca-issuer
    kind: ClusterIssuer
  dnsNames:
    - orders
    - orders.backend
    - orders.backend.svc
    - orders.backend.svc.cluster.local
```

Apply it:

```bash
kubectl apply -f orders-internal-certificate.yaml
```

Inspect the result:

```bash
kubectl describe certificate orders-internal \
  -n backend
```

The certificate will be stored in:

```text
backend/orders-internal-tls
```

Applications should use a DNS name included in the certificate's SAN extension.

---

## 12. Configuring Internal TLS for Applications

### 12.1 Mounting certificates into application Pods

Applications that terminate TLS need access to the server certificate and private key.

Kubernetes can mount a TLS Secret into a Pod as a volume.

The application then reads the certificate and key from the mounted filesystem.

The application must support TLS itself, or use a proxy or sidecar that terminates TLS on its behalf.

**Value of this subsection**

- Understand how Pods consume certificate material.
- Learn how Kubernetes Secrets become application files.
- Connect cert-manager certificate issuance with application configuration.

#### Example: Mounting an internal TLS certificate

Assume cert-manager has created:

```text
orders-internal-tls
```

Mount it into the application:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: orders
  namespace: backend
spec:
  replicas: 2
  selector:
    matchLabels:
      app: orders
  template:
    metadata:
      labels:
        app: orders
    spec:
      containers:
        - name: orders
          image: nginx:stable
          ports:
            - containerPort: 443
          volumeMounts:
            - name: tls-certificate
              mountPath: /etc/tls
              readOnly: true
      volumes:
        - name: tls-certificate
          secret:
            secretName: orders-internal-tls
```

Workflow:

1. Create the Certificate resource.
2. Wait until the certificate is ready.
3. Mount the generated Secret.
4. Configure the application to use `/etc/tls/tls.crt`.
5. Configure the application to use `/etc/tls/tls.key`.
6. Expose the TLS listener.
7. Test the application using a client that trusts the internal CA.

The example demonstrates Secret mounting. The application must also be configured to terminate TLS; mounting files alone does not enable HTTPS.

### 12.2 Configuring clients to trust the internal CA

A client must trust the CA that issued the server certificate.

For an internal PKI, this means distributing the root or appropriate CA certificates to client applications.

Do not distribute the server's private key to clients.

The CA trust certificate should be distributed separately from the server TLS Secret.

Tools such as trust-manager can help distribute trusted CA bundles across Kubernetes namespaces.

**Value of this subsection**

- Understand certificate validation from the client perspective.
- Learn how private CA trust is distributed.
- Prevent insecure solutions that disable certificate verification.

#### Example: Mounting an internal CA certificate into a client

Create a ConfigMap containing the CA certificate:

```bash
kubectl create configmap internal-ca \
  --from-file=ca.crt=rootCA.crt \
  -n frontend
```

Mount it into a client Pod:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: api-client
  namespace: frontend
spec:
  containers:
    - name: client
      image: curlimages/curl:latest
      command: ["sleep", "3600"]
      volumeMounts:
        - name: internal-ca
          mountPath: /etc/internal-ca
          readOnly: true
  volumes:
    - name: internal-ca
      configMap:
        name: internal-ca
```

Test the connection:

```bash
kubectl exec -n frontend api-client -- \
  curl --cacert /etc/internal-ca/ca.crt \
  https://orders.backend.svc.cluster.local
```

This example assumes the backend application is listening on HTTPS and presents a certificate containing the requested DNS name.

For larger environments, use a managed CA distribution solution rather than manually creating ConfigMaps in every namespace.

### 12.3 Securing communication between multiple services

Microservice architectures often contain several communication paths.

Each service may act as a TLS server, TLS client, or both.

The certificate design should account for the identities used by each service, the required SANs, trusted CAs, and the application's certificate reload behavior.

The same internal CA can issue certificates to multiple services, but issuance permissions should be controlled.

**Value of this subsection**

- Design internal TLS across application components.
- Understand service identity and certificate trust.
- Create repeatable service-to-service encryption patterns.

#### Example: Encrypting communication between frontend and backend

Assume:

```text
frontend -> backend API
backend  -> database
```

The implementation workflow is:

1. Issue a certificate for the backend API.
2. Mount the certificate into the backend Pod.
3. Configure the backend to listen on HTTPS.
4. Distribute the internal CA certificate to frontend clients.
5. Configure the frontend to call the backend using its internal HTTPS DNS name.
6. Enable certificate validation.
7. Configure the database to use TLS if supported.
8. Distribute the database CA certificate to backend clients.
9. Test both communication paths.
10. Monitor certificate expiration and application errors.

The important principle is that both the server and client configurations must support the selected TLS connection.

---

## 13. Mutual TLS (mTLS) and Service Identity

### 13.1 Understanding mutual TLS

Traditional server-side TLS allows a client to verify the identity of a server.

Mutual TLS adds client authentication. Both sides present certificates and validate the identity of the other party.

This is particularly useful in service-to-service communication where services should not trust every connection simply because it originates from the cluster network.

mTLS can provide cryptographic workload identity, but the application or proxy must enforce certificate validation and authorization.

**Value of this subsection**

- Understand the difference between TLS and mTLS.
- Learn how certificates authenticate clients and servers.
- Identify use cases for workload identity.

#### Example: Comparing TLS and mTLS

Consider two services:

```text
Service A -----> Service B
```

With ordinary TLS:

1. Service A connects to Service B.
2. Service B presents its server certificate.
3. Service A validates the certificate.
4. The encrypted connection is established.

With mTLS:

1. Service A connects to Service B.
2. Service B presents its server certificate.
3. Service A validates the server certificate.
4. Service A presents its client certificate.
5. Service B validates the client certificate.
6. Both parties establish an authenticated TLS connection.

The result is mutual authentication rather than server-only authentication.

### 13.2 Issuing client and server certificates

mTLS requires certificates with appropriate extended key usage.

A server certificate should support server authentication. A client certificate should support client authentication.

The internal CA must issue certificates with the appropriate identities and usages.

Applications must be configured to request and validate client certificates.

**Value of this subsection**

- Understand client and server certificate roles.
- Learn how certificate usages affect TLS.
- Prepare certificate resources for mTLS applications.

#### Example: Creating an mTLS server certificate

Create a server Certificate:

```yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: api-server
  namespace: backend
spec:
  secretName: api-server-tls
  issuerRef:
    name: internal-ca-issuer
    kind: ClusterIssuer
  dnsNames:
    - api.backend.svc.cluster.local
  usages:
    - digital signature
    - key encipherment
    - server auth
```

Create a client Certificate:

```yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: frontend-client
  namespace: frontend
spec:
  secretName: frontend-client-tls
  issuerRef:
    name: internal-ca-issuer
    kind: ClusterIssuer
  commonName: frontend-client
  usages:
    - digital signature
    - key encipherment
    - client auth
```

Workflow:

1. Create the server Certificate.
2. Create the client Certificate.
3. Wait until both are ready.
4. Mount the server Secret into the backend.
5. Mount the client Secret into the frontend.
6. Configure the backend to require client certificates.
7. Configure the frontend to present its client certificate.
8. Configure both applications to trust the appropriate CA.
9. Test successful and rejected connections.

The certificate resources provide the cryptographic identities. The applications must still enforce the mTLS policy.

### 13.3 Applying mTLS policies

mTLS authentication is only one part of a secure communication model.

After validating a client certificate, the server should determine whether the authenticated identity is authorized to access the requested resource.

This requires application authorization or a supporting proxy or service mesh policy.

A certificate proving that a client is trusted does not automatically mean that the client should have unrestricted access.

**Value of this subsection**

- Distinguish authentication from authorization.
- Understand the importance of workload identity.
- Design controlled service-to-service access policies.

#### Example: Restricting access to an internal API

Assume only the frontend service should call the backend API.

The workflow is:

1. Issue a unique client certificate to the frontend.
2. Configure the backend to require certificates from the internal CA.
3. Validate the client certificate chain.
4. Extract or map the client identity.
5. Authorize the frontend identity.
6. Reject untrusted clients.
7. Log authentication and authorization failures.
8. Test both approved and unapproved clients.

A production solution should use stable identities and authorization rules rather than relying only on a certificate's Common Name.

---

# Part VI — Service Mesh and Advanced Encryption Patterns

## 14. TLS with a Kubernetes Service Mesh

### 14.1 Understanding service mesh architecture

A service mesh provides infrastructure for managing service-to-service communication.

Depending on the implementation, it can provide traffic management, service identity, encryption, mTLS, telemetry, and policy enforcement.

Common implementations include Istio and Linkerd.

A service mesh can automate certificate provisioning and mTLS between participating workloads, reducing the need to configure TLS independently in every application.

However, a service mesh does not remove the need to understand certificates, trust, and application security.

**Value of this subsection**

- Understand why organizations adopt service meshes.
- Learn how service meshes simplify internal encryption.
- Distinguish application-managed TLS from mesh-managed TLS.

#### Example: Comparing application TLS and service mesh mTLS

Consider two microservices:

```text
frontend -> backend
```

With application-managed TLS:

1. cert-manager issues certificates.
2. Certificates are mounted into both applications.
3. Each application configures its TLS settings.
4. Clients validate server certificates.
5. The backend validates client certificates if mTLS is required.

With service mesh-managed mTLS:

1. The mesh provisions workload identities.
2. Proxies handle encryption.
3. The mesh validates peer identities.
4. Policies control which services may communicate.
5. Telemetry records communication behavior.

The service mesh can simplify operations, but its own certificate authority and trust configuration must be managed carefully.

### 14.2 Enabling mTLS with a service mesh

Service meshes generally provide configuration resources that define the desired TLS behavior.

For Istio, a PeerAuthentication resource can control inbound mTLS requirements.

A strict policy requires participating workloads to use mTLS for communication within the selected scope.

**Value of this subsection**

- Learn how mesh-level mTLS policies work.
- Understand workload participation requirements.
- Enforce consistent encryption policies.

#### Example: Enforcing strict mTLS with Istio

Assume Istio is installed and the application workloads are part of the mesh.

Create:

```yaml
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: default
  namespace: backend
spec:
  mtls:
    mode: STRICT
```

Apply it:

```bash
kubectl apply -f peer-authentication.yaml
```

Workflow:

1. Confirm that Istio is installed.
2. Confirm that the target workloads have mesh proxies.
3. Review existing traffic policies.
4. Apply the PeerAuthentication resource.
5. Test communication between participating workloads.
6. Test communication from a non-mesh client.
7. Inspect proxy logs and mesh telemetry.
8. Investigate any rejected connections.

Strict mTLS can break workloads that are not configured to participate in the mesh. Apply it only after validating the communication paths.

### 14.3 Choosing between cert-manager and service mesh certificate management

cert-manager and service meshes can complement each other.

cert-manager is primarily focused on certificate lifecycle management through Kubernetes resources and external or internal issuers.

A service mesh focuses on workload identity and secure service communication.

A platform may use cert-manager for public application certificates and a service mesh's own CA for short-lived workload certificates.

**Value of this subsection**

- Understand the different responsibilities of the tools.
- Avoid duplicating certificate management unnecessarily.
- Design a coherent certificate architecture.

#### Example: Combining cert-manager and Istio

An enterprise platform wants:

- Public HTTPS for external users.
- Internal mTLS between application services.

A possible architecture is:

1. Use cert-manager with Let's Encrypt for public application certificates.
2. Store the public certificate in the appropriate TLS Secret.
3. Configure the external Gateway or Ingress to terminate HTTPS.
4. Use Istio workload identities for internal mTLS.
5. Apply mesh authorization policies.
6. Monitor certificate and proxy health.
7. Document the separate public and internal trust domains.

This avoids assuming that one certificate mechanism must handle every communication path.

---

# Part VII — Security, Operations, and Troubleshooting

## 15. Certificate Security and Secret Management

### 15.1 Protecting private keys and Kubernetes Secrets

TLS private keys are sensitive cryptographic material.

Anyone with access to a server's private key may be able to impersonate that service, depending on the circumstances and the validity of the certificate.

Kubernetes Secrets should therefore be protected through RBAC, encryption at rest, controlled backup access, and secure delivery mechanisms.

For high-security environments, external secret managers or hardware-backed key management may be appropriate.

**Value of this subsection**

- Understand the risks of private key exposure.
- Apply least-privilege access controls.
- Improve Kubernetes Secret management.

#### Example: Restricting access to TLS Secrets

Inspect the permissions of a service account:

```bash
kubectl auth can-i get secrets \
  --as=system:serviceaccount:backend:orders
```

Review RBAC:

```bash
kubectl get roles,rolebindings -n backend
```

Workflow:

1. Identify which Pods require access to the TLS Secret.
2. Identify the service accounts used by those Pods.
3. Review their RBAC permissions.
4. Remove unnecessary Secret access.
5. Enable encryption at rest for Kubernetes Secrets.
6. Restrict access to cluster backups.
7. Audit access to private key material.

Avoid granting broad permissions such as unrestricted Secret access to application teams.

### 15.2 Certificate rotation and private key rotation

Certificate rotation replaces certificates before expiration or when security requirements change.

Private key rotation is also important because replacing only the certificate while retaining a compromised private key does not solve a key compromise incident.

Rotation must account for application reload behavior and trust distribution.

For internal PKI, CA rotation requires special care because clients must trust the appropriate CA during the transition.

**Value of this subsection**

- Understand the difference between certificate renewal and key rotation.
- Plan safe certificate replacement.
- Avoid service interruptions during trust changes.

#### Example: Planning an internal CA rotation

Assume an organization must replace an aging internal CA.

A safe transition can follow this pattern:

1. Create the new CA.
2. Distribute the new CA certificate to trusted clients.
3. Ensure clients trust both old and new CAs during the transition.
4. Begin issuing new workload certificates from the new CA.
5. Replace existing workload certificates.
6. Verify that applications use the new certificates.
7. Monitor for clients still depending on the old CA.
8. Remove trust in the old CA only after all dependencies have migrated.
9. Protect and retire the old CA according to policy.

Trust distribution must be planned before replacing the CA used by production workloads.

### 15.3 Integrating external secret management

Kubernetes Secrets provide a native way to deliver sensitive information to workloads, but large organizations may require centralized secret governance.

External secret managers can provide controlled access, auditing, and integration with existing security systems.

Examples include HashiCorp Vault and cloud-provider key management services.

The architecture should define where private keys are generated, where they are stored, and which systems can access them.

**Value of this subsection**

- Understand external secret management options.
- Reduce uncontrolled private key distribution.
- Align certificate management with enterprise security policies.

#### Example: Designing a Vault-integrated certificate workflow

An organization already uses HashiCorp Vault for secrets.

A possible workflow is:

1. Define a PKI secrets engine in Vault.
2. Configure the appropriate issuing CA.
3. Define certificate issuance policies.
4. Configure Kubernetes authentication.
5. Allow authorized workloads or automation systems to request certificates.
6. Deliver certificate material using a supported integration.
7. Configure applications to reload certificates.
8. Audit certificate issuance and access.

The integration method depends on the selected Vault and Kubernetes tooling. cert-manager also supports external issuer integrations through suitable plugins and controllers.

---

## 16. Troubleshooting TLS and cert-manager

### 16.1 Troubleshooting Certificate issuance failures

Certificate issuance can fail for several reasons:

- Invalid Issuer configuration.
- Incorrect domain names.
- DNS resolution problems.
- Failed ACME challenges.
- Missing DNS provider credentials.
- Incorrect Ingress configuration.
- Network restrictions.
- CA rate limits.

cert-manager exposes Kubernetes resources and events that help identify the cause.

**Value of this subsection**

- Diagnose failed certificate requests.
- Understand the cert-manager resource lifecycle.
- Build a structured troubleshooting workflow.

#### Example: Investigating a Certificate that is not Ready

Start with:

```bash
kubectl get certificates -A
```

Inspect the Certificate:

```bash
kubectl describe certificate app-example-com
```

Check CertificateRequests:

```bash
kubectl get certificaterequests -A
```

Check ACME resources:

```bash
kubectl get orders -A
kubectl get challenges -A
```

Then:

1. Identify the first resource that reports a failure.
2. Review its events.
3. Check the Issuer status.
4. Verify DNS resolution.
5. Verify challenge reachability.
6. Inspect cert-manager controller logs.
7. Correct the underlying configuration.
8. Allow cert-manager to reconcile the resource.

Start with the earliest failed stage instead of repeatedly deleting and recreating resources.

### 16.2 Troubleshooting TLS handshake errors

A TLS handshake can fail even when the server is reachable.

Common causes include:

- Expired certificates.
- Hostname mismatch.
- Untrusted CA.
- Missing intermediate certificates.
- Unsupported TLS versions.
- Incorrect server configuration.
- Client certificate requirements that are not satisfied.

The error message alone may not reveal the underlying problem.

**Value of this subsection**

- Understand common TLS connection failures.
- Use OpenSSL to collect diagnostic evidence.
- Distinguish certificate errors from network errors.

#### Example: Investigating a failed HTTPS connection

Test the endpoint:

```bash
curl -Iv https://app.example.com
```

Inspect the presented certificate:

```bash
openssl s_client \
  -connect app.example.com:443 \
  -servername app.example.com \
  -showcerts
```

Then:

1. Check whether the server responds.
2. Inspect the certificate subject and SANs.
3. Check the expiration date.
4. Verify the issuer chain.
5. Review the verification result.
6. Check whether the client trusts the issuing CA.
7. Review the Ingress controller logs.
8. Compare the certificate stored in Kubernetes with the certificate presented by the endpoint.

This process helps identify whether the problem originates from the certificate, trust chain, or TLS termination configuration.

### 16.3 Troubleshooting internal TLS and mTLS

Internal TLS introduces additional dependencies.

The client must trust the CA, the server certificate must contain the correct DNS name, and both applications must use compatible TLS settings.

With mTLS, the server must also validate the client certificate.

NetworkPolicies, service mesh policies, and application configuration can introduce further restrictions.

**Value of this subsection**

- Diagnose internal certificate and trust problems.
- Understand client and server authentication failures.
- Trace communication problems across Kubernetes services.

#### Example: Troubleshooting an internal HTTPS connection

Assume the frontend cannot connect to:

```text
https://orders.backend.svc.cluster.local
```

Follow this workflow:

1. Verify the Service:

   ```bash
   kubectl get svc -n backend orders
   ```

2. Verify the backend Pods:

   ```bash
   kubectl get pods -n backend
   ```

3. Inspect the Certificate:

   ```bash
   kubectl describe certificate orders-internal -n backend
   ```

4. Verify the TLS Secret:

   ```bash
   kubectl get secret orders-internal-tls -n backend
   ```

5. Check the certificate SAN:

   ```bash
   kubectl get secret orders-internal-tls \
     -n backend \
     -o jsonpath='{.data.tls\.crt}' \
     | base64 -d \
     | openssl x509 -noout -ext subjectAltName
   ```

6. Verify that the frontend trusts the issuing CA.
7. Inspect backend application logs.
8. Test the connection from the frontend Pod.
9. Review NetworkPolicies or mesh authorization policies.

For mTLS, also verify that the frontend presents an appropriate client certificate and that the backend trusts its issuer.

---

## 17. Monitoring, Automation, and Enterprise Operations

### 17.1 Monitoring certificate health

Certificate management should be monitored like any other critical infrastructure capability.

A certificate may be valid today but close to expiration. A Certificate resource may also be stuck in an issuance or renewal process.

Monitoring should include certificate readiness, expiration, renewal failures, ACME errors, and application-level TLS availability.

**Value of this subsection**

- Detect certificate problems before outages occur.
- Improve operational visibility.
- Build proactive alerting.

#### Example: Monitoring certificate expiration

Start by listing certificates:

```bash
kubectl get certificates -A
```

Inspect the certificate status:

```bash
kubectl describe certificate app-example-com
```

A monitoring workflow can then:

1. Collect certificate readiness information.
2. Track expiration timestamps.
3. Track renewal failures.
4. Alert when certificates approach expiration.
5. Monitor cert-manager controller health.
6. Monitor public HTTPS endpoint availability.
7. Verify that the served certificate matches the expected Secret.

Prometheus-based monitoring can be integrated using cert-manager's available metrics and suitable endpoint checks.

### 17.2 Automating certificate management with GitOps

GitOps provides a declarative approach to managing Kubernetes configuration.

Certificate resources, Issuers, and relevant application configuration can be maintained in Git and reconciled into the cluster through tools such as Argo CD or Flux.

Sensitive private key material should not be committed to Git in plaintext.

GitOps can manage the desired certificate configuration while cert-manager manages the actual issuance and renewal.

**Value of this subsection**

- Apply infrastructure-as-code principles to certificate management.
- Improve consistency across clusters.
- Establish version-controlled certificate configuration.

#### Example: Managing a Certificate through GitOps

A repository might use this structure:

```text
kubernetes/
├── cert-manager/
│   ├── issuer/
│   │   ├── letsencrypt-staging.yaml
│   │   └── letsencrypt-production.yaml
│   └── certificates/
│       └── app-certificate.yaml
│
├── applications/
│   └── frontend/
│       ├── deployment.yaml
│       └── ingress.yaml
│
└── security/
    └── trust/
        └── internal-ca-config.yaml
```

Workflow:

1. Store Issuer and Certificate definitions in Git.
2. Review changes through pull requests.
3. Validate YAML and policy requirements.
4. Merge approved changes.
5. Let Argo CD or Flux reconcile the resources.
6. Let cert-manager perform issuance and renewal.
7. Monitor resource status and certificate readiness.

Use a dedicated secret-management solution or encryption mechanism for sensitive material.

### 17.3 Building an enterprise certificate management standard

Large organizations need consistent rules for certificate ownership, issuance, renewal, and trust.

A certificate management standard should define approved issuers, naming conventions, validity requirements, private key protection, renewal policies, and incident response procedures.

It should also distinguish public certificates from internal PKI certificates.

**Value of this subsection**

- Standardize certificate operations.
- Improve security governance.
- Establish clear ownership and support responsibilities.

#### Example: Defining an enterprise TLS standard

A platform team creates a certificate management policy.

The workflow is:

1. Define approved public and private CAs.
2. Define when to use Let's Encrypt and when to use internal PKI.
3. Establish certificate naming conventions.
4. Define permitted SANs and key usages.
5. Restrict who can create Issuer and Certificate resources.
6. Define private key storage requirements.
7. Establish renewal and rotation procedures.
8. Configure monitoring and alerting.
9. Define certificate incident response.
10. Review the policy periodically.

The resulting standard becomes the foundation for secure and consistent TLS deployment across Kubernetes environments.

---

# Part VIII — Capstone Projects

## 18. Practical Implementation Projects

The final section combines the concepts from the previous chapters into realistic implementation exercises.

Each project should be completed in a controlled environment and documented with configuration files, test results, and troubleshooting notes.

### 18.1 Project 1 — Secure a public Kubernetes application with Let's Encrypt

The first project demonstrates the complete public certificate lifecycle.

Participants will install cert-manager, configure an ACME issuer, request a certificate, and secure an application through an HTTPS Ingress.

**Value of this subsection**

- Apply cert-manager fundamentals.
- Automate public certificate issuance.
- Configure and validate HTTPS access.

#### Example: Deploying an HTTPS application

**Prerequisites**

- Kubernetes cluster.
- Helm.
- Ingress controller.
- Public DNS record.
- Publicly reachable HTTP endpoint.

**Workflow**

1. Install cert-manager.
2. Verify its controllers and CRDs.
3. Create a Let's Encrypt staging ClusterIssuer.
4. Deploy a sample application.
5. Create a Kubernetes Service.
6. Create an Ingress with the cert-manager issuer annotation.
7. Wait for ACME validation.
8. Inspect the Certificate and Secret.
9. Test HTTPS using `curl`.
10. Replace the staging issuer with a production issuer after successful validation.

**Expected result:** A publicly accessible application protected by a publicly trusted TLS certificate.

### 18.2 Project 2 — Implement internal TLS between Kubernetes services

The second project focuses on private certificate issuance and service-to-service encryption.

Participants will create an internal CA, issue certificates for application services, distribute trust, and configure clients to validate server certificates.

**Value of this subsection**

- Implement private PKI concepts.
- Configure internal certificates.
- Encrypt application communication inside the cluster.

#### Example: Encrypting frontend-to-backend communication

**Prerequisites**

- Working Kubernetes cluster.
- cert-manager installed.
- Frontend and backend applications.
- Internal CA for lab use.

**Workflow**

1. Bootstrap an internal CA.
2. Create a CA ClusterIssuer.
3. Create a Certificate resource for the backend.
4. Mount the TLS Secret into the backend Pod.
5. Configure the backend to listen on HTTPS.
6. Distribute the internal CA certificate to the frontend.
7. Configure the frontend to validate the backend certificate.
8. Test the connection using the internal Service DNS name.
9. Verify that an untrusted certificate is rejected.
10. Document certificate renewal and application reload behavior.

**Expected result:** The frontend communicates with the backend over a validated TLS connection.

### 18.3 Project 3 — Implement mutual TLS between microservices

The third project introduces client certificate authentication.

Participants will issue client and server certificates, configure both applications, and validate that only authorized clients can establish the required connection.

**Value of this subsection**

- Understand certificate-based workload identity.
- Implement mTLS.
- Distinguish authentication from authorization.

#### Example: Restricting backend access with mTLS

**Prerequisites**

- cert-manager.
- Internal CA.
- Two TLS-capable applications.
- Appropriate certificate and trust configuration.

**Workflow**

1. Create a server certificate for the backend.
2. Create a client certificate for the frontend.
3. Mount the server certificate into the backend.
4. Mount the client certificate into the frontend.
5. Configure the backend to require client authentication.
6. Configure the frontend to present its client certificate.
7. Configure both applications to trust the internal CA.
8. Test an authenticated connection.
9. Test a connection without a client certificate.
10. Test a connection using an untrusted client certificate.
11. Implement authorization for the approved client identity.

**Expected result:** The backend accepts only connections that satisfy the configured mTLS authentication and authorization policies.

### 18.4 Project 4 — Design an enterprise Kubernetes TLS architecture

The final project combines public HTTPS, internal PKI, automated certificate management, and operational security.

Participants will design an architecture that supports several application teams and multiple communication paths.

**Value of this subsection**

- Apply TLS concepts to enterprise infrastructure.
- Integrate certificate management into platform engineering.
- Produce a maintainable and secure architecture.

#### Example: Building an enterprise TLS platform

Assume an organization operates several Kubernetes clusters.

The platform must support:

- Public application endpoints.
- Internal service-to-service encryption.
- Private application APIs.
- Automated certificate renewal.
- Centralized monitoring.
- Controlled certificate issuance.

**Workflow**

1. **Define security requirements**
   - Identify external and internal communication paths.
   - Classify data sensitivity.
   - Define TLS and mTLS requirements.

2. **Design the PKI architecture**
   - Select approved public CAs.
   - Design internal root and intermediate CAs.
   - Define certificate issuance policies.

3. **Deploy cert-manager**
   - Install cert-manager through Helm.
   - Configure approved Issuers and ClusterIssuers.
   - Restrict certificate issuance permissions.

4. **Secure external traffic**
   - Configure Ingress or Gateway API.
   - Integrate Let's Encrypt.
   - Automate public certificate renewal.

5. **Secure internal traffic**
   - Issue certificates for internal services.
   - Distribute trusted CA certificates.
   - Configure application TLS and mTLS where required.

6. **Automate operations**
   - Manage certificate resources through GitOps.
   - Automate installation and configuration.
   - Integrate with enterprise secret management.

7. **Implement monitoring**
   - Track certificate expiration.
   - Monitor issuance failures.
   - Validate public and internal TLS endpoints.

8. **Implement security governance**
   - Restrict access to private keys.
   - Define certificate ownership.
   - Establish rotation and revocation procedures.

9. **Test reliability**
   - Simulate certificate expiration scenarios.
   - Test CA rotation.
   - Test application reload behavior.
   - Validate recovery after component restarts.

10. **Document the solution**
    - Create architecture diagrams.
    - Document deployment procedures.
    - Define operational responsibilities.
    - Publish troubleshooting runbooks.

**Expected result:** A documented enterprise TLS architecture with automated issuance, controlled trust distribution, secure application communication, and operational monitoring.

---

# Final Thoughts

TLS is more than a configuration option for an Ingress controller. It is a fundamental security mechanism that must be considered throughout the communication architecture of a Kubernetes platform.

A publicly trusted certificate protects the connection between an external client and an application entry point. Internal certificates protect communication between workloads. Mutual TLS adds client authentication and enables stronger workload identity.

cert-manager makes certificate management practical at Kubernetes scale by automating issuance and renewal. Let's Encrypt provides a convenient public CA integration, while private certificate authorities support internal services and enterprise trust requirements.

The most important architectural lessons are:

- **Encryption must cover the complete communication path:** HTTPS at the cluster edge does not automatically encrypt backend or internal traffic.
- **Certificates establish identity:** Clients must validate the certificate chain and hostname.
- **Trust must be distributed:** Private CA certificates must reach the clients that need to trust them.
- **Private keys must remain protected:** Access to TLS Secrets should be restricted.
- **Renewal must be automated:** Certificate expiration should not become an application outage.
- **Authentication and authorization are different:** mTLS authenticates workloads, while policies determine what they are allowed to access.
- **Certificate lifecycle management is an operational responsibility:** Issuance, renewal, rotation, revocation, monitoring, and recovery must be planned together.

The goal is not simply to enable HTTPS. It is to build a Kubernetes platform where every important communication path has an appropriate encryption, identity, and trust model.

---

# Further Reading and Official Documentation

The following documentation provides the technical foundation for the concepts and practical exercises in this ebook.

1. [cert-manager Documentation](https://cert-manager.io/docs/) — Installation, architecture, certificate resources, and configuration.
2. [cert-manager ACME Configuration](https://cert-manager.io/docs/configuration/acme/) — ACME accounts, issuers, and challenge solvers.
3. [cert-manager Certificate Resources](https://cert-manager.io/docs/usage/certificate/) — Certificate issuance, Secrets, and renewal.
4. [cert-manager HTTP-01 Challenges](https://cert-manager.io/docs/configuration/acme/http01/) — HTTP domain validation.
5. [cert-manager DNS-01 Challenges](https://cert-manager.io/docs/configuration/acme/dns01/) — DNS-based domain validation.
6. [Kubernetes Ingress Documentation](https://kubernetes.io/docs/concepts/services-networking/ingress/) — HTTPS and TLS termination.
7. [Kubernetes Gateway API](https://gateway-api.sigs.k8s.io/) — Modern Kubernetes traffic management.
8. [Kubernetes Secrets](https://kubernetes.io/docs/concepts/configuration/secret/) — TLS Secret storage and management.
9. [Let's Encrypt Documentation](https://letsencrypt.org/docs/) — Public certificate issuance and ACME.
10. [Let's Encrypt Rate Limits](https://letsencrypt.org/docs/rate-limits/) — Production issuance limits and staging recommendations.
11. [cert-manager Trust Documentation](https://cert-manager.io/docs/trust/) — Internal CA trust distribution.
12. [cert-manager CA Issuer](https://cert-manager.io/docs/configuration/ca/) — Private PKI integration.
13. [Istio Security Documentation](https://istio.io/latest/docs/concepts/security/) — Workload identity and service-to-service mTLS.

---

# Suggested Lab Environment

For the best learning experience, prepare the following environment:

| Component | Purpose |
|---|---|
| Linux server or virtual machines | Infrastructure for Kubernetes |
| Kubernetes cluster | Application orchestration |
| Helm | cert-manager installation |
| cert-manager | Certificate automation |
| NGINX Ingress Controller or Gateway implementation | External traffic management |
| Public DNS domain | Let's Encrypt validation |
| Internal CA | Private certificate issuance |
| OpenSSL | Certificate inspection and testing |
| trust-manager | Internal CA trust distribution |
| Prometheus and Grafana | Monitoring |
| Argo CD or Flux | GitOps-based certificate configuration |

**Lab recommendation:** Start with a simple public HTTPS application using the Let's Encrypt staging environment. Once that works, create an internal CA and encrypt communication between two services. Finish by implementing mTLS or a service mesh. This progression introduces one new security concept at a time and makes troubleshooting significantly easier.

## Recommended learning progression

| Phase | Chapters | Practical milestone |
|---|---|---|
| TLS fundamentals | 1–3 | Understand certificates and PKI |
| cert-manager | 4–5 | Install and verify cert-manager |
| Public certificates | 6–8 | Issue a Let's Encrypt certificate |
| External encryption | 9–10 | Secure an application with HTTPS |
| Internal encryption | 11–12 | Configure internal service TLS |
| Advanced identity | 13–14 | Implement mTLS or service mesh security |
| Operations | 15–17 | Secure, monitor, and automate certificates |
| Final implementation | 18 | Design an enterprise TLS platform |

The best way to master Kubernetes traffic encryption is to build it incrementally, verify every communication path, and understand exactly which component is responsible for issuing, distributing, presenting, and validating each certificate.

