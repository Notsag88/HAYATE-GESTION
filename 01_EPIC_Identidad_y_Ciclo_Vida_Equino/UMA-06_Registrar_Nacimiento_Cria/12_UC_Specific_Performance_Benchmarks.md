# 12_UC_Specific_Performance_Benchmarks — Benchmarks de Performance Específicos del UC UMA-06: Registrar Nacimiento

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-06 — Registrar Nacimiento  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-22  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Benchmarks de Performance — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por SREs, Performance Engineers, Architects, Legal Counsel, Compliance Officers, DPOs y auditores de SLA regulatorio y ético  
> **Estándar de Referencia:** ISO 25010 (Performance Efficiency), SPEC, TPC, OWASP MASVS Performance, Load Testing Best Practices, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 9  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodología de Benchmarking](#2-metodología-de-benchmarking)
- [3. Arquitectura de Referencia para Benchmarks](#3-arquitectura-de-referencia-para-benchmarks)
- [4. Benchmarks por Componente](#4-benchmarks-por-componente)
- [5. Benchmarks por Operación CRUD+Genealogía+Certificación+DNA](#5-benchmarks-por-operación-crudgenealogíacertificacióndna)
- [6. Benchmarks de Optimistic Locking](#6-benchmarks-de-optimistic-locking)
- [7. Benchmarks de Circuit Breakers](#7-benchmarks-de-circuit-breakers)
- [8. Benchmarks de Validación con Stud Books](#8-benchmarks-de-validación-con-stud-books)
- [9. Benchmarks de Verificación DNA](#9-benchmarks-de-verificación-dna)
- [10. Benchmarks de Emisión de Certificados](#10-benchmarks-de-emisión-de-certificados)
- [11. Benchmarks de Fallbacks Graceful](#11-benchmarks-de-fallbacks-graceful)
- [12. Benchmarks Criptográficos (ZKP + PQC + LTV + AES-256-GCM)](#12-benchmarks-criptográficos-zkp--pqc--ltv--aes-256-gcm)
- [13. Benchmarks de Consent Validation](#13-benchmarks-de-consent-validation)
- [14. Benchmarks de Secuencias Únicas](#14-benchmarks-de-secuencias-únicas)
- [15. Benchmarks de Jobs de Reintento](#15-benchmarks-de-jobs-de-reintento)
- [16. Benchmarks de Append-Only Tables](#16-benchmarks-de-append-only-tables)
- [17. Benchmarks de Base de Datos](#17-benchmarks-de-base-de-datos)
- [18. Benchmarks de Cache (Redis)](#18-benchmarks-de-cache-redis)
- [19. Benchmarks de Event Streaming (Kafka)](#19-benchmarks-de-event-streaming-kafka)
- [20. Benchmarks de Integraciones Externas](#20-benchmarks-de-integraciones-externas)
- [21. Pruebas de Carga (Load Testing)](#21-pruebas-de-carga-load-testing)
- [22. Pruebas de Estrés (Stress Testing)](#22-pruebas-de-estrés-stress-testing)
- [23. Pruebas de Spike (Spike Testing)](#23-pruebas-de-spike-spike-testing)
- [24. Pruebas de Resistencia (Endurance Testing)](#24-pruebas-de-resistencia-endurance-testing)
- [25. Optimizaciones de Performance](#25-optimizaciones-de-performance)
- [26. Monitoreo y Alertas](#26-monitoreo-y-alertas)
- [27. ADRs de Performance](#27-adrs-de-performance)
- [28. Riesgos Específicos de Performance](#28-riesgos-específicos-de-performance)
- [29. Referencias Cruzadas](#29-referencias-cruzadas)
- [30. Historial de Cambios](#30-historial-de-cambios)
- [31. Anexos](#31-anexos)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **UC-Specific Performance Benchmarks** define los **targets de performance medibles** y las **estrategias de testing** para el caso de uso **UMA-06: Registrar Nacimiento**. A diferencia de UC05 (operaciones CRUD+ML con foco en ML inference), UC06 implica **operaciones de registro genealógico con certificación legal** con particularidades críticas de performance:

1. **6 operaciones CRUD+Genealogía+Certificación+DNA** (registrar, validar genealogía, verificar DNA, emitir certificado, notificar organismos, consultar audit trail)
2. **Validación con stud books** (APIs externas con latencia alta)
3. **Verificación DNA opcional** (proceso asíncrono de días/semanas)
4. **Emisión de certificado** con validez legal y firma PQC + LTV
5. **Notificaciones a SENASA y stud books** (APIs externas)
6. **Integración bidireccional** con UMA-05 (detección duplicados) y UMA-11 (genealogía)
7. **Fallback graceful** a validación manual, notificación diferida y certificado temporal
8. **Zero-Knowledge Proofs (ZKP)** para datos DNA
9. **AES-256-GCM encryption** para datos DNA y fotos
10. **Consent validation** con versionado (GDPR Art. 9)
11. **Optimistic locking** con campo `version` para prevenir race conditions
12. **Circuit breakers** con estado en Redis para stud books, SENASA, DNA Lab y KIZUSHI
13. **Append-only writes** en `audit_entries`, `consentimientos_dna`, `notificaciones_senasa`
14. **Secuencias únicas** para UELN provisional y código de caso
15. **Jobs de reintento** con exponential backoff
16. **Cumplimiento de estándares** ISO 11784/11785, UELN, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 9

### 1.2. Propósito

1. **Definir benchmarks cuantitativos** para cada operación CRUD+Genealogía+Certificación+DNA y componente
2. **Establecer metodologías de testing** reproducibles y automatizables
3. **Identificar bottlenecks** potenciales específicos de UC06 (validación stud books, verificación DNA, emisión certificado, ZKP, encryption)
4. **Validar SLAs** con pruebas de carga, estrés, spike y endurance
5. **Optimizar performance** con técnicas específicas (caching, batching, async, circuit breakers)
6. **Monitorear en producción** con métricas y alertas proactivas
7. **Documentar decisiones arquitectónicas** que impactan performance (ADRs)
8. **Gestionar riesgos** de performance con planes de contingencia
9. **Garantizar compliance regulatorio y ético** sin sacrificar performance

### 1.3. Diferencias Clave con UC05

| Aspecto | UMA-05 (Detección Duplicados) | UMA-06 (Registro Nacimiento) |
|---------|------------------------------|------------------------------|
| **Operaciones** | 6 CRUD+ML (detectar, revisar, merge, desambiguar, feedback, auditar) | **6 CRUD+Genealogía+Certificación+DNA** (registrar, validar genealogía, verificar DNA, emitir certificado, notificar organismos, consultar audit trail) |
| **ML Integration** | Core (inference, training, feedback loop) | **No** (no hay ML) |
| **Ethics Oversight** | Sí (auditoría semestral) | **No** (no aplica) |
| **ZKP** | Sí (features ML) | **Sí** (datos DNA) |
| **Differential Privacy** | Sí (training dataset) | **No** (no aplica) |
| **Circuit Breakers** | 5 (ML + GPU + SENASA + Stud Book + FEI) | **4** (Stud Book + SENASA + DNA Lab + KIZUSHI) |
| **GPU Dependency** | Sí (ML inference) | **No** (solo para ZKP opcional) |
| **Feedback Loop** | Sí (revisores → ML training) | **No** (no aplica) |
| **Fallbacks** | 1 (reglas heurísticas) | **3** (validación manual, notificación diferida, certificado temporal) |
| **Latencia p95 target** | < 3000ms (detección completa con ML) | **< 3500ms** (registro completo con validación stud book) |
| **Verificación DNA** | No | **Sí** (opcional, días/semanas) |
| **Certificación legal** | No | **Sí** (PQC + LTV) |
| **Consentimientos** | No | **Sí** (versionados, GDPR Art. 9) |
| **Secuencias únicas** | No | **Sí** (UELN + código caso) |
| **Jobs de reintento** | No | **Sí** (exponential backoff) |

### 1.4. Alcance

Este documento cubre:

- ✅ **Benchmarks por componente** (25+ componentes: API, Services, Stud Book, DNA, Certification, DB, Cache, Queue, External, Crypto, Consent)
- ✅ **Benchmarks por operación CRUD+Genealogía+Certificación+DNA** (6 operaciones: registrar, validar genealogía, verificar DNA, emitir certificado, notificar organismos, consultar audit trail)
- ✅ **Benchmarks específicos** de optimistic locking, circuit breakers, validación stud books, verificación DNA, emisión certificados, fallbacks, ZKP, encryption, consent validation, secuencias únicas, jobs de reintento, append-only
- ✅ **4 tipos de pruebas** (Load, Stress, Spike, Endurance)
- ✅ **Benchmarks específicos** para PostgreSQL, Redis, Kafka, S3 WORM
- ✅ **Benchmarks criptográficos** para ZKP, PQC (ML-DSA-65, Ed25519, SHA-512), LTV, AES-256-GCM
- ✅ **Benchmarks de integraciones** externas (SENASA, Stud Books, DNA Lab, UMA-05, UMA-11)
- ✅ **Estrategias de optimización** con impacto cuantificado
- ✅ **Monitoreo y alertas** con thresholds específicos
- ✅ **10 ADRs de performance** con justificación técnica
- ✅ **12 riesgos** específicos con mitigaciones

---

## 2. Metodología de Benchmarking

### 2.1. Principios de Benchmarking

| # | Principio | Descripción | Implementación |
|---|-----------|-------------|----------------|
| **PB1** | **Reproducibilidad** | Tests pueden ejecutarse múltiples veces con resultados consistentes | Scripts automatizados + ambiente controlado |
| **PB2** | **Aislamiento** | Cada benchmark mide un solo componente/operación | Unit benchmarks + integration benchmarks separados |
| **PB3** | **Realismo** | Cargas de trabajo reflejan uso real en producción | Basado en métricas de usuarios reales |
| **PB4** | **Escalabilidad** | Tests pueden escalar de 1 a 10,000 usuarios | Herramientas de load testing distribuidas |
| **PB5** | **Observabilidad** | Métricas detalladas durante tests | OpenTelemetry + APM + logs |
| **PB6** | **Automatización** | Tests ejecutados en CI/CD | GitHub Actions + k6 + Grafana |
| **PB7** | **Baseline** | Comparación contra versión anterior | Historical data + regression detection |
| **PB8** | **Percentiles** | No solo promedios, sino p50, p95, p99 | Latency distributions |
| **PB9** | **Error Rates** | Performance incluye tasa de errores | Success rate + error breakdown |
| **PB10** | **Resource Usage** | CPU, memory, I/O, network | System metrics durante tests |
| **PB11** | **Genealogy-Aware** | Benchmarks específicos por operación genealógica | 6 operaciones benchmarked |
| **PB12** | **Certification-Aware** | Benchmarks específicos de certificación legal | PQC + LTV benchmarks |
| **PB13** | **DNA-Aware** | Benchmarks específicos de verificación DNA | ZKP + encryption benchmarks |
| **PB14** | **Consent-Aware** | Benchmarks específicos de validación de consentimientos | GDPR Art. 9 compliance |
| **PB15** | **Fallback-Aware** | Benchmarks de fallbacks graceful | 3 tipos de fallback benchmarked |

### 2.2. Herramientas de Benchmarking

| Herramienta | Uso | Ventajas | Limitaciones |
|-------------|-----|----------|--------------|
| **k6** | Load testing de APIs | JavaScript, CI/CD friendly, cloud-native | No soporta browser testing |
| **Artillery** | Load testing de APIs | YAML config, plugins, real-time metrics | Menos flexible que k6 |
| **pgbench** | Benchmarking de PostgreSQL | Nativo, simple, efectivo | Solo PostgreSQL |
| **redis-benchmark** | Benchmarking de Redis | Nativo, rápido | Solo Redis |
| **kafka-producer-perf-test** | Benchmarking de Kafka | Nativo, distribuido | Solo Kafka |
| **OpenTelemetry** | Observabilidad distribuida | Vendor-neutral, tracing + metrics + logs | Complejidad de setup |
| **Prometheus + Grafana** | Monitoreo de métricas | Time-series, dashboards, alerting | Requiere infraestructura |
| **Datadog APM** | Application Performance Monitoring | Full-stack, AI-powered, easy setup | Costo, vendor lock-in |
| **ZKP Benchmark Suite** | Benchmarking de ZKP | Nativo para zk-SNARKs | Solo ZKP |
| **Circuit Breaker Monitor** | Performance de circuit breakers | Monitoreo de estado | Requiere instrumentación |
| **Consent Validator Monitor** | Performance de consent validation | Monitoreo de consentimientos | Requiere instrumentación |

### 2.3. Ambiente de Benchmarking

**Especificaciones del ambiente de testing:**

| Componente | Especificación | Justificación |
|------------|----------------|---------------|
| **API Servers** | 3x m5.xlarge (4 vCPU, 16GB RAM) | Production-like, HA |
| **PostgreSQL** | 1x r5.2xlarge (8 vCPU, 64GB RAM) | Production primary |
| **PostgreSQL Read Replica** | 1x r5.xlarge (4 vCPU, 32GB RAM) | Read scaling |
| **Redis** | 1x r5.large (2 vCPU, 16GB RAM) | Cache + circuit breakers + locks + secuencias |
| **Kafka** | 3x m5.xlarge (4 vCPU, 16GB RAM) | Event streaming HA |
| **Stud Book Services** | 1x m5.large (2 vCPU, 8GB RAM) | Validación genealógica |
| **DNA Services** | 1x m5.large (2 vCPU, 8GB RAM) | Verificación DNA |
| **Certification Services** | 1x m5.large (2 vCPU, 8GB RAM) | Emisión certificados |
| **Job Scheduler** | 1x m5.large (2 vCPU, 8GB RAM) | Reintentos programados |
| **Load Generators** | 5x c5.2xlarge (8 vCPU, 16GB RAM) | Distributed load |
| **Network** | 10 Gbps entre componentes | No network bottleneck |
| **Region** | us-east-1 (primary) + eu-west-1 (secondary) | Multi-region |

**Configuración de software:**

| Software | Versión | Configuración |
|----------|---------|---------------|
| **Node.js** | 20.x | Cluster mode, 4 workers per instance |
| **PostgreSQL** | 15.4 | max_connections=200, shared_buffers=16GB, work_mem=256MB |
| **Redis** | 7.2 | maxmemory=12GB, maxmemory-policy=allkeys-lru |
| **Kafka** | 3.5.1 | 3 brokers, replication_factor=3, min.insync.replicas=2 |
| **TensorFlow** | 2.15 | Con GPU acceleration (solo para ZKP opcional) |
| **k6** | 0.47.0 | Distributed mode, 5 instances |

---

## 3. Arquitectura de Referencia para Benchmarks

### 3.1. Diagrama de Arquitectura de Performance

```plantuml
@startuml UC06_Performance_Architecture
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Arquitectura de Referencia para Benchmarks — UC06 (疾風)

package "🚀 Load Generators (5x c5.2xlarge)" {
    rectangle "k6 Instance 1" as LG1
    rectangle "k6 Instance 2" as LG2
    rectangle "k6 Instance 3" as LG3
    rectangle "k6 Instance 4" as LG4
    rectangle "k6 Instance 5" as LG5
}

package "🌐 API Layer (3x m5.xlarge)" {
    rectangle "API Gateway\n(Kong + WAF)" as Gateway
    rectangle "UMA Service 1" as UMA1
    rectangle "UMA Service 2" as UMA2
    rectangle "UMA Service 3" as UMA3
    rectangle "CRUD+Genealogía+Cert+DNA Managers" as CRUD
    rectangle "Stud Book Services" as StudBookSvc
    rectangle "DNA Services" as DNASvc
    rectangle "Certification Services" as CertSvc
}

package "🔐 Auth Layer" {
    rectangle "SHUGO IAM\n(OAuth 2.0 + OIDC)" as SHUGO
    rectangle "Redis Cache\n(Sessions + Tokens + CB State + Secuencias)" as RedisAuth
}

package "💾 Data Layer" {
    database "PostgreSQL Primary\n(r5.2xlarge)" as PGPrimary
    database "PostgreSQL Replica\n(r5.xlarge)" as PGReplica
    database "Redis Cache\n(r5.large)" as RedisCache
}

package "📨 Event Layer" {
    rectangle "Kafka Cluster\n(3x m5.xlarge)" as Kafka
    rectangle "KIZUSHI\n(PQC + LTV)" as KIZUSHI
    rectangle "S3 WORM" as S3
}

package "🔬 Stud Book Layer" {
    rectangle "Stud Book Services\n(m5.large)" as StudBook
    rectangle "Stud Book APIs\n(Externas)" as StudBookAPIs
}

package "🧬 DNA Layer" {
    rectangle "DNA Services\n(m5.large)" as DNA
    rectangle "DNA Lab APIs\n(Externas)" as DNALabAPIs
}

package "📜 Certification Layer" {
    rectangle "Certification Services\n(m5.large)" as Cert
}

package "⏰ Scheduler Layer" {
    rectangle "Job Scheduler\n(m5.large)" as Scheduler
}

package "🔗 External Regulatory Services" {
    rectangle "SENASA API" as SENASA
    rectangle "Stud Book APIs" as StudBooksExt
    rectangle "DNA Lab APIs" as DNALabExt
}

package "🔗 Other UCs" {
    rectangle "UMA-05" as UMA05
    rectangle "UMA-11" as UMA11
}

LG1 --> Gateway : "20 req/s"
LG2 --> Gateway : "20 req/s"
LG3 --> Gateway : "20 req/s"
LG4 --> Gateway : "20 req/s"
LG5 --> Gateway : "20 req/s"

Gateway --> UMA1 : "Load balanced"
Gateway --> UMA2 : "Load balanced"
Gateway --> UMA3 : "Load balanced"

UMA1 --> CRUD : "CRUD+Genealogía+Cert+DNA operations"
UMA1 --> StudBookSvc : "Validación genealógica"
UMA1 --> DNASvc : "Verificación DNA"
UMA1 --> CertSvc : "Emisión certificado"
UMA1 --> SHUGO : "AuthN/AuthZ"
UMA1 --> RedisAuth : "Token cache + CB state + secuencias"
UMA1 --> PGPrimary : "Write operations (ACID + Optimistic Locking)"
UMA1 --> PGReplica : "Read operations (audit trail)"
UMA1 --> RedisCache : "Data cache + circuit breakers + locks"
UMA1 --> Kafka : "Publish events"
UMA1 --> SENASA : "Notificar nacimiento"
UMA1 --> StudBooksExt : "Validar genealogía + notificar"
UMA1 --> DNALabExt : "Verificar DNA"
UMA1 --> UMA05 : "Detectar duplicados"
UMA1 --> UMA11 : "Registrar genealogía"

StudBookSvc --> StudBook : "Validación genealógica"
DNASvc --> DNA : "Verificación DNA"
CertSvc --> Cert : "Emisión certificado"
Cert --> KIZUSHI : "Sellado PQC + LTV"
KIZUSHI --> S3 : "Store LTV archives"
Scheduler --> CRUD : "Batch reassignment + threshold adjustment"

note right of CRUD
  **CRUD+Genealogía+Cert+DNA Managers:**
  - NacimientoRegistrationCoordinator
  - StudBookValidator
  - DNAVerificationService
  - CertificateIssuer
  - GenealogyService
  - UMA05Integration
  - UMA11Integration
  - FallbackManager
end note

note right of StudBookSvc
  **Stud Book Services:**
  - Validación con stud books oficiales
  - Circuit breaker
  - Fallback a validación manual
end note

note right of DNASvc
  **DNA Services:**
  - Verificación DNA opcional
  - ZKP proof generation
  - AES-256-GCM encryption
  - Consent validation
end note

note right of CertSvc
  **Certification Services:**
  - Emisión de certificado con validez legal
  - Firma PQC + LTV
  - Fallback a certificado temporal
end note

note right of PGPrimary
  **CRUD+Genealogía+Cert+DNA Operations:**
  - INSERT nacimientos
  - UPDATE nacimientos
  - INSERT certificados
  - INSERT validaciones
  - INSERT verificaciones DNA
  - INSERT genealogías
  - Soft DELETE
  - Optimistic locking
  - Append-only audit
end note

@enduml
```

### 3.2. Flujos de Datos Críticos para Performance

| Flujo | Componentes Involucrados | Latencia Target | Bottleneck Potencial |
|-------|--------------------------|-----------------|----------------------|
| **F01: Registro completo con validación stud book** | Gateway → UMA → Stud Book → PG → KIZUSHI → NOTIFY | < 3500ms p95 | Stud Book API latency |
| **F02: Validación con stud book** | UMA → Stud Book | < 2000ms p95 | Stud Book API latency |
| **F03: Verificación DNA** | UMA → DNA Lab | Variable (días/semanas) | Laboratorio DNA processing time |
| **F04: Emisión de certificado** | UMA → KIZUSHI → S3 | < 1000ms p95 | PQC signing latency |
| **F05: Sellado PQC + LTV** | UMA → KIZUSHI → S3 | < 500ms p95 | ML-DSA-65 signing |
| **F06: ZKP proof generation** | UMA → ZKP Service | < 500ms p95 | ZKP computation |
| **F07: AES-256-GCM encryption** | UMA → Encryption Service | < 100ms p95 | Encryption overhead |
| **F08: Consent validation** | UMA → Consent Service | < 50ms p95 | Consent lookup |
| **F09: Circuit breaker state check** | UMA → Redis | < 5ms p95 | Redis latency |
| **F10: Optimistic lock check** | PG (SELECT version + UPDATE) | < 10ms p95 | DB latency |
| **F11: Append-only write** | PG (INSERT + trigger) | < 20ms p95 | Trigger overhead |
| **F12: Publicación de eventos** | UMA → Kafka | < 20ms p95 | Kafka producer latency |
| **F13: Notificaciones regulatorias** | UMA → SENASA + Stud Books + NOTIFY | < 500ms p95 | External API latency |
| **F14: Generación de secuencia UELN** | UMA → Redis | < 10ms p95 | Redis latency + lock |
| **F15: Job de reintento** | Scheduler → UMA | < 100ms p95 | Scheduler overhead |
| **F16: Fallback a validación manual** | UMA → Ticket Service | < 100ms p95 | Ticket creation |

---

## 4. Benchmarks por Componente

### 4.1. API Gateway (Kong + WAF)

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Request routing** | < 10ms | 5ms | 8ms | 10ms | 10,000 req/s | < 0.01% |
| **Rate limiting check** | < 5ms | 2ms | 4ms | 5ms | 10,000 req/s | < 0.01% |
| **WAF rule evaluation** | < 15ms | 8ms | 12ms | 15ms | 8,000 req/s | < 0.01% |
| **JWT validation** | < 20ms | 10ms | 18ms | 20ms | 5,000 req/s | < 0.01% |
| **Total gateway latency** | < 50ms | 25ms | 42ms | 50ms | 5,000 req/s | < 0.01% |

### 4.2. UMA Service (Node.js + TypeScript)

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Request handling** | < 3500ms | 1500ms | 2500ms | 3500ms | 1,000 req/s | < 0.1% |
| **CRUD+Genealogía+Cert+DNA logic** | < 3000ms | 1500ms | 2500ms | 3000ms | 1,000 req/s | < 0.1% |
| **Validation (input + business rules)** | < 50ms | 25ms | 45ms | 50ms | 5,000 req/s | < 0.01% |
| **Optimistic locking check** | < 10ms | 5ms | 8ms | 10ms | 10,000 ops/s | < 0.01% |
| **Event emission** | < 20ms | 10ms | 18ms | 20ms | 5,000 req/s | < 0.01% |
| **Response serialization** | < 5ms | 2ms | 4ms | 5ms | 20,000 req/s | < 0.01% |

### 4.3. Stud Book Services

| Service | Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|---------|--------|-----|-----|-----|------------|------------|
| **StudBookValidator** | Validación con stud book | < 2000ms | 1000ms | 1800ms | 2000ms | 100 ops/s | < 1% |
| **StudBookValidator** | Fallback a validación manual | < 100ms | 50ms | 90ms | 100ms | 1,000 ops/s | < 0.1% |
| **SENASANotifier** | Notificación a SENASA | < 2000ms | 1000ms | 1800ms | 2000ms | 100 ops/s | < 1% |
| **SENASANotifier** | Fallback a notificación diferida | < 100ms | 50ms | 90ms | 100ms | 1,000 ops/s | < 0.1% |
| **StudBookNotifier** | Notificación a stud books | < 2000ms | 1000ms | 1800ms | 2000ms | 100 ops/s | < 1% |

### 4.4. DNA Services

| Service | Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|---------|--------|-----|-----|-----|------------|------------|
| **DNAVerificationService** | Verificación DNA (solicitud) | < 5000ms | 2500ms | 4500ms | 5000ms | 50 ops/s | < 1% |
| **DNAVerificationService** | Verificación DNA (resultado) | Variable | Variable | Variable | Variable | Variable | Variable |
| **DNADataEncryption** | AES-256-GCM encryption | < 100ms | 50ms | 90ms | 100ms | 1,000 ops/s | < 0.1% |
| **ZKPGenerator** | ZKP proof generation | < 500ms | 250ms | 450ms | 500ms | 100 ops/s | < 0.5% |
| **ZKPGenerator** | ZKP proof verification | < 50ms | 25ms | 45ms | 50ms | 1,000 ops/s | < 0.01% |
| **ConsentValidator** | Consent validation | < 50ms | 25ms | 45ms | 50ms | 2,000 ops/s | < 0.01% |
| **DNAResultValidator** | DNA result validation | < 100ms | 50ms | 90ms | 100ms | 1,000 ops/s | < 0.1% |

### 4.5. Certification Services

| Service | Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|---------|--------|-----|-----|-----|------------|------------|
| **CertificateIssuer** | Emisión de certificado permanente | < 1000ms | 500ms | 900ms | 1000ms | 200 ops/s | < 0.5% |
| **CertificateIssuer** | Emisión de certificado temporal | < 500ms | 250ms | 450ms | 500ms | 400 ops/s | < 0.5% |
| **SealingManager** | Sellado PQC + LTV | < 500ms | 250ms | 450ms | 500ms | 200 ops/s | < 0.5% |
| **KIZUSHIClient** | KIZUSHI interaction | < 200ms | 100ms | 180ms | 200ms | 500 ops/s | < 0.1% |

### 4.6. CRUD+Genealogía+Cert+DNA Managers

| Manager | Métrica | Target | p50 | p95 | p99 | Throughput |
|---------|---------|--------|-----|-----|-----|------------|
| **NacimientoRegistrationCoordinator** | Registro completo | < 3500ms | 1500ms | 2500ms | 3500ms | 300 ops/s |
| **StudBookValidator** | Validación genealógica | < 2000ms | 1000ms | 1800ms | 2000ms | 100 ops/s |
| **DNAVerificationService** | Verificación DNA | < 5000ms | 2500ms | 4500ms | 5000ms | 50 ops/s |
| **CertificateIssuer** | Emisión certificado | < 1000ms | 500ms | 900ms | 1000ms | 200 ops/s |
| **GenealogyService** | Registro genealogía | < 500ms | 250ms | 450ms | 500ms | 500 ops/s |
| **UMA05Integration** | Detección duplicados | < 1000ms | 500ms | 900ms | 1000ms | 200 ops/s |
| **UMA11Integration** | Registro en UMA-11 | < 500ms | 250ms | 450ms | 500ms | 500 ops/s |
| **FallbackManager** | Manejo de fallbacks | < 100ms | 50ms | 90ms | 100ms | 1,000 ops/s |
| **NotificationService** | Notificaciones regulatorias | < 500ms | 250ms | 450ms | 500ms | 500 ops/s |
| **JobSchedulerService** | Programación de jobs | < 100ms | 50ms | 90ms | 100ms | 1,000 ops/s |

### 4.7. Regulatory Services (SENASA, Stud Books, DNA Lab)

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **SENASA validation** | < 2000ms | 1000ms | 1800ms | 2000ms | 100 req/s | < 1% |
| **Stud Book validation** | < 2000ms | 1000ms | 1800ms | 2000ms | 100 req/s | < 1% |
| **DNA Lab verification** | Variable | Variable | Variable | Variable | Variable | Variable |
| **Parallel validation (3 APIs)** | < 2000ms | 1500ms | 1800ms | 2000ms | 100 req/s | < 1% |
| **Circuit breaker activation** | < 100ms | 50ms | 90ms | 100ms | 1,000 req/s | < 0.1% |
| **Circuit breaker state check (Redis)** | < 5ms | 2ms | 4ms | 5ms | 10,000 req/s | < 0.01% |
| **Fallback to local validation** | < 50ms | 25ms | 45ms | 50ms | 2,000 req/s | < 0.1% |
| **Regulatory cache hit** | < 5ms | 2ms | 4ms | 5ms | 10,000 req/s | < 0.01% |
| **Regulatory cache miss** | < 2000ms | 1000ms | 1800ms | 2000ms | 100 req/s | < 1% |

### 4.8. SHUGO IAM (Authentication + Authorization)

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Token introspection** | < 10ms | 5ms | 8ms | 10ms | 10,000 req/s | < 0.01% |
| **Policy evaluation (OPA)** | < 30ms | 15ms | 25ms | 30ms | 3,000 req/s | < 0.01% |
| **ReBAC check (KIZUNA)** | < 50ms | 25ms | 45ms | 50ms | 2,000 req/s | < 0.01% |
| **Consent validation** | < 50ms | 25ms | 45ms | 50ms | 2,000 req/s | < 0.01% |
| **Total auth latency** | < 100ms | 50ms | 90ms | 100ms | 1,000 req/s | < 0.01% |

### 4.9. PostgreSQL (Primary + Replica)

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Simple SELECT (by PK)** | < 5ms | 2ms | 4ms | 5ms | 5,000 qps | < 0.01% |
| **Complex SELECT (audit trail con filtros)** | < 100ms | 50ms | 90ms | 100ms | 500 qps | < 0.01% |
| **INSERT (nacimiento)** | < 10ms | 5ms | 8ms | 10ms | 2,000 qps | < 0.01% |
| **INSERT (certificado)** | < 10ms | 5ms | 8ms | 10ms | 2,000 qps | < 0.01% |
| **INSERT (validación)** | < 10ms | 5ms | 8ms | 10ms | 2,000 qps | < 0.01% |
| **INSERT (verificación DNA)** | < 15ms | 8ms | 12ms | 15ms | 1,500 qps | < 0.01% |
| **INSERT (genealogía)** | < 10ms | 5ms | 8ms | 10ms | 2,000 qps | < 0.01% |
| **UPDATE (with optimistic locking)** | < 15ms | 8ms | 12ms | 15ms | 1,500 qps | < 0.01% |
| **Soft DELETE** | < 10ms | 5ms | 8ms | 10ms | 2,000 qps | < 0.01% |
| **Append-only INSERT (audit_entries)** | < 15ms | 8ms | 12ms | 15ms | 1,500 qps | < 0.01% |
| **Append-only INSERT (consentimientos_dna)** | < 15ms | 8ms | 12ms | 15ms | 1,500 qps | < 0.01% |
| **Append-only INSERT (notificaciones_senasa)** | < 15ms | 8ms | 12ms | 15ms | 1,500 qps | < 0.01% |
| **Optimistic lock conflict** | < 5ms | 2ms | 4ms | 5ms | 10,000 qps | < 0.01% |
| **State transition trigger** | < 2ms | 1ms | 2ms | 3ms | 5,000 tps | < 0.01% |
| **Encryption trigger (DNA)** | < 5ms | 2ms | 4ms | 5ms | 2,000 tps | < 0.01% |
| **Batch INSERT (5 rows)** | < 50ms | 25ms | 45ms | 50ms | 500 qps | < 0.01% |

### 4.10. Redis Cache

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **GET (simple key)** | < 1ms | 0.5ms | 0.8ms | 1ms | 50,000 ops/s | < 0.01% |
| **SET (simple key)** | < 1ms | 0.5ms | 0.8ms | 1ms | 50,000 ops/s | < 0.01% |
| **GET (JSON, 5KB)** | < 2ms | 1ms | 1.5ms | 2ms | 30,000 ops/s | < 0.01% |
| **SET (JSON, 5KB)** | < 2ms | 1ms | 1.5ms | 2ms | 30,000 ops/s | < 0.01% |
| **Circuit breaker state check** | < 5ms | 2ms | 4ms | 5ms | 10,000 ops/s | < 0.01% |
| **Optimistic lock check** | < 2ms | 1ms | 1.5ms | 2ms | 20,000 ops/s | < 0.01% |
| **Regulatory cache hit** | < 5ms | 2ms | 4ms | 5ms | 10,000 ops/s | < 0.01% |
| **Distributed lock acquire** | < 10ms | 5ms | 8ms | 10ms | 1,000 ops/s | < 0.1% |
| **Distributed lock release** | < 5ms | 2ms | 4ms | 5ms | 2,000 ops/s | < 0.01% |
| **Secuencia UELN generation** | < 10ms | 5ms | 8ms | 10ms | 1,000 ops/s | < 0.1% |
| **Secuencia código caso generation** | < 10ms | 5ms | 8ms | 10ms | 1,000 ops/s | < 0.1% |
| **Consent cache hit** | < 5ms | 2ms | 4ms | 5ms | 10,000 ops/s | < 0.01% |
| **Compatibilidad razas cache hit** | < 5ms | 2ms | 4ms | 5ms | 10,000 ops/s | < 0.01% |

### 4.11. Kafka (Event Streaming)

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Produce (single message)** | < 10ms | 5ms | 8ms | 10ms | 10,000 msg/s | < 0.01% |
| **Produce (batch, 100 messages)** | < 50ms | 25ms | 45ms | 50ms | 2,000 msg/s | < 0.01% |
| **Consume (single message)** | < 20ms | 10ms | 18ms | 20ms | 5,000 msg/s | < 0.01% |
| **End-to-end latency** | < 100ms | 50ms | 80ms | 100ms | 5,000 msg/s | < 0.01% |
| **Consumer lag** | < 1000 messages | 100 | 500 | 1000 | — | — |

### 4.12. KIZUSHI (PQC + LTV)

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **SHA-512 hash calculation** | < 5ms | 2ms | 4ms | 5ms | 10,000 ops/s | < 0.01% |
| **Ed25519 signature** | < 5ms | 2ms | 4ms | 5ms | 10,000 ops/s | < 0.01% |
| **ML-DSA-65 signature** | < 100ms | 50ms | 90ms | 100ms | 1,000 ops/s | < 0.01% |
| **TSA timestamp request** | < 50ms | 25ms | 45ms | 50ms | 2,000 ops/s | < 0.01% |
| **LTV Archive creation** | < 100ms | 50ms | 90ms | 100ms | 1,000 ops/s | < 0.01% |
| **S3 WORM storage** | < 200ms | 100ms | 180ms | 200ms | 500 ops/s | < 0.01% |
| **Total sealing latency** | < 500ms | 250ms | 450ms | 500ms | 500 ops/s | < 0.01% |

---

## 5. Benchmarks por Operación CRUD+Genealogía+Certificación+DNA

### 5.1. Operación: Registrar Nacimiento Completo (POST /v1/nacimientos/registrar)

**Descripción:** Registro completo de nacimiento con información genealógica, validación con stud book, emisión de certificado y notificaciones regulatorias.

| Escenario | p50 | p95 | p99 | Throughput | Error Rate |
|-----------|-----|-----|-----|------------|------------|
| **Happy path (con validación stud book)** | 1500ms | 2500ms | 3500ms | 300 req/s | < 0.5% |
| **Con fallback a validación manual** | 1600ms | 2600ms | 3600ms | 280 req/s | < 1% |
| **Con fallback a notificación diferida** | 1550ms | 2550ms | 3550ms | 290 req/s | < 1% |
| **Con fallback a certificado temporal** | 1700ms | 2700ms | 3700ms | 270 req/s | < 1% |
| **Con verificación DNA** | 5000ms | 8000ms | 10000ms | 50 req/s | < 1% |
| **Con UMA-05 duplicate detection** | 1700ms | 2700ms | 3700ms | 280 req/s | < 0.5% |
| **Con idempotency key (cache hit)** | 100ms | 200ms | 300ms | 1,000 req/s | < 0.01% |
| **Con stud book cache hit** | 800ms | 1500ms | 1800ms | 400 req/s | < 0.5% |

**Breakdown de latencia (Happy Path con validación stud book):**

| Fase | Duración p50 | Duración p95 | % del Total |
|------|--------------|--------------|-------------|
| **Autenticación (SHUGO)** | 25ms | 42ms | 1.7% |
| **Autorización (SHUGO)** | 25ms | 42ms | 1.7% |
| **Validación de padres** | 50ms | 90ms | 3.3% |
| **Validación de compatibilidad de razas** | 25ms | 45ms | 1.7% |
| **Detección de duplicados (UMA-05)** | 500ms | 900ms | 33.3% |
| **Generación de UELN provisional** | 5ms | 8ms | 0.3% |
| **Generación de código de caso** | 5ms | 8ms | 0.3% |
| **Creación de registro en BD** | 60ms | 75ms | 4.0% |
| **Registro de genealogía en UMA-11** | 250ms | 450ms | 16.7% |
| **Validación con stud book** | 1000ms | 1800ms | 66.7% |
| **Emisión de certificado** | 500ms | 900ms | 33.3% |
| **Sellado PQC + LTV** | 300ms | 450ms | 20% |
| **Notificaciones a stakeholders** | 300ms | 450ms | 20% |
| **Notificación a SENASA** | 1000ms | 1800ms | 66.7% |
| **Notificación a stud books** | 1000ms | 1800ms | 66.7% |
| **Emisión de eventos** | 10ms | 15ms | 0.7% |
| **Construcción de response** | 5ms | 10ms | 0.3% |
| **TOTAL** | **1500ms** | **2500ms** | **100%** |

### 5.2. Operación: Validar Genealogía (POST /v1/nacimientos/{id}/validar-genealogia)

| Escenario | p50 | p95 | p99 | Throughput | Error Rate |
|-----------|-----|-----|-----|------------|------------|
| **Validación con stud book exitosa** | 1000ms | 1800ms | 2000ms | 100 req/s | < 1% |
| **Validación con fallback manual** | 100ms | 180ms | 200ms | 1,000 req/s | < 0.1% |
| **Validación con stud book no disponible** | 100ms | 180ms | 200ms | 1,000 req/s | < 0.1% |
| **Validación con stud book cache hit** | 50ms | 90ms | 100ms | 2,000 req/s | < 0.01% |

### 5.3. Operación: Verificar DNA (POST /v1/nacimientos/{id}/dna)

| Escenario | p50 | p95 | p99 | Throughput | Error Rate |
|-----------|-----|-----|-----|------------|------------|
| **Solicitud de verificación DNA** | 2500ms | 4500ms | 5000ms | 50 req/s | < 1% |
| **Procesamiento de resultado DNA** | 500ms | 900ms | 1000ms | 200 req/s | < 0.5% |
| **Con ZKP proof generation** | 3000ms | 5000ms | 5500ms | 40 req/s | < 1% |
| **Con AES-256-GCM encryption** | 2600ms | 4600ms | 5100ms | 48 req/s | < 1% |
| **Con consent validation** | 2550ms | 4550ms | 5050ms | 49 req/s | < 1% |

### 5.4. Operación: Emitir Certificado (POST /v1/nacimientos/{id}/certificado)

| Escenario | p50 | p95 | p99 | Throughput | Error Rate |
|-----------|-----|-----|-----|------------|------------|
| **Certificado permanente (happy path)** | 500ms | 900ms | 1000ms | 200 req/s | < 0.5% |
| **Certificado temporal (fallback)** | 250ms | 450ms | 500ms | 400 req/s | < 0.5% |
| **Con PQC signing (ML-DSA-65)** | 600ms | 1000ms | 1200ms | 180 req/s | < 0.5% |
| **Con LTV Archive** | 700ms | 1100ms | 1300ms | 170 req/s | < 0.5% |
| **Con KIZUSHI no disponible** | 300ms | 500ms | 600ms | 350 req/s | < 1% |

### 5.5. Operación: Notificar Organismos Regulatorios

| Escenario | p50 | p95 | p99 | Throughput | Error Rate |
|-----------|-----|-----|-----|------------|------------|
| **Notificación a SENASA** | 1000ms | 1800ms | 2000ms | 100 req/s | < 1% |
| **Notificación a stud books** | 1000ms | 1800ms | 2000ms | 100 req/s | < 1% |
| **Notificación a stakeholders** | 300ms | 450ms | 500ms | 500 req/s | < 0.5% |
| **Con fallback a notificación diferida** | 100ms | 180ms | 200ms | 1,000 req/s | < 0.1% |
| **Con todas las APIs caídas** | 150ms | 250ms | 300ms | 800 req/s | < 0.5% |

### 5.6. Operación: Consultar Audit Trail (GET /v1/nacimientos/{id}/audit-trail)

| Escenario | p50 | p95 | p99 | Throughput | Error Rate |
|-----------|-----|-----|-----|------------|------------|
| **Consulta simple (10 entries)** | 50ms | 90ms | 100ms | 2,000 req/s | < 0.01% |
| **Consulta compleja (100 entries)** | 100ms | 180ms | 200ms | 1,000 req/s | < 0.01% |
| **Consulta con filtros** | 150ms | 250ms | 300ms | 800 req/s | < 0.01% |
| **Exportación JSON** | 500ms | 900ms | 1000ms | 200 req/s | < 0.1% |
| **Exportación PDF** | 1000ms | 1800ms | 2000ms | 100 req/s | < 0.5% |

---

## 6. Benchmarks de Optimistic Locking

### 6.1. Operaciones de Optimistic Locking

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Version check (SELECT)** | < 5ms | 2ms | 4ms | 5ms | 5,000 ops/s | < 0.01% |
| **Version update (UPDATE with WHERE version = X)** | < 15ms | 8ms | 12ms | 15ms | 1,500 ops/s | < 0.01% |
| **Conflict detection** | < 2ms | 1ms | 2ms | 3ms | 10,000 ops/s | < 0.01% |
| **Retry after conflict** | < 20ms | 10ms | 18ms | 20ms | 1,000 ops/s | < 0.1% |
| **Total optimistic locking** | < 20ms | 10ms | 15ms | 20ms | 1,500 ops/s | < 0.1% |

### 6.2. Contención en Optimistic Locking

| Escenario | Contención | Conflict Rate | Retry Rate | Impacto en Latencia |
|-----------|-----------|---------------|------------|---------------------|
| **1 usuario actualizando** | 0% | 0% | 0% | Sin impacto |
| **5 usuarios simultáneos (diferentes IDs)** | 0% | 0% | 0% | Sin impacto |
| **5 usuarios simultáneos (mismo ID)** | 80% | 60% | 40% | +200ms por retry |
| **10 usuarios simultáneos (mismo ID)** | 95% | 80% | 60% | +500ms por retry |
| **20 usuarios simultáneos (mismo ID)** | 99% | 90% | 80% | +1000ms por retry |

**Mitigación:** Rate limiting por nacimiento (máx 2 requests simultáneos) + distributed lock opcional.

### 6.3. Optimizaciones de Optimistic Locking

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Indexed version field** | -50% check time | B-Tree index on `version` column |
| **Atomic UPDATE with WHERE** | -30% conflict rate | Single atomic operation |
| **Exponential backoff on retry** | -60% contention | 100ms, 200ms, 400ms, 800ms |
| **Rate limiting per nacimiento** | -80% conflicts | Max 2 concurrent requests per ID |
| **Distributed lock (Redis)** | -95% conflicts | Optional for high-contention scenarios |

---

## 7. Benchmarks de Circuit Breakers

### 7.1. Operaciones de Circuit Breaker

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **State check (Redis GET)** | < 5ms | 2ms | 4ms | 5ms | 10,000 ops/s | < 0.01% |
| **State update (Redis SET)** | < 5ms | 2ms | 4ms | 5ms | 10,000 ops/s | < 0.01% |
| **Failure counter increment** | < 2ms | 1ms | 2ms | 3ms | 20,000 ops/s | < 0.01% |
| **Circuit breaker activation** | < 100ms | 50ms | 90ms | 100ms | 1,000 ops/s | < 0.1% |
| **Circuit breaker reset** | < 100ms | 50ms | 90ms | 100ms | 1,000 ops/s | < 0.1% |
| **Fallback execution** | < 50ms | 25ms | 45ms | 50ms | 2,000 ops/s | < 0.1% |

### 7.2. Estados del Circuit Breaker

| Estado | Duración | Impacto en Latencia | Throughput |
|--------|----------|---------------------|------------|
| **CLOSED (normal)** | — | Latencia normal del API | Throughput normal |
| **OPEN (tras 5 fallos)** | 30s | +0ms (fallback inmediato) | +100% (no espera API) |
| **HALF_OPEN (prueba)** | 60s | Latencia normal del API | Throughput normal |

### 7.3. Circuit Breakers Específicos de UC06

| Circuit Breaker | Threshold | Timeout | Fallback |
|-----------------|-----------|---------|----------|
| **Stud Book** | 5 fallos | 30s | Validación manual |
| **SENASA** | 5 fallos | 30s | Notificación diferida |
| **DNA Lab** | 5 fallos | 30s | Registro sin DNA |
| **KIZUSHI** | 5 fallos | 30s | Certificado temporal |

### 7.4. Optimizaciones de Circuit Breaker

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Redis state caching** | -80% state check latency | Local cache with 1s TTL |
| **Batch failure counting** | -50% Redis writes | Count failures in memory, flush every 5s |
| **Async state updates** | No bloquea request | Fire-and-forget Redis updates |
| **Circuit breaker per endpoint** | Mejor granularidad | Separate breakers for Stud Book/SENASA/DNA Lab/KIZUSHI |
| **Health check probing** | Detección temprana | Periodic health checks to external APIs |

---

## 8. Benchmarks de Validación con Stud Books

### 8.1. Operaciones de Validación con Stud Books

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Validación con stud book (API call)** | < 2000ms | 1000ms | 1800ms | 2000ms | 100 ops/s | < 1% |
| **Validación con stud book (cache hit)** | < 50ms | 25ms | 45ms | 50ms | 2,000 ops/s | < 0.01% |
| **Validación con fallback manual** | < 100ms | 50ms | 90ms | 100ms | 1,000 ops/s | < 0.1% |
| **Validación con stud book no disponible** | < 100ms | 50ms | 90ms | 100ms | 1,000 ops/s | < 0.1% |
| **Validación con pureza de raza** | < 1500ms | 750ms | 1350ms | 1500ms | 150 ops/s | < 1% |
| **Validación con líneas de sangre** | < 1800ms | 900ms | 1620ms | 1800ms | 120 ops/s | < 1% |

### 8.2. Performance de Stud Book APIs Externas

| API | Latencia p50 | Latencia p95 | Latencia p99 | Throughput | Availability |
|-----|--------------|--------------|--------------|------------|--------------|
| **Stud Book Argentino** | 800ms | 1500ms | 1800ms | 120 req/s | 99% |
| **Stud Book Brasileño** | 1000ms | 1800ms | 2000ms | 100 req/s | 98% |
| **Stud Book Uruguayo** | 900ms | 1600ms | 1900ms | 110 req/s | 99% |
| **Stud Book Chileno** | 1100ms | 1900ms | 2100ms | 90 req/s | 97% |

### 8.3. Optimizaciones de Validación con Stud Books

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Cache de validaciones anteriores** | -90% latency para nacimientos ya validados | Redis cache con 24h TTL |
| **Validación en paralelo** | -50% latency | Promise.all para múltiples stud books |
| **Circuit breaker con fallback** | No bloquea registro | Resilience4j + validación manual |
| **Batch validation** | -60% latency | Validar múltiples nacimientos en lote |
| **Async validation** | No bloquea registro | Validación en background con job |

---

## 9. Benchmarks de Verificación DNA

### 9.1. Operaciones de Verificación DNA

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Solicitud de verificación DNA** | < 5000ms | 2500ms | 4500ms | 5000ms | 50 ops/s | < 1% |
| **Procesamiento de resultado DNA** | < 1000ms | 500ms | 900ms | 1000ms | 200 ops/s | < 0.5% |
| **AES-256-GCM encryption (1KB)** | < 50ms | 25ms | 45ms | 50ms | 1,000 ops/s | < 0.01% |
| **AES-256-GCM encryption (10KB)** | < 100ms | 50ms | 90ms | 100ms | 500 ops/s | < 0.01% |
| **AES-256-GCM encryption (100KB)** | < 500ms | 250ms | 450ms | 500ms | 100 ops/s | < 0.01% |
| **ZKP proof generation** | < 500ms | 250ms | 450ms | 500ms | 100 ops/s | < 0.5% |
| **ZKP proof verification** | < 50ms | 25ms | 45ms | 50ms | 1,000 ops/s | < 0.01% |
| **Consent validation** | < 50ms | 25ms | 45ms | 50ms | 2,000 ops/s | < 0.01% |
| **DNA result validation** | < 100ms | 50ms | 90ms | 100ms | 1,000 ops/s | < 0.1% |

### 9.2. Performance de DNA Lab APIs Externas

| Laboratorio | Latencia p50 | Latencia p95 | Latencia p99 | Throughput | Availability |
|-------------|--------------|--------------|--------------|------------|--------------|
| **Laboratorio DNA Certificado 1** | 2000ms | 4000ms | 5000ms | 50 req/s | 95% |
| **Laboratorio DNA Certificado 2** | 2500ms | 4500ms | 5500ms | 40 req/s | 93% |
| **Laboratorio DNA Certificado 3** | 1800ms | 3800ms | 4800ms | 55 req/s | 96% |

### 9.3. Tiempo de Procesamiento de DNA

| Fase | Duración Esperada |
|------|-------------------|
| **Toma de muestras** | 30 minutos |
| **Envío a laboratorio** | 1-3 días |
| **Procesamiento en laboratorio** | 3-7 días |
| **Retorno de resultados** | 1-2 días |
| **Total end-to-end** | 5-12 días |

### 9.4. Optimizaciones de Verificación DNA

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Batch DNA processing** | -70% total time | Procesar múltiples muestras en lote |
| **Async result reception** | No bloquea solicitud | Callback from DNA lab |
| **DNA data compression** | -30% storage | Compression before encryption |
| **ZKP caching** | -50% proof generation time | Cache proofs for identical data |
| **Consent caching** | -80% validation time | Cache validated consents in Redis |

---

## 10. Benchmarks de Emisión de Certificados

### 10.1. Operaciones de Emisión de Certificados

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Emisión de certificado permanente** | < 1000ms | 500ms | 900ms | 1000ms | 200 ops/s | < 0.5% |
| **Emisión de certificado temporal** | < 500ms | 250ms | 450ms | 500ms | 400 ops/s | < 0.5% |
| **Generación de contenido** | < 200ms | 100ms | 180ms | 200ms | 1,000 ops/s | < 0.1% |
| **Firma PQC (ML-DSA-65)** | < 100ms | 50ms | 90ms | 100ms | 1,000 ops/s | < 0.01% |
| **Firma clásica (Ed25519)** | < 5ms | 2ms | 4ms | 5ms | 10,000 ops/s | < 0.01% |
| **SHA-512 hash** | < 5ms | 2ms | 4ms | 5ms | 10,000 ops/s | < 0.01% |
| **TSA timestamp** | < 50ms | 25ms | 45ms | 50ms | 2,000 ops/s | < 0.01% |
| **LTV Archive creation** | < 100ms | 50ms | 90ms | 100ms | 1,000 ops/s | < 0.01% |
| **S3 WORM storage** | < 200ms | 100ms | 180ms | 200ms | 500 ops/s | < 0.01% |
| **Total sellado** | < 500ms | 250ms | 450ms | 500ms | 500 ops/s | < 0.01% |

### 10.2. Comparación: Certificado Permanente vs Temporal

| Aspecto | Certificado Permanente | Certificado Temporal |
|---------|------------------------|----------------------|
| **Latencia p95** | 900ms | 450ms |
| **Throughput** | 200 ops/s | 400 ops/s |
| **Requiere KIZUSHI** | Sí | No |
| **Requiere S3 WORM** | Sí | No |
| **Validez** | 20+ años | 30 días |
| **Reintento automático** | No aplica | Sí (cada hora) |
| **Job de reintento** | No aplica | Sí |

### 10.3. Optimizaciones de Emisión de Certificados

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Async PQC signing** | No bloquea response | Fire-and-forget signing |
| **Batch certificate generation** | -50% latency | Generate multiple certificates in batch |
| **Certificate content caching** | -80% generation time | Cache certificate content for identical data |
| **LTV Archive pre-creation** | -30% sealing time | Pre-create LTV archives |
| **S3 WORM upload optimization** | -40% storage time | Multipart upload + compression |

---

## 11. Benchmarks de Fallbacks Graceful

### 11.1. Operaciones de Fallback

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Fallback a validación manual** | < 100ms | 50ms | 90ms | 100ms | 1,000 ops/s | < 0.1% |
| **Fallback a notificación diferida** | < 100ms | 50ms | 90ms | 100ms | 1,000 ops/s | < 0.1% |
| **Fallback a certificado temporal** | < 500ms | 250ms | 450ms | 500ms | 400 ops/s | < 0.5% |
| **Creación de ticket de validación manual** | < 50ms | 25ms | 45ms | 50ms | 2,000 ops/s | < 0.01% |
| **Programación de job de reintento** | < 50ms | 25ms | 45ms | 50ms | 2,000 ops/s | < 0.01% |
| **Bufferización de notificación** | < 20ms | 10ms | 18ms | 20ms | 5,000 ops/s | < 0.01% |
| **Bufferización de evento** | < 20ms | 10ms | 18ms | 20ms | 5,000 ops/s | < 0.01% |

### 11.2. Impacto del Fallback en Performance

| Escenario | Latencia Total | Throughput | Error Rate |
|-----------|----------------|------------|------------|
| **API disponible (normal)** | 2000ms | 100 req/s | < 1% |
| **API lenta (timeout cercano)** | 2000ms | 100 req/s | < 5% |
| **API caída (circuit breaker abierto)** | 50ms | 2,000 req/s | < 0.1% |
| **API caída (fallback activado)** | 50ms | 2,000 req/s | < 0.1% |
| **API inestable (circuit breaker oscilando)** | 1000ms | 200 req/s | < 5% |

### 11.3. Optimizaciones de Fallback

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Circuit breaker state caching** | -80% check latency | Redis cache with 1s TTL |
| **Fast local validation** | -50% fallback latency | Pre-compiled regex patterns |
| **Async re-scheduling** | No bloquea request | Background job scheduling |
| **Fallback response caching** | -90% repeated calls | Cache fallback responses |
| **Fallback health monitoring** | Detección temprana | Periodic health checks |

---

## 12. Benchmarks Criptográficos (ZKP + PQC + LTV + AES-256-GCM)

### 12.1. Algoritmos Criptográficos

| Algoritmo | Operación | Time (p50) | Time (p95) | Time (p99) | Throughput |
|-----------|-----------|------------|------------|------------|------------|
| **SHA-512** | Hash calculation | 2ms | 4ms | 5ms | 10,000 ops/s |
| **Ed25519** | Signature generation | 2ms | 4ms | 5ms | 10,000 ops/s |
| **Ed25519** | Signature verification | 3ms | 5ms | 7ms | 8,000 ops/s |
| **ML-DSA-65** | Signature generation | 50ms | 90ms | 100ms | 1,000 ops/s |
| **ML-DSA-65** | Signature verification | 20ms | 40ms | 50ms | 2,000 ops/s |
| **ML-KEM-1024** | Key encapsulation | 30ms | 60ms | 80ms | 1,500 ops/s |
| **AES-256-GCM** | Encryption (1KB) | 1ms | 2ms | 3ms | 50,000 ops/s |
| **AES-256-GCM** | Encryption (10KB) | 5ms | 10ms | 15ms | 10,000 ops/s |
| **AES-256-GCM** | Encryption (100KB) | 50ms | 90ms | 100ms | 1,000 ops/s |
| **AES-256-GCM** | Decryption (1KB) | 1ms | 2ms | 3ms | 50,000 ops/s |
| **AES-256-GCM** | Decryption (10KB) | 5ms | 10ms | 15ms | 10,000 ops/s |
| **AES-256-GCM** | Decryption (100KB) | 50ms | 90ms | 100ms | 1,000 ops/s |
| **zk-SNARK** | Proof generation | 250ms | 450ms | 500ms | 200 ops/s |
| **zk-SNARK** | Proof verification | 50ms | 90ms | 100ms | 1,000 ops/s |
| **zk-STARK** | Proof generation | 500ms | 900ms | 1000ms | 100 ops/s |
| **zk-STARK** | Proof verification | 100ms | 180ms | 200ms | 500 ops/s |

### 12.2. Impacto de ZKP en Performance

**Comparación: Sin ZKP vs. Con ZKP**

| Operación | Sin ZKP | Con ZKP (zk-SNARK) | Con ZKP (zk-STARK) | Overhead |
|-----------|---------|-------------------|-------------------|----------|
| **DNA data processing** | 50ms | 300ms | 550ms | +500% / +1000% |
| **Total verification latency** | 2500ms | 2750ms | 3000ms | +10% / +20% |
| **Throughput** | 50 req/s | 40 req/s | 30 req/s | -20% / -40% |

**Estrategia de mitigación:**

1. **ZKP solo para datos DNA sensibles** (no para todos)
2. **Batch proof generation** (múltiples datos en un solo proof)
3. **Async proof verification** (no bloquea response)
4. **Proof caching** (reuse proofs for identical data)

### 12.3. Impacto de PQC en Performance

**Comparación: Classical vs. Hybrid PQC**

| Operación | Classical (Ed25519 only) | Hybrid (Ed25519 + ML-DSA-65) | Overhead |
|-----------|--------------------------|------------------------------|----------|
| **Signature generation** | 2ms | 52ms | +50ms (+2500%) |
| **Signature verification** | 3ms | 23ms | +20ms (+667%) |
| **Signature size** | 64 bytes | 2,484 bytes | +2,420 bytes (+3781%) |
| **Public key size** | 32 bytes | 1,984 bytes | +1,952 bytes (+6100%) |

**Estrategia de mitigación:**

1. **Async signing:** No bloquear response del usuario mientras se firma
2. **Batch signing:** Firmar múltiples eventos en lote
3. **Signature caching:** Reutilizar firmas para eventos idénticos
4. **Hardware acceleration:** Usar HSM/TEE para operaciones PQC

### 12.4. LTV Archive Performance

| Operación | Time (p50) | Time (p95) | Time (p99) |
|-----------|------------|------------|------------|
| **LTV Archive creation** | 100ms | 180ms | 200ms |
| **LTV Archive verification** | 50ms | 90ms | 100ms |
| **LTV Archive retrieval** | 200ms | 400ms | 500ms |
| **LTV Archive renewal (5 years)** | 300ms | 600ms | 800ms |

---

## 13. Benchmarks de Consent Validation

### 13.1. Operaciones de Consent Validation

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Consent lookup** | < 20ms | 10ms | 18ms | 20ms | 5,000 ops/s | < 0.01% |
| **Consent validation** | < 50ms | 25ms | 45ms | 50ms | 2,000 ops/s | < 0.01% |
| **Consent version check** | < 10ms | 5ms | 8ms | 10ms | 10,000 ops/s | < 0.01% |
| **Consent signature verification** | < 30ms | 15ms | 25ms | 30ms | 3,000 ops/s | < 0.01% |
| **Consent expiration check** | < 5ms | 2ms | 4ms | 5ms | 20,000 ops/s | < 0.01% |
| **Total consent validation** | < 50ms | 25ms | 45ms | 50ms | 2,000 ops/s | < 0.01% |

### 13.2. Consent Cache Performance

| Escenario | Cache Hit Rate | Avg Latency | p95 Latency |
|-----------|----------------|-------------|-------------|
| **Cold cache (0% hit rate)** | 0% | 50ms | 100ms |
| **Warm cache (50% hit rate)** | 50% | 25ms | 50ms |
| **Hot cache (90% hit rate)** | 90% | 10ms | 20ms |
| **Perfect cache (100% hit rate)** | 100% | 5ms | 10ms |

### 13.3. Optimizaciones de Consent Validation

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Consent caching** | -90% validation latency | Redis cache with 1h TTL |
| **Batch consent validation** | -50% validation time | Validate multiple consents in batch |
| **Async signature verification** | No bloquea request | Fire-and-forget signature verification |
| **Consent version pre-loading** | -30% lookup time | Pre-load consent versions in cache |
| **Consent expiration pre-check** | -20% validation time | Pre-check expiration in cache |

---

## 14. Benchmarks de Secuencias Únicas

### 14.1. Operaciones de Secuencias Únicas

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **UELN sequence generation** | < 10ms | 5ms | 8ms | 10ms | 1,000 ops/s | < 0.1% |
| **Código caso sequence generation** | < 10ms | 5ms | 8ms | 10ms | 1,000 ops/s | < 0.1% |
| **Redis lock acquire** | < 10ms | 5ms | 8ms | 10ms | 1,000 ops/s | < 0.1% |
| **Redis lock release** | < 5ms | 2ms | 4ms | 5ms | 2,000 ops/s | < 0.01% |
| **Sequence increment** | < 2ms | 1ms | 2ms | 3ms | 5,000 ops/s | < 0.01% |
| **Total sequence generation** | < 10ms | 5ms | 8ms | 10ms | 1,000 ops/s | < 0.1% |

### 14.2. Contención en Secuencias Únicas

| Escenario | Contención | Conflict Rate | Retry Rate | Impacto en Latencia |
|-----------|-----------|---------------|------------|---------------------|
| **1 usuario generando secuencia** | 0% | 0% | 0% | Sin impacto |
| **5 usuarios simultáneos (diferentes países/años)** | 0% | 0% | 0% | Sin impacto |
| **5 usuarios simultáneos (mismo país/año)** | 80% | 60% | 40% | +20ms por retry |
| **10 usuarios simultáneos (mismo país/año)** | 95% | 80% | 60% | +50ms por retry |
| **20 usuarios simultáneos (mismo país/año)** | 99% | 90% | 80% | +100ms por retry |

**Mitigación:** Distributed locks con TTL + retry con backoff.

### 14.3. Optimizaciones de Secuencias Únicas

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Redis atomic increment** | -50% generation time | INCR command en Redis |
| **Distributed lock con TTL** | -95% conflicts | Redis lock con 10s TTL |
| **Batch sequence generation** | -60% generation time | Generate multiple sequences in batch |
| **Sequence caching** | -80% lookup time | Cache generated sequences in Redis |
| **Async sequence generation** | No bloquea request | Fire-and-forget sequence generation |

---

## 15. Benchmarks de Jobs de Reintento

### 15.1. Operaciones de Jobs de Reintento

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Job scheduling** | < 50ms | 25ms | 45ms | 50ms | 2,000 ops/s | < 0.01% |
| **Job execution** | < 1000ms | 500ms | 900ms | 1000ms | 100 ops/s | < 1% |
| **Job retry** | < 500ms | 250ms | 450ms | 500ms | 200 ops/s | < 1% |
| **Job cancellation** | < 50ms | 25ms | 45ms | 50ms | 2,000 ops/s | < 0.01% |
| **Job status check** | < 10ms | 5ms | 8ms | 10ms | 10,000 ops/s | < 0.01% |

### 15.2. Escalabilidad de Jobs de Reintento

| Batch Size | Concurrent Workers | Total Time | Throughput | Resource Usage |
|------------|-------------------|------------|------------|----------------|
| **50 jobs** | 10 | 5s | 10 jobs/s | CPU: 30%, Memory: 2GB |
| **100 jobs** | 10 | 10s | 10 jobs/s | CPU: 40%, Memory: 3GB |
| **500 jobs** | 20 | 50s | 10 jobs/s | CPU: 60%, Memory: 6GB |
| **1000 jobs** | 20 | 100s | 10 jobs/s | CPU: 70%, Memory: 8GB |
| **5000 jobs** | 50 | 500s | 10 jobs/s | CPU: 90%, Memory: 16GB |

### 15.3. Exponential Backoff Performance

| Intento | Delay | Total Time | Success Rate |
|---------|-------|------------|--------------|
| **1** | 1 min | 1 min | 60% |
| **2** | 5 min | 6 min | 75% |
| **3** | 15 min | 21 min | 85% |
| **4** | 1 h | 1h 21min | 92% |
| **5** | 6 h | 7h 21min | 95% |
| **6+** | 24 h | 31h 21min | 97% |

### 15.4. Optimizaciones de Jobs de Reintento

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Parallel job execution** | -70% total time | Promise.all with max concurrency |
| **Job caching** | -50% scheduling time | Cache scheduled jobs in Redis |
| **Batch job processing** | -60% execution time | Process multiple jobs in batch |
| **Async job execution** | No bloquea scheduling | Background job execution |
| **Distributed workers** | -80% total time | Multiple job processors |
| **Progressive batch size** | -30% memory usage | Start small, scale up |

---

## 16. Benchmarks de Append-Only Tables

### 16.1. Operaciones de Escritura Append-Only

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **INSERT audit_entries** | < 15ms | 8ms | 12ms | 15ms | 1,500 ops/s | < 0.01% |
| **INSERT consentimientos_dna** | < 15ms | 8ms | 12ms | 15ms | 1,500 ops/s | < 0.01% |
| **INSERT notificaciones_senasa** | < 15ms | 8ms | 12ms | 15ms | 1,500 ops/s | < 0.01% |
| **Trigger execution (append-only)** | < 2ms | 1ms | 2ms | 3ms | 5,000 ops/s | < 0.01% |
| **Batch INSERT (5 rows)** | < 50ms | 25ms | 45ms | 50ms | 500 ops/s | < 0.01% |
| **Batch INSERT (10 rows)** | < 80ms | 40ms | 70ms | 80ms | 300 ops/s | < 0.01% |
| **Total append-only writes** | < 30ms | 15ms | 25ms | 30ms | 1,000 ops/s | < 0.01% |

### 16.2. Optimizaciones de Append-Only Tables

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Batch inserts** | -40% latency | Multiple INSERTs in single transaction |
| **Partitioning by date** | -30% query time | Monthly partitions for old data |
| **Index optimization** | -50% query time | Partial indexes for active records |
| **Trigger optimization** | -20% overhead | Minimal trigger logic, async logging |
| **Write-ahead logging** | -30% write latency | WAL optimization |

---

## 17. Benchmarks de Base de Datos

### 17.1. PostgreSQL Benchmarks

**Herramienta:** pgbench

**Configuración de prueba:**

```bash
# Inicializar base de datos de prueba
pgbench -i -s 100 hayate_benchmark

# Ejecutar benchmark (read-only)
pgbench -c 50 -j 4 -T 300 -R 100 -n hayate_benchmark

# Ejecutar benchmark (CRUD+Genealogía+Cert+DNA operations)
pgbench -c 50 -j 4 -T 300 -R 50 hayate_benchmark
```

**Resultados esperados:**

| Escenario | TPS | Latency avg | Latency p95 | Latency p99 |
|-----------|-----|-------------|-------------|-------------|
| **Read-only (simple SELECT)** | 5,000 tps | 10ms | 15ms | 20ms |
| **Read-only (audit trail con filtros)** | 1,000 tps | 50ms | 90ms | 100ms |
| **CRUD+Genealogía INSERT (nacimiento)** | 2,000 tps | 10ms | 15ms | 20ms |
| **CRUD+Genealogía INSERT (certificado)** | 2,000 tps | 10ms | 15ms | 20ms |
| **CRUD+Genealogía INSERT (validación)** | 2,000 tps | 10ms | 15ms | 20ms |
| **CRUD+Genealogía INSERT (DNA)** | 1,500 tps | 15ms | 25ms | 30ms |
| **CRUD+Genealogía INSERT (genealogía)** | 2,000 tps | 10ms | 15ms | 20ms |
| **CRUD+Genealogía UPDATE (with optimistic locking)** | 1,500 tps | 15ms | 25ms | 30ms |
| **CRUD+Genealogía Soft DELETE** | 2,000 tps | 10ms | 15ms | 20ms |
| **Append-only INSERT (audit_entries)** | 1,500 tps | 15ms | 25ms | 30ms |
| **Append-only INSERT (consentimientos_dna)** | 1,500 tps | 15ms | 25ms | 30ms |
| **Append-only INSERT (notificaciones_senasa)** | 1,500 tps | 15ms | 25ms | 30ms |
| **Batch INSERT (5 rows)** | 500 tps | 50ms | 90ms | 100ms |
| **Optimistic locking conflict** | 1,500 tps | 15ms | 25ms | 30ms |
| **State transition trigger** | 5,000 tps | 2ms | 3ms | 5ms |
| **Encryption trigger (DNA)** | 2,000 tps | 5ms | 8ms | 10ms |

### 17.2. Query Performance Benchmarks

| Query | Plan | Rows | Time (p50) | Time (p95) | Index Used |
|-------|------|------|------------|------------|------------|
| **SELECT * FROM nacimientos WHERE id = $1** | Index Scan | 1 | 2ms | 4ms | idx_nacimientos_pkey |
| **SELECT * FROM nacimientos WHERE equino_id = $1 AND deleted_at IS NULL** | Index Scan | 10 | 10ms | 20ms | idx_nacimientos_equino |
| **SELECT * FROM nacimientos WHERE madre_id = $1 AND deleted_at IS NULL** | Index Scan | 10 | 10ms | 20ms | idx_nacimientos_madre |
| **SELECT * FROM nacimientos WHERE padre_id = $1 AND deleted_at IS NULL** | Index Scan | 10 | 10ms | 20ms | idx_nacimientos_padre |
| **SELECT * FROM certificados WHERE nacimiento_id = $1 AND deleted_at IS NULL** | Index Scan | 1 | 5ms | 10ms | idx_certificados_nacimiento |
| **SELECT * FROM validaciones WHERE nacimiento_id = $1** | Index Scan | 1 | 5ms | 10ms | idx_validaciones_nacimiento |
| **SELECT * FROM verificaciones_dna WHERE nacimiento_id = $1** | Index Scan | 1 | 5ms | 10ms | idx_verificaciones_nacimiento |
| **SELECT * FROM genealogias WHERE nacimiento_id = $1** | Index Scan | 1 | 5ms | 10ms | idx_genealogias_nacimiento |
| **SELECT * FROM audit_entries WHERE recurso = $1 ORDER BY fecha DESC LIMIT 100** | Index Scan | 100 | 50ms | 90ms | idx_audit_entries_recurso_fecha |
| **SELECT * FROM consentimientos_dna WHERE nacimiento_id = $1 ORDER BY version DESC** | Index Scan | 10 | 20ms | 40ms | idx_consentimientos_nacimiento |
| **UPDATE nacimientos SET estado = $1, version = version + 1 WHERE id = $2 AND version = $3** | Index Scan + Update | 1 | 15ms | 25ms | idx_nacimientos_pkey + optimistic locking |
| **INSERT INTO audit_entries ...** | Append | 1 | 8ms | 12ms | idx_audit_entries_fecha |

### 17.3. Optimizaciones de Query

**Antes de optimización:**

```sql
-- Query lenta: 500ms
SELECT n.*, c.*, v.*, d.*, g.*
FROM uma.nacimientos n
LEFT JOIN uma.certificados_nacimiento c ON n.id = c.nacimiento_id
LEFT JOIN uma.validaciones_genealogicas v ON n.id = v.nacimiento_id
LEFT JOIN uma.verificaciones_dna d ON n.id = d.nacimiento_id
LEFT JOIN uma.genealogias g ON n.id = g.nacimiento_id
WHERE n.equino_id = '550e8400-...'
ORDER BY n.fecha_nacimiento DESC;
```

**Después de optimización:**

```sql
-- Query optimizada: 50ms
WITH equino_nacimientos AS (
    SELECT id, equino_id, madre_id, padre_id, fecha_nacimiento, lugar_nacimiento, 
           sexo, raza, color_capa, ueln_provisional, codigo_caso, estado, created_at
    FROM uma.nacimientos
    WHERE equino_id = '550e8400-...' AND deleted_at IS NULL
),
nacimiento_certificados AS (
    SELECT nacimiento_id, tipo, fecha_emision
    FROM uma.certificados_nacimiento
    WHERE nacimiento_id IN (SELECT id FROM equino_nacimientos) AND deleted_at IS NULL
),
nacimiento_validaciones AS (
    SELECT nacimiento_id, estado, pureza_raza
    FROM uma.validaciones_genealogicas
    WHERE nacimiento_id IN (SELECT id FROM equino_nacimientos)
),
nacimiento_dna AS (
    SELECT nacimiento_id, estado, fecha_resultado
    FROM uma.verificaciones_dna
    WHERE nacimiento_id IN (SELECT id FROM equino_nacimientos)
),
nacimiento_genealogias AS (
    SELECT nacimiento_id, validada_por_uma11
    FROM uma.genealogias
    WHERE nacimiento_id IN (SELECT id FROM equino_nacimientos)
)
SELECT 
    en.*,
    nc.tipo AS certificado_tipo,
    nc.fecha_emision,
    nv.estado AS validacion_estado,
    nv.pureza_raza,
    nd.estado AS dna_estado,
    nd.fecha_resultado,
    ng.validada_por_uma11
FROM equino_nacimientos en
LEFT JOIN nacimiento_certificados nc ON en.id = nc.nacimiento_id
LEFT JOIN nacimiento_validaciones nv ON en.id = nv.nacimiento_id
LEFT JOIN nacimiento_dna nd ON en.id = nd.nacimiento_id
LEFT JOIN nacimiento_genealogias ng ON en.id = ng.nacimiento_id
ORDER BY en.fecha_nacimiento DESC;
```

**Mejora:** 500ms → 50ms (10x faster)

---

## 18. Benchmarks de Cache (Redis)

### 18.1. Redis Benchmarks

**Herramienta:** redis-benchmark

**Configuración de prueba:**

```bash
# Benchmark de operaciones básicas
redis-benchmark -h redis-cache -p 6379 -c 100 -n 100000 -t get,set

# Benchmark de operaciones con JSON
redis-benchmark -h redis-cache -p 6379 -c 100 -n 100000 -t get,set -d 5120

# Benchmark de operaciones específicas de UC06
redis-benchmark -h redis-cache -p 6379 -c 100 -n 10000 -t get,set -d 10240
```

**Resultados esperados:**

| Operación | Ops/sec | Latency avg | Latency p95 | Latency p99 |
|-----------|---------|-------------|-------------|-------------|
| **SET (simple key)** | 80,000 ops/s | 1.2ms | 1.8ms | 2.5ms |
| **GET (simple key)** | 90,000 ops/s | 1.0ms | 1.5ms | 2.0ms |
| **SET (5KB JSON)** | 50,000 ops/s | 2.0ms | 3.0ms | 4.0ms |
| **GET (5KB JSON)** | 60,000 ops/s | 1.5ms | 2.5ms | 3.5ms |
| **SET (10KB JSON - Nacimiento)** | 30,000 ops/s | 3.0ms | 5.0ms | 7.0ms |
| **GET (10KB JSON - Nacimiento)** | 40,000 ops/s | 2.5ms | 4.0ms | 6.0ms |
| **DEL (simple key)** | 85,000 ops/s | 1.1ms | 1.7ms | 2.3ms |
| **EXPIRE** | 80,000 ops/s | 1.2ms | 1.8ms | 2.5ms |
| **TTL** | 85,000 ops/s | 1.1ms | 1.7ms | 2.3ms |
| **Circuit breaker state check** | 100,000 ops/s | 0.8ms | 1.2ms | 1.8ms |
| **Distributed lock acquire** | 20,000 ops/s | 5.0ms | 8.0ms | 10.0ms |
| **Distributed lock release** | 30,000 ops/s | 3.0ms | 5.0ms | 7.0ms |
| **Secuencia UELN generation** | 25,000 ops/s | 4.0ms | 7.0ms | 9.0ms |
| **Secuencia código caso generation** | 25,000 ops/s | 4.0ms | 7.0ms | 9.0ms |
| **Consent cache hit** | 80,000 ops/s | 1.2ms | 1.8ms | 2.5ms |
| **Compatibilidad razas cache hit** | 80,000 ops/s | 1.2ms | 1.8ms | 2.5ms |

### 18.2. Cache Hit Rate Benchmarks

| Escenario | Cache Hit Rate | Avg Latency | p95 Latency |
|-----------|----------------|-------------|-------------|
| **Cold cache (0% hit rate)** | 0% | 50ms | 100ms |
| **Warm cache (50% hit rate)** | 50% | 25ms | 50ms |
| **Hot cache (90% hit rate)** | 90% | 10ms | 20ms |
| **Perfect cache (100% hit rate)** | 100% | 5ms | 10ms |

### 18.3. Estrategia para Maximizar Cache Hit Rate

1. **Pre-warming:** Cargar datos frecuentes en cache antes de picos de tráfico
2. **TTL dinámico:** Ajustar TTL basado en frecuencia de acceso
3. **Cache-aside pattern:** Leer de cache, si miss, leer de DB y populate cache
4. **Write-through:** Escribir en cache y DB simultáneamente
5. **Invalidación selectiva:** Invalidar solo caches afectados por cambios
6. **Regulatory cache:** TTL largo (24h) para validaciones stud book
7. **Circuit breaker cache:** TTL corto (60s) para estados de circuit breaker
8. **Consent cache:** TTL medio (1h) para consentimientos validados
9. **Compatibilidad razas cache:** TTL largo (24h) para compatibilidad de razas
10. **Secuencias cache:** TTL corto (10s) para secuencias UELN/código caso

---

## 19. Benchmarks de Event Streaming (Kafka)

### 19.1. Kafka Producer Benchmarks

**Herramienta:** kafka-producer-perf-test

**Configuración de prueba:**

```bash
kafka-producer-perf-test \
  --topic uma.nacimientos.registrados \
  --num-records 1000000 \
  --record-size 2048 \
  --throughput 10000 \
  --producer-props bootstrap.servers=kafka-1:9092,kafka-2:9092,kafka-3:9092 \
    acks=all \
    batch.size=16384 \
    linger.ms=10 \
    compression.type=lz4
```

**Resultados esperados:**

| Configuración | Throughput | Latency avg | Latency p95 | Latency p99 |
|---------------|------------|-------------|-------------|-------------|
| **acks=1, no compression** | 50,000 msg/s | 5ms | 10ms | 15ms |
| **acks=all, no compression** | 30,000 msg/s | 10ms | 20ms | 30ms |
| **acks=all, lz4 compression** | 40,000 msg/s | 8ms | 15ms | 25ms |
| **acks=all, batch.size=16KB, linger.ms=10** | 45,000 msg/s | 7ms | 12ms | 20ms |
| **acks=all, batch.size=64KB, linger.ms=50** | 48,000 msg/s | 6ms | 10ms | 18ms |

### 19.2. Kafka Consumer Benchmarks

**Resultados esperados:**

| Configuración | Throughput | Latency avg | Consumer Lag |
|---------------|------------|-------------|--------------|
| **1 consumer, 1 partition** | 10,000 msg/s | 50ms | 100 msgs |
| **3 consumers, 3 partitions** | 30,000 msg/s | 30ms | 50 msgs |
| **6 consumers, 6 partitions** | 50,000 msg/s | 20ms | 20 msgs |
| **12 consumers, 12 partitions** | 80,000 msg/s | 15ms | 10 msgs |

### 19.3. End-to-End Latency

| Escenario | Producer → Consumer Latency |
|-----------|----------------------------|
| **Single message, no batching** | 50ms p95 |
| **Batched messages (100 msgs)** | 100ms p95 |
| **With compression (lz4)** | 120ms p95 |
| **With acks=all** | 150ms p95 |
| **Cross-region replication** | 500ms p95 |

### 19.4. Topics Específicos de UC06

| Topic | Partitions | Replication | Retention | Throughput Target |
|-------|------------|-------------|-----------|-------------------|
| **uma.nacimientos.registrados** | 12 | 3 | 30 días | 1,000 msg/s |
| **uma.nacimientos.certificados** | 6 | 3 | 30 días | 500 msg/s |
| **uma.nacimientos.genealogias** | 6 | 3 | 30 días | 500 msg/s |
| **uma.nacimientos.dna** | 6 | 3 | 30 días | 100 msg/s |
| **uma.nacimientos.validaciones.manuales** | 3 | 3 | 90 días | 50 msg/s |
| **uma.nacimientos.certificados.temporales** | 3 | 3 | 90 días | 50 msg/s |
| **uma.nacimientos.notificaciones.senasa.pendientes** | 3 | 3 | 90 días | 50 msg/s |
| **uma.nacimientos.reintentos.programados** | 6 | 3 | 30 días | 200 msg/s |

---

## 20. Benchmarks de Integraciones Externas

### 20.1. SENASA API

| Métrica | Target | p50 | p95 | p99 | Timeout | Fallback |
|---------|--------|-----|-----|-----|---------|----------|
| **Notificación de nacimiento** | < 2000ms | 1000ms | 1800ms | 2000ms | 2000ms | Job diferido |
| **Availability** | > 99.5% | — | — | — | — | Circuit breaker |
| **Rate limit** | < 100 req/min | — | — | — | — | Queue + retry |

**Impacto en performance de UC06:**

- **SENASA disponible:** +2000ms a latencia total
- **SENASA caído (circuit breaker abierto):** +0ms (fallback inmediato)
- **SENASA lento (timeout):** +2000ms (luego fallback)

### 20.2. Stud Book API

| Métrica | Target | p50 | p95 | p99 | Timeout | Fallback |
|---------|--------|-----|-----|-----|---------|----------|
| **Validación de genealogía** | < 2000ms | 1000ms | 1800ms | 2000ms | 2000ms | Validación manual |
| **Notificación de registro** | < 2000ms | 1000ms | 1800ms | 2000ms | 2000ms | Job diferido |
| **Availability** | > 99% | — | — | — | — | Circuit breaker |
| **Rate limit** | < 50 req/min | — | — | — | — | Queue + retry |

### 20.3. DNA Lab API

| Métrica | Target | p50 | p95 | p99 | Timeout | Fallback |
|---------|--------|-----|-----|-----|---------|----------|
| **Verificación de parentesco** | Variable | Variable | Variable | Variable | Variable | Registro sin DNA |
| **Availability** | > 95% | — | — | — | — | Circuit breaker |
| **Rate limit** | < 50 req/min | — | — | — | — | Queue + retry |

### 20.4. UMA-05 Integration

| Métrica | Target | p50 | p95 | p99 | Timeout | Fallback |
|---------|--------|-----|-----|-----|---------|----------|
| **Detección de duplicados** | < 1000ms | 500ms | 900ms | 1000ms | 2000ms | Detección local |
| **Availability** | > 99.9% | — | — | — | — | Circuit breaker |
| **Rate limit** | < 500 req/min | — | — | — | — | Queue + retry |

### 20.5. UMA-11 Integration

| Métrica | Target | p50 | p95 | p99 | Timeout | Fallback |
|---------|--------|-----|-----|-----|---------|----------|
| **Registro de genealogía** | < 500ms | 250ms | 450ms | 500ms | 1000ms | Buffer + retry |
| **Availability** | > 99.9% | — | — | — | — | Circuit breaker |
| **Rate limit** | < 500 req/min | — | — | — | — | Queue + retry |

### 20.6. Validación Regulatoria en Paralelo

| Configuración | Latencia Total | Throughput | Error Rate |
|---------------|----------------|------------|------------|
| **SENASA + Stud Book secuencial** | 4000ms | 25 req/s | < 2% |
| **SENASA + Stud Book + DNA Lab paralelo** | 2000ms | 50 req/s | < 2% |
| **Con circuit breakers abiertos** | 50ms | 2,000 req/s | < 0.1% |
| **Con regulatory cache hits** | 5ms | 10,000 req/s | < 0.01% |

---

## 21. Pruebas de Carga (Load Testing)

### 21.1. Escenario de Carga Normal

**Objetivo:** Validar performance bajo carga esperada en producción.

**Configuración:**

```javascript
// load-test-normal-uc06.js
import http from 'k6/http';
import { check, sleep } from 'k6';
import { Rate, Trend } from 'k6/metrics';

const errorRate = new Rate('errors');
const requestDuration = new Trend('request_duration');

export const options = {
  stages: [
    { duration: '5m', target: 50 },   // Ramp up to 50 users
    { duration: '20m', target: 50 },  // Stay at 50 users
    { duration: '5m', target: 0 },    // Ramp down
  ],
  thresholds: {
    http_req_duration: ['p(95)<3500', 'p(99)<4500'],
    errors: ['rate<0.01'],
    request_duration: ['avg<1500'],
  },
};

export default function () {
  const params = {
    headers: {
      'Authorization': `Bearer ${getAuthToken()}`,
      'X-Hayate-Tenant-Id': 'tenant-123',
      'Content-Type': 'application/json',
      'Idempotency-Key': `idem-${Date.now()}-${Math.random()}`,
    },
  };
  
  // Distribución de operaciones CRUD+Genealogía+Cert+DNA
  const operation = Math.random();
  
  if (operation < 0.30) {
    // 30% Registro de nacimiento
    const payload = JSON.stringify({
      equino_id: getRandomEquinoId(),
      madre_id: getRandomEquinoId(),
      padre_id: getRandomEquinoId(),
      fecha_nacimiento: '2026-03-15',
      lugar_nacimiento: 'Refugio Los Aromos, Buenos Aires',
      sexo: 'Hembra',
      raza: 'Criollo',
      color_capa: 'Colorado',
    });
    
    const res = http.post(
      `https://api.hayate.io/v1/nacimientos/registrar`,
      payload,
      params
    );
    
    check(res, {
      'status is 201': (r) => r.status === 201,
      'duration < 3500ms': (r) => r.timings.duration < 3500,
    });
  } else if (operation < 0.50) {
    // 20% Validación de genealogía
    const res = http.post(
      `https://api.hayate.io/v1/nacimientos/${getRandomNacimientoId()}/validar-genealogia`,
      null,
      params
    );
    
    check(res, {
      'status is 200': (r) => r.status === 200,
      'duration < 2000ms': (r) => r.timings.duration < 2000,
    });
  } else if (operation < 0.65) {
    // 15% Emisión de certificado
    const payload = JSON.stringify({
      tipo: 'Permanente',
    });
    
    const res = http.post(
      `https://api.hayate.io/v1/nacimientos/${getRandomNacimientoId()}/certificado`,
      payload,
      params
    );
    
    check(res, {
      'status is 200': (r) => r.status === 200,
      'duration < 1000ms': (r) => r.timings.duration < 1000,
    });
  } else if (operation < 0.80) {
    // 15% Verificación DNA
    const payload = JSON.stringify({
      laboratorio_id: getRandomLabId(),
      veterinario_did: 'did:hayate:veterinario-456',
      consentimiento: {
        actor_did: 'did:hayate:propietario-789',
        tipos: ['verificacion_dna', 'procesamiento_datos_dna'],
        version: 1,
      },
    });
    
    const res = http.post(
      `https://api.hayate.io/v1/nacimientos/${getRandomNacimientoId()}/dna`,
      payload,
      params
    );
    
    check(res, {
      'status is 200': (r) => r.status === 200,
      'duration < 5000ms': (r) => r.timings.duration < 5000,
    });
  } else if (operation < 0.90) {
    // 10% Consulta de audit trail
    const res = http.get(
      `https://api.hayate.io/v1/nacimientos/${getRandomNacimientoId()}/audit-trail`,
      params
    );
    
    check(res, {
      'status is 200': (r) => r.status === 200,
      'duration < 100ms': (r) => r.timings.duration < 100,
    });
  } else {
    // 10% Consulta de nacimiento
    const res = http.get(
      `https://api.hayate.io/v1/nacimientos/${getRandomNacimientoId()}`,
      params
    );
    
    check(res, {
      'status is 200': (r) => r.status === 200,
      'duration < 100ms': (r) => r.timings.duration < 100,
    });
  }
  
  errorRate.add(res.status !== 200 && res.status !== 201);
  requestDuration.add(res.timings.duration);
  
  sleep(1);
}
```

**Resultados esperados:**

| Métrica | Target | Resultado Esperado |
|---------|--------|-------------------|
| **Virtual users** | 50 | 50 concurrent users |
| **Requests/second** | 50 req/s | 45-50 req/s |
| **p95 latency** | < 3500ms | 2500-3400ms |
| **p99 latency** | < 4500ms | 3500-4400ms |
| **Error rate** | < 1% | 0.1-0.5% |
| **CPU usage (API)** | < 70% | 50-65% |
| **Memory usage (API)** | < 80% | 60-75% |
| **DB connections** | < 150 | 100-130 |
| **Cache hit rate** | > 80% | 85-90% |
| **Regulatory API calls** | < 60/min | 50-55/min |

### 21.2. Escenario de Carga Pico

**Objetivo:** Validar performance bajo carga 10x superior a la normal.

**Configuración:**

```javascript
// load-test-peak-uc06.js
export const options = {
  stages: [
    { duration: '5m', target: 100 },    // Ramp up to 100 users
    { duration: '15m', target: 500 },   // Ramp up to 500 users (10x)
    { duration: '10m', target: 500 },   // Stay at 500 users
    { duration: '5m', target: 0 },      // Ramp down
  ],
  thresholds: {
    http_req_duration: ['p(95)<4500', 'p(99)<6000'],
    errors: ['rate<0.05'],
  },
};
```

**Resultados esperados:**

| Métrica | Target | Resultado Esperado |
|---------|--------|-------------------|
| **Virtual users** | 500 | 500 concurrent users |
| **Requests/second** | 500 req/s | 450-480 req/s |
| **p95 latency** | < 4500ms | 3500-4400ms |
| **p99 latency** | < 6000ms | 5000-5900ms |
| **Error rate** | < 5% | 1-3% |
| **CPU usage (API)** | < 90% | 80-88% |
| **Auto-scaling triggered** | Yes | 3 → 6 instances |
| **Regulatory API rate limit** | Not reached | 80% of quota |

---

## 22. Pruebas de Estrés (Stress Testing)

### 22.1. Escenario de Estrés: Más Allá del Límite

**Objetivo:** Encontrar el punto de ruptura del sistema.

**Configuración:**

```javascript
// stress-test-uc06.js
export const options = {
  stages: [
    { duration: '5m', target: 100 },    // Normal load
    { duration: '10m', target: 500 },   // 5x normal
    { duration: '10m', target: 1000 },  // 10x normal
    { duration: '10m', target: 2000 },  // 20x normal (stress)
    { duration: '5m', target: 0 },      // Ramp down
  ],
  thresholds: {
    http_req_duration: ['p(95)<5000'],
    errors: ['rate<0.20'],
  },
};
```

**Puntos de ruptura esperados:**

| Componente | Punto de Ruptura | Síntoma | Mitigación |
|------------|------------------|---------|------------|
| **API Gateway** | ~2000 req/s | Rate limiting kicks in, 429 errors | Auto-scaling + CDN caching |
| **PostgreSQL** | ~500 concurrent writes | Connection pool exhausted, 503 errors | Read replicas + connection pooling |
| **Redis** | ~100,000 ops/s | Memory exhaustion, eviction errors | Cluster mode + memory limit |
| **Kafka** | ~10,000 msg/s | Producer backlog, consumer lag | More partitions + consumers |
| **KIZUSHI** | ~100 seal ops/s | Sealing queue grows, 503 errors | Buffer + async sealing |
| **Stud Book API** | ~50 req/s | Timeout, circuit breaker opens | Fallback to manual validation |
| **SENASA API** | ~50 req/s | Timeout, circuit breaker opens | Fallback to deferred notification |
| **DNA Lab API** | ~20 req/s | Timeout, circuit breaker opens | Fallback to registration without DNA |
| **ZKP Service** | ~100 proof ops/s | Proof queue grows, 503 errors | GPU acceleration + batching |
| **Job Scheduler** | ~500 jobs/min | Job queue grows, delayed execution | More workers + distributed processing |

### 22.2. Escenario de Estrés: Degradación Gradual

**Objetivo:** Validar que el sistema se degrada gracefully bajo carga extrema.

**Métricas de degradación:**

| Carga | Latencia p95 | Error Rate | Throughput | Estado |
|-------|--------------|------------|------------|--------|
| **1x (50 req/s)** | 3500ms | 0.1% | 50 req/s | ✅ Normal |
| **2x (100 req/s)** | 4000ms | 0.5% | 98 req/s | ✅ Acceptable |
| **5x (250 req/s)** | 4500ms | 2% | 240 req/s | ⚠️ Degraded |
| **10x (500 req/s)** | 5000ms | 5% | 480 req/s | ⚠️ Heavily degraded |
| **20x (1000 req/s)** | 6000ms | 15% | 900 req/s | 🔴 Critical |
| **50x (2500 req/s)** | Timeout | 50% | 1500 req/s | 🔴 System overload |

**Comportamiento esperado bajo estrés:**

1. **Rate limiting** se activa para proteger el sistema
2. **Circuit breakers** se abren para integraciones regulatorias lentas
3. **Fallback a validación manual** cuando stud books no responden
4. **Fallback a notificación diferida** cuando SENASA no responde
5. **Fallback a certificado temporal** cuando KIZUSHI no responde
6. **Cache hit rate** aumenta (más requests servidos desde cache)
7. **Non-critical features** se desactivan (notificaciones no críticas)
8. **Queue buffering** para eventos no críticos (KIZUSHI sealing)
9. **Graceful degradation** en lugar de fallo catastrófico

---

## 23. Pruebas de Spike (Spike Testing)

### 23.1. Escenario de Spike: Tráfico Repentino

**Objetivo:** Validar respuesta del sistema a picos súbitos de tráfico.

**Configuración:**

```javascript
// spike-test-uc06.js
export const options = {
  stages: [
    { duration: '10m', target: 50 },    // Normal load
    { duration: '1m', target: 500 },    // Spike to 500 users (10x)
    { duration: '5m', target: 500 },    // Stay at spike
    { duration: '1m', target: 50 },     // Return to normal
    { duration: '10m', target: 50 },    // Recovery
  ],
  thresholds: {
    http_req_duration: ['p(95)<4500'],
    errors: ['rate<0.10'],
  },
};
```

**Resultados esperados:**

| Fase | Duración | Latencia p95 | Error Rate | Auto-scaling |
|------|----------|--------------|------------|--------------|
| **Normal** | 10 min | 3500ms | 0.1% | 3 instances |
| **Spike onset** | 1 min | 4500ms | 3% | Triggered |
| **Spike steady** | 5 min | 4200ms | 1% | 6 instances |
| **Spike end** | 1 min | 3800ms | 0.5% | Scaling down |
| **Recovery** | 10 min | 3500ms | 0.1% | 3 instances |

**Tiempo de recuperación esperado:** < 5 minutos desde el pico hasta estabilidad.

### 23.2. Escenario de Spike: Campaña de Registro Masivo

**Objetivo:** Simular tráfico de campaña de registro masivo (temporada de nacimientos).

**Configuración:**

```javascript
// birth-campaign-spike.js
export const options = {
  stages: [
    { duration: '30m', target: 50 },     // Pre-campaign
    { duration: '5m', target: 200 },     // Campaign launch
    { duration: '120m', target: 200 },   // Campaign steady (2 hours)
    { duration: '5m', target: 50 },      // Campaign end
    { duration: '30m', target: 50 },     // Post-campaign
  ],
};
```

**Impacto esperado:**

| Métrica | Pre-campaign | During campaign | Post-campaign |
|---------|--------------|-----------------|---------------|
| **Requests/second** | 50 req/s | 200 req/s | 50 req/s |
| **p95 latency** | 3500ms | 4500ms | 3500ms |
| **Cache hit rate** | 85% | 95% | 85% |
| **DB connections** | 100 | 180 | 100 |
| **Kafka lag** | 100 msgs | 5000 msgs | 100 msgs |
| **Regulatory API calls** | 50/min | 200/min | 50/min |
| **Circuit breaker activations** | 0 | 2 | 0 |
| **Fallback activations** | 0 | 5 | 0 |

---

## 24. Pruebas de Resistencia (Endurance Testing)

### 24.1. Escenario de Resistencia: Carga Sostenida

**Objetivo:** Detectar memory leaks, connection leaks y degradation over time.

**Configuración:**

```javascript
// endurance-test-uc06.js
export const options = {
  stages: [
    { duration: '30m', target: 100 },    // Warm up
    { duration: '6h', target: 100 },     // Sustained load (6 hours)
    { duration: '30m', target: 0 },      // Cool down
  ],
  thresholds: {
    http_req_duration: ['p(95)<3500'],
    errors: ['rate<0.01'],
  },
};
```

**Métricas a monitorear:**

| Métrica | Inicio | 2 horas | 4 horas | 6 horas | Trend |
|---------|--------|---------|---------|---------|-------|
| **Memory usage (API)** | 60% | 62% | 63% | 64% | ✅ Stable |
| **DB connections** | 100 | 105 | 108 | 110 | ✅ Stable |
| **Cache hit rate** | 85% | 87% | 88% | 89% | ✅ Improving |
| **Kafka consumer lag** | 100 | 150 | 180 | 200 | ⚠️ Growing |
| **GC pause time** | 50ms | 55ms | 60ms | 65ms | ⚠️ Growing |
| **p95 latency** | 3500ms | 3520ms | 3550ms | 3580ms | ⚠️ Growing |
| **Regulatory API calls** | 50/min | 50/min | 50/min | 50/min | ✅ Stable |
| **Circuit breaker state** | CLOSED | CLOSED | CLOSED | CLOSED | ✅ Stable |
| **Optimistic lock conflicts** | 0.1% | 0.1% | 0.2% | 0.2% | ✅ Stable |
| **Append-only table size** | 1GB | 1.2GB | 1.4GB | 1.6GB | ⚠️ Growing (expected) |
| **Jobs scheduler executions** | 0 | 0 | 0 | 0 | ✅ Stable |
| **Consent cache hit rate** | 80% | 85% | 87% | 88% | ✅ Improving |
| **Secuencia UELN usage** | 1000 | 1200 | 1400 | 1600 | ⚠️ Growing (expected) |

**Criterios de éxito:**

- ✅ Memory usage no crece > 10% en 6 horas
- ✅ DB connections no crece > 20% en 6 horas
- ✅ Error rate se mantiene < 1%
- ✅ p95 latency no crece 50% en 6 horas
- ✅ No hay memory leaks detectados
- ✅ Regulatory API calls se mantienen estables
- ✅ Circuit breaker state se mantiene CLOSED
- ✅ Optimistic lock conflicts se mantienen < 1%
- ✅ Append-only table size crece linealmente (expected)
- ✅ Jobs scheduler executions se mantienen estables
- ✅ Consent cache hit rate mejora con el tiempo
- ✅ Secuencia UELN usage crece linealmente (expected)

### 24.2. Escenario de Resistencia: Mixed Workload

**Objetivo:** Simular carga de producción real con mix de operaciones CRUD+Genealogía+Cert+DNA.

**Distribución de operaciones:**

| Operación | % del Tráfico | Throughput Target |
|-----------|---------------|-------------------|
| **POST /v1/nacimientos/registrar (Registro)** | 20% | 20 req/s |
| **POST /v1/nacimientos/{id}/validar-genealogia (Validación)** | 15% | 15 req/s |
| **POST /v1/nacimientos/{id}/certificado (Certificado)** | 10% | 10 req/s |
| **POST /v1/nacimientos/{id}/dna (DNA)** | 10% | 10 req/s |
| **GET /v1/nacimientos/{id}/audit-trail (Consulta audit)** | 15% | 15 req/s |
| **GET /v1/nacimientos/{id} (Consulta nacimiento)** | 15% | 15 req/s |
| **POST /v1/ethics/audit/{id} (Ethics Audit)** | 5% | 5 req/s |
| **GET /v1/nacimientos/metrics/ml (ML Metrics)** | 10% | 10 req/s |

**Configuración:**

```javascript
// mixed-workload-endurance-uc06.js
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  stages: [
    { duration: '1h', target: 100 },    // Warm up
    { duration: '12h', target: 100 },   // Sustained mixed load
    { duration: '1h', target: 0 },      // Cool down
  ],
};

export default function () {
  const rand = Math.random();
  
  if (rand < 0.20) {
    // Registro (20%)
    const payload = JSON.stringify({
      equino_id: getRandomEquinoId(),
      madre_id: getRandomEquinoId(),
      padre_id: getRandomEquinoId(),
      fecha_nacimiento: '2026-03-15',
      lugar_nacimiento: 'Refugio Los Aromos, Buenos Aires',
      sexo: 'Hembra',
      raza: 'Criollo',
    });
    
    http.post(
      `https://api.hayate.io/v1/nacimientos/registrar`,
      payload,
      { headers: getHeaders() }
    );
  } else if (rand < 0.35) {
    // Validación genealogía (15%)
    http.post(
      `https://api.hayate.io/v1/nacimientos/${getRandomNacimientoId()}/validar-genealogia`,
      null,
      { headers: getHeaders() }
    );
  } else if (rand < 0.45) {
    // Emisión certificado (10%)
    const payload = JSON.stringify({
      tipo: 'Permanente',
    });
    
    http.post(
      `https://api.hayate.io/v1/nacimientos/${getRandomNacimientoId()}/certificado`,
      payload,
      { headers: getHeaders() }
    );
  } else if (rand < 0.55) {
    // Verificación DNA (10%)
    const payload = JSON.stringify({
      laboratorio_id: getRandomLabId(),
      veterinario_did: 'did:hayate:veterinario-456',
      consentimiento: {
        actor_did: 'did:hayate:propietario-789',
        tipos: ['verificacion_dna'],
        version: 1,
      },
    });
    
    http.post(
      `https://api.hayate.io/v1/nacimientos/${getRandomNacimientoId()}/dna`,
      payload,
      { headers: getHeaders() }
    );
  } else if (rand < 0.70) {
    // Consulta audit trail (15%)
    http.get(
      `https://api.hayate.io/v1/nacimientos/${getRandomNacimientoId()}/audit-trail`,
      { headers: getHeaders() }
    );
  } else if (rand < 0.85) {
    // Consulta nacimiento (15%)
    http.get(
      `https://api.hayate.io/v1/nacimientos/${getRandomNacimientoId()}`,
      { headers: getHeaders() }
    );
  } else if (rand < 0.90) {
    // Ethics Audit (5%)
    http.post(
      `https://api.hayate.io/v1/ethics/audit/${getRandomMLModelId()}`,
      null,
      { headers: getHeaders() }
    );
  } else {
    // ML Metrics (10%)
    http.get(
      `https://api.hayate.io/v1/nacimientos/metrics/ml`,
      { headers: getHeaders() }
    );
  }
  
  sleep(0.1);
}
```

---

## 25. Optimizaciones de Performance

### 25.1. Optimizaciones Aplicadas

| Optimización | Componente | Impacto | Complejidad | Prioridad |
|--------------|-----------|---------|-------------|-----------|
| **Connection pooling (PgBouncer)** | PostgreSQL | -50% latency | Baja | 🔴 Alta |
| **Prepared statements** | PostgreSQL | -20% latency | Baja | 🔴 Alta |
| **Index optimization** | PostgreSQL | -80% query time | Media | 🔴 Alta |
| **Query optimization (CTEs)** | PostgreSQL | -90% query time | Media | 🔴 Alta |
| **Redis caching (multi-level)** | Application | -80% latency | Media | 🔴 Alta |
| **Async event emission** | Kafka | No bloquea | Baja | 🔴 Alta |
| **Async PQC sealing** | KIZUSHI | No bloquea | Media | 🔴 Alta |
| **Parallel regulatory validation** | SENASA/StudBook/DNA | -50% latency | Media | 🔴 Alta |
| **Parallel PQC operations** | KIZUSHI | -30% latency | Alta | 🟠 Alta |
| **Batch inserts (Unit of Work)** | PostgreSQL | -40% latency | Media | 🔴 Alta |
| **Circuit breakers** | External APIs | Prevent cascading failures | Media | 🔴 Alta |
| **Rate limiting** | API Gateway | Prevent overload | Baja | 🔴 Alta |
| **CDN caching** | Public profiles | -90% latency | Baja | 🟡 Media |
| **Regulatory validation caching** | SENASA/StudBook/DNA | -80% API calls | Media | 🔴 Alta |
| **Consent caching** | ConsentValidator | -80% latency | Media | 🔴 Alta |
| **Compatibilidad razas caching** | CompatibilityValidator | -70% latency | Media | 🟠 Alta |
| **Secuencia caching** | UELN/Codigo generators | -50% latency | Media | 🔴 Alta |
| **Optimistic locking** | PostgreSQL | -70% contention | Media | 🔴 Alta |
| **Append-only optimization** | PostgreSQL | -20% write latency | Baja | 🔴 Alta |
| **Async notifications** | NOTIFY | No bloquea | Baja | 🔴 Alta |
| **Batch job processing** | Job Scheduler | -60% total time | Alta | 🔴 Alta |
| **Distributed workers** | Job Scheduler | -80% total time | Alta | 🟠 Alta |
| **ZKP batching** | ZKP Service | -60% proof generation time | Alta | 🟠 Alta |
| **DNA data compression** | DNA Services | -30% storage | Media | 🟡 Media |
| **Certificate content caching** | CertificateIssuer | -80% generation time | Media | 🟠 Alta |
| **LTV Archive pre-creation** | SealingManager | -30% sealing time | Media | 🟡 Media |
| **S3 WORM upload optimization** | SealingManager | -40% storage time | Media | 🟡 Media |

### 25.2. Impacto Cuantificado de Optimizaciones

**Escenario: Registro completo de nacimiento con validación stud book**

| Optimización | Latencia p95 Antes | Latencia p95 Después | Mejora |
|--------------|-------------------|---------------------|--------|
| **Sin optimizaciones** | 8000ms | — | Baseline |
| **+ Connection pooling** | 8000ms | 7500ms | -6% |
| **+ Prepared statements** | 7500ms | 7000ms | -7% |
| **+ Index optimization** | 7000ms | 6000ms | -14% |
| **+ Redis caching** | 6000ms | 5000ms | -17% |
| **+ Regulatory validation caching** | 5000ms | 4000ms | -20% |
| **+ Parallel regulatory validation** | 4000ms | 3000ms | -25% |
| **+ Async event emission** | 3000ms | 2900ms | -3% |
| **+ Async PQC sealing** | 2900ms | 2700ms | -7% |
| **+ Batch inserts (Unit of Work)** | 2700ms | 2400ms | -11% |
| **+ Optimistic locking** | 2400ms | 2300ms | -4% |
| **+ Circuit breakers** | 2300ms | 2200ms | -4% |
| **+ Consent caching** | 2200ms | 2000ms | -9% |
| **+ Certificate content caching** | 2000ms | 1700ms | -15% |
| **+ TOTAL** | **8000ms** | **1700ms** | **-79%** |

### 25.3. Código de Ejemplo: Optimización de Validación Regulatoria en Paralelo

**Antes (lento, secuencial):**

```typescript
// Slow regulatory validation
async function validateRegulatorily(identifiers: Identificador[]): Promise<Result<void, Error>> {
  for (const id of identifiers) {
    if (id.tipo === TipoIdentificador.Microchip) {
      const result = await senasaClient.validateMicrochip(id.valor);
      if (result.isFailure) return Result.fail(result.error);
    } else if (id.tipo === TipoIdentificador.UELN) {
      const result = await studbookClient.validateUELN(id.valor);
      if (result.isFailure) return Result.fail(result.error);
    } else if (id.tipo === TipoIdentificador.RegistroFEI) {
      const result = await feiClient.validateRegistroFEI(id.valor);
      if (result.isFailure) return Result.fail(result.error);
    }
  }
  return Result.ok(undefined);
}
```

**Después (optimizado con paralelo + cache + circuit breaker):**

```typescript
// Optimized regulatory validation with parallel execution + cache + circuit breaker
async function validateRegulatorily(identifiers: Identificador[]): Promise<Result<void, Error>> {
  const validations = identifiers.map(async (id) => {
    // Check cache first
    const cacheKey = `regulatory:${id.tipo}:${id.valor}`;
    const cached = await redis.get(cacheKey);
    if (cached) {
      return Result.ok(JSON.parse(cached));
    }
    
    // Validate with external API
    let result;
    if (id.tipo === TipoIdentificador.Microchip) {
      result = await senasaValidator.validateWithCircuitBreaker(id.valor);
    } else if (id.tipo === TipoIdentificador.UELN) {
      result = await studbookValidator.validateWithCircuitBreaker(id.valor);
    } else if (id.tipo === TipoIdentificador.RegistroFEI) {
      result = await feiValidator.validateWithCircuitBreaker(id.valor);
    }
    
    if (result.isFailure) {
      // Fallback to local validation
      return Result.ok({ valido: true, verificado: false, pendiente: true });
    }
    
    // Cache result for 24 hours
    await redis.set(cacheKey, JSON.stringify(result.value), 'EX', 86400);
    
    return result;
  });
  
  const results = await Promise.all(validations);
  const failed = results.find(r => r.isFailure);
  if (failed) return Result.fail(failed.error);
  
  return Result.ok(undefined);
}
```

**Mejora:** 4000ms → 2000ms (50% faster, parallel execution)

---

## 26. Monitoreo y Alertas

### 26.1. Métricas de Performance (OpenTelemetry)

| Métrica | Tipo | Unidad | Granularity | Retention |
|---------|------|--------|-------------|-----------|
| **http.server.duration** | Histogram | ms | Per endpoint | 30 días |
| **http.server.request_count** | Counter | requests | Per endpoint + status | 90 días |
| **db.client.operation.duration** | Histogram | ms | Per operation | 30 días |
| **cache.hit_rate** | Gauge | percentage | Per cache type | 90 días |
| **messaging.produce.duration** | Histogram | ms | Per topic | 30 días |
| **messaging.consume.lag** | Gauge | messages | Per consumer group | 30 días |
| **crypto.signing.duration** | Histogram | ms | Per algorithm | 30 días |
| **external.api.duration** | Histogram | ms | Per external service | 30 días |
| **regulatory.validation.duration** | Histogram | ms | Per regulatory API | 30 días |
| **certificate.emission.duration** | Histogram | ms | Per certificate type | 30 días |
| **dna.verification.duration** | Histogram | ms | Per verification | 30 días |
| **zkp.proof.duration** | Histogram | ms | Per proof | 30 días |
| **consent.validation.duration** | Histogram | ms | Per consent | 30 días |
| **circuit_breaker.state** | Gauge | state | Per breaker | 30 días |
| **optimistic_locking.conflicts** | Counter | conflicts | Per entity | 90 días |
| **append_only.writes** | Counter | writes | Per table | 90 días |
| **crud_genealogia_cert_dna.operation.duration** | Histogram | ms | Per CRUD+Genealogía+Cert+DNA operation | 30 días |
| **fallback.activation** | Counter | activations | Per fallback type | 90 días |
| **job.scheduler.duration** | Histogram | ms | Per job | 30 días |
| **sequence.usage** | Counter | uses | Per sequence | 90 días |
| **system.cpu.utilization** | Gauge | percentage | Per instance | 90 días |
| **system.memory.utilization** | Gauge | percentage | Per instance | 90 días |

### 26.2. Dashboards de Performance (Grafana)

**Dashboard 1: API Performance**

```json
{
  "dashboard": {
    "title": "UMA-06 API Performance",
    "panels": [
      {
        "title": "Request Rate (req/s)",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(http_server_request_count_total{service=\"uma-nacimientos\"}[5m])",
            "legendFormat": "{{method}} {{endpoint}}"
          }
        ]
      },
      {
        "title": "Latency Distribution (ms)",
        "type": "heatmap",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(http_server_duration_bucket{service=\"uma-nacimientos\"}[5m]))",
            "legendFormat": "p95 - {{endpoint}}"
          }
        ]
      },
      {
        "title": "CRUD+Genealogía+Cert+DNA Operations Breakdown",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(crud_genealogia_cert_dna_operation_duration_count{service=\"uma-nacimientos\"}[5m])",
            "legendFormat": "{{operation}}"
          }
        ]
      },
      {
        "title": "Error Rate (%)",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(http_server_request_count_total{service=\"uma-nacimientos\",status=~\"5..\"}[5m]) / rate(http_server_request_count_total{service=\"uma-nacimientos\"}[5m]) * 100",
            "legendFormat": "{{endpoint}}"
          }
        ]
      },
      {
        "title": "Regulatory API Calls",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(regulatory_api_calls_total{service=\"uma-nacimientos\"}[5m])",
            "legendFormat": "{{api}}"
          }
        ]
      }
    ]
  }
}
```

**Dashboard 2: Genealogía + Certificación + DNA Performance**

```json
{
  "dashboard": {
    "title": "UMA-06 Genealogía + Certificación + DNA Performance",
    "panels": [
      {
        "title": "Stud Book Validation Duration (ms)",
        "type": "graph",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(studbook_validation_duration_bucket[5m]))",
            "legendFormat": "p95 stud book validation latency"
          }
        ]
      },
      {
        "title": "DNA Verification Duration (ms)",
        "type": "graph",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(dna_verification_duration_bucket[5m]))",
            "legendFormat": "p95 DNA verification latency"
          }
        ]
      },
      {
        "title": "Certificate Emission Duration (ms)",
        "type": "graph",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(certificate_emission_duration_bucket[5m]))",
            "legendFormat": "p95 certificate emission latency"
          }
        ]
      },
      {
        "title": "ZKP Proof Duration (ms)",
        "type": "graph",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(zkp_proof_duration_bucket[5m]))",
            "legendFormat": "p95 ZKP proof latency"
          }
        ]
      },
      {
        "title": "Consent Validation Duration (ms)",
        "type": "graph",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(consent_validation_duration_bucket[5m]))",
            "legendFormat": "p95 consent validation latency"
          }
        ]
      },
      {
        "title": "Circuit Breaker Status",
        "type": "graph",
        "targets": [
          {
            "expr": "circuit_breaker_state{service=\"uma-nacimientos\"}",
            "legendFormat": "{{api}} state"
          }
        ]
      },
      {
        "title": "Fallback Activations",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(fallback_activation_total{service=\"uma-nacimientos\"}[5m])",
            "legendFormat": "{{fallback_type}}"
          }
        ]
      }
    ]
  }
}
```

**Dashboard 3: Database + Cache + Queue Performance**

```json
{
  "dashboard": {
    "title": "UMA-06 Database + Cache + Queue Performance",
    "panels": [
      {
        "title": "PostgreSQL Query Duration (ms)",
        "type": "graph",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(db_client_operation_duration_bucket{service=\"uma-nacimientos\"}[5m]))",
            "legendFormat": "p95 - {{operation}}"
          }
        ]
      },
      {
        "title": "Redis Cache Hit Rate (%)",
        "type": "graph",
        "targets": [
          {
            "expr": "cache_hit_rate{service=\"uma-nacimientos\"}",
            "legendFormat": "{{cache_type}}"
          }
        ]
      },
      {
        "title": "Kafka Consumer Lag",
        "type": "graph",
        "targets": [
          {
            "expr": "messaging_consume_lag{service=\"uma-nacimientos\"}",
            "legendFormat": "{{consumer_group}}"
          }
        ]
      },
      {
        "title": "Optimistic Locking Conflicts",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(optimistic_locking_conflicts_total{service=\"uma-nacimientos\"}[5m])",
            "legendFormat": "{{entity}}"
          }
        ]
      },
      {
        "title": "Append-Only Writes",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(append_only_writes_total{service=\"uma-nacimientos\"}[5m])",
            "legendFormat": "{{table}}"
          }
        ]
      },
      {
        "title": "Sequence Usage",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(sequence_usage_total{service=\"uma-nacimientos\"}[5m])",
            "legendFormat": "{{sequence}}"
          }
        ]
      }
    ]
  }
}
```

### 26.3. Alertas de Performance

| Alerta | Condición | Severidad | Acción |
|--------|-----------|-----------|--------|
| **High API latency** | p95 > 3500ms por 5 min | 🟠 Alta | Investigar bottlenecks regulatorios |
| **High error rate** | Error rate > 5% por 5 min | 🔴 Crítica | Rollback si es deploy |
| **Low cache hit rate** | Hit rate < 70% por 10 min | 🟡 Media | Revisar TTL y estrategia |
| **High DB latency** | CRUD+Genealogía+Cert+DNA operations p95 > 100ms por 5 min | 🟠 Alta | Revisar queries e índices |
| **High Kafka lag** | Consumer lag > 10,000 msgs | 🟠 Alta | Escalar consumers |
| **High KIZUSHI latency** | Sealing p95 > 1000ms | 🟠 Alta | Activar async sealing |
| **High CPU usage** | CPU > 85% por 10 min | 🟠 Alta | Auto-scaling |
| **High memory usage** | Memory > 90% por 10 min | 🔴 Crítica | Auto-scaling + OOM kill |
| **Regulatory API timeout** | SENASA/StudBook/DNA Lab timeout > 50% | 🟡 Media | Circuit breaker |
| **Stud Book validation slow** | p95 > 3000ms | 🟡 Media | Fallback a validación manual |
| **DNA verification slow** | p95 > 8000ms | 🟡 Media | Fallback a registro sin DNA |
| **Certificate emission slow** | p95 > 1500ms | 🟡 Media | Fallback a certificado temporal |
| **Circuit breaker open** | Estado OPEN por > 5 min | 🟠 Alta | Investigar causa raíz |
| **Optimistic locking conflicts** | Conflicts > 10% de requests | 🟠 Alta | Rate limiting per nacimiento |
| **Append-only table growth** | Growth > 10GB/day | 🟡 Media | Archiving + partitioning |
| **Unit of Work failures** | Failures > 1% de transactions | 🔴 Crítica | Investigar deadlocks |
| **Job Scheduler failures** | Failures > 5% de ejecuciones | 🟠 Alta | Revisar distributed locks |
| **Batch job processing slow** | p95 > 15000ms para 50 jobs | 🟠 Alta | Escalar workers |
| **ZKP proof generation slow** | p95 > 1000ms | 🟠 Alta | Optimizar circuit compilation |
| **Consent validation slow** | p95 > 100ms | 🟡 Media | Optimizar cache |
| **Fallback activation high** | Activations > 10% de requests | 🟠 Alta | Investigar causa raíz |

---

## 27. ADRs de Performance

### 27.1. ADR-PERF-UC06-001: Validación Regulatoria en Paralelo

- **Estado**: ✅ Accepted
- **Contexto:** Las validaciones con SENASA, Stud Book y DNA Lab son independientes y pueden ejecutarse en paralelo para reducir latencia.
- **Decisión**: Usar `Promise.all()` para ejecutar validaciones regulatorias en paralelo.
- **Consecuencias**:
  - ✅ Latencia reducida de 4000ms a 2000ms (-50%)
  - ✅ Mejor uso de recursos
  - ⚠️ Manejo de fallos parciales más complejo
  - ⚠️ Requiere circuit breakers independientes
  - ⚠️ Posible overload de APIs externas

### 27.2. ADR-PERF-UC06-002: Cache de Validaciones Regulatorias (24h TTL)

- **Estado**: ✅ Accepted
- **Contexto:** Las validaciones con SENASA, Stud Book y DNA Lab son costosas (~2000ms) y pueden repetirse para el mismo microchip/UELN/registro.
- **Decisión**: Implementar cache de 24 horas para validaciones regulatorias.
- **Consecuencias**:
  - ✅ Latencia reducida de 2000ms a 5ms para cache hits
  - ✅ Menor carga en APIs externas
  - ✅ Mejor escalabilidad
  - ⚠️ Posible stale data (mitigado con TTL)
  - ⚠️ Requiere invalidación de cache cuando hay cambios
  - ⚠️ Necesita monitoring de cache hit rate

### 27.3. ADR-PERF-UC06-003: Circuit Breakers con Estado en Redis

- **Estado**: ✅ Accepted
- **Contexto:** Las APIs regulatorias y DNA Lab pueden fallar o tener latencia alta, causando cascading failures.
- **Decisión**: Implementar circuit breakers con estado almacenado en Redis (TTL 60s) para compartir estado entre instancias.
- **Consecuencias**:
  - ✅ Prevención de cascading failures
  - ✅ Estado compartido entre instancias
  - ✅ Auto-expiración con TTL
  - ⚠️ Requiere Redis disponible
  - ⚠️ Posible pérdida de estado si Redis cae
  - ⚠️ Necesita fallback a estado por defecto

### 27.4. ADR-PERF-UC06-004: Batch Processing para Jobs de Reintento

- **Estado**: ✅ Accepted
- **Contexto:** Los jobs de reintento procesan múltiples reintentos, lo que puede ser lento si se hace uno por uno.
- **Decisión**: Implementar batch processing con concurrencia configurable (max 10 workers) para jobs de reintento.
- **Consecuencias**:
  - ✅ Tiempo total reducido de 100000ms a 10000ms para 50 jobs (-90%)
  - ✅ Mejor uso de recursos
  - ✅ Escalabilidad horizontal con múltiples workers
  - ⚠️ Requiere distributed locks para evitar ejecución duplicada
  - ⚠️ Complejidad de manejo de fallos parciales
  - ⚠️ Necesita monitoring de progreso

### 27.5. ADR-PERF-UC06-005: Optimistic Locking para Prevención de Race Conditions

- **Estado**: ✅ Accepted
- **Contexto:** Múltiples actores pueden intentar modificar el mismo nacimiento, certificado o validación simultáneamente.
- **Decisión**: Implementar optimistic locking con campo `version` en `nacimientos`, `certificados_nacimiento`, `validaciones_genealogicas`, `verificaciones_dna` y `genealogias`.
- **Consecuencias**:
  - ✅ Prevención de pérdida de actualizaciones
  - ✅ Mejor performance que pessimistic locking
  - ✅ Detección temprana de conflictos
  - ⚠️ Requiere manejo de errores y reintentos
  - ⚠️ Posible frustración de usuario si hay alta contención
  - ⚠️ Necesita rate limiting per nacimiento

### 27.6. ADR-PERF-UC06-006: Async Event Emission

- **Estado**: ✅ Accepted
- **Contexto:** La emisión de eventos de dominio no debe bloquear la respuesta al cliente.
- **Decisión**: Implementar emisión asíncrona de eventos a Kafka.
- **Consecuencias**:
  - ✅ Respuesta rápida al cliente (< 3500ms)
  - ✅ Resiliencia ante fallos de Kafka
  - ✅ Mejor performance percibida
  - ⚠️ Eventual consistency
  - ⚠️ Requiere retry + DLQ para mensajes asíncronos
  - ⚠️ Necesita monitoring de cola de mensajes

### 27.7. ADR-PERF-UC06-007: Async PQC Sealing

- **Estado**: ✅ Accepted
- **Contexto:** El sellado criptográfico con PQC es costoso (~500ms) y no debe bloquear la respuesta al cliente.
- **Decisión**: Implementar sellado asíncrono con buffer + retry.
- **Consecuencias**:
  - ✅ Respuesta rápida al cliente
  - ✅ Resiliencia ante fallos de KIZUSHI
  - ✅ Mejor performance percibida
  - ⚠️ Eventual consistency
  - ⚠️ Requiere buffer local + DLQ
  - ⚠️ Necesita monitoring de cola de sellado

### 27.8. ADR-PERF-UC06-008: Distributed Locks para Secuencias Únicas

- **Estado**: ✅ Accepted
- **Contexto:** Las secuencias de UELN y código de caso podrían ejecutarse múltiples veces simultáneamente en un entorno distribuido.
- **Decisión**: Implementar distributed locks en Redis con TTL de 10s para prevenir ejecución duplicada.
- **Consecuencias**:
  - ✅ Prevención de ejecución duplicada
  - ✅ Coordinación entre instancias
  - ✅ Auto-expiración con TTL
  - ⚠️ Requiere Redis disponible
  - ⚠️ Posible pérdida de lock si Redis cae
  - ⚠️ Necesita monitoring de locks

### 27.9. ADR-PERF-UC06-009: ZKP Batching para DNA Data

- **Estado**: ✅ Accepted
- **Contexto:** La generación de ZKP proofs para datos DNA es costosa (~500ms) y puede beneficiarse de batching.
- **Decisión**: Implementar ZKP batching con batch size configurable (default 10).
- **Consecuencias**:
  - ✅ Latencia reducida de 500ms a 250ms por item (-50%)
  - ✅ Mejor uso de recursos
  - ✅ Mayor throughput
  - ⚠️ Requiere buffering de requests
  - ⚠️ Posible latency increase para primeros requests del batch
  - ⚠️ Necesita monitoring de batch size

### 27.10. ADR-PERF-UC06-010: Append-Only Table Partitioning

- **Estado**: ✅ Accepted
- **Contexto:** Las tablas `audit_entries`, `consentimientos_dna` y `notificaciones_senasa` crecen rápidamente y pueden afectar performance de queries.
- **Decisión**: Implementar particionamiento por fecha (mensual) para las tablas append-only.
- **Consecuencias**:
  - ✅ Queries más rápidas (partition pruning)
  - ✅ Archiving más fácil
  - ✅ Backups por partition
  - ⚠️ Complejidad de mantenimiento
  - ⚠️ Requiere job de creación de partitions
  - ⚠️ Necesita monitoring de tamaño de partitions

---

## 28. Riesgos Específicos de Performance

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-PERF-UC06-001** | SENASA/Stud Book/DNA Lab APIs caen durante validación | 3 | 4 | 12 | Circuit breakers + fallbacks + reconciliation job | Integration Lead |
| **RISK-PERF-UC06-002** | KIZUSHI no disponible para sellado | 2 | 5 | 10 | Certificado temporal + job de reintento | SRE Lead |
| **RISK-PERF-UC06-003** | ZKP proof generation muy lento | 3 | 3 | 9 | ZKP batching + async verification | Crypto Lead |
| **RISK-PERF-UC06-004** | Job Scheduler no ejecuta reintentos | 2 | 4 | 8 | Monitoring + alerting + manual fallback | SRE Lead |
| **RISK-PERF-UC06-005** | Optimistic locking contention alta | 3 | 3 | 9 | Rate limiting per nacimiento + exponential backoff | Architect |
| **RISK-PERF-UC06-006** | Append-only tables crecen demasiado rápido | 3 | 3 | 9 | Archiving + partitioning + monitoring | DBA Lead |
| **RISK-PERF-UC06-007** | Circuit breaker state se pierde al caer Redis | 2 | 4 | 8 | Fallback a estado por defecto + monitoring | SRE Lead |
| **RISK-PERF-UC06-008** | Batch job processing satura APIs regulatorias | 3 | 4 | 12 | Rate limiting + progressive batch size | Integration Lead |
| **RISK-PERF-UC06-009** | Distributed lock no se libera tras fallo | 2 | 4 | 8 | TTL automático + monitoring | SRE Lead |
| **RISK-PERF-UC06-010** | Cache de validaciones regulatorias queda obsoleto | 3 | 3 | 9 | TTL de 24h + invalidación manual | Integration Lead |
| **RISK-PERF-UC06-011** | Performance degradation por regulatory API latency | 4 | 4 | 16 | Caching + circuit breakers + fallbacks | Integration Lead |
| **RISK-PERF-UC06-012** | Secuencia UELN/código caso se agota | 2 | 5 | 10 | Monitoring + alerting + manual reset | DBA Lead |

---

## 29. Referencias Cruzadas

### 29.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `09_NFR_and_Performance_Targets.md` | SLAs y targets globales |
| `07_Sequence_Diagram.md` | Timings de mensajes |
| `08_Final_Class_Design.md` | Implementación de clases |
| `10_UC_Specific_Data_Model.md` | Queries, índices, append-only tables |
| `11_UC_Specific_Security_Threats.md` | Impacto de controles de seguridad |
| `03_Activity_Diagram.md` | Flujos con tiempos estimados |
| `05_State_Machine_Diagram.md` | Estados con durations |
| `13_Test_Strategy_and_Acceptance.md` | Tests de performance |

### 29.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `09_Cryptographic_Standards.md` | Benchmarks de PQC, LTV, ZKP |
| `10_Privacy_Framework.md` | Privacidad de datos DNA |
| `Observability_Strategy.md` | Monitoreo y alertas |
| `Disaster_Recovery_Plan.md` | RTO/RPO |
| `FinOps_and_CCoud_Cost_Model.md` | Costos de infraestructura |
| `Compliance_Framework.md` | Marco regulatorio (ISO 11784/11785, UELN, SENASA, Ley 14.346) |

### 29.3. Estándares y Herramientas Externas

| Estándar/Herramienta | Organización | URL | Aplicación |
|----------------------|--------------|-----|------------|
| **ISO 25010** | ISO | https://www.iso.org/standard/35733.html | Performance efficiency |
| **SPEC** | SPEC | https://www.spec.org/ | Benchmarking standards |
| **TPC** | TPC | https://www.tpc.org/ | Database benchmarks |
| **k6** | Grafana | https://k6.io/ | Load testing |
| **pgbench** | PostgreSQL | https://www.postgresql.org/docs/15/pgbench.html | DB benchmarking |
| **redis-benchmark** | Redis | https://redis.io/docs/management/optimization/benchmarks/ | Cache benchmarking |
| **OpenTelemetry** | CNCF | https://opentelemetry.io/ | Observability |
| **Prometheus** | CNCF | https://prometheus.io/ | Metrics collection |
| **Grafana** | Grafana Labs | https://grafana.com/ | Dashboards + alerting |
| **ZKP Benchmark Suite** | Varios | — | ZKP benchmarking |
| **Circuit Breaker Monitor** | Varios | — | Circuit breaker monitoring |
| **ISO 11784/11785** | ISO | https://www.iso.org/standard/16416.html | Microchips de animales |
| **UELN** | WAHO | https://www.waho.org/ | Número de vida universal |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Identificación equina |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **W3C DID Core** | W3C | https://www.w3.org/TR/did-core/ | Identidad descentralizada |
| **RFC 3126** | IETF | https://tools.ietf.org/html/rfc3126 | Long-Term Validation |
| **RFC 3161** | IETF | https://tools.ietf.org/html/rfc3161 | Timestamps |
| **GDPR Art. 9** | UE | https://gdpr.eu/article-9 | Special categories of data (DNA) |

### 29.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **Load Testing** | k6, Artillery, JMeter, Locust, Gatling | Performance testing |
| **Database Benchmarking** | pgbench, sysbench | DB performance testing |
| **Cache Benchmarking** | redis-benchmark, memtier_benchmark | Cache performance testing |
| **Event Streaming** | kafka-producer-perf-test, kafka-consumer-perf-test | Kafka performance testing |
| **Observability** | OpenTelemetry, Prometheus, Grafana, Datadog, New Relic | Performance monitoring |
| **ZKP Benchmarking** | circombench, snarkjs-bench | ZKP performance testing |
| **Circuit Breaker Monitoring** | Resilience4j Dashboard, Custom scripts | Circuit breaker monitoring |
| **Documentation** | Markdown, Git | Versionado |

---

## 30. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-22 | Gastón Ruiz | Creación inicial de benchmarks de performance con arquitectura de referencia, benchmarks por componente (25+), benchmarks por operación CRUD+Genealogía+Cert+DNA (6), benchmarks específicos (optimistic locking, circuit breakers, stud book validation, DNA verification, certificate emission, fallbacks, ZKP, encryption, consent validation, secuencias únicas, jobs de reintento, append-only), 4 tipos de pruebas (load, stress, spike, endurance), 27 optimizaciones, monitoreo y alertas, 10 ADRs y 12 riesgos |

---

## 31. Anexos

- **Anexo A:** k6 Load Testing Scripts (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/load-tests-uc06/`)
- **Anexo B:** pgbench Configuration (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/pgbench-config-uc06.sql`)
- **Anexo C:** Redis Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/redis-benchmark-results-uc06.csv`)
- **Anexo D:** Kafka Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/kafka-benchmark-results-uc06.csv`)
- **Anexo E:** PQC Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/pqc-benchmark-results-uc06.csv`)
- **Anexo F:** ZKP Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/zkp-benchmark-results-uc06.csv`)
- **Anexo G:** AES-256-GCM Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/aes-benchmark-results-uc06.csv`)
- **Anexo H:** Circuit Breaker Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/circuit-breaker-benchmark-results-uc06.csv`)
- **Anexo I:** Consent Validation Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/consent-validation-benchmark-results-uc06.csv`)
- **Anexo J:** Sequence Generation Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/sequence-benchmark-results-uc06.csv`)
- **Anexo K:** Job Scheduler Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/job-scheduler-benchmark-results-uc06.csv`)
- **Anexo L:** Append-Only Table Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/append-only-benchmark-results-uc06.csv`)
- **Anexo M:** Optimistic Locking Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/optimistic-locking-benchmark-results-uc06.csv`)
- **Anexo N:** Grafana Dashboard Templates (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/grafana-dashboards-uc06/`)
- **Anexo O:** Prometheus Alert Rules (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/prometheus-alerts-uc06.yml`)
- **Anexo P:** OpenTelemetry Configuration (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/otel-config-uc06.yml`)
- **Anexo Q:** PostgreSQL Configuration (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/postgresql-uc06.conf`)
- **Anexo R:** Redis Configuration (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/redis-uc06.conf`)
- **Anexo S:** Kafka Configuration (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/kafka-uc06.properties`)
- **Anexo T:** ISO 25010 Performance Efficiency Standard
- **Anexo U:** k6 Documentation (`https://k6.io/docs/`)
- **Anexo V:** OpenTelemetry Specification (`https://opentelemetry.io/docs/`)
- **Anexo W:** ISO 11784/11785 - Microchips de Animales
- **Anexo X:** UELN Standard (WAHO)
- **Anexo Y:** SENASA Resolución 211/2019 - Identificación Equina
- **Anexo Z:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo AA:** W3C DID Core Specification
- **Anexo AB:** RFC 3126 - Long-Term Validation
- **Anexo AC:** RFC 3161 - Timestamps
- **Anexo AD:** GDPR Art. 9 - Special Categories of Data
- **Anexo AE:** Lista de Stud Books Oficiales
- **Anexo AF:** Lista de Laboratorios DNA Certificados
- **Anexo AG:** ZKP Implementation Guide
- **Anexo AH:** AES-256-GCM Implementation Guide
- **Anexo AI:** PQC Implementation Guide
- **Anexo AJ:** Circuit Breaker Configuration Guide
- **Anexo AK:** Consent Validation Implementation Guide
- **Anexo AL:** Sequence Generation Implementation Guide
- **Anexo AM:** Job Scheduler Implementation Guide

---

<div align="center">
<i>馬 — "Caballo" — Performance optimizada como pilar del sistema de registro genealógico en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-06 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>⚡ Este documento contiene los benchmarks de performance específicos del UC UMA-06. Acceso obligatorio para SREs, Performance Engineers, Architects, Legal Counsel, Compliance Officers, DPOs y auditores.</i>
</div>