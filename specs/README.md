# Especificaciones del sistema (Spec-Driven Development)

Esta carpeta es la **fuente de verdad** de lo que el sistema debe hacer.
La idea es simple: **primero se escribe qué debe hacer una funcionalidad, y recién después se programa.**

## Qué es una "spec"
Un documento corto que dice:
- **Qué** necesita el usuario y **por qué**.
- **Cómo sabemos que está bien**: criterios que se pueden comprobar (y que luego se convierten en tests).

No habla de código ni de tecnología. Habla del negocio, con palabras de la Secretaría.

## El ciclo, siempre en este orden

| Paso | Archivo | Pregunta que responde | Quién lo aprueba |
|------|---------|-----------------------|------------------|
| 1. Spec | `spec.md` | ¿Qué hace falta y cómo sabemos que funciona? | Vos |
| 2. Plan | `plan.md` | ¿Cómo lo construimos (tablas, endpoints, pantallas)? | Vos |
| 3. Tareas | `tasks.md` | ¿En qué pasos chicos lo hacemos? | Vos (revisión rápida) |
| 4. Código | (el repo) | Implementar tarea por tarea, con tests | Revisión del PR |

**Regla de oro:** si algo cambia, se cambia primero la spec y después el código. Nunca al revés.

## Cómo se organiza
```
specs/
  README.md            <- este archivo
  constitucion.md      <- reglas que valen para TODO el proyecto
  _plantilla/          <- copiar esta carpeta para una funcionalidad nueva
  001-esquema-bd/      <- una carpeta por funcionalidad, con número
  002-inscripciones/
```

## Cómo empezar una funcionalidad nueva
1. Copiá `specs/_plantilla/` como `specs/00N-nombre/`.
2. Completá `spec.md`. Lo que no sepas, dejalo como `[POR DEFINIR]` (no lo inventes).
3. Resolvé todos los `[POR DEFINIR]` hablando con quien corresponda.
4. Cuando la spec te convenza, escribí `plan.md` y `tasks.md`.
5. Recién ahí se programa, siguiendo `tasks.md`. Cada criterio de aceptación de la spec tiene que tener un test.

## Cómo saber que una spec está lista
- Cada criterio de aceptación se puede comprobar con "sí" o "no".
- No quedan `[POR DEFINIR]` sin respuesta.
- Alguien que no conoce el sistema la entiende leyéndola.

## Índice de especificaciones
| N.º | Funcionalidad | Estado |
|-----|---------------|--------|
| 001 | Esquema de la base de datos | Pendiente (falta exportar el esquema actual) |
| 002 | Inscripciones | Borrador, con preguntas abiertas |

Las reglas de negocio generales siguen en [`../REGLAS_NEGOCIO.md`](../REGLAS_NEGOCIO.md) y se irán moviendo a cada spec.
