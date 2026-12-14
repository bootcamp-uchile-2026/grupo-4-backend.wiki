# Reseñas

[Inicio](Home) · [Swagger](https://13-184-190-150.sslip.io/api) · **1.2.0**

Las consultas son públicas. Para publicar se requiere una cuenta CLIENTE. El JWT identifica al autor. Se permite una reseña por cliente y producto activo. Los duplicados devuelven 409. **En la versión 1.2.0 aún se puede reseñar sin acreditar una compra ni una entrega.**

```json
{"productoId":2,"titulo":"Buen sabor","estrellas":5,"detalle":"Muy fresco"}
```

Las estrellas son enteros de 1 a 5. Solo el autor puede editar. El autor o ADMIN pueden eliminar. Tras un cambio, vuelve a consultar el producto para actualizar el promedio y la cantidad de reseñas.

## Operaciones

| Método y ruta | Acceso | Entrada | Respuesta |
|---|---|---|---|
| `POST /resenas` | CLIENTE | JSON · `CreateResenaDto` | 201 · `ResenaResponseDto` |
| `GET /resenas` | Sin JWT | Consulta · `productoId`, `clienteId` | 200 · `ResenaResponseDto[]` |
| `GET /resenas/{id}` | Sin JWT | — | 200 · `ResenaResponseDto` |
| `PATCH /resenas/{id}` | Autor | JSON · `UpdateResenaDto` | 200 · `ResenaResponseDto` |
| `DELETE /resenas/{id}` | Autor o ADMIN | — | 204 · `sin cuerpo` |

## Campos de entrada y salida

En las entradas, `*` marca los campos obligatorios del DTO. En PATCH envía únicamente los cambios. Los corchetes `[]` indican un arreglo.

### CreateResenaDto

| Campo | Tipo | Restricción o valores |
|---|---|---|
| `productoId` `*` | `number` | — |
| `titulo` `*` | `string` | — |
| `detalle` | `string` | admite null |
| `estrellas` `*` | `number` | mín. 1, máx. 5 |

### ResenaResponseDto

| Campo | Tipo | Restricción o valores |
|---|---|---|
| `id` | `number` | mín. 1 |
| `clienteId` | `number` | mín. 1 |
| `productoId` | `number` | mín. 1 |
| `titulo` | `string` | — |
| `detalle` | `string` | — |
| `estrellas` | `number` | mín. 1, máx. 5 |

### UpdateResenaDto

| Campo | Tipo | Restricción o valores |
|---|---|---|
| `titulo` | `string` | — |
| `detalle` | `string` | admite null |
| `estrellas` | `number` | mín. 1, máx. 5 |
