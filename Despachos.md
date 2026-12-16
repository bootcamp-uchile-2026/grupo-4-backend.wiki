# Despachos

Servicio encargado de gestionar despachos, seguimiento, cobertura, plazos y tarifas.

La migración `SeedMetodosEntrega1797379201000` crea los métodos de entrega a domicilio que falten por nombre. Conserva los identificadores, precios y estados configurados previamente.

| Método | Tarifa | Plazo base | Envío gratis |
|---|---:|---|---|
| Despacho estándar | $3.000 | 3 a 5 días hábiles | Desde $50.000 de subtotal |
| Despacho express | $5.000 | 1 día hábil | Sin umbral |

Ambos admiten productos a temperatura ambiente, refrigerados y congelados. Inicialmente no tienen restricciones por comuna. Si la zona tiene plazos propios, estos prevalecen. Consulta `GET /metodos-entrega` con el JWT del cliente y usa los ID recibidos. ADMIN puede cambiar las opciones desde `PATCH /metodos-entrega/{id}`.

Al revertir la migración se conservan los métodos para proteger configuraciones anteriores y pedidos asociados.

Todas las operaciones requieren un token JWT.

# Endpoints

- `POST /despachos` - Crear despacho
- `GET /despachos` - Obtener despachos
- `GET /despachos/{id}` - Obtener despacho por ID
- `PATCH /despachos/{id}` - Actualizar despacho
- `DELETE /despachos/{id}` - Eliminar despacho
- `POST /seguimientos-despacho` - Registrar avance de un despacho
- `GET /seguimientos-despacho` - Obtener seguimientos
- `GET /seguimientos-despacho/{id}` - Obtener seguimiento por ID
- `PATCH /seguimientos-despacho/{id}` - Actualizar seguimiento
- `DELETE /seguimientos-despacho/{id}` - Eliminar seguimiento
- `POST /zonas-despacho` - Crear zona de despacho
- `GET /zonas-despacho` - Obtener zonas de despacho
- `GET /zonas-despacho/{id}` - Obtener zona de despacho por ID
- `PATCH /zonas-despacho/{id}` - Actualizar zona de despacho
- `DELETE /zonas-despacho/{id}` - Deshabilitar zona de despacho
- `POST /tiempos-entrega` - Crear tiempo de entrega
- `GET /tiempos-entrega` - Obtener tiempos de entrega
- `GET /tiempos-entrega/{id}` - Obtener tiempo de entrega por ID
- `PATCH /tiempos-entrega/{id}` - Actualizar tiempo de entrega
- `DELETE /tiempos-entrega/{id}` - Eliminar tiempo de entrega
- `GET /metodos-entrega` - Obtener todos los métodos de entrega
- `POST /metodos-entrega` - Crear un nuevo método de entrega
- `POST /metodos-entrega/cotizar` - Cotizar métodos de entrega para los productos y la comuna indicados
- `GET /metodos-entrega/{id}` - Obtener un método de entrega por su ID
- `PATCH /metodos-entrega/{id}` - Actualizar un método de entrega por su ID
- `DELETE /metodos-entrega/{id}` - Eliminar un método de entrega por su ID

# Modelo

## DespachoResponseDto

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `id` | `number` | Sí | Identificador único del despacho |
| `pedidoId` | `number` | Sí | ID del pedido que se despacha |
| `zonaId` | `object` | Sí | ID de la zona de despacho |
| `estado` | `string` | Sí | Estado del despacho (PENDIENTE, EN_PREPARACION, EN_CAMINO, ENTREGADO, CANCELADO) |
| `codigoSeguimiento` | `object` | Sí | Código para seguir el despacho |
| `fechaEstimadaEntrega` | `object` | Sí | Fecha estimada de entrega (YYYY-MM-DD) |

## SeguimientoDespachoResponseDto

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `id` | `number` | Sí | Identificador único del seguimiento |
| `despachoId` | `number` | Sí | ID del despacho al que pertenece el seguimiento |
| `estado` | `string` | Sí | Estado en que quedó el despacho con este avance (EN_PREPARACION, DESPACHADO, EN_TRANSITO, EN_REPARTO, ENTREGADO, ENTREGA_FALLIDA) |
| `descripcion` | `string` | Sí | Detalle del avance del despacho |
| `fecha` | `string` | Sí | Fecha y hora en que se registró el avance |

## ZonaDespachoResponseDto

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `id` | `number` | Sí | Identificador único de la zona de despacho |
| `nombre` | `string` | Sí | Nombre de la zona de despacho |
| `comunas` | `string[]` | Sí | Comunas que cubre la zona |
| `activa` | `boolean` | Sí | Indica si la zona está activa |

## TiempoEntregaResponseDto

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `id` | `number` | Sí | Identificador único del tiempo de entrega |
| `zonaId` | `number` | Sí | ID de la zona de despacho a la que aplica el tiempo |
| `diasMinimo` | `number` | Sí | Días hábiles mínimos que demora la entrega |
| `diasMaximo` | `number` | Sí | Días hábiles máximos que demora la entrega |

## MetodoEntregaResponseDto

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `id` | `number` | Sí | Identificador único del método de entrega |
| `nombre` | `string` | Sí | Nombre del método |
| `descripcion` | `object` | Sí | Descripción |
| `tipo` | `string` | Sí | Tipo de entrega (DOMICILIO, RETIRO_EN_TIENDA) |
| `costo` | `number` | Sí | Costo base del envío |
| `costoGratisDesde` | `object` | Sí | Subtotal desde el cual el envío es gratis |
| `diasEstimadosMin` | `number` | Sí | Días hábiles mínimos estimados |
| `diasEstimadosMax` | `number` | Sí | Días hábiles máximos estimados |
| `tiposConservacionPermitidos` | `string[]` | Sí | Conservación admitida |
| `comunasCobertura` | `string[]` | Sí | Comunas con cobertura (null = todo el país) |
| `activo` | `boolean` | Sí | Indica si el método está disponible |

## CotizacionEntregaResponseDto

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `subtotalProductos` | `number` | Sí | Subtotal de los productos cotizados |
| `metodos` | `MetodoEntregaCotizadoDto[]` | Sí | Métodos evaluados |

# DTOs

## CreateDespachoDto

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `pedidoId` | `number` | Sí | Pedido que se despacha |
| `zonaId` | `number` | No | Zona de despacho. Si se omite, se resuelve por la comuna de la dirección del pedido. |

## UpdateDespachoDto

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `zonaId` | `number` | No | Zona de despacho |
| `estado` | `string` | No | Estado del despacho (PENDIENTE, EN_PREPARACION, EN_CAMINO, ENTREGADO, CANCELADO) |

## CreateSeguimientoDespachoDto

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `despachoId` | `number` | Sí | ID del despacho al que pertenece el seguimiento |
| `estado` | `string` | Sí | Estado en que quedó el despacho con este avance (EN_PREPARACION, DESPACHADO, EN_TRANSITO, EN_REPARTO, ENTREGADO, ENTREGA_FALLIDA) |
| `descripcion` | `string` | Sí | Detalle del avance del despacho |

## UpdateSeguimientoDespachoDto

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `estado` | `string` | No | Estado en que quedó el despacho con este avance (EN_PREPARACION, DESPACHADO, EN_TRANSITO, EN_REPARTO, ENTREGADO, ENTREGA_FALLIDA) |
| `descripcion` | `string` | No | Detalle del avance del despacho |

## CreateZonaDespachoDto

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `nombre` | `string` | Sí | Nombre de la zona (único) |
| `comunas` | `string[]` | No | Comunas que cubre la zona. Una comuna solo puede pertenecer a una zona activa. |
| `activa` | `boolean` | No | Indica si la zona está activa |

## UpdateZonaDespachoDto

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `nombre` | `string` | No | Nombre de la zona (único) |
| `comunas` | `string[]` | No | Comunas que cubre la zona. Una comuna solo puede pertenecer a una zona activa. |
| `activa` | `boolean` | No | Indica si la zona está activa |

## CreateTiempoEntregaDto

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `zonaId` | `number` | Sí | ID de la zona de despacho a la que aplica el tiempo |
| `diasMinimo` | `number` | Sí | Días hábiles mínimos que demora la entrega. 0 es entrega el mismo día. |
| `diasMaximo` | `number` | Sí | Días hábiles máximos que demora la entrega. No puede ser menor que diasMinimo. |

## UpdateTiempoEntregaDto

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `zonaId` | `number` | No | ID de la zona de despacho a la que aplica el tiempo |
| `diasMinimo` | `number` | No | Días hábiles mínimos que demora la entrega. 0 es entrega el mismo día. |
| `diasMaximo` | `number` | No | Días hábiles máximos que demora la entrega. No puede ser menor que diasMinimo. |

## CreateMetodosEntregaDto

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `nombre` | `string` | Sí | Nombre del método |
| `descripcion` | `string` | No | Descripción visible para el cliente |
| `tipo` | `string` | Sí | Tipo de entrega (DOMICILIO, RETIRO_EN_TIENDA) |
| `costo` | `number` | Sí | Costo del envío en pesos chilenos |
| `costoGratisDesde` | `number` | No | Subtotal de productos desde el cual el envío es gratis |
| `diasEstimadosMin` | `number` | Sí | Días hábiles mínimos estimados |
| `diasEstimadosMax` | `number` | Sí | Días hábiles máximos estimados |
| `tiposConservacionPermitidos` | `string[]` | Sí | Tipos de conservación que este método puede transportar |
| `comunasCobertura` | `string[]` | No | Comunas con cobertura. Si se omite, cubre todo el país. |
| `activo` | `boolean` | No | Indica si el método está disponible |

## CotizarEntregaDto

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `items` | `CreatePedidoItemDto[]` | Sí | Productos a despachar |
| `comuna` | `string` | No | Comuna de despacho (necesaria para entregas a domicilio) |

## CreatePedidoItemDto

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `productoId` | `number` | Sí | Identificador único del producto |
| `cantidad` | `number` | Sí | Cantidad de unidades del producto |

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

## UpdateMetodosEntregaDto

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `nombre` | `string` | No | Nombre del método |
| `descripcion` | `string` | No | Descripción visible para el cliente |
| `tipo` | `string` | No | Tipo de entrega (DOMICILIO, RETIRO_EN_TIENDA) |
| `costo` | `number` | No | Costo del envío en pesos chilenos |
| `costoGratisDesde` | `number` | No | Subtotal de productos desde el cual el envío es gratis |
| `diasEstimadosMin` | `number` | No | Días hábiles mínimos estimados |
| `diasEstimadosMax` | `number` | No | Días hábiles máximos estimados |
| `tiposConservacionPermitidos` | `string[]` | No | Tipos de conservación que este método puede transportar |
| `comunasCobertura` | `string[]` | No | Comunas con cobertura. Si se omite, cubre todo el país. |
| `activo` | `boolean` | No | Indica si el método está disponible |

# Endpoints detallados

## POST /despachos

Solo ADMIN. Crea el despacho de un pedido (normalmente ya lo crea el checkout). Queda PENDIENTE, con código de seguimiento y fecha estimada.

### Request Body

```json
{
  "pedidoId": 1,
  "zonaId": 1
}
```

### Response — 201 Created

```json
{
  "id": 1,
  "pedidoId": 1,
  "zonaId": 1,
  "estado": "PENDIENTE",
  "codigoSeguimiento": "LS-000012-A1B2C3",
  "fechaEstimadaEntrega": "2026-12-22"
}
```

| Código | Motivo |
|---|---|
| 400 | Los datos del despacho no son válidos. |
| 403 | No tienes permisos. |
| 404 | El pedido o la zona de despacho no existe. |
| 409 | El pedido ya tiene un despacho, está cancelado/entregado o es de retiro en tienda. |

## GET /despachos

Obtiene la lista de despachos. Un cliente solo ve los de sus pedidos. Se puede filtrar por pedido y por estado.

### Query Parameters

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `pedidoId` | `number` | No | Filtrar despachos por ID del pedido |
| `estado` | `string` | No | Filtrar despachos por estado (PENDIENTE, EN_PREPARACION, EN_CAMINO, ENTREGADO, CANCELADO) |

### Response — 200 OK

```json
[
  {
    "id": 1,
    "pedidoId": 2,
    "zonaId": null,
    "estado": "PENDIENTE",
    "codigoSeguimiento": "LS-000002-3DE0EF",
    "fechaEstimadaEntrega": "2026-12-23"
  },
  {
    "id": 2,
    "pedidoId": 3,
    "zonaId": null,
    "estado": "CANCELADO",
    "codigoSeguimiento": "LS-000003-430076",
    "fechaEstimadaEntrega": "2026-12-23"
  }
]
```

| Código | Motivo |
|---|---|
| 400 | Los parámetros de búsqueda no son válidos. |
| 403 | No tienes permisos. |

## GET /despachos/{id}

Obtiene un despacho mediante su identificador.

### Path Parameters

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `id` | `number` | Sí | Identificador único del despacho |

### Response — 200 OK

```json
{
  "id": 1,
  "pedidoId": 2,
  "zonaId": null,
  "estado": "PENDIENTE",
  "codigoSeguimiento": "LS-000002-3DE0EF",
  "fechaEstimadaEntrega": "2026-12-23"
}
```

| Código | Motivo |
|---|---|
| 400 | El ID del despacho no es válido. |
| 403 | No tienes permisos. |
| 404 | Despacho no encontrado. |

## PATCH /despachos/{id}

Solo ADMIN. Cambia la zona o el estado del despacho respetando las transiciones válidas. Al avanzar, el pedido avanza con él.

### Path Parameters

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `id` | `number` | Sí | Identificador único del despacho |

### Request Body

```json
{
  "zonaId": 1,
  "estado": "EN_CAMINO"
}
```

### Response — 200 OK

```json
{
  "id": 1,
  "pedidoId": 1,
  "zonaId": 1,
  "estado": "PENDIENTE",
  "codigoSeguimiento": "LS-000012-A1B2C3",
  "fechaEstimadaEntrega": "2026-12-22"
}
```

| Código | Motivo |
|---|---|
| 400 | El ID o los datos del despacho no son válidos. |
| 403 | No tienes permisos. |
| 404 | Despacho no encontrado. |
| 409 | Transición no permitida o el pedido no está confirmado / está cancelado. |

## DELETE /despachos/{id}

Solo ADMIN. Elimina un despacho Pendiente o Cancelado sin seguimientos.

### Path Parameters

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `id` | `number` | Sí | Identificador único del despacho |

### Response — 204 No Content

Despacho eliminado correctamente.

| Código | Motivo |
|---|---|
| 400 | El ID del despacho no es válido. |
| 403 | No tienes permisos. |
| 404 | Despacho no encontrado. |
| 409 | El despacho ya avanzó o tiene seguimientos. |

## POST /seguimientos-despacho

Solo ADMIN. Agrega un avance al seguimiento de un despacho. La fecha la pone el servidor. El despacho y su pedido avanzan al estado que implica el avance.

### Request Body

```json
{
  "despachoId": 1,
  "estado": "EN_TRANSITO",
  "descripcion": "El pedido va camino al centro de distribución."
}
```

### Response — 201 Created

```json
{
  "id": 1,
  "despachoId": 1,
  "estado": "EN_TRANSITO",
  "descripcion": "El pedido va camino al centro de distribución.",
  "fecha": "2026-10-12T15:30:00.000Z"
}
```

| Código | Motivo |
|---|---|
| 400 | Los datos del seguimiento no son válidos. |
| 403 | No tienes permisos. |
| 404 | Despacho o seguimiento no encontrado. |
| 409 | El despacho está cancelado/entregado o su pedido no está confirmado. |

## GET /seguimientos-despacho

Obtiene los avances registrados, del más antiguo al más nuevo. Se puede filtrar por despacho.

### Query Parameters

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `despachoId` | `number` | No | Filtrar seguimientos por ID del despacho |

### Response — 200 OK

```json
[
  {
    "id": 1,
    "despachoId": 1,
    "estado": "EN_TRANSITO",
    "descripcion": "El pedido va camino al centro de distribución.",
    "fecha": "2026-10-12T15:30:00.000Z"
  }
]
```

| Código | Motivo |
|---|---|
| 400 | Los parámetros de búsqueda no son válidos. |
| 403 | No tienes permisos. |
| 404 | Despacho o seguimiento no encontrado. |

## GET /seguimientos-despacho/{id}

Obtiene un avance del seguimiento mediante su identificador.

### Path Parameters

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `id` | `number` | Sí | Identificador único del seguimiento |

### Response — 200 OK

```json
{
  "id": 1,
  "despachoId": 1,
  "estado": "EN_TRANSITO",
  "descripcion": "El pedido va camino al centro de distribución.",
  "fecha": "2026-10-12T15:30:00.000Z"
}
```

| Código | Motivo |
|---|---|
| 400 | El ID del seguimiento no es válido. |
| 403 | No tienes permisos. |
| 404 | Seguimiento no encontrado. |

## PATCH /seguimientos-despacho/{id}

Corrige parcialmente un avance del seguimiento. La fecha no se modifica.

### Path Parameters

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `id` | `number` | Sí | Identificador único del seguimiento |

### Request Body

```json
{
  "estado": "EN_REPARTO",
  "descripcion": "El repartidor está a pocas cuadras."
}
```

### Response — 200 OK

```json
{
  "id": 1,
  "despachoId": 1,
  "estado": "EN_TRANSITO",
  "descripcion": "El pedido va camino al centro de distribución.",
  "fecha": "2026-10-12T15:30:00.000Z"
}
```

| Código | Motivo |
|---|---|
| 400 | El ID o los datos del seguimiento no son válidos. |
| 403 | No tienes permisos. |
| 404 | Seguimiento no encontrado. |

## DELETE /seguimientos-despacho/{id}

Elimina un avance del seguimiento mediante su identificador.

### Path Parameters

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `id` | `number` | Sí | Identificador único del seguimiento |

### Response — 204 No Content

Seguimiento eliminado correctamente.

| Código | Motivo |
|---|---|
| 400 | El ID del seguimiento no es válido. |
| 403 | No tienes permisos. |
| 404 | Seguimiento no encontrado. |

## POST /zonas-despacho

Solo ADMIN. Crea una zona de despacho. Queda activa salvo que se indique lo contrario.

### Request Body

```json
{
  "nombre": "Santiago Oriente",
  "comunas": [
    "Providencia",
    "Las Condes",
    "Ñuñoa"
  ],
  "activa": true
}
```

### Response — 201 Created

```json
{
  "id": 1,
  "nombre": "Santiago Oriente",
  "comunas": [
    "Providencia",
    "Las Condes"
  ],
  "activa": true
}
```

| Código | Motivo |
|---|---|
| 400 | Los datos de la zona de despacho no son válidos. |
| 403 | No tienes permisos. |
| 409 | Ya existe una zona con ese nombre o una comuna ya pertenece a otra zona activa. |

## GET /zonas-despacho

Obtiene la lista de zonas de despacho. Se puede filtrar por estado (activa).

### Query Parameters

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `activa` | `boolean` | No | Filtra por zonas activas (true) o deshabilitadas (false) |

### Response — 200 OK

```json
[
  {
    "id": 1,
    "nombre": "Santiago Oriente",
    "comunas": [
      "Providencia",
      "Las Condes"
    ],
    "activa": true
  }
]
```

| Código | Motivo |
|---|---|
| 400 | Los parámetros de búsqueda no son válidos. |
| 403 | No tienes permisos. |

## GET /zonas-despacho/{id}

Obtiene una zona de despacho mediante su identificador.

### Path Parameters

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `id` | `number` | Sí | Identificador único de la zona de despacho |

### Response — 200 OK

```json
{
  "id": 1,
  "nombre": "Santiago Oriente",
  "comunas": [
    "Providencia",
    "Las Condes"
  ],
  "activa": true
}
```

| Código | Motivo |
|---|---|
| 400 | El ID de la zona de despacho no es válido. |
| 403 | No tienes permisos. |
| 404 | Zona de despacho no encontrada. |

## PATCH /zonas-despacho/{id}

Solo ADMIN. Actualiza parcialmente una zona. También permite activarla o deshabilitarla.

### Path Parameters

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `id` | `number` | Sí | Identificador único de la zona de despacho |

### Request Body

```json
{
  "nombre": "Santiago Oriente",
  "comunas": [
    "Providencia",
    "Las Condes",
    "Ñuñoa"
  ],
  "activa": true
}
```

### Response — 200 OK

```json
{
  "id": 1,
  "nombre": "Santiago Oriente",
  "comunas": [
    "Providencia",
    "Las Condes"
  ],
  "activa": true
}
```

| Código | Motivo |
|---|---|
| 400 | El ID o los datos de la zona de despacho no son válidos. |
| 403 | No tienes permisos. |
| 404 | Zona de despacho no encontrada. |
| 409 | Ya existe una zona con ese nombre o una comuna ya pertenece a otra zona activa. |

## DELETE /zonas-despacho/{id}

Solo ADMIN. Deshabilita una zona de despacho. No se borra. Queda con activa en false.

### Path Parameters

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `id` | `number` | Sí | Identificador único de la zona de despacho |

### Response — 200 OK

```json
{
  "id": 1,
  "nombre": "Santiago Oriente",
  "comunas": [
    "Providencia",
    "Las Condes"
  ],
  "activa": true
}
```

| Código | Motivo |
|---|---|
| 400 | El ID de la zona de despacho no es válido. |
| 403 | No tienes permisos. |
| 404 | Zona de despacho no encontrada. |

## POST /tiempos-entrega

Define cuántos días demora la entrega en una zona de despacho.

### Request Body

```json
{
  "zonaId": 1,
  "diasMinimo": 1,
  "diasMaximo": 3
}
```

### Response — 201 Created

```json
{
  "id": 1,
  "zonaId": 1,
  "diasMinimo": 1,
  "diasMaximo": 3
}
```

| Código | Motivo |
|---|---|
| 400 | Los datos no son válidos o diasMaximo es menor que diasMinimo. |
| 403 | No tienes permisos. |
| 404 | La zona de despacho no existe. |
| 409 | La zona ya tiene un tiempo de entrega. |

## GET /tiempos-entrega

Obtiene la lista de tiempos de entrega. Se puede filtrar por zona de despacho.

### Query Parameters

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `zonaId` | `number` | No | Filtrar tiempos de entrega por ID de la zona de despacho |

### Response — 200 OK

```json
[
  {
    "id": 1,
    "zonaId": 1,
    "diasMinimo": 1,
    "diasMaximo": 3
  }
]
```

| Código | Motivo |
|---|---|
| 400 | Los parámetros de búsqueda no son válidos. |
| 403 | No tienes permisos. |

## GET /tiempos-entrega/{id}

Obtiene un tiempo de entrega mediante su identificador.

### Path Parameters

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `id` | `number` | Sí | Identificador único del tiempo de entrega |

### Response — 200 OK

```json
{
  "id": 1,
  "zonaId": 1,
  "diasMinimo": 1,
  "diasMaximo": 3
}
```

| Código | Motivo |
|---|---|
| 400 | El ID del tiempo de entrega no es válido. |
| 403 | No tienes permisos. |
| 404 | Tiempo de entrega no encontrado. |

## PATCH /tiempos-entrega/{id}

Actualiza parcialmente un tiempo de entrega.

### Path Parameters

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `id` | `number` | Sí | Identificador único del tiempo de entrega |

### Request Body

```json
{
  "zonaId": 1,
  "diasMinimo": 1,
  "diasMaximo": 3
}
```

### Response — 200 OK

```json
{
  "id": 1,
  "zonaId": 1,
  "diasMinimo": 1,
  "diasMaximo": 3
}
```

| Código | Motivo |
|---|---|
| 400 | El ID o los datos no son válidos, o diasMaximo queda menor que diasMinimo. |
| 403 | No tienes permisos. |
| 404 | Tiempo de entrega no encontrado. |
| 409 | La zona ya tiene un tiempo de entrega. |

## DELETE /tiempos-entrega/{id}

Elimina un tiempo de entrega mediante su identificador.

### Path Parameters

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `id` | `number` | Sí | Identificador único del tiempo de entrega |

### Response — 204 No Content

Tiempo de entrega eliminado correctamente.

| Código | Motivo |
|---|---|
| 400 | El ID del tiempo de entrega no es válido. |
| 403 | No tienes permisos. |
| 404 | Tiempo de entrega no encontrado. |

## GET /metodos-entrega

Obtener todos los métodos de entrega.

### Query Parameters

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `incluirInactivos` | `boolean` | No | Incluye los métodos desactivados (solo administradores) |

### Response — 200 OK

```json
[
  {
    "id": 1,
    "nombre": "Estándar",
    "descripcion": null,
    "tipo": "DOMICILIO",
    "costo": 3000,
    "costoGratisDesde": null,
    "diasEstimadosMin": 3,
    "diasEstimadosMax": 5,
    "tiposConservacionPermitidos": [
      "Ambiente",
      "Refrigerado",
      "Congelado"
    ],
    "comunasCobertura": null,
    "activo": true
  }
]
```

| Código | Motivo |
|---|---|
| 403 | Solo un ADMIN puede usar incluirInactivos. |

## POST /metodos-entrega

Crear un nuevo método de entrega.

### Request Body

```json
{
  "nombre": "Estándar",
  "tipo": "DOMICILIO",
  "costo": 3000,
  "diasEstimadosMin": 3,
  "diasEstimadosMax": 5,
  "tiposConservacionPermitidos": [
    "Ambiente",
    "Refrigerado",
    "Congelado"
  ]
}
```

### Response — 201 Created

```json
{
  "id": 1,
  "nombre": "Estándar",
  "descripcion": null,
  "tipo": "DOMICILIO",
  "costo": 3000,
  "costoGratisDesde": null,
  "diasEstimadosMin": 3,
  "diasEstimadosMax": 5,
  "tiposConservacionPermitidos": [
    "Ambiente",
    "Refrigerado",
    "Congelado"
  ],
  "comunasCobertura": null,
  "activo": true
}
```

| Código | Motivo |
|---|---|
| 403 | No tienes permisos. |
| 409 | El nombre ya existe. |

## POST /metodos-entrega/cotizar

Cotizar métodos de entrega para los productos y la comuna indicados.

### Request Body

```json
{
  "items": [
    {
      "productoId": 1,
      "cantidad": 2
    }
  ],
  "comuna": "Providencia"
}
```

### Response — 200 OK

```json
{
  "subtotalProductos": 36970,
  "metodos": [
    {
      "id": 1,
      "nombre": "Despacho refrigerado",
      "tipo": "DOMICILIO",
      "costo": 4990,
      "gratis": false,
      "diasEstimadosMin": 1,
      "diasEstimadosMax": 3,
      "disponible": true,
      "motivoNoDisponible": null
    }
  ]
}
```

| Código | Motivo |
|---|---|
| 403 | No tienes permisos. |
| 404 | Algún producto no existe. |

## GET /metodos-entrega/{id}

Obtener un método de entrega por su ID.

### Path Parameters

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `id` | `number` | Sí | — |

### Response — 200 OK

```json
{
  "id": 1,
  "nombre": "Estándar",
  "descripcion": null,
  "tipo": "DOMICILIO",
  "costo": 3000,
  "costoGratisDesde": null,
  "diasEstimadosMin": 3,
  "diasEstimadosMax": 5,
  "tiposConservacionPermitidos": [
    "Ambiente",
    "Refrigerado",
    "Congelado"
  ],
  "comunasCobertura": null,
  "activo": true
}
```

| Código | Motivo |
|---|---|
| 403 | No tienes permisos. |
| 404 | Método de entrega no encontrado. |

## PATCH /metodos-entrega/{id}

Actualizar un método de entrega por su ID.

### Path Parameters

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `id` | `number` | Sí | — |

### Request Body

```json
{
  "nombre": "Despacho refrigerado",
  "descripcion": "Entrega en cadena de frío para quesos y productos perecederos",
  "tipo": "DOMICILIO",
  "costo": 4990,
  "costoGratisDesde": 50000,
  "diasEstimadosMin": 1,
  "diasEstimadosMax": 3,
  "tiposConservacionPermitidos": [
    "Ambiente"
  ],
  "comunasCobertura": [
    "Providencia",
    "Las Condes",
    "Ñuñoa"
  ],
  "activo": true
}
```

### Response — 200 OK

```json
{
  "id": 1,
  "nombre": "Despacho refrigerado",
  "descripcion": "Entrega en cadena de frío",
  "tipo": "DOMICILIO",
  "costo": 4990,
  "costoGratisDesde": 50000,
  "diasEstimadosMin": 1,
  "diasEstimadosMax": 3,
  "tiposConservacionPermitidos": [
    "Ambiente"
  ],
  "comunasCobertura": [
    "Providencia",
    "Las Condes"
  ],
  "activo": true
}
```

| Código | Motivo |
|---|---|
| 403 | No tienes permisos. |
| 404 | Método de entrega no encontrado. |
| 409 | El nombre ya existe. |

## DELETE /metodos-entrega/{id}

Eliminar un método de entrega por su ID.

### Path Parameters

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `id` | `number` | Sí | — |

### Response — 200 OK

Método de entrega eliminado correctamente

| Código | Motivo |
|---|---|
| 403 | No tienes permisos. |
| 409 | El método está asociado a pedidos. |
