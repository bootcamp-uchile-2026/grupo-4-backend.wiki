# Tarjetas

Servicio encargado de procesar tarjetas de prueba y guardar métodos de pago del usuario.

Usa únicamente datos ficticios. Copia el `tokenPasarela` devuelto por `POST /tarjetas` en `POST /metodos-pago` y usa el ID obtenido en [Checkout](Checkout). La tarjeta de prueba `4000000000000002` provoca un rechazo al confirmar la compra.

Todas las operaciones requieren un token JWT.

# Endpoints

- `POST /tarjetas` - Procesar una tarjeta en la pasarela simulada
- `GET /metodos-pago` - Obtener todos los métodos de pago
- `POST /metodos-pago` - Crear un nuevo método de pago
- `GET /metodos-pago/predeterminado` - Obtener un método de pago predeterminado
- `PATCH /metodos-pago/predeterminado` - Actualizar un método de pago predeterminado
- `GET /metodos-pago/{id}` - Obtener un método de pago por su ID
- `PATCH /metodos-pago/{id}` - Actualizar un método de pago por su ID
- `DELETE /metodos-pago/{id}` - Eliminar un método de pago por su ID

# Modelo

## TarjetaResponseDto

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `nombre` | `string` | Sí | Nombre del titular de la tarjeta |
| `ultimosDigitos` | `string` | Sí | Últimos cuatro dígitos de la tarjeta |
| `marca` | `string` | Sí | Marca detectada de la tarjeta (VISA, MASTERCARD, MERCADO PAGO, OTRA) |
| `mesExpiracion` | `number` | Sí | Mes de vencimiento |
| `anioExpiracion` | `number` | Sí | Año de vencimiento |
| `tokenPasarela` | `string` | Sí | Token temporal de la pasarela. Envíalo en POST /metodos-pago (campo tokenPasarela) para guardar la tarjeta. |
| `tokenExpiraEn` | `string` | Sí | Fecha y hora en que expira el token |
| `mensaje` | `string` | Sí | Resultado del procesamiento |

## MetodoPagoResponseDto

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `id` | `number` | Sí | Identificador único del método de pago |
| `alias` | `object` | Sí | Nombre de la tarjeta |
| `marca` | `string` | Sí | Marca de la tarjeta (VISA, MASTERCARD, MERCADO PAGO, OTRA) |
| `ultimosCuatro` | `string` | Sí | Últimos 4 dígitos de la tarjeta |
| `mesExpiracion` | `number` | Sí | Mes de vencimiento |
| `anioExpiracion` | `number` | Sí | Año de vencimiento |
| `titular` | `object` | Sí | Titular de la tarjeta |
| `esPredeterminado` | `boolean` | Sí | Indica si es la tarjeta predeterminada |
| `vencida` | `boolean` | Sí | Indica si la tarjeta ya está vencida |

# DTOs

## CreateTarjetaDto

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `numero` | `string` | Sí | Número de tarjeta de pago. Se valida y se descarta: nunca se almacena. En la pasarela simulada, las tarjetas terminadas en 0002 son rechazadas al pagar. |
| `vencimiento` | `string` | Sí | Fecha de vencimiento en formato MM/AA |
| `cvv` | `string` | Sí | Código de seguridad de la tarjeta. Se valida y se descarta: nunca se almacena. |
| `nombre` | `string` | Sí | Nombre del titular de la tarjeta |

## CreateMetodoPagoDto

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `tokenPasarela` | `string` | Sí | Token temporal obtenido en POST /tarjetas. Nunca envíes el número de la tarjeta ni el CVV. |
| `alias` | `string` | No | Nombre para identificar la tarjeta |
| `esPredeterminado` | `boolean` | No | Marca esta tarjeta como la predeterminada |

## UpdateMetodoPagoDto

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `alias` | `string` | No | Nombre para identificar la tarjeta |
| `esPredeterminado` | `boolean` | No | Marca esta tarjeta como la predeterminada |

# Endpoints detallados

## POST /tarjetas

Valida la tarjeta (Luhn, vencimiento, CVV), descarta el número completo y el CVV, y devuelve un token temporal (15 min). Para guardar la tarjeta, envía ese token a POST /metodos-pago. Las tarjetas terminadas en 0002 se rechazan al pagar.

### Request Body

```json
{
  "numero": "4242424242424242",
  "vencimiento": "12/35",
  "cvv": "123",
  "nombre": "Ana Prueba"
}
```

### Response — 201 Created

```json
{
  "nombre": "ANA PRUEBA",
  "ultimosDigitos": "0002",
  "marca": "VISA",
  "mesExpiracion": 12,
  "anioExpiracion": 2035,
  "tokenPasarela": "<tokenPasarela>",
  "tokenExpiraEn": "2026-12-16T03:27:23.444Z",
  "mensaje": "Tarjeta procesada correctamente (simulación)"
}
```

| Código | Motivo |
|---|---|
| 400 | Tarjeta inválida, vencida o datos incorrectos. |

## GET /metodos-pago

Obtener todos los métodos de pago.

### Response — 200 OK

```json
[
  {
    "id": 1,
    "alias": "Tarjeta personal",
    "marca": "VISA",
    "ultimosCuatro": "4242",
    "mesExpiracion": 12,
    "anioExpiracion": 2029,
    "titular": "MARIA GONZALEZ",
    "esPredeterminado": true,
    "vencida": false
  }
]
```

| Código | Motivo |
|---|---|
| 404 | Método de pago no encontrado. |

## POST /metodos-pago

Crear un nuevo método de pago.

### Request Body

```json
{
  "tokenPasarela": "<tokenPasarela>",
  "alias": "Tarjeta personal",
  "esPredeterminado": false
}
```

### Response — 201 Created

```json
{
  "id": 1,
  "alias": null,
  "marca": "VISA",
  "ultimosCuatro": "0002",
  "mesExpiracion": 12,
  "anioExpiracion": 2035,
  "titular": "ANA PRUEBA",
  "esPredeterminado": true,
  "vencida": false
}
```

| Código | Motivo |
|---|---|
| 400 | El token de la tarjeta no es válido o expiró. |
| 404 | Método de pago no encontrado. |
| 409 | El token ya fue utilizado. |

## GET /metodos-pago/predeterminado

Obtener un método de pago predeterminado.

### Response — 200 OK

```json
{
  "id": 1,
  "alias": "Tarjeta personal",
  "marca": "VISA",
  "ultimosCuatro": "4242",
  "mesExpiracion": 12,
  "anioExpiracion": 2029,
  "titular": "MARIA GONZALEZ",
  "esPredeterminado": true,
  "vencida": false
}
```

| Código | Motivo |
|---|---|
| 404 | Método de pago no encontrado. |

## PATCH /metodos-pago/predeterminado

Actualizar un método de pago predeterminado.

### Request Body

```json
{
  "alias": "Tarjeta del trabajo",
  "esPredeterminado": true
}
```

### Response — 200 OK

```json
{
  "id": 1,
  "alias": "Tarjeta personal",
  "marca": "VISA",
  "ultimosCuatro": "4242",
  "mesExpiracion": 12,
  "anioExpiracion": 2029,
  "titular": "MARIA GONZALEZ",
  "esPredeterminado": true,
  "vencida": false
}
```

| Código | Motivo |
|---|---|
| 404 | Método de pago no encontrado. |

## GET /metodos-pago/{id}

Obtener un método de pago por su ID.

### Path Parameters

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `id` | `number` | Sí | — |

### Response — 200 OK

```json
{
  "id": 1,
  "alias": "Tarjeta personal",
  "marca": "VISA",
  "ultimosCuatro": "4242",
  "mesExpiracion": 12,
  "anioExpiracion": 2029,
  "titular": "MARIA GONZALEZ",
  "esPredeterminado": true,
  "vencida": false
}
```

| Código | Motivo |
|---|---|
| 404 | Método de pago no encontrado. |

## PATCH /metodos-pago/{id}

Actualizar un método de pago por su ID.

### Path Parameters

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `id` | `number` | Sí | — |

### Request Body

```json
{
  "alias": "Tarjeta del trabajo",
  "esPredeterminado": true
}
```

### Response — 200 OK

```json
{
  "id": 1,
  "alias": "Tarjeta personal",
  "marca": "VISA",
  "ultimosCuatro": "4242",
  "mesExpiracion": 12,
  "anioExpiracion": 2029,
  "titular": "MARIA GONZALEZ",
  "esPredeterminado": true,
  "vencida": false
}
```

| Código | Motivo |
|---|---|
| 404 | Método de pago no encontrado. |

## DELETE /metodos-pago/{id}

Eliminar un método de pago por su ID.

### Path Parameters

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `id` | `number` | Sí | — |

### Response — 200 OK

```json
{
  "id": 1,
  "alias": "Tarjeta personal",
  "marca": "VISA",
  "ultimosCuatro": "4242",
  "mesExpiracion": 12,
  "anioExpiracion": 2029,
  "titular": "MARIA GONZALEZ",
  "esPredeterminado": true,
  "vencida": false
}
```

| Código | Motivo |
|---|---|
| 404 | Método de pago no encontrado. |
