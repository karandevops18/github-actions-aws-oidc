# Practical 03 – GitHub Actions Integration with AWS OIDC

## 1. Objective

The objective of this practical is to configure GitHub Actions to authenticate with AWS using OpenID Connect (OIDC).

The workflow requests an OIDC token from GitHub Actions, exchanges it through AWS Security Token Service (STS), and assumes the IAM role `GitHubActions-OIDC-Role`.

This implementation does not use long-lived AWS access keys or AWS secret access keys stored in GitHub repository secrets.

## 2. Environment Details

| Parameter | Value |
|---|---|
| GitHub Repository | `karandevops18/github-actions-aws-oidc` |
| GitHub Branch | `main` |
| Workflow File | `.github/workflows/aws-oidc-test.yml` |
| Workflow Trigger | `workflow_dispatch` |
| AWS Account ID | `637131561898` |
| AWS Region | `us-east-2` |
| IAM Role | `GitHubActions-OIDC-Role` |
| Authentication Method | OpenID Connect |
| AWS Credentials Action | `aws-actions/configure-aws-credentials@v6.3.1` |

## 3. Authentication Flow

The authentication process follows these steps:

1. A user manually triggers the GitHub Actions workflow.
2. GitHub Actions starts an Ubuntu runner.
3. The workflow requests an OIDC token using the GitHub Actions token service.
4. AWS STS receives the token through the credentials configuration action.
5. AWS validates the token's issuer, audience, and subject claims.
6. AWS evaluates the IAM role's trust policy.
7. If the conditions match, AWS STS issues temporary credentials.
8. The workflow executes `aws sts get-caller-identity` to verify the authenticated identity.

### Authentication Architecture

```text
GitHub Repository
       |
       v
GitHub Actions Workflow
       |
       | Request OIDC Token
       v
GitHub OIDC Provider
       |
       | OIDC JWT
       v
AWS STS
       |
       | AssumeRoleWithWebIdentity
       v
IAM Role
GitHubActions-OIDC-Role
       |
       | Temporary Credentials
       v
AWS CLI
       |
       v
GetCallerIdentity
```

## 4. GitHub Actions Workflow Configuration

The workflow is stored at:

`.github/workflows/aws-oidc-test.yml`

### Complete Workflow YAML

```yaml
name: AWS OIDC Authentication Test

on:
  workflow_dispatch:

permissions:
  id-token: write

jobs:
  aws-oidc-authentication:
    name: Authenticate to AWS using OIDC
    runs-on: ubuntu-latest

    steps:
      - name: Configure AWS Credentials
        uses: aws-actions/configure-aws-credentials@v6.3.1
        with:
          role-to-assume: arn:aws:iam::637131561898:role/GitHubActions-OIDC-Role
          aws-region: us-east-2
          role-session-name: GitHubActions-${{ github.run_id }}
          mask-aws-account-id: true
          allowed-account-ids: "637131561898"

      - name: Verify AWS Identity
        run: |
          echo "Verifying AWS identity..."
          aws sts get-caller-identity
```

## 5. Workflow Configuration Explained

### Workflow Trigger

```yaml
on:
  workflow_dispatch:
```

The `workflow_dispatch` event allows the workflow to be started manually from the GitHub Actions interface.

### Permissions

```yaml
permissions:
  id-token: write
```

The `id-token: write` permission allows the workflow to request an OIDC token from GitHub.

It does not grant permission to modify repository contents or directly access AWS services.

No `contents: read` permission is required because this workflow does not check out the repository.

### Configure AWS Credentials

```yaml
uses: aws-actions/configure-aws-credentials@v6.3.1
```

This GitHub Action configures AWS credentials by assuming the specified IAM role through OIDC.

Important parameters:

- `role-to-assume`: ARN of the IAM role to assume.
- `aws-region`: AWS region configured for the CLI.
- `role-session-name`: Identifies the temporary role session using the GitHub workflow run ID.
- `mask-aws-account-id`: Masks the AWS account ID in workflow logs.
- `allowed-account-ids`: Ensures that the action accepts credentials only for the expected AWS account.

### Verify AWS Identity

```bash
aws sts get-caller-identity
```

This command returns information about the identity associated with the current AWS credentials.

It helps confirm that the workflow is operating under the assumed IAM role rather than relying on long-lived AWS access keys.

## 6. Executing the Workflow

Steps followed:

1. Open the GitHub repository.
2. Navigate to the **Actions** tab.
3. Select **AWS OIDC Authentication Test**.
4. Select **Run workflow**.
5. Choose the `main` branch.
6. Start the workflow.
7. Open the workflow execution and inspect the job logs.
8. Verify that the AWS credentials configuration step succeeds.
9. Verify the output of `aws sts get-caller-identity`.

## 7. Workflow Validation

The workflow was successfully executed from the authorized `main` branch.

The following operations were completed:

- GitHub Actions requested an OIDC token.
- AWS STS accepted the token.
- The IAM role trust policy allowed the role assumption.
- Temporary AWS credentials were configured.
- The AWS identity verification command executed successfully.

The workflow logs confirmed successful AWS authentication.

## 8. Screenshot Evidence

The following screenshot captures the successful GitHub Actions workflow execution from the authorized `main` branch.

![Authorized Main Branch Workflow](images/03-github-actions/03-authorized-main-branch-access-allowed.png)

## 9. Security Considerations

- Do not store long-lived AWS access keys in GitHub repository secrets when OIDC federation is suitable.
- Grant only the required GitHub Actions token permissions.
- Restrict AWS role assumption through IAM trust policy conditions.
- Use a specific repository and branch in the subject condition.
- Use temporary credentials through AWS STS.
- Restrict the target AWS account using `allowed-account-ids`.
- Keep the AWS role's service permissions limited to the workload's actual requirements.
- Pin third-party GitHub Actions to reviewed versions and consider full commit-SHA pinning for stronger supply-chain protection.

## 10. Result

The GitHub Actions workflow successfully authenticated to AWS using OIDC.

AWS STS issued temporary credentials after validating the GitHub OIDC token against the IAM role's trust policy.

The workflow successfully executed `aws sts get-caller-identity`, confirming the assumed AWS identity.

No long-lived AWS access keys or secret access keys were required.

## 11. References

- [GitHub Actions OIDC Documentation](https://docs.github.com/en/actions/concepts/security/openid-connect)
- [AWS Configure Credentials GitHub Action](https://github.com/aws-actions/configure-aws-credentials)
- [AWS STS GetCallerIdentity](https://docs.aws.amazon.com/STS/latest/APIReference/API_GetCallerIdentity.html)
- [AWS STS AssumeRoleWithWebIdentity](https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRoleWithWebIdentity.html)