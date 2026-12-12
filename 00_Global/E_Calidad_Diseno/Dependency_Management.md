# Dependency Management — Gestión de Dependencias HAYATE (疾風)

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **Categoría:** E_Calidad_Diseño  
> **Motor Transversal:** —  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Gestión de Dependencias — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Tech Leads, Security Engineers, DevOps y auditores de compliance  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Principios de Gestión de Dependencias](#2-principios-de-gestión-de-dependencias)
- [3. Estrategia de Versioning](#3-estrategia-de-versioning)
- [4. Software Composition Analysis (SCA)](#4-software-composition-analysis-sca)
- [5. Supply Chain Security](#5-supply-chain-security)
- [6. License Compliance](#6-license-compliance)
- [7. Update Strategy](#7-update-strategy)
- [8. Herramientas y Automatización](#8-herramientas-y-automatización)
- [9. Métricas y Monitoreo](#9-métricas-y-monitoreo)
- [10. ADRs de Dependency Management](#10-adrs-de-dependency-management)
- [11. Referencias Cruzadas](#11-referencias-cruzadas)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **Dependency Management** define la estrategia completa para gestionar las dependencias del ecosistema HAYATE, desde la selección inicial hasta la actualización continua, pasando por la seguridad, compliance de licencias y monitoreo de vulnerabilidades. Es el documento de referencia obligatorio para garantizar que las ~500+ dependencias distribuidas en 17 motores sean **seguras, estables, compatibles y legalmente compliant**.

### 1.2. Alcance

Este documento cubre:

- ✅ **Principios de gestión** que guían todas las decisiones sobre dependencias
- ✅ **Estrategia de versioning** con Semantic Versioning y pinning
- ✅ **Software Composition Analysis (SCA)** para detección de vulnerabilidades
- ✅ **Supply Chain Security** para proteger contra ataques a la cadena de suministro
- ✅ **License Compliance** para cumplimiento legal de licencias open source
- ✅ **Update Strategy** con procesos de actualización seguros
- ✅ **Herramientas y automatización** para gestión eficiente
- ✅ **Métricas y monitoreo** para calidad continua

### 1.3. Por qué Dependency Management en HAYATE

En un sistema que maneja:
- **Criptografía post-cuántica** (dependencias criptográficas críticas)
- **Datos legales sensibles** (compliance regulatorio)
- **Operaciones en tiempo real** (rescates, emergencias veterinarias)
- **Integraciones con terceros** (SENASA, FEI, pasarelas de pago)
- **Edge computing** (dispositivos móviles en campo)

...una dependencia vulnerable o incompatible puede comprometer **seguridad, disponibilidad y compliance legal**. Por eso, la gestión de dependencias no es opcional; es una **barrera de seguridad crítica**.

---

## 2. Principios de Gestión de Dependencias

### 2.1. Los 10 Principios de Dependency Management HAYATE

| # | Principio | Descripción | Implementación |
|---|-----------|-------------|----------------|
| **DM1** | **Security First** | Toda dependencia debe ser evaluada por seguridad antes de adoptar | SCA scanning, vulnerability databases |
| **DM2** | **Minimal Surface Area** | Usar solo lo necesario; menos dependencias = menor riesgo | Tree-shaking, bundle analysis |
| **DM3** | **Pinned Versions** | Versiones exactas en producción, ranges en desarrollo | Lock files, exact versions |
| **DM4** | **Trusted Sources** | Solo dependencias de fuentes verificadas y mantenidas | Registry allowlisting, provenance |
| **DM5** | **Regular Updates** | Actualizaciones frecuentes pero controladas | Automated PRs, scheduled updates |
| **DM6** | **License Compliance** | Todas las licencias deben ser compatibles con nuestro uso | License scanning, policy enforcement |
| **DM7** | **Supply Chain Integrity** | Verificar integridad de paquetes desde origen hasta deploy | Signatures, SBOM, provenance |
| **DM8** | **Transparency** | Visibilidad completa del dependency tree | SBOM generation, dependency graphs |
| **DM9** | **Automation over Manual** | Automatizar todo lo posible | Dependabot, Renovate, CI/CD checks |
| **DM10** | **Documentation** | Documentar decisiones de dependencias críticas | ADRs, dependency decision records |

### 2.2. Comparación: Dependency Management Tradicional vs. HAYATE

| Aspecto | Tradicional | HAYATE |
|---------|-------------|--------|
| **Versioning** | Latest o ranges amplios | Pinned versions + Semantic Versioning |
| **Security Scanning** | Manual o post-incident | Automated en CI/CD, cada PR |
| **License Check** | No se hace | Obligatorio antes de merge |
| **Supply Chain** | No considerado | SBOM + signatures + provenance |
| **Updates** | Reactivos (cuando hay CVE) | Proactivos (automated PRs) |
| **Dependency Tree** | Desconocido | SBOM completo y versionado |
| **Vulnerability Response** | Días o semanas | Horas para critical, días para high |
| **Documentation** | Ninguna | ADRs para dependencias críticas |

---

## 3. Estrategia de Versioning

### 3.1. Semantic Versioning (SemVer)

**Formato:** `MAJOR.MINOR.PATCH`

| Componente | Incremento cuando | Ejemplo |
|------------|-------------------|---------|
| **MAJOR** | Breaking changes incompatibles | 1.0.0 → 2.0.0 |
| **MINOR** | Nuevas features backwards-compatible | 1.0.0 → 1.1.0 |
| **PATCH** | Bug fixes backwards-compatible | 1.0.0 → 1.0.1 |

**Pre-release versions:** `1.0.0-alpha.1`, `1.0.0-beta.2`, `1.0.0-rc.1`

**Build metadata:** `1.0.0+20261210` (no afecta precedence)

### 3.2. Version Pinning Strategy

**Por ambiente:**

| Ambiente | Estrategia | Ejemplo | Justificación |
|----------|-----------|---------|---------------|
| **Production** | Exact version pinning | `"express": "4.18.2"` | Reproducibilidad, seguridad |
| **Staging** | Exact version pinning | `"express": "4.18.2"` | Mirror de production |
| **Development** | Caret ranges | `"express": "^4.18.2"` | Flexibilidad para testing |
| **CI/CD** | Lock file | `package-lock.json` | Consistencia en builds |

**Por tipo de dependencia:**

| Tipo | Estrategia | Ejemplo | Justificación |
|------|-----------|---------|---------------|
| **Core/Framework** | Exact pinning | `"react": "18.2.0"` | Estabilidad crítica |
| **Security/Crypto** | Exact pinning + audit | `"@noble/curves": "1.2.0"` | Seguridad máxima |
| **Utilities** | Caret range | `"lodash": "^4.17.21"` | Balance estabilidad/features |
| **Dev dependencies** | Tilde range | `"@types/node": "~20.10.0"` | Flexibilidad para tools |
| **Peer dependencies** | Wide range | `"react": ">=16.8.0"` | Compatibilidad |

### 3.3. Lock Files Strategy

**Archivos de lock obligatorios:**

| Lenguaje | Lock File | Commit en Git | Auto-update |
|----------|-----------|---------------|-------------|
| **Node.js** | `package-lock.json` o `yarn.lock` | ✅ Sí | Dependabot/Renovate |
| **Python** | `poetry.lock` o `Pipfile.lock` | ✅ Sí | Dependabot/Renovate |
| **Go** | `go.sum` | ✅ Sí | Dependabot |
| **Rust** | `Cargo.lock` | ✅ Sí (para binaries) | Dependabot |
| **Java** | `pom.xml` con versiones exactas | ✅ Sí | Dependabot |

**Reglas de lock files:**

1. **Siempre commitear** lock files en Git
2. **Nunca modificar manualmente** lock files
3. **Regenerar** con `npm install` o equivalente
4. **Validar** que lock file match con package.json
5. **Actualizar** solo mediante automated tools o PRs explícitos

---

## 4. Software Composition Analysis (SCA)

### 4.1. SCA Strategy

```plantuml
@startuml SCA_Strategy
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Estrategia de SCA — HAYATE (疾風)

package "🔍 Scanning Layers" {
    rectangle "Pre-Commit\n(Local scanning)" as PreCommit
    rectangle "CI/CD Pipeline\n(Automated scanning)" as CICD
    rectangle "Production\n(Continuous monitoring)" as Production
    rectangle "Incident Response\n(Vulnerability response)" as Incident
}

package "🛡️ Tools" {
    rectangle "Snyk Open Source" as Snyk
    rectangle "GitHub Dependabot" as Dependabot
    rectangle "GitLab Dependency Scanning" as GitLab
    rectangle "OWASP Dependency-Check" as OWASP
    rectangle "Trivy" as Trivy
}

package "📊 Outputs" {
    rectangle "SBOM\n(Software Bill of Materials)" as SBOM
    rectangle "Vulnerability Report" as VulnReport
    rectangle "License Report" as LicenseReport
    rectangle "Dependency Graph" as DepGraph
}

PreCommit --> Snyk : "Local scan"
CICD --> Dependabot : "Automated PRs"
CICD --> Trivy : "Container scan"
Production --> Snyk : "Continuous monitoring"
Incident --> OWASP : "Deep analysis"

Snyk --> SBOM : "Generate"
Snyk --> VulnReport : "Generate"
Dependabot --> VulnReport : "Generate"
Trivy --> VulnReport : "Generate"
OWASP --> LicenseReport : "Generate"
GitLab --> DepGraph : "Generate"

@enduml
```

### 4.2. SCA Tools Comparison

| Herramienta | Tipo | Integración | Costo | Features |
|-------------|------|-------------|-------|----------|
| **Snyk Open Source** | Commercial | GitHub, GitLab, CI/CD | Freemium | Vulnerability scanning, license check, SBOM |
| **GitHub Dependabot** | Native | GitHub | Free (GitHub) | Automated PRs, version updates |
| **GitLab Dependency Scanning** | Native | GitLab | Free (GitLab) | Vulnerability scanning, license check |
| **OWASP Dependency-Check** | Open Source | CI/CD, CLI | Free | CVE scanning, reporting |
| **Trivy** | Open Source | CI/CD, CLI, Docker | Free | Container scanning, SBOM generation |
| **Renovate** | Open Source | GitHub, GitLab | Free | Automated PRs, custom rules |
| **FOSSA** | Commercial | GitHub, GitLab, CI/CD | Paid | License compliance, policy enforcement |

### 4.3. SCA Integration en CI/CD

```yaml
# .github/workflows/sca-scan.yml
name: SCA Scan

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]
  schedule:
    - cron: '0 6 * * 1'  # Weekly on Monday at 6 AM

jobs:
  snyk-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Run Snyk to check for vulnerabilities
        uses: snyk/actions/node@master
        env:
          SNYK_TOKEN: ${{ secrets.SNYK_TOKEN }}
        with:
          args: --severity-threshold=high --json-file-output=snyk-results.json
      
      - name: Upload Snyk results
        uses: actions/upload-artifact@v4
        if: always()
        with:
          name: snyk-results
          path: snyk-results.json
      
      - name: Fail on high/critical vulnerabilities
        if: failure()
        run: |
          echo "High or critical vulnerabilities found. Please fix before merging."
          exit 1
  
  trivy-container-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Build Docker image
        run: docker build -t hayate-app .
      
      - name: Run Trivy vulnerability scanner
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: 'hayate-app'
          format: 'table'
          exit-code: '1'
          severity: 'CRITICAL,HIGH'
  
  generate-sbom:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Generate SBOM with Syft
        uses: anchore/sbom-action@v0
        with:
          format: cyclonedx-json
          output-file: sbom.json
      
      - name: Upload SBOM
        uses: actions/upload-artifact@v4
        with:
          name: sbom
          path: sbom.json
```

### 4.4. SBOM (Software Bill of Materials)

**Formatos soportados:**

| Formato | Estándar | Uso | Herramientas |
|---------|----------|-----|--------------|
| **CycloneDX** | OWASP | Vulnerability management, compliance | Syft, CycloneDX CLI |
| **SPDX** | Linux Foundation | License compliance, procurement | FOSSA, WhiteSource |
| **Package URL (PURL)** | Package URL | Dependency identification | Universal |

**Ejemplo de SBOM en CycloneDX:**

```json
{
  "bomFormat": "CycloneDX",
  "specVersion": "1.4",
  "version": 1,
  "metadata": {
    "timestamp": "2026-12-10T14:30:00Z",
    "tools": [
      {
        "vendor": "Anchore",
        "name": "Syft",
        "version": "0.100.0"
      }
    ],
    "component": {
      "type": "application",
      "name": "hayate-uma",
      "version": "2.1.0"
    }
  },
  "components": [
    {
      "type": "library",
      "name": "express",
      "version": "4.18.2",
      "purl": "pkg:npm/express@4.18.2",
      "hashes": [
        {
          "alg": "SHA-256",
          "content": "abc123..."
        }
      ],
      "licenses": [
        {
          "license": {
            "id": "MIT"
          }
        }
      ]
    },
    {
      "type": "library",
      "name": "@noble/curves",
      "version": "1.2.0",
      "purl": "pkg:npm/%40noble/curves@1.2.0",
      "hashes": [
        {
          "alg": "SHA-256",
          "content": "def456..."
        }
      ],
      "licenses": [
        {
          "license": {
            "id": "MIT"
          }
        }
      ]
    }
  ]
}
```

---

## 5. Supply Chain Security

### 5.1. Supply Chain Threats

| Amenaza | Descripción | Ejemplo Real | Mitigación en HAYATE |
|---------|-------------|--------------|---------------------|
| **Dependency Confusion** | Paquete malicioso con mismo nombre en registry público | SolarWinds, Codecov | Private registry, namespace verification |
| **Typosquatting** | Paquete con nombre similar a popular | `lodash` vs `lodas` | Allowlisting, automated detection |
| **Compromised Maintainer** | Cuenta de maintainer hackeada | Event-stream, UAParser.js | 2FA required, provenance verification |
| **Vulnerable Dependency** | Dependencia con CVE conocido | Log4Shell, Heartbleed | Automated scanning, rapid patching |
| **License Violation** | Dependencia con license incompatible | GPL en proyecto proprietary | License scanning, policy enforcement |
| **Abandoned Dependency** | Mantenedor abandonó el proyecto | Moment.js (parcialmente) | Regular review, active maintenance check |

### 5.2. Supply Chain Security Controls

**Preventive Controls:**

```yaml
# .npmrc (Private registry configuration)
registry=https://npm.pkg.github.com/@hayate
@hayate:registry=https://npm.pkg.github.com/@hayate
//npm.pkg.github.com/:_authToken=${GITHUB_TOKEN}

# Package allowlisting
allowed-registries:
  - https://registry.npmjs.org
  - https://npm.pkg.github.com
  - https://pkgs.dev.azure.com/hayate/_packaging/hayate/npm/registry/
```

**Detective Controls:**

```typescript
// scripts/verify-dependencies.ts
import { execSync } from 'child_process';
import * as fs from 'fs';

interface DependencyCheck {
  name: string;
  version: string;
  hasSignature: boolean;
  hasProvenance: boolean;
  license: string;
  isAllowed: boolean;
}

async function verifyDependencies(): Promise<DependencyCheck[]> {
  const packageJson = JSON.parse(fs.readFileSync('package.json', 'utf-8'));
  const allDeps = {
    ...packageJson.dependencies,
    ...packageJson.devDependencies
  };
  
  const checks: DependencyCheck[] = [];
  
  for (const [name, version] of Object.entries(allDeps)) {
    // Check if package is from allowed registry
    const isAllowed = await checkRegistry(name);
    
    // Check for signature and provenance
    const metadata = await getPackageMetadata(name, version);
    const hasSignature = metadata?.dist?.signatures?.length > 0;
    const hasProvenance = metadata?.dist?.attestations?.length > 0;
    
    // Check license
    const license = metadata?.license || 'UNKNOWN';
    
    checks.push({
      name,
      version: version as string,
      hasSignature,
      hasProvenance,
      license,
      isAllowed
    });
  }
  
  return checks;
}

async function checkRegistry(packageName: string): Promise<boolean> {
  const allowedRegistries = [
    'https://registry.npmjs.org',
    'https://npm.pkg.github.com'
  ];
  
  // Implementation would check actual registry source
  return true;
}

async function getPackageMetadata(name: string, version: string): Promise<any> {
  // Fetch from registry API
  const response = await fetch(`https://registry.npmjs.org/${name}/${version}`);
  return response.json();
}

// Run verification
verifyDependencies().then(checks => {
  const failed = checks.filter(c => !c.isAllowed || !c.hasSignature);
  
  if (failed.length > 0) {
    console.error('❌ Dependency verification failed:');
    failed.forEach(dep => {
      console.error(`  - ${dep.name}@${dep.version}`);
      if (!dep.isAllowed) console.error('    ❌ Not from allowed registry');
      if (!dep.hasSignature) console.error('    ❌ No signature');
    });
    process.exit(1);
  }
  
  console.log('✅ All dependencies verified');
});
```

**Corrective Controls:**

```yaml
# Security incident response plan
dependency-incident-response:
  severity-levels:
    critical:
      response-time: "1 hour"
      actions:
        - "Isolate affected systems"
        - "Patch or remove vulnerable dependency"
        - "Notify security team"
        - "Post-incident review within 24h"
    high:
      response-time: "24 hours"
      actions:
        - "Create patch PR"
        - "Review and merge within 24h"
        - "Deploy to staging"
        - "Deploy to production"
    medium:
      response-time: "7 days"
      actions:
        - "Schedule update in next sprint"
        - "Test in staging"
        - "Deploy to production"
    low:
      response-time: "30 days"
      actions:
        - "Add to backlog"
        - "Update in regular maintenance"
```

### 5.3. Package Provenance Verification

```typescript
// scripts/verify-provenance.ts
import { execSync } from 'child_process';

interface ProvenanceResult {
  packageName: string;
  version: string;
  hasProvenance: boolean;
  buildSource: string;
  buildService: string;
  verified: boolean;
}

async function verifyProvenance(packageName: string, version: string): Promise<ProvenanceResult> {
  try {
    // Use npm to check attestations
    const result = execSync(`npm view ${packageName}@${version} dist.attestations --json`, {
      encoding: 'utf-8'
    });
    
    const attestations = JSON.parse(result);
    
    if (!attestations || attestations.length === 0) {
      return {
        packageName,
        version,
        hasProvenance: false,
        buildSource: 'unknown',
        buildService: 'unknown',
        verified: false
      };
    }
    
    // Verify provenance statement
    const provenance = attestations[0]?.bundle?.attestations?.[0];
    const predicate = provenance?.predicate;
    
    return {
      packageName,
      version,
      hasProvenance: true,
      buildSource: predicate?.buildConfig?.source?.uri || 'unknown',
      buildService: predicate?.buildConfig?.builder?.id || 'unknown',
      verified: true
    };
  } catch (error) {
    return {
      packageName,
      version,
      hasProvenance: false,
      buildSource: 'unknown',
      buildService: 'unknown',
      verified: false
    };
  }
}

// Usage
const criticalDeps = [
  { name: 'express', version: '4.18.2' },
  { name: '@noble/curves', version: '1.2.0' },
  { name: 'jsonwebtoken', version: '9.0.2' }
];

Promise.all(criticalDeps.map(dep => verifyProvenance(dep.name, dep.version)))
  .then(results => {
    console.table(results);
    
    const unverified = results.filter(r => !r.verified);
    if (unverified.length > 0) {
      console.error('⚠️  Unverified dependencies:');
      unverified.forEach(dep => {
        console.error(`  - ${dep.packageName}@${dep.version}`);
      });
    }
  });
```

---

## 6. License Compliance

### 6.1. License Categories

| Categoría | Licencias | Uso en HAYATE | Restricciones |
|-----------|-----------|---------------|---------------|
| **Permissive** | MIT, Apache 2.0, BSD, ISC | ✅ Permitidas | Minimal restrictions |
| **Weak Copyleft** | LGPL, MPL, EPL | ⚠️ Con revisión | Must link dynamically |
| **Strong Copyleft** | GPL, AGPL | ❌ Prohibidas | Requires open source |
| **Proprietary** | Commercial licenses | ⚠️ Con aprobación | Requires purchase |
| **Public Domain** | CC0, Unlicense | ✅ Permitidas | No restrictions |
| **Unknown** | No license specified | ❌ Prohibidas | Legal risk |

### 6.2. License Policy

```yaml
# license-policy.yml
allowed-licenses:
  - MIT
  - Apache-2.0
  - BSD-2-Clause
  - BSD-3-Clause
  - ISC
  - CC0-1.0
  - Unlicense
  - MPL-2.0
  - LGPL-2.1
  - LGPL-3.0

restricted-licenses:
  - GPL-2.0
  - GPL-3.0
  - AGPL-3.0
  - SSPL-1.0

prohibited-licenses:
  - Any license not in allowed list
  - Unknown licenses
  - Custom licenses without legal review

exceptions:
  - package: "some-critical-package"
    license: "GPL-3.0"
    reason: "No alternative available"
    approved-by: "legal@hayate.io"
    expires: "2027-12-31"
```

### 6.3. License Scanning

```yaml
# .github/workflows/license-check.yml
name: License Compliance Check

on:
  pull_request:
    branches: [main]

jobs:
  license-check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Check licenses with FOSSA
        uses: fossas/fossa-action@v1
        with:
          api-key: ${{ secrets.FOSSA_API_KEY }}
          run-tests: true
      
      - name: Check licenses with license-checker
        run: |
          npx license-checker --production --onlyAllow "MIT;Apache-2.0;BSD-2-Clause;BSD-3-Clause;ISC" --failOnViolation
      
      - name: Generate license report
        run: |
          npx license-checker --production --json > license-report.json
      
      - name: Upload license report
        uses: actions/upload-artifact@v4
        with:
          name: license-report
          path: license-report.json
```

### 6.4. License Report Example

```json
{
  "license-report": {
    "generated-at": "2026-12-10T14:30:00Z",
    "total-dependencies": 247,
    "compliant": 245,
    "non-compliant": 2,
    "dependencies": [
      {
        "name": "express",
        "version": "4.18.2",
        "license": "MIT",
        "compliant": true,
        "category": "permissive"
      },
      {
        "name": "@noble/curves",
        "version": "1.2.0",
        "license": "MIT",
        "compliant": true,
        "category": "permissive"
      },
      {
        "name": "problematic-package",
        "version": "1.0.0",
        "license": "GPL-3.0",
        "compliant": false,
        "category": "strong-copyleft",
        "action-required": "Replace with MIT/Apache alternative or get legal approval"
      }
    ]
  }
}
```

---

## 7. Update Strategy

### 7.1. Update Frequency

| Tipo de Update | Frecuencia | Automatización | Review Required |
|----------------|------------|----------------|-----------------|
| **Security patches** | Inmediato (0-7 días) | Automated PR | Security team approval |
| **Bug fixes (patch)** | Semanal | Automated PR | Tech lead approval |
| **Minor features** | Mensual | Automated PR | Team review |
| **Major versions** | Trimestral | Manual PR | Architecture review |
| **Critical dependencies** | Según vendor | Manual | Security + Architecture |

### 7.2. Automated Update Tools

**Dependabot Configuration:**

```yaml
# .github/dependabot.yml
version: 2
updates:
  # npm packages
  - package-ecosystem: "npm"
    directory: "/"
    schedule:
      interval: "weekly"
      day: "monday"
      time: "06:00"
    open-pull-requests-limit: 10
    reviewers:
      - "hayate/tech-leads"
    labels:
      - "dependencies"
      - "automated"
    commit-message:
      prefix: "chore(deps):"
    security-updates-only: false
    allow:
      - dependency-type: "all"
    ignore:
      - dependency-name: "typescript"
        update-types: ["version-update:semver-major"]
  
  # GitHub Actions
  - package-ecosystem: "github-actions"
    directory: "/"
    schedule:
      interval: "weekly"
    reviewers:
      - "hayate/devops"
    labels:
      - "ci-cd"
      - "automated"
  
  # Docker
  - package-ecosystem: "docker"
    directory: "/"
    schedule:
      interval: "weekly"
    reviewers:
      - "hayate/devops"
    labels:
      - "docker"
      - "automated"
  
  # Python (for AI/ML)
  - package-ecosystem: "pip"
    directory: "/ai-platform"
    schedule:
      interval: "weekly"
    reviewers:
      - "hayate/ai-team"
    labels:
      - "dependencies"
      - "python"
      - "automated"
  
  # Go (for infrastructure)
  - package-ecosystem: "gomod"
    directory: "/infrastructure"
    schedule:
      interval: "weekly"
    reviewers:
      - "hayate/infra-team"
    labels:
      - "dependencies"
      - "go"
      - "automated"
```

**Renovate Configuration:**

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [
    "config:base",
    ":semanticCommits",
    ":automergePatch",
    ":automergeMinor"
  ],
  "packageRules": [
    {
      "matchUpdateTypes": ["patch"],
      "automerge": true,
      "automergeType": "pr",
      "labels": ["automerge", "patch"]
    },
    {
      "matchUpdateTypes": ["minor"],
      "automerge": true,
      "automergeType": "pr",
      "labels": ["automerge", "minor"]
    },
    {
      "matchUpdateTypes": ["major"],
      "labels": ["major-update"],
      "reviewers": ["team:tech-leads"]
    },
    {
      "matchPackagePatterns": ["^@hayate/"],
      "enabled": false
    },
    {
      "matchPackageNames": ["typescript"],
      "updateTypes": ["major"],
      "enabled": false
    }
  ],
  "schedule": ["before 6am on Monday"],
  "timezone": "America/Argentina/Buenos_Aires"
}
```

### 7.3. Update Process

**Para Security Patches (Critical/High):**

```plantuml
@startuml Security_Patch_Process
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Proceso de Security Patch — HAYATE (疾風)

start

:Vulnerabilidad detectada\n(CVE publicado);

:Dependabot/Snyk crea PR\nautomático;

if (¿Severity Critical?) then (Sí)
    :Alerta a Security Team\n(PagerDuty);
    :PR marcado como urgent;
    :Review en < 1 hora;
else (No - High)
    :PR en cola normal;
    :Review en < 24 horas;
endif

:CI/CD ejecuta tests\ny security scan;

if (¿Tests passing?) then (Sí)
    :Security team aprueba;
    :Merge a main;
    :Deploy urgente a production;
    :Monitoreo 24h;
else (No)
    :Investigar failure;
    :Fix conflicts;
    :Re-run CI/CD;
endif

:Post-incident review\n(si es critical);

stop

@enduml
```

**Para Major Updates:**

```markdown
# Major Update Process

## 1. Assessment (1-2 días)
- [ ] Review changelog y breaking changes
- [ ] Evaluar impacto en código base
- [ ] Identificar dependencias afectadas
- [ ] Estimar esfuerzo de migración

## 2. Planning (1 día)
- [ ] Crear migration plan
- [ ] Identificar riesgos
- [ ] Definir rollback strategy
- [ ] Asignar responsables

## 3. Implementation (1-5 días)
- [ ] Actualizar dependencia en feature branch
- [ ] Fix breaking changes
- [ ] Actualizar tests
- [ ] Run full test suite

## 4. Testing (2-3 días)
- [ ] Unit tests passing
- [ ] Integration tests passing
- [ ] E2E tests passing
- [ ] Performance tests (no regression)
- [ ] Security scan (no new vulnerabilities)

## 5. Review (1 día)
- [ ] Code review completo
- [ ] Architecture review (si aplica)
- [ ] Security review (si es dependency crítica)

## 6. Deployment (1 día)
- [ ] Deploy a staging
- [ ] Smoke tests en staging
- [ ] Deploy a production (canary)
- [ ] Monitoreo 48h

## 7. Documentation (0.5 días)
- [ ] Actualizar documentación
- [ ] Comunicar cambios al equipo
- [ ] ADR si es decisión arquitectónica
```

### 7.4. Rollback Strategy

```yaml
# Rollback procedures
rollback-strategy:
  automated:
    conditions:
      - "CI/CD tests fail after update"
      - "Performance regression > 10%"
      - "Security vulnerability introduced"
    actions:
      - "Automated revert PR"
      - "Notify team in Slack"
      - "Create incident ticket"
  
  manual:
    conditions:
      - "Breaking change not caught by tests"
      - "Compatibility issue with other dependencies"
      - "License compliance issue"
    actions:
      - "Revert commit manually"
      - "Investigate root cause"
      - "Create fix PR"
      - "Post-mortem if critical"
  
  emergency:
    conditions:
      - "Production outage caused by dependency"
      - "Security breach via dependency"
    actions:
      - "Immediate rollback to last known good version"
      - "Incident response team activated"
      - "Post-mortem within 24h"
      - "Security audit if breach"
```

---

## 8. Herramientas y Automatización

### 8.1. Toolchain Completo

| Categoría | Herramienta | Uso | Integración |
|-----------|-------------|-----|-------------|
| **SCA Scanning** | Snyk, Trivy, OWASP Dependency-Check | Vulnerability detection | CI/CD, IDE |
| **Automated Updates** | Dependabot, Renovate | Version updates | GitHub/GitLab |
| **License Compliance** | FOSSA, WhiteSource, Scancode | License scanning | CI/CD |
| **SBOM Generation** | Syft, CycloneDX, SPDX | Bill of materials | CI/CD |
| **Package Registry** | npm, PyPI, GitHub Packages | Package hosting | CI/CD |
| **Private Registry** | GitHub Packages, Azure Artifacts | Internal packages | CI/CD |
| **Dependency Review** | GitHub Dependency Review | PR analysis | GitHub PRs |
| **Vulnerability Database** | NVD, GitHub Advisory, Snyk DB | CVE information | Automated |
| **Policy Enforcement** | OPA, Snyk Policies | Custom rules | CI/CD |
| **Monitoring** | Snyk Monitor, Dependabot Alerts | Continuous monitoring | Production |

### 8.2. IDE Integration

**VS Code Extensions:**

```json
{
  "recommendations": [
    "snyk-security.snyk-vulnerability-scanner",
    "github.vscode-pull-request-github",
    "redhat.vscode-yaml",
    "editorconfig.editorconfig"
  ]
}
```

**Pre-commit Hooks:**

```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v4.5.0
    hooks:
      - id: check-yaml
      - id: check-json
      - id: check-toml
  
  - repo: https://github.com/snyk/pre-commit
    rev: v1.0.0
    hooks:
      - id: snyk-iac
      - id: snyk-container
  
  - repo: https://github.com/gitleaks/gitleaks
    rev: v8.18.0
    hooks:
      - id: gitleaks
```

### 8.3. CI/CD Pipeline Integration

```yaml
# Complete dependency management pipeline
name: Dependency Management

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]
  schedule:
    - cron: '0 6 * * 1'  # Weekly

jobs:
  install-and-cache:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      - run: npm ci
  
  lint-and-test:
    needs: install-and-cache
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      - run: npm ci
      - run: npm run lint
      - run: npm run test
  
  security-scan:
    needs: install-and-cache
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: snyk/actions/node@master
        env:
          SNYK_TOKEN: ${{ secrets.SNYK_TOKEN }}
        with:
          args: --severity-threshold=high
  
  license-check:
    needs: install-and-cache
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: fossas/fossa-action@v1
        with:
          api-key: ${{ secrets.FOSSA_API_KEY }}
  
  sbom-generation:
    needs: install-and-cache
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: anchore/sbom-action@v0
        with:
          format: cyclonedx-json
          output-file: sbom.json
      - uses: actions/upload-artifact@v4
        with:
          name: sbom
          path: sbom.json
  
  dependency-review:
    if: github.event_name == 'pull_request'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/dependency-review-action@v3
        with:
          fail-on-severity: high
          deny-licenses: GPL-3.0, AGPL-3.0
```

---

## 9. Métricas y Monitoreo

### 9.1. Dependency Health Metrics

| Métrica | Target | Medición | Frecuencia |
|---------|--------|----------|------------|
| **Vulnerabilities (Critical)** | 0 | Snyk/Dependabot | Daily |
| **Vulnerabilities (High)** | 0 | Snyk/Dependabot | Daily |
| **Vulnerabilities (Medium)** | < 5 | Snyk/Dependabot | Weekly |
| **Vulnerabilities (Low)** | < 20 | Snyk/Dependabot | Weekly |
| **Outdated Dependencies** | < 10% | npm outdated | Weekly |
| **License Violations** | 0 | FOSSA/Scancode | Each PR |
| **SBOM Coverage** | 100% | Syft/CycloneDX | Each build |
| **Dependency Freshness** | < 90 days old | Custom script | Monthly |
| **Update Success Rate** | > 95% | CI/CD metrics | Monthly |
| **Time to Patch (Critical)** | < 7 days | Incident tracking | Per incident |

### 9.2. Dashboard de Dependencias

```typescript
// scripts/dependency-dashboard.ts
import { execSync } from 'child_process';
import * as fs from 'fs';

interface DependencyMetrics {
  total: number;
  vulnerable: {
    critical: number;
    high: number;
    medium: number;
    low: number;
  };
  outdated: number;
  licenseViolations: number;
  lastUpdated: string;
}

async function generateDashboard(): Promise<DependencyMetrics> {
  // Run Snyk test
  const snykResults = execSync('snyk test --json', { encoding: 'utf-8' });
  const snykData = JSON.parse(snykResults);
  
  // Count vulnerabilities by severity
  const vulnerabilities = {
    critical: 0,
    high: 0,
    medium: 0,
    low: 0
  };
  
  snykData.vulnerabilities?.forEach((vuln: any) => {
    vulnerabilities[vuln.severity]++;
  });
  
  // Check outdated dependencies
  const outdatedResults = execSync('npm outdated --json', { encoding: 'utf-8' });
  const outdatedDeps = JSON.parse(outdatedResults);
  const outdatedCount = Object.keys(outdatedDeps).length;
  
  // Check license violations
  const licenseResults = execSync('npx license-checker --production --json', { encoding: 'utf-8' });
  const licenses = JSON.parse(licenseResults);
  const licenseViolations = Object.values(licenses).filter((dep: any) => 
    !['MIT', 'Apache-2.0', 'BSD-2-Clause', 'BSD-3-Clause', 'ISC'].includes(dep.licenses)
  ).length;
  
  return {
    total: Object.keys(licenses).length,
    vulnerable: vulnerabilities,
    outdated: outdatedCount,
    licenseViolations,
    lastUpdated: new Date().toISOString()
  };
}

// Generate and print dashboard
generateDashboard().then(metrics => {
  console.log('📊 Dependency Health Dashboard');
  console.log('==============================');
  console.log(`Total Dependencies: ${metrics.total}`);
  console.log(`Vulnerabilities:`);
  console.log(`  - Critical: ${metrics.vulnerable.critical}`);
  console.log(`  - High: ${metrics.vulnerable.high}`);
  console.log(`  - Medium: ${metrics.vulnerable.medium}`);
  console.log(`  - Low: ${metrics.vulnerable.low}`);
  console.log(`Outdated Dependencies: ${metrics.outdated}`);
  console.log(`License Violations: ${metrics.licenseViolations}`);
  console.log(`Last Updated: ${metrics.lastUpdated}`);
  
  // Save to file for CI/CD
  fs.writeFileSync('dependency-metrics.json', JSON.stringify(metrics, null, 2));
});
```

### 9.3. Alerting Strategy

| Alert | Condition | Severity | Action |
|-------|-----------|----------|--------|
| **Critical Vulnerability** | CVE con CVSS >= 9.0 | P0 | Immediate patch, incident response |
| **High Vulnerability** | CVE con CVSS 7.0-8.9 | P1 | Patch within 24h |
| **Medium Vulnerability** | CVE con CVSS 4.0-6.9 | P2 | Patch within 7 days |
| **Low Vulnerability** | CVE con CVSS < 4.0 | P3 | Patch within 30 days |
| **License Violation** | Non-compliant license detected | P1 | Remove or get legal approval |
| **Abandoned Dependency** | No updates in > 2 years | P3 | Find alternative |
| **Major Version Available** | New major version released | P4 | Evaluate and plan migration |
| **Dependency Count Increase** | > 10% increase in dependencies | P3 | Review and optimize |

---

## 10. ADRs de Dependency Management

### 10.1. ADR-DM-001: Pinned Versions en Production

- **Estado**: Aceptado
- **Contexto**: Versiones no pinned pueden causar builds no reproducibles y bugs inesperados.
- **Decisión**: Usar versiones exactas en production (`"express": "4.18.2"`) y lock files commiteados en Git.
- **Consecuencias**:
  - ✅ Builds reproducibles
  - ✅ Menor riesgo de breaking changes
  - ✅ Debugging más fácil
  - ⚠️ Requiere actualizaciones manuales más frecuentes
  - ⚠️ Puede retrasar adopción de fixes de seguridad

### 10.2. ADR-DM-002: Automated Security Scanning en CI/CD

- **Estado**: Aceptado
- **Contexto**: Vulnerabilidades en dependencias pueden comprometer todo el sistema.
- **Decisión**: Integrar Snyk/Trivy en CI/CD para scanning automático en cada PR y deploy.
- **Consecuencias**:
  - ✅ Detección temprana de vulnerabilidades
  - ✅ Prevención de dependencias inseguras en production
  - ✅ Compliance con security policies
  - ⚠️ Puede bloquear PRs legítimos (false positives)
  - ⚠️ Requiere mantenimiento de reglas y excepciones
  - ⚠️ Costo de herramientas comerciales

### 10.3. ADR-DM-003: SBOM Generation para Cada Build

- **Estado**: Aceptado
- **Contexto**: Necesidad de visibilidad completa de dependencias para compliance y security.
- **Decisión**: Generar SBOM (CycloneDX/SPDX) en cada build y almacenarlo como artifact.
- **Consecuencias**:
  - ✅ Visibilidad completa de dependency tree
  - ✅ Compliance con regulaciones (EO 14028)
  - ✅ Faster incident response
  - ⚠️ Overhead de storage para SBOMs
  - ⚠️ Requiere herramientas de SBOM management
  - ⚠️ Necesita integración con vulnerability databases

### 10.4. ADR-DM-004: Private Registry para Internal Packages

- **Estado**: Aceptado
- **Contexto**: Paquetes internos no deben estar en registries públicos por seguridad y control.
- **Decisión**: Usar GitHub Packages/Azure Artifacts como private registry para paquetes @hayate/*.
- **Consecuencias**:
  - ✅ Control de acceso a paquetes internos
  - ✅ Mejor security y compliance
  - ✅ Versioning y provenance tracking
  - ⚠️ Costo de hosting
  - ⚠️ Requiere authentication setup
  - ⚠️ Necesita mirror de paquetes públicos para resiliencia

### 10.5. ADR-DM-005: License Compliance Automation

- **Estado**: Aceptado
- **Contexto**: Licencias incompatibles pueden crear riesgos legales significativos.
- **Decisión**: Automated license scanning con FOSSA/Scancode en CI/CD, con policy enforcement.
- **Consecuencias**:
  - ✅ Prevención de license violations
  - ✅ Compliance legal automático
  - ✅ Visibilidad de license obligations
  - ⚠️ Puede bloquear PRs por licencias borderline
  - ⚠️ Requiere mantenimiento de license database
  - ⚠️ Necesita proceso de exceptions para casos especiales

### 10.6. ADR-DM-006: Weekly Automated Updates con Renovate

- **Estado**: Aceptado
- **Contexto**: Actualizaciones manuales son lentas y propensas a errores; se necesita automatización.
- **Decisión**: Usar Renovate para automated PRs semanales con automerge para patch/minor updates.
- **Consecuencias**:
  - ✅ Dependencies siempre actualizadas
  - ✅ Security patches aplicados rápidamente
  - ✅ Menos carga manual para developers
  - ⚠️ Puede generar muchos PRs (noise)
  - ⚠️ Requiere review cuidadoso de major updates
  - ⚠️ Necesita monitoreo de update success rate

### 10.7. ADR-DM-007: Supply Chain Security con Provenance Verification

- **Estado**: Aceptado
- **Contexto**: Ataques a supply chain (SolarWinds, Codecov) demuestran necesidad de verificar provenance.
- **Decisión**: Requerir provenance verification para dependencias críticas, usar private registry con signatures.
- **Consecuencias**:
  - ✅ Protección contra dependency confusion attacks
  - ✅ Verificación de integridad de paquetes
  - ✅ Compliance con supply chain security standards
  - ⚠️ Complejidad de implementación
  - ⚠️ Requiere soporte de registries (npm, PyPI)
  - ⚠️ Puede limitar disponibilidad de algunos paquetes

---

## 11. Referencias Cruzadas

### 11.1. Documentos Relacionados

| Documento | Ubicación | Relación |
|-----------|-----------|----------|
| **Coding Standards** | `00_Global/E_Calidad_Diseño/Coding_Standards.md` | Coding practices |
| **Security Threat Model** | `00_Global/C_Seguridad_Datos/Security_Threat_Model.md` | Security considerations |
| **Integration Guide** | `00_Global/D_Operaciones/Integration_Guide.md` | CI/CD integration |
| **Testing Strategy** | `00_Global/E_Calidad_Diseño/Testing_Strategy.md` | Testing dependencies |
| **Compliance Framework** | `00_Global/C_Seguridad_Datos/Compliance_Framework.md` | License compliance |

### 11.2. Estándares y Frameworks Externos

| Estándar/Framework | Organización | URL | Aplicación |
|--------------------|--------------|-----|------------|
| **Semantic Versioning** | SemVer | https://semver.org/ | Versioning strategy |
| **CycloneDX** | OWASP | https://cyclonedx.org/ | SBOM format |
| **SPDX** | Linux Foundation | https://spdx.dev/ | SBOM format |
| **Package URL** | Package URL | https://github.com/package-url/purl-spec | Dependency identification |
| **SLSA** | OpenSSF | https://slsa.dev/ | Supply chain security |
| **Sigstore** | OpenSSF | https://www.sigstore.dev/ | Package signing |
| **OpenSSF Scorecard** | OpenSSF | https://securityscorecards.dev/ | Open source security |
| **CVE** | MITRE | https://cve.mitre.org/ | Vulnerability identification |
| **CVSS** | FIRST | https://www.first.org/cvss/ | Vulnerability scoring |
| **NVD** | NIST | https://nvd.nist.gov/ | Vulnerability database |

### 11.3. Herramientas Recomendadas

| Categoría | Herramienta | Uso | Costo |
|-----------|-------------|-----|-------|
| **SCA Scanning** | Snyk Open Source | Vulnerability detection | Freemium |
| **Automated Updates** | Dependabot | Version updates | Free (GitHub) |
| **Automated Updates** | Renovate | Custom update rules | Free (self-hosted) |
| **License Compliance** | FOSSA | License scanning | Paid |
| **License Compliance** | Scancode Toolkit | License detection | Free (open source) |
| **SBOM Generation** | Syft | SBOM creation | Free (open source) |
| **SBOM Management** | Dependency-Track | SBOM analysis | Free (open source) |
| **Container Scanning** | Trivy | Container vulnerabilities | Free (open source) |
| **Package Registry** | GitHub Packages | Private registry | Free tier available |
| **Package Registry** | Azure Artifacts | Private registry | Paid |
| **IDE Integration** | Snyk VS Code | Local scanning | Freemium |
| **CI/CD Integration** | GitHub Actions | Automated scanning | Free tier available |

---

## 📝 Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-10 | Gastón Ruiz | Creación inicial de Dependency Management con principios, versioning, SCA, supply chain security, license compliance, update strategy, herramientas, métricas y 7 ADRs |

---

## 📎 Anexos

- **Anexo A:** Dependabot configuration (`.github/dependabot.yml`)
- **Anexo B:** Renovate configuration (`renovate.json`)
- **Anexo C:** Snyk configuration (`.snyk`)
- **Anexo D:** FOSSA configuration (`.fossa.yml`)
- **Anexo E:** SBOM templates (`00_Global/E_Calidad_Diseño/Dependency_Management/SBOM_Templates/`)
- **Anexo F:** License policy (`00_Global/E_Calidad_Diseño/Dependency_Management/License_Policy.md`)
- **Anexo G:** Dependency decision records (`00_Global/E_Calidad_Diseño/Dependency_Management/Dependency_ADRs/`)
- **Anexo H:** Semantic Versioning Specification (`https://semver.org/`)
- **Anexo I:** CycloneDX Specification (`https://cyclonedx.org/specification/overview/`)
- **Anexo J:** SLSA Framework (`https://slsa.dev/`)
- **Anexo K:** OpenSSF Scorecard (`https://securityscorecards.dev/`)
- **Anexo L:** NVD Database (`https://nvd.nist.gov/`)

---

<div align="center">
<i>疾風 — "Viento veloz" — Dependencias seguras, actualizadas y compliant</i>
</div>

<div align="center">
<i>Documento perteneciente al proyecto HAYATE — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>📦 Este documento contiene la estrategia de gestión de dependencias. Acceso obligatorio para todos los desarrolladores y DevOps.</i>
</div>