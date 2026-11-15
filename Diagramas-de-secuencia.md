# Diagramas de secuencia — Fase 2

> Estos diagramas representan los flujos previstos para la Fase 2. Se actualizarán después de implementar y probar cada funcionalidad.

## 1. Inicio de sesión

```mermaid
sequenceDiagram
    actor U as Usuario
    participant P as LoginPage
    participant A as AuthService
    participant FA as Firebase Authentication
    participant FS as Cloud Firestore
    participant R as Router

    U->>P: Ingresa correo y contraseña
    P->>P: Valida el formulario
    P->>A: login(email, password)
    A->>FA: signInWithEmailAndPassword
    FA-->>A: Usuario autenticado (uid)
    A->>FS: Leer users/{uid}
    FS-->>A: Perfil y rol
    A-->>P: Sesión y perfil
    P->>R: Navegar según acceso permitido
    R-->>U: Mostrar pantalla autorizada

    alt Credenciales inválidas
        FA-->>A: Error de autenticación
        A-->>P: Error traducible
        P-->>U: Mostrar mensaje claro en español
    else No existe el perfil
        FS-->>A: Perfil no encontrado
        A-->>P: Informar perfil incompleto
        P-->>U: Mostrar mensaje y no asumir un rol
    end