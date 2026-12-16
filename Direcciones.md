# Direcciones

Servicio encargado de gestionar las direcciones del usuario autenticado.

Los datos de despacho permiten seleccionar una dirección predeterminada y registrar información del receptor. Utiliza el identificador de la dirección en [Checkout](Checkout).

Todas las operaciones requieren un token JWT.

# Endpoints

- `GET /direcciones` - Obtener mis direcciones
- `POST /direcciones` - Crear dirección
- `GET /direcciones/{id}` - Obtener dirección por ID
- `PATCH /direcciones/{id}` - Actualizar dirección
- `DELETE /direcciones/{id}` - Eliminar dirección
- `GET /datos-despacho` - Obtener mis direcciones de despacho
- `POST /datos-despacho` - Crear nueva dirección de despacho
- `GET /datos-despacho/predeterminada` - Dirección de despacho predeterminada
- `PATCH /datos-despacho/predeterminada` - Actualizar dirección de despacho predeterminada
- `GET /datos-despacho/{id}` - Dirección de despacho por ID
- `PATCH /datos-despacho/{id}` - Actualizar dirección de despacho por ID
- `DELETE /datos-despacho/{id}` - Eliminar dirección de despacho por ID

# Modelo

## DireccionResponseDto

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `id` | `number` | Sí | Identificador único de la dirección |
| `calle` | `string` | Sí | Nombre de la calle |
| `numero` | `string` | Sí | Número de la dirección |
| `comuna` | `string` | Sí | Comuna de la dirección |
| `ciudad` | `string` | Sí | Ciudad de la dirección |
| `region` | `string` | Sí | Región de la dirección |
| `esPredeterminado` | `boolean` | Sí | Indica si es la dirección predeterminada del usuario |

## DatoDespachoResponseDto

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `id` | `number` | Sí | Identificador único de la dirección |
| `calle` | `string` | Sí | Nombre de la calle |
| `numero` | `string` | Sí | Número de la dirección |
| `comuna` | `string` | Sí | Comuna de la dirección |
| `ciudad` | `string` | Sí | Ciudad de la dirección |
| `region` | `string` | Sí | Región de la dirección |
| `esPredeterminado` | `boolean` | Sí | Indica si es la dirección predeterminada del usuario |
| `alias` | `object` | Sí | Nombre para identificar esta dirección |
| `nombreReceptor` | `object` | Sí | Nombre de quien recibe el pedido |
| `telefono` | `object` | Sí | Teléfono de contacto |
| `instrucciones` | `object` | Sí | Indicaciones para el repartidor |

# DTOs

## CreateDireccionDto

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `calle` | `string` | Sí | Nombre de la calle |
| `numero` | `string` | Sí | Número de la dirección |
| `comuna` | `string` | Sí | Comuna de la dirección |
| `ciudad` | `string` | Sí | Ciudad de la dirección |
| `region` | `string` | Sí | Región de la dirección |

## UpdateDireccionDto

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `calle` | `string` | No | Nombre de la calle |
| `numero` | `string` | No | Número de la dirección |
| `comuna` | `string` | No | Comuna de la dirección |
| `ciudad` | `string` | No | Ciudad de la dirección |
| `region` | `string` | No | Región de la dirección |

## CreateDatoDespachoDto

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `calle` | `string` | Sí | Nombre de la calle |
| `numero` | `string` | Sí | Número de la dirección |
| `comuna` | `string` | Sí | Comuna de la dirección |
| `ciudad` | `string` | Sí | Ciudad de la dirección |
| `region` | `string` | Sí | Región de la dirección |
| `alias` | `string` | Sí | Nombre para identificar esta dirección |
| `nombreReceptor` | `string` | Sí | Nombre de la persona que recibirá el pedido |
| `telefono` | `string` | Sí | Teléfono de contacto para la entrega |
| `instrucciones` | `string` | No | Indicaciones para el repartidor |
| `esPredeterminado` | `boolean` | No | Marca esta dirección como la predeterminada del usuario |

## UpdateDatosDespachoDto

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `calle` | `string` | No | Nombre de la calle |
| `numero` | `string` | No | Número de la dirección |
| `comuna` | `string` | No | Comuna de la dirección |
| `ciudad` | `string` | No | Ciudad de la dirección |
| `region` | `string` | No | Región de la dirección |
| `alias` | `string` | No | Nombre para identificar esta dirección |
| `nombreReceptor` | `string` | No | Nombre de la persona que recibirá el pedido |
| `telefono` | `string` | No | Teléfono de contacto para la entrega |
| `instrucciones` | `string` | No | Indicaciones para el repartidor |
| `esPredeterminado` | `boolean` | No | Marca esta dirección como la predeterminada del usuario |

# Endpoints detallados

## GET /direcciones

Obtiene las direcciones del usuario autenticado. La predeterminada aparece primero.

### Response — 200 OK

```json
[
  {
    "id": 1,
    "calle": "Ruta",
    "numero": "100",
    "comuna": "Paine",
    "ciudad": "Paine",
    "region": "Metropolitana",
    "esPredeterminado": true
  }
]
```

## POST /direcciones

Crea una dirección para el usuario autenticado. La primera dirección queda como predeterminada.

### Request Body

```json
{
  "calle": "Av. Providencia",
  "numero": "1234",
  "comuna": "Providencia",
  "ciudad": "Santiago",
  "region": "Región Metropolitana"
}
```

### Response — 201 Created

```json
{
  "id": 1,
  "calle": "Ruta",
  "numero": "100",
  "comuna": "Paine",
  "ciudad": "Paine",
  "region": "Metropolitana",
  "esPredeterminado": true
}
```

| Código | Motivo |
|---|---|
| 400 | Los datos de la dirección no son válidos. |

## GET /direcciones/{id}

Obtiene una dirección propia mediante su identificador.

### Path Parameters

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `id` | `number` | Sí | Identificador único de la dirección |

### Response — 200 OK

```json
{
  "id": 1,
  "calle": "Ruta",
  "numero": "100",
  "comuna": "Paine",
  "ciudad": "Paine",
  "region": "Metropolitana",
  "esPredeterminado": true
}
```

| Código | Motivo |
|---|---|
| 400 | El ID de la dirección no es válido. |
| 404 | Dirección no encontrada. |

## PATCH /direcciones/{id}

Actualiza parcialmente los datos de una dirección propia.

### Path Parameters

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `id` | `number` | Sí | Identificador único de la dirección |

### Request Body

```json
{
  "calle": "Av. Providencia",
  "numero": "1234",
  "comuna": "Providencia",
  "ciudad": "Santiago",
  "region": "Región Metropolitana"
}
```

### Response — 200 OK

```json
{
  "id": 1,
  "calle": "Av. Providencia",
  "numero": "1234",
  "comuna": "Providencia",
  "ciudad": "Santiago",
  "region": "Región Metropolitana",
  "esPredeterminado": true
}
```

| Código | Motivo |
|---|---|
| 400 | El ID o los datos de la dirección no son válidos. |
| 404 | Dirección no encontrada. |

## DELETE /direcciones/{id}

Elimina una dirección propia. Si ya fue usada en pedidos se archiva (deja de mostrarse) para conservar el historial.

### Path Parameters

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `id` | `number` | Sí | Identificador único de la dirección |

### Response — 204 No Content

Dirección eliminada correctamente.

| Código | Motivo |
|---|---|
| 400 | El ID de la dirección no es válido. |
| 404 | Dirección no encontrada. |

## GET /datos-despacho

Obtener mis direcciones de despacho.

### Response — 200 OK

```json
[
  {
    "id": 1,
    "calle": "Ruta",
    "numero": "100",
    "comuna": "Paine",
    "ciudad": "Paine",
    "region": "Metropolitana",
    "esPredeterminado": true,
    "alias": null,
    "nombreReceptor": null,
    "telefono": null,
    "instrucciones": null
  }
]
```

| Código | Motivo |
|---|---|
| 404 | Dirección de despacho no encontrada. |

## POST /datos-despacho

Crear nueva dirección de despacho.

### Request Body

```json
{
  "calle": "Av. Providencia",
  "numero": "1234",
  "comuna": "Providencia",
  "ciudad": "Santiago",
  "region": "Región Metropolitana",
  "alias": "Casa",
  "nombreReceptor": "María González",
  "telefono": "+56987654321",
  "instrucciones": "Dejar con conserje. Producto refrigerado.",
  "esPredeterminado": false
}
```

### Response — 201 Created

```json
{
  "id": 1,
  "calle": "Av. Providencia",
  "numero": "1234",
  "comuna": "Providencia",
  "ciudad": "Santiago",
  "region": "Región Metropolitana",
  "esPredeterminado": true,
  "alias": "Casa",
  "nombreReceptor": "María González",
  "telefono": "+56987654321",
  "instrucciones": "Dejar con conserje. Producto refrigerado."
}
```

| Código | Motivo |
|---|---|
| 404 | Dirección de despacho no encontrada. |

## GET /datos-despacho/predeterminada

Dirección de despacho predeterminada.

### Response — 200 OK

```json
{
  "id": 1,
  "calle": "Ruta",
  "numero": "100",
  "comuna": "Paine",
  "ciudad": "Paine",
  "region": "Metropolitana",
  "esPredeterminado": true,
  "alias": null,
  "nombreReceptor": null,
  "telefono": null,
  "instrucciones": null
}
```

| Código | Motivo |
|---|---|
| 404 | Dirección de despacho no encontrada. |

## PATCH /datos-despacho/predeterminada

Actualizar dirección de despacho predeterminada.

### Request Body

```json
{
  "calle": "Av. Providencia",
  "numero": "1234",
  "comuna": "Providencia",
  "ciudad": "Santiago",
  "region": "Región Metropolitana",
  "alias": "Casa",
  "nombreReceptor": "María González",
  "telefono": "+56987654321",
  "instrucciones": "Dejar con conserje. Producto refrigerado.",
  "esPredeterminado": false
}
```

### Response — 200 OK

```json
{
  "id": 1,
  "calle": "Av. Providencia",
  "numero": "1234",
  "comuna": "Providencia",
  "ciudad": "Santiago",
  "region": "Región Metropolitana",
  "esPredeterminado": true,
  "alias": "Casa",
  "nombreReceptor": "María González",
  "telefono": "+56987654321",
  "instrucciones": "Dejar con conserje. Producto refrigerado."
}
```

| Código | Motivo |
|---|---|
| 404 | Dirección de despacho no encontrada. |

## GET /datos-despacho/{id}

Dirección de despacho por ID.

### Path Parameters

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `id` | `number` | Sí | — |

### Response — 200 OK

```json
{
  "id": 1,
  "calle": "Ruta",
  "numero": "100",
  "comuna": "Paine",
  "ciudad": "Paine",
  "region": "Metropolitana",
  "esPredeterminado": true,
  "alias": null,
  "nombreReceptor": null,
  "telefono": null,
  "instrucciones": null
}
```

| Código | Motivo |
|---|---|
| 404 | Dirección de despacho no encontrada. |

## PATCH /datos-despacho/{id}

Actualizar dirección de despacho por ID.

### Path Parameters

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `id` | `number` | Sí | — |

### Request Body

```json
{
  "calle": "Av. Providencia",
  "numero": "1234",
  "comuna": "Providencia",
  "ciudad": "Santiago",
  "region": "Región Metropolitana",
  "alias": "Casa",
  "nombreReceptor": "María González",
  "telefono": "+56987654321",
  "instrucciones": "Dejar con conserje. Producto refrigerado.",
  "esPredeterminado": false
}
```

### Response — 200 OK

```json
{
  "id": 1,
  "calle": "Av. Providencia",
  "numero": "1234",
  "comuna": "Providencia",
  "ciudad": "Santiago",
  "region": "Región Metropolitana",
  "esPredeterminado": true,
  "alias": "Casa",
  "nombreReceptor": "María González",
  "telefono": "+56987654321",
  "instrucciones": "Dejar con conserje. Producto refrigerado."
}
```

| Código | Motivo |
|---|---|
| 404 | Dirección de despacho no encontrada. |

## DELETE /datos-despacho/{id}

Eliminar dirección de despacho por ID.

### Path Parameters

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `id` | `number` | Sí | — |

### Response — 200 OK

```json
{
  "id": 1,
  "calle": "Av. Providencia",
  "numero": "1234",
  "comuna": "Providencia",
  "ciudad": "Santiago",
  "region": "Región Metropolitana",
  "esPredeterminado": true,
  "alias": "Casa",
  "nombreReceptor": "María González",
  "telefono": "+56987654321",
  "instrucciones": "Dejar con conserje. Producto refrigerado."
}
```

| Código | Motivo |
|---|---|
| 404 | Dirección de despacho no encontrada. |
