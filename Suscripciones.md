# Suscripciones

Servicio encargado de administrar todo lo que concierne a las suscripciones de cada cliente.

El servicio permite ingresar, consultar, modificar y eliminar las suscripciones disponibles por cliente.

# Endpoints

- `GET (/subscriptions)` - Obtener suscripciones habilitadas
- `POST(/subscriptions)` - Crear suscripción
- `POST (/subscriptions/{subscriptionId})` - Asignar suscripción a cliente
- `POST (/subscriptions/{subscriptionId}/confirm)` - Procesar pago de suscripción
- `PATCH (/subscriptions/{subscriptionId})` - Modificar suscripción
- `PUT(/subscriptions/{subscriptionId})` - Modificar datos de suscripción
- `DELETE (/subscriptions/{subscriptionId})` - Deshabilitar suscripción

# Modelo

## Suscripcion

Representa una suscripción disponible para clientes

| Campo | Tipo | Descripción|
|-------|-----:|------------|
|id	    |number| Identificador único de la suscripción|
|descripcion |number | Descripción de la suscripción|
|nombre	|string | Nombre de la suscripción|
|precio |number | Precio de la suscripción|
|productos |number[] | Productos incluidos en la suscripción|
|activa |boolean | Estado de suscripción|

## DTOs

### CreateSuscripcionDTO

DTO utilizado para crear una nueva suscripción

#### Campos

| Campo | Tipo | Requerido | Descripción|
|-------|-----:|----------:|------------|
|descripcion |number|si | Descripción de la suscripción|
|nombre	|string|si | Nombre de la suscripción|
|precio |number | Precio de la suscripción|
|productos |number[]|si | Productos incluidos en la suscripción|

#### Ejemplo de Request Body

````json
{
  "descripcion": "Esta nueva caja satisfacerá...",
  "nombre": "Básico",
  "precio": 19990,
  "productos": [1,7,4,10,20]
}
````

### UpdateSuscripcionDTO

DTO utilizado para actualizar parcialmente una suscripción existente.

Hereda los campos de CreateSuscripcionDTO, pero todos son opcionales.

#### Ejemplo de Request Body

````json
{
  "nombre": "Esencial"
}
````

---

# Endpoints detallados

## GET /subscriptions

Obtiene la lista de suscripciones, opcionalmente filtrado por activa.

### Query Parameters

| Parámetro | Tipo | Requerido | Descripción |
|-----------|-----:|----------:|-------------|
|activa|	boolean|	No |Busca suscripciones que coincidan con el estado escrito|

### Ejemplo de solicitud

````html
GET /subscriptions?activa=true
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