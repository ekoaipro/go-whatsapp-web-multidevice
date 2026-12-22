# KAFA Digital License Platform — Multi-product API foundation

A Go-based licensing service for multiple KAFA Digital software products. This branch evolves the original GOWA Blast MVP through additive SQLite migrations so existing GOWA Blast license rows remain assigned to the original policy.

## Preserved GOWA Blast policy

- Product ID: `gowa-blast`
- Plan: `lifetime`
- Expiration: none
- Device limit: 1 computer per license
- Offline grace: 30 days
- Payment: manual verification required before issuing a license
- Activation token: Ed25519 signed; the private key remains server-side

The migration seeds the GOWA Blast product and lifetime plan and assigns existing license records to them. Existing license keys and activation rows are not regenerated.

## Multi-product catalog

New tables:

- `products`: product identity and status.
- `plans`: product-specific billing type, duration, device limit, and offline grace.
- `plan_entitlements`: JSON-valued feature entitlements associated with a plan.
- `licenses.product_id` and `licenses.plan_id`: additive product/plan ownership columns.

New endpoints:

- `GET /v1/products` — list active products.
- `POST /v1/admin/products` — create a product.
- `POST /v1/admin/products/{id}/plans` — create a plan and its entitlements.

Admin endpoints require `Authorization: Bearer $LICENSE_ADMIN_TOKEN`.

### Create a product

```sh
curl -X POST http://127.0.0.1:8091/v1/admin/products \
  -H "Authorization: Bearer $LICENSE_ADMIN_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"id":"kafa-crm","name":"KAFA CRM","description":"Customer relationship management"}'
```

### Create a plan

```sh
curl -X POST http://127.0.0.1:8091/v1/admin/products/kafa-crm/plans \
  -H "Authorization: Bearer $LICENSE_ADMIN_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"code":"pro-annual","name":"Pro Annual","billing_type":"recurring","duration_days":365,"device_limit":3,"offline_grace_days":14,"entitlements":{"contacts.import":true,"campaigns.max":100}}'
```

A lifetime plan uses `billing_type: "lifetime"` and `duration_days: 0`. Device limits and offline grace are plan-specific for future issuance/activation flows.

## Run locally

Requires Go 1.27.5 or newer.

```sh
cd license-server
go mod tidy
export LICENSE_ADMIN_TOKEN="$(openssl rand -hex 32)"
export LICENSE_SIGNING_PRIVATE_KEY="$(go run . -generate-signing-key)"
go run .
```

Persist the signing key securely across restarts. Do not regenerate it after deployment. Put the service behind HTTPS and configure backups, monitoring, and rate limiting before public use.

## Existing GOWA Blast endpoints

- `GET /healthz`
- `GET /v1/meta`
- `POST /v1/activations`
- `POST /v1/activations/refresh`
- `GET /v1/licenses/status`
- `POST /v1/admin/licenses`
- `POST /v1/admin/licenses/{id}/revoke`

The original issuance/activation handlers are retained in this compatibility stage and continue to apply GOWA Blast lifetime / one-device / 30-day settings. The new catalog establishes the normalized product/plan layer; product-scoped issuance, product ID binding in signed tokens, entitlement enforcement, and client SDK integration remain the next implementation slice and must be completed before this service is treated as a fully multi-product production platform.

## Security and production readiness

- Never commit `LICENSE_ADMIN_TOKEN` or `LICENSE_SIGNING_PRIVATE_KEY`.
- Keep signing private keys server-side; clients only pin the public key.
- Use HTTPS, request rate limiting, durable backups, monitoring, and restricted admin access.
- Replace the single admin bearer token with admin users, roles, MFA, and session management before production.
- Add product-scoped license issuance and bind the product identity into activation tokens before onboarding another product.
- Add database migration tests and integration tests against the deployment database before production.
