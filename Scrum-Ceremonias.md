# 🔄 Ceremonias Scrum - Sprint 1 (Fundaciones del Sistema)

Este espacio registra la aplicación práctica del marco de trabajo Scrum durante el ciclo inicial de desarrollo y maquetado de **ConsorcioApp**.

---

## 🎯 1. Sprint Planning (Planificación del Sprint)
* **Fecha de Ejecución:** 16/04/2026 (Sesión de Apertura)
* **Objetivo del Bloque:** Definir la arquitectura base del software y lograr el consenso sobre el stack tecnológico.

### 🛠️ Acuerdos de Stack y Versiones:
* **Frontend:** Angular 21 como framework de SPA.
* **Backend:** Django REST Framework para la construcción de la API HTTP.
* **Base de Datos:** Motor MySQL con persistencia local/remota.

### 📋 Distribución de Células de Trabajo (Roles Técnicos):
* 💻 **Célula Frontend:** Nahuel Santiago Cufré y Luis Gastón Alonso.
* ⚙️ **Célula Backend:** Iván Ignacio Moreno Rivero y Luis Gerardo Catalas.
* 📝 **Célula de Documentación Técnica:** Gisela Johana D'Andrea y Nahuel Santiago Cufré.

---

## ⚡ 2. Daily Scrum / Sesión de Integración Sincrónica
* **Fecha de Ejecución:** 16/04/2026 (Sesión de Tarde)
* **Dinámica:** Puesta en común del estado de las instalaciones individuales y resolución de bloqueos de dependencias.

### 🛠️ Avances Reportados:
* **Backend:** Inicialización del proyecto de Django, configuración de las directivas en `settings.py`, mapeo de las variables de conexión a la base de datos MySQL y despliegue exitoso del primer endpoint base de prueba.
* **Frontend:** Inicialización del espacio de trabajo con Angular CLI, estructuración limpia de directorios (componentes, servicios, guards) y maquetado del template visual base.
* **Documentación:** Confección y publicación del archivo `README.md` introductorio en el repositorio de GitHub alineado con las consignas del proyecto.

---

## 🔍 3. Sprint Review & Retrospective (Revisión y Retrospectiva)
* **Fecha de Ejecución:** 20/04/2026

### 📈 Incremento de Software Demostrado:
* Repositorio de GitHub estructurado con ramas base.
* Servidor backend Django respondiendo de manera local conectado a MySQL de forma exitosa.
* Estructura visual base de Angular renderizando sin errores de compilación.

### 🧠 Conclusiones de Retrospectiva (Feedback):
* **Qué funcionó bien:** La división del equipo en células especializadas (Front, Back y Documentación) aceleró el despliegue del entorno inicial.
* **Qué se debe mejorar:** Se identificó la necesidad de migrar la gestión de tareas de Trello a **GitHub Projects** para centralizar las Historias de Usuario (HU) y el Backlog en el mismo espacio donde vive el código, optimizando el flujo para el Sprint 2.

---

# 🔄 Ceremonias Scrum - Sprint 2 (Desarrollo de Funcionalidades Principales)

Este espacio registra la aplicación práctica del marco de trabajo Scrum durante el segundo ciclo de desarrollo de **ConsorcioApp**, enfocado en la construcción de funcionalidades para administradores y propietarios/inquilinos.

---

## 🎯 1. Sprint Planning (Planificación del Sprint)

* **Fecha de Ejecución:** 21/04/2026
* **Objetivo del Bloque:** Desarrollar las funcionalidades principales del sistema e iniciar la integración entre Angular y Django REST Framework.

### 🛠️ Objetivos Técnicos Definidos:
* Implementación del sistema de autenticación de usuarios.
* Desarrollo de dashboards diferenciados para Administrador y Propietario/Inquilino.
* Configuración de navegación protegida mediante Guards.
* Desarrollo de módulos para gestión de reclamos, expensas y servicios.
* Creación de endpoints REST para el intercambio de datos entre frontend y backend.

### 📋 Distribución de Células de Trabajo (Roles Técnicos):
* 💻 **Célula Frontend:** Nahuel Santiago Cufré y Ivan Ignacio Moreno Rivero.
  * Desarrollo de componentes y vistas principales.
  * Implementación de rutas y navegación.
  * Maquetado de dashboards y módulos funcionales.
  * Configuración de Guards para control de acceso.

* ⚙️ **Célula Backend:** Luis Gastón Alonso y Luis Gerardo Catalas.
  * Modelado de entidades principales del sistema.
  * Desarrollo de modelos, serializers y vistas.
  * Implementación de endpoints REST.
  * Configuración de persistencia sobre MySQL.

* 📝 **Documentación Técnica:** Participación de todo el equipo.
  * Actualización de Historias de Usuario.
  * Mantenimiento del Product Backlog.
  * Registro de evidencias y avances del Sprint.
  * Actualización de documentación técnica del repositorio.

---

## ⚡ 2. Daily Scrum / Sesiones de Integración

* **Fechas de Ejecución:** Durante el Sprint
* **Dinámica:** Reuniones periódicas de seguimiento para compartir avances, resolver bloqueos técnicos y coordinar la integración entre frontend y backend.

### 🛠️ Avances Reportados:
* **Backend:** Desarrollo de modelos para usuarios, reclamos, servicios y expensas. Implementación de serializers y primeros endpoints funcionales conectados a MySQL.
* **Frontend:** Desarrollo de Login, Dashboard Administrador, Dashboard Propietario/Inquilino, navegación mediante Angular Router y maquetado de módulos principales.
* **Documentación:** Actualización de Historias de Usuario, organización del Product Backlog en GitHub Projects y registro continuo de avances del equipo.

---

## 🔍 3. Sprint Review & Retrospective (Revisión y Retrospectiva)

* **Fecha de Ejecución:** 02/05/2026

### 📈 Incremento de Software Demostrado:
* Sistema de autenticación funcional.
* Dashboards diferenciados para Administrador y Propietario/Inquilino.
* Navegación protegida mediante Auth Guard.
* Módulos funcionales de Reclamos, Expensas y Servicios.
* API REST operativa con persistencia en MySQL.
* Primeras pruebas de comunicación entre Angular y Django.

### 🧠 Conclusiones de Retrospectiva (Feedback):
* **Qué funcionó bien:** La división del trabajo entre frontend y backend permitió avanzar de manera paralela y cumplir los objetivos establecidos para el Sprint.
* **Qué se debe mejorar:** Se identificó la necesidad de realizar integraciones más frecuentes entre frontend y backend para detectar incompatibilidades de manera temprana y reducir retrabajo en etapas posteriores.