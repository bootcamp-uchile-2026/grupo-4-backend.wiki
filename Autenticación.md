# Autenticación

Servicio encargado de exponer las operaciones de registro e inicio de sesión de usuarios del ecommerce.

# Endpoints

- `POST /registro` - Registrar usuario
- `POST /autenticacion/login` - Iniciar sesión
- `POST /recuperacion-password` - Solicitar recuperación de contraseña
- `POST /recuperacion-password/confirmar` - Cambiar contraseña
- `GET /verificacion-correo/estado` - Consultar estado de verificación

# Modelo

## Autenticacion

El modelo `Autenticacion` declara el siguiente atributo:

| Campo | Tipo | Descripción |
|-------|------|-------------|
| email | string | Correo electrónico asociado al usuario |

## DTOs

### RegistroDto

DTO de entrada para registrar un usuario. Extiende `CreateUsuarioDto` del módulo Usuarios.

#### Campos

| Campo | Tipo | Requerido en el contrato | Descripción |
|-------|------|--------------------------|-------------|
| nombre | string | Sí | Nombre del usuario |
| apellido | string | Sí | Apellido del usuario |
| email | string | Sí | Correo electrónico del usuario |
| telefono | string | Sí | Teléfono del usuario |
| rut | string | Sí | RUT único con dígito verificador |
| fechaNacimiento | string | Sí | Fecha válida en formato AAAA-MM-DD, sin fechas futuras |
| password | string | Sí | Contraseña de 8 a 72 caracteres |
| confirmarPassword | string | Sí | Debe coincidir con password |

El teléfono debe comenzar con `+562` o `+569` y continuar con ocho dígitos. Se acepta el RUT con o sin puntos y guion. El registro asigna el rol CLIENTE.

#### Ejemplo de Request Body

```json
{
  "nombre": "Juan",
  "apellido": "Pérez",
  "email": "juan@example.com",
  "telefono": "+56912345678",
  "password": "MiPassword123!",
  "rut": "12345678-5",
  "fechaNacimiento": "1995-04-18",
  "confirmarPassword": "MiPassword123!"
}
```

### LoginAutenticacionDto

DTO utilizado para enviar credenciales de inicio de sesión.

| Campo | Tipo | Requerido | Validación |
|-------|------|-----------|------------|
| email | string | Sí | `@IsEmail()` comprueba el formato de correo electrónico |
| password | string | Sí | `@IsString()`, `@IsNotEmpty()` y `@Matches(/\S/)` impiden valores no textuales, vacíos o compuestos únicamente por espacios |

Swagger declara para la contraseña una longitud de referencia de **8 a 72 caracteres**, pero el DTO de login **no utiliza** `@MinLength()` ni `@MaxLength()` para exigirla.

#### Ejemplo de Request Body

```json
{
  "email": "juan@example.com",
  "password": "MiPassword123!"
}
```

### UsuarioResponseDto

El registro devuelve `UsuarioResponseDto`, definido en el módulo Usuarios. El servicio de Autenticación construye su respuesta con estos campos:

| Campo | Tipo | Descripción |
|-------|------|-------------|
| id | number | Identificador del usuario |
| nombre | string | Nombre del usuario |
| apellido | string | Apellido del usuario |
| email | string | Correo electrónico |
| telefono | string | Teléfono del usuario |
| rut | string | RUT normalizado del usuario |
| fechaNacimiento | string | Fecha de nacimiento |
| rol | string | Rol del usuario |

La contraseña **no se incluye** en la respuesta.

### Respuesta de inicio de sesión

El endpoint de login devuelve un objeto con una propiedad `access_token` de tipo `string`.

---

# Endpoints detallados

## POST /registro

Recibe los datos necesarios para el registro de un usuario.

### Request Body

Utiliza `RegistroDto`.

```json
{
  "nombre": "Juan",
  "apellido": "Pérez",
  "email": "juan@example.com",
  "telefono": "+56912345678",
  "password": "MiPassword123!",
  "rut": "12345678-5",
  "fechaNacimiento": "1995-04-18",
  "confirmarPassword": "MiPassword123!"
}
```

### Response — 201 Created

Devuelve la información pública del usuario en la estructura de `UsuarioResponseDto`.

```json
{
  "id": 1,
  "nombre": "Juan",
  "apellido": "Pérez",
  "email": "juan@example.com",
  "telefono": "+56912345678",
  "rut": "12345678-5",
  "fechaNacimiento": "1995-04-18",
  "rol": "CLIENTE"
}
```

No se retorna la contraseña.

### Response — 409 Conflict

El correo o el RUT ya están registrados.

## POST /autenticacion/login

Recibe las credenciales de acceso de un usuario.

### Request Body

Utiliza `LoginAutenticacionDto`.

```json
{
  "email": "juan@example.com",
  "password": "MiPassword123!"
}
```

### Response — 200 OK

```json
{
  "access_token": "<JWT>"
}
```

Utiliza el token en el encabezado `Authorization: Bearer <JWT>` al consultar [Usuarios](Usuarios) u otros recursos protegidos.

### Response — 401 Unauthorized

Las credenciales no son válidas.

### Response — 400 Bad Request

Cuando está habilitado `ValidationPipe`, los datos que incumplen las validaciones del DTO pueden generar HTTP 400. Por ejemplo, un correo con formato inválido o una contraseña formada solo por espacios.

El formato exacto del cuerpo de error depende de la configuración global de validación y filtros de excepciones.

## POST /recuperacion-password

Genera un token válido durante 15 minutos. El flujo actual devuelve el token directamente y aún requiere implementar su envío privado.

### Request Body

```json
{
  "email": "juan@example.com"
}
```

### Response — 201 Created

```json
{
  "id": "1",
  "email": "juan@example.com",
  "token": "<token>",
  "expiraEn": "2026-12-14T12:15:00.000Z",
  "usada": false
}
```

## POST /recuperacion-password/confirmar

Recibe el token vigente y la contraseña nueva.

### Request Body

```json
{
  "token": "<token>",
  "nuevaPassword": "EjemploNuevo123!"
}
```

### Response — 200 OK

```json
{
  "mensaje": "Contraseña actualizada correctamente."
}
```

## GET /verificacion-correo/estado

Consulta el estado del correo. El envío de correos de verificación sigue pendiente.

### Query Parameters

| Parámetro | Tipo | Requerido | Descripción |
|---|---|---|---|
| email | string | Sí | Correo del usuario |

### Response — 200 OK

```json
{
  "email": "juan@example.com",
  "verificado": false
}
```

---

# Consideraciones de integración

- El registro y el inicio de sesión aceptan sus datos mediante el cuerpo de la solicitud JSON.
- La respuesta de registro utiliza `UsuarioResponseDto`, compartido con el módulo Usuarios.
- La documentación OpenAPI/Swagger del proyecto es la referencia para consultar los contratos expuestos por el backend.
