# Checkout

Servicio encargado de calcular el importe y confirmar la compra del carrito.

El cliente necesita una [dirección](Direcciones), un [método de entrega](Despachos) y un [método de pago](Tarjetas). El resumen no reserva stock. Al confirmar, un pago simulado aprobado registra el pedido, descuenta las unidades, guarda la facturación opcional, crea el despacho a domicilio y vacía el carrito. Si falla la transacción se conserva el carrito.

Todas las operaciones requieren un token JWT.

# Endpoints

- `POST /checkout/resumen` - Resumen previo de la compra
- `POST /checkout` - Confirmar la compra

# Modelo

## ResumenCheckoutResponseDto

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `items` | `CartItemResponseDto[]` | Sí | — |
| `totalItems` | `number` | Sí | Unidades totales |
| `subtotal` | `number` | Sí | Subtotal de los productos |
| `metodoEntrega` | `MetodoEntregaCotizadoDto` | Sí | Evaluación del método de entrega indicado |
| `costoEnvio` | `object` | Sí | Costo de envío (null si aún no se elige método) |
| `total` | `object` | Sí | Total a pagar (null si aún no se elige método) |
| `problemas` | `string[]` | Sí | Motivos que impedirían confirmar la compra |
| `puedeConfirmar` | `boolean` | Sí | true si, con lo indicado, la compra puede confirmarse (el checkout vuelve a validar al ejecutarse) |

## CartItemResponseDto

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `itemId` | `number` | Sí | Identificador único del producto |
| `itemName` | `string` | Sí | Nombre del producto |
| `unitPrice` | `number` | Sí | Precio unitario del producto |
| `quantity` | `number` | Sí | Cantidad de unidades del producto |
| `subtotal` | `number` | Sí | Subtotal correspondiente al producto |
| `stockDisponible` | `number` | Sí | Unidades disponibles actualmente en stock |
| `disponible` | `boolean` | Sí | false si el producto ya no se puede comprar en esta cantidad (inactivo, vencido o sin stock suficiente); el checkout lo rechazará |

## CheckoutResponseDto

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `pedido` | `PedidoResponseDto` | Sí | — |
| `pago` | `PagoCheckoutResponseDto` | Sí | — |
| `confirmacion` | `ConfirmacionCompraResponseDto` | Sí | — |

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

## PagoCheckoutResponseDto

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `id` | `number` | Sí | — |
| `estado` | `string` | Sí | — |
| `monto` | `number` | Sí | Monto cobrado |
| `referencia` | `object` | Sí | Referencia de la autorización en la pasarela |
| `metodoPagoId` | `number` | Sí | Método de pago utilizado |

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

# DTOs

## ResumenCheckoutDto

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `direccionId` | `number` | No | Dirección de despacho; su comuna determina cobertura y plazo del envío |
| `metodoEntregaId` | `number` | No | Método de entrega a evaluar |

## MetodoEntregaCotizadoDto

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `id` | `number` | Sí | Identificador del método de entrega |
| `nombre` | `string` | Sí | Nombre del método |
| `tipo` | `string` | Sí | Tipo de entrega (DOMICILIO, RETIRO_EN_TIENDA) |
| `costo` | `number` | Sí | Costo final aplicado (0 si es gratis) |
| `gratis` | `boolean` | Sí | Indica si el envío es gratis por el monto de la compra |
| `diasEstimadosMin` | `number` | Sí | Días hábiles mínimos estimados |
| `diasEstimadosMax` | `number` | Sí | Días hábiles máximos estimados |
| `disponible` | `boolean` | Sí | Indica si el método sirve para estos productos y esta comuna |
| `motivoNoDisponible` | `object` | Sí | Motivo por el que el método no está disponible (null si lo está) |

## CreateCheckoutDto

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `direccionId` | `number` | Sí | Dirección de despacho (de GET /datos-despacho o /direcciones). Debe ser del usuario. |
| `metodoEntregaId` | `number` | Sí | Método de entrega (de GET /metodos-entrega) |
| `metodoPagoId` | `number` | Sí | Método de pago guardado (de GET /metodos-pago). Debe ser del usuario. |
| `datosFacturacion` | `DatosFacturacionCheckoutDto` | No | Datos de facturación, si el cliente solicita factura |

## DatosFacturacionCheckoutDto

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `nombreCompleto` | `string` | Sí | Nombre completo o razón social para la facturación |
| `rut` | `string` | Sí | RUT de quien solicita la facturación (con o sin puntos). Se valida el dígito verificador. |
| `giro` | `string` | No | Giro comercial (opcional, para facturas a empresas) |
| `direccion` | `string` | Sí | Dirección de facturación |

# Endpoints detallados

## POST /checkout/resumen

Valida el carrito (producto activo, vigente y con stock) y, si se indica método de entrega y dirección, calcula envío y total. No modifica nada ni reserva stock.

### Request Body

```json
{
  "direccionId": 1,
  "metodoEntregaId": 1
}
```

### Response — 200 OK

```json
{
  "items": [
    {
      "itemId": 1,
      "itemName": "Mermelada de frutilla",
      "unitPrice": 4500,
      "quantity": 2,
      "subtotal": 9000,
      "stockDisponible": 20,
      "disponible": true
    }
  ],
  "totalItems": 2,
  "subtotal": 9000,
  "metodoEntrega": {
    "id": 1,
    "nombre": "Estándar",
    "tipo": "DOMICILIO",
    "costo": 3000,
    "gratis": false,
    "diasEstimadosMin": 3,
    "diasEstimadosMax": 5,
    "disponible": true,
    "motivoNoDisponible": null
  },
  "costoEnvio": 3000,
  "total": 12000,
  "problemas": [],
  "puedeConfirmar": true
}
```

| Código | Motivo |
|---|---|
| 404 | La dirección o el método de entrega no existe. |

## POST /checkout

Ejecuta la compra del carrito en una sola transacción. Valida disponibilidad, crea el pedido y descuenta stock, cobra con el método de pago elegido, confirma el pedido, registra facturación (si se envía) y despacho (si es a domicilio), y vacía el carrito. Si algo falla, no se aplica nada. En la pasarela simulada, las tarjetas terminadas en 0002 son rechazadas.

### Request Body

```json
{
  "direccionId": 1,
  "metodoEntregaId": 1,
  "metodoPagoId": 2
}
```

### Response — 201 Created

```json
{
  "pedido": {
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
  },
  "pago": {
    "id": 1,
    "estado": "APROBADO",
    "monto": 12000,
    "referencia": "SIM-45E74D43F444",
    "metodoPagoId": 2
  },
  "confirmacion": {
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
}
```

| Código | Motivo |
|---|---|
| 400 | Datos inválidos o el carrito está vacío. |
| 402 | El pago fue rechazado. No se creó el pedido ni se descontó stock. |
| 404 | La dirección, el método de pago o el método de entrega no existe. |
| 409 | Algún producto no está disponible o no tiene stock suficiente (el mensaje lista cada caso). |
| 422 | El método de entrega no sirve para estos productos o comuna, o el método de pago está vencido. |
