# Proveedores

Servicio encargado de gestionar los proveedores locales que ofrecen productos artesanales dentro del ecommerce.

El servicio permite consultar, crear, actualizar y eliminar proveedores.

Solo ADMIN puede crear y eliminar proveedores. El administrador y el proveedor titular pueden modificar la ficha y gestionar sus imágenes.

# Endpoints

- `GET /proveedores` - Obtener lista de proveedores
- `GET /proveedores/{id}` - Obtener proveedor por ID
- `POST /proveedores` - Crear proveedor
- `PATCH /proveedores/{id}` - Actualizar proveedor
- `DELETE /proveedores/{id}` - Eliminar proveedor
- `POST /proveedores/{id}/imagenes` - Agregar imagen
- `PATCH /proveedores/{id}/imagenes/{imagenId}/principal` - Establecer imagen principal
- `DELETE /proveedores/{id}/imagenes/{imagenId}` - Eliminar imagen

# Modelo

## Proveedor

Representa un proveedor de productos artesanales dentro del sistema.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| id | number | Identificador único del proveedor |
| nombre | string | Nombre comercial del proveedor |
| descripcion | string | Descripción del proveedor |
| email | string | Correo electrónico del proveedor |
| telefono | string | Número de teléfono del proveedor |
| origen | string | Lugar de origen del proveedor |
| comuna | string | Comuna del proveedor |
| region | string | Región del proveedor |
| imagenes | ImagenResponseDto[] | Imágenes asociadas al proveedor |

> **Seguridad:** `password` forma parte del modelo de entrada, pero no se expone en `ProveedorResponseDto`.
## DTOs

### CreateProveedorDto

DTO utilizado para crear el proveedor y la cuenta de su responsable en una sola operación. El correo se utiliza para iniciar sesión con el rol PROVEEDOR. En el formulario «Nuevo productor», la sección «Cuenta del productor» reúne `nombreResponsable`, `apellido`, `rut`, `fechaNacimiento` y `password`. No se necesita un registro previo.

#### Campos

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| nombre | string | Sí | Nombre comercial del proveedor |
| descripcion | string | Sí | Descripción del proveedor |
| email | string | Sí | Correo electrónico del proveedor |
| telefono | string | Sí | Número de teléfono del proveedor |
| nombreResponsable | string | Sí | Nombre de la persona responsable del negocio |
| apellido | string | Sí | Apellido del responsable |
| rut | string | Sí | RUT único con dígito verificador |
| fechaNacimiento | string | Sí | Fecha válida en formato AAAA-MM-DD, sin fechas futuras |
| password | string | Sí | Contraseña de la cuenta del responsable |
| origen | string | No | Lugar de origen |
| comuna | string | No | Comuna |
| region | string | No | Región |
| imagenes | File[] | No | Archivos adjuntos al formulario |

#### Validaciones definidas

| Campo | Validaciones |
|-------|--------------|
| nombre | Debe ser texto, no estar vacío ni contener únicamente espacios en blanco. |
| descripcion | Debe ser texto, no estar vacía ni contener únicamente espacios en blanco. |
| email | Debe tener formato de correo electrónico válido y no estar vacío. |
| telefono | El teléfono debe comenzar con `+562` o `+569` y continuar con ocho dígitos. |
| rut | Se valida el dígito verificador del RUT del responsable. |
| fechaNacimiento | Debe ser una fecha válida y no futura. |
| password | Debe ser texto, no estar vacía y tener entre 8 y 72 caracteres. |

Estas reglas están declaradas mediante decoradores de `class-validator` en `CreateProveedorDto`.

El alta utiliza `multipart/form-data`, incluso sin imágenes. El campo `imagenes` se puede repetir hasta cinco veces, con archivos JPG, PNG o WEBP de hasta 1 MB cada uno. La primera imagen queda como principal.

#### Ejemplo de Request Body

| Campo | Valor de ejemplo |
|-------|------------------|
| nombre | Mermeladas del Valle |
| descripcion | Productor artesanal de mermeladas elaboradas con frutas de la zona central. |
| email | contacto@mermeladasdelvalle.cl |
| telefono | +56912345678 |
| password | MiPassword123! |
| nombreResponsable | Laura |
| apellido | Rojas |
| rut | 12345670-K |
| fechaNacimiento | 1990-05-12 |
| origen | Valle del Maipo |
| comuna | Paine |
| region | Región Metropolitana |
| imagenes | portada.jpg |

### UpdateProveedorDto

DTO utilizado para actualizar parcialmente un proveedor existente.

Admite únicamente `nombre`, `descripcion`, `email`, `telefono`, `origen`, `comuna` y `region`. Todos son opcionales. Al modificar el correo se actualiza también el de la cuenta vinculada.

Cuando se informa un campo, debe cumplir las mismas validaciones descritas en `CreateProveedorDto`.

#### Ejemplo de Request Body

```json
{
  "nombre": "Mermeladas del Valle",
  "telefono": "+56998765432"
}
```

### ProveedorResponseDto

DTO utilizado para representar un proveedor en las respuestas de la API.

Incluye los datos del negocio, su ubicación y sus imágenes. La contraseña no se incluye en las respuestas.

```json
{
  "id": 1,
  "nombre": "Mermeladas del Valle",
  "descripcion": "Productor artesanal de mermeladas elaboradas con frutas de la zona central.",
  "email": "contacto@mermeladasdelvalle.cl",
  "telefono": "+56912345678",
  "origen": "Valle del Maipo",
  "comuna": "Paine",
  "region": "Región Metropolitana",
  "imagenes": [
    {
      "id": 1,
      "ruta": "/uploads/proveedores/ejemplo-1.jpg",
      "esPrincipal": true
    }
  ]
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
    "telefono": "+56912345678",
    "origen": "Valle del Maipo",
    "comuna": "Paine",
    "region": "Región Metropolitana",
    "imagenes": [
      {
        "id": 1,
        "ruta": "/uploads/proveedores/ejemplo-1.jpg",
        "esPrincipal": true
      }
    ]
  },
  {
    "id": 2,
    "nombre": "Aceites del Valle",
    "descripcion": "Productor de aceite de oliva artesanal.",
    "email": "contacto@aceitesdelvalle.cl",
    "telefono": "+56987654321",
    "origen": "Valle del Maipo",
    "comuna": "Paine",
    "region": "Región Metropolitana",
    "imagenes": [
      {
        "id": 2,
        "ruta": "/uploads/proveedores/ejemplo-2.jpg",
        "esPrincipal": true
      }
    ]
  }
]
```

## GET /proveedores/{id}

Obtiene un proveedor específico mediante su identificador.

### Path Parameters

| Parámetro | Tipo | Requerido | Descripción |
|-----------|------|-----------|-------------|
| id | number | Sí | Identificador del proveedor, validado como entero mediante `ParseIntPipe` |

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
  "telefono": "+56912345678",
  "origen": "Valle del Maipo",
  "comuna": "Paine",
  "region": "Región Metropolitana",
  "imagenes": [
    {
      "id": 1,
      "ruta": "/uploads/proveedores/ejemplo-1.jpg",
      "esPrincipal": true
    }
  ]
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

Utiliza `multipart/form-data` con los campos de `CreateProveedorDto` y las imágenes opcionales.

| Campo | Valor de ejemplo |
|-------|------------------|
| nombre | Mermeladas del Valle |
| descripcion | Productor artesanal de mermeladas elaboradas con frutas de la zona central. |
| email | contacto@mermeladasdelvalle.cl |
| telefono | +56912345678 |
| password | MiPassword123! |
| nombreResponsable | Laura |
| apellido | Rojas |
| rut | 12345670-K |
| fechaNacimiento | 1990-05-12 |
| origen | Valle del Maipo |
| comuna | Paine |
| region | Región Metropolitana |
| imagenes | portada.jpg |

### Response — 201 Created

```json
{
  "id": 1,
  "nombre": "Mermeladas del Valle",
  "descripcion": "Productor artesanal de mermeladas elaboradas con frutas de la zona central.",
  "email": "contacto@mermeladasdelvalle.cl",
  "telefono": "+56912345678",
  "origen": "Valle del Maipo",
  "comuna": "Paine",
  "region": "Región Metropolitana",
  "imagenes": [
    {
      "id": 1,
      "ruta": "/uploads/proveedores/ejemplo-1.jpg",
      "esPrincipal": true
    }
  ]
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

El correo o el RUT ya están registrados.

```json
{
  "statusCode": 409,
  "message": "El correo o el RUT ya están registrados."
}
```

### Response — 413 Payload Too Large

Una imagen supera el límite de 1 MB.

### Response — 415 Unsupported Media Type

La solicitud debe enviarse como `multipart/form-data`.

## PATCH /proveedores/{id}

Actualiza parcialmente los datos de un proveedor existente.

### Path Parameters

| Parámetro | Tipo | Requerido | Descripción |
|-----------|------|-----------|-------------|
| id | number | Sí | Identificador del proveedor, validado como entero mediante `ParseIntPipe` |

### Request Body

Utiliza `UpdateProveedorDto`. Todos los campos son opcionales, pero deben respetar las validaciones de `CreateProveedorDto` cuando se envían.

```json
{
  "nombre": "Mermeladas del Valle",
  "telefono": "+56998765432"
}
```

### Response — 200 OK

```json
{
  "id": 1,
  "nombre": "Mermeladas del Valle",
  "descripcion": "Productor artesanal de mermeladas elaboradas con frutas de la zona central.",
  "email": "contacto@mermeladasdelvalle.cl",
  "telefono": "+56998765432",
  "origen": "Valle del Maipo",
  "comuna": "Paine",
  "region": "Región Metropolitana",
  "imagenes": [
    {
      "id": 1,
      "ruta": "/uploads/proveedores/ejemplo-1.jpg",
      "esPrincipal": true
    }
  ]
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

El correo o el RUT ya están registrados.

```json
{
  "statusCode": 409,
  "message": "El correo o el RUT ya están registrados."
}
```

## DELETE /proveedores/{id}

Elimina un proveedor mediante su identificador.

### Path Parameters

| Parámetro | Tipo | Requerido | Descripción |
|-----------|------|-----------|-------------|
| id | number | Sí | Identificador del proveedor, validado como entero mediante `ParseIntPipe` |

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

## POST /proveedores/{id}/imagenes

Agrega una imagen al proveedor existente.

### Path Parameters

| Parámetro | Tipo | Requerido | Descripción |
|-----------|------|-----------|-------------|
| id | number | Sí | Identificador del proveedor |

### Request Body

Utiliza `multipart/form-data` con un único archivo en el campo `archivo`.

### Response — 201 Created

```json
{
  "id": 1,
  "ruta": "/uploads/proveedores/ejemplo-1.jpg",
  "esPrincipal": true
}
```

## PATCH /proveedores/{id}/imagenes/{imagenId}/principal

Define la imagen principal del proveedor.

### Path Parameters

| Parámetro | Tipo | Requerido | Descripción |
|-----------|------|-----------|-------------|
| id | number | Sí | Identificador del proveedor |
| imagenId | number | Sí | Identificador de la imagen |

### Response — 200 OK

```json
{
  "id": 1,
  "ruta": "/uploads/proveedores/ejemplo-1.jpg",
  "esPrincipal": true
}
```

## DELETE /proveedores/{id}/imagenes/{imagenId}

Elimina la imagen asociada al proveedor.

### Path Parameters

| Parámetro | Tipo | Requerido | Descripción |
|-----------|------|-----------|-------------|
| id | number | Sí | Identificador del proveedor |
| imagenId | number | Sí | Identificador de la imagen |

### Response — 204 No Content

No se retorna un cuerpo en la respuesta.
