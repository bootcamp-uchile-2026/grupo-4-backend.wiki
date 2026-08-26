# Documentación de la API Backend LaSobremesa

Documentación técnica de los servicios, endpoints, modelos y contratos de la API Backend del ecommerce **LaSobremesa**.

Esta Wiki tiene como objetivo centralizar la documentación de la API y facilitar el desarrollo, integración y mantenimiento de los distintos servicios del proyecto.

---

## Sobre el proyecto

**LaSobremesa** es un ecommerce orientado a la comercialización de productos artesanales provenientes de proveedores locales.

El backend expone una API REST encargada de gestionar los principales recursos del sistema, incluyendo catálogo de productos, categorías, usuarios, proveedores, direcciones, carrito, pedidos y procesos asociados a la compra.

---

## Servicios

### Catálogo

Servicios relacionados con los productos disponibles en la tienda.

- [Productos](Productos)
- [Categorías](Categorías)
- Favoritos
- Disponibilidad y stock

### Usuarios y proveedores

Servicios relacionados con los usuarios del sistema, proveedores locales y sus direcciones.

- [Usuarios](Usuarios)
- [Proveedores](Proveedores)
- [Direcciones](Direcciones)
- Perfil de usuario
- Tarjetas

### Carrito y pedidos

Servicios relacionados con el proceso de compra y gestión de pedidos.

- Carrito
- Ítems del carrito
- Pedidos
- Detalle de pedidos
- Estados de pedidos
- Historial de pedidos

### Checkout

Servicios relacionados con el proceso de finalización de compra.

- Checkout
- Datos de despacho
- Datos de facturación
- Métodos de pago
- Confirmación de compra

### Autenticación y cuenta

Servicios relacionados con autenticación, registro y gestión de cuentas.

- Autenticación
- Cuenta
- Registro
- Recuperación de contraseña
- Verificación de correo electrónico

### Comunidad y fidelización

Servicios relacionados con la interacción de los usuarios y su relación con el ecommerce.

- [Suscripciones](Suscripciones)
- [Reseñas](Reseñas)

### Despacho

Servicios relacionados con la gestión y seguimiento del despacho de los pedidos.

- Despacho
- Métodos de entrega
- Tiempo de entrega
- Seguimiento de despacho
- Zonas de despacho

---

## Organización de la API

La API está organizada en servicios independientes según el dominio funcional del ecommerce.

| Dominio | Servicios |
|---|---|
| Catálogo | Productos, Categorías, Favoritos, Disponibilidad y stock |
| Usuarios y proveedores | Usuarios, Proveedores, Direcciones, Perfil de usuario, Tarjetas |
| Compra | Carrito, Ítems del carrito, Pedidos, Detalle de pedidos, Estados de pedidos, Historial de pedidos |
| Checkout | Checkout, Datos de despacho, Datos de facturación, Métodos de pago, Confirmación de compra |
| Autenticación y cuenta | Autenticación, Cuenta, Registro, Recuperación de contraseña, Verificación de correo electrónico |
| Comunidad y fidelización | Suscripciones, Reseñas |
| Logística | Despacho, Métodos de entrega, Tiempo de entrega, Seguimiento de despacho, Zonas de despacho |

---

## Estado de los servicios

| Servicio | Estado |
|---|---|
| Productos | 🟢 OK |
| Categorías | 🟢 OK |
| Favoritos | 🟡 En desarrollo |
| Disponibilidad y stock | 🟡 En desarrollo |
| Usuarios | 🟢 OK |
| Proveedores | 🟢 OK |
| Direcciones | 🟢 OK |
| Perfil de usuario | 🟡 En desarrollo |
| Tarjetas | 🟡 En desarrollo |
| Carrito | 🟡 En desarrollo |
| Ítems del carrito | 🟡 En desarrollo |
| Pedidos | 🟡 En desarrollo |
| Detalle de pedidos | 🟡 En desarrollo |
| Estados de pedidos | 🟡 En desarrollo |
| Historial de pedidos | 🟡 En desarrollo |
| Checkout | 🟡 En desarrollo |
| Datos de despacho | 🟡 En desarrollo |
| Datos de facturación | 🟡 En desarrollo |
| Métodos de pago | 🟡 En desarrollo |
| Confirmación de compra | 🟡 En desarrollo |
| Autenticación | 🟡 En desarrollo |
| Cuenta | 🟡 En desarrollo |
| Registro | 🟡 En desarrollo |
| Recuperación de contraseña | 🟡 En desarrollo |
| Verificación de correo electrónico | 🟡 En desarrollo |
| Suscripciones | 🟢 OK |
| Reseñas | 🟡 En desarrollo |
| Despacho | 🟡 En desarrollo |
| Métodos de entrega | 🟡 En desarrollo |
| Tiempo de entrega | 🟡 En desarrollo |
| Seguimiento de despacho | 🟡 En desarrollo |
| Zonas de despacho | 🟡 En desarrollo |

> Los estados corresponden al avance actual del proyecto y pueden cambiar durante el desarrollo.

---

## Flujo de ramas

El desarrollo colaborativo utiliza un flujo basado en ramas de funcionalidades (`feature`).

### Rama principal

La rama `main` contiene el código estable del proyecto y no se utiliza para desarrollar directamente.

### Ramas de funcionalidades

Cada servicio o funcionalidad se desarrolla en una rama independiente utilizando la siguiente nomenclatura:

`feature/<nombre-del-servicio>`

Ejemplos:

- `feature/productos`
- `feature/categorias`
- `feature/direcciones`
- `feature/usuarios`
- `feature/proveedores`

### Pull Requests

Una vez finalizado el desarrollo de una funcionalidad, se crea un Pull Request desde la rama `feature/*` correspondiente hacia `main`.

Los cambios deben ser revisados antes de realizar el merge.

---

## Convenciones de la API

La API utiliza una arquitectura REST y sigue las siguientes convenciones:

### Métodos HTTP

| Método | Uso |
|---|---|
| `GET` | Consultar recursos |
| `POST` | Crear recursos |
| `PUT` | Actualizar completamente un recurso |
| `PATCH` | Actualizar parcialmente un recurso |
| `DELETE` | Eliminar recursos |

### Parámetros

- Los identificadores de recursos se utilizan como parámetros de ruta.
- Los filtros de búsqueda se envían mediante query parameters.
- Los datos para crear o actualizar recursos se envían mediante `Request Body`.

### Respuestas

Las respuestas exitosas utilizan códigos HTTP según la operación realizada.

| Código | Uso |
|---|---|
| `200 OK` | Operación exitosa |
| `201 Created` | Recurso creado correctamente |
| `204 No Content` | Operación exitosa sin contenido |
| `400 Bad Request` | Datos o parámetros inválidos |
| `404 Not Found` | Recurso no encontrado |
| `409 Conflict` | Conflicto con el estado actual del recurso |

---

## Documentación de cada servicio

Cada página de servicio contiene:

- Descripción del servicio.
- Endpoints disponibles.
- Modelos utilizados.
- DTOs de entrada y salida.
- Parámetros de ruta.
- Query parameters.
- Request Bodies.
- Ejemplos de respuestas.
- Códigos HTTP.
- Respuestas de error.

---

## Contratos de la API

Los contratos de los endpoints se documentan utilizando **Swagger/OpenAPI**.

La documentación incluye:

- Parámetros de entrada.
- DTOs.
- Tipos de respuesta.
- Códigos HTTP.
- Ejemplos de datos.
- Respuestas de error.

La documentación Swagger sirve como referencia técnica complementaria a esta Wiki.

---

## Alcance del Hito 1

Durante el Hito 1 se define la estructura inicial del backend y los principales contratos de la API.

Entre los aspectos considerados se encuentran:

- Definición de los principales dominios del sistema.
- Identificación de los servicios necesarios para el ecommerce.
- Definición de entidades y modelos.
- Definición de DTOs.
- Diseño de endpoints REST.
- Definición de parámetros de entrada.
- Definición de respuestas de la API.
- Documentación de los endpoints mediante Swagger.
- Documentación técnica de los servicios mediante esta Wiki.
- Definición de responsabilidades dentro del equipo.

---

## Servicios definidos

A continuación se indican los endpoints actualmente definidos para cada servicio.

### Productos

- `GET /productos` - Obtener lista de productos con filtros opcionales
- `GET /productos/top-ventas` - Obtener productos más vendidos
- `GET /productos/{id}` - Obtener producto por ID
- `POST /productos` - Crear producto
- `PATCH /productos/{id}` - Actualizar producto
- `DELETE /productos/{id}` - Eliminar producto

### Categorías

- `GET /categorias` - Obtener lista de categorías con filtro opcional por nombre
- `GET /categorias/top` - Obtener categorías más utilizadas
- `GET /categorias/{id}` - Obtener categoría por ID
- `POST /categorias` - Crear categoría
- `PATCH /categorias/{id}` - Actualizar categoría
- `DELETE /categorias/{id}` - Eliminar categoría

### Direcciones

- `GET /direcciones` - Obtener lista de direcciones
- `GET /direcciones/{id}` - Obtener dirección por ID
- `POST /direcciones` - Crear dirección
- `PATCH /direcciones/{id}` - Actualizar dirección
- `DELETE /direcciones/{id}` - Eliminar dirección

### Usuarios

- `GET /usuarios` - Obtener lista de usuarios
- `GET /usuarios/{id}` - Obtener usuario por ID
- `POST /usuarios` - Crear usuario
- `PATCH /usuarios/{id}` - Actualizar usuario
- `DELETE /usuarios/{id}` - Eliminar usuario

### Proveedores

- `GET /proveedores` - Obtener lista de proveedores
- `GET /proveedores/{id}` - Obtener proveedor por ID
- `POST /proveedores` - Crear proveedor
- `PATCH /proveedores/{id}` - Actualizar proveedor
- `DELETE /proveedores/{id}` - Eliminar proveedor

### Carrito y Pedidos

- `GET /cart` - Obtener carrito actual del usuario
- `POST /cart/items` - Agregar producto al carrito
- `PUT /cart/items/{itemId}` - Actualizar cantidad de un ítem
- `DELETE /cart/items/{itemId}` - Eliminar ítem del carrito
- `DELETE /cart` - Vaciar carrito completo
- `GET /orders` - Listar pedidos del usuario
- `GET /orders/{orderId}` - Ver detalle de un pedido
- `POST /orders` - Crear pedido
- `PATCH /orders/{orderId}/cancel` - Cancelar un pedido
- `GET /orders/{orderId}/status` - Consultar estado del pedido

### Checkout

- `POST /checkout/start` - Iniciar proceso de checkout desde el carrito
- `GET /checkout/{checkoutId}` - Obtener estado y datos del checkout en curso
- `PUT /checkout/{checkoutId}/shipping` - Definir o actualizar dirección de envío
- `PUT /checkout/{checkoutId}/billing` - Definir o actualizar datos de facturación
- `PUT /checkout/{checkoutId}/payment-method` - Seleccionar método de pago
- `POST /checkout/{checkoutId}/apply-coupon` - Aplicar cupón de descuento
- `POST /checkout/{checkoutId}/confirm` - Confirmar y procesar el pago

### Autenticación y Cuenta

- `POST /auth/login` - Iniciar sesión
- `POST /auth/logout` - Cerrar sesión
- `POST /auth/forgot-password` - Solicitar recuperación de contraseña
- `POST /auth/reset-password` - Establecer nueva contraseña con token
- `GET /account` - Obtener datos del perfil del usuario autenticado
- `PUT /account` - Actualizar datos del perfil
- `PATCH /account/password` - Cambiar contraseña
- `DELETE /account` - Eliminar cuenta
- `GET /account/addresses` - Listar direcciones guardadas
- `POST /account/addresses` - Agregar nueva dirección

### Registro

- `POST /auth/register` - Crear nueva cuenta de usuario
- `POST /auth/verify-email` - Verificar email con token
- `POST /auth/resend-verification` - Reenviar email de verificación

### Suscripciones

- `GET (/subscriptions)` - Obtener suscripciones
- `GET (/subscriptions/{subscriptionId})` - Obtener estado de suscripción
- `GET (/subscriptions/{subscriptionId}/productos)` - Obtener productos incluidos en suscripción
- `GET (/subscriptions/{subscriptionId}/payment-method)` - Asignar método de pago
- `POST (/subscriptions/{subscriptionId})` - Asignar suscripción a cliente
- `POST (/subscriptions/{subscriptionId}/confirm)` - Procesar pago de suscripción
- `PATCH (/subscriptions/{subscriptionId})` - Modificar suscripción
- `PUT(/subscriptions/{subscriptionId})` - Modificar datos de suscripción
- `DELETE (/subscriptions/{subscriptionId})` - Remover suscripción

### Reseñas

- `GET (/reviews/best)` - Obtener todas las reviews ordenadas de mayor calificación a menor (query: productoId, query: proveedorId, query: categoriaProducto)
- `GET (/reviews/worst)` - Obtener todas las reviews ordenadas de menor calificación a mayor (query: productoId, query: proveedorId, query: categoriaProducto)
- `POST (/reviews)` - Registrar reseña para un producto específico (query: productoId)
- `POST (/reviews/{reviewId})` - Responder reseña para un producto específico (Solo proveedor) (query: productoId)
- `PATCH (/reviews/{reviewId})` - Modificar datos reseña
- `PUT (/reviews/{reviewId})` - Modificar reseña
- `DELETE (/reviews/{reviewId})` - Eliminar reseña 

### Despacho

- `GET (/shipping/{shippingId})` - Obtener estado de despacho
- `GET (/shipping/{pedidoId})` - Obtener despachos disponibles para determinado pedido (query: shippingId)
- `GET (/shipping)` - Obtener todos los despachos
- `PUT(/shipping/{shippingId})` - Modificar despacho
- `PATCH (/shipping/{shippingId})` - Modificar datos de despacho 
- `DELETE (/shipping/{shippingId})` - Eliminar despacho
