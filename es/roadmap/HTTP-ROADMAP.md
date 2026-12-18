---
title: Roadmap de la librería HTTP
lastUpdate: 2026-12-17
lang: es
category: planificacion
status: active
---

# Roadmap de la librería HTTP

Estado de las funcionalidades de `http/` (`@salamandradevs/http`). Las rutas en `refs` son
relativas a `http/`; los documentos de plan bajo `docs/plans/` son relativos a la raíz del
espacio de trabajo.

## Funcionalidades de HTTP

Transporte Fastify compartido: los plugins, los tipos de hook, los esquemas de transporte y
el cliente saliente que `auth` y `gateway` registran y consumen. HTTP-003 a HTTP-006
salieron del paquete: los plugins de autenticación, de contexto de ejecución y de códec de
cursor a `@salamandradevs/core/http` (CORE-013 a CORE-015), y los hooks de autorización a
cada servicio (AUTH-035, GATEWAY-017). (refs: `docs/plans/261217-core-http-plan.md`)

- [implementado] HTTP-001 Plugin de errores (`http-errors`): mapea los nombres de
  `CustomError` a respuestas de problema RFC 9457 para que cada límite reporte un cuerpo
  estable y documentado. (refs: `src/plugins/errors.ts`, `src/schemas/problems.ts`,
  `docs/plans/261112-http-package-plan.md`)
- [implementado] HTTP-002 Plugin de seguridad (`http-security`): valores seguros de
  transporte por defecto, cabeceras de seguridad y CORS; los límites de tasa pasaron a
  HTTP-011. (refs: `src/plugins/security.ts`, `docs/plans/261112-http-package-plan.md`)
- [implementado] HTTP-007 Esquemas de transporte: `problemDetailsSchema`,
  `problemResponses` y `rateLimitPolicySchema`, con sus tipos inferidos; los esquemas de
  paginación y de parámetros de registro pasaron a CORE-013. (refs: `src/schemas/`,
  `docs/plans/261112-http-package-plan.md`)
- [implementado] HTTP-008 Tipos de arreglo de hooks: `PreHandlerHooks` y `OnRequestHooks`,
  que los compositores de servicio especializan en sus cadenas de ruta. (refs: `src/hooks/`,
  `docs/plans/261112-http-package-plan.md`)
- [implementado] HTTP-009 Cliente saliente `makeApiRequest`: el helper de fetch compartido
  para llamadas de servicio a servicio, que reenvía el id de petición enlazado como
  `x-request-id` cuando quien llama pasa su proveedor `executionCtx`, y parsea las
  respuestas de problema contra `problemDetailsSchema`.
  Trasladado aquí desde `tools` (antes TOOLS-002). (refs: `src/client/`,
  `docs/plans/261112-http-package-plan.md`)
- [propuesto] HTTP-010 Suite de pruebas en la costura de contrato: el paquete se publica
  actualmente sin pruebas (decisión 14), de modo que los plugins de transporte, los
  esquemas y el cliente se ejercitan solo a través de sus consumidores. Añadir una suite de
  pruebas del paquete cuando aterrice la estrategia de pruebas de la plataforma. (refs:
  `docs/plans/261029-tests-suite-plan.md`, `docs/plans/261112-http-package-plan.md`)
- [implementado] HTTP-011 Plugin de límite de tasa (`http-rate-limit`): publica
  `rateLimitHook`, `publicRateLimit` y `exemptRateLimit`, con contadores en el
  `options.store` inyectado (en memoria por defecto, Redis cuando se comparte).
  `@fastify/rate-limit` queda en un scope privado, así que el `config.rateLimit` de una ruta
  no añade ningún limitador de la librería; el nivel de cada ruta sale de HTTP-012.
  Separado de HTTP-002. (refs: `src/plugins/rate-limit.ts`,
  `src/schemas/rate-limit.ts`)
- [implementado] HTTP-012 Plugin de acceso (`http-access`): cada ruta declara su nivel de
  acceso en `config.access`, y un hook `onRoute` pone primero en su `onRequest` los hooks de
  nivel de ese nivel. El servicio configura los hooks de cada nivel y el nivel de una ruta
  sin declaración, y declara los nombres de sus niveles ampliando `RouteAccessLevels`.
  Trasladado desde el plugin de acceso propio del gateway. (refs: `src/plugins/access.ts`,
  `docs/plans/261130-gateway-route-access-plan.md`)
