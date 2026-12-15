---
title: Construir servicios
lastUpdate: 2026-12-04
lang: es
category: guia
status: published
---

## Propósito

Reglas de la casa para construir servicios Fastify en la plataforma de Salamandra Devs: cómo
un servicio aplica las [Buenas prácticas de desarrollo][gp] (`GP`) generales a su capa de
transporte, hooks de ruta, endpoints de salud, correlación de peticiones, respuestas de
error y documentos OpenAPI. Estas reglas aplican a cada contribuyente, humano o agente, que
trabaje en `services/` o en un paquete que entregue plugins de Fastify.

Cada regla nombra la práctica GP o el patrón DP que aplica. Esa práctica o patrón enuncia el
principio de toda la plataforma; la regla BS enuncia cómo un servicio Fastify lo cumple.
Cuando ambos parezcan discrepar, la práctica o el patrón gana y la regla BS se corrige.

BS-05 a BS-08 eran CS-09 a CS-12 en [Estilo de código](./estilo-codigo.md) hasta el
2026-11-13. CS-09 nombra ahora otra regla, así que una cita de CS-09 a CS-12 hecha antes
del 2026-11-23 significa BS-05 a BS-08.

Cada sección de regla lleva un ID estable (`BS-NN`) para su citación; los IDs siguen
[IDs de documento](./convenciones-nombres.md#ids-de-documento). Cada sección termina con una
línea **Comprobación:**, una condición que quien revisa o un agente puede verificar en el
repositorio. Los ejemplos son extractos recortados que comienzan con un comentario que nombra
su archivo fuente; los contraejemplos se marcan con `Evitar` y son hipotéticos.

## Transporte

### BS-01 Valores seguros de transporte por defecto

Los servicios HTTP habilitan headers de seguridad, CORS explícito, límites de tasa y
atributos de cookie seguros. Cada ruta declara su nivel de acceso, que lleva su nivel de
límite de tasa; una ruta que no declara ninguno toma el nivel más restrictivo del servicio,
de modo que una ruta nueva nunca queda sin límite por accidente; una ruta queda sin límite
solo cuando declara explícitamente el nivel exento. Los niveles cuentan por la identidad más
estrecha conocida en cada punto: el gateway mide el tráfico anónimo por IP del cliente
(rutas públicas y peticiones cuya API key falló) y el tráfico con clave por el tenant que
nombra su API key; cada servicio detrás del gateway mide el tráfico público por IP del
cliente, el subject autenticado una vez verificado un token, y la cuenta nombrada en la
petición en las rutas de credenciales. Los valores de los niveles provienen de la
configuración, nunca de números literales en el código. Detrás de un proxy, el servicio
confía solo en las direcciones del proxy, de modo que los límites cuentan clientes reales.
Cada servicio registra el plugin de acceso compartido de `@salamandradevs/http` con sus
propios niveles: los del gateway, `keyed` (el valor por defecto), `public` y `exempt`, y los
de auth, `tenant` (el valor por defecto, que además resuelve el tenant que afirma el
gateway), `public` y `exempt`. Cada ruta declara su nivel en `config.access`, y el plugin
añade los hooks de nivel correspondientes, de modo que ninguna ruta los lista a mano
([GP-06][gp-06]).

```typescript
// services/auth/src/api/routes/v1/session/routes.ts
config: { access: 'tenant' },
preHandler: accountRateLimitHooks(fastify, 'username'),

// services/auth/src/api/routes/health/routes.ts
config: { access: 'exempt' },
```

Un nivel de acceso desconocido detiene el arranque con un `CONFIG_ERROR` clasificado
([GP-08][gp-08]), y un límite excedido responde con un 429 clasificado con un header
`retry-after` ([BS-04][bs-04]). La cookie de refresco lleva el prefijo `__Host-` con
`secure`, `httpOnly` y `sameSite`.

```typescript
// Evitar: un nivel listado a mano, un límite fijado en el código, y un proxy en el que se
// confía para cualquier llamador.
fastify.get('/', { onRequest: [fastify.publicRateLimit] }, readCurrentSession);
config: { rateLimit: { max: 5, timeWindow: '1 minute' } },
Fastify({ trustProxy: true });
```

Aplica: [GP-25][gp-25]; [GP-10][gp-10]; [GP-14][gp-14].

**Comprobación:** cada ruta declara `config.access`, y sus hooks de nivel salen del plugin
de acceso compartido; una declaración ausente toma el nivel más restrictivo del servicio
(`keyed` en el gateway, `tenant` en auth) y una desconocida detiene el arranque; ninguna
ruta lista hooks de nivel a mano ni declara valores de límite en el código; las rutas de
credenciales añaden un límite por cuenta; `trustProxy` nunca es `true`.

## Operaciones

### BS-02 Liveness y readiness

Un servicio expone una comprobación de liveness (el proceso responde) y una comprobación de
readiness (sus servicios de respaldo requeridos son alcanzables), y la definición del
contenedor las usa. Sin readiness, el tráfico alcanza una instancia que no puede servirlo.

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
# Evitar: una definición de contenedor sin comprobación de salud, de modo que una instancia
# rota permanece en rotación hasta que alguien lo nota.
services:
  auth:
    image: ghcr.io/salamandradevs/auth:<sha>
```

Aplica: [GP-15][gp-15]; [GP-03][gp-03].

**Comprobación:** existe un endpoint de readiness y el Dockerfile o el archivo compose
declara un `HEALTHCHECK` o `healthcheck`.

### BS-03 Correlación de peticiones

Cada petición lleva un id de correlación que se acepta de quien llama en el header
`x-request-id` cuando está presente, se adjunta a cada línea de log y se enlaza en el contexto
de ejecución para el código posterior. Fastify rellena `request.id` a partir de ese header
mediante la opción `requestIdHeader`, y el plugin de contexto de ejecución lo copia en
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
// Evitar: una llamada a otro servicio de la plataforma que descarta el id de correlación.
await fetch(`${authUrl}/auth/v1/users/${recordId}`);
```

Las llamadas salientes pasan por el cliente compartido `makeApiRequest` de
`@salamandradevs/http`, y que el id se reenvíe o no depende de a quién se llama:

- **Par de la plataforma** (otro servicio de la plataforma): pasar el proveedor de contexto
  de ejecución del servicio como la opción `executionCtx`; el id de petición enlazado al
  contexto de ejecución actual se envía como `x-request-id`.
- **Tercero** (un proveedor OAuth o cualquier otra API externa): omitir `executionCtx`, que
  es el valor por defecto, de modo que el id de la plataforma nunca sale de la plataforma.

```typescript
// Preferir: reenviar el id de correlación a un par de la plataforma y ramificar sobre el
// resultado.
const result: ApiResponse<UserView> = await makeApiRequest(
  authUrl,
  `/auth/v1/users/${recordId}`,
  { method: 'GET' },
  { executionCtx, responseSchema: userViewSchema }
);
```

Aplica: [GP-18][gp-18]; [DP-09][dp-09].

**Comprobación:** la instancia de Fastify establece `requestIdHeader: 'x-request-id'`, y las
llamadas salientes a otros servicios de la plataforma reenvían `x-request-id`.

### BS-04 Respuestas de problema

El transporte mapea cada `ErrorName` a una respuesta de problema RFC 9457 con una URI de
`type` de problema estable. Cada URI es un slug resuelto contra una única base construida a
partir del origen de API configurado, de modo que ningún host se escribe en el código.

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
// Evitar: un type de problema con un host fijado en el código.
type = 'https://api.example.com/problems/resource-not-found';
```

Aplica: [GP-20][gp-20]; [GP-10][gp-10].

**Comprobación:** cada URI de `type` de problema se resuelve contra una única base construida
a partir de la configuración, y ningún archivo fuente contiene un host de type de problema.

## Hooks de ruta

Cómo los servicios de API RESTful componen los hooks de ruta de Fastify: dónde viven los
hooks compartidos, cuándo un grupo de rutas puede definir los suyos, y cómo los hooks locales
de ruta permanecen tipados sin aserciones. Los arreglos de hooks son cadenas de
responsabilidad ([DP-06][dp-06]).

### BS-05 Hooks compartidos

- Los hooks de ruta transversales o reutilizables deben publicarse como decoraciones de plugin
  de Fastify. Esto incluye autenticación, enlace del contexto de ejecución, hooks de
  tasa/tenant/seguridad y hooks de autorización comunes. No exporte funciones helper sueltas
  desde los módulos de hooks compartidos ni las pase directamente como hooks de ciclo de vida
  de Fastify.
- Un plugin llama a `fastify.addHook` para un hook del ciclo de vida de la petición solo en
  tres casos; cualquier otro hook de petición es una decoración que las rutas componen:
  - **Preparación de rutas**: hooks `onRoute` que actúan sobre la definición de cada ruta,
    como el plugin de acceso compartido, que añade los hooks de nivel de una ruta a partir
    de su `config.access`. Prefiera construir a partir de una declaración antes que
    comprobar lo que lista una ruta ([GP-06][gp-06]).
  - **Invariantes de toda petición**: comportamiento que ninguna ruta puede omitir, como el
    contexto de ejecución base y la serialización del cursor de registros.
  - **Rutas de un plugin de terceros**: rutas que no aceptan una lista de hooks, como los
    recursos de la interfaz OpenAPI que sirve `@fastify/static`; el hook va en su ámbito.
- Una ruta declara `config.access` y nunca lista a mano los hooks de nivel (`verifyApiKey`,
  `tenantRateLimit`, `resolveTenant`, `publicRateLimit`, `exemptRateLimit`); los añade el
  plugin de acceso. Las rutas del documento y de la interfaz OpenAPI, registradas antes del
  plugin de acceso, son la excepción y declaran ellas mismas su nivel público.
- Todo hook avisa a Fastify en cada camino: devuelve una promesa, o recibe `done` y lo
  llama. Un hook síncrono que no hace ninguna de las dos deja la petición pendiente cuando
  la comprobación pasa, porque Fastify espera un aviso que nunca llega. Use `done` solo
  cuando el hook deba continuar la cadena dentro de `executionCtx.run`, como hace
  `bindExecutionContext`; en otro caso devuelva una promesa.
- Use `api/routes/v1/hooks/` como la fuente preferida para la composición de hooks compartidos
  de v1. Estos archivos deberían componer los hooks decorados de Fastify en arreglos ordenados
  para las políticas de ruta compartidas.
- Un compositor compartido puede recibir parámetros cuando construye un hook a partir de una
  decoración de plugin, como `fastify.rateLimitHook(policy)`. Cada llamada crea una nueva
  instancia del hook, que es como una política configurada obtiene su propio estado por ruta.
  Los parámetros configuran el hook decorado; nunca lo reemplazan por una función suelta.
- Declare un hook de ciclo de vida decorado en el aumento de `FastifyInstance` con el tipo
  de manejador de hook de Fastify para su ciclo de vida (`onRequestHookHandler`,
  `preHandlerHookHandler`). Un guard que solo lee la petición conserva
  `(request: FastifyRequest) => Promise<void>`. La regla de fondo es [CS-09][cs-09].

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
  // Más `:<cuenta>` cuando el cuerpo trae el campo.
  const accountKey: RateLimitKeyGenerator = (request: FastifyRequest): string =>
    `credential:${field}:${request.ip}:${request.tenantId}`;

  return [fastify.rateLimitHook(fastify.config.http.rateLimit.credential, accountKey)];
}
```

Aplica: [DP-06][dp-06]; [GP-02][gp-02].

**Comprobación:** ningún módulo de hooks compartidos exporta una función suelta que una ruta
pase directamente como hook de ciclo de vida; los compositores en `api/routes/v1/hooks/`
devuelven arreglos de decoraciones `fastify.*`; cada llamada a `addHook` del ciclo de vida
de la petición cae en uno de los tres casos; todo hook devuelve una promesa o llama a `done`
en cada camino.

### BS-06 Hooks locales de ruta

- En `api/routes/v1/[slug]/`, añada un `hooks.ts` local solo cuando la ruta necesite una
  composición de hooks específica del slug o una política de ruta muy local. Los archivos de
  hooks locales pueden componer hooks compartidos de v1 con hooks decorados de Fastify, y
  pueden definir hooks locales de ruta privados solo cuando la política no se comparte fuera de
  ese grupo de rutas.

```ts
// api/routes/v1/users/hooks.ts
async function authorizeOwnerTarget(
  request: FastifyRequest<{ Params: RecordParams }>
): Promise<void> {
  // Política local de ruta que no comparten otros grupos de rutas.
}

export function userDeleteProtectionHooks(
  fastify: FastifyInstance
): PreHandlerHooks<{ Params: RecordParams }> {
  return [...userManagerProtectionHooks(fastify), authorizeOwnerTarget];
}
```

- Cuando una política local de ruta se vuelve útil fuera de un grupo de rutas, promuévala a una
  decoración de plugin de Fastify y compóngala a través de `api/routes/v1/hooks/` en lugar de
  importarla como un helper compartido.

Aplica: [DP-06][dp-06].

**Comprobación:** cada hook definido en un `hooks.ts` local de ruta se usa solo por su propio
grupo de rutas.

### BS-07 Controladores

- Los controladores deben asumir que los hooks declarados ya establecieron las precondiciones
  de la ruta. No repita las comprobaciones de autenticación, contexto de ejecución, tenant o
  autorización común en los controladores, salvo que el controlador esté manejando un estado de
  ejecución distinto que los hooks no puedan establecer.

Aplica: [DP-06][dp-06].

**Comprobación:** ningún controlador vuelve a comprobar autenticación, contexto de ejecución,
tenant o roles que los hooks de su ruta ya establecen.

### BS-08 Hooks locales de ruta tipados

- Un hook local de ruta que necesita acceso tipado a partes de la petición específicas de la
  ruta (`params`, `body`, `querystring`, `headers`) se tipa mediante un tipo de definición de
  ruta, nunca mediante augmentación de `FastifyRequest` ni mediante aserciones. La augmentación
  se reserva para decoraciones invariantes de ruta como `sessionGrant` o los codecs de cursor.
- Tipe el parámetro del hook como `FastifyRequest<TRouteDef>`, componga el arreglo de hooks a
  través del helper compartido `PreHandlerHooks<TRouteDef>` de `@salamandradevs/http`, y
  reutilice la misma definición de ruta en el registro de la ruta y en el controlador para que
  el contrato de la petición tenga una sola fuente de verdad. Defina `TRouteDef` en
  `api/routes/v1/[slug]/types.ts`.
- Mantenga los compositores compartidos e invariantes de ruta sobre el genérico por defecto
  `PreHandlerHooks` y ponga la especialización en el compositor local de ruta; un hook de
  genérico por defecto compone dentro de un arreglo especializado, nunca al revés.
- Pista: si un hook necesita aserción de `request.params`, `body` o `query` (`as ...`) para
  tipar, el enfoque de definición de ruta no se aplicó; introduzca una definición de ruta y
  pásela por el compositor en lugar de aseverar.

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
  const targetRecordId: string = request.params.recordId; // inferido, sin aserción
}

export function userUpdateProtectionHooks(
  fastify: FastifyInstance
): PreHandlerHooks<UpdateUserRequest> {
  return [...protectionHooks(fastify), authorizeUserUpdate];
}
```

Aplica: [DP-06][dp-06]; [GP-04][gp-04].

**Comprobación:** ningún hook ni controlador asevera `request.params`, `body` o `query` con
`as`; las partes de la petición específicas de la ruta se tipan mediante una definición de
ruta en el `types.ts` del slug.

## Documentos de API

Cómo el documento OpenAPI generado de un servicio describe sus rutas tal como las
encuentra quien llama a través del gateway.

### BS-09 Documentos OpenAPI

`@fastify/swagger` construye el documento de un servicio a partir de las opciones de su
plugin y de sus rutas registradas. El servicio mantiene ese documento correcto por cómo
registra rutas y opciones, no comprobando el documento generado:

- **Claves solo de documentación**: `operationId`, `tags`, `summary`, `description`,
  `security`, `deprecated`, `hide` y `externalDocs` en el `schema` de una ruta solo las lee
  `@fastify/swagger`; Fastify las ignora en runtime. Describen la ruta a quien la llama y no
  imponen nada; los hooks de ruta ([BS-05](#bs-05-hooks-compartidos)) controlan el acceso.
  `body`, `querystring`, `params`, `headers` y `response` son las únicas claves con las que
  Fastify valida o serializa.
- **Rutas**: cada ruta documentada cuelga de `http.apiPrefix`. `api.ts` registra
  `apiRoutes` con el prefijo, y una ruta de plugin construye su ruta a partir de la opción
  de prefijo. El `upstreams[].prefix` del gateway es igual al `http.apiPrefix` del
  servicio, porque el gateway solo le reenvía ese prefijo.
- **Esquemas de seguridad**: un servicio declara `apiKey` y `bearerAuth`
  ([Convenciones de nombres][naming-apis]). Cada operación que el gateway reenvía tras una
  clave lista `apiKey` en cada alternativa de `security` (`[{ apiKey: [] }]`,
  `[{ apiKey: [], bearerAuth: [] }]`); una operación en `upstreams[].public` del gateway
  no. El servicio documenta la clave pero nunca la comprueba; el gateway la verifica.
- **Servers**: un servicio no establece `servers`, ni en la raíz, ni en una ruta, ni en
  una operación; quien llama alcanza cada ruta a través del origen de la plataforma.
- **Cabecera de tenant**: `x-tenant-id` nunca se declara en un esquema `headers` de ruta;
  el gateway la elimina, así que el documento exigiría una cabecera que nadie puede enviar.
- **Rutas de documentación**: las rutas del documento y de la UI están ocultas
  (`schema: { hide: true }`), así que el documento lista solo la API. La ruta del
  documento y de la UI (`/openapi.json`, `/docs`, `/docs/*`) son entradas `GET` de
  `upstreams[].public` del gateway, así que la UI carga sin clave.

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
// Evitar: una ubicación privada, y una operación con clave documentada sin la clave.
openapi: { servers: [{ url: 'http://auth:3001' }] }
security: [{ bearerAuth: [] }],
```

Aplica: [GP-04][gp-04]; [GP-25][gp-25].

**Comprobación:** las opciones de swagger de ningún servicio establecen `servers`; cada
operación lista `apiKey` en cada alternativa de `security` salvo que su ruta esté en
`upstreams[].public` del gateway; cada ruta visible se registra bajo `http.apiPrefix`; ningún esquema
`headers` de ruta nombra `x-tenant-id`; cada `upstreams[].prefix` del gateway es igual al
`http.apiPrefix` de ese servicio.

## Referencias

- Nottingham, Mark, Erik Wilde, y Sanjay Dalal.
  [RFC 9457: Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457). IETF,
  2023.

[bs-04]: #bs-04-respuestas-de-problema
[cs-09]: ./estilo-codigo.md#cs-09-tipos-publicados-de-librería
[dp-06]: ../arquitectura/patrones-diseno.md#dp-06-chain-of-responsibility
[dp-09]: ../arquitectura/patrones-diseno.md#dp-09-ambient-context
[gp]: ../arquitectura/buenas-practicas-desarrollo.md
[gp-02]: ../arquitectura/buenas-practicas-desarrollo.md#gp-02-estructura-de-servicio-en-capas
[gp-03]: ../arquitectura/buenas-practicas-desarrollo.md#gp-03-contratos-cableado-en-la-raíz-de-composición-y-backends-configurados
[gp-04]: ../arquitectura/buenas-practicas-desarrollo.md#gp-04-esquemas-como-única-fuente-de-verdad
[gp-06]: ../arquitectura/buenas-practicas-desarrollo.md#gp-06-declaraciones-en-lugar-de-comprobaciones-de-código
[gp-08]: ../arquitectura/buenas-practicas-desarrollo.md#gp-08-configuración-validada-fallo-rápido
[gp-10]: ../arquitectura/buenas-practicas-desarrollo.md#gp-10-la-configuración-varía-por-despliegue-no-por-build
[gp-14]: ../arquitectura/buenas-practicas-desarrollo.md#gp-14-procesos-sin-estado
[gp-15]: ../arquitectura/buenas-practicas-desarrollo.md#gp-15-descartabilidad-arranque-rápido-parada-ordenada
[gp-18]: ../arquitectura/buenas-practicas-desarrollo.md#gp-18-logs-como-flujo-de-eventos
[gp-20]: ../arquitectura/buenas-practicas-desarrollo.md#gp-20-errores-clasificados
[gp-25]: ../arquitectura/buenas-practicas-desarrollo.md#gp-25-seguro-por-defecto-y-mínimo-privilegio
[naming-apis]: ./convenciones-nombres.md#apis
