# Favoritos

[Inicio](Home) · [Swagger](https://13-184-190-150.sslip.io/api) · **1.2.0**

Cada sesión accede a la lista de su usuario, sea CLIENTE, PROVEEDOR o ADMIN. El servidor obtiene la identidad del JWT.

1. Consulta la lista. Un ejemplo de respuesta es `[3,8]`. Úsala para marcar los corazones del catálogo.
2. Para agregar el producto 4 envía `{"productoId":4}` por POST. La respuesta 201 contiene `{"productoId":4}`. Repetir la operación devuelve 409.
3. Para quitarlo usa `DELETE /usuarios/me/favoritos/4`. El éxito devuelve 204. Si el producto no pertenece a la lista se devuelve 404.

Para la portada de la tienda usa `GET /productos?destacado=true`. Los destacados son comunes a todos los clientes.

## Operaciones

| Método y ruta | Acceso | Entrada | Respuesta |
|---|---|---|---|
| `GET /usuarios/me/favoritos` | JWT | — | 200 · `integer[]` |
| `POST /usuarios/me/favoritos` | JWT | JSON · `CreateFavoritoDto` | 201 · `FavoritoResponseDto` |
| `DELETE /usuarios/me/favoritos/{productoId}` | JWT | — | 204 · `sin cuerpo` |

## Campos de entrada y salida

En las entradas, `*` marca los campos obligatorios del DTO. En PATCH envía únicamente los cambios. Los corchetes `[]` indican un arreglo.

### CreateFavoritoDto

| Campo | Tipo | Restricción o valores |
|---|---|---|
| `productoId` `*` | `number` | mín. 1 |

### FavoritoResponseDto

| Campo | Tipo | Restricción o valores |
|---|---|---|
| `productoId` | `number` | mín. 1 |
