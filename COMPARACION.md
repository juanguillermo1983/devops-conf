# Comparación: Pipeline Original vs Pipeline Actualizado

## 📊 Comparación Visual

```
PIPELINE ORIGINAL (azure-pipeline.yml antiguo)
════════════════════════════════════════════════
┌─────────────────────────────────────────┐
│  Trigger: Todas las ramas               │
│  Exclude: main, master                  │
└─────────────────────────────────────────┘
              │
              ▼
┌─────────────────────────────────────────┐
│  STAGE: Build                           │
│  ┌───────────────────────────────────┐ │
│  │ 1. Generate env file (DevopsRepo) │ │
│  │ 2. Maven + SonarCloud             │ │
│  │ 3. Publish artifacts              │ │
│  └───────────────────────────────────┘ │
└─────────────────────────────────────────┘
              │
              ▼
┌─────────────────────────────────────────┐
│  STAGE: Deploy                          │
│  ┌───────────────────────────────────┐ │
│  │ 1. Download artifacts             │ │
│  │ 2. Deploy to dev                  │ │
│  └───────────────────────────────────┘ │
└─────────────────────────────────────────┘

════════════════════════════════════════════════
PIPELINE NUEVO (azure-pipeline.yml actualizado)
════════════════════════════════════════════════
┌─────────────────────────────────────────┐
│  Trigger: Todas las ramas               │
│  Exclude: main, master                  │
└─────────────────────────────────────────┘
              │
              ▼
┌─────────────────────────────────────────┐
│  STAGE: Build                           │
│  ┌───────────────────────────────────┐ │
│  │ 1. Maven compile (build.yml)      │ │
│  │ 2. Verify WAR                     │ │
│  │ 3. Publish artifacts              │ │
│  │ 4. Publish source code            │ │
│  │ 5. Publish POM                    │ │
│  └───────────────────────────────────┘ │
└─────────────────────────────────────────┘
              │
              ▼
┌─────────────────────────────────────────┐
│  STAGE: SCA Scan (NUEVO) 🆕             │
│  ┌───────────────────────────────────┐ │
│  │ 1. Download source & POM          │ │
│  │ 2. Install Veracode SCA Agent     │ │
│  │ 3. Scan dependencies              │ │
│  │ 4. Generate vulnerability report  │ │
│  │ 5. Publish SCA reports            │ │
│  └───────────────────────────────────┘ │
└─────────────────────────────────────────┘
              │
              ▼
┌─────────────────────────────────────────┐
│  STAGE: SAST Scan (NUEVO) 🆕            │
│  ┌───────────────────────────────────┐ │
│  │ 1. Download artifacts & source    │ │
│  │ 2. Install Veracode CLI           │ │
│  │ 3. Package for SAST               │ │
│  │ 4. Upload & scan                  │ │
│  │ 5. Analyze results                │ │
│  │ 6. Publish SAST reports           │ │
│  └───────────────────────────────────┘ │
└─────────────────────────────────────────┘
              │
              ▼
┌─────────────────────────────────────────┐
│  STAGE: Deploy (COMENTADO) ⚠️           │
│  ┌───────────────────────────────────┐ │
│  │ # Deshabilitado temporalmente     │ │
│  │ # Habilitar después de validar    │ │
│  └───────────────────────────────────┘ │
└─────────────────────────────────────────┘
```

---

## 🔄 Cambios Detallados

### STAGE: Build

| Aspecto | Original | Actualizado |
|---------|----------|-------------|
| **Compilación** | Maven + SonarCloud | Maven (del build.yml) |
| **Variables env** | Generate env file template | Variables de grupos |
| **JDK** | Via template | JDK 17 directo |
| **POM** | `$(mavenPomFile)` variable | `prjConciliaciones/pom.xml` |
| **Goals** | `$(mavenGoals)` variable | `clean package` |
| **Artefacto** | `$(mavenTargetDirectory)` | `prjcbc.war` verificado |
| **SonarCloud** | ✅ Integrado | ❌ Eliminado |
| **Calidad código** | SonarCloud | No incluido |
| **Source code** | No publicado | ✅ Publicado para scans |
| **POM file** | No publicado | ✅ Publicado para SCA |

### STAGE: SCA Scan (NUEVO)

| Característica | Descripción |
|----------------|-------------|
| **Propósito** | Análisis de dependencias y librerías |
| **Herramienta** | Veracode SCA (SourceClear) |
| **Input** | Código fuente + POM.xml |
| **Output** | Reporte de vulnerabilidades en dependencias |
| **Falla build** | No (modo testing) |
| **Umbral** | High severity |
| **Artifacts** | sca-security-reports/ |

### STAGE: SAST Scan (NUEVO)

| Característica | Descripción |
|----------------|-------------|
| **Propósito** | Análisis estático de código fuente |
| **Herramienta** | Veracode SAST |
| **Input** | WAR + código fuente + classes |
| **Output** | Reporte de problemas de seguridad |
| **Falla build** | No (modo testing) |
| **Timeout** | 60 minutos |
| **Artifacts** | sast-security-reports/ |

### STAGE: Deploy

| Aspecto | Original | Actualizado |
|---------|----------|-------------|
| **Estado** | ✅ Habilitado | ⚠️ Comentado |
| **Razón** | N/A | Validar seguridad primero |
| **Dependencia** | Build | SAST_Scan |
| **Cuándo habilitar** | N/A | Después de validar reportes |

---

## 📦 Artefactos Generados

### Pipeline Original
```
Artifacts/
└── {Build.BuildId}-dev/
    └── [archivos compilados]
```

### Pipeline Actualizado
```
Artifacts/
├── {Build.BuildId}-artifacts/
│   └── prjcbc.war
├── source-code/
│   └── [código completo]
├── pom-file/
│   └── pom.xml
├── sca-security-reports/
│   ├── sca-report.json
│   ├── high-vulnerabilities.txt
│   ├── medium-vulnerabilities.txt
│   └── low-vulnerabilities.txt
└── sast-security-reports/
    ├── sast-report.json
    ├── very-high-findings.txt
    ├── high-findings.txt
    ├── medium-findings.txt
    └── low-findings.txt
```

---

## 🔧 Variables Requeridas

### Pipeline Original
```yaml
# De: pipeline-S701-Veracode-Pipelines-variables
- vmImageName
- sonarCloudServiceConnection
- sonarCloudOrganizationName
- sonarCloudProjectKey
- sonarCloudProjectName
- mavenPomFile
- mavenGoals
- mavenOptions
- mavenTestResultsPattern
- mavenTargetDirectory
- jacocoXmlReportPath
- javaVersion
- environmentName
- azureDevOpsOrganizationName
- azureDevOpsProjectName
- azureDevOpsEnvGroupName
```

### Pipeline Actualizado
```yaml
# De: pipeline-S701-Veracode-Pipelines-variables (SIMPLIFICADO)
- veracodeApiId          # 🆕 NUEVO - REQUERIDO
- veracodeApiKey         # 🆕 NUEVO - REQUERIDO

# De: EAP-INT-Desa-vars (YA EXISTENTE)
- MAVEN_PROJECT_ENV
- MAVEN_PROJECT_FINALNAME
- MAVEN_PROJECT_EXTENSION

# Eliminadas:
- sonarCloud* (todas)
- azureDevOps* (todas)
- maven* específicas (se usan valores fijos)
```

---

## 📚 Repositorios Referenciados

### Pipeline Original
```yaml
resources:
  repositories:
  - repository: DevopsRepo
    name: Inovabiz_Demos/devops-resources
    ref: refs/heads/master
```

### Pipeline Actualizado
```yaml
resources:
  repositories:
  - repository: VeracodeRepo
    name: devsecops-scan/veracode-templates
    ref: refs/heads/master
```

---

## ⏱️ Tiempo de Ejecución Estimado

### Pipeline Original
```
Build (Maven + SonarCloud): 5-10 minutos
Deploy: 2-5 minutos
────────────────────────────────────────
TOTAL: 7-15 minutos
```

### Pipeline Actualizado
```
Build (Maven): 3-5 minutos
SCA Scan: 5-10 minutos
SAST Scan: 15-30 minutos (primera vez: 30-60 min)
────────────────────────────────────────
TOTAL: 23-45 minutos (primera vez: 48-75 min)
```

**Nota**: Los scans de seguridad son más lentos pero proporcionan valor crítico.

---

## 🎯 Propósito de Cada Stage

### Original

| Stage | Propósito |
|-------|-----------|
| Build | Compilar + Análisis de calidad (SonarCloud) |
| Deploy | Desplegar a desarrollo |

**Enfoque**: Velocidad de deployment

### Actualizado

| Stage | Propósito |
|-------|-----------|
| Build | Compilar aplicación |
| SCA | Identificar vulnerabilidades en dependencias |
| SAST | Identificar problemas de seguridad en código |
| Deploy | Desplegar (solo después de validar seguridad) |

**Enfoque**: Seguridad antes de deployment (DevSecOps)

---

## ✅ Ventajas del Pipeline Actualizado

1. **Seguridad Integrada**
   - Detecta vulnerabilidades antes del deploy
   - Análisis completo de dependencias
   - Análisis estático de código

2. **Simplificación**
   - Menos dependencias externas
   - Menos variables requeridas
   - Compilación más directa

3. **Visibilidad**
   - Reportes detallados de seguridad
   - Métricas de vulnerabilidades
   - Trazabilidad completa

4. **Compliance**
   - Cumple estándares de seguridad
   - Auditable
   - Evidencia documentada

5. **Flexibilidad**
   - Configuración por umbrales
   - Modo testing vs producción
   - Deploy controlado

---

## ⚠️ Consideraciones del Pipeline Actualizado

1. **Tiempo de Ejecución**
   - ⏱️ Más lento (especialmente primera vez)
   - Justificado por valor de seguridad
   - Optimizable con configuración

2. **Aprendizaje**
   - 📚 Requiere entender reportes de Veracode
   - Curva de aprendizaje moderada
   - Documentación completa incluida

3. **Costos**
   - 💰 Requiere licencias de Veracode
   - Inversión en seguridad
   - ROI en reducción de riesgos

4. **Mantenimiento**
   - 🔧 Revisar y remediar vulnerabilidades
   - Proceso continuo
   - Parte del ciclo DevSecOps

---

## 🚀 Migración Paso a Paso

```bash
PASO 1: Backup
───────────────
# Guardar pipeline actual
git checkout -b backup-pipeline-original
git add azure-pipeline.yml
git commit -m "Backup: pipeline original"

PASO 2: Preparar Veracode
───────────────
# Obtener credenciales
# Configurar variables en Azure DevOps
# Crear repositorio veracode-templates

PASO 3: Implementar Nuevo Pipeline
───────────────
git checkout main
# Reemplazar azure-pipeline.yml con el nuevo
git add azure-pipeline.yml
git commit -m "feat: Add security scanning (SCA + SAST)"
git push

PASO 4: Primera Ejecución
───────────────
# Monitorear ejecución
# Revisar logs de cada stage
# Descargar reportes

PASO 5: Análisis Inicial
───────────────
# Revisar sca-security-reports
# Revisar sast-security-reports
# Documentar hallazgos

PASO 6: Plan de Remediación
───────────────
# Priorizar vulnerabilidades
# Crear tickets
# Asignar responsables

PASO 7: Activar Producción
───────────────
# Cambiar failBuild a true
# Descomentar Deploy
# Configurar notificaciones
```

---

## 📊 Comparación de Salidas

### Pipeline Original - Log Final
```
✅ Build completed
✅ SonarCloud analysis completed
✅ Deploy to dev completed

Total duration: 12 minutes
```

### Pipeline Actualizado - Log Final
```
============================================
   ANÁLISIS DE SEGURIDAD COMPLETADO
============================================
Build ID: 12345
Branch: feature/security
Commit: abc123def

✅ Build: Compilación exitosa
✅ SCA: Análisis de dependencias completado
✅ SAST: Análisis estático completado

📊 Reportes disponibles en los artefactos:
   - sca-security-reports
   - sast-security-reports

🔗 Revisa los reportes detallados en Veracode Platform
============================================

Total duration: 38 minutes
```

---

## 🎓 Conclusión

### Pipeline Original
- ✅ Rápido
- ✅ Simple
- ✅ Análisis de calidad de código
- ❌ Sin análisis de seguridad
- ❌ Deploy sin validación de seguridad

### Pipeline Actualizado
- ✅ Seguridad integrada (SCA + SAST)
- ✅ Análisis completo de vulnerabilidades
- ✅ Deploy controlado por seguridad
- ✅ Compliance y auditoría
- ⚠️ Más tiempo de ejecución
- ⚠️ Requiere gestión de vulnerabilidades

---

**Recomendación**: El pipeline actualizado es ideal para:
- Aplicaciones en producción
- Requisitos de compliance
- Estándares de seguridad estrictos
- Ambientes regulados
- Equipos maduros en DevSecOps

---

**Versión**: 2.0  
**Fecha**: Noviembre 2025  
**Cambios**: Build + Security (SCA + SAST)  
**Estado**: ✅ Listo para implementar
