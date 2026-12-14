# Despachos

[Inicio](Home) · [Swagger](https://13-184-190-150.sslip.io/api) · **1.2.0**

Una zona identifica una cobertura de reparto. El despacho se vincula con un pedido y el seguimiento con un despacho. Un pedido solo puede tener un despacho. Para reconstruir la entrega, consulta `GET /despachos?pedidoId=12` y luego `GET /seguimientos-despacho?despachoId=3` sustituyendo los ID. La existencia de estas rutas no implica que [Pedidos](Pedidos) complete compras.

## Crear un despacho · ejemplo

```json
{
  "pedidoId": 12,
  "zonaId": 2
}
```

## Operaciones

| Método y ruta | Acceso | Entrada | Respuesta |
|---|---|---|---|
| `POST /despachos` | Sin JWT | JSON · `CreateDespachoDto` | 201 · `DespachoResponseDto` |
| `GET /despachos` | Sin JWT | Consulta · `pedidoId`, `estado` | 200 · `DespachoResponseDto[]` |
| `GET /despachos/{id}` | Sin JWT | — | 200 · `DespachoResponseDto` |
| `PATCH /despachos/{id}` | Sin JWT | JSON · `UpdateDespachoDto` | 200 · `DespachoResponseDto` |
| `DELETE /despachos/{id}` | Sin JWT | — | 204 · `sin cuerpo` |
| `POST /seguimientos-despacho` | Sin JWT | JSON · `CreateSeguimientoDespachoDto` | 201 · `SeguimientoDespachoResponseDto` |
| `GET /seguimientos-despacho` | Sin JWT | Consulta · `despachoId` | 200 · `SeguimientoDespachoResponseDto[]` |
| `GET /seguimientos-despacho/{id}` | Sin JWT | — | 200 · `SeguimientoDespachoResponseDto` |
| `PATCH /seguimientos-despacho/{id}` | Sin JWT | JSON · `UpdateSeguimientoDespachoDto` | 200 · `SeguimientoDespachoResponseDto` |
| `DELETE /seguimientos-despacho/{id}` | Sin JWT | — | 204 · `sin cuerpo` |
| `POST /zonas-despacho` | Sin JWT | JSON · `CreateZonaDespachoDto` | 201 · `ZonaDespachoResponseDto` |
| `GET /zonas-despacho` | Sin JWT | — | 200 · `ZonaDespachoResponseDto[]` |
| `GET /zonas-despacho/{id}` | Sin JWT | — | 200 · `ZonaDespachoResponseDto` |
| `PATCH /zonas-despacho/{id}` | Sin JWT | JSON · `UpdateZonaDespachoDto` | 200 · `ZonaDespachoResponseDto` |
| `DELETE /zonas-despacho/{id}` | Sin JWT | — | 200 · `ZonaDespachoResponseDto` |

## Campos de entrada y salida

En las entradas, `*` marca los campos obligatorios del DTO. En PATCH envía únicamente los cambios. Los corchetes `[]` indican un arreglo.

### CreateDespachoDto

| Campo | Tipo | Restricción o valores |
|---|---|---|
| `pedidoId` `*` | `number` | — |
| `zonaId` | `number` | — |

### DespachoResponseDto

| Campo | Tipo | Restricción o valores |
|---|---|---|
| `id` | `number` | — |
| `pedidoId` | `number` | — |
| `zonaId` | `number o null` | — |
| `estado` | `string` | `PENDIENTE`, `EN_PREPARACION`, `EN_CAMINO`, `ENTREGADO`, `CANCELADO` |

### UpdateDespachoDto

| Campo | Tipo | Restricción o valores |
|---|---|---|
| `pedidoId` | `number` | — |
| `zonaId` | `number` | — |
| `estado` | `string` | `PENDIENTE`, `EN_PREPARACION`, `EN_CAMINO`, `ENTREGADO`, `CANCELADO` |

### CreateSeguimientoDespachoDto

| Campo | Tipo | Restricción o valores |
|---|---|---|
| `despachoId` `*` | `number` | — |
| `estado` `*` | `string` | `EN_PREPARACION`, `DESPACHADO`, `EN_TRANSITO`, `EN_REPARTO`, `ENTREGADO`, `ENTREGA_FALLIDA` |
| `descripcion` `*` | `string` | — |

### SeguimientoDespachoResponseDto

| Campo | Tipo | Restricción o valores |
|---|---|---|
| `id` | `number` | — |
| `despachoId` | `number` | — |
| `estado` | `string` | `EN_PREPARACION`, `DESPACHADO`, `EN_TRANSITO`, `EN_REPARTO`, `ENTREGADO`, `ENTREGA_FALLIDA` |
| `descripcion` | `string` | — |
| `fecha` | `date-time` | — |

### UpdateSeguimientoDespachoDto

| Campo | Tipo | Restricción o valores |
|---|---|---|
| `despachoId` | `number` | — |
| `estado` | `string` | `EN_PREPARACION`, `DESPACHADO`, `EN_TRANSITO`, `EN_REPARTO`, `ENTREGADO`, `ENTREGA_FALLIDA` |
| `descripcion` | `string` | — |

### CreateZonaDespachoDto

| Campo | Tipo | Restricción o valores |
|---|---|---|
| `nombre` `*` | `string` | — |

### ZonaDespachoResponseDto

| Campo | Tipo | Restricción o valores |
|---|---|---|
| `id` | `number` | — |
| `nombre` | `string` | — |

### UpdateZonaDespachoDto

| Campo | Tipo | Restricción o valores |
|---|---|---|
| `nombre` | `string` | — |
