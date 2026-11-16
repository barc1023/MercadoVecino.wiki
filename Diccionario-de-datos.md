# Diccionario de datos — MercadoVecino, Fase 2

Este diccionario describe los campos usados por la implementación de `main`. Los tipos deben mantenerse alineados con los modelos y las reglas de Firestore del repositorio.

## Colección `users`

El ID del documento es el UID de Firebase Authentication. El perfil se crea al registrar al usuario.

| Campo | Tipo | Obligatorio | Regla o descripción |
|---|---|---:|---|
| `fullName` | string | Sí | Nombre completo, entre 2 y 80 caracteres. El usuario puede actualizar este campo. |
| `email` | string | Sí | Correo asociado a la cuenta; al crear el perfil debe coincidir con el correo autenticado. |
| `role` | string | Sí | Rol inicial `cliente`. El perfil no permite cambiar este campo mediante una actualización del usuario. |
| `createdAt` | Firestore Timestamp | Sí | Fecha de creación, asignada con `serverTimestamp()`. |

## Colección `orders`

Firestore genera el ID del documento. El modelo de la aplicación lo expone como `id`.

| Campo | Tipo | Obligatorio | Regla o descripción |
|---|---|---:|---|
| `id` | string (ID del documento) | Sí | Identificador generado por Firestore; no forma parte del documento guardado. |
| `productName` | string | Sí | Nombre del producto, entre 2 y 80 caracteres. |
| `quantity` | integer | Sí | Cantidad entre 1 y 99. |
| `deliveryAddress` | string | Sí | Dirección de entrega, entre 8 y 180 caracteres. |
| `notes` | string | Sí | Notas adicionales; puede estar vacío y admite hasta 300 caracteres. |
| `ownerUid` | string (UID) | Sí | UID del cliente propietario. Debe corresponder al usuario autenticado que crea el pedido. |
| `ownerName` | string | Sí | Nombre del propietario guardado con el pedido. |
| `ownerEmail` | string | Sí | Correo del propietario; al crear el pedido debe coincidir con el correo autenticado. |
| `status` | string / `OrderStatus` | Sí | Estado del pedido: `pending`, `preparing`, `on_the_way`, `delivered` o `cancelled`. Un pedido nuevo inicia en `pending`. |
| `createdAt` | Firestore Timestamp | Sí | Fecha de creación asignada por el servidor. |
| `updatedAt` | Firestore Timestamp | Sí | Fecha de la última actualización, asignada por el servidor. |

## Estados y cambios permitidos

- Creación: `pending`.
- Comerciante: `pending` → `preparing` → `on_the_way` → `delivered`.
- Cliente: puede cancelar su propio pedido solo si sigue en `pending`; la cancelación cambia el estado a `cancelled`.
- No se permite borrar físicamente pedidos.

## Datos de sesión local

La sesión guardada en el dispositivo mediante Capacitor Preferences contiene `uid`, `fullName`, `email` y `role`. Es una caché local de la aplicación, no una colección de Firestore ni una fuente de autorización. Las reglas de Firebase siguen siendo la autoridad para el acceso a los datos.

## Observaciones

- El esquema implementado usa `ownerUid`, `fullName` y `createdAt` en camelCase; no usa los nombres `owner_uid`, `customer_user_id` o `created_at` del borrador anterior.
- El modelo actual de pedido representa producto, cantidad, dirección y notas; no documenta relaciones con `stores`, `categories` u `order_items`.
- Las reglas permiten que un usuario con rol `comerciante` consulte pedidos; la implementación actual no modela una relación entre comerciantes y tiendas.

## Fuentes del repositorio

- [Modelo de pedido](https://github.com/barc1023/MercadoVecino/blob/main/src/app/models/order.model.ts)
- [Modelo de perfil y sesión](https://github.com/barc1023/MercadoVecino/blob/main/src/app/models/user-profile.model.ts)
- [Servicio de pedidos](https://github.com/barc1023/MercadoVecino/blob/main/src/app/services/order.service.ts)
- [Reglas de Firestore](https://github.com/barc1023/MercadoVecino/blob/main/firestore.rules)