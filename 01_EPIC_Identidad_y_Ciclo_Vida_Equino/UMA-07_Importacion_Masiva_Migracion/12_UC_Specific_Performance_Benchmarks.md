# 12_UC_Specific_Performance_Benchmarks — Benchmarks de Performance Específicos del UC UMA-07: Importación Masiva de Equinos Legacy

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-07 — Importación Masiva de Equinos Legacy  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-26  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Benchmarks de Performance — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por SREs, Performance Engineers, Architects, Data Architects, Legal Counsel, Compliance Officers, DPOs y auditores de SLA regulatorio y ético  
> **Estándar de Referencia:** ISO 25010 (Performance Efficiency), SPEC, TPC, OWASP MASVS Performance, Load Testing Best Practices, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 25  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodología de Benchmarking](#2-metodología-de-benchmarking)
- [3. Arquitectura de Referencia para Benchmarks](#3-arquitectura-de-referencia-para-benchmarks)
- [4. Benchmarks por Componente](#4-benchmarks-por-componente)
- [5. Benchmarks por Operación CRUD+Migration+Async+Rollback](#5-benchmarks-por-operación-crudmigrationasyncrollback)
- [6. Benchmarks de Optimistic Locking](#6-benchmarks-de-optimistic-locking)
- [7. Benchmarks de Circuit Breakers](#7-benchmarks-de-circuit-breakers)
- [8. Benchmarks de Parseo Multi-formato](#8-benchmarks-de-parseo-multi-formato)
- [9. Benchmarks de Transformación de Datos](#9-benchmarks-de-transformación-de-datos)
- [10. Benchmarks de Detección de Duplicados](#10-benchmarks-de-detección-de-duplicados)
- [11. Benchmarks de Asignación de IDs](#11-benchmarks-de-asignación-de-ids)
- [12. Benchmarks de Procesamiento por Lotes](#12-benchmarks-de-procesamiento-por-lotes)
- [13. Benchmarks de Rollback Transaccional](#13-benchmarks-de-rollback-transaccional)
- [14. Benchmarks de Checkpointing](#14-benchmarks-de-checkpointing)
- [15. Benchmarks Criptográficos (ZKP + PQC + LTV + AES-256-GCM)](#15-benchmarks-criptográficos-zkp--pqc--ltv--aes-256-gcm)
- [16. Benchmarks de Sandbox Execution](#16-benchmarks-de-sandbox-execution)
- [17. Benchmarks de Jobs de Reintento](#17-benchmarks-de-jobs-de-reintento)
- [18. Benchmarks de Append-Only Tables](#18-benchmarks-de-append-only-tables)
- [19. Benchmarks de Base de Datos](#19-benchmarks-de-base-de-datos)
- [20. Benchmarks de Cache (Redis)](#20-benchmarks-de-cache-redis)
- [21. Benchmarks de Event Streaming (Kafka)](#21-benchmarks-de-event-streaming-kafka)
- [22. Benchmarks de Integraciones Externas](#22-benchmarks-de-integraciones-externas)
- [23. Pruebas de Carga (Load Testing)](#23-pruebas-de-carga-load-testing)
- [24. Pruebas de Estrés (Stress Testing)](#24-pruebas-de-estrés-stress-testing)
- [25. Pruebas de Spike (Spike Testing)](#25-pruebas-de-spike-spike-testing)
- [26. Pruebas de Resistencia (Endurance Testing)](#26-pruebas-de-resistencia-endurance-testing)
- [27. Optimizaciones de Performance](#27-optimizaciones-de-performance)
- [28. Monitoreo y Alertas](#28-monitoreo-y-alertas)
- [29. ADRs de Performance](#29-adrs-de-performance)
- [30. Riesgos Específicos de Performance](#30-riesgos-específicos-de-performance)
- [31. Referencias Cruzadas](#31-referencias-cruzadas)
- [32. Historial de Cambios](#32-historial-de-cambios)
- [33. Anexos](#33-anexos)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **UC-Specific Performance Benchmarks** define los **targets de performance medibles** y las **estrategias de testing** para el caso de uso **UMA-07: Importación Masiva de Equinos Legacy**. A diferencia de UC06 (operaciones CRUD+Genealogía+Certificación+DNA con foco en validación regulatoria), UC07 implica **operaciones de migración masiva con procesamiento asíncrono, rollback transaccional y protección de datos legacy** con particularidades críticas de performance:

1. **Importación masiva** de miles/millones de equinos desde sistemas legacy
2. **Soporte multi-formato** (CSV, Excel, JSON, XML, archivos legacy propietarios)
3. **Mapeo configurable** de campos legacy al esquema HAYATE
4. **Transformación de datos** legacy con validación masiva
5. **Detección de duplicados en bulk** con integración UMA-05
6. **Asignación automática de IDs** en bulk con integración UMA-04
7. **Procesamiento asíncrono** con jobs en cola y dashboard de progreso
8. **Rollback transaccional** completo en caso de errores críticos
9. **Modo dry-run** para validación previa sin persistir cambios
10. **Transformación custom** con scripts configurables en sandbox
11. **Resolución asistida** de datos inconsistentes
12. **Checkpointing** para recovery ante fallos
13. **Protección especial** para datos legacy (GDPR Art. 25) con cifrado AES-256-GCM y ZKP
14. **Integración bidireccional** con UMA-03, UMA-04, UMA-05
15. **Fallback graceful** a validación manual, notificación diferida y certificado temporal
16. **Cumplimiento de estándares** ISO 11784/11785, UELN, SENASA Res. 211/2019, Ley 14.346

### 1.2. Propósito

1. **Definir benchmarks cuantitativos** para cada operación CRUD+Migration+Async+Rollback y componente
2. **Establecer metodologías de testing** reproducibles y automatizables
3. **Identificar bottlenecks** potenciales específicos de UC07 (parseo multi-formato, transformación, sandbox execution, rollback, checkpointing)
4. **Validar SLAs** con pruebas de carga, estrés, spike y endurance
5. **Optimizar performance** con técnicas específicas (caching, batching, async, circuit breakers)
6. **Monitorear en producción** con métricas y alertas proactivas
7. **Documentar decisiones arquitectónicas** que impactan performance (ADRs)
8. **Gestionar riesgos** de performance con planes de contingencia
9. **Garantizar compliance regulatorio y ético** sin sacrificar performance

### 1.3. Diferencias Clave con UC06

| Aspecto | UMA-06 (Registro Nacimiento) | UMA-07 (Importación Masiva) |
|---------|------------------------------|------------------------------|
| **Operaciones** | 6 CRUD+Genealogía+Cert+DNA | **6 CRUD+Migration+Async+Rollback** |
| **Volumen** | 1 registro | **Miles/millones de registros** |
| **Multi-formato** | No | **Sí (CSV, Excel, JSON, XML, legacy)** |
| **Async processing** | No | **Sí (jobs en cola)** |
| **Data transformation** | No | **Sí (legacy → HAYATE)** |
| **Field mapping** | No | **Sí (configurable)** |
| **Rollback** | Sí (parcial) | **Sí (transaccional completo)** |
| **Checkpointing** | No | **Sí (recovery points)** |
| **Sandbox execution** | No | **Sí (scripts custom)** |
| **Circuit breakers** | 4 (Stud Book, SENASA, DNA Lab, KIZUSHI) | **5** (UMA-05, UMA-04, SENASA, Stud Books, File Parser) |
| **ZKP** | Sí (datos DNA) | **Sí (datos legacy)** |
| **Latencia p95 target** | < 3500ms (registro completo con validación stud book) | **< 3500ms por 1000 registros** |
| **Throughput target** | 300 req/s | **10,000 registros/minuto** |

### 1.4. Alcance

Este documento cubre:

- ✅ **Benchmarks por componente** (30+ componentes: API, Services, Migration, Job, Checkpoint, DB, Cache, Queue, External, Crypto, Sandbox)
- ✅ **Benchmarks por operación CRUD+Migration+Async+Rollback** (6 operaciones: iniciar importación, pausar/reanudar/cancelar, ejecutar rollback, consultar progreso, consultar logs, generar reporte)
- ✅ **Benchmarks específicos** de optimistic locking, circuit breakers, parseo multi-formato, transformación de datos, detección de duplicados, asignación de IDs, procesamiento por lotes, rollback transaccional, checkpointing, ZKP, encryption, sandbox execution, jobs de reintento, append-only
- ✅ **4 tipos de pruebas** (Load, Stress, Spike, Endurance)
- ✅ **Benchmarks específicos** para PostgreSQL, Redis, Kafka, S3 WORM
- ✅ **Benchmarks criptográficos** para ZKP, PQC (ML-DSA-65, Ed25519, SHA-512), LTV, AES-256-GCM
- ✅ **Benchmarks de integraciones** externas (SENASA, Stud Books, UMA-03, UMA-04, UMA-05)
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
| **PB4** | **Escalabilidad** | Tests pueden escalar de 1 a 10,000,000 registros | Herramientas de load testing distribuidas |
| **PB5** | **Observabilidad** | Métricas detalladas durante tests | OpenTelemetry + APM + logs |
| **PB6** | **Automatización** | Tests ejecutados en CI/CD | GitHub Actions + k6 + Grafana |
| **PB7** | **Baseline** | Comparación contra versión anterior | Historical data + regression detection |
| **PB8** | **Percentiles** | No solo promedios, sino p50, p95, p99 | Latency distributions |
| **PB9** | **Error Rates** | Performance incluye tasa de errores | Success rate + error breakdown |
| **PB10** | **Resource Usage** | CPU, memory, I/O, network | System metrics durante tests |
| **PB11** | **Migration-Aware** | Benchmarks específicos por operación de migración | 6 operaciones benchmarked |
| **PB12** | **Bulk-Operation-Aware** | Benchmarks específicos de operaciones masivas | Batch processing benchmarks |
| **PB13** | **Async-Processing-Aware** | Benchmarks específicos de procesamiento asíncrono | Job scheduler benchmarks |
| **PB14** | **Rollback-Aware** | Benchmarks específicos de rollback transaccional | Rollback performance |
| **PB15** | **Sandbox-Aware** | Benchmarks específicos de ejecución en sandbox | Sandbox execution performance |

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
| **Sandbox Monitor** | Performance de sandbox execution | Monitoreo de VMs | Requiere instrumentación |
| **Circuit Breaker Monitor** | Performance de circuit breakers | Monitoreo de estado | Requiere instrumentación |

### 2.3. Ambiente de Benchmarking

**Especificaciones del ambiente de testing:**

| Componente | Especificación | Justificación |
|------------|----------------|---------------|
| **API Servers** | 3x m5.xlarge (4 vCPU, 16GB RAM) | Production-like, HA |
| **PostgreSQL** | 1x r5.2xlarge (8 vCPU, 64GB RAM) | Production primary |
| **PostgreSQL Read Replica** | 1x r5.xlarge (4 vCPU, 32GB RAM) | Read scaling |
| **Redis** | 1x r5.large (2 vCPU, 16GB RAM) | Cache + circuit breakers + locks + checkpoints |
| **Kafka** | 3x m5.xlarge (4 vCPU, 16GB RAM) | Event streaming HA |
| **Migration Services** | 1x m5.xlarge (4 vCPU, 16GB RAM) | Parseo + transformación |
| **Job Services** | 1x m5.xlarge (4 vCPU, 16GB RAM) | Procesamiento asíncrono |
| **Checkpoint Services** | 1x m5.large (2 vCPU, 8GB RAM) | Recovery points |
| **Sandbox Cluster** | 1x m5.xlarge (4 vCPU, 16GB RAM) | Scripts custom |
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
| **VM2** | 3.9.x | Sandbox isolation para JavaScript |
| **Python** | 3.11 | Process isolation para scripts Python |
| **k6** | 0.47.0 | Distributed mode, 5 instances |

---

## 3. Arquitectura de Referencia para Benchmarks

### 3.1. Diagrama de Arquitectura de Performance

```plantuml
@startuml UC07_Performance_Architecture
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Arquitectura de Referencia para Benchmarks — UC07 (疾風)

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
    rectangle "CRUD+Migration+Async+Rollback Managers" as CRUD
    rectangle "Migration Services" as MigrationSvc
    rectangle "Job Services" as JobSvc
    rectangle "Checkpoint Services" as CheckpointSvc
}

package "🔐 Auth Layer" {
    rectangle "SHUGO IAM\n(OAuth 2.0 + OIDC)" as SHUGO
    rectangle "Redis Cache\n(Sessions + Tokens + CB State + Checkpoints)" as RedisAuth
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

package "🔄 Migration Layer" {
    rectangle "Migration Services\n(m5.xlarge)" as Migration
    rectangle "File Parsers\n(CSV, Excel, JSON, XML, Legacy)" as Parsers
    rectangle "Data Transformers" as Transformers
}

package "🧪 Sandbox Layer" {
    rectangle "Sandbox Cluster\n(m5.xlarge)" as Sandbox
    rectangle "VM2 (JavaScript)" as VM2
    rectangle "Python Processes" as PyProc
}

package "🔗 External Regulatory Services" {
    rectangle "SENASA API" as SENASA
    rectangle "Stud Book APIs" as StudBooksExt
    rectangle "UMA-03" as UMA03
    rectangle "UMA-04" as UMA04
    rectangle "UMA-05" as UMA05
}

package "📦 Legacy Systems" {
    rectangle "Sistemas Legacy\n(CSV, Excel, JSON, XML, propietarios)" as Legacy
}

LG1 --> Gateway : "20 req/s"
LG2 --> Gateway : "20 req/s"
LG3 --> Gateway : "20 req/s"
LG4 --> Gateway : "20 req/s"
LG5 --> Gateway : "20 req/s"

Gateway --> UMA1 : "Load balanced"
Gateway --> UMA2 : "Load balanced"
Gateway --> UMA3 : "Load balanced"

UMA1 --> CRUD : "CRUD+Migration+Async+Rollback operations"
UMA1 --> MigrationSvc : "Parse + Transform"
UMA1 --> JobSvc : "Schedule jobs"
UMA1 --> CheckpointSvc : "Save checkpoints"
UMA1 --> SHUGO : "AuthN/AuthZ"
UMA1 --> RedisAuth : "Token cache + CB state + checkpoints"
UMA1 --> PGPrimary : "Write operations (ACID + Optimistic Locking)"
UMA1 --> PGReplica : "Read operations (audit trail)"
UMA1 --> RedisCache : "Data cache + circuit breakers + locks + checkpoints"
UMA1 --> Kafka : "Publish events"
UMA1 --> SENASA : "Notificar importación"
UMA1 --> StudBooksExt : "Notificar registro"
UMA1 --> UMA03 : "Regularizar equinos"
UMA1 --> UMA04 : "Asignar IDs"
UMA1 --> UMA05 : "Detectar duplicados"

MigrationSvc --> Migration : "Parse + Transform"
Migration --> Parsers : "Multi-format parsing"
Migration --> Transformers : "Data transformation"
Migration --> Sandbox : "Custom scripts"
Sandbox --> VM2 : "JavaScript execution"
Sandbox --> PyProc : "Python execution"
Legacy --> Parsers : "Archivos legacy"

note right of CRUD
  **CRUD+Migration+Async+Rollback Managers:**
  - ImportacionCoordinator
  - FileValidator
  - MappingConfigurator
  - DataTransformer
  - DataValidator
  - DuplicateDetector
  - IDAssigner
  - BatchProcessor
  - ProgressTracker
  - RollbackManager
  - ReportGenerator
  - FallbackManager
end note

note right of MigrationSvc
  **Migration Services:**
  - Parseo multi-formato
  - Transformación legacy → HAYATE
  - Validación masiva
end note

note right of JobSvc
  **Job Services:**
  - Procesamiento asíncrono
  - Reintentos con backoff
  - Distributed locks
end note

note right of CheckpointSvc
  **Checkpoint Services:**
  - Recovery points
  - Progress tracking
  - Distributed locks
end note

note right of Sandbox
  **Sandbox Cluster:**
  - VM2 para JavaScript
  - Process isolation para Python
  - Timeouts estrictos
  - Memory limits
end note

note right of PGPrimary
  **CRUD+Migration+Async+Rollback Operations:**
  - INSERT importaciones
  - INSERT batches
  - INSERT registros
  - INSERT errores
  - INSERT logs (append-only)
  - INSERT reportes
  - INSERT mapeos
  - INSERT transformaciones
  - INSERT equinos_importados
  - INSERT archivos_legacy (append-only)
  - INSERT checkpoints
  - INSERT jobs
  - Soft DELETE
  - Optimistic locking
end note

@enduml
```

### 3.2. Flujos de Datos Críticos para Performance

| Flujo | Componentes Involucrados | Latencia Target | Bottleneck Potencial |
|-------|--------------------------|-----------------|----------------------|
| **F01: Inicio de importación completa** | Gateway → UMA → Migration → PG → KIZUSHI → NOTIFY | < 3500ms por 1000 registros | Parseo multi-formato |
| **F02: Parseo de archivo** | Migration → Parsers | < 500ms por MB | I/O intensivo |
| **F03: Transformación de datos** | Migration → Transformers → Sandbox | < 300ms por 1000 registros | Sandbox execution |
| **F04: Detección de duplicados** | UMA → UMA-05 | < 100ms por registro | ML inference intensivo |
| **F05: Asignación de IDs** | UMA → UMA-04 | < 50ms por registro | Contención en secuencias |
| **F06: Procesamiento por lotes** | JobSvc → BatchProcessor | Variable | Distributed locks |
| **F07: Rollback transaccional** | RollbackManager → PG | < 5000ms | Transacción ACID compleja |
| **F08: Checkpointing** | CheckpointSvc → Redis | < 100ms | Redis latency |
| **F09: Sellado PQC + LTV** | SealingManager → KIZUSHI → S3 | < 500ms | ML-DSA-65 signing |
| **F10: ZKP proof generation** | Sandbox → ZKP Service | < 500ms | ZKP computation |
| **F11: AES-256-GCM encryption** | Migration → Encryption Service | < 100ms | Encryption overhead |
| **F12: Sandbox execution** | Sandbox → VM2/Python | < 500ms | Process isolation |
| **F13: Circuit breaker state check** | UMA → Redis | < 5ms | Redis latency |
| **F14: Optimistic lock check** | PG (SELECT version + UPDATE) | < 10ms | DB latency |
| **F15: Append-only write** | PG (INSERT + trigger) | < 20ms | Trigger overhead |
| **F16: Publicación de eventos** | UMA → Kafka | < 20ms | Kafka producer latency |
| **F17: Notificaciones regulatorias** | UMA → SENASA + Stud Books + NOTIFY | < 500ms | External API latency |
| **F18: Generación de secuencia de lotes** | UMA → Redis | < 10ms | Redis latency + lock |
| **F19: Job de reintento** | JobSvc → UMA | < 100ms | Scheduler overhead |
| **F20: Fallback a validación manual** | UMA → Ticket Service | < 100ms | Ticket creation |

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
| **Request handling** | < 3500ms/1000 | 1500ms | 2500ms | 3500ms | 1,000 req/s | < 0.1% |
| **CRUD+Migration+Async+Rollback logic** | < 3000ms/1000 | 1500ms | 2500ms | 3000ms | 1,000 req/s | < 0.1% |
| **Validation (input + business rules)** | < 50ms | 25ms | 45ms | 50ms | 5,000 req/s | < 0.01% |
| **Optimistic locking check** | < 10ms | 5ms | 8ms | 10ms | 10,000 ops/s | < 0.01% |
| **Event emission** | < 20ms | 10ms | 18ms | 20ms | 5,000 req/s | < 0.01% |
| **Response serialization** | < 5ms | 2ms | 4ms | 5ms | 20,000 req/s | < 0.01% |

### 4.3. Migration Services

| Service | Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|---------|--------|-----|-----|-----|------------|------------|
| **FileParser (CSV)** | Parseo de archivo CSV | < 200ms/MB | 100ms | 180ms | 200ms | 5 MB/s | < 0.1% |
| **FileParser (Excel)** | Parseo de archivo Excel | < 500ms/MB | 250ms | 450ms | 500ms | 2 MB/s | < 0.1% |
| **FileParser (JSON)** | Parseo de archivo JSON | < 150ms/MB | 75ms | 135ms | 150ms | 6 MB/s | < 0.1% |
| **FileParser (XML)** | Parseo de archivo XML | < 300ms/MB | 150ms | 270ms | 300ms | 3 MB/s | < 0.1% |
| **FileParser (Legacy)** | Parseo de archivo legacy | < 1000ms/MB | 500ms | 900ms | 1000ms | 1 MB/s | < 1% |
| **DataTransformer** | Transformación de datos | < 300ms/1000 | 150ms | 270ms | 300ms | 3,000 registros/s | < 0.5% |
| **LegacyDataParser** | Parseo de datos legacy | < 500ms/MB | 250ms | 450ms | 500ms | 2 MB/s | < 0.5% |
| **DataValidator** | Validación de datos | < 200ms/1000 | 100ms | 180ms | 200ms | 5,000 registros/s | < 0.1% |
| **MappingConfigurator** | Configuración de mapeo | < 100ms | 50ms | 90ms | 100ms | 10,000 ops/s | < 0.01% |

### 4.4. Job Services

| Service | Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|---------|--------|-----|-----|-----|------------|------------|
| **BatchProcessor** | Procesamiento por lotes | < 1000ms/lote | 500ms | 900ms | 1000ms | 100 lotes/min | < 1% |
| **JobSchedulerService** | Programación de jobs | < 100ms | 50ms | 90ms | 100ms | 1,000 ops/s | < 0.01% |
| **JobExecutor** | Ejecución de job | < 5000ms | 2500ms | 4500ms | 5000ms | 20 jobs/min | < 1% |
| **RetryManager** | Gestión de reintentos | < 100ms | 50ms | 90ms | 100ms | 1,000 ops/s | < 0.01% |

### 4.5. Checkpoint Services

| Service | Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|---------|--------|-----|-----|-----|------------|------------|
| **CheckpointManager** | Guardado de checkpoint | < 100ms | 50ms | 90ms | 100ms | 1,000 ops/s | < 0.01% |
| **CheckpointRestorer** | Restauración de checkpoint | < 200ms | 100ms | 180ms | 200ms | 500 ops/s | < 0.01% |
| **CheckpointValidator** | Validación de checkpoint | < 50ms | 25ms | 45ms | 50ms | 2,000 ops/s | < 0.01% |

### 4.6. CRUD+Migration+Async+Rollback Managers

| Manager | Métrica | Target | p50 | p95 | p99 | Throughput |
|---------|---------|--------|-----|-----|-----|------------|
| **ImportacionCoordinator** | Inicio de importación | < 3500ms/1000 | 1500ms | 2500ms | 3500ms | 300 ops/s |
| **FileValidator** | Validación de archivo | < 100ms | 50ms | 90ms | 100ms | 1,000 ops/s |
| **MappingConfigurator** | Configuración de mapeo | < 100ms | 50ms | 90ms | 100ms | 1,000 ops/s |
| **DataTransformer** | Transformación de datos | < 300ms/1000 | 150ms | 270ms | 300ms | 3,000 ops/s |
| **DataValidator** | Validación de datos | < 200ms/1000 | 100ms | 180ms | 200ms | 5,000 ops/s |
| **DuplicateDetector** | Detección de duplicados | < 100ms/registro | 50ms | 90ms | 100ms | 10,000 ops/s |
| **IDAssigner** | Asignación de IDs | < 50ms/registro | 25ms | 45ms | 50ms | 20,000 ops/s |
| **BatchProcessor** | Procesamiento por lotes | < 1000ms/lote | 500ms | 900ms | 1000ms | 100 ops/s |
| **ProgressTracker** | Tracking de progreso | < 50ms | 25ms | 45ms | 50ms | 2,000 ops/s |
| **RollbackManager** | Rollback transaccional | < 5000ms | 2500ms | 4500ms | 5000ms | 20 ops/s |
| **ReportGenerator** | Generación de reporte | < 1000ms | 500ms | 900ms | 1000ms | 100 ops/s |
| **FallbackManager** | Manejo de fallbacks | < 100ms | 50ms | 90ms | 100ms | 1,000 ops/s |
| **NotificationService** | Notificaciones regulatorias | < 500ms | 250ms | 450ms | 500ms | 200 ops/s |
| **ScriptValidator** | Validación de script | < 500ms | 250ms | 450ms | 500ms | 200 ops/s |
| **ResolutionAssistant** | Asistencia en resolución | < 1000ms | 500ms | 900ms | 1000ms | 100 ops/s |
| **ErrorManager** | Gestión de errores | < 100ms | 50ms | 90ms | 100ms | 1,000 ops/s |
| **StatisticsCalculator** | Cálculo de estadísticas | < 500ms | 250ms | 450ms | 500ms | 200 ops/s |
| **LegacyDataEncryption** | Cifrado de datos legacy | < 100ms | 50ms | 90ms | 100ms | 1,000 ops/s |
| **UMA03Integration** | Integración con UMA-03 | < 500ms | 250ms | 450ms | 500ms | 200 ops/s |
| **UMA04Integration** | Integración con UMA-04 | < 500ms | 250ms | 450ms | 500ms | 200 ops/s |
| **UMA05Integration** | Integración con UMA-05 | < 1000ms | 500ms | 900ms | 1000ms | 100 ops/s |

### 4.7. Regulatory Services (SENASA, Stud Books, UMA-03, UMA-04, UMA-05)

| Métrica | Target | p50 | p95 | p99 | Timeout | Fallback |
|---------|--------|-----|-----|-----|---------|----------|
| **SENASA validation** | < 2000ms | 1000ms | 1800ms | 2000ms | 2000ms | Job diferido |
| **Stud Book validation** | < 2000ms | 1000ms | 1800ms | 2000ms | 2000ms | Validación manual |
| **UMA-03 regularization** | < 500ms | 250ms | 450ms | 500ms | 1000ms | Buffer + retry |
| **UMA-04 ID assignment** | < 500ms | 250ms | 450ms | 500ms | 1000ms | Asignación local |
| **UMA-05 duplicate detection** | < 1000ms | 500ms | 900ms | 1000ms | 2000ms | Detección local |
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
| **INSERT (importacion)** | < 10ms | 5ms | 8ms | 10ms | 2,000 qps | < 0.01% |
| **INSERT (batch)** | < 10ms | 5ms | 8ms | 10ms | 2,000 qps | < 0.01% |
| **INSERT (registro)** | < 10ms | 5ms | 8ms | 10ms | 2,000 qps | < 0.01% |
| **INSERT (error)** | < 10ms | 5ms | 8ms | 10ms | 2,000 qps | < 0.01% |
| **INSERT (log append-only)** | < 15ms | 8ms | 12ms | 15ms | 1,500 qps | < 0.01% |
| **INSERT (reporte)** | < 10ms | 5ms | 8ms | 10ms | 2,000 qps | < 0.01% |
| **INSERT (archivo legacy)** | < 15ms | 8ms | 12ms | 15ms | 1,500 qps | < 0.01% |
| **INSERT (checkpoint)** | < 15ms | 8ms | 12ms | 15ms | 1,500 qps | < 0.01% |
| **INSERT (job)** | < 10ms | 5ms | 8ms | 10ms | 2,000 qps | < 0.01% |
| **INSERT (equino importado)** | < 10ms | 5ms | 8ms | 10ms | 2,000 qps | < 0.01% |
| **UPDATE (with optimistic locking)** | < 15ms | 8ms | 12ms | 15ms | 1,500 qps | < 0.01% |
| **Soft DELETE** | < 10ms | 5ms | 8ms | 10ms | 2,000 qps | < 0.01% |
| **Optimistic lock conflict** | < 5ms | 2ms | 4ms | 5ms | 10,000 qps | < 0.01% |
| **State transition trigger** | < 2ms | 1ms | 2ms | 3ms | 5,000 tps | < 0.01% |
| **Encryption trigger (legacy)** | < 5ms | 2ms | 4ms | 5ms | 2,000 tps | < 0.01% |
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

### 4.13. Sandbox Execution

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **VM2 sandbox creation** | < 50ms | 25ms | 45ms | 50ms | 20 ops/s | < 0.1% |
| **VM2 script execution (1KB)** | < 100ms | 50ms | 90ms | 100ms | 10 ops/s | < 0.5% |
| **VM2 script execution (10KB)** | < 300ms | 150ms | 270ms | 300ms | 3 ops/s | < 1% |
| **VM2 sandbox destruction** | < 20ms | 10ms | 18ms | 20ms | 50 ops/s | < 0.1% |
| **Python process creation** | < 100ms | 50ms | 90ms | 100ms | 10 ops/s | < 0.1% |
| **Python script execution (1KB)** | < 200ms | 100ms | 180ms | 200ms | 5 ops/s | < 0.5% |
| **Python script execution (10KB)** | < 500ms | 250ms | 450ms | 500ms | 2 ops/s | < 1% |
| **Python process destruction** | < 50ms | 25ms | 45ms | 50ms | 20 ops/s | < 0.1% |
| **Total sandbox execution** | < 500ms | 250ms | 450ms | 500ms | 2 ops/s | < 0.5% |

---

## 5. Benchmarks por Operación CRUD+Migration+Async+Rollback

### 5.1. Operación: Iniciar Importación Completa (POST /v1/importaciones/iniciar)

**Descripción:** Inicio completo de importación masiva con parseo, transformación, validación, detección de duplicados, asignación de IDs y procesamiento asíncrono.

| Escenario | p50 | p95 | p99 | Throughput | Error Rate |
|-----------|-----|-----|-----|------------|------------|
| **Happy path (archivo CSV 100MB)** | 1500ms | 2500ms | 3500ms | 300 req/s | < 0.5% |
| **Happy path (archivo Excel 500MB)** | 2500ms | 4000ms | 5000ms | 200 req/s | < 0.5% |
| **Happy path (archivo JSON 200MB)** | 1800ms | 3000ms | 4000ms | 250 req/s | < 0.5% |
| **Happy path (archivo XML 300MB)** | 2200ms | 3500ms | 4500ms | 220 req/s | < 0.5% |
| **Happy path (archivo legacy 100MB)** | 3000ms | 5000ms | 6000ms | 150 req/s | < 1% |
| **Con transformación custom** | 2000ms | 3200ms | 4200ms | 250 req/s | < 0.5% |
| **Con detección de duplicados** | 1700ms | 2700ms | 3700ms | 280 req/s | < 0.5% |
| **Con fallback a asignación local** | 1600ms | 2600ms | 3600ms | 290 req/s | < 1% |
| **Con fallback a detección local** | 1650ms | 2650ms | 3650ms | 285 req/s | < 1% |
| **Con idempotency key (cache hit)** | 100ms | 200ms | 300ms | 1,000 req/s | < 0.01% |
| **Con regulatory cache hit** | 800ms | 1500ms | 1800ms | 400 req/s | < 0.5% |

**Breakdown de latencia (Happy Path con archivo CSV 100MB):**

| Fase | Duración p50 | Duración p95 | % del Total |
|------|--------------|--------------|-------------|
| **Autenticación (SHUGO)** | 25ms | 42ms | 1.7% |
| **Autorización (SHUGO)** | 25ms | 42ms | 1.7% |
| **Validación de archivo** | 50ms | 90ms | 3.3% |
| **Parseo de archivo** | 100ms | 180ms | 6.7% |
| **Configuración de mapeo** | 50ms | 90ms | 3.3% |
| **Transformación de datos** | 150ms | 270ms | 10% |
| **Validación de datos** | 100ms | 180ms | 6.7% |
| **Detección de duplicados** | 500ms | 900ms | 33.3% |
| **Asignación de IDs** | 250ms | 450ms | 16.7% |
| **Programación de job** | 50ms | 90ms | 3.3% |
| **Emisión de eventos** | 10ms | 15ms | 0.7% |
| **Sellado PQC + LTV** | 300ms | 450ms | 20% |
| **Notificaciones** | 300ms | 450ms | 20% |
| **Construcción de response** | 5ms | 10ms | 0.3% |
| **TOTAL** | **1500ms** | **2500ms** | **100%** |

### 5.2. Operación: Pausar/Reanudar/Cancelar Importación

| Escenario | p50 | p95 | p99 | Throughput | Error Rate |
|-----------|-----|-----|-----|------------|------------|
| **Pausar importación** | 100ms | 180ms | 200ms | 1,000 req/s | < 0.1% |
| **Reanudar importación** | 150ms | 250ms | 300ms | 800 req/s | < 0.1% |
| **Cancelar importación** | 200ms | 350ms | 400ms | 500 req/s | < 0.1% |

### 5.3. Operación: Ejecutar Rollback (POST /v1/importaciones/{id}/rollback)

| Escenario | p50 | p95 | p99 | Throughput | Error Rate |
|-----------|-----|-----|-----|------------|------------|
| **Rollback de 100 registros** | 500ms | 900ms | 1000ms | 200 ops/s | < 0.5% |
| **Rollback de 1,000 registros** | 2500ms | 4500ms | 5000ms | 20 ops/s | < 0.5% |
| **Rollback de 10,000 registros** | 15000ms | 25000ms | 30000ms | 2 ops/s | < 1% |
| **Rollback de 100,000 registros** | 120000ms | 200000ms | 250000ms | 0.5 ops/s | < 1% |
| **Rollback con distributed lock** | +100ms | +180ms | +200ms | — | — |
| **Rollback con snapshot creation** | +200ms | +350ms | +400ms | — | — |
| **Rollback con notification** | +300ms | +450ms | +500ms | — | — |

### 5.4. Operación: Consultar Progreso (GET /v1/importaciones/{id}/progreso)

| Escenario | p50 | p95 | p99 | Throughput | Error Rate |
|-----------|-----|-----|-----|------------|------------|
| **Consulta simple (progreso)** | 50ms | 90ms | 100ms | 2,000 req/s | < 0.01% |
| **Consulta con batches** | 100ms | 180ms | 200ms | 1,000 req/s | < 0.01% |
| **Consulta con estadísticas** | 150ms | 250ms | 300ms | 800 req/s | < 0.01% |
| **Consulta con cache hit** | 10ms | 18ms | 20ms | 10,000 req/s | < 0.01% |

### 5.5. Operación: Consultar Logs (GET /v1/importaciones/{id}/logs)

| Escenario | p50 | p95 | p99 | Throughput | Error Rate |
|-----------|-----|-----|-----|------------|------------|
| **Consulta simple (10 entries)** | 50ms | 90ms | 100ms | 2,000 req/s | < 0.01% |
| **Consulta compleja (100 entries)** | 100ms | 180ms | 200ms | 1,000 req/s | < 0.01% |
| **Consulta con filtros** | 150ms | 250ms | 300ms | 800 req/s | < 0.01% |
| **Exportación JSON** | 500ms | 900ms | 1000ms | 200 req/s | < 0.1% |
| **Exportación PDF** | 1000ms | 1800ms | 2000ms | 100 req/s | < 0.5% |

### 5.6. Operación: Generar Reporte (GET /v1/importaciones/{id}/reporte)

| Escenario | p50 | p95 | p99 | Throughput | Error Rate |
|-----------|-----|-----|-----|------------|------------|
| **Reporte de estadísticas** | 500ms | 900ms | 1000ms | 200 req/s | < 0.1% |
| **Reporte de errores** | 600ms | 1000ms | 1200ms | 180 req/s | < 0.1% |
| **Reporte de duplicados** | 700ms | 1100ms | 1300ms | 170 req/s | < 0.1% |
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

**Mitigación:** Rate limiting por importación (máx 2 requests simultáneos) + distributed lock opcional.

### 6.3. Optimizaciones de Optimistic Locking

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Indexed version field** | -50% check time | B-Tree index on `version` column |
| **Atomic UPDATE with WHERE** | -30% conflict rate | Single atomic operation |
| **Exponential backoff on retry** | -60% contention | 100ms, 200ms, 400ms, 800ms |
| **Rate limiting per importación** | -80% conflicts | Max 2 concurrent requests per ID |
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

### 7.3. Circuit Breakers Específicos de UC07

| Circuit Breaker | Threshold | Timeout | Fallback |
|-----------------|-----------|---------|----------|
| **UMA-05 (Detección Duplicados)** | 5 fallos | 30s | Detección local |
| **UMA-04 (Asignación IDs)** | 5 fallos | 30s | Asignación local |
| **SENASA (Notificación)** | 5 fallos | 30s | Notificación diferida |
| **Stud Books (Notificación)** | 5 fallos | 30s | Notificación diferida |
| **File Parser (Parseo)** | 5 fallos | 30s | Error inmediato |

### 7.4. Optimizaciones de Circuit Breaker

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Redis state caching** | -80% state check latency | Local cache with 1s TTL |
| **Batch failure counting** | -50% Redis writes | Count failures in memory, flush every 5s |
| **Async state updates** | No bloquea request | Fire-and-forget Redis updates |
| **Circuit breaker per endpoint** | Mejor granularidad | Separate breakers for UMA-05/04/SENASA/StudBooks |
| **Health check probing** | Detección temprana | Periodic health checks to external APIs |

---

## 8. Benchmarks de Parseo Multi-formato

### 8.1. Operaciones de Parseo por Formato

| Formato | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Parseo CSV (1MB)** | < 200ms | 100ms | 180ms | 200ms | 5 MB/s | < 0.1% |
| **Parseo CSV (10MB)** | < 1500ms | 750ms | 1350ms | 1500ms | 6.7 MB/s | < 0.1% |
| **Parseo CSV (100MB)** | < 12000ms | 6000ms | 10800ms | 12000ms | 8.3 MB/s | < 0.1% |
| **Parseo Excel (1MB)** | < 500ms | 250ms | 450ms | 500ms | 2 MB/s | < 0.1% |
| **Parseo Excel (10MB)** | < 4000ms | 2000ms | 3600ms | 4000ms | 2.5 MB/s | < 0.1% |
| **Parseo Excel (100MB)** | < 35000ms | 17500ms | 31500ms | 35000ms | 2.9 MB/s | < 0.5% |
| **Parseo JSON (1MB)** | < 150ms | 75ms | 135ms | 150ms | 6.7 MB/s | < 0.1% |
| **Parseo JSON (10MB)** | < 1200ms | 600ms | 1080ms | 1200ms | 8.3 MB/s | < 0.1% |
| **Parseo JSON (100MB)** | < 10000ms | 5000ms | 9000ms | 10000ms | 10 MB/s | < 0.1% |
| **Parseo XML (1MB)** | < 300ms | 150ms | 270ms | 300ms | 3.3 MB/s | < 0.1% |
| **Parseo XML (10MB)** | < 2500ms | 1250ms | 2250ms | 2500ms | 4 MB/s | < 0.1% |
| **Parseo XML (100MB)** | < 22000ms | 11000ms | 19800ms | 22000ms | 4.5 MB/s | < 0.5% |
| **Parseo Legacy (1MB)** | < 1000ms | 500ms | 900ms | 1000ms | 1 MB/s | < 1% |
| **Parseo Legacy (10MB)** | < 8000ms | 4000ms | 7200ms | 8000ms | 1.25 MB/s | < 1% |
| **Parseo Legacy (100MB)** | < 70000ms | 35000ms | 63000ms | 70000ms | 1.4 MB/s | < 2% |

### 8.2. Comparación de Formatos

| Formato | Velocidad Relativa | Complejidad | Uso de Memoria |
|---------|-------------------|-------------|----------------|
| **JSON** | 🟢 Más rápido (1x) | Baja | Baja |
| **CSV** | 🟢 Rápido (1.3x) | Muy baja | Muy baja |
| **XML** | 🟡 Medio (2x) | Alta | Media |
| **Excel** | 🟠 Lento (2.5x) | Muy alta | Alta |
| **Legacy** | 🔴 Más lento (5x) | Extrema | Alta |

### 8.3. Optimizaciones de Parseo

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Streaming parsing** | -70% memory usage | Parsear en chunks |
| **Parallel parsing** | -50% latency | Parsear múltiples archivos en paralelo |
| **Format detection cache** | -30% detection time | Cache de detección de formato |
| **Schema validation** | -40% validation time | Validación de schema en streaming |
| **Lazy loading** | -60% initial load time | Cargar datos bajo demanda |

---

## 9. Benchmarks de Transformación de Datos

### 9.1. Operaciones de Transformación

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Transformación base (1000 registros)** | < 300ms | 150ms | 270ms | 300ms | 3,000 registros/s | < 0.5% |
| **Transformación base (10000 registros)** | < 2500ms | 1250ms | 2250ms | 2500ms | 4,000 registros/s | < 0.5% |
| **Transformación custom (1000 registros)** | < 500ms | 250ms | 450ms | 500ms | 2,000 registros/s | < 1% |
| **Transformación custom (10000 registros)** | < 4000ms | 2000ms | 3600ms | 4000ms | 2,500 registros/s | < 1% |
| **Transformación con sandbox VM2** | < 600ms | 300ms | 540ms | 600ms | 1,600 registros/s | < 1% |
| **Transformación con sandbox Python** | < 800ms | 400ms | 720ms | 800ms | 1,250 registros/s | < 1% |

### 9.2. Transformaciones Específicas

| Tipo de Transformación | Tiempo | Throughput | Complejidad |
|------------------------|--------|------------|-------------|
| **Mapeo simple de campos** | < 50ms/1000 | 20,000 registros/s | Baja |
| **Conversión de fechas** | < 100ms/1000 | 10,000 registros/s | Media |
| **Normalización de texto** | < 150ms/1000 | 6,600 registros/s | Media |
| **Cálculos matemáticos** | < 200ms/1000 | 5,000 registros/s | Alta |
| **Validación de reglas de negocio** | < 250ms/1000 | 4,000 registros/s | Alta |
| **Scripts custom simples** | < 400ms/1000 | 2,500 registros/s | Muy alta |
| **Scripts custom complejos** | < 800ms/1000 | 1,250 registros/s | Extrema |

### 9.3. Optimizaciones de Transformación

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Batch transformation** | -60% latency | Transformar múltiples registros en lote |
| **Compiled scripts** | -50% execution time | Compilar scripts antes de ejecución |
| **Cache de transformaciones** | -80% repeated transforms | Cache de transformaciones comunes |
| **Parallel processing** | -70% total time | Procesar lotes en paralelo |
| **Lazy evaluation** | -30% initial time | Evaluar solo lo necesario |

---

## 10. Benchmarks de Detección de Duplicados

### 10.1. Operaciones de Detección

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Detección con UMA-05 (1 registro)** | < 100ms | 50ms | 90ms | 100ms | 10 registros/s | < 1% |
| **Detección con UMA-05 (1000 registros)** | < 5000ms | 2500ms | 4500ms | 5000ms | 200 registros/s | < 1% |
| **Detección con UMA-05 (10000 registros)** | < 40000ms | 20000ms | 36000ms | 40000ms | 250 registros/s | < 1% |
| **Detección local (1 registro)** | < 20ms | 10ms | 18ms | 20ms | 50 registros/s | < 0.1% |
| **Detección local (1000 registros)** | < 1500ms | 750ms | 1350ms | 1500ms | 666 registros/s | < 0.1% |
| **Detección local (10000 registros)** | < 12000ms | 6000ms | 10800ms | 12000ms | 833 registros/s | < 0.1% |
| **Detección exacta** | < 50ms/1000 | 25ms | 45ms | 50ms | 20,000 registros/s | < 0.01% |
| **Detección probable (ML)** | < 200ms/1000 | 100ms | 180ms | 200ms | 5,000 registros/s | < 0.5% |

### 10.2. Comparación: UMA-05 vs Detección Local

| Método | Latencia | Precisión | Throughput | Fallback |
|--------|----------|-----------|------------|----------|
| **UMA-05 (ML)** | 100ms/registro | 99% | 10 registros/s | Detección local |
| **Detección local (exacta)** | 20ms/registro | 100% (solo exactos) | 50 registros/s | — |
| **Detección local (heurística)** | 50ms/registro | 85% | 20 registros/s | — |
| **Detección híbrida** | 70ms/registro | 95% | 14 registros/s | — |

### 10.3. Optimizaciones de Detección

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Batch detection** | -70% latency | Detectar duplicados en lotes |
| **Index optimization** | -50% query time | Índices específicos para detección |
| **Cache de detecciones** | -80% repeated detections | Cache de detecciones previas |
| **Async detection** | No bloquea request | Detección en background |
| **ML model caching** | -30% inference time | Cache de modelos ML |

---

## 11. Benchmarks de Asignación de IDs

### 11.1. Operaciones de Asignación

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Asignación con UMA-04 (1 registro)** | < 50ms | 25ms | 45ms | 50ms | 20 registros/s | < 0.5% |
| **Asignación con UMA-04 (1000 registros)** | < 2500ms | 1250ms | 2250ms | 2500ms | 400 registros/s | < 0.5% |
| **Asignación con UMA-04 (10000 registros)** | < 20000ms | 10000ms | 18000ms | 20000ms | 500 registros/s | < 0.5% |
| **Asignación local (1 registro)** | < 10ms | 5ms | 8ms | 10ms | 100 registros/s | < 0.1% |
| **Asignación local (1000 registros)** | < 800ms | 400ms | 720ms | 800ms | 1,250 registros/s | < 0.1% |
| **Asignación local (10000 registros)** | < 6000ms | 
| **Asignación de UELN** | < 20ms | 10ms | 18ms | 20ms | 50 registros/s | < 0.01% |
| **Asignación de DID** | < 15ms | 8ms | 13ms | 15ms | 66 registros/s | < 0.01% |
| **Asignación de código de caso** | < 15ms | 8ms | 13ms | 15ms | 66 registros/s | < 0.01% |

### 11.2. Comparación: UMA-04 vs Asignación Local

| Método | Latencia | Throughput | Fallback |
|--------|----------|------------|----------|
| **UMA-04** | 50ms/registro | 20 registros/s | Asignación local |
| **Asignación local** | 10ms/registro | 100 registros/s | — |
| **Asignación híbrida** | 30ms/registro | 33 registros/s | — |

### 11.3. Optimizaciones de Asignación

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Batch assignment** | -60% latency | Asignar IDs en lotes |
| **Distributed locks** | -95% conflicts | Redis locks para secuencias |
| **Cache de IDs** | -80% assignment time | Cache de IDs generados |
| **Async assignment** | No bloquea request | Asignación en background |
| **Pre-generated IDs** | -50% initial time | Pre-generar IDs |

---

## 12. Benchmarks de Procesamiento por Lotes

### 12.1. Operaciones de Procesamiento por Lotes

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Procesamiento de lote (100 registros)** | < 500ms | 250ms | 450ms | 500ms | 200 lotes/min | < 0.5% |
| **Procesamiento de lote (1000 registros)** | < 1000ms | 500ms | 900ms | 1000ms | 100 lotes/min | < 0.5% |
| **Procesamiento de lote (10000 registros)** | < 8000ms | 4000ms | 7200ms | 8000ms | 12 lotes/min | < 1% |
| **Procesamiento paralelo de lotes** | < 2000ms | 1000ms | 1800ms | 2000ms | 50 lotes/min | < 0.5% |
| **Checkpoint save** | < 100ms | 50ms | 90ms | 100ms | 1,000 ops/s | < 0.01% |
| **Checkpoint restore** | < 200ms | 100ms | 180ms | 200ms | 500 ops/s | < 0.01% |

### 12.2. Escalabilidad de Procesamiento por Lotes

| Batch Size | Concurrent Workers | Total Time | Throughput | Resource Usage |
|------------|-------------------|------------|------------|----------------|
| **100 registros** | 10 | 500ms | 2,000 registros/s | CPU: 30%, Memory: 2GB |
| **1000 registros** | 10 | 1000ms | 1,000 registros/s | CPU: 40%, Memory: 3GB |
| **10000 registros** | 20 | 8000ms | 1,250 registros/s | CPU: 60%, Memory: 6GB |
| **100000 registros** | 20 | 60000ms | 1,666 registros/s | CPU: 70%, Memory: 8GB |
| **1000000 registros** | 50 | 500000ms | 2,000 registros/s | CPU: 90%, Memory: 16GB |

### 12.3. Optimizaciones de Procesamiento por Lotes

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Parallel batch processing** | -70% total time | Promise.all with max concurrency |
| **Batch caching** | -50% processing time | Cache de lotes procesados |
| **Progressive batch size** | -30% memory usage | Start small, scale up |
| **Async processing** | No bloquea request | Background job processing |
| **Distributed workers** | -80% total time | Multiple job processors |

---

## 13. Benchmarks de Rollback Transaccional

### 13.1. Operaciones de Rollback

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Rollback de 100 registros** | < 500ms | 250ms | 450ms | 500ms | 200 ops/s | < 0.5% |
| **Rollback de 1000 registros** | < 2500ms | 1250ms | 2250ms | 2500ms | 40 ops/s | < 0.5% |
| **Rollback de 10000 registros** | < 15000ms | 7500ms | 13500ms | 15000ms | 6 ops/s | < 1% |
| **Rollback de 100000 registros** | < 120000ms | 60000ms | 108000ms | 120000ms | 0.5 ops/s | < 1% |
| **Snapshot creation** | < 200ms | 100ms | 180ms | 200ms | 500 ops/s | < 0.1% |
| **Snapshot restoration** | < 300ms | 150ms | 270ms | 300ms | 333 ops/s | < 0.1% |
| **Distributed lock acquire** | < 100ms | 50ms | 90ms | 100ms | 1,000 ops/s | < 0.1% |
| **Distributed lock release** | < 50ms | 25ms | 45ms | 50ms | 2,000 ops/s | < 0.01% |

### 13.2. Rollback por Tipo de Entidad

| Tipo de Entidad | Tiempo por Registro | Throughput | Complejidad |
|-----------------|---------------------|------------|-------------|
| **Importacion** | < 10ms | 100 ops/s | Baja |
| **ImportacionBatch** | < 15ms | 66 ops/s | Media |
| **ImportacionRegistro** | < 20ms | 50 ops/s | Alta |
| **ImportacionError** | < 10ms | 100 ops/s | Baja |
| **ImportacionLog** | < 5ms | 200 ops/s | Muy baja |
| **ImportacionReporte** | < 10ms | 100 ops/s | Baja |
| **MapeoCampos** | < 10ms | 100 ops/s | Baja |
| **TransformacionCustom** | < 15ms | 66 ops/s | Media |
| **EquinoImportado** | < 25ms | 40 ops/s | Muy alta |

### 13.3. Optimizaciones de Rollback

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Batch rollback** | -60% total time | Revertir múltiples registros en lote |
| **Snapshot caching** | -50% snapshot creation | Cache de snapshots |
| **Async rollback** | No bloquea request | Rollback en background |
| **Distributed rollback** | -80% total time | Rollback distribuido |
| **Progressive rollback** | -30% memory usage | Rollback progresivo |

---

## 14. Benchmarks de Checkpointing

### 14.1. Operaciones de Checkpointing

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Checkpoint save (small)** | < 50ms | 25ms | 45ms | 50ms | 2,000 ops/s | < 0.01% |
| **Checkpoint save (medium)** | < 100ms | 50ms | 90ms | 100ms | 1,000 ops/s | < 0.01% |
| **Checkpoint save (large)** | < 500ms | 250ms | 450ms | 500ms | 200 ops/s | < 0.1% |
| **Checkpoint restore (small)** | < 100ms | 50ms | 90ms | 100ms | 1,000 ops/s | < 0.01% |
| **Checkpoint restore (medium)** | < 200ms | 100ms | 180ms | 200ms | 500 ops/s | < 0.01% |
| **Checkpoint restore (large)** | < 1000ms | 500ms | 900ms | 1000ms | 100 ops/s | < 0.1% |
| **Checkpoint validation** | < 50ms | 25ms | 45ms | 50ms | 2,000 ops/s | < 0.01% |
| **Checkpoint deletion** | < 20ms | 10ms | 18ms | 20ms | 5,000 ops/s | < 0.01% |

### 14.2. Checkpointing por Frecuencia

| Frecuencia | Overhead | Recovery Time | Storage |
|------------|----------|---------------|---------|
| **Cada registro** | Alto (+50%) | Muy bajo (< 1s) | Alto |
| **Cada 100 registros** | Medio (+20%) | Bajo (< 5s) | Medio |
| **Cada 1000 registros** | Bajo (+5%) | Medio (< 30s) | Bajo |
| **Cada lote** | Muy bajo (+2%) | Alto (< 2min) | Muy bajo |

### 14.3. Optimizaciones de Checkpointing

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Incremental checkpoints** | -70% storage | Solo guardar cambios |
| **Checkpoint compression** | -50% storage | Comprimir checkpoints |
| **Checkpoint caching** | -80% restore time | Cache de checkpoints recientes |
| **Async checkpointing** | No bloquea request | Checkpointing en background |
| **Distributed checkpoints** | -60% save time | Checkpointing distribuido |

---

## 15. Benchmarks Criptográficos (ZKP + PQC + LTV + AES-256-GCM)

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
| **AES-256-GCM** | Encryption (10KB) | 5ms | 10ms | 15ms | 10,000 ops/s |
| **AES-256-GCM** | Encryption (100KB) | 50ms | 90ms | 100ms | 1,000 ops/s |
| **AES-256-GCM** | Decryption (1KB) | 1ms | 2ms | 3ms | 50,000 ops/s |
| **AES-256-GCM** | Decryption (10KB) | 5ms | 10ms | 15ms | 10,000 ops/s |
| **AES-256-GCM** | Decryption (100KB) | 50ms | 90ms | 100ms | 1,000 ops/s |
| **zk-SNARK** | Proof generation | 250ms | 450ms | 500ms | 200 ops/s |
| **zk-SNARK** | Proof verification | 50ms | 90ms | 100ms | 1,000 ops/s |
| **zk-STARK** | Proof generation | 500ms | 900ms | 1000ms | 100 ops/s |
| **zk-STARK** | Proof verification | 100ms | 180ms | 200ms | 500 ops/s |

### 15.2. Impacto de ZKP en Performance

**Comparación: Sin ZKP vs. Con ZKP**

| Operación | Sin ZKP | Con ZKP (zk-SNARK) | Con ZKP (zk-STARK) | Overhead |
|-----------|---------|-------------------|-------------------|----------|
| **Legacy data processing** | 50ms | 300ms | 550ms | +500% / +1000% |
| **Total verification latency** | 2500ms | 2750ms | 3000ms | +10% / +20% |
| **Throughput** | 50 req/s | 40 req/s | 30 req/s | -20% / -40% |

**Estrategia de mitigación:**

1. **ZKP solo para datos legacy sensibles** (no para todos)
2. **Batch proof generation** (múltiples datos en un solo proof)
3. **Async proof verification** (no bloquea response)
4. **Proof caching** (reuse proofs for identical data)

### 15.3. Impacto de PQC en Performance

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

### 15.4. LTV Archive Performance

| Operación | Time (p50) | Time (p95) | Time (p99) |
|-----------|------------|------------|------------|
| **LTV Archive creation** | 100ms | 180ms | 200ms |
| **LTV Archive verification** | 50ms | 90ms | 100ms |
| **LTV Archive retrieval** | 200ms | 400ms | 500ms |
| **LTV Archive renewal (5 years)** | 300ms | 600ms | 800ms |

---

## 16. Benchmarks de Sandbox Execution

### 16.1. Operaciones de Sandbox

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **VM2 sandbox creation** | < 50ms | 25ms | 45ms | 50ms | 20 ops/s | < 0.1% |
| **VM2 script execution (1KB)** | < 100ms | 50ms | 90ms | 100ms | 10 ops/s | < 0.5% |
| **VM2 script execution (10KB)** | < 300ms | 150ms | 270ms | 300ms | 3 ops/s | < 1% |
| **VM2 sandbox destruction** | < 20ms | 10ms | 18ms | 20ms | 50 ops/s | < 0.1% |
| **Python process creation** | < 100ms | 50ms | 90ms | 100ms | 10 ops/s | < 0.1% |
| **Python script execution (1KB)** | < 200ms | 100ms | 180ms | 200ms | 5 ops/s | < 0.5% |
| **Python script execution (10KB)** | < 500ms | 250ms | 450ms | 500ms | 2 ops/s | < 1% |
| **Python process destruction** | < 50ms | 25ms | 45ms | 50ms | 20 ops/s | < 0.1% |
| **Total sandbox execution** | < 500ms | 250ms | 450ms | 500ms | 2 ops/s | < 0.5% |

### 16.2. Comparación: VM2 vs Python

| Lenguaje | Startup Time | Execution Time (1KB) | Execution Time (10KB) | Memory Usage |
|----------|--------------|----------------------|-----------------------|--------------|
| **JavaScript (VM2)** | 50ms | 100ms | 300ms | 50MB |
| **Python** | 100ms | 200ms | 500ms | 100MB |
| **Hybrid** | 75ms | 150ms | 400ms | 75MB |

### 16.3. Optimizaciones de Sandbox

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Sandbox pooling** | -70% creation time | Reutilizar sandboxes |
| **Script pre-compilation** | -50% execution time | Compilar scripts antes |
| **Memory limits** | -30% memory usage | Limitar memoria por sandbox |
| **Timeout enforcement** | No bloquea request | Timeouts estrictos |
| **Parallel execution** | -60% total time | Ejecutar múltiples scripts en paralelo |

---

## 17. Benchmarks de Jobs de Reintento

### 17.1. Operaciones de Jobs de Reintento

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Job scheduling** | < 50ms | 25ms | 45ms | 50ms | 2,000 ops/s | < 0.01% |
| **Job execution** | < 1000ms | 500ms | 900ms | 1000ms | 100 ops/s | < 1% |
| **Job retry** | < 500ms | 250ms | 450ms | 500ms | 200 ops/s | < 1% |
| **Job cancellation** | < 50ms | 25ms | 45ms | 50ms | 2,000 ops/s | < 0.01% |
| **Job status check** | < 10ms | 5ms | 8ms | 10ms | 10,000 ops/s | < 0.01% |

### 17.2. Escalabilidad de Jobs de Reintento

| Batch Size | Concurrent Workers | Total Time | Throughput | Resource Usage |
|------------|-------------------|------------|------------|----------------|
| **50 jobs** | 10 | 5s | 10 jobs/s | CPU: 30%, Memory: 2GB |
| **100 jobs** | 10 | 10s | 10 jobs/s | CPU: 40%, Memory: 3GB |
| **500 jobs** | 20 | 50s | 10 jobs/s | CPU: 60%, Memory: 6GB |
| **1000 jobs** | 20 | 100s | 10 jobs/s | CPU: 70%, Memory: 8GB |
| **5000 jobs** | 50 | 500s | 10 jobs/s | CPU: 90%, Memory: 16GB |

### 17.3. Exponential Backoff Performance

| Intento | Delay | Total Time | Success Rate |
|---------|-------|------------|--------------|
| **1** | 1 min | 1 min | 60% |
| **2** | 5 min | 6 min | 75% |
| **3** | 15 min | 21 min | 85% |
| **4** | 1 h | 1h 21min | 92% |
| **5** | 6 h | 7h 21min | 95% |
| **6+** | 24 h | 31h 21min | 97% |

### 17.4. Optimizaciones de Jobs de Reintento

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Parallel job execution** | -70% total time | Promise.all with max concurrency |
| **Job caching** | -50% scheduling time | Cache scheduled jobs in Redis |
| **Batch job processing** | -60% execution time | Process multiple jobs in batch |
| **Async job execution** | No bloquea scheduling | Background job execution |
| **Distributed workers** | -80% total time | Multiple job processors |
| **Progressive batch size** | -30% memory usage | Start small, scale up |

---

## 18. Benchmarks de Append-Only Tables

### 18.1. Operaciones de Escritura Append-Only

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **INSERT importacion_logs** | < 15ms | 8ms | 12ms | 15ms | 1,500 ops/s | < 0.01% |
| **INSERT archivos_legacy** | < 15ms | 8ms | 12ms | 15ms | 1,500 ops/s | < 0.01% |
| **INSERT audit_entries** | < 15ms | 8ms | 12ms | 15ms | 1,500 ops/s | < 0.01% |
| **Trigger execution (append-only)** | < 2ms | 1ms | 2ms | 3ms | 5,000 ops/s | < 0.01% |
| **Batch INSERT (5 rows)** | < 50ms | 25ms | 45ms | 50ms | 500 ops/s | < 0.01% |
| **Batch INSERT (10 rows)** | < 80ms | 40ms | 70ms | 80ms | 300 ops/s | < 0.01% |
| **Total append-only writes** | < 30ms | 15ms | 25ms | 30ms | 1,000 ops/s | < 0.01% |

### 18.2. Optimizaciones de Append-Only Tables

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Batch inserts** | -40% latency | Multiple INSERTs in single transaction |
| **Partitioning by date** | -30% query time | Monthly partitions for old data |
| **Index optimization** | -50% query time | Partial indexes for active records |
| **Trigger optimization** | -20% overhead | Minimal trigger logic, async logging |
| **Write-ahead logging** | -30% write latency | WAL optimization |

---

## 19. Benchmarks de Base de Datos

### 19.1. PostgreSQL Benchmarks

**Herramienta:** pgbench

**Configuración de prueba:**

```bash
# Inicializar base de datos de prueba
pgbench -i -s 100 hayate_benchmark

# Ejecutar benchmark (read-only)
pgbench -c 50 -j 4 -T 300 -R 100 -n hayate_benchmark

# Ejecutar benchmark (CRUD+Migration+Async+Rollback operations)
pgbench -c 50 -j 4 -T 300 -R 50 hayate_benchmark
```

**Resultados esperados:**

| Escenario | TPS | Latency avg | Latency p95 | Latency p99 |
|-----------|-----|-------------|-------------|-------------|
| **Read-only (simple SELECT)** | 5,000 tps | 10ms | 15ms | 20ms |
| **Read-only (audit trail con filtros)** | 1,000 tps | 50ms | 90ms | 100ms |
| **CRUD+Migration INSERT (importacion)** | 2,000 tps | 10ms | 15ms | 20ms |
| **CRUD+Migration INSERT (batch)** | 2,000 tps | 10ms | 15ms | 20ms |
| **CRUD+Migration INSERT (registro)** | 2,000 tps | 10ms | 15ms | 20ms |
| **CRUD+Migration INSERT (error)** | 2,000 tps | 10ms | 15ms | 20ms |
| **CRUD+Migration INSERT (log append-only)** | 1,500 tps | 15ms | 25ms | 30ms |
| **CRUD+Migration INSERT (reporte)** | 2,000 tps | 10ms | 15ms | 20ms |
| **CRUD+Migration INSERT (archivo legacy)** | 1,500 tps | 15ms | 25ms | 30ms |
| **CRUD+Migration INSERT (checkpoint)** | 1,500 tps | 15ms | 25ms | 30ms |
| **CRUD+Migration INSERT (job)** | 2,000 tps | 10ms | 15ms | 20ms |
| **CRUD+Migration INSERT (equino importado)** | 2,000 tps | 10ms | 15ms | 20ms |
| **CRUD+Migration UPDATE (with optimistic locking)** | 1,500 tps | 15ms | 25ms | 30ms |
| **CRUD+Migration Soft DELETE** | 2,000 tps | 10ms | 15ms | 20ms |
| **Append-only INSERT (importacion_logs)** | 1,500 tps | 15ms | 25ms | 30ms |
| **Append-only INSERT (archivos_legacy)** | 1,500 tps | 15ms | 25ms | 30ms |
| **Append-only INSERT (audit_entries)** | 1,500 tps | 15ms | 25ms | 30ms |
| **Batch INSERT (5 rows)** | 500 tps | 50ms | 90ms | 100ms |
| **Optimistic locking conflict** | 1,500 tps | 15ms | 25ms | 30ms |
| **State transition trigger** | 5,000 tps | 2ms | 3ms | 5ms |
| **Encryption trigger (legacy)** | 2,000 tps | 5ms | 8ms | 10ms |

### 19.2. Query Performance Benchmarks

| Query | Plan | Rows | Time (p50) | Time (p95) | Index Used |
|-------|------|------|------------|------------|------------|
| **SELECT * FROM importaciones WHERE id = $1** | Index Scan | 1 | 2ms | 4ms | idx_importaciones_pkey |
| **SELECT * FROM importaciones WHERE tenant_id = $1 AND deleted_at IS NULL** | Index Scan | 100 | 10ms | 20ms | idx_importaciones_tenant |
| **SELECT * FROM importacion_batches WHERE importacion_id = $1** | Index Scan | 10 | 5ms | 10ms | idx_batches_importacion |
| **SELECT * FROM importacion_registros WHERE importacion_id = $1 AND estado = $2** | Index Scan | 1000 | 50ms | 90ms | idx_registros_importacion_estado |
| **SELECT * FROM importacion_errores WHERE importacion_id = $1 AND resuelto = FALSE** | Index Scan | 100 | 30ms | 60ms | idx_errores_importacion_resuelto |
| **SELECT * FROM importacion_logs WHERE importacion_id = $1 ORDER BY fecha DESC LIMIT 100** | Index Scan | 100 | 50ms | 90ms | idx_logs_importacion_fecha |
| **SELECT * FROM mapeo_campos WHERE tenant_id = $1 AND activo = TRUE** | Index Scan | 10 | 5ms | 10ms | idx_mapeo_tenant_activo |
| **SELECT * FROM transformaciones_custom WHERE tenant_id = $1 AND validado = TRUE** | Index Scan | 10 | 5ms | 10ms | idx_transformacion_tenant_validado |
| **SELECT * FROM equinos_importados WHERE importacion_id = $1** | Index Scan | 1000 | 50ms | 90ms | idx_equinos_importados_importacion |
| **SELECT * FROM archivos_legacy WHERE tenant_id = $1 ORDER BY fecha_subida DESC** | Index Scan | 100 | 30ms | 60ms | idx_archivos_tenant_fecha |
| **SELECT * FROM checkpoints_importacion WHERE batch_id = $1** | Index Scan | 1 | 2ms | 4ms | idx_checkpoints_batch |
| **SELECT * FROM jobs_reintento WHERE estado = $1 AND proximo_reintento <= NOW()** | Index Scan | 100 | 30ms | 60ms | idx_jobs_estado_proximo |
| **SELECT * FROM progreso_importacion WHERE importacion_id = $1** | Index Scan | 1 | 2ms | 4ms | idx_progreso_importacion |
| **SELECT * FROM estadisticas_importacion WHERE importacion_id = $1** | Index Scan | 1 | 2ms | 4ms | idx_estadisticas_importacion |
| **UPDATE importaciones SET estado = $1, version = version + 1 WHERE id = $2 AND version = $3** | Index Scan + Update | 1 | 15ms | 25ms | idx_importaciones_pkey + optimistic locking |
| **INSERT INTO importacion_logs ...** | Append | 1 | 8ms | 12ms | idx_logs_fecha |

### 19.3. Optimizaciones de Query

**Antes de optimización:**

```sql
-- Query lenta: 500ms
SELECT i.*, b.*, r.*, e.*, l.*, rep.*, m.*, t.*, ei.*, a.*, c.*, j.*, p.*, es.*
FROM uma.importaciones i
LEFT JOIN uma.importacion_batches b ON i.id = b.importacion_id
LEFT JOIN uma.importacion_registros r ON i.id = r.importacion_id
LEFT JOIN uma.importacion_errores e ON i.id = e.importacion_id
LEFT JOIN uma.importacion_logs l ON i.id = l.importacion_id
LEFT JOIN uma.importacion_reportes rep ON i.id = rep.importacion_id
LEFT JOIN uma.mapeo_campos m ON i.mapeo_id = m.id
LEFT JOIN uma.transformaciones_custom t ON i.transformacion_id = t.id
LEFT JOIN uma.equinos_importados ei ON i.id = ei.importacion_id
LEFT JOIN uma.archivos_legacy a ON i.archivo_id = a.id
LEFT JOIN uma.checkpoints_importacion c ON b.id = c.batch_id
LEFT JOIN uma.jobs_reintento j ON i.id = j.referencia_id
LEFT JOIN uma.progreso_importacion p ON i.id = p.importacion_id
LEFT JOIN uma.estadisticas_importacion es ON i.id = es.importacion_id
WHERE i.tenant_id = 'tenant-123-uuid'
ORDER BY i.created_at DESC;
```

**Después de optimización:**

```sql
-- Query optimizada: 50ms
WITH tenant_importaciones AS (
    SELECT id, archivo_id, mapeo_id, transformacion_id, estado, created_at
    FROM uma.importaciones
    WHERE tenant_id = 'tenant-123-uuid' AND deleted_at IS NULL
),
importacion_batches AS (
    SELECT importacion_id, COUNT(*) as total_batches
    FROM uma.importacion_batches
    WHERE importacion_id IN (SELECT id FROM tenant_importaciones)
    GROUP BY importacion_id
),
importacion_registros AS (
    SELECT importacion_id, COUNT(*) as total_registros
    FROM uma.importacion_registros
    WHERE importacion_id IN (SELECT id FROM tenant_importaciones)
    GROUP BY importacion_id
),
importacion_progreso AS (
    SELECT importacion_id, porcentaje, registros_procesados
    FROM uma.progreso_importacion
    WHERE importacion_id IN (SELECT id FROM tenant_importaciones)
)
SELECT 
    ti.*,
    ib.total_batches,
    ir.total_registros,
    ip.porcentaje,
    ip.registros_procesados
FROM tenant_importaciones ti
LEFT JOIN importacion_batches ib ON ti.id = ib.importacion_id
LEFT JOIN importacion_registros ir ON ti.id = ir.importacion_id
LEFT JOIN importacion_progreso ip ON ti.id = ip.importacion_id
ORDER BY ti.created_at DESC;
```

**Mejora:** 500ms → 50ms (10x faster)

---

## 20. Benchmarks de Cache (Redis)

### 20.1. Redis Benchmarks

**Herramienta:** redis-benchmark

**Configuración de prueba:**

```bash
# Benchmark de operaciones básicas
redis-benchmark -h redis-cache -p 6379 -c 100 -n 100000 -t get,set

# Benchmark de operaciones con JSON
redis-benchmark -h redis-cache -p 6379 -c 100 -n 100000 -t get,set -d 5120

# Benchmark de operaciones específicas de UC07
redis-benchmark -h redis-cache -p 6379 -c 100 -n 10000 -t get,set -d 10240
```

**Resultados esperados:**

| Operación | Ops/sec | Latency avg | Latency p95 | Latency p99 |
|-----------|---------|-------------|-------------|-------------|
| **SET (simple key)** | 80,000 ops/s | 1.2ms | 1.8ms | 2.5ms |
| **GET (simple key)** | 90,000 ops/s | 1.0ms | 1.5ms | 2.0ms |
| **SET (5KB JSON)** | 50,000 ops/s | 2.0ms | 3.0ms | 4.0ms |
| **GET (5KB JSON)** | 60,000 ops/s | 1.5ms | 2.5ms | 3.5ms |
| **SET (10KB JSON - Importacion)** | 30,000 ops/s | 3.0ms | 5.0ms | 7.0ms |
| **GET (10KB JSON - Importacion)** | 40,000 ops/s | 2.5ms | 4.0ms | 6.0ms |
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

### 20.2. Cache Hit Rate Benchmarks

| Escenario | Cache Hit Rate | Avg Latency | p95 Latency |
|-----------|----------------|-------------|-------------|
| **Cold cache (0% hit rate)** | 0% | 50ms | 100ms |
| **Warm cache (50% hit rate)** | 50% | 25ms | 50ms |
| **Hot cache (90% hit rate)** | 90% | 10ms | 20ms |
| **Perfect cache (100% hit rate)** | 100% | 5ms | 10ms |

### 20.3. Estrategia para Maximizar Cache Hit Rate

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

## 21. Benchmarks de Event Streaming (Kafka)

### 21.1. Kafka Producer Benchmarks

**Herramienta:** kafka-producer-perf-test

**Configuración de prueba:**

```bash
kafka-producer-perf-test \
  --topic uma.importacion.iniciada \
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

### 21.2. Kafka Consumer Benchmarks

**Resultados esperados:**

| Configuración | Throughput | Latency avg | Consumer Lag |
|---------------|------------|-------------|--------------|
| **1 consumer, 1 partition** | 10,000 msg/s | 50ms | 100 msgs |
| **3 consumers, 3 partitions** | 30,000 msg/s | 30ms | 50 msgs |
| **6 consumers, 6 partitions** | 50,000 msg/s | 20ms | 20 msgs |
| **12 consumers, 12 partitions** | 80,000 msg/s | 15ms | 10 msgs |

### 21.3. End-to-End Latency

| Escenario | Producer → Consumer Latency |
|-----------|----------------------------|
| **Single message, no batching** | 50ms p95 |
| **Batched messages (100 msgs)** | 100ms p95 |
| **With compression (lz4)** | 120ms p95 |
| **With acks=all** | 150ms p95 |
| **Cross-region replication** | 500ms p95 |

### 21.4. Topics Específicos de UC07

| Topic | Partitions | Replication | Retention | Throughput Target |
|-------|------------|-------------|-----------|-------------------|
| **uma.importacion.iniciada** | 12 | 3 | 30 días | 1,000 msg/s |
| **uma.importacion.completada** | 6 | 3 | 30 días | 500 msg/s |
| **uma.importacion.fallida** | 6 | 3 | 30 días | 100 msg/s |
| **uma.importacion.pausada** | 3 | 3 | 30 días | 50 msg/s |
| **uma.importacion.reanudada** | 3 | 3 | 30 días | 50 msg/s |
| **uma.importacion.cancelada** | 3 | 3 | 30 días | 50 msg/s |
| **uma.importacion.rollback** | 3 | 3 | 90 días | 50 msg/s |
| **uma.importacion.archivo.validado** | 6 | 3 | 30 días | 500 msg/s |
| **uma.importacion.mapeo.configurado** | 3 | 3 | 30 días | 200 msg/s |
| **uma.importacion.datos.parseados** | 6 | 3 | 30 días | 500 msg/s |
| **uma.importacion.datos.transformados** | 6 | 3 | 30 días | 500 msg/s |
| **uma.importacion.datos.validados** | 6 | 3 | 30 días | 500 msg/s |
| **uma.importacion.duplicado.detectado** | 6 | 3 | 30 días | 500 msg/s |
| **uma.importacion.identificador.asignado** | 6 | 3 | 30 días | 500 msg/s |
| **uma.importacion.lote.procesado** | 12 | 3 | 30 días | 1,000 msg/s |
| **uma.importacion.checkpoint.guardado** | 6 | 3 | 30 días | 500 msg/s |
| **uma.importacion.progreso.actualizado** | 12 | 3 | 7 días | 2,000 msg/s |
| **uma.importacion.reporte.generado** | 3 | 3 | 30 días | 100 msg/s |
| **uma.importacion.notificacion.senasa** | 3 | 3 | 90 días | 50 msg/s |
| **uma.importacion.notificacion.studbook** | 3 | 3 | 90 días | 50 msg/s |
| **uma.importacion.fallback.activado** | 3 | 3 | 90 días | 50 msg/s |
| **uma.importacion.error.detectado** | 6 | 3 | 30 días | 500 msg/s |
| **uma.importacion.rollback.ejecutado** | 3 | 3 | 90 días | 50 msg/s |
| **uma.importacion.dryrun.completado** | 3 | 3 | 30 días | 100 msg/s |
| **uma.importacion.script.validado** | 3 | 3 | 30 días | 100 msg/s |

---

## 22. Benchmarks de Integraciones Externas

### 22.1. SENASA API

| Métrica | Target | p50 | p95 | p99 | Timeout | Fallback |
|---------|--------|-----|-----|-----|---------|----------|
| **Notificación de importación** | < 2000ms | 1000ms | 1800ms | 2000ms | 2000ms | Job diferido |
| **Availability** | > 99.5% | — | — | — | — | Circuit breaker |
| **Rate limit** | < 100 req/min | — | — | — | — | Queue + retry |

**Impacto en performance de UC07:**

- **SENASA disponible:** +2000ms a latencia total
- **SENASA caído (circuit breaker abierto):** +0ms (fallback inmediato)
- **SENASA lento (timeout):** +2000ms (luego fallback)

### 22.2. Stud Book API

| Métrica | Target | p50 | p95 | p99 | Timeout | Fallback |
|---------|--------|-----|-----|-----|---------|----------|
| **Validación de genealogía** | < 2000ms | 1000ms | 1800ms | 2000ms | 2000ms | Validación manual |
| **Notificación de registro** | < 2000ms | 1000ms | 1800ms | 2000ms | 2000ms | Job diferido |
| **Availability** | > 99% | — | — | — | — | Circuit breaker |
| **Rate limit** | < 50 req/min | — | — | — | — | Queue + retry |

### 22.3. UMA-03 Integration

| Métrica | Target | p50 | p95 | p99 | Timeout | Fallback |
|---------|--------|-----|-----|-----|---------|----------|
| **Regularización de equinos** | < 500ms | 250ms | 450ms | 500ms | 1000ms | Buffer + retry |
| **Availability** | > 99.9% | — | — | — | — | Circuit breaker |
| **Rate limit** | < 500 req/min | — | — | — | — | Queue + retry |

### 22.4. UMA-04 Integration

| Métrica | Target | p50 | p95 | p99 | Timeout | Fallback |
|---------|--------|-----|-----|-----|---------|----------|
| **Asignación de IDs** | < 500ms | 250ms | 450ms | 500ms | 1000ms | Asignación local |
| **Availability** | > 99.9% | — | — | — | — | Circuit breaker |
| **Rate limit** | < 500 req/min | — | — | — | — | Queue + retry |

### 22.5. UMA-05 Integration

| Métrica | Target | p50 | p95 | p99 | Timeout | Fallback |
|---------|--------|-----|-----|-----|---------|----------|
| **Detección de duplicados** | < 1000ms | 500ms | 900ms | 1000ms | 2000ms | Detección local |
| **Availability** | > 99.9% | — | — | — | — | Circuit breaker |
| **Rate limit** | < 500 req/min | — | — | — | — | Queue + retry |

### 22.6. Validación Regulatoria en Paralelo

| Configuración | Latencia Total | Throughput | Error Rate |
|---------------|----------------|------------|------------|
| **SENASA + Stud Book secuencial** | 4000ms | 25 req/s | < 2% |
| **SENASA + Stud Book + UMA-03 + UMA-04 + UMA-05 paralelo** | 2000ms | 50 req/s | < 2% |
| **Con circuit breakers abiertos** | 50ms | 2,000 req/s | < 0.1% |
| **Con regulatory cache hits** | 5ms | 10,000 req/s | < 0.01% |

---

## 23. Pruebas de Carga (Load Testing)

### 23.1. Escenario de Carga Normal

**Objetivo:** Validar performance bajo carga esperada en producción.

**Configuración:**

```javascript
// load-test-normal-uc07.js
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
  
  // Distribución de operaciones CRUD+Migration+Async+Rollback
  const operation = Math.random();
  
  if (operation < 0.30) {
    // 30% Inicio de importación
    const payload = JSON.stringify({
      archivo_id: getRandomArchivoId(),
      mapeo_id: getRandomMapeoId(),
      configuracion: {
        modo: 'Completo',
        tamañoLote: 1000,
        detectarDuplicados: true,
        asignarIDs: true,
      },
    });
    
    const res = http.post(
      `https://api.hayate.io/v1/importaciones/iniciar`,
      payload,
      params
    );
    
    check(res, {
      'status is 202': (r) => r.status === 202,
      'duration < 3500ms': (r) => r.timings.duration < 3500,
    });
  } else if (operation < 0.50) {
    // 20% Consulta de progreso
    const res = http.get(
      `https://api.hayate.io/v1/importaciones/${getRandomImportacionId()}/progreso`,
      params
    );
    
    check(res, {
      'status is 200': (r) => r.status === 200,
      'duration < 100ms': (r) => r.timings.duration < 100,
    });
  } else if (operation < 0.65) {
    // 15% Consulta de logs
    const res = http.get(
      `https://api.hayate.io/v1/importaciones/${getRandomImportacionId()}/logs`,
      params
    );
    
    check(res, {
      'status is 200': (r) => r.status === 200,
      'duration < 100ms': (r) => r.timings.duration < 100,
    });
  } else if (operation < 0.80) {
    // 15% Generación de reporte
    const res = http.get(
      `https://api.hayate.io/v1/importaciones/${getRandomImportacionId()}/reporte`,
      params
    );
    
    check(res, {
      'status is 200': (r) => r.status === 200,
      'duration < 1000ms': (r) => r.timings.duration < 1000,
    });
  } else if (operation < 0.90) {
    // 10% Configuración de mapeo
    const payload = JSON.stringify({
      nombre: `Mapeo ${Math.random()}`,
      formato_origen: 'CSV',
      mapeos: {
        nombre: 'name',
        fecha_nacimiento: 'birth_date',
      },
    });
    
    const res = http.post(
      `https://api.hayate.io/v1/importaciones/mapeo`,
      payload,
      params
    );
    
    check(res, {
      'status is 201': (r) => r.status === 201,
      'duration < 100ms': (r) => r.timings.duration < 100,
    });
  } else {
    // 10% Subida de archivo
    const formData = {
      archivo: http.file(getRandomArchivo(), 'archivo.csv', 'text/csv'),
    };
    
    const res = http.post(
      `https://api.hayate.io/v1/importaciones/archivo`,
      formData,
      params
    );
    
    check(res, {
      'status is 201': (r) => r.status === 201,
      'duration < 500ms': (r) => r.timings.duration < 500,
    });
  }
  
  errorRate.add(res.status !== 200 && res.status !== 201 && res.status !== 202);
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

### 23.2. Escenario de Carga Pico

**Objetivo:** Validar performance bajo carga 10x superior a la normal.

**Configuración:**

```javascript
// load-test-peak-uc07.js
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

## 24. Pruebas de Estrés (Stress Testing)

### 24.1. Escenario de Estrés: Más Allá del Límite

**Objetivo:** Encontrar el punto de ruptura del sistema.

**Configuración:**

```javascript
// stress-test-uc07.js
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
| **Sandbox** | ~10 script executions/s | Sandbox queue grows, 503 errors | More sandbox instances |
| **SENASA API** | ~50 req/s | Timeout, circuit breaker opens | Fallback to deferred notification |
| **Stud Book API** | ~50 req/s | Timeout, circuit breaker opens | Fallback to manual validation |
| **UMA-05 API** | ~100 req/s | Timeout, circuit breaker opens | Fallback to local detection |
| **UMA-04 API** | ~200 req/s | Timeout, circuit breaker opens | Fallback to local assignment |
| **Job Scheduler** | ~500 jobs/min | Job queue grows, delayed execution | More workers + distributed processing |

### 24.2. Escenario de Estrés: Degradación Gradual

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
5. **Fallback a detección local** cuando UMA-05 no responde
6. **Fallback a asignación local** cuando UMA-04 no responde
7. **Cache hit rate** aumenta (más requests servidos desde cache)
8. **Non-critical features** se desactivan (notificaciones no críticas)
9. **Queue buffering** para eventos no críticos (KIZUSHI sealing)
10. **Graceful degradation** en lugar de fallo catastrófico

---

## 25. Pruebas de Spike (Spike Testing)

### 25.1. Escenario de Spike: Tráfico Repentino

**Objetivo:** Validar respuesta del sistema a picos súbitos de tráfico.

**Configuración:**

```javascript
// spike-test-uc07.js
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

### 25.2. Escenario de Spike: Campaña de Importación Masiva

**Objetivo:** Simular tráfico de campaña de importación masiva (temporada de migración).

**Configuración:**

```javascript
// migration-campaign-spike.js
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

## 26. Pruebas de Resistencia (Endurance Testing)

### 26.1. Escenario de Resistencia: Carga Sostenida

**Objetivo:** Detectar memory leaks, connection leaks y degradation over time.

**Configuración:**

```javascript
// endurance-test-uc07.js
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
| **Sandbox execution rate** | 10/min | 10/min | 10/min | 10/min | ✅ Stable |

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
- ✅ Sandbox execution rate se mantiene estable

### 26.2. Escenario de Resistencia: Mixed Workload

**Objetivo:** Simular carga de producción real con mix de operaciones CRUD+Migration+Async+Rollback.

**Distribución de operaciones:**

| Operación | % del Tráfico | Throughput Target |
|-----------|---------------|-------------------|
| **POST /v1/importaciones/iniciar (Inicio)** | 20% | 20 req/s |
| **GET /v1/importaciones/{id}/progreso (Progreso)** | 15% | 15 req/s |
| **GET /v1/importaciones/{id}/reporte (Reporte)** | 10% | 10 req/s |
| **POST /v1/importaciones/{id}/rollback (Rollback)** | 5% | 5 req/s |
| **GET /v1/importaciones/{id}/logs (Logs)** | 15% | 15 req/s |
| **GET /v1/importaciones/{id} (Consulta)** | 15% | 15 req/s |
| **POST /v1/importaciones/mapeo (Mapeo)** | 5% | 5 req/s |
| **POST /v1/importaciones/archivo (Archivo)** | 10% | 10 req/s |
| **POST /v1/importaciones/dry-run (Dry-Run)** | 5% | 5 req/s |

**Configuración:**

```javascript
// mixed-workload-endurance-uc07.js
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
    // Inicio de importación (20%)
    const payload = JSON.stringify({
      archivo_id: getRandomArchivoId(),
      mapeo_id: getRandomMapeoId(),
      configuracion: {
        modo: 'Completo',
        tamañoLote: 1000,
      },
    });
    
    http.post(
      `https://api.hayate.io/v1/importaciones/iniciar`,
      payload,
      { headers: getHeaders() }
    );
  } else if (rand < 0.35) {
    // Consulta de progreso (15%)
    http.get(
      `https://api.hayate.io/v1/importaciones/${getRandomImportacionId()}/progreso`,
      { headers: getHeaders() }
    );
  } else if (rand < 0.45) {
    // Generación de reporte (10%)
    http.get(
      `https://api.hayate.io/v1/importaciones/${getRandomImportacionId()}/reporte`,
      { headers: getHeaders() }
    );
  } else if (rand < 0.50) {
    // Rollback (5%)
    http.post(
      `https://api.hayate.io/v1/importaciones/${getRandomImportacionId()}/rollback`,
      null,
      { headers: getHeaders() }
    );
  } else if (rand < 0.65) {
    // Consulta de logs (15%)
    http.get(
      `https://api.hayate.io/v1/importaciones/${getRandomImportacionId()}/logs`,
      { headers: getHeaders() }
    );
  } else if (rand < 0.80) {
    // Consulta de importación (15%)
    http.get(
      `https://api.hayate.io/v1/importaciones/${getRandomImportacionId()}`,
      { headers: getHeaders() }
    );
  } else if (rand < 0.85) {
    // Configuración de mapeo (5%)
    const payload = JSON.stringify({
      nombre: `Mapeo ${Math.random()}`,
      formato_origen: 'CSV',
      mapeos: { nombre: 'name' },
    });
    
    http.post(
      `https://api.hayate.io/v1/importaciones/mapeo`,
      payload,
      { headers: getHeaders() }
    );
  } else if (rand < 0.95) {
    // Subida de archivo (10%)
    const formData = {
      archivo: http.file(getRandomArchivo(), 'archivo.csv', 'text/csv'),
    };
    
    http.post(
      `https://api.hayate.io/v1/importaciones/archivo`,
      formData,
      { headers: getHeaders() }
    );
  } else {
    // Dry-run (5%)
    const payload = JSON.stringify({
      archivo_id: getRandomArchivoId(),
      mapeo_id: getRandomMapeoId(),
    });
    
    http.post(
      `https://api.hayate.io/v1/importaciones/dry-run`,
      payload,
      { headers: getHeaders() }
    );
  }
  
  sleep(0.1);
}
```

---

## 27. Optimizaciones de Performance

### 27.1. Optimizaciones Aplicadas

| Optimización | Componente | Impacto | Complejidad | Prioridad |
|--------------|-----------|---------|-------------|-----------|
| **Connection pooling (PgBouncer)** | PostgreSQL | -50% latency | Baja | 🔴 Alta |
| **Prepared statements** | PostgreSQL | -20% latency | Baja | 🔴 Alta |
| **Index optimization** | PostgreSQL | -80% query time | Media | 🔴 Alta |
| **Query optimization (CTEs)** | PostgreSQL | -90% query time | Media | 🔴 Alta |
| **Redis caching (multi-level)** | Application | -80% latency | Media | 🔴 Alta |
| **Async event emission** | Kafka | No bloquea | Baja | 🔴 Alta |
| **Async PQC sealing** | KIZUSHI | No bloquea | Media | 🔴 Alta |
| **Parallel regulatory validation** | SENASA/StudBook/UMA-03/04/05 | -50% latency | Media | 🔴 Alta |
| **Parallel PQC operations** | KIZUSHI | -30% latency | Alta | 🟠 Alta |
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
| **Legacy data compression** | LegacyDataParser | -30% storage | Media | 🟡 Media |
| **Report content caching** | ReportGenerator | -80% generation time | Media | 🟠 Alta |
| **LTV Archive pre-creation** | SealingManager | -30% sealing time | Media | 🟡 Media |
| **S3 WORM upload optimization** | SealingManager | -40% storage time | Media | 🟡 Media |
| **Streaming parsing** | FileParser | -70% memory usage | Alta | 🔴 Alta |
| **Parallel parsing** | FileParser | -50% latency | Media | 🟠 Alta |
| **Lazy loading** | FileParser | -60% initial load time | Media | 🟡 Media |

### 27.2. Impacto Cuantificado de Optimizaciones

**Escenario: Inicio de importación completa con archivo CSV 100MB**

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

### 27.3. Código de Ejemplo: Optimización de Validación Regulatoria en Paralelo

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
  
  // Validar con UMA-03
  const uma03Result = await uma03Client.validate(datos);
  if (uma03Result.isFailure) return Result.fail(uma03Result.error);
  
  // Validar con UMA-04
  const uma04Result = await uma04Client.validate(datos);
  if (uma04Result.isFailure) return Result.fail(uma04Result.error);
  
  // Validar con UMA-05
  const uma05Result = await uma05Client.validate(datos);
  if (uma05Result.isFailure) return Result.fail(uma05Result.error);
  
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
    
    // UMA-03 validation
    (async () => {
      const cacheKey = `regulatory:uma03:${datos.checksum}`;
      const cached = await redis.get(cacheKey);
      if (cached) return Result.ok(JSON.parse(cached));
      
      const result = await uma03Validator.validateWithCircuitBreaker(datos);
      if (result.isFailure) {
        return Result.ok({ valido: true, verificado: false, pendiente: true });
      }
      
      await redis.set(cacheKey, JSON.stringify(result.value), 'EX', 86400);
      return result;
    })(),
    
    // UMA-04 validation
    (async () => {
      const cacheKey = `regulatory:uma04:${datos.checksum}`;
      const cached = await redis.get(cacheKey);
      if (cached) return Result.ok(JSON.parse(cached));
      
      const result = await uma04Validator.validateWithCircuitBreaker(datos);
      if (result.isFailure) {
        return Result.ok({ valido: true, verificado: false, pendiente: true });
      }
      
      await redis.set(cacheKey, JSON.stringify(result.value), 'EX', 86400);
      return result;
    })(),
    
    // UMA-05 validation
    (async () => {
      const cacheKey = `regulatory:uma05:${datos.checksum}`;
      const cached = await redis.get(cacheKey);
      if (cached) return Result.ok(JSON.parse(cached));
      
      const result = await uma05Validator.validateWithCircuitBreaker(datos);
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

## 28. Monitoreo y Alertas

### 28.1. Métricas de Performance (OpenTelemetry)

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
| **sandbox.execution.duration** | Histogram | ms | Per script | 30 días |
| **checkpoint.save.duration** | Histogram | ms | Per checkpoint | 30 días |
| **rollback.duration** | Histogram | ms | Per rollback | 30 días |
| **job.scheduler.duration** | Histogram | ms | Per job | 30 días |
| **circuit_breaker.state** | Gauge | state | Per breaker | 30 días |
| **optimistic_locking.conflicts** | Counter | conflicts | Per entity | 90 días |
| **append_only.writes** | Counter | writes | Per table | 90 días |
| **crud_migration_async_rollback.operation.duration** | Histogram | ms | Per CRUD+Migration+Async+Rollback operation | 30 días |
| **fallback.activation** | Counter | activations | Per fallback type | 90 días |
| **system.cpu.utilization** | Gauge | percentage | Per instance | 90 días |
| **system.memory.utilization** | Gauge | percentage | Per instance | 90 días |

### 28.2. Dashboards de Performance (Grafana)

**Dashboard 1: API Performance**

```json
{
  "dashboard": {
    "title": "UMA-07 API Performance",
    "panels": [
      {
        "title": "Request Rate (req/s)",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(http_server_request_count_total{service=\"uma-importacion\"}[5m])",
            "legendFormat": "{{method}} {{endpoint}}"
          }
        ]
      },
      {
        "title": "Latency Distribution (ms)",
        "type": "heatmap",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(http_server_duration_bucket{service=\"uma-importacion\"}[5m]))",
            "legendFormat": "p95 - {{endpoint}}"
          }
        ]
      },
      {
        "title": "CRUD+Migration+Async+Rollback Operations Breakdown",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(crud_migration_async_rollback_operation_duration_count{service=\"uma-importacion\"}[5m])",
            "legendFormat": "{{operation}}"
          }
        ]
      },
      {
        "title": "Error Rate (%)",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(http_server_request_count_total{service=\"uma-importacion\",status=~\"5..\"}[5m]) / rate(http_server_request_count_total{service=\"uma-importacion\"}[5m]) * 100",
            "legendFormat": "{{endpoint}}"
          }
        ]
      },
      {
        "title": "Regulatory API Calls",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(regulatory_api_calls_total{service=\"uma-importacion\"}[5m])",
            "legendFormat": "{{api}}"
          }
        ]
      }
    ]
  }
}
```

**Dashboard 2: Migration + Async + Rollback Performance**

```json
{
  "dashboard": {
    "title": "UMA-07 Migration + Async + Rollback Performance",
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
        "title": "Data Transformation Duration (ms)",
        "type": "graph",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(data_transformation_duration_bucket[5m]))",
            "legendFormat": "p95 - {{type}}"
          }
        ]
      },
      {
        "title": "Sandbox Execution Duration (ms)",
        "type": "graph",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(sandbox_execution_duration_bucket[5m])}}",
            "legendFormat": "p95 - {{language}}"
          }
        ]
      },
      {
        "title": "Rollback Duration (ms)",
        "type": "graph",
        "targets": [
          {
            "expr": "histogram_quantile(0  {
            "expr": "histogram_quantile(0.95, rate(rollback_duration_bucket[5m]))",
            "legendFormat": "p95 - rollback latency"
          }
        ]
      },
      {
        "title": "Checkpoint Save Duration (ms)",
        "type": "graph",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(checkpoint_save_duration_bucket[5m]))",
            "legendFormat": "p95 - checkpoint save latency"
          }
        ]
      },
      {
        "title": "Job Scheduler Duration (ms)",
        "type": "graph",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(job_scheduler_duration_bucket[5m]))",
            "legendFormat": "p95 - job scheduler latency"
          }
        ]
      },
      {
        "title": "Circuit Breaker Status",
        "type": "graph",
        "targets": [
          {
            "expr": "circuit_breaker_state{service=\"uma-importacion\"}",
            "legendFormat": "{{api}} state"
          }
        ]
      },
      {
        "title": "Fallback Activations",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(fallback_activation_total{service=\"uma-importacion\"}[5m])",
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
    "title": "UMA-07 Database + Cache + Queue Performance",
    "panels": [
      {
        "title": "PostgreSQL Query Duration (ms)",
        "type": "graph",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(db_client_operation_duration_bucket{service=\"uma-importacion\"}[5m]))",
            "legendFormat": "p95 - {{operation}}"
          }
        ]
      },
      {
        "title": "Redis Cache Hit Rate (%)",
        "type": "graph",
        "targets": [
          {
            "expr": "cache_hit_rate{service=\"uma-importacion\"}",
            "legendFormat": "{{cache_type}}"
          }
        ]
      },
      {
        "title": "Kafka Consumer Lag",
        "type": "graph",
        "targets": [
          {
            "expr": "messaging_consume_lag{service=\"uma-importacion\"}",
            "legendFormat": "{{consumer_group}}"
          }
        ]
      },
      {
        "title": "Optimistic Locking Conflicts",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(optimistic_locking_conflicts_total{service=\"uma-importacion\"}[5m])",
            "legendFormat": "{{entity}}"
          }
        ]
      },
      {
        "title": "Append-Only Writes",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(append_only_writes_total{service=\"uma-importacion\"}[5m])",
            "legendFormat": "{{table}}"
          }
        ]
      },
      {
        "title": "Checkpoint Saves",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(checkpoint_saves_total{service=\"uma-importacion\"}[5m])",
            "legendFormat": "{{checkpoint_type}}"
          }
        ]
      }
    ]
  }
}
```

### 28.3. Alertas de Performance

| Alerta | Condición | Severidad | Acción |
|--------|-----------|-----------|--------|
| **High API latency** | p95 > 3500ms por 5 min | 🟠 Alta | Investigar bottlenecks regulatorios |
| **High error rate** | Error rate > 5% por 5 min | 🔴 Crítica | Rollback si es deploy |
| **Low cache hit rate** | Hit rate < 70% por 10 min | 🟡 Media | Revisar TTL y estrategia |
| **High DB latency** | CRUD+Migration+Async+Rollback operations p95 > 100ms por 5 min | 🟠 Alta | Revisar queries e índices |
| **High Kafka lag** | Consumer lag > 10,000 msgs | 🟠 Alta | Escalar consumers |
| **High KIZUSHI latency** | Sealing p95 > 1000ms | 🟠 Alta | Activar async sealing |
| **High CPU usage** | CPU > 85% por 10 min | 🟠 Alta | Auto-scaling |
| **High memory usage** | Memory > 90% por 10 min | 🔴 Crítica | Auto-scaling + OOM kill |
| **Regulatory API timeout** | SENASA/StudBook/UMA timeout > 50% | 🟡 Media | Circuit breaker |
| **Sandbox execution slow** | p95 > 1000ms | 🟠 Alta | Optimizar sandbox |
| **Checkpoint save slow** | p95 > 200ms | 🟡 Media | Optimizar checkpoint |
| **Rollback slow** | p95 > 10000ms | 🟠 Alta | Optimizar rollback |
| **Job scheduler slow** | p95 > 2000ms | 🟠 Alta | Escalar workers |
| **Circuit breaker open** | Estado OPEN por > 5 min | 🟠 Alta | Investigar causa raíz |
| **Optimistic locking conflicts** | Conflicts > 10% de requests | 🟠 Alta | Rate limiting per importación |
| **Append-only table growth** | Growth > 10GB/day | 🟡 Media | Archiving + partitioning |
| **Unit of Work failures** | Failures > 1% de transactions | 🔴 Crítica | Investigar deadlocks |
| **Job Scheduler failures** | Failures > 5% de ejecuciones | 🟠 Alta | Revisar distributed locks |
| **Batch job processing slow** | p95 > 15000ms para 50 jobs | 🟠 Alta | Escalar workers |
| **ZKP proof generation slow** | p95 > 1000ms | 🟠 Alta | Optimizar circuit compilation |
| **Fallback activation high** | Activations > 10% de requests | 🟠 Alta | Investigar causa raíz |

---

## 29. ADRs de Performance

### 29.1. ADR-PERF-UC07-001: Validación Regulatoria en Paralelo

- **Estado**: ✅ Accepted
- **Contexto:** Las validaciones con SENASA, Stud Book, UMA-03, UMA-04 y UMA-05 son independientes y pueden ejecutarse en paralelo para reducir latencia.
- **Decisión**: Usar `Promise.all()` para ejecutar validaciones regulatorias en paralelo.
- **Consecuencias**:
  - ✅ Latencia reducida de 4000ms a 2000ms (-50%)
  - ✅ Mejor uso de recursos
  - ⚠️ Manejo de fallos parciales más complejo
  - ⚠️ Requiere circuit breakers independientes
  - ⚠️ Posible overload de APIs externas

### 29.2. ADR-PERF-UC07-002: Cache de Validaciones Regulatorias (24h TTL)

- **Estado**: ✅ Accepted
- **Contexto:** Las validaciones con SENASA, Stud Book y UMA-03/04/05 son costosas (~2000ms) y pueden repetirse para el mismo checksum.
- **Decisión**: Implementar cache de 24 horas para validaciones regulatorias.
- **Consecuencias**:
  - ✅ Latencia reducida de 2000ms a 5ms para cache hits
  - ✅ Menor carga en APIs externas
  - ✅ Mejor escalabilidad
  - ⚠️ Posible stale data (mitigado con TTL)
  - ⚠️ Requiere invalidación de cache cuando hay cambios
  - ⚠️ Necesita monitoring de cache hit rate

### 29.3. ADR-PERF-UC07-003: Circuit Breakers con Estado en Redis

- **Estado**: ✅ Accepted
- **Contexto:** Las APIs regulatorias y UMA-03/04/05 pueden fallar o tener latencia alta, causando cascading failures.
- **Decisión**: Implementar circuit breakers con estado almacenado en Redis (TTL 60s) para compartir estado entre instancias.
- **Consecuencias**:
  - ✅ Prevención de cascading failures
  - ✅ Estado compartido entre instancias
  - ✅ Auto-expiración con TTL
  - ⚠️ Requiere Redis disponible
  - ⚠️ Posible pérdida de estado si Redis cae
  - ⚠️ Necesita fallback a estado por defecto

### 29.4. ADR-PERF-UC07-004: Batch Processing para Jobs de Reintento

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

### 29.5. ADR-PERF-UC07-005: Optimistic Locking para Prevención de Race Conditions

- **Estado**: ✅ Accepted
- **Contexto:** Múltiples actores pueden intentar modificar la misma importación, mapeo o transformación simultáneamente.
- **Decisión**: Implementar optimistic locking con campo `version` en `importaciones`, `mapeo_campos` y `transformaciones_custom`.
- **Consecuencias**:
  - ✅ Prevención de pérdida de actualizaciones
  - ✅ Mejor performance que pessimistic locking
  - ✅ Detección temprana de conflictos
  - ⚠️ Requiere manejo de errores y reintentos
  - ⚠️ Posible frustración de usuario si hay alta contención
  - ⚠️ Necesita rate limiting per importación

### 29.6. ADR-PERF-UC07-006: Async Event Emission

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

### 29.7. ADR-PERF-UC07-007: Async PQC Sealing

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

### 29.8. ADR-PERF-UC07-008: Distributed Locks para Checkpoints y Jobs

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

### 29.9. ADR-PERF-UC07-009: ZKP Batching para Datos Legacy

- **Estado**: ✅ Accepted
- **Contexto:** La generación de ZKP proofs para datos legacy es costosa (~500ms) y puede beneficiarse de batching.
- **Decisión**: Implementar ZKP batching con batch size configurable (default 10).
- **Consecuencias**:
  - ✅ Latencia reducida de 500ms a 250ms por item (-50%)
  - ✅ Mejor uso de recursos
  - ✅ Mayor throughput
  - ⚠️ Requiere buffering de requests
  - ⚠️ Posible latency increase para primeros requests del batch
  - ⚠️ Necesita monitoring de batch size

### 29.10. ADR-PERF-UC07-010: Append-Only Table Partitioning

- **Estado**: ✅ Accepted
- **Contexto:** Las tablas `importacion_logs`, `archivos_legacy` y `audit_entries` crecen rápidamente y pueden afectar performance de queries.
- **Decisión**: Implementar particionamiento por fecha (mensual) para las tablas append-only.
- **Consecuencias**:
  - ✅ Queries más rápidas (partition pruning)
  - ✅ Archiving más fácil
  - ✅ Backups por partition
  - ⚠️ Complejidad de mantenimiento
  - ⚠️ Requiere job de creación de partitions
  - ⚠️ Necesita monitoring de tamaño de partitions

---

## 30. Riesgos Específicos de Performance

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-PERF-UC07-001** | SENASA/StudBook/UMA APIs caen durante validación | 3 | 4 | 12 | Circuit breakers + fallbacks + reconciliation job | Integration Lead |
| **RISK-PERF-UC07-002** | KIZUSHI no disponible para sellado | 2 | 5 | 10 | Buffer + retry + DLQ | SRE Lead |
| **RISK-PERF-UC07-003** | ZKP proof generation muy lento | 3 | 3 | 9 | ZKP batching + async verification | Crypto Lead |
| **RISK-PERF-UC07-004** | Job Scheduler no ejecuta reintentos | 2 | 4 | 8 | Monitoring + alerting + manual fallback | SRE Lead |
| **RISK-PERF-UC07-005** | Optimistic locking contention alta | 3 | 3 | 9 | Rate limiting per importación + exponential backoff | Architect |
| **RISK-PERF-UC07-006** | Append-only tables crecen demasiado rápido | 3 | 3 | 9 | Archiving + partitioning + monitoring | DBA Lead |
| **RISK-PERF-UC07-007** | Circuit breaker state se pierde al caer Redis | 2 | 4 | 8 | Fallback a estado por defecto + monitoring | SRE Lead |
| **RISK-PERF-UC07-008** | Batch job processing satura APIs regulatorias | 3 | 4 | 12 | Rate limiting + progressive batch size | Integration Lead |
| **RISK-PERF-UC07-009** | Distributed lock no se libera tras fallo | 2 | 4 | 8 | TTL automático + monitoring | SRE Lead |
| **RISK-PERF-UC07-010** | Cache de validaciones regulatorias queda obsoleto | 3 | 3 | 9 | TTL de 24h + invalidación manual | Integration Lead |
| **RISK-PERF-UC07-011** | Performance degradation por regulatory API latency | 4 | 4 | 16 | Caching + circuit breakers + fallbacks | Integration Lead |
| **RISK-PERF-UC07-012** | Sandbox execution muy lento | 3 | 3 | 9 | Sandbox pooling + script pre-compilation | Architect |
| **RISK-PERF-UC07-013** | Checkpoint save muy lento | 2 | 3 | 6 | Checkpoint caching + async checkpointing | SRE Lead |
| **RISK-PERF-UC07-014** | Rollback muy lento para grandes volúmenes | 3 | 4 | 12 | Batch rollback + distributed rollback | DBA Lead |
| **RISK-PERF-UC07-015** | Parseo de archivos legacy muy lento | 4 | 3 | 12 | Streaming parsing + parallel parsing | Data Architect |

---

## 31. Referencias Cruzadas

### 31.1. Documentos del EPIC 01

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

### 31.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `09_Cryptographic_Standards.md` | Benchmarks de PQC, LTV, ZKP |
| `10_Privacy_Framework.md` | Privacidad de datos legacy |
| `Observability_Strategy.md` | Monitoreo y alertas |
| `Disaster_Recovery_Plan.md` | RTO/RPO |
| `FinOps_and_CCoud_Cost_Model.md` | Costos de infraestructura |
| `Compliance_Framework.md` | Marco regulatorio (ISO 11784/11785, UELN, SENASA, Ley 14.346) |

### 31.3. Estándares y Herramientas Externas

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
| **Sandbox Monitor** | Varios | — | Sandbox monitoring |
| **Circuit Breaker Monitor** | Varios | — | Circuit breaker monitoring |
| **ISO 11784/11785** | ISO | https://www.iso.org/standard/16416.html | Microchips de animales |
| **UELN** | WAHO | https://www.waho.org/ | Número de vida universal |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Identificación equina |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **W3C DID Core** | W3C | https://www.w3.org/TR/did-core/ | Identidad descentralizada |
| **RFC 3126** | IETF | https://tools.ietf.org/html/rfc3126 | Long-Term Validation |
| **RFC 3161** | IETF | https://tools.ietf.org/html/rfc3161 | Timestamps |
| **GDPR Art. 25** | UE | https://gdpr.eu/article-25 | Special categories of data (legacy) |

### 31.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **Load Testing** | k6, Artillery, JMeter, Locust, Gatling | Performance testing |
| **Database Benchmarking** | pgbench, sysbench | DB performance testing |
| **Cache Benchmarking** | redis-benchmark, memtier_benchmark | Cache performance testing |
| **Event Streaming** | kafka-producer-perf-test, kafka-consumer-perf-test | Kafka performance testing |
| **Observability** | OpenTelemetry, Prometheus, Grafana, Datadog, New Relic | Performance monitoring |
| **ZKP Benchmarking** | circombench, snarkjs-bench | ZKP performance testing |
| **Sandbox Monitoring** | Custom tools | Sandbox performance monitoring |
| **Circuit Breaker Monitoring** | Resilience4j Dashboard, Custom scripts | Circuit breaker monitoring |
| **Documentation** | Markdown, Git | Versionado |

---

## 32. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-26 | Gastón Ruiz | Creación inicial de benchmarks de performance con arquitectura de referencia, benchmarks por componente (30+), benchmarks por operación CRUD+Migration+Async+Rollback (6), benchmarks específicos (optimistic locking, circuit breakers, parseo multi-formato, transformación, detección duplicados, asignación IDs, procesamiento por lotes, rollback, checkpointing, ZKP, encryption, sandbox, jobs reintento, append-only), 4 tipos de pruebas (load, stress, spike, endurance), 30 optimizaciones, monitoreo y alertas, 10 ADRs y 15 riesgos |

---

## 33. Anexos

- **Anexo A:** k6 Load Testing Scripts (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/load-tests-uc07/`)
- **Anexo B:** pgbench Configuration (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/pgbench-config-uc07.sql`)
- **Anexo C:** Redis Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/redis-benchmark-results-uc07.csv`)
- **Anexo D:** Kafka Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/kafka-benchmark-results-uc07.csv`)
- **Anexo E:** PQC Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/pqc-benchmark-results-uc07.csv`)
- **Anexo F:** ZKP Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/zkp-benchmark-results-uc07.csv`)
- **Anexo G:** AES-256-GCM Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/aes-benchmark-results-uc07.csv`)
- **Anexo H:** Circuit Breaker Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/circuit-breaker-benchmark-results-uc07.csv`)
- **Anexo I:** Sandbox Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/sandbox-benchmark-results-uc07.csv`)
- **Anexo J:** Checkpoint Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/checkpoint-benchmark-results-uc07.csv`)
- **Anexo K:** Rollback Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/rollback-benchmark-results-uc07.csv`)
- **Anexo L:** Job Scheduler Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/job-scheduler-benchmark-results-uc07.csv`)
- **Anexo M:** Append-Only Table Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/append-only-benchmark-results-uc07.csv`)
- **Anexo N:** Optimistic Locking Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/optimistic-locking-benchmark-results-uc07.csv`)
- **Anexo O:** Grafana Dashboard Templates (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/grafana-dashboards-uc07/`)
- **Anexo P:** Prometheus Alert Rules (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/prometheus-alerts-uc07.yml`)
- **Anexo Q:** OpenTelemetry Configuration (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/otel-config-uc07.yml`)
- **Anexo R:** PostgreSQL Configuration (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/postgresql-uc07.conf`)
- **Anexo S:** Redis Configuration (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/redis-uc07.conf`)
- **Anexo T:** Kafka Configuration (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/kafka-uc07.properties`)
- **Anexo U:** ISO 25010 Performance Efficiency Standard
- **Anexo V:** k6 Documentation (`https://k6.io/docs/`)
- **Anexo W:** OpenTelemetry Specification (`https://opentelemetry.io/docs/`)
- **Anexo X:** ISO 11784/11785 - Microchips de Animales
- **Anexo Y:** UELN Standard (WAHO)
- **Anexo Z:** SENASA Resolución 211/2019 - Identificación Equina
- **Anexo AA:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo AB:** W3C DID Core Specification
- **Anexo AC:** RFC 3126 - Long-Term Validation
- **Anexo AD:** RFC 3161 - Timestamps
- **Anexo AE:** GDPR Art. 25 - Special Categories of Data
- **Anexo AF:** Lista de Formatos Legacy Soportados
- **Anexo AG:** Lista de Lenguajes de Script Soportados
- **Anexo AH:** ZKP Implementation Guide
- **Anexo AI:** AES-256-GCM Implementation Guide
- **Anexo AJ:** PQC Implementation Guide
- **Anexo AK:** Circuit Breaker Configuration Guide
- **Anexo AL:** Sandbox Configuration Guide
- **Anexo AM:** Checkpoint Configuration Guide
- **Anexo AN:** Rollback Configuration Guide
- **Anexo AO:** Job Scheduler Configuration Guide

---

<div align="center">
<i>馬 — "Caballo" — Performance optimizada como pilar del sistema de migración legacy en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-07 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>⚡ Este documento contiene los benchmarks de performance específicos del UC UMA-07. Acceso obligatorio para SREs, Performance Engineers, Architects, Legal Counsel, Compliance Officers, DPOs y auditores.</i>
</div>