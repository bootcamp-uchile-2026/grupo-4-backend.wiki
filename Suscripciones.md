# Suscripciones

[Inicio](Home) · [Swagger](https://13-184-190-150.sslip.io/api) · **1.2.0**

El servicio guarda planes y los vincula a productos mediante `productosId`. Usa `GET /suscripciones?activa=true` para mostrar planes activos. DELETE desactiva el plan y devuelve su estado actualizado. Estas operaciones gestionan el catálogo de planes. La contratación y el cobro recurrente quedan fuera de este contrato.

Envía al menos un ID entero en `productosId`. Aunque Swagger muestra textos en ese arreglo, el validador comprueba enteros.

## Crear un plan · ejemplo

```json
{
  "nombre": "Caja del mes",
  "descripcion": "Selección de productos locales",
  "precio": 13500,
  "productosId": [
    1,
    2
  ]
}
```

## Operaciones

| Método y ruta | Acceso | Entrada | Respuesta |
|---|---|---|---|
| `POST /suscripciones` | Sin JWT | JSON · `CreateSuscripcionDto` | 201 · `SuscripcionResponseDTO` |
| `GET /suscripciones` | Sin JWT | Consulta · `activa` | 200 · `SuscripcionResponseDTO[]` |
| `GET /suscripciones/{id}` | Sin JWT | — | 200 · `SuscripcionResponseDTO` |
| `PATCH /suscripciones/{id}` | Sin JWT | JSON · `UpdateSuscripcionDto` | 200 · `SuscripcionResponseDTO` |
| `DELETE /suscripciones/{id}` | Sin JWT | — | 200 · `SuscripcionResponseDTO` |

## Campos de entrada y salida

En las entradas, `*` marca los campos obligatorios del DTO. En PATCH envía únicamente los cambios. Los corchetes `[]` indican un arreglo.

### CreateSuscripcionDto

| Campo | Tipo | Restricción o valores |
|---|---|---|
| `descripcion` `*` | `string` | — |
| `nombre` `*` | `string` | — |
| `precio` `*` | `number` | mín. 1 |
| `productosId` `*` | `number[]` | — |

### SuscripcionResponseDTO

| Campo | Tipo | Restricción o valores |
|---|---|---|
| `id` | `string` | — |
| `descripcion` | `string` | — |
| `nombre` | `string` | — |
| `precio` | `number` | mín. 1 |
| `productosId` | `number[]` | — |
| `activa` | `boolean` | — |

### UpdateSuscripcionDto

| Campo | Tipo | Restricción o valores |
|---|---|---|
| `descripcion` | `string` | — |
| `nombre` | `string` | — |
| `precio` | `number` | mín. 1 |
| `productosId` | `number[]` | — |
| `activa` | `boolean` | — |
