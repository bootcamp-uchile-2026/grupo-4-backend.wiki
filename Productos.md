# Productos

Servicio encargado de gestionar los productos disponibles en el ecommerce.

El servicio permite consultar, crear, actualizar y eliminar productos, además de realizar búsquedas mediante filtros y consultar los productos más vendidos.

---

Las consultas son públicas. ADMIN puede gestionar todos los productos y PROVEEDOR únicamente los propios. Solo ADMIN puede destacar productos.

## Endpoints

- GET /productos - Obtener lista de productos con filtros opcionales
- GET /productos/top-ventas - Obtener productos más vendidos
- GET /productos/{id} - Obtener producto por ID
- POST /productos - Crear producto
- PATCH /productos/{id} - Actualizar producto
- DELETE /productos/{id} - Eliminar producto
- POST /productos/{id}/imagenes - Agregar imagen
- PATCH /productos/{id}/imagenes/{imagenId}/principal - Establecer imagen principal
- DELETE /productos/{id}/imagenes/{imagenId} - Eliminar imagen

---

## Modelo
### Producto

Representa un producto disponible en el catálogo del ecommerce.

| Campo | Tipo | Descripción |
|---|---|---|
|id	|number	|Identificador único del producto|
|nombre|	string	|Nombre del producto|
|descripcion	|string	|Descripción del producto|
|ingredientes	|string	|Ingredientes del producto|
|valorNutricional|	string	|Información nutricional|
|categoriaId	|number	|Identificador de la categoría|
|proveedorId	|number	|Identificador del proveedor|
|precio	|number	|Precio del producto|
|fechaVencimiento	|Date	|Fecha de vencimiento|
|descuento	|number	|Porcentaje de descuento|
|precioDescuento|	number	|Precio final con descuento|
| imagenes | ImagenResponseDto[] | Imágenes del producto |
| stock | number | Cantidad disponible |
| disponible | boolean | Indica si el stock es mayor que cero |
|tipoConservacion|	TipoConservacion	|Tipo de conservación requerido|
|valoracion	|number	|Valoración promedio del producto|
| cantidadResenas | number | Número de reseñas del producto |
| destacado | boolean | Indica si la tienda destaca el producto |


### Enumeraciones
#### TipoConservacion

Define las condiciones de conservación requeridas por el producto.

Valores disponibles:

- Ambiente
- Refrigerado
- Congelado

```typescript
enum TipoConservacion {
  AMBIENTE = 'Ambiente',
  REFRIGERADO = 'Refrigerado',
  CONGELADO = 'Congelado',
}
```
## DTOs
### CreateProductoDto

DTO utilizado para crear un nuevo producto. Los campos opcionales pueden omitirse en la solicitud.

Validaciones definidas: nombre, descripción e ingredientes deben ser textos no vacíos ni compuestos solo por espacios; `categoriaId` y `proveedorId` deben ser enteros mayores o iguales a 1; `precio` debe ser un entero mayor o igual a 0; `descuento`, si se proporciona, debe ser un entero entre 0 y 100; `fechaVencimiento`, si se proporciona, debe ser una fecha válida; `tipoConservacion` debe pertenecer a la enumeración correspondiente.

#### Campos

| Campo | Tipo | Requerido | Descripción |
|---|---|---|---|
|nombre	|string	|Sí	|Nombre del producto|
|descripcion|	string|	Sí|	Descripción del producto|
|ingredientes|	string|	Sí|	Ingredientes del producto|
|valorNutricional|	string	|No	|Información nutricional|
|categoriaId|	number|	Sí	|ID de la categoría|
| proveedorId | number | Solo ADMIN | Para PROVEEDOR se obtiene de su cuenta |
|precio	|number|	Sí|	Precio del producto|
|fechaVencimiento|	Date|	No	|Fecha de vencimiento|
|descuento|	number|	No|	Porcentaje de descuento|
| imagenes | File[] | No | Imágenes del producto |
| stock | number | No | Cantidad inicial, por defecto 0 |
| stockMinimo | number | No | Stock mínimo, por defecto 0 |
| destacado | boolean | No | Destacado de la tienda (ADMIN) |
|tipoConservacion|	TipoConservacion|	Sí|	Tipo de conservación|

El alta utiliza `multipart/form-data`, incluso sin imágenes. El campo `imagenes` se puede repetir hasta cinco veces, con archivos JPG, PNG o WEBP de hasta 1 MB cada uno. La primera imagen queda como principal.

#### Ejemplo de Request Body

| Campo | Valor de ejemplo |
|-------|------------------|
| nombre | Mermelada de frutilla |
| descripcion | Mermelada artesanal elaborada con frutillas. |
| ingredientes | Frutillas, azúcar, jugo de limón |
| valorNutricional | 250 kcal por 100g |
| categoriaId | 1 |
| proveedorId | 1 |
| precio | 5990 |
| fechaVencimiento | 2026-12-31 |
| descuento | 10 |
| tipoConservacion | Refrigerado |
| stock | 20 |
| stockMinimo | 3 |
| imagenes | portada.jpg |

### UpdateProductoDto

DTO utilizado para actualizar parcialmente un producto existente.

Los campos son opcionales. Las imágenes tienen sus propios endpoints y las cantidades se modifican mediante [Stock](Stock).

Esto permite modificar solamente los campos necesarios.

#### Ejemplo de Request Body

```json
{
  "precio": 6490,
  "descuento": 15
}
```

### ProductoQueryDto

DTO utilizado para definir los parámetros opcionales de búsqueda de productos. `categoriaId` y `proveedorId` deben ser enteros mayores o iguales a 1; `precioMin` y `precioMax` deben ser enteros mayores o iguales a 0; `tipoConservacion` debe corresponder a un valor del enum; `tieneDescuento` acepta `true` o `false`; `nombre` debe ser texto y no contener exclusivamente espacios.

| Campo | Tipo | Requerido | Descripción |
|---|---|---|---|
|nombre	     |string	|No	|Busca productos cuyo nombre contenga el texto indicado|
|categoriaId     |number	|No	|Filtra por categoría|
|proveedorId     |number	|No	|Filtra por proveedor|
|precioMin	     |number	|No	|Precio mínimo|
|precioMax	     |number	|No	|Precio máximo|
|tipoConservacion|	TipoConservacion	|No	|Filtra por tipo de conservación|
|tieneDescuento	|boolean	|No	|Filtra productos que tienen descuento|
| disponible | boolean | No | Filtra por disponibilidad |
| destacado | boolean | No | Filtra los destacados de la tienda |
| pagina | number | No | Desde 1 |
| limite | number | No | De 1 a 100, por defecto 9 al paginar |
| orden | string | No | valoracion, precio_asc, precio_desc, nombre_asc, nombre_desc o recientes |

### ProductoResponseDto

DTO utilizado para representar la respuesta de los endpoints de Productos.

```json
{
  "id": 1,
  "nombre": "Mermelada de frutilla",
  "descripcion": "Mermelada artesanal elaborada con frutillas de la zona central.",
  "ingredientes": "Frutillas, azúcar, jugo de limón",
  "valorNutricional": "Energía: 250 kcal por 100g",
  "categoriaId": 1,
  "proveedorId": 1,
  "precio": 5990,
  "fechaVencimiento": "2026-12-31",
  "descuento": 10,
  "precioDescuento": 5391,
  "tipoConservacion": "Ambiente",
  "valoracion": 4.8,
  "imagenes": [
    {
      "id": 1,
      "ruta": "/uploads/productos/ejemplo-1.jpg",
      "esPrincipal": true
    }
  ],
  "stock": 20,
  "disponible": true,
  "cantidadResenas": 5,
  "destacado": false
}
```

---

## Endpoints detallados

## GET /productos

Obtiene una lista de productos aplicando filtros opcionales.

### Query Parameters

Todos los parámetros son opcionales.

- ?nombre=Mermelada
- &categoriaId=1
- &proveedorId=1
- &precioMin=3000
- &precioMax=10000
- &tipoConservacion=Refrigerado
- &tieneDescuento=true
- &disponible=true
- &destacado=true
- &pagina=1
- &limite=9
- &orden=valoracion

### Ejemplo de solicitud

```http
GET /productos?nombre=Mermelada&categoriaId=1&precioMax=10000
```

### Response — 200 OK
```json
[
  {
    "id": 1,
    "nombre": "Mermelada de frutilla",
    "descripcion": "Mermelada artesanal elaborada con frutillas de la zona central.",
    "ingredientes": "Frutillas, azúcar, jugo de limón",
    "valorNutricional": "Energía: 250 kcal por 100g",
    "categoriaId": 1,
    "proveedorId": 1,
    "precio": 5990,
    "fechaVencimiento": "2026-12-31",
    "descuento": 10,
    "precioDescuento": 5391,
    "tipoConservacion": "Ambiente",
    "valoracion": 4.8,
    "imagenes": [
      {
        "id": 1,
        "ruta": "/uploads/productos/ejemplo-1.jpg",
        "esPrincipal": true
      }
    ],
    "stock": 20,
    "disponible": true,
    "cantidadResenas": 5,
    "destacado": false
  }
]
```

### Ejemplo de solicitud con paginación

Si se envía `pagina` o `limite`, el resultado incluye los datos de paginación. Sin ambos parámetros se obtiene un arreglo, incluso si se utiliza `orden`.

```http
GET /productos?pagina=1&limite=1&orden=valoracion
```

### Response — 200 OK

```json
{
  "productos": [
    {
      "id": 1,
      "nombre": "Mermelada de frutilla",
      "descripcion": "Mermelada artesanal elaborada con frutillas de la zona central.",
      "ingredientes": "Frutillas, azúcar, jugo de limón",
      "valorNutricional": "Energía: 250 kcal por 100g",
      "categoriaId": 1,
      "proveedorId": 1,
      "precio": 5990,
      "fechaVencimiento": "2026-12-31",
      "descuento": 10,
      "precioDescuento": 5391,
      "tipoConservacion": "Ambiente",
      "valoracion": 4.8,
      "imagenes": [
        {
          "id": 1,
          "ruta": "/uploads/productos/ejemplo-1.jpg",
          "esPrincipal": true
        }
      ],
      "stock": 20,
      "disponible": true,
      "cantidadResenas": 5,
      "destacado": false
    }
  ],
  "total": 11,
  "pagina": 1,
  "limite": 1,
  "totalPaginas": 11
}
```

### Response — 400 Bad Request

Se produce cuando los parámetros de búsqueda no son válidos.

```json
{
  "statusCode": 400,
  "message": "Los parámetros de búsqueda no son válidos."
}
```

## GET /productos/top-ventas

Ordena los productos activos por unidades vendidas. Excluye del cálculo los pedidos pendientes y cancelados.

### Query Parameters


| Parámetro | Tipo  | Requerido | Valor por defecto |Descripción |
|---|---|---|---|---|
|limite	    |number	|No	        |5	                |Cantidad máxima de productos a retornar (valor previsto mayor a 0)|


### Ejemplo de solicitud

```http
GET /productos/top-ventas?limite=10
```

Si no se especifica `limite`, se utiliza el valor 5. El parámetro se convierte a entero; los valores no enteros producen un error de validación.

### Response — 200 OK

```json
[
  {
    "id": 1,
    "nombre": "Mermelada de frutilla",
    "descripcion": "Mermelada artesanal elaborada con frutillas de la zona central.",
    "ingredientes": "Frutillas, azúcar, jugo de limón",
    "valorNutricional": "Energía: 250 kcal por 100g",
    "categoriaId": 1,
    "proveedorId": 1,
    "precio": 5990,
    "fechaVencimiento": "2026-12-31",
    "descuento": 10,
    "precioDescuento": 5391,
    "tipoConservacion": "Ambiente",
    "valoracion": 4.8,
    "imagenes": [
      {
        "id": 1,
        "ruta": "/uploads/productos/ejemplo-1.jpg",
        "esPrincipal": true
      }
    ],
    "stock": 20,
    "disponible": true,
    "cantidadResenas": 5,
    "destacado": false
  }
]
```

### Response — 400 Bad Request

El límite indicado no es válido.

```json
{
  "statusCode": 400,
  "message": "El límite indicado no es válido."
}
```

## GET /productos/{id}

Obtiene un producto específico mediante su identificador.

### Path Parameters

| Parámetro	| Tipo | Requerido | Descripción |
|---|---|---|---|
|id	        |number|Sí	|Identificador único del producto|


### Ejemplo de solicitud

```http
GET /productos/1
```

### Response — 200 OK

```json
{
  "id": 1,
  "nombre": "Mermelada de frutilla",
  "descripcion": "Mermelada artesanal elaborada con frutillas de la zona central.",
  "ingredientes": "Frutillas, azúcar, jugo de limón",
  "valorNutricional": "Energía: 250 kcal por 100g",
  "categoriaId": 1,
  "proveedorId": 1,
  "precio": 5990,
  "fechaVencimiento": "2026-12-31",
  "descuento": 10,
  "precioDescuento": 5391,
  "tipoConservacion": "Ambiente",
  "valoracion": 4.8,
  "imagenes": [
    {
      "id": 1,
      "ruta": "/uploads/productos/ejemplo-1.jpg",
      "esPrincipal": true
    }
  ],
  "stock": 20,
  "disponible": true,
  "cantidadResenas": 5,
  "destacado": false
}
```

### Response — 400 Bad Request

El ID proporcionado no es válido.

```json
{
  "statusCode": 400,
  "message": "El ID del producto no es válido."
}
```

### Response — 404 Not Found

El producto no existe.

```json
{
  "statusCode": 404,
  "message": "Producto no encontrado."
}
```

## POST /productos
Crea un nuevo producto.

### Request Body

Utiliza `multipart/form-data` con los campos de CreateProductoDto y las imágenes opcionales.

| Campo | Valor de ejemplo |
|-------|------------------|
| nombre | Mermelada de frutilla |
| descripcion | Mermelada artesanal elaborada con frutillas. |
| ingredientes | Frutillas, azúcar, jugo de limón |
| valorNutricional | 250 kcal por 100g |
| categoriaId | 1 |
| proveedorId | 1 |
| precio | 5990 |
| fechaVencimiento | 2026-12-31 |
| descuento | 10 |
| tipoConservacion | Refrigerado |
| stock | 20 |
| stockMinimo | 3 |
| imagenes | portada.jpg |

### Response — 201 Created

```json
{
  "id": 1,
  "nombre": "Mermelada de frutilla",
  "descripcion": "Mermelada artesanal elaborada con frutillas.",
  "ingredientes": "Frutillas, azúcar, jugo de limón",
  "valorNutricional": "250 kcal por 100g",
  "categoriaId": 1,
  "proveedorId": 1,
  "precio": 5990,
  "fechaVencimiento": "2026-12-31",
  "descuento": 10,
  "precioDescuento": 5391,
  "tipoConservacion": "Refrigerado",
  "valoracion": 0,
  "imagenes": [
    {
      "id": 1,
      "ruta": "/uploads/productos/ejemplo-1.jpg",
      "esPrincipal": true
    }
  ],
  "stock": 20,
  "disponible": true,
  "cantidadResenas": 0,
  "destacado": false
}
```

### Response — 400 Bad Request

Los datos enviados no son válidos.

```json
{
  "statusCode": 400,
  "message": "Los datos del producto no son válidos."
}
```

### Response — 403 Forbidden

El usuario no puede crear el producto o intenta destacarlo sin ser administrador.

### Response — 413 Payload Too Large

Una imagen supera el límite de 1 MB.

### Response — 415 Unsupported Media Type

La solicitud debe enviarse como `multipart/form-data`.

## PATCH /productos/{id}

Actualiza parcialmente los datos de un producto existente.

### Path Parameters

| Parámetro | Tipo | Requerido | Descripción |
|---|---|---|---|
|id         |number|	Sí	   | Identificador único del producto|

### Request Body

Utiliza UpdateProductoDto. Todos los campos son opcionales.

```json
{
  "precio": 6490,
  "descuento": 15
}
```

### Response — 200 OK

```json
{
  "id": 1,
  "nombre": "Mermelada de frutilla",
  "descripcion": "Mermelada artesanal elaborada con frutillas.",
  "ingredientes": "Frutillas, azúcar, jugo de limón",
  "valorNutricional": "250 kcal por 100g",
  "categoriaId": 1,
  "proveedorId": 1,
  "precio": 6490,
  "fechaVencimiento": "2026-12-31",
  "descuento": 15,
  "precioDescuento": 5516.5,
  "tipoConservacion": "Refrigerado",
  "valoracion": 4.8,
  "imagenes": [
    {
      "id": 1,
      "ruta": "/uploads/productos/ejemplo-1.jpg",
      "esPrincipal": true
    }
  ],
  "stock": 20,
  "disponible": true,
  "cantidadResenas": 5,
  "destacado": false
}
```

### Response — 400 Bad Request

El ID o los datos enviados no son válidos.

```json
{
  "statusCode": 400,
  "message": "El ID o los datos del producto no son válidos."
}
```

### Response — 404 Not Found

El producto no existe.

```json
{
  "statusCode": 404,
  "message": "Producto no encontrado."
}
```

## DELETE /productos/{id}

Elimina un producto mediante su identificador.

### Path Parameters

| Parámetro	| Tipo | Requerido | Descripción|
|---|---|---|---|
|id	        |number|	Sí	   |Identificador único del producto

### Ejemplo de solicitud

```http
DELETE /productos/1
```

### Response — 204 No Content

El producto fue eliminado correctamente.

No se retorna un cuerpo en la respuesta.

### Response — 400 Bad Request

El ID proporcionado no es válido.

```json
{
  "statusCode": 400,
  "message": "El ID del producto no es válido."
}
```

### Response — 404 Not Found

El producto no existe.

```json
{
  "statusCode": 404,
  "message": "Producto no encontrado."
}
```

## POST /productos/{id}/imagenes

Agrega una imagen al producto existente.

### Path Parameters

| Parámetro | Tipo | Requerido | Descripción |
|-----------|------|-----------|-------------|
| id | number | Sí | Identificador del producto |

### Request Body

Utiliza `multipart/form-data` con un único archivo en el campo `archivo`.

### Response — 201 Created

```json
{
  "id": 1,
  "ruta": "/uploads/productos/ejemplo-1.jpg",
  "esPrincipal": true
}
```

## PATCH /productos/{id}/imagenes/{imagenId}/principal

Define la imagen principal del producto.

### Path Parameters

| Parámetro | Tipo | Requerido | Descripción |
|-----------|------|-----------|-------------|
| id | number | Sí | Identificador del producto |
| imagenId | number | Sí | Identificador de la imagen |

### Response — 200 OK

```json
{
  "id": 1,
  "ruta": "/uploads/productos/ejemplo-1.jpg",
  "esPrincipal": true
}
```

## DELETE /productos/{id}/imagenes/{imagenId}

Elimina la imagen asociada al producto.

### Path Parameters

| Parámetro | Tipo | Requerido | Descripción |
|-----------|------|-----------|-------------|
| id | number | Sí | Identificador del producto |
| imagenId | number | Sí | Identificador de la imagen |

### Response — 204 No Content

No se retorna un cuerpo en la respuesta.
