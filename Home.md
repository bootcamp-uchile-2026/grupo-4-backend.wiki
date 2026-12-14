# LaSobremesa · API 1.2.0

Guía de integración para web y mobile · 14 de diciembre de 2026

**Producción** · [https://13-184-190-150.sslip.io](https://13-184-190-150.sslip.io) · [Swagger](https://13-184-190-150.sslip.io/api) · [OpenAPI](https://13-184-190-150.sslip.io/api-json)

Usa la URL base **sin** `/api` para las peticiones. El sufijo `/api` abre Swagger. La ruta `GET /` devuelve `Hello World!` y solo comprueba que el proceso responde.

## Cambios para integrar la versión 1.2.0

1. [Registro e inicio de sesión](Autenticación) · añadir RUT y fecha de nacimiento. Aceptar teléfonos fijos y móviles. Para ver la cuenta activa usa [mi perfil](Usuarios).
2. [Nuevo productor](Proveedores) · incluir los datos del responsable en el mismo formulario que el negocio y las imágenes. La cuenta se crea en esa operación.
3. [Productos](Productos) · enviar FormData al crear y usar [Stock](Stock) para cambiar cantidades. Si se solicita paginación, leer el arreglo en `respuesta.productos`.
4. [Favoritos](Favoritos) · usar la lista del usuario para los corazones y `destacado` para la portada.
5. [Reseñas](Reseñas) · mostrar el promedio junto al número de reseñas. Aún no se comprueban compras previas.

## Servicios

| Área | Páginas | Alcance |
|---|---|---|
| Cuenta | [Autenticación](Autenticación) · [Usuarios y roles](Usuarios) | Registro, JWT, perfil y administración. Verificación de correo parcial |
| Tienda | [Productos](Productos) · [Categorías](Categorías) · [Stock](Stock) · [Proveedores](Proveedores) | Catálogo, imágenes, inventario y cuentas de productores |
| Comunidad | [Favoritos](Favoritos) · [Reseñas](Reseñas) · [Suscripciones](Suscripciones) | Preferencias, reseñas y catálogo de planes |
| Logística | [Despachos](Despachos) | Zonas, despacho y seguimiento |
| Compra | [Carrito](Carrito) · [Pedidos](Pedidos) | Respuestas simuladas. No confirman una compra |
| Infraestructura | [Modelo de datos](Modelo-de-datos) · [Despliegue](Despliegue) | MySQL, migraciones y HTTPS |

**Diseño histórico sin rutas activas** · [Direcciones](Direcciones) · [Checkout](Checkout) · [Datos de facturación](Datos-de-facturación) · [Confirmación de compra](Confirmación-de-compra) · [Tarjetas](Tarjetas)

## Pruebas locales

```bash
export BASE=http://localhost:3000
curl "$BASE/categorias"
curl "$BASE/productos?pagina=1&limite=9&orden=valoracion"
```

Los ejemplos de escritura usan una cuenta de prueba con el rol indicado. Define `TOKEN` con el valor de `access_token` de esa sesión y `CLAVE_PRUEBA` para el alta del productor. No publiques esas variables en el repositorio. Sustituye los parámetros entre llaves por ID reales.

## Convenciones de la API

- Enviar JSON salvo en los formularios indicados. Las propiedades ajenas al DTO pueden producir un 400.
- En rutas protegidas incluir `Authorization: Bearer <token>`. Un 401 indica que falta una sesión válida y un 403 indica acceso denegado.
- Un 201 indica creación y un 204 no lleva cuerpo. No intentes leer JSON en un 204.
- Ante un error revisa `message` (texto o lista) y guarda `requestId` para soporte. Se puede enviar `x-request-id`.
- Un 404 indica recurso inexistente y un 409 indica conflicto. En los formularios revisa el tamaño de archivo ante 413 y el tipo de contenido ante 415.

## Flujo de ramas

Desarrollar los cambios en una rama de trabajo y abrir un PR hacia `develop`. La versión 1.2.0 se construyó desde `develop` en `0254ece`. La rama `main` conserva el hito 3 a la fecha de esta versión.

## Antecedentes del diseño

El mapa siguiente conserva el diseño inicial. Para saber qué rutas se pueden consumir hoy, usa la tabla de servicios anterior.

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
