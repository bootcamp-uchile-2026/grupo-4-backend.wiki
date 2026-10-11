# Reseñas

Servicio encargado de administrar todo lo que concierne a las reseñas de cada cliente.

El servicio permite ingresar, modificar y eliminar las reseñas de los clientes.

# Endpoints

- `GET (/resenas)` - Obtener reseñas
- `POST(/resenas)` - Crear reseña
- `PATCH (/resenas/{resenaId})` - Modificar parcialmente reseña
- `PUT(/resenas/{resenaId})` - Modificar totalmente reseña
- `DELETE (/resenas/{resenaId})` - Eliminar reseña

# Modelo

## Reseñas

Representa una reseña de un cliente específico

| Campo | Tipo | Descripción|
|-------|-----:|------------|
|id	    |number| Identificador único de la reseña|
|clienteId |number | Identificador único del cliente|
|productoId |number | Identificador único del producto|
|titulo|string | Título de la reseña|
|detalle |string| detalle de la reseña|
|estrellas |number| Cantidad de estrellas del producto (max. 5)|

## DTOs

### CreateResenaDTO

DTO utilizado para crear una nueva reseña

#### Campos

| Campo | Tipo | Requerido | Descripción|
|-------|-----:|----------:|------------|
|clienteId |number | Identificador único del cliente|
|productoId |number | Identificador único del producto|
|titulo|string | Título de la reseña|
|detalle |string| detalle de la reseña|
|estrellas |number| Cantidad de estrellas del producto (max. 5)|

#### Ejemplo de Request Body

````json
{
  "clienteId": 1,
  "productoId": 2,
  "titulo": "Producto mediocre",
  "detalle": "detalle...",
  "estrellas": 2
}
````

### UpdateResenaDTO

DTO utilizado para actualizar parcialmente una reseña existente.

Hereda los campos de CreateResenaDTO, pero todos son opcionales.

#### Ejemplo de Request Body

````json
{
  "titulo": "Producto arriba del promedio",
  "estrellas": 4
}
````

---

# Endpoints detallados

## GET /resenas

Obtiene la lista de suscripciones, opcionalmente filtrado por parámetros categoriaProducto, productoId, proveedorId e id.

### Query Parameters

| Parámetro | Tipo | Requerido | Descripción |
|-----------|-----:|----------:|-------------|
|id|	number|	No |Busca la reseña que coincidan con el id de la reseña|
|productoId|	number|	No |Busca reseñas que coincidan con el id del producto|
|proveedorId|	number|	No |Busca reseñas que coincidan con el id del proveedor|
|categoriaProducto|	string|	No |Busca reseñas que coincidan con la categoria del producto|

### Ejemplo de solicitud

````html
GET /resenas?productoId=1
````

### Response — 200 OK

````json


[
  {
    "clienteId": 3,
    "productoId": 1,
    "titulo": "El mejor producto que he comprado en mi vida",
    "detalle": "Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.",
    "estrellas": 5
  },
  {
    "clienteId": 2,
    "productoId": 1,
    "titulo": "Producto en malas condiciones",
    "detalle": "Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.",
    "estrellas": 1
  }
]
````

## POST /resenas

Crea una nueva reseña

### Request Body

Utiliza CreateResenaDTO.

````json
{
  "clienteId": 1,
  "productoId": 2,
  "titulo": "Producto mediocre",
  "detalle": "detalle...",
  "estrellas": 2
}
````

### Response — 201 Created

````json
{
  "id": 10,
  "clienteId": 10,
  "productoId": 25,
  "titulo": "Producto mediocre",
  "detalle": "detalle...",
  "estrellas": 2
}
````

### Response — 400 Bad Request

Los datos enviados no son válidos.

````json
{
  "statusCode": 400,
  "message": "Los datos de la reseña no son válidos."
}
````

### Response — 409 Conflict

Ya existe una suscripción con el nombre y/o productos indicados.

````json
{
  "statusCode": 409,
  "message": "Ya existe una suscripción con el nombre y/o productos indicados"
}
````

## PATCH /resenas/{id}

Actualiza parcialmente los datos de una suscripción existente.

### Path Parameters

| Parámetro | Tipo | Requerido | Descripción |
|-----------|-----:|----------:|-------------|
|id|number	|Si |Identificador único de la reseña|

### Request Body

Utiliza UpdateResenaDTO. Todos los campos son opcionales.

````json
{
  "id": 10,
  "titulo": "Buen producto, mal proveedor"
}
````

### Response — 200 OK

````json
{
{
  "id": 10,
  "clienteId": 10,
  "productoId": 25,
  "titulo": "Buen producto, mal proveedor",
  "detalle": "detalle...",
  "estrellas": 2
}
}
````

### Response — 400 Bad Request

El ID o los datos enviados no son válidos.

````json
{
  "statusCode": 400,
  "message": "El ID o los datos de la Suscripción no son válidos."
}
````

### Response — 404 Not Found

La suscripción no existe.

````json
{
  "statusCode": 404,
  "message": "Suscripción no encontrada."
}
````

### Response — 409 Conflict

Ya existe una Suscripción con el nombre indicado.

````json
{
  "statusCode": 409,
  "message": "Ya existe una suscripción con el nombre indicado."
}
````

## DELETE /resenas/{id}

Elimina la reseña

### Path Parameters

| Parámetro | Tipo | Requerido | Descripción |
|-----------|-----:|----------:|-------------|
|id|number |Si	| Identificador único de la reseña|

### Ejemplo de solicitud

````html
DELETE /resenas/1
````

### Response — 204 No Content

La reseña fue eliminada correctamente.

No se retorna un cuerpo en la respuesta.

### Response — 400 Bad Request

El ID proporcionado no es válido.

````json
{
  "statusCode": 400,
  "message": "El ID de la suscripción no es válido."
}
````

### Response — 404 Not Found

La reseña no existe.

````json
{
  "statusCode": 404,
  "message": "Reseña no encontrada."
}
````