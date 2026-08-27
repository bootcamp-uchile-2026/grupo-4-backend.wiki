# Carrito

Servicio para obtener el estado actual del carrito del usuario.

# Endpoints

* `GET (/cart)` - Obtener información del carrito
* `POST (/cart/items)` - Agrega un producto al carrito
* `PUT (/cart/items/{itemId})` - Cambio de la cantidad de un producto ya agregado
* `DELETE (/cart/items/{itemId})` - Quitar un producto puntual del carrito
* `DELETE (/cart)` - Vaciar carrito completo

# Modelo

## Carrito

| Campo | Tipo | Descripción |
|-------|------|-------------|
| itemId | number | Identificador único del ítem |
| itemName | string | Nombre del producto |
| unitPrice | number | Precio de una unidad del producto |
| quantity | number | Cantidad de productos en el carro |

## DTOs

## CartDTO

DTO del carrito completo

#### Campos

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| cartId | number | Sí | Identificador del carrito |
| userId | number | Sí | Identificador del usuario |
| items | CartItemDTO[] | Sí | Productos incluidos en el carrito |
| totalItems |number | No | Cantidad de productos incluidos en el carrito |
| totalPrice |number | No | Precio total por productos incluidos en el carrito |

#### Ejemplo de Request Body

```json
{
  "cartId": 1,
  "userId": 1,
  "items": [1, 2, 4, 7],
  "totalItems": 4,
  "totalPrice": 82990,
}
```

### AddCartItemDTO

DTO para agregar un producto al carrito.

#### Campos

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| itemId | number | Sí | Identificador del producto |
| quantity | number | Sí | Agregar producto |

#### Ejemplo de Request Body

```json
{
  "itemId": 2,
  "quantity": 2,
}
```

### UpdateCartItemDTO

DTO para actualizar la cantidad de un ítem.

Hereda los campos de AddCartItemDTO

#### Ejemplo de Request Body

```json
{
  "quantity": 5,
}
```

### CartItemDTO

DTO de un ítem tal como se devuelve en las respuestas.

#### Campos

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| itemId | number | Sí | Identificador del producto |
| itemName | string | Sí | Nombre del producto |
| unitPrice | number | No | Precio del producto |
| quantity | number | No | Cantidad del producto |
| subtotal | number | No | Cantidad total de los productos |

#### Ejemplo de Request Body

```json
{
  "itemId": 5,
  "itemName": "Vino Los Portales",
  "unitPrice": 19990,

}
```

# Endpoints detallados

## GET /cart

Obtener información del carrito

### Response — 200 OK

````json
[
  {
    "itemId": 2,
    "itemName": "Vino Los Portales",
    "unitPrice": 19990,
    "quantity": 8,
  },
  {
    "itemId": 4,
    "itemName": "Vino Los Comensales",
    "unitPrice": 24990,
    "quantity": 10,
  }
]
````
## POST /cart/items

Agrega un producto al carrito

### Request Body

Utiliza AddCartItemDTO.

````json
{
  "itemId": 4,
  "quantity": 2,
}
````

### Response — 201 Created

````json
{
    "itemId": 4,
    "itemName": "Vino Los Comensales",
    "unitPrice": 24990,
    "quantity": 2
}
````
### Response — 400 Bad Request

Los datos enviados no son válidos.

````json
{
  "statusCode": 400,
  "message": "Los datos de la compra no son válidos."
}
````
## PUT /cart/items/{itemId}

Cambio de la cantidad de un producto ya agregado

### Path Parameters

| Parámetro | Tipo | Requerido | Descripción |
|-----------|-----:|----------:|-------------|
|quantity   |number | Sí |Cantidad de items|

### Request Body

Utiliza UpdateCartItemDTO.

````json
{
  "quantity": 2
}
````

### Response — 200 OK

````json
{
  "itemId": 4,
  "quantity": 2
}
````

### Response — 400 Bad Request

El ID o los datos enviados no son válidos.

````json
{
  "statusCode": 400,
  "message": "El ID o los datos del producto no son válidos."
}
````

### Response — 404 Not Found

El producto no existe.

````json
{
  "statusCode": 404,
  "message": "Producto no encontrado."
}
````

## DELETE /cart/items/{itemId}

Quitar un producto puntual del carrito

### Path Parameters

| Parámetro | Tipo | Requerido | Descripción |
|-----------|-----:|----------:|-------------|
|itemId |number |Sí	| Identificador único del producto|

### Ejemplo de solicitud

````html
DELETE /cart/items/1
````

### Response — 204 No Content

El producto fue eliminado correctamente.

No se retorna un cuerpo en la respuesta.

### Response — 400 Bad Request

El ID proporcionado no es válido.

````json
{
  "statusCode": 400,
  "message": "El ID del producto no es válido."
}
````

### Response — 404 Not Found

La suscripción no existe.

````json
{
  "statusCode": 404,
  "message": "Producto no encontrado."
}
````

## DELETE /cart

Vaciar carrito completo. Utiliza CartDTO.

### Path Parameters

| Parámetro | Tipo | Requerido | Descripción |
|-----------|-----:|----------:|-------------|
|cartId |number |Sí	| Identificador único del carrito|

### Ejemplo de solicitud

````html
DELETE /cart/1
````

### Response — 204 No Content

El carrito fue eliminado correctamente.

No se retorna un cuerpo en la respuesta.

### Response — 400 Bad Request

El ID proporcionado no es válido.

````json
{
  "statusCode": 400,
  "message": "El ID del carrito no es válido."
}
````

### Response — 404 Not Found

El carrito no existe.

````json
{
  "statusCode": 404,
  "message": "Carrito no encontrado."
}
````

