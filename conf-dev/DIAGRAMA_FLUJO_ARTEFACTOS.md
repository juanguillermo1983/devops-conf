# 📊 Diagrama Visual: Flujo de Artefactos y Templates

## 🔄 Flujo Completo de Compilación → Veracode

```
┌────────────────────────────────────────────────────────────────────────────┐
│                                                                            │
│  AGENT MACHINE (Azure Pipeline Runner)                                    │
│                                                                            │
│  ┌──────────────────────────────────────────────────────────────────────┐ │
│  │  STAGE 1: BUILD                                                      │ │
│  │  Pool: vmImage 'ubuntu-latest'                                       │ │
│  └──────────────────────────────────────────────────────────────────────┘ │
│                                                                            │
│  ┌─────────────────────────┐                                              │
│  │ Step 1: Checkout        │                                              │
│  └─────────────────────────┘                                              │
│           ↓                                                                │
│  /home/vsts/work/1/s/                                                      │
│  └── prjConciliaciones/                                                    │
│      ├── pom.xml  ←──────────────────────┐                                │
│      ├── src/                             │                                │
│      └── target/ (no existe aún)          │                                │
│                                            │                                │
│  ┌─────────────────────────────────────────┴────────────────────────────┐ │
│  │ Step 2: Veracode SCA                                                 │ │
│  │ Template: veracode-sca-scan.yml@DevSecOpsRepo                        │ │
│  └──────────────────────────────────────────────────────────────────────┘ │
│           ↓                                                                │
│  🔍 Analiza: pom.xml                                                       │
│     NO necesita compilación                                                │
│     Resultado: Lista de CVEs en dependencias                               │
│                                                                            │
│  ┌─────────────────────────┐                                              │
│  │ Step 3: Maven Build     │                                              │
│  │ + SonarCloud            │                                              │
│  └─────────────────────────┘                                              │
│           ↓                                                                │
│  /home/vsts/work/1/s/prjConciliaciones/                                    │
│  └── target/  ←────────────── Maven crea este directorio                  │
│      ├── classes/                                                          │
│      ├── test-classes/                                                     │
│      ├── surefire-reports/                                                 │
│      ├── prjcbc.war  ←──────────────┐  ARTEFACTO COMPILADO                │
│      └── prjcbc/                     │                                     │
│                                      │                                     │
│  ┌───────────────────────────────────┴──────────────────────────────────┐ │
│  │ Step 4: PublishBuildArtifacts                                        │ │
│  │ pathToPublish: .../target                                            │ │
│  │ artifactName: $(Build.BuildId)-dev  (ej: 123456-dev)                │ │
│  └──────────────────────────────────────────────────────────────────────┘ │
│           ↓                                                                │
│           │ UPLOAD a Azure DevOps                                          │
│           ↓                                                                │
└───────────┼────────────────────────────────────────────────────────────────┘
            │
            ↓
┌───────────────────────────────────────────────────────────────────────────┐
│  AZURE DEVOPS ARTIFACTS STORAGE (Cloud)                                   │
│  ┌─────────────────────────────────────────────────────────────────────┐  │
│  │  Build ID: 123456                                                   │  │
│  │  ┌────────────────────────────────────────────────────────────────┐│  │
│  │  │  Artifact: 123456-dev                                          ││  │
│  │  │  ├── prjcbc.war (15.2 MB) ←────────────┐                       ││  │
│  │  │  ├── classes/                           │ Almacenado en cloud  ││  │
│  │  │  └── surefire-reports/                  │ Accesible por todos  ││  │
│  │  └────────────────────────────────────────┘│ los stages           ││  │
│  └─────────────────────────────────────────────┘                       │  │
└───────────┬───────────────────────────────────────────────────────────────┘
            │
            │ DOWNLOAD desde Azure DevOps
            ↓
┌────────────────────────────────────────────────────────────────────────────┐
│                                                                            │
│  AGENT MACHINE (puede ser diferente al Stage 1)                           │
│                                                                            │
│  ┌──────────────────────────────────────────────────────────────────────┐ │
│  │  STAGE 2: SECURITY SCAN                                              │ │
│  │  Pool: vmImage 'ubuntu-latest'                                       │ │
│  └──────────────────────────────────────────────────────────────────────┘ │
│                                                                            │
│  ┌─────────────────────────┐                                              │
│  │ Step 1: Download        │                                              │
│  │ BuildArtifacts          │                                              │
│  └─────────────────────────┘                                              │
│           ↓                                                                │
│  /home/vsts/work/1/a/  ←── $(System.ArtifactsDirectory)                   │
│  └── 123456-dev/                                                           │
│      ├── prjcbc.war  ←──────────────────┐ Descargado desde cloud          │
│      ├── classes/                        │                                 │
│      └── surefire-reports/               │                                 │
│                                           │                                 │
│  ┌────────────────────────────────────────┴───────────────────────────┐   │
│  │ Step 2: Veracode SAST                                              │   │
│  │ Template: veracode-sast-scan.yml@DevSecOpsRepo                     │   │
│  └────────────────────────────────────────────────────────────────────┘   │
│           ↓                                                                │
│  ┌─────────────────────────────────────────────────────────────────────┐  │
│  │ Substep 2.1: CopyFiles (dentro del template)                       │  │
│  │ sourceFolder: /home/vsts/work/1/a/123456-dev                        │  │
│  │ targetFolder: /home/vsts/work/1/a/VeracodeUpload/                  │  │
│  └─────────────────────────────────────────────────────────────────────┘  │
│           ↓                                                                │
│  /home/vsts/work/1/a/VeracodeUpload/  ←── $(Build.ArtifactStagingDir)     │
│  └── veracode/                                                             │
│      └── prjcbc.war  ←─────────────────────┐                              │
│                                              │                              │
│  ┌───────────────────────────────────────────┴──────────────────────────┐ │
│  │ Substep 2.2: Veracode@3 Task (dentro del template)                  │ │
│  │ filepath: /home/vsts/work/1/a/VeracodeUpload/veracode               │ │
│  └──────────────────────────────────────────────────────────────────────┘ │
│           ↓                                                                │
│           │ UPLOAD a Veracode Platform                                     │
│           ↓                                                                │
└───────────┼────────────────────────────────────────────────────────────────┘
            │
            ↓
┌───────────────────────────────────────────────────────────────────────────┐
│  VERACODE PLATFORM (Cloud)                                                │
│  ┌─────────────────────────────────────────────────────────────────────┐  │
│  │  Application: Conciliaciones-DEV                                    │  │
│  │  Sandbox: feature-nueva-funcionalidad                               │  │
│  │  ┌────────────────────────────────────────────────────────────────┐│  │
│  │  │  Build: 123456                                                 ││  │
│  │  │  Artifact: prjcbc.war (15.2 MB)                                ││  │
│  │  │  Status: Analyzing...                                          ││  │
│  │  │  ├─ Pre-scan: Complete                                         ││  │
│  │  │  ├─ Static Analysis: In Progress (45 minutes remaining)        ││  │
│  │  │  └─ Results: Pending                                           ││  │
│  │  └────────────────────────────────────────────────────────────────┘│  │
│  └─────────────────────────────────────────────────────────────────────┘  │
│            ↓ (60-120 minutos después)                                     │
│  ┌─────────────────────────────────────────────────────────────────────┐  │
│  │  Analysis Complete                                                  │  │
│  │  ├─ Flaws Found: 5                                                  │  │
│  │  │  ├─ SQL Injection (High): 1                                      │  │
│  │  │  ├─ XSS (Medium): 2                                              │  │
│  │  │  └─ Info Leakage (Low): 2                                        │  │
│  │  └─ Policy Compliance: Pass (with mitigations)                      │  │
│  └─────────────────────────────────────────────────────────────────────┘  │
│            ↓                                                               │
│            │ DOWNLOAD results                                              │
│            ↓                                                               │
└────────────┼───────────────────────────────────────────────────────────────┘
             │
             ↓
┌────────────────────────────────────────────────────────────────────────────┐
│  AZURE PIPELINE (continua)                                                 │
│  ┌──────────────────────────────────────────────────────────────────────┐ │
│  │ Substep 2.3: Veracode Flaw Importer (dentro del template)           │ │
│  │ Importa flaws como Work Items en Azure DevOps                       │ │
│  └──────────────────────────────────────────────────────────────────────┘ │
│           ↓                                                                │
│  Azure DevOps Work Items:                                                  │
│  ├─ Issue #1: SQL Injection in UserController.java:45                     │
│  ├─ Issue #2: XSS in ProductService.java:120                              │
│  └─ Issue #3: XSS in ProductService.java:156                              │
│                                                                            │
│  ┌──────────────────────────────────────────────────────────────────────┐ │
│  │  STAGE 3: DEPLOY                                                     │ │
│  └──────────────────────────────────────────────────────────────────────┘ │
│           ↓                                                                │
│  ┌─────────────────────────┐                                              │
│  │ Step 1: Download        │                                              │
│  │ BuildArtifacts (otra vez│                                              │
│  └─────────────────────────┘                                              │
│           ↓                                                                │
│  /home/vsts/work/1/a/                                                      │
│  └── 123456-dev/                                                           │
│      └── prjcbc.war  ←────────────┐ Mismo artefacto del cloud             │
│                                    │                                        │
│  ┌─────────────────────────────────┴────────────────────────────────────┐ │
│  │ Step 2: Deploy to DEV                                                │ │
│  │ (Script personalizado o task de deploy)                              │ │
│  └──────────────────────────────────────────────────────────────────────┘ │
│           ↓                                                                │
│  Despliega prjcbc.war a servidor de DEV                                    │
│                                                                            │
└────────────────────────────────────────────────────────────────────────────┘
```

---

## 🔍 Vista Detallada: Template veracode-sast-scan.yml

```
Template llamado con parámetros:
├─ veracodeConnection: 'veracode-conciliaciones'
├─ applicationName: 'Conciliaciones-DEV'
├─ artifactPath: '/home/vsts/work/1/a/123456-dev'
├─ sandboxName: 'feature-nueva-funcionalidad'
└─ failBuildOnPolicyViolation: false

                    ↓

┌────────────────────────────────────────────────────────────────┐
│  TEMPLATE EXECUTION                                            │
└────────────────────────────────────────────────────────────────┘

Step 1: CopyFiles@2
────────────────────
Input:
  sourceFolder: '/home/vsts/work/1/a/123456-dev'
  contents: '**/*.war'
  targetFolder: '/home/vsts/work/1/a/VeracodeUpload/veracode'

Action:
  Busca: /home/vsts/work/1/a/123456-dev/**/*.war
  Encuentra: prjcbc.war
  Copia a: /home/vsts/work/1/a/VeracodeUpload/veracode/prjcbc.war

Output:
  ✓ 1 file copied (15.2 MB)

                    ↓

Step 2: Veracode@3 Task
───────────────────────
Input:
  AnalysisService: 'veracode-conciliaciones'
  veracodeAppProfile: 'Conciliaciones-DEV'
  version: '123456'
  filepath: '/home/vsts/work/1/a/VeracodeUpload/veracode'
  sandboxName: 'feature-nueva-funcionalidad'

Action:
  1. Conecta a Veracode Platform con Service Connection
  2. ZIP el contenido de filepath:
     └─ prjcbc.war → veracode-upload.zip
  3. Upload a Veracode:
     POST /api/5.0/uploadfile.do
     ├─ app_id: 12345
     ├─ sandbox_id: 67890
     └─ file: veracode-upload.zip (15.2 MB)
  4. Iniciar análisis:
     POST /api/5.0/beginprescan.do
  5. Esperar resultados (polling cada 2 minutos):
     GET /api/5.0/getbuildinfo.do
     └─ Status: Scan in Progress...

Output:
  ✓ Upload complete
  ✓ Pre-scan complete (10 minutes)
  ✓ Static analysis complete (85 minutes)
  ✓ Results ready

                    ↓

Step 3: Veracode Flaw Importer@3
─────────────────────────────────
Input:
  AnalysisService: 'veracode-conciliaciones'
  veracodeAppProfile: 'Conciliaciones-DEV'
  importType: 'All Unmitigated Flaws Violating Policy'

Action:
  1. Obtener flaws de Veracode:
     GET /api/5.0/detailedreport.do
  2. Para cada flaw que viola política:
     ├─ Crear Work Item en Azure DevOps
     └─ Type: Issue
         ├─ Title: [Severity] Flaw Type in File:Line
         ├─ Description: Detalles del flaw
         └─ Tags: veracode, security

Output:
  ✓ 3 flaws imported as Work Items

                    ↓

Step 4: PublishBuildArtifacts@1
────────────────────────────────
Input:
  pathToPublish: '/home/vsts/work/1/a/VeracodeUpload/veracode'
  artifactName: 'veracode-sast-results'

Action:
  Upload a Azure DevOps Artifacts:
  └─ veracode-sast-results/
     ├─ prjcbc.war
     └─ metadata.json

Output:
  ✓ Artifact published
```

---

## 📦 Artefactos en Cada Stage

```
┌──────────────────────────────────────────────────────────────┐
│  STAGE 1: BUILD                                              │
├──────────────────────────────────────────────────────────────┤
│  Artefacto LOCAL (agent):                                   │
│  /home/vsts/work/1/s/prjConciliaciones/target/prjcbc.war     │
│                                                              │
│  Artefacto PUBLICADO (cloud):                               │
│  Azure DevOps → 123456-dev/prjcbc.war                       │
└──────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────┐
│  STAGE 2: SECURITY SCAN                                      │
├──────────────────────────────────────────────────────────────┤
│  Artefacto DESCARGADO (agent):                              │
│  /home/vsts/work/1/a/123456-dev/prjcbc.war                   │
│                                                              │
│  Artefacto COPIADO (para Veracode):                         │
│  /home/vsts/work/1/a/VeracodeUpload/veracode/prjcbc.war      │
│                                                              │
│  Artefacto EN VERACODE (cloud):                             │
│  Veracode Platform → Conciliaciones-DEV → Build 123456      │
│                                                              │
│  Artefacto PUBLICADO (resultados):                          │
│  Azure DevOps → veracode-sast-results/                      │
└──────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────┐
│  STAGE 3: DEPLOY                                             │
├──────────────────────────────────────────────────────────────┤
│  Artefacto DESCARGADO (otra vez):                           │
│  /home/vsts/work/1/a/123456-dev/prjcbc.war                   │
│                                                              │
│  Artefacto DESPLEGADO:                                      │
│  Servidor DEV → /opt/tomcat/webapps/prjcbc.war              │
└──────────────────────────────────────────────────────────────┘
```

---

## 🔄 Variables de Sistema Clave

```
┌─────────────────────────────────────────────────────────────┐
│  Variable                          │  Valor Ejemplo         │
├────────────────────────────────────┼────────────────────────┤
│  $(Build.SourcesDirectory)         │  /home/vsts/work/1/s   │
│  - Código fuente checkout          │                        │
│                                    │                        │
│  $(Build.BuildId)                  │  123456                │
│  - ID único del build              │                        │
│                                    │                        │
│  $(Build.BuildNumber)              │  20250511.1            │
│  - Número de build                 │                        │
│                                    │                        │
│  $(System.ArtifactsDirectory)      │  /home/vsts/work/1/a   │
│  - Donde se descargan artifacts    │                        │
│                                    │                        │
│  $(Build.ArtifactStagingDirectory) │  /home/vsts/work/1/a/  │
│  - Staging para publicar artifacts │    VeracodeUpload      │
│                                    │                        │
│  $(Build.SourceBranchName)         │  feature-nueva-func    │
│  - Nombre de la rama actual        │                        │
└─────────────────────────────────────────────────────────────┘
```

---

## 📝 Resumen del Flujo

1. **Build Stage**
   - Maven compila → genera prjcbc.war
   - PublishBuildArtifacts → sube a Azure DevOps cloud

2. **SecurityScan Stage**
   - DownloadBuildArtifacts → descarga de cloud
   - CopyFiles → prepara para Veracode
   - Veracode Task → sube a Veracode Platform
   - Veracode analiza → genera reporte
   - Flaw Importer → crea Work Items

3. **Deploy Stage**
   - DownloadBuildArtifacts → descarga de cloud (otra vez)
   - Deploy script → despliega al ambiente

**Clave:** El artefacto compilado se almacena en Azure DevOps cloud una vez y se reutiliza en todos los stages.
