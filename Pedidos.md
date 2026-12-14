# Pedidos

[Inicio](Home) · [Swagger](https://13-184-190-150.sslip.io/api) · **1.2.0**

**Simulación en 1.2.0.** El listado devuelve un arreglo vacío y las operaciones de detalle, creación y cambio de estado devuelven objetos vacíos. Los modelos son el contrato previsto. Un 201 aquí no confirma una compra, un descuento de stock ni un historial persistente.

## Operaciones

| Método y ruta | Acceso | Entrada | Respuesta |
|---|---|---|---|
| `GET /pedidos` | Sin JWT | — | 200 · `PedidoResponseDto[]` |
| `POST /pedidos` | Sin JWT | JSON · `CreatePedidoDto` | 201 · `PedidoResponseDto` |
| `GET /pedidos/{id}` | Sin JWT | — | 200 · `PedidoResponseDto` |
| `PATCH /pedidos/{id}/estado` | Sin JWT | JSON · `UpdateEstadoPedidoDto` | 200 · `PedidoResponseDto` |

## Campos de entrada y salida

En las entradas, `*` marca los campos obligatorios del DTO. En PATCH envía únicamente los cambios. Los corchetes `[]` indican un arreglo.

### PedidoResponseDto

| Campo | Tipo | Restricción o valores |
|---|---|---|
| `id` | `number` | mín. 1 |
| `usuarioId` | `number` | mín. 1 |
| `items` | `PedidoItemResponseDto[]` | — |
| `totalItems` | `number` | mín. 0 |
| `totalPrice` | `number` | mín. 0 |
| `estado` | `string` | `Pendiente`, `Confirmado`, `En preparación`, `En despacho`, `Entregado`, `Cancelado` |
| `fechaCreacion` | `date-time` | — |

### CreatePedidoDto

| Campo | Tipo | Restricción o valores |
|---|---|---|
| `usuarioId` `*` | `number` | mín. 1 |
| `items` `*` | `CreatePedidoItemDto[]` | — |

### UpdateEstadoPedidoDto

| Campo | Tipo | Restricción o valores |
|---|---|---|
| `estado` `*` | `string` | `Pendiente`, `Confirmado`, `En preparación`, `En despacho`, `Entregado`, `Cancelado` |

### PedidoItemResponseDto

| Campo | Tipo | Restricción o valores |
|---|---|---|
| `productoId` | `number` | mín. 1 |
| `productoNombre` | `string` | — |
| `precioUnitario` | `number` | mín. 0 |
| `cantidad` | `number` | mín. 1 |
| `subtotal` | `number` | mín. 0 |

### CreatePedidoItemDto

| Campo | Tipo | Restricción o valores |
|---|---|---|
| `productoId` `*` | `number` | mín. 1 |
| `cantidad` `*` | `number` | mín. 1 |
