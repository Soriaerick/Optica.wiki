## 🎯 Requisitos Funcionales (RF)

*Definen **qué** debe hacer el sistema. Acciones directas que los usuarios pueden realizar.*

---
## Métricas Reales del Proyecto (al Sprint 9)

### Velocidad del Equipo
| Sprint | Tareas planificadas | Tareas completadas | Eficiencia |
|--------|--------------------|--------------------|-------------|
| Sprint 1 | 5 checklist items | 4 | 80% |
| Sprint 2 | 4 checklist items | 4 | 100% |
| Sprint 7 | 3 tareas | 3 | 100% |
| Sprint 8 | 4 tareas | 4 | 100% |
| Sprint 9 | 4 tareas | 4 | 100% |
| Sprint Tests | 6 tareas | En curso | - |

### Deuda Técnica Identificada y Resuelta
| Tipo | Cantidad | Sprint resuelto |
|------|----------|-----------------|
| Archivos HTML duplicados | 200+ | Sprint Tests |
| settings.py duplicados | Sí | Sprint 3 |
| Estilos inline | Sí | Sprint 5 |
| Sin validaciones en formularios | N/A | Sprint 6 |

### Cobertura de Requisitos por Sprint
---

### Módulo 1: Navegación y Catálogo

| Código | Descripción |
|--------|-------------|
| **RF-01** | El sistema debe mostrar una página de inicio con un carrusel dinámico de imágenes, sección de ofertas destacadas, promociones del mes y horarios de atención. |
| **RF-02** | El sistema debe permitir a los clientes buscar y filtrar productos (lentes, líquidos, accesorios) usando parámetros como categoría, marca o precio. |
| **RF-03** | El sistema debe proveer un menú superior estático que permita la navegación persistente entre el catálogo, citas, servicios técnicos y el carrito. |

### Módulo 2: Gestión de Citas (Agendamiento)

| Código | Descripción |
|--------|-------------|
| **RF-04** | El sistema debe permitir a un cliente agendar una cita ingresando su nombre, teléfono, motivo de la visita, fecha y hora. |
| **RF-05** | El sistema debe verificar en tiempo real la disponibilidad de horarios para evitar empalmes o colisiones de citas en la base de datos. |

### Módulo 3: Carrito de Compras e Inventario

| Código | Descripción |
|--------|-------------|
| **RF-06** | El usuario debe poder agregar productos al carrito, modificar la cantidad o eliminarlos antes de procesar la compra. |
| **RF-07** | El sistema debe calcular automáticamente el subtotal, impuestos y total de la compra en tiempo real. |
| **RF-08** | Al confirmarse un pedido, el sistema debe descontar automáticamente los artículos comprados del inventario general. |

### Módulo 4: Cotizador de Reparaciones (Servicio Técnico)

| Código | Descripción |
|--------|-------------|
| **RF-09** | El sistema debe calcular el costo total de una reparación basándose en los precios individuales de los repuestos seleccionados (ej. tornillos de mica, bisagras). |
| **RF-10** | El sistema debe permitir actualizar y mostrar el estado de una reparación (ej. Recibida, En proceso, Lista para entrega). |

### Módulo 5: Administración (Panel Backend)

| Código | Descripción |
|--------|-------------|
| **RF-11** | El sistema debe proporcionar a los administradores un panel centralizado (Django Admin) para gestionar inventarios, revisar citas programadas y actualizar catálogos. |

---

## ⚙️ Requisitos No Funcionales (RNF)

*Definen **cómo** debe comportarse el sistema. Incluyen estándares de calidad, seguridad y arquitectura tecnológica.*

### 1. Arquitectura y Entorno (DevOps)

| Código | Descripción |
|--------|-------------|
| **RNF-01** | El proyecto debe estar contenerizado usando **Docker** y orquestado con `docker-compose.yml` para asegurar la paridad entre entorno local y producción. |
| **RNF-02** | El backend debe desarrollarse en **Python/Django**, respetando estrictamente la arquitectura **MVT** (Model-View-Template). |
| **RNF-03** | Las credenciales de bases de datos y claves secretas deben gestionarse mediante archivos `.env` excluidos del repositorio para garantizar la seguridad. |

### 2. Interfaz y Experiencia de Usuario (UX/UI)

| Código | Descripción |
|--------|-------------|
| **RNF-04** | La interfaz visual debe adaptarse sin deformaciones a dispositivos móviles, tablets y monitores de escritorio (Responsive Web Design). |
| **RNF-05** | Elementos visuales como el carrusel deben construirse en JavaScript puro (Vanilla JS) y CSS para minimizar el tiempo de carga de la página principal. |

### 3. Calidad de Código y Mantenibilidad

| Código | Descripción |
|--------|-------------|
| **RNF-06** | El código Python debe seguir las convenciones de estilo **PEP8**, eliminando importaciones innecesarias y estandarizando la nomenclatura. |
| **RNF-07** | El código fuente debe gestionarse con **Git/GitHub**, usando estrategias de ramificación (Branching) y revisiones (Pull Requests) para evitar colisiones en la rama `main`. |
| **RNF-08** | El sistema debe contar con pruebas unitarias y de integración que validen reglas de negocio críticas (cálculo de precios en el carrito, validación de formularios) para evitar errores 500. |

### 4. Seguridad

| Código | Descripción |
|--------|-------------|
| **RNF-09** | Todos los formularios (Citas, Registro, Checkout) deben validar y sanitizar las entradas del usuario para prevenir ataques de inyección SQL o Cross-Site Scripting (XSS). |

---

## ✅ Notas de implementación

- **Prioridad alta:** RF-02 (búsqueda), RF-05 (validación de agenda), RNF-01 (Docker), RNF-09 (seguridad).
- **Entregable por sprint:** Cada requisito debe ser rastreable mediante pruebas automatizadas (RNF-08).
- **Documentación complementaria:** Se recomienda un `README.md` con instrucciones de levantamiento del entorno Docker.