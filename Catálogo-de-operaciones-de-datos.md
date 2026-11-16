# Catálogo de operaciones de datos — Fase 2

## Alcance

MercadoVecino no expone una API REST propia. La aplicación accede a Cloud Firestore mediante el SDK de Firebase. Las operaciones de pedidos están centralizadas en `OrderService`.

Las operaciones de lectura usan escuchas en tiempo real (`onSnapshot`): la vista recibe cambios mientras permanece suscrita. Firestore autoriza cada acceso mediante `firestore.rules`.

## Operaciones de `OrderService`

| Método | Colección | Entrada | Comportamiento y resultado |
|---|---|---|---|
| `create(order, session)` | `orders` | Datos del pedido y sesión activa | Crea un documento con producto, cantidad, dirección, notas, propietario y estado inicial `pending`. Usa timestamps del servidor y devuelve el ID creado. |
| `customerOrders(ownerUid)` | `orders` | UID del cliente | Escucha en tiempo real los pedidos cuyo `ownerUid` coincide con el UID, ordenados por `createdAt` descendente. |
| `merchantOrders()` | `orders` | Ninguna | Escucha en tiempo real los pedidos ordenados por `createdAt` descendente. Las reglas permiten esta lectura a usuarios con rol `comerciante`. |
| `orderById(id)` | `orders/{id}` | ID del pedido | Escucha en tiempo real el documento. Emite el pedido si existe o `null` si no existe. |
| `updateStatus(id, currentStatus, nextStatus)` | `orders/{id}` | ID y estados actual y siguiente | Comprueba la transición en el servicio y actualiza `status` y `updatedAt`. El comerciante puede avanzar `pending → preparing → on_the_way → delivered`. |
| `cancel(id, currentStatus)` | `orders/{id}` | ID y estado actual | Solo acepta pedidos `pending`; los actualiza a `cancelled` y cambia `updatedAt`. Es una cancelación lógica, no elimina el documento. |
| `nextMerchantStatuses(status)` | — | Estado actual | Devuelve las transiciones siguientes disponibles para la interfaz del comerciante; no escribe en Firestore. |

## Campos usados al crear un pedido

`create` guarda los campos `productName`, `quantity`, `deliveryAddress`, `notes`, `ownerUid`, `ownerName`, `ownerEmail`, `status`, `createdAt` y `updatedAt`.

- `ownerUid`, `ownerName` y `ownerEmail` se obtienen de la sesión entregada al servicio.
- `status` inicia en `pending`.
- `createdAt` y `updatedAt` se asignan con `serverTimestamp()`.

## Autorización

Las reglas de Firestore son la autorización final, aunque el servicio valide transiciones para dar una respuesta clara en la interfaz.

- El cliente consulta sus pedidos filtrando por `ownerUid`.
- El comerciante puede consultar pedidos.
- La actualización de estado se limita a `status` y `updatedAt`, y a transiciones válidas.
- El propietario puede cancelar un pedido propio solo si sigue `pending`.
- El borrado físico está denegado.

## Fuentes del repositorio

- [Servicio de pedidos](https://github.com/barc1023/MercadoVecino/blob/main/src/app/services/order.service.ts)
- [Modelo de pedido](https://github.com/barc1023/MercadoVecino/blob/main/src/app/models/order.model.ts)
- [Reglas de Firestore](https://github.com/barc1023/MercadoVecino/blob/main/firestore.rules)
- [Índice de Firestore](https://github.com/barc1023/MercadoVecino/blob/main/firestore.indexes.json)