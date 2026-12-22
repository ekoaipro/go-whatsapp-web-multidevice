# GOWA Blast License Server (MVP)

A separately runnable Go module for issuing and validating GOWA Blast lifetime licenses. The first version supports manually verified payments; it does not include a customer portal or payment gateway.

## Fixed MVP policy

- Plan: lifetime.
- Device limit: one installation per license.
- Offline grace: 30 days. The server issues an Ed25519-signed activation token valid for 30 days; the Windows client must verify it locally using the public key from deployment configuration.
- A license is issued only when an admin explicitly sets `payment_verified: true`.
- License keys are stored as SHA-256 hashes. The raw key is returned once at creation.

## Run locally

Requires Go 1.27.5 or newer.

```sh
cd license-server
go mod tidy
export LICENSE_ADMIN_TOKEN="$(openssl rand -hex 32)"
export LICENSE_SIGNING_PRIVATE_KEY="$(go run . -generate-signing-key)"
go run .
```

The signing key must be persisted securely across restarts. Do not regenerate it after deployment. Put the service behind HTTPS and set `LICENSE_ADDR` to an appropriate interface (for example `:8091`) only in a protected deployment environment.

## Endpoints

- `GET /healthz`
- `GET /v1/meta` — product policy and Ed25519 public key.
- `POST /v1/activations` — activate a license on one installation.
- `POST /v1/activations/refresh` — renew an activation token while online.
- `GET /v1/licenses/status` — current server-side license status.
- `POST /v1/admin/licenses` — issue a lifetime license (admin bearer token).
- `POST /v1/admin/licenses/{id}/revoke` — revoke a license (admin bearer token).

### Issue a license after manual payment verification

```sh
curl -X POST http://127.0.0.1:8091/v1/admin/licenses \
  -H "Authorization: Bearer $LICENSE_ADMIN_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"customer_name":"Customer","customer_email":"customer@example.com","order_reference":"ORDER-001","payment_reference":"TRANSFER-001","payment_verified":true}'
```

The response contains the raw license key exactly once. Deliver it to the customer through the agreed private channel.

### Activate

```sh
curl -X POST http://127.0.0.1:8091/v1/activations \
  -H "Content-Type: application/json" \
  -d '{"license_key":"GOWA-...","installation_id":"a-random-stable-installation-id-1234","app_version":"0.1.0"}'
```

### Refresh token

```sh
curl -X POST http://127.0.0.1:8091/v1/activations/refresh \
  -H "Authorization: Bearer ACTIVATION_TOKEN"
```

## Security and MVP limitations

- Keep `LICENSE_ADMIN_TOKEN` and `LICENSE_SIGNING_PRIVATE_KEY` in a secret manager; never commit them or embed them in GOWA Blast.
- TLS termination, durable backups, monitoring, and network-level rate limiting are deployment requirements.
- Admin authentication is a single bearer secret in this MVP. Before public production use, add individual admin accounts, roles, MFA, session management, and an admin UI.
- The client must pin the deployment's Ed25519 public key and verify token signatures locally. A successful server activation alone is not an offline verification implementation.
- The 30-day token validity is the offline grace period; client must not extend it locally.
- This MVP has no self-service deactivation, member area, payment webhooks, email delivery, or audit-log browsing UI yet.
- Database schema and API are versioned for later migration; do not expose the service publicly until TLS, rate limiting, backups, and admin access controls are configured.
