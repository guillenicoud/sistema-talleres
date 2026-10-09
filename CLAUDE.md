# Sistema Juventud

Sistema de gestión de talleres de la Secretaría de Juventud: alumnos, talleristas, talleres y horarios. Frontend Angular 15 (`front/`), backend Express + MySQL (`back/`).

## Forma de trabajo: Spec-Driven Development
Este proyecto se desarrolla **spec primero**. Antes de escribir código:

1. Leé `specs/constitucion.md` (reglas permanentes) y la spec de la funcionalidad en `specs/NNN-nombre/`.
2. **No implementes nada que no esté en una spec aprobada.** Si el pedido no tiene spec, proponé escribirla primero (plantilla en `specs/_plantilla/`).
3. Si encontrás un `[POR DEFINIR]`, **preguntá** al usuario; no decidas por él.
4. Si algo cambia durante el desarrollo, modificá primero la spec y después el código.
5. Cada criterio de aceptación de la spec debe tener un test que lo cite (`// spec 002, criterio 3`).

El usuario está aprendiendo este método: explicá los pasos con palabras simples y no saltees el orden spec → plan → tareas → código.

## Comandos
| Dónde | Comando | Para qué |
|-------|---------|----------|
| `back/` | `npm test` | Tests del backend (mockean `pool.query`) |
| `back/` | `npm run dev` | Servidor en `127.0.0.1:3000` con nodemon |
| `front/` | `npm start` | Servidor de desarrollo en `localhost:4200` (proxy a `/api`) |
| `front/` | `npm run typecheck` | Verificación de tipos |
| `front/` | `npm run test:ci` | Tests con Karma/ChromeHeadless |
| `front/` | `npx ng build` | Build de producción |

## Convenciones
- Idioma: código y datos en español, textos de interfaz en español rioplatense.
- Estilos: tema global en `front/src/styles.css` (variables `--sj-*`); no agregar colores sueltos.
- Backend: consultas SQL siempre con parámetros; validación en `back/src/middleware/validation.js`.
- Ramas y PR: nunca trabajar en `main`; una rama por cambio y Pull Request.
- No commitear `back/.env` ni credenciales.

## Estado conocido
- Falta versionar el esquema SQL (spec `001-esquema-bd`).
- No hay autenticación (el servidor solo escucha en `127.0.0.1`); pendiente de spec.
- Inscripciones y asistencia no existen todavía; están en `specs/`.
