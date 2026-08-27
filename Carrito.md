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
| productId | string | Identificador único del ítem |
| productName | string | Nombre del producto |
| unitPrice | number | Precio de una unidad del producto |
| quantity | number | Cantidad de productos en el carro |

## DTOs

### AddCartItemDTO

DTO para agregar un producto al carrito.

#### Campos

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| productId | number | Sí | Identificador del producto |
| quantity | number | Sí | Agregar producto |

#### Ejemplo de Request Body

```json
{
  "productId": "0402",
  "quantity": "002",
}
```

### UpdateCartItemDTO

DTO para actualizar la cantidad de un ítem.

Hereda los campos de AddCartItemDTO

#### Ejemplo de Request Body

```json
{
  "quantity": "005",
}
```

### CartItemDTO

DTO de un ítem tal como se devuelve en las respuestas.

#### Campos

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| productId | number | Sí | Identificador del producto |
| productName | string | Sí | Nombre del producto |
| unitPrice | number | No | Precio del producto |
| quantity | number | No | Cantidad del producto |
| subtotal | number | No | Cantidad total de los productos |

#### Ejemplo de Request Body

```json
{
  "productId": "0405",
  "productName": "Vino Los Portales",
  "unitPrice": "003",

}
```
