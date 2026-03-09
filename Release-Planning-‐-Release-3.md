## 1. Calendario del Release (4 Sprints)
*   **Fecha inicio:** Lunes, 09 de marzo 2026
*   **Fecha fin:** Martes, 31 de marzo 2026
*   **Capacidad Total de Tiempo:** 136 Horas (17 días laborables × 8h).
*   **Buffer de Seguridad:** 16 Horas (2 días).
*   **Tiempo Efectivo de Desarrollo:** 120 Horas.

| Sprint | Fechas | Días Lab. | Horas Totales |
| :--- | :--- | :---: | :---: |
| **Sprint 7** | Mar 09 (Lun) – Mar 13 (Vie) | 5 | 40h |
| **Sprint 8** | Mar 16 (Lun) – Mar 20 (Vie) | 5 | 40h |
| **Sprint 9** | Mar 23 (Lun) – Mar 27 (Vie) | 5 | 40h |
| **Sprint 10** | Mar 30 (Lun) – Mar 31 (Mar) | 2 | 16h |

## 2. Rango de Velocidad (Single Dev)
*   **Capacidad del Release:** 60 Story Points (SP).
*   **Ratio:** 1 SP ≈ 2 horas de trabajo concentrado.

## 3. Objetivo del Release
Evolucionar la plataforma de un **sistema de gestión docente** a un **sistema de inteligencia pedagógica bidireccional**. Implementar el Portal del Estudiante (onboarding con validación de código de libro, resolución de actividades y submissions), el Pentágono de Rendimiento (radar chart de 5 capacidades físicas con selección de eje por parte del editor), el Análisis de Desempeño (ranking de calificaciones por categoría), el Flipbook Digital (upload PDF + lector interactivo con volteo) y el Informe de Vitalidad (eventos fire-and-forget + dashboard admin por institución).

## 4. Conjunto de MRF (Minimum Releasable Features)

| Prioridad | ID | Título | SP | Horas Est. |
| :--- | :--- | :--- | :---: | :---: |
| **Must have** | HU20 | **Portal del Estudiante** (Onboarding + Dashboard + Resolver Actividades + Submissions) | 13 | 26h |
| **Must have** | HU21 | **Pentágono de Rendimiento** (Schema `axis` + Selector editor + Radar Chart + Ranking) | 13 | 26h |
| **Must have** | HU22 | **Análisis de Desempeño** (Calificaciones + Ranking por categoría) | 8 | 16h |
| **Must have** | HU23 | **Flipbook Digital** (Upload PDF + Lector interactivo con volteo) | 13 | 26h |
| **Must have** | HU24 | **Informe de Vitalidad** (Eventos fire-and-forget + Dashboard Admin) | 13 | 26h |
| **Should have** | HU25 | **Auditoría, UX Polish & QA** (AuditLog + mejoras Podio + refactoring + deploy) | 8 | 16h |

---

## 5. Sprint Mapping (Detallado)

### **Sprint 7: Portal del Estudiante + Infraestructura de Eventos (40 Horas)**
*   **Objetivo:** Un estudiante puede ingresar a la plataforma, validar su código de libro, unirse a un paralelo, ver actividades asignadas, resolverlas y enviar sus respuestas. Se inicia la captura de eventos de plataforma.
*   **HU20:** Tres flujos de ingreso del estudiante al módulo EF, todos requieren validación de código de libro: (1) Cuenta creada por el docente — primer login pide código de libro, ya está matriculado; (2) Ingreso por enlace/QR del docente — crea cuenta, pide código de libro, no pide código de curso porque el QR ya tiene la referencia al paralelo; (3) Registro propio — pide código de libro para acceder al módulo EF, luego pide código de curso para unirse a un paralelo. Backend: endpoints `POST validate-book-code`, `POST join-by-code`, `POST join-by-link/:token`, `GET enrollments`, `GET parallels/:id/activities`, `GET activities/:id`, `POST activities/:id/submit` (evalúa server-side contra `correctAnswer`, calcula score), `GET submissions`. Middleware de validación `bookCodeValidated`. Todos protegidos con `@Roles('student')`. Frontend: páginas `/ef/student/validate-book` (validación código libro), `/ef/student/join` (unirse por código), `/ef/student/join/:token` (ingreso por QR/enlace), `/ef/student/dashboard` (paralelos + badge pendientes + botón unirse), `/ef/student/parallel/:id` (tabs Actividades y Mis Resultados). Reutiliza `SolveActivityView.tsx` conectando `onFinish` al endpoint de submit. (30h)
*   **HU24 (Fase 1):** Migración modelo `PlatformEvent` con índices. `EventsService` fire-and-forget en `src/common/services/`. Endpoint `POST /ecosystem/events/heartbeat`. Instrumentar servicios existentes: `COURSE_CREATED`, `STUDENT_CREATED`, `ACTIVITY_ASSIGNED`, `TEST_RECORDED`, `SESSION_START`, etc. Frontend: hook `useSessionHeartbeat.ts` (POST cada 5 min). (8h)
*   **BUFFER Sprint 7:** 2 Horas.
*   **Entregable:** El estudiante puede validar su código de libro, unirse a paralelos, ver y resolver actividades. Los eventos de plataforma empiezan a registrarse.

### **Sprint 8: Pentágono de Rendimiento + Análisis de Desempeño (40 Horas)**
*   **Objetivo:** El Podio evoluciona de 1 tab (Salud) a 3 tabs: Salud + Rendimiento + Desempeño. El pentágono radar muestra fortalezas/debilidades físicas de cada estudiante. El editor puede elegir el eje de habilidad al crear tests.
*   **HU21:** Migración: campo `axis String?` en `EfTest` (valores: `VELOCIDAD`, `FUERZA`, `RESISTENCIA`, `FLEXIBILIDAD`, `COORDINACION`). Data migration SQL para asignar ejes a los 12+ tests existentes por nivel. Actualizar `CreateTestDto`/`UpdateTestDto` para que el editor seleccione el eje al crear/editar un test. Endpoint `GET .../parallels/:id/performance-stats` (GROUP BY axis, normalización percentil). Frontend: `TestFormAxisSelect` (`<Select>` con 5 ejes + iconos + badge de color en lista de tests). `PerformanceRadar.tsx` (RadarChart pentagonal Recharts, capa paralelo + capa estudiante). `PerformanceRanking.tsx` (ranking con mini pentágonos, click para detalle). Tab "Análisis de Rendimiento" en PodioView. (26h)
*   **HU22:** Endpoint `GET .../parallels/:id/performance-grades` (submissions agrupadas por estudiante, promedio, desglose por categoría). Frontend: `PerformanceGrades.tsx` (stats cards + ranking + barras de progreso por categoría). Tab "Análisis de Desempeño" en PodioView. (10h)
*   **BUFFER Sprint 8:** 4 Horas.
*   **Entregable:** Podio con 3 tabs completos. Las submissions del Sprint 7 alimentan el Análisis de Desempeño.

### **Sprint 9: Flipbook Digital Completo (40 Horas)**
*   **Objetivo:** Implementar el sistema completo de Flipbook: backend + librería + lector interactivo con volteo de página.
*   **HU23:** Migración modelo `Book` (title, description, coverUrl/Path, educationLevel, totalPages, fileUrl/Path, uploadedById). `BooksModule`: `POST /ecosystem/books` (upload PDF multipart, reutiliza `StorageService`, bucket `books/`), `GET /ecosystem/books` (listar por nivel), `GET /ecosystem/books/:id` (URL firmada), `DELETE /ecosystem/books/:id`. Solo `editor`/`admin` suben/eliminan. Frontend: instalar `react-pdf` + `pdfjs-dist`. `BookLibrary.tsx` (grid portadas, filtro por nivel, badge "Nuevo"). `BookUploadModal.tsx` (formulario + progress bar, solo editor/admin). `FlipbookViewer.tsx` (renderizar PDF con `react-pdf`, animación volteo CSS 3D `perspective` + `rotateY`, controles prev/next/zoom/fullscreen, thumbnail sidebar). Integrar como tab "LIBRO" en vista del paralelo. Ruta `/ef/flipbook/:bookId` pantalla completa. Accesible desde vista docente y estudiante. (26h)
*   **BUFFER Sprint 9:** 14 Horas.
*   **Entregable:** Flipbook funcional para subida y lectura de libros.

### **Sprint 10: Vitalidad Dashboard + Auditoría + Producción (16 Horas)**
*   **Objetivo:** Dashboard de Vitalidad para administradores, logs de auditoría, mejoras UX y deploy a producción. Sprint reducido (2 días: Lun 30 – Mar 31).
*   **HU24 (Fase 2):** Endpoints admin: `GET /admin/vitality/overview` (resumen por institución 30d), `GET /admin/vitality/teachers` (desglose docente), `GET /admin/vitality/daily` (uso diario 7d). Protegidos `@Roles('admin')`. Frontend: página `/admin/vitalidad` con stats cards globales, tablas sortables (instituciones + docentes), gráfico barras Recharts, exportar CSV. (16h)
*   **HU25:** Backend: migración `AuditLog`, `AuditLogInterceptor` global fire-and-forget, retención 12 meses eventos / 6 meses audit. Frontend: página `/admin/audit` (tabla con filtros, paginación server-side). Mejoras UX: paginación Podio (20/página), badge "Sin datos" para estudiantes sin `dateOfBirth`, búsqueda estudiantes, tooltip email. QA: flujo completo (Docente → Estudiante → Podio → Flipbook → Vitalidad), lint 0 errores, build 0 errores, deploy Vercel + Railway/AWS, `npm run migrate:prod`. (16h)
*   **BUFFER Sprint 10:** 0 Horas (sprint corto).
*   **Entregable:** Release 3 completo y desplegado en producción.

---

## 6. Resumen de Compromiso y Buffer

| Métrica | Valor |
| :--- | :--- |
| **Horas de Desarrollo Puro** | 104 Horas |
| **Horas de QA/Despliegue** | 16 Horas |
| **Buffer de Emergencia** | 16 Horas |
| **Total Release** | **136 Horas** |
