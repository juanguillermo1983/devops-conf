# ✅ RESPUESTA: Configuración Templates y Paso de Compilación

## 📌 Tu Pregunta

> "agregaste el paso a paso para configurar los archivos veracode sca y sast y como debo pasar la compilacion si es necesaria"

---

## ✅ RESPUESTA CORTA

**SÍ, agregué TODO:**

1. ✅ **Templates YA están configurados y listos** 
   - `veracode-sca-scan.yml` - Completo
   - `veracode-sast-scan.yml` - Completo
   - Solo copiarlos al repo `devsecops/veracode-templates`

2. ✅ **La compilación se pasa AUTOMÁTICAMENTE**
   - Stage Build: compila y publica
   - Stage SecurityScan: descarga y usa
   - NO necesitas hacer nada especial

3. ✅ **Documentación paso a paso:**
   - **[GUIA_RAPIDA_TEMPLATES.md](computer:///mnt/user-data/outputs/GUIA_RAPIDA_TEMPLATES.md)** - Referencia rápida (8 KB)
   - **[CONFIGURACION_TEMPLATES_VERACODE.md](computer:///mnt/user-data/outputs/CONFIGURACION_TEMPLATES_VERACODE.md)** - Guía completa (24 KB)
   - **[DIAGRAMA_FLUJO_ARTEFACTOS.md](computer:///mnt/user-data/outputs/DIAGRAMA_FLUJO_ARTEFACTOS.md)** - Diagramas visuales (30 KB)

---

## 📦 Los Templates

### 1. veracode-sca-scan.yml (1.3 KB)

**¿Qué hace?**
- Analiza dependencias (pom.xml)
- Detecta CVEs en librerías de terceros

**¿Necesita compilación?**
- ❌ NO - Lee pom.xml directamente

**¿Está listo?**
- ✅ SÍ - Solo copiarlo y usar

**¿Cómo se usa?**
```yaml
- template: veracode-sca-scan.yml@DevSecOpsRepo
  parameters:
    veracodeConnection: '$(veracodeServiceConnection)'
    projectPath: '$(System.DefaultWorkingDirectory)/prjConciliaciones'
```

### 2. veracode-sast-scan.yml (2.7 KB)

**¿Qué hace?**
- Analiza código compilado (.war)
- Detecta vulnerabilidades de seguridad

**¿Necesita compilación?**
- ✅ SÍ - Necesita el .war compilado

**¿Está listo?**
- ✅ SÍ - Solo copiarlo y usar

**¿Cómo se usa?**
```yaml
# Primero descargar artefactos
- task: DownloadBuildArtifacts@0
  inputs:
    artifactName: '$(Build.BuildId)-dev'
    downloadPath: '$(System.ArtifactsDirectory)'

# Luego usar template
- template: veracode-sast-scan.yml@DevSecOpsRepo
  parameters:
    veracodeConnection: '$(veracodeServiceConnection)'
    applicationName: '$(veracodeAppName)-DEV'
    artifactPath: '$(System.ArtifactsDirectory)/$(Build.BuildId)-dev'
```

---

## 🔄 Cómo se Pasa la Compilación

### Flujo Completo

```
STAGE 1: BUILD
├─ Maven compila → prjcbc.war
└─ PublishBuildArtifacts → sube a Azure DevOps cloud
         ↓
    [Almacenado en cloud]
         ↓
STAGE 2: SECURITY SCAN
├─ DownloadBuildArtifacts → descarga de cloud
└─ Veracode SAST → usa el .war descargado
```

### Código Real

```yaml
# STAGE BUILD
- stage: Build
  steps:
  # Maven compila
  - template: /builders/java-maven-build-sonar.yml@DevopsRepo
    # Genera: prjConciliaciones/target/prjcbc.war
  
  # Publicar a cloud
  - task: PublishBuildArtifacts@1
    inputs:
      pathToPublish: '$(Build.SourcesDirectory)/prjConciliaciones/target'
      artifactName: '$(Build.BuildId)-dev'
      # Sube prjcbc.war a Azure DevOps

# STAGE SECURITY SCAN
- stage: SecurityScan
  dependsOn: Build  # Espera a que Build termine
  steps:
  # Descargar de cloud
  - task: DownloadBuildArtifacts@0
    inputs:
      artifactName: '$(Build.BuildId)-dev'
      downloadPath: '$(System.ArtifactsDirectory)'
      # Descarga prjcbc.war localmente
  
  # Usar en Veracode
  - template: veracode-sast-scan.yml@DevSecOpsRepo
    parameters:
      artifactPath: '$(System.ArtifactsDirectory)/$(Build.BuildId)-dev'
      # El template encuentra prjcbc.war aquí
```

### Explicación Detallada

1. **Maven compila** en Stage Build
   - Genera: `/prjConciliaciones/target/prjcbc.war`

2. **PublishBuildArtifacts** sube a cloud
   - Azure DevOps almacena: `123456-dev/prjcbc.war`

3. **DownloadBuildArtifacts** descarga en Stage SecurityScan
   - Descarga a: `$(System.ArtifactsDirectory)/123456-dev/prjcbc.war`

4. **Template SAST** lo encuentra y usa
   - Lee de: `$(System.ArtifactsDirectory)/123456-dev/`
   - Copia a: `$(Build.ArtifactStagingDirectory)/veracode/`
   - Sube a Veracode Platform

**NO necesitas hacer nada adicional** - es automático.

---

## 📚 Documentación Creada

### Para Ti (Paso a Paso)

1. **[GUIA_RAPIDA_TEMPLATES.md](computer:///mnt/user-data/outputs/GUIA_RAPIDA_TEMPLATES.md)** (8 KB)
   - Referencia rápida de 1 página
   - Templates listos para copiar
   - Parámetros importantes
   - Solución rápida de problemas

2. **[CONFIGURACION_TEMPLATES_VERACODE.md](computer:///mnt/user-data/outputs/CONFIGURACION_TEMPLATES_VERACODE.md)** (24 KB)
   - Guía completa y detallada
   - Explicación de cada template
   - Cómo se pasa la compilación (paso a paso)
   - Configuración completa
   - Problemas comunes y soluciones

3. **[DIAGRAMA_FLUJO_ARTEFACTOS.md](computer:///mnt/user-data/outputs/DIAGRAMA_FLUJO_ARTEFACTOS.md)** (30 KB)
   - Diagramas visuales ASCII
   - Flujo completo con paths
   - Vista detallada de cada template
   - Variables del sistema

---

## 🎯 Lo Que NO Necesitas Hacer

❌ NO necesitas modificar los templates
❌ NO necesitas pasar la compilación manualmente
❌ NO necesitas crear scripts adicionales
❌ NO necesitas configurar el paso de artefactos

## ✅ Lo Que SÍ Necesitas Hacer

1. **Copiar templates** a `devsecops/veracode-templates`
2. **Configurar variables** (Service Connection, tokens)
3. **Usar los pipelines** que ya generé (están completos)

---

## 🚀 Implementación en 3 Pasos

### Paso 1: Copiar Templates (5 minutos)

```bash
# Clonar repo
git clone https://dev.azure.com/your-org/devsecops/_git/veracode-templates
cd veracode-templates

# Copiar archivos que generé
cp veracode-sca-scan.yml .
cp veracode-sast-scan.yml .

# Commit y push
git add .
git commit -m "feat: Add Veracode security templates"
git push origin main
```

### Paso 2: Configurar Variables (5 minutos)

En Variable Group `pipeline-S701-Veracode-Pipelines-variables`:

```yaml
veracodeServiceConnection: 'veracode-conciliaciones'
veracodeAppName: 'Conciliaciones'
VERACODE_SCA_TOKEN: '***' (secret)
```

### Paso 3: Usar Pipelines (Ya Están Listos)

Los pipelines que generé (`azure-pipeline.yml`, etc.) ya tienen:
- ✅ Llamadas a los templates
- ✅ PublishBuildArtifacts configurado
- ✅ DownloadBuildArtifacts configurado
- ✅ Todo el paso de artefactos automático

**Solo copiarlos a tu repositorio y listo.**

---

## 🔍 Verificación

### ¿Cómo Saber que Funciona?

#### 1. Veracode SCA (no necesita compilación)

En los logs del pipeline:
```
Veracode SCA - Análisis de Dependencias
  Descargando Veracode SCA Agent...
  Analyzing project at: /home/vsts/work/1/s/prjConciliaciones
  Found pom.xml
  Scanning dependencies...
  ✓ Scan complete
```

#### 2. Artefacto Publicado

En Azure DevOps → Pipeline Run → Tab "Published":
```
Artifact: 123456-dev
├── prjcbc.war (15.2 MB)
└── surefire-reports/
```

#### 3. Veracode SAST (usa el artefacto)

En los logs del pipeline:
```
Download Build Artifacts
  Downloading artifact: 123456-dev
  ✓ Download complete

Veracode SAST - Escaneo Estático
  Copying files to staging directory...
  Found: prjcbc.war (15.2 MB)
  Uploading to Veracode Platform...
  ✓ Upload complete
  Scan ID: 12345678
```

---

## 📊 Resumen Visual

```
┌─────────────────────────────────────────┐
│  Templates (YA LISTOS)                  │
├─────────────────────────────────────────┤
│  veracode-sca-scan.yml                  │
│  └─ Lee pom.xml                         │
│     └─ NO necesita compilación          │
│                                         │
│  veracode-sast-scan.yml                 │
│  └─ Lee .war compilado                  │
│     └─ SÍ necesita compilación          │
└─────────────────────────────────────────┘
              ↓
┌─────────────────────────────────────────┐
│  Pipeline (YA CONFIGURADO)              │
├─────────────────────────────────────────┤
│  Stage Build:                           │
│  ├─ SCA (pom.xml)                       │
│  ├─ Maven compile → .war                │
│  └─ Publish .war                        │
│                                         │
│  Stage SecurityScan:                    │
│  ├─ Download .war                       │
│  └─ SAST (analiza .war)                 │
└─────────────────────────────────────────┘
              ↓
┌─────────────────────────────────────────┐
│  Paso de Artefactos (AUTOMÁTICO)       │
├─────────────────────────────────────────┤
│  1. Maven → genera .war local           │
│  2. Publish → sube a cloud              │
│  3. Download → descarga de cloud        │
│  4. SAST → usa .war descargado          │
└─────────────────────────────────────────┘
```

---

## ✅ Conclusión

### Pregunta 1: ¿Templates configurados?
**✅ SÍ** - Están completos en los archivos `.yml`

### Pregunta 2: ¿Cómo pasar la compilación?
**✅ AUTOMÁTICO** - Ya está configurado en los pipelines

### Documentación:
**✅ 3 DOCUMENTOS NUEVOS** creados específicamente para esto

---

## 📖 Lee Primero

1. **[GUIA_RAPIDA_TEMPLATES.md](computer:///mnt/user-data/outputs/GUIA_RAPIDA_TEMPLATES.md)** (5 min)
   - Quick start
   - Todo lo esencial en 1 página

2. **[CONFIGURACION_TEMPLATES_VERACODE.md](computer:///mnt/user-data/outputs/CONFIGURACION_TEMPLATES_VERACODE.md)** (15 min)
   - Guía completa
   - Todos los detalles

3. **[DIAGRAMA_FLUJO_ARTEFACTOS.md](computer:///mnt/user-data/outputs/DIAGRAMA_FLUJO_ARTEFACTOS.md)** (10 min)
   - Diagramas visuales
   - Ver el flujo completo

---

**Todo está listo y documentado. Solo copiar, configurar variables y ejecutar!** 🚀
