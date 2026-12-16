# Documentación de la API Backend LaSobremesa

Documentación técnica de los servicios, endpoints, modelos y contratos de la API Backend del ecommerce **LaSobremesa**.

Esta Wiki tiene como objetivo centralizar la documentación de la API y facilitar el desarrollo, integración y mantenimiento de los distintos servicios del proyecto.

---

## Sobre el proyecto

**LaSobremesa** es un ecommerce orientado a la comercialización de productos artesanales provenientes de proveedores locales.

El backend expone una API REST organizada en distintos dominios de negocio, incluyendo catálogo, usuarios y proveedores, carrito y pedidos, checkout, autenticación y cuenta, comunidad y fidelización, y logística.

---

- **Versión documentada:** 1.3.0
- **URL base:** [https://13-184-190-150.sslip.io](https://13-184-190-150.sslip.io)
- **Swagger:** [Documentación interactiva](https://13-184-190-150.sslip.io/api)
- [Modelo de datos](Modelo-de-datos)
- [Despliegue](Despliegue)

## Servicios

### Catálogo

Servicios relacionados con los productos disponibles en la tienda.

- [Productos](Productos)
- [Categorías](Categorías)
- [Favoritos](Favoritos)
- [Stock](Stock)

### Usuarios y proveedores

Servicios relacionados con los usuarios del sistema, proveedores locales y sus direcciones.

- [Usuarios](Usuarios)
- [Proveedores](Proveedores)
- [Direcciones](Direcciones)
- [Tarjetas](Tarjetas)

### Carrito y pedidos

Servicios relacionados con el proceso de compra y gestión de pedidos.

- [Carrito](Carrito)
- [Ítems del carrito](Carrito)
- [Pedidos](Pedidos)
- [Detalle de pedidos](Pedidos)
- [Estados de pedidos](Pedidos)
- [Historial de pedidos](Pedidos)

### Checkout

Servicios relacionados con el proceso de finalización de compra.

- [Checkout](Checkout)
- [Datos de despacho](Direcciones)
- [Datos de facturación](Datos-de-facturación)
- [Métodos de pago](Tarjetas)
- [Confirmación de compra](Confirmación-de-compra)

### Autenticación y cuenta

Servicios relacionados con autenticación, registro y gestión de cuentas.

- [Autenticación](Autenticación)
- Cuenta
- Registro
- Recuperación de contraseña
- Verificación de correo electrónico

### Comunidad y fidelización

Servicios relacionados con la interacción de los usuarios y su relación con el ecommerce.

- [Suscripciones](Suscripciones)
- [Reseñas](Reseñas)

### Logística

Servicios relacionados con la gestión y seguimiento del despacho de los pedidos.

- [Despacho](Despachos)
- [Métodos de entrega](Despachos)
- [Tiempo de entrega](Despachos)
- [Seguimiento de despacho](Despachos)
- [Zonas de despacho](Despachos)

---

## Relación con el Sitemap y Wireframes

La definición de los dominios y servicios del backend se realizó considerando el Sitemap general del proyecto y el nivel de detalle presente en los wireframes.

El Sitemap representa la estructura general de navegación, mientras que los wireframes detallan las funcionalidades asociadas a cada sección. Por este motivo, algunas funcionalidades del backend pueden no aparecer explícitamente en el Sitemap, pero sí estar representadas en los wireframes.

La siguiente tabla muestra la relación entre las secciones del Sitemap, las funcionalidades identificadas, los dominios del backend y los servicios correspondientes.

| Sección del Sitemap | Funcionalidad | Dominio | Servicio |
|---------------------|---------------|---------|----------|
| Productos | Catálogo (Lista de productos) | Catálogo | Productos |
| Productos | Catálogo (Lista de productos) | Catálogo | Categorías |
| Productos | Catálogo (Lista de productos) | Catálogo | Stock |
| Productos | Detalle del producto | Catálogo | Productos |
| Productos | Reseñas del producto | Comunidad y fidelización | Reseñas |
| Historias | Productores | Usuarios y proveedores | Proveedores |
| Historias | Perfil de cada productor | Usuarios y proveedores | Proveedores |
| Suscripción | Planes | Comunidad y fidelización | Suscripciones |
| Cuenta | Mis datos | Autenticación y cuenta | Usuarios |
| Cuenta | Mis datos (Direcciones) | Usuarios y proveedores | Direcciones |
| Cuenta | Mis pedidos | Carrito y pedidos | Pedidos |
| Cuenta | Mis pedidos | Carrito y pedidos | Detalle de pedidos |
| Cuenta | Mis pedidos | Carrito y pedidos | Estados de pedidos |
| Cuenta | Mis pedidos | Carrito y pedidos | Historial de pedidos |
| Cuenta | Mi suscripción | Comunidad y fidelización | Suscripciones |
| Cuenta | Favoritos | Catálogo | Favoritos |
| Cuenta | Tarjetas | Usuarios y proveedores | Tarjetas |
| Cuenta | Autenticación | Autenticación y cuenta | Autenticación |
| Cuenta | Registro | Autenticación y cuenta | Registro |
| Cuenta | Recuperación de contraseña | Autenticación y cuenta | Recuperación de contraseña |
| Cuenta | Verificación de correo electrónico | Autenticación y cuenta | Verificación de correo electrónico |
| Carrito | Carrito | Carrito y pedidos | Carrito |
| Carrito | Carrito | Carrito y pedidos | Ítems del carrito |
| Carrito | Checkout | Checkout | Checkout |
| Carrito | Checkout | Checkout | Datos de despacho |
| Carrito | Checkout | Checkout | Métodos de entrega |
| Carrito | Checkout | Checkout | Tiempo de entrega |
| Carrito | Checkout | Checkout | Datos de facturación |
| Carrito | Checkout | Checkout | Métodos de pago |
| Carrito | Compra exitosa | Checkout | Confirmación de compra |
| Ayuda | Envíos | Logística | Despacho |
| Ayuda | Envíos | Logística | Seguimiento de despacho |
| Ayuda | Envíos | Logística | Zonas de despacho |

---

## Organización de la API

La API está organizada en dominios funcionales, los cuales agrupan los distintos servicios del ecommerce.

| Dominio | Servicios |
|---|---|
| Catálogo | Productos, Categorías, Favoritos, Stock |
| Usuarios y proveedores | Usuarios, Proveedores, Direcciones, Tarjetas |
| Carrito y pedidos | Carrito, Ítems del carrito, Pedidos, Detalle de pedidos, Estados de pedidos, Historial de pedidos |
| Checkout | Checkout, Datos de despacho, Datos de facturación, Métodos de pago, Confirmación de compra |
| Autenticación y cuenta | Autenticación, Cuenta, Registro, Recuperación de contraseña, Verificación de correo electrónico |
| Comunidad y fidelización | Suscripciones, Reseñas |
| Logística | Despacho, Métodos de entrega, Tiempo de entrega, Seguimiento de despacho, Zonas de despacho |

---

## Estado de los servicios

La tabla corresponde a la versión 1.3.0. Puedes verificar la versión publicada en [Swagger](https://13-184-190-150.sslip.io/api). Las secciones de los hitos anteriores conservan el alcance original de cada entrega.

| Dominio | Servicio | Estado |
|---|---|---|
| Catálogo | Productos | 🟢 Implementado |
| Catálogo | Categorías | 🟢 Implementado |
| Catálogo | Favoritos | 🟢 Implementado |
| Catálogo | Stock | 🟢 Implementado |
| Usuarios y proveedores | Usuarios | 🟢 Implementado |
| Usuarios y proveedores | Proveedores | 🟢 Implementado |
| Usuarios y proveedores | Direcciones | 🟢 Implementado |
| Usuarios y proveedores | Tarjetas | 🟢 Pasarela simulada |
| Carrito y pedidos | Carrito | 🟢 Implementado |
| Carrito y pedidos | Ítems del carrito | 🟢 Implementado |
| Carrito y pedidos | Pedidos | 🟢 Implementado |
| Carrito y pedidos | Detalle de pedidos | 🟢 Implementado |
| Carrito y pedidos | Estados de pedidos | 🟢 Implementado |
| Carrito y pedidos | Historial de pedidos | 🟢 Implementado |
| Checkout | Checkout | 🟢 Implementado |
| Checkout | Datos de despacho | 🟢 Implementado |
| Checkout | Datos de facturación | 🟢 Implementado |
| Checkout | Métodos de pago | 🟢 Implementado |
| Checkout | Confirmación de compra | 🟢 Implementado |
| Autenticación y cuenta | Autenticación | 🟢 Implementado |
| Autenticación y cuenta | Cuenta | 🟡 Parcial |
| Autenticación y cuenta | Registro | 🟢 Implementado |
| Autenticación y cuenta | Recuperación de contraseña | 🟡 Parcial |
| Autenticación y cuenta | Verificación de correo electrónico | 🟡 Parcial |
| Comunidad y fidelización | Suscripciones | 🟢 Implementado |
| Comunidad y fidelización | Reseñas | 🟢 Implementado |
| Logística | Despacho | 🟢 Implementado |
| Logística | Métodos de entrega | 🟢 Implementado |
| Logística | Tiempo de entrega | 🟢 Implementado |
| Logística | Seguimiento de despacho | 🟢 Implementado |
| Logística | Zonas de despacho | 🟢 Implementado |

> Los estados corresponden al avance actual del proyecto y pueden cambiar durante el desarrollo.

---

## Flujo de ramas

El proyecto utiliza una estrategia de ramas para organizar el desarrollo, integrar las funcionalidades y mantener estable la versión principal.

- **`main`**: rama principal y estable del proyecto.
- **`develop`**: rama de integración donde se incorporan y validan las funcionalidades desarrolladas por el equipo.
- **`feature/*`**: ramas de trabajo para implementar funcionalidades específicas.

### Flujo de trabajo

1. Crear una rama `feature/*` a partir de `develop`.
2. Desarrollar y probar los cambios en la rama correspondiente.
3. Crear un Pull Request (PR) desde `feature/*` hacia `develop`.
4. Revisar y aprobar el PR antes de integrar los cambios en `develop`.
5. Validar la integración de las funcionalidades en `develop`.
6. Crear un Pull Request desde `develop` hacia `main` cuando la versión esté lista.
7. Revisar y aprobar el PR para incorporar los cambios en `main`.

Este flujo permite integrar y validar el trabajo del equipo antes de incorporarlo a la rama principal estable.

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

Una vez finalizado el desarrollo de una funcionalidad, se crea un Pull Request desde la rama `feature/*` correspondiente hacia `develop`.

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

### Autenticación

Las operaciones protegidas utilizan el encabezado `Authorization: Bearer <token>`. El token se obtiene mediante `POST /autenticacion/login`.

### Parámetros

- Los identificadores de recursos se utilizan como parámetros de ruta.
- Los filtros de búsqueda se envían mediante query parameters.
- Los datos para crear o actualizar recursos se envían mediante `Request Body`.
- La creación de productos y proveedores utiliza `multipart/form-data`. Las demás operaciones con archivos indican el nombre del campo en su documentación.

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

## Alcance del Hito 2

El Hito 2 tiene como objetivo avanzar desde la definición de los contratos de la API hacia una primera implementación funcional del backend, manteniendo la coherencia entre los endpoints, los DTOs, las validaciones y la documentación.

### Implementaciones realizadas

- **Servicios REST:** implementación inicial de endpoints para los servicios asignados, utilizando respuestas simuladas cuando la lógica de negocio o la persistencia aún no están disponibles.
- **DTOs:** definición de objetos para estructurar los datos de entrada y salida de los endpoints.
- **Validaciones:** incorporación de validaciones para los datos recibidos mediante DTOs y mecanismos de validación de NestJS.
- **Documentación Swagger:** documentación de los endpoints, parámetros, DTOs, validaciones y respuestas HTTP.
- **Trazabilidad de solicitudes:** incorporación de un identificador único por solicitud, disponible en el encabezado de respuesta `x-request-id`.
- **Registro de solicitudes:** registro de información relevante para el seguimiento de las solicitudes, incluyendo identificador, fecha y hora, método HTTP, ruta, duración y código de respuesta.
- **Manejo de errores:** incorporación de excepciones y filtros para estandarizar las respuestas de error HTTP.
- **Configuración del entorno:** documentación de las variables de entorno necesarias para ejecutar la aplicación.
- **Contenedorización:** incorporación de Docker para facilitar la ejecución del backend y su entorno local.

### Alcance y limitaciones

La implementación de este hito constituye una primera versión funcional de la API. Algunos endpoints utilizan datos y respuestas simuladas, por lo que no representan necesariamente operaciones persistentes ni procesos de negocio completos.

La persistencia definitiva, el modelo físico de la base de datos y la integración completa de los procesos de negocio se desarrollarán según el alcance de las siguientes etapas del proyecto.

---

## Alcance del Hito 3

Se incorporó la persistencia en MySQL mediante TypeORM, la ejecución de migraciones, la autenticación con JWT y los permisos por rol.

## Versión 1.2.0

Se incorporaron los datos personales del registro, la ubicación de proveedores, las imágenes en los formularios de creación, los favoritos por usuario, las reseñas y la paginación del catálogo. El servicio de stock permite actualizar las cantidades disponibles.

---

## Versión 1.3.0

El cliente prepara el [carrito](Carrito), selecciona una [dirección](Direcciones) y un [método de entrega](Despachos), registra su [método de pago](Tarjetas) y confirma en [Checkout](Checkout). La compra queda disponible en [Pedidos](Pedidos). El cliente puede [reseñar](Reseñas) los productos una vez entregados.

## Servicios definidos

A continuación se indican los endpoints de cada servicio. Para probar la integración de compras consulta Swagger en el entorno de desarrollo.

- `GET /` - Obtener el mensaje de inicio `Hello World!`.

### Productos

- `GET /productos` - Obtener lista de productos con filtros, paginación y ordenamiento opcionales
- `GET /productos/top-ventas` - Obtener productos más vendidos
- `GET /productos/{id}` - Obtener producto por ID
- `POST /productos` - Crear producto
- `PATCH /productos/{id}` - Actualizar producto
- `DELETE /productos/{id}` - Eliminar producto
- `POST /productos/{id}/imagenes` - Agregar imagen
- `PATCH /productos/{id}/imagenes/{imagenId}/principal` - Establecer imagen principal
- `DELETE /productos/{id}/imagenes/{imagenId}` - Eliminar imagen

### Categorías

- `GET /categorias` - Obtener lista de categorías con filtro opcional por nombre
- `GET /categorias/top` - Obtener categorías más utilizadas
- `GET /categorias/{id}` - Obtener categoría por ID
- `POST /categorias` - Crear categoría
- `PATCH /categorias/{id}` - Actualizar categoría
- `DELETE /categorias/{id}` - Eliminar categoría

### Stock

- `GET /stock/{productoId}` - Obtener stock de un producto
- `POST /stock` - Establecer stock
- `PATCH /stock/{productoId}` - Actualizar stock de un producto
- `DELETE /stock/{productoId}` - Restablecer stock

### Usuarios

- `GET /usuarios` - Obtener lista de usuarios
- `GET /usuarios/{id}` - Obtener usuario por ID
- `POST /usuarios` - Crear usuario
- `PATCH /usuarios/{id}` - Actualizar usuario
- `DELETE /usuarios/{id}` - Eliminar usuario
- `GET /usuarios/me` - Consultar perfil
- `PATCH /usuarios/me` - Actualizar perfil
- `PATCH /usuarios/{id}/rol` - Asignar rol
- `GET /roles` - Consultar roles
- `GET /roles/{id}` - Consultar rol por ID

### Proveedores

- `GET /proveedores` - Obtener lista de proveedores
- `GET /proveedores/{id}` - Obtener proveedor por ID
- `POST /proveedores` - Crear proveedor
- `PATCH /proveedores/{id}` - Actualizar proveedor
- `DELETE /proveedores/{id}` - Eliminar proveedor
- `POST /proveedores/{id}/imagenes` - Agregar imagen
- `PATCH /proveedores/{id}/imagenes/{imagenId}/principal` - Establecer imagen principal
- `DELETE /proveedores/{id}/imagenes/{imagenId}` - Eliminar imagen

### Direcciones

- `GET /direcciones` - Obtener mis direcciones
- `POST /direcciones` - Crear dirección
- `GET /direcciones/{id}` - Obtener dirección por ID
- `PATCH /direcciones/{id}` - Actualizar dirección
- `DELETE /direcciones/{id}` - Eliminar dirección
- `GET /datos-despacho` - Obtener mis direcciones de despacho
- `POST /datos-despacho` - Crear nueva dirección de despacho
- `GET /datos-despacho/predeterminada` - Dirección de despacho predeterminada
- `PATCH /datos-despacho/predeterminada` - Actualizar dirección de despacho predeterminada
- `GET /datos-despacho/{id}` - Dirección de despacho por ID
- `PATCH /datos-despacho/{id}` - Actualizar dirección de despacho por ID
- `DELETE /datos-despacho/{id}` - Eliminar dirección de despacho por ID

### Carrito

- `GET /carrito` - Obtener carrito
- `DELETE /carrito` - Vaciar carrito
- `GET /carrito/items` - Obtener ítems del carrito
- `POST /carrito/items` - Agregar producto al carrito
- `GET /carrito/items/{itemId}` - Obtener ítem del carrito por producto
- `PATCH /carrito/items/{itemId}` - Actualizar cantidad de un producto del carrito
- `DELETE /carrito/items/{itemId}` - Quitar producto del carrito

### Pedidos

- `GET /pedidos/{pedidoId}/estado` - Obtener el estado actual de un pedido
- `PATCH /pedidos/{pedidoId}/estado` - Cambiar el estado de un pedido
- `GET /pedidos/{pedidoId}/estado/historial` - Obtener el historial de estados de un pedido
- `POST /pedidos/{pedidoId}/estado/cancelar` - Cancelar un pedido
- `GET /pedidos` - Obtener pedidos
- `POST /pedidos` - Crear pedido (manual)
- `GET /pedidos/{id}` - Obtener pedido por ID
- `GET /pedidos/{pedidoId}/items` - Ítems de un pedido
- `POST /pedidos/{pedidoId}/items` - Crear un ítem en un pedido
- `PATCH /pedidos/{pedidoId}/items/{itemId}` - Actualizar un ítem de un pedido
- `DELETE /pedidos/{pedidoId}/items/{itemId}` - Eliminar un ítem de un pedido
- `GET /historial-pedidos` - Obtener mi historial de pedidos
- `GET /historial-pedidos/{id}` - Obtener un pedido específico del historial
- `GET /historial-pedidos/{pedidoId}/detalle` - Obtener el detalle de un pedido del historial

### Reseñas

- `GET /resenas` - Obtener lista de reseñas con filtros opcionales.
- `GET /resenas/{id}` - Obtener reseña por ID.
- `POST /resenas` - Crear reseña.
- `PATCH /resenas/{id}` - Actualizar parcialmente una reseña.
- `DELETE /resenas/{id}` - Eliminar reseña.

### Suscripciones

- `GET /suscripciones` - Obtener suscripciones
- `POST /suscripciones` - Crear suscripción
- `PATCH /suscripciones/{id}` - Modificar suscripción
- `GET /suscripciones/{id}` - Obtener suscripción por ID
- `DELETE /suscripciones/{id}` - Deshabilitar suscripción

### Checkout

- `POST /checkout/resumen` - Resumen previo de la compra
- `POST /checkout` - Confirmar la compra

### Autenticación

- `POST /registro` - Registrar usuario
- `POST /autenticacion/login` - Iniciar sesión
- `POST /recuperacion-password` - Solicitar recuperación de contraseña
- `POST /recuperacion-password/confirmar` - Cambiar contraseña
- `GET /verificacion-correo/estado` - Consultar estado de verificación

### Despacho

- `POST /despachos` - Crear despacho
- `GET /despachos` - Obtener despachos
- `GET /despachos/{id}` - Obtener despacho por ID
- `PATCH /despachos/{id}` - Actualizar despacho
- `DELETE /despachos/{id}` - Eliminar despacho
- `POST /seguimientos-despacho` - Registrar avance de un despacho
- `GET /seguimientos-despacho` - Obtener seguimientos
- `GET /seguimientos-despacho/{id}` - Obtener seguimiento por ID
- `PATCH /seguimientos-despacho/{id}` - Actualizar seguimiento
- `DELETE /seguimientos-despacho/{id}` - Eliminar seguimiento
- `POST /zonas-despacho` - Crear zona de despacho
- `GET /zonas-despacho` - Obtener zonas de despacho
- `GET /zonas-despacho/{id}` - Obtener zona de despacho por ID
- `PATCH /zonas-despacho/{id}` - Actualizar zona de despacho
- `DELETE /zonas-despacho/{id}` - Deshabilitar zona de despacho
- `POST /tiempos-entrega` - Crear tiempo de entrega
- `GET /tiempos-entrega` - Obtener tiempos de entrega
- `GET /tiempos-entrega/{id}` - Obtener tiempo de entrega por ID
- `PATCH /tiempos-entrega/{id}` - Actualizar tiempo de entrega
- `DELETE /tiempos-entrega/{id}` - Eliminar tiempo de entrega
- `GET /metodos-entrega` - Obtener todos los métodos de entrega
- `POST /metodos-entrega` - Crear un nuevo método de entrega
- `POST /metodos-entrega/cotizar` - Cotizar métodos de entrega para los productos y la comuna indicados
- `GET /metodos-entrega/{id}` - Obtener un método de entrega por su ID
- `PATCH /metodos-entrega/{id}` - Actualizar un método de entrega por su ID
- `DELETE /metodos-entrega/{id}` - Eliminar un método de entrega por su ID

### Datos de facturación

- `POST /datos-facturacion` - Ingresar datos de facturación de un pedido
- `GET /datos-facturacion/pedido/{pedidoId}` - Obtener los datos de facturación de un pedido
- `PATCH /datos-facturacion/pedido/{pedidoId}` - Actualizar los datos de facturación de un pedido

### Confirmación de compra

- `GET /confirmacion-compra/{pedidoId}` - Obtener la confirmación de una compra

### Tarjetas

- `POST /tarjetas` - Procesar una tarjeta en la pasarela simulada
- `GET /metodos-pago` - Obtener todos los métodos de pago
- `POST /metodos-pago` - Crear un nuevo método de pago
- `GET /metodos-pago/predeterminado` - Obtener un método de pago predeterminado
- `PATCH /metodos-pago/predeterminado` - Actualizar un método de pago predeterminado
- `GET /metodos-pago/{id}` - Obtener un método de pago por su ID
- `PATCH /metodos-pago/{id}` - Actualizar un método de pago por su ID
- `DELETE /metodos-pago/{id}` - Eliminar un método de pago por su ID

### Favoritos

- `GET /usuarios/me/favoritos` - Obtener lista de productos favoritos
- `POST /usuarios/me/favoritos` - Agregar un producto a favoritos
- `DELETE /usuarios/me/favoritos/{productoId}` - Eliminar un producto de favoritos
