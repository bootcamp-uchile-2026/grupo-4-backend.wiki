# Datos de facturación

Servicio encargado de guardar y consultar los datos de facturación asociados al pedido.

En [Checkout](Checkout) se puede enviar `datosFacturacion` sin `pedidoId`. Si el pedido ya existe, utiliza su identificador. El registro de estos datos no emite un documento tributario.

Todas las operaciones requieren un token JWT.

# Endpoints

- `POST /datos-facturacion` - Ingresar datos de facturación de un pedido
- `GET /datos-facturacion/pedido/{pedidoId}` - Obtener los datos de facturación de un pedido
- `PATCH /datos-facturacion/pedido/{pedidoId}` - Actualizar los datos de facturación de un pedido

# Modelo

## DatosFacturacionResponseDto

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `id` | `number` | Sí | — |
| `pedidoId` | `number` | Sí | Pedido al que corresponde |
| `nombreCompleto` | `string` | Sí | — |
| `rut` | `string` | Sí | RUT formateado |
| `giro` | `object` | Sí | — |
| `direccion` | `string` | Sí | — |

# DTOs

## CreateDatosFacturacionDto

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `pedidoId` | `number` | Sí | Pedido al que corresponden los datos de facturación |
| `nombreCompleto` | `string` | Sí | Nombre completo o razón social para la facturación |
| `rut` | `string` | Sí | RUT de quien solicita la facturación (con o sin puntos). Se valida el dígito verificador. |
| `giro` | `string` | No | Giro comercial (opcional, para facturas a empresas) |
| `direccion` | `string` | Sí | Dirección de facturación |

## UpdateDatosFacturacionDto

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `nombreCompleto` | `string` | No | Nombre completo o razón social para la facturación |
| `rut` | `string` | No | RUT de quien solicita la facturación (con o sin puntos). Se valida el dígito verificador. |
| `giro` | `string` | No | Giro comercial (opcional, para facturas a empresas) |
| `direccion` | `string` | No | Dirección de facturación |

# Endpoints detallados

## POST /datos-facturacion

Asocia datos de facturación a un pedido propio (o de cualquiera si es ADMIN). Se valida el RUT. Normalmente se envían en el checkout. Este endpoint permite agregarlos después, mientras el pedido no haya sido despachado.

### Request Body

```json
{
  "pedidoId": 1,
  "nombreCompleto": "Juan Pérez",
  "rut": "12.345.678-5",
  "giro": "Venta al por menor de alimentos",
  "direccion": "Av. Providencia 1234, Santiago"
}
```

### Response — 201 Created

```json
{
  "id": 1,
  "pedidoId": 1,
  "nombreCompleto": "Juan Pérez",
  "rut": "12.345.678-5",
  "giro": "Venta al por menor de alimentos",
  "direccion": "Av. Providencia 1234, Santiago"
}
```

| Código | Motivo |
|---|---|
| 400 | Los datos enviados no son válidos (p. Ej. RUT incorrecto). |
| 404 | Pedido o datos no encontrados. |
| 409 | El pedido ya tiene datos de facturación o ya no pueden modificarse. |

## GET /datos-facturacion/pedido/{pedidoId}

Solo el dueño del pedido o un ADMIN.

### Path Parameters

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `pedidoId` | `number` | Sí | — |

### Response — 200 OK

```json
{
  "id": 1,
  "pedidoId": 3,
  "nombreCompleto": "Ana Rojas",
  "rut": "12.345.678-5",
  "giro": null,
  "direccion": "Ruta 100, Paine"
}
```

| Código | Motivo |
|---|---|
| 404 | Pedido o datos no encontrados. |

## PATCH /datos-facturacion/pedido/{pedidoId}

Actualiza parcialmente los datos mientras el pedido no haya sido despachado.

### Path Parameters

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `pedidoId` | `number` | Sí | — |

### Request Body

```json
{
  "nombreCompleto": "Juan Pérez",
  "rut": "12.345.678-5",
  "giro": "Venta al por menor de alimentos",
  "direccion": "Av. Providencia 1234, Santiago"
}
```

### Response — 200 OK

```json
{
  "id": 1,
  "pedidoId": 1,
  "nombreCompleto": "Juan Pérez",
  "rut": "12.345.678-5",
  "giro": "Venta al por menor de alimentos",
  "direccion": "Av. Providencia 1234, Santiago"
}
```

| Código | Motivo |
|---|---|
| 404 | Pedido o datos no encontrados. |
| 409 | Los datos ya no pueden modificarse. |
