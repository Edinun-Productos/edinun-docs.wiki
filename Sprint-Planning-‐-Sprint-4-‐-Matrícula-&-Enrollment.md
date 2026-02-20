**Fecha:** 19/02/2026
**Sprint:** 4 de 6 (Release 2/3)

---

## 1. Sprint Goal

> **"Matrícula & Enrollment Completo"**: Habilitar la navegación interna a un curso/paralelo y construir el sistema completo de gestión de estudiantes, incluyendo matrícula individual, carga masiva por Excel, generación de credenciales automáticas, y compartir código de invitación mediante QR, sentando las bases del perfil cross-módulo.

## 2. Detalles del Sprint

* **Fecha Inicio:** Jueves, 19 de febrero 2026
* **Fecha Fin:** Miércoles, 25 de febrero 2026
* **Duración:** 7 días (incluye Sáb. y Dom.)

## 3. Capacidad del Equipo (Single Dev)

| Rol | Disponibilidad | Horas Efectivas/Día | Total Horas Sprint |
| :--- | :--- | :--- | :--- |
| **Fullstack Dev** | 7 Días (Jue–Mié, incl. fin de semana) | 8.0 Horas | **56 Horas** |

---

## 4. Sprint Backlog (Selección)

Se han seleccionado las historias **HU19**, **HU13**, **HU14** y **HU18** para cumplir con el objetivo de "Matrícula & Enrollment".

### Nro. HU19 Título: Navegación Curso → Paralelo + Tab LIBRO

| Sección | Descripción |
| :--- | :--- |
| **Estimación** | 3 SP |
| **Prioridad** | Should Have |
| **Historia de Usuario** | Como docente, quiero hacer clic en una tarjeta de curso desde el Dashboard EF y navegar a la vista interna del paralelo con las 6 pestañas (Estudiantes, Actividades, Tests, Podio, Libro, Calendario), para gestionar cada aspecto de mi curso desde un solo lugar. |

#### Criterios de aceptación HU-19

| Escenario | Descripción |
| :--- | :--- |
| **Navegación al Paralelo** | **Dado** que el docente está en el Dashboard EF <br> **cuando** hace clic en una CourseCard <br> **entonces** el sistema navega a `/ef/courses/[courseId]/parallels/[parallelId]` y muestra la vista interna del paralelo. |
| **OptionsBar Funcional** | **Dado** que el docente está en la vista interna del paralelo <br> **cuando** la página se carga <br> **entonces** se muestra la OptionsBar con las 6 pestañas: Estudiantes (activa por defecto), Actividades, Tests, Podio, Libro y Calendario. |
| **Header del Paralelo** | **Dado** que el docente está en la vista interna <br> **cuando** visualiza el encabezado <br> **entonces** ve el mensaje "VAMOS ALLÁ, [nombre del paralelo]" con la descripción contextual. |
| **Tab LIBRO Redirect** | **Dado** que el docente hace clic en la pestaña "Libro" <br> **cuando** se activa la pestaña <br> **entonces** el sistema abre EdiHub en una nueva pestaña de manera segura (noopener, noreferrer). |
| **Navegación de Retorno** | **Dado** que el docente está en la vista interna de un paralelo <br> **cuando** hace clic en "INICIO" o el botón de retorno <br> **entonces** regresa al Dashboard EF con la lista de cursos. |

#### Tareas HU19

| No. | Tarea | Effort-Hours |
| :--- | :--- | :--- |
| 1 | Crear ruta dinámica `/ef/courses/[courseId]/parallels/[parallelId]/page.tsx` con layout base. | 1.5H |
| 2 | Implementar componente `ParallelHeader` ("VAMOS ALLÁ, [paralelo]" + descripción contextual). | 1.0H |
| 3 | Configurar OptionsBar con las 6 pestañas y estados placeholder para tabs pendientes. | 1.5H |
| 4 | Implementar Tab LIBRO como redirect a EdiHub usando `openExternalLink`. | 0.5H |
| 5 | Vincular navegación CourseCard → ruta del paralelo y botón de retorno al Dashboard. | 1.5H |
| **Total** | | **6.0H** |

---

### Nro. HU13 Título: Gestión de Estudiantes (CRUD + Cuenta Cross-Módulo)

| Sección | Descripción |
| :--- | :--- |
| **Estimación** | 13 SP |
| **Prioridad** | Must Have |
| **Historia de Usuario** | Como docente, quiero registrar estudiantes en mi paralelo (de forma individual), visualizar su lista con credenciales, editar sus datos y eliminarlos, sabiendo que al registrarlos se les crea una cuenta que sirve para toda la plataforma (cross-módulo), para gestionar mi curso de Educación Física de forma integral. |

#### Criterios de aceptación HU-13

| Escenario | Descripción |
| :--- | :--- |
| **Registro Individual** | **Dado** que el docente está en la pestaña Estudiantes <br> **cuando** hace clic en "Carga Individual" y completa el formulario (nombre, apellido, correo, peso, altura) <br> **entonces** el sistema crea un `Profile` cross-módulo, un `EfStudentProfile` con datos físicos, un `Enrollment` en el paralelo, y genera credenciales automáticas (usuario=correo, contraseña temporal). |
| **Lista de Estudiantes** | **Dado** que el paralelo tiene estudiantes matriculados <br> **cuando** el docente accede a la pestaña Estudiantes <br> **entonces** ve una lista de cards con: avatar, nombre completo, usuario (parcial), contraseña (parcial), y botones de editar/eliminar. |
| **Edición de Estudiante** | **Dado** que el docente hace clic en el ícono de editar ✏️ <br> **cuando** modifica los datos del estudiante y confirma <br> **entonces** el sistema actualiza el `Profile` y/o `EfStudentProfile` y refleja los cambios en la lista. |
| **Eliminación de Estudiante** | **Dado** que el docente hace clic en el ícono de eliminar 🗑 <br> **cuando** confirma la eliminación <br> **entonces** el sistema elimina el `Enrollment` del paralelo (y opcionalmente el perfil si no tiene otros enrollments). |
| **Credenciales Automáticas** | **Dado** que se registra un nuevo estudiante <br> **cuando** el sistema genera las credenciales <br> **entonces** el usuario es el correo electrónico y la contraseña es un hash temporal (mostrada en texto plano solo al momento de creación). |
| **Perfil Cross-Módulo** | **Dado** que el estudiante fue registrado en EF <br> **cuando** otro módulo consulta los perfiles <br> **entonces** el `Profile` base (nombre, apellido, correo, rol) es visible y reutilizable por cualquier módulo. |

#### Tareas HU13

| No. | Tarea | Effort-Hours |
| :--- | :--- | :--- |
| 1 | Crear modelo Prisma `EfStudentProfile` (peso, altura, estado físico) vinculado a `Profile`. Migración. | 2.5H |
| 2 | Endpoint `POST /ecosystem/courses/:courseId/parallels/:parallelId/students` — Crear Profile + EfStudentProfile + Enrollment + credenciales. | 4.0H |
| 3 | Endpoint `GET /ecosystem/courses/:courseId/parallels/:parallelId/students` — Listar estudiantes del paralelo con datos de perfil y credenciales parciales. | 2.0H |
| 4 | Endpoint `PUT /ecosystem/courses/:courseId/parallels/:parallelId/students/:enrollmentId` — Editar datos del estudiante. | 2.0H |
| 5 | Endpoint `DELETE /ecosystem/courses/:courseId/parallels/:parallelId/students/:enrollmentId` — Eliminar enrollment. | 1.5H |
| 6 | Frontend: Componente `StudentCard` (avatar, nombre, usuario parcial, contraseña parcial, botones editar/eliminar). | 2.5H |
| 7 | Frontend: Componente `StudentList` con integración al endpoint GET. Loading state + empty state. | 2.0H |
| 8 | Frontend: Modal `AddStudentModal` con formulario (nombre, apellido, correo, peso, altura, estado físico). Validación y POST. | 3.5H |
| 9 | Frontend: Modal `EditStudentModal` con formulario pre-cargado. Validación y PUT. | 2.0H |
| 10 | Frontend: Modal de confirmación de eliminación + integración DELETE. | 1.5H |
| 11 | Servicio frontend `studentService.ts` con funciones CRUD tipadas. | 1.5H |
| 12 | Pruebas de flujo completo: crear → listar → editar → eliminar. | 1.0H |
| **Total** | | **26.0H** |

---

### Nro. HU14 Título: Compartir Código de Invitación (QR + Link)

| Sección | Descripción |
| :--- | :--- |
| **Estimación** | 5 SP |
| **Prioridad** | Must Have |
| **Historia de Usuario** | Como docente, quiero compartir un código QR y un enlace de invitación de mi paralelo para que mis estudiantes puedan unirse fácilmente al curso. |

#### Criterios de aceptación HU-14

| Escenario | Descripción |
| :--- | :--- |
| **Generación de QR** | **Dado** que el docente hace clic en el botón "Compartir" de la pestaña Estudiantes <br> **cuando** se abre la sub-vista de compartir <br> **entonces** se muestra un código QR generado a partir del `inviteCode` del paralelo. |
| **Enlace Copiable** | **Dado** que el docente ve la sub-vista de compartir <br> **cuando** hace clic en el enlace de invitación <br> **entonces** el enlace se copia al portapapeles y se muestra una confirmación visual ("Copiado"). |
| **Web Share API** | **Dado** que el docente está en un dispositivo con soporte para Web Share API <br> **cuando** hace clic en el botón de compartir 🔗 <br> **entonces** se abre el menú nativo del sistema para compartir el enlace. |
| **Fallback Sin Web Share** | **Dado** que el dispositivo no soporta Web Share API <br> **cuando** el docente hace clic en compartir <br> **entonces** el enlace se copia directamente al portapapeles con feedback visual. |
| **Navegación de Retorno** | **Dado** que el docente está en la sub-vista de compartir <br> **cuando** hace clic en la flecha ← <br> **entonces** regresa a la lista de estudiantes. |

#### Tareas HU14

| No. | Tarea | Effort-Hours |
| :--- | :--- | :--- |
| 1 | Instalar y configurar librería `qrcode.react` en el frontend. | 0.5H |
| 2 | Crear componente `ShareView` con QR code, enlace, código y botón compartir. | 3.0H |
| 3 | Implementar lógica de copiar al portapapeles con `navigator.clipboard.writeText()` + feedback visual. | 1.5H |
| 4 | Implementar Web Share API con detección de soporte y fallback a clipboard. | 1.5H |
| 5 | Integrar botón "Compartir" en la barra de acciones de la pestaña Estudiantes + navegación ←. | 2.0H |
| 6 | Estilizado responsive y pruebas en móvil/desktop. | 1.5H |
| **Total** | | **10.0H** |

---

### Nro. HU18 Título: Carga Masiva de Estudiantes (Excel) + Plantilla

| Sección | Descripción |
| :--- | :--- |
| **Estimación** | 5 SP |
| **Prioridad** | Should Have |
| **Historia de Usuario** | Como docente, quiero subir un archivo Excel con la lista de mis estudiantes para matricularlos de forma masiva, y poder descargar una plantilla con el formato correcto, para ahorrar tiempo al inicio del periodo académico. |

#### Criterios de aceptación HU-18

| Escenario | Descripción |
| :--- | :--- |
| **Upload Excel** | **Dado** que el docente hace clic en "Carga Masiva" <br> **cuando** selecciona un archivo .xlsx con las columnas correctas (nombre, apellido, correo, peso, altura) <br> **entonces** el sistema crea los perfiles y enrollments de todos los estudiantes en una sola transacción. |
| **Validación de Formato** | **Dado** que el docente sube un archivo Excel <br> **cuando** el archivo no tiene las columnas esperadas o tiene datos inválidos <br> **entonces** el sistema muestra los errores por fila de forma descriptiva ("Fila 3: correo inválido"). |
| **Transacción Atómica** | **Dado** que se suben 20 estudiantes y el estudiante #15 tiene un error <br> **cuando** se procesa el archivo <br> **entonces** ningún estudiante se crea (rollback completo) y se reportan todos los errores encontrados. |
| **Descargar Plantilla** | **Dado** que el docente hace clic en "Descargar Plantilla" <br> **cuando** el servidor genera el archivo <br> **entonces** se descarga un archivo .xlsx con las columnas: Nombre, Apellido, Correo Electrónico, Peso (kg), Altura (cm). |
| **Progress Feedback** | **Dado** que el docente sube un archivo Excel <br> **cuando** el sistema está procesando <br> **entonces** se muestra un indicador de progreso/loading y al terminar se muestra el resultado (éxito con N estudiantes creados, o error con detalle). |

#### Tareas HU18

| No. | Tarea | Effort-Hours |
| :--- | :--- | :--- |
| 1 | Instalar y configurar librería `xlsx` (SheetJS) en el backend para parseo de Excel. | 1.0H |
| 2 | Endpoint `POST /ecosystem/courses/:courseId/parallels/:parallelId/students/bulk` — Recibir archivo multipart, parsear, validar filas, bulk create con transacción. | 3.5H |
| 3 | Endpoint `GET /ecosystem/courses/:courseId/parallels/:parallelId/students/template` — Generar y devolver plantilla .xlsx con headers pre-formateados. | 1.5H |
| 4 | Frontend: Componente `BulkUploadButton` con input file (.xlsx), progress bar, y resultado (éxito/errores). | 2.5H |
| 5 | Frontend: Botón "Descargar Plantilla" que invoca el endpoint GET y descarga el archivo. | 1.0H |
| 6 | Pruebas de flujo: subir plantilla vacía, datos válidos, datos con errores, formato incorrecto. | 0.5H |
| **Total** | | **10.0H** |

---

## 5. Resumen y Compromiso

| Historia de Usuario | Título | Story Points | Horas Estimadas |
| :--- | :--- | :--- | :--- |
| HU19 | Navegación Curso → Paralelo + Tab LIBRO | 3 SP | 6.0 H |
| HU13 | Gestión de Estudiantes (CRUD + Cuenta Cross-Módulo) | 13 SP | 26.0 H |
| HU14 | Compartir Código de Invitación (QR + Link) | 5 SP | 10.0 H |
| HU18 | Carga Masiva de Estudiantes (Excel) + Plantilla | 5 SP | 10.0 H |
| **Total Sprint** | | **26 SP** | **52.0 H** |

> **Análisis de Viabilidad:**
> * **Capacidad Disponible:** 56 Horas (7 días corridos, incluyendo Sáb. y Dom.).
> * **Trabajo Estimado:** 52.0 Horas.
> * **Holgura:** ~4 Horas (7%).
> * **⚠️ Excepción:** Este sprint incluye trabajo de fin de semana para cumplir con la entrega el Miércoles 25/02.
>
> El equipo se compromete a entregar estos 26 Puntos de Historia. El margen de 4 horas es ajustado pero viable considerando que el sistema base ya está construido (Release 1) y las rutas, componentes y servicios aprovechan la arquitectura existente. La HU19 es la pieza de andamiaje que desbloquea las demás. Si surgiera un imprevisto, la HU18 (carga masiva) podría deslizarse parcialmente al Sprint 5 sin impactar el objetivo principal de matrícula.
