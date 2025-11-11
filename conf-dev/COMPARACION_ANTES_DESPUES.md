# 📊 Comparación: ANTES vs AHORA (Corregido)

## Resumen Ejecutivo

✅ **MANTENIDO**: SonarCloud (análisis de calidad de código)
✅ **AGREGADO**: Veracode SCA (análisis de dependencias)
✅ **AGREGADO**: Veracode SAST (análisis de seguridad del código)
✅ **MANTENIDA**: Estructura original de triggers y stages

---

## 🔍 Pipeline DEV - Comparación Detallada

### ANTES (azure-pipeline.yml de referencia)

```yaml
trigger:
  branches:
    include: '*'
    exclude: main, master

stages:
- stage: Build
  steps:
  - template: /helpers/generate-env-file-v3.yml@DevopsRepo
    # Genera application.properties con variables de DEV
  
  - template: /builders/java-maven-build-sonar.yml@DevopsRepo
    # Maven build + SonarCloud
    # Analiza: Calidad de código, code smells, bugs
    # Tests: -Dmaven.test.failure.ignore=true

  - task: PublishBuildArtifacts@1
    # Publica artefacto

- stage: Deploy
  # Deploy a DEV
```

### AHORA CORREGIDO (azure-pipeline.yml)

```yaml
trigger:
  branches:
    include: '*'
    exclude: main, master

stages:
- stage: Build
  steps:
  - template: /helpers/generate-env-file-v3.yml@DevopsRepo
    # ✅ IGUAL: Genera application.properties con variables de DEV
  
  # ➕ NUEVO: Veracode SCA (ANTES del build)
  - template: veracode-sca-scan.yml@DevSecOpsRepo
    parameters:
      failBuildOnResults: false  # ⚠️ Informativo en DEV
  
  - template: /builders/java-maven-build-sonar.yml@DevopsRepo
    # ✅ MANTENIDO: Maven build + SonarCloud
    # ✅ IGUAL: Tests con -Dmaven.test.failure.ignore=true
  
  - task: PublishBuildArtifacts@1
    # ✅ IGUAL: Publica artefacto

# ➕ NUEVO STAGE: Security Analysis
- stage: SecurityScan
  steps:
  - template: veracode-sast-scan.yml@DevSecOpsRepo
    parameters:
      failBuildOnPolicyViolation: false  # ⚠️ Informativo en DEV
      sandboxName: '$(Build.SourceBranchName)'  # Usa sandbox por rama

- stage: Deploy
  # ✅ IGUAL: Deploy a DEV
```

---

## 📋 Tabla Comparativa por Ambiente

### Pipeline DEV (azure-pipeline.yml)

| Característica | ANTES | AHORA CORREGIDO |
|---------------|-------|-----------------|
| **Trigger** | Ramas ≠ main/master | ✅ IGUAL |
| **Generate Env** | ✅ Sí (.dev) | ✅ IGUAL |
| **Veracode SCA** | ❌ No | ✅ **AGREGADO** (informativo) |
| **SonarCloud** | ✅ Sí | ✅ **MANTENIDO** |
| **Maven Build** | ✅ Sí | ✅ IGUAL |
| **Tests** | Ignorar fallos | ✅ IGUAL |
| **Veracode SAST** | ❌ No | ✅ **AGREGADO** (informativo) |
| **Deploy** | ✅ DEV | ✅ IGUAL |

### Pipeline QA (azure-pipelines-qa.yml)

| Característica | ANTES | AHORA CORREGIDO |
|---------------|-------|-----------------|
| **Trigger** | Manual | ✅ IGUAL |
| **Generate Env** | ✅ Sí (.qa) | ✅ IGUAL |
| **Veracode SCA** | ❌ No | ✅ **AGREGADO** (informativo) |
| **SonarCloud** | ✅ Sí | ✅ **MANTENIDO** |
| **Maven Build** | ✅ Sí | ✅ IGUAL |
| **Tests** | Ignorar fallos | ✅ IGUAL |
| **Veracode SAST** | ❌ No | ✅ **AGREGADO** (falla si viola políticas) |
| **Deploy** | ✅ QA | ✅ IGUAL |

### Pipeline PROD (azure-pipelines-prod.yml)

| Característica | ANTES | AHORA CORREGIDO |
|---------------|-------|-----------------|
| **Trigger** | main/master | ✅ IGUAL |
| **Generate Env** | ✅ Sí (.prod) | ✅ IGUAL |
| **Veracode SCA** | ❌ No | ✅ **AGREGADO** (falla si crítico) |
| **SonarCloud** | ✅ Sí | ✅ **MANTENIDO** |
| **Maven Build** | ✅ Sí | ✅ IGUAL |
| **Tests** | NO ignorar fallos | ✅ IGUAL |
| **Veracode SAST** | ❌ No | ✅ **AGREGADO** (falla si viola políticas) |
| **Deploy** | ✅ PROD | ✅ IGUAL |

---

## 🔄 Secuencia de Ejecución

### ANTES
```
1. Generate Env File
2. Maven Build + SonarCloud
   ├─ Compile
   ├─ Test
   ├─ SonarCloud Analysis
   └─ Package
3. Publish Artifacts
4. Deploy
```

### AHORA CORREGIDO
```
1. Generate Env File
2. Veracode SCA ←─── NUEVO
   └─ Análisis de dependencias
3. Maven Build + SonarCloud ←─── MANTENIDO
   ├─ Compile
   ├─ Test
   ├─ SonarCloud Analysis
   └─ Package
4. Publish Artifacts
5. Veracode SAST ←─── NUEVO
   └─ Análisis de código compilado
6. Deploy
```

---

## 🎯 Lo que se ANALIZA ahora

### 1. SonarCloud (MANTENIDO)
```
✅ Calidad de código (code smells)
✅ Bugs potenciales
✅ Vulnerabilidades conocidas
✅ Code coverage (JaCoCo)
✅ Duplicación de código
✅ Complejidad ciclomática
✅ Technical debt
```

### 2. Veracode SCA (NUEVO)
```
✅ Vulnerabilidades en dependencias (CVEs)
✅ Librerías desactualizadas
✅ Licencias de componentes
✅ Supply chain risks
✅ Análisis de pom.xml
```

### 3. Veracode SAST (NUEVO)
```
✅ SQL Injection
✅ Cross-Site Scripting (XSS)
✅ Path Traversal
✅ Command Injection
✅ XML External Entities (XXE)
✅ Insecure Deserialization
✅ Hardcoded Credentials
✅ Y muchos más...
```

---

## 💡 Ventajas de la Nueva Configuración

### Seguridad en Capas
```
Capa 1: Veracode SCA
  └─> Protege contra vulnerabilidades en librerías de terceros
  
Capa 2: SonarCloud
  └─> Asegura calidad y detecta bugs comunes
  
Capa 3: Veracode SAST
  └─> Detecta vulnerabilidades de seguridad en tu código
```

### Sin Duplicación
- SonarCloud y Veracode tienen diferentes enfoques y se complementan
- SonarCloud: Calidad + algunas vulnerabilidades básicas
- Veracode SCA: Vulnerabilidades en dependencias (CVEs)
- Veracode SAST: Análisis profundo de seguridad en código

### Ejemplo Real
```
Commit → feature/nueva-funcionalidad
    ↓
Pipeline DEV ejecuta:
    ↓
1. Veracode SCA encuentra:
   ⚠️ Log4j 2.14.0 tiene CVE-2021-44228 (Critical)
   
2. Maven Build + SonarCloud encuentra:
   ⚠️ 3 code smells
   ⚠️ Coverage: 67% (debería ser 80%)
   
3. Veracode SAST encuentra:
   ⚠️ Posible SQL Injection en UserController.java:45
   
Resultado: Build completa pero con warnings
Acción: Desarrollador revisa y corrige antes de QA
```

---

## 🚦 Comportamiento por Ambiente

### DEV (azure-pipeline.yml)
```yaml
Trigger: Automático en push a cualquier rama (excepto main/master)

Veracode SCA:  ⚠️  Warning (no falla)
SonarCloud:    ⚠️  Warning (no falla)
Veracode SAST: ⚠️  Warning (no falla)
Tests Maven:   ⚠️  Puede fallar (se ignoran)

Deploy: ✅ Automático a DEV

Propósito: Desarrollo rápido con feedback de seguridad
```

### QA (azure-pipelines-qa.yml)
```yaml
Trigger: Manual

Veracode SCA:  ⚠️  Warning (no falla)
SonarCloud:    ⚠️  Warning (no falla)
Veracode SAST: 🔴 FALLA si viola políticas
Tests Maven:   ⚠️  Puede fallar (se ignoran)

Deploy: ✅ Automático a QA (solo si SAST pasa)

Propósito: Validación de seguridad antes de PROD
```

### PROD (azure-pipelines-prod.yml)
```yaml
Trigger: Automático en push a main/master

Veracode SCA:  🔴 FALLA si vulnerabilidades críticas
SonarCloud:    ⚠️  Warning (pero se revisa)
Veracode SAST: 🔴 FALLA si viola políticas
Tests Maven:   🔴 FALLA si tests fallan

Deploy: ⏸️  Espera aprobaciones (mínimo 2)

Propósito: Máxima seguridad para producción
```

---

## 📝 Variables Necesarias

### Nuevas Variables para Veracode

Agregar al Variable Group: `pipeline-S701-Veracode-Pipelines-variables`

```yaml
# Service Connection
veracodeServiceConnection: 'veracode-conciliaciones'

# Application Names
veracodeAppName: 'Conciliaciones'
  # Se usará como: 
  # - Conciliaciones-DEV
  # - Conciliaciones-QA
  # - Conciliaciones-PROD

# Secrets (ya existentes si configuraste Veracode)
VERACODE_API_ID: '***'
VERACODE_API_KEY: '***'
VERACODE_SCA_TOKEN: '***'
```

### Variables de SonarCloud (YA EXISTEN)

```yaml
# Estas variables YA DEBERÍAN EXISTIR en tu Variable Group
sonarCloudServiceConnection: '...'
sonarCloudOrganizationName: '...'
sonarCloudProjectKey: '...'
sonarCloudProjectName: '...'
```

---

## ⚙️ Integración con el Template DevopsRepo

Los pipelines usan el template existente de DevopsRepo:

```yaml
- template: /builders/java-maven-build-sonar.yml@DevopsRepo
```

Este template **YA EXISTE** en tu repositorio `Inovabiz_Demos/devops-resources` y hace:
- Setup de Maven
- Setup de SonarCloud
- Ejecución de tests
- Análisis de SonarCloud
- Generación de reportes JaCoCo
- Package del artefacto

**NO necesitas modificar este template**, solo lo usamos.

---

## 🎯 Respuesta a tu Pregunta Original

### ¿Se mantiene que cualquier commit o PR a ramas diferentes de main/master ejecutan escaneos de seguridad SCA + SonarCloud?

✅ **SÍ, EXACTAMENTE**

**ANTES**:
- Commit a feature/* → Pipeline DEV → SonarCloud ✅

**AHORA CORREGIDO**:
- Commit a feature/* → Pipeline DEV → Veracode SCA ✅ + SonarCloud ✅ + Veracode SAST ✅

### Secuencia Completa

```
Developer hace commit a feature/nueva-funcionalidad
         ↓
Pipeline DEV se ejecuta AUTOMÁTICAMENTE
         ↓
┌────────────────────────────────────────┐
│ Stage 1: Build                         │
│ ├─ Generate Env File                   │
│ ├─ Veracode SCA (dependencias) ⚠️      │
│ ├─ Maven + SonarCloud (calidad) ⚠️     │
│ └─ Publish Artifacts                   │
└────────────────────────────────────────┘
         ↓
┌────────────────────────────────────────┐
│ Stage 2: Security Scan                 │
│ └─ Veracode SAST (código) ⚠️           │
└────────────────────────────────────────┘
         ↓
┌────────────────────────────────────────┐
│ Stage 3: Deploy                        │
│ └─ Deploy a DEV ✅                     │
└────────────────────────────────────────┘

Resultado: 
- Build completa con 3 análisis de seguridad
- Developer recibe feedback en Azure DevOps
- Warnings no bloquean deploy a DEV
```

---

## 🔄 Flujo de Trabajo Completo

```
1. Developer trabaja en feature/nueva-funcionalidad
   └─> Hace commits locales

2. Push a Azure DevOps
   └─> Pipeline DEV se ejecuta AUTOMÁTICAMENTE
       ├─ Veracode SCA analiza pom.xml
       ├─ SonarCloud analiza código
       └─ Veracode SAST analiza .war
       
3. Developer revisa resultados
   ├─ Dashboard de SonarCloud
   ├─ Reportes de Veracode SCA
   └─ Reportes de Veracode SAST
   
4. Si hay issues, Developer corrige
   └─> Hace nuevo commit
       └─> Pipeline se ejecuta de nuevo

5. Cuando todo está OK
   └─> Developer ejecuta Pipeline QA MANUALMENTE
       └─> QA tiene validaciones más estrictas

6. Si QA pasa
   └─> Developer crea PR a main
       └─> Code Review
           └─> Merge a main
               └─> Pipeline PROD se ejecuta AUTOMÁTICAMENTE
```

---

## 📊 Resumen de Cambios

### ✅ LO QUE SE MANTUVO
- Triggers (automático en feature/*, manual en QA, automático en main)
- SonarCloud (calidad de código)
- Structure de stages (Build → Deploy)
- Generate env file
- Maven build process
- Manejo de tests por ambiente

### ➕ LO QUE SE AGREGÓ
- Veracode SCA (análisis de dependencias)
- Veracode SAST (análisis de seguridad)
- Stage adicional: SecurityScan
- Configuración por ambiente (DEV/QA/PROD)
- Sandboxes de Veracode por rama

### ❌ LO QUE NO CAMBIÓ
- Nombres de los archivos (azure-pipeline.yml, azure-pipelines-qa.yml, azure-pipelines-prod.yml)
- Estructura de directorios del proyecto
- Variables existentes
- Templates de DevopsRepo
- Proceso de deploy

---

## 🎉 Conclusión

Ahora tienes **TRIPLE CAPA DE SEGURIDAD** sin perder nada de lo que tenías antes:

1. **Veracode SCA**: Protege contra vulnerabilidades en librerías de terceros
2. **SonarCloud**: Asegura calidad y detecta bugs comunes  
3. **Veracode SAST**: Detecta vulnerabilidades de seguridad en tu código

Todo ejecutándose automáticamente en cada commit a ramas de desarrollo! 🚀
