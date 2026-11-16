# Arranque local

## Requisitos
- Node 22 (`.nvmrc`). Windows sin Node en PATH: `fnm install 22 && fnm use 22`.
- MongoDB en replica set (Prisma lo exige para transacciones). Opciones: Atlas M0, o `mongodb-memory-server-core` como servidor efímero de desarrollo.

## Variables
`apps/api/.env`
```
DATABASE_URL="mongodb://127.0.0.1:27017/sea?replicaSet=rs0"
JWT_SECRET="cadena-larga-aleatoria"
PORT=4000
CORS_ORIGIN="http://localhost:3000"
BUSINESS_TIMEZONE="America/Mexico_City"
```
`BUSINESS_TIMEZONE` es obligatoria (IANA): sin ella la API no arranca. Define los límites de día y mes de los KPIs.

`apps/web/.env.local`
```
NEXT_PUBLIC_API_URL="http://localhost:4000/api"
```

## Comandos
```
cd apps/api && npm ci && npx prisma db push && npm run dev   # http://localhost:4000
cd apps/web && npm ci && npm run dev                         # http://localhost:3000
```
`prisma db push` crea los índices únicos (`User.email`, `Product.productCode`, `Sale.ticketNumber`). El índice parcial de `Client.email` se crea a mano: ver [Deploy-Notes](Deploy-Notes).

## Comprobaciones
- `GET /api/health` → `{ status: "ok" }` (vivo). `GET /api/health/ready` → 200 `{ status: "ready" }` o 503 `{ status: "unavailable" }` (ping a Mongo, 2 s).
- Tests: [Testing-Strategy](Testing-Strategy).
