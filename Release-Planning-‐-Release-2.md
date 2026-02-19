## 1. Calendario del Release (3 Sprints)
*   **Fecha inicio:** Jueves, 19 de febrero 2026
*   **Fecha fin:** Viernes, 13 de marzo 2026
*   **Capacidad Total de Tiempo:** 144 Horas (18 días × 8h).
*   **Buffer de Seguridad:** 24 Horas (aprox. 3 días).
*   **Tiempo Efectivo de Desarrollo:** 120 Horas.

| Sprint | Fechas | Días Lab. | Horas Totales |
| :--- | :--- | :---: | :---: |
| **Sprint 4** | Feb 19 (Jue) - Feb 27 (Vie) | 7 | 56h |
| **Sprint 5** | Mar 02 (Lun) - Mar 06 (Vie) | 5 | 40h |
| **Sprint 6** | Mar 09 (Lun) - Mar 13 (Vie) | 5 | 40h |

## 2. Rango de Velocidad (Single Dev)
*   **Capacidad del Release:** 60 Story Points (SP).
*   **Ratio:** 1 SP ≈ 2 horas de trabajo concentrado.

## 3. Objetivo del Release
Habilitar la **"Gestión Interna de Cursos"**. Implementar las vistas internas de un curso/paralelo del módulo EF: gestión de estudiantes con matrícula cross-módulo, actividades educativas propias (opción múltiple, emparejar), tests de evaluación física con cronómetro en tiempo real, y un ranking de rendimiento con curva de distribución.

## 4. Conjunto de MRF (Minimum Releasable Features)

| Prioridad | ID | Título | SP | Horas Est. |
| :--- | :--- | :--- | :---: | :---: |
| **Must have** | HU13 | **Gestión de Estudiantes** (CRUD + Cuenta Cross-Módulo) | 13 | 26h |
| **Must have** | HU14 | Compartir Código de Invitación (QR + Link) | 5 | 10h |
| **Must have** | HU15 | **Actividades Educativas** MVP (Opción Múltiple + Relacionar) | 13 | 26h |
| **Must have** | HU16 | **Tests Físicos EF** (Carrusel Ejercicios + Cronómetro + Scoring) | 13 | 26h |
| **Must have** | HU17 | Podio / Rankings con Curva de Campana | 8 | 16h |
| **Should have** | HU18 | Carga Masiva de Estudiantes (Excel) + Plantilla | 5 | 10h |
| **Should have** | HU19 | Navegación Curso → Paralelo + Tab LIBRO (Redirect EdiHub) | 3 | 6h |

---

## 5. Sprint Mapping (Detallado)

### **Sprint 4: Matrícula & Enrollment (56 Horas)**
*   **Objetivo:** Un docente puede navegar a un paralelo, gestionar estudiantes (CRUD + carga masiva) y compartir el código de invitación.
*   **HU19:** Navegación CourseCard → vista interna del paralelo. Ruta `/ef/courses/[courseId]/parallels/[parallelId]` con OptionsBar. Tab LIBRO = redirect a EdiHub. (6h)
*   **HU13:** Endpoints de enrollment extendido. Al registrar: crear `Profile` cross-módulo (nombre, apellido, correo) + perfil EF (peso, altura, estado físico). CRUD completo con generación automática de credenciales. Frontend: lista de estudiantes, modal agregar individual, editar y eliminar. (26h)
*   **HU14:** Sub-vista Compartir con QR generado desde inviteCode (`qrcode.react`). Enlace copiable. Web Share API con fallback. (10h)
*   **HU18:** Endpoint upload Excel con validación de columnas (nombre, apellido, correo, peso, altura). Bulk create con transacción. Botón descargar plantilla .xlsx pre-formateada. (10h)
*   **BUFFER Sprint 4:** 4 Horas.
*   **Entregable:** Gestión completa de estudiantes dentro de un paralelo.

### **Sprint 5: Actividades & Tests (40 Horas)**
*   **Objetivo:** Un docente puede ver actividades educativas categorizadas y ejecutar la primera parte de los tests físicos.
*   **HU15:** Modelos `Activity` y `ActivityQuestion`. Tipos: opción múltiple y emparejar. Categorías: Conocimiento, Vida Saludable, Prácticas Deportivas. Seed de actividades EDINUN por nivel. Frontend: grid por categoría, resolver actividad, crear nueva (docente). Filtrado por nivel educativo. (26h)
*   **HU16 (parte 1):** Modelos `EfTest`, `TestExercise`, `TestScore`. Endpoints CRUD. Frontend: carrusel de ejercicios con cards (ilustración, nombre, instrucciones desplegables, último resultado, objetivo, botón "comenzar"). (12h)
*   **BUFFER Sprint 5:** 2 Horas.
*   **Entregable:** Tab ACTIVIDADES funcional. Tab TESTS: carrusel de ejercicios.

### **Sprint 6: Cronómetro, Podio & Pulido (40 Horas)**
*   **Objetivo:** Completar la ejecución de tests con cronómetro, implementar el Podio con ranking y pulir la experiencia.
*   **HU16 (parte 2):** Vista ejecución al presionar "comenzar": lista de alumnos seleccionable + cronómetro de alta precisión. Flujo: seleccionar alumno → start → stop → guardar score → actualizar último resultado. (14h)
*   **HU17:** Endpoint agregación de scores. Frontend: gráfico curva de campana (Recharts), lista ranking con puntajes editables. (16h)
*   **QA & Fixes:** Pruebas de flujo completo (Navegación → Estudiantes → Actividades → Tests → Podio). (6h)
*   **Producción:** Build optimization, deploy Vercel + AWS. (4h)

---

## 6. Resumen de Compromiso y Buffer

| Métrica | Valor |
| :--- | :--- |
| **Horas de Desarrollo Puro** | 120 Horas |
| **Horas de QA/Despliegue** | 10 Horas |
| **Buffer de Emergencia** | 14 Horas |
| **Total Release** | **144 Horas** |
