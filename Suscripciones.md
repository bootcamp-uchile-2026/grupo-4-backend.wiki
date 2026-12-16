# Suscripciones

Servicio encargado de gestionar los planes de suscripción disponibles para los clientes.

La consulta de planes es pública. Crear, modificar o deshabilitar planes requiere un JWT de ADMIN. La API devuelve 401 sin autenticación y 403 si el rol no tiene permiso. Este servicio administra planes y no realiza cobros recurrentes.

# Endpoints

- `GET /suscripciones` - Obtener suscripciones
- `POST /suscripciones` - Crear suscripción
- `PATCH /suscripciones/{id}` - Modificar suscripción
- `GET /suscripciones/{id}` - Obtener suscripción por ID
- `DELETE /suscripciones/{id}` - Deshabilitar suscripción

# Modelo

## Suscripcion

Representa una suscripción disponible para clientes

| Campo | Tipo | Descripción|
|-------|-----:|------------|
|id|number| Identificador único de la suscripción|
|descripcion |string | Descripción de la suscripción|
|nombre	|string | Nombre de la suscripción|
|precio |number | Precio de la suscripción|
|productosId |number[] | Identificadores numéricos de productos existentes, sin repetir|
|activa |boolean | Estado de suscripción|

## DTOs

### CreateSuscripcionDTO

DTO utilizado para crear una nueva suscripción

#### Campos

| Campo | Tipo | Requerido | Descripción|
|-------|-----:|----------:|------------|
|descripcion |string |si | Descripción de la suscripción|
|nombre	|string|si | Nombre de la suscripción|
|precio |number |si | Precio de la suscripción|
|productosId |number[]|si | Identificadores numéricos de productos existentes, sin repetir|

#### Ejemplo de Request Body

````json
{
  "descripcion": "Esta nueva caja satisfacerá...",
  "nombre": "Básico",
  "precio": 19990,
  "productosId": [1,7,4,10,20]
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

## GET /suscripciones

Obtiene la lista de suscripciones, con filtro opcional por estado.

### Query Parameters

| Parámetro | Tipo | Requerido | Descripción |
|-----------|-----:|----------:|-------------|
|activa|	boolean|	No |Busca suscripciones que coincidan con el estado descrito|

### Ejemplo de solicitud

````html
GET /suscripciones?activa=true
````

### Response — 200 OK

````json
[
  {
    "id": 1,
    "descripcion": "descripción test 01",
    "nombre": "Básico",
    "precio": 19990,
    "productosId":[1,2,3,4,5],
    "activa": true
  },
  {
    "id": 2,
    "descripcion": "descripción test 02",
    "nombre": "Equilibrado",
    "precio": 39990,
    "productosId":[1,2,3,4,5],
    "activa": true
  }
]
````

## GET /suscripciones/{id}

Obtiene una suscripción mediante su identificador.

### Path Parameters

| Parámetro | Tipo | Requerido | Descripción |
|-----------|------|-----------|-------------|
| id | number | Sí | Identificador de la suscripción |

### Response — 200 OK

```json
{
  "id": 1,
  "descripcion": "Selección de productos artesanales",
  "nombre": "Básico",
  "precio": 19990,
  "productosId": [
    1,
    7,
    4,
    10,
    20
  ],
  "activa": true
}
```

## POST /suscripciones

Crea una nueva suscripción

### Request Body

Utiliza CreateSuscripcionDTO.

````json
{
  "descripcion": "Esta nueva caja satisfacerá...",
  "nombre": "Básico",
  "precio": 19990,
  "productosId": [1,7,4,10,20]
}
````

### Response — 201 Created

````json
{
  "id":1,
  "descripcion": "Esta nueva caja satisfacerá...",
  "nombre": "Básico",
  "precio": 19990,
  "productosId": [1,7,4,10,20],
  "activa": true
}
````

### Response — 400 Bad Request

Verifica que `productosId` incluya al menos un identificador válido, sin duplicados. Si la operación falla se conserva el plan anterior.

````json
{
  "statusCode": 400,
  "message": "Los datos de la suscripción no son válidos."
}
````

### Response — 409 Conflict

Ya existe una suscripción con ese nombre.

````json
{
  "statusCode": 409,
  "message": "Ya existe una suscripción con ese nombre"
}
````

## PATCH /suscripciones/{id}

Actualiza parcialmente los datos de una suscripción existente.

### Path Parameters

| Parámetro | Tipo | Requerido | Descripción |
|-----------|-----:|----------:|-------------|
|id |number	| Sí	|Identificador único de la suscripción|

### Request Body

Utiliza UpdateSuscripcionDTO. Todos los campos son opcionales.

````json
{
  "nombre": "Esencial"
}
````

### Response — 200 OK

````json
{
  "id":1,
  "descripcion": "Esta nueva caja satisfacerá...",
  "nombre": "Esencial",
  "precio": 19990,
  "productosId": [1,7,4,10,20],
  "activa": true
}
````

### Response — 400 Bad Request

El id o los datos enviados no son válidos.

````json
{
  "statusCode": 400,
  "message": "El id o los datos de la suscripción no son válidos."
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

Ya existe una suscripción con el nombre indicado.

````json
{
  "statusCode": 409,
  "message": "Ya existe una suscripción con el nombre indicado."
}
````

## DELETE /suscripciones/{id}

Deshabilita la suscripción

### Path Parameters

| Parámetro | Tipo | Requerido | Descripción |
|-----------|-----:|----------:|-------------|
|id |number |Si	| Identificador único de la suscripción|

### Ejemplo de solicitud

````html
DELETE /suscripciones/1
````

### Response — 200 OK

La suscripción fue deshabilitada correctamente.

```json
{
  "id": 1,
  "descripcion": "Selección de productos artesanales",
  "nombre": "Básico",
  "precio": 19990,
  "productosId": [
    1,
    7,
    4,
    10,
    20
  ],
  "activa": false
}
```

### Response — 400 Bad Request

El ID proporcionado no es válido.

````json
{
  "statusCode": 400,
  "message": "El id de la suscripción no es válido."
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
