# Spec 002 — Inscripciones

> **Estado:** Borrador (tiene preguntas abiertas: no se puede pasar a plan hasta resolverlas)
> **Fecha:** 2026-10-09

## 1. Resumen
Hoy el sistema sabe qué talleres existen y cuándo se dictan, pero **no sabe qué alumnos asisten a cada uno**.
Esta funcionalidad permite inscribir alumnos a los talleres, ver quiénes están inscriptos y darlos de baja.
Es la base para registrar asistencia y para mostrar el total de inscriptos en el panel principal.

Reglas de negocio de origen (`REGLAS_NEGOCIO.md`): un alumno puede inscribirse a varios talleres; un taller puede tener varios alumnos inscriptos.

## 2. Historias de usuario
- **H1.** Como personal de la Secretaría quiero inscribir a un alumno en un taller para que quede registrado que lo cursa.
- **H2.** Como personal de la Secretaría quiero ver la lista de inscriptos de un taller para saber quiénes lo cursan.
- **H3.** Como personal de la Secretaría quiero ver en qué talleres está inscripto un alumno para conocer su actividad.
- **H4.** Como personal de la Secretaría quiero dar de baja a un alumno de un taller cuando deja de asistir.
- **H5.** Como personal de la Secretaría quiero ver el total de inscriptos en el panel principal.

## 3. Criterios de aceptación
- **C1.** Dado un alumno y un taller existentes, cuando se inscribe al alumno en el taller, entonces la inscripción queda registrada con la fecha del día y aparece en la lista de inscriptos.
- **C2.** Dado un alumno ya inscripto (con inscripción activa) en un taller, cuando se intenta inscribirlo de nuevo, entonces el sistema lo rechaza con el mensaje "El alumno ya está inscripto en este taller" y no se crea un duplicado.
- **C3.** Dado un alumno inscripto en dos talleres distintos, cuando se consultan sus inscripciones, entonces aparecen los dos.
- **C4.** Dado un taller con alumnos inscriptos, cuando se consulta su lista, entonces se muestran nombre, apellido y fecha de inscripción de cada uno.
- **C5.** Dado un alumno inscripto, cuando se lo da de baja, entonces deja de figurar entre los inscriptos activos y se conserva el registro con la fecha de baja.
- **C6.** Dado un alumno que fue dado de baja de un taller, cuando se lo vuelve a inscribir, entonces se crea una inscripción nueva y activa.
- **C7.** Dado un alumno o taller que no existe, cuando se intenta inscribir, entonces el sistema responde que no se encontró y no guarda nada.
- **C8.** Dado el panel principal, cuando hay inscripciones activas, entonces el indicador "Inscriptos" muestra la cantidad de alumnos distintos con al menos una inscripción activa.

## 4. Casos límite
- Eliminar un alumno que tiene inscripciones: [POR DEFINIR] (hoy el sistema permite borrarlo si no hay restricción en la base).
- Eliminar un horario o taller con inscriptos: no debe perderse el historial sin avisar.
- Un alumno inscripto en dos horarios del mismo taller: [POR DEFINIR] (depende de si se inscribe al taller o al horario).
- Inscribir a un alumno en un horario que se superpone con otro suyo: se permite pero se avisa [POR DEFINIR].

## 5. Fuera de alcance
- Registro de asistencia (spec 003).
- Cupos máximos, listas de espera y pagos.
- Autenticación y permisos por rol.
- Reportes y estadísticas.

## 6. Preguntas abiertas
- [POR DEFINIR] **¿La inscripción es a un taller o a un horario?** Un taller como "Pilates" puede tener varios días y horarios. *Recomendación:* inscribir al **horario**, porque la asistencia se toma por fecha de cursada de un horario concreto.
- [POR DEFINIR] **¿Hay cupo máximo por horario?** *Recomendación:* no en esta versión (fuera de alcance), pero dejar la puerta abierta.
- [POR DEFINIR] **¿La baja conserva el historial?** *Recomendación:* sí, con fecha de baja (así se conserva la asistencia pasada). Los criterios C5 y C6 asumen esto.
- [POR DEFINIR] **¿Qué pasa al borrar un alumno con inscripciones?** *Recomendación:* bloquear el borrado y avisar, o permitirlo solo si no tiene inscripciones activas.
- [POR DEFINIR] **¿Qué cuenta el indicador "Inscriptos" del panel?** ¿Alumnos distintos o cantidad de inscripciones? *Recomendación:* alumnos distintos (criterio C8).
