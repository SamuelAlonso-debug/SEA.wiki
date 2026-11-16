# Estrategia de pruebas

## Por criticidad (label de la issue)
| Criticidad | Qué cubre | Tests exigidos |
|---|---|---|
| baja | estilos, textos, config | ninguno |
| media | CRUD simple, UI con estado | integración si cambia el contrato |
| alta | lógica de negocio, cálculos, validación | unit + integración |
| crítica | dinero, stock, auth, permisos, datos personales | unit + integración + E2E |

## API (`apps/api`, vitest)
- Unit: `src/**/*.test.ts`, sin base de datos. `npm run test:unit`.
- Integración: `test/integration/*.test.ts` contra Mongo real en memoria. `npm run test:integration`.
  - `startMongo()` (`test/integration/mongo.ts`) levanta un replica set con `mongodb-memory-server-core`, corre `prisma db push` y devuelve `{ app, prisma, reset, stop }`.
  - `globalSetup` descarga el binario de Mongo una sola vez antes de lanzar los workers.
  - `reset()` borra hijos antes que padres. Índices que `db push` no crea (parcial de `Client.email`) se crean en el test con `$runCommandRaw`.
  - `vitest.config.ts` fija `JWT_SECRET`, `TZ=UTC` y `BUSINESS_TIMEZONE`.
- Concurrencia: `Promise.all` de peticiones simultáneas y aserción sobre los códigos ordenados (`[201, 409]`).
- Cada caso de la tabla "Contrato y errores" de la issue se verifica con `path` y `message` exactos.

## Web (`apps/web`)
- Sin runner de tests. Gate: `tsc --noEmit`, `npm run lint`, `npm run build` y prueba manual (captura o GIF en la PR).
- Las reglas de validación del cliente copian las de la API (comentario que lo indique).

## CI
- `CI`: PR guard, API (build, unit, integración, audit), Web (lint, build, audit), Docker build, E2E, secret scan, dependency review.
- Una PR que depende de otra se prueba contra la rama de la que depende; antes del merge se rebasa sobre `stage` y CI vuelve a correr completo.
