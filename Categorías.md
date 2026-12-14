# Categorías

[Inicio](Home) · [Swagger](https://13-184-190-150.sslip.io/api) · **1.2.0**

La lectura es pública. Solo ADMIN puede crear, editar y eliminar categorías. Usa `GET /categorias?nombre=fruta` para buscar y `GET /categorias/top?limite=3` para obtener las categorías con más productos asociados. Usa el ID de la categoría en el formulario de [Productos](Productos).

## Crear una categoría · ejemplo

```json
{
  "nombre": "Conservas"
}
```

## Operaciones

| Método y ruta | Acceso | Entrada | Respuesta |
|---|---|---|---|
| `GET /categorias` | Sin JWT | Consulta · `nombre` | 200 · `CategoriaResponseDto[]` |
| `POST /categorias` | ADMIN | JSON · `CreateCategoriaDto` | 201 · `CategoriaResponseDto` |
| `GET /categorias/top` | Sin JWT | Consulta · `limite` | 200 · `CategoriaResponseDto[]` |
| `GET /categorias/{id}` | Sin JWT | — | 200 · `CategoriaResponseDto` |
| `PATCH /categorias/{id}` | ADMIN | JSON · `UpdateCategoriaDto` | 200 · `CategoriaResponseDto` |
| `DELETE /categorias/{id}` | ADMIN | — | 204 · `sin cuerpo` |

## Campos de entrada y salida

En las entradas, `*` marca los campos obligatorios del DTO. En PATCH envía únicamente los cambios. Los corchetes `[]` indican un arreglo.

### CategoriaResponseDto

| Campo | Tipo | Restricción o valores |
|---|---|---|
| `id` | `number` | mín. 1 |
| `nombre` | `string` | — |

### CreateCategoriaDto

| Campo | Tipo | Restricción o valores |
|---|---|---|
| `nombre` `*` | `string` | longitud máx. 100 |

### UpdateCategoriaDto

| Campo | Tipo | Restricción o valores |
|---|---|---|
| `nombre` | `string` | longitud máx. 100 |
