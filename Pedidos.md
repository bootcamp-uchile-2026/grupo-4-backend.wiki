# Pedidos

Servicio encargado de consultar las compras, sus productos y los cambios de estado.

El cliente compra mediante [Checkout](Checkout) y consulta sus propios pedidos. ADMIN puede crear pedidos manuales y avanzar el estado de Confirmado a En preparación, En despacho y Entregado. El historial de compras agrupa pedidos y el historial de estados registra las transiciones de uno solo.

Todas las operaciones requieren un token JWT.

# Endpoints

- `GET /pedidos/{pedidoId}/estado` - Obtener el estado actual de un pedido
- `PATCH /pedidos/{pedidoId}/estado` - Cambiar el estado de un pedido
- `GET /pedidos/{pedidoId}/estado/historial` - Obtener el historial de estados de un pedido
- `POST /pedidos/{pedidoId}/estado/cancelar` - Cancelar un pedido
- `GET /pedidos` - Obtener pedidos
- `POST /pedidos` - Crear pedido (manual)
- `GET /pedidos/{id}` - Obtener pedido por ID
- `GET /pedidos/{pedidoId}/items` - Ítems de un pedido
- `POST /pedidos/{pedidoId}/items` - Crear un ítem en un pedido
- `PATCH /pedidos/{pedidoId}/items/{itemId}` - Actualizar un ítem de un pedido
- `DELETE /pedidos/{pedidoId}/items/{itemId}` - Eliminar un ítem de un pedido
- `GET /historial-pedidos` - Obtener mi historial de pedidos
- `GET /historial-pedidos/{id}` - Obtener un pedido específico del historial
- `GET /historial-pedidos/{pedidoId}/detalle` - Obtener el detalle de un pedido del historial

# Modelo

## EstadoPedidoResponseDto

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `pedidoId` | `number` | Sí | Identificador único del pedido |
| `estado` | `string` | Sí | Estado actual del pedido (Pendiente, Confirmado, En preparación, En despacho, Entregado, Cancelado) |
| `transicionesPermitidas` | `string[]` | Sí | Estados a los que el pedido puede pasar desde el estado actual |

## HistorialEstadoResponseDto

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `estadoAnterior` | `string` | Sí | Estado anterior (null en el registro de creación del pedido) (Pendiente, Confirmado, En preparación, En despacho, Entregado, Cancelado) |
| `estadoNuevo` | `string` | Sí | Estado nuevo (Pendiente, Confirmado, En preparación, En despacho, Entregado, Cancelado) |
| `usuarioId` | `object` | Sí | Usuario que realizó el cambio (null si lo hizo el sistema) |
| `comentario` | `object` | Sí | Comentario del cambio, si lo hubo |
| `fecha` | `string` | Sí | Fecha y hora del cambio |

## PedidoResponseDto

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `id` | `number` | Sí | Identificador único del pedido |
| `usuarioId` | `number` | Sí | Identificador del usuario que realizó el pedido |
| `items` | `PedidoItemResponseDto[]` | Sí | Productos incluidos en el pedido |
| `totalItems` | `number` | Sí | Cantidad total de productos incluidos en el pedido |
| `subtotal` | `number` | Sí | Subtotal de los productos (sin envío) |
| `costoEnvio` | `number` | Sí | Costo de envío cobrado |
| `totalPrice` | `number` | Sí | Precio total del pedido (productos + envío) |
| `direccionId` | `number` | Sí | Dirección de despacho del pedido |
| `metodoEntregaId` | `object` | Sí | Método de entrega elegido |
| `estado` | `string` | Sí | Estado actual del pedido (Pendiente, Confirmado, En preparación, En despacho, Entregado, Cancelado) |
| `fechaCreacion` | `string` | Sí | Fecha y hora en que se creó el pedido |

## PedidoItemResponseDto

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `id` | `number` | Sí | Identificador del ítem dentro del pedido |
| `productoId` | `number` | Sí | Identificador único del producto |
| `productoNombre` | `string` | Sí | Nombre del producto |
| `precioUnitario` | `number` | Sí | Precio unitario del producto al momento de realizar el pedido |
| `cantidad` | `number` | Sí | Cantidad de unidades del producto |
| `subtotal` | `number` | Sí | Subtotal correspondiente al producto |

## HistorialPedidosPaginadoResponseDto

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `data` | `HistorialPedidoResumenResponseDto[]` | Sí | Pedidos de la página actual |
| `page` | `number` | Sí | Página actual |
| `limit` | `number` | Sí | Pedidos por página |
| `total` | `number` | Sí | Total de pedidos que cumplen el filtro |
| `totalPages` | `number` | Sí | Total de páginas |

## HistorialPedidoResumenResponseDto

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `id` | `number` | Sí | Identificador único del pedido |
| `estado` | `string` | Sí | Estado actual del pedido (Pendiente, Confirmado, En preparación, En despacho, Entregado, Cancelado) |
| `fechaCreacion` | `string` | Sí | Fecha y hora en que se creó el pedido |
| `totalItems` | `number` | Sí | Cantidad total de productos del pedido |
| `totalPrice` | `number` | Sí | Precio total del pedido |

# DTOs

## ActualizarEstadoPedidoDto

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `estado` | `string` | Sí | Nuevo estado del pedido (Pendiente, Confirmado, En preparación, En despacho, Entregado, Cancelado) |
| `comentario` | `string` | No | Comentario opcional sobre el cambio de estado |

## CreatePedidoDto

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `usuarioId` | `number` | Sí | Identificador del usuario para quien se crea el pedido |
| `direccionId` | `number` | Sí | Dirección de despacho (debe pertenecer al usuario) |
| `metodoEntregaId` | `number` | Sí | Método de entrega elegido |
| `items` | `CreatePedidoItemDto[]` | Sí | Productos incluidos en el pedido |

## CreatePedidoItemDto

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `productoId` | `number` | Sí | Identificador único del producto |
| `cantidad` | `number` | Sí | Cantidad de unidades del producto |

## CreateDetallePedidoDto

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `productoId` | `number` | Sí | Identificador único del producto |
| `cantidad` | `number` | Sí | Cantidad de unidades del producto |

## UpdateDetallePedidoDto

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `cantidad` | `number` | Sí | Nueva cantidad de unidades del producto |

# Endpoints detallados

## GET /pedidos/{pedidoId}/estado

Devuelve el estado actual y los estados a los que puede pasar. Disponible para el dueño del pedido o un ADMIN.

### Path Parameters

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `pedidoId` | `number` | Sí | Identificador único del pedido |

### Response — 200 OK

```json
{
  "pedidoId": 2,
  "estado": "Confirmado",
  "transicionesPermitidas": [
    "En preparación",
    "Cancelado"
  ]
}
```

| Código | Motivo |
|---|---|
| 404 | Pedido no encontrado. |

## PATCH /pedidos/{pedidoId}/estado

Solo ADMIN. Respeta las transiciones válidas. Pendiente → Confirmado → En preparación → En despacho → Entregado. Se puede cancelar hasta antes del despacho.

### Path Parameters

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `pedidoId` | `number` | Sí | Identificador único del pedido |

### Request Body

```json
{
  "estado": "En preparación",
  "comentario": "Pedido recibido en bodega"
}
```

### Response — 200 OK

```json
{
  "pedidoId": 2,
  "estado": "En preparación",
  "transicionesPermitidas": [
    "En despacho",
    "Cancelado"
  ]
}
```

| Código | Motivo |
|---|---|
| 400 | Estado inválido. |
| 403 | Solo un ADMIN puede hacerlo. |
| 404 | Pedido no encontrado. |
| 409 | Transición no permitida. |

## GET /pedidos/{pedidoId}/estado/historial

Lista cronológica de los cambios de estado, con quién los hizo.

### Path Parameters

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `pedidoId` | `number` | Sí | Identificador único del pedido |

### Response — 200 OK

```json
[
  {
    "estadoAnterior": null,
    "estadoNuevo": "Pendiente",
    "usuarioId": 2,
    "comentario": "Pedido creado",
    "fecha": "2026-12-16T03:12:23.000Z"
  },
  {
    "estadoAnterior": "Pendiente",
    "estadoNuevo": "Confirmado",
    "usuarioId": 2,
    "comentario": "Pago aprobado",
    "fecha": "2026-12-16T03:12:23.000Z"
  }
]
```

| Código | Motivo |
|---|---|
| 404 | Pedido no encontrado. |

## POST /pedidos/{pedidoId}/estado/cancelar

El cliente puede cancelar su pedido si está Pendiente o Confirmado. ADMIN puede cancelarlo hasta antes del despacho. Devuelve el stock y deja el pago pendiente de reembolso.

### Path Parameters

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `pedidoId` | `number` | Sí | Identificador único del pedido |

### Response — 200 OK

```json
{
  "pedidoId": 3,
  "estado": "Cancelado",
  "transicionesPermitidas": []
}
```

| Código | Motivo |
|---|---|
| 404 | Pedido no encontrado. |
| 409 | El pedido ya no puede cancelarse. |

## GET /pedidos

Un cliente obtiene sus propios pedidos. Un ADMIN obtiene los de todos (opcionalmente filtrados por usuario o estado). Más recientes primero.

### Query Parameters

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `estado` | `string` | No | Filtra por estado del pedido (Pendiente, Confirmado, En preparación, En despacho, Entregado, Cancelado) |
| `usuarioId` | `number` | No | Filtra por usuario (solo ADMIN; para un cliente se ignora) |
| `page` | `number` | No | — |
| `limit` | `number` | No | — |

### Response — 200 OK

```json
[
  {
    "id": 3,
    "usuarioId": 2,
    "items": [
      {
        "id": 3,
        "productoId": 2,
        "productoNombre": "Queso",
        "precioUnitario": 4500,
        "cantidad": 5,
        "subtotal": 22500
      }
    ],
    "totalItems": 5,
    "subtotal": 22500,
    "costoEnvio": 3000,
    "totalPrice": 25500,
    "direccionId": 1,
    "metodoEntregaId": 1,
    "estado": "Cancelado",
    "fechaCreacion": "2026-12-16T03:12:23.000Z"
  },
  {
    "id": 2,
    "usuarioId": 2,
    "items": [
      {
        "id": 2,
        "productoId": 1,
        "productoNombre": "Mermelada de frutilla",
        "precioUnitario": 4500,
        "cantidad": 2,
        "subtotal": 9000
      }
    ],
    "totalItems": 2,
    "subtotal": 9000,
    "costoEnvio": 3000,
    "totalPrice": 12000,
    "direccionId": 1,
    "metodoEntregaId": 1,
    "estado": "Confirmado",
    "fechaCreacion": "2026-12-16T03:12:23.000Z"
  }
]
```

| Código | Motivo |
|---|---|
| 400 | Los parámetros de búsqueda no son válidos. |

## POST /pedidos

Solo ADMIN. Crea un pedido Pendiente para un usuario a partir de productos explícitos, sin carrito ni pago. Valida disponibilidad y descuenta stock. Las compras de clientes se realizan con POST /checkout.

### Request Body

```json
{
  "usuarioId": 1,
  "direccionId": 1,
  "metodoEntregaId": 1,
  "items": [
    {
      "productoId": 1,
      "cantidad": 2
    }
  ]
}
```

### Response — 201 Created

```json
{
  "id": 1,
  "usuarioId": 1,
  "items": [
    {
      "id": 10,
      "productoId": 2,
      "productoNombre": "Mermelada de frutilla",
      "precioUnitario": 5990,
      "cantidad": 2,
      "subtotal": 11980
    }
  ],
  "totalItems": 3,
  "subtotal": 32980,
  "costoEnvio": 3990,
  "totalPrice": 36970,
  "direccionId": 1,
  "metodoEntregaId": 1,
  "estado": "Pendiente",
  "fechaCreacion": "2026-08-28T15:30:00.000Z"
}
```

| Código | Motivo |
|---|---|
| 400 | Los datos del pedido no son válidos. |
| 403 | Solo un ADMIN puede hacerlo. |
| 404 | El usuario, la dirección, el método de entrega o algún producto no existe. |
| 409 | Algún producto no está disponible o no tiene stock suficiente. |
| 422 | El método de entrega no sirve para estos productos o comuna. |

## GET /pedidos/{id}

Obtiene un pedido mediante su identificador. Solo el dueño o un ADMIN.

### Path Parameters

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `id` | `number` | Sí | Identificador único del pedido |

### Response — 200 OK

```json
{
  "id": 2,
  "usuarioId": 2,
  "items": [
    {
      "id": 2,
      "productoId": 1,
      "productoNombre": "Mermelada de frutilla",
      "precioUnitario": 4500,
      "cantidad": 2,
      "subtotal": 9000
    }
  ],
  "totalItems": 2,
  "subtotal": 9000,
  "costoEnvio": 3000,
  "totalPrice": 12000,
  "direccionId": 1,
  "metodoEntregaId": 1,
  "estado": "Confirmado",
  "fechaCreacion": "2026-12-16T03:12:23.000Z"
}
```

| Código | Motivo |
|---|---|
| 400 | El ID del pedido no es válido. |
| 404 | Pedido no encontrado. |

## GET /pedidos/{pedidoId}/items

Obtiene la lista de ítems de un pedido. Solo el dueño del pedido o un ADMIN.

### Path Parameters

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `pedidoId` | `number` | Sí | Identificador único del pedido |

### Response — 200 OK

```json
[
  {
    "id": 2,
    "productoId": 1,
    "productoNombre": "Mermelada de frutilla",
    "precioUnitario": 4500,
    "cantidad": 2,
    "subtotal": 9000
  }
]
```

| Código | Motivo |
|---|---|
| 403 | No tienes permisos. |
| 404 | Pedido o ítem no encontrado. |

## POST /pedidos/{pedidoId}/items

Solo ADMIN, y solo en pedidos Pendientes. Descuenta stock y recalcula el total.

### Path Parameters

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `pedidoId` | `number` | Sí | Identificador único del pedido |

### Request Body

```json
{
  "productoId": 1,
  "cantidad": 2
}
```

### Response — 201 Created

```json
{
  "id": 10,
  "productoId": 2,
  "productoNombre": "Mermelada de frutilla",
  "precioUnitario": 5990,
  "cantidad": 2,
  "subtotal": 11980
}
```

| Código | Motivo |
|---|---|
| 403 | No tienes permisos. |
| 404 | Pedido o ítem no encontrado. |
| 409 | El pedido no está Pendiente, el producto ya está en el pedido o no hay stock suficiente. |

## PATCH /pedidos/{pedidoId}/items/{itemId}

Solo ADMIN, y solo en pedidos Pendientes. Cambia la cantidad, ajusta el stock y recalcula el total.

### Path Parameters

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `pedidoId` | `number` | Sí | Identificador único del pedido |
| `itemId` | `number` | Sí | Identificador del ítem dentro del pedido |

### Request Body

```json
{
  "cantidad": 3
}
```

### Response — 200 OK

```json
{
  "id": 10,
  "productoId": 2,
  "productoNombre": "Mermelada de frutilla",
  "precioUnitario": 5990,
  "cantidad": 2,
  "subtotal": 11980
}
```

| Código | Motivo |
|---|---|
| 403 | No tienes permisos. |
| 404 | Pedido o ítem no encontrado. |
| 409 | El pedido no está Pendiente o no hay stock suficiente. |

## DELETE /pedidos/{pedidoId}/items/{itemId}

Solo ADMIN, y solo en pedidos Pendientes. Devuelve el stock y recalcula el total.

### Path Parameters

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `pedidoId` | `number` | Sí | Identificador único del pedido |
| `itemId` | `number` | Sí | Identificador del ítem dentro del pedido |

### Response — 204 No Content

Ítem eliminado.

| Código | Motivo |
|---|---|
| 403 | No tienes permisos. |
| 404 | Pedido o ítem no encontrado. |
| 409 | El pedido no está Pendiente o es su único ítem (cancela el pedido). |

## GET /historial-pedidos

Lista paginada de los pedidos del usuario autenticado, con filtros por estado y rango de fechas.

### Query Parameters

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `estado` | `string` | No | Filtra por estado del pedido (Pendiente, Confirmado, En preparación, En despacho, Entregado, Cancelado) |
| `desde` | `string` | No | Pedidos creados desde esta fecha (inclusive) |
| `hasta` | `string` | No | Pedidos creados hasta esta fecha (inclusive) |
| `order` | `string` | No | Orden por fecha de creación (más recientes primero por defecto) (ASC, DESC) |
| `page` | `number` | No | Número de página |
| `limit` | `number` | No | Cantidad de pedidos por página |

### Response — 200 OK

```json
{
  "data": [
    {
      "id": 3,
      "estado": "Cancelado",
      "fechaCreacion": "2026-12-16T03:12:23.000Z",
      "totalItems": 5,
      "totalPrice": 25500
    },
    {
      "id": 2,
      "estado": "Confirmado",
      "fechaCreacion": "2026-12-16T03:12:23.000Z",
      "totalItems": 2,
      "totalPrice": 12000
    }
  ],
  "page": 1,
  "limit": 10,
  "total": 2,
  "totalPages": 1
}
```

| Código | Motivo |
|---|---|
| 400 | Los parámetros de búsqueda no son válidos. |

## GET /historial-pedidos/{id}

Resumen de un pedido propio.

### Path Parameters

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `id` | `number` | Sí | — |

### Response — 200 OK

```json
{
  "id": 2,
  "estado": "Confirmado",
  "fechaCreacion": "2026-12-16T03:12:23.000Z",
  "totalItems": 2,
  "totalPrice": 12000
}
```

| Código | Motivo |
|---|---|
| 404 | Pedido no encontrado. |

## GET /historial-pedidos/{pedidoId}/detalle

Pedido propio con todos sus ítems y montos.

### Path Parameters

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `pedidoId` | `number` | Sí | — |

### Response — 200 OK

```json
{
  "id": 2,
  "usuarioId": 2,
  "items": [
    {
      "id": 2,
      "productoId": 1,
      "productoNombre": "Mermelada de frutilla",
      "precioUnitario": 4500,
      "cantidad": 2,
      "subtotal": 9000
    }
  ],
  "totalItems": 2,
  "subtotal": 9000,
  "costoEnvio": 3000,
  "totalPrice": 12000,
  "direccionId": 1,
  "metodoEntregaId": 1,
  "estado": "Confirmado",
  "fechaCreacion": "2026-12-16T03:12:23.000Z"
}
```

| Código | Motivo |
|---|---|
| 404 | Pedido no encontrado. |
