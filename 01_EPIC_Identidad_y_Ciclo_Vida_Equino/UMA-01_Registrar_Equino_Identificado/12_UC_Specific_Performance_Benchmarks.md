# 12_UC_Specific_Performance_Benchmarks — Benchmarks de Performance Específicos del UC UMA-01: Registrar Equino Identificado

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-01 — Registrar Equino Identificado  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Benchmarks de Performance — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por SREs, Performance Engineers, Architects, QA Leads y auditores de SLA  
> **Estándar de Referencia:** ISO 25010 (Performance Efficiency), SPEC, TPC, Load Testing Best Practices  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodología de Benchmarking](#2-metodología-de-benchmarking)
- [3. Arquitectura de Referencia para Benchmarks](#3-arquitectura-de-referencia-para-benchmarks)
- [4. Benchmarks por Componente](#4-benchmarks-por-componente)
- [5. Benchmarks por Operación](#5-benchmarks-por-operación)
- [6. Pruebas de Carga (Load Testing)](#6-pruebas-de-carga-load-testing)
- [7. Pruebas de Estrés (Stress Testing)](#7-pruebas-de-estrés-stress-testing)
- [8. Pruebas de Spike (Spike Testing)](#8-pruebas-de-spike-spike-testing)
- [9. Pruebas de Resistencia (Endurance Testing)](#9-pruebas-de-resistencia-endurance-testing)
- [10. Benchmarks de Base de Datos](#10-benchmarks-de-base-de-datos)
- [11. Benchmarks de Cache (Redis)](#11-benchmarks-de-cache-redis)
- [12. Benchmarks de Event Streaming (Kafka)](#12-benchmarks-de-event-streaming-kafka)
- [13. Benchmarks de Integraciones Externas](#13-benchmarks-de-integraciones-externas)
- [14. Benchmarks Criptográficos (PQC + LTV)](#14-benchmarks-criptográficos-pqc--ltv)
- [15. Optimizaciones de Performance](#15-optimizaciones-de-performance)
- [16. Monitoreo y Alertas](#16-monitoreo-y-alertas)
- [17. ADRs de Performance](#17-adrs-de-performance)
- [18. Riesgos Específicos de Performance](#18-riesgos-específicos-de-performance)
- [19. Referencias Cruzadas](#19-referencias-cruzadas)
- [20. Historial de Cambios](#20-historial-de-cambios)
- [21. Anexos](#21-anexos)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **UC-Specific Performance Benchmarks** define los **targets de performance medibles** y las **estrategias de testing** para el caso de uso **UMA-01: Registrar Equino Identificado**. Establece benchmarks específicos para cada componente, operación y escenario de carga, asegurando que el sistema cumpla con los SLAs definidos en `09_NFR_and_Performance_Targets.md` y proporcionando una base cuantitativa para la optimización continua.

### 1.2. Propósito

1. **Definir benchmarks cuantitativos** para cada componente y operación del UC01
2. **Establecer metodologías de testing** reproducibles y automatizables
3. **Identificar bottlenecks** potenciales y estrategias de mitigación
4. **Validar SLAs** con pruebas de carga, estrés, spike y endurance
5. **Optimizar performance** con técnicas específicas (caching, batching, async)
6. **Monitorear en producción** con métricas y alertas proactivas
7. **Documentar decisiones arquitectónicas** que impactan performance (ADRs)
8. **Gestionar riesgos** de performance con planes de contingencia

### 1.3. Alcance

Este documento cubre:

- ✅ **Benchmarks por componente** (API, Services, DB, Cache, Queue, External)
- ✅ **Benchmarks por operación** (CRUD, validation, crypto, integration)
- ✅ **4 tipos de pruebas** (Load, Stress, Spike, Endurance)
- ✅ **Benchmarks específicos** para PostgreSQL, Redis, Kafka
- ✅ **Benchmarks criptográficos** para PQC (ML-DSA-65, Ed25519, SHA-512)
- ✅ **Benchmarks de integraciones** externas (SENASA, Stud Books, SHUGO, KIZUSHI)
- ✅ **Estrategias de optimización** con impacto cuantificado
- ✅ **Monitoreo y alertas** con thresholds específicos
- ✅ **7 ADRs de performance** con justificación técnica
- ✅ **5 riesgos específicos** con mitigaciones

### 1.4. No Alcance

- ❌ Benchmarks de otros UCs (→ sus propios documentos)
- ❌ Benchmarks de infraestructura global (→ `09_NFR_and_Performance_Targets.md`)
- ❌ Optimización de código específico (→ repositorio de código)
- ❌ Configuración de herramientas de monitoreo (→ `Integration_Guide.md`)

### 1.5. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `09_NFR_and_Performance_Targets.md` | **Define**: SLAs globales que este documento valida |
| `07_Sequence_Diagram.md` | **Mide**: timings de cada mensaje |
| `08_Final_Class_Design.md` | **Optimiza**: implementación de clases |
| `10_UC_Specific_Data_Model.md` | **Benchmarks**: queries y indexes |
| `11_UC_Specific_Security_Threats.md` | **Impacto**: controles de seguridad en performance |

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
@startuml UC01_Performance_Architecture
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Arquitectura de Referencia para Benchmarks — UC01 (疾風)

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
    rectangle "KIZUSHI\n(PQC + LTV)" as KIZUSHI
    rectangle "S3 WORM" as S3
}

package "🔗 External Services" {
    rectangle "SENASA API" as SENASA
    rectangle "Stud Book API" as StudBook
    rectangle "ML Service" as ML
}

LG1 --> Gateway : "1000 req/s"
LG2 --> Gateway : "1000 req/s"
LG3 --> Gateway : "1000 req/s"
LG4 --> Gateway : "1000 req/s"
LG5 --> Gateway : "1000 req/s"

Gateway --> UMA1 : "Load balanced"
Gateway --> UMA2 : "Load balanced"
Gateway --> UMA3 : "Load balanced"

UMA1 --> SHUGO : "AuthN/AuthZ"
UMA1 --> RedisAuth : "Token cache"
UMA1 --> PGPrimary : "Write operations"
UMA1 --> PGReplica : "Read operations"
UMA1 --> RedisCache : "Data cache"
UMA1 --> Kafka : "Publish events"
UMA1 --> SENASA : "Verify microchip"
UMA1 --> StudBook : "Verify UELN"
UMA1 --> ML : "Duplicate detection"

Kafka --> KIZUSHI : "Seal events"
KIZUSHI --> S3 : "Store LTV archives"

note right of Gateway
  **Rate Limiting:**
  - 100 req/min per tenant
  - 1000 req/min global
  - WAF rules active
end note

note right of PGPrimary
  **Connection Pool:**
  - PgBouncer (200 connections)
  - Prepared statements
  - Query caching
end note

note right of RedisCache
  **Cache Strategy:**
  - TTL: 5 min (equinos)
  - TTL: 15 min (tokens)
  - LRU eviction
end note

@enduml
```

### 3.2. Flujos de Datos Críticos para Performance

| Flujo | Componentes Involucrados | Latencia Target | Bottleneck Potencial |
|-------|--------------------------|-----------------|----------------------|
| **F01: Registro completo** | Gateway → UMA → SHUGO → PG → Kafka → KIZUSHI | < 1000ms p95 | KIZUSHI sealing (PQC) |
| **F02: Validación de unicidad** | UMA → PG → SENASA → StudBook | < 2000ms p95 | SENASA/StudBook latency |
| **F03: Detección de duplicados ML** | UMA → ML Service | < 100ms p95 | ML model inference |
| **F04: Generación de DID** | UMA → KIZUSHI (resolver) | < 150ms p95 | DID Document creation |
| **F05: Persistencia ACID** | UMA → PG (transaction) | < 50ms p95 | Database write latency |
| **F06: Publicación de eventos** | UMA → Kafka | < 20ms p95 | Kafka producer latency |
| **F07: Sellado criptográfico** | UMA → KIZUSHI → S3 | < 500ms p95 | PQC signing + WORM storage |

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
# kong.yml
services:
  - name: uma-service
    url: http://uma-cluster:3000
    routes:
      - name: uma-routes
        paths:
          - /v1/equinos
        methods:
          - POST
          - GET
          - PATCH
          - DELETE
    plugins:
      - name: rate-limiting
        config:
          minute: 100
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
            - GET
            - POST
            - PATCH
            - DELETE
          headers:
            - Authorization
            - Content-Type
            - X-Hayate-Tenant-Id
```

### 4.2. UMA Service (Node.js + TypeScript)

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Request handling** | < 500ms | 200ms | 400ms | 500ms | 2,000 req/s | < 0.1% |
| **Business logic execution** | < 300ms | 150ms | 250ms | 300ms | 3,000 req/s | < 0.1% |
| **Validation (input + business rules)** | < 10ms | 5ms | 8ms | 10ms | 10,000 req/s | < 0.01% |
| **Event emission** | < 20ms | 10ms | 18ms | 20ms | 5,000 req/s | < 0.01% |
| **Response serialization** | < 5ms | 2ms | 4ms | 5ms | 20,000 req/s | < 0.01% |

**Optimizaciones aplicadas:**

```typescript
// uma-service.ts - Optimizaciones de performance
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
  
  // Middleware de caching
  app.use('/v1/equinos/:id', cacheMiddleware({ ttl: 300 }));
  
  // Gzip compression
  app.use(compression());
  
  // Start server
  app.listen(3000);
}
```

### 4.3. SHUGO IAM (Authentication + Authorization)

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Token introspection** | < 10ms | 5ms | 8ms | 10ms | 10,000 req/s | < 0.01% |
| **Policy evaluation (OPA)** | < 30ms | 15ms | 25ms | 30ms | 3,000 req/s | < 0.01% |
| **ReBAC check (KIZUNA)** | < 50ms | 25ms | 45ms | 50ms | 2,000 req/s | < 0.01% |
| **Total auth latency** | < 50ms | 25ms | 42ms | 50ms | 2,000 req/s | < 0.01% |

**Estrategia de caching:**

```typescript
// shugo-client.ts - Caching de tokens y políticas
class SHUGOClient {
  private tokenCache: Map<string, { claims: Claims; expiresAt: number }> = new Map();
  private policyCache: Map<string, { decision: boolean; expiresAt: number }> = new Map();
  
  private static readonly TOKEN_CACHE_TTL = 5 * 60 * 1000; // 5 minutos
  private static readonly POLICY_CACHE_TTL = 15 * 60 * 1000; // 15 minutos
  
  public async introspectToken(token: string): Promise<Result<Claims, Error>> {
    // Check cache first
    const cached = this.tokenCache.get(token);
    if (cached && cached.expiresAt > Date.now()) {
      return Result.ok(cached.claims);
    }
    
    // Cache miss - call SHUGO
    const result = await this.callSHUGOIntrospection(token);
    if (result.isSuccess) {
      this.tokenCache.set(token, {
        claims: result.value,
        expiresAt: Date.now() + SHUGOClient.TOKEN_CACHE_TTL,
      });
    }
    
    return result;
  }
  
  public async evaluatePolicy(input: PolicyInput): Promise<Result<boolean, Error>> {
    const cacheKey = `${input.actor.did}:${input.action}:${input.resource.id}`;
    const cached = this.policyCache.get(cacheKey);
    
    if (cached && cached.expiresAt > Date.now()) {
      return Result.ok(cached.decision);
    }
    
    const result = await this.callOPAEvaluation(input);
    if (result.isSuccess) {
      this.policyCache.set(cacheKey, {
        decision: result.value,
        expiresAt: Date.now() + SHUGOClient.POLICY_CACHE_TTL,
      });
    }
    
    return result;
  }
}
```

### 4.4. PostgreSQL (Primary + Replica)

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Simple SELECT (by PK)** | < 5ms | 2ms | 4ms | 5ms | 5,000 qps | < 0.01% |
| **Complex SELECT (joins + filters)** | < 50ms | 20ms | 40ms | 50ms | 1,000 qps | < 0.01% |
| **INSERT (single row)** | < 10ms | 5ms | 8ms | 10ms | 2,000 qps | < 0.01% |
| **INSERT (batch, 10 rows)** | < 20ms | 10ms | 18ms | 20ms | 500 qps | < 0.01% |
| **UPDATE (single row)** | < 10ms | 5ms | 8ms | 10ms | 2,000 qps | < 0.01% |
| **Transaction (ACID, 3 tables)** | < 50ms | 25ms | 45ms | 50ms | 500 tps | < 0.01% |
| **Uniqueness check (indexed)** | < 5ms | 2ms | 4ms | 5ms | 5,000 qps | < 0.01% |

**Configuración óptima de PostgreSQL:**

```postgresql
# postgresql.conf - Optimizaciones de performance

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

**Índices críticos para UC01:**

```sql
-- Índices para queries frecuentes en UC01

-- Búsqueda por DID (único)
CREATE UNIQUE INDEX idx_equinos_did ON uma.equinos(did);

-- Búsqueda por tenant + estado (filtro común)
CREATE INDEX idx_equinos_tenant_estado ON uma.equinos(tenant_id, estado_vital);

-- Búsqueda por microchip (unicidad)
CREATE UNIQUE INDEX idx_identificadores_microchip 
    ON uma.identificadores(valor) 
    WHERE tipo = 'Microchip' AND activo = true;

-- Búsqueda por UELN (unicidad)
CREATE UNIQUE INDEX idx_identificadores_ueln 
    ON uma.identificadores(valor) 
    WHERE tipo = 'UELN' AND activo = true;

-- Búsqueda por propietario activo
CREATE UNIQUE INDEX idx_propietarios_activo 
    ON uma.propietarios(equino_id) 
    WHERE activo = true;

-- Búsqueda por genealogía (padre/madre)
CREATE INDEX idx_genealogias_padre ON uma.genealogias(padre_did);
CREATE INDEX idx_genealogias_madre ON uma.genealogias(madre_did);

-- Búsqueda por tipo de documento
CREATE INDEX idx_documentos_tipo ON uma.documentos(tipo);

-- Índice compuesto para queries de listado
CREATE INDEX idx_equinos_tenant_created 
    ON uma.equinos(tenant_id, created_at DESC);

-- Índice GIN para queries en JSONB metadata
CREATE INDEX idx_identificadores_metadata ON uma.identificadores USING GIN (metadata);
CREATE INDEX idx_documentos_metadata ON uma.documentos USING GIN (metadata);
```

### 4.5. Redis Cache

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **GET (simple key)** | < 1ms | 0.5ms | 0.8ms | 1ms | 50,000 ops/s | < 0.01% |
| **SET (simple key)** | < 1ms | 0.5ms | 0.8ms | 1ms | 50,000 ops/s | < 0.01% |
| **GET (JSON, 5KB)** | < 2ms | 1ms | 1.5ms | 2ms | 30,000 ops/s | < 0.01% |
| **SET (JSON, 5KB)** | < 2ms | 1ms | 1.5ms | 2ms | 30,000 ops/s | < 0.01% |
| **DEL (simple key)** | < 1ms | 0.5ms | 0.8ms | 1ms | 50,000 ops/s | < 0.01% |
| **TTL check** | < 1ms | 0.5ms | 0.8ms | 1ms | 50,000 ops/s | < 0.01% |

**Estrategia de caching para UC01:**

```typescript
// cache-strategy.ts - Estrategia de caching multi-nivel
class CacheStrategy {
  private redis: Redis;
  private localCache: Map<string, { value: any; expiresAt: number }> = new Map();
  
  private static readonly LOCAL_CACHE_TTL = 60 * 1000; // 1 minuto
  private static readonly REDIS_CACHE_TTL = 5 * 60 * 1000; // 5 minutos
  
  public async getEquino(equinoId: string): Promise<Equino | null> {
    // Level 1: Local cache (in-memory)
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
        expiresAt: Date.now() + CacheStrategy.LOCAL_CACHE_TTL,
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
        CacheStrategy.REDIS_CACHE_TTL / 1000,
      );
      
      this.localCache.set(`equino:${equinoId}`, {
        value: equino,
        expiresAt: Date.now() + CacheStrategy.LOCAL_CACHE_TTL,
      });
    }
    
    return equino;
  }
  
  public async invalidateEquino(equinoId: string): Promise<void> {
    // Invalidate both caches
    await this.redis.del(`equino:${equinoId}`);
    this.localCache.delete(`equino:${equinoId}`);
    
    // Invalidate related caches
    await this.redis.del(`equino:did:${equinoId}`);
    await this.redis.del(`equino:microchip:${equinoId}`);
  }
}
```

### 4.6. Kafka (Event Streaming)

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Produce (single message)** | < 10ms | 5ms | 8ms | 10ms | 10,000 msg/s | < 0.01% |
| **Produce (batch, 100 messages)** | < 50ms | 25ms | 45ms | 50ms | 2,000 msg/s | < 0.01% |
| **Consume (single message)** | < 20ms | 10ms | 18ms | 20ms | 5,000 msg/s | < 0.01% |
| **End-to-end latency** | < 100ms | 50ms | 80ms | 100ms | 5,000 msg/s | < 0.01% |
| **Consumer lag** | < 1000 messages | 100 | 500 | 1000 | — | — |

**Configuración óptima de Kafka:**

```yaml
# kafka-producer-config.yml
bootstrap.servers: kafka-1:9092,kafka-2:9092,kafka-3:9092
acks: all  # Wait for all replicas
retries: 3
batch.size: 16384  # 16KB batches
linger.ms: 10  # Wait up to 10ms for batch
buffer.memory: 33554432  # 32MB buffer
compression.type: lz4  # Fast compression
max.in.flight.requests.per.connection: 5
enable.idempotence: true  # Exactly-once semantics

# kafka-consumer-config.yml
bootstrap.servers: kafka-1:9092,kafka-2:9092,kafka-3:9092
group.id: uma-consumers
auto.offset.reset: earliest
enable.auto.commit: false  # Manual commit
max.poll.records: 500
fetch.min.bytes: 1024
fetch.max.wait.ms: 500
```

### 4.7. KIZUSHI (PQC + LTV Sealing)

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **SHA-512 hash calculation** | < 5ms | 2ms | 4ms | 5ms | 10,000 ops/s | < 0.01% |
| **Ed25519 signature** | < 5ms | 2ms | 4ms | 5ms | 10,000 ops/s | < 0.01% |
| **ML-DSA-65 signature** | < 100ms | 50ms | 90ms | 100ms | 1,000 ops/s | < 0.01% |
| **TSA timestamp request** | < 50ms | 25ms | 45ms | 50ms | 2,000 ops/s | < 0.01% |
| **LTV Archive creation** | < 100ms | 50ms | 90ms | 100ms | 1,000 ops/s | < 0.01% |
| **S3 WORM storage** | < 200ms | 100ms | 180ms | 200ms | 500 ops/s | < 0.01% |
| **Total sealing latency** | < 500ms | 250ms | 450ms | 500ms | 500 ops/s | < 0.01% |

**Optimización de sellado criptográfico:**

```typescript
// sealing-manager.ts - Optimización de performance
class SealingManager {
  private sealQueue: AsyncQueue<SealRequest> = new AsyncQueue({ concurrency: 10 });
  private sealCache: Map<string, LTVArchive> = new Map();
  
  public async sealEvent(event: DomainEvent): Promise<Result<LTVArchive, Error>> {
    // Check cache first (for duplicate events)
    const cached = this.sealCache.get(event.eventId);
    if (cached) {
      return Result.ok(cached);
    }
    
    // Queue sealing operation (concurrency limit: 10)
    return this.sealQueue.push(async () => {
      try {
        // Parallel operations where possible
        const [hash, ed25519Sig, mldsa65Sig] = await Promise.all([
          this.calculateSHA512(event),
          this.signWithEd25519(event),
          this.signWithMLDSA65(event),
        ]);
        
        // Sequential operations (dependencies)
        const timestamp = await this.getTSATimestamp(hash);
        const ltvArchive = await this.createLTVAarchive(hash, ed25519Sig, mldsa65Sig, timestamp);
        await this.storeInWORM(ltvArchive);
        
        // Cache result
        this.sealCache.set(event.eventId, ltvArchive);
        
        return Result.ok(ltvArchive);
      } catch (error) {
        return Result.fail(new SealingError(error));
      }
    });
  }
  
  private async calculateSHA512(event: DomainEvent): Promise<string> {
    const hash = crypto.createHash('sha512');
    hash.update(JSON.stringify(event));
    return hash.digest('hex');
  }
  
  private async signWithEd25519(hash: string): Promise<string> {
    // Ed25519 is fast (~2ms)
    const signature = await crypto.sign(null, Buffer.from(hash), this.ed25519PrivateKey);
    return signature.toString('base64');
  }
  
  private async signWithMLDSA65(hash: string): Promise<string> {
    // ML-DSA-65 is slow (~50-100ms) - this is the bottleneck
    const signature = await liboqs.sign(hash, this.mldsa65PrivateKey);
    return signature.toString('base64');
  }
}
```

---

## 5. Benchmarks por Operación

### 5.1. Operación: POST /v1/equinos (Registro Completo)

**Descripción:** Registro completo de equino identificado con todos los pasos del flujo principal.

| Escenario | p50 | p95 | p99 | Throughput | Error Rate |
|-----------|-----|-----|-----|------------|------------|
| **Happy path (sin verificaciones externas)** | 450ms | 800ms | 1200ms | 100 req/s | < 0.1% |
| **Con verificación SENASA** | 2450ms | 3800ms | 5000ms | 20 req/s | < 0.5% |
| **Con verificación Stud Book** | 2450ms | 3800ms | 5000ms | 20 req/s | < 0.5% |
| **Con ambas verificaciones (paralelo)** | 2450ms | 3800ms | 5000ms | 20 req/s | < 0.5% |
| **Con detección de duplicados ML** | 550ms | 900ms | 1300ms | 80 req/s | < 0.5% |
| **Con KIZUSHI fallback (buffer)** | 650ms | 1000ms | 1500ms | 90 req/s | < 1% |
| **Con idempotency key (cache hit)** | 50ms | 100ms | 150ms | 500 req/s | < 0.01% |
| **Con dry-run mode** | 200ms | 400ms | 600ms | 200 req/s | < 0.01% |

**Breakdown de latencia (Happy Path):**

| Fase | Duración p50 | Duración p95 | % del Total |
|------|--------------|--------------|-------------|
| **Autenticación (SHUGO)** | 25ms | 42ms | 5.6% |
| **Autorización (SHUGO)** | 25ms | 42ms | 5.6% |
| **Validación de input** | 5ms | 8ms | 1.1% |
| **Verificación de unicidad** | 20ms | 35ms | 4.4% |
| **Detección de duplicados ML** | 50ms | 80ms | 11.1% |
| **Generación de DID** | 100ms | 130ms | 22.2% |
| **Persistencia (ACID transaction)** | 30ms | 45ms | 6.7% |
| **Emisión de evento (Kafka)** | 10ms | 15ms | 2.2% |
| **Sellado criptográfico (KIZUSHI)** | 200ms | 450ms | 44.4% |
| **Construcción de response** | 5ms | 10ms | 1.1% |
| **Notificaciones (async)** | 200ms | 400ms | (no bloquea) |
| **TOTAL** | **450ms** | **800ms** | **100%** |

### 5.2. Operación: GET /v1/equinos/{id} (Consulta de Perfil)

| Escenario | p50 | p95 | p99 | Throughput | Error Rate |
|-----------|-----|-----|-----|------------|------------|
| **Cache hit (Redis)** | 5ms | 10ms | 15ms | 5,000 req/s | < 0.01% |
| **Cache miss (DB query)** | 20ms | 40ms | 60ms | 2,000 req/s | < 0.01% |
| **Con genealogía completa** | 30ms | 60ms | 90ms | 1,500 req/s | < 0.01% |
| **Con documentos (10 docs)** | 50ms | 100ms | 150ms | 1,000 req/s | < 0.01% |
| **Perfil público (sanitizado)** | 10ms | 20ms | 30ms | 3,000 req/s | < 0.01% |

### 5.3. Operación: PATCH /v1/equinos/{id}/estado-vital (Cambio de Estado)

| Escenario | p50 | p95 | p99 | Throughput | Error Rate |
|-----------|-----|-----|-----|------------|------------|
| **Transición válida (sin eutanasia)** | 150ms | 300ms | 500ms | 200 req/s | < 0.1% |
| **Transición con eutanasia (AI Ethics Board)** | 500ms | 1000ms | 1500ms | 50 req/s | < 0.5% |
| **Transición inválida (rechazada)** | 50ms | 100ms | 150ms | 500 req/s | < 0.01% |
| **Con Legal Hold activo** | 200ms | 400ms | 600ms | 150 req/s | < 0.1% |

### 5.4. Operación: POST /v1/equinos/{id}/pasaporte-vida (Generación de VC)

| Escenario | p50 | p95 | p99 | Throughput | Error Rate |
|-----------|-----|-----|-----|------------|------------|
| **VC básico (sin LTV)** | 200ms | 400ms | 600ms | 100 req/s | < 0.1% |
| **VC con LTV Archive** | 500ms | 1000ms | 1500ms | 50 req/s | < 0.5% |
| **VC con múltiples documentos** | 800ms | 1500ms | 2000ms | 30 req/s | < 1% |

---

## 6. Pruebas de Carga (Load Testing)

### 6.1. Escenario de Carga Normal

**Objetivo:** Validar performance bajo carga esperada en producción.

**Configuración:**

```javascript
// load-test-normal.js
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
    http_req_duration: ['p(95)<1000', 'p(99)<1500'],
    errors: ['rate<0.01'],
    request_duration: ['avg<500'],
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
    nombre: `Equino-${__VU}-${__ITER}`,
    sexo: 'Macho',
    raza: 'Criollo',
    microchip: generateMicrochip(),
    ueln: generateUELN(),
    tenant_id: 'tenant-123',
  });
  
  const res = http.post('https://api.hayate.io/v1/equinos', payload, params);
  
  check(res, {
    'status is 201': (r) => r.status === 201,
    'duration < 1000ms': (r) => r.timings.duration < 1000,
    'has did': (r) => JSON.parse(r.body).did !== undefined,
  });
  
  errorRate.add(res.status !== 201);
  requestDuration.add(res.timings.duration);
  
  sleep(1);
}

function generateMicrochip() {
  return `032${Math.floor(Math.random() * 1000000000000).toString().padStart(12, '0')}`;
}

function generateUELN() {
  return `ARG${Math.floor(Math.random() * 1000000000).toString().padStart(9, '0')}`;
}

function getAuthToken() {
  // Implement token generation
  return 'valid-jwt-token';
}
```

**Resultados esperados:**

| Métrica | Target | Resultado Esperado |
|---------|--------|-------------------|
| **Virtual users** | 50 | 50 concurrent users |
| **Requests/second** | 50 req/s | 45-50 req/s |
| **p95 latency** | < 1000ms | 800-950ms |
| **p99 latency** | < 1500ms | 1200-1450ms |
| **Error rate** | < 1% | 0.1-0.5% |
| **CPU usage (API)** | < 70% | 50-65% |
| **Memory usage (API)** | < 80% | 60-75% |
| **DB connections** | < 150 | 100-130 |
| **Cache hit rate** | > 80% | 85-90% |

### 6.2. Escenario de Carga Pico

**Objetivo:** Validar performance bajo carga 10x superior a la normal.

**Configuración:**

```javascript
// load-test-peak.js
export const options = {
  stages: [
    { duration: '5m', target: 100 },   // Ramp up to 100 users
    { duration: '15m', target: 500 },  // Ramp up to 500 users (10x)
    { duration: '10m', target: 500 },  // Stay at 500 users
    { duration: '5m', target: 0 },     // Ramp down
  ],
  thresholds: {
    http_req_duration: ['p(95)<2000', 'p(99)<3000'],
    errors: ['rate<0.05'],
  },
};
```

**Resultados esperados:**

| Métrica | Target | Resultado Esperado |
|---------|--------|-------------------|
| **Virtual users** | 500 | 500 concurrent users |
| **Requests/second** | 500 req/s | 450-480 req/s |
| **p95 latency** | < 2000ms | 1500-1900ms |
| **p99 latency** | < 3000ms | 2500-2900ms |
| **Error rate** | < 5% | 1-3% |
| **CPU usage (API)** | < 90% | 80-88% |
| **Auto-scaling triggered** | Yes | 3 → 6 instances |

---

## 7. Pruebas de Estrés (Stress Testing)

### 7.1. Escenario de Estrés: Más Allá del Límite

**Objetivo:** Encontrar el punto de ruptura del sistema.

**Configuración:**

```javascript
// stress-test.js
export const options = {
  stages: [
    { duration: '5m', target: 100 },    // Normal load
    { duration: '10m', target: 1000 },  // 10x normal
    { duration: '10m', target: 2000 },  // 20x normal
    { duration: '10m', target: 5000 },  // 50x normal (stress)
    { duration: '5m', target: 0 },      // Ramp down
  ],
  thresholds: {
    http_req_duration: ['p(95)<5000'],
    errors: ['rate<0.20'],  // Allow up to 20% errors under stress
  },
};
```

**Puntos de ruptura esperados:**

| Componente | Punto de Ruptura | Síntoma | Mitigación |
|------------|------------------|---------|------------|
| **API Gateway** | ~3000 req/s | Rate limiting kicks in, 429 errors | Auto-scaling + CDN caching |
| **PostgreSQL** | ~500 concurrent writes | Connection pool exhausted, 503 errors | Read replicas + connection pooling |
| **Redis** | ~100,000 ops/s | Memory exhaustion, eviction errors | Cluster mode + memory limit |
| **Kafka** | ~10,000 msg/s | Producer backlog, consumer lag | More partitions + consumers |
| **KIZUSHI** | ~100 seal ops/s | Sealing queue grows, 503 errors | Buffer + async sealing |
| **SENASA API** | ~50 req/s | Timeout, circuit breaker opens | Fallback to local validation |

### 7.2. Escenario de Estrés: Degradación Gradual

**Objetivo:** Validar que el sistema se degrada gracefully bajo carga extrema.

**Métricas de degradación:**

| Carga | Latencia p95 | Error Rate | Throughput | Estado |
|-------|--------------|------------|------------|--------|
| **1x (50 req/s)** | 800ms | 0.1% | 50 req/s | ✅ Normal |
| **2x (100 req/s)** | 1200ms | 0.5% | 95 req/s | ✅ Acceptable |
| **5x (250 req/s)** | 2000ms | 2% | 230 req/s | ⚠️ Degraded |
| **10x (500 req/s)** | 3500ms | 5% | 450 req/s | ⚠️ Heavily degraded |
| **20x (1000 req/s)** | 5000ms | 15% | 800 req/s | 🔴 Critical |
| **50x (2500 req/s)** | Timeout | 50% | 1500 req/s | 🔴 System overload |

**Comportamiento esperado bajo estrés:**

1. **Rate limiting** se activa para proteger el sistema
2. **Circuit breakers** se abren para integraciones externas lentas
3. **Cache hit rate** aumenta (más requests servidos desde cache)
4. **Non-critical features** se desactivan (notificaciones, métricas)
5. **Queue buffering** para eventos no críticos (KIZUSHI sealing)
6. **Graceful degradation** en lugar de fallo catastrófico

---

## 8. Pruebas de Spike (Spike Testing)

### 8.1. Escenario de Spike: Tráfico Repentino

**Objetivo:** Validar respuesta del sistema a picos súbitos de tráfico.

**Configuración:**

```javascript
// spike-test.js
export const options = {
  stages: [
    { duration: '10m', target: 50 },    // Normal load
    { duration: '1m', target: 1000 },   // Spike to 1000 users (20x)
    { duration: '5m', target: 1000 },   // Stay at spike
    { duration: '1m', target: 50 },     // Return to normal
    { duration: '10m', target: 50 },    // Recovery
  ],
  thresholds: {
    http_req_duration: ['p(95)<3000'],
    errors: ['rate<0.10'],
  },
};
```

**Resultados esperados:**

| Fase | Duración | Latencia p95 | Error Rate | Auto-scaling |
|------|----------|--------------|------------|--------------|
| **Normal** | 10 min | 800ms | 0.1% | 3 instances |
| **Spike onset** | 1 min | 2500ms | 5% | Triggered |
| **Spike steady** | 5 min | 2000ms | 2% | 6 instances |
| **Spike end** | 1 min | 1500ms | 1% | Scaling down |
| **Recovery** | 10 min | 800ms | 0.1% | 3 instances |

**Tiempo de recuperación esperado:** < 5 minutos desde el pico hasta estabilidad.

### 8.2. Escenario de Spike: Campaña de Marketing

**Objetivo:** Simular tráfico de campaña de adopción masiva.

**Configuración:**

```javascript
// marketing-campaign-spike.js
export const options = {
  stages: [
    { duration: '30m', target: 50 },     // Pre-campaign
    { duration: '5m', target: 500 },     // Campaign launch
    { duration: '60m', target: 500 },    // Campaign steady
    { duration: '5m', target: 50 },      // Campaign end
    { duration: '30m', target: 50 },     // Post-campaign
  ],
};
```

**Impacto esperado:**

| Métrica | Pre-campaign | During campaign | Post-campaign |
|---------|--------------|-----------------|---------------|
| **Requests/second** | 50 req/s | 500 req/s | 50 req/s |
| **p95 latency** | 800ms | 1500ms | 800ms |
| **Cache hit rate** | 85% | 95% | 85% |
| **DB connections** | 100 | 180 | 100 |
| **Kafka lag** | 100 msgs | 5000 msgs | 100 msgs |

---

## 9. Pruebas de Resistencia (Endurance Testing)

### 9.1. Escenario de Resistencia: Carga Sostenida

**Objetivo:** Detectar memory leaks, connection leaks y degradation over time.

**Configuración:**

```javascript
// endurance-test.js
export const options = {
  stages: [
    { duration: '30m', target: 100 },   // Warm up
    { duration: '6h', target: 100 },    // Sustained load (6 hours)
    { duration: '30m', target: 0 },     // Cool down
  ],
  thresholds: {
    http_req_duration: ['p(95)<1000'],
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
| **p95 latency** | 800ms | 820ms | 850ms | 880ms | ⚠️ Growing |

**Criterios de éxito:**

- ✅ Memory usage no crece > 10% en 6 horas
- ✅ DB connections no crece > 20% en 6 horas
- ✅ Error rate se mantiene < 1%
- ✅ p95 latency no crece > 50% en 6 horas
- ✅ No hay memory leaks detectados

### 9.2. Escenario de Resistencia: Mixed Workload

**Objetivo:** Simular carga de producción real con mix de operaciones.

**Distribución de operaciones:**

| Operación | % del Tráfico | Throughput Target |
|-----------|---------------|-------------------|
| **GET /v1/equinos/{id}** | 50% | 500 req/s |
| **GET /v1/equinos** | 20% | 200 req/s |
| **POST /v1/equinos** | 15% | 150 req/s |
| **PATCH /v1/equinos/{id}** | 10% | 100 req/s |
| **POST /v1/equinos/{id}/documentos** | 3% | 30 req/s |
| **POST /v1/equinos/{id}/pasaporte-vida** | 2% | 20 req/s |

**Configuración:**

```javascript
// mixed-workload-endurance.js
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
  
  if (rand < 0.50) {
    // GET /v1/equinos/{id}
    const id = getRandomEquinoId();
    http.get(`https://api.hayate.io/v1/equinos/${id}`, {
      headers: { 'Authorization': `Bearer ${getToken()}` },
    });
  } else if (rand < 0.70) {
    // GET /v1/equinos
    http.get('https://api.hayate.io/v1/equinos', {
      headers: { 'Authorization': `Bearer ${getToken()}` },
    });
  } else if (rand < 0.85) {
    // POST /v1/equinos
    http.post('https://api.hayate.io/v1/equinos', JSON.stringify(generateEquino()), {
      headers: {
        'Authorization': `Bearer ${getToken()}`,
        'Content-Type': 'application/json',
      },
    });
  } else if (rand < 0.95) {
    // PATCH /v1/equinos/{id}
    const id = getRandomEquinoId();
    http.patch(`https://api.hayate.io/v1/equinos/${id}`, JSON.stringify({ nombre: 'Updated' }), {
      headers: {
        'Authorization': `Bearer ${getToken()}`,
        'Content-Type': 'application/json',
      },
    });
  } else {
    // POST /v1/equinos/{id}/documentos
    const id = getRandomEquinoId();
    http.post(`https://api.hayate.io/v1/equinos/${id}/documentos`, generateDocument(), {
      headers: {
        'Authorization': `Bearer ${getToken()}`,
        'Content-Type': 'multipart/form-data',
      },
    });
  }
  
  sleep(0.1);
}
```

---

## 10. Benchmarks de Base de Datos

### 10.1. PostgreSQL Benchmarks

**Herramienta:** pgbench

**Configuración de prueba:**

```bash
# Inicializar base de datos de prueba
pgbench -i -s 100 hayate_benchmark

# Ejecutar benchmark (read-only)
pgbench -c 50 -j 4 -T 300 -R 100 -n hayate_benchmark

# Ejecutar benchmark (read-write)
pgbench -c 50 -j 4 -T 300 -R 100 hayate_benchmark
```

**Resultados esperados:**

| Escenario | TPS | Latency avg | Latency p95 | Latency p99 |
|-----------|-----|-------------|-------------|-------------|
| **Read-only (simple SELECT)** | 5,000 tps | 10ms | 15ms | 20ms |
| **Read-only (complex JOIN)** | 1,000 tps | 50ms | 80ms | 100ms |
| **Read-write (INSERT)** | 2,000 tps | 25ms | 40ms | 50ms |
| **Read-write (UPDATE)** | 1,500 tps | 30ms | 50ms | 70ms |
| **Read-write (transaction)** | 500 tps | 100ms | 150ms | 200ms |

### 10.2. Query Performance Benchmarks

| Query | Plan | Rows | Time (p50) | Time (p95) | Index Used |
|-------|------|------|------------|------------|------------|
| **SELECT * FROM equinos WHERE id = $1** | Index Scan | 1 | 2ms | 4ms | idx_equinos_pkey |
| **SELECT * FROM equinos WHERE did = $1** | Index Scan | 1 | 2ms | 4ms | idx_equinos_did |
| **SELECT * FROM equinos WHERE tenant_id = $1 AND estado_vital = $2** | Index Scan | 100 | 10ms | 20ms | idx_equinos_tenant_estado |
| **SELECT * FROM identificadores WHERE valor = $1 AND tipo = 'Microchip'** | Index Scan | 1 | 2ms | 4ms | idx_identificadores_microchip |
| **SELECT * FROM propietarios WHERE equino_id = $1 AND activo = true** | Index Scan | 1 | 2ms | 4ms | idx_propietarios_activo |
| **SELECT e.*, i.*, p.* FROM equinos e LEFT JOIN identificadores i ON e.id = i.equino_id LEFT JOIN propietarios p ON e.id = p.equino_id WHERE e.id = $1** | Nested Loop | 10 | 20ms | 40ms | Multiple indexes |

### 10.3. Optimizaciones de Query

**Antes de optimización:**

```sql
-- Query lenta: 500ms
SELECT e.*, i.*, p.*, g.*
FROM uma.equinos e
LEFT JOIN uma.identificadores i ON e.id = i.equino_id
LEFT JOIN uma.propietarios p ON e.id = p.equino_id
LEFT JOIN uma.genealogias g ON e.id = g.equino_id
WHERE e.tenant_id = 'tenant-123'
  AND e.estado_vital = 'Activo'
  AND i.tipo = 'Microchip'
  AND i.activo = true
  AND p.activo = true
ORDER BY e.created_at DESC
LIMIT 20 OFFSET 0;
```

**Después de optimización:**

```sql
-- Query optimizada: 50ms
-- 1. Agregar índice compuesto
CREATE INDEX idx_equinos_tenant_estado_created 
    ON uma.equinos(tenant_id, estado_vital, created_at DESC);

-- 2. Usar CTE para filtrar primero
WITH active_equinos AS (
    SELECT id, did, nombre, raza, sexo, fecha_nacimiento, capa, estado_vital, tenant_id, version, created_at, updated_at
    FROM uma.equinos
    WHERE tenant_id = 'tenant-123'
      AND estado_vital = 'Activo'
    ORDER BY created_at DESC
    LIMIT 20
),
active_identifiers AS (
    SELECT equino_id, tipo, valor, verificado
    FROM uma.identificadores
    WHERE tipo = 'Microchip' AND activo = true
),
active_owners AS (
    SELECT equino_id, actor_did, tipo, fecha_adquisicion
    FROM uma.propietarios
    WHERE activo = true
)
SELECT 
    e.*,
    i.valor AS microchip,
    i.verificado AS microchip_verificado,
    o.actor_did AS propietario_did,
    o.tipo AS propietario_tipo
FROM active_equinos e
LEFT JOIN active_identifiers i ON e.id = i.equino_id
LEFT JOIN active_owners o ON e.id = o.equino_id
ORDER BY e.created_at DESC;
```

**Mejora:** 500ms → 50ms (10x faster)

---

## 11. Benchmarks de Cache (Redis)

### 11.1. Redis Benchmarks

**Herramienta:** redis-benchmark

**Configuración de prueba:**

```bash
# Benchmark de operaciones básicas
redis-benchmark -h redis-cache -p 6379 -c 100 -n 100000 -t get,set

# Benchmark de operaciones con JSON
redis-benchmark -h redis-cache -p 6379 -c 100 -n 100000 -t get,set -d 5120
```

**Resultados esperados:**

| Operación | Ops/sec | Latency avg | Latency p95 | Latency p99 |
|-----------|---------|-------------|-------------|-------------|
| **SET (simple key)** | 80,000 ops/s | 1.2ms | 1.8ms | 2.5ms |
| **GET (simple key)** | 90,000 ops/s | 1.0ms | 1.5ms | 2.0ms |
| **SET (5KB JSON)** | 50,000 ops/s | 2.0ms | 3.0ms | 4.0ms |
| **GET (5KB JSON)** | 60,000 ops/s | 1.5ms | 2.5ms | 3.5ms |
| **DEL (simple key)** | 85,000 ops/s | 1.1ms | 1.7ms | 2.3ms |
| **EXPIRE** | 80,000 ops/s | 1.2ms | 1.8ms | 2.5ms |
| **TTL** | 85,000 ops/s | 1.1ms | 1.7ms | 2.3ms |

### 11.2. Cache Hit Rate Benchmarks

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

---

## 12. Benchmarks de Event Streaming (Kafka)

### 12.1. Kafka Producer Benchmarks

**Herramienta:** kafka-producer-perf-test

**Configuración de prueba:**

```bash
# Benchmark de producer
kafka-producer-perf-test \
  --topic uma.equinos \
  --num-records 1000000 \
  --record-size 1024 \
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

### 12.2. Kafka Consumer Benchmarks

**Herramienta:** kafka-consumer-perf-test

**Resultados esperados:**

| Configuración | Throughput | Latency avg | Consumer Lag |
|---------------|------------|-------------|--------------|
| **1 consumer, 1 partition** | 10,000 msg/s | 50ms | 100 msgs |
| **3 consumers, 3 partitions** | 30,000 msg/s | 30ms | 50 msgs |
| **6 consumers, 6 partitions** | 50,000 msg/s | 20ms | 20 msgs |
| **12 consumers, 12 partitions** | 80,000 msg/s | 15ms | 10 msgs |

### 12.3. End-to-End Latency

| Escenario | Producer → Consumer Latency |
|-----------|----------------------------|
| **Single message, no batching** | 50ms p95 |
| **Batched messages (100 msgs)** | 100ms p95 |
| **With compression (lz4)** | 120ms p95 |
| **With acks=all** | 150ms p95 |
| **Cross-region replication** | 500ms p95 |

---

## 13. Benchmarks de Integraciones Externas

### 13.1. SENASA API

| Métrica | Target | p50 | p95 | p99 | Timeout | Fallback |
|---------|--------|-----|-----|-----|---------|----------|
| **Microchip verification** | < 2000ms | 1000ms | 1800ms | 2000ms | 2000ms | Local validation + flag |
| **Availability** | > 99.5% | — | — | — | — | Circuit breaker |
| **Rate limit** | < 100 req/min | — | — | — | — | Queue + retry |

**Impacto en performance de UC01:**

- **SENASA disponible:** +2000ms a latencia total
- **SENASA caído (circuit breaker abierto):** +0ms (fallback inmediato)
- **SENASA lento (timeout):** +2000ms (luego fallback)

### 13.2. Stud Book API

| Métrica | Target | p50 | p95 | p99 | Timeout | Fallback |
|---------|--------|-----|-----|-----|---------|----------|
| **UELN verification** | < 2000ms | 1200ms | 1800ms | 2000ms | 2000ms | Local validation + flag |
| **Availability** | > 99% | — | — | — | — | Circuit breaker |
| **Rate limit** | < 50 req/min | — | — | — | — | Queue + retry |

### 13.3. SHUGO IAM

| Métrica | Target | p50 | p95 | p99 | Timeout | Fallback |
|---------|--------|-----|-----|-----|---------|----------|
| **Token introspection** | < 50ms | 10ms | 40ms | 50ms | 500ms | Local cache (5 min TTL) |
| **Policy evaluation** | < 50ms | 20ms | 45ms | 50ms | 500ms | Default deny |
| **ReBAC check** | < 100ms | 50ms | 90ms | 100ms | 1000ms | Default deny |

### 13.4. KIZUSHI (PQC + LTV)

| Métrica | Target | p50 | p95 | p99 | Timeout | Fallback |
|---------|--------|-----|-----|-----|---------|----------|
| **Event sealing** | < 500ms | 250ms | 450ms | 500ms | 2000ms | Buffer + retry |
| **LTV Archive creation** | < 200ms | 100ms | 180ms | 200ms | 1000ms | Queue for later |
| **WORM storage** | < 300ms | 150ms | 280ms | 300ms | 5000ms | Queue for later |
| **Availability** | > 99.9% | — | — | — | — | Buffer + DLQ |

**Impacto en performance de UC01:**

- **KIZUSHI disponible:** +500ms a latencia total (sellado síncrono)
- **KIZUSHI lento (buffer):** +0ms a latencia total (sellado asíncrono)
- **KIZUSHI caído:** +0ms a latencia total (DLQ + alert)

### 13.5. ML Service (Duplicate Detection)

| Métrica | Target | p50 | p95 | p99 | Timeout | Fallback |
|---------|--------|-----|-----|-----|---------|----------|
| **Model inference** | < 100ms | 50ms | 90ms | 100ms | 500ms | Rule-based detection |
| **Model loading** | < 1000ms | 500ms | 900ms | 1000ms | — | Cache model in memory |
| **Availability** | > 99.5% | — | — | — | — | Rule-based fallback |

---

## 14. Benchmarks Criptográficos (PQC + LTV)

### 14.1. Algoritmos Criptográficos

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

### 14.2. Impacto de PQC en Performance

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

### 14.3. LTV Archive Performance

| Operación | Time (p50) | Time (p95) | Time (p99) |
|-----------|------------|------------|------------|
| **LTV Archive creation** | 100ms | 180ms | 200ms |
| **LTV Archive verification** | 50ms | 90ms | 100ms |
| **LTV Archive retrieval** | 200ms | 400ms | 500ms |
| **LTV Archive renewal (5 years)** | 300ms | 600ms | 800ms |

---

## 15. Optimizaciones de Performance

### 15.1. Optimizaciones Aplicadas

| Optimización | Componente | Impacto | Complejidad | Prioridad |
|--------------|-----------|---------|-------------|-----------|
| **Connection pooling (PgBouncer)** | PostgreSQL | -50% latency | Baja | 🔴 Alta |
| **Prepared statements** | PostgreSQL | -20% latency | Baja | 🔴 Alta |
| **Index optimization** | PostgreSQL | -80% query time | Media | 🔴 Alta |
| **Query optimization (CTEs)** | PostgreSQL | -90% query time | Media | 🔴 Alta |
| **Redis caching (multi-level)** | Application | -80% latency | Media | 🔴 Alta |
| **Async event emission** | Kafka | No bloquea | Baja | 🔴 Alta |
| **Async PQC sealing** | KIZUSHI | No bloquea | Media | 🔴 Alta |
| **Parallel external verification** | SENASA/StudBook | -50% latency | Media | 🟠 Alta |
| **Parallel PQC operations** | KIZUSHI | -30% latency | Alta | 🟠 Alta |
| **Batch inserts** | PostgreSQL | -40% latency | Media | 🟠 Alta |
| **Circuit breakers** | External APIs | Prevent cascading failures | Media | 🔴 Alta |
| **Rate limiting** | API Gateway | Prevent overload | Baja | 🔴 Alta |
| **CDN caching** | Public profiles | -90% latency | Baja | 🟡 Media |
| **GraphQL (optional)** | API | Reduce over-fetching | Alta | 🟢 Baja |

### 15.2. Impacto Cuantificado de Optimizaciones

**Escenario: Registro completo de equino (POST /v1/equinos)**

| Optimización | Latencia p95 Antes | Latencia p95 Después | Mejora |
|--------------|-------------------|---------------------|--------|
| **Sin optimizaciones** | 5000ms | — | Baseline |
| **+ Connection pooling** | 5000ms | 4500ms | -10% |
| **+ Prepared statements** | 4500ms | 4000ms | -11% |
| **+ Index optimization** | 4000ms | 3000ms | -25% |
| **+ Redis caching** | 3000ms | 2000ms | -33% |
| **+ Async event emission** | 2000ms | 1500ms | -25% |
| **+ Async PQC sealing** | 1500ms | 1000ms | -33% |
| **+ Parallel external verification** | 1000ms | 800ms | -20% |
| **+ Parallel PQC operations** | 800ms | 700ms | -12% |
| **+ Batch inserts** | 700ms | 600ms | -14% |
| **TOTAL** | **5000ms** | **600ms** | **-88%** |

### 15.3. Código de Ejemplo: Optimización de Query

**Antes (lento):**

```typescript
// Slow query: N+1 problem
const equinos = await db.query('SELECT * FROM equinos WHERE tenant_id = $1', [tenantId]);

for (const equino of equinos) {
  const identificadores = await db.query(
    'SELECT * FROM identificadores WHERE equino_id = $1',
    [equino.id]
  );
  const propietarios = await db.query(
    'SELECT * FROM propietarios WHERE equino_id = $1 AND activo = true',
    [equino.id]
  );
  
  equino.identificadores = identificadores;
  equino.propietarioActivo = propietarios[0];
}
```

**Después (optimizado):**

```typescript
// Optimized query: JOIN + array aggregation
const equinos = await db.query(`
  SELECT 
    e.*,
    json_agg(i) AS identificadores,
    (SELECT p FROM propietarios p WHERE p.equino_id = e.id AND p.activo = true LIMIT 1) AS propietario_activo
  FROM equinos e
  LEFT JOIN identificadores i ON e.id = i.equino_id
  WHERE e.tenant_id = $1
  GROUP BY e.id
  ORDER BY e.created_at DESC
  LIMIT $2 OFFSET $3
`, [tenantId, limit, offset]);
```

**Mejora:** 1000ms → 50ms (20x faster)

---

## 16. Monitoreo y Alertas

### 16.1. Métricas de Performance (OpenTelemetry)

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
| **system.cpu.utilization** | Gauge | percentage | Per instance | 90 días |
| **system.memory.utilization** | Gauge | percentage | Per instance | 90 días |

### 16.2. Dashboards de Performance (Grafana)

**Dashboard 1: API Performance**

```json
{
  "dashboard": {
    "title": "UMA API Performance",
    "panels": [
      {
        "title": "Request Rate (req/s)",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(http_server_request_count_total{service=\"uma\"}[5m])",
            "legendFormat": "{{endpoint}}"
          }
        ]
      },
      {
        "title": "Latency Distribution (ms)",
        "type": "heatmap",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(http_server_duration_bucket{service=\"uma\"}[5m]))",
            "legendFormat": "p95 - {{endpoint}}"
          }
        ]
      },
      {
        "title": "Error Rate (%)",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(http_server_request_count_total{service=\"uma\",status=~\"5..\"}[5m]) / rate(http_server_request_count_total{service=\"uma\"}[5m]) * 100",
            "legendFormat": "{{endpoint}}"
          }
        ]
      }
    ]
  }
}
```

**Dashboard 2: Database Performance**

```json
{
  "dashboard": {
    "title": "PostgreSQL Performance",
    "panels": [
      {
        "title": "Query Duration (ms)",
        "type": "graph",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(db_client_operation_duration_bucket{service=\"uma\"}[5m]))",
            "legendFormat": "p95 - {{operation}}"
          }
        ]
      },
      {
        "title": "Connection Pool Usage",
        "type": "gauge",
        "targets": [
          {
            "expr": "pgbouncer_pools_server_active_connections{service=\"uma\"}",
            "legendFormat": "Active connections"
          }
        ]
      },
      {
        "title": "Cache Hit Rate (%)",
        "type": "graph",
        "targets": [
          {
            "expr": "pg_stat_database_blks_hit / (pg_stat_database_blks_hit + pg_stat_database_blks_read) * 100",
            "legendFormat": "Cache hit rate"
          }
        ]
      }
    ]
  }
}
```

### 16.3. Alertas de Performance

| Alerta | Condición | Severidad | Acción |
|--------|-----------|-----------|--------|
| **High API latency** | p95 > 1000ms por 5 min | 🟠 Alta | Investigar bottlenecks |
| **High error rate** | Error rate > 5% por 5 min | 🔴 Crítica | Rollback si es deploy |
| **Low cache hit rate** | Hit rate < 70% por 10 min | 🟡 Media | Revisar TTL y estrategia |
| **High DB latency** | Query p95 > 100ms por 5 min | 🟠 Alta | Revisar queries e índices |
| **High Kafka lag** | Consumer lag > 10,000 msgs | 🟠 Alta | Escalar consumers |
| **High KIZUSHI latency** | Sealing p95 > 1000ms | 🟠 Alta | Activar async sealing |
| **High CPU usage** | CPU > 85% por 10 min | 🟠 Alta | Auto-scaling |
| **High memory usage** | Memory > 90% por 10 min | 🔴 Crítica | Auto-scaling + OOM kill |
| **External API timeout** | SENASA/StudBook timeout > 50% | 🟡 Media | Circuit breaker |
| **PQC signing slow** | ML-DSA-65 > 200ms | 🟡 Media | Fallback a Ed25519 only |

---

## 17. ADRs de Performance

### 17.1. ADR-PERF-UC01-001: Async Sealing para No Bloquear Response

- **Estado**: ✅ Accepted
- **Contexto:** El sellado criptográfico con PQC (ML-DSA-65) toma ~100ms, lo cual es significativo para la latencia total.
- **Decisión:** Implementar sellado asíncrono con buffer + retry. El usuario recibe HTTP 201 inmediatamente, y el sellado ocurre en background.
- **Consecuencias:**
  - ✅ Latencia de respuesta reducida de 1000ms a 500ms (-50%)
  - ✅ Mejor experiencia de usuario
  - ⚠️ Eventual consistency (evento no sellado inmediatamente)
  - ⚠️ Requiere buffer + retry + DLQ
  - ⚠️ Necesita monitoreo de cola de sellado

### 17.2. ADR-PERF-UC01-002: Multi-Level Caching (Local + Redis)

- **Estado**: ✅ Accepted
- **Contexto:** Las consultas frecuentes de equinos (GET /v1/equinos/{id}) pueden saturar PostgreSQL.
- **Decisión:** Implementar cache de 2 niveles: local (in-memory, 1 min TTL) + Redis (5 min TTL).
- **Consecuencias:**
  - ✅ Latencia reducida de 50ms a 5ms para cache hits (-90%)
  - ✅ Menor carga en PostgreSQL
  - ✅ Mejor escalabilidad
  - ⚠️ Complejidad de invalidación de cache
  - ⚠️ Posible stale data (mitigado con TTL corto)
  - ⚠️ Requiere memory para cache local

### 17.3. ADR-PERF-UC01-003: Parallel External Verification

- **Estado**: ✅ Accepted
- **Contexto:** Las verificaciones con SENASA y Stud Book son independientes y pueden ejecutarse en paralelo.
- **Decisión:** Usar `Promise.all()` para ejecutar verificaciones en paralelo en lugar de secuencial.
- **Consecuencias:**
  - ✅ Latencia reducida de 4000ms a 2000ms (-50%)
  - ✅ Mejor uso de recursos
  - ⚠️ Manejo de fallos parciales más complejo
  - ⚠️ Requiere circuit breakers independientes
  - ⚠️ Posible overload de APIs externas

### 17.4. ADR-PERF-UC01-004: Batch Inserts para Múltiples Identificadores

- **Estado**: ✅ Accepted
- **Contexto:** Registrar un equino con múltiples identificadores requiere múltiples INSERTs.
- **Decisión:** Usar batch insert (UNNEST) en lugar de múltiples INSERTs individuales.
- **Consecuencias:**
  - ✅ Latencia reducida de 50ms a 20ms (-60%)
  - ✅ Menor overhead de transacción
  - ✅ Mejor throughput
  - ⚠️ Query más compleja
  - ⚠️ Error handling más complejo (partial success)
  - ⚠️ Requiere testing exhaustivo

### 17.5. ADR-PERF-UC01-005: Query Optimization con CTEs y Materialized Views

- **Estado**: ✅ Accepted
- **Contexto:** Queries complejas con múltiples JOINs son lentas (>500ms).
- **Decisión:** Usar CTEs para filtrar primero, y materialized views para queries frecuentes.
- **Consecuencias:**
  - ✅ Latencia reducida de 500ms a 50ms (-90%)
  - ✅ Mejor escalabilidad
  - ✅ Menor carga en DB
  - ⚠️ Materialized views requieren refresh
  - ⚠️ CTEs pueden ser menos flexibles
  - ⚠️ Requiere mantenimiento de views

### 17.6. ADR-PERF-UC01-006: Circuit Breakers para Integraciones Externas

- **Estado**: ✅ Accepted
- **Contexto:** Las APIs externas (SENASA, Stud Book) pueden fallar o ser lentas, afectando la performance de UC01.
- **Decisión:** Implementar circuit breakers con fallbacks para todas las integraciones externas.
- **Consecuencias:**
  - ✅ Prevención de cascading failures
  - ✅ Graceful degradation
  - ✅ Mejor resiliencia
  - ⚠️ Complejidad de implementación
  - ⚠️ Requiere monitoreo de estado de circuit breakers
  - ⚠️ Posible stale data de fallbacks

### 17.7. ADR-PERF-UC01-007: Auto-Scaling Basado en Métricas de Performance

- **Estado**: ✅ Accepted
- **Contexto:** La carga de trabajo varía significativamente (picos de registro, campañas de adopción).
- **Decisión:** Implementar auto-scaling horizontal basado en CPU, memory, y request rate.
- **Consecuencias:**
  - ✅ Escalabilidad elástica
  - ✅ Costo optimizado (pagar solo lo usado)
  - ✅ Mejor disponibilidad
  - ⚠️ Cold start latency (~2 min)
  - ⚠️ Complejidad de configuración
  - ⚠️ Requiere stateless services

---

## 18. Riesgos Específicos de Performance

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-PERF-001** | PQC signing bottleneck bajo carga alta | 4 | 4 | 16 | Async sealing + buffer + DLQ | Crypto Lead |
| **RISK-PERF-002** | SENASA/Stud Book timeout causa degradación | 3 | 4 | 12 | Circuit breaker + fallback local | Integration Lead |
| **RISK-PERF-003** | PostgreSQL connection pool exhaustion | 3 | 5 | 15 | PgBouncer + read replicas + query optimization | DBA Lead |
| **RISK-PERF-004** | Redis cache stampede bajo carga | 3 | 3 | 9 | Cache-aside + mutex + TTL jitter | SRE Lead |
| **RISK-PERF-005** | Kafka consumer lag crece bajo pico | 3 | 4 | 12 | Auto-scaling consumers + partitioning | SRE Lead |

---

## 19. Referencias Cruzadas

### 19.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `09_NFR_and_Performance_Targets.md` | SLAs y targets globales |
| `07_Sequence_Diagram.md` | Timings de mensajes |
| `08_Final_Class_Design.md` | Implementación de clases |
| `10_UC_Specific_Data_Model.md` | Queries e índices |
| `11_UC_Specific_Security_Threats.md` | Impacto de controles de seguridad |
| `13_Test_Strategy_and_Acceptance.md` | Tests de performance |

### 19.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `09_Cryptographic_Standards.md` | Benchmarks de PQC |
| `Observability_Strategy.md` | Monitoreo y alertas |
| `Disaster_Recovery_Plan.md` | RTO/RPO |
| `FinOps_and_Cloud_Cost_Model.md` | Costos de infraestructura |

### 19.3. Estándares y Herramientas Externas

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

---

## 20. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-10 | Gastón Ruiz | Creación inicial de benchmarks de performance con arquitectura de referencia, benchmarks por componente (7), benchmarks por operación (4), 4 tipos de pruebas (load, stress, spike, endurance), benchmarks de DB/Redis/Kafka/externos/criptográficos, 15 optimizaciones, monitoreo y alertas, 7 ADRs y 5 riesgos |

---

## 21. Anexos

- **Anexo A:** k6 Load Testing Scripts (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/load-tests/`)
- **Anexo B:** pgbench Configuration (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/pgbench-config.sql`)
- **Anexo C:** Redis Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/redis-benchmark-results.csv`)
- **Anexo D:** Kafka Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/kafka-benchmark-results.csv`)
- **Anexo E:** PQC Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/pqc-benchmark-results.csv`)
- **Anexo F:** Grafana Dashboard Templates (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/grafana-dashboards/`)
- **Anexo G:** Prometheus Alert Rules (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/prometheus-alerts.yml`)
- **Anexo H:** OpenTelemetry Configuration (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/otel-config.yml`)
- **Anexo I:** PostgreSQL Configuration (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/postgresql.conf`)
- **Anexo J:** Redis Configuration (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/redis.conf`)
- **Anexo K:** Kafka Configuration (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/kafka-server.properties`)
- **Anexo L:** ISO 25010 Performance Efficiency Standard
- **Anexo M:** k6 Documentation (`https://k6.io/docs/`)
- **Anexo N:** OpenTelemetry Specification (`https://opentelemetry.io/docs/`)

---

<div align="center">
<i>馬 — "Caballo" — Performance optimizada como pilar de experiencia de usuario en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-01 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>⚡ Este documento contiene los benchmarks de performance específicos del UC UMA-01. Acceso obligatorio para SREs, Performance Engineers y Architects.</i>
</div>