# Instalación

1. Clonar repositorio
2. Crear entorno virtual
3. Instalar dependencias:
   pip install -r requirements.txt
4. Ejecutar:
   python manage.py runserver

# Guía de Instalación - Óptica Márquez

**Versión:** 2.0  
**Última actualización:** Mayo 2026  
**Sistemas operativos compatibles:** Windows (WSL2), macOS, Linux

---

## 📋 Requisitos Previos

Antes de comenzar, asegúrate de tener instalado lo siguiente:

| Herramienta | Versión mínima | Verificar instalación | Notas |
|-------------|----------------|----------------------|-------|
| **Git** | 2.40+ | `git --version` | Obligatorio |
| **Python** | 3.11+ | `python --version` | Obligatorio |
| **Docker Desktop** | 24+ | `docker --version` | Recomendado |
| **Docker Compose** | 2.24+ | `docker compose version` | Recomendado |
| **VS Code** | Última estable | - | Opcional (recomendado) |
| **WSL2** | (solo Windows) | `wsl --status` | Para Windows con Docker |

> ⚠️ **Importante:** Si usas Windows, se recomienda **WSL2 + Docker Desktop** para mejor rendimiento.

---

## 🚀 Opción 1: Instalación con Docker (RECOMENDADA)

*Esta opción garantiza que el entorno funcione idénticamente en todas las máquinas.*

### Paso 1: Clonar el repositorio

```bash
git clone https://github.com/Soriaerick/Optica.git
cd Optica/Op_Mar