# Guía de Implementación - Pipeline con Seguridad Integrada

## 🎯 Objetivos del Pipeline

Este pipeline implementa un enfoque **DevSecOps** donde la seguridad está integrada desde el inicio del ciclo de desarrollo, no como una revisión posterior.

### Beneficios:
- ✅ **Detección temprana** de vulnerabilidades
- ✅ **Reducción de costos** de remediación
- ✅ **Cumplimiento** de políticas de seguridad
- ✅ **Visibilidad** completa del estado de seguridad
- ✅ **Automatización** de controles de seguridad

---

## 📊 Diagrama de Flujo del Pipeline

```
┌─────────────────────────────────────────────────────────────────┐
│                      TRIGGER (Git Push)                         │
│              Todas las ramas excepto main/master                │
└────────────────────────┬────────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────────┐
│                    STAGE 1: BUILD                               │
├─────────────────────────────────────────────────────────────────┤
│  1. Checkout código                                             │
│  2. Generar variables de entorno                                │
│  3. Compilar con Maven                                          │
│  4. Ejecutar tests unitarios                                    │
│  5. Análisis con SonarCloud (calidad de código)                 │
│  6. Publicar artefactos compilados                              │
│  7. Publicar código fuente                                      │
└────────────────────────┬────────────────────────────────────────┘
                         │
                         │ ✅ Build exitoso
                         ▼
┌─────────────────────────────────────────────────────────────────┐
│              STAGE 2: SCA (Software Composition Analysis)       │
├─────────────────────────────────────────────────────────────────┤
│  1. Descargar artefactos y código                               │
│  2. Instalar Veracode SCA Agent                                 │
│  3. Escanear dependencias (Maven, npm, etc.)                    │
│  4. Identificar librerías vulnerables                           │
│  5. Generar reporte de vulnerabilidades                         │
│  6. Evaluar contra umbrales definidos                           │
│  7. Publicar reportes SCA                                       │
└────────────────────────┬────────────────────────────────────────┘
                         │
                         │ ✅ SCA completado
                         ▼
┌─────────────────────────────────────────────────────────────────┐
│         STAGE 3: SAST (Static Application Security Testing)     │
├─────────────────────────────────────────────────────────────────┤
│  1. Descargar artefactos y código                               │
│  2. Instalar Veracode CLI                                       │
│  3. Empaquetar aplicación para análisis                         │
│  4. Upload a Veracode Platform                                  │
│  5. Ejecutar análisis estático profundo                         │
│  6. Identificar vulnerabilidades en código                      │
│  7. Generar reportes detallados                                 │
│  8. Evaluar contra políticas de seguridad                       │
│  9. Publicar reportes SAST                                      │
└────────────────────────┬────────────────────────────────────────┘
                         │
                         │ ✅ SAST completado
                         ▼
┌─────────────────────────────────────────────────────────────────┐
│              STAGE 4: DEPLOY (Actualmente comentado)            │
├─────────────────────────────────────────────────────────────────┤
│  1. Descargar artefactos aprobados                              │
│  2. Deploy a ambiente de desarrollo                             │
│  3. Smoke tests                                                 │
│  4. Notificaciones                                              │
└─────────────────────────────────────────────────────────────────┘
```

---

## 🔄 Flujo de Decisión de Seguridad

```
Build ──✓──> SCA Scan
              │
              ├──── Vulnerabilidades High? ──Yes──> ⚠️ Alerta (continúa)
              │                              No
              └──✓──> SAST Scan
                       │
                       ├──── Hallazgos Críticos? ──Yes──> ⚠️ Alerta (continúa)
                       │                           No
                       └──✓──> [Deploy - Comentado]

Configuración actual: MODO ADVERTENCIA
- No falla el build por vulnerabilidades
- Genera reportes y alertas
- Permite iteración rápida durante setup inicial

Configuración producción: MODO ESTRICTO
- Falla el build en vulnerabilidades High/Critical
- Bloquea deploy si no cumple políticas
- Requiere aprobación manual en casos excepcionales
```

---

## ⚙️ Configuración por Etapas

### 📝 FASE 1: Setup Inicial (Semana 1-2)

**Objetivo**: Establecer el pipeline y obtener baseline de seguridad

**Tareas**:
```yaml
1. ✓ Crear repositorio veracode-templates
2. ✓ Configurar credenciales de Veracode
3. ✓ Actualizar variables en Azure DevOps
4. ✓ Commit del nuevo azure-pipeline.yml
5. ✓ Ejecutar primer scan completo
6. ✓ Revisar reportes iniciales
7. ✓ Documentar hallazgos conocidos
```

**Configuración recomendada**:
```yaml
# En SCA:
failBuildOnVulnerabilities: false
vulnerabilitySeverityThreshold: 'High'

# En SAST:
failBuildOnPolicyViolation: false
waitForScanCompletion: true
```

---

### 🔧 FASE 2: Remediación (Semana 3-4)

**Objetivo**: Corregir vulnerabilidades críticas

**Tareas**:
```yaml
1. Priorizar vulnerabilidades por:
   - Severidad (Critical > High > Medium)
   - Explotabilidad
   - Exposición de la aplicación
   
2. Plan de remediación:
   - Actualizar dependencias vulnerables
   - Refactorizar código con hallazgos SAST
   - Implementar controles de seguridad
   
3. Re-escanear después de cada fix
4. Documentar excepciones justificadas
5. Establecer línea base aceptable
```

**Métricas objetivo**:
- 0 vulnerabilidades Critical
- < 5 vulnerabilidades High
- Reducción 50% de Medium

---

### 🚀 FASE 3: Endurecimiento (Semana 5-6)

**Objetivo**: Activar controles estrictos

**Tareas**:
```yaml
1. Actualizar configuración a modo estricto
2. Habilitar fail on policy violation
3. Configurar excepciones documentadas
4. Establecer SLAs de remediación
5. Capacitar al equipo
6. Descomentar stage de Deploy
```

**Configuración recomendada**:
```yaml
# En SCA:
failBuildOnVulnerabilities: true
vulnerabilitySeverityThreshold: 'High'

# En SAST:
failBuildOnPolicyViolation: true
scanTimeout: '90'  # Aumentar si es necesario
```

---

## 📋 Checklist de Implementación

### Pre-requisitos
- [ ] Cuenta de Veracode activa con licencias disponibles
- [ ] Permisos de administrador en Azure DevOps
- [ ] Repositorio `devsecops-scan/veracode-templates` creado
- [ ] Variables de grupo configuradas
- [ ] Equipo capacitado en conceptos básicos de seguridad

### Setup de Veracode
- [ ] API credentials generadas
- [ ] Aplicación registrada en Veracode Platform
- [ ] Sandbox de desarrollo creado
- [ ] Políticas de seguridad definidas
- [ ] Umbrales de vulnerabilidades establecidos

### Configuración del Pipeline
- [ ] Templates de SCA y SAST creados
- [ ] Referencias a repositorios correctas
- [ ] Variables secretas configuradas (API keys)
- [ ] Timeouts ajustados según tamaño del proyecto
- [ ] Notificaciones configuradas

### Validación
- [ ] Pipeline ejecuta sin errores
- [ ] Reportes SCA generados correctamente
- [ ] Reportes SAST generados correctamente
- [ ] Artefactos publicados correctamente
- [ ] Métricas visibles en Azure DevOps
- [ ] Links a Veracode Platform funcionando

### Documentación
- [ ] Proceso de remediación documentado
- [ ] Políticas de seguridad compartidas
- [ ] Runbook de troubleshooting creado
- [ ] Responsables asignados
- [ ] SLAs definidos

---

## 🎓 Mejores Prácticas

### 1. Gestión de Vulnerabilidades

```yaml
Priorización:
  1. Critical/High + Explotable = URGENTE (24-48h)
  2. Critical/High + No explotable = ALTA (1 semana)
  3. Medium + Explotable = MEDIA (2 semanas)
  4. Medium/Low = BAJA (Sprint planning)

Proceso:
  - Crear tickets de remediación
  - Asignar owners
  - Establecer deadlines
  - Trackear progreso
  - Validar fixes con re-scan
```

### 2. Gestión de Excepciones

```yaml
Criterios para excepciones:
  - Falso positivo verificado
  - Riesgo mitigado por controles compensatorios
  - Costo de remediación desproporcionado
  - Vulnerabilidad no explotable en contexto

Proceso:
  1. Documentar justificación técnica
  2. Aprobación de security team
  3. Establecer fecha de revisión
  4. Configurar exclusión en Veracode
  5. Monitorear cambios de contexto
```

### 3. Optimización de Scans

```yaml
Reducir tiempo de ejecución:
  - Usar caché de dependencias
  - Ejecutar scans incrementales cuando sea posible
  - Paralelizar donde aplique
  - Ajustar scope del análisis

Ejecutar scans completos en:
  - Pull requests a main/master
  - Releases
  - Nightly builds
  - On-demand cuando sea necesario
```

### 4. Integración con Workflow

```yaml
Branch Strategy:
  feature/* → Build + SCA (rápido)
  develop   → Build + SCA + SAST (completo)
  main      → Build + SCA + SAST + Deploy

Pull Request:
  - Bloquear merge si hay vulnerabilidades críticas
  - Requerir aprobación de security en excepciones
  - Validar que fixes no introduzcan nuevas vulnerabilidades
```

---

## 🔍 Monitoreo y Métricas

### KPIs Recomendados

```yaml
Métricas de Seguridad:
  - Número de vulnerabilidades por severidad
  - Tiempo medio de remediación
  - Porcentaje de vulnerabilidades remedidas en SLA
  - Tasa de falsos positivos
  - Cobertura de análisis

Métricas de Proceso:
  - Tiempo de ejecución de scans
  - Tasa de éxito de builds
  - Número de excepciones aprobadas
  - Deuda técnica de seguridad
```

### Dashboards

```yaml
Dashboard 1: Estado Actual
  - Vulnerabilidades abiertas por severidad
  - Top 10 librerías vulnerables
  - Tendencia de hallazgos (30 días)
  
Dashboard 2: Progreso
  - Vulnerabilidades remedidas
  - Tiempo de remediación promedio
  - SLA compliance
  
Dashboard 3: Compliance
  - Cobertura de scans
  - Políticas violadas
  - Excepciones activas
```

---

## 🚨 Troubleshooting Común

### Problema: Scan SCA toma demasiado tiempo

**Solución**:
```bash
# Reducir scope del análisis
- Excluir directorios no necesarios (test, docs)
- Analizar solo dependencias productivas
- Usar caché de resolución de dependencias

# En el template SCA:
srcclr scan \
  --skip