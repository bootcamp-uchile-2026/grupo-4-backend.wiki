# Confirmación de compra

Servicio encargado de consultar la confirmación de una compra existente.

La respuesta de [Checkout](Checkout) ya incluye la confirmación. Para volver a mostrarla, utiliza el ID del pedido. El campo `detalleEmail` contiene texto para la pantalla y no acredita el envío de correo.

Todas las operaciones requieren un token JWT.

# Endpoints

- `GET /confirmacion-compra/{pedidoId}` - Obtener la confirmación de una compra

# Modelo

## ConfirmacionCompraResponseDto

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `numeroPedido` | `number` | Sí | Número del pedido confirmado |
| `mensaje` | `string` | Sí | Mensaje principal de confirmación |
| `detalleEmail` | `string` | Sí | Información sobre el correo de confirmación |
| `entregaEstimada` | `string` | Sí | Fecha estimada de entrega (o de retiro en tienda) |
| `direccion` | `string` | Sí | Dirección del pedido |
| `codigoSeguimiento` | `object` | Sí | Código para seguir el despacho (null en retiro en tienda) |
| `acciones` | `string[]` | Sí | Acciones de navegación que mostrará el frontend |

# Endpoints detallados

## GET /confirmacion-compra/{pedidoId}

Devuelve el número de pedido, la fecha estimada de entrega, la dirección y el código de seguimiento de un pedido pagado. Solo el dueño del pedido o un ADMIN. POST /checkout ya la incluye en su respuesta. Este endpoint sirve para volver a mostrarla.

### Path Parameters

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `pedidoId` | `number` | Sí | — |

### Response — 200 OK

```json
{
  "numeroPedido": 2,
  "mensaje": "¡Gracias por tu compra!",
  "detalleEmail": "Te enviaremos un email con los detalles de tu pedido.",
  "entregaEstimada": "Miércoles 23 de diciembre",
  "direccion": "Ruta 100, Paine",
  "codigoSeguimiento": "LS-000002-3DE0EF",
  "acciones": [
    "Ver mi pedido",
    "Volver al inicio"
  ]
}
```

| Código | Motivo |
|---|---|
| 404 | Pedido no encontrado. |
| 409 | El pedido aún no está confirmado o fue cancelado. |
