# Autenticación

[Inicio](Home) · [Swagger](https://13-184-190-150.sslip.io/api) · **1.2.0**

Para registrar un cliente usa `POST /registro`. La API asigna el rol CLIENTE. Envía el RUT como texto con dígito verificador y una fecha real en formato AAAA-MM-DD que no sea futura. El teléfono debe empezar por +562 o +569 y llevar ocho dígitos más. La contraseña debe tener entre 8 y 72 caracteres.

## Crear una cuenta de prueba en desarrollo

```json
{
  "nombre": "Ana", "apellido": "Torres",
  "email": "ana.torres@example.com", "telefono": "+56212345678",
  "rut": "12.345.678-5", "fechaNacimiento": "1995-04-18",
  "password": "EjemploLocal123!", "confirmarPassword": "EjemploLocal123!"
}
```

Un RUT o correo en uso produce un 409. Para iniciar sesión, envía solo `email` y `password` a `POST /autenticacion/login`. Usa el valor de `access_token` como Bearer y consulta [mi perfil](Usuarios) para conocer el rol.

**Alcance de la cuenta.** Se puede consultar el estado de verificación. El envío y la confirmación del correo siguen pendientes. La recuperación actual devuelve el token en la respuesta. Mantener ese flujo fuera de la interfaz pública hasta implementar la entrega privada por correo.

## Operaciones

| Método y ruta | Acceso | Entrada | Respuesta |
|---|---|---|---|
| `POST /registro` | Sin JWT | JSON · `RegistroDto` | 201 · `UsuarioResponseDto` |
| `POST /autenticacion/login` | Sin JWT | JSON · `LoginAutenticacionDto` | 200 · `{access_token}` |
| `POST /recuperacion-password` | Sin JWT | JSON · `SolicitarRecuperacionDto` | 201 · `SolicitudRecuperacionResponseDto` |
| `POST /recuperacion-password/confirmar` | Sin JWT | JSON · `ConfirmarRecuperacionDto` | 200 · `MensajeResponseDto` |
| `GET /verificacion-correo/estado` | Sin JWT | Consulta · `email (obligatorio)` | 200 · `EstadoVerificacionResponseDto` |

## Campos de entrada y salida

En las entradas, `*` marca los campos obligatorios del DTO. En PATCH envía únicamente los cambios. Los corchetes `[]` indican un arreglo.

### RegistroDto

| Campo | Tipo | Restricción o valores |
|---|---|---|
| `nombre` `*` | `string` | — |
| `apellido` `*` | `string` | — |
| `email` `*` | `string` | — |
| `telefono` `*` | `string` | — |
| `rut` `*` | `string` | — |
| `fechaNacimiento` `*` | `date` | — |
| `password` `*` | `string` | longitud mín. 8, longitud máx. 72 |
| `confirmarPassword` `*` | `string` | — |

### UsuarioResponseDto

| Campo | Tipo | Restricción o valores |
|---|---|---|
| `id` | `number` | — |
| `nombre` | `string` | — |
| `apellido` | `string` | — |
| `email` | `string` | — |
| `telefono` | `string o null` | — |
| `rut` | `string` | admite null |
| `fechaNacimiento` | `date` | admite null |
| `rol` | `string` | `CLIENTE`, `ADMIN`, `PROVEEDOR` |

### LoginAutenticacionDto

| Campo | Tipo | Restricción o valores |
|---|---|---|
| `email` `*` | `string` | — |
| `password` `*` | `string` | longitud mín. 8, longitud máx. 72 |

### SolicitarRecuperacionDto

| Campo | Tipo | Restricción o valores |
|---|---|---|
| `email` `*` | `string` | — |

### SolicitudRecuperacionResponseDto

| Campo | Tipo | Restricción o valores |
|---|---|---|
| `id` | `string` | — |
| `email` | `string` | — |
| `token` | `string` | — |
| `expiraEn` | `date-time` | — |
| `usada` | `boolean` | — |

### ConfirmarRecuperacionDto

| Campo | Tipo | Restricción o valores |
|---|---|---|
| `token` `*` | `string` | — |
| `nuevaPassword` `*` | `string` | longitud mín. 8, longitud máx. 72 |

### MensajeResponseDto

| Campo | Tipo | Restricción o valores |
|---|---|---|
| `mensaje` | `string` | — |

### EstadoVerificacionResponseDto

| Campo | Tipo | Restricción o valores |
|---|---|---|
| `email` | `string` | — |
| `verificado` | `boolean` | — |
