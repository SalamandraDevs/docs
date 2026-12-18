---
title: Gateway Service Roadmap
lastUpdate: 2026-12-17
lang: en
category: planning
status: active
---

# Gateway Service Roadmap

Feature status for `services/gateway/` (`@salamandradevs/gateway`). Paths in `refs` are
relative to `services/gateway/`; plan documents under `docs/plans/` are relative to the
workspace root.

## GATEWAY features

Fastify edge service that terminates the tenant API key, meters each tenant's request pool
by plan in Redis, owns the API key registry and its administration, and proxies to upstream
services by path prefix, asserting the tenant with `x-tenant-id`. Layers: `api/` (transport
and HTTP policy plugins), `application/` (policy), `storage/` (the API key registry), and
`runtime/` (the composition root), with backend-neutral storage and signing keys consumed
from `@salamandradevs/core`.

- [implemented] GATEWAY-001 Service architecture: composition root, encapsulated HTTP-policy
  plugins, execution-context binding, and classified error mapping to RFC 9457 problems.
  (refs: `docs/plans/261106-gateway-plan.md`, `src/runtime/`, `src/api/plugins/`)
- [implemented] GATEWAY-002 Tenant API key termination at the edge: the API key plugin
  verifies the `x-api-key` header, sets `x-tenant-id` from the verified key, and the trust
  boundary strips any client-supplied `x-tenant-id` or `x-api-key` before forwarding.
  (refs: `src/api/plugins/api-key.ts`, `src/api/plugins/proxy.ts`)
- [implemented] GATEWAY-003 API key registry and administration: issue, list, and revoke
  tenant keys through `ApiKeysService`, all in the default tenant where the registry lives.
  Routes: `POST`, `GET /gateway/v1/apikeys`, `DELETE /gateway/v1/apikeys/:recordId`.
  (refs: `src/application/api-keys-service/`, `src/api/routes/v1/apikeys/`,
  `src/storage/apikeys/`)
- [implemented] GATEWAY-004 Self-contained signed API keys: a key is
  `slm_<payload>.<signature>` carrying `{ v: 2, kid, jti, tid, plan, exp }`, signed with
  ES256 through `ISigningKeyProvider`; `verify` is a local computation over the signed key
  and an in-memory revocation set, so it makes no database read. The set is rebuilt from the
  registry each `gateway.apiKeys.revocationRefreshSecs` and whole-replaced, and a revoking
  replica rejects the key at once. (refs: `src/application/api-keys-service/`,
  `src/runtime/api-keys.ts`, `README.md`)
- [implemented] GATEWAY-005 Secure transport defaults and per-tenant rate limiting: Helmet
  security headers, closed CORS, and Redis-backed rate-limit tiers, with a `public` tier per
  client IP and one `{ max, timeWindow }` policy per plan (`platform`, `community`,
  `client`) counted under tier-prefixed keys so every replica shares one count. Every route
  takes its tier from its `config.access` level through the shared access plugin
  (HTTP-012), `keyed` when it declares none; an exceeded limit answers a classified 429
  with `retry-after`, and a Redis outage fails open to each upstream's own tiers. (refs:
  `src/api/plugins/index.ts`, `src/api/plugins/tenant-rate-limit.ts`,
  `src/runtime/redis.ts`, HTTP-002, HTTP-011, HTTP-012)
- [implemented] GATEWAY-006 Reverse proxy to upstreams: one keyed wildcard route per
  configured upstream (`ALL /<prefix>/*`) and one explicit route per public path, forwarded
  over `@fastify/reply-from`. Public routes count against the per-IP tier; the gateway
  appends the client IP to `x-forwarded-for` and forwards `x-request-id`. (refs:
  `src/api/plugins/proxy.ts`, `src/config/schema.ts`)
- [implemented] GATEWAY-007 Admin authorization via JWKS: the three key-administration
  routes require an admin bearer token, which the gateway verifies as a JWKS client against
  auth's published key set using core's `AccessTokenVerifier`, holding no token signing keys
  of its own. (refs: [CORE-010](./CORE-ROADMAP.md#core-features),
  [CORE-015](./CORE-ROADMAP.md#core-features), `src/api/plugins/authorization.ts`,
  `src/runtime/tokens.ts`, GATEWAY-017)
- [implemented] GATEWAY-008 Backend-neutral storage and signing keys: `DatabaseProvider` and
  `DatabaseAdapter` connect and provision the registry, and `createKeysProvider` selects the
  signing-key provider named by `SIGNING_KEY_PROVIDER` (`openbao` or `jose`), each from
  `@salamandradevs/core`. (refs: [CORE-008](./CORE-ROADMAP.md#core-features),
  [CORE-009](./CORE-ROADMAP.md#core-features), `src/runtime/database.ts`,
  `src/runtime/keys.ts`)
- [implemented] GATEWAY-009 Platform key bootstrap seed: with `GENERATE_PLATFORM_API_KEY`
  set, the gateway issues or re-signs the default-tenant `platform` key in its own
  default-tenant context and logs it at `warn`, so an otherwise keyed edge can mint its
  first credential. The seed is idempotent at the registry, reusing one record across runs.
  (refs: `src/runtime/api-keys.ts`)
- [implemented] GATEWAY-010 Cursor pagination plugin: request decode and response
  `nextCursor` over core's record cursor codec.
  (refs: [CORE-013](./CORE-ROADMAP.md#core-features), `src/api/plugins/index.ts`)
- [implemented] GATEWAY-011 Health check: `GET /health`, outside the version segment,
  reports liveness and the readiness of Redis and the database (503 `degraded` when one is
  down) and backs the Dockerfile `HEALTHCHECK`. (refs: `src/api/routes/health/`,
  `Dockerfile`)
- [implemented] GATEWAY-012 Environment-sourced configuration: each env-backed value
  (`DB_SERVER_URI`, `REDIS_URL`, `SIGNING_KEY_PROVIDER`, `JOSE_KEYFILE_PASSPHRASE`,
  `BAO_ADDR`, `BAO_TOKEN`, the log levels) is declared on its schema with `.meta({ env })`,
  carried in `config/config.json` as a placeholder, and resolved by `loadEnvVariables` at
  the consuming boundary, so a secret never enters the decorated config object. (refs:
  [TOOLS-007](./TOOLS-ROADMAP.md#tools-features), `src/config/schema.ts`,
  `src/api/config/schema.ts`)
- [implemented] GATEWAY-013 Docker containerization and CI/CD: a multi-stage
  `node:22-alpine` image runs as a non-root user, and the `build-and-deploy` workflow runs
  `pnpm check` and `pnpm lint` as a gate before building and pushing the image by commit
  SHA. (refs: `Dockerfile`, `docker-compose.yml`, `docker-compose.dev.yml`,
  `.github/workflows/deploy.yml`)
- [implemented] GATEWAY-014 Shared API key verification in core: the verifier and the key
  format moved to `@salamandradevs/core`, so platform peers can verify tenant keys.
  `ApiKeysService` now signs through `ISigningKeyProvider` in a private `sign` and verifies
  through core's `ApiKeyVerifier`, and `apiKeysConfigSchema` extends core's
  `apiKeyVerifyConfigSchema`, so `prefix` and `maxLength` come from `gateway.apiKeys`.
  (refs: `docs/plans/261111-api-key-verification-plan.md`,
  [CORE-012](./CORE-ROADMAP.md#core-features), `src/application/api-keys-service/`,
  `src/application/config/schema.ts`, `src/runtime/api-keys.ts`)
- [implemented] GATEWAY-015 OpenAPI document and UI: `GET /gateway/openapi.json` and the UI
  at `/gateway/docs`, both public tier and switched by `openApi`. The document covers the
  gateway's own routes with the `apiKey` and `bearerAuth` security schemes; proxied routes
  are hidden, since each upstream publishes its own document. (refs:
  `src/api/plugins/openapi.ts`, `src/api/plugins/index.ts`,
  `src/api/config/schema.ts`)
- [canceled] GATEWAY-016 Aggregated API docs: one platform page at `/docs` listing every
  service's document. Canceled: each service keeps its own UI under its prefix, reached
  through the gateway, and declares the `apiKey` scheme on the operations the gateway
  forwards behind a key (BS-09). (refs: `docs/plans/261122-aggregated-api-docs-plan.md`)
- [implemented] GATEWAY-017 Authorization hooks: the service's own `authorizationPlugin`
  (`gateway-authorization`) decorates `requireDefaultTenant` over the API key grant, and
  `requireAdminRole` and `requireDefaultTenantSession` over the session grant that core's
  authentication plugin sets; who may do what is the service's decision, so the hooks are
  not shared (formerly HTTP-004). (refs: `src/api/plugins/authorization.ts`,
  [CORE-015](./CORE-ROADMAP.md#core-features), `docs/plans/261217-core-http-plan.md`)
