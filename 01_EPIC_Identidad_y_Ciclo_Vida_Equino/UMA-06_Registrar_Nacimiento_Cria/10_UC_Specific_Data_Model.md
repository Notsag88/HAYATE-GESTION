# 10_UC_Specific_Data_Model — Modelo de Datos Específico del UC UMA-06: Registrar Nacimiento

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-06 — Registrar Nacimiento  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-22  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Modelo de Datos Específico — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Data Architects, DBAs, Backend Developers, Legal Counsel, Compliance Officers, DPOs y auditores de trazabilidad regulatoria y ética  
> **Estándar de Referencia:** SQL:2016, JSON Schema Draft 2020-12, CloudEvents 1.0.2, ISO 11179 (Metadata Registry), ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 9, W3C DID Core  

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

Este **UC-Specific Data Model** define la **estructura de datos exacta** necesaria para implementar el caso de uso **UMA-06: Registrar Nacimiento**. A diferencia de los UCs anteriores (UMA-01: creación con ID, UMA-02: creación NN, UMA-03: regularización, UMA-04: gestión CRUD, UMA-05: detección de duplicados), este UC introduce **nuevas entidades específicas** para el proceso de registro genealógico de nacimientos, con particularidades críticas:

1. **Registro de nacimiento** con información genealógica completa
2. **Vinculación con padres** (madre y padre verificados)
3. **Asignación de identificadores provisionales** (UELN provisional, código de caso)
4. **Validación de información genealógica** con stud books oficiales
5. **Verificación de parentesco mediante DNA** (opcional pero recomendado)
6. **Emisión de certificado de nacimiento** con validez legal y firma PQC
7. **Notificación a organismos regulatorios** (SENASA, stud books)
8. **Integración bidireccional** con UMA-05 (detección duplicados) y UMA-11 (genealogía)
9. **Fallback graceful** a validación manual, notificación diferida y certificado temporal
10. **Protección especial** para datos DNA (GDPR Art. 9) con ZKP
11. **Cumplimiento de estándares** ISO 11784/11785, UELN, SENASA Res. 211/2019, Ley 14.346
12. **Gestión de reintentos programados** con exponential backoff
13. **Consentimientos versionados** para datos DNA

### 1.2. Propósito

1. **Definir el esquema físico** de PostgreSQL para las entidades de UC06
2. **Especificar contratos de datos** para APIs (JSON Schema) y Eventos (CloudEvents)
3. **Diseñar estructuras de cache** en Redis para performance y circuit breakers
4. **Establecer políticas de almacenamiento** en S3 WORM para certificados y LTV Archives
5. **Garantizar integridad transaccional** mediante ACID y Unit of Work
6. **Garantizar inmutabilidad del audit trail** mediante triggers append-only
7. **Prevenir race conditions** mediante optimistic locking
8. **Garantizar seguridad y privacidad** mediante RLS, encriptación y audit trail
9. **Planificar la escalabilidad** mediante particionamiento
10. **Servir como fuente de verdad** para DBAs y desarrolladores backend
11. **Facilitar la trazabilidad** de datos desde el origen hasta el consumo
12. **Cumplir compliance regulatorio y ético** (ISO 11784/11785, UELN, SENASA, Ley 14.346, GDPR Art. 9)

### 1.3. Alcance

Este documento cubre:

- ✅ **Modelo Lógico (ERD)** específico para UC06 con 6 entidades principales
- ✅ **Modelo Físico (DDL)** para PostgreSQL 15+ con 12 tablas nuevas, 11 enums, constraints, índices, RLS, triggers append-only, triggers de transición de estado, triggers de cifrado DNA, optimistic locking
- ✅ **JSON Schemas** para Request/Response de API (RegistrarNacimiento, EmitirCertificado, VerificarDNA, ValidarGenealogia, AuditTrail)
- ✅ **CloudEvents Schema** para 8 eventos de dominio (NacimientoRegistrado, CertificadoEmitido, GenealogiaValidada, DNAVerificado, ValidacionManualRequerida, CertificadoTemporalEmitido, NotificacionSENASAPendiente, ReintentoProgramado)
- ✅ **Redis Data Structures** para cache, circuit breakers, distributed locks, secuencias UELN/código caso, consentimientos DNA
- ✅ **S3 Object Structure** para certificados, LTV Archives, datos DNA cifrados, fotos
- ✅ **Row Level Security (RLS)** para multi-tenancy
- ✅ **Triggers append-only** para audit trail inmutable
- ✅ **Triggers de cifrado** para datos DNA (AES-256-GCM)
- ✅ **Optimistic locking** con campo `version`
- ✅ **Soft delete** con campos `deleted_at` y `activo`
- ✅ **Estrategias de particionamiento** y escalabilidad
- ✅ **Data Lineage** y flujos de datos con clasificación de sensibilidad regulatoria/ética
- ✅ **Políticas de encriptación** y privacidad (incluyendo ZKP para datos DNA)
- ✅ **Estrategia de migración** de esquema
- ✅ **10 ADRs** de modelado de datos específicos de UC06
- ✅ **12 riesgos** específicos

### 1.4. Diferencias Clave con UCs Anteriores

| Aspecto | UMA-01 | UMA-02 | UMA-03 | UMA-04 | UMA-05 | UMA-06 |
|---------|--------|--------|--------|--------|--------|--------|
| **Operación principal** | INSERT | INSERT | UPDATE + INSERT | CRUD completo | Detect + Resolve | **Create + Validate + Certify** |
| **Tabla principal** | `uma.equinos` | `uma.equinos_nn` | `uma.equinos` (update) | `uma.identificadores` | `uma.detecciones_duplicados` | **`uma.nacimientos`** |
| **Tablas nuevas** | 5 | 8 | 3 | 5 | 11 | **12** (+ nacimientos, certificados, validaciones_genealogicas, verificaciones_dna, genealogias, tickets_validacion_manual, jobs_reintento, consentimientos_dna, notificaciones_senasa, notificaciones_stud_books, ueln_sequence, codigo_caso_sequence) |
| **Enums** | 5 | 4 | 6 | 9 | 12 | **11** (+ sexo, estado_nacimiento, estado_validacion_genealogica, estado_dna, estado_certificado, tipo_raza, tipo_validacion_genealogica, tipo_fallback, tipo_notificacion, estado_job_reintento, estado_consentimiento) |
| **Transacciones** | Simples | Simples | Complejas (6 ops) | CRUD con optimistic locking | Detect + Resolve atómico | **Registro + Validación + Certificación atómico** |
| **Audit trail** | Básico | Básico | Exhaustivo (migración) | Exhaustivo (CRUD) | Exhaustivo + ML decisions + Ethics audit | **Exhaustivo + genealogía + certificación + DNA** |
| **Append-only tables** | 0 | 0 | 3 | 2 | 2 | **3** (audit_entries, consentimientos_dna, notificaciones_senasa) |
| **Optimistic locking** | No | No | Sí | Sí | Sí | **Sí** (nacimientos, certificados, validaciones) |
| **Soft delete** | No | No | No | Sí | Sí | **Sí** (nacimientos, certificados) |
| **Cifrado column-level** | No | No | No | No | Sí (features ML) | **Sí** (datos DNA, fotos) |
| **ZKP para datos** | No | No | No | No | Sí (features ML) | **Sí** (datos DNA) |
| **Circuit breaker state** | No | No | No | Sí | Sí (ML + GPU) | **Sí** (Stud Book + SENASA + KIZUSHI) |
| **Jobs de reintento** | No | No | No | No | No | **Sí** (certificados, notificaciones, genealogía) |
| **Secuencias únicas** | No | No | No | No | No | **Sí** (UELN, código caso) |
| **Consentimientos** | No | No | No | No | No | **Sí** (DNA GDPR Art. 9) |
| **Fallback tracking** | No | No | No | Sí | Sí | **Sí** (3 tipos de fallback) |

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
| `04_Initial_Domain_Model.md` (UMA-06) | **Fuente**: entidades y VOs que se mapean a tablas |
| `08_Final_Class_Design.md` (UMA-06) | **Refina**: clases concretas con atributos |
| `09_Modern_Artifacts.md` (UMA-06) | **Complementa**: Data Flow Diagrams |
| `11_UC_Specific_Security_Threats.md` (UMA-06) | **Protege**: amenazas a datos |
| `10_Privacy_Retention_LegalHold.md` (EPIC) | **Rige**: políticas de privacidad y retención |
| `02_Equine_Lifecycle_State_Model.md` (EPIC) | **Complementa**: estado del equino |
| `04_Identifier_Standards.md` (EPIC) | **Complementa**: estándares de identificación |

---

## 2. Principios de Modelado de Datos

### 2.1. Los 17 Principios

| # | Principio | Descripción | Implementación en UC06 |
|---|-----------|-------------|----------------------|
| **DM1** | **Single Source of Truth** | Cada dato tiene una única fuente autorizada | `uma.nacimientos` es la fuente de registro |
| **DM2** | **Normalization (3NF)** | Minimizar redundancia | Tablas separadas para nacimientos, certificados, validaciones, DNA, genealogías |
| **DM3** | **Immutability for Audit** | Los datos históricos no se modifican | `uma.audit_entries`, `uma.consentimientos_dna`, `uma.notificaciones_senasa` son append-only |
| **DM4** | **Soft Deletes** | Los datos no se borran físicamente | Columnas `deleted_at` y `activo` en nacimientos y certificados |
| **DM5** | **Multi-Tenancy Isolation** | Datos de tenants aislados | RLS (Row Level Security) por `tenant_id` |
| **DM6** | **Encryption at Rest** | Datos sensibles cifrados | AES-256-GCM para datos DNA y fotos |
| **DM7** | **Type Safety** | Tipos de datos estrictos | UUID, TIMESTAMPTZ, ENUMs, CHECK constraints |
| **DM8** | **Performance by Design** | Índices para queries críticos | Índices B-Tree en equino_id, madre_id, padre_id, fecha_nacimiento, estado |
| **DM9** | **Scalability** | Diseñado para crecer | Particionamiento por `tenant_id` y `fecha_nacimiento` |
| **DM10** | **Privacy by Default** | Minimización de datos expuestos | Vistas con masking para perfiles públicos |
| **DM11** | **Regulatory Compliance by Design** | Cumplimiento normativo integrado | ISO 11784/11785, UELN, SENASA, Ley 14.346 |
| **DM12** | **Ethics Compliance by Design** | Ética en IA y datos sensibles integrada | GDPR Art. 9 para datos DNA |
| **DM13** | **Genealogy-Centric** | Genealogía como eje central | Entidades relacionadas con padres verificados |
| **DM14** | **Certification-Aware** | Certificación con validez legal | Certificados con PQC + LTV |
| **DM15** | **Fallback-Aware** | Resiliencia ante fallos externos | Tablas de tickets, jobs de reintento |
| **DM16** | **Consent-Aware** | Consentimientos versionados | Tabla de consentimientos DNA |
| **DM17** | **Optimistic Locking** | Prevención de race conditions | Campo `version` en nacimientos, certificados, validaciones |

### 2.2. Comparación: Modelo UMA-01 vs. UMA-02 vs. UMA-03 vs. UMA-04 vs. UMA-05 vs. UMA-06

| Aspecto | UMA-01 | UMA-02 | UMA-03 | UMA-04 | UMA-05 | UMA-06 |
|---------|--------|--------|--------|--------|--------|--------|
| **Tablas principales** | `equinos` | `equinos_nn` | `equinos` (update) | `identificadores` | `detecciones_duplicados` | **`nacimientos`** |
| **Tablas de audit** | 0 | 0 | 3 | 2 | 2 | **3** (audit_entries, consentimientos_dna, notificaciones_senasa) |
| **Tablas de genealogía** | 0 | 0 | 0 | 0 | 0 | **3** (genealogias, validaciones_genealogicas, verificaciones_dna) |
| **Tablas de certificación** | 0 | 0 | 0 | 0 | 0 | **2** (certificados_nacimiento, tickets_validacion_manual) |
| **Tablas de fallback** | 0 | 0 | 0 | 0 | 0 | **2** (jobs_reintento, notificaciones_stud_books) |
| **Tablas de secuencias** | 0 | 0 | 0 | 0 | 0 | **2** (ueln_sequence, codigo_caso_sequence) |
| **Enums** | 5 | 4 | 6 | 9 | 12 | **11** |
| **Constraints CHECK** | 8 | 10 | 12 | 15 | 25+ | **30+** |
| **Triggers** | 1 | 3 | 5 | 8 | 12+ | **15+** |
| **Índices** | 10 | 15 | 18 | 20 | 30+ | **35+** |
| **Vistas** | 1 | 2 | 2 | 3 | 4 | **5** |
| **RLS Policies** | 4 | 7 | 7 | 5 | 8 | **10** |
| **Cifrado column-level** | No | No | No | No | Sí | **Sí** (DNA + fotos) |
| **ZKP para datos** | No | No | No | No | Sí | **Sí** (DNA) |
| **Circuit breaker state** | No | No | No | Sí | Sí | **Sí** (3 circuit breakers) |
| **Jobs de reintento** | No | No | No | No | No | **Sí** |
| **Consentimientos** | No | No | No | No | No | **Sí** |
| **Secuencias únicas** | No | No | No | No | No | **Sí** (UELN + código caso) |

---

## 3. Modelo Lógico de Datos (ERD)

### 3.1. Diagrama Entidad-Relación

```plantuml
@startuml UC06_ERD
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9
skinparam entity {
    BackgroundColor #E3F2FD
    BorderColor #1976D2
}

title Modelo Lógico de Datos (ERD) — UC06 (疾風)

entity "uma.equinos" as equinos {
  * id : UUID <<PK>>
  --
  did_definitivo : VARCHAR(255) <<UK>>
  nombre : VARCHAR(100)
  estado_vital : estado_vital_enum
  tenant_id : UUID <<FK>>
  version : INTEGER
}

entity "uma.nacimientos" as nacimientos {
  * id : UUID <<PK>>
  --
  equino_id : UUID <<FK>>
  madre_id : UUID <<FK>>
  padre_id : UUID <<FK>>
  fecha_nacimiento : DATE
  lugar_nacimiento : VARCHAR(255)
  sexo : sexo_enum
  raza : VARCHAR(100)
  color_capa : VARCHAR(100)
  caracteristicas_distintivas : TEXT
  ueln_provisional : VARCHAR(50) <<UK>>
  codigo_caso : VARCHAR(50) <<UK>>
  estado : estado_nacimiento_enum
  notificado_senasa : BOOLEAN
  notificado_stud_books : BOOLEAN
  notificacion_senasa_pendiente : BOOLEAN
  tenant_id : UUID
  version : INTEGER
  activo : BOOLEAN
  deleted_at : TIMESTAMPTZ
}

entity "uma.certificados_nacimiento" as certificados {
  * id : UUID <<PK>>
  --
  nacimiento_id : UUID <<FK>>
  equino_id : UUID <<FK>>
  tipo : estado_certificado_enum
  fecha_emision : TIMESTAMPTZ
  fecha_expiracion : TIMESTAMPTZ
  contenido : JSONB
  firma_pqc : JSONB
  ltv_archive_ref : VARCHAR(255)
  tenant_id : UUID
  version : INTEGER
  activo : BOOLEAN
  deleted_at : TIMESTAMPTZ
}

entity "uma.validaciones_genealogicas" as validaciones {
  * id : UUID <<PK>>
  --
  nacimiento_id : UUID <<FK>>
  stud_book_id : UUID <<FK>>
  tipo_validacion : tipo_validacion_genealogica_enum
  estado : estado_validacion_genealogica_enum
  pureza_raza : BOOLEAN
  lineas_sangre : JSONB
  ticket_validacion_manual : UUID <<FK>>
  fecha_validacion : TIMESTAMPTZ
  audit_entry_id : UUID <<FK>>
  tenant_id : UUID
  version : INTEGER
}

entity "uma.verificaciones_dna" as verificaciones_dna {
  * id : UUID <<PK>>
  --
  nacimiento_id : UUID <<FK>>
  laboratorio_id : UUID <<FK>>
  veterinario_did : VARCHAR(255)
  estado : estado_dna_enum
  resultado_dna : JSONB
  fecha_solicitud : TIMESTAMPTZ
  fecha_resultado : TIMESTAMPTZ
  datos_cifrados : JSONB
  zkp_proof : JSONB
  consentimiento_id : UUID <<FK>>
  audit_entry_id : UUID <<FK>>
  tenant_id : UUID
  version : INTEGER
}

entity "uma.genealogias" as genealogias {
  * id : UUID <<PK>>
  --
  nacimiento_id : UUID <<FK>>
  equino_id : UUID <<FK>>
  madre_id : UUID <<FK>>
  padre_id : UUID <<FK>>
  generacion : INTEGER
  pureza_raza : BOOLEAN
  lineas_sangre : JSONB
  validada_por_uma11 : BOOLEAN
  tenant_id : UUID
  version : INTEGER
}

entity "uma.tickets_validacion_manual" as tickets {
  * id : UUID <<PK>>
  --
  nacimiento_id : UUID <<FK>>
  validacion_id : UUID <<FK>>
  razon : TEXT
  estado : estado_ticket_enum
  asignado_a : VARCHAR(255)
  fecha_asignacion : TIMESTAMPTZ
  fecha_resolucion : TIMESTAMPTZ
  resuelto_por : VARCHAR(255)
  resultado : TEXT
  tenant_id : UUID
}

entity "uma.jobs_reintento" as jobs {
  * id : UUID <<PK>>
  --
  tipo_job : VARCHAR(100)
  referencia_id : UUID
  datos : JSONB
  estado : estado_job_reintento_enum
  intentos : INTEGER
  max_intentos : INTEGER
  proximo_reintento : TIMESTAMPTZ
  ultimo_error : TEXT
  tenant_id : UUID
}

entity "uma.consentimientos_dna" as consentimientos {
  * id : UUID <<PK>>
  --
  actor_did : VARCHAR(255)
  nacimiento_id : UUID <<FK>>
  tipo_consentimiento : VARCHAR(100)
  version : INTEGER
  estado : estado_consentimiento_enum
  fecha_otorgamiento : TIMESTAMPTZ
  fecha_revocacion : TIMESTAMPTZ
  firma_digital : JSONB
  tenant_id : UUID
}

entity "uma.notificaciones_senasa" as notif_senasa {
  * id : UUID <<PK>>
  --
  nacimiento_id : UUID <<FK>>
  estado : estado_notificacion_enum
  fecha_envio : TIMESTAMPTZ
  fecha_confirmacion : TIMESTAMPTZ
  respuesta_senasa : JSONB
  intentos : INTEGER
  tenant_id : UUID
}

entity "uma.notificaciones_stud_books" as notif_stud {
  * id : UUID <<PK>>
  --
  nacimiento_id : UUID <<FK>>
  stud_book_id : UUID <<FK>>
  estado : estado_notificacion_enum
  fecha_envio : TIMESTAMPTZ
  fecha_confirmacion : TIMESTAMPTZ
  respuesta_stud_book : JSONB
  intentos : INTEGER
  tenant_id : UUID
}

entity "uma.ueln_sequence" as ueln_seq {
  * id : UUID <<PK>>
  --
  pais : VARCHAR(3)
  anio : INTEGER
  secuencia_actual : INTEGER
  tenant_id : UUID
}

entity "uma.codigo_caso_sequence" as codigo_seq {
  * id : UUID <<PK>>
  --
  anio : INTEGER
  secuencia_actual : INTEGER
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

entity "uma.fotos_nacimiento" as fotos {
  * id : UUID <<PK>>
  --
  nacimiento_id : UUID <<FK>>
  url : VARCHAR(500)
  hash : VARCHAR(128)
  fecha : TIMESTAMPTZ
  datos_cifrados : JSONB
  tenant_id : UUID
}

equinos ||--o{ nacimientos : "origen 0..*"
equinos ||--o{ nacimientos : "madre 0..*"
equinos ||--o{ nacimientos : "padre 0..*"
equinos ||--o{ certificados : "emite 0..*"
equinos ||--o{ genealogias : "hijo 0..*"
equinos ||--o{ genealogias : "madre 0..*"
equinos ||--o{ genealogias : "padre 0..*"

nacimientos ||--o| certificados : "tiene certificado 0..1"
nacimientos ||--o| validaciones : "tiene validación 0..1"
nacimientos ||--o| verificaciones_dna : "tiene verificación DNA 0..*"
nacimientos ||--o| genealogias : "tiene genealogía 0..1"
nacimientos ||--o| tickets : "tiene ticket 0..1"
nacimientos ||--o| notif_senasa : "notifica SENASA 0..*"
nacimientos ||--o| notif_stud : "notifica stud books 0..*"
nacimientos ||--o| fotos : "tiene fotos 0..*"
nacimientos ||--o| consentimientos : "consentimientos DNA 0..*"

validaciones }o--|| tickets : "resuelto con 0..1"
verificaciones_dna }o--|| consentimientos : "con consentimiento 1"
verificaciones_dna }o--|| audit : "firmado con 1"
validaciones }o--|| audit : "firmado con 1"
certificados }o--|| audit : "referencia 1"
jobs }o--|| nacimientos : "reintento de 0..1"

note right of nacimientos
  **Tabla Principal:**
  - Información básica del nacimiento
  - Vinculación con padres
  - UELN provisional único
  - Código de caso único
  - Optimistic locking
end note

note right of certificados
  **Certificados con Validez Legal:**
  - Firma PQC + LTV
  - Almacenado en S3 WORM
  - Temporal o permanente
  - Optimistic locking
end note

note right of verificaciones_dna
  **Datos DNA Cifrados:**
  - AES-256-GCM
  - ZKP proof
  - GDPR Art. 9 compliance
  - Trigger de cifrado automático
end note

note right of audit
  **Append-Only:**
  - Inmutable
  - Triggers de prevención
  - Compliance ISO 27001
  - Firmas PQC + LTV
end note

note right of consentimientos
  **Consentimientos DNA:**
  - Versionados
  - Firmas digitales
  - GDPR Art. 9 compliance
  - Append-only
end note

@enduml
```

### 3.2. Descripción de Entidades

| Entidad | Tipo | Descripción | Cardinalidad con Equino | Operación en UC06 |
|---------|------|-------------|------------------------|-------------------|
| **equinos** | Aggregate Root | Datos principales del equino (lectura + versionado) | 1 | READ + UPDATE version |
| **nacimientos** | Entity principal | Registros de nacimientos con información genealógica | 0..* | **CRUD completo** |
| **certificados_nacimiento** | Entity de certificación | Certificados de nacimiento con validez legal | 0..* | INSERT + UPDATE + soft delete |
| **validaciones_genealogicas** | Entity de validación | Validaciones con stud books oficiales | 0..* | INSERT + UPDATE |
| **verificaciones_dna** | Entity de verificación | Verificaciones DNA opcionales | 0..* | INSERT + UPDATE |
| **genealogias** | Entity de genealogía | Relaciones padre-madre-hijo | 0..* | INSERT + UPDATE |
| **tickets_validacion_manual** | Entity de fallback | Tickets de validación manual | 0..* | INSERT + UPDATE |
| **jobs_reintento** | Entity de reintento | Jobs de reintento programados | 0..* | INSERT + UPDATE |
| **consentimientos_dna** | Entity de consentimiento | Consentimientos DNA versionados (append-only) | 0..* | INSERT (append-only) |
| **notificaciones_senasa** | Entity de notificación | Notificaciones a SENASA (append-only) | 0..* | INSERT (append-only) |
| **notificaciones_stud_books** | Entity de notificación | Notificaciones a stud books | 0..* | INSERT + UPDATE |
| **ueln_sequence** | Entity de secuencia | Secuencia de UELN provisional | 0..* | UPDATE |
| **codigo_caso_sequence** | Entity de secuencia | Secuencia de código de caso | 0..* | UPDATE |
| **audit_entries** | Entity de audit | Audit trail inmutable (append-only) | 0..* | INSERT (append-only) |
| **fotos_nacimiento** | Entity de fotos | Fotos del potro cifradas | 0..* | INSERT |

### 3.3. Value Objects (Embedded en Tablas)

| Value Object | Tabla | Columna | Tipo | Descripción |
|--------------|-------|---------|------|-------------|
| **UELNProvisional** | nacimientos | ueln_provisional | VARCHAR(50) | Formato PAÍS-AÑO-SECUENCIA |
| **CodigoCaso** | nacimientos | codigo_caso | VARCHAR(50) | Formato NAC-AÑO-SECUENCIA |
| **FechaNacimiento** | nacimientos | fecha_nacimiento | DATE | Fecha de nacimiento |
| **LugarNacimiento** | nacimientos | lugar_nacimiento | VARCHAR(255) | Lugar de nacimiento |
| **Sexo** | nacimientos | sexo | ENUM | Macho/Hembra/Capon |
| **Raza** | nacimientos | raza | VARCHAR(100) | Raza del potro |
| **ColorCapa** | nacimientos | color_capa | VARCHAR(100) | Color/capa |
| **CaracteristicasDistintivas** | nacimientos | caracteristicas_distintivas | TEXT | Características |
| **ResultadoDNA** | verificaciones_dna | resultado_dna | JSONB | Resultado de verificación DNA |
| **FirmaHibrida** | certificados, audit_entries | firma_pqc | JSONB | Ed25519 + ML-DSA-65 + timestamp + LTV |
| **ContenidoCertificado** | certificados | contenido | JSONB | Contenido del certificado |
| **ZKPProof** | verificaciones_dna | zkp_proof | JSONB | Zero-Knowledge Proof |
| **DatosCifrados** | verificaciones_dna, fotos | datos_cifrados | JSONB | Datos cifrados con AES-256-GCM |
| **Consentimiento** | consentimientos_dna | (varias columnas) | — | Consentimiento versionado |
| **RespuestaSENASA** | notificaciones_senasa | respuesta_senasa | JSONB | Respuesta de SENASA |
| **RespuestaStudBook** | notificaciones_stud_books | respuesta_stud_book | JSONB | Respuesta de stud book |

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

-- NUEVAS enumeraciones para UC06
CREATE TYPE uma.estado_nacimiento_enum AS ENUM (
    'Registrado',
    'PendienteValidacion',
    'Validado',
    'ConDNA',
    'SinDNA',
    'DuplicadoDetectado',
    'PendienteManual',
    'Cancelado'
);

CREATE TYPE uma.estado_validacion_genealogica_enum AS ENUM (
    'Pendiente',
    'EnProceso',
    'Validada',
    'Rechazada',
    'PendienteManual',
    'TicketCreado'
);

CREATE TYPE uma.estado_dna_enum AS ENUM (
    'NoSolicitado',
    'Solicitado',
    'MuestrasTomadas',
    'EnProceso',
    'Verificado',
    'Inconsistente',
    'Fallido'
);

CREATE TYPE uma.estado_certificado_enum AS ENUM (
    'Pendiente',
    'Emitiendo',
    'Temporal',
    'Permanente',
    'Expirado',
    'Reintentando'
);

CREATE TYPE uma.tipo_raza_enum AS ENUM (
    'Criollo',
    'CuartoDeMilla',
    'PuraSangre',
    'Araba',
    'Appaloosa',
    'Paint',
    'Otra'
);

CREATE TYPE uma.tipo_validacion_genealogica_enum AS ENUM (
    'Automatica',
    'Manual',
    'Mixta'
);

CREATE TYPE umna.tipo_fallback_enum AS ENUM (
    'ValidacionManual',
    'NotificacionDiferida',
    'CertificadoTemporal'
);

CREATE TYPE uma.tipo_notificacion_enum AS ENUM (
    'SENASA',
    'StudBook',
    'Propietario',
    'Coordinador',
    'Veterinario'
);

CREATE TYPE uma.estado_job_reintento_enum AS ENUM (
    'Pendiente',
    'Ejecutando',
    'Completado',
    'Fallido',
    'Cancelado'
);

CREATE TYPE uma.estado_consentimiento_enum AS ENUM (
    'Pendiente',
    'Otorgado',
    'Revocado',
    'Expirado'
);

CREATE TYPE uma.estado_ticket_enum AS ENUM (
    'Abierto',
    'Asignado',
    'EnProceso',
    'Resuelto',
    'Rechazado',
    'Cancelado'
);

CREATE TYPE uma.estado_notificacion_enum AS ENUM (
    'Pendiente',
    'Enviada',
    'Confirmada',
    'Fallida',
    'Reintentando'
);
```

### 4.2. Tabla Principal: `uma.nacimientos` (CRUD Completo)

```sql
-- Tabla principal de nacimientos
CREATE TABLE uma.nacimientos (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    equino_id UUID NOT NULL REFERENCES uma.equinos(id) ON DELETE CASCADE,
    madre_id UUID NOT NULL REFERENCES uma.equinos(id),
    padre_id UUID NOT NULL REFERENCES uma.equinos(id),
    fecha_nacimiento DATE NOT NULL,
    lugar_nacimiento VARCHAR(255) NOT NULL,
    sexo uma.sexo_enum NOT NULL,
    raza VARCHAR(100) NOT NULL,
    color_capa VARCHAR(100),
    caracteristicas_distintivas TEXT,
    ueln_provisional VARCHAR(50) NOT NULL,
    codigo_caso VARCHAR(50) NOT NULL,
    estado uma.estado_nacimiento_enum NOT NULL DEFAULT 'Registrado',
    notificado_senasa BOOLEAN NOT NULL DEFAULT FALSE,
    notificado_stud_books BOOLEAN NOT NULL DEFAULT FALSE,
    notificacion_senasa_pendiente BOOLEAN NOT NULL DEFAULT FALSE,
    tenant_id UUID NOT NULL,
    version INTEGER NOT NULL DEFAULT 1,
    activo BOOLEAN NOT NULL DEFAULT TRUE,
    deleted_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de nacimiento
    CONSTRAINT chk_nacimientos_fecha_valida CHECK (
        fecha_nacimiento <= CURRENT_DATE AND
        fecha_nacimiento >= '1950-01-01'::DATE
    ),
    CONSTRAINT chk_nacimientos_equinos_diferentes CHECK (
        equino_id != madre_id AND
        equino_id != padre_id AND
        madre_id != padre_id
    ),
    CONSTRAINT chk_nacimientos_ueln_formato CHECK (
        ueln_provisional ~ '^[A-Z]{3}-\d{4}-\d{6}$'
    ),
    CONSTRAINT chk_nacimientos_codigo_formato CHECK (
        codigo_caso ~ '^NAC-\d{4}-\d{6}$'
    ),
    CONSTRAINT chk_nacimientos_raza_valida CHECK (
        raza IN ('Criollo', 'CuartoDeMilla', 'PuraSangre', 'Araba', 'Appaloosa', 'Paint', 'Otra')
    ),
    CONSTRAINT chk_nacimientos_lugar_no_vacio CHECK (
        LENGTH(TRIM(lugar_nacimiento)) > 0
    ),
    
    -- Constraints de soft delete
    CONSTRAINT chk_nacimientos_soft_delete CHECK (
        (deleted_at IS NULL AND activo = TRUE) OR
        (deleted_at IS NOT NULL AND activo = FALSE)
    ),
    
    -- Constraints de tenant
    CONSTRAINT chk_nacimientos_tenant CHECK (
        tenant_id = (SELECT tenant_id FROM uma.equinos WHERE id = equino_id)
    ),
    
    -- Unicidad
    CONSTRAINT uk_nacimientos_ueln UNIQUE (ueln_provisional),
    CONSTRAINT uk_nacimientos_codigo UNIQUE (codigo_caso),
    CONSTRAINT uk_nacimientos_equino_fecha UNIQUE (equino_id, fecha_nacimiento, madre_id, padre_id) WHERE deleted_at IS NULL
);

-- Índices críticos para UC06
CREATE INDEX idx_nacimientos_equino ON uma.nacimientos(equino_id);
CREATE INDEX idx_nacimientos_madre ON uma.nacimientos(madre_id);
CREATE INDEX idx_nacimientos_padre ON uma.nacimientos(padre_id);
CREATE INDEX idx_nacimientos_estado ON uma.nacimientos(estado);
CREATE INDEX idx_nacimientos_tenant ON uma.nacimientos(tenant_id);
CREATE INDEX idx_nacimientos_fecha ON uma.nacimientos(fecha_nacimiento DESC);
CREATE INDEX idx_nacimientos_raza ON una.nacimientos(raza);
CREATE INDEX idx_nacimientos_senasa ON uma.nacimientos(notificado_senasa) WHERE notificado_senasa = FALSE;
CREATE INDEX idx_nacimientos_stud_books ON uma.nacimientos(notificado_stud_books) WHERE notificado_stud_books = FALSE;
CREATE INDEX idx_nacimientos_pendientes ON uma.nacimientos(fecha_nacimiento) WHERE estado IN ('PendienteValidacion', 'PendienteManual');

-- Trigger para updated_at
CREATE OR REPLACE FUNCTION uma.update_nacimientos_updated_at()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER nacimientos_updated_at
    BEFORE UPDATE ON uma.nacimientos
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_nacimientos_updated_at();

-- Trigger para validar transiciones de estado
CREATE OR REPLACE FUNCTION uma.validar_transicion_estado_nacimiento()
RETURNS TRIGGER AS $$
BEGIN
    -- Transiciones válidas según máquina de estados
    IF OLD.estado = 'Registrado' AND NEW.estado NOT IN ('PendienteValidacion', 'DuplicadoDetectado', 'Cancelado') THEN
        RAISE EXCEPTION 'Transición inválida: Registrado → %', NEW.estado;
    END IF;
    
    IF OLD.estado = 'PendienteValidacion' AND NEW.estado NOT IN ('Validado', 'PendienteManual', 'DuplicadoDetectado', 'Cancelado') THEN
        RAISE EXCEPTION 'Transición inválida: PendienteValidacion → %', NEW.estado;
    END IF;
    
    IF OLD.estado = 'PendienteManual' AND NEW.estado NOT IN ('Validado', 'Rechazado', 'Cancelado') THEN
        RAISE EXCEPTION 'Transición inválida: PendienteManual → %', NEW.estado;
    END IF;
    
    IF OLD.estado = 'Validado' AND NEW.estado NOT IN ('ConDNA', 'SinDNA', 'Cancelado') THEN
        RAISE EXCEPTION 'Transición inválida: Validado → %', NEW.estado;
    END IF;
    
    IF OLD.estado IN ('ConDNA', 'SinDNA') AND NEW.estado NOT IN ('Cancelado') THEN
        RAISE EXCEPTION 'Transición inválida: % → %', OLD.estado, NEW.estado;
    END IF;
    
    IF OLD.estado = 'DuplicadoDetectado' AND NEW.estado NOT IN ('Cancelado') THEN
        RAISE EXCEPTION 'Transición inválida: DuplicadoDetectado → %', NEW.estado;
    END IF;
    
    IF OLD.estado = 'Rechazado' AND NEW.estado NOT IN ('Cancelado') THEN
        RAISE EXCEPTION 'Transición inválida: Rechazado → %', NEW.estado;
    END IF;
    
    IF OLD.estado = 'Cancelado' THEN
        RAISE EXCEPTION 'No se permite transición desde estado Cancelado';
    END IF;
    
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER nacimientos_validar_transicion_estado
    BEFORE UPDATE OF estado ON uma.nacimientos
    FOR EACH ROW
    WHEN (OLD.estado IS DISTINCT FROM NEW.estado)
    EXECUTE FUNCTION uma.validar_transicion_estado_nacimiento();

-- Trigger para optimistic locking
CREATE OR REPLACE FUNCTION uma.validar_optimistic_locking_nacimientos()
RETURNS TRIGGER AS $$
BEGIN
    IF NEW.version <= OLD.version THEN
        RAISE EXCEPTION 'Optimistic locking conflict: expected version > %, got %', OLD.version, NEW.version;
    END IF;
    
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER nacimientos_optimistic_locking
    BEFORE UPDATE ON uma.nacimientos
    FOR EACH ROW
    WHEN (OLD.version IS DISTINCT FROM NEW.version)
    EXECUTE FUNCTION uma.validar_optimistic_locking_nacimientos();

-- RLS
ALTER TABLE uma.nacimientos ENABLE ROW LEVEL SECURITY;
CREATE POLICY nacimientos_tenant_isolation ON uma.nacimientos
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT, UPDATE ON uma.nacimientos TO uma_app_role;
REVOKE DELETE ON uma.nacimientos FROM uma_app_role; -- Solo soft delete
```

### 4.3. Tabla Nueva: `uma.certificados_nacimiento`

```sql
-- Tabla de certificados de nacimiento con validez legal
CREATE TABLE uma.certificados_nacimiento (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    nacimiento_id UUID NOT NULL REFERENCES uma.nacimientos(id) ON DELETE CASCADE,
    equino_id UUID NOT NULL REFERENCES uma.equinos(id),
    tipo uma.estado_certificado_enum NOT NULL DEFAULT 'Pendiente',
    fecha_emision TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    fecha_expiracion TIMESTAMPTZ,
    contenido JSONB NOT NULL,
    firma_pqc JSONB,
    ltv_archive_ref VARCHAR(255),
    tenant_id UUID NOT NULL,
    version INTEGER NOT NULL DEFAULT 1,
    activo BOOLEAN NOT NULL DEFAULT TRUE,
    deleted_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de certificado
    CONSTRAINT chk_certificados_temporal_expiracion CHECK (
        tipo != 'Temporal' OR fecha_expiracion IS NOT NULL
    ),
    CONSTRAINT chk_certificados_temporal_limite CHECK (
        tipo != 'Temporal' OR fecha_expiracion - fecha_emision <= INTERVAL '30 days'
    ),
    CONSTRAINT chk_certificados_permanente_sin_expiracion CHECK (
        tipo != 'Permanente' OR fecha_expiracion IS NULL
    ),
    CONSTRAINT chk_certificados_firma_si_permanente CHECK (
        tipo != 'Permanente' OR (firma_pqc IS NOT NULL AND ltv_archive_ref IS NOT NULL)
    ),
    CONSTRAINT chk_certificados_contenido_no_vacio CHECK (
        jsonb_typeof(contenido) = 'object' AND
        jsonb_array_length(jsonb_object_keys(contenido)) > 0
    ),
    
    -- Constraints de soft delete
    CONSTRAINT chk_certificados_soft_delete CHECK (
        (deleted_at IS NULL AND activo = TRUE) OR
        (deleted_at IS NOT NULL AND activo = FALSE)
    ),
    
    -- Unicidad
    CONSTRAINT uk_certificados_nacimiento_activo UNIQUE (nacimiento_id) WHERE deleted_at IS NULL AND activo = TRUE
);

-- Índices
CREATE INDEX idx_certificados_nacimiento ON uma.certificados_nacimiento(nacimiento_id);
CREATE INDEX idx_certificados_equino ON uma.certificados_nacimiento(equino_id);
CREATE INDEX idx_certificados_tipo ON uma.certificados_nacimiento(tipo);
CREATE INDEX idx_certificados_tenant ON uma.certificados_nacimiento(tenant_id);
CREATE INDEX idx_certificados_fecha_emision ON uma.certificados_nacimiento(fecha_emision DESC);
CREATE INDEX idx_certificados_expiracion ON uma.certificados_nacimiento(fecha_expiracion) WHERE tipo = 'Temporal' AND fecha_expiracion < NOW();
CREATE INDEX idx_certificados_contenido ON uma.certificados_nacimiento USING GIN (contenido);
CREATE INDEX idx_certificados_firma ON una.certificados_nacimiento USING GIN (firma_pqc) WHERE firma_pqc IS NOT NULL;

-- Trigger para updated_at
CREATE TRIGGER certificados_updated_at
    BEFORE UPDATE ON uma.certificados_nacimiento
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_nacimientos_updated_at();

-- Trigger para validar transiciones de estado
CREATE OR REPLACE FUNCTION uma.validar_transicion_estado_certificado()
RETURNS TRIGGER AS $$
BEGIN
    IF OLD.tipo = 'Pendiente' AND NEW.tipo NOT IN ('Emitiendo', 'Cancelado') THEN
        RAISE EXCEPTION 'Transición inválida: Pendiente → %', NEW.tipo;
    END IF;
    
    IF OLD.tipo = 'Emitiendo' AND NEW.tipo NOT IN ('Temporal', 'Permanente', 'Cancelado') THEN
        RAISE EXCEPTION 'Transición inválida: Emitiendo → %', NEW.tipo;
    END IF;
    
    IF OLD.tipo = 'Temporal' AND NEW.tipo NOT IN ('Reintentando', 'Permanente', 'Expirado', 'Cancelado') THEN
        RAISE EXCEPTION 'Transición inválida: Temporal → %', NEW.tipo;
    END IF;
    
    IF OLD.tipo = 'Reintentando' AND NEW.tipo NOT IN ('Permanente', 'Temporal', 'Expirado', 'Cancelado') THEN
        RAISE EXCEPTION 'Transición inválida: Reintentando → %', NEW.tipo;
    END IF;
    
    IF OLD.tipo IN ('Permanente', 'Expirado', 'Cancelado') THEN
        RAISE EXCEPTION 'No se permite transición desde estado %', OLD.tipo;
    END IF;
    
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER certificados_validar_transicion_estado
    BEFORE UPDATE OF tipo ON uma.certificados_nacimiento
    FOR EACH ROW
    WHEN (OLD.tipo IS DISTINCT FROM NEW.tipo)
    EXECUTE FUNCTION uma.validar_transicion_estado_certificado();

-- Trigger para optimistic locking
CREATE TRIGGER certificados_optimistic_locking
    BEFORE UPDATE ON uma.certificados_nacimiento
    FOR EACH ROW
    WHEN (OLD.version IS DISTINCT FROM NEW.version)
    EXECUTE FUNCTION uma.validar_optimistic_locking_nacimientos();

-- RLS
ALTER TABLE uma.certificados_nacimiento ENABLE ROW LEVEL SECURITY;
CREATE POLICY certificados_tenant_isolation ON uma.certificados_nacimiento
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT, UPDATE ON uma.certificados_nacimiento TO uma_app_role;
REVOKE DELETE ON uma.certificados_nacimiento FROM uma_app_role; -- Solo soft delete
```

### 4.4. Tabla Nueva: `uma.validaciones_genealogicas`

```sql
-- Tabla de validaciones genealógicas con stud books
CREATE TABLE uma.validaciones_genealogicas (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    nacimiento_id UUID NOT NULL REFERENCES uma.nacimientos(id) ON DELETE CASCADE,
    stud_book_id UUID REFERENCES uma.stud_books(id),
    tipo_validacion uma.tipo_validacion_genealogica_enum NOT NULL DEFAULT 'Automatica',
    estado uma.estado_validacion_genealogica_enum NOT NULL DEFAULT 'Pendiente',
    pureza_raza BOOLEAN,
    lineas_sangre JSONB,
    ticket_validacion_manual UUID REFERENCES uma.tickets_validacion_manual(id),
    fecha_validacion TIMESTAMPTZ,
    audit_entry_id UUID NOT NULL REFERENCES uma.audit_entries(id),
    tenant_id UUID NOT NULL,
    version INTEGER NOT NULL DEFAULT 1,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de validación
    CONSTRAINT chk_validaciones_ticket_si_pendiente_manual CHECK (
        estado != 'PendienteManual' OR ticket_validacion_manual IS NOT NULL
    ),
    CONSTRAINT chk_validaciones_fecha_si_validada CHECK (
        estado NOT IN ('Validada', 'Rechazada') OR fecha_validacion IS NOT NULL
    ),
    CONSTRAINT chk_validaciones_pureza_si_validada CHECK (
        estado != 'Validada' OR pureza_raza IS NOT NULL
    ),
    CONSTRAINT chk_validaciones_tipo_consistente CHECK (
        (tipo_validacion = 'Automatica' AND stud_book_id IS NOT NULL) OR
        (tipo_validacion = 'Manual' AND ticket_validacion_manual IS NOT NULL) OR
        (tipo_validacion = 'Mixta')
    ),
    
    -- Unicidad
    CONSTRAINT uk_validaciones_nacimiento UNIQUE (nacimiento_id)
);

-- Índices
CREATE INDEX idx_validaciones_nacimiento ON uma.validaciones_genealogicas(nacimiento_id);
CREATE INDEX idx_validaciones_stud_book ON uma.validaciones_genealogicas(stud_book_id);
CREATE INDEX idx_validaciones_estado ON uma.validaciones_genealogicas(estado);
CREATE INDEX idx_validaciones_tenant ON uma.validaciones_genealogicas(tenant_id);
CREATE INDEX idx_validaciones_pendientes ON uma.validaciones_genealogicas(fecha_validacion) WHERE estado IN ('Pendiente', 'EnProceso');
CREATE INDEX idx_validaciones_lineas_sangre ON uma.validaciones_genealogicas USING GIN (lineas_sangre) WHERE lineas_sangre IS NOT NULL;

-- Trigger para updated_at
CREATE TRIGGER validaciones_updated_at
    BEFORE UPDATE ON uma.validaciones_genealogicas
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_nacimientos_updated_at();

-- Trigger para validar transiciones de estado
CREATE OR REPLACE FUNCTION uma.validar_transicion_estado_validacion()
RETURNS TRIGGER AS $$
BEGIN
    IF OLD.estado = 'Pendiente' AND NEW.estado NOT IN ('EnProceso', 'PendienteManual', 'Cancelado') THEN
        RAISE EXCEPTION 'Transición inválida: Pendiente → %', NEW.estado;
    END IF;
    
    IF OLD.estado = 'EnProceso' AND NEW.estado NOT IN ('Validada', 'Rechazada', 'PendienteManual', 'Cancelado') THEN
        RAISE EXCEPTION 'Transición inválida: EnProceso → %', NEW.estado;
    END IF;
    
    IF OLD.estado = 'PendienteManual' AND NEW.estado NOT IN ('TicketCreado', 'Cancelado') THEN
        RAISE EXCEPTION 'Transición inválida: PendienteManual → %', NEW.estado;
    END IF;
    
    IF OLD.estado = 'TicketCreado' AND NEW.estado NOT IN ('Validada', 'Rechazada', 'Cancelado') THEN
        RAISE EXCEPTION 'Transición inválida: TicketCreado → %', NEW.estado;
    END IF;
    
    IF OLD.estado IN ('Validada', 'Rechazada', 'Cancelado') THEN
        RAISE EXCEPTION 'No se permite transición desde estado %', OLD.estado;
    END IF;
    
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER validaciones_validar_transicion_estado
    BEFORE UPDATE OF estado ON uma.validaciones_genealogicas
    FOR EACH ROW
    WHEN (OLD.estado IS DISTINCT FROM NEW.estado)
    EXECUTE FUNCTION uma.validar_transicion_estado_validacion();

-- Trigger para optimistic locking
CREATE TRIGGER validaciones_optimistic_locking
    BEFORE UPDATE ON uma.validaciones_genealogicas
    FOR EACH ROW
    WHEN (OLD.version IS DISTINCT FROM NEW.version)
    EXECUTE FUNCTION uma.validar_optimistic_locking_nacimientos();

-- RLS
ALTER TABLE uma.validaciones_genealogicas ENABLE ROW LEVEL SECURITY;
CREATE POLICY validaciones_tenant_isolation ON uma.validaciones_genealogicas
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT, UPDATE ON uma.validaciones_genealogicas TO uma_app_role;
REVOKE DELETE ON uma.validaciones_genealogicas FROM uma_app_role;
```

### 4.5. Tabla Nueva: `uma.verificaciones_dna` (con Cifrado Automático)

```sql
-- Tabla de verificaciones DNA con cifrado automático
CREATE TABLE uma.verificaciones_dna (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    nacimiento_id UUID NOT NULL REFERENCES uma.nacimientos(id) ON DELETE CASCADE,
    laboratorio_id UUID NOT NULL REFERENCES uma.laboratorios_dna(id),
    veterinario_did VARCHAR(255) NOT NULL,
    estado uma.estado_dna_enum NOT NULL DEFAULT 'NoSolicitado',
    resultado_dna JSONB,
    fecha_solicitud TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    fecha_resultado TIMESTAMPTZ,
    datos_cifrados JSONB NOT NULL,
    zkp_proof JSONB,
    consentimiento_id UUID NOT NULL REFERENCES uma.consentimientos_dna(id),
    audit_entry_id UUID NOT NULL REFERENCES uma.audit_entries(id),
    tenant_id UUID NOT NULL,
    version INTEGER NOT NULL DEFAULT 1,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de verificación DNA
    CONSTRAINT chk_verificaciones_resultado_si_verificado CHECK (
        estado != 'Verificado' OR resultado_dna IS NOT NULL
    ),
    CONSTRAINT chk_verificaciones_fecha_si_completado CHECK (
        estado NOT IN ('Verificado', 'Inconsistente', 'Fallido') OR fecha_resultado IS NOT NULL
    ),
    CONSTRAINT chk_verificaciones_fecha_valida CHECK (
        fecha_resultado IS NULL OR fecha_resultado >= fecha_solicitud
    ),
    CONSTRAINT chk_verificaciones_zkp_si_muestras CHECK (
        estado NOT IN ('MuestrasTomadas', 'EnProceso', 'Verificado', 'Inconsistente', 'Fallido') OR zkp_proof IS NOT NULL
    ),
    CONSTRAINT chk_verificaciones_datos_cifrados CHECK (
        datos_cifrados ? 'encrypted' AND (datos_cifrados->>'encrypted')::BOOLEAN = TRUE
    ),
    CONSTRAINT chk_verificaciones_veterinario_did CHECK (
        veterinario_did ~ '^did:hayate:'
    ),
    
    -- Unicidad
    CONSTRAINT uk_verificaciones_nacimiento_laboratorio UNIQUE (nacimiento_id, laboratorio_id)
);

-- Índices
CREATE INDEX idx_verificaciones_nacimiento ON uma.verificaciones_dna(nacimiento_id);
CREATE INDEX idx_verificaciones_laboratorio ON uma.verificaciones_dna(laboratorio_id);
CREATE INDEX idx_verificaciones_estado ON uma.verificaciones_dna(estado);
CREATE INDEX idx_verificaciones_tenant ON uma.verificaciones_dna(tenant_id);
CREATE INDEX idx_verificaciones_veterinario ON uma.verificaciones_dna(veterinario_did);
CREATE INDEX idx_verificaciones_consentimiento ON uma.verificaciones_dna(consentimiento_id);
CREATE INDEX idx_verificaciones_fecha_solicitud ON uma.verificaciones_dna(fecha_solicitud DESC);
CREATE INDEX idx_verificaciones_resultado ON uma.verificaciones_dna USING GIN (resultado_dna) WHERE resultado_dna IS NOT NULL;
CREATE INDEX idx_verificaciones_zkp ON uma.verificaciones_dna USING GIN (zkp_proof) WHERE zkp_proof IS NOT NULL;

-- Trigger para updated_at
CREATE TRIGGER verificaciones_updated_at
    BEFORE UPDATE ON uma.verificaciones_dna
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_nacimientos_updated_at();

-- Trigger para cifrado automático de datos DNA
CREATE OR REPLACE FUNCTION uma.cifrar_datos_dna()
RETURNS TRIGGER AS $$
BEGIN
    -- Cifrar datos DNA con AES-256-GCM
    NEW.datos_cifrados = jsonb_build_object(
        'encrypted', TRUE,
        'algorithm', 'AES-256-GCM',
        'data', pgp_sym_encrypt(NEW.datos_cifrados->>'data', current_setting('app.dna_encryption_key')),
        'iv', encode(gen_random_bytes(12), 'hex'),
        'timestamp', NOW()
    );
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER verificaciones_cifrar_datos
    BEFORE INSERT OR UPDATE OF datos_cifrados ON uma.verificaciones_dna
    FOR EACH ROW
    EXECUTE FUNCTION uma.cifrar_datos_dna();

-- Trigger para validar transiciones de estado
CREATE OR REPLACE FUNCTION uma.validar_transicion_estado_dna()
RETURNS TRIGGER AS $$
BEGIN
    IF OLD.estado = 'NoSolicitado' AND NEW.estado NOT IN ('Solicitado', 'Cancelado') THEN
        RAISE EXCEPTION 'Transición inválida: NoSolicitado → %', NEW.estado;
    END IF;
    
    IF OLD.estado = 'Solicitado' AND NEW.estado NOT IN ('MuestrasTomadas', 'Cancelado') THEN
        RAISE EXCEPTION 'Transición inválida: Solicitado → %', NEW.estado;
    END IF;
    
    IF OLD.estado = 'MuestrasTomadas' AND NEW.estado NOT IN ('EnProceso', 'Cancelado') THEN
        RAISE EXCEPTION 'Transición inválida: MuestrasTomadas → %', NEW.estado;
    END IF;
    
    IF OLD.estado = 'EnProceso' AND NEW.estado NOT IN ('Verificado', 'Inconsistente', 'Fallido', 'Cancelado') THEN
        RAISE EXCEPTION 'Transición inválida: EnProceso → %', NEW.estado;
    END IF;
    
    IF OLD.estado IN ('Verificado', 'Inconsistente', 'Fallido', 'Cancelado') THEN
        RAISE EXCEPTION 'No se permite transición desde estado %', OLD.estado;
    END IF;
    
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER verificaciones_validar_transicion_estado
    BEFORE UPDATE OF estado ON uma.verificaciones_dna
    FOR EACH ROW
    WHEN (OLD.estado IS DISTINCT FROM NEW.estado)
    EXECUTE FUNCTION uma.validar_transicion_estado_dna();

-- Trigger para optimistic locking
CREATE TRIGGER verificaciones_optimistic_locking
    BEFORE UPDATE ON uma.verificaciones_dna
    FOR EACH ROW
    WHEN (OLD.version IS DISTINCT FROM NEW.version)
    EXECUTE FUNCTION uma.validar_optimistic_locking_nacimientos();

-- RLS
ALTER TABLE uma.verificaciones_dna ENABLE ROW LEVEL SECURITY;
CREATE POLICY verificaciones_tenant_isolation ON uma.verificaciones_dna
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants (acceso restringido por GDPR Art. 9)
GRANT SELECT, INSERT, UPDATE ON uma.verificaciones_dna TO uma_app_role;
GRANT SELECT, INSERT, UPDATE ON uma.verificaciones_dna TO uma_dna_role;
REVOKE DELETE ON uma.verificaciones_dna FROM uma_app_role;
REVOKE ALL ON uma.verificaciones_dna FROM PUBLIC;
```

### 4.6. Tabla Nueva: `uma.genealogias`

```sql
-- Tabla de genealogías integradas con UMA-11
CREATE TABLE uma.genealogias (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    nacimiento_id UUID NOT NULL REFERENCES uma.nacimientos(id) ON DELETE CASCADE,
    equino_id UUID NOT NULL REFERENCES uma.equinos(id),
    madre_id UUID NOT NULL REFERENCES uma.equinos(id),
    padre_id UUID NOT NULL REFERENCES uma.equinos(id),
    generacion INTEGER NOT NULL DEFAULT 0,
    pureza_raza BOOLEAN,
    lineas_sangre JSONB,
    validada_por_uma11 BOOLEAN NOT NULL DEFAULT FALSE,
    tenant_id UUID NOT NULL,
    version INTEGER NOT NULL DEFAULT 1,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de genealogía
    CONSTRAINT chk_genealogias_equinos_diferentes CHECK (
        equino_id != madre_id AND
        equino_id != padre_id AND
        madre_id != padre_id
    ),
    CONSTRAINT chk_genealogias_generacion CHECK (generacion >= 0),
    CONSTRAINT chk_genealogias_tenant CHECK (
        tenant_id = (SELECT tenant_id FROM uma.equinos WHERE id = equino_id)
    ),
    
    -- Unicidad
    CONSTRAINT uk_genealogias_nacimiento UNIQUE (nacimiento_id)
);

-- Índices
CREATE INDEX idx_genealogias_nacimiento ON uma.genealogias(nacimiento_id);
CREATE INDEX idx_genealogias_equino ON uma.genealogias(equino_id);
CREATE INDEX idx_genealogias_madre ON uma.genealogias(madre_id);
CREATE INDEX idx_genealogias_padre ON uma.genealogias(padre_id);
CREATE INDEX idx_genealogias_tenant ON uma.genealogias(tenant_id);
CREATE INDEX idx_genealogias_validada ON uma.genealogias(validada_por_uma11) WHERE validada_por_uma11 = FALSE;
CREATE INDEX idx_genealogias_lineas_sangre ON uma.genealogias USING GIN (lineas_sangre) WHERE lineas_sangre IS NOT NULL;

-- Trigger para updated_at
CREATE TRIGGER genealogias_updated_at
    BEFORE UPDATE ON uma.genealogias
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_nacimientos_updated_at();

-- Trigger para optimistic locking
CREATE TRIGGER genealogias_optimistic_locking
    BEFORE UPDATE ON uma.genealogias
    FOR EACH ROW
    WHEN (OLD.version IS DISTINCT FROM NEW.version)
    EXECUTE FUNCTION uma.validar_optimistic_locking_nacimientos();

-- RLS
ALTER TABLE uma.genealogias ENABLE ROW LEVEL SECURITY;
CREATE POLICY genealogias_tenant_isolation ON uma.genealogias
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT, UPDATE ON uma.genealogias TO uma_app_role;
GRANT SELECT, INSERT, UPDATE ON uma.genealogias TO uma_uma11_role;
```

### 4.7. Tabla Nueva: `uma.tickets_validacion_manual`

```sql
-- Tabla de tickets de validación manual (fallback)
CREATE TABLE uma.tickets_validacion_manual (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    nacimiento_id UUID NOT NULL REFERENCES uma.nacimientos(id) ON DELETE CASCADE,
    validacion_id UUID NOT NULL REFERENCES uma.validaciones_genealogicas(id) ON DELETE CASCADE,
    razon TEXT NOT NULL,
    estado uma.estado_ticket_enum NOT NULL DEFAULT 'Abierto',
    asignado_a VARCHAR(255),
    fecha_asignacion TIMESTAMPTZ,
    fecha_resolucion TIMESTAMPTZ,
    resuelto_por VARCHAR(255),
    resultado TEXT,
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de ticket
    CONSTRAINT chk_tickets_razon_no_vacia CHECK (LENGTH(TRIM(razon)) >= 10),
    CONSTRAINT chk_tickets_asignacion CHECK (
        estado NOT IN ('Asignado', 'EnProceso', 'Resuelto', 'Rechazado') OR asignado_a IS NOT NULL
    ),
    CONSTRAINT chk_tickets_fecha_asignacion CHECK (
        fecha_asignacion IS NULL OR fecha_asignacion >= created_at
    ),
    CONSTRAINT chk_tickets_fecha_resolucion CHECK (
        fecha_resolucion IS NULL OR fecha_resolucion >= COALESCE(fecha_asignacion, created_at)
    ),
    CONSTRAINT chk_tickets_resolucion CHECK (
        estado NOT IN ('Resuelto', 'Rechazado') OR (resuelto_por IS NOT NULL AND resultado IS NOT NULL)
    ),
    
    -- Unicidad
    CONSTRAINT uk_tickets_validacion UNIQUE (validacion_id)
);

-- Índices
CREATE INDEX idx_tickets_nacimiento ON uma.tickets_validacion_manual(nacimiento_id);
CREATE INDEX idx_tickets_validacion ON uma.tickets_validacion_manual(validacion_id);
CREATE INDEX idx_tickets_estado ON uma.tickets_validacion_manual(estado);
CREATE INDEX idx_tickets_asignado ON uma.tickets_validacion_manual(asignado_a) WHERE asignado_a IS NOT NULL;
CREATE INDEX idx_tickets_tenant ON uma.tickets_validacion_manual(tenant_id);
CREATE INDEX idx_tickets_pendientes ON uma.tickets_validacion_manual(fecha_asignacion) WHERE estado IN ('Abierto', 'Asignado', 'EnProceso');

-- Trigger para updated_at
CREATE TRIGGER tickets_updated_at
    BEFORE UPDATE ON uma.tickets_validacion_manual
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_nacimientos_updated_at();

-- Trigger para validar transiciones de estado
CREATE OR REPLACE FUNCTION uma.validar_transicion_estado_ticket()
RETURNS TRIGGER AS $$
BEGIN
    IF OLD.estado = 'Abierto' AND NEW.estado NOT IN ('Asignado', 'Cancelado') THEN
        RAISE EXCEPTION 'Transición inválida: Abierto → %', NEW.estado;
    END IF;
    
    IF OLD.estado = 'Asignado' AND NEW.estado NOT IN ('EnProceso', 'Cancelado') THEN
        RAISE EXCEPTION 'Transición inválida: Asignado → %', NEW.estado;
    END IF;
    
    IF OLD.estado = 'EnProceso' AND NEW.estado NOT IN ('Resuelto', 'Rechazado', 'Cancelado') THEN
        RAISE EXCEPTION 'Transición inválida: EnProceso → %', NEW.estado;
    END IF;
    
    IF OLD.estado IN ('Resuelto', 'Rechazado', 'Cancelado') THEN
        RAISE EXCEPTION 'No se permite transición desde estado %', OLD.estado;
    END IF;
    
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER tickets_validar_transicion_estado
    BEFORE UPDATE OF estado ON uma.tickets_validacion_manual
    FOR EACH ROW
    WHEN (OLD.estado IS DISTINCT FROM NEW.estado)
    EXECUTE FUNCTION uma.validar_transicion_estado_ticket();

-- RLS
ALTER TABLE uma.tickets_validacion_manual ENABLE ROW LEVEL SECURITY;
CREATE POLICY tickets_tenant_isolation ON uma.tickets_validacion_manual
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT, UPDATE ON uma.tickets_validacion_manual TO uma_app_role;
GRANT SELECT, INSERT, UPDATE ON uma.tickets_validacion_manual TO uma_validador_role;
```

### 4.8. Tabla Nueva: `uma.jobs_reintento`

```sql
-- Tabla de jobs de reintento programados
CREATE TABLE uma.jobs_reintento (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tipo_job VARCHAR(100) NOT NULL,
    referencia_id UUID NOT NULL,
    datos JSONB NOT NULL,
    estado uma.estado_job_reintento_enum NOT NULL DEFAULT 'Pendiente',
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
            'reintentar-certificado',
            'reintentar-notificacion-senasa',
            'reintentar-notificacion-studbook',
            'reintentar-registro-genealogia',
            'reintentar-validacion-manual'
        )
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

-- Trigger para updated_at
CREATE TRIGGER jobs_updated_at
    BEFORE UPDATE ON uma.jobs_reintento
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_nacimientos_updated_at();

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

### 4.9. Tabla Nueva: `uma.consentimientos_dna` (Append-Only, GDPR Art. 9)

```sql
-- Tabla de consentimientos DNA (append-only, GDPR Art. 9)
CREATE TABLE uma.consentimientos_dna (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    actor_did VARCHAR(255) NOT NULL,
    nacimiento_id UUID NOT NULL REFERENCES uma.nacimientos(id) ON DELETE CASCADE,
    tipo_consentimiento VARCHAR(100) NOT NULL,
    version INTEGER NOT NULL DEFAULT 1,
    estado uma.estado_consentimiento_enum NOT NULL DEFAULT 'Otorgado',
    fecha_otorgamiento TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    fecha_revocacion TIMESTAMPTZ,
    firma_digital JSONB NOT NULL,
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de consentimiento
    CONSTRAINT chk_consentimientos_actor_did CHECK (actor_did ~ '^did:hayate:'),
    CONSTRAINT chk_consentimientos_tipo_valido CHECK (
        tipo_consentimiento IN (
            'verificacion_dna',
            'procesamiento_datos_dna',
            'almacenamiento_datos_dna',
            'compartir_datos_dna_laboratorio'
        )
    ),
    CONSTRAINT chk_consentimientos_version CHECK (version >= 1),
    CONSTRAINT chk_consentimientos_fecha_otorgamiento CHECK (fecha_otorgamiento <= NOW()),
    CONSTRAINT chk_consentimientos_fecha_revocacion CHECK (
        fecha_revocacion IS NULL OR fecha_revocacion >= fecha_otorgamiento
    ),
    CONSTRAINT chk_consentimientos_estado_revocado CHECK (
        estado != 'Revocado' OR fecha_revocacion IS NOT NULL
    ),
    CONSTRAINT chk_consentimientos_firma_valida CHECK (
        firma_digital ? 'algoritmo' AND
        firma_digital ? 'valor' AND
        firma_digital ? 'timestamp'
    ),
    
    -- Unicidad
    CONSTRAINT uk_consentimientos_actor_nacimiento_tipo_version UNIQUE (actor_did, nacimiento_id, tipo_consentimiento, version)
);

-- Índices
CREATE INDEX idx_consentimientos_actor ON uma.consentimientos_dna(actor_did);
CREATE INDEX idx_consentimientos_nacimiento ON uma.consentimientos_dna(nacimiento_id);
CREATE INDEX idx_consentimientos_tipo ON uma.consentimientos_dna(tipo_consentimiento);
CREATE INDEX idx_consentimientos_estado ON uma.consentimientos_dna(estado);
CREATE INDEX idx_consentimientos_tenant ON uma.consentimientos_dna(tenant_id);
CREATE INDEX idx_consentimientos_fecha ON uma.consentimientos_dna(fecha_otorgamiento DESC);
CREATE INDEX idx_consentimientos_firma ON uma.consentimientos_dna USING GIN (firma_digital);

-- Triggers para prevenir modificaciones (append-only)
CREATE OR REPLACE FUNCTION uma.prevent_consentimientos_update()
RETURNS TRIGGER AS $$
BEGIN
    RAISE EXCEPTION 'No se permite modificar consentimientos_dna. Tabla es append-only.';
    RETURN NULL;
END;
$$ language 'plpgsql';

CREATE TRIGGER consentimientos_no_update
    BEFORE UPDATE ON uma.consentimientos_dna
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_consentimientos_update();

CREATE TRIGGER consentimientos_no_delete
    BEFORE DELETE ON uma.consentimientos_dna
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_consentimientos_update();

-- RLS
ALTER TABLE uma.consentimientos_dna ENABLE ROW LEVEL SECURITY;
CREATE POLICY consentimientos_tenant_isolation ON uma.consentimientos_dna
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants (append-only, acceso restringido por GDPR Art. 9)
REVOKE UPDATE, DELETE ON uma.consentimientos_dna FROM PUBLIC;
GRANT INSERT, SELECT ON uma.consentimientos_dna TO uma_app_role;
GRANT SELECT ON uma.consentimientos_dna TO uma_dpo_role;
GRANT SELECT ON uma.consentimientos_dna TO uma_audit_role;
```

### 4.10. Tabla Nueva: `uma.notificaciones_senasa` (Append-Only)

```sql
-- Tabla de notificaciones a SENASA (append-only)
CREATE TABLE uma.notificaciones_senasa (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    nacimiento_id UUID NOT NULL REFERENCES uma.nacimientos(id) ON DELETE CASCADE,
    estado uma.estado_notificacion_enum NOT NULL DEFAULT 'Pendiente',
    fecha_envio TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    fecha_confirmacion TIMESTAMPTZ,
    respuesta_senasa JSONB,
    intentos INTEGER NOT NULL DEFAULT 1,
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de notificación
    CONSTRAINT chk_notificaciones_senasa_fecha_confirmacion CHECK (
        fecha_confirmacion IS NULL OR fecha_confirmacion >= fecha_envio
    ),
    CONSTRAINT chk_notificaciones_senasa_intentos CHECK (intentos >= 1 AND intentos <= 10),
    CONSTRAINT chk_notificaciones_senasa_estado_confirmado CHECK (
        estado != 'Confirmada' OR (fecha_confirmacion IS NOT NULL AND respuesta_senasa IS NOT NULL)
    ),
    CONSTRAINT chk_notificaciones_senasa_estado_fallido CHECK (
        estado != 'Fallida' OR respuesta_senasa IS NOT NULL
    )
);

-- Índices
CREATE INDEX idx_notificaciones_senasa_nacimiento ON uma.notificaciones_senasa(nacimiento_id);
CREATE INDEX idx_notificaciones_senasa_estado ON uma.notificaciones_senasa(estado);
CREATE INDEX idx_notificaciones_senasa_tenant ON uma.notificaciones_senasa(tenant_id);
CREATE INDEX idx_notificaciones_senasa_fecha ON uma.notificaciones_senasa(fecha_envio DESC);
CREATE INDEX idx_notificaciones_senasa_pendientes ON uma.notificaciones_senasa(fecha_envio) WHERE estado IN ('Pendiente', 'Enviada', 'Reintentando');
CREATE INDEX idx_notificaciones_senasa_respuesta ON uma.notificaciones_senasa USING GIN (respuesta_senasa) WHERE respuesta_senasa IS NOT NULL;

-- Triggers para prevenir modificaciones (append-only)
CREATE TRIGGER notificaciones_senasa_no_update
    BEFORE UPDATE ON uma.notificaciones_senasa
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_consentimientos_update();

CREATE TRIGGER notificaciones_senasa_no_delete
    BEFORE DELETE ON uma.notificaciones_senasa
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_consentimientos_update();

-- RLS
ALTER TABLE uma.notificaciones_senasa ENABLE ROW LEVEL SECURITY;
CREATE POLICY notificaciones_senasa_tenant_isolation ON uma.notificaciones_senasa
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants (append-only)
REVOKE UPDATE, DELETE ON uma.notificaciones_senasa FROM PUBLIC;
GRANT INSERT, SELECT ON uma.notificaciones_senasa TO uma_app_role;
GRANT SELECT ON uma.notificaciones_senasa TO uma_audit_role;
```

### 4.11. Tabla Nueva: `uma.notificaciones_stud_books`

```sql
-- Tabla de notificaciones a stud books
CREATE TABLE uma.notificaciones_stud_books (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    nacimiento_id UUID NOT NULL REFERENCES uma.nacimientos(id) ON DELETE CASCADE,
    stud_book_id UUID NOT NULL REFERENCES uma.stud_books(id),
    estado uma.estado_notificacion_enum NOT NULL DEFAULT 'Pendiente',
    fecha_envio TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    fecha_confirmacion TIMESTAMPTZ,
    respuesta_stud_book JSONB,
    intentos INTEGER NOT NULL DEFAULT 1,
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de notificación
    CONSTRAINT chk_notificaciones_stud_books_fecha_confirmacion CHECK (
        fecha_confirmacion IS NULL OR fecha_confirmacion >= fecha_envio
    ),
    CONSTRAINT chk_notificaciones_stud_books_intentos CHECK (intentos >= 1 AND intentos <= 10),
    CONSTRAINT chk_notificaciones_stud_books_estado_confirmado CHECK (
        estado != 'Confirmada' OR (fecha_confirmacion IS NOT NULL AND respuesta_stud_book IS NOT NULL)
    ),
    
    -- Unicidad
    CONSTRAINT uk_notificaciones_stud_books_nacimiento_stud_book UNIQUE (nacimiento_id, stud_book_id)
);

-- Índices
CREATE INDEX idx_notificaciones_stud_books_nacimiento ON uma.notificaciones_stud_books(nacimiento_id);
CREATE INDEX idx_notificaciones_stud_books_stud_book ON uma.notificaciones_stud_books(stud_book_id);
CREATE INDEX idx_notificaciones_stud_books_estado ON uma.notificaciones_stud_books(estado);
CREATE INDEX idx_notificaciones_stud_books_tenant ON uma.notificaciones_stud_books(tenant_id);
CREATE INDEX idx_notificaciones_stud_books_fecha ON uma.notificaciones_stud_books(fecha_envio DESC);
CREATE INDEX idx_notificaciones_stud_books_pendientes ON uma.notificaciones_stud_books(fecha_envio) WHERE estado IN ('Pendiente', 'Enviada', 'Reintentando');

-- Trigger para updated_at
CREATE TRIGGER notificaciones_stud_books_updated_at
    BEFORE UPDATE ON uma.notificaciones_stud_books
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_nacimientos_updated_at();

-- RLS
ALTER TABLE uma.notificaciones_stud_books ENABLE ROW LEVEL SECURITY;
CREATE POLICY notificaciones_stud_books_tenant_isolation ON uma.notificaciones_stud_books
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT, UPDATE ON uma.notificaciones_stud_books TO uma_app_role;
```

### 4.12. Tablas de Secuencias Únicas

```sql
-- Tabla de secuencia de UELN provisional
CREATE TABLE uma.ueln_sequence (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    pais VARCHAR(3) NOT NULL,
    anio INTEGER NOT NULL,
    secuencia_actual INTEGER NOT NULL DEFAULT 0,
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints
    CONSTRAINT chk_ueln_pais CHECK (pais ~ '^[A-Z]{3}$'),
    CONSTRAINT chk_ueln_anio CHECK (anio >= 1950 AND anio <= EXTRACT(YEAR FROM CURRENT_DATE)),
    CONSTRAINT chk_ueln_secuencia CHECK (secuencia_actual >= 0 AND secuencia_actual <= 999999),
    
    -- Unicidad
    CONSTRAINT uk_ueln_pais_anio_tenant UNIQUE (pais, anio, tenant_id)
);

-- Índices
CREATE INDEX idx_ueln_pais_anio ON uma.ueln_sequence(pais, anio);
CREATE INDEX idx_ueln_tenant ON uma.ueln_sequence(tenant_id);

-- Trigger para updated_at
CREATE TRIGGER ueln_sequence_updated_at
    BEFORE UPDATE ON uma.ueln_sequence
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_nacimientos_updated_at();

-- Función para generar siguiente UELN
CREATE OR REPLACE FUNCTION uma.generar_siguiente_ueln(p_pais VARCHAR, p_anio INTEGER, p_tenant_id UUID)
RETURNS VARCHAR AS $$
DECLARE
    v_secuencia INTEGER;
    v_ueln VARCHAR;
BEGIN
    -- Bloquear y actualizar secuencia
    UPDATE uma.ueln_sequence
    SET secuencia_actual = secuencia_actual + 1,
        updated_at = NOW()
    WHERE pais = p_pais AND anio = p_anio AND tenant_id = p_tenant_id
    RETURNING secuencia_actual INTO v_secuencia;
    
    -- Si no existe, crear nueva secuencia
    IF v_secuencia IS NULL THEN
        INSERT INTO uma.ueln_sequence (pais, anio, secuencia_actual, tenant_id)
        VALUES (p_pais, p_anio, 1, p_tenant_id)
        RETURNING secuencia_actual INTO v_secuencia;
    END IF;
    
    -- Generar UELN
    v_ueln := p_pais || '-' || p_anio || '-' || LPAD(v_secuencia::TEXT, 6, '0');
    
    RETURN v_ueln;
END;
$$ language 'plpgsql';

-- Tabla de secuencia de código de caso
CREATE TABLE uma.codigo_caso_sequence (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    anio INTEGER NOT NULL,
    secuencia_actual INTEGER NOT NULL DEFAULT 0,
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints
    CONSTRAINT chk_codigo_anio CHECK (anio >= 1950 AND anio <= EXTRACT(YEAR FROM CURRENT_DATE)),
    CONSTRAINT chk_codigo_secuencia CHECK (secuencia_actual >= 0 AND secuencia_actual <= 999999),
    
    -- Unicidad
    CONSTRAINT uk_codigo_anio_tenant UNIQUE (anio, tenant_id)
);

-- Índices
CREATE INDEX idx_codigo_anio ON uma.codigo_caso_sequence(anio);
CREATE INDEX idx_codigo_tenant ON uma.codigo_caso_sequence(tenant_id);

-- Trigger para updated_at
CREATE TRIGGER codigo_caso_sequence_updated_at
    BEFORE UPDATE ON uma.codigo_caso_sequence
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_nacimientos_updated_at();

-- Función para generar siguiente código de caso
CREATE OR REPLACE FUNCTION uma.generar_siguiente_codigo_caso(p_anio INTEGER, p_tenant_id UUID)
RETURNS VARCHAR AS $$
DECLARE
    v_secuencia INTEGER;
    v_codigo VARCHAR;
BEGIN
    -- Bloquear y actualizar secuencia
    UPDATE uma.codigo_caso_sequence
    SET secuencia_actual = secuencia_actual + 1,
        updated_at = NOW()
    WHERE anio = p_anio AND tenant_id = p_tenant_id
    RETURNING secuencia_actual INTO v_secuencia;
    
    -- Si no existe, crear nueva secuencia
    IF v_secuencia IS NULL THEN
        INSERT INTO uma.codigo_caso_sequence (anio, secuencia_actual, tenant_id)
        VALUES (p_anio, 1, p_tenant_id)
        RETURNING secuencia_actual INTO v_secuencia;
    END IF;
    
    -- Generar código
    v_codigo := 'NAC-' || p_anio || '-' || LPAD(v_secuencia::TEXT, 6, '0');
    
    RETURN v_codigo;
END;
$$ language 'plpgsql';

-- RLS
ALTER TABLE uma.ueln_sequence ENABLE ROW LEVEL SECURITY;
ALTER TABLE uma.codigo_caso_sequence ENABLE ROW LEVEL SECURITY;

CREATE POLICY ueln_sequence_tenant_isolation ON uma.ueln_sequence
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

CREATE POLICY codigo_caso_sequence_tenant_isolation ON uma.codigo_caso_sequence
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT, UPDATE ON uma.ueln_sequence TO uma_app_role;
GRANT SELECT, INSERT, UPDATE ON uma.codigo_caso_sequence TO uma_app_role;
```

### 4.13. Tabla Nueva: `uma.fotos_nacimiento` (con Cifrado Automático)

```sql
-- Tabla de fotos del potro con cifrado automático
CREATE TABLE uma.fotos_nacimiento (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    nacimiento_id UUID NOT NULL REFERENCES uma.nacimientos(id) ON DELETE CASCADE,
    url VARCHAR(500) NOT NULL,
    hash VARCHAR(128) NOT NULL,
    fecha TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    datos_cifrados JSONB NOT NULL,
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de foto
    CONSTRAINT chk_fotos_url_valida CHECK (url ~ '^https?://'),
    CONSTRAINT chk_fotos_hash_valido CHECK (LENGTH(hash) = 128),
    CONSTRAINT chk_fotos_fecha_valida CHECK (fecha <= NOW()),
    CONSTRAINT chk_fotos_datos_cifrados CHECK (
        datos_cifrados ? 'encrypted' AND (datos_cifrados->>'encrypted')::BOOLEAN = TRUE
    ),
    
    -- Unicidad
    CONSTRAINT uk_fotos_nacimiento_hash UNIQUE (nacimiento_id, hash)
);

-- Índices
CREATE INDEX idx_fotos_nacimiento ON uma.fotos_nacimiento(nacimiento_id);
CREATE INDEX idx_fotos_tenant ON uma.fotos_nacimiento(tenant_id);
CREATE INDEX idx_fotos_fecha ON uma.fotos_nacimiento(fecha DESC);

-- Trigger para cifrado automático de fotos
CREATE OR REPLACE FUNCTION uma.cifrar_fotos()
RETURNS TRIGGER AS $$
BEGIN
    -- Cifrar datos de foto con AES-256-GCM
    NEW.datos_cifrados = jsonb_build_object(
        'encrypted', TRUE,
        'algorithm', 'AES-256-GCM',
        'data', pgp_sym_encrypt(NEW.datos_cifrados->>'data', current_setting('app.foto_encryption_key')),
        'iv', encode(gen_random_bytes(12), 'hex'),
        'timestamp', NOW()
    );
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER fotos_cifrar_datos
    BEFORE INSERT OR UPDATE OF datos_cifrados ON uma.fotos_nacimiento
    FOR EACH ROW
    EXECUTE FUNCTION uma.cifrar_fotos();

-- RLS
ALTER TABLE uma.fotos_nacimiento ENABLE ROW LEVEL SECURITY;
CREATE POLICY fotos_tenant_isolation ON uma.fotos_nacimiento
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants (acceso restringido)
REVOKE UPDATE, DELETE ON uma.fotos_nacimiento FROM PUBLIC;
GRANT INSERT, SELECT ON uma.fotos_nacimiento TO uma_app_role;
```

### 4.14. Tabla Append-Only: `uma.audit_entries`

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
            'NacimientoRegistrado',
            'CertificadoEmitido',
            'CertificadoTemporalEmitido',
            'GenealogiaValidada',
            'ValidacionManualRequerida',
            'DNAVerificado',
            'DNAInconsistente',
            'DNAFallido',
            'NotificacionSENASAEnviada',
            'NotificacionSENASAPendiente',
            'NotificacionStudBookEnviada',
            'NotificacionStudBookPendiente',
            'FallbackActivado',
            'JobReintentoProgramado',
            'ConsentimientoOtorgado',
            'ConsentimientoRevocado'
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

### 4.15. Vistas con Data Masking para Perfiles Públicos

```sql
-- Vista pública de nacimientos (sin PII sensible)
CREATE VIEW uma.nacimientos_public_profile AS
SELECT 
    n.id,
    n.equino_id,
    n.madre_id,
    n.padre_id,
    n.fecha_nacimiento,
    n.lugar_nacimiento,
    n.sexo,
    n.raza,
    n.color_capa,
    n.ueln_provisional,
    n.codigo_caso,
    n.estado,
    n.activo
FROM uma.nacimientos n
WHERE n.deleted_at IS NULL
  AND n.activo = TRUE;

-- Vista de auditoría para nacimientos (con todos los detalles)
CREATE VIEW uma.nacimientos_audit_view AS
SELECT 
    n.*,
    (SELECT COUNT(*) FROM uma.certificados_nacimiento c WHERE c.nacimiento_id = n.id AND c.deleted_at IS NULL) AS total_certificados,
    (SELECT COUNT(*) FROM uma.validaciones_genealogicas v WHERE v.nacimiento_id = n.id) AS total_validaciones,
    (SELECT COUNT(*) FROM uma.verificaciones_dna d WHERE d.nacimiento_id = n.id) AS total_verificaciones_dna,
    (SELECT COUNT(*) FROM uma.genealogias g WHERE g.nacimiento_id = n.id) AS total_genealogias,
    (SELECT COUNT(*) FROM uma.tickets_validacion_manual t WHERE t.nacimiento_id = n.id) AS total_tickets,
    (SELECT COUNT(*) FROM uma.jobs_reintento j WHERE j.referencia_id = n.id) AS total_jobs,
    (SELECT COUNT(*) FROM uma.consentimientos_dna c WHERE c.nacimiento_id = n.id) AS total_consentimientos,
    (SELECT COUNT(*) FROM uma.notificaciones_senasa ns WHERE ns.nacimiento_id = n.id) AS total_notificaciones_senasa,
    (SELECT COUNT(*) FROM uma.notificaciones_stud_books nsb WHERE nsb.nacimiento_id = n.id) AS total_notificaciones_stud_books,
    (SELECT COUNT(*) FROM uma.fotos_nacimiento f WHERE f.nacimiento_id = n.id) AS total_fotos
FROM uma.nacimientos n;

-- Vista de certificados vigentes
CREATE VIEW uma.certificados_vigentes AS
SELECT 
    c.*,
    CASE 
        WHEN c.tipo = 'Permanente' THEN TRUE
        WHEN c.tipo = 'Temporal' AND c.fecha_expiracion > NOW() THEN TRUE
        ELSE FALSE
    END AS vigente
FROM uma.certificados_nacimiento c
WHERE c.deleted_at IS NULL AND c.activo = TRUE;

-- Vista de audit trail completo
CREATE VIEW uma.audit_trail_completo AS
SELECT 
    a.*,
    CASE 
        WHEN a.accion LIKE '%Nacimiento%' THEN 'nacimientos'
        WHEN a.accion LIKE '%Certificado%' THEN 'certificados_nacimiento'
        WHEN a.accion LIKE '%Genealogia%' THEN 'genealogias'
        WHEN a.accion LIKE '%DNA%' THEN 'verificaciones_dna'
        WHEN a.accion LIKE '%Validacion%' THEN 'validaciones_genealogicas'
        WHEN a.accion LIKE '%Notificacion%' THEN 'notificaciones'
        WHEN a.accion LIKE '%Fallback%' THEN 'fallbacks'
        WHEN a.accion LIKE '%Job%' THEN 'jobs_reintento'
        WHEN a.accion LIKE '%Consentimiento%' THEN 'consentimientos_dna'
        ELSE 'otros'
    END AS tipo_recurso
FROM uma.audit_entries a;

-- Vista de verificaciones DNA con masking (sin datos sensibles)
CREATE VIEW uma.verificaciones_dna_public AS
SELECT 
    v.id,
    v.nacimiento_id,
    v.estado,
    v.fecha_solicitud,
    v.fecha_resultado,
    -- No exponer datos_cifrados, zkp_proof, resultado_dna
    CASE WHEN v.resultado_dna IS NOT NULL THEN TRUE ELSE FALSE END AS tiene_resultado
FROM uma.verificaciones_dna v
WHERE v.deleted_at IS NULL;

-- Grants
GRANT SELECT ON uma.nacimientos_public_profile TO PUBLIC;
GRANT SELECT ON uma.nacimientos_audit_view TO uma_audit_role;
GRANT SELECT ON uma.certificados_vigentes TO PUBLIC;
GRANT SELECT ON uma.audit_trail_completo TO uma_audit_role;
GRANT SELECT ON uma.verificaciones_dna_public TO PUBLIC;

REVOKE ALL ON uma.nacimientos FROM PUBLIC;
REVOKE ALL ON uma.certificados_nacimiento FROM PUBLIC;
REVOKE ALL ON uma.validaciones_genealogicas FROM PUBLIC;
REVOKE ALL ON uma.verificaciones_dna FROM PUBLIC;
REVOKE ALL ON uma.genealogias FROM PUBLIC;
REVOKE ALL ON uma.tickets_validacion_manual FROM PUBLIC;
REVOKE ALL ON uma.jobs_reintento FROM PUBLIC;
REVOKE ALL ON uma.consentimientos_dna FROM PUBLIC;
REVOKE ALL ON uma.notificaciones_senasa FROM PUBLIC;
REVOKE ALL ON uma.notificaciones_stud_books FROM PUBLIC;
REVOKE ALL ON uma.ueln_sequence FROM PUBLIC;
REVOKE ALL ON uma.codigo_caso_sequence FROM PUBLIC;
REVOKE ALL ON uma.audit_entries FROM PUBLIC;
REVOKE ALL ON uma.fotos_nacimiento FROM PUBLIC;
```

---

## 5. Modelo de Datos para APIs (JSON Schemas)

### 5.1. Request Schema: `RegistrarNacimientoRequest`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "RegistrarNacimientoRequest",
  "type": "object",
  "required": ["equino_id", "madre_id", "padre_id", "fecha_nacimiento", "lugar_nacimiento", "sexo", "raza"],
  "properties": {
    "equino_id": {
      "type": "string",
      "format": "uuid",
      "description": "ID del equino nacido"
    },
    "madre_id": {
      "type": "string",
      "format": "uuid",
      "description": "ID de la madre"
    },
    "padre_id": {
      "type": "string",
      "format": "uuid",
      "description": "ID del padre"
    },
    "fecha_nacimiento": {
      "type": "string",
      "format": "date",
      "description": "Fecha de nacimiento (no futura, no < 1950)"
    },
    "lugar_nacimiento": {
      "type": "string",
      "minLength": 1,
      "maxLength": 255,
      "description": "Lugar de nacimiento"
    },
    "sexo": {
      "type": "string",
      "enum": ["Macho", "Hembra", "Capon"],
      "description": "Sexo del potro"
    },
    "raza": {
      "type": "string",
      "enum": ["Criollo", "CuartoDeMilla", "PuraSangre", "Araba", "Appaloosa", "Paint", "Otra"],
      "description": "Raza del potro"
    },
    "color_capa": {
      "type": "string",
      "maxLength": 100,
      "description": "Color/capa del potro"
    },
    "caracteristicas_distintivas": {
      "type": "string",
      "maxLength": 1000,
      "description": "Características distintivas"
    },
    "fotos": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["url", "hash"],
        "properties": {
          "url": { "type": "string", "format": "uri" },
          "hash": { "type": "string", "pattern": "^[a-f0-9]{128}$" }
        }
      },
      "maxItems": 10,
      "description": "Fotos del potro (opcional, máx 10)"
    },
    "pais": {
      "type": "string",
      "pattern": "^[A-Z]{3}$",
      "default": "ARG",
      "description": "Código ISO de país para UELN"
    },
    "solicitar_verificacion_dna": {
      "type": "boolean",
      "default": false,
      "description": "Si se solicita verificación DNA opcional"
    }
  },
  "additionalProperties": false
}
```

### 5.2. Request Schema: `EmitirCertificadoRequest`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "EmitirCertificadoRequest",
  "type": "object",
  "required": ["nacimiento_id", "tipo"],
  "properties": {
    "nacimiento_id": {
      "type": "string",
      "format": "uuid",
      "description": "ID del nacimiento"
    },
    "tipo": {
      "type": "string",
      "enum": ["Temporal", "Permanente"],
      "default": "Permanente",
      "description": "Tipo de certificado"
    },
    "incluir_informacion_genealogica": {
      "type": "boolean",
      "default": true,
      "description": "Incluir información genealógica completa"
    },
    "incluir_fotos": {
      "type": "boolean",
      "default": false,
      "description": "Incluir fotos del potro"
    },
    "incluir_verificacion_dna": {
      "type": "boolean",
      "default": false,
      "description": "Incluir resultado de verificación DNA (si existe)"
    }
  },
  "additionalProperties": false
}
```

### 5.3. Request Schema: `VerificarDNARequest`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "VerificarDNARequest",
  "type": "object",
  "required": ["nacimiento_id", "laboratorio_id", "veterinario_did", "consentimiento"],
  "properties": {
    "nacimiento_id": {
      "type": "string",
      "format": "uuid",
      "description": "ID del nacimiento"
    },
    "laboratorio_id": {
      "type": "string",
      "format": "uuid",
      "description": "ID del laboratorio DNA certificado"
    },
    "veterinario_did": {
      "type": "string",
      "pattern": "^did:hayate:",
      "description": "DID del veterinario"
    },
    "consentimiento": {
      "type": "object",
      "required": ["actor_did", "tipos", "version"],
      "properties": {
        "actor_did": {
          "type": "string",
          "pattern": "^did:hayate:",
          "description": "DID del actor que otorga consentimiento"
        },
        "tipos": {
          "type": "array",
          "items": {
            "type": "string",
            "enum": [
              "verificacion_dna",
              "procesamiento_datos_dna",
              "almacenamiento_datos_dna",
              "compartir_datos_dna_laboratorio"
            ]
          },
          "minItems": 1,
          "description": "Tipos de consentimiento otorgados"
        },
        "version": {
          "type": "integer",
          "minimum": 1,
          "description": "Versión del consentimiento"
        },
        "firma_digital": {
          "type": "object",
          "required": ["algoritmo", "valor", "timestamp"],
          "properties": {
            "algoritmo": { "type": "string" },
            "valor": { "type": "string" },
            "timestamp": { "type": "string", "format": "date-time" }
          }
        }
      }
    },
    "muestras": {
      "type": "object",
      "required": ["potro", "madre", "padre"],
      "properties": {
        "potro": { "$ref": "#/definitions/MuestraDNA" },
        "madre": { "$ref": "#/definitions/MuestraDNA" },
        "padre": { "$ref": "#/definitions/MuestraDNA" }
      }
    }
  },
  "definitions": {
    "MuestraDNA": {
      "type": "object",
      "required": ["equino_id", "tipo", "cantidad"],
      "properties": {
        "equino_id": { "type": "string", "format": "uuid" },
        "tipo": { "type": "string", "enum": ["Sangre", "Pelos", "Tejido"] },
        "cantidad": { "type": "string" }
      }
    }
  },
  "additionalProperties": false
}
```

### 5.4. Response Schema: `NacimientoResponse`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "NacimientoResponse",
  "type": "object",
  "required": ["id", "equino_id", "madre_id", "padre_id", "fecha_nacimiento", "lugar_nacimiento", "sexo", "raza", "ueln_provisional", "codigo_caso", "estado"],
  "properties": {
    "id": {
      "type": "string",
      "format": "uuid"
    },
    "equino_id": {
      "type": "string",
      "format": "uuid"
    },
    "madre_id": {
      "type": "string",
      "format": "uuid"
    },
    "padre_id": {
      "type": "string",
      "format": "uuid"
    },
    "fecha_nacimiento": {
      "type": "string",
      "format": "date"
    },
    "lugar_nacimiento": {
      "type": "string"
    },
    "sexo": {
      "type": "string",
      "enum": ["Macho", "Hembra", "Capon"]
    },
    "raza": {
      "type": "string"
    },
    "color_capa": {
      "type": "string"
    },
    "caracteristicas_distintivas": {
      "type": "string"
    },
    "ueln_provisional": {
      "type": "string",
      "pattern": "^[A-Z]{3}-\\d{4}-\\d{6}$"
    },
    "codigo_caso": {
      "type": "string",
      "pattern": "^NAC-\\d{4}-\\d{6}$"
    },
    "estado": {
      "type": "string",
      "enum": ["Registrado", "PendienteValidacion", "Validado", "ConDNA", "SinDNA", "DuplicadoDetectado", "PendienteManual", "Cancelado"]
    },
    "certificado": {
      "type": "object",
      "properties": {
        "id": { "type": "string", "format": "uuid" },
        "tipo": { "type": "string", "enum": ["Temporal", "Permanente"] },
        "fecha_emision": { "type": "string", "format": "date-time" },
        "fecha_expiracion": { "type": "string", "format": "date-time" },
        "url_descarga": { "type": "string", "format": "uri" }
      }
    },
    "validacion_genealogica": {
      "type": "object",
      "properties": {
        "id": { "type": "string", "format": "uuid" },
        "estado": { "type": "string" },
        "pureza_raza": { "type": "boolean" },
        "ticket_validacion_manual": { "type": "string", "format": "uuid" }
      }
    },
    "verificacion_dna": {
      "type": "object",
      "properties": {
        "id": { "type": "string", "format": "uuid" },
        "estado": { "type": "string" },
        "resultado": {
          "type": "object",
          "properties": {
            "probabilidad_parentesco": { "type": "number" },
            "madre_compatible": { "type": "boolean" },
            "padre_compatible": { "type": "boolean" }
          }
        }
      }
    },
    "genealogia": {
      "type": "object",
      "properties": {
        "id": { "type": "string", "format": "uuid" },
        "validada_por_uma11": { "type": "boolean" }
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

### 6.1. Schema: `NacimientoRegistrado`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "NacimientoRegistrado",
  "type": "object",
  "required": ["specversion", "type", "source", "id", "time", "datacontenttype", "data"],
  "properties": {
    "specversion": { "type": "string", "const": "1.0" },
    "type": { "type": "string", "const": "com.hayate.uma.nacimiento.registrado" },
    "source": { "type": "string", "format": "uri-reference" },
    "id": { "type": "string", "format": "uuid" },
    "time": { "type": "string", "format": "date-time" },
    "datacontenttype": { "type": "string", "const": "application/json" },
    "tenantid": { "type": "string", "format": "uuid" },
    "actorid": { "type": "string", "pattern": "^did:hayate:" },
    "data": {
      "type": "object",
      "required": ["nacimiento_id", "equino_id", "madre_id", "padre_id", "ueln_provisional", "codigo_caso", "timestamp"],
      "properties": {
        "nacimiento_id": { "type": "string", "format": "uuid" },
        "equino_id": { "type": "string", "format": "uuid" },
        "madre_id": { "type": "string", "format": "uuid" },
        "padre_id": { "type": "string", "format": "uuid" },
        "fecha_nacimiento": { "type": "string", "format": "date" },
        "lugar_nacimiento": { "type": "string" },
        "sexo": { "type": "string" },
        "raza": { "type": "string" },
        "ueln_provisional": { "type": "string" },
        "codigo_caso": { "type": "string" },
        "timestamp": { "type": "string", "format": "date-time" }
      }
    }
  }
}
```

### 6.2. Schema: `CertificadoEmitido`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "CertificadoEmitido",
  "type": "object",
  "required": ["specversion", "type", "source", "id", "time", "datacontenttype", "data"],
  "properties": {
    "specversion": { "type": "string", "const": "1.0" },
    "type": { "type": "string", "const": "com.hayate.uma.nacimiento.certificado.emitido" },
    "source": { "type": "string", "format": "uri-reference" },
    "id": { "type": "string", "format": "uuid" },
    "time": { "type": "string", "format": "date-time" },
    "datacontenttype": { "type": "string", "const": "application/json" },
    "data": {
      "type": "object",
      "required": ["certificado_id", "nacimiento_id", "tipo", "fecha_emision", "timestamp"],
      "properties": {
        "certificado_id": { "type": "string", "format": "uuid" },
        "nacimiento_id": { "type": "string", "format": "uuid" },
        "tipo": { "type": "string", "enum": ["Temporal", "Permanente"] },
        "fecha_emision": { "type": "string", "format": "date-time" },
        "fecha_expiracion": { "type": "string", "format": "date-time" },
        "ltv_archive_ref": { "type": "string" },
        "timestamp": { "type": "string", "format": "date-time" }
      }
    }
  }
}
```

### 6.3. Schema: `GenealogiaValidada`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "GenealogiaValidada",
  "type": "object",
  "required": ["specversion", "type", "source", "id", "time", "datacontenttype", "data"],
  "properties": {
    "specversion": { "type": "string", "const": "1.0" },
    "type": { "type": "string", "const": "com.hayate.uma.nacimiento.genealogia.validada" },
    "source": { "type": "string", "format": "uri-reference" },
    "id": { "type": "string", "format": "uuid" },
    "time": { "type": "string", "format": "date-time" },
    "datacontenttype": { "type": "string", "const": "application/json" },
    "data": {
      "type": "object",
      "required": ["validacion_id", "nacimiento_id", "pureza_raza", "timestamp"],
      "properties": {
        "validacion_id": { "type": "string", "format": "uuid" },
        "nacimiento_id": { "type": "string", "format": "uuid" },
        "stud_book_id": { "type": "string", "format": "uuid" },
        "tipo_validacion": { "type": "string", "enum": ["Automatica", "Manual", "Mixta"] },
        "pureza_raza": { "type": "boolean" },
        "lineas_sangre": { "type": "object" },
        "ticket_validacion_manual": { "type": "string", "format": "uuid" },
        "timestamp": { "type": "string", "format": "date-time" }
      }
    }
  }
}
```

### 6.4. Schema: `DNAVerificado`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "DNAVerificado",
  "type": "object",
  "required": ["specversion", "type", "source", "id", "time", "datacontenttype", "data"],
  "properties": {
    "specversion": { "type": "string", "const": "1.0" },
    "type": { "type": "string", "const": "com.hayate.uma.nacimiento.dna.verificado" },
    "source": { "type": "string", "format": "uri-reference" },
    "id": { "type": "string", "format": "uuid" },
    "time": { "type": "string", "format": "date-time" },
    "datacontenttype": { "type": "string", "const": "application/json" },
    "data": {
      "type": "object",
      "required": ["verificacion_id", "nacimiento_id", "estado", "timestamp"],
      "properties": {
        "verificacion_id": { "type": "string", "format": "uuid" },
        "nacimiento_id": { "type": "string", "format": "uuid" },
        "laboratorio_id": { "type": "string", "format": "uuid" },
        "veterinario_did": { "type": "string", "pattern": "^did:hayate:" },
        "estado": { "type": "string", "enum": ["Verificado", "Inconsistente", "Fallido"] },
        "resultado": {
          "type": "object",
          "properties": {
            "probabilidad_parentesco": { "type": "number", "minimum": 0.0, "maximum": 1.0 },
            "madre_compatible": { "type": "boolean" },
            "padre_compatible": { "type": "boolean" }
          }
        },
        "timestamp": { "type": "string", "format": "date-time" }
      }
    }
  }
}
```

### 6.5. Schema: `ValidacionManualRequerida`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "ValidacionManualRequerida",
  "type": "object",
  "required": ["specversion", "type", "source", "id", "time", "datacontenttype", "data"],
  "properties": {
    "specversion": { "type": "string", "const": "1.0" },
    "type": { "type": "string", "const": "com.hayate.uma.nacimiento.validacion.manual.requerida" },
    "source": { "type": "string", "format": "uri-reference" },
    "id": { "type": "string", "format": "uuid" },
    "time": { "type": "string", "format": "date-time" },
    "datacontenttype": { "type": "string", "const": "application/json" },
    "data": {
      "type": "object",
      "required": ["ticket_id", "nacimiento_id", "razon", "timestamp"],
      "properties": {
        "ticket_id": { "type": "string", "format": "uuid" },
        "nacimiento_id": { "type": "string", "format": "uuid" },
        "validacion_id": { "type": "string", "format": "uuid" },
        "razon": { "type": "string" },
        "tipo_fallback": { "type": "string", "const": "ValidacionManual" },
        "timestamp": { "type": "string", "format": "date-time" }
      }
    }
  }
}
```

### 6.6. Schema: `CertificadoTemporalEmitido`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "CertificadoTemporalEmitido",
  "type": "object",
  "required": ["specversion", "type", "source", "id", "time", "datacontenttype", "data"],
  "properties": {
    "specversion": { "type": "string", "const": "1.0" },
    "type": { "type": "string", "const": "com.hayate.uma.nacimiento.certificado.temporal.emitido" },
    "source": { "type": "string", "format": "uri-reference" },
    "id": { "type": "string", "format": "uuid" },
    "time": { "type": "string", "format": "date-time" },
    "datacontenttype": { "type": "string", "const": "application/json" },
    "data": {
      "type": "object",
      "required": ["certificado_id", "nacimiento_id", "fecha_expiracion", "job_reintento_id", "timestamp"],
      "properties": {
        "certificado_id": { "type": "string", "format": "uuid" },
        "nacimiento_id": { "type": "string", "format": "uuid" },
        "fecha_emision": { "type": "string", "format": "date-time" },
        "fecha_expiracion": { "type": "string", "format": "date-time" },
        "job_reintento_id": { "type": "string", "format": "uuid" },
        "tipo_fallback": { "type": "string", "const": "CertificadoTemporal" },
        "timestamp": { "type": "string", "format": "date-time" }
      }
    }
  }
}
```

### 6.7. Schema: `NotificacionSENASAPendiente`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "NotificacionSENASAPendiente",
  "type": "object",
  "required": ["specversion", "type", "source", "id", "time", "datacontenttype", "data"],
  "properties": {
    "specversion": { "type": "string", "const": "1.0" },
    "type": { "type": "string", "const": "com.hayate.uma.nacimiento.notificacion.senasa.pendiente" },
    "source": { "type": "string", "format": "uri-reference" },
    "id": { "type": "string", "format": "uuid" },
    "time": { "type": "string", "format": "date-time" },
    "datacontenttype": { "type": "string", "const": "application/json" },
    "data": {
      "type": "object",
      "required": ["notificacion_id", "nacimiento_id", "job_reintento_id", "timestamp"],
      "properties": {
        "notificacion_id": { "type": "string", "format": "uuid" },
        "nacimiento_id": { "type": "string", "format": "uuid" },
        "job_reintento_id": { "type": "string", "format": "uuid" },
        "intentos_programados": { "type": "integer", "minimum": 1, "maximum": 10 },
        "tipo_fallback": { "type": "string", "const": "NotificacionDiferida" },
        "timestamp": { "type": "string", "format": "date-time" }
      }
    }
  }
}
```

### 6.8. Schema: `ReintentoProgramado`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "ReintentoProgramado",
  "type": "object",
  "required": ["specversion", "type", "source", "id", "time", "datacontenttype", "data"],
  "properties": {
    "specversion": { "type": "string", "const": "1.0" },
    "type": { "type": "string", "const": "com.hayate.uma.nacimiento.reintento.programado" },
    "source": { "type": "string", "format": "uri-reference" },
    "id": { "type": "string", "format": "uuid" },
    "time": { "type": "string", "format": "date-time" },
    "datacontenttype": { "type": "string", "const": "application/json" },
    "data": {
      "type": "object",
      "required": ["job_id", "tipo_job", "referencia_id", "proximo_reintento", "timestamp"],
      "properties": {
        "job_id": { "type": "string", "format": "uuid" },
        "tipo_job": { "type": "string" },
        "referencia_id": { "type": "string", "format": "uuid" },
        "intento_actual": { "type": "integer", "minimum": 1 },
        "max_intentos": { "type": "integer", "minimum": 1, "maximum": 10 },
        "proximo_reintento": { "type": "string", "format": "date-time" },
        "ultimo_error": { "type": "string" },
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
| `nacimiento:{id}` | String (JSON) | 300s | Cache de nacimiento completo | `nacimiento:550e8400-...` |
| `nacimiento:ueln:{codigo}` | String (UUID) | 3600s | Cache de UELN → nacimiento ID | `nacimiento:ueln:ARG-2026-000123` |
| `nacimiento:codigo:{codigo}` | String (UUID) | 3600s | Cache de código caso → nacimiento ID | `nacimiento:codigo:NAC-2026-000456` |
| `nacimiento:equino:{equino_id}` | Set | 300s | IDs de nacimientos por equino | `nacimiento:equino:550e8400-...` |
| `certificado:{id}` | String (JSON) | 300s | Cache de certificado | `certificado:550e8400-...` |
| `certificado:nacimiento:{nacimiento_id}` | String (UUID) | 300s | Certificado activo por nacimiento | `certificado:nacimiento:550e8400-...` |
| `validacion:{id}` | String (JSON) | 300s | Cache de validación | `validacion:550e8400-...` |
| `validacion:nacimiento:{nacimiento_id}` | String (UUID) | 300s | Validación por nacimiento | `validacion:nacimiento:550e8400-...` |
| `verificacion_dna:{id}` | String (JSON) | 300s | Cache de verificación DNA (sin datos sensibles) | `verificacion_dna:550e8400-...` |
| `genealogia:{id}` | String (JSON) | 300s | Cache de genealogía | `genealogia:550e8400-...` |
| `genealogia:nacimiento:{nacimiento_id}` | String (UUID) | 300s | Genealogía por nacimiento | `genealogia:nacimiento:550e8400-...` |
| `circuit_breaker:{servicio}` | String (JSON) | 60s | Estado de circuit breaker | `circuit_breaker:StudBook` |
| `ueln_sequence:{pais}:{anio}:{tenant_id}` | String (Integer) | 86400s | Secuencia UELN del año | `ueln_sequence:ARG:2026:tenant-123` |
| `codigo_caso_sequence:{anio}:{tenant_id}` | String (Integer) | 86400s | Secuencia código caso del año | `codigo_caso_sequence:2026:tenant-123` |
| `lock:nacimiento:{id}` | String | 30s | Lock distribuido para nacimiento | `lock:nacimiento:550e8400-...` |
| `lock:certificado:{id}` | String | 30s | Lock distribuido para certificado | `lock:certificado:550e8400-...` |
| `lock:ueln_sequence:{pais}:{anio}` | String | 10s | Lock para secuencia UELN | `lock:ueln_sequence:ARG:2026` |
| `lock:codigo_caso_sequence:{anio}` | String | 10s | Lock para secuencia código caso | `lock:codigo_caso_sequence:2026` |
| `rate_limit:{tenant}:nacimientos` | String (Integer) | 60s | Rate limiting counter | `rate_limit:tenant-123:nacimientos` |
| `consent_dna:{actor_did}:{nacimiento_id}:{tipo}` | String (JSON) | 31536000s | Consentimiento DNA cacheado | `consent_dna:did:hayate:...:nac-uuid:verificacion_dna` |
| `compatibilidad_razas:{raza1}:{raza2}` | String (Boolean) | 86400s | Cache de compatibilidad de razas | `compatibilidad_razas:Criollo:Criollo` |

### 7.2. Ejemplo de Estructura JSON en Cache

```json
{
  "key": "nacimiento:550e8400-e29b-41d4-a716-446655440000",
  "value": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "equino_id": "660e8400-e29b-41d4-a716-446655440001",
    "madre_id": "770e8400-e29b-41d4-a716-446655440002",
    "padre_id": "880e8400-e29b-41d4-a716-446655440003",
    "fecha_nacimiento": "2026-03-15",
    "lugar_nacimiento": "Refugio Los Aromos, Buenos Aires",
    "sexo": "Hembra",
    "raza": "Criollo",
    "color_capa": "Colorado",
    "caracteristicas_distintivas": "Mancha blanca en frente",
    "ueln_provisional": "ARG-2026-000123",
    "codigo_caso": "NAC-2026-000456",
    "estado": "Validado",
    "notificado_senasa": true,
    "notificado_stud_books": true,
    "notificacion_senasa_pendiente": false,
    "tenant_id": "tenant-123-uuid",
    "version": 3,
    "activo": true,
    "deleted_at": null,
    "created_at": "2026-03-15T10:00:00Z",
    "updated_at": "2026-03-15T10:30:00Z"
  },
  "ttl": 300
}
```

### 7.3. Estrategia de Invalidación de Cache

| Evento | Keys a Invalidar | Trigger |
|--------|------------------|---------|
| **Nacimiento creado** | `nacimiento:{id}`, `nacimiento:ueln:{codigo}`, `nacimiento:codigo:{codigo}`, `nacimiento:equino:{equino_id}` | POST /v1/nacimientos/registrar |
| **Nacimiento actualizado** | `nacimiento:{id}`, `nacimiento:equino:{equino_id}` | PATCH /v1/nacimientos/{id} |
| **Certificado emitido** | `certificado:{id}`, `certificado:nacimiento:{nacimiento_id}` | POST /v1/nacimientos/{id}/certificado |
| **Validación genealógica completada** | `validacion:{id}`, `validacion:nacimiento:{nacimiento_id}` | POST /v1/nacimientos/{id}/validar-genealogia |
| **Verificación DNA completada** | `verificacion_dna:{id}` | POST /v1/nacimientos/{id}/dna |
| **Genealogía registrada** | `genealogia:{id}`, `genealogia:nacimiento:{nacimiento_id}` | POST /v1/nacimientos/{id}/genealogia |
| **Circuit breaker activado** | `circuit_breaker:{servicio}` | Automático por fallos |
| **Secuencia UELN actualizada** | `ueln_sequence:{pais}:{anio}:{tenant_id}`, `lock:ueln_sequence:{pais}:{anio}` | POST /v1/nacimientos/registrar |
| **Secuencia código caso actualizada** | `codigo_caso_sequence:{anio}:{tenant_id}`, `lock:codigo_caso_sequence:{anio}` | POST /v1/nacimientos/registrar |
| **Consentimiento DNA otorgado** | `consent_dna:{actor_did}:{nacimiento_id}:{tipo}` | POST /v1/nacimientos/{id}/dna |

### 7.4. Circuit Breaker State en Redis

```json
{
  "key": "circuit_breaker:StudBook",
  "value": {
    "state": "OPEN",
    "failure_count": 7,
    "last_failure": "2026-12-22T14:30:00Z",
    "opened_at": "2026-12-22T14:30:05Z",
    "threshold": 5,
    "timeout_ms": 30000,
    "reset_timeout_ms": 60000,
    "fallback_activated": true,
    "fallback_type": "ValidacionManual"
  },
  "ttl": 60
}
```

---

## 8. Modelo de Datos para Storage (S3 WORM)

### 8.1. Estructura de Buckets y Objetos

**Bucket Principal:** `hayate-worm-uma-nacimientos`

**Estructura de Keys:**

```
s3://hayate-worm-uma-nacimientos/
├── {tenant_id}/
│   └── {equino_id}/
│       └── nacimientos/
│           └── {nacimiento_id}/
│               ├── nacimiento/
│               │   └── {fecha_nacimiento}_{actor_did}.json
│               ├── certificado/
│               │   ├── temporal/
│               │   │   └── {fecha_emision}_{actor_did}.pdf
│               │   └── permanente/
│               │       └── {fecha_emision}_{actor_did}.pdf
│               ├── validacion/
│               │   ├── automatica/
│               │   │   └── {fecha_validacion}_{stud_book_id}.json
│               │   └── manual/
│               │       └── {fecha_resolucion}_{validador_did}.json
│               ├── dna/
│               │   ├── muestras/
│               │   │   └── {fecha_solicitud}_{veterinario_did}.json (cifrado)
│               │   └── resultados/
│               │       └── {fecha_resultado}_{laboratorio_id}.json (cifrado)
│               ├── genealogia/
│               │   └── {fecha_registro}_{actor_did}.json
│               ├── fotos/
│               │   └── {fecha_foto}_{hash}.jpg (cifrado)
│               └── consentimientos/
│                   └── {fecha_consentimiento}_{actor_did}.json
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
| `x-amz-meta-nacimiento-id` | ID del nacimiento | `550e8400-e29b-41d4-a716-446655440000` |
| `x-amz-meta-equino-id` | ID del equino | `660e8400-e29b-41d4-a716-446655440001` |
| `x-amz-meta-madre-id` | ID de la madre | `770e8400-e29b-41d4-a716-446655440002` |
| `x-amz-meta-padre-id` | ID del padre | `880e8400-e29b-41d4-a716-446655440003` |
| `x-amz-meta-tenant-id` | ID del tenant | `tenant-123-uuid` |
| `x-amz-meta-ueln-provisional` | UELN provisional | `ARG-2026-000123` |
| `x-amz-meta-codigo-caso` | Código de caso | `NAC-2026-000456` |
| `x-amz-meta-tipo-documento` | Tipo de documento | `certificado`, `validacion`, `dna`, `genealogia`, `foto`, `consentimiento` |
| `x-amz-meta-actor-did` | DID del actor | `did:hayate:coordinador-789` |
| `x-amz-meta-stud-book-id` | ID del stud book | `stud-book-uuid` |
| `x-amz-meta-laboratorio-id` | ID del laboratorio DNA | `lab-uuid` |
| `x-amz-meta-encrypted` | Si está cifrado | `true` |
| `x-amz-meta-zkp-proof` | Si tiene ZKP proof | `true` |
| `x-amz-meta-ltv-archive-ref` | Referencia al LTV Archive | `ltv-archive-ref-123` |
| `x-amz-retention-mode` | Modo de retención | `COMPLIANCE` |
| `x-amz-retention-date` | Fecha de retención | `2046-12-22T14:30:00Z` |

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
        "arn:aws:s3:::hayate-worm-uma-nacimientos",
        "arn:aws:s3:::hayate-worm-uma-nacimientos/*"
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
      "Resource": "arn:aws:s3:::hayate-worm-uma-nacimientos/*",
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
      "Resource": "arn:aws:s3:::hayate-worm-uma-nacimientos/*",
      "Condition": {
        "DateLessThan": {
          "s3:x-amz-object-lock-retain-until-date": "2046-12-31T23:59:59Z"
        }
      }
    },
    {
      "Sid": "RequireEncryptionForDNA",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::hayate-worm-uma-nacimientos/*/dna/*",
      "Condition": {
        "StringNotEquals": {
          "s3:x-amz-meta-encrypted": "true"
        }
      }
    },
    {
      "Sid": "RequireZKPForDNA",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::hayate-worm-uma-nacimientos/*/dna/*",
      "Condition": {
        "StringNotEquals": {
          "s3:x-amz-meta-zkp-proof": "true"
        }
      }
    },
    {
      "Sid": "DenyAccessToDNAWithoutDPORole",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::hayate-worm-uma-nacimientos/*/dna/*",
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
-- Ejemplo de particionamiento para uma.nacimientos
CREATE TABLE uma.nacimientos (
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
```

### 9.2. Estrategias de Escalabilidad

| Estrategia | Descripción | Aplicación en UC06 |
|------------|-------------|-------------------|
| **Read Replicas** | Réplicas de lectura para queries | Consultas de audit trail y genealogías |
| **Connection Pooling** | PgBouncer para manejar conexiones | API Gateway → PostgreSQL |
| **Sharding** | Particionamiento horizontal por tenant | Multi-tenant architecture |
| **Caching** | Redis para datos frecuentes | Nacimientos, certificados, validaciones, circuit breakers |
| **Archiving** | Mover datos antiguos a cold storage | Audit trail > 2 años |
| **Event Sourcing** | Event Store para audit trail | KIZUSHI WORM |
| **Batch Processing** | Procesamiento batch para jobs | Jobs de reintento, notificaciones diferidas |
| **GPU Scaling** | Escalado de GPU para ZKP | ZKP proof generation |

### 9.3. Estrategia de Archiving

| Tipo de Dato | Retención Activa | Archivado | Eliminación |
|--------------|------------------|-----------|-------------|
| **Nacimientos activos** | Permanente | N/A | Nunca (soft delete) |
| **Nacimientos cancelados** | 2 años | 10 años | Auto |
| **Certificados permanentes** | Permanente | N/A | Nunca |
| **Certificados temporales** | 30 días | 10 años | Auto |
| **Validaciones genealógicas** | Permanente | N/A | Nunca |
| **Verificaciones DNA** | 2 años | Permanente | Auto |
| **Genealogías** | Permanente | N/A | Nunca |
| **Tickets validación manual** | 2 años | 7 años | Auto |
| **Jobs reintento completados** | 30 días | 1 año | Auto |
| **Consentimientos DNA** | Permanente | N/A | Nunca (append-only) |
| **Notificaciones SENASA** | 2 años | Permanente | Auto (append-only) |
| **Notificaciones stud books** | 2 años | 7 años | Auto |
| **Audit trail** | 2 años | Permanente | Nunca (append-only) |
| **Fotos** | 1 año | 5 años | Auto |
| **LTV Archives** | Permanente | N/A | Nunca |
| **Secuencias UELN/código** | Permanente | N/A | Nunca |
| **Cache Redis** | 5 minutos | N/A | Auto (TTL) |
| **Eventos Kafka** | 30 días | N/A | Auto (retention policy) |

---

## 10. Data Lineage y Trazabilidad

### 10.1. Flujo de Datos

```plantuml
@startuml UC06_Data_Lineage
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Data Lineage — UC06: Registrar Nacimiento (疾風)

rectangle "📥 Fuentes de Datos" {
    rectangle "Coordinador\n(WebForm)" as Coord
    rectangle "Veterinario\n(WebForm/Mobile)" as Vet
    rectangle "Propietario\n(WebForm)" as Prop
    rectangle "Stud Book API" as StudBook
    rectangle "SENASA API" as SENASA
    rectangle "DNA Lab API" as DNALab
    rectangle "UMA-05\n(Eventos)" as UMA05
    rectangle "UMA-11\n(Eventos)" as UMA11
}

rectangle "🔄 Procesamiento" {
    rectangle "API Gateway\n(Validación)" as API
    rectangle "UMA Engine\n(Registro + Validación + Certificación)" as UMA
    rectangle "Stud Book Services\n(Validación genealógica)" as StudBookSvc
    rectangle "DNA Services\n(Verificación DNA + GDPR Art. 9)" as DNASvc
    rectangle "Certification Services\n(Emisión de certificados)" as CertSvc
    rectangle "Fallback Manager\n(3 fallbacks)" as FallbackMgr
    rectangle "Job Scheduler\n(Reintentos)" as Scheduler
}

rectangle "📊 Almacenamiento" {
    database "PostgreSQL\n(Datos Maestros)" as PG
    database "Redis\n(Cache + Circuit Breakers + Locks + Secuencias)" as Redis
    database "S3 WORM\n(Certificados + LTV + DNA cifrado + Fotos)" as S3
    database "Kafka\n(Eventos)" as Kafka
    database "KIZUSHI\n(Audit Trail)" as KIZUSHI
    database "GPU Cluster\n(ZKP proofs)" as GPU
}

rectangle "📤 Consumidores" {
    rectangle "OMOTE\n(Portal Público)" as OMOTE
    rectangle "NOTIFY\n(Notificaciones)" as NOTIFY
    rectangle "UMA-05/11\n(Integración bidireccional)" as UMA_Out
    rectangle "SENASA\n(Notificación oficial)" as SENASA_Out
    rectangle "Stud Books\n(Notificación oficial)" as StudBook_Out
}

Coord --> API : "Datos de nacimiento"
Vet --> API : "Resultados DNA"
Prop --> API : "Consentimientos DNA"
API --> UMA : "Validated Command"
UMA --> StudBookSvc : "Validar genealogía"
UMA --> DNASvc : "Verificar DNA"
UMA --> CertSvc : "Emitir certificado"
UMA --> FallbackMgr : "Fallbacks"
UMA --> Scheduler : "Programar reintentos"
StudBookSvc --> StudBook : "Consulta validación"
DNASvc --> DNALab : "Verificación parentesco"
DNASvc --> GPU : "ZKP proofs"
CertSvc --> KIZUSHI : "Sellado PQC + LTV"
UMA --> PG : "INSERT/UPDATE nacimientos, certificados, validaciones, DNA, genealogías, tickets, jobs, consentimientos, notificaciones, fotos"
UMA --> Redis : "Cache + circuit breakers + locks + secuencias"
UMA --> Kafka : "Publish Events"
Kafka --> KIZUSHI : "Seal with PQC"
Kafka --> OMOTE : "Consume Event"
Kafka --> NOTIFY : "Consume Event"
Kafka --> UMA_Out : "Consume Event"
UMA --> S3 : "Store certificados + LTV + DNA cifrado + fotos"
UMA --> SENASA : "Notificar nacimiento"
UMA --> StudBook : "Notificar registro"
SENASA --> UMA : "Confirmación"
StudBook --> UMA : "Confirmación"

note right of UMA
  **UC con más dependencias regulatorias/éticas:**
  - 9 dependencias críticas/altas
  - Genealogía completa
  - Certificación con validez legal
  - DNA con GDPR Art. 9
  - 3 fallbacks
end note

note right of DNASvc
  **DNA Services:**
  - Verificación opcional
  - GDPR Art. 9 compliance
  - Cifrado AES-256-GCM
  - ZKP proof
  - Consentimientos versionados
end note

note right of CertSvc
  **Certification Services:**
  - Certificados con validez legal
  - Firma PQC + LTV
  - Almacenado en S3 WORM
  - Fallback a temporal
end note

note right of FallbackMgr
  **Fallback Manager:**
  - Validación manual (stud books)
  - Notificación diferida (SENASA)
  - Certificado temporal (KIZUSHI)
end note

@enduml
```

### 10.2. Matriz de Data Lineage

| Dato | Origen | Transformación | Destino | Retención | Sensibilidad |
|------|--------|----------------|---------|-----------|--------------|
| **Datos de nacimiento** | Coordinador | Validación + registro | PostgreSQL | Permanente (soft delete) | 🟠 Restringido |
| **Fotos del potro** | Coordinador | Cifrado AES-256-GCM | PostgreSQL + S3 | 1 año | 🟡 Confidencial |
| **UELN provisional** | Sistema | Generación de secuencia única | PostgreSQL + Redis | Permanente | 🟢 Público |
| **Código de caso** | Sistema | Generación de secuencia única | PostgreSQL + Redis | Permanente | 🟢 Público |
| **Resultados de validación stud book** | Stud Book API | Validación + fallback | PostgreSQL | Permanente | 🟢 Público |
| **Tickets de validación manual** | Sistema | Creación + asignación | PostgreSQL | 2 años | 🟡 Confidencial |
| **Datos DNA** | Veterinario/Lab | Cifrado AES-256-GCM + ZKP | PostgreSQL + S3 | 2 años | 🔴 Crítico |
| **Consentimientos DNA** | Propietario | Versionado + firma digital | PostgreSQL (append-only) | Permanente | 🔴 Crítico |
| **Resultados DNA** | Laboratorio DNA | Validación + registro | PostgreSQL | 2 años | 🔴 Crítico |
| **Certificados de nacimiento** | Sistema | Emisión + firma PQC + LTV | PostgreSQL + S3 WORM | Permanente | 🟢 Público |
| **LTV Archives** | KIZUSHI | PQC + LTV | S3 WORM | Permanente | 🔴 Crítico |
| **Audit trail** | Todos los componentes | Append-only + PQC | PostgreSQL + KIZUSHI | Permanente | 🔴 Crítico |
| **Notificaciones SENASA** | Sistema | Envío + confirmación | PostgreSQL (append-only) | 2 años | 🟠 Restringido |
| **Notificaciones stud books** | Sistema | Envío + confirmación | PostgreSQL | 2 años | 🟢 Público |
| **Jobs de reintento** | Sistema | Programación + ejecución | PostgreSQL | 30 días | 🟡 Confidencial |
| **Genealogías** | Sistema | Registro + integración UMA-11 | PostgreSQL | Permanente | 🟢 Público |
| **Secuencias UELN/código** | Sistema | Incremento atómico | PostgreSQL + Redis | Permanente | 🟢 Público |
| **Circuit breaker state** | Sistema | Monitoreo + state management | Redis | 60s (TTL) | 🟢 Público |
| **Eventos de dominio** | Todos los componentes | CloudEvents | Kafka, KIZUSHI | 30 días (Kafka), Permanente (KIZUSHI) | 🟠 Restringido |

### 10.3. Consideraciones de Privacidad en Data Lineage

| Flujo | Datos Personales | Nivel | Controles |
|-------|------------------|-------|-----------|
| **Nacimiento → PostgreSQL** | Todos los datos de nacimiento | 🟠 Restringido | Encryption at rest, RLS |
| **Fotos → PostgreSQL + S3** | Fotos del potro | 🟡 Confidencial | Cifrado AES-256-GCM |
| **DNA → PostgreSQL + S3** | Datos DNA | 🔴 Crítico | AES-256-GCM + ZKP + GDPR Art. 9 |
| **Consentimientos → PostgreSQL** | Consentimientos DNA | 🔴 Crítico | Append-only, versionado, firma digital |
| **Resultados DNA → PostgreSQL** | Resultados DNA | 🔴 Crítico | Encryption at rest, access control |
| **Certificados → PostgreSQL + S3** | Certificados | 🟢 Público | Publication Firewall |
| **Audit Trail → PostgreSQL** | Todos los cambios | 🔴 Crítico | Append-only, PQC + LTV |
| **Notificaciones SENASA → PostgreSQL** | Notificaciones | 🟠 Restringido | Encryption at rest |
| **Jobs → PostgreSQL** | Jobs de reintento | 🟡 Confidencial | Access control |
| **Genealogías → PostgreSQL** | Genealogías | 🟢 Público | Access control |
| **Validaciones → PostgreSQL** | Validaciones stud book | 🟢 Público | Access control |
| **Eventos → Kafka** | Eventos de dominio | 🟠 Restringido | PII masking in logs |
| **LTV Archives → S3 WORM** | Eventos sellados | 🔴 Crítico | PQC signatures, WORM storage |
| **Nacimiento → OMOTE** | Perfil público | 🟢 Público | Publication Firewall |
| **Notificaciones → NOTIFY** | Email, teléfono | 🟡 Confidencial | Encryption, minimal disclosure |

---

## 11. Seguridad y Privacidad de Datos

### 11.1. Row Level Security (RLS)

**Políticas implementadas:**

```sql
-- RLS para nacimientos
ALTER TABLE uma.nacimientos ENABLE ROW LEVEL SECURITY;
CREATE POLICY nacimientos_tenant_isolation ON uma.nacimientos
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID)
    WITH CHECK (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- RLS para certificados
ALTER TABLE uma.certificados_nacimiento ENABLE ROW LEVEL SECURITY;
CREATE POLICY certificados_tenant_isolation ON uma.certificados_nacimiento
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- RLS para validaciones
ALTER TABLE uma.validaciones_genealogicas ENABLE ROW LEVEL SECURITY;
CREATE POLICY validaciones_tenant_isolation ON uma.validaciones_genealogicas
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- RLS para verificaciones DNA (acceso restringido por GDPR Art. 9)
ALTER TABLE uma.verificaciones_dna ENABLE ROW LEVEL SECURITY;
CREATE POLICY verificaciones_dna_tenant_isolation ON uma.verificaciones_dna
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

CREATE POLICY verificaciones_dna_dpo_access ON uma.verificaciones_dna
    FOR SELECT
    TO uma_dpo_role
    USING (TRUE);

-- RLS para genealogías
ALTER TABLE uma.genealogias ENABLE ROW LEVEL SECURITY;
CREATE POLICY genealogias_tenant_isolation ON uma.genealogias
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- RLS para tickets
ALTER TABLE uma.tickets_validacion_manual ENABLE ROW LEVEL SECURITY;
CREATE POLICY tickets_tenant_isolation ON uma.tickets_validacion_manual
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- RLS para jobs
ALTER TABLE uma.jobs_reintento ENABLE ROW LEVEL SECURITY;
CREATE POLICY jobs_tenant_isolation ON uma.jobs_reintento
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- RLS para consentimientos DNA (acceso restringido por GDPR Art. 9)
ALTER TABLE uma.consentimientos_dna ENABLE ROW LEVEL SECURITY;
CREATE POLICY consentimientos_tenant_isolation ON uma.consentimientos_dna
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

CREATE POLICY consentimientos_dpo_access ON uma.consentimientos_dna
    FOR SELECT
    TO uma_dpo_role
    USING (TRUE);

-- RLS para notificaciones SENASA
ALTER TABLE uma.notificaciones_senasa ENABLE ROW LEVEL SECURITY;
CREATE POLICY notificaciones_senasa_tenant_isolation ON uma.notificaciones_senasa
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- RLS para notificaciones stud books
ALTER TABLE uma.notificaciones_stud_books ENABLE ROW LEVEL SECURITY;
CREATE POLICY notificaciones_stud_books_tenant_isolation ON uma.notificaciones_stud_books
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- RLS para secuencias
ALTER TABLE uma.ueln_sequence ENABLE ROW LEVEL SECURITY;
ALTER TABLE uma.codigo_caso_sequence ENABLE ROW LEVEL SECURITY;

CREATE POLICY ueln_sequence_tenant_isolation ON uma.ueln_sequence
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

CREATE POLICY codigo_caso_sequence_tenant_isolation ON uma.codigo_caso_sequence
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

-- RLS para fotos
ALTER TABLE uma.fotos_nacimiento ENABLE ROW LEVEL SECURITY;
CREATE POLICY fotos_tenant_isolation ON uma.fotos_nacimiento
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Aplicar RLS forzado
ALTER TABLE uma.nacimientos FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.certificados_nacimiento FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.validaciones_genealogicas FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.verificaciones_dna FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.genealogias FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.tickets_validacion_manual FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.jobs_reintento FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.consentimientos_dna FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.notificaciones_senasa FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.notificaciones_stud_books FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.ueln_sequence FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.codigo_caso_sequence FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.audit_entries FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.fotos_nacimiento FORCE ROW LEVEL SECURITY;
```

### 11.2. Encriptación de Datos

| Tipo de Dato | Método de Encriptación | Clave | Ubicación |
|--------------|----------------------|-------|-----------|
| **Datos DNA en PostgreSQL** | AES-256-GCM (column-level) | KMS managed key | Server-side |
| **Fotos en PostgreSQL** | AES-256-GCM (column-level) | KMS managed key | Server-side |
| **Datos DNA en S3** | SSE-S3 + ZKP | AWS managed key + ZKP proof | S3 WORM |
| **Fotos en S3** | SSE-S3 | AWS managed key | S3 |
| **Certificados en S3** | SSE-S3 + PQC signatures | AWS managed key + PQC | S3 WORM |
| **LTV Archives en S3** | PQC signatures + LTV | HSM managed key | S3 WORM |
| **Datos en tránsito** | TLS 1.3 | Certificate managed | Network |
| **Cache en Redis** | No encriptado (red privada) | — | Redis cluster |
| **Backups** | AES-256 | KMS managed key | S3 Glacier |
| **Consentimientos DNA** | AES-256-GCM + firma digital | KMS managed key | Server-side |

### 11.3. Data Masking para Perfiles Públicos

**Vista con masking:**

```sql
CREATE VIEW uma.nacimientos_public_profile AS
SELECT 
    n.id,
    n.equino_id,
    n.madre_id,
    n.padre_id,
    n.fecha_nacimiento,
    -- Sanitización de lugar (solo ciudad/provincia)
    SPLIT_PART(n.lugar_nacimiento, ',', 2) AS ciudad,
    n.sexo,
    n.raza,
    n.color_capa,
    -- Sanitización de UELN (mostrar solo primeros 3 y últimos 3 dígitos)
    CONCAT(LEFT(n.ueln_provisional, 7), '****', RIGHT(n.ueln_provisional, 3)) AS ueln_publico,
    n.codigo_caso,
    n.estado,
    n.activo
FROM uma.nacimientos n
WHERE n.deleted_at IS NULL
  AND n.activo = TRUE;

-- Grants para perfil público
GRANT SELECT ON uma.nacimientos_public_profile TO PUBLIC;
REVOKE ALL ON uma.nacimientos FROM PUBLIC;
REVOKE ALL ON uma.verificaciones_dna FROM PUBLIC;
REVOKE ALL ON uma.consentimientos_dna FROM PUBLIC;
REVOKE ALL ON uma.fotos_nacimiento FROM PUBLIC;
```

### 11.4. Políticas de Retención de Datos

| Tipo de Dato | Retención Activa | Archivado | Eliminación | Base Legal |
|--------------|------------------|-----------|-------------|------------|
| **Nacimientos activos** | Permanente | N/A | Nunca (soft delete) | ISO 11784/11785, UELN |
| **Nacimientos cancelados** | 2 años | 10 años | Auto | Ley 14.346 |
| **Certificados permanentes** | Permanente | N/A | Nunca | Ley 14.346 |
| **Certificados temporales** | 30 días | 10 años | Auto | Ley 14.346 |
| **Validaciones genealógicas** | Permanente | N/A | Nunca | UELN Standard |
| **Verificaciones DNA** | 2 años | Permanente | Auto | GDPR Art. 9 |
| **Genealogías** | Permanente | N/A | Nunca | UELN Standard |
| **Tickets validación manual** | 2 años | 7 años | Auto | ISO 27001 |
| **Jobs reintento completados** | 30 días | 1 año | Auto | Performance |
| **Consentimientos DNA** | Permanente + 7 años post-revocación | 7 años | Auto | GDPR Art. 7, Ley 25.326 |
| **Notificaciones SENASA** | 2 años | Permanente | Auto (append-only) | SENASA Res. 211/2019 |
| **Notificaciones stud books** | 2 años | 7 años | Auto | UELN Standard |
| **Audit trail** | 2 años | Permanente | Nunca (append-only) | ISO 27001, SOC 2 |
| **Fotos** | 1 año | 5 años | Auto | Consentimiento |
| **LTV Archives** | Permanente | N/A | Nunca | RFC 3126 |
| **Secuencias UELN/código** | Permanente | N/A | Nunca | UELN Standard |
| **Cache Redis** | 5 minutos | N/A | Auto (TTL) | Performance |
| **Eventos Kafka** | 30 días | N/A | Auto (retention policy) | Performance |

### 11.5. Controles de Privacidad Específicos de UC06

| Control | Implementación | Tabla/Campo Afectado |
|---------|----------------|---------------------|
| **Soft delete preservado** | Campos `deleted_at` + `activo` | `nacimientos`, `certificados_nacimiento` |
| **Audit trail append-only** | Triggers de prevención | `audit_entries`, `consentimientos_dna`, `notificaciones_senasa` |
| **DNA data protection** | AES-256-GCM + ZKP + access control | `verificaciones_dna.datos_cifrados`, `verificaciones_dna.zkp_proof` |
| **Consentimientos versionados** | Campo `version` + append-only | `consentimientos_dna` |
| **Publication Firewall** | Vista con masking | `nacimientos_public_profile`, `verificaciones_dna_public` |
| **Optimistic locking** | Campo `version` | `nacimientos`, `certificados`, `validaciones` |
| **Circuit breaker state** | Redis cache | `circuit_breaker:{servicio}` |
| **Data minimization** | Solo campos necesarios | Todos los campos opcionales |
| **Purpose limitation** | Consentimiento granular | `consentimientos_dna.tipos` |
| **Storage limitation** | Políticas automáticas | Retention policies |
| **Audit trail inmutable** | Append-only + PQC | `audit_entries`, KIZUSHI WORM |
| **Regulatory notifications** | Encryption in transit | SENASA, Stud Book APIs |
| **DNA consent tracking** | Append-only + versionado | `consentimientos_dna` |
| **Foto privacy** | Cifrado + access control | `fotos_nacimiento.datos_cifrados` |
| **ZKP for DNA** | Zero-Knowledge Proofs | `verificaciones_dna.zkp_proof` |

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
V38__create_nacimientos_table.sql
V39__create_certificados_nacimiento_table.sql
V40__create_validaciones_genealogicas_table.sql
V41__create_verificaciones_dna_table.sql
V42__create_genealogias_table.sql
V43__create_tickets_validacion_manual_table.sql
V44__create_jobs_reintento_table.sql
V45__create_consentimientos_dna_table.sql
V46__create_notificaciones_senasa_table.sql
V47__create_notificaciones_stud_books_table.sql
V48__create_ueln_sequence_table.sql
V49__create_codigo_caso_sequence_table.sql
V50__create_audit_entries_table.sql
V51__create_fotos_nacimiento_table.sql
V52__add_rls_policies_uc06.sql
V53__add_append_only_triggers.sql
V54__add_optimistic_locking_triggers.sql
V55__add_state_transition_triggers.sql
V56__add_encryption_triggers.sql
V57__create_public_views_uc06.sql
V58__insert_initial_sequences.sql
```

### 12.2. Ejemplo de Migration Script

```sql
-- V38__create_nacimientos_table.sql

-- Crear tabla principal de nacimientos
CREATE TABLE uma.nacimientos (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    equino_id UUID NOT NULL REFERENCES uma.equinos(id) ON DELETE CASCADE,
    madre_id UUID NOT NULL REFERENCES uma.equinos(id),
    padre_id UUID NOT NULL REFERENCES uma.equinos(id),
    fecha_nacimiento DATE NOT NULL,
    lugar_nacimiento VARCHAR(255) NOT NULL,
    sexo uma.sexo_enum NOT NULL,
    raza VARCHAR(100) NOT NULL,
    color_capa VARCHAR(100),
    caracteristicas_distintivas TEXT,
    ueln_provisional VARCHAR(50) NOT NULL UNIQUE,
    codigo_caso VARCHAR(50) NOT NULL UNIQUE,
    estado uma.estado_nacimiento_enum NOT NULL DEFAULT 'Registrado',
    notificado_senasa BOOLEAN NOT NULL DEFAULT FALSE,
    notificado_stud_books BOOLEAN NOT NULL DEFAULT FALSE,
    notificacion_senasa_pendiente BOOLEAN NOT NULL DEFAULT FALSE,
    tenant_id UUID NOT NULL,
    version INTEGER NOT NULL DEFAULT 1,
    activo BOOLEAN NOT NULL DEFAULT TRUE,
    deleted_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    CONSTRAINT chk_nacimientos_fecha_valida CHECK (
        fecha_nacimiento <= CURRENT_DATE AND
        fecha_nacimiento >= '1950-01-01'::DATE
    ),
    CONSTRAINT chk_nacimientos_equinos_diferentes CHECK (
        equino_id != madre_id AND
        equino_id != padre_id AND
        madre_id != padre_id
    ),
    CONSTRAINT chk_nacimientos_ueln_formato CHECK (
        ueln_provisional ~ '^[A-Z]{3}-\d{4}-\d{6}$'
    ),
    CONSTRAINT chk_nacimientos_codigo_formato CHECK (
        codigo_caso ~ '^NAC-\d{4}-\d{6}$'
    )
);

-- Índices
CREATE INDEX idx_nacimientos_equino ON uma.nacimientos(equino_id);
CREATE INDEX idx_nacimientos_madre ON uma.nacimientos(madre_id);
CREATE INDEX idx_nacimientos_padre ON uma.nacimientos(padre_id);
CREATE INDEX idx_nacimientos_estado ON uma.nacimientos(estado);
CREATE INDEX idx_nacimientos_tenant ON uma.nacimientos(tenant_id);
CREATE INDEX idx_nacimientos_fecha ON uma.nacimientos(fecha_nacimiento DESC);

-- RLS
ALTER TABLE uma.nacimientos ENABLE ROW LEVEL SECURITY;
CREATE POLICY nacimientos_tenant_isolation ON uma.nacimientos
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Trigger para updated_at
CREATE TRIGGER nacimientos_updated_at
    BEFORE UPDATE ON uma.nacimientos
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_nacimientos_updated_at();

-- Comentario
COMMENT ON TABLE uma.nacimientos IS 'Registros de nacimientos con información genealógica completa (UC06 - Ley 14.346)';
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

---

## 13. ADRs de Modelo de Datos

### 13.1. ADR-DM-UC06-001: Tabla `nacimientos` como Tabla Principal con Optimistic Locking

- **Estado**: ✅ Accepted
- **Contexto:** UC06 requiere registro de nacimientos con información genealógica completa, y múltiples coordinadores pueden intentar registrar el mismo nacimiento simultáneamente.
- **Decisión**: Crear tabla `uma.nacimientos` como tabla principal con campo `version` para optimistic locking.
- **Consecuencias**:
  - ✅ Prevención de pérdida de actualizaciones
  - ✅ Mejor performance que pessimistic locking
  - ✅ Detección temprana de conflictos
  - ⚠️ Requiere manejo de errores y reintentos
  - ⚠️ Posible frustración de usuario si hay alta contención
  - ⚠️ Necesita rate limiting per nacimiento

### 13.2. ADR-DM-UC06-002: Tablas `certificados_nacimiento` y `validaciones_genealogicas` Separadas

- **Estado**: ✅ Accepted
- **Contexto:** Los certificados y validaciones son procesos distintos con diferentes ciclos de vida.
- **Decisión**: Modelar `certificados_nacimiento` y `validaciones_genealogicas` como tablas separadas.
- **Consecuencias**:
  - ✅ Separación clara de responsabilidades
  - ✅ Fácil extensión de tipos de certificados y validaciones
  - ✅ Audit trail separado para cada proceso
  - ⚠️ Dos tablas que mantener
  - ⚠️ Requiere coordinación entre ambas
  - ⚠️ Necesita timeout handling

### 13.3. ADR-DM-UC06-003: Tabla `verificaciones_dna` con Cifrado Automático

- **Estado**: ✅ Accepted
- **Contexto:** Los datos DNA son altamente sensibles (GDPR Art. 9) y requieren protección especial.
- **Decisión**: Crear tabla `uma.verificaciones_dna` con trigger de cifrado automático para datos DNA.
- **Consecuencias**:
  - ✅ Protección automática de datos DNA
  - ✅ Cumplimiento de GDPR Art. 9
  - ✅ Audit trail específico
  - ⚠️ Complejidad de cifrado
  - ⚠️ Overhead de performance
  - ⚠️ Requiere key management

### 13.4. ADR-DM-UC06-004: Tablas Append-Only para Consentimientos y Notificaciones SENASA

- **Estado**: ✅ Accepted
- **Contexto:** Los consentimientos DNA y notificaciones SENASA deben ser inmutables para compliance legal.
- **Decisión**: Crear tablas `uma.consentimientos_dna` y `uma.notificaciones_senasa` como append-only con triggers que prevengan UPDATE y DELETE.
- **Consecuencias**:
  - ✅ Audit trail inmutable
  - ✅ Compliance con GDPR Art. 7, SENASA Res. 211/2019
  - ✅ Trazabilidad legal completa
  - ⚠️ Storage adicional
  - ⚠️ Complejidad de queries
  - ⚠️ Imposibilidad de corregir errores sin proceso formal

### 13.5. ADR-DM-UC06-005: Tablas de Secuencias Únicas para UELN y Código de Caso

- **Estado**: ✅ Accepted
- **Contexto:** Los UELN provisionales y códigos de caso deben ser únicos globalmente.
- **Decisión**: Crear tablas `uma.ueln_sequence` y `uma.codigo_caso_sequence` con funciones atómicas para generación de secuencias únicas.
- **Consecuencias**:
  - ✅ Unicidad garantizada
  - ✅ Fácil generación de secuencias
  - ✅ Compatible con estándares UELN
  - ⚠️ Requiere locks para concurrencia
  - ⚠️ Posible contención en alta carga
  - ⚠️ Necesita monitoring de secuencias

### 13.6. ADR-DM-UC06-006: Tabla `jobs_reintento` para Gestión de Reintentos

- **Estado**: ✅ Accepted
- **Contexto:** UC06 tiene múltiples reintentos programados (certificados, notificaciones SENASA, genealogía).
- **Decisión**: Crear tabla `uma.jobs_reintento` con estados y exponential backoff.
- **Consecuencias**:
  - ✅ Gestión centralizada de reintentos
  - ✅ Exponential backoff configurable
  - ✅ Audit trail de reintentos
  - ⚠️ Requiere job scheduler
  - ⚠️ Complejidad de manejo de múltiples jobs
  - ⚠️ Necesita monitoring de jobs

### 13.7. ADR-DM-UC06-007: Tabla `tickets_validacion_manual` para Fallback de Stud Books

- **Estado**: ✅ Accepted
- **Contexto:** Cuando stud books no están disponibles, se requiere validación manual.
- **Decisión**: Crear tabla `uma.tickets_validacion_manual` con estados y asignación a validadores.
- **Consecuencias**:
  - ✅ Gestión de validaciones manuales
  - ✅ Asignación a validadores
  - ✅ Audit trail de validaciones
  - ⚠️ Requiere proceso manual
  - ⚠️ SLA de 24h para validación
  - ⚠️ Necesita escalado automático

### 13.8. ADR-DM-UC06-008: Metadata JSONB para Datos Específicos de DNA y Certificados

- **Estado**: ✅ Accepted
- **Contexto:** Los datos DNA y certificados requieren datos específicos que varían por tipo.
- **Decisión**: Usar columnas `datos_cifrados`, `zkp_proof`, `contenido`, `firma_pqc` JSONB para almacenar datos específicos.
- **Consecuencias**:
  - ✅ Flexibilidad para diferentes tipos de datos
  - ✅ Sin necesidad de múltiples tablas
  - ✅ Fácil extensión a nuevos tipos
  - ⚠️ Requiere validación de schema a nivel de aplicación
  - ⚠️ Queries sobre JSONB pueden ser lentas
  - ⚠️ Necesita documentación clara de schema por tipo

### 13.9. ADR-DM-UC06-009: Circuit Breaker State en Redis

- **Estado**: ✅ Accepted
- **Contexto:** Los Stud Book APIs, SENASA API y KIZUSHI pueden fallar y necesitan circuit breakers.
- **Decisión**: Almacenar estado de circuit breakers en Redis con TTL de 60 segundos.
- **Consecuencias**:
  - ✅ Estado compartido entre instancias
  - ✅ Rápida lectura/escritura
  - ✅ Auto-expiración con TTL
  - ⚠️ Requiere Redis disponible
  - ⚠️ Posible pérdida de estado si Redis cae
  - ⚠️ Necesita fallback a estado por defecto

### 13.10. ADR-DM-UC06-010: Vistas Públicas con Data Masking

- **Estado**: ✅ Accepted
- **Contexto:** Los perfiles públicos de nacimientos no deben revelar PII sensible ni detalles de auditoría.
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
| **RISK-DM-UC06-001** | Data leakage entre tenants por fallo de RLS | 2 | 5 | 10 | Testing exhaustivo de políticas RLS + audit | Security Engineer |
| **RISK-DM-UC06-002** | Modificación de tablas append-only | 1 | 5 | 5 | Triggers de prevención + audit de BD | DBA Lead |
| **RISK-DM-UC06-003** | Race condition en gestión concurrente | 3 | 4 | 12 | Optimistic locking + testing | Architect |
| **RISK-DM-UC06-004** | Stud Book APIs caen durante validación | 3 | 4 | 12 | Circuit breakers + fallbacks + reconciliation job | Integration Lead |
| **RISK-DM-UC06-005** | SENASA API cae durante notificación | 3 | 4 | 12 | Circuit breakers + notificación diferida | Integration Lead |
| **RISK-DM-UC06-006** | KIZUSHI cae durante sellado | 2 | 5 | 10 | Certificado temporal + job de reintento | SRE Lead |
| **RISK-DM-UC06-007** | DNA data se filtra | 1 | 5 | 5 | Cifrado + access control + audit | Security Lead |
| **RISK-DM-UC06-008** | Consentimiento DNA no válido | 2 | 5 | 10 | Validación exhaustiva + versionado | Legal Counsel |
| **RISK-DM-UC06-009** | Secuencia UELN/código caso se corrompe | 1 | 5 | 5 | Locks distribuidos + backup de secuencias | DBA Lead |
| **RISK-DM-UC06-010** | Job de reintento no se ejecuta | 2 | 4 | 8 | Monitoring + alertas + manual fallback | SRE Lead |
| **RISK-DM-UC06-011** | Performance degradation por transacción compleja | 3 | 3 | 9 | Benchmarking continuo + profiling | DBA Lead |
| **RISK-DM-UC06-012** | Schema migration falla en producción | 2 | 5 | 10 | Blue-green deployment + rollback plan | DevOps Lead |

---

## 15. Referencias Cruzadas

### 15.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `04_Initial_Domain_Model.md` (UMA-06) | Entidades y VOs que se mapean a tablas |
| `08_Final_Class_Design.md` (UMA-06) | Clases que implementan el modelo |
| `09_Modern_Artifacts.md` (UMA-06) | Data Flow Diagrams |
| `11_UC_Specific_Security_Threats.md` (UMA-06) | Amenazas a datos |
| `13_Test_Strategy_and_Acceptance.md` (UMA-06) | Tests de modelo de datos |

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
| **GDPR Art. 9** | UE | https://gdpr.eu/article-9 | Special categories of data (DNA) |
| **Ley 25.326** | Argentina | http://www.sai.gob.ar/ | Protección de datos AR |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **ISO 11784/11785** | ISO | https://www.iso.org/standard/16416.html | Microchips de animales |
| **UELN** | WAHO | https://www.waho.org/ | Número de vida universal |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Identificación equina |
| **W3C DID Core** | W3C | https://www.w3.org/TR/did-core/ | Identidad descentralizada |
| **ISO 27001** | ISO | https://www.iso.org/standard/27001 | Gestión de seguridad |
| **SOC 2 Type II** | AICPA | https://www.aicpa.org/ | Controles de seguridad |
| **RFC 3126** | IETF | https://tools.ietf.org/html/rfc3126 | Long-Term Validation |
| **RFC 3161** | IETF | https://tools.ietf.org/html/rfc3161 | Timestamps |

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
| **Regulatory** | SENASA API, Stud Book API, DNA Lab API | Validación regulatoria |
| **Circuit Breaker** | Cockatiel, Opossum | Resilience |
| **Job Scheduler** | Bull, Agenda | Periodic tasks |

---

## 16. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-22 | Gastón Ruiz | Creación inicial del modelo de datos específico con 12 tablas nuevas (nacimientos, certificados_nacimiento, validaciones_genealogicas, verificaciones_dna, genealogias, tickets_validacion_manual, jobs_reintento, consentimientos_dna, notificaciones_senasa, notificaciones_stud_books, ueln_sequence, codigo_caso_sequence, audit_entries, fotos_nacimiento), 11 enums, ERD, schema PostgreSQL completo con constraints/índices/RLS/triggers append-only/triggers de transición de estado/triggers de cifrado DNA/optimistic locking, JSON Schemas para APIs, 8 CloudEvents Schemas, Redis cache structures, S3 WORM structure, RLS policies, data masking views, retention policies, data lineage, seguridad/privacidad, migración, 10 ADRs y 12 riesgos |

---

## 17. Anexos

- **Anexo A:** Schema PostgreSQL completo (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/schema-uc06.sql`)
- **Anexo B:** JSON Schemas para APIs (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/json-schemas-uc06/`)
- **Anexo C:** CloudEvents Schemas (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/cloudevents-schemas-uc06/`)
- **Anexo D:** Redis Data Structures (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/redis-structures-uc06.md`)
- **Anexo E:** S3 Bucket Policy (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/s3-policy-uc06.json`)
- **Anexo F:** RLS Policies (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/rls-policies-uc06.sql`)
- **Anexo G:** Migration Scripts (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/migrations-uc06/`)
- **Anexo H:** Append-Only Triggers (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/append-only-triggers-uc06.sql`)
- **Anexo I:** Optimistic Locking Triggers (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/optimistic-locking-triggers-uc06.sql`)
- **Anexo J:** State Transition Triggers (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/state-transition-triggers-uc06.sql`)
- **Anexo K:** Encryption Triggers (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/encryption-triggers-uc06.sql`)
- **Anexo L:** Public Views (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/public-views-uc06.sql`)
- **Anexo M:** Data Dictionary Global (`00_Global/G_Gobierno_Documental/05_Data_Dictionary.md`)
- **Anexo N:** PostgreSQL Documentation (`https://www.postgresql.org/docs/`)
- **Anexo O:** JSON Schema Specification (`https://json-schema.org/`)
- **Anexo P:** CloudEvents Specification (`https://cloudevents.io/`)
- **Anexo Q:** GDPR Art. 9 - Special Categories of Data (`https://gdpr.eu/article-9`)
- **Anexo R:** Ley 14.346 - Bienestar Animal (`http://www.sai.gob.ar/`)
- **Anexo S:** SENASA Resolución 211/2019 (`https://www.argentina.gob.ar/senasa`)
- **Anexo T:** ISO 11784/11785 - Microchips (`https://www.iso.org/standard/16416.html`)
- **Anexo U:** UELN Standard (WAHO) (`https://www.waho.org/`)
- **Anexo V:** W3C DID Core Specification (`https://www.w3.org/TR/did-core/`)
- **Anexo W:** RFC 3126 - Long-Term Validation (`https://tools.ietf.org/html/rfc3126`)
- **Anexo X:** RFC 3161 - Timestamps (`https://tools.ietf.org/html/rfc3161`)
- **Anexo Y:** ISO 27001 - Security Management (`https://www.iso.org/standard/27001`)
- **Anexo Z:** SOC 2 Type II - Security Controls (`https://www.aicpa.org/`)
- **Anexo AA:** Lista de Stud Books Oficiales
- **Anexo AB:** Lista de Laboratorios DNA Certificados
- **Anexo AC:** Catálogo de Razas Equinas
- **Anexo AD:** Catálogo de Compatibilidad de Razas
- **Anexo AE:** Catálogo de Colores/Capas
- **Anexo AF:** Formato de UELN Provisional
- **Anexo AG:** Formato de Código de Caso
- **Anexo AH:** Template de Certificado de Nacimiento
- **Anexo AI:** Proceso de Validación Manual de Stud Books
- **Anexo AJ:** Proceso de Notificación Diferida a SENASA
- **Anexo AK:** Proceso de Reintento de Certificado Permanente

---

<div align="center">
<i>馬 — "Caballo" — El modelo de datos como fundamento del sistema de registro genealógico en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-06 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>📊 Este documento contiene el modelo de datos específico del UC UMA-06. Acceso obligatorio para Data Architects, DBAs, Backend Developers, Legal Counsel, Compliance Officers, DPOs y auditores.</i>
</div>