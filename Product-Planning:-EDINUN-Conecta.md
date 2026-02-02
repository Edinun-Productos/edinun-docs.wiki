## 1. Visión del Producto

### 1.1. Áreas de Valor (Value Drivers)

| Área | Subcategoría | Justificación Técnica & Negocio |
| :--- | :--- | :--- |
| **Diferenciador** | *Phygital Hub* | Centralizar todas las actividades impartidas por el docente en un solo lugar, integrando recursos físicos y digitales para enriquecer la experiencia de aprendizaje. |
| **Habilitador** | *Operational Efficiency* | Permitir que los Docentes puedan gestionar múltiples cursos paralelos y monitorear todas las actividades que realizan desde un único panel de control. |
| **Entrada** | *Security & Compliance* | Arquitectura creada para garantizar protección de datos y acceso exclusivo a usuarios con material original validado. |

---

### 1.2. Declaración de la Visión (Product Vision Board)

* **PARA:** Docentes que se les dificulta la gestión de sus estudiantes y recursos dispersos.
* **QUE:** Necesitan optimizar la gestión de cursos y centralizar el acceso a plataformas.
* **EL:** Producto **EDINUN Conecta**.
* **ES UNA:** Plataforma centralizada de gestión educativa y validación de recursos.
* **QUE BENEFICIO:** Unifica la administración de aulas y valida el acceso a contenidos en tiempo real.
* **A DIFERENCIA DE:** Herramientas dispersas (Excel + WhatsApp + Links sueltos) que fragmentan la enseñanza.
* **NUESTRO PRODUCTO:** Ofrece un ecosistema unificado, gestión multicurso y seguridad.

---

## 2. Product Backlog (Epics Priorizados)

| ID | Título | Historia de Usuario Macro | Prioridad |
| :--- | :--- | :--- | :--- |
| **EP01** | **Gestión Zero Trust** | Login seguro y gestión de identidad institucional. | **Alta** |
| **EP02** | **Hub de Servicios** | Visualización y redirección a plataformas externas (Blink, EdiHub, Sice). | **Alta** |
| **EP03** | **Gestión Multicurso** | Docente crea y administra múltiples paralelos (Aulas). | **Alta** |
| **EP04** | **Actividades & Recursos** | Docente asigna actividades adicionales disponibles en la plataforma. | **Crítica** |
| **EP05** | **Onboarding Masivo** | Carga de estudiantes por lotes (CSV) y matriculación automática. | **Media** |
| **EP06** | **Analítica & Escala** | Soporte para alta concurrencia y reportes de uso. | **Baja** |

---

## 3. Roadmap de Lanzamiento (Releases)

### Release 1: "Gestión Centralizada" (MVP)
* **Objetivo:** Que el docente pueda entrar a la plataforma centralizada y ver los nodos de Blink, EdiHub y Sice para que lo redireccione.
* **Alcance:** Dashboard Principal (Hub), Integración de Nodos (Links seguros), Interfaz de Usuario Base.
* **Arquitectura:** Frontend Next.js + Auth Supabase.

### Release 2: "Automatización Operativa"
* **Objetivo:** Que pueda gestionar sus cursos y compartir para que se una el estudiante.
* **Alcance:** CRUD de Cursos, Generación de Códigos de Invitación/QR, Matriculación de Estudiantes (Join Class).
* **Arquitectura:** Backend NestJS (Módulo Cursos) + Base de Datos Relacional.

### Release 3: "Ecosistema & Escala"
* **Objetivo:** Facilitar la vida al docente con muchos alumnos e Integración total y soporte a alta concurrencia.
* **Alcance:** Carga Masiva (CSV), Validaciones de Licencias Masivas, Auto-scaling Rules, Notificaciones.
* **Arquitectura:** Elastic Cloud (AWS App Runner Scaling) + Workers (Colas).