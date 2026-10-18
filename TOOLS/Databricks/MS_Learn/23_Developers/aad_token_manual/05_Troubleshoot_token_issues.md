---
id: "TOOLS/Databricks/MS_Learn/23_Developers/aad_token_manual/05_Troubleshoot_token_issues"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/aad-token-manual"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Get Microsoft Entra ID tokens manually - Troubleshoot token issues

[← Refresh tokens](<04_Refresh_tokens.md>) · [overview ↑](<_index.md>) · section 5/5 of [Get Microsoft Entra ID tokens manually](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn how to manually generate Microsoft Entra ID access tokens for users and service principals to authenticate with Databricks REST APIs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/aad-token-manual](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/aad-token-manual); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section describes common token errors and how to validate access tokens.

### Failed to get token with username and password

```console
The user or administrator has not consented to use the application with ID <client-id>.
Send an interactive authorization request for this user and resource.
```

**Solution:** Ensure the **AzureDatabricks** resource is added to your application. Use the authorization code flow (interactive method) to consent to permissions. After consenting, you can use the username-password flow. See [Get tokens for users](#get-tokens-for-users).

### Redirect URIs do not match

```console
The reply URL specified in the request does not match the reply URLs configured for the application: '<application-id>'
```

**Solution:** Verify the redirect URI in your request matches one configured in the application.

### Validate an access token

Make sure that your Microsoft Entra ID access token includes the correct information. See [validate tokens](https://learn.microsoft.com/en-us/azure/active-directory/develop/access-tokens#validating-tokens).

- **aud**: `2ff814a6-3304-4ab8-85cb-cd0e6f879c1d` (Databricks resource ID)
- **iss**: `https://sts.windows.net/<tenant-id>/`
- **tid**: Workspace tenant ID
- **nbf/exp**: Current time falls between these values
- **unique\_name**: User exists in the workspace

Validate the signature using public certs from the [OIDC endpoints](https://login.microsoftonline.com/common/.well-known/openid-configuration).

**Decode without signature verification:**

The following code shows the payload of the token. You must first install the [PyJWT](https://pyjwt.readthedocs.io/en/latest/installation.html) library using `pip install pyjwt` and the cryptography library using `pip install cryptography`.

```python
import jwt

def decode_token(token):
  algorithm = jwt.get_unverified_header(token)['alg']
  decoded = jwt.decode(token, algorithms=[algorithm], options={"verify_signature": False})
  for key in decoded.keys():
    print(f"{key}: {str(decoded[key])}")
```

**Decode with signature verification:**

```python
import jwt
import requests
from cryptography.x509 import load_pem_x509_certificate
from cryptography.hazmat.backends import default_backend

PEMSTART = '-----BEGIN CERTIFICATE-----\n'
PEMEND = '\n-----END CERTIFICATE-----\n'

def get_public_key_for_token(kid):
  response = requests.get('https://login.microsoftonline.com/common/.well-known/openid-configuration').json()
  pubkeys = requests.get(response['jwks_uri']).json()['keys']

  for key in pubkeys:
    if key['kid'] == kid:
      cert_str = PEMSTART + str(key['x5c'][0]) + PEMEND
      cert_obj = load_pem_x509_certificate(bytes(cert_str, 'ascii'), default_backend())
      return cert_obj.public_key()

def aad_access_token_decoder(access_token):
  header = jwt.get_unverified_header(access_token)
  public_key = get_public_key_for_token(header['kid'])
  decoded = jwt.decode(access_token, key=public_key, algorithms='RS256',
                      audience='2ff814a6-3304-4ab8-85cb-cd0e6f879c1d')
  for key in decoded.keys():
    print(f"{key}: {str(decoded[key])}")
```

Use online JWT decoders like [jwt.ms](https://jwt.ms) or [jwt.io](https://jwt.io) for non-sensitive tokens.
