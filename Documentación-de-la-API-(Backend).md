# 📖 Documentación de la API (Backend)

La API del sistema de gestión de consorcios está completamente automatizada y estructurada bajo el estándar de la industria. No requiere mantenimiento manual de rutas ni formatos.

---

## 🛠️ Arquitectura de Documentación

El backend de Django REST Framework utiliza **OpenAPI 3.0** gestionado dinámicamente mediante la librería `drf-spectacular`. Esto garantiza que cualquier cambio en los modelos, serializadores o vistas de Python se refleje inmediatamente en la interfaz de pruebas.

### 📍 Endpoints de Acceso
* **Interfaz Interactiva (Swagger UI):** `http://127.0.0.1:8000/api/docs/`
* **Vista Alternativa (ReDoc):** `http://127.0.0.1:8000/api/redoc/`
* **Fichero de Esquema Técnico (JSON):** `http://127.0.0.1:8000/api/schema/`

---

## 🔐 Guía de Uso para Pruebas (Autenticación en Swagger)

Dado que la API cuenta con un sistema estricto de permisos y seguridad por roles (`EsAdminConsorcio` / `EsResidente`), los endpoints protegidos requieren un token de acceso válido para no retornar un error `401 Unauthorized`.

Para realizar pruebas en vivo desde la interfaz de Swagger, siga estos pasos:

1. **Obtener el Token:** Realice una petición al endpoint de inicio de sesión (`/api/token/`) con credenciales válidas y copie el string del campo `access`.
2. **Activar el Candado Global:** En la parte superior derecha de la web de Swagger, haga clic en el botón **"Authorize"** (identificado con un ícono de candado).
3. **Formato de Entrada:** En el cuadro de texto de la ventana emergente, pegue el token copiado.
   > **Ejemplo:** `eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...`
4. **Validación:** Haga clic en *Authorize* y luego en *Close*. Los íconos de candado de cada endpoint pasarán a mostrarse cerrados.
5. **Ejecución:** Seleccione cualquier endpoint, presione **"Try it out"**, complete los parámetros requeridos y haga clic en **"Execute"** para interactuar con la base de datos en tiempo real.

---

## 💡 Notas de Desarrollo
* Los campos de autoría (como el `usuario` que genera un comunicado o reclamo) se asignan de forma **automática** en el servidor mediante el token inyectado, protegiendo la integridad de los datos.
* Los métodos de actualización parcial (`PATCH`) admiten el envío de esquemas simplificados para agilizar las modificaciones de estados desde el Frontend de Angular.