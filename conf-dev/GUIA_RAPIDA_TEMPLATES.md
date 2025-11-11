# ⚡ Guía Rápida: Templates Veracode

## 🎯 Lo Más Importante

### Templates YA están LISTOS
✅ Los archivos `veracode-sca-scan.yml` y `veracode-sast-scan.yml` **están completos y funcionales**
✅ **NO necesitas modificarlos**
✅ Solo copiarlos al repositorio `devsecops/veracode-templates`

### La Compilación se Pasa AUTOMÁTICAMENTE
✅ Stage Build compila y publica
✅ Stage SecurityScan descarga y usa
✅ **NO necesitas hacer nada especial**

---

## 📦 2 Templates, 2 Propósitos

### 1. veracode-sca-scan.yml

```yaml
# ¿Qué hace?
Analiza dependencias (pom.xml) en busca de CVEs

# ¿Cuándo?
ANTES de compilar (no necesita .war)

# ¿Cómo se usa?
- template: veracode-sca-scan.yml@DevSecOpsRepo
  parameters:
    veracodeConnection: '$(veracodeServiceConnection)'
    projectPath: '$(System.DefaultWorkingDirectory)/prjConciliaciones'
    srcAutoScanType: 'maven'
    failBuildOnResults: false  # true en PROD
```

### 2. veracode-sast-scan.yml

```yaml
# ¿Qué hace?
Analiza código compilado (.war) en busca de vulnerabilidades

# ¿Cuándo?
DESPUÉS de compilar (necesita .war)

# ¿Cómo se usa?
# Primero descargar artefactos:
- task: DownloadBuildArtifacts@0
  inputs:
    artifactName: '$(Build.BuildId)-dev'
    downloadPath: '$(System.ArtifactsDirectory)'

# Luego llamar template:
- template: veracode-sast-scan.yml@DevSecOpsRepo
  parameters:
    veracodeConnection: '$(veracodeServiceConnection)'
    applicationName: '$(veracodeAppName)-DEV'
    artifactPath: '$(System.ArtifactsDirectory)/$(Build.BuildId)-dev'
    sandboxName: '$(Build.SourceBranchName)'
    failBuildOnPolicyViolation: false  # true en QA/PROD
```

---

## 🔄 Flujo Simplificado

```
STAGE BUILD
  ├─ Veracode SCA (lee pom.xml)
  ├─ Maven compile → genera prjcbc.war
  └─ Publish prjcbc.war a cloud
           ↓
STAGE SECURITY SCAN
  ├─ Download prjcbc.war desde cloud
  └─ Veracode SAST (analiza prjcbc.war)
           ↓
STAGE DEPLOY
  ├─ Download prjcbc.war desde cloud
  └─ Deploy al ambiente
```

---

## ⚙️ Parámetros Importantes

### Para SCA

| Parámetro | Valores | Cuándo Usar |
|-----------|---------|-------------|
| `failBuildOnResults` | false | DEV (solo advertencias) |
|                      | true | PROD (falla si hay críticos) |
| `projectPath` | `$(System.DefaultWorkingDirectory)/prjConciliaciones` | Siempre |
| `srcAutoScanType` | `maven` | Proyectos Java Maven |

### Para SAST

| Parámetro | Valores | Cuándo Usar |
|-----------|---------|-------------|
| `failBuildOnPolicyViolation` | false | DEV (solo advertencias) |
|                               | true | QA/PROD (falla si viola) |
| `artifactPath` | `$(System.ArtifactsDirectory)/$(Build.BuildId)-dev` | Donde descargaste el artifact |
| `sandboxName` | `$(Build.SourceBranchName)` | DEV/QA (por rama) |
|              | `''` (vacío) | PROD (policy scan) |
| `scanTimeout` | 120 | DEV (2 horas) |
|              | 180 | PROD (3 horas) |

---

## 🚀 Implementación en 5 Pasos

### 1. Copiar Templates
```bash
# En devsecops/veracode-templates/
cp veracode-sca-scan.yml .
cp veracode-sast-scan.yml .
git add .
git commit -m "feat: Add Veracode templates"
git push origin main
```

### 2. Declarar Repositorio
```yaml
# En tu pipeline
resources:
  repositories:
  - repository: DevSecOpsRepo
    type: git
    name: devsecops/veracode-templates
    ref: 'refs/heads/main'
```

### 3. Usar SCA en Build Stage
```yaml
- stage: Build
  steps:
  - template: veracode-sca-scan.yml@DevSecOpsRepo
    parameters:
      veracodeConnection: '$(veracodeServiceConnection)'
      projectPath: '$(System.DefaultWorkingDirectory)/prjConciliaciones'
```

### 4. Publicar Artefactos
```yaml
  - task: PublishBuildArtifacts@1
    inputs:
      pathToPublish: '$(Build.SourcesDirectory)/prjConciliaciones/target'
      artifactName: '$(Build.BuildId)-dev'
```

### 5. Usar SAST en Security Stage
```yaml
- stage: SecurityScan
  steps:
  - task: DownloadBuildArtifacts@0
    inputs:
      artifactName: '$(Build.BuildId)-dev'
      downloadPath: '$(System.ArtifactsDirectory)'
  
  - template: veracode-sast-scan.yml@DevSecOpsRepo
    parameters:
      veracodeConnection: '$(veracodeServiceConnection)'
      applicationName: '$(veracodeAppName)-DEV'
      artifactPath: '$(System.ArtifactsDirectory)/$(Build.BuildId)-dev'
```

---

## 📝 Variables Necesarias

En Variable Group: `pipeline-S701-Veracode-Pipelines-variables`

```yaml
# Regular
veracodeServiceConnection: 'veracode-conciliaciones'
veracodeAppName: 'Conciliaciones'

# Secret
VERACODE_SCA_TOKEN: '***'
VERACODE_API_ID: '***'
VERACODE_API_KEY: '***'
```

---

## 🔍 Verificación Rápida

### ¿Funciona SCA?
Buscar en logs:
```
Veracode SCA - Análisis de Dependencias
  Descargando Veracode SCA Agent...
  Analyzing project at: .../prjConciliaciones
  Found pom.xml
  ✓ Scan complete
```

### ¿Funciona SAST?
Buscar en logs:
```
Veracode SAST - Escaneo Estático
  Copying files to staging directory...
  Found: prjcbc.war (15.2 MB)
  Uploading to Veracode Platform...
  ✓ Upload complete
  Scan ID: 12345678
```

### ¿Se Publicó el Artefacto?
En Azure DevOps:
```
Pipeline Run → Tab "Published"
  └─ Artifact: 123456-dev
     └─ prjcbc.war (15.2 MB)
```

---

## 🆘 Solución Rápida de Problemas

### "Template not found"
```yaml
# Verificar:
resources:
  repositories:
  - repository: DevSecOpsRepo
    name: devsecops/veracode-templates  # ← Path correcto?
```

### "Artifact not found"
```yaml
# Verificar nombres coinciden:
PublishBuildArtifacts → artifactName: '$(Build.BuildId)-dev'
DownloadBuildArtifacts → artifactName: '$(Build.BuildId)-dev'
```

### "No .war file found"
```bash
# Verificar Maven genera el .war:
# En pom.xml:
<packaging>war</packaging>

# En logs de Maven:
[INFO] Building war: .../target/prjcbc.war
```

### "Connection failed"
```yaml
# Verificar Service Connection:
Project Settings → Service connections
  → veracode-conciliaciones → Test connection
```

---

## 📊 Comparación por Ambiente

| | DEV | QA | PROD |
|---|-----|-----|------|
| **SCA fail?** | ❌ No | ❌ No | ✅ Sí (críticos) |
| **SAST fail?** | ❌ No | ✅ Sí (políticas) | ✅ Sí (políticas) |
| **Sandbox?** | ✅ Por rama | ✅ Por rama | ❌ Policy scan |
| **Timeout** | 120 min | 150 min | 180 min |

---

## 💡 Tips

### Acelerar SCA
```yaml
# Skip colectores innecesarios:
- script: |
    curl -sSL https://download.sourceclear.com/ci.sh | bash -s scan \
      --skip-collectors npm,pip  # Solo escanear Maven
```

### Ver Resultados Más Rápido
```yaml
# Reducir timeout en DEV:
parameters:
  scanTimeout: 60  # Solo esperar 1 hora
```

### Debugging
```yaml
# Agregar step para ver contenido:
- script: |
    echo "Listing artifact contents:"
    ls -lR $(System.ArtifactsDirectory)
  displayName: 'Debug: List Artifacts'
```

---

## ✅ Checklist Final

- [ ] Templates copiados a devsecops/veracode-templates
- [ ] Repositorio declarado en resources
- [ ] Variables configuradas
- [ ] SCA agregado en Build stage
- [ ] PublishBuildArtifacts agregado
- [ ] SecurityScan stage creado
- [ ] DownloadBuildArtifacts agregado
- [ ] SAST agregado en SecurityScan stage
- [ ] Pipeline ejecuta sin errores
- [ ] Resultados visibles en Veracode Platform

---

## 📚 Documentos Completos

Para más detalles:
- **[CONFIGURACION_TEMPLATES_VERACODE.md](computer:///mnt/user-data/outputs/CONFIGURACION_TEMPLATES_VERACODE.md)** - Guía completa
- **[DIAGRAMA_FLUJO_ARTEFACTOS.md](computer:///mnt/user-data/outputs/DIAGRAMA_FLUJO_ARTEFACTOS.md)** - Diagramas visuales

---

**¡Todo está listo! Solo copiar, configurar variables y ejecutar!** 🚀
