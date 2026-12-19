# 12_UC_Specific_Performance_Benchmarks — Benchmarks de Performance Específicos del UC UMA-04: Vincular, Validar y Gestionar Identificadores

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-04 — Vincular, Validar y Gestionar Identificadores  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-16  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Benchmarks de Performance — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por SREs, Performance Engineers, Architects, QA Leads y auditores de SLA regulatorio  
> **Estándar de Referencia:** ISO 25010 (Performance Efficiency), SPEC, TPC, OWASP MASVS Performance, Load Testing Best Practices, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodología de Benchmarking](#2-metodología-de-benchmarking)
- [3. Arquitectura de Referencia para Benchmarks](#3-arquitectura-de-referencia-para-benchmarks)
- [4. Benchmarks por Componente](#4-benchmarks-por-componente)
- [5. Benchmarks por Operación CRUD](#5-benchmarks-por-operación-crud)
- [6. Benchmarks de Optimistic Locking](#6-benchmarks-de-optimistic-locking)
- [7. Benchmarks de Circuit Breakers](#7-benchmarks-de-circuit-breakers)
- [8. Benchmarks de Re-verificación Periódica Batch](#8-benchmarks-de-re-verificación-periódica-batch)
- [9. Benchmarks de Append-Only Tables](#9-benchmarks-de-append-only-tables)
- [10. Benchmarks de Fallback Regulatorio](#10-benchmarks-de-fallback-regulatorio)
- [11. Benchmarks de Integración UMA-05 (ML)](#11-benchmarks-de-integración-uma-05-ml)
- [12. Benchmarks de Base de Datos](#12-benchmarks-de-base-de-datos)
- [13. Benchmarks de Cache (Redis)](#13-benchmarks-de-cache-redis)
- [14. Benchmarks de Event Streaming (Kafka)](#14-benchmarks-de-event-streaming-kafka)
- [15. Benchmarks de Integraciones Externas](#15-benchmarks-de-integraciones-externas)
- [16. Benchmarks Criptográficos (PQC + LTV)](#16-benchmarks-criptográficos-pqc--ltv)
- [17. Pruebas de Carga (Load Testing)](#17-pruebas-de-carga-load-testing)
- [18. Pruebas de Estrés (Stress Testing)](#18-pruebas-de-estrés-stress-testing)
- [19. Pruebas de Spike (Spike Testing)](#19-pruebas-de-spike-spike-testing)
- [20. Pruebas de Resistencia (Endurance Testing)](#20-pruebas-de-resistencia-endurance-testing)
- [21. Optimizaciones de Performance](#21-optimizaciones-de-performance)
- [22. Monitoreo y Alertas](#22-monitoreo-y-alertas)
- [23. ADRs de Performance](#23-adrs-de-performance)
- [24. Riesgos Específicos de Performance](#24-riesgos-específicos-de-performance)
- [25. Referencias Cruzadas](#25-referencias-cruzadas)
- [26. Historial de Cambios](#26-historial-de-cambios)
- [27. Anexos](#27-anexos)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **UC-Specific Performance Benchmarks** define los **targets de performance medibles** y las **estrategias de testing** para el caso de uso **UMA-04: Vincular, Validar y Gestionar Identificadores**. A diferencia de UC03 (migración atómica de DID), UC04 implica **operaciones CRUD continuas** sobre identificadores existentes, con particularidades críticas de performance:

1. **6 operaciones CRUD distintas** (vincular, verificar, actualizar, desvincular, re-verificar, consultar historial)
2. **Validación regulatoria multi-organismo en paralelo** (SENASA + Stud Book + FEI)
3. **Re-verificación periódica batch** cada 12 meses con Job Scheduler
4. **Optimistic locking** con campo `version` para prevenir race conditions
5. **Circuit breakers** con estado en Redis para APIs regulatorias
6. **Append-only writes** en `historial_identificadores` con triggers
7. **Soft delete** en lugar de hard delete para desvinculación
8. **Integración con UMA-05** para detección de duplicados fuzzy con ML
9. **Cache de validaciones regulatorias** con TTL de 24 horas
10. **Fallback graceful** con flag `pending_verification`

### 1.2. Propósito

1. **Definir benchmarks cuantitativos** para cada operación CRUD y componente
2. **Establecer metodologías de testing** reproducibles y automatizables
3. **Identificar bottlenecks** potenciales específicos de UC04 (optimistic locking, batch re-verification, circuit breaker state)
4. **Validar SLAs** con pruebas de carga, estrés, spike y endurance
5. **Optimizar performance** con técnicas específicas (caching, batching, async, circuit breakers)
6. **Monitorear en producción** con métricas y alertas proactivas
7. **Documentar decisiones arquitectónicas** que impactan performance (ADRs)
8. **Gestionar riesgos** de performance con planes de contingencia
9. **Garantizar compliance regulatorio** sin sacrificar performance

### 1.3. Alcance

Este documento cubre:

- ✅ **Benchmarks por componente** (15+ componentes: API, Services, DB, Cache, Queue, External, Regulatory, Scheduler)
- ✅ **Benchmarks por operación CRUD** (6 operaciones: vincular, verificar, actualizar, desvincular, re-verificar, consultar historial)
- ✅ **Benchmarks específicos** de optimistic locking, circuit breakers, re-verificación batch, append-only, fallback regulatorio, UMA-05 integration
- ✅ **4 tipos de pruebas** (Load, Stress, Spike, Endurance)
- ✅ **Benchmarks específicos** para PostgreSQL, Redis, Kafka
- ✅ **Benchmarks criptográficos** para PQC (ML-DSA-65, Ed25519, SHA-512)
- ✅ **Benchmarks de integraciones** externas (SENASA, Stud Books, FEI, SHUGO, KIZUSHI, HOUSHI, NOTIFY, OMOTE, UMA-05)
- ✅ **Estrategias de optimización** con impacto cuantificado
- ✅ **Monitoreo y alertas** con thresholds específicos
- ✅ **10 ADRs de performance** con justificación técnica
- ✅ **10 riesgos específicos** con mitigaciones

### 1.4. Diferencias Clave con UC03

| Aspecto | UMA-03 (Regularización) | UMA-04 (Gestión IDs) |
|---------|------------------------|---------------------|
| **Operaciones** | 1 (regularizar) | **6** (CRUD completo) |
| **Frecuencia** | Una vez por equino | **Múltiples veces** por identificador |
| **Validaciones regulatorias** | 2 (SENASA + Stud Book) | **3** (SENASA + Stud Book + FEI) |
| **Re-verificación** | No | **Sí** (cada 12 meses + on-demand) |
| **Job Scheduler** | No | **Sí** (batch processing) |
| **Optimistic Locking** | Sí (equino) | **Sí** (equino + identificador) |
| **Circuit Breakers** | Sí | **Sí** (con estado en Redis) |
| **Append-Only Tables** | 3 | **1** (historial_identificadores) |
| **UMA-05 Integration** | No | **Sí** (detección duplicados fuzzy) |
| **Fallback Regulatorio** | Sí | **Sí** (con flag pending_verification) |
| **Latencia p95 target** | < 3000ms | **< 2500ms** (vinculación) |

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
| **PB11** | **CRUD-Aware** | Benchmarks específicos por operación CRUD | 6 operaciones benchmarked |
| **PB12** | **Batch-Aware** | Benchmarks de procesamiento batch | Job Scheduler performance |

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
| **ML Benchmark Suite** | Performance de UMA-05 | Nativo para detección de duplicados | Solo ML |
| **PQC Benchmark Suite** | Performance de firmas PQC | Nativo para ML-DSA-65 | Solo PQC |
| **Circuit Breaker Monitor** | Performance de circuit breakers | Monitoreo de estado | Requiere instrumentación |

### 2.3. Ambiente de Benchmarking

**Especificaciones del ambiente de testing:**

| Componente | Especificación | Justificación |
|------------|----------------|---------------|
| **API Servers** | 3x m5.xlarge (4 vCPU, 16GB RAM) | Production-like, HA |
| **PostgreSQL** | 1x r5.2xlarge (8 vCPU, 64GB RAM) | Production primary |
| **PostgreSQL Read Replica** | 1x r5.xlarge (4 vCPU, 32GB RAM) | Read scaling |
| **Redis** | 1x r5.large (2 vCPU, 16GB RAM) | Cache + circuit breakers |
| **Kafka** | 3x m5.xlarge (4 vCPU, 16GB RAM) | Event streaming HA |
| **Job Scheduler** | 1x m5.large (2 vCPU, 8GB RAM) | Re-verificación batch |
| **UMA-05 ML Service** | 1x p3.2xlarge (GPU) | Detección de duplicados fuzzy |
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
| **k6** | 0.47.0 | Distributed mode, 5 instances |

---

## 3. Arquitectura de Referencia para Benchmarks

### 3.1. Diagrama de Arquitectura de Performance

```plantuml
@startuml UC04_Performance_Architecture
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Arquitectura de Referencia para Benchmarks — UC04 (疾風)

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
    rectangle "CRUD Managers" as CRUD
    rectangle "Regulatory Services" as RegServices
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

package "⏰ Scheduler Layer" {
    rectangle "Job Scheduler\n(m5.large)" as Scheduler
    rectangle "UMA-05 ML\n(p3.2xlarge GPU)" as UMA05
}

package "🔗 External Regulatory Services" {
    rectangle "SENASA API" as SENASA
    rectangle "Stud Book API" as StudBook
    rectangle "FEI API" as FEI
    rectangle "NOTIFY API" as NOTIFY
    rectangle "OMOTE API" as OMOTE
}

LG1 --> Gateway : "20 req/s"
LG2 --> Gateway : "20 req/s"
LG3 --> Gateway : "20 req/s"
LG4 --> Gateway : "20 req/s"
LG5 --> Gateway : "20 req/s"

Gateway --> UMA1 : "Load balanced"
Gateway --> UMA2 : "Load balanced"
Gateway --> UMA3 : "Load balanced"

UMA1 --> CRUD : "CRUD operations"
UMA1 --> RegServices : "Regulatory validation"
UMA1 --> SHUGO : "AuthN/AuthZ"
UMA1 --> RedisAuth : "Token cache + CB state"
UMA1 --> PGPrimary : "Write operations (ACID + Optimistic Locking)"
UMA1 --> PGReplica : "Read operations (historial)"
UMA1 --> RedisCache : "Data cache"
UMA1 --> Kafka : "Publish events"
UMA1 --> SENASA : "Validate microchip"
UMA1 --> StudBook : "Validate UELN"
UMA1 --> FEI : "Validate FEI registry"
UMA1 --> UMA05 : "Detect duplicates"
UMA1 --> KIZUSHI : "Seal events"
UMA1 --> NOTIFY : "Notify stakeholders"
UMA1 --> OMOTE : "Update profile"

Scheduler --> CRUD : "Batch re-verification"
Kafka --> KIZUSHI : "Seal events"
KIZUSHI --> S3 : "Store LTV archives"

note right of CRUD
  **CRUD Managers:**
  - LinkingManager
  - VerifyingManager
  - UpdatingManager
  - UnlinkingManager
  - ReVerifyingManager
  - HistoryManager
end note

note right of RegServices
  **Regulatory Services:**
  - SENASA Validator
  - StudBook Validator
  - FEI Validator
  - Circuit Breakers
  - Fallback graceful
end note

note right of PGPrimary
  **CRUD Operations:**
  - INSERT identificadores
  - UPDATE identificadores
  - Soft DELETE
  - Optimistic locking
  - Append-only historial
end note

note right of Scheduler
  **Job Scheduler:**
  - Batch re-verification
  - Every 12 months
  - Distributed locks
  - Retry logic
end note

@enduml
```

### 3.2. Flujos de Datos Críticos para Performance

| Flujo | Componentes Involucrados | Latencia Target | Bottleneck Potencial |
|-------|--------------------------|-----------------|----------------------|
| **F01: Vinculación completa** | Gateway → UMA → RegServices → SHUGO → PG → KIZUSHI → NOTIFY | < 2500ms p95 | SENASA/Stud Book/FEI APIs, UMA-05 ML |
| **F02: Verificación regulatoria** | UMA → SENASA + Stud Book + FEI (paralelo) | < 2000ms p95 | External API latency |
| **F03: Actualización con optimistic locking** | UMA → PG (UPDATE + version check) | < 500ms p95 | Contention en campo version |
| **F04: Desvinculación segura** | UMA → PG (soft delete + historial) | < 600ms p95 | Append-only triggers |
| **F05: Re-verificación batch** | Scheduler → UMA → SENASA/Stud Book/FEI | < 10000ms para 50 IDs | Batch processing + external APIs |
| **F06: Consulta historial** | UMA → PG (read replica) | < 500ms p95 | Query complexity |
| **F07: Detección duplicados fuzzy** | UMA → UMA-05 (ML) | < 500ms p95 | ML inference |
| **F08: Circuit breaker state check** | UMA → Redis | < 5ms p95 | Redis latency |
| **F09: Optimistic lock check** | PG (SELECT version + UPDATE) | < 10ms p95 | DB latency |
| **F10: Append-only write** | PG (INSERT + trigger) | < 20ms p95 | Trigger overhead |
| **F11: Publicación de eventos** | UMA → Kafka | < 20ms p95 | Kafka producer latency |
| **F12: Sellado criptográfico** | UMA → KIZUSHI → S3 | < 500ms p95 | PQC signing + WORM storage |
| **F13: Notificaciones regulatorias** | UMA → SENASA + Stud Book + FEI + NOTIFY + OMOTE | < 500ms p95 | External API latency |
| **F14: Cache hit regulatorio** | UMA → Redis | < 5ms p95 | Redis latency |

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

**Configuración óptima:**

```yaml
# kong.yml - UC04 specific
services:
  - name: uma-identificadores-service
    url: http://uma-cluster:3000
    routes:
      - name: uma-identificadores-routes
        paths:
          - /v1/equinos/*/identificadores
        methods:
          - POST
          - GET
          - PATCH
          - DELETE
    plugins:
      - name: rate-limiting
        config:
          minute: 100  # Más permisivo que UC03 (50)
          policy: redis
          redis_host: redis-cache
          redis_port: 6379
      - name: jwt
        config:
          key_claim_name: iss
          claims_to_verify:
            - exp
      - name: cors
        config:
          origins:
            - https://app.hayate.io
          methods:
            - POST
            - GET
            - PATCH
            - DELETE
          headers:
            - Authorization
            - Content-Type
            - X-Hayate-Tenant-Id
            - X-Idempotency-Key
```

### 4.2. UMA Service (Node.js + TypeScript)

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Request handling** | < 2000ms | 1200ms | 1800ms | 2000ms | 1,200 req/s | < 0.1% |
| **CRUD logic execution** | < 1500ms | 900ms | 1300ms | 1500ms | 1,500 req/s | < 0.1% |
| **Validation (input + business rules)** | < 50ms | 25ms | 45ms | 50ms | 5,000 req/s | < 0.01% |
| **Optimistic locking check** | < 10ms | 5ms | 8ms | 10ms | 10,000 ops/s | < 0.01% |
| **Event emission** | < 20ms | 10ms | 18ms | 20ms | 5,000 req/s | < 0.01% |
| **Response serialization** | < 5ms | 2ms | 4ms | 5ms | 20,000 req/s | < 0.01% |

**Optimizaciones aplicadas:**

```typescript
// uma-crud-service.ts - Optimizaciones de performance para UC04
import cluster from 'cluster';
import os from 'os';

// Cluster mode para multi-core
if (cluster.isPrimary) {
  const numCPUs = os.cpus().length;
  for (let i = 0; i < numCPUs; i++) {
    cluster.fork();
  }
} else {
  // Worker process
  const app = express();
  
  // Connection pooling para PostgreSQL
  const pool = new Pool({
    max: 20,
    idleTimeoutMillis: 30000,
    connectionTimeoutMillis: 2000,
  });
  
  // Redis client con pooling
  const redis = new Redis({
    maxRetriesPerRequest: 3,
    enableReadyCheck: true,
    retryStrategy: (times) => Math.min(times * 50, 2000),
  });
  
  // Kafka producer con batching
  const producer = kafka.producer({
    allowAutoTopicCreation: true,
    batch: {
      numMessages: 100,
      maxWaitTime: 100,
    },
  });
  
  // Regulatory validators con circuit breakers
  const senasaValidator = new SENASAValidator({
    circuitBreaker: {
      threshold: 5,
      timeout: 30000,
      resetTimeout: 60000
    }
  });
  
  // Cache de validaciones regulatorias (24h TTL)
  const regulatoryCache = new NodeCache({
    stdTTL: 86400, // 24 horas
    checkperiod: 3600,
    useClones: false,
  });
  
  // Optimistic locking middleware
  app.use((req, res, next) => {
    if (req.method === 'PATCH' || req.method === 'DELETE') {
      const expectedVersion = req.body.version;
      if (expectedVersion !== undefined) {
        req.optimisticLockVersion = expectedVersion;
      }
    }
    next();
  });
  
  // Batch processing para re-verificación
  app.post('/internal/reverify-batch', async (req, res) => {
    const batchSize = req.body.batchSize || 50;
    const maxConcurrent = req.body.maxConcurrent || 10;
    
    const identificadores = await identificadorRepo.findAllConReVerificacionVencida(batchSize);
    
    const results = await PromisePool
      .withConcurrency(maxConcurrent)
      .for(identificadores)
      .process(async (identificador) => {
        return await reVerifyManager.reVerifyIdentifier(identificador);
      });
    
    res.json({ processed: results.length });
  });
  
  app.listen(3000);
}
```

### 4.3. CRUD Managers

| Manager | Métrica | Target | p50 | p95 | p99 | Throughput |
|---------|---------|--------|-----|-----|-----|------------|
| **LinkingManager** | Vinculación completa | < 100ms | 50ms | 90ms | 100ms | 2,000 ops/s |
| **VerifyingManager** | Verificación con organismo | < 2000ms | 1000ms | 1800ms | 2000ms | 100 ops/s |
| **UpdatingManager** | Actualización de datos | < 100ms | 50ms | 90ms | 100ms | 2,000 ops/s |
| **UnlinkingManager** | Desvinculación segura | < 200ms | 100ms | 180ms | 200ms | 1,000 ops/s |
| **ReVerifyingManager** | Re-verificación individual | < 2000ms | 1000ms | 1800ms | 2000ms | 100 ops/s |
| **HistoryManager** | Consulta de historial | < 100ms | 50ms | 90ms | 100ms | 2,000 ops/s |

### 4.4. Regulatory Services (SENASA, Stud Book, FEI)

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

**Estrategia de circuit breaker:**

```typescript
// regulatory-validator.service.ts - Circuit breaker pattern
import { CircuitBreaker, FallbackPolicy } from 'cockatiel';

export class RegulatoryValidator {
  private senasaBreaker: CircuitBreaker;
  private studbookBreaker: CircuitBreaker;
  private feiBreaker: CircuitBreaker;
  private regulatoryCache: NodeCache;
  
  constructor(private redis: Redis) {
    this.senasaBreaker = new CircuitBreaker()
      .handleAll()
      .circuitBreaker({
        duration: 30000,
        threshold: 0.5,
        samplingDuration: 10000
      });
    
    // Similar para studbookBreaker y feiBreaker
    
    this.regulatoryCache = new NodeCache({
      stdTTL: 86400, // 24 horas
      checkperiod: 3600,
    });
  }
  
  public async validateWithSENASA(microchip: Microchip): Promise<Result<SENASAResponse, Error>> {
    // 1. Check cache first
    const cacheKey = `regulatory:senasa:${microchip.valor}`;
    const cached = await this.regulatoryCache.get(cacheKey);
    if (cached) {
      return Result.ok(cached);
    }
    
    // 2. Check circuit breaker state in Redis
    const cbState = await this.redis.get(`circuit_breaker:SENASA`);
    if (cbState === 'OPEN') {
      return this.fallbackGraceful(microchip, 'Circuit breaker abierto');
    }
    
    try {
      const response = await this.senasaBreaker.execute(() => 
        fetch(`${SENASA_BASE_URL}/v1/microchips/verificar`, {
          method: 'POST',
          signal: AbortSignal.timeout(2000),
          headers: {
            'Authorization': `Bearer ${this.getSENASAToken()}`,
            'X-Payload-Signature': this.signPayload(microchip.valor),
            'X-Request-Nonce': crypto.randomUUID(),
            'Content-Type': 'application/json'
          },
          body: JSON.stringify({ microchip: microchip.valor })
        })
      );
      
      if (!response.ok) {
        return Result.fail(new SENASAValidationError(response.status));
      }
      
      const data = await response.json();
      
      // 3. Cache successful response
      await this.regulatoryCache.set(cacheKey, data);
      await this.redis.set(`circuit_breaker:SENASA`, 'CLOSED', 'EX', 60);
      
      return Result.ok(data);
    } catch (error) {
      // 4. Fallback graceful
      return this.fallbackGraceful(microchip, error.message);
    }
  }
  
  private async fallbackGraceful(microchip: Microchip, reason: string): Promise<Result<SENASAResponse, Error>> {
    return Result.ok({
      valido: true,
      verificado: false,
      pendiente: true,
      motivo: reason,
      fallbackActivado: true,
      proximaVerificacion: new Date(Date.now() + 24 * 60 * 60 * 1000)
    });
  }
}
```

### 4.5. SHUGO IAM (Authentication + Authorization)

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Token introspection** | < 10ms | 5ms | 8ms | 10ms | 10,000 req/s | < 0.01% |
| **Policy evaluation (OPA)** | < 30ms | 15ms | 25ms | 30ms | 3,000 req/s | < 0.01% |
| **ReBAC check (KIZUNA)** | < 50ms | 25ms | 45ms | 50ms | 2,000 req/s | < 0.01% |
| **Total auth latency** | < 50ms | 25ms | 42ms | 50ms | 2,000 req/s | < 0.01% |

### 4.6. PostgreSQL (Primary + Replica)

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Simple SELECT (by PK)** | < 5ms | 2ms | 4ms | 5ms | 5,000 qps | < 0.01% |
| **Complex SELECT (historial con filtros)** | < 100ms | 50ms | 90ms | 100ms | 500 qps | < 0.01% |
| **INSERT (identificador)** | < 10ms | 5ms | 8ms | 10ms | 2,000 qps | < 0.01% |
| **UPDATE (with optimistic locking)** | < 15ms | 8ms | 12ms | 15ms | 1,500 qps | < 0.01% |
| **Soft DELETE** | < 10ms | 5ms | 8ms | 10ms | 2,000 qps | < 0.01% |
| **Append-only INSERT (historial)** | < 15ms | 8ms | 12ms | 15ms | 1,500 qps | < 0.01% |
| **Optimistic lock conflict** | < 5ms | 2ms | 4ms | 5ms | 10,000 qps | < 0.01% |
| **State transition trigger** | < 2ms | 1ms | 2ms | 3ms | 5,000 tps | < 0.01% |
| **Batch INSERT (re-verificación)** | < 50ms | 25ms | 45ms | 50ms | 500 qps | < 0.01% |

**Configuración óptima de PostgreSQL:**

```postgresql
# postgresql.conf - Optimizaciones de performance para UC04

# Connection settings
max_connections = 200
superuser_reserved_connections = 3

# Memory settings
shared_buffers = 16GB
effective_cache_size = 48GB
work_mem = 256MB
maintenance_work_mem = 2GB
huge_pages = try

# WAL settings
wal_buffers = 64MB
checkpoint_completion_target = 0.9
wal_writer_delay = 200ms
commit_delay = 100
commit_siblings = 5

# Query planner
random_page_cost = 1.1
effective_io_concurrency = 200
default_statistics_target = 200

# Parallelism
max_parallel_workers_per_gather = 4
max_parallel_workers = 8
max_parallel_maintenance_workers = 4

# Append-only optimization
synchronous_commit = on
wal_level = replica

# Logging
log_min_duration_statement = 100
log_checkpoints = on
log_lock_waits = on

# Autovacuum
autovacuum_max_workers = 4
autovacuum_naptime = 30s
autovacuum_vacuum_threshold = 50
autovacuum_analyze_threshold = 50
```

**Índices críticos para UC04:**

```sql
-- Índices para queries frecuentes en UC04

-- Búsqueda por tipo y valor (unicidad global)
CREATE UNIQUE INDEX idx_identificadores_tipo_valor_global 
    ON uma.identificadores(tipo, valor) 
    WHERE deleted_at IS NULL;

-- Búsqueda por equino (CRUD operations)
CREATE INDEX idx_identificadores_equino_id ON uma.identificadores(equino_id);

-- Búsqueda por estado de verificación
CREATE INDEX idx_identificadores_estado_verificacion 
    ON uma.identificadores(estado_verificacion);

-- Búsqueda de identificadores verificados por equino
CREATE INDEX idx_identificadores_verificados 
    ON uma.identificadores(equino_id, estado_verificacion) 
    WHERE estado_verificacion = 'Verificado' AND deleted_at IS NULL;

-- Búsqueda de identificadores pendientes de re-verificación
CREATE INDEX idx_identificadores_pendientes_reverificacion 
    ON uma.identificadores(equino_id, fecha_proxima_reverificacion) 
    WHERE estado_verificacion IN ('Verificado', 'PendienteReVerificacion') 
    AND fecha_proxima_reverificacion <= NOW()
    AND deleted_at IS NULL;

-- Búsqueda de historial por equino (con filtros)
CREATE INDEX idx_historial_identificadores_equino_tipo_fecha 
    ON uma.historial_identificadores(equino_id, tipo_cambio, fecha_cambio DESC);

-- Índices GIN para JSONB metadata
CREATE INDEX idx_identificadores_metadata 
    ON uma.identificadores USING GIN (metadata);
CREATE INDEX idx_historial_datos_nuevos 
    ON uma.historial_identificadores USING GIN (datos_nuevos);
```

### 4.7. Redis Cache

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

**Estrategia de caching para UC04:**

```typescript
// cache-strategy-uc04.ts - Estrategia de caching específica para UC04
class CacheStrategyUC04 {
  private redis: Redis;
  private localCache: Map<string, { value: any; expiresAt: number }>;
  
  private static readonly LOCAL_CACHE_TTL = 60 * 1000; // 1 minuto
  private static readonly REDIS_CACHE_TTL = 5 * 60 * 1000; // 5 minutos
  private static readonly REGULATORY_CACHE_TTL = 24 * 60 * 60 * 1000; // 24 horas
  private static readonly CIRCUIT_BREAKER_CACHE_TTL = 60 * 1000; // 1 minuto
  private static readonly OPTIMISTIC_LOCK_CACHE_TTL = 30 * 1000; // 30 segundos
  
  public async getEquino(equinoId: string): Promise<Equino | null> {
    // Level 1: Local cache
    const localCached = this.localCache.get(`equino:${equinoId}`);
    if (localCached && localCached.expiresAt > Date.now()) {
      return localCached.value;
    }
    
    // Level 2: Redis cache
    const redisCached = await this.redis.get(`equino:${equinoId}`);
    if (redisCached) {
      const equino = JSON.parse(redisCached);
      
      this.localCache.set(`equino:${equinoId}`, {
        value: equino,
        expiresAt: Date.now() + CacheStrategyUC04.LOCAL_CACHE_TTL,
      });
      
      return equino;
    }
    
    // Cache miss
    const equino = await equinoRepository.findById(equinoId);
    if (equino) {
      await this.redis.set(
        `equino:${equinoId}`,
        JSON.stringify(equino),
        'EX',
        CacheStrategyUC04.REDIS_CACHE_TTL / 1000,
      );
      
      this.localCache.set(`equino:${equinoId}`, {
        value: equino,
        expiresAt: Date.now() + CacheStrategyUC04.LOCAL_CACHE_TTL,
      });
    }
    
    return equino;
  }
  
  public async getRegulatoryValidation(tipo: string, valor: string): Promise<any | null> {
    const cached = await this.redis.get(`regulatory:${tipo}:${valor}`);
    if (cached) {
      return JSON.parse(cached);
    }
    return null;
  }
  
  public async getCircuitBreakerState(organismo: string): Promise<string> {
    const state = await this.redis.get(`circuit_breaker:${organismo}`);
    return state || 'CLOSED';
  }
  
  public async acquireDistributedLock(key: string, ttl: number): Promise<boolean> {
    const result = await this.redis.set(`lock:${key}`, '1', 'EX', ttl, 'NX');
    return result === 'OK';
  }
  
  public async releaseDistributedLock(key: string): Promise<void> {
    await this.redis.del(`lock:${key}`);
  }
  
  public async invalidateEquino(equinoId: string): Promise<void> {
    await Promise.all([
      this.redis.del(`equino:${equinoId}`),
      this.redis.del(`equino:identificadores:${equinoId}`),
      this.redis.del(`equino:historial:${equinoId}`),
      this.redis.del(`equino:alertas:${equinoId}`),
    ]);
    
    this.localCache.delete(`equino:${equinoId}`);
  }
}
```

### 4.8. Kafka (Event Streaming)

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Produce (single message)** | < 10ms | 5ms | 8ms | 10ms | 10,000 msg/s | < 0.01% |
| **Produce (batch, 100 messages)** | < 50ms | 25ms | 45ms | 50ms | 2,000 msg/s | < 0.01% |
| **Consume (single message)** | < 20ms | 10ms | 18ms | 20ms | 5,000 msg/s | < 0.01% |
| **End-to-end latency** | < 100ms | 50ms | 80ms | 100ms | 5,000 msg/s | < 0.01% |
| **Consumer lag** | < 1000 messages | 100 | 500 | 1000 | — | — |

**Configuración óptima de Kafka:**

```yaml
# kafka-producer-config.yml - UC04 specific
bootstrap.servers: kafka-1:9092,kafka-2:9092,kafka-3:9092
acks: all
retries: 3
batch.size: 16384
linger.ms: 10
buffer.memory: 33554432
compression.type: lz4
max.in.flight.requests.per.connection: 5
enable.idempotence: true

# kafka-consumer-config.yml - UC04 specific
bootstrap.servers: kafka-1:9092,kafka-2:9092,kafka-3:9092
group.id: uma-identificadores-consumers
auto.offset.reset: earliest
enable.auto.commit: false
max.poll.records: 500
fetch.min.bytes: 1024
fetch.max.wait.ms: 500

# Topics específicos de UC04
topics:
  - name: uma.identificadores.vinculados
    partitions: 12
    replication_factor: 3
    retention_ms: 2592000000  # 30 días
  - name: uma.identificadores.verificados
    partitions: 6
    replication_factor: 3
    retention_ms: 2592000000
  - name: uma.identificadores.actualizados
    partitions: 6
    replication_factor: 3
    retention_ms: 2592000000
  - name: uma.identificadores.desvinculados
    partitions: 3
    replication_factor: 3
    retention_ms: 7776000000  # 90 días
  - name: uma.identificadores.reverificados
    partitions: 6
    replication_factor: 3
    retention_ms: 2592000000
```

### 4.9. KIZUSHI (PQC + LTV)

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **SHA-512 hash calculation** | < 5ms | 2ms | 4ms | 5ms | 10,000 ops/s | < 0.01% |
| **Ed25519 signature** | < 5ms | 2ms | 4ms | 5ms | 10,000 ops/s | < 0.01% |
| **ML-DSA-65 signature** | < 100ms | 50ms | 90ms | 100ms | 1,000 ops/s | < 0.01% |
| **TSA timestamp request** | < 50ms | 25ms | 45ms | 50ms | 2,000 ops/s | < 0.01% |
| **LTV Archive creation** | < 100ms | 50ms | 90ms | 100ms | 1,000 ops/s | < 0.01% |
| **S3 WORM storage** | < 200ms | 100ms | 180ms | 200ms | 500 ops/s | < 0.01% |
| **Total sealing latency** | < 500ms | 250ms | 450ms | 500ms | 500 ops/s | < 0.01% |

### 4.10. UMA-05 (ML Duplicate Detection)

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Duplicate detection (single)** | < 500ms | 250ms | 450ms | 500ms | 100 ops/s | < 1% |
| **Duplicate detection (batch, 10)** | < 2000ms | 1000ms | 1800ms | 2000ms | 50 ops/s | < 1% |
| **ML model inference** | < 300ms | 150ms | 280ms | 300ms | 200 ops/s | < 1% |
| **Similarity score calculation** | < 50ms | 25ms | 45ms | 50ms | 1,000 ops/s | < 0.1% |
| **Cache hit (UMA-05)** | < 5ms | 2ms | 4ms | 5ms | 10,000 ops/s | < 0.01% |

### 4.11. Job Scheduler (Re-verificación Batch)

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Lock acquisition** | < 10ms | 5ms | 8ms | 10ms | 1,000 ops/s | < 0.1% |
| **Batch identification (50 IDs)** | < 100ms | 50ms | 90ms | 100ms | 100 ops/s | < 0.1% |
| **Single re-verification** | < 2000ms | 1000ms | 1800ms | 2000ms | 100 ops/s | < 1% |
| **Batch re-verification (50 IDs)** | < 10000ms | 5000ms | 9000ms | 10000ms | 10 ops/s | < 1% |
| **Lock release** | < 5ms | 2ms | 4ms | 5ms | 2,000 ops/s | < 0.01% |
| **Job scheduling** | < 50ms | 25ms | 45ms | 50ms | 500 ops/s | < 0.1% |

### 4.12. NOTIFY (Notifications)

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Notification to owner** | < 500ms | 250ms | 450ms | 500ms | 50 ops/s | < 0.5% |
| **Notification to coordinator** | < 500ms | 250ms | 450ms | 500ms | 50 ops/s | < 0.5% |
| **Total notification latency** | < 500ms | 250ms | 450ms | 500ms | 50 ops/s | < 0.5% |

### 4.13. OMOTE (Public Profile Update)

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Public profile update** | < 500ms | 250ms | 450ms | 500ms | 50 ops/s | < 0.5% |

---

## 5. Benchmarks por Operación CRUD

### 5.1. Operación: Vinculación de Identificador (POST /v1/equinos/{id}/identificadores)

**Descripción:** Vinculación completa de un nuevo identificador a un equino ya identificado, incluyendo validación regulatoria.

| Escenario | p50 | p95 | p99 | Throughput | Error Rate |
|-----------|-----|-----|-----|------------|------------|
| **Happy path (microchip + UELN)** | 1500ms | 2200ms | 2500ms | 50 req/s | < 0.5% |
| **Solo microchip** | 1200ms | 1800ms | 2000ms | 60 req/s | < 0.5% |
| **Solo UELN** | 1200ms | 1800ms | 2000ms | 60 req/s | < 0.5% |
| **Solo registro FEI** | 1200ms | 1800ms | 2000ms | 60 req/s | < 0.5% |
| **Con UMA-05 duplicate detection** | 1700ms | 2400ms | 2700ms | 45 req/s | < 0.5% |
| **Con fallback regulatorio (SENASA caído)** | 1000ms | 1500ms | 1800ms | 70 req/s | < 1% |
| **Con idempotency key (cache hit)** | 100ms | 200ms | 300ms | 500 req/s | < 0.01% |
| **Con regulatory cache hit** | 800ms | 1200ms | 1500ms | 80 req/s | < 0.5% |

**Breakdown de latencia (Happy Path con microchip + UELN):**

| Fase | Duración p50 | Duración p95 | % del Total |
|------|--------------|--------------|-------------|
| **Autenticación (SHUGO)** | 25ms | 42ms | 1.7% |
| **Autorización (SHUGO)** | 25ms | 42ms | 1.7% |
| **Validación de propietario (HITO)** | 50ms | 90ms | 3.3% |
| **Validación de equino Activo** | 20ms | 25ms | 1.3% |
| **Validación de Legal Hold** | 50ms | 90ms | 3.3% |
| **Validación de formato** | 5ms | 8ms | 0.3% |
| **Verificación de unicidad** | 10ms | 18ms | 0.7% |
| **Detección de duplicados fuzzy (UMA-05)** | 250ms | 450ms | 16.7% |
| **Validación regulatoria (paralelo)** | 1500ms | 1800ms | 100% (max) |
| **Vinculación en BD** | 50ms | 90ms | 3.3% |
| **Persistencia (Unit of Work)** | 60ms | 75ms | 4.0% |
| **Emisión de eventos (Kafka)** | 10ms | 15ms | 0.7% |
| **Sellado criptográfico (KIZUSHI)** | 300ms | 450ms | 20% |
| **Notificaciones a stakeholders** | 300ms | 450ms | 20% |
| **Actualización de perfil público** | 200ms | 400ms | 13.3% |
| **Construcción de response** | 5ms | 10ms | 0.3% |
| **TOTAL** | **1500ms** | **2200ms** | **100%** |

### 5.2. Operación: Verificación de Identificador (POST /v1/equinos/{id}/identificadores/{id}/verify)

| Escenario | p50 | p95 | p99 | Throughput | Error Rate |
|-----------|-----|-----|-----|------------|------------|
| **Verificación con SENASA** | 1000ms | 1800ms | 2000ms | 100 req/s | < 1% |
| **Verificación con Stud Book** | 1200ms | 1800ms | 2000ms | 100 req/s | < 1% |
| **Verificación con FEI** | 1000ms | 1800ms | 2000ms | 100 req/s | < 1% |
| **Verificación con fallback (API caída)** | 50ms | 90ms | 100ms | 2,000 req/s | < 0.1% |
| **Verificación con regulatory cache hit** | 5ms | 10ms | 15ms | 10,000 req/s | < 0.01% |

### 5.3. Operación: Actualización de Identificador (PATCH /v1/equinos/{id}/identificadores/{id})

| Escenario | p50 | p95 | p99 | Throughput | Error Rate |
|-----------|-----|-----|-----|------------|------------|
| **Actualización simple (1 campo)** | 100ms | 180ms | 200ms | 1,000 req/s | < 0.1% |
| **Actualización múltiple (3 campos)** | 150ms | 250ms | 300ms | 800 req/s | < 0.1% |
| **Con optimistic locking conflict** | 200ms | 350ms | 400ms | 500 req/s | < 5% |
| **Con retry after conflict** | 300ms | 500ms | 600ms | 300 req/s | < 1% |
| **Con justificación larga (500 chars)** | 120ms | 200ms | 250ms | 900 req/s | < 0.1% |

### 5.4. Operación: Desvinculación de Identificador (DELETE /v1/equinos/{id}/identificadores/{id})

| Escenario | p50 | p95 | p99 | Throughput | Error Rate |
|-----------|-----|-----|-----|------------|------------|
| **Desvinculación segura (happy path)** | 150ms | 250ms | 300ms | 800 req/s | < 0.1% |
| **Con validación de único ID verificado** | 180ms | 280ms | 350ms | 700 req/s | < 0.1% |
| **Con justificación larga (1000 chars)** | 200ms | 300ms | 350ms | 750 req/s | < 0.1% |
| **Unsafe unlink (único ID verificado)** | 50ms | 90ms | 100ms | 2,000 req/s | 100% (422) |
| **Justificación insuficiente (<50 chars)** | 30ms | 50ms | 60ms | 3,000 req/s | 100% (400) |

### 5.5. Operación: Re-verificación Individual (POST /v1/equinos/{id}/identificadores/{id}/reverify)

| Escenario | p50 | p95 | p99 | Throughput | Error Rate |
|-----------|-----|-----|-----|------------|------------|
| **Re-verificación exitosa** | 1000ms | 1800ms | 2000ms | 100 req/s | < 1% |
| **Re-verificación fallida** | 1000ms | 1800ms | 2000ms | 100 req/s | < 1% |
| **Con organismo no disponible** | 50ms | 90ms | 100ms | 2,000 req/s | < 0.1% |
| **Con cache hit** | 5ms | 10ms | 15ms | 10,000 req/s | < 0.01% |

### 5.6. Operación: Consulta de Historial (GET /v1/equinos/{id}/identificadores/historial)

| Escenario | p50 | p95 | p99 | Throughput | Error Rate |
|-----------|-----|-----|-----|------------|------------|
| **Historial completo (sin filtros)** | 100ms | 180ms | 200ms | 1,000 req/s | < 0.1% |
| **Con filtro por tipo de cambio** | 80ms | 150ms | 180ms | 1,200 req/s | < 0.1% |
| **Con filtro por fecha** | 90ms | 160ms | 200ms | 1,100 req/s | < 0.1% |
| **Con filtro por actor** | 85ms | 155ms | 190ms | 1,150 req/s | < 0.1% |
| **Con múltiples filtros** | 120ms | 200ms | 250ms | 900 req/s | < 0.1% |
| **Con paginación (100 items)** | 150ms | 250ms | 300ms | 800 req/s | < 0.1% |
| **Exportación JSON** | 500ms | 900ms | 1000ms | 200 req/s | < 0.1% |
| **Exportación PDF** | 2000ms | 4000ms | 5000ms | 50 req/s | < 0.5% |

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

**Mitigación:** Rate limiting por identificador (máx 2 requests simultáneos) + distributed lock opcional.

### 6.3. Optimizaciones de Optimistic Locking

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Indexed version field** | -50% check time | B-Tree index on `version` column |
| **Atomic UPDATE with WHERE** | -30% conflict rate | Single atomic operation |
| **Exponential backoff on retry** | -60% contention | 100ms, 200ms, 400ms, 800ms |
| **Rate limiting per identificador** | -80% conflicts | Max 2 concurrent requests per ID |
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
| **Circuit breaker per endpoint** | Mejor granularidad | Separate breakers for SENASA/StudBook/FEI |

---

## 8. Benchmarks de Re-verificación Periódica Batch

### 8.1. Operaciones de Re-verificación Batch

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Job lock acquisition** | < 10ms | 5ms | 8ms | 10ms | 1,000 ops/s | < 0.1% |
| **Batch identification (50 IDs)** | < 100ms | 50ms | 90ms | 100ms | 100 ops/s | < 0.1% |
| **Single re-verification** | < 2000ms | 1000ms | 1800ms | 2000ms | 100 ops/s | < 1% |
| **Batch re-verification (50 IDs)** | < 10000ms | 5000ms | 9000ms | 10000ms | 10 ops/s | < 1% |
| **Batch re-verification (100 IDs)** | < 20000ms | 10000ms | 18000ms | 20000ms | 5 ops/s | < 1% |
| **Batch re-verification (500 IDs)** | < 100000ms | 50000ms | 90000ms | 100000ms | 1 op/s | < 1% |
| **Job lock release** | < 5ms | 2ms | 4ms | 5ms | 2,000 ops/s | < 0.01% |

### 8.2. Escalabilidad de Batch Processing

| Batch Size | Concurrent Workers | Total Time | Throughput | Resource Usage |
|------------|-------------------|------------|------------|----------------|
| **50 IDs** | 10 | 10s | 5 IDs/s | CPU: 30%, Memory: 2GB |
| **100 IDs** | 10 | 20s | 5 IDs/s | CPU: 40%, Memory: 3GB |
| **500 IDs** | 20 | 100s | 5 IDs/s | CPU: 60%, Memory: 6GB |
| **1000 IDs** | 20 | 200s | 5 IDs/s | CPU: 70%, Memory: 8GB |
| **5000 IDs** | 50 | 1000s | 5 IDs/s | CPU: 90%, Memory: 16GB |

### 8.3. Optimizaciones de Batch Processing

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Parallel processing** | -70% total time | Promise.all con max concurrency |
| **Regulatory cache reuse** | -50% API calls | Cache hit for same organism |
| **Batch DB updates** | -60% DB latency | Multi-row UPDATE statements |
| **Batch event publishing** | -50% Kafka latency | Single batch produce |
| **Distributed workers** | -80% total time | Multiple job instances |
| **Progressive batch size** | -30% memory usage | Start small, scale up |

---

## 9. Benchmarks de Append-Only Tables

### 9.1. Operaciones de Escritura Append-Only

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **INSERT historial_identificadores** | < 15ms | 8ms | 12ms | 15ms | 1,500 ops/s | < 0.01% |
| **Trigger execution (append-only)** | < 2ms | 1ms | 2ms | 3ms | 5,000 ops/s | < 0.01% |
| **Batch INSERT (5 rows)** | < 50ms | 25ms | 45ms | 50ms | 500 ops/s | < 0.01% |
| **Batch INSERT (10 rows)** | < 80ms | 40ms | 70ms | 80ms | 300 ops/s | < 0.01% |
| **Total append-only writes** | < 30ms | 15ms | 25ms | 30ms | 1,000 ops/s | < 0.01% |

### 9.2. Optimizaciones de Append-Only Tables

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Batch inserts** | -40% latency | Multiple INSERTs in single transaction |
| **Partitioning by date** | -30% query time | Monthly partitions for old data |
| **Index optimization** | -50% query time | Partial indexes for active records |
| **Trigger optimization** | -20% overhead | Minimal trigger logic, async logging |
| **Write-ahead logging** | -30% write latency | WAL optimization |

---

## 10. Benchmarks de Fallback Regulatorio

### 10.1. Operaciones de Fallback

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Circuit breaker check** | < 5ms | 2ms | 4ms | 5ms | 10,000 ops/s | < 0.01% |
| **Local validation** | < 10ms | 5ms | 8ms | 10ms | 2,000 ops/s | < 0.01% |
| **Fallback flag setting** | < 5ms | 2ms | 4ms | 5ms | 10,000 ops/s | < 0.01% |
| **Re-verificación scheduling** | < 50ms | 25ms | 45ms | 50ms | 500 ops/s | < 0.1% |
| **Total fallback latency** | < 50ms | 25ms | 45ms | 50ms | 2,000 ops/s | < 0.1% |

### 10.2. Impacto del Fallback en Performance

| Escenario | Latencia Total | Throughput | Error Rate |
|-----------|----------------|------------|------------|
| **API disponible (normal)** | 2000ms | 100 req/s | < 1% |
| **API lenta (timeout cercano)** | 2000ms | 100 req/s | < 5% |
| **API caída (circuit breaker abierto)** | 50ms | 2,000 req/s | < 0.1% |
| **API caída (fallback activado)** | 50ms | 2,000 req/s | < 0.1% |
| **API inestable (circuit breaker oscilando)** | 1000ms | 200 req/s | < 5% |

### 10.3. Optimizaciones de Fallback

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Circuit breaker state caching** | -80% check latency | Redis cache with 1s TTL |
| **Fast local validation** | -50% fallback latency | Pre-compiled regex patterns |
| **Async re-scheduling** | No bloquea request | Background job scheduling |
| **Fallback response caching** | -90% repeated calls | Cache fallback responses |

---

## 11. Benchmarks de Integración UMA-05 (ML)

### 11.1. Operaciones de Detección de Duplicados

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Single duplicate detection** | < 500ms | 250ms | 450ms | 500ms | 100 ops/s | < 1% |
| **Batch detection (10 IDs)** | < 2000ms | 1000ms | 1800ms | 2000ms | 50 ops/s | < 1% |
| **ML model inference** | < 300ms | 150ms | 280ms | 300ms | 200 ops/s | < 1% |
| **Similarity score calculation** | < 50ms | 25ms | 45ms | 50ms | 1,000 ops/s | < 0.1% |
| **Cache hit (UMA-05)** | < 5ms | 2ms | 4ms | 5ms | 10,000 ops/s | < 0.01% |
| **Cache miss (UMA-05)** | < 500ms | 250ms | 450ms | 500ms | 100 ops/s | < 1% |

### 11.2. Impacto de UMA-05 en Performance Total

| Escenario | Latencia Adicional | Throughput Impact |
|-----------|-------------------|-------------------|
| **UMA-05 disponible + cache hit** | +5ms | -0.5% |
| **UMA-05 disponible + cache miss** | +500ms | -25% |
| **UMA-05 lenta (timeout cercano)** | +500ms | -25% |
| **UMA-05 caída (fallback local)** | +50ms | -5% |

### 11.3. Optimizaciones de UMA-05 Integration

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **ML model caching** | -50% inference time | GPU memory caching |
| **Batch processing** | -60% total time | Process multiple IDs in single call |
| **Async detection** | No bloquea request | Background job |
| **Similarity threshold tuning** | -30% false positives | Configurable threshold |
| **Result caching** | -90% repeated calls | Redis cache with 1h TTL |

---

## 12. Benchmarks de Base de Datos

### 12.1. PostgreSQL Benchmarks

**Herramienta:** pgbench

**Configuración de prueba:**

```bash
# Inicializar base de datos de prueba
pgbench -i -s 100 hayate_benchmark

# Ejecutar benchmark (read-only)
pgbench -c 50 -j 4 -T 300 -R 100 -n hayate_benchmark

# Ejecutar benchmark (CRUD operations)
pgbench -c 50 -j 4 -T 300 -R 50 hayate_benchmark
```

**Resultados esperados:**

| Escenario | TPS | Latency avg | Latency p95 | Latency p99 |
|-----------|-----|-------------|-------------|-------------|
| **Read-only (simple SELECT)** | 5,000 tps | 10ms | 15ms | 20ms |
| **Read-only (historial con filtros)** | 1,000 tps | 50ms | 90ms | 100ms |
| **CRUD INSERT (identificador)** | 2,000 tps | 10ms | 15ms | 20ms |
| **CRUD UPDATE (with optimistic locking)** | 1,500 tps | 15ms | 25ms | 30ms |
| **CRUD Soft DELETE** | 2,000 tps | 10ms | 15ms | 20ms |
| **Append-only INSERT (historial)** | 1,500 tps | 15ms | 25ms | 30ms |
| **Batch INSERT (5 rows)** | 500 tps | 50ms | 90ms | 100ms |
| **Optimistic locking conflict** | 1,500 tps | 15ms | 25ms | 30ms |
| **State transition trigger** | 5,000 tps | 2ms | 3ms | 5ms |

### 12.2. Query Performance Benchmarks

| Query | Plan | Rows | Time (p50) | Time (p95) | Index Used |
|-------|------|------|------------|------------|------------|
| **SELECT * FROM identificadores WHERE id = $1** | Index Scan | 1 | 2ms | 4ms | idx_identificadores_pkey |
| **SELECT * FROM identificadores WHERE equino_id = $1 AND deleted_at IS NULL** | Index Scan | 10 | 10ms | 20ms | idx_identificadores_equino_id |
| **SELECT * FROM identificadores WHERE tipo = $1 AND valor = $2 AND deleted_at IS NULL** | Index Scan | 1 | 5ms | 10ms | idx_identificadores_tipo_valor_global |
| **SELECT * FROM identificadores WHERE estado_verificacion = 'Verificado' AND deleted_at IS NULL** | Index Scan | 100 | 15ms | 30ms | idx_identificadores_estado_verificacion |
| **SELECT * FROM identificadores WHERE fecha_proxima_reverificacion <= NOW() AND deleted_at IS NULL** | Index Scan | 50 | 20ms | 40ms | idx_identificadores_fecha_proxima_reverificacion |
| **SELECT * FROM historial_identificadores WHERE equino_id = $1 ORDER BY fecha_cambio DESC LIMIT 100** | Index Scan | 100 | 50ms | 90ms | idx_historial_identificadores_equino_tipo_fecha |
| **SELECT * FROM historial_identificadores WHERE identificador_id = $1 AND tipo_cambio = $2** | Index Scan | 10 | 15ms | 30ms | idx_historial_identificadores_identificador_id |
| **UPDATE identificadores SET estado_verificacion = $1, version = version + 1 WHERE id = $2 AND version = $3** | Index Scan + Update | 1 | 15ms | 25ms | idx_identificadores_pkey + optimistic locking |
| **INSERT INTO historial_identificadores ...** | Append | 1 | 8ms | 12ms | idx_historial_identificadores_equino_id |

### 12.3. Optimizaciones de Query

**Antes de optimización:**

```sql
-- Query lenta: 500ms
SELECT i.*, h.*, oc.nombre
FROM uma.identificadores i
LEFT JOIN uma.historial_identificadores h ON i.id = h.identificador_id
LEFT JOIN uma.organismos_certificadores oc ON i.organismo_certificador_id = oc.id
WHERE i.equino_id = '550e8400-...'
ORDER BY h.fecha_cambio DESC;
```

**Después de optimización:**

```sql
-- Query optimizada: 50ms
WITH equino_identificadores AS (
    SELECT id, tipo, valor, estado_verificacion, organismo_certificador_id, 
           fecha_vinculacion, fecha_verificacion, version
    FROM uma.identificadores
    WHERE equino_id = '550e8400-...' AND deleted_at IS NULL
),
identificador_historial AS (
    SELECT identificador_id, tipo_cambio, fecha_cambio, actor_did
    FROM uma.historial_identificadores
    WHERE identificador_id IN (SELECT id FROM equino_identificadores)
    ORDER BY fecha_cambio DESC
    LIMIT 100
),
organismos AS (
    SELECT id, nombre
    FROM uma.organismos_certificadores
    WHERE id IN (SELECT organismo_certificador_id FROM equino_identificadores)
)
SELECT 
    ei.*,
    ih.tipo_cambio,
    ih.fecha_cambio,
    ih.actor_did,
    o.nombre AS organismo_nombre
FROM equino_identificadores ei
LEFT JOIN identificador_historial ih ON ei.id = ih.identificador_id
LEFT JOIN organismos o ON ei.organismo_certificador_id = o.id
ORDER BY ih.fecha_cambio DESC;
```

**Mejora:** 500ms → 50ms (10x faster)

---

## 13. Benchmarks de Cache (Redis)

### 13.1. Redis Benchmarks

**Herramienta:** redis-benchmark

**Configuración de prueba:**

```bash
# Benchmark de operaciones básicas
redis-benchmark -h redis-cache -p 6379 -c 100 -n 100000 -t get,set

# Benchmark de operaciones con JSON
redis-benchmark -h redis-cache -p 6379 -c 100 -n 100000 -t get,set -d 5120

# Benchmark de operaciones específicas de UC04
redis-benchmark -h redis-cache -p 6379 -c 100 -n 10000 -t get,set -d 10240
```

**Resultados esperados:**

| Operación | Ops/sec | Latency avg | Latency p95 | Latency p99 |
|-----------|---------|-------------|-------------|-------------|
| **SET (simple key)** | 80,000 ops/s | 1.2ms | 1.8ms | 2.5ms |
| **GET (simple key)** | 90,000 ops/s | 1.0ms | 1.5ms | 2.0ms |
| **SET (5KB JSON)** | 50,000 ops/s | 2.0ms | 3.0ms | 4.0ms |
| **GET (5KB JSON)** | 60,000 ops/s | 1.5ms | 2.5ms | 3.5ms |
| **SET (10KB JSON - Identificador)** | 30,000 ops/s | 3.0ms | 5.0ms | 7.0ms |
| **GET (10KB JSON - Identificador)** | 40,000 ops/s | 2.5ms | 4.0ms | 6.0ms |
| **DEL (simple key)** | 85,000 ops/s | 1.1ms | 1.7ms | 2.3ms |
| **EXPIRE** | 80,000 ops/s | 1.2ms | 1.8ms | 2.5ms |
| **TTL** | 85,000 ops/s | 1.1ms | 1.7ms | 2.3ms |
| **Circuit breaker state check** | 100,000 ops/s | 0.8ms | 1.2ms | 1.8ms |
| **Distributed lock acquire** | 20,000 ops/s | 5.0ms | 8.0ms | 10.0ms |
| **Distributed lock release** | 30,000 ops/s | 3.0ms | 5.0ms | 7.0ms |
| **Regulatory cache hit** | 80,000 ops/s | 1.2ms | 1.8ms | 2.5ms |

### 13.2. Cache Hit Rate Benchmarks

| Escenario | Cache Hit Rate | Avg Latency | p95 Latency |
|-----------|----------------|-------------|-------------|
| **Cold cache (0% hit rate)** | 0% | 50ms | 100ms |
| **Warm cache (50% hit rate)** | 50% | 25ms | 50ms |
| **Hot cache (90% hit rate)** | 90% | 10ms | 20ms |
| **Perfect cache (100% hit rate)** | 100% | 5ms | 10ms |

### 13.3. Estrategia para Maximizar Cache Hit Rate

1. **Pre-warming:** Cargar datos frecuentes en cache antes de picos de tráfico
2. **TTL dinámico:** Ajustar TTL basado en frecuencia de acceso
3. **Cache-aside pattern:** Leer de cache, si miss, leer de DB y populate cache
4. **Write-through:** Escribir en cache y DB simultáneamente
5. **Invalidación selectiva:** Invalidar solo caches afectados por cambios
6. **Regulatory cache:** TTL largo (24h) para validaciones SENASA/Stud Book/FEI
7. **Circuit breaker cache:** TTL corto (60s) para estados de circuit breaker
8. **UMA-05 cache:** TTL medio (1h) para detección de duplicados

---

## 14. Benchmarks de Event Streaming (Kafka)

### 14.1. Kafka Producer Benchmarks

**Herramienta:** kafka-producer-perf-test

**Configuración de prueba:**

```bash
kafka-producer-perf-test \
  --topic uma.identificadores.vinculados \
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

### 14.2. Kafka Consumer Benchmarks

**Resultados esperados:**

| Configuración | Throughput | Latency avg | Consumer Lag |
|---------------|------------|-------------|--------------|
| **1 consumer, 1 partition** | 10,000 msg/s | 50ms | 100 msgs |
| **3 consumers, 3 partitions** | 30,000 msg/s | 30ms | 50 msgs |
| **6 consumers, 6 partitions** | 50,000 msg/s | 20ms | 20 msgs |
| **12 consumers, 12 partitions** | 80,000 msg/s | 15ms | 10 msgs |

### 14.3. End-to-End Latency

| Escenario | Producer → Consumer Latency |
|-----------|----------------------------|
| **Single message, no batching** | 50ms p95 |
| **Batched messages (100 msgs)** | 100ms p95 |
| **With compression (lz4)** | 120ms p95 |
| **With acks=all** | 150ms p95 |
| **Cross-region replication** | 500ms p95 |

### 14.4. Topics Específicos de UC04

| Topic | Partitions | Replication | Retention | Throughput Target |
|-------|------------|-------------|-----------|-------------------|
| **uma.identificadores.vinculados** | 12 | 3 | 30 días | 1,000 msg/s |
| **uma.identificadores.verificados** | 6 | 3 | 30 días | 500 msg/s |
| **uma.identificadores.actualizados** | 6 | 3 | 30 días | 500 msg/s |
| **uma.identificadores.desvinculados** | 3 | 3 | 90 días | 100 msg/s |
| **uma.identificadores.reverificados** | 6 | 3 | 30 días | 500 msg/s |

---

## 15. Benchmarks de Integraciones Externas

### 15.1. SENASA API

| Métrica | Target | p50 | p95 | p99 | Timeout | Fallback |
|---------|--------|-----|-----|-----|---------|----------|
| **Microchip validation** | < 2000ms | 1000ms | 1800ms | 2000ms | 2000ms | Local validation + flag |
| **Regularization notification** | < 2000ms | 1000ms | 1800ms | 2000ms | 2000ms | Retry + DLQ |
| **Availability** | > 99.5% | — | — | — | — | Circuit breaker |
| **Rate limit** | < 100 req/min | — | — | — | — | Queue + retry |

**Impacto en performance de UC04:**

- **SENASA disponible:** +2000ms a latencia total
- **SENASA caído (circuit breaker abierto):** +0ms (fallback inmediato)
- **SENASA lento (timeout):** +2000ms (luego fallback)

### 15.2. Stud Book API

| Métrica | Target | p50 | p95 | p99 | Timeout | Fallback |
|---------|--------|-----|-----|-----|---------|----------|
| **UELN validation** | < 2000ms | 1200ms | 1800ms | 2000ms | 2000ms | Local validation + flag |
| **Regularization notification** | < 2000ms | 1000ms | 1800ms | 2000ms | 2000ms | Retry + DLQ |
| **Availability** | > 99% | — | — | — | — | Circuit breaker |
| **Rate limit** | < 50 req/min | — | — | — | — | Queue + retry |

### 15.3. FEI API

| Métrica | Target | p50 | p95 | p99 | Timeout | Fallback |
|---------|--------|-----|-----|-----|---------|----------|
| **FEI registry validation** | < 2000ms | 1000ms | 1800ms | 2000ms | 2000ms | Local validation + flag |
| **Regularization notification** | < 2000ms | 1000ms | 1800ms | 2000ms | 2000ms | Retry + DLQ |
| **Availability** | > 99% | — | — | — | — | Circuit breaker |
| **Rate limit** | < 50 req/min | — | — | — | — | Queue + retry |

### 15.4. UMA-05 (ML Duplicate Detection)

| Métrica | Target | p50 | p95 | p99 | Timeout | Fallback |
|---------|--------|-----|-----|-----|---------|----------|
| **Duplicate detection** | < 500ms | 250ms | 450ms | 500ms | 1000ms | Local exact match |
| **Availability** | > 99.5% | — | — | — | — | Circuit breaker |
| **Rate limit** | < 100 req/min | — | — | — | — | Queue + retry |

### 15.5. Validación Regulatoria en Paralelo

| Configuración | Latencia Total | Throughput | Error Rate |
|---------------|----------------|------------|------------|
| **SENASA + Stud Book secuencial** | 4000ms | 25 req/s | < 2% |
| **SENASA + Stud Book + FEI paralelo** | 2000ms | 50 req/s | < 2% |
| **Con circuit breakers abiertos** | 50ms | 2000 req/s | < 0.1% |
| **Con regulatory cache hits** | 5ms | 10000 req/s | < 0.01% |

---

## 16. Benchmarks Criptográficos (PQC + LTV)

### 16.1. Algoritmos Criptográficos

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

### 16.2. Impacto de PQC en Performance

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

### 16.3. LTV Archive Performance

| Operación | Time (p50) | Time (p95) | Time (p99) |
|-----------|------------|------------|------------|
| **LTV Archive creation** | 100ms | 180ms | 200ms |
| **LTV Archive verification** | 50ms | 90ms | 100ms |
| **LTV Archive retrieval** | 200ms | 400ms | 500ms |
| **LTV Archive renewal (5 years)** | 300ms | 600ms | 800ms |

---

## 17. Pruebas de Carga (Load Testing)

### 17.1. Escenario de Carga Normal

**Objetivo:** Validar performance bajo carga esperada en producción.

**Configuración:**

```javascript
// load-test-normal-uc04.js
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
    http_req_duration: ['p(95)<2500', 'p(99)<3500'],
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
  
  // Distribución de operaciones CRUD
  const operation = Math.random();
  
  if (operation < 0.40) {
    // 40% Vinculación
    const payload = JSON.stringify({
      tipo: 'Microchip',
      valor: generateMicrochip(),
      organismo_certificador: 'SENASA',
    });
    
    const res = http.post(
      `https://api.hayate.io/v1/equinos/${getRandomEquinoId()}/identificadores`,
      payload,
      params
    );
    
    check(res, {
      'status is 201': (r) => r.status === 201,
      'duration < 2500ms': (r) => r.timings.duration < 2500,
    });
  } else if (operation < 0.60) {
    // 20% Verificación
    const res = http.post(
      `https://api.hayate.io/v1/equinos/${getRandomEquinoId()}/identificadores/${getRandomIdentificadorId()}/verify`,
      null,
      params
    );
    
    check(res, {
      'status is 200': (r) => r.status === 200,
      'duration < 2000ms': (r) => r.timings.duration < 2000,
    });
  } else if (operation < 0.75) {
    // 15% Actualización
    const payload = JSON.stringify({
      organismo_certificador: 'Nuevo Organismo',
      justificacion: 'Actualización de organismo certificador debido a reestructuración.',
      version: getCurrentVersion(),
    });
    
    const res = http.patch(
      `https://api.hayate.io/v1/equinos/${getRandomEquinoId()}/identificadores/${getRandomIdentificadorId()}`,
      payload,
      params
    );
    
    check(res, {
      'status is 200': (r) => r.status === 200,
      'duration < 500ms': (r) => r.timings.duration < 500,
    });
  } else if (operation < 0.85) {
    // 10% Desvinculación
    const payload = JSON.stringify({
      justificacion: 'Desvinculación debido a reemplazo del dispositivo de identificación original por uno nuevo.',
      motivo: 'IdentificadorObsoleto',
      version: getCurrentVersion(),
    });
    
    const res = http.del(
      `https://api.hayate.io/v1/equinos/${getRandomEquinoId()}/identificadores/${getRandomIdentificadorId()}`,
      payload,
      params
    );
    
    check(res, {
      'status is 200': (r) => r.status === 200,
      'duration < 600ms': (r) => r.timings.duration < 600,
    });
  } else if (operation < 0.95) {
    // 10% Re-verificación
    const res = http.post(
      `https://api.hayate.io/v1/equinos/${getRandomEquinoId()}/identificadores/${getRandomIdentificadorId()}/reverify`,
      null,
      params
    );
    
    check(res, {
      'status is 200': (r) => r.status === 200,
      'duration < 2000ms': (r) => r.timings.duration < 2000,
    });
  } else {
    // 5% Consulta de historial
    const res = http.get(
      `https://api.hayate.io/v1/equinos/${getRandomEquinoId()}/identificadores/historial`,
      params
    );
    
    check(res, {
      'status is 200': (r) => r.status === 200,
      'duration < 500ms': (r) => r.timings.duration < 500,
    });
  }
  
  errorRate.add(res.status !== 200 && res.status !== 201);
  requestDuration.add(res.timings.duration);
  
  sleep(1);
}

function getAuthToken() {
  return 'valid-jwt-token';
}

function generateMicrochip() {
  // Generar microchip válido con checksum Luhn
  const base = '0321234567890';
  const checkDigit = calculateLuhnCheckDigit(base);
  return base + checkDigit;
}

function calculateLuhnCheckDigit(number) {
  let sum = 0;
  let isEven = true;
  
  for (let i = number.length - 1; i >= 0; i--) {
    let digit = parseInt(number[i], 10);
    
    if (isEven) {
      digit *= 2;
      if (digit > 9) {
        digit -= 9;
      }
    }
    
    sum += digit;
    isEven = !isEven;
  }
  
  return (10 - (sum % 10)) % 10;
}

function getRandomEquinoId() {
  return '550e8400-e29b-41d4-a716-446655440000';
}

function getRandomIdentificadorId() {
  return '660e8400-e29b-41d4-a716-446655440001';
}

function getCurrentVersion() {
  return 1;
}
```

**Resultados esperados:**

| Métrica | Target | Resultado Esperado |
|---------|--------|-------------------|
| **Virtual users** | 50 | 50 concurrent users |
| **Requests/second** | 50 req/s | 45-50 req/s |
| **p95 latency** | < 2500ms | 2000-2400ms |
| **p99 latency** | < 3500ms | 3000-3400ms |
| **Error rate** | < 1% | 0.1-0.5% |
| **CPU usage (API)** | < 70% | 50-65% |
| **Memory usage (API)** | < 80% | 60-75% |
| **DB connections** | < 150 | 100-130 |
| **Cache hit rate** | > 80% | 85-90% |
| **Regulatory API calls** | < 60/min | 50-55/min |

### 17.2. Escenario de Carga Pico

**Objetivo:** Validar performance bajo carga 10x superior a la normal.

**Configuración:**

```javascript
// load-test-peak-uc04.js
export const options = {
  stages: [
    { duration: '5m', target: 100 },    // Ramp up to 100 users
    { duration: '15m', target: 500 },   // Ramp up to 500 users (10x)
    { duration: '10m', target: 500 },   // Stay at 500 users
    { duration: '5m', target: 0 },      // Ramp down
  ],
  thresholds: {
    http_req_duration: ['p(95)<3500', 'p(99)<5000'],
    errors: ['rate<0.05'],
  },
};
```

**Resultados esperados:**

| Métrica | Target | Resultado Esperado |
|---------|--------|-------------------|
| **Virtual users** | 500 | 500 concurrent users |
| **Requests/second** | 500 req/s | 450-480 req/s |
| **p95 latency** | < 3500ms | 3000-3400ms |
| **p99 latency** | < 5000ms | 4500-4900ms |
| **Error rate** | < 5% | 1-3% |
| **CPU usage (API)** | < 90% | 80-88% |
| **Auto-scaling triggered** | Yes | 3 → 6 instances |
| **Regulatory API rate limit** | Not reached | 80% of quota |

---

## 18. Pruebas de Estrés (Stress Testing)

### 18.1. Escenario de Estrés: Más Allá del Límite

**Objetivo:** Encontrar el punto de ruptura del sistema.

**Configuración:**

```javascript
// stress-test-uc04.js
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
| **Regulatory APIs** | ~100 req/s | Rate limit, circuit breaker opens | Fallback to local validation |
| **PostgreSQL** | ~500 concurrent writes | Connection pool exhausted, 503 errors | Read replicas + connection pooling |
| **Redis** | ~100,000 ops/s | Memory exhaustion, eviction errors | Cluster mode + memory limit |
| **Kafka** | ~10,000 msg/s | Producer backlog, consumer lag | More partitions + consumers |
| **KIZUSHI** | ~100 seal ops/s | Sealing queue grows, 503 errors | Buffer + async sealing |
| **UMA-05 ML** | ~50 detect ops/s | Inference queue grows, 503 errors | Batch processing + GPU scaling |
| **Job Scheduler** | ~10 batch jobs/s | Lock contention, delayed execution | Distributed locks + sharding |
| **SENASA API** | ~50 req/s | Timeout, circuit breaker opens | Fallback to local validation |
| **Stud Book API** | ~50 req/s | Timeout, circuit breaker opens | Fallback to local validation |
| **FEI API** | ~50 req/s | Timeout, circuit breaker opens | Fallback to local validation |

### 18.2. Escenario de Estrés: Degradación Gradual

**Objetivo:** Validar que el sistema se degrada gracefully bajo carga extrema.

**Métricas de degradación:**

| Carga | Latencia p95 | Error Rate | Throughput | Estado |
|-------|--------------|------------|------------|--------|
| **1x (50 req/s)** | 2000ms | 0.1% | 50 req/s | ✅ Normal |
| **2x (100 req/s)** | 2500ms | 0.5% | 98 req/s | ✅ Acceptable |
| **5x (250 req/s)** | 3000ms | 2% | 240 req/s | ⚠️ Degraded |
| **10x (500 req/s)** | 3500ms | 5% | 480 req/s | ⚠️ Heavily degraded |
| **20x (1000 req/s)** | 4500ms | 15% | 900 req/s | 🔴 Critical |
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

## 19. Pruebas de Spike (Spike Testing)

### 19.1. Escenario de Spike: Tráfico Repentino

**Objetivo:** Validar respuesta del sistema a picos súbitos de tráfico.

**Configuración:**

```javascript
// spike-test-uc04.js
export const options = {
  stages: [
    { duration: '10m', target: 50 },    // Normal load
    { duration: '1m', target: 500 },    // Spike to 500 users (10x)
    { duration: '5m', target: 500 },    // Stay at spike
    { duration: '1m', target: 50 },     // Return to normal
    { duration: '10m', target: 50 },    // Recovery
  ],
  thresholds: {
    http_req_duration: ['p(95)<3500'],
    errors: ['rate<0.10'],
  },
};
```

**Resultados esperados:**

| Fase | Duración | Latencia p95 | Error Rate | Auto-scaling |
|------|----------|--------------|------------|--------------|
| **Normal** | 10 min | 2000ms | 0.1% | 3 instances |
| **Spike onset** | 1 min | 3000ms | 3% | Triggered |
| **Spike steady** | 5 min | 2800ms | 1% | 6 instances |
| **Spike end** | 1 min | 2500ms | 0.5% | Scaling down |
| **Recovery** | 10 min | 2000ms | 0.1% | 3 instances |

**Tiempo de recuperación esperado:** < 5 minutos desde el pico hasta estabilidad.

### 19.2. Escenario de Spike: Campaña de Re-verificación Masiva

**Objetivo:** Simular tráfico de campaña de re-verificación masiva (job scheduler ejecutando batch processing).

**Configuración:**

```javascript
// re-verification-campaign-spike.js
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
| **p95 latency** | 2000ms | 3500ms | 2000ms |
| **Cache hit rate** | 85% | 95% | 85% |
| **DB connections** | 100 | 180 | 100 |
| **Kafka lag** | 100 msgs | 5000 msgs | 100 msgs |
| **Regulatory API calls** | 50/min | 200/min | 50/min |
| **UMA-05 ML calls** | 10/min | 50/min | 10/min |

---

## 20. Pruebas de Resistencia (Endurance Testing)

### 20.1. Escenario de Resistencia: Carga Sostenida

**Objetivo:** Detectar memory leaks, connection leaks y degradation over time.

**Configuración:**

```javascript
// endurance-test-uc04.js
export const options = {
  stages: [
    { duration: '30m', target: 100 },    // Warm up
    { duration: '6h', target: 100 },     // Sustained load (6 hours)
    { duration: '30m', target: 0 },      // Cool down
  ],
  thresholds: {
    http_req_duration: ['p(95)<2500'],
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
| **p95 latency** | 2000ms | 2020ms | 2050ms | 2080ms | ⚠️ Growing |
| **Regulatory API calls** | 50/min | 50/min | 50/min | 50/min | ✅ Stable |
| **UMA-05 ML calls** | 10/min | 10/min | 10/min | 10/min | ✅ Stable |
| **Append-only table size** | 1GB | 1.2GB | 1.4GB | 1.6GB | ⚠️ Growing (expected) |
| **Circuit breaker state** | CLOSED | CLOSED | CLOSED | CLOSED | ✅ Stable |
| **Optimistic lock conflicts** | 0.1% | 0.1% | 0.2% | 0.2% | ✅ Stable |
| **Job scheduler executions** | 0 | 0 | 0 | 0 | ✅ Stable |

**Criterios de éxito:**

- ✅ Memory usage no crece > 10% en 6 horas
- ✅ DB connections no crece > 20% en 6 horas
- ✅ Error rate se mantiene < 1%
- ✅ p95 latency no crece > 50% en 6 horas
- ✅ No hay memory leaks detectados
- ✅ Regulatory API calls se mantienen estables
- ✅ UMA-05 ML calls se mantienen estables
- ✅ Append-only table size crece linealmente (expected)
- ✅ Circuit breaker state se mantiene CLOSED
- ✅ Optimistic lock conflicts se mantienen < 1%

### 20.2. Escenario de Resistencia: Mixed Workload

**Objetivo:** Simular carga de producción real con mix de operaciones CRUD.

**Distribución de operaciones:**

| Operación | % del Tráfico | Throughput Target |
|-----------|---------------|-------------------|
| **POST /v1/equinos/{id}/identificadores (Vincular)** | 20% | 20 req/s |
| **POST /v1/equinos/{id}/identificadores/{id}/verify (Verificar)** | 15% | 15 req/s |
| **PATCH /v1/equinos/{id}/identificadores/{id} (Actualizar)** | 15% | 15 req/s |
| **DELETE /v1/equinos/{id}/identificadores/{id} (Desvincular)** | 5% | 5 req/s |
| **POST /v1/equinos/{id}/identificadores/{id}/reverify (Re-verificar)** | 10% | 10 req/s |
| **GET /v1/equinos/{id}/identificadores/historial (Consultar historial)** | 25% | 25 req/s |
| **GET /v1/equinos/{id}/identificadores (Listar)** | 10% | 10 req/s |

**Configuración:**

```javascript
// mixed-workload-endurance-uc04.js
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
    // Vincular (20%)
    const payload = JSON.stringify({
      tipo: 'Microchip',
      valor: generateMicrochip(),
      organismo_certificador: 'SENASA',
    });
    
    http.post(
      `https://api.hayate.io/v1/equinos/${getRandomEquinoId()}/identificadores`,
      payload,
      { headers: getHeaders() }
    );
  } else if (rand < 0.35) {
    // Verificar (15%)
    http.post(
      `https://api.hayate.io/v1/equinos/${getRandomEquinoId()}/identificadores/${getRandomIdentificadorId()}/verify`,
      null,
      { headers: getHeaders() }
    );
  } else if (rand < 0.50) {
    // Actualizar (15%)
    const payload = JSON.stringify({
      organismo_certificador: 'Nuevo Organismo',
      justificacion: 'Actualización de organismo certificador debido a reestructuración gubernamental del ente regulador.',
      version: getCurrentVersion(),
    });
    
    http.patch(
      `https://api.hayate.io/v1/equinos/${getRandomEquinoId()}/identificadores/${getRandomIdentificadorId()}`,
      payload,
      { headers: getHeaders() }
    );
  } else if (rand < 0.55) {
    // Desvincular (5%)
    const payload = JSON.stringify({
      justificacion: 'Desvinculación debido a reemplazo del dispositivo de identificación original por uno nuevo certificado.',
      motivo: 'IdentificadorObsoleto',
      version: getCurrentVersion(),
    });
    
    http.del(
      `https://api.hayate.io/v1/equinos/${getRandomEquinoId()}/identificadores/${getRandomIdentificadorId()}`,
      payload,
      { headers: getHeaders() }
    );
  } else if (rand < 0.65) {
    // Re-verificar (10%)
    http.post(
      `https://api.hayate.io/v1/equinos/${getRandomEquinoId()}/identificadores/${getRandomIdentificadorId()}/reverify`,
      null,
      { headers: getHeaders() }
    );
  } else if (rand < 0.90) {
    // Consultar historial (25%)
    http.get(
      `https://api.hayate.io/v1/equinos/${getRandomEquinoId()}/identificadores/historial`,
      { headers: getHeaders() }
    );
  } else {
    // Listar identificadores (10%)
    http.get(
      `https://api.hayate.io/v1/equinos/${getRandomEquinoId()}/identificadores`,
      { headers: getHeaders() }
    );
  }
  
  sleep(0.1);
}

function getHeaders() {
  return {
    'Authorization': `Bearer ${getAuthToken()}`,
    'X-Hayate-Tenant-Id': 'tenant-123',
    'Content-Type': 'application/json',
  };
}

function getAuthToken() {
  return 'valid-jwt-token';
}

function generateMicrochip() {
  const base = '0321234567890';
  const checkDigit = calculateLuhnCheckDigit(base);
  return base + checkDigit;
}

function calculateLuhnCheckDigit(number) {
  let sum = 0;
  let isEven = true;
  
  for (let i = number.length - 1; i >= 0; i--) {
    let digit = parseInt(number[i], 10);
    
    if (isEven) {
      digit *= 2;
      if (digit > 9) {
        digit -= 9;
      }
    }
    
    sum += digit;
    isEven = !isEven;
  }
  
  return (10 - (sum % 10)) % 10;
}

function getRandomEquinoId() {
  return '550e8400-e29b-41d4-a716-446655440000';
}

function getRandomIdentificadorId() {
  return '660e8400-e29b-41d4-a716-446655440001';
}

function getCurrentVersion() {
  return 1;
}
```

---

## 21. Optimizaciones de Performance

### 21.1. Optimizaciones Aplicadas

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
| **UMA-05 result caching** | ML service | -90% latency | Media | 🟠 Alta |
| **Optimistic locking** | PostgreSQL | -70% contention | Media | 🔴 Alta |
| **Append-only optimization** | PostgreSQL | -20% write latency | Baja | 🔴 Alta |
| **Async notifications** | NOTIFY | No bloquea | Baja | 🔴 Alta |
| **Batch re-verification** | Job Scheduler | -60% total time | Alta | 🔴 Alta |
| **Distributed workers** | Job Scheduler | -80% total time | Alta | 🟠 Alta |

### 21.2. Impacto Cuantificado de Optimizaciones

**Escenario: Vinculación completa de identificador (POST /v1/equinos/{id}/identificadores)**

| Optimización | Latencia p95 Antes | Latencia p95 Después | Mejora |
|--------------|-------------------|---------------------|--------|
| **Sin optimizaciones** | 6000ms | — | Baseline |
| **+ Connection pooling** | 6000ms | 5500ms | -8% |
| **+ Prepared statements** | 5500ms | 5000ms | -9% |
| **+ Index optimization** | 5000ms | 4000ms | -20% |
| **+ Redis caching** | 4000ms | 3500ms | -12% |
| **+ Regulatory validation caching** | 3500ms | 2800ms | -20% |
| **+ Parallel regulatory validation** | 2800ms | 2200ms | -21% |
| **+ Async event emission** | 2200ms | 2100ms | -5% |
| **+ Async PQC sealing** | 2100ms | 1900ms | -10% |
| **+ Batch inserts (Unit of Work)** | 1900ms | 1700ms | -11% |
| **+ Optimistic locking** | 1700ms | 1600ms | -6% |
| **+ Circuit breakers** | 1600ms | 1500ms | --6% |
| **+ UMA-05 result caching** | 1500ms | 1300ms | --13% |
| **TOTAL** | **6000ms** | **1300ms** | **-78%** |

### 21.3. Código de Ejemplo: Optimización de Validación Regulatoria en Paralelo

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

## 22. Monitoreo y Alertas

### 22.1. Métricas de Performance (OpenTelemetry)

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
| **uma05.detection.duration** | Histogram | ms | Per detection | 30 días |
| **circuit_breaker.state** | Gauge | state | Per breaker | 30 días |
| **optimistic_locking.conflicts** | Counter | conflicts | Per entity | 90 días |
| **append_only.writes** | Counter | writes | Per table | 90 días |
| **crud.operation.duration** | Histogram | ms | Per CRUD operation | 30 días |
| **batch.reverification.duration** | Histogram | ms | Per batch | 30 días |
| **job_scheduler.executions** | Counter | executions | Per job | 90 días |
| **system.cpu.utilization** | Gauge | percentage | Per instance | 90 días |
| **system.memory.utilization** | Gauge | percentage | Per instance | 90 días |

### 22.2. Dashboards de Performance (Grafana)

**Dashboard 1: API Performance**

```json
{
  "dashboard": {
    "title": "UMA-04 API Performance",
    "panels": [
      {
        "title": "Request Rate (req/s)",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(http_server_request_count_total{service=\"uma-identificadores\"}[5m])",
            "legendFormat": "{{method}} {{endpoint}}"
          }
        ]
      },
      {
        "title": "Latency Distribution (ms)",
        "type": "heatmap",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(http_server_duration_bucket{service=\"uma-identificadores\"}[5m]))",
            "legendFormat": "p95 - {{endpoint}}"
          }
        ]
      },
      {
        "title": "CRUD Operations Breakdown",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(crud_operation_duration_count{service=\"uma-identificadores\"}[5m])",
            "legendFormat": "{{operation}}"
          }
        ]
      },
      {
        "title": "Error Rate (%)",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(http_server_request_count_total{service=\"uma-identificadores\",status=~\"5..\"}[5m]) / rate(http_server_request_count_total{service=\"uma-identificadores\"}[5m]) * 100",
            "legendFormat": "{{endpoint}}"
          }
        ]
      },
      {
        "title": "Regulatory API Calls",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(regulatory_api_calls_total{service=\"uma-identificadores\"}[5m])",
            "legendFormat": "{{api}}"
          }
        ]
      }
    ]
  }
}
```

**Dashboard 2: CRUD Operations Performance**

```json
{
  "dashboard": {
    "title": "UMA-04 CRUD Operations Performance",
    "panels": [
      {
        "title": "Vinculación Duration (ms)",
        "type": "graph",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(crud_operation_duration_bucket{operation=\"vincular\"}[5m]))",
            "legendFormat": "p95 vincular"
          }
        ]
      },
      {
        "title": "Verificación Duration (ms)",
        "type": "graph",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(crud_operation_duration_bucket{operation=\"verificar\"}[5m]))",
            "legendFormat": "p95 verificar"
          }
        ]
      },
      {
        "title": "Actualización Duration (ms)",
        "type": "graph",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(crud_operation_duration_bucket{operation=\"actualizar\"}[5m]))",
            "legendFormat": "p95 actualizar"
          }
        ]
      },
      {
        "title": "Desvinculación Duration (ms)",
        "type": "graph",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(crud_operation_duration_bucket{operation=\"desvincular\"}[5m]))",
            "legendFormat": "p95 desvincular"
          }
        ]
      },
      {
        "title": "Re-verificación Duration (ms)",
        "type": "graph",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(crud_operation_duration_bucket{operation=\"reverificar\"}[5m]))",
            "legendFormat": "p95 reverificar"
          }
        ]
      },
      {
        "title": "Consulta Historial Duration (ms)",
        "type": "graph",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(crud_operation_duration_bucket{operation=\"consultar_historial\"}[5m]))",
            "legendFormat": "p95 consultar historial"
          }
        ]
      }
    ]
  }
}
```

**Dashboard 3: Regulatory Integration Performance**

```json
{
  "dashboard": {
    "title": "UMA-04 Regulatory Integration Performance",
    "panels": [
      {
        "title": "SENASA API Latency (ms)",
        "type": "graph",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(regulatory_api_duration_bucket{api=\"senasa\"}[5m]))",
            "legendFormat": "p95 SENASA latency"
          }
        ]
      },
      {
        "title": "Stud Book API Latency (ms)",
        "type": "graph",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(regulatory_api_duration_bucket{api=\"studbook\"}[5m]))",
            "legendFormat": "p95 Stud Book latency"
          }
        ]
      },
      {
        "title": "FEI API Latency (ms)",
        "type": "graph",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(regulatory_api_duration_bucket{api=\"fei\"}[5m]))",
            "legendFormat": "p95 FEI latency"
          }
        ]
      },
      {
        "title": "Circuit Breaker Status",
        "type": "graph",
        "targets": [
          {
            "expr": "circuit_breaker_state{service=\"uma-identificadores\"}",
            "legendFormat": "{{api}} state"
          }
        ]
      },
      {
        "title": "Fallback Activations",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(regulatory_fallback_activations_total{service=\"uma-identificadores\"}[5m])",
            "legendFormat": "{{api}} fallbacks/s"
          }
        ]
      },
      {
        "title": "UMA-05 ML Latency (ms)",
        "type": "graph",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(uma05_detection_duration_bucket[5m]))",
            "legendFormat": "p95 UMA-05 latency"
          }
        ]
      },
      {
        "title": "Regulatory Cache Hit Rate",
        "type": "gauge",
        "targets": [
          {
            "expr": "rate(regulatory_cache_hits_total[5m]) / (rate(regulatory_cache_hits_total[5m]) + rate(regulatory_cache_misses_total[5m])) * 100",
            "legendFormat": "Hit rate %"
          }
        ]
      }
    ]
  }
}
```

**Dashboard 4: Unit of Work Performance**

```json
{
  "dashboard": {
    "title": "UMA-04 Unit of Work Performance",
    "panels": [
      {
        "title": "Transaction Duration (ms)",
        "type": "graph",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(unit_of_work_duration_bucket{service=\"uma-identificadores\"}[5m]))",
            "legendFormat": "p95 transaction time"
          }
        ]
      },
      {
        "title": "Optimistic Locking Conflicts",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(optimistic_locking_conflicts_total{service=\"uma-identificadores\"}[5m])",
            "legendFormat": "Conflicts/s"
          }
        ]
      },
      {
        "title": "Append-Only Writes",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(append_only_writes_total{service=\"uma-identificadores\",table=~\"historial_identificadores\"}[5m])",
            "legendFormat": "{{table}} writes/s"
          }
        ]
      },
      {
        "title": "DB Connection Pool Usage",
        "type": "gauge",
        "targets": [
          {
            "expr": "pgbouncer_pools_server_active_connections{service=\"uma-identificadores\"}",
            "legendFormat": "Active connections"
          }
        ]
      },
      {
        "title": "Batch Re-verification Progress",
        "type": "graph",
        "targets": [
          {
            "expr": "batch_reverification_processed_total{service=\"uma-identificadores\"}",
            "legendFormat": "Processed"
          },
          {
            "expr": "batch_reverification_total_total{service-\"uma-identificadores\"}",
            "legendFormat": "Total"
          }
        ]
      }
    ]
  }
}
```

### 22.3. Alertas de Performance

| Alerta | Condición | Severidad | Acción |
|--------|-----------|-----------|--------|
| **High API latency** | p95 > 2500ms por 5 min | 🟠 Alta | Investigar bottlenecks regulatorios |
| **High error rate** | Error rate > 5% por 5 min | 🔴 Crítica | Rollback si es deploy |
| **Low cache hit rate** | Hit rate < 70% por 10 min | 🟡 Media | Revisar TTL y estrategia |
| **High DB latency** | CRUD operations p95 > 100ms por 5 min | 🟠 Alta | Revisar queries e índices |
| **High Kafka lag** | Consumer lag > 10,000 msgs | 🟠 Alta | Escalar consumers |
| **High KIZUSHI latency** | Sealing p95 > 1000ms | 🟠 Alta | Activar async sealing |
| **High CPU usage** | CPU > 85% por 10 min | 🟠 Alta | Auto-scaling |
| **High memory usage** | Memory > 90% por 10 min | 🔴 Crítica | Auto-scaling + OOM kill |
| **Regulatory API timeout** | SENASA/StudBook/FEI timeout > 50% | 🟡 Media | Circuit breaker |
| **UMA-05 ML slow** | p95 > 1000ms | 🟡 Media | Fallback a detección local |
| **Circuit breaker open** | Estado OPEN por > 5 min | 🟠 Alta | Investigar causa raíz |
| **Optimistic locking conflicts** | Conflicts > 10% de requests | 🟠 Alta | Rate limiting per identificador |
| **Append-only table growth** | Growth > 10GB/day | 🟡 Media | Archiving + partitioning |
| **Unit of Work failures** | Failures > 1% de transactions | 🔴 Crítica | Investigar deadlocks |
| **Job Scheduler failures** | Failures > 5% de ejecuciones | 🟠 Alta | Revisar distributed locks |
| **Batch re-verification slow** | p95 > 15000ms para 50 IDs | 🟠 Alta | Escalar workers |

---

## 23. ADRs de Performance

### 23.1. ADR-PERF-UC04-001: Validación Regulatoria en Paralelo

- **Estado**: ✅ Accepted
- **Contexto:** Las validaciones con SENASA, Stud Book y FEI son independientes y pueden ejecutarse en paralelo para reducir latencia.
- **Decisión:** Usar `Promise.all()` para ejecutar validaciones regulatorias en paralelo.
- **Consecuencias:**
  - ✅ Latencia reducida de 4000ms a 2000ms (-50%)
  - ✅ Mejor uso de recursos
  - ⚠️ Manejo de fallos parciales más complejo
  - ⚠️ Requiere circuit breakers independientes
  - ⚠️ Posible overload de APIs externas

### 23.2. ADR-PERF-UC04-002: Cache de Validaciones Regulatorias (24h TTL)

- **Estado**: ✅ Accepted
- **Contexto:** Las validaciones con SENASA, Stud Book y FEI son costosas (~2000ms) y pueden repetirse para el mismo microchip/UELN/registro.
- **Decisión:** Implementar cache de 24 horas para validaciones regulatorias.
- **Consecuencias:**
  - ✅ Latencia reducida de 2000ms a 5ms para cache hits
  - ✅ Menor carga en APIs externas
  - ✅ Mejor escalabilidad
  - ⚠️ Posible stale data (mitigado con TTL)
  - ⚠️ Requiere invalidación de cache cuando hay cambios
  - ⚠️ Necesita monitoring de cache hit rate

### 23.3. ADR-PERF-UC04-003: Circuit Breakers con Estado en Redis

- **Estado**: ✅ Accepted
- **Contexto:** Las APIs regulatorias pueden fallar o tener latencia alta, causando cascading failures.
- **Decisión:** Implementar circuit breakers con estado almacenado en Redis (TTL 60s) para compartir estado entre instancias.
- **Consecuencias:**
  - ✅ Prevención de cascading failures
  - ✅ Estado compartido entre instancias
  - ✅ Auto-expiración con TTL
  - ⚠️ Requiere Redis disponible
  - ⚠️ Posible pérdida de estado si Redis cae
  - ⚠️ Necesita fallback a estado por defecto

### 23.4. ADR-PERF-UC04-004: Batch Processing para Re-verificación Periódica

- **Estado**: ✅ Accepted
- **Contexto:** La re-verificación periódica cada 12 meses procesa miles de identificadores, lo que puede ser lento si se hace uno por uno.
- **Decisión:** Implementar batch processing con concurrencia configurable (max 10 workers) para re-verificación periódica.
- **Consecuencias:**
  - ✅ Tiempo total reducido de 100000ms a 10000ms para 50 IDs (-90%)
  - ✅ Mejor uso de recursos
  - ✅ Escalabilidad horizontal con múltiples workers
  - ⚠️ Requiere distributed locks para evitar ejecución duplicada
  - ⚠️ Complejidad de manejo de fallos parciales
  - ⚠️ Necesita monitoring de progreso

### 23.5. ADR-PERF-UC04-005: Optimistic Locking para Prevención de Race Conditions

- **Estado**: ✅ Accepted
- **Contexto:** Múltiples coordinadores pueden intentar gestionar el mismo identificador simultáneamente.
- **Decisión:** Implementar optimistic locking con campo `version` en `identificadores`.
- **Consecuencias:**
  - ✅ Prevención de pérdida de actualizaciones
  - ✅ Mejor performance que pessimistic locking
  - ✅ Detección temprana de conflictos
  - ⚠️ Requiere manejo de errores y reintentos
  - ⚠️ Posible frustración de usuario si hay alta contención
  - ⚠️ Necesita rate limiting per identificador

### 23.6. ADR-PERF-UC04-006: Async Event Emission

- **Estado**: ✅ Accepted
- **Contexto:** La emisión de eventos de dominio no debe bloquear la respuesta al cliente.
- **Decisión:** Implementar emisión asíncrona de eventos a Kafka.
- **Consecuencias:**
  - ✅ Respuesta rápida al cliente (< 2500ms)
  - ✅ Resiliencia ante fallos de Kafka
  - ✅ Mejor performance percibida
  - ⚠️ Eventual consistency
  - ⚠️ Requiere retry + DLQ para mensajes asíncronos
  - ⚠️ Necesita monitoring de cola de mensajes

### 23.7. ADR-PERF-UC04-007: Async PQC Sealing

- **Estado**: ✅ Accepted
- **Contexto:** El sellado criptográfico con PQC es costoso (~500ms) y no debe bloquear la respuesta al cliente.
- **Decisión:** Implementar sellado asíncrono con buffer + retry.
- **Consecuencias:**
  - ✅ Respuesta rápida al cliente
  - ✅ Resiliencia ante fallos de KIZUSHI
  - ✅ Mejor performance percibida
  - ⚠️ Eventual consistency
  - ⚠️ Requiere buffer local + DLQ
  - ⚠️ Necesita monitoring de cola de sellado

### 23.8. ADR-PERF-UC04-008: Distributed Locks para Job Scheduler

- **Estado**: ✅ Accepted
- **Contexto:** El Job Scheduler de re-verificación periódica podría ejecutarse múltiples veces simultáneamente en un entorno distribuido.
- **Decisión:** Implementar distributed locks en Redis con TTL de 1 hora para prevenir ejecución duplicada.
- **Consecuencias:**
  - ✅ Prevención de ejecución duplicada
  - ✅ Coordinación entre instancias
  - ✅ Auto-expiración con TTL
  - ⚠️ Requiere Redis disponible
  - ⚠️ Posible pérdida de lock si Redis cae
  - ⚠️ Necesita monitoring de locks

### 23.9. ADR-PERF-UC04-009: Progressive Batch Size para Re-verificación

- **Estado**: ✅ Accepted
- **Contexto:** Procesar miles de identificadores en un solo batch puede causar problemas de memoria y performance.
- **Decisión:** Implementar progressive batch size: empezar con 50 IDs, escalar a 100, 500, 1000 según disponibilidad de recursos.
- **Consecuencias:**
  - ✅ Uso de memoria controlado
  - ✅ Mejor manejo de errores
  - ✅ Escalabilidad gradual
  - ⚠️ Complejidad de implementación
  - ⚠️ Requiere monitoring de recursos
  - ⚠️ Necesita ajuste dinámico de batch size

### 23.10. ADR-PERF-UC04-010: Append-Only Table Partitioning

- **Estado**: ✅ Accepted
- **Contexto:** La tabla `historial_identificadores` crece rápidamente y puede afectar performance de queries.
- **Decisión:** Implementar particionamiento por fecha (mensual) para la tabla `historial_identificadores`.
- **Consecuencias:**
  - ✅ Queries más rápidas (partition pruning)
  - ✅ Archiving más fácil
  - ✅ Backups por partition
  - ⚠️ Complejidad de mantenimiento
  - ⚠️ Requiere job de creación de partitions
  - ⚠️ Necesita monitoring de tamaño de partitions

---

## 24. Riesgos Específicos de Performance

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-PERF-UC04-001** | SENASA/Stud Book/FEI APIs caen durante verificación | 3 | 4 | 12 | Circuit breakers + fallbacks + reconciliation job | Integration Lead |
| **RISK-PERF-UC04-002** | UMA-05 ML service no disponible | 2 | 4 | 8 | Fallback a detección local + alerting | ML Engineer |
| **RISK-PERF-UC04-003** | Job Scheduler no ejecuta re-verificación periódica | 2 | 4 | 8 | Monitoring + alerting + manual fallback | SRE Lead |
| **RISK-PERF-UC04-004** | Optimistic locking contention alta | 3 | 3 | 9 | Rate limiting per identificador + exponential backoff | Architect |
| **RISK-PERF-UC04-005** | Append-only tables crecen demasiado rápido | 3 | 3 | 9 | Archiving + partitioning + monitoring | DBA Lead |
| **RISK-PERF-UC04-006** | Circuit breaker state se pierde al caer Redis | 2 | 4 | 8 | Fallback a estado por defecto + monitoring | SRE Lead |
| **RISK-PERF-UC04-007** | Batch re-verification satura APIs regulatorias | 3 | 4 | 12 | Rate limiting + progressive batch size | Integration Lead |
| **RISK-PERF-UC04-008** | Distributed lock no se libera tras fallo | 2 | 4 | 8 | TTL automático + monitoring | SRE Lead |
| **RISK-PERF-UC04-009** | Cache de validaciones regulatorias queda obsoleto | 3 | 3 | 9 | TTL de 24h + invalidación manual | Integration Lead |
| **RISK-PERF-UC04-010** | Performance degradation por regulatory API latency | 4 | 4 | 16 | Caching + circuit breakers + fallbacks | Integration Lead |

---

## 25. Referencias Cruzadas

### 25.1. Documentos del EPIC 01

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

### 25.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `09_Cryptographic_Standards.md` | Benchmarks de PQC, LTV |
| `Observability_Strategy.md` | Monitoreo y alertas |
| `Disaster_Recovery_Plan.md` | RTO/RPO |
| `FinOps_and_Cloud_Cost_Model.md` | Costos de infraestructura |
| `Compliance_Framework.md` | Marco regulatorio (ISO 11784/11785, UELN, SENASA, FEI) |

### 25.3. Estándares y Herramientas Externas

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
| **ISO 11784/11785** | ISO | https://www.iso.org/standard/16416.html | Microchips de animales |
| **UELN** | WAHO | https://www.waho.org/ | Número de vida universal |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Identificación equina |
| **FEI Regulations** | FEI | https://inside.fei.org/ | Competiciones ecuestres |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **W3C DID Core** | W3C | https://www.w3.org/TR/did-core/ | Identidad descentralizada |
| **RFC 3126** | IETF | https://tools.ietf.org/html/rfc3126 | Long-Term Validation |
| **RFC 3161** | IETF | https://tools.ietf.org/html/rfc3161 | Timestamps |

### 25.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **Load Testing** | k6, Artillery, JMeter, Locust, Gatling | Performance testing |
| **Database Benchmarking** | pgbench, sysbench | DB performance testing |
| **Cache Benchmarking** | redis-benchmark, memtier_benchmark | Cache performance testing |
| **Event Streaming** | kafka-producer-perf-test, kafka-consumer-perf-test | Kafka performance testing |
| **Observability** | OpenTelemetry, Prometheus, Grafana, Datadog, New Relic | Performance monitoring |
| **ML Benchmarking** | Custom scripts, TensorFlow benchmarks | ML performance testing |
| **Circuit Breaker Monitoring** | Resilience4j Dashboard, Custom scripts | Circuit breaker monitoring |
| **Documentation** | Markdown, Git | Versionado |

---

## 26. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-16 | Gastón Ruiz | Creación inicial de benchmarks de performance con arquitectura de referencia, benchmarks por componente (15+), benchmarks por operación CRUD (6), benchmarks específicos (optimistic locking, circuit breakers, batch re-verification, append-only, fallback regulatorio, UMA-05 integration), 4 tipos de pruebas (load, stress, spike, endurance), 20 optimizaciones, monitoreo y alertas, 10 ADRs y 10 riesgos |

---

## 27. Anexos

- **Anexo A:** k6 Load Testing Scripts (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/load-tests-uc04/`)
- **Anexo B:** pgbench Configuration (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/pgbench-config-uc04.sql`)
- **Anexo C:** Redis Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/redis-benchmark-results-uc04.csv`)
- **Anexo D:** Kafka Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/kafka-benchmark-results-uc04.csv`)
- **Anexo E:** PQC Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/pqc-benchmark-results-uc04.csv`)
- **Anexo F:** UMA-05 ML Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/uma05-benchmark-results-uc04.csv`)
- **Anexo G:** Circuit Breaker Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/circuit-breaker-benchmark-results-uc04.csv`)
- **Anexo H:** Batch Re-verification Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/batch-reverification-benchmark-results-uc04.csv`)
- **Anexo I:** Append-Only Table Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/append-only-benchmark-results-uc04.csv`)
- **Anexo J:** Optimistic Locking Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/optimistic-locking-benchmark-results-uc04.csv`)
- **Anexo K:** Grafana Dashboard Templates (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/grafana-dashboards-uc04/`)
- **Anexo L:** Prometheus Alert Rules (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/prometheus-alerts-uc04.yml`)
- **Anexo M:** OpenTelemetry Configuration (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/otel-config-uc04.yml`)
- **Anexo N:** PostgreSQL Configuration (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/postgresql-uc04.conf`)
- **Anexo O:** Redis Configuration (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/redis-uc04.conf`)
- **Anexo P:** Kafka Configuration (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/kafka-uc04.properties`)
- **Anexo Q:** ISO 25010 Performance Efficiency Standard
- **Anexo R:** k6 Documentation (`https://k6.io/docs/`)
- **Anexo S:** OpenTelemetry Specification (`https://opentelemetry.io/docs/`)
- **Anexo T:** ISO 11784/11785 - Microchips de Animales
- **Anexo U:** UELN Standard (WAHO)
- **Anexo V:** SENASA Resolución 211/2019 - Identificación Equina
- **Anexo W:** FEI Regulations
- **Anexo X:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo Y:** W3C DID Core Specification
- **Anexo Z:** RFC 3126 - Long-Term Validation
- **Anexo AA:** RFC 3161 - Timestamps

---

<div align="center">
<i>馬 — "Caballo" — Performance optimizada como pilar del CRUD completo de identificadores en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-04 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>⚡ Este documento contiene los benchmarks de performance específicos del UC UMA-04. Acceso obligatorio para SREs, Performance Engineers, Architects, Legal Counsel y Compliance Officers.</i>
</div>