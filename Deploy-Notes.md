# Notas de despliegue

Pasos manuales por entorno (dev, staging, prod), con respaldo previo (#100). Todos son idempotentes.

## Variables nuevas
- `BUSINESS_TIMEZONE=America/Mexico_City` (#74). Obligatoria: la API falla al arrancar sin ella. Pendiente en Dockerfile/k8s (#17).

## Base de datos
1. `npx prisma db push` tras cada cambio de `schema.prisma`. No borra índices que no conoce.
2. Correos de usuarios en minúsculas (#76):
   `db.User.updateMany({}, [{ $set: { email: { $toLower: { $trim: { input: "$email" } } } } }])`
   Antes, resolver cuentas que solo difieren en mayúsculas.
3. Correo de clientes opcional y único (#75):
   `db.Client.updateMany({ email: { $type: "string" } }, [{ $set: { email: { $toLower: { $trim: { input: "$email" } } } } }])`
   Deduplicar; si existe, `db.Client.dropIndex("Client_email_key")`; luego
   `db.Client.createIndex({ email: 1 }, { unique: true, partialFilterExpression: { email: { $type: "string" } } })`.
4. Método de pago de gastos a catálogo (#94): `npm run migrate:expense-payment-method -- --dry-run`, revisar, y sin `--dry-run` (opcional `--fallback=CASH`). Hasta migrar, leer gastos con texto libre falla. Corre desde un checkout con `DATABASE_URL`; la imagen Docker no incluye `prisma/`.
5. `Counter` (`_id: "ticket"`) se crea solo en la primera venta, a partir del número de ventas existentes.
6. `Product.minStock` (default 5), `Product.cost`, `SaleItem.unitCost`, `Client.isActive`: documentos previos leen `null` y se tratan como 5 / sin costo / activo. Sin backfill.

## Contratos que cambian
- `POST /products` exige `cost`; `POST /products/:id/stock` sustituye el alta con código repetido (409).
- KPIs devuelven `{ period, previousPeriod, current, previous, change }`; `month` es 1–12.
- `DELETE /clients/:id` es baja lógica; `PATCH /clients/:id/activate` reactiva.
- `GET /expenses/kpis/month` desaparece (usar `/expenses/kpis`).

## Promoción a producción
PR `stage → master` con título `chore(release): promote stage to master`. El ruleset `Protected` exige historia lineal: el owner decide entre quitar `required_linear_history` en `master` o promover con rebase.
