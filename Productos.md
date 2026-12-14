# Productos

[Inicio](Home) · [Swagger](https://13-184-190-150.sslip.io/api) · **1.2.0**

## Catálogo para web y mobile

```bash
curl "$BASE/productos?pagina=1&limite=2&orden=valoracion"
curl "$BASE/productos?disponible=true&destacado=true"
```

Con `pagina` o `limite` la API devuelve un objeto con `productos`, `total`, `pagina`, `limite` y `totalPaginas`. Por ejemplo, 11 resultados con límite 2 forman 6 páginas. La página comienza en 1 y el límite admite 1 a 100. Si falta uno de los parámetros, se usa página 1 o límite 9 respectivamente.

Sin esos dos parámetros se devuelve un arreglo, incluso si se envía `orden`. Valores de orden admitidos: `valoracion`, `precio_asc`, `precio_desc`, `nombre_asc`, `nombre_desc` y `recientes`. El precio se ordena con descuento. Usa `true` o `false` para filtros booleanos.

## Alta y edición

ADMIN debe indicar `proveedorId`. Para PROVEEDOR, el servidor usa el negocio vinculado a la cuenta. El proveedor administra únicamente sus productos. Solo ADMIN puede marcar un producto como destacado.

```bash
curl -X POST "$BASE/productos" -H "Authorization: Bearer $TOKEN" \
  -F 'nombre=Mermelada de mora' -F 'descripcion=Preparación artesanal' \
  -F 'ingredientes=Moras, azúcar' -F 'precio=4500' \
  -F 'categoriaId=2' -F 'proveedorId=1' -F 'tipoConservacion=Ambiente' \
  -F 'stock=20' -F 'stockMinimo=3' -F 'imagenes=@portada.jpg'
```

Sustituye los ID por registros existentes. Para destacar, envía `{"destacado":true}` a `PATCH /productos/{id}`. Para cambiar cantidades usa [Stock](Stock). La disponibilidad depende de que el stock sea mayor que cero. Las [reseñas](Reseñas) alimentan `valoracion` y `cantidadResenas`. La selección personal se obtiene desde [Favoritos](Favoritos).

## Imágenes

Usa `multipart/form-data` en el alta incluso sin archivos. Con FormData deja que el navegador defina el Content-Type y su separador. Repite `imagenes` para adjuntar hasta cinco archivos JPG, PNG o WEBP de máximo 1 MB cada uno. El primero queda como principal. Para agregar una imagen después, usa el campo singular `archivo` en la ruta de imágenes. Para mostrarla, concatena la URL base con `ruta`.

Los ejemplos usan las variables de [entorno local](Home). Cambia los nombres de archivo por rutas locales o quita esos campos.

## Resultado paginado · ejemplo

```json
{
  "productos": [
    {
      "id": 1,
      "nombre": "Mermelada de frutilla",
      "descripcion": "Mermelada artesanal de frutillas",
      "ingredientes": "Frutillas, azúcar y limón",
      "valorNutricional": "No informado",
      "categoriaId": 2,
      "proveedorId": 1,
      "precio": 4500,
      "fechaVencimiento": "2027-12-31T00:00:00.000Z",
      "descuento": 10,
      "precioDescuento": 4050,
      "imagenes": [
        {
          "id": 3,
          "ruta": "/uploads/productos/frutilla.png",
          "esPrincipal": true
        }
      ],
      "tipoConservacion": "Ambiente",
      "valoracion": 0,
      "cantidadResenas": 0,
      "stock": 20,
      "disponible": true,
      "destacado": true
    }
  ],
  "total": 11,
  "pagina": 1,
  "limite": 1,
  "totalPaginas": 11
}
```

## Operaciones

| Método y ruta | Acceso | Entrada | Respuesta |
|---|---|---|---|
| `GET /productos` | Sin JWT | Consulta · `pagina`, `limite`, `orden`, `nombre`, `categoriaId`, `proveedorId`, `precioMin`, `precioMax`, `tipoConservacion`, `tieneDescuento`, `disponible`, `destacado` | 200 · `ProductoResponseDto[] o ProductosPaginadosDto` |
| `POST /productos` | ADMIN o proveedor titular | Formulario · `FormularioProductoDto` | 201 · `ProductoResponseDto` |
| `GET /productos/top-ventas` | Sin JWT | Consulta · `limite` | 200 · `ProductoResponseDto[]` |
| `GET /productos/{id}` | Sin JWT | — | 200 · `ProductoResponseDto` |
| `PATCH /productos/{id}` | ADMIN o proveedor titular | JSON · `UpdateProductoDto` | 200 · `ProductoResponseDto` |
| `DELETE /productos/{id}` | ADMIN o proveedor titular | — | 204 · `sin cuerpo` |
| `POST /productos/{id}/imagenes` | ADMIN o proveedor titular | Formulario · `{archivo}` | 201 · `ImagenResponseDto` |
| `PATCH /productos/{id}/imagenes/{imagenId}/principal` | ADMIN o proveedor titular | — | 200 · `ImagenResponseDto` |
| `DELETE /productos/{id}/imagenes/{imagenId}` | ADMIN o proveedor titular | — | 204 · `sin cuerpo` |

## Campos de entrada y salida

En las entradas, `*` marca los campos obligatorios del DTO. En PATCH envía únicamente los cambios. Los corchetes `[]` indican un arreglo.

### ProductoResponseDto

| Campo | Tipo | Restricción o valores |
|---|---|---|
| `id` | `number` | mín. 1 |
| `nombre` | `string` | — |
| `descripcion` | `string` | — |
| `ingredientes` | `string` | — |
| `valorNutricional` | `string` | — |
| `categoriaId` | `number` | mín. 1 |
| `proveedorId` | `number` | mín. 1 |
| `precio` | `number` | mín. 1 |
| `fechaVencimiento` | `date` | — |
| `descuento` | `number` | mín. 0, máx. 100 |
| `precioDescuento` | `number` | mín. 0 |
| `stock` | `number` | mín. 0 |
| `disponible` | `boolean` | — |
| `imagenes` | `ImagenResponseDto[]` | — |
| `tipoConservacion` | `string` | `Ambiente`, `Refrigerado`, `Congelado` |
| `valoracion` | `number` | mín. 0, máx. 5 |
| `cantidadResenas` | `number` | mín. 0 |
| `destacado` | `boolean` | — |

### ProductosPaginadosDto

| Campo | Tipo | Restricción o valores |
|---|---|---|
| `productos` | `ProductoResponseDto[]` | — |
| `total` | `number` | — |
| `pagina` | `number` | mín. 1 |
| `limite` | `number` | mín. 1, máx. 100 |
| `totalPaginas` | `number` | mín. 0 |

### FormularioProductoDto

| Campo | Tipo | Restricción o valores |
|---|---|---|
| `nombre` `*` | `string` | — |
| `descripcion` `*` | `string` | — |
| `ingredientes` `*` | `string` | — |
| `valorNutricional` | `string` | — |
| `categoriaId` `*` | `number` | mín. 1 |
| `proveedorId` | `number` | mín. 1 |
| `precio` `*` | `number` | mín. 0 |
| `fechaVencimiento` | `date` | — |
| `descuento` | `number` | mín. 0, máx. 100 |
| `tipoConservacion` `*` | `string` | `Ambiente`, `Refrigerado`, `Congelado` |
| `destacado` | `boolean` | — |
| `stock` | `number` | mín. 0 |
| `stockMinimo` | `number` | mín. 0 |
| `imagenes` | `archivo[]` | máx. de elementos 5 |

### UpdateProductoDto

| Campo | Tipo | Restricción o valores |
|---|---|---|
| `nombre` | `string` | — |
| `descripcion` | `string` | — |
| `ingredientes` | `string` | — |
| `valorNutricional` | `string` | — |
| `categoriaId` | `number` | mín. 1 |
| `proveedorId` | `number` | mín. 1 |
| `precio` | `number` | mín. 0 |
| `fechaVencimiento` | `date` | — |
| `descuento` | `number` | mín. 0, máx. 100 |
| `tipoConservacion` | `string` | `Ambiente`, `Refrigerado`, `Congelado` |
| `destacado` | `boolean` | — |

### ImagenResponseDto

| Campo | Tipo | Restricción o valores |
|---|---|---|
| `id` | `number` | — |
| `ruta` | `string` | — |
| `esPrincipal` | `boolean` | — |
