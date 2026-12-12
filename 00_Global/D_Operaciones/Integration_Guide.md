# Integration Guide — Guía de Integración Continua, DevSecOps, GitOps y Observabilidad

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **Categoría:** D_Operaciones  
> **Motor Transversal:** —  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Operaciones — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por CTOs, SREs, DevOps Leads, Security Engineers y auditores de compliance  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Principios de DevSecOps y GitOps](#2-principios-de-devsecops-y-gitops)
- [3. Arquitectura de Pipelines CI/CD](#3-arquitectura-de-pipelines-cicd)
- [4. Infrastructure as Code (IaC) y GitOps](#4-infrastructure-as-code-iac-y-gitops)
- [5. Estrategias de Despliegue Multi-Región](#5-estrategias-de-despliegue-multi-región)
- [6. Observabilidad Nativa (Logs, Métricas, Traces)](#6-observabilidad-nativa-logs-métricas-traces)
- [7. FinOps y Gestión de Costos](#7-finops-y-gestión-de-costos)
- [8. Seguridad en el Pipeline (DevSecOps)](#8-seguridad-en-el-pipeline-devsecops)
- [9. ADRs de Operaciones](#9-adrs-de-operaciones)
- [10. Referencias Cruzadas](#10-referencias-cruzadas)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **Integration Guide** define la **estrategia completa de operaciones, despliegue y observabilidad** de HAYATE. Establece cómo los 17 motores del sistema se construyen, prueban, despliegan, monitorean y optimizan en un entorno multi-región, multi-tenant y con requisitos críticos de disponibilidad (99.99% para operaciones de rescate y veterinaria de emergencia).

### 1.2. Alcance

Este documento cubre:

- ✅ **CI/CD y DevSecOps**: Pipelines automatizados con seguridad integrada
- ✅ **GitOps**: Gestión declarativa de infraestructura y aplicaciones
- ✅ **Infrastructure as Code (IaC)**: Terraform, Pulumi, Crossplane
- ✅ **Estrategias de Despliegue**: Blue-green, canary, multi-región
- ✅ **Observabilidad**: Logs, métricas, traces con OpenTelemetry
- ✅ **FinOps**: Gestión de costos cloud con showback/chargeback
- ✅ **Seguridad en Pipeline**: SAST, DAST, SCA, container scanning, secrets detection
- ✅ **Chaos Engineering**: Pruebas de resiliencia en producción

### 1.3. Audiencia

- **SREs y DevOps Engineers**: Implementación y operación de pipelines
- **Desarrolladores Senior**: Integración de sus motores en el pipeline
- **Security Engineers**: Controles de seguridad en CI/CD
- **FinOps Analysts**: Optimización de costos cloud
- **CTOs y VP Engineering**: Estrategia operacional y métricas

---

## 2. Principios de DevSecOps y GitOps

### 2.1. Los 10 Principios de Operaciones HAYATE

| # | Principio | Descripción | Implementación |
|---|-----------|-------------|----------------|
| **OP1** | **Everything as Code** | Infraestructura, configuración, políticas y pipelines son código versionado | Terraform, Helm, ArgoCD, OPA |
| **OP2** | **Automate Everything** | Si se hace más de una vez, se automatiza | CI/CD, GitOps, Policy as Code |
| **OP3** | **Shift Left Security** | Seguridad desde el commit, no en producción | SAST, SCA, secrets detection en PR |
| **OP4** | **Immutable Infrastructure** | No se modifica infraestructura en vivo; se reemplaza | Container images, GitOps sync |
| **OP5** | **Declarative over Imperative** | Se describe el estado deseado, no los pasos | Kubernetes manifests, Terraform |
| **OP6** | **Observability by Default** | Logs, métricas y traces desde el día 1 | OpenTelemetry, Prometheus, Grafana |
| **OP7** | **Cost Transparency** | Cada recurso tiene owner y métrica de eficiencia | FinOps, showback, chargeback |
| **OP8** | **Fail Fast, Recover Faster** | Detección temprana, recuperación automática | Circuit breakers, auto-remediation |
| **OP9** | **You Build It, You Run It** | Los equipos son responsables de sus servicios en producción | SRE dedicado por motor |
| **OP10** | **Continuous Improvement** | Cada incidente mejora el sistema | Post-mortems blameless, action items |

### 2.2. GitOps vs. DevOps Tradicional

| Aspecto | DevOps Tradicional | GitOps (HAYATE) |
|---------|-------------------|-----------------|
| **Fuente de verdad** | Scripts imperativos | Repositorio Git (declarativo) |
| **Despliegue** | Push desde CI | Pull desde cluster (ArgoCD) |
| **Rollback** | Manual o script | `git revert` + sync automático |
| **Auditoría** | Logs de CI/CD | Git history (inmutable) |
| **Drift detection** | Manual | Automático (ArgoCD) |
| **Multi-cluster** | Complejo | Nativo (ArgoCD Applications) |
| **Policy enforcement** | Post-deploy | Pre-merge (OPA, Kyverno) |

---

## 3. Arquitectura de Pipelines CI/CD

### 3.1. Diagrama de Arquitectura CI/CD

```plantuml
@startuml CICD_Architecture
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Arquitectura de Pipelines CI/CD — HAYATE (疾風)

package "📝 Desarrollo" {
    actor "Desarrollador" as Dev
    rectangle "Feature Branch" as Feature
    rectangle "Pull Request" as PR
}

package "🔍 Validación (Pre-Merge)" {
    rectangle "SAST\n(SonarQube, Semgrep)" as SAST
    rectangle "SCA\n(Snyk, Dependabot)" as SCA
    rectangle "Secrets Detection\n(GitLeaks, TruffleHog)" as Secrets
    rectangle "Unit Tests\n(Cobertura > 85%)" as UnitTests
    rectangle "Policy as Code\n(OPA, Kyverno)" as Policy
}

package "🏗️ Build & Test" {
    rectangle "Build Container\n(Multi-stage Dockerfile)" as Build
    rectangle "Integration Tests\n(PostgreSQL, Redis)" as IntTests
    rectangle "E2E Tests\n(Playwright, Cypress)" as E2E
    rectangle "Performance Tests\n(k6, Locust)" as PerfTests
    rectangle "Security Tests\n(DAST, ZAP)" as DAST
}

package "📦 Registry & Storage" {
    rectangle "Container Registry\n(Harbor, ECR)" as Registry
    rectangle "Helm Charts\n(ChartMuseum)" as Helm
    rectangle "Terraform Modules\n(Private Registry)" as Terraform
}

package "🚀 Deploy (GitOps)" {
    rectangle "ArgoCD\n(Sync Controller)" as ArgoCD
    rectangle "Kubernetes\n(Multi-cluster)" as K8s
    rectangle "Flagger\n(Canary Controller)" as Flagger
}

package "📊 Observabilidad" {
    rectangle "OpenTelemetry\n(Traces, Metrics, Logs)" as OTel
    rectangle "Prometheus + Grafana" as Prometheus
    rectangle "ELK Stack / Datadog" as ELK
    rectangle "Jaeger / Tempo" as Jaeger
}

Dev --> Feature : "1. Commit código"
Feature --> PR : "2. Crear Pull Request"
PR --> SAST : "3. Análisis estático"
PR --> SCA : "4. Análisis dependencias"
PR --> Secrets : "5. Detección de secretos"
PR --> UnitTests : "6. Tests unitarios"
PR --> Policy : "7. Validación de políticas"

SAST --> Build : "8. Si pasa, build"
SCA --> Build
Secrets --> Build
UnitTests --> Build
Policy --> Build

Build --> Registry : "9. Push imagen"
Build --> Helm : "10. Push chart"

Registry --> ArgoCD : "11. Detectar nueva versión"
ArgoCD --> K8s : "12. Sync declarativo"
K8s --> Flagger : "13. Canary deployment"
Flagger --> PerfTests : "14. Validar performance"
Flagger --> K8s : "15. Promover o rollback"

K8s --> OTel : "16. Emitir telemetría"
OTel --> Prometheus : "17. Métricas"
OTel --> ELK : "18. Logs"
OTel --> Jaeger : "19. Traces"

@enduml
```

### 3.2. Fases del Pipeline

| Fase | Herramientas | Duración Objetivo | Gate Criteria |
|------|--------------|-------------------|---------------|
| **Pre-Merge** | GitHub Actions, SAST, SCA, Secrets | < 10 min | 0 vulnerabilidades críticas, cobertura > 85% |
| **Build** | Docker BuildKit, multi-stage | < 5 min | Imagen < 500MB, sin secrets |
| **Integration Tests** | Testcontainers, PostgreSQL, Redis | < 15 min | 100% tests passing |
| **E2E Tests** | Playwright, Cypress | < 20 min | Critical paths passing |
| **Performance Tests** | k6, Locust | < 10 min | Latencia p95 < 200ms |
| **Security Tests** | OWASP ZAP, Trivy | < 15 min | 0 vulnerabilidades altas |
| **Deploy to Staging** | ArgoCD, Helm | < 5 min | Health checks passing |
| **Canary Deploy** | Flagger, Prometheus | < 30 min | Error rate < 1%, latency p95 < 200ms |
| **Promote to Production** | ArgoCD, manual approval | < 5 min | Approval de 2 reviewers |

### 3.3. Pipeline por Tipo de Motor

| Tipo de Motor | Pipeline Especial | Consideraciones |
|---------------|-------------------|-----------------|
| **Motores de Dominio** (UMA, VITA, etc.) | Standard CI/CD + E2E | Testing de dominio, migraciones de BD |
| **KIDŌ (Offline)** | Mobile CI/CD + Edge AI | Build iOS/Android, TFLite models |
| **KIZUSHI (Audit)** | High-security pipeline | Firma PQC en artifacts, WORM logs |
| **OMOTE (Portal)** | Performance-focused | Lighthouse > 90, Core Web Vitals |
| **TSUNAGU (Integrations)** | Contract testing | Pact tests, API versioning |
| **AI Platform** | ML pipeline | Model validation, A/B testing |

---

## 4. Infrastructure as Code (IaC) y GitOps

### 4.1. Stack de IaC

| Capa | Herramienta | Uso | Repositorio |
|------|-------------|-----|-------------|
| **Cloud Provisioning** | Terraform | AWS/GCP resources, VPCs, EKS | `infra/terraform/` |
| **Kubernetes Config** | Helm + Kustomize | Charts por motor, overlays por env | `infra/helm/` |
| **GitOps Sync** | ArgoCD | Declarative sync, drift detection | `infra/argocd/` |
| **Policy as Code** | OPA + Kyverno | Validación de manifests, security policies | `infra/policies/` |
| **Secrets Management** | HashiCorp Vault + External Secrets | Rotación automática, encryption at rest | `infra/vault/` |
| **Service Mesh** | Istio | mTLS, traffic management, observability | `infra/istio/` |
| **Database Migrations** | Flyway + Liquibase | Versionado de schemas, rollback | `infra/migrations/` |

### 4.2. Estructura de Repositorios GitOps

```
hayate-infra/
├── terraform/
│   ├── modules/
│   │   ├── eks-cluster/
│   │   ├── rds-postgresql/
│   │   ├── elasticache-redis/
│   │   └── s3-worm/
│   ├── environments/
│   │   ├── staging/
│   │   └── production/
│   └── state/
│       └── remote-backend.tf
├── helm/
│   ├── charts/
│   │   ├── hayate-uma/
│   │   ├── hayate-vita/
│   │   ├── hayate-rescue/
│   │   └── ... (17 motores)
│   └── values/
│       ├── staging.yaml
│       └── production.yaml
├── argocd/
│   ├── applications/
│   │   ├── uma-app.yaml
│   │   ├── vita-app.yaml
│   │   └── ...
│   └── projects/
│       └── hayate.yaml
├── policies/
│   ├── opa/
│   │   ├── require-resource-limits.rego
│   │   └── forbid-latest-tag.rego
│   └── kyverno/
│       └── enforce-pod-security.yaml
└── vault/
    ├── policies/
    └── secrets/
```

### 4.3. GitOps Flow con ArgoCD

```plantuml
@startuml GitOps_Flow
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title GitOps Flow — ArgoCD + Kubernetes — HAYATE (疾風)

actor "Desarrollador" as Dev
participant "Git Repository\n(helm-charts)" as Git
participant "ArgoCD\n(Sync Controller)" as ArgoCD
participant "Kubernetes\nCluster" as K8s
participant "Prometheus" as Prometheus
participant "AlertManager" as Alert

Dev -> Git : "1. Commit Helm chart\n(nueva versión de motor)"
Git -> ArgoCD : "2. Webhook notification"
ArgoCD -> Git : "3. Pull changes"
ArgoCD -> ArgoCD : "4. Diff vs. live state"
ArgoCD -> K8s : "5. Apply manifests\n(declarative sync)"
K8s -> K8s : "6. Rolling update\n(blue-green o canary)"
K8s -> Prometheus : "7. Emit metrics"
Prometheus -> Alert : "8. Alert si SLO breach"
Alert -> ArgoCD : "9. Auto-rollback\n(si error rate > 5%)"

note right of ArgoCD
  Drift detection cada 3 min
  Auto-sync habilitado
  Manual approval para production
end note

@enduml
```

### 4.4. Políticas de GitOps (OPA/Rego)

**Ejemplo: Require Resource Limits**

```rego
package kubernetes.admission

deny[msg] {
    input.request.kind.kind == "Pod"
    not input.request.object.spec.containers[_].resources.limits
    msg := "Container must have resource limits defined"
}

deny[msg] {
    input.request.kind.kind == "Pod"
    not input.request.object.spec.containers[_].resources.requests
    msg := "Container must have resource requests defined"
}
```

**Ejemplo: Forbid Latest Tag**

```rego
package kubernetes.admission

deny[msg] {
    input.request.kind.kind == "Pod"
    image := input.request.object.spec.containers[_].image
    endswith(image, ":latest")
    msg := "Container image must not use 'latest' tag"
}
```

---

## 5. Estrategias de Despliegue Multi-Región

### 5.1. Arquitectura Multi-Región

```plantuml
@startuml Multi_Region_Architecture
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Arquitectura Multi-Región — HAYATE (疾風)

cloud "Región Primaria\n(us-east-1)" as Primary {
    rectangle "EKS Cluster\n(Active)" as EKS1
    rectangle "RDS Primary\n(Multi-AZ)" as RDS1
    rectangle "ElastiCache\n(Redis Cluster)" as Redis1
    rectangle "S3\n(WORM + Versioning)" as S31
}

cloud "Región Secundaria\n(eu-west-1)" as Secondary {
    rectangle "EKS Cluster\n(Standby)" as EKS2
    rectangle "RDS Replica\n(Read Replica)" as RDS2
    rectangle "ElastiCache\n(Replica)" as Redis2
    rectangle "S3\n(Cross-Region Replication)" as S32
}

cloud "Región Terciaria\n(ap-southeast-1)" as Tertiary {
    rectangle "EKS Cluster\n(Standby)" as EKS3
    rectangle "RDS Replica" as RDS3
    rectangle "S3\n(Cross-Region Replication)" as S33
}

database "Route 53\n(Global DNS)" as DNS
rectangle "CloudFront\n(CDN Global)" as CDN

Users --> CDN : "1. Request"
CDN --> DNS : "2. Resolve"
DNS --> EKS1 : "3. Route to primary\n(90% traffic)"
DNS --> EKS2 : "4. Route to secondary\n(10% traffic - canary)"

EKS1 --> RDS1 : "5. Read/Write"
EKS1 --> Redis1 : "6. Cache"
RDS1 --> RDS2 : "7. Async replication\n(< 1s lag)"
S31 --> S32 : "8. Cross-region sync"

EKS2 --> RDS2 : "9. Read-only"
EKS2 --> Redis2 : "10. Cache replica"

note right of Primary
  RTO: < 1 hora
  RPO: < 15 minutos
  99.99% uptime SLA
end note

note right of Secondary
  Warm standby
  Auto-promotion en failover
  10% traffic para testing
end note

@enduml
```

### 5.2. Estrategias de Despliegue

| Estrategia | Uso | Riesgo | Rollback Time |
|------------|-----|--------|---------------|
| **Blue-Green** | Deployments críticos (UMA, VITA, RESCUE) | Bajo | < 1 min (DNS switch) |
| **Canary** | Deployments regulares (10% → 25% → 50% → 100%) | Medio | < 5 min (Flagger auto-rollback) |
| **Rolling Update** | Deployments no críticos | Bajo | < 10 min |
| **Shadow/Traffic Mirroring** | Testing de performance en producción | Muy bajo | N/A (no afecta usuarios) |
| **Feature Flags** | Activación gradual de features | Muy bajo | Instantáneo (LaunchDarkly) |

### 5.3. Failover Automático

**Trigger de Failover:**
- Health check failure > 3 min
- Error rate > 10% por 5 min
- Latencia p95 > 1s por 10 min
- RDS lag > 30s

**Proceso de Failover:**
1. **Detección**: Prometheus + AlertManager detectan anomaly
2. **Decisión**: Runbook automatizado evalúa severidad
3. **DNS Switch**: Route 53 actualiza weights (90% → 0% primary, 10% → 100% secondary)
4. **Promote DB**: RDS replica promovida a primary
5. **Validation**: Health checks en secondary cluster
6. **Notification**: PagerDuty + Slack alertan a on-call
7. **Post-Mortem**: Análisis de causa raíz en 48h

**RTO Objetivo**: < 30 minutos  
**RPO Objetivo**: < 5 minutos

---

## 6. Observabilidad Nativa (Logs, Métricas, Traces)

### 6.1. Three Pillars of Observability

```plantuml
@startuml Observability_Pillars
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Three Pillars of Observability — HAYATE (疾風)

package "📊 Metrics (Prometheus + Grafana)" {
    rectangle "SLIs\n(Service Level Indicators)" as SLIs
    rectangle "SLOs\n(Service Level Objectives)" as SLOs
    rectangle "SLAs\n(Service Level Agreements)" as SLAs
    rectangle "Business Metrics\n(MRR, Churn, NPS)" as Business
}

package "📝 Logs (ELK / Datadog)" {
    rectangle "Application Logs\n(JSON estructurado)" as AppLogs
    rectangle "Audit Logs\n(KIZUSHI WORM)" as AuditLogs
    rectangle "Security Logs\n(WAF, IAM)" as SecLogs
    rectangle "Access Logs\n(API Gateway)" as AccessLogs
}

package "🔗 Traces (Jaeger / Tempo)" {
    rectangle "Distributed Traces\n(OpenTelemetry)" as Traces
    rectangle "Service Dependencies" as Deps
    rectangle "Latency Breakdown" as Latency
    rectangle "Error Propagation" as Errors
}

SLIs --> SLOs : "Definen"
SLOs --> SLAs : "Soportan"
AppLogs --> AuditLogs : "Alimentan"
Traces --> Deps : "Revelan"
Traces --> Latency : "Miden"

@enduml
```

### 6.2. SLIs, SLOs y SLAs por Motor

| Motor | SLI | SLO | SLA | Error Budget |
|-------|-----|-----|-----|--------------|
| **UMA** | % requests < 200ms | 99.9% | 99.9% | 43 min/month |
| **VITA** | % HC queries < 100ms | 99.95% | 99.9% | 21 min/month |
| **RESCUE** | % sync success | 99.99% | 99.99% | 4 min/month |
| **KIZUSHI** | % events sealed < 1s | 99.999% | 99.99% | 26 sec/month |
| **OMOTE** | % page loads < 2.5s (LCP) | 99.9% | 99.9% | 43 min/month |
| **KIDŌ** | % offline sync success | 99.95% | 99.9% | 21 min/month |

### 6.3. Métricas de Negocio

| Métrica | Fuente | Frecuencia | Dashboard |
|---------|--------|------------|-----------|
| **MRR (Monthly Recurring Revenue)** | OMOTE + ERP | Diario | Grafana + Metabase |
| **Churn Rate** | HITO + OMOTE | Mensual | Metabase |
| **NPS (Net Promoter Score)** | OMOTE (surveys) | Trimestral | Metabase |
| **Adopciones Exitosas** | MATCH | Mensual | Metabase |
| **Equinos Rescatados** | RESCUE | Mensual | Metabase |
| **Tiempo de Respuesta a Emergencias** | RESCUE + NOTIFY | Por incidente | Grafana |
| **Costo por Equino Gestionado** | FinOps | Mensual | Metabase |

### 6.4. Alerting Strategy

| Severidad | Canal | Tiempo de Respuesta | Ejemplo |
|-----------|-------|---------------------|---------|
| **P0 - Critical** | PagerDuty + SMS + Slack | < 15 min | Site down, data breach, PQC failure |
| **P1 - High** | PagerDuty + Slack | < 30 min | SLO breach > 5%, payment failures |
| **P2 - Medium** | Slack + Email | < 2 hours | Elevated error rate, latency degradation |
| **P3 - Low** | Email | < 24 hours | Non-critical warnings, capacity planning |
| **P4 - Info** | Dashboard only | Next business day | Info logs, routine metrics |

---

## 7. FinOps y Gestión de Costos

### 7.1. Principios de FinOps

1. **Todos son responsables de costos**: No solo Finanzas; Engineering, Product y Business participan.
2. **Visibilidad en tiempo real**: Dashboards de costos por motor, equipo, feature.
3. **Optimización continua**: Right-sizing, reserved instances, spot instances.
4. **Unit economics**: Costo por equino gestionado, costo por transacción, costo por usuario activo.
5. **Showback y chargeback**: Cada equipo ve su consumo; business units son chargebacked.

### 7.2. Distribución de Costos Cloud

| Categoría | % del Total | Optimización | Responsable |
|-----------|-------------|--------------|-------------|
| **Compute (EKS, EC2)** | 35% | Right-sizing, spot instances, autoscaling | Platform Team |
| **Database (RDS, ElastiCache)** | 25% | Reserved instances, read replicas, caching | Data Team |
| **Storage (S3, EBS)** | 15% | Lifecycle policies, compression, deduplication | Data Team |
| **Network (CloudFront, NAT)** | 10% | CDN caching, compression, regional traffic | Platform Team |
| **Security (WAF, KMS, Vault)** | 8% | Key rotation, policy optimization | Security Team |
| **Observability (Datadog, Grafana)** | 5% | Sampling, retention policies | SRE Team |
| **ML/AI (SageMaker, GPU)** | 2% | Spot instances, model optimization | AI Team |

### 7.3. Métricas de Eficiencia

| Métrica | Objetivo | Medición |
|---------|----------|----------|
| **Cost per Equino** | < USD 5/mes | Total cloud costs / equinos activos |
| **Cost per Transaction** | < USD 0.01 | Total API costs / API calls |
| **Cost per User** | < USD 2/mes | Total costs / active users |
| **Reserved Instance Coverage** | > 70% | RI utilization / total compute |
| **Spot Instance Usage** | > 30% (non-critical workloads) | Spot hours / total hours |
| **Idle Resource %** | < 5% | Unused resources / total resources |
| **Cloud Waste** | < 3% de spend total | Waste identified / total spend |

### 7.4. Herramientas de FinOps

| Herramienta | Uso | Integración |
|-------------|-----|-------------|
| **AWS Cost Explorer** | Análisis de costos | AWS Console |
| **Kubecost** | Kubernetes cost allocation | EKS clusters |
| **Infracost** | Terraform cost estimation | CI/CD pipelines |
| **CloudHealth** | Multi-cloud cost management | AWS, GCP |
| **Metabase** | Business cost dashboards | Data warehouse |
| **Custom FinOps Dashboard** | Unit economics | Grafana + Prometheus |

---

## 8. Seguridad en el Pipeline (DevSecOps)

### 8.1. Shift-Left Security Strategy

```plantuml
@startuml Shift_Left_Security
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Shift-Left Security — DevSecOps Pipeline — HAYATE (疾風)

rectangle "📝 IDE / Local" as IDE {
    rectangle "Pre-commit Hooks\n(GitLeaks, TruffleHog)" as PreCommit
    rectangle "IDE Plugins\n(Snyk, SonarLint)" as IDEPlugins
}

rectangle "🔍 Pull Request" as PR {
    rectangle "SAST\n(SonarQube, Semgrep)" as SAST
    rectangle "SCA\n(Snyk, Dependabot)" as SCA
    rectangle "Secrets Detection\n(GitLeaks)" as Secrets
    rectangle "Policy as Code\n(OPA, Checkov)" as Policy
    rectangle "License Compliance\n(FOSSA)" as License
}

rectangle "🏗️ Build" as Build {
    rectangle "Container Scanning\n(Trivy, Snyk Container)" as Container
    rectangle "SBOM Generation\n(Syft, CycloneDX)" as SBOM
    rectangle "Image Signing\n(Cosign, Notation)" as Signing
}

rectangle "🧪 Test" as Test {
    rectangle "DAST\n(OWASP ZAP)" as DAST
    rectangle "IAST\n(Contrast Security)" as IAST
    rectangle "Fuzzing\n(AFL, libFuzzer)" as Fuzzing
}

rectangle "🚀 Deploy" as Deploy {
    rectangle "Runtime Protection\n(Falco, Sysdig)" as Runtime
    rectangle "WAF Rules\n(AWS WAF)" as WAF
    rectangle "Compliance Scan\n(Prow, kube-bench)" as Compliance
}

IDE --> PreCommit
IDE --> IDEPlugins
PreCommit --> PR
PR --> SAST
PR --> SCA
PR --> Secrets
PR --> Policy
PR --> License
SAST --> Build
SCA --> Build
Build --> Container
Build --> SBOM
Build --> Signing
Container --> Test
DAST --> Deploy
IAST --> Deploy
Deploy --> Runtime
Deploy --> WAF
Deploy --> Compliance

note right of PreCommit
  Bloquea commits con
  secrets o vulnerabilidades
  críticas antes de push
end note

note right of SAST
  Análisis estático
  de código fuente
  (CWE, OWASP Top 10)
end note

note right of Container
  Scanning de imágenes
  contra CVE databases
  (NVD, GHSA)
end note

note right of Runtime
  Detección de anomalías
  en tiempo de ejecución
  (behavioral analysis)
end note

@enduml
```

### 8.2. Herramientas de Seguridad por Fase

| Fase | Herramienta | Detección | Bloqueo |
|------|-------------|-----------|---------|
| **Pre-commit** | GitLeaks, TruffleHog | Secrets, credentials | Yes (pre-commit hook) |
| **PR** | SonarQube, Semgrep | Code vulnerabilities (CWE) | Yes (required check) |
| **PR** | Snyk, Dependabot | Dependency vulnerabilities (CVE) | Yes (required check) |
| **PR** | OPA, Checkov | IaC misconfigurations | Yes (policy violation) |
| **Build** | Trivy, Snyk Container | Container vulnerabilities | Yes (gate) |
| **Build** | Syft, CycloneDX | SBOM generation | No (informative) |
| **Build** | Cosign, Notation | Image signing | Yes (verification) |
| **Test** | OWASP ZAP | Runtime vulnerabilities (DAST) | Yes (gate) |
| **Deploy** | Falco, Sysdig | Runtime anomalies | Yes (alert + block) |
| **Deploy** | Prow, kube-bench | Kubernetes compliance | Yes (gate) |

### 8.3. SBOM (Software Bill of Materials)

**Generación con Syft:**

```bash
# Generar SBOM en formato CycloneDX
syft hayate-uma:latest -o cyclonedx-json > sbom-uma.json

# Generar SBOM en formato SPDX
syft hayate-vita:latest -o spdx-json > sbom-vita.json

# Analizar SBOM con Grype
grype sbom-uma.json --fail-on high
```

**Integración en Pipeline:**

```yaml
# .github/workflows/sbom.yml
name: SBOM Generation
on:
  push:
    branches: [main]

jobs:
  generate-sbom:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Generate SBOM
        uses: anchore/sbom-action@v0
        with:
          image: hayate/${{ github.event.repository.name }}:latest
          format: cyclonedx-json
          output-file: sbom.json
      
      - name: Upload SBOM to Dependency Track
        uses: dependency-track/gh-action@v1
        with:
          apiToken: ${{ secrets.DT_API_TOKEN }}
          projectName: ${{ github.event.repository.name }}
          sbomFile: sbom.json
```

---

## 9. ADRs de Operaciones

### 9.1. ADR-OPS-001: GitOps con ArgoCD para Gestión Declarativa

- **Estado**: Aceptado
- **Contexto**: Los despliegues imperativos son propensos a errores y difíciles de auditar; se necesita un enfoque declarativo.
- **Decisión**: Implementar GitOps con ArgoCD para sincronización declarativa de Kubernetes manifests desde Git.
- **Consecuencias**:
  - ✅ Rollback instantáneo con `git revert`
  - ✅ Drift detection automático
  - ✅ Auditoría completa via Git history
  - ✅ Multi-cluster management nativo
  - ⚠️ Curva de aprendizaje para equipos
  - ⚠️ Requiere disciplina de Git (no cambios manuales en cluster)
  - ⚠️ Latencia de sync (3 min default, configurable)

### 9.2. ADR-OPS-002: Multi-Región Active-Standby con RTO < 1h

- **Estado**: Aceptado
- **Contexto**: HAYATE opera en múltiples jurisdicciones con requisitos de disponibilidad crítica; una caída de región no puede detener operaciones de rescate.
- **Decisión**: Implementar arquitectura multi-región active-standby con RDS cross-region replication, S3 cross-region replication y Route 53 failover.
- **Consecuencias**:
  - ✅ RTO < 1 hora, RPO < 15 minutos
  - ✅ Resiliencia ante caídas de región completa
  - ✅ Compliance con regulaciones de data residency
  - ⚠️ Costo 2.5x vs. single-region
  - ⚠️ Complejidad de replicación de datos
  - ⚠️ Testing de failover requiere coordinación

### 9.3. ADR-OPS-003: Observabilidad con OpenTelemetry como Estándar

- **Estado**: Aceptado
- **Contexto**: La observabilidad fragmentada (diferentes herramientas por motor) impide troubleshooting eficiente.
- **Decisión**: Adoptar OpenTelemetry como estándar único para traces, metrics y logs, con backend agnóstico (Prometheus, Jaeger, ELK).
- **Consecuencias**:
  - ✅ Vendor-neutral (no lock-in)
  - ✅ Correlation de traces across services
  - ✅ Context propagation automático
  - ⚠️ Overhead de instrumentation (~5% latency)
  - ⚠️ Requiere adopción en todos los motores
  - ⚠️ Costo de storage de traces (sampling necesario)

### 9.4. ADR-OPS-004: FinOps con Unit Economics por Motor

- **Estado**: Aceptado
- **Contexto**: Los costos cloud crecen sin visibilidad de qué motor o feature los genera; se necesita atribución granular.
- **Decisión**: Implementar FinOps con Kubecost para Kubernetes, tags obligatorios por motor, y dashboards de unit economics (cost per equino, cost per transaction).
- **Consecuencias**:
  - ✅ Visibilidad de costos por motor y equipo
  - ✅ Optimización basada en datos (right-sizing, RIs)
  - ✅ Accountability de equipos sobre su consumo
  - ⚠️ Overhead de tagging y governance
  - ⚠️ Requiere cultura de costo-consciencia
  - ⚠️ Complejidad de atribución en shared services

### 9.5. ADR-OPS-005: Chaos Engineering Semestral con GameDays

- **Estado**: Aceptado
- **Contexto**: La resiliencia no se puede probar solo en teoría; se necesitan fallos controlados en producción para validar DR plans.
- **Decisión**: Implementar Chaos Engineering con Gremlin/Chaos Toolkit, GameDays semestrales con escenarios realistas (region failure, database corruption, network partition).
- **Consecuencias**:
  - ✅ Validación real de DR plans
  - ✅ Identificación de single points of failure
  - ✅ Cultura de resiliencia en equipos
  - ⚠️ Riesgo de impacto en producción (mitigado con blast radius control)
  - ⚠️ Requiere coordinación y comunicación
  - ⚠️ Costo de tiempo de engineering

### 9.6. ADR-OPS-006: Policy as Code con OPA para Compliance Continuo

- **Estado**: Aceptado
- **Contexto**: El compliance manual (auditorías anuales) no escala; se necesita validación continua de políticas de seguridad y compliance.
- **Decisión**: Implementar OPA (Open Policy Agent) para validar Kubernetes manifests, Terraform plans y API requests contra políticas de seguridad y compliance.
- **Consecuencias**:
  - ✅ Compliance continuo, no puntual
  - ✅ Prevención de misconfigurations antes de deploy
  - ✅ Audit trail de policy decisions
  - ⚠️ Complejidad de escribir y mantener policies
  - ⚠️ Posibles falsos positivos (bloqueo de deploys legítimos)
  - ⚠️ Requiere expertise en Rego (lenguaje de OPA)

### 9.7. ADR-OPS-007: Container Image Signing con Cosign para Supply Chain Security

- **Estado**: Aceptado
- **Contexto**: Los ataques a supply chain (SolarWinds, Codecov) demuestran que las imágenes de container pueden ser comprometidas; se necesita verificación de integridad.
- **Decisión**: Implementar firma de imágenes con Cosign (Sigstore) y verificación en admission controllers (Kyverno) antes de deploy.
- **Consecuencias**:
  - ✅ Prevención de imágenes no autorizadas
  - ✅ Supply chain security end-to-end
  - ✅ Compliance con SLSA (Supply-chain Levels for Software Artifacts)
  - ⚠️ Overhead de gestión de claves
  - ⚠️ Requiere integración en todos los pipelines
  - ⚠️ Complejidad de key rotation

---

## 10. Referencias Cruzadas

### 10.1. Documentos Relacionados

| Documento | Ubicación | Relación |
|-----------|-----------|----------|
| **System Architecture Overview** | `00_Global/B_Arquitectura/System_Architecture_Overview.md` | Arquitectura base |
| **Security Threat Model** | `00_Global/C_Seguridad_Datos/Security_Threat_Model.md` | Amenazas a mitigar |
| **Compliance Framework** | `00_Global/C_Seguridad_Datos/Compliance_Framework.md` | Requisitos de compliance |
| **Data Strategy** | `00_Global/C_Seguridad_Datos/Data_Strategy.md` | Estrategia de datos |
| **KIDŌ Engine Architecture** | `00_Global/B_Arquitectura/KIDO_Engine_Architecture.md` | Offline-first |
| **KIZUSHI Engine Architecture** | `00_Global/B_Arquitectura/KIZUSHI_Engine_Architecture.md` | Audit & WORM |
| **Disaster Recovery Plan** | `00_Global/D_Operaciones/Disaster_Recovery_Plan.md` | Plan de DR |
| **Crisis Management Protocol** | `00_Global/D_Operaciones/Crisis_Management_Protocol.md` | Gestión de crisis |
| **Offline First Strategy** | `00_Global/D_Operaciones/Offline_First_Strategy.md` | Estrategia offline |

### 10.2. Estándares y Frameworks Externos

| Estándar/Framework | Organización | URL | Aplicación |
|--------------------|--------------|-----|------------|
| **SLSA** | OpenSSF | https://slsa.dev/ | Supply chain security |
| **NIST SP 800-161** | NIST | https://csrc.nist.gov/ | Supply chain risk management |
| **ISO 27001** | ISO | https://www.iso.org/ | Security management |
| **SOC 2 Type II** | AICPA | https://www.aicpa.org/ | Security controls |
| **OpenTelemetry** | CNCF | https://opentelemetry.io/ | Observability |
| **ArgoCD** | CNCF | https://argoproj.github.io/ | GitOps |
| **OPA** | CNCF | https://www.openpolicyagent.org/ | Policy as Code |
| **Terraform** | HashiCorp | https://www.terraform.io/ | IaC |
| **Kubernetes** | CNCF | https://kubernetes.io/ | Container orchestration |
| **FinOps Framework** | FinOps Foundation | https://www.finops.org/ | Cloud cost management |
| **Chaos Engineering** | Principles | https://principlesofchaos.org/ | Resilience testing |
| **DORA Metrics** | DevOps Research | https://dora.dev/ | DevOps performance |

### 10.3. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **CI/CD** | GitHub Actions, GitLab CI | Pipeline automation |
| **GitOps** | ArgoCD, Flux | Declarative sync |
| **IaC** | Terraform, Pulumi, Crossplane | Cloud provisioning |
| **Container Registry** | Harbor, AWS ECR | Image storage + signing |
| **Secrets Management** | HashiCorp Vault, AWS Secrets Manager | Secrets rotation |
| **Observability** | Prometheus, Grafana, OpenTelemetry | Metrics, traces, logs |
| **Log Management** | ELK Stack, Datadog, Loki | Centralized logging |
| **APM** | Datadog, New Relic, Dynatrace | Application performance |
| **Chaos Engineering** | Gremlin, Chaos Toolkit | Resilience testing |
| **Policy as Code** | OPA, Kyverno, Checkov | Compliance enforcement |
| **Container Scanning** | Trivy, Snyk Container, Grype | Vulnerability detection |
| **SAST** | SonarQube, Semgrep, CodeQL | Code security |
| **SCA** | Snyk, Dependabot, FOSSA | Dependency security |
| **DAST** | OWASP ZAP, Burp Suite | Runtime security |
| **FinOps** | Kubecost, Infracost, CloudHealth | Cost optimization |
| **Incident Management** | PagerDuty, Opsgenie | Alerting + on-call |
| **Post-Mortem** | Jira, Notion, Blameless | Incident learning |

---

## 📝 Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-10 | Gastón Ruiz | Creación inicial del Integration Guide con CI/CD, DevSecOps, GitOps, IaC, multi-región, observabilidad, FinOps y seguridad en pipeline |

---

## 📎 Anexos

- **Anexo A:** Pipeline templates por motor (`00_Global/D_Operaciones/Pipeline_Templates/`)
- **Anexo B:** Terraform modules library (`00_Global/D_Operaciones/Terraform_Modules/`)
- **Anexo C:** Helm charts por motor (`00_Global/D_Operaciones/Helm_Charts/`)
- **Anexo D:** OPA policies library (`00_Global/D_Operaciones/OPA_Policies/`)
- **Anexo E:** Runbooks de operaciones (`00_Global/D_Operaciones/Runbooks/`)
- **Anexo F:** SLI/SLO definitions por motor (`00_Global/D_Operaciones/SLO_Definitions.md`)
- **Anexo G:** FinOps dashboards y reportes (`00_Global/D_Operaciones/FinOps_Dashboards/`)
- **Anexo H:** Chaos Engineering scenarios (`00_Global/D_Operaciones/Chaos_Scenarios.md`)
- **Anexo I:** OpenTelemetry instrumentation guide (`00_Global/D_Operaciones/OpenTelemetry_Guide.md`)
- **Anexo J:** SLSA compliance checklist (`00_Global/D_Operaciones/SLSA_Checklist.md`)

---

<div align="center">
<i>疾風 — "Viento veloz" — La excelencia operacional como pilar de HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al proyecto HAYATE — Nivel: Premium Enterprise</i>
</div>