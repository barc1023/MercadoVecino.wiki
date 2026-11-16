# MercadoVecino — documentación del proyecto

Aplicación móvil de pedidos de tiendas de barrio, desarrollada con Ionic, Angular y Capacitor. Usa Firebase Authentication y Cloud Firestore; el proyecto no tiene backend propio.

## Estado del proyecto en `main`

El código de `main` incluye registro e inicio de sesión, perfiles con roles `cliente` y `comerciante`, guards de navegación y operaciones de pedidos en Firestore: crear, consultar en tiempo real, ver el detalle, avanzar estados y cancelar pedidos pendientes.

Las reglas de Firestore están definidas en el repositorio y deben ser la autoridad para proteger los datos. Los guards y la interfaz no sustituyen esas reglas.

## Documentación de Fase 2

- [[Manual técnico de la fase]]
- [[Diagramas de secuencia]]
- [[Diccionario de datos actualizado]]
- [[Reglas de seguridad de Firestore]]
- [[Manual de usuario]]
- [[Evidencia de gestión]]

La página de evidencia se completará con capturas reales de Jira y GitHub correspondientes al trabajo del equipo. No se deben presentar estados sugeridos como si fueran estados reales del tablero.

## Fuentes del repositorio

- [Arquitectura, datos y operaciones](https://github.com/barc1023/MercadoVecino/blob/main/docs/wiki/Arquitectura-y-datos.md)
- [Reglas de seguridad de Firestore](https://github.com/barc1023/MercadoVecino/blob/main/docs/wiki/Seguridad-Firestore.md)
- [Manual de usuario](https://github.com/barc1023/MercadoVecino/blob/main/docs/wiki/Manual-de-usuario.md)
- [Sprints y gestión](https://github.com/barc1023/MercadoVecino/blob/main/docs/wiki/Jira-y-sprints.md)
- [Diagramas Mermaid](https://github.com/barc1023/MercadoVecino/tree/main/docs/diagrams)
- [Reglas desplegables de Firestore](https://github.com/barc1023/MercadoVecino/blob/main/firestore.rules)
- [Workflow de integración continua](https://github.com/barc1023/MercadoVecino/blob/main/.github/workflows/ci.yml)
- [Workflow de Firebase Hosting](https://github.com/barc1023/MercadoVecino/blob/main/.github/workflows/deploy.yml)

## Criterio de actualización

La documentación debe describir el código y el comportamiento que realmente existen en `main`. Después de cada cambio aceptado, revisa las páginas y diagramas relacionados. No incluyas claves, tokens ni valores secretos.