# Practical 02 – IAM Role and Trust Policy Configuration

## 1. Objective

The objective of this practical is to create an AWS IAM role that allows GitHub Actions to authenticate with AWS using OpenID Connect (OIDC).

The role uses a restrictive trust policy to ensure that only the intended GitHub repository and its `main` branch can assume the role.

This implementation uses GitHub's immutable repository and owner identifiers in the OIDC subject claim.

## 2. Environment Details

| Parameter | Value |
|---|---|
| AWS Account ID | `637131561898` |
| AWS Region | `us-east-2` |
| IAM Role Name | `GitHubActions-OIDC-Role` |
| IAM Role ARN | `arn:aws:iam::637131561898:role/GitHubActions-OIDC-Role` |
| OIDC Provider | `token.actions.githubusercontent.com` |
| GitHub Repository | `karandevops18/github-actions-aws-oidc` |
| GitHub Owner ID | `193510434` |
| GitHub Repository ID | `1478469876` |
| Authorized Branch | `main` |
| Maximum Session Duration | 3600 seconds |

## 3. IAM Role Overview

The IAM role acts as the identity that GitHub Actions assumes after presenting a valid OIDC token.

Unlike access-key-based authentication, this approach does not require storing long-lived AWS access keys in GitHub repository secrets.

The role is configured with a trust policy that restricts which GitHub Actions identity can assume it.

### Role Configuration

- Role name: `GitHubActions-OIDC-Role`
- Trusted entity: Web identity
- Identity provider: `token.actions.githubusercontent.com`
- Audience: `sts.amazonaws.com`
- Allowed GitHub branch: `main`
- Maximum session duration: 1 hour

## 4. Trust Policy Configuration

The trust policy defines which external identity is allowed to assume the IAM role.

The policy uses the following conditions:

**Audience condition**

`token.actions.githubusercontent.com:aud`

Expected value:

`sts.amazonaws.com`

This ensures that the token is intended for AWS Security Token Service.

**Subject condition**

`token.actions.githubusercontent.com:sub`

Expected value:

`repo:karandevops18@193510434/github-actions-aws-oidc@1478469876:ref:refs/heads/main`

This restricts role assumption to the specified repository and its `main` branch using immutable owner and repository identifiers.

### Complete Trust Policy

The following policy is stored in `iam/trust-policy.json`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::637131561898:oidc-provider/token.actions.githubusercontent.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
          "token.actions.githubusercontent.com:sub": "repo:karandevops18@193510434/github-actions-aws-oidc@1478469876:ref:refs/heads/main"
        }
      }
    }
  ]
}
```

## 5. Creating the IAM Role

The role was created using the AWS Management Console.

Steps followed:

1. Open the AWS IAM Console.
2. Navigate to **Roles**.
3. Select **Create role**.
4. Choose **Web identity** as the trusted entity.
5. Select the GitHub Actions OIDC provider.
6. Set the audience to `sts.amazonaws.com`.
7. Configure the role name as `GitHubActions-OIDC-Role`.
8. Review the trust relationship.
9. Create the role.
10. Update or verify the trust policy to include the exact immutable GitHub subject condition.

The final trust relationship was verified against the policy stored in the repository.

## 6. Verifying the IAM Role

### Retrieve Role Configuration

```bash
aws iam get-role \
  --role-name GitHubActions-OIDC-Role
```

### Retrieve Only the Trust Policy

```bash
aws iam get-role \
  --role-name GitHubActions-OIDC-Role \
  --query 'Role.AssumeRolePolicyDocument' \
  --output json
```

### Check Attached Managed Policies

```bash
aws iam list-attached-role-policies \
  --role-name GitHubActions-OIDC-Role
```

### Check Inline Policies

```bash
aws iam list-role-policies \
  --role-name GitHubActions-OIDC-Role
```

The role was verified to have no attached managed policies and no inline policies.

## 7. Permissions and Security Scope

This project is an authentication-focused proof of concept.

The role is designed to demonstrate:

- GitHub Actions OIDC token-based authentication.
- AWS STS role assumption.
- Restrictive trust policy conditions.
- Temporary AWS credentials.
- Branch-level access control.

No AWS service permissions are attached to this role.

The file `iam/permissions-policy.json` intentionally contains an empty policy statement array:

```json
{
  "Version": "2012-10-17",
  "Statement": []
}
```

This file documents the intentional absence of service permissions. It is not attached to the IAM role.

As a result, successful role assumption proves authentication, but does not grant permission to perform operations on services such as EC2, S3, or EKS.

## 8. Screenshot Evidence

The following screenshot captures the IAM role and its trust policy configuration.

![IAM Role Trust Policy](images/02-iam-role/01-iam-role-trust-policy.png)

## 9. Security Considerations

- Use OIDC federation instead of long-lived AWS access keys.
- Restrict the trust policy to the required GitHub repository.
- Restrict access to the intended branch.
- Use immutable repository and owner identifiers in the subject condition.
- Validate the token audience.
- Avoid wildcard subject conditions when a specific repository and branch are required.
- Grant AWS service permissions only when required by the workload.
- Follow least-privilege principles when expanding the project.

## 10. Result

The IAM role `GitHubActions-OIDC-Role` was successfully created and its trust policy was configured and verified.

The role trusts only the intended GitHub repository's `main` branch through the configured OIDC provider.

The role has no AWS service permissions attached, keeping this proof of concept limited to authentication and identity validation.

## 11. References

- [AWS IAM Roles](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html)
- [AWS IAM OIDC Federation](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_create_oidc.html)
- [GitHub Actions OIDC Documentation](https://docs.github.com/en/actions/concepts/security/openid-connect)
- [AWS STS AssumeRoleWithWebIdentity](https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRoleWithWebIdentity.html)