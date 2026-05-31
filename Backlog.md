# 📊 Backlog del Proyecto - Sprint 2

Este documento detalla la lista completa de tareas técnicas planificadas para el **Sprint 2 (25/05/2026 al 01/06/2026)**. El backlog se organiza por Historias de Usuario, dividiendo el trabajo entre el backend (Django REST Framework) y el frontend (Angular 21) para garantizar la trazabilidad del MVP.

---

## 📌 Estado de Tareas del Sprint

| ID Tarea | Descripción de la Tarea Técnica | Componente | Estimación (SP) | Estado Actual |
|----------|----------------------------------|------------|-----------------|---------------|
| **HU01-T1** | Configurar modelos de Django según el DER (Usuario, Unidad) | Backend | 1 SP | **Hecho** ✅ |
| **HU01-T2** | Crear SúperUsuario inicial (`admin_consorcio`) vía comandos | Backend | 1 SP | **Hecho** ✅ |
| **HU02-T1** | Desarrollar endpoint POST `/api/usuarios/residente/` (Solo Admin) | Backend | 2 SP | **Hecho** ✅ |
| **HU02-T2** | Crear vista/formulario de alta de residentes en panel Admin | Frontend | 3 SP | **Hecho** ✅ |
| **HU03-T1** | Configurar librería SMTP en `settings.py` de Django | Backend | 2 SP | **Hecho** ✅ |
| **HU03-T2** | Implementar lógica de señales (signals) para envío automático de mail | Backend | 3 SP | **Hecho** ✅ |
| **HU04-T1** | Implementar autenticación simple de Django y generación de JWT | Backend | 2 SP | **Hecho** ✅ |
| **HU04-T2** | Crear pantalla de Login y servicio de autenticación (`AuthService`) | Frontend | 3 SP | **Hecho** ✅ |
| **HU05-T1** | Desarrollar `AuthGuard` para interceptar rutas según rol del JWT | Frontend | 2 SP | **Hecho** ✅ |
| **HU05-T2** | Configurar directivas estructurales para ocultar elementos según rol | Frontend | 1 SP | **Hecho** ✅ |
| **HU06-T1** | Crear modelo `Reclamo` con campos `imagen_url`, fechas y FKs | Backend | 2 SP | **En Progreso** ⏳ |
| **HU06-T2** | Desarrollar endpoint POST `/api/reclamos/` con validación de rol | Backend | 2 SP | **En Progreso** ⏳ |
| **HU06-T3** | Diseñar formulario de creación de reclamos con selector de categoría | Frontend | 1 SP | **Por Hacer** 🎯 |
| **HU07-T1** | Desarrollar endpoint GET `/api/reclamos/mis-reclamos/` (Filtro por ID) | Backend | 1 SP | **En Progreso** ⏳ |
| **HU07-T2** | Diseñar tabla/tarjetas de reclamos propios en Dashboard Residente | Frontend | 2 SP | **Por Hacer** 🎯 |
| **HU08-T1** | Desarrollar endpoint GET `/api/reclamos/global/` (Solo Admin) | Backend | 1 SP | **En Progreso** ⏳ |
| **HU08-T2** | Diseñar tabla de control global con filtros de estado en Dashboard Admin | Frontend | 4 SP | **Por Hacer** 🎯 |
| **HU09-T1** | Desarrollar endpoint PATCH `/api/reclamos/{id}/cambiar-estado/` | Backend | 1 SP | **Por Hacer** 🎯 |
| **HU09-T2** | Integrar control desplegable (Select) de estados en vista de Admin | Frontend | 2 SP | **Por Hacer** 🎯 |
| **HU10-T1** | Crear modelo `Comunicado` con campos `contenido` y `es_urgente` | Backend | 1 SP | **En Progreso** ⏳ |
| **HU10-T2** | Desarrollar endpoints CRUD para `/api/comunicados/` (Solo Admin) | Backend | 2 SP | **En Progreso** ⏳ |
| **HU10-T3** | Diseñar formulario de publicación de comunicados en panel Admin | Frontend | 1 SP | **Por Hacer** 🎯 |
| **HU11-T1** | Desarrollar endpoint GET `/api/comunicados/activos/` (Orden descendente) | Backend | 1 SP | **En Progreso** ⏳ |
| **HU11-T2** | Diseñar Feed de novedades con estilos destacados para `es_urgente` | Frontend | 2 SP | **Por Hacer** 🎯 |
| **HU12-T1** | Desarrollar endpoint POST `/api/usuarios/cambiar-password/` | Backend | 2 SP | **Por Hacer** 🎯 |
| **HU12-T2** | Crear formulario de cambio de contraseña en perfil de Residente | Frontend | 1 SP | **Por Hacer** 🎯 |

---

## 📈 Resumen de Carga de Trabajo del Sprint

* **Total de Tareas Planificadas:** 25 tareas técnicas.
* **Puntos de Historia Totales (Story Points):** 46 SP.
* **Métrica de Avance Estimada:** 
  * **Hecho (Done):** 18 SP (Estructura base, Login, Dashboards base y Cuentas).
  * **En Progreso (In Progress):** 11 SP (Modelos y Endpoints de Reclamos/Comunicados en Django).
  * **Por Hacer (To Do):** 17 SP (Vistas, formularios finales e integración en Angular).