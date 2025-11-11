# ✅ Checklist de Implementación - Archivos Corregidos

## 🎯 Objetivo
Implementar Veracode SCA + SAST **MANTENIENDO** SonarCloud existente

---

## Pre-requisitos ✓

- [ ] Tienes acceso a Azure DevOps
- [ ] Tienes configurado SonarCloud (ya funciona)
- [ ] Tienes cuenta de Veracode
- [ ] Tienes API ID y API Key de Veracode
- [ ] Tienes Token de SCA de Veracode

---

## Fase 1: Preparar Repositorio de Templates (30 minutos)

### 1.1 Crear Repositorio DevSecOps
- [ ] En Azure DevOps, crear proyecto `devsecops` (si no existe)
- [ ] Crear repositorio `veracode-templates`
- [ ] Clonar localmente

```bash
git clone https://dev.azure.com/your-org/devsecops/_git/veracode-templates
cd veracode-templates
```

### 1.2 Subir Templates de Veracode
- [ ] Copiar `veracode-sca-scan.yml` al repositorio
- [ ] Copiar `veracode-sast-scan.yml` al repositorio
- [ ] Crear README.md básico
- [ ] Commit y push

```bash
# Copiar los archivos veracode-*.yml
git add .
git commit -m "feat: Add Veracode security templates"
git push origin main
```

---

## Fase 2: Configurar Veracode (20 minutos)

### 2.1 Service Connection en Azure DevOps
- [ ] Ir a **Project Settings** → **Service connections**
- [ ] Click **New service connection**
- [ ] Seleccionar **Veracode**
- [ ] Configurar:
  ```
  Name: veracode-conciliaciones
  API ID: [Tu API ID de Veracode]
  API Key: [Tu API Key de Veracode]
  ```
- [ ] Click **Verify connection**
- [ ] Click **Save**

### 2.2 Crear Aplicaciones en Veracode Platform
- [ ] Login a **Veracode Platform**
- [ ] Ir a **Applications** → **Create New Application**

Crear 3 aplicaciones:
- [ ] Nombre: `Conciliaciones-DEV`
  - Business Criticality: Medium
  - Policy: Development Policy
  
- [ ] Nombre: `Conciliaciones-QA`
  - Business Criticality: Medium
  - Policy: QA Policy
  
- [ ] Nombre: `Conciliaciones-PROD`
  - Business Criticality: High
  - Policy: Production Policy

---

## Fase 3: Configurar Variables (15 minutos)

### 3.1 Actualizar Variable Group Existente

Ir a: **Pipelines** → **Library** → `pipeline-S701-Veracode-Pipelines-variables`

**Agregar estas nuevas variables:**

```yaml
veracodeServiceConnection = veracode-conciliaciones
veracodeAppName = Conciliaciones
```

**Agregar secrets (si no existen):**

- [ ] `VERACODE_API_ID` (marcar como Secret)
- [ ] `VERACODE_API_KEY` (marcar como Secret)
- [ ] `VERACODE_SCA_TOKEN` (marcar como Secret)

### 3.2 Verificar Variables de SonarCloud

En el mismo Variable Group, verificar que existen:

- [ ] `sonarCloudServiceConnection`
- [ ] `sonarCloudOrganizationName`
- [ ] `sonarCloudProjectKey`
- [ ] `sonarCloudProjectName`

**Si no existen**, agregarlas con los valores actuales de SonarCloud.

### 3.3 Verificar Variable Groups de Ambiente

Verificar que existen (o crearlos si faltan):

- [ ] `conciliaciones-env.dev` (con variables de DEV)
- [ ] `conciliaciones-env.qa` (con variables de QA)
- [ ] `conciliaciones-env.prod` (con variables de PROD)

---

## Fase 4: Actualizar Pipelines (30 minutos)

### 4.1 Backup de Pipelines Actuales

```bash
cd [repositorio-conciliaciones]
# Hacer backup de los pipelines actuales
cp azure-pipeline.yml azure-pipeline.yml.backup
cp azure-pipelines-qa.yml azure-pipelines-qa.yml.backup
cp azure-pipelines-prod.yml azure-pipelines-prod.yml.backup
# Si no existen, no hay problema
```

### 4.2 Copiar Nuevos Pipelines

- [ ] Copiar `azure-pipeline.yml` (corregido) al repositorio
- [ ] Copiar `azure-pipelines-qa.yml` (corregido) al repositorio
- [ ] Copiar `azure-pipelines-prod.yml` (corregido) al repositorio

### 4.3 Revisar y Ajustar si es Necesario

Abrir cada archivo y verificar:

**azure-pipeline.yml**
- [ ] Línea 13: `name: Inovabiz_Demos/devops-resources` → ¿Es correcto?
- [ ] Línea 16: `name: devsecops/veracode-templates` → ¿Es correcto?
- [ ] Línea 32: `EnvGroupName: '$(azureDevOpsEnvGroupName).dev'` → ¿Es correcto?

**azure-pipelines-qa.yml**
- [ ] Líneas 13-16: Verificar nombres de repos
- [ ] Línea 32: `EnvGroupName: '$(azureDevOpsEnvGroupName).qa'` → ¿Es correcto?

**azure-pipelines-prod.yml**
- [ ] Líneas 13-16: Verificar nombres de repos
- [ ] Línea 32: `EnvGroupName: '$(azureDevOpsEnvGroupName).prod'` → ¿Es correcto?

### 4.4 Commit y Push

```bash
git add azure-pipeline.yml
git add azure-pipelines-qa.yml
git add azure-pipelines-prod.yml
git commit -m "feat: Add Veracode security scanning (SCA + SAST) maintaining SonarCloud"
git push origin [tu-rama-actual]
```

---

## Fase 5: Configurar Pipelines en Azure DevOps (20 minutos)

### 5.1 Pipeline DEV

**Si el pipeline YA EXISTE:**
- [ ] Ir a **Pipelines** → Seleccionar el pipeline de DEV
- [ ] Click **Edit**
- [ ] Verificar que apunta a `azure-pipeline.yml`
- [ ] **Save** (no ejecutar aún)

**Si el pipeline NO EXISTE:**
- [ ] **Pipelines** → **New pipeline**
- [ ] Seleccionar **Azure Repos Git**
- [ ] Seleccionar repositorio `conciliaciones`
- [ ] **Existing Azure Pipelines YAML file**
- [ ] Path: `/azure-pipeline.yml`
- [ ] **Save** (no ejecutar aún)
- [ ] Rename: `Conciliaciones - Development`

**Configurar Triggers:**
- [ ] Edit → **Triggers**
- [ ] Continuous integration: **Enabled**
- [ ] Branch filters:
  ```
  Include: *
  Exclude: main
  Exclude: master
  ```
- [ ] Save

### 5.2 Pipeline QA

**Si el pipeline YA EXISTE:**
- [ ] Actualizar para apuntar a `azure-pipelines-qa.yml`

**Si NO EXISTE:**
- [ ] Crear nuevo pipeline
- [ ] Path: `/azure-pipelines-qa.yml`
- [ ] Rename: `Conciliaciones - QA`
- [ ] Triggers: **Disabled** (manual only)

### 5.3 Pipeline PROD

**Si el pipeline YA EXISTE:**
- [ ] Actualizar para apuntar a `azure-pipelines-prod.yml`

**Si NO EXISTE:**
- [ ] Crear nuevo pipeline
- [ ] Path: `/azure-pipelines-prod.yml`
- [ ] Rename: `Conciliaciones - Production`
- [ ] Triggers: **Enabled**, branches: `main`, `master`

---

## Fase 6: Permisos (10 minutos)

### 6.1 Variable Groups Permissions

Para cada Variable Group:

**pipeline-S701-Veracode-Pipelines-variables**
- [ ] Ir a **Library** → Seleccionar el grupo
- [ ] Tab **Security**
- [ ] **Pipeline permissions** → Agregar los 3 pipelines

**EAP-INT-Desa-vars**
- [ ] Verificar permisos (probablemente ya tiene)

**conciliaciones-env.dev/qa/prod**
- [ ] Verificar permisos para los pipelines correspondientes

### 6.2 Service Connection Permissions

**veracode-conciliaciones**
- [ ] **Project Settings** → **Service connections**
- [ ] Seleccionar `veracode-conciliaciones`
- [ ] **Security** → Grant access to all pipelines
  O agregar los 3 pipelines específicamente

**SonarCloud Service Connection** (ya debería tener permisos)
- [ ] Verificar que tiene permisos

### 6.3 Repository Permissions

Verificar que los pipelines tienen acceso a:
- [ ] Repositorio principal (conciliaciones)
- [ ] Repositorio DevopsRepo (`Inovabiz_Demos/devops-resources`)
- [ ] Repositorio DevSecOpsRepo (`devsecops/veracode-templates`)

---

## Fase 7: Pruebas (45 minutos)

### 7.1 Test Pipeline DEV

**Opción A: Crear rama de prueba**
```bash
git checkout -b feature/test-veracode-integration
echo "// Test integration" >> README.md
git add README.md
git commit -m "test: Verify Veracode + SonarCloud integration"
git push origin feature/test-veracode-integration
```

**Opción B: Re-ejecutar pipeline existente**
- [ ] Ir a **Pipelines**
- [ ] Seleccionar pipeline DEV
- [ ] Click **Run pipeline**
- [ ] Seleccionar rama de feature

**Verificar ejecución:**
- [ ] Stage: Build
  - [ ] ✅ Generate Env File completa
  - [ ] ⚠️ Veracode SCA ejecuta (puede tener warnings)
  - [ ] ✅ Maven + SonarCloud completa
  - [ ] ✅ Artifacts publicados

- [ ] Stage: SecurityScan
  - [ ] ⚠️ Veracode SAST ejecuta (puede tardar 60-120 min)
  - [ ] ⚠️ Puede tener warnings pero no falla

- [ ] Stage: Deploy
  - [ ] ✅ Deploy simula correctamente

### 7.2 Revisar Resultados

**SonarCloud:**
- [ ] Ir a SonarCloud dashboard
- [ ] Verificar que el análisis se completó
- [ ] Revisar metrics (coverage, bugs, vulnerabilities)

**Veracode SCA:**
- [ ] Ir a Veracode Platform
- [ ] Applications → Conciliaciones-DEV
- [ ] Revisar Agent-Based Scan results
- [ ] Ver listado de dependencias con vulnerabilidades

**Veracode SAST:**
- [ ] En Veracode Platform
- [ ] Applications → Conciliaciones-DEV
- [ ] Sandboxes → Ver sandbox con nombre de la rama
- [ ] Revisar flaws encontrados

### 7.3 Test Pipeline QA (Manual)

- [ ] En Azure DevOps, ir a **Pipelines**
- [ ] Seleccionar `Conciliaciones - QA`
- [ ] Click **Run pipeline**
- [ ] Seleccionar rama: `feature/test-veracode-integration`
- [ ] **Run**

**Verificar:**
- [ ] Build completa
- [ ] Veracode SCA ejecuta
- [ ] SonarCloud ejecuta
- [ ] Veracode SAST ejecuta
- [ ] **IMPORTANTE**: Si Veracode SAST encuentra violaciones de política, el pipeline FALLA
  - Si falla, es correcto! Significa que está funcionando
  - Revisar los flaws y decidir si corregir o ajustar políticas

### 7.4 Test Pipeline PROD (CUIDADO!)

⚠️ **SOLO si estás listo para un deploy a producción**

**Preparación:**
- [ ] Verificar que QA pasó exitosamente
- [ ] Crear Pull Request de feature → main
- [ ] Obtener aprobaciones
- [ ] Merge a main

**Verificación automática:**
- [ ] Pipeline PROD se ejecuta automáticamente
- [ ] Veracode SCA debe pasar (falla si hay críticos)
- [ ] SonarCloud ejecuta
- [ ] Veracode SAST debe pasar (falla si viola políticas)
- [ ] Pipeline espera aprobaciones
- [ ] 2 personas aprueban
- [ ] Deploy a PROD

---

## Fase 8: Resolver Issues (si hay)

### 8.1 Si Veracode SCA encuentra vulnerabilidades críticas

```bash
# Ver el reporte en Veracode Platform
# Identificar librerías vulnerables
# Actualizar en pom.xml

# Ejemplo:
<dependency>
    <groupId>org.apache.logging.log4j</groupId>
    <artifactId>log4j-core</artifactId>
    <version>2.17.1</version>  <!-- Actualizar versión -->
</dependency>

# Commit y push
git add pom.xml
git commit -m "fix: Update log4j to fix CVE-2021-44228"
git push
```

### 8.2 Si Veracode SAST encuentra flaws

- [ ] Revisar flaws en Veracode Platform
- [ ] Para cada flaw:
  - [ ] Ver descripción y ubicación en código
  - [ ] Decidir: ¿corregir o mitigar?
  - [ ] Si corregir: hacer cambios en código
  - [ ] Si mitigar: documentar en Veracode Platform

### 8.3 Si SonarCloud tiene issues

- [ ] Revisar en SonarCloud dashboard
- [ ] Corregir code smells críticos
- [ ] Mejorar coverage si está muy bajo
- [ ] Resolver bugs y vulnerabilities

---

## Fase 9: Documentación y Comunicación (10 minutos)

### 9.1 Actualizar Documentación del Proyecto

- [ ] Crear/Actualizar README.md con:
  - Mención de las 3 capas de seguridad
  - Links a dashboards (SonarCloud, Veracode)
  - Proceso de desarrollo

### 9.2 Comunicar al Equipo

- [ ] Email al equipo explicando:
  - Nueva integración de Veracode
  - Se mantiene SonarCloud
  - Dónde ver reportes
  - Proceso de manejo de vulnerabilidades

- [ ] Crear guía rápida con:
  - Cómo ver resultados de SonarCloud
  - Cómo ver resultados de Veracode
  - Qué hacer si el pipeline falla por seguridad

---

## Fase 10: Monitoreo Primera Semana

### Día 1
- [ ] Monitorear primer pipeline DEV exitoso
- [ ] Verificar que SonarCloud ejecuta
- [ ] Verificar que Veracode SCA ejecuta
- [ ] Verificar que Veracode SAST ejecuta
- [ ] Resolver dudas del equipo

### Día 2-3
- [ ] Revisar reportes de Veracode SCA
- [ ] Identificar dependencias que necesitan actualización
- [ ] Priorizar fixes

### Día 4-5
- [ ] Revisar reportes de Veracode SAST
- [ ] Clasificar flaws por severidad
- [ ] Crear plan de remediación

---

## ✅ Checklist Final de Validación

- [ ] Pipeline DEV ejecuta automáticamente en push
- [ ] Pipeline QA ejecuta manualmente
- [ ] Pipeline PROD ejecuta automáticamente en main
- [ ] SonarCloud aparece en los 3 pipelines
- [ ] Veracode SCA aparece en los 3 pipelines
- [ ] Veracode SAST aparece en los 3 pipelines
- [ ] Resultados visibles en SonarCloud dashboard
- [ ] Resultados visibles en Veracode Platform
- [ ] Equipo notificado y capacitado
- [ ] Documentación actualizada

---

## 🎉 ¡Implementación Completa!

Has implementado con éxito:

✅ **Triple capa de seguridad:**
  - Veracode SCA (dependencias)
  - SonarCloud (calidad)
  - Veracode SAST (código)

✅ **Sin perder funcionalidad:**
  - SonarCloud sigue funcionando
  - Estructura original mantenida
  - Triggers y flujos iguales

✅ **Mejora continua:**
  - Feedback en cada commit
  - Validación en QA
  - Seguridad en PROD

---

## 📊 Métricas de Éxito

Después de 1 semana, deberías ver:

- [ ] 100% de commits analizados por SonarCloud
- [ ] 100% de commits analizados por Veracode SCA
- [ ] 100% de commits analizados por Veracode SAST
- [ ] Reducción de vulnerabilidades críticas
- [ ] Mejor cobertura de tests
- [ ] Mayor confianza en deploys a PROD

---

## 🆘 Soporte

Si tienes problemas, consulta:

1. **COMPARACION_ANTES_DESPUES.md** - Entender qué cambió
2. **GUIA_IMPLEMENTACION.md** - Guía completa
3. **EJEMPLOS_VARIABLES.md** - Configuración de variables

---

**Tiempo total estimado: ~3 horas**

**¡Buena suerte con la implementación! 🚀**
