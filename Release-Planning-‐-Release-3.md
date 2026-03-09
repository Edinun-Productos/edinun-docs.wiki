# Release Planning — Release 3: "Inteligencia Pedagógica"

> **Versión del documento:** 1.3.0  
> **Fecha de elaboración:** 09 de marzo 2026  
> **Autor:** Equipo de Tecnología EDINUN

---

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
*   **Velocidad histórica:**
    *   Release 1 = 67 SP / 3 sprints (~22 SP/sprint) en 12 días efectivos.
    *   Release 2 = 60 SP / 3 sprints (~20 SP/sprint) en 17 días efectivos.
    *   **Promedio: ~20 SP/sprint (1 semana).**

## 3. Objetivo del Release

Evolucionar la plataforma de un **sistema de gestión docente** a un **sistema de inteligencia pedagógica bidireccional**. Implementar:

1. **Portal del Estudiante** — El estudiante puede acceder a sus paralelos, ver actividades asignadas, resolverlas y consultar sus resultados. Esto completa el ciclo pedagógico que actualmente solo tiene la perspectiva del docente.
2. **Pentágono de Rendimiento** — Radar chart estilo FIFA que visualiza las 5 capacidades físicas de cada estudiante a partir de los tests existentes.
3. **Análisis de Desempeño** — Ranking de calificaciones basado en submissions de actividades teóricas (alimentado por las respuestas del Portal del Estudiante).
4. **Flipbook Digital** — Lector interactivo de libros educativos donde docentes/editores suben PDFs y cualquier usuario autenticado los lee con animación de volteo.
5. **Informe de Vitalidad** — Dashboard administrativo que mide el uso real de la plataforma por institución, docente y curso.

> [!IMPORTANT]
> **Deuda técnica identificada:** Actualmente el modelo `ActivitySubmission` existe en el schema Prisma pero **no tiene endpoints implementados** en el backend, ni existe una vista del estudiante en el frontend. El docente asigna actividades pero el estudiante no puede verlas ni responderlas. **Esto bloquea el Análisis de Desempeño (HU22)** porque no hay datos de submissions. La HU20 (Portal del Estudiante) es prerequisito para que el flujo pedagógico funcione end-to-end.

---

## 4. Conjunto de MRF (Minimum Releasable Features)

| Prioridad | ID | Título | SP | Horas Est. |
| :--- | :--- | :--- | :---: | :---: |
| **Must have** | HU20 | **Portal del Estudiante** (Dashboard + Ver Actividades + Resolver + Submissions) | 13 | 26h |
| **Must have** | HU21 | **Pentágono de Rendimiento** (Schema `axis` + Radar Chart + Ranking) | 13 | 26h |
| **Must have** | HU22 | **Análisis de Desempeño** (Calificaciones + Ranking por categoría) | 8 | 16h |
| **Must have** | HU23 | **Flipbook Digital** (Upload PDF + Lector interactivo con volteo) | 13 | 26h |
| **Must have** | HU24 | **Informe de Vitalidad** (Eventos fire-and-forget + Dashboard Admin) | 13 | 26h |
| **Should have** | HU25 | **Auditoría, UX Polish & QA** (AuditLog + mejoras Podio + refactoring + deploy) | 8 | 16h |
| | | | **TOTAL** | **68 SP / 136h** |

> [!NOTE]
> La HU20 es una **deuda técnica crítica** que debe resolverse primero. Sin ella, el sistema está incompleto — el docente asigna actividades al vacío. Además, es prerequisito directo de HU22 (Desempeño) ya que necesita submissions del estudiante.

---

## 5. Sprint Mapping (Detallado)

### **Sprint 7: Portal del Estudiante + Infraestructura de Eventos (40 Horas)**

*   **Objetivo:** Un estudiante puede iniciar sesión, ver sus paralelos con las actividades asignadas, resolverlas y enviar sus respuestas. Se inicia la captura de eventos de plataforma.

#### HU20 — Portal del Estudiante — 13 SP (26h)

**Backend (10h):**
- Nuevo endpoint: `GET /ecosystem/student/enrollments` — Listar los paralelos donde el estudiante está matriculado (con datos del curso, nombre del docente y conteo de actividades).
- Nuevo endpoint: `GET /ecosystem/student/parallels/:parallelId/activities` — Listar actividades asignadas al paralelo del estudiante, indicando cuáles ya tienen submission.
- Nuevo endpoint: `GET /ecosystem/student/activities/:activityId` — Detalle de actividad con preguntas (solo si está asignada a un paralelo del estudiante).
- Nuevo endpoint: `POST /ecosystem/student/activities/:activityId/submit` — Enviar respuestas de una actividad:
  - Recibe: `{ enrollmentId, answers: [{ questionId, answer }] }`.
  - Evalúa respuestas contra `correctAnswer` de cada `ActivityQuestion`.
  - Calcula `totalScore` y `maxScore`.
  - Crea registro en `activity_submissions`.
  - Retorna: score, detalle de respuestas correctas/incorrectas.
- Nuevo endpoint: `GET /ecosystem/student/submissions` — Historial de submissions del estudiante con scores.
- Proteger todos los endpoints con `@Roles('student')`.
- Validar que el estudiante esté efectivamente matriculado en el paralelo (anti-spoofing).

**Frontend (16h):**
- Nuevo route group: `src/app/ef/(student)/` con layout propio.
- Nueva página: `/ef/student/dashboard`:
  - Lista de paralelos del estudiante (curso, docente, avatar).
  - Badge con conteo de actividades pendientes.
- Nueva página: `/ef/student/parallel/:id`:
  - `OptionsBar` simplificada con tabs: **Actividades**, **Mis Resultados**.
  - Tab Actividades: grid de `ActivityCard` mostrando estado (pendiente/completada/score).
  - Al hacer clic: abre la actividad para resolver.
- Reutilizar `SolveActivityView.tsx` (ya existe con MC, TF, Matching, Open, InfographicSolver).
  - Conectar `onFinish` al nuevo endpoint `POST .../submit`.
  - Mostrar feedback con score al finalizar.
- Tab Mis Resultados: lista de submissions con score, fecha y categoría.
- Navbar del estudiante: nombre, avatar, botón de cerrar sesión.

#### HU24 — Informe de Vitalidad: Infraestructura (Fase 1) — 5 SP (8h)

**Backend:**
- Migración: modelo `PlatformEvent` con índices en `(userId, createdAt)`, `(institutionId, createdAt)`, `(eventType, createdAt)`.
- `EventsService` en `src/common/services/` — patrón fire-and-forget.
- Endpoint `POST /ecosystem/events/heartbeat`.
- Instrumentar servicios existentes (1 línea por operación):
  - `courses.service.ts` → `COURSE_CREATED`, `PARALLEL_CREATED`
  - `students.service.ts` → `STUDENT_CREATED`, `STUDENT_BULK_CREATED`
  - `activities.service.ts` → `ACTIVITY_ASSIGNED`, `ACTIVITY_SUBMITTED`
  - `tests.service.ts` → `TEST_RECORDED`
  - `measurements.service.ts` → `MEASUREMENT_RECORDED`
  - `auth.service.ts` → `SESSION_START`

**Frontend:**
- Hook `useSessionHeartbeat.ts`: POST cada 5 min mientras la pestaña esté activa.
- Registrar en layout principal (solo para usuarios autenticados).

**Buffer Sprint 7:** 6h.  
**Entregable:** El estudiante puede ver y resolver actividades. Los eventos de plataforma empiezan a registrarse.

---

### **Sprint 8: Pentágono de Rendimiento + Análisis de Desempeño (40 Horas)**

*   **Objetivo:** El Podio evoluciona de 1 tab (Salud) a 3 tabs: Salud + Rendimiento + Desempeño. El pentágono radar muestra fortalezas/debilidades físicas de cada estudiante.

#### HU21 — Pentágono de Rendimiento — 13 SP (26h)

**Backend (12h):**
- Migración: agregar campo `axis String?` al modelo `EfTest`.
  - Valores: `VELOCIDAD`, `FUERZA`, `RESISTENCIA`, `FLEXIBILIDAD`, `COORDINACION`.
- Data migration SQL: asignar ejes a los 12+ tests existentes:
  - Elemental: Velocidad 20m → `VELOCIDAD`, Salto Longitud → `FUERZA`, Reto 5min → `RESISTENCIA`, Lanzamiento → `COORDINACION`.
  - Media: Velocidad 30m → `VELOCIDAD`, Abdominales 30s → `FUERZA`, Sit & Reach → `FLEXIBILIDAD`, Agilidad 10x5m → `COORDINACION`.
  - Superior: Velocidad 50m/60m → `VELOCIDAD`, Push-ups + Sargent → `FUERZA`, Cooper 12min → `RESISTENCIA`.
- Actualizar seed para incluir `axis` en nuevos tests.
- Actualizar DTOs y servicio de tests para exponer `axis`.
- Nuevo endpoint: `GET /ecosystem/measurements/parallels/:id/performance-stats`.
  - Agrupar test scores por eje (`GROUP BY axis`).
  - Normalizar a 0–100 con percentil relativo al paralelo.
  - Retornar: promedio del paralelo por eje + desglose por estudiante.

**Frontend (14h):**
- Nuevo componente `PerformanceRadar.tsx`:
  - `RadarChart` de Recharts con `gridType="polygon"` (pentágono, no círculo).
  - Capa 1: promedio del paralelo (gris punteado, `fillOpacity=0.08`).
  - Capa 2: perfil individual del estudiante (azul, `fillOpacity=0.25`, dots en vértices).
  - Grilla pentagonal: niveles 25%, 50%, 75%, 100%.
- Nuevo componente `PerformanceRanking.tsx`:
  - Ranking ordenado por score promedio (#1, #2, #3...).
  - Mini pentágono a la derecha de cada nombre.
  - Click → pentágono personal vs. promedio superpuesto + tabla de desglose.
- Ejes sin datos: vértice en 0 con etiqueta _"Sin evaluación"_.
- Integrar como tab **"Análisis de Rendimiento"** en `PodioView`.

#### HU22 — Análisis de Desempeño — 8 SP (10h)

**Backend (4h):**
- Nuevo endpoint: `GET /ecosystem/measurements/parallels/:id/performance-grades`.
  - Consultar `activity_submissions` agrupadas por estudiante.
  - Calcular: promedio general, actividades completadas/pendientes, desglose por categoría.
  - Retornar: stats del paralelo + ranking de estudiantes.

**Frontend (6h):**
- Nuevo componente `PerformanceGrades.tsx`:
  - Stats cards: promedio general, tasa de completitud, total actividades asignadas.
  - Ranking por promedio de calificaciones.
  - Expandible: desglose por categoría con barras de progreso.
  - Separación: estudiantes con submissions vs. _"Sin actividades"_.
- Integrar como tab **"Análisis de Desempeño"** en `PodioView`.

**Buffer Sprint 8:** 4h.  
**Entregable:** Podio con 3 tabs completos. Las submissions del Sprint 7 alimentan el Análisis de Desempeño.

---

### **Sprint 9: Flipbook Digital Completo (40 Horas)**

*   **Objetivo:** Implementar el sistema completo de Flipbook: backend + librería + lector interactivo con volteo de página.

#### HU23 — Flipbook Digital — 13 SP (26h)

**Backend (8h):**
- Migración: modelo `Book`:
  ```prisma
  model Book {
    id             String   @id @default(uuid()) @db.Uuid
    title          String
    description    String?  @db.Text
    coverUrl       String?  @map("cover_url")
    coverPath      String?  @map("cover_path")
    educationLevel String   @map("education_level")
    totalPages     Int      @default(0) @map("total_pages")
    fileUrl        String?  @map("file_url")
    filePath       String?  @map("file_path")
    uploadedById   String   @map("uploaded_by_id") @db.Uuid
    createdAt      DateTime @default(now()) @map("created_at")
    updatedAt      DateTime @default(now()) @updatedAt @map("updated_at")

    uploadedBy     Profile  @relation(fields: [uploadedById], references: [id])
    @@map("books")
  }
  ```
- Nuevo `BooksModule`:
  - `POST /ecosystem/books` — Upload PDF multipart (reutilizar `StorageService`, bucket `books/`).
  - `GET /ecosystem/books` — Listar por `educationLevel`.
  - `GET /ecosystem/books/:id` — Detalle con URL firmada.
  - `DELETE /ecosystem/books/:id` — Eliminar libro + archivo Storage.
- Solo `editor`/`admin` pueden subir/eliminar.

**Frontend (18h):**
- Instalar `react-pdf` + `pdfjs-dist`.
- Componente `BookLibrary.tsx`:
  - Grid de portadas con título y nivel educativo.
  - Filtro por nivel (tabs).
  - Badge "Nuevo" (últimos 7 días).
- Componente `BookUploadModal.tsx`:
  - Formulario: título, descripción, nivel educativo, archivo PDF.
  - Progress bar de upload. Solo visible para `editor`/`admin`.
- Componente `FlipbookViewer.tsx`:
  - Renderizar PDF página por página con `react-pdf`.
  - Animación de volteo (CSS 3D transform: `perspective` + `rotateY`).
  - Controles: anterior/siguiente, ir a página, zoom, pantalla completa.
  - Responsive: ajuste automático al viewport.
  - Thumbnail sidebar para navegación rápida.
- Integrar en tab **"LIBRO"** de la vista del paralelo (reemplaza redirect a EdiHub).
- Ruta `/ef/flipbook/:bookId` para lectura en pantalla completa.
- Accesible tanto desde la vista del docente como del estudiante.

**Buffer Sprint 9:** 14h.  
**Entregable:** Flipbook funcional para subida y lectura de libros.

---

### **Sprint 10: Vitalidad Dashboard + Auditoría + Producción (16 Horas)**

*   **Objetivo:** Dashboard de Vitalidad para administradores, logs de auditoría, mejoras UX y deploy a producción. Sprint reducido (2 días: Lun 30 – Mar 31).

#### HU24 — Informe de Vitalidad: Dashboard Admin (Fase 2) — 8 SP (16h)

**Backend (6h):**
- Módulo admin de vitalidad:
  - `GET /admin/vitality/overview` — Resumen por institución (últimos 30 días): usuarios activos, actividades asignadas, tests registrados, mediciones, horas activas.
  - `GET /admin/vitality/teachers` — Desglose por docente.
  - `GET /admin/vitality/daily` — Uso diario (últimos 7 días).
  - Protegidos con `@Roles('admin')`.

**Frontend (10h):**
- Nueva página `/admin/vitalidad`:
  - Stats cards globales: instituciones activas, docentes activos, horas totales.
  - Tabla de instituciones con métricas (sortable).
  - Tabla de docentes con desglose.
  - Gráfico de barras: uso diario (Recharts `BarChart`).
  - Exportar a CSV.

#### HU25 — Auditoría, UX Polish & QA — 8 SP (16h)

**Backend: Auditoría (4h):**
- Migración: modelo `AuditLog`.
- `AuditLogInterceptor` como interceptor global (fire-and-forget).
- Política de retención: `platform_events` = 12 meses, `audit_logs` = 6 meses.

**Frontend: Auditoría (2h):**
- Página `/admin/audit`: tabla de logs con filtros, paginación server-side.

**Frontend: Mejoras UX (4h):**
- Paginación en lista de estudiantes del Podio (20 por página).
- Badge "Sin datos" para estudiantes sin `dateOfBirth`.
- Búsqueda de estudiantes en lista principal.
- Tooltip en email deshabilitado, `fitnessStatus` en `StudentCard`.

**QA & Producción (6h):**
- Pruebas de flujo completo:
  - Docente: Crear curso → Agregar estudiantes → Asignar actividades.
  - Estudiante: Login → Ver paralelos → Resolver actividad → Ver resultados.
  - Docente: Ver Podio (Salud + Rendimiento + Desempeño con datos reales).
  - Flipbook: Upload → Librería → Lectura → Volteo.
  - Vitalidad: verificar eventos registrados.
- Lint cleanup: 0 errores en ambos repos.
- Build: 0 errores en ambos repos.
- Deploy: Vercel (frontend) + Railway/AWS (backend).
- `npm run migrate:prod` + seeds de producción.

**Buffer Sprint 10:** 0h (sprint corto, sin buffer).  
**Entregable:** Release 3 completo y desplegado en producción.

---

## 6. Flujo Pedagógico Completo (Post-Release 3)

```
┌──────────────────────────────────────────────────────────────────────┐
│                     CICLO PEDAGÓGICO EDINUN                         │
│                                                                      │
│  EDITOR                  DOCENTE                    ESTUDIANTE       │
│  ──────                  ───────                    ──────────       │
│  Crea actividades   ──→  Asigna actividades   ──→  Ve actividades   │
│  Crea tests         ──→  Registra scores      ──→  Resuelve         │
│  Sube libros        ──→  Asigna libros        ──→  Lee flipbook     │
│                          Sube libros                                 │
│                                                                      │
│                     RESULTADOS (Podio 3 tabs)                        │
│                     ─────────────────────────                        │
│                     📊 Salud: Gauss OMS + ranking IMC               │
│                     ⬟ Rendimiento: Pentágono 5 ejes físicos         │
│                     📈 Desempeño: Calificaciones por categoría      │
│                                                                      │
│                     ADMIN                                            │
│                     ─────                                            │
│                     Dashboard de Vitalidad por institución           │
│                     Logs de Auditoría                                │
└──────────────────────────────────────────────────────────────────────┘
```

---

## 7. Cambios de Schema Consolidados

### Nuevos modelos

| Modelo | Tabla | Sprint | Propósito |
| :--- | :--- | :---: | :--- |
| `PlatformEvent` | `platform_events` | 7 | Eventos de uso para Informe de Vitalidad |
| `Book` | `books` | 9 | Libros digitales para el Flipbook |
| `AuditLog` | `audit_logs` | 10 | Logs de seguridad y trazabilidad |

### Modificaciones a modelos existentes

| Modelo | Campo nuevo | Tipo | Sprint | Propósito |
| :--- | :--- | :--- | :---: | :--- |
| `EfTest` | `axis` | `String?` | 8 | Eje del pentágono de rendimiento |
| `Profile` | `books` | `Book[]` | 9 | Relación con libros subidos |

### Modelos existentes usados (sin mods)

| Modelo | Sprint | Uso |
| :--- | :---: | :--- |
| `ActivitySubmission` | 7 | **Primera implementación real** — endpoints CRUD + evaluación automática |
| `Enrollment` | 7 | Consultar paralelos del estudiante |

> [!IMPORTANT]
> Todas las migraciones agregan campos opcionales o tablas nuevas. **Ninguna es destructiva.** `ActivitySubmission` ya existe en el schema — solo se implementan los endpoints y lógica faltantes.

---

## 8. Nuevos Endpoints (Resumen)

### Portal del Estudiante (Sprint 7)

| Método | Ruta | Rol | Propósito |
| :--- | :--- | :--- | :--- |
| GET | `/ecosystem/student/enrollments` | student | Paralelos del estudiante |
| GET | `/ecosystem/student/parallels/:id/activities` | student | Actividades asignadas |
| GET | `/ecosystem/student/activities/:id` | student | Detalle actividad con preguntas |
| POST | `/ecosystem/student/activities/:id/submit` | student | Enviar respuestas |
| GET | `/ecosystem/student/submissions` | student | Historial de submissions |

### Analítica & Pentágono (Sprint 8)

| Método | Ruta | Rol | Propósito |
| :--- | :--- | :--- | :--- |
| GET | `.../parallels/:id/performance-stats` | teacher/admin | Stats pentágono |
| GET | `.../parallels/:id/performance-grades` | teacher/admin | Stats calificaciones |

### Flipbook (Sprint 9)

| Método | Ruta | Rol | Propósito |
| :--- | :--- | :--- | :--- |
| POST | `/ecosystem/books` | editor/admin | Subir libro (PDF) |
| GET | `/ecosystem/books` | any | Listar libros por nivel |
| GET | `/ecosystem/books/:id` | any | Detalle del libro |
| DELETE | `/ecosystem/books/:id` | editor/admin | Eliminar libro |

### Admin (Sprint 10)

| Método | Ruta | Rol | Propósito |
| :--- | :--- | :--- | :--- |
| POST | `/ecosystem/events/heartbeat` | any | Heartbeat de sesión |
| GET | `/admin/vitality/overview` | admin | Resumen por institución |
| GET | `/admin/vitality/teachers` | admin | Desglose por docente |
| GET | `/admin/vitality/daily` | admin | Uso diario |
| GET | `/admin/audit` | admin | Logs de auditoría |

---

## 9. Nuevos Componentes Frontend (Resumen)

### Portal del Estudiante (Sprint 7)

| Componente | Ubicación | Propósito |
| :--- | :--- | :--- |
| `StudentDashboard.tsx` | `app/ef/(student)/dashboard/` | Dashboard de paralelos del estudiante |
| `StudentParallelView.tsx` | `app/ef/(student)/parallel/` | Vista de actividades desde el estudiante |
| `StudentActivityCard.tsx` | `modules/ecosystem/components/student/` | Card de actividad con estado (pendiente/completada/score) |
| `SubmissionResultView.tsx` | `modules/ecosystem/components/student/` | Pantalla de resultados post-submit |
| `useSessionHeartbeat.ts` | `modules/ecosystem/hooks/` | Heartbeat de sesión |

### Analítica (Sprint 8)

| Componente | Ubicación | Propósito |
| :--- | :--- | :--- |
| `PerformanceRadar.tsx` | `modules/ecosystem/components/podio/` | Radar chart pentagonal |
| `PerformanceRanking.tsx` | `modules/ecosystem/components/podio/` | Ranking con mini pentágonos |
| `PerformanceGrades.tsx` | `modules/ecosystem/components/podio/` | Ranking de calificaciones |

### Flipbook (Sprint 9)

| Componente | Ubicación | Propósito |
| :--- | :--- | :--- |
| `BookLibrary.tsx` | `modules/ecosystem/components/books/` | Grid de portadas |
| `BookUploadModal.tsx` | `modules/ecosystem/components/books/` | Formulario de upload |
| `FlipbookViewer.tsx` | `modules/ecosystem/components/books/` | Lector PDF con volteo |

### Admin (Sprint 10)

| Componente | Ubicación | Propósito |
| :--- | :--- | :--- |
| `VitalityDashboard.tsx` | `modules/admin/components/` | Dashboard de métricas |
| `AuditLogTable.tsx` | `modules/admin/components/` | Tabla de logs |

---

## 10. Dependencias Técnicas (Nuevas)

| Paquete | Versión | Propósito | Repo |
| :--- | :--- | :--- | :--- |
| `react-pdf` | `^9.x` | Renderizar PDFs página por página | Frontend |
| `pdfjs-dist` | `^4.x` | Worker de PDF.js (peer dep) | Frontend |
| `recharts` | *(ya instalado)* | RadarChart pentagonal, BarChart vitalidad | Frontend |

---

## 11. Decisiones Técnicas Clave

### Portal del Estudiante

| # | Decisión | Opción elegida | Justificación |
| :--- | :--- | :--- | :--- |
| 1 | Evaluación de respuestas | **Server-side** (backend evalúa contra `correctAnswer`) | Evita trampa, el frontend no conoce las respuestas correctas hasta después del submit |
| 2 | Re-intentos | **1 solo intento por actividad** (para MVP) | Simplifica la lógica; se puede ampliar después |
| 3 | Reutilización de `SolveActivityView` | **Sí, conectando `onFinish` al endpoint de submit** | Ya soporta MC, TF, Matching, Open + Infografías |
| 4 | Namespace de rutas | **`/ecosystem/student/*`** separado del teacher | Evita conflictos de permisos, auth clara por rol |

### Pentágono de Rendimiento

| # | Decisión | Opción elegida | Justificación |
| :--- | :--- | :--- | :--- |
| 1 | Normalización de scores | **Percentil relativo al paralelo** | No requiere baremos predefinidos |
| 2 | Ejes sin test asignado | **Mostrar 0 con "Sin evaluación"** | Motiva al docente a completar |
| 3 | Múltiples intentos | **Usar el mejor (MAX)** | Incentiva mejora |
| 4 | Almacenamiento del eje | **Campo `axis` en `EfTest`** | Extensible para tests custom |

### Flipbook Digital

| # | Decisión | Opción elegida | Justificación |
| :--- | :--- | :--- | :--- |
| 1 | Formato de entrada | **PDF** | Universal |
| 2 | Renderizado | **`react-pdf` client-side** | Sin costo server |
| 3 | Storage | **Supabase Storage (bucket `books/`)** | Reutiliza infra |
| 4 | Acceso | **Lectura: autenticado. Subida: editor/admin** | Seguro |

### Informe de Vitalidad

| # | Decisión | Opción elegida | Justificación |
| :--- | :--- | :--- | :--- |
| 1 | Almacenamiento | **Misma BD Supabase Pro** | $0 extra |
| 2 | Patrón | **Fire-and-forget** | 0 impacto en performance |
| 3 | Heartbeat | **POST cada 5 min** | Granularidad suficiente |
| 4 | Retención | **12 meses (eventos), 6 meses (audit)** | Balance |

---

## 12. Riesgos y Mitigaciones

| Riesgo | Probabilidad | Impacto | Mitigación |
| :--- | :--- | :--- | :--- |
| Evaluación server-side de respuestas con edge cases | Media | Alto | Tests unitarios para cada tipo de pregunta (MC, TF, Matching, Open) |
| `react-pdf` bundle size grande (~500KB) | Media | Medio | Lazy loading + code splitting |
| PDFs muy grandes (>50MB) | Baja | Alto | Límite 50MB en backend |
| Estudiante accede a actividad de otro paralelo | Media | Alto | Validación de enrollment en cada endpoint student |
| Sprint 7 ambicioso (Portal + Eventos) | Media | Medio | Portal es prioridad; Eventos se reduce a solo migración + EventsService si hay presión |

---

## 13. Resumen de Compromiso y Buffer

| Métrica | Valor |
| :--- | :--- |
| **Horas de Desarrollo Puro** | 104 Horas |
| **Horas de QA/Despliegue** | 16 Horas |
| **Buffer de Emergencia** | 16 Horas |
| **Total Release** | **136 Horas** |
| **Story Points comprometidos** | **68 SP** |
| **SP de reserva (buffer)** | 0 SP |

---

## 14. Definition of Done (Release-level)

- [ ] Todas las migraciones aplicadas en producción sin errores.
- [ ] `npm run build` = 0 errores en ambos repos.
- [ ] `npm run lint` = 0 errores, 0 warnings en ambos repos.
- [ ] **Portal del Estudiante:** login → ver paralelos → resolver actividad → ver resultados.
- [ ] **Pentágono de Rendimiento** funcional en el Podio (tab "Análisis de Rendimiento").
- [ ] **Análisis de Desempeño** funcional en el Podio (tab "Análisis de Desempeño") con datos de submissions reales.
- [ ] **Flipbook:** un editor puede subir un PDF y cualquier usuario autenticado puede leerlo con volteo.
- [ ] **Dashboard de Vitalidad** muestra métricas reales por institución y docente.
- [ ] **Logs de auditoría** registrándose automáticamente.
- [ ] Responsive verificado en móvil, tablet, desktop.
- [ ] Todos los Issues cerrados en GitHub.
- [ ] PR `develop → main` aprobado y mergeado.

---

*Documento propiedad del equipo de tecnología de EDINUN.*
