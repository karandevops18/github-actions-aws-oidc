# GitHub Actions to AWS Authentication Using OIDC

Securely authenticate GitHub Actions workflows with Amazon Web Services (AWS) using OpenID Connect (OIDC) federation — without storing long-lived AWS access keys in GitHub Secrets.

![Project](https://img.shields.io/badge/Project-Completed-success)
![AWS](https://img.shields.io/badge/Cloud-AWS-orange)
![GitHub Actions](https://img.shields.io/badge/CI-GitHub%20Actions-blue)
![Authentication](https://img.shields.io/badge/Auth-OIDC-purple)
![Security](https://img.shields.io/badge/Security-Validated-success)

| Property | Details |
|---|---|
| Project status | Core implementation completed |
| Cloud provider | Amazon Web Services (AWS) |
| AWS Region | us-east-2 |
| CI/CD platform | GitHub Actions |
| Authentication | OpenID Connect (OIDC) |
| Credential service | AWS Security Token Service (STS) |
| IAM role | GitHubActions-OIDC-Role |
| Authorized repository | karandevops18/github-actions-aws-oidc |
| Authorized branch | main |

---

## Overview

This project demonstrates how to securely authenticate GitHub Actions workflows with AWS using OIDC federation and an AWS IAM role.

Instead of creating long-lived IAM user access keys and storing them as GitHub repository secrets, GitHub Actions requests an OIDC identity token. AWS validates the token against its configured identity provider and the IAM role's trust policy.

When the token satisfies the trust policy conditions, AWS STS issues temporary credentials that the GitHub Actions workflow can use to authenticate with AWS.

The implementation demonstrates:

- AWS IAM OIDC Identity Provider configuration.
- Dedicated IAM role creation.
- Repository- and branch-restricted trust policy.
- GitHub Actions OIDC integration.
- Temporary AWS credential exchange through STS.
- AWS identity verification.
- Unauthorized branch access denial.
- CloudTrail audit event validation.

**Project scope:** This is an authentication-focused proof of concept. The IAM role currently has no attached managed or inline permissions policies. No AWS infrastructure deployment permissions are granted.

## Why OIDC?

Traditional CI/CD integrations often rely on long-lived AWS access keys stored as repository secrets.

These credentials require lifecycle management and can create security risks if exposed or misconfigured.

OIDC federation provides a more secure alternative:

- No long-lived AWS access key or secret key is required in GitHub Secrets.
- GitHub Actions obtains an OIDC identity token for the workflow.
- AWS IAM evaluates the role trust policy before allowing role assumption.
- AWS STS provides temporary credentials.
- Access can be restricted to a specific repository and branch.
- Role-assumption activity can be reviewed through CloudTrail.

## Architecture

```mermaid
flowchart TD
    A[GitHub Repository: main branch] --> B[GitHub Actions Workflow]
    B --> C[Request GitHub OIDC Token]
    C --> D[AWS IAM OIDC Identity Provider]
    D --> E{IAM Role Trust Policy Validation}

    E -->|Authorized repository and main branch| F[AWS STS AssumeRoleWithWebIdentity]
    E -->|Unauthorized branch or repository| G[Access Denied]

    F --> H[Temporary AWS STS Credentials]
    H --> I[aws sts get-caller-identity]
    I --> J[Successful Identity Verification]

    F --> K[CloudTrail Audit Event]
```

## Authentication Flow

1. A manual workflow dispatch starts the GitHub Actions workflow.
2. GitHub Actions requests an OIDC identity token.
3. The workflow presents the token through the AWS credentials action.
4. AWS STS validates the token using the configured OIDC identity provider and IAM role trust policy.
5. AWS checks the token's issuer, audience and subject claims.
6. If the claims match the trust policy, AWS issues temporary credentials.
7. The workflow executes `aws sts get-caller-identity`.
8. AWS records the role-assumption activity in CloudTrail.

## AWS Configuration

### OIDC Identity Provider

| Setting | Configuration |
|---|---|
| Provider type | OpenID Connect |
| Provider URL | https://token.actions.githubusercontent.com |
| Audience | sts.amazonaws.com |

### IAM Role

| Setting | Value |
|---|---|
| Role name | GitHubActions-OIDC-Role |
| Trusted entity | Web identity |
| OIDC provider | token.actions.githubusercontent.com |
| Maximum session duration | 3600 seconds |
| Permissions policies | None attached |

### Immutable Subject Claim

The GitHub repository uses immutable subject claims.

The configured subject condition is:

```text
repo:karandevops18@193510434/github-actions-aws-oidc@1478469876:ref:refs/heads/main
```

The trust policy uses `StringEquals` to restrict role assumption to the exact repository identity and `main` branch.

This prevents other branches from assuming the role through this trust relationship.

## IAM Trust Policy

The role trust policy authorizes GitHub Actions to assume the role using web identity federation.

The important conditions are:

```json
{
  "StringEquals": {
    "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
    "token.actions.githubusercontent.com:sub": "repo:karandevops18@193510434/github-actions-aws-oidc@1478469876:ref:refs/heads/main"
  }
}
```

The full trust policy is maintained in the IAM role configuration and documented in:

`docs/02-iam-role-and-trust-policy.md`

## GitHub Actions Workflow

Workflow file:

`.github/workflows/aws-oidc-test.yml`

The workflow uses:

- `workflow_dispatch` for manual execution.
- `id-token: write` to request a GitHub OIDC token.
- `aws-actions/configure-aws-credentials` to exchange the token for temporary AWS credentials.
- `aws sts get-caller-identity` to verify the authenticated identity.

Example configuration:

```yaml
permissions:
  id-token: write

steps:
  - name: Configure AWS Credentials
    uses: aws-actions/configure-aws-credentials@v6.3.1
    with:
      role-to-assume: arn:aws:iam::<AWS_ACCOUNT_ID>:role/GitHubActions-OIDC-Role
      aws-region: us-east-2
      role-session-name: GitHubActions-${{ github.run_id }}
      mask-aws-account-id: true

  - name: Verify AWS Identity
    run: aws sts get-caller-identity
```

The actual workflow file contains the complete working configuration.

## Security Validation Results

The implementation was tested using both authorized and unauthorized GitHub branches.

| Test scenario | Expected result | Actual result |
|---|---|---|
| OIDC provider configuration | Successful | Passed |
| IAM role creation | Successful | Passed |
| Immutable subject trust policy | Correctly configured | Passed |
| GitHub Actions from `main` | AWS role assumption allowed | Passed |
| AWS STS identity verification | Assumed role identity returned | Passed |
| GitHub Actions from `test-unauthorized` | AWS role assumption denied | Passed |
| CloudTrail role-assumption event | Event recorded | Verified |
| Attached IAM permissions | No additional permissions | Verified |

### Positive Test — Authorized Branch

The workflow was executed from the `main` branch.

Results:

- AWS credentials configuration succeeded.
- AWS STS issued temporary credentials.
- `aws sts get-caller-identity` returned the assumed-role identity.
- The expected IAM role was successfully assumed.

### Negative Test — Unauthorized Branch

A temporary branch named `test-unauthorized` was created and pushed to GitHub.

The same workflow was executed from this branch.

AWS rejected the role-assumption request because the token's subject claim did not match the `main` branch condition in the IAM trust policy.

Observed error:

```text
Not authorized to perform sts:AssumeRoleWithWebIdentity
```

This confirms that the configured branch restriction is enforced by AWS IAM.

### CloudTrail Validation

The CloudTrail Event History was inspected for:

```text
Event name: AssumeRoleWithWebIdentity
Event source: sts.amazonaws.com
```

The event confirmed the GitHub OIDC role-assumption activity.

## Screenshot Evidence

The following screenshots document the actual implementation and validation results.

### 1. AWS OIDC Identity Provider

![AWS OIDC Provider Created](docs/images/01-aws-oidc-provider/01-oidc-provider-created.png)

### 2. IAM Role and Trust Policy

![IAM Role Trust Policy](docs/images/02-iam-role/01-iam-role-trust-policy.png)

### 3. Authorized GitHub Actions Workflow

![Authorized Main Branch Access](docs/images/03-github-actions/03-authorized-main-branch-access-allowed.png)

### 4. CloudTrail Successful Role Assumption

![Successful AssumeRoleWithWebIdentity](docs/images/04-cloudtrail-validation/01-successful-assume-role-with-web-identity.png)

### 5. Unauthorized Branch Access Denied

![Unauthorized Branch Access Denied](docs/images/04-cloudtrail-validation/02-unauthorized-branch-access-denied.png)

## Repository Structure

```text
github-actions-aws-oidc/
│
├── .github/
│   └── workflows/
│       └── aws-oidc-test.yml
│
├── iam/
│   ├── trust-policy.json
│   └── permissions-policy.json
│
├── docs/
│   ├── 01-aws-oidc-provider-setup.md
│   ├── 02-iam-role-and-trust-policy.md
│   ├── 03-github-actions-integration.md
│   ├── 04-security-validation.md
│   │
│   └── images/
│       ├── 01-aws-oidc-provider/
│       ├── 02-iam-role/
│       ├── 03-github-actions/
│       └── 04-cloudtrail-validation/
│
├── .gitignore
└── README.md
```

Personal learning notes, commands, troubleshooting scenarios, cheat sheets and interview preparation files are maintained locally and excluded from the public repository through `.gitignore`.

## Security Considerations

The project follows these security practices:

- No long-lived AWS access keys are stored in GitHub Secrets.
- A dedicated IAM role is used for GitHub Actions.
- The trust policy restricts access to one repository and one branch.
- Immutable GitHub subject claims are used.
- The expected OIDC audience is explicitly validated.
- AWS STS temporary credentials are used.
- The workflow requests only the OIDC token permission required for this test.
- Unauthorized branch access is explicitly tested.
- CloudTrail is used to audit role assumption.
- Sensitive credentials and tokens must never be committed to the repository.

**Permission boundary of this implementation:** The role currently has no AWS service permissions attached. Successful authentication does not imply permission to create, modify or delete AWS resources.

## Cleanup

The project creates account-level IAM resources:

1. GitHubActions-OIDC-Role
2. GitHub OIDC Identity Provider: token.actions.githubusercontent.com

Before deleting these resources:

- Confirm that no other workflows or projects depend on the role.
- Remove the IAM role first.
- Remove the OIDC provider only after confirming that no other IAM roles use it.
- Remove the temporary GitHub test branch when no longer required.

Refer to `docs/cleanup.md` for the detailed cleanup procedure.

## Project Outcome

This project demonstrates a working implementation of GitHub Actions to AWS authentication using OIDC federation.

The implementation successfully validates:

- Identity provider configuration.
- IAM role trust relationships.
- Immutable repository and branch identity.
- Short-lived AWS credentials.
- Positive and negative authentication tests.
- CloudTrail audit evidence.

The result is a practical foundation for integrating secure OIDC authentication into future AWS, Terraform, EKS and DevSecOps automation projects.

## References

- [GitHub Docs — Configuring OpenID Connect in Amazon Web Services](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws)
- [AWS IAM — OpenID Connect Identity Providers](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_create_oidc.html)
- [AWS STS — AssumeRoleWithWebIdentity](https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRoleWithWebIdentity.html)
- [AWS Credentials GitHub Action](https://github.com/aws-actions/configure-aws-credentials)

---

<p align="center">
  <strong>Secure Authentication. Temporary Credentials. Restricted Trust.</strong>
</p>
