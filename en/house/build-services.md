---
title: Build Services
lastUpdate: 2026-12-04
lang: en
category: guide
status: published
---

## Purpose

House rules for building Fastify services on the Salamandra Devs platform: how a service
applies the general [Development Good Practices][gp] (`GP`) to its transport layer, route
hooks, health endpoints, request correlation, error responses, and OpenAPI documents. These
rules apply to every contributor, human or agent, working in `services/` or in a package
that ships Fastify plugins.

Each rule names the GP practice or DP pattern it applies. That practice or pattern states
the platform-wide principle; the BS rule states how a Fastify service meets it. When the
two seem to disagree, the practice or pattern wins and the BS rule is corrected.

BS-05 to BS-08 were CS-09 to CS-12 in [Code Style](./code-style.md) until 2026-11-13. CS-09
now names another rule, so a citation of CS-09 to CS-12 made before 2026-11-23 means BS-05
to BS-08.

Each rule section carries a stable ID (`BS-NN`) for citation; IDs follow
[Document IDs](./naming-conventions.md#document-ids). Every section ends with a
**Check:** line, a condition a reviewer or an agent can verify in the repository. Examples
are trimmed excerpts that start with a comment naming their source file; counter-examples
are marked `Avoid` and are hypothetical.

## Transport

### BS-01 Secure transport defaults

HTTP services enable security headers, explicit CORS, rate limits, and secure cookie
attributes. Every route declares its access level, which carries its rate-limit tier; a
route that declares none takes the service's most restrictive level, so a new route is never
unlimited by accident; a route is unlimited only when it explicitly declares the exempt
level. Tiers count by the narrowest identity known at each point: the gateway meters
anonymous traffic by client IP (public routes and requests whose API key failed) and keyed
traffic by the tenant its API key names; each service behind the gateway meters public
traffic by client IP, the authenticated subject once a token is verified, and the account
named in the request on credential routes. Tier values come from configuration, never
literal numbers in code. Behind a proxy, the service trusts only the proxy's addresses, so
limits count real clients. Each service registers the shared access plugin from
`@salamandradevs/http` with its own levels: the gateway's `keyed` (the default), `public`,
and `exempt`, and auth's `tenant` (the default, which also resolves the gateway-asserted
tenant), `public`, and `exempt`. Each route declares its level in `config.access`, and the
plugin adds the matching tier hooks, so no route lists them by hand ([GP-06][gp-06]).

```typescript
// services/auth/src/api/routes/v1/session/routes.ts
config: { access: 'tenant' },
preHandler: accountRateLimitHooks(fastify, 'username'),

// services/auth/src/api/routes/health/routes.ts
config: { access: 'exempt' },
```

An unknown access level stops startup with a classified `CONFIG_ERROR` ([GP-08][gp-08]),
and an exceeded limit answers a classified 429 with a `retry-after` header
([BS-04][bs-04]). The refresh cookie is `__Host-` prefixed with `secure`, `httpOnly`, and
`sameSite`.

```typescript
// Avoid: a tier listed by hand, a limit fixed in code, and a proxy trusted for any caller.
fastify.get('/', { onRequest: [fastify.publicRateLimit] }, readCurrentSession);
config: { rateLimit: { max: 5, timeWindow: '1 minute' } },
Fastify({ trustProxy: true });
```

Applies: [GP-25][gp-25]; [GP-10][gp-10]; [GP-14][gp-14].

**Check:** every route declares `config.access`, and its tier hooks come from the shared
access plugin; a missing declaration takes the service's most restrictive level (`keyed` at
the gateway, `tenant` in auth) and an unknown one stops startup; no route lists tier hooks
by hand or declares limit values in code; credential routes add a per-account limit;
`trustProxy` is never `true`.

## Operations

### BS-02 Liveness and readiness

A service exposes a liveness check (the process responds) and a readiness check (its
required backing services are reachable), and the container definition uses them. Without
readiness, traffic reaches an instance that cannot serve it.

```typescript
// services/auth/src/api/routes/health/controller.ts
const checks: HealthResponse['checks'] = { database: 'ok' };

try {
  await request.server.pingDatabase();
} catch {
  checks.database = 'down';
}

const healthy: boolean = checks.database === 'ok';
const response: HealthResponse = {
  service: 'auth',
  status: healthy ? 'ok' : 'degraded',
  timestamp: new Date().toISOString(),
  checks
};

void reply.code(healthy ? 200 : 503).send(response);
```

```dockerfile
# services/auth/Dockerfile
HEALTHCHECK --interval=30s --timeout=5s --start-period=20s --retries=3 \
  CMD node -e "fetch('http://127.0.0.1:3001/auth/health').then(r=>process.exit(r.ok?0:1)).catch(()=>process.exit(1))"
```

```yaml
# Avoid: a container definition with no health check, so a broken instance stays in
# rotation until someone notices.
services:
  auth:
    image: ghcr.io/salamandradevs/auth:<sha>
```

Applies: [GP-15][gp-15]; [GP-03][gp-03].

**Check:** a readiness endpoint exists and the Dockerfile or compose file declares a
`HEALTHCHECK` or `healthcheck`.

### BS-03 Request correlation

Every request carries a correlation id that is accepted from the caller in the
`x-request-id` header when present, attached to every log line, and bound into the
execution context for downstream code. Fastify fills `request.id` from that header
through the `requestIdHeader` option, and the execution-context plugin copies it into
`ExecutionContext.request.requestId`.

```typescript
// http/src/plugins/execution-context.ts
const executionContext: ExecutionContext = {
  authenticated: { actorId: request.sessionGrant.actorId, /* ... */ },
  request: { requestId: request.id }
};

options.executionCtx.run(executionContext, done);
```

```typescript
// Avoid: a call to a platform peer that drops the correlation id.
await fetch(`${authUrl}/auth/v1/users/${recordId}`);
```

Outbound calls go through the shared client `makeApiRequest` from `@salamandradevs/http`,
and whether the id is forwarded depends on who is called:

- **Platform peer** (another platform service): pass the service's execution context
  provider as the `executionCtx` option; the request id bound to the current execution
  context is sent as `x-request-id`.
- **Third party** (an OAuth provider or any other external API): omit `executionCtx`,
  which is the default, so the platform's id never leaves the platform.

```typescript
// Prefer: forward the correlation id to a platform peer and branch on the result.
const result: ApiResponse<UserView> = await makeApiRequest(
  authUrl,
  `/auth/v1/users/${recordId}`,
  { method: 'GET' },
  { executionCtx, responseSchema: userViewSchema }
);
```

Applies: [GP-18][gp-18]; [DP-09][dp-09].

**Check:** the Fastify instance sets `requestIdHeader: 'x-request-id'`, and outbound calls
to platform peers forward `x-request-id`.

### BS-04 Problem responses

Transport maps every `ErrorName` to an RFC 9457 problem response with a stable problem
`type` URI. Each URI is a slug resolved against one base built from the configured API
origin, so no host is written in code.

```typescript
// services/auth/src/api/plugins/index.ts
problemTypeBase: new URL('/problems/', options.config.publicUrls.api)

// http/src/plugins/errors.ts
} else if (error.name === 'RESOURCE_NOT_FOUND') {
  status = 404;
  slug = 'resource-not-found';
// ...
type: new URL(slug, options.problemTypeBase).toString(),
```

```typescript
// Avoid: a problem type with a host fixed in code.
type = 'https://api.example.com/problems/resource-not-found';
```

Applies: [GP-20][gp-20]; [GP-10][gp-10].

**Check:** every problem `type` URI is resolved against one base built from configuration,
and no source file contains a problem-type host.

## Route hooks

How RESTful API services compose Fastify route hooks: where shared hooks live, when a
route group may define its own, and how route-local hooks stay typed without assertions.
The hook arrays are chains of responsibility ([DP-06][dp-06]).

### BS-05 Shared hooks

- Cross-cutting or reusable route hooks must be published as Fastify plugin decorations.
  This includes authentication, execution-context binding, rate/tenant/security hooks, and
  common authorization hooks. Do not export free-floating helper functions from shared hook
  modules and pass them directly as Fastify lifecycle hooks.
- A plugin calls `fastify.addHook` for a request lifecycle hook only in three cases; every
  other request hook is a decoration that routes compose:
  - **Route setup**: `onRoute` hooks that act on each route definition, such as the
    shared access plugin, which adds a route's tier hooks from its `config.access`.
    Prefer building from a declaration over checking what a route lists
    ([GP-06][gp-06]).
  - **Invariants for every request**: behavior no route may omit, such as the baseline
    execution context and record cursor serialization.
  - **Routes owned by a third-party plugin**: routes that take no hook list, such as the
    OpenAPI UI assets that `@fastify/static` serves; the hook goes on their scope.
- A route declares `config.access` and never lists tier hooks (`verifyApiKey`,
  `tenantRateLimit`, `resolveTenant`, `publicRateLimit`, `exemptRateLimit`) by hand; the
  access plugin adds them. The OpenAPI document and UI routes, registered before the access
  plugin, are the exception and declare their public tier themselves.
- Every hook signals Fastify on every path: it returns a promise, or it takes `done` and
  calls it. A sync hook that does neither leaves the request pending once it passes,
  because Fastify waits for a signal that never comes. Use `done` only when the hook must
  continue the chain inside `executionCtx.run`, as `bindExecutionContext` does; otherwise
  return a promise.
- Use `api/routes/v1/hooks/` as the preferred source for shared v1 hook composition. These
  files should compose decorated Fastify hooks into ordered arrays for shared route
  policies.
- A shared composer may take parameters when it builds a hook from a plugin decoration,
  such as `fastify.rateLimitHook(policy)`. Each call creates a new hook instance, which is
  how a configured policy gets its own state per route. The parameters configure the
  decorated hook; they never replace it with a free-floating function.
- Declare a decorated lifecycle hook in the `FastifyInstance` augmentation with Fastify's
  hook handler type for its lifecycle (`onRequestHookHandler`, `preHandlerHookHandler`). A
  guard that only reads the request keeps `(request: FastifyRequest) => Promise<void>`. The
  rule behind it is [CS-09][cs-09].

```ts
// api/routes/v1/hooks/authenticate.ts
export function protectionHooks(fastify: FastifyInstance): PreHandlerHooks {
  return [
    fastify.authenticateRequest,
    fastify.requireSessionTenant,
    fastify.authenticatedRateLimit,
    fastify.bindExecutionContext
  ];
}

// api/routes/v1/hooks/rate-limit.ts
export function accountRateLimitHooks(
  fastify: FastifyInstance,
  field: 'username' | 'email'
): PreHandlerHooks {
  // Plus `:<account>` when the body carries the field.
  const accountKey: RateLimitKeyGenerator = (request: FastifyRequest): string =>
    `credential:${field}:${request.ip}:${request.tenantId}`;

  return [fastify.rateLimitHook(fastify.config.http.rateLimit.credential, accountKey)];
}
```

Applies: [DP-06][dp-06]; [GP-02][gp-02].

**Check:** no shared hook module exports a free function that a route passes directly as a
lifecycle hook; composers in `api/routes/v1/hooks/` return arrays of `fastify.*`
decorations; every request-lifecycle `addHook` call falls in one of the three cases; every
hook returns a promise or calls `done` on every path.

### BS-06 Route-local hooks

- In `api/routes/v1/[slug]/`, add a local `hooks.ts` only when the route needs
  slug-specific hook composition or highly local route policy. Local hook files may compose
  shared v1 hooks with decorated Fastify hooks, and may define private route-local hooks
  only when the policy is not shared outside that route group.

```ts
// api/routes/v1/users/hooks.ts
async function authorizeOwnerTarget(
  request: FastifyRequest<{ Params: RecordParams }>
): Promise<void> {
  // Route-local policy that is not shared by other route groups.
}

export function userDeleteProtectionHooks(
  fastify: FastifyInstance
): PreHandlerHooks<{ Params: RecordParams }> {
  return [...userManagerProtectionHooks(fastify), authorizeOwnerTarget];
}
```

- When a local route policy becomes useful outside one route group, promote it to a
  Fastify plugin decoration and compose it through `api/routes/v1/hooks/` instead of
  importing it as a shared helper.

Applies: [DP-06][dp-06].

**Check:** every hook defined in a route-local `hooks.ts` is used only by its own route
group.

### BS-07 Controllers

- Controllers must assume declared hooks already established route preconditions. Do not
  repeat authentication, execution-context, tenant, or common authorization checks in
  controllers unless the controller is handling a distinct runtime state that hooks cannot
  establish.

Applies: [DP-06][dp-06].

**Check:** no controller re-checks authentication, execution context, tenant, or roles that
its route's hooks already establish.

### BS-08 Typed route-local hooks

- A route-local hook that needs typed access to route-specific request parts (`params`,
  `body`, `querystring`, `headers`) is typed through a route def type, never through
  `FastifyRequest` augmentation and never through assertions. Augmentation is reserved for
  route-invariant decorations such as `sessionGrant` or cursor codecs.
- Type the hook parameter as `FastifyRequest<TRouteDef>`, compose the hook array through
  the shared `PreHandlerHooks<TRouteDef>` helper from `@salamandradevs/http`, and
  reuse the same route def at route registration and in the controller so the request
  contract has one source of truth. Define `TRouteDef` in `api/routes/v1/[slug]/types.ts`.
- Keep shared, route-invariant composers on the default `PreHandlerHooks` generic and put
  the specialization on the route-local composer; a default-generic hook composes into a
  specialized array, never the reverse.
- Clue: if a hook needs asserting `request.params`, `body`, or `query` (`as ...`) to
  typecheck, the route def approach was not applied; introduce a route def and thread it
  through the composer instead of asserting.

```ts
// http/src/hooks/types.ts
export type PreHandlerHooks<
  TRouteDef extends RouteGenericInterface = RouteGenericInterface
> = preHandlerHookHandler<
  RawServerDefault,
  RawRequestDefaultExpression,
  RawReplyDefaultExpression,
  TRouteDef
>[];

// api/routes/v1/users/hooks.ts
function authorizeUserUpdate(request: FastifyRequest<UpdateUserRequest>): void {
  const targetRecordId: string = request.params.recordId; // inferred, no assertion
}

export function userUpdateProtectionHooks(
  fastify: FastifyInstance
): PreHandlerHooks<UpdateUserRequest> {
  return [...protectionHooks(fastify), authorizeUserUpdate];
}
```

Applies: [DP-06][dp-06]; [GP-04][gp-04].

**Check:** no hook or controller asserts `request.params`, `body`, or `query` with `as`;
route-specific request parts are typed through a route def in the slug's `types.ts`.

## API documents

How a service's generated OpenAPI document describes its routes as callers meet them
through the gateway.

### BS-09 OpenAPI documents

`@fastify/swagger` builds a service's document from its plugin options and its registered
routes. The service keeps that document right by how it registers routes and options, not
by checking the generated document:

- **Docs-only keys**: `operationId`, `tags`, `summary`, `description`, `security`,
  `deprecated`, `hide`, and `externalDocs` in a route `schema` are read only by
  `@fastify/swagger`; Fastify ignores them at runtime. They describe the route to callers
  and enforce nothing; route hooks ([BS-05](#bs-05-shared-hooks)) enforce access. `body`,
  `querystring`, `params`, `headers`, and `response` are the only keys Fastify validates or
  serializes with.
- **Paths**: every documented route sits under `http.apiPrefix`. `api.ts` registers
  `apiRoutes` with the prefix, and a plugin route builds its path from the prefix option.
  The gateway's `upstreams[].prefix` equals the service's `http.apiPrefix`, because the
  gateway forwards only that prefix to it.
- **Security schemes**: a service declares `apiKey` and `bearerAuth`
  ([Naming Conventions][naming-apis]). Every operation the gateway forwards behind a key
  lists `apiKey` in each `security` alternative (`[{ apiKey: [] }]`,
  `[{ apiKey: [], bearerAuth: [] }]`); an operation in the gateway's `upstreams[].public`
  does not. The service documents the key but never checks it; the gateway verifies it.
- **Servers**: a service sets no `servers`, at the root, on a path, or on an operation;
  callers reach every path through the platform origin.
- **Tenant header**: `x-tenant-id` is never declared in a route `headers` schema; the
  gateway strips it, so the document would require a header no caller can send.
- **Docs routes**: the document and UI routes are hidden (`schema: { hide: true }`), so the
  document lists only the API. The document and UI paths (`/openapi.json`, `/docs`,
  `/docs/*`) are `GET` entries of the gateway's `upstreams[].public`, so the UI loads
  without a key.

```typescript
// services/auth/src/api/api.ts
await api.register(apiRoutes, {
  prefix: options.config.http.apiPrefix
  // ...
});

// services/auth/src/api/plugins/openapi.ts
openapi: {
  openapi: '3.1.0',
  info: { title: options.config.title, version: options.config.version },
  components: {
    securitySchemes: {
      apiKey: { type: 'apiKey', in: 'header', name: 'x-api-key' },
      bearerAuth: { type: 'http', scheme: 'bearer', bearerFormat: 'JWT' }
    }
  }
}

// services/auth/src/api/routes/v1/users/routes.ts
security: [{ apiKey: [], bearerAuth: [] }],
```

```typescript
// Avoid: a private location, and a keyed operation documented without the key.
openapi: { servers: [{ url: 'http://auth:3001' }] }
security: [{ bearerAuth: [] }],
```

Applies: [GP-04][gp-04]; [GP-25][gp-25].

**Check:** no service's swagger options set `servers`; every operation lists `apiKey` in
each `security` alternative unless its route is in the gateway's `upstreams[].public`;
every visible route is registered under `http.apiPrefix`; no route `headers` schema names
`x-tenant-id`; each gateway `upstreams[].prefix` equals that upstream's `http.apiPrefix`.

## References

- Nottingham, Mark, Erik Wilde, and Sanjay Dalal.
  [RFC 9457: Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457). IETF,
  2023.

[bs-04]: #bs-04-problem-responses
[cs-09]: ./code-style.md#cs-09-published-library-types
[dp-06]: ../architecture/design-patterns.md#dp-06-chain-of-responsibility
[dp-09]: ../architecture/design-patterns.md#dp-09-ambient-context
[gp]: ../architecture/development-good-practices.md
[gp-02]: ../architecture/development-good-practices.md#gp-02-layered-service-structure
[gp-03]: ../architecture/development-good-practices.md#gp-03-contracts-composition-root-wiring-and-configured-backends
[gp-04]: ../architecture/development-good-practices.md#gp-04-schemas-as-the-single-source-of-truth
[gp-06]: ../architecture/development-good-practices.md#gp-06-declarations-over-code-checks
[gp-08]: ../architecture/development-good-practices.md#gp-08-validated-configuration-fail-fast
[gp-10]: ../architecture/development-good-practices.md#gp-10-configuration-varies-per-deployment-not-per-build
[gp-14]: ../architecture/development-good-practices.md#gp-14-stateless-processes
[gp-15]: ../architecture/development-good-practices.md#gp-15-disposability-fast-start-graceful-stop
[gp-18]: ../architecture/development-good-practices.md#gp-18-logs-as-an-event-stream
[gp-20]: ../architecture/development-good-practices.md#gp-20-classified-errors
[gp-25]: ../architecture/development-good-practices.md#gp-25-secure-by-default-and-least-privilege
[naming-apis]: ./naming-conventions.md#apis
