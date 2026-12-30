# 12_UC_Specific_Performance_Benchmarks — Benchmarks de Performance Específicos del UC UMA-10: Actualizar Atributos con Versionado

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-10 — Actualizar Atributos con Versionado  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-30  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Benchmarks de Performance — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por SREs, Performance Engineers, Architects, Data Architects, Veterinarios, Legal Counsel, Compliance Officers, DPOs y auditores de SLA regulatorio y ético  
> **Estándar de Referencia:** ISO 25010 (Performance Efficiency), SPEC, TPC, OWASP MASVS Performance, Load Testing Best Practices, HL7 FHIR R4, UCUM, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 5, 7, 16 y 20, Escala de Henneke  
> **Mermaid Version:** 11.x (flowchart, stateDiagram-v2 nativos)  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodología de Benchmarking](#2-metodología-de-benchmarking)
- [3. Arquitectura de Referencia para Benchmarks](#3-arquitectura-de-referencia-para-benchmarks)
- [4. Benchmarks por Componente](#4-benchmarks-por-componente)
- [5. Benchmarks por Operación CRUD+Version+Track+Alert](#5-benchmarks-por-operación-crudversiontrackalert)
- [6. Benchmarks de Optimistic Locking](#6-benchmarks-de-optimistic-locking)
- [7. Benchmarks de Circuit Breakers](#7-benchmarks-de-circuit-breakers)
- [8. Benchmarks de Validación Multi-Nivel](#8-benchmarks-de-validación-multi-nivel)
- [9. Benchmarks de Cifrado AES-256-GCM](#9-benchmarks-de-cifrado-aes-256-gcm)
- [10. Benchmarks de Sincronización con UMA-15/17/SENASA](#10-benchmarks-de-sincronización-con-uma-1517senasa)
- [11. Benchmarks de Detección ML](#11-benchmarks-de-detección-ml)
- [12. Benchmarks de Exportación HL7 FHIR](#12-benchmarks-de-exportación-hl7-fhir)
- [13. Benchmarks Criptográficos (ZKP + PQC + LTV + AES-256-GCM)](#13-benchmarks-criptográficos-zkp--pqc--ltv--aes-256-gcm)
- [14. Benchmarks de Jobs de Reintento](#14-benchmarks-de-jobs-de-reintento)
- [15. Benchmarks de Append-Only Tables](#15-benchmarks-de-append-only-tables)
- [16. Benchmarks de Base de Datos](#16-benchmarks-de-base-de-datos)
- [17. Benchmarks de Cache (Redis)](#17-benchmarks-de-cache-redis)
- [18. Benchmarks de Event Streaming (Kafka)](#18-benchmarks-de-event-streaming-kafka)
- [19. Benchmarks de Integraciones Externas](#19-benchmarks-de-integraciones-externas)
- [20. Pruebas de Carga (Load Testing)](#20-pruebas-de-carga-load-testing)
- [21. Pruebas de Estrés (Stress Testing)](#21-pruebas-de-estrés-stress-testing)
- [22. Pruebas de Spike (Spike Testing)](#22-pruebas-de-spike-spike-testing)
- [23. Pruebas de Resistencia (Endurance Testing)](#23-pruebas-de-resistencia-endurance-testing)
- [24. Optimizaciones de Performance](#24-optimizaciones-de-performance)
- [25. Monitoreo y Alertas](#25-monitoreo-y-alertas)
- [26. ADRs de Performance](#26-adrs-de-performance)
- [27. Riesgos Específicos de Performance](#27-riesgos-específicos-de-performance)
- [28. Referencias Cruzadas](#28-referencias-cruzadas)
- [29. Historial de Cambios](#29-historial-de-cambios)
- [30. Anexos](#30-anexos)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **UC-Specific Performance Benchmarks** define los **targets de performance medibles** y las **estrategias de testing** para el caso de uso **UMA-10: Actualizar Atributos con Versionado**. A diferencia de UC09 (operaciones CRUD+Identity+Async+Rollback con foco en gestión de nombres), UC10 implica **operaciones de versionado temporal de atributos clínicos y operativos con validación multi-nivel, sincronización eventual con UMA-15/17/SENASA, firma digital del veterinario, detección de anomalías y tendencias con ML, y exportación en HL7 FHIR R4** con particularidades críticas de performance:

1. **Versionado temporal explícito** con `valid_from` y `valid_to`
2. **Almacenamiento Snapshot + Delta** para optimización de storage
3. **Validación multi-nivel** (rangos por especie/raza/edad, unidades UCUM, coherencia temporal, coherencia entre atributos)
4. **Firma digital obligatoria** para atributos clínicos críticos
5. **Registro histórico inmutable** con firmas PQC + LTV en KIZUSHI
6. **Sincronización eventual** con UMA-15 (perfil), UMA-17 (pasaporte) y SENASA
7. **Detección de anomalías y tendencias** mediante ML
8. **Exportación en formatos estándar** (PDF, JSON, HL7 FHIR R4 Observation)
9. **Cumplimiento de estándares** HL7 FHIR R4, UCUM, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 5, 7, 16 y 20

### 1.2. Propósito

1. **Definir benchmarks cuantitativos** para cada operación CRUD+Version+Track+Alert y componente
2. **Establecer metodologías de testing** reproducibles y automatizables
3. **Identificar bottlenecks** potenciales específicos de UC10 (validación multi-nivel, cifrado justificaciones, sincronización UMA-15/17/SENASA, detección ML, exportación FHIR)
4. **Validar SLAs** con pruebas de carga, estrés, spike y endurance
5. **Optimizar performance** con técnicas específicas (caching, batching, async, circuit breakers)
6. **Monitorear en producción** con métricas y alertas proactivas
7. **Documentar decisiones arquitectónicas** que impactan performance (ADRs)
8. **Gestionar riesgos** de performance con planes de contingencia
9. **Garantizar compliance regulatorio y ético** sin sacrificar performance

### 1.3. Diferencias Clave con UC09

| Aspecto | UMA-09 (Nombres) | UMA-10 (Atributos Versionados) |
|---------|------------------|-------------------------------|
| **Operaciones** | 6 CRUD+Identity+Async+Rollback | **6 CRUD+Version+Track+Alert** |
| **Volumen** | 1-5 cambios por equino | **Múltiples cambios por atributo a lo largo de la vida** |
| **Validación externa** | Stud Book, WAHO, SENASA | **UMA-15, UMA-17, SENASA, HL7 FHIR** |
| **Fallback asíncrono** | 1 fallback (Stud Book) | **3 fallbacks (UMA-15, UMA-17, SENASA)** |
| **Cifrado** | Justificaciones | **Justificaciones + Snapshots + Deltas** |
| **MFA obligatorio** | Sí (cambios oficiales) | **Firma digital del veterinario (atributos críticos)** |
| **Detección ML** | No | **Sí (anomalías y tendencias)** |
| **Exportación estándar** | JSON/PDF | **JSON/PDF/HL7 FHIR** |
| **Latencia p95 target** | < 2000ms por solicitud | **< 2000ms por versión** |
| **Throughput target** | 50 solicitudes/minuto | **50 versiones/minuto** |

### 1.4. Alcance

Este documento cubre:

- ✅ **Benchmarks por componente** (21+ componentes: API, Services, Validation, ML, Job, Checkpoint, DB, Cache, Queue, External, Crypto, UMA-15/17/SENASA, Reconciliation)
- ✅ **Benchmarks por operación CRUD+Version+Track+Alert** (6 operaciones: crear versión, consultar actual, consultar historial, consultar as-of-date, comparar versiones, restaurar versión, exportar historial, actualización masiva)
- ✅ **Benchmarks específicos** de optimistic locking, circuit breakers, validación multi-nivel, cifrado justificaciones/snapshots/deltas, sincronización UMA-15/17/SENASA, detección ML, exportación FHIR, lista negra, jobs reintento, append-only
- ✅ **4 tipos de pruebas** (Load, Stress, Spike, Endurance)
- ✅ **Benchmarks específicos** para PostgreSQL, Redis, Kafka, S3 WORM, UMA-15/17/SENASA APIs
- ✅ **Benchmarks criptográficos** para ZKP, PQC (ML-DSA-65, Ed25519, SHA-512), LTV, AES-256-GCM
- ✅ **Benchmarks de integraciones** externas (UMA-15, UMA-17, SENASA, HL7 FHIR, UMA-01/02/04/06/08/09)
- ✅ **Estrategias de optimización** con impacto cuantificado
- ✅ **Monitoreo y alertas** con thresholds específicos
- ✅ **10 ADRs de performance** con justificación técnica
- ✅ **20 riesgos** específicos

---

## 2. Metodología de Benchmarking

### 2.1. Principios de Benchmarking

| # | Principio | Descripción | Implementación |
|---|-----------|-------------|----------------|
| **PB1** | **Reproducibilidad** | Tests pueden ejecutarse múltiples veces con resultados consistentes | Scripts automatizados + ambiente controlado |
| **PB2** | **Aislamiento** | Cada benchmark mide un solo componente/operación | Unit benchmarks + integration benchmarks separados |
| **PB3** | **Realismo** | Cargas de trabajo reflejan uso real en producción | Basado en métricas de usuarios reales |
| **PB4** | **Escalabilidad** | Tests pueden escalar de 1 a 10,000,000 solicitudes | Herramientas de load testing distribuidas |
| **PB5** | **Observabilidad** | Métricas detalladas durante tests | OpenTelemetry + APM + logs |
| **PB6** | **Automatización** | Tests ejecutados en CI/CD | GitHub Actions + k6 + Grafana |
| **PB7** | **Baseline** | Comparación contra versión anterior | Historical data + regression detection |
| **PB8** | **Percentiles** | No solo promedios, sino p50, p95, p99 | Latency distributions |
| **PB9** | **Error Rates** | Performance incluye tasa de errores | Success rate + error breakdown |
| **PB10** | **Resource Usage** | CPU, memory, I/O, network | System metrics durante tests |
| **PB11** | **Version-Aware** | Benchmarks específicos por operación de versionado | 6 operaciones benchmarked |
| **PB12** | **Validation-Aware** | Benchmarks específicos de validaciones multi-nivel | Validación multi-nivel benchmarks |
| **PB13** | **Async-Processing-Aware** | Benchmarks específicos de procesamiento asíncrono | Job scheduler benchmarks |
| **PB14** | **Rollback-Aware** | Benchmarks específicos de rollback transaccional | Rollback performance |
| **PB15** | **UMA15/17/SENASA-Aware** | Benchmarks específicos de sincronización | UMA-15/17/SENASA sync performance |
| **PB16** | **ML-Aware** | Benchmarks específicos de detección ML | ML detection performance |
| **PB17** | **Export-Aware** | Benchmarks específicos de exportación FHIR | HL7 FHIR export performance |
| **PB18** | **Encryption-Aware** | Benchmarks específicos de cifrado justificaciones/snapshots/deltas | AES-256-GCM encryption/decryption |
| **PB19** | **History-Preservation** | Benchmarks específicos de historial inmutable | Append-only write performance |
| **PB20** | **Signature-Aware** | Benchmarks específicos de firma digital | Digital signature performance |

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
| **ML Benchmark Suite** | Benchmarking de ML | Nativo para modelos ML | Solo ML |
| **FHIR Benchmark Tool** | Performance de FHIR | Monitoreo de exportación FHIR | Requiere instrumentación |

### 2.3. Ambiente de Benchmarking

**Especificaciones del ambiente de testing:**

| Componente | Especificación | Justificación |
|------------|----------------|---------------|
| **API Servers** | 3x m5.xlarge (4 vCPU, 16GB RAM) | Production-like, HA |
| **PostgreSQL** | 1x r5.2xlarge (8 vCPU, 64GB RAM) | Production primary |
| **PostgreSQL Read Replica** | 1x r5.xlarge (4 vCPU, 32GB RAM) | Read scaling |
| **Redis** | 1x r5.large (2 vCPU, 16GB RAM) | Cache + circuit breakers + locks + checkpoints |
| **Kafka** | 3x m5.xlarge (4 vCPU, 16GB RAM) | Event streaming HA |
| **Validation Services** | 1x m5.xlarge (4 vCPU, 16GB RAM) | Validación multi-nivel |
| **ML Detection Services** | 1x p3.2xlarge (8 vCPU, 61GB RAM, 1x V100 GPU) | Detección de anomalías y tendencias |
| **Job Services** | 1x m5.xlarge (4 vCPU, 16GB RAM) | Procesamiento asíncrono |
| **Checkpoint Services** | 1x m5.large (2 vCPU, 8GB RAM) | Recovery points |
| **Reconciliation Service** | 1x m5.large (2 vCPU, 8GB RAM) | Reconciliación periódica |
| **Load Generators** | 5x c5.2xlarge (8 vCPU, 16GB RAM) | Distributed load |
| **Network** | 10 Gbps entre componentes | No network bottleneck |
| **Region** | us-east-1 (primary) + eu-west-1 (secondary) | Multi-region |

**Configuración de software:**

| Software | Versión | Configuración |
|----------|---------|---------------|
| **Node.js** | 20.x | Cluster mode, 4 workers per instance |
| **Python (ML)** | 3.11 | TensorFlow 2.15, CUDA 12.0 |
| **PostgreSQL** | 15.4 | max_connections=200, shared_buffers=16GB, work_mem=256MB |
| **Redis** | 7.2 | maxmemory=12GB, maxmemory-policy=allkeys-lru |
| **Kafka** | 3.5.1 | 3 brokers, replication_factor=3, min.insync.replicas=2 |
| **UMA-15 API** | v2.1 | Timeout 500ms, retry 3 |
| **UMA-17 API** | v2.1 | Timeout 500ms, retry 3 |
| **SENASA API** | v1.5 | Timeout 2000ms, retry 3 |
| **HL7 FHIR Server** | R4 | Timeout 1000ms, retry 2 |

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
        CRUD["CRUD+Version+Track+Alert Managers"]
        ValidationSvc["Validation Services"]
        MLDetection["ML Detection Services"]
        JobSvc["Job Services"]
        CheckpointSvc["Checkpoint Services"]
        ReconciliationSvc["Reconciliation Service"]
    end

    subgraph AuthLayer["Auth Layer"]
        SHUGO["SHUGO IAM<br/>(OAuth 2.0 + OIDC)"]
        RedisAuth["Redis Cache<br/>(Sessions + Tokens + CB State + Checkpoints)"]
    end

    subgraph DataLayer["Data Layer"]
        PG["PostgreSQL Primary<br/>(r5.2xlarge)"]
        PGReplica["PostgreSQL Replica<br/>(r5.xlarge)"]
        RedisCache["Redis Cache<br/>(r5.large)"]
    end

    subgraph EventLayer["Event Layer"]
        Kafka["Kafka Cluster<br/>(3x m5.xlarge)"]
        KIZUSHI["KIZUSHI<br/>(PQC + LTV)"]
        S3["S3 WORM"]
    end

    subgraph ValidationLayer["Validation Layer"]
        Validation["Validation Services<br/>(m5.xlarge)"]
        RangosCache["Rangos Cache"]
        UnidadesCache["Unidades Cache"]
        UmbralesCache["Umbrales Cache"]
        PatronesCache["Patrones Cache"]
    end

    subgraph ExternalServices["External Regulatory Services"]
        UMA15["UMA-15 API"]
        UMA17["UMA-17 API"]
        SENASA["SENASA API"]
        HL7["HL7 FHIR Server"]
        UMA01["UMA-01"]
        UMA02["UMA-02"]
        UMA04["UMA-04"]
        UMA06["UMA-06"]
        UMA08["UMA-08"]
        UMA09["UMA-09"]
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
    UMA1 --> ValidationSvc
    UMA1 --> MLDetection
    UMA1 --> JobSvc
    UMA1 --> CheckpointSvc
    UMA1 --> ReconciliationSvc
    UMA1 --> SHUGO
    UMA1 --> RedisAuth
    UMA1 --> PG
    UMA1 --> PGReplica
    UMA1 --> RedisCache
    UMA1 --> Kafka
    UMA1 --> UMA15
    UMA1 --> UMA17
    UMA1 --> SENASA
    UMA1 --> HL7
    UMA1 --> UMA01
    UMA1 --> UMA02
    UMA1 --> UMA04
    UMA1 --> UMA06
    UMA1 --> UMA08
    UMA1 --> UMA09
    UMA1 --> KIZUSHI
    UMA1 --> S3

    ValidationSvc --> Validation
    Validation --> RangosCache
    Validation --> UnidadesCache
    Validation --> UmbralesCache
    Validation --> PatronesCache

    MLDetection --> MLDetection

    ReconciliationSvc --> UMA15
    ReconciliationSvc --> UMA17
    ReconciliationSvc --> SENASA

    NoteCRUD["<b>CRUD+Version+Track+Alert Managers:</b><br/>- AtributoCoordinator<br/>- ValidadorAtributos<br/>- GestorVersiones<br/>- GestorSnapshots<br/>- GestorDeltas<br/>- GestorAlertas<br/>- DetectorAnomalias<br/>- DetectorTendencias<br/>- SincronizadorUMA15<br/>- SincronizadorUMA17<br/>- NotificadorSENASA<br/>- AuditTrailManager<br/>- SealingManager<br/>- FirmaDigitalValidator<br/>- ExportadorHistorial<br/>- FallbackManager<br/>- JobScheduler<br/>- ReconciliationService<br/>- FHIRConverter<br/>- GestorJustificaciones"]
    CRUD -.-> NoteCRUD

    NoteMLDetection["<b>ML Detection Services:</b><br/>- Deteccion de anomalias<br/>- Deteccion de tendencias<br/>- GPU acceleration"]
    MLDetection -.-> NoteMLDetection

    NotePG["<b>CRUD+Version+Track+Alert Operations:</b><br/>- INSERT atributos_versionados<br/>- INSERT versiones (append-only)<br/>- INSERT snapshots<br/>- INSERT deltas<br/>- INSERT alertas_anomalias (append-only)<br/>- INSERT alertas_tendencias (append-only)<br/>- INSERT justificaciones (cifrado)<br/>- INSERT audit_entries (append-only)<br/>- Soft DELETE<br/>- Optimistic locking"]
    PG -.-> NotePG

    classDef note fill:#2c3e50,stroke:#95a5a6,color:#ecf0f1,text-align:left
    class NoteCRUD,NoteMLDetection,NotePG note

```

### 3.2. Flujos de Datos Críticos para Performance

| Flujo | Componentes Involucrados | Latencia Target | Bottleneck Potencial |
|-------|--------------------------|-----------------|----------------------|
| **F01: Creación completa de versión** | Gateway → UMA → Validation → PG → KIZUSHI → UMA-15/17/SENASA → NOTIFY | < 2000ms | Validación multi-nivel |
| **F02: Validación multi-nivel** | Validation → RangosCache → UnidadesCache → UmbralesCache → PatronesCache | < 200ms | Rangos lookup |
| **F03: Cifrado de justificación** | UMA → Encryption Service | < 100ms | CPU intensivo |
| **F04: Verificación UMA-15/17/SENASA** | UMA → UMA-15/17/SENASA API | < 2000ms | Network I/O externo |
| **F05: Sellado PQC + LTV** | UMA → KIZUSHI → S3 | < 500ms | ML-DSA-65 signing |
| **F06: ZKP proof generation** | UMA → ZKP Service | < 500ms | ZKP computation |
| **F07: Detección ML** | UMA → ML Detection | < 500ms | GPU computation |
| **F08: Exportación FHIR** | UMA → FHIR Converter | < 1000ms | Conversión compleja |
| **F09: Circuit breaker state check** | UMA → Redis | < 5ms | Redis latency |
| **F10: Optimistic lock check** | PG (SELECT version + UPDATE) | < 10ms | DB latency |
| **F11: Append-only write** | PG (INSERT + trigger) | < 20ms | Trigger overhead |
| **F12: Publicación de eventos** | UMA → Kafka | < 20ms | Kafka producer latency |
| **F13: Notificaciones regulatorias** | UMA → UMA-15 + UMA-17 + SENASA + NOTIFY | < 500ms | External API latency |
| **F14: Generación de secuencia de versiones** | UMA → Redis | < 10ms | Redis latency + lock |
| **F15: Job de reintento** | JobSvc → UMA | < 100ms | Scheduler overhead |
| **F16: Reconciliación periódica** | ReconciliationSvc → UMA-15/17/SENASA | < 5000ms | Comparación masiva |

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
| **Request handling** | < 2000ms | 1000ms | 1800ms | 2000ms | 50 req/s | < 0.1% |
| **CRUD+Version+Track+Alert logic** | < 1800ms | 900ms | 1600ms | 1800ms | 50 req/s | < 0.1% |
| **Validation (input + business rules)** | < 50ms | 25ms | 45ms | 50ms | 5,000 req/s | < 0.01% |
| **Optimistic locking check** | < 10ms | 5ms | 8ms | 10ms | 10,000 ops/s | < 0.01% |
| **Event emission** | < 20ms | 10ms | 18ms | 20ms | 5,000 req/s | < 0.01% |
| **Response serialization** | < 5ms | 2ms | 4ms | 5ms | 20,000 req/s | < 0.01% |

### 4.3. Validation Services

| Service | Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|---------|--------|-----|-----|-----|------------|------------|
| **ValidadorAtributos** | Validación de rangos | < 100ms | 50ms | 90ms | 100ms | 1,000 ops/s | < 0.1% |
| **ValidadorAtributos** | Validación de unidades | < 50ms | 25ms | 45ms | 50ms | 2,000 ops/s | < 0.1% |
| **ValidadorAtributos** | Validación de coherencia temporal | < 50ms | 25ms | 45ms | 50ms | 2,000 ops/s | < 0.1% |
| **ValidadorAtributos** | Validación de coherencia entre atributos | < 100ms | 50ms | 90ms | 100ms | 1,000 ops/s | < 0.1% |
| **RangosCache** | Lookup de rangos | < 10ms | 5ms | 8ms | 10ms | 10,000 ops/s | < 0.01% |
| **UnidadesCache** | Lookup de unidades | < 10ms | 5ms | 8ms | 10ms | 10,000 ops/s | < 0.01% |
| **UmbralesCache** | Lookup de umbrales | < 10ms | 5ms | 8ms | 10ms | 10,000 ops/s | < 0.01% |
| **PatronesCache** | Lookup de patrones | < 10ms | 5ms | 8ms | 10ms | 10,000 ops/s | < 0.01% |
| **GestorJustificaciones** | Validación de longitud | < 10ms | 5ms | 8ms | 10ms | 10,000 ops/s | < 0.01% |
| **GestorJustificaciones** | Cifrado AES-256-GCM | < 100ms | 50ms | 90ms | 100ms | 10 ops/s | < 0.1% |
| **FirmaDigitalValidator** | Validación de firma | < 200ms | 100ms | 180ms | 200ms | 5 ops/s | < 0.5% |

### 4.4. ML Detection Services

| Service | Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|---------|--------|-----|-----|-----|------------|------------|
| **DetectorAnomalias** | Evaluación de modelo ML | < 500ms | 250ms | 450ms | 500ms | 2 ops/s | < 1% |
| **DetectorTendencias** | Evaluación de modelo ML | < 500ms | 250ms | 450ms | 500ms | 2 ops/s | < 1% |
| **ML Model Loading** | Carga de modelo en memoria | < 1000ms | 500ms | 900ms | 1000ms | 0.1 ops/s | < 0.1% |
| **ML Inference (GPU)** | Inferencia con GPU | < 100ms | 50ms | 90ms | 100ms | 10 ops/s | < 0.1% |

### 4.5. Job Services

| Service | Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|---------|--------|-----|-----|-----|------------|------------|
| **JobSchedulerService** | Programación de jobs | < 100ms | 50ms | 90ms | 100ms | 1,000 ops/s | < 0.01% |
| **JobSchedulerService** | Ejecución de job | < 5000ms | 2500ms | 4500ms | 5000ms | 20 jobs/min | < 1% |
| **RetryManager** | Gestión de reintentos | < 100ms | 50ms | 90ms | 100ms | 1,000 ops/s | < 0.01% |

### 4.6. Checkpoint Services

| Service | Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|---------|--------|-----|-----|-----|------------|------------|
| **CheckpointManager** | Guardado de checkpoint | < 100ms | 50ms | 90ms | 100ms | 1,000 ops/s | < 0.01% |
| **CheckpointRestorer** | Restauración de checkpoint | < 200ms | 100ms | 180ms | 200ms | 500 ops/s | < 0.01% |
| **CheckpointValidator** | Validación de checkpoint | < 50ms | 25ms | 45ms | 50ms | 2,000 ops/s | < 0.01% |

### 4.7. Reconciliation Services

| Service | Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|---------|--------|-----|-----|-----|------------|------------|
| **ReconciliationService** | Reconciliación completa | < 5000ms | 2500ms | 4500ms | 5000ms | 12 ops/hora | < 1% |
| **ReconciliationService** | Detección de inconsistencias | < 1000ms | 500ms | 900ms | 1000ms | 60 ops/hora | < 0.5% |
| **ReconciliationService** | Resolución de inconsistencia | < 500ms | 250ms | 450ms | 500ms | 120 ops/hora | < 0.5% |

### 4.8. CRUD+Version+Track+Alert Managers

| Manager | Métrica | Target | p50 | p95 | p99 | Throughput |
|---------|---------|--------|-----|-----|-----|------------|
| **AtributoCoordinator** | Creación de versión | < 2000ms | 1000ms | 1800ms | 2000ms | 50 ops/s |
| **ValidadorAtributos** | Validación multi-nivel | < 200ms | 100ms | 180ms | 200ms | 500 ops/s |
| **GestorVersiones** | Crear versión | < 300ms | 150ms | 270ms | 300ms | 333 ops/s |
| **GestorSnapshots** | Crear snapshot | < 100ms | 50ms | 90ms | 100ms | 1,000 ops/s |
| **GestorDeltas** | Crear delta | < 100ms | 50ms | 90ms | 100ms | 1,000 ops/s |
| **GestorAlertas** | Gestionar alertas | < 200ms | 100ms | 180ms | 200ms | 500 ops/s |
| **DetectorAnomalias** | Detectar anomalía | < 500ms | 250ms | 450ms | 500ms | 200 ops/s |
| **DetectorTendencias** | Detectar tendencia | < 500ms | 250ms | 450ms | 500ms | 200 ops/s |
| **SincronizadorUMA15** | Sincronizar con UMA-15 | < 500ms | 250ms | 450ms | 500ms | 200 ops/s |
| **SincronizadorUMA17** | Sincronizar con UMA-17 | < 500ms | 250ms | 450ms | 500ms | 200 ops/s |
| **NotificadorSENASA** | Notificar a SENASA | < 2000ms | 1000ms | 1800ms | 2000ms | 50 ops/s |
| **AuditTrailManager** | Log audit entry | < 500ms | 250ms | 450ms | 500ms | 200 ops/s |
| **SealingManager** | Sellado PQC + LTV | < 500ms | 250ms | 450ms | 500ms | 200 ops/s |
| **FirmaDigitalValidator** | Validar firma digital | < 200ms | 100ms | 180ms | 200ms | 500 ops/s |
| **ExportadorHistorial** | Exportar historial | < 1000ms | 500ms | 900ms | 1000ms | 100 ops/s |
| **FallbackManager** | Manejo de fallbacks | < 100ms | 50ms | 90ms | 100ms | 1,000 ops/s |
| **JobScheduler** | Programar job | < 100ms | 50ms | 90ms | 100ms | 1,000 ops/s |
| **ReconciliationService** | Reconciliación periódica | < 5000ms | 2500ms | 4500ms | 5000ms | 12 ops/hora |
| **FHIRConverter** | Convertir a FHIR | < 500ms | 250ms | 450ms | 500ms | 200 ops/s |
| **GestorJustificaciones** | Cifrar justificación | < 100ms | 50ms | 90ms | 100ms | 10 ops/s |

### 4.9. Regulatory Services (UMA-15, UMA-17, SENASA, HL7, UMA-01/02/04/06/08/09)

| Métrica | Target | p50 | p95 | p99 | Timeout | Fallback |
|---------|--------|-----|-----|-----|---------|----------|
| **UMA-15 sync** | < 500ms | 250ms | 450ms | 500ms | 500ms | Fallback asíncrono |
| **UMA-17 sync** | < 500ms | 250ms | 450ms | 500ms | 500ms | Fallback asíncrono |
| **SENASA notification** | < 2000ms | 1000ms | 1800ms | 2000ms | 2000ms | Notificación diferida |
| **HL7 FHIR export** | < 1000ms | 500ms | 900ms | 1000ms | 1000ms | Exportación local |
| **UMA-01/02/04/06/08/09 sync** | < 500ms | 250ms | 450ms | 500ms | 500ms | Buffer + retry |
| **Parallel sync (5 APIs)** | < 2000ms | 1500ms | 1800ms | 2000ms | 2000ms | 50 req/s |
| **Circuit breaker activation** | < 100ms | 50ms | 90ms | 100ms | 1,000 req/s | < 0.1% |
| **Circuit breaker state check (Redis)** | < 5ms | 2ms | 4ms | 5ms | 10,000 req/s | < 0.01% |
| **Fallback to local validation** | < 50ms | 25ms | 45ms | 50ms | 2,000 req/s | < 0.1% |
| **Regulatory cache hit** | < 5ms | 2ms | 4ms | 5ms | 10,000 req/s | < 0.01% |
| **Regulatory cache miss** | < 2000ms | 1000ms | 1800ms | 2000ms | 50 req/s | < 1% |

### 4.10. SHUGO IAM (Authentication + Authorization)

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Token introspection** | < 10ms | 5ms | 8ms | 10ms | 10,000 req/s | < 0.01% |
| **Policy evaluation (OPA)** | < 30ms | 15ms | 25ms | 30ms | 3,000 req/s | < 0.01% |
| **ReBAC check (KIZUNA)** | < 50ms | 25ms | 45ms | 50ms | 2,000 req/s | < 0.01% |
| **Digital signature validation** | < 200ms | 100ms | 180ms | 200ms | 5 ops/s | < 0.5% |
| **Total auth latency** | < 300ms | 150ms | 270ms | 300ms | 5 ops/s | < 0.5% |

### 4.11. PostgreSQL (Primary + Replica)

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Simple SELECT (by PK)** | < 5ms | 2ms | 4ms | 5ms | 5,000 qps | < 0.01% |
| **Complex SELECT (audit trail con filtros)** | < 100ms | 50ms | 90ms | 100ms | 500 qps | < 0.01% |
| **INSERT (atributo)** | < 10ms | 5ms | 8ms | 10ms | 2,000 qps | < 0.01% |
| **INSERT (versión)** | < 10ms | 5ms | 8ms | 10ms | 2,000 qps | < 0.01% |
| **INSERT (snapshot)** | < 10ms | 5ms | 8ms | 10ms | 2,000 qps | < 0.01% |
| **INSERT (delta)** | < 10ms | 5ms | 8ms | 10ms | 2,000 qps | < 0.01% |
| **INSERT (alerta)** | < 10ms | 5ms | 8ms | 10ms | 2,000 qps | < 0.01% |
| **INSERT (justificación cifrada)** | < 20ms | 10ms | 18ms | 20ms | 1,000 qps | < 0.01% |
| **INSERT (audit_entry append-only)** | < 15ms | 8ms | 12ms | 15ms | 1,500 qps | < 0.01% |
| **UPDATE (with optimistic locking)** | < 15ms | 8ms | 12ms | 15ms | 1,500 qps | < 0.01% |
| **Soft DELETE** | < 10ms | 5ms | 8ms | 10ms | 2,000 qps | < 0.01% |
| **Optimistic lock conflict** | < 5ms | 2ms | 4ms | 5ms | 10,000 qps | < 0.01% |
| **State transition trigger** | < 2ms | 1ms | 2ms | 3ms | 5,000 tps | < 0.01% |
| **Encryption trigger (justificación)** | < 5ms | 2ms | 4ms | 5ms | 2,000 tps | < 0.01% |
| **Temporal validation trigger** | < 3ms | 1ms | 2ms | 3ms | 3,000 tps | < 0.01% |
| **Batch INSERT (5 rows)** | < 50ms | 25ms | 45ms | 50ms | 500 qps | < 0.01% |

### 4.12. Redis Cache

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **GET (simple key)** | < 1ms | 0.5ms | 0.8ms | 1ms | 50,000 ops/s | < 0.01% |
| **SET (simple key)** | < 1ms | 0.5ms | 0.8ms | 1ms | 50,000 ops/s | < 0.01% |
| **GET (JSON, 5KB)** | < 2ms | 1ms | 1.5ms | 2ms | 30,000 ops/s | < 0.01% |
| **SET (JSON, 5KB)** | < 2ms | 1ms | 1.5ms | 2ms | 30,000 ops/s | < 0.01% |
| **Circuit breaker state check** | < 5ms | 2ms | 4ms | 5ms | 10,000 ops/s | < 0.01% |
| **Optimistic lock check** | < 2ms | 1ms | 1.5ms | 2ms | 20,000 ops/s | < 0.01% |
| **Regulatory cache hit** | < 5ms | 2ms | 4ms | 5ms | 10,000 ops/s | < 0.01% |
| **Rangos cache lookup** | < 10ms | 5ms | 8ms | 10ms | 10,000 ops/s | < 0.01% |
| **Unidades cache lookup** | < 10ms | 5ms | 8ms | 10ms | 10,000 ops/s | < 0.01% |
| **Umbrales cache lookup** | < 10ms | 5ms | 8ms | 10ms | 10,000 ops/s | < 0.01% |
| **Patrones cache lookup** | < 10ms | 5ms | 8ms | 10ms | 10,000 ops/s | < 0.01% |
| **Distributed lock acquire** | < 10ms | 5ms | 8ms | 10ms | 1,000 ops/s | < 0.1% |
| **Distributed lock release** | < 5ms | 2ms | 4ms | 5ms | 2,000 ops/s | < 0.01% |
| **Checkpoint save** | < 10ms | 5ms | 8ms | 10ms | 1,000 ops/s | < 0.1% |
| **Checkpoint restore** | < 20ms | 10ms | 18ms | 20ms | 500 ops/s | < 0.01% |
| **Job queue push** | < 5ms | 2ms | 4ms | 5ms | 2,000 ops/s | < 0.01% |
| **Job queue pop** | < 5ms | 2ms | 4ms | 5ms | 2,000 ops/s | < 0.01% |
| **Versión cache hit** | < 5ms | 2ms | 4ms | 5ms | 10,000 ops/s | < 0.01% |
| **Statistics cache hit** | < 5ms | 2ms | 4ms | 5ms | 10,000 ops/s | < 0.01% |

### 4.13. Kafka (Event Streaming)

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Produce (single message)** | < 10ms | 5ms | 8ms | 10ms | 10,000 msg/s | < 0.01% |
| **Produce (batch, 100 messages)** | < 50ms | 25ms | 45ms | 50ms | 2,000 msg/s | < 0.01% |
| **Consume (single message)** | < 20ms | 10ms | 18ms | 20ms | 5,000 msg/s | < 0.01% |
| **End-to-end latency** | < 100ms | 50ms | 80ms | 100ms | 5,000 msg/s | < 0.01% |
| **Consumer lag** | < 1000 messages | 100 | 500 | 1000 | — | — |

### 4.14. KIZUSHI (PQC + LTV)

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **SHA-512 hash calculation** | < 5ms | 2ms | 4ms | 5ms | 10,000 ops/s | < 0.01% |
| **Ed25519 signature** | < 5ms | 2ms | 4ms | 5ms | 10,000 ops/s | < 0.01% |
| **ML-DSA-65 signature** | < 100ms | 50ms | 90ms | 100ms | 1,000 ops/s | < 0.01% |
| **TSA timestamp request** | < 50ms | 25ms | 45ms | 50ms | 2,000 ops/s | < 0.01% |
| **LTV Archive creation** | < 100ms | 50ms | 90ms | 100ms | 1,000 ops/s | < 0.01% |
| **S3 WORM storage** | < 200ms | 100ms | 180ms | 200ms | 500 ops/s | < 0.01% |
| **Total sealing latency** | < 500ms | 250ms | 450ms | 500ms | 200 ops/s | < 0.01% |

### 4.15. S3 WORM (AWS S3 Object Lock)

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Upload justificación (10KB)** | < 500ms | 250ms | 450ms | 500ms | 2 ops/s | < 0.1% |
| **Upload snapshot (100KB)** | < 1000ms | 500ms | 900ms | 1000ms | 1 ops/s | < 0.1% |
| **Upload delta (50KB)** | < 800ms | 400ms | 700ms | 800ms | 1.25 ops/s | < 0.1% |
| **Upload LTV Archive (10KB)** | < 500ms | 250ms | 450ms | 500ms | 2 ops/s | < 0.1% |
| **Download justificación (10KB)** | < 500ms | 250ms | 450ms | 500ms | 2 ops/s | < 0.1% |
| **Object Lock activation** | < 100ms | 50ms | 90ms | 100ms | 10 ops/s | < 0.01% |
| **Retention policy application** | < 50ms | 25ms | 45ms | 50ms | 20 ops/s | < 0.01% |
| **Multipart upload (100KB)** | < 1500ms | 750ms | 1350ms | 1500ms | 0.67 ops/s | < 0.5% |

---

## 5. Benchmarks por Operación CRUD+Version+Track+Alert

### 5.1. Operación: Creación Completa de Versión con Validación Exitosa

**Descripción:** Creación completa de una versión de atributo con validación multi-nivel, verificación UMA-15/17/SENASA, cifrado de justificación, firma digital, audit trail, sellado PQC + LTV, detección ML, notificaciones.

| Escenario | p50 | p95 | p99 | Throughput | Error Rate |
|-----------|-----|-----|-----|------------|------------|
| **Happy path (atributo crítico)** | 1500ms | 2500ms | 3000ms | 40 req/s | < 0.5% |
| **Happy path (atributo no crítico)** | 1000ms | 1800ms | 2000ms | 50 req/s | < 0.5% |
| **Con validación UMA-15/17/SENASA exitosa** | 2000ms | 3000ms | 3500ms | 30 req/s | < 1% |
| **Con fallback a validación local** | 800ms | 1200ms | 1500ms | 70 req/s | < 1% |
| **Con idempotency key (cache hit)** | 100ms | 200ms | 300ms | 1,000 req/s | < 0.01% |
| **Con regulatory cache hit** | 1000ms | 1800ms | 2000ms | 50 req/s | < 0.5% |

**Breakdown de latencia (Happy Path con atributo crítico):**

| Fase | Duración p50 | Duración p95 | % del Total |
|------|--------------|--------------|-------------|
| **Autenticación (SHUGO)** | 25ms | 42ms | 2.5% |
| **Autorización (SHUGO)** | 25ms | 42ms | 2.5% |
| **Firma digital validation** | 100ms | 180ms | 10% |
| **Validación de rangos** | 50ms | 90ms | 5% |
| **Validación de unidades** | 25ms | 45ms | 2.5% |
| **Validación de coherencia temporal** | 25ms | 45ms | 2.5% |
| **Validación de coherencia entre atributos** | 50ms | 90ms | 5% |
| **Validación de justificación** | 25ms | 45ms | 2.5% |
| **Cifrado de justificación** | 50ms | 90ms | 5% |
| **Creación de versión** | 100ms | 180ms | 5% |
| **Creación de snapshot/delta** | 50ms | 90ms | 5% |
| **Persistencia en BD** | 40ms | 70ms | 2% |
| **Creación de audit entry** | 250ms | 450ms | 12.5% |
| **Sellado PQC + LTV** | 250ms | 450ms | 12.5% |
| **Emisión de eventos** | 10ms | 15ms | 0.5% |
| **Sincronización con UMA-15** | 250ms | 450ms | 12.5% |
| **Sincronización con UMA-17** | 250ms | 450ms | 12.5% |
| **Notificación a SENASA** | 1000ms | 1800ms | 50% |
| **Detección de anomalías ML** | 250ms | 450ms | 12.5% |
| **Detección de tendencias ML** | 250ms | 450ms | 12.5% |
| **Notificaciones** | 250ms | 450ms | 12.5% |
| **Construcción de response** | 5ms | 10ms | 0.3% |
| **TOTAL** | **1500ms** | **2500ms** | **100%** |

### 5.2. Operación: Consulta de Versión Actual

| Escenario | p50 | p95 | p99 | Throughput | Error Rate |
|-----------|-----|-----|-----|------------|------------|
| **Consulta simple (versión actual)** | 50ms | 90ms | 100ms | 1,000 req/s | < 0.01% |
| **Consulta con cache hit** | 10ms | 18ms | 20ms | 10,000 req/s | < 0.01% |

### 5.3. Operación: Consulta de Historial Completo

| Escenario | p50 | p95 | p99 | Throughput | Error Rate |
|-----------|-----|-----|-----|------------|------------|
| **Consulta de historial (10 versiones)** | 150ms | 270ms | 300ms | 333 req/s | < 0.01% |
| **Consulta de historial (100 versiones)** | 300ms | 500ms | 600ms | 166 req/s | < 0.01% |
| **Consulta con verificación PQC** | 500ms | 900ms | 1000ms | 100 req/s | < 0.01% |
| **Consulta con cache hit** | 10ms | 18ms | 20ms | 10,000 req/s | < 0.01% |

### 5.4. Operación: Consulta "As Of Date"

| Escenario | p50 | p95 | p99 | Throughput | Error Rate |
|-----------|-----|-----|-----|------------|------------|
| **Consulta temporal simple** | 100ms | 180ms | 200ms | 500 req/s | < 0.01% |
| **Consulta temporal con verificación PQC** | 300ms | 500ms | 600ms | 166 req/s | < 0.01% |
| **Consulta temporal con cache hit** | 10ms | 18ms | 20ms | 10,000 req/s | < 0.01% |

### 5.5. Operación: Comparación de Dos Versiones

| Escenario | p50 | p95 | p99 | Throughput | Error Rate |
|-----------|-----|-----|-----|------------|------------|
| **Comparación simple** | 100ms | 180ms | 200ms | 500 req/s | < 0.01% |
| **Comparación con delta calculation** | 150ms | 270ms | 300ms | 333 req/s | < 0.01% |
| **Comparación con gráfico de tendencia** | 200ms | 350ms | 400ms | 250 req/s | < 0.01% |

### 5.6. Operación: Restauración de Versión Anterior

| Escenario | p50 | p95 | p99 | Throughput | Error Rate |
|-----------|-----|-----|-----|------------|------------|
| **Restauración simple** | 500ms | 900ms | 1000ms | 100 req/s | < 0.5% |
| **Restauración con firma digital** | 700ms | 1200ms | 1500ms | 66 req/s | < 0.5% |
| **Restauración con justificación** | 800ms | 1400ms | 1600ms | 62 req/s | < 0.5% |

### 5.7. Operación: Exportación de Historial

| Escenario | p50 | p95 | p99 | Throughput | Error Rate |
|-----------|-----|-----|-----|------------|------------|
| **Exportación PDF (10 versiones)** | 1000ms | 1800ms | 2000ms | 50 req/s | < 0.5% |
| **Exportación JSON (10 versiones)** | 500ms | 900ms | 1000ms | 100 req/s | < 0.5% |
| **Exportación HL7 FHIR (10 versiones)** | 1500ms | 2500ms | 3000ms | 33 req/s | < 0.5% |
| **Exportación con verificación PQC** | 2000ms | 3500ms | 4000ms | 25 req/s | < 0.5% |

### 5.8. Operación: Actualización Masiva de Atributos

| Escenario | p50 | p95 | p99 | Throughput | Error Rate |
|-----------|-----|-----|-----|------------|------------|
| **Actualización de 5 atributos** | 2000ms | 3500ms | 4000ms | 30 req/s | < 1% |
| **Actualización de 10 atributos** | 3000ms | 5000ms | 6000ms | 20 req/s | < 1% |
| **Actualización de 20 atributos** | 5000ms | 8000ms | 10000ms | 10 req/s | < 2% |
| **Actualización con rollback** | 1000ms | 2000ms | 2500ms | 40 req/s | < 1% |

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

**Mitigación:** Rate limiting por atributo (máx 2 requests simultáneos) + distributed lock opcional.

### 6.3. Optimizaciones de Optimistic Locking

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Indexed version field** | -50% check time | B-Tree index on `version` column |
| **Atomic UPDATE with WHERE** | -30% conflict rate | Single atomic operation |
| **Exponential backoff on retry** | -60% contention | 100ms, 200ms, 400ms, 800ms |
| **Rate limiting per atributo** | -80% conflicts | Max 2 concurrent requests per ID |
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

### 7.3. Circuit Breakers Específicos de UC10

| Circuit Breaker | Threshold | Timeout | Fallback |
|-----------------|-----------|---------|----------|
| **UMA-15 (sincronización)** | 5 fallos | 30s | Buffer + retry |
| **UMA-17 (sincronización)** | 5 fallos | 30s | Buffer + retry |
| **SENASA (notificación)** | 5 fallos | 30s | Notificación diferida |
| **HL7 FHIR (exportación)** | 5 fallos | 30s | Exportación local |
| **KIZUSHI (sellado)** | 5 fallos | 30s | Buffer + DLQ |
| **Reconciliation (reconciliación)** | 5 fallos | 30s | Retry diferido |
| **Job Scheduler (jobs reintento)** | 5 fallos | 30s | Buffer + DLQ |

### 7.4. Optimizaciones de Circuit Breaker

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Redis state caching** | -80% state check latency | Local cache with 1s TTL |
| **Batch failure counting** | -50% Redis writes | Count failures in memory, flush every 5s |
| **Async state updates** | No bloquea request | Fire-and-forget Redis updates |
| **Circuit breaker per endpoint** | Mejor granularidad | Separate breakers for UMA-15/UMA-17/SENASA/HL7 |
| **Health check probing** | Detección temprana | Periodic health checks to external APIs |

---

## 8. Benchmarks de Validación Multi-Nivel

### 8.1. Operaciones de Validación Multi-Nivel

| Validación | Target | p50 | p95 | p99 | Throughput | Error Rate |
|------------|--------|-----|-----|-----|------------|------------|
| **Validación de rangos** | < 100ms | 50ms | 90ms | 100ms | 1,000 ops/s | < 0.1% |
| **Validación de unidades** | < 50ms | 25ms | 45ms | 50ms | 2,000 ops/s | < 0.1% |
| **Validación de coherencia temporal** | < 50ms | 25ms | 45ms | 50ms | 2,000 ops/s | < 0.1% |
| **Validación de coherencia entre atributos** | < 100ms | 50ms | 90ms | 100ms | 1,000 ops/s | < 0.1% |
| **Validación de justificación** | < 50ms | 25ms | 45ms | 50ms | 2,000 ops/s | < 0.1% |
| **Validación de firma digital** | < 200ms | 100ms | 180ms | 200ms | 500 ops/s | < 0.5% |
| **Validación multi-nivel completa** | < 200ms | 100ms | 180ms | 200ms | 500 ops/s | < 0.5% |

### 8.2. Comparación de Validaciones Secuenciales vs. Paralelas

| Estrategia | Latencia Total | Throughput | Complejidad |
|------------|----------------|------------|-------------|
| **Secuencial (actual)** | 200ms | 500 ops/s | Baja |
| **Paralelo (rangos + unidades + coherencia)** | 100ms | 1000 ops/s | Media |
| **Paralelo completo (todas)** | 50ms | 2000 ops/s | Alta |

**Estrategia recomendada:** Secuencial para feedback específico al usuario sobre la primera regla violada.

### 8.3. Optimizaciones de Validación

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Cache de rangos** | -50% lookup time | Redis cache con 24h TTL |
| **Cache de unidades** | -40% validation time | Redis cache con 24h TTL |
| **Cache de umbrales** | -50% lookup time | Redis cache con 24h TTL |
| **Cache de patrones** | -50% lookup time | Redis cache con 24h TTL |
| **Batch validation** | -40% total time | Validar múltiples atributos en lote |
| **Regex pre-compilation** | -30% character validation | Compilar regex en startup |
| **Lazy validation** | -20% initial time | Validar solo campos modificados |

---

## 9. Benchmarks de Cifrado AES-256-GCM

### 9.1. Operaciones de Cifrado

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Cifrado justificación (100 chars)** | < 50ms | 25ms | 45ms | 50ms | 20 ops/s | < 0.01% |
| **Cifrado justificación (500 chars)** | < 75ms | 40ms | 70ms | 75ms | 13 ops/s | < 0.01% |
| **Cifrado justificación (1000 chars)** | < 100ms | 50ms | 90ms | 100ms | 10 ops/s | < 0.01% |
| **Cifrado snapshot (10KB)** | < 100ms | 50ms | 90ms | 100ms | 10 ops/s | < 0.01% |
| **Cifrado delta (5KB)** | < 75ms | 40ms | 70ms | 75ms | 13 ops/s | < 0.01% |
| **Descifrado justificación (100 chars)** | < 50ms | 25ms | 45ms | 50ms | 20 ops/s | < 0.01% |
| **Descifrado justificación (500 chars)** | < 75ms | 40ms | 70ms | 75ms | 13 ops/s | < 0.01% |
| **Descifrado justificación (1000 chars)** | < 100ms | 50ms | 90ms | 100ms | 10 ops/s | < 0.01% |

### 9.2. Impacto de Cifrado en Performance

| Operación | Sin Cifrado | Con Cifrado AES-256-GCM | Overhead |
|-----------|-------------|-------------------------|----------|
| **Store justificación** | 50ms | 100ms | +50ms (+100%) |
| **Store snapshot** | 30ms | 80ms | +50ms (+167%) |
| **Store delta** | 20ms | 60| 20ms | 60ms | +40ms (+200%) |
| **Retrieve justificación** | 30ms | 80ms | +50ms (+167%) |
| **Storage usage** | 1KB | 1.5KB | +50% |
| **CPU usage** | 5% | 10% | +100% |

### 9.3. Optimizaciones de Cifrado

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Hardware acceleration** | -70% encryption time | AES-NI instructions |
| **Parallel encryption** | -50% total time | Encrypt chunks in parallel |
| **Key caching** | -30% key retrieval time | Cache keys in memory |
| **Batch encryption** | -40% per-item time | Encrypt multiple items in batch |
| **Compression before encryption** | -20% storage + time | Compress data first |

---

## 10. Benchmarks de Sincronización con UMA-15/17/SENASA

### 10.1. Operaciones de Sincronización

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Sincronización con UMA-15** | < 500ms | 250ms | 450ms | 500ms | 200 ops/s | < 1% |
| **Sincronización con UMA-17** | < 500ms | 250ms | 450ms | 500ms | 200 ops/s | < 1% |
| **Notificación a SENASA** | < 2000ms | 1000ms | 1800ms | 2000ms | 50 ops/s | < 1% |
| **Fallback a buffer local** | < 50ms | 25ms | 45ms | 50ms | 2,000 ops/s | < 0.1% |
| **Reintento con backoff** | Variable | 60s | 300s | 900s | 1 op/min | < 5% |

### 10.2. Escalabilidad de Sincronización

| Batch Size | Concurrent Workers | Total Time | Throughput | Resource Usage |
|------------|-------------------|------------|------------|----------------|
| **10 atributos** | 10 | 500ms | 20 ops/s | CPU: 30%, Memory: 2GB |
| **50 atributos** | 10 | 2500ms | 20 ops/s | CPU: 40%, Memory: 3GB |
| **100 atributos** | 20 | 5000ms | 20 ops/s | CPU: 60%, Memory: 6GB |
| **500 atributos** | 20 | 25000ms | 20 ops/s | CPU: 70%, Memory: 8GB |
| **1000 atributos** | 50 | 50000ms | 20 ops/s | CPU: 90%, Memory: 16GB |

### 10.3. Optimizaciones de Sincronización

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Parallel sync** | -70% total time | Promise.all with max concurrency |
| **Sync caching** | -50% sync time | Cache de sincronizaciones previas |
| **Batch sync** | -60% execution time | Sincronizar múltiples atributos en lote |
| **Async sync** | No bloquea request | Background job processing |
| **Distributed workers** | -80% total time | Multiple sync processors |
| **Progressive batch size** | -30% memory usage | Start small, scale up |

---

## 11. Benchmarks de Detección ML

### 11.1. Operaciones de Detección ML

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Detección de anomalías** | < 500ms | 250ms | 450ms | 500ms | 2 ops/s | < 1% |
| **Detección de tendencias** | < 500ms | 250ms | 450ms | 500ms | 2 ops/s | < 1% |
| **Carga de modelo ML** | < 1000ms | 500ms | 900ms | 1000ms | 0.1 ops/s | < 0.1% |
| **Inferencia GPU** | < 100ms | 50ms | 90ms | 100ms | 10 ops/s | < 0.1% |

### 11.2. Escalabilidad de Detección ML

| Batch Size | GPU Utilization | Total Time | Throughput | Resource Usage |
|------------|-----------------|------------|------------|----------------|
| **1 atributo** | 10% | 500ms | 2 ops/s | GPU: 10%, Memory: 4GB |
| **10 atributos** | 30% | 2500ms | 4 ops/s | GPU: 30%, Memory: 6GB |
| **50 atributos** | 70% | 10000ms | 5 ops/s | GPU: 70%, Memory: 12GB |
| **100 atributos** | 90% | 20000ms | 5 ops/s | GPU: 90%, Memory: 16GB |

### 11.3. Optimizaciones de Detección ML

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **GPU acceleration** | -80% inference time | CUDA + TensorRT |
| **Model batching** | -60% total time | Batch multiple attributes |
| **Async detection** | No bloquea request | Background job processing |
| **Model caching** | -90% load time | Cache models in memory |
| **Distributed inference** | -70% total time | Multiple GPU workers |

---

## 12. Benchmarks de Exportación HL7 FHIR

### 12.1. Operaciones de Exportación

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Exportación PDF (10 versiones)** | < 1000ms | 500ms | 900ms | 1000ms | 100 ops/s | < 0.5% |
| **Exportación JSON (10 versiones)** | < 500ms | 250ms | 450ms | 500ms | 200 ops/s | < 0.5% |
| **Exportación HL7 FHIR (10 versiones)** | < 1500ms | 750ms | 1350ms | 1500ms | 66 ops/s | < 0.5% |
| **Validación de schema FHIR** | < 200ms | 100ms | 180ms | 200ms | 500 ops/s | < 0.1% |

### 12.2. Escalabilidad de Exportación

| Versiones | PDF Time | JSON Time | FHIR Time | Resource Usage |
|-----------|----------|-----------|-----------|----------------|
| **10 versiones** | 1000ms | 500ms | 1500ms | CPU: 30%, Memory: 2GB |
| **50 versiones** | 3000ms | 1500ms | 5000ms | CPU: 50%, Memory: 4GB |
| **100 versiones** | 6000ms | 3000ms | 10000ms | CPU: 70%, Memory: 8GB |
| **500 versiones** | 30000ms | 15000ms | 50000ms | CPU: 90%, Memory: 16GB |

### 12.3. Optimizaciones de Exportación

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Streaming export** | -50% memory usage | Stream data instead of loading all |
| **Parallel export** | -60% total time | Export multiple formats in parallel |
| **Async export** | No bloquea request | Background job processing |
| **FHIR template caching** | -40% conversion time | Cache FHIR templates |
| **Compression** | -70% file size | Gzip compression for JSON/FHIR |

---

## 13. Benchmarks Criptográficos (ZKP + PQC + LTV + AES-256-GCM)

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
| **AES-256-GCM** | Encryption (10KB) | 5ms | 10ms | 15ms | 10,000 ops/s |
| **AES-256-GCM** | Encryption (100KB) | 50ms | 90ms | 100ms | 1,000 ops/s |
| **AES-256-GCM** | Decryption (1KB) | 1ms | 2ms | 3ms | 50,000 ops/s |
| **AES-256-GCM** | Decryption (10KB) | 5ms | 10ms | 15ms | 10,000 ops/s |
| **AES-256-GCM** | Decryption (100KB) | 50ms | 90ms | 100ms | 1,000 ops/s |
| **zk-SNARK** | Proof generation | 250ms | 450ms | 500ms | 200 ops/s |
| **zk-SNARK** | Proof verification | 50ms | 90ms | 100ms | 1,000 ops/s |
| **zk-STARK** | Proof generation | 500ms | 900ms | 1000ms | 100 ops/s |
| **zk-STARK** | Proof verification | 100ms | 180ms | 200ms | 500 ops/s |

### 13.2. Impacto de ZKP en Performance

**Comparación: Sin ZKP vs. Con ZKP**

| Operación | Sin ZKP | Con ZKP (zk-SNARK) | Con ZKP (zk-STARK) | Overhead |
|-----------|---------|-------------------|-------------------|----------|
| **Justification processing** | 50ms | 300ms | 550ms | +500% / +1000% |
| **Total verification latency** | 2000ms | 2250ms | 2500ms | +12.5% / +25% |
| **Throughput** | 50 req/s | 40 req/s | 30 req/s | -20% / -40% |

**Estrategia de mitigación:**

1. **ZKP solo para justificaciones sensibles** (no para todos)
2. **Batch proof generation** (múltiples justificaciones en un solo proof)
3. **Async proof verification** (no bloquea response)
4. **Proof caching** (reuse proofs for identical data)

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
3. **Signature caching:** Reutilizar firmas para eventos idénticos
4. **Hardware acceleration:** Usar HSM/TEE para operaciones PQC

### 13.4. LTV Archive Performance

| Operación | Time (p50) | Time (p95) | Time (p99) |
|-----------|------------|------------|------------|
| **LTV Archive creation** | 100ms | 180ms | 200ms |
| **LTV Archive verification** | 50ms | 90ms | 100ms |
| **LTV Archive retrieval** | 200ms | 400ms | 500ms |
| **LTV Archive renewal (5 years)** | 300ms | 600ms | 800ms |

---

## 14. Benchmarks de Jobs de Reintento

### 14.1. Operaciones de Jobs de Reintento

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **Job scheduling** | < 50ms | 25ms | 45ms | 50ms | 2,000 ops/s | < 0.01% |
| **Job execution** | < 1000ms | 500ms | 900ms | 1000ms | 100 ops/s | < 1% |
| **Job retry** | < 500ms | 250ms | 450ms | 500ms | 200 ops/s | < 1% |
| **Job cancellation** | < 50ms | 25ms | 45ms | 50ms | 2,000 ops/s | < 0.01% |
| **Job status check** | < 10ms | 5ms | 8ms | 10ms | 10,000 ops/s | < 0.01% |

### 14.2. Escalabilidad de Jobs de Reintento

| Batch Size | Concurrent Workers | Total Time | Throughput | Resource Usage |
|------------|-------------------|------------|------------|----------------|
| **50 jobs** | 10 | 5s | 10 jobs/s | CPU: 30%, Memory: 2GB |
| **100 jobs** | 10 | 10s | 10 jobs/s | CPU: 40%, Memory: 3GB |
| **500 jobs** | 20 | 50s | 10 jobs/s | CPU: 60%, Memory: 6GB |
| **1000 jobs** | 20 | 100s | 10 jobs/s | CPU: 70%, Memory: 8GB |
| **5000 jobs** | 50 | 500s | 10 jobs/s | CPU: 90%, Memory: 16GB |

### 14.3. Exponential Backoff Performance

| Intento | Delay | Total Time | Success Rate |
|---------|-------|------------|--------------|
| **1** | 1 min | 1 min | 60% |
| **2** | 5 min | 6 min | 75% |
| **3** | 15 min | 21 min | 85% |
| **4** | 1 h | 1h 21min | 92% |
| **5** | 6 h | 7h 21min | 95% |
| **6+** | 24 h | 31h 21min | 97% |

### 14.4. Optimizaciones de Jobs de Reintento

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Parallel job execution** | -70% total time | Promise.all with max concurrency |
| **Job caching** | -50% scheduling time | Cache scheduled jobs in Redis |
| **Batch job processing** | -60% execution time | Process multiple jobs in batch |
| **Async job execution** | No bloquea scheduling | Background job execution |
| **Distributed workers** | -80% total time | Multiple job processors |
| **Progressive batch size** | -30% memory usage | Start small, scale up |

---

## 15. Benchmarks de Append-Only Tables

### 15.1. Operaciones de Escritura Append-Only

| Métrica | Target | p50 | p95 | p99 | Throughput | Error Rate |
|---------|--------|-----|-----|-----|------------|------------|
| **INSERT versiones** | < 15ms | 8ms | 12ms | 15ms | 1,500 ops/s | < 0.01% |
| **INSERT alertas_anomalias** | < 15ms | 8ms | 12ms | 15ms | 1,500 ops/s | < 0.01% |
| **INSERT alertas_tendencias** | < 15ms | 8ms | 12ms | 15ms | 1,500 ops/s | < 0.01% |
| **INSERT audit_entries** | < 15ms | 8ms | 12ms | 15ms | 1,500 ops/s | < 0.01% |
| **Trigger execution (append-only)** | < 2ms | 1ms | 2ms | 3ms | 5,000 ops/s | < 0.01% |
| **Batch INSERT (5 rows)** | < 50ms | 25ms | 45ms | 50ms | 500 ops/s | < 0.01% |
| **Batch INSERT (10 rows)** | < 80ms | 40ms | 70ms | 80ms | 300 ops/s | < 0.01% |
| **Total append-only writes** | < 30ms | 15ms | 25ms | 30ms | 1,000 ops/s | < 0.01% |

### 15.2. Optimizaciones de Append-Only Tables

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Batch inserts** | -40% latency | Multiple INSERTs in single transaction |
| **Partitioning by date** | -30% query time | Monthly partitions for old data |
| **Index optimization** | -50% query time | Partial indexes for active records |
| **Trigger optimization** | -20% overhead | Minimal trigger logic, async logging |
| **Write-ahead logging** | -30% write latency | WAL optimization |

---

## 16. Benchmarks de Base de Datos

### 16.1. PostgreSQL Benchmarks

**Herramienta:** pgbench

**Configuración de prueba:**

```bash
# Inicializar base de datos de prueba
pgbench -i -s 100 hayate_benchmark

# Ejecutar benchmark (read-only)
pgbench -c 50 -j 4 -T 300 -R 100 -n hayate_benchmark

# Ejecutar benchmark (CRUD+Version+Track+Alert operations)
pgbench -c 50 -j 4 -T 300 -R 50 hayate_benchmark
```

**Resultados esperados:**

| Escenario | TPS | Latency avg | Latency p95 | Latency p99 |
|-----------|-----|-------------|-------------|-------------|
| **Read-only (simple SELECT)** | 5,000 tps | 10ms | 15ms | 20ms |
| **Read-only (audit trail con filtros)** | 1,000 tps | 50ms | 90ms | 100ms |
| **CRUD+Version INSERT (atributo)** | 2,000 tps | 10ms | 15ms | 20ms |
| **CRUD+Version INSERT (versión)** | 2,000 tps | 10ms | 15ms | 20ms |
| **CRUD+Version INSERT (snapshot)** | 2,000 tps | 10ms | 15ms | 20ms |
| **CRUD+Version INSERT (delta)** | 2,000 tps | 10ms | 15ms | 20ms |
| **CRUD+Version INSERT (alerta)** | 2,000 tps | 10ms | 15ms | 20ms |
| **CRUD+Version INSERT (justificación cifrada)** | 1,000 tps | 20ms | 35ms | 40ms |
| **CRUD+Version INSERT (audit_entry append-only)** | 1,500 tps | 15ms | 25ms | 30ms |
| **CRUD+Version UPDATE (with optimistic locking)** | 1,500 tps | 15ms | 25ms | 30ms |
| **CRUD+Version Soft DELETE** | 2,000 tps | 10ms | 15ms | 20ms |
| **Append-only INSERT (versiones)** | 1,500 tps | 15ms | 25ms | 30ms |
| **Append-only INSERT (alertas)** | 1,500 tps | 15ms | 25ms | 30ms |
| **Append-only INSERT (audit_entries)** | 1,500 tps | 15ms | 25ms | 30ms |
| **Batch INSERT (5 rows)** | 500 tps | 50ms | 90ms | 100ms |
| **Optimistic locking conflict** | 1,500 tps | 15ms | 25ms | 30ms |
| **State transition trigger** | 5,000 tps | 2ms | 3ms | 5ms |
| **Encryption trigger (justificación)** | 1,000 tps | 5ms | 8ms | 10ms |
| **Temporal validation trigger** | 3,000 tps | 3ms | 5ms | 7ms |

### 16.2. Query Performance Benchmarks

| Query | Plan | Rows | Time (p50) | Time (p95) | Index Used |
|-------|------|------|------------|------------|------------|
| **SELECT * FROM atributos_versionados WHERE id = $1** | Index Scan | 1 | 2ms | 4ms | idx_atributos_pkey |
| **SELECT * FROM atributos_versionados WHERE equino_id = $1 AND deactivated_at IS NULL** | Index Scan | 5 | 10ms | 20ms | idx_atributos_equino |
| **SELECT * FROM versiones WHERE atributo_id = $1** | Index Scan | 10 | 5ms | 10ms | idx_versiones_atributo |
| **SELECT * FROM versiones WHERE atributo_id = $1 AND valid_from <= $2 AND (valid_to IS NULL OR valid_to > $2)** | Index Scan | 1 | 15ms | 25ms | idx_versiones_valid_from_to |
| **SELECT * FROM alertas_anomalias WHERE atributo_id = $1 AND resuelta = FALSE** | Index Scan | 5 | 10ms | 20ms | idx_alertas_anomalias_atributo_resuelta |
| **SELECT * FROM alertas_tendencias WHERE atributo_id = $1 AND resuelta = FALSE** | Index Scan | 5 | 10ms | 20ms | idx_alertas_tendencias_atributo_resuelta |
| **SELECT * FROM justificaciones WHERE id = $1** | Index Scan | 1 | 5ms | 10ms | idx_justificaciones_pkey |
| **SELECT * FROM audit_entries WHERE recurso = $1 ORDER BY fecha DESC LIMIT 100** | Index Scan | 100 | 50ms | 90ms | idx_audit_recurso_fecha |
| **UPDATE atributos_versionados SET estado = $1, version = version + 1 WHERE id = $2 AND version = $3** | Index Scan + Update | 1 | 15ms | 25ms | idx_atributos_pkey + optimistic locking |

### 16.3. Optimizaciones de Query

**Antes de optimización:**

```sql
-- Query lenta: 500ms
SELECT a.*, v.*, s.*, d.*, al_anom.*, al_tend.*, va.*, um.*, rv.*, pv.*, fd.*, j.*, ae.*, cu.*, pt.*, fb.*, ef.*
FROM uma.atributos_versionados a
LEFT JOIN uma.versiones v ON a.id = v.atributo_id
LEFT JOIN uma.snapshots s ON v.snapshot_id = s.id
LEFT JOIN uma.deltas d ON v.delta_id = d.id
LEFT JOIN uma.alertas_anomalias al_anom ON a.id = al_anom.atributo_id
LEFT JOIN uma.alertas_tendencias al_tend ON a.id = al_tend.atributo_id
LEFT JOIN uma.valores_atributo va ON a.valor_actual_id = va.id
LEFT JOIN uma.unidades_medida um ON a.unidad_medida_id = um.id
LEFT JOIN uma.rangos_validos rv ON a.rango_valido_id = rv.id
LEFT JOIN uma.periodos_vigencia pv ON a.periodo_vigencia_id = pv.id
LEFT JOIN uma.firmas_digitales fd ON v.firma_digital_id = fd.id
LEFT JOIN uma.justificaciones j ON v.justificacion_id = j.id
LEFT JOIN uma.audit_entries ae ON v.audit_entry_id = ae.id
LEFT JOIN uma.configuraciones_umbrales cu ON al_anom.configuracion_umbrales_id = cu.id
LEFT JOIN uma.patrones_tendencia pt ON al_tend.patron_tendencia_id = pt.id
LEFT JOIN uma.fhir_bundles fb ON a.id = fb.atributo_id
LEFT JOIN uma.export_formats ef ON a.id = ef.atributo_id
WHERE a.tenant_id = 'tenant-123-uuid'
ORDER BY a.created_at DESC;
```

**Después de optimización:**

```sql
-- Query optimizada: 50ms
WITH tenant_atributos AS (
    SELECT id, equino_id, tipo_atributo, nombre_atributo, valor_actual_id,
           unidad_medida_id, rango_valido_id, periodo_vigencia_id, estado,
           created_at
    FROM uma.atributos_versionados
    WHERE tenant_id = 'tenant-123-uuid' AND deactivated_at IS NULL
),
atributo_versiones AS (
    SELECT atributo_id, COUNT(*) as total_versiones
    FROM uma.versiones
    WHERE atributo_id IN (SELECT id FROM tenant_atributos)
    GROUP BY atributo_id
),
atributo_alertas_anomalias AS (
    SELECT atributo_id, COUNT(*) as total_alertas_anomalias
    FROM uma.alertas_anomalias
    WHERE atributo_id IN (SELECT id FROM tenant_atributos)
    GROUP BY atributo_id
),
atributo_alertas_tendencias AS (
    SELECT atributo_id, COUNT(*) as total_alertas_tendencias
    FROM uma.alertas_tendencias
    WHERE atributo_id IN (SELECT id FROM tenant_atributos)
    GROUP BY atributo_id
)
SELECT 
    ta.*,
    av.total_versiones,
    aaa.total_alertas_anomalias,
    aat.total_alertas_tendencias
FROM tenant_atributos ta
LEFT JOIN atributo_versiones av ON ta.id = av.atributo_id
LEFT JOIN atributo_alertas_anomalias aaa ON ta.id = aaa.atributo_id
LEFT JOIN atributo_alertas_tendencias aat ON ta.id = aat.atributo_id
ORDER BY ta.created_at DESC;
```

**Mejora:** 500ms → 50ms (10x faster)

---

## 17. Benchmarks de Cache (Redis)

### 17.1. Redis Benchmarks

**Herramienta:** redis-benchmark

**Configuración de prueba:**

```bash
# Benchmark de operaciones básicas
redis-benchmark -h redis-cache -p 6379 -c 100 -n 100000 -t get,set

# Benchmark de operaciones con JSON
redis-benchmark -h redis-cache -p 6379 -c 100 -n 100000 -t get,set -d 5120

# Benchmark de operaciones específicas de UC10
redis-benchmark -h redis-cache -p 6379 -c 100 -n 10000 -t get,set -d 10240
```

**Resultados esperados:**

| Operación | Ops/sec | Latency avg | Latency p95 | Latency p99 |
|-----------|---------|-------------|-------------|-------------|
| **SET (simple key)** | 80,000 ops/s | 1.2ms | 1.8ms | 2.5ms |
| **GET (simple key)** | 90,000 ops/s | 1.0ms | 1.5ms | 2.0ms |
| **SET (5KB JSON)** | 50,000 ops/s | 2.0ms | 3.0ms | 4.0ms |
| **GET (5KB JSON)** | 60,000 ops/s | 1.5ms | 2.5ms | 3.5ms |
| **SET (10KB JSON - Atributo)** | 30,000 ops/s | 3.0ms | 5.0ms | 7.0ms |
| **GET (10KB JSON - Atributo)** | 40,000 ops/s | 2.5ms | 4.0ms | 6.0ms |
| **DEL (simple key)** | 85,000 ops/s | 1.1ms | 1.7ms | 2.3ms |
| **EXPIRE** | 80,000 ops/s | 1.2ms | 1.8ms | 2.5ms |
| **TTL** | 85,000 ops/s | 1.1ms | 1.7ms | 2.3ms |
| **Circuit breaker state check** | 100,000 ops/s | 0.8ms | 1.2ms | 1.8ms |
| **Rangos cache lookup** | 100,000 ops/s | 0.8ms | 1.2ms | 1.8ms |
| **Unidades cache lookup** | 100,000 ops/s | 0.8ms | 1.2ms | 1.8ms |
| **Umbrales cache lookup** | 100,000 ops/s | 0.8ms | 1.2ms | 1.8ms |
| **Patrones cache lookup** | 100,000 ops/s | 0.8ms | 1.2ms | 1.8ms |
| **Distributed lock acquire** | 20,000 ops/s | 5.0ms | 8.0ms | 10.0ms |
| **Distributed lock release** | 30,000 ops/s | 3.0ms | 5.0ms | 7.0ms |
| **Checkpoint save** | 25,000 ops/s | 4.0ms | 7.0ms | 9.0ms |
| **Checkpoint restore** | 25,000 ops/s | 4.0ms | 7.0ms | 9.0ms |
| **Job queue push** | 40,000 ops/s | 2.5ms | 4.0ms | 6.0ms |
| **Job queue pop** | 40,000 ops/s | 2.5ms | 4.0ms | 6.0ms |
| **Versión cache hit** | 80,000 ops/s | 1.2ms | 1.8ms | 2.5ms |
| **Statistics cache hit** | 80,000 ops/s | 1.2ms | 1.8ms | 2.5ms |

### 17.2. Cache Hit Rate Benchmarks

| Escenario | Cache Hit Rate | Avg Latency | p95 Latency |
|-----------|----------------|-------------|-------------|
| **Cold cache (0% hit rate)** | 0% | 50ms | 100ms |
| **Warm cache (50% hit rate)** | 50% | 25ms | 50ms |
| **Hot cache (90% hit rate)** | 90% | 10ms | 20ms |
| **Perfect cache (100% hit rate)** | 100% | 5ms | 10ms |

### 17.3. Estrategia para Maximizar Cache Hit Rate

1. **Pre-warming:** Cargar datos frecuentes en cache antes de picos de tráfico
2. **TTL dinámico:** Ajustar TTL basado en frecuencia de acceso
3. **Cache-aside pattern:** Leer de cache, si miss, leer de DB y populate cache
4. **Write-through:** Escribir en cache y DB simultáneamente
5. **Invalidación selectiva:** Invalidar solo caches afectados por cambios
6. **Regulatory cache:** TTL largo (24h) para validaciones regulatorias
7. **Circuit breaker cache:** TTL corto (60s) para estados de circuit breaker
8. **Checkpoint cache:** TTL medio (1h) para checkpoints
9. **Job queue cache:** TTL corto (5min) para jobs en cola
10. **Versión cache:** TTL muy corto (10s) para versiones en progreso

---

## 18. Benchmarks de Event Streaming (Kafka)

### 18.1. Kafka Producer Benchmarks

**Herramienta:** kafka-producer-perf-test

**Configuración de prueba:**

```bash
kafka-producer-perf-test \
  --topic uma.atributo.versionado \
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

### 18.2. Kafka Consumer Benchmarks

**Resultados esperados:**

| Configuración | Throughput | Latency avg | Consumer Lag |
|---------------|------------|-------------|--------------|
| **1 consumer, 1 partition** | 10,000 msg/s | 50ms | 100 msgs |
| **3 consumers, 3 partitions** | 30,000 msg/s | 30ms | 50 msgs |
| **6 consumers, 6 partitions** | 50,000 msg/s | 20ms | 20 msgs |
| **12 consumers, 12 partitions** | 80,000 msg/s | 15ms | 10 msgs |

### 18.3. End-to-End Latency

| Escenario | Producer → Consumer Latency |
|-----------|----------------------------|
| **Single message, no batching** | 50ms p95 |
| **Batched messages (100 msgs)** | 100ms p95 |
| **With compression (lz4)** | 120ms p95 |
| **With acks=all** | 150ms p95 |
| **Cross-region replication** | 500ms p95 |

### 18.4. Topics Específicos de UC10

| Topic | Partitions | Replication | Retention | Throughput Target |
|-------|------------|-------------|-----------|-------------------|
| **uma.atributo.versionado** | 6 | 3 | 30 días | 500 msg/s |
| **uma.version.restaurada** | 6 | 3 | 30 días | 500 msg/s |
| **uma.alerta.anomala.generada** | 6 | 3 | 30 días | 500 msg/s |
| **uma.alerta.tendencia.generada** | 6 | 3 | 30 días | 500 msg/s |
| **uma.sincronizacion.completada** | 6 | 3 | 30 días | 500 msg/s |
| **uma.historial.exportado** | 6 | 3 | 30 días | 500 msg/s |

---

## 19. Benchmarks de Integraciones Externas

### 19.1. UMA-15 API

| Métrica | Target | p50 | p95 | p99 | Timeout | Fallback |
|---------|--------|-----|-----|-----|---------|----------|
| **Sincronización de atributo** | < 500ms | 250ms | 450ms | 500ms | 500ms | Fallback asíncrono |
| **Availability** | > 99.9% | — | — | — | — | Circuit breaker |
| **Rate limit** | < 500 req/min | — | — | — | — | Queue + retry |

**Impacto en performance de UC10:**

- **UMA-15 disponible:** +500ms a latencia total
- **UMA-15 caído (circuit breaker abierto):** +0ms (fallback inmediato)
- **UMA-15 lento (timeout):** +500ms (luego fallback)

### 19.2. UMA-17 API

| Métrica | Target | p50 | p95 | p99 | Timeout | Fallback |
|---------|--------|-----|-----|-----|---------|----------|
| **Sincronización de atributo crítico** | < 500ms | 250ms | 450ms | 500ms | 500ms | Fallback asíncrono |
| **Availability** | > 99.9% | — | — | — | — | Circuit breaker |
| **Rate limit** | < 500 req/min | — | — | — | — | Queue + retry |

### 19.3. SENASA API

| Métrica | Target | p50 | p95 | p99 | Timeout | Fallback |
|---------|--------|-----|-----|-----|---------|----------|
| **Notificación de cambio crítico** | < 2000ms | 1000ms | 1800ms | 2000ms | 2000ms | Notificación diferida |
| **Availability** | > 99.5% | — | — | — | — | Circuit breaker |
| **Rate limit** | < 100 req/min | — | — | — | — | Queue + retry |

### 19.4. HL7 FHIR Server

| Métrica | Target | p50 | p95 | p99 | Timeout | Fallback |
|---------|--------|-----|-----|-----|---------|----------|
| **Exportación de historial** | < 1000ms | 500ms | 900ms | 1000ms | 1000ms | Exportación local |
| **Availability** | > 99.9% | — | — | — | — | Circuit breaker |
| **Rate limit** | < 100 req/min | — | — | — | — | Queue + retry |

### 19.5. UMA-01/02/04/06/08/09 Integration

| Métrica | Target | p50 | p95 | p99 | Timeout | Fallback |
|---------|--------|-----|-----|-----|---------|----------|
| **Sincronización de datos** | < 500ms | 250ms | 450ms | 500ms | 500ms | Buffer + retry |
| **Availability** | > 99.9% | — | — | — | — | Circuit breaker |
| **Rate limit** | < 500 req/min | — | — | — | — | Queue + retry |

### 19.6. Validación Regulatoria en Paralelo

| Configuración | Latencia Total | Throughput | Error Rate |
|---------------|----------------|------------|------------|
| **UMA-15 + UMA-17 + SENASA + HL7 secuencial** | 4000ms | 25 req/s | < 2% |
| **UMA-15 + UMA-17 + SENASA + HL7 paralelo** | 2000ms | 50 req/s | < 2% |
| **Con circuit breakers abiertos** | 50ms | 2,000 req/s | < 0.1% |
| **Con regulatory cache hits** | 5ms | 10,000 req/s | < 0.01% |

---

## 20. Pruebas de Carga (Load Testing)

### 20.1. Escenario de Carga Normal

**Objetivo:** Validar performance bajo carga esperada en producción.

**Configuración:**

```javascript
// load-test-normal-uc10.js
import http from 'k6/http';
import { check, sleep } from 'k6';
import { Rate, Trend } from 'k6/metrics';

const errorRate = new Rate('errors');
const requestDuration = new Trend('request_duration');

export const options = {
  stages: [
    { duration: '5m', target: 25 },   // Ramp up to 25 users
    { duration: '20m', target: 25 },  // Stay at 25 users
    { duration: '5m', target: 0 },    // Ramp down
  ],
  thresholds: {
    http_req_duration: ['p(95)<2000', 'p(99)<3000'],
    errors: ['rate<0.01'],
    request_duration: ['avg<1000'],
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
  
  // Distribución de operaciones CRUD+Version+Track+Alert
  const operation = Math.random();
  
  if (operation < 0.30) {
    // 30% Creación de versión
    const payload = JSON.stringify({
      atributo_id: getRandomAtributoId(),
      valor: getRandomValor(),
      tipo_dato: 'Numerico',
      unidad_codigo: 'kg',
      unidad_nombre: 'Kilogramo',
      unidad_simbolo: 'kg',
      valid_from: new Date().toISOString(),
      firma_digital: null,
      justificacion: null,
    });
    
    const res = http.post(
      `https://api.hayate.io/v1/atributos/${getRandomAtributoId()}/versiones`,
      payload,
      params
    );
    
    check(res, {
      'status is 201': (r) => r.status === 201,
      'duration < 2000ms': (r) => r.timings.duration < 2000,
    });
  } else if (operation < 0.50) {
    // 20% Consulta de historial
    const res = http.get(
      `https://api.hayate.io/v1/atributos/${getRandomAtributoId()}/versiones`,
      params
    );
    
    check(res, {
      'status is 200': (r) => r.status === 200,
      'duration < 300ms': (r) => r.timings.duration < 300,
    });
  } else if (operation < 0.65) {
    // 15% Consulta as-of-date
    const res = http.get(
      `https://api.hayate.io/v1/atributos/${getRandomAtributoId()}/versiones?fecha=2026-06-15T10:00:00Z`,
      params
    );
    
    check(res, {
      'status is 200': (r) => r.status === 200,
      'duration < 200ms': (r) => r.timings.duration < 200,
    });
  } else if (operation < 0.80) {
    // 15% Comparación de versiones
    const res = http.get(
      `https://api.hayate.io/v1/atributos/${getRandomAtributoId()}/versiones/comparar?version1=${getRandomVersionId()}&version2=${getRandomVersionId()}`,
      params
    );
    
    check(res, {
      'status is 200': (r) => r.status === 200,
      'duration < 200ms': (r) => r.timings.duration < 200,
    });
  } else if (operation < 0.90) {
    // 10% Exportación de historial
    const payload = JSON.stringify({
      atributo_id: getRandomAtributoId(),
      formato: 'JSON',
      rango_fechas: {
        valid_from: '2026-01-01T00:00:00Z',
        valid_to: '2026-12-31T23:59:59Z',
      },
    });
    
    const res = http.post(
      `https://api.hayate.io/v1/atributos/${getRandomAtributoId()}/export`,
      payload,
      params
    );
    
    check(res, {
      'status is 200': (r) => r.status === 200,
      'duration < 1000ms': (r) => r.timings.duration < 1000,
    });
  } else {
    // 10% Actualización masiva
    const payload = JSON.stringify({
      equino_id: getRandomEquinoId(),
      atributos: [
        {
          atributo_id: getRandomAtributoId(),
          valor: getRandomValor(),
          tipo_dato: 'Numerico',
          unidad_codigo: 'kg',
          unidad_nombre: 'Kilogramo',
          unidad_simbolo: 'kg',
          valid_from: new Date().toISOString(),
        },
      ],
    });
    
    const res = http.post(
      `https://api.hayate.io/v1/atributos/masiva`,
      payload,
      params
    );
    
    check(res, {
      'status is 201': (r) => r.status === 201,
      'duration < 5000ms': (r) => r.timings.duration < 5000,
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
| **Virtual users** | 25 | 25 concurrent users |
| **Requests/second** | 25 req/s | 22-25 req/s |
| **p95 latency** | < 2000ms | 1500-1900ms |
| **p99 latency** | < 3000ms | 2500-2900ms |
| **Error rate** | < 1% | 0.1-0.5% |
| **CPU usage (API)** | < 70% | 50-65% |
| **Memory usage (API)** | < 80% | 60-75% |
| **DB connections** | < 150 | 100-130 |
| **Cache hit rate** | > 80% | 85-90% |
| **Regulatory API calls** | < 60/min | 50-55/min |

### 20.2. Escenario de Carga Pico

**Objetivo:** Validar performance bajo carga 10x superior a la normal.

**Configuración:**

```javascript
// load-test-peak-uc10.js
export const options = {
  stages: [
    { duration: '5m', target: 50 },    // Ramp up to 50 users
    { duration: '15m', target: 250 },  // Ramp up to 250 users (10x)
    { duration: '10m', target: 250 },  // Stay at 250 users
    { duration: '5m', target: 0 },     // Ramp down
  ],
  thresholds: {
    http_req_duration: ['p(95)<2500', 'p(99)<3500'],
    errors: ['rate<0.05'],
  },
};
```

**Resultados esperados:**

| Métrica | Target | Resultado Esperado |
|---------|--------|-------------------|
| **Virtual users** | 250 | 250 concurrent users |
| **Requests/second** | 250 req/s | 225-240 req/s |
| **p95 latency** | < 2500ms | 2000-2400ms |
| **p99 latency** | < 3500ms | 3000-3400ms |
| **Error rate** | < 5% | 1-3% |
| **CPU usage (API)** | < 90% | 80-88% |
| **Auto-scaling triggered** | Yes | 3 → 6 instances |
| **Regulatory API rate limit** | Not reached | 80% of quota |

---

## 21. Pruebas de Estrés (Stress Testing)

### 21.1. Escenario de Estrés: Más Allá del Límite

**Objetivo:** Encontrar el punto de ruptura del sistema.

**Configuración:**

```javascript
// stress-test-uc10.js
export const options = {
  stages: [
    { duration: '5m', target: 50 },    // Normal load
    { duration: '10m', target: 250 },  // 5x normal
    { duration: '10m', target: 500 },  // 10x normal
    { duration: '10m', target: 1000 }, // 20x normal (stress)
    { duration: '5m', target: 0 },     // Ramp down
  ],
  thresholds: {
    http_req_duration: ['p(95)<3000'],
    errors: ['rate<0.20'],
  },
};
```

**Puntos de ruptura esperados:**

| Componente | Punto de Ruptura | Síntoma | Mitigación |
|------------|------------------|---------|------------|
| **API Gateway** | ~1000 req/s | Rate limiting kicks in, 429 errors | Auto-scaling + CDN caching |
| **PostgreSQL** | ~250 concurrent writes | Connection pool exhausted, 503 errors | Read replicas + connection pooling |
| **Redis** | ~50,000 ops/s | Memory exhaustion, eviction errors | Cluster mode + memory limit |
| **Kafka** | ~5,000 msg/s | Producer backlog, consumer lag | More partitions + consumers |
| **KIZUSHI** | ~50 seal ops/s | Sealing queue grows, 503 errors | Buffer + async sealing |
| **UMA-15 API** | ~200 req/s | Timeout, circuit breaker opens | Fallback to local validation |
| **UMA-17 API** | ~200 req/s | Timeout, circuit breaker opens | Fallback to local validation |
| **SENASA API** | ~50 req/s | Timeout, circuit breaker opens | Fallback to deferred notification |
| **HL7 FHIR Server** | ~100 req/s | Timeout, circuit breaker opens | Fallback to local export |
| **ML Detection** | ~10 req/s | GPU saturation, queue grows | More GPU workers |
| **Job Scheduler** | ~250 jobs/min | Job queue grows, delayed execution | More workers + distributed processing |
| **Reconciliation** | ~1 reconciliations/min | Reconciliation queue grows | More workers |

### 21.2. Escenario de Estrés: Degradación Gradual

**Objetivo:** Validar que el sistema se degrada gracefully bajo carga extrema.

**Métricas de degradación:**

| Carga | Latencia p95 | Error Rate | Throughput | Estado |
|-------|--------------|------------|------------|--------|
| **1x (25 req/s)** | 2000ms | 0.1% | 25 req/s | ✅ Normal |
| **2x (50 req/s)** | 2200ms | 0.5% | 49 req/s | ✅ Acceptable |
| **5x (125 req/s)** | 2500ms | 2% | 120 req/s | ⚠️ Degraded |
| **10x (250 req/s)** | 3000ms | 5% | 240 req/s | ⚠️ Heavily degraded |
| **20x (500 req/s)** | 4000ms | 15% | 450 req/s | 🔴 Critical |
| **50x (1250 req/s)** | Timeout | 50% | 750 req/s | 🔴 System overload |

**Comportamiento esperado bajo estrés:**

1. **Rate limiting** se activa para proteger el sistema
2. **Circuit breakers** se abren para integraciones regulatorias lentas
3. **Fallback a validación local** cuando UMA-15/17/SENASA no responden
4. **Fallback a exportación local** cuando HL7 FHIR no responde
5. **Fallback a notificación diferida** cuando SENASA no responde
6. **Cache hit rate** aumenta (más requests servidos desde cache)
7. **Non-critical features** se desactivan (notificaciones no críticas)
8. **Queue buffering** para eventos no críticos (KIZUSHI sealing)
9. **Graceful degradation** en lugar de fallo catastrófico

---

## 22. Pruebas de Spike (Spike Testing)

### 22.1. Escenario de Spike: Tráfico Repentino

**Objetivo:** Validar respuesta del sistema a picos súbitos de tráfico.

**Configuración:**

```javascript
// spike-test-uc10.js
export const options = {
  stages: [
    { duration: '10m', target: 25 },    // Normal load
    { duration: '1m', target: 250 },    // Spike to 250 users (10x)
    { duration: '5m', target: 250 },    // Stay at spike
    { duration: '1m', target: 25 },     // Return to normal
    { duration: '10m', target: 25 },    // Recovery
  ],
  thresholds: {
    http_req_duration: ['p(95)<2500'],
    errors: ['rate<0.10'],
  },
};
```

**Resultados esperados:**

| Fase | Duración | Latencia p95 | Error Rate | Auto-scaling |
|------|----------|--------------|------------|--------------|
| **Normal** | 10 min | 2000ms | 0.1% | 3 instances |
| **Spike onset** | 1 min | 2500ms | 3% | Triggered |
| **Spike steady** | 5 min | 2300ms | 1% | 6 instances |
| **Spike end** | 1 min | 2100ms | 0.5% | Scaling down |
| **Recovery** | 10 min | 2000ms | 0.1% | 3 instances |

**Tiempo de recuperación esperado:** < 5 minutos desde el pico hasta estabilidad.

### 22.2. Escenario de Spike: Campaña de Actualización Masiva

**Objetivo:** Simular tráfico de campaña de actualización masiva (temporada de controles veterinarios).

**Configuración:**

```javascript
// version-campaign-spike.js
export const options = {
  stages: [
    { duration: '30m', target: 25 },     // Pre-campaign
    { duration: '5m', target: 100 },     // Campaign launch
    { duration: '120m', target: 100 },   // Campaign steady (2 hours)
    { duration: '5m', target: 25 },      // Campaign end
    { duration: '30m', target: 25 },     // Post-campaign
  ],
};
```

**Impacto esperado:**

| Métrica | Pre-campaign | During campaign | Post-campaign |
|---------|--------------|-----------------|---------------|
| **Requests/second** | 25 req/s | 100 req/s | 25 req/s |
| **p95 latency** | 2000ms | 2500ms | 2000ms |
| **Cache hit rate** | 85% | 95% | 85% |
| **DB connections** | 100 | 150 | 100 |
| **Kafka lag** | 100 msgs | 2500 msgs | 100 msgs |
| **Regulatory API calls** | 25/min | 100/min | 25/min |
| **Circuit breaker activations** | 0 | 1 | 0 |
| **Fallback activations** | 0 | 3 | 0 |

---

## 23. Pruebas de Resistencia (Endurance Testing)

### 23.1. Escenario de Resistencia: Carga Sostenida

**Objetivo:** Detectar memory leaks, connection leaks y degradation over time.

**Configuración:**

```javascript
// endurance-test-uc10.js
export const options = {
  stages: [
    { duration: '30m', target: 50 },    // Warm up
    { duration: '6h', target: 50 },     // Sustained load (6 hours)
    { duration: '30m', target: 0 },     // Cool down
  ],
  thresholds: {
    http_req_duration: ['p(95)<2000'],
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
| **Regulatory API calls** | 25/min | 25/min | 25/min | 25/min | ✅ Stable |
| **Circuit breaker state** | CLOSED | CLOSED | CLOSED | CLOSED | ✅ Stable |
| **Optimistic lock conflicts** | 0.1% | 0.1% | 0.2% | 0.2% | ✅ Stable |
| **Append-only table size** | 1GB | 1.2GB | 1.4GB | 1.6GB | ⚠️ Growing (expected) |
| **ML detection executions** | 0 | 0 | 0 | 0 | ✅ Stable |
| **Checkpoint save rate** | 50/min | 50/min | 50/min | 50/min | ✅ Stable |
| **Reconciliation executions** | 0 | 0 | 0 | 0 | ✅ Stable |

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
- ✅ ML detection executions se mantienen estables
- ✅ Checkpoint save rate se mantiene estable
- ✅ Reconciliation executions se mantienen estables

### 23.2. Escenario de Resistencia: Mixed Workload

**Objetivo:** Simular carga de producción real con mix de operaciones CRUD+Version+Track+Alert.

**Distribución de operaciones:**

| Operación | % del Tráfico | Throughput Target |
|-----------|---------------|-------------------|
| **POST /v1/atributos/{id}/versiones (Creación)** | 20% | 10 req/s |
| **GET /v1/atributos/{id}/versiones (Historial)** | 15% | 7.5 req/s |
| **GET /v1/atributos/{id}/versiones?fecha= (As-of-date)** | 10% | 5 req/s |
| **GET /v1/atributos/{id}/versiones/comparar (Comparación)** | 10% | 5 req/s |
| **POST /v1/atributos/{id}/versiones/{versionId}/restaurar (Restauración)** | 5% | 2.5 req/s |
| **POST /v1/atributos/{id}/export (Exportación)** | 10% | 5 req/s |
| **POST /v1/atributos/masiva (Actualización masiva)** | 5% | 2.5 req/s |
| **GET /v1/atributos/{id} (Consulta actual)** | 15% | 7.5 req/s |
| **GET /v1/alertas (Consulta alertas)** | 10% | 5 req/s |

**Configuración:**

```javascript
// mixed-workload-endurance-uc10.js
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  stages: [
    { duration: '1h', target: 50 },    // Warm up
    { duration: '12h', target: 50 },   // Sustained mixed load
    { duration: '1h', target: 0 },     // Cool down
  ],
};

export default function () {
  const rand = Math.random();
  
  if (rand < 0.20) {
    // Creación de versión (20%)
    const payload = JSON.stringify({
      atributo_id: getRandomAtributoId(),
      valor: getRandomValor(),
      tipo_dato: 'Numerico',
      unidad_codigo: 'kg',
      unidad_nombre: 'Kilogramo',
      unidad_simbolo: 'kg',
      valid_from: new Date().toISOString(),
    });
    
    http.post(
      `https://api.hayate.io/v1/atributos/${getRandomAtributoId()}/versiones`,
      payload,
      { headers: getHeaders() }
    );
  } else if (rand < 0.35) {
    // Consulta de historial (15%)
    http.get(
      `https://api.hayate.io/v1/atributos/${getRandomAtributoId()}/versiones`,
      { headers: getHeaders() }
    );
  } else if (rand < 0.45) {
    // Consulta as-of-date (10%)
    http.get(
      `https://api.hayate.io/v1/atributos/${getRandomAtributoId()}/versiones?fecha=2026-06-15T10:00:00Z`,
      { headers: getHeaders() }
    );
  } else if (rand < 0.55) {
    // Comparación de versiones (10%)
    http.get(
      `https://api.hayate.io/v1/atributos/${getRandomAtributoId()}/versiones/comparar?version1=${getRandomVersionId()}&version2=${getRandomVersionId()}`,
      { headers: getHeaders() }
    );
  } else if (rand < 0.60) {
    // Restauración de versión (5%)
    const payload = JSON.stringify({
      firma_digital: {
        algoritmo: 'Ed25519',
        valor: 'firma-valor',
        certificado: 'certificado-valor',
      },
      justificacion: 'Justificación de restauración de versión anterior por error en registro.',
    });
    
    http.post(
      `https://api.hayate.io/v1/atributos/${getRandomAtributoId()}/versiones/${getRandomVersionId()}/restaurar`,
      payload,
      { headers: getHeaders() }
    );
  } else if (rand < 0.70) {
    // Exportación de historial (10%)
    const payload = JSON.stringify({
      atributo_id: getRandomAtributoId(),
      formato: 'JSON',
      rango_fechas: {
        valid_from: '2026-01-01T00:00:00Z',
        valid_to: '2026-12-31T23:59:59Z',
      },
    });
    
    http.post(
      `https://api.hayate.io/v1/atributos/${getRandomAtributoId()}/export`,
      payload,
      { headers: getHeaders() }
    );
  } else if (rand < 0.75) {
    // Actualización masiva (5%)
    const payload = JSON.stringify({
      equino_id: getRandomEquinoId(),
      atributos: [
        {
          atributo_id: getRandomAtributoId(),
          valor: getRandomValor(),
          tipo_dato: 'Numerico',
          unidad_codigo: 'kg',
          unidad_nombre: 'Kilogramo',
          unidad_simbolo: 'kg',
          valid_from: new Date().toISOString(),
        },
      ],
    });
    
    http.post(
      `https://api.hayate.io/v1/atributos/masiva`,
      payload,
      { headers: getHeaders() }
    );
  } else if (rand < 0.90) {
    // Consulta de atributo actual (15%)
    http.get(
      `https://api.hayate.io/v1/atributos/${getRandomAtributoId()}`,
      { headers: getHeaders() }
    );
  } else {
    // Consulta de alertas (10%)
    http.get(
      `https://api.hayate.io/v1/alertas?atributo_id=${getRandomAtributoId()}`,
      { headers: getHeaders() }
    );
  }
  
  sleep(0.1);
}
```

---

## 24. Optimizaciones de Performance

### 24.1. Optimizaciones Aplicadas

| Optimización | Componente | Impacto | Complejidad | Prioridad |
|--------------|-----------|---------|-------------|-----------|
| **Connection pooling (PgBouncer)** | PostgreSQL | -50% latency | Baja | 🔴 Alta |
| **Prepared statements** | PostgreSQL | -20% latency | Baja | 🔴 Alta |
| **Index optimization** | PostgreSQL | -80% query time | Media | 🔴 Alta |
| **Query optimization (CTEs)** | PostgreSQL | -90% query time | Media | 🔴 Alta |
| **Redis caching (multi-level)** | Application | -80% latency | Media | 🔴 Alta |
| **Async event emission** | Kafka | No bloquea | Baja | 🔴 Alta |
| **Async PQC sealing** | KIZUSHI | No bloquea | Media | 🔴 Alta |
| **Parallel regulatory validation** | UMA-15/17/SENASA/HL7 | -50% latency | Media | 🔴 Alta |
| **Parallel PQC operations** | KIZUSHI | -30% latency | Alta | 🔴 Alta |
| **Batch inserts (Unit of Work)** | PostgreSQL | -40% latency | Media | 🔴 Alta |
| **Circuit breakers** | External APIs | Prevent cascading failures | Media | 🔴 Alta |
| **Rate limiting** | API Gateway | Prevent overload | Baja | 🔴 Alta |
| **Regulatory validation caching** | UMA-15/17/SENASA/HL7 | -80% API calls | Media | 🔴 Alta |
| **Rangos/Unidades/Umbrales/Patrones caching** | Application | -50% lookup time | Media | 🔴 Alta |
| **Checkpoint caching** | CheckpointManager | -80% restore time | Media | 🔴 Alta |
| **Optimistic locking** | PostgreSQL | -70% contention | Media | 🔴 Alta |
| **Append-only optimization** | PostgreSQL | -20% write latency | Baja | 🔴 Alta |
| **Async notifications** | NOTIFY | No bloquea | Baja | 🔴 Alta |
| **Batch job processing** | Job Scheduler | -60% total time | Alta | 🔴 Alta |
| **Distributed workers** | Job Scheduler | -80% total time | Alta | 🟠 Alta |
| **ML batching** | ML Detection | -60% inference time | Alta | 🟠 Alta |
| **Justificación compression** | GestorJustificaciones | -30% storage | Media | 🟡 Media |
| **Snapshot/Delta optimization** | GestorSnapshots/GestorDeltas | -70% storage | Media | 🔴 Alta |
| **Report content caching** | ExportadorHistorial | -80% generation time | Media | 🟠 Alta |
| **LTV Archive pre-creation** | SealingManager | -30% sealing time | Media | 🟡 Media |
| **S3 WORM upload optimization** | SealingManager | -40% storage time | Media | 🟡 Media |
| **Streaming export** | ExportadorHistorial | -50% memory usage | Alta | 🔴 Alta |
| **Parallel export** | ExportadorHistorial | -60% total time | Media | 🟠 Alta |
| **FHIR template caching** | FHIRConverter | -40% conversion time | Media | 🟡 Media |
| **Reconciliation batching** | ReconciliationService | -60% total time | Alta | 🟠 Alta |
| **Incremental reconciliation** | ReconciliationService | -80% total time | Alta | 🔴 Alta |

### 24.2. Impacto Cuantificado de Optimizaciones

**Escenario: Creación completa de versión**

| Optimización | Latencia p95 Antes | Latencia p95 Después | Mejora |
|--------------|-------------------|---------------------|--------|
| **Sin optimizaciones** | 4000ms | — | Baseline |
| **+ Connection pooling** | 4000ms | 3800ms | -5% |
| **+ Prepared statements** | 3800ms | 3600ms | -5% |
| **+ Index optimization** | 3600ms | 3200ms | -11% |
| **+ Redis caching** | 3200ms | 2800ms | -12.5% |
| **+ Regulatory validation caching** | 2800ms | 2400ms | -14% |
| **+ Rangos/Unidades/Umbrales/Patrones caching** | 2400ms | 2200ms | -8% |
| **+ Parallel regulatory validation** | 2200ms | 1800ms | -18% |
| **+ Async event emission** | 1800ms | 1750ms | -3% |
| **+ Async PQC sealing** | 1750ms | 1700ms | -3% |
| **+ Batch inserts (Unit of Work)** | 1700ms | 1600ms | -6% |
| **+ Optimistic locking** | 1600ms | 1550ms | -3% |
| **+ Circuit breakers** | 1550ms | 1500ms | -3% |
| **+ Checkpoint caching** | 1500ms | 1400ms | -7% |
| **+ Snapshot/Delta optimization** | 1400ms | 1200ms | -14% |
| **+ Streaming export** | 1200ms | 1000ms | -17% |
| **+ TOTAL** | **4000ms** | **1000ms** | **-75%** |

### 24.3. Código de Ejemplo: Optimización de Validación Regulatoria en Paralelo

**Antes (lento, secuencial):**

```typescript
// Slow regulatory validation
async function validateRegulatorily(atributo: AtributoVersionado): Promise<Result<void, Error>> {
  // Validar con UMA-15
  const uma15Result = await uma15Client.sincronizarAtributo(atributo);
  if (uma15Result.isFailure) return Result.fail(uma15Result.error);
  
  // Validar con UMA-17
  const uma17Result = await uma17Client.sincronizarAtributo(atributo);
  if (uma17Result.isFailure) return Result.fail(uma17Result.error);
  
  // Validar con SENASA
  const senasaResult = await senasaClient.notificarCambio(atributo);
  if (senasaResult.isFailure) return Result.fail(senasaResult.error);
  
  // Validar con HL7 FHIR
  const hl7Result = await hl7Client.exportarHistorial(atributo);
  if (hl7Result.isFailure) return Result.fail(hl7Result.error);
  
  return Result.ok(undefined);
}
```

**Después (optimizado con paralelo + cache + circuit breaker):**

```typescript
// Optimized regulatory validation with parallel execution + cache + circuit breaker
async function validateRegulatorily(atributo: AtributoVersionado): Promise<Result<void, Error>> {
  const validations = [
    // UMA-15 validation
    (async () => {
      const cacheKey = `regulatory:uma15:${atributo.id}`;
      const cached = await redis.get(cacheKey);
      if (cached) return Result.ok(JSON.parse(cached));
      
      const result = await uma15Validator.validateWithCircuitBreaker(atributo);
      if (result.isFailure) {
        // Fallback to local validation
        return Result.ok({ valido: true, verificado: false, pendiente: true });
      }
      
      await redis.set(cacheKey, JSON.stringify(result.value), 'EX', 86400);
      return result;
    })(),
    
    // UMA-17 validation
    (async () => {
      const cacheKey = `regulatory:uma17:${atributo.id}`;
      const cached = await redis.get(cacheKey);
      if (cached) return Result.ok(JSON.parse(cached));
      
      const result = await uma17Validator.validateWithCircuitBreaker(atributo);
      if (result.isFailure) {
        return Result.ok({ valido: true, verificado: false, pendiente: true });
      }
      
      await redis.set(cacheKey, JSON.stringify(result.value), 'EX', 86400);
      return result;
    })(),
    
    // SENASA validation
    (async () => {
      const cacheKey = `regulatory:senasa:${atributo.id}`;
      const cached = await redis.get(cacheKey);
      if (cached) return Result.ok(JSON.parse(cached));
      
      const result = await senasaValidator.validateWithCircuitBreaker(atributo);
      if (result.isFailure) {
        return Result.ok({ valido: true, verificado: false, pendiente: true });
      }
      
      await redis.set(cacheKey, JSON.stringify(result.value), 'EX', 86400);
      return result;
    })(),
    
    // HL7 FHIR validation
    (async () => {
      const cacheKey = `regulatory:hl7:${atributo.id}`;
      const cached = await redis.get(cacheKey);
      if (cached) return Result.ok(JSON.parse(cached));
      
      const result = await hl7Validator.validateWithCircuitBreaker(atributo);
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

**Mejora:** 3000ms → 1500ms (50% faster, parallel execution)

---

## 25. Monitoreo y Alertas

### 25.1. Métricas de Performance (OpenTelemetry)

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
| **uma15.sync.duration** | Histogram | ms | Per sync | 30 días |
| **uma17.sync.duration** | Histogram | ms | Per sync | 30 días |
| **senasa.notification.duration** | Histogram | ms | Per notification | 30 días |
| **ml.detection.duration** | Histogram | ms | Per detection | 30 días |
| **fhir.export.duration** | Histogram | ms | Per export | 30 días |
| **reconciliation.duration** | Histogram | ms | Per reconciliation | 30 días |
| **checkpoint.save.duration** | Histogram | ms | Per checkpoint | 30 días |
| **rollback.duration** | Histogram | ms | Per rollback | 30 días |
| **job.scheduler.duration** | Histogram | ms | Per job | 30 días |
| **circuit_breaker.state** | Gauge | state | Per breaker | 30 días |
| **optimistic_locking.conflicts** | Counter | conflicts | Per entity | 90 días |
| **append_only.writes** | Counter | writes | Per table | 90 días |
| **crud_version_track_alert.operation.duration** | Histogram | ms | Per CRUD+Version+Track+Alert operation | 30 días |
| **fallback.activation** | Counter | activations | Per fallback type | 90 días |
| **system.cpu.utilization** | Gauge | percentage | Per instance | 90 días |
| **system.memory.utilization** | Gauge | percentage | Per instance | 90 días |

### 25.2. Dashboards de Performance (Grafana)

**Dashboard 1: API Performance**

```json
{
  "dashboard": {
    "title": "UMA-10 API Performance",
    "panels": [
      {
        "title": "Request Rate (req/s)",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(http_server_request_count_total{service=\"uma-atributos\"}[5m])",
            "legendFormat": "{{method}} {{endpoint}}"
          }
        ]
      },
      {
        "title": "Latency Distribution (ms)",
        "type": "heatmap",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(http_server_duration_bucket{service=\"uma-atributos\"}[5m]))",
            "legendFormat": "p95 - {{endpoint}}"
          }
        ]
      },
      {
        "title": "CRUD+Version+Track+Alert Operations Breakdown",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(crud_version_track_alert_operation_duration_count{service=\"uma-atributos\"}[5m])",
            "legendFormat": "{{operation}}"
          }
        ]
      },
      {
        "title": "Error Rate (%)",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(http_server_request_count_total{service=\"uma-atributos\",status=~\"5..\"}[5m]) / rate(http_server_request_count_total{service=\"uma-atributos\"}[5m]) * 100",
            "legendFormat": "{{endpoint}}"
          }
        ]
      },
      {
        "title": "Regulatory API Calls",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(regulatory_api_calls_total{service=\"uma-atributos\"}[5m])",
            "legendFormat": "{{api}}"
          }
        ]
      }
    ]
  }
}
```

**Dashboard 2: Version + Track + Alert Performance**

```json
{
  "dashboard": {
    "title": "UMA-10 Version + Track + Alert Performance",
    "panels": [
      {
        "title": "Multi-level Validation Duration (ms)",
        "type": "graph",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(multi_level_validation_duration_bucket[5m]))",
            "legendFormat": "p95 - {{type}}"
          }
        ]
      },
      {
        "title": "Justification Encryption Duration (ms)",
        "type": "graph",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(justification_encryption_duration_bucket[5m]))",
            "legendFormat": "p95 - encryption"
          }
        ]
      },
      {
        "title": "UMA-15/17/SENASA Sync Duration (ms)",
        "type": "graph",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(uma15_sync_duration_bucket[5m]))",
            "legendFormat": "p95 - UMA-15 sync latency"
          }
        ]
      },
      {
        "title": "ML Detection Duration (ms)",
        "type": "graph",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(ml_detection_duration_bucket[5m]))",
            "legendFormat": "p95 - ML detection latency"
          }
        ]
      },
      {
        "title": "FHIR Export Duration (ms)",
        "type": "graph",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(fhir_export_duration_bucket[5m]))",
            "legendFormat": "p95 - FHIR export latency"
          }
        ]
      },
      {
        "title": "Reconciliation Duration (ms)",
        "type": "graph",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(reconciliation_duration_bucket[5m]))",
            "legendFormat": "p95 - reconciliation latency"
          }
        ]
      },
      {
        "title": "Circuit Breaker Status",
        "type": "graph",
        "targets": [
          {
            "expr": "circuit_breaker_state{service=\"uma-atributos\"}",
            "legendFormat": "{{api}} state"
          }
        ]
      },
      {
        "title": "Fallback Activations",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(fallback_activation_total{service=\"uma-atributos\"}[5m])",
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
    "title": "UMA-10 Database + Cache + Queue Performance",
    "panels": [
      {
        "title": "PostgreSQL Query Duration (ms)",
        "type": "graph",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(db_client_operation_duration_bucket{service=\"uma-atributos\"}[5m]))",
            "legendFormat": "p95 - {{operation}}"
          }
        ]
      },
      {
        "title": "Redis Cache Hit Rate (%)",
        "type": "graph",
        "targets": [
          {
            "expr": "cache_hit_rate{service=\"uma-atributos\"}",
            "legendFormat": "{{cache_type}}"
          }
        ]
      },
      {
        "title": "Kafka Consumer Lag",
        "type": "graph",
        "targets": [
          {
            "expr": "messaging_consume_lag{service=\"uma-atributos\"}",
            "legendFormat": "{{consumer_group}}"
          }
        ]
      },
      {
        "title": "Optimistic Locking Conflicts",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(optimistic_locking_conflicts_total{service=\"uma-atributos\"}[5m])",
            "legendFormat": "{{entity}}"
          }
        ]
      },
      {
        "title": "Append-Only Writes",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(append_only_writes_total{service=\"uma-atributos\"}[5m])",
            "legendFormat": "{{table}}"
          }
        ]
      },
      {
        "title": "Checkpoint Saves",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(checkpoint_saves_total{service=\"uma-atributos\"}[5m])",
            "legendFormat": "{{checkpoint_type}}"
          }
        ]
      }
    ]
  }
}
```

### 25.3. Alertas de Performance

| Alerta | Condición | Severidad | Acción |
|--------|-----------|-----------|--------|
| **High API latency** | p95 > 2000ms por 5 min | 🟠 Alta | Investigar bottlenecks regulatorios |
| **High error rate** | Error rate > 5% por 5 min | 🔴 Crítica | Rollback si es deploy |
| **Low cache hit rate** | Hit rate < 70% por 10 min | 🟡 Media | Revisar TTL y estrategia |
| **High DB latency** | CRUD+Version+Track+Alert operations p95 > 100ms por 5 min | 🟠 Alta | Revisar queries e índices |
| **High Kafka lag** | Consumer lag > 5,000 msgs | 🟠 Alta | Escalar consumers |
| **High KIZUSHI latency** | Sealing p95 > 1000ms | 🟠 Alta | Activar async sealing |
| **High CPU usage** | CPU > 85% por 10 min | 🟠 Alta | Auto-scaling |
| **High memory usage** | Memory > 90% por 10 min | 🔴 Crítica | Auto-scaling + OOM kill |
| **Regulatory API timeout** | UMA-15/17/SENASA/HL7 timeout > 50% | 🟡 Media | Circuit breaker |
| **UMA-15/17/SENASA slow** | UMA-15/17/SENASA p95 > 2500ms | 🟠 Alta | Optimizar sync |
| **ML detection slow** | ML detection p95 > 1000ms | 🟠 Alta | Escalar GPU workers |
| **Reconciliation slow** | Reconciliation p95 > 10000ms | 🟠 Alta | Optimizar reconciliación |
| **Circuit breaker open** | Estado OPEN por > 5 min | 🟠 Alta | Investigar causa raíz |
| **Optimistic locking conflicts** | Conflicts > 10% de requests | 🟠 Alta | Rate limiting per atributo |
| **Append-only table growth** | Growth > 10GB/day | 🟡 Media | Archiving + partitioning |
| **Unit of Work failures** | Failures > 1% de transactions | 🔴 Crítica | Investigar deadlocks |
| **Job Scheduler failures** | Failures > 5% de ejecuciones | 🟠 Alta | Revisar distributed locks |
| **Batch job processing slow** | p95 > 10000ms para 50 jobs | 🟠 Alta | Escalar workers |
| **ML model accuracy drop** | Accuracy < 90% | 🟠 Alta | Retrain model |
| **Fallback activation high** | Activations > 10% de requests | 🟠 Alta | Investigar causa raíz |

---

## 26. ADRs de Performance

### 26.1. ADR-PERF-UC10-001: Validación Regulatoria en Paralelo

- **Estado**: ✅ Accepted
- **Contexto:** Las validaciones con UMA-15, UMA-17, SENASA y HL7 FHIR son independientes y pueden ejecutarse en paralelo para reducir latencia.
- **Decisión**: Usar `Promise.all()` para ejecutar validaciones regulatorias en paralelo.
- **Consecuencias**:
  - ✅ Latencia reducida de 3000ms a 1500ms (-50%)
  - ✅ Mejor uso de recursos
  - ⚠️ Manejo de fallos parciales más complejo
  - ⚠️ Requiere circuit breakers independientes
  - ⚠️ Posible overload de APIs externas

### 26.2. ADR-PERF-UC10-002: Cache de Validaciones Regulatorias (24h TTL)

- **Estado**: ✅ Accepted
- **Contexto:** Las validaciones con UMA-15, UMA-17, SENASA y HL7 FHIR son costosas (~1500ms) y pueden repetirse para el mismo checksum.
- **Decisión**: Implementar cache de 24 horas para validaciones regulatorias.
- **Consecuencias**:
  - ✅ Latencia reducida de 1500ms a 5ms para cache hits
  - ✅ Menor carga en APIs externas
  - ✅ Mejor escalabilidad
  - ⚠️ Posible stale data (mitigado con TTL)
  - ⚠️ Requiere invalidación de cache cuando hay cambios
  - ⚠️ Necesita monitoring de cache hit rate

### 26.3. ADR-PERF-UC10-003: Circuit Breakers en Redis para APIs Regulatorias

- **Estado**: ✅ Accepted
- **Contexto:** Las APIs de UMA-15, UMA-17, SENASA, HL7 FHIR y UMA-01/02/04/06/08/09 pueden fallar o tener latencia alta, causando cascading failures.
- **Decisión**: Implementar circuit breakers con estado almacenado en Redis (TTL 60s) para UMA-15, UMA-17, SENASA, HL7, KIZUSHI, Reconciliation y Job Scheduler.
- **Consecuencias**:
  - ✅ Prevención de cascading failures
  - ✅ Estado compartido entre instancias
  - ✅ Auto-expiración con TTL
  - ⚠️ Requiere Redis disponible
  - ⚠️ Posible pérdida de estado si Redis cae
  - ⚠️ Necesita fallback a estado por defecto

### 26.4. ADR-PERF-UC10-004: Batch Processing para Jobs de Reintento

- **Estado**: ✅ Accepted
- **Contexto:** Los jobs de reintento procesan múltiples reintentos, lo que puede ser lento si se hace uno por uno.
- **Decisión**: Implementar batch processing con concurrencia configurable (max 10 workers) para jobs de reintento.
- **Consecuencias**:
  - ✅ Tiempo total reducido de 50000ms a 5000ms para 50 jobs (-90%)
  - ✅ Mejor uso de recursos
  - ✅ Escalabilidad horizontal con múltiples workers
  - ⚠️ Requiere distributed locks para evitar ejecución duplicada
  - ⚠️ Complejidad de manejo de fallos parciales
  - ⚠️ Necesita monitoring de progreso

### 26.5. ADR-PERF-UC10-005: Optimistic Locking para Prevención de Race Conditions en CRUD+Version+Track+Alert

- **Estado**: ✅ Accepted
- **Contexto:** Múltiples actores pueden intentar modificar el mismo atributo, versión o alerta simultáneamente.
- **Decisión**: Implementar optimistic locking con campo `version` en las entidades `AtributoVersionado`, `Version`, `AlertaAnomalia`, `AlertaTendencia`.
- **Consecuencias**:
  - ✅ Prevención de pérdida de actualizaciones
  - ✅ Mejor performance que pessimistic locking
  - ✅ Detección temprana de conflictos
  - ⚠️ Requiere manejo de errores y reintentos
  - ⚠️ Posible frustración de usuario si hay alta contención
  - ⚠️ Necesita rate limiting per atributo

### 26.6. ADR-PERF-UC10-006: Async Event Emission

- **Estado**: ✅ Accepted
- **Contexto:** La emisión de eventos de dominio no debe bloquear la respuesta al cliente.
- **Decisión**: Implementar emisión asíncrona de eventos a Kafka.
- **Consecuencias**:
  - ✅ Respuesta rápida al cliente (< 2000ms)
  - ✅ Resiliencia ante fallos de Kafka
  - ✅ Mejor performance percibida
  - ⚠️ Eventual consistency
  - ⚠️ Requiere retry + DLQ para mensajes asíncronos
  - ⚠️ Necesita monitoring de cola de mensajes

### 26.7. ADR-PERF-UC10-007: Async PQC Sealing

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

### 26.8. ADR-PERF-UC10-008: Distributed Locks para Versiones y Reconciliación

- **Estado**: ✅ Accepted
- **Contexto:** Las operaciones de versión y reconciliación podrían ejecutarse múltiples veces simultáneamente en un entorno distribuido.
- **Decisión**: Implementar distributed locks en Redis con TTL de 30s para versiones y 1h para reconciliación para prevenir ejecución duplicada.
- **Consecuencias**:
  - ✅ Prevención de colisiones de versión/reconciliación
  - ✅ Coordinación entre instancias
  - ✅ Auto-expiración con TTL
  - ⚠️ Requiere Redis disponible
  - ⚠️ Posible pérdida de lock si Redis cae
  - ⚠️ Necesita monitoring de locks

### 26.9. ADR-PERF-UC10-009: ML Batching para Detección de Anomalías y Tendencias

- **Estado**: ✅ Accepted
- **Contexto:** La detección de anomalías y tendencias con ML es costosa (~500ms) y puede beneficiarse de batching.
- **Decisión**: Implementar ML batching con batch size configurable (default 10).
- **Consecuencias**:
  - ✅ Latencia reducida de 500ms a 250ms por item (-50%)
  - ✅ Mejor uso de recursos GPU
  - ✅ Mayor throughput
  - ⚠️ Requiere buffering de requests
  - ⚠️ Posible latency increase para primeros requests del batch
  - ⚠️ Necesita monitoring de batch size

### 26.10. ADR-PERF-UC10-010: Append-Only Table Partitioning

- **Estado**: ✅ Accepted
- **Contexto:** Las tablas `versiones`, `alertas_anomalias`, `alertas_tendencias` y `audit_entries` crecen rápidamente y pueden afectar performance de queries.
- **Decisión**: Implementar particionamiento por fecha (mensual) para las tablas append-only.
- **Consecuencias**:
  - ✅ Queries más rápidas (partition pruning)
  - ✅ Archiving más fácil
  - ✅ Backups por partition
  - ⚠️ Complejidad de mantenimiento
  - ⚠️ Requiere job de creación de partitions
  - ⚠️ Necesita monitoring de tamaño de partitions

---

## 27. Riesgos Específicos de Performance

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-PERF-UC10-001** | UMA-15/17/SENASA/HL7 APIs caen durante validación | 3 | 4 | 12 | Circuit breakers + fallbacks + reconciliation job | Integration Lead |
| **RISK-PERF-UC10-002** | KIZUSHI no disponible para sellado | 2 | 5 | 10 | Buffer + retry + DLQ | SRE Lead |
| **RISK-PERF-UC10-003** | Rangos/Unidades/Umbrales/Patrones no disponibles | 3 | 3 | 9 | Cache + fallback a defaults | Data Architect |
| **RISK-PERF-UC10-004** | ML detection muy lento | 3 | 3 | 9 | GPU scaling + model optimization | Data Scientist |
| **RISK-PERF-UC10-005** | Job Scheduler no ejecuta reintentos | 2 | 4 | 8 | Monitoring + alerting + manual fallback | SRE Lead |
| **RISK-PERF-UC10-006** | Optimistic locking contention alta | 3 | 3 | 9 | Rate limiting per atributo + exponential backoff | Architect |
| **RISK-PERF-UC10-007** | Append-only tables crecen demasiado rápido | 3 | 3 | 9 | Archiving + partitioning + monitoring | DBA Lead |
| **RISK-PERF-UC10-008** | Circuit breaker state se pierde al caer Redis | 2 | 4 | 8 | Fallback a estado por defecto + monitoring | SRE Lead |
| **RISK-PERF-UC10-009** | Batch job processing satura APIs regulatorias | 3 | 4 | 12 | Rate limiting + progressive batch size | Integration Lead |
| **RISK-PERF-UC10-010** | Distributed lock no se libera tras fallo | 2 | 4 | 8 | TTL automático + monitoring | SRE Lead |
| **RISK-PERF-UC10-011** | Cache de validaciones regulatorias queda obsoleto | 3 | 3 | 9 | TTL de 24h + invalidación manual | Integration Lead |
| **RISK-PERF-UC10-012** | Performance degradation por regulatory API latency | 4 | 4 | 16 | Caching + circuit breakers + fallbacks | Integration Lead |
| **RISK-PERF-UC10-013** | Rangos/Unidades/Umbrales/Patrones muy lentos | 3 | 3 | 9 | Redis cache + indexing | Data Architect |
| **RISK-PERF-UC10-014** | Reconciliación muy lenta para grandes volúmenes | 3 | 4 | 12 | Batch reconciliation + distributed workers | DBA Lead |
| **RISK-PERF-UC10-015** | ML model accuracy drop | 2 | 4 | 8 | Monitoring + retraining | Data Scientist |
| **RISK-PERF-UC10-016** | FHIR export muy lento | 3 | 3 | 9 | Streaming export + parallel processing | Integration Lead |
| **RISK-PERF-UC10-017** | Snapshot corrupto tras fallo | 2 | 3 | 6 | Validation de snapshots + monitoring | QA Lead |
| **RISK-PERF-UC10-018** | Delta corrupto tras fallo | 2 | 3 | 6 | Validation de deltas + monitoring | QA Lead |
| **RISK-PERF-UC10-019** | Versión no se puede reconstruir | 1 | 5 | 5 | Backup de snapshots + deltas | DBA Lead |
| **RISK-PERF-UC10-020** | Alerta no se genera a tiempo | 2 | 4 | 8 | Monitoring de detección ML + alertas | Data Scientist |

---

## 28. Referencias Cruzadas

### 28.1. Documentos del EPIC 01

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

### 28.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `09_Cryptographic_Standards.md` | Benchmarks de PQC, LTV, ZKP |
| `10_Privacy_Framework.md` | Privacidad de justificaciones |
| `Observability_Strategy.md` | Monitoreo y alertas |
| `Disaster_Recovery_Plan.md` | RTO/RPO |
| `FinOps_and_Cloud_Cost_Model.md` | Costos de infraestructura |
| `Compliance_Framework.md` | HL7 FHIR, UCUM, SENASA, Ley 14.346 |

### 28.3. Estándares y Herramientas Externas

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
| **ML Benchmark Suite** | Varios | — | ML benchmarking |
| **FHIR Benchmark Tool** | Varios | — | FHIR performance monitoring |
| **HL7 FHIR R4** | HL7 International | https://www.hl7.org/fhir/ | Intercambio de datos clínicos |
| **UCUM** | Regenstrief Institute | https://unitsofmeasure.org/ | Unidades de medida en salud |
| **Escala de Henneke** | Universidad de Texas | https://bodyconditionscoring.com/ | Condición corporal equina (1-9) |
| **ISO 11784/11785** | ISO | https://www.iso.org/standard/16416.html | Vinculación atributos-microchip |
| **UELN** | WAHO | https://www.waho.org/ | Formato de UELN |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Notificación de atributos críticos |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **W3C DID Core** | W3C | https://www.w3.org/TR/did-core/ | Identidad descentralizada |
| **RFC 3126** | IETF | https://tools.ietf.org/html/rfc3126 | Long-Term Validation |
| **RFC 3161** | IETF | https://tools.ietf.org/html/rfc3161 | Timestamps |
| **GDPR Art. 5** | UE | https://gdpr.eu/article-5/ | Minimización de datos |
| **GDPR Art. 7** | UE | https://gdpr.eu/article-7/ | Consentimiento |
| **GDPR Art. 16** | UE | https://gdpr.eu/article-16/ | Derecho de rectificación |
| **GDPR Art. 20** | UE | https://gdpr.eu/article-20/ | Derecho a la portabilidad |

### 28.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **Load Testing** | k6, Artillery, JMeter, Locust, Gatling | Performance testing |
| **Database Benchmarking** | pgbench, sysbench | DB performance testing |
| **Cache Benchmarking** | redis-benchmark, memtier_benchmark | Cache performance testing |
| **Event Streaming** | kafka-producer-perf-test, kafka-consumer-perf-test | Kafka performance testing |
| **Observability** | OpenTelemetry, Prometheus, Grafana, Datadog, New Relic | Performance monitoring |
| **ML Benchmarking** | TensorFlow Benchmark, PyTorch Benchmark | ML performance testing |
| **FHIR Benchmarking** | Custom tools | FHIR performance monitoring |
| **Documentation** | Markdown, Git | Versionado |

---

## 29. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-30 | Gastón Ruiz | Creación inicial de benchmarks de performance con arquitectura de referencia, benchmarks por componente (30+), benchmarks por operación CRUD+Version+Track+Alert (8), benchmarks específicos (optimistic locking, circuit breakers, validación multi-nivel, cifrado justificaciones/snapshots/deltas, sincronización UMA-15/17/SENASA, detección ML, exportación FHIR, lista negra, jobs reintento, append-only), 4 tipos de pruebas (load, stress, spike, endurance), 30 optimizaciones, monitoreo y alertas, 10 ADRs y 20 riesgos |

---

## 30. Anexos

- **Anexo A:** k6 Load Testing Scripts (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/load-tests-uc10/`)
- **Anexo B:** pgbench Configuration (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/pgbench-config-uc10.sql`)
- **Anexo C:** Redis Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/redis-benchmark-results-uc10.csv`)
- **Anexo D:** Kafka Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/kafka-benchmark-results-uc10.csv`)
- **Anexo E:** PQC Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/pqc-benchmark-results-uc10.csv`)
- **Anexo F:** ZKP Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/zkp-benchmark-results-uc10.csv`)
- **Anexo G:** AES-256-GCM Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/aes-benchmark-results-uc10.csv`)
- **Anexo H:** UMA-15/17/SENASA Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/uma15-17-senasa-benchmark-results-uc10.csv`)
- **Anexo I:** S3 WORM Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/s3-benchmark-results-uc10.csv`)
- **Anexo J:** Circuit Breaker Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/circuit-breaker-benchmark-results-uc10.csv`)
- **Anexo K:** Rangos/Unidades/Umbrales/Patrones Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/rangos-unidades-umbrales-patrones-benchmark-results-uc10.csv`)
- **Anexo L:** Reconciliation Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/reconciliation-benchmark-results-uc10.csv`)
- **Anexo M:** ML Detection Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/ml-detection-benchmark-results-uc10.csv`)
- **Anexo N:** FHIR Export Benchmark Results (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/fhir-export-benchmark-results-uc10.csv`)
- **Anexo O:** Grafana Dashboard Templates (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/grafana-dashboards-uc10/`)
- **Anexo P:** Prometheus Alert Rules (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/prometheus-alerts-uc10.yml`)
- **Anexo Q:** OpenTelemetry Configuration (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/otel-config-uc10.yml`)
- **Anexo R:** PostgreSQL Configuration (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/postgresql-uc10.conf`)
- **Anexo S:** Redis Configuration (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/redis-uc10.conf`)
- **Anexo T:** Kafka Configuration (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/kafka-uc10.properties`)
- **Anexo U:** ISO 25010 Performance Efficiency Standard
- **Anexo V:** k6 Documentation (`https://k6.io/docs/`)
- **Anexo W:** OpenTelemetry Specification (`https://opentelemetry.io/docs/`)
- **Anexo X:** HL7 FHIR R4 Specification
- **Anexo Y:** UCUM Specification
- **Anexo Z:** Escala de Condición Corporal de Henneke (1-9)
- **Anexo AA:** ISO 11784/11785 - Vinculación atributos-microchip
- **Anexo AB:** UELN Standard (WAHO)
- **Anexo AC:** SENASA Resolución 211/2019 - Notificación de atributos críticos
- **Anexo AD:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo AE:** GDPR Art. 5 - Minimización de Datos
- **Anexo AF:** GDPR Art. 7 - Consentimiento
- **Anexo AG:** GDPR Art. 16 - Derecho de Rectificación
- **Anexo AH:** GDPR Art. 20 - Derecho a la Portabilidad
- **Anexo AI:** W3C DID Core Specification
- **Anexo AJ:** RFC 3126 - Long-Term Validation
- **Anexo AK:** RFC 3161 - Timestamps
- **Anexo AL:** Lista de Atributos Críticos para Notificación SENASA
- **Anexo AM:** Lista de Rangos Válidos por Raza y Edad
- **Anexo AN:** Lista de Unidades UCUM Soportadas
- **Anexo AO:** Lista de Umbrales Configurables para Alertas
- **Anexo AP:** Lista de Patrones de Tendencia
- **Anexo AQ:** ZKP Implementation Guide
- **Anexo AR:** AES-256-GCM Implementation Guide
- **Anexo AS:** PQC Implementation Guide
- **Anexo AT:** ML Model Implementation Guide
- **Anexo AU:** FHIR Implementation Guide
- **Anexo AV:** Circuit Breaker Configuration Guide
- **Anexo AW:** UMA-15/17/SENASA Configuration Guide
- **Anexo AX:** Reconciliation Configuration Guide
- **Anexo AY:** Checkpoint Configuration Guide
- **Anexo AZ:** Job Scheduler Configuration Guide

---

<div align="center">
<i>馬 — "Caballo" — Performance optimizada como pilar del sistema de gestión versionada de atributos en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-10 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>⚡ Este documento contiene los benchmarks de performance específicos del UC UMA-10. Acceso obligatorio para SREs, Performance Engineers, Architects, Veterinarios, Legal Counsel, Compliance Officers, DPOs y auditores.</i>
</div>