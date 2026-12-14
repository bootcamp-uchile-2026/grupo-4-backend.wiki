# Usuarios

Servicio encargado de gestionar los usuarios del ecommerce.

El servicio permite consultar, crear, actualizar y eliminar usuarios.

Las operaciones sobre `/usuarios/me` utilizan el usuario del token JWT. Las demás operaciones de esta página requieren el rol ADMIN.

# Endpoints

- GET /usuarios - Obtener lista de usuarios
- GET /usuarios/{id} - Obtener usuario por ID
- POST /usuarios - Crear usuario
- PATCH /usuarios/{id} - Actualizar usuario
- DELETE /usuarios/{id} - Eliminar usuario
- GET /usuarios/me - Consultar perfil
- PATCH /usuarios/me - Actualizar perfil
- PATCH /usuarios/{id}/rol - Asignar rol
- GET /roles - Consultar roles
- GET /roles/{id} - Consultar rol por ID

# Modelo

## Usuario

Representa un usuario registrado dentro del sistema.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| id | number | Identificador único del usuario |
| nombre | string | Nombre del usuario |
| apellido | string | Apellido del usuario |
| email | string | Correo electrónico del usuario |
| telefono | string | Número de teléfono del usuario |
| rut | string | RUT normalizado del usuario |
| fechaNacimiento | string | Fecha de nacimiento |
| rol | string | Rol del usuario |

## DTOs

### CreateUsuarioAdminDto

DTO utilizado para crear un nuevo usuario desde administración. El teléfono debe comenzar con `+562` o `+569` y continuar con ocho dígitos. El RUT y la fecha pueden ser nulos en cuentas anteriores a la migración. Para crear una cuenta vinculada a un negocio, consulta [Proveedores](Proveedores).

#### Campos

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| nombre | string | Sí | Nombre del usuario |
| apellido | string | Sí | Apellido del usuario |
| email | string | Sí | Correo electrónico del usuario |
| telefono | string | Sí | Número de teléfono del usuario |
| rut | string | Sí | RUT único con dígito verificador |
| fechaNacimiento | string | Sí | Fecha válida en formato AAAA-MM-DD, sin fechas futuras |
| rol | string | Sí | CLIENTE, PROVEEDOR o ADMIN |
| password | string | Sí | Contraseña del usuario. Debe tener entre 8 y 72 caracteres |

#### Ejemplo de Request Body

```json
{
  "nombre": "Ana",
  "apellido": "Torres",
  "email": "ana.torres@example.com",
  "telefono": "+56912345678",
  "password": "MiPassword123!",
  "rut": "12345678-5",
  "fechaNacimiento": "1995-04-18",
  "rol": "CLIENTE"
}
```

### UpdateUsuarioDto

DTO utilizado para actualizar parcialmente un usuario existente.

Admite `nombre`, `apellido`, `email`, `telefono`, `rut`, `fechaNacimiento` y `password`. Todos son opcionales. El rol se asigna en una operación independiente.

#### Ejemplo de Request Body

```json
{
  "nombre": "Ana",
  "telefono": "+56998765432"
}
```

### UsuarioResponseDto

DTO utilizado para representar un usuario en las respuestas de la API.

La contraseña no se incluye en las respuestas por motivos de seguridad.

```json
{
  "id": 1,
  "nombre": "Ana",
  "apellido": "Torres",
  "email": "ana.torres@example.com",
  "telefono": "+56912345678",
  "rut": "12345678-5",
  "fechaNacimiento": "1995-04-18",
  "rol": "CLIENTE"
}
```

# Endpoints detallados

## GET /usuarios

Obtiene una lista de todos los usuarios disponibles.

### Response — 200 OK

```json
[
  {
    "id": 1,
    "nombre": "Ana",
    "apellido": "Torres",
    "email": "ana.torres@example.com",
    "telefono": "+56912345678",
    "rut": "12345678-5",
    "fechaNacimiento": "1995-04-18",
    "rol": "CLIENTE"
  },
  {
    "id": 2,
    "nombre": "María",
    "apellido": "González",
    "email": "maria@example.com",
    "telefono": "+56987654321",
    "rut": "12345670-K",
    "fechaNacimiento": "1995-04-18",
    "rol": "CLIENTE"
  }
]
```

## GET /usuarios/{id}

Obtiene un usuario específico mediante su identificador.

### Path Parameters

| Parámetro | Tipo | Requerido | Descripción |
|-----------|-----:|----------:|-------------|
|id	|number	|Sí	|Identificador único del usuario|

### Ejemplo de solicitud

```html
GET /usuarios/1
```

### Response — 200 OK

```json
{
  "id": 1,
  "nombre": "Ana",
  "apellido": "Torres",
  "email": "ana.torres@example.com",
  "telefono": "+56912345678",
  "rut": "12345678-5",
  "fechaNacimiento": "1995-04-18",
  "rol": "CLIENTE"
}
```

### Response — 400 Bad Request

El ID proporcionado no es válido.

```json
{
  "statusCode": 400,
  "message": "El ID del usuario no es válido."
}
```

### Response — 404 Not Found

El usuario no existe.

```json
{
  "statusCode": 404,
  "message": "Usuario no encontrado."
}
```

## POST /usuarios

Crea un nuevo usuario.

### Request Body

Utiliza CreateUsuarioAdminDto.

```json
{
  "nombre": "Ana",
  "apellido": "Torres",
  "email": "ana.torres@example.com",
  "telefono": "+56912345678",
  "password": "MiPassword123!",
  "rut": "12345678-5",
  "fechaNacimiento": "1995-04-18",
  "rol": "CLIENTE"
}
```

### Response — 201 Created

```json
{
  "id": 1,
  "nombre": "Ana",
  "apellido": "Torres",
  "email": "ana.torres@example.com",
  "telefono": "+56912345678",
  "rut": "12345678-5",
  "fechaNacimiento": "1995-04-18",
  "rol": "CLIENTE"
}
```

### Response — 400 Bad Request

Los datos enviados no son válidos.

```json
{
  "statusCode": 400,
  "message": "Los datos del usuario no son válidos."
}
```

### Response — 409 Conflict

Ya existe un usuario con los datos proporcionados.

```json
{
  "statusCode": 409,
  "message": "Ya existe un usuario con los datos proporcionados."
}
```

## PATCH /usuarios/{id}

Actualiza parcialmente los datos de un usuario existente.

### Path Parameters

| Parámetro | Tipo | Requerido | Descripción |
|-----------|-----:|----------:|-------------|
|id	|number	|Sí	|Identificador único del usuario|


### Request Body

Utiliza UpdateUsuarioDto. Todos los campos son opcionales.

```json
{
  "nombre": "Ana",
  "telefono": "+56998765432"
}
```

### Response — 200 OK

```json
{
  "id": 1,
  "nombre": "Ana",
  "apellido": "Torres",
  "email": "ana.torres@example.com",
  "telefono": "+56998765432",
  "rut": "12345678-5",
  "fechaNacimiento": "1995-04-18",
  "rol": "CLIENTE"
}
```

### Response — 400 Bad Request

El ID o los datos enviados no son válidos.

```json
{
  "statusCode": 400,
  "message": "El ID o los datos del usuario no son válidos."
}
```

### Response — 404 Not Found

El usuario no existe.

```json
{
  "statusCode": 404,
  "message": "Usuario no encontrado."
}
```

### Response — 409 Conflict

Ya existe un usuario con los datos proporcionados.

```json
{
  "statusCode": 409,
  "message": "Ya existe un usuario con los datos proporcionados."
}
```

## DELETE /usuarios/{id}

Elimina un usuario mediante su identificador.

### Path Parameters

| Parámetro | Tipo | Requerido | Descripción |
|-----------|-----:|----------:|-------------|
|id	|number	|Sí	|Identificador único del usuario|


### Ejemplo de solicitud

```html
DELETE /usuarios/1
```

### Response — 204 No Content

El usuario fue eliminado correctamente.

No se retorna un cuerpo en la respuesta.

### Response — 400 Bad Request

El ID proporcionado no es válido.

```json
{
  "statusCode": 400,
  "message": "El ID del usuario no es válido."
}
```

### Response — 404 Not Found

El usuario no existe.

```json
{
  "statusCode": 404,
  "message": "Usuario no encontrado."
}
```

## GET /usuarios/me

Devuelve los datos del usuario autenticado según el identificador del JWT.

### Response — 200 OK

```json
{
  "id": 1,
  "nombre": "Ana",
  "apellido": "Torres",
  "email": "ana.torres@example.com",
  "telefono": "+56912345678",
  "rut": "12345678-5",
  "fechaNacimiento": "1995-04-18",
  "rol": "CLIENTE"
}
```

## PATCH /usuarios/me

Utiliza UpdateMiPerfilDto. Permite cambiar nombre, apellido, teléfono, RUT, fecha de nacimiento y contraseña.

### Request Body

```json
{
  "telefono": "+56212345678"
}
```

### Response — 200 OK

```json
{
  "id": 1,
  "nombre": "Ana",
  "apellido": "Torres",
  "email": "ana.torres@example.com",
  "telefono": "+56212345678",
  "rut": "12345678-5",
  "fechaNacimiento": "1995-04-18",
  "rol": "CLIENTE"
}
```

## PATCH /usuarios/{id}/rol

Utiliza AsignarRolDto para cambiar el rol de un usuario.

### Path Parameters

| Parámetro | Tipo | Requerido | Descripción |
|-----------|------|-----------|-------------|
| id | number | Sí | Identificador del usuario |

### Request Body

```json
{
  "rol": "ADMIN"
}
```

### Response — 200 OK

```json
{
  "id": 1,
  "nombre": "Ana",
  "apellido": "Torres",
  "email": "ana.torres@example.com",
  "telefono": "+56912345678",
  "rut": "12345678-5",
  "fechaNacimiento": "1995-04-18",
  "rol": "ADMIN"
}
```

## GET /roles

Obtiene los roles disponibles.

### Response — 200 OK

```json
[
  {
    "id": 1,
    "nombre": "CLIENTE"
  },
  {
    "id": 2,
    "nombre": "ADMIN"
  },
  {
    "id": 3,
    "nombre": "PROVEEDOR"
  }
]
```

## GET /roles/{id}

Obtiene el rol solicitado.

### Path Parameters

| Parámetro | Tipo | Requerido | Descripción |
|-----------|------|-----------|-------------|
| id | number | Sí | Identificador del rol |

### Response — 200 OK

```json
{
  "id": 1,
  "nombre": "CLIENTE"
}
```
