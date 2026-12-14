# Proveedores

[Inicio](Home) · [Swagger](https://13-184-190-150.sslip.io/api) · **1.2.0**

## Alta desde «Nuevo productor» (A4)

Un administrador envía **una sola petición** a `POST /proveedores`. La API guarda la cuenta con rol PROVEEDOR y la ficha del negocio en una transacción. El correo sirve para iniciar sesión y el servidor asigna el rol. Crear la cuenta antes por separado puede producir un 409 por duplicado.

| Sección del modal | Obligatorios | Opcionales |
|---|---|---|
| Negocio | `nombre`, `descripcion`, `email`, `telefono` | `origen`, `comuna`, `region`, `imagenes` |
| Cuenta del productor | `nombreResponsable`, `apellido`, `rut`, `fechaNacimiento`, `password` | Ninguno |

Usa los datos personales del responsable. El RUT debe ser válido y único. La fecha sigue el formato AAAA-MM-DD y no puede ser futura. El teléfono admite +562 o +569 y ocho dígitos. La contraseña admite de 8 a 72 caracteres. Omite los opcionales vacíos y envía el correo una sola vez. No se pide `confirmarPassword` en este formulario.

```bash
curl -X POST "$BASE/proveedores" -H "Authorization: Bearer $TOKEN" \
  -F 'nombre=Frutos del Valle' -F 'descripcion=Conservas artesanales' \
  -F 'email=valle@example.com' -F 'telefono=+56212345678' \
  -F 'nombreResponsable=Laura' -F 'apellido=Rojas' \
  -F 'rut=12345670-K' -F 'fechaNacimiento=1990-05-12' \
  --form-string "password=$CLAVE_PRUEBA" -F 'comuna=Paine' \
  -F 'imagenes=@portada.jpg' -F 'imagenes=@local.png'
```

El 201 devuelve la ficha con su ID e imágenes. Usa ese ID como `proveedorId` al crear un [producto](Productos) desde administración. El administrador o el proveedor titular pueden editar la ficha y sus imágenes. Solo ADMIN puede eliminarla. Al editar el correo también cambia el de la cuenta vinculada.

## Imágenes

Usa `multipart/form-data` en el alta incluso sin archivos. Con FormData deja que el navegador defina el Content-Type y su separador. Repite `imagenes` para adjuntar hasta cinco archivos JPG, PNG o WEBP de máximo 1 MB cada uno. El primero queda como principal. Para agregar una imagen después, usa el campo singular `archivo` en la ruta de imágenes. Para mostrarla, concatena la URL base con `ruta`.

Los ejemplos usan las variables de [entorno local](Home). Cambia los nombres de archivo por rutas locales o quita esos campos.

## Respuesta de alta · ejemplo

```json
{
  "id": 4,
  "nombre": "Frutos del Valle",
  "descripcion": "Conservas artesanales",
  "email": "valle@example.com",
  "telefono": "+56212345678",
  "origen": null,
  "comuna": "Paine",
  "region": null,
  "imagenes": [
    {
      "id": 1,
      "ruta": "/uploads/proveedores/portada.jpg",
      "esPrincipal": true
    },
    {
      "id": 2,
      "ruta": "/uploads/proveedores/local.png",
      "esPrincipal": false
    }
  ]
}
```

## Operaciones

| Método y ruta | Acceso | Entrada | Respuesta |
|---|---|---|---|
| `GET /proveedores` | Sin JWT | — | 200 · `ProveedorResponseDto[]` |
| `POST /proveedores` | ADMIN | Formulario · `FormularioProveedorDto` | 201 · `ProveedorResponseDto` |
| `GET /proveedores/{id}` | Sin JWT | — | 200 · `ProveedorResponseDto` |
| `PATCH /proveedores/{id}` | ADMIN o proveedor titular | JSON · `UpdateProveedorDto` | 200 · `ProveedorResponseDto` |
| `DELETE /proveedores/{id}` | ADMIN | — | 204 · `sin cuerpo` |
| `POST /proveedores/{id}/imagenes` | ADMIN o proveedor titular | Formulario · `{archivo}` | 201 · `ImagenResponseDto` |
| `PATCH /proveedores/{id}/imagenes/{imagenId}/principal` | ADMIN o proveedor titular | — | 200 · `ImagenResponseDto` |
| `DELETE /proveedores/{id}/imagenes/{imagenId}` | ADMIN o proveedor titular | — | 204 · `sin cuerpo` |

## Campos de entrada y salida

En las entradas, `*` marca los campos obligatorios del DTO. En PATCH envía únicamente los cambios. Los corchetes `[]` indican un arreglo.

### ProveedorResponseDto

| Campo | Tipo | Restricción o valores |
|---|---|---|
| `id` | `number` | — |
| `nombre` | `string` | — |
| `descripcion` | `string` | — |
| `email` | `string` | — |
| `telefono` | `string` | — |
| `origen` | `string` | admite null |
| `comuna` | `string` | admite null |
| `region` | `string` | admite null |
| `imagenes` | `ImagenResponseDto[]` | — |

### FormularioProveedorDto

| Campo | Tipo | Restricción o valores |
|---|---|---|
| `telefono` `*` | `string` | — |
| `rut` `*` | `string` | — |
| `fechaNacimiento` `*` | `date` | — |
| `nombre` `*` | `string` | — |
| `nombreResponsable` `*` | `string` | — |
| `apellido` `*` | `string` | — |
| `descripcion` `*` | `string` | — |
| `email` `*` | `string` | — |
| `origen` | `string` | longitud máx. 150 |
| `comuna` | `string` | longitud máx. 100 |
| `region` | `string` | longitud máx. 100 |
| `password` `*` | `string` | longitud mín. 8, longitud máx. 72 |
| `imagenes` | `archivo[]` | máx. de elementos 5 |

### UpdateProveedorDto

| Campo | Tipo | Restricción o valores |
|---|---|---|
| `telefono` | `string` | — |
| `nombre` | `string` | — |
| `descripcion` | `string` | — |
| `email` | `string` | — |
| `origen` | `string` | longitud máx. 150 |
| `comuna` | `string` | longitud máx. 100 |
| `region` | `string` | longitud máx. 100 |

### ImagenResponseDto

| Campo | Tipo | Restricción o valores |
|---|---|---|
| `id` | `number` | — |
| `ruta` | `string` | — |
| `esPrincipal` | `boolean` | — |
