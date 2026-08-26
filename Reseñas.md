# Reseñas

Servicio encargado de administrar todo lo que concierne a las reseñas de cada cliente.

El servicio permite ingresar, modificar y eliminar las reseñas de los clientes.

# Endpoints

- `GET (/reviews)` - Obtener todas las reseñas
(query: productoId, query: proveedorId, query: categoriaProducto)
- `GET (/reviews/{reviewId})` - Obtener reseña con id específico
- `POST (/reviews/{productoId})` - Registrar reseña para un producto específico
- `PATCH (/reviews/{reviewId})` - Modificar datos reseña
- `PUT (/reviews/{reviewId})` - Modificar reseña
- `DELETE (/reviews/{reviewId})` - Eliminar reseña 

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

## GET /reviews

Obtiene la lista de suscripciones, opcionalmente filtrado por activa.

### Query Parameters

| Parámetro | Tipo | Requerido | Descripción |
|-----------|-----:|----------:|-------------|
|productoId|	number|	No |Busca reseñas que coincidan con el id del producto|
|proveedorId|	number|	No |Busca reseñas que coincidan con el id del proveedor|
|categoriaProducto|	string|	No |Busca reseñas que coincidan con la categoria del producto|

### Ejemplo de solicitud

````html
GET /reviews?productoId=1
````

### Response — 200 OK

````json
[
  {
    "id": 1,
    "descripcion": "descripción test 01",
    "nombre": "Básico",
    "precio": 19990,
    "productos":[**AGREGAR PRODUCTOS**],
    "activa": true
  },
  {
    "id": 2,
    "descripcion": "descripción test 02",
    "nombre": "Equilibrado",
    "precio": 39990,
    "productos":[**AGREGAR PRODUCTOS**],
    "activa": true
  }
]
````

## POST /subscriptions

Crea una nueva suscripción

### Request Body

Utiliza CreateSubscriptionDTO.

````json
{
  "descripcion": "Esta nueva caja satisfacerá...",
  "nombre": "Básico",
  "precio": 19990,
  "productos": [1,7,4,10,20]
}
````

### Response — 201 Created

````json
{
  "id":1,
  "descripcion": "Esta nueva caja satisfacerá...",
  "nombre": "Básico",
  "precio": 19990,
  "productos": [1,7,4,10,20],
  "activa": true
}
````

### Response — 400 Bad Request

Los datos enviados no son válidos.

````json
{
  "statusCode": 400,
  "message": "Los datos de la suscripción no son válidos."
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

## PATCH /subscription/{subscriptionId}

Actualiza parcialmente los datos de una suscripción existente.

### Path Parameters

| Parámetro | Tipo | Requerido | Descripción |
|-----------|-----:|----------:|-------------|
|subscriptionId	|number	| Sí	|Identificador único de la suscripción|

### Request Body

Utiliza UpdateSubscriptionDTO. Todos los campos son opcionales.

````json
{
  "nombre": "Esencial"
}
````

### Response — 200 OK

````json
{
  "id": 1,
  "nombre": "Esencial"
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

## DELETE /subscriptions/{subscriptionId}

Deshabilita la suscripción

### Path Parameters

| Parámetro | Tipo | Requerido | Descripción |
|-----------|-----:|----------:|-------------|
|subscriptionId |number |Sí	| Identificador único de la suscripción|

### Ejemplo de solicitud

````html
DELETE /subscriptions/1
````

### Response — 204 No Content

La suscripción fue eliminada correctamente.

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

La suscripción no existe.

````json
{
  "statusCode": 404,
  "message": "Suscripción no encontrada."
}
````