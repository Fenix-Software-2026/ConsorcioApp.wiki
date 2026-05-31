# 📖 Historias de Usuario - Sprint 2 (MVP)

Este documento contiene las Historias de Usuario (HU) que guían el desarrollo del Sprint 2. Cada una cuenta con sus respectivos criterios de aceptación basados en el modelo de datos del sistema, asegurando un flujo de desarrollo ágil y acotado al MVP.

---

### HU-01 | Inicialización del Administrador del Consorcio
**Como** Equipo de Desarrollo,  
**quiero** dar de alta al administrador único en el panel de Django (`/admin`),  
**para** habilitar el acceso inicial a la gestión del consorcio.

**Criterios de Aceptación:**
- [CA-01.1] El registro se realiza exclusivamente desde el backend protegido de Django (`/admin`).
- [CA-01.2] Se debe ingresar obligatoriamente: `email`, `password` y asignar el `rol` de "admin_consorcio".
- [CA-01.3] El sistema debe aplicar hashing automático sobre la contraseña antes de guardarla.

**Story Points:** 2 | **Prioridad:** Must | **Rol:** Equipo de Desarrollo

---

### HU-02 | Alta de Residentes y Vinculación
**Como** Administrador del Consorcio,  
**quiero** registrar a un nuevo residente y asociarlo a un departamento,  
**para** habilitar su acceso a la plataforma y mantener actualizado el padrón del edificio.

**Criterios de Aceptación:**
- [CA-02.1] Formulario de alta con campos obligatorios: `nombre`, `apellido`, `email` y selección de la `UNIDAD` preexistente (`piso` y `departamento`).
- [CA-02.2] El sistema debe validar que el `email` sea único y que la unidad no esté ocupada por otro usuario activo (relación 1 a 1).
- [CA-02.3] Al guardar, el usuario se crea con el `rol` de "residente".

**Story Points:** 5 | **Prioridad:** Must | **Rol:** Administrador

---

### HU-03 | Envío de Credenciales por Correo (SMTP)
**Como** Sistema,  
**quiero** enviar un correo electrónico automático al nuevo residente,  
**para** notificarle que su cuenta fue creada y proveerle sus credenciales de acceso provisorias.

**Criterios de Aceptación:**
- [CA-03.1] El gatillo de envío se activa inmediatamente después de que el Administrador ejecuta con éxito la HU-02.
- [CA-03.2] El correo se envía utilizando un servidor SMTP configurado en el backend de Django.
- [CA-03.3] El contenido del mensaje debe incluir el `email` del usuario y la contraseña provisoria autogenerada.

**Story Points:** 5 | **Prioridad:** Must | **Rol:** Sistema

---

### HU-04 | Inicio de Sesión y Autenticación JWT
**Como** Usuario Registrado (Admin/Residente),  
**quiero** ingresar mis credenciales en la pantalla de Login,  
**para** acceder de forma segura a mi dashboard correspondiente.

**Criterios de Aceptación:**
- [CA-04.1] Pantalla limpia de Login en Angular con campos: `username` y `password`.
- [CA-04.2] El backend debe validar las credenciales contra la base de datos utilizando el hashing correspondiente.
- [CA-04.3] Autenticación exitosa ➔ El backend retorna un token JWT válido que almacena el `rol` y el `id` del usuario para manejar la sesión.

**Story Points:** 5 | **Prioridad:** Must | **Rol:** Usuario Registrado

---

### HU-05 | Control de Navegación por Roles (Guards)
**Como** Sistema,  
**quiero** leer el rol contenido en el token JWT,  
**para** restringir o permitir el acceso a las rutas del frontend en Angular según corresponda.

**Criterios de Aceptación:**
- [CA-05.1] Si el usuario tiene rol "admin_consorcio", visualiza las opciones de gestión y el dashboard administrativo.
- [CA-05.2] Si el usuario tiene rol "residente", se le redirige a la vista del feed de comunicados y sus reclamos propios.
- [CA-05.3] Si un residente intenta forzar la URL de una vista de administrador, el sistema debe bloquear la navegación y redirigirlo.

**Story Pointsอน:** 3 | **Prioridad:** Must | **Rol:** Sistema

---

### HU-06 | Creación de Reclamos con Adjunto de URL
**Como** Residente,  
**quiero** reportar un problema del edificio mediante un formulario simple,  
**para** que el Administrador tome conocimiento y pueda resolverlo.

**Criterios de Aceptación:**
- [CA-06.1] Formulario en Angular con campos: `titulo`, `descripcion` y un selector desplegable para la `categoria` (ej: Plomería, Electricidad, Gas).
- [CA-06.2] Campo opcional de texto para pegar o almacenar el link de un recurso visual (`imagen_url`).
- [CA-06.3] Al enviar, el sistema setea automáticamente el `estado` en "Pendiente", guarda la `fecha_creacion` del día y vincula el reclamo tanto al `USUARIO` que lo genera como a su `UNIDAD`.

**Story Points:** 5 | **Prioridad:** Must | **Rol:** Residente

---

### HU-07 | Historial de Reclamos Propios
**Como** Residente,  
**quiero** ver un listado de los reclamos que cargué en el sistema,  
**para** hacer el seguimiento del estado de mis solicitudes.

**Criterios de Aceptación:**
- [CA-07.1] Vista en formato tabla o tarjetas en el dashboard del residente que muestra: `titulo`, `categoria`, `estado` y `fecha_creacion`.
- [CA-07.2] El frontend debe filtrar la consulta al backend enviando el ID del residente, asegurando que **solo** vea sus propios registros.
- [CA-07.3] Los reclamos permanecen visibles e inalterables para el residente en modo lectura.

**Story Points:** 3 | **Prioridad:** Must | **Rol:** Residente

---

### HU-08 | Panel de Control Global de Reclamos
**Como** Administrador del Consorcio,  
**quiero** visualizar la lista completa de todos los reclamos hechos en el edificio,  
**para** centralizar las tareas de mantenimiento y priorizar las urgencias.

**Criterios de Aceptación:**
- [CA-08.1] Tabla centralizada en el dashboard del Admin que lista **todos** los reclamos existentes en la base de datos sin distinción de usuario.
- [CA-08.2] La tabla debe mostrar la información clave: `titulo`, `categoria`, `estado`, `fecha_creacion` y la unidad (`piso/depto`) de origen.
- [CA-08.3] Se incluyen filtros rápidos visuales en Angular para segmentar por `estado` (ej: ver solo los "Pendientes").

**Story Points:** 5 | **Prioridad:** Must | **Rol:** Administrador

---

### HU-09 | Gestión y Cambio de Estado de Reclamos
**Como** Administrador del Consorcio,  
**quiero** actualizar el estado de los reclamos a medida que se gestionan,  
**para** mantener informados a los residentes sobre el avance de sus soluciones.

**Criterios de Aceptación:**
- [CA-09.1] Desde la vista de detalle de cualquier reclamo, el Administrador tiene un control (desplegable o botón simple) para modificar el campo `estado`.
- [CA-09.2] Los estados permitidos siguen el flujo secuencial: *Pendiente ➔ En Proceso ➔ Resuelto ➔ Archivado*.
- [CA-09.3] Al confirmar el cambio, el backend actualiza automáticamente el campo `fecha_actualizacion` con la hora del servidor.

**Story Points:** 3 | **Prioridad:** Must | **Rol:** Administrador

---

### HU-10 | Publicación de Comunicados
**Como** Administrador del Consorcio,  
**quiero** redactar comunicados dirigidos a todo el edificio,  
**para** informar sobre asambleas, cortes de servicios o avisos importantes.

**Criterios de Aceptación:**
- [CA-10.1] Formulario de creación en Angular con campos obligatorios: `titulo`, `contenido`, y un control tipo checkbox/booleano para marcar si `es_urgente`.
- [CA-10.2] Al guardar, el backend asigna la `fecha_publicacion` del día y vincula el registro con el ID del administrador que lo publica.
- [CA-10.3] Al procesarse con éxito, el nuevo comunicado se impacta en la base de datos para estar disponible en el feed de los residentes.

**Story Points:** 4 | **Prioridad:** Must | **Rol:** Administrador

---

### HU-11 | Feed de Novedades del Edificio
**Como** Residente,  
**quiero** visualizar un feed de comunicados en mi pantalla principal,  
**para** estar al tanto de las novedades y avisos importantes del consorcio.

**Criterios de Aceptación:**
- [CA-11.1] Sección destacada en el dashboard del residente que renderiza las tarjetas de los comunicados existentes.
- [CA-11.2] Los comunicados se muestran ordenados de forma descendente por su `fecha_publicacion` (los más nuevos primero).
- [CA-11.3] Aquellos registros que tengan la propiedad `es_urgente` en verdadero (`true`) deben resaltar visualmente en la interfaz (ej: borde rojo o etiqueta de alerta).

**Story Points:** 3 | **Prioridad:** Must | **Rol:** Residente