---
title: HTTP Library Roadmap
lastUpdate: 2026-12-17
lang: en
category: planning
status: active
---

# HTTP Library Roadmap

Feature status for `http/` (`@salamandradevs/http`). Paths in `refs` are relative to
`http/`; plan documents under `docs/plans/` are relative to the workspace root.

## HTTP features

Shared Fastify transport: the plugins, hook types, transport schemas, and outbound client
that `auth` and `gateway` register and consume. HTTP-003 to HTTP-006 moved out: the
authentication, execution-context, and cursor codec plugins to `@salamandradevs/core/http`
(CORE-013 to CORE-015), and the authorization hooks to each service (AUTH-035,
GATEWAY-017). (refs: `docs/plans/261217-core-http-plan.md`)

- [implemented] HTTP-001 Errors plugin (`http-errors`): maps `CustomError` names to RFC 9457
  problem responses so every boundary reports a stable, documented body. (refs:
  `src/plugins/errors.ts`, `src/schemas/problems.ts`,
  `docs/plans/261112-http-package-plan.md`)
- [implemented] HTTP-002 Security plugin (`http-security`): secure transport defaults,
  security headers and CORS; rate limits moved to HTTP-011. (refs:
  `src/plugins/security.ts`, `docs/plans/261112-http-package-plan.md`)
- [implemented] HTTP-007 Transport schemas: `problemDetailsSchema`, `problemResponses`, and
  `rateLimitPolicySchema`, with their inferred types; the pagination and record-params
  schemas moved to CORE-013. (refs: `src/schemas/`,
  `docs/plans/261112-http-package-plan.md`)
- [implemented] HTTP-008 Hook-array types: `PreHandlerHooks` and `OnRequestHooks`, which the
  service composers specialize into their route chains. (refs: `src/hooks/`,
  `docs/plans/261112-http-package-plan.md`)
- [implemented] HTTP-009 Outbound client `makeApiRequest`: the shared fetch helper for
  service-to-service calls, forwarding the bound request id as `x-request-id` when the
  caller passes its `executionCtx` provider, and parsing problem responses against
  `problemDetailsSchema`.
  Moved here from `tools` (formerly TOOLS-002). (refs: `src/client/`,
  `docs/plans/261112-http-package-plan.md`)
- [proposed] HTTP-010 Contract-seam test suite: the package currently ships without tests
  (decision 14), so the transport plugins, schemas, and client are exercised only through
  their consumers. Add a package test suite once the platform test strategy lands. (refs:
  `docs/plans/261029-tests-suite-plan.md`, `docs/plans/261112-http-package-plan.md`)
- [implemented] HTTP-011 Rate-limit plugin (`http-rate-limit`): publishes `rateLimitHook`,
  `publicRateLimit`, and `exemptRateLimit`, with counters in the injected `options.store`
  (in-memory by default, Redis when shared). `@fastify/rate-limit` stays in a private scope,
  so a route's `config.rateLimit` attaches no library limiter; each route's tier comes from
  HTTP-012. Split from HTTP-002. (refs:
  `src/plugins/rate-limit.ts`, `src/schemas/rate-limit.ts`)
- [implemented] HTTP-012 Access plugin (`http-access`): every route declares its access
  level in `config.access`, and an `onRoute` hook puts that level's tier hooks first in its
  `onRequest`. The service configures the hooks of each level and the level of an
  undeclared route, and declares its level names by augmenting `RouteAccessLevels`.
  Moved from the gateway's own access plugin. (refs: `src/plugins/access.ts`,
  `docs/plans/261130-gateway-route-access-plan.md`)
