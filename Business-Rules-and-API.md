# Reglas de negocio y API

Errores de validación: 400 `{ message: "Errores de validación", errors: issues }` (Zod, `path` por campo). Rutas protegidas con JWT salvo `/api/auth/*` y `/api/health*`.

## Auth
- Correo normalizado (trim, minúsculas) al registrar e iniciar sesión. Duplicado → 409 `El correo ya está registrado`. Login incorrecto → 401 `Correo o contraseña incorrectos`.
- La respuesta nunca incluye el hash de contraseña.

## Ventas
- `price` es sin IVA. `subtotal = Σ price × qty`, `tax = 16 %`, `total = subtotal + tax`, en centavos enteros (`sale.totals.ts`). Ventas históricas no se recalculan.
- Alta en transacción con reintento (`withRetry`, P2034/P2002): stock descontado con `updateMany { stock >= qty }`; ticket consecutivo desde `Counter` (sin huecos). Errores: 404 `Producto X no encontrado`, 409 `El producto X está inactivo`, 409 `Stock insuficiente para N. Disponible: n`.
- `clientId` opcional; cliente inexistente → 404 `Cliente no encontrado`; cliente dado de baja → 409 `El cliente está dado de baja`. Cada renglón guarda `unitPrice` y `unitCost` del momento.
- `paymentMethod`: `CASH` | `CARD`.

## Productos
- Código único: alta repetida → 409 `Ya existe un producto con el código X`, sin tocar stock ni precio. Entradas de stock: `POST /products/:id/stock { quantity ≥ 1 entero, reason? }` (incremento atómico).
- `cost` obligatorio al crear; `margin` y `marginPct` en las respuestas. `minStock` por producto (default 5): bajo stock = `stock ≤ minStock`.
- `DELETE /:id` = baja lógica; `PATCH /:id/activate` reactiva (id no ObjectId → 400 `ID inválido`).

## Clientes
- Correo opcional, único sin distinguir mayúsculas (índice parcial): 409 `Ya existe un cliente con ese correo`.
- `DELETE /:id` = baja lógica (204); `PATCH /:id/activate` (200); `GET /clients?includeInactive=true` muestra inactivos. Documentos sin `isActive` cuentan como activos. `GET /clients/:id/sales` historial.
- `:id` que no es ObjectId → 400 `ID inválido` en todas las rutas con id.

## Gastos
- `paymentMethod` del catálogo de ventas: `CASH` | `CARD` | `TRANSFER` (migración en [Deploy-Notes](Deploy-Notes)).
- `GET /expenses/kpis` acepta el mismo rango que los KPIs y devuelve `totalByPaymentMethod` con los tres métodos.

## KPIs
- Día y mes en `BUSINESS_TIMEZONE`, con DST (dos pasadas con `Intl`, sin librerías).
- `?from=AAAA-MM-DD&to=AAAA-MM-DD` (ambos, ≤ 366 días, inclusivo). Sin query: mes en curso. Errores por campo: formato, `Indica fecha inicial y final`, `La fecha inicial no puede ser posterior a la final`, `El rango máximo es de 366 días`.
- Respuesta `{ period, previousPeriod, current, previous, change }`. Periodo anterior: mismos días inmediatamente antes; mes completo → mes anterior. `change` en % por campo (`null` sin base). `top-products` no lleva `change`. `summary.todayRevenue/todaySalesCount` siempre son hoy.
- Pendiente: presets `TODAY`/`MONTH` (#120), orden de clientes (#121), catálogo de etiquetas (#122), agregación en Mongo (#88).

## Salud
- `GET /api/health` vivo. `GET /api/health/ready` 200/503 según ping a Mongo. Para sondas (#17) usar periodo ≥ 5 s.
