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
  "itemId": 0402,
  "quantity": 002,
}
```

### UpdateCartItemDTO

DTO para actualizar la cantidad de un ítem.

Hereda los campos de AddCartItemDTO

#### Ejemplo de Request Body

```json
{
  "quantity": 005,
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
  "itemId": 0405,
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
    "itemId": 0402,
    "itemName": "Vino Los Portales",
    "unitPrice": 19990,
    "quantity": 008,
  },
  {
    "itemId": 0404,
    "itemName": "Vino Los Comensales",
    "unitPrice": 24990,
    "quantity": 010,
  }
]
````
## POST /cart/items

Agrega un producto al carrito

### Request Body

Utiliza AddCartItemDTO.

````json
{
  "itemId": 0404,
  "quantity": 002,
}
````

### Response — 201 Created

````json
{
    "itemId": 0404,
    "itemName": "Vino Los Comensales",
    "unitPrice": 24990,
    "quantity": 002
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
  "quantity": 002
}
````

### Response — 200 OK

````json
{
  "itemId": 0404,
  "nombre": "Esencial"
}
````


