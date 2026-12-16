# 12_UC_Specific_Performance_Benchmarks — Benchmarks de Performance Específicos del UC UMA-03: Regularizar Identidad Provisional

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-03 — Regularizar Identidad Provisional  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-16  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Benchmarks de Performance — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por SREs, Performance Engineers, Architects, QA Leads, Legal Counsel y auditores de SLA regulatorio  
> **Estándar de Referencia:** ISO 25010 (Performance Efficiency), SPEC, TPC, Load Testing Best Practices, Ley 14.346, SENASA Res. 211/2019  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodología de Benchmarking](#2-metodología-de-benchmarking)
- [3. Arquitectura de Referencia para Benchmarks](#3-arquitectura-de-referencia-para-benchmarks)
- [4. Benchmarks por Componente](#4-benchmarks-por-componente)
- [5. Benchmarks por Operación](#5-benchmarks-por-operación)
- [6. Benchmarks de Unit of Work (Transacción ACID Compleja)](#6-benchmarks-de-unit-of-work-transacción-acid-compleja)
- [7. Benchmarks de Validación Regulatoria](#7-benchmarks-de-validación-regulatoria)
- [8. Benchmarks de Migración de DID](#8-benchmarks-de-migración-de-did)
- [9. Benchmarks de ZKP (Legal Hold Resolution)](#9-benchmarks-de-zkp-legal-hold-resolution)
- [10. Benchmarks de Append-Only Tables](#10-benchmarks-de-append-only-tables)
- [11. Benchmarks de Optimistic Locking](#11-benchmarks-de-optimistic-locking)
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

Este **UC-Specific Performance Benchmarks** define los **targets de performance medibles** y las **estrategias de testing** para el caso de uso **UMA-03: Regularizar Identidad Provisional**. A diferencia de los UCs de creación (UMA-01/02), UC03 implica una **operación de actualización compleja y atómica** con dependencias regulatorias críticas, migración de identidad criptográfica, y gestión de ciclo de vida administrativo.

**Diferencias clave con UMA-01 y UMA-02:**

1. **Unit of Work transaccional**: 6 operaciones en paralelo dentro de una transacción ACID compleja
2. **Validación regulatoria obligatoria**: SENASA (microchip) y Stud Book (UELN) con SLAs externos
3. **Migración de DID criptográfica**: Generación de DID definitivo + publicación en resolver + firma PQC
4. **ZKP para Legal Hold**: Generación de proofs criptográficos (~3000ms) para resolución de denuncias
5. **Append-Only tables**: Escrituras inmutables en `historial_estados`, `did_migracion`, `regularizaciones`
6. **Optimistic Locking**: Contención en campo `version` para prevenir race conditions
7. **Notificaciones regulatorias**: SENASA + Stud Book + NOTIFY + OMOTE en paralelo
8. **Cancelación de alertas en batch**: 4 alertas escalonadas canceladas atómicamente
9. **Resolución de Legal Hold**: Validación con HOUSHI API + desactivación automática
10. **Transición de estado vital**: NN → Activo con preservación de historial completo

### 1.2. Propósito

1. **Definir benchmarks cuantitativos** para cada componente y operación del UC03
2. **Establecer metodologías de testing** reproducibles y automatizables
3. **Identificar bottlenecks** potenciales específicos de UC03 (regulatory APIs, ZKP, ACID complex)
4. **Validar SLAs** con pruebas de carga, estrés, spike y endurance
5. **Optimizar performance** con técnicas específicas (caching, batching, async, circuit breakers)
6. **Monitorear en producción** con métricas y alertas proactivas
7. **Documentar decisiones arquitectónicas** que impactan performance (ADRs)
8. **Gestionar riesgos** de performance con planes de contingencia
9. **Garantizar compliance regulatorio** sin sacrificar performance

### 1.3. Alcance

Este documento cubre:

- ✅ **Benchmarks por componente** (API, Services, DB, Cache, Queue, External, Regulatory)
- ✅ **Benchmarks por operación** (CRUD, validation, crypto, integration, migration, ZKP)
- ✅ **Benchmarks específicos de Unit of Work** (transacción ACID compleja con 6 operaciones)
- ✅ **Benchmarks de validación regulatoria** (SENASA, Stud Book, HOUSHI)
- ✅ **Benchmarks de migración de DID** (generación, publicación, firma PQC)
- ✅ **Benchmarks de ZKP** (proof generation para Legal Hold resolution)
- ✅ **Benchmarks de Append-Only tables** (historial_estados, did_migracion, regularizaciones)
- ✅ **Benchmarks de Optimistic Locking** (contention en campo version)
- ✅ **4 tipos de pruebas** (Load, Stress, Spike, Endurance)
- ✅ **Benchmarks específicos** para PostgreSQL, Redis, Kafka
- ✅ **Benchmarks criptográficos** para PQC (ML-DSA-65, Ed25519, SHA-512)
- ✅ **Benchmarks de integraciones** externas (SENASA, Stud Books, SHUGO, KIZUSHI, HOUSHI, NOTIFY, OMOTE)
- ✅ **Estrategias de optimización** con impacto cuantificado
- ✅ **Monitoreo y alertas** con thresholds específicos
- ✅ **10 ADRs de performance** con justificación técnica
- ✅ **10 riesgos específicos** con mitigaciones

### 1.4. No Alcance

- ❌ Benchmarks de otros UCs (→ sus propios documentos)
- ❌ Benchmarks de infraestructura global (→ `09_NFR_and_Performance_Targets.md`)
- ❌ Optimización de código específico (→ repositorio de código)
- ❌ Configuración de herramientas de monitoreo (→ `Integration_Guide.md`)
- ❌ Benchmarks de UX visual (→ `12_UX_Flows_and_Wireframes.md`)

### 1.5. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `09_NFR_and_Performance_Targets.md` | **Define**: SLAs globales que este documento valida |
| `07_Sequence_Diagram.md` | **Mide**: timings de cada mensaje (124+ mensajes) |
| `08_Final_Class_Design.md` | **Optimiza**: implementación de clases |
| `10_UC_Specific_Data_Model.md` | **Benchmarks**: queries, índices, append-only tables |
| `11_UC_Specific_Security_Threats.md` | **Impacto**: controles de seguridad en performance |
| `03_Activity_Diagram.md` | **Flujos**: actividades con tiempos estimados |
| `05_State_Machine_Diagram.md` | **Estados**: transiciones con durations |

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
| **PB11** | **Regulatory-Aware** | Benchmarks específicos para APIs regulatorias | SENASA, Stud Book, HOUSHI SLAs |
| **PB12** | **Transaction-Aware** | Benchmarks de transacciones ACID complejas | Unit of Work performance |

### 2.2. Herramientas de Benchmarking

| Herramienta | Uso | Ventajas | Limitaciones |
|-------------|-----|----------|--------------|
| **k6** | Load testing de APIs | JavaScript, CI/CD friendly, cloud-native | No soporta browser testing |
| **Artillery** | Load testing de APIs | YAML config, plugins, real-time metrics | Menos flexible que k6 |
| **JMeter** | Load testing tradicional | GUI, muchos protocolos, maduro | Pesado, curva de aprendizaje |
| **Locust** | Load testing distribuido | Python, escalable, web UI | Requiere código Python |
| **Gatling** | Load testing de alto rendimiento | Scala, reports detallados | Curva de aprendizaje Scala |
| **pgbench** | Benchmarking de PostgreSQL | Nativo, simple, efectivo | Solo PostgreSQL |
| **redis-benchmark** | Benchmarking de Redis | Nativo, rápido | Solo Redis |
| **kafka-producer-perf-test** | Benchmarking de Kafka | Nativo, distribuido | Solo Kafka |
| **OpenTelemetry** | Observabilidad distribuida | Vendor-neutral, tracing + metrics + logs | Complejidad de setup |
| **Prometheus + Grafana** | Monitoreo de métricas | Time-series, dashboards, alerting | Requiere infraestructura |
| **Datadog APM** | Application Performance Monitoring | Full-stack, AI-powered, easy setup | Costo, vendor lock-in |
| **New Relic** | Application Performance Monitoring | Full-stack, good UI, integrations | Costo, vendor lock-in |
| **ZKP Benchmark Suite** | Performance de ZKP proofs | Nativo para zk-STARKs | Solo ZKP |
| **PQC Benchmark Suite** | Performance de firmas PQC | Nativo para ML-DSA-65 | Solo PQC |

### 2.3. Ambiente de Benchmarking

**Especificaciones del ambiente de testing:**

| Componente | Especificación | Justificación |
|------------|----------------|---------------|
| **API Servers** | 3x m5.xlarge (4 vCPU, 16GB RAM) | Production-like, HA |
| **PostgreSQL** | 1x r5.2xlarge (8 vCPU, 64GB RAM) | Production primary |
| **PostgreSQL Read Replica** | 1x r5.xlarge (4 vCPU, 32GB RAM) | Read scaling |
| **Redis** | 1x r5.large (2 vCPU, 16GB RAM) | Cache layer |
| **Kafka** | 3x m5.xlarge (4 vCPU, 16GB RAM) | Event streaming HA |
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
@startuml UC03_Performance_Architecture
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Arquitectura de Referencia para Benchmarks — UC03 (疾風)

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
    rectangle "Regulatory Services" as RegServices
}

package "🔐 Auth Layer" {
    rectangle "SHUGO IAM\n(OAuth 2.0 + OIDC)" as SHUGO
    rectangle "Redis Cache\n(Sessions + Tokens)" as RedisAuth
}

package "💾 Data Layer" {
    database "PostgreSQL Primary\n(r5.2xlarge)" as PGPrimary
    database "PostgreSQL Replica\n(r5.xlarge)" as PGReplica
    database "Redis Cache\n(r5.large)" as RedisCache
}

package "📨 Event Layer" {
    rectangle "Kafka Cluster\n(3x m5.xlarge)" as Kafka
    rectangle "KIZUSHI\n(PQC + LTV + DID Resolver)" as KIZUSHI
    rectangle "S3 WORM" as S3
}

package "🔗 External Regulatory Services" {
    rectangle "SENASA API" as SENASA
    rectangle "Stud Book API" as StudBook
    rectangle "HOUSHI API" as HOUSHI
    rectangle "NOTIFY API" as NOTIFY
    rectangle "OMOTE API" as OMOTE
}

LG1 --> Gateway : "50 req/s"
LG2 --> Gateway : "50 req/s"
LG3 --> Gateway : "50 req/s"
LG4 --> Gateway : "50 req/s"
LG5 --> Gateway : "50 req/s"

Gateway --> UMA1 : "Load balanced"
Gateway --> UMA2 : "Load balanced"
Gateway --> UMA3 : "Load balanced"

UMA1 --> RegServices : "Regulatory validation"
UMA1 --> SHUGO : "AuthN/AuthZ"
UMA1 --> RedisAuth : "Token cache"
UMA1 --> PGPrimary : "Write operations (Unit of Work)"
UMA1 --> PGReplica : "Read operations"
UMA1 --> RedisCache : "Data cache"
UMA1 --> Kafka : "Publish events"
UMA1 --> SENASA : "Validate microchip"
UMA1 --> StudBook : "Validate UELN"
UMA1 --> HOUSHI : "Validate/Resolve Legal Hold"
UMA1 --> KIZUSHI : "Publish DID + Seal events"
UMA1 --> NOTIFY : "Cancel alerts + Notify"
UMA1 --> OMOTE : "Update public profile"

Kafka --> KIZUSHI : "Seal events"
KIZUSHI --> S3 : "Store LTV archives"

note right of RegServices
  **Regulatory Services:**
  - SENASA Validator
  - StudBook Validator
  - HOUSHI Validator
  - Circuit breakers
  - Fallback graceful
end note

note right of PGPrimary
  **Unit of Work:**
  - 6 operations in parallel
  - ACID transaction
  - Append-only tables
  - Optimistic locking
end note

note right of KIZUSHI
  **Cryptographic Operations:**
  - DID migration
  - PQC signing (ML-DSA-65)
  - LTV Archive creation
  - WORM storage
end note

@enduml
```

### 3.2. Flujos de Datos Críticos para Performance

| Flujo | Componentes Involucrados | Latencia Target | Bottleneck Potencial |
|-------|--------------------------|-----------------|----------------------|
| **F01: Regularización completa** | Gateway → UMA → RegServices → SHUGO → PG → KIZUSHI → NOTIFY | < 3000ms p95 | SENASA/Stud Book APIs, ZKP generation |
| **F02: Validación regulatoria** | UMA → SENASA → Stud Book | < 2000ms p95 | External API latency |
| **F03: Migración de DID** | UMA → KIZUSHI (resolver) | < 150ms p95 | DID Document creation + publication |
| **F04: Unit of Work (ACID)** | UMA → PostgreSQL (6 ops) | < 80ms p95 | Database write latency |
| **F05: ZKP para Legal Hold** | UMA → HOUSHI → ZKP Library | < 3000ms p95 | ZKP proof generation |
| **F06: Cancelación de alertas** | UMA → NOTIFY (batch) | < 200ms p95 | Scheduler latency |
| **F07: Publicación de eventos** | UMA → Kafka | < 20ms p95 | Kafka producer latency |
| **F08: Sellado criptográfico** | UMA → KIZUSHI → S3 | < 500ms p95 | PQC signing + WORM storage |
| **F09: Notificaciones regulatorias** | UMA → SENASA → Stud Book → NOTIFY → OMOTE | < 500ms p95 | External API latency |
| **F10: Append-Only writes** | UMA → PostgreSQL (historial, did_migracion, regularizaciones) | < 30ms p95 | Database insert latency |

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
# kong.yml - UC03 specific
services:
  - name: uma-regularization-service
    url: http://uma-cluster:3000
    routes:
      - name: uma-regularization-routes
        paths:
          - /v1/equinos/nn/*/regularizar
        methods:
          - POST
    plugins:
      - name: rate-limiting
        config:
          minute: 50  # Más restrictivo que UC01/02 (100/80)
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
          headers:
            - Authorization
            - Content-Type
            - X-Hayate-Tenant-Id
            - X-Idempotency-Key
            - X-Dry-Run
```

### 4.2. UMA Service (Node.js + TypeScript)

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Request handling** | < 2500ms | 1500ms | 2200ms | 2500ms | 1,000 req/s | < 0.1% |
| **Business logic execution** | < 2000ms | 1200ms | 1800ms | 2000ms | 1,200 req/s | < 0.1% |
| **Validation (input + business rules)** | < 50ms | 25ms | 45ms | 50ms | 5,000 req/s | < 0.01% |
| **Unit of Work execution** | < 80ms | 40ms | 70ms | 80ms | 3,000 tps | < 0.01% |
| **Event emission** | < 20ms | 10ms | 18ms | 20ms | 5,000 req/s | < 0.01% |
| **Response serialization** | < 5ms | 2ms | 4ms | 5ms | 20,000 req/s | < 0.01% |

**Optimizaciones aplicadas:**

```typescript
// uma-regularization-service.ts - Optimizaciones de performance para UC03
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
    max: 20, // Máximo 20 conexiones por worker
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
      numMessages: 100, // Batch de 100 mensajes
      maxWaitTime: 100, // Esperar 100ms o hasta 100 mensajes
    },
  });
  
  // Regulatory validators con circuit breakers
  const senasaValidator = new SENASAValidator({
    circuitBreaker: {
      threshold: 5, // 5 fallos consecutivos
      timeout: 30000, // 30 segundos abierto
      resetTimeout: 60000 // 60 segundos semi-abierto
    }
  });
  
  const studbookValidator = new StudBookValidator({
    circuitBreaker: {
      threshold: 5,
      timeout: 30000,
      resetTimeout: 60000
    }
  });
  
  // Middleware de caching
  app.use('/v1/equinos/nn/:id', cacheMiddleware({ ttl: 300 }));
  
  // Gzip compression
  app.use(compression());
  
  // Start server
  app.listen(3000);
}
```

### 4.3. Regulatory Services (SENASA, Stud Book, HOUSHI)

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **SENASA validation** | < 2000ms | 1000ms | 1800ms | 2000ms | 100 req/s | < 1% |
| **Stud Book validation** | < 2000ms | 1200ms | 1800ms | 2000ms | 100 req/s | < 1% |
| **HOUSHI validation** | < 2000ms | 1000ms | 1800ms | 2000ms | 50 req/s | < 1% |
| **ZKP proof generation** | < 3000ms | 1500ms | 2800ms | 3000ms | 10 req/s | < 1% |
| **Circuit breaker activation** | < 100ms | 50ms | 90ms | 100ms | 1,000 req/s | < 0.1% |
| **Fallback to local validation** | < 50ms | 25ms | 45ms | 50ms | 2,000 req/s | < 0.1% |

**Estrategia de circuit breaker:**

```typescript
// regulatory-validator.service.ts - Circuit breaker pattern
import { CircuitBreaker, FallbackPolicy } from 'cockatiel';

export class RegulatoryValidator {
  private senasaBreaker: CircuitBreaker;
  private studbookBreaker: CircuitBreaker;
  private houshiBreaker: CircuitBreaker;
  
  constructor() {
    this.senasaBreaker = new CircuitBreaker()
      .handleAll()
      .circuitBreaker({
        duration: 30000, // 30 segundos abierto
        threshold: 0.5, // 50% fallos
        samplingDuration: 10000 // 10 segundos de muestreo
      });
    
    this.studbookBreaker = new CircuitBreaker()
      .handleAll()
      .circuitBreaker({
        duration: 30000,
        threshold: 0.5,
        samplingDuration: 10000
      });
    
    this.houshiBreaker = new CircuitBreaker()
      .handleAll()
      .circuitBreaker({
        duration: 60000, // 60 segundos para HOUSHI (más crítico)
        threshold: 0.3, // 30% fallos (más sensible)
        samplingDuration: 15000
      });
  }
  
  public async validateWithSENASA(microchip: Microchip): Promise<Result<SENASAResponse, Error>> {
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
      
      return Result.ok(await response.json());
    } catch (error) {
      // Fallback: Marcar como pendiente de verificación
      return Result.ok({ valido: true, verificado: false, pendiente: true });
    }
  }
}
```

### 4.4. SHUGO IAM (Authentication + Authorization)

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Token introspection** | < 10ms | 5ms | 8ms | 10ms | 10,000 req/s | < 0.01% |
| **Policy evaluation (OPA)** | < 30ms | 15ms | 25ms | 30ms | 3,000 req/s | < 0.01% |
| **ReBAC check (KIZUNA)** | < 50ms | 25ms | 45ms | 50ms | 2,000 req/s | < 0.01% |
| **Total auth latency** | < 50ms | 25ms | 42ms | 50ms | 2,000 req/s | < 0.01% |

### 4.5. PostgreSQL (Primary + Replica)

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Simple SELECT (by PK)** | < 5ms | 2ms | 4ms | 5ms | 5,000 qps | < 0.01% |
| **Complex SELECT (joins + filters)** | < 50ms | 20ms | 40ms | 50ms | 1,000 qps | < 0.01% |
| **UPDATE (single row with version check)** | < 10ms | 5ms | 8ms | 10ms | 2,000 qps | < 0.01% |
| **INSERT (single row, append-only)** | < 10ms | 5ms | 8ms | 10ms | 2,000 qps | < 0.01% |
| **Unit of Work (6 operations ACID)** | < 80ms | 40ms | 70ms | 80ms | 300 tps | < 0.01% |
| **Optimistic locking conflict** | < 5ms | 2ms | 4ms | 5ms | 10,000 qps | < 0.01% |
| **Append-only trigger execution** | < 2ms | 1ms | 2ms | 3ms | 5,000 tps | < 0.01% |

**Configuración óptima de PostgreSQL:**

```postgresql
# postgresql.conf - Optimizaciones de performance para UC03

# Connection settings
max_connections = 200
superuser_reserved_connections = 3

# Memory settings
shared_buffers = 16GB  # 25% de RAM total (64GB)
effective_cache_size = 48GB  # 75% de RAM total
work_mem = 256MB  # Para operaciones complejas
maintenance_work_mem = 2GB  # Para VACUUM, CREATE INDEX
huge_pages = try

# WAL settings
wal_buffers = 64MB
checkpoint_completion_target = 0.9
wal_writer_delay = 200ms
commit_delay = 100  # Microsegundos
commit_siblings = 5

# Query planner
random_page_cost = 1.1  # SSD storage
effective_io_concurrency = 200  # SSD storage
default_statistics_target = 200  # Mejor estimación de cardinalidad

# Parallelism
max_parallel_workers_per_gather = 4
max_parallel_workers = 8
max_parallel_maintenance_workers = 4

# Append-only optimization
synchronous_commit = on  # Para tablas de auditoría
wal_level = replica  # Para replicación

# Logging (para debugging de performance)
log_min_duration_statement = 100  # Log queries > 100ms
log_checkpoints = on
log_connections = on
log_disconnections = on
log_lock_waits = on
log_temp_files = 0

# Autovacuum
autovacuum_max_workers = 4
autovacuum_naptime = 30s
autovacuum_vacuum_threshold = 50
autovacuum_analyze_threshold = 50
autovacuum_vacuum_scale_factor = 0.1
autovacuum_analyze_scale_factor = 0.05
```

**Índices críticos para UC03:**

```sql
-- Índices para queries frecuentes en UC03

-- Búsqueda por DID definitivo (único)
CREATE UNIQUE INDEX idx_equinos_did_definitivo ON uma.equinos(did_definitivo);

-- Búsqueda por estado NN (para regularización)
CREATE INDEX idx_equinos_estado_vital_nn ON uma.equinos(estado_vital) WHERE estado_vital = 'NN';

-- Búsqueda por tenant + estado NN (filtro común)
CREATE INDEX idx_equinos_tenant_estado_nn ON uma.equinos(tenant_id, estado_vital) WHERE estado_vital = 'NN';

-- Búsqueda por versión (optimistic locking)
CREATE INDEX idx_equinos_version ON uma.equinos(version);

-- Búsqueda por historial de estados (append-only)
CREATE INDEX idx_historial_estados_equino_id ON uma.historial_estados(equino_id);
CREATE INDEX idx_historial_estados_fecha_transicion ON uma.historial_estados(fecha_transicion DESC);

-- Búsqueda por migración de DID
CREATE INDEX idx_did_migracion_equino_id ON uma.did_migracion(equino_id);
CREATE INDEX idx_did_migracion_did_definitivo ON uma.did_migracion(did_definitivo);

-- Búsqueda por regularización
CREATE INDEX idx_regularizaciones_equino_id ON uma.regularizaciones(equino_id);
CREATE INDEX idx_regularizaciones_fecha ON uma.regularizaciones(fecha_regularizacion DESC);

-- Búsqueda por alertas canceladas
CREATE INDEX idx_alertas_regularizacion_cancelada ON uma.alertas_regularizacion(cancelada) WHERE cancelada = FALSE;

-- Búsqueda por Legal Hold
CREATE INDEX idx_denuncias_asociadas_legal_hold ON uma.denuncias_asociadas(legal_hold_activado);

-- Índices GIN para JSONB metadata
CREATE INDEX idx_identificadores_metadata ON uma.identificadores USING GIN (metadata);
CREATE INDEX idx_regularizaciones_metadata ON uma.regularizaciones USING GIN (metadata);
```

### 4.6. Redis Cache

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **GET (simple key)** | < 1ms | 0.5ms | 0.8ms | 1ms | 50,000 ops/s | < 0.01% |
| **SET (simple key)** | < 1ms | 0.5ms | 0.8ms | 1ms | 50,000 ops/s | < 0.01% |
| **GET (JSON, 5KB)** | < 2ms | 1ms | 1.5ms | 2ms | 30,000 ops/s | < 0.01% |
| **SET (JSON, 5KB)** | < 2ms | 1ms | 1.5ms | 2ms | 30,000 ops/s | < 0.01% |
| **DEL (simple key)** | < 1ms | 0.5ms | 0.8ms | 1ms | 50,000 ops/s | < 0.01% |
| **TTL check** | < 1ms | 0.5ms | 0.8ms | 1ms | 50,000 ops/s | < 0.01% |
| **Optimistic lock check** | < 2ms | 1ms | 1.5ms | 2ms | 20,000 ops/s | < 0.01% |
| **Regulatory cache hit** | < 5ms | 2ms | 4ms | 5ms | 10,000 ops/s | < 0.01% |

**Estrategia de caching para UC03:**

```typescript
// cache-strategy-uc03.ts - Estrategia de caching específica para UC03
class CacheStrategyUC03 {
  private redis: Redis;
  private localCache: Map<string, { value: any; expiresAt: number }>;
  
  private static readonly LOCAL_CACHE_TTL = 60 * 1000; // 1 minuto
  private static readonly REDIS_CACHE_TTL = 5 * 60 * 1000; // 5 minutos
  
  // Cache específico para validación regulatoria (24 horas)
  private static readonly REGULATORY_CACHE_TTL = 24 * 60 * 60 * 1000;
  
  // Cache específico para Legal Hold (1 hora)
  private static readonly LEGAL_HOLD_CACHE_TTL = 60 * 60 * 1000;
  
  // Cache específico para DID migration (5 minutos)
  private static readonly DID_MIGRATION_CACHE_TTL = 5 * 60 * 1000;
  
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
      
      // Populate local cache
      this.localCache.set(`equino:${equinoId}`, {
        value: equino,
        expiresAt: Date.now() + CacheStrategyUC03.LOCAL_CACHE_TTL,
      });
      
      return equino;
    }
    
    // Cache miss - fetch from database
    const equino = await equinoRepository.findById(equinoId);
    if (equino) {
      // Populate both caches
      await this.redis.set(
        `equino:${equinoId}`,
        JSON.stringify(equino),
        'EX',
        CacheStrategyUC03.REDIS_CACHE_TTL / 1000,
      );
      
      this.localCache.set(`equino:${equinoId}`, {
        value: equino,
        expiresAt: Date.now() + CacheStrategyUC03.LOCAL_CACHE_TTL,
      });
    }
    
    return equino;
  }
  
  public async getRegulatoryValidation(microchip: string): Promise<SENASAResponse | null> {
    // Regulatory validations have longer TTL (24 hours)
    const cached = await this.redis.get(`regulatory:senasa:${microchip}`);
    if (cached) {
      return JSON.parse(cached);
    }
    return null;
  }
  
  public async getLegalHoldStatus(equinoId: string): Promise<boolean | null> {
    // Legal Hold status cached for 1 hour
    const cached = await this.redis.get(`legal_hold:${equinoId}`);
    if (cached !== null) {
      return cached === 'active';
    }
    return null;
  }
  
  public async invalidateEquino(equinoId: string): Promise<void> {
    // Invalidate all related caches
    await Promise.all([
      this.redis.del(`equino:${equinoId}`),
      this.redis.del(`equino:did_provisional:${equinoId}`),
      this.redis.del(`equino:did_definitivo:${equinoId}`),
      this.redis.del(`equino:tenant:${equinoId}`),
      this.redis.del(`legal_hold:${equinoId}`),
      this.redis.del(`regulatory:senasa:${equinoId}`),
      this.redis.del(`regulatory:studbook:${equinoId}`),
    ]);
    
    this.localCache.delete(`equino:${equinoId}`);
  }
}
```

### 4.7. Kafka (Event Streaming)

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Produce (single message)** | < 10ms | 5ms | 8ms | 10ms | 10,000 msg/s | < 0.01% |
| **Produce (batch, 100 messages)** | < 50ms | 25ms | 45ms | 50ms | 2,000 msg/s | < 0.01% |
| **Consume (single message)** | < 20ms | 10ms | 18ms | 20ms | 5,000 msg/s | < 0.01% |
| **End-to-end latency** | < 100ms | 50ms | 80ms | 100ms | 5,000 msg/s | < 0.01% |
| **Consumer lag** | < 1000 messages | 100 | 500 | 1000 | — | — |

**Configuración óptima de Kafka:**

```yaml
# kafka-producer-config.yml - UC03 specific
bootstrap.servers: kafka-1:9092,kafka-2:9092,kafka-3:9092
acks: all  # Wait for all replicas
retries: 3
batch.size: 16384  # 16KB batches
linger.ms: 10  # Wait up to 10ms for batch
buffer.memory: 33554432  # 32MB buffer
compression.type: lz4  # Fast compression
max.in.flight.requests.per.connection: 5
enable.idempotence: true  # Exactly-once semantics

# kafka-consumer-config.yml - UC03 specific
bootstrap.servers: kafka-1:9092,kafka-2:9092,kafka-3:9092
group.id: uma-regularization-consumers
auto.offset.reset: earliest
enable.auto.commit: false  # Manual commit
max.poll.records: 500
fetch.min.bytes: 1024
fetch.max.wait.ms: 500

# Topics específicos de UC03
topics:
  - name: uma.equinos.regularizados
    partitions: 12
    replication_factor: 3
    retention_ms: 2592000000  # 30 días
  - name: uma.dids.migrados
    partitions: 6
    replication_factor: 3
    retention_ms: 2592000000  # 30 días
  - name: uma.legal.resueltos
    partitions: 3
    replication_factor: 3
    retention_ms: 7776000000  # 90 días
  - name: uma.alertas.canceladas
    partitions: 6
    replication_factor: 3
    retention_ms: 604800000  # 7 días
```

### 4.8. KIZUSHI (PQC + LTV + DID Resolver)

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **SHA-512 hash calculation** | < 5ms | 2ms | 4ms | 5ms | 10,000 ops/s | < 0.01% |
| **Ed25519 signature** | < 5ms | 2ms | 4ms | 5ms | 10,000 ops/s | < 0.01% |
| **ML-DSA-65 signature** | < 100ms | 50ms | 90ms | 100ms | 1,000 ops/s | < 0.01% |
| **DID Document creation** | < 50ms | 25ms | 45ms | 50ms | 2,000 ops/s | < 0.01% |
| **DID publication** | < 100ms | 50ms | 90ms | 100ms | 1,000 ops/s | < 0.01% |
| **TSA timestamp request** | < 50ms | 25ms | 45ms | 50ms | 2,000 ops/s | < 0.01% |
| **LTV Archive creation** | < 100ms | 50ms | 90ms | 100ms | 1,000 ops/s | < 0.01% |
| **S3 WORM storage** | < 200ms | 100ms | 180ms | 200ms | 500 ops/s | < 0.01% |
| **Total DID migration** | < 150ms | 75ms | 130ms | 150ms | 1,000 ops/s | < 0.01% |
| **Total sealing latency** | < 500ms | 250ms | 450ms | 500ms | 500 ops/s | < 0.01% |

### 4.9. HOUSHI (Legal Hold + ZKP)

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Legal Hold validation** | < 1000ms | 500ms | 900ms | 1000ms | 100 ops/s | < 1% |
| **ZKP proof generation** | < 3000ms | 1500ms | 2800ms | 3000ms | 10 ops/s | < 1% |
| **ZKP proof verification** | < 500ms | 250ms | 450ms | 500ms | 50 ops/s | < 1% |
| **Legal Hold deactivation** | < 100ms | 50ms | 90ms | 100ms | 200 ops/s | < 0.1% |
| **Total Legal Hold resolution** | < 2000ms | 1000ms | 1800ms | 2000ms | 50 ops/s | < 1% |

### 4.10. NOTIFY (Alert Cancellation + Notifications)

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Alert cancellation (batch)** | < 200ms | 100ms | 180ms | 200ms | 100 ops/s | < 0.1% |
| **Notification to owner** | < 500ms | 250ms | 450ms | 500ms | 50 ops/s | < 0.5% |
| **Notification to coordinator** | < 500ms | 250ms | 450ms | 500ms | 50 ops/s | < 0.5% |
| **Total notification latency** | < 500ms | 250ms | 450ms | 500ms | 50 ops/s | < 0.5% |

### 4.11. OMOTE (Public Profile Update)

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Public profile update** | < 500ms | 250ms | 450ms | 500ms | 50 ops/s | < 0.5% |
| **DID publication** | < 200ms | 100ms | 180ms | 200ms | 100 ops/s | < 0.1% |

---

## 5. Benchmarks por Operación

### 5.1. Operación: POST /v1/equinos/nn/{id}/regularizar (Regularización Completa)

**Descripción:** Regularización completa de equino NN con migración de DID, transición de estado, vinculación de identificadores, cancelación de alertas, resolución de Legal Hold, y notificaciones regulatorias.

| Escenario | p50 | p95 | p99 | Throughput | Error Rate |
|-----------|-----|-----|-----|------------|------------|
| **Happy path (sin Legal Hold)** | 2000ms | 3500ms | 4500ms | 50 req/s | < 0.5% |
| **Con Legal Hold resuelto** | 3500ms | 5000ms | 6500ms | 20 req/s | < 1% |
| **Con validación SENASA** | 2500ms | 4000ms | 5000ms | 40 req/s | < 1% |
| **Con validación Stud Book** | 2500ms | 4000ms | 5000ms | 40 req/s | < 1% |
| **Con ambas validaciones (paralelo)** | 2500ms | 4000ms | 5000ms | 40 req/s | < 1% |
| **Con ZKP para Legal Hold** | 5000ms | 7000ms | 9000ms | 10 req/s | < 1% |
| **Con fallback regulatorio** | 2200ms | 3700ms | 4700ms | 45 req/s | < 1% |
| **Con idempotency key (cache hit)** | 100ms | 200ms | 300ms | 500 req/s | < 0.01% |
| **Con dry-run mode** | 500ms | 800ms | 1000ms | 200 req/s | < 0.01% |

**Breakdown de latencia (Happy Path sin Legal Hold):**

| Fase | Duración p50 | Duración p95 | % del Total |
|------|--------------|--------------|-------------|
| **Autenticación (SHUGO)** | 25ms | 42ms | 1.3% |
| **Autorización (SHUGO)** | 25ms | 42ms | 1.3% |
| **Validación de propietario (HITO)** | 50ms | 90ms | 2.5% |
| **Validación de equino NN** | 20ms | 25ms | 1% |
| **Validación de deadline** | 5ms | 8ms | 0.3% |
| **Validación de Legal Hold** | 1000ms | 1800ms | 50% |
| **Validación de identificadores** | 10ms | 15ms | 0.5% |
| **Verificación de unicidad** | 20ms | 30ms | 1% |
| **Validación regulatoria (paralelo)** | 1500ms | 1800ms | 75% |
| **Migración de DID** | 100ms | 130ms | 5% |
| **Transición de estado vital** | 10ms | 15ms | 0.5% |
| **Cancelación de alertas** | 150ms | 180ms | 7.5% |
| **Persistencia (Unit of Work ACID)** | 60ms | 75ms | 3% |
| **Emisión de eventos (Kafka)** | 10ms | 15ms | 0.5% |
| **Sellado criptográfico (KIZUSHI)** | 300ms | 450ms | 15% |
| **Notificaciones a stakeholders** | 300ms | 450ms | 15% |
| **Actualización de perfil público** | 200ms | 400ms | 10% |
| **Construcción de response** | 5ms | 10ms | 0.3% |
| **TOTAL** | **2000ms** | **3500ms** | **100%** |

### 5.2. Operación: GET /v1/equinos/{id} (Consulta de Perfil Regularizado)

| Escenario | p50 | p95 | p99 | Throughput | Error Rate |
|-----------|-----|-----|-----|------------|------------|
| **Cache hit (Redis)** | 5ms | 10ms | 15ms | 5,000 req/s | < 0.01% |
| **Cache miss (DB query)** | 20ms | 40ms | 60ms | 2,000 req/s | < 0.01% |
| **Con historial completo** | 30ms | 60ms | 90ms | 1,500 req/s | < 0.01% |
| **Con DID migración** | 25ms | 50ms | 75ms | 1,800 req/s | < 0.01% |
| **Perfil público (sanitizado)** | 10ms | 20ms | 30ms | 3,000 req/s | < 0.01% |
| **Vista de auditoría** | 35ms | 70ms | 100ms | 1,200 req/s | < 0.01% |

### 5.3. Operación: POST /v1/equinos/nn/{id}/regularizar (Con Legal Hold)

| Escenario | p50 | p95 | p99 | Throughput | Error Rate |
|-----------|-----|-----|-----|------------|------------|
| **Legal Hold resuelto (HOUSHI OK)** | 3500ms | 5000ms | 6500ms | 20 req/s | < 1% |
| **Legal Hold con ZKP** | 5000ms | 7000ms | 9000ms | 10 req/s | < 1% |
| **Legal Hold activo sin resolver** | 2000ms | 3000ms | 4000ms | 30 req/s | < 1% |
| **HOUSHI no disponible (Fail-Closed)** | 2500ms | 3500ms | 4500ms | 25 req/s | < 5% |

### 5.4. Operación: POST /v1/equinos/nn/{id}/regularizar (Con Documentos Adicionales)

| Escenario | p50 | p95 | p99 | Throughput | Error Rate |
|-----------|-----|-----|-----|------------|------------|
| **Sin documentos** | 2000ms | 3500ms | 4500ms | 50 req/s | < 0.5% |
| **Con 1 documento** | 2200ms | 3700ms | 4700ms | 45 req/s | < 0.5% |
| **Con 5 documentos** | 2500ms | 4000ms | 5000ms | 40 req/s | < 0.5% |
| **Con 10 documentos (máx)** | 3000ms | 4500ms | 5500ms | 35 req/s | < 1% |

---

## 6. Benchmarks de Unit of Work (Transacción ACID Compleja)

### 6.1. Operaciones en Paralelo

| Operación | Tabla | Duración p50 | Duración p95 | Duración p99 |
|-----------|-------|--------------|--------------|--------------|
| **UPDATE equinos** | `uma.equinos` | 20ms | 35ms | 50ms |
| **INSERT identificadores** | `uma.identificadores` | 20ms | 35ms | 50ms |
| **UPDATE propietario** | `uma.propietarios` | 15ms | 25ms | 35ms |
| **UPDATE alertas (batch)** | `uma.alertas_regularizacion` | 10ms | 18ms | 25ms |
| **UPDATE denuncia** | `uma.denuncias_asociadas` | 10ms | 18ms | 25ms |
| **INSERT historial** | `uma.historial_estados` | 10ms | 18ms | 25ms |
| **INSERT did_migracion** | `uma.did_migracion` | 10ms | 18ms | 25ms |
| **INSERT regularizacion** | `uma.regularizaciones` | 10ms | 18ms | 25ms |
| **Total Unit of Work** | — | 60ms | 75ms | 80ms |

### 6.2. Optimizaciones de Unit of Work

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Batch inserts** | -30% latency | Múltiples INSERTs en una sola query |
| **Connection pooling** | -50% overhead | PgBouncer con 20 conexiones |
| **Prepared statements** | -20% latency | Queries parametrizadas |
| **Parallel writes** | -40% latency | 6 operaciones en paralelo |
| **Optimistic locking** | -10% contention | Campo `version` con check atómico |
| **Append-only triggers** | -5% overhead | Triggers optimizados para insert-only |

### 6.3. Contención en Optimistic Locking

| Escenario | Contención | Retry Rate | Impacto en Latencia |
|-----------|-----------|------------|---------------------|
| **1 usuario regularizando** | 0% | 0% | Sin impacto |
| **5 usuarios simultáneos (diferentes equinos)** | 0% | 0% | Sin impacto |
| **5 usuarios simultáneos (mismo equino)** | 80% | 60% | +200ms por retry |
| **10 usuarios simultáneos (mismo equino)** | 95% | 80% | +500ms por retry |
| **20 usuarios simultáneos (mismo equino)** | 99% | 90% | +1000ms por retry |

**Mitigación:** Rate limiting por equino (máx 2 requests simultáneos) + queue de regularización.

---

## 7. Benchmarks de Validación Regulatoria

### 7.1. SENASA API (Microchip Validation)

| Métrica | Target | p50 | p95 | p99 | Timeout | Fallback |
|---------|--------|-----|-----|-----|---------|----------|
| **Microchip validation** | < 2000ms | 1000ms | 1800ms | 2000ms | 2000ms | Local validation + flag |
| **Availability** | > 99.5% | — | — | — | — | Circuit breaker |
| **Rate limit** | < 100 req/min | — | — | — | — | Queue + retry |

**Impacto en performance de UC03:**

- **SENASA disponible:** +2000ms a latencia total
- **SENASA caído (circuit breaker abierto):** +0ms (fallback inmediato)
- **SENASA lento (timeout):** +2000ms (luego fallback)

### 7.2. Stud Book API (UELN Validation)

| Métrica | Target | p50 | p95 | p99 | Timeout | Fallback |
|---------|--------|-----|-----|-----|---------|----------|
| **UELN validation** | < 2000ms | 1200ms | 1800ms | 2000ms | 2000ms | Local validation + flag |
| **Availability** | > 99% | — | — | — | — | Circuit breaker |
| **Rate limit** | < 50 req/min | — | — | — | — | Queue + retry |

### 7.3. HOUSHI API (Legal Hold Validation + Resolution)

| Métrica | Target | p50 | p95 | p99 | Timeout | Fallback |
|---------|--------|-----|-----|-----|---------|----------|
| **Legal Hold validation** | < 2000ms | 1000ms | 1800ms | 2000ms | 2000ms | Fail-Closed (bloquear) |
| **ZKP proof generation** | < 3000ms | 1500ms | 2800ms | 3000ms | 5000ms | Manual review |
| **Legal Hold deactivation** | < 100ms | 50ms | 90ms | 100ms | 500ms | Queue for later |
| **Availability** | > 99% | — | — | — | — | Circuit breaker |

**Impacto en performance de UC03:**

- **Sin Legal Hold:** +0ms (skip HOUSHI)
- **Con Legal Hold resuelto:** +2000ms a latencia total
- **Con ZKP:** +5000ms a latencia total
- **HOUSHI no disponible:** +2000ms (luego Fail-Closed)

### 7.4. Validación Regulatoria en Paralelo

| Configuración | Latencia Total | Throughput | Error Rate |
|---------------|----------------|------------|------------|
| **SENASA + Stud Book secuencial** | 4000ms | 25 req/s | < 2% |
| **SENASA + Stud Book paralelo** | 2000ms | 50 req/s | < 2% |
| **SENASA + Stud Book + HOUSHI paralelo** | 3000ms | 33 req/s | < 3% |
| **Con circuit breakers abiertos** | 50ms | 2000 req/s | < 0.1% |

---

## 8. Benchmarks de Migración de DID

### 8.1. Operaciones de Migración

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **UUID v4 generation** | < 1ms | 0.5ms | 0.8ms | 1ms | 10,000 ops/s | < 0.01% |
| **DID Document creation** | < 50ms | 25ms | 45ms | 50ms | 2,000 ops/s | < 0.01% |
| **DID publication (KIZUSHI)** | < 100ms | 50ms | 90ms | 100ms | 1,000 ops/s | < 0.01% |
| **DID resolution** | < 50ms | 25ms | 45ms | 50ms | 2,000 ops/s | < 0.01% |
| **Total DID migration** | < 150ms | 75ms | 130ms | 150ms | 1,000 ops/s | < 0.01% |

### 8.2. Optimizaciones de Migración de DID

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **UUID generation caching** | -50% latency | Pre-generate UUIDs in batch |
| **DID Document template** | -30% latency | Reusable template with variable substitution |
| **Parallel publication** | -40% latency | Publish to multiple resolvers in parallel |
| **DID resolution caching** | -80% latency | Cache resolved DID Documents (5 min TTL) |

---

## 9. Benchmarks de ZKP (Legal Hold Resolution)

### 9.1. Operaciones ZKP

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **ZKP proof generation** | < 3000ms | 1500ms | 2800ms | 3000ms | 10 ops/s | < 1% |
| **ZKP proof verification** | < 500ms | 250ms | 450ms | 500ms | 50 ops/s | < 1% |
| **ZKP key generation** | < 1000ms | 500ms | 900ms | 1000ms | 20 ops/s | < 0.1% |
| **Total ZKP operation** | < 3000ms | 1500ms | 2800ms | 3000ms | 10 ops/s | < 1% |

### 9.2. Optimizaciones de ZKP

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Async ZKP generation** | No bloquea registro | Background processing + polling |
| **ZKP proof caching** | -90% latency | Cache proofs for same denuncia (1h TTL) |
| **Hardware acceleration** | -50% latency | GPU/FPGA for ZKP computation |
| **Batch ZKP generation** | -30% latency | Generate multiple proofs in parallel |

---

## 10. Benchmarks de Append-Only Tables

### 10.1. Operaciones de Escritura Append-Only

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **INSERT historial_estados** | < 10ms | 5ms | 8ms | 10ms | 2,000 ops/s | < 0.01% |
| **INSERT did_migracion** | < 10ms | 5ms | 8ms | 10ms | 2,000 ops/s | < 0.01% |
| **INSERT regularizaciones** | < 10ms | 5ms | 8ms | 10ms | 2,000 ops/s | < 0.01% |
| **Trigger execution (append-only)** | < 2ms | 1ms | 2ms | 3ms | 5,000 ops/s | < 0.01% |
| **Total append-only writes** | < 30ms | 15ms | 25ms | 30ms | 1,000 ops/s | < 0.01% |

### 10.2. Optimizaciones de Append-Only Tables

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Batch inserts** | -40% latency | Multiple INSERTs in single transaction |
| **Partitioning by date** | -30% query time | Monthly partitions for old data |
| **Index optimization** | -50% query time | Partial indexes for active records |
| **Trigger optimization** | -20% overhead | Minimal trigger logic, async logging |

---

## 11. Benchmarks de Optimistic Locking

### 11.1. Operaciones de Optimistic Locking

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Version check (SELECT)** | < 5ms | 2ms | 4ms | 5ms | 5,000 ops/s | < 0.01% |
| **Version update (UPDATE with WHERE version = X)** | < 10ms | 5ms | 8ms | 10ms | 2,000 ops/s | < 0.01% |
| **Conflict detection** | < 2ms | 1ms | 2ms | 3ms | 10,000 ops/s | < 0.01% |
| **Retry after conflict** | < 20ms | 10ms | 18ms | 20ms | 1,000 ops/s | < 0.1% |
| **Total optimistic locking** | < 15ms | 8ms | 12ms | 15ms | 2,000 ops/s | < 0.1% |

### 11.2. Optimizaciones de Optimistic Locking

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Indexed version field** | -50% check time | B-Tree index on `version` column |
| **Atomic UPDATE with WHERE** | -30% conflict rate | Single atomic operation |
| **Exponential backoff on retry** | -60% contention | 100ms, 200ms, 400ms, 800ms |
| **Rate limiting per equino** | -80% conflicts | Max 2 concurrent requests per equino |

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

# Ejecutar benchmark (read-write con Unit of Work)
pgbench -c 50 -j 4 -T 300 -R 50 hayate_benchmark
```

**Resultados esperados:**

| Escenario | TPS | Latency avg | Latency p95 | Latency p99 |
|-----------|-----|-------------|-------------|-------------|
| **Read-only (simple SELECT)** | 5,000 tps | 10ms | 15ms | 20ms |
| **Read-only (complex JOIN)** | 1,000 tps | 50ms | 80ms | 100ms |
| **Read-write (single UPDATE)** | 2,000 tps | 25ms | 40ms | 50ms |
| **Read-write (Unit of Work, 6 ops)** | 300 tps | 60ms | 75ms | 80ms |
| **Append-only INSERT** | 2,000 tps | 10ms | 15ms | 20ms |
| **Optimistic locking conflict** | 1,500 tps | 15ms | 25ms | 30ms |
| **Trigger execution (append-only)** | 5,000 tps | 2ms | 3ms | 5ms |

### 12.2. Query Performance Benchmarks

| Query | Plan | Rows | Time (p50) | Time (p95) | Index Used |
|-------|------|------|------------|------------|------------|
| **SELECT * FROM equinos WHERE id = $1** | Index Scan | 1 | 2ms | 4ms | idx_equinos_pkey |
| **SELECT * FROM equinos WHERE did_definitivo = $1** | Index Scan | 1 | 2ms | 4ms | idx_equinos_did_definitivo |
| **SELECT * FROM equinos WHERE tenant_id = $1 AND estado_vital = 'NN'** | Index Scan | 100 | 10ms | 20ms | idx_equinos_tenant_estado_nn |
| **SELECT * FROM historial_estados WHERE equino_id = $1 ORDER BY fecha_transicion DESC** | Index Scan | 10 | 15ms | 30ms | idx_historial_estados_equino_id |
| **SELECT * FROM did_migracion WHERE equino_id = $1** | Index Scan | 1 | 5ms | 10ms | idx_did_migracion_equino_id |
| **SELECT * FROM regularizaciones WHERE equino_id = $1** | Index Scan | 1 | 5ms | 10ms | idx_regularizaciones_equino_id |
| **UPDATE equinos SET estado_vital = 'Activo', version = version + 1 WHERE id = $1 AND version = $2** | Index Scan + Update | 1 | 10ms | 15ms | idx_equinos_pkey + optimistic locking |
| **INSERT INTO historial_estados ...** | Append | 1 | 5ms | 8ms | idx_historial_estados_equino_id |

### 12.3. Optimizaciones de Query

**Antes de optimización:**

```sql
-- Query lenta: 500ms
SELECT e.*, h.*, d.*, r.*
FROM uma.equinos e
LEFT JOIN uma.historial_estados h ON e.id = h.equino_id
LEFT JOIN uma.did_migracion d ON e.id = d.equino_id
LEFT JOIN uma.regularizaciones r ON e.id = r.equino_id
WHERE e.id = '550e8400-...'
ORDER BY h.fecha_transicion DESC;
```

**Después de optimización:**

```sql
-- Query optimizada: 50ms
-- 1. Usar CTE para filtrar primero
WITH equino_base AS (
    SELECT id, did_provisional, did_definitivo, nombre, estado_vital, tenant_id, version
    FROM uma.equinos
    WHERE id = '550e8400-...'
),
equino_historial AS (
    SELECT equino_id, estado_anterior, estado_nuevo, fecha_transicion, razon
    FROM uma.historial_estados
    WHERE equino_id = '550e8400-...'
    ORDER BY fecha_transicion DESC
    LIMIT 10
),
equino_did_migracion AS (
    SELECT equino_id, did_provisional, did_definitivo, fecha_migracion
    FROM uma.did_migracion
    WHERE equino_id = '550e8400-...'
),
equino_regularizacion AS (
    SELECT equino_id, fecha_regularizacion, actor_did, identificadores_vinculados
    FROM uma.regularizaciones
    WHERE equino_id = '550e8400-...'
)
SELECT 
    eb.*,
    eh.estado_anterior,
    eh.estado_nuevo,
    eh.fecha_transicion,
    eh.razon,
    edm.did_provisional AS did_provisional_migracion,
    edm.did_definitivo AS did_definitivo_migracion,
    edm.fecha_migracion,
    er.fecha_regularizacion,
    er.actor_did,
    er.identificadores_vinculados
FROM equino_base eb
LEFT JOIN equino_historial eh ON eb.id = eh.equino_id
LEFT JOIN equino_did_migracion edm ON eb.id = edm.equino_id
LEFT JOIN equino_regularizacion er ON eb.id = er.equino_id
ORDER BY eh.fecha_transicion DESC;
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

# Benchmark de operaciones específicas de UC03
redis-benchmark -h redis-cache -p 6379 -c 100 -n 10000 -t get,set -d 10240
```

**Resultados esperados:**

| Operación | Ops/sec | Latency avg | Latency p95 | Latency p99 |
|-----------|---------|-------------|-------------|-------------|
| **SET (simple key)** | 80,000 ops/s | 1.2ms | 1.8ms | 2.5ms |
| **GET (simple key)** | 90,000 ops/s | 1.0ms | 1.5ms | 2.0ms |
| **SET (5KB JSON)** | 50,000 ops/s | 2.0ms | 3.0ms | 4.0ms |
| **GET (5KB JSON)** | 60,000 ops/s | 1.5ms | 2.5ms | 3.5ms |
| **SET (10KB JSON - Equino)** | 30,000 ops/s | 3.0ms | 5.0ms | 7.0ms |
| **GET (10KB JSON - Equino)** | 40,000 ops/s | 2.5ms | 4.0ms | 6.0ms |
| **DEL (simple key)** | 85,000 ops/s | 1.1ms | 1.7ms | 2.3ms |
| **EXPIRE** | 80,000 ops/s | 1.2ms | 1.8ms | 2.5ms |
| **TTL** | 85,000 ops/s | 1.1ms | 1.7ms | 2.3ms |
| **ZADD (sorted set)** | 70,000 ops/s | 1.5ms | 2.5ms | 3.5ms |
| **ZRANGE (sorted set)** | 75,000 ops/s | 1.3ms | 2.2ms | 3.2ms |
| **HSET (hash)** | 75,000 ops/s | 1.3ms | 2.2ms | 3.2ms |
| **HGETALL (hash)** | 70,000 ops/s | 1.5ms | 2.5ms | 3.5ms |
| **Optimistic lock check** | 60,000 ops/s | 1.5ms | 2.5ms | 3.5ms |
| **Regulatory cache hit** | 50,000 ops/s | 2.0ms | 3.5ms | 5.0ms |

### 13.2. Cache Hit Rate Benchmarks

| Escenario | Cache Hit Rate | Avg Latency | p95 Latency |
|-----------|----------------|-------------|-------------|
| **Cold cache (0% hit rate)** | 0% | 50ms | 100ms |
| **Warm cache (50% hit rate)** | 50% | 25ms | 50ms |
| **Hot cache (90% hit rate)** | 90% | 10ms | 20ms |
| **Perfect cache (100% hit rate)** | 100% | 5ms | 10ms |

**Estrategia para maximizar cache hit rate:**

1. **Pre-warming:** Cargar datos frecuentes en cache antes de picos de tráfico
2. **TTL dinámico:** Ajustar TTL basado en frecuencia de acceso
3. **Cache-aside pattern:** Leer de cache, si miss, leer de DB y populate cache
4. **Write-through:** Escribir en cache y DB simultáneamente
5. **Invalidación selectiva:** Invalidar solo caches afectados por cambios
6. **Regulatory cache:** TTL largo (24h) para validaciones SENASA/Stud Book
7. **Legal Hold cache:** TTL medio (1h) para estado de Legal Hold
8. **DID migration cache:** TTL corto (5min) para migraciones recientes

---

## 14. Benchmarks de Event Streaming (Kafka)

### 14.1. Kafka Producer Benchmarks

**Herramienta:** kafka-producer-perf-test

**Configuración de prueba:**

```bash
# Benchmark de producer
kafka-producer-perf-test \
  --topic uma.equinos.regularizados \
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

**Herramienta:** kafka-consumer-perf-test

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

### 14.4. Topics Específicos de UC03

| Topic | Partitions | Replication | Retention | Throughput Target |
|-------|------------|-------------|-----------|-------------------|
| **uma.equinos.regularizados** | 12 | 3 | 30 días | 1,000 msg/s |
| **uma.dids.migrados** | 6 | 3 | 30 días | 500 msg/s |
| **uma.legal.resueltos** | 3 | 3 | 90 días | 100 msg/s |
| **uma.alertas.canceladas** | 6 | 3 | 7 días | 500 msg/s |
| **uma.identificadores.vinculados** | 6 | 3 | 30 días | 500 msg/s |

---

## 15. Benchmarks de Integraciones Externas

### 15.1. SENASA API

| Métrica | Target | p50 | p95 | p99 | Timeout | Fallback |
|---------|--------|-----|-----|-----|---------|----------|
| **Microchip validation** | < 2000ms | 1000ms | 1800ms | 2000ms | 2000ms | Local validation + flag |
| **Regularization notification** | < 2000ms | 1000ms | 1800ms | 2000ms | 2000ms | Retry + DLQ |
| **Availability** | > 99.5% | — | — | — | — | Circuit breaker |
| **Rate limit** | < 100 req/min | — | — | — | — | Queue + retry |

**Impacto en performance de UC03:**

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

### 15.3. HOUSHI API

| Métrica | Target | p50 | p95 | p99 | Timeout | Fallback |
|---------|--------|-----|-----|-----|---------|----------|
| **Legal Hold validation** | < 2000ms | 1000ms | 1800ms | 2000ms | 2000ms | Fail-Closed (bloquear) |
| **ZKP proof generation** | < 3000ms | 1500ms | 2800ms | 3000ms | 5000ms | Manual review |
| **Legal Hold deactivation** | < 100ms | 50ms | 90ms | 100ms | 500ms | Queue for later |
| **Availability** | > 99% | — | — | — | — | Circuit breaker |

**Impacto en performance de UC03:**

- **Sin Legal Hold:** +0ms (skip HOUSHI)
- **Con Legal Hold resuelto:** +2000ms a latencia total
- **Con ZKP:** +5000ms a latencia total
- **HOUSHI no disponible:** +2000ms (luego Fail-Closed)

### 15.4. SHUGO IAM

| Métrica | Target | p50 | p95 | p99 | Timeout | Fallback |
|---------|--------|-----|-----|-----|---------|----------|
| **Token introspection** | < 50ms | 10ms | 40ms | 50ms | 500ms | Local cache (5 min TTL) |
| **Policy evaluation** | < 50ms | 20ms | 45ms | 50ms | 500ms | Default deny |
| **ReBAC check** | < 100ms | 50ms | 90ms | 100ms | 1000ms | Default deny |
| **Availability** | > 99.99% | — | — | — | — | Token cache |

### 15.5. KIZUSHI (PQC + LTV + DID Resolver)

| Métrica | Target | p50 | p95 | p99 | Timeout | Fallback |
|---------|--------|-----|-----|-----|---------|----------|
| **DID publication** | < 100ms | 50ms | 90ms | 100ms | 1000ms | Queue for later |
| **Event sealing** | < 500ms | 250ms | 450ms | 500ms | 2000ms | Buffer + retry |
| **LTV Archive creation** | < 200ms | 100ms | 180ms | 200ms | 1000ms | Queue for later |
| **WORM storage** | < 300ms | 150ms | 280ms | 300ms | 5000ms | Queue for later |
| **Availability** | > 99.99% | — | — | — | — | Buffer + DLQ |

**Impacto en performance de UC03:**

- **KIZUSHI disponible:** +500ms a latencia total (sellado síncrono)
- **KIZUSHI lento (buffer):** +0ms a latencia total (sellado asíncrono)
- **KIZUSHI caído:** +0ms a latencia total (DLQ + alert)

### 15.6. NOTIFY (Alert Cancellation + Notifications)

| Métrica | Target | p50 | p95 | p99 | Timeout | Fallback |
|---------|--------|-----|-----|-----|---------|----------|
| **Alert cancellation (batch)** | < 200ms | 100ms | 180ms | 200ms | 1000ms | Queue for later |
| **Notification to owner** | < 500ms | 250ms | 450ms | 500ms | 2000ms | Retry + DLQ |
| **Notification to coordinator** | < 500ms | 250ms | 450ms | 500ms | 2000ms | Retry + DLQ |
| **Availability** | > 99.5% | — | — | — | — | Circuit breaker |

### 15.7. OMOTE (Public Profile Update)

| Métrica | Target | p50 | p95 | p99 | Timeout | Fallback |
|---------|--------|-----|-----|-----|---------|----------|
| **Public profile update** | < 500ms | 250ms | 450ms | 500ms | 2000ms | Skip if fails |
| **DID publication** | < 200ms | 100ms | 180ms | 200ms | 1000ms | Queue for later |
| **Availability** | > 99.5% | — | — | — | — | Circuit breaker |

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
// load-test-normal-uc03.js
import http from 'k6/http';
import { check, sleep } from 'k6';
import { Rate, Trend } from 'k6/metrics';

const errorRate = new Rate('errors');
const requestDuration = new Trend('request_duration');

export const options = {
  stages: [
    { duration: '5m', target: 30 },   // Ramp up to 30 users
    { duration: '20m', target: 30 },  // Stay at 30 users
    { duration: '5m', target: 0 },    // Ramp down
  ],
  thresholds: {
    http_req_duration: ['p(95)<3000', 'p(99)<4500'],
    errors: ['rate<0.01'],
    request_duration: ['avg<2000'],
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
  
  const payload = JSON.stringify({
    equino_id: '550e8400-e29b-41d4-a716-446655440000',
    identificadores: [
      { tipo: 'Microchip', valor: '032123456789012' },
      { tipo: 'UELN', valor: 'ARG001234567890' }
    ],
    tenant_id: 'tenant-123',
  });
  
  const res = http.post('https://api.hayate.io/v1/equinos/nn/550e8400-e29b-41d4-a716-446655440000/regularizar', payload, params);
  
  check(res, {
    'status is 200': (r) => r.status === 200,
    'duration < 3000ms': (r) => r.timings.duration < 3000,
    'has did_definitivo': (r) => JSON.parse(r.body).did_definitivo_nuevo !== undefined,
  });
  
  errorRate.add(res.status !== 200);
  requestDuration.add(res.timings.duration);
  
  sleep(2);
}

function getAuthToken() {
  return 'valid-jwt-token';
}
```

**Resultados esperados:**

| Métrica | Target | Resultado Esperado |
|---------|--------|-------------------|
| **Virtual users** | 30 | 30 concurrent users |
| **Requests/second** | 30 req/s | 25-30 req/s |
| **p95 latency** | < 3000ms | 2500-2900ms |
| **p99 latency** | < 4500ms | 4000-4400ms |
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
// load-test-peak-uc03.js
export const options = {
  stages: [
    { duration: '5m', target: 50 },    // Ramp up to 50 users
    { duration: '15m', target: 300 },  // Ramp up to 300 users (10x)
    { duration: '10m', target: 300 },  // Stay at 300 users
    { duration: '5m', target: 0 },     // Ramp down
  ],
  thresholds: {
    http_req_duration: ['p(95)<5000', 'p(99)<7000'],
    errors: ['rate<0.05'],
  },
};
```

**Resultados esperados:**

| Métrica | Target | Resultado Esperado |
|---------|--------|-------------------|
| **Virtual users** | 300 | 300 concurrent users |
| **Requests/second** | 300 req/s | 250-280 req/s |
| **p95 latency** | < 5000ms | 4500-4900ms |
| **p99 latency** | < 7000ms | 6500-6900ms |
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
// stress-test-uc03.js
export const options = {
  stages: [
    { duration: '5m', target: 100 },    // Normal load
    { duration: '10m', target: 500 },   // 5x normal
    { duration: '10m', target: 1000 },  // 10x normal
    { duration: '10m', target: 2000 },  // 20x normal (stress)
    { duration: '5m', target: 0 },      // Ramp down
  ],
  thresholds: {
    http_req_duration: ['p(95)<7000'],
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
| **HOUSHI** | ~50 req/s | Timeout, circuit breaker opens | Fail-Closed + manual review |
| **SENASA API** | ~50 req/s | Timeout, circuit breaker opens | Fallback to local validation |
| **Stud Book API** | ~50 req/s | Timeout, circuit breaker opens | Fallback to local validation |

### 18.2. Escenario de Estrés: Degradación Gradual

**Objetivo:** Validar que el sistema se degrada gracefully bajo carga extrema.

**Métricas de degradación:**

| Carga | Latencia p95 | Error Rate | Throughput | Estado |
|-------|--------------|------------|------------|--------|
| **1x (30 req/s)** | 2500ms | 0.1% | 30 req/s | ✅ Normal |
| **2x (60 req/s)** | 3000ms | 0.5% | 58 req/s | ✅ Acceptable |
| **5x (150 req/s)** | 4000ms | 2% | 140 req/s | ⚠️ Degraded |
| **10x (300 req/s)** | 5000ms | 5% | 280 req/s | ⚠️ Heavily degraded |
| **20x (600 req/s)** | 7000ms | 15% | 500 req/s | 🔴 Critical |
| **50x (1500 req/s)** | Timeout | 50% | 800 req/s | 🔴 System overload |

**Comportamiento esperado bajo estrés:**

1. **Rate limiting** se activa para proteger el sistema
2. **Circuit breakers** se abren para integraciones regulatorias lentas
3. **Fallback a validación local** cuando SENASA/Stud Book no responden
4. **Fail-Closed para Legal Hold** cuando HOUSHI no responde
5. **Cache hit rate** aumenta (más requests servidos desde cache)
6. **Non-critical features** se desactivan (notificaciones no críticas)
7. **Queue buffering** para eventos no críticos (KIZUSHI sealing)
8. **Graceful degradation** en lugar de fallo catastrófico

---

## 19. Pruebas de Spike (Spike Testing)

### 19.1. Escenario de Spike: Tráfico Repentino

**Objetivo:** Validar respuesta del sistema a picos súbitos de tráfico.

**Configuración:**

```javascript
// spike-test-uc03.js
export const options = {
  stages: [
    { duration: '10m', target: 30 },    // Normal load
    { duration: '1m', target: 500 },    // Spike to 500 users (16x)
    { duration: '5m', target: 500 },    // Stay at spike
    { duration: '1m', target: 30 },     // Return to normal
    { duration: '10m', target: 30 },    // Recovery
  ],
  thresholds: {
    http_req_duration: ['p(95)<5000'],
    errors: ['rate<0.10'],
  },
};
```

**Resultados esperados:**

| Fase | Duración | Latencia p95 | Error Rate | Auto-scaling |
|------|----------|--------------|------------|--------------|
| **Normal** | 10 min | 2500ms | 0.1% | 3 instances |
| **Spike onset** | 1 min | 4500ms | 5% | Triggered |
| **Spike steady** | 5 min | 4000ms | 2% | 6 instances |
| **Spike end** | 1 min | 3500ms | 1% | Scaling down |
| **Recovery** | 10 min | 2500ms | 0.1% | 3 instances |

**Tiempo de recuperación esperado:** < 5 minutos desde el pico hasta estabilidad.

### 19.2. Escenario de Spike: Campaña de Regularización Masiva

**Objetivo:** Simular tráfico de campaña de regularización masiva (ej: deadline approaching para muchos equinos NN).

**Configuración:**

```javascript
// regularization-campaign-spike.js
export const options = {
  stages: [
    { duration: '30m', target: 30 },     // Pre-campaign
    { duration: '5m', target: 200 },     // Campaign launch
    { duration: '120m', target: 200 },   // Campaign steady (2 hours)
    { duration: '5m', target: 30 },      // Campaign end
    { duration: '30m', target: 30 },     // Post-campaign
  ],
};
```

**Impacto esperado:**

| Métrica | Pre-campaign | During campaign | Post-campaign |
|---------|--------------|-----------------|---------------|
| **Requests/second** | 30 req/s | 200 req/s | 30 req/s |
| **p95 latency** | 2500ms | 4000ms | 2500ms |
| **Cache hit rate** | 85% | 95% | 85% |
| **DB connections** | 100 | 180 | 100 |
| **Kafka lag** | 100 msgs | 5000 msgs | 100 msgs |
| **Regulatory API calls** | 50/min | 200/min | 50/min |
| **ZKP operations** | 5/min | 20/min | 5/min |

---

## 20. Pruebas de Resistencia (Endurance Testing)

### 20.1. Escenario de Resistencia: Carga Sostenida

**Objetivo:** Detectar memory leaks, connection leaks y degradation over time.

**Configuración:**

```javascript
// endurance-test-uc03.js
export const options = {
  stages: [
    { duration: '30m', target: 50 },    // Warm up
    { duration: '6h', target: 50 },     // Sustained load (6 hours)
    { duration: '30m', target: 0 },     // Cool down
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
| **p95 latency** | 2500ms | 2520ms | 2550ms | 2580ms | ⚠️ Growing |
| **Regulatory API calls** | 50/min | 50/min | 50/min | 50/min | ✅ Stable |
| **ZKP operations** | 5/min | 5/min | 5/min | 5/min | ✅ Stable |
| **Append-only table size** | 1GB | 1.2GB | 1.4GB | 1.6GB | ⚠️ Growing (expected) |

**Criterios de éxito:**

- ✅ Memory usage no crece > 10% en 6 horas
- ✅ DB connections no crece > 20% en 6 horas
- ✅ Error rate se mantiene < 1%
- ✅ p95 latency no crece > 50% en 6 horas
- ✅ No hay memory leaks detectados
- ✅ Regulatory API calls se mantienen estables
- ✅ ZKP operations se mantienen estables
- ✅ Append-only table size crece linealmente (expected)

### 20.2. Escenario de Resistencia: Mixed Workload

**Objetivo:** Simular carga de producción real con mix de operaciones.

**Distribución de operaciones:**

| Operación | % del Tráfico | Throughput Target |
|-----------|---------------|-------------------|
| **GET /v1/equinos/{id}** | 40% | 400 req/s |
| **GET /v1/equinos** | 20% | 200 req/s |
| **POST /v1/equinos/nn/{id}/regularizar** | 15% | 150 req/s |
| **PATCH /v1/equinos/{id}** | 10% | 100 req/s |
| **POST /v1/equinos/{id}/documentos** | 5% | 50 req/s |
| **POST /v1/equinos/{id}/genealogia** | 3% | 30 req/s |
| **POST /v1/equinos/{id}/denuncia** | 2% | 20 req/s |
| **Sync offline (KIDŌ)** | 5% | 50 req/s |

**Configuración:**

```javascript
// mixed-workload-endurance-uc03.js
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
  
  if (rand < 0.40) {
    // GET /v1/equinos/{id}
    const id = getRandomEquinoId();
    http.get(`https://api.hayate.io/v1/equinos/${id}`, {
      headers: { 'Authorization': `Bearer ${getToken()}` },
    });
  } else if (rand < 0.60) {
    // GET /v1/equinos
    http.get('https://api.hayate.io/v1/equinos', {
      headers: { 'Authorization': `Bearer ${getToken()}` },
    });
  } else if (rand < 0.75) {
    // POST /v1/equinos/nn/{id}/regularizar
    const id = getRandomEquinoNNId();
    http.post(`https://api.hayate.io/v1/equinos/nn/${id}/regularizar`, JSON.stringify(generateRegularization()), {
      headers: {
        'Authorization': `Bearer ${getToken()}`,
        'Content-Type': 'application/json',
      },
    });
  } else if (rand < 0.85) {
    // PATCH /v1/equinos/{id}
    const id = getRandomEquinoId();
    http.patch(`https://api.hayate.io/v1/equinos/${id}`, JSON.stringify({ nombre: 'Updated' }), {
      headers: {
        'Authorization': `Bearer ${getToken()}`,
        'Content-Type': 'application/json',
      },
    });
  } else if (rand < 0.90) {
    // POST /v1/equinos/{id}/documentos
    const id = getRandomEquinoId();
    http.post(`https://api.hayate.io/v1/equinos/${id}/documentos`, generateDocument(), {
      headers: {
        'Authorization': `Bearer ${getToken()}`,
        'Content-Type': 'multipart/form-data',
      },
    });
  } else if (rand < 0.93) {
    // POST /v1/equinos/{id}/genealogia
    const id = getRandomEquinoId();
    http.post(`https://api.hayate.io/v1/equinos/${id}/genealogia`, generateGenealogy(), {
      headers: {
        'Authorization': `Bearer ${getToken()}`,
        'Content-Type': 'application/json',
      },
    });
  } else if (rand < 0.95) {
    // POST /v1/equinos/{id}/denuncia
    const id = getRandomEquinoId();
    http.post(`https://api.hayate.io/v1/equinos/${id}/denuncia`, generateDenuncia(), {
      headers: {
        'Authorization': `Bearer ${getToken()}`,
        'Content-Type': 'application/json',
      },
    });
  } else {
    // Sync offline (KIDŌ)
    http.post('https://api.hayate.io/v1/sync/offline', generateSyncData(), {
      headers: {
        'Authorization': `Bearer ${getToken()}`,
        'Content-Type': 'application/json',
        'X-Device-Id': getDeviceId(),
      },
    });
  }
  
  sleep(0.1);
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
| **Parallel regulatory validation** | SENASA/StudBook | -50% latency | Media | 🔴 Alta |
| **Parallel PQC operations** | KIZUSHI | -30% latency | Alta | 🟠 Alta |
| **Batch inserts (Unit of Work)** | PostgreSQL | -40% latency | Media | 🔴 Alta |
| **Circuit breakers** | External APIs | Prevent cascading failures | Media | 🔴 Alta |
| **Rate limiting** | API Gateway | Prevent overload | Baja | 🔴 Alta |
| **CDN caching** | Public profiles | -90% latency | Baja | 🟡 Media |
| **Regulatory validation caching** | SENASA/StudBook | -80% API calls | Media | 🔴 Alta |
| **Legal Hold caching** | HOUSHI | -90% API calls | Media | 🔴 Alta |
| **DID migration caching** | KIZUSHI | -50% latency | Media | 🟠 Alta |
| **ZKP proof caching** | HOUSHI | -90% latency | Alta | 🟠 Alta |
| **Optimistic locking** | PostgreSQL | -70% contention | Media | 🔴 Alta |
| **Append-only optimization** | PostgreSQL | -20% write latency | Baja | 🔴 Alta |
| **Async notifications** | NOTIFY | No bloquea | Baja | 🔴 Alta |

### 21.2. Impacto Cuantificado de Optimizaciones

**Escenario: Regularización completa de equino NN (POST /v1/equinos/nn/{id}/regularizar)**

| Optimización | Latencia p95 Antes | Latencia p95 Después | Mejora |
|--------------|-------------------|---------------------|--------|
| **Sin optimizaciones** | 8000ms | — | Baseline |
| **+ Connection pooling** | 8000ms | 7500ms | -6% |
| **+ Prepared statements** | 7500ms | 7000ms | -7% |
| **+ Index optimization** | 7000ms | 6000ms | -14% |
| **+ Redis caching** | 6000ms | 5000ms | -17% |
| **+ Regulatory validation caching** | 5000ms | 4000ms | -20% |
| **+ Legal Hold caching** | 4000ms | 3500ms | -12% |
| **+ Parallel regulatory validation** | 3500ms | 3000ms | -14% |
| **+ Async event emission** | 3000ms | 2800ms | -7% |
| **+ Async PQC sealing** | 2800ms | 2500ms | -11% |
| **+ Batch inserts (Unit of Work)** | 2500ms | 2200ms | -12% |
| **+ Optimistic locking** | 2200ms | 2000ms | -9% |
| **+ Circuit breakers** | 2000ms | 1800ms | -10% |
| **TOTAL** | **8000ms** | **1800ms** | **-77%** |

### 21.3. Código de Ejemplo: Optimización de Validación Regulatoria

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
| **zkp.generation.duration** | Histogram | ms | Per ZKP operation | 30 días |
| **unit_of_work.duration** | Histogram | ms | Per transaction | 30 días |
| **optimistic_locking.conflicts** | Counter | conflicts | Per equino | 90 días |
| **append_only.writes** | Counter | writes | Per table | 90 días |
| **did_migration.duration** | Histogram | ms | Per migration | 30 días |
| **legal_hold.resolution.duration** | Histogram | ms | Per resolution | 30 días |
| **system.cpu.utilization** | Gauge | percentage | Per instance | 90 días |
| **system.memory.utilization** | Gauge | percentage | Per instance | 90 días |

### 22.2. Dashboards de Performance (Grafana)

**Dashboard 1: API Performance**

```json
{
  "dashboard": {
    "title": "UMA-03 API Performance",
    "panels": [
      {
        "title": "Request Rate (req/s)",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(http_server_request_count_total{service=\"uma-regularization\"}[5m])",
            "legendFormat": "{{endpoint}}"
          }
        ]
      },
      {
        "title": "Latency Distribution (ms)",
        "type": "heatmap",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(http_server_duration_bucket{service=\"uma-regularization\"}[5m]))",
            "legendFormat": "p95 - {{endpoint}}"
          }
        ]
      },
      {
        "title": "Error Rate (%)",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(http_server_request_count_total{service=\"uma-regularization\",status=~\"5..\"}[5m]) / rate(http_server_request_count_total{service=\"uma-regularization\"}[5m]) * 100",
            "legendFormat": "{{endpoint}}"
          }
        ]
      },
      {
        "title": "Regulatory API Calls",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(regulatory_api_calls_total{service=\"uma-regularization\"}[5m])",
            "legendFormat": "{{api}}"
          }
        ]
      },
      {
        "title": "ZKP Operations",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(zkp_operations_total{service=\"uma-regularization\"}[5m])",
            "legendFormat": "ZKP ops/s"
          }
        ]
      }
    ]
  }
}
```

**Dashboard 2: Unit of Work Performance**

```json
{
  "dashboard": {
    "title": "UMA-03 Unit of Work Performance",
    "panels": [
      {
        "title": "Transaction Duration (ms)",
        "type": "graph",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(unit_of_work_duration_bucket{service=\"uma-regularization\"}[5m]))",
            "legendFormat": "p95 transaction time"
          }
        ]
      },
      {
        "title": "Optimistic Locking Conflicts",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(optimistic_locking_conflicts_total{service=\"uma-regularization\"}[5m])",
            "legendFormat": "Conflicts/s"
          }
        ]
      },
      {
        "title": "Append-Only Writes",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(append_only_writes_total{service=\"uma-regularization\",table=~\"historial_estados|did_migracion|regularizaciones\"}[5m])",
            "legendFormat": "{{table}} writes/s"
          }
        ]
      },
      {
        "title": "DB Connection Pool Usage",
        "type": "gauge",
        "targets": [
          {
            "expr": "pgbouncer_pools_server_active_connections{service=\"uma-regularization\"}",
            "legendFormat": "Active connections"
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
    "title": "UMA-03 Regulatory Integration Performance",
    "panels": [
      {
        "title": "SENASA API Latency (ms)",
        "type": "graph",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(regulatory_api_duration_bucket{service=\"uma-regularization\",api=\"senasa\"}[5m]))",
            "legendFormat": "p95 SENASA latency"
          }
        ]
      },
      {
        "title": "Stud Book API Latency (ms)",
        "type": "graph",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(regulatory_api_duration_bucket{service=\"uma-regularization\",api=\"studbook\"}[5m]))",
            "legendFormat": "p95 Stud Book latency"
          }
        ]
      },
      {
        "title": "HOUSHI API Latency (ms)",
        "type": "graph",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(regulatory_api_duration_bucket{service=\"uma-regularization\",api=\"houshi\"}[5m]))",
            "legendFormat": "p95 HOUSHI latency"
          }
        ]
      },
      {
        "title": "Circuit Breaker Status",
        "type": "graph",
        "targets": [
          {
            "expr": "circuit_breaker_state{service=\"uma-regularization\"}",
            "legendFormat": "{{api}} state"
          }
        ]
      },
      {
        "title": "Fallback Activations",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(regulatory_fallback_activations_total{service=\"uma-regularization\"}[5m])",
            "legendFormat": "{{api}} fallbacks/s"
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
| **High API latency** | p95 > 3000ms por 5 min | 🟠 Alta | Investigar bottlenecks regulatorios |
| **High error rate** | Error rate > 5% por 5 min | 🔴 Crítica | Rollback si es deploy |
| **Low cache hit rate** | Hit rate < 70% por 10 min | 🟡 Media | Revisar TTL y estrategia |
| **High DB latency** | Unit of Work p95 > 100ms por 5 min | 🟠 Alta | Revisar queries e índices |
| **High Kafka lag** | Consumer lag > 10,000 msgs | 🟠 Alta | Escalar consumers |
| **High KIZUSHI latency** | Sealing p95 > 1000ms | 🟠 Alta | Activar async sealing |
| **High CPU usage** | CPU > 85% por 10 min | 🟠 Alta | Auto-scaling |
| **High memory usage** | Memory > 90% por 10 min | 🔴 Crítica | Auto-scaling + OOM kill |
| **Regulatory API timeout** | SENASA/StudBook timeout > 50% | 🟡 Media | Circuit breaker |
| **HOUSHI API timeout** | HOUSHI timeout > 50% | 🟠 Alta | Fail-Closed + manual review |
| **ZKP generation slow** | p95 > 5000ms | 🟡 Media | Fallback a manual review |
| **Optimistic locking conflicts** | Conflicts > 10% de requests | 🟠 Alta | Rate limiting per equino |
| **Append-only table growth** | Growth > 10GB/day | 🟡 Media | Archiving + partitioning |
| **Unit of Work failures** | Failures > 1% de transactions | 🔴 Crítica | Investigar deadlocks |
| **DID migration failures** | Failures > 0.1% de migraciones | 🟠 Alta | Retry + DLQ |
| **Legal Hold resolution failures** | Failures > 1% de resoluciones | 🟠 Alta | Manual review + SLA |

---

## 23. ADRs de Performance

### 23.1. ADR-PERF-UC03-001: Unit of Work Pattern para Transacción ACID Compleja

- **Estado**: ✅ Accepted
- **Contexto:** La regularización requiere actualizar múltiples tablas (equinos, identificadores, historial, alertas, denuncias, did_migracion, regularizaciones) de forma atómica.
- **Decisión:** Implementar Unit of Work pattern con transacción ACID que agrupe todas las operaciones.
- **Consecuencias:**
  - ✅ Consistencia fuerte garantizada
  - ✅ Rollback automático si falla
  - ✅ Sin estados intermedios inválidos
  - ⚠️ Transacción más compleja
  - ⚠️ Posible contención en alta concurrencia
  - ⚠️ Requiere isolation level adecuado

### 23.2. ADR-PERF-UC03-002: Parallel Regulatory Validation

- **Estado**: ✅ Accepted
- **Contexto:** Las validaciones con SENASA y Stud Book son independientes y pueden ejecutarse en paralelo para reducir latencia.
- **Decisión:** Usar `Promise.all()` para ejecutar validaciones regulatorias en paralelo.
- **Consecuencias:**
  - ✅ Latencia reducida de 4000ms a 2000ms (-50%)
  - ✅ Mejor uso de recursos
  - ⚠️ Manejo de fallos parciales más complejo
  - ⚠️ Requiere circuit breakers independientes
  - ⚠️ Posible overload de APIs externas

### 23.3. ADR-PERF-UC03-003: Async ZKP Generation para Legal Hold

- **Estado**: ✅ Accepted
- **Contexto:** La generación de ZKP proofs para denunciantes es muy lenta (~3000ms) y bloquearía la regularización.
- **Decisión:** Implementar generación de ZKP de forma asíncrona, permitiendo que la regularización se complete sin esperar el proof.
- **Consecuencias:**
  - ✅ Latencia de respuesta reducida de 5000ms a 2000ms
  - ✅ Mejor experiencia de usuario
  - ✅ Regularización no bloqueada por ZKP
  - ⚠️ Eventual consistency (ZKP generado después)
  - ⚠️ Requiere queue + retry para ZKP
  - ⚠️ Necesita monitoreo de ZKP generation

### 23.4. ADR-PERF-UC03-004: Optimistic Locking para Prevención de Race Conditions

- **Estado**: ✅ Accepted
- **Contexto:** Múltiples coordinadores pueden intentar regularizar el mismo equino simultáneamente.
- **Decisión:** Implementar optimistic locking con campo `version` en `equinos`.
- **Consecuencias:**
  - ✅ Prevención de pérdida de actualizaciones
  - ✅ Mejor performance que pessimistic locking
  - ✅ Detección temprana de conflictos
  - ⚠️ Requiere manejo de errores y reintentos
  - ⚠️ Posible frustración de usuario si hay alta contención
  - ⚠️ Necesita rate limiting per equino

### 23.5. ADR-PERF-UC03-005: Append-Only Tables con Triggers de Prevención

- **Estado**: ✅ Accepted
- **Contexto:** Las tablas de auditoría (`historial_estados`, `did_migracion`, `regularizaciones`) deben ser inmutables para compliance.
- **Decisión:** Implementar triggers que prevengan UPDATE y DELETE en tablas de auditoría.
- **Consecuencias:**
  - ✅ Inmutabilidad garantizada a nivel de BD
  - ✅ Compliance con ISO 27001, SOC 2
  - ✅ Prevención de modificaciones maliciosas
  - ⚠️ Imposibilidad de corregir errores de datos
  - ⚠️ Requiere proceso formal de enmiendas
  - ⚠️ Necesita documentación clara de inmutabilidad

### 23.6. ADR-PERF-UC03-006: Regulatory Validation Caching

- **Estado**: ✅ Accepted
- **Contexto:** Las validaciones con SENASA y Stud Book son costosas (~2000ms) y pueden repetirse para el mismo microchip/UELN.
- **Decisión:** Implementar cache de 24 horas para validaciones regulatorias.
- **Consecuencias:**
  - ✅ Latencia reducida de 2000ms a 5ms para cache hits
  - ✅ Menor carga en APIs externas
  - ✅ Mejor escalabilidad
  - ⚠️ Posible stale data (mitigado con TTL)
  - ⚠️ Requiere invalidación de cache cuando hay cambios
  - ⚠️ Necesita monitoring de cache hit rate

### 23.7. ADR-PERF-UC03-007: Legal Hold Status Caching

- **Estado**: ✅ Accepted
- **Contexto:** La validación de Legal Hold con HOUSHI es costosa (~2000ms) y puede repetirse para el mismo equino.
- **Decisión:** Implementar cache de 1 hora para estado de Legal Hold.
- **Consecuencias:**
  - ✅ Latencia reducida de 2000ms a 50ms para cache hits
  - ✅ Menor carga en HOUSHI API
  - ✅ Mejor escalabilidad
  - ⚠️ Posible stale data (mitigado con TTL corto)
  - ⚠️ Requiere invalidación de cache cuando hay cambios
  - ⚠️ Necesita monitoring de cache hit rate

### 23.8. ADR-PERF-UC03-008: DID Migration Caching

- **Estado**: ✅ Accepted
- **Contexto:** La migración de DID es costosa (~150ms) y puede repetirse para el mismo equino en caso de retry.
- **Decisión:** Implementar cache de 5 minutos para migraciones de DID recientes.
- **Consecuencias:**
  - ✅ Latencia reducida de 150ms a 10ms para cache hits
  - ✅ Menor carga en KIZUSHI DID Resolver
  - ✅ Mejor escalabilidad
  - ⚠️ Posible stale data (mitigado con TTL corto)
  - ⚠️ Requiere invalidación de cache cuando hay cambios
  - ⚠️ Necesita monitoring de cache hit rate

### 23.9. ADR-PERF-UC03-009: Batch Alert Cancellation

- **Estado**: ✅ Accepted
- **Contexto:** Cancelar 4 alertas individualmente genera 4 round-trips a NOTIFY, aumentando latencia.
- **Decisión:** Cancelar las 4 alertas en un solo batch request a NOTIFY.
- **Consecuencias:**
  - ✅ Latencia reducida de 200ms a 50ms
  - ✅ Menor overhead de red
  - ✅ Mejor throughput
  - ⚠️ Requiere API de batch en NOTIFY
  - ⚠️ Error handling más complejo (partial success)
  - ⚠️ Necesita idempotency para retries

### 23.10. ADR-PERF-UC03-010: Async Notifications para Stakeholders

- **Estado**: ✅ Accepted
- **Contexto:** Las notificaciones a stakeholders (propietario, coordinador, SENASA, Stud Book, OMOTE) no deben bloquear la respuesta al cliente.
- **Decisión:** Implementar notificaciones de forma asíncrona vía eventos de dominio.
- **Consecuencias:**
  - ✅ Respuesta rápida al cliente (< 3000ms)
  - ✅ Resiliencia ante fallos de sistemas downstream
  - ✅ Mejor performance percibida
  - ⚠️ Eventual consistency
  - ⚠️ Requiere retry + DLQ para mensajes asíncronos
  - ⚠️ Necesita monitoring de cola de mensajes

---

## 24. Riesgos Específicos de Performance

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-PERF-UC03-001** | SENASA/Stud Book APIs caen durante regularización | 3 | 4 | 12 | Circuit breakers + fallbacks + reconciliation job | Integration Lead |
| **RISK-PERF-UC03-002** | HOUSHI API no disponible para Legal Hold | 2 | 5 | 10 | Fail-Closed + manual review + SLA de resolución | Integration Lead |
| **RISK-PERF-UC03-003** | ZKP generation bloquea regularización | 3 | 4 | 12 | Async ZKP + fallback manual | Crypto Lead |
| **RISK-PERF-UC03-004** | Unit of Work transaction falla parcialmente | 2 | 5 | 10 | Rollback automático + retry | DBA Lead |
| **RISK-PERF-UC03-005** | Optimistic locking contention alta | 3 | 3 | 9 | Rate limiting per equino + exponential backoff | Architect |
| **RISK-PERF-UC03-006** | Append-only tables crecen demasiado rápido | 3 | 3 | 9 | Archiving + partitioning + monitoring | DBA Lead |
| **RISK-PERF-UC03-007** | DID migration deja equino en estado inconsistente | 2 | 5 | 10 | Transacción ACID + rollback automático | Architect |
| **RISK-PERF-UC03-008** | Alertas no se cancelan correctamente | 3 | 3 | 9 | Testing exhaustivo + monitoring | SRE Lead |
| **RISK-PERF-UC03-009** | Notificaciones regulatorias fallan | 3 | 3 | 9 | Retry + DLQ + monitoring | Integration Lead |
| **RISK-PERF-UC03-010** | Performance degradation por regulatory API latency | 4 | 4 | 16 | Caching + circuit breakers + fallbacks | Integration Lead |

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
| `09_Cryptographic_Standards.md` | Benchmarks de PQC, ZKP |
| `Observability_Strategy.md` | Monitoreo y alertas |
| `Disaster_Recovery_Plan.md` | RTO/RPO |
| `FinOps_and_Cloud_Cost_Model.md` | Costos de infraestructura |
| `Compliance_Framework.md` | Marco regulatorio (Ley 14.346, SENASA) |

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
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Identificación equina |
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
| **ZKP Benchmarking** | Custom scripts, arkworks benchmarks | ZKP performance testing |
| **PQC Benchmarking** | liboqs benchmarks, custom scripts | PQC performance testing |
| **Documentation** | Markdown, Git | Versionado |

---

## 26. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-16 | Gastón Ruiz | Creación inicial de benchmarks de performance con arquitectura de referencia, benchmarks por componente (11), benchmarks por operación (4), benchmarks de Unit of Work, regulatory validation, DID migration, ZKP, append-only tables, optimistic locking, 4 tipos de pruebas (load, stress, spike, endurance), 10 optimizaciones, monitoreo y alertas, 10 ADRs y 10 riesgos |

---

## 27. Anexos

- **Anexo A:** k6 Load Testing Scripts (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/load-tests-uc03/`)
- **Anexo B:** pgbench Configuration (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/pgbench-config-uc03.sql`)
- **Anexo C:** Redis Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/redis-benchmark-results-uc03.csv`)
- **Anexo D:** Kafka Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/kafka-benchmark-results-uc03.csv`)
- **Anexo E:** PQC Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/pqc-benchmark-results-uc03.csv`)
- **Anexo F:** ZKP Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/zkp-benchmark-results-uc03.csv`)
- **Anexo G:** Unit of Work Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/uow-benchmark-results-uc03.csv`)
- **Anexo H:** Regulatory API Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/regulatory-benchmark-results-uc03.csv`)
- **Anexo I:** Append-Only Table Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/append-only-benchmark-results-uc03.csv`)
- **Anexo J:** Optimistic Locking Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/optimistic-locking-benchmark-results-uc03.csv`)
- **Anexo K:** Grafana Dashboard Templates (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/grafana-dashboards-uc03/`)
- **Anexo L:** Prometheus Alert Rules (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/prometheus-alerts-uc03.yml`)
- **Anexo M:** OpenTelemetry Configuration (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/otel-config-uc03.yml`)
- **Anexo N:** PostgreSQL Configuration (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/postgresql-uc03.conf`)
- **Anexo O:** Redis Configuration (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/redis-uc03.conf`)
- **Anexo P:** Kafka Configuration (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/kafka-uc03.properties`)
- **Anexo Q:** ISO 25010 Performance Efficiency Standard
- **Anexo R:** k6 Documentation (`https://k6.io/docs/`)
- **Anexo S:** OpenTelemetry Specification (`https://opentelemetry.io/docs/`)
- **Anexo T:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo U:** SENASA Resolución 211/2019 - Identificación Equina
- **Anexo V:** W3C DID Core Specification
- **Anexo W:** RFC 3126 - Long-Term Validation
- **Anexo X:** RFC 3161 - Timestamps

---

<div align="center">
<i>馬 — "Caballo" — Performance optimizada como pilar de compliance regulatorio en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-03 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>⚡ Este documento contiene los benchmarks de performance específicos del UC UMA-03. Acceso obligatorio para SREs, Performance Engineers, Architects, Legal Counsel y Compliance Officers.</i>
</div>