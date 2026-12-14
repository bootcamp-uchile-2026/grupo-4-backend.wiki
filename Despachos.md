# Despachos

Servicio encargado de gestionar los despachos de los pedidos, sus zonas de entrega y el seguimiento de cada envío. Cada pedido puede tener un solo despacho.

# Endpoints

- `GET /despachos` - Obtener despachos
- `GET /despachos/{id}` - Obtener despacho por ID
- `POST /despachos` - Crear despacho
- `PATCH /despachos/{id}` - Actualizar despacho
- `DELETE /despachos/{id}` - Eliminar despacho
- `GET /seguimientos-despacho` - Obtener seguimientos
- `GET /seguimientos-despacho/{id}` - Obtener seguimiento por ID
- `POST /seguimientos-despacho` - Registrar avance de un despacho
- `PATCH /seguimientos-despacho/{id}` - Actualizar seguimiento
- `DELETE /seguimientos-despacho/{id}` - Eliminar seguimiento
- `GET /zonas-despacho` - Obtener zonas de despacho
- `GET /zonas-despacho/{id}` - Obtener zona de despacho por ID
- `POST /zonas-despacho` - Crear zona de despacho
- `PATCH /zonas-despacho/{id}` - Actualizar zona de despacho
- `DELETE /zonas-despacho/{id}` - Deshabilitar zona de despacho

# Modelo

## Despacho

| Campo | Tipo | Descripción |
|-------|------|-------------|
| id | number | Identificador único del despacho |
| pedidoId | number | ID del pedido que se despacha |
| zonaId | number o null | ID de la zona de despacho |
| estado | string | Estado del despacho |

Estados disponibles para este recurso: PENDIENTE, EN_PREPARACION, EN_CAMINO, ENTREGADO, CANCELADO.


## SeguimientoDespacho

| Campo | Tipo | Descripción |
|-------|------|-------------|
| id | number | Identificador único del seguimiento |
| despachoId | number | ID del despacho al que pertenece el seguimiento |
| estado | string | Estado en que quedó el despacho con este avance |
| descripcion | string | Detalle del avance del despacho |
| fecha | string | Fecha y hora en que se registró el avance |

Estados disponibles para este recurso: EN_PREPARACION, DESPACHADO, EN_TRANSITO, EN_REPARTO, ENTREGADO, ENTREGA_FALLIDA.


## ZonaDespacho

| Campo | Tipo | Descripción |
|-------|------|-------------|
| id | number | Identificador único de la zona de despacho |
| nombre | string | Nombre de la zona de despacho |

## DTOs

### CreateDespachoDto

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| pedidoId | number | Sí | ID del pedido que se despacha |
| zonaId | number | No | ID de la zona de despacho |


### UpdateDespachoDto

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| pedidoId | number | No | ID del pedido que se despacha |
| zonaId | number | No | ID de la zona de despacho |
| estado | string | No | Estado del despacho |

### DespachoResponseDto

DTO utilizado para representar los campos del modelo Despacho en las respuestas del servicio.


### CreateSeguimientoDespachoDto

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| despachoId | number | Sí | ID del despacho al que pertenece el seguimiento |
| estado | string | Sí | Estado en que quedó el despacho con este avance |
| descripcion | string | Sí | Detalle del avance del despacho |


### UpdateSeguimientoDespachoDto

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| despachoId | number | No | ID del despacho al que pertenece el seguimiento |
| estado | string | No | Estado en que quedó el despacho con este avance |
| descripcion | string | No | Detalle del avance del despacho |

### SeguimientoDespachoResponseDto

DTO utilizado para representar los campos del modelo SeguimientoDespacho en las respuestas del servicio.


### CreateZonaDespachoDto

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| nombre | string | Sí | Nombre de la zona de despacho |


### UpdateZonaDespachoDto

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| nombre | string | No | Nombre de la zona de despacho |

### ZonaDespachoResponseDto

DTO utilizado para representar los campos del modelo ZonaDespacho en las respuestas del servicio.

# Endpoints detallados

## GET /despachos

Obtener despachos.

### Query Parameters

| Parámetro | Tipo | Requerido | Descripción |
|-----------|------|-----------|-------------|
| pedidoId | number | No | Filtra por pedidoId |
| estado | string | No | Filtra por estado |

### Response — 200 OK

```json
[
  {
    "id": 1,
    "pedidoId": 1,
    "zonaId": 1,
    "estado": "PENDIENTE"
  }
]
```

## GET /despachos/{id}

Obtener despacho por ID.

### Path Parameters

| Parámetro | Tipo | Requerido | Descripción |
|-----------|------|-----------|-------------|
| id | number | Sí | Identificador del despacho |

### Response — 200 OK

```json
{
  "id": 1,
  "pedidoId": 1,
  "zonaId": 1,
  "estado": "PENDIENTE"
}
```

## POST /despachos

Crear despacho.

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
  "estado": "PENDIENTE"
}
```

## PATCH /despachos/{id}

Actualizar despacho.

### Path Parameters

| Parámetro | Tipo | Requerido | Descripción |
|-----------|------|-----------|-------------|
| id | number | Sí | Identificador del despacho |

### Request Body

```json
{
  "estado": "EN_PREPARACION"
}
```

### Response — 200 OK

```json
{
  "id": 1,
  "pedidoId": 1,
  "zonaId": 1,
  "estado": "EN_PREPARACION"
}
```

## DELETE /despachos/{id}

Eliminar despacho.

### Path Parameters

| Parámetro | Tipo | Requerido | Descripción |
|-----------|------|-----------|-------------|
| id | number | Sí | Identificador del despacho |

### Response — 204 No Content

No se retorna un cuerpo en la respuesta.

## GET /seguimientos-despacho

Obtener seguimientos.

### Query Parameters

| Parámetro | Tipo | Requerido | Descripción |
|-----------|------|-----------|-------------|
| despachoId | number | No | Filtra por despachoId |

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

## GET /seguimientos-despacho/{id}

Obtener seguimiento por ID.

### Path Parameters

| Parámetro | Tipo | Requerido | Descripción |
|-----------|------|-----------|-------------|
| id | number | Sí | Identificador del seguimiento |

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

## POST /seguimientos-despacho

Registrar avance de un despacho.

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

## PATCH /seguimientos-despacho/{id}

Actualizar seguimiento.

### Path Parameters

| Parámetro | Tipo | Requerido | Descripción |
|-----------|------|-----------|-------------|
| id | number | Sí | Identificador del seguimiento |

### Request Body

```json
{
  "estado": "EN_PREPARACION"
}
```

### Response — 200 OK

```json
{
  "id": 1,
  "despachoId": 1,
  "estado": "EN_PREPARACION",
  "descripcion": "El pedido va camino al centro de distribución.",
  "fecha": "2026-10-12T15:30:00.000Z"
}
```

## DELETE /seguimientos-despacho/{id}

Eliminar seguimiento.

### Path Parameters

| Parámetro | Tipo | Requerido | Descripción |
|-----------|------|-----------|-------------|
| id | number | Sí | Identificador del seguimiento |

### Response — 204 No Content

No se retorna un cuerpo en la respuesta.

## GET /zonas-despacho

Obtener zonas de despacho.

### Response — 200 OK

```json
[
  {
    "id": 1,
    "nombre": "Santiago Oriente"
  }
]
```

## GET /zonas-despacho/{id}

Obtener zona de despacho por ID.

### Path Parameters

| Parámetro | Tipo | Requerido | Descripción |
|-----------|------|-----------|-------------|
| id | number | Sí | Identificador de la zona |

### Response — 200 OK

```json
{
  "id": 1,
  "nombre": "Santiago Oriente"
}
```

## POST /zonas-despacho

Crear zona de despacho.

### Request Body

```json
{
  "nombre": "Santiago Oriente"
}
```

### Response — 201 Created

```json
{
  "id": 1,
  "nombre": "Santiago Oriente"
}
```

## PATCH /zonas-despacho/{id}

Actualizar zona de despacho.

### Path Parameters

| Parámetro | Tipo | Requerido | Descripción |
|-----------|------|-----------|-------------|
| id | number | Sí | Identificador de la zona |

### Request Body

```json
{
  "nombre": "Zona centro"
}
```

### Response — 200 OK

```json
{
  "id": 1,
  "nombre": "Zona centro"
}
```

## DELETE /zonas-despacho/{id}

Deshabilitar zona de despacho.

### Path Parameters

| Parámetro | Tipo | Requerido | Descripción |
|-----------|------|-----------|-------------|
| id | number | Sí | Identificador de la zona |

### Response — 200 OK

```json
{
  "id": 1,
  "nombre": "Santiago Oriente"
}
```
