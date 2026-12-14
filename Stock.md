# Stock

Servicio encargado de gestionar el stock disponible de los productos del ecommerce.

La consulta es pública. El administrador puede gestionar todos los productos y cada proveedor puede modificar los propios. Al crear un producto se utiliza `stock`. Para modificarlo después se utiliza `cantidad` en este servicio.

---

# Endpoints

- GET /stock/{productoId} - Obtener stock de un producto
- POST /stock - Establecer stock
- PATCH /stock/{productoId} - Actualizar stock de un producto
- DELETE /stock/{productoId} - Restablecer stock

---

# Modelo

## Stock

Representa el stock disponible de un producto.

| Campo | Tipo | Descripción |
|-------|-----:|-------------|
| `id` | `number` | Identificador único del registro de stock |
| `productoId` | `number` | Identificador del producto asociado |
| `cantidad` | `number` | Cantidad disponible del producto |
| `stockMinimo` | `number` | Cantidad mínima de stock antes de considerarlo bajo |

---

# DTOs

## CreateStockDto

DTO utilizado para establecer la cantidad y el mínimo de stock.

### Campos

| Campo | Tipo | Requerido | Descripción |
|-------|-----:|----------:|-------------|
| `productoId` | `number` | Sí | ID del producto asociado al stock |
| `cantidad` | `number` | Sí | Cantidad disponible del producto |
| `stockMinimo` | `number` | Sí | Cantidad mínima de stock antes de considerarlo bajo |

### Ejemplo de Request Body

````json
    {
      "productoId": 1,
      "cantidad": 50,
      "stockMinimo": 10
    }
````

## UpdateStockDto

DTO utilizado para actualizar parcialmente el stock de un producto.

Hereda todos los campos de CreateStockDto, pero todos son opcionales.

Esto permite modificar solamente los campos necesarios.

### Ejemplo de Request Body

````json
    {
      "cantidad": 25
    }
````

## StockResponseDto

DTO utilizado para representar la respuesta de los endpoints de Stock.

````json
    {
      "id": 1,
      "productoId": 1,
      "cantidad": 50,
      "stockMinimo": 10
    }
````

---

# Endpoints detallados

## GET /stock/{productoId}

Obtiene la información de stock asociada a un producto.

### Path Parameters

| Parámetro | Tipo | Requerido | Descripción |
|-----------|-----:|----------:|-------------|
| `productoId` | `number` | Sí | Identificador único del producto |

### Ejemplo de solicitud

````http
    GET /stock/1
````

### Response — 200 OK

````json
    {
      "id": 1,
      "productoId": 1,
      "cantidad": 50,
      "stockMinimo": 10
    }
````

### Response — 400 Bad Request

El ID del producto proporcionado no es válido.

````json
    {
      "statusCode": 400,
      "message": "El ID del producto no es válido."
    }
````

### Response — 404 Not Found

El producto no existe.

````json
    {
      "statusCode": 404,
      "message": "El producto no existe."
    }
````

## POST /stock

Establece la cantidad y el mínimo para un producto existente.

### Request Body

Utiliza CreateStockDto.

````json
    {
      "productoId": 1,
      "cantidad": 50,
      "stockMinimo": 10
    }
````

### Response — 201 Created

````json
    {
      "id": 1,
      "productoId": 1,
      "cantidad": 50,
      "stockMinimo": 10
    }
````

### Response — 400 Bad Request

Los datos enviados no son válidos.

````json
    {
      "statusCode": 400,
      "message": "Los datos del stock no son válidos."
    }
````

### Response — 404 Not Found

El producto asociado no existe.

````json
    {
      "statusCode": 404,
      "message": "El producto no existe."
    }
````

### Response — 403 Forbidden

El usuario no puede gestionar el stock del producto.

## PATCH /stock/{productoId}

Actualiza parcialmente la información de stock de un producto existente.

### Path Parameters

| Parámetro | Tipo | Requerido | Descripción |
|-----------|-----:|----------:|-------------|
| `productoId` | `number` | Sí | Identificador único del producto |

### Request Body

Utiliza UpdateStockDto. Todos los campos son opcionales.

````json
    {
      "cantidad": 25,
      "stockMinimo": 5
    }
````

También es posible actualizar solamente un campo.

````json
    {
      "cantidad": 25
    }
````

### Response — 200 OK

````json
    {
      "id": 1,
      "productoId": 1,
      "cantidad": 25,
      "stockMinimo": 5
    }
````

### Response — 400 Bad Request

El ID o los datos enviados no son válidos.

````json
    {
      "statusCode": 400,
      "message": "El ID o los datos del stock no son válidos."
    }
````

### Response — 404 Not Found

El producto no existe.

````json
    {
      "statusCode": 404,
      "message": "El producto no existe."
    }
````

## DELETE /stock/{productoId}

Establece la cantidad y el stock mínimo en cero. El producto se conserva.

### Path Parameters

| Parámetro | Tipo | Requerido | Descripción |
|-----------|-----:|----------:|-------------|
| `productoId` | `number` | Sí | Identificador único del producto |

### Ejemplo de solicitud

````http
    DELETE /stock/1
````

### Response — 204 No Content

Se restablecieron ambos valores.

No se retorna un cuerpo en la respuesta.

### Response — 400 Bad Request

El ID del producto proporcionado no es válido.

````json
    {
      "statusCode": 400,
      "message": "El ID del producto no es válido."
    }
````

### Response — 404 Not Found

El producto no existe.

````json
    {
      "statusCode": 404,
      "message": "El producto no existe."
    }
````
