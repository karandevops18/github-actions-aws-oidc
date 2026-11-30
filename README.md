# GitHub Actions to AWS Authentication Using OIDC

Securely authenticate GitHub Actions workflows with AWS using OpenID Connect (OIDC) federation — without storing long-lived AWS access keys in GitHub Secrets.

> **Project status:** Hands-on implementation in progress  
> **Cloud provider:** Amazon Web Services (AWS)  
> **CI platform:** GitHub Actions  
> **Authentication:** OpenID Connect (OIDC) and AWS STS

---

## Overview

This project demonstrates how to configure GitHub Actions to access AWS resources using OIDC federation and an AWS IAM role.

Instead of creating long-lived IAM user access keys and storing them as GitHub repository secrets, GitHub Actions requests an OIDC token. AWS validates the token against the configured identity provider and IAM role trust policy, then issues temporary AWS credentials through AWS Security Token Service (STS).

The implementation will include repository and branch restrictions, least-privilege IAM permissions, workflow validation, and CloudTrail audit evidence.

## Why OIDC?

Traditional CI/CD integrations often rely on long-lived AWS access keys stored as repository secrets. Those credentials require lifecycle management and can create risk if exposed or misconfigured.

With OIDC federation:

- No long-lived AWS access key or secret key is required in GitHub Secrets.
- GitHub Actions obtains an OIDC identity token for the workflow.
- AWS IAM evaluates the role trust policy before allowing role assumption.
- AWS STS provides temporary credentials for the workflow session.
- Access can be restricted to a specific GitHub repository, branch, or environment.
- Role-assumption activity can be reviewed through AWS CloudTrail.

## Architecture

```mermaid
flowchart TD
    A[GitHub repository event] --> B[GitHub Actions workflow]
    B --> C[Request GitHub OIDC token]
    C --> D[AWS IAM OIDC Identity Provider]
    D --> E{IAM role trust policy validation}
    E -->|Allowed claims| F[AWS STS AssumeRoleWithWebIdentity]
    E -->|Claims not allowed| G[Access denied]
    F --> H[Temporary AWS credentials]
    H --> I[Authorized AWS API operations]
    I --> J[CloudTrail audit events]
```

## Authentication Flow

1. A permitted event starts the GitHub Actions workflow.
2. The workflow requests an OIDC token using its configured GitHub Actions permissions.
3. GitHub presents the token to AWS STS.
4. AWS validates the token issuer, audience, and claims against the IAM OIDC provider and role trust policy.
5. If the trust policy conditions match, AWS STS returns temporary role credentials.
6. The workflow uses those credentials to call only the AWS APIs allowed by the IAM role's permissions policy.
7. AWS records relevant activity in CloudTrail.

## Project Scope

The project will be implemented and documented in the following stages:

| Stage | Implementation | Evidence |
|---|---|---|
| 1 | Configure the GitHub OIDC identity provider in AWS IAM | IAM provider configuration screenshot |
| 2 | Create a dedicated IAM role and restricted trust policy | Role details and trust policy |
| 3 | Attach a least-privilege permissions policy | IAM permissions policy |
| 4 | Configure GitHub Actions OIDC permissions and AWS credential exchange | Workflow file and successful run |
| 5 | Verify the AWS identity using `aws sts get-caller-identity` | Workflow execution output |
| 6 | Test trust-policy restrictions and denied access | Negative-test results |
| 7 | Review role assumption activity in CloudTrail | CloudTrail event evidence |
| 8 | Document cleanup and final validation | Validation and cleanup records |

## Repository Structure

```text
github-actions-aws-oidc/
├── .github/
│   └── workflows/
│       └── aws-oidc-test.yml
├── iam/
│   ├── trust-policy.json
│   └── permissions-policy.json
├── docs/
│   ├── 01-aws-oidc-provider-setup.md
│   ├── 02-iam-role-and-trust-policy.md
│   ├── 03-github-actions-integration.md
│   ├── 04-security-validation.md
│   └── images/
│       ├── 01-aws-oidc-provider/
│       ├── 02-iam-role/
│       ├── 03-github-actions/
│       └── 04-cloudtrail-validation/
├── .gitignore
└── README.md
```

Personal learning notes and interview preparation files are maintained locally and excluded from the public repository using `.gitignore`.

## Security Design

The implementation follows these security principles:

- **No static AWS credentials:** Do not create or store long-lived AWS access keys for this workflow.
- **Restricted trust policy:** Allow role assumption only from the intended GitHub repository and approved branch or environment.
- **Audience validation:** Configure and validate the expected OIDC audience for AWS.
- **Least privilege:** Grant the IAM role only the AWS permissions required for the practical.
- **Short-lived credentials:** Use temporary credentials issued by AWS STS.
- **Auditability:** Review role assumption and AWS API activity in CloudTrail.
- **Safe evidence:** Never commit tokens, secret values, private keys, or unmasked sensitive account information.

> The exact GitHub OIDC `sub` claim format and trust-policy conditions will be verified against the repository's actual token claims and current GitHub/AWS guidance before implementation. Do not copy an unverified trust-policy example into production.

## Prerequisites

- A GitHub account and a repository where GitHub Actions is enabled.
- An AWS account with permission to configure IAM identity providers, IAM roles and policies.
- Permission to inspect relevant CloudTrail events.
- Git installed on the development machine.
- AWS CLI for local inspection where required.
- Basic familiarity with IAM policies, GitHub Actions, JSON, and AWS STS.

## Validation Checklist

The project will be considered complete after the following checks have been performed and documented:

- [ ] AWS IAM OIDC identity provider is configured with the expected issuer and audience.
- [ ] Dedicated IAM role has a restricted trust policy.
- [ ] Role permissions follow least-privilege principles.
- [ ] GitHub Actions workflow requests an OIDC token with only the required permissions.
- [ ] Workflow successfully obtains temporary AWS credentials.
- [ ] `aws sts get-caller-identity` returns the expected assumed-role identity.
- [ ] Unauthorized repository, branch, or environment claims are denied as applicable to the configured trust policy.
- [ ] CloudTrail evidence for web-identity role assumption is reviewed.
- [ ] No long-lived AWS access keys are stored in GitHub repository secrets.
- [ ] Cleanup steps and final validation are documented.

## Screenshot Evidence

Screenshots will be added as each stage is completed. Sensitive values must be masked before committing screenshots.

| Evidence | Screenshot |
|---|---|
| AWS IAM OIDC identity provider | To be added |
| IAM role and trust relationship | To be added |
| Least-privilege permissions policy | To be added |
| GitHub Actions workflow configuration | To be added |
| Successful workflow and AWS identity verification | To be added |
| CloudTrail role-assumption event | To be added |
| Negative trust-policy validation | To be added |

## Cleanup

The cleanup guide will identify the AWS resources created specifically for this project and provide the safe deletion order.

Do not delete an IAM OIDC provider or role if other workflows or projects depend on it. Confirm resource usage before removal.

See [`docs/04-security-validation.md`](docs/04-security-validation.md) and the project cleanup documentation as those sections are completed.

## References

- [GitHub Docs — Configuring OpenID Connect in Amazon Web Services](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws)
- [AWS IAM — OpenID Connect identity providers](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_create_oidc.html)
- [AWS STS — AssumeRoleWithWebIdentity](https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRoleWithWebIdentity.html)
- [aws-actions/configure-aws-credentials](https://github.com/aws-actions/configure-aws-credentials)

---

<p align="center">
  <strong>Secure authentication. Temporary credentials. Least privilege.</strong>
</p>
