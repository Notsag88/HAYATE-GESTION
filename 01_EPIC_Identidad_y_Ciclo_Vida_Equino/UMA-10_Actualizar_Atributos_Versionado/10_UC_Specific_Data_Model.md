# 10_UC_Specific_Data_Model — Modelo de Datos Específico del UC UMA-10: Actualizar Atributos con Versionado

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-10 — Actualizar Atributos con Versionado  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-30  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Modelo de Datos Específico — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Data Architects, DBAs, Backend Developers, Veterinarios, Legal Counsel, Compliance Officers, DPOs y auditores de trazabilidad clínica y regulatoria  
> **Estándar de Referencia:** SQL:2016, JSON Schema Draft 2020-12, CloudEvents 1.0.2, ISO 11179 (Metadata Registry), HL7 FHIR R4, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 5, 7, 16 y 20, UCUM, Escala de Henneke  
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

Este **UC-Specific Data Model** define la **estructura de datos exacta** necesaria para implementar el caso de uso **UMA-10: Actualizar Atributos con Versionado**. A diferencia de los UCs anteriores (UMA-01/02 de creación, UMA-03 de regularización, UMA-04 de gestión CRUD, UMA-05 de detección de duplicados, UMA-06 de registro de nacimiento, UMA-07 de importación masiva, UMA-08 de gestión multimedia, UMA-09 de gestión de nombres y alias), este UC introduce **nuevas entidades específicas** para el proceso de versionado temporal de atributos clínicos y operativos, con particularidades críticas:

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

1. **Definir el esquema físico** de PostgreSQL para las entidades de UC10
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
12. **Cumplir compliance regulatorio y ético** (HL7 FHIR, UCUM, SENASA, Ley 14.346, GDPR Art. 5, 7, 16, 20)

### 1.3. Diferencias Clave con UCs Anteriores

| Aspecto | UMA-08 (Multimedia) | UMA-09 (Nombres) | UMA-10 (Atributos Versionados) |
|---------|---------------------|------------------|-------------------------------|
| **Operación principal** | Upload + Validate + Encrypt + Associate | Manage + Validate + Sync + Audit | **Version + Validate + Track + Alert** |
| **Tabla principal** | `uma.fotos` | `uma.nombres` | **`uma.atributos_versionados`** |
| **Tablas nuevas** | 14 | 12 | **17** (+ atributos_versionados, versiones, snapshots, deltas, alertas_anomalias, alertas_tendencias, valores_atributo, unidades_medida, rangos_validos, periodos_vigencia, firmas_digitales, justificaciones, audit_entries, configuraciones_umbrales, patrones_tendencia, fhir_bundles, export_formats) |
| **Enums** | 8 | 7 | **8** (+ tipo_atributo, estado_version, tipo_alerta, severidad_alerta, unidad_medida, formato_exportacion, tipo_sincronizacion, estado_sincronizacion) |
| **Transacciones** | Upload + Validate + Encrypt + Associate atómico | Manage + Validate + Sync + Audit atómico | **Version + Validate + Track + Alert atómico** |
| **Audit trail** | Exhaustivo + multimedia + cifrado + versionado + eliminación | Exhaustivo + validación multi-nivel + justificación + sincronización | **Exhaustivo + versionado temporal + snapshot/delta + alertas ML + sincronización** |
| **Append-only tables** | 3 | 2 | **3** (versiones, alertas_anomalias, alertas_tendencias, audit_entries) |
| **Optimistic locking** | Sí | Sí | **Sí** (atributos_versionados, versiones) |
| **Soft delete** | Sí | Sí | **Sí** (atributos_versionados, versiones) |
| **Cifrado column-level** | Sí (fotos + GPS) | Sí (justificaciones) | **Sí** (justificaciones, snapshots, deltas) |
| **Circuit breaker state** | Sí (8 circuit breakers) | Sí (8 circuit breakers) | **Sí** (5 circuit breakers: UMA-15, UMA-17, SENASA, KIZUSHI, HL7) |
| **Jobs de reintento** | Sí | Sí | **Sí** (sincronización con UMA-15/17/SENASA) |
| **Checkpoints** | Sí | Sí | **Sí** (para recovery de sincronización) |
| **ML Detection** | No | No | **Sí** (anomalías y tendencias) |
| **Export FHIR** | No | No | **Sí** (HL7 FHIR R4 Observation) |
| **Temporal queries** | No | No | **Sí** ("as of date") |

### 1.4. Alcance

Este documento cubre:

- ✅ **Modelo Lógico (ERD)** específico para UC10 con 6 entidades principales
- ✅ **Modelo Físico (DDL)** para PostgreSQL 15+ con 17 tablas nuevas, 8 enums, constraints, índices, RLS, triggers append-only, triggers de validación temporal, triggers de cifrado, optimistic locking
- ✅ **JSON Schemas** para Request/Response de API (CrearVersion, VersionResponse, HistorialResponse, ComparacionResponse, ExportFile, ActualizacionMasiva)
- ✅ **CloudEvents Schema** para 6 eventos de dominio (AtributoVersionado, VersionRestaurada, AlertaAnomalaGenerada, AlertaTendenciaGenerada, SincronizacionCompletada, HistorialExportado)
- ✅ **Redis Data Structures** para cache, circuit breakers, distributed locks, checkpoints, secuencias
- ✅ **S3 Object Structure** para justificaciones cifradas, snapshots, deltas, LTV Archives
- ✅ **Row Level Security (RLS)** para multi-tenancy
- ✅ **Triggers append-only** para audit trail inmutable
- ✅ **Triggers de cifrado** para justificaciones (AES-256-GCM)
- ✅ **Triggers de validación temporal** para prevenir superposición de versiones
- ✅ **Optimistic locking** con campo `version`
- ✅ **Soft delete** con campos `deactivated_at` y `estado`
- ✅ **Estrategias de particionamiento** y escalabilidad
- ✅ **Data Lineage** y flujos de datos con clasificación de sensibilidad regulatoria/ética
- ✅ **Políticas de encriptación** y privacidad
- ✅ **Estrategia de migración** de esquema
- ✅ **10 ADRs** de modelado de datos específicos de UC10
- ✅ **20 riesgos** específicos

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
| `04_Initial_Domain_Model.md` (UMA-10) | **Fuente**: entidades y VOs que se mapean a tablas |
| `08_Final_Class_Design.md` (UMA-10) | **Refina**: clases concretas con atributos |
| `09_Modern_Artifacts.md` (UMA-10) | **Complementa**: Data Flow Diagrams |
| `11_UC_Specific_Security_Threats.md` (UMA-10) | **Protege**: amenazas a datos |
| `10_Privacy_Retention_LegalHold.md` (EPIC) | **Rige**: políticas de privacidad y retención |
| `02_Equine_Lifecycle_State_Model.md` (EPIC) | **Complementa**: estado del equino |
| `04_Identifier_Standards.md` (EPIC) | **Complementa**: estándares de identificación |

---

## 2. Principios de Modelado de Datos

### 2.1. Los 24 Principios

| # | Principio | Descripción | Implementación en UC10 |
|---|-----------|-------------|----------------------|
| **DM1** | **Single Source of Truth** | Cada dato tiene una única fuente autorizada | `uma.atributos_versionados` es la fuente de gestión de atributos |
| **DM2** | **Normalization (3NF)** | Minimizar redundancia | Tablas separadas para atributos, versiones, snapshots, deltas, alertas |
| **DM3** | **Immutability for Audit** | Los datos históricos no se modifican | `uma.versiones`, `uma.alertas_anomalias`, `uma.alertas_tendencias`, `uma.audit_entries` son append-only |
| **DM4** | **Soft Deletes** | Los datos no se borran físicamente | Columnas `deactivated_at` y `estado` en atributos_versionados, versiones |
| **DM5** | **Multi-Tenancy Isolation** | Datos de tenants aislados | RLS (Row Level Security) por `tenant_id` |
| **DM6** | **Encryption at Rest** | Datos sensibles cifrados | AES-256-GCM para justificaciones, snapshots, deltas |
| **DM7** | **Type Safety** | Tipos de datos estrictos | UUID, TIMESTAMPTZ, ENUMs, CHECK constraints |
| **DM8** | **Performance by Design** | Índices para queries críticos | Índices B-Tree en atributo_id, equino_id, valid_from, valid_to |
| **DM9** | **Scalability** | Diseñado para crecer | Particionamiento por `tenant_id` y `fecha` |
| **DM10** | **Privacy by Default** | Minimización de datos expuestos | Vistas con masking para perfiles públicos |
| **DM11** | **Regulatory Compliance by Design** | Cumplimiento normativo integrado | HL7 FHIR, UCUM, SENASA, Ley 14.346 |
| **DM12** | **Ethics Compliance by Design** | Ética en IA y datos sensibles integrada | GDPR Art. 5, 7, 16, 20 para justificaciones y atributos clínicos |
| **DM13** | **Clinical-Aware** | Procesos clínicos modelados explícitamente | AtributoVersionado, Version, AlertaAnomalia, AlertaTendencia |
| **DM14** | **Temporal-Aware** | Versionado y consultas "as of date" modelados | PeriodoVigencia, Version con valid_from/valid_to |
| **DM15** | **Validation-Aware** | Validaciones multi-nivel modeladas | ValidadorAtributos, RangoValido, UnidadMedida |
| **DM16** | **Async-Processing-Aware** | Procesamiento asíncrono con jobs en cola | Tablas de jobs_reintento, checkpoints |
| **DM17** | **Audit-Aware** | Auditoría inmutable modelada | AuditEntry, Version append-only |
| **DM18** | **ML-Aware** | Detección de anomalías y tendencias modelada | ConfiguracionUmbrales, PatronTendencia |
| **DM19** | **Export-Aware** | Exportación en HL7 FHIR modelada | FHIRBundle, ExportFormat |
| **DM20** | **Signature-Aware** | Firma digital para atributos críticos | FirmaDigital VO |
| **DM21** | **Optimistic Locking** | Prevención de race conditions | Campo `version` en atributos_versionados, versiones |
| **DM22** | **Snapshot-Delta Optimization** | Optimización de storage | Snapshot para primera versión, Delta para posteriores |
| **DM23** | **Graceful Fallback** | Resiliencia ante fallos externos | Estados para fallbacks (UMA-15, UMA-17, SENASA) |
| **DM24** | **History-Preservation** | Preservación de historial inmutable | Versiones con append-only |

### 2.2. Comparación: Modelo UMA-08 vs. UMA-09 vs. UMA-10

| Aspecto | UMA-08 (Multimedia) | UMA-09 (Nombres) | UMA-10 (Atributos Versionados) |
|---------|---------------------|------------------|-------------------------------|
| **Tablas principales** | `fotos` | `nombres` | **`atributos_versionados`** |
| **Tablas de audit** | 3 | 2 | **4** (versiones, alertas_anomalias, alertas_tendencias, audit_entries) |
| **Tablas de validación** | 0 | 6 | **7** (valores_atributo, unidades_medida, rangos_validos, periodos_vigencia, configuraciones_umbrales, patrones_tendencia, firmas_digitales) |
| **Tablas de procesamiento** | 3 | 2 | **4** (snapshots, deltas, fhir_bundles, export_formats) |
| **Enums** | 8 | 7 | **8** |
| **Constraints CHECK** | 35+ | 30+ | **40+** |
| **Triggers** | 18+ | 15+ | **20+** |
| **Índices** | 40+ | 35+ | **45+** |
| **Vistas** | 6 | 5 | **6** |
| **RLS Policies** | 14 | 12 | **17** |
| **Cifrado column-level** | Sí | Sí | **Sí** (justificaciones, snapshots, deltas) |
| **Circuit breaker state** | Sí | Sí | **Sí** (5 circuit breakers) |
| **Jobs de reintento** | Sí | Sí | **Sí** |
| **Checkpoints** | Sí | Sí | **Sí** |
| **ML Detection** | No | No | **Sí** (configuraciones_umbrales, patrones_tendencia) |
| **Export FHIR** | No | No | **Sí** (fhir_bundles) |
| **Temporal queries** | No | No | **Sí** ("as of date") |

---

## 3. Modelo Lógico de Datos (ERD)

### 3.1. Diagrama Entidad-Relación

```mermaid
%%{init: {'theme': 'dark'}}%%
erDiagram
    EQUINO ||--o{ ATRIBUTO_VERSIONADO : "tiene"
    ATRIBUTO_VERSIONADO ||--o{ VERSION : "tiene"
    VERSION ||--o| SNAPSHOT : "contiene"
    VERSION ||--o| DELTA : "contiene"
    ATRIBUTO_VERSIONADO ||--o{ ALERTA_ANOMALIA : "genera"
    ATRIBUTO_VERSIONADO ||--o{ ALERTA_TENDENCIA : "genera"
    ATRIBUTO_VERSIONADO ||--|| VALOR_ATRIBUTO : "contiene"
    ATRIBUTO_VERSIONADO ||--|| UNIDAD_MEDIDA : "contiene"
    ATRIBUTO_VERSIONADO ||--|| RANGO_VALIDO : "aplica"
    ATRIBUTO_VERSIONADO ||--|| PERIODO_VIGENCIA : "tiene"
    VERSION ||--|| FIRMA_DIGITAL : "firmado por"
    VERSION ||--|| JUSTIFICACION : "contiene"
    VERSION ||--|| AUDIT_ENTRY : "registrado en"
    AUDIT_ENTRY ||--|| FIRMA_HIBRIDA : "firmado con"
    ALERTA_ANOMALIA ||--|| CONFIGURACION_UMBRALES : "configurado con"
    ALERTA_TENDENCIA ||--|| PATRON_TENDENCIA : "detectado con"
    ATRIBUTO_VERSIONADO ||--o| FHIR_BUNDLE : "exporta como"
    ATRIBUTO_VERSIONADO ||--o| EXPORT_FORMAT : "exporta en"

    EQUINO {
        uuid id PK
        string did_definitivo UK
        string nombre_comun
        string estado_vital
        uuid tenant_id FK
        integer version
    }

    ATRIBUTO_VERSIONADO {
        uuid id PK
        uuid equino_id FK
        string tipo_atributo
        string nombre_atributo
        uuid valor_actual_id FK
        uuid unidad_medida_id FK
        uuid rango_valido_id FK
        uuid periodo_vigencia_id FK
        string estado
        uuid tenant_id
        integer version
        datetime deactivated_at
        datetime created_at
        datetime updated_at
    }

    VERSION {
        uuid id PK
        uuid atributo_id FK
        integer numero_version
        uuid snapshot_id FK
        uuid delta_id FK
        uuid firma_digital_id FK
        uuid justificacion_id FK
        uuid audit_entry_id FK
        datetime valid_from
        datetime valid_to
        string estado
        uuid actor_did
        uuid tenant_id
        datetime created_at
    }

    SNAPSHOT {
        uuid id PK
        jsonb valor_completo
        string unidad_medida
        datetime fecha_snapshot
        uuid tenant_id
    }

    DELTA {
        uuid id PK
        jsonb cambios
        string tipo_cambio
        datetime fecha_delta
        uuid tenant_id
    }

    ALERTA_ANOMALIA {
        uuid id PK
        uuid atributo_id FK
        uuid configuracion_umbrales_id FK
        string tipo_alerta
        string severidad
        string descripcion
        datetime fecha_deteccion
        boolean resuelta
        uuid tenant_id
        datetime created_at
    }

    ALERTA_TENDENCIA {
        uuid id PK
        uuid atributo_id FK
        uuid patron_tendencia_id FK
        string tipo_alerta
        string severidad
        string descripcion
        datetime fecha_deteccion
        boolean resuelta
        uuid tenant_id
        datetime created_at
    }

    VALOR_ATRIBUTO {
        uuid id PK
        jsonb valor
        string tipo_dato
        uuid tenant_id
    }

    UNIDAD_MEDIDA {
        uuid id PK
        string codigo_ucum
        string nombre
        string simbolo
        uuid tenant_id
    }

    RANGO_VALIDO {
        uuid id PK
        jsonb rango_minimo
        jsonb rango_maximo
        string especie
        string raza
        integer edad_minima
        integer edad_maxima
        uuid tenant_id
    }

    PERIODO_VIGENCIA {
        uuid id PK
        datetime valid_from
        datetime valid_to
        boolean es_vigente
        uuid tenant_id
    }

    FIRMA_DIGITAL {
        uuid id PK
        string algoritmo
        string valor_firma
        string certificado
        datetime fecha_firma
        uuid actor_did
        uuid tenant_id
    }

    JUSTIFICACION {
        uuid id PK
        string texto_cifrado
        integer longitud
        string checksum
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

    CONFIGURACION_UMBRALES {
        uuid id PK
        string tipo_atributo
        jsonb umbrales
        boolean activa
        uuid tenant_id
    }

    PATRON_TENDENCIA {
        uuid id PK
        string tipo_patron
        jsonb parametros
        integer ventana_dias
        boolean activo
        uuid tenant_id
    }

    FHIR_BUNDLE {
        uuid id PK
        string tipo_recurso
        jsonb contenido_fhir
        datetime fecha_generacion
        uuid tenant_id
    }

    EXPORT_FORMAT {
        uuid id PK
        string formato
        string extension
        boolean soportado
        uuid tenant_id
    }
```

### 3.2. Descripción de Entidades

| Entidad | Tipo | Descripción | Cardinalidad con AtributoVersionado | Operación en UC10 |
|---------|------|-------------|-------------------------------------|-------------------|
| **equinos** | Aggregate Root (EPIC) | Datos principales del equino (lectura + versionado) | 1 | READ + UPDATE version |
| **atributos_versionados** | Entity principal | Gestión de atributos con versionado temporal | 1 | **CRUD completo + Versionado** |
| **versiones** | Entity | Versiones individuales de atributos | 0..* | INSERT + UPDATE |
| **snapshots** | Entity | Snapshot completo de primera versión | 0..1 | INSERT |
| **deltas** | Entity | Delta desde versión anterior | 0..* | INSERT |
| **alertas_anomalias** | Entity | Alertas de cambios anómalos | 0..* | INSERT + UPDATE |
| **alertas_tendencias** | Entity | Alertas de tendencias significativas | 0..* | INSERT + UPDATE |
| **valores_atributo** | Value Object | Valor del atributo | 1 | INSERT |
| **unidades_medida** | Value Object | Unidad de medida (UCUM) | 1 | INSERT |
| **rangos_validos** | Value Object | Rango válido por especie/raza/edad | 1 | INSERT |
| **periodos_vigencia** | Value Object | Período de vigencia temporal | 1 | INSERT |
| **firmas_digitales** | Value Object | Firma digital del veterinario | 0..1 | INSERT |
| **justificaciones** | Value Object | Justificación cifrada del cambio | 0..1 | INSERT |
| **audit_entries** | Value Object (append-only) | Entrada de audit trail inmutable | 0..* | INSERT (append-only) |
| **firmas_hibridas** | Value Object | Firma PQC + LTV | 0..* | INSERT |
| **configuraciones_umbrales** | Value Object | Configuración de umbrales para alertas | 0..1 | INSERT + UPDATE |
| **patrones_tendencia** | Value Object | Patrones de tendencia para detección | 0..1 | INSERT |
| **fhir_bundles** | Value Object | Bundle FHIR para exportación | 0..* | INSERT |
| **export_formats** | Value Object | Formatos de exportación soportados | 0..* | INSERT |

### 3.3. Value Objects (Embedded en Tablas)

| Value Object | Tabla | Columna | Tipo | Descripción |
|--------------|-------|---------|------|-------------|
| **ValorAtributo** | atributos_versionados | valor_actual_id | UUID FK | Referencia a valor actual |
| **UnidadMedida** | atributos_versionados | unidad_medida_id | UUID FK | Referencia a unidad UCUM |
| **RangoValido** | atributos_versionados | rango_valido_id | UUID FK | Referencia a rango válido |
| **PeriodoVigencia** | atributos_versionados | periodo_vigencia_id | UUID FK | Referencia a período de vigencia |
| **FirmaDigital** | versiones | firma_digital_id | UUID FK | Referencia a firma digital |
| **Justificacion** | versiones | justificacion_id | UUID FK | Referencia a justificación |
| **AuditEntry** | versiones | audit_entry_id | UUID FK | Referencia a audit entry |
| **FirmaHibrida** | audit_entries | firma_pqc | JSONB | Firma PQC + LTV |
| **ConfiguracionUmbrales** | alertas_anomalias | configuracion_umbrales_id | UUID FK | Referencia a configuración de umbrales |
| **PatronTendencia** | alertas_tendencias | patron_tendencia_id | UUID FK | Referencia a patrón de tendencia |
| **FHIRBundle** | fhir_bundles | (tabla) | Tabla | Bundle FHIR para exportación |
| **ExportFormat** | export_formats | (tabla) | Tabla | Formatos de exportación soportados |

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

-- NUEVAS enumeraciones para UC10
CREATE TYPE uma.tipo_atributo_enum AS ENUM (
    'Peso',
    'AlturaCruz',
    'CondicionCorporal',
    'TemperaturaCorporal',
    'FrecuenciaCardiaca',
    'FrecuenciaRespiratoria',
    'EstadoReproductivo',
    'RendimientoDeportivo',
    'Temperamento',
    'TratamientoActivo',
    'UbicacionActual',
    'DietaActual'
);

CREATE TYPE uma.estado_version_enum AS ENUM (
    'Borrador',
    'Vigente',
    'Cerrada',
    'Restaurada',
    'Invalidada'
);

CREATE TYPE uma.tipo_alerta_enum AS ENUM (
    'CambioAnomalo',
    'TendenciaSignificativa'
);

CREATE TYPE uma.severidad_alerta_enum AS ENUM (
    'Baja',
    'Media',
    'Alta',
    'Critica'
);

CREATE TYPE uma.unidad_medida_enum AS ENUM (
    'kg',
    'lb',
    'cm',
    'in',
    'Cel',
    'degF',
    'bpm',
    'rpm',
    'score',
    'Henneke'
);

CREATE TYPE uma.formato_exportacion_enum AS ENUM (
    'PDF',
    'JSON',
    'HL7_FHIR'
);

CREATE TYPE uma.tipo_sincronizacion_enum AS ENUM (
    'UMA15',
    'UMA17',
    'SENASA'
);

CREATE TYPE uma.estado_sincronizacion_enum AS ENUM (
    'Pendiente',
    'EnProceso',
    'Completada',
    'Fallida',
    'Bufferizada'
);
```

### 4.2. Tabla Principal: `uma.atributos_versionados` (CRUD Completo + Versionado)

```sql
-- Tabla principal de atributos versionados
CREATE TABLE uma.atributos_versionados (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    equino_id UUID NOT NULL REFERENCES uma.equinos(id),
    tipo_atributo uma.tipo_atributo_enum NOT NULL,
    nombre_atributo VARCHAR(100) NOT NULL,
    valor_actual_id UUID NOT NULL REFERENCES uma.valores_atributo(id),
    unidad_medida_id UUID NOT NULL REFERENCES uma.unidades_medida(id),
    rango_valido_id UUID NOT NULL REFERENCES uma.rangos_validos(id),
    periodo_vigencia_id UUID NOT NULL REFERENCES uma.periodos_vigencia(id),
    estado VARCHAR(50) NOT NULL DEFAULT 'Activo',
    tenant_id UUID NOT NULL,
    version INTEGER NOT NULL DEFAULT 1,
    deactivated_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de atributo
    CONSTRAINT chk_atributos_estado CHECK (
        estado IN ('Activo', 'Desactivado', 'PendienteValidacion')
    ),
    
    -- Constraints de soft delete
    CONSTRAINT chk_atributos_soft_delete CHECK (
        (deactivated_at IS NULL AND estado != 'Desactivado') OR
        (deactivated_at IS NOT NULL AND estado = 'Desactivado')
    ),
    
    -- Constraints de tenant
    CONSTRAINT chk_atributos_tenant CHECK (
        tenant_id IS NOT NULL
    ),
    
    -- Constraint de unicidad por equino y tipo de atributo
    CONSTRAINT uk_atributos_equino_tipo UNIQUE (equino_id, tipo_atributo) WHERE estado = 'Activo'
);

-- Índices críticos para UC10
CREATE INDEX idx_atributos_equino ON uma.atributos_versionados(equino_id);
CREATE INDEX idx_atributos_tipo ON uma.atributos_versionados(tipo_atributo);
CREATE INDEX idx_atributos_estado ON uma.atributos_versionados(estado);
CREATE INDEX idx_atributos_tenant ON uma.atributos_versionados(tenant_id);
CREATE INDEX idx_atributos_valor ON uma.atributos_versionados(valor_actual_id);
CREATE INDEX idx_atributos_unidad ON uma.atributos_versionados(unidad_medida_id);
CREATE INDEX idx_atributos_rango ON uma.atributos_versionados(rango_valido_id);
CREATE INDEX idx_atributos_periodo ON uma.atributos_versionados(periodo_vigencia_id);
CREATE INDEX idx_atributos_fecha ON uma.atributos_versionados(created_at DESC);
CREATE INDEX idx_atributos_activos ON uma.atributos_versionados(estado) WHERE deactivated_at IS NULL AND estado = 'Activo';
CREATE INDEX idx_atributos_desactivados ON uma.atributos_versionados(estado) WHERE deactivated_at IS NOT NULL;

-- Trigger para updated_at
CREATE OR REPLACE FUNCTION uma.update_atributos_updated_at()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER atributos_updated_at
    BEFORE UPDATE ON uma.atributos_versionados
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_atributos_updated_at();

-- Trigger para validar transiciones de estado
CREATE OR REPLACE FUNCTION uma.validar_transicion_estado_atributo()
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

CREATE TRIGGER atributos_validar_transicion_estado
    BEFORE UPDATE OF estado ON uma.atributos_versionados
    FOR EACH ROW
    WHEN (OLD.estado IS DISTINCT FROM NEW.estado)
    EXECUTE FUNCTION uma.validar_transicion_estado_atributo();

-- Trigger para optimistic locking
CREATE OR REPLACE FUNCTION uma.validar_optimistic_locking_atributos()
RETURNS TRIGGER AS $$
BEGIN
    IF NEW.version <= OLD.version THEN
        RAISE EXCEPTION 'Optimistic locking conflict: expected version > %, got %', OLD.version, NEW.version;
    END IF;
    
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER atributos_optimistic_locking
    BEFORE UPDATE ON uma.atributos_versionados
    FOR EACH ROW
    WHEN (OLD.version IS DISTINCT FROM NEW.version)
    EXECUTE FUNCTION uma.validar_optimistic_locking_atributos();

-- RLS
ALTER TABLE uma.atributos_versionados ENABLE ROW LEVEL SECURITY;
CREATE POLICY atributos_tenant_isolation ON uma.atributos_versionados
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT, UPDATE ON uma.atributos_versionados TO uma_app_role;
REVOKE DELETE ON uma.atributos_versionados FROM uma_app_role; -- Solo soft delete
```

### 4.3. Tabla Nueva: `uma.versiones` (Append-Only)

```sql
-- Tabla de versiones de atributos (append-only)
CREATE TABLE uma.versiones (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    atributo_id UUID NOT NULL REFERENCES uma.atributos_versionados(id) ON DELETE CASCADE,
    numero_version INTEGER NOT NULL,
    snapshot_id UUID REFERENCES uma.snapshots(id),
    delta_id UUID REFERENCES uma.deltas(id),
    firma_digital_id UUID REFERENCES uma.firmas_digitales(id),
    justificacion_id UUID REFERENCES uma.justificaciones(id),
    audit_entry_id UUID NOT NULL REFERENCES uma.audit_entries(id),
    valid_from TIMESTAMPTZ NOT NULL,
    valid_to TIMESTAMPTZ,
    estado uma.estado_version_enum NOT NULL DEFAULT 'Vigente',
    actor_did VARCHAR(255) NOT NULL,
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de version
    CONSTRAINT chk_versiones_estado CHECK (
        estado IN ('Borrador', 'Vigente', 'Cerrada', 'Restaurada', 'Invalidada')
    ),
    CONSTRAINT chk_versiones_numero CHECK (
        numero_version >= 1
    ),
    CONSTRAINT chk_versiones_valid_from CHECK (
        valid_from <= NOW()
    ),
    CONSTRAINT chk_versiones_valid_to CHECK (
        valid_to IS NULL OR valid_to > valid_from
    ),
    CONSTRAINT chk_versiones_actor_did CHECK (
        actor_did ~ '^did:hayate:'
    ),
    
    -- Constraint de unicidad para versión vigente
    CONSTRAINT uk_versiones_vigente UNIQUE (atributo_id) WHERE estado = 'Vigente' AND valid_to IS NULL
);

-- Índices
CREATE INDEX idx_versiones_atributo ON uma.versiones(atributo_id);
CREATE INDEX idx_versiones_numero ON uma.versiones(numero_version);
CREATE INDEX idx_versiones_estado ON uma.versiones(estado);
CREATE INDEX idx_versiones_valid_from ON uma.versiones(valid_from);
CREATE INDEX idx_versiones_valid_to ON uma.versiones(valid_to);
CREATE INDEX idx_versiones_actor ON uma.versiones(actor_did);
CREATE INDEX idx_versiones_tenant ON uma.versiones(tenant_id);
CREATE INDEX idx_versiones_vigentes ON uma.versiones(estado) WHERE estado = 'Vigente' AND valid_to IS NULL;

-- Triggers para prevenir modificaciones (append-only)
CREATE OR REPLACE FUNCTION uma.prevent_versiones_update()
RETURNS TRIGGER AS $$
BEGIN
    RAISE EXCEPTION 'No se permite modificar versiones. Tabla es append-only.';
    RETURN NULL;
END;
$$ language 'plpgsql';

CREATE TRIGGER versiones_no_update
    BEFORE UPDATE ON uma.versiones
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_versiones_update();

CREATE TRIGGER versiones_no_delete
    BEFORE DELETE ON uma.versiones
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_versiones_update();

-- Trigger para validar no superposición temporal
CREATE OR REPLACE FUNCTION uma.validar_no_superposicion()
RETURNS TRIGGER AS $$
DECLARE
    superposicion BOOLEAN;
BEGIN
    SELECT EXISTS(
        SELECT 1 FROM uma.versiones
        WHERE atributo_id = NEW.atributo_id
        AND id != NEW.id
        AND estado = 'Vigente'
        AND (
            (NEW.valid_to IS NULL AND valid_to IS NULL) OR
            (NEW.valid_from < COALESCE(valid_to, 'infinity') AND COALESCE(NEW.valid_to, 'infinity') > valid_from)
        )
    ) INTO superposicion;
    
    IF superposicion THEN
        RAISE EXCEPTION 'Superposición temporal detectada para atributo %', NEW.atributo_id;
    END IF;
    
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER versiones_validar_no_superposicion
    BEFORE INSERT OR UPDATE ON uma.versiones
    FOR EACH ROW
    EXECUTE FUNCTION uma.validar_no_superposicion();

-- RLS
ALTER TABLE uma.versiones ENABLE ROW LEVEL SECURITY;
CREATE POLICY versiones_tenant_isolation ON uma.versiones
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants (append-only)
REVOKE UPDATE, DELETE ON uma.versiones FROM PUBLIC;
GRANT INSERT, SELECT ON uma.versiones TO uma_app_role;
GRANT SELECT ON uma.versiones TO uma_audit_role;
```

### 4.4. Tabla Nueva: `uma.snapshots`

```sql
-- Tabla de snapshots de primera versión
CREATE TABLE uma.snapshots (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    valor_completo JSONB NOT NULL,
    unidad_medida VARCHAR(50) NOT NULL,
    fecha_snapshot TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de snapshot
    CONSTRAINT chk_snapshots_valor CHECK (
        jsonb_typeof(valor_completo) = 'object'
    ),
    CONSTRAINT chk_snapshots_unidad CHECK (
        LENGTH(unidad_medida) > 0
    ),
    CONSTRAINT chk_snapshots_fecha CHECK (
        fecha_snapshot <= NOW()
    )
);

-- Índices
CREATE INDEX idx_snapshots_tenant ON uma.snapshots(tenant_id);
CREATE INDEX idx_snapshots_fecha ON uma.snapshots(fecha_snapshot DESC);

-- RLS
ALTER TABLE uma.snapshots ENABLE ROW LEVEL SECURITY;
CREATE POLICY snapshots_tenant_isolation ON uma.snapshots
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT ON uma.snapshots TO uma_app_role;
REVOKE UPDATE, DELETE ON uma.snapshots FROM uma_app_role;
```

### 4.5. Tabla Nueva: `uma.deltas`

```sql
-- Tabla de deltas de versiones posteriores
CREATE TABLE uma.deltas (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    cambios JSONB NOT NULL,
    tipo_cambio VARCHAR(50) NOT NULL,
    fecha_delta TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de delta
    CONSTRAINT chk_deltas_cambios CHECK (
        jsonb_typeof(cambios) = 'object'
    ),
    CONSTRAINT chk_deltas_tipo CHECK (
        tipo_cambio IN ('Modificacion', 'Restauracion')
    ),
    CONSTRAINT chk_deltas_fecha CHECK (
        fecha_delta <= NOW()
    )
);

-- Índices
CREATE INDEX idx_deltas_tenant ON uma.deltas(tenant_id);
CREATE INDEX idx_deltas_tipo ON uma.deltas(tipo_cambio);
CREATE INDEX idx_deltas_fecha ON uma.deltas(fecha_delta DESC);
CREATE INDEX idx_deltas_cambios ON uma.deltas USING GIN (cambios);

-- RLS
ALTER TABLE uma.deltas ENABLE ROW LEVEL SECURITY;
CREATE POLICY deltas_tenant_isolation ON uma.deltas
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT ON uma.deltas TO uma_app_role;
REVOKE UPDATE, DELETE ON uma.deltas FROM uma_app_role;
```

### 4.6. Tabla Nueva: `uma.alertas_anomalias` (Append-Only)

```sql
-- Tabla de alertas de anomalías (append-only)
CREATE TABLE uma.alertas_anomalias (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    atributo_id UUID NOT NULL REFERENCES uma.atributos_versionados(id) ON DELETE CASCADE,
    configuracion_umbrales_id UUID NOT NULL REFERENCES uma.configuraciones_umbrales(id),
    tipo_alerta uma.tipo_alerta_enum NOT NULL,
    severidad uma.severidad_alerta_enum NOT NULL,
    descripcion TEXT NOT NULL,
    fecha_deteccion TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    resuelta BOOLEAN NOT NULL DEFAULT FALSE,
    fecha_resolucion TIMESTAMPTZ,
    actor_did_resolucion VARCHAR(255),
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de alerta
    CONSTRAINT chk_alertas_anomalias_tipo CHECK (
        tipo_alerta = 'CambioAnomalo'
    ),
    CONSTRAINT chk_alertas_anomalias_severidad CHECK (
        severidad IN ('Baja', 'Media', 'Alta', 'Critica')
    ),
    CONSTRAINT chk_alertas_anomalias_descripcion CHECK (
        LENGTH(descripcion) > 0
    ),
    CONSTRAINT chk_alertas_anomalias_fecha CHECK (
        fecha_deteccion <= NOW()
    ),
    CONSTRAINT chk_alertas_anomalias_resolucion CHECK (
        (resuelta = TRUE AND fecha_resolucion IS NOT NULL AND actor_did_resolucion IS NOT NULL) OR
        (resuelta = FALSE AND fecha_resolucion IS NULL AND actor_did_resolucion IS NULL)
    )
);

-- Índices
CREATE INDEX idx_alertas_anomalias_atributo ON uma.alertas_anomalias(atributo_id);
CREATE INDEX idx_alertas_anomalias_configuracion ON uma.alertas_anomalias(configuracion_umbrales_id);
CREATE INDEX idx_alertas_anomalias_tipo ON uma.alertas_anomalias(tipo_alerta);
CREATE INDEX idx_alertas_anomalias_severidad ON uma.alertas_anomalias(severidad);
CREATE INDEX idx_alertas_anomalias_resuelta ON uma.alertas_anomalias(resuelta) WHERE resuelta = FALSE;
CREATE INDEX idx_alertas_anomalias_fecha ON uma.alertas_anomalias(fecha_deteccion DESC);
CREATE INDEX idx_alertas_anomalias_tenant ON uma.alertas_anomalias(tenant_id);

-- Triggers para prevenir modificaciones (append-only)
CREATE TRIGGER alertas_anomalias_no_update
    BEFORE UPDATE ON uma.alertas_anomalias
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_alertas_update();

CREATE TRIGGER alertas_anomalias_no_delete
    BEFORE DELETE ON uma.alertas_anomalias
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_alertas_update();

-- RLS
ALTER TABLE uma.alertas_anomalias ENABLE ROW LEVEL SECURITY;
CREATE POLICY alertas_anomalias_tenant_isolation ON uma.alertas_anomalias
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants (append-only)
REVOKE UPDATE, DELETE ON uma.alertas_anomalias FROM PUBLIC;
GRANT INSERT, SELECT ON uma.alertas_anomalias TO uma_app_role;
GRANT SELECT ON uma.alertas_anomalias TO uma_audit_role;
```

### 4.7. Tabla Nueva: `uma.alertas_tendencias` (Append-Only)

```sql
-- Tabla de alertas de tendencias (append-only)
CREATE TABLE uma.alertas_tendencias (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    atributo_id UUID NOT NULL REFERENCES uma.atributos_versionados(id) ON DELETE CASCADE,
    patron_tendencia_id UUID NOT NULL REFERENCES uma.patrones_tendencia(id),
    tipo_alerta uma.tipo_alerta_enum NOT NULL,
    severidad uma.severidad_alerta_enum NOT NULL,
    descripcion TEXT NOT NULL,
    fecha_deteccion TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    resuelta BOOLEAN NOT NULL DEFAULT FALSE,
    fecha_resolucion TIMESTAMPTZ,
    actor_did_resolucion VARCHAR(255),
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de alerta
    CONSTRAINT chk_alertas_tendencias_tipo CHECK (
        tipo_alerta = 'TendenciaSignificativa'
    ),
    CONSTRAINT chk_alertas_tendencias_severidad CHECK (
        severidad IN ('Baja', 'Media', 'Alta', 'Critica')
    ),
    CONSTRAINT chk_alertas_tendencias_descripcion CHECK (
        LENGTH(descripcion) > 0
    ),
    CONSTRAINT chk_alertas_tendencias_fecha CHECK (
        fecha_deteccion <= NOW()
    ),
    CONSTRAINT chk_alertas_tendencias_resolucion CHECK (
        (resuelta = TRUE AND fecha_resolucion IS NOT NULL AND actor_did_resolucion IS NOT NULL) OR
        (resuelta = FALSE AND fecha_resolucion IS NULL AND actor_did_resolucion IS NULL)
    )
);

-- Índices
CREATE INDEX idx_alertas_tendencias_atributo ON uma.alertas_tendencias(atributo_id);
CREATE INDEX idx_alertas_tendencias_patron ON uma.alertas_tendencias(patron_tendencia_id);
CREATE INDEX idx_alertas_tendencias_tipo ON uma.alertas_tendencias(tipo_alerta);
CREATE INDEX idx_alertas_tendencias_severidad ON uma.alertas_tendencias(severidad);
CREATE INDEX idx_alertas_tendencias_resuelta ON uma.alertas_tendencias(resuelta) WHERE resuelta = FALSE;
CREATE INDEX idx_alertas_tendencias_fecha ON uma.alertas_tendencias(fecha_deteccion DESC);
CREATE INDEX idx_alertas_tendencias_tenant ON uma.alertas_tendencias(tenant_id);

-- Triggers para prevenir modificaciones (append-only)
CREATE TRIGGER alertas_tendencias_no_update
    BEFORE UPDATE ON uma.alertas_tendencias
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_alertas_update();

CREATE TRIGGER alertas_tendencias_no_delete
    BEFORE DELETE ON uma.alertas_tendencias
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_alertas_update();

-- RLS
ALTER TABLE uma.alertas_tendencias ENABLE ROW LEVEL SECURITY;
CREATE POLICY alertas_tendencias_tenant_isolation ON uma.alertas_tendencias
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants (append-only)
REVOKE UPDATE, DELETE ON uma.alertas_tendencias FROM PUBLIC;
GRANT INSERT, SELECT ON uma.alertas_tendencias TO uma_app_role;
GRANT SELECT ON uma.alertas_tendencias TO uma_audit_role;
```

### 4.8. Tabla Nueva: `uma.valores_atributo`

```sql
-- Tabla de valores de atributos
CREATE TABLE uma.valores_atributo (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    valor JSONB NOT NULL,
    tipo_dato VARCHAR(50) NOT NULL,
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de valor
    CONSTRAINT chk_valores_tipo CHECK (
        tipo_dato IN ('Numerico', 'Texto', 'Enumerado', 'Geoespacial')
    ),
    CONSTRAINT chk_valores_valor CHECK (
        jsonb_typeof(valor) != 'null'
    )
);

-- Índices
CREATE INDEX idx_valores_tipo ON uma.valores_atributo(tipo_dato);
CREATE INDEX idx_valores_tenant ON uma.valores_atributo(tenant_id);
CREATE INDEX idx_valores_valor ON uma.valores_atributo USING GIN (valor);

-- RLS
ALTER TABLE uma.valores_atributo ENABLE ROW LEVEL SECURITY;
CREATE POLICY valores_tenant_isolation ON uma.valores_atributo
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT ON uma.valores_atributo TO uma_app_role;
REVOKE UPDATE, DELETE ON uma.valores_atributo FROM uma_app_role;
```

### 4.9. Tabla Nueva: `uma.unidades_medida`

```sql
-- Tabla de unidades de medida (UCUM)
CREATE TABLE uma.unidades_medida (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    codigo_ucum VARCHAR(20) NOT NULL,
    nombre VARCHAR(100) NOT NULL,
    simbolo VARCHAR(20) NOT NULL,
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de unidad
    CONSTRAINT chk_unidades_codigo CHECK (
        LENGTH(codigo_ucum) > 0
    ),
    CONSTRAINT chk_unidades_nombre CHECK (
        LENGTH(nombre) > 0
    ),
    CONSTRAINT chk_unidades_simbolo CHECK (
        LENGTH(simbolo) > 0
    ),
    CONSTRAINT uk_unidades_codigo_tenant UNIQUE (codigo_ucum, tenant_id)
);

-- Índices
CREATE INDEX idx_unidades_codigo ON uma.unidades_medida(codigo_ucum);
CREATE INDEX idx_unidades_tenant ON uma.unidades_medida(tenant_id);

-- RLS
ALTER TABLE uma.unidades_medida ENABLE ROW LEVEL SECURITY;
CREATE POLICY unidades_tenant_isolation ON uma.unidades_medida
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT ON uma.unidades_medida TO uma_app_role;
REVOKE UPDATE, DELETE ON uma.unidades_medida FROM uma_app_role;

-- Insertar unidades UCUM estándar
INSERT INTO uma.unidades_medida (codigo_ucum, nombre, simbolo, tenant_id) VALUES
    ('kg', 'Kilogramo', 'kg', '00000000-0000-0000-0000-000000000000'),
    ('[lb_av]', 'Libra avoirdupois', 'lb', '00000000-0000-0000-0000-000000000000'),
    ('cm', 'Centímetro', 'cm', '00000000-0000-0000-0000-000000000000'),
    ('[in_i]', 'Pulgada internacional', 'in', '00000000-0000-0000-0000-000000000000'),
    ('Cel', 'Grado Celsius', '°C', '00000000-0000-0000-0000-000000000000'),
    ('[degF]', 'Grado Fahrenheit', '°F', '00000000-0000-0000-0000-000000000000'),
    ('/min', 'Por minuto', '/min', '00000000-0000-0000-0000-000000000000'),
    ('{score}', 'Puntuación', 'score', '00000000-0000-0000-0000-000000000000');
```

### 4.10. Tabla Nueva: `uma.rangos_validos`

```sql
-- Tabla de rangos válidos por especie/raza/edad
CREATE TABLE uma.rangos_validos (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tipo_atributo uma.tipo_atributo_enum NOT NULL,
    rango_minimo JSONB NOT NULL,
    rango_maximo JSONB NOT NULL,
    especie VARCHAR(50) NOT NULL DEFAULT 'Equino',
    raza VARCHAR(100),
    edad_minima INTEGER NOT NULL DEFAULT 0,
    edad_maxima INTEGER NOT NULL DEFAULT 999,
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de rango
    CONSTRAINT chk_rangos_tipo CHECK (
        LENGTH(tipo_atributo::text) > 0
    ),
    CONSTRAINT chk_rangos_minimo CHECK (
        jsonb_typeof(rango_minimo) != 'null'
    ),
    CONSTRAINT chk_rangos_maximo CHECK (
        jsonb_typeof(rango_maximo) != 'null'
    ),
    CONSTRAINT chk_rangos_especie CHECK (
        LENGTH(especie) > 0
    ),
    CONSTRAINT chk_rangos_edad CHECK (
        edad_minima >= 0 AND edad_maxima >= edad_minima
    )
);

-- Índices
CREATE INDEX idx_rangos_tipo ON uma.rangos_validos(tipo_atributo);
CREATE INDEX idx_rangos_especie ON uma.rangos_validos(especie);
CREATE INDEX idx_rangos_raza ON uma.rangos_validos(raza);
CREATE INDEX idx_rangos_edad ON uma.rangos_validos(edad_minima, edad_maxima);
CREATE INDEX idx_rangos_tenant ON uma.rangos_validos(tenant_id);
CREATE INDEX idx_rangos_minimo ON uma.rangos_validos USING GIN (rango_minimo);
CREATE INDEX idx_rangos_maximo ON uma.rangos_validos USING GIN (rango_maximo);

-- Trigger para updated_at
CREATE TRIGGER rangos_updated_at
    BEFORE UPDATE ON uma.rangos_validos
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_atributos_updated_at();

-- RLS
ALTER TABLE uma.rangos_validos ENABLE ROW LEVEL SECURITY;
CREATE POLICY rangos_tenant_isolation ON uma.rangos_validos
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT, UPDATE ON uma.rangos_validos TO uma_app_role;
REVOKE DELETE ON uma.rangos_validos FROM uma_app_role;
```

### 4.11. Tabla Nueva: `uma.periodos_vigencia`

```sql
-- Tabla de períodos de vigencia
CREATE TABLE uma.periodos_vigencia (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    valid_from TIMESTAMPTZ NOT NULL,
    valid_to TIMESTAMPTZ,
    es_vigente BOOLEAN NOT NULL DEFAULT TRUE,
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de período
    CONSTRAINT chk_periodos_valid_from CHECK (
        valid_from <= NOW()
    ),
    CONSTRAINT chk_periodos_valid_to CHECK (
        valid_to IS NULL OR valid_to > valid_from
    ),
    CONSTRAINT chk_periodos_vigencia CHECK (
        es_vigente = (valid_to IS NULL OR valid_to > NOW())
    )
);

-- Índices
CREATE INDEX idx_periodos_valid_from ON uma.periodos_vigencia(valid_from);
CREATE INDEX idx_periodos_valid_to ON uma.periodos_vigencia(valid_to);
CREATE INDEX idx_periodos_vigente ON uma.periodos_vigencia(es_vigente) WHERE es_vigente = TRUE;
CREATE INDEX idx_periodos_tenant ON uma.periodos_vigencia(tenant_id);

-- RLS
ALTER TABLE uma.periodos_vigencia ENABLE ROW LEVEL SECURITY;
CREATE POLICY periodos_tenant_isolation ON uma.periodos_vigencia
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT ON uma.periodos_vigencia TO uma_app_role;
REVOKE UPDATE, DELETE ON uma.periodos_vigencia FROM uma_app_role;
```

### 4.12. Tabla Nueva: `uma.firmas_digitales`

```sql
-- Tabla de firmas digitales
CREATE TABLE uma.firmas_digitales (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    algoritmo VARCHAR(50) NOT NULL,
    valor_firma TEXT NOT NULL,
    certificado TEXT NOT NULL,
    fecha_firma TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    actor_did VARCHAR(255) NOT NULL,
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de firma
    CONSTRAINT chk_firmas_algoritmo CHECK (
        algoritmo IN ('Ed25519', 'ML-DSA-65')
    ),
    CONSTRAINT chk_firmas_valor CHECK (
        LENGTH(valor_firma) > 0
    ),
    CONSTRAINT chk_firmas_certificado CHECK (
        LENGTH(certificado) > 0
    ),
    CONSTRAINT chk_firmas_fecha CHECK (
        fecha_firma <= NOW()
    ),
    CONSTRAINT chk_firmas_actor_did CHECK (
        actor_did ~ '^did:hayate:'
    )
);

-- Índices
CREATE INDEX idx_firmas_algoritmo ON uma.firmas_digitales(algoritmo);
CREATE INDEX idx_firmas_actor ON uma.firmas_digitales(actor_did);
CREATE INDEX idx_firmas_fecha ON uma.firmas_digitales(fecha_firma DESC);
CREATE INDEX idx_firmas_tenant ON uma.firmas_digitales(tenant_id);

-- RLS
ALTER TABLE uma.firmas_digitales ENABLE ROW LEVEL SECURITY;
CREATE POLICY firmas_tenant_isolation ON uma.firmas_digitales
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT ON uma.firmas_digitales TO uma_app_role;
REVOKE UPDATE, DELETE ON uma.firmas_digitales FROM uma_app_role;
```

### 4.13. Tabla Nueva: `uma.justificaciones` (Cifrado Automático)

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
    CONSTRAINT chk_justificaciones_longitud CHECK (
        longitud >= 30 AND longitud <= 1000
    ),
    CONSTRAINT chk_justificaciones_checksum CHECK (
        LENGTH(checksum) = 64
    ),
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

-- Grants (acceso restringido por GDPR Art. 5, 7)
REVOKE UPDATE, DELETE ON uma.justificaciones FROM PUBLIC;
GRANT INSERT, SELECT ON uma.justificaciones TO uma_app_role;
GRANT SELECT ON uma.justificaciones TO uma_dpo_role;
```

### 4.14. Tabla Nueva: `uma.configuraciones_umbrales`

```sql
-- Tabla de configuraciones de umbrales para detección de anomalías
CREATE TABLE uma.configuraciones_umbrales (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tipo_atributo uma.tipo_atributo_enum NOT NULL,
    umbrales JSONB NOT NULL,
    activa BOOLEAN NOT NULL DEFAULT TRUE,
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de configuracion
    CONSTRAINT chk_configuraciones_tipo CHECK (
        LENGTH(tipo_atributo::text) > 0
    ),
    CONSTRAINT chk_configuraciones_umbrales CHECK (
        jsonb_typeof(umbrales) = 'object'
    )
);

-- Índices
CREATE INDEX idx_configuraciones_tipo ON uma.configuraciones_umbrales(tipo_atributo);
CREATE INDEX idx_configuraciones_activa ON uma.configuraciones_umbrales(activa) WHERE activa = TRUE;
CREATE INDEX idx_configuraciones_tenant ON uma.configuraciones_umbrales(tenant_id);
CREATE INDEX idx_configuraciones_umbrales ON uma.configuraciones_umbrales USING GIN (umbrales);

-- Trigger para updated_at
CREATE TRIGGER configuraciones_updated_at
    BEFORE UPDATE ON uma.configuraciones_umbrales
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_atributos_updated_at();

-- RLS
ALTER TABLE uma.configuraciones_umbrales ENABLE ROW LEVEL SECURITY;
CREATE POLICY configuraciones_tenant_isolation ON uma.configuraciones_umbrales
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT, UPDATE ON uma.configuraciones_umbrales TO uma_app_role;
REVOKE DELETE ON uma.configuraciones_umbrales FROM uma_app_role;
```

### 4.15. Tabla Nueva: `uma.patrones_tendencia`

```sql
-- Tabla de patrones de tendencia para detección
CREATE TABLE uma.patrones_tendencia (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tipo_patron VARCHAR(50) NOT NULL,
    parametros JSONB NOT NULL,
    ventana_dias INTEGER NOT NULL DEFAULT 30,
    activo BOOLEAN NOT NULL DEFAULT TRUE,
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de patron
    CONSTRAINT chk_patrones_tipo CHECK (
        tipo_patron IN ('PerdidaSostenida', 'GananciaSostenida', 'Oscilacion')
    ),
    CONSTRAINT chk_patrones_parametros CHECK (
        jsonb_typeof(parametros) = 'object'
    ),
    CONSTRAINT chk_patrones_ventana CHECK (
        ventana_dias >= 1
    )
);

-- Índices
CREATE INDEX idx_patrones_tipo ON uma.patrones_tendencia(tipo_patron);
CREATE INDEX idx_patrones_activo ON uma.patrones_tendencia(activo) WHERE activo = TRUE;
CREATE INDEX idx_patrones_tenant ON uma.patrones_tendencia(tenant_id);
CREATE INDEX idx_patrones_parametros ON uma.patrones_tendencia USING GIN (parametros);

-- Trigger para updated_at
CREATE TRIGGER patrones_updated_at
    BEFORE UPDATE ON uma.patrones_tendencia
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_atributos_updated_at();

-- RLS
ALTER TABLE uma.patrones_tendencia ENABLE ROW LEVEL SECURITY;
CREATE POLICY patrones_tenant_isolation ON uma.patrones_tendencia
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT, UPDATE ON uma.patrones_tendencia TO uma_app_role;
REVOKE DELETE ON uma.patrones_tendencia FROM uma_app_role;
```

### 4.16. Tabla Nueva: `uma.fhir_bundles`

```sql
-- Tabla de bundles FHIR para exportación
CREATE TABLE uma.fhir_bundles (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tipo_recurso VARCHAR(50) NOT NULL DEFAULT 'Observation',
    contenido_fhir JSONB NOT NULL,
    fecha_generacion TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de FHIR
    CONSTRAINT chk_fhir_tipo CHECK (
        tipo_recurso IN ('Observation', 'Bundle', 'Patient')
    ),
    CONSTRAINT chk_fhir_contenido CHECK (
        jsonb_typeof(contenido_fhir) = 'object'
    ),
    CONSTRAINT chk_fhir_fecha CHECK (
        fecha_generacion <= NOW()
    )
);

-- Índices
CREATE INDEX idx_fhir_tipo ON uma.fhir_bundles(tipo_recurso);
CREATE INDEX idx_fhir_fecha ON uma.fhir_bundles(fecha_generacion DESC);
CREATE INDEX idx_fhir_tenant ON uma.fhir_bundles(tenant_id);
CREATE INDEX idx_fhir_contenido ON uma.fhir_bundles USING GIN (contenido_fhir);

-- RLS
ALTER TABLE uma.fhir_bundles ENABLE ROW LEVEL SECURITY;
CREATE POLICY fhir_bundles_tenant_isolation ON uma.fhir_bundles
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT ON uma.fhir_bundles TO uma_app_role;
REVOKE UPDATE, DELETE ON uma.fhir_bundles FROM uma_app_role;
```

### 4.17. Tabla Nueva: `uma.export_formats`

```sql
-- Tabla de formatos de exportación soportados
CREATE TABLE uma.export_formats (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    formato uma.formato_exportacion_enum NOT NULL,
    extension VARCHAR(10) NOT NULL,
    soportado BOOLEAN NOT NULL DEFAULT TRUE,
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de formato
    CONSTRAINT chk_formatos_formato CHECK (
        formato IN ('PDF', 'JSON', 'HL7_FHIR')
    ),
    CONSTRAINT chk_formatos_extension CHECK (
        LENGTH(extension) > 0
    ),
    CONSTRAINT uk_formatos_formato_tenant UNIQUE (formato, tenant_id)
);

-- Índices
CREATE INDEX idx_formatos_formato ON uma.export_formats(formato);
CREATE INDEX idx_formatos_soportado ON uma.export_formats(soportado) WHERE soportado = TRUE;
CREATE INDEX idx_formatos_tenant ON uma.export_formats(tenant_id);

-- Trigger para updated_at
CREATE TRIGGER formatos_updated_at
    BEFORE UPDATE ON uma.export_formats
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_atributos_updated_at();

-- RLS
ALTER TABLE uma.export_formats ENABLE ROW LEVEL SECURITY;
CREATE POLICY formatos_tenant_isolation ON uma.export_formats
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT, UPDATE ON uma.export_formats TO uma_app_role;
REVOKE DELETE ON uma.export_formats FROM uma_app_role;

-- Insertar formatos soportados
INSERT INTO uma.export_formats (formato, extension, soportado, tenant_id) VALUES
    ('PDF', '.pdf', TRUE, '00000000-0000-0000-0000-000000000000'),
    ('JSON', '.json', TRUE, '00000000-0000-0000-0000-000000000000'),
    ('HL7_FHIR', '.fhir.json', TRUE, '00000000-0000-0000-0000-000000000000');
```

### 4.18. Tabla Append-Only: `uma.audit_entries`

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
            'AtributoVersionado',
            'VersionRestaurada',
            'AlertaAnomalaGenerada',
            'AlertaTendenciaGenerada',
            'SincronizacionCompletada',
            'HistorialExportado',
            'VersionCreada',
            'VersionCerrada',
            'SnapshotCreado',
            'DeltaCreado',
            'FirmaDigitalValidada',
            'JustificacionCifrada',
            'RangoValidado',
            'UnidadValidada',
            'CoherenciaTemporalValidada',
            'CoherenciaAtributosValidada',
            'AnomaliaDetectada',
            'TendenciaDetectada',
            'FallbackActivado',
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
CREATE OR REPLACE FUNCTION uma.prevent_audit_update()
RETURNS TRIGGER AS $$
BEGIN
    RAISE EXCEPTION 'No se permite modificar audit_entries. Tabla es append-only.';
    RETURN NULL;
END;
$$ language 'plpgsql';

CREATE TRIGGER audit_entries_no_update
    BEFORE UPDATE ON uma.audit_entries
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_audit_update();

CREATE TRIGGER audit_entries_no_delete
    BEFORE DELETE ON uma.audit_entries
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_audit_update();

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

### 4.19. Vistas con Data Masking para Perfiles Públicos

```sql
-- Vista publica de atributos (sin datos sensibles)
CREATE VIEW uma.atributos_public_profile AS
SELECT 
    a.id,
    a.equino_id,
    a.tipo_atributo,
    a.nombre_atributo,
    a.estado,
    a.created_at,
    v.valor AS valor_actual,
    u.codigo_ucum AS unidad_actual,
    p.valid_from AS periodo_inicio,
    p.valid_to AS periodo_fin,
    (SELECT COUNT(*) FROM uma.versiones v WHERE v.atributo_id = a.id) AS total_versiones,
    (SELECT COUNT(*) FROM uma.alertas_anomalias al WHERE al.atributo_id = a.id AND al.resuelta = FALSE) AS alertas_anomalias_activas,
    (SELECT COUNT(*) FROM uma.alertas_tendencias al WHERE al.atributo_id = a.id AND al.resuelta = FALSE) AS alertas_tendencias_activas
FROM uma.atributos_versionados a
LEFT JOIN uma.valores_atributo v ON a.valor_actual_id = v.id
LEFT JOIN uma.unidades_medida u ON a.unidad_medida_id = u.id
LEFT JOIN uma.periodos_vigencia p ON a.periodo_vigencia_id = p.id
WHERE a.deactivated_at IS NULL
  AND a.estado = 'Activo';

-- Vista de auditoria para atributos (con todos los detalles)
CREATE VIEW uma.atributos_audit_view AS
SELECT 
    a.*,
    (SELECT COUNT(*) FROM uma.versiones v WHERE v.atributo_id = a.id) AS total_versiones,
    (SELECT COUNT(*) FROM uma.alertas_anomalias al WHERE al.atributo_id = a.id) AS total_alertas_anomalias,
    (SELECT COUNT(*) FROM uma.alertas_tendencias al WHERE al.atributo_id = a.id) AS total_alertas_tendencias,
    (SELECT COUNT(*) FROM uma.audit_entries ae WHERE ae.recurso = a.id::TEXT) AS total_audit_entries
FROM uma.atributos_versionados a;

-- Vista de versiones vigentes
CREATE VIEW uma.versiones_vigentes AS
SELECT 
    v.*,
    CASE 
        WHEN v.estado = 'Vigente' THEN 'Vigente'
        WHEN v.estado = 'Cerrada' THEN 'Cerrada'
        WHEN v.estado = 'Restaurada' THEN 'Restaurada'
        WHEN v.estado = 'Invalidada' THEN 'Invalidada'
        ELSE 'Desconocido'
    END AS estado_descripcion
FROM uma.versiones v
WHERE v.valid_to IS NULL;

-- Vista de audit trail completo
CREATE VIEW uma.audit_trail_completo AS
SELECT 
    a.*,
    CASE 
        WHEN a.accion LIKE '%Version%' THEN 'versiones'
        WHEN a.accion LIKE '%Alerta%' THEN 'alertas'
        WHEN a.accion LIKE '%Sincronizacion%' THEN 'sincronizacion'
        WHEN a.accion LIKE '%Exportacion%' THEN 'exportacion'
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
GRANT SELECT ON uma.atributos_public_profile TO PUBLIC;
GRANT SELECT ON uma.atributos_audit_view TO uma_audit_role;
GRANT SELECT ON uma.versiones_vigentes TO PUBLIC;
GRANT SELECT ON uma.audit_trail_completo TO uma_audit_role;
GRANT SELECT ON uma.justificaciones_public TO PUBLIC;

REVOKE ALL ON uma.atributos_versionados FROM PUBLIC;
REVOKE ALL ON uma.versiones FROM PUBLIC;
REVOKE ALL ON uma.snapshots FROM PUBLIC;
REVOKE ALL ON uma.deltas FROM PUBLIC;
REVOKE ALL ON uma.alertas_anomalias FROM PUBLIC;
REVOKE ALL ON uma.alertas_tendencias FROM PUBLIC;
REVOKE ALL ON uma.valores_atributo FROM PUBLIC;
REVOKE ALL ON uma.unidades_medida FROM PUBLIC;
REVOKE ALL ON uma.rangos_validos FROM PUBLIC;
REVOKE ALL ON uma.periodos_vigencia FROM PUBLIC;
REVOKE ALL ON uma.firmas_digitales FROM PUBLIC;
REVOKE ALL ON uma.justificaciones FROM PUBLIC;
REVOKE ALL ON uma.audit_entries FROM PUBLIC;
REVOKE ALL ON uma.configuraciones_umbrales FROM PUBLIC;
REVOKE ALL ON uma.patrones_tendencia FROM PUBLIC;
REVOKE ALL ON uma.fhir_bundles FROM PUBLIC;
REVOKE ALL ON uma.export_formats FROM PUBLIC;
```

---

## 5. Modelo de Datos para APIs (JSON Schemas)

### 5.1. Request Schema: `CrearVersionRequest`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "CrearVersionRequest",
  "type": "object",
  "required": ["atributo_id", "valor", "tipo_dato", "unidad_codigo", "unidad_nombre", "unidad_simbolo", "valid_from"],
  "properties": {
    "atributo_id": {
      "type": "string",
      "format": "uuid",
      "description": "ID del atributo a versionar"
    },
    "valor": {
      "type": ["number", "string", "object"],
      "description": "Valor del atributo"
    },
    "tipo_dato": {
      "type": "string",
      "enum": ["Numerico", "Texto", "Enumerado", "Geoespacial"],
      "description": "Tipo de dato del valor"
    },
    "unidad_codigo": {
      "type": "string",
      "description": "Código UCUM de la unidad"
    },
    "unidad_nombre": {
      "type": "string",
      "description": "Nombre de la unidad"
    },
    "unidad_simbolo": {
      "type": "string",
      "description": "Símbolo de la unidad"
    },
    "valid_from": {
      "type": "string",
      "format": "date-time",
      "description": "Fecha de inicio de vigencia"
    },
    "firma_digital": {
      "type": "object",
      "properties": {
        "algoritmo": { "type": "string", "enum": ["Ed25519", "ML-DSA-65"] },
        "valor": { "type": "string" },
        "certificado": { "type": "string" }
      },
      "description": "Firma digital del veterinario (requerida para atributos críticos)"
    },
    "justificacion": {
      "type": "string",
      "minLength": 30,
      "maxLength": 1000,
      "description": "Justificación del cambio (requerida para atributos críticos, mín. 30 caracteres)"
    }
  },
  "additionalProperties": false
}
```

### 5.2. Request Schema: `RestaurarVersionRequest`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "RestaurarVersionRequest",
  "type": "object",
  "required": ["atributo_id", "version_id", "firma_digital", "justificacion"],
  "properties": {
    "atributo_id": {
      "type": "string",
      "format": "uuid",
      "description": "ID del atributo"
    },
    "version_id": {
      "type": "string",
      "format": "uuid",
      "description": "ID de la versión a restaurar"
    },
    "firma_digital": {
      "type": "object",
      "required": ["algoritmo", "valor", "certificado"],
      "properties": {
        "algoritmo": { "type": "string", "enum": ["Ed25519", "ML-DSA-65"] },
        "valor": { "type": "string" },
        "certificado": { "type": "string" }
      },
      "description": "Firma digital del veterinario"
    },
    "justificacion": {
      "type": "string",
      "minLength": 30,
      "maxLength": 1000,
      "description": "Justificación de la restauración (mín. 30 caracteres)"
    }
  },
  "additionalProperties": false
}
```

### 5.3. Request Schema: `ExportarHistorialRequest`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "ExportarHistorialRequest",
  "type": "object",
  "required": ["atributo_id", "formato"],
  "properties": {
    "atributo_id": {
      "type": "string",
      "format": "uuid",
      "description": "ID del atributo"
    },
    "formato": {
      "type": "string",
      "enum": ["PDF", "JSON", "HL7_FHIR"],
      "description": "Formato de exportación"
    },
    "rango_fechas": {
      "type": "object",
      "properties": {
        "valid_from": { "type": "string", "format": "date-time" },
        "valid_to": { "type": "string", "format": "date-time" }
      },
      "description": "Rango de fechas para la exportación (opcional)"
    }
  },
  "additionalProperties": false
}
```

### 5.4. Response Schema: `VersionResponse`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "VersionResponse",
  "type": "object",
  "required": ["id", "atributo_id", "equino_id", "numero_version", "valor", "periodo_vigencia", "actor_did"],
  "properties": {
    "id": {
      "type": "string",
      "format": "uuid"
    },
    "atributo_id": {
      "type": "string",
      "format": "uuid"
    },
    "equino_id": {
      "type": "string",
      "format": "uuid"
    },
    "numero_version": {
      "type": "integer",
      "minimum": 1
    },
    "valor": {
      "type": "object",
      "required": ["valor", "unidad"],
      "properties": {
        "valor": { "type": ["number", "string", "object"] },
        "unidad": { "type": "string" }
      }
    },
    "periodo_vigencia": {
      "type": "object",
      "required": ["valid_from"],
      "properties": {
        "valid_from": { "type": "string", "format": "date-time" },
        "valid_to": { "type": ["string", "null"], "format": "date-time" }
      }
    },
    "actor_did": {
      "type": "string",
      "pattern": "^did:hayate:"
    },
    "audit_trail_ref": {
      "type": "string"
    },
    "warning": {
      "type": "string",
      "description": "Advertencia opcional (ej: 'Sincronización pendiente')"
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
  "required": ["atributo_id", "historial", "total"],
  "properties": {
    "atributo_id": {
      "type": "string",
      "format": "uuid"
    },
    "historial": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["id", "numero_version", "valor", "unidad", "periodo_vigencia", "actor_did"],
        "properties": {
          "id": { "type": "string", "format": "uuid" },
          "numero_version": { "type": "integer" },
          "valor": { "type": ["number", "string", "object"] },
          "unidad": { "type": "string" },
          "periodo_vigencia": {
            "type": "object",
            "properties": {
              "valid_from": { "type": "string", "format": "date-time" },
              "valid_to": { "type": ["string", "null"], "format": "date-time" }
            }
          },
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

### 5.6. Response Schema: `ComparacionResponse`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "ComparacionResponse",
  "type": "object",
  "required": ["version1", "version2", "delta"],
  "properties": {
    "version1": {
      "$ref": "#/definitions/VersionResponse"
    },
    "version2": {
      "$ref": "#/definitions/VersionResponse"
    },
    "delta": {
      "type": "object",
      "required": ["valor", "porcentaje", "tiempo_transcurrido"],
      "properties": {
        "valor": { "type": "number" },
        "porcentaje": { "type": "number" },
        "tiempo_transcurrido": { "type": "integer", "description": "Días entre versiones" }
      }
    }
  },
  "additionalProperties": false
}
```

### 5.7. Response Schema: `ExportFileResponse`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "ExportFileResponse",
  "type": "object",
  "required": ["nombre", "content_type", "download_url"],
  "properties": {
    "nombre": {
      "type": "string",
      "description": "Nombre del archivo"
    },
    "content_type": {
      "type": "string",
      "description": "Tipo MIME del archivo"
    },
    "download_url": {
      "type": "string",
      "format": "uri",
      "description": "URL de descarga del archivo"
    },
    "expires_at": {
      "type": "string",
      "format": "date-time",
      "description": "Fecha de expiración de la URL"
    }
  },
  "additionalProperties": false
}
```

### 5.8. Response Schema: `ActualizacionMasivaResponse`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "ActualizacionMasivaResponse",
  "type": "object",
  "required": ["equino_id", "atributos_actualizados", "atributos_fallidos"],
  "properties": {
    "equino_id": {
      "type": "string",
      "format": "uuid"
    },
    "atributos_actualizados": {
      "type": "array",
      "items": {
        "$ref": "#/definitions/VersionResponse"
      }
    },
    "atributos_fallidos": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "atributo_id": { "type": "string", "format": "uuid" },
          "error": { "type": "string" }
        }
      }
    }
  },
  "additionalProperties": false
}
```

---

## 6. Modelo de Datos para Eventos (CloudEvents)

### 6.1. Schema: `AtributoVersionado`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "AtributoVersionado",
  "type": "object",
  "required": ["specversion", "type", "source", "id", "time", "datacontenttype", "data"],
  "properties": {
    "specversion": { "type": "string", "const": "1.0" },
    "type": { "type": "string", "const": "com.hayate.uma.atributo.versionado" },
    "source": { "type": "string", "format": "uri-reference" },
    "id": { "type": "string", "format": "uuid" },
    "time": { "type": "string", "format": "date-time" },
    "datacontenttype": { "type": "string", "const": "application/json" },
    "tenantid": { "type": "string", "format": "uuid" },
    "actorid": { "type": "string", "pattern": "^did:hayate:" },
    "data": {
      "type": "object",
      "required": ["atributo_id", "equino_id", "valor", "timestamp"],
      "properties": {
        "atributo_id": { "type": "string", "format": "uuid" },
        "equino_id": { "type": "string", "format": "uuid" },
        "valor": {
          "type": "object",
          "properties": {
            "valor": { "type": ["number", "string", "object"] },
            "tipo_dato": { "type": "string" },
            "unidad": { "type": "string" }
          }
        },
        "timestamp": { "type": "string", "format": "date-time" }
      }
    }
  }
}
```

### 6.2. Schema: `VersionRestaurada`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "VersionRestaurada",
  "type": "object",
  "required": ["specversion", "type", "source", "id", "time", "datacontenttype", "data"],
  "properties": {
    "specversion": { "type": "string", "const": "1.0" },
    "type": { "type": "string", "const": "com.hayate.uma.version.restaurada" },
    "source": { "type": "string", "format": "uri-reference" },
    "id": { "type": "string", "format": "uuid" },
    "time": { "type": "string", "format": "date-time" },
    "datacontenttype": { "type": "string", "const": "application/json" },
    "data": {
      "type": "object",
      "required": ["version_id", "atributo_id", "timestamp"],
      "properties": {
        "version_id": { "type": "string", "format": "uuid" },
        "atributo_id": { "type": "string", "format": "uuid" },
        "timestamp": { "type": "string", "format": "date-time" }
      }
    }
  }
}
```

### 6.3. Schema: `AlertaAnomalaGenerada`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "AlertaAnomalaGenerada",
  "type": "object",
  "required": ["specversion", "type", "source", "id", "time", "datacontenttype", "data"],
  "properties": {
    "specversion": { "type": "string", "const": "1.0" },
    "type": { "type": "string", "const": "com.hayate.uma.alerta.anomala.generada" },
    "source": { "type": "string", "format": "uri-reference" },
    "id": { "type": "string", "format": "uuid" },
    "time": { "type": "string", "format": "date-time" },
    "datacontenttype": { "type": "string", "const": "application/json" },
    "data": {
      "type": "object",
      "required": ["alerta_id", "atributo_id", "timestamp"],
      "properties": {
        "alerta_id": { "type": "string", "format": "uuid" },
        "atributo_id": { "type": "string", "format": "uuid" },
        "timestamp": { "type": "string", "format": "date-time" }
      }
    }
  }
}
```

### 6.4. Schema: `AlertaTendenciaGenerada`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "AlertaTendenciaGenerada",
  "type": "object",
  "required": ["specversion", "type", "source", "id", "time", "datacontenttype", "data"],
  "properties": {
    "specversion": { "type": "string", "const": "1.0" },
    "type": { "type": "string", "const": "com.hayate.uma.alerta.tendencia.generada" },
    "source": { "type": "string", "format": "uri-reference" },
    "id": { "type": "string", "format": "uuid" },
    "time": { "type": "string", "format": "date-time" },
    "datacontenttype": { "type": "string", "const": "application/json" },
    "data": {
      "type": "object",
      "required": ["alerta_id", "atributo_id", "timestamp"],
      "properties": {
        "alerta_id": { "type": "string", "format": "uuid" },
        "atributo_id": { "type": "string", "format": "uuid" },
        "timestamp": { "type": "string", "format": "date-time" }
      }
    }
  }
}
```

### 6.5. Schema: `SincronizacionCompletada`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "SincronizacionCompletada",
  "type": "object",
  "required": ["specversion", "type", "source", "id", "time", "datacontenttype", "data"],
  "properties": {
    "specversion": { "type": "string", "const": "1.0" },
    "type": { "type": "string", "const": "com.hayate.uma.sincronizacion.completada" },
    "source": { "type": "string", "format": "uri-reference" },
    "id": { "type": "string", "format": "uuid" },
    "time": { "type": "string", "format": "date-time" },
    "datacontenttype": { "type": "string", "const": "application/json" },
    "data": {
      "type": "object",
      "required": ["atributo_id", "tipo", "timestamp"],
      "properties": {
        "atributo_id": { "type": "string", "format": "uuid" },
        "tipo": { "type": "string", "enum": ["UMA15", "UMA17", "SENASA"] },
        "timestamp": { "type": "string", "format": "date-time" }
      }
    }
  }
}
```

### 6.6. Schema: `HistorialExportado`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "HistorialExportado",
  "type": "object",
  "required": ["specversion", "type", "source", "id", "time", "datacontenttype", "data"],
  "properties": {
    "specversion": { "type": "string", "const": "1.0" },
    "type": { "type": "string", "const": "com.hayate.uma.historial.exportado" },
    "source": { "type": "string", "format": "uri-reference" },
    "id": { "type": "string", "format": "uuid" },
    "time": { "type": "string", "format": "date-time" },
    "datacontenttype": { "type": "string", "const": "application/json" },
    "data": {
      "type": "object",
      "required": ["atributo_id", "formato", "timestamp"],
      "properties": {
        "atributo_id": { "type": "string", "format": "uuid" },
        "formato": { "type": "string", "enum": ["PDF", "JSON", "HL7_FHIR"] },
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
| `atributo:{id}` | String (JSON) | 300s | Cache de atributo completo | `atributo:550e8400-...` |
| `atributo:equino:{equino_id}` | Set | 3600s | Cache de atributos por equino | `atributo:equino:660e8400-...` |
| `atributo:estado:{id}` | String (JSON) | 3600s | Cache de estado | `atributo:estado:550e8400-...` |
| `version:{id}` | String (JSON) | 300s | Cache de versión | `version:550e8400-...` |
| `version:atributo:{atributo_id}` | Set | 3600s | Cache de versiones por atributo | `version:atributo:550e8400-...` |
| `version:vigente:{atributo_id}` | String (JSON) | 300s | Cache de versión vigente | `version:vigente:550e8400-...` |
| `alerta:{id}` | String (JSON) | 300s | Cache de alerta | `alerta:550e8400-...` |
| `alerta:atributo:{atributo_id}` | Set | 3600s | Cache de alertas por atributo | `alerta:atributo:550e8400-...` |
| `circuit_breaker:{servicio}` | String (JSON) | 60s | Estado de circuit breaker | `circuit_breaker:UMA15` |
| `lock:atributo:{id}` | String | 30s | Lock distribuido para atributo | `lock:atributo:550e8400-...` |
| `lock:version:{id}` | String | 30s | Lock distribuido para versión | `lock:version:550e8400-...` |
| `rate_limit:{tenant}:atributos` | String (Integer) | 60s | Rate limiting counter | `rate_limit:tenant-123:atributos` |
| `rangos:{tipo_atributo}:{especie}:{raza}` | String (JSON) | 86400s | Cache de rangos válidos | `rangos:Peso:Equino:Purasangre` |
| `unidades:{tipo_atributo}` | String (JSON) | 86400s | Cache de unidades compatibles | `unidades:Peso` |
| `configuracion_umbrales:{tipo_atributo}` | String (JSON) | 86400s | Cache de configuración de umbrales | `configuracion_umbrales:Peso` |
| `patron_tendencia:{tipo_patron}` | String (JSON) | 86400s | Cache de patrones de tendencia | `patron_tendencia:PerdidaSostenida` |
| `checkpoint_sincronizacion:{atributo_id}` | String (JSON) | 3600s | Cache de checkpoint de sincronizacion | `checkpoint_sincronizacion:550e8400-...` |
| `sincronizacion_pendiente:{atributo_id}` | String (JSON) | 3600s | Cache de sincronización pendiente | `sincronizacion_pendiente:550e8400-...` |

### 7.2. Ejemplo de Estructura JSON en Cache

```json
{
  "key": "atributo:550e8400-e29b-41d4-a716-446655440000",
  "value": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "equino_id": "660e8400-e29b-41d4-a716-446655440001",
    "tipo_atributo": "Peso",
    "nombre_atributo": "Peso corporal",
    "valor_actual_id": "770e8400-e29b-41d4-a716-446655440002",
    "unidad_medida_id": "880e8400-e29b-41d4-a716-446655440003",
    "rango_valido_id": "990e8400-e29b-41d4-a716-446655440004",
    "periodo_vigencia_id": "aa0e8400-e29b-41d4-a716-446655440005",
    "estado": "Activo",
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
| **Atributo creado** | `atributo:{id}`, `atributo:equino:{equino_id}`, `atributo:estado:{id}` | POST /v1/atributos |
| **Atributo actualizado** | `atributo:{id}`, `atributo:estado:{id}`, `version:atributo:{atributo_id}` | PATCH /v1/atributos/{id} |
| **Versión creada** | `version:{id}`, `version:atributo:{atributo_id}`, `version:vigente:{atributo_id}` | POST /v1/atributos/{id}/versiones |
| **Versión restaurada** | `version:{id}`, `version:atributo:{atributo_id}`, `version:vigente:{atributo_id}` | POST /v1/atributos/{id}/versiones/{versionId}/restaurar |
| **Alerta generada** | `alerta:{id}`, `alerta:atributo:{atributo_id}` | POST /v1/alertas |
| **Sincronización completada** | `sincronizacion_pendiente:{atributo_id}`, `checkpoint_sincronizacion:{atributo_id}` | Sincronización exitosa |
| **Rangos actualizados** | `rangos:{tipo_atributo}:{especie}:{raza}` | PUT /v1/rangos |
| **Unidades actualizadas** | `unidades:{tipo_atributo}` | PUT /v1/unidades |
| **Configuración umbrales actualizada** | `configuracion_umbrales:{tipo_atributo}` | PUT /v1/configuraciones/umbrales |
| **Patrón tendencia actualizado** | `patron_tendencia:{tipo_patron}` | PUT /v1/patrones/tendencia |
| **Circuit breaker activado** | `circuit_breaker:{servicio}` | Automático por fallos |
| **Atributo desactivado** | `atributo:{id}`, `atributo:estado:{id}` | DELETE /v1/atributos/{id} |
| **Atributo reactivado** | `atributo:{id}`, `atributo:estado:{id}` | PATCH /v1/atributos/{id}/reactivar |
| **Checkpoint guardado** | `checkpoint_sincronizacion:{atributo_id}` | Automático |

### 7.4. Circuit Breaker State en Redis

```json
{
  "key": "circuit_breaker:UMA15",
  "value": {
    "state": "OPEN",
    "failure_count": 7,
    "last_failure": "2026-12-27T14:30:00Z",
    "opened_at": "2026-12-27T14:30:05Z",
    "threshold": 5,
    "timeout_ms": 30000,
    "reset_timeout_ms": 60000,
    "fallback_activated": true,
    "fallback_type": "BufferLocal"
  },
  "ttl": 60
}
```

---

## 8. Modelo de Datos para Storage (S3 WORM)

### 8.1. Estructura de Buckets y Objetos

**Bucket Principal:** `hayate-worm-uma-atributos`

**Estructura de Keys:**

```
s3://hayate-worm-uma-atributos/
├── {tenant_id}/
│   └── atributos/
│       └── {atributo_id}/
│           ├── valor/
│           │   └── {fecha_creacion}_{actor_did}.json
│           ├── justificacion/
│           │   └── {fecha_solicitud}_{actor_did}.json (cifrado)
│           ├── versiones/
│           │   └── {version_id}/
│           │       ├── snapshot.json (primera versión)
│           │       ├── delta.json (versiones posteriores)
│           │       ├── firma_digital.json
│           │       └── audit_entry.json
│           ├── alertas/
│           │   ├── anomalias/
│           │   │   └── {alerta_id}.json
│           │   └── tendencias/
│           │       └── {alerta_id}.json
│           ├── sincronizacion/
│           │   ├── uma15/
│           │   │   └── {fecha_sincronizacion}.json
│           │   ├── uma17/
│           │   │   └── {fecha_sincronizacion}.json
│           │   └── senasa/
│           │       └── {fecha_notificacion}.json
│           ├── exportaciones/
│           │   └── {fecha_exportacion}_{formato}.json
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
| `x-amz-meta-atributo-id` | ID del atributo | `550e8400-e29b-41d4-a716-446655440000` |
| `x-amz-meta-equino-id` | ID del equino | `660e8400-e29b-41d4-a716-446655440001` |
| `x-amz-meta-version-id` | ID de la versión | `770e8400-e29b-41d4-a716-446655440002` |
| `x-amz-meta-alerta-id` | ID de la alerta | `880e8400-e29b-41d4-a716-446655440003` |
| `x-amz-meta-tenant-id` | ID del tenant | `tenant-123-uuid` |
| `x-amz-meta-actor-did` | DID del actor | `did:hayate:vet-789` |
| `x-amz-meta-tipo-documento` | Tipo de documento | `valor`, `justificacion`, `version`, `alerta`, `sincronizacion`, `exportacion`, `audit` |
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
        "arn:aws:s3:::hayate-worm-uma-atributos",
        "arn:aws:s3:::hayate-worm-uma-atributos/*"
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
      "Resource": "arn:aws:s3:::hayate-worm-uma-atributos/*",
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
      "Resource": "arn:aws:s3:::hayate-worm-uma-atributos/*",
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
      "Resource": "arn:aws:s3:::hayate-worm-uma-atributos/*/justificacion/*",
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
      "Resource": "arn:aws:s3:::hayate-worm-uma-atributos/*/justificacion/*",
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
-- Ejemplo de particionamiento para uma.atributos_versionados
CREATE TABLE uma.atributos_versionados (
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

-- Particionamiento por estado para versiones
CREATE TABLE uma.versiones (
    -- ... columnas ...
) PARTITION BY LIST (estado);

CREATE TABLE uma.versiones_borrador PARTITION OF uma.versiones
    FOR VALUES IN ('Borrador');
CREATE TABLE uma.versiones_vigente PARTITION OF uma.versiones
    FOR VALUES IN ('Vigente');
CREATE TABLE uma.versiones_cerrada PARTITION OF uma.versiones
    FOR VALUES IN ('Cerrada');
CREATE TABLE uma.versiones_restaurada PARTITION OF uma.versiones
    FOR VALUES IN ('Restaurada');
CREATE TABLE uma.versiones_invalidada PARTITION OF uma.versiones
    FOR VALUES IN ('Invalidada');

-- Particionamiento por tipo para alertas
CREATE TABLE uma.alertas_anomalias (
    -- ... columnas ...
) PARTITION BY LIST (severidad);

CREATE TABLE uma.alertas_anomalias_baja PARTITION OF uma.alertas_anomalias
    FOR VALUES IN ('Baja');
CREATE TABLE uma.alertas_anomalias_media PARTITION OF uma.alertas_anomalias
    FOR VALUES IN ('Media');
CREATE TABLE uma.alertas_anomalias_alta PARTITION OF uma.alertas_anomalias
    FOR VALUES IN ('Alta');
CREATE TABLE uma.alertas_anomalias_critica PARTITION OF uma.alertas_anomalias
    FOR VALUES IN ('Critica');
```

### 9.2. Estrategias de Escalabilidad

| Estrategia | Descripción | Aplicación en UC10 |
|------------|-------------|-------------------|
| **Read Replicas** | Réplicas de lectura para queries | Consultas de audit trail y reportes |
| **Connection Pooling** | PgBouncer para manejar conexiones | API Gateway → PostgreSQL |
| **Sharding** | Particionamiento horizontal por tenant | Multi-tenant architecture |
| **Caching** | Redis para datos frecuentes | Atributos, versiones, alertas, rangos, unidades |
| **Archiving** | Mover datos antiguos a cold storage | Audit trail > 2 años |
| **Event Sourcing** | Event Store para audit trail | KIZUSHI WORM |
| **Batch Processing** | Procesamiento batch para reconciliación | ReconciliationService |
| **GPU Scaling** | Escalado de GPU para detección ML | DetectorAnomalias, DetectorTendencias |

### 9.3. Estrategia de Archiving

| Tipo de Dato | Retención Activa | Archivado | Eliminación |
|--------------|------------------|-----------|-------------|
| **Atributos activos** | Permanente | N/A | Nunca (soft delete) |
| **Atributos desactivados** | 2 años | 10 años | Auto |
| **Versiones** | Permanente | N/A | Nunca (append-only) |
| **Alertas resueltas** | 1 año | 10 años | Auto |
| **Alertas no resueltas** | Permanente | N/A | Nunca |
| **Justificaciones** | Permanente | N/A | Nunca (cifrado) |
| **Snapshots** | Permanente | N/A | Nunca |
| **Deltas** | Permanente | N/A | Nunca |
| **Audit trail** | 2 años | Permanente | Nunca (append-only) |
| **LTV Archives** | Permanente | N/A | Nunca |
| **FHIR Bundles** | 30 días | 10 años | Auto |
| **Cache Redis** | 5 minutos | N/A | Auto (TTL) |
| **Eventos Kafka** | 30 días | N/A | Auto (retention policy) |

---

## 10. Data Lineage y Trazabilidad

### 10.1. Flujo de Datos

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart LR
    subgraph Fuentes["Fuentes de Datos"]
        Vet["Veterinario<br/>(WebForm)"]
        Coord["Coordinador<br/>(WebForm)"]
        Prop["Propietario<br/>(WebForm)"]
    end

    subgraph Procesamiento["Procesamiento"]
        API["API Gateway<br/>(Validacion)"]
        UMA["UMA Engine<br/>(Gestion + Validacion)"]
        Validation["Validation Services<br/>(Multi-nivel)"]
        ML["ML Detection<br/>(Anomalias + Tendencias)"]
        Jobs["Job Services<br/>(Async Processing)"]
        Reconciliation["Reconciliation Service<br/>(Periodico)"]
        FallbackMgr["Fallback Manager<br/>(3 fallbacks)"]
    end

    subgraph Almacenamiento["Almacenamiento"]
        PG["PostgreSQL<br/>(Datos Maestros)"]
        Redis["Redis<br/>(Cache + Circuit Breakers + Locks + Checkpoints)"]
        S3["S3 WORM<br/>(Justificaciones Cifradas + Snapshots + Deltas + LTV)"]
        Kafka["Kafka<br/>(Eventos)"]
        KIZUSHI["KIZUSHI<br/>(Audit Trail)"]
    end

    subgraph Consumidores["Consumidores"]
        OMOTE["OMOTE<br/>(Portal Publico)"]
        NOTIFY["NOTIFY<br/>(Notificaciones)"]
        UMA15["UMA-15<br/>(Perfil Integral)"]
        UMA17["UMA-17<br/>(Pasaporte Vida)"]
        SENASA["SENASA<br/>(Notificacion oficial)"]
        HL7["HL7 FHIR<br/>(Sistema Clinico)"]
    end

    Vet --> API
    Coord --> API
    Prop --> API
    API --> UMA
    UMA --> Validation
    UMA --> ML
    UMA --> Jobs
    UMA --> Reconciliation
    UMA --> FallbackMgr
    Validation --> API
    ML --> API
    Jobs --> Redis
    Reconciliation --> Redis
    UMA --> PG
    UMA --> Redis
    UMA --> Kafka
    Kafka --> KIZUSHI
    Kafka --> OMOTE
    Kafka --> NOTIFY
    UMA --> S3
    UMA --> UMA15
    UMA --> UMA17
    UMA --> SENASA
    UMA --> HL7
    UMA15 --> UMA
    UMA17 --> UMA
    SENASA --> UMA
    HL7 --> UMA

    classDef source fill:#3498db,stroke:#2980b9,color:#fff
    classDef process fill:#2ecc71,stroke:#27ae60,color:#fff
    classDef storage fill:#f39c12,stroke:#d35400,color:#fff
    classDef consumer fill:#e74c3c,stroke:#c0392b,color:#fff

    class Vet,Coord,Prop source
    class API,UMA,Validation,ML,Jobs,Reconciliation,FallbackMgr process
    class PG,Redis,S3,Kafka,KIZUSHI storage
    class OMOTE,NOTIFY,UMA15,UMA17,SENASA,HL7 consumer
```

### 10.2. Matriz de Data Lineage

| Dato | Origen | Transformación | Destino | Retención | Sensibilidad |
|------|--------|----------------|---------|-----------|--------------|
| **Valores de atributos** | Veterinario/Coordinador/Propietario | Validación multi-nivel | PostgreSQL | Permanente | 🟡 Confidencial |
| **Justificaciones** | Veterinario | Cifrado AES-256-GCM | PostgreSQL + S3 | Permanente | 🔴 Crítico |
| **Firmas digitales** | Veterinario | Validación de certificado | PostgreSQL | Permanente | 🔴 Crítico |
| **Versiones** | Sistema | Creación con snapshot/delta | PostgreSQL | Permanente | 🔴 Crítico |
| **Snapshots** | Sistema | Almacenamiento completo | PostgreSQL + S3 | Permanente | 🔴 Crítico |
| **Deltas** | Sistema | Almacenamiento de cambios | PostgreSQL + S3 | Permanente | 🔴 Crítico |
| **Alertas anomalías** | Detector ML | Detección con umbrales | PostgreSQL | Permanente | 🟠 Restringido |
| **Alertas tendencias** | Detector ML | Detección con patrones | PostgreSQL | Permanente | 🟠 Restringido |
| **Rangos válidos** | Sistema | Configuración por especie/raza/edad | PostgreSQL | Permanente | 🟢 Público |
| **Unidades de medida** | Sistema | Configuración UCUM | PostgreSQL | Permanente | 🟢 Público |
| **Períodos vigencia** | Sistema | Cálculo temporal | PostgreSQL | Permanente | 🟡 Confidencial |
| **Configuraciones umbrales** | Sistema | Configuración para ML | PostgreSQL | Permanente | 🟡 Confidencial |
| **Patrones tendencia** | Sistema | Configuración para ML | PostgreSQL | Permanente | 🟡 Confidencial |
| **Audit trail** | Todos los componentes | Append-only + PQC | PostgreSQL + KIZUSHI | Permanente | 🔴 Crítico |
| **LTV Archives** | KIZUSHI | PQC + LTV | S3 WORM | Permanente | 🔴 Crítico |
| **Circuit breaker state** | Sistema | Monitoreo + state management | Redis | 60s (TTL) | 🟢 Público |
| **Eventos de dominio** | Todos los componentes | CloudEvents | Kafka, KIZUSHI | 30 días (Kafka), Permanente (KIZUSHI) | 🟠 Restringido |
| **FHIR Bundles** | Sistema | Conversión a HL7 FHIR | PostgreSQL | 30 días | 🟠 Restringido |
| **Notificaciones UMA-15** | Sistema | Envío + confirmación | PostgreSQL (append-only) | 2 años | 🟠 Restringido |
| **Notificaciones UMA-17** | Sistema | Envío + confirmación | PostgreSQL | 2 años | 🟠 Restringido |
| **Notificaciones SENASA** | Sistema | Envío + confirmación | PostgreSQL (append-only) | 2 años | 🔴 Crítico |

### 10.3. Consideraciones de Privacidad en Data Lineage

| Flujo | Datos Personales | Nivel | Controles |
|-------|------------------|-------|-----------|
| **Valores → PostgreSQL** | Valores de atributos | 🟡 Confidencial | RLS, access control |
| **Justificaciones → PostgreSQL + S3** | Justificaciones | 🔴 Crítico | Cifrado AES-256-GCM, RLS, GDPR Art. 5, 7 |
| **Firmas digitales → PostgreSQL** | Firmas del veterinario | 🔴 Crítico | Access control estricto |
| **Versiones → PostgreSQL** | Versiones completas | 🔴 Crítico | Append-only, PQC, access control |
| **Alertas → PostgreSQL** | Alertas clínicas | 🟠 Restringido | Access control |
| **Audit trail → PostgreSQL** | Todos los cambios | 🔴 Crítico | Append-only, PQC + LTV |
| **Eventos → Kafka** | Eventos de dominio | 🟠 Restringido | PII masking in logs |
| **LTV Archives → S3 WORM** | Eventos sellados | 🔴 Crítico | PQC signatures, WORM storage |

---

## 11. Seguridad y Privacidad de Datos

### 11.1. Row Level Security (RLS)

**Políticas implementadas:**

```sql
-- RLS para atributos versionados
ALTER TABLE uma.atributos_versionados ENABLE ROW LEVEL SECURITY;
CREATE POLICY atributos_tenant_isolation ON uma.atributos_versionados
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID)
    WITH CHECK (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- RLS para versiones
ALTER TABLE uma.versiones ENABLE ROW LEVEL SECURITY;
CREATE POLICY versiones_tenant_isolation ON uma.versiones
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- RLS para snapshots
ALTER TABLE uma.snapshots ENABLE ROW LEVEL SECURITY;
CREATE POLICY snapshots_tenant_isolation ON uma.snapshots
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- RLS para deltas
ALTER TABLE uma.deltas ENABLE ROW LEVEL SECURITY;
CREATE POLICY deltas_tenant_isolation ON uma.deltas
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- RLS para alertas de anomalías (acceso restringido por GDPR Art. 5, 7)
ALTER TABLE uma.alertas_anomalias ENABLE ROW LEVEL SECURITY;
CREATE POLICY alertas_anomalias_tenant_isolation ON uma.alertas_anomalias
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

CREATE POLICY alertas_anomalias_audit_access ON uma.alertas_anomalias
    FOR SELECT
    TO uma_audit_role
    USING (TRUE);

-- RLS para alertas de tendencias (acceso restringido por GDPR Art. 5, 7)
ALTER TABLE uma.alertas_tendencias ENABLE ROW LEVEL SECURITY;
CREATE POLICY alertas_tendencias_tenant_isolation ON uma.alertas_tendencias
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

CREATE POLICY alertas_tendencias_audit_access ON uma.alertas_tendencias
    FOR SELECT
    TO uma_audit_role
    USING (TRUE);

-- RLS para valores
ALTER TABLE uma.valores_atributo ENABLE ROW LEVEL SECURITY;
CREATE POLICY valores_tenant_isolation ON uma.valores_atributo
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- RLS para unidades
ALTER TABLE uma.unidades_medida ENABLE ROW LEVEL SECURITY;
CREATE POLICY unidades_tenant_isolation ON uma.unidades_medida
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- RLS para rangos
ALTER TABLE uma.rangos_validos ENABLE ROW LEVEL SECURITY;
CREATE POLICY rangos_tenant_isolation ON uma.rangos_validos
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- RLS para períodos
ALTER TABLE uma.periodos_vigencia ENABLE ROW LEVEL SECURITY;
CREATE POLICY periodos_tenant_isolation ON uma.periodos_vigencia
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- RLS para firmas digitales
ALTER TABLE uma.firmas_digitales ENABLE ROW LEVEL SECURITY;
CREATE POLICY firmas_tenant_isolation ON uma.firmas_digitales
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- RLS para justificaciones (acceso restringido por GDPR Art. 5, 7)
ALTER TABLE uma.justificaciones ENABLE ROW LEVEL SECURITY;
CREATE POLICY justificaciones_tenant_isolation ON uma.justificaciones
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

CREATE POLICY justificaciones_dpo_access ON uma.justificaciones
    FOR SELECT
    TO uma_dpo_role
    USING (TRUE);

-- RLS para audit entries
ALTER TABLE uma.audit_entries ENABLE ROW LEVEL SECURITY;
CREATE POLICY audit_entries_tenant_isolation ON uma.audit_entries
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

CREATE POLICY audit_entries_audit_access ON uma.audit_entries
    FOR SELECT
    TO uma_audit_role
    USING (TRUE);

-- RLS para configuraciones de umbrales
ALTER TABLE uma.configuraciones_umbrales ENABLE ROW LEVEL SECURITY;
CREATE POLICY configuraciones_tenant_isolation ON uma.configuraciones_umbrales
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- RLS para patrones de tendencia
ALTER TABLE uma.patrones_tendencia ENABLE ROW LEVEL SECURITY;
CREATE POLICY patrones_tenant_isolation ON uma.patrones_tendencia
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- RLS para FHIR bundles
ALTER TABLE uma.fhir_bundles ENABLE ROW LEVEL SECURITY;
CREATE POLICY fhir_bundles_tenant_isolation ON uma.fhir_bundles
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- RLS para export formats
ALTER TABLE uma.export_formats ENABLE ROW LEVEL SECURITY;
CREATE POLICY export_formats_tenant_isolation ON uma.export_formats
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Aplicar RLS forzado
ALTER TABLE uma.atributos_versionados FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.versiones FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.snapshots FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.deltas FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.alertas_anomalias FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.alertas_tendencias FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.valores_atributo FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.unidades_medida FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.rangos_validos FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.periodos_vigencia FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.firmas_digitales FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.justificaciones FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.audit_entries FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.configuraciones_umbrales FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.patrones_tendencia FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.fhir_bundles FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.export_formats FORCE ROW LEVEL SECURITY;
```

### 11.2. Encriptación de Datos

| Tipo de Dato | Método de Encriptación | Clave | Ubicación |
|--------------|----------------------|-------|-----------|
| **Justificaciones en PostgreSQL** | AES-256-GCM (column-level) | KMS managed key | Server-side |
| **Justificaciones en S3** | SSE-S3 + ZKP | AWS managed key + ZKP | S3 WORM |
| **Snapshots en S3** | SSE-S3 | AWS managed key | S3 WORM |
| **Deltas en S3** | SSE-S3 | AWS managed key | S3 WORM |
| **LTV Archives en S3** | PQC signatures + LTV | HSM managed key | S3 WORM |
| **Datos en tránsito** | TLS 1.3 | Certificate managed | Network |
| **Cache en Redis** | No encriptado (red privada) | — | Redis cluster |
| **Backups** | AES-256 | KMS managed key | S3 Glacier |
| **Checkpoints en Redis** | No encriptado (red privada) | — | Redis cluster |
| **Jobs en Redis** | No encriptado (red privada) | — | Redis cluster |

### 11.3. Data Masking para Perfiles Públicos

**Vista con masking:**

```sql
CREATE VIEW uma.atributos_public_profile AS
SELECT 
    a.id,
    a.equino_id,
    a.tipo_atributo,
    a.nombre_atributo,
    a.estado,
    a.created_at,
    v.valor AS valor_actual,
    u.codigo_ucum AS unidad_actual,
    -- Sanitizacion de valores sensibles
    CASE 
        WHEN a.tipo_atributo IN ('Peso', 'CondicionCorporal', 'TratamientoActivo') THEN '***'
        ELSE v.valor::text
    END AS valor_sanitizado,
    p.valid_from AS periodo_inicio,
    p.valid_to AS periodo_fin,
    -- No exponer justificaciones
    FALSE AS tiene_justificacion,
    -- No exponer datos de validacion
    FALSE AS tiene_validacion_completa
FROM uma.atributos_versionados a
LEFT JOIN uma.valores_atributo v ON a.valor_actual_id = v.id
LEFT JOIN uma.unidades_medida u ON a.unidad_medida_id = u.id
LEFT JOIN uma.periodos_vigencia p ON a.periodo_vigencia_id = p.id
WHERE a.deactivated_at IS NULL
  AND a.estado = 'Activo';

-- Grants para perfil publico
GRANT SELECT ON uma.atributos_public_profile TO PUBLIC;
REVOKE ALL ON uma.atributos_versionados FROM PUBLIC;
REVOKE ALL ON uma.versiones FROM PUBLIC;
REVOKE ALL ON uma.snapshots FROM PUBLIC;
REVOKE ALL ON uma.deltas FROM PUBLIC;
REVOKE ALL ON uma.alertas_anomalias FROM PUBLIC;
REVOKE ALL ON uma.alertas_tendencias FROM PUBLIC;
REVOKE ALL ON uma.valores_atributo FROM PUBLIC;
REVOKE ALL ON una.unidades_medida FROM PUBLIC;
REVOKE ALL ON uma.rangos_validos FROM PUBLIC;
REVOKE ALL ON uma.periodos_vigencia FROM PUBLIC;
REVOKE ALL ON uma.firmas_digitales FROM PUBLIC;
REVOKE ALL ON uma.justificaciones FROM PUBLIC;
REVOKE ALL ON uma.audit_entries FROM PUBLIC;
REVOKE ALL ON uma.configuraciones_umbrales FROM PUBLIC;
REVOKE ALL ON uma.patrones_tendencia FROM PUBLIC;
REVOKE ALL ON uma.fhir_bundles FROM PUBLIC;
REVOKE ALL ON uma.export_formats FROM PUBLIC;
```

### 11.4. Políticas de Retención de Datos

| Tipo de Dato | Retención Activa | Archivado | Eliminación | Base Legal |
|--------------|------------------|-----------|-------------|------------|
| **Atributos activos** | Permanente | N/A | Nunca (soft delete) | HL7 FHIR, SENASA |
| **Atributos desactivados** | 2 años | 10 años | Auto | Ley 14.346 |
| **Versiones** | Permanente | N/A | Nunca (append-only) | HL7 FHIR, SENASA |
| **Alertas resueltas** | 1 año | 10 años | Auto | Ley 14.346 |
| **Alertas no resueltas** | Permanente | N/A | Nunca | Ley 14.346 |
| **Justificaciones** | Permanente | N/A | Nunca (cifrado) | GDPR Art. 5, 7 |
| **Snapshots** | Permanente | N/A | Nunca | HL7 FHIR |
| **Deltas** | Permanente | N/A | Nunca | HL7 FHIR |
| **Audit trail** | 2 años | Permanente | Nunca (append-only) | ISO 27001, SOC 2 |
| **LTV Archives** | Permanente | N/A | Nunca | RFC 3126 |
| **FHIR Bundles** | 30 días | 10 años | Auto | HL7 FHIR |
| **Circuit breaker state** | 60s (TTL) | N/A | Auto (TTL) | Performance |
| **Cache Redis** | 5 minutos | N/A | Auto (TTL) | Performance |
| **Eventos Kafka** | 30 días | N/A | Auto (retention policy) | Performance |

### 11.5. Controles de Privacidad Específicos de UC10

| Control | Implementación | Tabla/Campo Afectado |
|---------|----------------|---------------------|
| **Consentimiento Explícito** | FirmaDigital con versioning | `firmas_digitales` |
| **Cifrado AES-256-GCM** | GestorJustificaciones con triggers automáticos | `justificaciones.texto_cifrado` |
| **Access Control Estricto** | RLS + roles específicos (uma_app_role, uma_dpo_role, uma_audit_role) | `justificaciones`, `versiones`, `alertas_anomalias`, `alertas_tendencias`, `audit_entries` |
| **Audit Trail Específico** | AuditEntry con firmas PQC | `audit_entries` con tipo "Atributo" |
| **Data Minimization** | Solo datos necesarios para gestión | Todos los campos opcionales |
| **Purpose Limitation** | Solo para cuidado del equino | Consentimiento versionado |
| **Storage Limitation** | Retención de 2 años + purga automática | `justificaciones` |
| **Right to Access** | DSAR support para propietarios | Audit trail + exportación |
| **Right to Erasure** | Crypto-shredding para justificaciones | GestorJustificaciones con key rotation |
| **Right to Portability** | JSON/PDF/HL7 FHIR export de atributos | Atributo con export |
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
V98__create_atributos_versionados_table.sql
V99__create_versiones_table.sql
V100__create_snapshots_table.sql
V101__create_deltas_table.sql
V102__create_alertas_anomalias_table.sql
V103__create_alertas_tendencias_table.sql
V104__create_valores_atributo_table.sql
V105__create_unidades_medida_table.sql
V106__create_rangos_validos_table.sql
V107__create_periodos_vigencia_table.sql
V108__create_firmas_digitales_table.sql
V109__create_justificaciones_table.sql
V110__create_configuraciones_umbrales_table.sql
V111__create_patrones_tendencia_table.sql
V112__create_fhir_bundles_table.sql
V113__create_export_formats_table.sql
V114__add_rls_policies_uc10.sql
V115__add_append_only_triggers.sql
V116__add_optimistic_locking_triggers.sql
V117__add_temporal_validation_triggers.sql
V118__add_encryption_triggers.sql
V119__create_public_views_uc10.sql
V120__insert_initial_data.sql
```

### 12.2. Ejemplo de Migration Script

```sql
-- V98__create_atributos_versionados_table.sql

-- Crear tabla principal de atributos versionados
CREATE TABLE uma.atributos_versionados (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    equino_id UUID NOT NULL REFERENCES uma.equinos(id),
    tipo_atributo uma.tipo_atributo_enum NOT NULL,
    nombre_atributo VARCHAR(100) NOT NULL,
    valor_actual_id UUID NOT NULL REFERENCES uma.valores_atributo(id),
    unidad_medida_id UUID NOT NULL REFERENCES uma.unidades_medida(id),
    rango_valido_id UUID NOT NULL REFERENCES uma.rangos_validos(id),
    periodo_vigencia_id UUID NOT NULL REFERENCES uma.periodos_vigencia(id),
    estado VARCHAR(50) NOT NULL DEFAULT 'Activo',
    tenant_id UUID NOT NULL,
    version INTEGER NOT NULL DEFAULT 1,
    deactivated_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    CONSTRAINT chk_atributos_estado CHECK (
        estado IN ('Activo', 'Desactivado', 'PendienteValidacion')
    ),
    CONSTRAINT chk_atributos_soft_delete CHECK (
        (deactivated_at IS NULL AND estado != 'Desactivado') OR
        (deactivated_at IS NOT NULL AND estado = 'Desactivado')
    ),
    CONSTRAINT uk_atributos_equino_tipo UNIQUE (equino_id, tipo_atributo) WHERE estado = 'Activo'
);

-- Índices
CREATE INDEX idx_atributos_equino ON uma.atributos_versionados(equino_id);
CREATE INDEX idx_atributos_tipo ON uma.atributos_versionados(tipo_atributo);
CREATE INDEX idx_atributos_estado ON uma.atributos_versionados(estado);
CREATE INDEX idx_atributos_tenant ON uma.atributos_versionados(tenant_id);
CREATE INDEX idx_atributos_fecha ON uma.atributos_versionados(created_at DESC);

-- RLS
ALTER TABLE uma.atributos_versionados ENABLE ROW LEVEL SECURITY;
CREATE POLICY atributos_tenant_isolation ON uma.atributos_versionados
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Trigger para updated_at
CREATE TRIGGER atributos_updated_at
    BEFORE UPDATE ON uma.atributos_versionados
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_atributos_updated_at();

-- Comentario
COMMENT ON TABLE uma.atributos_versionados IS 'Gestion de atributos versionados del equino (UC10 - HL7 FHIR, UCUM, SENASA, Ley 14.346)';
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
| **109.0** | 2026-12-27 | Agregar triggers cifrado justificaciones | Sí (GDPR Art. 5, 16) |
| **110.0** | 2026-12-27 | Agregar triggers transición estado UC09 | Sí (validación) |
| **111.0** | 2026-12-27 | Crear vistas públicas UC09 | Sí (views) |
| **112.0** | 2026-12-27 | Insertar datos iniciales | Sí (data) |
| **113.0** | 2026-12-30 | Crear tabla `atributos_versionados` | Sí (nueva tabla) |
| **114.0** | 2026-12-30 | Crear tabla `versiones` | Sí (nueva tabla append-only) |
| **115.0** | 2026-12-30 | Crear tabla `snapshots` | Sí (nueva tabla) |
| **116.0** | 2026-12-30 | Crear tabla `deltas` | Sí (nueva tabla) |
| **117.0** | 2026-12-30 | Crear tabla `alertas_anomalias` | Sí (nueva tabla append-only) |
| **118.0** | 2026-12-30 | Crear tabla `alertas_tendencias` | Sí (nueva tabla append-only) |
| **119.0** | 2026-12-30 | Crear tabla `valores_atributo` | Sí (nueva tabla) |
| **120.0** | 2026-12-30 | Crear tabla `unidades_medida` | Sí (nueva tabla) |
| **121.0** | 2026-12-30 | Crear tabla `rangos_validos` | Sí (nueva tabla) |
| **122.0** | 2026-12-30 | Crear tabla `periodos_vigencia` | Sí (nueva tabla) |
| **123.0** | 2026-12-30 | Crear tabla `firmas_digitales` | Sí (nueva tabla) |
| **124.0** | 2026-12-30 | Crear tabla `justificaciones` | Sí (nueva tabla) |
| **125.0** | 2026-12-30 | Crear tabla `configuraciones_umbrales` | Sí (nueva tabla) |
| **126.0** | 2026-12-30 | Crear tabla `patrones_tendencia` | Sí (nueva tabla) |
| **127.0** | 2026-12-30 | Crear tabla `fhir_bundles` | Sí (nueva tabla) |
| **128.0** | 2026-12-30 | Crear tabla `export_formats` | Sí (nueva tabla) |
| **129.0** | 2026-12-30 | Agregar RLS policies UC10 | Sí (security) |
| **130.0** | 2026-12-30 | Agregar triggers cifrado justificaciones | Sí (GDPR Art. 5, 7) |
| **131.0** | 2026-12-30 | Agregar triggers validación temporal | Sí (validación) |
| **132.0** | 2026-12-30 | Crear vistas públicas UC10 | Sí (views) |
| **133.0** | 2026-12-30 | Insertar datos iniciales | Sí (data) |

---

## 13. ADRs de Modelo de Datos

### 13.1. ADR-DM-UC10-001: Tabla `atributos_versionados` como Tabla Principal con Optimistic Locking

- **Estado**: ✅ Accepted
- **Contexto:** UC10 requiere gestión de atributos con versionado temporal, y múltiples actores pueden intentar modificar el mismo atributo simultáneamente.
- **Decisión**: Crear tabla `uma.atributos_versionados` como tabla principal con campo `version` para optimistic locking.
- **Consecuencias**:
  - ✅ Prevención de pérdida de actualizaciones
  - ✅ Mejor performance que pessimistic locking
  - ✅ Detección temprana de conflictos
  - ⚠️ Requiere manejo de errores y reintentos
  - ⚠️ Posible frustración de usuario si hay alta contención
  - ⚠️ Necesita rate limiting per atributo

### 13.2. ADR-DM-UC10-002: Tablas `versiones`, `snapshots`, `deltas` Separadas

- **Estado**: ✅ Accepted
- **Contexto:** Las versiones, snapshots y deltas son procesos distintos con diferentes ciclos de vida.
- **Decisión**: Modelar `versiones`, `snapshots` y `deltas` como tablas separadas.
- **Consecuencias**:
  - ✅ Separación clara de responsabilidades
  - ✅ Fácil extensión de tipos de versiones
  - ✅ Audit trail separado para cada proceso
  - ⚠️ Tres tablas que mantener
  - ⚠️ Requiere coordinación entre ellas
  - ⚠️ Necesita timeout handling

### 13.3. ADR-DM-UC10-003: Tablas `alertas_anomalias` y `alertas_tendencias` Separadas

- **Estado**: ✅ Accepted
- **Contexto:** Las alertas de anomalías y tendencias son procesos distintos con diferentes ciclos de vida.
- **Decisión**: Modelar `alertas_anomalias` y `alertas_tendencias` como tablas separadas.
- **Consecuencias**:
  - ✅ Separación clara de responsabilidades
  - ✅ Fácil extensión de tipos de alertas
  - ✅ Audit trail separado para cada tipo
  - ⚠️ Dos tablas que mantener
  - ⚠️ Requiere coordinación entre ambas
  - ⚠️ Necesita timeout handling

### 13.4. ADR-DM-UC10-004: Tabla `justificaciones` con Cifrado Automático

- **Estado**: ✅ Accepted
- **Contexto:** Las justificaciones pueden contener información sensible que requiere protección especial (GDPR Art. 5, 7).
- **Decisión**: Crear tabla `uma.justificaciones` con trigger de cifrado automático para justificaciones.
- **Consecuencias**:
  - ✅ Protección automática de justificaciones
  - ✅ Cumplimiento de GDPR Art. 5, 7
  - ✅ Audit trail específico
  - ⚠️ Complejidad de cifrado
  - ⚠️ Overhead de performance
  - ⚠️ Requiere key management

### 13.5. ADR-DM-UC10-005: Tablas Append-Only para Versiones, Alertas y Audit Trail

- **Estado**: ✅ Accepted
- **Contexto:** Las versiones, alertas y audit trail deben ser inmutables para compliance legal.
- **Decisión**: Crear tablas `uma.versiones`, `uma.alertas_anomalias`, `uma.alertas_tendencias` y `uma.audit_entries` como append-only con triggers que prevengan UPDATE y DELETE.
- **Consecuencias**:
  - ✅ Audit trail inmutable
  - ✅ Compliance con ISO 27001 A.12, SOC 2, GDPR Art. 5, 7, 16, 20
  - ✅ Trazabilidad legal completa
  - ⚠️ Storage adicional
  - ⚠️ Complejidad de queries
  - ⚠️ Imposibilidad de corregir errores sin proceso formal de enmienda (insertar nueva fila correctiva)

### 13.6. ADR-DM-UC10-006: Tabla de Checkpoints para Recovery

- **Estado**: ✅ Accepted
- **Contexto:** La sincronización asíncrona con UMA-15/17/SENASA requiere checkpoints para recovery.
- **Decisión**: Crear tabla `uma.checkpoints_sincronizacion` con estados y recovery points.
- **Consecuencias**:
  - ✅ Recovery ante fallos
  - ✅ Progreso preservado
  - ✅ Mejor resiliencia
  - ⚠️ Requiere storage adicional
  - ⚠️ Complejidad de gestión de checkpoints
  - ⚠️ Necesita monitoring de checkpoints

### 13.7. ADR-DM-UC10-007: Tabla `jobs_reintento` para Gestión de Reintentos

- **Estado**: ✅ Accepted
- **Contexto:** UC10 tiene múltiples reintentos programados (sincronización con UMA-15/17/SENASA, reconciliación).
- **Decisión**: Crear tabla `uma.jobs_reintento` con estados y exponential backoff.
- **Consecuencias**:
  - ✅ Gestión centralizada de reintentos
  - ✅ Exponential backoff configurable
  - ✅ Audit trail de reintentos
  - ⚠️ Requiere job scheduler
  - ⚠️ Complejidad de manejo de múltiples jobs
  - ⚠️ Necesita monitoring de jobs

### 13.8. ADR-DM-UC10-008: Tabla `configuraciones_umbrales` con Versionado

- **Estado**: ✅ Accepted
- **Contexto:** Las configuraciones de umbrales pueden cambiar múltiples veces y se requiere trazabilidad completa.
- **Decisión**: Crear tabla `uma.configuraciones_umbrales` con versionado y audit trail.
- **Consecuencias**:
  - ✅ Trazabilidad completa de cambios
  - ✅ Posibilidad de restaurar versión anterior
  - ✅ Audit trail específico
  - ⚠️ Requiere gestión de versiones
  - ⚠️ Posible conflicto entre versiones
  - ⚠️ Necesita documentación clara

### 13.9. ADR-DM-UC10-009: Metadata JSONB para Datos Específicos de Validación

- **Estado**: ✅ Accepted
- **Contexto:** Los datos de validación requieren datos específicos que varían por tipo.
- **Decisión**: Usar columnas `valor`, `cambios`, `umbrales`, `parametros`, `contenido_fhir`, `firma_pqc` JSONB para almacenar datos específicos.
- **Consecuencias**:
  - ✅ Flexibilidad para diferentes tipos de datos
  - ✅ Sin necesidad de múltiples tablas
  - ✅ Fácil extensión a nuevos tipos
  - ⚠️ Requiere validación de schema a nivel de aplicación
  - ⚠️ Queries sobre JSONB pueden ser lentas
  - ⚠️ Necesita documentación clara de schema por tipo

### 13.10. ADR-DM-UC10-010: Circuit Breaker State en Redis

- **Estado**: ✅ Accepted
- **Contexto:** Los APIs de UMA-15, UMA-17, SENASA, KIZUSHI y HL7 pueden fallar y necesitan circuit breakers.
- **Decisión**: Almacenar estado de circuit breakers en Redis con TTL de 60 segundos.
- **Consecuencias**:
  - ✅ Estado compartido entre instancias
  - ✅ Rápida lectura/escritura
  - ✅ Auto-expiración con TTL
  - ⚠️ Requiere Redis disponible
  - ⚠️ Posible pérdida de estado si Redis cae
  - ⚠️ Necesita fallback a estado por defecto

### 13.11. ADR-DM-UC10-011: Vistas Públicas con Data Masking

- **Estado**: ✅ Accepted
- **Contexto:** Los perfiles públicos de atributos no deben revelar PII sensible ni detalles de auditoría.
- **Decisión**: Crear vistas con data masking para perfiles públicos, con grants específicos.
- **Consecuencias**:
  - ✅ Privacidad de datos sensibles
  - ✅ Cumplimiento de GDPR Art. 5, 7, 16, 20
  - ✅ Publication Firewall efectivo
  - ⚠️ Complejidad de mantenimiento de vistas
  - ⚠️ Requiere documentación clara de masking
  - ⚠️ Necesita testing de vistas

---

## 14. Riesgos Específicos

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-DM-UC10-001** | Data leakage entre tenants por fallo de RLS | 2 | 5 | 10 | Testing exhaustivo de políticas RLS + audit | Security Engineer |
| **RISK-DM-UC10-002** | Modificación de tablas append-only | 1 | 5 | 5 | Triggers de prevención + audit de BD | DBA Lead |
| **RISK-DM-UC10-003** | Race condition en versionado concurrente | 3 | 4 | 12 | Optimistic locking + testing | Architect |
| **RISK-DM-UC10-004** | APIs de UMA-15/17/SENASA caen durante sincronización | 3 | 4 | 12 | Circuit breakers + fallbacks + reconciliation job | Integration Lead |
| **RISK-DM-UC10-005** | KIZUSHI cae durante sellado | 2 | 5 | 10 | Buffer + retry + DLQ | SRE Lead |
| **RISK-DM-UC10-006** | Rangos no configurados para raza/edad | 3 | 3 | 9 | Proceso de configuración inicial + alertas | Data Architect |
| **RISK-DM-UC10-007** | Intento de fraude con manipulación de historial | 1 | 5 | 5 | Audit inmutable + firmas PQC + triggers append-only | Security Lead |
| **RISK-DM-UC10-008** | Justificación con datos personales expuesta | 2 | 4 | 8 | Cifrado AES-256-GCM + control de acceso | DPO |
| **RISK-DM-UC10-009** | Volumen de versiones mayor al esperado | 3 | 4 | 12 | Capacity planning + auto-scaling + snapshot/delta optimization | SRE Lead |
| **RISK-DM-UC10-010** | Costos de storage exceden budget | 3 | 3 | 9 | FinOps monitoring + optimización | FinOps Lead |
| **RISK-DM-UC10-011** | Conversión incorrecta de unidades | 2 | 4 | 8 | Librería UCUM validada + tests exhaustivos | QA Lead |
| **RISK-DM-UC10-012** | Falsos positivos en detección de anomalías | 3 | 3 | 9 | Umbrales configurables + validación veterinaria + ML adaptativo | Data Scientist |
| **RISK-DM-UC10-013** | Performance degradada con historial largo | 3 | 3 | 9 | Indexación + particionamiento + caching | DBA Lead |
| **RISK-DM-UC10-014** | Incompatibilidad con HL7 FHIR | 2 | 4 | 8 | Validación de schemas FHIR + tests de interoperabilidad | Integration Lead |
| **RISK-DM-UC10-015** | Firma digital del Veterinario no válida | 1 | 5 | 5 | Validación de certificado + revocación + renovación automática | Security Lead |
| **RISK-DM-UC10-016** | Superposición temporal de versiones | 2 | 4 | 8 | Validación estricta de valid_from/valid_to + constraint UNIQUE | DBA Lead |
| **RISK-DM-UC10-017** | Versión vigente múltiple | 1 | 5 | 5 | Constraint UNIQUE en BD + validación en aplicación | DBA Lead |
| **RISK-DM-UC10-018** | Alertas sin configuración de umbrales/patrón | 2 | 3 | 6 | Validación estricta en aplicación | QA Lead |
| **RISK-DM-UC10-019** | Exportación en formato no soportado | 2 | 3 | 6 | Validación de formato en aplicación | QA Lead |
| **RISK-DM-UC10-020** | Sincronización no completada en < 5s | 3 | 3 | 9 | Monitoring de latencia + alertas | Integration Lead |

---

## 15. Referencias Cruzadas

### 15.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `04_Initial_Domain_Model.md` (UMA-10) | Entidades y VOs que se mapean a tablas |
| `08_Final_Class_Design.md` (UMA-10) | Clases que implementan el modelo |
| `09_Modern_Artifacts.md` (UMA-10) | Data Flow Diagrams |
| `11_UC_Specific_Security_Threats.md` (UMA-10) | Amenazas a datos |
| `13_Test_Strategy_and_Acceptance.md` (UMA-10) | Tests de modelo de datos |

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
| **HL7 FHIR R4** | HL7 International | https://www.hl7.org/fhir/ | Intercambio de datos clínicos |
| **UCUM** | Regenstrief Institute | https://unitsofmeasure.org/ | Unidades de medida en salud |
| **GDPR** | UE | https://gdpr.eu/ | Protección de datos |
| **GDPR Art. 5** | UE | https://gdpr.eu/article-5/ | Minimización de datos |
| **GDPR Art. 7** | UE | https://gdpr.eu/article-7/ | Consentimiento |
| **GDPR Art. 16** | UE | https://gdpr.eu/article-16/ | Derecho de rectificación |
| **GDPR Art. 20** | UE | https://gdpr.eu/article-20/ | Derecho a la portabilidad |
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
| **Regulatory** | UMA-15 API, UMA-17 API, SENASA API, HL7 FHIR Server | Validación regulatoria |
| **Circuit Breaker** | Cockatiel, Opossum | Resilience |
| **Job Scheduler** | Bull, Agenda | Periodic tasks |

---

## 16. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-30 | Gastón Ruiz | Creación inicial del modelo de datos específico con 17 tablas nuevas (atributos_versionados, versiones, snapshots, deltas, alertas_anomalias, alertas_tendencias, valores_atributo, unidades_medida, rangos_validos, periodos_vigencia, firmas_digitales, justificaciones, audit_entries, configuraciones_umbrales, patrones_tendencia, fhir_bundles, export_formats), 8 enums, ERD, schema PostgreSQL completo con constraints/índices/RLS/triggers append-only/triggers de validación temporal/triggers de cifrado/optimistic locking, JSON Schemas para APIs, 6 CloudEvents Schemas, Redis cache structures, S3 WORM structure, RLS policies, data masking views, retention policies, data lineage, seguridad/privacidad, migración, 11 ADRs y 20 riesgos |

---

## 17. Anexos

- **Anexo A:** Schema PostgreSQL completo (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/schema-uc10.sql`)
- **Anexo B:** JSON Schemas para APIs (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/json-schemas-uc10/`)
- **Anexo C:** CloudEvents Schemas (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/cloudevents-schemas-uc10/`)
- **Anexo D:** Redis Data Structures (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/redis-structures-uc10.md`)
- **Anexo E:** S3 Bucket Policy (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/s3-policy-uc10.json`)
- **Anexo F:** RLS Policies (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/rls-policies-uc10.sql`)
- **Anexo G:** Migration Scripts (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/migrations-uc10/`)
- **Anexo H:** Append-Only Triggers (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/append-only-triggers-uc10.sql`)
- **Anexo I:** Optimistic Locking Triggers (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/optimistic-locking-triggers-uc10.sql`)
- **Anexo J:** Temporal Validation Triggers (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/temporal-validation-triggers-uc10.sql`)
- **Anexo K:** Encryption Triggers (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/encryption-triggers-uc10.sql`)
- **Anexo L:** Public Views (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/public-views-uc10.sql`)
- **Anexo M:** Data Dictionary Global (`00_Global/G_Gobierno_Documental/05_Data_Dictionary.md`)
- **Anexo N:** PostgreSQL Documentation (`https://www.postgresql.org/docs/`)
- **Anexo O:** JSON Schema Specification (`https://json-schema.org/`)
- **Anexo P:** CloudEvents Specification (`https://cloudevents.io/`)
- **Anexo Q:** HL7 FHIR R4 Specification (`https://www.hl7.org/fhir/`)
- **Anexo R:** UCUM Specification (`https://unitsofmeasure.org/`)
- **Anexo S:** Escala de Condición Corporal de Henneke (1-9)
- **Anexo T:** GDPR Art. 5 - Minimización de Datos (`https://gdpr.eu/article-5/`)
- **Anexo U:** GDPR Art. 7 - Consentimiento (`https://gdpr.eu/article-7/`)
- **Anexo V:** GDPR Art. 16 - Derecho de Rectificación (`https://gdpr.eu/article-16/`)
- **Anexo W:** GDPR Art. 20 - Derecho a la Portabilidad (`https://gdpr.eu/article-20/`)
- **Anexo X:** Ley 14.346 - Bienestar Animal (`http://www.sai.gob.ar/`)
- **Anexo Y:** SENASA Resolución 211/2019 (`https://www.argentina.gob.ar/senasa`)
- **Anexo Z:** ISO 11784/11785 - Microchips (`https://www.iso.org/standard/16416.html`)
- **Anexo AA:** UELN Standard (WAHO) (`https://www.waho.org/`)
- **Anexo AB:** W3C DID Core Specification (`https://www.w3.org/TR/did-core/`)
- **Anexo AC:** RFC 3126 - Long-Term Validation (`https://tools.ietf.org/html/rfc3126`)
- **Anexo AD:** RFC 3161 - Timestamps (`https://tools.ietf.org/html/rfc3161`)
- **Anexo AE:** ISO 27001 - Security Management (`https://www.iso.org/standard/27001`)
- **Anexo AF:** SOC 2 Type II - Security Controls (`https://www.aicpa.org/`)
- **Anexo AG:** Catálogo de Atributos Versionables con Rangos por Raza y Edad
- **Anexo AH:** Especificación de Conversión de Unidades (UCUM)
- **Anexo AI:** Configuración de Firma Digital para Veterinarios
- **Anexo AJ:** Procedimiento de Detección de Anomalías y Tendencias
- **Anexo AK:** Procedimiento de Exportación de Historial Clínico
- **Anexo AL:** Procedimiento de Sincronización con UMA-15/17
- **Anexo AM:** Procedimiento de Notificación a SENASA
- **Anexo AN:** Procedimiento de Fallback y Reconciliación
- **Anexo AO:** Procedimiento de Auditoría de Cambios

---

<div align="center">
<i>馬 — "Caballo" — El modelo de datos como fundamento del sistema de gestión versionada de atributos en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-10 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>📊 Este documento contiene el modelo de datos específico del UC UMA-10. Acceso obligatorio para Data Architects, DBAs, Backend Developers, Veterinarios, Legal Counsel, Compliance Officers, DPOs y auditores.</i>
</div>