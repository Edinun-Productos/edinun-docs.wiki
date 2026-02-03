## 1. Calendario del Release (3 Sprints)
*   **Fecha inicio:** Martes, 03 de febrero 2026
*   **Fecha fin:** Viernes, 27 de febrero 2026
*   **Capacidad Total de Tiempo:** 152 Horas (19 días x 8h).
*   **Buffer de Seguridad:** 32 Horas (aprox. 4 días).
*   **Tiempo Efectivo de Desarrollo:** 120 Horas.

| Sprint | Fechas | Días Lab. | Horas Totales |
| :--- | :--- | :---: | :---: |
| **Sprint 1** | Feb 03 (Mar) - Feb 10 (Mar) | 6 | 48h |
| **Sprint 2** | Feb 11 (Mié) - Feb 18 (Mié) | 6 | 48h |
| **Sprint 3** | Feb 19 (Jue) - Feb 27 (Vie) | 7 | 56h |

## 2. Rango de Velocidad (Single Dev)
*   **Capacidad del Release:** 60 Story Points (SP).
*   **Ratio:** 1 SP ≈ 2 horas de trabajo concentrado.

## 3. Objetivo del Release
Habilitar la **"Vitrina Educativa Centralizada"**. Implementar el Hub de acceso que permita visualizar todos los nodos (Blink, EdiHub, Sice y EF/Internos) en modo invitado, y habilitar el registro diferenciado (Docente con código institucional / Estudiante libre).

## 4. Conjunto de MRF (Minimum Releasable Features)

| Prioridad | ID | Título | SP | Horas Est. |
| :--- | :--- | :--- | :---: | :---: |
| **Must have** | HU01 | Infraestructura & DB (Instituciones/Códigos/Perfiles) | 13 | 26h |
| **Must have** | HU02 | **Registro Diferenciado** (Validación Cód. Inst.) | 13 | 26h |
| **Must have** | HU03 | Dashboard Hub "Vitrina" (Layout & Sidebar) | 8 | 16h |
| **Must have** | HU04 | Cards de Servicios (Los 4 nodos principales) | 5 | 10h |
| **Must have** | HU07 | **Lógica de Invitado** (Bloqueo de interacción interna) | 5 | 10h |
| **Must have** | HU05 | Redirección Segura a Externos (Blink/Sice) | 5 | 10h |
| **Will have** | HU06 | Perfil de Usuario & Gestión de Sesión | 5 | 10h |
| **Might have** | HU08 | Pulido UI & Modo Oscuro/Claro | 3 | 6h |
| **Might have** | HU09 | Feedback de "Módulo Bloqueado" (Tooltips) | 3 | 6h |

---

## 5. Sprint Mapping (Detallado)

### **Sprint 1: Identidad & Seguridad (48 Horas)**
*   **Objetivo:** El sistema debe ser capaz de validar instituciones y registrar usuarios por roles.
*   **HU01:** Setup de Next.js + Supabase. Creación de tabla `institutions` con carga de códigos de registro EDINUN. (26h)
*   **HU02:** Pantalla de Registro. Lógica: Si es Docente -> Pedir y validar `registry_code`. Si es Estudiante -> Registro directo. (22h)
*   **Entregable:** Base de datos conectada y sistema de registro/login validado.

### **Sprint 2: El Hub "Vitrina" (48 Horas)**
*   **Objetivo:** Construir la interfaz que el usuario verá nada más entrar (logueado o como invitado).
*   **HU03:** Layout del Dashboard (Responsive). (16h)
*   **HU04:** Implementación de las Cards para los 4 nodos. (10h)
*   **HU07:** Lógica de "Solo ver": Si el usuario no tiene curso (es invitado), los nodos internos (EF/Socioemocional) muestran estado bloqueado. (10h)
*   **HU06:** Header con info del perfil y rol. (10h)
*   **Buffer Sprint 2:** 2 horas.

### **Sprint 3: Conectividad & Despliegue (56 Horas)**
*   **Objetivo:** Habilitar la salida a apps externas y asegurar la plataforma en producción.
*   **HU05:** Lógica de redirección (links externos con apertura en nueva pestaña/seguros). (10h)
*   **HU08/09:** Pulido de interfaces, tooltips de ayuda y temas visuales. (12h)
*   **QA & Fixes:** Pruebas de flujo completo (Docente vs Estudiante vs Invitado). (14h)
*   **Producción:** Configuración de dominio, SSL y despliegue final en Vercel/AWS. (8h)
*   **BUFFER FINAL (Holgura):** 12 Horas para cualquier retraso acumulado.

---

## 6. Resumen de Compromiso y Buffer

| Métrica | Valor |
| :--- | :--- |
| **Horas de Desarrollo Puro** | 120 Horas |
| **Horas de Gestión/QA/Despliegue** | 20 Horas |
| **Buffer de Emergencia** | 12 Horas |
| **Total Release** | **152 Horas** |