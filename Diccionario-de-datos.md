# Diccionario de datos actualizado — Fase 2

> Borrador basado en las guías de Fase 1 y 2. Se debe validar y ajustar cuando los modelos, servicios y reglas de Firestore estén implementados.

## Colección `users`

El ID del documento corresponde al `uid` de Firebase Authentication.

| Campo | Tipo propuesto | Obligatorio | Descripción |
|---|---|---:|---|
| `uid` | string (ID del documento) | Sí | UID asignado por Firebase Authentication. Se usa como ID del documento `users/{uid}`. |
| `full_name` | string | Sí | Nombre completo del usuario. |
| `email` | string | Sí | Correo asociado a la cuenta. |
| `role` | string / enum | Sí | Rol del usuario: `customer`, `merchant` o `admin`. |
| `created_at` | pendiente de estandarizar | Sí | Fecha de creación del perfil. La guía muestra `Date.now()`; se debe decidir si el proyecto usará número de milisegundos o `Timestamp` de Firestore. |

## Colección `orders`

| Campo | Tipo propuesto | Obligatorio | Descripción |
|---|---|---:|---|
| `id` | string (ID del documento) | Sí | Identificador generado por Firestore; puede exponerse en el modelo de la aplicación. |
| `owner_uid` | string (UID) | Sí | UID del usuario propietario del pedido. La guía de Fase 2 lo utiliza para filtrar pedidos y aplicar reglas. |
| `customer_user_id` | string (UID/ref) | Pendiente de decisión | Campo del modelo de Fase 1 para identificar al cliente. Debe definirse si será el nombre canónico en lugar de `owner_uid` o si ambos tienen propósitos distintos. |
| `store_id` | string (ID/ref) | Según el modelo final | Identificador de la tienda asociada al pedido. |
| `status` | string / enum | Sí | Estado: `pending`, `preparing`, `on_the_way`, `delivered` o `cancelled`. Un pedido nuevo inicia en `pending`. |
| `total` | number | Según el modelo final | Suma de los ítems del pedido; debe ser mayor o igual a cero. |
| `created_at` | Firestore `Timestamp` | Sí | Fecha de creación. El ejemplo de Fase 2 utiliza `serverTimestamp()`. |

## Decisiones pendientes de validar

1. Elegir entre `owner_uid` y `customer_user_id` como campo canónico para identificar al cliente, y mantener coherentes el código, las consultas y las reglas.
2. Estandarizar el tipo de `created_at` en `users` y `orders`.
3. Confirmar qué campos de pedido serán obligatorios y si se almacenarán los ítems dentro del pedido o en una colección separada.
4. Actualizar este documento cuando existan modelos y documentos reales en Firestore.