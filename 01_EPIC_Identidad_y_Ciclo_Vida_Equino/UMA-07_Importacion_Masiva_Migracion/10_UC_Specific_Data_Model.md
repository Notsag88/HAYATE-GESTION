# 10_UC_Specific_Data_Model — Modelo de Datos Específico del UC UMA-07: Importación Masiva de Equinos Legacy

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-07 — Importación Masiva de Equinos Legacy  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-26  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Modelo de Datos Específico — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Data Architects, DBAs, Backend Developers, Legal Counsel, Compliance Officers, DPOs y auditores de trazabilidad regulatoria y ética  
> **Estándar de Referencia:** SQL:2016, JSON Schema Draft 2020-12, CloudEvents 1.0.2, ISO 11179 (Metadata Registry), ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 25, W3C DID Core  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Principios de Modelado de Datos](#2-principios-de-modelado-de-datos)
- [3. Modelo Lógico de Datos (ERD)](#3-modelo-lógico-de-datos-erd)
- [4. Modelo Físico de Datos (PostgreSQL)](#4-modelo-físico-de-datos-postgresql)
- [5. Modelo de Datos para APIs (JSON Schemas)](#5-modelo-de-datos-para-apis-json-schemas)
- [6. Modelo de Datos para Eventos (CloudEvents)](#6-modelo-de-datos-para-eventos-cloudevents)
- [7. Modelo de Datos para Cache (Redis)](#7-modelo-de-datos-para-cache-redis)
- [8. Modelo de Datos para Storage (S3 WORM)](#8-modelo-de-datos-para-storage-s3-worm)
- [9. Estrategias de Particionamiento y Escalabilidad](#9-estrategias-de-particionamiento-y-escalabilidad)
- [10. Data Lineage y Trazabilidad](#10-data-lineage-y-trazabilidad)
- [11. Seguridad y Privacidad de Datos](#11-seguridad-y-privacidad-de-datos)
- [12. Evolución del Esquema (Schema Migration)](#12-evolución-del-esquema-schema-migration)
- [13. ADRs de Modelo de Datos](#13-adrs-de-modelo-de-datos)
- [14. Riesgos Específicos](#14-riesgos-específicos)
- [15. Referencias Cruzadas](#15-referencias-cruzadas)
- [16. Historial de Cambios](#16-historial-de-cambios)
- [17. Anexos](#17-anexos)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **UC-Specific Data Model** define la **estructura de datos exacta** necesaria para implementar el caso de uso **UMA-07: Importación Masiva de Equinos Legacy**. A diferencia de los UCs anteriores (UMA-01: creación con ID, UMA-02: creación NN, UMA-03: regularización, UMA-04: gestión CRUD, UMA-05: detección de duplicados, UMA-06: registro de nacimiento), este UC introduce **nuevas entidades específicas** para el proceso de migración masiva de datos legacy, con particularidades críticas:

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
12. **Logs detallados** con estadísticas y reportes exportables
13. **Integración bidireccional** con UMA-03 (regularización), UMA-04 (IDs), UMA-05 (duplicados)
14. **Fallback graceful** a asignación local, detección local, notificación diferida
15. **Protección especial** para datos legacy (GDPR Art. 25) con cifrado AES-256-GCM
16. **Checkpointing** para recovery ante fallos
17. **Cumplimiento de estándares** ISO 11784/11785, UELN, SENASA Res. 211/2019, Ley 14.346

### 1.2. Propósito

1. **Definir el esquema físico** de PostgreSQL para las entidades de UC07
2. **Especificar contratos de datos** para APIs (JSON Schema) y Eventos (CloudEvents)
3. **Diseñar estructuras de cache** en Redis para performance y circuit breakers
4. **Establecer políticas de almacenamiento** en S3 WORM para LTV Archives y datos legacy cifrados
5. **Garantizar integridad transaccional** mediante ACID y Unit of Work
6. **Garantizar inmutabilidad del audit trail** mediante triggers append-only
7. **Prevenir race conditions** mediante optimistic locking
8. **Garantizar seguridad y privacidad** mediante RLS, encriptación y audit trail
9. **Planificar la escalabilidad** mediante particionamiento
10. **Servir como fuente de verdad** para DBAs y desarrolladores backend
11. **Facilitar la trazabilidad** de datos desde el origen hasta el consumo
12. **Cumplir compliance regulatorio y ético** (ISO 11784/11785, UELN, SENASA, Ley 14.346, GDPR Art. 25)

### 1.3. Alcance

Este documento cubre:

- ✅ **Modelo Lógico (ERD)** específico para UC07 con 9 entidades principales
- ✅ **Modelo Físico (DDL)** para PostgreSQL 15+ con 14 tablas nuevas, 8 enums, constraints, índices, RLS, triggers append-only, triggers de transición de estado, triggers de cifrado, optimistic locking
- ✅ **JSON Schemas** para Request/Response de API (IniciarImportacion, DryRun, ConfigurarMapeo, ImportacionResponse, ProgresoResponse, ReporteResponse, AuditTrailResponse)
- ✅ **CloudEvents Schema** para 12 eventos de dominio (ImportacionIniciada, ImportacionCompletada, ImportacionFallida, ImportacionPausada, ImportacionReanudada, ImportacionCancelada, ImportacionRollback, ArchivoValidado, MapeoConfigurado, DatosTransformados, DuplicadoDetectado, IdentificadorAsignado, LoteProcesado, CheckpointGuardado, ProgresoActualizado, ReporteGenerado, NotificacionSENASAEnviada, NotificacionStudBookEnviada, FallbackActivado, ErrorDetectado, RollbackEjecutado, DryRunCompletado, ScriptValidado)
- ✅ **Redis Data Structures** para cache, circuit breakers, distributed locks, checkpoints, secuencias
- ✅ **S3 Object Structure** para LTV Archives, datos legacy cifrados, scripts custom, reportes
- ✅ **Row Level Security (RLS)** para multi-tenancy
- ✅ **Triggers append-only** para audit trail inmutable
- ✅ **Triggers de cifrado** para datos legacy (AES-256-GCM)
- ✅ **Optimistic locking** con campo `version`
- ✅ **Soft delete** con campos `deleted_at` y `activo`
- ✅ **Estrategias de particionamiento** y escalabilidad
- ✅ **Data Lineage** y flujos de datos con clasificación de sensibilidad regulatoria/ética
- ✅ **Políticas de encriptación** y privacidad
- ✅ **Estrategia de migración** de esquema
- ✅ **10 ADRs** de modelado de datos específicos de UC07
- ✅ **15 riesgos** específicos

### 1.4. Diferencias Clave con UCs Anteriores

| Aspecto | UMA-01 | UMA-02 | UMA-03 | UMA-04 | UMA-05 | UMA-06 | UMA-07 |
|---------|--------|--------|--------|--------|--------|--------|--------|
| **Operación principal** | INSERT | INSERT | UPDATE + INSERT | CRUD completo | Detect + Resolve | Create + Validate + Certify | **Bulk Import + Transform + Validate + Async Process** |
| **Tabla principal** | `uma.equinos` | `uma.equinos_nn` | `uma.equinos` (update) | `uma.identificadores` | `uma.detecciones_duplicados` | `uma.nacimientos` | **`uma.importaciones`** |
| **Tablas nuevas** | 5 | 8 | 3 | 5 | 11 | 12 | **14** (+ importaciones, importacion_batches, importacion_registros, importacion_errores, importacion_logs, importacion_reportes, mapeo_campos, transformaciones_custom, equinos_importados, checkpoints_importacion, jobs_reintento, archivos_legacy, progreso_importacion, estadisticas_importacion) |
| **Enums** | 5 | 4 | 6 | 9 | 12 | 11 | **8** (+ formato_archivo, estado_importacion, estado_batch, estado_registro, tipo_error, modo_importacion, prioridad_error, estado_job) |
| **Transacciones** | Simples | Simples | Complejas (6 ops) | CRUD con optimistic locking | Detect + Resolve atómico | Registro + Validación + Certificación atómico | **Bulk Import + Transform + Validate + Async + Rollback atómico** |
| **Audit trail** | Básico | Básico | Exhaustivo (migración) | Exhaustivo (CRUD) | Exhaustivo + ML decisions + Ethics audit | Exhaustivo + genealogía + certificación + DNA | **Exhaustivo + migración + transformación + validación + rollback** |
| **Append-only tables** | 0 | 0 | 3 | 2 | 2 | 3 | **3** (audit_entries, importacion_logs, archivos_legacy) |
| **Optimistic locking** | No | No | Sí | Sí | Sí | Sí | **Sí** (importaciones, mapeo_campos, transformaciones_custom) |
| **Soft delete** | No | No | No | Sí | Sí | Sí | **Sí** (importaciones, mapeo_campos) |
| **Cifrado column-level** | No | No | No | No | Sí (features ML) | Sí (datos DNA, fotos) | **Sí** (datos legacy, scripts custom) |
| **Circuit breaker state** | No | No | No | Sí | Sí (ML + GPU) | Sí (Stud Book + SENASA + KIZUSHI) | **Sí** (UMA-05 + UMA-04 + SENASA + Stud Books) |
| **Jobs de reintento** | No | No | No | No | No | Sí | **Sí** (notificaciones, sincronización) |
| **Checkpoints** | No | No | No | No | No | No | **Sí** (para recovery) |
| **Secuencias únicas** | No | No | No | No | No | Sí (UELN + código caso) | **No** (usa IDs de UMA-04) |
| **Consentimientos** | No | No | No | No | No | Sí (DNA GDPR Art. 9) | **Sí** (datos legacy GDPR Art. 25) |

### 1.5. No Alcance

- ❌ Modelo de datos de otros UCs (→ sus propios documentos)
- ❌ Modelo de datos global del EPIC (→ `05_Data_Dictionary.md`)
- ❌ Configuración de infraestructura de BD (→ `Integration_Guide.md`)
- ❌ Scripts de migración detallados (→ `11_Import_Migration_Strategy.md`)
- ❌ Modelo de datos de KIDŌ Engine (→ documento específico de KIDŌ)
- ❌ Implementación del ML Model (→ repositorio de ML)

### 1.6. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `04_Initial_Domain_Model.md` (UMA-07) | **Fuente**: entidades y VOs que se mapean a tablas |
| `08_Final_Class_Design.md` (UMA-07) | **Refina**: clases concretas con atributos |
| `09_Modern_Artifacts.md` (UMA-07) | **Complementa**: Data Flow Diagrams |
| `11_UC_Specific_Security_Threats.md` (UMA-07) | **Protege**: amenazas a datos |
| `10_Privacy_Retention_LegalHold.md` (EPIC) | **Rige**: políticas de privacidad y retención |
| `02_Equine_Lifecycle_State_Model.md` (EPIC) | **Complementa**: estado del equino |
| `04_Identifier_Standards.md` (EPIC) | **Complementa**: estándares de identificación |

---

## 2. Principios de Modelado de Datos

### 2.1. Los 17 Principios

| # | Principio | Descripción | Implementación en UC07 |
|---|-----------|-------------|----------------------|
| **DM1** | **Single Source of Truth** | Cada dato tiene una única fuente autorizada | `uma.importaciones` es la fuente de migración |
| **DM2** | **Normalization (3NF)** | Minimizar redundancia | Tablas separadas para importaciones, lotes, registros, errores, logs, reportes, mapeos, transformaciones, equinos importados |
| **DM3** | **Immutability for Audit** | Los datos históricos no se modifican | `uma.importacion_logs`, `uma.archivos_legacy` son append-only |
| **DM4** | **Soft Deletes** | Los datos no se borran físicamente | Columnas `deleted_at` y `activo` en importaciones, mapeo_campos |
| **DM5** | **Multi-Tenancy Isolation** | Datos de tenants aislados | RLS (Row Level Security) por `tenant_id` |
| **DM6** | **Encryption at Rest** | Datos sensibles cifrados | AES-256-GCM para datos legacy y scripts custom |
| **DM7** | **Type Safety** | Tipos de datos estrictos | UUID, TIMESTAMPTZ, ENUMs, CHECK constraints |
| **DM8** | **Performance by Design** | Índices para queries críticos | Índices B-Tree en importacion_id, batch_id, registro_id, estado |
| **DM9** | **Scalability** | Diseñado para crecer | Particionamiento por `tenant_id` y `fecha_creacion` |
| **DM10** | **Privacy by Default** | Minimización de datos expuestos | Vistas con masking para perfiles públicos |
| **DM11** | **Regulatory Compliance by Design** | Cumplimiento normativo integrado | ISO 11784/11785, UELN, SENASA, Ley 14.346 |
| **DM12** | **Ethics Compliance by Design** | Ética en IA y datos sensibles integrada | GDPR Art. 25 para datos legacy |
| **DM13** | **Migration-Aware** | Procesos de migración legacy modelados explícitamente | Tablas específicas para archivos legacy, transformaciones, mapeos |
| **DM14** | **Bulk-Operation-Aware** | Operaciones masivas modeladas con batch processing | Tablas de lotes, checkpoints, jobs |
| **DM15** | **Async-Processing-Aware** | Procesamiento asíncrono con jobs en cola | Tablas de jobs_reintento, progreso_importacion |
| **DM16** | **Rollback-Aware** | Estrategias de recovery modeladas | Checkpoints, savepoints, audit trail de rollbacks |
| **DM17** | **Optimistic Locking** | Prevención de race conditions | Campo `version` en importaciones, mapeo_campos, transformaciones_custom |

### 2.2. Comparación: Modelo UMA-01 vs. UMA-02 vs. UMA-03 vs. UMA-04 vs. UMA-05 vs. UMA-06 vs. UMA-07

| Aspecto | UMA-01 | UMA-02 | UMA-03 | UMA-04 | UMA-05 | UMA-06 | UMA-07 |
|---------|--------|--------|--------|--------|--------|--------|--------|
| **Tablas principales** | `equinos` | `equinos_nn` | `equinos` (update) | `identificadores` | `detecciones_duplicados` | `nacimientos` | **`importaciones`** |
| **Tablas de audit** | 0 | 0 | 3 | 2 | 2 | 3 | **3** (importacion_logs, archivos_legacy, audit_entries) |
| **Tablas de migración** | 0 | 0 | 0 | 0 | 0 | 0 | **3** (archivos_legacy, mapeo_campos, transformaciones_custom) |
| **Tablas de procesamiento** | 0 | 0 | 0 | 0 | 0 | 0 | **4** (importacion_batches, importacion_registros, checkpoints_importacion, jobs_reintento) |
| **Tablas de resultado** | 0 | 0 | 0 | 0 | 0 | 0 | **3** (importacion_errores, importacion_reportes, equinos_importados) |
| **Enums** | 5 | 4 | 6 | 9 | 12 | 11 | **8** |
| **Constraints CHECK** | 8 | 10 | 12 | 15 | 25+ | 30+ | **35+** |
| **Triggers** | 1 | 3 | 5 | 8 | 12+ | 15+ | **18+** |
| **Índices** | 10 | 15 | 18 | 20 | 30+ | 35+ | **40+** |
| **Vistas** | 1 | 2 | 2 | 3 | 4 | 5 | **6** |
| **RLS Policies** | 4 | 7 | 7 | 5 | 8 | 10 | **12** |
| **Cifrado column-level** | No | No | No | No | Sí | Sí | **Sí** (datos legacy + scripts custom) |
| **Circuit breaker state** | No | No | No | Sí | Sí | Sí | **Sí** (4 circuit breakers) |
| **Jobs de reintento** | No | No | No | No | No | Sí | **Sí** |
| **Checkpoints** | No | No | No | No | No | No | **Sí** |
| **Consentimientos** | No | No | No | No | No | Sí | **Sí** (datos legacy GDPR Art. 25) |
| **Secuencias únicas** | No | No | No | No | No | Sí | **No** (usa IDs de UMA-04) |

---

## 3. Modelo Lógico de Datos (ERD)

### 3.1. Diagrama Entidad-Relación

```plantuml
@startuml UC07_ERD
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9
skinparam entity {
    BackgroundColor #E3F2FD
    BorderColor #1976D2
}

title Modelo Lógico de Datos (ERD) — UC07 (疾風)

entity "uma.equinos" as equinos {
  * id : UUID <<PK>>
  --
  did_definitivo : VARCHAR(255) <<UK>>
  nombre : VARCHAR(100)
  estado_vital : estado_vital_enum
  tenant_id : UUID <<FK>>
  version : INTEGER
}

entity "uma.importaciones" as importaciones {
  * id : UUID <<PK>>
  --
  archivo_id : UUID <<FK>>
  mapeo_id : UUID <<FK>>
  transformacion_id : UUID <<FK>>
  configuracion : JSONB
  estado : estado_importacion_enum
  tenant_id : UUID
  version : INTEGER
  activo : BOOLEAN
  deleted_at : TIMESTAMPTZ
}

entity "uma.importacion_batches" as batches {
  * id : UUID <<PK>>
  --
  importacion_id : UUID <<FK>>
  numero_lote : INTEGER
  tamaño_lote : INTEGER
  estado : estado_batch_enum
  checkpoint_id : UUID <<FK>>
  tenant_id : UUID
}

entity "uma.importacion_registros" as registros {
  * id : UUID <<PK>>
  --
  importacion_id : UUID <<FK>>
  batch_id : UUID <<FK>>
  numero_registro : INTEGER
  datos_legacy : JSONB
  datos_transformados : JSONB
  resultado_validacion : JSONB
  estado : estado_registro_enum
  duplicado_detectado : JSONB
  resolucion_duplicado : JSONB
  equino_importado_id : UUID <<FK>>
  tenant_id : UUID
}

entity "uma.importacion_errores" as errores {
  * id : UUID <<PK>>
  --
  importacion_id : UUID <<FK>>
  registro_id : UUID <<FK>>
  batch_id : UUID <<FK>>
  tipo_error : tipo_error_enum
  prioridad : prioridad_error_enum
  mensaje : TEXT
  detalles : JSONB
  resuelto : BOOLEAN
  fecha_resolucion : TIMESTAMPTZ
  tenant_id : UUID
}

entity "uma.importacion_logs" as logs {
  * id : UUID <<PK>>
  --
  importacion_id : UUID <<FK>>
  actor_did : VARCHAR(255)
  accion : VARCHAR(255)
  recurso : VARCHAR(255)
  fecha : TIMESTAMPTZ
  firma_pqc : JSONB
  ltv_archive_ref : VARCHAR(255)
  tenant_id : UUID
}

entity "uma.importacion_reportes" as reportes {
  * id : UUID <<PK>>
  --
  importacion_id : UUID <<FK>>
  tipo : VARCHAR(100)
  fecha_generacion : TIMESTAMPTZ
  contenido : JSONB
  firma_pqc : JSONB
  ltv_archive_ref : VARCHAR(255)
  tenant_id : UUID
}

entity "uma.mapeo_campos" as mapeos {
  * id : UUID <<PK>>
  --
  nombre : VARCHAR(100)
  descripcion : TEXT
  formato_origen : formato_archivo_enum
  mapeos : JSONB
  validaciones : JSONB
  activo : BOOLEAN
  tenant_id : UUID
  version : INTEGER
}

entity "uma.transformaciones_custom" as transformaciones {
  * id : UUID <<PK>>
  --
  nombre : VARCHAR(100)
  descripcion : TEXT
  script : TEXT
  lenguaje : VARCHAR(50)
  sandbox_config : JSONB
  validado : BOOLEAN
  fecha_validacion : TIMESTAMPTZ
  tenant_id : UUID
  version : INTEGER
}

entity "uma.equinos_importados" as equinos_imp {
  * id : UUID <<PK>>
  --
  importacion_id : UUID <<FK>>
  registro_id : UUID <<FK>>
  equino_id : UUID <<FK>>
  datos_legacy : JSONB
  datos_transformados : JSONB
  identificadores_asignados : JSONB
  regularizacion_pendiente : BOOLEAN
  tenant_id : UUID
}

entity "uma.archivos_legacy" as archivos {
  * id : UUID <<PK>>
  --
  nombre : VARCHAR(255)
  formato : formato_archivo_enum
  tamaño : BIGINT
  checksum : VARCHAR(64)
  fecha_subida : TIMESTAMPTZ
  datos_cifrados : JSONB
  tenant_id : UUID
}

entity "uma.checkpoints_importacion" as checkpoints {
  * id : UUID <<PK>>
  --
  batch_id : UUID <<FK>>
  ultimo_registro_procesado : INTEGER
  estado : JSONB
  fecha_creacion : TIMESTAMPTZ
  tenant_id : UUID
}

entity "uma.jobs_reintento" as jobs {
  * id : UUID <<PK>>
  --
  tipo_job : VARCHAR(100)
  referencia_id : UUID
  datos : JSONB
  estado : estado_job_enum
  intentos : INTEGER
  max_intentos : INTEGER
  proximo_reintento : TIMESTAMPTZ
  ultimo_error : TEXT
  tenant_id : UUID
}

entity "uma.progreso_importacion" as progreso {
  * id : UUID <<PK>>
  --
  importacion_id : UUID <<FK>>
  total_registros : INTEGER
  registros_procesados : INTEGER
  registros_exitosos : INTEGER
  registros_fallidos : INTEGER
  registros_duplicados : INTEGER
  porcentaje : DECIMAL
  fecha_inicio : TIMESTAMPTZ
  fecha_ultima_actualizacion : TIMESTAMPTZ
  tenant_id : UUID
}

entity "uma.estadisticas_importacion" as estadisticas {
  * id : UUID <<PK>>
  --
  importacion_id : UUID <<FK>>
  total_registros : INTEGER
  registros_exitosos : INTEGER
  registros_fallidos : INTEGER
  registros_duplicados : INTEGER
  registros_omitidos : INTEGER
  tiempo_total : INTEGER
  tiempo_promedio_por_registro : DECIMAL
  errores_por_tipo : JSONB
  tenant_id : UUID
}

entity "uma.audit_entries" as audit {
  * id : UUID <<PK>>
  --
  actor_did : VARCHAR(255)
  accion : VARCHAR(255)
  recurso : VARCHAR(255)
  fecha : TIMESTAMPTZ
  firma_pqc : JSONB
  ltv_archive_ref : VARCHAR(255)
  tenant_id : UUID
}

' Relaciones
equinos ||--o{ importaciones : "origen 0..*"
equinos ||--o{ equinos_imp : "importados 0..*"

importaciones ||--o{ batches : "procesa en lotes 0..*"
importaciones ||--o{ registros : "registra 0..*"
importaciones ||--o{ errores : "logkea errores 0..*"
importaciones ||--o{ logs : "audit trail 0..*"
importaciones ||--o{ reportes : "genera reportes 0..*"
importaciones ||--o{ equinos_imp : "importa equinos 0..*"
importaciones ||--o| progreso : "tiene progreso 1"
importaciones ||--o| estadisticas : "tiene estadísticas 1"

importaciones }o--|| archivos : "archivo 1"
importaciones }o--|| mapeos : "mapeo 1"
importaciones }o--o| transformaciones : "transformación 0..1"

batches }o--o| checkpoints : "checkpoint 0..1"
batches ||--o{ registros : "contiene registros 0..*"
batches ||--o{ errores : "contiene errores 0..*"

registros }o--o| equinos_imp : "crea equino 0..1"
registros }o--o| errores : "tiene error 0..1"

note right of importaciones
  **Tabla Principal:**
  - Información de importación
  - Configuración de migración
  - Optimistic locking
  - Soft delete
end note

note right of logs
  **Append-Only:**
  - Inmutable
  - Triggers de prevención
  - Compliance ISO 27001
  - Firmas PQC + LTV
end note

note right of archivos
  **Datos Legacy Cifrados:**
  - AES-256-GCM
  - Checksum SHA-256
  - GDPR Art. 25 compliance
  - Trigger de cifrado automático
end note

note right of checkpoints
  **Checkpoints:**
  - Recovery points
  - Estado de lotes
  - Distributed locks
end note

note right of jobs
  **Jobs de Reintento:**
  - Exponential backoff
  - Estados de ejecución
  - Notificaciones diferidas
end note

@enduml
```

### 3.2. Descripción de Entidades

| Entidad | Tipo | Descripción | Cardinalidad con Importacion | Operación en UC07 |
|---------|------|-------------|------------------------------|-------------------|
| **equinos** | Aggregate Root | Datos principales del equino (lectura + versionado) | 1 | READ + UPDATE version |
| **importaciones** | Entity principal | Procesos de importación masiva | 1 | **CRUD completo** |
| **importacion_batches** | Entity de lote | Lotes de procesamiento | 0..* | INSERT + UPDATE |
| **importacion_registros** | Entity de registro | Registros individuales procesados | 0..* | INSERT + UPDATE |
| **importacion_errores** | Entity de error | Errores detectados | 0..* | INSERT + UPDATE |
| **importacion_logs** | Entity de log | Audit trail inmutable (append-only) | 0..* | INSERT (append-only) |
| **importacion_reportes** | Entity de reporte | Reportes estadísticos | 0..* | INSERT |
| **mapeo_campos** | Entity de mapeo | Configuración de mapeo de campos | 0..* | INSERT + UPDATE + soft delete |
| **transformaciones_custom** | Entity de transformación | Scripts custom de transformación | 0..* | INSERT + UPDATE |
| **equinos_importados** | Entity de equino importado | Equinos creados desde datos legacy | 0..* | INSERT |
| **archivos_legacy** | Entity de archivo | Archivos legacy subidos (cifrado) | 0..* | INSERT (append-only) |
| **checkpoints_importacion** | Entity de checkpoint | Checkpoints para recovery | 0..* | INSERT + UPDATE |
| **jobs_reintento** | Entity de job | Jobs de reintento programados | 0..* | INSERT + UPDATE |
| **progreso_importacion** | Entity de progreso | Progreso de importación | 0..1 | INSERT + UPDATE |
| **estadisticas_importacion** | Entity de estadísticas | Estadísticas de importación | 0..1 | INSERT + UPDATE |
| **audit_entries** | Entity de audit | Audit trail inmutable (append-only) | 0..* | INSERT (append-only) |

### 3.3. Value Objects (Embedded en Tablas)

| Value Object | Tabla | Columna | Tipo | Descripción |
|--------------|-------|---------|------|-------------|
| **ArchivoImportacion** | importaciones | archivo_id | UUID FK | Referencia a archivo legacy |
| **FormatoArchivo** | archivos_legacy | formato | ENUM | Formato del archivo |
| **ProgresoImportacion** | progreso_importacion | (varias columnas) | — | Progreso de importación |
| **EstadisticasImportacion** | estadisticas_importacion | (varias columnas) | — | Estadísticas de importación |
| **ConfiguracionImportacion** | importaciones | configuracion | JSONB | Configuración de importación |
| **ResultadoValidacion** | importacion_registros | resultado_validacion | JSONB | Resultado de validación |
| **RegistroLegacy** | importacion_registros | datos_legacy | JSONB | Datos legacy originales |
| **RegistroTransformado** | importacion_registros | datos_transformados | JSONB | Datos transformados |
| **DuplicadoDetectado** | importacion_registros | duplicado_detectado | JSONB | Duplicado detectado |
| **ResolucionDuplicado** | importacion_registros | resolucion_duplicado | JSONB | Resolución de duplicado |
| **JobImportacion** | jobs_reintento | (varias columnas) | — | Job de reintento |
| **CheckpointImportacion** | checkpoints_importacion | estado | JSONB | Estado del checkpoint |
| **FirmaHibrida** | importacion_logs, importacion_reportes, audit_entries | firma_pqc | JSONB | Ed25519 + ML-DSA-65 + timestamp + LTV |
| **DatosCifrados** | archivos_legacy, transformaciones_custom | datos_cifrados | JSONB | Datos cifrados con AES-256-GCM |

---

## 4. Modelo Físico de Datos (PostgreSQL)

### 4.1. Enumeraciones Personalizadas

```sql
-- Schema creation
CREATE SCHEMA IF NOT EXISTS uma;

-- Enumeraciones existentes (reutilizadas de UCs anteriores)
CREATE TYPE uma.sexo_enum AS ENUM ('Macho', 'Hembra', 'Capon');
CREATE TYPE uma.estado_vital_enum AS ENUM ('NN', 'Activo', 'En_Rescate', 'En_Rehabilitacion', 'Adoptado', 'Retirado', 'Fallecido', 'NoRegularizado');
CREATE TYPE uma.tipo_identificador_enum AS ENUM ('Microchip', 'UELN', 'RegistroSENASA', 'RegistroFEI', 'RegistroStudBook', 'NombreRegistrado', 'Tattoo', 'Otro');

-- NUEVAS enumeraciones para UC07
CREATE TYPE uma.formato_archivo_enum AS ENUM (
    'CSV',
    'Excel',
    'JSON',
    'XML',
    'Legacy'
);

CREATE TYPE uma.estado_importacion_enum AS ENUM (
    'Iniciada',
    'EnProgreso',
    'Pausada',
    'Completada',
    'Fallida',
    'Cancelada',
    'Rollback'
);

CREATE TYPE uma.estado_batch_enum AS ENUM (
    'Pendiente',
    'Procesando',
    'Completado',
    'Fallido'
);

CREATE TYPE uma.estado_registro_enum AS ENUM (
    'Pendiente',
    'Validado',
    'Transformado',
    'Duplicado',
    'Importado',
    'Error',
    'Omitido'
);

CREATE TYPE uma.tipo_error_enum AS ENUM (
    'Formato',
    'Validacion',
    'Transformacion',
    'Duplicado',
    'Persistencia',
    'Integridad'
);

CREATE TYPE uma.modo_importacion_enum AS ENUM (
    'Completo',
    'Incremental',
    'DryRun'
);

CREATE TYPE uma.prioridad_error_enum AS ENUM (
    'Critico',
    'Alto',
    'Medio',
    'Bajo'
);

CREATE TYPE uma.estado_job_enum AS ENUM (
    'Pendiente',
    'Ejecutando',
    'Completado',
    'Fallido',
    'Cancelado'
);
```

### 4.2. Tabla Principal: `uma.importaciones` (CRUD Completo)

```sql
-- Tabla principal de importaciones
CREATE TABLE uma.importaciones (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    archivo_id UUID NOT NULL REFERENCES uma.archivos_legacy(id) ON DELETE CASCADE,
    mapeo_id UUID NOT NULL REFERENCES uma.mapeo_campos(id),
    transformacion_id UUID REFERENCES uma.transformaciones_custom(id),
    configuracion JSONB NOT NULL,
    estado uma.estado_importacion_enum NOT NULL DEFAULT 'Iniciada',
    tenant_id UUID NOT NULL,
    version INTEGER NOT NULL DEFAULT 1,
    activo BOOLEAN NOT NULL DEFAULT TRUE,
    deleted_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de importación
    CONSTRAINT chk_importaciones_configuracion CHECK (
        jsonb_typeof(configuracion) = 'object' AND
        configuracion ? 'modo' AND
        configuracion ? 'tamañoLote' AND
        configuracion ? 'detectarDuplicados' AND
        configuracion ? 'asignarIDs'
    ),
    CONSTRAINT chk_importaciones_configuracion_modo CHECK (
        configuracion->>'modo' IN ('Completo', 'Incremental', 'DryRun')
    ),
    CONSTRAINT chk_importaciones_configuracion_tamaño CHECK (
        (configuracion->>'tamañoLote')::INTEGER > 0 AND
        (configuracion->>'tamañoLote')::INTEGER <= 10000
    ),
    
    -- Constraints de soft delete
    CONSTRAINT chk_importaciones_soft_delete CHECK (
        (deleted_at IS NULL AND activo = TRUE) OR
        (deleted_at IS NOT NULL AND activo = FALSE)
    ),
    
    -- Constraints de tenant
    CONSTRAINT chk_importaciones_tenant CHECK (
        tenant_id IS NOT NULL
    )
);

-- Índices críticos para UC07
CREATE INDEX idx_importaciones_archivo ON uma.importaciones(archivo_id);
CREATE INDEX idx_importaciones_mapeo ON uma.importaciones(mapeo_id);
CREATE INDEX idx_importaciones_transformacion ON uma.importaciones(transformacion_id) WHERE transformacion_id IS NOT NULL;
CREATE INDEX idx_importaciones_estado ON uma.importaciones(estado);
CREATE INDEX idx_importaciones_tenant ON uma.importaciones(tenant_id);
CREATE INDEX idx_importaciones_fecha ON uma.importaciones(created_at DESC);
CREATE INDEX idx_importaciones_activas ON uma.importaciones(estado) WHERE deleted_at IS NULL AND activo = TRUE AND estado IN ('Iniciada', 'EnProgreso', 'Pausada');
CREATE INDEX idx_importaciones_completadas ON uma.importaciones(estado) WHERE deleted_at IS NULL AND estado = 'Completada';
CREATE INDEX idx_importaciones_configuracion ON uma.importaciones USING GIN (configuracion);

-- Trigger para updated_at
CREATE OR REPLACE FUNCTION uma.update_importaciones_updated_at()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER importaciones_updated_at
    BEFORE UPDATE ON uma.importaciones
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_importaciones_updated_at();

-- Trigger para validar transiciones de estado
CREATE OR REPLACE FUNCTION uma.validar_transicion_estado_importacion()
RETURNS TRIGGER AS $$
BEGIN
    -- Transiciones válidas según máquina de estados
    IF OLD.estado = 'Iniciada' AND NEW.estado NOT IN ('EnProgreso', 'Fallida', 'Cancelada') THEN
        RAISE EXCEPTION 'Transición inválida: Iniciada → %', NEW.estado;
    END IF;
    
    IF OLD.estado = 'EnProgreso' AND NEW.estado NOT IN ('Pausada', 'Completada', 'Fallida', 'Cancelada', 'Rollback') THEN
        RAISE EXCEPTION 'Transición inválida: EnProgreso → %', NEW.estado;
    END IF;
    
    IF OLD.estado = 'Pausada' AND NEW.estado NOT IN ('EnProgreso', 'Cancelada', 'Fallida') THEN
        RAISE EXCEPTION 'Transición inválida: Pausada → %', NEW.estado;
    END IF;
    
    IF OLD.estado = 'Rollback' AND NEW.estado NOT IN ('Fallida', 'Iniciada') THEN
        RAISE EXCEPTION 'Transición inválida: Rollback → %', NEW.estado;
    END IF;
    
    IF OLD.estado IN ('Completada', 'Fallida', 'Cancelada') THEN
        RAISE EXCEPTION 'No se permite transición desde estado %', OLD.estado;
    END IF;
    
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER importaciones_validar_transicion_estado
    BEFORE UPDATE OF estado ON uma.importaciones
    FOR EACH ROW
    WHEN (OLD.estado IS DISTINCT FROM NEW.estado)
    EXECUTE FUNCTION uma.validar_transicion_estado_importacion();

-- Trigger para optimistic locking
CREATE OR REPLACE FUNCTION uma.validar_optimistic_locking_importaciones()
RETURNS TRIGGER AS $$
BEGIN
    IF NEW.version <= OLD.version THEN
        RAISE EXCEPTION 'Optimistic locking conflict: expected version > %, got %', OLD.version, NEW.version;
    END IF;
    
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER importaciones_optimistic_locking
    BEFORE UPDATE ON uma.importaciones
    FOR EACH ROW
    WHEN (OLD.version IS DISTINCT FROM NEW.version)
    EXECUTE FUNCTION uma.validar_optimistic_locking_importaciones();

-- RLS
ALTER TABLE uma.importaciones ENABLE ROW LEVEL SECURITY;
CREATE POLICY importaciones_tenant_isolation ON uma.importaciones
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT, UPDATE ON uma.importaciones TO uma_app_role;
REVOKE DELETE ON uma.importaciones FROM uma_app_role; -- Solo soft delete
```

### 4.3. Tabla Nueva: `uma.importacion_batches`

```sql
-- Tabla de lotes de procesamiento
CREATE TABLE uma.importacion_batches (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    importacion_id UUID NOT NULL REFERENCES uma.importaciones(id) ON DELETE CASCADE,
    numero_lote INTEGER NOT NULL,
    tamaño_lote INTEGER NOT NULL,
    estado uma.estado_batch_enum NOT NULL DEFAULT 'Pendiente',
    checkpoint_id UUID REFERENCES uma.checkpoints_importacion(id),
    fecha_inicio TIMESTAMPTZ,
    fecha_fin TIMESTAMPTZ,
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de batch
    CONSTRAINT chk_batches_numero CHECK (numero_lote > 0),
    CONSTRAINT chk_batches_tamaño CHECK (tamaño_lote > 0 AND tamaño_lote <= 10000),
    CONSTRAINT chk_batches_fechas CHECK (
        fecha_fin IS NULL OR fecha_fin >= fecha_inicio
    ),
    CONSTRAINT chk_batches_checkpoint_si_procesando CHECK (
        estado != 'Procesando' OR checkpoint_id IS NOT NULL
    ),
    CONSTRAINT chk_batches_fecha_fin_si_completado CHECK (
        estado != 'Completado' OR fecha_fin IS NOT NULL
    ),
    
    -- Unicidad
    CONSTRAINT uk_batches_importacion_numero UNIQUE (importacion_id, numero_lote)
);

-- Índices
CREATE INDEX idx_batches_importacion ON uma.importacion_batches(importacion_id);
CREATE INDEX idx_batches_estado ON uma.importacion_batches(estado);
CREATE INDEX idx_batches_tenant ON uma.importacion_batches(tenant_id);
CREATE INDEX idx_batches_pendientes ON uma.importacion_batches(fecha_inicio) WHERE estado IN ('Pendiente', 'Procesando');

-- Trigger para updated_at
CREATE TRIGGER batches_updated_at
    BEFORE UPDATE ON uma.importacion_batches
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_importaciones_updated_at();

-- Trigger para validar transiciones de estado
CREATE OR REPLACE FUNCTION uma.validar_transicion_estado_batch()
RETURNS TRIGGER AS $$
BEGIN
    IF OLD.estado = 'Pendiente' AND NEW.estado NOT IN ('Procesando', 'Fallido') THEN
        RAISE EXCEPTION 'Transición inválida: Pendiente → %', NEW.estado;
    END IF;
    
    IF OLD.estado = 'Procesando' AND NEW.estado NOT IN ('Completado', 'Fallido') THEN
        RAISE EXCEPTION 'Transición inválida: Procesando → %', NEW.estado;
    END IF;
    
    IF OLD.estado IN ('Completado', 'Fallido') THEN
        RAISE EXCEPTION 'No se permite transición desde estado %', OLD.estado;
    END IF;
    
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER batches_validar_transicion_estado
    BEFORE UPDATE OF estado ON uma.importacion_batches
    FOR EACH ROW
    WHEN (OLD.estado IS DISTINCT FROM NEW.estado)
    EXECUTE FUNCTION uma.validar_transicion_estado_batch();

-- RLS
ALTER TABLE uma.importacion_batches ENABLE ROW LEVEL SECURITY;
CREATE POLICY batches_tenant_isolation ON uma.importacion_batches
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT, UPDATE ON uma.importacion_batches TO uma_app_role;
REVOKE DELETE ON uma.importacion_batches FROM uma_app_role;
```

### 4.4. Tabla Nueva: `uma.importacion_registros`

```sql
-- Tabla de registros individuales procesados
CREATE TABLE uma.importacion_registros (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    importacion_id UUID NOT NULL REFERENCES uma.importaciones(id) ON DELETE CASCADE,
    batch_id UUID NOT NULL REFERENCES uma.importacion_batches(id) ON DELETE CASCADE,
    numero_registro INTEGER NOT NULL,
    datos_legacy JSONB NOT NULL,
    datos_transformados JSONB,
    resultado_validacion JSONB,
    estado uma.estado_registro_enum NOT NULL DEFAULT 'Pendiente',
    duplicado_detectado JSONB,
    resolucion_duplicado JSONB,
    equino_importado_id UUID REFERENCES uma.equinos_importados(id),
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de registro
    CONSTRAINT chk_registros_numero CHECK (numero_registro > 0),
    CONSTRAINT chk_registros_datos_legacy CHECK (
        jsonb_typeof(datos_legacy) = 'object' AND
        datos_legacy ? 'datosOriginales' AND
        datos_legacy ? 'formato' AND
        datos_legacy ? 'numeroLinea'
    ),
    CONSTRAINT chk_registros_datos_transformados CHECK (
        estado NOT IN ('Transformado', 'Duplicado', 'Importado') OR datos_transformados IS NOT NULL
    ),
    CONSTRAINT chk_registros_validacion CHECK (
        estado NOT IN ('Validado', 'Transformado', 'Duplicado', 'Importado') OR resultado_validacion IS NOT NULL
    ),
    CONSTRAINT chk_registros_duplicado CHECK (
        estado != 'Duplicado' OR duplicado_detectado IS NOT NULL
    ),
    CONSTRAINT chk_registros_resolucion CHECK (
        duplicado_detectado IS NULL OR resolucion_duplicado IS NOT NULL
    ),
    CONSTRAINT chk_registros_equino CHECK (
        estado != 'Importado' OR equino_importado_id IS NOT NULL
    ),
    
    -- Unicidad
    CONSTRAINT uk_registros_importacion_numero UNIQUE (importacion_id, numero_registro)
);

-- Índices
CREATE INDEX idx_registros_importacion ON uma.importacion_registros(importacion_id);
CREATE INDEX idx_registros_batch ON uma.importacion_registros(batch_id);
CREATE INDEX idx_registros_estado ON uma.importacion_registros(estado);
CREATE INDEX idx_registros_tenant ON uma.importacion_registros(tenant_id);
CREATE INDEX idx_registros_datos_legacy ON uma.importacion_registros USING GIN (datos_legacy);
CREATE INDEX idx_registros_datos_transformados ON uma.importacion_registros USING GIN (datos_transformados) WHERE datos_transformados IS NOT NULL;
CREATE INDEX idx_registros_duplicados ON uma.importacion_registros USING GIN (duplicado_detectado) WHERE duplicado_detectado IS NOT NULL;
CREATE INDEX idx_registros_pendientes ON uma.importacion_registros(numero_registro) WHERE estado IN ('Pendiente', 'Validado');

-- Trigger para updated_at
CREATE TRIGGER registros_updated_at
    BEFORE UPDATE ON uma.importacion_registros
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_importaciones_updated_at();

-- Trigger para validar transiciones de estado
CREATE OR REPLACE FUNCTION uma.validar_transicion_estado_registro()
RETURNS TRIGGER AS $$
BEGIN
    IF OLD.estado = 'Pendiente' AND NEW.estado NOT IN ('Validado', 'Error', 'Omitido') THEN
        RAISE EXCEPTION 'Transición inválida: Pendiente → %', NEW.estado;
    END IF;
    
    IF OLD.estado = 'Validado' AND NEW.estado NOT IN ('Transformado', 'Error', 'Omitido') THEN
        RAISE EXCEPTION 'Transición inválida: Validado → %', NEW.estado;
    END IF;
    
    IF OLD.estado = 'Transformado' AND NEW.estado NOT IN ('Duplicado', 'Importado', 'Error', 'Omitido') THEN
        RAISE EXCEPTION 'Transición inválida: Transformado → %', NEW.estado;
    END IF;
    
    IF OLD.estado = 'Duplicado' AND NEW.estado NOT IN ('Importado', 'Error', 'Omitido') THEN
        RAISE EXCEPTION 'Transición inválida: Duplicado → %', NEW.estado;
    END IF;
    
    IF OLD.estado IN ('Importado', 'Error', 'Omitido') THEN
        RAISE EXCEPTION 'No se permite transición desde estado %', OLD.estado;
    END IF;
    
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER registros_validar_transicion_estado
    BEFORE UPDATE OF estado ON uma.importacion_registros
    FOR EACH ROW
    WHEN (OLD.estado IS DISTINCT FROM NEW.estado)
    EXECUTE FUNCTION uma.validar_transicion_estado_registro();

-- RLS
ALTER TABLE uma.importacion_registros ENABLE ROW LEVEL SECURITY;
CREATE POLICY registros_tenant_isolation ON uma.importacion_registros
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT, UPDATE ON uma.importacion_registros TO uma_app_role;
REVOKE DELETE ON uma.importacion_registros FROM uma_app_role;
```

### 4.5. Tabla Nueva: `uma.importacion_errores`

```sql
-- Tabla de errores detectados
CREATE TABLE uma.importacion_errores (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    importacion_id UUID NOT NULL REFERENCES uma.importaciones(id) ON DELETE CASCADE,
    registro_id UUID REFERENCES uma.importacion_registros(id),
    batch_id UUID REFERENCES uma.importacion_batches(id),
    tipo_error uma.tipo_error_enum NOT NULL,
    prioridad uma.prioridad_error_enum NOT NULL,
    mensaje TEXT NOT NULL,
    detalles JSONB NOT NULL,
    resuelto BOOLEAN NOT NULL DEFAULT FALSE,
    fecha_resolucion TIMESTAMPTZ,
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de error
    CONSTRAINT chk_errores_mensaje CHECK (LENGTH(TRIM(mensaje)) > 0),
    CONSTRAINT chk_errores_fecha_resolucion CHECK (
        fecha_resolucion IS NULL OR fecha_resolucion >= created_at
    ),
    CONSTRAINT chk_errores_resuelto CHECK (
        resuelto = FALSE OR fecha_resolucion IS NOT NULL
    ),
    CONSTRAINT chk_errores_detalles CHECK (
        jsonb_typeof(detalles) = 'object'
    )
);

-- Índices
CREATE INDEX idx_errores_importacion ON uma.importacion_errores(importacion_id);
CREATE INDEX idx_errores_registro ON uma.importacion_errores(registro_id) WHERE registro_id IS NOT NULL;
CREATE INDEX idx_errores_batch ON uma.importacion_errores(batch_id) WHERE batch_id IS NOT NULL;
CREATE INDEX idx_errores_tipo ON uma.importacion_errores(tipo_error);
CREATE INDEX idx_errores_prioridad ON uma.importacion_errores(prioridad);
CREATE INDEX idx_errores_resuelto ON uma.importacion_errores(resuelto) WHERE resuelto = FALSE;
CREATE INDEX idx_errores_tenant ON uma.importacion_errores(tenant_id);
CREATE INDEX idx_errores_detalles ON uma.importacion_errores USING GIN (detalles);

-- RLS
ALTER TABLE uma.importacion_errores ENABLE ROW LEVEL SECURITY;
CREATE POLICY errores_tenant_isolation ON uma.importacion_errores
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT, UPDATE ON uma.importacion_errores TO uma_app_role;
REVOKE DELETE ON uma.importacion_errores FROM uma_app_role;
```

### 4.6. Tabla Nueva: `uma.importacion_logs` (Append-Only)

```sql
-- Tabla de logs de importación (append-only)
CREATE TABLE uma.importacion_logs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    importacion_id UUID NOT NULL REFERENCES uma.importaciones(id) ON DELETE CASCADE,
    actor_did VARCHAR(255) NOT NULL,
    accion VARCHAR(255) NOT NULL,
    recurso VARCHAR(255) NOT NULL,
    fecha TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    firma_pqc JSONB NOT NULL,
    ltv_archive_ref VARCHAR(255) NOT NULL,
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de log
    CONSTRAINT chk_logs_fecha CHECK (fecha <= NOW()),
    CONSTRAINT chk_logs_actor_did CHECK (actor_did ~ '^did:hayate:'),
    CONSTRAINT chk_logs_firma CHECK (
        firma_pqc ? 'clasica' AND 
        firma_pqc ? 'pqc' AND 
        firma_pqc ? 'timestamp' AND 
        firma_pqc ? 'ltvArchiveRef'
    ),
    CONSTRAINT chk_logs_accion_valida CHECK (
        accion IN (
            'ImportacionIniciada',
            'ImportacionCompletada',
            'ImportacionFallida',
            'ImportacionPausada',
            'ImportacionReanudada',
            'ImportacionCancelada',
            'ImportacionRollback',
            'ArchivoValidado',
            'MapeoConfigurado',
            'DatosParseados',
            'DatosTransformados',
            'DatosValidados',
            'DuplicadoDetectado',
            'DuplicadoResuelto',
            'IdentificadorAsignado',
            'LoteProcesado',
            'CheckpointGuardado',
            'ProgresoActualizado',
            'ReporteGenerado',
            'NotificacionSENASAEnviada',
            'NotificacionStudBookEnviada',
            'FallbackActivado',
            'ErrorDetectado',
            'RollbackEjecutado',
            'DryRunCompletado',
            'ScriptValidado'
        )
    )
);

-- Índices
CREATE INDEX idx_logs_importacion ON uma.importacion_logs(importacion_id);
CREATE INDEX idx_logs_actor ON uma.importacion_logs(actor_did);
CREATE INDEX idx_logs_fecha ON uma.importacion_logs(fecha DESC);
CREATE INDEX idx_logs_recurso ON uma.importacion_logs(recurso);
CREATE INDEX idx_logs_accion ON uma.importacion_logs(accion);
CREATE INDEX idx_logs_tenant ON uma.importacion_logs(tenant_id);
CREATE INDEX idx_logs_firma ON uma.importacion_logs USING GIN (firma_pqc);

-- Particionamiento por fecha (mensual)
CREATE TABLE uma.importacion_logs_y2026m01 PARTITION OF uma.importacion_logs
    FOR VALUES FROM ('2026-01-01') TO ('2026-02-01');
CREATE TABLE uma.importacion_logs_y2026m02 PARTITION OF uma.importacion_logs
    FOR VALUES FROM ('2026-02-01') TO ('2026-03-01');
-- ... etc.

-- Triggers para prevenir modificaciones (append-only)
CREATE TRIGGER importacion_logs_no_update
    BEFORE UPDATE ON uma.importacion_logs
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_consentimientos_update();

CREATE TRIGGER importacion_logs_no_delete
    BEFORE DELETE ON uma.importacion_logs
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_consentimientos_update();

-- RLS
ALTER TABLE uma.importacion_logs ENABLE ROW LEVEL SECURITY;
CREATE POLICY logs_tenant_isolation ON uma.importacion_logs
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants (append-only)
REVOKE UPDATE, DELETE ON uma.importacion_logs FROM PUBLIC;
GRANT INSERT, SELECT ON uma.importacion_logs TO uma_app_role;
GRANT SELECT ON uma.importacion_logs TO uma_audit_role;
```

### 4.7. Tabla Nueva: `uma.importacion_reportes`

```sql
-- Tabla de reportes estadísticos
CREATE TABLE uma.importacion_reportes (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    importacion_id UUID NOT NULL REFERENCES uma.importaciones(id) ON DELETE CASCADE,
    tipo VARCHAR(100) NOT NULL,
    fecha_generacion TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    contenido JSONB NOT NULL,
    firma_pqc JSONB,
    ltv_archive_ref VARCHAR(255),
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de reporte
    CONSTRAINT chk_reportes_fecha CHECK (fecha_generacion <= NOW()),
    CONSTRAINT chk_reportes_contenido CHECK (
        jsonb_typeof(contenido) = 'object' AND
        jsonb_array_length(jsonb_object_keys(contenido)) > 0
    ),
    CONSTRAINT chk_reportes_firma CHECK (
        firma_pqc IS NULL OR (
            firma_pqc ? 'clasica' AND 
            firma_pqc ? 'pqc' AND 
            firma_pqc ? 'timestamp' AND 
            firma_pqc ? 'ltvArchiveRef'
        )
    ),
    CONSTRAINT chk_reportes_ltv CHECK (
        firma_pqc IS NULL OR ltv_archive_ref IS NOT NULL
    ),
    CONSTRAINT chk_reportes_tipo_valido CHECK (
        tipo IN (
            'Estadísticas de Importación',
            'Simulación de Importación',
            'Reporte de Errores',
            'Reporte de Duplicados',
            'Reporte de Fallbacks'
        )
    )
);

-- Índices
CREATE INDEX idx_reportes_importacion ON uma.importacion_reportes(importacion_id);
CREATE INDEX idx_reportes_tipo ON uma.importacion_reportes(tipo);
CREATE INDEX idx_reportes_fecha ON uma.importacion_reportes(fecha_generacion DESC);
CREATE INDEX idx_reportes_tenant ON uma.importacion_reportes(tenant_id);
CREATE INDEX idx_reportes_contenido ON uma.importacion_reportes USING GIN (contenido);
CREATE INDEX idx_reportes_firma ON uma.importacion_reportes USING GIN (firma_pqc) WHERE firma_pqc IS NOT NULL;

-- RLS
ALTER TABLE uma.importacion_reportes ENABLE ROW LEVEL SECURITY;
CREATE POLICY reportes_tenant_isolation ON uma.importacion_reportes
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT ON uma.importacion_reportes TO uma_app_role;
REVOKE UPDATE, DELETE ON uma.importacion_reportes FROM uma_app_role;
```

### 4.8. Tabla Nueva: `uma.mapeo_campos`

```sql
-- Tabla de mapeos de campos
CREATE TABLE uma.mapeo_campos (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    nombre VARCHAR(100) NOT NULL,
    descripcion TEXT NOT NULL,
    formato_origen uma.formato_archivo_enum NOT NULL,
    mapeos JSONB NOT NULL,
    validaciones JSONB NOT NULL,
    activo BOOLEAN NOT NULL DEFAULT TRUE,
    tenant_id UUID NOT NULL,
    version INTEGER NOT NULL DEFAULT 1,
    deleted_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de mapeo
    CONSTRAINT chk_mapeo_nombre CHECK (LENGTH(TRIM(nombre)) > 0 AND LENGTH(TRIM(nombre)) <= 100),
    CONSTRAINT chk_mapeo_descripcion CHECK (LENGTH(TRIM(descripcion)) > 0),
    CONSTRAINT chk_mapeo_mapeos CHECK (
        jsonb_typeof(mapeos) = 'object' AND
        jsonb_array_length(jsonb_object_keys(mapeos)) > 0
    ),
    CONSTRAINT chk_mapeo_validaciones CHECK (
        jsonb_typeof(validaciones) = 'object'
    ),
    
    -- Constraints de soft delete
    CONSTRAINT chk_mapeo_soft_delete CHECK (
        (deleted_at IS NULL AND activo = TRUE) OR
        (deleted_at IS NOT NULL AND activo = FALSE)
    ),
    
    -- Unicidad
    CONSTRAINT uk_mapeo_nombre_tenant UNIQUE (nombre, tenant_id)
);

-- Índices
CREATE INDEX idx_mapeo_formato ON uma.mapeo_campos(formato_origen);
CREATE INDEX idx_mapeo_activo ON uma.mapeo_campos(activo) WHERE activo = TRUE;
CREATE INDEX idx_mapeo_tenant ON uma.mapeo_campos(tenant_id);
CREATE INDEX idx_mapeo_mapeos ON uma.mapeo_campos USING GIN (mapeos);
CREATE INDEX idx_mapeo_validaciones ON uma.mapeo_campos USING GIN (validaciones);

-- Trigger para updated_at
CREATE TRIGGER mapeo_updated_at
    BEFORE UPDATE ON uma.mapeo_campos
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_importaciones_updated_at();

-- Trigger para optimistic locking
CREATE TRIGGER mapeo_optimistic_locking
    BEFORE UPDATE ON uma.mapeo_campos
    FOR EACH ROW
    WHEN (OLD.version IS DISTINCT FROM NEW.version)
    EXECUTE FUNCTION uma.validar_optimistic_locking_importaciones();

-- RLS
ALTER TABLE uma.mapeo_campos ENABLE ROW LEVEL SECURITY;
CREATE POLICY mapeo_tenant_isolation ON uma.mapeo_campos
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT, UPDATE ON uma.mapeo_campos TO uma_app_role;
REVOKE DELETE ON uma.mapeo_campos FROM uma_app_role; -- Solo soft delete
```

### 4.9. Tabla Nueva: `uma.transformaciones_custom`

```sql
-- Tabla de transformaciones custom con scripts
CREATE TABLE uma.transformaciones_custom (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    nombre VARCHAR(100) NOT NULL,
    descripcion TEXT NOT NULL,
    script TEXT NOT NULL,
    lenguaje VARCHAR(50) NOT NULL,
    sandbox_config JSONB NOT NULL,
    validado BOOLEAN NOT NULL DEFAULT FALSE,
    fecha_validacion TIMESTAMPTZ,
    tenant_id UUID NOT NULL,
    version INTEGER NOT NULL DEFAULT 1,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de transformación
    CONSTRAINT chk_transformacion_nombre CHECK (LENGTH(TRIM(nombre)) > 0 AND LENGTH(TRIM(nombre)) <= 100),
    CONSTRAINT chk_transformacion_script CHECK (LENGTH(TRIM(script)) > 0),
    CONSTRAINT chk_transformacion_lenguaje CHECK (lenguaje IN ('JavaScript', 'Python')),
    CONSTRAINT chk_transformacion_sandbox CHECK (
        jsonb_typeof(sandbox_config) = 'object' AND
        sandbox_config ? 'memoryLimit' AND
        sandbox_config ? 'timeoutMs' AND
        sandbox_config ? 'allowedModules'
    ),
    CONSTRAINT chk_transformacion_fecha CHECK (
        fecha_validacion IS NULL OR fecha_validacion <= NOW()
    ),
    CONSTRAINT chk_transformacion_validado CHECK (
        validado = FALSE OR fecha_validacion IS NOT NULL
    ),
    
    -- Unicidad
    CONSTRAINT uk_transformacion_nombre_tenant UNIQUE (nombre, tenant_id)
);

-- Índices
CREATE INDEX idx_transformacion_lenguaje ON uma.transformaciones_custom(lenguaje);
CREATE INDEX idx_transformacion_validado ON uma.transformaciones_custom(validado) WHERE validado = TRUE;
CREATE INDEX idx_transformacion_tenant ON uma.transformaciones_custom(tenant_id);
CREATE INDEX idx_transformacion_sandbox ON uma.transformaciones_custom USING GIN (sandbox_config);

-- Trigger para updated_at
CREATE TRIGGER transformacion_updated_at
    BEFORE UPDATE ON uma.transformaciones_custom
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_importaciones_updated_at();

-- Trigger para cifrado automático de scripts
CREATE OR REPLACE FUNCTION uma.cifrar_scripts_custom()
RETURNS TRIGGER AS $$
BEGIN
    -- Cifrar script con AES-256-GCM
    NEW.script = pgp_sym_encrypt(NEW.script, current_setting('app.script_encryption_key'));
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER transformaciones_cifrar_scripts
    BEFORE INSERT OR UPDATE OF script ON uma.transformaciones_custom
    FOR EACH ROW
    EXECUTE FUNCTION uma.cifrar_scripts_custom();

-- RLS
ALTER TABLE uma.transformaciones_custom ENABLE ROW LEVEL SECURITY;
CREATE POLICY transformacion_tenant_isolation ON uma.transformaciones_custom
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants (acceso restringido)
REVOKE UPDATE, DELETE ON uma.transformaciones_custom FROM PUBLIC;
GRANT INSERT, SELECT ON uma.transformaciones_custom TO uma_app_role;
GRANT SELECT ON uma.transformaciones_custom TO uma_security_role;
```

### 4.10. Tabla Nueva: `uma.equinos_importados`

```sql
-- Tabla de equinos importados
CREATE TABLE uma.equinos_importados (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    importacion_id UUID NOT NULL REFERENCES uma.importaciones(id) ON DELETE CASCADE,
    registro_id UUID NOT NULL REFERENCES uma.importacion_registros(id) ON DELETE CASCADE,
    equino_id UUID NOT NULL REFERENCES uma.equinos(id),
    datos_legacy JSONB NOT NULL,
    datos_transformados JSONB NOT NULL,
    identificadores_asignados JSONB NOT NULL,
    regularizacion_pendiente BOOLEAN NOT NULL DEFAULT TRUE,
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de equino importado
    CONSTRAINT chk_equinos_importados_datos_legacy CHECK (
        jsonb_typeof(datos_legacy) = 'object' AND
        jsonb_array_length(jsonb_object_keys(datos_legacy)) > 0
    ),
    CONSTRAINT chk_equinos_importados_datos_transformados CHECK (
        jsonb_typeof(datos_transformados) = 'object' AND
        jsonb_array_length(jsonb_object_keys(datos_transformados)) > 0
    ),
    CONSTRAINT chk_equinos_importados_ids CHECK (
        jsonb_typeof(identificadores_asignados) = 'object' AND
        identificadores_asignados ? 'ueln' AND
        identificadores_asignados ? 'did' AND
        identificadores_asignados ? 'codigoCaso'
    ),
    
    -- Unicidad
    CONSTRAINT uk_equinos_importados_equino UNIQUE (equino_id),
    CONSTRAINT uk_equinos_importados_registro UNIQUE (registro_id)
);

-- Índices
CREATE INDEX idx_equinos_importados_importacion ON uma.equinos_importados(importacion_id);
CREATE INDEX idx_equinos_importados_registro ON uma.equinos_importados(registro_id);
CREATE INDEX idx_equinos_importados_equino ON uma.equinos_importados(equino_id);
CREATE INDEX idx_equinos_importados_regularizacion ON uma.equinos_importados(regularizacion_pendiente) WHERE regularizacion_pendiente = TRUE;
CREATE INDEX idx_equinos_importados_tenant ON uma.equinos_importados(tenant_id);
CREATE INDEX idx_equinos_importados_datos_legacy ON uma.equinos_importados USING GIN (datos_legacy);
CREATE INDEX idx_equinos_importados_datos_transformados ON uma.equinos_importados USING GIN (datos_transformados);
CREATE INDEX idx_equinos_importados_ids ON uma.equinos_importados USING GIN (identificadores_asignados);

-- RLS
ALTER TABLE uma.equinos_importados ENABLE ROW LEVEL SECURITY;
CREATE POLICY equinos_importados_tenant_isolation ON uma.equinos_importados
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT, UPDATE ON uma.equinos_importados TO uma_app_role;
REVOKE DELETE ON uma.equinos_importados FROM uma_app_role;
```

### 4.11. Tabla Nueva: `uma.archivos_legacy` (Cifrado Automático)

```sql
-- Tabla de archivos legacy con cifrado automático
CREATE TABLE uma.archivos_legacy (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    nombre VARCHAR(255) NOT NULL,
    formato uma.formato_archivo_enum NOT NULL,
    tamaño BIGINT NOT NULL,
    checksum VARCHAR(64) NOT NULL,
    fecha_subida TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    datos_cifrados JSONB NOT NULL,
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de archivo
    CONSTRAINT chk_archivos_nombre CHECK (LENGTH(TRIM(nombre)) > 0 AND LENGTH(TRIM(nombre)) <= 255),
    CONSTRAINT chk_archivos_tamaño CHECK (tamaño > 0 AND tamaño <= 10737418240), -- 10GB
    CONSTRAINT chk_archivos_checksum CHECK (LENGTH(checksum) = 64),
    CONSTRAINT chk_archivos_fecha CHECK (fecha_subida <= NOW()),
    CONSTRAINT chk_archivos_datos_cifrados CHECK (
        datos_cifrados ? 'encrypted' AND (datos_cifrados->>'encrypted')::BOOLEAN = TRUE
    ),
    
    -- Unicidad
    CONSTRAINT uk_archivos_checksum_tenant UNIQUE (checksum, tenant_id)
);

-- Índices
CREATE INDEX idx_archivos_formato ON uma.archivos_legacy(formato);
CREATE INDEX idx_archivos_tenant ON uma.archivos_legacy(tenant_id);
CREATE INDEX idx_archivos_fecha ON uma.archivos_legacy(fecha_subida DESC);
CREATE INDEX idx_archivos_checksum ON uma.archivos_legacy(checksum);

-- Trigger para cifrado automático de datos legacy
CREATE OR REPLACE FUNCTION uma.cifrar_datos_legacy()
RETURNS TRIGGER AS $$
BEGIN
    -- Cifrar datos legacy con AES-256-GCM
    NEW.datos_cifrados = jsonb_build_object(
        'encrypted', TRUE,
        'algorithm', 'AES-256-GCM',
        'data', pgp_sym_encrypt(NEW.datos_cifrados->>'data', current_setting('app.legacy_encryption_key')),
        'iv', encode(gen_random_bytes(12), 'hex'),
        'timestamp', NOW()
    );
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER archivos_cifrar_datos
    BEFORE INSERT OR UPDATE OF datos_cifrados ON uma.archivos_legacy
    FOR EACH ROW
    EXECUTE FUNCTION uma.cifrar_datos_legacy();

-- RLS
ALTER TABLE uma.archivos_legacy ENABLE ROW LEVEL SECURITY;
CREATE POLICY archivos_tenant_isolation ON uma.archivos_legacy
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants (acceso restringido)
REVOKE UPDATE, DELETE ON uma.archivos_legacy FROM PUBLIC;
GRANT INSERT, SELECT ON uma.archivos_legacy TO uma_app_role;
```

### 4.12. Tabla Nueva: `uma.checkpoints_importacion`

```sql
-- Tabla de checkpoints para recovery
CREATE TABLE uma.checkpoints_importacion (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    batch_id UUID NOT NULL REFERENCES uma.importacion_batches(id) ON DELETE CASCADE,
    ultimo_registro_procesado INTEGER NOT NULL,
    estado JSONB NOT NULL,
    fecha_creacion TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    tenant_id UUID NOT NULL,
    
    -- Constraints de checkpoint
    CONSTRAINT chk_checkpoints_ultimo_registro CHECK (ultimo_registro_procesado >= 0),
    CONSTRAINT chk_checkpoints_estado CHECK (
        jsonb_typeof(estado) = 'object' AND
        estado ? 'batchId' AND
        estado ? 'procesados' AND
        estado ? 'exitosos' AND
        estado ? 'fallidos'
    ),
    CONSTRAINT chk_checkpoints_fecha CHECK (fecha_creacion <= NOW())
);

-- Índices
CREATE INDEX idx_checkpoints_batch ON uma.checkpoints_importacion(batch_id);
CREATE INDEX idx_checkpoints_tenant ON uma.checkpoints_importacion(tenant_id);
CREATE INDEX idx_checkpoints_fecha ON uma.checkpoints_importacion(fecha_creacion DESC);
CREATE INDEX idx_checkpoints_estado ON uma.checkpoints_importacion USING GIN (estado);

-- Trigger para prevenir modificaciones (append-only)
CREATE TRIGGER checkpoints_no_update
    BEFORE UPDATE ON uma.checkpoints_importacion
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_consentimientos_update();

CREATE TRIGGER checkpoints_no_delete
    BEFORE DELETE ON uma.checkpoints_importacion
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_consentimientos_update();

-- RLS
ALTER TABLE uma.checkpoints_importacion ENABLE ROW LEVEL SECURITY;
CREATE POLICY checkpoints_tenant_isolation ON uma.checkpoints_importacion
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants (append-only)
REVOKE UPDATE, DELETE ON uma.checkpoints_importacion FROM PUBLIC;
GRANT INSERT, SELECT ON uma.checkpoints_importacion TO uma_app_role;
```

### 4.13. Tabla Nueva: `uma.jobs_reintento`

```sql
-- Tabla de jobs de reintento programados
CREATE TABLE uma.jobs_reintento (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tipo_job VARCHAR(100) NOT NULL,
    referencia_id UUID NOT NULL,
    datos JSONB NOT NULL,
    estado uma.estado_job_enum NOT NULL DEFAULT 'Pendiente',
    intentos INTEGER NOT NULL DEFAULT 0,
    max_intentos INTEGER NOT NULL DEFAULT 5,
    proximo_reintento TIMESTAMPTZ NOT NULL,
    ultimo_error TEXT,
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de job
    CONSTRAINT chk_jobs_intentos CHECK (intentos >= 0 AND intentos <= max_intentos),
    CONSTRAINT chk_jobs_max_intentos CHECK (max_intentos > 0 AND max_intentos <= 10),
    CONSTRAINT chk_jobs_proximo_reintento CHECK (proximo_reintento >= created_at),
    CONSTRAINT chk_jobs_tipo_valido CHECK (
        tipo_job IN (
            'reintentar-notificacion-senasa',
            'reintentar-notificacion-studbook',
            'reintentar-sincronizacion-uma04',
            'reintentar-regularizacion-uma03',
            'reintentar-procesamiento-lote',
            'reintentar-asignacion-ids'
        )
    ),
    CONSTRAINT chk_jobs_datos CHECK (
        jsonb_typeof(datos) = 'object'
    ),
    
    -- Unicidad
    CONSTRAINT uk_jobs_tipo_referencia UNIQUE (tipo_job, referencia_id)
);

-- Índices
CREATE INDEX idx_jobs_estado ON uma.jobs_reintento(estado);
CREATE INDEX idx_jobs_proximo_reintento ON uma.jobs_reintento(proximo_reintento) WHERE estado = 'Pendiente';
CREATE INDEX idx_jobs_tipo ON uma.jobs_reintento(tipo_job);
CREATE INDEX idx_jobs_referencia ON uma.jobs_reintento(referencia_id);
CREATE INDEX idx_jobs_tenant ON uma.jobs_reintento(tenant_id);
CREATE INDEX idx_jobs_datos ON uma.jobs_reintento USING GIN (datos);

-- Trigger para updated_at
CREATE TRIGGER jobs_updated_at
    BEFORE UPDATE ON uma.jobs_reintento
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_importaciones_updated_at();

-- Trigger para validar transiciones de estado
CREATE OR REPLACE FUNCTION uma.validar_transicion_estado_job()
RETURNS TRIGGER AS $$
BEGIN
    IF OLD.estado = 'Pendiente' AND NEW.estado NOT IN ('Ejecutando', 'Cancelado') THEN
        RAISE EXCEPTION 'Transición inválida: Pendiente → %', NEW.estado;
    END IF;
    
    IF OLD.estado = 'Ejecutando' AND NEW.estado NOT IN ('Completado', 'Fallido', 'Pendiente') THEN
        RAISE EXCEPTION 'Transición inválida: Ejecutando → %', NEW.estado;
    END IF;
    
    IF OLD.estado IN ('Completado', 'Fallido', 'Cancelado') THEN
        RAISE EXCEPTION 'No se permite transición desde estado %', OLD.estado;
    END IF;
    
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER jobs_validar_transicion_estado
    BEFORE UPDATE OF estado ON uma.jobs_reintento
    FOR EACH ROW
    WHEN (OLD.estado IS DISTINCT FROM NEW.estado)
    EXECUTE FUNCTION uma.validar_transicion_estado_job();

-- RLS
ALTER TABLE uma.jobs_reintento ENABLE ROW LEVEL SECURITY;
CREATE POLICY jobs_tenant_isolation ON uma.jobs_reintento
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT, UPDATE ON uma.jobs_reintento TO uma_app_role;
GRANT SELECT, INSERT, UPDATE ON uma.jobs_reintento TO uma_scheduler_role;
```

### 4.14. Tabla Nueva: `uma.progreso_importacion`

```sql
-- Tabla de progreso de importación
CREATE TABLE uma.progreso_importacion (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    importacion_id UUID NOT NULL REFERENCES uma.importaciones(id) ON DELETE CASCADE,
    total_registros INTEGER NOT NULL,
    registros_procesados INTEGER NOT NULL DEFAULT 0,
    registros_exitosos INTEGER NOT NULL DEFAULT 0,
    registros_fallidos INTEGER NOT NULL DEFAULT 0,
    registros_duplicados INTEGER NOT NULL DEFAULT 0,
    porcentaje DECIMAL(5,2) NOT NULL DEFAULT 0.00,
    fecha_inicio TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    fecha_ultima_actualizacion TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de progreso
    CONSTRAINT chk_progreso_total CHECK (total_registros > 0),
    CONSTRAINT chk_progreso_procesados CHECK (registros_procesados >= 0 AND registros_procesados <= total_registros),
    CONSTRAINT chk_progreso_exitosos CHECK (registros_exitosos >= 0 AND registros_exitosos <= registros_procesados),
    CONSTRAINT chk_progreso_fallidos CHECK (registros_fallidos >= 0 AND registros_fallidos <= registros_procesados),
    CONSTRAINT chk_progreso_duplicados CHECK (registros_duplicados >= 0 AND registros_duplicados <= registros_procesados),
    CONSTRAINT chk_progreso_porcentaje CHECK (porcentaje >= 0.00 AND porcentaje <= 100.00),
    CONSTRAINT chk_progreso_fechas CHECK (
        fecha_ultima_actualizacion >= fecha_inicio
    ),
    
    -- Unicidad
    CONSTRAINT uk_progreso_importacion UNIQUE (importacion_id)
);

-- Índices
CREATE INDEX idx_progreso_importacion ON uma.progreso_importacion(importacion_id);
CREATE INDEX idx_progreso_tenant ON uma.progreso_importacion(tenant_id);
CREATE INDEX idx_progreso_porcentaje ON uma.progreso_importacion(porcentaje DESC);
CREATE INDEX idx_progreso_activos ON uma.progreso_importacion(fecha_ultima_actualizacion DESC) WHERE porcentaje < 100.00;

-- Trigger para updated_at
CREATE TRIGGER progreso_updated_at
    BEFORE UPDATE ON uma.progreso_importacion
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_importaciones_updated_at();

-- Trigger para calcular porcentaje automáticamente
CREATE OR REPLACE FUNCTION uma.calcular_porcentaje_progreso()
RETURNS TRIGGER AS $$
BEGIN
    NEW.porcentaje = (NEW.registros_procesados::DECIMAL / NEW.total_registros::DECIMAL) * 100.00;
    NEW.fecha_ultima_actualizacion = NOW();
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER progreso_calcular_porcentaje
    BEFORE UPDATE OF registros_procesados, total_registros ON uma.progreso_importacion
    FOR EACH ROW
    EXECUTE FUNCTION uma.calcular_porcentaje_progreso();

-- RLS
ALTER TABLE uma.progreso_importacion ENABLE ROW LEVEL SECURITY;
CREATE POLICY progreso_tenant_isolation ON uma.progreso_importacion
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT, UPDATE ON uma.progreso_importacion TO uma_app_role;
REVOKE DELETE ON uma.progreso_importacion FROM uma_app_role;
```

### 4.15. Tabla Nueva: `uma.estadisticas_importacion`

```sql
-- Tabla de estadísticas de importación
CREATE TABLE uma.estadisticas_importacion (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    importacion_id UUID NOT NULL REFERENCES uma.importaciones(id) ON DELETE CASCADE,
    total_registros INTEGER NOT NULL,
    registros_exitosos INTEGER NOT NULL DEFAULT 0,
    registros_fallidos INTEGER NOT NULL DEFAULT 0,
    registros_duplicados INTEGER NOT NULL DEFAULT 0,
    registros_omitidos INTEGER NOT NULL DEFAULT 0,
    tiempo_total INTEGER NOT NULL DEFAULT 0,
    tiempo_promedio_por_registro DECIMAL(10,2) NOT NULL DEFAULT 0.00,
    errores_por_tipo JSONB NOT NULL DEFAULT '{}'::jsonb,
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de estadísticas
    CONSTRAINT chk_estadisticas_total CHECK (total_registros >= 0),
    CONSTRAINT chk_estadisticas_exitosos CHECK (registros_exitosos >= 0),
    CONSTRAINT chk_estadisticas_fallidos CHECK (registros_fallidos >= 0),
    CONSTRAINT chk_estadisticas_duplicados CHECK (registros_duplicados >= 0),
    CONSTRAINT chk_estadisticas_omitidos CHECK (registros_omitidos >= 0),
    CONSTRAINT chk_estadisticas_tiempo CHECK (tiempo_total >= 0),
    CONSTRAINT chk_estadisticas_promedio CHECK (tiempo_promedio_por_registro >= 0.00),
    CONSTRAINT chk_estadisticas_consistencia CHECK (
        total_registros = registros_exitosos + registros_fallidos + registros_duplicados + registros_omitidos
    ),
    CONSTRAINT chk_estadisticas_errores CHECK (
        jsonb_typeof(errores_por_tipo) = 'object'
    ),
    
    -- Unicidad
    CONSTRAINT uk_estadisticas_importacion UNIQUE (importacion_id)
);

-- Índices
CREATE INDEX idx_estadisticas_importacion ON uma.estadisticas_importacion(importacion_id);
CREATE INDEX idx_estadisticas_tenant ON uma.estadisticas_importacion(tenant_id);
CREATE INDEX idx_estadisticas_errores ON uma.estadisticas_importacion USING GIN (errores_por_tipo);

-- Trigger para updated_at
CREATE TRIGGER estadisticas_updated_at
    BEFORE UPDATE ON uma.estadisticas_importacion
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_importaciones_updated_at();

-- Trigger para calcular tiempo promedio automáticamente
CREATE OR REPLACE FUNCTION uma.calcular_tiempo_promedio()
RETURNS TRIGGER AS $$
BEGIN
    IF NEW.total_registros > 0 THEN
        NEW.tiempo_promedio_por_registro = NEW.tiempo_total::DECIMAL / NEW.total_registros::DECIMAL;
    ELSE
        NEW.tiempo_promedio_por_registro = 0.00;
    END IF;
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER estadisticas_calcular_promedio
    BEFORE UPDATE OF tiempo_total, total_registros ON uma.estadisticas_importacion
    FOR EACH ROW
    EXECUTE FUNCTION uma.calcular_tiempo_promedio();

-- RLS
ALTER TABLE uma.estadisticas_importacion ENABLE ROW LEVEL SECURITY;
CREATE POLICY estadisticas_tenant_isolation ON uma.estadisticas_importacion
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT, UPDATE ON uma.estadisticas_importacion TO uma_app_role;
REVOKE DELETE ON uma.estadisticas_importacion FROM uma_app_role;
```

### 4.16. Tabla Append-Only: `uma.audit_entries`

```sql
-- Tabla de audit trail inmutable con firmas PQC
CREATE TABLE uma.audit_entries (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    actor_did VARCHAR(255) NOT NULL,
    accion VARCHAR(255) NOT NULL,
    recurso VARCHAR(255) NOT NULL,
    fecha TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    firma_pqc JSONB NOT NULL,
    ltv_archive_ref VARCHAR(255) NOT NULL,
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de audit
    CONSTRAINT chk_audit_fecha CHECK (fecha <= NOW()),
    CONSTRAINT chk_audit_actor_did CHECK (actor_did ~ '^did:hayate:'),
    CONSTRAINT chk_audit_firma CHECK (
        firma_pqc ? 'clasica' AND 
        firma_pqc ? 'pqc' AND 
        firma_pqc ? 'timestamp' AND 
        firma_pqc ? 'ltvArchiveRef'
    ),
    CONSTRAINT chk_audit_accion_valida CHECK (
        accion IN (
            'ImportacionIniciada',
            'ImportacionCompletada',
            'ImportacionFallida',
            'ImportacionPausada',
            'ImportacionReanudada',
            'ImportacionCancelada',
            'ImportacionRollback',
            'ArchivoValidado',
            'MapeoConfigurado',
            'DatosParseados',
            'DatosTransformados',
            'DatosValidados',
            'DuplicadoDetectado',
            'DuplicadoResuelto',
            'IdentificadorAsignado',
            'LoteProcesado',
            'CheckpointGuardado',
            'ProgresoActualizado',
            'ReporteGenerado',
            'NotificacionSENASAEnviada',
            'NotificacionStudBookEnviada',
            'FallbackActivado',
            'ErrorDetectado',
            'RollbackEjecutado',
            'DryRunCompletado',
            'ScriptValidado'
        )
    )
);

-- Índices
CREATE INDEX idx_audit_actor ON uma.audit_entries(actor_did);
CREATE INDEX idx_audit_fecha ON uma.audit_entries(fecha DESC);
CREATE INDEX idx_audit_recurso ON uma.audit_entries(recurso);
CREATE INDEX idx_audit_accion ON uma.audit_entries(accion);
CREATE INDEX idx_audit_tenant ON uma.audit_entries(tenant_id);
CREATE INDEX idx_audit_firma ON uma.audit_entries USING GIN (firma_pqc);

-- Particionamiento por fecha (mensual)
CREATE TABLE uma.audit_entries_y2026m01 PARTITION OF uma.audit_entries
    FOR VALUES FROM ('2026-01-01') TO ('2026-02-01');
CREATE TABLE uma.audit_entries_y2026m02 PARTITION OF uma.audit_entries
    FOR VALUES FROM ('2026-02-01') TO ('2026-03-01');
-- ... etc.

-- Triggers para prevenir modificaciones (append-only)
CREATE TRIGGER audit_entries_no_update
    BEFORE UPDATE ON uma.audit_entries
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_consentimientos_update();

CREATE TRIGGER audit_entries_no_delete
    BEFORE DELETE ON uma.audit_entries
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_consentimientos_update();

-- RLS
ALTER TABLE uma.audit_entries ENABLE ROW LEVEL SECURITY;
CREATE POLICY audit_entries_tenant_isolation ON uma.audit_entries
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants (append-only)
REVOKE UPDATE, DELETE ON uma.audit_entries FROM PUBLIC;
GRANT INSERT, SELECT ON uma.audit_entries TO uma_app_role;
GRANT SELECT ON uma.audit_entries TO uma_audit_role;
```

### 4.17. Vistas con Data Masking para Perfiles Públicos

```sql
-- Vista pública de importaciones (sin PII sensible)
CREATE VIEW uma.importaciones_public_profile AS
SELECT 
    i.id,
    i.estado,
    i.activo,
    i.created_at,
    a.nombre AS archivo_nombre,
    a.formato,
    m.nombre AS mapeo_nombre,
    p.total_registros,
    p.registros_procesados,
    p.porcentaje,
    e.registros_exitosos,
    e.registros_fallidos,
    e.registros_duplicados
FROM uma.importaciones i
LEFT JOIN uma.archivos_legacy a ON i.archivo_id = a.id
LEFT JOIN uma.mapeo_campos m ON i.mapeo_id = m.id
LEFT JOIN uma.progreso_importacion p ON i.id = p.importacion_id
LEFT JOIN uma.estadisticas_importacion e ON i.id = e.importacion_id
WHERE i.deleted_at IS NULL
  AND i.activo = TRUE;

-- Vista de auditoría para importaciones (con todos los detalles)
CREATE VIEW uma.importaciones_audit_view AS
SELECT 
    i.*,
    (SELECT COUNT(*) FROM uma.importacion_batches b WHERE b.importacion_id = i.id) AS total_batches,
    (SELECT COUNT(*) FROM uma.importacion_registros r WHERE r.importacion_id = i.id) AS total_registros,
    (SELECT COUNT(*) FROM uma.importacion_errores e WHERE e.importacion_id = i.id) AS total_errores,
    (SELECT COUNT(*) FROM uma.importacion_logs l WHERE l.importacion_id = i.id) AS total_logs,
    (SELECT COUNT(*) FROM uma.importacion_reportes r WHERE r.importacion_id = i.id) AS total_reportes,
    (SELECT COUNT(*) FROM uma.equinos_importados e WHERE e.importacion_id = i.id) AS total_equinos_importados,
    (SELECT COUNT(*) FROM uma.checkpoints_importacion c JOIN uma.importacion_batches b ON c.batch_id = b.id WHERE b.importacion_id = i.id) AS total_checkpoints,
    (SELECT COUNT(*) FROM uma.jobs_reintento j WHERE j.referencia_id = i.id) AS total_jobs
FROM uma.importaciones i;

-- Vista de reportes vigentes
CREATE VIEW uma.reportes_vigentes AS
SELECT 
    r.*,
    CASE 
        WHEN r.firma_pqc IS NOT NULL THEN TRUE
        ELSE FALSE
    END AS sellado
FROM uma.importacion_reportes r
WHERE r.deleted_at IS NULL;

-- Vista de audit trail completo
CREATE VIEW uma.audit_trail_completo AS
SELECT 
    a.*,
    CASE 
        WHEN a.accion LIKE '%Importacion%' THEN 'importaciones'
        WHEN a.accion LIKE '%Archivo%' THEN 'archivos_legacy'
        WHEN a.accion LIKE '%Mapeo%' THEN 'mapeo_campos'
        WHEN a.accion LIKE '%Datos%' THEN 'importacion_registros'
        WHEN a.accion LIKE '%Duplicado%' THEN 'importacion_registros'
        WHEN a.accion LIKE '%Identificador%' THEN 'equinos_importados'
        WHEN a.accion LIKE '%Lote%' THEN 'importacion_batches'
        WHEN a.accion LIKE '%Checkpoint%' THEN 'checkpoints_importacion'
        WHEN a.accion LIKE '%Progreso%' THEN 'progreso_importacion'
        WHEN a.accion LIKE '%Reporte%' THEN 'importacion_reportes'
        WHEN a.accion LIKE '%Notificacion%' THEN 'notificaciones'
        WHEN a.accion LIKE '%Fallback%' THEN 'fallbacks'
        WHEN a.accion LIKE '%Error%' THEN 'importacion_errores'
        WHEN a.accion LIKE '%Rollback%' THEN 'importaciones'
        WHEN a.accion LIKE '%DryRun%' THEN 'importaciones'
        WHEN a.accion LIKE '%Script%' THEN 'transformaciones_custom'
        ELSE 'otros'
    END AS tipo_recurso
FROM uma.audit_entries a;

-- Vista de archivos legacy con masking (sin datos cifrados)
CREATE VIEW uma.archivos_legacy_public AS
SELECT 
    a.id,
    a.nombre,
    a.formato,
    a.tamaño,
    a.checksum,
    a.fecha_subida,
    -- No exponer datos_cifrados
    TRUE AS tiene_datos_cifrados
FROM uma.archivos_legacy a;

-- Vista de progreso en tiempo real
CREATE VIEW uma.progreso_tiempo_real AS
SELECT 
    p.importacion_id,
    p.total_registros,
    p.registros_procesados,
    p.registros_exitosos,
    p.registros_fallidos,
    p.registros_duplicados,
    p.porcentaje,
    p.fecha_inicio,
    p.fecha_ultima_actualizacion,
    EXTRACT(EPOCH FROM (NOW() - p.fecha_inicio)) AS tiempo_transcurrido_segundos,
    CASE 
        WHEN p.porcentaje > 0 THEN 
            (EXTRACT(EPOCH FROM (NOW() - p.fecha_inicio)) / p.porcentaje) * (100 - p.porcentaje)
        ELSE NULL
    END AS tiempo_estimado_restante_segundos
FROM uma.progreso_importacion p;

-- Grants
GRANT SELECT ON uma.importaciones_public_profile TO PUBLIC;
GRANT SELECT ON uma.importaciones_audit_view TO uma_audit_role;
GRANT SELECT ON uma.reportes_vigentes TO PUBLIC;
GRANT SELECT ON uma.audit_trail_completo TO uma_audit_role;
GRANT SELECT ON uma.archivos_legacy_public TO PUBLIC;
GRANT SELECT ON uma.progreso_tiempo_real TO uma_app_role;

REVOKE ALL ON uma.importaciones FROM PUBLIC;
REVOKE ALL ON uma.importacion_batches FROM PUBLIC;
REVOKE ALL ON uma.importacion_registros FROM PUBLIC;
REVOKE ALL ON uma.importacion_errores FROM PUBLIC;
REVOKE ALL ON uma.importacion_logs FROM PUBLIC;
REVOKE ALL ON uma.importacion_reportes FROM PUBLIC;
REVOKE ALL ON uma.mapeo_campos FROM PUBLIC;
REVOKE ALL ON uma.transformaciones_custom FROM PUBLIC;
REVOKE ALL ON uma.equinos_importados FROM PUBLIC;
REVOKE ALL ON uma.archivos_legacy FROM PUBLIC;
REVOKE ALL ON uma.checkpoints_importacion FROM PUBLIC;
REVOKE ALL ON uma.jobs_reintento FROM PUBLIC;
REVOKE ALL ON uma.progreso_importacion FROM PUBLIC;
REVOKE ALL ON uma.estadisticas_importacion FROM PUBLIC;
REVOKE ALL ON uma.audit_entries FROM PUBLIC;
```

---

## 5. Modelo de Datos para APIs (JSON Schemas)

### 5.1. Request Schema: `IniciarImportacionRequest`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "IniciarImportacionRequest",
  "type": "object",
  "required": ["archivo_id", "mapeo_id", "configuracion"],
  "properties": {
    "archivo_id": {
      "type": "string",
      "format": "uuid",
      "description": "ID del archivo legacy subido"
    },
    "mapeo_id": {
      "type": "string",
      "format": "uuid",
      "description": "ID del mapeo de campos configurado"
    },
    "transformacion_id": {
      "type": "string",
      "format": "uuid",
      "description": "ID de transformación custom (opcional)"
    },
    "configuracion": {
      "type": "object",
      "required": ["modo", "tamañoLote", "detectarDuplicados", "asignarIDs"],
      "properties": {
        "modo": {
          "type": "string",
          "enum": ["Completo", "Incremental", "DryRun"],
          "default": "Completo",
          "description": "Modo de importación"
        },
        "tamañoLote": {
          "type": "integer",
          "minimum": 1,
          "maximum": 10000,
          "default": 1000,
          "description": "Tamaño de lote para procesamiento"
        },
        "detectarDuplicados": {
          "type": "boolean",
          "default": true,
          "description": "Si se debe detectar duplicados"
        },
        "asignarIDs": {
          "type": "boolean",
          "default": true,
          "description": "Si se debe asignar IDs automáticamente"
        },
        "notificarSENASA": {
          "type": "boolean",
          "default": true,
          "description": "Si se debe notificar a SENASA"
        },
        "notificarStudBooks": {
          "type": "boolean",
          "default": true,
          "description": "Si se debe notificar a stud books"
        },
        "rollbackEnErrorCritico": {
          "type": "boolean",
          "default": true,
          "description": "Si se debe hacer rollback en error crítico"
        },
        "maxReintentos": {
          "type": "integer",
          "minimum": 0,
          "maximum": 10,
          "default": 3,
          "description": "Máximo de reintentos"
        }
      }
    },
    "marca_tiempo": {
      "type": "string",
      "format": "date-time",
      "description": "Marca de tiempo para importación incremental"
    }
  },
  "additionalProperties": false
}
```

### 5.2. Request Schema: `DryRunRequest`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "DryRunRequest",
  "type": "object",
  "required": ["archivo_id", "mapeo_id", "configuracion"],
  "properties": {
    "archivo_id": {
      "type": "string",
      "format": "uuid",
      "description": "ID del archivo legacy subido"
    },
    "mapeo_id": {
      "type": "string",
      "format": "uuid",
      "description": "ID del mapeo de campos configurado"
    },
    "transformacion_id": {
      "type": "string",
      "format": "uuid",
      "description": "ID de transformación custom (opcional)"
    },
    "configuracion": {
      "type": "object",
      "required": ["modo"],
      "properties": {
        "modo": {
          "type": "string",
          "const": "DryRun",
          "description": "Modo dry-run (siempre DryRun)"
        }
      }
    }
  },
  "additionalProperties": false
}
```

### 5.3. Request Schema: `ConfigurarMapeoRequest`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "ConfigurarMapeoRequest",
  "type": "object",
  "required": ["nombre", "descripcion", "formato_origen", "mapeos", "validaciones"],
  "properties": {
    "nombre": {
      "type": "string",
      "minLength": 1,
      "maxLength": 100,
      "description": "Nombre del mapeo"
    },
    "descripcion": {
      "type": "string",
      "minLength": 1,
      "description": "Descripción del mapeo"
    },
    "formato_origen": {
      "type": "string",
      "enum": ["CSV", "Excel", "JSON", "XML", "Legacy"],
      "description": "Formato de origen"
    },
    "mapeos": {
      "type": "object",
      "description": "Mapeo de campos legacy → HAYATE",
      "additionalProperties": {
        "type": "string"
      }
    },
    "validaciones": {
      "type": "object",
      "description": "Validaciones específicas por campo",
      "additionalProperties": {
        "type": "object"
      }
    }
  },
  "additionalProperties": false
}
```

### 5.4. Response Schema: `ImportacionResponse`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "ImportacionResponse",
  "type": "object",
  "required": ["id", "archivo", "mapeo", "estado", "progreso", "estadisticas", "job_id"],
  "properties": {
    "id": {
      "type": "string",
      "format": "uuid"
    },
    "archivo": {
      "type": "object",
      "required": ["id", "nombre", "formato", "tamaño", "checksum"],
      "properties": {
        "id": { "type": "string", "format": "uuid" },
        "nombre": { "type": "string" },
        "formato": { "type": "string", "enum": ["CSV", "Excel", "JSON", "XML", "Legacy"] },
        "tamaño": { "type": "integer" },
        "checksum": { "type": "string" }
      }
    },
    "mapeo": {
      "type": "object",
      "required": ["id", "nombre"],
      "properties": {
        "id": { "type": "string", "format": "uuid" },
        "nombre": { "type": "string" }
      }
    },
    "transformacion": {
      "type": "object",
      "properties": {
        "id": { "type": "string", "format": "uuid" },
        "nombre": { "type": "string" }
      }
    },
    "estado": {
      "type": "string",
      "enum": ["Iniciada", "EnProgreso", "Pausada", "Completada", "Fallida", "Cancelada", "Rollback"]
    },
    "progreso": {
      "type": "object",
      "required": ["total_registros", "registros_procesados", "porcentaje"],
      "properties": {
        "total_registros": { "type": "integer" },
        "registros_procesados": { "type": "integer" },
        "porcentaje": { "type": "number" }
      }
    },
    "estadisticas": {
      "type": "object",
      "properties": {
        "total_registros": { "type": "integer" },
        "registros_exitosos": { "type": "integer" },
        "registros_fallidos": { "type": "integer" },
        "registros_duplicados": { "type": "integer" },
        "registros_omitidos": { "type": "integer" },
        "tiempo_total": { "type": "integer" },
        "tiempo_promedio_por_registro": { "type": "number" },
        "errores_por_tipo": { "type": "object" }
      }
    },
    "job_id": {
      "type": "string",
      "format": "uuid"
    },
    "reporte": {
      "type": "object",
      "properties": {
        "id": { "type": "string", "format": "uuid" },
        "tipo": { "type": "string" },
        "fecha_generacion": { "type": "string", "format": "date-time" },
        "url_descarga": { "type": "string", "format": "uri" }
      }
    },
    "warning": {
      "type": "string",
      "description": "Advertencia opcional (ej: 'Validación genealógica pendiente', 'Certificado temporal emitido')"
    }
  },
  "additionalProperties": false
}
```

### 5.5. Response Schema: `ProgresoResponse`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "ProgresoResponse",
  "type": "object",
  "required": ["importacion_id", "progreso", "batches_procesados", "batches_totales", "porcentaje"],
  "properties": {
    "importacion_id": {
      "type": "string",
      "format": "uuid"
    },
    "progreso": {
      "type": "object",
      "required": ["total_registros", "registros_procesados", "porcentaje"],
      "properties": {
        "total_registros": { "type": "integer" },
        "registros_procesados": { "type": "integer" },
        "registros_exitosos": { "type": "integer" },
        "registros_fallidos": { "type": "integer" },
        "registros_duplicados": { "type": "integer" },
        "porcentaje": { "type": "number" },
        "tiempo_transcurrido": { "type": "integer" },
        "tiempo_estimado_restante": { "type": "integer" }
      }
    },
    "batches_procesados": {
      "type": "integer"
    },
    "batches_totales": {
      "type": "integer"
    },
    "porcentaje": {
      "type": "number"
    },
    "batches": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "id": { "type": "string", "format": "uuid" },
          "numero_lote": { "type": "integer" },
          "estado": { "type": "string" },
          "progreso": { "type": "number" }
        }
      }
    }
  },
  "additionalProperties": false
}
```

### 5.6. Response Schema: `ReporteResponse`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "ReporteResponse",
  "type": "object",
  "required": ["id", "importacion_id", "tipo", "fecha_generacion", "contenido", "estadisticas"],
  "properties": {
    "id": {
      "type": "string",
      "format": "uuid"
    },
    "importacion_id": {
      "type": "string",
      "format": "uuid"
    },
    "tipo": {
      "type": "string",
      "enum": ["Estadísticas de Importación", "Simulación de Importación", "Reporte de Errores", "Reporte de Duplicados", "Reporte de Fallbacks"]
    },
    "fecha_generacion": {
      "type": "string",
      "format": "date-time"
    },
    "contenido": {
      "type": "object"
    },
    "estadisticas": {
      "type": "object",
      "properties": {
        "total": { "type": "integer" },
        "exitosos": { "type": "integer" },
        "fallidos": { "type": "integer" },
        "duplicados": { "type": "integer" },
        "omitidos": { "type": "integer" },
        "tiempo_total": { "type": "integer" },
        "tiempo_promedio": { "type": "number" },
        "errores_por_tipo": { "type": "object" },
        "fallbacks_activados": { "type": "object" }
      }
    },
    "sellado": {
      "type": "boolean"
    },
    "url_descarga": {
      "type": "string",
      "format": "uri"
    }
  },
  "additionalProperties": false
}
```

### 5.7. Response Schema: `AuditTrailResponse`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "AuditTrailResponse",
  "type": "object",
  "required": ["entries", "total", "pagination"],
  "properties": {
    "entries": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["id", "actor_did", "accion", "recurso", "fecha", "firma_pqc"],
        "properties": {
          "id": { "type": "string", "format": "uuid" },
          "actor_did": { "type": "string", "pattern": "^did:hayate:" },
          "accion": { "type": "string" },
          "recurso": { "type": "string" },
          "fecha": { "type": "string", "format": "date-time" },
          "firma_pqc": {
            "type": "object",
            "properties": {
              "clasica": { "type": "string" },
              "pqc": { "type": "string" },
              "timestamp": { "type": "string", "format": "date-time" },
              "ltvArchiveRef": { "type": "string" }
            }
          },
          "tipo_recurso": { "type": "string" }
        }
      }
    },
    "total": {
      "type": "integer",
      "minimum": 0
    },
    "pagination": {
      "type": "object",
      "required": ["page", "page_size", "total_pages"],
      "properties": {
        "page": { "type": "integer", "minimum": 1 },
        "page_size": { "type": "integer", "minimum": 1, "maximum": 100 },
        "total_pages": { "type": "integer", "minimum": 1 }
      }
    }
  },
  "additionalProperties": false
}
```

---

## 6. Modelo de Datos para Eventos (CloudEvents)

### 6.1. Schema: `ImportacionIniciada`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "ImportacionIniciada",
  "type": "object",
  "required": ["specversion", "type", "source", "id", "time", "datacontenttype", "data"],
  "properties": {
    "specversion": { "type": "string", "const": "1.0" },
    "type": { "type": "string", "const": "com.hayate.uma.importacion.iniciada" },
    "source": { "type": "string", "format": "uri-reference" },
    "id": { "type": "string", "format": "uuid" },
    "time": { "type": "string", "format": "date-time" },
    "datacontenttype": { "type": "string", "const": "application/json" },
    "tenantid": { "type": "string", "format": "uuid" },
    "actorid": { "type": "string", "pattern": "^did:hayate:" },
    "data": {
      "type": "object",
      "required": ["importacion_id", "archivo", "modo", "timestamp"],
      "properties": {
        "importacion_id": { "type": "string", "format": "uuid" },
        "archivo": {
          "type": "object",
          "properties": {
            "id": { "type": "string", "format": "uuid" },
            "nombre": { "type": "string" },
            "formato": { "type": "string" },
            "tamaño": { "type": "integer" },
            "checksum": { "type": "string" }
          }
        },
        "modo": { "type": "string", "enum": ["Completo", "Incremental", "DryRun"] },
        "timestamp": { "type": "string", "format": "date-time" }
      }
    }
  }
}
```

### 6.2. Schema: `ImportacionCompletada`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "ImportacionCompletada",
  "type": "object",
  "required": ["specversion", "type", "source", "id", "time", "datacontenttype", "data"],
  "properties": {
    "specversion": { "type": "string", "const": "1.0" },
    "type": { "type": "string", "const": "com.hayate.uma.importacion.completada" },
    "source": { "type": "string", "format": "uri-reference" },
    "id": { "type": "string", "format": "uuid" },
    "time": { "type": "string", "format": "date-time" },
    "datacontenttype": { "type": "string", "const": "application/json" },
    "data": {
      "type": "object",
      "required": ["importacion_id", "estadisticas", "timestamp"],
      "properties": {
        "importacion_id": { "type": "string", "format": "uuid" },
        "estadisticas": {
          "type": "object",
          "properties": {
            "total_registros": { "type": "integer" },
            "registros_exitosos": { "type": "integer" },
            "registros_fallidos": { "type": "integer" },
            "registros_duplicados": { "type": "integer" },
            "registros_omitidos": { "type": "integer" },
            "tiempo_total": { "type": "integer" },
            "tiempo_promedio_por_registro": { "type": "number" }
          }
        },
        "timestamp": { "type": "string", "format": "date-time" }
      }
    }
  }
}
```

### 6.3. Schema: `DuplicadoDetectado`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "DuplicadoDetectado",
  "type": "object",
  "required": ["specversion", "type", "source", "id", "time", "datacontenttype", "data"],
  "properties": {
    "specversion": { "type": "string", "const": "1.0" },
    "type": { "type": "string", "const": "com.hayate.uma.importacion.duplicado.detectado" },
    "source": { "type": "string", "format": "uri-reference" },
    "id": { "type": "string", "format": "uuid" },
    "time": { "type": "string", "format": "date-time" },
    "datacontenttype": { "type": "string", "const": "application/json" },
    "data": {
      "type": "object",
      "required": ["importacion_id", "registro_id", "duplicado", "timestamp"],
      "properties": {
        "importacion_id": { "type": "string", "format": "uuid" },
        "registro_id": { "type": "string", "format": "uuid" },
        "duplicado": {
          "type": "object",
          "properties": {
            "equino_existente_id": { "type": "string", "format": "uuid" },
            "score_similitud": { "type": "number", "minimum": 0.0, "maximum": 1.0 },
            "campos_coincidentes": { "type": "object" }
          }
        },
        "timestamp": { "type": "string", "format": "date-time" }
      }
    }
  }
}
```

### 6.4. Schema: `IdentificadorAsignado`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "IdentificadorAsignado",
  "type": "object",
  "required": ["specversion", "type", "source", "id", "time", "datacontenttype", "data"],
  "properties": {
    "specversion": { "type": "string", "const": "1.0" },
    "type": { "type": "string", "const": "com.hayate.uma.importacion.identificador.asignado" },
    "source": { "type": "string", "format": "uri-reference" },
    "id": { "type": "string", "format": "uuid" },
    "time": { "type": "string", "format": "date-time" },
    "datacontenttype": { "type": "string", "const": "application/json" },
    "data": {
      "type": "object",
      "required": ["importacion_id", "equino_importado_id", "identificadores", "timestamp"],
      "properties": {
        "importacion_id": { "type": "string", "format": "uuid" },
        "equino_importado_id": { "type": "string", "format": "uuid" },
        "identificadores": {
          "type": "object",
          "properties": {
            "ueln": { "type": "string" },
            "did": { "type": "string", "pattern": "^did:hayate:" },
            "codigo_caso": { "type": "string" }
          }
        },
        "timestamp": { "type": "string", "format": "date-time" }
      }
    }
  }
}
```

### 6.5. Schema: `ImportacionRollback`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "ImportacionRollback",
  "type": "object",
  "required": ["specversion", "type", "source", "id", "time", "datacontenttype", "data"],
  "properties": {
    "specversion": { "type": "string", "const": "1.0" },
    "type": { "type": "string", "const": "com.hayate.uma.importacion.rollback" },
    "source": { "type": "string", "format": "uri-reference" },
    "id": { "type": "string", "format": "uuid" },
    "time": { "type": "string", "format": "date-time" },
    "datacontenttype": { "type": "string", "const": "application/json" },
    "data": {
      "type": "object",
      "required": ["importacion_id", "razon", "timestamp"],
      "properties": {
        "importacion_id": { "type": "string", "format": "uuid" },
        "razon": { "type": "string" },
        "batches_afectados": {
          "type": "array",
          "items": { "type": "string", "format": "uuid" }
        },
        "registros_afectados": { "type": "integer" },
        "equinos_afectados": { "type": "integer" },
        "timestamp": { "type": "string", "format": "date-time" }
      }
    }
  }
}
```

### 6.6. Schema: `FallbackActivado`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "FallbackActivado",
  "type": "object",
  "required": ["specversion", "type", "source", "id", "time", "datacontenttype", "data"],
  "properties": {
    "specversion": { "type": "string", "const": "1.0" },
    "type": { "type": "string", "const": "com.hayate.uma.importacion.fallback.activado" },
    "source": { "type": "string", "format": "uri-reference" },
    "id": { "type": "string", "format": "uuid" },
    "time": { "type": "string", "format": "date-time" },
    "datacontenttype": { "type": "string", "const": "application/json" },
    "data": {
      "type": "object",
      "required": ["importacion_id", "tipo_fallback", "razon", "timestamp"],
      "properties": {
        "importacion_id": { "type": "string", "format": "uuid" },
        "tipo_fallback": {
          "type": "string",
          "enum": ["AsignacionLocal", "DeteccionLocal", "NotificacionDiferida"]
        },
        "razon": { "type": "string" },
        "job_reintento_id": { "type": "string", "format": "uuid" },
        "timestamp": { "type": "string", "format": "date-time" }
      }
    }
  }
}
```

### 6.7. Schema: `LoteProcesado`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "LoteProcesado",
  "type": "object",
  "required": ["specversion", "type", "source", "id", "time", "datacontenttype", "data"],
  "properties": {
    "specversion": { "type": "string", "const": "1.0" },
    "type": { "type": "string", "const": "com.hayate.uma.importacion.lote.procesado" },
    "source": { "type": "string", "format": "uri-reference" },
    "id": { "type": "string", "format": "uuid" },
    "time": { "type": "string", "format": "date-time" },
    "datacontenttype": { "type": "string", "const": "application/json" },
    "data": {
      "type": "object",
      "required": ["importacion_id", "batch_id", "estadisticas", "timestamp"],
      "properties": {
        "importacion_id": { "type": "string", "format": "uuid" },
        "batch_id": { "type": "string", "format": "uuid" },
        "estadisticas": {
          "type": "object",
          "properties": {
            "total_registros": { "type": "integer" },
            "registros_exitosos": { "type": "integer" },
            "registros_fallidos": { "type": "integer" },
            "registros_duplicados": { "type": "integer" },
            "tiempo_procesamiento": { "type": "integer" }
          }
        },
        "timestamp": { "type": "string", "format": "date-time" }
      }
    }
  }
}
```

### 6.8. Schema: `CheckpointGuardado`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "CheckpointGuardado",
  "type": "object",
  "required": ["specversion", "type", "source", "id", "time", "datacontenttype", "data"],
  "properties": {
    "specversion": { "type": "string", "const": "1.0" },
    "type": { "type": "string", "const": "com.hayate.uma.importacion.checkpoint.guardado" },
    "source": { "type": "string", "format": "uri-reference" },
    "id": { "type": "string", "format": "uuid" },
    "time": { "type": "string", "format": "date-time" },
    "datacontenttype": { "type": "string", "const": "application/json" },
    "data": {
      "type": "object",
      "required": ["importacion_id", "batch_id", "checkpoint_id", "ultimo_registro", "timestamp"],
      "properties": {
        "importacion_id": { "type": "string", "format": "uuid" },
        "batch_id": { "type": "string", "format": "uuid" },
        "checkpoint_id": { "type": "string", "format": "uuid" },
        "ultimo_registro": { "type": "integer" },
        "estado": { "type": "object" },
        "timestamp": { "type": "string", "format": "date-time" }
      }
    }
  }
}
```

---

## 7. Modelo de Datos para Cache (Redis)

### 7.1. Estructuras de Cache

| Key Pattern | Tipo | TTL | Descripción | Ejemplo |
|-------------|------|-----|-------------|---------|
| `importacion:{id}` | String (JSON) | 300s | Cache de importación completa | `importacion:550e8400-...` |
| `importacion:archivo:{checksum}` | String (UUID) | 3600s | Cache de archivo por checksum | `importacion:archivo:abc123...` |
| `importacion:mapeo:{id}` | String (JSON) | 3600s | Cache de mapeo | `importacion:mapeo:550e8400-...` |
| `importacion:transformacion:{id}` | String (JSON) | 3600s | Cache de transformación | `importacion:transformacion:550e8400-...` |
| `importacion:progreso:{id}` | String (JSON) | 60s | Cache de progreso (alta frecuencia) | `importacion:progreso:550e8400-...` |
| `importacion:estadisticas:{id}` | String (JSON) | 300s | Cache de estadísticas | `importacion:estadisticas:550e8400-...` |
| `importacion:batch:{id}` | String (JSON) | 300s | Cache de batch | `importacion:batch:550e8400-...` |
| `importacion:registro:{id}` | String (JSON) | 300s | Cache de registro | `importacion:registro:550e8400-...` |
| `circuit_breaker:{servicio}` | String (JSON) | 60s | Estado de circuit breaker | `circuit_breaker:UMA05` |
| `lock:importacion:{id}` | String | 30s | Lock distribuido para importación | `lock:importacion:550e8400-...` |
| `lock:batch:{id}` | String | 30s | Lock distribuido para batch | `lock:batch:550e8400-...` |
| `lock:checkpoint:{batch_id}` | String | 10s | Lock para checkpoint | `lock:checkpoint:550e8400-...` |
| `rate_limit:{tenant}:importaciones` | String (Integer) | 60s | Rate limiting counter | `rate_limit:tenant-123:importaciones` |
| `progreso_dashboard:{tenant}` | String (JSON) | 10s | Cache de dashboard de progreso | `progreso_dashboard:tenant-123` |
| `mapeo_templates:{formato}` | String (JSON) | 86400s | Cache de templates de mapeo | `mapeo_templates:CSV` |
| `duplicados_cache:{importacion_id}` | Set | 3600s | Cache de duplicados detectados | `duplicados_cache:550e8400-...` |
| `errores_cache:{importacion_id}` | Set | 3600s | Cache de errores detectados | `errores_cache:550e8400-...` |

### 7.2. Ejemplo de Estructura JSON en Cache

```json
{
  "key": "importacion:550e8400-e29b-41d4-a716-446655440000",
  "value": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "archivo_id": "660e8400-e29b-41d4-a716-446655440001",
    "mapeo_id": "770e8400-e29b-41d4-a716-446655440002",
    "transformacion_id": null,
    "configuracion": {
      "modo": "Completo",
      "tamañoLote": 1000,
      "detectarDuplicados": true,
      "asignarIDs": true,
      "notificarSENASA": true,
      "notificarStudBooks": true,
      "rollbackEnErrorCritico": true,
      "maxReintentos": 3
    },
    "estado": "EnProgreso",
    "tenant_id": "tenant-123-uuid",
    "version": 5,
    "activo": true,
    "deleted_at": null,
    "created_at": "2026-12-26T10:00:00Z",
    "updated_at": "2026-12-26T10:30:00Z"
  },
  "ttl": 300
}
```

### 7.3. Estrategia de Invalidación de Cache

| Evento | Keys a Invalidar | Trigger |
|--------|------------------|---------|
| **Importación creada** | `importacion:{id}`, `importacion:archivo:{checksum}`, `importacion:progreso:{id}`, `importacion:estadisticas:{id}` | POST /v1/importaciones/iniciar |
| **Importación actualizada** | `importacion:{id}`, `importacion:progreso:{id}`, `importacion:estadisticas:{id}` | PATCH /v1/importaciones/{id} |
| **Mapeo creado** | `importacion:mapeo:{id}`, `mapeo_templates:{formato}` | POST /v1/importaciones/mapeo |
| **Transformación creada** | `importacion:transformacion:{id}` | POST /v1/importaciones/transformaciones |
| **Batch procesado** | `importacion:batch:{id}`, `importacion:progreso:{id}`, `importacion:estadisticas:{id}` | Batch completado |
| **Registro procesado** | `importacion:registro:{id}`, `importacion:progreso:{id}` | Registro completado |
| **Circuit breaker activado** | `circuit_breaker:{servicio}` | Automático por fallos |
| **Progreso actualizado** | `importacion:progreso:{id}`, `progreso_dashboard:{tenant}` | Cada lote procesado |
| **Error detectado** | `errores_cache:{importacion_id}` | Error detectado |
| **Duplicado detectado** | `duplicados_cache:{importacion_id}` | Duplicado detectado |

### 7.4. Circuit Breaker State en Redis

```json
{
  "key": "circuit_breaker:UMA05",
  "value": {
    "state": "OPEN",
    "failure_count": 7,
    "last_failure": "2026-12-26T14:30:00Z",
    "opened_at": "2026-12-26T14:30:05Z",
    "threshold": 5,
    "timeout_ms": 30000,
    "reset_timeout_ms": 60000,
    "fallback_activated": true,
    "fallback_type": "DeteccionLocal"
  },
  "ttl": 60
}
```

---

## 8. Modelo de Datos para Storage (S3 WORM)

### 8.1. Estructura de Buckets y Objetos

**Bucket Principal:** `hayate-worm-uma-importaciones`

**Estructura de Keys:**

```
s3://hayate-worm-uma-importaciones/
├── {tenant_id}/
│   └── importaciones/
│       └── {importacion_id}/
│           ├── archivo/
│           │   └── {fecha_subida}_{actor_did}.{extension} (cifrado)
│           ├── mapeo/
│           │   └── {fecha_creacion}_{actor_did}.json
│           ├── transformacion/
│           │   └── {fecha_creacion}_{actor_did}.{lenguaje} (cifrado)
│           ├── lotes/
│           │   └── {batch_id}/
│           │       ├── datos.json
│           │       ├── checkpoint.json
│           │       └── resultados.json
│           ├── registros/
│           │   └── {registro_id}/
│           │       ├── datos_legacy.json (cifrado)
│           │       ├── datos_transformados.json
│           │       └── resultado_validacion.json
│           ├── errores/
│           │   └── {error_id}.json
│           ├── reportes/
│           │   ├── estadisticas/
│           │   │   └── {fecha_generacion}_{actor_did}.json
│           │   ├── simulacion/
│           │   │   └── {fecha_generacion}_{actor_did}.json
│           │   ├── errores/
│           │   │   └── {fecha_generacion}_{actor_did}.json
│           │   ├── duplicados/
│           │   │   └── {fecha_generacion}_{actor_did}.json
│           │   └── fallbacks/
│           │       └── {fecha_generacion}_{actor_did}.json
│           ├── logs/
│           │   └── {fecha_log}_{actor_did}.json
│           ├── checkpoints/
│           │   └── {batch_id}_{fecha_creacion}.json
│           └── audit/
│               └── {fecha_audit}_{actor_did}.json
├── {tenant_id}/
│   └── audit/
│       └── export/
│           ├── {fecha_export}_json.json
│           └── {fecha_export}_pdf.pdf
├── _ltv_archives/
│   └── {year}/
│       └── {month}/
│           └── {ltv_archive_id}.json
└── _system/
    └── {config, logs, etc.}
```

### 8.2. Metadata de Objetos S3

| Metadata Key | Descripción | Ejemplo |
|--------------|-------------|---------|
| `x-amz-meta-importacion-id` | ID de la importación | `550e8400-e29b-41d4-a716-446655440000` |
| `x-amz-meta-archivo-id` | ID del archivo legacy | `660e8400-e29b-41d4-a716-446655440001` |
| `x-amz-meta-mapeo-id` | ID del mapeo | `770e8400-e29b-41d4-a716-446655440002` |
| `x-amz-meta-transformacion-id` | ID de transformación | `880e8400-e29b-41d4-a716-446655440003` |
| `x-amz-meta-batch-id` | ID del lote | `990e8400-e29b-41d4-a716-446655440004` |
| `x-amz-meta-registro-id` | ID del registro | `aa0e8400-e29b-41d4-a716-446655440005` |
| `x-amz-meta-tenant-id` | ID del tenant | `tenant-123-uuid` |
| `x-amz-meta-actor-did` | DID del actor | `did:hayate:dms-789` |
| `x-amz-meta-tipo-documento` | Tipo de documento | `archivo`, `mapeo`, `transformacion`, `lote`, `registro`, `error`, `reporte`, `log`, `checkpoint`, `audit` |
| `x-amz-meta-formato` | Formato del archivo | `CSV`, `Excel`, `JSON`, `XML`, `Legacy` |
| `x-amz-meta-checksum` | Checksum SHA-256 | `abc123def456...` |
| `x-amz-meta-encrypted` | Si está cifrado | `true` |
| `x-amz-meta-ltv-archive-ref` | Referencia al LTV Archive | `ltv-archive-ref-123` |
| `x-amz-meta-modo-importacion` | Modo de importación | `Completo`, `Incremental`, `DryRun` |
| `x-amz-retention-mode` | Modo de retención | `COMPLIANCE` |
| `x-amz-retention-date` | Fecha de retención | `2046-12-26T14:30:00Z` |

### 8.3. Bucket Policies

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyNonHTTPS",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:*",
      "Resource": [
        "arn:aws:s3:::hayate-worm-uma-importaciones",
        "arn:aws:s3:::hayate-worm-uma-importaciones/*"
      ],
      "Condition": {
        "Bool": {
          "aws:SecureTransport": "false"
        }
      }
    },
    {
      "Sid": "RequireObjectLock",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::hayate-worm-uma-importaciones/*",
      "Condition": {
        "StringNotEquals": {
          "s3:x-amz-object-lock-mode": "COMPLIANCE"
        }
      }
    },
    {
      "Sid": "RequireRetentionDate",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::hayate-worm-uma-importaciones/*",
      "Condition": {
        "DateLessThan": {
          "s3:x-amz-object-lock-retain-until-date": "2046-12-31T23:59:59Z"
        }
      }
    },
    {
      "Sid": "RequireEncryptionForLegacy",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::hayate-worm-uma-importaciones/*/archivo/*",
      "Condition": {
        "StringNotEquals": {
          "s3:x-amz-meta-encrypted": "true"
        }
      }
    },
    {
      "Sid": "RequireEncryptionForTransformaciones",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::hayate-worm-uma-importaciones/*/transformacion/*",
      "Condition": {
        "StringNotEquals": {
          "s3:x-amz-meta-encrypted": "true"
        }
      }
    },
    {
      "Sid": "DenyAccessToLegacyWithoutDPORole",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::hayate-worm-uma-importaciones/*/archivo/*",
      "Condition": {
        "StringNotLike": {
          "aws:PrincipalTag/role": ["uma_dpo_role", "uma_audit_role"]
        }
      }
    }
  ]
}
```

---

## 9. Estrategias de Particionamiento y Escalabilidad

### 9.1. Particionamiento de Tablas

**Estrategia:** Particionamiento por `tenant_id` para aislamiento de datos y performance.

```sql
-- Ejemplo de particionamiento para uma.importaciones
CREATE TABLE uma.importaciones (
    -- ... columnas ...
) PARTITION BY LIST (tenant_id);

-- Particiones automáticas basadas en tenant_id
-- (Se crea una partición por cada tenant)

-- Particionamiento por fecha para audit trail
CREATE TABLE uma.audit_entries (
    -- ... columnas ...
) PARTITION BY RANGE (fecha);

-- Particiones mensuales para audit trail
CREATE TABLE uma.audit_entries_y2026m01 PARTITION OF uma.audit_entries
    FOR VALUES FROM ('2026-01-01') TO ('2026-02-01');
CREATE TABLE uma.audit_entries_y2026m02 PARTITION OF uma.audit_entries
    FOR VALUES FROM ('2026-02-01') TO ('2026-03-01');
-- ... etc.

-- Particionamiento por estado para jobs de reintento
CREATE TABLE uma.jobs_reintento (
    -- ... columnas ...
) PARTITION BY LIST (estado);

CREATE TABLE uma.jobs_reintento_pendientes PARTITION OF uma.jobs_reintento
    FOR VALUES IN ('Pendiente');
CREATE TABLE uma.jobs_reintento_ejecutando PARTITION OF uma.jobs_reintento
    FOR VALUES IN ('Ejecutando');
CREATE TABLE uma.jobs_reintento_completados PARTITION OF uma.jobs_reintento
    FOR VALUES IN ('Completado');
CREATE TABLE uma.jobs_reintento_fallidos PARTITION OF uma.jobs_reintento
    FOR VALUES IN ('Fallido');

-- Particionamiento por formato para archivos legacy
CREATE TABLE uma.archivos_legacy (
    -- ... columnas ...
) PARTITION BY LIST (formato);

CREATE TABLE uma.archivos_legacy_csv PARTITION OF uma.archivos_legacy
    FOR VALUES IN ('CSV');
CREATE TABLE uma.archivos_legacy_excel PARTITION OF uma.archivos_legacy
    FOR VALUES IN ('Excel');
CREATE TABLE uma.archivos_legacy_json PARTITION OF uma.archivos_legacy
    FOR VALUES IN ('JSON');
CREATE TABLE uma.archivos_legacy_xml PARTITION OF uma.archivos_legacy
    FOR VALUES IN ('XML');
CREATE TABLE uma.archivos_legacy_propietario PARTITION OF uma.archivos_legacy
    FOR VALUES IN ('Legacy');
```

### 9.2. Estrategias de Escalabilidad

| Estrategia | Descripción | Aplicación en UC07 |
|------------|-------------|-------------------|
| **Read Replicas** | Réplicas de lectura para queries | Consultas de audit trail y reportes |
| **Connection Pooling** | PgBouncer para manejar conexiones | API Gateway → PostgreSQL |
| **Sharding** | Particionamiento horizontal por tenant | Multi-tenant architecture |
| **Caching** | Redis para datos frecuentes | Importaciones, mapeos, progreso, dashboard |
| **Archiving** | Mover datos antiguos a cold storage | Audit trail > 2 años |
| **Event Sourcing** | Event Store para audit trail | KIZUSHI WORM |
| **Batch Processing** | Procesamiento batch para jobs | Jobs de reintento, notificaciones diferidas |
| **GPU Scaling** | Escalado de GPU para scripts custom | Sandbox de transformaciones |

### 9.3. Estrategia de Archiving

| Tipo de Dato | Retención Activa | Archivado | Eliminación |
|--------------|------------------|-----------|-------------|
| **Importaciones activas** | Permanente | N/A | Nunca (soft delete) |
| **Importaciones canceladas** | 2 años | 10 años | Auto |
| **Reportes permanentes** | Permanente | N/A | Nunca |
| **Reportes temporales** | 30 días | 10 años | Auto |
| **Logs de importación** | Permanente | N/A | Nunca |
| **Archivos legacy** | 2 años | Permanente | Auto |
| **Mapeos de campos** | Permanente | N/A | Nunca (soft delete) |
| **Transformaciones custom** | 2 años | 7 años | Auto |
| **Jobs reintento completados** | 30 días | 1 año | Auto |
| **Checkpoints** | 7 días | 30 días | Auto |
| **Progreso** | 30 días | 1 año | Auto |
| **Estadísticas** | Permanente | N/A | Nunca |
| **Audit trail** | 2 años | Permanente | Nunca (append-only) |
| **LTV Archives** | Permanente | N/A | Nunca |
| **Cache Redis** | 5 minutos | N/A | Auto (TTL) |
| **Eventos Kafka** | 30 días | N/A | Auto (retention policy) |

---

## 10. Data Lineage y Trazabilidad

### 10.1. Flujo de Datos

```plantuml
@startuml UC07_Data_Lineage
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Data Lineage — UC07: Importación Masiva de Equinos Legacy (疾風)

rectangle "📥 Fuentes de Datos" {
    rectangle "DMS\n(WebForm)" as DMS
    rectangle "Admin\n(WebForm)" as Admin
    rectangle "Validador\n(WebForm)" as Validador
    rectangle "Sistemas Legacy\n(Archivos)" as Legacy
    rectangle "UMA-03\n(Eventos)" as UMA03
    rectangle "UMA-04\n(Eventos)" as UMA04
    rectangle "UMA-05\n(Eventos)" as UMA05
}

rectangle "🔄 Procesamiento" {
    rectangle "API Gateway\n(Validación)" as API
    rectangle "UMA Engine\n(Importación + Transformación + Validación)" as UMA
    rectangle "Migration Services\n(Parseo + Transformación)" as Migration
    rectangle "Job Services\n(Procesamiento Async)" as Jobs
    rectangle "Checkpoint Services\n(Recovery)" as Checkpoint
    rectangle "Fallback Manager\n(3 fallbacks)" as FallbackMgr
}

rectangle "📊 Almacenamiento" {
    database "PostgreSQL\n(Datos Maestros)" as PG
    database "Redis\n(Cache + Circuit Breakers + Locks + Checkpoints)" as Redis
    database "S3 WORM\n(Archivos Legacy + Scripts + LTV)" as S3
    database "Kafka\n(Eventos)" as Kafka
    database "KIZUSHI\n(Audit Trail)" as KIZUSHI
}

rectangle "📤 Consumidores" {
    rectangle "OMOTE\n(Portal Público)" as OMOTE
    rectangle "NOTIFY\n(Notificaciones)" as NOTIFY
    rectangle "UMA-03/04/05\n(Integración bidireccional)" as UMA_Out
    rectangle "SENASA\n(Notificación oficial)" as SENASA_Out
    rectangle "Stud Books\n(Notificación oficial)" as StudBook_Out
}

DMS --> API : "Datos de importación"
Admin --> API : "Supervisión"
Validador --> API : "Resoluciones"
Legacy --> API : "Archivos legacy"
API --> UMA : "Validated Command"
UMA --> Migration : "Parseo + Transformación"
UMA --> Jobs : "Procesamiento async"
UMA --> Checkpoint : "Checkpoints"
UMA --> FallbackMgr : "Fallbacks"
Migration --> Legacy : "Lee archivos"
Jobs --> Redis : "Queue management"
Checkpoint --> Redis : "Checkpoint storage"
UMA --> PG : "INSERT/UPDATE importaciones, batches, registros, errores, logs, reportes, mapeos, transformaciones, equinos importados, archivos, checkpoints, jobs, progreso, estadísticas"
UMA --> Redis : "Cache + circuit breakers + locks + checkpoints"
UMA --> Kafka : "Publish Events"
Kafka --> KIZUSHI : "Seal with PQC"
Kafka --> OMOTE : "Consume Event"
Kafka --> NOTIFY : "Consume Event"
Kafka --> UMA_Out : "Consume Event"
UMA --> S3 : "Store archivos legacy + scripts + LTV"
UMA --> SENASA : "Notificar importación"
UMA --> StudBook : "Notificar registro"
SENASA --> UMA : "Confirmación"
StudBook --> UMA : "Confirmación"

note right of UMA
  **UC con más dependencias regulatorias/éticas:**
  - 9 dependencias críticas/altas
  - Migración masiva
  - Procesamiento asíncrono
  - Rollback transaccional
  - 3 fallbacks
end note

note right of Migration
  **Migration Services:**
  - Parseo multi-formato
  - Transformación legacy → HAYATE
  - Validación masiva
end note

note right of Jobs
  **Job Services:**
  - Procesamiento asíncrono
  - Batch processing
  - Retry con backoff
end note

note right of Checkpoint
  **Checkpoint Services:**
  - Recovery points
  - Distributed locks
  - Progress tracking
end note

@enduml
```

### 10.2. Matriz de Data Lineage

| Dato | Origen | Transformación | Destino | Retención | Sensibilidad |
|------|--------|----------------|---------|-----------|--------------|
| **Archivos legacy** | DMS/Validador | Cifrado AES-256-GCM | PostgreSQL + S3 | Permanente | 🔴 Crítico |
| **Mapeos de campos** | DMS | Validación | PostgreSQL | Permanente | 🟡 Confidencial |
| **Transformaciones custom** | DMS | Cifrado AES-256-GCM + validación sandbox | PostgreSQL + S3 | 2 años | 🔴 Crítico |
| **Datos parseados** | Migration Services | Parseo multi-formato | PostgreSQL | Permanente | 🟠 Restringido |
| **Datos transformados** | Migration Services | Transformación legacy → HAYATE | PostgreSQL | Permanente | 🟠 Restringido |
| **Datos validados** | DataValidator | Validación masiva | PostgreSQL | Permanente | 🟠 Restringido |
| **Duplicados detectados** | UMA-05 | Detección en bulk | PostgreSQL | Permanente | 🟠 Restringido |
| **IDs asignados** | UMA-04 | Asignación en bulk | PostgreSQL | Permanente | 🟢 Público |
| **Lotes procesados** | BatchProcessor | Procesamiento por lotes | PostgreSQL | Permanente | 🟠 Restringido |
| **Checkpoints** | CheckpointManager | Guardado de estado | PostgreSQL + Redis | 7 días | 🟡 Confidencial |
| **Jobs de reintento** | JobScheduler | Programación + ejecución | PostgreSQL | 30 días | 🟡 Confidencial |
| **Progreso** | ProgressTracker | Tracking en tiempo real | PostgreSQL + Redis | 30 días | 🟢 Público |
| **Estadísticas** | StatisticsCalculator | Cálculo de métricas | PostgreSQL | Permanente | 🟢 Público |
| **Reportes** | ReportGenerator | Generación + exportación | PostgreSQL + S3 | Permanente | 🟢 Público |
| **Errores** | ErrorManager | Detección + clasificación | PostgreSQL | 2 años | 🟡 Confidencial |
| **Logs de importación** | AuditTrailManager | Append-only + PQC | PostgreSQL + KIZUSHI | Permanente | 🔴 Crítico |
| **Audit trail** | Todos los componentes | Append-only + PQC | PostgreSQL + KIZUSHI | Permanente | 🔴 Crítico |
| **LTV Archives** | KIZUSHI | PQC + LTV | S3 WORM | Permanente | 🔴 Crítico |
| **Circuit breaker state** | Sistema | Monitoreo + state management | Redis | 60s (TTL) | 🟢 Público |
| **Eventos de dominio** | Todos los componentes | CloudEvents | Kafka, KIZUSHI | 30 días (Kafka), Permanente (KIZUSHI) | 🟠 Restringido |
| **Equinos importados** | Sistema | Creación desde datos legacy | PostgreSQL | Permanente | 🟠 Restringido |
| **Notificaciones SENASA** | Sistema | Envío + confirmación | PostgreSQL (append-only) | 2 años | 🟠 Restringido |
| **Notificaciones stud books** | Sistema | Envío + confirmación | PostgreSQL | 2 años | 🟢 Público |

### 10.3. Consideraciones de Privacidad en Data Lineage

| Flujo | Datos Personales | Nivel | Controles |
|-------|------------------|-------|-----------|
| **Archivos legacy → PostgreSQL + S3** | Datos legacy completos | 🔴 Crítico | Cifrado AES-256-GCM, RLS, GDPR Art. 25 |
| **Mapeos → PostgreSQL** | Configuración de mapeo | 🟡 Confidencial | Access control |
| **Transformaciones → PostgreSQL + S3** | Scripts custom | 🔴 Crítico | Cifrado AES-256-GCM, sandbox validation |
| **Datos parseados → PostgreSQL** | Datos extraídos | 🟠 Restringido | Encryption at rest, access control |
| **Datos transformados → PostgreSQL** | Datos transformados | 🟠 Restringido | Encryption at rest, access control |
| **Duplicados → PostgreSQL** | Datos de duplicados | 🟠 Restringido | Access control |
| **IDs → PostgreSQL** | IDs asignados | 🟢 Público | Access control |
| **Lotes → PostgreSQL** | Datos de lotes | 🟠 Restringido | Access control |
| **Checkpoints → PostgreSQL + Redis** | Estado de lotes | 🟡 Confidencial | Access control |
| **Jobs → PostgreSQL** | Datos de jobs | 🟡 Confidencial | Access control |
| **Progreso → PostgreSQL + Redis** | Progreso de importación | 🟢 Público | Access control |
| **Estadísticas → PostgreSQL** | Estadísticas de importación | 🟢 Público | Access control |
| **Reportes → PostgreSQL + S3** | Reportes estadísticos | 🟢 Público | Publication Firewall |
| **Errores → PostgreSQL** | Errores detectados | 🟡 Confidencial | Access control |
| **Logs → PostgreSQL** | Logs de importación | 🔴 Crítico | Append-only, PQC + LTV |
| **Audit trail → PostgreSQL** | Todos los cambios | 🔴 Crítico | Append-only, PQC + LTV |
| **Eventos → Kafka** | Eventos de dominio | 🟠 Restringido | PII masking in logs |
| **LTV Archives → S3 WORM** | Eventos sellados | 🔴 Crítico | PQC signatures, WORM storage |
| **Equinos importados → PostgreSQL** | Equinos creados | 🟠 Restringido | Encryption at rest, access control |
| **Notificaciones SENASA → PostgreSQL** | Notificaciones | 🟠 Restringido | Encryption at rest |
| **Notificaciones stud books → PostgreSQL** | Notificaciones | 🟢 Público | Access control |

---

## 11. Seguridad y Privacidad de Datos

### 11.1. Row Level Security (RLS)

**Políticas implementadas:**

```sql
-- RLS para importaciones
ALTER TABLE uma.importaciones ENABLE ROW LEVEL SECURITY;
CREATE POLICY importaciones_tenant_isolation ON uma.importaciones
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID)
    WITH CHECK (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- RLS para batches
ALTER TABLE uma.importacion_batches ENABLE ROW LEVEL SECURITY;
CREATE POLICY batches_tenant_isolation ON uma.importacion_batches
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- RLS para registros
ALTER TABLE uma.importacion_registros ENABLE ROW LEVEL SECURITY;
CREATE POLICY registros_tenant_isolation ON uma.importacion_registros
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- RLS para errores
ALTER TABLE uma.importacion_errores ENABLE ROW LEVEL SECURITY;
CREATE POLICY errores_tenant_isolation ON uma.importacion_errores
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- RLS para logs (acceso restringido por GDPR Art. 25)
ALTER TABLE uma.importacion_logs ENABLE ROW LEVEL SECURITY;
CREATE POLICY logs_tenant_isolation ON uma.importacion_logs
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

CREATE POLICY logs_audit_access ON uma.importacion_logs
    FOR SELECT
    TO uma_audit_role
    USING (TRUE);

-- RLS para reportes
ALTER TABLE uma.importacion_reportes ENABLE ROW LEVEL SECURITY;
CREATE POLICY reportes_tenant_isolation ON uma.importacion_reportes
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- RLS para mapeos
ALTER TABLE uma.mapeo_campos ENABLE ROW LEVEL SECURITY;
CREATE POLICY mapeo_tenant_isolation ON uma.mapeo_campos
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- RLS para transformaciones (acceso restringido)
ALTER TABLE uma.transformaciones_custom ENABLE ROW LEVEL SECURITY;
CREATE POLICY transformacion_tenant_isolation ON uma.transformaciones_custom
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

CREATE POLICY transformacion_security_access ON uma.transformaciones_custom
    FOR SELECT
    TO uma_security_role
    USING (TRUE);

-- RLS para equinos importados
ALTER TABLE uma.equinos_importados ENABLE ROW LEVEL SECURITY;
CREATE POLICY equinos_importados_tenant_isolation ON uma.equinos_importados
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- RLS para archivos legacy (acceso restringido por GDPR Art. 25)
ALTER TABLE uma.archivos_legacy ENABLE ROW LEVEL SECURITY;
CREATE POLICY archivos_tenant_isolation ON uma.archivos_legacy
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

CREATE POLICY archivos_dpo_access ON uma.archivos_legacy
    FOR SELECT
    TO uma_dpo_role
    USING (TRUE);

-- RLS para checkpoints
ALTER TABLE uma.checkpoints_importacion ENABLE ROW LEVEL SECURITY;
CREATE POLICY checkpoints_tenant_isolation ON uma.checkpoints_importacion
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- RLS para jobs
ALTER TABLE uma.jobs_reintento ENABLE ROW LEVEL SECURITY;
CREATE POLICY jobs_tenant_isolation ON uma.jobs_reintento
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- RLS para progreso
ALTER TABLE uma.progreso_importacion ENABLE ROW LEVEL SECURITY;
CREATE POLICY progreso_tenant_isolation ON uma.progreso_importacion
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- RLS para estadísticas
ALTER TABLE uma.estadisticas_importacion ENABLE ROW LEVEL SECURITY;
CREATE POLICY estadisticas_tenant_isolation ON uma.estadisticas_importacion
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- RLS para audit entries
ALTER TABLE uma.audit_entries ENABLE ROW LEVEL SECURITY;
CREATE POLICY audit_entries_tenant_isolation ON uma.audit_entries
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

CREATE POLICY audit_entries_audit_access ON uma.audit_entries
    FOR SELECT
    TO uma_audit_role
    USING (TRUE);

-- Aplicar RLS forzado
ALTER TABLE uma.importaciones FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.importacion_batches FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.importacion_registros FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.importacion_errores FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.importacion_logs FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.importacion_reportes FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.mapeo_campos FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.transformaciones_custom FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.equinos_importados FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.archivos_legacy FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.checkpoints_importacion FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.jobs_reintento FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.progreso_importacion FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.estadisticas_importacion FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.audit_entries FORCE ROW LEVEL SECURITY;
```

### 11.2. Encriptación de Datos

| Tipo de Dato | Método de Encriptación | Clave | Ubicación |
|--------------|----------------------|-------|-----------|
| **Datos legacy en PostgreSQL** | AES-256-GCM (column-level) | KMS managed key | Server-side |
| **Scripts custom en PostgreSQL** | AES-256-GCM (column-level) | KMS managed key | Server-side |
| **Archivos legacy en S3** | SSE-S3 + ZKP | AWS managed key + ZKP | S3 WORM |
| **Scripts custom en S3** | SSE-S3 | AWS managed key | S3 WORM |
| **Reportes en S3** | SSE-S3 + PQC signatures | AWS managed key + PQC | S3 WORM |
| **LTV Archives en S3** | PQC signatures + LTV | HSM managed key | S3 WORM |
| **Datos en tránsito** | TLS 1.3 | Certificate managed | Network |
| **Cache en Redis** | No encriptado (red privada) | — | Redis cluster |
| **Backups** | AES-256 | KMS managed key | S3 Glacier |
| **Checkpoints en Redis** | No encriptado (red privada) | — | Redis cluster |
| **Jobs en Redis** | No encriptado (red privada) | — | Redis cluster |
| **Progreso en Redis** | No encriptado (red privada) | — | Redis cluster |

### 11.3. Data Masking para Perfiles Públicos

**Vista con masking:**

```sql
CREATE VIEW uma.importaciones_public_profile AS
SELECT 
    i.id,
    i.estado,
    i.activo,
    i.created_at,
    a.nombre AS archivo_nombre,
    a.formato,
    -- Sanitización de checksum (mostrar solo primeros 8 caracteres)
    CONCAT(LEFT(a.checksum, 8), '...') AS archivo_checksum_sanitizado,
    m.nombre AS mapeo_nombre,
    p.total_registros,
    p.registros_procesados,
    p.porcentaje,
    e.registros_exitosos,
    e.registros_fallidos,
    e.registros_duplicados
FROM uma.importaciones i
LEFT JOIN uma.archivos_legacy a ON i.archivo_id = a.id
LEFT JOIN uma.mapeo_campos m ON i.mapeo_id = m.id
LEFT JOIN uma.progreso_importacion p ON i.id = p.importacion_id
LEFT JOIN uma.estadisticas_importacion e ON i.id = e.importacion_id
WHERE i.deleted_at IS NULL
  AND i.activo = TRUE;

-- Grants para perfil público
GRANT SELECT ON uma.importaciones_public_profile TO PUBLIC;
REVOKE ALL ON uma.importaciones FROM PUBLIC;
REVOKE ALL ON uma.archivos_legacy FROM PUBLIC;
REVOKE ALL ON uma.transformaciones_custom FROM PUBLIC;
REVOKE ALL ON uma.importacion_logs FROM PUBLIC;
```

### 11.4. Políticas de Retención de Datos

| Tipo de Dato | Retención Activa | Archivado | Eliminación | Base Legal |
|--------------|------------------|-----------|-------------|------------|
| **Importaciones activas** | Permanente | N/A | Nunca (soft delete) | ISO 11784/11785, UELN |
| **Importaciones canceladas** | 2 años | 10 años | Auto | Ley 14.346 |
| **Reportes permanentes** | Permanente | N/A | Nunca | Ley 14.346 |
| **Reportes temporales** | 30 días | 10 años | Auto | Ley 14.346 |
| **Logs de importación** | Permanente | N/A | Nunca (append-only) | UELN Standard |
| **Archivos legacy** | 2 años | Permanente | Auto | GDPR Art. 25 |
| **Transformaciones custom** | 2 años | 7 años | Auto | ISO 27001 |
| **Mapeos de campos** | Permanente | N/A | Nunca (soft delete) | UELN Standard |
| **Lotes procesados** | Permanente | N/A | Nunca | UELN Standard |
| **Registros procesados** | Permanente | N/A | Nunca | UELN Standard |
| **Checkpoints** | 7 días | 30 días | Auto | Performance |
| **Jobs reintento completados** | 30 días | 1 año | Auto | Performance |
| **Progreso** | 30 días | 1 año | Auto | Performance |
| **Estadísticas** | Permanente | N/A | Nunca | UELN Standard |
| **Errores** | 2 años | 7 años | Auto | ISO 27001 |
| **Audit trail** | 2 años | Permanente | Nunca (append-only) | ISO 27001, SOC 2 |
| **LTV Archives** | Permanente | N/A | Nunca | RFC 3126 |
| **Circuit breaker state** | 60s (TTL) | N/A | Auto (TTL) | Performance |
| **Cache Redis** | 5 minutos | N/A | Auto (TTL) | Performance |
| **Eventos Kafka** | 30 días | N/A | Auto (retention policy) | Performance |
| **Equinos importados** | Permanente | N/A | Nunca | UELN Standard |
| **Notificaciones SENASA** | 2 años | Permanente | Auto (append-only) | SENASA Res. 211/2019 |
| **Notificaciones stud books** | 2 años | 7 años | Auto | UELN Standard |

### 11.5. Controles de Privacidad Específicos de UC07

| Control | Implementación | Tabla/Campo Afectado |
|---------|----------------|---------------------|
| **Soft delete preservado** | Campos `deleted_at` + `activo` | `importaciones`, `mapeo_campos` |
| **Audit trail append-only** | Triggers de prevención | `importacion_logs`, `audit_entries`, `archivos_legacy` |
| **Legacy data protection** | AES-256-GCM + ZKP + access control | `archivos_legacy.datos_cifrados` |
| **Script encryption** | AES-256-GCM | `transformaciones_custom.script` |
| **Sandbox validation** | Validación en sandbox aislado | `transformaciones_custom.sandbox_config` |
| **Publication Firewall** | Vista con masking | `importaciones_public_profile`, `archivos_legacy_public` |
| **Optimistic locking** | Campo `version` | `importaciones`, `mapeo_campos`, `transformaciones_custom` |
| **Circuit breaker state** | Redis cache | `circuit_breaker:{servicio}` |
| **Data minimization** | Solo campos necesarios | Todos los campos opcionales |
| **Purpose limitation** | Solo para migración | Todos los campos |
| **Audit trail inmutable** | Append-only + PQC | `importacion_logs`, `audit_entries`, KIZUSHI WORM |
| **Regulatory notifications** | Encryption in transit | SENASA, Stud Book APIs |
| **Consent tracking** | Append-only + versionado | `importacion_logs` |
| **Foto privacy** | Cifrado + access control | `archivos_legacy.datos_cifrados` |
| **ZKP for legacy data** | Zero-Knowledge Proofs | `archivos_legacy` |

---

## 12. Evolución del Esquema (Schema Migration)

### 12.1. Estrategia de Migración

**Herramienta:** Flyway o Liquibase

**Convención de nombres:**

```
V{version}__{description}.sql
```

**Ejemplo:**

```
V1__create_uma_schema.sql (existente)
V59__create_importaciones_table.sql
V60__create_importacion_batches_table.sql
V61__create_importacion_registros_table.sql
V62__create_importacion_errores_table.sql
V63__create_importacion_logs_table.sql
V64__create_importacion_reportes_table.sql
V65__create_mapeo_campos_table.sql
V66__create_transformaciones_custom_table.sql
V67__create_equinos_importados_table.sql
V68__create_archivos_legacy_table.sql
V69__create_checkpoints_importacion_table.sql
V70__create_jobs_reintento_table.sql
V71__create_progreso_importacion_table.sql
V72__create_estadisticas_importacion_table.sql
V73__add_rls_policies_uc07.sql
V74__add_append_only_triggers.sql
V75__add_optimistic_locking_triggers.sql
V76__add_state_transition_triggers.sql
V77__add_encryption_triggers.sql
V78__create_public_views_uc07.sql
V79__insert_initial_data.sql
```

### 12.2. Ejemplo de Migration Script

```sql
-- V59__create_importaciones_table.sql

-- Crear tabla principal de importaciones
CREATE TABLE uma.importaciones (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    archivo_id UUID NOT NULL REFERENCES uma.archivos_legacy(id) ON DELETE CASCADE,
    mapeo_id UUID NOT NULL REFERENCES uma.mapeo_campos(id),
    transformacion_id UUID REFERENCES uma.transformaciones_custom(id),
    configuracion JSONB NOT NULL,
    estado uma.estado_importacion_enum NOT NULL DEFAULT 'Iniciada',
    tenant_id UUID NOT NULL,
    version INTEGER NOT NULL DEFAULT 1,
    activo BOOLEAN NOT NULL DEFAULT TRUE,
    deleted_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    CONSTRAINT chk_importaciones_configuracion CHECK (
        jsonb_typeof(configuracion) = 'object' AND
        configuracion ? 'modo' AND
        configuracion ? 'tamañoLote' AND
        configuracion ? 'detectarDuplicados' AND
        configuracion ? 'asignarIDs'
    ),
    CONSTRAINT chk_importaciones_configuracion_modo CHECK (
        configuracion->>'modo' IN ('Completo', 'Incremental', 'DryRun')
    ),
    CONSTRAINT chk_importaciones_configuracion_tamaño CHECK (
        (configuracion->>'tamañoLote')::INTEGER > 0 AND
        (configuracion->>'tamañoLote')::INTEGER <= 10000
    ),
    CONSTRAINT chk_importaciones_soft_delete CHECK (
        (deleted_at IS NULL AND activo = TRUE) OR
        (deleted_at IS NOT NULL AND activo = FALSE)
    )
);

-- Índices
CREATE INDEX idx_importaciones_archivo ON uma.importaciones(archivo_id);
CREATE INDEX idx_importaciones_mapeo ON uma.importaciones(mapeo_id);
CREATE INDEX idx_importaciones_transformacion ON uma.importaciones(transformacion_id) WHERE transformacion_id IS NOT NULL;
CREATE INDEX idx_importaciones_estado ON uma.importaciones(estado);
CREATE INDEX idx_importaciones_tenant ON uma.importaciones(tenant_id);
CREATE INDEX idx_importaciones_fecha ON uma.importaciones(created_at DESC);

-- RLS
ALTER TABLE uma.importaciones ENABLE ROW LEVEL SECURITY;
CREATE POLICY importaciones_tenant_isolation ON uma.importaciones
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Trigger para updated_at
CREATE TRIGGER importaciones_updated_at
    BEFORE UPDATE ON uma.importaciones
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_importaciones_updated_at();

-- Comentario
COMMENT ON TABLE uma.importaciones IS 'Procesos de importación masiva de equinos legacy (UC07 - Ley 14.346)';
```

### 12.3. Expand/Contract Pattern

Para cambios breaking (ej: agregar columna obligatoria):

1. **Expand:** Agregar nueva columna `nullable`
2. **Migrate:** Copiar datos de columna antigua si aplica
3. **Update Code:** Usar nueva columna en la aplicación
4. **Contract:** Hacer columna `NOT NULL` y eliminar antigua

### 12.4. Versionado de Esquema

| Versión | Fecha | Cambios | Migración Requerida |
|---------|-------|---------|---------------------|
| **1.0** | 2026-09-01 | Schema inicial (UMA-01, UMA-02) | — |
| **2.0** | 2026-10-01 | Agregar `did_definitivo` a `equinos` | Sí (migration script) |
| **3.0** | 2026-10-10 | Crear tabla `historial_estados` | Sí (nueva tabla) |
| **4.0** | 2026-10-10 | Crear tabla `did_migracion` | Sí (nueva tabla) |
| **5.0** | 2026-10-10 | Crear tabla `regularizaciones` | Sí (nueva tabla) |
| **11.0** | 2026-12-16 | Crear tabla `identificadores` con CRUD | Sí (nueva tabla) |
| **12.0** | 2026-12-16 | Crear tabla `historial_identificadores` | Sí (nueva tabla append-only) |
| **13.0** | 2026-12-16 | Crear tabla `organismos_certificadores` | Sí (nueva tabla) |
| **14.0** | 2026-12-16 | Crear tabla `alertas_reverificacion` | Sí (nueva tabla) |
| **15.0** | 2026-12-16 | Crear tabla `solicitudes_reverificacion` | Sí (nueva tabla) |
| **21.0** | 2026-12-16 | Crear tabla `detecciones_duplicados` | Sí (nueva tabla) |
| **22.0** | 2026-12-16 | Crear tabla `cola_revision_duplicados` | Sí (nueva tabla) |
| **23.0** | 2026-12-16 | Crear tabla `revisiones_manuales` | Sí (nueva tabla) |
| **24.0** | 2026-12-16 | Crear tabla `merges_identidades` | Sí (nueva tabla) |
| **25.0** | 2026-12-16 | Crear tabla `desambiguaciones` | Sí (nueva tabla) |
| **26.0** | 2026-12-16 | Crear tabla `ml_models` | Sí (nueva tabla) |
| **27.0** | 2026-12-16 | Crear tabla `ml_metrics` | Sí (nueva tabla append-only) |
| **28.0** | 2026-12-16 | Crear tabla `thresholds` | Sí (nueva tabla) |
| **29.0** | 2026-12-16 | Crear tabla `audit_entries` | Sí (nueva tabla append-only) |
| **30.0** | 2026-12-16 | Crear tabla `feedback_revisores` | Sí (nueva tabla) |
| **31.0** | 2026-12-16 | Crear tabla `features_ml` | Sí (nueva tabla) |
| **32.0** | 2026-12-16 | Agregar RLS policies UC05 | Sí (security) |
| **33.0** | 2026-12-16 | Agregar append-only triggers | Sí (audit) |
| **34.0** | 2026-12-16 | Agregar optimistic locking triggers | Sí (concurrencia) |
| **35.0** | 2026-12-16 | Agregar state transition triggers | Sí (validación) |
| **36.0** | 2026-12-16 | Crear vistas públicas UC05 | Sí (views) |
| **37.0** | 2026-12-16 | Insertar thresholds iniciales | Sí (data) |
| **38.0** | 2026-12-22 | Crear tabla `nacimientos` | Sí (nueva tabla) |
| **39.0** | 2026-12-22 | Crear tabla `certificados_nacimiento` | Sí (nueva tabla) |
| **40.0** | 2026-12-22 | Crear tabla `validaciones_genealogicas` | Sí (nueva tabla) |
| **41.0** | 2026-12-22 | Crear tabla `verificaciones_dna` | Sí (nueva tabla) |
| **42.0** | 2026-12-22 | Crear tabla `genealogias` | Sí (nueva tabla) |
| **43.0** | 2026-12-22 | Crear tabla `tickets_validacion_manual` | Sí (nueva tabla) |
| **44.0** | 2026-12-22 | Crear tabla `jobs_reintento` | Sí (nueva tabla) |
| **45.0** | 2026-12-22 | Crear tabla `consentimientos_dna` | Sí (nueva tabla append-only) |
| **46.0** | 2026-12-22 | Crear tabla `notificaciones_senasa` | Sí (nueva tabla append-only) |
| **47.0** | 2026-12-22 | Crear tabla `notificaciones_stud_books` | Sí (nueva tabla) |
| **48.0** | 2026-12-22 | Crear tabla `ueln_sequence` | Sí (nueva tabla) |
| **49.0** | 2026-12-22 | Crear tabla `codigo_caso_sequence` | Sí (nueva tabla) |
| **50.0** | 2026-12-22 | Actualizar tabla `audit_entries` | Sí (append-only para UC06) |
| **51.0** | 2026-12-22 | Crear tabla `fotos_nacimiento` | Sí (nueva tabla) |
| **52.0** | 2026-12-22 | Agregar RLS policies UC06 | Sí (security) |
| **53.0** | 2026-12-22 | Agregar triggers cifrado DNA | Sí (GDPR Art. 9) |
| **54.0** | 2026-12-22 | Agregar triggers transición estado UC06 | Sí (validación) |
| **55.0** | 2026-12-22 | Crear vistas públicas UC06 | Sí (views) |
| **56.0** | 2026-12-22 | Insertar secuencias iniciales | Sí (data) |
| **57.0** | 2026-12-26 | Crear tabla `importaciones` | Sí (nueva tabla) |
| **58.0** | 2026-12-26 | Crear tabla `importacion_batches` | Sí (nueva tabla) |
| **59.0** | 2026-12-26 | Crear tabla `importacion_registros` | Sí (nueva tabla) |
| **60.0** | 2026-12-26 | Crear tabla `importacion_errores` | Sí (nueva tabla) |
| **61.0** | 2026-12-26 | Crear tabla `importacion_logs` | Sí (nueva tabla append-only) |
| **62.0** | 2026-12-26 | Crear tabla `importacion_reportes` | Sí (nueva tabla) |
| **63.0** | 2026-12-26 | Crear tabla `mapeo_campos` | Sí (nueva tabla) |
| **64.0** | 2026-12-26 | Crear tabla `transformaciones_custom` | Sí (nueva tabla) |
| **65.0** | 2026-12-26 | Crear tabla `equinos_importados` | Sí (nueva tabla) |
| **66.0** | 2026-12-26 | Crear tabla `archivos_legacy` | Sí (nueva tabla) |
| **67.0** | 2026-12-26 | Crear tabla `checkpoints_importacion` | Sí (nueva tabla) |
| **68.0** | 2026-12-26 | Crear tabla `jobs_reintento` | Sí (nueva tabla) |
| **69.0** | 2026-12-26 | Crear tabla `progreso_importacion` | Sí (nueva tabla) |
| **70.0** | 2026-12-26 | Crear tabla `estadisticas_importacion` | Sí (nueva tabla) |
| **71.0** | 2026-12-26 | Agregar RLS policies UC07 | Sí (security) |
| **72.0** | 2026-12-26 | Agregar triggers cifrado legacy | Sí (GDPR Art. 25) |
| **73.0** | 2026-12-26 | Agregar triggers cifrado scripts | Sí (security) |
| **74.0** | 2026-12-26 | Agregar triggers transición estado UC07 | Sí (validación) |
| **75.0** | 2026-12-26 | Crear vistas públicas UC07 | Sí (views) |
| **76.0** | 2026-12-26 | Insertar datos iniciales | Sí (data) |

---

## 13. ADRs de Modelo de Datos

### 13.1. ADR-DM-UC07-001: Tabla `importaciones` como Tabla Principal con Optimistic Locking

- **Estado**: ✅ Accepted
- **Contexto:** UC07 requiere procesamiento masivo de miles/millones de registros, y múltiples DMS pueden intentar procesar la misma importación simultáneamente.
- **Decisión**: Crear tabla `uma.importaciones` como tabla principal con campo `version` para optimistic locking.
- **Consecuencias**:
  - ✅ Prevención de pérdida de actualizaciones
  - ✅ Mejor performance que pessimistic locking
  - ✅ Detección temprana de conflictos
  - ⚠️ Requiere manejo de errores y reintentos
  - ⚠️ Posible frustración de usuario si hay alta contención
  - ⚠️ Necesita rate limiting per importación

### 13.2. ADR-DM-UC07-002: Tablas `importacion_batches` y `importacion_registros` Separadas

- **Estado**: ✅ Accepted
- **Contexto:** Los lotes y registros son procesos distintos con diferentes ciclos de vida.
- **Decisión**: Modelar `importacion_batches` y `importacion_registros` como tablas separadas.
- **Consecuencias**:
  - ✅ Separación clara de responsabilidades
  - ✅ Fácil extensión de tipos de lotes y registros
  - ✅ Audit trail separado para cada proceso
  - ⚠️ Dos tablas que mantener
  - ⚠️ Requiere coordinación entre ambas
  - ⚠️ Necesita timeout handling

### 13.3. ADR-DM-UC07-003: Tabla `archivos_legacy` con Cifrado Automático

- **Estado**: ✅ Accepted
- **Contexto:** Los archivos legacy pueden contener información sensible que requiere protección especial (GDPR Art. 25).
- **Decisión**: Crear tabla `uma.archivos_legacy` con trigger de cifrado automático para datos legacy.
- **Consecuencias**:
  - ✅ Protección automática de datos legacy
  - ✅ Cumplimiento de GDPR Art. 25
  - ✅ Audit trail específico
  - ⚠️ Complejidad de cifrado
  - ⚠️ Overhead de performance
  - ⚠️ Requiere key management

### 13.4. ADR-DM-UC07-004: Tablas Append-Only para Logs y Archivos Legacy

- **Estado**: ✅ Accepted
- **Contexto:** Los logs de importación y archivos legacy deben ser inmutables para compliance legal.
- **Decisión**: Crear tablas `uma.importacion_logs` y `uma.archivos_legacy` como append-only con triggers que prevengan UPDATE y DELETE.
- **Consecuencias**:
  - ✅ Audit trail inmutable
  - ✅ Compliance con ISO 27001 A.12, SOC 2, GDPR Art. 25
  - ✅ Trazabilidad legal completa
  - ⚠️ Storage adicional
  - ⚠️ Complejidad de queries
  - ⚠️ Imposibilidad de corregir errores sin proceso formal de enmienda (insertar nueva fila correctiva)

### 13.5. ADR-DM-UC07-005: Tablas de Checkpoints para Recovery

- **Estado**: ✅ Accepted
- **Contexto:** El procesamiento asíncrono de grandes volúmenes requiere checkpoints para recovery.
- **Decisión**: Crear tabla `uma.checkpoints_importacion` con estados y recovery points.
- **Consecuencias**:
  - ✅ Recovery ante fallos
  - ✅ Progreso preservado
  - ✅ Mejor resiliencia
  - ⚠️ Requiere storage adicional
  - ⚠️ Complejidad de gestión de checkpoints
  - ⚠️ Necesita monitoring de checkpoints

### 13.6. ADR-DM-UC07-006: Tabla `jobs_reintento` para Gestión de Reintentos

- **Estado**: ✅ Accepted
- **Contexto:** UC07 tiene múltiples reintentos programados (notificaciones SENASA, sincronización UMA-04, regularización UMA-03).
- **Decisión**: Crear tabla `uma.jobs_reintento` con estados y exponential backoff.
- **Consecuencias**:
  - ✅ Gestión centralizada de reintentos
  - ✅ Exponential backoff configurable
  - ✅ Audit trail de reintentos
  - ⚠️ Requiere job scheduler
  - ⚠️ Complejidad de manejo de múltiples jobs
  - ⚠️ Necesita monitoring de jobs

### 13.7. ADR-DM-UC07-007: Tabla `transformaciones_custom` con Cifrado Automático

- **Estado**: ✅ Accepted
- **Contexto:** Los scripts custom pueden contener lógica sensible que requiere protección especial.
- **Decisión**: Crear tabla `uma.transformaciones_custom` con trigger de cifrado automático para scripts.
- **Consecuencias**:
  - ✅ Protección automática de scripts
  - ✅ Cumplimiento de seguridad
  - ✅ Audit trail específico
  - ⚠️ Complejidad de cifrado
  - ⚠️ Overhead de performance
  - ⚠️ Requiere key management

### 13.8. ADR-DM-UC07-008: Metadata JSONB para Datos Específicos de Migración

- **Estado**: ✅ Accepted
- **Contexto:** Los datos de migración requieren datos específicos que varían por tipo.
- **Decisión**: Usar columnas `datos_legacy`, `datos_transformados`, `resultado_validacion`, `duplicado_detectado`, `resolucion_duplicado`, `identificadores_asignados`, `configuracion`, `estadisticas`, `errores_por_tipo`, `sandbox_config` JSONB para almacenar datos específicos.
- **Consecuencias**:
  - ✅ Flexibilidad para diferentes tipos de datos
  - ✅ Sin necesidad de múltiples tablas
  - ✅ Fácil extensión a nuevos tipos
  - ⚠️ Requiere validación de schema a nivel de aplicación
  - ⚠️ Queries sobre JSONB pueden ser lentas
  - ⚠️ Necesita documentación clara de schema por tipo

### 13.9. ADR-DM-UC07-009: Circuit Breaker State en Redis

- **Estado**: ✅ Accepted
- **Contexto:** Los APIs de UMA-05, UMA-04, SENASA y Stud Books pueden fallar y necesitan circuit breakers.
- **Decisión**: Almacenar estado de circuit breakers en Redis con TTL de 60 segundos.
- **Consecuencias**:
  - ✅ Estado compartido entre instancias
  - ✅ Rápida lectura/escritura
  - ✅ Auto-expiración con TTL
  - ⚠️ Requiere Redis disponible
  - ⚠️ Posible pérdida de estado si Redis cae
  - ⚠️ Necesita fallback a estado por defecto

### 13.10. ADR-DM-UC07-010: Vistas Públicas con Data Masking

- **Estado**: ✅ Accepted
- **Contexto:** Los perfiles públicos de importaciones no deben revelar PII sensible ni detalles de auditoría.
- **Decisión**: Crear vistas con data masking para perfiles públicos, con grants específicos.
- **Consecuencias**:
  - ✅ Privacidad de datos sensibles
  - ✅ Cumplimiento de GDPR Art. 25
  - ✅ Publication Firewall efectivo
  - ⚠️ Complejidad de mantenimiento de vistas
  - ⚠️ Requiere documentación clara de masking
  - ⚠️ Necesita testing de vistas

---

## 14. Riesgos Específicos

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-DM-UC07-001** | Data leakage entre tenants por fallo de RLS | 2 | 5 | 10 | Testing exhaustivo de políticas RLS + audit | Security Engineer |
| **RISK-DM-UC07-002** | Modificación de tablas append-only | 1 | 5 | 5 | Triggers de prevención + audit de BD | DBA Lead |
| **RISK-DM-UC07-003** | Race condition en gestión concurrente | 3 | 4 | 12 | Optimistic locking + testing | Architect |
| **RISK-DM-UC07-004** | APIs de UMA-05/04 caen durante procesamiento | 3 | 4 | 12 | Circuit breakers + fallbacks + reconciliation job | Integration Lead |
| **RISK-DM-UC07-005** | SENASA API cae durante notificación | 3 | 4 | 12 | Circuit breaker + notificación diferida | Integration Lead |
| **RISK-DM-UC07-006** | Stud Books APIs caen durante notificación | 3 | 4 | 12 | Circuit breaker + notificación diferida | Integration Lead |
| **RISK-DM-UC07-007** | KIZUSHI cae durante sellado | 2 | 5 | 10 | Buffer + retry + DLQ | SRE Lead |
| **RISK-DM-UC07-008** | Datos legacy se filtran | 1 | 5 | 5 | Cifrado + access control + audit | Security Lead |
| **RISK-DM-UC07-009** | Scripts custom maliciosos | 2 | 4 | 8 | Sandbox seguro + validación | Security Lead |
| **RISK-DM-UC07-010** | Secuencia de lotes se corrompe | 1 | 5 | 5 | Locks distribuidos + backup de secuencias | DBA Lead |
| **RISK-DM-UC07-011** | Job de reintento no se ejecuta | 2 | 4 | 8 | Monitoring + alertas + manual fallback | SRE Lead |
| **RISK-DM-UC07-012** | Performance degradation por transacción compleja | 3 | 3 | 9 | Benchmarking continuo + profiling | DBA Lead |
| **RISK-DM-UC07-013** | Schema migration falla en producción | 2 | 5 | 10 | Blue-green deployment + rollback plan | DevOps Lead |
| **RISK-DM-UC07-014** | Checkpoint corrupto tras fallo | 1 | 4 | 4 | Validation de checkpoints + fallback a Idle | SRE Lead |
| **RISK-DM-UC07-015** | Pérdida de progreso en importación | 2 | 4 | 8 | Checkpointing + recovery + audit trail | SRE Lead |

---

## 15. Referencias Cruzadas

### 15.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `04_Initial_Domain_Model.md` (UMA-07) | Entidades y VOs que se mapean a tablas |
| `08_Final_Class_Design.md` (UMA-07) | Clases que implementan el modelo |
| `09_Modern_Artifacts.md` (UMA-07) | Data Flow Diagrams |
| `11_UC_Specific_Security_Threats.md` (UMA-07) | Amenazas a datos |
| `13_Test_Strategy_and_Acceptance.md` (UMA-07) | Tests de modelo de datos |

### 15.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `05_Data_Dictionary.md` | Diccionario de datos global |
| `09_Cryptographic_Standards.md` | Encriptación de datos |
| `10_Privacy_Retention_LegalHold.md` (EPIC) | Políticas de retención |
| `11_Privacy_Framework.md` | Privacidad y consentimiento |
| `Compliance_Framework.md` | Marco regulatorio |

### 15.3. Estándares Externos

| Estándar | Organización | URL | Aplicación |
|----------|--------------|-----|------------|
| **SQL:2016** | ISO/IEC | https://www.iso.org/ | Lenguaje de base de datos |
| **JSON Schema** | IETF | https://json-schema.org/ | Validación de JSON |
| **CloudEvents** | CNCF | https://cloudevents.io/ | Formato de eventos |
| **GDPR** | UE | https://gdpr.eu/ | Protección de datos |
| **GDPR Art. 25** | UE | https://gdpr.eu/article-25 | Privacy by design |
| **Ley 25.326** | Argentina | http://www.sai.gob.ar/ | Protección de datos AR |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **ISO 11784** | ISO | https://www.iso.org/standard/16416.html | Microchips de animales |
| **ISO 11785** | ISO | https://www.iso.org/standard/16417.html | Lectores de microchips |
| **UELN** | WAHO | https://www.waho.org/ | Número de vida universal equino |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Identificación equina Argentina |
| **W3C DID Core** | W3C | https://www.w3.org/TR/did-core/ | Identidad descentralizada |
| **NIST PQC** | NIST | https://csrc.nist.gov/pqc | Criptografía post-cuántica |
| **RFC 3126** | IETF | https://tools.ietf.org/html/rfc3126 | Long-Term Validation |
| **RFC 3161** | IETF | https://tools.ietf.org/html/rfc3161 | Timestamps |
| **ISO 27001** | ISO | https://www.iso.org/standard/27001 | Gestión de seguridad |
| **SOC 2 Type II** | AICPA | https://www.aicpa.org/ | Controles de seguridad |

### 15.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **Database** | PostgreSQL 15+ | Base de datos principal |
| **Migration** | Flyway, Liquibase | Schema migrations |
| **ORM** | Prisma, TypeORM, Sequelize | Object-relational mapping |
| **Validation** | Zod, Joi, Yup | JSON validation |
| **Cache** | Redis 7+ | Caching layer |
| **Storage** | AWS S3 | Document storage |
| **Monitoring** | pg_stat_statements, Datadog | Database monitoring |
| **Security** | AWS KMS, HashiCorp Vault | Key management |
| **Regulatory** | SENASA API, Stud Book API | Validación regulatoria |
| **Circuit Breaker** | Cockatiel, Opossum | Resilience |
| **Job Scheduler** | Bull, Agenda | Periodic tasks |

---

## 16. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-26 | Gastón Ruiz | Creación inicial del modelo de datos específico con 14 tablas nuevas (importaciones, importacion_batches, importacion_registros, importacion_errores, importacion_logs, importacion_reportes, mapeo_campos, transformaciones_custom, equinos_importados, archivos_legacy, checkpoints_importacion, jobs_reintento, progreso_importacion, estadisticas_importacion), 8 enums, ERD, schema PostgreSQL completo con constraints/índices/RLS/triggers append-only/triggers de transición de estado/triggers de cifrado/optimistic locking, JSON Schemas para APIs, 8 CloudEvents Schemas, Redis cache structures, S3 WORM structure, RLS policies, data masking views, retention policies, data lineage, seguridad/privacidad, migración, 10 ADRs y 15 riesgos |

---

## 17. Anexos

- **Anexo A:** Schema PostgreSQL completo (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/schema-uc07.sql`)
- **Anexo B:** JSON Schemas para APIs (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/json-schemas-uc07/`)
- **Anexo C:** CloudEvents Schemas (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/cloudevents-schemas-uc07/`)
- **Anexo D:** Redis Data Structures (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/redis-structures-uc07.md`)
- **Anexo E:** S3 Bucket Policy (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/s3-policy-uc07.json`)
- **Anexo F:** RLS Policies (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/rls-policies-uc07.sql`)
- **Anexo G:** Migration Scripts (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/migrations-uc07/`)
- **Anexo H:** Append-Only Triggers (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/append-only-triggers-uc07.sql`)
- **Anexo I:** Optimistic Locking Triggers (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/optimistic-locking-triggers-uc07.sql`)
- **Anexo J:** State Transition Triggers (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/state-transition-triggers-uc07.sql`)
- **Anexo K:** Encryption Triggers (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/encryption-triggers-uc07.sql`)
- **Anexo L:** Public Views (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/public-views-uc07.sql`)
- **Anexo M:** Data Dictionary Global (`00_Global/G_Gobierno_Documental/05_Data_Dictionary.md`)
- **Anexo N:** PostgreSQL Documentation (`https://www.postgresql.org/docs/`)
- **Anexo O:** JSON Schema Specification (`https://json-schema.org/`)
- **Anexo P:** CloudEvents Specification (`https://cloudevents.io/`)
- **Anexo Q:** GDPR Art. 25 - Privacy by Design (`https://gdpr.eu/article-25`)
- **Anexo R:** Ley 14.346 - Bienestar Animal (`http://www.sai.gob.ar/`)
- **Anexo S:** SENASA Resolución 211/2019 (`https://www.argentina.gob.ar/senasa`)
- **Anexo T:** ISO 11784/11785 - Microchips (`https://www.iso.org/standard/16416.html`)
- **Anexo U:** UELN Standard (WAHO) (`https://www.waho.org/`)
- **Anexo V:** W3C DID Core Specification (`https://www.w3.org/TR/did-core/`)
- **Anexo W:** RFC 3126 - Long-Term Validation (`https://tools.ietf.org/html/rfc3126`)
- **Anexo X:** RFC 3161 - Timestamps (`https://tools.ietf.org/html/rfc3161`)
- **Anexo Y:** ISO 27001 - Security Management (`https://www.iso.org/standard/27001`)
- **Anexo Z:** SOC 2 Type II - Security Controls (`https://www.aicpa.org/`)
- **Anexo AA:** Lista de Formatos Legacy Soportados
- **Anexo AB:** Templates de Mapeo de Campos Predefinidos
- **Anexo AC:** Ejemplos de Transformación Custom
- **Anexo AD:** Procedimiento de Resolución Asistida de Duplicados
- **Anexo AE:** Procedimiento de Rollback Transaccional
- **Anexo AF:** Procedimiento de Recuperación ante Fallos
- **Anexo AG:** Procedimiento de Notificación Diferida
- **Anexo AH:** Procedimiento de Asignación Local de IDs
- **Anexo AI:** Procedimiento de Detección Local de Duplicados

---

<div align="center">
<i>馬 — "Caballo" — El modelo de datos como fundamento del sistema de migración legacy en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-07 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>📊 Este documento contiene el modelo de datos específico del UC UMA-07. Acceso obligatorio para Data Architects, DBAs, Backend Developers, Legal Counsel, Compliance Officers, DPOs y auditores.</i>
</div>