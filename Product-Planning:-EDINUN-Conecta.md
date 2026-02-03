## 1. Visión del Producto

### 1.1. Áreas de Valor (Value Drivers)

| Área | Subcategoría | Justificación Técnica & Negocio |
| :--- | :--- | :--- |
| **Diferenciador** | *Phygital Hub (Vitrina)* | Centralizar servicios externos e internos en una interfaz unificada. El usuario puede ver todo el ecosistema (Modo Invitado), pero requiere validación física (Libro) para interactuar con lo digital. |
| **Habilitador** | *Operational Efficiency* | Estructura de **Curso (Nivel) > Paralelo**. El docente valida un libro por nivel y gestiona múltiples grupos, optimizando la administración académica. |
| **Entrada** | *Security & Compliance* | Registro diferenciado: Docentes validados por **Código Institucional** y Estudiantes vinculados mediante **Códigos de Invitación + Código de Libro**. |

---

### 1.2. Declaración de la Visión (Product Vision Board)

* **PARA:** Instituciones y Docentes que buscan centralizar recursos dispersos y validar el uso de material original.
* **QUE:** Necesitan un Hub de acceso que actúe como vitrina de servicios y plataforma de gestión operativa.
* **EL:** Producto **EDINUN Conecta**.
* **ES UNA:** Plataforma de gestión educativa "Phygital" con validación de recursos en tiempo real.
* **QUE BENEFICIO:** Unifica nodos externos (Blink, Sice) con módulos internos (EF, Socioemocional), garantizando que el acceso digital dependa de la autenticidad del material físico.
* **A DIFERENCIA DE:** Plataformas cerradas o herramientas dispersas que no vinculan la compra física con el aula digital.
* **NUESTRO PRODUCTO:** Ofrece acceso público a la vitrina de servicios y una gestión granular de paralelos basada en licencias.

---

## 2. Product Backlog (Epics Priorizados)

| ID | Título | Historia de Usuario Macro | Prioridad |
| :--- | :--- | :--- | :--- |
| **EP01** | **Identidad Institucional** | Registro de Docentes vía Código Institucional y Estudiantes vía Email. | **Alta** |
| **EP02** | **Hub "Vitrina"** | Acceso público/invitado para visualizar todos los nodos (Externos e Internos). | **Alta** |
| **EP03** | **Gestión de Paralelos** | Docente crea paralelos (A, B, C) vinculados a un solo Nivel/Libro. | **Alta** |
| **EP04** | **Validación Phygital** | Integración con API externa de EDIHub para activar módulos internos. | **Crítica** |
| **EP05** | **Matriculación por Invitación** | Estudiantes se unen a paralelos mediante Código de Libro + Código de Clase. | **Media** |
| **EP06** | **Seguridad Zero Trust** | Bloqueo de interacción en nodos internos para usuarios no validados. | **Baja** |

---

## 3. Roadmap de Lanzamiento (Releases)

### Release 1: "Vitrina & Acceso Centralizado" (MVP)
* **Objetivo:** Implementar el Hub público y el registro diferenciado por roles.
* **Alcance:** 
    * Dashboard con visualización de los 4 nodos principales (Blink, EdiHub, Sice, EF/Internos).
    * Lógica de "Modo Invitado" (Bloqueo de interacción en nodos internos).
    * Registro de Docente (Validación de Código Institucional).
    * Registro de Estudiante (Simple).
* **Arquitectura:** Frontend Next.js + Auth Supabase + DB Instituciones.

### Release 2: "Puente Phygital & Operación"
* **Objetivo:** Activar los módulos internos mediante validación de licencias y gestión de paralelos.
* **Alcance:** 
    * Integración con API EDIHub para validar Códigos de Libro.
    * Módulo Docente: "Registrar Curso" (Creación de nivel + Paralelo "A" automático).
    * Módulo Estudiante: "Unirse a Curso" (Input dual: Código Libro + Código Clase).
    * Generación de Códigos de Invitación únicos por paralelo.
* **Arquitectura:** Backend NestJS + API Client EDIHub.

### Release 3: "Ecosistema & Gestión Avanzada"
* **Objetivo:** Permitir la administración granular de estudiantes y escalabilidad masiva.
* **Alcance:** 
    * Panel de administración de estudiantes por paralelo para el docente.
    * Creación de paralelos ilimitados por cada código de libro registrado (por nivel).
    * Notificaciones de expiración de licencias.
    * Reportes de uso y analítica.
* **Arquitectura:** Workers (Colas para carga masiva) + Dashboards de Analítica.