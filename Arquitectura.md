# Arquitectura del Sistema

El sistema está basado en Django (MVC):

- Models: Base de datos
- Views: Lógica
- Templates: Interfaz
---
## 📊 Tabla de Componentes y Responsabilidades

| Capa | Componente | Archivo | Responsabilidad | Tecnología |
|------|------------|---------|-----------------|------------|
| **Presentación** | Templates | `templates/*.html` | Interfaz de usuario, estructura visual | HTML5, CSS3 |
| **Presentación** | Estilos | `static/css/*.css` | Diseño, responsive, animaciones | CSS3 |
| **Presentación** | Scripts | `static/js/*.js` | Carrusel, validaciones frontend, interactividad | Vanilla JS |
| **Aplicación** | URLs | `urls.py` | Enrutamiento, mapeo URL → View | Django |
| **Aplicación** | Views | `views.py` | Lógica de negocio, control de flujo | Python/Django |
| **Aplicación** | Forms | `forms.py` | Validación de datos de entrada | Django Forms |
| **Aplicación** | Middleware | `middleware.py` | Sesiones, autenticación, logging | Django |
| **Datos** | Models | `models.py` | Definición de entidades y relaciones | Django ORM |
| **Datos** | Migrations | `migrations/*.py` | Evolución del esquema de BD | Django |
| **Datos** | Admin | `admin.py` | Configuración del panel de gestión | Django Admin |
| **Infraestructura** | Docker | `Dockerfile`, `docker-compose.yml` | Contenerización, entorno reproducible | Docker |
| **Infraestructura** | Settings | `settings.py`, `.env` | Configuración, variables de entorno | Python/Django |

---

## 🎨 Patrones de Diseño Implementados

| Patrón | Ubicación | Descripción | Ejemplo |
|--------|-----------|-------------|---------|
| **MVT** | Todo el proyecto | Model-View-Template de Django | Separación clara de capas |
| **Template Inheritance** | `base.html` | Plantilla madre que extienden las demás | `{% extends 'base.html' %}` |
| **ORM (Data Mapper)** | `models.py` | Mapeo objeto-relacional | `Producto.objects.filter(precio__lt=1000)` |
| **Singleton** | `settings.py` | Configuración única global | `DEBUG = os.getenv('DEBUG', False)` |
| **Factory** | `forms.py` | Creación de formularios a partir de modelos | `ModelForm` de Django |
| **Middleware** | `middleware.py` | Procesamiento de requests/responses | Autenticación, sesiones |
| **Repository (implícito)** | `views.py` | Consultas encapsuladas | `Cita.objects.validar_disponibilidad()` |
| **Dependency Injection** | `.env` | Inyección de configuraciones | Variables de entorno |

---

## 🔒 Seguridad en la Arquitectura

| Capa | Medida de seguridad | Implementación | Estado |
|------|---------------------|----------------|--------|
| **Red** | HTTPS en producción | Certificado SSL (Let's Encrypt) | 📝 Pendiente |
| **Aplicación** | CSRF Protection | `{% csrf_token %}` en formularios | ✅ Implementado |
| **Aplicación** | XSS Prevention | Escape automático de Django templates | ✅ Implementado |
| **Aplicación** | SQL Injection | ORM de Django (parametrización automática) | ✅ Implementado |
| **Aplicación** | Session Security | `SESSION_COOKIE_SECURE = True` | 📝 Pendiente |
| **Aplicación** | Rate Limiting | Prevención de ataques de fuerza bruta | 📝 Pendiente |
| **Datos** | Password Hashing | PBKDF2 (Django por defecto) | ✅ Implementado |
| **Infraestructura** | Secrets Management | Variables de entorno (`.env`) | ✅ Implementado |
| **Infraestructura** | Puerto expuesto | Solo 8000 en desarrollo | ✅ Implementado |

---
