# Reglas de seguridad de Firestore — MercadoVecino

El archivo `firestore.rules` define la autorización y validación de datos en el servidor de Firebase. Los guards y la interfaz de la app ayudan a controlar la navegación, pero no reemplazan estas reglas.

## Funciones auxiliares

- `signedIn()`: comprueba que la solicitud provenga de una sesión autenticada.
- `isOwner(uid)`: comprueba que el UID autenticado coincida con el UID indicado.
- `isMerchant()`: verifica que exista el perfil `users/{uid}` y que su rol sea `comerciante`.
- `validNewProfile()`: valida los campos y valores permitidos al crear un perfil.
- `validNewOrder()`: valida los campos, tipos y límites de un pedido nuevo.
- `changesOnlyStatus()`: limita las actualizaciones del pedido a `status` y `updatedAt`.
- `merchantTransitionIsValid()`: permite únicamente las transiciones previstas para el comerciante.

## Colección `users`

Los documentos usan el UID de Firebase Authentication como ID.

| Operación | Regla implementada |
|---|---|
| Leer un perfil (`get`) | Permitido solo al usuario autenticado cuyo UID coincide con el ID del documento. |
| Crear perfil | Permitido solo al dueño del UID y si el documento contiene únicamente los campos permitidos, nombre válido, correo coincidente con el token autenticado, rol `cliente` y `createdAt` de tipo timestamp. |
| Actualizar perfil | El dueño puede cambiar únicamente `fullName`, que debe tener entre 2 y 80 caracteres. |
| Eliminar perfil | Denegado. |

La creación del perfil no permite que el usuario se registre directamente como comerciante. El cambio de rol no está permitido mediante la actualización del perfil.

## Colección `orders`

| Operación | Regla implementada |
|---|---|
| Leer un pedido (`get` o `list`) | Permitido al propietario (`ownerUid`) o a un usuario cuyo perfil tenga el rol `comerciante`. |
| Crear pedido | Permitido si `ownerUid` coincide con el UID autenticado y todos los campos cumplen el esquema y los límites definidos. El estado inicial debe ser `pending`. |
| Actualizar por comerciante | Solo puede cambiar `status` y `updatedAt`, y el estado debe avanzar por una transición permitida. |
| Cancelar por cliente | El propietario puede cambiar un pedido de `pending` a `cancelled`, modificando solo `status` y `updatedAt`. |
| Eliminar físicamente | Denegado. La cancelación conserva el documento como historial. |

### Validaciones del pedido nuevo

- `productName`: texto de 2 a 80 caracteres.
- `quantity`: entero entre 1 y 99.
- `deliveryAddress`: texto de 8 a 180 caracteres.
- `notes`: texto de hasta 300 caracteres.
- `ownerName`: texto.
- `ownerEmail`: debe coincidir con el correo del token autenticado.
- `ownerUid`: debe coincidir con el UID autenticado.
- `status`: debe ser `pending`.
- `createdAt` y `updatedAt`: deben ser timestamps.

## Transiciones de estado

El comerciante puede avanzar el estado así:

`pending` → `preparing` → `on_the_way` → `delivered`

El cliente propietario puede cancelar únicamente mientras el pedido esté en `pending`:

`pending` → `cancelled`

No se permite eliminar el documento del pedido.

## Consultas y acceso

La consulta de pedidos del cliente debe filtrar por `ownerUid` del usuario autenticado; el índice compuesto correspondiente está definido en `firestore.indexes.json`. Las reglas no sustituyen el filtro requerido por la consulta.

Los comerciantes pueden leer los pedidos de la colección. En las reglas actuales no se comprueba que un comerciante esté asociado a una tienda específica.

Las colecciones sin una regla `match` explícita no quedan abiertas: Firestore deniega las operaciones que no estén permitidas.

## Casos que deben probarse

Registrar aquí el resultado real de cada prueba en Firebase Rules Playground o en pruebas automatizadas:

| Caso | Resultado esperado | Resultado verificado |
|---|---|---|
| Usuario no autenticado intenta acceder a un perfil o pedido | Denegado | Pendiente |
| Usuario lee su propio perfil | Permitido | Pendiente |
| Usuario intenta leer el perfil de otra persona | Denegado | Pendiente |
| Cliente crea un pedido con su propio `ownerUid` y datos válidos | Permitido | Pendiente |
| Cliente crea un pedido con el UID de otra persona | Denegado | Pendiente |
| Cliente crea un pedido con estado inicial distinto de `pending` | Denegado | Pendiente |
| Cliente consulta sus pedidos filtrando por `ownerUid` | Permitido | Pendiente |
| Cliente intenta leer pedidos ajenos | Denegado | Pendiente |
| Cliente cancela su pedido pendiente | Permitido | Pendiente |
| Cliente intenta cancelar un pedido que ya no está pendiente | Denegado | Pendiente |
| Comerciante avanza el estado siguiendo la secuencia permitida | Permitido | Pendiente |
| Comerciante intenta saltarse una transición o cambiar otros campos | Denegado | Pendiente |
| Cualquier usuario intenta eliminar físicamente un pedido | Denegado | Pendiente |

## Archivos relacionados

- [Reglas de Firestore](https://github.com/barc1023/MercadoVecino/blob/main/firestore.rules)
- [Índices de Firestore](https://github.com/barc1023/MercadoVecino/blob/main/firestore.indexes.json)
- [Modelo de pedido](https://github.com/barc1023/MercadoVecino/blob/main/src/app/models/order.model.ts)
- [Servicio de pedidos](https://github.com/barc1023/MercadoVecino/blob/main/src/app/services/order.service.ts)