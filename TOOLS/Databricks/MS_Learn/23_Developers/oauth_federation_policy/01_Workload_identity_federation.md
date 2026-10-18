---
id: "TOOLS/Databricks/MS_Learn/23_Developers/oauth_federation_policy/01_Workload_identity_federation"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/oauth-federation-policy"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure a federation policy - Workload identity federation

[← overview](<_index.md>) · [Best practices for service principal federation policies →](<02_Best_practices_for_service_princip.md>) · section 1/4 of [Configure a federation policy](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn how to create and configure an OAuth token federation policy for Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/oauth-federation-policy](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/oauth-federation-policy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Workload identity federation allows your automated workloads running outside of Azure Databricks to access Azure Databricks APIs without the need for Azure Databricks secrets. Account admins can configure workload identity federation using a service principal federation policy.

A service principal federation policy is associated with a service principal in your Azure Databricks account, and specifies:

- The identity provider (or issuer) from which the service principal can authenticate.
- The workload identity (or subject) that is permitted to authenticate as the Azure Databricks service principal.

For example, given the following service principal federation policy for a GitHub Actions workload:

- **Issuer:** `https://token.actions.githubusercontent.com`
- **Audiences:** `https://github.com/my-github-org`
- **Subject:** `repo:my-github-org/my-repo:environment:prod`

You can use this JWT body to authenticate to Azure Databricks:

```json
{
  "iss": "https://token.actions.githubusercontent.com",
  "aud": "https://github.com/my-github-org",
  "sub": "repo:my-github-org/my-repo:environment:prod"
}
```

Note

The GitHub Actions examples on this page use the name-only `sub` format. Repositories created, renamed, or transferred on or after July 15, 2026 use an immutable format that includes numeric organization and repository IDs, as can earlier repositories that opt in. Because Azure Databricks matches the policy subject against the `sub` claim exactly, use the format that matches your repository. See [Enable workload identity federation for GitHub Actions](<../provider_github.md>).

### Configure a service principal federation policy

Account admins can configure a service principal federation policy using the [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/) or the Databricks API. You can create a maximum of 20 service principal federation policies per Azure Databricks service principal. This limit is consistent with other standard industry implementations and cannot be increased.

To configure a service principal federation policy, you must specify the following:

- **Issuer URL:** An HTTPS URL that identifies the workload identity provider, specified in the `iss` claim of workload identity tokens.
- **Subject:** The unique identifier for the workload in the workload runtime environment. If unspecified, the default is `sub`.
- **Audiences:** The intended recipient of the token, specified in the `aud` claim. The token is considered a match if its audience matches at least one audience in the policy. If unspecified, the default is your Azure Databricks account ID.
- **Subject claim:** (Optional) Specifies the token claim that contains the workload identity (also called the subject) of the token. If not set, Azure Databricks uses `sub` by default. Databricks recommends keeping the default `sub` claim for workload identity federation. Only choose a different claim if `sub` isn't a suitable or stable subject identifier, which is rare. For details, see [Example service principal federation policies](#example-fed-policies).
- **Token signature validation:** (Optional) The public keys, or their URL, in JSON Web Key Sets (JWKS) format used to validate token signatures. JWKS JSON supports up to 5 keys. If your identity provider publishes more, use a JWKS URI instead.

  If unspecified, Azure Databricks retrieves the keys from the issuer's well-known endpoint, which is the recommended approach. Your identity provider must serve OpenID Provider Metadata at `<issuer-url>/.well-known/openid-configuration` that includes a `jwks_uri` specifying the location of the public keys used to verify token signatures.

#### Databricks UI

1. As an account admin, sign in to the Azure Databricks account console at `https://accounts.azuredatabricks.net`.
2. Click **User management**.
3. Go to the **Service principals** tab.
4. Select the service principal to create the policy for.
5. Go to the **Credentials & secrets** tab.
6. Under **Federation policies** tab, click **Create policy**.
7. Select a federated credential provider and configure the corresponding fields.
8. Click **Create policy**.

#### Databricks CLI

You can't use the Databricks CLI in the Azure Databricks workspace [web terminal](<../../18_Compute/web_terminal.md>) to create a federation policy.

1. Install or update to the newest version of the Databricks CLI.
2. As an account admin, authenticate to your Azure Databricks account using the CLI. Specify the `ACCOUNT_CONSOLE_URL` and your Azure Databricks `ACCOUNT_ID`:

   ```bash
   databricks auth login --host ${ACCOUNT_CONSOLE_URL} --account-id ${ACCOUNT_ID}
   ```
3. Get the numeric ID of the service principal that will have the federation policy applied to it. (For example, `3659993829438643`.)

   If you know the service principal application ID (typically a GUID value, such as `bc3cfe6c-469e-4130-b425-5384c4aa30bb`) in advance, you can then determine the service principal numeric ID using the Databricks CLI:

   ```bash
   databricks account service-principals list --filter 'applicationId eq "<service-principal-application-id>"'
   ```
4. Create the service principal federation policy. Here is an example of creating a federation policy for a GitHub Action:

   ```bash
   databricks account service-principal-federation-policy create ${SERVICE_PRINCIPAL_NUMERIC_ID} --json \
   '{
     "oidc_policy": {
       "issuer": "https://token.actions.githubusercontent.com",
       "audiences": [
         "https://github.com/my-github-org"
       ],
       "subject": "repo:my-github-org/my-repo:environment:prod"
     }
   }'
   ```

#### Databricks Account API

1. Get the service principal numeric ID (for example, `3659993829438643`) from the account console or using the [Service Principals API](https://learn.microsoft.com/en-us/azure/databricks/reference/scim-2-1).
2. Create the service principal federation policy. Specify the `ACCOUNT_CONSOLE_URL`, your Azure Databricks `ACCOUNT_ID`, the `SERVICE_PRINCIPAL_NUMERIC_ID`, and a bearer `TOKEN` for authentication:

   ```bash
   curl --request POST \
     --header "Authorization: Bearer $TOKEN" \
     "${ACCOUNT_CONSOLE_URL}/api/2.0/accounts/${ACCOUNT_ID}/servicePrincipals/${SERVICE_PRINCIPAL_NUMERIC_ID}/federationPolicies" \
     --data '{
       "oidc_policy": {
         "issuer": "https://token.actions.githubusercontent.com",
         "audiences": [
           "https://github.com/my-github-org"
         ],
         "subject": "repo:my-github-org/my-repo:environment:prod"
       }
     }'
   ```

   For complete API reference documentation, see the [Account Federation Policy API](https://docs.databricks.com/api/account/accountfederationpolicy/create).

### Example Databricks service principal federation policies

The following table provides example service principal federation policies and the matching JWT body.

For complete configuration steps for enabling workload identity federation for some of these common identity providers, see [Enable workload identity federation in CI/CD](<../oauth_federation_provider.md>).

| **Tool** | **Federation policy** | **Example matching token** |
| --- | --- | --- |
| **GitHub Actions** | **Issuer:** `https://token.actions.githubusercontent.com` **Audience:** `https://github.com/<github-org>` **Subject:** `repo:<github-org>/<repo>:environment:prod` | `{` `"iss": "https://token.actions.githubusercontent.com",` `"aud": "https://github.com/<github-org>",` `"sub": "repo:<github-org>/<repo>:environment:prod"` `}` |
| **Kubernetes** | **Issuer:** `https://kubernetes.default.svc` **Audience:** `https://kubernetes.default.svc` **Subject:** `system:serviceaccount:namespace:serviceaccountname` **JWKS JSON:** `{"keys":[{"kty":"rsa","e":"AQAB","use":"sig","kid":"<key-id>","alg":"RS256","n":"uPUViFv..."}]}` | `{` `"iss": "https://kubernetes.default.svc",` `"aud": ["https://kubernetes.default.svc"],` `"sub": "system:serviceaccount:namespace:serviceaccountname"` `}` |
| **Azure DevOps** | **Issuer:** `https://vstoken.dev.azure.com/<org_id>` **Audience:** `api://AzureADTokenExchange` **Subject:** `sc://my-org/my-project/my-connection` | `{` `"iss": "https://vstoken.dev.azure.com/<org_id>",` `"aud": "api://AzureADTokenExchange",` `"sub": "sc://my-org/my-project/my-connection"` `}` |
| **GitLab** | **Issuer:** `https://gitlab.example.com` **Audience:** `https://gitlab.example.com` **Subject:** `project_path:my-group/my-project:...` | `{` `"iss": "https://gitlab.example.com",` `"aud": "https://gitlab.example.com",` `"sub": "project_path:my-group/my-project:..."` `}` |
| **CircleCI** | **Issuer:** `https://oidc.circleci.com/org/<org_id>` **Audience:** `<org_id>` **Subject:** `7cc1d11b-46c8-4eb2-9482-4c56a910c7ce` **Subject claim:** `oidc.circleci.com/project-id` | `{` `"iss": "https://oidc.circleci.com/org/<org_id>",` `"aud": "<org_id>",` `"oidc.circleci.com/project-id": "7cc1d11b-46c8-4eb2-9482-4c56a910c7ce"` `}` |
| **AWS IAM Outbound Identity Federation** | **Issuer:** `https://<uuid>.tokens.sts.global.api.aws` (account-specific issuer URL) **Audience:** `databricks` (or any agreed-upon value passed to `GetWebIdentityToken`) **Subject:** `arn:aws:iam::<account>:role/<role-name>` | `{` `"iss": "https://<uuid>.tokens.sts.global.api.aws",` `"aud": ["databricks"],` `"sub": "arn:aws:iam::123456789012:role/my-workload-role"` `}` |

Note

For AWS IAM Outbound Identity Federation, the `sub` claim in the token is the IAM role ARN of the calling workload (for example, the Lambda execution role, ECS task role, or EC2 instance role).
