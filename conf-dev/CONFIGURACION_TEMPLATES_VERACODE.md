# 🔧 Configuración Detallada: Templates Veracode y Paso de Artefactos

## 📋 Índice
1. [Cómo Funcionan los Templates](#cómo-funcionan-los-templates)
2. [Template: veracode-sca-scan.yml](#template-veracode-sca-scanyml)
3. [Template: veracode-sast-scan.yml](#template-veracode-sast-scanyml)
4. [Cómo se Pasa la Compilación](#cómo-se-pasa-la-compilación)
5. [Configuración Paso a Paso](#configuración-paso-a-paso)
6. [Ajustes y Personalización](#ajustes-y-personalización)

---

## 🎯 Cómo Funcionan los Templates

### Concepto General

Los templates son archivos YAML reutilizables que encapsulan tareas comunes. En lugar de copiar el mismo código en cada pipeline, lo defines una vez y lo llamas donde lo necesites.

```
┌─────────────────────────────────────────────────────────────┐
│  Repositorio: devsecops/veracode-templates                  │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  veracode-sca-scan.yml                               │   │
│  │  (Template centralizado)                             │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
                        ↓ importado por
┌─────────────────────────────────────────────────────────────┐
│  Repositorio: conciliaciones                                │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  azure-pipeline.yml                                  │   │
│  │  - template: veracode-sca-scan.yml@DevSecOpsRepo     │   │
│  │    parameters:                                       │   │
│  │      veracodeConnection: '...'                       │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

---

## 🔍 Template: veracode-sca-scan.yml

### ¿Qué Hace?

**SCA (Software Composition Analysis)** analiza las dependencias de tu proyecto (librerías de terceros) en busca de vulnerabilidades conocidas (CVEs).

### ¿Necesita Compilación?

**❌ NO** - Veracode SCA analiza el archivo `pom.xml` directamente, NO necesita el código compilado.

### Contenido del Template

```yaml
# veracode-sca-scan.yml
parameters:
- name: veracodeConnection
  type: string
  displayName: 'Veracode Service Connection'
  
- name: projectPath
  type: string
  displayName: 'Ruta del proyecto a analizar'
  default: '$(System.DefaultWorkingDirectory)'

- name: srcAutoScanType
  type: string
  displayName: 'Tipo de escaneo automático'
  default: 'maven'
  values:
    - maven
    - gradle
    - npm
    - pip

- name: failBuildOnResults
  type: boolean
  displayName: 'Fallar build si se encuentran vulnerabilidades críticas'
  default: false

steps:
# Instalar Veracode SCA Agent
- script: |
    echo "Descargando Veracode SCA Agent..."
    curl -sSL https://download.sourceclear.com/ci.sh | bash -s scan ${{ parameters.projectPath }} \
      --update-advisor \
      --allow-dirty
  displayName: 'Veracode SCA - Análisis de Dependencias'
  env:
    SRCCLR_API_TOKEN: $(VERACODE_SCA_TOKEN)
  continueOnError: ${{ not(parameters.failBuildOnResults) }}

# Publicar resultados
- task: PublishBuildArtifacts@1
  displayName: 'Publicar Resultados SCA'
  inputs:
    pathToPublish: '$(System.DefaultWorkingDirectory)/veracode-sca-results'
    artifactName: 'veracode-sca-results'
  condition: always()
```

### Cómo se Usa en el Pipeline

```yaml
# En azure-pipeline.yml
stages:
- stage: Build
  steps:
  # 1. Generate env file
  - template: /helpers/generate-env-file-v3.yml@DevopsRepo
  
  # 2. Veracode SCA (ANTES de compilar)
  - template: veracode-sca-scan.yml@DevSecOpsRepo
    parameters:
      veracodeConnection: '$(veracodeServiceConnection)'
      projectPath: '$(System.DefaultWorkingDirectory)/prjConciliaciones'
      srcAutoScanType: 'maven'
      failBuildOnResults: false  # En DEV no falla
  
  # 3. Maven build + SonarCloud (DESPUÉS de SCA)
  - template: /builders/java-maven-build-sonar.yml@DevopsRepo
```

### Qué Analiza

```
prjConciliaciones/
├── pom.xml  ←───── Veracode SCA lee este archivo
│   └── Busca todas las dependencias:
│       <dependency>
│         <groupId>org.springframework.boot</groupId>
│         <artifactId>spring-boot-starter-web</artifactId>
│         <version>2.5.0</version>  ←─ Verifica CVEs
│       </dependency>
```

### Resultado

```
Veracode SCA Report:
├─ ⚠️  Log4j 2.14.0 → CVE-2021-44228 (Critical)
├─ ⚠️  Jackson 2.9.8 → CVE-2020-25649 (High)
└─ ✅ Spring Boot 2.5.0 → No vulnerabilities
```

---

## 🔒 Template: veracode-sast-scan.yml

### ¿Qué Hace?

**SAST (Static Application Security Testing)** analiza tu código compilado en busca de vulnerabilidades de seguridad (SQL injection, XSS, etc.).

### ¿Necesita Compilación?

**✅ SÍ** - Veracode SAST analiza el artefacto compilado (`.war`, `.jar`, `.ear`), NO el código fuente.

### Contenido del Template

```yaml
# veracode-sast-scan.yml
parameters:
- name: veracodeConnection
  type: string
  displayName: 'Veracode Service Connection'
  
- name: applicationName
  type: string
  displayName: 'Nombre de la aplicación en Veracode'
  
- name: artifactPath
  type: string
  displayName: 'Ruta del artefacto a escanear'
  
- name: scanTimeout
  type: number
  displayName: 'Timeout del escaneo en minutos'
  default: 120

- name: criticality
  type: string
  displayName: 'Criticidad de la aplicación'
  default: 'Medium'
  values:
    - VeryHigh
    - High
    - Medium
    - Low
    - VeryLow

- name: failBuildOnPolicyViolation
  type: boolean
  displayName: 'Fallar build si viola políticas de seguridad'
  default: false

- name: sandboxName
  type: string
  displayName: 'Nombre del Sandbox (opcional para dev/qa)'
  default: ''

steps:
# Preparar artefacto para Veracode
- task: CopyFiles@2
  displayName: 'Copiar artefacto para escaneo'
  inputs:
    sourceFolder: '${{ parameters.artifactPath }}'
    contents: |
      **/*.war
      **/*.jar
      **/*.ear
    targetFolder: '$(Build.ArtifactStagingDirectory)/veracode'

# Upload and Scan con Veracode
- task: Veracode@3
  displayName: 'Veracode SAST - Escaneo Estático'
  inputs:
    ConnectionDetailsSelection: 'Service Connection'
    AnalysisService: '${{ parameters.veracodeConnection }}'
    veracodeAppProfile: '${{ parameters.applicationName }}'
    version: '$(Build.BuildNumber)'
    filepath: '$(Build.ArtifactStagingDirectory)/veracode'
    failBuildIfUploadAndScanBuildStepFails: ${{ parameters.failBuildOnPolicyViolation }}
    importResults: true
    failBuildOnPolicyFail: ${{ parameters.failBuildOnPolicyViolation }}
    maximumWaitTime: '${{ parameters.scanTimeout }}'
    ${{ if ne(parameters.sandboxName, '') }}:
      sandboxName: '${{ parameters.sandboxName }}'

# Descargar resultados detallados
- task: Veracode Flaw Importer@3
  displayName: 'Importar Resultados SAST'
  inputs:
    ConnectionDetailsSelection: 'Service Connection'
    AnalysisService: '${{ parameters.veracodeConnection }}'
    veracodeAppProfile: '${{ parameters.applicationName }}'
    importType: 'All Unmitigated Flaws Violating Policy'
    workItemType: 'Issue'
    area: '$(System.TeamProject)'
    flawImportLimit: '1000'
  continueOnError: true

# Publicar resultados como artefacto
- task: PublishBuildArtifacts@1
  displayName: 'Publicar Resultados SAST'
  inputs:
    pathToPublish: '$(Build.ArtifactStagingDirectory)/veracode'
    artifactName: 'veracode-sast-results'
  condition: always()
```

### Cómo se Usa en el Pipeline

```yaml
# En azure-pipeline.yml
stages:
- stage: Build
  steps:
  # ... compilar y publicar artefactos
  - task: PublishBuildArtifacts@1
    inputs:
      pathToPublish: '$(Build.SourcesDirectory)/prjConciliaciones/target'
      artifactName: '$(Build.BuildId)-dev'

- stage: SecurityScan  # NUEVO STAGE
  dependsOn: Build     # Espera a que Build termine
  steps:
  # 1. Descargar artefactos compilados
  - task: DownloadBuildArtifacts@0
    inputs:
      buildType: 'current'
      downloadType: 'single'
      artifactName: '$(Build.BuildId)-dev'
      downloadPath: '$(System.ArtifactsDirectory)'
  
  # 2. Veracode SAST (con el artefacto compilado)
  - template: veracode-sast-scan.yml@DevSecOpsRepo
    parameters:
      veracodeConnection: '$(veracodeServiceConnection)'
      applicationName: '$(veracodeAppName)-DEV'
      artifactPath: '$(System.ArtifactsDirectory)/$(Build.BuildId)-dev'
      scanTimeout: 120
      criticality: 'Medium'
      failBuildOnPolicyViolation: false  # En DEV no falla
      sandboxName: '$(Build.SourceBranchName)'
```

### Qué Analiza

```
Veracode SAST recibe:
prjcbc.war  ←─── Artefacto compilado
  └── Descompila y analiza:
      ├── Clases Java
      ├── Configuraciones
      ├── Recursos
      └── Busca vulnerabilidades:
          ├─ SQL Injection
          ├─ XSS
          ├─ Path Traversal
          ├─ etc.
```

### Resultado

```
Veracode SAST Report:
├─ 🔴 SQL Injection en UserController.java:45 (High)
├─ 🟡 XSS en ProductService.java:120 (Medium)
└─ 🟢 No issues en OrderController.java
```

---

## 🔄 Cómo se Pasa la Compilación

### Flujo Completo en el Pipeline

```
┌──────────────────────────────────────────────────────────────┐
│  STAGE 1: BUILD                                              │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  Step 1: Generate Env File                                  │
│  └─> Crea application.properties con variables              │
│                                                              │
│  Step 2: Veracode SCA                                       │
│  └─> Lee pom.xml (NO necesita compilación)                  │
│                                                              │
│  Step 3: Maven Build + SonarCloud                           │
│  ├─> Maven compile                                          │
│  ├─> Maven test                                             │
│  ├─> SonarCloud analysis                                    │
│  └─> Maven package                                          │
│      └─> Genera: prjcbc.war                                 │
│                                                              │
│  Step 4: PublishBuildArtifacts                              │
│  └─> Sube prjcbc.war a Azure DevOps Artifacts              │
│      Location: $(Build.BuildId)-dev/prjcbc.war              │
│                                                              │
└──────────────────────────────────────────────────────────────┘
                          ↓ (stage completa)
┌──────────────────────────────────────────────────────────────┐
│  STAGE 2: SECURITY SCAN                                      │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  Step 1: DownloadBuildArtifacts                             │
│  └─> Descarga prjcbc.war desde Azure DevOps Artifacts       │
│      From: $(Build.BuildId)-dev/prjcbc.war                  │
│      To: $(System.ArtifactsDirectory)/                      │
│                                                              │
│  Step 2: Veracode SAST                                      │
│  ├─> Lee prjcbc.war desde $(System.ArtifactsDirectory)      │
│  ├─> Copia a $(Build.ArtifactStagingDirectory)/veracode     │
│  ├─> Sube a Veracode Platform                               │
│  ├─> Veracode analiza (60-120 minutos)                      │
│  └─> Descarga resultados                                    │
│                                                              │
└──────────────────────────────────────────────────────────────┘
                          ↓ (stage completa)
┌──────────────────────────────────────────────────────────────┐
│  STAGE 3: DEPLOY                                             │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  Step 1: DownloadBuildArtifacts                             │
│  └─> Descarga prjcbc.war de nuevo                           │
│                                                              │
│  Step 2: Deploy                                             │
│  └─> Despliega prjcbc.war al ambiente                       │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### Explicación Detallada del Paso de Artefactos

#### 1. Publicación en Stage Build

```yaml
# En Stage Build
- task: Maven@4
  displayName: 'Compilar con Maven'
  # Maven genera: prjConciliaciones/target/prjcbc.war

- task: PublishBuildArtifacts@1
  displayName: 'Publish Build Artifacts'
  inputs:
    pathToPublish: '$(Build.SourcesDirectory)/prjConciliaciones/target'
    artifactName: '$(Build.BuildId)-dev'
    # Sube TODO el contenido de /target a Azure DevOps
    # Nombre del artifact: 123456-dev (donde 123456 es el Build ID)
```

**¿Qué se sube?**
```
Azure DevOps Artifacts Storage:
└── 123456-dev/
    ├── prjcbc.war  ←─── Lo que necesita Veracode SAST
    ├── surefire-reports/
    ├── classes/
    └── ... otros archivos del target
```

#### 2. Descarga en Stage SecurityScan

```yaml
# En Stage SecurityScan
- task: DownloadBuildArtifacts@0
  displayName: 'Download Build Artifacts'
  inputs:
    buildType: 'current'          # Del build actual
    downloadType: 'single'         # Un solo artifact
    artifactName: '$(Build.BuildId)-dev'  # Nombre: 123456-dev
    downloadPath: '$(System.ArtifactsDirectory)'  # Destino
```

**¿Dónde queda?**
```
Agent Local:
$(System.ArtifactsDirectory)/
└── 123456-dev/
    └── prjcbc.war  ←─── Aquí está disponible para Veracode
```

#### 3. Uso en Veracode SAST

```yaml
# En el template veracode-sast-scan.yml
parameters:
  artifactPath: '$(System.ArtifactsDirectory)/$(Build.BuildId)-dev'

steps:
- task: CopyFiles@2
  inputs:
    sourceFolder: '${{ parameters.artifactPath }}'  # Desde aquí
    contents: '**/*.war'  # Busca todos los .war
    targetFolder: '$(Build.ArtifactStagingDirectory)/veracode'

# Ahora Veracode SAST tiene:
# $(Build.ArtifactStagingDirectory)/veracode/prjcbc.war
```

---

## 🚀 Configuración Paso a Paso

### Paso 1: Crear Repositorio devsecops/veracode-templates

```bash
# En Azure DevOps
1. Crear proyecto "devsecops" (si no existe)
2. Crear repositorio "veracode-templates"
3. Clonar localmente

git clone https://dev.azure.com/your-org/devsecops/_git/veracode-templates
cd veracode-templates
```

### Paso 2: Copiar Templates

```bash
# Copiar los archivos que generé
cp veracode-sca-scan.yml veracode-templates/
cp veracode-sast-scan.yml veracode-templates/

# Estructura final:
veracode-templates/
├── README.md
├── veracode-sca-scan.yml
└── veracode-sast-scan.yml
```

### Paso 3: Commit y Push

```bash
git add .
git commit -m "feat: Add Veracode security templates"
git push origin main
```

### Paso 4: Configurar Pipelines para Usar los Templates

En tu pipeline `azure-pipeline.yml`:

```yaml
# 1. Declarar el repositorio de templates
resources:
  repositories:
  - repository: DevSecOpsRepo
    type: git
    name: devsecops/veracode-templates  # ← Verificar path exacto
    ref: 'refs/heads/main'

# 2. Usar los templates
stages:
- stage: Build
  steps:
  # SCA
  - template: veracode-sca-scan.yml@DevSecOpsRepo
    parameters:
      veracodeConnection: '$(veracodeServiceConnection)'
      projectPath: '$(System.DefaultWorkingDirectory)/prjConciliaciones'
      srcAutoScanType: 'maven'
      failBuildOnResults: false
  
  # Build
  - template: /builders/java-maven-build-sonar.yml@DevopsRepo
  
  # Publicar artefactos
  - task: PublishBuildArtifacts@1
    inputs:
      pathToPublish: '$(Build.SourcesDirectory)/prjConciliaciones/target'
      artifactName: '$(Build.BuildId)-dev'

- stage: SecurityScan
  steps:
  # Descargar artefactos
  - task: DownloadBuildArtifacts@0
    inputs:
      artifactName: '$(Build.BuildId)-dev'
      downloadPath: '$(System.ArtifactsDirectory)'
  
  # SAST
  - template: veracode-sast-scan.yml@DevSecOpsRepo
    parameters:
      veracodeConnection: '$(veracodeServiceConnection)'
      applicationName: '$(veracodeAppName)-DEV'
      artifactPath: '$(System.ArtifactsDirectory)/$(Build.BuildId)-dev'
      sandboxName: '$(Build.SourceBranchName)'
```

### Paso 5: Configurar Variables

En Variable Group `pipeline-S701-Veracode-Pipelines-variables`:

```yaml
veracodeServiceConnection: 'veracode-conciliaciones'
veracodeAppName: 'Conciliaciones'
VERACODE_SCA_TOKEN: '***' (secret)
```

---

## ⚙️ Ajustes y Personalización

### Ajustar Template SCA

Si necesitas cambiar algo en el template:

```yaml
# veracode-sca-scan.yml
parameters:
- name: projectPath
  default: '$(System.DefaultWorkingDirectory)'  # ← Ajustar default

steps:
- script: |
    # Agregar flags adicionales
    curl -sSL https://download.sourceclear.com/ci.sh | bash -s scan \
      ${{ parameters.projectPath }} \
      --update-advisor \
      --allow-dirty \
      --skip-collectors npm,pip  # ← Ejemplo: skip otros colectores
```

### Ajustar Template SAST

```yaml
# veracode-sast-scan.yml
parameters:
- name: scanTimeout
  default: 120  # ← Aumentar si tus scans tardan más

steps:
- task: Veracode@3
  inputs:
    maximumWaitTime: '${{ parameters.scanTimeout }}'
    # Agregar más configuraciones si necesitas
```

### Cambiar el Artefacto que se Escanea

Si tu proyecto genera un `.jar` en lugar de `.war`:

```yaml
# En tu pipeline
- task: PublishBuildArtifacts@1
  inputs:
    pathToPublish: '$(Build.SourcesDirectory)/prjConciliaciones/target'
    artifactName: '$(Build.BuildId)-dev'
    # El template buscará automáticamente:
    # **/*.war
    # **/*.jar  ← También busca esto
    # **/*.ear
```

---

## 🔍 Verificación

### Cómo Verificar que Funciona

#### 1. Verificar SCA

En los logs del pipeline, busca:

```
Veracode SCA - Análisis de Dependencias
  Descargando Veracode SCA Agent...
  Analyzing project at: /home/vsts/work/1/s/prjConciliaciones
  Found pom.xml
  Scanning dependencies...
  ✓ Scan complete
  Results uploaded to Veracode Platform
```

#### 2. Verificar SAST

En los logs del pipeline, busca:

```
Veracode SAST - Escaneo Estático
  Copying files to staging directory...
  Found: prjcbc.war (15.2 MB)
  Uploading to Veracode Platform...
  ✓ Upload complete
  Starting static analysis...
  Scan ID: 12345678
  Status: Scan in Progress
  Waiting for results... (this may take 60-120 minutes)
```

#### 3. Verificar Artefactos

En Azure DevOps, ir a la ejecución del pipeline:
- Tab "Published" → Ver artifacts publicados
- Debe aparecer: `123456-dev` con el .war dentro

---

## 🆘 Problemas Comunes

### Problema 1: "Template not found"

**Error:**
```
Template not found: veracode-sca-scan.yml@DevSecOpsRepo
```

**Solución:**
```yaml
# Verificar en resources:
resources:
  repositories:
  - repository: DevSecOpsRepo
    type: git
    name: devsecops/veracode-templates  # ← Path correcto?
    ref: 'refs/heads/main'  # ← Rama correcta?
```

### Problema 2: "Artifact not found"

**Error:**
```
DownloadBuildArtifacts failed: Artifact '123456-dev' not found
```

**Solución:**
```yaml
# Verificar que el artifactName coincide:
# En Build stage:
- task: PublishBuildArtifacts@1
  inputs:
    artifactName: '$(Build.BuildId)-dev'  # ← Nombre

# En SecurityScan stage:
- task: DownloadBuildArtifacts@0
  inputs:
    artifactName: '$(Build.BuildId)-dev'  # ← Mismo nombre
```

### Problema 3: "No .war file found"

**Error:**
```
Veracode SAST: No files found matching pattern **/*.war
```

**Solución:**
```bash
# Verificar que Maven genera el .war:
# En los logs de Maven build, buscar:
[INFO] Building war: /home/vsts/work/1/s/prjConciliaciones/target/prjcbc.war

# Si no aparece, revisar pom.xml:
<packaging>war</packaging>  # ← Debe ser 'war'
```

---

## 📊 Resumen

### Templates Veracode

| Template | Necesita Compilación | Cuándo Se Ejecuta | Qué Analiza |
|----------|---------------------|-------------------|-------------|
| **SCA** | ❌ NO | ANTES de Maven | pom.xml (dependencias) |
| **SAST** | ✅ SÍ | DESPUÉS de Maven | .war compilado (código) |

### Flujo de Artefactos

```
1. Maven Build
   └─> Genera: prjcbc.war en /target

2. PublishBuildArtifacts
   └─> Sube a: Azure DevOps Artifacts

3. DownloadBuildArtifacts
   └─> Descarga a: $(System.ArtifactsDirectory)

4. Veracode SAST
   └─> Lee de: $(System.ArtifactsDirectory)
```

### Variables Clave

```yaml
$(Build.SourcesDirectory)          # Código fuente
$(Build.BuildId)                   # ID del build (ej: 123456)
$(System.ArtifactsDirectory)       # Artefactos descargados
$(Build.ArtifactStagingDirectory)  # Staging para upload
```

---

## ✅ Checklist de Configuración

- [ ] Templates copiados a devsecops/veracode-templates
- [ ] Repositorio DevSecOpsRepo declarado en resources
- [ ] Variables configuradas (veracodeServiceConnection, veracodeAppName)
- [ ] Secrets configurados (VERACODE_SCA_TOKEN)
- [ ] PublishBuildArtifacts en stage Build
- [ ] DownloadBuildArtifacts en stage SecurityScan
- [ ] Paths correctos en parameters de templates
- [ ] Maven genera el artefacto correctamente

---

**¡Los templates están listos para usar! Solo necesitas configurar las variables y seguir el checklist.** 🚀
