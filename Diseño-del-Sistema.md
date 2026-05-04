# Diseño del Sistema: Casos de Uso

Esta sección documenta la fase de **Planificación** y **Definición de Requisitos**, detallando las interacciones entre los diferentes actores y las funcionalidades del sistema Óptica Marquez.

##  Actores del Sistema

1.  **Cliente (Visitante):** Usuario no autenticado que accede a la interfaz pública de la óptica.
2.  **Administrador / Empleado:** Usuario autenticado con permisos avanzados para la gestión operativa y financiera.

##  Diagrama de Casos de Uso (Descripción)

Para cumplir con el estándar de ingeniería, hemos definido el siguiente flujo de interacciones:

### A. Interacciones del Cliente (Público)
El cliente puede realizar acciones de consulta y reserva sin necesidad de iniciar sesión:
* **Ver Catálogo:** Visualización de productos disponibles con sus imágenes y precios.
* **Filtrar Productos:** Búsqueda rápida por categorías (armazones, micas, etc.).
* **Ver Detalles:** Consulta de descripción y stock de un producto específico.
* **Agregar al Carrito:** Selección de productos para una potencial compra (temporal).
* **Agendar Cita:** Registro de datos personales y selección de fecha/hora para atención en sucursal.

### B. Interacciones del Administrador (Privado)
El administrador accede mediante credenciales seguras (Login) para gestionar el negocio:
* **Hacer Login:** Autenticación de seguridad (fase Sprint 7).
* **Gestionar Inventario:** CRUD (Crear, Leer, Actualizar, Borrar) de productos y categorías.
* **Gestionar Citas:** Visualización y control de las citas agendadas por los clientes.
* **Reportes Financieros:** Acceso al panel de control que unifica ventas y citas para análisis de KPIs.
* **Control de Roles:** Gestión de usuarios del sistema (solo Superusuario).

##  Evidencia de Planificación
Este diseño fue la base para la priorización de los Sprints en nuestro tablero Kanban, asegurando que las funcionalidades críticas para el negocio (Ventas y Citas) se desarrollaran antes que la gestión de roles.

