# Usuarios

[Inicio](Home) · [Swagger](https://13-184-190-150.sslip.io/api) · **1.2.0**

Usa `GET /usuarios/me` con el token de la sesión activa. El servidor identifica al usuario por el campo `sub` del JWT. Si aparece otra cuenta, comprueba qué token se envió. Las rutas por ID, la lista, la creación administrativa y los roles requieren ADMIN.

Para cambiar el teléfono, envía `{"telefono":"+56912345678"}` con `PATCH /usuarios/me`. Omite los campos que no cambian. La edición del perfil propio excluye el correo y el rol. Las cuentas antiguas pueden tener RUT y fecha de nacimiento nulos. Las altas nuevas requieren ambos campos.

Para dar de alta un negocio con su cuenta vinculada, usa [Proveedores](Proveedores). Para guardar productos personales, usa [Favoritos](Favoritos).

## Respuesta de mi perfil · ejemplo

```json
{
  "id": 7,
  "nombre": "Ana",
  "apellido": "Torres",
  "email": "ana.torres@example.com",
  "telefono": "+56212345678",
  "rut": "12345678-5",
  "fechaNacimiento": "1995-04-18",
  "rol": "CLIENTE"
}
```

## Operaciones

| Método y ruta | Acceso | Entrada | Respuesta |
|---|---|---|---|
| `GET /usuarios/me` | JWT | — | 200 · `UsuarioResponseDto` |
| `PATCH /usuarios/me` | JWT | JSON · `UpdateMiPerfilDto` | 200 · `UsuarioResponseDto` |
| `GET /usuarios` | ADMIN | — | 200 · `UsuarioResponseDto[]` |
| `POST /usuarios` | ADMIN | JSON · `CreateUsuarioAdminDto` | 201 · `UsuarioResponseDto` |
| `GET /usuarios/{id}` | ADMIN | — | 200 · `UsuarioResponseDto` |
| `PATCH /usuarios/{id}` | ADMIN | JSON · `UpdateUsuarioDto` | 200 · `UsuarioResponseDto` |
| `DELETE /usuarios/{id}` | ADMIN | — | 204 · `sin cuerpo` |
| `PATCH /usuarios/{id}/rol` | ADMIN | JSON · `AsignarRolDto` | 200 · `UsuarioResponseDto` |
| `GET /roles` | ADMIN | — | 200 · `{id, nombre}[]` |
| `GET /roles/{id}` | ADMIN | — | 200 · `{id, nombre}` |

## Campos de entrada y salida

En las entradas, `*` marca los campos obligatorios del DTO. En PATCH envía únicamente los cambios. Los corchetes `[]` indican un arreglo.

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

### UpdateMiPerfilDto

| Campo | Tipo | Restricción o valores |
|---|---|---|
| `nombre` | `string` | — |
| `apellido` | `string` | — |
| `telefono` | `string` | — |
| `rut` | `string` | — |
| `fechaNacimiento` | `date` | — |
| `password` | `string` | longitud mín. 8, longitud máx. 72 |

### CreateUsuarioAdminDto

| Campo | Tipo | Restricción o valores |
|---|---|---|
| `nombre` `*` | `string` | — |
| `apellido` `*` | `string` | — |
| `email` `*` | `string` | — |
| `telefono` `*` | `string` | — |
| `rut` `*` | `string` | — |
| `fechaNacimiento` `*` | `date` | — |
| `password` `*` | `string` | longitud mín. 8, longitud máx. 72 |
| `rol` `*` | `string` | `CLIENTE`, `ADMIN`, `PROVEEDOR` |

### UpdateUsuarioDto

| Campo | Tipo | Restricción o valores |
|---|---|---|
| `nombre` | `string` | — |
| `apellido` | `string` | — |
| `email` | `string` | — |
| `telefono` | `string` | — |
| `rut` | `string` | — |
| `fechaNacimiento` | `date` | — |
| `password` | `string` | longitud mín. 8, longitud máx. 72 |

### AsignarRolDto

| Campo | Tipo | Restricción o valores |
|---|---|---|
| `rol` `*` | `string` | `CLIENTE`, `ADMIN`, `PROVEEDOR` |
