# 📋 Requisitos del Sistema - ConsorcioApp (MVP)

Este documento detalla los Requisitos Funcionales y No Funcionales de **ConsorcioApp** para su Producto Mínimo Viable (MVP). El sistema está diseñado bajo un modelo de consorcio único, gestionado por un único Administrador de Consorcio, cuyas credenciales iniciales son provistas por el Equipo de Desarrollo a través del panel de administración del backend.

---

## 👥 Roles del Sistema (Actores)

* **Equipo de Desarrollo / Súper Admin:** Responsable de la gestión del backend (`/admin`), base de datos y la creación inicial del Administrador del Consorcio.
* **Administrador del Consorcio (único):** Gestiona las unidades, los residentes, los comunicados y centraliza la resolución de los reclamos de todo el edificio.
* **Residente:** Usuario único responsable asignado a una unidad específica (representando a la unidad habitacional). Puede reportar reclamos propios y visualizar comunicados.

---

## 📑 Requisitos Funcionales (RF) - Priorizados MoSCoW

| ID | Nombre | Descripción | Prioridad | Actor |
|----|--------|-------------|-----------|-------|
| **RF01** | Inicialización del Administrador | El sistema debe permitir la creación del usuario único con rol `admin_consorcio` exclusivamente a través del panel de administración de Django (`/admin`). | **MUST** | Equipo de Desarrollo |
| **RF02** | Alta de Residentes y Envío SMTP | El sistema debe permitir al Administrador dar de alta un **único usuario residente responsable por unidad funcional**, vinculándolo a una unidad preexistente (`Piso` y `Departamento`). Al crearse, el sistema enviará automáticamente un email (vía SMTP) con sus credenciales provisorias. | **MUST** | Administrador |
| **RF03** | Inicio de sesión y JWT | El sistema debe autenticar usuarios (Admin/Residente) con email y contraseña correctos, retornando un token JWT para la sesión. | **MUST** | Usuario Registrado |
| **RF04** | Control de acceso por roles | El sistema debe restringir o habilitar las vistas y acciones de la interfaz de Angular según el rol del token (Admin vs Residente). | **MUST** | Sistema |
| **RF05** | Crear reclamo con adjunto | El residente debe poder crear un reclamo con título, descripción y categoría. El sistema registrará la `fecha_creacion` de forma automática y permitirá almacenar una referencia de imagen como `imagen_url` (string). Estado inicial: "Pendiente". | **MUST** | Residente |
| **RF06** | Listado de reclamos e Historial | El sistema debe listar reclamos paginados (10 por página). El Admin ve **todos** los del consorcio; el Residente **solo los propios**. **Los reclamos persistirán vinculados históricamente a la unidad, de modo que se conserve el historial técnico del departamento independientemente de los cambios de residentes.** Filtros por estado y categoría. | **MUST** | Ambos Roles |
| **RF07** | Ver detalle de reclamo | El sistema debe mostrar el detalle completo de un reclamo seleccionado junto con su historial y la `fecha_actualizacion` correspondiente. | **MUST** | Ambos Roles |
| **RF08** | Cambiar estado de reclamo | El administrador debe poder actualizar el campo `estado` de cualquier reclamo siguiendo el flujo: *Pendiente ➔ En Proceso ➔ Resuelto ➔ Archivado*, impactando la `fecha_actualizacion`. | **MUST** | Administrador |
| **RF09** | Publicar comunicados | El administrador debe poder crear, editar y eliminar registros en la sección de comunicados, definiendo un `titulo`, `contenido`, `fecha_publicacion` y si `es_urgente` (booleano). | **MUST** | Administrador |
| **RF10** | Ver comunicados en Feed | El residente debe poder visualizar los comunicados vigentes en la pantalla principal de su dashboard, ordenados por `fecha_publicacion`. | **MUST** | Residente |
| **RF11** | Dashboard adaptado por rol | El sistema debe renderizar un panel principal con métricas/accesos rápidos específicos para el Admin y un feed simplificado para el Residente. | **MUST** | Ambos Roles |
| **RF12** | Cambio de contraseña | El residente debe poder modificar el campo `password` provisorio recibido por correo por una nueva clave segura desde su panel de perfil. | **SHOULD** | Residente |

---

## 🛠️ Requisitos No Funcionales (RNF)

| ID | Nombre | Categoría | Descripción | Prioridad |
|----|--------|-----------|-------------|-----------|
| **RNF01** | Compatibilidad y Responsividad | El sistema debe ser accesible desde los principales navegadores web (Chrome, Firefox, Edge) y adaptarse dinámicamente a dispositivos móviles y de escritorio mediante diseño responsive. | **MUST** |
| **RNF02** | Usabilidad e Interfaz | La interfaz de usuario debe seguir principios de diseño limpios y consistentes, garantizando una navegación intuitiva para la gestión de reclamos y comunicados. | **SHOULD** |
| **RNF03** | Seguridad y Privacidad | El sistema debe garantizar la confidencialidad de los datos mediante el hashing de contraseñas en la base de datos y la restricción de endpoints según el rol del JWT. | **MUST** |
| **RNF04** | Accesibilidad Operativa | El sistema debe ser operable por usuarios finales (residentes) sin requerir conocimientos técnicos previos ni capacitaciones avanzadas. | **SHOULD** |
| **RNF05** | Trazabilidad (Auditoría) | El sistema debe registrar de forma interna la identidad del usuario que realiza acciones críticas, como la creación de comunicados o los cambios de estado en los reclamos. | **MUST** |