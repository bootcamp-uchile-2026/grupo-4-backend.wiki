# Productos

Servicio encargado de gestionar los productos disponibles en el ecommerce.

## Endpoints

- GET (`/productos`) - Obtener lista de productos con filtros opcionales
- GET (`/productos/top-ventas`) - Obtener productos más vendidos
- GET (`/productos/{id}`) - Obtener producto por ID
- POST (`/productos`) - Crear producto
- PATCH (`/productos/{id}`) - Actualizar producto
- DELETE (`/productos/{id}`) - Eliminar producto

## Descripción

El servicio de Productos permite consultar, crear, actualizar y eliminar productos del catálogo.

También permite filtrar productos y consultar los productos más vendidos.

## Modelos

### Producto

- `id`
- `nombre`
- `descripcion`
- `ingredientes`
- `valorNutricional`
- `categoriaId`
- `proveedorId`
- `precio`
- `fechaVencimiento`
- `descuento`
- `precioDescuento`
- `imagen`
- `tipoConservacion`
- `valoracion`
- `favorito`