# Métricas del Proyecto - Óptica Márquez

**Versión:** 1.0  
**Responsable:** Scrum Master (Erick Soria)  
**Frecuencia de actualización:** Por Sprint y diaria (según corresponda)

---

## 1. Propósito del Documento

Este documento define las métricas que se utilizarán para medir el progreso, la calidad y la eficiencia del equipo de desarrollo del Sistema Web para Óptica Márquez. Las métricas permitirán:

- Tomar decisiones basadas en datos
- Identificar desviaciones tempranas
- Mejorar continuaente el proceso de desarrollo

---

## 2. Resumen Ejecutivo - Estado Actual

| Métrica | Sprint 1 | Sprint 2 | Estado |
|---------|----------|----------|--------|
| Duración planificada | 10 días | 3 días | ⚠️ Ajustada |
| Duración real | 17 días | 3 días | 🔴 Atraso |
| Tareas completadas | Parcial | Mayoría | 🟡 En progreso |
| Estabilidad del entorno | ❌ Inestable | 🟡 Mejorando | 🟡 |

---

## 3. Métricas de Tiempo y Planificación

### 3.1 Cumplimiento de Cronograma

| Indicador | Sprint 1 | Sprint 2 | Fórmula |
|-----------|----------|----------|---------|
| **Duración planificada (días)** | 10 | 3 | - |
| **Duración real (días)** | 17 | 3 | - |
| **Desviación (días)** | +7 | 0 | Real - Planificado |
| **Cumplimiento (%)** | 59% | 100% | (Planificado/Real)×100 |

### 3.2 Velocidad del Equipo (Team Velocity)

| Sprint | Puntos planificados | Puntos completados | Velocidad |
|--------|---------------------|--------------------|------------|
| Sprint 1 | No estimado | N/A | 🔴 No definida |
| Sprint 2 | No estimado | N/A | 🔴 No definida |

> ⚠️ **Recomendación:** Implementar **Story Points** (1,2,3,5,8,13) a partir del Sprint 3 para medir velocidad real.

---

## 4. Métricas de Calidad del Producto

### 4.1 Estabilidad Técnica

| Indicador | Sprint 1 | Sprint 2 | Objetivo |
|-----------|----------|----------|----------|
| **Incidentes de merge conflicts** | Múltiples | Reducidos | 0 por sprint |
| **Errores 500 en producción** | 0 | 0 | 0 |
| **Fallos en Docker** | Varios | Algunos | 0 |
| **Tiempo promedio de build** | No medido | ~2-3 min | < 1 min |

### 4.2 Cobertura de Funcionalidades

| Módulo | Sprint 1 | Sprint 2 | Sprint 3 (plan) |
|--------|----------|----------|-----------------|
| Menú superior estático | Iniciado | ✅ Completado | - |
| Carrusel dinámico | Planificado | ✅ Completado | - |
| Sección de ofertas | Planificado | ✅ Completado | - |
| Promociones del mes | Planificado | ✅ Completado | - |
| Horarios de atención | Planificado | ✅ Completado | - |

---

## 5. Métricas de Proceso y Equipo

### 5.1 Efectividad de Ceremonias

| Ceremonia | Frecuencia | Duración objetivo | Duración real | Efectividad |
|-----------|------------|-------------------|---------------|--------------|
| Daily Scrum | Mar, Mié, Jue | 15 min | No reportada | 🟡 Mejorar |
| Sprint Planning | Por sprint | 1 hora | No reportada | 🟡 Mejorar |
| Sprint Review | Por sprint | 30 min | No reportada | 🟡 Mejorar |

### 5.2 Rotación de Roles

| Sprint | Product Owner | Scrum Master | Cambios |
|--------|---------------|--------------|---------|
| Sprint 1 (inicio) | Aaron | Erick | - |
| Sprint 1 (final) | María | Erick | ✅ Cambio documentado |
| Sprint 2 | María | Erick | ✅ Estable |

> ✅ **Buena práctica:** Se estabilizaron los roles a partir del Sprint 2.

---

## 6. Métricas Técnicas (DevOps)

### 6.1 Control de Versiones (Git)

| Indicador | Sprint 1 | Sprint 2 | Meta |
|-----------|----------|----------|------|
| Commits por desarrollador | No medido | No medido | 3-5 diarios |
| Pull requests creados | 0 | 0 | 2+ por semana |
| Resolución de conflictos (min) | >30 | <15 | <10 min |

### 6.2 Contenerización (Docker)

| Indicador | Estado | Observación |
|-----------|--------|--------------|
| `docker-compose.yml` funcional | ✅ Sí | Documentado en README |
| Build exitoso primer intento | 🟡 70% | Curva de aprendizaje |
| Paridad entornos | 🟡 Parcial | Mejorando |

---

## 7. Riesgos Monitoreados

| Riesgo | Probabilidad | Impacto | Mitigación | Estado |
|--------|--------------|---------|-------------|--------|
| Conflictos de merge | Alta | Alto | `git pull` diario | 🟡 Activo |
| Problemas de Docker | Media | Alto | Guías estandarizadas | 🟡 Activo |
| Reuniones largas | Baja | Medio | Cronómetro 15 min | 🟢 Controlado |

---

## 8. Cuadro de Mando Integral (Dashboard)

### 🔴 Crítico (requiere acción inmediata)
- Velocidad del equipo no definida
- Atraso en Sprint 1 (+7 días)
- Falta de estimación de tareas

### 🟡 En observación (mejorar gradualmente)
- Estabilidad de Docker
- Documentación de métricas diarias
- Duración de ceremonias no registrada

### 🟢 Saludable (mantener)
- Roles estabilizados en Sprint 2
- Funcionalidades del Sprint 2 completadas
- Documentación del proyecto actualizada

---

## 9. Recomendaciones para Sprint 3

| # | Acción | Responsable | Meta |
|---|--------|-------------|------|
| 1 | Implementar Story Points | Scrum Master | Estimar velocidad |
| 2 | Registrar duración de Daily Scrums | Todo el equipo | 15 min máx |
| 3 | Crear primer Pull Request formal | Dev Team | Flujo GitHub estándar |
| 4 | Documentar errores de Docker | Dev Team | Base de conocimiento |
| 5 | Definir métricas de calidad de código | Scrum Master | PEP8 + pruebas |

---

## 10. Apéndice: Formatos de Recolección

### Formato diario (para cada desarrollador)

```markdown
## [Nombre] - [Fecha]
- Commits realizados: [#]
- Tareas completadas: [Lista]
- Tiempo en reuniones: [min]
- Errores encontrados: [Lista]
- Merge conflicts: [Sí/No]