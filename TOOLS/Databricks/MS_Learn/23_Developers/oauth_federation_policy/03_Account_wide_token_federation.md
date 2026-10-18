---
id: "TOOLS/Databricks/MS_Learn/23_Developers/oauth_federation_policy/03_Account_wide_token_federation"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/oauth-federation-policy"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure a federation policy - Account-wide token federation

[← Best practices for service principal federation policies](<02_Best_practices_for_service_princip.md>) · [Next steps →](<04_Next_steps.md>) · section 3/4 of [Configure a federation policy](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn how to create and configure an OAuth token federation policy for Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/oauth-federation-policy](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/oauth-federation-policy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Account admins can configure OAuth token federation in the Azure Databricks account using an account federation policy. An account federation policy enables all users and service principals in your Azure Databricks account to access Databricks APIs using tokens from your identity provider. An account federation policy specifies:

- The identity provider or issuer from which Azure Databricks will accept tokens.
- The criteria for mapping a token to the corresponding Azure Databricks user or service principal.

For example, given a federation policy with the following fields:

- **Issuer:** `https://idp.mycompany.com/oidc`
- **Audiences:** `databricks`
- **Subject claim:** `sub`

Use this JWT body to authenticate to Azure Databricks as `username@mycompany.com`:

```json
{
  "iss": "https://idp.mycompany.com/oidc",
  "aud": "databricks",
  "sub": "username@mycompany.com"
}
```

### Configure an account federation policy

Account admins can configure an account federation policy using the Azure Databricks UI, the [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/) or the [Databricks REST API](https://docs.databricks.com/api/account/introduction). You can specify a maximum of 20 account federation policies in your Azure Databricks account.

To configure an account federation policy, you must specify the following:

- **Issuer URL:** An HTTPS URL that identifies your identity provider, specified in the `iss` claim of your tokens.
- **Audiences:** The intended recipient of the token, specified in the `aud` claim. The token is considered a match if its audience matches at least one audience in the policy. If unspecified, the default is your Azure Databricks account ID.
- **Subject claim:** The token claim that contains the Azure Databricks username of the user that the token was issued for. If unspecified, the default is `sub`.
- **Token signature validation:** (Optional) The public keys, or their URL, in JSON Web Key Sets (JWKS) format used to validate token signatures. JWKS JSON supports up to 5 keys. If your identity provider publishes more, use a JWKS URI instead.

  If unspecified, Azure Databricks retrieves the keys from the issuer's well-known endpoint, which is the recommended approach. Your identity provider must serve OpenID Provider Metadata at `<issuer-url>/.well-known/openid-configuration` that includes a `jwks_uri` specifying the location of the public keys used to verify token signatures.

Important

For account-wide federation, only register IdPs that are fully managed and trusted by your organization, such as your company’s own IdP. Don't configure account-wide federation with external IdPs that you don't control, such as those managed by customers or partners.

#### Databricks UI

1. As an account admin, sign in to the Azure Databricks account console at `https://accounts.azuredatabricks.net`.
2. Click **Security** and go to the **Identity provider setup** tab.
3. Under **Federation policies**, click **Create policy**.
4. Enter the issuer URL, audiences, subject claim, and optional token signature validation.
5. Click **Create policy**.

#### Databricks CLI

You can't use the Databricks CLI in the Azure Databricks workspace [web terminal](<../../18_Compute/web_terminal.md>) to create a federation policy.

1. Install or update to the newest version of the [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/install).
2. As an account admin, authenticate to your Azure Databricks account using the CLI. Specify the `ACCOUNT_CONSOLE_URL` and your Azure Databricks `ACCOUNT_ID`.

   ```bash
   databricks auth login --host ${ACCOUNT_CONSOLE_URL} --account-id ${ACCOUNT_ID}
   ```
3. Create the account federation policy. For example:

   ```bash
   databricks account federation-policy create --json \
   '{
     "oidc_policy": {
       "issuer": "https://idp.mycompany.com/oidc",
       "audiences": [
         "databricks"
       ],
       "subject_claim": "sub"
     }
   }'
   ```

#### Databricks Account API

The following REST API call creates an account federation policy. Specify the `ACCOUNT_CONSOLE_URL`, your Azure Databricks `ACCOUNT_ID`, and a bearer `TOKEN` for authentication.

```bash
curl --request POST \
  --header "Authorization: Bearer $TOKEN" \
  "${ACCOUNT_CONSOLE_URL}/api/2.0/accounts/${ACCOUNT_ID}/federationPolicies" \
  --data '{
    "oidc_policy": {
      "issuer": "https://idp.mycompany.com/oidc",
      "audiences": [
        "databricks"
      ],
      "subject_claim": "sub"
    }
  }'
```

For complete API reference documentation, see the [Account Federation Policy API](https://docs.databricks.com/api/account/accountfederationpolicy/create).

### Example account federation policies

The following table provides example account federation policies and the matching JWT body.

| **Federation policy** | **Example matching token** |
| --- | --- |
| **Issuer:** `https://idp.mycompany.com/oidc` **Audience:** `2ff814a6-3304-4ab8-85cb-cd0e6f879c1d` | `{` `"iss": "https://idp.mycompany.com/oidc",` `"aud": "2ff814a6-3304-4ab8-85cb-cd0e6f879c1d",` `"sub": "username@mycompany.com"` `}` |
| **Issuer:** `https://idp.mycompany.com/oidc` **Audience:** `2ff814a6-3304-4ab8-85cb-cd0e6f879c1d` **Subject claim:** `preferred_username` | `{` `"iss": "https://idp.mycompany.com/oidc",` `"aud": ["2ff814a6-3304-4ab8-85cb-cd0e6f879c1d", "other-audience"],` `"preferred_username": "username@mycompany.com",` `"sub": "some-other-ignored-value"` `}` |
| **Issuer:** `https://idp.mycompany.com/oidc` **Audience:** `2ff814a6-3304-4ab8-85cb-cd0e6f879c1d` **JWKS JSON:** `{"keys":[{"kty":"RSA","e":"AQAB","use":"sig","kid":"<key-id>","alg":"RS256","n":"uPUViFv..."}]}` | `{` `"iss": "https://idp.mycompany.com/oidc",` `"aud": "2ff814a6-3304-4ab8-85cb-cd0e6f879c1d",` `"sub": "username@mycompany.com"` `}` (signature verified using public key in policy) |
| **Issuer:** `https://idp.mycompany.com/oidc` **Audience:** `2ff814a6-3304-4ab8-85cb-cd0e6f879c1d` **JWKS URI:** `https://idp.mycompany.com/jwks.json` | `{` `"iss": "https://idp.mycompany.com/oidc",` `"aud": "2ff814a6-3304-4ab8-85cb-cd0e6f879c1d",` `"sub": "username@mycompany.com"` `}` (signature verified using public key fetched from jwks\_uri) |
