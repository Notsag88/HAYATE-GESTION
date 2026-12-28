# 12_UC_Specific_Performance_Benchmarks — Benchmarks de Performance Específicos del UC UMA-08: Reseña Gráfica

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-08 — Reseña Gráfica (Gestión de Fotos e Imágenes)  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-27  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Benchmarks de Performance — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por SREs, Performance Engineers, Architects, Data Architects, Legal Counsel, Compliance Officers, DPOs y auditores de SLA regulatorio y ético  
> **Estándar de Referencia:** ISO 25010 (Performance Efficiency), SPEC, TPC, OWASP MASVS Performance, Load Testing Best Practices, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 25, EXIF 3.0  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodología de Benchmarking](#2-metodología-de-benchmarking)
- [3. Arquitectura de Referencia para Benchmarks](#3-arquitectura-de-referencia-para-benchmarks)
- [4. Benchmarks por Componente](#4-benchmarks-por-componente)
- [5. Benchmarks por Operación CRUD+Multimedia+Async+Rollback](#5-benchmarks-por-operación-crudmultimediaasyncrollback)
- [6. Benchmarks de Optimistic Locking](#6-benchmarks-de-optimistic-locking)
- [7. Benchmarks de Circuit Breakers](#7-benchmarks-de-circuit-breakers)
- [8. Benchmarks de Parseo Multi-formato](#8-benchmarks-de-parseo-multi-formato)
- [9. Benchmarks de Extracción de Metadata EXIF](#9-benchmarks-de-extracción-de-metadata-exif)
- [10. Benchmarks de Cifrado AES-256-GCM](#10-benchmarks-de-cifrado-aes-256-gcm)
- [11. Benchmarks de Generación de Miniaturas](#11-benchmarks-de-generación-de-miniaturas)
- [12. Benchmarks de Hash Perceptual](#12-benchmarks-de-hash-perceptual)
- [13. Benchmarks de CDN](#13-benchmarks-de-cdn)
- [14. Benchmarks de S3 WORM](#14-benchmarks-de-s3-worm)
- [15. Benchmarks de Versionado](#15-benchmarks-de-versionado)
- [16. Benchmarks de Eliminación con Cuarentena](#16-benchmarks-de-eliminación-con-cuarentena)
- [17. Benchmarks Criptográficos (ZKP + PQC + LTV + AES-256-GCM)](#17-benchmarks-criptográficos-zkp--pqc--ltv--aes-256-gcm)
- [18. Benchmarks de Jobs de Reintento](#18-benchmarks-de-jobs-de-reintento)
- [19. Benchmarks de Append-Only Tables](#19-benchmarks-de-append-only-tables)
- [20. Benchmarks de Base de Datos](#20-benchmarks-de-base-de-datos)
- [21. Benchmarks de Cache (Redis)](#21-benchmarks-de-cache-redis)
- [22. Benchmarks de Event Streaming (Kafka)](#22-benchmarks-de-event-streaming-kafka)
- [23. Benchmarks de Integraciones Externas](#23-benchmarks-de-integraciones-externas)
- [24. Pruebas de Carga (Load Testing)](#24-pruebas-de-carga-load-testing)
- [25. Pruebas de Estrés (Stress Testing)](#25-pruebas-de-estrés-stress-testing)
- [26. Pruebas de Spike (Spike Testing)](#26-pruebas-de-spike-spike-testing)
- [27. Pruebas de Resistencia (Endurance Testing)](#27-pruebas-de-resistencia-endurance-testing)
- [28. Optimizaciones de Performance](#28-optimizaciones-de-performance)
- [29. Monitoreo y Alertas](#29-monitoreo-y-alertas)
- [30. ADRs de Performance](#30-adrs-de-performance)
- [31. Riesgos Específicos de Performance](#31-riesgos-específicos-de-performance)
- [32. Referencias Cruzadas](#32-referencias-cruzadas)
- [33. Historial de Cambios](#33-historial-de-cambios)
- [34. Anexos](#34-anexos)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **UC-Specific Performance Benchmarks** define los **targets de performance medibles** y las **estrategias de testing** para el caso de uso **UMA-08: Reseña Gráfica (Gestión de Fotos e Imágenes)**. A diferencia de UC07 (operaciones CRUD+Migration+Async+Rollback con foco en importación masiva), UC08 implica **operaciones de gestión multimedia con procesamiento asíncrono, cifrado de datos sensibles, versionado, eliminación con cuarentena e integración con CDN/S3** con particularidades críticas de performance:

1. **Subida masiva** de fotos e imágenes de equinos (JPEG, PNG, HEIC, WebP, TIFF)
2. **Validación multi-formato** con verificación de integridad y autenticidad
3. **Cifrado automático** de fotos con AES-256-GCM al reposo
4. **Extracción de metadata EXIF** (cámara, fecha, GPS, autor)
5. **Geolocalización opcional** con consentimiento explícito del propietario
6. **Generación automática de miniaturas** para visualización eficiente
7. **Asociación con equinos** específicos con validación de pertenencia
8. **Múltiples fotos por equino** con ordenamiento y etiquetado
9. **Visibilidad configurable** por foto (pública, privada, restringida)
10. **Eliminación segura** con audit trail inmutable
11. **Versionado de fotos** (reemplazo manteniendo historial)
12. **Detección de fotos duplicadas** por hash perceptual
13. **Integración bidireccional** con UMA-15 (perfil integral) y UMA-16 (visibilidad)
14. **Fallback graceful** a S3 directo si CDN falla, queue local si S3 falla
15. **Protección especial** para datos sensibles (GDPR Art. 25) con cifrado AES-256-GCM
16. **Cumplimiento de estándares** ISO 11784/11785, UELN, SENASA Res. 211/2019, Ley 14.346, EXIF 3.0

### 1.2. Propósito

1. **Definir benchmarks cuantitativos** para cada operación CRUD+Multimedia+Async+Rollback y componente
2. **Establecer metodologías de testing** reproducibles y automatizables
3. **Identificar bottlenecks** potenciales específicos de UC08 (parseo multi-formato, cifrado, generación de miniaturas, hash perceptual, CDN invalidation, S3 WORM, versionado, eliminación con cuarentena)
4. **Validar SLAs** con pruebas de carga, estrés, spike y endurance
5. **Optimizar performance** con técnicas específicas (caching, batching, async, circuit breakers)
6. **Monitorear en producción** con métricas y alertas proactivas
7. **Documentar decisiones arquitectónicas** que impactan performance (ADRs)
8. **Gestionar riesgos** de performance con planes de contingencia
9. **Garantizar compliance regulatorio y ético** sin sacrificar performance

### 1.3. Diferencias Clave con UC07

| Aspecto | UMA-07 (Importación Masiva) | UMA-08 (Gestión Multimedia) |
|---------|------------------------------|------------------------------|
| **Operaciones** | 6 CRUD+Migration+Async+Rollback | **6 CRUD+Multimedia+Async+Rollback** |
| **Volumen** | Miles/millones de registros | **Miles de fotos** |
| **Multi-formato** | Sí (CSV, Excel, JSON, XML, legacy) | **Sí (JPEG, PNG, HEIC, WebP, TIFF)** |
| **Async processing** | Sí (jobs en cola) | **Sí (miniaturas, hash perceptual)** |
| **Data transformation** | Sí (legacy → HAYATE) | **Sí (EXIF extraction, sanitization)** |
| **Field mapping** | Sí (configurable) | **Sí (visibilidad configurable)** |
| **Rollback** | Sí (transaccional completo) | **Sí (con cuarentena 30 días)** |
| **Real-time progress** | Sí (dashboard) | **Sí (dashboard de galería)** |
| **Dry-run mode** | Sí | **No** |
| **Custom transformation** | Sí (scripts en sandbox) | **No** |
| **Asisted resolution** | Sí | **No** |
| **Bidirectional Integration** | Sí (UMA-03 + UMA-04 + UMA-05) | **Sí (UMA-15 + UMA-16)** |
| **Fallback graceful** | Sí (3 fallbacks) | **Sí (3 fallbacks: S3 directo, queue local, validación manual)** |
| **Checkpointing** | Sí | **Sí** |
| **Legacy data protection** | Sí (cifrado + audit) | **Sí (fotos + GPS cifrados)** |
| **CDN integration** | No | **Sí** |
| **S3 WORM** | Sí (LTV archives) | **Sí (fotos + miniaturas + LTV)** |
| **Hash perceptual** | No | **Sí (detección de duplicadas)** |
| **Versioning** | No | **Sí (con preservación de historial)** |
| **Latencia p95 target** | < 3500ms por 1000 registros | **< 3500ms por 10 fotos** |
| **Throughput target** | 10,000 registros/minuto | **100 fotos/minuto** |

### 1.4. Alcance

Este documento cubre:

- ✅ **Benchmarks por componente** (30+ componentes: API, Services, Multimedia, Job, Checkpoint, DB, Cache, Queue, External, Crypto, CDN, S3)
- ✅ **Benchmarks por operación CRUD+Multimedia+Async+Rollback** (6 operaciones: subir foto, cambiar visibilidad, versionar, eliminar, consultar progreso, generar reporte)
- ✅ **Benchmarks específicos** de optimistic locking, circuit breakers, parseo multi-formato, extracción metadata EXIF, cifrado AES-256-GCM, generación de miniaturas, hash perceptual, CDN, S3 WORM, versionado, eliminación con cuarentena, ZKP, encryption, jobs de reintento, append-only
- ✅ **4 tipos de pruebas** (Load, Stress, Spike, Endurance)
- ✅ **Benchmarks específicos** para PostgreSQL, Redis, Kafka, S3 WORM, CDN
- ✅ **Benchmarks criptográficos** para ZKP, PQC (ML-DSA-65, Ed25519, SHA-512), LTV, AES-256-GCM
- ✅ **Benchmarks de integraciones** externas (SENASA, Stud Books, UMA-15, UMA-16, CDN, S3)
- ✅ **Estrategias de optimización** con impacto cuantificado
- ✅ **Monitoreo y alertas** con thresholds específicos
- ✅ **10 ADRs de performance** con justificación técnica
- ✅ **15 riesgos** específicos con mitigaciones

---

## 2. Metodología de Benchmarking

### 2.1. Principios de Benchmarking

| # | Principio | Descripción | Implementación |
|---|-----------|-------------|----------------|
| **PB1** | **Reproducibilidad** | Tests pueden ejecutarse múltiples veces con resultados consistentes | Scripts automatizados + ambiente controlado |
| **PB2** | **Aislamiento** | Cada benchmark mide un solo componente/operación | Unit benchmarks + integration benchmarks separados |
| **PB3** | **Realismo** | Cargas de trabajo reflejan uso real en producción | Basado en métricas de usuarios reales |
| **PB4** | **Escalabilidad** | Tests pueden escalar de 1 a 10,000,000 fotos | Herramientas de load testing distribuidas |
| **PB5** | **Observabilidad** | Métricas detalladas durante tests | OpenTelemetry + APM + logs |
| **PB6** | **Automatización** | Tests ejecutados en CI/CD | GitHub Actions + k6 + Grafana |
| **PB7** | **Baseline** | Comparación contra versión anterior | Historical data + regression detection |
| **PB8** | **Percentiles** | No solo promedios, sino p50, p95, p99 | Latency distributions |
| **PB9** | **Error Rates** | Performance incluye tasa de errores | Success rate + error breakdown |
| **PB10** | **Resource Usage** | CPU, memory, I/O, network | System metrics durante tests |
| **PB11** | **Multimedia-Aware** | Benchmarks específicos por operación de multimedia | 6 operaciones benchmarked |
| **PB12** | **Bulk-Operation-Aware** | Benchmarks específicos de operaciones masivas | Batch processing benchmarks |
| **PB13** | **Async-Processing-Aware** | Benchmarks específicos de procesamiento asíncrono | Job scheduler benchmarks |
| **PB14** | **Rollback-Aware** | Benchmarks específicos de rollback transaccional | Rollback performance |
| **PB15** | **CDN-Aware** | Benchmarks específicos de CDN | CDN cache hit rate, invalidation time |
| **PB16** | **S3-Aware** | Benchmarks específicos de S3 WORM | S3 upload/download speed |
| **PB17** | **Versioning-Aware** | Benchmarks específicos de versionado | Versioning performance |
| **PB18** | **Deletion-Aware** | Benchmarks específicos de eliminación con cuarentena | Deletion performance |
| **PB19** | **Encryption-Aware** | Benchmarks específicos de cifrado | AES-256-GCM encryption/decryption |
| **PB20** | **Hash-Perceptual-Aware** | Benchmarks específicos de hash perceptual | pHash/dHash calculation time |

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
| **CDN Benchmark Tool** | Performance de CDN | Monitoreo de cache hit rate | Requiere instrumentación |
| **S3 Benchmark Tool** | Performance de S3 | Monitoreo de upload/download speed | Requiere instrumentación |

### 2.3. Ambiente de Benchmarking

**Especificaciones del ambiente de testing:**

| Componente | Especificación | Justificación |
|------------|----------------|---------------|
| **API Servers** | 3x m5.xlarge (4 vCPU, 16GB RAM) | Production-like, HA |
| **PostgreSQL** | 1x r5.2xlarge (8 vCPU, 64GB RAM) | Production primary |
| **PostgreSQL Read Replica** | 1x r5.xlarge (4 vCPU, 32GB RAM) | Read scaling |
| **Redis** | 1x r5.large (2 vCPU, 16GB RAM) | Cache + circuit breakers + locks + checkpoints |
| **Kafka** | 3x m5.xlarge (4 vCPU, 16GB RAM) | Event streaming HA |
| **Multimedia Services** | 1x m5.xlarge (4 vCPU, 16GB RAM) | Parseo + transformación + miniaturas |
| **Job Services** | 1x m5.xlarge (4 vCPU, 16GB RAM) | Procesamiento asíncrono |
| **Checkpoint Services** | 1x m5.large (2 vCPU, 8GB RAM) | Recovery points |
| **CDN** | CloudFront / Cloudflare | Distribución global |
| **S3 WORM** | AWS S3 Object Lock | Almacenamiento inmutable |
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
| **CDN** | CloudFront | TTL 24h, invalidation API |
| **S3** | AWS SDK v3 | Multipart upload, Object Lock |

---

## 3. Arquitectura de Referencia para Benchmarks

### 3.1. Diagrama de Arquitectura de Performance

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TB
    subgraph LoadGenerators["Load Generators (5x c5.2xlarge)"]
        LG1["k6 Instance 1"]
        LG2["k6 Instance 2"]
        LG3["k6 Instance 3"]
        LG4["k6 Instance 4"]
        LG5["k6 Instance 5"]
    end

    subgraph APILayer["API Layer (3x m5.xlarge)"]
        Gateway["API Gateway<br/>(Kong + WAF)"]
        UMA1["UMA Service 1"]
        UMA2["UMA Service 2"]
        UMA3["UMA Service 3"]
        CRUD["CRUD+Multimedia+Async+Rollback Managers"]
        MultimediaSvc["Multimedia Services"]
        JobSvc["Job Services"]
        CheckpointSvc["Checkpoint Services"]
    end

    subgraph AuthLayer["Auth Layer"]
        SHUGO["SHUGO IAM<br/>(OAuth 2.0 + OIDC)"]
        RedisAuth["Redis Cache<br/>(Sessions + Tokens + CB State + Checkpoints)"]
    end

    subgraph DataLayer["Data Layer"]
        PGPrimary["PostgreSQL Primary<br/>(r5.2xlarge)"]
        PGReplica["PostgreSQL Replica<br/>(r5.xlarge)"]
        RedisCache["Redis Cache<br/>(r5.large)"]
    end

    subgraph EventLayer["Event Layer"]
        Kafka["Kafka Cluster<br/>(3x m5.xlarge)"]
        KIZUSHI["KIZUSHI<br/>(PQC + LTV)"]
        S3["S3 WORM"]
    end

    subgraph MultimediaLayer["Multimedia Layer"]
        Multimedia["Multimedia Services<br/>(m5.xlarge)"]
        Parsers["File Parsers<br/>(JPEG, PNG, HEIC, WebP, TIFF)"]
        Transformers["Data Transformers"]
    end

    subgraph ExternalServices["External Regulatory Services"]
        SENASA["SENASA API"]
        StudBooks["Stud Book APIs"]
        UMA15["UMA-15"]
        UMA16["UMA-16"]
        CDN["CDN Provider"]
    end

    LG1 --> Gateway
    LG2 --> Gateway
    LG3 --> Gateway
    LG4 --> Gateway
    LG5 --> Gateway

    Gateway --> UMA1
    Gateway --> UMA2
    Gateway --> UMA3

    UMA1 --> CRUD
    UMA1 --> MultimediaSvc
    UMA1 --> JobSvc
    UMA1 --> CheckpointSvc
    UMA1 --> SHUGO
    UMA1 --> RedisAuth
    UMA1 --> PGPrimary
    UMA1 --> PGReplica
    UMA1 --> RedisCache
    UMA1 --> Kafka
    UMA1 --> SENASA
    UMA1 --> StudBooks
    UMA1 --> UMA15
    UMA1 --> UMA16
    UMA1 --> CDN
    UMA1 --> S3

    MultimediaSvc --> Multimedia
    Multimedia --> Parsers
    Multimedia --> Transformers

    note right of CRUD
        **CRUD+Multimedia+Async+Rollback Managers:**
        - FotoCoordinator
        - FileValidator
        - MetadataValidator
        - PhotoEncryptor
        - GPSEncryptor
        - ThumbnailGenerator
        - HashCalculator
        - DuplicateDetector
        - VersioningManager
        - DeletionManager
        - FallbackManager
    end note

    note right of MultimediaSvc
        **Multimedia Services:**
        - Parseo multi-formato
        - Transformacion EXIF
        - Generacion de miniaturas
    end note

    note right of JobSvc
        **Job Services:**
        - Procesamiento asincrono
        - Reintentos con backoff
        - Distributed locks
    end note

    note right of CheckpointSvc
        **Checkpoint Services:**
        - Recovery points
        - Progress tracking
        - Distributed locks
    end note

    note right of PGPrimary
        **CRUD+Multimedia+Async+Rollback Operations:**
        - INSERT fotos
        - INSERT foto_versiones
        - INSERT foto_miniaturas
        - INSERT foto_tags
        - INSERT consentimientos_geolocalizacion (append-only)
        - INSERT fotos_eliminadas
        - INSERT archivos_foto (append-only)
        - INSERT audit_entries (append-only)
        - Soft DELETE
        - Optimistic locking
    end note
```

### 3.2. Flujos de Datos Críticos para Performance

| Flujo | Componentes Involucrados | Latencia Target | Bottleneck Potencial |
|-------|--------------------------|-----------------|----------------------|
| **F01: Subida completa de foto** | Gateway → UMA → Multimedia → PG → KIZUSHI → NOTIFY | < 3500ms por 10 fotos | Parseo multi-formato |
| **F02: Parseo de archivo** | Multimedia → Parsers | < 500ms por 10MB | I/O intensivo |
| **F03: Extracción metadata EXIF** | Multimedia → Transformers | < 100ms por foto | Parsing complejo |
| **F04: Cifrado de foto** | UMA → Encryption Service | < 100ms por 10MB | CPU intensivo |
| **F05: Generación de miniaturas** | UMA → Thumbnail Generator | < 500ms por foto | Image processing |
| **F06: Cálculo hash perceptual** | UMA → Hash Perceptual Service | < 300ms por foto | Algoritmo complejo |
| **F07: Almacenamiento en CDN** | UMA → CDN | < 500ms por miniatura | Network I/O |
| **F08: Almacenamiento en S3 WORM** | UMA → S3 | < 2000ms por foto | Network I/O |
| **F09: Invalidación de CDN** | UMA → CDN | < 100ms | CDN API latency |
| **F10: Versionado de foto** | UMA → PG | < 2000ms | Transacción ACID |
| **F11: Eliminación con cuarentena** | UMA → PG → S3 | < 1000ms | Transacción ACID |
| **F12: Sellado PQC + LTV** | UMA → KIZUSHI → S3 | < 500ms | ML-DSA-65 signing |
| **F13: ZKP proof generation** | UMA → ZKP Service | < 500ms | ZKP computation |
| **F14: AES-256-GCM encryption** | UMA → Encryption Service | < 100ms por 10MB | Encryption overhead |
| **F15: Circuit breaker state check** | UMA → Redis | < 5ms | Redis latency |
| **F16: Optimistic lock check** | PG (SELECT version + UPDATE) | < 10ms | DB latency |
| **F17: Append-only write** | PG (INSERT + trigger) | < 20ms | Trigger overhead |
| **F18: Publicación de eventos** | UMA → Kafka | < 20ms | Kafka producer latency |
| **F19: Notificaciones regulatorias** | UMA → SENASA + Stud Books + NOTIFY | < 500ms | External API latency |
| **F20: Generación de secuencia de versiones** | UMA → Redis | < 10ms | Redis latency + lock |
| **F21: Job de reintento** | JobSvc → UMA | < 100ms | Scheduler overhead |
| **F22: Fallback a validación manual** | UMA → Ticket Service | < 100ms | Ticket creation |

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
| **Request handling** | < 3500ms/10 fotos | 1500ms | 2500ms | 3500ms | 100 req/s | < 0.1% |
| **CRUD+Multimedia+Async+Rollback logic** | < 3000ms/10 fotos | 1500ms | 2500ms | 3000ms | 100 req/s | < 0.1% |
| **Validation (input + business rules)** | < 50ms | 25ms | 45ms | 50ms | 5,000 req/s | < 0.01% |
| **Optimistic locking check** | < 10ms | 5ms | 8ms | 10ms | 10,000 ops/s | < 0.01% |
| **Event emission** | < 20ms | 10ms | 18ms | 20ms | 5,000 req/s | < 0.01% |
| **Response serialization** | < 5ms | 2ms | 4ms | 5ms | 20,000 req/s | < 0.01% |

### 4.3. Multimedia Services

| Service | Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|---------|--------|-----|-----|-----|------------|------------|
| **FileParser (JPEG)** | Parseo de archivo JPEG | < 200ms/10MB | 100ms | 180ms | 200ms | 50 MB/s | < 0.1% |
| **FileParser (PNG)** | Parseo de archivo PNG | < 300ms/10MB | 150ms | 270ms | 300ms | 33 MB/s | < 0.1% |
| **FileParser (HEIC)** | Parseo de archivo HEIC | < 500ms/10MB | 250ms | 450ms | 500ms | 20 MB/s | < 0.5% |
| **FileParser (WebP)** | Parseo de archivo WebP | < 250ms/10MB | 125ms | 225ms | 250ms | 40 MB/s | < 0.1% |
| **FileParser (TIFF)** | Parseo de archivo TIFF | < 400ms/10MB | 200ms | 360ms | 400ms | 25 MB/s | < 0.5% |
| **EXIFExtractor** | Extracción de metadata EXIF | < 100ms | 50ms | 90ms | 100ms | 1,000 ops/s | < 0.1% |
| **DataTransformer** | Transformación de datos | < 150ms/10 fotos | 75ms | 135ms | 150ms | 66 ops/s | < 0.5% |
| **MetadataSanitizer** | Sanitización de metadata | < 50ms/10 fotos | 25ms | 45ms | 50ms | 200 ops/s | < 0.1% |
| **MetadataValidator** | Validación de metadata | < 50ms/10 fotos | 25ms | 45ms | 50ms | 200 ops/s | < 0.1% |

### 4.4. Job Services

| Service | Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|---------|--------|-----|-----|-----|------------|------------|
| **ThumbnailGenerator** | Generación de miniaturas | < 500ms/foto | 250ms | 450ms | 500ms | 2 fotos/s | < 1% |
| **HashCalculator** | Cálculo de hash perceptual | < 300ms/foto | 150ms | 270ms | 300ms | 3 fotos/s | < 1% |
| **JobSchedulerService** | Programación de jobs | < 100ms | 50ms | 90ms | 100ms | 1,000 ops/s | < 0.01% |
| **JobExecutor** | Ejecución de job | < 5000ms | 2500ms | 4500ms | 5000ms | 20 jobs/min | < 1% |
| **RetryManager** | Gestión de reintentos | < 100ms | 50ms | 90ms | 100ms | 1,000 ops/s | < 0.01% |

### 4.5. Checkpoint Services

| Service | Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|---------|--------|-----|-----|-----|------------|------------|
| **CheckpointManager** | Guardado de checkpoint | < 100ms | 50ms | 90ms | 100ms | 1,000 ops/s | < 0.01% |
| **CheckpointRestorer** | Restauración de checkpoint | < 200ms | 100ms | 180ms | 200ms | 500 ops/s | < 0.01% |
| **CheckpointValidator** | Validación de checkpoint | < 50ms | 25ms | 45ms | 50ms | 2,000 ops/s | < 0.01% |

### 4.6. CRUD+Multimedia+Async+Rollback Managers

| Manager | Métrica | Target | p50 | p95 | p99 | Throughput |
|---------|---------|--------|-----|-----|-----|------------|
| **FotoCoordinator** | Subida de foto | < 3500ms/10 fotos | 1500ms | 2500ms | 3500ms | 30 ops/s |
| **FileValidator** | Validación de archivo | < 100ms | 50ms | 90ms | 100ms | 1,000 ops/s |
| **MetadataValidator** | Validación de metadata | < 50ms/10 fotos | 25ms | 45ms | 50ms | 200 ops/s |
| **PhotoEncryptor** | Cifrado de foto | < 100ms/10MB | 50ms | 90ms | 100ms | 1,000 ops/s |
| **GPSEncryptor** | Cifrado de GPS | < 100ms | 50ms | 90ms | 100ms | 1,000 ops/s |
| **ThumbnailGenerator** | Generación de miniaturas | < 500ms/foto | 250ms | 450ms | 500ms | 2 fotos/s |
| **HashCalculator** | Cálculo de hash | < 300ms/foto | 150ms | 270ms | 300ms | 3 fotos/s |
| **DuplicateDetector** | Detección de duplicadas | < 500ms/10 fotos | 250ms | 450ms | 500ms | 2 ops/s |
| **VersioningManager** | Versionado de foto | < 2000ms | 1000ms | 1800ms | 2000ms | 50 ops/s |
| **DeletionManager** | Eliminación con cuarentena | < 1000ms | 500ms | 900ms | 1000ms | 100 ops/s |
| **FallbackManager** | Manejo de fallbacks | < 100ms | 50ms | 90ms | 100ms | 1,000 ops/s |
| **NotificationService** | Notificaciones regulatorias | < 500ms | 250ms | 450ms | 500ms | 200 ops/s |
| **ScriptValidator** | Validación de script | < 500ms | 250ms | 450ms | 500ms | 200 ops/s |
| **ResolutionAssistant** | Asistencia en resolución | < 1000ms | 500ms | 900ms | 1000ms | 100 ops/s |
| **ErrorManager** | Gestión de errores | < 100ms | 50ms | 90ms | 100ms | 1,000 ops/s |
| **StatisticsCalculator** | Cálculo de estadísticas | < 500ms | 250ms | 
| **UMA15Integration** | Integración con UMA-15 | < 500ms | 250ms | 450ms | 500ms | 200 ops/s |
| **UMA16Integration** | Integración con UMA-16 | < 500ms | 250ms | 450ms | 500ms | 200 ops/s |

### 4.7. Regulatory Services (SENASA, Stud Books, UMA-15, UMA-16)

| Métrica | Target | p50 | p95 | p99 | Timeout | Fallback |
|---------|--------|-----|-----|-----|---------|----------|
| **SENASA validation** | < 2000ms | 1000ms | 1800ms | 2000ms | 2000ms | Job diferido |
| **Stud Book validation** | < 2000ms | 1000ms | 1800ms | 2000ms | 2000ms | Validación manual |
| **UMA-15 profile update** | < 500ms | 250ms | 450ms | 500ms | 1000ms | Buffer + retry |
| **UMA-16 visibility update** | < 500ms | 250ms | 450ms | 500ms | 1000ms | Buffer + retry |
| **Parallel validation (5 APIs)** | < 2000ms | 1500ms | 1800ms | 2000ms | 2000ms | 100 req/s |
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
| **INSERT (foto)** | < 10ms | 5ms | 8ms | 10ms | 2,000 qps | < 0.01% |
| **INSERT (foto_version)** | < 10ms | 5ms | 8ms | 10ms | 2,000 qps | < 0.01% |
| **INSERT (foto_miniatura)** | < 10ms | 5ms | 8ms | 10ms | 2,000 qps | < 0.01% |
| **INSERT (foto_tag)** | < 10ms | 5ms | 8ms | 10ms | 2,000 qps | < 0.01% |
| **INSERT (consentimiento append-only)** | < 15ms | 8ms | 12ms | 15ms | 1,500 qps | < 0.01% |
| **INSERT (archivo_foto append-only)** | < 15ms | 8ms | 12ms | 15ms | 1,500 qps | < 0.01% |
| **INSERT (audit_entry append-only)** | < 15ms | 8ms | 12ms | 15ms | 1,500 qps | < 0.01% |
| **UPDATE (with optimistic locking)** | < 15ms | 8ms | 12ms | 15ms | 1,500 qps | < 0.01% |
| **Soft DELETE** | < 10ms | 5ms | 8ms | 10ms | 2,000 qps | < 0.01% |
| **Optimistic lock conflict** | < 5ms | 2ms | 4ms | 5ms | 10,000 qps | < 0.01% |
| **State transition trigger** | < 2ms | 1ms | 2ms | 3ms | 5,000 tps | < 0.01% |
| **Encryption trigger (foto)** | < 5ms | 2ms | 4ms | 5ms | 2,000 tps | < 0.01% |
| **Encryption trigger (GPS)** | < 5ms | 2ms | 4ms | 5ms | 2,000 tps | < 0.01% |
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
| **Checkpoint save** | < 10ms | 5ms | 8ms | 10ms | 1,000 ops/s | < 0.1% |
| **Checkpoint restore** | < 20ms | 10ms | 18ms | 20ms | 500 ops/s | < 0.01% |
| **Job queue push** | < 5ms | 2ms | 4ms | 5ms | 2,000 ops/s | < 0.01% |
| **Job queue pop** | < 5ms | 2ms | 4ms | 5ms | 2,000 ops/s | < 0.01% |
| **Progress cache hit** | < 5ms | 2ms | 4ms | 5ms | 10,000 ops/s | < 0.01% |
| **Statistics cache hit** | < 5ms | 2ms | 4ms | 5ms | 10,000 ops/s | < 0.01% |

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

### 4.13. CDN (CloudFront / Cloudflare)

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Upload miniatura (150KB)** | < 500ms | 250ms | 450ms | 500ms | 2 ops/s | < 0.1% |
| **Upload miniatura (500KB)** | < 1000ms | 500ms | 900ms | 1000ms | 1 op/s | < 0.1% |
| **Upload miniatura (1MB)** | < 2000ms | 1000ms | 1800ms | 2000ms | 0.5 ops/s | < 0.1% |
| **Cache invalidation** | < 100ms | 50ms | 90ms | 100ms | 10 ops/s | < 0.01% |
| **Cache hit** | < 50ms | 25ms | 45ms | 50ms | 20 ops/s | < 0.01% |
| **Cache miss** | < 500ms | 250ms | 450ms | 500ms | 2 ops/s | < 0.1% |
| **Global distribution latency** | < 200ms | 100ms | 180ms | 200ms | 5 ops/s | < 0.01% |

### 4.14. S3 WORM (AWS S3 Object Lock)

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Upload foto (10MB)** | < 2000ms | 1000ms | 1800ms | 2000ms | 0.5 ops/s | < 0.1% |
| **Upload foto (50MB)** | < 5000ms | 2500ms | 4500ms | 5000ms | 0.2 ops/s | < 0.5% |
| **Upload miniatura (1MB)** | < 500ms | 250ms | 450ms | 500ms | 2 ops/s | < 0.1% |
| **Download foto (10MB)** | < 1000ms | 500ms | 900ms | 1000ms | 1 op/s | < 0.1% |
| **Object Lock activation** | < 100ms | 50ms | 90ms | 100ms | 10 ops/s | < 0.01% |
| **Retention policy application** | < 50ms | 25ms | 45ms | 50ms | 20 ops/s | < 0.01% |
| **Multipart upload (50MB)** | < 3000ms | 1500ms | 2700ms | 3000ms | 0.33 ops/s | < 0.5% |

---

## 5. Benchmarks por Operación CRUD+Multimedia+Async+Rollback

### 5.1. Operación: Subida Completa de Foto (POST /v1/fotos)

**Descripción:** Subida completa de una foto con parseo, validación, cifrado, almacenamiento, generación de miniaturas, cálculo de hash perceptual, detección de duplicadas, asociación con equino, aplicación de visibilidad, persistencia, audit trail, sellado PQC + LTV, notificaciones.

| Escenario | p50 | p95 | p99 | Throughput | Error Rate |
|-----------|-----|-----|-----|------------|------------|
| **Happy path (foto JPEG 10MB)** | 1500ms | 2500ms | 3500ms | 100 req/s | < 0.5% |
| **Happy path (foto PNG 10MB)** | 1800ms | 3000ms | 4000ms | 80 req/s | < 0.5% |
| **Happy path (foto HEIC 10MB)** | 2200ms | 3500ms | 4500ms | 60 req/s | < 1% |
| **Happy path (foto WebP 10MB)** | 1700ms | 2800ms | 3800ms | 90 req/s | < 0.5% |
| **Happy path (foto TIFF 10MB)** | 2000ms | 3200ms | 4200ms | 70 req/s | < 1% |
| **Con transformación custom** | 2000ms | 3200ms | 4200ms | 90 req/s | < 0.5% |
| **Con detección de duplicadas** | 1700ms | 2700ms | 3700ms | 95 req/s | < 0.5% |
| **Con fallback a asignación local** | 1600ms | 2600ms | 3600ms | 98 req/s | < 1% |
| **Con fallback a detección local** | 1650ms | 2650ms | 3650ms | 97 req/s | < 1% |
| **Con idempotency key (cache hit)** | 100ms | 200ms | 300ms | 1,000 req/s | < 0.01% |
| **Con regulatory cache hit** | 800ms | 1500ms | 1800ms | 400 req/s | < 0.5% |

**Breakdown de latencia (Happy Path con foto JPEG 10MB):**

| Fase | Duración p50 | Duración p95 | % del Total |
|------|--------------|--------------|-------------|
| **Autenticación (SHUGO)** | 25ms | 42ms | 1.7% |
| **Autorización (SHUGO)** | 25ms | 42ms | 1.7% |
| **Validación de archivo** | 50ms | 90ms | 3.3% |
| **Parseo de archivo** | 100ms | 180ms | 6.7% |
| **Extracción metadata EXIF** | 50ms | 90ms | 3.3% |
| **Sanitización metadata** | 25ms | 45ms | 1.7% |
| **Validación metadata** | 25ms | 45ms | 1.7% |
| **Validación GPS + consentimiento** | 50ms | 90ms | 3.3% |
| **Cifrado GPS (si aplica)** | 50ms | 90ms | 3.3% |
| **Cifrado foto** | 50ms | 90ms | 3.3% |
| **Almacenamiento en S3** | 1000ms | 1800ms | 40% |
| **Generación miniaturas** | 250ms | 450ms | 10% |
| **Almacenamiento miniaturas en CDN** | 250ms | 450ms | 10% |
| **Cálculo hash perceptual** | 150ms | 270ms | 6% |
| **Detección duplicadas** | 250ms | 450ms | 10% |
| **Asociación con equino** | 25ms | 45ms | 1.7% |
| **Aplicación visibilidad** | 25ms | 45ms | 1.7% |
| **Persistencia en BD** | 40ms | 70ms | 2.7% |
| **Creación audit entry** | 100ms | 180ms | 6.7% |
| **Sellado PQC + LTV** | 250ms | 450ms | 10% |
| **Emisión eventos** | 10ms | 15ms | 0.7% |
| **Notificaciones** | 250ms | 450ms | 10% |
| **Construcción response** | 5ms | 10ms | 0.3% |
| **TOTAL** | **1500ms** | **2500ms** | **100%** |

### 5.2. Operación: Cambio de Visibilidad (PATCH /v1/fotos/{id}/visibilidad)

| Escenario | p50 | p95 | p99 | Throughput | Error Rate |
|-----------|-----|-----|-----|------------|------------|
| **Cambio a pública** | 100ms | 180ms | 200ms | 1,000 req/s | < 0.1% |
| **Cambio a privada** | 150ms | 250ms | 300ms | 800 req/s | < 0.1% |
| **Cambio a restringida** | 150ms | 250ms | 300ms | 800 req/s | < 0.1% |
| **Con invalidación CDN** | 200ms | 350ms | 400ms | 500 req/s | < 0.1% |

### 5.3. Operación: Versionado de Foto (POST /v1/fotos/{id}/versionar)

| Escenario | p50 | p95 | p99 | Throughput | Error Rate |
|-----------|-----|-----|-----|------------|------------|
| **Versionado de 1 foto** | 1000ms | 1800ms | 2000ms | 100 ops/s | < 0.5% |
| **Versionado de 10 fotos** | 8000ms | 15000ms | 18000ms | 12 ops/s | < 1% |
| **Versionado de 100 fotos** | 70000ms | 120000ms | 150000ms | 1.4 ops/s | < 2% |
| **Versionado con distributed lock** | +100ms | +180ms | +200ms | — | — |
| **Versionado con snapshot creation** | +200ms | +350ms | +400ms | — | — |

### 5.4. Operación: Eliminación con Cuarentena (DELETE /v1/fotos/{id})

| Escenario | p50 | p95 | p99 | Throughput | Error Rate |
|-----------|-----|-----|-----|------------|------------|
| **Eliminación de 1 foto** | 500ms | 900ms | 1000ms | 200 ops/s | < 0.5% |
| **Eliminación de 10 fotos** | 4000ms | 7000ms | 8000ms | 25 ops/s | < 1% |
| **Eliminación de 100 fotos** | 35000ms | 60000ms | 70000ms | 3 ops/s | < 2% |
| **Eliminación con cuarentena 30 días** | +100ms | +180ms | +200ms | — | — |
| **Eliminación con job de limpieza** | +200ms | +350ms | +400ms | — | — |

### 5.5. Operación: Consulta de Progreso (GET /v1/fotos/{id}/progreso)

| Escenario | p50 | p95 | p99 | Throughput | Error Rate |
|-----------|-----|-----|-----|------------|------------|
| **Consulta simple (progreso)** | 50ms | 90ms | 100ms | 2,000 req/s | < 0.01% |
| **Consulta con miniaturas** | 100ms | 180ms | 200ms | 1,000 req/s | < 0.01% |
| **Consulta con estadísticas** | 150ms | 250ms | 300ms | 800 req/s | < 0.01% |
| **Consulta con cache hit** | 10ms | 18ms | 20ms | 10,000 req/s | < 0.01% |

### 5.6. Operación: Generación de Reporte (GET /v1/fotos/{id}/reporte)

| Escenario | p50 | p95 | p99 | Throughput | Error Rate |
|-----------|-----|-----|-----|------------|------------|
| **Reporte de estadísticas** | 500ms | 900ms | 1000ms | 200 req/s | < 0.1% |
| **Reporte de errores** | 600ms | 1000ms | 1200ms | 180 req/s | < 0.1% |
| **Reporte de duplicadas** | 700ms | 1100ms | 1300ms | 170 req/s | < 0.1% |
| **Reporte de fallbacks** | 800ms | 1200ms | 1500ms | 150 req/s | < 0.1% |
| **Reporte sellado con PQC** | 1000ms | 1800ms | 2000ms | 100 req/s | < 0.5% |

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

**Mitigación:** Rate limiting por foto (máx 2 requests simultáneos) + distributed lock opcional.

### 6.3. Optimizaciones de Optimistic Locking

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Indexed version field** | -50% check time | B-Tree index on `version` column |
| **Atomic UPDATE with WHERE** | -30% conflict rate | Single atomic operation |
| **Exponential backoff on retry** | -60% contention | 100ms, 200ms, 400ms, 800ms |
| **Rate limiting per foto** | -80% conflicts | Max 2 concurrent requests per ID |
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

### 7.3. Circuit Breakers Específicos de UC08

| Circuit Breaker | Threshold | Timeout | Fallback |
|-----------------|-----------|---------|----------|
| **CDN (distribución miniaturas)** | 5 fallos | 30s | S3 directo |
| **S3 WORM (almacenamiento fotos)** | 5 fallos | 30s | Queue local |
| **SENASA (notificación)** | 5 fallos | 30s | Notificación diferida |
| **Stud Books (notificación)** | 5 fallos | 30s | Notificación diferida |
| **UMA-15 (actualización perfil)** | 5 fallos | 30s | Buffer + retry |
| **UMA-16 (actualización visibilidad)** | 5 fallos | 30s | Buffer + retry |
| **KIZUSHI (sellado PQC)** | 5 fallos | 30s | Buffer + DLQ |
| **Hash Perceptual Service** | 5 fallos | 30s | Detección local |

### 7.4. Optimizaciones de Circuit Breaker

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Redis state caching** | -80% state check latency | Local cache with 1s TTL |
| **Batch failure counting** | -50% Redis writes | Count failures in memory, flush every 5s |
| **Async state updates** | No bloquea request | Fire-and-forget Redis updates |
| **Circuit breaker per endpoint** | Mejor granularidad | Separate breakers for CDN/S3/SENASA/StudBooks/UMA-15/UMA-16 |
| **Health check probing** | Detección temprana | Periodic health checks to external APIs |

---

## 8. Benchmarks de Parseo Multi-formato

### 8.1. Operaciones de Parseo por Formato

| Formato | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Parseo JPEG (1MB)** | < 200ms | 100ms | 180ms | 200ms | 50 ops/s | < 0.1% |
| **Parseo JPEG (10MB)** | < 1500ms | 750ms | 1350ms | 1500ms | 6.7 ops/s | < 0.1% |
| **Parseo JPEG (50MB)** | < 6000ms | 3000ms | 5400ms | 6000ms | 8.3 ops/s | < 0.1% |
| **Parseo PNG (1MB)** | < 300ms | 150ms | 270ms | 300ms | 33 ops/s | < 0.1% |
| **Parseo PNG (10MB)** | < 2500ms | 1250ms | 2250ms | 2500ms | 4 ops/s | < 0.1% |
| **Parseo PNG (50MB)** | < 12000ms | 6000ms | 10800ms | 12000ms | 4.2 ops/s | < 0.5% |
| **Parseo HEIC (1MB)** | < 500ms | 250ms | 450ms | 500ms | 20 ops/s | < 0.5% |
| **Parseo HEIC (10MB)** | < 4000ms | 2000ms | 3600ms | 4000ms | 2.5 ops/s | < 0.5% |
| **Parseo HEIC (50MB)** | < 18000ms | 9000ms | 16200ms | 18000ms | 2.8 ops/s | < 1% |
| **Parseo WebP (1MB)** | < 250ms | 125ms | 225ms | 250ms | 40 ops/s | < 0.1% |
| **Parseo WebP (10MB)** | < 2000ms | 1000ms | 1800ms | 2000ms | 5 ops/s | < 0.1% |
| **Parseo WebP (50MB)** | < 9000ms | 4500ms | 8100ms | 9000ms | 5.6 ops/s | < 0.5% |
| **Parseo TIFF (1MB)** | < 400ms | 200ms | 360ms | 400ms | 25 ops/s | < 0.5% |
| **Parseo TIFF (10MB)** | < 3000ms | 1500ms | 2700ms | 3000ms | 3.3 ops/s | < 0.5% |
| **Parseo TIFF (50MB)** | < 15000ms | 7500ms | 13500ms | 15000ms | 3.3 ops/s | < 1% |

### 8.2. Comparación de Formatos

| Formato | Velocidad Relativa | Complejidad | Uso de Memoria |
|---------|-------------------|-------------|----------------|
| **JPEG** | 🟢 Más rápido (1x) | Baja | Baja |
| **WebP** | 🟢 Rápido (1.3x) | Baja | Baja |
| **PNG** | 🟡 Medio (1.5x) | Media | Media |
| **TIFF** | 🟠 Lento (2x) | Alta | Alta |
| **HEIC** | 🔴 Más lento (3x) | Muy alta | Alta |

### 8.3. Optimizaciones de Parseo

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Streaming parsing** | -70% memory usage | Parsear en chunks |
| **Parallel parsing** | -50% latency | Parsear múltiples archivos en paralelo |
| **Format detection cache** | -30% detection time | Cache de detección de formato |
| **Schema validation** | -40% validation time | Validación de schema en streaming |
| **Lazy loading** | -60% initial load time | Cargar datos bajo demanda |

---

## 9. Benchmarks de Extracción de Metadata EXIF

### 9.1. Operaciones de Extracción

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Extracción metadata (1MB)** | < 100ms | 50ms | 90ms | 100ms | 1,000 ops/s | < 0.1% |
| **Extracción metadata (10MB)** | < 500ms | 250ms | 450ms | 500ms | 200 ops/s | < 0.1% |
| **Extracción metadata (50MB)** | < 2000ms | 1000ms | 1800ms | 2000ms | 50 ops/s | < 0.5% |
| **Extracción GPS** | < 50ms | 25ms | 45ms | 50ms | 2,000 ops/s | < 0.1% |
| **Extracción cámara** | < 30ms | 15ms | 27ms | 30ms | 3,300 ops/s | < 0.01% |
| **Extracción fecha** | < 20ms | 10ms | 18ms | 20ms | 5,000 ops/s | < 0.01% |
| **Extracción autor** | < 20ms | 10ms | 18ms | 20ms | 5,000 ops/s | < 0.01% |

### 9.2. Optimizaciones de Extracción

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Lazy extraction** | -30% initial time | Extraer solo campos necesarios |
| **Parallel extraction** | -50% total time | Extraer múltiples campos en paralelo |
| **Cache de extracciones** | -80% repeated extractions | Cache de extracciones comunes |
| **Streaming extraction** | -70% memory usage | Extraer en streaming |
| **Selective extraction** | -40% total time | Extraer solo campos relevantes |

---

## 10. Benchmarks de Cifrado AES-256-GCM

### 10.1. Operaciones de Cifrado

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Cifrado foto (1MB)** | < 10ms | 5ms | 8ms | 10ms | 10,000 ops/s | < 0.01% |
| **Cifrado foto (10MB)** | < 100ms | 50ms | 90ms | 100ms | 1,000 ops/s | < 0.01% |
| **Cifrado foto (50MB)** | < 500ms | 250ms | 450ms | 500ms | 200 ops/s | < 0.01% |
| **Descifrado foto (1MB)** | < 10ms | 5ms | 8ms | 10ms | 10,000 ops/s | < 0.01% |
| **Descifrado foto (10MB)** | < 100ms | 50ms | 90ms | 100ms | 1,000 ops/s | < 0.01% |
| **Descifrado foto (50MB)** | < 500ms | 250ms | 450ms | 500ms | 200 ops/s | < 0.01% |
| **Cifrado GPS** | < 5ms | 2ms | 4ms | 5ms | 20,000 ops/s | < 0.01% |
| **Descifrado GPS** | < 5ms | 2ms | 4ms | 5ms | 20,000 ops/s | < 0.01% |

### 10.2. Impacto de Cifrado en Performance

| Operación | Sin Cifrado | Con Cifrado AES-256-GCM | Overhead |
|-----------|-------------|-------------------------|----------|
| **Upload foto 10MB** | 1000ms | 1100ms | +10% |
| **Download foto 10MB** | 500ms | 550ms | +10% |
| **Storage usage** | 10MB | 10.5MB | +5% |
| **CPU usage** | 10% | 15% | +50% |

### 10.3. Optimizaciones de Cifrado

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Hardware acceleration** | -70% encryption time | AES-NI instructions |
| **Parallel encryption** | -50% total time | Encrypt chunks in parallel |
| **Key caching** | -30% key retrieval time | Cache keys in memory |
| **Batch encryption** | -40% per-item time | Encrypt multiple items in batch |
| **Compression before encryption** | -20% storage + time | Compress data first |

---

## 11. Benchmarks de Generación de Miniaturas

### 11.1. Operaciones de Generación

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Generación miniatura small (150px)** | < 100ms | 50ms | 90ms | 100ms | 10 ops/s | < 0.1% |
| **Generación miniatura medium (500px)** | < 200ms | 100ms | 180ms | 200ms | 5 ops/s | < 0.1% |
| **Generación miniatura large (1000px)** | < 300ms | 150ms | 270ms | 300ms | 3.3 ops/s | < 0.1% |
| **Generación 3 miniaturas en paralelo** | < 350ms | 175ms | 315ms | 350ms | 2.9 ops/s | < 0.5% |
| **Generación miniatura JPEG** | < 150ms | 75ms | 135ms | 150ms | 6.7 ops/s | < 0.1% |
| **Generación miniatura PNG** | < 250ms | 125ms | 225ms | 250ms | 4 ops/s | < 0.1% |
| **Generación miniatura WebP** | < 200ms | 100ms | 180ms | 200ms | 5 ops/s | < 0.1% |

### 11.2. Escalabilidad de Generación de Miniaturas

| Batch Size | Concurrent Workers | Total Time | Throughput | Resource Usage |
|------------|-------------------|------------|------------|----------------|
| **10 fotos** | 10 | 350ms | 28 fotos/s | CPU: 30%, Memory: 2GB |
| **100 fotos** | 10 | 3500ms | 28 fotos/s | CPU: 40%, Memory: 3GB |
| **1000 fotos** | 20 | 35000ms | 28 fotos/s | CPU: 60%, Memory: 6GB |
| **10000 fotos** | 20 | 350000ms | 28 fotos/s | CPU: 70%, Memory: 8GB |
| **100000 fotos** | 50 | 3500000ms | 28 fotos/s | CPU: 90%, Memory: 16GB |

### 11.3. Optimizaciones de Generación

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Parallel generation** | -70% total time | Promise.all with max concurrency |
| **Batch caching** | -50% generation time | Cache de miniaturas generadas |
| **Progressive batch size** | -30% memory usage | Start small, scale up |
| **Async generation** | No bloquea request | Background job processing |
| **Distributed workers** | -80% total time | Multiple job processors |

---

## 12. Benchmarks de Hash Perceptual

### 12.1. Operaciones de Hash

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Cálculo pHash (1MB)** | < 150ms | 75ms | 135ms | 150ms | 6.7 ops/s | < 0.1% |
| **Cálculo pHash (10MB)** | < 300ms | 150ms | 270ms | 300ms | 3.3 ops/s | < 0.1% |
| **Cálculo pHash (50MB)** | < 1000ms | 500ms | 900ms | 1000ms | 1 op/s | < 0.5% |
| **Cálculo dHash (1MB)** | < 100ms | 50ms | 90ms | 100ms | 10 ops/s | < 0.1% |
| **Cálculo dHash (10MB)** | < 200ms | 100ms | 180ms | 200ms | 5 ops/s | < 0.1% |
| **Cálculo dHash (50MB)** | < 700ms | 350ms | 630ms | 700ms | 1.4 ops/s | < 0.5% |
| **Comparación de hashes** | < 5ms | 2ms | 4ms | 5ms | 200 ops/s | < 0.01% |
| **Detección de duplicadas** | < 500ms/10 fotos | 250ms | 450ms | 500ms | 2 ops/s | < 0.5% |

### 12.2. Comparación: pHash vs dHash

| Algoritmo | Latencia | Precisión | Throughput | Fallback |
|-----------|----------|-----------|------------|----------|
| **pHash** | 300ms/foto | 95% | 3.3 fotos/s | dHash |
| **dHash** | 200ms/foto | 90% | 5 fotos/s | Local |
| **Híbrido** | 250ms/foto | 93% | 4 fotos/s | — |

### 12.3. Optimizaciones de Hash

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Batch detection** | -70% latency | Detectar duplicadas en lotes |
| **Index optimization** | -50% query time | Índices específicos para detección |
| **Cache de detecciones** | -80% repeated detections | Cache de detecciones previas |
| **Async detection** | No bloquea request | Detección en background |
| **ML model caching** | -30% inference time | Cache de modelos ML |

---

## 13. Benchmarks de CDN

### 13.1. Operaciones de CDN

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Upload miniatura (150KB)** | < 500ms | 250ms | 450ms | 500ms | 2 ops/s | < 0.1% |
| **Upload miniatura (500KB)** | < 1000ms | 500ms | 900ms | 1000ms | 1 op/s | < 0.1% |
| **Upload miniatura (1MB)** | < 2000ms | 1000ms | 1800ms | 2000ms | 0.5 ops/s | < 0.1% |
| **Cache invalidation** | < 100ms | 50ms | 90ms | 100ms | 10 ops/s | < 0.01% |
| **Cache hit** | < 50ms | 25ms | 45ms | 50ms | 20 ops/s | < 0.01% |
| **Cache miss** | < 500ms | 250ms | 450ms | 500ms | 2 ops/s | < 0.1% |
| **Global distribution latency** | < 200ms | 100ms | 180ms | 200ms | 5 ops/s | < 0.01% |

### 13.2. CDN Cache Hit Rate

| Escenario | Cache Hit Rate | Avg Latency | p95 Latency |
|-----------|----------------|-------------|-------------|
| **Cold cache (0% hit rate)** | 0% | 500ms | 1000ms |
| **Warm cache (50% hit rate)** | 50% | 275ms | 550ms |
| **Hot cache (90% hit rate)** | 90% | 95ms | 190ms |
| **Perfect cache (100% hit rate)** | 100% | 50ms | 100ms |

### 13.3. Estrategia para Maximizar Cache Hit Rate

1. **Pre-warming:** Cargar miniaturas frecuentes en cache antes de picos de tráfico
2. **TTL dinámico:** Ajustar TTL basado en frecuencia de acceso
3. **Cache-aside pattern:** Leer de cache, si miss, leer de S3 y populate cache
4. **Write-through:** Escribir en cache y S3 simultáneamente
5. **Invalidación selectiva:** Invalidar solo caches afectados por cambios
6. **Regulatory cache:** TTL largo (24h) para validaciones regulatorias
7. **Circuit breaker cache:** TTL corto (60s) para estados de circuit breaker
8. **Checkpoint cache:** TTL medio (1h) para checkpoints
9. **Job queue cache:** TTL corto (5min) para jobs en cola
10. **Progress cache:** TTL muy corto (10s) para progreso en tiempo real

---

## 14. Benchmarks de S3 WORM

### 14.1. Operaciones de S3

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Upload foto (10MB)** | < 2000ms | 1000ms | 1800ms | 2000ms | 0.5 ops/s | < 0.1% |
| **Upload foto (50MB)** | < 5000ms | 2500ms | 4500ms | 5000ms | 0.2 ops/s | < 0.5% |
| **Upload miniatura (1MB)** | < 500ms | 250ms | 450ms | 500ms | 2 ops/s | < 0.1% |
| **Download foto (10MB)** | < 1000ms | 500ms | 900ms | 1000ms | 1 op/s | < 0.1% |
| **Object Lock activation** | < 100ms | 50ms | 90ms | 100ms | 10 ops/s | < 0.01% |
| **Retention policy application** | < 50ms | 25ms | 45ms | 50ms | 20 ops/s | < 0.01% |
| **Multipart upload (50MB)** | < 3000ms | 1500ms | 2700ms | 3000ms | 0.33 ops/s | < 0.5% |

### 14.2. S3 Storage Costs

| Tipo de Dato | Tamaño Promedio | Costo por GB/mes | Costo Mensual (1000 fotos) |
|--------------|-----------------|------------------|----------------------------|
| **Fotos originales** | 10MB | $0.023 | $230 |
| **Miniaturas** | 1MB | $0.023 | $23 |
| **LTV Archives** | 50KB | $0.023 | $1.15 |
| **Metadata** | 5KB | $0.023 | $0.115 |
| **Total** | ~11MB | $0.023 | ~$254 |

### 14.3. Optimizaciones de S3

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Multipart upload** | -60% upload time | Upload en partes paralelas |
| **S3 Transfer Acceleration** | -50% global upload time | AWS edge locations |
| **Intelligent-Tiering** | -40% storage costs | Auto-tiering based on access |
| **Lifecycle policies** | -30% long-term costs | Auto-archive old data |
| **S3 Batch Operations** | -80% bulk operation time | Batch processing |

---

## 15. Benchmarks de Versionado

### 15.1. Operaciones de Versionado

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Versionado de 1 foto** | < 2000ms | 1000ms | 1800ms | 2000ms | 50 ops/s | < 0.5% |
| **Versionado de 10 fotos** | < 15000ms | 7500ms | 13500ms | 15000ms | 6.7 ops/s | < 1% |
| **Versionado de 100 fotos** | < 120000ms | 60000ms | 108000ms | 120000ms | 0.83 ops/s | < 2% |
| **Snapshot creation** | < 200ms | 100ms | 180ms | 200ms | 500 ops/s | < 0.1% |
| **Snapshot restoration** | < 300ms | 150ms | 270ms | 300ms | 333 ops/s | < 0.1% |
| **Distributed lock acquire** | < 100ms | 50ms | 90ms | 100ms | 1,000 ops/s | < 0.1% |
| **Distributed lock release** | < 50ms | 25ms | 45ms | 50ms | 2,000 ops/s | < 0.01% |

### 15.2. Versionado por Tipo de Entidad

| Tipo de Entidad | Tiempo por Registro | Throughput | Complejidad |
|-----------------|---------------------|------------|-------------|
| **Foto** | < 10ms | 100 ops/s | Baja |
| **FotoVersion** | < 15ms | 66 ops/s | Media |
| **FotoMiniatura** | < 20ms | 50 ops/s | Alta |
| **MetadataEXIF** | < 10ms | 100 ops/s | Baja |
| **UbicacionGPS** | < 5ms | 200 ops/s | Muy baja |
| **ConsentimientoGeolocalizacion** | < 15ms | 66 ops/s | Media |

### 15.3. Optimizaciones de Versionado

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Batch versioning** | -60% total time | Versionar múltiples registros en lote |
| **Snapshot caching** | -50% snapshot creation | Cache de snapshots |
| **Async versioning** | No bloquea request | Versionado en background |
| **Distributed versioning** | -80% total time | Versionado distribuido |
| **Progressive versioning** | -30% memory usage | Versionado progresivo |

---

## 16. Benchmarks de Eliminación con Cuarentena

### 16.1. Operaciones de Eliminación

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Eliminación de 1 foto** | < 500ms | 250ms | 450ms | 500ms | 200 ops/s | < 0.5% |
| **Eliminación de 10 fotos** | < 4000ms | 2000ms | 3600ms | 4000ms | 25 ops/s | < 1% |
| **Eliminación de 100 fotos** | < 35000ms | 17500ms | 31500ms | 35000ms | 3 ops/s | < 2% |
| **Eliminación de 1000 fotos** | < 300000ms | 150000ms | 270000ms | 300000ms | 0.33 ops/s | < 5% |
| **Cuarentena activation** | < 100ms | 50ms | 90ms | 100ms | 1,000 ops/s | < 0.1% |
| **Cuarentena expiration** | < 50ms | 25ms | 45ms | 50ms | 2,000 ops/s | < 0.01% |
| **Restauración desde cuarentena** | < 300ms | 150ms | 270ms | 300ms | 333 ops/s | < 0.1% |

### 16.2. Eliminación por Tipo de Entidad

| Tipo de Entidad | Tiempo por Registro | Throughput | Complejidad |
|-----------------|---------------------|------------|-------------|
| **Foto** | < 10ms | 100 ops/s | Baja |
| **FotoVersion** | < 15ms | 66 ops/s | Media |
| **FotoMiniatura** | < 20ms | 50 ops/s | Alta |
| **FotoTag** | < 10ms | 100 ops/s | Baja |
| **ConsentimientoGeolocalizacion** | < 5ms | 200 ops/s | Muy baja |
| **AuditEntry** | < 5ms | 200 ops/s | Muy baja |

### 16.3. Optimizaciones de Eliminación

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Batch deletion** | -60% total time | Eliminar múltiples registros en lote |
| **Async deletion** | No bloquea request | Eliminación en background |
| **Soft delete** | -30% storage usage | Marcar como eliminado, no borrar físicamente |
| **Quarantine optimization** | -50% quarantine time | Optimizar bucket de cuarentena |
| **Progressive deletion** | -40% memory usage | Eliminación progresiva |

---

## 17. Benchmarks Criptográficos (ZKP + PQC + LTV + AES-256-GCM)

### 17.1. Algoritmos Criptográficos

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

### 17.2. Impacto de ZKP en Performance

**Comparación: Sin ZKP vs. Con ZKP**

| Operación | Sin ZKP | Con ZKP (zk-SNARK) | Con ZKP (zk-STARK) | Overhead |
|-----------|---------|-------------------|-------------------|----------|
| **Photo processing** | 50ms | 300ms | 550ms | +500% / +1000% |
| **Total verification latency** | 2500ms | 2750ms | 3000ms | +10% / +20% |
| **Throughput** | 50 req/s | 40 req/s | 30 req/s | -20% / -40% |

**Estrategia de mitigación:**

1. **ZKP solo para fotos sensibles** (no para todos)
2. **Batch proof generation** (múltiples fotos en un solo proof)
3. **Async proof verification** (no bloquea response)
4. **Proof caching** (reuse proofs for identical data)

### 17.3. Impacto de PQC en Performance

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

### 17.4. LTV Archive Performance

| Operación | Time (p50) | Time (p95) | Time (p99) |
|-----------|------------|------------|------------|
| **LTV Archive creation** | 100ms | 180ms | 200ms |
| **LTV Archive verification** | 50ms | 90ms | 100ms |
| **LTV Archive retrieval** | 200ms | 400ms | 500ms |
| **LTV Archive renewal (5 years)** | 300ms | 600ms | 800ms |

---

## 18. Benchmarks de Jobs de Reintento

### 18.1. Operaciones de Jobs de Reintento

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Job scheduling** | < 50ms | 25ms | 45ms | 50ms | 2,000 ops/s | < 0.01% |
| **Job execution** | < 1000ms | 500ms | 900ms | 1000ms | 100 ops/s | < 1% |
| **Job retry** | < 500ms | 250ms | 450ms | 500ms | 200 ops/s | < 1% |
| **Job cancellation** | < 50ms | 25ms | 45ms | 50ms | 2,000 ops/s | < 0.01% |
| **Job status check** | < 10ms | 5ms | 8ms | 10ms | 10,000 ops/s | < 0.01% |

### 18.2. Escalabilidad de Jobs de Reintento

| Batch Size | Concurrent Workers | Total Time | Throughput | Resource Usage |
|------------|-------------------|------------|------------|----------------|
| **50 jobs** | 10 | 5s | 10 jobs/s | CPU: 30%, Memory: 2GB |
| **100 jobs** | 10 | 10s | 10 jobs/s | CPU: 40%, Memory: 3GB |
| **500 jobs** | 20 | 50s | 10 jobs/s | CPU: 60%, Memory: 6GB |
| **1000 jobs** | 20 | 100s | 10 jobs/s | CPU: 70%, Memory: 8GB |
| **5000 jobs** | 50 | 500s | 10 jobs/s | CPU: 90%, Memory: 16GB |

### 18.3. Exponential Backoff Performance

| Intento | Delay | Total Time | Success Rate |
|---------|-------|------------|--------------|
| **1** | 1 min | 1 min | 60% |
| **2** | 5 min | 6 min | 75% |
| **3** | 15 min | 21 min | 85% |
| **4** | 1 h | 1h 21min | 92% |
| **5** | 6 h | 7h 21min | 95% |
| **6+** | 24 h | 31h 21min | 97% |

### 18.4. Optimizaciones de Jobs de Reintento

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Parallel job execution** | -70% total time | Promise.all with max concurrency |
| **Job caching** | -50% scheduling time | Cache scheduled jobs in Redis |
| **Batch job processing** | -60% execution time | Process multiple jobs in batch |
| **Async job execution** | No bloquea scheduling | Background job execution |
| **Distributed workers** | -80% total time | Multiple job processors |
| **Progressive batch size** | -30% memory usage | Start small, scale up |

---

## 19. Benchmarks de Append-Only Tables

### 19.1. Operaciones de Escritura Append-Only

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **INSERT consentimientos_geolocalizacion** | < 15ms | 8ms | 12ms | 15ms | 1,500 ops/s | < 0.01% |
| **INSERT archivos_foto** | < 15ms | 8ms | 12ms | 15ms | 1,500 ops/s | < 0.01% |
| **INSERT audit_entries** | < 15ms | 8ms | 12ms | 15ms | 1,500 ops/s | < 0.01% |
| **Trigger execution (append-only)** | < 2ms | 1ms | 2ms | 3ms | 5,000 ops/s | < 0.01% |
| **Batch INSERT (5 rows)** | < 50ms | 25ms | 45ms | 50ms | 500 ops/s | < 0.01% |
| **Batch INSERT (10 rows)** | < 80ms | 40ms | 70ms | 80ms | 300 ops/s | < 0.01% |
| **Total append-only writes** | < 30ms | 15ms | 25ms | 30ms | 1,000 ops/s | < 0.01% |

### 19.2. Optimizaciones de Append-Only Tables

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Batch inserts** | -40% latency | Multiple INSERTs in single transaction |
| **Partitioning by date** | -30% query time | Monthly partitions for old data |
| **Index optimization** | -50% query time | Partial indexes for active records |
| **Trigger optimization** | -20% overhead | Minimal trigger logic, async logging |
| **Write-ahead logging** | -30% write latency | WAL optimization |

---

## 20. Benchmarks de Base de Datos

### 20.1. PostgreSQL Benchmarks

**Herramienta:** pgbench

**Configuración de prueba:**

```bash
# Inicializar base de datos de prueba
pgbench -i -s 100 hayate_benchmark

# Ejecutar benchmark (read-only)
pgbench -c 50 -j 4 -T 300 -R 100 -n hayate_benchmark

# Ejecutar benchmark (CRUD+Multimedia+Async+Rollback operations)
pgbench -c 50 -j 4 -T 300 -R 50 hayate_benchmark
```

**Resultados esperados:**

| Escenario | TPS | Latency avg | Latency p95 | Latency p99 |
|-----------|-----|-------------|-------------|-------------|
| **Read-only (simple SELECT)** | 5,000 tps | 10ms | 15ms | 20ms |
| **Read-only (audit trail con filtros)** | 1,000 tps | 50ms | 90ms | 100ms |
| **CRUD+Multimedia INSERT (foto)** | 2,000 tps | 10ms | 15ms | 20ms |
| **CRUD+Multimedia INSERT (foto_version)** | 2,000 tps | 10ms | 15ms | 20ms |
| **CRUD+Multimedia INSERT (foto_miniatura)** | 2,000 tps | 10ms | 15ms | 20ms |
| **CRUD+Multimedia INSERT (foto_tag)** | 2,000 tps | 10ms | 15ms | 20ms |
| **CRUD+Multimedia INSERT (consentimiento append-only)** | 1,500 tps | 15ms | 25ms | 30ms |
| **CRUD+Multimedia INSERT (archivo_foto append-only)** | 1,500 tps | 15ms | 25ms | 30ms |
| **CRUD+Multimedia INSERT (audit_entry append-only)** | 1,500 tps | 15ms | 25ms | 30ms |
| **CRUD+Multimedia UPDATE (with optimistic locking)** | 1,500 tps | 15ms | 25ms | 30ms |
| **CRUD+Multimedia Soft DELETE** | 2,000 tps | 10ms | 15ms | 20ms |
| **Append-only INSERT (consentimientos)** | 1,500 tps | 15ms | 25ms | 30ms |
| **Append-only INSERT (archivos_foto)** | 1,500 tps | 15ms | 25ms | 30ms |
| **Append-only INSERT (audit_entries)** | 1,500 tps | 15ms | 25ms | 30ms |
| **Batch INSERT (5 rows)** | 500 tps | 50ms | 90ms | 100ms |
| **Optimistic locking conflict** | 1,500 tps | 15ms | 25ms | 30ms |
| **State transition trigger** | 5,000 tps | 2ms | 3ms | 5ms |
| **Encryption trigger (foto)** | 2,000 tps | 5ms | 8ms | 10ms |
| **Encryption trigger (GPS)** | 2,000 tps | 5ms | 8ms | 10ms |

### 20.2. Query Performance Benchmarks

| Query | Plan | Rows | Time (p50) | Time (p95) | Index Used |
|-------|------|------|------------|------------|------------|
| **SELECT * FROM fotos WHERE id = $1** | Index Scan | 1 | 2ms | 4ms | idx_fotos_pkey |
| **SELECT * FROM fotos WHERE equino_id = $1 AND deleted_at IS NULL** | Index Scan | 100 | 10ms | 20ms | idx_fotos_equino |
| **SELECT * FROM foto_versiones WHERE foto_id = $1** | Index Scan | 10 | 5ms | 10ms | idx_versiones_foto |
| **SELECT * FROM foto_miniaturas WHERE foto_id = $1 AND tamano = $2** | Index Scan | 1 | 3ms | 6ms | idx_miniaturas_foto_tamano |
| **SELECT * FROM foto_tags WHERE foto_id = $1** | Index Scan | 10 | 5ms | 10ms | idx_tags_foto |
| **SELECT * FROM consentimientos_geolocalizacion WHERE foto_id = $1 AND estado = $2** | Index Scan | 1 | 5ms | 10ms | idx_consentimientos_foto_estado |
| **SELECT * FROM fotos_eliminadas WHERE foto_id = $1** | Index Scan | 1 | 3ms | 6ms | idx_eliminadas_foto |
| **SELECT * FROM archivos_foto WHERE checksum = $1** | Index Scan | 1 | 2ms | 4ms | idx_archivos_checksum |
| **SELECT * FROM audit_entries WHERE recurso = $1 ORDER BY fecha DESC LIMIT 100** | Index Scan | 100 | 50ms | 90ms | idx_audit_recurso_fecha |
| **UPDATE fotos SET estado = $1, version = version + 1 WHERE id = $2 AND version = $3** | Index Scan + Update | 1 | 15ms | 25ms | idx_fotos_pkey + optimistic locking |

### 20.3. Optimizaciones de Query

**Antes de optimización:**

```sql
-- Query lenta: 500ms
SELECT f.*, fv.*, fm.*, ft.*, fg.*, fe.*, af.*, me.*, ug.*, hp.*, cf.*, vf.*
FROM uma.fotos f
LEFT JOIN uma.foto_versiones fv ON f.id = fv.foto_id
LEFT JOIN uma.foto_miniaturas fm ON f.id = fm.foto_id
LEFT JOIN uma.foto_tags ft ON f.id = ft.foto_id
LEFT JOIN uma.consentimientos_geolocalizacion fg ON f.id = fg.foto_id
LEFT JOIN uma.fotos_eliminadas fe ON f.id = fe.foto_id
LEFT JOIN uma.archivos_foto af ON f.archivo_id = af.id
LEFT JOIN uma.metadata_exif me ON f.metadata_id = me.id
LEFT JOIN uma.ubicaciones_gps ug ON f.ubicacion_id = ug.id
LEFT JOIN uma.hashes_perceptuales hp ON f.hash_perceptual_id = hp.id
LEFT JOIN uma.checksums_foto cf ON f.checksum_id = cf.id
LEFT JOIN uma.visibilidades_foto vf ON f.visibilidad_id = vf.id
WHERE f.tenant_id = 'tenant-123-uuid'
ORDER BY f.created_at DESC;
```

**Después de optimización:**

```sql
-- Query optimizada: 50ms
WITH tenant_fotos AS (
    SELECT id, archivo_id, metadata_id, ubicacion_id, hash_perceptual_id, 
           checksum_id, visibilidad_id, estado, created_at
    FROM uma.fotos
    WHERE tenant_id = 'tenant-123-uuid' AND deleted_at IS NULL
),
foto_versiones AS (
    SELECT foto_id, COUNT(*) as total_versiones
    FROM uma.foto_versiones
    WHERE foto_id IN (SELECT id FROM tenant_fotos)
    GROUP BY foto_id
),
foto_miniaturas AS (
    SELECT foto_id, COUNT(*) as total_miniaturas
    FROM uma.foto_miniaturas
    WHERE foto_id IN (SELECT id FROM tenant_fotos)
    GROUP BY foto_id
),
foto_progreso AS (
    SELECT foto_id, porcentaje, miniaturas_procesadas
    FROM uma.progreso_fotos
    WHERE foto_id IN (SELECT id FROM tenant_fotos)
)
SELECT 
    tf.*,
    fv.total_versiones,
    fm.total_miniaturas,
    fp.porcentaje,
    fp.miniaturas_procesadas
FROM tenant_fotos tf
LEFT JOIN foto_versiones fv ON tf.id = fv.foto_id
LEFT JOIN foto_miniaturas fm ON tf.id = fm.foto_id
LEFT JOIN foto_progreso fp ON tf.id = fp.foto_id
ORDER BY tf.created_at DESC;
```

**Mejora:** 500ms → 50ms (10x faster)

---

## 21. Benchmarks de Cache (Redis)

### 21.1. Redis Benchmarks

**Herramienta:** redis-benchmark

**Configuración de prueba:**

```bash
# Benchmark de operaciones básicas
redis-benchmark -h redis-cache -p 6379 -c 100 -n 100000 -t get,set

# Benchmark de operaciones con JSON
redis-benchmark -h redis-cache -p 6379 -c 100 -n 100000 -t get,set -d 5120

# Benchmark de operaciones específicas de UC08
redis-benchmark -h redis-cache -p 6379 -c 100 -n 10000 -t get,set -d 10240
```

**Resultados esperados:**

| Operación | Ops/sec | Latency avg | Latency p95 | Latency p99 |
|-----------|---------|-------------|-------------|-------------|
| **SET (simple key)** | 80,000 ops/s | 1.2ms | 1.8ms | 2.5ms |
| **GET (simple key)** | 90,000 ops/s | 1.0ms | 1.5ms | 2.0ms |
| **SET (5KB JSON)** | 50,000 ops/s | 2.0ms | 3.0ms | 4.0ms |
| **GET (5KB JSON)** | 60,000 ops/s | 1.5ms | 2.5ms | 3.5ms |
| **SET (10KB JSON - Foto)** | 30,000 ops/s | 3.0ms | 5.0ms | 7.0ms |
| **GET (10KB JSON - Foto)** | 40,000 ops/s | 2.5ms | 4.0ms | 6.0ms |
| **DEL (simple key)** | 85,000 ops/s | 1.1ms | 1.7ms | 2.3ms |
| **EXPIRE** | 80,000 ops/s | 1.2ms | 1.8ms | 2.5ms |
| **TTL** | 85,000 ops/s | 1.1ms | 1.7ms | 2.3ms |
| **Circuit breaker state check** | 100,000 ops/s | 0.8ms | 1.2ms | 1.8ms |
| **Distributed lock acquire** | 20,000 ops/s | 5.0ms | 8.0ms | 10.0ms |
| **Distributed lock release** | 30,000 ops/s | 3.0ms | 5.0ms | 7.0ms |
| **Checkpoint save** | 25,000 ops/s | 4.0ms | 7.0ms | 9.0ms |
| **Checkpoint restore** | 25,000 ops/s | 4.0ms | 7.0ms | 9.0ms |
| **Job queue push** | 40,000 ops/s | 2.5ms | 4.0ms | 6.0ms |
| **Job queue pop** | 40,000 ops/s | 2.5ms | 4.0ms | 6.0ms |
| **Progress cache hit** | 80,000 ops/s | 1.2ms | 1.8ms | 2.5ms |
| **Statistics cache hit** | 80,000 ops/s | 1.2ms | 1.8ms | 2.5ms |

### 21.2. Cache Hit Rate Benchmarks

| Escenario | Cache Hit Rate | Avg Latency | p95 Latency |
|-----------|----------------|-------------|-------------|
| **Cold cache (0% hit rate)** | 0% | 50ms | 100ms |
| **Warm cache (50% hit rate)** | 50% | 25ms | 50ms |
| **Hot cache (90% hit rate)** | 90% | 10ms | 20ms |
| **Perfect cache (100% hit rate)** | 100% | 5ms | 10ms |

### 21.3. Estrategia para Maximizar Cache Hit Rate

1. **Pre-warming:** Cargar datos frecuentes en cache antes de picos de tráfico
2. **TTL dinámico:** Ajustar TTL basado en frecuencia de acceso
3. **Cache-aside pattern:** Leer de cache, si miss, leer de DB y populate cache
4. **Write-through:** Escribir en cache y DB simultáneamente
5. **Invalidación selectiva:** Invalidar solo caches afectados por cambios
6. **Regulatory cache:** TTL largo (24h) para validaciones regulatorias
7. **Circuit breaker cache:** TTL corto (60s) para estados de circuit breaker
8. **Checkpoint cache:** TTL medio (1h) para checkpoints
9. **Job queue cache:** TTL corto (5min) para jobs en cola
10. **Progress cache:** TTL muy corto (10s) para progreso en tiempo real

---

## 22. Benchmarks de Event Streaming (Kafka)

### 22.1. Kafka Producer Benchmarks

**Herramienta:** kafka-producer-perf-test

**Configuración de prueba:**

```bash
kafka-producer-perf-test \
  --topic uma.foto.subida \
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

### 22.2. Kafka Consumer Benchmarks

**Resultados esperados:**

| Configuración | Throughput | Latency avg | Consumer Lag |
|---------------|------------|-------------|--------------|
| **1 consumer, 1 partition** | 10,000 msg/s | 50ms | 100 msgs |
| **3 consumers, 3 partitions** | 30,000 msg/s | 30ms | 50 msgs |
| **6 consumers, 6 partitions** | 50,000 msg/s | 20ms | 20 msgs |
| **12 consumers, 12 partitions** | 80,000 msg/s | 15ms | 10 msgs |

### 22.3. End-to-End Latency

| Escenario | Producer → Consumer Latency |
|-----------|----------------------------|
| **Single message, no batching** | 50ms p95 |
| **Batched messages (100 msgs)** | 100ms p95 |
| **With compression (lz4)** | 120ms p95 |
| **With acks=all** | 150ms p95 |
| **Cross-region replication** | 500ms p95 |

### 22.4. Topics Específicos de UC08

| Topic | Partitions | Replication | Retention | Throughput Target |
|-------|------------|-------------|-----------|-------------------|
| **uma.foto.subida** | 12 | 3 | 30 días | 1,000 msg/s |
| **uma.foto.eliminada** | 6 | 3 | 30 días | 500 msg/s |
| **uma.foto.visibilidad** | 6 | 3 | 30 días | 500 msg/s |
| **uma.foto.versionada** | 6 | 3 | 30 días | 500 msg/s |
| **uma.foto.duplicada** | 6 | 3 | 30 días | 500 msg/s |
| **uma.foto.geolocalizacion** | 3 | 3 | 30 días | 200 msg/s |
| **uma.consentimiento.otorgado** | 3 | 3 | 30 días | 200 msg/s |
| **uma.consentimiento.revocado** | 3 | 3 | 30 días | 100 msg/s |
| **uma.miniatura.generada** | 12 | 3 | 30 días | 1,000 msg/s |
| **uma.hash.calculado** | 6 | 3 | 30 días | 500 msg/s |

---

## 23. Benchmarks de Integraciones Externas

### 23.1. SENASA API

| Métrica | Target | p50 | p95 | p99 | Timeout | Fallback |
|---------|--------|-----|-----|-----|---------|----------|
| **Notificación de foto** | < 2000ms | 1000ms | 1800ms | 2000ms | 2000ms | Job diferido |
| **Availability** | > 99.5% | — | — | — | — | Circuit breaker |
| **Rate limit** | < 100 req/min | — | — | — | — | Queue + retry |

**Impacto en performance de UC08:**

- **SENASA disponible:** +2000ms a latencia total
- **SENASA caído (circuit breaker abierto):** +0ms (fallback inmediato)
- **SENASA lento (timeout):** +2000ms (luego fallback)

### 23.2. Stud Book API

| Métrica | Target | p50 | p95 | p99 | Timeout | Fallback |
|---------|--------|-----|-----|-----|---------|----------|
| **Validación de genealogía** | < 2000ms | 1000ms | 1800ms | 2000ms | 2000ms | Validación manual |
| **Notificación de registro** | < 2000ms | 1000ms | 1800ms | 2000ms | 2000ms | Job diferido |
| **Availability** | > 99% | — | — | — | — | Circuit breaker |
| **Rate limit** | < 50 req/min | — | — | — | — | Queue + retry |

### 23.3. UMA-15 Integration

| Métrica | Target | p50 | p95 | p99 | Timeout | Fallback |
|---------|--------|-----|-----|-----|---------|----------|
| **Actualización de perfil** | < 500ms | 250ms | 450ms | 500ms | 1000ms | Buffer + retry |
| **Availability** | > 99.9% | — | — | — | — | Circuit breaker |
| **Rate limit** | < 500 req/min | — | — | — | — | Queue + retry |

### 23.4. UMA-16 Integration

| Métrica | Target | p50 | p95 | p99 | Timeout | Fallback |
|---------|--------|-----|-----|-----|---------|----------|
| **Actualización de visibilidad** | < 500ms | 250ms | 450ms | 500ms | 1000ms | Buffer + retry |
| **Availability** | > 99.9% | — | — | — | — | Circuit breaker |
| **Rate limit** | < 500 req/min | — | — | — | — | Queue + retry |

### 23.5. CDN Integration

| Métrica | Target | p50 | p95 | p99 | Timeout | Fallback |
|---------|--------|-----|-----|-----|---------|----------|
| **Upload miniatura** | < 500ms | 250ms | 450ms | 500ms | 1000ms | S3 directo |
| **Cache invalidation** | < 100ms | 50ms | 90ms | 100ms | 500ms | Manual |
| **Availability** | > 99.9% | — | — | — | — | Circuit breaker |
| **Rate limit** | < 1000 req/min | — | — | — | — | Queue + retry |

### 23.6. S3 WORM Integration

| Métrica | Target | p50 | p95 | p99 | Timeout | Fallback |
|---------|--------|-----|-----|-----|---------|----------|
| **Upload foto** | < 2000ms | 1000ms | 1800ms | 2000ms | 5000ms | Queue local |
| **Object Lock** | < 100ms | 50ms | 90ms | 100ms | 500ms | Manual |
| **Availability** | > 99.99% | — | — | — | — | Circuit breaker |
| **Rate limit** | < 100 req/min | — | — | — | — | Queue + retry |

### 23.7. Validación Regulatoria en Paralelo

| Configuración | Latencia Total | Throughput | Error Rate |
|---------------|----------------|------------|------------|
| **SENASA + Stud Book secuencial** | 4000ms | 25 req/s | < 2% |
| **SENASA + Stud Book + UMA-15 + UMA-16 + CDN paralelo** | 2000ms | 50 req/s | < 2% |
| **Con circuit breakers abiertos** | 50ms | 2,000 req/s | < 0.1% |
| **Con regulatory cache hits** | 5ms | 10,000 req/s | < 0.01% |

---

## 24. Pruebas de Carga (Load Testing)

### 24.1. Escenario de Carga Normal

**Objetivo:** Validar performance bajo carga esperada en producción.

**Configuración:**

```javascript
// load-test-normal-uc08.js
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
  
  // Distribución de operaciones CRUD+Multimedia+Async+Rollback
  const operation = Math.random();
  
  if (operation < 0.30) {
    // 30% Subida de foto
    const payload = JSON.stringify({
      archivo_id: getRandomArchivoId(),
      equino_id: getRandomEquinoId(),
      visibilidad: {
        tipo: 'Privada',
      },
      consentimiento_gps: false,
    });
    
    const res = http.post(
      `https://api.hayate.io/v1/fotos`,
      payload,
      params
    );
    
    check(res, {
      'status is 201': (r) => r.status === 201,
      'duration < 3500ms': (r) => r.timings.duration < 3500,
    });
  } else if (operation < 0.50) {
    // 20% Consulta de progreso
    const res = http.get(
      `https://api.hayate.io/v1/fotos/${getRandomFotoId()}/progreso`,
      params
    );
    
    check(res, {
      'status is 200': (r) => r.status === 200,
      'duration < 100ms': (r) => r.timings.duration < 100,
    });
  } else if (operation < 0.65) {
    // 15% Consulta de logs
    const res = http.get(
      `https://api.hayate.io/v1/fotos/${getRandomFotoId()}/logs`,
      params
    );
    
    check(res, {
      'status is 200': (r) => r.status === 200,
      'duration < 100ms': (r) => r.timings.duration < 100,
    });
  } else if (operation < 0.80) {
    // 15% Generación de reporte
    const res = http.get(
      `https://api.hayate.io/v1/fotos/${getRandomFotoId()}/reporte`,
      params
    );
    
    check(res, {
      'status is 200': (r) => r.status === 200,
      'duration < 1000ms': (r) => r.timings.duration < 1000,
    });
  } else if (operation < 0.90) {
    // 10% Cambio de visibilidad
    const payload = JSON.stringify({
      visibilidad: {
        tipo: 'Privada',
      },
    });
    
    const res = http.patch(
      `https://api.hayate.io/v1/fotos/${getRandomFotoId()}/visibilidad`,
      payload,
      params
    );
    
    check(res, {
      'status is 200': (r) => r.status === 200,
      'duration < 200ms': (r) => r.timings.duration < 200,
    });
  } else {
    // 10% Subida de archivo
    const formData = {
      archivo: http.file(getRandomArchivo(), 'archivo.jpg', 'image/jpeg'),
    };
    
    const res = http.post(
      `https://api.hayate.io/v1/fotos/archivo`,
      formData,
      params
    );
    
    check(res, {
      'status is 201': (r) => r.status === 201,
      'duration < 500ms': (r) => r.timings.duration < 500,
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

### 24.2. Escenario de Carga Pico

**Objetivo:** Validar performance bajo carga 10x superior a la normal.

**Configuración:**

```javascript
// load-test-peak-uc08.js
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

## 25. Pruebas de Estrés (Stress Testing)

### 25.1. Escenario de Estrés: Más Allá del Límite

**Objetivo:** Encontrar el punto de ruptura del sistema.

**Configuración:**

```javascript
// stress-test-uc08.js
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
| **CDN** | ~1000 upload ops/s | Upload queue grows, 503 errors | More CDN instances |
| **S3** | ~100 upload ops/s | Upload queue grows, 503 errors | Multipart upload + queue local |
| **SENASA API** | ~50 req/s | Timeout, circuit breaker opens | Fallback to deferred notification |
| **Stud Book API** | ~50 req/s | Timeout, circuit breaker opens | Fallback to manual validation |
| **UMA-15 API** | ~200 req/s | Timeout, circuit breaker opens | Buffer + retry |
| **UMA-16 API** | ~200 req/s | Timeout, circuit breaker opens | Buffer + retry |
| **Hash Perceptual Service** | ~100 req/s | Timeout, circuit breaker opens | Fallback to local detection |
| **Job Scheduler** | ~500 jobs/min | Job queue grows, delayed execution | More workers + distributed processing |

### 25.2. Escenario de Estrés: Degradación Gradual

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
5. **Fallback a detección local** cuando UMA-15 no responde
6. **Fallback a asignación local** cuando UMA-16 no responde
7. **Cache hit rate** aumenta (más requests servidos desde cache)
8. **Non-critical features** se desactivan (notificaciones no críticas)
9. **Queue buffering** para eventos no críticos (KIZUSHI sealing)
10. **Graceful degradation** en lugar de fallo catastrófico

---

## 26. Pruebas de Spike (Spike Testing)

### 26.1. Escenario de Spike: Tráfico Repentino

**Objetivo:** Validar respuesta del sistema a picos súbitos de tráfico.

**Configuración:**

```javascript
// spike-test-uc08.js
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

### 26.2. Escenario de Spike: Campaña de Subida Masiva

**Objetivo:** Simular tráfico de campaña de subida masiva (temporada de documentación).

**Configuración:**

```javascript
// upload-campaign-spike.js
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

## 27. Pruebas de Resistencia (Endurance Testing)

### 27.1. Escenario de Resistencia: Carga Sostenida

**Objetivo:** Detectar memory leaks, connection leaks y degradation over time.

**Configuración:**

```javascript
// endurance-test-uc08.js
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
| **Checkpoint save rate** | 100/min | 100/min | 100/min | 100/min | ✅ Stable |
| **Thumbnail generation rate** | 10/min | 10/min | 10/min | 10/min | ✅ Stable |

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
- ✅ Checkpoint save rate se mantiene estable
- ✅ Thumbnail generation rate se mantiene estable

### 27.2. Escenario de Resistencia: Mixed Workload

**Objetivo:** Simular carga de producción real con mix de operaciones CRUD+Multimedia+Async+Rollback.

**Distribución de operaciones:**

| Operación | % del Tráfico | Throughput Target |
|-----------|---------------|-------------------|
| **POST /v1/fotos (Subida)** | 20% | 20 req/s |
| **GET /v1/fotos/{id}/progreso (Progreso)** | 15% | 15 req/s |
| **GET /v1/fotos/{id}/reporte (Reporte)** | 10% | 10 req/s |
| **POST /v1/fotos/{id}/rollback (Rollback)** | 5% | 5 req/s |
| **GET /v1/fotos/{id}/logs (Logs)** | 15% | 15 req/s |
| **GET /v1/fotos/{id} (Consulta)** | 15% | 15 req/s |
| **POST /v1/fotos/mapeo (Mapeo)** | 5% | 5 req/s |
| **POST /v1/fotos/archivo (Archivo)** | 10% | 10 req/s |
| **POST /v1/fotos/dry-run (Dry-Run)** | 5% | 5 req/s |

**Configuración:**

```javascript
// mixed-workload-endurance-uc08.js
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
    // Subida de foto (20%)
    const payload = JSON.stringify({
      archivo_id: getRandomArchivoId(),
      equino_id: getRandomEquinoId(),
      visibilidad: { tipo: 'Privada' },
    });
    
    http.post(
      `https://api.hayate.io/v1/fotos`,
      payload,
      { headers: getHeaders() }
    );
  } else if (rand < 0.35) {
    // Consulta de progreso (15%)
    http.get(
      `https://api.hayate.io/v1/fotos/${getRandomFotoId()}/progreso`,
      { headers: getHeaders() }
    );
  } else if (rand < 0.45) {
    // Generación de reporte (10%)
    http.get(
      `https://api.hayate.io/v1/fotos/${getRandomFotoId()}/reporte`,
      { headers: getHeaders() }
    );
  } else if (rand < 0.50) {
    // Rollback (5%)
    http.post(
      `https://api.hayate.io/v1/fotos/${getRandomFotoId()}/rollback`,
      null,
      { headers: getHeaders() }
    );
  } else if (rand < 0.65) {
    // Consulta de logs (15%)
    http.get(
      `https://api.hayate.io/v1/fotos/${getRandomFotoId()}/logs`,
      { headers: getHeaders() }
    );
  } else if (rand < 0.80) {
    // Consulta de foto (15%)
    http.get(
      `https://api.hayate.io/v1/fotos/${getRandomFotoId()}`,
      { headers: getHeaders() }
    );
  } else if (rand < 0.85) {
    // Configuración de mapeo (5%)
    const payload = JSON.stringify({
      nombre: `Mapeo ${Math.random()}`,
      formato_origen: 'JPEG',
      mapeos: { nombre: 'name' },
    });
    
    http.post(
      `https://api.hayate.io/v1/fotos/mapeo`,
      payload,
      { headers: getHeaders() }
    );
  } else if (rand < 0.95) {
    // Subida de archivo (10%)
    const formData = {
      archivo: http.file(getRandomArchivo(), 'archivo.jpg', 'image/jpeg'),
    };
    
    http.post(
      `https://api.hayate.io/v1/fotos/archivo`,
      formData,
      { headers: getHeaders() }
    );
  } else {
    // Dry-run (5%)
    const payload = JSON.stringify({
      archivo_id: getRandomArchivoId(),
      equino_id: getRandomEquinoId(),
    });
    
    http.post(
      `https://api.hayate.io/v1/fotos/dry-run`,
      payload,
      { headers: getHeaders() }
    );
  }
  
  sleep(0.1);
}
```

---

## 28. Optimizaciones de Performance

### 28.1. Optimizaciones Aplicadas

| Optimización | Componente | Impacto | Complejidad | Prioridad |
|--------------|-----------|---------|-------------|-----------|
| **Connection pooling (PgBouncer)** | PostgreSQL | -50% latency | Baja | 🔴 Alta |
| **Prepared statements** | PostgreSQL | -20% latency | Baja | 🔴 Alta |
| **Index optimization** | PostgreSQL | -80% query time | Media | 🔴 Alta |
| **Query optimization (CTEs)** | PostgreSQL | -90% query time | Media | 🔴 Alta |
| **Redis caching (multi-level)** | Application | -80% latency | Media | 🔴 Alta |
| **Async event emission** | Kafka | No bloquea | Baja | 🔴 Alta |
| **Async PQC sealing** | KIZUSHI | No bloquea | Media | 🔴 Alta |
| **Parallel regulatory validation** | SENASA/StudBook/UMA-15/16 | -50% latency | Media | 🔴 Alta |
| **Parallel PQC operations** | KIZUSHI | -30% latency | Alta | 🔴 Alta |
| **Batch inserts (Unit of Work)** | PostgreSQL | -40% latency | Media | 🔴 Alta |
| **Circuit breakers** | External APIs | Prevent cascading failures | Media | 🔴 Alta |
| **Rate limiting** | API Gateway | Prevent overload | Baja | 🔴 Alta |
| **CDN caching** | Public profiles | -90% latency | Baja | 🟡 Media |
| **Regulatory validation caching** | SENASA/StudBook/UMA | -80% API calls | Media | 🔴 Alta |
| **Checkpoint caching** | CheckpointManager | -80% restore time | Media | 🔴 Alta |
| **Sandbox pooling** | Sandbox | -70% creation time | Alta | 🟠 Alta |
| **Script pre-compilation** | Sandbox | -50% execution time | Media | 🟠 Alta |
| **Optimistic locking** | PostgreSQL | -70% contention | Media | 🔴 Alta |
| **Append-only optimization** | PostgreSQL | -20% write latency | Baja | 🔴 Alta |
| **Async notifications** | NOTIFY | No bloquea | Baja | 🔴 Alta |
| **Batch job processing** | Job Scheduler | -60% total time | Alta | 🔴 Alta |
| **Distributed workers** | Job Scheduler | -80% total time | Alta | 🟠 Alta |
| **ZKP batching** | ZKP Service | -60% proof generation time | Alta | 🟠 Alta |
| **Photo compression** | PhotoParser | -30% storage | Media | 🟡 Media |
| **Report content caching** | ReportGenerator | -80% generation time | Media | 🟠 Alta |
| **LTV Archive pre-creation** | SealingManager | -30% sealing time | Media | 🟡 Media |
| **S3 WORM upload optimization** | SealingManager | -40% storage time | Media | 🟡 Media |
| **Streaming parsing** | FileParser | -70% memory usage | Alta | 🔴 Alta |
| **Parallel parsing** | FileParser | -50% latency | Media | 🟠 Alta |
| **Lazy loading** | FileParser | -60% initial load time | Media | 🟡 Media |

### 28.2. Impacto Cuantificado de Optimizaciones

**Escenario: Subida completa de foto JPEG 10MB**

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
| **+ Checkpoint caching** | 2200ms | 2000ms | -9% |
| **+ Sandbox pooling** | 2000ms | 1800ms | -10% |
| **+ Streaming parsing** | 1800ms | 1500ms | -17% |
| **+ Parallel parsing** | 1500ms | 1200ms | -20% |
| **+ TOTAL** | **8000ms** | **1200ms** | **-85%** |

### 28.3. Código de Ejemplo: Optimización de Validación Regulatoria en Paralelo

**Antes (lento, secuencial):**

```typescript
// Slow regulatory validation
async function validateRegulatorily(datos: DatosTransformados): Promise<Result<void, Error>> {
  // Validar con SENASA
  const senasaResult = await senasaClient.validate(datos);
  if (senasaResult.isFailure) return Result.fail(senasaResult.error);
  
  // Validar con Stud Book
  const studBookResult = await studbookClient.validate(datos);
  if (studBookResult.isFailure) return Result.fail(studBookResult.error);
  
  // Validar con UMA-15
  const uma15Result = await uma15Client.validate(datos);
  if (uma15Result.isFailure) return Result.fail(uma15Result.error);
  
  // Validar con UMA-16
  const uma16Result = await uma16Client.validate(datos);
  if (uma16Result.isFailure) return Result.fail(uma16Result.error);
  
  // Validar con CDN
  const cdnResult = await cdnClient.validate(datos);
  if (cdnResult.isFailure) return Result.fail(cdnResult.error);
  
  return Result.ok(undefined);
}
```

**Después (optimizado con paralelo + cache + circuit breaker):**

```typescript
// Optimized regulatory validation with parallel execution + cache + circuit breaker
async function validateRegulatorily(datos: DatosTransformados): Promise<Result<void, Error>> {
  const validations = [
    // SENASA validation
    (async () => {
      const cacheKey = `regulatory:senasa:${datos.checksum}`;
      const cached = await redis.get(cacheKey);
      if (cached) return Result.ok(JSON.parse(cached));
      
      const result = await senasaValidator.validateWithCircuitBreaker(datos);
      if (result.isFailure) {
        // Fallback to local validation
        return Result.ok({ valido: true, verificado: false, pendiente: true });
      }
      
      await redis.set(cacheKey, JSON.stringify(result.value), 'EX', 86400);
      return result;
    })(),
    
    // Stud Book validation
    (async () => {
      const cacheKey = `regulatory:studbook:${datos.checksum}`;
      const cached = await redis.get(cacheKey);
      if (cached) return Result.ok(JSON.parse(cached));
      
      const result = await studbookValidator.validateWithCircuitBreaker(datos);
      if (result.isFailure) {
        return Result.ok({ valido: true, verificado: false, pendiente: true });
      }
      
      await redis.set(cacheKey, JSON.stringify(result.value), 'EX', 86400);
      return result;
    })(),
    
    // UMA-15 validation
    (async () => {
      const cacheKey = `regulatory:uma15:${datos.checksum}`;
      const cached = await redis.get(cacheKey);
      if (cached) return Result.ok(JSON.parse(cached));
      
      const result = await uma15Validator.validateWithCircuitBreaker(datos);
      if (result.isFailure) {
        return Result.ok({ valido: true, verificado: false, pendiente: true });
      }
      
      await redis.set(cacheKey, JSON.stringify(result.value), 'EX', 86400);
      return result;
    })(),
    
    // UMA-16 validation
    (async () => {
      const cacheKey = `regulatory:uma16:${datos.checksum}`;
      const cached = await redis.get(cacheKey);
      if (cached) return Result.ok(JSON.parse(cached));
      
      const result = await uma16Validator.validateWithCircuitBreaker(datos);
      if (result.isFailure) {
        return Result.ok({ valido: true, verificado: false, pendiente: true });
      }
      
      await redis.set(cacheKey, JSON.stringify(result.value), 'EX', 86400);
      return result;
    })(),
    
    // CDN validation
    (async () => {
      const cacheKey = `regulatory:cdn:${datos.checksum}`;
      const cached = await redis.get(cacheKey);
      if (cached) return Result.ok(JSON.parse(cached));
      
      const result = await cdnValidator.validateWithCircuitBreaker(datos);
      if (result.isFailure) {
        return Result.ok({ valido: true, verificado: false, pendiente: true });
      }
      
      await redis.set(cacheKey, JSON.stringify(result.value), 'EX', 86400);
      return result;
    })(),
  ];
  
  const results = await Promise.all(validations);
  const failed = results.find(r => r.isFailure);
  if (failed) return Result.fail(failed.error);
  
  return Result.ok(undefined);
}
```

**Mejora:** 4000ms → 2000ms (50% faster, parallel execution)

---

## 29. Monitoreo y Alertas

### 29.1. Métricas de Performance (OpenTelemetry)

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
| **cdn.upload.duration** | Histogram | ms | Per upload | 30 días |
| **s3.upload.duration** | Histogram | ms | Per upload | 30 días |
| **checkpoint.save.duration** | Histogram | ms | Per checkpoint | 30 días |
| **rollback.duration** | Histogram | ms | Per rollback | 30 días |
| **job.scheduler.duration** | Histogram | ms | Per job | 30 días |
| **circuit_breaker.state** | Gauge | state | Per breaker | 30 días |
| **optimistic_locking.conflicts** | Counter | conflicts | Per entity | 90 días |
| **append_only.writes** | Counter | writes | Per table | 90 días |
| **crud_multimedia_async_rollback.operation.duration** | Histogram | ms | Per CRUD+Multimedia+Async+Rollback operation | 30 días |
| **fallback.activation** | Counter | activations | Per fallback type | 90 días |
| **system.cpu.utilization** | Gauge | percentage | Per instance | 90 días |
| **system.memory.utilization** | Gauge | percentage | Per instance | 90 días |

### 29.2. Dashboards de Performance (Grafana)

**Dashboard 1: API Performance**

```json
{
  "dashboard": {
    "title": "UMA-08 API Performance",
    "panels": [
      {
        "title": "Request Rate (req/s)",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(http_server_request_count_total{service=\"uma-fotos\"}[5m])",
            "legendFormat": "{{method}} {{endpoint}}"
          }
        ]
      },
      {
        "title": "Latency Distribution (ms)",
        "type": "heatmap",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(http_server_duration_bucket{service=\"uma-fotos\"}[5m]))",
            "legendFormat": "p95 - {{endpoint}}"
          }
        ]
      },
      {
        "title": "CRUD+Multimedia+Async+Rollback Operations Breakdown",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(crud_multimedia_async_rollback_operation_duration_count{service=\"uma-fotos\"}[5m])",
            "legendFormat": "{{operation}}"
          }
        ]
      },
      {
        "title": "Error Rate (%)",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(http_server_request_count_total{service=\"uma-fotos\",status=~\"5..\"}[5m]) / rate(http_server_request_count_total{service=\"uma-fotos\"}[5m]) * 100",
            "legendFormat": "{{endpoint}}"
          }
        ]
      },
      {
        "title": "Regulatory API Calls",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(regulatory_api_calls_total{service=\"uma-fotos\"}[5m])",
            "legendFormat": "{{api}}"
          }
        ]
      }
    ]
  }
}
```

**Dashboard 2: Multimedia + Async + Rollback Performance**

```json
{
  "dashboard": {
    "title": "UMA-08 Multimedia + Async + Rollback Performance",
    "panels": [
      {
        "title": "File Parsing Duration (ms)",
        "type": "graph",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(file_parsing_duration_bucket[5m]))",
            "legendFormat": "p95 - {{format}}"
          }
        ]
      },
      {
        "title": "Metadata Extraction Duration (ms)",
        "type": "graph",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(metadata_extraction_duration_bucket[5m]))",
            "legendFormat": "p95 - {{type}}"
          }
        ]
      },
      {
        "title": "Thumbnail Generation Duration (ms)",
        "type": "graph",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(thumbnail_generation_duration_bucket[5m]))",
            "legendFormat": "p95 - {{size}}"
          }
        ]
      },
      {
        "title": "Hash Perceptual Duration (ms)",
        "type": "graph",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(hash_perceptual_duration_bucket[5m])",
            "legendFormat": "p95 - {{algorithm}}"
          }
        ]
      },
      {
        "title": "CDN Upload Duration (ms)",
        "type": "graph",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(cdn_upload_duration_bucket[5m]))",
            "legendFormat": "p95 - CDN upload latency"
          }
        ]
      },
      {
        "title": "S3 Upload Duration (ms)",
        "type": "graph",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(s3_upload_duration_bucket[5m]))",
            "legendFormat": "p95 - S3 upload latency"
          }
        ]
      },
      {
        "title": "Versioning Duration (ms)",
        "type": "graph",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(versioning_duration_bucket[5m]))",
            "legendFormat": "p95 - versioning latency"
          }
        ]
      },
      {
        "title": "Rollback Duration (ms)",
        "type": "graph",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(rollback_duration_bucket[5m]))",
            "legendFormat": "p95 - rollback latency"
          }
        ]
      },
      {
        "title": "Circuit Breaker Status",
        "type": "graph",
        "targets": [
          {
            "expr": "circuit_breaker_state{service=\"uma-fotos\"}",
            "legendFormat": "{{api}} state"
          }
        ]
      },
      {
        "title": "Fallback Activations",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(fallback_activation_total{service=\"uma-fotos\"}[5m])",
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
    "title": "UMA-08 Database + Cache + Queue Performance",
    "panels": [
      {
        "title": "PostgreSQL Query Duration (ms)",
        "type": "graph",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(db_client_operation_duration_bucket{service=\"uma-fotos\"}[5m]))",
            "legendFormat": "p95 - {{operation}}"
          }
        ]
      },
      {
        "title": "Redis Cache Hit Rate (%)",
        "type": "graph",
        "targets": [
          {
            "expr": "cache_hit_rate{service=\"uma-fotos\"}",
            "legendFormat": "{{cache_type}}"
          }
        ]
      },
      {
        "title": "Kafka Consumer Lag",
        "type": "graph",
        "targets": [
          {
            "expr": "messaging_consume_lag{service=\"uma-fotos\"}",
            "legendFormat": "{{consumer_group}}"
          }
        ]
      },
      {
        "title": "Optimistic Locking Conflicts",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(optimistic_locking_conflicts_total{service=\"uma-fotos\"}[5m])",
            "legendFormat": "{{entity}}"
          }
        ]
      },
      {
        "title": "Append-Only Writes",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(append_only_writes_total{service=\"uma-fotos\"}[5m])",
            "legendFormat": "{{table}}"
          }
        ]
      },
      {
        "title": "Checkpoint Saves",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(checkpoint_saves_total{service=\"uma-fotos\"}[5m])",
            "legendFormat": "{{checkpoint_type}}"
          }
        ]
      }
    ]
  }
}
```

### 29.3. Alertas de Performance

| Alerta | Condición | Severidad | Acción |
|--------|-----------|-----------|--------|
| **High API latency** | p95 > 3500ms por 5 min | 🟠 Alta | Investigar bottlenecks regulatorios |
| **High error rate** | Error rate > 5% por 5 min | 🔴 Crítica | Rollback si es deploy |
| **Low cache hit rate** | Hit rate < 70% por 10 min | 🟡 Media | Revisar TTL y estrategia |
| **High DB latency** | CRUD+Multimedia+Async+Rollback operations p95 > 100ms por 5 min | 🟠 Alta | Revisar queries e índices |
| **High Kafka lag** | Consumer lag > 10,000 msgs | 🟠 Alta | Escalar consumers |
| **High KIZUSHI latency** | Sealing p95 > 1000ms | 🟠 Alta | Activar async sealing |
| **High CPU usage** | CPU > 85% por 10 min | 🟠 Alta | Auto-scaling |
| **High memory usage** | Memory > 90% por 10 min | 🔴 Crítica | Auto-scaling + OOM kill |
| **Regulatory API timeout** | SENASA/StudBook/UMA timeout > 50% | 🟡 Media | Circuit breaker |
| **CDN slow** | CDN p95 > 1000ms | 🟠 Alta | Optimizar CDN |
| **S3 slow** | S3 p95 > 5000ms | 🟠 Alta | Optimizar S3 |
| **Versioning slow** | Versioning p95 > 10000ms | 🟠 Alta | Optimizar versioning |
| **Rollback slow** | Rollback p95 > 10000ms | 🟠 Alta | Optimizar rollback |
| **Circuit breaker open** | Estado OPEN por > 5 min | 🟠 Alta | Investigar causa raíz |
| **Optimistic locking conflicts** | Conflicts > 10% de requests | 🟠 Alta | Rate limiting per foto |
| **Append-only table growth** | Growth > 10GB/day | 🟡 Media | Archiving + partitioning |
| **Unit of Work failures** | Failures > 1% de transactions | 🔴 Crítica | Investigar deadlocks |
| **Job Scheduler failures** | Failures > 5% de ejecuciones | 🟠 Alta | Revisar distributed locks |
| **Batch job processing slow** | p95 > 15000ms para 50 jobs | 🟠 Alta | Escalar workers |
| **ZKP proof generation slow** | p95 > 1000ms | 🟠 Alta | Optimizar circuit compilation |
| **Fallback activation high** | Activations > 10% de requests | 🟠 Alta | Investigar causa raíz |

---

## 30. ADRs de Performance

### 30.1. ADR-PERF-UC08-001: Validación Regulatoria en Paralelo

- **Estado**: ✅ Accepted
- **Contexto:** Las validaciones con SENASA, Stud Book, UMA-15, UMA-16 y CDN son independientes y pueden ejecutarse en paralelo para reducir latencia.
- **Decisión**: Usar `Promise.all()` para ejecutar validaciones regulatorias en paralelo.
- **Consecuencias**:
  - ✅ Latencia reducida de 4000ms a 2000ms (-50%)
  - ✅ Mejor uso de recursos
  - ⚠️ Manejo de fallos parciales más complejo
  - ⚠️ Requiere circuit breakers independientes
  - ⚠️ Posible overload de APIs externas

### 30.2. ADR-PERF-UC08-002: Cache de Validaciones Regulatorias (24h TTL)

- **Estado**: ✅ Accepted
- **Contexto:** Las validaciones con SENASA, Stud Book y UMA-15/16 son costosas (~2000ms) y pueden repetirse para el mismo checksum.
- **Decisión**: Implementar cache de 24 horas para validaciones regulatorias.
- **Consecuencias**:
  - ✅ Latencia reducida de 2000ms a 5ms para cache hits
  - ✅ Menor carga en APIs externas
  - ✅ Mejor escalabilidad
  - ⚠️ Posible stale data (mitigado con TTL)
  - ⚠️ Requiere invalidación de cache cuando hay cambios
  - ⚠️ Necesita monitoring de cache hit rate

### 30.3. ADR-PERF-UC08-003: Circuit Breakers con Estado en Redis

- **Estado**: ✅ Accepted
- **Contexto:** Las APIs regulatorias y UMA-15/16 pueden fallar o tener latencia alta, causando cascading failures.
- **Decisión**: Implementar circuit breakers con estado almacenado en Redis (TTL 60s) para compartir estado entre instancias.
- **Consecuencias**:
  - ✅ Prevención de cascading failures
  - ✅ Estado compartido entre instancias
  - ✅ Auto-expiración con TTL
  - ⚠️ Requiere Redis disponible
  - ⚠️ Posible pérdida de estado si Redis cae
  - ⚠️ Necesita fallback a estado por defecto

### 30.4. ADR-PERF-UC08-004: Batch Processing para Jobs de Reintento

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

### 30.5. ADR-PERF-UC08-005: Optimistic Locking para Prevención de Race Conditions

- **Estado**: ✅ Accepted
- **Contexto:** Múltiples actores pueden intentar modificar la misma foto, versión o visibilidad simultáneamente.
- **Decisión**: Implementar optimistic locking con campo `version` en `fotos`, `foto_versiones` y `visibilidades_foto`.
- **Consecuencias**:
  - ✅ Prevención de pérdida de actualizaciones
  - ✅ Mejor performance que pessimistic locking
  - ✅ Detección temprana de conflictos
  - ⚠️ Requiere manejo de errores y reintentos
  - ⚠️ Posible frustración de usuario si hay alta contención
  - ⚠️ Necesita rate limiting per foto

### 30.6. ADR-PERF-UC08-006: Async Event Emission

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

### 30.7. ADR-PERF-UC08-007: Async PQC Sealing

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

### 30.8. ADR-PERF-UC08-008: Distributed Locks para Checkpoints y Jobs

- **Estado**: ✅ Accepted
- **Contexto:** Los checkpoints y jobs podrían ejecutarse múltiples veces simultáneamente en un entorno distribuido.
- **Decisión**: Implementar distributed locks en Redis con TTL de 30s para checkpoints y 1h para jobs para prevenir ejecución duplicada.
- **Consecuencias**:
  - ✅ Prevención de ejecución duplicada
  - ✅ Coordinación entre instancias
  - ✅ Auto-expiración con TTL
  - ⚠️ Requiere Redis disponible
  - ⚠️ Posible pérdida de lock si Redis cae
  - ⚠️ Necesita monitoring de locks

### 30.9. ADR-PERF-UC08-009: ZKP Batching para Fotos

- **Estado**: ✅ Accepted
- **Contexto:** La generación de ZKP proofs para fotos es costosa (~500ms) y puede beneficiarse de batching.
- **Decisión**: Implementar ZKP batching con batch size configurable (default 10).
- **Consecuencias**:
  - ✅ Latencia reducida de 500ms a 250ms por item (-50%)
  - ✅ Mejor uso de recursos
  - ✅ Mayor throughput
  - ⚠️ Requiere buffering de requests
  - ⚠️ Posible latency increase para primeros requests del batch
  - ⚠️ Necesita monitoring de batch size

### 30.10. ADR-PERF-UC08-010: Append-Only Table Partitioning

- **Estado**: ✅ Accepted
- **Contexto:** Las tablas `consentimientos_geolocalizacion`, `archivos_foto` y `audit_entries` crecen rápidamente y pueden afectar performance de queries.
- **Decisión**: Implementar particionamiento por fecha (mensual) para las tablas append-only.
- **Consecuencias**:
  - ✅ Queries más rápidas (partition pruning)
  - ✅ Archiving más fácil
  - ✅ Backups por partition
  - ⚠️ Complejidad de mantenimiento
  - ⚠️ Requiere job de creación de partitions
  - ⚠️ Necesita monitoring de tamaño de partitions

---

## 31. Riesgos Específicos de Performance

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-PERF-UC08-001** | SENASA/StudBook/UMA APIs caen durante validación | 3 | 4 | 12 | Circuit breakers + fallbacks + reconciliation job | Integration Lead |
| **RISK-PERF-UC08-002** | KIZUSHI no disponible para sellado | 2 | 5 | 10 | Buffer + retry + DLQ | SRE Lead |
| **RISK-PERF-UC08-003** | CDN no disponible durante generación de miniaturas | 3 | 4 | 12 | Circuit breaker + fallback a S3 directo | Integration Lead |
| **RISK-PERF-UC08-004** | S3 no disponible durante almacenamiento | 2 | 5 | 10 | Circuit breaker + fallback a queue local | SRE Lead |
| **RISK-PERF-UC08-005** | ZKP proof generation muy lento | 3 | 3 | 9 | ZKP batching + async verification | Crypto Lead |
| **RISK-PERF-UC08-006** | Job Scheduler no ejecuta reintentos | 2 | 4 | 8 | Monitoring + alerting + manual fallback | SRE Lead |
| **RISK-PERF-UC08-007** | Optimistic locking contention alta | 3 | 3 | 9 | Rate limiting per foto + exponential backoff | Architect |
| **RISK-PERF-UC08-008** | Append-only tables crecen demasiado rápido | 3 | 3 | 9 | Archiving + partitioning + monitoring | DBA Lead |
| **RISK-PERF-UC08-009** | Circuit breaker state se pierde al caer Redis | 2 | 4 | 8 | Fallback a estado por defecto + monitoring | SRE Lead |
| **RISK-PERF-UC08-010** | Batch job processing satura APIs regulatorias | 3 | 4 | 12 | Rate limiting + progressive batch size | Integration Lead |
| **RISK-PERF-UC08-011** | Distributed lock no se libera tras fallo | 2 | 4 | 8 | TTL automático + monitoring | SRE Lead |
| **RISK-PERF-UC08-012** | Cache de validaciones regulatorias queda obsoleto | 3 | 3 | 9 | TTL de 24h + invalidación manual | Integration Lead |
| **RISK-PERF-UC08-013** | Performance degradation por regulatory API latency | 4 | 4 | 16 | Caching + circuit breakers + fallbacks | Integration Lead |
| **RISK-PERF-UC08-014** | Hash perceptual muy lento | 3 | 3 | 9 | GPU + caching | ML Engineer |
| **RISK-PERF-UC08-015** | Versionado muy lento para grandes volúmenes | 3 | 4 | 12 | Batch versioning + distributed versioning | DBA Lead |

---

## 32. Referencias Cruzadas

### 32.1. Documentos del EPIC 01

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

### 32.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `09_Cryptographic_Standards.md` | Benchmarks de PQC, LTV, ZKP |
| `10_Privacy_Framework.md` | Privacidad de fotos y GPS |
| `Observability_Strategy.md` | Monitoreo y alertas |
| `Disaster_Recovery_Plan.md` | RTO/RPO |
| `FinOps_and_CCoud_Cost_Model.md` | Costos de infraestructura |
| `Compliance_Framework.md` | Marco regulatorio (ISO 11784/11785, UELN, SENASA, Ley 14.346) |

### 32.3. Estándares y Herramientas Externas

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
| **CDN Benchmark Tool** | Varios | — | CDN performance monitoring |
| **S3 Benchmark Tool** | Varios | — | S3 performance monitoring |
| **ISO 11784/11785** | ISO | https://www.iso.org/standard/16416.html | Microchips de animales |
| **UELN** | WAHO | https://www.waho.org/ | Número de vida universal |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Identificación equina |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **W3C DID Core** | W3C | https://www.w3.org/TR/did-core/ | Identidad descentralizada |
| **RFC 3126** | IETF | https://tools.ietf.org/html/rfc3126 | Long-Term Validation |
| **RFC 3161** | IETF | https://tools.ietf.org/html/rfc3161 | Timestamps |
| **GDPR Art. 25** | UE | https://gdpr.eu/article-25 | Special categories of data (fotos, GPS) |
| **EXIF 3.0** | CIPA | https://www.cipa.jp/std/documents/e/DC-008-2020_E.pdf | Metadata de imágenes |

### 32.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **Load Testing** | k6, Artillery, JMeter, Locust, Gatling | Performance testing |
| **Database Benchmarking** | pgbench, sysbench | DB performance testing |
| **Cache Benchmarking** | redis-benchmark, memtier_benchmark | Cache performance testing |
| **Event Streaming** | kafka-producer-perf-test, kafka-consumer-perf-test | Kafka performance testing |
| **Observability** | OpenTelemetry, Prometheus, Grafana, Datadog, New Relic | Performance monitoring |
| **ZKP Benchmarking** | circombench, snarkjs-bench | ZKP performance testing |
| **CDN Benchmarking** | Custom tools | CDN performance monitoring |
| **S3 Benchmarking** | Custom tools | S3 performance monitoring |
| **Documentation** | Markdown, Git | Versionado |

---

## 33. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-27 | Gastón Ruiz | Creación inicial de benchmarks de performance con arquitectura de referencia, benchmarks por componente (30+), benchmarks por operación CRUD+Multimedia+Async+Rollback (6), benchmarks específicos (optimistic locking, circuit breakers, parseo multi-formato, extracción metadata EXIF, cifrado AES-256-GCM, generación miniaturas, hash perceptual, CDN, S3 WORM, versionado, eliminación con cuarentena, ZKP, encryption, sandbox, jobs reintento, append-only), 4 tipos de pruebas (load, stress, spike, endurance), 30 optimizaciones, monitoreo y alertas, 10 ADRs y 15 riesgos |

---

## 34. Anexos

- **Anexo A:** k6 Load Testing Scripts (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/load-tests-uc08/`)
- **Anexo B:** pgbench Configuration (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/pgbench-config-uc08.sql`)
- **Anexo C:** Redis Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/redis-benchmark-results-uc08.csv`)
- **Anexo D:** Kafka Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/kafka-benchmark-results-uc08.csv`)
- **Anexo E:** PQC Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/pqc-benchmark-results-uc08.csv`)
- **Anexo F:** ZKP Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/zkp-benchmark-results-uc08.csv`)
- **Anexo G:** AES-256-GCM Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/aes-benchmark-results-uc08.csv`)
- **Anexo H:** CDN Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/cdn-benchmark-results-uc08.csv`)
- **Anexo I:** S3 WORM Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/s3-benchmark-results-uc08.csv`)
- **Anexo J:** Circuit Breaker Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/circuit-breaker-benchmark-results-uc08.csv`)
- **Anexo K:** Hash Perceptual Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/hash-perceptual-benchmark-results-uc08.csv`)
- **Anexo L:** Thumbnail Generation Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/thumbnail-benchmark-results-uc08.csv`)
- **Anexo M:** Versioning Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/versioning-benchmark-results-uc08.csv`)
- **Anexo N:** Deletion Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/deletion-benchmark-results-uc08.csv`)
- **Anexo O:** Append-Only Table Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/append-only-benchmark-results-uc08.csv`)
- **Anexo P:** Optimistic Locking Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/optimistic-locking-benchmark-results-uc08.csv`)
- **Anexo Q:** Grafana Dashboard Templates (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/grafana-dashboards-uc08/`)
- **Anexo R:** Prometheus Alert Rules (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/prometheus-alerts-uc08.yml`)
- **Anexo S:** OpenTelemetry Configuration (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/otel-config-uc08.yml`)
- **Anexo T:** PostgreSQL Configuration (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/postgresql-uc08.conf`)
- **Anexo U:** Redis Configuration (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/redis-uc08.conf`)
- **Anexo V:** Kafka Configuration (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/kafka-uc08.properties`)
- **Anexo W:** ISO 25010 Performance Efficiency Standard
- **Anexo X:** k6 Documentation (`https://k6.io/docs/`)
- **Anexo Y:** OpenTelemetry Specification (`https://opentelemetry.io/docs/`)
- **Anexo Z:** ISO 11784/11785 - Microchips de Animales
- **Anexo AA:** UELN Standard (WAHO)
- **Anexo AB:** SENASA Resolución 211/2019 - Identificación Equina
- **Anexo AC:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo AD:** W3C DID Core Specification
- **Anexo AE:** RFC 3126 - Long-Term Validation
- **Anexo AF:** RFC 3161 - Timestamps
- **Anexo AG:** GDPR Art. 25 - Special Categories of Data
- **Anexo AH:** EXIF 3.0 Specification
- **Anexo AI:** Lista de Formatos de Foto Soportados
- **Anexo AJ:** Lista de Algoritmos de Hash Perceptual
- **Anexo AK:** ZKP Implementation Guide
- **Anexo AL:** AES-256-GCM Implementation Guide
- **Anexo AM:** PQC Implementation Guide
- **Anexo AN:** Circuit Breaker Configuration Guide
- **Anexo AO:** CDN Configuration Guide
- **Anexo AP:** S3 WORM Configuration Guide
- **Anexo AQ:** Versioning Configuration Guide
- **Anexo AR:** Deletion Configuration Guide
- **Anexo AS:** Checkpoint Configuration Guide
- **Anexo AT:** Job Scheduler Configuration Guide

---

<div align="center">
<i>馬 — "Caballo" — Performance optimizada como pilar del sistema de gestión multimedia en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-08 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>⚡ Este documento contiene los benchmarks de performance específicos del UC UMA-08. Acceso obligatorio para SREs, Performance Engineers, Architects, Legal Counsel, Compliance Officers, DPOs y auditores.</i>
</div>