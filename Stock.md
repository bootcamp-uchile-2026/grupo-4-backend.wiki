# Stock

[Inicio](Home) · [Swagger](https://13-184-190-150.sslip.io/api) · **1.2.0**

La consulta es pública. ADMIN puede gestionar cualquier producto y PROVEEDOR solo los propios. En el alta del producto se usan `stock` y `stockMinimo`. Después, para marcar el producto 8 como agotado, envía `{"cantidad":0}` a `PATCH /stock/8`. Enviar `cantidad` a `PATCH /productos/8` produce un 400.

Si incluyes `productoId` en el PATCH debe coincidir con la ruta. El DELETE deja la cantidad y el mínimo en cero y conserva el producto.

## Respuesta de consulta · ejemplo

```json
{
  "id": 8,
  "productoId": 8,
  "cantidad": 0,
  "stockMinimo": 3
}
```

## Operaciones

| Método y ruta | Acceso | Entrada | Respuesta |
|---|---|---|---|
| `GET /stock/{productoId}` | Sin JWT | — | 200 · `StockResponseDto` |
| `PATCH /stock/{productoId}` | ADMIN o proveedor titular | JSON · `UpdateStockDto` | 200 · `StockResponseDto` |
| `DELETE /stock/{productoId}` | ADMIN o proveedor titular | — | 204 · `sin cuerpo` |
| `POST /stock` | ADMIN o proveedor titular | JSON · `CreateStockDto` | 201 · `StockResponseDto` |

## Campos de entrada y salida

En las entradas, `*` marca los campos obligatorios del DTO. En PATCH envía únicamente los cambios. Los corchetes `[]` indican un arreglo.

### StockResponseDto

| Campo | Tipo | Restricción o valores |
|---|---|---|
| `id` | `number` | — |
| `productoId` | `number` | — |
| `cantidad` | `number` | mín. 0 |
| `stockMinimo` | `number` | mín. 0 |

### UpdateStockDto

| Campo | Tipo | Restricción o valores |
|---|---|---|
| `productoId` | `number` | — |
| `cantidad` | `number` | mín. 0 |
| `stockMinimo` | `number` | mín. 0 |

### CreateStockDto

| Campo | Tipo | Restricción o valores |
|---|---|---|
| `productoId` `*` | `number` | — |
| `cantidad` `*` | `number` | mín. 0 |
| `stockMinimo` `*` | `number` | mín. 0 |
