# 10_UC_Specific_Data_Model — Modelo de Datos Específico del UC UMA-09: Gestionar Nombres y Alias

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-09 — Gestionar Nombres y Alias  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-27  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Modelo de Datos Específico — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Data Architects, DBAs, Backend Developers, Legal Counsel, Compliance Officers, DPOs y auditores de trazabilidad regulatoria y ética  
> **Estándar de Referencia:** SQL:2016, JSON Schema Draft 2020-12, CloudEvents 1.0.2, ISO 11179 (Metadata Registry), ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 5 y 16, WAHO Naming Rules  
> **Mermaid Version:** 11.x (erDiagram nativo)  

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

Este **UC-Specific Data Model** define la **estructura de datos exacta** necesaria para implementar el caso de uso **UMA-09: Gestionar Nombres y Alias**. A diferencia de los UCs anteriores (UMA-01/02 de creación, UMA-03 de regularización, UMA-04 de gestión CRUD, UMA-05 de detección de duplicados, UMA-06 de registro de nacimiento, UMA-07 de importación masiva, UMA-08 de gestión multimedia), este UC introduce **nuevas entidades específicas** para el proceso de gestión de identidad nominal, con particularidades críticas:

1. **Gestión dinámica** de nombres registrados, nombres de establo, alias y apodos
2. **Validación multi-nivel** con reglas de nomenclatura de Stud Books (WAHO)
3. **Verificación externa** de unicidad con APIs de Stud Books
4. **Justificación obligatoria** para cambios de nombre oficial (mínimo 50 caracteres)
5. **Autenticación fuerte** con MFA para cambios críticos
6. **Registro histórico inmutable** con firmas PQC + LTV en KIZUSHI
7. **Fallback asíncrono** cuando APIs externas no responden
8. **Integración bidireccional** con Stud Books oficiales
9. **Prevención de fraude** mediante auditoría criptográfica
10. **Cumplimiento de estándares** WAHO, ISO 11784/11785, UELN, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 5 y 16

### 1.2. Propósito

1. **Definir el esquema físico** de PostgreSQL para las entidades de UC09
2. **Especificar contratos de datos** para APIs (JSON Schema) y Eventos (CloudEvents)
3. **Diseñar estructuras de cache** en Redis para performance y circuit breakers
4. **Establecer políticas de almacenamiento** en S3 WORM para justificaciones cifradas y LTV Archives
5. **Garantizar integridad transaccional** mediante ACID y Unit of Work
6. **Garantizar inmutabilidad del audit trail** mediante triggers append-only
7. **Prevenir race conditions** mediante optimistic locking
8. **Garantizar seguridad y privacidad** mediante RLS, encriptación y audit trail
9. **Planificar la escalabilidad** mediante particionamiento
10. **Servir como fuente de verdad** para DBAs y desarrolladores backend
11. **Facilitar la trazabilidad** de datos desde el origen hasta el consumo
12. **Cumplir compliance regulatorio y ético** (WAHO, ISO 11784/11785, UELN, SENASA, Ley 14.346, GDPR Art. 5 y 16)

### 1.3. Diferencias Clave con UCs Anteriores

| Aspecto | UMA-07 | UMA-08 | UMA-09 |
|---------|--------|--------|--------|
| **Operación principal** | Bulk Import + Transform | Upload + Validate + Encrypt + Associate | **Manage + Validate + Sync + Audit** |
| **Tabla principal** | `uma.importaciones` | `uma.fotos` | **`uma.nombres`** |
| **Tablas nuevas** | 14 | 14 | **12** (+ nombres, alias, historial_nombres, solicitudes_cambio, textos_nombre, justificaciones, prefijos_criadero, validaciones_resultado, lista_negra, reglas_nomenclatura, stud_book_refs) |
| **Enums** | 8 | 8 | **7** (+ tipo_nombre, estado_nombre, estado_solicitud, tipo_validacion, resultado_validacion, tipo_cambio, fuente_validacion) |
| **Transacciones** | Bulk Import + Transform + Async + Rollback atómico | Upload + Validate + Encrypt + Associate atómico | **Manage + Validate + Sync + Audit atómico** |
| **Audit trail** | Exhaustivo + migración + transformación + validación + rollback | Exhaustivo + multimedia + cifrado + versionado + eliminación | **Exhaustivo + validación multi-nivel + justificación + sincronización** |
| **Append-only tables** | 3 | 3 | **2** (historial_nombres, audit_entries) |
| **Optimistic locking** | Sí | Sí | **Sí** (nombres, solicitudes_cambio) |
| **Soft delete** | Sí | Sí | **Sí** (nombres, alias) |
| **Cifrado column-level** | Sí (datos legacy) | Sí (fotos + GPS) | **Sí** (justificaciones) |
| **Circuit breaker state** | Sí (UMA-05 + UMA-04 + SENASA + Stud Books) | Sí (CDN + S3 + KIZUSHI + UMA-15 + UMA-16) | **Sí** (Stud Book + SENASA + WAHO + UMA-01/02/03/04) |
| **Jobs de reintento** | Sí | Sí | **Sí** (sincronización con Stud Book) |
| **Checkpoints** | Sí | Sí | **Sí** (para recovery de sincronización) |
| **Consentimientos** | Sí (datos legacy GDPR Art. 25) | Sí (geolocalización GDPR Art. 25) | **Sí** (justificaciones GDPR Art. 5 y 16) |
| **Secuencias únicas** | No | No | **No** (usa IDs de nombre como identificadores únicos) |

### 1.4. Alcance

Este documento cubre:

- ✅ **Modelo Lógico (ERD)** específico para UC09 con 4 entidades principales
- ✅ **Modelo Físico (DDL)** para PostgreSQL 15+ con 12 tablas nuevas, 7 enums, constraints, índices, RLS, triggers append-only, triggers de transición de estado, triggers de cifrado, optimistic locking
- ✅ **JSON Schemas** para Request/Response de API (RegistrarNombre, SolicitarCambio, NombreResponse, HistorialResponse, AliasResponse, SolicitudResponse, AuditTrailResponse)
- ✅ **CloudEvents Schema** para 10 eventos de dominio (NombreRegistrado, AliasRegistrado, SolicitudCambioCreada, SolicitudAprobada, SolicitudRechazada, NombrePrincipalCambiado, AliasDesactivado, NombreDesactivado, NombreReactivado, ReconciliacionCompletada)
- ✅ **Redis Data Structures** para cache, circuit breakers, distributed locks, checkpoints, secuencias
- ✅ **S3 Object Structure** para justificaciones cifradas, LTV Archives
- ✅ **Row Level Security (RLS)** para multi-tenancy
- ✅ **Triggers append-only** para audit trail inmutable
- ✅ **Triggers de cifrado** para justificaciones (AES-256-GCM)
- ✅ **Optimistic locking** con campo `version`
- ✅ **Soft delete** con campos `deactivated_at` y `estado`
- ✅ **Estrategias de particionamiento** y escalabilidad
- ✅ **Data Lineage** y flujos de datos con clasificación de sensibilidad regulatoria/ética
- ✅ **Políticas de encriptación** y privacidad
- ✅ **Estrategia de migración** de esquema
- ✅ **10 ADRs** de modelado de datos específicos de UC09
- ✅ **15 riesgos** específicos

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
| `04_Initial_Domain_Model.md` (UMA-09) | **Fuente**: entidades y VOs que se mapean a tablas |
| `08_Final_Class_Design.md` (UMA-09) | **Refina**: clases concretas con atributos |
| `09_Modern_Artifacts.md` (UMA-09) | **Complementa**: Data Flow Diagrams |
| `11_UC_Specific_Security_Threats.md` (UMA-09) | **Protege**: amenazas a datos |
| `10_Privacy_Retention_LegalHold.md` (EPIC) | **Rige**: políticas de privacidad y retención |
| `02_Equine_Lifecycle_State_Model.md` (EPIC) | **Complementa**: estado del equino |
| `04_Identifier_Standards.md` (EPIC) | **Complementa**: estándares de identificación |

---

## 2. Principios de Modelado de Datos

### 2.1. Los 18 Principios

| # | Principio | Descripción | Implementación en UC09 |
|---|-----------|-------------|----------------------|
| **DM1** | **Single Source of Truth** | Cada dato tiene una única fuente autorizada | `uma.nombres` es la fuente de gestión de identidad nominal |
| **DM2** | **Normalization (3NF)** | Minimizar redundancia | Tablas separadas para nombres, alias, historial, solicitudes |
| **DM3** | **Immutability for Audit** | Los datos históricos no se modifican | `uma.historial_nombres`, `uma.audit_entries` son append-only |
| **DM4** | **Soft Deletes** | Los datos no se borran físicamente | Columnas `deactivated_at` y `estado` en nombres, alias |
| **DM5** | **Multi-Tenancy Isolation** | Datos de tenants aislados | RLS (Row Level Security) por `tenant_id` |
| **DM6** | **Encryption at Rest** | Datos sensibles cifrados | AES-256-GCM para justificaciones |
| **DM7** | **Type Safety** | Tipos de datos estrictos | UUID, TIMESTAMPTZ, ENUMs, CHECK constraints |
| **DM8** | **Performance by Design** | Índices para queries críticos | Índices B-Tree en nombre_id, equino_id, checksum, texto |
| **DM9** | **Scalability** | Diseñado para crecer | Particionamiento por `tenant_id` y `fecha_cambio` |
| **DM10** | **Privacy by Default** | Minimización de datos expuestos | Vistas con masking para perfiles públicos |
| **DM11** | **Regulatory Compliance by Design** | Cumplimiento normativo integrado | WAHO, ISO 11784/11785, UELN, SENASA, Ley 14.346 |
| **DM12** | **Ethics Compliance by Design** | Ética en IA y datos sensibles integrada | GDPR Art. 5 y 16 para justificaciones |
| **DM13** | **Identity-Aware** | Procesos de identidad modelados explícitamente | Nombre, Alias, HistorialNombre |
| **DM14** | **Validation-Aware** | Validaciones multi-nivel modeladas | ValidadorNombres, ListaNegra, ReglasNomenclatura |
| **DM15** | **Async-Processing-Aware** | Procesamiento asíncrono con jobs en cola | Tablas de jobs_reintento, checkpoints |
| **DM16** | **Audit-Aware** | Auditoría inmutable modelada | HistorialNombre, AuditEntry |
| **DM17** | **Optimistic Locking** | Prevención de race conditions | Campo `version` en nombres, solicitudes_cambio |
| **DM18** | **History Preservation** | Preservación de historial inmutable | HistorialNombre con append-only |

### 2.2. Comparación: Modelo UMA-07 vs. UMA-08 vs. UMA-09

| Aspecto | UMA-07 | UMA-08 | UMA-09 |
|---------|--------|--------|--------|
| **Tablas principales** | `importaciones` | `fotos` | **`nombres`** |
| **Tablas de audit** | 3 | 3 | **2** (historial_nombres, audit_entries) |
| **Tablas de validación** | 0 | 0 | **6** (textos_nombre, validaciones_resultado, lista_negra, reglas_nomenclatura, prefijos_criadero, stud_book_refs) |
| **Tablas de procesamiento** | 4 | 3 | **2** (solicitudes_cambio, alias) |
| **Enums** | 8 | 8 | **7** |
| **Constraints CHECK** | 35+ | 35+ | **30+** |
| **Triggers** | 18+ | 18+ | **15+** |
| **Índices** | 40+ | 40+ | **35+** |
| **Vistas** | 6 | 6 | **5** |
| **RLS Policies** | 12 | 14 | **12** |
| **Cifrado column-level** | Sí | Sí | **Sí** (justificaciones) |
| **Circuit breaker state** | Sí | Sí | **Sí** (5 circuit breakers) |
| **Jobs de reintento** | Sí | Sí | **Sí** |
| **Checkpoints** | Sí | Sí | **Sí** |
| **Consentimientos** | Sí | Sí | **Sí** (justificaciones GDPR Art. 5 y 16) |
| **Secuencias únicas** | No | No | **No** (usa IDs de nombre) |

---

## 3. Modelo Lógico de Datos (ERD)

### 3.1. Diagrama Entidad-Relación

```mermaid
%%{init: {'theme': 'dark'}}%%
erDiagram
    EQUINO ||--o{ NOMBRE : "tiene"
    NOMBRE ||--o{ ALIAS : "tiene"
    NOMBRE ||--o{ HISTORIAL_NOMBRE : "registra"
    NOMBRE ||--o{ SOLICITUD_CAMBIO : "genera"
    NOMBRE ||--|| TEXTO_NOMBRE : "contiene"
    NOMBRE ||--o| PREFIJO_CRIADERO : "puede tener"
    NOMBRE ||--|| VALIDACION_RESULTADO : "sometido a"
    ALIAS ||--|| TEXTO_NOMBRE : "contiene"
    HISTORIAL_NOMBRE ||--|| AUDIT_ENTRY : "registrado en"
    SOLICITUD_CAMBIO ||--|| JUSTIFICACION : "contiene"
    SOLICITUD_CAMBIO ||--|| VALIDACION_RESULTADO : "sometido a"
    SOLICITUD_CAMBIO ||--o| STUD_BOOK_REF : "sincroniza con"
    AUDIT_ENTRY ||--|| FIRMA_HIBRIDA : "firmado con"
    VALIDACION_RESULTADO ||--o{ LISTA_NEGRA : "valida contra"
    VALIDACION_RESULTADO ||--|| REGLAS_NOMENCLATURA : "aplica"

    EQUINO {
        uuid id PK
        string did_definitivo UK
        string nombre_comun
        string estado_vital
        uuid tenant_id FK
        integer version
    }

    NOMBRE {
        uuid id PK
        uuid equino_id FK
        uuid texto_nombre_id FK
        uuid prefijo_criadero_id FK
        uuid validacion_resultado_id FK
        string tipo_nombre
        string estado
        boolean es_principal
        uuid tenant_id
        integer version
        datetime deactivated_at
        datetime created_at
        datetime updated_at
    }

    ALIAS {
        uuid id PK
        uuid nombre_id FK
        uuid texto_nombre_id FK
        string estado
        uuid tenant_id
        datetime created_at
        datetime deactivated_at
    }

    HISTORIAL_NOMBRE {
        uuid id PK
        uuid nombre_id FK
        uuid audit_entry_id FK
        string tipo_cambio
        string nombre_anterior
        string nombre_nuevo
        datetime fecha_cambio
        uuid actor_did
        uuid tenant_id
    }

    SOLICITUD_CAMBIO {
        uuid id PK
        uuid nombre_id FK
        uuid justificacion_id FK
        uuid validacion_resultado_id FK
        uuid stud_book_ref_id FK
        string estado
        string nombre_solicitado
        datetime fecha_solicitud
        datetime fecha_resolucion
        uuid actor_did
        uuid tenant_id
        integer version
    }

    TEXTO_NOMBRE {
        uuid id PK
        string texto
        integer longitud
        string checksum
        boolean es_oficial
        uuid tenant_id
    }

    JUSTIFICACION {
        uuid id PK
        string texto_cifrado
        integer longitud
        string checksum
        uuid tenant_id
    }

    PREFIJO_CRIADERO {
        uuid id PK
        string prefijo
        string criadero_nombre
        uuid criadero_id
        uuid tenant_id
    }

    VALIDACION_RESULTADO {
        uuid id PK
        string resultado
        string tipo_validacion
        string fuente_validacion
        jsonb detalles
        datetime fecha_validacion
        uuid tenant_id
    }

    LISTA_NEGRA {
        uuid id PK
        string palabra
        string categoria
        boolean activa
        datetime fecha_actualizacion
        uuid tenant_id
    }

    REGLAS_NOMENCLATURA {
        uuid id PK
        string stud_book
        integer longitud_minima
        integer longitud_maxima
        string caracteres_permitidos
        jsonb palabras_reservadas
        uuid tenant_id
    }

    STUD_BOOK_REF {
        uuid id PK
        string stud_book_id
        string referencia_externa
        string estado_sincronizacion
        datetime fecha_sincronizacion
        uuid tenant_id
    }

    AUDIT_ENTRY {
        uuid id PK
        string actor_did
        string accion
        string recurso
        datetime fecha
        jsonb firma_pqc
        string ltv_archive_ref
        uuid tenant_id
    }

    FIRMA_HIBRIDA {
        uuid id PK
        string clasica
        string pqc
        datetime timestamp
        string ltv_archive_ref
    }
```

### 3.2. Descripción de Entidades

| Entidad | Tipo | Descripción | Cardinalidad con Nombre | Operación en UC09 |
|---------|------|-------------|------------------------|-------------------|
| **equinos** | Aggregate Root (EPIC) | Datos principales del equino (lectura + versionado) | 1 | READ + UPDATE version |
| **nombres** | Entity principal | Gestión de nombres oficiales y alias | 1 | **CRUD completo** |
| **alias** | Entity | Alias internos de un nombre | 0..* | INSERT + UPDATE |
| **historial_nombres** | Entity (append-only) | Registro histórico inmutable de cambios | 0..* | INSERT (append-only) |
| **solicitudes_cambio** | Entity | Solicitudes de cambio de nombre oficial | 0..* | INSERT + UPDATE |
| **textos_nombre** | Value Object | Texto del nombre con validaciones | 1 | INSERT |
| **justificaciones** | Value Object | Justificación cifrada del cambio | 0..1 | INSERT |
| **prefijos_criadero** | Value Object | Prefijo de criadero del nombre | 0..1 | INSERT |
| **validaciones_resultado** | Value Object | Resultado de validación | 0..* | INSERT |
| **lista_negra** | Value Object | Palabras prohibidas | 0..* | INSERT + UPDATE |
| **reglas_nomenclatura** | Value Object | Reglas por Stud Book | 0..* | INSERT |
| **stud_book_refs** | Value Object | Referencia externa en Stud Book | 0..1 | INSERT + UPDATE |
| **audit_entries** | Value Object (append-only) | Entrada de audit trail inmutable | 0..* | INSERT (append-only) |
| **firmas_hibridas** | Value Object | Firma PQC + LTV | 0..* | INSERT |

### 3.3. Value Objects (Embedded en Tablas)

| Value Object | Tabla | Columna | Tipo | Descripción |
|--------------|-------|---------|------|-------------|
| **TextoNombre** | nombres | texto_nombre_id | UUID FK | Referencia a texto del nombre |
| **Justificacion** | solicitudes_cambio | justificacion_id | UUID FK | Referencia a justificación |
| **PrefijoCriadero** | nombres | prefijo_criadero_id | UUID FK | Referencia a prefijo |
| **ValidacionResultado** | nombres | validacion_resultado_id | UUID FK | Referencia a resultado |
| **ListaNegra** | lista_negra | (tabla) | Tabla | Palabras prohibidas |
| **ReglasNomenclatura** | reglas_nomenclatura | (tabla) | Tabla | Reglas por Stud Book |
| **StudBookRef** | stud_book_refs | (tabla) | Tabla | Referencia externa |
| **AuditEntry** | audit_entries | (tabla) | Tabla | Entrada de audit |
| **FirmaHibrida** | audit_entries | firma_pqc | JSONB | Firma PQC + LTV |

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

-- NUEVAS enumeraciones para UC09
CREATE TYPE uma.tipo_nombre_enum AS ENUM (
    'Oficial',
    'Alias',
    'Apodo'
);

CREATE TYPE uma.estado_nombre_enum AS ENUM (
    'Activo',
    'Desactivado',
    'PendienteValidacion'
);

CREATE TYPE uma.estado_solicitud_enum AS ENUM (
    'Pendiente',
    'Aprobado',
    'Rechazado',
    'PendienteValidacionExterna'
);

CREATE TYPE uma.tipo_validacion_enum AS ENUM (
    'Formato',
    'ListaNegra',
    'UnicidadLocal',
    'UnicidadGlobal',
    'Prefijo',
    'Justificacion'
);

CREATE TYPE uma.resultado_validacion_enum AS ENUM (
    'Valido',
    'Invalido',
    'Pendiente'
);

CREATE TYPE uma.tipo_cambio_enum AS ENUM (
    'Registro',
    'Cambio',
    'AliasAgregado',
    'AliasDesactivado',
    'PrincipalEstablecido',
    'Desactivacion',
    'Reactivacion'
);

CREATE TYPE uma.fuente_validacion_enum AS ENUM (
    'Local',
    'StudBook',
    'WAHO'
);
```

### 4.2. Tabla Principal: `uma.nombres` (CRUD Completo)

```sql
-- Tabla principal de nombres
CREATE TABLE uma.nombres (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    equino_id UUID NOT NULL REFERENCES uma.equinos(id),
    texto_nombre_id UUID NOT NULL REFERENCES uma.textos_nombre(id),
    prefijo_criadero_id UUID REFERENCES uma.prefijos_criadero(id),
    validacion_resultado_id UUID NOT NULL REFERENCES uma.validaciones_resultado(id),
    tipo_nombre uma.tipo_nombre_enum NOT NULL,
    estado uma.estado_nombre_enum NOT NULL DEFAULT 'Activo',
    es_principal BOOLEAN NOT NULL DEFAULT FALSE,
    tenant_id UUID NOT NULL,
    version INTEGER NOT NULL DEFAULT 1,
    deactivated_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de nombre
    CONSTRAINT chk_nombres_estado CHECK (
        estado IN ('Activo', 'Desactivado', 'PendienteValidacion')
    ),
    
    -- Constraints de soft delete
    CONSTRAINT chk_nombres_soft_delete CHECK (
        (deactivated_at IS NULL AND estado != 'Desactivado') OR
        (deactivated_at IS NOT NULL AND estado = 'Desactivado')
    ),
    
    -- Constraints de tenant
    CONSTRAINT chk_nombres_tenant CHECK (
        tenant_id IS NOT NULL
    ),
    
    -- Constraint de nombre principal único por equino
    CONSTRAINT uk_nombres_principal_equino UNIQUE (equino_id) WHERE es_principal = TRUE AND estado = 'Activo'
);

-- Índices críticos para UC09
CREATE INDEX idx_nombres_equino ON uma.nombres(equino_id);
CREATE INDEX idx_nombres_texto ON uma.nombres(texto_nombre_id);
CREATE INDEX idx_nombres_estado ON uma.nombres(estado);
CREATE INDEX idx_nombres_tenant ON uma.nombres(tenant_id);
CREATE INDEX idx_nombres_tipo ON uma.nombres(tipo_nombre);
CREATE INDEX idx_nombres_principal ON uma.nombres(es_principal) WHERE es_principal = TRUE;
CREATE INDEX idx_nombres_fecha ON uma.nombres(created_at DESC);
CREATE INDEX idx_nombres_activos ON uma.nombres(estado) WHERE deactivated_at IS NULL AND estado = 'Activo';
CREATE INDEX idx_nombres_desactivados ON uma.nombres(estado) WHERE deactivated_at IS NOT NULL;

-- Trigger para updated_at
CREATE OR REPLACE FUNCTION uma.update_nombres_updated_at()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER nombres_updated_at
    BEFORE UPDATE ON uma.nombres
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_nombres_updated_at();

-- Trigger para validar transiciones de estado
CREATE OR REPLACE FUNCTION uma.validar_transicion_estado_nombre()
RETURNS TRIGGER AS $$
BEGIN
    -- Transiciones válidas según máquina de estados
    IF OLD.estado = 'Activo' AND NEW.estado NOT IN ('Desactivado', 'PendienteValidacion') THEN
        RAISE EXCEPTION 'Transicion invalida: Activo → %', NEW.estado;
    END IF;
    
    IF OLD.estado = 'PendienteValidacion' AND NEW.estado NOT IN ('Activo', 'Desactivado') THEN
        RAISE EXCEPTION 'Transicion invalida: PendienteValidacion → %', NEW.estado;
    END IF;
    
    IF OLD.estado = 'Desactivado' THEN
        RAISE EXCEPTION 'No se permite transicion desde estado Desactivado';
    END IF;
    
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER nombres_validar_transicion_estado
    BEFORE UPDATE OF estado ON uma.nombres
    FOR EACH ROW
    WHEN (OLD.estado IS DISTINCT FROM NEW.estado)
    EXECUTE FUNCTION uma.validar_transicion_estado_nombre();

-- Trigger para optimistic locking
CREATE OR REPLACE FUNCTION uma.validar_optimistic_locking_nombres()
RETURNS TRIGGER AS $$
BEGIN
    IF NEW.version <= OLD.version THEN
        RAISE EXCEPTION 'Optimistic locking conflict: expected version > %, got %', OLD.version, NEW.version;
    END IF;
    
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER nombres_optimistic_locking
    BEFORE UPDATE ON uma.nombres
    FOR EACH ROW
    WHEN (OLD.version IS DISTINCT FROM NEW.version)
    EXECUTE FUNCTION uma.validar_optimistic_locking_nombres();

-- RLS
ALTER TABLE uma.nombres ENABLE ROW LEVEL SECURITY;
CREATE POLICY nombres_tenant_isolation ON uma.nombres
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT, UPDATE ON uma.nombres TO uma_app_role;
REVOKE DELETE ON uma.nombres FROM uma_app_role; -- Solo soft delete
```

### 4.3. Tabla Nueva: `uma.alias`

```sql
-- Tabla de alias de nombres
CREATE TABLE uma.alias (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    nombre_id UUID NOT NULL REFERENCES uma.nombres(id) ON DELETE CASCADE,
    texto_nombre_id UUID NOT NULL REFERENCES uma.textos_nombre(id),
    estado uma.estado_nombre_enum NOT NULL DEFAULT 'Activo',
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    deactivated_at TIMESTAMPTZ,
    
    -- Constraints de alias
    CONSTRAINT chk_alias_estado CHECK (
        estado IN ('Activo', 'Desactivado')
    ),
    CONSTRAINT chk_alias_soft_delete CHECK (
        (deactivated_at IS NULL AND estado = 'Activo') OR
        (deactivated_at IS NOT NULL AND estado = 'Desactivado')
    ),
    
    -- Unicidad de alias en tenant
    CONSTRAINT uk_alias_texto_tenant UNIQUE (texto_nombre_id, tenant_id) WHERE estado = 'Activo'
);

-- Índices
CREATE INDEX idx_alias_nombre ON uma.alias(nombre_id);
CREATE INDEX idx_alias_texto ON uma.alias(texto_nombre_id);
CREATE INDEX idx_alias_estado ON uma.alias(estado);
CREATE INDEX idx_alias_tenant ON uma.alias(tenant_id);

-- Trigger para soft delete
CREATE OR REPLACE FUNCTION uma.alias_soft_delete()
RETURNS TRIGGER AS $$
BEGIN
    IF NEW.estado = 'Desactivado' AND OLD.estado = 'Activo' THEN
        NEW.deactivated_at = NOW();
    END IF;
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER alias_soft_delete_trigger
    BEFORE UPDATE OF estado ON uma.alias
    FOR EACH ROW
    EXECUTE FUNCTION uma.alias_soft_delete();

-- RLS
ALTER TABLE uma.alias ENABLE ROW LEVEL SECURITY;
CREATE POLICY alias_tenant_isolation ON uma.alias
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT, UPDATE ON uma.alias TO uma_app_role;
REVOKE DELETE ON uma.alias FROM uma_app_role;
```

### 4.4. Tabla Nueva: `uma.historial_nombres` (Append-Only)

```sql
-- Tabla de historial de nombres (append-only)
CREATE TABLE uma.historial_nombres (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    nombre_id UUID NOT NULL REFERENCES uma.nombres(id) ON DELETE CASCADE,
    audit_entry_id UUID NOT NULL REFERENCES uma.audit_entries(id),
    tipo_cambio uma.tipo_cambio_enum NOT NULL,
    nombre_anterior VARCHAR(50),
    nombre_nuevo VARCHAR(50) NOT NULL,
    fecha_cambio TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    actor_did VARCHAR(255) NOT NULL,
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de historial
    CONSTRAINT chk_historial_tipo CHECK (
        tipo_cambio IN ('Registro', 'Cambio', 'AliasAgregado', 'AliasDesactivado', 'PrincipalEstablecido', 'Desactivacion', 'Reactivacion')
    ),
    CONSTRAINT chk_historial_nombre_nuevo CHECK (LENGTH(nombre_nuevo) > 0),
    CONSTRAINT chk_historial_fecha CHECK (fecha_cambio <= NOW()),
    CONSTRAINT chk_historial_actor_did CHECK (actor_did ~ '^did:hayate:')
);

-- Índices
CREATE INDEX idx_historial_nombre ON uma.historial_nombres(nombre_id);
CREATE INDEX idx_historial_tipo ON uma.historial_nombres(tipo_cambio);
CREATE INDEX idx_historial_fecha ON uma.historial_nombres(fecha_cambio DESC);
CREATE INDEX idx_historial_actor ON uma.historial_nombres(actor_did);
CREATE INDEX idx_historial_tenant ON uma.historial_nombres(tenant_id);

-- Triggers para prevenir modificaciones (append-only)
CREATE OR REPLACE FUNCTION uma.prevent_historial_update()
RETURNS TRIGGER AS $$
BEGIN
    RAISE EXCEPTION 'No se permite modificar historial_nombres. Tabla es append-only.';
    RETURN NULL;
END;
$$ language 'plpgsql';

CREATE TRIGGER historial_no_update
    BEFORE UPDATE ON uma.historial_nombres
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_historial_update();

CREATE TRIGGER historial_no_delete
    BEFORE DELETE ON uma.historial_nombres
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_historial_update();

-- RLS
ALTER TABLE uma.historial_nombres ENABLE ROW LEVEL SECURITY;
CREATE POLICY historial_tenant_isolation ON uma.historial_nombres
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants (append-only, acceso restringido por GDPR Art. 5 y 16)
REVOKE UPDATE, DELETE ON uma.historial_nombres FROM PUBLIC;
GRANT INSERT, SELECT ON uma.historial_nombres TO uma_app_role;
GRANT SELECT ON uma.historial_nombres TO uma_audit_role;
```

### 4.5. Tabla Nueva: `uma.solicitudes_cambio`

```sql
-- Tabla de solicitudes de cambio de nombre
CREATE TABLE uma.solicitudes_cambio (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    nombre_id UUID NOT NULL REFERENCES uma.nombres(id) ON DELETE CASCADE,
    justificacion_id UUID NOT NULL REFERENCES uma.justificaciones(id),
    validacion_resultado_id UUID NOT NULL REFERENCES uma.validaciones_resultado(id),
    stud_book_ref_id UUID REFERENCES uma.stud_book_refs(id),
    estado uma.estado_solicitud_enum NOT NULL DEFAULT 'Pendiente',
    nombre_solicitado VARCHAR(50) NOT NULL,
    fecha_solicitud TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    fecha_resolucion TIMESTAMPTZ,
    actor_did VARCHAR(255) NOT NULL,
    tenant_id UUID NOT NULL,
    version INTEGER NOT NULL DEFAULT 1,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de solicitud
    CONSTRAINT chk_solicitudes_estado CHECK (
        estado IN ('Pendiente', 'Aprobado', 'Rechazado', 'PendienteValidacionExterna')
    ),
    CONSTRAINT chk_solicitudes_nombre_solicitado CHECK (LENGTH(nombre_solicitado) > 0),
    CONSTRAINT chk_solicitudes_fecha_solicitud CHECK (fecha_solicitud <= NOW()),
    CONSTRAINT chk_solicitudes_fecha_resolucion CHECK (
        fecha_resolucion IS NULL OR fecha_resolucion >= fecha_solicitud
    ),
    CONSTRAINT chk_solicitudes_estado_aprobado CHECK (
        estado != 'Aprobado' OR fecha_resolucion IS NOT NULL
    ),
    CONSTRAINT chk_solicitudes_estado_rechazado CHECK (
        estado != 'Rechazado' OR fecha_resolucion IS NOT NULL
    ),
    CONSTRAINT chk_solicitudes_actor_did CHECK (actor_did ~ '^did:hayate:')
);

-- Índices
CREATE INDEX idx_solicitudes_nombre ON uma.solicitudes_cambio(nombre_id);
CREATE INDEX idx_solicitudes_estado ON uma.solicitudes_cambio(estado);
CREATE INDEX idx_solicitudes_fecha ON uma.solicitudes_cambio(fecha_solicitud DESC);
CREATE INDEX idx_solicitudes_actor ON uma.solicitudes_cambio(actor_did);
CREATE INDEX idx_solicitudes_tenant ON uma.solicitudes_cambio(tenant_id);

-- Trigger para updated_at
CREATE TRIGGER solicitudes_updated_at
    BEFORE UPDATE ON uma.solicitudes_cambio
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_nombres_updated_at();

-- Trigger para optimistic locking
CREATE TRIGGER solicitudes_optimistic_locking
    BEFORE UPDATE ON uma.solicitudes_cambio
    FOR EACH ROW
    WHEN (OLD.version IS DISTINCT FROM NEW.version)
    EXECUTE FUNCTION uma.validar_optimistic_locking_nombres();

-- Trigger para validar transiciones de estado
CREATE OR REPLACE FUNCTION uma.validar_transicion_estado_solicitud()
RETURNS TRIGGER AS $$
BEGIN
    -- Transiciones válidas según máquina de estados
    IF OLD.estado = 'Pendiente' AND NEW.estado NOT IN ('Aprobado', 'Rechazado', 'PendienteValidacionExterna') THEN
        RAISE EXCEPTION 'Transicion invalida: Pendiente → %', NEW.estado;
    END IF;
    
    IF OLD.estado = 'PendienteValidacionExterna' AND NEW.estado NOT IN ('Aprobado', 'Rechazado') THEN
        RAISE EXCEPTION 'Transicion invalida: PendienteValidacionExterna → %', NEW.estado;
    END IF;
    
    IF OLD.estado IN ('Aprobado', 'Rechazado') THEN
        RAISE EXCEPTION 'No se permite transicion desde estado %', OLD.estado;
    END IF;
    
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER solicitudes_validar_transicion_estado
    BEFORE UPDATE OF estado ON uma.solicitudes_cambio
    FOR EACH ROW
    WHEN (OLD.estado IS DISTINCT FROM NEW.estado)
    EXECUTE FUNCTION uma.validar_transicion_estado_solicitud();

-- RLS
ALTER TABLE uma.solicitudes_cambio ENABLE ROW LEVEL SECURITY;
CREATE POLICY solicitudes_tenant_isolation ON uma.solicitudes_cambio
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT, UPDATE ON uma.solicitudes_cambio TO uma_app_role;
REVOKE DELETE ON uma.solicitudes_cambio FROM uma_app_role;
```

### 4.6. Tabla Nueva: `uma.textos_nombre`

```sql
-- Tabla de textos de nombres
CREATE TABLE uma.textos_nombre (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    texto VARCHAR(50) NOT NULL,
    longitud INTEGER NOT NULL,
    checksum VARCHAR(64) NOT NULL,
    es_oficial BOOLEAN NOT NULL DEFAULT FALSE,
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de texto
    CONSTRAINT chk_textos_longitud CHECK (longitud >= 2 AND longitud <= 50),
    CONSTRAINT chk_textos_checksum CHECK (LENGTH(checksum) = 64),
    CONSTRAINT chk_textos_caracteres CHECK (texto ~ '^[A-Za-z0-9\s-]+$'),
    CONSTRAINT chk_textos_no_numero_puro CHECK (texto !~ '^\d+$'),
    
    -- Unicidad
    CONSTRAINT uk_textos_checksum_tenant UNIQUE (checksum, tenant_id)
);

-- Índices
CREATE INDEX idx_textos_checksum ON uma.textos_nombre(checksum);
CREATE INDEX idx_textos_tenant ON uma.textos_nombre(tenant_id);
CREATE INDEX idx_textos_es_oficial ON uma.textos_nombre(es_oficial) WHERE es_oficial = TRUE;

-- RLS
ALTER TABLE uma.textos_nombre ENABLE ROW LEVEL SECURITY;
CREATE POLICY textos_tenant_isolation ON uma.textos_nombre
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT ON uma.textos_nombre TO uma_app_role;
REVOKE UPDATE, DELETE ON uma.textos_nombre FROM uma_app_role;
```

### 4.7. Tabla Nueva: `uma.justificaciones` (Cifrado Automático)

```sql
-- Tabla de justificaciones con cifrado automatico
CREATE TABLE uma.justificaciones (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    texto_cifrado JSONB NOT NULL,
    longitud INTEGER NOT NULL,
    checksum VARCHAR(64) NOT NULL,
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de justificacion
    CONSTRAINT chk_justificaciones_longitud CHECK (longitud >= 50 AND longitud <= 1000),
    CONSTRAINT chk_justificaciones_checksum CHECK (LENGTH(checksum) = 64),
    CONSTRAINT chk_justificaciones_texto_cifrado CHECK (
        texto_cifrado ? 'encrypted' AND (texto_cifrado->>'encrypted')::BOOLEAN = TRUE
    )
);

-- Índices
CREATE INDEX idx_justificaciones_tenant ON uma.justificaciones(tenant_id);

-- Trigger para cifrado automatico de datos
CREATE OR REPLACE FUNCTION uma.cifrar_justificacion()
RETURNS TRIGGER AS $$
BEGIN
    -- Cifrar datos con AES-256-GCM
    NEW.texto_cifrado = jsonb_build_object(
        'encrypted', TRUE,
        'algorithm', 'AES-256-GCM',
        'data', pgp_sym_encrypt(NEW.texto_cifrado->>'data', current_setting('app.justificacion_encryption_key')),
        'iv', encode(gen_random_bytes(12), 'hex'),
        'timestamp', NOW()
    );
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER justificaciones_cifrar
    BEFORE INSERT OR UPDATE OF texto_cifrado ON uma.justificaciones
    FOR EACH ROW
    EXECUTE FUNCTION uma.cifrar_justificacion();

-- RLS
ALTER TABLE uma.justificaciones ENABLE ROW LEVEL SECURITY;
CREATE POLICY justificaciones_tenant_isolation ON uma.justificaciones
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants (acceso restringido por GDPR Art. 5 y 16)
REVOKE UPDATE, DELETE ON uma.justificaciones FROM PUBLIC;
GRANT INSERT, SELECT ON uma.justificaciones TO uma_app_role;
GRANT SELECT ON uma.justificaciones TO uma_dpo_role;
```

### 4.8. Tabla Nueva: `uma.prefijos_criadero`

```sql
-- Tabla de prefijos de criadero
CREATE TABLE uma.prefijos_criadero (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    prefijo VARCHAR(10) NOT NULL,
    criadero_nombre VARCHAR(100) NOT NULL,
    criadero_id UUID NOT NULL,
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de prefijo
    CONSTRAINT chk_prefijos_longitud CHECK (LENGTH(prefijo) >= 1 AND LENGTH(prefijo) <= 10),
    CONSTRAINT chk_prefijos_caracteres CHECK (prefijo ~ '^[A-Z]+$'),
    
    -- Unicidad
    CONSTRAINT uk_prefijos_tenant UNIQUE (prefijo, tenant_id)
);

-- Índices
CREATE INDEX idx_prefijos_tenant ON uma.prefijos_criadero(tenant_id);
CREATE INDEX idx_prefijos_criadero ON uma.prefijos_criadero(criadero_id);

-- Trigger para updated_at
CREATE TRIGGER prefijos_updated_at
    BEFORE UPDATE ON uma.prefijos_criadero
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_nombres_updated_at();

-- RLS
ALTER TABLE uma.prefijos_criadero ENABLE ROW LEVEL SECURITY;
CREATE POLICY prefijos_tenant_isolation ON uma.prefijos_criadero
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT, UPDATE ON uma.prefijos_criadero TO uma_app_role;
REVOKE DELETE ON uma.prefijos_criadero FROM uma_app_role;
```

### 4.9. Tabla Nueva: `uma.validaciones_resultado`

```sql
-- Tabla de resultados de validacion
CREATE TABLE uma.validaciones_resultado (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    resultado uma.resultado_validacion_enum NOT NULL,
    tipo_validacion uma.tipo_validacion_enum NOT NULL,
    fuente_validacion uma.fuente_validacion_enum NOT NULL,
    detalles JSONB NOT NULL,
    fecha_validacion TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de validacion
    CONSTRAINT chk_validaciones_resultado CHECK (
        resultado IN ('Valido', 'Invalido', 'Pendiente')
    ),
    CONSTRAINT chk_validaciones_tipo CHECK (
        tipo_validacion IN ('Formato', 'ListaNegra', 'UnicidadLocal', 'UnicidadGlobal', 'Prefijo', 'Justificacion')
    ),
    CONSTRAINT chk_validaciones_fuente CHECK (
        fuente_validacion IN ('Local', 'StudBook', 'WAHO')
    ),
    CONSTRAINT chk_validaciones_fecha CHECK (fecha_validacion <= NOW()),
    CONSTRAINT chk_validaciones_detalles CHECK (jsonb_typeof(detalles) = 'object')
);

-- Índices
CREATE INDEX idx_validaciones_resultado ON uma.validaciones_resultado(resultado);
CREATE INDEX idx_validaciones_tipo ON uma.validaciones_resultado(tipo_validacion);
CREATE INDEX idx_validaciones_fuente ON uma.validaciones_resultado(fuente_validacion);
CREATE INDEX idx_validaciones_fecha ON uma.validaciones_resultado(fecha_validacion DESC);
CREATE INDEX idx_validaciones_tenant ON uma.validaciones_resultado(tenant_id);
CREATE INDEX idx_validaciones_detalles ON uma.validaciones_resultado USING GIN (detalles);

-- RLS
ALTER TABLE uma.validaciones_resultado ENABLE ROW LEVEL SECURITY;
CREATE POLICY validaciones_tenant_isolation ON uma.validaciones_resultado
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT ON uma.validaciones_resultado TO uma_app_role;
REVOKE UPDATE, DELETE ON uma.validaciones_resultado FROM uma_app_role;
```

### 4.10. Tabla Nueva: `uma.lista_negra`

```sql
-- Tabla de lista negra de palabras
CREATE TABLE uma.lista_negra (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    palabra VARCHAR(50) NOT NULL,
    categoria VARCHAR(50) NOT NULL,
    activa BOOLEAN NOT NULL DEFAULT TRUE,
    fecha_actualizacion TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de lista negra
    CONSTRAINT chk_lista_negra_palabra CHECK (LENGTH(palabra) > 0),
    CONSTRAINT chk_lista_negra_categoria CHECK (LENGTH(categoria) > 0),
    CONSTRAINT chk_lista_negra_fecha CHECK (fecha_actualizacion <= NOW()),
    
    -- Unicidad
    CONSTRAINT uk_lista_negra_palabra_tenant UNIQUE (palabra, tenant_id)
);

-- Índices
CREATE INDEX idx_lista_negra_categoria ON uma.lista_negra(categoria);
CREATE INDEX idx_lista_negra_activa ON uma.lista_negra(activa) WHERE activa = TRUE;
CREATE INDEX idx_lista_negra_tenant ON uma.lista_negra(tenant_id);
CREATE INDEX idx_lista_negra_palabra ON uma.lista_negra USING GIN (palabra gin_trgm_ops);

-- Trigger para updated_at
CREATE TRIGGER lista_negra_updated_at
    BEFORE UPDATE ON uma.lista_negra
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_nombres_updated_at();

-- RLS
ALTER TABLE uma.lista_negra ENABLE ROW LEVEL SECURITY;
CREATE POLICY lista_negra_tenant_isolation ON uma.lista_negra
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT, UPDATE ON uma.lista_negra TO uma_app_role;
REVOKE DELETE ON uma.lista_negra FROM uma_app_role;
```

### 4.11. Tabla Nueva: `uma.reglas_nomenclatura`

```sql
-- Tabla de reglas de nomenclatura por Stud Book
CREATE TABLE uma.reglas_nomenclatura (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    stud_book VARCHAR(50) NOT NULL,
    longitud_minima INTEGER NOT NULL DEFAULT 2,
    longitud_maxima INTEGER NOT NULL DEFAULT 50,
    caracteres_permitidos VARCHAR(100) NOT NULL DEFAULT 'A-Za-z0-9 -',
    palabras_reservadas JSONB NOT NULL DEFAULT '[]'::jsonb,
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de reglas
    CONSTRAINT chk_reglas_stud_book CHECK (LENGTH(stud_book) > 0),
    CONSTRAINT chk_reglas_longitud_min CHECK (longitud_minima >= 1),
    CONSTRAINT chk_reglas_longitud_max CHECK (longitud_maxima >= longitud_minima),
    
    -- Unicidad
    CONSTRAINT uk_reglas_stud_book_tenant UNIQUE (stud_book, tenant_id)
);

-- Índices
CREATE INDEX idx_reglas_stud_book ON uma.reglas_nomenclatura(stud_book);
CREATE INDEX idx_reglas_tenant ON uma.reglas_nomenclatura(tenant_id);
CREATE INDEX idx_reglas_palabras ON uma.reglas_nomenclatura USING GIN (palabras_reservadas);

-- Trigger para updated_at
CREATE TRIGGER reglas_updated_at
    BEFORE UPDATE ON uma.reglas_nomenclatura
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_nombres_updated_at();

-- RLS
ALTER TABLE uma.reglas_nomenclatura ENABLE ROW LEVEL SECURITY;
CREATE POLICY reglas_tenant_isolation ON uma.reglas_nomenclatura
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT, UPDATE ON uma.reglas_nomenclatura TO uma_app_role;
REVOKE DELETE ON uma.reglas_nomenclatura FROM uma_app_role;

-- Insertar reglas iniciales de WAHO
INSERT INTO uma.reglas_nomenclatura (stud_book, longitud_minima, longitud_maxima, caracteres_permitidos, palabras_reservadas, tenant_id) VALUES
    ('WAHO', 2, 50, 'A-Za-z0-9 -', '["SOLD", "TEST", "UNKNOWN", "RESERVED"]'::jsonb, '00000000-0000-0000-0000-000000000000'),
    ('JockeyClub', 2, 18, 'A-Za-z0-9 -', '["SOLD", "TEST", "UNKNOWN"]'::jsonb, '00000000-0000-0000-0000-000000000000');
```

### 4.12. Tabla Nueva: `uma.stud_book_refs`

```sql
-- Tabla de referencias a Stud Books
CREATE TABLE uma.stud_book_refs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    stud_book_id VARCHAR(100) NOT NULL,
    referencia_externa VARCHAR(255) NOT NULL,
    estado_sincronizacion VARCHAR(50) NOT NULL DEFAULT 'Pendiente',
    fecha_sincronizacion TIMESTAMPTZ,
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de stud book ref
    CONSTRAINT chk_stud_book_id CHECK (LENGTH(stud_book_id) > 0),
    CONSTRAINT chk_stud_book_ref CHECK (LENGTH(referencia_externa) > 0),
    CONSTRAINT chk_stud_book_estado CHECK (
        estado_sincronizacion IN ('Sincronizado', 'Pendiente', 'Fallido', 'PendienteValidacion')
    ),
    CONSTRAINT chk_stud_book_fecha CHECK (
        fecha_sincronizacion IS NULL OR fecha_sincronizacion <= NOW()
    )
);

-- Índices
CREATE INDEX idx_stud_book_refs_stud_book ON uma.stud_book_refs(stud_book_id);
CREATE INDEX idx_stud_book_refs_estado ON uma.stud_book_refs(estado_sincronizacion);
CREATE INDEX idx_stud_book_refs_tenant ON uma.stud_book_refs(tenant_id);

-- Trigger para updated_at
CREATE TRIGGER stud_book_refs_updated_at
    BEFORE UPDATE ON uma.stud_book_refs
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_nombres_updated_at();

-- RLS
ALTER TABLE uma.stud_book_refs ENABLE ROW LEVEL SECURITY;
CREATE POLICY stud_book_refs_tenant_isolation ON uma.stud_book_refs
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT, UPDATE ON uma.stud_book_refs TO uma_app_role;
REVOKE DELETE ON uma.stud_book_refs FROM uma_app_role;
```

### 4.13. Tabla Append-Only: `uma.audit_entries`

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
            'NombreRegistrado',
            'AliasRegistrado',
            'SolicitudCambioCreada',
            'SolicitudAprobada',
            'SolicitudRechazada',
            'NombrePrincipalCambiado',
            'AliasDesactivado',
            'NombreDesactivado',
            'NombreReactivado',
            'ReconciliacionCompletada'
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
    EXECUTE FUNCTION uma.prevent_historial_update();

CREATE TRIGGER audit_entries_no_delete
    BEFORE DELETE ON uma.audit_entries
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_historial_update();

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

### 4.14. Vistas con Data Masking para Perfiles Públicos

```sql
-- Vista publica de nombres (sin datos sensibles)
CREATE VIEW uma.nombres_public_profile AS
SELECT 
    n.id,
    n.equino_id,
    n.tipo_nombre,
    n.estado,
    n.es_principal,
    n.created_at,
    t.texto AS nombre_texto,
    t.longitud,
    t.es_oficial,
    p.prefijo,
    p.criadero_nombre,
    (SELECT COUNT(*) FROM uma.alias a WHERE a.nombre_id = n.id AND a.estado = 'Activo') AS total_alias,
    (SELECT COUNT(*) FROM uma.historial_nombres h WHERE h.nombre_id = n.id) AS total_cambios
FROM uma.nombres n
LEFT JOIN uma.textos_nombre t ON n.texto_nombre_id = t.id
LEFT JOIN uma.prefijos_criadero p ON n.prefijo_criadero_id = p.id
WHERE n.deactivated_at IS NULL
  AND n.estado = 'Activo';

-- Vista de auditoria para nombres (con todos los detalles)
CREATE VIEW uma.nombres_audit_view AS
SELECT 
    n.*,
    (SELECT COUNT(*) FROM uma.alias a WHERE a.nombre_id = n.id) AS total_alias,
    (SELECT COUNT(*) FROM uma.historial_nombres h WHERE h.nombre_id = n.id) AS total_cambios,
    (SELECT COUNT(*) FROM uma.solicitudes_cambio s WHERE s.nombre_id = n.id) AS total_solicitudes,
    (SELECT COUNT(*) FROM uma.audit_entries ae WHERE ae.recurso = n.id::TEXT) AS total_audit_entries
FROM uma.nombres n;

-- Vista de nombres vigentes
CREATE VIEW uma.nombres_vigentes AS
SELECT 
    n.*,
    CASE 
        WHEN n.es_principal = TRUE THEN 'Principal'
        WHEN n.tipo_nombre = 'Alias' THEN 'Alias'
        ELSE 'Secundario'
    END AS rol_nombre
FROM uma.nombres n
WHERE n.deactivated_at IS NULL;

-- Vista de audit trail completo
CREATE VIEW uma.audit_trail_completo AS
SELECT 
    a.*,
    CASE 
        WHEN a.accion LIKE '%Nombre%' THEN 'nombres'
        WHEN a.accion LIKE '%Alias%' THEN 'alias'
        WHEN a.accion LIKE '%Solicitud%' THEN 'solicitudes_cambio'
        WHEN a.accion LIKE '%Historial%' THEN 'historial_nombres'
        WHEN a.accion LIKE '%Reconciliacion%' THEN 'reconciliation'
        ELSE 'otros'
    END AS tipo_recurso
FROM uma.audit_entries a;

-- Vista de justificaciones con masking (sin datos cifrados)
CREATE VIEW uma.justificaciones_public AS
SELECT 
    j.id,
    j.longitud,
    j.checksum,
    -- No exponer texto_cifrado
    TRUE AS tiene_datos_cifrados
FROM uma.justificaciones j;

-- Grants
GRANT SELECT ON uma.nombres_public_profile TO PUBLIC;
GRANT SELECT ON uma.nombres_audit_view TO uma_audit_role;
GRANT SELECT ON uma.nombres_vigentes TO PUBLIC;
GRANT SELECT ON uma.audit_trail_completo TO uma_audit_role;
GRANT SELECT ON uma.justificaciones_public TO PUBLIC;

REVOKE ALL ON uma.nombres FROM PUBLIC;
REVOKE ALL ON uma.alias FROM PUBLIC;
REVOKE ALL ON uma.historial_nombres FROM PUBLIC;
REVOKE ALL ON uma.solicitudes_cambio FROM PUBLIC;
REVOKE ALL ON uma.textos_nombre FROM PUBLIC;
REVOKE ALL ON uma.justificaciones FROM PUBLIC;
REVOKE ALL ON uma.prefijos_criadero FROM PUBLIC;
REVOKE ALL ON uma.validaciones_resultado FROM PUBLIC;
REVOKE ALL ON uma.lista_negra FROM PUBLIC;
REVOKE ALL ON uma.reglas_nomenclatura FROM PUBLIC;
REVOKE ALL ON uma.stud_book_refs FROM PUBLIC;
REVOKE ALL ON uma.audit_entries FROM PUBLIC;
```

---

## 5. Modelo de Datos para APIs (JSON Schemas)

### 5.1. Request Schema: `RegistrarNombreRequest`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "RegistrarNombreRequest",
  "type": "object",
  "required": ["texto", "tipo", "equino_id"],
  "properties": {
    "texto": {
      "type": "string",
      "minLength": 2,
      "maxLength": 50,
      "pattern": "^[A-Za-z0-9\\s-]+$",
      "description": "Texto del nombre (2-50 caracteres, solo letras, numeros, espacios y guiones)"
    },
    "tipo": {
      "type": "string",
      "enum": ["Oficial", "Alias", "Apodo"],
      "description": "Tipo de nombre"
    },
    "equino_id": {
      "type": "string",
      "format": "uuid",
      "description": "ID del equino asociado"
    },
    "prefijo_criadero": {
      "type": "string",
      "minLength": 1,
      "maxLength": 10,
      "description": "Prefijo de criadero (opcional)"
    },
    "anio_nacimiento": {
      "type": "integer",
      "minimum": 1950,
      "maximum": 2100,
      "description": "Anio de nacimiento del equino"
    }
  },
  "additionalProperties": false
}
```

### 5.2. Request Schema: `SolicitarCambioRequest`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "SolicitarCambioRequest",
  "type": "object",
  "required": ["nombre_id", "nuevo_texto", "justificacion", "mfa_code"],
  "properties": {
    "nombre_id": {
      "type": "string",
      "format": "uuid",
      "description": "ID del nombre a cambiar"
    },
    "nuevo_texto": {
      "type": "string",
      "minLength": 2,
      "maxLength": 50,
      "pattern": "^[A-Za-z0-9\\s-]+$",
      "description": "Nuevo texto del nombre"
    },
    "justificacion": {
      "type": "string",
      "minLength": 50,
      "maxLength": 1000,
      "description": "Justificacion del cambio (50-1000 caracteres)"
    },
    "mfa_code": {
      "type": "string",
      "pattern": "^[0-9]{6}$",
      "description": "Codigo MFA de 6 digitos"
    },
    "anio_nacimiento": {
      "type": "integer",
      "minimum": 1950,
      "maximum": 2100,
      "description": "Anio de nacimiento del equino"
    }
  },
  "additionalProperties": false
}
```

### 5.3. Request Schema: `AgregarAliasRequest`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "AgregarAliasRequest",
  "type": "object",
  "required": ["nombre_id", "texto"],
  "properties": {
    "nombre_id": {
      "type": "string",
      "format": "uuid",
      "description": "ID del nombre al que se agrega el alias"
    },
    "texto": {
      "type": "string",
      "minLength": 2,
      "maxLength": 50,
      "pattern": "^[A-Za-z0-9\\s-]+$",
      "description": "Texto del alias"
    }
  },
  "additionalProperties": false
}
```

### 5.4. Response Schema: `NombreResponse`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "NombreResponse",
  "type": "object",
  "required": ["id", "equino_id", "texto", "tipo", "estado", "es_principal"],
  "properties": {
    "id": {
      "type": "string",
      "format": "uuid"
    },
    "equino_id": {
      "type": "string",
      "format": "uuid"
    },
    "texto": {
      "type": "object",
      "required": ["texto", "longitud", "checksum"],
      "properties": {
        "texto": { "type": "string" },
        "longitud": { "type": "integer" },
        "checksum": { "type": "string" }
      }
    },
    "prefijo": {
      "type": "object",
      "properties": {
        "prefijo": { "type": "string" },
        "criadero_nombre": { "type": "string" }
      }
    },
    "tipo": {
      "type": "string",
      "enum": ["Oficial", "Alias", "Apodo"]
    },
    "estado": {
      "type": "string",
      "enum": ["Activo", "Desactivado", "PendienteValidacion"]
    },
    "es_principal": {
      "type": "boolean"
    },
    "alias": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "id": { "type": "string", "format": "uuid" },
          "texto": { "type": "string" },
          "estado": { "type": "string" }
        }
      }
    },
    "audit_trail_ref": {
      "type": "string"
    },
    "warning": {
      "type": "string",
      "description": "Advertencia opcional (ej: 'Validacion Stud Book pendiente')"
    }
  },
  "additionalProperties": false
}
```

### 5.5. Response Schema: `HistorialResponse`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "HistorialResponse",
  "type": "object",
  "required": ["nombre_id", "historial", "total"],
  "properties": {
    "nombre_id": {
      "type": "string",
      "format": "uuid"
    },
    "historial": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["id", "tipo_cambio", "nombre_nuevo", "fecha_cambio", "actor_did"],
        "properties": {
          "id": { "type": "string", "format": "uuid" },
          "tipo_cambio": { "type": "string" },
          "nombre_anterior": { "type": ["string", "null"] },
          "nombre_nuevo": { "type": "string" },
          "fecha_cambio": { "type": "string", "format": "date-time" },
          "actor_did": { "type": "string", "pattern": "^did:hayate:" },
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
    }
  },
  "additionalProperties": false
}
```

### 5.6. Response Schema: `SolicitudResponse`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "SolicitudResponse",
  "type": "object",
  "required": ["id", "nombre_id", "estado", "nombre_solicitado", "fecha_solicitud"],
  "properties": {
    "id": {
      "type": "string",
      "format": "uuid"
    },
    "nombre_id": {
      "type": "string",
      "format": "uuid"
    },
    "estado": {
      "type": "string",
      "enum": ["Pendiente", "Aprobado", "Rechazado", "PendienteValidacionExterna"]
    },
    "nombre_solicitado": {
      "type": "string"
    },
    "fecha_solicitud": {
      "type": "string",
      "format": "date-time"
    },
    "fecha_resolucion": {
      "type": ["string", "null"],
      "format": "date-time"
    },
    "stud_book_ref": {
      "type": "object",
      "properties": {
        "stud_book_id": { "type": "string" },
        "referencia_externa": { "type": "string" },
        "estado_sincronizacion": { "type": "string" }
      }
    },
    "audit_trail_ref": {
      "type": "string"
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

### 6.1. Schema: `NombreRegistrado`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "NombreRegistrado",
  "type": "object",
  "required": ["specversion", "type", "source", "id", "time", "datacontenttype", "data"],
  "properties": {
    "specversion": { "type": "string", "const": "1.0" },
    "type": { "type": "string", "const": "com.hayate.uma.nombre.registrado" },
    "source": { "type": "string", "format": "uri-reference" },
    "id": { "type": "string", "format": "uuid" },
    "time": { "type": "string", "format": "date-time" },
    "datacontenttype": { "type": "string", "const": "application/json" },
    "tenantid": { "type": "string", "format": "uuid" },
    "actorid": { "type": "string", "pattern": "^did:hayate:" },
    "data": {
      "type": "object",
      "required": ["nombre_id", "equino_id", "texto", "timestamp"],
      "properties": {
        "nombre_id": { "type": "string", "format": "uuid" },
        "equino_id": { "type": "string", "format": "uuid" },
        "texto": {
          "type": "object",
          "properties": {
            "texto": { "type": "string" },
            "longitud": { "type": "integer" },
            "checksum": { "type": "string" }
          }
        },
        "timestamp": { "type": "string", "format": "date-time" }
      }
    }
  }
}
```

### 6.2. Schema: `SolicitudCambioCreada`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "SolicitudCambioCreada",
  "type": "object",
  "required": ["specversion", "type", "source", "id", "time", "datacontenttype", "data"],
  "properties": {
    "specversion": { "type": "string", "const": "1.0" },
    "type": { "type": "string", "const": "com.hayate.uma.solicitud.cambio.creada" },
    "source": { "type": "string", "format": "uri-reference" },
    "id": { "type": "string", "format": "uuid" },
    "time": { "type": "string", "format": "date-time" },
    "datacontenttype": { "type": "string", "const": "application/json" },
    "data": {
      "type": "object",
      "required": ["solicitud_id", "nombre_id", "nombre_solicitado", "timestamp"],
      "properties": {
        "solicitud_id": { "type": "string", "format": "uuid" },
        "nombre_id": { "type": "string", "format": "uuid" },
        "nombre_solicitado": { "type": "string" },
        "timestamp": { "type": "string", "format": "date-time" }
      }
    }
  }
}
```

### 6.3. Schema: `SolicitudAprobada`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "SolicitudAprobada",
  "type": "object",
  "required": ["specversion", "type", "source", "id", "time", "datacontenttype", "data"],
  "properties": {
    "specversion": { "type": "string", "const": "1.0" },
    "type": { "type": "string", "const": "com.hayate.uma.solicitud.aprobada" },
    "source": { "type": "string", "format": "uri-reference" },
    "id": { "type": "string", "format": "uuid" },
    "time": { "type": "string", "format": "date-time" },
    "datacontenttype": { "type": "string", "const": "application/json" },
    "data": {
      "type": "object",
      "required": ["solicitud_id", "nombre_id", "nombre_nuevo", "timestamp"],
      "properties": {
        "solicitud_id": { "type": "string", "format": "uuid" },
        "nombre_id": { "type": "string", "format": "uuid" },
        "nombre_nuevo": { "type": "string" },
        "timestamp": { "type": "string", "format": "date-time" }
      }
    }
  }
}
```

### 6.4. Schema: `SolicitudRechazada`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "SolicitudRechazada",
  "type": "object",
  "required": ["specversion", "type", "source", "id", "time", "datacontenttype", "data"],
  "properties": {
    "specversion": { "type": "string", "const": "1.0" },
    "type": { "type": "string", "const": "com.hayate.uma.solicitud.rechazada" },
    "source": { "type": "string", "format": "uri-reference" },
    "id": { "type": "string", "format": "uuid" },
    "time": { "type": "string", "format": "date-time" },
    "datacontenttype": { "type": "string", "const": "application/json" },
    "data": {
      "type": "object",
      "required": ["solicitud_id", "nombre_id", "motivo", "timestamp"],
      "properties": {
        "solicitud_id": { "type": "string", "format": "uuid" },
        "nombre_id": { "type": "string", "format": "uuid" },
        "motivo": { "type": "string" },
        "timestamp": { "type": "string", "format": "date-time" }
      }
    }
  }
}
```

### 6.5. Schema: `AliasRegistrado`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "AliasRegistrado",
  "type": "object",
  "required": ["specversion", "type", "source", "id", "time", "datacontenttype", "data"],
  "properties": {
    "specversion": { "type": "string", "const": "1.0" },
    "type": { "type": "string", "const": "com.hayate.uma.alias.registrado" },
    "source": { "type": "string", "format": "uri-reference" },
    "id": { "type": "string", "format": "uuid" },
    "time": { "type": "string", "format": "date-time" },
    "datacontenttype": { "type": "string", "const": "application/json" },
    "data": {
      "type": "object",
      "required": ["alias_id", "nombre_id", "texto", "timestamp"],
      "properties": {
        "alias_id": { "type": "string", "format": "uuid" },
        "nombre_id": { "type": "string", "format": "uuid" },
        "texto": {
          "type": "object",
          "properties": {
            "texto": { "type": "string" },
            "longitud": { "type": "integer" },
            "checksum": { "type": "string" }
          }
        },
        "timestamp": { "type": "string", "format": "date-time" }
      }
    }
  }
}
```

### 6.6. Schema: `NombrePrincipalCambiado`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "NombrePrincipalCambiado",
  "type": "object",
  "required": ["specversion", "type", "source", "id", "time", "datacontenttype", "data"],
  "properties": {
    "specversion": { "type": "string", "const": "1.0" },
    "type": { "type": "string", "const": "com.hayate.uma.nombre.principal.cambiado" },
    "source": { "type": "string", "format": "uri-reference" },
    "id": { "type": "string", "format": "uuid" },
    "time": { "type": "string", "format": "date-time" },
    "datacontenttype": { "type": "string", "const": "application/json" },
    "data": {
      "type": "object",
      "required": ["nombre_id", "equino_id", "timestamp"],
      "properties": {
        "nombre_id": { "type": "string", "format": "uuid" },
        "equino_id": { "type": "string", "format": "uuid" },
        "timestamp": { "type": "string", "format": "date-time" }
      }
    }
  }
}
```

### 6.7. Schema: `AliasDesactivado`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "AliasDesactivado",
  "type": "object",
  "required": ["specversion", "type", "source", "id", "time", "datacontenttype", "data"],
  "properties": {
    "specversion": { "type": "string", "const": "1.0" },
    "type": { "type": "string", "const": "com.hayate.uma.alias.desactivado" },
    "source": { "type": "string", "format": "uri-reference" },
    "id": { "type": "string", "format": "uuid" },
    "time": { "type": "string", "format": "date-time" },
    "datacontenttype": { "type": "string", "const": "application/json" },
    "data": {
      "type": "object",
      "required": ["alias_id", "nombre_id", "timestamp"],
      "properties": {
        "alias_id": { "type": "string", "format": "uuid" },
        "nombre_id": { "type": "string", "format": "uuid" },
        "timestamp": { "type": "string", "format": "date-time" }
      }
    }
  }
}
```

### 6.8. Schema: `NombreDesactivado`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "NombreDesactivado",
  "type": "object",
  "required": ["specversion", "type", "source", "id", "time", "datacontenttype", "data"],
  "properties": {
    "specversion": { "type": "string", "const": "1.0" },
    "type": { "type": "string", "const": "com.hayate.uma.nombre.desactivado" },
    "source": { "type": "string", "format": "uri-reference" },
    "id": { "type": "string", "format": "uuid" },
    "time": { "type": "string", "format": "date-time" },
    "datacontenttype": { "type": "string", "const": "application/json" },
    "data": {
      "type": "object",
      "required": ["nombre_id", "equino_id", "timestamp"],
      "properties": {
        "nombre_id": { "type": "string", "format": "uuid" },
        "equino_id": { "type": "string", "format": "uuid" },
        "timestamp": { "type": "string", "format": "date-time" }
      }
    }
  }
}
```

### 6.9. Schema: `NombreReactivado`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "NombreReactivado",
  "type": "object",
  "required": ["specversion", "type", "source", "id", "time", "datacontenttype", "data"],
  "properties": {
    "specversion": { "type": "string", "const": "1.0" },
    "type": { "type": "string", "const": "com.hayate.uma.nombre.reactivado" },
    "source": { "type": "string", "format": "uri-reference" },
    "id": { "type": "string", "format": "uuid" },
    "time": { "type": "string", "format": "date-time" },
    "datacontenttype": { "type": "string", "const": "application/json" },
    "data": {
      "type": "object",
      "required": ["nombre_id", "equino_id", "timestamp"],
      "properties": {
        "nombre_id": { "type": "string", "format": "uuid" },
        "equino_id": { "type": "string", "format": "uuid" },
        "timestamp": { "type": "string", "format": "date-time" }
      }
    }
  }
}
```

### 6.10. Schema: `ReconciliacionCompletada`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "ReconciliacionCompletada",
  "type": "object",
  "required": ["specversion", "type", "source", "id", "time", "datacontenttype", "data"],
  "properties": {
    "specversion": { "type": "string", "const": "1.0" },
    "type": { "type": "string", "const": "com.hayate.uma.reconciliacion.completada" },
    "source": { "type": "string", "format": "uri-reference" },
    "id": { "type": "string", "format": "uuid" },
    "time": { "type": "string", "format": "date-time" },
    "datacontenttype": { "type": "string", "const": "application/json" },
    "data": {
      "type": "object",
      "required": ["reconciliacion_id", "total_nombres", "inconsistencias_detectadas", "inconsistencias_resueltas", "timestamp"],
      "properties": {
        "reconciliacion_id": { "type": "string", "format": "uuid" },
        "total_nombres": { "type": "integer" },
        "inconsistencias_detectadas": { "type": "integer" },
        "inconsistencias_resueltas": { "type": "integer" },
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
| `nombre:{id}` | String (JSON) | 300s | Cache de nombre completo | `nombre:550e8400-...` |
| `nombre:texto:{checksum}` | String (UUID) | 3600s | Cache de texto por checksum | `nombre:texto:abc123...` |
| `nombre:estado:{id}` | String (JSON) | 3600s | Cache de estado | `nombre:estado:550e8400-...` |
| `nombre:historial:{id}` | String (JSON) | 3600s | Cache de historial | `nombre:historial:550e8400-...` |
| `alias:{id}` | String (JSON) | 300s | Cache de alias | `alias:550e8400-...` |
| `alias:nombre:{nombre_id}` | Set | 3600s | Cache de alias por nombre | `alias:nombre:550e8400-...` |
| `circuit_breaker:{servicio}` | String (JSON) | 60s | Estado de circuit breaker | `circuit_breaker:StudBook` |
| `lock:nombre:{id}` | String | 30s | Lock distribuido para nombre | `lock:nombre:550e8400-...` |
| `lock:solicitud:{id}` | String | 30s | Lock distribuido para solicitud | `lock:solicitud:550e8400-...` |
| `lock:alias:{id}` | String | 30s | Lock distribuido para alias | `lock:alias:550e8400-...` |
| `rate_limit:{tenant}:nombres` | String (Integer) | 60s | Rate limiting counter | `rate_limit:tenant-123:nombres` |
| `lista_negra:{tenant}` | Set | 3600s | Cache de lista negra | `lista_negra:tenant-123` |
| `reglas_nomenclatura:{stud_book}` | String (JSON) | 86400s | Cache de reglas | `reglas_nomenclatura:WAHO` |
| `solicitudes_pendientes:{tenant}` | Set | 3600s | Cache de solicitudes pendientes | `solicitudes_pendientes:tenant-123` |
| `solicitudes_pendientes_validacion_externa` | Set | 3600s | Cache de solicitudes pendientes validacion externa | `solicitudes_pendientes_validacion_externa` |
| `checkpoint_sincronizacion:{solicitud_id}` | String (JSON) | 3600s | Cache de checkpoint de sincronizacion | `checkpoint_sincronizacion:550e8400-...` |
| `stud_book_disponibilidad:{checksum}:{anio}` | String (JSON) | 86400s | Cache de disponibilidad en Stud Book | `stud_book_disponibilidad:abc123...:2020` |

### 7.2. Ejemplo de Estructura JSON en Cache

```json
{
  "key": "nombre:550e8400-e29b-41d4-a716-446655440000",
  "value": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "equino_id": "660e8400-e29b-41d4-a716-446655440001",
    "texto_nombre_id": "770e8400-e29b-41d4-a716-446655440002",
    "prefijo_criadero_id": null,
    "validacion_resultado_id": "880e8400-e29b-41d4-a716-446655440003",
    "tipo_nombre": "Oficial",
    "estado": "Activo",
    "es_principal": true,
    "tenant_id": "tenant-123-uuid",
    "version": 5,
    "deactivated_at": null,
    "created_at": "2026-12-27T10:00:00Z",
    "updated_at": "2026-12-27T10:30:00Z"
  },
  "ttl": 300
}
```

### 7.3. Estrategia de Invalidación de Cache

| Evento | Keys a Invalidar | Trigger |
|--------|------------------|---------|
| **Nombre creado** | `nombre:{id}`, `nombre:texto:{checksum}`, `nombre:estado:{id}`, `nombre:historial:{id}` | POST /v1/nombres |
| **Nombre actualizado** | `nombre:{id}`, `nombre:estado:{id}`, `nombre:historial:{id}` | PATCH /v1/nombres/{id} |
| **Alias creado** | `alias:{id}`, `alias:nombre:{nombre_id}` | POST /v1/alias |
| **Alias desactivado** | `alias:{id}`, `alias:nombre:{nombre_id}` | DELETE /v1/alias/{id} |
| **Solicitud creada** | `solicitudes_pendientes:{tenant}`, `solicitudes_pendientes_validacion_externa` | POST /v1/solicitudes |
| **Solicitud aprobada/rechazada** | `solicitudes_pendientes:{tenant}`, `nombre:{id}` | PATCH /v1/solicitudes/{id} |
| **Lista negra actualizada** | `lista_negra:{tenant}` | POST /v1/lista-negra |
| **Circuit breaker activado** | `circuit_breaker:{servicio}` | Automático por fallos |
| **Nombre desactivado** | `nombre:{id}`, `nombre:estado:{id}` | DELETE /v1/nombres/{id} |
| **Nombre reactivado** | `nombre:{id}`, `nombre:estado:{id}` | PATCH /v1/nombres/{id}/reactivar |
| **Checkpoint guardado** | `checkpoint_sincronizacion:{solicitud_id}` | Automático |
| **Disponibilidad Stud Book cacheada** | `stud_book_disponibilidad:{checksum}:{anio}` | Automático |

### 7.4. Circuit Breaker State en Redis

```json
{
  "key": "circuit_breaker:StudBook",
  "value": {
    "state": "OPEN",
    "failure_count": 7,
    "last_failure": "2026-12-27T14:30:00Z",
    "opened_at": "2026-12-27T14:30:05Z",
    "threshold": 5,
    "timeout_ms": 30000,
    "reset_timeout_ms": 60000,
    "fallback_activated": true,
    "fallback_type": "ValidacionLocal"
  },
  "ttl": 60
}
```

---

## 8. Modelo de Datos para Storage (S3 WORM)

### 8.1. Estructura de Buckets y Objetos

**Bucket Principal:** `hayate-worm-uma-nombres`

**Estructura de Keys:**

```
s3://hayate-worm-uma-nombres/
├── {tenant_id}/
│   └── nombres/
│       └── {nombre_id}/
│           ├── texto/
│           │   └── {fecha_creacion}_{actor_did}.json
│           ├── justificacion/
│           │   └── {fecha_solicitud}_{actor_did}.json (cifrado)
│           ├── alias/
│           │   └── {alias_id}/
│           │       └── {fecha_creacion}_{actor_did}.json
│           ├── historial/
│           │   └── {fecha_cambio}_{actor_did}.json
│           ├── solicitudes/
│           │   └── {solicitud_id}/
│           │       ├── solicitud.json
│           │       ├── justificacion.json (cifrado)
│           │       └── stud_book_ref.json
│           ├── validaciones/
│           │   └── {fecha_validacion}_{actor_did}.json
│           ├── prefijos/
│           │   └── {fecha_creacion}_{actor_did}.json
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
| `x-amz-meta-nombre-id` | ID del nombre | `550e8400-e29b-41d4-a716-446655440000` |
| `x-amz-meta-equino-id` | ID del equino | `660e8400-e29b-41d4-a716-446655440001` |
| `x-amz-meta-texto-id` | ID del texto | `770e8400-e29b-41d4-a716-446655440002` |
| `x-amz-meta-solicitud-id` | ID de la solicitud | `880e8400-e29b-41d4-a716-446655440003` |
| `x-amz-meta-alias-id` | ID del alias | `990e8400-e29b-41d4-a716-446655440004` |
| `x-amz-meta-tenant-id` | ID del tenant | `tenant-123-uuid` |
| `x-amz-meta-actor-did` | DID del actor | `did:hayate:prop-789` |
| `x-amz-meta-tipo-documento` | Tipo de documento | `texto`, `justificacion`, `alias`, `historial`, `solicitud`, `validacion`, `prefijo`, `audit` |
| `x-amz-meta-checksum` | Checksum SHA-256 | `abc123def456...` |
| `x-amz-meta-encrypted` | Si está cifrado | `true` |
| `x-amz-meta-ltv-archive-ref` | Referencia al LTV Archive | `ltv-archive-ref-123` |
| `x-amz-retention-mode` | Modo de retención | `COMPLIANCE` |
| `x-amz-retention-date` | Fecha de retención | `2046-12-27T14:30:00Z` |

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
        "arn:aws:s3:::hayate-worm-uma-nombres",
        "arn:aws:s3:::hayate-worm-uma-nombres/*"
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
      "Resource": "arn:aws:s3:::hayate-worm-uma-nombres/*",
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
      "Resource": "arn:aws:s3:::hayate-worm-uma-nombres/*",
      "Condition": {
        "DateLessThan": {
          "s3:x-amz-object-lock-retain-until-date": "2046-12-31T23:59:59Z"
        }
      }
    },
    {
      "Sid": "RequireEncryptionForJustificaciones",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::hayate-worm-uma-nombres/*/justificacion/*",
      "Condition": {
        "StringNotEquals": {
          "s3:x-amz-meta-encrypted": "true"
        }
      }
    },
    {
      "Sid": "DenyAccessToJustificacionesWithoutDPORole",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::hayate-worm-uma-nombres/*/justificacion/*",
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
-- Ejemplo de particionamiento para uma.nombres
CREATE TABLE uma.nombres (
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

-- Particionamiento por estado para solicitudes de cambio
CREATE TABLE uma.solicitudes_cambio (
    -- ... columnas ...
) PARTITION BY LIST (estado);

CREATE TABLE uma.solicitudes_cambio_pendiente PARTITION OF uma.solicitudes_cambio
    FOR VALUES IN ('Pendiente');
CREATE TABLE uma.solicitudes_cambio_aprobado PARTITION OF uma.solicitudes_cambio
    FOR VALUES IN ('Aprobado');
CREATE TABLE uma.solicitudes_cambio_rechazado PARTITION OF uma.solicitudes_cambio
    FOR VALUES IN ('Rechazado');
CREATE TABLE uma.solicitudes_cambio_pendiente_validacion_externa PARTITION OF uma.solicitudes_cambio
    FOR VALUES IN ('PendienteValidacionExterna');

-- Particionamiento por tipo para nombres
CREATE TABLE uma.nombres (
    -- ... columnas ...
) PARTITION BY LIST (tipo_nombre);

CREATE TABLE uma.nombres_oficial PARTITION OF uma.nombres
    FOR VALUES IN ('Oficial');
CREATE TABLE uma.nombres_alias PARTITION OF uma.nombres
    FOR VALUES IN ('Alias');
CREATE TABLE uma.nombres_apodo PARTITION OF uma.nombres
    FOR VALUES IN ('Apodo');
```

### 9.2. Estrategias de Escalabilidad

| Estrategia | Descripción | Aplicación en UC09 |
|------------|-------------|-------------------|
| **Read Replicas** | Réplicas de lectura para queries | Consultas de audit trail y reportes |
| **Connection Pooling** | PgBouncer para manejar conexiones | API Gateway → PostgreSQL |
| **Sharding** | Particionamiento horizontal por tenant | Multi-tenant architecture |
| **Caching** | Redis para datos frecuentes | Nombres, alias, historial, lista negra |
| **Archiving** | Mover datos antiguos a cold storage | Audit trail > 2 años |
| **Event Sourcing** | Event Store para audit trail | KIZUSHI WORM |
| **Batch Processing** | Procesamiento batch para reconciliación | ReconciliationService |
| **GPU Scaling** | Escalado de GPU para validación multi-nivel | ValidadorNombres |

### 9.3. Estrategia de Archiving

| Tipo de Dato | Retención Activa | Archivado | Eliminación |
|--------------|------------------|-----------|-------------|
| **Nombres activos** | Permanente | N/A | Nunca (soft delete) |
| **Nombres desactivados** | 2 años | 10 años | Auto |
| **Reportes permanentes** | Permanente | N/A | Nunca |
| **Reportes temporales** | 30 días | 10 años | Auto |
| **Logs de gestión** | Permanente | N/A | Nunca |
| **Justificaciones** | Permanente | N/A | Nunca (cifrado) |
| **Alias** | Permanente | N/A | Nunca (soft delete) |
| **Solicitudes** | Permanente | N/A | Nunca |
| **Historial** | Permanente | N/A | Nunca (append-only) |
| **Audit trail** | 2 años | Permanente | Nunca (append-only) |
| **LTV Archives** | Permanente | N/A | Nunca |
| **Cache Redis** | 5 minutos | N/A | Auto (TTL) |
| **Eventos Kafka** | 30 días | N/A | Auto (retention policy) |

---

## 10. Data Lineage y Trazabilidad

### 10.1. Flujo de Datos

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart LR
    subgraph Fuentes["Fuentes de Datos"]
        Prop["Propietario<br/>(WebForm)"]
        Coord["Coordinador<br/>(WebForm)"]
        WAHO["WAHO<br/>(Reglas)"]
        StudBook["Stud Book<br/>(Registro)"]
    end

    subgraph Procesamiento["Procesamiento"]
        API["API Gateway<br/>(Validacion)"]
        UMA["UMA Engine<br/>(Gestion + Validacion)"]
        Validation["Validation Services<br/>(Multi-nivel)"]
        Jobs["Job Services<br/>(Async Processing)"]
        Reconciliation["Reconciliation Service<br/>(Periodico)"]
        FallbackMgr["Fallback Manager<br/>(1 fallback)"]
    end

    subgraph Almacenamiento["Almacenamiento"]
        PG["PostgreSQL<br/>(Datos Maestros)"]
        Redis["Redis<br/>(Cache + Circuit Breakers + Locks + Checkpoints)"]
        S3["S3 WORM<br/>(Justificaciones Cifradas + LTV)"]
        Kafka["Kafka<br/>(Eventos)"]
        KIZUSHI["KIZUSHI<br/>(Audit Trail)"]
    end

    subgraph Consumidores["Consumidores"]
        OMOTE["OMOTE<br/>(Portal Publico)"]
        NOTIFY["NOTIFY<br/>(Notificaciones)"]
        SENASA["SENASA<br/>(Notificacion oficial)"]
        UMA01["UMA-01<br/>(Creacion ID)"]
        UMA02["UMA-02<br/>(Creacion NN)"]
        UMA03["UMA-03<br/>(Regularizacion)"]
        UMA04["UMA-04<br/>(Gestion IDs)"]
    end

    Prop --> API
    Coord --> API
    WAHO --> Validation
    StudBook --> Validation
    API --> UMA
    UMA --> Validation
    UMA --> Jobs
    UMA --> Reconciliation
    UMA --> FallbackMgr
    Validation --> WAHO
    Validation --> StudBook
    Jobs --> Redis
    Reconciliation --> Redis
    UMA --> PG
    UMA --> Redis
    UMA --> Kafka
    Kafka --> KIZUSHI
    Kafka --> OMOTE
    Kafka --> NOTIFY
    UMA --> S3
    UMA --> SENASA
    UMA --> UMA01
    UMA --> UMA02
    UMA --> UMA03
    UMA --> UMA04
    SENASA --> UMA
    StudBook --> UMA

    classDef source fill:#3498db,stroke:#2980b9,color:#fff
    classDef process fill:#2ecc71,stroke:#27ae60,color:#fff
    classDef storage fill:#f39c12,stroke:#d35400,color:#fff
    classDef consumer fill:#e74c3c,stroke:#c0392b,color:#fff

    class Prop,Coord,WAHO,StudBook source
    class API,UMA,Validation,Jobs,Reconciliation,FallbackMgr process
    class PG,Redis,S3,Kafka,KIZUSHI storage
    class OMOTE,NOTIFY,SENASA,UMA01,UMA02,UMA03,UMA04 consumer
```

### 10.2. Matriz de Data Lineage

| Dato | Origen | Transformación | Destino | Retención | Sensibilidad |
|------|--------|----------------|---------|-----------|--------------|
| **Textos de nombre** | Propietario/Coordinador | Validación multi-nivel | PostgreSQL | Permanente | 🟡 Confidencial |
| **Justificaciones** | Propietario | Cifrado AES-256-GCM | PostgreSQL + S3 | Permanente | 🔴 Crítico |
| **Alias** | Coordinador | Validación de unicidad | PostgreSQL | Permanente | 🟡 Confidencial |
| **Historial** | Sistema | Append-only + PQC | PostgreSQL + KIZUSHI | Permanente | 🔴 Crítico |
| **Solicitudes** | Propietario | Validación + MFA | PostgreSQL | Permanente | 🟠 Restringido |
| **Lista negra** | WAHO | Actualización periódica | PostgreSQL | Permanente | 🟡 Confidencial |
| **Reglas nomenclatura** | WAHO/Stud Books | Configuración | PostgreSQL | Permanente | 🟢 Público |
| **Validaciones** | Sistema | Multi-nivel | PostgreSQL | Permanente | 🟡 Confidencial |
| **Prefijos criadero** | Sistema | Configuración | PostgreSQL | Permanente | 🟢 Público |
| **Stud Book refs** | Stud Book API | Sincronización | PostgreSQL | Permanente | 🟢 Público |
| **Audit trail** | Todos los componentes | Append-only + PQC | PostgreSQL + KIZUSHI | Permanente | 🔴 Crítico |
| **LTV Archives** | KIZUSHI | PQC + LTV | S3 WORM | Permanente | 🔴 Crítico |
| **Circuit breaker state** | Sistema | Monitoreo + state management | Redis | 60s (TTL) | 🟢 Público |
| **Eventos de dominio** | Todos los componentes | CloudEvents | Kafka, KIZUSHI | 30 días (Kafka), Permanente (KIZUSHI) | 🟠 Restringido |
| **Nombres importados** | Sistema | Creación desde datos legacy | PostgreSQL | Permanente | 🟠 Restringido |
| **Notificaciones SENASA** | Sistema | Envío + confirmación | PostgreSQL (append-only) | 2 años | 🟠 Restringido |
| **Notificaciones Stud Book** | Sistema | Envío + confirmación | PostgreSQL | 2 años | 🟢 Público |

### 10.3. Consideraciones de Privacidad en Data Lineage

| Flujo | Datos Personales | Nivel | Controles |
|-------|------------------|-------|-----------|
| **Textos → PostgreSQL** | Nombres completos | 🟡 Confidencial | RLS, access control |
| **Justificaciones → PostgreSQL + S3** | Justificaciones | 🔴 Crítico | Cifrado AES-256-GCM, RLS, GDPR Art. 5 y 16 |
| **Alias → PostgreSQL** | Alias | 🟡 Confidencial | RLS, access control |
| **Historial → PostgreSQL** | Historial completo | 🔴 Crítico | Append-only, PQC, access control |
| **Solicitudes → PostgreSQL** | Solicitudes + justificaciones | 🔴 Crítico | Cifrado, MFA, access control |
| **Lista negra → PostgreSQL** | Palabras prohibidas | 🟡 Confidencial | Access control |
| **Reglas nomenclatura → PostgreSQL** | Reglas | 🟢 Público | Access control |
| **Validaciones → PostgreSQL** | Resultados | 🟡 Confidencial | Access control |
| **Audit trail → PostgreSQL** | Todos los cambios | 🔴 Crítico | Append-only, PQC + LTV |
| **Eventos → Kafka** | Eventos de dominio | 🟠 Restringido | PII masking in logs |
| **LTV Archives → S3 WORM** | Eventos sellados | 🔴 Crítico | PQC signatures, WORM storage |

---

## 11. Seguridad y Privacidad de Datos

### 11.1. Row Level Security (RLS)

**Políticas implementadas:**

```sql
-- RLS para nombres
ALTER TABLE uma.nombres ENABLE ROW LEVEL SECURITY;
CREATE POLICY nombres_tenant_isolation ON uma.nombres
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID)
    WITH CHECK (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- RLS para alias
ALTER TABLE uma.alias ENABLE ROW LEVEL SECURITY;
CREATE POLICY alias_tenant_isolation ON uma.alias
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- RLS para historial (acceso restringido por GDPR Art. 5 y 16)
ALTER TABLE uma.historial_nombres ENABLE ROW LEVEL SECURITY;
CREATE POLICY historial_tenant_isolation ON uma.historial_nombres
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

CREATE POLICY historial_audit_access ON uma.historial_nombres
    FOR SELECT
    TO uma_audit_role
    USING (TRUE);

-- RLS para solicitudes
ALTER TABLE uma.solicitudes_cambio ENABLE ROW LEVEL SECURITY;
CREATE POLICY solicitudes_tenant_isolation ON uma.solicitudes_cambio
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- RLS para textos
ALTER TABLE uma.textos_nombre ENABLE ROW LEVEL SECURITY;
CREATE POLICY textos_tenant_isolation ON uma.textos_nombre
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- RLS para justificaciones (acceso restringido por GDPR Art. 5 y 16)
ALTER TABLE uma.justificaciones ENABLE ROW LEVEL SECURITY;
CREATE POLICY justificaciones_tenant_isolation ON uma.justificaciones
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

CREATE POLICY justificaciones_dpo_access ON uma.justificaciones
    FOR SELECT
    TO uma_dpo_role
    USING (TRUE);

-- RLS para prefijos
ALTER TABLE uma.prefijos_criadero ENABLE ROW LEVEL SECURITY;
CREATE POLICY prefijos_tenant_isolation ON uma.prefijos_criadero
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- RLS para validaciones
ALTER TABLE uma.validaciones_resultado ENABLE ROW LEVEL SECURITY;
CREATE POLICY validaciones_tenant_isolation ON uma.validaciones_resultado
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- RLS para lista negra
ALTER TABLE uma.lista_negra ENABLE ROW LEVEL SECURITY;
CREATE POLICY lista_negra_tenant_isolation ON uma.lista_negra
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- RLS para reglas
ALTER TABLE uma.reglas_nomenclatura ENABLE ROW LEVEL SECURITY;
CREATE POLICY reglas_tenant_isolation ON uma.reglas_nomenclatura
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- RLS para stud book refs
ALTER TABLE uma.stud_book_refs ENABLE ROW LEVEL SECURITY;
CREATE POLICY stud_book_refs_tenant_isolation ON uma.stud_book_refs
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
ALTER TABLE uma.nombres FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.alias FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.historial_nombres FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.solicitudes_cambio FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.textos_nombre FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.justificaciones FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.prefijos_criadero FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.validaciones_resultado FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.lista_negra FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.reglas_nomenclatura FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.stud_book_refs FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.audit_entries FORCE ROW LEVEL SECURITY;
```

### 11.2. Encriptación de Datos

| Tipo de Dato | Método de Encriptación | Clave | Ubicación |
|--------------|----------------------|-------|-----------|
| **Justificaciones en PostgreSQL** | AES-256-GCM (column-level) | KMS managed key | Server-side |
| **Justificaciones en S3** | SSE-S3 + ZKP | AWS managed key + ZKP | S3 WORM |
| **LTV Archives en S3** | PQC signatures + LTV | HSM managed key | S3 WORM |
| **Datos en tránsito** | TLS 1.3 | Certificate managed | Network |
| **Cache en Redis** | No encriptado (red privada) | — | Redis cluster |
| **Backups** | AES-256 | KMS managed key | S3 Glacier |
| **Checkpoints en Redis** | No encriptado (red privada) | — | Redis cluster |
| **Jobs en Redis** | No encriptado (red privada) | — | Redis cluster |

### 11.3. Data Masking para Perfiles Públicos

**Vista con masking:**

```sql
CREATE VIEW uma.nombres_public_profile AS
SELECT 
    n.id,
    n.equino_id,
    n.tipo_nombre,
    n.estado,
    n.es_principal,
    n.created_at,
    t.texto AS nombre_texto,
    t.longitud,
    -- Sanitizacion de checksum (mostrar solo primeros 8 caracteres)
    CONCAT(LEFT(t.checksum, 8), '...') AS texto_checksum_sanitizado,
    p.prefijo,
    p.criadero_nombre,
    -- No exponer justificaciones
    FALSE AS tiene_justificacion,
    -- No exponer datos de validacion
    FALSE AS tiene_validacion_completa
FROM uma.nombres n
LEFT JOIN uma.textos_nombre t ON n.texto_nombre_id = t.id
LEFT JOIN uma.prefijos_criadero p ON n.prefijo_criadero_id = p.id
WHERE n.deactivated_at IS NULL
  AND n.estado = 'Activo';

-- Grants para perfil publico
GRANT SELECT ON uma.nombres_public_profile TO PUBLIC;
REVOKE ALL ON uma.nombres FROM PUBLIC;
REVOKE ALL ON uma.justificaciones FROM PUBLIC;
REVOKE ALL ON uma.validaciones_resultado FROM PUBLIC;
```

### 11.4. Políticas de Retención de Datos

| Tipo de Dato | Retención Activa | Archivado | Eliminación | Base Legal |
|--------------|------------------|-----------|-------------|------------|
| **Nombres activos** | Permanente | N/A | Nunca (soft delete) | WAHO, ISO 11784/11785 |
| **Nombres desactivados** | 2 años | 10 años | Auto | Ley 14.346 |
| **Reportes permanentes** | Permanente | N/A | Nunca | Ley 14.346 |
| **Reportes temporales** | 30 días | 10 años | Auto | Ley 14.346 |
| **Logs de gestión** | Permanente | N/A | Nunca (append-only) | WAHO |
| **Justificaciones** | Permanente | N/A | Nunca (cifrado) | GDPR Art. 5 y 16 |
| **Alias** | Permanente | N/A | Nunca (soft delete) | WAHO |
| **Solicitudes** | Permanente | N/A | Nunca | GDPR Art. 5 y 16 |
| **Historial** | Permanente | N/A | Nunca (append-only) | WAHO, ISO 11784/11785 |
| **Audit trail** | 2 años | Permanente | Nunca (append-only) | ISO 27001, SOC 2 |
| **LTV Archives** | Permanente | N/A | Nunca | RFC 3126 |
| **Circuit breaker state** | 60s (TTL) | N/A | Auto (TTL) | Performance |
| **Cache Redis** | 5 minutos | N/A | Auto (TTL) | Performance |
| **Eventos Kafka** | 30 días | N/A | Auto (retention policy) | Performance |

### 11.5. Controles de Privacidad Específicos de UC09

| Control | Implementación | Tabla/Campo Afectado |
|---------|----------------|---------------------|
| **Consentimiento Explícito** | MFAValidator con versioning | `solicitudes_cambio` |
| **Cifrado AES-256-GCM** | GestorJustificaciones con triggers automáticos | `justificaciones.texto_cifrado` |
| **Access Control Estricto** | RLS + roles específicos (uma_app_role, uma_dpo_role, uma_audit_role) | `justificaciones`, `historial_nombres`, `audit_entries` |
| **Audit Trail Específico** | AuditEntry con firmas PQC | `audit_entries` con tipo "Nombre" |
| **Data Minimization** | Solo datos necesarios para gestión | Todos los campos opcionales |
| **Purpose Limitation** | Solo para identificación equina | Consentimiento versionado |
| **Storage Limitation** | Retención de 2 años + purga automática | `justificaciones` |
| **Right to Access** | DSAR support para propietarios | Audit trail + exportación |
| **Right to Erasure** | Crypto-shredding para justificaciones | GestorJustificaciones con key rotation |
| **Right to Portability** | JSON export de nombres | Nombre con export |
| **Breach Notification** | Notificación a DPO en 72h | Security incident response plan |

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
V98__create_nombres_table.sql
V99__create_alias_table.sql
V100__create_historial_nombres_table.sql
V101__create_solicitudes_cambio_table.sql
V102__create_textos_nombre_table.sql
V103__create_justificaciones_table.sql
V104__create_prefijos_criadero_table.sql
V105__create_validaciones_resultado_table.sql
V106__create_lista_negra_table.sql
V107__create_reglas_nomenclatura_table.sql
V108__create_stud_book_refs_table.sql
V109__add_rls_policies_uc09.sql
V110__add_append_only_triggers.sql
V111__add_optimistic_locking_triggers.sql
V112__add_state_transition_triggers.sql
V113__add_encryption_triggers.sql
V114__create_public_views_uc09.sql
V115__insert_initial_data.sql
```

### 12.2. Ejemplo de Migration Script

```sql
-- V98__create_nombres_table.sql

-- Crear tabla principal de nombres
CREATE TABLE uma.nombres (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    equino_id UUID NOT NULL REFERENCES uma.equinos(id),
    texto_nombre_id UUID NOT NULL REFERENCES uma.textos_nombre(id),
    prefijo_criadero_id UUID REFERENCES uma.prefijos_criadero(id),
    validacion_resultado_id UUID NOT NULL REFERENCES uma.validaciones_resultado(id),
    tipo_nombre uma.tipo_nombre_enum NOT NULL,
    estado uma.estado_nombre_enum NOT NULL DEFAULT 'Activo',
    es_principal BOOLEAN NOT NULL DEFAULT FALSE,
    tenant_id UUID NOT NULL,
    version INTEGER NOT NULL DEFAULT 1,
    deactivated_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    CONSTRAINT chk_nombres_estado CHECK (
        estado IN ('Activo', 'Desactivado', 'PendienteValidacion')
    ),
    CONSTRAINT chk_nombres_soft_delete CHECK (
        (deactivated_at IS NULL AND estado != 'Desactivado') OR
        (deactivated_at IS NOT NULL AND estado = 'Desactivado')
    ),
    CONSTRAINT uk_nombres_principal_equino UNIQUE (equino_id) WHERE es_principal = TRUE AND estado = 'Activo'
);

-- Índices
CREATE INDEX idx_nombres_equino ON uma.nombres(equino_id);
CREATE INDEX idx_nombres_texto ON uma.nombres(texto_nombre_id);
CREATE INDEX idx_nombres_estado ON uma.nombres(estado);
CREATE INDEX idx_nombres_tenant ON uma.nombres(tenant_id);
CREATE INDEX idx_nombres_fecha ON uma.nombres(created_at DESC);

-- RLS
ALTER TABLE uma.nombres ENABLE ROW LEVEL SECURITY;
CREATE POLICY nombres_tenant_isolation ON uma.nombres
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Trigger para updated_at
CREATE TRIGGER nombres_updated_at
    BEFORE UPDATE ON uma.nombres
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_nombres_updated_at();

-- Comentario
COMMENT ON TABLE uma.nombres IS 'Gestion de nombres y alias de equinos (UC09 - WAHO, ISO 11784/11785, UELN, SENASA, Ley 14.346)';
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
| **77.0** | 2026-12-27 | Crear tabla `fotos` | Sí (nueva tabla) |
| **78.0** | 2026-12-27 | Crear tabla `foto_versiones` | Sí (nueva tabla) |
| **79.0** | 2026-12-27 | Crear tabla `foto_miniaturas` | Sí (nueva tabla) |
| **80.0** | 2026-12-27 | Crear tabla `foto_tags` | Sí (nueva tabla) |
| **81.0** | 2026-12-27 | Crear tabla `consentimientos_geolocalizacion` | Sí (nueva tabla append-only) |
| **82.0** | 2026-12-27 | Crear tabla `fotos_eliminadas` | Sí (nueva tabla) |
| **83.0** | 2026-12-27 | Crear tabla `archivos_foto` | Sí (nueva tabla) |
| **84.0** | 2026-12-27 | Crear tabla `metadata_exif` | Sí (nueva tabla) |
| **85.0** | 2026-12-27 | Crear tabla `ubicaciones_gps` | Sí (nueva tabla) |
| **86.0** | 2026-12-27 | Crear tabla `hashes_perceptuales` | Sí (nueva tabla) |
| **87.0** | 2026-12-27 | Crear tabla `checksums_foto` | Sí (nueva tabla) |
| **88.0** | 2026-12-27 | Crear tabla `visibilidades_foto` | Sí (nueva tabla) |
| **89.0** | 2026-12-27 | Crear tabla `miniaturas_config` | Sí (nueva tabla) |
| **90.0** | 2026-12-27 | Crear tabla `etiquetas` | Sí (nueva tabla) |
| **91.0** | 2026-12-27 | Agregar RLS policies UC08 | Sí (security) |
| **92.0** | 2026-12-27 | Agregar triggers cifrado fotos | Sí (GDPR Art. 25) |
| **93.0** | 2026-12-27 | Agregar triggers cifrado GPS | Sí (GDPR Art. 25) |
| **94.0** | 2026-12-27 | Agregar triggers transición estado UC08 | Sí (validación) |
| **95.0** | 2026-12-27 | Crear vistas públicas UC08 | Sí (views) |
| **96.0** | 2026-12-27 | Insertar datos iniciales | Sí (data) |
| **97.0** | 2026-12-27 | Crear tabla `nombres` | Sí (nueva tabla) |
| **98.0** | 2026-12-27 | Crear tabla `alias` | Sí (nueva tabla) |
| **99.0** | 2026-12-27 | Crear tabla `historial_nombres` | Sí (nueva tabla append-only) |
| **100.0** | 2026-12-27 | Crear tabla `solicitudes_cambio` | Sí (nueva tabla) |
| **101.0** | 2026-12-27 | Crear tabla `textos_nombre` | Sí (nueva tabla) |
| **102.0** | 2026-12-27 | Crear tabla `justificaciones` | Sí (nueva tabla) |
| **103.0** | 2026-12-27 | Crear tabla `prefijos_criadero` | Sí (nueva tabla) |
| **104.0** | 2026-12-27 | Crear tabla `validaciones_resultado` | Sí (nueva tabla) |
| **105.0** | 2026-12-27 | Crear tabla `lista_negra` | Sí (nueva tabla) |
| **106.0** | 2026-12-27 | Crear tabla `reglas_nomenclatura` | Sí (nueva tabla) |
| **107.0** | 2026-12-27 | Crear tabla `stud_book_refs` | Sí (nueva tabla) |
| **108.0** | 2026-12-27 | Agregar RLS policies UC09 | Sí (security) |
| **109.0** | 2026-12-27 | Agregar triggers cifrado justificaciones | Sí (GDPR Art. 5 y 16) |
| **110.0** | 2026-12-27 | Agregar triggers transición estado UC09 | Sí (validación) |
| **111.0** | 2026-12-27 | Crear vistas públicas UC09 | Sí (views) |
| **112.0** | 2026-12-27 | Insertar datos iniciales | Sí (data) |

---

## 13. ADRs de Modelo de Datos

### 13.1. ADR-DM-UC09-001: Tabla `nombres` como Tabla Principal con Optimistic Locking

- **Estado**: ✅ Accepted
- **Contexto:** UC09 requiere gestión de nombres con validación multi-nivel, y múltiples actores pueden intentar modificar el mismo nombre simultáneamente.
- **Decisión**: Crear tabla `uma.nombres` como tabla principal con campo `version` para optimistic locking.
- **Consecuencias**:
  - ✅ Prevención de pérdida de actualizaciones
  - ✅ Mejor performance que pessimistic locking
  - ✅ Detección temprana de conflictos
  - ⚠️ Requiere manejo de errores y reintentos
  - ⚠️ Posible frustración de usuario si hay alta contención
  - ⚠️ Necesita rate limiting per nombre

### 13.2. ADR-DM-UC09-002: Tablas `alias` y `historial_nombres` Separadas

- **Estado**: ✅ Accepted
- **Contexto:** Los alias y el historial son procesos distintos con diferentes ciclos de vida.
- **Decisión**: Modelar `alias` y `historial_nombres` como tablas separadas.
- **Consecuencias**:
  - ✅ Separación clara de responsabilidades
  - ✅ Fácil extensión de tipos de alias e historial
  - ✅ Audit trail separado para cada proceso
  - ⚠️ Dos tablas que mantener
  - ⚠️ Requiere coordinación entre ambas
  - ⚠️ Necesita timeout handling

### 13.3. ADR-DM-UC09-003: Tabla `justificaciones` con Cifrado Automático

- **Estado**: ✅ Accepted
- **Contexto:** Las justificaciones pueden contener información sensible que requiere protección especial (GDPR Art. 5 y 16).
- **Decisión**: Crear tabla `uma.justificaciones` con trigger de cifrado automático para justificaciones.
- **Consecuencias**:
  - ✅ Protección automática de justificaciones
  - ✅ Cumplimiento de GDPR Art. 5 y 16
  - ✅ Audit trail específico
  - ⚠️ Complejidad de cifrado
  - ⚠️ Overhead de performance
  - ⚠️ Requiere key management

### 13.4. ADR-DM-UC09-004: Tablas Append-Only para Historial y Audit Trail

- **Estado**: ✅ Accepted
- **Contexto:** El historial de nombres y el audit trail deben ser inmutables para compliance legal.
- **Decisión**: Crear tablas `uma.historial_nombres` y `uma.audit_entries` como append-only con triggers que prevengan UPDATE y DELETE.
- **Consecuencias**:
  - ✅ Audit trail inmutable
  - ✅ Compliance con ISO 27001 A.12, SOC 2, GDPR Art. 5 y 16
  - ✅ Trazabilidad legal completa
  - ⚠️ Storage adicional
  - ⚠️ Complejidad de queries
  - ⚠️ Imposibilidad de corregir errores sin proceso formal de enmienda (insertar nueva fila correctiva)

### 13.5. ADR-DM-UC09-005: Tabla de Checkpoints para Recovery

- **Estado**: ✅ Accepted
- **Contexto:** La sincronización asíncrona con Stud Book requiere checkpoints para recovery.
- **Decisión**: Crear tabla `uma.checkpoints_sincronizacion` con estados y recovery points.
- **Consecuencias**:
  - ✅ Recovery ante fallos
  - ✅ Progreso preservado
  - ✅ Mejor resiliencia
  - ⚠️ Requiere storage adicional
  - ⚠️ Complejidad de gestión de checkpoints
  - ⚠️ Necesita monitoring de checkpoints

### 13.6. ADR-DM-UC09-006: Tabla `jobs_reintento` para Gestión de Reintentos

- **Estado**: ✅ Accepted
- **Contexto:** UC09 tiene múltiples reintentos programados (sincronización con Stud Book, reconciliación).
- **Decisión**: Crear tabla `uma.jobs_reintento` con estados y exponential backoff.
- **Consecuencias**:
  - ✅ Gestión centralizada de reintentos
  - ✅ Exponential backoff configurable
  - ✅ Audit trail de reintentos
  - ⚠️ Requiere job scheduler
  - ⚠️ Complejidad de manejo de múltiples jobs
  - ⚠️ Necesita monitoring de jobs

### 13.7. ADR-DM-UC09-007: Tabla `lista_negra` con Versionado

- **Estado**: ✅ Accepted
- **Contexto:** La lista negra puede cambiar múltiples veces y se requiere trazabilidad completa.
- **Decisión**: Crear tabla `uma.lista_negra` con versionado y audit trail.
- **Consecuencias**:
  - ✅ Trazabilidad completa de cambios
  - ✅ Posibilidad de restaurar versión anterior
  - ✅ Audit trail específico
  - ⚠️ Requiere gestión de versiones
  - ⚠️ Posible conflicto entre versiones
  - ⚠️ Necesita documentación clara

### 13.8. ADR-DM-UC09-008: Metadata JSONB para Datos Específicos de Validación

- **Estado**: ✅ Accepted
- **Contexto:** Los datos de validación requieren datos específicos que varían por tipo.
- **Decisión**: Usar columnas `detalles`, `palabras_reservadas`, `firma_pqc` JSONB para almacenar datos específicos.
- **Consecuencias**:
  - ✅ Flexibilidad para diferentes tipos de datos
  - ✅ Sin necesidad de múltiples tablas
  - ✅ Fácil extensión a nuevos tipos
  - ⚠️ Requiere validación de schema a nivel de aplicación
  - ⚠️ Queries sobre JSONB pueden ser lentas
  - ⚠️ Necesita documentación clara de schema por tipo

### 13.9. ADR-DM-UC09-009: Circuit Breaker State en Redis

- **Estado**: ✅ Accepted
- **Contexto:** Los APIs de Stud Book, SENASA, WAHO y UMA-01/02/03/04 pueden fallar y necesitan circuit breakers.
- **Decisión**: Almacenar estado de circuit breakers en Redis con TTL de 60 segundos.
- **Consecuencias**:
  - ✅ Estado compartido entre instancias
  - ✅ Rápida lectura/escritura
  - ✅ Auto-expiración con TTL
  - ⚠️ Requiere Redis disponible
  - ⚠️ Posible pérdida de estado si Redis cae
  - ⚠️ Necesita fallback a estado por defecto

### 13.10. ADR-DM-UC09-010: Vistas Públicas con Data Masking

- **Estado**: ✅ Accepted
- **Contexto:** Los perfiles públicos de nombres no deben revelar PII sensible ni detalles de auditoría.
- **Decisión**: Crear vistas con data masking para perfiles públicos, con grants específicos.
- **Consecuencias**:
  - ✅ Privacidad de datos sensibles
  - ✅ Cumplimiento de GDPR Art. 5 y 16
  - ✅ Publication Firewall efectivo
  - ⚠️ Complejidad de mantenimiento de vistas
  - ⚠️ Requiere documentación clara de masking
  - ⚠️ Necesita testing de vistas

---

## 14. Riesgos Específicos

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-DM-UC09-001** | Data leakage entre tenants por fallo de RLS | 2 | 5 | 10 | Testing exhaustivo de políticas RLS + audit | Security Engineer |
| **RISK-DM-UC09-002** | Modificación de tablas append-only | 1 | 5 | 5 | Triggers de prevención + audit de BD | DBA Lead |
| **RISK-DM-UC09-003** | Race condition en gestión concurrente | 3 | 4 | 12 | Optimistic locking + testing | Architect |
| **RISK-DM-UC09-004** | APIs de Stud Book/SENASA/WAHO/UMA-15/16 caen durante procesamiento | 3 | 4 | 12 | Circuit breakers + fallbacks + reconciliation job | Integration Lead |
| **RISK-DM-UC09-005** | SENASA API cae durante notificación | 3 | 4 | 12 | Circuit breaker + notificación diferida | Integration Lead |
| **RISK-DM-UC09-006** | Stud Book APIs caen durante notificación | 3 | 4 | 12 | Circuit breaker + notificación diferida | Integration Lead |
| **RISK-DM-UC09-007** | KIZUSHI cae durante sellado | 2 | 5 | 10 | Buffer + retry + DLQ | SRE Lead |
| **RISK-DM-UC09-008** | Justificaciones se filtran | 1 | 5 | 5 | Cifrado + access control + audit | Security Lead |
| **RISK-DM-UC09-009** | Secuencia de versiones se corrompe | 1 | 5 | 5 | Locks distribuidos + backup de secuencias | DBA Lead |
| **RISK-DM-UC09-010** | Job de reintento no se ejecuta | 2 | 4 | 8 | Monitoring + alertas + manual fallback | SRE Lead |
| **RISK-DM-UC09-011** | Performance degradation por transacción compleja | 3 | 3 | 9 | Benchmarking continuo + profiling | DBA Lead |
| **RISK-DM-UC09-012** | Schema migration falla en producción | 2 | 5 | 10 | Blue-green deployment + rollback plan | DevOps Lead |
| **RISK-DM-UC09-013** | Checkpoint corrupto tras fallo | 1 | 4 | 4 | Validation de checkpoints + fallback a Idle | SRE Lead |
| **RISK-DM-UC09-014** | Pérdida de progreso en gestión | 2 | 4 | 8 | Checkpointing + recovery + audit trail | SRE Lead |
| **RISK-DM-UC09-015** | Lista negra desactualizada | 3 | 3 | 9 | Proceso de actualización semestral + alertas | Legal Counsel |

---

## 15. Referencias Cruzadas

### 15.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `04_Initial_Domain_Model.md` (UMA-09) | Entidades y VOs que se mapean a tablas |
| `08_Final_Class_Design.md` (UMA-09) | Clases que implementan el modelo |
| `09_Modern_Artifacts.md` (UMA-09) | Data Flow Diagrams |
| `11_UC_Specific_Security_Threats.md` (UMA-09) | Amenazas a datos |
| `13_Test_Strategy_and_Acceptance.md` (UMA-09) | Tests de modelo de datos |

### 15.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `05_Data_Dictionary.md` | Diccionario de datos global |
| `09_Cryptographic_Standards.md` | Encriptación de datos |
| `10_Privacy_Retention_LegalHold.md` (EPIC) | Políticas de retención |
| `11_Privacy_Framework.md` | Privacidad y consentimiento |
| `Observability_Strategy.md` | Monitoreo y alertas |
| `Disaster_Recovery_Plan.md` | RTO, RPO, Backup |
| `FinOps_and_Cloud_Cost_Model.md` | Costos de infraestructura |
| `Compliance_Framework.md` | Marco regulatorio |

### 15.3. Estándares Externos

| Estándar | Organización | URL | Aplicación |
|----------|--------------|-----|------------|
| **SQL:2016** | ISO/IEC | https://www.iso.org/standard/63555.html | Lenguaje de base de datos |
| **JSON Schema** | IETF | https://json-schema.org/ | Validación de JSON |
| **CloudEvents** | CNCF | https://cloudevents.io/ | Formato de eventos |
| **GDPR** | UE | https://gdpr.eu/ | Protección de datos |
| **GDPR Art. 5** | UE | https://gdpr.eu/article-5/ | Minimización de datos |
| **GDPR Art. 16** | UE | https://gdpr.eu/article-16/ | Derecho de rectificación |
| **Ley 25.326** | Argentina | http://www.sai.gob.ar/ | Protección de datos AR |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **ISO 11784** | ISO | https://www.iso.org/standard/16416.html | Microchips de animales |
| **ISO 11785** | ISO | https://www.iso.org/standard/16417.html | Lectores de microchips |
| **UELN Standard** | WAHO | https://www.waho.org/ | Número de vida universal equino |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Identificación equina Argentina |
| **W3C DID Core** | W3C | https://www.w3.org/TR/did-core/ | Identidad descentralizada |
| **NIST PQC** | NIST | https://csrc.nist.gov/pqc | Criptografía post-cuántica |
| **RFC 3126** | IETF | https://tools.ietf.org/html/rfc3126 | Long-Term Validation |
| **RFC 3161** | IETF | https://tools.ietf.org/html/rfc3161 | Timestamps |
| **ISO 27001** | ISO | https://www.iso.org/standard/27001 | Gestión de seguridad |
| **SOC 2 Type II** | AICPA | https://www.aicpa.org/ | Controles de seguridad |
| **WAHO Naming Rules** | World Arabian Horse Organization | https://www.waho.org/ | Reglas de nomenclatura |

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
| 1.0 | 2026-12-27 | Gastón Ruiz | Creación inicial del modelo de datos específico con 12 tablas nuevas (nombres, alias, historial_nombres, solicitudes_cambio, textos_nombre, justificaciones, prefijos_criadero, validaciones_resultado, lista_negra, reglas_nomenclatura, stud_book_refs, audit_entries), 7 enums, ERD, schema PostgreSQL completo con constraints/índices/RLS/triggers append-only/triggers de transición de estado/triggers de cifrado/optimistic locking, JSON Schemas para APIs, 10 CloudEvents Schemas, Redis cache structures, S3 WORM structure, RLS policies, data masking views, retention policies, data lineage, seguridad/privacidad, migración, 10 ADRs y 15 riesgos |

---

## 17. Anexos

- **Anexo A:** Schema PostgreSQL completo (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/schema-uc09.sql`)
- **Anexo B:** JSON Schemas para APIs (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/json-schemas-uc09/`)
- **Anexo C:** CloudEvents Schemas (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/cloudevents-schemas-uc09/`)
- **Anexo D:** Redis Data Structures (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/redis-structures-uc09.md`)
- **Anexo E:** S3 Bucket Policy (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/s3-policy-uc09.json`)
- **Anexo F:** RLS Policies (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/rls-policies-uc09.sql`)
- **Anexo G:** Migration Scripts (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/migrations-uc09/`)
- **Anexo H:** Append-Only Triggers (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/append-only-triggers-uc09.sql`)
- **Anexo I:** Optimistic Locking Triggers (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/optimistic-locking-triggers-uc09.sql`)
- **Anexo J:** State Transition Triggers (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/state-transition-triggers-uc09.sql`)
- **Anexo K:** Encryption Triggers (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/encryption-triggers-uc09.sql`)
- **Anexo L:** Public Views (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/public-views-uc09.sql`)
- **Anexo M:** Data Dictionary Global (`00_Global/G_Gobierno_Documental/05_Data_Dictionary.md`)
- **Anexo N:** PostgreSQL Documentation (`https://www.postgresql.org/docs/`)
- **Anexo O:** JSON Schema Specification (`https://json-schema.org/`)
- **Anexo P:** CloudEvents Specification (`https://cloudevents.io/`)
- **Anexo Q:** GDPR Art. 5 - Minimización de Datos (`https://gdpr.eu/article-5/`)
- **Anexo R:** GDPR Art. 16 - Derecho de Rectificación (`https://gdpr.eu/article-16/`)
- **Anexo S:** Ley 14.346 - Bienestar Animal (`http://www.sai.gob.ar/`)
- **Anexo T:** SENASA Resolución 211/2019 (`https://www.argentina.gob.ar/senasa`)
- **Anexo U:** ISO 11784/11785 - Microchips (`https://www.iso.org/standard/16416.html`)
- **Anexo V:** UELN Standard (WAHO) (`https://www.waho.org/`)
- **Anexo W:** WAHO Naming Rules (`https://www.waho.org/`)
- **Anexo X:** W3C DID Core Specification (`https://www.w3.org/TR/did-core/`)
- **Anexo Y:** RFC 3126 - Long-Term Validation (`https://tools.ietf.org/html/rfc3126`)
- **Anexo Z:** RFC 3161 - Timestamps (`https://tools.ietf.org/html/rfc3161`)
- **Anexo AA:** ISO 27001 - Security Management (`https://www.iso.org/standard/27001`)
- **Anexo AB:** SOC 2 Type II - Security Controls (`https://www.aicpa.org/`)
- **Anexo AC:** Lista de Palabras Prohibidas (Lista Negra)
- **Anexo AD:** Reglas de Nomenclatura de Stud Books
- **Anexo AE:** Configuración de MFA
- **Anexo AF:** Procedimiento de Justificación de Cambio
- **Anexo AG:** Procedimiento de Fallback Asíncrono
- **Anexo AH:** Procedimiento de Reconciliación con Stud Book
- **Anexo AI:** Procedimiento de Auditoría de Cambios

---

<div align="center">
<i>馬 — "Caballo" — El modelo de datos como fundamento del sistema de gestión de nombres y alias en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-09 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>📊 Este documento contiene el modelo de datos específico del UC UMA-09. Acceso obligatorio para Data Architects, DBAs, Backend Developers, Legal Counsel, Compliance Officers, DPOs y auditores.</i>
</div>