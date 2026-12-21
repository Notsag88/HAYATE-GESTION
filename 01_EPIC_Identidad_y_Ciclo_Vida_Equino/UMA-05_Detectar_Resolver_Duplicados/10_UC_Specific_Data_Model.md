# 10_UC_Specific_Data_Model — Modelo de Datos Específico del UC UMA-05: Detectar y Resolver Duplicados

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-05 — Detectar y Resolver Duplicados  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-16  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Modelo de Datos Específico — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Data Architects, DBAs, Backend Developers, ML Engineers, Ethics Board, Security Engineers, DPOs, Legal Counsel, Compliance Officers y auditores de trazabilidad regulatoria y ética  
> **Estándar de Referencia:** SQL:2016, JSON Schema Draft 2020-12, CloudEvents 1.0.2, ISO 11179 (Metadata Registry), IEEE 7010 (Well-being Metrics for AI), NIST AI RMF, GDPR Art. 22, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, FEI Regulations, Ley 14.346, W3C DID Core  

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

Este **UC-Specific Data Model** define la **estructura de datos exacta** necesaria para implementar el caso de uso **UMA-05: Detectar y Resolver Duplicados**. A diferencia de los UCs anteriores (UMA-01: creación con ID, UMA-02: creación NN, UMA-03: regularización, UMA-04: gestión CRUD), este UC introduce **nuevas entidades específicas** para el proceso de detección y resolución de duplicados, con particularidades críticas:

1. **Detección en dos niveles**: Exacto (score > 0.95) con bloqueo automático + Probable (0.80-0.95) con revisión manual
2. **ML Model como entidad propia** con versionado, métricas, feedback loop y supervisión ética
3. **Revisión humana obligatoria** (GDPR Art. 22 compliance) con KYC validado
4. **Merge atómico** de identidades con preservación de historial
5. **Desambiguación** con feedback al ML Model
6. **Thresholds configurables** por tipo de identificador con ajuste automático
7. **Circuit breakers** con estado en Redis para ML Model y GPU Cluster
8. **Fallback graceful** a reglas heurísticas cuando ML falla
9. **Supervisión ética** por Ethics Board con auditoría periódica
10. **Integración bidireccional** con UMA-01, 02, 03, 04
11. **Audit trail inmutable** con firmas PQC + LTV
12. **6 estados de verificación** del identificador a lo largo de su ciclo de vida
13. **Cumplimiento de estándares** IEEE 7010, NIST AI RMF, ISO 11784/11785, UELN, SENASA Res. 211/2019, FEI Regulations, GDPR Art. 22, Ley 14.346

### 1.2. Propósito

1. **Definir el esquema físico** de PostgreSQL para las entidades de UC05
2. **Especificar contratos de datos** para APIs (JSON Schema) y Eventos (CloudEvents)
3. **Diseñar estructuras de cache** en Redis para performance y circuit breakers
4. **Establecer políticas de almacenamiento** en S3 WORM para documentos y LTV Archives
5. **Garantizar integridad transaccional** mediante ACID y Unit of Work
6. **Garantizar inmutabilidad del audit trail** mediante triggers append-only
7. **Prevenir race conditions** mediante optimistic locking
8. **Garantizar seguridad y privacidad** mediante RLS, encriptación y audit trail
9. **Planificar la escalabilidad** mediante particionamiento
10. **Servir como fuente de verdad** para DBAs y desarrolladores backend
11. **Facilitar la trazabilidad** de datos desde el origen hasta el consumo
12. **Cumplir compliance regulatorio y ético** (ISO 11784/11785, UELN, SENASA, FEI, GDPR Art. 22, IEEE 7010, NIST AI RMF, Ley 14.346)

### 1.3. Alcance

Este documento cubre:

- ✅ **Modelo Lógico (ERD)** específico para UC05 con 8 entidades principales
- ✅ **Modelo Físico (DDL)** para PostgreSQL 15+ con 11 tablas nuevas, 12 enums, constraints, índices, RLS, triggers append-only, triggers de transición de estado, optimistic locking
- ✅ **JSON Schemas** para Request/Response de API (DetectarDuplicados, ResolverDuplicado, Merge, Desambiguación, Feedback, Threshold, AuditTrail)
- ✅ **CloudEvents Schema** para 7 eventos de dominio (DuplicadoDetectado, DuplicadoProbableDetectado, DuplicadoResuelto, IdentidadesFusionadas, DesambiguacionCompletada, MLModelDesactivado, ThresholdAjustado)
- ✅ **Redis Data Structures** para cache, circuit breakers, distributed locks, validaciones regulatorias, ML metrics
- ✅ **S3 Object Structure** para documentos, LTV Archives, ML artifacts y exportaciones de audit trail
- ✅ **Row Level Security (RLS)** para multi-tenancy
- ✅ **Triggers append-only** para audit trail inmutable
- ✅ **Optimistic locking** con campo `version`
- ✅ **Soft delete** con campos `deleted_at` y `activo`
- ✅ **Estrategias de particionamiento** y escalabilidad
- ✅ **Data Lineage** y flujos de datos con clasificación de sensibilidad regulatoria/ética
- ✅ **Políticas de encriptación** y privacidad (incluyendo ZKP para features ML)
- ✅ **Estrategia de migración** de esquema
- ✅ **10 ADRs** de modelado de datos específicos de UC05
- ✅ **10 riesgos** específicos

### 1.4. Diferencias Clave con UCs Anteriores

| Aspecto | UMA-01 | UMA-02 | UMA-03 | UMA-04 | UMA-05 |
|---------|--------|--------|--------|--------|--------|
| **Operación principal** | INSERT | INSERT | UPDATE + INSERT | CRUD completo | **Detect + Resolve** |
| **Tabla principal** | `uma.equinos` | `uma.equinos_nn` | `uma.equinos` (update) | `uma.identificadores` | **`uma.detecciones_duplicados`** |
| **Tablas nuevas** | 5 | 8 | 3 | 5 | **11** (+ cola_revision, revisiones_manuales, merges, desambiguaciones, ml_models, ml_metrics, thresholds, audit_entries, feedback_revisores, features_ml) |
| **Enums** | 5 | 4 | 6 | 9 | **12** (+ tipo_deteccion, tipo_resolucion, estado_revision, estado_merge, estado_ml_model, tipo_similitud, nivel_duplicado, tipo_feedback, estado_threshold, ml_decision_type, tipo_merge, tipo_ml_model) |
| **Transacciones** | Simples | Simples | Complejas (6 ops) | CRUD con optimistic locking | **Detect + Resolve atómico** |
| **Audit trail** | Básico | Básico | Exhaustivo (migración) | Exhaustivo (CRUD) | **Exhaustivo + ML decisions + Ethics audit** |
| **Append-only tables** | 0 | 0 | 3 | 2 | **2** (audit_entries, ml_metrics) |
| **Optimistic locking** | No | No | Sí | Sí | **Sí** (version field en detecciones, ML models) |
| **Soft delete** | No | No | No | Sí | **Sí** (detecciones, ML models) |
| **ML artifacts** | No | No | No | No | **Sí** (features, models, metrics, datasets) |
| **Ethics artifacts** | No | No | No | No | **Sí** (audit reports, approvals) |
| **Circuit breaker state** | No | No | No | Sí | **Sí** (ML + GPU) |
| **Feedback loop** | No | No | No | No | **Sí** (revisores → ML training) |
| **ZKP para features** | No | No | No | No | **Sí** (features ML) |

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
| `04_Initial_Domain_Model.md` (UMA-05) | **Fuente**: entidades y VOs que se mapean a tablas |
| `08_Final_Class_Design.md` (UMA-05) | **Refina**: clases concretas con atributos |
| `09_Modern_Artifacts.md` (UMA-05) | **Complementa**: Data Flow Diagrams |
| `11_UC_Specific_Security_Threats.md` (UMA-05) | **Protege**: amenazas a datos |
| `10_Privacy_Retention_LegalHold.md` (EPIC) | **Rige**: políticas de privacidad y retención |
| `10_AI_Ethics_Standards.md` (EPIC) | **Rige**: ética en IA |
| `02_Equine_Lifecycle_State_Model.md` (EPIC) | **Complementa**: estado del equino |
| `04_Identifier_Standards.md` (EPIC) | **Complementa**: estándares de identificación |

---

## 2. Principios de Modelado de Datos

### 2.1. Los 16 Principios

| # | Principio | Descripción | Implementación en UC05 |
|---|-----------|-------------|----------------------|
| **DM1** | **Single Source of Truth** | Cada dato tiene una única fuente autorizada | `uma.detecciones_duplicados` es la fuente de detección |
| **DM2** | **Normalization (3NF)** | Minimizar redundancia | Tablas separadas para detecciones, cola, revisiones, merges, ML models, métricas |
| **DM3** | **Immutability for Audit** | Los datos históricos no se modifican | `uma.audit_entries` es append-only |
| **DM4** | **Soft Deletes** | Los datos no se borran físicamente | Columnas `deleted_at` y `activo` en detecciones y ML models |
| **DM5** | **Multi-Tenancy Isolation** | Datos de tenants aislados | RLS (Row Level Security) por `tenant_id` |
| **DM6** | **Encryption at Rest** | Datos sensibles cifrados | AES-256-GCM para PII y features ML |
| **DM7** | **Type Safety** | Tipos de datos estrictos | UUID, TIMESTAMPTZ, ENUMs, CHECK constraints |
| **DM8** | **Performance by Design** | Índices para queries críticos | Índices B-Tree en equino_id, score, estado, fecha |
| **DM9** | **Scalability** | Diseñado para crecer | Particionamiento por `tenant_id` y `fecha_cambio` |
| **DM10** | **Privacy by Default** | Minimización de datos expuestos | Vistas con masking para perfiles públicos |
| **DM11** | **Regulatory Compliance by Design** | Cumplimiento normativo integrado | ISO 11784/11785, UELN, SENASA, FEI, GDPR Art. 22 |
| **DM12** | **Ethics Compliance by Design** | Ética en IA integrada | IEEE 7010, NIST AI RMF, fairness metrics |
| **DM13** | **ML Lifecycle** | Ciclo de vida completo de ML | ML models, metrics, feedback, retraining |
| **DM14** | **Feedback Loop** | Aprendizaje continuo | Feedback de revisores alimenta ML training |
| **DM15** | **Human-in-the-Loop** | Revisión humana obligatoria | Revisiones manuales con KYC y justificación |
| **DM16** | **Optimistic Locking** | Prevención de race conditions | Campo `version` en detecciones y ML models |

### 2.2. Comparación: Modelo UMA-01 vs. UMA-02 vs. UMA-03 vs. UMA-04 vs. UMA-05

| Aspecto | UMA-01 | UMA-02 | UMA-03 | UMA-04 | UMA-05 |
|---------|--------|--------|--------|--------|--------|
| **Tablas principales** | `equinos` | `equinos_nn` | `equinos` (update) | `identificadores` | **`detecciones_duplicados`** |
| **Tablas de audit** | 0 | 0 | 3 | 2 | **2** (audit_entries, ml_metrics) |
| **Tablas de ML** | 0 | 0 | 0 | 0 | **3** (ml_models, ml_metrics, features_ml) |
| **Tablas de ética** | 0 | 0 | 0 | 0 | **2** (audit_entries, feedback_revisores) |
| **Tablas de revisión** | 0 | 0 | 0 | 0 | **3** (cola_revision, revisiones_manuales, desambiguaciones) |
| **Tablas de resolución** | 0 | 0 | 0 | 0 | **2** (merges_identidades, desambiguaciones) |
| **Tablas de config** | 0 | 0 | 0 | 0 | **1** (thresholds) |
| **Enums** | 5 | 4 | 6 | 9 | **12** |
| **Constraints CHECK** | 8 | 10 | 12 | 15 | **25+** |
| **Triggers** | 1 | 3 | 5 | 8 | **12+** |
| **Índices** | 10 | 15 | 18 | 20 | **30+** |
| **Vistas** | 1 | 2 | 2 | 3 | **4** |
| **RLS Policies** | 4 | 7 | 7 | 5 | **8** |
| **ZKP para features** | No | No | No | No | **Sí** |
| **Circuit breaker state** | No | No | No | Sí | **Sí** |
| **Feedback loop storage** | No | No | No | No | **Sí** |
| **Ethics audit storage** | No | No | No | No | **Sí** |

---

## 3. Modelo Lógico de Datos (ERD)

### 3.1. Diagrama Entidad-Relación

```plantuml
@startuml UC05_ERD
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9
skinparam entity {
    BackgroundColor #E3F2FD
    BorderColor #1976D2
}

title Modelo Lógico de Datos (ERD) — UC05 (疾風)

entity "uma.equinos" as equinos {
  * id : UUID <<PK>>
  --
  did_definitivo : VARCHAR(255) <<UK>>
  nombre : VARCHAR(100)
  estado_vital : estado_vital_enum
  tenant_id : UUID <<FK>>
  version : INTEGER
}

entity "uma.detecciones_duplicados" as detecciones {
  * id : UUID <<PK>>
  --
  equino_origen_id : UUID <<FK>>
  equino_comparado_id : UUID <<FK>>
  identificador_origen_id : UUID <<FK>>
  identificador_comparado_id : UUID <<FK>>
  tipo_deteccion : tipo_deteccion_enum
  score_similitud : DECIMAL(3,2)
  tipo_similitud : tipo_similitud_enum
  features_extraidas_id : UUID <<FK>>
  decision_ml : JSONB
  decision_humana : JSONB
  estado : estado_revision_enum
  revisor_asignado_did : VARCHAR(255)
  fecha_asignacion : TIMESTAMPTZ
  fecha_revision : TIMESTAMPTZ
  tenant_id : UUID
  version : INTEGER
  activo : BOOLEAN
  deleted_at : TIMESTAMPTZ
}

entity "uma.cola_revision_duplicados" as cola {
  * id : UUID <<PK>>
  --
  deteccion_id : UUID <<FK>>
  revisor_did : VARCHAR(255)
  prioridad : INTEGER
  fecha_asignacion : TIMESTAMPTZ
  fecha_limite_revision : TIMESTAMPTZ
  estado : estado_revision_enum
  reasignaciones : INTEGER
  max_reasignaciones : INTEGER
  tenant_id : UUID
}

entity "uma.revisiones_manuales" as revisiones {
  * id : UUID <<PK>>
  --
  deteccion_id : UUID <<FK>>
  revisor_did : VARCHAR(255)
  decision : JSONB
  justificacion : TEXT
  kyc_validado : BOOLEAN
  fecha_revision : TIMESTAMPTZ
  audit_entry_id : UUID <<FK>>
  tenant_id : UUID
}

entity "uma.merges_identidades" as merges {
  * id : UUID <<PK>>
  --
  equino_primario_id : UUID <<FK>>
  equino_secundario_id : UUID <<FK>>
  deteccion_id : UUID <<FK>>
  tipo_merge : tipo_merge_enum
  campos_fusionados : JSONB
  campos_preservados : JSONB
  did_definitivo_preservado : VARCHAR(255)
  historial_preservado : BOOLEAN
  referencias_actualizadas : INTEGER
  fecha_merge : TIMESTAMPTZ
  audit_entry_id : UUID <<FK>>
  tenant_id : UUID
}

entity "uma.desambiguaciones" as desambiguaciones {
  * id : UUID <<PK>>
  --
  deteccion_id : UUID <<FK>>
  equino_origen_id : UUID <<FK>>
  equino_comparado_id : UUID <<FK>>
  revisor_did : VARCHAR(255)
  justificacion : TEXT
  feedback_ml_id : UUID <<FK>>
  fecha_desambiguacion : TIMESTAMPTZ
  audit_entry_id : UUID <<FK>>
  tenant_id : UUID
}

entity "uma.ml_models" as ml_models {
  * id : UUID <<PK>>
  --
  nombre : VARCHAR(255)
  version : VARCHAR(50)
  tipo : tipo_ml_model_enum
  estado : estado_ml_model_enum
  accuracy : DECIMAL(3,2)
  precision : DECIMAL(3,2)
  recall : DECIMAL(3,2)
  f1_score : DECIMAL(3,2)
  fairness_score : DECIMAL(3,2)
  fecha_entrenamiento : TIMESTAMPTZ
  fecha_activacion : TIMESTAMPTZ
  fecha_desactivacion : TIMESTAMPTZ
  hash_integridad : VARCHAR(128)
  ethics_board_approved : BOOLEAN
  dataset_entrenamiento_id : UUID
  tenant_id : UUID
  metadata : JSONB
  version_semver : INTEGER
}

entity "uma.ml_metrics" as ml_metrics {
  * id : UUID <<PK>>
  --
  ml_model_id : UUID <<FK>>
  accuracy : DECIMAL(3,2)
  precision : DECIMAL(3,2)
  recall : DECIMAL(3,2)
  f1_score : DECIMAL(3,2)
  false_positive_rate : DECIMAL(3,2)
  false_negative_rate : DECIMAL(3,2)
  fairness_score : DECIMAL(3,2)
  fecha_medicion : TIMESTAMPTZ
  dataset_id : UUID
}

entity "uma.thresholds" as thresholds {
  * id : UUID <<PK>>
  --
  tipo_identificador : tipo_identificador_enum
  limite_exacto : DECIMAL(3,2)
  limite_probable : DECIMAL(3,2)
  fecha_actualizacion : TIMESTAMPTZ
  actualizado_por : VARCHAR(255)
  estado : estado_threshold_enum
  tenant_id : UUID
}

entity "uma.audit_entries" as audit_entries {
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

entity "uma.feedback_revisores" as feedback {
  * id : UUID <<PK>>
  --
  deteccion_id : UUID <<FK>>
  decision_correcta : BOOLEAN
  tipo_feedback : tipo_feedback_enum
  comentarios : TEXT
  revisor_did : VARCHAR(255)
  fecha_feedback : TIMESTAMPTZ
  procesado : BOOLEAN
  tenant_id : UUID
}

entity "uma.features_ml" as features_ml {
  * id : UUID <<PK>>
  --
  equino_id : UUID <<FK>>
  microchip_features : JSONB
  ueln_features : JSONB
  nombre_features : JSONB
  foto_features : JSONB
  caracteristicas_features : JSONB
  fecha_extraccion : TIMESTAMPTZ
  cifrado : BOOLEAN
  zkp_proof : JSONB
  tenant_id : UUID
}

equinos ||--o{ detecciones : "origen 0..*"
equinos ||--o{ detecciones : "comparado 0..*"
equinos ||--o{ merges : "primario 0..*"
equinos ||--o{ merges : "secundario 0..*"
equinos ||--o{ features_ml : "tiene 0..*"

detecciones ||--o| cola : "asignado a 0..1"
detecciones ||--o| revisiones : "revisado por 0..1"
detecciones ||--o| merges : "resuelto con 0..1"
detecciones ||--o| desambiguaciones : "desambiguado con 0..1"
detecciones ||--o| feedback : "feedback 0..*"
detecciones ||--o| features_ml : "features 0..1"

revisiones }|--|| audit_entries : "firmado con"
merges }|--|| audit_entries : "firmado con"
desambiguaciones }|--|| audit_entries : "firmado con"

ml_models ||--o{ ml_metrics : "monitorea 0..*"

note right of detecciones
  **Tabla Principal:**
  - Dos niveles (exacto/probable)
  - Score de similitud
  - Features extraídas
  - Decisiones ML + humana
  - Optimistic locking
end note

note right of ml_models
  **ML Models:**
  - Versionado semver
  - Métricas accuracy/fairness
  - Ethics Board approval
  - Circuit breaker state
end note

note right of audit_entries
  **Append-Only:**
  - Inmutable
  - Triggers de prevención
  - Compliance ISO 27001
  - Firmas PQC + LTV
end note

note right of features_ml
  **Features ML:**
  - Cifrado AES-256-GCM
  - ZKP proof
  - PII protection
end note

@enduml
```

### 3.2. Descripción de Entidades

| Entidad | Tipo | Descripción | Cardinalidad con Equino | Operación en UC05 |
|---------|------|-------------|------------------------|-------------------|
| **equinos** | Aggregate Root | Datos principales del equino (lectura + versionado) | 1 | READ + UPDATE version |
| **detecciones_duplicados** | Entity principal | Detecciones de duplicados con score, features, decisiones | 0..* | **CRUD completo** |
| **cola_revision_duplicados** | Entity de cola | Cola de revisión para duplicados probables | 0..* | INSERT + UPDATE |
| **revisiones_manuales** | Entity de revisión | Revisiones manuales con KYC y justificación | 0..* | INSERT |
| **merges_identidades** | Entity de merge | Merges atómicos de identidades | 0..* | INSERT |
| **desambiguaciones** | Entity de desambiguación | Desambiguaciones con feedback al ML | 0..* | INSERT |
| **ml_models** | Entity de ML | Modelos de ML con versionado y métricas | 0..* | CRUD + soft delete |
| **ml_metrics** | Entity de métricas | Métricas de ML (append-only) | 0..* | INSERT |
| **thresholds** | Entity de config | Thresholds configurables por tipo | 0..* | INSERT + UPDATE |
| **audit_entries** | Entity de audit | Audit trail inmutable (append-only) | 0..* | INSERT |
| **feedback_revisores** | Entity de feedback | Feedback de revisores para ML | 0..* | INSERT + UPDATE |
| **features_ml** | Entity de features | Features extraídas para ML (cifradas) | 0..* | INSERT |

### 3.3. Value Objects (Embedded en Tablas)

| Value Object | Tabla | Columna | Tipo | Descripción |
|--------------|-------|---------|------|-------------|
| **ScoreSimilitud** | detecciones | score_similitud | DECIMAL(3,2) | Score entre 0.0 y 1.0 |
| **Features** | features_ml | microchip_features, etc. | JSONB | Features extraídas por tipo |
| **DecisionML** | detecciones | decision_ml | JSONB | Decisión del ML Model |
| **DecisionHumana** | detecciones | decision_humana | JSONB | Decisión del revisor humano |
| **Threshold** | thresholds | limite_exacto, limite_probable | DECIMAL(3,2) | Thresholds configurables |
| **MLMetricValue** | ml_metrics | accuracy, precision, etc. | DECIMAL(3,2) | Métricas de ML |
| **FeedbackRevisor** | feedback_revisores | decision_correcta, tipo_feedback, comentarios | BOOLEAN, ENUM, TEXT | Feedback para ML |
| **AuditEntry** | audit_entries | actor_did, accion, recurso, firma_pqc | VARCHAR, JSONB | Entrada de audit trail |
| **FirmaHibrida** | audit_entries | firma_pqc | JSONB | Ed25519 + ML-DSA-65 + timestamp + LTV |
| **MLEvent** | ml_models | metadata | JSONB | Eventos de ML |
| **TipoDeteccion** | detecciones | tipo_deteccion | ENUM | Exacto/Probable/NoDuplicado |
| **TipoResolucion** | revisiones | decision | JSONB | Merge/Desambiguación/Escalado |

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

-- NUEVAS enumeraciones para UC05
CREATE TYPE uma.tipo_deteccion_enum AS ENUM (
    'Exacto',
    'Probable',
    'NoDuplicado'
);

CREATE TYPE uma.tipo_resolucion_enum AS ENUM (
    'Merge',
    'MergeParcial',
    'Desambiguacion',
    'EscaladoSupervisor',
    'EscaladoEthicsBoard'
);

CREATE TYPE uma.estado_revision_enum AS ENUM (
    'Pendiente',
    'Asignado',
    'EnRevision',
    'Resuelto',
    'Reasignado',
    'Escalado',
    'Timeout',
    'Cancelado'
);

CREATE TYPE uma.estado_merge_enum AS ENUM (
    'Pendiente',
    'Ejecutando',
    'Completado',
    'Fallido',
    'Rollback'
);

CREATE TYPE uma.estado_ml_model_enum AS ENUM (
    'Entrenando',
    'Validando',
    'PendienteAprobacionEthics',
    'Activo',
    'Desactivado',
    'Fallback',
    'Obsoleto'
);

CREATE TYPE uma.tipo_similitud_enum AS ENUM (
    'Microchip',
    'UELN',
    'Nombre',
    'Foto',
    'Caracteristicas',
    'Compuesta'
);

CREATE TYPE uma.nivel_duplicado_enum AS ENUM (
    'Exacto',
    'Probable',
    'Posible',
    'NoDuplicado'
);

CREATE TYPE uma.tipo_feedback_enum AS ENUM (
    'Positivo',
    'Negativo',
    'Neutral',
    'Correccion'
);

CREATE TYPE uma.estado_threshold_enum AS ENUM (
    'Activo',
    'Inactivo',
    'Ajustando'
);

CREATE TYPE uma.ml_decision_type_enum AS ENUM (
    'Deteccion',
    'Clasificacion',
    'Prediccion',
    'Clustering'
);

CREATE TYPE uma.tipo_merge_enum AS ENUM (
    'Completo',
    'Parcial',
    'Selectivo'
);

CREATE TYPE uma.tipo_ml_model_enum AS ENUM (
    'SimilitudMicrochip',
    'SimilitudUELN',
    'SimilitudNombre',
    'SimilitudFoto',
    'SimilitudCaracteristicas',
    'Compuesto'
);
```

### 4.2. Tabla Principal: `uma.detecciones_duplicados` (CRUD Completo)

```sql
-- Tabla principal de detecciones de duplicados
CREATE TABLE uma.detecciones_duplicados (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    equino_origen_id UUID NOT NULL REFERENCES uma.equinos(id) ON DELETE CASCADE,
    equino_comparado_id UUID NOT NULL REFERENCES uma.equinos(id) ON DELETE CASCADE,
    identificador_origen_id UUID NOT NULL REFERENCES uma.identificadores(id),
    identificador_comparado_id UUID NOT NULL REFERENCES uma.identificadores(id),
    tipo_deteccion uma.tipo_deteccion_enum NOT NULL,
    score_similitud DECIMAL(3,2) NOT NULL CHECK (score_similitud >= 0.0 AND score_similitud <= 1.0),
    tipo_similitud uma.tipo_similitud_enum NOT NULL,
    features_extraidas_id UUID REFERENCES uma.features_ml(id),
    decision_ml JSONB NOT NULL,
    decision_humana JSONB,
    estado uma.estado_revision_enum NOT NULL DEFAULT 'Pendiente',
    revisor_asignado_did VARCHAR(255),
    fecha_asignacion TIMESTAMPTZ,
    fecha_revision TIMESTAMPTZ,
    tenant_id UUID NOT NULL,
    version INTEGER NOT NULL DEFAULT 1,
    activo BOOLEAN NOT NULL DEFAULT TRUE,
    deleted_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de detección
    CONSTRAINT chk_detecciones_equinos_diferentes CHECK (equino_origen_id != equino_comparado_id),
    CONSTRAINT chk_detecciones_score_valido CHECK (score_similitud >= 0.0 AND score_similitud <= 1.0),
    CONSTRAINT chk_detecciones_tipo_valido CHECK (
        (tipo_deteccion = 'Exacto' AND score_similitud > 0.95) OR
        (tipo_deteccion = 'Probable' AND score_similitud >= 0.80 AND score_similitud <= 0.95) OR
        (tipo_deteccion = 'NoDuplicado' AND score_similitud < 0.80)
    ),
    CONSTRAINT chk_detecciones_decision_ml CHECK (
        decision_ml ? 'tipoDeteccion' AND
        decision_ml ? 'scoreConfianza' AND
        decision_ml ? 'featuresUsadas' AND
        decision_ml ? 'modeloVersion' AND
        decision_ml ? 'explicabilidad'
    ),
    
    -- Constraints de revisión
    CONSTRAINT chk_detecciones_revision_humana CHECK (
        tipo_deteccion != 'Probable' OR
        (estado IN ('Resuelto', 'Reasignado', 'Escalado', 'Timeout', 'Cancelado') AND decision_humana IS NOT NULL)
    ),
    CONSTRAINT chk_detecciones_justificacion CHECK (
        decision_humana IS NULL OR
        (decision_humana ? 'justificacion' AND LENGTH(decision_humana->>'justificacion') >= 50)
    ),
    CONSTRAINT chk_detecciones_kyc CHECK (
        decision_humana IS NULL OR
        (decision_humana ? 'kycValidado' AND (decision_humana->>'kycValidado')::BOOLEAN = TRUE)
    ),
    
    -- Constraints de fechas
    CONSTRAINT chk_detecciones_fechas_asignacion CHECK (
        fecha_asignacion IS NULL OR fecha_asignacion >= created_at
    ),
    CONSTRAINT chk_detecciones_fechas_revision CHECK (
        fecha_revision IS NULL OR (fecha_asignacion IS NOT NULL AND fecha_revision >= fecha_asignacion)
    ),
    
    -- Constraints de versionado
    CONSTRAINT chk_detecciones_version CHECK (version >= 0),
    
    -- Constraints de soft delete
    CONSTRAINT chk_detecciones_soft_delete CHECK (
        (deleted_at IS NULL AND activo = TRUE) OR
        (deleted_at IS NOT NULL AND activo = FALSE)
    ),
    
    -- Constraints de tenant
    CONSTRAINT chk_detecciones_tenant_origen CHECK (
        tenant_id = (SELECT tenant_id FROM uma.equinos WHERE id = equino_origen_id)
    ),
    CONSTRAINT chk_detecciones_tenant_comparado CHECK (
        tenant_id = (SELECT tenant_id FROM uma.equinos WHERE id = equino_comparado_id)
    ),
    
    -- Unicidad
    CONSTRAINT uk_detecciones_tipo_valor_activo UNIQUE (equino_origen_id, equino_comparado_id, identificador_origen_id, identificador_comparado_id) WHERE deleted_at IS NULL
);

-- Índices críticos para UC05
CREATE INDEX idx_detecciones_equino_origen ON uma.detecciones_duplicados(equino_origen_id);
CREATE INDEX idx_detecciones_equino_comparado ON uma.detecciones_duplicados(equino_comparado_id);
CREATE INDEX idx_detecciones_tipo ON uma.detecciones_duplicados(tipo_deteccion);
CREATE INDEX idx_detecciones_estado ON uma.detecciones_duplicados(estado);
CREATE INDEX idx_detecciones_tenant ON uma.detecciones_duplicados(tenant_id);
CREATE INDEX idx_detecciones_score ON uma.detecciones_duplicados(score_similitud);
CREATE INDEX idx_detecciones_fecha ON uma.detecciones_duplicados(created_at DESC);
CREATE INDEX idx_detecciones_revisor ON uma.detecciones_duplicados(revisor_asignado_did) WHERE revisor_asignado_did IS NOT NULL;
CREATE INDEX idx_detecciones_pendientes ON uma.detecciones_duplicados(fecha_asignacion) WHERE estado = 'Pendiente';
CREATE INDEX idx_detecciones_decision_ml ON uma.detecciones_duplicados USING GIN (decision_ml);
CREATE INDEX idx_detecciones_decision_humana ON uma.detecciones_duplicados USING GIN (decision_humana) WHERE decision_humana IS NOT NULL;

-- Trigger para updated_at
CREATE OR REPLACE FUNCTION uma.update_detecciones_updated_at()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER detecciones_updated_at
    BEFORE UPDATE ON uma.detecciones_duplicados
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_detecciones_updated_at();

-- Trigger para validar transiciones de estado
CREATE OR REPLACE FUNCTION uma.validar_transicion_estado_revision()
RETURNS TRIGGER AS $$
BEGIN
    -- Transiciones válidas según máquina de estados
    IF OLD.estado = 'Pendiente' AND NEW.estado NOT IN ('Asignado', 'Cancelado') THEN
        RAISE EXCEPTION 'Transición inválida: Pendiente → %', NEW.estado;
    END IF;
    
    IF OLD.estado = 'Asignado' AND NEW.estado NOT IN ('EnRevision', 'Timeout', 'Cancelado') THEN
        RAISE EXCEPTION 'Transición inválida: Asignado → %', NEW.estado;
    END IF;
    
    IF OLD.estado = 'EnRevision' AND NEW.estado NOT IN ('Resuelto', 'Reasignado', 'Escalado', 'Timeout', 'Cancelado') THEN
        RAISE EXCEPTION 'Transición inválida: EnRevision → %', NEW.estado;
    END IF;
    
    IF OLD.estado = 'Resuelto' THEN
        RAISE EXCEPTION 'No se permite transición desde estado Resuelto';
    END IF;
    
    IF OLD.estado = 'Cancelado' THEN
        RAISE EXCEPTION 'No se permite transición desde estado Cancelado';
    END IF;
    
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER detecciones_validar_transicion_estado
    BEFORE UPDATE OF estado ON uma.detecciones_duplicados
    FOR EACH ROW
    WHEN (OLD.estado IS DISTINCT FROM NEW.estado)
    EXECUTE FUNCTION uma.validar_transicion_estado_revision();

-- Trigger para optimistic locking
CREATE OR REPLACE FUNCTION uma.validar_optimistic_locking_detecciones()
RETURNS TRIGGER AS $$
BEGIN
    IF NEW.version <= OLD.version THEN
        RAISE EXCEPTION 'Optimistic locking conflict: expected version > %, got %', OLD.version, NEW.version;
    END IF;
    
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER detecciones_optimistic_locking
    BEFORE UPDATE ON uma.detecciones_duplicados
    FOR EACH ROW
    WHEN (OLD.version IS DISTINCT FROM NEW.version)
    EXECUTE FUNCTION uma.validar_optimistic_locking_detecciones();

-- RLS
ALTER TABLE uma.detecciones_duplicados ENABLE ROW LEVEL SECURITY;
CREATE POLICY detecciones_tenant_isolation ON uma.detecciones_duplicados
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT, UPDATE ON uma.detecciones_duplicados TO uma_app_role;
REVOKE DELETE ON uma.detecciones_duplicados FROM uma_app_role; -- Solo soft delete
```

### 4.3. Tabla Nueva: `uma.cola_revision_duplicados`

```sql
-- Tabla de cola de revisión para duplicados probables
CREATE TABLE uma.cola_revision_duplicados (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    deteccion_id UUID NOT NULL REFERENCES uma.detecciones_duplicados(id) ON DELETE CASCADE,
    revisor_did VARCHAR(255) NOT NULL,
    prioridad INTEGER NOT NULL DEFAULT 0,
    fecha_asignacion TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    fecha_limite_revision TIMESTAMPTZ NOT NULL,
    estado uma.estado_revision_enum NOT NULL DEFAULT 'Pendiente',
    reasignaciones INTEGER NOT NULL DEFAULT 0,
    max_reasignaciones INTEGER NOT NULL DEFAULT 3,
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    CONSTRAINT chk_cola_fecha_limite CHECK (fecha_limite_revision > fecha_asignacion),
    CONSTRAINT chk_cola_reasignaciones CHECK (reasignaciones >= 0 AND reasignaciones <= max_reasignaciones),
    CONSTRAINT chk_cola_prioridad CHECK (prioridad >= 0),
    CONSTRAINT uk_cola_deteccion UNIQUE (deteccion_id)
);

-- Índices
CREATE INDEX idx_cola_revisor ON uma.cola_revision_duplicados(revisor_did);
CREATE INDEX idx_cola_estado ON uma.cola_revision_duplicados(estado);
CREATE INDEX idx_cola_fecha_limite ON uma.cola_revision_duplicados(fecha_limite_revision);
CREATE INDEX idx_cola_pendientes ON uma.cola_revision_duplicados(fecha_limite_revision) WHERE estado = 'Pendiente';
CREATE INDEX idx_cola_tenant ON uma.cola_revision_duplicados(tenant_id);

-- Trigger para updated_at
CREATE TRIGGER cola_updated_at
    BEFORE UPDATE ON uma.cola_revision_duplicados
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_detecciones_updated_at();

-- Función para ejecutar reasignaciones automáticas
CREATE OR REPLACE FUNCTION uma.ejecutar_reasignaciones_automaticas()
RETURNS INTEGER AS $$
DECLARE
    v_count INTEGER;
BEGIN
    UPDATE uma.cola_revision_duplicados
    SET 
        estado = 'Reasignado',
        reasignaciones = reasignaciones + 1,
        updated_at = NOW()
    WHERE 
        estado = 'Pendiente' 
        AND fecha_limite_revision <= NOW();
    
    GET DIAGNOSTICS v_count = ROW_COUNT;
    RETURN v_count;
END;
$$ language 'plpgsql';

-- RLS
ALTER TABLE uma.cola_revision_duplicados ENABLE ROW LEVEL SECURITY;
CREATE POLICY cola_tenant_isolation ON uma.cola_revision_duplicados
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT, UPDATE ON uma.cola_revision_duplicados TO uma_app_role;
GRANT SELECT, INSERT, UPDATE ON uma.cola_revision_duplicados TO uma_scheduler_role;
```

### 4.4. Tabla Nueva: `uma.revisiones_manuales`

```sql
-- Tabla de revisiones manuales con KYC validado
CREATE TABLE uma.revisiones_manuales (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    deteccion_id UUID NOT NULL REFERENCES uma.detecciones_duplicados(id) ON DELETE CASCADE,
    revisor_did VARCHAR(255) NOT NULL,
    decision JSONB NOT NULL,
    justificacion TEXT NOT NULL,
    kyc_validado BOOLEAN NOT NULL DEFAULT FALSE,
    fecha_revision TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    audit_entry_id UUID NOT NULL REFERENCES uma.audit_entries(id),
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    CONSTRAINT chk_revisiones_kyc CHECK (kyc_validado = TRUE),
    CONSTRAINT chk_revisiones_justificacion CHECK (LENGTH(justificacion) >= 50),
    CONSTRAINT chk_revisiones_decision CHECK (
        decision ? 'tipoResolucion' AND
        decision ? 'revisorDID' AND
        decision ? 'justificacion' AND
        decision ? 'fechaDecision' AND
        decision ? 'kycValidado'
    ),
    CONSTRAINT uk_revisiones_deteccion UNIQUE (deteccion_id)
);

-- Índices
CREATE INDEX idx_revisiones_deteccion ON uma.revisiones_manuales(deteccion_id);
CREATE INDEX idx_revisiones_revisor ON uma.revisiones_manuales(revisor_did);
CREATE INDEX idx_revisiones_fecha ON uma.revisiones_manuales(fecha_revision DESC);
CREATE INDEX idx_revisiones_tenant ON uma.revisiones_manuales(tenant_id);
CREATE INDEX idx_revisiones_decision ON uma.revisiones_manuales USING GIN (decision);

-- RLS
ALTER TABLE uma.revisiones_manuales ENABLE ROW LEVEL SECURITY;
CREATE POLICY revisiones_tenant_isolation ON uma.revisiones_manuales
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants (solo insert y select, no update/delete para preservar audit trail)
REVOKE UPDATE, DELETE ON uma.revisiones_manuales FROM PUBLIC;
GRANT INSERT, SELECT ON uma.revisiones_manuales TO uma_app_role;
```

### 4.5. Tabla Nueva: `uma.merges_identidades`

```sql
-- Tabla de merges atómicos de identidades
CREATE TABLE uma.merges_identidades (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    equino_primario_id UUID NOT NULL REFERENCES uma.equinos(id),
    equino_secundario_id UUID NOT NULL REFERENCES uma.equinos(id),
    deteccion_id UUID NOT NULL REFERENCES uma.detecciones_duplicados(id),
    tipo_merge uma.tipo_merge_enum NOT NULL,
    campos_fusionados JSONB NOT NULL,
    campos_preservados JSONB NOT NULL,
    did_definitivo_preservado VARCHAR(255) NOT NULL,
    historial_preservado BOOLEAN NOT NULL DEFAULT TRUE,
    referencias_actualizadas INTEGER NOT NULL DEFAULT 0,
    fecha_merge TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    audit_entry_id UUID NOT NULL REFERENCES uma.audit_entries(id),
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    CONSTRAINT chk_merges_equinos_diferentes CHECK (equino_primario_id != equino_secundario_id),
    CONSTRAINT chk_merges_historial CHECK (historial_preservado = TRUE),
    CONSTRAINT chk_merges_campos CHECK (
        jsonb_array_length(campos_fusionados) > 0 AND
        jsonb_typeof(campos_fusionados) = 'array'
    ),
    CONSTRAINT uk_merges_deteccion UNIQUE (deteccion_id)
);

-- Índices
CREATE INDEX idx_merges_primario ON uma.merges_identidades(equino_primario_id);
CREATE INDEX idx_merges_secundario ON uma.merges_identidades(equino_secundario_id);
CREATE INDEX idx_merges_deteccion ON uma.merges_identidades(deteccion_id);
CREATE INDEX idx_merges_fecha ON uma.merges_identidades(fecha_merge DESC);
CREATE INDEX idx_merges_tenant ON uma.merges_identidades(tenant_id);
CREATE INDEX idx_merges_campos_fusionados ON uma.merges_identidades USING GIN (campos_fusionados);
CREATE INDEX idx_merges_campos_preservados ON uma.merges_identidades USING GIN (campos_preservados);

-- RLS
ALTER TABLE uma.merges_identidades ENABLE ROW LEVEL SECURITY;
CREATE POLICY merges_tenant_isolation ON uma.merges_identidades
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants (append-only)
REVOKE UPDATE, DELETE ON uma.merges_identidades FROM PUBLIC;
GRANT INSERT, SELECT ON uma.merges_identidades TO uma_app_role;
```

### 4.6. Tabla Nueva: `uma.desambiguaciones`

```sql
-- Tabla de desambiguaciones con feedback al ML
CREATE TABLE uma.desambiguaciones (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    deteccion_id UUID NOT NULL REFERENCES uma.detecciones_duplicados(id) ON DELETE CASCADE,
    equino_origen_id UUID NOT NULL REFERENCES uma.equinos(id),
    equino_comparado_id UUID NOT NULL REFERENCES uma.equinos(id),
    revisor_did VARCHAR(255) NOT NULL,
    justificacion TEXT NOT NULL,
    feedback_ml_id UUID REFERENCES uma.feedback_revisores(id),
    fecha_desambiguacion TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    audit_entry_id UUID NOT NULL REFERENCES uma.audit_entries(id),
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    CONSTRAINT chk_desambiguaciones_equinos_diferentes CHECK (equino_origen_id != equino_comparado_id),
    CONSTRAINT chk_desambiguaciones_justificacion CHECK (LENGTH(justificacion) >= 50),
    CONSTRAINT uk_desambiguaciones_deteccion UNIQUE (deteccion_id)
);

-- Índices
CREATE INDEX idx_desambiguaciones_deteccion ON uma.desambiguaciones(deteccion_id);
CREATE INDEX idx_desambiguaciones_origen ON uma.desambiguaciones(equino_origen_id);
CREATE INDEX idx_desambiguaciones_comparado ON uma.desambiguaciones(equino_comparado_id);
CREATE INDEX idx_desambiguaciones_revisor ON uma.desambiguaciones(revisor_did);
CREATE INDEX idx_desambiguaciones_fecha ON uma.desambiguaciones(fecha_desambiguacion DESC);
CREATE INDEX idx_desambiguaciones_tenant ON uma.desambiguaciones(tenant_id);

-- RLS
ALTER TABLE uma.desambiguaciones ENABLE ROW LEVEL SECURITY;
CREATE POLICY desambiguaciones_tenant_isolation ON uma.desambiguaciones
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants (append-only)
REVOKE UPDATE, DELETE ON uma.desambiguaciones FROM PUBLIC;
GRANT INSERT, SELECT ON uma.desambiguaciones TO uma_app_role;
```

### 4.7. Tabla Nueva: `uma.ml_models`

```sql
-- Tabla de modelos de ML con versionado y métricas
CREATE TABLE uma.ml_models (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    nombre VARCHAR(255) NOT NULL,
    version VARCHAR(50) NOT NULL,
    tipo uma.tipo_ml_model_enum NOT NULL,
    estado uma.estado_ml_model_enum NOT NULL DEFAULT 'Entrenando',
    accuracy DECIMAL(3,2) NOT NULL DEFAULT 0.0 CHECK (accuracy >= 0.0 AND accuracy <= 1.0),
    precision DECIMAL(3,2) NOT NULL DEFAULT 0.0 CHECK (precision >= 0.0 AND precision <= 1.0),
    recall DECIMAL(3,2) NOT NULL DEFAULT 0.0 CHECK (recall >= 0.0 AND recall <= 1.0),
    f1_score DECIMAL(3,2) NOT NULL DEFAULT 0.0 CHECK (f1_score >= 0.0 AND f1_score <= 1.0),
    fairness_score DECIMAL(3,2) NOT NULL DEFAULT 0.0 CHECK (fairness_score >= 0.0 AND fairness_score <= 1.0),
    fecha_entrenamiento TIMESTAMPTZ NOT NULL,
    fecha_activacion TIMESTAMPTZ,
    fecha_desactivacion TIMESTAMPTZ,
    hash_integridad VARCHAR(128) NOT NULL,
    ethics_board_approved BOOLEAN NOT NULL DEFAULT FALSE,
    dataset_entrenamiento_id UUID NOT NULL,
    tenant_id UUID NOT NULL,
    metadata JSONB DEFAULT '{}',
    version_semver INTEGER NOT NULL DEFAULT 1,
    activo BOOLEAN NOT NULL DEFAULT TRUE,
    deleted_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    CONSTRAINT chk_ml_models_version_semver CHECK (version ~ '^\d+\.\d+\.\d+$'),
    CONSTRAINT chk_ml_models_fechas CHECK (
        fecha_entrenamiento <= COALESCE(fecha_activacion, NOW()) AND
        (fecha_desactivacion IS NULL OR fecha_desactivacion > fecha_activacion)
    ),
    CONSTRAINT chk_ml_models_hash CHECK (LENGTH(hash_integridad) = 128),
    CONSTRAINT chk_ml_models_accuracy_activo CHECK (
        estado != 'Activo' OR accuracy > 0.95
    ),
    CONSTRAINT chk_ml_models_fairness_activo CHECK (
        estado != 'Activo' OR fairness_score > 0.90
    ),
    CONSTRAINT chk_ml_models_ethics_activo CHECK (
        estado != 'Activo' OR ethics_board_approved = TRUE
    ),
    CONSTRAINT chk_ml_models_soft_delete CHECK (
        (deleted_at IS NULL AND activo = TRUE) OR
        (deleted_at IS NOT NULL AND activo = FALSE)
    ),
    CONSTRAINT uk_ml_models_nombre_version UNIQUE (nombre, version)
);

-- Índices
CREATE INDEX idx_ml_models_estado ON uma.ml_models(estado);
CREATE INDEX idx_ml_models_tipo ON uma.ml_models(tipo);
CREATE INDEX idx_ml_models_accuracy ON uma.ml_models(accuracy DESC);
CREATE INDEX idx_ml_models_fairness ON uma.ml_models(fairness_score DESC);
CREATE INDEX idx_ml_models_tenant ON uma.ml_models(tenant_id);
CREATE INDEX idx_ml_models_activo ON uma.ml_models(activo) WHERE activo = TRUE;
CREATE INDEX idx_ml_models_metadata ON uma.ml_models USING GIN (metadata);

-- Trigger para updated_at
CREATE TRIGGER ml_models_updated_at
    BEFORE UPDATE ON uma.ml_models
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_detecciones_updated_at();

-- Trigger para validar transiciones de estado
CREATE OR REPLACE FUNCTION uma.validar_transicion_estado_ml_model()
RETURNS TRIGGER AS $$
BEGIN
    IF OLD.estado = 'Entrenando' AND NEW.estado NOT IN ('Validando', 'Obsoleto') THEN
        RAISE EXCEPTION 'Transición inválida: Entrenando → %', NEW.estado;
    END IF;
    
    IF OLD.estado = 'Validando' AND NEW.estado NOT IN ('PendienteAprobacionEthics', 'Entrenando', 'Obsoleto') THEN
        RAISE EXCEPTION 'Transición inválida: Validando → %', NEW.estado;
    END IF;
    
    IF OLD.estado = 'PendienteAprobacionEthics' AND NEW.estado NOT IN ('Activo', 'Entrenando', 'Obsoleto') THEN
        RAISE EXCEPTION 'Transición inválida: PendienteAprobacionEthics → %', NEW.estado;
    END IF;
    
    IF OLD.estado = 'Activo' AND NEW.estado NOT IN ('Desactivado', 'Obsoleto') THEN
        RAISE EXCEPTION 'Transición inválida: Activo → %', NEW.estado;
    END IF;
    
    IF OLD.estado = 'Desactivado' AND NEW.estado NOT IN ('Fallback', 'Entrenando', 'Obsoleto') THEN
        RAISE EXCEPTION 'Transición inválida: Desactivado → %', NEW.estado;
    END IF;
    
    IF OLD.estado = 'Fallback' AND NEW.estado NOT IN ('Activo', 'Obsoleto') THEN
        RAISE EXCEPTION 'Transición inválida: Fallback → %', NEW.estado;
    END IF;
    
    IF OLD.estado = 'Obsoleto' THEN
        RAISE EXCEPTION 'No se permite transición desde estado Obsoleto';
    END IF;
    
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER ml_models_validar_transicion_estado
    BEFORE UPDATE OF estado ON uma.ml_models
    FOR EACH ROW
    WHEN (OLD.estado IS DISTINCT FROM NEW.estado)
    EXECUTE FUNCTION uma.validar_transicion_estado_ml_model();

-- RLS
ALTER TABLE uma.ml_models ENABLE ROW LEVEL SECURITY;
CREATE POLICY ml_models_tenant_isolation ON uma.ml_models
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT, UPDATE ON uma.ml_models TO uma_app_role;
GRANT SELECT, INSERT, UPDATE ON uma.ml_models TO uma_ml_role;
REVOKE DELETE ON uma.ml_models FROM uma_app_role; -- Solo soft delete
```

### 4.8. Tabla Nueva: `uma.ml_metrics` (Append-Only)

```sql
-- Tabla de métricas de ML (append-only)
CREATE TABLE uma.ml_metrics (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    ml_model_id UUID NOT NULL REFERENCES uma.ml_models(id) ON DELETE CASCADE,
    accuracy DECIMAL(3,2) NOT NULL CHECK (accuracy >= 0.0 AND accuracy <= 1.0),
    precision DECIMAL(3,2) NOT NULL CHECK (precision >= 0.0 AND precision <= 1.0),
    recall DECIMAL(3,2) NOT NULL CHECK (recall >= 0.0 AND recall <= 1.0),
    f1_score DECIMAL(3,2) NOT NULL CHECK (f1_score >= 0.0 AND f1_score <= 1.0),
    false_positive_rate DECIMAL(3,2) NOT NULL CHECK (false_positive_rate >= 0.0 AND false_positive_rate <= 1.0),
    false_negative_rate DECIMAL(3,2) NOT NULL CHECK (false_negative_rate >= 0.0 AND false_negative_rate <= 1.0),
    fairness_score DECIMAL(3,2) NOT NULL CHECK (fairness_score >= 0.0 AND fairness_score <= 1.0),
    fecha_medicion TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    dataset_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    CONSTRAINT chk_ml_metrics_fecha CHECK (fecha_medicion <= NOW())
);

-- Índices
CREATE INDEX idx_ml_metrics_model ON uma.ml_metrics(ml_model_id);
CREATE INDEX idx_ml_metrics_fecha ON uma.ml_metrics(fecha_medicion DESC);
CREATE INDEX idx_ml_metrics_accuracy ON uma.ml_metrics(accuracy DESC);

-- Triggers para prevenir modificaciones (append-only)
CREATE OR REPLACE FUNCTION uma.prevent_ml_metrics_update()
RETURNS TRIGGER AS $$
BEGIN
    RAISE EXCEPTION 'No se permite modificar ml_metrics. Tabla es append-only.';
    RETURN NULL;
END;
$$ language 'plpgsql';

CREATE TRIGGER ml_metrics_no_update
    BEFORE UPDATE ON uma.ml_metrics
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_ml_metrics_update();

CREATE TRIGGER ml_metrics_no_delete
    BEFORE DELETE ON uma.ml_metrics
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_ml_metrics_update();

-- RLS
ALTER TABLE uma.ml_metrics ENABLE ROW LEVEL SECURITY;
CREATE POLICY ml_metrics_tenant_isolation ON uma.ml_metrics
    FOR ALL
    USING (ml_model_id IN (SELECT id FROM uma.ml_models WHERE tenant_id = current_setting('app.current_tenant_id')::UUID));

-- Grants
REVOKE UPDATE, DELETE ON uma.ml_metrics FROM PUBLIC;
GRANT INSERT, SELECT ON uma.ml_metrics TO uma_app_role;
GRANT INSERT, SELECT ON uma.ml_metrics TO uma_ml_role;
```

### 4.9. Tabla Nueva: `uma.thresholds`

```sql
-- Tabla de thresholds configurables por tipo de identificador
CREATE TABLE uma.thresholds (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tipo_identificador uma.tipo_identificador_enum NOT NULL,
    limite_exacto DECIMAL(3,2) NOT NULL CHECK (limite_exacto > limite_probable),
    limite_probable DECIMAL(3,2) NOT NULL CHECK (limite_probable > 0.0),
    fecha_actualizacion TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    actualizado_por VARCHAR(255) NOT NULL,
    estado uma.estado_threshold_enum NOT NULL DEFAULT 'Activo',
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    CONSTRAINT uk_thresholds_tipo UNIQUE (tipo_identificador, tenant_id)
);

-- Índices
CREATE INDEX idx_thresholds_tipo ON uma.thresholds(tipo_identificador);
CREATE INDEX idx_thresholds_estado ON uma.thresholds(estado);
CREATE INDEX idx_thresholds_tenant ON uma.thresholds(tenant_id);

-- Trigger para updated_at
CREATE TRIGGER thresholds_updated_at
    BEFORE UPDATE ON uma.thresholds
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_detecciones_updated_at();

-- Datos iniciales
INSERT INTO uma.thresholds (tipo_identificador, limite_exacto, limite_probable, actualizado_por, tenant_id) VALUES
    ('Microchip', 0.95, 0.80, 'did:hayate:system', '00000000-0000-0000-0000-000000000000'),
    ('UELN', 0.95, 0.80, 'did:hayate:system', '00000000-0000-0000-0000-000000000000'),
    ('RegistroSENASA', 0.95, 0.80, 'did:hayate:system', '00000000-0000-0000-0000-000000000000'),
    ('RegistroFEI', 0.95, 0.80, 'did:hayate:system', '00000000-0000-0000-0000-000000000000'),
    ('RegistroStudBook', 0.95, 0.80, 'did:hayate:system', '00000000-0000-0000-0000-000000000000'),
    ('NombreRegistrado', 0.90, 0.75, 'did:hayate:system', '00000000-0000-0000-0000-000000000000'),
    ('Tattoo', 0.90, 0.75, 'did:hayate:system', '00000000-0000-0000-0000-000000000000');

-- RLS
ALTER TABLE uma.thresholds ENABLE ROW LEVEL SECURITY;
CREATE POLICY thresholds_tenant_isolation ON uma.thresholds
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT, UPDATE ON uma.thresholds TO uma_app_role;
GRANT SELECT, INSERT, UPDATE ON uma.thresholds TO uma_ml_role;
```

### 4.10. Tabla Nueva: `uma.audit_entries` (Append-Only)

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
    
    CONSTRAINT chk_audit_entries_fecha CHECK (fecha <= NOW()),
    CONSTRAINT chk_audit_entries_firma CHECK (
        firma_pqc ? 'clasica' AND 
        firma_pqc ? 'pqc' AND 
        firma_pqc ? 'timestamp' AND 
        firma_pqc ? 'ltvArchiveRef'
    )
);

-- Índices
CREATE INDEX idx_audit_entries_actor ON uma.audit_entries(actor_did);
CREATE INDEX idx_audit_entries_fecha ON uma.audit_entries(fecha DESC);
CREATE INDEX idx_audit_entries_recurso ON uma.audit_entries(recurso);
CREATE INDEX idx_audit_entries_accion ON uma.audit_entries(accion);
CREATE INDEX idx_audit_entries_tenant ON uma.audit_entries(tenant_id);
CREATE INDEX idx_audit_entries_firma ON uma.audit_entries USING GIN (firma_pqc);

-- Triggers para prevenir modificaciones (append-only)
CREATE OR REPLACE FUNCTION uma.prevent_audit_entries_update()
RETURNS TRIGGER AS $$
BEGIN
    RAISE EXCEPTION 'No se permite modificar audit_entries. Tabla es append-only.';
    RETURN NULL;
END;
$$ language 'plpgsql';

CREATE TRIGGER audit_entries_no_update
    BEFORE UPDATE ON uma.audit_entries
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_audit_entries_update();

CREATE TRIGGER audit_entries_no_delete
    BEFORE DELETE ON uma.audit_entries
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_audit_entries_update();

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

### 4.11. Tabla Nueva: `uma.feedback_revisores`

```sql
-- Tabla de feedback de revisores para ML training
CREATE TABLE uma.feedback_revisores (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    deteccion_id UUID NOT NULL REFERENCES uma.detecciones_duplicados(id) ON DELETE CASCADE,
    decision_correcta BOOLEAN NOT NULL,
    tipo_feedback uma.tipo_feedback_enum NOT NULL,
    comentarios TEXT,
    revisor_did VARCHAR(255) NOT NULL,
    fecha_feedback TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    procesado BOOLEAN NOT NULL DEFAULT FALSE,
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    CONSTRAINT chk_feedback_fecha CHECK (fecha_feedback <= NOW()),
    CONSTRAINT uk_feedback_deteccion_revisor UNIQUE (deteccion_id, revisor_did)
);

-- Índices
CREATE INDEX idx_feedback_deteccion ON uma.feedback_revisores(deteccion_id);
CREATE INDEX idx_feedback_revisor ON uma.feedback_revisores(revisor_did);
CREATE INDEX idx_feedback_tipo ON uma.feedback_revisores(tipo_feedback);
CREATE INDEX idx_feedback_procesado ON uma.feedback_revisores(procesado) WHERE procesado = FALSE;
CREATE INDEX idx_feedback_fecha ON uma.feedback_revisores(fecha_feedback DESC);
CREATE INDEX idx_feedback_tenant ON uma.feedback_revisores(tenant_id);

-- Trigger para updated_at
CREATE TRIGGER feedback_updated_at
    BEFORE UPDATE ON uma.feedback_revisores
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_detecciones_updated_at();

-- RLS
ALTER TABLE uma.feedback_revisores ENABLE ROW LEVEL SECURITY;
CREATE POLICY feedback_tenant_isolation ON uma.feedback_revisores
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT, UPDATE ON uma.feedback_revisores TO uma_app_role;
GRANT SELECT, INSERT, UPDATE ON uma.feedback_revisores TO uma_ml_role;
```

### 4.12. Tabla Nueva: `uma.features_ml` (con PII Encryption)

```sql
-- Tabla de features ML con cifrado y ZKP
CREATE TABLE uma.features_ml (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    equino_id UUID NOT NULL REFERENCES uma.equinos(id) ON DELETE CASCADE,
    microchip_features JSONB,
    ueln_features JSONB,
    nombre_features JSONB,
    foto_features JSONB,
    caracteristicas_features JSONB,
    fecha_extraccion TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    cifrado BOOLEAN NOT NULL DEFAULT TRUE,
    zkp_proof JSONB,
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    CONSTRAINT chk_features_cifrado CHECK (cifrado = TRUE),
    CONSTRAINT chk_features_zkp CHECK (
        zkp_proof IS NULL OR
        (zkp_proof ? 'proof' AND zkp_proof ? 'timestamp' AND zkp_proof ? 'verifier')
    ),
    CONSTRAINT chk_features_fecha CHECK (fecha_extraccion <= NOW())
);

-- Índices
CREATE INDEX idx_features_equino ON uma.features_ml(equino_id);
CREATE INDEX idx_features_fecha ON uma.features_ml(fecha_extraccion DESC);
CREATE INDEX idx_features_tenant ON uma.features_ml(tenant_id);
CREATE INDEX idx_features_microchip ON uma.features_ml USING GIN (microchip_features) WHERE microchip_features IS NOT NULL;
CREATE INDEX idx_features_ueln ON uma.features_ml USING GIN (ueln_features) WHERE ueln_features IS NOT NULL;
CREATE INDEX idx_features_nombre ON uma.features_ml USING GIN (nombre_features) WHERE nombre_features IS NOT NULL;
CREATE INDEX idx_features_foto ON uma.features_ml USING GIN (foto_features) WHERE foto_features IS NOT NULL;
CREATE INDEX idx_features_caracteristicas ON uma.features_ml USING GIN (caracteristicas_features) WHERE caracteristicas_features IS NOT NULL;

-- RLS
ALTER TABLE uma.features_ml ENABLE ROW LEVEL SECURITY;
CREATE POLICY features_tenant_isolation ON uma.features_ml
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants (solo insert y select, no update/delete para preservar inmutabilidad)
REVOKE UPDATE, DELETE ON uma.features_ml FROM PUBLIC;
GRANT INSERT, SELECT ON uma.features_ml TO uma_app_role;
GRANT INSERT, SELECT ON uma.features_ml TO uma_ml_role;
```

### 4.13. Vistas con Data Masking para Perfiles Públicos

```sql
-- Vista pública de detecciones (sin PII sensible)
CREATE VIEW uma.detecciones_public_profile AS
SELECT 
    d.id,
    d.equino_origen_id,
    d.equino_comparado_id,
    d.tipo_deteccion,
    d.score_similitud,
    d.tipo_similitud,
    d.estado,
    d.fecha_asignacion,
    d.fecha_revision,
    d.activo
FROM uma.detecciones_duplicados d
WHERE d.deleted_at IS NULL
  AND d.activo = TRUE;

-- Vista de auditoría para detecciones (con todos los detalles)
CREATE VIEW uma.detecciones_audit_view AS
SELECT 
    d.*,
    (SELECT COUNT(*) FROM uma.revisiones_manuales r WHERE r.deteccion_id = d.id) AS total_revisiones,
    (SELECT COUNT(*) FROM uma.merges_identidades m WHERE m.deteccion_id = d.id) AS total_merges,
    (SELECT COUNT(*) FROM uma.desambiguaciones ds WHERE ds.deteccion_id = d.id) AS total_desambiguaciones,
    (SELECT COUNT(*) FROM uma.feedback_revisores f WHERE f.deteccion_id = d.id) AS total_feedbacks,
    (SELECT r.decision FROM uma.revisiones_manuales r WHERE r.deteccion_id = d.id ORDER BY r.fecha_revision DESC LIMIT 1) AS ultima_decision,
    (SELECT r.justificacion FROM uma.revisiones_manuales r WHERE r.deteccion_id = d.id ORDER BY r.fecha_revision DESC LIMIT 1) AS ultima_justificacion
FROM uma.detecciones_duplicados d;

-- Vista de métricas de ML
CREATE VIEW uma.ml_metrics_latest AS
SELECT 
    m.*,
    (SELECT mm.accuracy FROM uma.ml_metrics mm WHERE mm.ml_model_id = m.id ORDER BY mm.fecha_medicion DESC LIMIT 1) AS latest_accuracy,
    (SELECT mm.fairness_score FROM uma.ml_metrics mm WHERE mm.ml_model_id = m.id ORDER BY mm.fecha_medicion DESC LIMIT 1) AS latest_fairness,
    (SELECT COUNT(*) FROM uma.ml_metrics mm WHERE mm.ml_model_id = m.id) AS total_metrics
FROM uma.ml_models m
WHERE m.deleted_at IS NULL AND m.activo = TRUE;

-- Vista de audit trail completo
CREATE VIEW uma.audit_trail_completo AS
SELECT 
    a.*,
    CASE 
        WHEN a.accion LIKE '%Deteccion%' THEN 'detecciones_duplicados'
        WHEN a.accion LIKE '%Revision%' THEN 'revisiones_manuales'
        WHEN a.accion LIKE '%Merge%' THEN 'merges_identidades'
        WHEN a.accion LIKE '%Desambiguacion%' THEN 'desambiguaciones'
        WHEN a.accion LIKE '%MLModel%' THEN 'ml_models'
        WHEN a.accion LIKE '%Threshold%' THEN 'thresholds'
        WHEN a.accion LIKE '%Feedback%' THEN 'feedback_revisores'
        ELSE 'otros'
    END AS tipo_recurso
FROM uma.audit_entries a;

-- Grants
GRANT SELECT ON uma.detecciones_public_profile TO PUBLIC;
GRANT SELECT ON uma.detecciones_audit_view TO uma_audit_role;
GRANT SELECT ON uma.ml_metrics_latest TO uma_ml_role;
GRANT SELECT ON uma.audit_trail_completo TO uma_audit_role;
REVOKE ALL ON uma.detecciones_duplicados FROM PUBLIC;
REVOKE ALL ON uma.revisiones_manuales FROM PUBLIC;
REVOKE ALL ON uma.merges_identidades FROM PUBLIC;
REVOKE ALL ON uma.desambiguaciones FROM PUBLIC;
REVOKE ALL ON uma.ml_models FROM PUBLIC;
REVOKE ALL ON uma.ml_metrics FROM PUBLIC;
REVOKE ALL ON uma.thresholds FROM PUBLIC;
REVOKE ALL ON uma.audit_entries FROM PUBLIC;
REVOKE ALL ON uma.feedback_revisores FROM PUBLIC;
REVOKE ALL ON uma.features_ml FROM PUBLIC;
```

---

## 5. Modelo de Datos para APIs (JSON Schemas)

### 5.1. Request Schema: `DetectarDuplicadosRequest`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "DetectarDuplicadosRequest",
  "type": "object",
  "required": ["equino_id", "nuevo_identificador"],
  "properties": {
    "equino_id": {
      "type": "string",
      "format": "uuid",
      "description": "ID del equino al que se vinculará el nuevo identificador"
    },
    "nuevo_identificador": {
      "type": "object",
      "required": ["tipo", "valor"],
      "properties": {
        "tipo": {
          "type": "string",
          "enum": ["Microchip", "UELN", "RegistroSENASA", "RegistroFEI", "RegistroStudBook", "NombreRegistrado", "Tattoo", "Otro"]
        },
        "valor": {
          "type": "string",
          "minLength": 1,
          "maxLength": 255
        },
        "organismo_certificador": {
          "type": "string",
          "maxLength": 255
        },
        "metadata": {
          "type": "object",
          "additionalProperties": true
        }
      }
    }
  },
  "additionalProperties": false
}
```

### 5.2. Request Schema: `ResolverDuplicadoRequest`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "ResolverDuplicadoRequest",
  "type": "object",
  "required": ["decision", "justificacion"],
  "properties": {
    "decision": {
      "type": "object",
      "required": ["tipoResolucion", "revisorDID", "kycValidado"],
      "properties": {
        "tipoResolucion": {
          "type": "string",
          "enum": ["Merge", "MergeParcial", "Desambiguacion", "EscaladoSupervisor", "EscaladoEthicsBoard"]
        },
        "revisorDID": {
          "type": "string",
          "pattern": "^did:hayate:"
        },
        "kycValidado": {
          "type": "boolean",
          "const": true
        },
        "fechaDecision": {
          "type": "string",
          "format": "date-time"
        }
      }
    },
    "justificacion": {
      "type": "string",
      "description": "Justificación de la decisión (mínimo 50 caracteres)",
      "minLength": 50,
      "maxLength": 5000
    },
    "merge_config": {
      "type": "object",
      "properties": {
        "tipo_merge": {
          "type": "string",
          "enum": ["Completo", "Parcial", "Selectivo"]
        },
        "campos_fusionados": {
          "type": "array",
          "items": { "type": "string" }
        },
        "campos_preservados": {
          "type": "array",
          "items": { "type": "string" }
        },
        "equino_primario_id": {
          "type": "string",
          "format": "uuid"
        },
        "equino_secundario_id": {
          "type": "string",
          "format": "uuid"
        }
      }
    }
  },
  "additionalProperties": false
}
```

### 5.3. Request Schema: `FeedbackRevisorRequest`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "FeedbackRevisorRequest",
  "type": "object",
  "required": ["decision_correcta", "tipo_feedback"],
  "properties": {
    "decision_correcta": {
      "type": "boolean",
      "description": "Si la decisión ML fue correcta"
    },
    "tipo_feedback": {
      "type": "string",
      "enum": ["Positivo", "Negativo", "Neutral", "Correccion"]
    },
    "comentarios": {
      "type": "string",
      "description": "Comentarios adicionales del revisor",
      "maxLength": 2000
    }
  },
  "additionalProperties": false
}
```

### 5.4. Response Schema: `DeteccionResponse`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "DeteccionResponse",
  "type": "object",
  "required": ["id", "tipo_deteccion", "score_similitud", "equino_origen_id", "equino_comparado_id", "decision_ml", "estado"],
  "properties": {
    "id": {
      "type": "string",
      "format": "uuid"
    },
    "tipo_deteccion": {
      "type": "string",
      "enum": ["Exacto", "Probable", "NoDuplicado"]
    },
    "score_similitud": {
      "type": "number",
      "minimum": 0.0,
      "maximum": 1.0
    },
    "equino_origen_id": {
      "type": "string",
      "format": "uuid"
    },
    "equino_comparado_id": {
      "type": "string",
      "format": "uuid"
    },
    "decision_ml": {
      "type": "object",
      "properties": {
        "tipoDeteccion": { "type": "string" },
        "scoreConfianza": { "type": "number" },
        "featuresUsadas": { "type": "array", "items": { "type": "string" } },
        "modeloVersion": { "type": "string" },
        "explicabilidad": { "type": "string" }
      }
    },
    "estado": {
      "type": "string",
      "enum": ["Pendiente", "Asignado", "EnRevision", "Resuelto", "Reasignado", "Escalado", "Timeout", "Cancelado"]
    },
    "warning": {
      "type": "string",
      "description": "Advertencia opcional (ej: 'Detección con fallback heurístico')"
    }
  },
  "additionalProperties": false
}
```

### 5.5. Response Schema: `AuditTrailResponse`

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
          }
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

### 6.1. Schema: `DuplicadoDetectado`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "DuplicadoDetectado",
  "type": "object",
  "required": ["specversion", "type", "source", "id", "time", "datacontenttype", "data"],
  "properties": {
    "specversion": { "type": "string", "const": "1.0" },
    "type": { "type": "string", "const": "com.hayate.uma.duplicado.detectado" },
    "source": { "type": "string", "format": "uri-reference" },
    "id": { "type": "string", "format": "uuid" },
    "time": { "type": "string", "format": "date-time" },
    "datacontenttype": { "type": "string", "const": "application/json" },
    "tenantid": { "type": "string", "format": "uuid" },
    "actorid": { "type": "string", "pattern": "^did:hayate:" },
    "data": {
      "type": "object",
      "required": ["deteccion_id", "equino_origen_id", "equino_comparado_id", "tipo_deteccion", "score_similitud", "timestamp"],
      "properties": {
        "deteccion_id": { "type": "string", "format": "uuid" },
        "equino_origen_id": { "type": "string", "format": "uuid" },
        "equino_comparado_id": { "type": "string", "format": "uuid" },
        "tipo_deteccion": { "type": "string", "enum": ["Exacto", "Probable", "NoDuplicado"] },
        "score_similitud": { "type": "number", "minimum": 0.0, "maximum": 1.0 },
        "decision_ml": {
          "type": "object",
          "properties": {
            "explicabilidad": { "type": "string" },
            "modelo_version": { "type": "string" }
          }
        },
        "timestamp": { "type": "string", "format": "date-time" }
      }
    }
  }
}
```

### 6.2. Schema: `IdentidadesFusionadas`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "IdentidadesFusionadas",
  "type": "object",
  "required": ["specversion", "type", "source", "id", "time", "datacontenttype", "data"],
  "properties": {
    "specversion": { "type": "string", "const": "1.0" },
    "type": { "type": "string", "const": "com.hayate.uma.identidades.fusionadas" },
    "source": { "type": "string", "format": "uri-reference" },
    "id": { "type": "string", "format": "uuid" },
    "time": { "type": "string", "format": "date-time" },
    "datacontenttype": { "type": "string", "const": "application/json" },
    "data": {
      "type": "object",
      "required": ["merge_id", "equino_primario_id", "equino_secundario_id", "tipo_merge", "campos_fusionados", "timestamp"],
      "properties": {
        "merge_id": { "type": "string", "format": "uuid" },
        "equino_primario_id": { "type": "string", "format": "uuid" },
        "equino_secundario_id": { "type": "string", "format": "uuid" },
        "tipo_merge": { "type": "string", "enum": ["Completo", "Parcial", "Selectivo"] },
        "campos_fusionados": { "type": "array", "items": { "type": "string" } },
        "campos_preservados": { "type": "array", "items": { "type": "string" } },
        "did_definitivo_preservado": { "type": "string" },
        "referencias_actualizadas": { "type": "integer" },
        "timestamp": { "type": "string", "format": "date-time" }
      }
    }
  }
}
```

### 6.3. Schema: `MLModelDesactivado`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "MLModelDesactivado",
  "type": "object",
  "required": ["specversion", "type", "source", "id", "time", "datacontenttype", "data"],
  "properties": {
    "specversion": { "type": "string", "const": "1.0" },
    "type": { "type": "string", "const": "com.hayate.uma.ml.model.desactivado" },
    "source": { "type": "string", "format": "uri-reference" },
    "id": { "type": "string", "format": "uuid" },
    "time": { "type": "string", "format": "date-time" },
    "datacontenttype": { "type": "string", "const": "application/json" },
    "data": {
      "type": "object",
      "required": ["ml_model_id", "razon", "accuracy_anterior", "timestamp"],
      "properties": {
        "ml_model_id": { "type": "string", "format": "uuid" },
        "razon": { "type": "string" },
        "accuracy_anterior": { "type": "number", "minimum": 0.0, "maximum": 1.0 },
        "fairness_anterior": { "type": "number", "minimum": 0.0, "maximum": 1.0 },
        "ethics_board_notified": { "type": "boolean" },
        "fallback_activado": { "type": "boolean" },
        "timestamp": { "type": "string", "format": "date-time" }
      }
    }
  }
}
```

### 6.4. Schema: `ThresholdAjustado`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "ThresholdAjustado",
  "type": "object",
  "required": ["specversion", "type", "source", "id", "time", "datacontenttype", "data"],
  "properties": {
    "specversion": { "type": "string", "const": "1.0" },
    "type": { "type": "string", "const": "com.hayate.uma.threshold.ajustado" },
    "source": { "type": "string", "format": "uri-reference" },
    "id": { "type": "string", "format": "uuid" },
    "time": { "type": "string", "format": "date-time" },
    "datacontenttype": { "type": "string", "const": "application/json" },
    "data": {
      "type": "object",
      "required": ["threshold_id", "tipo_identificador", "limite_exacto_anterior", "limite_exacto_nuevo", "limite_probable_anterior", "limite_probable_nuevo", "timestamp"],
      "properties": {
        "threshold_id": { "type": "string", "format": "uuid" },
        "tipo_identificador": { "type": "string" },
        "limite_exacto_anterior": { "type": "number" },
        "limite_exacto_nuevo": { "type": "number" },
        "limite_probable_anterior": { "type": "number" },
        "limite_probable_nuevo": { "type": "number" },
        "razon_ajuste": { "type": "string" },
        "accuracy_ml": { "type": "number" },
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
| `deteccion:{id}` | String (JSON) | 300s | Cache de detección completa | `deteccion:550e8400-...` |
| `deteccion:equino:{equino_id}` | Set | 300s | IDs de detecciones por equino | `deteccion:equino:550e8400-...` |
| `deteccion:score:{tipo}:{valor}` | String (JSON) | 600s | Cache de score de similitud | `deteccion:score:Microchip:032123456789012` |
| `deteccion:version:{id}` | String (Integer) | 60s | Cache de versión actual | `deteccion:version:550e8400-...` |
| `ml:activo:{tenant_id}` | String (JSON) | 300s | Cache de ML Model activo | `ml:activo:tenant-123-uuid` |
| `ml:metrics:{ml_model_id}` | String (JSON) | 60s | Cache de métricas de ML | `ml:metrics:ml-model-uuid` |
| `ml:threshold:{tipo}:{tenant_id}` | String (JSON) | 300s | Cache de thresholds | `ml:threshold:Microchip:tenant-123` |
| `circuit_breaker:{ml_model}` | String (JSON) | 60s | Estado del circuit breaker | `circuit_breaker:MLModel` |
| `circuit_breaker:{gpu}` | String (JSON) | 60s | Estado del circuit breaker GPU | `circuit_breaker:GPU` |
| `revision:queue:{tenant_id}` | Sorted Set | 300s | Cola de revisión ordenada por prioridad | `revision:queue:tenant-123` |
| `revision:asignada:{revisor_did}` | Set | 300s | Detecciones asignadas a revisor | `revision:asignada:did:hayate:revisor-456` |
| `lock:revision:{deteccion_id}` | String | 30s | Lock distribuido para revisión | `lock:revision:550e8400-...` |
| `lock:merge:{merge_id}` | String | 30s | Lock distribuido para merge | `lock:merge:550e8400-...` |
| `feedback:pending:{ml_model_id}` | List | 86400s | Feedback pendiente de procesar | `feedback:pending:ml-model-uuid` |
| `features:{equino_id}` | String (JSON) | 3600s | Cache de features ML | `features:550e8400-...` |
| `rate_limit:{tenant}:detecciones` | String (Integer) | 60s | Rate limiting counter | `rate_limit:tenant-123:detecciones` |

### 7.2. Ejemplo de Estructura JSON en Cache

```json
{
  "key": "deteccion:550e8400-e29b-41d4-a716-446655440000",
  "value": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "equino_origen_id": "660e8400-e29b-41d4-a716-446655440001",
    "equino_comparado_id": "770e8400-e29b-41d4-a716-446655440002",
    "tipo_deteccion": "Probable",
    "score_similitud": 0.87,
    "tipo_similitud": "Compuesta",
    "decision_ml": {
      "tipoDeteccion": "Probable",
      "scoreConfianza": 0.92,
      "featuresUsadas": ["microchip", "nombre", "caracteristicas"],
      "modeloVersion": "1.2.3",
      "fechaDecision": "2026-12-16T14:30:00Z",
      "explicabilidad": "Score de similitud 0.87 basado en features de microchip (0.95), nombre (0.82) y características físicas (0.85)"
    },
    "estado": "Asignado",
    "revisor_asignado_did": "did:hayate:revisor-456",
    "fecha_asignacion": "2026-12-16T14:35:00Z",
    "version": 2,
    "activo": true,
    "deleted_at": null,
    "created_at": "2026-12-16T14:30:00Z",
    "updated_at": "2026-12-16T14:35:00Z"
  },
  "ttl": 300
}
```

### 7.3. Estrategia de Invalidación de Cache

| Evento | Keys a Invalidar | Trigger |
|--------|------------------|---------|
| **Detección creada** | `deteccion:{id}`, `deteccion:equino:{equino_id}`, `deteccion:score:{tipo}:{valor}` | POST /v1/duplicados/detectar |
| **Detección resuelta** | `deteccion:{id}`, `deteccion:equino:{equino_id}`, `revision:asignada:{revisor_did}` | POST /v1/duplicados/detecciones/{id}/resolver |
| **Merge ejecutado** | `deteccion:{id}`, `deteccion:equino:{equino_primario}`, `deteccion:equino:{equino_secundario}` | POST /v1/duplicados/merge |
| **Desambiguación ejecutada** | `deteccion:{id}`, `feedback:pending:{ml_model_id}` | POST /v1/duplicados/desambiguar |
| **Feedback procesado** | `feedback:pending:{ml_model_id}`, `ml:metrics:{ml_model_id}` | POST /v1/duplicados/feedback |
| **ML Model desactivado** | `ml:activo:{tenant_id}`, `circuit_breaker:MLModel` | Automático por accuracy bajo |
| **Threshold ajustado** | `ml:threshold:{tipo}:{tenant_id}` | PUT /v1/duplicados/config/thresholds |
| **Revisor asignado** | `revision:queue:{tenant_id}`, `revision:asignada:{revisor_did}`, `lock:revision:{deteccion_id}` | Automático por cola |
| **Circuit breaker activado** | `circuit_breaker:{ml_model}` | Automático por fallos |

### 7.4. Circuit Breaker State en Redis

```json
{
  "key": "circuit_breaker:MLModel",
  "value": {
    "state": "OPEN",
    "failure_count": 7,
    "last_failure": "2026-12-16T14:30:00Z",
    "opened_at": "2026-12-16T14:30:05Z",
    "threshold": 5,
    "timeout_ms": 30000,
    "reset_timeout_ms": 60000,
    "fallback_activated": true,
    "ml_engineer_notified": true
  },
  "ttl": 60
}
```

---

## 8. Modelo de Datos para Storage (S3 WORM)

### 8.1. Estructura de Buckets y Objetos

**Bucket Principal:** `hayate-worm-uma-duplicados`

**Estructura de Keys:**

```
s3://hayate-worm-uma-duplicados/
├── {tenant_id}/
│   └── {equino_id}/
│       └── detecciones/
│           └── {deteccion_id}/
│               ├── deteccion/
│               │   └── {fecha_deteccion}_{actor_did}.json
│               ├── revision/
│               │   └── {fecha_revision}_{revisor_did}.json
│               ├── merge/
│               │   └── {fecha_merge}_{actor_did}.json
│               ├── desambiguacion/
│               │   └── {fecha_desambiguacion}_{revisor_did}.json
│               └── feedback/
│                   └── {fecha_feedback}_{revisor_did}.json
├── {tenant_id}/
│   └── ml_models/
│       └── {ml_model_id}/
│           ├── training/
│           │   └── {version}/
│           │       ├── model.bin
│           │       ├── model.card.json
│           │       └── metrics.json
│           ├── audit/
│           │   └── {fecha_audit}_{ethics_board_did}.json
│           └── approval/
│               └── {fecha_approval}_{ethics_board_did}.json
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
| `x-amz-meta-deteccion-id` | ID de la detección | `550e8400-e29b-41d4-a716-446655440000` |
| `x-amz-meta-equino-origen-id` | ID del equino origen | `660e8400-e29b-41d4-a716-446655440001` |
| `x-amz-meta-equino-comparado-id` | ID del equino comparado | `770e8400-e29b-41d4-a716-446655440002` |
| `x-amz-meta-tenant-id` | ID del tenant | `tenant-123-uuid` |
| `x-amz-meta-tipo-deteccion` | Tipo de detección | `Probable` |
| `x-amz-meta-score-similitud` | Score de similitud | `0.87` |
| `x-amz-meta-actor-did` | DID del actor | `did:hayate:revisor-456` |
| `x-amz-meta-ml-model-version` | Versión del ML Model | `1.2.3` |
| `x-amz-meta-ethics-approved` | Aprobado por Ethics Board | `true` |
| `x-amz-meta-fairness-score` | Score de fairness | `0.95` |
| `x-amz-meta-ltv-archive-ref` | Referencia al LTV Archive | `ltv-archive-ref-123` |
| `x-amz-retention-mode` | Modo de retención | `COMPLIANCE` |
| `x-amz-retention-date` | Fecha de retención | `2046-12-16T14:30:00Z` |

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
        "arn:aws:s3:::hayate-worm-uma-duplicados",
        "arn:aws:s3:::hayate-worm-uma-duplicados/*"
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
      "Resource": "arn:aws:s3:::hayate-worm-uma-duplicados/*",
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
      "Resource": "arn:aws:s3:::hayate-worm-uma-duplicados/*",
      "Condition": {
        "DateLessThan": {
          "s3:x-amz-object-lock-retain-until-date": "2046-12-31T23:59:59Z"
        }
      }
    },
    {
      "Sid": "RequireEthicsApproval",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::hayate-worm-uma-duplicados/*/ml_models/*",
      "Condition": {
        "StringNotEquals": {
          "s3:x-amz-meta-ethics-approved": "true"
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
-- Ejemplo de particionamiento para uma.detecciones_duplicados
CREATE TABLE uma.detecciones_duplicados (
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

-- Particionamiento por tipo para ml_metrics
CREATE TABLE uma.ml_metrics (
    -- ... columnas ...
) PARTITION BY LIST (ml_model_id);
```

### 9.2. Estrategias de Escalabilidad

| Estrategia | Descripción | Aplicación en UC05 |
|------------|-------------|-------------------|
| **Read Replicas** | Réplicas de lectura para queries | Consultas de audit trail y métricas de ML |
| **Connection Pooling** | PgBouncer para manejar conexiones | API Gateway → PostgreSQL |
| **Sharding** | Particionamiento horizontal por tenant | Multi-tenant architecture |
| **Caching** | Redis para datos frecuentes | Detecciones, ML models, thresholds, circuit breakers |
| **Archiving** | Mover datos antiguos a cold storage | Audit trail > 2 años |
| **Event Sourcing** | Event Store para audit trail | KIZUSHI WORM |
| **Batch Processing** | Procesamiento batch para feedback | ML Training con feedback de revisores |
| **GPU Scaling** | Escalado de GPU para inference | ML Model Service |

### 9.3. Estrategia de Archiving

| Tipo de Dato | Retención Activa | Archivado | Eliminación |
|--------------|------------------|-----------|-------------|
| **Detecciones activas** | Permanente | N/A | Nunca (soft delete) |
| **Detecciones resueltas** | 2 años | 10 años | Auto |
| **Revisiones manuales** | Permanente | N/A | Nunca |
| **Merges ejecutados** | Permanente | N/A | Nunca |
| **Desambiguaciones** | Permanente | N/A | Nunca |
| **ML Models activos** | Permanente | N/A | Nunca |
| **ML Models obsoletos** | 2 años | 10 años | Auto |
| **ML Metrics** | 1 año | Permanente | Auto |
| **Audit trail** | 2 años | Permanente | Nunca (append-only) |
| **Feedback de revisores** | 2 años | 7 años | Auto |
| **Features ML** | 1 año | 5 años | Auto |
| **Thresholds** | Permanente | N/A | Nunca |
| **Documentos en S3 WORM** | Permanente | N/A | Nunca |
| **LTV Archives** | Permanente | N/A | Nunca |
| **ML Model artifacts** | 2 años | 10 años | Auto |
| **Logs de auditoría** | 1 año | 7 años | Auto |
| **Cache Redis** | 5 minutos | N/A | Auto (TTL) |
| **Eventos Kafka** | 30 días | N/A | Auto (retention policy) |

---

## 10. Data Lineage y Trazabilidad

### 10.1. Flujo de Datos

```plantuml
@startuml UC05_Data_Lineage
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Data Lineage — UC05: Detectar y Resolver Duplicados (疾風)

rectangle "📥 Fuentes de Datos" {
    rectangle "Revisor\n(WebForm)" as Revisor
    rectangle "Coordinador\n(WebForm)" as Coord
    rectangle "ML Engineer\n(WebForm)" as MLEngineer
    rectangle "Ethics Board\n(WebForm)" as Ethics
    rectangle "SENASA API" as SENASA
    rectangle "Stud Book API" as StudBook
    rectangle "FEI API" as FEI
    rectangle "UMA-01/02/03/04\n(Eventos)" as UMA_Others
}

rectangle "🔄 Procesamiento" {
    rectangle "API Gateway\n(Validación)" as API
    rectangle "UMA Engine\n(Detección + Resolución)" as UMA
    rectangle "ML Services\n(Inference + Training)" as ML
    rectangle "Ethics Oversight\n(Auditoría + Aprobación)" as EthicsOversight
    rectangle "Revision Queue\n(Asignación + Timeout)" as RevQueue
}

rectangle "📊 Almacenamiento" {
    database "PostgreSQL\n(Datos Maestros)" as PG
    database "Redis\n(Cache + Circuit Breakers)" as Redis
    database "S3 WORM\n(Documentos + LTV)" as S3
    database "Kafka\n(Eventos)" as Kafka
    database "KIZUSHI\n(Audit Trail)" as KIZUSHI
    database "GPU Cluster\n(ML Inference)" as GPU
}

rectangle "📤 Consumidores" {
    rectangle "OMOTE\n(Portal Público)" as OMOTE
    rectangle "NOTIFY\n(Notificaciones)" as NOTIFY
    rectangle "UMA-01/02/03/04\n(Bloqueos/Permisos)" as UMA_Out
    rectangle "ML Training\n(Feedback Loop)" as ML_Train
    rectangle "Ethics Board\n(Auditoría)" as Ethics_Out
}

Revisor --> API : "Decisiones de revisión"
Coord --> API : "Solicitudes de detección"
MLEngineer --> API : "Ajustes de thresholds"
Ethics --> API : "Aprobaciones éticas"
API --> UMA : "Validated Command"
UMA --> ML : "Inference request"
UMA --> EthicsOversight : "Audit request"
UMA --> RevQueue : "Assign reviewer"
ML --> GPU : "Compute"
SENASA --> ML : "Validate microchip"
StudBook --> ML : "Validate UELN"
FEI --> ML : "Validate FEI registry"
UMA --> PG : "INSERT/UPDATE detecciones, cola, revisiones, merges, ML models"
UMA --> Redis : "Cache + circuit breakers"
UMA --> Kafka : "Publish Events"
Kafka --> KIZUSHI : "Seal with PQC"
Kafka --> OMOTE : "Consume Event"
Kafka --> NOTIFY : "Consume Event"
Kafka --> UMA_Out : "Consume Event"
Kafka --> ML_Train : "Consume Feedback"
Kafka --> Ethics_Out : "Consume Audit"
UMA --> S3 : "Store LTV Archives"

note right of UMA
  **UC con más dependencias regulatorias/éticas:**
  - 9 dependencias críticas/altas
  - ML lifecycle completo
  - Ethics oversight
  - Human-in-the-loop
end note

note right of ML
  **ML Services:**
  - Inference con GPU
  - Training con feedback
  - Metrics monitoring
  - Circuit breakers
end note

note right of EthicsOversight
  **Ethics Oversight:**
  - Audit ML decisions
  - Verify fairness
  - Approve models
  - IEEE 7010 compliance
end note

@enduml
```

### 10.2. Matriz de Data Lineage

| Dato | Origen | Transformación | Destino | Retención | Sensibilidad |
|------|--------|----------------|---------|-----------|--------------|
| **Detección Data** | Coordinador/UMA-01/02/03/04 | Validación + ML inference | PostgreSQL, Redis | Permanente (soft delete) | 🟠 Restringido |
| **Features ML** | SENASA/Stud Book/FEI | Extracción + ZKP | PostgreSQL, Redis | 1 año | 🔴 Crítico |
| **Score de Similitud** | ML Model | Cálculo + ponderación | PostgreSQL, Redis | Permanente | 🟠 Restringido |
| **Decisiones ML** | ML Model | Inference + explicabilidad | PostgreSQL | Permanente | 🔴 Crítico |
| **Decisiones Humanas** | Revisor | Revisión + justificación | PostgreSQL | Permanente | 🔴 Crítico |
| **Feedback de Revisores** | Revisor | Procesamiento + validación | PostgreSQL, Kafka | 2 años | 🟠 Restringido |
| **ML Metrics** | ML Model | Monitoreo continuo | PostgreSQL (append-only) | Permanente | 🟡 Confidencial |
| **Audit Trail** | Todos los componentes | Append-only + PQC | PostgreSQL, KIZUSHI WORM | Permanente | 🔴 Crítico |
| **LTV Archives** | KIZUSHI | PQC + LTV | S3 WORM | Permanente | 🔴 Crítico |
| **ML Model Artifacts** | ML Training | Training + versioning | S3 WORM | 2 años | 🔴 Crítico |
| **Thresholds** | ML Engineer / Automático | Ajuste + validación | PostgreSQL, Redis | Permanente | 🟡 Confidencial |
| **Circuit Breaker State** | ML Model / GPU | Monitoreo + state management | Redis | 60s (TTL) | 🟢 Público |
| **Eventos de Dominio** | Todos los componentes | CloudEvents | Kafka, KIZUSHI | 30 días (Kafka), Permanente (KIZUSHI) | 🟠 Restringido |
| **Ethics Audit Reports** | Ethics Board | Auditoría + aprobación | S3 WORM | Permanente | 🔴 Crítico |

### 10.3. Consideraciones de Privacidad en Data Lineage

| Flujo | Datos Personales | Nivel | Controles |
|-------|------------------|-------|-----------|
| **Detección → PostgreSQL** | Todos los datos de detección | 🟠 Restringido | Encryption at rest, RLS |
| **Features → PostgreSQL** | Features ML | 🔴 Crítico | ZKP, encryption at rest |
| **Score → PostgreSQL** | Score de similitud | 🟠 Restringido | Hash in logs |
| **Decisiones ML → PostgreSQL** | Decisiones ML con explicabilidad | 🔴 Crítico | Access control |
| **Decisiones Humanas → PostgreSQL** | Decisiones y justificaciones | 🔴 Crítico | PII encryption, access control |
| **Feedback → PostgreSQL** | Feedback de revisores | 🟠 Restringido | Encryption at rest |
| **ML Metrics → PostgreSQL** | Métricas de ML | 🟡 Confidencial | Access control |
| **Audit Trail → PostgreSQL** | Todos los cambios | 🔴 Crítico | Append-only, access control |
| **Validaciones → SENASA/Stud Book/FEI** | Microchip, UELN, Registro | 🟠 Restringido | mTLS, payload signing |
| **Eventos → Kafka** | Eventos de dominio | 🟠 Restringido | PII masking in logs |
| **LTV Archives → S3 WORM** | Eventos sellados | 🔴 Crítico | PQC signatures, WORM storage |
| **ML Artifacts → S3 WORM** | Modelos de ML | 🔴 Crítico | Access control, encryption |
| **Detección → OMOTE** | Perfil público | 🟢 Público | Publication Firewall |
| **Notificaciones → NOTIFY** | Email, teléfono | 🟡 Confidencial | Encryption, minimal disclosure |

---

## 11. Seguridad y Privacidad de Datos

### 11.1. Row Level Security (RLS)

**Políticas implementadas:**

```sql
-- RLS para detecciones
ALTER TABLE uma.detecciones_duplicados ENABLE ROW LEVEL SECURITY;
CREATE POLICY detecciones_tenant_isolation ON uma.detecciones_duplicados
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID)
    WITH CHECK (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- RLS para cola de revisión
ALTER TABLE uma.cola_revision_duplicados ENABLE ROW LEVEL SECURITY;
CREATE POLICY cola_tenant_isolation ON uma.cola_revision_duplicados
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- RLS para revisiones manuales
ALTER TABLE uma.revisiones_manuales ENABLE ROW LEVEL SECURITY;
CREATE POLICY revisiones_tenant_isolation ON uma.revisiones_manuales
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- RLS para merges
ALTER TABLE uma.merges_identidades ENABLE ROW LEVEL SECURITY;
CREATE POLICY merges_tenant_isolation ON uma.merges_identidades
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- RLS para desambiguaciones
ALTER TABLE uma.desambiguaciones ENABLE ROW LEVEL SECURITY;
CREATE POLICY desambiguaciones_tenant_isolation ON uma.desambiguaciones
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- RLS para ML models
ALTER TABLE uma.ml_models ENABLE ROW LEVEL SECURITY;
CREATE POLICY ml_models_tenant_isolation ON uma.ml_models
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- RLS para ML metrics
ALTER TABLE uma.ml_metrics ENABLE ROW LEVEL SECURITY;
CREATE POLICY ml_metrics_tenant_isolation ON uma.ml_metrics
    FOR ALL
    USING (ml_model_id IN (SELECT id FROM uma.ml_models WHERE tenant_id = current_setting('app.current_tenant_id')::UUID));

-- RLS para audit entries
ALTER TABLE uma.audit_entries ENABLE ROW LEVEL SECURITY;
CREATE POLICY audit_entries_tenant_isolation ON uma.audit_entries
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- RLS para feedback
ALTER TABLE uma.feedback_revisores ENABLE ROW LEVEL SECURITY;
CREATE POLICY feedback_tenant_isolation ON uma.feedback_revisores
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- RLS para features ML
ALTER TABLE uma.features_ml ENABLE ROW LEVEL SECURITY;
CREATE POLICY features_tenant_isolation ON uma.features_ml
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Aplicar RLS forzado
ALTER TABLE uma.detecciones_duplicados FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.cola_revision_duplicados FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.revisiones_manuales FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.merges_identidades FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.desambiguaciones FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.ml_models FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.ml_metrics FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.audit_entries FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.feedback_revisores FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.features_ml FORCE ROW LEVEL SECURITY;
```

### 11.2. Encriptación de Datos

| Tipo de Dato | Método de Encriptación | Clave | Ubicación |
|--------------|----------------------|-------|-----------|
| **PII en PostgreSQL** | AES-256-GCM (column-level) | KMS managed key | Server-side |
| **Features ML** | AES-256-GCM + ZKP | KMS managed key | Server-side |
| **Justificaciones** | AES-256-GCM | KMS managed key | Server-side |
| **Documentos en S3** | SSE-S3 (server-side) | AWS managed key | S3 WORM |
| **Datos en tránsito** | TLS 1.3 | Certificate managed | Network |
| **Cache en Redis** | No encriptado (red privada) | — | Redis cluster |
| **Backups** | AES-256 | KMS managed key | S3 Glacier |
| **LTV Archives** | PQC signatures | HSM managed key | KIZUSHI WORM |
| **ML Model artifacts** | AES-256-GCM | KMS managed key | S3 WORM |

### 11.3. Data Masking para Perfiles Públicos

**Vista con masking:**

```sql
CREATE VIEW uma.detecciones_public_profile AS
SELECT 
    d.id,
    d.equino_origen_id,
    d.equino_comparado_id,
    d.tipo_deteccion,
    -- Sanitización de score (no revelar score exacto)
    CASE 
        WHEN d.score_similitud > 0.95 THEN 'Alta'
        WHEN d.score_similitud > 0.80 THEN 'Media'
        ELSE 'Baja'
    END AS nivel_similitud,
    d.tipo_similitud,
    d.estado,
    d.fecha_asignacion,
    d.fecha_revision,
    d.activo
FROM uma.detecciones_duplicados d
WHERE d.deleted_at IS NULL
  AND d.activo = TRUE;

-- Grants para perfil público
GRANT SELECT ON uma.detecciones_public_profile TO PUBLIC;
REVOKE ALL ON uma.detecciones_duplicados FROM PUBLIC;
REVOKE ALL ON uma.revisiones_manuales FROM PUBLIC;
REVOKE ALL ON uma.merges_identidades FROM PUBLIC;
REVOKE ALL ON uma.desambiguaciones FROM PUBLIC;
REVOKE ALL ON uma.ml_models FROM PUBLIC;
REVOKE ALL ON uma.ml_metrics FROM PUBLIC;
REVOKE ALL ON uma.audit_entries FROM PUBLIC;
REVOKE ALL ON uma.feedback_revisores FROM PUBLIC;
REVOKE ALL ON uma.features_ml FROM PUBLIC;
```

### 11.4. Políticas de Retención de Datos

| Tipo de Dato | Retención Activa | Archivado | Eliminación | Base Legal |
|--------------|------------------|-----------|-------------|------------|
| **Detecciones activas** | Permanente | N/A | Nunca (soft delete) | ISO 11784/11785, UELN |
| **Detecciones resueltas** | 2 años | 10 años | Auto | Ley 14.346 |
| **Revisiones manuales** | Permanente | N/A | Nunca | GDPR Art. 22 |
| **Merges ejecutados** | Permanente | N/A | Nunca | Ley 14.346 |
| **Desambiguaciones** | Permanente | N/A | Nunca | Ley 14.346 |
| **ML Models activos** | Permanente | N/A | Nunca | IEEE 7010 |
| **ML Models obsoletos** | 2 años | 10 años | Auto | IEEE 7010 |
| **ML Metrics** | 1 año | Permanente | Auto | IEEE 7010 |
| **Audit trail** | 2 años | Permanente | Nunca (append-only) | ISO 27001, SOC 2 |
| **Feedback de revisores** | 2 años | 7 años | Auto | GDPR Art. 22 |
| **Features ML** | 1 año | 5 años | Auto | GDPR Art. 25 |
| **Thresholds** | Permanente | N/A | Nunca | IEEE 7010 |
| **Documentos en S3** | Permanente | N/A | Nunca (WORM) | Ley 14.346, ISO 27001 |
| **LTV Archives** | Permanente | N/A | Nunca | RFC 3126 |
| **ML Model artifacts** | 2 años | 10 años | Auto | IEEE 7010 |
| **Logs de auditoría** | 1 año | 7 años | Auto | ISO 27001, SOC 2 |
| **Cache Redis** | 5 minutos | N/A | Auto (TTL) | Performance |
| **Eventos Kafka** | 30 días | N/A | Auto (retention policy) | Performance |
| **Consentimientos** | Permanente + 7 años post-revocación | 7 años | Auto | GDPR Art. 7, Ley 25.326 |

### 11.5. Controles de Privacidad Específicos de UC05

| Control | Implementación | Tabla/Campo Afectado |
|---------|----------------|---------------------|
| **Soft delete preservado** | Campos `deleted_at` + `activo` | `detecciones_duplicados`, `ml_models` |
| **Audit trail append-only** | Triggers de prevención | `audit_entries`, `ml_metrics` |
| **Justificación protegida** | PII encryption, access control | `revisiones_manuales.justificacion`, `desambiguaciones.justificacion` |
| **Publication Firewall** | Vista con masking | `detecciones_public_profile` |
| **Optimistic locking** | Campo `version` | `detecciones_duplicados.version`, `ml_models.version_semver` |
| **Circuit breaker state** | Redis cache | `circuit_breaker:{ml_model}` |
| **ZKP para features ML** | Zero-Knowledge Proofs | `features_ml.zkp_proof` |
| **Data minimization** | Solo campos necesarios | Todos los campos opcionales |
| **Purpose limitation** | Consentimiento granular | HITO consent records |
| **Storage limitation** | Políticas automáticas | Retention policies |
| **Audit trail inmutable** | Append-only + PQC | `audit_entries`, KIZUSHI WORM |
| **Regulatory notifications** | Encryption in transit | SENASA, Stud Book, FEI APIs |
| **Ethics audit trail** | Append-only + PQC | `audit_entries` con tipo "EthicsAudit" |
| **ML Model integrity** | Hash verification | `ml_models.hash_integridad` |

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
V21__create_detecciones_duplicados_table.sql
V22__create_cola_revision_duplicados_table.sql
V23__create_revisiones_manuales_table.sql
V24__create_merges_identidades_table.sql
V25__create_desambiguaciones_table.sql
V26__create_ml_models_table.sql
V27__create_ml_metrics_table.sql
V28__create_thresholds_table.sql
V29__create_audit_entries_table.sql
V30__create_feedback_revisores_table.sql
V31__create_features_ml_table.sql
V32__add_rls_policies_uc05.sql
V33__add_append_only_triggers.sql
V34__add_optimistic_locking_triggers.sql
V35__add_state_transition_triggers.sql
V36__create_public_views_uc05.sql
V37__insert_initial_thresholds.sql
```

### 12.2. Ejemplo de Migration Script

```sql
-- V21__create_detecciones_duplicados_table.sql

-- Crear tabla principal de detecciones
CREATE TABLE uma.detecciones_duplicados (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    equino_origen_id UUID NOT NULL REFERENCES uma.equinos(id) ON DELETE CASCADE,
    equino_comparado_id UUID NOT NULL REFERENCES uma.equinos(id) ON DELETE CASCADE,
    identificador_origen_id UUID NOT NULL REFERENCES uma.identificadores(id),
    identificador_comparado_id UUID NOT NULL REFERENCES uma.identificadores(id),
    tipo_deteccion uma.tipo_deteccion_enum NOT NULL,
    score_similitud DECIMAL(3,2) NOT NULL CHECK (score_similitud >= 0.0 AND score_similitud <= 1.0),
    tipo_similitud uma.tipo_similitud_enum NOT NULL,
    features_extraidas_id UUID REFERENCES uma.features_ml(id),
    decision_ml JSONB NOT NULL,
    decision_humana JSONB,
    estado uma.estado_revision_enum NOT NULL DEFAULT 'Pendiente',
    revisor_asignado_did VARCHAR(255),
    fecha_asignacion TIMESTAMPTZ,
    fecha_revision TIMESTAMPTZ,
    tenant_id UUID NOT NULL,
    version INTEGER NOT NULL DEFAULT 1,
    activo BOOLEAN NOT NULL DEFAULT TRUE,
    deleted_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    CONSTRAINT chk_detecciones_equinos_diferentes CHECK (equino_origen_id != equino_comparado_id),
    CONSTRAINT chk_detecciones_score_valido CHECK (score_similitud >= 0.0 AND score_similitud <= 1.0),
    CONSTRAINT uk_detecciones_tipo_valor_activo UNIQUE (equino_origen_id, equino_comparado_id, identificador_origen_id, identificador_comparado_id) WHERE deleted_at IS NULL
);

-- Índices
CREATE INDEX idx_detecciones_equino_origen ON uma.detecciones_duplicados(equino_origen_id);
CREATE INDEX idx_detecciones_equino_comparado ON uma.detecciones_duplicados(equino_comparado_id);
CREATE INDEX idx_detecciones_tipo ON uma.detecciones_duplicados(tipo_deteccion);
CREATE INDEX idx_detecciones_estado ON uma.detecciones_duplicados(estado);
CREATE INDEX idx_detecciones_score ON uma.detecciones_duplicados(score_similitud);

-- RLS
ALTER TABLE uma.detecciones_duplicados ENABLE ROW LEVEL SECURITY;
CREATE POLICY detecciones_tenant_isolation ON uma.detecciones_duplicados
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Trigger para updated_at
CREATE TRIGGER detecciones_updated_at
    BEFORE UPDATE ON uma.detecciones_duplicados
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_detecciones_updated_at();

-- Comentario
COMMENT ON TABLE uma.detecciones_duplicados IS 'Detecciones de duplicados con dos niveles (exacto/probable) y revisión humana obligatoria (UC05 - GDPR Art. 22)';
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

---

## 13. ADRs de Modelo de Datos

### 13.1. ADR-DM-UC05-001: Tabla `audit_entries` Append-Only para Audit Trail Inmutable

- **Estado**: ✅ Accepted
- **Contexto:** Todas las decisiones de detección y resolución deben ser trazables e inmutables para compliance regulatorio y ético (ISO 27001, SOC 2, IEEE 7010).
- **Decisión**: Crear tabla `uma.audit_entries` como append-only con triggers que prevengan UPDATE y DELETE.
- **Consecuencias**:
  - ✅ Audit trail inmutable
  - ✅ Compliance con ISO 27001, SOC 2, IEEE 7010
  - ✅ Trazabilidad legal y ética completa
  - ⚠️ Storage adicional para audit trail
  - ⚠️ Complejidad de queries de audit trail
  - ⚠️ Requiere documentación clara de inmutabilidad

### 13.2. ADR-DM-UC05-002: Tabla `ml_models` como Catálogo de Modelos con Versionado

- **Estado**: ✅ Accepted
- **Contexto:** Los ML Models son componentes críticos que requieren versionado, métricas, feedback loop y aprobación del Ethics Board.
- **Decisión**: Crear tabla `uma.ml_models` como catálogo de modelos con versionado semver, métricas de accuracy/fairness, y aprobación del Ethics Board.
- **Consecuencias**:
  - ✅ Catálogo centralizado de modelos
  - ✅ Fácil extensión a nuevos modelos
  - ✅ Validación de modelos contra catálogo
  - ⚠️ Requiere mantenimiento de catálogo
  - ⚠️ Posible desactualización si modelos cambian
  - ⚠️ Necesita sincronización con ML pipeline

### 13.3. ADR-DM-UC05-003: Tablas `cola_revision` y `revisiones_manuales` Separadas

- **Estado**: ✅ Accepted
- **Contexto:** La revisión manual tiene dos fases: asignación en cola y ejecución de la revisión.
- **Decisión**: Modelar `cola_revision_duplicados` (asignación) y `revisiones_manuales` (ejecución) como tablas separadas.
- **Consecuencias**:
  - ✅ Separación clara de responsabilidades
  - ✅ Fácil extensión de tipos de revisión
  - ✅ Audit trail separado para cada fase
  - ⚠️ Dos tablas que mantener
  - ⚠️ Requiere coordinación entre ambas
  - ⚠️ Necesita timeout handling

### 13.4. ADR-DM-UC05-004: Optimistic Locking con Campo `version`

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

### 13.5. ADR-DM-UC05-005: Soft Delete con Campos `deleted_at` y `activo`

- **Estado**: ✅ Accepted
- **Contexto:** Las detecciones y ML Models desactivados no deben eliminarse físicamente para mantener audit trail.
- **Decisión**: Implementar soft delete con campos `deleted_at` y `activo = false`.
- **Consecuencias**:
  - ✅ Audit trail completo preservado
  - ✅ Posibilidad de restaurar detecciones/ML Models desactivados
  - ✅ Compliance con regulaciones de retención
  - ⚠️ Storage adicional para detecciones/ML Models desactivados
  - ⚠️ Queries deben filtrar por `activo = true`
  - ⚠️ Necesita proceso de purga periódica

### 13.6. ADR-DM-UC05-006: Estados de Verificación y ML como Enums con Máquinas de Estados

- **Estado**: ✅ Accepted
- **Contexto:** Las detecciones y ML Models pasan por múltiples estados a lo largo de su ciclo de vida.
- **Decisión**: Implementar `estado_revision` y `estado_ml_model` como ENUMs con máquinas de estados internas y validación de transiciones.
- **Consecuencias**:
  - ✅ Máquina de estados explícita
  - ✅ Transiciones validadas a nivel de BD
  - ✅ Fácil extensión de nuevos estados
  - ⚠️ Requiere definición clara de transiciones permitidas
  - ⚠️ Posible complejidad si hay muchos estados
  - ⚠️ Necesita mantenimiento de máquina de estados

### 13.7. ADR-DM-UC05-007: Metadata JSONB para Datos Específicos de ML

- **Estado**: ✅ Accepted
- **Contexto:** Los ML Models requieren datos específicos (dataset, hiperparámetros, etc.) que varían por tipo de modelo.
- **Decisión**: Usar columna `metadata` JSONB para almacenar datos específicos de ML.
- **Consecuencias**:
  - ✅ Flexibilidad para diferentes tipos de modelos
  - ✅ Sin necesidad de múltiples tablas
  - ✅ Fácil extensión a nuevos tipos
  - ⚠️ Requiere validación de schema a nivel de aplicación
  - ⚠️ Queries sobre JSONB pueden ser lentas
  - ⚠️ Necesita documentación clara de schema por tipo

### 13.8. ADR-DM-UC05-008: Circuit Breaker State en Redis

- **Estado**: ✅ Accepted
- **Contexto:** Los ML Models y GPU Cluster pueden fallar y necesitan circuit breakers.
- **Decisión**: Almacenar estado de circuit breakers en Redis con TTL de 60 segundos.
- **Consecuencias**:
  - ✅ Estado compartido entre instancias
  - ✅ Rápida lectura/escritura
  - ✅ Auto-expiración con TTL
  - ⚠️ Requiere Redis disponible
  - ⚠️ Posible pérdida de estado si Redis cae
  - ⚠️ Necesita fallback a estado por defecto

### 13.9. ADR-DM-UC05-009: Fallback Regulatorio con Flag `pending_verification`

- **Estado**: ✅ Accepted
- **Contexto:** Las APIs de ML Model y GPU Cluster pueden fallar, pero la detección de duplicados no debe bloquearse.
- **Decisión**: Implementar fallback graceful con flag `pending_verification` en metadata cuando el ML falla.
- **Consecuencias**:
  - ✅ Cumplimiento regulatorio cuando ML disponible
  - ✅ Resiliencia ante fallos de ML
  - ✅ Detección no bloqueada
  - ⚠️ Posible detección sin validación oficial completa
  - ⚠️ Requiere job de reconciliación
  - ⚠️ Necesita circuit breakers

### 13.10. ADR-DM-UC05-010: Vistas Públicas con Data Masking

- **Estado**: ✅ Accepted
- **Contexto:** Los perfiles públicos de detecciones no deben revelar PII sensible ni detalles de auditoría.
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
| **RISK-DM-UC05-001** | Data leakage entre tenants por fallo de RLS | 2 | 5 | 10 | Testing exhaustivo de políticas RLS + audit | Security Engineer |
| **RISK-DM-UC05-002** | Modificación de audit trail inmutable | 1 | 5 | 5 | Triggers de prevención + audit de BD | DBA Lead |
| **RISK-DM-UC05-003** | Race condition en gestión concurrente | 3 | 4 | 12 | Optimistic locking + testing | Architect |
| **RISK-DM-UC05-004** | ML Model APIs caen durante inference | 3 | 4 | 12 | Circuit breakers + fallbacks + reconciliation job | ML Engineer |
| **RISK-DM-UC05-005** | Feedback loop no mejora ML Model | 3 | 3 | 9 | Monitoring + alerting + manual fallback | ML Engineer |
| **RISK-DM-UC05-006** | Merge falla por inconsistencia | 2 | 5 | 10 | Testing exhaustivo + validation layers | QA Lead |
| **RISK-DM-UC05-007** | Justificación de revisión se pierde | 1 | 5 | 5 | Append-only triggers + backup inmutable | DBA Lead |
| **RISK-DM-UC05-008** | Notificaciones a stakeholders fallan | 3 | 3 | 9 | Retry + DLQ + monitoring | Integration Lead |
| **RISK-DM-UC05-009** | Schema migration falla en producción | 2 | 5 | 10 | Blue-green deployment + rollback plan | DevOps Lead |
| **RISK-DM-UC05-010** | Performance degradation por transacción compleja | 3 | 3 | 9 | Benchmarking continuo + profiling | DBA Lead |

---

## 15. Referencias Cruzadas

### 15.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `04_Initial_Domain_Model.md` (UMA-05) | Entidades y VOs que se mapean a tablas |
| `08_Final_Class_Design.md` (UMA-05) | Clases que implementan el modelo |
| `09_Modern_Artifacts.md` (UMA-05) | Data Flow Diagrams |
| `11_UC_Specific_Security_Threats.md` (UMA-05) | Amenazas a datos |
| `13_Test_Strategy_and_Acceptance.md` (UMA-05) | Tests de modelo de datos |

### 15.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `05_Data_Dictionary.md` | Diccionario de datos global |
| `09_Cryptographic_Standards.md` | Encriptación de datos |
| `10_AI_Ethics_Standards.md` | Ética en uso de ML |
| `11_Privacy_Framework.md` | Privacidad y consentimiento |
| `10_Privacy_Retention_LegalHold.md` (EPIC) | Políticas de retención |
| `Compliance_Framework.md` | Marco regulatorio |

### 15.3. Estándares Externos

| Estándar | Organización | URL | Aplicación |
|----------|--------------|-----|------------|
| **SQL:2016** | ISO/IEC | https://www.iso.org/ | Lenguaje de base de datos |
| **JSON Schema** | IETF | https://json-schema.org/ | Validación de JSON |
| **CloudEvents** | CNCF | https://cloudevents.io/ | Formato de eventos |
| **GDPR** | UE | https://gdpr.eu/ | Protección de datos |
| **GDPR Art. 22** | UE | https://gdpr.eu/ | Automated decisions |
| **GDPR Art. 25** | UE | https://gdpr.eu/ | Privacy by design |
| **Ley 25.326** | Argentina | http://www.sai.gob.ar/ | Protección de datos AR |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **ISO 11784/11785** | ISO | https://www.iso.org/standard/16416.html | Microchips de animales |
| **UELN** | WAHO | https://www.waho.org/ | Número de vida universal |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Identificación equina |
| **FEI Regulations** | FEI | https://inside.fei.org/ | Competiciones ecuestres |
| **W3C DID Core** | W3C | https://www.w3.org/TR/did-core/ | Identidad descentralizada |
| **ISO 27001** | ISO | https://www.iso.org/standard/27001 | Gestión de seguridad |
| **SOC 2 Type II** | AICPA | https://www.aicpa.org/ | Controles de seguridad |
| **IEEE 7010** | IEEE | https://standards.ieee.org/standard/7010-2021.html | Well-being metrics for AI |
| **NIST AI RMF** | NIST | https://www.nist.gov/artificial-intelligence-risk-management-framework | AI risk management |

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
| **Regulatory** | SENASA API, Stud Book API, FEI API | Validación regulatoria |
| **ML** | TensorFlow, PyTorch | ML Model implementation |
| **Circuit Breaker** | Cockatiel, Opossum | Resilience |
| **Job Scheduler** | Bull, Agenda | Periodic tasks |

---

## 16. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-16 | Gastón Ruiz | Creación inicial del modelo de datos específico con 11 tablas nuevas (detecciones_duplicados, cola_revision_duplicados, revisiones_manuales, merges_identidades, desambiguaciones, ml_models, ml_metrics, thresholds, audit_entries, feedback_revisores, features_ml), 12 enums, ERD, schema PostgreSQL completo con constraints/índices/RLS/triggers append-only/optimistic locking, JSON Schemas para APIs, 7 CloudEvents Schemas, Redis cache structures, S3 WORM structure, RLS policies, data masking views, retention policies, data lineage, seguridad/privacidad, migración, 10 ADRs y 10 riesgos |

---

## 17. Anexos

- **Anexo A:** Schema PostgreSQL completo (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/schema-uc05.sql`)
- **Anexo B:** JSON Schemas para APIs (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/json-schemas-uc05/`)
- **Anexo C:** CloudEvents Schemas (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/cloudevents-schemas-uc05/`)
- **Anexo D:** Redis Data Structures (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/redis-structures-uc05.md`)
- **Anexo E:** S3 Bucket Policy (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/s3-policy-uc05.json`)
- **Anexo F:** RLS Policies (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/rls-policies-uc05.sql`)
- **Anexo G:** Migration Scripts (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/migrations-uc05/`)
- **Anexo H:** Append-Only Triggers (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/append-only-triggers-uc05.sql`)
- **Anexo I:** Optimistic Locking Triggers (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/optimistic-locking-triggers-uc05.sql`)
- **Anexo J:** State Transition Triggers (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/state-transition-triggers-uc05.sql`)
- **Anexo K:** Public Views (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/public-views-uc05.sql`)
- **Anexo L:** Data Dictionary Global (`00_Global/G_Gobierno_Documental/05_Data_Dictionary.md`)
- **Anexo M:** PostgreSQL Documentation (`https://www.postgresql.org/docs/`)
- **Anexo N:** JSON Schema Specification (`https://json-schema.org/`)
- **Anexo O:** CloudEvents Specification (`https://cloudevents.io/`)
- **Anexo P:** GDPR Art. 22 - Automated Decision-Making (`https://gdpr.eu/article-22`)
- **Anexo Q:** GDPR Art. 25 - Privacy by Design (`https://gdpr.eu/`)
- **Anexo R:** Ley 14.346 - Bienestar Animal (`http://www.sai.gob.ar/`)
- **Anexo S:** SENASA Resolución 211/2019 (`https://www.argentina.gob.ar/senasa`)
- **Anexo T:** ISO 11784/11785 - Microchips (`https://www.iso.org/standard/16416.html`)
- **Anexo U:** UELN Standard (WAHO) (`https://www.waho.org/`)
- **Anexo V:** FEI Regulations (`https://inside.fei.org/`)
- **Anexo W:** ISO 27001 - Security Management (`https://www.iso.org/standard/27001`)
- **Anexo X:** SOC 2 Type II - Security Controls (`https://www.aicpa.org/`)
- **Anexo Y:** IEEE 7010 - Well-being Metrics for AI (`https://standards.ieee.org/standard/7010-2021.html`)
- **Anexo Z:** NIST AI RMF (`https://www.nist.gov/artificial-intelligence-risk-management-framework`)
- **Anexo AA:** ML Model Card Template
- **Anexo AB:** Fairness Testing Protocol
- **Anexo AC:** Ethics Board Review Checklist
- **Anexo AD:** Feedback Loop Design
- **Anexo AE:** Circuit Breaker Configuration Guide

---

<div align="center">
<i>馬 — "Caballo" — El modelo de datos como fundamento del sistema de integridad de identidad en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-05 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>📊 Este documento contiene el modelo de datos específico del UC UMA-05. Acceso obligatorio para Data Architects, DBAs, Backend Developers, ML Engineers, Ethics Board, Security Engineers, Legal Counsel, Compliance Officers y DPOs.</i>
</div>