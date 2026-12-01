# 01 - AWS OIDC Identity Provider Setup

## 1. Objective

Configure GitHub Actions as an OpenID Connect (OIDC) identity provider in AWS IAM.

This allows GitHub Actions workflows to request an OIDC token and authenticate with AWS through web identity federation without storing long-lived AWS access keys in GitHub Secrets.

## 2. Architecture Overview

GitHub Actions obtains an OIDC token from GitHub's identity provider.

AWS IAM uses the configured OIDC identity provider to establish trust with GitHub. An IAM role can subsequently use this provider in its trust policy to authorize role assumption through AWS STS.

## 3. Configuration Details

| Setting | Value |
|---|---|
| Provider type | OpenID Connect |
| Provider URL | `https://token.actions.githubusercontent.com` |
| Audience | `sts.amazonaws.com` |
| AWS region used for practice | `us-east-2` |
| AWS IAM scope | Global / account-level |

**Note:** IAM identity providers are account-level resources and are not restricted to the selected AWS region.

## 4. AWS Console Configuration

1. Sign in to the AWS Management Console.
2. Open IAM.
3. Navigate to Identity providers.
4. Select Add provider.
5. Select OpenID Connect as the provider type.
6. Enter the provider URL:

   `https://token.actions.githubusercontent.com`

7. Enter the audience:

   `sts.amazonaws.com`

8. Leave optional trusted identity propagation settings disabled for this project.
9. Review the configuration and create the identity provider.

## 5. Verification Using AWS CLI

List configured OIDC identity providers:

```bash
aws iam list-open-id-connect-providers
```

Inspect the provider:

```bash
aws iam get-open-id-connect-provider \
  --open-id-connect-provider-arn \
  arn:aws:iam::<AWS_ACCOUNT_ID>:oidc-provider/token.actions.githubusercontent.com
```

Verify the configured audience:

```bash
aws iam get-open-id-connect-provider \
  --open-id-connect-provider-arn \
  arn:aws:iam::<AWS_ACCOUNT_ID>:oidc-provider/token.actions.githubusercontent.com \
  --query 'ClientIDList'
```

Expected audience:

`sts.amazonaws.com`

Replace `<AWS_ACCOUNT_ID>` with your AWS account ID when executing these commands.

## 6. Screenshot Evidence

### GitHub OIDC Identity Provider Created

![AWS GitHub OIDC Identity Provider](images/01-aws-oidc-provider/01-oidc-provider-created.png)

## 7. Security Considerations

- Use the official GitHub Actions OIDC issuer URL.
- Configure the expected AWS STS audience.
- Do not grant access based only on the existence of an OIDC provider.
- Use a dedicated IAM role with a restrictive trust policy.
- Restrict role assumption using the appropriate GitHub token claims.
- Avoid storing long-lived AWS access keys in GitHub repository secrets.

The OIDC provider establishes the identity federation relationship. The IAM role trust policy determines which identities are permitted to assume the role.

## 8. Result

The GitHub Actions OIDC identity provider was successfully created in AWS IAM.

The provider is configured with the GitHub issuer URL and the `sts.amazonaws.com` audience.

The IAM role and its trust restrictions are documented separately in:

`02-iam-role-and-trust-policy.md`

## 9. References

- [GitHub Docs - OpenID Connect in AWS](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws)
- [AWS IAM - Creating an OIDC Identity Provider](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_create_oidc.html)
- [AWS STS - AssumeRoleWithWebIdentity](https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRoleWithWebIdentity.html)
