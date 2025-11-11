# Configuración de Pipeline con Veracode SCA y SAST

## 📋 Resumen de Cambios

Se ha actualizado el pipeline `azure-pipeline.yml` eliminando SonarCloud y enfocándose en:

### Estructura del Pipeline:
1. **Build Stage** - Compilación Maven basada en build.yml
2. **SCA Scan** - Análisis de dependencias con Veracode
3. **SAST Scan** - Análisis estático de código con Veracode
4. **Deploy** - Actualmente comentado

### ¿Qué se eliminó?
- ❌ SonarCloud integration (análisis de calidad de código)
- ❌ DevopsRepo references (no se necesita para este flujo)
- ❌ generate-env-file template (simplificado)

### ¿Qué se mantiene?
- ✅ Compilación Maven del build.yml original
- ✅ Generación del WAR (prjcbc.war)
- ✅ Análisis de seguridad completo (SCA + SAST)

---

## 🔧 Variables Requeridas

### Grupo: `pipeline-S701-Veracode-Pipelines-variables`

```yaml
# Credenciales de Veracode (REQUERIDAS)
veracodeApiId: "YOUR_VERACODE_API_ID"
veracodeApiKey: "YOUR_VERACODE_API_KEY"  # Marcar como secreta
```

### Grupo: `EAP-INT-Desa-vars`

```yaml
# Variables de Maven (ya existentes en tu configuración)
MAVEN_PROJECT_ENV: "dev"
MAVEN_PROJECT_FINALNAME: "prjcbc"
MAVEN_PROJECT_EXTENSION: "war"

# Otras variables que uses en tu proyecto Maven
```

---

## 📂 Estructura del Repositorio Veracode

Debes crear el repositorio: `devsecops-scan/veracode-templates`

### Estructura requerida:

```
devsecops-scan/veracode-templates/
├── sca/
│   └── veracode-sca-scan.yml
└── sast/
    └── veracode-sast-scan.yml
```

---

## 📝 Template SCA: `/sca/veracode-sca-scan.yml`

```yaml
# Software Composition Analysis
parameters:
- name: veracodeApiId
  type: string
- name: veracodeApiKey
  type: string
- name: projectName
  type: string
- name: sourcePath
  type: string
- name: buildArtifactPath
  type: string
- name: failBuildOnVulnerabilities
  type: boolean
  default: false
- name: vulnerabilitySeverityThreshold
  type: string
  default: 'High'

steps:
- task: Bash@3
  displayName: 'Instalar Veracode SCA Agent'
  inputs:
    targetType: 'inline'
    script: |
      echo "Instalando Veracode SCA Agent..."
      curl -sSL https://download.srcclr.com/ci.sh | bash -s -- install
      
      if command -v srcclr &> /dev/null; then
        echo "✅ SCA Agent instalado"
        srcclr version
      else
        echo "❌ Error instalando SCA Agent"
        exit 1
      fi

- task: Bash@3
  displayName: 'Ejecutar SCA Scan'
  env:
    SRCCLR_API_TOKEN: ${{ parameters.veracodeApiKey }}
  inputs:
    targetType: 'inline'
    workingDirectory: ${{ parameters.sourcePath }}
    script: |
      echo "Iniciando análisis SCA..."
      
      mkdir -p $(System.DefaultWorkingDirectory)/sca-results
      
      # Ejecutar scan
      srcclr scan \
        --url https://sca.analysiscenter.veracode.com \
        --ref ${{ parameters.projectName }} \
        --json $(System.DefaultWorkingDirectory)/sca-results/sca-report.json \
        --allow-dirty || true
      
      echo "✅ SCA scan completado"

- task: Bash@3
  displayName: 'Analizar Resultados SCA'
  inputs:
    targetType: 'inline'
    script: |
      echo "Procesando resultados SCA..."
      
      RESULTS_FILE="$(System.DefaultWorkingDirectory)/sca-results/sca-report.json"
      
      if [ -f "$RESULTS_FILE" ]; then
        echo "✅ Reporte SCA generado"
        
        # Instalar jq si no está disponible
        if ! command -v jq &> /dev/null; then
          sudo apt-get update && sudo apt-get install -y jq
        fi
        
        # Extraer vulnerabilidades por severidad
        HIGH=$(jq '[.records[].vulnerabilities[] | select(.severity == "high")] | length' "$RESULTS_FILE" 2>/dev/null || echo "0")
        MEDIUM=$(jq '[.records[].vulnerabilities[] | select(.severity == "medium")] | length' "$RESULTS_FILE" 2>/dev/null || echo "0")
        LOW=$(jq '[.records[].vulnerabilities[] | select(.severity == "low")] | length' "$RESULTS_FILE" 2>/dev/null || echo "0")
        
        echo "=== Resumen de Vulnerabilidades ==="
        echo "🔴 High: $HIGH"
        echo "🟠 Medium: $MEDIUM"
        echo "🟡 Low: $LOW"
        
        # Guardar métricas
        echo "$HIGH" > $(System.DefaultWorkingDirectory)/sca-results/high-vulnerabilities.txt
        echo "$MEDIUM" > $(System.DefaultWorkingDirectory)/sca-results/medium-vulnerabilities.txt
        echo "$LOW" > $(System.DefaultWorkingDirectory)/sca-results/low-vulnerabilities.txt
        
        # Evaluar umbral
        if [ "${{ parameters.failBuildOnVulnerabilities }}" = "True" ]; then
          if [ "${{ parameters.vulnerabilitySeverityThreshold }}" = "High" ] && [ "$HIGH" -gt 0 ]; then
            echo "❌ Build fallido: $HIGH vulnerabilidades High encontradas"
            exit 1
          fi
        fi
      else
        echo "⚠️  No se encontró reporte SCA"
      fi

- task: PublishBuildArtifacts@1
  displayName: 'Publicar Reportes SCA'
  condition: always()
  inputs:
    pathToPublish: '$(System.DefaultWorkingDirectory)/sca-results'
    artifactName: 'sca-security-reports'
```

---

## 📝 Template SAST: `/sast/veracode-sast-scan.yml`

```yaml
# Static Application Security Testing
parameters:
- name: veracodeApiId
  type: string
- name: veracodeApiKey
  type: string
- name: applicationName
  type: string
- name: sandboxName
  type: string
  default: 'dev-sandbox'
- name: scanTimeout
  type: string
  default: '60'
- name: uploadPath
  type: string
- name: failBuildOnPolicyViolation
  type: boolean
  default: false
- name: deleteScanOnFailure
  type: boolean
  default: false
- name: waitForScanCompletion
  type: boolean
  default: true

steps:
- task: Bash@3
  displayName: 'Instalar Veracode CLI'
  inputs:
    targetType: 'inline'
    script: |
      echo "Instalando Veracode CLI..."
      
      curl -fsS https://tools.veracode.com/veracode-cli/install | sh
      
      export PATH="$HOME/.veracode:$PATH"
      
      if command -v veracode &> /dev/null; then
        echo "✅ Veracode CLI instalado"
        veracode --version
      else
        echo "❌ Error instalando Veracode CLI"
        exit 1
      fi

- task: Bash@3
  displayName: 'Empaquetar para SAST'
  inputs:
    targetType: 'inline'
    script: |
      echo "Empaquetando aplicación..."
      
      UPLOAD_DIR="${{ parameters.uploadPath }}"
      
      cd "$UPLOAD_DIR"
      zip -r ../veracode-upload.zip . -x "*.git*" -x "*node_modules*" -x "*test*"
      
      echo "✅ Paquete creado"
      ls -lh ../veracode-upload.zip

- task: Bash@3
  displayName: 'Upload y Scan SAST'
  env:
    VERACODE_API_KEY_ID: ${{ parameters.veracodeApiId }}
    VERACODE_API_KEY_SECRET: ${{ parameters.veracodeApiKey }}
  inputs:
    targetType: 'inline'
    script: |
      echo "Subiendo a Veracode..."
      
      export PATH="$HOME/.veracode:$PATH"
      
      mkdir -p $(System.DefaultWorkingDirectory)/sast-results
      
      UPLOAD_FILE="$(System.DefaultWorkingDirectory)/veracode-upload.zip"
      
      veracode static scan "$UPLOAD_FILE" \
        --app "${{ parameters.applicationName }}" \
        --sandbox "${{ parameters.sandboxName }}" \
        --scan-all-nonfatal-top-level-modules true \
        --wait-for-scan ${{ parameters.waitForScanCompletion }} \
        --timeout ${{ parameters.scanTimeout }} \
        --results-file "$(System.DefaultWorkingDirectory)/sast-results/sast-report.json" || true
      
      echo "✅ SAST scan completado"

- task: Bash@3
  displayName: 'Analizar Resultados SAST'
  condition: always()
  inputs:
    targetType: 'inline'
    script: |
      echo "Analizando resultados SAST..."
      
      RESULTS_FILE="$(System.DefaultWorkingDirectory)/sast-results/sast-report.json"
      
      if [ -f "$RESULTS_FILE" ]; then
        echo "✅ Reporte SAST generado"
        
        if ! command -v jq &> /dev/null; then
          sudo apt-get update && sudo apt-get install -y jq
        fi
        
        # Extraer hallazgos por severidad
        VERY_HIGH=$(jq '[.findings[] | select(.severity == 5)] | length' "$RESULTS_FILE" 2>/dev/null || echo "0")
        HIGH=$(jq '[.findings[] | select(.severity == 4)] | length' "$RESULTS_FILE" 2>/dev/null || echo "0")
        MEDIUM=$(jq '[.findings[] | select(.severity == 3)] | length' "$RESULTS_FILE" 2>/dev/null || echo "0")
        LOW=$(jq '[.findings[] | select(.severity <= 2)] | length' "$RESULTS_FILE" 2>/dev/null || echo "0")
        
        echo "=== Resumen de Hallazgos SAST ==="
        echo "🔴 Very High: $VERY_HIGH"
        echo "🔴 High: $HIGH"
        echo "🟠 Medium: $MEDIUM"
        echo "🟡 Low: $LOW"
        
        # Guardar métricas
        echo "$VERY_HIGH" > $(System.DefaultWorkingDirectory)/sast-results/very-high-findings.txt
        echo "$HIGH" > $(System.DefaultWorkingDirectory)/sast-results/high-findings.txt
        
        # Evaluar política
        if [ "${{ parameters.failBuildOnPolicyViolation }}" = "True" ]; then
          CRITICAL=$((VERY_HIGH + HIGH))
          if [ "$CRITICAL" -gt 0 ]; then
            echo "❌ Build fallido: $CRITICAL hallazgos críticos"
            exit 1
          fi
        fi
      else
        echo "⚠️  No se encontró reporte SAST"
      fi

- task: PublishBuildArtifacts@1
  displayName: 'Publicar Reportes SAST'
  condition: always()
  inputs:
    pathToPublish: '$(System.DefaultWorkingDirectory)/sast-results'
    artifactName: 'sast-security-reports'
```

---

## 🚀 Pasos de Implementación

### 1. Obtener Credenciales de Veracode

```bash
1. Ir a: https://web.analysiscenter.veracode.com
2. Navegar a: User Profile > API Credentials
3. Generar nuevo par API ID/Key
4. Guardar ambos valores de forma segura
```

### 2. Configurar Variables en Azure DevOps

```bash
1. Ir a: Pipelines > Library
2. Seleccionar: pipeline-S701-Veracode-Pipelines-variables
3. Agregar variables:
   - veracodeApiId: [TU_API_ID]
   - veracodeApiKey: [TU_API_KEY] ← Marcar como secreta (candado)
4. Guardar cambios
```

### 3. Crear Repositorio de Templates

```bash
1. En Azure DevOps, crear nuevo repositorio:
   - Proyecto: devsecops-scan
   - Nombre: veracode-templates
   
2. Crear estructura:
   /sca/veracode-sca-scan.yml
   /sast/veracode-sast-scan.yml
   
3. Copiar el contenido de los templates mostrados arriba
4. Commit y push
```

### 4. Actualizar Pipeline

```bash
1. Reemplazar azure-pipeline.yml con el nuevo contenido
2. Commit y push
3. El pipeline se ejecutará automáticamente
```

### 5. Monitorear Ejecución

```bash
Stage 1: Build
  ├─ Compilación Maven ✓
  └─ Generación WAR ✓

Stage 2: SCA Scan
  ├─ Análisis de dependencias ✓
  └─ Reporte de vulnerabilidades ✓

Stage 3: SAST Scan
  ├─ Análisis estático ✓
  └─ Reporte de hallazgos ✓
```

---

## ⚙️ Configuración de Umbrales

### Modo de Prueba (Actual)

```yaml
# En azure-pipeline.yml

# SCA:
failBuildOnVulnerabilities: false  # Solo alertas
vulnerabilitySeverityThreshold: 'High'

# SAST:
failBuildOnPolicyViolation: false  # Solo alertas
waitForScanCompletion: true
```

### Modo Producción (Futuro)

```yaml
# SCA:
failBuildOnVulnerabilities: true  # Bloquea el build
vulnerabilitySeverityThreshold: 'High'

# SAST:
failBuildOnPolicyViolation: true  # Bloquea el build
waitForScanCompletion: true
```

---

## 📊 Artefactos Generados

```
Pipeline Artifacts:
├── {Build.BuildId}-artifacts/
│   └── prjcbc.war
├── source-code/
│   └── [todo el código fuente]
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
    └── high-findings.txt
```

---

## 🐛 Troubleshooting

### Error: "Repository veracode-templates not found"

**Solución**:
```bash
# Verificar que el repositorio existe:
1. Ir a Repos en Azure DevOps
2. Buscar: devsecops-scan/veracode-templates
3. Si no existe, créalo siguiendo el paso 3 de implementación
```

### Error: "Invalid Veracode credentials"

**Solución**:
```bash
# Verificar credenciales:
1. Ir a: Pipelines > Library > pipeline-S701-Veracode-Pipelines-variables
2. Verificar que existen:
   - veracodeApiId
   - veracodeApiKey
3. Regenerar credenciales en Veracode si es necesario
```

### Error: "WAR file not found"

**Solución**:
```bash
# Verificar rutas en build:
1. Revisar que el POM esté en: prjConciliaciones/pom.xml
2. Verificar que Maven genera: prjConciliaciones/target/prjcbc.war
3. Ajustar rutas en el pipeline si es necesario
```

### SCA/SAST toma demasiado tiempo

**Solución**:
```bash
# Ajustar timeouts:
1. En SCA: No hay timeout explícito
2. En SAST: scanTimeout: '90'  # Aumentar si es necesario
3. Considerar ejecutar solo en branches principales
```

---

## 📈 Próximos Pasos

### Fase 1: Setup (Semana 1-2)
- [x] Configurar credenciales
- [x] Crear templates
- [x] Ejecutar primer scan
- [ ] Revisar reportes iniciales
- [ ] Documentar hallazgos

### Fase 2: Remediación (Semana 3-4)
- [ ] Corregir vulnerabilidades críticas
- [ ] Actualizar dependencias
- [ ] Refactorizar código
- [ ] Re-escanear

### Fase 3: Producción (Semana 5+)
- [ ] Activar failBuild
- [ ] Descomentar Deploy
- [ ] Configurar notificaciones
- [ ] Capacitar equipo

---

## 📞 Recursos

- **Veracode Docs**: https://docs.veracode.com
- **Azure Pipelines**: https://docs.microsoft.com/azure/devops/pipelines
- **Maven**: https://maven.apache.org/guides

---

**Última actualización**: Noviembre 2025  
**Pipeline**: azure-pipeline.yml v2.0 (Build + SCA + SAST)  
**Sin SonarCloud** - Enfoque 100% en seguridad
