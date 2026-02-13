**Fecha:** 19/02/2026
**Sprint:** 3 de 3 (Release 1)

---

## 1. Sprint Goal

> **"Integración Vertical EF & Go-Live"**: Implementar el MVP funcional del **Módulo de Educación Física** (Gestión de Cursos y Horarios según diseño) y ejecutar el despliegue final en producción, asegurando la navegación fluida entre el Hub Central y este nuevo módulo interno.

## 2. Detalles del Sprint

*   **Fecha Inicio:** Miércoles, 18 de febrero 2026
*   **Fecha Fin:** Viernes, 27 de febrero 2026
*   **Duración:** 7 días hábiles (Es tu sprint más largo, úsalo bien).

## 3. Capacidad del Equipo

| Rol | Disponibilidad | Horas Efectivas/Día | Total Horas Sprint |
| :--- | :--- | :--- | :--- |
| **Fullstack Dev** | 7 Días | 8.0 Horas | **56 Horas** |

---

## 4. Estrategia de Cambio (Trade-offs)

Para meter el módulo de EF (aprox. 20-24h) en este sprint, debemos sacrificar lo "bonito" por lo "funcional":
1.  **Reducido:** HU08 (Pulido UI/Temas) pasa a ser *Nice to have*. Usaremos estilos base limpios sin obsesionarnos con el "pixel perfect" o modo oscuro avanzado.
2.  **Reducido:** HU09 (Tooltips complejos) se elimina. El feedback será nativo del navegador o alertas simples.
3.  **Priorizado:** La HU05 (Redirecciones) se simplifica al máximo.

---

## 5. Sprint Backlog (Actualizado con Módulo EF)

### Nro. HU10 (NUEVA) Título: Módulo EF - Dashboard Docente (Cursos)

| Sección | Descripción |
| :--- | :--- |
| **Estimación** | 8 SP |
| **Prioridad** | **Critical / Must Have** |
| **Referencia** | *Basado en Captura 1 (Cards oscuras)* |
| **Historia** | Como docente de EF, quiero ver mis cursos asignados (ej: 2 EGB A, B, C) en tarjetas, para seleccionar con cuál voy a trabajar. |

#### Tareas HU10
| No. | Tarea | Horas Est. |
| :--- | :--- | :--- |
| 1 | **DB Schema:** Crear tablas `ef_courses` (id, name, icon) y relación con `users` (docentes). | 2.5H |
| 2 | **API/Service:** Endpoint `GET /api/ef/courses` filtrado por usuario logueado. | 2.0H |
| 3 | **UI Component:** Crear `CourseCard` (Variante oscura según diseño) y Grid de cursos. | 3.5H |
| 4 | **Navegación:** Crear ruta `/ef/dashboard` y enlazarla desde el Hub Principal. | 1.0H |
| **Total** | | **9.0H** |

---

### Nro. HU11 (NUEVA) Título: Módulo EF - Visualización de Horario

| Sección | Descripción |
| :--- | :--- |
| **Estimación** | 8 SP |
| **Prioridad** | **Critical / Must Have** |
| **Referencia** | *Basado en Captura 2 (Tabla Semanal)* |
| **Historia** | Como usuario, quiero ver el horario de clases en una estructura de calendario semanal (Lunes a Viernes), para saber qué grupo toca. |

#### Tareas HU11
| No. | Tarea | Horas Est. |
| :--- | :--- | :--- |
| 1 | **DB Schema:** Tabla `ef_schedules` (day, time_slot, course_id, subject). | 2.0H |
| 2 | **UI Layout:** Maquetar la tabla/Grid responsiva (Columnas: Días, Filas: Bloques). | 4.0H |
| 3 | **Lógica Frontend:** Renderizar las "chips" de cursos (ej: "2do EGB B") dentro de las celdas correspondientes. | 3.0H |
| 4 | **Header Módulo:** Implementar el header "Vamos Allá, [Nombre]" específico de esta sección. | 1.5H |
| **Total** | | **10.5H** |

---

### Nro. HU05 (Simplificada) Título: Conectividad Externa (Links)

| Sección | Descripción |
| :--- | :--- |
| **Estimación** | 3 SP |
| **Prioridad** | High |
| **Historia** | Como usuario, al hacer click en Blink/Sice/EdiHub, quiero ser redirigido a la plataforma externa en una nueva pestaña. |

#### Tareas HU05
| No. | Tarea | Horas Est. |
| :--- | :--- | :--- |
| 1 | Crear utilitario `handleExternalRedirect(url)` que valide si el usuario tiene permiso antes de abrir `window.open`. | 2.0H |
| 2 | Asignar URLs reales de producción a las Cards del Hub principal. | 1.0H |
| **Total** | | **3.0H** |

---

### Nro. HU12 (Critica) Título: Despliegue y Sanidad (QA)

| Sección | Descripción |
| :--- | :--- |
| **Estimación** | 8 SP |
| **Prioridad** | Must Have |
| **Objetivo** | Poner todo en producción y asegurar que no explote. |

#### Tareas HU12
| No. | Tarea | Horas Est. |
| :--- | :--- | :--- |
| 1 | **Variables de Entorno:** Configurar Secrets en Vercel/AWS (Supabase Keys, URLs). | 2.0H |
| 2 | **Build Optimization:** Asegurar que el `build` de Next.js pase sin errores (fix types). | 3.0H |
| 3 | **Smoke Testing:** Recorrido completo: Login -> Hub -> Entrar a EF -> Ver Horario -> Volver -> Salir. | 4.0H |
| 4 | **DNS/Dominio:** Apuntar dominio final. | 1.0H |
| **Total** | | **10.0H** |

---

## 6. Resumen y Compromiso Sprint 3

| Historia / Tarea | Puntos (SP) | Horas Estimadas |
| :--- | :--- | :--- |
| **HU10: Módulo EF - Cursos** | 8 SP | 9.0 H |
| **HU11: Módulo EF - Horario** | 8 SP | 10.5 H |
| **HU05: Redirección Externa** | 3 SP | 3.0 H |
| **HU12: Despliegue & QA** | 8 SP | 10.0 H |
| **Gestión/Reuniones/Imprevistos** | - | 5.0 H |
| **TOTAL COMPROMETIDO** | **27 SP** | **37.5 H** |

### Análisis de Viabilidad Final

*   **Capacidad Total:** 56 Horas.
*   **Trabajo Comprometido:** 37.5 Horas.
*   **Buffer Disponible:** **18.5 Horas** (Aprox. 2 días y medio).