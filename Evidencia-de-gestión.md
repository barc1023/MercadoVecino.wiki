# Evidencia de gestión — Fase 2

## GitHub: pull requests

Los siguientes PR están fusionados en `main`:

| PR | Trabajo documentado | Estado |
|---|---|---|
| [#5 — pantallas de login, registro y pedidos](https://github.com/barc1023/MercadoVecino/pull/5) | HU-06, HU-07, HU-08 y HU-10 | Fusionado |
| [#6 — generar archivos de entorno en el despliegue](https://github.com/barc1023/MercadoVecino/pull/6) | Corrección para compilar en GitHub Actions sin versionar los archivos reales de entorno | Fusionado |
| [#7 — mostrar errores en pedidos](https://github.com/barc1023/MercadoVecino/pull/7) | Mejora del manejo de errores en las vistas de pedidos | Fusionado |
| [#8 — refrescar vistas tras operaciones asíncronas](https://github.com/barc1023/MercadoVecino/pull/8) | HU-06, HU-07, HU-08 y HU-10 | Fusionado |

## GitHub Actions: Firebase Hosting

La ejecución [Deploy web to Firebase Hosting — run 5](https://github.com/barc1023/MercadoVecino/actions/runs/43780291634) terminó correctamente después de integrar el PR #8 en `main`.

La ejecución inicial tras el PR #4 falló durante la compilación porque faltaba `src/environments/environment.ts`. El workflow se corrigió posteriormente para generar los archivos de entorno en el runner; una ejecución posterior terminó correctamente.

## Jira: Sprints 3 y 4

Agregar aquí capturas reales del tablero del equipo:

- **Sprint 3 — autenticación y perfil:** pendiente de evidencia del tablero.
- **Sprint 4 — pedidos y seguridad:** pendiente de evidencia del tablero.

Las capturas deben mostrar las historias y sus estados reales. No usar estados de ejemplo como si fueran datos del Jira del equipo.

## Evidencia visual

- [ ] Captura legible del Sprint 3 en Jira.
- [ ] Captura legible del Sprint 4 en Jira.
- [ ] Captura de los PR de Fase 2 en GitHub.
- [ ] Captura de la ejecución exitosa de GitHub Actions.

No incluir contraseñas, tokens, claves privadas ni valores de secretos en las capturas.