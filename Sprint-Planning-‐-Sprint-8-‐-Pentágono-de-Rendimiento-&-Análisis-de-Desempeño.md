**Fecha:** 16/03/2026
**Sprint:** 8 de 10 (Release 3/3)

---

## 1. Sprint Goal

> **"Pentágono de Rendimiento & Análisis de Desempeño"**: Evolucionar el Podio de 1 tab (Salud) a 3 tabs: Salud + Rendimiento + Desempeño. Implementar el campo `axis` en el modelo `EfTest` con selector de eje en el editor, el endpoint de stats por eje con normalización percentil, el componente `PerformanceRadar.tsx` (radar chart pentagonal con Recharts), el ranking con mini pentágonos y el análisis de desempeño basado en submissions del estudiante con calificaciones agrupadas por categoría.

## 2. Detalles del Sprint

* **Fecha Inicio:** Lunes, 16 de marzo 2026
* **Fecha Fin:** Viernes, 20 de marzo 2026
* **Duración:** 5 días laborables

## 3. Capacidad del Equipo (Single Dev)

| Rol | Disponibilidad | Horas Efectivas/Día | Total Horas Sprint |
| :--- | :--- | :--- | :--- |
| **Fullstack Dev** | 5 Días (Lun–Vie) | 8.0 Horas | **40 Horas** |

---

## 4. Sprint Backlog (Selección)

Se han seleccionado las historias **HU21** y **HU22** para cumplir con el objetivo de "Pentágono de Rendimiento & Análisis de Desempeño".

### Estado de arrastre del Sprint 7

El Sprint 7 implementó el Portal del Estudiante (HU20) con los 3 flujos de onboarding, dashboard de paralelos, resolución de actividades con evaluación server-side y submissions, así como la Fase 1 de la infraestructura de eventos de plataforma (HU24 Fase 1: modelo `PlatformEvent`, `EventsService` fire-and-forget, heartbeat de sesión e instrumentación de servicios existentes). No hay arrastre de tareas. Este sprint continúa el **Release 3: "Inteligencia Pedagógica"** y es el segundo de cuatro sprints.

> [!IMPORTANT]
> **Dependencia directa del Sprint 7:** Las `activity_submissions` creadas por los estudiantes en el Sprint 7 (HU20) son el input directo para la HU22 (Análisis de Desempeño). El Podio actualmente solo tiene la tab "Salud" (mediciones antropométricas y tests de condición física). Este sprint añade las tabs "Rendimiento" y "Desempeño", completando la visión analítica tridimensional del estudiante.

---

### Nro. HU21 — Pentágono de Rendimiento (Schema `axis` + Selector Editor + Radar Chart + Ranking)

| Sección | Descripción |
| :--- | :--- |
| **Estimación** | 13 SP |
| **Prioridad** | Must Have |
| **Historia de Usuario** | Como docente, quiero visualizar un pentágono radar con las 5 capacidades físicas (Velocidad, Fuerza, Resistencia, Flexibilidad, Coordinación) de cada estudiante basado en los resultados de los tests, y poder asignar el eje de habilidad correspondiente al crear o editar un test, para identificar fortalezas y debilidades de mis estudiantes de forma visual e intuitiva. |

#### Ejes del Pentágono de Rendimiento

> [!IMPORTANT]
> Cada test de condición física se asocia a **exactamente uno** de los 5 ejes. El editor selecciona el eje al crear/editar el test. Los 12+ tests existentes deben recibir su eje vía data migration.

| # | Eje | Icono Sugerido | Ejemplos de Tests |
| :---: | :--- | :--- | :--- |
| 1 | **VELOCIDAD** | ⚡ | Carrera 20m, Sprint 40m |
| 2 | **FUERZA** | 💪 | Lanzamiento balón, Salto largo |
| 3 | **RESISTENCIA** | 🫀 | Test de Cooper, Carrera 1000m |
| 4 | **FLEXIBILIDAD** | 🤸 | Sit and Reach, Flexión de tronco |
| 5 | **COORDINACION** | 🎯 | Carrera de obstáculos, Test de agilidad |

#### Criterios de aceptación HU-21

| Escenario | Descripción |
| :--- | :--- |
| **Migración del campo `axis`** | **Dado** que se ejecuta la migración <br> **cuando** se inspecciona el modelo `EfTest` <br> **entonces** existe un campo `axis` de tipo `String?` con valores permitidos: `VELOCIDAD`, `FUERZA`, `RESISTENCIA`, `FLEXIBILIDAD`, `COORDINACION`. Los 12+ tests existentes por nivel tienen su eje asignado automáticamente vía data migration SQL. |
| **Selector de Eje en el Editor** | **Dado** que un editor crea o edita un test de condición física <br> **cuando** completa el formulario del test <br> **entonces** se muestra un `<Select>` con las 5 opciones de eje (con icono y color), y la selección se persiste en el campo `axis` del test. En la lista de tests se muestra un badge de color indicando el eje asignado. |
| **Endpoint de Performance Stats** | **Dado** que un docente accede a la tab "Análisis de Rendimiento" de un paralelo <br> **cuando** se carga la vista <br> **entonces** el frontend consume `GET .../parallels/:id/performance-stats` que retorna: para cada estudiante, los scores agrupados por eje (GROUP BY axis), normalizados a percentil (0–100), y el promedio del paralelo por eje como capa de referencia. |
| **Radar Chart Pentagonal** | **Dado** que el docente selecciona un estudiante en la tab de Rendimiento <br> **cuando** se renderiza el gráfico <br> **entonces** se muestra un `RadarChart` pentagonal (Recharts) con dos capas superpuestas: (1) la capa del estudiante seleccionado (color primario, opacidad 0.6), (2) la capa del promedio del paralelo (color gris, opacidad 0.3). Los 5 vértices corresponden a los ejes con sus iconos. Se muestra tooltip con el valor al hacer hover. |
| **Performance Ranking** | **Dado** que el docente accede al ranking de rendimiento <br> **cuando** se carga la lista <br> **entonces** se muestra un ranking de estudiantes ordenado por score compuesto (promedio de los 5 ejes), donde cada fila incluye: posición, avatar, nombre, mini pentágono (sparkline radar), y score compuesto. Click en un estudiante lo selecciona para ver su pentágono completo. |
| **Tab en PodioView** | **Dado** que el docente accede al Podio de un paralelo <br> **cuando** la vista se carga <br> **entonces** se muestran 3 tabs: "Salud" (existente), "Rendimiento" (nueva — HU21), y "Desempeño" (nueva — HU22). La tab activa por defecto sigue siendo "Salud". |

#### Tareas HU21

| No. | Tarea | Effort-Hours |
| :--- | :--- | :--- |
| 1 | Backend: Migración — Campo `axis String?` en modelo `EfTest` (Prisma). Valores válidos: `VELOCIDAD`, `FUERZA`, `RESISTENCIA`, `FLEXIBILIDAD`, `COORDINACION`. Data migration SQL para asignar ejes a los 12+ tests existentes por nivel educativo. | 1.5H |
| 2 | Backend: Actualizar `CreateTestDto` y `UpdateTestDto` — Añadir campo `axis` con `@IsOptional()`, `@IsIn([...])`. Actualizar `tests.service.ts` para persistir el eje al crear/editar. Retornar `axis` en los endpoints de listado y detalle de tests. | 1.5H |
| 3 | Backend: Endpoint `GET /ecosystem/parallels/:id/performance-stats` — Query: obtener todas las mediciones de tests del paralelo, agrupar por `(studentId, axis)`, calcular promedio de scores por eje por estudiante. Normalizar a percentil (0–100) usando la distribución del paralelo. Calcular promedio del paralelo por eje como referencia. Retornar `{ students: [{ studentId, name, avatar, axes: { VELOCIDAD: n, ... }, compositeScore }], parallelAverage: { VELOCIDAD: n, ... } }`. | 3.0H |
| 4 | Backend: Validación de `axis` — Añadir enum/constante `PERFORMANCE_AXES` en `src/common/constants/`. Validar que el campo `axis` solo acepte valores del enum. Test unitario para el endpoint de performance-stats. | 1.0H |
| 5 | Frontend: `TestFormAxisSelect.tsx` — Componente `<Select>` con las 5 opciones de eje, cada una con icono representativo y código de color. Integrar en el formulario de creación/edición de tests existente. Badge de color del eje en la lista de tests (`TestCard`). | 2.0H |
| 6 | Frontend: `PerformanceRadar.tsx` — Componente con Recharts `RadarChart` pentagonal. Props: `studentData` (5 valores), `parallelAverage` (5 valores). Dos capas (`Radar`): estudiante (color primario, fillOpacity 0.6) y paralelo (gris, fillOpacity 0.3). Labels con iconos en los vértices. Tooltip interactivo. Responsive para mobile (escala con contenedor). | 3.5H |
| 7 | Frontend: `PerformanceRanking.tsx` — Lista/tabla de estudiantes rankeados por `compositeScore`. Cada fila: posición (#1, #2...), avatar, nombre, mini pentágono (Recharts radar sin labels, 48×48px), score compuesto con barra de progreso. Click selecciona al estudiante y actualiza el `PerformanceRadar` principal. Highlight visual del estudiante seleccionado. | 3.0H |
| 8 | Frontend: Tab "Análisis de Rendimiento" en `PodioView` — Integrar `PerformanceRadar` + `PerformanceRanking` como nueva tab en la vista existente del Podio. Fetch de datos desde el endpoint de performance-stats. Loading skeleton para el radar chart. Empty state si no hay datos suficientes. Actualizar la navegación de tabs existente de 1 tab a 3 tabs. | 2.5H |
| 9 | Frontend: Responsive y UX polish — Adaptar el radar chart y ranking para mobile (stack vertical radar arriba + ranking abajo). Animaciones de entrada del radar (fade in con scale). Transición suave entre tabs del Podio. Colores consistentes con el design system existente. | 2.0H |
| **Total** | | **20.0H** |

---

### Nro. HU22 — Análisis de Desempeño (Calificaciones + Ranking por Categoría)

| Sección | Descripción |
| :--- | :--- |
| **Estimación** | 8 SP |
| **Prioridad** | Must Have |
| **Historia de Usuario** | Como docente, quiero ver un análisis de desempeño con las calificaciones de mis estudiantes basadas en las actividades completadas (submissions), agrupadas por categoría, con ranking y barras de progreso, para evaluar el rendimiento académico de cada estudiante en el módulo de Educación Física. |

#### Criterios de aceptación HU-22

| Escenario | Descripción |
| :--- | :--- |
| **Endpoint de Calificaciones** | **Dado** que un docente accede a la tab "Análisis de Desempeño" de un paralelo <br> **cuando** se carga la vista <br> **entonces** el frontend consume `GET .../parallels/:id/performance-grades` que retorna: para cada estudiante, las submissions agrupadas por categoría de actividad, con promedio general, promedio por categoría, y conteo de actividades completadas vs totales. |
| **Stats Cards** | **Dado** que el docente ve la tab de Desempeño <br> **cuando** se carga la vista <br> **entonces** se muestran cards de estadísticas generales del paralelo: promedio general, tasa de completitud (actividades completadas / asignadas × 100), mejor estudiante, categoría más fuerte y categoría más débil. |
| **Ranking de Desempeño** | **Dado** que el docente ve el ranking <br> **cuando** la lista se carga <br> **entonces** se muestra un ranking de estudiantes ordenado por promedio general, donde cada fila incluye: posición, avatar, nombre, promedio general (badge de color según rango: verde ≥80%, amarillo ≥60%, rojo <60%), barras de progreso por categoría desplegables al hacer click. |
| **Desglose por Categoría** | **Dado** que el docente hace click en un estudiante del ranking <br> **cuando** se despliega el detalle <br> **entonces** se muestran barras de progreso horizontales para cada categoría de actividad (MC, TF, Matching, Open, Infográfica), indicando: promedio de la categoría, número de submissions en esa categoría, y comparativa con el promedio del paralelo para esa categoría. |
| **Empty States** | **Dado** que no hay submissions en el paralelo <br> **cuando** el docente accede a la tab de Desempeño <br> **entonces** se muestra un empty state informativo indicando que los estudiantes aún no han completado actividades, con un CTA para verificar que hay actividades asignadas. |

#### Tareas HU22

| No. | Tarea | Effort-Hours |
| :--- | :--- | :--- |
| 1 | Backend: Endpoint `GET /ecosystem/parallels/:id/performance-grades` — Query: obtener todas las `activity_submissions` del paralelo, JOIN con `activities` para obtener categoría. Agrupar por `(studentId, category)`. Calcular: promedio general por estudiante, promedio por categoría, conteo completadas vs asignadas. Retornar `{ stats: { avgGrade, completionRate, bestStudent, strongestCategory, weakestCategory }, students: [{ studentId, name, avatar, avgGrade, completedCount, totalCount, categories: { MC: { avg, count }, ... } }] }`. | 3.0H |
| 2 | Backend: Validación y edge cases — Manejar caso sin submissions (retornar stats vacías). Manejar caso de estudiantes sin submissions (incluirlos con score 0). Proteger con `@Roles('teacher', 'editor', 'admin')`. Test unitario para el endpoint. | 1.0H |
| 3 | Frontend: `PerformanceGrades.tsx` — Componente principal de la tab. Stats cards superiores: promedio general (gauge circular), tasa de completitud (barra porcentual), mejor estudiante (avatar + nombre), categoría más fuerte/débil (badge con icono). Diseño responsive (2×2 grid en desktop, stack en mobile). | 2.5H |
| 4 | Frontend: `GradesRanking.tsx` — Ranking de estudiantes por promedio general. Cada fila: posición, avatar, nombre, badge de promedio (verde/amarillo/rojo), barra de progreso general. Al hacer click: se despliegan barras de progreso por categoría con comparativa vs promedio del paralelo (línea punteada vertical como referencia). Animación expand/collapse suave. | 3.0H |
| 5 | Frontend: Tab "Análisis de Desempeño" en `PodioView` — Integrar `PerformanceGrades` + `GradesRanking` como tercera tab. Fetch de datos desde el nuevo endpoint. Loading skeleton. Empty state con ilustración y CTA. Consistencia visual con las otras 2 tabs. | 2.0H |
| 6 | Frontend: Responsive y animaciones — Adaptar todas las cards y ranking para mobile. Animaciones de entrada de stats cards (stagger fade-in). Barras de progreso con animación de llenado. Transiciones suaves en expand/collapse del detalle por categoría. | 0.5H |
| **Total** | | **12.0H** |

---

## 5. Resumen y Compromiso

| Historia de Usuario | Título | Story Points | Horas Estimadas |
| :--- | :--- | :--- | :--- |
| HU21 | Pentágono de Rendimiento — Schema `axis` + Selector Editor + Radar Chart + Ranking | 13 SP | 20.0 H |
| HU22 | Análisis de Desempeño — Calificaciones + Ranking por Categoría | 8 SP | 12.0 H |
| **Total Sprint** | | **21 SP** | **32.0 H** |

> **Análisis de Viabilidad:**
> * **Capacidad Disponible:** 40 Horas (5 días laborables).
> * **Trabajo Estimado:** 32.0 Horas.
> * **Holgura:** ~8.0 Horas (20%).
>
> El equipo se compromete a entregar estos 21 Puntos de Historia. El margen de 8.0 horas (20%) proporciona un buffer saludable para refinamientos visuales del radar chart y ajustes de responsive. La **HU21 es la pieza central del sprint** y la de mayor complejidad técnica: la normalización a percentil requiere cálculos estadísticos (posición relativa del score dentro de la distribución del paralelo), el radar chart pentagonal con dos capas necesita configuración cuidadosa de Recharts, y los mini pentágonos en el ranking son un componente derivado de `PerformanceRadar` optimizado para renderizado a 48×48px. Sin embargo, el riesgo se mitiga porque: (1) Recharts ya está instalado como dependencia del proyecto (usado en charts existentes del Podio); (2) la estructura de tabs del `PodioView` soporta extensión natural — solo se añaden tabs al array existente; (3) el modelo de mediciones y tests ya existe completo en el backend. La **HU22** depende directamente de las `activity_submissions` del Sprint 7 (HU20) y es de complejidad moderada: un endpoint de agregación SQL y componentes de visualización que siguen el mismo patrón de ranking ya establecido en el Podio (Salud). El mayor riesgo es la integración visual de 3 tabs coherentes en una sola vista — se recomienda dedicar tiempo del buffer al polish de transiciones y responsive.
