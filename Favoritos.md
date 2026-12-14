# Favoritos

Servicio encargado de gestionar la lista de productos favoritos del usuario dentro del ecommerce.

El servicio permite consultar los productos favoritos, agregar un producto a la lista y eliminarlo de ella.

Cada cuenta tiene su propia lista. La API obtiene el usuario del token JWT. Los productos destacados de la tienda se consultan en [Productos](Productos) mediante el filtro `destacado=true`.

# Endpoints

- `GET /usuarios/me/favoritos` - Obtener lista de productos favoritos
- `POST /usuarios/me/favoritos` - Agregar un producto a favoritos
- `DELETE /usuarios/me/favoritos/{productoId}` - Eliminar un producto de favoritos

# Modelo

## Favorito

Representa un producto incluido en la lista de favoritos.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| usuarioId | number | Identificador del usuario autenticado |
| productoId | number | Identificador del producto agregado a favoritos |

## DTOs

### CreateFavoritoDto

DTO utilizado para agregar un producto activo a favoritos.

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| productoId | number | Sí | Identificador entero positivo del producto |

#### Ejemplo de Request Body

```json
{
  "productoId": 1
}
```

### FavoritoResponseDto

DTO utilizado para representar el producto agregado a la lista.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| productoId | number | Identificador del producto |

#### Ejemplo de Response Body

```json
{
  "productoId": 1
}
```

# Endpoints detallados

## GET /usuarios/me/favoritos

Obtiene los identificadores de los productos activos que el usuario agregó a favoritos.

### Response — 200 OK

```json
[1, 3]
```

## POST /usuarios/me/favoritos

Agrega un producto a la lista de favoritos del usuario.

### Request Body

Utiliza `CreateFavoritoDto`.

```json
{
  "productoId": 1
}
```

### Response — 201 Created

```json
{
  "productoId": 1
}
```

### Response — 400 Bad Request

El identificador del producto no es válido.

### Response — 404 Not Found

El producto no existe o está inactivo.

### Response — 409 Conflict

El producto ya está en la lista del usuario.

## DELETE /usuarios/me/favoritos/{productoId}

Elimina un producto de la lista de favoritos del usuario.

### Path Parameters

| Parámetro | Tipo | Requerido | Descripción |
|-----------|------|-----------|-------------|
| productoId | number | Sí | Identificador del producto que se desea eliminar. Se valida como número entero mediante `ParseIntPipe`. |

### Ejemplo de solicitud

```http
DELETE /usuarios/me/favoritos/1
```

### Response — 204 No Content

No se retorna un cuerpo en la respuesta.

### Response — 400 Bad Request

Se produce cuando `productoId` no tiene un formato de número entero válido.

La estructura concreta del mensaje depende del manejo de errores configurado en la aplicación.

### Response — 404 Not Found

El producto no está en la lista de favoritos del usuario.
