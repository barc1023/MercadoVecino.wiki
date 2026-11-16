# Diagramas de secuencia — Fase 2

Estos diagramas describen los flujos implementados en `main`. La autenticación y las operaciones de pedidos pasan por servicios; Firestore aplica las reglas de seguridad en el servidor.

## Inicio de sesión

La pantalla valida el formulario y llama a `AuthService.login`. El servicio autentica al usuario, lee `users/{uid}` y guarda la sesión mediante Capacitor Preferences. La pantalla navega a la ruta de retorno válida o a `/home`; los guards deciden qué rutas puede visitar cada rol.

```mermaid
sequenceDiagram
    actor U as Usuario
    participant P as LoginPage
    participant A as AuthService
    participant FA as Firebase Authentication
    participant FS as Cloud Firestore
    participant SS as SessionService
    participant CP as Capacitor Preferences
    participant R as Angular Router

    U->>P: Ingresa correo y contraseña
    P->>P: Valida el formulario reactivo
    P->>A: login(email, password)
    A->>FA: signInWithEmailAndPassword
    FA-->>A: Usuario autenticado (uid)
    A->>FS: Leer users/{uid}
    FS-->>A: Perfil con nombre, correo y rol
    A->>SS: save(session)
    SS->>CP: Guardar sesión mínima
    CP-->>SS: Confirmación
    SS-->>A: Sesión guardada
    A-->>P: Sesión activa
    P->>R: Navegar a returnUrl válida o /home
    R-->>U: Mostrar la ruta permitida por sus guards

    alt Credenciales incorrectas u otro error
        FA-->>A: Error de autenticación
        A-->>P: Propaga el error
        P->>P: Traduce mediante userMessage
        P-->>U: Muestra mensaje claro en español
    else Perfil inexistente o error al leerlo
        FS-->>A: Perfil ausente o error de lectura
        A-->>P: Error de perfil
        P-->>U: Muestra mensaje de error
    end
```

## Creación y aparición del pedido en tiempo real

El formulario valida los datos y solicita la sesión activa. `OrderService.create` toma el propietario de esa sesión, escribe el pedido en Firestore y asigna estado inicial `pending` y marcas de tiempo del servidor. Después, la pantalla de pedidos se suscribe a la consulta del cliente y recibe actualizaciones en tiempo real.

```mermaid
sequenceDiagram
    actor C as Cliente
    participant P as OrdersFormPage
    participant A as AuthService
    participant FA as Firebase Authentication
    participant SS as SessionService
    participant CP as Capacitor Preferences
    participant O as OrderService
    participant FS as Cloud Firestore
    participant FR as Firestore Rules
    participant L as OrdersPage

    C->>P: Completa y confirma el formulario
    P->>P: Valida los campos
    P->>A: activeSession()
    A->>FA: Esperar estado de autenticación
    FA-->>A: Usuario actual y uid
    A->>SS: Consultar o restaurar sesión
    SS->>CP: Leer sesión guardada, si hace falta
    CP-->>SS: Sesión almacenada
    SS-->>A: Sesión del usuario
    A-->>P: Sesión activa

    alt No hay sesión activa
        P->>P: Navega a /login
    else Hay sesión activa
        P->>O: create(datos del formulario, sesión)
        O->>FS: addDoc(orders) con ownerUid, status=pending y timestamps
        FS->>FR: Validar propietario, campos y estado inicial
        alt Escritura autorizada
            FR-->>FS: Permitir
            FS-->>O: ID del documento creado
            O-->>P: ID del pedido
            P->>L: Navegar a /orders
            L->>A: activeSession()
            A-->>L: Sesión del cliente
            L->>O: customerOrders(uid)
            O->>FS: Escuchar ownerUid == uid, ordenado por createdAt desc
            FS-->>L: Enviar pedidos y cambios mediante onSnapshot
            P-->>C: Mostrar confirmación
        else Escritura denegada o error
            FR-->>FS: Rechazar
            FS-->>O: Error
            O-->>P: Propaga el error
            P-->>C: Mostrar mensaje claro en español
        end
    end
```

## Fuentes de implementación

- [Servicio de autenticación](https://github.com/barc1023/MercadoVecino/blob/main/src/app/services/auth.service.ts)
- [Servicio de sesión](https://github.com/barc1023/MercadoVecino/blob/main/src/app/services/session.service.ts)
- [Servicio de pedidos](https://github.com/barc1023/MercadoVecino/blob/main/src/app/services/order.service.ts)
- [Reglas de Firestore](https://github.com/barc1023/MercadoVecino/blob/main/firestore.rules)
- [Diagramas fuente del repositorio](https://github.com/barc1023/MercadoVecino/tree/main/docs/diagrams)