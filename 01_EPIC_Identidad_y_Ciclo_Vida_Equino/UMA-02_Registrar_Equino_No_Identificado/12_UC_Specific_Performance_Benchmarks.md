# 12_UC_Specific_Performance_Benchmarks — Benchmarks de Performance Específicos del UC UMA-02: Registrar Equino No Identificado (NN)

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-02 — Registrar Equino No Identificado (NN)  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Benchmarks de Performance — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por SREs, Performance Engineers, Mobile Performance Specialists, Architects, QA Leads y auditores de SLA  
> **Estándar de Referencia:** ISO 25010 (Performance Efficiency), SPEC, TPC, OWASP MASVS Performance, Load Testing Best Practices, Google RAIL Model (Mobile)  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodología de Benchmarking](#2-metodología-de-benchmarking)
- [3. Arquitectura de Referencia para Benchmarks](#3-arquitectura-de-referencia-para-benchmarks)
- [4. Benchmarks por Componente](#4-benchmarks-por-componente)
- [5. Benchmarks por Operación](#5-benchmarks-por-operación)
- [6. Benchmarks de Offline-First (KIDŌ Engine)](#6-benchmarks-de-offline-first-kidō-engine)
- [7. Benchmarks de Procesamiento de Imagen (EXIF)](#7-benchmarks-de-procesamiento-de-imagen-exif)
- [8. Benchmarks de Geocoding (Location Generalization)](#8-benchmarks-de-geocoding-location-generalization)
- [9. Benchmarks de Cifrado Local (SQLCipher)](#9-benchmarks-de-cifrado-local-sqlcipher)
- [10. Benchmarks de Resolución de Conflictos (CRDTs)](#10-benchmarks-de-resolución-de-conflictos-crdts)
- [11. Benchmarks de Base de Datos](#11-benchmarks-de-base-de-datos)
- [12. Benchmarks de Cache (Redis)](#12-benchmarks-de-cache-redis)
- [13. Benchmarks de Event Streaming (Kafka)](#13-benchmarks-de-event-streaming-kafka)
- [14. Benchmarks de Integraciones Externas](#14-benchmarks-de-integraciones-externas)
- [15. Benchmarks Criptográficos (PQC + LTV + ZKP)](#15-benchmarks-criptográficos-pqc--ltv--zkp)
- [16. Pruebas de Carga (Load Testing)](#16-pruebas-de-carga-load-testing)
- [17. Pruebas de Estrés (Stress Testing)](#17-pruebas-de-estrés-stress-testing)
- [18. Pruebas de Spike (Spike Testing)](#18-pruebas-de-spike-spike-testing)
- [19. Pruebas de Resistencia (Endurance Testing)](#19-pruebas-de-resistencia-endurance-testing)
- [20. Benchmarks de Performance Móvil](#20-benchmarks-de-performance-móvil)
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

Este **UC-Specific Performance Benchmarks** define los **targets de performance medibles** y las **estrategias de testing** para el caso de uso **UMA-02: Registrar Equino No Identificado (NN)**. Establece benchmarks específicos para cada componente, operación y escenario de carga, asegurando que el sistema cumpla con los SLAs definidos en `09_NFR_and_Performance_Targets.md` y proporcionando una base cuantitativa para la optimización continua.

**Diferencias clave con UMA-01:**

UMA-02 introduce componentes de performance críticos que no existen en UMA-01:

1. **Offline-first (KIDŌ Engine)**: Operación completa sin conectividad con sync diferido
2. **Procesamiento de imagen**: EXIF sanitization obligatoria en cada foto
3. **Geocoding inverso**: Conversión de coordenadas GPS a ciudad/región/país
4. **SQLCipher encryption**: Cifrado AES-256 de datos locales en dispositivo
5. **CRDTs merge**: Resolución de conflictos durante sync offline→online
6. **ZKP proofs**: Criptografía de zero-knowledge para anonimato de denunciantes
7. **Legal Hold triggers**: Activación automática con overhead de BD
8. **4 alertas escalonadas**: Scheduling de múltiples alertas por registro
9. **Mobile-first**: Performance en dispositivos con recursos limitados
10. **Foto obligatoria**: Upload de archivos binarios grandes (hasta 10MB)

### 1.2. Propósito

1. **Definir benchmarks cuantitativos** para cada componente y operación del UC02
2. **Establecer metodologías de testing** reproducibles y automatizables
3. **Identificar bottlenecks** potenciales específicos de UC02 (EXIF, GPS, offline, ZKP)
8. **Validar SLAs** con pruebas de carga, estrés, spike y endurance
9. **Optimizar performance** con técnicas específicas (caching, batching, async, compression)
10. **Monitorear en producción** con métricas y alertas proactivas
11. **Documentar decisiones arquitectónicas** que impactan performance (ADRs)
12. **Gestionar riesgos** de performance con planes de contingencia
13. **Garantizar UX móvil** con métricas RAIL (Response, Animation, Idle, Load)

### 1.3. Alcance

Este documento cubre:

- ✅ **Benchmarks por componente** (API, Services, DB, Cache, Queue, External, KIDŌ, SQLCipher, CRDTs)
- ✅ **Benchmarks por operación** (CRUD, validation, crypto, integration, image processing, geocoding)
- ✅ **Benchmarks específicos de offline-first** (sync, conflict resolution, local storage)
- ✅ **Benchmarks de procesamiento de imagen** (EXIF sanitization, compression, upload)
- ✅ **Benchmarks de geocoding** (location generalization, caching, fallback)
- ✅ **Benchmarks de cifrado local** (SQLCipher encryption/decryption)
- ✅ **Benchmarks de CRDTs** (merge, conflict detection, signature verification)
- ✅ **4 tipos de pruebas** (Load, Stress, Spike, Endurance)
- ✅ **Benchmarks específicos** para PostgreSQL, Redis, Kafka
- ✅ **Benchmarks criptográficos** para PQC (ML-DSA-65, Ed25519, SHA-512, ZKP)
- ✅ **Benchmarks de integraciones** externas (SENASA, Stud Books, SHUGO, KIZUSHI, HOUSHI, RESCUE)
- ✅ **Benchmarks de performance móvil** (RAIL model, battery impact, memory usage)
- ✅ **Estrategias de optimización** con impacto cuantificado
- ✅ **Monitoreo y alertas** con thresholds específicos
- ✅ **12 ADRs de performance** con justificación técnica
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
| `07_Sequence_Diagram.md` | **Mide**: timings de cada mensaje |
| `08_Final_Class_Design.md` | **Optimiza**: implementación de clases |
| `10_UC_Specific_Data_Model.md` | **Benchmarks**: queries, índices, SQLCipher |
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
| **PB10** | **Resource Usage** | CPU, memory, I/O, network, battery | System metrics durante tests |
| **PB11** | **Mobile-Aware** | Benchmarks específicos para dispositivos móviles | RAIL model, battery impact |
| **PB12** | **Offline-Capable** | Tests de performance en modo offline | KIDŌ Engine benchmarks |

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
| **Android Profiler** | Performance móvil Android | Nativo, CPU/memory/network/battery | Solo Android |
| **Instruments (Xcode)** | Performance móvil iOS | Nativo, detallado, time profiler | Solo iOS |
| **Lighthouse Mobile** | Performance web móvil | Google, accesibilidad, SEO | Solo web |
| **WebPageTest** | Performance web | Multi-location, multi-device | Complejo de configurar |
| **SQLCipher Benchmark** | Performance de cifrado local | Nativo, específico | Solo SQLCipher |
| **CRDTs Benchmark Suite** | Performance de CRDTs | Yjs/Automerge native | Solo CRDTs |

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
| **Mobile Devices (Android)** | 10x Samsung Galaxy S21 (mid-range) | Representative devices |
| **Mobile Devices (iOS)** | 10x iPhone 12 (mid-range) | Representative devices |
| **Network** | 10 Gbps entre componentes | No network bottleneck |
| **Mobile Network** | 4G/LTE + 3G + 2G emulation | Real-world conditions |
| **Region** | us-east-1 (primary) + eu-west-1 (secondary) | Multi-region |

**Configuración de software:**

| Software | Versión | Configuración |
|----------|---------|---------------|
| **Node.js** | 20.x | Cluster mode, 4 workers per instance |
| **PostgreSQL** | 15.4 | max_connections=200, shared_buffers=16GB, work_mem=256MB |
| **Redis** | 7.2 | maxmemory=12GB, maxmemory-policy=allkeys-lru |
| **Kafka** | 3.5.1 | 3 brokers, replication_factor=3, min.insync.replicas=2 |
| **k6** | 0.47.0 | Distributed mode, 5 instances |
| **SQLCipher** | 4.5.5 | AES-256-CBC, PBKDF2-HMAC-SHA512, 256k iterations |
| **Yjs (CRDTs)** | 13.6.x | Default configuration |
| **Android OS** | 12+ | Performance mode enabled |
| **iOS** | 15+ | Low Power Mode disabled |

---

## 3. Arquitectura de Referencia para Benchmarks

### 3.1. Diagrama de Arquitectura de Performance

```plantuml
@startuml UC02_Performance_Architecture
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Arquitectura de Referencia para Benchmarks — UC02 (疾風)

package "📱 Mobile Devices (10x Android + 10x iOS)" {
    rectangle "Mobile App\n(KIDŌ Offline)" as MobileApp
    rectangle "SQLCipher\n(Local Storage)" as SQLCipher
    rectangle "CRDTs Engine" as CRDTs
    rectangle "Camera API" as Camera
    rectangle "GPS API" as GPS
    rectangle "Biometric Auth" as Bio
}

package "🌐 Network Layer" {
    rectangle "4G/LTE/3G/2G\n(Network Emulation)" as Network
    rectangle "CDN\n(Photo upload)" as CDN
}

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
    rectangle "EXIF Sanitizer\n(Image Processing)" as EXIF
    rectangle "Location Generalizer\n(Geocoding)" as LocGen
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
    rectangle "S3 WORM\n(Photos)" as S3
}

package "🔗 External Services" {
    rectangle "SENASA API" as SENASA
    rectangle "Stud Book API" as StudBook
    rectangle "HOUSHI API" as HOUSHI
    rectangle "RESCUE API" as RESCUE
    rectangle "Geocoding API\n(Google/OSM)" as Geocoding
    rectangle "ML Service" as ML
}

MobileApp --> Network : "HTTPS + mTLS"
Network --> Gateway : "Load balanced"
Gateway --> UMA1 : "gRPC"
Gateway --> UMA2 : "gRPC"
Gateway --> UMA3 : "gRPC"

UMA1 --> EXIF : "Sanitize photo"
UMA1 --> LocGen : "Generalize location"
UMA1 --> SHUGO : "AuthN/AuthZ"
UMA1 --> RedisAuth : "Token cache"
UMA1 --> PGPrimary : "Write operations"
UMA1 --> PGReplica : "Read operations"
UMA1 --> RedisCache : "Data cache"
UMA1 --> Kafka : "Publish events"
UMA1 --> SENASA : "Verify location"
UMA1 --> StudBook : "Verify UELN"
UMA1 --> HOUSHI : "Link denuncia"
UMA1 --> RESCUE : "Emergency ticket"
UMA1 --> Geocoding : "Reverse geocode"
UMA1 --> ML : "Duplicate detection"

EXIF --> S3 : "Store sanitized photo"
LocGen --> Geocoding : "API call"

Kafka --> KIZUSHI : "Seal events"
KIZUSHI --> S3 : "Store LTV archives"

LG1 --> Gateway : "2000 req/s"
LG2 --> Gateway : "2000 req/s"
LG3 --> Gateway : "2000 req/s"
LG4 --> Gateway : "2000 req/s"
LG5 --> Gateway : "2000 req/s"

note right of EXIF
  **EXIF Sanitizer:**
  - sharp library
  - Web Worker (async)
  - ~100-300ms per photo
end note

note right of LocGen
  **Location Generalizer:**
  - Google Maps API
  - Cache hit: <50ms
  - Cache miss: 200-2000ms
end note

note right of SQLCipher
  **SQLCipher:**
  - AES-256-CBC
  - PBKDF2 256k iter
  - ~10-20% overhead
end note

note right of CRDTs
  **CRDTs:**
  - Yjs/Automerge
  - Merge: <50ms
  - Conflict: <200ms
end note

@enduml
```

### 3.2. Flujos de Datos Críticos para Performance

| Flujo | Componentes Involucrados | Latencia Target | Bottleneck Potencial |
|-------|--------------------------|-----------------|----------------------|
| **F01: Registro completo online** | Gateway → UMA → EXIF → LocGen → SHUGO → PG → Kafka → KIZUSHI | < 1500ms p95 | EXIF sanitization, Geocoding |
| **F02: Registro offline (KIDŌ)** | MobileApp → SQLCipher → CRDTs → Sync Queue | < 500ms local | SQLCipher encryption |
| **F03: Sync offline→online** | KIDŌ → CRDTs → UMA → PG → KIZUSHI | < 2000ms por sync | CRDT merge, network latency |
| **F04: Foto upload + EXIF** | Camera → MobileApp → API → EXIF → S3 | < 3000ms total | Photo size, EXIF processing |
| **F05: Geocoding inverso** | GPS → LocGen → Geocoding API → Cache | < 2000ms p95 | External API latency |
| **F06: ZKP para denunciante** | DenunciaLinker → ZKP Library → HOUSHI | < 5000ms p95 | ZKP proof generation |
| **F07: Generación de DID provisional** | UMA → KIZUSHI (resolver) | < 150ms p95 | DID Document creation |
| **F08: Persistencia ACID** | UMA → PG (transaction) | < 50ms p95 | Database write latency |
| **F09: Publicación de eventos** | UMA → Kafka | < 20ms p95 | Kafka producer latency |
| **F10: Sellado criptográfico** | UMA → KIZUSHI → S3 | < 500ms p95 | PQC signing + WORM storage |
| **F11: Programación de 4 alertas** | UMA → NOTIFY (batch) | < 200ms p95 | Scheduler latency |
| **F12: Legal Hold trigger** | DenunciaLinker → PG trigger | < 100ms p95 | Database trigger overhead |

---

## 4. Benchmarks por Componente

### 4.1. API Gateway (Kong + WAF)

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Request routing** | < 10ms | 5ms | 8ms | 10ms | 10,000 req/s | < 0.01% |
| **Rate limiting check** | < 5ms | 2ms | 4ms | 5ms | 10,000 req/s | < 0.01% |
| **WAF rule evaluation** | < 15ms | 8ms | 12ms | 15ms | 8,000 req/s | < 0.01% |
| **JWT validation** | < 20ms | 10ms | 18ms | 20ms | 5,000 req/s | < 0.01% |
| **Photo upload handling** | < 100ms | 50ms | 80ms | 100ms | 1,000 req/s | < 0.01% |
| **Total gateway latency** | < 50ms | 25ms | 42ms | 50ms | 5,000 req/s | < 0.01% |

**Configuración óptima:**

```yaml
# kong.yml - UC02 specific
services:
  - name: uma-nn-service
    url: http://uma-cluster:3000
    routes:
      - name: uma-nn-routes
        paths:
          - /v1/equinos/nn
        methods:
          - POST
          - GET
          - PATCH
          - DELETE
    plugins:
      - name: rate-limiting
        config:
          minute: 80  # Más restrictivo que UC01 (100)
          policy: redis
          redis_host: redis-cache
          redis_port: 6379
      - name: request-size-limiting
        config:
          allowed_payload_size: 15  # 15MB para fotos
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
            - X-Idempotency-Key
            - X-Dry-Run
```

### 4.2. UMA Service (Node.js + TypeScript)

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Request handling** | < 800ms | 400ms | 700ms | 800ms | 1,500 req/s | < 0.1% |
| **Business logic execution** | < 500ms | 250ms | 450ms | 500ms | 2,000 req/s | < 0.1% |
| **Validation (input + business rules)** | < 15ms | 8ms | 12ms | 15ms | 8,000 req/s | < 0.01% |
| **Event emission** | < 20ms | 10ms | 18ms | 20ms | 5,000 req/s | < 0.01% |
| **Response serialization** | < 5ms | 2ms | 4ms | 5ms | 20,000 req/s | < 0.01% |

**Optimizaciones aplicadas:**

```typescript
// uma-nn-service.ts - Optimizaciones de performance para UC02
import cluster from 'cluster';
import os from 'os';
import { Worker } from 'worker_threads';

// Cluster mode para multi-core
if (cluster.isPrimary) {
  const numCPUs = os.cpus().length;
  for (let i = 0; i < numCPUs; i++) {
    cluster.fork();
  }
  
  // Worker threads para EXIF processing (CPU-intensive)
  const exifWorkerPool = [];
  for (let i = 0; i < 4; i++) {
    exifWorkerPool.push(new Worker('./exif-sanitizer-worker.js'));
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
  
  // EXIF Sanitizer con worker threads
  const exifSanitizer = new EXIFSanitizer({
    workerPool: exifWorkerPool,
    maxConcurrency: 4,
  });
  
  // Location Generalizer con cache
  const locationGeneralizer = new LocationGeneralizer({
    cache: redis,
    cacheTTL: 86400, // 24 horas
    fallbackToManual: true,
  });
  
  // Middleware de caching
  app.use('/v1/equinos/nn/:id', cacheMiddleware({ ttl: 300 }));
  
  // Gzip compression
  app.use(compression());
  
  // Rate limiting específico para UC02
  app.use('/v1/equinos/nn', rateLimit({
    windowMs: 60 * 1000,
    max: 80,
    message: 'Too many requests',
  }));
  
  // Start server
  app.listen(3000);
}
```

### 4.3. EXIF Sanitizer (Image Processing)

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **EXIF detection** | < 20ms | 10ms | 18ms | 20ms | 5,000 ops/s | < 0.01% |
| **EXIF removal (small photo < 1MB)** | < 100ms | 50ms | 90ms | 100ms | 500 ops/s | < 0.1% |
| **EXIF removal (medium photo 1-5MB)** | < 200ms | 100ms | 180ms | 200ms | 200 ops/s | < 0.1% |
| **EXIF removal (large photo 5-10MB)** | < 300ms | 150ms | 280ms | 300ms | 100 ops/s | < 0.5% |
| **SHA-512 hash calculation** | < 10ms | 5ms | 8ms | 10ms | 10,000 ops/s | < 0.01% |
| **Total EXIF sanitization** | < 300ms | 150ms | 280ms | 300ms | 100 ops/s | < 0.5% |

**Configuración óptima:**

```typescript
// exif-sanitizer.service.ts - Optimizado para performance
import sharp from 'sharp';
import { parentPort } from 'worker_threads';

export class EXIFSanitizer {
  private workerPool: Worker[];
  private maxConcurrency: number;
  
  constructor(options: { workerPool: Worker[], maxConcurrency: number }) {
    this.workerPool = options.workerPool;
    this.maxConcurrency = options.maxConcurrency;
  }
  
  public async sanitize(photo: ImageFile): Promise<Result<SanitizedPhoto, Error>> {
    try {
      // Usar sharp para procesamiento rápido de imágenes
      const image = sharp(photo.buffer);
      
      // Obtener metadata EXIF
      const metadata = await image.metadata();
      const hasEXIF = metadata.exif !== undefined;
      
      if (!hasEXIF) {
        // Sin EXIF, solo calcular hash
        const hash = await this.calculateSHA512(photo.buffer);
        return Result.ok({
          url: photo.url,
          buffer: photo.buffer,
          hash,
          exifSanitizado: true,
          exifRemoved: false,
        });
      }
      
      // Remover EXIF con sharp (muy rápido)
      const sanitizedBuffer = await image
        .rotate() // Auto-rotate based on EXIF orientation
        .withExifRemove() // Remove all EXIF data
        .toBuffer();
      
      const hash = await this.calculateSHA512(sanitizedBuffer);
      
      return Result.ok({
        url: photo.url,
        buffer: sanitizedBuffer,
        hash,
        exifSanitizado: true,
        exifRemoved: true,
        originalSize: photo.buffer.length,
        sanitizedSize: sanitizedBuffer.length,
      });
    } catch (error) {
      return Result.fail(new EXIFSanitizationError(error));
    }
  }
  
  private async calculateSHA512(buffer: Buffer): Promise<string> {
    const hash = crypto.createHash('sha512');
    hash.update(buffer);
    return hash.digest('hex');
  }
}
```

### 4.4. Location Generalizer (Geocoding)

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Cache hit (city/region)** | < 10ms | 5ms | 8ms | 10ms | 10,000 ops/s | < 0.01% |
| **Geocoding API call (Google)** | < 500ms | 200ms | 450ms | 500ms | 100 ops/s | < 1% |
| **Geocoding API call (OSM fallback)** | < 1000ms | 500ms | 900ms | 1000ms | 50 ops/s | < 2% |
| **Manual input validation** | < 5ms | 2ms | 4ms | 5ms | 20,000 ops/s | < 0.01% |
| **Total location generalization** | < 500ms | 200ms | 450ms | 500ms | 100 ops/s | < 1% |

**Estrategia de caching:**

```typescript
// location-generalizer.service.ts - Con cache multi-nivel
export class LocationGeneralizer {
  private redisCache: Redis;
  private localCache: Map<string, { result: UbicacionGeneralizada; expiresAt: number }>;
  private googleMapsClient: GoogleMapsClient;
  private osmClient: OSMClient;
  
  private static readonly LOCAL_CACHE_TTL = 3600 * 1000; // 1 hora
  private static readonly REDIS_CACHE_TTL = 86400 * 1000; // 24 horas
  
  public async generalize(coords: CoordenadasGPS): Promise<Result<UbicacionGeneralizada, Error>> {
    const cacheKey = `loc:${coords.latitud.toFixed(2)}:${coords.longitud.toFixed(2)}`;
    
    // Level 1: Local cache
    const localCached = this.localCache.get(cacheKey);
    if (localCached && localCached.expiresAt > Date.now()) {
      return Result.ok(localCached.result);
    }
    
    // Level 2: Redis cache
    const redisCached = await this.redisCache.get(cacheKey);
    if (redisCached) {
      const result = JSON.parse(redisCached);
      this.localCache.set(cacheKey, {
        result,
        expiresAt: Date.now() + LocationGeneralizer.LOCAL_CACHE_TTL,
      });
      return Result.ok(result);
    }
    
    // Level 3: Google Maps API (primary)
    try {
      const result = await this.googleMapsClient.reverseGeocode(coords);
      const ubicacion = this.convertToUbicacionGeneralizada(result);
      
      // Populate caches
      await this.redisCache.set(cacheKey, JSON.stringify(ubicacion), 'EX', 
        LocationGeneralizer.REDIS_CACHE_TTL / 1000);
      this.localCache.set(cacheKey, {
        result: ubicacion,
        expiresAt: Date.now() + LocationGeneralizer.LOCAL_CACHE_TTL,
      });
      
      return Result.ok(ubicacion);
    } catch (googleError) {
      // Level 4: OSM fallback
      try {
        const result = await this.osmClient.reverseGeocode(coords);
        const ubicacion = this.convertToUbicacionGeneralizada(result);
        
        await this.redisCache.set(cacheKey, JSON.stringify(ubicacion), 'EX',
          LocationGeneralizer.REDIS_CACHE_TTL / 1000);
        
        return Result.ok(ubicacion);
      } catch (osmError) {
        // Level 5: Manual input required
        return Result.fail(new GeocodingFailedError('Both APIs failed, manual input required'));
      }
    }
  }
}
```

### 4.5. SHUGO IAM (Authentication + Authorization)

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Token introspection** | < 10ms | 5ms | 8ms | 10ms | 10,000 req/s | < 0.01% |
| **Policy evaluation (OPA)** | < 30ms | 15ms | 25ms | 30ms | 3,000 req/s | < 0.01% |
| **ReBAC check (KIZUNA)** | < 50ms | 25ms | 45ms | 50ms | 2,000 req/s | < 0.01% |
| **Device attestation** | < 100ms | 50ms | 90ms | 100ms | 1,000 req/s | < 0.1% |
| **Total auth latency** | < 50ms | 25ms | 42ms | 50ms | 2,000 req/s | < 0.01% |

### 4.6. PostgreSQL (Primary + Replica)

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Simple SELECT (by PK)** | < 5ms | 2ms | 4ms | 5ms | 5,000 qps | < 0.01% |
| **Complex SELECT (joins + filters)** | < 50ms | 20ms | 40ms | 50ms | 1,000 qps | < 0.01% |
| **INSERT (single row)** | < 10ms | 5ms | 8ms | 10ms | 2,000 qps | < 0.01% |
| **INSERT (batch, 10 rows)** | < 20ms | 10ms | 18ms | 20ms | 500 qps | < 0.01% |
| **INSERT (equino_nn + 5 fotos + ubicación + equipo)** | < 50ms | 25ms | 45ms | 50ms | 200 qps | < 0.01% |
| **UPDATE (single row)** | < 10ms | 5ms | 8ms | 10ms | 2,000 qps | < 0.01% |
| **Transaction (ACID, 4 tables)** | < 80ms | 40ms | 70ms | 80ms | 300 tps | < 0.01% |
| **Uniqueness check (indexed)** | < 5ms | 2ms | 4ms | 5ms | 5,000 qps | < 0.01% |
| **Legal Hold trigger** | < 20ms | 10ms | 18ms | 20ms | 1,000 tps | < 0.01% |
| **Alert scheduling (4 alerts)** | < 30ms | 15ms | 28ms | 30ms | 500 tps | < 0.01% |

**Configuración óptima de PostgreSQL:**

```postgresql
# postgresql.conf - Optimizaciones de performance para UC02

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

# Logging
log_min_duration_statement = 100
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

# Legal Hold trigger optimization
session_replication_role = 'origin'
```

**Índices críticos para UC02:**

```sql
-- Índices para queries frecuentes en UC02

-- Búsqueda por DID provisional (único)
CREATE UNIQUE INDEX idx_equinos_nn_did_provisional ON uma.equinos_nn(did_provisional);

-- Búsqueda por código de caso (único)
CREATE UNIQUE INDEX idx_equinos_nn_codigo_caso ON uma.equinos_nn(codigo_caso);

-- Búsqueda por tenant + estado (filtro común)
CREATE INDEX idx_equinos_nn_tenant_estado ON uma.equinos_nn(tenant_id, estado_vital);

-- Búsqueda por condición (para alertas de emergencia)
CREATE INDEX idx_equinos_nn_condicion ON uma.equinos_nn(condicion);

-- Búsqueda por Legal Hold activo
CREATE INDEX idx_equinos_nn_legal_hold ON uma.equinos_nn(legal_hold_activo);

-- Búsqueda por deadline (para alertas de regularización)
CREATE INDEX idx_equinos_nn_deadline ON uma.equinos_nn((deadline_regularizacion->>'fechaDeadline'));

-- Búsqueda por sync status (para KIDŌ)
CREATE INDEX idx_equinos_nn_offline_sync ON uma.equinos_nn((offline_sync_status->>'status')) 
    WHERE (offline_sync_status->>'status') = 'Pending';

-- Búsqueda por foto (hash para deduplicación)
CREATE INDEX idx_fotos_reseña_hash_sha512 ON uma.fotos_reseña(hash_sha512);

-- Búsqueda por ubicación (para queries geográficas)
CREATE INDEX idx_ubicaciones_nn_ciudad ON uma.ubicaciones_nn(ciudad);
CREATE INDEX idx_ubicaciones_nn_region ON uma.ubicaciones_nn(region);

-- Búsqueda por denuncia (número único)
CREATE UNIQUE INDEX idx_denuncias_asociadas_numero ON uma.denuncias_asociadas(numero_denuncia);

-- Búsqueda por alertas (fecha programada)
CREATE INDEX idx_alertas_regularizacion_fecha_programada ON uma.alertas_regularizacion(fecha_programada);
CREATE INDEX idx_alertas_regularizacion_enviada ON uma.alertas_regularizacion(enviada);

-- Índice GIN para JSONB metadata
CREATE INDEX idx_equinos_nn_descripcion_fisica ON uma.equinos_nn USING GIN (descripcion_fisica);
CREATE INDEX idx_equinos_nn_deadline_json ON uma.equinos_nn USING GIN (deadline_regularizacion);
CREATE INDEX idx_equinos_nn_sync_status_json ON uma.equinos_nn USING GIN (offline_sync_status);

-- Índice compuesto para queries de listado
CREATE INDEX idx_equinos_nn_tenant_created ON uma.equinos_nn(tenant_id, created_at DESC);

-- Índice para fotos por equino
CREATE INDEX idx_fotos_reseña_equino_nn_id ON uma.fotos_reseña(equino_nn_id);
CREATE INDEX idx_fotos_reseña_es_principal ON uma.fotos_reseña(es_principal);

-- Índice para miembros de equipo
CREATE INDEX idx_miembros_equipo_equipo_rescate_id ON uma.miembros_equipo(equipo_rescate_id);
CREATE INDEX idx_miembros_equipo_actor_did ON uma.miembros_equipo(actor_did);
```

### 4.7. Redis Cache

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **GET (simple key)** | < 1ms | 0.5ms | 0.8ms | 1ms | 50,000 ops/s | < 0.01% |
| **SET (simple key)** | < 1ms | 0.5ms | 0.8ms | 1ms | 50,000 ops/s | < 0.01% |
| **GET (JSON, 5KB)** | < 2ms | 1ms | 1.5ms | 2ms | 30,000 ops/s | < 0.01% |
| **SET (JSON, 5KB)** | < 2ms | 1ms | 1.5ms | 2ms | 30,000 ops/s | < 0.01% |
| **DEL (simple key)** | < 1ms | 0.5ms | 0.8ms | 1ms | 50,000 ops/s | < 0.01% |
| **TTL check** | < 1ms | 0.5ms | 0.8ms | 1ms | 50,000 ops/s | < 0.01% |
| **Sorted Set operations** | < 2ms | 1ms | 1.5ms | 2ms | 20,000 ops/s | < 0.01% |
| **Hash operations** | < 2ms | 1ms | 1.5ms | 2ms | 20,000 ops/s | < 0.01% |

**Estrategia de caching para UC02:**

```typescript
// cache-strategy-uc02.ts - Estrategia de caching multi-nivel específica para UC02
class CacheStrategyUC02 {
  private redis: Redis;
  private localCache: Map<string, { value: any; expiresAt: number }>;
  
  private static readonly LOCAL_CACHE_TTL = 60 * 1000; // 1 minuto
  private static readonly REDIS_CACHE_TTL = 5 * 60 * 1000; // 5 minutos
  
  // Cache específico para geocoding (24 horas)
  private static readonly GEOCODING_CACHE_TTL = 24 * 60 * 60 * 1000;
  
  // Cache específico para EXIF sanitization results (1 hora)
  private static readonly EXIF_CACHE_TTL = 60 * 60 * 1000;
  
  public async getEquinoNN(equinoNNId: string): Promise<EquinoNN | null> {
    // Level 1: Local cache
    const localCached = this.localCache.get(`equino_nn:${equinoNNId}`);
    if (localCached && localCached.expiresAt > Date.now()) {
      return localCached.value;
    }
    
    // Level 2: Redis cache
    const redisCached = await this.redis.get(`equino_nn:${equinoNNId}`);
    if (redisCached) {
      const equinoNN = JSON.parse(redisCached);
      
      // Populate local cache
      this.localCache.set(`equino_nn:${equinoNNId}`, {
        value: equinoNN,
        expiresAt: Date.now() + CacheStrategyUC02.LOCAL_CACHE_TTL,
      });
      
      return equinoNN;
    }
    
    // Cache miss - fetch from database
    const equinoNN = await equinoNNRepository.findById(equinoNNId);
    if (equinoNN) {
      // Populate both caches
      await this.redis.set(
        `equino_nn:${equinoNNId}`,
        JSON.stringify(equinoNN),
        'EX',
        CacheStrategyUC02.REDIS_CACHE_TTL / 1000,
      );
      
      this.localCache.set(`equino_nn:${equinoNNId}`, {
        value: equinoNN,
        expiresAt: Date.now() + CacheStrategyUC02.LOCAL_CACHE_TTL,
      });
    }
    
    return equinoNN;
  }
  
  public async getGeocodingResult(coordsHash: string): Promise<UbicacionGeneralizada | null> {
    // Geocoding results have longer TTL (24 hours)
    const cached = await this.redis.get(`geocoding:${coordsHash}`);
    if (cached) {
      return JSON.parse(cached);
    }
    return null;
  }
  
  public async getEXIFResult(photoHash: string): Promise<boolean | null> {
    // EXIF sanitization results cached for 1 hour
    const cached = await this.redis.get(`exif:${photoHash}`);
    if (cached !== null) {
      return cached === 'true';
    }
    return null;
  }
  
  public async invalidateEquinoNN(equinoNNId: string): Promise<void> {
    // Invalidate all related caches
    await Promise.all([
      this.redis.del(`equino_nn:${equinoNNId}`),
      this.redis.del(`equino_nn:did:${equinoNNId}`),
      this.redis.del(`equino_nn:codigo:${equinoNNId}`),
      this.redis.del(`equino_nn:tenant:${equinoNNId}`),
    ]);
    
    this.localCache.delete(`equino_nn:${equinoNNId}`);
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
# kafka-producer-config.yml - UC02 specific
bootstrap.servers: kafka-1:9092,kafka-2:9092,kafka-3:9092
acks: all
retries: 3
batch.size: 16384
linger.ms: 10
buffer.memory: 33554432
compression.type: lz4
max.in.flight.requests.per.connection: 5
enable.idempotence: true

# kafka-consumer-config.yml - UC02 specific
bootstrap.servers: kafka-1:9092,kafka-2:9092,kafka-3:9092
group.id: uma-nn-consumers
auto.offset.reset: earliest
enable.auto.commit: false
max.poll.records: 500
fetch.min.bytes: 1024
fetch.max.wait.ms: 500

# Topics específicos de UC02
topics:
  - name: uma.equinos.nn
    partitions: 12
    replication_factor: 3
    retention_ms: 604800000  # 7 días
  - name: uma.alertas.regularizacion
    partitions: 6
    replication_factor: 3
    retention_ms: 2592000000  # 30 días
  - name: uma.sync.offline
    partitions: 6
    replication_factor: 3
    retention_ms: 86400000  # 1 día
```

### 4.9. KIZUSHI (PQC + LTV Sealing)

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **SHA-512 hash calculation** | < 5ms | 2ms | 4ms | 5ms | 10,000 ops/s | < 0.01% |
| **Ed25519 signature** | < 5ms | 2ms | 4ms | 5ms | 10,000 ops/s | < 0.01% |
| **ML-DSA-65 signature** | < 100ms | 50ms | 90ms | 100ms | 1,000 ops/s | < 0.01% |
| **TSA timestamp request** | < 50ms | 25ms | 45ms | 50ms | 2,000 ops/s | < 0.01% |
| **LTV Archive creation** | < 100ms | 50ms | 90ms | 100ms | 1,000 ops/s | < 0.01% |
| **S3 WORM storage** | < 200ms | 100ms | 180ms | 200ms | 500 ops/s | < 0.01% |
| **Total sealing latency** | < 500ms | 250ms | 450ms | 500ms | 500 ops/s | < 0.01% |

### 4.10. HOUSHI (Denuncias + Legal Hold)

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Denuncia validation** | < 1000ms | 500ms | 900ms | 1000ms | 100 ops/s | < 1% |
| **ZKP proof generation** | < 3000ms | 1500ms | 2800ms | 3000ms | 10 ops/s | < 1% |
| **ZKP proof verification** | < 500ms | 250ms | 450ms | 500ms | 50 ops/s | < 1% |
| **Legal Hold activation** | < 100ms | 50ms | 90ms | 100ms | 200 ops/s | < 0.1% |
| **Total denuncia linking** | < 2000ms | 1000ms | 1800ms | 2000ms | 50 ops/s | < 1% |

### 4.11. RESCUE (Emergency Tickets)

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Emergency ticket creation** | < 200ms | 100ms | 180ms | 200ms | 100 ops/s | < 0.1% |
| **Critical alert notification** | < 500ms | 250ms | 450ms | 500ms | 50 ops/s | < 0.5% |
| **Total emergency flow** | < 500ms | 250ms | 450ms | 500ms | 50 ops/s | < 0.5% |

---

## 5. Benchmarks por Operación

### 5.1. Operación: POST /v1/equinos/nn (Registro Completo Online)

**Descripción:** Registro completo de equino NN con foto, ubicación generalizada, equipo de rescate, y opcionalmente denuncia.

| Escenario | p50 | p95 | p99 | Throughput | Error Rate |
|-----------|-----|-----|-----|------------|------------|
| **Happy path (sin denuncia)** | 800ms | 1400ms | 2000ms | 80 req/s | < 0.1% |
| **Con denuncia (ZKP)** | 3500ms | 5000ms | 7000ms | 10 req/s | < 0.5% |
| **Con condición crítica** | 900ms | 1500ms | 2100ms | 70 req/s | < 0.5% |
| **Con foto grande (10MB)** | 1500ms | 2500ms | 3500ms | 40 req/s | < 1% |
| **Con geocoding cache miss** | 1200ms | 2000ms | 2800ms | 60 req/s | < 0.5% |
| **Con KIZUSHI fallback (buffer)** | 1000ms | 1600ms | 2200ms | 75 req/s | < 1% |
| **Con idempotency key (cache hit)** | 100ms | 200ms | 300ms | 400 req/s | < 0.01% |
| **Con dry-run mode** | 400ms | 700ms | 1000ms | 150 req/s | < 0.01% |

**Breakdown de latencia (Happy Path sin denuncia):**

| Fase | Duración p50 | Duración p95 | % del Total |
|------|--------------|--------------|-------------|
| **Autenticación (SHUGO)** | 25ms | 42ms | 3.1% |
| **Autorización (SHUGO)** | 25ms | 42ms | 3.1% |
| **Captura de foto (cliente)** | 300ms | 450ms | 37.5% |
| **EXIF sanitization** | 100ms | 200ms | 12.5% |
| **Location generalization** | 50ms | 200ms | 6.3% |
| **Validación de descripción** | 5ms | 10ms | 0.6% |
| **Validación de equipo** | 50ms | 90ms | 6.3% |
| **Validación de condición** | 2ms | 5ms | 0.3% |
| **Generación de DID provisional** | 100ms | 130ms | 12.5% |
| **Generación de código caso** | 5ms | 10ms | 0.6% |
| **Cálculo de deadline + alertas** | 30ms | 50ms | 3.8% |
| **Persistencia (ACID transaction)** | 40ms | 60ms | 5% |
| **Emisión de evento (Kafka)** | 10ms | 15ms | 1.3% |
| **Sellado criptográfico (KIZUSHI)** | 200ms | 400ms | 25% |
| **Programación de alertas** | 100ms | 150ms | 12.5% |
| **Construcción de response** | 5ms | 10ms | 0.6% |
| **Notificaciones (async)** | 200ms | 400ms | (no bloquea) |
| **TOTAL** | **800ms** | **1400ms** | **100%** |

### 5.2. Operación: GET /v1/equinos/nn/{id} (Consulta de Perfil)

| Escenario | p50 | p95 | p99 | Throughput | Error Rate |
|-----------|-----|-----|-----|------------|------------|
| **Cache hit (Redis)** | 5ms | 10ms | 15ms | 5,000 req/s | < 0.01% |
| **Cache miss (DB query)** | 20ms | 40ms | 60ms | 2,000 req/s | < 0.01% |
| **Con fotos (5 fotos)** | 30ms | 60ms | 90ms | 1,500 req/s | < 0.01% |
| **Con denuncia (Legal Hold)** | 25ms | 50ms | 75ms | 1,800 req/s | < 0.01% |
| **Perfil público (sanitizado)** | 10ms | 20ms | 30ms | 3,000 req/s | < 0.01% |
| **Vista de auditoría** | 35ms | 70ms | 100ms | 1,200 req/s | < 0.01% |

### 5.3. Operación: PATCH /v1/equinos/nn/{id}/regularizar (Regularización)

| Escenario | p50 | p95 | p99 | Throughput | Error Rate |
|-----------|-----|-----|-----|------------|------------|
| **Regularización válida** | 200ms | 400ms | 600ms | 150 req/s | < 0.1% |
| **Regularización con DID migration** | 300ms | 600ms | 900ms | 100 req/s | < 0.5% |
| **Regularización inválida (rechazada)** | 50ms | 100ms | 150ms | 500 req/s | < 0.01% |
| **Con Legal Hold activo** | 250ms | 500ms | 750ms | 120 req/s | < 0.1% |

### 5.4. Operación: POST /v1/equinos/nn/{id}/denuncia (Vinculación de Denuncia)

| Escenario | p50 | p95 | p99 | Throughput | Error Rate |
|-----------|-----|-----|-----|------------|------------|
| **Denuncia válida sin ZKP** | 1000ms | 1800ms | 2000ms | 50 req/s | < 1% |
| **Denuncia válida con ZKP** | 3500ms | 5000ms | 7000ms | 10 req/s | < 1% |
| **Denuncia inválida** | 500ms | 1000ms | 1500ms | 100 req/s | < 2% |
| **Legal Hold activation** | 100ms | 200ms | 300ms | 200 req/s | < 0.1% |

---

## 6. Benchmarks de Offline-First (KIDŌ Engine)

### 6.1. Operaciones Locales (SQLCipher)

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **SQLCipher DB open** | < 100ms | 50ms | 90ms | 100ms | 100 ops/s | < 0.1% |
| **SQLCipher INSERT (single row)** | < 20ms | 10ms | 18ms | 20ms | 1,000 ops/s | < 0.1% |
| **SQLCipher INSERT (batch, 5 rows)** | < 50ms | 25ms | 45ms | 50ms | 500 ops/s | < 0.1% |
| **SQLCipher SELECT (by PK)** | < 10ms | 5ms | 9ms | 10ms | 2,000 ops/s | < 0.1% |
| **SQLCipher UPDATE (single row)** | < 15ms | 8ms | 13ms | 15ms | 1,500 ops/s | < 0.1% |
| **SQLCipher DELETE (soft)** | < 10ms | 5ms | 9ms | 10ms | 2,000 ops/s | < 0.1% |
| **Encryption overhead vs SQLite** | < 20% | 10% | 18% | 20% | — | — |

### 6.2. Operaciones CRDTs (Conflict Resolution)

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **CRDT merge (simple)** | < 50ms | 25ms | 45ms | 50ms | 500 ops/s | < 0.1% |
| **CRDT merge (complex, 5 conflicts)** | < 200ms | 100ms | 180ms | 200ms | 100 ops/s | < 1% |
| **CRDT signature verification** | < 30ms | 15ms | 28ms | 30ms | 800 ops/s | < 0.1% |
| **CRDT operation creation** | < 10ms | 5ms | 9ms | 10ms | 2,000 ops/s | < 0.1% |
| **CRDT operation signing** | < 20ms | 10ms | 18ms | 20ms | 1,000 ops/s | < 0.1% |

### 6.3. Sync Operations (Offline → Online)

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Connectivity detection** | < 100ms | 50ms | 90ms | 100ms | 1,000 ops/s | < 0.1% |
| **Sync queue processing (1 item)** | < 500ms | 250ms | 450ms | 500ms | 100 ops/s | < 1% |
| **Sync queue processing (10 items)** | < 2000ms | 1000ms | 1800ms | 2000ms | 30 ops/s | < 1% |
| **Sync queue processing (100 items)** | < 10000ms | 5000ms | 9000ms | 10000ms | 10 ops/s | < 2% |
| **Conflict resolution (auto)** | < 200ms | 100ms | 180ms | 200ms | 200 ops/s | < 1% |
| **Conflict resolution (manual)** | < 5000ms | 2500ms | 4500ms | 5000ms | 10 ops/s | < 5% |
| **Total sync time (1 equino NN)** | < 2000ms | 1000ms | 1800ms | 2000ms | 30 ops/s | < 1% |

### 6.4. Device Attestation

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **SafetyNet attestation (Android)** | < 500ms | 250ms | 450ms | 500ms | 100 ops/s | < 1% |
| **DeviceCheck attestation (iOS)** | < 300ms | 150ms | 280ms | 300ms | 150 ops/s | < 1% |
| **Biometric auth (FaceID)** | < 200ms | 100ms | 180ms | 200ms | 200 ops/s | < 0.5% |
| **Biometric auth (TouchID)** | < 150ms | 80ms | 140ms | 150ms | 250 ops/s | < 0.5% |
| **Total device attestation** | < 500ms | 250ms | 450ms | 500ms | 100 ops/s | < 1% |

### 6.5. Local Storage Management

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Storage availability check** | < 50ms | 25ms | 45ms | 50ms | 500 ops/s | < 0.1% |
| **Photo storage (local, 5MB)** | < 200ms | 100ms | 180ms | 200ms | 200 ops/s | < 0.5% |
| **Photo storage (local, 10MB)** | < 400ms | 200ms | 380ms | 400ms | 100 ops/s | < 0.5% |
| **Storage cleanup (oldest-first)** | < 100ms | 50ms | 90ms | 100ms | 300 ops/s | < 0.1% |
| **Queue size check** | < 10ms | 5ms | 9ms | 10ms | 2,000 ops/s | < 0.01% |
| **Queue eviction (1000 items)** | < 500ms | 250ms | 450ms | 500ms | 100 ops/s | < 0.5% |

---

## 7. Benchmarks de Procesamiento de Imagen (EXIF)

### 7.1. EXIF Detection and Removal

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **EXIF detection** | < 20ms | 10ms | 18ms | 20ms | 5,000 ops/s | < 0.01% |
| **EXIF removal (small < 1MB)** | < 100ms | 50ms | 90ms | 100ms | 500 ops/s | < 0.1% |
| **EXIF removal (medium 1-5MB)** | < 200ms | 100ms | 180ms | 200ms | 200 ops/s | < 0.1% |
| **EXIF removal (large 5-10MB)** | < 300ms | 150ms | 280ms | 300ms | 100 ops/s | < 0.5% |
| **SHA-512 hash calculation** | < 10ms | 5ms | 8ms | 10ms | 10,000 ops/s | < 0.01% |
| **Total EXIF sanitization** | < 300ms | 150ms | 280ms | 300ms | 100 ops/s | < 0.5% |

### 7.2. Photo Upload and Storage

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Photo upload (1MB)** | < 500ms | 250ms | 450ms | 500ms | 200 ops/s | < 0.5% |
| **Photo upload (5MB)** | < 1500ms | 750ms | 1400ms | 1500ms | 100 ops/s | < 1% |
| **Photo upload (10MB)** | < 3000ms | 1500ms | 2800ms | 3000ms | 50 ops/s | < 2% |
| **S3 WORM storage** | < 200ms | 100ms | 180ms | 200ms | 500 ops/s | < 0.1% |
| **Photo compression (optional)** | < 500ms | 250ms | 450ms | 500ms | 200 ops/s | < 0.5% |
| **Total photo processing** | < 3500ms | 1750ms | 3200ms | 3500ms | 50 ops/s | < 2% |

### 7.3. Optimizaciones de EXIF Processing

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Worker threads** | -60% main thread blocking | Node.js worker_threads |
| **Sharp library** | -80% vs ImageMagick | Native bindings |
| **Streaming processing** | -50% memory usage | Stream-based EXIF removal |
| **Cache EXIF results** | -90% redundant processing | Redis cache (1h TTL) |
| **Parallel hash calculation** | -40% total time | Promise.all |
| **Progressive upload** | Better UX | Multipart upload to S3 |

---

## 8. Benchmarks de Geocoding (Location Generalization)

### 8.1. Geocoding Operations

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Cache hit (city/region)** | < 10ms | 5ms | 8ms | 10ms | 10,000 ops/s | < 0.01% |
| **Google Maps API call** | < 500ms | 200ms | 450ms | 500ms | 100 ops/s | < 1% |
| **OSM fallback API call** | < 1000ms | 500ms | 900ms | 1000ms | 50 ops/s | < 2% |
| **Manual input validation** | < 5ms | 2ms | 4ms | 5ms | 20,000 ops/s | < 0.01% |
| **Total location generalization** | < 500ms | 200ms | 450ms | 500ms | 100 ops/s | < 1% |

### 8.2. Geocoding Cache Strategy

| Cache Level | TTL | Hit Rate | Latency |
|-------------|-----|----------|---------|
| **L1: Local (in-memory)** | 1 hora | 60% | < 1ms |
| **L2: Redis** | 24 horas | 85% | < 10ms |
| **L3: Google Maps API** | N/A | 95% | < 500ms |
| **L4: OSM fallback** | N/A | 98% | < 1000ms |
| **L5: Manual input** | N/A | 100% | < 5ms |

### 8.3. Optimizaciones de Geocoding

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Multi-level caching** | -80% API calls | Local + Redis + API |
| **Batch geocoding** | -50% API costs | Group nearby coordinates |
| **Fallback chain** | +99% availability | Google → OSM → Manual |
| **Coordinate rounding** | +95% cache hits | Round to 2 decimals |
| **Pre-warming cache** | -30% cold start | Load common cities |
| **Rate limiting** | Prevent API quota exhaustion | 100 req/min per API key |

---

## 9. Benchmarks de Cifrado Local (SQLCipher)

### 9.1. SQLCipher Operations

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **DB open (with key derivation)** | < 100ms | 50ms | 90ms | 100ms | 100 ops/s | < 0.1% |
| **DB open (cached key)** | < 20ms | 10ms | 18ms | 20ms | 1,000 ops/s | < 0.1% |
| **INSERT (single row, encrypted)** | < 20ms | 10ms | 18ms | 20ms | 1,000 ops/s | < 0.1% |
| **SELECT (by PK, decrypted)** | < 10ms | 5ms | 9ms | 10ms | 2,000 ops/s | < 0.1% |
| **UPDATE (single row)** | < 15ms | 8ms | 13ms | 15ms | 1,500 ops/s | < 0.1% |
| **DELETE (soft)** | < 10ms | 5ms | 9ms | 10ms | 2,000 ops/s | < 0.1% |
| **Encryption overhead vs SQLite** | < 20% | 10% | 18% | 20% | — | — |
| **Key derivation (PBKDF2, 256k iter)** | < 80ms | 40ms | 75ms | 80ms | 100 ops/s | < 0.1% |

### 9.2. SQLCipher Configuration

```typescript
// sqlcipher-config.ts - Configuración óptima para performance
const SQLCIPHER_CONFIG = {
  algorithm: 'aes-256-cbc',
  keyDerivation: 'pbkdf2-hmac-sha512',
  iterations: 256000,
  pageSize: 4096,
  hmacAlgorithm: 'sha512',
  kdfAlgorithm: 'sha512',
  cipherPageSize: 4096,
  autoVACUUM: 'full',
  journalMode: 'wal',
  synchronous: 'normal',
  cacheSize: -2000, // 2MB cache
  tempStore: 'memory',
  mmapSize: 268435456, // 256MB mmap
};
```

### 9.3. Optimizaciones de SQLCipher

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Key caching** | -80% open time | Cache derived key in memory |
| **WAL mode** | -50% write latency | Write-Ahead Logging |
| **Memory-mapped I/O** | -30% read latency | mmapSize = 256MB |
| **Page size optimization** | -20% storage | 4096 bytes pages |
| **Batch operations** | -40% transaction overhead | Multi-row INSERT/UPDATE |
| **Connection pooling** | -30% open/close overhead | Pool of 5 connections |

---

## 10. Benchmarks de Resolución de Conflictos (CRDTs)

### 10.1. CRDT Operations

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **CRDT merge (simple field)** | < 50ms | 25ms | 45ms | 50ms | 500 ops/s | < 0.1% |
| **CRDT merge (complex object)** | < 100ms | 50ms | 90ms | 100ms | 200 ops/s | < 0.5% |
| **CRDT merge (with conflicts)** | < 200ms | 100ms | 180ms | 200ms | 100 ops/s | < 1% |
| **CRDT signature creation** | < 20ms | 10ms | 18ms | 20ms | 1,000 ops/s | < 0.1% |
| **CRDT signature verification** | < 30ms | 15ms | 28ms | 30ms | 800 ops/s | < 0.1% |
| **Vector clock update** | < 5ms | 2ms | 4ms | 5ms | 5,000 ops/s | < 0.01% |
| **Conflict detection** | < 10ms | 5ms | 9ms | 10ms | 2,000 ops/s | < 0.1% |

### 10.2. CRDT Conflict Resolution Strategies

| Strategy | Latency | Data Loss Risk | Use Case |
|----------|---------|----------------|----------|
| **Server wins** | < 50ms | Medium (local changes lost) | DID, CodigoCaso |
| **Local wins** | < 50ms | Medium (server changes lost) | Photos (if not exists) |
| **Last-write wins** | < 50ms | High | Timestamps |
| **Merge (Yjs)** | < 100ms | Low | Text fields |
| **Manual review** | < 5000ms | None | Critical conflicts |

### 10.3. Optimizaciones de CRDTs

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Incremental sync** | -70% data transfer | Only send deltas |
| **Compression** | -60% payload size | LZ4 compression |
| **Batch operations** | -50% round trips | Group CRDT ops |
| **Signature caching** | -40% verification time | Cache verified sigs |
| **Conflict pre-detection** | -30% merge time | Detect before merge |

---

## 11. Benchmarks de Base de Datos

### 11.1. PostgreSQL Benchmarks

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
| **Read-write (transaction, 4 tables)** | 500 tps | 100ms | 150ms | 200ms |
| **Legal Hold trigger** | 300 tps | 150ms | 200ms | 250ms |
| **Alert scheduling (4 alerts)** | 400 tps | 120ms | 180ms | 220ms |

### 11.2. Query Performance Benchmarks

| Query | Plan | Rows | Time (p50) | Time (p95) | Index Used |
|-------|------|------|------------|------------|------------|
| **SELECT * FROM equinos_nn WHERE id = $1** | Index Scan | 1 | 2ms | 4ms | idx_equinos_nn_pkey |
| **SELECT * FROM equinos_nn WHERE did_provisional = $1** | Index Scan | 1 | 2ms | 4ms | idx_equinos_nn_did_provisional |
| **SELECT * FROM equinos_nn WHERE codigo_caso = $1** | Index Scan | 1 | 2ms | 4ms | idx_equinos_nn_codigo_caso |
| **SELECT * FROM equinos_nn WHERE tenant_id = $1 AND estado_vital = $2** | Index Scan | 100 | 10ms | 20ms | idx_equinos_nn_tenant_estado |
| **SELECT * FROM equinos_nn WHERE condicion = 'Critica'** | Index Scan | 10 | 5ms | 10ms | idx_equinos_nn_condicion |
| **SELECT * FROM equinos_nn WHERE legal_hold_activo = true** | Index Scan | 5 | 5ms | 10ms | idx_equinos_nn_legal_hold |
| **SELECT * FROM fotos_reseña WHERE equino_nn_id = $1** | Index Scan | 3 | 5ms | 10ms | idx_fotos_reseña_equino_nn_id |
| **SELECT * FROM alertas_regularizacion WHERE fecha_programada < $1 AND enviada = false** | Index Scan | 50 | 15ms | 30ms | idx_alertas_regularizacion_fecha_programada |

### 11.3. Optimizaciones de Query

**Antes de optimización:**

```sql
-- Query lenta: 800ms
SELECT e.*, f.*, u.*, eq.*, d.*
FROM uma.equinos_nn e
LEFT JOIN uma.fotos_reseña f ON e.id = f.equino_nn_id
LEFT JOIN uma.ubicaciones_nn u ON e.id = u.equino_nn_id
LEFT JOIN uma.equipos_rescate eq ON e.equipo_rescate_id = eq.id
LEFT JOIN uma.denuncias_asociadas d ON e.id = d.equino_nn_id
WHERE e.tenant_id = 'tenant-123'
  AND e.estado_vital = 'NN'
ORDER BY e.created_at DESC
LIMIT 20 OFFSET 0;
```

**Después de optimización:**

```sql
-- Query optimizada: 80ms
-- 1. Agregar índice compuesto
CREATE INDEX idx_equinos_nn_tenant_estado_created 
    ON uma.equinos_nn(tenant_id, estado_vital, created_at DESC);

-- 2. Usar CTE para filtrar primero
WITH active_equinos_nn AS (
    SELECT id, did_provisional, codigo_caso, nombre, descripcion_fisica, 
           condicion, estado_vital, tenant_id, equipo_rescate_id, 
           deadline_regularizacion, offline_sync_status, legal_hold_activo,
           version, created_at, updated_at
    FROM uma.equinos_nn
    WHERE tenant_id = 'tenant-123'
      AND estado_vital = 'NN'
    ORDER BY created_at DESC
    LIMIT 20
),
equino_fotos AS (
    SELECT equino_nn_id, ARRAY_AGG(url) as fotos_urls, COUNT(*) as foto_count
    FROM uma.fotos_reseña
    WHERE es_principal = true
    GROUP BY equino_nn_id
),
equino_ubicacion AS (
    SELECT equino_nn_id, ciudad, region, pais
    FROM uma.ubicaciones_nn
),
equino_equipo AS (
    SELECT id, nombre, activo
    FROM uma.equipos_rescate
),
equino_denuncia AS (
    SELECT equino_nn_id, numero_denuncia, organismo, legal_hold_activado
    FROM uma.denuncias_asociadas
)
SELECT 
    e.*,
    f.fotos_urls,
    f.foto_count,
    u.ciudad, u.region, u.pais,
    eq.nombre as equipo_nombre,
    d.numero_denuncia,
    d.legal_hold_activado
FROM active_equinos_nn e
LEFT JOIN equino_fotos f ON e.id = f.equino_nn_id
LEFT JOIN equino_ubicacion u ON e.id = u.equino_nn_id
LEFT JOIN equino_equipo eq ON e.equipo_rescate_id = eq.id
LEFT JOIN equino_denuncia d ON e.id = d.equino_nn_id
ORDER BY e.created_at DESC;
```

**Mejora:** 800ms → 80ms (10x faster)

---

## 12. Benchmarks de Cache (Redis)

### 12.1. Redis Benchmarks

**Herramienta:** redis-benchmark

**Configuración de prueba:**

```bash
# Benchmark de operaciones básicas
redis-benchmark -h redis-cache -p 6379 -c 100 -n 100000 -t get,set

# Benchmark de operaciones con JSON
redis-benchmark -h redis-cache -p 6379 -c 100 -n 100000 -t get,set -d 5120

# Benchmark de operaciones específicas de UC02
redis-benchmark -h redis-cache -p 6379 -c 100 -n 10000 -t get,set -d 10240
```

**Resultados esperados:**

| Operación | Ops/sec | Latency avg | Latency p95 | Latency p99 |
|-----------|---------|-------------|-------------|-------------|
| **SET (simple key)** | 80,000 ops/s | 1.2ms | 1.8ms | 2.5ms |
| **GET (simple key)** | 90,000 ops/s | 1.0ms | 1.5ms | 2.0ms |
| **SET (5KB JSON)** | 50,000 ops/s | 2.0ms | 3.0ms | 4.0ms |
| **GET (5KB JSON)** | 60,000 ops/s | 1.5ms | 2.5ms | 3.5ms |
| **SET (10KB JSON - EquinoNN)** | 30,000 ops/s | 3.0ms | 5.0ms | 7.0ms |
| **GET (10KB JSON - EquinoNN)** | 40,000 ops/s | 2.5ms | 4.0ms | 6.0ms |
| **DEL (simple key)** | 85,000 ops/s | 1.1ms | 1.7ms | 2.3ms |
| **EXPIRE** | 80,000 ops/s | 1.2ms | 1.8ms | 2.5ms |
| **TTL** | 85,000 ops/s | 1.1ms | 1.7ms | 2.3ms |
| **ZADD (sorted set)** | 70,000 ops/s | 1.5ms | 2.5ms | 3.5ms |
| **ZRANGE (sorted set)** | 75,000 ops/s | 1.3ms | 2.2ms | 3.2ms |
| **HSET (hash)** | 75,000 ops/s | 1.3ms | 2.2ms | 3.2ms |
| **HGETALL (hash)** | 70,000 ops/s | 1.5ms | 2.5ms | 3.5ms |

### 12.2. Cache Hit Rate Benchmarks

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
6. **Geocoding cache:** TTL largo (24h) para coordenadas → ciudad
7. **EXIF cache:** TTL medio (1h) para resultados de sanitización

---

## 13. Benchmarks de Event Streaming (Kafka)

### 13.1. Kafka Producer Benchmarks

**Herramienta:** kafka-producer-perf-test

**Configuración de prueba:**

```bash
# Benchmark de producer
kafka-producer-perf-test \
  --topic uma.equinos.nn \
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

### 13.2. Kafka Consumer Benchmarks

**Herramienta:** kafka-consumer-perf-test

**Resultados esperados:**

| Configuración | Throughput | Latency avg | Consumer Lag |
|---------------|------------|-------------|--------------|
| **1 consumer, 1 partition** | 10,000 msg/s | 50ms | 100 msgs |
| **3 consumers, 3 partitions** | 30,000 msg/s | 30ms | 50 msgs |
| **6 consumers, 6 partitions** | 50,000 msg/s | 20ms | 20 msgs |
| **12 consumers, 12 partitions** | 80,000 msg/s | 15ms | 10 msgs |

### 13.3. End-to-End Latency

| Escenario | Producer → Consumer Latency |
|-----------|----------------------------|
| **Single message, no batching** | 50ms p95 |
| **Batched messages (100 msgs)** | 100ms p95 |
| **With compression (lz4)** | 120ms p95 |
| **With acks=all** | 150ms p95 |
| **Cross-region replication** | 500ms p95 |

### 13.4. Topics Específicos de UC02

| Topic | Partitions | Replication | Retention | Throughput Target |
|-------|------------|-------------|-----------|-------------------|
| **uma.equinos.nn** | 12 | 3 | 7 días | 1,000 msg/s |
| **uma.alertas.regularizacion** | 6 | 3 | 30 días | 100 msg/s |
| **uma.sync.offline** | 6 | 3 | 1 día | 500 msg/s |
| **uma.denuncias.vinculadas** | 3 | 3 | 90 días | 10 msg/s |
| **uma.legal_hold.activations** | 3 | 3 | 365 días | 5 msg/s |

---

## 14. Benchmarks de Integraciones Externas

### 14.1. SENASA API

| Métrica | Target | p50 | p95 | p99 | Timeout | Fallback |
|---------|--------|-----|-----|-----|---------|----------|
| **Location validation** | < 2000ms | 1000ms | 1800ms | 2000ms | 2000ms | Local validation + flag |
| **Availability** | > 99.5% | — | — | — | — | Circuit breaker |
| **Rate limit** | < 100 req/min | — | — | — | — | Queue + retry |

**Impacto en performance de UC02:**

- **SENASA disponible:** +2000ms a latencia total
- **SENASA caído (circuit breaker abierto):** +0ms (fallback inmediato)
- **SENASA lento (timeout):** +2000ms (luego fallback)

### 14.2. Stud Book API

| Métrica | Target | p50 | p95 | p99 | Timeout | Fallback |
|---------|--------|-----|-----|-----|---------|----------|
| **UELN verification** | < 2000ms | 1200ms | 1800ms | 2000ms | 2000ms | Local validation + flag |
| **Availability** | > 99% | — | — | — | — | Circuit breaker |
| **Rate limit** | < 50 req/min | — | — | — | — | Queue + retry |

### 14.3. SHUGO IAM

| Métrica | Target | p50 | p95 | p99 | Timeout | Fallback |
|---------|--------|-----|-----|-----|---------|----------|
| **Token introspection** | < 50ms | 10ms | 40ms | 50ms | 500ms | Local cache (5 min TTL) |
| **Policy evaluation** | < 50ms | 20ms | 45ms | 50ms | 500ms | Default deny |
| **ReBAC check** | < 100ms | 50ms | 90ms | 100ms | 1000ms | Default deny |
| **Device attestation** | < 100ms | 50ms | 90ms | 100ms | 500ms | Fallback to manual review |

### 14.4. KIZUSHI (PQC + LTV)

| Métrica | Target | p50 | p95 | p99 | Timeout | Fallback |
|---------|--------|-----|-----|-----|---------|----------|
| **Event sealing** | < 500ms | 250ms | 450ms | 500ms | 2000ms | Buffer + retry |
| **LTV Archive creation** | < 200ms | 100ms | 180ms | 200ms | 1000ms | Queue for later |
| **WORM storage** | < 300ms | 150ms | 280ms | 300ms | 5000ms | Queue for later |
| **Availability** | > 99.9% | — | — | — | — | Buffer + DLQ |

**Impacto en performance de UC02:**

- **KIZUSHI disponible:** +500ms a latencia total (sellado síncrono)
- **KIZUSHI lento (buffer):** +0ms a latencia total (sellado asíncrono)
- **KIZUSHI caído:** +0ms a latencia total (DLQ + alert)

### 14.5. HOUSHI (Denuncias + Legal Hold)

| Métrica | Target | p50 | p95 | p99 | Timeout | Fallback |
|---------|--------|-----|-----|-----|---------|----------|
| **Denuncia validation** | < 1000ms | 500ms | 900ms | 1000ms | 2000ms | Manual review |
| **ZKP proof generation** | < 3000ms | 1500ms | 2800ms | 3000ms | 5000ms | Fallback to manual anonymization |
| **Legal Hold activation** | < 100ms | 50ms | 90ms | 100ms | 500ms | Queue for later |
| **Availability** | > 99% | — | — | — | — | Circuit breaker |

**Impacto en performance de UC02:**

- **Sin denuncia:** +0ms (skip HOUSHI)
- **Con denuncia (sin ZKP):** +1000ms a latencia total
- **Con denuncia (con ZKP):** +4000ms a latencia total

### 14.6. RESCUE (Emergency Tickets)

| Métrica | Target | p50 | p95 | p99 | Timeout | Fallback |
|---------|--------|-----|-----|-----|---------|----------|
| **Emergency ticket creation** | < 200ms | 100ms | 180ms | 200ms | 1000ms | Queue for later |
| **Critical alert notification** | < 500ms | 250ms | 450ms | 500ms | 2000ms | Retry + escalation |
| **Availability** | > 99.5% | — | — | — | — | Circuit breaker |

### 14.7. Geocoding APIs

| Métrica | Target | p50 | p95 | p99 | Timeout | Fallback |
|---------|--------|-----|-----|-----|---------|----------|
| **Google Maps reverse geocode** | < 500ms | 200ms | 450ms | 500ms | 1000ms | OSM fallback |
| **OSM reverse geocode** | < 1000ms | 500ms | 900ms | 1000ms | 2000ms | Manual input |
| **Cache hit (any provider)** | < 10ms | 5ms | 8ms | 10ms | — | — |
| **Availability (Google)** | > 99.9% | — | — | — | — | OSM fallback |
| **Availability (OSM)** | > 99% | — | — | — | — | Manual input |

### 14.8. ML Service (Duplicate Detection)

| Métrica | Target | p50 | p95 | p99 | Timeout | Fallback |
|---------|--------|-----|-----|-----|---------|----------|
| **Model inference** | < 100ms | 50ms | 90ms | 100ms | 500ms | Rule-based detection |
| **Model loading** | < 1000ms | 500ms | 900ms | 1000ms | — | Cache model in memory |
| **Availability** | > 99.5% | — | — | — | — | Rule-based fallback |

---

## 15. Benchmarks Criptográficos (PQC + LTV + ZKP)

### 15.1. Algoritmos Criptográficos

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
| **zk-STARKs** | Proof generation | 2000ms | 4500ms | 5000ms | 10 ops/s |
| **zk-STARKs** | Proof verification | 100ms | 200ms | 300ms | 100 ops/s |
| **PBKDF2-SHA512** | Key derivation (256k iter) | 40ms | 75ms | 80ms | 500 ops/s |

### 15.2. Impacto de PQC en Performance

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

### 15.3. Impacto de ZKP en Performance

**Comparación: Sin ZKP vs. Con ZKP**

| Operación | Sin ZKP | Con ZKP (zk-STARKs) | Overhead |
|-----------|---------|---------------------|----------|
| **Denuncia linking** | 1000ms | 4000ms | +3000ms (+300%) |
| **Proof generation** | N/A | 2000-5000ms | — |
| **Proof verification** | N/A | 100-300ms | — |
| **Storage overhead** | 1KB | 50KB | +49KB (+4900%) |

**Estrategia de mitigación:**

1. **Async ZKP generation:** No bloquear registro principal
2. **ZKP caching:** Reutilizar proofs para mismas denuncias
3. **Fallback manual:** Si ZKP falla, usar anonimización manual
4. **Progressive enhancement:** Registro funcional sin ZKP, ZKP como mejora

### 15.4. LTV Archive Performance

| Operación | Time (p50) | Time (p95) | Time (p99) |
|-----------|------------|------------|------------|
| **LTV Archive creation** | 100ms | 180ms | 200ms |
| **LTV Archive verification** | 50ms | 90ms | 100ms |
| **LTV Archive retrieval** | 200ms | 400ms | 500ms |
| **LTV Archive renewal (5 years)** | 300ms | 600ms | 800ms |

---

## 16. Pruebas de Carga (Load Testing)

### 16.1. Escenario de Carga Normal

**Objetivo:** Validar performance bajo carga esperada en producción.

**Configuración:**

```javascript
// load-test-normal-uc02.js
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
    http_req_duration: ['p(95)<1500', 'p(99)<2000'],
    errors: ['rate<0.01'],
    request_duration: ['avg<800'],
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
    descripcion_fisica: {
      sexo: 'Desconocido',
      edad_aproximada: 'Rango_3_5',
      capa: 'Tordillo',
      senas_particulares: 'Cicatriz en pata',
    },
    condicion: 'Regular',
    ubicacion: {
      ciudad: 'Buenos Aires',
      region: 'Buenos Aires',
      pais: 'Argentina',
    },
    equipo_rescate_id: 'team-123-uuid',
    foto: {
      url: 's3://hayate-worm/fotos/test-photo.jpg',
      mimeType: 'image/jpeg',
      size: 2048576,
      hash_sha512: 'a1b2c3...',
    },
    tenant_id: 'tenant-123',
  });
  
  const res = http.post('https://api.hayate.io/v1/equinos/nn', payload, params);
  
  check(res, {
    'status is 201': (r) => r.status === 201,
    'duration < 1500ms': (r) => r.timings.duration < 1500,
    'has did_provisional': (r) => JSON.parse(r.body).did_provisional !== undefined,
    'has codigo_caso': (r) => JSON.parse(r.body).codigo_caso !== undefined,
  });
  
  errorRate.add(res.status !== 201);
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
| **p95 latency** | < 1500ms | 1200-1450ms |
| **p99 latency** | < 2000ms | 1800-1950ms |
| **Error rate** | < 1% | 0.1-0.5% |
| **CPU usage (API)** | < 70% | 50-65% |
| **Memory usage (API)** | < 80% | 60-75% |
| **DB connections** | < 150 | 100-130 |
| **Cache hit rate** | > 80% | 85-90% |
| **EXIF processing queue** | < 10 pending | 2-5 pending |
| **Geocoding cache hit rate** | > 90% | 92-95% |

### 16.2. Escenario de Carga Pico

**Objetivo:** Validar performance bajo carga 10x superior a la normal.

**Configuración:**

```javascript
// load-test-peak-uc02.js
export const options = {
  stages: [
    { duration: '5m', target: 50 },    // Ramp up to 50 users
    { duration: '15m', target: 300 },  // Ramp up to 300 users (10x)
    { duration: '10m', target: 300 },  // Stay at 300 users
    { duration: '5m', target: 0 },     // Ramp down
  ],
  thresholds: {
    http_req_duration: ['p(95)<3000', 'p(99)<5000'],
    errors: ['rate<0.05'],
  },
};
```

**Resultados esperados:**

| Métrica | Target | Resultado Esperado |
|---------|--------|-------------------|
| **Virtual users** | 300 | 300 concurrent users |
| **Requests/second** | 300 req/s | 250-280 req/s |
| **p95 latency** | < 3000ms | 2500-2900ms |
| **p99 latency** | < 5000ms | 4500-4900ms |
| **Error rate** | < 5% | 1-3% |
| **CPU usage (API)** | < 90% | 80-88% |
| **Auto-scaling triggered** | Yes | 3 → 6 instances |
| **EXIF processing queue** | < 100 pending | 50-80 pending |
| **Geocoding API rate limit** | Not reached | 80% of quota |

---

## 17. Pruebas de Estrés (Stress Testing)

### 17.1. Escenario de Estrés: Más Allá del Límite

**Objetivo:** Encontrar el punto de ruptura del sistema.

**Configuración:**

```javascript
// stress-test-uc02.js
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
| **EXIF Sanitizer** | ~200 photos/s | Queue grows, latency increases | Worker pool scaling |
| **Geocoding API** | ~100 req/s | Rate limit, fallback to OSM | Cache + OSM fallback |
| **PostgreSQL** | ~500 concurrent writes | Connection pool exhausted, 503 errors | Read replicas + connection pooling |
| **Redis** | ~100,000 ops/s | Memory exhaustion, eviction errors | Cluster mode + memory limit |
| **Kafka** | ~10,000 msg/s | Producer backlog, consumer lag | More partitions + consumers |
| **KIZUSHI** | ~100 seal ops/s | Sealing queue grows, 503 errors | Buffer + async sealing |
| **HOUSHI** | ~50 req/s | Timeout, circuit breaker opens | Fallback to manual review |
| **S3 WORM** | ~1000 uploads/s | Throttling, 503 errors | Multipart upload + CDN |
| **SENASA API** | ~50 req/s | Timeout, circuit breaker opens | Fallback to local validation |

### 17.2. Escenario de Estrés: Degradación Gradual

**Objetivo:** Validar que el sistema se degrada gracefully bajo carga extrema.

**Métricas de degradación:**

| Carga | Latencia p95 | Error Rate | Throughput | Estado |
|-------|--------------|------------|------------|--------|
| **1x (30 req/s)** | 1400ms | 0.1% | 30 req/s | ✅ Normal |
| **2x (60 req/s)** | 1800ms | 0.5% | 58 req/s | ✅ Acceptable |
| **5x (150 req/s)** | 2500ms | 2% | 140 req/s | ⚠️ Degraded |
| **10x (300 req/s)** | 3500ms | 5% | 280 req/s | ⚠️ Heavily degraded |
| **20x (600 req/s)** | 5000ms | 15% | 500 req/s | 🔴 Critical |
| **50x (1500 req/s)** | Timeout | 50% | 800 req/s | 🔴 System overload |

**Comportamiento esperado bajo estrés:**

1. **Rate limiting** se activa para proteger el sistema
2. **Circuit breakers** se abren para integraciones externas lentas
3. **EXIF processing queue** crece, pero no bloquea registro
4. **Geocoding fallback** a OSM cuando Google Maps rate limit reached
5. **Cache hit rate** aumenta (más requests servidos desde cache)
6. **Non-critical features** se desactivan (ZKP, notificaciones no críticas)
7. **Queue buffering** para eventos no críticos (KIZUSHI sealing)
8. **Graceful degradation** en lugar de fallo catastrófico

---

## 18. Pruebas de Spike (Spike Testing)

### 18.1. Escenario de Spike: Tráfico Repentino

**Objetivo:** Validar respuesta del sistema a picos súbitos de tráfico.

**Configuración:**

```javascript
// spike-test-uc02.js
export const options = {
  stages: [
    { duration: '10m', target: 30 },    // Normal load
    { duration: '1m', target: 500 },    // Spike to 500 users (16x)
    { duration: '5m', target: 500 },    // Stay at spike
    { duration: '1m', target: 30 },     // Return to normal
    { duration: '10m', target: 30 },    // Recovery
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
| **Normal** | 10 min | 1400ms | 0.1% | 3 instances |
| **Spike onset** | 1 min | 2800ms | 5% | Triggered |
| **Spike steady** | 5 min | 2500ms | 2% | 6 instances |
| **Spike end** | 1 min | 2000ms | 1% | Scaling down |
| **Recovery** | 10 min | 1400ms | 0.1% | 3 instances |

**Tiempo de recuperación esperado:** < 5 minutos desde el pico hasta estabilidad.

### 18.2. Escenario de Spike: Campaña de Rescate Masivo

**Objetivo:** Simular tráfico de operativo de rescate masivo (ej: inundación, incendio).

**Configuración:**

```javascript
// rescue-campaign-spike.js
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
| **p95 latency** | 1400ms | 2200ms | 1400ms |
| **Cache hit rate** | 85% | 95% | 85% |
| **DB connections** | 100 | 180 | 100 |
| **Kafka lag** | 100 msgs | 5000 msgs | 100 msgs |
| **EXIF queue** | 5 pending | 150 pending | 5 pending |
| **Geocoding API calls** | 10/min | 200/min | 10/min |
| **Offline sync queue** | 50 items | 500 items | 50 items |

---

## 19. Pruebas de Resistencia (Endurance Testing)

### 19.1. Escenario de Resistencia: Carga Sostenida

**Objetivo:** Detectar memory leaks, connection leaks y degradation over time.

**Configuración:**

```javascript
// endurance-test-uc02.js
export const options = {
  stages: [
    { duration: '30m', target: 50 },    // Warm up
    { duration: '6h', target: 50 },     // Sustained load (6 hours)
    { duration: '30m', target: 0 },     // Cool down
  ],
  thresholds: {
    http_req_duration: ['p(95)<1500'],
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
| **p95 latency** | 1400ms | 1420ms | 1450ms | 1480ms | ⚠️ Growing |
| **EXIF queue size** | 5 | 8 | 10 | 12 | ⚠️ Growing |
| **Geocoding cache hit rate** | 90% | 92% | 93% | 94% | ✅ Improving |
| **SQLCipher local storage** | 100MB | 150MB | 200MB | 250MB | ⚠️ Growing (expected) |
| **CRDT operations queue** | 10 | 15 | 18 | 20 | ⚠️ Growing |

**Criterios de éxito:**

- ✅ Memory usage no crece > 10% en 6 horas
- ✅ DB connections no crece > 20% en 6 horas
- ✅ Error rate se mantiene < 1%
- ✅ p95 latency no crece > 50% en 6 horas
- ✅ No hay memory leaks detectados
- ✅ EXIF queue no crece > 50 items
- ✅ Geocoding cache hit rate > 90%
- ✅ SQLCipher local storage < 400MB (cleanup works)

### 19.2. Escenario de Resistencia: Mixed Workload

**Objetivo:** Simular carga de producción real con mix de operaciones.

**Distribución de operaciones:**

| Operación | % del Tráfico | Throughput Target |
|-----------|---------------|-------------------|
| **GET /v1/equinos/nn/{id}** | 40% | 400 req/s |
| **GET /v1/equinos/nn** | 20% | 200 req/s |
| **POST /v1/equinos/nn** | 15% | 150 req/s |
| **PATCH /v1/equinos/nn/{id}** | 10% | 100 req/s |
| **POST /v1/equinos/nn/{id}/fotos** | 5% | 50 req/s |
| **POST /v1/equinos/nn/{id}/denuncia** | 3% | 30 req/s |
| **POST /v1/equinos/nn/{id}/regularizar** | 2% | 20 req/s |
| **Sync offline (KIDŌ)** | 5% | 50 req/s |

**Configuración:**

```javascript
// mixed-workload-endurance-uc02.js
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
    // GET /v1/equinos/nn/{id}
    const id = getRandomEquinoNNId();
    http.get(`https://api.hayate.io/v1/equinos/nn/${id}`, {
      headers: { 'Authorization': `Bearer ${getToken()}` },
    });
  } else if (rand < 0.60) {
    // GET /v1/equinos/nn
    http.get('https://api.hayate.io/v1/equinos/nn', {
      headers: { 'Authorization': `Bearer ${getToken()}` },
    });
  } else if (rand < 0.75) {
    // POST /v1/equinos/nn
    http.post('https://api.hayate.io/v1/equinos/nn', JSON.stringify(generateEquinoNN()), {
      headers: {
        'Authorization': `Bearer ${getToken()}`,
        'Content-Type': 'application/json',
      },
    });
  } else if (rand < 0.85) {
    // PATCH /v1/equinos/nn/{id}
    const id = getRandomEquinoNNId();
    http.patch(`https://api.hayate.io/v1/equinos/nn/${id}`, JSON.stringify({ nombre: 'Updated' }), {
      headers: {
        'Authorization': `Bearer ${getToken()}`,
        'Content-Type': 'application/json',
      },
    });
  } else if (rand < 0.90) {
    // POST /v1/equinos/nn/{id}/fotos
    const id = getRandomEquinoNNId();
    http.post(`https://api.hayate.io/v1/equinos/nn/${id}/fotos`, generatePhoto(), {
      headers: {
        'Authorization': `Bearer ${getToken()}`,
        'Content-Type': 'multipart/form-data',
      },
    });
  } else if (rand < 0.93) {
    // POST /v1/equinos/nn/{id}/denuncia
    const id = getRandomEquinoNNId();
    http.post(`https://api.hayate.io/v1/equinos/nn/${id}/denuncia`, generateDenuncia(), {
      headers: {
        'Authorization': `Bearer ${getToken()}`,
        'Content-Type': 'application/json',
      },
    });
  } else if (rand < 0.95) {
    // POST /v1/equinos/nn/{id}/regularizar
    const id = getRandomEquinoNNId();
    http.post(`https://api.hayate.io/v1/equinos/nn/${id}/regularizar`, generateRegularizacion(), {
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

## 20. Benchmarks de Performance Móvil

### 20.1. RAIL Model Metrics

| Métrica | Target | Android (mid-range) | iOS (mid-range) |
|---------|--------|---------------------|-----------------|
| **Response (input to paint)** | < 100ms | 80ms | 60ms |
| **Animation (frame rate)** | 60 fps | 55 fps | 60 fps |
| **Idle (main thread free)** | > 90% | 85% | 92% |
| **Load (interactive)** | < 5000ms | 4500ms | 4000ms |
| **Time to Interactive (TTI)** | < 3000ms | 2800ms | 2500ms |
| **First Contentful Paint (FCP)** | < 2000ms | 1800ms | 1600ms |
| **Largest Contentful Paint (LCP)** | < 2500ms | 2300ms | 2100ms |
| **Cumulative Layout Shift (CLS)** | < 0.1 | 0.08 | 0.05 |

### 20.2. Battery Impact

| Operación | Battery Drain (per hour) | Impact Level |
|-----------|--------------------------|--------------|
| **Idle (app open)** | 2% | 🟢 Low |
| **Active recording** | 8% | 🟡 Medium |
| **Photo capture + EXIF** | 12% | 🟠 High |
| **GPS location** | 15% | 🟠 High |
| **Offline sync** | 10% | 🟡 Medium |
| **CRDT merge** | 5% | 🟡 Medium |
| **SQLCipher encryption** | 3% | 🟢 Low |
| **Total typical session (10 min)** | 5% | 🟡 Medium |

### 20.3. Memory Usage

| Componente | Memory Target | Android | iOS |
|------------|---------------|---------|-----|
| **App base** | < 100MB | 80MB | 70MB |
| **SQLCipher DB** | < 50MB | 40MB | 35MB |
| **Photo processing** | < 200MB | 180MB | 150MB |
| **CRDTs operations** | < 50MB | 45MB | 40MB |
| **Total app memory** | < 400MB | 350MB | 300MB |
| **System available** | > 1GB | 1.2GB | 1.5GB |

### 20.4. Network Usage

| Operación | Data Transfer | Frequency |
|-----------|---------------|-----------|
| **Auth token refresh** | 1KB | Every 15 min |
| **Equino NN registration** | 50KB | Per registration |
| **Photo upload** | 2-10MB | Per photo |
| **EXIF sanitization result** | 1KB | Per photo |
| **Geocoding result** | 500B | Per location |
| **Sync offline data** | 100KB-10MB | Per sync |
| **CRDT operations** | 10KB | Per conflict |
| **Total per registration** | 2-10MB | — |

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
| **Parallel external verification** | SENASA/StudBook | -50% latency | Media | 🟠 Alta |
| **Parallel PQC operations** | KIZUSHI | -30% latency | Alta | 🟠 Alta |
| **Batch inserts** | PostgreSQL | -40% latency | Media | 🟠 Alta |
| **Circuit breakers** | External APIs | Prevent cascading failures | Media | 🔴 Alta |
| **Rate limiting** | API Gateway | Prevent overload | Baja | 🔴 Alta |
| **CDN caching** | Photo uploads | -90% latency | Baja | 🟡 Media |
| **EXIF processing workers** | Image processing | -60% main thread blocking | Media | 🔴 Alta |
| **Geocoding cache** | Location generalization | -80% API calls | Media | 🔴 Alta |
| **SQLCipher key caching** | Local encryption | -80% DB open time | Baja | 🔴 Alta |
| **CRDT incremental sync** | Offline sync | -70% data transfer | Alta | 🔴 Alta |
| **ZKP async generation** | Denuncia linking | No bloquea registro | Alta | 🟠 Alta |
| **Photo compression** | Upload | -50% transfer time | Media | 🟡 Media |
| **Progressive photo upload** | S3 | Better UX | Media | 🟡 Media |

### 21.2. Impacto Cuantificado de Optimizaciones

**Escenario: Registro completo de equino NN (POST /v1/equinos/nn)**

| Optimización | Latencia p95 Antes | Latencia p95 Después | Mejora |
|--------------|-------------------|---------------------|--------|
| **Sin optimizaciones** | 5000ms | — | Baseline |
| **+ Connection pooling** | 5000ms | 4500ms | -10% |
| **+ Prepared statements** | 4500ms | 4000ms | -11% |
| **+ Index optimization** | 4000ms | 3000ms | -25% |
| **+ Redis caching** | 3000ms | 2000ms | -33% |
| **+ EXIF worker threads** | 2000ms | 1700ms | -15% |
| **+ Geocoding cache** | 1700ms | 1500ms | -12% |
| **+ Async event emission** | 1500ms | 1400ms | -7% |
| **+ Async PQC sealing** | 1400ms | 1300ms | -7% |
| **+ Parallel external verification** | 1300ms | 1200ms | -8% |
| **+ Parallel PQC operations** | 1200ms | 1100ms | -8% |
| **+ Batch inserts** | 1100ms | 1000ms | -9% |
| **+ SQLCipher key caching** | 1000ms | 950ms | -5% |
| **+ CRDT incremental sync** | 950ms | 900ms | -5% |
| **TOTAL** | **5000ms** | **900ms** | **-82%** |

### 21.3. Código de Ejemplo: Optimización de EXIF Processing

**Antes (lento, bloquea main thread):**

```typescript
// Slow EXIF processing
async function sanitizeEXIF(photo: ImageFile): Promise<SanitizedPhoto> {
  const image = sharp(photo.buffer);
  const sanitized = await image.withExifRemove().toBuffer();
  const hash = crypto.createHash('sha512').update(sanitized).digest('hex');
  return { buffer: sanitized, hash, exifSanitizado: true };
}
```

**Después (optimizado con worker threads):**

```typescript
// Optimized EXIF processing with worker threads
import { Worker, isMainThread, parentPort } from 'worker_threads';

// Main thread
export class EXIFSanitizerService {
  private workerPool: Worker[];
  private taskQueue: Array<{resolve: Function, reject: Function, photo: ImageFile}> = [];
  private activeTasks = 0;
  private maxConcurrency = 4;
  
  constructor() {
    this.workerPool = Array.from({ length: this.maxConcurrency }, () => 
      new Worker('./exif-worker.js')
    );
  }
  
  public async sanitize(photo: ImageFile): Promise<Result<SanitizedPhoto, Error>> {
    return new Promise((resolve, reject) => {
      this.taskQueue.push({ resolve, reject, photo });
      this.processQueue();
    });
  }
  
  private processQueue() {
    while (this.activeTasks < this.maxConcurrency && this.taskQueue.length > 0) {
      const task = this.taskQueue.shift();
      this.activeTasks++;
      
      const worker = this.workerPool[this.activeTasks - 1];
      worker.postMessage(task.photo);
      
      worker.once('message', (result: SanitizedPhoto) => {
        this.activeTasks--;
        task.resolve(Result.ok(result));
        this.processQueue();
      });
      
      worker.once('error', (error: Error) => {
        this.activeTasks--;
        task.reject(Result.fail(error));
        this.processQueue();
      });
    }
  }
}

// Worker thread (exif-worker.js)
import { parentPort } from 'worker_threads';
import sharp from 'sharp';
import crypto from 'crypto';

parentPort.on('message', async (photo: ImageFile) => {
  try {
    const image = sharp(photo.buffer);
    const sanitized = await image.withExifRemove().toBuffer();
    const hash = crypto.createHash('sha512').update(sanitized).digest('hex');
    parentPort.postMessage({ buffer: sanitized, hash, exifSanitizado: true });
  } catch (error) {
    parentPort.postMessage({ error: error.message });
  }
});
```

**Mejora:** 300ms → 100ms (3x faster, non-blocking)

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
| **image.processing.duration** | Histogram | ms | Per operation | 30 días |
| **geocoding.duration** | Histogram | ms | Per provider | 30 días |
| **sqlcipher.operation.duration** | Histogram | ms | Per operation | 30 días |
| **crdt.merge.duration** | Histogram | ms | Per merge | 30 días |
| **zkp.generation.duration** | Histogram | ms | Per proof | 30 días |
| **sync.offline.duration** | Histogram | ms | Per sync | 30 días |
| **mobile.battery.drain** | Gauge | percentage | Per hour | 90 días |
| **mobile.memory.usage** | Gauge | MB | Per component | 90 días |
| **mobile.network.usage** | Counter | bytes | Per operation | 90 días |
| **system.cpu.utilization** | Gauge | percentage | Per instance | 90 días |
| **system.memory.utilization** | Gauge | percentage | Per instance | 90 días |
| **system.disk.io** | Gauge | IOPS | Per instance | 90 días |

### 22.2. Dashboards de Performance (Grafana)

**Dashboard 1: API Performance**

```json
{
  "dashboard": {
    "title": "UMA-02 API Performance",
    "panels": [
      {
        "title": "Request Rate (req/s)",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(http_server_request_count_total{service=\"uma-nn\"}[5m])",
            "legendFormat": "{{endpoint}}"
          }
        ]
      },
      {
        "title": "Latency Distribution (ms)",
        "type": "heatmap",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(http_server_duration_bucket{service=\"uma-nn\"}[5m]))",
            "legendFormat": "p95 - {{endpoint}}"
          }
        ]
      },
      {
        "title": "Error Rate (%)",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(http_server_request_count_total{service=\"uma-nn\",status=~\"5..\"}[5m]) / rate(http_server_request_count_total{service=\"uma-nn\"}[5m]) * 100",
            "legendFormat": "{{endpoint}}"
          }
        ]
      },
      {
        "title": "EXIF Processing Queue",
        "type": "graph",
        "targets": [
          {
            "expr": "exif_processing_queue_size{service=\"uma-nn\"}",
            "legendFormat": "Pending photos"
          }
        ]
      },
      {
        "title": "Geocoding Cache Hit Rate (%)",
        "type": "graph",
        "targets": [
          {
            "expr": "geocoding_cache_hit_rate{service=\"uma-nn\"}",
            "legendFormat": "Cache hit rate"
          }
        ]
      }
    ]
  }
}
```

**Dashboard 2: Offline-First Performance**

```json
{
  "dashboard": {
    "title": "KIDŌ Offline Performance",
    "panels": [
      {
        "title": "Sync Queue Size",
        "type": "graph",
        "targets": [
          {
            "expr": "kido_sync_queue_size{service=\"uma-nn\"}",
            "legendFormat": "Pending syncs"
          }
        ]
      },
      {
        "title": "Sync Duration (ms)",
        "type": "graph",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(kido_sync_duration_bucket{service=\"uma-nn\"}[5m]))",
            "legendFormat": "p95 sync time"
          }
        ]
      },
      {
        "title": "CRDT Conflicts",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(crdt_conflict_count_total{service=\"uma-nn\"}[5m])",
            "legendFormat": "Conflicts per second"
          }
        ]
      },
      {
        "title": "SQLCipher Local Storage (MB)",
        "type": "graph",
        "targets": [
          {
            "expr": "sqlcipher_storage_size_bytes{service=\"uma-nn\"} / 1024 / 1024",
            "legendFormat": "Local storage"
          }
        ]
      },
      {
        "title": "Device Attestation Success Rate (%)",
        "type": "graph",
        "targets": [
          {
            "expr": "device_attestation_success_rate{service=\"uma-nn\"}",
            "legendFormat": "Success rate"
          }
        ]
      }
    ]
  }
}
```

**Dashboard 3: Database Performance**

```json
{
  "dashboard": {
    "title": "PostgreSQL Performance - UC02",
    "panels": [
      {
        "title": "Query Duration (ms)",
        "type": "graph",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(db_client_operation_duration_bucket{service=\"uma-nn\"}[5m]))",
            "legendFormat": "p95 - {{operation}}"
          }
        ]
      },
      {
        "title": "Connection Pool Usage",
        "type": "gauge",
        "targets": [
          {
            "expr": "pgbouncer_pools_server_active_connections{service=\"uma-nn\"}",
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
      },
      {
        "title": "Legal Hold Triggers",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(legal_hold_trigger_count_total{service=\"uma-nn\"}[5m])",
            "legendFormat": "Triggers per second"
          }
        ]
      },
      {
        "title": "Alert Scheduling Duration (ms)",
        "type": "graph",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(alert_scheduling_duration_bucket{service=\"uma-nn\"}[5m]))",
            "legendFormat": "p95 alert scheduling"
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
| **High API latency** | p95 > 1500ms por 5 min | 🟠 Alta | Investigar bottlenecks |
| **High error rate** | Error rate > 5% por 5 min | 🔴 Crítica | Rollback si es deploy |
| **Low cache hit rate** | Hit rate < 70% por 10 min | 🟡 Media | Revisar TTL y estrategia |
| **High DB latency** | Query p95 > 100ms por 5 min | 🟠 Alta | Revisar queries e índices |
| **High Kafka lag** | Consumer lag > 10,000 msgs | 🟠 Alta | Escalar consumers |
| **High KIZUSHI latency** | Sealing p95 > 1000ms | 🟠 Alta | Activar async sealing |
| **High CPU usage** | CPU > 85% por 10 min | 🟠 Alta | Auto-scaling |
| **High memory usage** | Memory > 90% por 10 min | 🔴 Crítica | Auto-scaling + OOM kill |
| **External API timeout** | SENASA/StudBook timeout > 50% | 🟡 Media | Circuit breaker |
| **PQC signing slow** | ML-DSA-65 > 200ms | 🟡 Media | Fallback a Ed25519 only |
| **EXIF queue growing** | Queue > 100 items por 10 min | 🟠 Alta | Escalar workers |
| **Geocoding API rate limit** | Rate limit reached | 🟡 Media | Fallback to OSM |
| **SQLCipher storage high** | Local storage > 450MB | 🟡 Media | Trigger cleanup |
| **CRDT conflicts high** | Conflicts > 10% of syncs | 🟠 Alta | Review merge strategy |
| **ZKP generation slow** | p95 > 5000ms | 🟡 Media | Fallback to manual |
| **Sync queue growing** | Queue > 500 items | 🟠 Alta | Investigar sync failures |
| **Device attestation failures** | Failures > 10% | 🟡 Media | Review attestation logic |
| **Mobile battery drain high** | > 15% per hour | 🟡 Media | Optimize background tasks |
| **Mobile memory high** | > 350MB | 🟠 Alta | Memory leak investigation |
| **Photo upload slow** | p95 > 3000ms | 🟡 Media | Optimize compression |

---

## 23. ADRs de Performance

### 23.1. ADR-PERF-UC02-001: Async EXIF Processing con Worker Threads

- **Estado**: ✅ Accepted
- **Contexto:** El procesamiento de EXIF es CPU-intensive y puede bloquear el main thread, afectando la UX móvil.
- **Decisión:** Implementar EXIF sanitization con worker threads (Node.js) o background threads (mobile) para no bloquear la UI.
- **Consecuencias:**
  - ✅ Main thread libre para UI responsive
  - ✅ Parallel processing de múltiples fotos
  - ✅ Mejor UX en dispositivos de gama baja
  - ⚠️ Complejidad de gestión de worker pool
  - ⚠️ Overhead de comunicación entre threads
  - ⚠️ Requiere testing de thread safety

### 23.2. ADR-PERF-UC02-002: Multi-Level Caching para Geocoding

- **Estado**: ✅ Accepted
- **Contexto:** Las llamadas a APIs de geocoding (Google Maps, OSM) son lentas (200-2000ms) y tienen rate limits.
- **Decisión:** Implementar cache de 3 niveles: local (1h), Redis (24h), API (on-demand).
- **Consecuencias:**
  - ✅ Latencia reducida de 500ms a 10ms para cache hits
  - ✅ Menor costo de APIs de geocoding
  - ✅ Mejor escalabilidad
  - ⚠️ Complejidad de invalidación de cache
  - ⚠️ Posible stale data (mitigado con TTL)
  - ⚠️ Requiere memory para cache local

### 23.3. ADR-PERF-UC02-003: Async ZKP Generation para Denuncias

- **Estado**: ✅ Accepted
- **Contexto:** La generación de ZKP proofs para denunciantes es muy lenta (2-5 segundos) y bloquearía el registro.
- **Decisión:** Implementar generación de ZKP de forma asíncrona, permitiendo que el registro se complete sin esperar el proof.
- **Consecuencias:**
  - ✅ Latencia de respuesta reducida de 5000ms a 1500ms
  - ✅ Mejor experiencia de usuario
  - ✅ Registro no bloqueado por ZKP
  - ⚠️ Eventual consistency (ZKP generado después)
  - ⚠️ Requiere queue + retry para ZKP
  - ⚠️ Necesita monitoreo de ZKP generation

### 23.4. ADR-PERF-UC02-004: Incremental Sync para KIDŌ

- **Estado**: ✅ Accepted
- **Contexto:** El sync completo de datos offline puede transferir muchos datos innecesarios.
- **Decisión:** Implementar sync incremental que solo transfiera cambios (deltas) en lugar de datos completos.
- **Consecuencias:**
  - ✅ Reducción de 70% en transferencia de datos
  - ✅ Sync más rápido (especialmente en 2G/3G)
  - ✅ Menor uso de batería
  - ⚠️ Complejidad de tracking de cambios
  - ⚠️ Requiere vector clocks o timestamps
  - ⚠️ Posible inconsistencia si se pierden deltas

### 23.5. ADR-PERF-UC02-005: SQLCipher Key Caching

- **Estado**: ✅ Accepted
- **Contexto:** La derivación de clave SQLCipher con PBKDF2 (256k iteraciones) toma ~80ms, afectando el open time de la DB.
- **Decisión:** Cachear la clave derivada en memoria durante la sesión de la app.
- **Consecuencias:**
  - ✅ DB open time reducido de 100ms a 20ms
  - ✅ Mejor UX en apertura de app
  - ✅ Menor consumo de batería
  - ⚠️ Clave en memoria (riesgo de extracción)
  - ⚠️ Requiere secure storage para key
  - ⚠️ Key debe ser cleared on app close

### 23.6. ADR-PERF-UC02-006: CRDT Signature Caching

- **Estado**: ✅ Accepted
- **Contexto:** La verificación de firmas criptográficas en operaciones CRDT es costosa (~30ms por operación).
- **Decisión:** Cachear firmas verificadas para evitar re-verificación de operaciones ya validadas.
- **Consecuencias:**
  - ✅ Merge time reducido en 40%
  - ✅ Menor uso de CPU
  - ✅ Mejor performance en sync masivo
  - ⚠️ Requiere storage para cache de firmas
  - ⚠️ Cache debe ser invalidado si clave cambia
  - ⚠️ Complejidad de gestión de cache

### 23.7. ADR-PERF-UC02-007: Batch Alert Scheduling

- **Estado**: ✅ Accepted
- **Contexto:** Programar 4 alertas individualmente genera 4 round-trips a NOTIFY, aumentando latencia.
- **Decisión:** Programar las 4 alertas en un solo batch request a NOTIFY.
- **Consecuencias:**
  - ✅ Latencia reducida de 200ms a 50ms
  - ✅ Menor overhead de red
  - ✅ Mejor throughput
  - ⚠️ Requiere API de batch en NOTIFY
  - ⚠️ Error handling más complejo (partial success)
  - ⚠️ Necesita idempotency para retries

### 23.8. ADR-PERF-UC02-008: Progressive Photo Upload

- **Estado**: ✅ Accepted
- **Contexto:** Upload de fotos grandes (hasta 10MB) puede fallar y requerir re-upload completo.
- **Decisión:** Implementar multipart upload progresivo a S3, permitiendo resume en caso de fallo.
- **Consecuencias:**
  - ✅ Mejor UX en redes inestables
  - ✅ Resume de uploads fallidos
  - ✅ Menor waste de bandwidth
  - ⚠️ Complejidad de implementación
  - ⚠️ Requiere S3 multipart upload API
  - ⚠️ Mayor uso de memoria en cliente

### 23.9. ADR-PERF-UC02-009: Legal Hold Trigger Optimization

- **Estado**: ✅ Accepted
- **Contexto:** El trigger de Legal Hold en PostgreSQL puede afectar performance de INSERTs en `equinos_nn`.
- **Decisión:** Implementar Legal Hold activation de forma asíncrona vía evento, no como trigger síncrono.
- **Consecuencias:**
  - ✅ INSERT latency reducida de 100ms a 20ms
  - ✅ Mejor throughput de registros
  - ✅ Legal Hold activado en background
  - ⚠️ Eventual consistency (Legal Hold no inmediato)
  - ⚠️ Requiere event-driven architecture
  - ⚠️ Necesita monitoreo de Legal Hold activation

### 23.10. ADR-PERF-UC02-010: Geocoding Fallback Chain

- **Estado**: ✅ Accepted
- **Contexto:** Google Maps API tiene rate limits y puede fallar; OSM es más lento pero más resiliente.
- **Decisión:** Implementar fallback chain: Google Maps → OSM → Manual input.
- **Consecuencias:**
  - ✅ Availability aumentada de 99.9% a 99.99%
  - ✅ Costo reducido (OSM es gratis)
  - ✅ Mejor UX (manual input como último recurso)
  - ⚠️ Complejidad de fallback logic
  - ⚠️ OSM puede ser menos preciso
  - ⚠️ Manual input requiere validación

### 23.11. ADR-PERF-UC02-011: EXIF Sanitization Cache

- **Estado**: ✅ Accepted
- **Contexto:** Fotos idénticas (mismo hash) no necesitan re-sanitización de EXIF.
- **Decisión:** Cachear resultados de EXIF sanitization por hash SHA-512 de la foto.
- **Consecuencias:**
  - ✅ Latencia reducida para fotos duplicadas
  - ✅ Menor uso de CPU
  - ✅ Mejor throughput
  - ⚠️ Requiere storage para cache
  - ⚠️ Cache debe ser invalidado si algoritmo cambia
  - ⚠️ Complejidad de gestión de cache

### 23.12. ADR-PERF-UC02-012: Offline Sync Priority Queue

- **Estado**: ✅ Accepted
- **Contexto:** No todos los datos offline tienen la misma prioridad; equinos en condición crítica deben syncarse primero.
- **Decisión:** Implementar priority queue para sync offline, con condición crítica como máxima prioridad.
- **Consecuencias:**
  - ✅ Equinos críticos sincronizados primero
  - ✅ Mejor respuesta a emergencias
  - ✅ UX optimizada para casos urgentes
  - ⚠️ Complejidad de priority queue
  - ⚠️ Requiere clasificación de prioridad
  - ⚠️ Posible starvation de baja prioridad

---

## 24. Riesgos Específicos de Performance

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-PERF-UC02-001** | EXIF processing bottleneck bajo carga alta | 4 | 4 | 16 | Worker pool scaling + async processing | Image Processing Lead |
| **RISK-PERF-UC02-002** | Geocoding API rate limit exceeded | 3 | 4 | 12 | Multi-level cache + OSM fallback | Integration Lead |
| **RISK-PERF-UC02-003** | SQLCipher encryption overhead en dispositivos antiguos | 3 | 3 | 9 | Hardware acceleration + fallback | Mobile Lead |
| **RISK-PERF-UC02-004** | CRDT merge lento con muchos conflictos | 3 | 4 | 12 | Incremental sync + conflict pre-detection | KIDŌ Lead |
| **RISK-PERF-UC02-005** | ZKP generation bloquea registro de denuncias | 3 | 4 | 12 | Async ZKP + fallback manual | Crypto Lead |
| **RISK-PERF-UC02-006** | Photo upload slow en redes 2G/3G | 4 | 3 | 12 | Progressive upload + compression | Mobile Lead |
| **RISK-PERF-UC02-007** | Sync queue grows bajo carga | 3 | 4 | 12 | Auto-scaling sync workers + priority queue | SRE Lead |
| **RISK-PERF-UC02-008** | Legal Hold trigger slows down inserts | 2 | 4 | 8 | Async trigger via events | DBA Lead |
| **RISK-PERF-UC02-009** | Memory leak en EXIF worker threads | 2 | 5 | 10 | Memory profiling + worker recycling | SRE Lead |
| **RISK-PERF-UC02-010** | Battery drain alto en modo offline | 3 | 3 | 9 | Optimize background sync + battery-aware sync | Mobile Lead |

---

## 25. Referencias Cruzadas

### 25.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `09_NFR_and_Performance_Targets.md` | SLAs y targets globales |
| `07_Sequence_Diagram.md` | Timings de mensajes |
| `08_Final_Class_Design.md` | Implementación de clases |
| `10_UC_Specific_Data_Model.md` | Queries e índices |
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
| `Mobile_Performance_Guidelines.md` | Performance móvil |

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
| **Android Profiler** | Google | https://developer.android.com/studio/profile/android-profiler | Mobile performance |
| **Instruments (Xcode)** | Apple | https://developer.apple.com/instruments/ | iOS performance |
| **Lighthouse Mobile** | Google | https://web.dev/performance-scoring/ | Web performance |
| **SQLCipher** | Zetetic | https://www.zetetic.net/sqlcipher/ | Encryption benchmarking |
| **Yjs** | Yjs | https://yjs.dev/ | CRDTs benchmarking |
| **Google RAIL Model** | Google | https://web.dev/rail/ | Mobile UX performance |

---

## 26. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-10 | Gastón Ruiz | Creación inicial de benchmarks de performance con arquitectura de referencia, benchmarks por componente (11), benchmarks por operación (4), benchmarks de offline-first (6 categorías), benchmarks de EXIF processing, benchmarks de geocoding, benchmarks de SQLCipher, benchmarks de CRDTs, 4 tipos de pruebas (load, stress, spike, endurance), benchmarks móviles (RAIL, battery, memory, network), 12 optimizaciones, monitoreo y alertas, 12 ADRs y 10 riesgos |

---

## 27. Anexos

- **Anexo A:** k6 Load Testing Scripts (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/load-tests-uc02/`)
- **Anexo B:** pgbench Configuration (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/pgbench-config-uc02.sql`)
- **Anexo C:** Redis Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/redis-benchmark-results-uc02.csv`)
- **Anexo D:** Kafka Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/kafka-benchmark-results-uc02.csv`)
- **Anexo E:** PQC Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/pqc-benchmark-results-uc02.csv`)
- **Anexo F:** ZKP Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/zkp-benchmark-results-uc02.csv`)
- **Anexo G:** EXIF Processing Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/exif-benchmark-results-uc02.csv`)
- **Anexo H:** Geocoding Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/geocoding-benchmark-results-uc02.csv`)
- **Anexo I:** SQLCipher Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/sqlcipher-benchmark-results-uc02.csv`)
- **Anexo J:** CRDTs Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/crdts-benchmark-results-uc02.csv`)
- **Anexo K:** Mobile Performance Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/mobile-benchmark-results-uc02.csv`)
- **Anexo L:** Grafana Dashboard Templates (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/grafana-dashboards-uc02/`)
- **Anexo M:** Prometheus Alert Rules (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/prometheus-alerts-uc02.yml`)
- **Anexo N:** OpenTelemetry Configuration (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/otel-config-uc02.yml`)
- **Anexo O:** PostgreSQL Configuration (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/postgresql-uc02.conf`)
- **Anexo P:** Redis Configuration (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/redis-uc02.conf`)
- **Anexo Q:** Kafka Configuration (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/kafka-uc02.properties`)
- **Anexo R:** SQLCipher Configuration (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/sqlcipher-uc02.conf`)
- **Anexo S:** KIDŌ Engine Configuration (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/kido-uc02.conf`)
- **Anexo T:** ISO 25010 Performance Efficiency Standard
- **Anexo U:** k6 Documentation (`https://k6.io/docs/`)
- **Anexo V:** OpenTelemetry Specification (`https://opentelemetry.io/docs/`)
- **Anexo W:** Google RAIL Model (`https://web.dev/rail/`)
- **Anexo X:** OWASP MASVS Performance (`https://owasp.org/www-project-mobile-app-security/`)
- **Anexo Y:** SQLCipher Performance Guide (`https://www.zetetic.net/sqlcipher/sqlcipher-api/`)
- **Anexo Z:** Yjs Performance Documentation (`https://docs.yjs.dev/`)

---

<div align="center">
<i>馬 — "Caballo" — Performance optimizada como pilar de experiencia de usuario en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-02 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>⚡ Este documento contiene los benchmarks de performance específicos del UC UMA-02. Acceso obligatorio para SREs, Performance Engineers, Mobile Performance Specialists y Architects.</i>
</div>