# Authentication

Part of the ePost API documentation. Canonical page: https://developer.klara.ch/epost-preview/#authentication

## Authentication

The API accepts two mechanisms, and every endpoint that requires authentication accepts either.

| Mechanism | How | Best for |
|---|---|---|
| `apiKeyAuth` | Header `X-API-KEY` | Server-to-server integrations. Generate the key in the ePost interface |
| `bearerAuth` | Header `Authorization: Bearer <JWT>` | Flows that act for a signed-in user |

SwissID is not supported for API authentication. A few operations need a role that no API key can carry. For these, use the token flow.

### Creating an API key

Use an API key for every server-to-server integration. No personal password has to be stored on a server, the key carries only the roles you give it, and you can create and remove a key for each system on its own.

You need a company account on `app.epost.ch` with a verified postal address, and a user in it who may manage API keys (administrator).

1. Log in to `app.epost.ch` and select your company account.

2. Open the user menu and go to **Public API key management**.

3. Click **Add new API Key** and enter a name, for example the name of the system that will use it. The name appears in the change history of the data the key modifies.

4. Select only the roles your integration uses: **ePost Letterbox** to fetch and manage letters in the Digital Letterbox, **SmartSend** to send letters.

5. Save and copy the key. Store it like a password, for example in a secrets vault, and never in source code, emails or tickets. If someone else may know it, delete it and create a new one.

Send the key in the `X-API-KEY` header of every request, no token call is needed. If a request carries both `X-API-KEY` and `Authorization`, the API key is used. `401` with the code `auth.credentials_missing` means that neither header was sent, `403` that the key lacks the role the operation needs.

### Token flow

A user can belong to several tenants. Resolve the tenant first, then request a token. Both endpoints take a form body, not JSON.

```
curl -X POST "https://api.epost.ch/core/latest/tenants" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  --data-urlencode "username=$EPOST_USER" \
  --data-urlencode "password=$EPOST_PASSWORD"

curl -X POST "https://api.epost.ch/core/latest/token" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  --data-urlencode "grant_type=password" \
  --data-urlencode "username=$EPOST_USER" \
  --data-urlencode "password=$EPOST_PASSWORD" \
  --data-urlencode "tenant_id=$TENANT_ID" \
  --data-urlencode "company_id=$COMPANY_ID"
```

Refreshing works the same way with `grant_type=refresh_token` and the `refresh_token` you received.

> **Warning: The specification marks no form field as required**
>
> The table above is taken from the endpoint descriptions, not from the schema. Expect `400` if a field is missing, and treat this as the working contract until the specification is corrected.

#### Endpoints that need no authentication

3 endpoints require no authentication, because they are how you obtain a token in the first place. Everything else in this reference accepts either an API key or a bearer token, and no endpoint accepts only one of the two.

- POST `/core/latest/tenants`: Returns all tenants of a user

- POST `/core/latest/token`: Generate tokens to access other KLARA core endpoints

- POST `/core/latest/token/by-microsoft`: Exchange Microsoft access token for system token
