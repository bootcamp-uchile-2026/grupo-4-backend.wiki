# Proveedores

Servicio encargado de gestionar los proveedores locales que ofrecen productos artesanales dentro del ecommerce.

El servicio permite consultar, crear, actualizar y eliminar proveedores.

# Endpoints

- `GET /proveedores` - Obtener lista de proveedores
- `GET /proveedores/{id}` - Obtener proveedor por ID
- `POST /proveedores` - Crear proveedor
- `PATCH /proveedores/{id}` - Actualizar proveedor
- `DELETE /proveedores/{id}` - Eliminar proveedor

# Modelo

## Proveedor

Representa un proveedor de productos artesanales dentro del sistema.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| id | number | Identificador único del proveedor |
| nombre | string | Nombre del proveedor |
| descripcion | string | Descripción del proveedor |
| email | string | Correo electrónico del proveedor |
| telefono | string | Número de teléfono del proveedor |
| password | string | Contraseña utilizada para la autenticación del proveedor |

## DTOs

### CreateProveedorDto

DTO utilizado para crear un nuevo proveedor.

#### Campos

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| nombre | string | Sí | Nombre del proveedor |
| descripcion | string | Sí | Descripción del proveedor |
| email | string | Sí | Correo electrónico del proveedor |
| telefono | string | Sí | Número de teléfono del proveedor |
| password | string | Sí | Contraseña del proveedor |

#### Ejemplo de Request Body

```json
{
  "nombre": "Mermeladas del Valle",
  "descripcion": "Productor artesanal de mermeladas elaboradas con frutas de la zona central.",
  "email": "contacto@mermeladasdelvalle.cl",
  "telefono": "+56912345678",
  "password": "MiPassword123!"
}
```

### UpdateProveedorDto

DTO utilizado para actualizar parcialmente un proveedor existente.

Hereda los campos de `CreateProveedorDto`, pero todos son opcionales.

#### Ejemplo de Request Body

```json
{
  "nombre": "Mermeladas del Valle",
  "telefono": "+56998765432"
}
```

También es posible actualizar la contraseña:

```json
{
  "password": "NuevaPassword123!"
}
```

### ProveedorResponseDto

DTO utilizado para representar un proveedor en las respuestas de la API.

La contraseña no se incluye en las respuestas.

```json
{
  "id": 1,
  "nombre": "Mermeladas del Valle",
  "descripcion": "Productor artesanal de mermeladas elaboradas con frutas de la zona central.",
  "email": "contacto@mermeladasdelvalle.cl",
  "telefono": "+56912345678"
}
```

# Endpoints detallados

## GET /proveedores

Obtiene una lista de todos los proveedores disponibles.

### Response — 200 OK

```json
[
  {
    "id": 1,
    "nombre": "Mermeladas del Valle",
    "descripcion": "Productor artesanal de mermeladas elaboradas con frutas de la zona central.",
    "email": "contacto@mermeladasdelvalle.cl",
    "telefono": "+56912345678"
  },
  {
    "id": 2,
    "nombre": "Aceites del Valle",
    "descripcion": "Productor de aceite de oliva artesanal.",
    "email": "contacto@aceitesdelvalle.cl",
    "telefono": "+56987654321"
  }
]
```

## GET /proveedores/{id}

Obtiene un proveedor específico mediante su identificador.

### Path Parameters

| Parámetro | Tipo | Requerido | Descripción |
|-----------|------|-----------|-------------|
| id | number | Sí | Identificador único del proveedor |

### Ejemplo de solicitud

```http
GET /proveedores/1
```

### Response — 200 OK

```json
{
  "id": 1,
  "nombre": "Mermeladas del Valle",
  "descripcion": "Productor artesanal de mermeladas elaboradas con frutas de la zona central.",
  "email": "contacto@mermeladasdelvalle.cl",
  "telefono": "+56912345678"
}
```

### Response — 400 Bad Request

El ID proporcionado no es válido.

```json
{
  "statusCode": 400,
  "message": "El ID del proveedor no es válido."
}
```

### Response — 404 Not Found

El proveedor no existe.

```json
{
  "statusCode": 404,
  "message": "Proveedor no encontrado."
}
```

## POST /proveedores

Crea un nuevo proveedor.

### Request Body

Utiliza `CreateProveedorDto`.

```json
{
  "nombre": "Mermeladas del Valle",
  "descripcion": "Productor artesanal de mermeladas elaboradas con frutas de la zona central.",
  "email": "contacto@mermeladasdelvalle.cl",
  "telefono": "+56912345678",
  "password": "MiPassword123!"
}
```

### Response — 201 Created

```json
{
  "id": 1,
  "nombre": "Mermeladas del Valle",
  "descripcion": "Productor artesanal de mermeladas elaboradas con frutas de la zona central.",
  "email": "contacto@mermeladasdelvalle.cl",
  "telefono": "+56912345678"
}
```

La contraseña no se incluye en la respuesta.

### Response — 400 Bad Request

Los datos enviados no son válidos.

```json
{
  "statusCode": 400,
  "message": "Los datos del proveedor no son válidos."
}
```

### Response — 409 Conflict

Ya existe un proveedor con los datos proporcionados.

```json
{
  "statusCode": 409,
  "message": "Ya existe un proveedor con los datos proporcionados."
}
```

## PATCH /proveedores/{id}

Actualiza parcialmente los datos de un proveedor existente.

### Path Parameters

| Parámetro | Tipo | Requerido | Descripción |
|-----------|------|-----------|-------------|
| id | number | Sí | Identificador único del proveedor |

### Request Body

Utiliza `UpdateProveedorDto`. Todos los campos son opcionales.

```json
{
  "nombre": "Mermeladas del Valle",
  "telefono": "+56998765432"
}
```

También puede actualizarse la contraseña:

```json
{
  "password": "NuevaPassword123!"
}
```

### Response — 200 OK

```json
{
  "id": 1,
  "nombre": "Mermeladas del Valle",
  "descripcion": "Productor artesanal de mermeladas elaboradas con frutas de la zona central.",
  "email": "contacto@mermeladasdelvalle.cl",
  "telefono": "+56998765432"
}
```

### Response — 400 Bad Request

El ID o los datos enviados no son válidos.

```json
{
  "statusCode": 400,
  "message": "El ID o los datos del proveedor no son válidos."
}
```

### Response — 404 Not Found

El proveedor no existe.

```json
{
  "statusCode": 404,
  "message": "Proveedor no encontrado."
}
```

### Response — 409 Conflict

Ya existe un proveedor con los datos proporcionados.

```json
{
  "statusCode": 409,
  "message": "Ya existe un proveedor con los datos proporcionados."
}
```

## DELETE /proveedores/{id}

Elimina un proveedor mediante su identificador.

### Path Parameters

| Parámetro | Tipo | Requerido | Descripción |
|-----------|------|-----------|-------------|
| id | number | Sí | Identificador único del proveedor |

### Ejemplo de solicitud

```http
DELETE /proveedores/1
```

### Response — 204 No Content

El proveedor fue eliminado correctamente.

No se retorna un cuerpo en la respuesta.

### Response — 400 Bad Request

El ID proporcionado no es válido.

```json
{
  "statusCode": 400,
  "message": "El ID del proveedor no es válido."
}
```

### Response — 404 Not Found

El proveedor no existe.

```json
{
  "statusCode": 404,
  "message": "Proveedor no encontrado."
}
```