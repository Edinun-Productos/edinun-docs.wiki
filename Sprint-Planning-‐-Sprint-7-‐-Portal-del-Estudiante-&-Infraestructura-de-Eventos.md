**Fecha:** 09/03/2026
**Sprint:** 7 de 10 (Release 3/3)

---

## 1. Sprint Goal

> **"Portal del Estudiante & Eventos de Plataforma"**: Implementar el onboarding completo del estudiante (validación de código de libro, unión a paralelo por código/QR, dashboard de paralelos), la resolución de actividades con evaluación server-side y submissions, y la infraestructura de captura de eventos de plataforma (modelo `PlatformEvent`, servicio fire-and-forget, heartbeat de sesión).

## 2. Detalles del Sprint

* **Fecha Inicio:** Lunes, 09 de marzo 2026
* **Fecha Fin:** Viernes, 13 de marzo 2026
* **Duración:** 5 días laborables

## 3. Capacidad del Equipo (Single Dev)

| Rol | Disponibilidad | Horas Efectivas/Día | Total Horas Sprint |
| :--- | :--- | :--- | :--- |
| **Fullstack Dev** | 5 Días (Lun–Vie) | 8.0 Horas | **40 Horas** |

---

## 4. Sprint Backlog (Selección)

Se han seleccionado las historias **HU20** y **HU24 (Fase 1)** para cumplir con el objetivo de "Portal del Estudiante & Eventos de Plataforma".

### Estado de arrastre del Sprint 6

El Sprint 6 cerró exitosamente el Release 2 con HU16 parte 2 (scoring/persistencia de tests) y HU17 (Podio con curva de Gauss y ranking). El Release 2 fue desplegado a producción. No hay arrastre de tareas. Este sprint inicia el **Release 3: "Inteligencia Pedagógica"**.

> [!IMPORTANT]
> **Deuda técnica identificada:** El modelo `ActivitySubmission` existe en el schema Prisma pero **no tiene endpoints implementados** en el backend, ni existe una vista del estudiante en el frontend. El docente asigna actividades pero el estudiante no puede verlas ni responderlas. La HU20 resuelve esta deuda y es prerrequisito directo de HU22 (Análisis de Desempeño, Sprint 8).

---

### Nro. HU20 — Portal del Estudiante (Onboarding + Dashboard + Resolver Actividades + Submissions)

| Sección | Descripción |
| :--- | :--- |
| **Estimación** | 13 SP |
| **Prioridad** | Must Have |
| **Historia de Usuario** | Como estudiante, quiero poder ingresar a la plataforma, validar mi código de libro para acceder al módulo de Educación Física, unirme a un paralelo (por código de curso o enlace/QR del docente), ver las actividades asignadas, resolverlas y consultar mis resultados, para completar el ciclo pedagógico que actualmente solo tiene la perspectiva del docente. |

#### Flujos de Ingreso del Estudiante al Módulo EF

> [!IMPORTANT]
> En todos los flujos, el **código de libro** es requisito obligatorio para acceder al módulo de Educación Física. Este código valida que el estudiante posea el libro de texto.

| # | Flujo | Creación de cuenta | Código de libro | Código de curso |
| :---: | :--- | :--- | :---: | :---: |
| 1 | **Cuenta creada por el docente** (registro individual o masivo — ya implementado) | Automática por el docente | **Sí** — se solicita en el primer login del estudiante | No — ya está matriculado |
| 2 | **Ingreso por enlace/QR compartido** por el docente | El estudiante crea su cuenta al ingresar por el enlace | **Sí** — se solicita para validar acceso al módulo EF | **No** — el enlace/QR ya contiene la referencia al paralelo |
| 3 | **Registro propio** desde la app | El estudiante se registra normalmente | **Sí** — se solicita antes de entrar al módulo EF | **Sí** — debe ingresar el código del curso para unirse a un paralelo |

#### Criterios de aceptación HU-20

| Escenario | Descripción |
| :--- | :--- |
| **Validación de Código de Libro (Flujo 1)** | **Dado** que un estudiante con cuenta creada por el docente hace su primer login <br> **cuando** el sistema detecta que `bookCodeValidated === false` <br> **entonces** se muestra la pantalla de validación de código de libro, y tras ingresar un código válido, accede al módulo EF y ve sus paralelos (ya está matriculado). |
| **Ingreso por QR/Enlace (Flujo 2)** | **Dado** que un estudiante escanea un código QR o abre un enlace compartido por el docente <br> **cuando** no tiene cuenta se le pide crear una, y luego se le solicita el código de libro <br> **entonces** tras validar el código de libro, queda matriculado automáticamente en el paralelo sin necesidad de ingresar código de curso, y se redirige al dashboard. |
| **Registro Propio (Flujo 3)** | **Dado** que un estudiante se registra normalmente en la aplicación <br> **cuando** intenta acceder al módulo de Educación Física <br> **entonces** se le solicita primero el código de libro, y una vez validado, puede unirse a un paralelo ingresando el código del curso. |
| **Dashboard de Paralelos** | **Dado** que el estudiante tiene código de libro validado y al menos un enrollment <br> **cuando** accede a `/ef/student/dashboard` <br> **entonces** ve una lista de sus paralelos con: nombre del curso, nombre del docente, avatar, y badge con conteo de actividades pendientes. Se muestra botón "Unirse a un curso". |
| **Listar Actividades** | **Dado** que el estudiante accede a un paralelo <br> **cuando** ve la tab "Actividades" <br> **entonces** se muestra un grid de `ActivityCard` indicando estado: pendiente, completada, y score obtenido. |
| **Resolver Actividad** | **Dado** que el estudiante hace clic en una actividad pendiente <br> **cuando** la resuelve usando `SolveActivityView` (MC, TF, Matching, Open, Infográfica) <br> **entonces** al finalizar se envían las respuestas al backend vía `POST .../submit`, el backend evalúa server-side contra `correctAnswer`, calcula `totalScore`/`maxScore`, crea registro en `activity_submissions`, y se muestra feedback con score y detalle de respuestas correctas/incorrectas. |
| **Historial de Resultados** | **Dado** que el estudiante accede a la tab "Mis Resultados" <br> **cuando** la vista se carga <br> **entonces** se muestra una lista de submissions con score, fecha y categoría de la actividad. |
| **Anti-Spoofing** | **Dado** que un estudiante intenta acceder a una actividad de un paralelo donde no está matriculado <br> **cuando** el backend recibe la petición <br> **entonces** se retorna un error 403 Forbidden y no se expone ningún dato del paralelo ajeno. |

#### Tareas HU20

| No. | Tarea | Effort-Hours |
| :--- | :--- | :--- |
| 1 | Backend: Endpoint `POST /ecosystem/student/validate-book-code` — Recibe `{ bookCode }`, verifica contra tabla de códigos válidos, marca `bookCodeValidated = true` en el perfil del estudiante, retorna estado de validación. | 1.5H |
| 2 | Backend: Endpoint `POST /ecosystem/student/join-by-code` — Recibe `{ courseCode }`, valida que el código exista y corresponda a un paralelo activo, crea `Enrollment` si no existe, retorna datos del paralelo y matrícula creada. | 1.5H |
| 3 | Backend: Endpoint `POST /ecosystem/student/join-by-link/:token` — Valida el token del enlace/QR, crea `Enrollment` automáticamente, retorna datos del paralelo. | 1.5H |
| 4 | Backend: Endpoint `GET /ecosystem/student/enrollments` — Listar paralelos del estudiante con datos del curso, nombre del docente, avatar y conteo de actividades pendientes. | 1.5H |
| 5 | Backend: Endpoint `GET /ecosystem/student/parallels/:parallelId/activities` — Listar actividades asignadas al paralelo del estudiante, indicando cuáles ya tienen submission (estado: pendiente/completada). | 1.5H |
| 6 | Backend: Endpoint `GET /ecosystem/student/activities/:activityId` — Detalle de actividad con preguntas. Validar que la actividad esté asignada a un paralelo del estudiante. | 1.0H |
| 7 | Backend: Endpoint `POST /ecosystem/student/activities/:activityId/submit` — Recibe `{ enrollmentId, answers: [{ questionId, answer }] }`. Evalúa respuestas contra `correctAnswer`. Calcula `totalScore` y `maxScore`. Crea registro en `activity_submissions`. Retorna score y detalle correcto/incorrecto. | 2.5H |
| 8 | Backend: Endpoint `GET /ecosystem/student/submissions` — Historial de submissions del estudiante con scores, fecha y categoría. | 1.0H |
| 9 | Backend: Middleware/Guard de validación — Interceptor que verifica `bookCodeValidated` en todas las rutas del módulo EF para estudiantes. Proteger todos los endpoints con `@Roles('student')`. | 1.0H |
| 10 | Frontend: Página `/ef/student/validate-book` — Pantalla de validación de código de libro: input con feedback visual (✓/✗), redirección al dashboard una vez validado. Guard de ruta que redirige aquí si `bookCodeValidated === false`. | 2.0H |
| 11 | Frontend: Página `/ef/student/join` — Pantalla para unirse a un curso por código: input para código de curso, feedback de éxito con datos del paralelo, redirección al dashboard. | 1.5H |
| 12 | Frontend: Flujo `/ef/student/join/:token` — Handler de ingreso por enlace/QR: si no tiene cuenta → redirect a registro con callback; si no tiene código de libro → pide código primero; matricula automáticamente → redirect al dashboard. | 2.0H |
| 13 | Frontend: Página `/ef/student/dashboard` — Layout de estudiante, lista de paralelos (curso, docente, avatar), badge de actividades pendientes, botón "Unirse a un curso". Navbar estudiante con nombre, avatar, cerrar sesión. | 2.5H |
| 14 | Frontend: Página `/ef/student/parallel/:id` — `OptionsBar` con tabs "Actividades" y "Mis Resultados". Tab Actividades: grid de `StudentActivityCard` con estado (pendiente/completada/score). Click abre la actividad. | 2.5H |
| 15 | Frontend: Integración de `SolveActivityView.tsx` — Conectar `onFinish` al endpoint `POST .../submit`. Mostrar `SubmissionResultView` con score, detalle de respuestas correctas/incorrectas, botón volver. | 2.0H |
| 16 | Frontend: Tab "Mis Resultados" — Lista de submissions del estudiante con score, fecha y categoría. Empty state si no hay submissions. | 1.5H |
| **Total** | | **27.0H** |

---

### Nro. HU24 (Fase 1) — Informe de Vitalidad: Infraestructura de Eventos

| Sección | Descripción |
| :--- | :--- |
| **Estimación** | 5 SP |
| **Prioridad** | Must Have |
| **Historia de Usuario** | Como administrador de plataforma, quiero que se registren automáticamente eventos de uso (creación de cursos, registro de estudiantes, asignación de actividades, ejecución de tests, inicio de sesión, heartbeat) para poder generar un dashboard de vitalidad institucional en el Sprint 10. |

#### Criterios de aceptación HU-24 (Fase 1)

| Escenario | Descripción |
| :--- | :--- |
| **Registro de Evento de Servicio** | **Dado** que un docente crea un curso, registra un estudiante, asigna una actividad, o registra un score de test <br> **cuando** la operación se completa exitosamente <br> **entonces** se registra un `PlatformEvent` en la base de datos con: `eventType`, `userId`, `institutionId`, `metadata`, `createdAt`, sin afectar el tiempo de respuesta de la operación original (fire-and-forget). |
| **Heartbeat de Sesión** | **Dado** que un usuario autenticado tiene la pestaña activa <br> **cuando** han pasado 5 minutos desde el último heartbeat <br> **entonces** el frontend envía un `POST /ecosystem/events/heartbeat` que registra un evento `SESSION_ACTIVE` con el `userId`. Si la pestaña está inactiva, no se envía heartbeat. |
| **Modelo Persistido** | **Dado** que se ha corrido la migración <br> **cuando** se consulta la tabla `platform_events` <br> **entonces** existen índices en `(userId, createdAt)`, `(institutionId, createdAt)` y `(eventType, createdAt)` para consultas eficientes del dashboard (Sprint 10). |
| **Cero Impacto en Performance** | **Dado** que el `EventsService` usa patrón fire-and-forget <br> **cuando** ocurre un error al registrar un evento <br> **entonces** el error se loguea silenciosamente y **no** afecta la respuesta de la operación principal del usuario. |

#### Tareas HU24 (Fase 1)

| No. | Tarea | Effort-Hours |
| :--- | :--- | :--- |
| 1 | Backend: Migración — Modelo `PlatformEvent` con campos: `id`, `eventType`, `userId`, `institutionId`, `metadata` (JSON), `createdAt`. Índices compuestos: `(userId, createdAt)`, `(institutionId, createdAt)`, `(eventType, createdAt)`. | 1.0H |
| 2 | Backend: `EventsService` en `src/common/services/` — Método `track(eventType, userId, institutionId?, metadata?)`. Patrón fire-and-forget: no awaitar, catch silencioso. Inyectable en cualquier módulo. | 1.5H |
| 3 | Backend: Endpoint `POST /ecosystem/events/heartbeat` — Registra evento `SESSION_ACTIVE` con `userId` del token JWT. Protegido con `@Auth()`. Response vacío 204. | 0.5H |
| 4 | Backend: Instrumentar servicios existentes (1 línea por operación): `courses.service.ts` → `COURSE_CREATED`, `PARALLEL_CREATED`; `students.service.ts` → `STUDENT_CREATED`, `STUDENT_BULK_CREATED`; `activities.service.ts` → `ACTIVITY_ASSIGNED`, `ACTIVITY_SUBMITTED`; `tests.service.ts` → `TEST_RECORDED`; `measurements.service.ts` → `MEASUREMENT_RECORDED`; `auth.service.ts` → `SESSION_START`. | 2.0H |
| 5 | Frontend: Hook `useSessionHeartbeat.ts` — `POST /ecosystem/events/heartbeat` cada 5 minutos mientras la pestaña esté activa (usa `visibilitychange` API). Registrar en layout principal para usuarios autenticados. | 1.5H |
| **Total** | | **6.5H** |

---

## 5. Resumen y Compromiso

| Historia de Usuario | Título | Story Points | Horas Estimadas |
| :--- | :--- | :--- | :--- |
| HU20 | Portal del Estudiante — Onboarding, Dashboard, Resolver Actividades & Submissions | 13 SP | 27.0 H |
| HU24 (Fase 1) | Informe de Vitalidad — Infraestructura de Eventos | 5 SP | 6.5 H |
| **Total Sprint** | | **18 SP** | **33.5 H** |

> **Análisis de Viabilidad:**
> * **Capacidad Disponible:** 40 Horas (5 días laborables).
> * **Trabajo Estimado:** 33.5 Horas.
> * **Holgura:** ~6.5 Horas (16%).
>
> El equipo se compromete a entregar estos 18 Puntos de Historia. El margen de 6.5 horas (16%) permite absorber imprevistos y refinamientos de UI. La **HU20 es la pieza central del sprint** y la de mayor riesgo por su amplitud (3 flujos de onboarding + 8 endpoints + 7 páginas/componentes). Sin embargo, se mitiga significativamente porque: (1) el modelo `ActivitySubmission` ya existe en el schema Prisma — solo faltan los endpoints; (2) `SolveActivityView.tsx` ya soporta los 5 tipos de pregunta — solo se conecta al endpoint de submit; (3) el sistema de invitación por QR ya fue construido en Release 2 (HU14) y se reutiliza la mecánica. La **HU24 Fase 1** es de bajo riesgo: el patrón fire-and-forget es sencillo y la instrumentación de servicios es mecánica (1 línea por operación). Si surgiera presión de tiempo, la HU24 podría reducirse a solo la migración + `EventsService` (tareas 1-2, 2.5h), dejando la instrumentación de servicios existentes para el inicio del Sprint 8.
