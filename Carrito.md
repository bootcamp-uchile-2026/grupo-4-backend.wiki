# Carrito

Servicio encargado de gestionar los productos del carrito del usuario autenticado.

El campo `itemId` identifica al producto. POST suma unidades y PATCH fija la cantidad. El cuerpo recibe `quantity`. La respuesta del ítem usa `cantidad` y el carrito completo usa `quantity`.

Todas las operaciones requieren un token JWT.

# Endpoints

- `GET /carrito` - Obtener carrito
- `DELETE /carrito` - Vaciar carrito
- `GET /carrito/items` - Obtener ítems del carrito
- `POST /carrito/items` - Agregar producto al carrito
- `GET /carrito/items/{itemId}` - Obtener ítem del carrito por producto
- `PATCH /carrito/items/{itemId}` - Actualizar cantidad de un producto del carrito
- `DELETE /carrito/items/{itemId}` - Quitar producto del carrito

# Modelo

## CartResponseDto

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `cartId` | `number` | Sí | Identificador único del carrito |
| `userId` | `number` | Sí | Identificador del usuario propietario del carrito |
| `items` | `CartItemResponseDto[]` | Sí | Productos incluidos en el carrito |
| `totalItems` | `number` | Sí | Cantidad total de productos en el carrito |
| `totalPrice` | `number` | Sí | Precio total de los productos del carrito |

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

## ItemsCarritoResponseDto

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `itemId` | `number` | Sí | Identificador único del producto |
| `itemName` | `string` | Sí | Nombre del producto |
| `unitPrice` | `number` | Sí | Precio unitario vigente (con descuento si aplica) |
| `cantidad` | `number` | Sí | Cantidad de unidades del producto en el carrito |
| `subtotal` | `number` | Sí | Subtotal correspondiente al producto (precio unitario × cantidad) |
| `tipoConservacion` | `string` | Sí | Tipo de conservación del producto (define el tipo de despacho) (Ambiente, Refrigerado, Congelado) |

# DTOs

## CreateItemsCarritoDto

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `itemId` | `number` | Sí | Identificador único del producto |
| `quantity` | `number` | Sí | Cantidad de unidades del producto a agregar al carrito |

## UpdateItemsCarritoDto

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `quantity` | `number` | Sí | Nueva cantidad de unidades del producto en el carrito |

# Endpoints detallados

## GET /carrito

Obtiene el carrito actual del usuario con sus ítems y totales. Si aún no tiene carrito, se crea vacío.

### Response — 200 OK

```json
{
  "cartId": 1,
  "userId": 2,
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
  "totalPrice": 9000
}
```

## DELETE /carrito

Elimina todos los productos del carrito del usuario. Es idempotente.

### Response — 204 No Content

Carrito vaciado correctamente.

## GET /carrito/items

Lista los ítems del carrito del usuario con búsqueda, filtro por conservación, orden y paginación.

### Query Parameters

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `search` | `string` | No | Texto a buscar en el nombre del producto |
| `tipoConservacion` | `string` | No | Filtra por tipo de conservación del producto (Ambiente, Refrigerado, Congelado) |
| `sortBy` | `string` | No | Campo por el cual ordenar los ítems (itemName, unitPrice, quantity, subtotal) |
| `order` | `string` | No | Dirección del orden (ASC, DESC) |
| `page` | `number` | No | Número de página |
| `limit` | `number` | No | Cantidad de ítems por página |

### Response — 200 OK

```json
[
  {
    "itemId": 1,
    "itemName": "Mermelada de frutilla",
    "unitPrice": 4500,
    "cantidad": 2,
    "subtotal": 9000,
    "tipoConservacion": "Ambiente"
  }
]
```

| Código | Motivo |
|---|---|
| 400 | Los parámetros de búsqueda no son válidos. |

## POST /carrito/items

Agrega un producto al carrito. Si ya estaba, suma las unidades. Valida que el producto esté activo, vigente y con stock.

### Request Body

```json
{
  "itemId": 1,
  "quantity": 1
}
```

### Response — 201 Created

```json
{
  "itemId": 1,
  "itemName": "Mermelada de frutilla",
  "unitPrice": 4500,
  "cantidad": 1,
  "subtotal": 4500,
  "tipoConservacion": "Ambiente"
}
```

| Código | Motivo |
|---|---|
| 400 | Datos inválidos o se supera el máximo de 99 unidades. |
| 404 | Producto no encontrado. |
| 409 | El producto no está disponible o no hay stock suficiente. |

## GET /carrito/items/{itemId}

Obtiene un ítem del carrito mediante el id del producto.

### Path Parameters

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `itemId` | `number` | Sí | Identificador del producto dentro del carrito |

### Response — 200 OK

```json
{
  "itemId": 2,
  "itemName": "Mermelada de frutilla",
  "unitPrice": 5990,
  "cantidad": 2,
  "subtotal": 11980,
  "tipoConservacion": "Ambiente"
}
```

| Código | Motivo |
|---|---|
| 404 | El producto no está en tu carrito. |

## PATCH /carrito/items/{itemId}

Fija la cantidad de unidades del producto en el carrito.

### Path Parameters

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `itemId` | `number` | Sí | Identificador del producto dentro del carrito |

### Request Body

```json
{
  "quantity": 5
}
```

### Response — 200 OK

```json
{
  "itemId": 1,
  "itemName": "Mermelada de frutilla",
  "unitPrice": 4500,
  "cantidad": 2,
  "subtotal": 9000,
  "tipoConservacion": "Ambiente"
}
```

| Código | Motivo |
|---|---|
| 400 | La cantidad no es válida. |
| 404 | El producto no está en tu carrito. |
| 409 | El producto no está disponible o no hay stock suficiente. |

## DELETE /carrito/items/{itemId}

Elimina un producto del carrito. Para vaciarlo, usa DELETE /carrito.

### Path Parameters

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `itemId` | `number` | Sí | Identificador del producto dentro del carrito |

### Response — 204 No Content

Producto quitado correctamente.

| Código | Motivo |
|---|---|
| 404 | El producto no está en tu carrito. |
