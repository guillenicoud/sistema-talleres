# Constitución del proyecto

Reglas que valen para **todas** las funcionalidades. No se discuten en cada spec: si alguna spec las contradice, gana esta constitución (o se modifica esta constitución primero).

## 1. Tecnología
- Frontend: Angular 15 + TypeScript + Bootstrap 5, con el tema propio de `front/src/styles.css`.
- Backend: Node.js + Express (ES Modules).
- Base de datos: **MySQL**. No se usa PostgreSQL.

## 2. Seguridad y datos
- Todas las consultas SQL usan parámetros (`?`). Nunca se arma SQL concatenando texto del usuario.
- **Toda validación se hace en el backend.** El frontend valida solo para ayudar al usuario a corregir antes de enviar.
- El sistema guarda datos de **menores de edad**: se guarda únicamente lo necesario para operar y no se escriben datos personales (nombre, DNI, teléfono, dirección) en logs ni en mensajes de error.
- Las credenciales van en `back/.env` (ignorado por git). Nunca en el código.
- **Autenticación: pendiente.** Hoy el servidor solo escucha en `127.0.0.1`. Antes de exponerlo en una red hay que especificar e implementar login (spec propia). Por ahora hay un único tipo de usuario: personal de la Secretaría.

## 3. Contrato de la API
- Rutas bajo `/api`, con nombres en plural y español (`/api/alumnos`).
- Consulta por id devuelve **un objeto**; los listados devuelven **un arreglo**.
- Los errores devuelven `{ "message": "texto claro" }` con el código HTTP correcto: 400 datos inválidos, 404 no existe, 409 conflicto (duplicado o relaciones), 500 error interno.
- Nunca se devuelven detalles internos (SQL, stack traces, objetos del driver).
- Nota: hoy algunas rutas existentes no cumplen esto (por ejemplo `GET /api/alumnos/:id` devuelve un arreglo). Se corrigen al tocarlas, indicándolo en la spec.

## 4. Interfaz
- Textos en español rioplatense ("Agregá", "Elegí", "Guardar").
- Mensajes de error claros y sin tecnicismos.
- Acciones destructivas (eliminar) piden confirmación.
- Cada pantalla muestra estado de carga y de error.

## 5. Calidad
- Toda funcionalidad nueva tiene **spec aprobada antes de escribir código**.
- Cada criterio de aceptación de la spec tiene al menos un test automático, citado en el test (`// spec 002, criterio 3`).
- Antes de dar algo por terminado deben pasar: `npm test` (back), `npm run typecheck` y `npm run test:ci` (front), y `ng build`.
- Los cambios se hacen en una rama y entran por Pull Request. No se trabaja directo en `main`.

## 6. Cómo se modifica este documento
Es un documento vivo, pero cada cambio se hace en un PR propio y con una línea que explique el motivo.
