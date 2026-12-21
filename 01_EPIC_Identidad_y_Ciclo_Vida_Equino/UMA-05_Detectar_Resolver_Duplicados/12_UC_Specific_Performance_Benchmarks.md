# 12_UC_Specific_Performance_Benchmarks — Benchmarks de Performance Específicos del UC UMA-05: Detectar y Resolver Duplicados

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-05 — Detectar y Resolver Duplicados  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-16  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Benchmarks de Performance — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por SREs, Performance Engineers, Architects, ML Engineers, Ethics Board, QA Leads y auditores de SLA regulatorio y ético  
> **Estándar de Referencia:** ISO 25010 (Performance Efficiency), SPEC, TPC, OWASP MASVS Performance, Load Testing Best Practices, IEEE 7010, NIST AI RMF, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodología de Benchmarking](#2-metodología-de-benchmarking)
- [3. Arquitectura de Referencia para Benchmarks](#3-arquitectura-de-referencia-para-benchmarks)
- [4. Benchmarks por Componente](#4-benchmarks-por-componente)
- [5. Benchmarks por Operación CRUD+ML](#5-benchmarks-por-operación-crudml)
- [6. Benchmarks de Optimistic Locking](#6-benchmarks-de-optimistic-locking)
- [7. Benchmarks de Circuit Breakers](#7-benchmarks-de-circuit-breakers)
- [8. Benchmarks de ML Inference (GPU)](#8-benchmarks-de-ml-inference-gpu)
- [9. Benchmarks de Feedback Loop](#9-benchmarks-de-feedback-loop)
- [10. Benchmarks de Ethics Audit](#10-benchmarks-de-ethics-audit)
- [11. Benchmarks de Append-Only Tables](#11-benchmarks-de-append-only-tables)
- [12. Benchmarks de Fallback Regulatorio](#12-benchmarks-de-fallback-regulatorio)
- [13. Benchmarks Criptográficos (ZKP + PQC + LTV)](#13-benchmarks-criptográficos-zkp--pqc--ltv)
- [14. Benchmarks de Differential Privacy](#14-benchmarks-de-differential-privacy)
- [15. Benchmarks de Base de Datos](#15-benchmarks-de-base-de-datos)
- [16. Benchmarks de Cache (Redis)](#16-benchmarks-de-cache-redis)
- [17. Benchmarks de Event Streaming (Kafka)](#17-benchmarks-de-event-streaming-kafka)
- [18. Benchmarks de Integraciones Externas](#18-benchmarks-de-integraciones-externas)
- [19. Pruebas de Carga (Load Testing)](#19-pruebas-de-carga-load-testing)
- [20. Pruebas de Estrés (Stress Testing)](#20-pruebas-de-estrés-stress-testing)
- [21. Pruebas de Spike (Spike Testing)](#21-pruebas-de-spike-spike-testing)
- [22. Pruebas de Resistencia (Endurance Testing)](#22-pruebas-de-resistencia-endurance-testing)
- [23. Optimizaciones de Performance](#23-optimizaciones-de-performance)
- [24. Monitoreo y Alertas](#24-monitoreo-y-alertas)
- [25. ADRs de Performance](#25-adrs-de-performance)
- [26. Riesgos Específicos de Performance](#26-riesgos-específicos-de-performance)
- [27. Referencias Cruzadas](#27-referencias-cruzadas)
- [28. Historial de Cambios](#28-historial-de-cambios)
- [29. Anexos](#29-anexos)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **UC-Specific Performance Benchmarks** define los **targets de performance medibles** y las **estrategias de testing** para el caso de uso **UMA-05: Detectar y Resolver Duplicados**. A diferencia de UC04 (operaciones CRUD continuas), UC05 implica **operaciones de detección y resolución** con particularidades críticas de performance:

1. **6 operaciones CRUD+ML** (detectar, revisar, merge, desambiguar, feedback, auditar)
2. **ML inference con GPU** para cálculo de similitud
3. **Feedback loop** para mejora continua del ML Model
4. **Ethics audit** con supervisión del Ethics Board
5. **Revisión humana obligatoria** con KYC validado
6. **Zero-Knowledge Proofs (ZKP)** para features ML
7. **Differential Privacy** para training dataset
8. **Optimistic locking** con campo `version` para prevenir race conditions
9. **Circuit breakers** con estado en Redis para ML Model y APIs regulatorias
10. **Append-only writes** en `audit_entries` y `ml_metrics`
11. **Soft delete** en lugar de hard delete para preservación del audit trail
12. **Fallback graceful** a reglas heurísticas cuando ML falla
13. **Integración con UMA-05** para detección de duplicados fuzzy
14. **7 estados del ML Model** (Entrenando → Obsoleto)
15. **Cumplimiento de estándares** IEEE 7010, NIST AI RMF, ISO 11784/11785, UELN, SENASA Res. 211/2019

### 1.2. Propósito

1. **Definir benchmarks cuantitativos** para cada operación CRUD+ML y componente
2. **Establecer metodologías de testing** reproducibles y automatizables
3. **Identificar bottlenecks** potenciales específicos de UC05 (ML inference, ZKP, differential privacy, ethics audit)
4. **Validar SLAs** con pruebas de carga, estrés, spike y endurance
5. **Optimizar performance** con técnicas específicas (caching, batching, async, circuit breakers)
6. **Monitorear en producción** con métricas y alertas proactivas
7. **Documentar decisiones arquitectónicas** que impactan performance (ADRs)
8. **Gestionar riesgos** de performance con planes de contingencia
9. **Garantizar compliance regulatorio y ético** sin sacrificar performance

### 1.3. Diferencias Clave con UC04

| Aspecto | UMA-04 (Gestión IDs) | UMA-05 (Detección Duplicados) |
|---------|---------------------|------------------------------|
| **Operaciones** | 6 CRUD | **6 CRUD+ML** (detectar, revisar, merge, desambiguar, feedback, auditar) |
| **ML Integration** | Opcional | **Core** (inference, training, feedback loop) |
| **Ethics Oversight** | No | **Sí** (auditoría semestral) |
| **ZKP** | No | **Sí** (features ML) |
| **Differential Privacy** | No | **Sí** (training dataset) |
| **Circuit Breakers** | 3 (SENASA/Stud Book/FEI) | **5** (+ ML Model + GPU) |
| **GPU Dependency** | No | **Sí** (ML inference) |
| **Feedback Loop** | No | **Sí** (revisores → ML training) |
| **Latencia p95 target** | < 2500ms (vinculación) | **< 3000ms** (detección completa con ML) |

### 1.4. Alcance

Este documento cubre:

- ✅ **Benchmarks por componente** (20+ componentes: API, Services, ML, Ethics, DB, Cache, Queue, External, Crypto)
- ✅ **Benchmarks por operación CRUD+ML** (6 operaciones: detectar, revisar, merge, desambiguar, feedback, auditar)
- ✅ **Benchmarks específicos** de optimistic locking, circuit breakers, ML inference, feedback loop, ethics audit, append-only, fallback regulatorio, ZKP, differential privacy
- ✅ **4 tipos de pruebas** (Load, Stress, Spike, Endurance)
- ✅ **Benchmarks específicos** para PostgreSQL, Redis, Kafka, GPU Cluster
- ✅ **Benchmarks criptográficos** para ZKP, PQC (ML-DSA-65, Ed25519, SHA-512), LTV
- ✅ **Benchmarks de integraciones** externas (SENASA, Stud Book, FEI, ML Model Service, Ethics Board API)
- ✅ **Estrategias de optimización** con impacto cuantificado
- ✅ **Monitoreo y alertas** con thresholds específicos
- ✅ **10 ADRs de performance** con justificación técnica
- ✅ **12 riesgos específicos** con mitigaciones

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
| **PB10** | **Resource Usage** | CPU, memory, I/O, network, GPU | System metrics durante tests |
| **PB11** | **CRUD+ML-Aware** | Benchmarks específicos por operación CRUD+ML | 6 operaciones benchmarked |
| **PB12** | **ML-Aware** | Benchmarks específicos de ML lifecycle | Inference, training, feedback |
| **PB13** | **Ethics-Aware** | Benchmarks de supervisión ética | Audit, approval, transparency |
| **PB14** | **Crypto-Aware** | Benchmarks de operaciones criptográficas | ZKP, PQC, LTV |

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
| **MLPerf** | Benchmarking de ML | Estándar de industria, reproducibilidad | Requiere expertise ML |
| **NVIDIA Deep Learning Benchmarks** | Benchmarking de GPU | Nativo para GPUs NVIDIA | Solo NVIDIA |
| **ZKP Benchmark Suite** | Benchmarking de ZKP | Nativo para zk-SNARKs | Solo ZKP |
| **Circuit Breaker Monitor** | Performance de circuit breakers | Monitoreo de estado | Requiere instrumentación |

### 2.3. Ambiente de Benchmarking

**Especificaciones del ambiente de testing:**

| Componente | Especificación | Justificación |
|------------|----------------|---------------|
| **API Servers** | 3x m5.xlarge (4 vCPU, 16GB RAM) | Production-like, HA |
| **PostgreSQL** | 1x r5.2xlarge (8 vCPU, 64GB RAM) | Production primary |
| **PostgreSQL Read Replica** | 1x r5.xlarge (4 vCPU, 32GB RAM) | Read scaling |
| **Redis** | 1x r5.large (2 vCPU, 16GB RAM) | Cache + circuit breakers + locks |
| **Kafka** | 3x m5.xlarge (4 vCPU, 16GB RAM) | Event streaming HA |
| **ML Model Service** | 1x p3.2xlarge (8 vCPU, 61GB RAM, 1x V100 GPU) | ML inference con GPU |
| **ML Training Service** | 1x p3.8xlarge (32 vCPU, 244GB RAM, 4x V100 GPU) | ML training con GPUs |
| **Ethics Oversight** | 1x m5.large (2 vCPU, 8GB RAM) | Ethics audit |
| **Job Scheduler** | 1x m5.large (2 vCPU, 8GB RAM) | Reasignación + thresholds |
| **Load Generators** | 5x c5.2xlarge (8 vCPU, 16GB RAM) | Distributed load |
| **Network** | 10 Gbps entre componentes | No network bottleneck |
| **Region** | us-east-1 (primary) + eu-west-1 (secondary) | Multi-region |

**Configuración de software:**

| Software | Versión | Configuración |
|----------|---------|---------------|
| **Node.js** | 20.x | Cluster mode, 4 workers per instance |
| **Python** | 3.11 | Con CUDA 12.x para ML |
| **PostgreSQL** | 15.4 | max_connections=200, shared_buffers=16GB, work_mem=256MB |
| **Redis** | 7.2 | maxmemory=12GB, maxmemory-policy=allkeys-lru |
| **Kafka** | 3.5.1 | 3 brokers, replication_factor=3, min.insync.replicas=2 |
| **TensorFlow** | 2.15 | Con GPU acceleration |
| **PyTorch** | 2.1 | Con CUDA 12.x |
| **k6** | 0.47.0 | Distributed mode, 5 instances |

---

## 3. Arquitectura de Referencia para Benchmarks

### 3.1. Diagrama de Arquitectura de Performance

```plantuml
@startuml UC05_Performance_Architecture
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Arquitectura de Referencia para Benchmarks — UC05 (疾風)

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
    rectangle "CRUD+ML Managers" as CRUD
    rectangle "ML Services" as MLServices
    rectangle "Ethics Oversight" as Ethics
}

package "🔐 Auth Layer" {
    rectangle "SHUGO IAM\n(OAuth 2.0 + OIDC)" as SHUGO
    rectangle "Redis Cache\n(Sessions + Tokens + CB State)" as RedisAuth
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

package "🤖 ML Layer" {
    rectangle "ML Model Service\n(p3.2xlarge GPU)" as MLService
    rectangle "ML Training Service\n(p3.8xlarge 4x GPU)" as MLTraining
    rectangle "GPU Cluster\n(4x V100)" as GPU
}

package "⏰ Scheduler Layer" {
    rectangle "Job Scheduler\n(m5.large)" as Scheduler
}

package "🔗 External Regulatory Services" {
    rectangle "SENASA API" as SENASA
    rectangle "Stud Book API" as StudBook
    rectangle "FEI API" as FEI
    rectangle "Ethics Board API" as EthicsAPI
}

LG1 --> Gateway : "20 req/s"
LG2 --> Gateway : "20 req/s"
LG3 --> Gateway : "20 req/s"
LG4 --> Gateway : "20 req/s"
LG5 --> Gateway : "20 req/s"

Gateway --> UMA1 : "Load balanced"
Gateway --> UMA2 : "Load balanced"
Gateway --> UMA3 : "Load balanced"

UMA1 --> CRUD : "CRUD+ML operations"
UMA1 --> MLServices : "ML inference"
UMA1 --> Ethics : "Ethics audit"
UMA1 --> SHUGO : "AuthN/AuthZ"
UMA1 --> RedisAuth : "Token cache + CB state"
UMA1 --> PGPrimary : "Write operations (ACID + Optimistic Locking)"
UMA1 --> PGReplica : "Read operations (audit trail)"
UMA1 --> RedisCache : "Data cache + circuit breakers"
UMA1 --> Kafka : "Publish events"
UMA1 --> SENASA : "Validate microchip"
UMA1 --> StudBook : "Validate UELN"
UMA1 --> FEI : "Validate FEI registry"
UMA1 --> MLService : "ML inference"
UMA1 --> EthicsAPI : "Ethics audit"

MLService --> GPU : "Compute inference"
MLTraining --> GPU : "Compute training"
Scheduler --> CRUD : "Batch reassignment + threshold adjustment"
Kafka --> KIZUSHI : "Seal events"
KIZUSHI --> S3 : "Store LTV archives"

note right of CRUD
  **CRUD+ML Managers:**
  - DuplicateDetectionCoordinator
  - RevisionCoordinator
  - MergeCoordinator
  - DesambiguacionCoordinator
  - FeedbackProcessor
  - EthicsAuditor
end note

note right of MLServices
  **ML Services:**
  - MLInferenceService
  - FeatureExtractor
  - SimilarityCalculator
  - MLDecisionMaker
  - MLTrainingService
  - MLMetricsMonitor
end note

note right of Ethics
  **Ethics Oversight:**
  - EthicsAuditor
  - Fairness testing
  - Transparency verification
  - Accountability checks
end note

note right of PGPrimary
  **CRUD+ML Operations:**
  - INSERT detecciones
  - UPDATE detecciones
  - Soft DELETE
  - Optimistic locking
  - Append-only audit
end note

note right of MLService
  **ML Inference:**
  - GPU-accelerated
  - Circuit breaker
  - Fallback graceful
  - Differential privacy
end note

@enduml
```

### 3.2. Flujos de Datos Críticos para Performance

| Flujo | Componentes Involucrados | Latencia Target | Bottleneck Potencial |
|-------|--------------------------|-----------------|----------------------|
| **F01: Detección completa con ML** | Gateway → UMA → ML Service → GPU → PG → KIZUSHI → NOTIFY | < 3000ms p95 | GPU inference, ML Model Service |
| **F02: ML inference** | UMA → ML Service → GPU | < 300ms p95 | GPU compute |
| **F03: Revisión manual con KYC** | UMA → HITO → PG (UPDATE + audit) | < 1000ms p95 | HITO KYC validation |
| **F04: Merge atómico** | UMA → PG (transacción ACID) | < 2000ms p95 | Contention en optimistic locking |
| **F05: Desambiguación con feedback** | UMA → PG → ML Training | < 1500ms p95 | Feedback processing |
| **F06: Feedback loop processing** | UMA → ML Training → GPU | < 5000ms p95 | GPU training |
| **F07: Ethics audit** | UMA → Ethics API | < 2000ms p95 | Ethics Board API latency |
| **F08: ZKP generation** | UMA → ZKP Service | < 500ms p95 | ZKP computation |
| **F09: Differential privacy noise** | ML Training | < 100ms p95 | Noise injection |
| **F10: Circuit breaker state check** | UMA → Redis | < 5ms p95 | Redis latency |
| **F11: Optimistic lock check** | PG (SELECT version + UPDATE) | < 10ms p95 | DB latency |
| **F12: Append-only write** | PG (INSERT + trigger) | < 20ms p95 | Trigger overhead |
| **F13: Publicación de eventos** | UMA → Kafka | < 20ms p95 | Kafka producer latency |
| **F14: Sellado criptográfico** | UMA → KIZUSHI → S3 | < 500ms p95 | PQC signing + WORM storage |
| **F15: Notificaciones regulatorias** | UMA → SENASA + Stud Book + FEI + NOTIFY + Ethics | < 500ms p95 | External API latency |
| **F16: Cache hit regulatorio** | UMA → Redis | < 5ms p95 | Redis latency |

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
| **Request handling** | < 2500ms | 1500ms | 2200ms | 2500ms | 1,000 req/s | < 0.1% |
| **CRUD+ML logic execution** | < 2000ms | 1200ms | 1800ms | 2000ms | 1,200 req/s | < 0.1% |
| **Validation (input + business rules)** | < 50ms | 25ms | 45ms | 50ms | 5,000 req/s | < 0.01% |
| **Optimistic locking check** | < 10ms | 5ms | 8ms | 10ms | 10,000 ops/s | < 0.01% |
| **Event emission** | < 20ms | 10ms | 18ms | 20ms | 5,000 req/s | < 0.01% |
| **Response serialization** | < 5ms | 2ms | 4ms | 5ms | 20,000 req/s | < 0.01% |

### 4.3. ML Services

| Service | Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|---------|--------|-----|-----|-----|------------|------------|
| **MLInferenceService** | ML inference (GPU) | < 300ms | 150ms | 280ms | 300ms | 200 ops/s | < 1% |
| **MLInferenceService** | ML inference (CPU fallback) | < 3000ms | 1500ms | 2800ms | 3000ms | 20 ops/s | < 1% |
| **FeatureExtractor** | Feature extraction | < 50ms | 25ms | 45ms | 50ms | 2,000 ops/s | < 0.1% |
| **SimilarityCalculator** | Similarity calculation | < 300ms | 150ms | 280ms | 300ms | 200 ops/s | < 0.1% |
| **MLDecisionMaker** | ML decision making | < 100ms | 50ms | 90ms | 100ms | 1,000 ops/s | < 0.1% |
| **ConfidenceCalculator** | Confidence calculation | < 50ms | 25ms | 45ms | 50ms | 2,000 ops/s | < 0.01% |
| **ThresholdManager** | Threshold management | < 100ms | 50ms | 90ms | 100ms | 1,000 ops/s | < 0.1% |
| **HeuristicRulesService** | Heuristic fallback | < 100ms | 50ms | 90ms | 100ms | 1,000 ops/s | < 0.1% |
| **CircuitBreakerML** | Circuit breaker check | < 5ms | 2ms | 4ms | 5ms | 10,000 ops/s | < 0.01% |
| **MLTrainingService** | Model retraining (batch 100) | < 300000ms | 180000ms | 280000ms | 300000ms | 1 op/5min | < 5% |
| **MLMetricsMonitor** | Metrics monitoring | < 100ms | 50ms | 90ms | 100ms | 1,000 ops/s | < 0.1% |

### 4.4. Ethics Oversight

| Service | Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|---------|--------|-----|-----|-----|------------|------------|
| **EthicsAuditor** | Ethics audit | < 2000ms | 1000ms | 1800ms | 2000ms | 100 ops/s | < 1% |
| **EthicsAuditor** | Fairness verification | < 500ms | 250ms | 450ms | 500ms | 200 ops/s | < 0.5% |
| **EthicsAuditor** | Transparency verification | < 300ms | 150ms | 280ms | 300ms | 300 ops/s | < 0.5% |
| **EthicsAuditor** | Accountability verification | < 300ms | 150ms | 280ms | 300ms | 300 ops/s | < 0.5% |
| **EthicsAuditor** | Approval request | < 1000ms | 500ms | 900ms | 1000ms | 100 ops/s | < 1% |

### 4.5. CRUD+ML Managers

| Manager | Métrica | Target | p50 | p95 | p99 | Throughput |
|---------|---------|--------|-----|-----|-----|------------|
| **DuplicateDetectionCoordinator** | Detección completa | < 3000ms | 1500ms | 2500ms | 3000ms | 300 ops/s |
| **RevisionCoordinator** | Revisión manual | < 1000ms | 500ms | 900ms | 1000ms | 500 ops/s |
| **MergeCoordinator** | Merge atómico | < 2000ms | 1000ms | 1800ms | 2000ms | 200 ops/s |
| **DesambiguacionCoordinator** | Desambiguación | < 1500ms | 750ms | 1300ms | 1500ms | 300 ops/s |
| **FeedbackProcessor** | Feedback processing | < 500ms | 250ms | 450ms | 500ms | 500 ops/s |
| **RevisionQueueManager** | Queue management | < 200ms | 100ms | 180ms | 200ms | 1,000 ops/s |
| **KYCValidator** | KYC validation | < 100ms | 50ms | 90ms | 100ms | 1,000 ops/s |

### 4.6. Regulatory Services (SENASA, Stud Book, FEI)

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **SENASA validation** | < 2000ms | 1000ms | 1800ms | 2000ms | 100 req/s | < 1% |
| **Stud Book validation** | < 2000ms | 1200ms | 1800ms | 2000ms | 100 req/s | < 1% |
| **FEI validation** | < 2000ms | 1000ms | 1800ms | 2000ms | 100 req/s | < 1% |
| **Parallel validation (3 APIs)** | < 2000ms | 1500ms | 1800ms | 2000ms | 100 req/s | < 1% |
| **Circuit breaker activation** | < 100ms | 50ms | 90ms | 100ms | 1,000 req/s | < 0.1% |
| **Circuit breaker state check (Redis)** | < 5ms | 2ms | 4ms | 5ms | 10,000 req/s | < 0.01% |
| **Fallback to local validation** | < 50ms | 25ms | 45ms | 50ms | 2,000 req/s | < 0.1% |
| **Regulatory cache hit** | < 5ms | 2ms | 4ms | 5ms | 10,000 req/s | < 0.01% |
| **Regulatory cache miss** | < 2000ms | 1000ms | 1800ms | 2000ms | 100 req/s | < 1% |

### 4.7. SHUGO IAM (Authentication + Authorization)

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Token introspection** | < 10ms | 5ms | 8ms | 10ms | 10,000 req/s | < 0.01% |
| **Policy evaluation (OPA)** | < 30ms | 15ms | 25ms | 30ms | 3,000 req/s | < 0.01% |
| **ReBAC check (KIZUNA)** | < 50ms | 25ms | 45ms | 50ms | 2,000 req/s | < 0.01% |
| **KYC validation (HITO)** | < 100ms | 50ms | 90ms | 100ms | 1,000 req/s | < 0.01% |
| **Total auth latency** | < 100ms | 50ms | 90ms | 100ms | 1,000 req/s | < 0.01% |

### 4.8. PostgreSQL (Primary + Replica)

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Simple SELECT (by PK)** | < 5ms | 2ms | 4ms | 5ms | 5,000 qps | < 0.01% |
| **Complex SELECT (audit trail con filtros)** | < 100ms | 50ms | 90ms | 100ms | 500 qps | < 0.01% |
| **INSERT (detección)** | < 10ms | 5ms | 8ms | 10ms | 2,000 qps | < 0.01% |
| **UPDATE (with optimistic locking)** | < 15ms | 8ms | 12ms | 15ms | 1,500 qps | < 0.01% |
| **Soft DELETE** | < 10ms | 5ms | 8ms | 10ms | 2,000 qps | < 0.01% |
| **Append-only INSERT (audit_entries)** | < 15ms | 8ms | 12ms | 15ms | 1,500 qps | < 0.01% |
| **Append-only INSERT (ml_metrics)** | < 15ms | 8ms | 12ms | 15ms | 1,500 qps | < 0.01% |
| **Optimistic lock conflict** | < 5ms | 2ms | 4ms | 5ms | 10,000 qps | < 0.01% |
| **State transition trigger** | < 2ms | 1ms | 2ms | 3ms | 5,000 tps | < 0.01% |
| **Batch INSERT (feedback loop)** | < 50ms | 25ms | 45ms | 50ms | 500 qps | < 0.01% |

### 4.9. Redis Cache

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
| **Revision queue operations** | < 5ms | 2ms | 4ms | 5ms | 10,000 ops/s | < 0.01% |
| **Feedback pending queue** | < 5ms | 2ms | 4ms | 5ms | 10,000 ops/s | < 0.01% |

### 4.10. Kafka (Event Streaming)

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Produce (single message)** | < 10ms | 5ms | 8ms | 10ms | 10,000 msg/s | < 0.01% |
| **Produce (batch, 100 messages)** | < 50ms | 25ms | 45ms | 50ms | 2,000 msg/s | < 0.01% |
| **Consume (single message)** | < 20ms | 10ms | 18ms | 20ms | 5,000 msg/s | < 0.01% |
| **End-to-end latency** | < 100ms | 50ms | 80ms | 100ms | 5,000 msg/s | < 0.01% |
| **Consumer lag** | < 1000 messages | 100 | 500 | 1000 | — | — |

### 4.11. KIZUSHI (PQC + LTV)

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **SHA-512 hash calculation** | < 5ms | 2ms | 4ms | 5ms | 10,000 ops/s | < 0.01% |
| **Ed25519 signature** | < 5ms | 2ms | 4ms | 5ms | 10,000 ops/s | < 0.01% |
| **ML-DSA-65 signature** | < 100ms | 50ms | 90ms | 100ms | 1,000 ops/s | < 0.01% |
| **TSA timestamp request** | < 50ms | 25ms | 45ms | 50ms | 2,000 ops/s | < 0.01% |
| **LTV Archive creation** | < 100ms | 50ms | 90ms | 100ms | 1,000 ops/s | < 0.01% |
| **S3 WORM storage** | < 200ms | 100ms | 180ms | 200ms | 500 ops/s | < 0.01% |
| **Total sealing latency** | < 500ms | 250ms | 450ms | 500ms | 500 ops/s | < 0.01% |

### 4.12. GPU Cluster (ML Inference)

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **GPU inference (V100)** | < 100ms | 50ms | 90ms | 100ms | 500 ops/s | < 0.1% |
| **GPU training (V100, batch 100)** | < 300000ms | 180000ms | 280000ms | 300000ms | 1 op/5min | < 5% |
| **GPU memory allocation** | < 50ms | 25ms | 45ms | 50ms | 1,000 ops/s | < 0.1% |
| **GPU utilization** | > 80% | 85% | 90% | 95% | — | — |
| **GPU temperature** | < 85°C | 70°C | 80°C | 85°C | — | — |

### 4.13. ZKP Service (Zero-Knowledge Proofs)

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **ZKP proof generation** | < 500ms | 250ms | 450ms | 500ms | 100 ops/s | < 0.1% |
| **ZKP proof verification** | < 50ms | 25ms | 45ms | 50ms | 1,000 ops/s | < 0.01% |
| **ZKP circuit compilation** | < 5000ms | 2500ms | 4500ms | 5000ms | 1 op/min | < 1% |

### 4.14. Differential Privacy Service

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Noise injection (DP-SGD)** | < 100ms | 50ms | 90ms | 100ms | 500 ops/s | < 0.1% |
| **Privacy budget accounting** | < 10ms | 5ms | 8ms | 10ms | 5,000 ops/s | < 0.01% |
| **Model anonymization** | < 1000ms | 500ms | 900ms | 1000ms | 50 ops/s | < 0.5% |

### 4.15. NOTIFY (Notifications)

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Notification to reviewer** | < 500ms | 250ms | 450ms | 500ms | 50 ops/s | < 0.5% |
| **Notification to coordinator** | < 500ms | 250ms | 450ms | 500ms | 50 ops/s | < 0.5% |
| **Notification to ML Engineer** | < 500ms | 250ms | 450ms | 500ms | 50 ops/s | < 0.5% |
| **Notification to Ethics Board** | < 500ms | 250ms | 450ms | 500ms | 50 ops/s | < 0.5% |
| **Total notification latency** | < 500ms | 250ms | 450ms | 500ms | 50 ops/s | < 0.5% |

### 4.16. OMOTE (Public Profile Update)

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Public profile update** | < 500ms | 250ms | 450ms | 500ms | 50 ops/s | < 0.5% |

---

## 5. Benchmarks por Operación CRUD+ML

### 5.1. Operación: Detección de Duplicados (POST /v1/duplicados/detectar)

**Descripción:** Detección completa de duplicados con ML inference, incluyendo validación regulatoria.

| Escenario | p50 | p95 | p99 | Throughput | Error Rate |
|-----------|-----|-----|-----|------------|------------|
| **Happy path (con ML GPU)** | 1500ms | 2500ms | 3000ms | 300 req/s | < 0.5% |
| **Con ML CPU fallback** | 3000ms | 5000ms | 6000ms | 100 req/s | < 1% |
| **Con heuristic rules fallback** | 500ms | 1000ms | 1500ms | 500 req/s | < 0.5% |
| **Con UMA-05 duplicate detection** | 1700ms | 2700ms | 3200ms | 280 req/s | < 0.5% |
| **Con fallback regulatorio (SENASA caído)** | 1000ms | 1800ms | 2200ms | 400 req/s | < 1% |
| **Con idempotency key (cache hit)** | 100ms | 200ms | 300ms | 1,000 req/s | < 0.01% |
| **Con regulatory cache hit** | 800ms | 1500ms | 1800ms | 400 req/s | < 0.5% |
| **Con ZKP para features ML** | 2000ms | 3000ms | 3500ms | 250 req/s | < 0.5% |

**Breakdown de latencia (Happy Path con ML GPU):**

| Fase | Duración p50 | Duración p95 | % del Total |
|------|--------------|--------------|-------------|
| **Autenticación (SHUGO)** | 25ms | 42ms | 1.7% |
| **Autorización (SHUGO)** | 25ms | 42ms | 1.7% |
| **Validación de propietario (HITO)** | 50ms | 90ms | 3.3% |
| **Validación de equino** | 20ms | 25ms | 1.3% |
| **Verificación de circuit breaker** | 5ms | 8ms | 0.3% |
| **Extracción de features** | 25ms | 45ms | 1.7% |
| **Validación regulatoria (paralelo)** | 1500ms | 1800ms | 100% (max) |
| **ML inference (GPU)** | 150ms | 280ms | 10% |
| **Cálculo de score** | 150ms | 280ms | 10% |
| **Cálculo de confianza** | 25ms | 45ms | 1.7% |
| **Carga de thresholds** | 50ms | 90ms | 3.3% |
| **Decisión ML** | 50ms | 90ms | 3.3% |
| **Clasificación de duplicado** | 5ms | 8ms | 0.3% |
| **Persistencia en BD** | 60ms | 75ms | 4.0% |
| **Emisión de eventos (Kafka)** | 10ms | 15ms | 0.7% |
| **Sellado criptográfico (KIZUSHI)** | 300ms | 450ms | 20% |
| **Notificaciones a stakeholders** | 300ms | 450ms | 20% |
| **ZKP generation (si aplica)** | 250ms | 450ms | 17% |
| **Construcción de response** | 5ms | 10ms | 0.3% |
| **TOTAL** | **1500ms** | **2500ms** | **100%** |

### 5.2. Operación: Revisión Manual (POST /v1/duplicados/detecciones/{id}/resolver)

| Escenario | p50 | p95 | p99 | Throughput | Error Rate |
|-----------|-----|-----|-----|------------|------------|
| **Revisión simple (1 decisión)** | 500ms | 900ms | 1000ms | 500 req/s | < 0.1% |
| **Revisión con KYC validation** | 600ms | 1000ms | 1200ms | 450 req/s | < 0.1% |
| **Revisión con justificación larga (500 chars)** | 550ms | 950ms | 1100ms | 480 req/s | < 0.1% |
| **Revisión con PQC signature** | 700ms | 1100ms | 1300ms | 400 req/s | < 0.1% |

### 5.3. Operación: Merge Atómico (POST /v1/duplicados/merge)

| Escenario | p50 | p95 | p99 | Throughput | Error Rate |
|-----------|-----|-----|-----|------------|------------|
| **Merge completo (happy path)** | 1000ms | 1800ms | 2000ms | 200 req/s | < 0.1% |
| **Merge con preservación de historial** | 1200ms | 2000ms | 2300ms | 180 req/s | < 0.1% |
| **Merge con actualización de referencias** | 1500ms | 2300ms | 2700ms | 150 req/s | < 0.1% |
| **Merge con optimistic locking conflict** | 2000ms | 3000ms | 3500ms | 100 req/s | < 5% |
| **Merge con retry after conflict** | 2500ms | 3800ms | 4500ms | 80 req/s | < 1% |

### 5.4. Operación: Desambiguación (POST /v1/duplicados/desambiguar)

| Escenario | p50 | p95 | p99 | Throughput | Error Rate |
|-----------|-----|-----|-----|------------|------------|
| **Desambiguación simple** | 750ms | 1300ms | 1500ms | 300 req/s | < 0.1% |
| **Desambiguación con feedback al ML** | 1000ms | 1600ms | 1800ms | 250 req/s | < 0.1% |
| **Desambiguación con justificación larga** | 850ms | 1400ms | 1600ms | 280 req/s | < 0.1% |
| **Desambiguación con PQC signature** | 1100ms | 1700ms | 2000ms | 220 req/s | < 0.1% |

### 5.5. Operación: Feedback Loop (POST /v1/duplicados/feedback)

| Escenario | p50 | p95 | p99 | Throughput | Error Rate |
|-----------|-----|-----|-----|------------|------------|
| **Feedback simple** | 250ms | 450ms | 500ms | 500 req/s | < 0.1% |
| **Feedback con validación de consistencia** | 350ms | 550ms | 650ms | 400 req/s | < 0.1% |
| **Feedback con detección de anomalías** | 500ms | 800ms | 1000ms | 300 req/s | < 0.5% |
| **Feedback con verificación de consenso** | 600ms | 900ms | 1100ms | 280 req/s | < 0.5% |
| **Feedback con actualización de dataset** | 1000ms | 1500ms | 1800ms | 200 req/s | < 0.5% |

### 5.6. Operación: Ethics Audit (POST /v1/ethics/audit/{id})

| Escenario | p50 | p95 | p99 | Throughput | Error Rate |
|-----------|-----|-----|-----|------------|------------|
| **Auditoría completa** | 1000ms | 1800ms | 2000ms | 100 req/s | < 1% |
| **Auditoría con fairness verification** | 1200ms | 2000ms | 2300ms | 90 req/s | < 1% |
| **Auditoría con transparency verification** | 1100ms | 1900ms | 2200ms | 95 req/s | < 1% |
| **Auditoría con accountability verification** | 1100ms | 1900ms | 2200ms | 95 req/s | < 1% |
| **Auditoría con aprobación de Ethics Board** | 1500ms | 2500ms | 3000ms | 70 req/s | < 1% |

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

**Mitigación:** Rate limiting por detección (máx 2 requests simultáneos) + distributed lock opcional.

### 6.3. Optimizaciones de Optimistic Locking

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Indexed version field** | -50% check time | B-Tree index on `version` column |
| **Atomic UPDATE with WHERE** | -30% conflict rate | Single atomic operation |
| **Exponential backoff on retry** | -60% contention | 100ms, 200ms, 400ms, 800ms |
| **Rate limiting per detección** | -80% conflicts | Max 2 concurrent requests per ID |
| **Distributed lock (Redis)** | -95% conflicts | Optional for high-contention scenarios |

---

## 7. Benchmarks de Circuit Breakers

### 7.1. Operaciones de Circuit Breaker

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **State check (Redis GET)** | < 5ms | 2ms | 4ms | 5ms | 10,000 ops/s | < 0.01% |
| **State update (Redis SET)** | < 5ms | 2ms | 4ms | 5ms | 10,000 ops/s | < 0.01% |
| **Failure counter increment** | < 2ms | 1ms | 2ms | 3ms | 20,000 ops/s | < 0.01% |
| **Circuit breaker activation** | < 10ms | 5ms | 8ms | 10ms | 1,000 ops/s | < 0.1% |
| **Circuit breaker reset** | < 10ms | 5ms | 8ms | 10ms | 1,000 ops/s | < 0.1% |
| **Fallback execution** | < 50ms | 25ms | 45ms | 50ms | 2,000 ops/s | < 0.1% |

### 7.2. Estados del Circuit Breaker

| Estado | Duración | Impacto en Latencia | Throughput |
|--------|----------|---------------------|------------|
| **CLOSED (normal)** | — | Latencia normal del API | Throughput normal |
| **OPEN (tras 5 fallos)** | 30s | +0ms (fallback inmediato) | +100% (no espera API) |
| **HALF_OPEN (prueba)** | 60s | Latencia normal del API | Throughput normal |

### 7.3. Optimizaciones de Circuit Breaker

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Redis state caching** | -80% state check latency | Local cache with 1s TTL |
| **Batch failure counting** | -50% Redis writes | Count failures in memory, flush every 5s |
| **Async state updates** | No bloquea request | Fire-and-forget Redis updates |
| **Circuit breaker per endpoint** | Mejor granularidad | Separate breakers for ML/SENASA/StudBook/FEI |
| **Health check probing** | Detección temprana | Periodic health checks to external APIs |

---

## 8. Benchmarks de ML Inference (GPU)

### 8.1. Operaciones de ML Inference

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **GPU inference (V100, batch 1)** | < 100ms | 50ms | 90ms | 100ms | 500 ops/s | < 0.1% |
| **GPU inference (V100, batch 10)** | < 300ms | 150ms | 280ms | 300ms | 200 ops/s | < 0.1% |
| **GPU inference (V100, batch 100)** | < 1000ms | 500ms | 900ms | 1000ms | 50 ops/s | < 0.1% |
| **CPU inference (fallback)** | < 3000ms | 1500ms | 2800ms | 3000ms | 20 ops/s | < 1% |
| **Model loading** | < 5000ms | 2500ms | 4500ms | 5000ms | 1 op/min | < 1% |
| **Feature preprocessing** | < 50ms | 25ms | 45ms | 50ms | 1,000 ops/s | < 0.1% |
| **Postprocessing** | < 20ms | 10ms | 18ms | 20ms | 2,000 ops/s | < 0.01% |

### 8.2. GPU Utilization

| Métrica | Target | p50 | p95 | p99 |
|---------|--------|-----|-----|-----|
| **GPU utilization** | > 80% | 85% | 90% | 95% |
| **GPU memory usage** | < 80% | 60% | 75% | 80% |
| **GPU temperature** | < 85°C | 70°C | 80°C | 85°C |
| **GPU power consumption** | < 300W | 200W | 280W | 300W |

### 8.3. Optimizaciones de ML Inference

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Batch processing** | -70% latency per item | Process multiple items in single GPU call |
| **Model caching** | -90% model loading time | Keep model in GPU memory |
| **Feature caching** | -80% preprocessing time | Cache preprocessed features in Redis |
| **Quantization** | -50% inference time | INT8 quantization for inference |
| **TensorRT optimization** | -60% inference time | NVIDIA TensorRT for V100 |
| **Multi-GPU inference** | -50% latency | Distribute across 4 V100 GPUs |
| **Async inference** | No bloquea request | Fire-and-forget GPU calls |

---

## 9. Benchmarks de Feedback Loop

### 9.1. Operaciones de Feedback Loop

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Feedback validation** | < 50ms | 25ms | 45ms | 50ms | 1,000 ops/s | < 0.1% |
| **Consistency check** | < 100ms | 50ms | 90ms | 100ms | 500 ops/s | < 0.1% |
| **Anomaly detection** | < 200ms | 100ms | 180ms | 200ms | 300 ops/s | < 0.5% |
| **Consensus verification** | < 300ms | 150ms | 280ms | 300ms | 200 ops/s | < 0.5% |
| **Dataset update** | < 500ms | 250ms | 450ms | 500ms | 100 ops/s | < 0.5% |
| **Retraining trigger** | < 100ms | 50ms | 90ms | 100ms | 500 ops/s | < 0.1% |
| **Total feedback processing** | < 1000ms | 500ms | 900ms | 1000ms | 100 ops/s | < 0.5% |

### 9.2. Escalabilidad de Feedback Loop

| Batch Size | Concurrent Workers | Total Time | Throughput | Resource Usage |
|------------|-------------------|------------|------------|----------------|
| **50 feedbacks** | 10 | 5s | 10 feedbacks/s | CPU: 30%, Memory: 2GB |
| **100 feedbacks** | 10 | 10s | 10 feedbacks/s | CPU: 40%, Memory: 3GB |
| **500 feedbacks** | 20 | 50s | 10 feedbacks/s | CPU: 60%, Memory: 6GB |
| **1000 feedbacks** | 20 | 100s | 10 feedbacks/s | CPU: 70%, Memory: 8GB |
| **5000 feedbacks** | 50 | 500s | 10 feedbacks/s | CPU: 90%, Memory: 16GB |

### 9.3. Optimizaciones de Feedback Loop

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Parallel processing** | -70% total time | Promise.all with max concurrency |
| **Feedback caching** | -50% validation time | Cache validated feedbacks in Redis |
| **Batch dataset updates** | -60% DB latency | Multi-row UPDATE statements |
| **Async retraining** | No bloquea feedback | Background job for retraining |
| **Distributed workers** | -80% total time | Multiple feedback processors |
| **Progressive batch size** | -30% memory usage | Start small, scale up |

---

## 10. Benchmarks de Ethics Audit

### 10.1. Operaciones de Ethics Audit

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Fairness verification** | < 500ms | 250ms | 450ms | 500ms | 200 ops/s | < 0.5% |
| **Transparency verification** | < 300ms | 150ms | 280ms | 300ms | 300 ops/s | < 0.5% |
| **Accountability verification** | < 300ms | 150ms | 280ms | 300ms | 300 ops/s | < 0.5% |
| **Audit report generation** | < 1000ms | 500ms | 900ms | 1000ms | 100 ops/s | < 1% |
| **Ethics Board API call** | < 2000ms | 1000ms | 1800ms | 2000ms | 50 ops/s | < 1% |
| **Total audit latency** | < 2000ms | 1000ms | 1800ms | 2000ms | 50 ops/s | < 1% |

### 10.2. Ethics Board Approval Latency

| Fase | Latencia Esperada |
|------|-------------------|
| **Solicitud de aprobación** | < 100ms |
| **Notificación a miembros** | < 500ms |
| **Revisión por miembros** | 1-7 días (humano) |
| **Aprobación multi-signature** | < 1000ms |
| **Notificación de aprobación** | < 500ms |
| **Total end-to-end** | 1-7 días |

### 10.3. Optimizaciones de Ethics Audit

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Parallel verification** | -60% audit time | Verify fairness/transparency/accountability in parallel |
| **Audit caching** | -80% repeated audits | Cache audit results for 24h |
| **Async Ethics Board notification** | No bloquea audit | Fire-and-forget notifications |
| **Batch audit reports** | -50% report generation | Generate multiple reports in batch |
| **Pre-computed metrics** | -70% verification time | Pre-compute fairness/transparency/accountability metrics |

---

## 11. Benchmarks de Append-Only Tables

### 11.1. Operaciones de Escritura Append-Only

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **INSERT audit_entries** | < 15ms | 8ms | 12ms | 15ms | 1,500 ops/s | < 0.01% |
| **INSERT ml_metrics** | < 15ms | 8ms | 12ms | 15ms | 1,500 ops/s | < 0.01% |
| **Trigger execution (append-only)** | < 2ms | 1ms | 2ms | 3ms | 5,000 ops/s | < 0.01% |
| **Batch INSERT (5 rows)** | < 50ms | 25ms | 45ms | 50ms | 500 ops/s | < 0.01% |
| **Batch INSERT (10 rows)** | < 80ms | 40ms | 70ms | 80ms | 300 ops/s | < 0.01% |
| **Total append-only writes** | < 30ms | 15ms | 25ms | 30ms | 1,000 ops/s | < 0.01% |

### 11.2. Optimizaciones de Append-Only Tables

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Batch inserts** | -40% latency | Multiple INSERTs in single transaction |
| **Partitioning by date** | -30% query time | Monthly partitions for old data |
| **Index optimization** | -50% query time | Partial indexes for active records |
| **Trigger optimization** | -20% overhead | Minimal trigger logic, async logging |
| **Write-ahead logging** | -30% write latency | WAL optimization |

---

## 12. Benchmarks de Fallback Regulatorio

### 12.1. Operaciones de Fallback

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Circuit breaker check** | < 5ms | 2ms | 4ms | 5ms | 10,000 ops/s | < 0.01% |
| **Local validation** | < 10ms | 5ms | 8ms | 10ms | 2,000 ops/s | < 0.01% |
| **Fallback flag setting** | < 5ms | 2ms | 4ms | 5ms | 10,000 ops/s | < 0.01% |
| **Re-verificación scheduling** | < 50ms | 25ms | 45ms | 50ms | 500 ops/s | < 0.1% |
| **Total fallback latency** | < 50ms | 25ms | 45ms | 50ms | 2,000 ops/s | < 0.1% |

### 12.2. Impacto del Fallback en Performance

| Escenario | Latencia Total | Throughput | Error Rate |
|-----------|----------------|------------|------------|
| **API disponible (normal)** | 2000ms | 100 req/s | < 1% |
| **API lenta (timeout cercano)** | 2000ms | 100 req/s | < 5% |
| **API caída (circuit breaker abierto)** | 50ms | 2,000 req/s | < 0.1% |
| **API caída (fallback activado)** | 50ms | 2,000 req/s | < 0.1% |
| **API inestable (circuit breaker oscilando)** | 1000ms | 200 req/s | < 5% |

### 12.3. Optimizaciones de Fallback

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Circuit breaker state caching** | -80% check latency | Redis cache with 1s TTL |
| **Fast local validation** | -50% fallback latency | Pre-compiled regex patterns |
| **Async re-scheduling** | No bloquea request | Background job scheduling |
| **Fallback response caching** | -90% repeated calls | Cache fallback responses |

---

## 13. Benchmarks Criptográficos (ZKP + PQC + LTV)

### 13.1. Algoritmos Criptográficos

| Algoritmo | Operación | Time (p50) | Time (p95) | Time (p99) | Throughput |
|-----------|-----------|------------|------------|------------|------------|
| **SHA-512** | Hash calculation | 2ms | 4ms | 5ms | 10,000 ops/s |
| **Ed25519** | Signature generation | 2ms | 4ms | 5ms | 10,000 ops/s |
| **Ed25519** | Signature verification | 3ms | 5ms | 7ms | 8,000 ops/s |
| **ML-DSA-65** | Signature generation | 50ms | 90ms | 100ms | 1,000 ops/s |
| **ML-DSA-65** | Signature verification | 20ms | 40ms | 50ms | 2,000 ops/s |
| **ML-KEM-1024** | Key encapsulation | 30ms | 60ms | 80ms | 1,500 ops/s |
| **AES-256-GCM** | Encryption (1KB) | 1ms | 2ms | 3ms | 50,000 ops/s |
| **AES-256-GCM** | Decryption (1KB) | 1ms | 2ms | 3ms | 50,000 ops/s |
| **zk-SNARK** | Proof generation | 250ms | 450ms | 500ms | 200 ops/s |
| **zk-SNARK** | Proof verification | 50ms | 90ms | 100ms | 1,000 ops/s |
| **zk-STARK** | Proof generation | 500ms | 900ms | 1000ms | 100 ops/s |
| **zk-STARK** | Proof verification | 100ms | 180ms | 200ms | 500 ops/s |

### 13.2. Impacto de ZKP en Performance

**Comparación: Sin ZKP vs. Con ZKP**

| Operación | Sin ZKP | Con ZKP (zk-SNARK) | Con ZKP (zk-STARK) | Overhead |
|-----------|---------|-------------------|-------------------|----------|
| **Feature processing** | 50ms | 300ms | 550ms | +500% / +1000% |
| **Total detection latency** | 1500ms | 1750ms | 2000ms | +17% / +33% |
| **Throughput** | 300 req/s | 250 req/s | 200 req/s | -17% / -33% |

**Estrategia de mitigación:**

1. **ZKP solo para features sensibles** (no para todas)
2. **Batch proof generation** (múltiples features en un solo proof)
3. **Async proof verification** (no bloquea response)
4. **Proof caching** (reuse proofs for identical features)

### 13.3. Impacto de PQC en Performance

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
3. **Caching de firmas:** Reutilizar firmas para eventos idénticos
4. **Hardware acceleration:** Usar HSM/TEE para operaciones PQC

### 13.4. LTV Archive Performance

| Operación | Time (p50) | Time (p95) | Time (p99) |
|-----------|------------|------------|------------|
| **LTV Archive creation** | 100ms | 180ms | 200ms |
| **LTV Archive verification** | 50ms | 90ms | 100ms |
| **LTV Archive retrieval** | 200ms | 400ms | 500ms |
| **LTV Archive renewal (5 years)** | 300ms | 600ms | 800ms |

---

## 14. Benchmarks de Differential Privacy

### 14.1. Operaciones de Differential Privacy

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Noise injection (DP-SGD)** | < 100ms | 50ms | 90ms | 100ms | 500 ops/s | < 0.1% |
| **Privacy budget accounting** | < 10ms | 5ms | 8ms | 10ms | 5,000 ops/s | < 0.01% |
| **Model anonymization** | < 1000ms | 500ms | 900ms | 1000ms | 50 ops/s | < 0.5% |
| **Total DP overhead** | < 1100ms | 550ms | 1000ms | 1100ms | 50 ops/s | < 0.5% |

### 14.2. Impacto de Differential Privacy en ML Accuracy

| Epsilon | Delta | Accuracy Degradation | Privacy Guarantee |
|---------|-------|---------------------|-------------------|
| **0.1** | 1e-5 | -5% | Strong |
| **0.5** | 1e-5 | -3% | Medium |
| **1.0** | 1e-5 | -1.5% | Weak |
| **2.0** | 1e-5 | -0.5% | Very Weak |
| **∞** | 0 | 0% | None (no DP) |

**Configuración recomendada:** Epsilon = 1.0, Delta = 1e-5 (balance entre privacy y accuracy)

### 14.3. Optimizaciones de Differential Privacy

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Adaptive epsilon** | -30% accuracy loss | Adjust epsilon based on data sensitivity |
| **Batch noise injection** | -50% overhead | Inject noise in batches |
| **GPU-accelerated DP-SGD** | -70% training time | Use GPU for DP-SGD |
| **Privacy budget tracking** | -20% accounting overhead | Track privacy budget efficiently |

---

## 15. Benchmarks de Base de Datos

### 15.1. PostgreSQL Benchmarks

**Herramienta:** pgbench

**Configuración de prueba:**

```bash
# Inicializar base de datos de prueba
pgbench -i -s 100 hayate_benchmark

# Ejecutar benchmark (read-only)
pgbench -c 50 -j 4 -T 300 -R 100 -n hayate_benchmark

# Ejecutar benchmark (CRUD+ML operations)
pgbench -c 50 -j 4 -T 300 -R 50 hayate_benchmark
```

**Resultados esperados:**

| Escenario | TPS | Latency avg | Latency p95 | Latency p99 |
|-----------|-----|-------------|-------------|-------------|
| **Read-only (simple SELECT)** | 5,000 tps | 10ms | 15ms | 20ms |
| **Read-only (audit trail con filtros)** | 1,000 tps | 50ms | 90ms | 100ms |
| **CRUD+ML INSERT (detección)** | 2,000 tps | 10ms | 15ms | 20ms |
| **CRUD+ML UPDATE (with optimistic locking)** | 1,500 tps | 15ms | 25ms | 30ms |
| **CRUD+ML Soft DELETE** | 2,000 tps | 10ms | 15ms | 20ms |
| **Append-only INSERT (audit_entries)** | 1,500 tps | 15ms | 25ms | 30ms |
| **Append-only INSERT (ml_metrics)** | 1,500 tps | 15ms | 25ms | 30ms |
| **Batch INSERT (5 rows)** | 500 tps | 50ms | 90ms | 100ms |
| **Optimistic locking conflict** | 1,500 tps | 15ms | 25ms | 30ms |
| **State transition trigger** | 5,000 tps | 2ms | 3ms | 5ms |

### 15.2. Query Performance Benchmarks

| Query | Plan | Rows | Time (p50) | Time (p95) | Index Used |
|-------|------|------|------------|------------|------------|
| **SELECT * FROM detecciones WHERE id = $1** | Index Scan | 1 | 2ms | 4ms | idx_detecciones_pkey |
| **SELECT * FROM detecciones WHERE equino_origen_id = $1 AND deleted_at IS NULL** | Index Scan | 10 | 10ms | 20ms | idx_detecciones_equino_origen |
| **SELECT * FROM detecciones WHERE score_similitud > $1 AND deleted_at IS NULL** | Index Scan | 100 | 15ms | 30ms | idx_detecciones_score |
| **SELECT * FROM audit_entries WHERE equino_id = $1 ORDER BY fecha DESC LIMIT 100** | Index Scan | 100 | 50ms | 90ms | idx_audit_entries_equino_fecha |
| **SELECT * FROM ml_metrics WHERE ml_model_id = $1 ORDER BY fecha_medicion DESC** | Index Scan | 50 | 20ms | 40ms | idx_ml_metrics_model_fecha |
| **UPDATE detecciones SET estado = $1, version = version + 1 WHERE id = $2 AND version = $3** | Index Scan + Update | 1 | 15ms | 25ms | idx_detecciones_pkey + optimistic locking |
| **INSERT INTO audit_entries ...** | Append | 1 | 8ms | 12ms | idx_audit_entries_fecha |

### 15.3. Optimizaciones de Query

**Antes de optimización:**

```sql
-- Query lenta: 500ms
SELECT d.*, r.*, m.*, a.*
FROM uma.detecciones_duplicados d
LEFT JOIN uma.revisiones_manuales r ON d.id = r.deteccion_id
LEFT JOIN uma.merges_identidades m ON d.id = m.deteccion_id
LEFT JOIN uma.audit_entries a ON d.id = a.recurso
WHERE d.equino_origen_id = '550e8400-...'
ORDER BY d.created_at DESC;
```

**Después de optimización:**

```sql
-- Query optimizada: 50ms
WITH equino_detecciones AS (
    SELECT id, tipo_deteccion, score_similitud, estado, created_at
    FROM uma.detecciones_duplicados
    WHERE equino_origen_id = '550e8400-...' AND deleted_at IS NULL
),
deteccion_revisiones AS (
    SELECT deteccion_id, decision, fecha_revision
    FROM uma.revisiones_manuales
    WHERE deteccion_id IN (SELECT id FROM equino_detecciones)
),
deteccion_merges AS (
    SELECT deteccion_id, tipo_merge, fecha_merge
    FROM uma.merges_identidades
    WHERE deteccion_id IN (SELECT id FROM equino_detecciones)
),
deteccion_audit AS (
    SELECT recurso, accion, fecha
    FROM uma.audit_entries
    WHERE recurso IN (SELECT id::text FROM equino_detecciones)
    ORDER BY fecha DESC
    LIMIT 100
)
SELECT 
    ed.*,
    dr.decision,
    dr.fecha_revision,
    dm.tipo_merge,
    dm.fecha_merge,
    da.accion,
    da.fecha
FROM equino_detecciones ed
LEFT JOIN deteccion_revisiones dr ON ed.id = dr.deteccion_id
LEFT JOIN deteccion_merges dm ON ed.id = dm.deteccion_id
LEFT JOIN deteccion_audit da ON ed.id::text = da.recurso
ORDER BY ed.created_at DESC;
```

**Mejora:** 500ms → 50ms (10x faster)

---

## 16. Benchmarks de Cache (Redis)

### 16.1. Redis Benchmarks

**Herramienta:** redis-benchmark

**Configuración de prueba:**

```bash
# Benchmark de operaciones básicas
redis-benchmark -h redis-cache -p 6379 -c 100 -n 100000 -t get,set

# Benchmark de operaciones con JSON
redis-benchmark -h redis-cache -p 6379 -c 100 -n 100000 -t get,set -d 5120

# Benchmark de operaciones específicas de UC05
redis-benchmark -h redis-cache -p 6379 -c 100 -n 10000 -t get,set -d 10240
```

**Resultados esperados:**

| Operación | Ops/sec | Latency avg | Latency p95 | Latency p99 |
|-----------|---------|-------------|-------------|-------------|
| **SET (simple key)** | 80,000 ops/s | 1.2ms | 1.8ms | 2.5ms |
| **GET (simple key)** | 90,000 ops/s | 1.0ms | 1.5ms | 2.0ms |
| **SET (5KB JSON)** | 50,000 ops/s | 2.0ms | 3.0ms | 4.0ms |
| **GET (5KB JSON)** | 60,000 ops/s | 1.5ms | 2.5ms | 3.5ms |
| **SET (10KB JSON - Deteccion)** | 30,000 ops/s | 3.0ms | 5.0ms | 7.0ms |
| **GET (10KB JSON - Deteccion)** | 40,000 ops/s | 2.5ms | 4.0ms | 6.0ms |
| **DEL (simple key)** | 85,000 ops/s | 1.1ms | 1.7ms | 2.3ms |
| **EXPIRE** | 80,000 ops/s | 1.2ms | 1.8ms | 2.5ms |
| **TTL** | 85,000 ops/s | 1.1ms | 1.7ms | 2.3ms |
| **Circuit breaker state check** | 100,000 ops/s | 0.8ms | 1.2ms | 1.8ms |
| **Distributed lock acquire** | 20,000 ops/s | 5.0ms | 8.0ms | 10.0ms |
| **Distributed lock release** | 30,000 ops/s | 3.0ms | 5.0ms | 7.0ms |
| **Regulatory cache hit** | 80,000 ops/s | 1.2ms | 1.8ms | 2.5ms |
| **Revision queue operations** | 70,000 ops/s | 1.5ms | 2.5ms | 3.5ms |
| **Feedback pending queue** | 70,000 ops/s | 1.5ms | 2.5ms | 3.5ms |

### 16.2. Cache Hit Rate Benchmarks

| Escenario | Cache Hit Rate | Avg Latency | p95 Latency |
|-----------|----------------|-------------|-------------|
| **Cold cache (0% hit rate)** | 0% | 50ms | 100ms |
| **Warm cache (50% hit rate)** | 50% | 25ms | 50ms |
| **Hot cache (90% hit rate)** | 90% | 10ms | 20ms |
| **Perfect cache (100% hit rate)** | 100% | 5ms | 10ms |

### 16.3. Estrategia para Maximizar Cache Hit Rate

1. **Pre-warming:** Cargar datos frecuentes en cache antes de picos de tráfico
2. **TTL dinámico:** Ajustar TTL basado en frecuencia de acceso
3. **Cache-aside pattern:** Leer de cache, si miss, leer de DB y populate cache
4. **Write-through:** Escribir en cache y DB simultáneamente
5. **Invalidación selectiva:** Invalidar solo caches afectados por cambios
6. **Regulatory cache:** TTL largo (24h) para validaciones SENASA/Stud Book/FEI
7. **Circuit breaker cache:** TTL corto (60s) para estados de circuit breaker
8. **ML Model cache:** TTL medio (5min) para ML Model activo
9. **Features cache:** TTL medio (1h) para features ML
10. **Thresholds cache:** TTL largo (1h) para thresholds configurados

---

## 17. Benchmarks de Event Streaming (Kafka)

### 17.1. Kafka Producer Benchmarks

**Herramienta:** kafka-producer-perf-test

**Configuración de prueba:**

```bash
kafka-producer-perf-test \
  --topic uma.duplicados.detectados \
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

### 17.2. Kafka Consumer Benchmarks

**Resultados esperados:**

| Configuración | Throughput | Latency avg | Consumer Lag |
|---------------|------------|-------------|--------------|
| **1 consumer, 1 partition** | 10,000 msg/s | 50ms | 100 msgs |
| **3 consumers, 3 partitions** | 30,000 msg/s | 30ms | 50 msgs |
| **6 consumers, 6 partitions** | 50,000 msg/s | 20ms | 20 msgs |
| **12 consumers, 12 partitions** | 80,000 msg/s | 15ms | 10 msgs |

### 17.3. End-to-End Latency

| Escenario | Producer → Consumer Latency |
|-----------|----------------------------|
| **Single message, no batching** | 50ms p95 |
| **Batched messages (100 msgs)** | 100ms p95 |
| **With compression (lz4)** | 120ms p95 |
| **With acks=all** | 150ms p95 |
| **Cross-region replication** | 500ms p95 |

### 17.4. Topics Específicos de UC05

| Topic | Partitions | Replication | Retention | Throughput Target |
|-------|------------|-------------|-----------|-------------------|
| **uma.duplicados.detectados** | 12 | 3 | 30 días | 1,000 msg/s |
| **uma.duplicados.probables** | 6 | 3 | 30 días | 500 msg/s |
| **uma.duplicados.resueltos** | 6 | 3 | 30 días | 500 msg/s |
| **uma.identidades.fusionadas** | 3 | 3 | 90 días | 100 msg/s |
| **uma.desambiguaciones.completadas** | 3 | 3 | 90 días | 100 msg/s |
| **uma.ml.model.desactivado** | 3 | 3 | 90 días | 10 msg/s |
| **uma.threshold.ajustado** | 3 | 3 | 90 días | 50 msg/s |
| **uma.feedback.procesado** | 6 | 3 | 30 días | 500 msg/s |
| **uma.ethics.audit.completado** | 3 | 3 | 365 días | 10 msg/s |

---

## 18. Benchmarks de Integraciones Externas

### 18.1. SENASA API

| Métrica | Target | p50 | p95 | p99 | Timeout | Fallback |
|---------|--------|-----|-----|-----|---------|----------|
| **Microchip validation** | < 2000ms | 1000ms | 1800ms | 2000ms | 2000ms | Local validation + flag |
| **Regularization notification** | < 2000ms | 1000ms | 1800ms | 2000ms | 2000ms | Retry + DLQ |
| **Availability** | > 99.5% | — | — | — | — | Circuit breaker |
| **Rate limit** | < 100 req/min | — | — | — | — | Queue + retry |

**Impacto en performance de UC05:**

- **SENASA disponible:** +2000ms a latencia total
- **SENASA caído (circuit breaker abierto):** +0ms (fallback inmediato)
- **SENASA lento (timeout):** +2000ms (luego fallback)

### 18.2. Stud Book API

| Métrica | Target | p50 | p95 | p99 | Timeout | Fallback |
|---------|--------|-----|-----|-----|---------|----------|
| **UELN validation** | < 2000ms | 1200ms | 1800ms | 2000ms | 2000ms | Local validation + flag |
| **Regularization notification** | < 2000ms | 1000ms | 1800ms | 2000ms | 2000ms | Retry + DLQ |
| **Availability** | > 99% | — | — | — | — | Circuit breaker |
| **Rate limit** | < 50 req/min | — | — | — | — | Queue + retry |

### 18.3. FEI API

| Métrica | Target | p50 | p95 | p99 | Timeout | Fallback |
|---------|--------|-----|-----|-----|---------|----------|
| **FEI registry validation** | < 2000ms | 1000ms | 1800ms | 2000ms | 2000ms | Local validation + flag |
| **Regularization notification** | < 2000ms | 1000ms | 1800ms | 2000ms | 2000ms | Retry + DLQ |
| **Availability** | > 99% | — | — | — | — | Circuit breaker |
| **Rate limit** | < 50 req/min | — | — | — | — | Queue + retry |

### 18.4. ML Model Service

| Métrica | Target | p50 | p95 | p99 | Timeout | Fallback |
|---------|--------|-----|-----|-----|---------|----------|
| **ML inference** | < 300ms | 150ms | 280ms | 300ms | 1000ms | Heuristic rules |
| **Model loading** | < 5000ms | 2500ms | 4500ms | 5000ms | 10000ms | Cached model |
| **Availability** | > 99.9% | — | — | — | — | Circuit breaker |
| **Rate limit** | < 500 req/min | — | — | — | — | Queue + retry |

### 18.5. Ethics Board API

| Métrica | Target | p50 | p95 | p99 | Timeout | Fallback |
|---------|--------|-----|-----|-----|---------|----------|
| **Audit request** | < 2000ms | 1000ms | 1800ms | 2000ms | 5000ms | Manual audit |
| **Approval request** | < 1000ms | 500ms | 900ms | 1000ms | 5000ms | Queue for later |
| **Availability** | > 99% | — | — | — | — | Circuit breaker |
| **Rate limit** | < 100 req/min | — | — | — | — | Queue + retry |

### 18.6. Validación Regulatoria en Paralelo

| Configuración | Latencia Total | Throughput | Error Rate |
|---------------|----------------|------------|------------|
| **SENASA + Stud Book secuencial** | 4000ms | 25 req/s | < 2% |
| **SENASA + Stud Book + FEI paralelo** | 2000ms | 50 req/s | < 2% |
| **Con circuit breakers abiertos** | 50ms | 2000 req/s | < 0.1% |
| **Con regulatory cache hits** | 5ms | 10000 req/s | < 0.01% |

---

## 19. Pruebas de Carga (Load Testing)

### 19.1. Escenario de Carga Normal

**Objetivo:** Validar performance bajo carga esperada en producción.

**Configuración:**

```javascript
// load-test-normal-uc05.js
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
    http_req_duration: ['p(95)<3000', 'p(99)<4000'],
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
  
  // Distribución de operaciones CRUD+ML
  const operation = Math.random();
  
  if (operation < 0.30) {
    // 30% Detección de duplicados
    const payload = JSON.stringify({
      equino_id: getRandomEquinoId(),
      nuevo_identificador: {
        tipo: 'Microchip',
        valor: generateMicrochip(),
        organismo_certificador: 'SENASA',
      },
    });
    
    const res = http.post(
      `https://api.hayate.io/v1/duplicados/detectar`,
      payload,
      params
    );
    
    check(res, {
      'status is 201 or 409': (r) => r.status === 201 || r.status === 409,
      'duration < 3000ms': (r) => r.timings.duration < 3000,
    });
  } else if (operation < 0.50) {
    // 20% Revisión manual
    const payload = JSON.stringify({
      decision: {
        tipoResolucion: 'Merge',
        revisorDID: 'did:hayate:revisor-456',
        kycValidado: true,
      },
      justificacion: 'Después de analizar las features y el score de 0.97, confirmo que son el mismo equino con microchip duplicado implantado erróneamente en 2023.',
    });
    
    const res = http.post(
      `https://api.hayate.io/v1/duplicados/detecciones/${getRandomDeteccionId()}/resolver`,
      payload,
      params
    );
    
    check(res, {
      'status is 200': (r) => r.status === 200,
      'duration < 1000ms': (r) => r.timings.duration < 1000,
    });
  } else if (operation < 0.65) {
    // 15% Merge
    const payload = JSON.stringify({
      equino_primario_id: getRandomEquinoId(),
      equino_secundario_id: getRandomEquinoId(),
      deteccion_id: getRandomDeteccionId(),
      tipo_merge: 'Completo',
      campos_fusionados: ['identificadores', 'historialEstados', 'documentos'],
    });
    
    const res = http.post(
      `https://api.hayate.io/v1/duplicados/merge`,
      payload,
      params
    );
    
    check(res, {
      'status is 200': (r) => r.status === 200,
      'duration < 2000ms': (r) => r.timings.duration < 2000,
    });
  } else if (operation < 0.80) {
    // 15% Desambiguación
    const payload = JSON.stringify({
      justificacion: 'Después de analizar las features y el score de 0.87, determino que NO son el mismo equino. El equino origen es un Criollo argentino de 5 años, mientras que el equino comparado es un Cuarto de Milla estadounidense de 3 años.',
    });
    
    const res = http.post(
      `https://api.hayate.io/v1/duplicados/detecciones/${getRandomDeteccionId()}/desambiguar`,
      payload,
      params
    );
    
    check(res, {
      'status is 200': (r) => r.status === 200,
      'duration < 1500ms': (r) => r.timings.duration < 1500,
    });
  } else if (operation < 0.90) {
    // 10% Feedback
    const payload = JSON.stringify({
      decision_correcta: false,
      tipo_feedback: 'Negativo',
      comentarios: 'Falso positivo: los equinos tienen diferentes razas, edades y países de origen.',
    });
    
    const res = http.post(
      `https://api.hayate.io/v1/duplicados/detecciones/${getRandomDeteccionId()}/feedback`,
      payload,
      params
    );
    
    check(res, {
      'status is 200': (r) => r.status === 200,
      'duration < 500ms': (r) => r.timings.duration < 500,
    });
  } else {
    // 10% Ethics Audit
    const res = http.post(
      `https://api.hayate.io/v1/ethics/audit/${getRandomMLModelId()}`,
      null,
      params
    );
    
    check(res, {
      'status is 200': (r) => r.status === 200,
      'duration < 2000ms': (r) => r.timings.duration < 2000,
    });
  }
  
  errorRate.add(res.status !== 200 && res.status !== 201 && res.status !== 409);
  requestDuration.add(res.timings.duration);
  
  sleep(1);
}
```

**Resultados esperados:**

| Métrica | Target | Resultado Esperado |
|---------|--------|-------------------|
| **Virtual users** | 50 | 50 concurrent users |
| **Requests/second** | 50 req/s | 45-50 req/s |
| **p95 latency** | < 3000ms | 2500-2900ms |
| **p99 latency** | < 4000ms | 3500-3900ms |
| **Error rate** | < 1% | 0.1-0.5% |
| **CPU usage (API)** | < 70% | 50-65% |
| **Memory usage (API)** | < 80% | 60-75% |
| **GPU utilization (ML)** | > 80% | 85-95% |
| **DB connections** | < 150 | 100-130 |
| **Cache hit rate** | > 80% | 85-90% |
| **Regulatory API calls** | < 60/min | 50-55/min |

### 19.2. Escenario de Carga Pico

**Objetivo:** Validar performance bajo carga 10x superior a la normal.

**Configuración:**

```javascript
// load-test-peak-uc05.js
export const options = {
  stages: [
    { duration: '5m', target: 100 },    // Ramp up to 100 users
    { duration: '15m', target: 500 },   // Ramp up to 500 users (10x)
    { duration: '10m', target: 500 },   // Stay at 500 users
    { duration: '5m', target: 0 },      // Ramp down
  ],
  thresholds: {
    http_req_duration: ['p(95)<4000', 'p(99)<6000'],
    errors: ['rate<0.05'],
  },
};
```

**Resultados esperados:**

| Métrica | Target | Resultado Esperado |
|---------|--------|-------------------|
| **Virtual users** | 500 | 500 concurrent users |
| **Requests/second** | 500 req/s | 450-480 req/s |
| **p95 latency** | < 4000ms | 3500-3900ms |
| **p99 latency** | < 6000ms | 5000-5900ms |
| **Error rate** | < 5% | 1-3% |
| **CPU usage (API)** | < 90% | 80-88% |
| **Auto-scaling triggered** | Yes | 3 → 6 instances |
| **Regulatory API rate limit** | Not reached | 80% of quota |

---

## 20. Pruebas de Estrés (Stress Testing)

### 20.1. Escenario de Estrés: Más Allá del Límite

**Objetivo:** Encontrar el punto de ruptura del sistema.

**Configuración:**

```javascript
// stress-test-uc05.js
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
| **ML Model Service** | ~200 req/s | GPU saturation, 503 errors | GPU scaling + request queue |
| **PostgreSQL** | ~500 concurrent writes | Connection pool exhausted, 503 errors | Read replicas + connection pooling |
| **Redis** | ~100,000 ops/s | Memory exhaustion, eviction errors | Cluster mode + memory limit |
| **Kafka** | ~10,000 msg/s | Producer backlog, consumer lag | More partitions + consumers |
| **KIZUSHI** | ~100 seal ops/s | Sealing queue grows, 503 errors | Buffer + async sealing |
| **GPU Cluster** | ~500 inference ops/s | GPU memory exhaustion, OOM errors | GPU scaling + model quantization |
| **Ethics Board API** | ~50 audit ops/s | Approval queue grows, 503 errors | Async approval + queue |
| **SENASA API** | ~50 req/s | Timeout, circuit breaker opens | Fallback to local validation |
| **Stud Book API** | ~50 req/s | Timeout, circuit breaker opens | Fallback to local validation |
| **FEI API** | ~50 req/s | Timeout, circuit breaker opens | Fallback to local validation |

### 20.2. Escenario de Estrés: Degradación Gradual

**Objetivo:** Validar que el sistema se degrada gracefully bajo carga extrema.

**Métricas de degradación:**

| Carga | Latencia p95 | Error Rate | Throughput | Estado |
|-------|--------------|------------|------------|--------|
| **1x (50 req/s)** | 3000ms | 0.1% | 50 req/s | ✅ Normal |
| **2x (100 req/s)** | 3500ms | 0.5% | 98 req/s | ✅ Acceptable |
| **5x (250 req/s)** | 4000ms | 2% | 240 req/s | ⚠️ Degraded |
| **10x (500 req/s)** | 4500ms | 5% | 480 req/s | ⚠️ Heavily degraded |
| **20x (1000 req/s)** | 5500ms | 15% | 900 req/s | 🔴 Critical |
| **50x (2500 req/s)** | Timeout | 50% | 1500 req/s | 🔴 System overload |

**Comportamiento esperado bajo estrés:**

1. **Rate limiting** se activa para proteger el sistema
2. **Circuit breakers** se abren para integraciones regulatorias lentas
3. **Fallback a validación local** cuando SENASA/Stud Book/FEI no responden
4. **Cache hit rate** aumenta (más requests servidos desde cache)
5. **Non-critical features** se desactivan (notificaciones no críticas)
6. **Queue buffering** para eventos no críticos (KIZUSHI sealing)
7. **Graceful degradation** en lugar de fallo catastrófico

---

## 21. Pruebas de Spike (Spike Testing)

### 21.1. Escenario de Spike: Tráfico Repentino

**Objetivo:** Validar respuesta del sistema a picos súbitos de tráfico.

**Configuración:**

```javascript
// spike-test-uc05.js
export const options = {
  stages: [
    { duration: '10m', target: 50 },    // Normal load
    { duration: '1m', target: 500 },    // Spike to 500 users (10x)
    { duration: '5m', target: 500 },    // Stay at spike
    { duration: '1m', target: 50 },     // Return to normal
    { duration: '10m', target: 50 },    // Recovery
  ],
  thresholds: {
    http_req_duration: ['p(95)<4000'],
    errors: ['rate<0.10'],
  },
};
```

**Resultados esperados:**

| Fase | Duración | Latencia p95 | Error Rate | Auto-scaling |
|------|----------|--------------|------------|--------------|
| **Normal** | 10 min | 3000ms | 0.1% | 3 instances |
| **Spike onset** | 1 min | 4000ms | 3% | Triggered |
| **Spike steady** | 5 min | 3800ms | 1% | 6 instances |
| **Spike end** | 1 min | 3500ms | 0.5% | Scaling down |
| **Recovery** | 10 min | 3000ms | 0.1% | 3 instances |

**Tiempo de recuperación esperado:** < 5 minutos desde el pico hasta estabilidad.

### 21.2. Escenario de Spike: Campaña de Re-verificación Masiva

**Objetivo:** Simular tráfico de campaña de re-verificación masiva (Job Scheduler ejecutando batch processing).

**Configuración:**

```javascript
// reverification-campaign-spike.js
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
| **p95 latency** | 3000ms | 4500ms | 3000ms |
| **Cache hit rate** | 85% | 95% | 85% |
| **DB connections** | 100 | 180 | 100 |
| **Kafka lag** | 100 msgs | 5000 msgs | 100 msgs |
| **Regulatory API calls** | 50/min | 200/min | 50/min |
| **GPU utilization** | 70% | 95% | 70% |

---

## 22. Pruebas de Resistencia (Endurance Testing)

### 22.1. Escenario de Resistencia: Carga Sostenida

**Objetivo:** Detectar memory leaks, connection leaks y degradation over time.

**Configuración:**

```javascript
// endurance-test-uc05.js
export const options = {
  stages: [
    { duration: '30m', target: 100 },    // Warm up
    { duration: '6h', target: 100 },     // Sustained load (6 hours)
    { duration: '30m', target: 0 },      // Cool down
  ],
  thresholds: {
    http_req_duration: ['p(95)<3000'],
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
| **p95 latency** | 3000ms | 3020ms | 3050ms | 3080ms | ⚠️ Growing |
| **Regulatory API calls** | 50/min | 50/min | 50/min | 50/min | ✅ Stable |
| **GPU utilization** | 70% | 72% | 75% | 78% | ⚠️ Growing |
| **Append-only table size** | 1GB | 1.2GB | 1.4GB | 1.6GB | ⚠️ Growing (expected) |
| **Circuit breaker state** | CLOSED | CLOSED | CLOSED | CLOSED | ✅ Stable |
| **Optimistic lock conflicts** | 0.1% | 0.1% | 0.2% | 0.2% | ✅ Stable |
| **Job scheduler executions** | 0 | 0 | 0 | 0 | ✅ Stable |

**Criterios de éxito:**

- ✅ Memory usage no crece > 10% en 6 horas
- ✅ DB connections no crece > 20% en 6 horas
- ✅ Error rate se mantiene < 1%
- ✅ p95 latency no crece 50% en 6 horas
- ✅ No hay memory leaks detectados
- ✅ Regulatory API calls se mantienen estables
- ✅ GPU utilization se mantiene estable
- ✅ Append-only table size crece linealmente (expected)
- ✅ Circuit breaker state se mantiene CLOSED
- ✅ Optimistic lock conflicts se mantienen < 1%

### 22.2. Escenario de Resistencia: Mixed Workload

**Objetivo:** Simular carga de producción real con mix de operaciones CRUD+ML.

**Distribución de operaciones:**

| Operación | % del Tráfico | Throughput Target |
|-----------|---------------|-------------------|
| **POST /v1/duplicados/detectar (Detección)** | 20% | 20 req/s |
| **POST /v1/duplicados/detecciones/{id}/resolver (Revisión)** | 15% | 15 req/s |
| **POST /v1/duplicados/merge (Merge)** | 10% | 10 req/s |
| **POST /v1/duplicados/desambiguar (Desambiguación)** | 10% | 10 req/s |
| **POST /v1/duplicados/feedback (Feedback)** | 15% | 15 req/s |
| **GET /v1/duplicados/detecciones/{id}/historial (Consulta historial)** | 15% | 15 req/s |
| **POST /v1/ethics/audit/{id} (Ethics Audit)** | 5% | 5 req/s |
| **GET /v1/duplicados/metrics/ml (ML Metrics)** | 10% | 10 req/s |

**Configuración:**

```javascript
// mixed-workload-endurance-uc05.js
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
    // Detección (20%)
    const payload = JSON.stringify({
      equino_id: getRandomEquinoId(),
      nuevo_identificador: {
        tipo: 'Microchip',
        valor: generateMicrochip(),
        organismo_certificador: 'SENASA',
      },
    });
    
    http.post(
      `https://api.hayate.io/v1/duplicados/detectar`,
      payload,
      { headers: getHeaders() }
    );
  } else if (rand < 0.35) {
    // Revisión (15%)
    const payload = JSON.stringify({
      decision: {
        tipoResolucion: 'Merge',
        revisorDID: 'did:hayate:revisor-456',
        kycValidado: true,
      },
      justificacion: 'Justificación de revisión manual para resolver duplicado probable detectado por el sistema.',
    });
    
    http.post(
      `https://api.hayate.io/v1/duplicados/detecciones/${getRandomDeteccionId()}/resolver`,
      payload,
      { headers: getHeaders() }
    );
  } else if (rand < 0.45) {
    // Merge (10%)
    const payload = JSON.stringify({
      equino_primario_id: getRandomEquinoId(),
      equino_secundario_id: getRandomEquinoId(),
      deteccion_id: getRandomDeteccionId(),
      tipo_merge: 'Completo',
      campos_fusionados: ['identificadores', 'historialEstados', 'documentos'],
    });
    
    http.post(
      `https://api.hayate.io/v1/duplicados/merge`,
      payload,
      { headers: getHeaders() }
    );
  } else if (rand < 0.55) {
    // Desambiguación (10%)
    const payload = JSON.stringify({
      justificacion: 'Justificación de desambiguación para determinar que los dos equinos son diferentes a pesar de tener identificadores similares.',
    });
    
    http.post(
      `https://api.hayate.io/v1/duplicados/detecciones/${getRandomDeteccionId()}/desambiguar`,
      payload,
      { headers: getHeaders() }
    );
  } else if (rand < 0.70) {
    // Feedback (15%)
    const payload = JSON.stringify({
      decision_correcta: false,
      tipo_feedback: 'Negativo',
      comentarios: 'Falso positivo detectado por el revisor humano.',
    });
    
    http.post(
      `https://api.hayate.io/v1/duplicados/detecciones/${getRandomDeteccionId()}/feedback`,
      payload,
      { headers: getHeaders() }
    );
  } else if (rand < 0.85) {
    // Consulta historial (15%)
    http.get(
      `https://api.hayate.io/v1/duplicados/detecciones/${getRandomDeteccionId()}/historial`,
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
      `https://api.hayate.io/v1/duplicados/metrics/ml`,
      { headers: getHeaders() }
    );
  }
  
  sleep(0.1);
}
```

---

## 23. Optimizaciones de Performance

### 23.1. Optimizaciones Aplicadas

| Optimización | Componente | Impacto | Complejidad | Prioridad |
|--------------|-----------|---------|-------------|-----------|
| **Connection pooling (PgBouncer)** | PostgreSQL | -50% latency | Baja | 🔴 Alta |
| **Prepared statements** | PostgreSQL | -20% latency | Baja | 🔴 Alta |
| **Index optimization** | PostgreSQL | -80% query time | Media | 🔴 Alta |
| **Query optimization (CTEs)** | PostgreSQL | -90% query time | Media | 🔴 Alta |
| **Redis caching (multi-level)** | Application | -80% latency | Media | 🔴 Alta |
| **Async event emission** | Kafka | No bloquea | Baja | 🔴 Alta |
| **Async PQC sealing** | KIZUSHI | No bloquea | Media | 🔴 Alta |
| **Parallel regulatory validation** | SENASA/StudBook/FEI | -50% latency | Media | 🔴 Alta |
| **Parallel PQC operations** | KIZUSHI | -30% latency | Alta | 🟠 Alta |
| **Batch inserts (Unit of Work)** | PostgreSQL | -40% latency | Media | 🔴 Alta |
| **Circuit breakers** | External APIs | Prevent cascading failures | Media | 🔴 Alta |
| **Rate limiting** | API Gateway | Prevent overload | Baja | 🔴 Alta |
| **CDN caching** | Public profiles | -90% latency | Baja | 🟡 Media |
| **Regulatory validation caching** | SENASA/StudBook/FEI | -80% API calls | Media | 🔴 Alta |
| **ML Model caching** | ML Service | -50% latency | Media | 🔴 Alta |
| **Features caching** | Redis | -80% latency | Media | 🔴 Alta |
| **UMA-05 result caching** | ML service | -90% latency | Media | 🟠 Alta |
| **Optimistic locking** | PostgreSQL | -70% contention | Media | 🔴 Alta |
| **Append-only optimization** | PostgreSQL | -20% write latency | Baja | 🔴 Alta |
| **Async notifications** | NOTIFY | No bloquea | Baja | 🔴 Alta |
| **Batch feedback processing** | Job Scheduler | -60% total time | Alta | 🔴 Alta |
| **Distributed workers** | Job Scheduler | -80% total time | Alta | 🟠 Alta |
| **GPU inference batching** | ML Service | -70% latency per item | Alta | 🔴 Alta |
| **Model quantization** | ML Service | -50% inference time | Alta | 🟠 Alta |
| **TensorRT optimization** | ML Service | -60% inference time | Alta | 🟠 Alta |
| **Multi-GPU inference** | ML Service | -50% latency | Alta | 🟠 Alta |
| **ZKP batching** | ZKP Service | -60% proof generation time | Alta | 🟠 Alta |
| **Differential privacy optimization** | ML Training | -30% accuracy loss | Alta | 🟠 Alta |
| **Ethics audit caching** | Ethics Service | -80% repeated audits | Media | 🟠 Alta |

### 23.2. Impacto Cuantificado de Optimizaciones

**Escenario: Detección completa de duplicado con ML inference**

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
| **+ Batch inserts (Unit of Work)** | 2700ms | 2400ms | - 11% |
| **+ Optimistic locking** | 2400ms | 2300ms | -4% |
| **+ Circuit breakers** | 2300ms | 2200ms | -4% |
| **+ UMA-05 result caching** | 2200ms | 2000ms | -9% |
| **+ GPU inference batching** | 2000ms | 1700ms | -15% |
| **+ Model quantization** | 1700ms | 1500ms | -12% |
| **+ TOTAL** | **8000ms** | **1500ms** | **-81%** |

### 23.3. Código de Ejemplo: Optimización de Validación Regulatoria en Paralelo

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

## 24. Monitoreo y Alertas

### 24.1. Métricas de Performance (OpenTelemetry)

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
| **ml.inference.duration** | Histogram | ms | Per inference | 30 días |
| **ml.training.duration** | Histogram | ms | Per training job | 30 días |
| **gpu.utilization** | Gauge | percentage | Per GPU | 90 días |
| **gpu.memory.usage** | Gauge | percentage | Per GPU | 90 días |
| **gpu.temperature** | Gauge | celsius | Per GPU | 90 días |
| **circuit_breaker.state** | Gauge | state | Per breaker | 30 días |
| **optimistic_locking.conflicts** | Counter | conflicts | Per entity | 90 días |
| **append_only.writes** | Counter | writes | Per table | 90 días |
| **crud_ml.operation.duration** | Histogram | ms | Per CRUD+ML operation | 30 días |
| **feedback.processing.duration** | Histogram | ms | Per feedback | 30 días |
| **ethics.audit.duration** | Histogram | ms | Per audit | 30 días |
| **zkp.proof.duration** | Histogram | ms | Per proof | 30 días |
| **differential_privacy.noise.duration** | Histogram | ms | Per noise injection | 30 días |
| **system.cpu.utilization** | Gauge | percentage | Per instance | 90 días |
| **system.memory.utilization** | Gauge | percentage | Per instance | 90 días |

### 24.2. Dashboards de Performance (Grafana)

**Dashboard 1: API Performance**

```json
{
  "dashboard": {
    "title": "UMA-05 API Performance",
    "panels": [
      {
        "title": "Request Rate (req/s)",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(http_server_request_count_total{service=\"uma-duplicados\"}[5m])",
            "legendFormat": "{{method}} {{endpoint}}"
          }
        ]
      },
      {
        "title": "Latency Distribution (ms)",
        "type": "heatmap",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(http_server_duration_bucket{service=\"uma-duplicados\"}[5m]))",
            "legendFormat": "p95 - {{endpoint}}"
          }
        ]
      },
      {
        "title": "CRUD+ML Operations Breakdown",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(crud_ml_operation_duration_count{service=\"uma-duplicados\"}[5m])",
            "legendFormat": "{{operation}}"
          }
        ]
      },
      {
        "title": "Error Rate (%)",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(http_server_request_count_total{service=\"uma-duplicados\",status=~\"5..\"}[5m]) / rate(http_server_request_count_total{service=\"uma-duplicados\"}[5m]) * 100",
            "legendFormat": "{{endpoint}}"
          }
        ]
      },
      {
        "title": "Regulatory API Calls",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(regulatory_api_calls_total{service=\"uma-duplicados\"}[5m])",
            "legendFormat": "{{api}}"
          }
        ]
      }
    ]
  }
}
```

**Dashboard 2: ML Performance**

```json
{
  "dashboard": {
    "title": "UMA-05 ML Performance",
    "panels": [
      {
        "title": "ML Inference Duration (ms)",
        "type": "graph",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(ml_inference_duration_bucket[5m]))",
            "legendFormat": "p95 inference latency"
          }
        ]
      },
      {
        "title": "ML Training Duration (ms)",
        "type": "graph",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(ml_training_duration_bucket[5m]))",
            "legendFormat": "p95 training latency"
          }
        ]
      },
      {
        "title": "GPU Utilization (%)",
        "type": "gauge",
        "targets": [
          {
            "expr": "gpu_utilization{service=\"uma-duplicados\"}",
            "legendFormat": "GPU {{gpu_id}}"
          }
        ]
      },
      {
        "title": "GPU Memory Usage (%)",
        "type": "gauge",
        "targets": [
          {
            "expr": "gpu_memory_usage{service=\"uma-duplicados\"}",
            "legendFormat": "GPU {{gpu_id}}"
          }
        ]
      },
      {
        "title": "Circuit Breaker Status",
        "type": "graph",
        "targets": [
          {
            "expr": "circuit_breaker_state{service=\"uma-duplicados\"}",
            "legendFormat": "{{api}} state"
          }
        ]
      },
      {
        "title": "ML Model Accuracy",
        "type": "graph",
        "targets": [
          {
            "expr": "ml_model_accuracy{service=\"uma-duplicados\"}",
            "legendFormat": "{{model_id}} accuracy"
          }
        ]
      },
      {
        "title": "Feedback Processing Rate",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(feedback_processing_duration_count{service=\"uma-duplicados\"}[5m])",
            "legendFormat": "feedbacks/s"
          }
        ]
      }
    ]
  }
}
```

**Dashboard 3: Ethics Performance**

```json
{
  "dashboard": {
    "title": "UMA-05 Ethics Performance",
    "panels": [
      {
        "title": "Ethics Audit Duration (ms)",
        "type": "graph",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(ethics_audit_duration_bucket[5m]))",
            "legendFormat": "p95 audit latency"
          }
        ]
      },
      {
        "title": "Fairness Score",
        "type": "gauge",
        "targets": [
          {
            "expr": "ml_model_fairness_score{service=\"uma-duplicados\"}",
            "legendFormat": "{{model_id}} fairness"
          }
        ]
      },
      {
        "title": "Ethics Board Approvals",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(ethics_board_approvals_total{service=\"uma-duplicados\"}[5m])",
            "legendFormat": "approvals/min"
          }
        ]
      },
      {
        "title": "Transparency Reports Generated",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(transparency_reports_generated_total{service=\"uma-duplicados\"}[5m])",
            "legendFormat": "reports/min"
          }
        ]
      }
    ]
  }
}
```

### 24.3. Alertas de Performance

| Alerta | Condición | Severidad | Acción |
|--------|-----------|-----------|--------|
| **High API latency** | p95 > 3000ms por 5 min | 🟠 Alta | Investigar bottlenecks regulatorios |
| **High error rate** | Error rate > 5% por 5 min | 🔴 Crítica | Rollback si es deploy |
| **Low cache hit rate** | Hit rate < 70% por 10 min | 🟡 Media | Revisar TTL y estrategia |
| **High DB latency** | CRUD+ML operations p95 > 100ms por 5 min | 🟠 Alta | Revisar queries e índices |
| **High Kafka lag** | Consumer lag > 10,000 msgs | 🟠 Alta | Escalar consumers |
| **High KIZUSHI latency** | Sealing p95 > 1000ms | 🟠 Alta | Activar async sealing |
| **High CPU usage** | CPU > 85% por 10 min | 🟠 Alta | Auto-scaling |
| **High memory usage** | Memory > 90% por 10 min | 🔴 Crítica | Auto-scaling + OOM kill |
| **Regulatory API timeout** | SENASA/StudBook/FEI timeout > 50% | 🟡 Media | Circuit breaker |
| **ML inference slow** | p95 > 1000ms | 🟡 Media | Fallback a detección local |
| **Circuit breaker open** | Estado OPEN por > 5 min | 🟠 Alta | Investigar causa raíz |
| **Optimistic locking conflicts** | Conflicts > 10% de requests | 🟠 Alta | Rate limiting per detección |
| **Append-only table growth** | Growth > 10GB/day | 🟡 Media | Archiving + partitioning |
| **Unit of Work failures** | Failures > 1% de transactions | 🔴 Crítica | Investigar deadlocks |
| **Job Scheduler failures** | Failures > 5% de ejecuciones | 🟠 Alta | Revisar distributed locks |
| **Batch feedback processing slow** | p95 > 15000ms para 50 feedbacks | 🟠 Alta | Escalar workers |
| **GPU utilization low** | GPU < 50% con carga alta | 🟡 Media | Revisar ML pipeline |
| **ZKP proof generation slow** | p95 > 1000ms | 🟠 Alta | Optimizar circuit compilation |
| **Differential privacy overhead** | Accuracy degradation > 3% | 🟡 Media | Ajustar epsilon/delta |
| **Ethics audit slow** | p95 > 3000ms | 🟠 Alta | Revisar Ethics Board API |

---

## 25. ADRs de Performance

### 25.1. ADR-PERF-UC05-001: Validación Regulatoria en Paralelo

- **Estado**: ✅ Accepted
- **Contexto:** Las validaciones con SENASA, Stud Book y FEI son independientes y pueden ejecutarse en paralelo para reducir latencia.
- **Decisión**: Usar `Promise.all()` para ejecutar validaciones regulatorias en paralelo.
- **Consecuencias**:
  - ✅ Latencia reducida de 4000ms a 2000ms (-50%)
  - ✅ Mejor uso de recursos
  - ⚠️ Manejo de fallos parciales más complejo
  - ⚠️ Requiere circuit breakers independientes
  - ⚠️ Posible overload de APIs externas

### 25.2. ADR-PERF-UC05-002: Cache de Validaciones Regulatorias (24h TTL)

- **Estado**: ✅ Accepted
- **Contexto:** Las validaciones con SENASA, Stud Book y FEI son costosas (~2000ms) y pueden repetirse para el mismo microchip/UELN/registro.
- **Decisión**: Implementar cache de 24 horas para validaciones regulatorias.
- **Consecuencias**:
  - ✅ Latencia reducida de 2000ms a 5ms para cache hits
  - ✅ Menor carga en APIs externas
  - ✅ Mejor escalabilidad
  - ⚠️ Posible stale data (mitigado con TTL)
  - ⚠️ Requiere invalidación de cache cuando hay cambios
  - ⚠️ Necesita monitoring de cache hit rate

### 25.3. ADR-PERF-UC05-003: Circuit Breakers con Estado en Redis

- **Estado**: ✅ Accepted
- **Contexto:** Las APIs regulatorias y ML Model pueden fallar o tener latencia alta, causando cascading failures.
- **Decisión**: Implementar circuit breakers con estado almacenado en Redis (TTL 60s) para compartir estado entre instancias.
- **Consecuencias**:
  - ✅ Prevención de cascading failures
  - ✅ Estado compartido entre instancias
  - ✅ Auto-expiración con TTL
  - ⚠️ Requiere Redis disponible
  - ⚠️ Posible pérdida de estado si Redis cae
  - ⚠️ Necesita fallback a estado por defecto

### 25.4. ADR-PERF-UC05-004: Batch Processing para Feedback Loop

- **Estado**: ✅ Accepted
- **Contexto:** El feedback loop procesa múltiples feedbacks de revisores, lo que puede ser lento si se hace uno por uno.
- **Decisión**: Implementar batch processing con concurrencia configurable (max 10 workers) para feedback loop.
- **Consecuencias**:
  - ✅ Tiempo total reducido de 100000ms a 10000ms para 50 feedbacks (-90%)
  - ✅ Mejor uso de recursos
  - ✅ Escalabilidad horizontal con múltiples workers
  - ⚠️ Requiere distributed locks para evitar ejecución duplicada
  - ⚠️ Complejidad de manejo de fallos parciales
  - ⚠️ Necesita monitoring de progreso

### 25.5. ADR-PERF-UC05-005: Optimistic Locking para Prevención de Race Conditions

- **Estado**: ✅ Accepted
- **Contexto:** Múltiples revisores pueden intentar resolver el mismo duplicado simultáneamente.
- **Decisión**: Implementar optimistic locking con campo `version` en `detecciones_duplicados` y `ml_models`.
- **Consecuencias**:
  - ✅ Prevención de pérdida de actualizaciones
  - ✅ Mejor performance que pessimistic locking
  - ✅ Detección temprana de conflictos
  - ⚠️ Requiere manejo de errores y reintentos
  - ⚠️ Posible frustración de usuario si hay alta contención
  - ⚠️ Necesita rate limiting per detección

### 25.6. ADR-PERF-UC05-006: Async Event Emission

- **Estado**: ✅ Accepted
- **Contexto:** La emisión de eventos de dominio no debe bloquear la respuesta al cliente.
- **Decisión**: Implementar emisión asíncrona de eventos a Kafka.
- **Consecuencias**:
  - ✅ Respuesta rápida al cliente (< 3000ms)
  - ✅ Resiliencia ante fallos de Kafka
  - ✅ Mejor performance percibida
  - ⚠️ Eventual consistency
  - ⚠️ Requiere retry + DLQ para mensajes asíncronos
  - ⚠️ Necesita monitoring de cola de mensajes

### 25.7. ADR-PERF-UC05-007: Async PQC Sealing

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

### 25.8. ADR-PERF-UC05-008: Distributed Locks para Job Scheduler

- **Estado**: ✅ Accepted
- **Contexto:** El Job Scheduler de reasignación y ajuste de thresholds podría ejecutarse múltiples veces simultáneamente en un entorno distribuido.
- **Decisión**: Implementar distributed locks en Redis con TTL de 1 hora para prevenir ejecución duplicada.
- **Consecuencias**:
  - ✅ Prevención de ejecución duplicada
  - ✅ Coordinación entre instancias
  - ✅ Auto-expiración con TTL
  - ⚠️ Requiere Redis disponible
  - ⚠️ Posible pérdida de lock si Redis cae
  - ⚠️ Necesita monitoring de locks

### 25.9. ADR-PERF-UC05-009: GPU Inference Batching

- **Estado**: ✅ Accepted
- **Contexto:** ML inference en GPU es más eficiente cuando se procesan múltiples items en batch.
- **Decisión**: Implementar GPU inference batching con batch size configurable (default 10).
- **Consecuencias**:
  - ✅ Latencia reducida de 300ms a 150ms por item (-50%)
  - ✅ Mejor uso de GPU
  - ✅ Mayor throughput
  - ⚠️ Requiere buffering de requests
  - ⚠️ Posible latency increase para primeros requests del batch
  - ⚠️ Necesita monitoring de batch size

### 25.10. ADR-PERF-UC05-010: Append-Only Table Partitioning

- **Estado**: ✅ Accepted
- **Contexto:** Las tablas `audit_entries` y `ml_metrics` crecen rápidamente y pueden afectar performance de queries.
- **Decisión**: Implementar particionamiento por fecha (mensual) para las tablas append-only.
- **Consecuencias**:
  - ✅ Queries más rápidas (partition pruning)
  - ✅ Archiving más fácil
  - ✅ Backups por partition
  - ⚠️ Complejidad de mantenimiento
  - ⚠️ Requiere job de creación de partitions
  - ⚠️ Necesita monitoring de tamaño de partitions

---

## 26. Riesgos Específicos de Performance

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-PERF-UC05-001** | SENASA/Stud Book/FEI APIs caen durante validación | 3 | 4 | 12 | Circuit breakers + fallbacks + reconciliation job | Integration Lead |
| **RISK-PERF-UC05-002** | ML Model Service no disponible | 3 | 5 | 15 | Fallback a reglas heurísticas + alerting | ML Engineer |
| **RISK-PERF-UC05-003** | GPU Cluster no disponible | 2 | 4 | 8 | Fallback a CPU (más lento) + auto-scaling | SRE Lead |
| **RISK-PERF-UC05-004** | Job Scheduler no ejecuta feedback loop | 2 | 4 | 8 | Monitoring + alerting + manual fallback | SRE Lead |
| **RISK-PERF-UC05-005** | Optimistic locking contention alta | 3 | 3 | 9 | Rate limiting per detección + exponential backoff | Architect |
| **RISK-PERF-UC05-006** | Append-only tables crecen demasiado rápido | 3 | 3 | 9 | Archiving + partitioning + monitoring | DBA Lead |
| **RISK-PERF-UC05-007** | Circuit breaker state se pierde al caer Redis | 2 | 4 | 8 | Fallback a estado por defecto + monitoring | SRE Lead |
| **RISK-PERF-UC05-008** | Batch feedback processing satura APIs regulatorias | 3 | 4 | 12 | Rate limiting + progressive batch size | Integration Lead |
| **RISK-PERF-UC05-009** | Distributed lock no se libera tras fallo | 2 | 4 | 8 | TTL automático + monitoring | SRE Lead |
| **RISK-PERF-UC05-010** | Cache de validaciones regulatorias queda obsoleto | 3 | 3 | 9 | TTL de 24h + invalidación manual | Integration Lead |
| **RISK-PERF-UC05-011** | Performance degradation por regulatory API latency | 4 | 4 | 16 | Caching + circuit breakers + fallbacks | Integration Lead |
| **RISK-PERF-UC05-012** | ZKP proof generation muy lento | 3 | 3 | 9 | ZKP batching + async verification | Crypto Lead |

---

## 27. Referencias Cruzadas

### 27.1. Documentos del EPIC 01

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

### 27.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `09_Cryptographic_Standards.md` | Benchmarks de PQC, LTV, ZKP |
| **`10_AI_Ethics_Standards.md`** | **Crítico**: Ethics audit performance |
| `Observability_Strategy.md` | Monitoreo y alertas |
| `Disaster_Recovery_Plan.md` | RTO/RPO |
| `FinOps_and_Coud_Cost_Model.md` | Costos de infraestructura |
| `Compliance_Framework.md` | Marco regulatorio (ISO 11784/11785, UELN, SENASA, FEI) |

### 27.3. Estándares y Herramientas Externas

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
| **MLPerf** | MLCommons | https://mlperf.org/ | ML benchmarking |
| **NVIDIA Deep Learning Benchmarks** | NVIDIA | https://github.com/NVIDIA/DeepLearningExamples | GPU benchmarking |
| **ISO 11784/11785** | ISO | https://www.iso.org/standard/16416.html | Microchips de animales |
| **UELN** | WAHO | https://www.waho.org/ | Número de vida universal |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Identificación equina |
| **FEI Regulations** | FEI | https://inside.fei.org/ | Competiciones ecuestres |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **W3C DID Core** | W3C | https://www.w3.org/TR/did-core/ | Identidad descentralizada |
| **RFC 3126** | IETF | https://tools.ietf.org/html/rfc3126 | Long-Term Validation |
| **RFC 3161** | IETF | https://tools.ietf.org/html/rfc3161 | Timestamps |
| **IEEE 7010** | IEEE | https://standards.ieee.org/standard/7010-2021.html | Well-being metrics for AI |
| **NIST AI RMF** | NIST | https://www.nist.gov/artificial-intelligence-risk-management-framework | AI risk management |

### 27.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **Load Testing** | k6, Artillery, JMeter, Locust, Gatling | Performance testing |
| **Database Benchmarking** | pgbench, sysbench | DB performance testing |
| **Cache Benchmarking** | redis-benchmark, memtier_benchmark | Cache performance testing |
| **Event Streaming** | kafka-producer-perf-test, kafka-consumer-perf-test | Kafka performance testing |
| **Observability** | OpenTelemetry, Prometheus, Grafana, Datadog, New Relic | Performance monitoring |
| **ML Benchmarking** | MLPerf, NVIDIA Deep Learning Benchmarks | ML performance testing |
| **GPU Benchmarking** | nvidia-smi, gpu-burn | GPU performance testing |
| **ZKP Benchmarking** | circombench, snarkjs-bench | ZKP performance testing |
| **Circuit Breaker Monitoring** | Resilience4j Dashboard, Custom scripts | Circuit breaker monitoring |
| **Documentation** | Markdown, Git | Versionado |

---

## 28. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-16 | Gastón Ruiz | Creación inicial de benchmarks de performance con arquitectura de referencia, benchmarks por componente (20+), benchmarks por operación CRUD+ML (6), benchmarks específicos (optimistic locking, circuit breakers, ML inference, feedback loop, ethics audit, append-only, fallback regulatorio, ZKP, differential privacy), 4 tipos de pruebas (load, stress, spike, endurance), 29 optimizaciones, monitoreo y alertas, 10 ADRs y 12 riesgos |

---

## 29. Anexos

- **Anexo A:** k6 Load Testing Scripts (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/load-tests-uc05/`)
- **Anexo B:** pgbench Configuration (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/pgbench-config-uc05.sql`)
- **Anexo C:** Redis Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/redis-benchmark-results-uc05.csv`)
- **Anexo D:** Kafka Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/kafka-benchmark-results-uc05.csv`)
- **Anexo E:** PQC Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/pqc-benchmark-results-uc05.csv`)
- **Anexo F:** ZKP Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/zkp-benchmark-results-uc05.csv`)
- **Anexo G:** ML Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/ml-benchmark-results-uc05.csv`)
- **Anexo H:** GPU Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/gpu-benchmark-results-uc05.csv`)
- **Anexo I:** Circuit Breaker Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/circuit-breaker-benchmark-results-uc05.csv`)
- **Anexo J:** Feedback Loop Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/feedback-loop-benchmark-results-uc05.csv`)
- **Anexo K:** Ethics Audit Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/ethics-audit-benchmark-results-uc05.csv`)
- **Anexo L:** Append-Only Table Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/append-only-benchmark-results-uc05.csv`)
- **Anexo M:** Optimistic Locking Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/optimistic-locking-benchmark-results-uc05.csv`)
- **Anexo N:** Grafana Dashboard Templates (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/grafana-dashboards-uc05/`)
- **Anexo O:** Prometheus Alert Rules (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/prometheus-alerts-uc05.yml`)
- **Anexo P:** OpenTelemetry Configuration (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/otel-config-uc05.yml`)
- **Anexo Q:** PostgreSQL Configuration (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/postgresql-uc05.conf`)
- **Anexo R:** Redis Configuration (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/redis-uc05.conf`)
- **Anexo S:** Kafka Configuration (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/kafka-uc05.properties`)
- **Anexo T:** ISO 25010 Performance Efficiency Standard
- **Anexo U:** k6 Documentation (`https://k6.io/docs/`)
- **Anexo V:** OpenTelemetry Specification (`https://opentelemetry.io/docs/`)
- **Anexo W:** ISO 11784/11785 - Microchips de Animales
- **Anexo X:** UELN Standard (WAHO)
- **Anexo Y:** SENASA Resolución 211/2019 - Identificación Equina
- **Anexo Z:** FEI Regulations
- **Anexo AA:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo AB:** W3C DID Core Specification
- **Anexo AC:** RFC 3126 - Long-Term Validation
- **Anexo AD:** RFC 3161 - Timestamps
- **Anexo AE:** IEEE 7010 - Well-being Metrics for AI
- **Anexo AF:** NIST AI RMF - AI Risk Management Framework

---

<div align="center">
<i>馬 — "Caballo" — Performance optimizada como pilar del sistema de integridad de identidad en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-05 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>⚡ Este documento contiene los benchmarks de performance específicos del UC UMA-05. Acceso obligatorio para SREs, Performance Engineers, Architects, ML Engineers, Ethics Board, Legal Counsel y Compliance Officers.</i>
</div>