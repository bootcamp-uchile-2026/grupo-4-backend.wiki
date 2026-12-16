# Despliegue

El backend de LaSobremesa se ejecuta en una instancia EC2 mediante Docker Compose. La API utiliza HTTPS y se conecta a MySQL a través de la red interna de los contenedores.

# Configuración

## Servicios

| Servicio | Puerto | Descripción |
|----------|--------|-------------|
| api | 443 | Publica la API mediante HTTPS y dirige las solicitudes al puerto 3000 del contenedor |
| db | 3306 | Base de datos MySQL 8 de uso interno |
| acme | 80 | Atiende las solicitudes de validación del dominio |
| certbot | — | Gestiona los certificados mediante el perfil certificates |

## Archivos de configuración

| Archivo | Descripción |
|---------|-------------|
| Dockerfile | Compila el proyecto y genera la imagen de producción |
| compose.prod.yaml | Define la API, la base de datos y los volúmenes persistentes |
| compose.https.yaml | Agrega los certificados y los servicios de validación del dominio |

## Variables de entorno

| Variable | Descripción |
|----------|-------------|
| DOCKER_IMAGE | Imagen y versión que utilizará la API |
| API_HOST_PORT | Puerto publicado en el servidor |
| DOMAIN | Dominio asociado al certificado |
| TLS_DOMAIN | Dominio que utiliza NestJS para localizar los certificados |

# Actualización de la API

1. Compilar y publicar la nueva imagen desde la versión integrada en `develop`.
2. Actualizar la referencia de la imagen en el servidor y recrear el servicio de la API con ambos archivos de Compose.
3. Verificar el resultado de las migraciones que se ejecutan antes del inicio de NestJS.
4. Verificar que figuren `IntegrarCompras1797379200000` y `SeedMetodosEntrega1797379201000` en la tabla `migrations` y revisar los [métodos de entrega](Despachos) activos.
5. Comprobar el acceso a [Swagger](https://13-184-190-150.sslip.io/api) y la respuesta de `GET /categorias`. Verificar que `/api-json` indique la versión esperada y exponga `POST /checkout`.
6. Retirar las imágenes anteriores de la API que ya no utilice ningún contenedor.

La base de datos, las imágenes de los productos y proveedores y los certificados se conservan en volúmenes persistentes.
