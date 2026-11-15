# Manual técnico — Fase 2

## 1. Propósito y alcance

Este documento describe la arquitectura técnica actual de MercadoVecino y el trabajo previsto para la Fase 2: autenticación, perfil de usuario y operaciones de pedidos con Firebase.

La documentación se actualizará conforme se implementen y prueben las funcionalidades. Una función se considerará terminada únicamente cuando exista en el código y se haya verificado en la aplicación.

## 2. Tecnologías y arquitectura

MercadoVecino es una aplicación móvil construida con Ionic, Angular y TypeScript. Utiliza componentes standalone y Capacitor. Firebase proporciona los servicios gestionados; el proyecto no contempla un servidor propio.

La conexión a Firebase se inicializa desde `src/app/core/firebase.ts`. En el estado revisado, ese módulo inicializa la aplicación Firebase y obtiene instancias de Authentication y Cloud Firestore usando el SDK modular de Firebase.

La configuración del proyecto se importa desde `src/environments/environment.ts`. Los archivos de entorno reales se mantienen fuera del repositorio; se crean localmente a partir de las plantillas documentadas en el README.

## 3. Estructura actual de la aplicación

- `src/app/app.component.ts` y `src/app/app.component.html`: componente raíz y menú lateral de la plantilla Ionic.
- `src/app/app.routes.ts`: rutas de la aplicación. Actualmente redirige a `folder/Inbox` y carga la página de carpeta.
- `src/app/folder/`: página base generada por la plantilla.
- `src/app/core/firebase.ts`: inicialización del SDK de Firebase.
- `src/environments/`: plantillas de configuración y archivos locales ignorados por Git.

La ruta de carpeta se carga de forma diferida mediante `loadComponent`.

## 4. Estado de las funcionalidades de Fase 2

En la rama de documentación revisada, la app todavía conserva la estructura inicial de Ionic. No se encontraron implementaciones de servicios de autenticación o datos, guards por rol, modelos de pedidos, operaciones CRUD ni reglas de Firestore en el repositorio.

Por tanto, las siguientes capacidades son objetivos de Fase 2, no funcionalidades que este documento declare como terminadas:

- Registro, inicio y cierre de sesión con Firebase Authentication.
- Creación del perfil `users/{uid}` con nombre, correo y rol.
- Protección de rutas según sesión y rol.
- Creación, consulta, actualización y cancelación de pedidos en Firestore.
- Reglas de seguridad probadas para proteger los datos por propietario y rol.

## 5. Flujo técnico previsto

Cuando se implemente la autenticación, la interfaz enviará las credenciales a un servicio de autenticación, que invocará Firebase Authentication. Tras registrar un usuario, la aplicación deberá crear su perfil en Firestore y resolver el acceso a las rutas de acuerdo con la sesión.

Para los pedidos, la interfaz deberá solicitar las operaciones a un servicio de datos. Ese servicio se comunicará con Cloud Firestore; las reglas de seguridad de Firebase serán la autoridad final para permitir o rechazar cada operación.

Los diagramas de secuencia de inicio de sesión y creación de pedido se documentarán en la página **Diagramas de secuencia** cuando los flujos estén implementados y verificados.

## 6. Decisiones y criterios técnicos

- No se incorpora un backend propio: la app utiliza servicios Firebase.
- Los archivos reales de entorno no se versionan.
- La configuración local se obtiene desde las plantillas de entorno y los valores del proyecto Firebase.
- Las reglas de seguridad deben validarse en Firebase; la interfaz y los guards del cliente no sustituyen la autorización del servidor.
- La documentación debe reflejar las rutas, servicios, modelos, colecciones y reglas que existan realmente en el repositorio.

## 7. Verificación y mantenimiento

Antes de marcar una funcionalidad como completada:

1. Confirmar que el código correspondiente existe en el repositorio.
2. Probar el flujo en la aplicación.
3. Probar los permisos de Firestore con casos permitidos y denegados.
4. Actualizar este manual y los diagramas para que coincidan con el comportamiento observado.

## Referencias del repositorio

- [README del proyecto](https://github.com/barc1023/MercadoVecino/blob/main/README.md)
- [Inicialización de Firebase](https://github.com/barc1023/MercadoVecino/blob/main/src/app/core/firebase.ts)
- [Rutas de la aplicación](https://github.com/barc1023/MercadoVecino/blob/main/src/app/app.routes.ts)
- [Componente raíz](https://github.com/barc1023/MercadoVecino/blob/main/src/app/app.component.ts)

## Diagrama de arquitectura — estado revisado

El diagrama distingue la estructura actual de la plantilla Ionic y el módulo que inicializa Firebase de la integración funcional prevista para Fase 2. Las líneas discontinuas representan trabajo pendiente, no funciones terminadas.

```mermaid
flowchart LR
    subgraph APP["Aplicación Ionic + Angular"]
        ROOT["AppComponent<br/>menú lateral"]
        ROUTER["Angular Router<br/>app.routes.ts"]
        PAGE["FolderPage<br/>página de plantilla"]
        ROOT --> ROUTER --> PAGE
    end

    subgraph CONFIG["Configuración Firebase existente"]
        ENV["environment.ts<br/>configuración local"]
        MODULE["core/firebase.ts<br/>initializeApp, getAuth, getFirestore"]
        ENV --> MODULE
    end

    subgraph FIREBASE["Servicios Firebase"]
        AUTH["Firebase Authentication"]
        DB["Cloud Firestore"]
    end

    MODULE --> AUTH
    MODULE --> DB

    SERVICE["Servicios de autenticación y datos<br/>(pendientes de implementar)"]
    AUTH -.->|integración funcional pendiente| SERVICE
    DB -.->|integración funcional pendiente| SERVICE
    SERVICE -.->|pendiente de conectar| ROUTER
```

La configuración de Firebase está en [firebase.ts](https://github.com/barc1023/MercadoVecino/blob/main/src/app/core/firebase.ts); las rutas actuales están en [app.routes.ts](https://github.com/barc1023/MercadoVecino/blob/main/src/app/app.routes.ts), que todavía carga la página de plantilla. Actualizaremos el diagrama cuando se implementen y verifiquen los servicios y flujos de Fase 2.