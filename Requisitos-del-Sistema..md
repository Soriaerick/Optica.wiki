# Requisitos del Sistema - Óptica Márquez

En este documento se definen las capacidades que el sistema debe proveer (Requisitos Funcionales) y las restricciones o estándares tecnológicos bajo los cuales debe operar (Requisitos No Funcionales), abarcando el alcance total de los 10 Sprints del proyecto.

---

## 🎯 Requisitos Funcionales (RF)
*Definen "qué" debe hacer el sistema. Son las acciones directas que los usuarios pueden realizar.*

### Módulo 1: Navegación y Catálogo
* **RF-01 (Visualización de Inicio):** El sistema debe mostrar una página de inicio con un carrusel dinámico de imágenes, sección de ofertas destacadas, promociones del mes y horarios de atención.
* **RF-02 (Búsqueda y Filtros):** El sistema debe permitir a los clientes buscar y filtrar productos (lentes, líquidos, accesorios) utilizando parámetros específicos como categoría, marca o precio.
* **RF-03 (Navegación Global):** El sistema debe proveer un menú superior estático que permita la navegación persistente entre el catálogo, citas, servicios técnicos y el carrito.

### Módulo 2: Gestión de Citas (Agendamiento)
* **RF-04 (Registro de Citas):** El sistema debe permitir a un cliente agendar una cita ingresando su Nombre, Teléfono, Motivo de la visita, Fecha y Hora.
* **RF-05 (Validación de Agenda):** El sistema debe verificar en tiempo real la disponibilidad de horarios para evitar empalmes o colisiones de citas en la base de datos.

### Módulo 3: Carrito de Compras e Inventario
* **RF-06 (Gestión del Carrito):** El usuario debe poder agregar productos al carrito, modificar la cantidad o eliminarlos antes de procesar la compra.
* **RF-07 (Cálculo de Totales):** El sistema debe calcular automáticamente el subtotal, impuestos y total de la compra en tiempo real.
* **RF-08 (Actualización de Stock):** Al confirmarse un pedido, el sistema debe descontar automáticamente los artículos comprados del inventario general.

### Módulo 4: Cotizador de Reparaciones (Servicio Técnico)
* **RF-09 (Cotización Transparente):** El sistema debe calcular el costo total de una reparación basándose en los precios individuales de los repuestos seleccionados (ej. tornillos de mica, bisagras).
* **RF-10 (Seguimiento de Estado):** El sistema debe permitir actualizar y mostrar el estado de una reparación (ej. Recibida, En proceso, Lista para entrega).

### Módulo 5: Administración (Panel Backend)
* **RF-11 (Panel de Control):** El sistema debe proporcionar a los administradores un panel centralizado (Django Admin) para gestionar inventarios, revisar citas programadas y actualizar catálogos.

---

## ⚙️ Requisitos No Funcionales (RNF)
*Definen "cómo" debe comportarse el sistema. Incluyen estándares de calidad, seguridad y arquitectura tecnológica.*

### 1. Arquitectura y Entorno (DevOps)
* **RNF-01 (Contenerización):** El proyecto debe estar contenerizado utilizando **Docker** y orquestado con `docker-compose.yml` para asegurar la paridad entre el entorno local de los desarrolladores y el de producción.
* **RNF-02 (Framework y Patrón):** El backend debe estar desarrollado en **Python/Django**, respetando estrictamente la arquitectura **MVT** (Model-View-Template).
* **RNF-03 (Variables de Entorno):** Las credenciales de bases de datos y claves secretas deben gestionarse mediante archivos `.env` excluidos del repositorio para garantizar la seguridad.

### 2. Interfaz y Experiencia de Usuario (UX/UI)
* **RNF-04 (Diseño Responsivo):** La interfaz visual debe adaptarse sin deformaciones a dispositivos móviles, tablets y monitores de escritorio (Responsive Web Design).
* **RNF-05 (Rendimiento Frontend):** Elementos visuales como el carrusel deben estar construidos en JavaScript puro (Vanilla JS) y CSS para minimizar el tiempo de carga de la página principal.

### 3. Calidad de Código y Mantenibilidad
* **RNF-06 (Estándares de Código):** El código Python debe seguir las convenciones de estilo **PEP8**, eliminando importaciones innecesarias y estandarizando la nomenclatura.
* **RNF-07 (Control de Versiones):** El código fuente debe gestionarse a través de **Git/GitHub**, utilizando estrategias de ramificación (Branching) y revisiones (Pull Requests) para evitar colisiones en la rama `main`.
* **RNF-08 (Pruebas Automatizadas):** El sistema debe contar con pruebas unitarias y de integración que validen reglas de negocio críticas, como el cálculo correcto de precios en el carrito y validación de formularios (Evitar Errores 500).

### 4. Seguridad
* **RNF-09 (Sanitización de Datos):** Todos los formularios (Citas, Registro, Checkout) deben validar y sanitizar las entradas del usuario para prevenir ataques de inyección SQL o Cross-Site Scripting (XSS).