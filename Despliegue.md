# Despliegue y verificación · 1.2.0

[Inicio](Home) · [Modelo de datos](Modelo-de-datos)

## Desarrollo

Desde el repositorio del backend, configura las variables de `.env` a partir de `.env.example`. Conserva los secretos fuera de Git. Desde la raíz del proyecto arranca los servicios y consulta las migraciones.

```bash
docker compose -f compose.dev.yaml up -d --build
docker compose -f compose.dev.yaml ps
docker compose -f compose.dev.yaml exec api npm run typeorm -- migration:show
```

Espera a que MySQL esté saludable y Nest haya arrancado. Swagger local queda en [localhost:3000/api](http://localhost:3000/api) con el puerto habitual.

## Producción sobre HTTPS

El entorno combina `compose.prod.yaml` y `compose.https.yaml`. La variable `DOCKER_IMAGE` selecciona la imagen publicada. Para esta versión se usó la etiqueta `1.2.0`. El servidor conserva su propio archivo de entorno.

- `DOMAIN` configura `TLS_DOMAIN`. Nest lee `privkey.pem` y `fullchain.pem` del directorio del dominio en el volumen de certificados. El puerto 443 del host apunta al 3000 del contenedor.
- El servicio ACME atiende los desafíos HTTP en el puerto 80. Certbot usa el perfil `certificates`. El despliegue de la API requiere certificados vigentes.
- El arranque ejecuta `npm run migration:run:prod` antes de `npm run start:prod`. La versión 1.2.0 tiene siete migraciones en total.
- MySQL y los archivos subidos usan volúmenes persistentes. La limpieza se limita a etiquetas anteriores de la API que ya no están en uso.

## Comprobación posterior

```bash
BASE=https://13-184-190-150.sslip.io
curl -fsS "$BASE/api-json" | python3 -c 'import json,sys; print(json.load(sys.stdin)["info"]["version"])'
curl -fsS "$BASE/categorias"
curl -fsS "$BASE/productos?pagina=1&limite=2&orden=valoracion"
```

Comprueba la versión, el listado de categorías y el objeto paginado. Si la API falla, conserva la imagen anterior y revisa el arranque y las migraciones desde el servidor.

```bash
docker compose -f compose.prod.yaml -f compose.https.yaml ps
docker compose -f compose.prod.yaml -f compose.https.yaml logs --tail=80 api
```

En el entorno de mantenimiento, el script local de despliegue verifica HTTPS desde EC2 y desde el equipo de publicación antes de limpiar imágenes. Los alias de mantenimiento son locales al equipo que despliega.
