# 10_UC_Specific_Data_Model — Modelo de Datos Específico del UC UMA-08: Reseña Gráfica

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-08 — Reseña Gráfica (Gestión de Fotos e Imágenes)  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-27  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Modelo de Datos Específico — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Data Architects, DBAs, Backend Developers, Legal Counsel, Compliance Officers, DPOs y auditores de trazabilidad regulatoria y ética  
> **Estándar de Referencia:** SQL:2016, JSON Schema Draft 2020-12, CloudEvents 1.0.2, ISO 11179 (Metadata Registry), ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 25, W3C DID Core, EXIF 3.0  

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

Este **UC-Specific Data Model** define la **estructura de datos exacta** necesaria para implementar el caso de uso **UMA-08: Reseña Gráfica (Gestión de Fotos e Imágenes)**. A diferencia de los UCs anteriores (UMA-01/02 de creación, UMA-03 de regularización, UMA-04 de gestión CRUD, UMA-05 de detección de duplicados, UMA-06 de registro de nacimiento, UMA-07 de importación masiva), este UC introduce **nuevas entidades específicas** para el proceso de gestión multimedia, con particularidades críticas:

1. **Gestión de fotos** con soporte multi-formato (JPEG, PNG, HEIC, WebP, TIFF)
2. **Validación multi-formato** con verificación de integridad y autenticidad
3. **Cifrado automático** de fotos con AES-256-GCM al reposo
4. **Extracción de metadata EXIF** (cámara, fecha, GPS, autor)
5. **Geolocalización opcional** con consentimiento explícito del propietario
6. **Generación automática de miniaturas** (small, medium, large)
7. **Asociación con equinos** específicos con validación de pertenencia
8. **Múltiples fotos por equino** con ordenamiento y etiquetado
9. **Visibilidad configurable** por foto (pública, privada, restringida)
10. **Eliminación segura** con audit trail inmutable y cuarentena de 30 días
11. **Versionado de fotos** (reemplazo manteniendo historial)
12. **Detección de fotos duplicadas** por hash perceptual (pHash, dHash)
13. **Integración bidireccional** con UMA-15 (perfil integral) y UMA-16 (visibilidad)
14. **Fallback graceful** a S3 directo si CDN falla, queue local si S3 falla
15. **Protección especial** para datos sensibles (GDPR Art. 25) con cifrado AES-256-GCM
16. **Cumplimiento de estándares** ISO 11784/11785, UELN, SENASA Res. 211/2019, Ley 14.346, EXIF 3.0

### 1.2. Propósito

1. **Definir el esquema físico** de PostgreSQL para las entidades de UC08
2. **Especificar contratos de datos** para APIs (JSON Schema) y Eventos (CloudEvents)
3. **Diseñar estructuras de cache** en Redis para performance y circuit breakers
4. **Establecer políticas de almacenamiento** en S3 WORM para fotos cifradas y LTV Archives
5. **Garantizar integridad transaccional** mediante ACID y Unit of Work
6. **Garantizar inmutabilidad del audit trail** mediante triggers append-only
7. **Prevenir race conditions** mediante optimistic locking
8. **Garantizar seguridad y privacidad** mediante RLS, encriptación y audit trail
9. **Planificar la escalabilidad** mediante particionamiento
10. **Servir como fuente de verdad** para DBAs y desarrolladores backend
11. **Facilitar la trazabilidad** de datos desde el origen hasta el consumo
12. **Cumplir compliance regulatorio y ético** (ISO 11784/11785, UELN, SENASA, Ley 14.346, GDPR Art. 25)

### 1.3. Diferencias Clave con UCs Anteriores

| Aspecto | UMA-01 | UMA-02 | UMA-03 | UMA-04 | UMA-05 | UMA-06 | UMA-07 | UMA-08 |
|---------|--------|--------|--------|--------|--------|--------|--------|--------|
| **Operación principal** | INSERT | INSERT | UPDATE + INSERT | CRUD completo | Detect + Resolve | Create + Validate + Certify | Bulk Import + Transform | **Upload + Validate + Encrypt + Associate** |
| **Tabla principal** | `uma.equinos` | `uma.equinos_nn` | `uma.equinos` (update) | `uma.identificadores` | `uma.detecciones_duplicados` | `uma.nacimientos` | `uma.importaciones` | **`uma.fotos`** |
| **Tablas nuevas** | 5 | 8 | 3 | 5 | 11 | 12 | 14 | **14** (+ fotos, foto_versiones, foto_miniaturas, foto_tags, consentimientos_geolocalizacion, fotos_eliminadas, archivos_foto, metadata_exif, ubicaciones_gps, hashes_perceptuales, visibilidades_foto, checksums_foto, miniaturas_config, etiquetas) |
| **Enums** | 5 | 4 | 6 | 9 | 12 | 11 | 8 | **8** (+ formato_foto, visibilidad_foto, estado_foto, tipo_etiqueta, tamano_miniatura, tipo_consentimiento, estado_consentimiento, estado_eliminacion) |
| **Transacciones** | Simples | Simples | Complejas (6 ops) | CRUD con optimistic locking | Detect + Resolve atómico | Registro + Validación + Certificación atómico | Bulk Import + Transform + Async + Rollback atómico | **Upload + Validate + Encrypt + Associate atómico** |
| **Audit trail** | Básico | Básico | Exhaustivo (migración) | Exhaustivo (CRUD) | Exhaustivo + ML decisions + Ethics audit | Exhaustivo + genealogía + certificación + DNA | Exhaustivo + migración + transformación + validación + rollback | **Exhaustivo + multimedia + cifrado + versionado + eliminación** |
| **Append-only tables** | 0 | 0 | 3 | 2 | 2 | 3 | 3 | **3** (consentimientos_geolocalizacion, audit_entries, archivos_foto) |
| **Optimistic locking** | No | No | Sí | Sí | Sí | Sí | Sí | **Sí** (fotos, foto_versiones) |
| **Soft delete** | No | No | No | Sí | Sí | Sí | Sí | **Sí** (fotos, foto_versiones) |
| **Cifrado column-level** | No | No | No | No | Sí (features ML) | Sí (datos DNA, fotos) | Sí (datos legacy) | **Sí** (fotos + GPS) |
| **Circuit breaker state** | No | No | No | Sí | Sí (ML + GPU) | Sí (Stud Book + SENASA + KIZUSHI) | Sí (UMA-05 + UMA-04 + SENASA + Stud Books) | **Sí** (CDN + S3 + KIZUSHI + UMA-15 + UMA-16) |
| **Jobs de reintento** | No | No | No | No | No | Sí | Sí | **Sí** (notificaciones, sincronización CDN, reintento S3) |
| **Checkpoints** | No | No | No | No | No | No | Sí | **Sí** (para recovery de generación de miniaturas) |
| **Secuencias únicas** | No | No | No | No | No | Sí (UELN + código caso) | No | **No** (usa IDs de foto como identificadores únicos) |
| **Consentimientos** | No | No | No | No | No | Sí (DNA GDPR Art. 9) | Sí (datos legacy GDPR Art. 25) | **Sí** (geolocalización GDPR Art. 25) |

### 1.4. Alcance

Este documento cubre:

- ✅ **Modelo Lógico (ERD)** específico para UC08 con 6 entidades principales
- ✅ **Modelo Físico (DDL)** para PostgreSQL 15+ con 14 tablas nuevas, 8 enums, constraints, índices, RLS, triggers append-only, triggers de transición de estado, triggers de cifrado, optimistic locking
- ✅ **JSON Schemas** para Request/Response de API (SubirFoto, CambiarVisibilidad, VersionarFoto, FotoResponse, FotoListResponse, AuditTrailResponse)
- ✅ **CloudEvents Schema** para 10 eventos de dominio (FotoSubida, FotoEliminada, VisibilidadCambiada, FotoVersionada, DuplicadaDetectada, GeolocalizacionConsentida, ConsentimientoOtorgado, ConsentimientoRevocado, MiniaturaGenerada, HashCalculado)
- ✅ **Redis Data Structures** para cache, circuit breakers, distributed locks, checkpoints, secuencias
- ✅ **S3 Object Structure** para fotos cifradas, miniaturas, LTV Archives, scripts custom
- ✅ **Row Level Security (RLS)** para multi-tenancy
- ✅ **Triggers append-only** para audit trail inmutable
- ✅ **Triggers de cifrado** para fotos y GPS (AES-256-GCM)
- ✅ **Optimistic locking** con campo `version`
- ✅ **Soft delete** con campos `deleted_at` y `activo`
- ✅ **Estrategias de particionamiento** y escalabilidad
- ✅ **Data Lineage** y flujos de datos con clasificación de sensibilidad regulatoria/ética
- ✅ **Políticas de encriptación** y privacidad
- ✅ **Estrategia de migración** de esquema
- ✅ **10 ADRs** de modelado de datos específicos de UC08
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
| `04_Initial_Domain_Model.md` (UMA-08) | **Fuente**: entidades y VOs que se mapean a tablas |
| `08_Final_Class_Design.md` (UMA-08) | **Refina**: clases concretas con atributos |
| `09_Modern_Artifacts.md` (UMA-08) | **Complementa**: Data Flow Diagrams |
| `11_UC_Specific_Security_Threats.md` (UMA-08) | **Protege**: amenazas a datos |
| `10_Privacy_Retention_LegalHold.md` (EPIC) | **Rige**: políticas de privacidad y retención |
| `02_Equine_Lifecycle_State_Model.md` (EPIC) | **Complementa**: estado del equino |
| `04_Identifier_Standards.md` (EPIC) | **Complementa**: estándares de identificación |

---

## 2. Principios de Modelado de Datos

### 2.1. Los 18 Principios

| # | Principio | Descripción | Implementación en UC08 |
|---|-----------|-------------|----------------------|
| **DM1** | **Single Source of Truth** | Cada dato tiene una única fuente autorizada | `uma.fotos` es la fuente de gestión multimedia |
| **DM2** | **Normalization (3NF)** | Minimizar redundancia | Tablas separadas para fotos, versiones, miniaturas, tags, consentimientos, eliminadas |
| **DM3** | **Immutability for Audit** | Los datos históricos no se modifican | `uma.consentimientos_geolocalizacion`, `uma.audit_entries` son append-only |
| **DM4** | **Soft Deletes** | Los datos no se borran físicamente | Columnas `deleted_at` y `activo` en fotos, foto_versiones |
| **DM5** | **Multi-Tenancy Isolation** | Datos de tenants aislados | RLS (Row Level Security) por `tenant_id` |
| **DM6** | **Encryption at Rest** | Datos sensibles cifrados | AES-256-GCM para fotos y GPS |
| **DM7** | **Type Safety** | Tipos de datos estrictos | UUID, TIMESTAMPTZ, ENUMs, CHECK constraints |
| **DM8** | **Performance by Design** | Índices para queries críticos | Índices B-Tree en foto_id, equino_id, checksum, hash_perceptual |
| **DM9** | **Scalability** | Diseñado para crecer | Particionamiento por `tenant_id` y `fecha_creacion` |
| **DM10** | **Privacy by Default** | Minimización de datos expuestos | Vistas con masking para perfiles públicos |
| **DM11** | **Regulatory Compliance by Design** | Cumplimiento normativo integrado | ISO 11784/11785, UELN, SENASA, Ley 14.346 |
| **DM12** | **Ethics Compliance by Design** | Ética en IA y datos sensibles integrada | GDPR Art. 25 para fotos y GPS |
| **DM13** | **Multimedia-Aware** | Procesos multimedia modelados explícitamente | Tablas específicas para archivos, metadata, miniaturas, hashes |
| **DM14** | **Bulk-Operation-Aware** | Operaciones masivas modeladas con batch processing | Tablas de miniaturas, hashes perceptuales |
| **DM15** | **Async-Processing-Aware** | Procesamiento asíncrono con jobs en cola | Tablas de jobs_reintento, checkpoints |
| **DM16** | **Rollback-Aware** | Estrategias de recovery modeladas | Checkpoints, savepoints, audit trail de rollbacks |
| **DM17** | **Optimistic Locking** | Prevención de race conditions | Campo `version` en fotos, foto_versiones |
| **DM18** | **Versioning-Aware** | Versionado de fotos con preservación de historial | Tabla `foto_versiones` con snapshot |

### 2.2. Comparación: Modelo UMA-01 vs. UMA-02 vs. UMA-03 vs. UMA-04 vs. UMA-05 vs. UMA-06 vs. UMA-07 vs. UMA-08

| Aspecto | UMA-01 | UMA-02 | UMA-03 | UMA-04 | UMA-05 | UMA-06 | UMA-07 | UMA-08 |
|---------|--------|--------|--------|--------|--------|--------|--------|--------|
| **Tablas principales** | `equinos` | `equinos_nn` | `equinos` (update) | `identificadores` | `detecciones_duplicados` | `nacimientos` | `importaciones` | **`fotos`** |
| **Tablas de audit** | 0 | 0 | 3 | 2 | 2 | 3 | 3 | **3** (consentimientos_geolocalizacion, archivos_foto, audit_entries) |
| **Tablas de multimedia** | 0 | 0 | 0 | 0 | 0 | 0 | 0 | **6** (archivos_foto, metadata_exif, ubicaciones_gps, hashes_perceptuales, visibilidades_foto, miniaturas_config) |
| **Tablas de procesamiento** | 0 | 0 | 0 | 0 | 0 | 0 | 4 | **3** (foto_versiones, foto_miniaturas, foto_tags) |
| **Tablas de resultado** | 0 | 0 | 0 | 0 | 0 | 0 | 3 | **2** (fotos_eliminadas, etiquetas) |
| **Enums** | 5 | 4 | 6 | 9 | 12 | 11 | 8 | **8** |
| **Constraints CHECK** | 8 | 10 | 12 | 15 | 25+ | 30+ | 35+ | **35+** |
| **Triggers** | 1 | 3 | 5 | 8 | 12+ | 15+ | 18+ | **18+** |
| **Índices** | 10 | 15 | 18 | 20 | 30+ | 35+ | 40+ | **40+** |
| **Vistas** | 1 | 2 | 2 | 3 | 4 | 5 | 6 | **6** |
| **RLS Policies** | 4 | 7 | 7 | 5 | 8 | 10 | 12 | **14** |
| **Cifrado column-level** | No | No | No | No | Sí | Sí | Sí | **Sí** (fotos + GPS) |
| **Circuit breaker state** | No | No | No | Sí | Sí | Sí | Sí | **Sí** (5 circuit breakers) |
| **Jobs de reintento** | No | No | No | No | No | Sí | Sí | **Sí** |
| **Checkpoints** | No | No | No | No | No | No | Sí | **Sí** |
| **Consentimientos** | No | No | No | No | No | Sí | Sí | **Sí** (geolocalización GDPR Art. 25) |
| **Secuencias únicas** | No | No | No | No | No | Sí | No | **No** (usa IDs de foto) |

---

## 3. Modelo Lógico de Datos (ERD)

### 3.1. Diagrama Entidad-Relación

```mermaid
%%{init: {'theme': 'dark'}}%%
erDiagram
    EQUINO ||--o{ FOTO : "tiene fotos"
    FOTO ||--o{ FOTO_VERSION : "tiene versiones"
    FOTO ||--o{ FOTO_MINIATURA : "tiene miniaturas"
    FOTO ||--o{ FOTO_TAG : "tiene etiquetas"
    FOTO ||--o| CONSENTIMIENTO_GEO : "tiene consentimiento GPS"
    FOTO ||--o| FOTO_ELIMINADA : "historial de eliminaciones"
    FOTO ||--|| ARCHIVO_FOTO : "archivo"
    FOTO ||--|| METADATA_EXIF : "metadata"
    FOTO ||--o| UBICACION_GPS : "ubicacion"
    FOTO ||--|| HASH_PERCEPTUAL : "hash"
    FOTO ||--|| CHECKSUM_FOTO : "checksum"
    FOTO ||--|| VISIBILIDAD_FOTO : "visibilidad"
    FOTO_VERSION ||--|| ARCHIVO_FOTO : "archivo version"
    FOTO_VERSION ||--|| CHECKSUM_FOTO : "checksum version"
    FOTO_MINIATURA ||--|| MINIATURA_CONFIG : "config"
    FOTO_TAG ||--|| ETIQUETA : "etiqueta"
    AUDIT_ENTRY ||--|| FIRMA_HIBRIDA : "firmado con"

    EQUINO {
        uuid id PK
        varchar did_definitivo UK
        varchar nombre
        enum estado_vital
        uuid tenant_id FK
        integer version
    }

    FOTO {
        uuid id PK
        uuid equino_id FK
        uuid archivo_id FK
        uuid metadata_id FK
        uuid ubicacion_id FK
        uuid hash_perceptual_id FK
        uuid checksum_id FK
        uuid visibilidad_id FK
        enum estado
        uuid tenant_id
        integer version
        boolean activo
        timestamptz deleted_at
        timestamptz created_at
        timestamptz updated_at
    }

    FOTO_VERSION {
        uuid id PK
        uuid foto_id FK
        integer numero_version
        uuid archivo_id FK
        uuid checksum_id FK
        uuid metadata_id FK
        timestamptz fecha_version
        uuid tenant_id
    }

    FOTO_MINIATURA {
        uuid id PK
        uuid foto_id FK
        enum tamano
        integer ancho
        integer alto
        varchar cdn_url
        varchar s3_key
        uuid tenant_id
    }

    FOTO_TAG {
        uuid id PK
        uuid foto_id FK
        uuid etiqueta_id FK
        enum tipo
        uuid tenant_id
    }

    CONSENTIMIENTO_GEO {
        uuid id PK
        varchar actor_did
        uuid foto_id FK
        enum tipo_consentimiento
        integer version
        enum estado
        timestamptz fecha_otorgamiento
        timestamptz fecha_revocacion
        jsonb firma_digital
        uuid tenant_id
    }

    FOTO_ELIMINADA {
        uuid id PK
        uuid foto_id FK
        timestamptz fecha_eliminacion
        timestamptz fecha_eliminacion_definitiva
        enum estado
        varchar s3_key
        uuid tenant_id
    }

    ARCHIVO_FOTO {
        uuid id PK
        varchar nombre
        enum formato
        bigint tamano
        integer ancho
        integer alto
        varchar checksum
        timestamptz fecha_subida
        boolean cifrado
        jsonb datos_cifrados
        uuid tenant_id
    }

    METADATA_EXIF {
        uuid id PK
        varchar camara_marca
        varchar camara_modelo
        timestamptz fecha_toma
        varchar autor
        boolean sanitizada
        uuid tenant_id
    }

    UBICACION_GPS {
        uuid id PK
        decimal latitud
        decimal longitud
        decimal precision
        boolean cifrado
        jsonb datos_cifrados
        uuid tenant_id
    }

    HASH_PERCEPTUAL {
        uuid id PK
        varchar valor
        varchar algoritmo
        uuid tenant_id
    }

    CHECKSUM_FOTO {
        uuid id PK
        varchar valor
        varchar algoritmo
        uuid tenant_id
    }

    VISIBILIDAD_FOTO {
        uuid id PK
        enum tipo
        jsonb roles_permitidos
        uuid tenant_id
    }

    MINIATURA_CONFIG {
        uuid id PK
        enum tamano
        integer ancho
        integer alto
    }

    ETIQUETA {
        uuid id PK
        varchar nombre
        varchar color
        uuid tenant_id
    }

    AUDIT_ENTRY {
        uuid id PK
        varchar actor_did
        varchar accion
        varchar recurso
        timestamptz fecha
        jsonb firma_pqc
        varchar ltv_archive_ref
        uuid tenant_id
    }

    FIRMA_HIBRIDA {
        uuid id PK
        varchar clasica
        varchar pqc
        timestamptz timestamp
        varchar ltv_archive_ref
    }
```

### 3.2. Descripción de Entidades

| Entidad | Tipo | Descripción | Cardinalidad con Foto | Operación en UC08 |
|---------|------|-------------|----------------------|-------------------|
| **equinos** | Aggregate Root | Datos principales del equino (lectura + versionado) | 1 | READ + UPDATE version |
| **fotos** | Entity principal | Gestión de fotos multimedia | 1 | **CRUD completo** |
| **foto_versiones** | Entity de versión | Versiones históricas de fotos | 0..* | INSERT + UPDATE |
| **foto_miniaturas** | Entity de miniatura | Miniaturas generadas (small, medium, large) | 0..* | INSERT + UPDATE |
| **foto_tags** | Entity de tag | Etiquetas asociadas a fotos | 0..* | INSERT + UPDATE |
| **consentimientos_geolocalizacion** | Entity de consentimiento | Consentimientos explícitos para GPS (append-only) | 0..1 | INSERT (append-only) |
| **fotos_eliminadas** | Entity de eliminación | Fotos eliminadas en cuarentena | 0..1 | INSERT + UPDATE |
| **archivos_foto** | Entity de archivo | Archivos de fotos (cifrado automático) | 0..* | INSERT (append-only) |
| **metadata_exif** | Entity de metadata | Metadata EXIF extraída y sanitizada | 0..* | INSERT + UPDATE |
| **ubicaciones_gps** | Entity de ubicación | Ubicaciones GPS cifradas | 0..1 | INSERT (cifrado) |
| **hashes_perceptuales** | Entity de hash | Hashes perceptuales para detección de duplicadas | 0..* | INSERT |
| **checksums_foto** | Entity de checksum | Checksums SHA-256 para integridad | 0..* | INSERT |
| **visibilidades_foto** | Entity de visibilidad | Configuraciones de visibilidad | 0..* | INSERT + UPDATE |
| **miniaturas_config** | Entity de configuración | Configuraciones de miniaturas | 0..* | INSERT |
| **etiquetas** | Entity de etiqueta | Etiquetas reutilizables | 0..* | INSERT + UPDATE |
| **audit_entries** | Entity de audit | Audit trail inmutable (append-only) | 0..* | INSERT (append-only) |

### 3.3. Value Objects (Embedded en Tablas)

| Value Object | Tabla | Columna | Tipo | Descripción |
|--------------|-------|---------|------|-------------|
| **ArchivoFoto** | fotos | archivo_id | UUID FK | Referencia a archivo de foto |
| **FormatoFoto** | archivos_foto | formato | ENUM | Formato del archivo |
| **MetadataEXIF** | fotos | metadata_id | UUID FK | Referencia a metadata |
| **UbicacionGPS** | fotos | ubicacion_id | UUID FK | Referencia a ubicación GPS |
| **HashPerceptual** | fotos | hash_perceptual_id | UUID FK | Referencia a hash perceptual |
| **VisibilidadFoto** | fotos | visibilidad_id | UUID FK | Referencia a visibilidad |
| **ChecksumFoto** | fotos | checksum_id | UUID FK | Referencia a checksum |
| **MiniaturaConfig** | foto_miniaturas | tamano | ENUM | Configuración de miniatura |
| **Etiqueta** | foto_tags | etiqueta_id | UUID FK | Referencia a etiqueta |
| **AuditEntry** | audit_entries | (varias columnas) | — | Entrada de audit trail |
| **FirmaHibrida** | audit_entries | firma_pqc | JSONB | Ed25519 + ML-DSA-65 + timestamp + LTV |
| **DatosCifrados** | archivos_foto, ubicaciones_gps | datos_cifrados | JSONB | Datos cifrados con AES-256-GCM |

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

-- NUEVAS enumeraciones para UC08
CREATE TYPE uma.formato_foto_enum AS ENUM (
    'JPEG',
    'PNG',
    'HEIC',
    'WebP',
    'TIFF'
);

CREATE TYPE uma.estado_foto_enum AS ENUM (
    'Activa',
    'Versionada',
    'Eliminada',
    'EnCuarentena'
);

CREATE TYPE uma.visibilidad_foto_enum AS ENUM (
    'Publica',
    'Privada',
    'Restringida'
);

CREATE TYPE uma.tipo_etiqueta_enum AS ENUM (
    'Clinica',
    'Institucional',
    'Personal',
    'Rescate',
    'Tratamiento',
    'Otro'
);

CREATE TYPE uma.tamano_miniatura_enum AS ENUM (
    'Small',
    'Medium',
    'Large'
);

CREATE TYPE uma.tipo_consentimiento_enum AS ENUM (
    'Geolocalizacion',
    'UsoComercial',
    'CompartirTerceros'
);

CREATE TYPE uma.estado_consentimiento_enum AS ENUM (
    'Otorgado',
    'Revocado',
    'Expirado'
);

CREATE TYPE uma.estado_eliminacion_enum AS ENUM (
    'EnCuarentena',
    'Eliminado',
    'Restaurado'
);
```

### 4.2. Tabla Principal: `uma.fotos` (CRUD Completo)

```sql
-- Tabla principal de fotos
CREATE TABLE uma.fotos (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    equino_id UUID NOT NULL REFERENCES uma.equinos(id),
    archivo_id UUID NOT NULL REFERENCES uma.archivos_foto(id),
    metadata_id UUID NOT NULL REFERENCES uma.metadata_exif(id),
    ubicacion_id UUID REFERENCES uma.ubicaciones_gps(id),
    hash_perceptual_id UUID NOT NULL REFERENCES uma.hashes_perceptuales(id),
    checksum_id UUID NOT NULL REFERENCES uma.checksums_foto(id),
    visibilidad_id UUID NOT NULL REFERENCES uma.visibilidades_foto(id),
    estado uma.estado_foto_enum NOT NULL DEFAULT 'Activa',
    tenant_id UUID NOT NULL,
    version INTEGER NOT NULL DEFAULT 1,
    activo BOOLEAN NOT NULL DEFAULT TRUE,
    deleted_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de foto
    CONSTRAINT chk_fotos_estado CHECK (
        estado IN ('Activa', 'Versionada', 'Eliminada', 'EnCuarentena')
    ),
    
    -- Constraints de soft delete
    CONSTRAINT chk_fotos_soft_delete CHECK (
        (deleted_at IS NULL AND activo = TRUE) OR
        (deleted_at IS NOT NULL AND activo = FALSE)
    ),
    
    -- Constraints de tenant
    CONSTRAINT chk_fotos_tenant CHECK (
        tenant_id IS NOT NULL
    )
);

-- Índices críticos para UC08
CREATE INDEX idx_fotos_equino ON uma.fotos(equino_id);
CREATE INDEX idx_fotos_archivo ON uma.fotos(archivo_id);
CREATE INDEX idx_fotos_metadata ON uma.fotos(metadata_id);
CREATE INDEX idx_fotos_ubicacion ON uma.fotos(ubicacion_id) WHERE ubicacion_id IS NOT NULL;
CREATE INDEX idx_fotos_hash_perceptual ON uma.fotos(hash_perceptual_id);
CREATE INDEX idx_fotos_checksum ON uma.fotos(checksum_id);
CREATE INDEX idx_fotos_visibilidad ON uma.fotos(visibilidad_id);
CREATE INDEX idx_fotos_estado ON uma.fotos(estado);
CREATE INDEX idx_fotos_tenant ON uma.fotos(tenant_id);
CREATE INDEX idx_fotos_fecha ON uma.fotos(created_at DESC);
CREATE INDEX idx_fotos_activas ON uma.fotos(estado) WHERE deleted_at IS NULL AND activo = TRUE AND estado IN ('Activa', 'Versionada');
CREATE INDEX idx_fotos_eliminadas ON uma.fotos(estado) WHERE deleted_at IS NULL AND estado IN ('Eliminada', 'EnCuarentena');

-- Trigger para updated_at
CREATE OR REPLACE FUNCTION uma.update_fotos_updated_at()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER fotos_updated_at
    BEFORE UPDATE ON uma.fotos
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_fotos_updated_at();

-- Trigger para validar transiciones de estado
CREATE OR REPLACE FUNCTION uma.validar_transicion_estado_foto()
RETURNS TRIGGER AS $$
BEGIN
    -- Transiciones válidas según máquina de estados
    IF OLD.estado = 'Activa' AND NEW.estado NOT IN ('Versionada', 'Eliminada', 'EnCuarentena') THEN
        RAISE EXCEPTION 'Transicion invalida: Activa → %', NEW.estado;
    END IF;
    
    IF OLD.estado = 'Versionada' AND NEW.estado NOT IN ('Eliminada', 'EnCuarentena') THEN
        RAISE EXCEPTION 'Transicion invalida: Versionada → %', NEW.estado;
    END IF;
    
    IF OLD.estado = 'EnCuarentena' AND NEW.estado NOT IN ('Activa', 'Eliminada') THEN
        RAISE EXCEPTION 'Transicion invalida: EnCuarentena → %', NEW.estado;
    END IF;
    
    IF OLD.estado IN ('Eliminada') THEN
        RAISE EXCEPTION 'No se permite transicion desde estado %', OLD.estado;
    END IF;
    
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER fotos_validar_transicion_estado
    BEFORE UPDATE OF estado ON uma.fotos
    FOR EACH ROW
    WHEN (OLD.estado IS DISTINCT FROM NEW.estado)
    EXECUTE FUNCTION uma.validar_transicion_estado_foto();

-- Trigger para optimistic locking
CREATE OR REPLACE FUNCTION uma.validar_optimistic_locking_fotos()
RETURNS TRIGGER AS $$
BEGIN
    IF NEW.version <= OLD.version THEN
        RAISE EXCEPTION 'Optimistic locking conflict: expected version > %, got %', OLD.version, NEW.version;
    END IF;
    
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER fotos_optimistic_locking
    BEFORE UPDATE ON uma.fotos
    FOR EACH ROW
    WHEN (OLD.version IS DISTINCT FROM NEW.version)
    EXECUTE FUNCTION uma.validar_optimistic_locking_fotos();

-- RLS
ALTER TABLE uma.fotos ENABLE ROW LEVEL SECURITY;
CREATE POLICY fotos_tenant_isolation ON uma.fotos
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT, UPDATE ON uma.fotos TO uma_app_role;
REVOKE DELETE ON uma.fotos FROM uma_app_role; -- Solo soft delete
```

### 4.3. Tabla Nueva: `uma.foto_versiones`

```sql
-- Tabla de versiones de fotos
CREATE TABLE uma.foto_versiones (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    foto_id UUID NOT NULL REFERENCES uma.fotos(id) ON DELETE CASCADE,
    numero_version INTEGER NOT NULL,
    archivo_id UUID NOT NULL REFERENCES uma.archivos_foto(id),
    checksum_id UUID NOT NULL REFERENCES uma.checksums_foto(id),
    metadata_id UUID REFERENCES uma.metadata_exif(id),
    fecha_version TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de version
    CONSTRAINT chk_versiones_numero CHECK (numero_version > 0),
    CONSTRAINT chk_versiones_fecha CHECK (
        fecha_version <= NOW()
    ),
    
    -- Unicidad
    CONSTRAINT uk_versiones_foto_numero UNIQUE (foto_id, numero_version)
);

-- Índices
CREATE INDEX idx_versiones_foto ON uma.foto_versiones(foto_id);
CREATE INDEX idx_versiones_numero ON uma.foto_versiones(numero_version);
CREATE INDEX idx_versiones_tenant ON uma.foto_versiones(tenant_id);
CREATE INDEX idx_versiones_fecha ON uma.foto_versiones(fecha_version DESC);

-- Trigger para updated_at
CREATE TRIGGER versiones_updated_at
    BEFORE UPDATE ON uma.foto_versiones
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_fotos_updated_at();

-- RLS
ALTER TABLE uma.foto_versiones ENABLE ROW LEVEL SECURITY;
CREATE POLICY versiones_tenant_isolation ON uma.foto_versiones
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT, UPDATE ON uma.foto_versiones TO uma_app_role;
REVOKE DELETE ON uma.foto_versiones FROM uma_app_role;
```

### 4.4. Tabla Nueva: `uma.foto_miniaturas`

```sql
-- Tabla de miniaturas de fotos
CREATE TABLE uma.foto_miniaturas (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    foto_id UUID NOT NULL REFERENCES uma.fotos(id) ON DELETE CASCADE,
    tamano uma.tamano_miniatura_enum NOT NULL,
    ancho INTEGER NOT NULL,
    alto INTEGER NOT NULL,
    cdn_url VARCHAR(500) NOT NULL,
    s3_key VARCHAR(500) NOT NULL,
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de miniatura
    CONSTRAINT chk_miniaturas_dimensiones CHECK (ancho > 0 AND alto > 0),
    CONSTRAINT chk_miniaturas_cdn CHECK (cdn_url ~ '^https?://'),
    CONSTRAINT chk_miniaturas_s3 CHECK (LENGTH(s3_key) > 0),
    
    -- Unicidad
    CONSTRAINT uk_miniaturas_foto_tamano UNIQUE (foto_id, tamano)
);

-- Índices
CREATE INDEX idx_miniaturas_foto ON uma.foto_miniaturas(foto_id);
CREATE INDEX idx_miniaturas_tamano ON uma.foto_miniaturas(tamano);
CREATE INDEX idx_miniaturas_tenant ON uma.foto_miniaturas(tenant_id);

-- Trigger para updated_at
CREATE TRIGGER miniaturas_updated_at
    BEFORE UPDATE ON uma.foto_miniaturas
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_fotos_updated_at();

-- RLS
ALTER TABLE uma.foto_miniaturas ENABLE ROW LEVEL SECURITY;
CREATE POLICY miniaturas_tenant_isolation ON uma.foto_miniaturas
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT, UPDATE, DELETE ON uma.foto_miniaturas TO uma_app_role;
```

### 4.5. Tabla Nueva: `uma.foto_tags`

```sql
-- Tabla de tags de fotos
CREATE TABLE uma.foto_tags (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    foto_id UUID NOT NULL REFERENCES uma.fotos(id) ON DELETE CASCADE,
    etiqueta_id UUID NOT NULL REFERENCES uma.etiquetas(id),
    tipo uma.tipo_etiqueta_enum NOT NULL,
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de tag
    CONSTRAINT chk_tags_tipo CHECK (
        tipo IN ('Clinica', 'Institucional', 'Personal', 'Rescate', 'Tratamiento', 'Otro')
    ),
    
    -- Unicidad
    CONSTRAINT uk_tags_foto_etiqueta UNIQUE (foto_id, etiqueta_id)
);

-- Índices
CREATE INDEX idx_tags_foto ON uma.foto_tags(foto_id);
CREATE INDEX idx_tags_etiqueta ON uma.foto_tags(etiqueta_id);
CREATE INDEX idx_tags_tipo ON uma.foto_tags(tipo);
CREATE INDEX idx_tags_tenant ON uma.foto_tags(tenant_id);

-- RLS
ALTER TABLE uma.foto_tags ENABLE ROW LEVEL SECURITY;
CREATE POLICY tags_tenant_isolation ON uma.foto_tags
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT, UPDATE, DELETE ON uma.foto_tags TO uma_app_role;
```

### 4.6. Tabla Nueva: `uma.consentimientos_geolocalizacion` (Append-Only)

```sql
-- Tabla de consentimientos de geolocalizacion (append-only)
CREATE TABLE uma.consentimientos_geolocalizacion (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    actor_did VARCHAR(255) NOT NULL,
    foto_id UUID NOT NULL REFERENCES uma.fotos(id) ON DELETE CASCADE,
    tipo_consentimiento uma.tipo_consentimiento_enum NOT NULL,
    version INTEGER NOT NULL DEFAULT 1,
    estado uma.estado_consentimiento_enum NOT NULL DEFAULT 'Otorgado',
    fecha_otorgamiento TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    fecha_revocacion TIMESTAMPTZ,
    firma_digital JSONB NOT NULL,
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de consentimiento
    CONSTRAINT chk_consentimientos_actor_did CHECK (actor_did ~ '^did:hayate:'),
    CONSTRAINT chk_consentimientos_tipo CHECK (tipo_consentimiento IN ('Geolocalizacion', 'UsoComercial', 'CompartirTerceros')),
    CONSTRAINT chk_consentimientos_version CHECK (version >= 1),
    CONSTRAINT chk_consentimientos_fecha_otorgamiento CHECK (fecha_otorgamiento <= NOW()),
    CONSTRAINT chk_consentimientos_fecha_revocacion CHECK (
        fecha_revocacion IS NULL OR fecha_revocacion >= fecha_otorgamiento
    ),
    CONSTRAINT chk_consentimientos_estado_revocado CHECK (
        estado != 'Revocado' OR fecha_revocacion IS NOT NULL
    ),
    CONSTRAINT chk_consentimientos_firma CHECK (
        firma_digital ? 'algoritmo' AND
        firma_digital ? 'valor' AND
        firma_digital ? 'timestamp'
    ),
    
    -- Unicidad
    CONSTRAINT uk_consentimientos_actor_foto_tipo_version UNIQUE (actor_did, foto_id, tipo_consentimiento, version)
);

-- Índices
CREATE INDEX idx_consentimientos_actor ON uma.consentimientos_geolocalizacion(actor_did);
CREATE INDEX idx_consentimientos_foto ON uma.consentimientos_geolocalizacion(foto_id);
CREATE INDEX idx_consentimientos_tipo ON uma.consentimientos_geolocalizacion(tipo_consentimiento);
CREATE INDEX idx_consentimientos_estado ON uma.consentimientos_geolocalizacion(estado);
CREATE INDEX idx_consentimientos_tenant ON uma.consentimientos_geolocalizacion(tenant_id);
CREATE INDEX idx_consentimientos_fecha ON uma.consentimientos_geolocalizacion(fecha_otorgamiento DESC);
CREATE INDEX idx_consentimientos_firma ON uma.consentimientos_geolocalizacion USING GIN (firma_digital);

-- Triggers para prevenir modificaciones (append-only)
CREATE OR REPLACE FUNCTION uma.prevent_consentimientos_update()
RETURNS TRIGGER AS $$
BEGIN
    RAISE EXCEPTION 'No se permite modificar consentimientos_geolocalizacion. Tabla es append-only.';
    RETURN NULL;
END;
$$ language 'plpgsql';

CREATE TRIGGER consentimientos_no_update
    BEFORE UPDATE ON uma.consentimientos_geolocalizacion
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_consentimientos_update();

CREATE TRIGGER consentimientos_no_delete
    BEFORE DELETE ON uma.consentimientos_geolocalizacion
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_consentimientos_update();

-- RLS
ALTER TABLE uma.consentimientos_geolocalizacion ENABLE ROW LEVEL SECURITY;
CREATE POLICY consentimientos_tenant_isolation ON uma.consentimientos_geolocalizacion
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants (append-only, acceso restringido por GDPR Art. 25)
REVOKE UPDATE, DELETE ON uma.consentimientos_geolocalizacion FROM PUBLIC;
GRANT INSERT, SELECT ON uma.consentimientos_geolocalizacion TO uma_app_role;
GRANT SELECT ON uma.consentimientos_geolocalizacion TO uma_dpo_role;
GRANT SELECT ON uma.consentimientos_geolocalizacion TO uma_audit_role;
```

### 4.7. Tabla Nueva: `uma.fotos_eliminadas`

```sql
-- Tabla de fotos eliminadas
CREATE TABLE uma.fotos_eliminadas (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    foto_id UUID NOT NULL REFERENCES uma.fotos(id) ON DELETE CASCADE,
    fecha_eliminacion TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    fecha_eliminacion_definitiva TIMESTAMPTZ NOT NULL,
    estado uma.estado_eliminacion_enum NOT NULL DEFAULT 'EnCuarentena',
    s3_key VARCHAR(500) NOT NULL,
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de eliminacion
    CONSTRAINT chk_eliminadas_fecha CHECK (fecha_eliminacion <= NOW()),
    CONSTRAINT chk_eliminadas_fecha_definitiva CHECK (
        fecha_eliminacion_definitiva = fecha_eliminacion + INTERVAL '30 days'
    ),
    CONSTRAINT chk_eliminadas_s3_key CHECK (LENGTH(s3_key) > 0)
);

-- Índices
CREATE INDEX idx_eliminadas_foto ON uma.fotos_eliminadas(foto_id);
CREATE INDEX idx_eliminadas_estado ON uma.fotos_eliminadas(estado);
CREATE INDEX idx_eliminadas_fecha_definitiva ON uma.fotos_eliminadas(fecha_eliminacion_definitiva);
CREATE INDEX idx_eliminadas_tenant ON uma.fotos_eliminadas(tenant_id);

-- Trigger para updated_at
CREATE TRIGGER eliminadas_updated_at
    BEFORE UPDATE ON uma.fotos_eliminadas
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_fotos_updated_at();

-- RLS
ALTER TABLE uma.fotos_eliminadas ENABLE ROW LEVEL SECURITY;
CREATE POLICY eliminadas_tenant_isolation ON uma.fotos_eliminadas
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT, UPDATE ON uma.fotos_eliminadas TO uma_app_role;
REVOKE DELETE ON uma.fotos_eliminadas FROM uma_app_role;
```

### 4.8. Tabla Nueva: `uma.archivos_foto` (Cifrado Automático)

```sql
-- Tabla de archivos de fotos con cifrado automatico
CREATE TABLE uma.archivos_foto (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    nombre VARCHAR(255) NOT NULL,
    formato uma.formato_foto_enum NOT NULL,
    tamano BIGINT NOT NULL,
    ancho INTEGER NOT NULL,
    alto INTEGER NOT NULL,
    checksum VARCHAR(64) NOT NULL,
    fecha_subida TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    datos_cifrados JSONB NOT NULL,
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de archivo
    CONSTRAINT chk_archivos_nombre CHECK (LENGTH(TRIM(nombre)) > 0 AND LENGTH(TRIM(nombre)) <= 255),
    CONSTRAINT chk_archivos_tamano CHECK (tamano > 0 AND tamano <= 52428800), -- 50MB
    CONSTRAINT chk_archivos_dimensiones CHECK (ancho >= 100 AND ancho <= 10000 AND alto >= 100 AND alto <= 10000),
    CONSTRAINT chk_archivos_checksum CHECK (LENGTH(checksum) = 64),
    CONSTRAINT chk_archivos_fecha CHECK (fecha_subida <= NOW()),
    CONSTRAINT chk_archivos_datos_cifrados CHECK (
        datos_cifrados ? 'encrypted' AND (datos_cifrados->>'encrypted')::BOOLEAN = TRUE
    ),
    
    -- Unicidad
    CONSTRAINT uk_archivos_checksum_tenant UNIQUE (checksum, tenant_id)
);

-- Índices
CREATE INDEX idx_archivos_formato ON uma.archivos_foto(formato);
CREATE INDEX idx_archivos_tenant ON uma.archivos_foto(tenant_id);
CREATE INDEX idx_archivos_fecha ON uma.archivos_foto(fecha_subida DESC);
CREATE INDEX idx_archivos_checksum ON uma.archivos_foto(checksum);

-- Trigger para cifrado automatico de datos
CREATE OR REPLACE FUNCTION uma.cifrar_datos_foto()
RETURNS TRIGGER AS $$
BEGIN
    -- Cifrar datos con AES-256-GCM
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

CREATE TRIGGER archivos_cifrar_datos
    BEFORE INSERT OR UPDATE OF datos_cifrados ON uma.archivos_foto
    FOR EACH ROW
    EXECUTE FUNCTION uma.cifrar_datos_foto();

-- RLS
ALTER TABLE uma.archivos_foto ENABLE ROW LEVEL SECURITY;
CREATE POLICY archivos_tenant_isolation ON uma.archivos_foto
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants (acceso restringido)
REVOKE UPDATE, DELETE ON uma.archivos_foto FROM PUBLIC;
GRANT INSERT, SELECT ON uma.archivos_foto TO uma_app_role;
```

### 4.9. Tabla Nueva: `uma.metadata_exif`

```sql
-- Tabla de metadata EXIF
CREATE TABLE uma.metadata_exif (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    camara_marca VARCHAR(100) NOT NULL,
    camara_modelo VARCHAR(100) NOT NULL,
    fecha_toma TIMESTAMPTZ NOT NULL,
    autor VARCHAR(255),
    sanitizada BOOLEAN NOT NULL DEFAULT FALSE,
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de metadata
    CONSTRAINT chk_metadata_camara_marca CHECK (LENGTH(TRIM(camara_marca)) > 0),
    CONSTRAINT chk_metadata_camara_modelo CHECK (LENGTH(TRIM(camara_modelo)) > 0),
    CONSTRAINT chk_metadata_fecha_toma CHECK (fecha_toma <= NOW())
);

-- Índices
CREATE INDEX idx_metadata_tenant ON uma.metadata_exif(tenant_id);
CREATE INDEX idx_metadata_fecha ON uma.metadata_exif(fecha_toma DESC);

-- Trigger para updated_at
CREATE TRIGGER metadata_updated_at
    BEFORE UPDATE ON uma.metadata_exif
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_fotos_updated_at();

-- RLS
ALTER TABLE uma.metadata_exif ENABLE ROW LEVEL SECURITY;
CREATE POLICY metadata_tenant_isolation ON uma.metadata_exif
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT, UPDATE ON uma.metadata_exif TO uma_app_role;
REVOKE DELETE ON uma.metadata_exif FROM uma_app_role;
```

### 4.10. Tabla Nueva: `uma.ubicaciones_gps` (Cifrado Automático)

```sql
-- Tabla de ubicaciones GPS con cifrado automatico
CREATE TABLE uma.ubicaciones_gps (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    latitud DECIMAL(10, 8) NOT NULL,
    longitud DECIMAL(11, 8) NOT NULL,
    precision DECIMAL(5, 2) NOT NULL,
    cifrado BOOLEAN NOT NULL DEFAULT TRUE,
    datos_cifrados JSONB NOT NULL,
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de ubicacion
    CONSTRAINT chk_ubicaciones_latitud CHECK (latitud >= -90 AND latitud <= 90),
    CONSTRAINT chk_ubicaciones_longitud CHECK (longitud >= -180 AND longitud <= 180),
    CONSTRAINT chk_ubicaciones_precision CHECK (precision > 0),
    CONSTRAINT chk_ubicaciones_datos_cifrados CHECK (
        datos_cifrados ? 'encrypted' AND (datos_cifrados->>'encrypted')::BOOLEAN = TRUE
    )
);

-- Índices
CREATE INDEX idx_ubicaciones_tenant ON uma.ubicaciones_gps(tenant_id);
CREATE INDEX idx_ubicaciones_cifrado ON uma.ubicaciones_gps(cifrado);

-- Trigger para cifrado automatico de datos GPS
CREATE OR REPLACE FUNCTION uma.cifrar_datos_gps()
RETURNS TRIGGER AS $$
BEGIN
    -- Cifrar datos GPS con AES-256-GCM
    NEW.datos_cifrados = jsonb_build_object(
        'encrypted', TRUE,
        'algorithm', 'AES-256-GCM',
        'latitud', pgp_sym_encrypt(NEW.latitud::TEXT, current_setting('app.gps_encryption_key')),
        'longitud', pgp_sym_encrypt(NEW.longitud::TEXT, current_setting('app.gps_encryption_key')),
        'precision', pgp_sym_encrypt(NEW.precision::TEXT, current_setting('app.gps_encryption_key')),
        'iv', encode(gen_random_bytes(12), 'hex'),
        'timestamp', NOW()
    );
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER ubicaciones_cifrar_datos
    BEFORE INSERT OR UPDATE OF datos_cifrados ON uma.ubicaciones_gps
    FOR EACH ROW
    EXECUTE FUNCTION uma.cifrar_datos_gps();

-- RLS
ALTER TABLE uma.ubicaciones_gps ENABLE ROW LEVEL SECURITY;
CREATE POLICY ubicaciones_tenant_isolation ON uma.ubicaciones_gps
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants (acceso restringido por GDPR Art. 25)
REVOKE UPDATE, DELETE ON uma.ubicaciones_gps FROM PUBLIC;
GRANT INSERT, SELECT ON uma.ubicaciones_gps TO uma_app_role;
GRANT SELECT ON uma.ubicaciones_gps TO uma_dpo_role;
```

### 4.11. Tabla Nueva: `uma.hashes_perceptuales`

```sql
-- Tabla de hashes perceptuales
CREATE TABLE uma.hashes_perceptuales (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    valor VARCHAR(255) NOT NULL,
    algoritmo VARCHAR(50) NOT NULL,
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de hash
    CONSTRAINT chk_hashes_valor CHECK (LENGTH(TRIM(valor)) > 0),
    CONSTRAINT chk_hashes_algoritmo CHECK (algoritmo IN ('pHash', 'dHash')),
    
    -- Unicidad
    CONSTRAINT uk_hashes_valor_algoritmo UNIQUE (valor, algoritmo)
);

-- Índices
CREATE INDEX idx_hashes_algoritmo ON uma.hashes_perceptuales(algoritmo);
CREATE INDEX idx_hashes_tenant ON uma.hashes_perceptuales(tenant_id);
CREATE INDEX idx_hashes_valor ON uma.hashes_perceptuales USING GIN (valor gin_trgm_ops);

-- RLS
ALTER TABLE uma.hashes_perceptuales ENABLE ROW LEVEL SECURITY;
CREATE POLICY hashes_tenant_isolation ON uma.hashes_perceptuales
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT ON uma.hashes_perceptuales TO uma_app_role;
REVOKE UPDATE, DELETE ON uma.hashes_perceptuales FROM uma_app_role;
```

### 4.12. Tabla Nueva: `uma.checksums_foto`

```sql
-- Tabla de checksums de fotos
CREATE TABLE uma.checksums_foto (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    valor VARCHAR(64) NOT NULL,
    algoritmo VARCHAR(50) NOT NULL,
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de checksum
    CONSTRAINT chk_checksums_valor CHECK (LENGTH(valor) = 64),
    CONSTRAINT chk_checksums_algoritmo CHECK (algoritmo IN ('SHA-256', 'SHA-512')),
    
    -- Unicidad
    CONSTRAINT uk_checksums_valor_algoritmo UNIQUE (valor, algoritmo)
);

-- Índices
CREATE INDEX idx_checksums_algoritmo ON uma.checksums_foto(algoritmo);
CREATE INDEX idx_checksums_tenant ON uma.checksums_foto(tenant_id);
CREATE INDEX idx_checksums_valor ON uma.checksums_foto(valor);

-- RLS
ALTER TABLE uma.checksums_foto ENABLE ROW LEVEL SECURITY;
CREATE POLICY checksums_tenant_isolation ON uma.checksums_foto
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT ON uma.checksums_foto TO uma_app_role;
REVOKE UPDATE, DELETE ON uma.checksums_foto FROM uma_app_role;
```

### 4.13. Tabla Nueva: `uma.visibilidades_foto`

```sql
-- Tabla de visibilidades de fotos
CREATE TABLE uma.visibilidades_foto (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tipo uma.visibilidad_foto_enum NOT NULL,
    roles_permitidos JSONB NOT NULL DEFAULT '[]'::jsonb,
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de visibilidad
    CONSTRAINT chk_visibilidades_tipo CHECK (tipo IN ('Publica', 'Privada', 'Restringida')),
    CONSTRAINT chk_visibilidades_roles CHECK (jsonb_typeof(roles_permitidos) = 'array')
);

-- Índices
CREATE INDEX idx_visibilidades_tipo ON uma.visibilidades_foto(tipo);
CREATE INDEX idx_visibilidades_tenant ON uma.visibilidades_foto(tenant_id);
CREATE INDEX idx_visibilidades_roles ON uma.visibilidades_foto USING GIN (roles_permitidos);

-- Trigger para updated_at
CREATE TRIGGER visibilidades_updated_at
    BEFORE UPDATE ON uma.visibilidades_foto
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_fotos_updated_at();

-- RLS
ALTER TABLE uma.visibilidades_foto ENABLE ROW LEVEL SECURITY;
CREATE POLICY visibilidades_tenant_isolation ON uma.visibilidades_foto
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT, UPDATE ON uma.visibilidades_foto TO uma_app_role;
REVOKE DELETE ON uma.visibilidades_foto FROM uma_app_role;
```

### 4.14. Tabla Nueva: `uma.miniaturas_config`

```sql
-- Tabla de configuraciones de miniaturas
CREATE TABLE uma.miniaturas_config (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tamano uma.tamano_miniatura_enum NOT NULL,
    ancho INTEGER NOT NULL,
    alto INTEGER NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de configuracion
    CONSTRAINT chk_miniaturas_config_dimensiones CHECK (ancho > 0 AND alto > 0),
    CONSTRAINT chk_miniaturas_config_tamano CHECK (tamano IN ('Small', 'Medium', 'Large')),
    
    -- Unicidad
    CONSTRAINT uk_miniaturas_config_tamano UNIQUE (tamano)
);

-- Índices
CREATE INDEX idx_miniaturas_config_tamano ON uma.miniaturas_config(tamano);

-- Insertar configuraciones por defecto
INSERT INTO uma.miniaturas_config (tamano, ancho, alto) VALUES
    ('Small', 150, 150),
    ('Medium', 500, 500),
    ('Large', 1000, 1000);

-- Grants
GRANT SELECT ON uma.miniaturas_config TO uma_app_role;
REVOKE INSERT, UPDATE, DELETE ON uma.miniaturas_config FROM uma_app_role;
```

### 4.15. Tabla Nueva: `uma.etiquetas`

```sql
-- Tabla de etiquetas
CREATE TABLE uma.etiquetas (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    nombre VARCHAR(50) NOT NULL,
    color VARCHAR(7) NOT NULL,
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de etiqueta
    CONSTRAINT chk_etiquetas_nombre CHECK (LENGTH(TRIM(nombre)) > 0 AND LENGTH(TRIM(nombre)) <= 50),
    CONSTRAINT chk_etiquetas_color CHECK (color ~ '^#[0-9A-Fa-f]{6}$'),
    
    -- Unicidad
    CONSTRAINT uk_etiquetas_nombre_tenant UNIQUE (nombre, tenant_id)
);

-- Índices
CREATE INDEX idx_etiquetas_tenant ON uma.etiquetas(tenant_id);
CREATE INDEX idx_etiquetas_nombre ON uma.etiquetas(nombre);

-- Trigger para updated_at
CREATE TRIGGER etiquetas_updated_at
    BEFORE UPDATE ON uma.etiquetas
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_fotos_updated_at();

-- RLS
ALTER TABLE uma.etiquetas ENABLE ROW LEVEL SECURITY;
CREATE POLICY etiquetas_tenant_isolation ON uma.etiquetas
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT, UPDATE ON uma.etiquetas TO uma_app_role;
REVOKE DELETE ON uma.etiquetas FROM uma_app_role;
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
            'FotoSubida',
            'FotoEliminada',
            'VisibilidadCambiada',
            'FotoVersionada',
            'DuplicadaDetectada',
            'GeolocalizacionConsentida',
            'ConsentimientoOtorgado',
            'ConsentimientoRevocado',
            'MiniaturaGenerada',
            'HashCalculado'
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
-- Vista publica de fotos (sin datos sensibles)
CREATE VIEW uma.fotos_public_profile AS
SELECT 
    f.id,
    f.equino_id,
    f.estado,
    f.activo,
    f.created_at,
    a.nombre AS archivo_nombre,
    a.formato,
    a.tamano,
    m.camara_marca,
    m.camara_modelo,
    m.fecha_toma,
    v.tipo AS visibilidad_tipo,
    (SELECT COUNT(*) FROM uma.foto_miniaturas fm WHERE fm.foto_id = f.id) AS total_miniaturas,
    (SELECT COUNT(*) FROM uma.foto_tags ft WHERE ft.foto_id = f.id) AS total_tags
FROM uma.fotos f
LEFT JOIN uma.archivos_foto a ON f.archivo_id = a.id
LEFT JOIN uma.metadata_exif m ON f.metadata_id = m.id
LEFT JOIN uma.visibilidades_foto v ON f.visibilidad_id = v.id
WHERE f.deleted_at IS NULL
  AND f.activo = TRUE
  AND v.tipo = 'Publica';

-- Vista de auditoria para fotos (con todos los detalles)
CREATE VIEW uma.fotos_audit_view AS
SELECT 
    f.*,
    (SELECT COUNT(*) FROM uma.foto_versiones fv WHERE fv.foto_id = f.id) AS total_versiones,
    (SELECT COUNT(*) FROM uma.foto_miniaturas fm WHERE fm.foto_id = f.id) AS total_miniaturas,
    (SELECT COUNT(*) FROM uma.foto_tags ft WHERE ft.foto_id = f.id) AS total_tags,
    (SELECT COUNT(*) FROM uma.consentimientos_geolocalizacion cg WHERE cg.foto_id = f.id) AS total_consentimientos,
    (SELECT COUNT(*) FROM uma.fotos_eliminadas fe WHERE fe.foto_id = f.id) AS total_eliminaciones,
    (SELECT COUNT(*) FROM uma.audit_entries ae WHERE ae.recurso = f.id::TEXT) AS total_audit_entries
FROM uma.fotos f;

-- Vista de fotos vigentes
CREATE VIEW uma.fotos_vigentes AS
SELECT 
    f.*,
    CASE 
        WHEN f.visibilidad_id IS NOT NULL THEN TRUE
        ELSE FALSE
    END AS tiene_visibilidad
FROM uma.fotos f
WHERE f.deleted_at IS NULL;

-- Vista de audit trail completo
CREATE VIEW uma.audit_trail_completo AS
SELECT 
    a.*,
    CASE 
        WHEN a.accion LIKE '%Foto%' THEN 'fotos'
        WHEN a.accion LIKE '%Version%' THEN 'foto_versiones'
        WHEN a.accion LIKE '%Miniatura%' THEN 'foto_miniaturas'
        WHEN a.accion LIKE '%Tag%' THEN 'foto_tags'
        WHEN a.accion LIKE '%Consentimiento%' THEN 'consentimientos_geolocalizacion'
        WHEN a.accion LIKE '%Eliminada%' THEN 'fotos_eliminadas'
        WHEN a.accion LIKE '%Hash%' THEN 'hashes_perceptuales'
        ELSE 'otros'
    END AS tipo_recurso
FROM uma.audit_entries a;

-- Vista de archivos foto con masking (sin datos cifrados)
CREATE VIEW uma.archivos_foto_public AS
SELECT 
    a.id,
    a.nombre,
    a.formato,
    a.tamano,
    a.ancho,
    a.alto,
    a.checksum,
    a.fecha_subida,
    -- No exponer datos_cifrados
    TRUE AS tiene_datos_cifrados
FROM uma.archivos_foto a;

-- Vista de ubicaciones GPS con masking (sin coordenadas)
CREATE VIEW uma.ubicaciones_gps_public AS
SELECT 
    u.id,
    u.precision,
    u.cifrado,
    -- No exponer coordenadas
    TRUE AS tiene_coordenadas_cifradas
FROM uma.ubicaciones_gps u;

-- Grants
GRANT SELECT ON uma.fotos_public_profile TO PUBLIC;
GRANT SELECT ON uma.fotos_audit_view TO uma_audit_role;
GRANT SELECT ON uma.fotos_vigentes TO PUBLIC;
GRANT SELECT ON uma.audit_trail_completo TO uma_audit_role;
GRANT SELECT ON uma.archivos_foto_public TO PUBLIC;
GRANT SELECT ON uma.ubicaciones_gps_public TO PUBLIC;

REVOKE ALL ON uma.fotos FROM PUBLIC;
REVOKE ALL ON uma.foto_versiones FROM PUBLIC;
REVOKE ALL ON uma.foto_miniaturas FROM PUBLIC;
REVOKE ALL ON uma.foto_tags FROM PUBLIC;
REVOKE ALL ON uma.consentimientos_geolocalizacion FROM PUBLIC;
REVOKE ALL ON uma.fotos_eliminadas FROM PUBLIC;
REVOKE ALL ON uma.archivos_foto FROM PUBLIC;
REVOKE ALL ON uma.metadata_exif FROM PUBLIC;
REVOKE ALL ON uma.ubicaciones_gps FROM PUBLIC;
REVOKE ALL ON uma.hashes_perceptuales FROM PUBLIC;
REVOKE ALL ON uma.checksums_foto FROM PUBLIC;
REVOKE ALL ON uma.visibilidades_foto FROM PUBLIC;
REVOKE ALL ON uma.miniaturas_config FROM PUBLIC;
REVOKE ALL ON uma.etiquetas FROM PUBLIC;
REVOKE ALL ON uma.audit_entries FROM PUBLIC;
```

---

## 5. Modelo de Datos para APIs (JSON Schemas)

### 5.1. Request Schema: `SubirFotoRequest`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "SubirFotoRequest",
  "type": "object",
  "required": ["archivo", "equino_id"],
  "properties": {
    "archivo": {
      "type": "object",
      "required": ["nombre", "formato", "tamano", "ancho", "alto", "checksum"],
      "properties": {
        "nombre": {
          "type": "string",
          "minLength": 1,
          "maxLength": 255,
          "description": "Nombre del archivo de foto"
        },
        "formato": {
          "type": "string",
          "enum": ["JPEG", "PNG", "HEIC", "WebP", "TIFF"],
          "description": "Formato de la foto"
        },
        "tamano": {
          "type": "integer",
          "minimum": 1,
          "maximum": 52428800,
          "description": "Tamano en bytes (max 50MB)"
        },
        "ancho": {
          "type": "integer",
          "minimum": 100,
          "maximum": 10000,
          "description": "Ancho en pixeles"
        },
        "alto": {
          "type": "integer",
          "minimum": 100,
          "maximum": 10000,
          "description": "Alto en pixeles"
        },
        "checksum": {
          "type": "string",
          "pattern": "^[a-f0-9]{64}$",
          "description": "Checksum SHA-256 del archivo"
        }
      }
    },
    "equino_id": {
      "type": "string",
      "format": "uuid",
      "description": "ID del equino asociado"
    },
    "visibilidad": {
      "type": "object",
      "required": ["tipo"],
      "properties": {
        "tipo": {
          "type": "string",
          "enum": ["Publica", "Privada", "Restringida"],
          "default": "Privada",
          "description": "Tipo de visibilidad"
        },
        "roles_permitidos": {
          "type": "array",
          "items": {
            "type": "string"
          },
          "description": "Roles permitidos (solo si tipo es Restringida)"
        }
      }
    },
    "tags": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["nombre", "color"],
        "properties": {
          "nombre": {
            "type": "string",
            "minLength": 1,
            "maxLength": 50
          },
          "color": {
            "type": "string",
            "pattern": "^#[0-9A-Fa-f]{6}$"
          },
          "tipo": {
            "type": "string",
            "enum": ["Clinica", "Institucional", "Personal", "Rescate", "Tratamiento", "Otro"],
            "default": "Otro"
          }
        }
      }
    },
    "consentimiento_gps": {
      "type": "boolean",
      "default": false,
      "description": "Consentimiento explicito para almacenar GPS"
    }
  },
  "additionalProperties": false
}
```

### 5.2. Request Schema: `CambiarVisibilidadRequest`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "CambiarVisibilidadRequest",
  "type": "object",
  "required": ["visibilidad"],
  "properties": {
    "visibilidad": {
      "type": "object",
      "required": ["tipo"],
      "properties": {
        "tipo": {
          "type": "string",
          "enum": ["Publica", "Privada", "Restringida"],
          "description": "Nuevo tipo de visibilidad"
        },
        "roles_permitidos": {
          "type": "array",
          "items": {
            "type": "string"
          },
          "description": "Roles permitidos (solo si tipo es Restringida)"
        }
      }
    }
  },
  "additionalProperties": false
}
```

### 5.3. Request Schema: `VersionarFotoRequest`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "VersionarFotoRequest",
  "type": "object",
  "required": ["nueva_foto"],
  "properties": {
    "nueva_foto": {
      "type": "object",
      "required": ["nombre", "formato", "tamano", "ancho", "alto", "checksum"],
      "properties": {
        "nombre": {
          "type": "string",
          "minLength": 1,
          "maxLength": 255
        },
        "formato": {
          "type": "string",
          "enum": ["JPEG", "PNG", "HEIC", "WebP", "TIFF"]
        },
        "tamano": {
          "type": "integer",
          "minimum": 1,
          "maximum": 52428800
        },
        "ancho": {
          "type": "integer",
          "minimum": 100,
          "maximum": 10000
        },
        "alto": {
          "type": "integer",
          "minimum": 100,
          "maximum": 10000
        },
        "checksum": {
          "type": "string",
          "pattern": "^[a-f0-9]{64}$"
        }
      }
    }
  },
  "additionalProperties": false
}
```

### 5.4. Response Schema: `FotoResponse`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "FotoResponse",
  "type": "object",
  "required": ["id", "equino_id", "archivo", "metadata", "visibilidad", "estado", "urls"],
  "properties": {
    "id": {
      "type": "string",
      "format": "uuid"
    },
    "equino_id": {
      "type": "string",
      "format": "uuid"
    },
    "archivo": {
      "type": "object",
      "required": ["nombre", "formato", "tamano", "checksum"],
      "properties": {
        "nombre": { "type": "string" },
        "formato": { "type": "string", "enum": ["JPEG", "PNG", "HEIC", "WebP", "TIFF"] },
        "tamano": { "type": "integer" },
        "checksum": { "type": "string" }
      }
    },
    "metadata": {
      "type": "object",
      "required": ["camara_marca", "camara_modelo", "fecha_toma"],
      "properties": {
        "camara_marca": { "type": "string" },
        "camara_modelo": { "type": "string" },
        "fecha_toma": { "type": "string", "format": "date-time" },
        "autor": { "type": "string" }
      }
    },
    "ubicacion": {
      "type": "object",
      "properties": {
        "latitud": { "type": "number" },
        "longitud": { "type": "number" },
        "precision": { "type": "number" }
      }
    },
    "hash_perceptual": {
      "type": "string"
    },
    "checksum": {
      "type": "string"
    },
    "visibilidad": {
      "type": "object",
      "required": ["tipo"],
      "properties": {
        "tipo": { "type": "string", "enum": ["Publica", "Privada", "Restringida"] },
        "roles_permitidos": {
          "type": "array",
          "items": { "type": "string" }
        }
      }
    },
    "estado": {
      "type": "string",
      "enum": ["Activa", "Versionada", "Eliminada", "EnCuarentena"]
    },
    "versiones": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "id": { "type": "string", "format": "uuid" },
          "numero_version": { "type": "integer" },
          "archivo": { "type": "string" }
        }
      }
    },
    "miniaturas": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "id": { "type": "string", "format": "uuid" },
          "tamano": { "type": "string", "enum": ["Small", "Medium", "Large"] },
          "cdn_url": { "type": "string", "format": "uri" }
        }
      }
    },
    "tags": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "id": { "type": "string", "format": "uuid" },
          "nombre": { "type": "string" },
          "tipo": { "type": "string" }
        }
      }
    },
    "urls": {
      "type": "object",
      "required": ["original", "small", "medium", "large"],
      "properties": {
        "original": { "type": "string", "format": "uri" },
        "small": { "type": "string", "format": "uri" },
        "medium": { "type": "string", "format": "uri" },
        "large": { "type": "string", "format": "uri" }
      }
    },
    "audit_trail_ref": {
      "type": "string"
    },
    "warning": {
      "type": "string",
      "description": "Advertencia opcional (ej: 'Validacion genealogica pendiente', 'Certificado temporal emitido')"
    }
  },
  "additionalProperties": false
}
```

### 5.5. Response Schema: `FotoListResponse`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "FotoListResponse",
  "type": "object",
  "required": ["fotos", "total", "pagination"],
  "properties": {
    "fotos": {
      "type": "array",
      "items": {
        "$ref": "#/definitions/FotoResponse"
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

### 5.6. Response Schema: `AuditTrailResponse`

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

### 6.1. Schema: `FotoSubida`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "FotoSubida",
  "type": "object",
  "required": ["specversion", "type", "source", "id", "time", "datacontenttype", "data"],
  "properties": {
    "specversion": { "type": "string", "const": "1.0" },
    "type": { "type": "string", "const": "com.hayate.uma.foto.subida" },
    "source": { "type": "string", "format": "uri-reference" },
    "id": { "type": "string", "format": "uuid" },
    "time": { "type": "string", "format": "date-time" },
    "datacontenttype": { "type": "string", "const": "application/json" },
    "tenantid": { "type": "string", "format": "uuid" },
    "actorid": { "type": "string", "pattern": "^did:hayate:" },
    "data": {
      "type": "object",
      "required": ["foto_id", "equino_id", "archivo", "timestamp"],
      "properties": {
        "foto_id": { "type": "string", "format": "uuid" },
        "equino_id": { "type": "string", "format": "uuid" },
        "archivo": {
          "type": "object",
          "properties": {
            "id": { "type": "string", "format": "uuid" },
            "nombre": { "type": "string" },
            "formato": { "type": "string" },
            "tamano": { "type": "integer" },
            "checksum": { "type": "string" }
          }
        },
        "timestamp": { "type": "string", "format": "date-time" }
      }
    }
  }
}
```

### 6.2. Schema: `FotoEliminada`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "FotoEliminada",
  "type": "object",
  "required": ["specversion", "type", "source", "id", "time", "datacontenttype", "data"],
  "properties": {
    "specversion": { "type": "string", "const": "1.0" },
    "type": { "type": "string", "const": "com.hayate.uma.foto.eliminada" },
    "source": { "type": "string", "format": "uri-reference" },
    "id": { "type": "string", "format": "uuid" },
    "time": { "type": "string", "format": "date-time" },
    "datacontenttype": { "type": "string", "const": "application/json" },
    "data": {
      "type": "object",
      "required": ["foto_id", "fecha_eliminacion", "fecha_eliminacion_definitiva", "timestamp"],
      "properties": {
        "foto_id": { "type": "string", "format": "uuid" },
        "fecha_eliminacion": { "type": "string", "format": "date-time" },
        "fecha_eliminacion_definitiva": { "type": "string", "format": "date-time" },
        "timestamp": { "type": "string", "format": "date-time" }
      }
    }
  }
}
```

### 6.3. Schema: `VisibilidadCambiada`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "VisibilidadCambiada",
  "type": "object",
  "required": ["specversion", "type", "source", "id", "time", "datacontenttype", "data"],
  "properties": {
    "specversion": { "type": "string", "const": "1.0" },
    "type": { "type": "string", "const": "com.hayate.uma.foto.visibilidad.cambiada" },
    "source": { "type": "string", "format": "uri-reference" },
    "id": { "type": "string", "format": "uuid" },
    "time": { "type": "string", "format": "date-time" },
    "datacontenttype": { "type": "string", "const": "application/json" },
    "data": {
      "type": "object",
      "required": ["foto_id", "visibilidad_anterior", "visibilidad_nueva", "timestamp"],
      "properties": {
        "foto_id": { "type": "string", "format": "uuid" },
        "visibilidad_anterior": {
          "type": "string",
          "enum": ["Publica", "Privada", "Restringida"]
        },
        "visibilidad_nueva": {
          "type": "string",
          "enum": ["Publica", "Privada", "Restringida"]
        },
        "timestamp": { "type": "string", "format": "date-time" }
      }
    }
  }
}
```

### 6.4. Schema: `FotoVersionada`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "FotoVersionada",
  "type": "object",
  "required": ["specversion", "type", "source", "id", "time", "datacontenttype", "data"],
  "properties": {
    "specversion": { "type": "string", "const": "1.0" },
    "type": { "type": "string", "const": "com.hayate.uma.foto.versionada" },
    "source": { "type": "string", "format": "uri-reference" },
    "id": { "type": "string", "format": "uuid" },
    "time": { "type": "string", "format": "date-time" },
    "datacontenttype": { "type": "string", "const": "application/json" },
    "data": {
      "type": "object",
      "required": ["foto_id", "version_anterior_id", "version_nueva_id", "timestamp"],
      "properties": {
        "foto_id": { "type": "string", "format": "uuid" },
        "version_anterior_id": { "type": "string", "format": "uuid" },
        "version_nueva_id": { "type": "string", "format": "uuid" },
        "timestamp": { "type": "string", "format": "date-time" }
      }
    }
  }
}
```

### 6.5. Schema: `DuplicadaDetectada`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "DuplicadaDetectada",
  "type": "object",
  "required": ["specversion", "type", "source", "id", "time", "datacontenttype", "data"],
  "properties": {
    "specversion": { "type": "string", "const": "1.0" },
    "type": { "type": "string", "const": "com.hayate.uma.foto.duplicada.detectada" },
    "source": { "type": "string", "format": "uri-reference" },
    "id": { "type": "string", "format": "uuid" },
    "time": { "type": "string", "format": "date-time" },
    "datacontenttype": { "type": "string", "const": "application/json" },
    "data": {
      "type": "object",
      "required": ["foto_id", "foto_similar_id", "similitud", "timestamp"],
      "properties": {
        "foto_id": { "type": "string", "format": "uuid" },
        "foto_similar_id": { "type": "string", "format": "uuid" },
        "similitud": { "type": "number", "minimum": 0.0, "maximum": 1.0 },
        "timestamp": { "type": "string", "format": "date-time" }
      }
    }
  }
}
```

### 6.6. Schema: `GeolocalizacionConsentida`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "GeolocalizacionConsentida",
  "type": "object",
  "required": ["specversion", "type", "source", "id", "time", "datacontenttype", "data"],
  "properties": {
    "specversion": { "type": "string", "const": "1.0" },
    "type": { "type": "string", "const": "com.hayate.uma.foto.geolocalizacion.consentida" },
    "source": { "type": "string", "format": "uri-reference" },
    "id": { "type": "string", "format": "uuid" },
    "time": { "type": "string", "format": "date-time" },
    "datacontenttype": { "type": "string", "const": "application/json" },
    "data": {
      "type": "object",
      "required": ["foto_id", "consentimiento_id", "ubicacion", "timestamp"],
      "properties": {
        "foto_id": { "type": "string", "format": "uuid" },
        "consentimiento_id": { "type": "string", "format": "uuid" },
        "ubicacion": {
          "type": "object",
          "properties": {
            "latitud": { "type": "number" },
            "longitud": { "type": "number" },
            "precision": { "type": "number" }
          }
        },
        "timestamp": { "type": "string", "format": "date-time" }
      }
    }
  }
}
```

### 6.7. Schema: `ConsentimientoOtorgado`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "ConsentimientoOtorgado",
  "type": "object",
  "required": ["specversion", "type", "source", "id", "time", "datacontenttype", "data"],
  "properties": {
    "specversion": { "type": "string", "const": "1.0" },
    "type": { "type": "string", "const": "com.hayate.uma.consentimiento.otorgado" },
    "source": { "type": "string", "format": "uri-reference" },
    "id": { "type": "string", "format": "uuid" },
    "time": { "type": "string", "format": "date-time" },
    "datacontenttype": { "type": "string", "const": "application/json" },
    "data": {
      "type": "object",
      "required": ["consentimiento_id", "actor_did", "foto_id", "tipo", "timestamp"],
      "properties": {
        "consentimiento_id": { "type": "string", "format": "uuid" },
        "actor_did": { "type": "string", "pattern": "^did:hayate:" },
        "foto_id": { "type": "string", "format": "uuid" },
        "tipo": { "type": "string", "enum": ["Geolocalizacion", "UsoComercial", "CompartirTerceros"] },
        "timestamp": { "type": "string", "format": "date-time" }
      }
    }
  }
}
```

### 6.8. Schema: `ConsentimientoRevocado`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "ConsentimientoRevocado",
  "type": "object",
  "required": ["specversion", "type", "source", "id", "time", "datacontenttype", "data"],
  "properties": {
    "specversion": { "type": "string", "const": "1.0" },
    "type": { "type": "string", "const": "com.hayate.uma.consentimiento.revocado" },
    "source": { "type": "string", "format": "uri-reference" },
    "id": { "type": "string", "format": "uuid" },
    "time": { "type": "string", "format": "date-time" },
    "datacontenttype": { "type": "string", "const": "application/json" },
    "data": {
      "type": "object",
      "required": ["consentimiento_id", "actor_did", "foto_id", "timestamp"],
      "properties": {
        "consentimiento_id": { "type": "string", "format": "uuid" },
        "actor_did": { "type": "string", "pattern": "^did:hayate:" },
        "foto_id": { "type": "string", "format": "uuid" },
        "timestamp": { "type": "string", "format": "date-time" }
      }
    }
  }
}
```

### 6.9. Schema: `MiniaturaGenerada`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "MiniaturaGenerada",
  "type": "object",
  "required": ["specversion", "type", "source", "id", "time", "datacontenttype", "data"],
  "properties": {
    "specversion": { "type": "string", "const": "1.0" },
    "type": { "type": "string", "const": "com.hayate.uma.miniatura.generada" },
    "source": { "type": "string", "format": "uri-reference" },
    "id": { "type": "string", "format": "uuid" },
    "time": { "type": "string", "format": "date-time" },
    "datacontenttype": { "type": "string", "const": "application/json" },
    "data": {
      "type": "object",
      "required": ["foto_id", "miniatura_id", "tamano", "cdn_url", "timestamp"],
      "properties": {
        "foto_id": { "type": "string", "format": "uuid" },
        "miniatura_id": { "type": "string", "format": "uuid" },
        "tamano": { "type": "string", "enum": ["Small", "Medium", "Large"] },
        "cdn_url": { "type": "string", "format": "uri" },
        "timestamp": { "type": "string", "format": "date-time" }
      }
    }
  }
}
```

### 6.10. Schema: `HashCalculado`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "HashCalculado",
  "type": "object",
  "required": ["specversion", "type", "source", "id", "time", "datacontenttype", "data"],
  "properties": {
    "specversion": { "type": "string", "const": "1.0" },
    "type": { "type": "string", "const": "com.hayate.uma.hash.calculado" },
    "source": { "type": "string", "format": "uri-reference" },
    "id": { "type": "string", "format": "uuid" },
    "time": { "type": "string", "format": "date-time" },
    "datacontenttype": { "type": "string", "const": "application/json" },
    "data": {
      "type": "object",
      "required": ["foto_id", "hash_id", "algoritmo", "valor", "timestamp"],
      "properties": {
        "foto_id": { "type": "string", "format": "uuid" },
        "hash_id": { "type": "string", "format": "uuid" },
        "algoritmo": { "type": "string", "enum": ["pHash", "dHash"] },
        "valor": { "type": "string" },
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
| `foto:{id}` | String (JSON) | 300s | Cache de foto completa | `foto:550e8400-...` |
| `foto:archivo:{checksum}` | String (UUID) | 3600s | Cache de archivo por checksum | `foto:archivo:abc123...` |
| `foto:visibilidad:{id}` | String (JSON) | 3600s | Cache de visibilidad | `foto:visibilidad:550e8400-...` |
| `foto:metadata:{id}` | String (JSON) | 3600s | Cache de metadata | `foto:metadata:550e8400-...` |
| `foto:miniatura:{id}:{tamano}` | String (URL) | 86400s | Cache de URL de miniatura | `foto:miniatura:550e8400-...:Small` |
| `foto:hash:{valor}` | String (UUID) | 3600s | Cache de hash perceptual | `foto:hash:abc123...` |
| `circuit_breaker:{servicio}` | String (JSON) | 60s | Estado de circuit breaker | `circuit_breaker:CDN` |
| `lock:foto:{id}` | String | 30s | Lock distribuido para foto | `lock:foto:550e8400-...` |
| `lock:version:{foto_id}` | String | 30s | Lock distribuido para versionado | `lock:version:550e8400-...` |
| `lock:eliminacion:{foto_id}` | String | 30s | Lock distribuido para eliminación | `lock:eliminacion:550e8400-...` |
| `rate_limit:{tenant}:fotos` | String (Integer) | 60s | Rate limiting counter | `rate_limit:tenant-123:fotos` |
| `galeria_dashboard:{tenant}` | String (JSON) | 10s | Cache de dashboard de galería | `galeria_dashboard:tenant-123` |
| `duplicadas_cache:{equino_id}` | Set | 3600s | Cache de duplicadas detectadas | `duplicadas_cache:550e8400-...` |
| `errores_cache:{foto_id}` | Set | 3600s | Cache de errores detectados | `errores_cache:550e8400-...` |
| `consentimiento:{actor_did}:{foto_id}` | String (JSON) | 3600s | Cache de consentimiento | `consentimiento:did:hayate:coord-789:550e8400-...` |
| `visibilidad_publica:{equino_id}` | Set | 300s | Cache de fotos públicas por equino | `visibilidad_publica:550e8400-...` |
| `visibilidad_privada:{actor_did}` | Set | 300s | Cache de fotos privadas por actor | `visibilidad_privada:did:hayate:coord-789` |

### 7.2. Ejemplo de Estructura JSON en Cache

```json
{
  "key": "foto:550e8400-e29b-41d4-a716-446655440000",
  "value": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "equino_id": "660e8400-e29b-41d4-a716-446655440001",
    "archivo_id": "770e8400-e29b-41d4-a716-446655440002",
    "metadata_id": "880e8400-e29b-41d4-a716-446655440003",
    "ubicacion_id": null,
    "hash_perceptual_id": "990e8400-e29b-41d4-a716-446655440004",
    "checksum_id": "aa0e8400-e29b-41d4-a716-446655440005",
    "visibilidad_id": "bb0e8400-e29b-41d4-a716-446655440006",
    "estado": "Activa",
    "tenant_id": "tenant-123-uuid",
    "version": 5,
    "activo": true,
    "deleted_at": null,
    "created_at": "2026-12-27T10:00:00Z",
    "updated_at": "2026-12-27T10:30:00Z"
  },
  "ttl": 300
}
```

### 7.3. Estrategia de Invalidación de Cache

| Evento | Keys a Invalidar | Trigger |
|--------|------------------|---------|
| **Foto creada** | `foto:{id}`, `foto:archivo:{checksum}`, `foto:metadata:{id}`, `foto:hash:{valor}`, `galeria_dashboard:{tenant}` | POST /v1/fotos |
| **Foto actualizada** | `foto:{id}`, `foto:visibilidad:{id}`, `galeria_dashboard:{tenant}` | PATCH /v1/fotos/{id} |
| **Visibilidad cambiada** | `foto:{id}`, `foto:visibilidad:{id}`, `visibilidad_publica:{equino_id}`, `visibilidad_privada:{actor_did}` | PATCH /v1/fotos/{id}/visibilidad |
| **Foto versionada** | `foto:{id}`, `foto:visibilidad:{id}` | POST /v1/fotos/{id}/versionar |
| **Miniatura generada** | `foto:miniatura:{id}:{tamano}` | Async job |
| **Circuit breaker activado** | `circuit_breaker:{servicio}` | Automático por fallos |
| **Foto eliminada** | `foto:{id}`, `galeria_dashboard:{tenant}`, `visibilidad_publica:{equino_id}` | DELETE /v1/fotos/{id} |
| **Duplicada detectada** | `duplicadas_cache:{equino_id}` | Hash perceptual |
| **Error detectado** | `errores_cache:{foto_id}` | Validación |
| **Consentimiento otorgado/revocado** | `consentimiento:{actor_did}:{foto_id}` | POST/DELETE /v1/fotos/{id}/consentimiento |

### 7.4. Circuit Breaker State en Redis

```json
{
  "key": "circuit_breaker:CDN",
  "value": {
    "state": "OPEN",
    "failure_count": 7,
    "last_failure": "2026-12-27T14:30:00Z",
    "opened_at": "2026-12-27T14:30:05Z",
    "threshold": 5,
    "timeout_ms": 30000,
    "reset_timeout_ms": 60000,
    "fallback_activated": true,
    "fallback_type": "S3Directo"
  },
  "ttl": 60
}
```

---

## 8. Modelo de Datos para Storage (S3 WORM)

### 8.1. Estructura de Buckets y Objetos

**Bucket Principal:** `hayate-worm-uma-fotos`

**Estructura de Keys:**

```
s3://hayate-worm-uma-fotos/
├── {tenant_id}/
│   └── fotos/
│       └── {foto_id}/
│           ├── archivo/
│           │   └── {fecha_subida}_{actor_did}.{extension} (cifrado)
│           ├── metadata/
│           │   └── {fecha_creacion}_{actor_did}.json
│           ├── ubicacion/
│           │   └── {fecha_creacion}_{actor_did}.json (cifrado)
│           ├── hash/
│           │   └── {fecha_creacion}_{actor_did}.json
│           ├── versiones/
│           │   └── {version_id}/
│           │       ├── archivo/
│           │       │   └── {fecha_subida}_{actor_did}.{extension} (cifrado)
│           │       ├── metadata/
│           │       │   └── {fecha_creacion}_{actor_did}.json
│           │       └── hash/
│           │           └── {fecha_creacion}_{actor_did}.json
│           ├── miniaturas/
│           │   ├── small/
│           │   │   └── {fecha_creacion}_{actor_did}.jpg
│           │   ├── medium/
│           │   │   └── {fecha_creacion}_{actor_did}.jpg
│           │   └── large/
│           │       └── {fecha_creacion}_{actor_did}.jpg
│           ├── tags/
│           │   └── {fecha_creacion}_{actor_did}.json
│           ├── visibilidad/
│           │   └── {fecha_creacion}_{actor_did}.json
│           ├── consentimientos/
│           │   └── {fecha_otorgamiento}_{actor_did}.json
│           ├── eliminaciones/
│           │   └── {fecha_eliminacion}_{actor_did}.json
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
| `x-amz-meta-foto-id` | ID de la foto | `550e8400-e29b-41d4-a716-446655440000` |
| `x-amz-meta-equino-id` | ID del equino | `660e8400-e29b-41d4-a716-446655440001` |
| `x-amz-meta-archivo-id` | ID del archivo | `770e8400-e29b-41d4-a716-446655440002` |
| `x-amz-meta-version-id` | ID de la versión | `880e8400-e29b-41d4-a716-446655440003` |
| `x-amz-meta-miniatura-id` | ID de la miniatura | `990e8400-e29b-41d4-a716-446655440004` |
| `x-amz-meta-tag-id` | ID del tag | `aa0e8400-e29b-41d4-a716-446655440005` |
| `x-amz-meta-tenant-id` | ID del tenant | `tenant-123-uuid` |
| `x-amz-meta-actor-did` | DID del actor | `did:hayate:coord-789` |
| `x-amz-meta-tipo-documento` | Tipo de documento | `archivo`, `metadata`, `ubicacion`, `hash`, `version`, `miniatura`, `tag`, `visibilidad`, `consentimiento`, `eliminacion`, `audit` |
| `x-amz-meta-formato` | Formato del archivo | `JPEG`, `PNG`, `HEIC`, `WebP`, `TIFF` |
| `x-amz-meta-checksum` | Checksum SHA-256 | `abc123def456...` |
| `x-amz-meta-encrypted` | Si está cifrado | `true` |
| `x-amz-meta-ltv-archive-ref` | Referencia al LTV Archive | `ltv-archive-ref-123` |
| `x-amz-meta-tamano-miniatura` | Tamaño de miniatura | `Small`, `Medium`, `Large` |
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
        "arn:aws:s3:::hayate-worm-uma-fotos",
        "arn:aws:s3:::hayate-worm-uma-fotos/*"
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
      "Resource": "arn:aws:s3:::hayate-worm-uma-fotos/*",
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
      "Resource": "arn:aws:s3:::hayate-worm-uma-fotos/*",
      "Condition": {
        "DateLessThan": {
          "s3:x-amz-object-lock-retain-until-date": "2046-12-31T23:59:59Z"
        }
      }
    },
    {
      "Sid": "RequireEncryptionForFotos",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::hayate-worm-uma-fotos/*/archivo/*",
      "Condition": {
        "StringNotEquals": {
          "s3:x-amz-meta-encrypted": "true"
        }
      }
    },
    {
      "Sid": "RequireEncryptionForUbicaciones",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::hayate-worm-uma-fotos/*/ubicacion/*",
      "Condition": {
        "StringNotEquals": {
          "s3:x-amz-meta-encrypted": "true"
        }
      }
    },
    {
      "Sid": "DenyAccessToFotosWithoutDPORole",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::hayate-worm-uma-fotos/*/archivo/*",
      "Condition": {
        "StringNotLike": {
          "aws:PrincipalTag/role": ["uma_dpo_role", "uma_audit_role"]
        }
      }
    },
    {
      "Sid": "DenyAccessToUbicacionesWithoutDPORole",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::hayate-worm-uma-fotos/*/ubicacion/*",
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
-- Ejemplo de particionamiento para uma.fotos
CREATE TABLE uma.fotos (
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

-- Particionamiento por estado para fotos eliminadas
CREATE TABLE uma.fotos_eliminadas (
    -- ... columnas ...
) PARTITION BY LIST (estado);

CREATE TABLE uma.fotos_eliminadas_cuarentena PARTITION OF uma.fotos_eliminadas
    FOR VALUES IN ('EnCuarentena');
CREATE TABLE uma.fotos_eliminadas_definitivo PARTITION OF uma.fotos_eliminadas
    FOR VALUES IN ('Eliminado');
CREATE TABLE uma.fotos_eliminadas_restaurado PARTITION OF uma.fotos_eliminadas
    FOR VALUES IN ('Restaurado');

-- Particionamiento por formato para archivos de foto
CREATE TABLE uma.archivos_foto (
    -- ... columnas ...
) PARTITION BY LIST (formato);

CREATE TABLE uma.archivos_foto_jpeg PARTITION OF uma.archivos_foto
    FOR VALUES IN ('JPEG');
CREATE TABLE uma.archivos_foto_png PARTITION OF uma.archivos_foto
    FOR VALUES IN ('PNG');
CREATE TABLE uma.archivos_foto_heic PARTITION OF uma.archivos_foto
    FOR VALUES IN ('HEIC');
CREATE TABLE uma.archivos_foto_webp PARTITION OF uma.archivos_foto
    FOR VALUES IN ('WebP');
CREATE TABLE uma.archivos_foto_tiff PARTITION OF uma.archivos_foto
    FOR VALUES IN ('TIFF');
```

### 9.2. Estrategias de Escalabilidad

| Estrategia | Descripción | Aplicación en UC08 |
|------------|-------------|-------------------|
| **Read Replicas** | Réplicas de lectura para queries | Consultas de audit trail y reportes |
| **Connection Pooling** | PgBouncer para manejar conexiones | API Gateway → PostgreSQL |
| **Sharding** | Particionamiento horizontal por tenant | Multi-tenant architecture |
| **Caching** | Redis para datos frecuentes | Fotos, metadata, visibilidad, miniaturas |
| **Archiving** | Mover datos antiguos a cold storage | Audit trail > 2 años |
| **Event Sourcing** | Event Store para audit trail | KIZUSHI WORM |
| **Batch Processing** | Procesamiento batch para miniaturas | Generación de miniaturas |
| **GPU Scaling** | Escalado de GPU para hash perceptual | Cálculo de hashes |

### 9.3. Estrategia de Archiving

| Tipo de Dato | Retención Activa | Archivado | Eliminación |
|--------------|------------------|-----------|-------------|
| **Fotos activas** | Permanente | N/A | Nunca (soft delete) |
| **Fotos eliminadas** | 2 años | 10 años | Auto |
| **Reportes permanentes** | Permanente | N/A | Nunca |
| **Reportes temporales** | 30 días | 10 años | Auto |
| **Logs de gestión** | Permanente | N/A | Nunca |
| **Archivos de foto** | 2 años | Permanente | Auto |
| **Versiones de foto** | Permanente | N/A | Nunca |
| **Miniaturas** | Permanente | N/A | Nunca |
| **Tags** | Permanente | N/A | Nunca |
| **Consentimientos** | Permanente | N/A | Nunca |
| **Eliminaciones** | 2 años | 10 años | Auto |
| **Hashes perceptuales** | Permanente | N/A | Nunca |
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
        Coord["Coordinador<br/>(WebForm)"]
        Vet["Veterinario<br/>(WebForm)"]
        Owner["Propietario<br/>(WebForm)"]
        Camera["Camara/Movil<br/>(Archivos)"]
    end

    subgraph Procesamiento["Procesamiento"]
        API["API Gateway<br/>(Validacion)"]
        UMA["UMA Engine<br/>(Gestion + Transformacion + Validacion)"]
        Multimedia["Multimedia Services<br/>(Parseo + Transformacion + Miniaturas)"]
        Jobs["Job Services<br/>(Async Processing)"]
        Checkpoint["Checkpoint Services<br/>(Recovery)"]
        FallbackMgr["Fallback Manager<br/>(3 fallbacks)"]
    end

    subgraph Almacenamiento["Almacenamiento"]
        PG["PostgreSQL<br/>(Datos Maestros)"]
        Redis["Redis<br/>(Cache + Circuit Breakers + Locks + Checkpoints)"]
        S3["S3 WORM<br/>(Fotos Cifradas + Miniaturas + LTV)"]
        Kafka["Kafka<br/>(Eventos)"]
        KIZUSHI["KIZUSHI<br/>(Audit Trail)"]
    end

    subgraph Consumidores["Consumidores"]
        OMOTE["OMOTE<br/>(Portal Publico)"]
        NOTIFY["NOTIFY<br/>(Notificaciones)"]
        UMA15["UMA-15<br/>(Perfil Integral)"]
        UMA16["UMA-16<br/>(Visibilidad)"]
        SENASA["SENASA<br/>(Notificacion oficial)"]
        StudBook["Stud Books<br/>(Notificacion oficial)"]
    end

    Coord --> API
    Vet --> API
    Owner --> API
    Camera --> API
    API --> UMA
    UMA --> Multimedia
    UMA --> Jobs
    UMA --> Checkpoint
    UMA --> FallbackMgr
    Multimedia --> Camera
    Jobs --> Redis
    Checkpoint --> Redis
    UMA --> PG
    UMA --> Redis
    UMA --> Kafka
    Kafka --> KIZUSHI
    Kafka --> OMOTE
    Kafka --> NOTIFY
    Kafka --> UMA15
    Kafka --> UMA16
    UMA --> S3
    UMA --> SENASA
    UMA --> StudBook
    SENASA --> UMA
    StudBook --> UMA

    classDef source fill:#4A90E2,stroke:#2E5C8A,color:#fff
    classDef process fill:#68B25B,stroke:#3D7A35,color:#fff
    classDef storage fill:#B2945B,stroke:#7A653D,color:#fff
    classDef consumer fill:#B25B68,stroke:#7A3D45,color:#fff

    class Coord,Vet,Owner,Camera source
    class API,UMA,Multimedia,Jobs,Checkpoint,FallbackMgr process
    class PG,Redis,S3,Kafka,KIZUSHI storage
    class OMOTE,NOTIFY,UMA15,UMA16,SENASA,StudBook consumer
```

### 10.2. Matriz de Data Lineage

| Dato | Origen | Transformación | Destino | Retención | Sensibilidad |
|------|--------|----------------|---------|-----------|--------------|
| **Archivos de foto** | Coordinador/Veterinario/Propietario | Cifrado AES-256-GCM | PostgreSQL + S3 | Permanente | 🔴 Crítico |
| **Metadata EXIF** | Multimedia Services | Sanitización | PostgreSQL | Permanente | 🟠 Restringido |
| **Ubicaciones GPS** | Multimedia Services | Cifrado AES-256-GCM | PostgreSQL | Permanente | 🔴 Crítico |
| **Hashes perceptuales** | Hash Perceptual Service | Cálculo | PostgreSQL | Permanente | 🟢 Público |
| **Miniaturas** | Multimedia Services | Generación + Cifrado | PostgreSQL + S3 | Permanente | 🟢 Público |
| **Tags** | Coordinador/Veterinario/Propietario | Validación | PostgreSQL | Permanente | 🟡 Confidencial |
| **Visibilidades** | Coordinador/Veterinario/Propietario | Validación | PostgreSQL | Permanente | 🟡 Confidencial |
| **Versiones** | Coordinador/Veterinario/Propietario | Snapshot | PostgreSQL | Permanente | 🟠 Restringido |
| **Consentimientos** | Coordinador/Veterinario/Propietario | Validación + Versionado | PostgreSQL | Permanente | 🔴 Crítico |
| **Eliminaciones** | Coordinador/Propietario | Soft delete + Cuarentena | PostgreSQL | 2 años | 🟠 Restringido |
| **Logs de gestión** | Todos los componentes | Append-only + PQC | PostgreSQL + KIZUSHI | Permanente | 🔴 Crítico |
| **Audit trail** | Todos los componentes | Append-only + PQC | PostgreSQL + KIZUSHI | Permanente | 🔴 Crítico |
| **LTV Archives** | KIZUSHI | PQC + LTV | S3 WORM | Permanente | 🔴 Crítico |
| **Circuit breaker state** | Sistema | Monitoreo + state management | Redis | 60s (TTL) | 🟢 Público |
| **Eventos de dominio** | Todos los componentes | CloudEvents | Kafka, KIZUSHI | 30 días (Kafka), Permanente (KIZUSHI) | 🟠 Restringido |
| **Fotos importadas** | Sistema | Creación desde datos legacy | PostgreSQL | Permanente | 🟠 Restringido |
| **Notificaciones SENASA** | Sistema | Envío + confirmación | PostgreSQL (append-only) | 2 años | 🟠 Restringido |
| **Notificaciones stud books** | Sistema | Envío + confirmación | PostgreSQL | 2 años | 🟢 Público |

### 10.3. Consideraciones de Privacidad en Data Lineage

| Flujo | Datos Personales | Nivel | Controles |
|-------|------------------|-------|-----------|
| **Archivos → PostgreSQL + S3** | Fotos completas | 🔴 Crítico | Cifrado AES-256-GCM, RLS, GDPR Art. 25 |
| **Metadata → PostgreSQL** | Metadata EXIF | 🟠 Restringido | Sanitización, Encryption at rest, access control |
| **GPS → PostgreSQL** | Ubicaciones | 🔴 Crítico | Cifrado AES-256-GCM, Consentimiento, GDPR Art. 25 |
| **Hashes → PostgreSQL** | Hashes perceptuales | 🟢 Público | Access control |
| **Miniaturas → PostgreSQL + S3** | Miniaturas | 🟢 Público | Access control, Publication Firewall |
| **Tags → PostgreSQL** | Etiquetas | 🟡 Confidencial | Access control |
| **Visibilidades → PostgreSQL** | Configuraciones de visibilidad | 🟡 Confidencial | Access control, Publication Firewall |
| **Versiones → PostgreSQL** | Versiones de fotos | 🟠 Restringido | Access control |
| **Consentimientos → PostgreSQL** | Consentimientos | 🔴 Crítico | Append-only, PQC, GDPR Art. 25 |
| **Eliminaciones → PostgreSQL** | Eliminaciones | 🟠 Restringido | Soft delete, Cuarentena 30 días |
| **Logs → PostgreSQL** | Logs de gestión | 🔴 Crítico | Append-only, PQC + LTV |
| **Audit trail → PostgreSQL** | Todos los cambios | 🔴 Crítico | Append-only, PQC + LTV |
| **Eventos → Kafka** | Eventos de dominio | 🟠 Restringido | PII masking in logs |
| **LTV Archives → S3 WORM** | Eventos sellados | 🔴 Crítico | PQC signatures, WORM storage |

---

## 11. Seguridad y Privacidad de Datos

### 11.1. Row Level Security (RLS)

**Políticas implementadas:**

```sql
-- RLS para fotos
ALTER TABLE uma.fotos ENABLE ROW LEVEL SECURITY;
CREATE POLICY fotos_tenant_isolation ON uma.fotos
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID)
    WITH CHECK (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- RLS para versiones
ALTER TABLE uma.foto_versiones ENABLE ROW LEVEL SECURITY;
CREATE POLICY versiones_tenant_isolation ON uma.foto_versiones
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- RLS para miniaturas
ALTER TABLE uma.foto_miniaturas ENABLE ROW LEVEL SECURITY;
CREATE POLICY miniaturas_tenant_isolation ON uma.foto_miniaturas
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- RLS para tags
ALTER TABLE uma.foto_tags ENABLE ROW LEVEL SECURITY;
CREATE POLICY tags_tenant_isolation ON uma.foto_tags
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- RLS para consentimientos (acceso restringido por GDPR Art. 25)
ALTER TABLE uma.consentimientos_geolocalizacion ENABLE ROW LEVEL SECURITY;
CREATE POLICY consentimientos_tenant_isolation ON uma.consentimientos_geolocalizacion
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

CREATE POLICY consentimientos_dpo_access ON uma.consentimientos_geolocalizacion
    FOR SELECT
    TO uma_dpo_role
    USING (TRUE);

-- RLS para eliminaciones
ALTER TABLE uma.fotos_eliminadas ENABLE ROW LEVEL SECURITY;
CREATE POLICY eliminadas_tenant_isolation ON uma.fotos_eliminadas
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- RLS para archivos (acceso restringido por GDPR Art. 25)
ALTER TABLE uma.archivos_foto ENABLE ROW LEVEL SECURITY;
CREATE POLICY archivos_tenant_isolation ON uma.archivos_foto
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

CREATE POLICY archivos_dpo_access ON uma.archivos_foto
    FOR SELECT
    TO uma_dpo_role
    USING (TRUE);

-- RLS para metadata
ALTER TABLE uma.metadata_exif ENABLE ROW LEVEL SECURITY;
CREATE POLICY metadata_tenant_isolation ON uma.metadata_exif
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- RLS para ubicaciones (acceso restringido por GDPR Art. 25)
ALTER TABLE uma.ubicaciones_gps ENABLE ROW LEVEL SECURITY;
CREATE POLICY ubicaciones_tenant_isolation ON uma.ubicaciones_gps
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

CREATE POLICY ubicaciones_dpo_access ON uma.ubicaciones_gps
    FOR SELECT
    TO uma_dpo_role
    USING (TRUE);

-- RLS para hashes
ALTER TABLE uma.hashes_perceptuales ENABLE ROW LEVEL SECURITY;
CREATE POLICY hashes_tenant_isolation ON uma.hashes_perceptuales
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- RLS para checksums
ALTER TABLE uma.checksums_foto ENABLE ROW LEVEL SECURITY;
CREATE POLICY checksums_tenant_isolation ON uma.checksums_foto
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- RLS para visibilidades
ALTER TABLE uma.visibilidades_foto ENABLE ROW LEVEL SECURITY;
CREATE POLICY visibilidades_tenant_isolation ON uma.visibilidades_foto
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- RLS para etiquetas
ALTER TABLE uma.etiquetas ENABLE ROW LEVEL SECURITY;
CREATE POLICY etiquetas_tenant_isolation ON uma.etiquetas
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
ALTER TABLE uma.fotos FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.foto_versiones FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.foto_miniaturas FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.foto_tags FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.consentimientos_geolocalizacion FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.fotos_eliminadas FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.archivos_foto FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.metadata_exif FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.ubicaciones_gps FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.hashes_perceptuales FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.checksums_foto FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.visibilidades_foto FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.etiquetas FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.audit_entries FORCE ROW LEVEL SECURITY;
```

### 11.2. Encriptación de Datos

| Tipo de Dato | Método de Encriptación | Clave | Ubicación |
|--------------|----------------------|-------|-----------|
| **Fotos en PostgreSQL** | AES-256-GCM (column-level) | KMS managed key | Server-side |
| **GPS en PostgreSQL** | AES-256-GCM (column-level) | KMS managed key | Server-side |
| **Archivos de foto en S3** | SSE-S3 + ZKP | AWS managed key + ZKP | S3 WORM |
| **Miniaturas en S3** | SSE-S3 | AWS managed key | S3 WORM |
| **Reportes en S3** | SSE-S3 + PQC signatures | AWS managed key + PQC | S3 WORM |
| **LTV Archives en S3** | PQC signatures + LTV | HSM managed key | S3 WORM |
| **Datos en tránsito** | TLS 1.3 | Certificate managed | Network |
| **Cache en Redis** | No encriptado (red privada) | — | Redis cluster |
| **Backups** | AES-256 | KMS managed key | S3 Glacier |
| **Checkpoints en Redis** | No encriptado (red privada) | — | Redis cluster |
| **Jobs en Redis** | No encriptado (red privada) | — | Redis cluster |

### 11.3. Data Masking para Perfiles Públicos

**Vista con masking:**

```sql
CREATE VIEW uma.fotos_public_profile AS
SELECT 
    f.id,
    f.equino_id,
    f.estado,
    f.activo,
    f.created_at,
    a.nombre AS archivo_nombre,
    a.formato,
    a.tamano,
    -- Sanitizacion de checksum (mostrar solo primeros 8 caracteres)
    CONCAT(LEFT(a.checksum, 8), '...') AS archivo_checksum_sanitizado,
    m.camara_marca,
    m.camara_modelo,
    m.fecha_toma,
    v.tipo AS visibilidad_tipo,
    -- No exponer ubicacion GPS
    FALSE AS tiene_ubicacion,
    -- No exponer metadata sensible
    FALSE AS tiene_metadata_completa
FROM uma.fotos f
LEFT JOIN uma.archivos_foto a ON f.archivo_id = a.id
LEFT JOIN uma.metadata_exif m ON f.metadata_id = m.id
LEFT JOIN uma.visibilidades_foto v ON f.visibilidad_id = v.id
WHERE f.deleted_at IS NULL
  AND f.activo = TRUE
  AND v.tipo = 'Publica';

-- Grants para perfil publico
GRANT SELECT ON uma.fotos_public_profile TO PUBLIC;
REVOKE ALL ON uma.fotos FROM PUBLIC;
REVOKE ALL ON uma.archivos_foto FROM PUBLIC;
REVOKE ALL ON uma.ubicaciones_gps FROM PUBLIC;
REVOKE ALL ON uma.consentimientos_geolocalizacion FROM PUBLIC;
```

### 11.4. Políticas de Retención de Datos

| Tipo de Dato | Retención Activa | Archivado | Eliminación | Base Legal |
|--------------|------------------|-----------|-------------|------------|
| **Fotos activas** | Permanente | N/A | Nunca (soft delete) | ISO 11784/11785, UELN |
| **Fotos eliminadas** | 2 años | 10 años | Auto | Ley 14.346 |
| **Reportes permanentes** | Permanente | N/A | Nunca | Ley 14.346 |
| **Reportes temporales** | 30 días | 10 años | Auto | Ley 14.346 |
| **Logs de gestión** | Permanente | N/A | Nunca (append-only) | UELN Standard |
| **Archivos de foto** | 2 años | Permanente | Auto | GDPR Art. 25 |
| **Versiones de foto** | Permanente | N/A | Nunca | UELN Standard |
| **Miniaturas** | Permanente | N/A | Nunca | UELN Standard |
| **Tags** | Permanente | N/A | Nunca | UELN Standard |
| **Consentimientos** | Permanente | N/A | Nunca (append-only) | GDPR Art. 25 |
| **Eliminaciones** | 2 años | 10 años | Auto | GDPR Art. 25 |
| **Hashes perceptuales** | Permanente | N/A | Nunca | UELN Standard |
| **Audit trail** | 2 años | Permanente | Nunca (append-only) | ISO 27001, SOC 2 |
| **LTV Archives** | Permanente | N/A | Nunca | RFC 3126 |
| **Circuit breaker state** | 60s (TTL) | N/A | Auto (TTL) | Performance |
| **Cache Redis** | 5 minutos | N/A | Auto (TTL) | Performance |
| **Eventos Kafka** | 30 días | N/A | Auto (retention policy) | Performance |

### 11.5. Controles de Privacidad Específicos de UC08

| Control | Implementación | Tabla/Campo Afectado |
|---------|----------------|---------------------|
| **Consentimiento Explícito** | ConsentValidator con versioning | `consentimientos_geolocalizacion` |
| **Cifrado AES-256-GCM** | PhotoEncryptor con triggers automáticos | `archivos_foto.datos_cifrados` |
| **Cifrado GPS** | GPSEncryptor con triggers automáticos | `ubicaciones_gps.datos_cifrados` |
| **Access Control Estricto** | RLS + roles específicos (uma_foto_role, uma_dpo_role) | `archivos_foto`, `ubicaciones_gps`, `consentimientos_geolocalizacion` |
| **Audit Trail Específico** | AuditEntry con firmas PQC | `audit_entries` con tipo "Foto" |
| **Data Minimization** | Solo datos necesarios para gestión | Todos los campos opcionales |
| **Purpose Limitation** | Solo para documentación equina | Consentimiento versionado |
| **Storage Limitation** | Retención de 2 años + purga automática | `archivos_foto` |
| **Right to Access** | DSAR support para propietarios | Audit trail + exportación |
| **Right to Erasure** | Crypto-shredding para fotos | PhotoEncryptor con key rotation |
| **Right to Portability** | JSON export de fotos | ArchivoFoto con export |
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
V77__create_fotos_table.sql
V78__create_foto_versiones_table.sql
V79__create_foto_miniaturas_table.sql
V80__create_foto_tags_table.sql
V81__create_consentimientos_geolocalizacion_table.sql
V82__create_fotos_eliminadas_table.sql
V83__create_archivos_foto_table.sql
V84__create_metadata_exif_table.sql
V85__create_ubicaciones_gps_table.sql
V86__create_hashes_perceptuales_table.sql
V87__create_checksums_foto_table.sql
V88__create_visibilidades_foto_table.sql
V89__create_miniaturas_config_table.sql
V90__create_etiquetas_table.sql
V91__add_rls_policies_uc08.sql
V92__add_append_only_triggers.sql
V93__add_optimistic_locking_triggers.sql
V94__add_state_transition_triggers.sql
V95__add_encryption_triggers.sql
V96__create_public_views_uc08.sql
V97__insert_initial_data.sql
```

### 12.2. Ejemplo de Migration Script

```sql
-- V77__create_fotos_table.sql

-- Crear tabla principal de fotos
CREATE TABLE uma.fotos (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    equino_id UUID NOT NULL REFERENCES uma.equinos(id),
    archivo_id UUID NOT NULL REFERENCES uma.archivos_foto(id),
    metadata_id UUID NOT NULL REFERENCES uma.metadata_exif(id),
    ubicacion_id UUID REFERENCES uma.ubicaciones_gps(id),
    hash_perceptual_id UUID NOT NULL REFERENCES uma.hashes_perceptuales(id),
    checksum_id UUID NOT NULL REFERENCES uma.checksums_foto(id),
    visibilidad_id UUID NOT NULL REFERENCES uma.visibilidades_foto(id),
    estado uma.estado_foto_enum NOT NULL DEFAULT 'Activa',
    tenant_id UUID NOT NULL,
    version INTEGER NOT NULL DEFAULT 1,
    activo BOOLEAN NOT NULL DEFAULT TRUE,
    deleted_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    CONSTRAINT chk_fotos_estado CHECK (
        estado IN ('Activa', 'Versionada', 'Eliminada', 'EnCuarentena')
    ),
    CONSTRAINT chk_fotos_soft_delete CHECK (
        (deleted_at IS NULL AND activo = TRUE) OR
        (deleted_at IS NOT NULL AND activo = FALSE)
    )
);

-- Índices
CREATE INDEX idx_fotos_equino ON uma.fotos(equino_id);
CREATE INDEX idx_fotos_archivo ON uma.fotos(archivo_id);
CREATE INDEX idx_fotos_estado ON uma.fotos(estado);
CREATE INDEX idx_fotos_tenant ON uma.fotos(tenant_id);
CREATE INDEX idx_fotos_fecha ON uma.fotos(created_at DESC);

-- RLS
ALTER TABLE uma.fotos ENABLE ROW LEVEL SECURITY;
CREATE POLICY fotos_tenant_isolation ON uma.fotos
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Trigger para updated_at
CREATE TRIGGER fotos_updated_at
    BEFORE UPDATE ON uma.fotos
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_fotos_updated_at();

-- Comentario
COMMENT ON TABLE uma.fotos IS 'Gestion de fotos multimedia de equinos (UC08 - Ley 14.346)';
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

---

## 13. ADRs de Modelo de Datos

### 13.1. ADR-DM-UC08-001: Tabla `fotos` como Tabla Principal con Optimistic Locking

- **Estado**: ✅ Accepted
- **Contexto:** UC08 requiere gestión multimedia de miles de fotos, y múltiples actores pueden intentar modificar la misma foto simultáneamente.
- **Decisión**: Crear tabla `uma.fotos` como tabla principal con campo `version` para optimistic locking.
- **Consecuencias**:
  - ✅ Prevención de pérdida de actualizaciones
  - ✅ Mejor performance que pessimistic locking
  - ✅ Detección temprana de conflictos
  - ⚠️ Requiere manejo de errores y reintentos
  - ⚠️ Posible frustración de usuario si hay alta contención
  - ⚠️ Necesita rate limiting per foto

### 13.2. ADR-DM-UC08-002: Tablas `foto_versiones` y `foto_miniaturas` Separadas

- **Estado**: ✅ Accepted
- **Contexto:** Las versiones y miniaturas son procesos distintos con diferentes ciclos de vida.
- **Decisión**: Modelar `foto_versiones` y `foto_miniaturas` como tablas separadas.
- **Consecuencias**:
  - ✅ Separación clara de responsabilidades
  - ✅ Fácil extensión de tipos de versiones y miniaturas
  - ✅ Audit trail separado para cada proceso
  - ⚠️ Dos tablas que mantener
  - ⚠️ Requiere coordinación entre ambas
  - ⚠️ Necesita timeout handling

### 13.3. ADR-DM-UC08-003: Tabla `archivos_foto` con Cifrado Automático

- **Estado**: ✅ Accepted
- **Contexto:** Los archivos de foto pueden contener información sensible que requiere protección especial (GDPR Art. 25).
- **Decisión**: Crear tabla `uma.archivos_foto` con trigger de cifrado automático para fotos.
- **Consecuencias**:
  - ✅ Protección automática de fotos
  - ✅ Cumplimiento de GDPR Art. 25
  - ✅ Audit trail específico
  - ⚠️ Complejidad de cifrado
  - ⚠️ Overhead de performance
  - ⚠️ Requiere key management

### 13.4. ADR-DM-UC08-004: Tablas Append-Only para Consentimientos y Audit Trail

- **Estado**: ✅ Accepted
- **Contexto:** Los consentimientos y audit trail deben ser inmutables para compliance legal.
- **Decisión**: Crear tablas `uma.consentimientos_geolocalizacion` y `uma.audit_entries` como append-only con triggers que prevengan UPDATE y DELETE.
- **Consecuencias**:
  - ✅ Audit trail inmutable
  - ✅ Compliance con ISO 27001 A.12, SOC 2, GDPR Art. 25
  - ✅ Trazabilidad legal completa
  - ⚠️ Storage adicional
  - ⚠️ Complejidad de queries
  - ⚠️ Imposibilidad de corregir errores sin proceso formal de enmienda (insertar nueva fila correctiva)

### 13.5. ADR-DM-UC08-005: Tablas de Checkpoints para Recovery

- **Estado**: ✅ Accepted
- **Contexto:** El procesamiento asíncrono de generación de miniaturas requiere checkpoints para recovery.
- **Decisión**: Crear tabla `uma.checkpoints_importacion` con estados y recovery points.
- **Consecuencias**:
  - ✅ Recovery ante fallos
  - ✅ Progreso preservado
  - ✅ Mejor resiliencia
  - ⚠️ Requiere storage adicional
  - ⚠️ Complejidad de gestión de checkpoints
  - ⚠️ Necesita monitoring de checkpoints

### 13.6. ADR-DM-UC08-006: Tabla `jobs_reintento` para Gestión de Reintentos

- **Estado**: ✅ Accepted
- **Contexto:** UC08 tiene múltiples reintentos programados (notificaciones SENASA, sincronización CDN, reintento S3).
- **Decisión**: Crear tabla `uma.jobs_reintento` con estados y exponential backoff.
- **Consecuencias**:
  - ✅ Gestión centralizada de reintentos
  - ✅ Exponential backoff configurable
  - ✅ Audit trail de reintentos
  - ⚠️ Requiere job scheduler
  - ⚠️ Complejidad de manejo de múltiples jobs
  - ⚠️ Necesita monitoring de jobs

### 13.7. ADR-DM-UC08-007: Tabla `visibilidades_foto` con Versionado

- **Estado**: ✅ Accepted
- **Contexto:** Las visibilidades pueden cambiar múltiples veces y se requiere trazabilidad completa.
- **Decisión**: Crear tabla `uma.visibilidades_foto` con versionado y audit trail.
- **Consecuencias**:
  - ✅ Trazabilidad completa de cambios de visibilidad
  - ✅ Posibilidad de restaurar visibilidad anterior
  - ✅ Audit trail específico
  - ⚠️ Requiere gestión de versiones
  - ⚠️ Posible conflicto entre versiones
  - ⚠️ Necesita documentación clara

### 13.8. ADR-DM-UC08-008: Metadata JSONB para Datos Específicos de Multimedia

- **Estado**: ✅ Accepted
- **Contexto:** Los datos de multimedia requieren datos específicos que varían por tipo.
- **Decisión**: Usar columnas `metadata`, `ubicacion`, `hash_perceptual`, `visibilidad`, `miniaturas_config`, `etiquetas`, `audit_entries`, `firma_pqc` JSONB para almacenar datos específicos.
- **Consecuencias**:
  - ✅ Flexibilidad para diferentes tipos de datos
  - ✅ Sin necesidad de múltiples tablas
  - ✅ Fácil extensión a nuevos tipos
  - ⚠️ Requiere validación de schema a nivel de aplicación
  - ⚠️ Queries sobre JSONB pueden ser lentas
  - ⚠️ Necesita documentación clara de schema por tipo

### 13.9. ADR-DM-UC08-009: Circuit Breaker State en Redis

- **Estado**: ✅ Accepted
- **Contexto:** Los APIs de CDN, S3, KIZUSHI, UMA-15 y UMA-16 pueden fallar y necesitan circuit breakers.
- **Decisión**: Almacenar estado de circuit breakers en Redis con TTL de 60 segundos.
- **Consecuencias**:
  - ✅ Estado compartido entre instancias
  - ✅ Rápida lectura/escritura
  - ✅ Auto-expiración con TTL
  - ⚠️ Requiere Redis disponible
  - ⚠️ Posible pérdida de estado si Redis cae
  - ⚠️ Necesita fallback a estado por defecto

### 13.10. ADR-DM-UC08-010: Vistas Públicas con Data Masking

- **Estado**: ✅ Accepted
- **Contexto:** Los perfiles públicos de fotos no deben revelar PII sensible ni detalles de auditoría.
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
| **RISK-DM-UC08-001** | Data leakage entre tenants por fallo de RLS | 2 | 5 | 10 | Testing exhaustivo de políticas RLS + audit | Security Engineer |
| **RISK-DM-UC08-002** | Modificación de tablas append-only | 1 | 5 | 5 | Triggers de prevención + audit de BD | DBA Lead |
| **RISK-DM-UC08-003** | Race condition en gestión concurrente | 3 | 4 | 12 | Optimistic locking + testing | Architect |
| **RISK-DM-UC08-004** | APIs de CDN/S3/KIZUSHI/UMA-15/UMA-16 caen durante procesamiento | 3 | 4 | 12 | Circuit breakers + fallbacks + reconciliation job | Integration Lead |
| **RISK-DM-UC08-005** | SENASA API cae durante notificación | 3 | 4 | 12 | Circuit breaker + notificación diferida | Integration Lead |
| **RISK-DM-UC08-006** | Stud Books APIs caen durante notificación | 3 | 4 | 12 | Circuit breaker + notificación diferida | Integration Lead |
| **RISK-DM-UC08-007** | KIZUSHI cae durante sellado | 2 | 5 | 10 | Buffer + retry + DLQ | SRE Lead |
| **RISK-DM-UC08-008** | Fotos se filtran | 1 | 5 | 5 | Cifrado + access control + audit | Security Lead |
| **RISK-DM-UC08-009** | GPS se filtra | 2 | 4 | 8 | Cifrado + consentimiento + sanitización | DPO |
| **RISK-DM-UC08-010** | Secuencia de versiones se corrompe | 1 | 5 | 5 | Locks distribuidos + backup de secuencias | DBA Lead |
| **RISK-DM-UC08-011** | Job de reintento no se ejecuta | 2 | 4 | 8 | Monitoring + alertas + manual fallback | SRE Lead |
| **RISK-DM-UC08-012** | Performance degradation por transacción compleja | 3 | 3 | 9 | Benchmarking continuo + profiling | DBA Lead |
| **RISK-DM-UC08-013** | Schema migration falla en producción | 2 | 5 | 10 | Blue-green deployment + rollback plan | DevOps Lead |
| **RISK-DM-UC08-014** | Checkpoint corrupto tras fallo | 1 | 4 | 4 | Validation de checkpoints + fallback a Idle | SRE Lead |
| **RISK-DM-UC08-015** | Pérdida de progreso en gestión | 2 | 4 | 8 | Checkpointing + recovery + audit trail | SRE Lead |

---

## 15. Referencias Cruzadas

### 15.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `04_Initial_Domain_Model.md` (UMA-08) | Entidades y VOs que se mapean a tablas |
| `08_Final_Class_Design.md` (UMA-08) | Clases que implementan el modelo |
| `09_Modern_Artifacts.md` (UMA-08) | Data Flow Diagrams |
| `11_UC_Specific_Security_Threats.md` (UMA-08) | Amenazas a datos |
| `13_Test_Strategy_and_Acceptance.md` (UMA-08) | Tests de modelo de datos |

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
| **GDPR Art. 25** | UE | https://gdpr.eu/article-25 | Privacy by design |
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
| **EXIF 3.0** | CIPA | https://www.cipa.jp/std/documents/e/DC-008-2020_E.pdf | Metadata de imágenes |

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
| 1.0 | 2026-12-27 | Gastón Ruiz | Creación inicial del modelo de datos específico con 14 tablas nuevas (fotos, foto_versiones, foto_miniaturas, foto_tags, consentimientos_geolocalizacion, fotos_eliminadas, archivos_foto, metadata_exif, ubicaciones_gps, hashes_perceptuales, checksums_foto, visibilidades_foto, miniaturas_config, etiquetas), 8 enums, ERD, schema PostgreSQL completo con constraints/índices/RLS/triggers append-only/triggers de transición de estado/triggers de cifrado/optimistic locking, JSON Schemas para APIs, 10 CloudEvents Schemas, Redis cache structures, S3 WORM structure, RLS policies, data masking views, retention policies, data lineage, seguridad/privacidad, migración, 10 ADRs y 15 riesgos |

---

## 17. Anexos

- **Anexo A:** Schema PostgreSQL completo (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/schema-uc08.sql`)
- **Anexo B:** JSON Schemas para APIs (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/json-schemas-uc08/`)
- **Anexo C:** CloudEvents Schemas (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/cloudevents-schemas-uc08/`)
- **Anexo D:** Redis Data Structures (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/redis-structures-uc08.md`)
- **Anexo E:** S3 Bucket Policy (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/s3-policy-uc08.json`)
- **Anexo F:** RLS Policies (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/rls-policies-uc08.sql`)
- **Anexo G:** Migration Scripts (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/migrations-uc08/`)
- **Anexo H:** Append-Only Triggers (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/append-only-triggers-uc08.sql`)
- **Anexo I:** Optimistic Locking Triggers (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/optimistic-locking-triggers-uc08.sql`)
- **Anexo J:** State Transition Triggers (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/state-transition-triggers-uc08.sql`)
- **Anexo K:** Encryption Triggers (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/encryption-triggers-uc08.sql`)
- **Anexo L:** Public Views (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/public-views-uc08.sql`)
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
- **Anexo AA:** EXIF 3.0 Specification (`https://www.cipa.jp/std/documents/e/DC-008-2020_E.pdf`)
- **Anexo AB:** Lista de Formatos de Foto Soportados
- **Anexo AC:** Ejemplos de Metadata EXIF
- **Anexo AD:** Algoritmos de Hash Perceptual (pHash, dHash)
- **Anexo AE:** Configuración de CDN
- **Anexo AF:** Procedimiento de Sanitización de Metadata
- **Anexo AG:** Procedimiento de Versionado de Fotos
- **Anexo AH:** Procedimiento de Eliminación Segura
- **Anexo AI:** Procedimiento de Cambio de Visibilidad
- **Anexo AJ:** Procedimiento de Consentimiento de Geolocalización
- **Anexo AK:** Procedimiento de Detección de Duplicadas

---

<div align="center">
<i>馬 — "Caballo" — El modelo de datos como fundamento del sistema de gestión multimedia en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-08 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>📊 Este documento contiene el modelo de datos específico del UC UMA-08. Acceso obligatorio para Data Architects, DBAs, Backend Developers, Legal Counsel, Compliance Officers, DPOs y auditores.</i>
</div>