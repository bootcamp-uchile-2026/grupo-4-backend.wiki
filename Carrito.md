# Carrito

[Inicio](Home) · [Swagger](https://13-184-190-150.sslip.io/api) · **1.2.0**

**Simulación en 1.2.0.** El controlador devuelve objetos vacíos o respuestas sin contenido. No guarda el carrito. Los modelos siguientes describen el contrato previsto. Para variar una cantidad, el método registrado es PATCH, con el ID del ítem en la ruta.

## Ejemplo de entrada para agregar un ítem · ejemplo

```json
{
  "itemId": 2,
  "quantity": 1
}
```

## Operaciones

| Método y ruta | Acceso | Entrada | Respuesta |
|---|---|---|---|
| `GET /carrito` | Sin JWT | — | 200 · `CartResponseDto` |
| `DELETE /carrito` | Sin JWT | — | 204 · `sin cuerpo` |
| `POST /carrito/items` | Sin JWT | JSON · `AddCartItemDto` | 201 · `CartItemResponseDto` |
| `PATCH /carrito/items/{itemId}` | Sin JWT | JSON · `UpdateCartItemDto` | 200 · `CartItemResponseDto` |
| `DELETE /carrito/items/{itemId}` | Sin JWT | — | 204 · `sin cuerpo` |

## Campos de entrada y salida

En las entradas, `*` marca los campos obligatorios del DTO. En PATCH envía únicamente los cambios. Los corchetes `[]` indican un arreglo.

### CartResponseDto

| Campo | Tipo | Restricción o valores |
|---|---|---|
| `cartId` | `number` | mín. 1 |
| `userId` | `number` | mín. 1 |
| `items` | `CartItemResponseDto[]` | — |
| `totalItems` | `number` | mín. 0 |
| `totalPrice` | `number` | mín. 0 |

### AddCartItemDto

| Campo | Tipo | Restricción o valores |
|---|---|---|
| `itemId` `*` | `number` | mín. 1 |
| `quantity` `*` | `number` | mín. 1 |

### CartItemResponseDto

| Campo | Tipo | Restricción o valores |
|---|---|---|
| `itemId` | `number` | mín. 1 |
| `itemName` | `string` | — |
| `unitPrice` | `number` | mín. 0 |
| `quantity` | `number` | mín. 1 |
| `subtotal` | `number` | mín. 0 |

### UpdateCartItemDto

| Campo | Tipo | Restricción o valores |
|---|---|---|
| `itemId` `*` | `number` | mín. 1 |
| `quantity` `*` | `number` | mín. 1 |
