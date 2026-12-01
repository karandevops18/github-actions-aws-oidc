# Practical 04 – AWS OIDC Security Validation

## 1. Objective

The objective of this practical is to validate the security controls implemented in the GitHub Actions to AWS OIDC authentication workflow.

The validation focuses on verifying that:

- The authorized GitHub `main` branch can assume the AWS IAM role.
- An unauthorized branch cannot assume the same role.
- AWS CloudTrail records the role assumption event.
- The IAM role does not have unnecessary AWS service permissions attached.

Both positive and negative authentication tests were performed to verify the trust policy restrictions.

## 2. Environment Details

| Parameter | Value |
|---|---|
| GitHub Repository | `karandevops18/github-actions-aws-oidc` |
| AWS Account ID | `637131561898` |
| AWS Region | `us-east-2` |
| IAM Role | `GitHubActions-OIDC-Role` |
| Authorized Branch | `main` |
| Unauthorized Test Branch | `test-unauthorized` |
| OIDC Provider | `token.actions.githubusercontent.com` |
| AWS STS Operation | `AssumeRoleWithWebIdentity` |
| Audit Service | AWS CloudTrail |

## 3. Authorized Branch Validation – Positive Test

### Objective

Verify that GitHub Actions running from the authorized `main` branch can successfully assume the configured AWS IAM role.

### Test Procedure

1. Open the GitHub repository.
2. Navigate to the Actions tab.
3. Select the AWS OIDC Authentication Test workflow.
4. Select the `main` branch.
5. Manually trigger the workflow.
6. Inspect the workflow execution logs.
7. Verify the AWS credentials configuration step.
8. Verify the `aws sts get-caller-identity` command.

### Expected Result

The GitHub Actions workflow should successfully authenticate to AWS because the OIDC token subject matches the IAM role trust policy.

### Observed Result

The workflow completed successfully.

The following operations were confirmed:

- GitHub Actions obtained an OIDC token.
- AWS STS accepted the token.
- The IAM role trust policy conditions matched.
- Temporary AWS credentials were issued.
- The AWS identity verification command executed successfully.

**Status: PASSED**

## 4. Unauthorized Branch Validation – Negative Test

### Objective

Verify that a GitHub Actions workflow running from a branch other than `main` cannot assume the configured IAM role.

### Test Procedure

A separate branch named `test-unauthorized` was created and pushed to GitHub.

Commands used:

```bash
git switch -c test-unauthorized
git push -u origin test-unauthorized
```

The AWS OIDC Authentication Test workflow was then manually triggered from the `test-unauthorized` branch.

### Expected Result

AWS STS should deny the role assumption because the branch-specific OIDC subject does not match the subject condition in the IAM trust policy.

### Observed Result

The workflow failed at the AWS role assumption stage.

The observed error was:

```text
Not authorized to perform sts:AssumeRoleWithWebIdentity
```

This confirmed that the IAM trust policy rejected the unauthorized branch.

### Why Was Access Denied?

The IAM trust policy uses an exact subject condition:

```text
repo:karandevops18@193510434/github-actions-aws-oidc@1478469876:ref:refs/heads/main
```

The `test-unauthorized` branch produces a different branch-specific subject.

Since the subject does not match the configured condition, AWS STS denies the role assumption.

**Status: PASSED – Access correctly denied**

## 5. Revalidation of Authorized Branch

After completing the negative test, the local Git branch was switched back to `main`.

```bash
git switch main
```

The workflow was triggered again from the authorized branch.

The authentication succeeded, confirming that the negative test did not affect the authorized configuration.

**Status: PASSED**

## 6. AWS CloudTrail Validation

### Objective

Verify that AWS CloudTrail records the OIDC-based role assumption event.

CloudTrail Event History was inspected in the `us-east-2` region.

### Event Details

| Parameter | Observed Value |
|---|---|
| Event Name | `AssumeRoleWithWebIdentity` |
| Event Source | `sts.amazonaws.com` |
| AWS Region | `us-east-2` |
| Error Code | No error code |
| Assumed IAM Role | `GitHubActions-OIDC-Role` |
| Identity Provider | `token.actions.githubusercontent.com` |

The successful event included the GitHub OIDC subject and the assumed role identity.

### CloudTrail Verification Steps

1. Open the AWS CloudTrail Console.
2. Navigate to Event history.
3. Select the `us-east-2` region.
4. Search for the event name `AssumeRoleWithWebIdentity`.
5. Open the successful event.
6. Inspect the event details.
7. Verify the identity provider, subject claim, and assumed role information.

### Observed Result

The successful role assumption was visible in CloudTrail.

The event had no error code and confirmed that AWS STS processed the OIDC-based role assumption.

**Status: PASSED**

## 7. IAM Role Permissions Validation

### Objective

Verify that the IAM role does not have unnecessary AWS service permissions attached.

### Commands Used

Check attached managed policies:

```bash
aws iam list-attached-role-policies \
  --role-name GitHubActions-OIDC-Role
```

Check inline policies:

```bash
aws iam list-role-policies \
  --role-name GitHubActions-OIDC-Role
```

### Observed Result

The managed policy list returned:

```json
{
  "AttachedPolicies": []
}
```

The inline policy list returned:

```json
{
  "PolicyNames": []
}
```

No managed or inline policies were attached to the role.

This is intentional because the project demonstrates authentication only. It does not require permissions to create, modify, or delete AWS resources.

**Status: PASSED**

## 8. Screenshot Evidence

### Successful CloudTrail Role Assumption

![Successful AssumeRoleWithWebIdentity Event](images/04-cloudtrail-validation/01-successful-assume-role-with-web-identity.png)

### Unauthorized Branch Access Denied

![Unauthorized Branch Access Denied](images/04-cloudtrail-validation/02-unauthorized-branch-access-denied.png)

The successful GitHub Actions workflow execution from the authorized `main` branch is documented separately in:

`03-github-actions/03-authorized-main-branch-access-allowed.png`

## 9. Security Validation Summary

| Test Case | Expected Result | Observed Result | Status |
|---|---|---|---|
| OIDC authentication from `main` | Allow | Successful role assumption | PASSED |
| OIDC authentication from `test-unauthorized` | Deny | STS denied role assumption | PASSED |
| Revalidation from `main` | Allow | Successful role assumption | PASSED |
| CloudTrail event inspection | Successful event recorded | Event verified | PASSED |
| Managed policy validation | No attached policies | Empty list | PASSED |
| Inline policy validation | No attached policies | Empty list | PASSED |

## 10. Security Findings

The practical demonstrated the following security controls:

- OIDC federation between GitHub Actions and AWS.
- Temporary AWS credentials through STS.
- Repository-specific trust policy.
- Branch-specific access restrictions.
- Immutable GitHub owner and repository identifiers in the subject condition.
- Audience validation using `sts.amazonaws.com`.
- Negative testing of unauthorized branch access.
- CloudTrail audit visibility.
- No unnecessary AWS service permissions attached to the authentication role.

## 11. Scope and Limitations

This implementation is an authentication-focused proof of concept.

The following limitations apply:

- Only the configured `main` branch was authorized.
- The `test-unauthorized` branch was used for negative testing.
- Other repositories and additional GitHub event types were not tested.
- AWS service-level operations were not tested.
- The IAM role has no service permissions attached.
- The project does not demonstrate deployment to EC2, S3, EKS, or other AWS services.

Successful role assumption confirms authentication, not authorization to access AWS services.

## 12. Final Result

The GitHub Actions to AWS OIDC authentication implementation was successfully validated.

The authorized `main` branch was able to assume the IAM role, while the unauthorized `test-unauthorized` branch was denied access.

AWS CloudTrail independently confirmed the successful `AssumeRoleWithWebIdentity` event.

The IAM role was also verified to have no managed or inline policies attached.

These results demonstrate a working OIDC-based authentication flow with repository and branch-level trust restrictions, without requiring long-lived AWS access keys.

## 13. References

- [GitHub Actions OpenID Connect](https://docs.github.com/en/actions/concepts/security/openid-connect)
- [AWS IAM OIDC Federation](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_create_oidc.html)
- [AWS STS AssumeRoleWithWebIdentity](https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRoleWithWebIdentity.html)
- [AWS CloudTrail Event History](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html)
- [AWS IAM Policy Evaluation](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)