---
title: "250 DevOps Interview Questions: Terraform, IAM, OpenShift, SRE & Argo CD"
date: 2027-01-02 09:00:00 +0100
categories: [Tech, Career, DevOps]
tags: [terraform, iam, openshift, sre, argocd, interview, kubernetes, devops]
toc: true
---
{% raw %}
This guide collects **250 interview questions and answers** across five topics that come up in senior DevOps, Platform Engineering, and SRE interviews:

1. [Terraform](#1-terraform) — Q1–Q50
2. [AWS IAM](#2-aws-iam) — Q51–Q100
3. [OpenShift](#3-openshift) — Q101–Q150
4. [SRE](#4-sre) — Q151–Q200
5. [Argo CD & GitOps](#5-argo-cd--gitops) — Q201–Q250

Each question is answered in a structured, practical way – with commands, code examples, and a takeaway.

---

## 1. Terraform

### Q1: What is Terraform state, and why is it important?
**Answer:** The state file maps your configuration to real-world resources. It is the source of truth for what Terraform manages. Without it, Terraform cannot know what exists.
**Takeaway:** Treat state like production data – remote, locked, encrypted, backed up.

### Q2: What is a remote backend?
**Answer:** A remote backend stores state outside your local machine (e.g., S3 + DynamoDB). It enables team collaboration, locking, and durability.
**Takeaway:** Local state is a single point of failure.

### Q3: How does state locking work?
**Answer:** Terraform acquires a lock before applying changes. With S3, DynamoDB provides the lock. If another process holds the lock, the apply is blocked.
**Takeaway:** Locking prevents concurrent applies from corrupting state.

### Q4: What is state drift?
**Answer:** Drift is when real infrastructure differs from the state. It happens when someone changes resources outside Terraform.
**Takeaway:** `terraform plan` detects drift. Read the plan before applying.

### Q5: How do you handle drift?
**Answer:** Run `terraform plan`. Decide whether to revert reality (apply Terraform) or adopt reality (update code). Document the decision.
**Takeaway:** Drift is a signal, not a failure.

### Q6: What is `terraform import`?
**Answer:** It brings an existing resource under Terraform management by adding it to state. You still need to write the matching configuration.
**Takeaway:** Import is a bridge – always follow with a plan that shows no changes.

### Q7: What is `prevent_destroy`?
**Answer:** A lifecycle rule that prevents Terraform from destroying a resource.
```hcl
lifecycle {
  prevent_destroy = true
}
```
**Takeaway:** Use it for databases, S3 buckets, and IAM roles.

### Q8: What are workspaces?
**Answer:** Workspaces allow multiple state files from the same configuration – typically for environments like dev, staging, prod.
**Takeaway:** Use workspaces for simple environments; use separate directories for complex ones.

### Q9: What is `terraform taint`?
**Answer:** It marks a resource for destruction and recreation on the next apply. In newer versions, use `terraform apply -replace=<resource>`.
**Takeaway:** Taint/replace is for recreating resources that are in a bad state.

### Q10: What is `terraform refresh`?
**Answer:** It updates the state with the real-world state. It does not change infrastructure.
**Takeaway:** `terraform plan` already refreshes; a separate refresh is rarely needed.

### Q11: What is a provider?
**Answer:** A provider is a plugin that interacts with an API (AWS, Azure, GCP, Kubernetes). It defines resource types and data sources.
**Takeaway:** Providers are versioned – pin them.

### Q12: How do you pin provider versions?
**Answer:** Use `required_providers` in the `terraform` block:
```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}
```
**Takeaway:** Pinning prevents accidental breaking changes.

### Q13: What is a module?
**Answer:** A reusable collection of Terraform configurations. Modules can be local or from a registry.
**Takeaway:** Modules are how you scale Terraform without copy-paste.

### Q14: What is a child module vs. a root module?
**Answer:** The root module is the configuration you run. Child modules are called from the root.
**Takeaway:** Keep root modules small; put reusable logic in child modules.

### Q15: What are inputs and outputs?
**Answer:** Inputs are variables passed into a module. Outputs are values exposed by a module.
**Takeaway:** Inputs make modules configurable; outputs make them composable.

### Q16: What is `terraform.tfvars`?
**Answer:** A file that provides values for input variables. It is loaded automatically if named `terraform.tfvars`.
**Takeaway:** Use `*.auto.tfvars` for environment-specific values.

### Q17: What is a data source?
**Answer:** A data source reads information from an API without managing a resource (e.g., `data "aws_ami"`).
**Takeaway:** Data sources are for reading; resources are for managing.

### Q18: What is `depends_on`?
**Answer:** An explicit dependency between resources. Terraform usually infers dependencies, but `depends_on` is for cases it cannot.
**Takeaway:** Use `depends_on` sparingly – implicit dependencies are better.

### Q19: What is `count` vs. `for_each`?
**Answer:** `count` creates N copies indexed by number. `for_each` creates copies indexed by a map or set of strings.
**Takeaway:** Use `for_each` when keys are meaningful; `count` when you just need N.

### Q20: What is a dynamic block?
**Answer:** A way to generate nested blocks dynamically from a list or map.
```hcl
dynamic "ingress" {
  for_each = var.ingress_rules
  content {
    from_port = ingress.value.from_port
    to_port   = ingress.value.to_port
  }
}
```
**Takeaway:** Dynamic blocks reduce repetition for repeated nested blocks.

### Q21: What is `terraform output`?
**Answer:** Displays the outputs of a configuration.
**Takeaway:** Outputs are how you pass values between modules or to CI/CD.

### Q22: What is `terraform validate`?
**Answer:** Validates the syntax and configuration without accessing the API.
**Takeaway:** Run it in CI before `plan`.

### Q23: What is `terraform fmt`?
**Answer:** Formats configuration files to canonical style.
**Takeaway:** Run it in CI to keep code consistent.

### Q24: What is `terraform plan -out`?
**Answer:** Saves the plan to a file, which can be applied later with `terraform apply <planfile>`.
**Takeaway:** Use saved plans in CI/CD for review and approval.

### Q25: What is `terraform destroy`?
**Answer:** Destroys all resources managed by the configuration.
**Takeaway:** Use with caution – `prevent_destroy` protects critical resources.

### Q26: What is `terraform state list`?
**Answer:** Lists resources in the state.
**Takeaway:** Useful for auditing what Terraform manages.

### Q27: What is `terraform state mv`?
**Answer:** Moves a resource in state to a new address.
**Takeaway:** Use it when refactoring module paths.

### Q28: What is `terraform state rm`?
**Answer:** Removes a resource from state without destroying it.
**Takeaway:** Use it when you want to stop managing a resource.

### Q29: What is `terraform graph`?
**Answer:** Outputs a visual representation of dependencies.
**Takeaway:** Useful for debugging dependency issues.

### Q30: What is `terraform console`?
**Answer:** An interactive console for evaluating expressions.
**Takeaway:** Useful for testing functions and variable values.

### Q31: What is `terraform test`?
**Answer:** A testing framework for Terraform configurations (introduced in newer versions).
**Takeaway:** Use it to validate modules with assertions.

### Q32: What is a provisioner?
**Answer:** A provisioner runs scripts on a resource after creation (e.g., `local-exec`, `remote-exec`).
**Takeaway:** Provisioners are a last resort – prefer cloud-init or configuration management.

### Q33: What is `terraform_remote_state`?
**Answer:** A data source that reads outputs from another state file.
**Takeaway:** Use it to share outputs between configurations – but be aware of coupling.

### Q34: What is a backend configuration?
**Answer:** The `backend` block defines where state is stored.
**Takeaway:** Backend configuration is not stored in state – it must be provided at init.

### Q35: What is `terraform init -migrate-state`?
**Answer:** Migrates state from one backend to another.
**Takeaway:** Use it when changing backends.

### Q36: What is `terraform force-unlock`?
**Answer:** Manually releases a state lock.
**Takeaway:** Use only when a lock is stale – never while another apply is running.

### Q37: What is `terraform apply -auto-approve`?
**Answer:** Skips the approval prompt.
**Takeaway:** Use only in CI/CD, never interactively.

### Q38: What is `terraform plan -detailed-exitcode`?
**Answer:** Returns exit code 2 if there are changes, 0 if no changes, 1 on error.
**Takeaway:** Use it in CI to detect drift.

### Q39: What is `terraform workspace list`?
**Answer:** Lists available workspaces.
**Takeaway:** Workspaces are stored in the backend – not in the configuration.

### Q40: What is `terraform state pull` / `push`?
**Answer:** Pull downloads state; push uploads it.
**Takeaway:** Use with caution – manual state manipulation is risky.

### Q41: What is a null_resource?
**Answer:** A resource that does nothing but can trigger provisioners.
**Takeaway:** Use it for one-off tasks – but prefer dedicated resources.

### Q42: What is `terraform_data`?
**Answer:** A built-in resource for storing arbitrary data and triggering changes.
**Takeaway:** It replaces `null_resource` for many use cases.

### Q43: What is `ignore_changes`?
**Answer:** A lifecycle rule that tells Terraform to ignore changes to specific attributes.
```hcl
lifecycle {
  ignore_changes = [tags["LastModified"]]
}
```
**Takeaway:** Use it when external systems modify attributes.

### Q44: What is `create_before_destroy`?
**Answer:** A lifecycle rule that creates the new resource before destroying the old one.
**Takeaway:** Useful for zero-downtime replacements.

### Q45: What is a `moved` block?
**Answer:** A block that tells Terraform a resource was moved to a new address.
```hcl
moved {
  from = aws_instance.old
  to   = aws_instance.new
}
```
**Takeaway:** Use `moved` instead of `state mv` when refactoring.

### Q46: What is `terraform providers`?
**Answer:** Lists the providers used by the configuration.
**Takeaway:** Useful for auditing provider versions.

### Q47: What is `terraform version`?
**Answer:** Shows Terraform and provider versions.
**Takeaway:** Always know which version you are running.

### Q48: What is `terraform show`?
**Answer:** Shows the current state in human-readable form.
**Takeaway:** Useful for inspecting state without pulling it.

### Q49: What is `terraform state show`?
**Answer:** Shows a single resource from state.
**Takeaway:** Useful for inspecting a specific resource.

### Q50: What is the most important Terraform lesson?
**Answer:** Treat state like production data. Remote, locked, encrypted, backed up. And read the plan before you apply.
**Takeaway:** Terraform is easy until state becomes the problem.

---

## 2. AWS IAM

### Q51: What is IAM?
**Answer:** Identity and Access Management – the service that controls who can do what in AWS.
**Takeaway:** IAM is the foundation of AWS security.

### Q52: What is an IAM user?
**Answer:** An identity with long-term credentials (password, access keys).
**Takeaway:** Use users for humans, roles for services.

### Q53: What is an IAM role?
**Answer:** An identity with temporary credentials, assumed by services or external users.
**Takeaway:** Roles are the secure default for service-to-service access.

### Q54: What is an IAM group?
**Answer:** A collection of users. Policies attached to a group apply to all members.
**Takeaway:** Groups simplify permission management.

### Q55: What is an IAM policy?
**Answer:** A JSON document that defines permissions.
**Takeaway:** Policies are the language of IAM.

### Q56: What are the four core elements of a policy?
**Answer:** Effect, Action, Resource, Condition.
**Takeaway:** Explicit Deny always overrides Allow.

### Q57: What is the principle of least privilege?
**Answer:** Grant only the permissions required to perform a task.
**Takeaway:** Start with no permissions and add only what is needed.

### Q58: What is a permission boundary?
**Answer:** A policy that sets the maximum permissions an identity can have.
**Takeaway:** Use boundaries for delegation within a safe perimeter.

### Q59: What is an SCP?
**Answer:** Service Control Policy – an organization-level policy that limits permissions across accounts.
**Takeaway:** SCPs do not grant permissions – they only limit them.

### Q60: What is the root account?
**Answer:** The account created when you sign up for AWS. It has full access.
**Takeaway:** Never use the root account for daily work. Enable MFA.

### Q61: What is MFA?
**Answer:** Multi-Factor Authentication – a second factor in addition to a password.
**Takeaway:** Enable MFA for root and all console users.

### Q62: What is an access key?
**Answer:** A long-term credential for programmatic access.
**Takeaway:** Avoid access keys – use roles and OIDC.

### Q63: What is STS?
**Answer:** Security Token Service – issues temporary credentials for roles.
**Takeaway:** STS is how roles work under the hood.

### Q64: What is `AssumeRole`?
**Answer:** An STS API call that returns temporary credentials for a role.
**Takeaway:** Use `AssumeRole` for cross-account access.

### Q65: What is a trust policy?
**Answer:** A policy attached to a role that defines who can assume it.
**Takeaway:** The trust policy is the gatekeeper for role assumption.

### Q66: What is an instance profile?
**Answer:** A container for an IAM role that is attached to an EC2 instance.
**Takeaway:** Instance profiles are how EC2 gets role credentials.

### Q67: What is IRSA?
**Answer:** IAM Roles for Service Accounts – allows Kubernetes service accounts to assume IAM roles via OIDC.
**Takeaway:** IRSA is the standard for EKS pod-level IAM.

### Q68: What is OIDC?
**Answer:** OpenID Connect – a protocol for federated identity.
**Takeaway:** OIDC is how CI/CD and Kubernetes assume AWS roles without keys.

### Q69: What is the IAM Access Analyzer?
**Answer:** A tool that identifies resources shared with external entities.
**Takeaway:** Enable it to find unintended public or cross-account access.

### Q70: What is a policy simulation?
**Answer:** A tool that tests whether a policy allows a specific action.
**Takeaway:** Use it before deploying a policy change.

### Q71: What is `aws iam get-policy-version`?
**Answer:** A CLI command to retrieve a policy version.
**Takeaway:** Useful for auditing policy changes.

### Q72: What is a managed policy?
**Answer:** A standalone policy that can be attached to multiple identities.
**Takeaway:** Use managed policies for reusable permissions.

### Q73: What is an inline policy?
**Answer:** A policy embedded in a single identity.
**Takeaway:** Use inline policies for one-off permissions.

### Q74: What is a customer managed policy?
**Answer:** A managed policy created in your account.
**Takeaway:** Customer managed policies are versioned and reusable.

### Q75: What is an AWS managed policy?
**Answer:** A managed policy created and maintained by AWS.
**Takeaway:** AWS managed policies are convenient but often too broad.

### Q76: What is a policy version?
**Answer:** A versioned snapshot of a policy.
**Takeaway:** You can roll back to a previous version.

### Q77: What is the default policy version?
**Answer:** The version that is currently active.
**Takeaway:** Only one version is active at a time.

### Q78: What is `iam:PassRole`?
**Answer:** A permission that allows passing a role to a service.
**Takeaway:** Restrict `iam:PassRole` – it can be used for privilege escalation.

### Q79: What is role chaining?
**Answer:** Assuming a role from another role.
**Takeaway:** Role chaining has session limits – plan accordingly.

### Q80: What is the maximum session duration for a role?
**Answer:** 1 to 12 hours, depending on configuration.
**Takeaway:** Set the minimum required duration.

### Q81: What is an identity-based policy?
**Answer:** A policy attached to an identity (user, group, role).
**Takeaway:** Identity-based policies define what the identity can do.

### Q82: What is a resource-based policy?
**Answer:** A policy attached to a resource (e.g., S3 bucket policy).
**Takeaway:** Resource-based policies define who can access the resource.

### Q83: What is an ACL?
**Answer:** An access control list – a legacy permission mechanism.
**Takeaway:** Prefer policies over ACLs.

### Q84: What is a service-linked role?
**Answer:** A role created by an AWS service to perform actions on your behalf.
**Takeaway:** Do not delete service-linked roles unless you know what they do.

### Q85: What is a service role?
**Answer:** A role assumed by an AWS service to access other services.
**Takeaway:** Service roles are how services get permissions.

### Q86: What is the IAM policy simulator?
**Answer:** A tool that simulates the effect of policies.
**Takeaway:** Use it to debug permission issues.

### Q87: What is a deny-by-default model?
**Answer:** By default, no permissions are granted. You must explicitly allow.
**Takeaway:** IAM is deny-by-default.

### Q88: What is an explicit deny?
**Answer:** A deny statement in a policy. It overrides any allow.
**Takeaway:** Explicit deny always wins.

### Q89: What is an implicit deny?
**Answer:** The absence of an allow statement. It results in a deny.
**Takeaway:** Implicit deny is the default state.

### Q90: What is a permission set?
**Answer:** A collection of policies managed in IAM Identity Center.
**Takeaway:** Permission sets are how you manage SSO access.

### Q91: What is IAM Identity Center?
**Answer:** The successor to AWS SSO – centralized access management.
**Takeaway:** Use it for human access across accounts.

### Q92: What is federated access?
**Answer:** Access via an external identity provider (e.g., Okta, Azure AD).
**Takeaway:** Federation avoids creating IAM users.

### Q93: What is a SAML assertion?
**Answer:** A signed XML document that asserts identity.
**Takeaway:** SAML is how enterprise SSO works with AWS.

### Q94: What is a web identity?
**Answer:** An identity from an OIDC provider (e.g., GitHub Actions, Kubernetes).
**Takeaway:** Web identity is how CI/CD assumes roles without keys.

### Q95: What is a service account in EKS?
**Answer:** A Kubernetes service account that can be mapped to an IAM role via IRSA.
**Takeaway:** IRSA is the standard for pod-level IAM.

### Q96: What is the IAM best practice for CI/CD?
**Answer:** Use OIDC federation – no long-lived access keys.
**Takeaway:** OIDC is the secure default for CI/CD.

### Q97: What is an IAM policy condition?
**Answer:** A condition that must be met for a statement to apply.
**Takeaway:** Conditions add context-aware permissions.

### Q98: What is `aws:PrincipalTag`?
**Answer:** A condition key that matches tags on the principal.
**Takeaway:** Use it for attribute-based access control.

### Q99: What is an ABAC policy?
**Answer:** Attribute-Based Access Control – permissions based on tags.
**Takeaway:** ABAC scales better than role-based policies.

### Q100: What is the most important IAM lesson?
**Answer:** Roles over users, least privilege, explicit deny wins. And never use the root account for daily work.
**Takeaway:** IAM is the security foundation of everything in AWS.

---

## 3. OpenShift

### Q101: What is OpenShift?
**Answer:** An enterprise Kubernetes distribution by Red Hat with additional features and stricter security defaults.
**Takeaway:** OpenShift is Kubernetes with guardrails.

### Q102: What is a Security Context Constraint (SCC)?
**Answer:** OpenShift's replacement for PodSecurityPolicies. It defines what a pod can do.
**Takeaway:** SCCs are stricter by default than vanilla Kubernetes.

### Q103: What is a Route?
**Answer:** OpenShift's native resource for exposing services externally.
**Takeaway:** Routes are the OpenShift-native alternative to Ingress.

### Q104: What is a BuildConfig?
**Answer:** A resource that defines how to build an image from source.
**Takeaway:** BuildConfigs are OpenShift's built-in CI/CD layer.

### Q105: What is an ImageStream?
**Answer:** A resource that tracks image versions and triggers deployments.
**Takeaway:** ImageStreams are how OpenShift tracks image changes.

### Q106: What is Source-to-Image (S2I)?
**Answer:** A build strategy that takes source code and produces a container image.
**Takeaway:** S2I is OpenShift's native build mechanism.

### Q107: What is the `oc` CLI?
**Answer:** The OpenShift CLI – a superset of `kubectl`.
**Takeaway:** Everything you do with `kubectl` works with `oc`.

### Q108: What is a Project in OpenShift?
**Answer:** A Kubernetes namespace with additional OpenShift annotations.
**Takeaway:** Projects are namespaces with extra metadata.

### Q109: What is the OpenShift Router?
**Answer:** The ingress controller based on HAProxy.
**Takeaway:** The Router handles Routes and Ingress.

### Q110: What is an Operator?
**Answer:** A controller that manages the lifecycle of a complex application.
**Takeaway:** Operators encode operational knowledge.

### Q111: What is OperatorHub?
**Answer:** The catalog of operators available in OpenShift.
**Takeaway:** OperatorHub is how you install operators.

### Q112: What is OLM?
**Answer:** Operator Lifecycle Manager – manages operator installation and upgrades.
**Takeaway:** OLM is the operator package manager.

### Q113: What is a Custom Resource Definition (CRD)?
**Answer:** A way to extend the Kubernetes API with custom resources.
**Takeaway:** CRDs are how operators define their resources.

### Q114: What is a Custom Resource (CR)?
**Answer:** An instance of a CRD.
**Takeaway:** CRs are the objects managed by operators.

### Q115: What is the OpenShift Web Console?
**Answer:** The web UI for managing OpenShift.
**Takeaway:** The console is useful for visibility and troubleshooting.

### Q116: What is the OpenShift monitoring stack?
**Answer:** Prometheus, Grafana, and Alertmanager, integrated with OpenShift.
**Takeaway:** Monitoring is built-in in OpenShift.

### Q117: What is the OpenShift logging stack?
**Answer:** Loki-based logging (in newer versions) or EFK.
**Takeaway:** Logging is integrated with the platform.

### Q118: What is the OpenShift SDN?
**Answer:** The network plugin (OVN-Kubernetes or OpenShift SDN).
**Takeaway:** OpenShift manages networking by default.

### Q119: What is a NetworkPolicy?
**Answer:** A Kubernetes resource that controls pod-to-pod traffic.
**Takeaway:** NetworkPolicies are supported in OpenShift.

### Q120: What is the OpenShift Pipelines operator?
**Answer:** An operator that provides Tekton-based CI/CD pipelines.
**Takeaway:** OpenShift Pipelines is the native CI/CD solution.

### Q121: What is the OpenShift GitOps operator?
**Answer:** An operator that provides Argo CD for GitOps.
**Takeaway:** GitOps is integrated into OpenShift.

### Q122: What is the OpenShift Service Mesh?
**Answer:** An Istio-based service mesh.
**Takeaway:** Service Mesh is optional and adds complexity.

### Q123: What is the OpenShift Virtualization?
**Answer:** A feature that allows running VMs alongside containers.
**Takeaway:** Virtualization is for legacy workloads.

### Q124: What is the OpenShift Container Storage?
**Answer:** A storage solution for OpenShift (now part of Red Hat OpenShift Data Foundation).
**Takeaway:** Storage is a key part of the platform.

### Q125: What is the OpenShift upgrade process?
**Answer:** Cluster upgrades are managed via the Cluster Version Operator.
**Takeaway:** Upgrades are controlled and reversible.

### Q126: What is a MachineConfig?
**Answer:** A resource that defines node configuration.
**Takeaway:** MachineConfigs are how OpenShift configures nodes.

### Q127: What is the Machine Config Operator?
**Answer:** An operator that applies MachineConfigs to nodes.
**Takeaway:** The MCO manages node configuration.

### Q128: What is a Node in OpenShift?
**Answer:** A Kubernetes node with OpenShift-specific labels and roles.
**Takeaway:** Nodes are managed by the Machine API.

### Q129: What is a MachineSet?
**Answer:** A resource that manages a group of machines.
**Takeaway:** MachineSets are how OpenShift scales nodes.

### Q130: What is a Machine?
**Answer:** A resource representing a node.
**Takeaway:** Machines are the underlying compute.

### Q131: What is the Cluster Version Operator?
**Answer:** The operator that manages cluster upgrades.
**Takeaway:** The CVO is how OpenShift upgrades.

### Q132: What is a ClusterOperator?
**Answer:** An operator that manages a cluster component.
**Takeaway:** ClusterOperators report the status of components.

### Q133: What is `oc adm`?
**Answer:** A set of administrative commands.
**Takeaway:** `oc adm` is for cluster administration.

### Q134: What is `oc debug`?
**Answer:** A command to start a debug pod.
**Takeaway:** `oc debug` is useful for troubleshooting.

### Q135: What is `oc rsh`?
**Answer:** A command to open a shell in a pod.
**Takeaway:** `oc rsh` is the OpenShift equivalent of `kubectl exec`.

### Q136: What is `oc logs`?
**Answer:** A command to view pod logs.
**Takeaway:** `oc logs` works like `kubectl logs`.

### Q137: What is `oc describe`?
**Answer:** A command to describe a resource.
**Takeaway:** `oc describe` is essential for troubleshooting.

### Q138: What is `oc get`?
**Answer:** A command to list resources.
**Takeaway:** `oc get` is the basic query command.

### Q139: What is `oc apply`?
**Answer:** A command to apply a configuration.
**Takeaway:** `oc apply` works like `kubectl apply`.

### Q140: What is `oc delete`?
**Answer:** A command to delete a resource.
**Takeaway:** Use with caution.

### Q141: What is `oc new-project`?
**Answer:** A command to create a new project.
**Takeaway:** Projects are namespaces with OpenShift metadata.

### Q142: What is `oc new-app`?
**Answer:** A command to create an application from source or image.
**Takeaway:** `oc new-app` is a quick way to deploy.

### Q143: What is `oc expose`?
**Answer:** A command to expose a service as a Route.
**Takeaway:** `oc expose` creates a Route.

### Q144: What is `oc status`?
**Answer:** A command to show the status of the current project.
**Takeaway:** `oc status` is a quick overview.

### Q145: What is `oc whoami`?
**Answer:** A command to show the current user.
**Takeaway:** Useful for verifying authentication.

### Q146: What is `oc login`?
**Answer:** A command to log in to a cluster.
**Takeaway:** `oc login` is how you authenticate.

### Q147: What is a kubeconfig?
**Answer:** A file that contains cluster connection information.
**Takeaway:** `oc` uses kubeconfig like `kubectl`.

### Q148: What is the OpenShift console URL?
**Answer:** The web console URL for the cluster.
**Takeaway:** The console is useful for visibility.

### Q149: What is the OpenShift API?
**Answer:** The Kubernetes API with OpenShift extensions.
**Takeaway:** The API is the source of truth.

### Q150: What is the most important OpenShift lesson?
**Answer:** OpenShift is Kubernetes with enterprise guardrails. Learn the defaults – SCCs, Routes, BuildConfigs – and you are 80% there.
**Takeaway:** The core is Kubernetes; the differences are in the defaults.

## 4. SRE

### Q151: What is SRE?
**Answer:** Site Reliability Engineering – a discipline that applies software engineering to operations.
**Takeaway:** SRE is about reliability as a measurable engineering problem.

### Q152: What is an SLI?
**Answer:** Service Level Indicator – a measurement of service behavior.
**Takeaway:** SLIs are what you measure.

### Q153: What is an SLO?
**Answer:** Service Level Objective – a target for an SLI.
**Takeaway:** SLOs are what you promise yourself.

### Q154: What is an SLA?
**Answer:** Service Level Agreement – a contract with the customer.
**Takeaway:** SLAs are what you promise the customer.

### Q155: What is an error budget?
**Answer:** The allowed amount of unreliability: 1 - SLO.
**Takeaway:** Error budgets turn reliability into a shared decision.

### Q156: What is a burn rate?
**Answer:** How fast the error budget is being consumed.
**Takeaway:** Burn-rate alerts are more actionable than raw error alerts.

### Q157: What is a good SLI?
**Answer:** User-centric, measurable, actionable.
**Takeaway:** If it does not reflect user experience, it is not a good SLI.

### Q158: What is a latency SLI?
**Answer:** The proportion of requests faster than a threshold.
**Takeaway:** Latency SLIs should reflect user perception.

### Q159: What is an availability SLI?
**Answer:** The proportion of successful requests.
**Takeaway:** Availability is the most common SLI.

### Q160: What is an error rate SLI?
**Answer:** The proportion of requests that return errors.
**Takeaway:** Error rate is a direct measure of reliability.

### Q161: What is a saturation SLI?
**Answer:** A measure of resource saturation (CPU, memory, queue depth).
**Takeaway:** Saturation is a leading indicator.

### Q162: What is a postmortem?
**Answer:** A blameless review of an incident.
**Takeaway:** Postmortems focus on systems, not people.

### Q163: What is a blameless postmortem?
**Answer:** A postmortem that focuses on what allowed the incident to happen, not who caused it.
**Takeaway:** Blameless does not mean accountability-free.

### Q164: What is an incident?
**Answer:** An unplanned disruption to a service.
**Takeaway:** Incidents are inevitable – response is what matters.

### Q165: What is incident severity?
**Answer:** A classification of impact (e.g., SEV1, SEV2).
**Takeaway:** Severity drives response effort.

### Q166: What is incident triage?
**Answer:** The initial assessment of impact and severity.
**Takeaway:** Triage determines who responds and how urgently.

### Q167: What is mitigation?
**Answer:** Stopping the bleeding – restoring service before root cause analysis.
**Takeaway:** Mitigate first, diagnose later.

### Q168: What is a runbook?
**Answer:** A documented procedure for handling a specific incident.
**Takeaway:** Runbooks reduce mean time to recovery.

### Q169: What is MTTR?
**Answer:** Mean Time To Recovery – the average time to restore service.
**Takeaway:** MTTR is a key reliability metric.

### Q170: What is MTBF?
**Answer:** Mean Time Between Failures – the average time between incidents.
**Takeaway:** MTBF measures stability.

### Q171: What is a change freeze?
**Answer:** A period where no changes are allowed.
**Takeaway:** Change freezes reduce risk during critical periods.

### Q172: What is a canary release?
**Answer:** A deployment to a small subset of users before full rollout.
**Takeaway:** Canary releases reduce blast radius.

### Q173: What is a blue-green deployment?
**Answer:** Two environments, switch traffic between them.
**Takeaway:** Blue-green enables fast rollback.

### Q174: What is a rolling deployment?
**Answer:** Gradually replacing old instances with new ones.
**Takeaway:** Rolling deployments are simple but can cause downtime.

### Q175: What is a feature flag?
**Answer:** A toggle that enables or disables a feature without deployment.
**Takeaway:** Feature flags decouple deployment from release.

### Q176: What is chaos engineering?
**Answer:** Deliberately injecting failures to test resilience.
**Takeaway:** Chaos engineering builds confidence in reliability.

### Q177: What is a game day?
**Answer:** A planned exercise to test incident response.
**Takeaway:** Game days practice what runbooks describe.

### Q178: What is observability?
**Answer:** The ability to understand a system's internal state from its outputs.
**Takeaway:** Observability is more than monitoring.

### Q179: What are the three pillars of observability?
**Answer:** Metrics, logs, traces.
**Takeaway:** All three are needed for full visibility.

### Q180: What is a metric?
**Answer:** A numeric measurement over time.
**Takeaway:** Metrics are for trends and alerts.

### Q181: What is a log?
**Answer:** A timestamped record of an event.
**Takeaway:** Logs are for details and debugging.

### Q182: What is a trace?
**Answer:** A record of a request's path through a distributed system.
**Takeaway:** Traces are for understanding latency and dependencies.

### Q183: What is a span?
**Answer:** A single operation within a trace.
**Takeaway:** Spans are the building blocks of traces.

### Q184: What is distributed tracing?
**Answer:** Tracing requests across multiple services.
**Takeaway:** Distributed tracing is essential for microservices.

### Q185: What is OpenTelemetry?
**Answer:** A standard for collecting telemetry (metrics, logs, traces).
**Takeaway:** OpenTelemetry is the vendor-neutral standard.

### Q186: What is Prometheus?
**Answer:** An open-source metrics collection and alerting system.
**Takeaway:** Prometheus is the de facto standard for metrics.

### Q187: What is Grafana?
**Answer:** A visualization and dashboarding tool.
**Takeaway:** Grafana is the standard for dashboards.

### Q188: What is Loki?
**Answer:** A log aggregation system by Grafana Labs.
**Takeaway:** Loki is lightweight and label-based.

### Q189: What is Tempo?
**Answer:** A distributed tracing backend by Grafana Labs.
**Takeaway:** Tempo is the tracing backend for the LGTM stack.

### Q190: What is the LGTM stack?
**Answer:** Loki, Grafana, Tempo, Mimir – the Grafana observability stack.
**Takeaway:** LGTM is a complete observability stack.

### Q191: What is the difference between an SLI and a metric?
**Answer:** An SLI is a metric that reflects user experience. Not every metric is an SLI.
**Takeaway:** Choose SLIs that measure what users actually experience.

### Q192: What is the difference between monitoring and observability?
**Answer:** Monitoring tells you *that* something is wrong. Observability tells you *where* and *why*.
**Takeaway:** Monitoring is a subset of observability.

### Q193: What is a golden signal?
**Answer:** Latency, traffic, errors, saturation.
**Takeaway:** The four golden signals are a good starting point for monitoring.

### Q194: What is a RED metric?
**Answer:** Rate, Errors, Duration – for request-based services.
**Takeaway:** RED metrics are useful for microservices.

### Q195: What is a USE metric?
**Answer:** Utilization, Saturation, Errors – for resources.
**Takeaway:** USE metrics are useful for infrastructure.

### Q196: What is a dashboard?
**Answer:** A visual representation of metrics.
**Takeaway:** Dashboards should answer questions, not just display data.

### Q197: What is an alert?
**Answer:** A notification triggered by a condition.
**Takeaway:** Alerts should be actionable – if no action is needed, it is not an alert.

### Q198: What is alert fatigue?
**Answer:** When too many alerts cause responders to ignore them.
**Takeaway:** Reduce noise – every alert should require action.

### Q199: What is a runbook automation?
**Answer:** Automating the steps in a runbook.
**Takeaway:** Automation reduces MTTR and human error.

### Q200: What is the most important SRE lesson?
**Answer:** Reliability is measurable. SLOs and error budgets turn it into a shared decision.
**Takeaway:** Measure reliability, then decide with data.

---

## 5. Argo CD & GitOps

### Q201: What is GitOps?
**Answer:** A paradigm where Git is the single source of truth for the desired state of infrastructure and applications.
**Takeaway:** GitOps is about reconciliation, not just version control.

### Q202: What is Argo CD?
**Answer:** A declarative GitOps continuous delivery tool for Kubernetes.
**Takeaway:** Argo CD reconciles cluster state with Git state.

### Q203: What is an Argo CD Application?
**Answer:** A resource that defines the source (Git) and destination (cluster/namespace) for a deployment.
**Takeaway:** An Application is the unit of deployment in Argo CD.

### Q204: What is the App-of-Apps pattern?
**Answer:** A root Application that points to a directory of Application manifests.
**Takeaway:** App-of-Apps is the standard pattern for scaling Argo CD.

### Q205: What is a sync?
**Answer:** The process of applying the desired state from Git to the cluster.
**Takeaway:** Sync is the reconciliation step.

### Q206: What is auto-sync?
**Answer:** Argo CD automatically syncs when Git changes.
**Takeaway:** Auto-sync reduces manual effort but requires trust in the pipeline.

### Q207: What is self-heal?
**Answer:** Argo CD reverts manual changes to the cluster to match Git.
**Takeaway:** Self-heal enforces Git as the source of truth.

### Q208: What is drift?
**Answer:** When the cluster state differs from the Git state.
**Takeaway:** Drift is detected by Argo CD and shown as OutOfSync.

### Q209: What is pruning?
**Answer:** Removing resources from the cluster that are no longer in Git.
**Takeaway:** Pruning keeps the cluster clean but must be used carefully.

### Q210: What is a sync wave?
**Answer:** An annotation that controls the order of resource deployment.
**Takeaway:** Sync waves give you ordering without a separate orchestrator.

### Q211: What is a health check in Argo CD?
**Answer:** A check that determines whether a resource is healthy.
**Takeaway:** Health checks tell Argo CD when a sync is complete.

### Q212: What is a custom health check?
**Answer:** A Lua script that defines health for a custom resource.
**Takeaway:** Custom health checks are needed for CRDs.

### Q213: What is Argo CD RBAC?
**Answer:** Argo CD's own role-based access control system, separate from Kubernetes RBAC.
**Takeaway:** Configure both Argo CD RBAC and Kubernetes RBAC.

### Q214: What is a project in Argo CD?
**Answer:** A logical grouping of Applications with shared permissions and policies.
**Takeaway:** Projects are how you isolate teams and environments.

### Q215: What is a sync policy?
**Answer:** The configuration that defines how and when Argo CD syncs.
**Takeaway:** Sync policies control automation and safety.

### Q216: What is a rollback in Argo CD?
**Answer:** Reverting to a previous Git commit and syncing.
**Takeaway:** Rollback is a Git revert – not a special Argo CD feature.

### Q217: What is a multi-cluster setup in Argo CD?
**Answer:** Argo CD managing Applications across multiple clusters.
**Takeaway:** Multi-cluster requires cluster registration and RBAC planning.

### Q218: How do you register a cluster in Argo CD?
**Answer:** Use `argocd cluster add <context>`.
**Takeaway:** Cluster registration is how Argo CD knows about remote clusters.

### Q219: What is a kustomize overlay in Argo CD?
**Answer:** A way to customize manifests per environment.
**Takeaway:** Kustomize overlays are a common pattern for environment-specific config.

### Q220: What is a Helm release in Argo CD?
**Answer:** Argo CD can manage Helm releases as Applications.
**Takeaway:** Argo CD supports Helm natively.

### Q221: What is a sync hook?
**Answer:** A resource that runs at a specific point during sync (PreSync, Sync, PostSync).
**Takeaway:** Hooks are useful for migrations and jobs.

### Q222: What is a resource hook?
**Answer:** A resource that is executed as part of a sync hook.
**Takeaway:** Hooks are how you run jobs during deployment.

### Q223: What is an ApplicationSet?
**Answer:** A controller that generates Applications from a template.
**Takeaway:** ApplicationSets scale Argo CD across many clusters or environments.

### Q224: What is a generator in ApplicationSet?
**Answer:** A source of parameters for generating Applications (e.g., Git, list, cluster).
**Takeaway:** Generators are how ApplicationSets discover targets.

### Q225: What is a cluster generator?
**Answer:** An ApplicationSet generator that creates Applications for each registered cluster.
**Takeaway:** Cluster generators are useful for multi-cluster deployments.

### Q226: What is a Git generator?
**Answer:** An ApplicationSet generator that reads parameters from Git.
**Takeaway:** Git generators are useful for dynamic configuration.

### Q227: What is a list generator?
**Answer:** An ApplicationSet generator that uses a static list of parameters.
**Takeaway:** List generators are simple but not dynamic.

### Q228: What is a matrix generator?
**Answer:** A generator that combines multiple generators.
**Takeaway:** Matrix generators are useful for complex combinations.

### Q229: What is a merge generator?
**Answer:** A generator that merges results from multiple generators.
**Takeaway:** Merge generators are useful for combining sources.

### Q230: What is a pull request generator?
**Answer:** A generator that creates Applications from pull requests.
**Takeaway:** PR generators are useful for preview environments.

### Q231: What is the difference between Argo CD and Flux?
**Answer:** Both are GitOps tools. Argo CD has a UI and a more opinionated Application model; Flux is more modular and CLI-centric.
**Takeaway:** The choice depends on your workflow and team preferences.

### Q232: What is the difference between Argo CD and Jenkins?
**Answer:** Jenkins is a CI tool; Argo CD is a CD tool. They complement each other.
**Takeaway:** CI builds, CD deploys – different responsibilities.

### Q233: What is the difference between Argo CD and Helm?
**Answer:** Helm packages and templates; Argo CD deploys and reconciles.
**Takeaway:** Helm and Argo CD work together – Helm for packaging, Argo CD for delivery.

### Q234: What is the difference between Argo CD and Kustomize?
**Answer:** Kustomize customizes manifests; Argo CD deploys them.
**Takeaway:** Kustomize and Argo CD work together.

### Q235: What is a sync window?
**Answer:** A time window during which syncs are allowed or blocked.
**Takeaway:** Sync windows are useful for change control.

### Q236: What is a denied sync window?
**Answer:** A window during which syncs are blocked.
**Takeaway:** Denied windows are useful for change freezes.

### Q237: What is an allow sync window?
**Answer:** A window during which syncs are allowed.
**Takeaway:** Allow windows are useful for controlled deployments.

### Q238: What is a notification in Argo CD?
**Answer:** A message sent on sync events (e.g., to Slack).
**Takeaway:** Notifications keep teams informed.

### Q239: What is Argo CD's reconciliation loop?
**Answer:** The continuous process of comparing Git state with cluster state and syncing if needed.
**Takeaway:** The reconciliation loop is the heart of GitOps.

### Q240: What is the difference between desired state and actual state?
**Answer:** Desired state is what is in Git; actual state is what is in the cluster.
**Takeaway:** Argo CD reconciles actual state to desired state.

### Q241: What is a manifest in Argo CD?
**Answer:** A Kubernetes resource definition stored in Git.
**Takeaway:** Manifests are the desired state.

### Q242: What is a repository in Argo CD?
**Answer:** A Git repository registered in Argo CD.
**Takeaway:** Repositories are where manifests live.

### Q243: What is a credential in Argo CD?
**Answer:** Authentication information for accessing a Git repository or cluster.
**Takeaway:** Credentials must be managed securely.

### Q244: What is a project role in Argo CD?
**Answer:** A role that defines permissions within a project.
**Takeaway:** Project roles are how you isolate access.

### Q245: What is the Argo CD CLI?
**Answer:** The `argocd` command-line tool.
**Takeaway:** The CLI is useful for automation and troubleshooting.

### Q246: What is the Argo CD UI?
**Answer:** The web interface for managing Applications.
**Takeaway:** The UI is useful for visibility and manual sync.

### Q247: What is a sync status?
**Answer:** The status of an Application's sync (Synced, OutOfSync, Unknown).
**Takeaway:** Sync status tells you if the cluster matches Git.

### Q248: What is a health status?
**Answer:** The health of an Application's resources (Healthy, Progressing, Degraded).
**Takeaway:** Health status tells you if the application is working.

### Q249: What is the difference between sync status and health status?
**Answer:** Sync status is about matching Git; health status is about the application working.
**Takeaway:** An Application can be Synced but Degraded.

### Q250: What is the most important GitOps lesson?
**Answer:** Git is the source of truth. Reconcile, do not deploy manually.
**Takeaway:** GitOps is a discipline, not just a tool.
{% endraw %}
