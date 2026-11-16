# Manual técnico — MercadoVecino, Fase 2

## 1. Propósito

Este manual resume la arquitectura implementada en la rama `main`: autenticación, sesión, navegación por rol y gestión de pedidos mediante Firebase. La aplicación no tiene backend propio.

## 2. Tecnologías y arquitectura

El proyecto utiliza Ionic, Angular con componentes standalone, TypeScript y Capacitor. Firebase Authentication gestiona la identidad y Cloud Firestore almacena perfiles y pedidos.

La aplicación inicializa Firebase en `src/app/core/firebase.ts`. Los archivos reales de entorno no se versionan; el repositorio contiene plantillas y los workflows preparan la configuración requerida para compilar.

```mermaid
flowchart LR
    UI["Páginas Ionic/Angular"]
    ROUTER["Angular Router"]
    AUTH["AuthService"]
    SESSION["SessionService"]
    ORDER["OrderService"]
    FA["Firebase Authentication"]
    PREF["Capacitor Preferences"]
    FS["Cloud Firestore"]
    RULES["firestore.rules"]

    UI --> ROUTER
    UI --> AUTH
    UI --> ORDER
    AUTH --> FA
    AUTH --> FS
    AUTH --> SESSION
    SESSION --> PREF
    ORDER --> FS
    FS --> RULES
```

## 3. Organización principal del código

- `src/app/pages/`: pantallas de registro, inicio, inicio de sesión, catálogo y pedidos.
- `src/app/services/auth.service.ts`: registro, inicio/cierre de sesión, carga de perfil y recuperación de sesión.
- `src/app/services/session.service.ts`: estado de sesión y persistencia local con Capacitor Preferences.
- `src/app/services/order.service.ts`: operaciones y consultas de pedidos en Firestore.
- `src/app/models/`: tipos de perfil, sesión, pedido y estados.
- `src/app/guards/`: protección de rutas para usuarios autenticados, visitantes y roles.
- `src/app/core/`: inicialización de Firebase y utilidades compartidas.
- `firestore.rules`: autorización y validación de datos en Firestore.
- `firestore.indexes.json`: índice compuesto para consultar pedidos del cliente por propietario y fecha.

## 4. Autenticación y sesión

`AuthService.register` crea la cuenta con Firebase Authentication y el perfil `users/{uid}` en Firestore. El perfil contiene `fullName`, `email`, `role` y `createdAt`; el registro asigna el rol inicial `cliente`.

`AuthService.login` autentica con correo y contraseña, carga el perfil y guarda una sesión mínima. `SessionService` expone el estado de sesión y lo conserva con Capacitor Preferences. Al iniciar la aplicación, `initializeSession` espera a que Firebase resuelva el estado de autenticación y reconcilia el usuario con la sesión local. `logout` cierra la sesión de Firebase y limpia la sesión local.

Los mensajes de error para la interfaz se centralizan en `src/app/core/error-message.ts`.

## 5. Rutas y autorización en la aplicación

Las rutas se declaran en `src/app/app.routes.ts` y cargan las páginas de forma diferida.

- `guestGuard`: evita que una sesión activa vuelva a las pantallas de acceso o registro.
- `authGuard`: requiere una sesión para entrar a rutas protegidas.
- `roleGuard`: requiere sesión y uno de los roles permitidos para la ruta.
- Rutas de pedidos del cliente: `/orders`, `/orders/new` y `/orders/:id`.
- Gestión de pedidos del comerciante: `/manage-orders`.

Los guards controlan la navegación de la interfaz; la autorización real de los datos se aplica en las reglas de Firestore.

## 6. Modelo de datos implementado

### `users/{uid}`

El ID del documento es el UID de Firebase Authentication.

| Campo | Tipo | Descripción |
|---|---|---|
| `fullName` | string | Nombre del usuario. |
| `email` | string | Correo asociado a la cuenta. |
| `role` | string | Rol: `cliente` o `comerciante`. |
| `createdAt` | Firestore Timestamp | Fecha de creación del perfil. |

### `orders/{id}`

Firestore genera el ID del documento.

| Campo | Tipo | Descripción |
|---|---|---|
| `productName` | string | Producto solicitado. |
| `quantity` | integer | Cantidad solicitada. |
| `deliveryAddress` | string | Dirección de entrega. |
| `notes` | string | Notas adicionales; puede estar vacío. |
| `ownerUid` | string | UID del cliente propietario. |
| `ownerName` | string | Nombre del cliente asociado al pedido. |
| `ownerEmail` | string | Correo del cliente asociado al pedido. |
| `status` | string | Estado del pedido. |
| `createdAt` | Firestore Timestamp | Fecha de creación. |
| `updatedAt` | Firestore Timestamp | Fecha de última actualización. |

Los estados definidos son `pending`, `preparing`, `on_the_way`, `delivered` y `cancelled`.

## 7. Operaciones de pedidos

`OrderService` implementa las operaciones siguientes:

| Método | Función |
|---|---|
| `create` | Crea un pedido con propietario tomado de la sesión, estado inicial `pending` y marcas de tiempo del servidor. |
| `customerOrders` | Escucha en tiempo real los pedidos del cliente, filtrando por `ownerUid` y ordenando por `createdAt` descendente. |
| `merchantOrders` | Escucha en tiempo real los pedidos para la vista del comerciante. |
| `orderById` | Observa en tiempo real un pedido por su ID. |
| `updateStatus` | Avanza el estado siguiendo las transiciones permitidas. |
| `cancel` | Cambia a `cancelled` un pedido que aún está `pending`. |

El flujo permitido para el comerciante es `pending → preparing → on_the_way → delivered`. La cancelación es lógica: no elimina el documento. Las reglas deniegan el borrado físico de pedidos.

## 8. Seguridad de Firestore

`firestore.rules` aplica las restricciones en Firebase:

- El perfil solo puede ser leído y creado por el usuario autenticado dueño de ese UID.
- Al crear el perfil se valida que el correo corresponda al token autenticado y que el rol inicial sea `cliente`.
- El usuario solo puede actualizar el nombre permitido en su perfil; no puede cambiar su rol mediante esa actualización.
- Un cliente solo puede consultar pedidos propios y crear pedidos asociados a su UID.
- Un comerciante con perfil de rol `comerciante` puede consultar pedidos y avanzar sus estados mediante las transiciones definidas.
- El cliente puede cancelar un pedido propio solo mientras esté `pending`.
- Las actualizaciones de pedidos están limitadas a `status` y `updatedAt`; el borrado físico está denegado.

Las reglas, no los guards ni la visibilidad de botones, son la autoridad final de acceso. Los casos permitidos y denegados deben verificarse con el simulador de reglas o pruebas automatizadas.

## 9. Compilación, integración y despliegue

El proyecto usa pnpm. El workflow de integración continua ejecuta verificaciones en solicitudes de extracción y cambios a `main`. El workflow de Hosting se activa con cambios en `main`, prepara los archivos de entorno en el runner, compila la aplicación y despliega el contenido generado en `www` a Firebase Hosting.

Los archivos reales de entorno y las credenciales de despliegue no deben incluirse en commits. El resultado de cada ejecución debe comprobarse en GitHub Actions antes de considerar validado el despliegue.

## 10. Fuentes del repositorio

- [Arquitectura y datos](https://github.com/barc1023/MercadoVecino/blob/main/docs/wiki/Arquitectura-y-datos.md)
- [Reglas de Firestore](https://github.com/barc1023/MercadoVecino/blob/main/firestore.rules)
- [Índices de Firestore](https://github.com/barc1023/MercadoVecino/blob/main/firestore.indexes.json)
- [Servicio de autenticación](https://github.com/barc1023/MercadoVecino/blob/main/src/app/services/auth.service.ts)
- [Servicio de sesión](https://github.com/barc1023/MercadoVecino/blob/main/src/app/services/session.service.ts)
- [Servicio de pedidos](https://github.com/barc1023/MercadoVecino/blob/main/src/app/services/order.service.ts)
- [Rutas y guards](https://github.com/barc1023/MercadoVecino/blob/main/src/app/app.routes.ts)
- [Workflow de integración continua](https://github.com/barc1023/MercadoVecino/blob/main/.github/workflows/ci.yml)
- [Workflow de Firebase Hosting](https://github.com/barc1023/MercadoVecino/blob/main/.github/workflows/deploy.yml)