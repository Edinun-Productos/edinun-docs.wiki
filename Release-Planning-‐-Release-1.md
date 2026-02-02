## 1. Calendario del Release (3 Sprints)
* **Fecha inicio:** 03 de febrero 2026 (Martes)
* **Fecha fin:** 16 de marzo 2026 (Lunes)
* **Sprint 1:** Del 03 de febrero al 16 de febrero de 2026
* **Sprint 2:** Del 17 de febrero al 02 de marzo de 2026
* **Sprint 3:** Del 03 de marzo al 16 de marzo de 2026

## 2. Rango de velocidad (Single Dev)
* **Alta:** 28 SP (Desarrollo fluido de Frontend)
* **Baja:** 18 SP (Configuración de infraestructura o bloqueos)
* **Capacidad Total del Release:** ~70 Story Points

## 3. Objetivo del Release
Habilitar el **"Hub de Acceso Centralizado"**. El docente debe poder iniciar sesión de forma segura (SSO) y acceder a un Dashboard unificado que le permita navegar hacia las plataformas satélite (BlinkLearning, EdiHub, Sice) sin fricción, estableciendo la arquitectura base del ecosistema.

## 4. Conjunto de MRF (Minimum Releasable Features)
| Prioridad | ID | Título | SP |
| :--- | :--- | :--- | :--- |
| **Must have** | HU01 | Infraestructura Base (Monorepo/CI/CD/AWS) | 13 |
| **Must have** | HU02 | Login SSO con Google (Auth Zero Trust) | 13 |
| **Must have** | HU03 | Dashboard Principal (Layout & Sidebar) | 8 |
| **Must have** | HU04 | Visualización de Nodos de Servicios (Cards UI) | 5 |
| **Must have** | HU05 | Lógica de Redirección Segura a Nodos | 5 |
| **Must have** | HU06 | Gestión de Perfil Docente (Visualización Datos) | 3 |
| **Will have** | HU07 | Guard de seguridad (Protección de Rutas) | 5 |
| **Will have** | HU08 | Logout y limpieza de tokens | 3 |
| **Might have** | HU09 | Modo Oscuro / Claro (UI Theme) | 5 |
| **Might have** | HU10 | Avatar de usuario personalizado | 3 |
| **Won't have** | HU11 | Crear o Editar Cursos (Movido a R2) | 13 |
| **Won't have** | HU12 | Generación de Códigos QR (Movido a R2) | 8 |
| **Won't have** | HU13 | Matriculación de Estudiantes (Movido a R2) | 8 |

## 5. Sprint Mapping

### **Sprint 1: Cimientos & Identidad (Feb 3 - Feb 16)**
* **Objetivo:** Que el sistema exista en la nube y reconozca quién entra.
* **Entregables:**
    * Repo configurado y Pipeline de despliegue a Vercel/AWS.
    * Base de datos Supabase conectada.
    * Pantalla de Login funcional con Google.

### **Sprint 2: Interfaz del Hub (Feb 17 - Mar 02)**
* **Objetivo:** Construir el "Cascarón" visual de la plataforma.
* **Entregables:**
    * Dashboard con Sidebar de navegación.
    * Diseño de las "Cards" (Tarjetas) para Blink, EdiHub y Sice.
    * Visualización del perfil del usuario logueado.

### **Sprint 3: Integración & Seguridad (Mar 03 - Mar 16)**
* **Objetivo:** Funcionalidad de navegación y protección.
* **Entregables:**
    * Implementación de los links de redirección a las apps externas.
    * Guards (Seguridad) para que nadie entre al Dashboard sin loguearse.
    * **Despliegue a Producción V1.0.**

---

| Sprint | ID | Título | Estimación (SP) |
| :--- | :--- | :--- | :--- |
| **Sprint 1** | HU01 | Infraestructura Base (Monorepo/CI/CD/AWS) | 13 |
| *(Infra)* | HU02 | Login SSO con Google (Auth Zero Trust) | 13 |
| **Sprint 2** | HU03 | Dashboard Principal (Layout & Sidebar) | 8 |
| *(UI Hub)* | HU04 | Visualización de Nodos de Servicios (Cards UI) | 5 |
| | HU06 | Gestión de Perfil Docente (Visualización Datos) | 3 |
| | HU09 | Modo Oscuro / Claro (UI Theme) | 5 |
| **Sprint 3** | HU05 | Lógica de Redirección Segura a Nodos | 5 |
| *(Logic)* | HU07 | Guard de seguridad (Protección de Rutas) | 5 |
| | HU08 | Logout y limpieza de tokens | 3 |
| | - | **Pruebas finales y Pase a Producción** | 5 |