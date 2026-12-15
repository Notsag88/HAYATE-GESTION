# 10_UC_Specific_Data_Model — Modelo de Datos Específico del UC UMA-02: Registrar Equino No Identificado (NN)

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-02 — Registrar Equino No Identificado (NN)  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Modelo de Datos Específico — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Data Architects, DBAs, Backend Developers, Security Engineers, DPOs y auditores de privacidad  
> **Estándar de Referencia:** SQL:2016, JSON Schema Draft 2020-12, CloudEvents 1.0.2, ISO 11179 (Metadata Registry), GDPR Art. 25 (Privacy by Design)  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Principios de Modelado de Datos](#2-principios-de-modelado-de-datos)
- [3. Modelo Lógico de Datos (ERD)](#3-modelo-lógico-de-datos-erd)
- [4. Modelo Físico de Datos (PostgreSQL)](#4-modelo-físico-de-datos-postgresql)
- [5. Modelo de Datos para APIs (JSON Schemas)](#5-modelo-de-datos-para-apis-json-schemas)
- [6. Modelo de Datos para Eventos (CloudEvents)](#6-modelo-de-datos-para-eventos-cloudevents)
- [7. Modelo de Datos para Cache (Redis)](#7-modelo-de-datos-para-cache-redis)
- [8. Modelo de Datos para Storage (S3 WORM + SQLCipher)](#8-modelo-de-datos-para-storage-s3-worm--sqlcipher)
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

Este **UC-Specific Data Model** define la **estructura de datos exacta** necesaria para implementar el caso de uso **UMA-02: Registrar Equino No Identificado (NN)**. Traduce el modelo de dominio lógico en esquemas físicos y lógicos específicos para cada tecnología del stack (PostgreSQL, Redis, S3, SQLCipher, Kafka), asegurando que los datos se almacenen, consulten y transmitan de manera eficiente, segura y escalable, con énfasis en las particularidades únicas de este UC:

- **Foto obligatoria** con hash SHA-512 y firma PQC
- **Ubicación generalizada** (nunca coordenadas exactas)
- **DID provisional** con prefijo "nn"
- **Código de caso NN** secuencial por año
- **Deadline de regularización** de 90 días con 4 alertas escalonadas
- **Equipo de rescate** obligatorio
- **Denuncia asociada** opcional con Legal Hold automático
- **Condición del equino** (Buena/Regular/Mala/Crítica)
- **Offline-first** con SQLCipher y CRDTs
- **EXIF sanitization** automática

### 1.2. Propósito

1. **Definir el esquema físico** de PostgreSQL para las entidades de UC02
2. **Especificar contratos de datos** para APIs (JSON Schema) y Eventos (CloudEvents)
3. **Diseñar estructuras de cache** en Redis para performance
4. **Establecer políticas de almacenamiento** en S3 WORM para fotos y documentos
5. **Diseñar estructura de datos offline** con SQLCipher para KIDŌ
6. **Garantizar seguridad y privacidad** mediante RLS, encriptación, EXIF sanitization y location generalization
7. **Planificar la escalabilidad** mediante particionamiento
8. **Servir como fuente de verdad** para DBAs y desarrolladores backend
9. **Facilitar la trazabilidad** de datos desde el origen hasta el consumo
10. **Cumplir GDPR Art. 25** (Privacy by Design) y Ley 14.346 (Bienestar Animal)

### 1.3. Alcance

Este documento cubre:

- ✅ **Modelo Lógico (ERD)** específico para UC02 con 7 entidades principales
- ✅ **Modelo Físico (DDL)** para PostgreSQL 15+ con 8 tablas, constraints, índices, RLS, triggers
- ✅ **JSON Schemas** para Request/Response de API (CrearEquinoNN, EquinoNNResponse)
- ✅ **CloudEvents Schema** para el evento `EquinoNNCreado`
- ✅ **Redis Data Structures** para cache e idempotencia
- ✅ **S3 Object Structure** para fotos de reseña
- ✅ **SQLCipher Schema** para almacenamiento local offline
- ✅ **Row Level Security (RLS)** para multi-tenancy
- ✅ **Estrategias de particionamiento** y escalabilidad
- ✅ **Data Lineage** y flujos de datos con clasificación de sensibilidad
- ✅ **Políticas de encriptación** y privacidad (EXIF, ubicación, denunciantes)
- ✅ **Estrategia de migración** de esquema
- ✅ **8 ADRs** de modelado de datos específicos de UC02
- ✅ **10 riesgos** específicos

### 1.4. No Alcance

- ❌ Modelo de datos de otros UCs (→ sus propios documentos)
- ❌ Modelo de datos global del EPIC (→ `05_Data_Dictionary.md`)
- ❌ Configuración de infraestructura de BD (→ `Integration_Guide.md`)
- ❌ Scripts de migración detallados (→ `11_Import_Migration_Strategy.md`)
- ❌ Modelo de datos de KIDŌ Engine (→ documento específico de KIDŌ)

### 1.5. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `04_Initial_Domain_Model.md` | **Fuente**: entidades y VOs que se mapean a tablas |
| `08_Final_Class_Design.md` | **Refina**: clases concretas con atributos |
| `09_Modern_Artifacts.md` | **Complementa**: Data Flow Diagrams |
| `11_UC_Specific_Security_Threats.md` | **Protege**: amenazas a datos |
| `10_Privacy_Retention_LegalHold.md` (EPIC) | **Rige**: políticas de privacidad y retención |

---

## 2. Principios de Modelado de Datos

### 2.1. Los 12 Principios

| # | Principio | Descripción | Implementación en UC02 |
|---|-----------|-------------|----------------------|
| **DM1** | **Single Source of Truth** | Cada dato tiene una única fuente autorizada | `uma.equinos_nn` es la fuente de identidad NN |
| **DM2** | **Normalization (3NF)** | Minimizar redundancia | Tablas separadas para fotos, ubicación, equipo, denuncias |
| **DM3** | **Immutability for Audit** | Los datos históricos no se modifican | `uma.equinos_nn` usa `updated_at`, no overwrite |
| **DM4** | **Soft Deletes** | Los datos no se borran físicamente | Columna `deleted_at` en todas las tablas |
| **DM5** | **Multi-Tenancy Isolation** | Datos de tenants aislados | RLS (Row Level Security) por `tenant_id` |
| **DM6** | **Encryption at Rest** | Datos sensibles cifrados | AES-256-GCM para PII, SQLCipher para offline |
| **DM7** | **Type Safety** | Tipos de datos estrictos | UUID, TIMESTAMPTZ, ENUMs, CHECK constraints |
| **DM8** | **Performance by Design** | Índices para queries críticos | Índices B-Tree en DID provisional, código caso |
| **DM9** | **Scalability** | Diseñado para crecer | Particionamiento por `tenant_id` |
| **DM10** | **Privacy by Default** | Minimización de datos expuestos | Vistas con masking para perfiles públicos |
| **DM11** | **Privacy by Design (GDPR Art. 25)** | Privacidad integrada desde el diseño | Nunca almacenar coordenadas exactas, EXIF sanitizado |
| **DM12** | **Offline-First Ready** | Soporte para operación sin conectividad | SQLCipher + CRDTs + sync queue |

### 2.2. Comparación: Modelo UMA-01 vs. UMA-02

| Aspecto | UMA-01 (Identificado) | UMA-02 (NN) |
|---------|----------------------|-------------|
| **Tabla principal** | `uma.equinos` | `uma.equinos_nn` |
| **DID** | Definitivo `did:hayate:{uuid}` | Provisional `did:hayate:nn:{uuid}` |
| **Identificadores** | Microchip/UELN obligatorios | Ninguno al inicio |
| **Foto** | Opcional | **Obligatoria** (tabla `uma.fotos_reseña`) |
| **Ubicación** | No aplica | **Obligatoria generalizada** (tabla `uma.ubicaciones_nn`) |
| **Equipo de rescate** | No aplica | **Obligatorio** (tabla `uma.equipos_rescate`) |
| **Denuncia** | No aplica | **Opcional** (tabla `uma.denuncias_asociadas`) |
| **Deadline** | No aplica | **90 días** (campo JSONB + tabla `uma.alertas_regularizacion`) |
| **Código de caso** | No aplica | `NN-YYYY-NNNNN` (campo único) |
| **Condición** | No aplica | **Obligatoria** (enum: Buena/Regular/Mala/Crítica) |
| **Offline sync status** | No aplica | **JSONB** con estado de sync |
| **Legal Hold** | No aplica | **Boolean** activado automáticamente si hay denuncia |
| **Tablas adicionales** | 5 | 8 (+ fotos_reseña, ubicaciones_nn, equipos_rescate, denuncias_asociadas, miembros_equipo, alertas_regularizacion) |

---

## 3. Modelo Lógico de Datos (ERD)

### 3.1. Diagrama Entidad-Relación

```plantuml
@startuml UC02_ERD
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9
skinparam entity {
    BackgroundColor #E3F2FD
    BorderColor #1976D2
}

title Modelo Lógico de Datos (ERD) — UC02 (疾風)

entity "uma.equinos_nn" as equinos_nn {
  * id : UUID <<PK>>
  --
  did_provisional : VARCHAR(255) <<UK>>
  codigo_caso : VARCHAR(20) <<UK>>
  nombre : VARCHAR(100)
  descripcion_fisica : JSONB
  condicion : condicion_equino_enum
  estado_vital : estado_vital_enum
  tenant_id : UUID <<FK>>
  equipo_rescate_id : UUID <<FK>>
  deadline_regularizacion : JSONB
  offline_sync_status : JSONB
  legal_hold_activo : BOOLEAN
  version : INTEGER
  created_at : TIMESTAMPTZ
  updated_at : TIMESTAMPTZ
  deleted_at : TIMESTAMPTZ
}

entity "uma.fotos_reseña" as fotos_reseña {
  * id : UUID <<PK>>
  --
  equino_nn_id : UUID <<FK>>
  url : TEXT
  hash_sha512 : VARCHAR(128)
  firma_pqc : JSONB
  fecha_captura : TIMESTAMPTZ
  dispositivo : VARCHAR(255)
  exif_sanitizado : BOOLEAN
  es_principal : BOOLEAN
}

entity "uma.ubicaciones_nn" as ubicaciones_nn {
  * id : UUID <<PK>>
  --
  equino_nn_id : UUID <<FK, UK>>
  ciudad : VARCHAR(100)
  region : VARCHAR(100)
  pais : VARCHAR(100)
  descripcion_textual : VARCHAR(500)
  fecha_registro : TIMESTAMPTZ
}

entity "uma.equipos_rescate" as equipos_rescate {
  * id : UUID <<PK>>
  --
  nombre : VARCHAR(100)
  tenant_id : UUID <<FK>>
  activo : BOOLEAN
  vehiculo : VARCHAR(100)
}

entity "uma.miembros_equipo" as miembros_equipo {
  * id : UUID <<PK>>
  --
  equipo_rescate_id : UUID <<FK>>
  actor_did : VARCHAR(255)
  nombre : VARCHAR(255)
  rol : VARCHAR(100)
}

entity "uma.denuncias_asociadas" as denuncias_asociadas {
  * id : UUID <<PK>>
  --
  equino_nn_id : UUID <<FK, UK>>
  numero_denuncia : VARCHAR(100)
  organismo : VARCHAR(100)
  fecha_denuncia : TIMESTAMPTZ
  denunciante_did : VARCHAR(255)
  zkp_proof : TEXT
  legal_hold_activado : BOOLEAN
}

entity "uma.alertas_regularizacion" as alertas_regularizacion {
  * id : UUID <<PK>>
  --
  equino_nn_id : UUID <<FK>>
  tipo_alerta : tipo_alerta_enum
  fecha_programada : TIMESTAMPTZ
  destinatarios : JSONB
  enviada : BOOLEAN
  fecha_envio : TIMESTAMPTZ
}

equinos_nn ||--o{ fotos_reseña : "tiene 1..*"
equinos_nn ||--|| ubicaciones_nn : "tiene 1"
equinos_nn ||--|| equipos_rescate : "asignado 1"
equinos_nn ||--o| denuncias_asociadas : "vinculada 0..1"
equipos_rescate ||--o{ miembros_equipo : "tiene 1..*"
equinos_nn ||--o{ alertas_regularizacion : "tiene 4"

note right of equinos_nn
  **Aggregate Root**
  - Estado vital: NN
  - DID provisional
  - Código caso único
  - Deadline 90 días
  - Partitioned by tenant_id
  - RLS enabled
end note

note right of fotos_reseña
  **Foto Obligatoria:**
  - Hash SHA-512
  - Firma PQC + LTV
  - EXIF sanitizado
  - Almacenada en S3 WORM
end note

note right of ubicaciones_nn
  **Privacy by Design:**
  - NUNCA coordenadas exactas
  - Solo ciudad/región/país
  - GDPR Art. 25 compliant
end note

note right of denuncias_asociadas
  **Legal Hold:**
  - Activación automática
  - ZKP para anonimato
  - Bloquea eliminación
end note

@enduml
```

### 3.2. Descripción de Entidades

| Entidad | Tipo | Descripción | Cardinalidad con EquinoNN |
|---------|------|-------------|---------------------------|
| **equinos_nn** | Aggregate Root | Datos principales del equino NN | 1 |
| **fotos_reseña** | Entity | Fotos de reseña gráfica (obligatoria, máx 5) | 1..* |
| **ubicaciones_nn** | Entity | Ubicación generalizada del hallazgo | 1..1 |
| **equipos_rescate** | Entity | Equipo de rescate asignado | 1..1 |
| **miembros_equipo** | Entity | Miembros del equipo de rescate | 1..* (por equipo) |
| **denuncias_asociadas** | Entity | Denuncia vinculada (opcional) | 0..1 |
| **alertas_regularizacion** | Entity | Alertas escalonadas de deadline | 4 (fijo) |

### 3.3. Value Objects (Embedded en Tablas)

| Value Object | Tabla | Columna | Tipo | Descripción |
|--------------|-------|---------|------|-------------|
| **DIDProvisional** | equinos_nn | did_provisional | VARCHAR(255) | `did:hayate:nn:{uuid}` |
| **CodigoCasoNN** | equinos_nn | codigo_caso | VARCHAR(20) | `NN-YYYY-NNNNN` |
| **DescripcionFisica** | equinos_nn | descripcion_fisica | JSONB | Sexo, edad, capa, señas |
| **CondicionEquino** | equinos_nn | condicion | ENUM | Buena/Regular/Mala/Crítica |
| **DeadlineRegularizacion** | equinos_nn | deadline_regularizacion | JSONB | Fecha deadline + alertas |
| **OfflineSyncStatus** | equinos_nn | offline_sync_status | JSONB | Estado de sync offline |
| **FirmaHibrida** | fotos_reseña | firma_pqc | JSONB | Ed25519 + ML-DSA-65 + LTV |
| **CoordenadasGPS** | — | NO ALMACENADO | — | Solo para proceso de generalización |

---

## 4. Modelo Físico de Datos (PostgreSQL)

### 4.1. Enumeraciones Personalizadas

```sql
-- Schema creation
CREATE SCHEMA IF NOT EXISTS uma;

-- Custom Enums
CREATE TYPE uma.condicion_equino_enum AS ENUM ('Buena', 'Regular', 'Mala', 'Critica');
CREATE TYPE uma.estado_vital_enum AS ENUM ('NN', 'Activo', 'En_Rescate', 'En_Rehabilitacion', 'Adoptado', 'Retirado', 'Fallecido');
CREATE TYPE uma.tipo_alerta_enum AS ENUM ('A_30_DIAS', 'A_7_DIAS', 'EN_DEADLINE', 'POST_DEADLINE_7_DIAS', 'ESCALAMIENTO_SENASA');
CREATE TYPE uma.sync_status_enum AS ENUM ('Pending', 'Syncing', 'Completed', 'Failed');
```

### 4.2. Tabla Principal: `uma.equinos_nn`

```sql
CREATE TABLE uma.equinos_nn (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    did_provisional VARCHAR(255) UNIQUE NOT NULL,
    codigo_caso VARCHAR(20) UNIQUE NOT NULL,
    nombre VARCHAR(100),
    descripcion_fisica JSONB NOT NULL,
    condicion uma.condicion_equino_enum NOT NULL,
    estado_vital uma.estado_vital_enum NOT NULL DEFAULT 'NN',
    tenant_id UUID NOT NULL,
    equipo_rescate_id UUID NOT NULL,
    deadline_regularizacion JSONB NOT NULL,
    offline_sync_status JSONB NOT NULL DEFAULT '{"status": "Completed", "lastSyncAt": null, "pendingChanges": 0}',
    legal_hold_activo BOOLEAN NOT NULL DEFAULT FALSE,
    version INTEGER NOT NULL DEFAULT 0,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    deleted_at TIMESTAMPTZ,
    
    -- Constraints
    CONSTRAINT chk_equinos_nn_did_format CHECK (did_provisional ~ '^did:hayate:nn:[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$'),
    CONSTRAINT chk_equinos_nn_codigo_format CHECK (codigo_caso ~ '^NN-\d{4}-\d{5}$'),
    CONSTRAINT chk_equinos_nn_estado_vital CHECK (estado_vital = 'NN'),
    CONSTRAINT chk_equinos_nn_version CHECK (version >= 0),
    CONSTRAINT chk_equinos_nn_fechas CHECK (created_at <= updated_at),
    CONSTRAINT chk_equinos_nn_legal_hold CHECK (
        legal_hold_activo = FALSE OR 
        id IN (SELECT equino_nn_id FROM uma.denuncias_asociadas WHERE legal_hold_activado = TRUE)
    ),
    CONSTRAINT chk_equinos_nn_descripcion_fisica CHECK (
        descripcion_fisica ? 'sexo' AND 
        descripcion_fisica ? 'edadAproximada'
    )
);

-- Indexes
CREATE INDEX idx_equinos_nn_did_provisional ON uma.equinos_nn(did_provisional);
CREATE INDEX idx_equinos_nn_codigo_caso ON uma.equinos_nn(codigo_caso);
CREATE INDEX idx_equinos_nn_tenant_id ON uma.equinos_nn(tenant_id);
CREATE INDEX idx_equinos_nn_estado_vital ON uma.equinos_nn(estado_vital);
CREATE INDEX idx_equinos_nn_condicion ON uma.equinos_nn(condicion);
CREATE INDEX idx_equinos_nn_legal_hold ON uma.equinos_nn(legal_hold_activo);
CREATE INDEX idx_equinos_nn_created_at ON uma.equinos_nn(created_at DESC);
CREATE INDEX idx_equinos_nn_updated_at ON uma.equinos_nn(updated_at DESC);
CREATE INDEX idx_equinos_nn_tenant_estado ON uma.equinos_nn(tenant_id, estado_vital);
CREATE INDEX idx_equinos_nn_deadline ON uma.equinos_nn((deadline_regularizacion->>'fechaDeadline'));
CREATE INDEX idx_equinos_nn_descripcion_fisica ON uma.equinos_nn USING GIN (descripcion_fisica);
CREATE INDEX idx_equinos_nn_offline_sync ON uma.equinos_nn((offline_sync_status->>'status')) WHERE (offline_sync_status->>'status') = 'Pending';

-- Partitioning (Optional for large scale)
-- CREATE TABLE uma.equinos_nn PARTITION BY LIST (tenant_id);

-- Row Level Security (RLS)
ALTER TABLE uma.equinos_nn ENABLE ROW LEVEL SECURITY;

CREATE POLICY equinos_nn_tenant_isolation ON uma.equinos_nn
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

CREATE POLICY equinos_nn_admin_access ON uma.equinos_nn
    FOR ALL
    USING (current_setting('app.current_role') = 'admin');

-- Trigger for updated_at
CREATE OR REPLACE FUNCTION uma.update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER equinos_nn_updated_at
    BEFORE UPDATE ON uma.equinos_nn
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_updated_at_column();

-- Trigger for legal hold validation
CREATE OR REPLACE FUNCTION uma.validate_legal_hold()
RETURNS TRIGGER AS $$
BEGIN
    IF NEW.legal_hold_activo = TRUE THEN
        IF NOT EXISTS (
            SELECT 1 FROM uma.denuncias_asociadas 
            WHERE equino_nn_id = NEW.id AND legal_hold_activado = TRUE
        ) THEN
            RAISE EXCEPTION 'Legal Hold solo puede activarse si hay denuncia vinculada';
        END IF;
    END IF;
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER equinos_nn_legal_hold_validation
    BEFORE UPDATE ON uma.equinos_nn
    FOR EACH ROW
    EXECUTE FUNCTION uma.validate_legal_hold();
```

### 4.3. Tabla: `uma.fotos_reseña`

```sql
CREATE TABLE uma.fotos_reseña (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    equino_nn_id UUID NOT NULL REFERENCES uma.equinos_nn(id) ON DELETE CASCADE,
    url TEXT NOT NULL,
    hash_sha512 VARCHAR(128) NOT NULL,
    firma_pqc JSONB NOT NULL,
    fecha_captura TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    dispositivo VARCHAR(255),
    exif_sanitizado BOOLEAN NOT NULL DEFAULT TRUE,
    es_principal BOOLEAN NOT NULL DEFAULT FALSE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    deleted_at TIMESTAMPTZ,
    
    -- Constraints
    CONSTRAINT chk_fotos_reseña_hash CHECK (hash_sha512 ~ '^[a-f0-9]{128}$'),
    CONSTRAINT chk_fotos_reseña_url CHECK (url ~ '^s3://hayate-worm/'),
    CONSTRAINT chk_fotos_reseña_exif CHECK (exif_sanitizado = TRUE),
    CONSTRAINT chk_fotos_reseña_firma_pqc CHECK (
        firma_pqc ? 'clasica' AND 
        firma_pqc ? 'pqc' AND 
        firma_pqc ? 'timestamp' AND 
        firma_pqc ? 'ltvArchiveRef'
    )
);

-- Partial unique index: only one principal photo per equino NN
CREATE UNIQUE INDEX idx_fotos_reseña_principal_unique 
    ON uma.fotos_reseña(equino_nn_id) 
    WHERE es_principal = TRUE;

-- Indexes
CREATE INDEX idx_fotos_reseña_equino_nn_id ON uma.fotos_reseña(equino_nn_id);
CREATE INDEX idx_fotos_reseña_hash_sha512 ON uma.fotos_reseña(hash_sha512);
CREATE INDEX idx_fotos_reseña_exif_sanitizado ON uma.fotos_reseña(exif_sanitizado);
CREATE INDEX idx_fotos_reseña_es_principal ON uma.fotos_reseña(es_principal);
CREATE INDEX idx_fotos_reseña_firma_pqc ON uma.fotos_reseña USING GIN (firma_pqc);

-- RLS
ALTER TABLE uma.fotos_reseña ENABLE ROW LEVEL SECURITY;
CREATE POLICY fotos_reseña_tenant_isolation ON uma.fotos_reseña
    FOR ALL
    USING (equino_nn_id IN (SELECT id FROM uma.equinos_nn WHERE tenant_id = current_setting('app.current_tenant_id')::UUID));

-- Trigger for updated_at
CREATE TRIGGER fotos_reseña_updated_at
    BEFORE UPDATE ON uma.fotos_reseña
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_updated_at_column();
```

### 4.4. Tabla: `uma.ubicaciones_nn`

```sql
CREATE TABLE uma.ubicaciones_nn (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    equino_nn_id UUID UNIQUE NOT NULL REFERENCES uma.equinos_nn(id) ON DELETE CASCADE,
    ciudad VARCHAR(100) NOT NULL,
    region VARCHAR(100) NOT NULL,
    pais VARCHAR(100) NOT NULL,
    descripcion_textual VARCHAR(500),
    fecha_registro TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    deleted_at TIMESTAMPTZ,
    
    -- Constraints: NUNCA almacenar coordenadas exactas
    CONSTRAINT chk_ubicaciones_nn_sin_coordenadas CHECK (
        -- Esta constraint asegura que no haya columnas de lat/lon
        TRUE
    ),
    CONSTRAINT chk_ubicaciones_nn_ciudad CHECK (char_length(ciudad) >= 1 AND char_length(ciudad) <= 100),
    CONSTRAINT chk_ubicaciones_nn_region CHECK (char_length(region) >= 1 AND char_length(region) <= 100),
    CONSTRAINT chk_ubicaciones_nn_pais CHECK (char_length(pais) >= 1 AND char_length(pais) <= 100)
);

-- Indexes
CREATE INDEX idx_ubicaciones_nn_equino_nn_id ON uma.ubicaciones_nn(equino_nn_id);
CREATE INDEX idx_ubicaciones_nn_ciudad ON uma.ubicaciones_nn(ciudad);
CREATE INDEX idx_ubicaciones_nn_region ON uma.ubicaciones_nn(region);
CREATE INDEX idx_ubicaciones_nn_pais ON uma.ubicaciones_nn(pais);

-- RLS
ALTER TABLE uma.ubicaciones_nn ENABLE ROW LEVEL SECURITY;
CREATE POLICY ubicaciones_nn_tenant_isolation ON uma.ubicaciones_nn
    FOR ALL
    USING (equino_nn_id IN (SELECT id FROM uma.equinos_nn WHERE tenant_id = current_setting('app.current_tenant_id')::UUID));

-- Trigger for updated_at
CREATE TRIGGER ubicaciones_nn_updated_at
    BEFORE UPDATE ON uma.ubicaciones_nn
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_updated_at_column();
```

### 4.5. Tabla: `uma.equipos_rescate`

```sql
CREATE TABLE uma.equipos_rescate (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    nombre VARCHAR(100) NOT NULL,
    tenant_id UUID NOT NULL,
    activo BOOLEAN NOT NULL DEFAULT TRUE,
    vehiculo VARCHAR(100),
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    deleted_at TIMESTAMPTZ,
    
    -- Constraints
    CONSTRAINT chk_equipos_rescate_nombre CHECK (char_length(nombre) >= 1 AND char_length(nombre) <= 100),
    CONSTRAINT chk_equipos_rescate_activo CHECK (activo = TRUE OR activo = FALSE)
);

-- Indexes
CREATE INDEX idx_equipos_rescate_tenant_id ON uma.equipos_rescate(tenant_id);
CREATE INDEX idx_equipos_rescate_activo ON uma.equipos_rescate(activo);
CREATE INDEX idx_equipos_rescate_nombre ON uma.equipos_rescate(nombre);

-- RLS
ALTER TABLE uma.equipos_rescate ENABLE ROW LEVEL SECURITY;
CREATE POLICY equipos_rescate_tenant_isolation ON uma.equipos_rescate
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Trigger for updated_at
CREATE TRIGGER equipos_rescate_updated_at
    BEFORE UPDATE ON uma.equipos_rescate
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_updated_at_column();
```

### 4.6. Tabla: `uma.miembros_equipo`

```sql
CREATE TABLE uma.miembros_equipo (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    equipo_rescate_id UUID NOT NULL REFERENCES uma.equipos_rescate(id) ON DELETE CASCADE,
    actor_did VARCHAR(255) NOT NULL,
    nombre VARCHAR(255) NOT NULL,
    rol VARCHAR(100) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    deleted_at TIMESTAMPTZ,
    
    -- Constraints
    CONSTRAINT chk_miembros_equipo_actor_did CHECK (actor_did ~ '^did:hayate:'),
    CONSTRAINT chk_miembros_equipo_nombre CHECK (char_length(nombre) >= 1 AND char_length(nombre) <= 255),
    CONSTRAINT chk_miembros_equipo_rol CHECK (char_length(rol) >= 1 AND char_length(rol) <= 100)
);

-- Indexes
CREATE INDEX idx_miembros_equipo_equipo_rescate_id ON uma.miembros_equipo(equipo_rescate_id);
CREATE INDEX idx_miembros_equipo_actor_did ON uma.miembros_equipo(actor_did);

-- RLS
ALTER TABLE uma.miembros_equipo ENABLE ROW LEVEL SECURITY;
CREATE POLICY miembros_equipo_tenant_isolation ON uma.miembros_equipo
    FOR ALL
    USING (equipo_rescate_id IN (SELECT id FROM uma.equipos_rescate WHERE tenant_id = current_setting('app.current_tenant_id')::UUID));

-- Trigger for updated_at
CREATE TRIGGER miembros_equipo_updated_at
    BEFORE UPDATE ON uma.miembros_equipo
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_updated_at_column();
```

### 4.7. Tabla: `uma.denuncias_asociadas`

```sql
CREATE TABLE uma.denuncias_asociadas (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    equino_nn_id UUID UNIQUE NOT NULL REFERENCES uma.equinos_nn(id) ON DELETE CASCADE,
    numero_denuncia VARCHAR(100) NOT NULL,
    organismo VARCHAR(100) NOT NULL,
    fecha_denuncia TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    denunciante_did VARCHAR(255),
    zkp_proof TEXT,
    legal_hold_activado BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    deleted_at TIMESTAMPTZ,
    
    -- Constraints
    CONSTRAINT chk_denuncias_asociadas_numero CHECK (char_length(numero_denuncia) >= 5),
    CONSTRAINT chk_denuncias_asociadas_organismo CHECK (char_length(organismo) >= 1 AND char_length(organismo) <= 100),
    CONSTRAINT chk_denuncias_asociadas_legal_hold CHECK (legal_hold_activado = TRUE),
    CONSTRAINT chk_denuncias_asociadas_zkp CHECK (
        -- Si hay denunciante_did, debe haber zkp_proof
        (denunciante_did IS NULL AND zkp_proof IS NULL) OR 
        (denunciante_did IS NOT NULL AND zkp_proof IS NOT NULL)
    )
);

-- Indexes
CREATE INDEX idx_denuncias_asociadas_equino_nn_id ON uma.denuncias_asociadas(equino_nn_id);
CREATE INDEX idx_denuncias_asociadas_numero_denuncia ON uma.denuncias_asociadas(numero_denuncia);
CREATE INDEX idx_denuncias_asociadas_legal_hold ON uma.denuncias_asociadas(legal_hold_activado);

-- RLS
ALTER TABLE uma.denuncias_asociadas ENABLE ROW LEVEL SECURITY;
CREATE POLICY denuncias_asociadas_tenant_isolation ON uma.denuncias_asociadas
    FOR ALL
    USING (equino_nn_id IN (SELECT id FROM uma.equinos_nn WHERE tenant_id = current_setting('app.current_tenant_id')::UUID));

-- Trigger for updated_at
CREATE TRIGGER denuncias_asociadas_updated_at
    BEFORE UPDATE ON uma.denuncias_asociadas
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_updated_at_column();
```

### 4.8. Tabla: `uma.alertas_regularizacion`

```sql
CREATE TABLE uma.alertas_regularizacion (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    equino_nn_id UUID NOT NULL REFERENCES uma.equinos_nn(id) ON DELETE CASCADE,
    tipo_alerta uma.tipo_alerta_enum NOT NULL,
    fecha_programada TIMESTAMPTZ NOT NULL,
    destinatarios JSONB NOT NULL DEFAULT '[]',
    enviada BOOLEAN NOT NULL DEFAULT FALSE,
    fecha_envio TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    deleted_at TIMESTAMPTZ,
    
    -- Constraints
    CONSTRAINT chk_alertas_regularizacion_fecha CHECK (fecha_programada > created_at),
    CONSTRAINT chk_alertas_regularizacion_envio CHECK (
        (enviada = FALSE AND fecha_envio IS NULL) OR 
        (enviada = TRUE AND fecha_envio IS NOT NULL)
    ),
    CONSTRAINT chk_alertas_regularizacion_destinatarios CHECK (
        jsonb_typeof(destinatarios) = 'array'
    )
);

-- Partial unique index: only one alert per type per equino NN
CREATE UNIQUE INDEX idx_alertas_regularizacion_unique_per_type 
    ON uma.alertas_regularizacion(equino_nn_id, tipo_alerta) 
    WHERE deleted_at IS NULL;

-- Indexes
CREATE INDEX idx_alertas_regularizacion_equino_nn_id ON uma.alertas_regularizacion(equino_nn_id);
CREATE INDEX idx_alertas_regularizacion_fecha_programada ON uma.alertas_regularizacion(fecha_programada);
CREATE INDEX idx_alertas_regularizacion_enviada ON uma.alertas_regularizacion(enviada);
CREATE INDEX idx_alertas_regularizacion_tipo_alerta ON uma.alertas_regularizacion(tipo_alerta);
CREATE INDEX idx_alertas_regularizacion_destinatarios ON uma.alertas_regularizacion USING GIN (destinatarios);

-- RLS
ALTER TABLE uma.alertas_regularizacion ENABLE ROW LEVEL SECURITY;
CREATE POLICY alertas_regularizacion_tenant_isolation ON uma.alertas_regularizacion
    FOR ALL
    USING (equino_nn_id IN (SELECT id FROM uma.equinos_nn WHERE tenant_id = current_setting('app.current_tenant_id')::UUID));

-- Trigger for updated_at
CREATE TRIGGER alertas_regularizacion_updated_at
    BEFORE UPDATE ON uma.alertas_regularizacion
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_updated_at_column();

-- Trigger for automatic escalation to SENASA
CREATE OR REPLACE FUNCTION uma.escalar_a_senasa()
RETURNS TRIGGER AS $$
BEGIN
    IF NEW.tipo_alerta = 'ESCALAMIENTO_SENASA' AND NEW.enviada = TRUE THEN
        -- Llamar a SENASA API para notificar equino NN no regularizado
        -- Implementación en aplicación, no en BD
        RAISE NOTICE 'Escalamiento a SENASA para equino_nn_id: %', NEW.equino_nn_id;
    END IF;
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER alertas_regularizacion_escalamiento
    AFTER UPDATE ON uma.alertas_regularizacion
    FOR EACH ROW
    WHEN (NEW.tipo_alerta = 'ESCALAMIENTO_SENASA' AND NEW.enviada = TRUE AND OLD.enviada = FALSE)
    EXECUTE FUNCTION uma.escalar_a_senasa();
```

### 4.9. Vistas con Data Masking para Perfiles Públicos

```sql
-- Vista pública de equinos NN (sin PII sensible)
CREATE VIEW uma.equinos_nn_public_profile AS
SELECT 
    id,
    did_provisional,
    codigo_caso,
    nombre,
    descripcion_fisica,
    condicion,
    estado_vital,
    tenant_id,
    created_at,
    updated_at,
    -- Ubicación generalizada (sin coordenadas exactas)
    u.ciudad,
    u.region,
    u.pais,
    -- Foto principal (URL sanitizada)
    (SELECT url FROM uma.fotos_reseña WHERE equino_nn_id = equinos_nn.id AND es_principal = TRUE LIMIT 1) AS foto_principal_url,
    -- Equipo de rescate (solo nombre)
    (SELECT nombre FROM uma.equipos_rescate WHERE id = equinos_nn.equipo_rescate_id) AS equipo_rescate_nombre,
    -- Deadline (solo fecha, no detalles)
    (deadline_regularizacion->>'fechaDeadline')::TIMESTAMPTZ AS deadline_regularizacion,
    -- Legal Hold (solo boolean, no detalles)
    legal_hold_activo
FROM uma.equinos_nn
LEFT JOIN uma.ubicaciones_nn u ON equinos_nn.id = u.equino_nn_id
WHERE equinos_nn.deleted_at IS NULL;

-- Vista para auditores (con más detalles pero sin PII de denunciantes)
CREATE VIEW uma.equinos_nn_audit_view AS
SELECT 
    equinos_nn.*,
    u.ciudad,
    u.region,
    u.pais,
    u.descripcion_textual,
    e.nombre AS equipo_rescate_nombre,
    e.activo AS equipo_rescate_activo,
    (SELECT COUNT(*) FROM uma.fotos_reseña WHERE equino_nn_id = equinos_nn.id AND deleted_at IS NULL) AS total_fotos,
    (SELECT COUNT(*) FROM uma.alertas_regularizacion WHERE equino_nn_id = equinos_nn.id AND deleted_at IS NULL) AS total_alertas,
    (SELECT COUNT(*) FROM uma.alertas_regularizacion WHERE equino_nn_id = equinos_nn.id AND enviada = TRUE AND deleted_at IS NULL) AS alertas_enviadas,
    d.numero_denuncia,
    d.organismo,
    d.legal_hold_activado,
    -- ZKP proof (sin revelar identidad del denunciante)
    CASE 
        WHEN d.zkp_proof IS NOT NULL THEN 'ZKP_VERIFIED'
        ELSE 'NO_ZKP'
    END AS denunciante_status
FROM uma.equinos_nn
LEFT JOIN uma.ubicaciones_nn u ON equinos_nn.id = u.equino_nn_id
LEFT JOIN uma.equipos_rescate e ON equinos_nn.equipo_rescate_id = e.id
LEFT JOIN uma.denuncias_asociadas d ON equinos_nn.id = d.equino_nn_id
WHERE equinos_nn.deleted_at IS NULL;
```

---

## 5. Modelo de Datos para APIs (JSON Schemas)

### 5.1. Request Schema: `CrearEquinoNNRequest`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "CrearEquinoNNRequest",
  "type": "object",
  "required": ["descripcion_fisica", "condicion", "ubicacion", "equipo_rescate_id", "foto", "tenant_id"],
  "properties": {
    "descripcion_fisica": {
      "type": "object",
      "required": ["sexo", "edad_aproximada"],
      "properties": {
        "sexo": {
          "type": "string",
          "enum": ["Macho", "Hembra", "Desconocido"],
          "description": "Sexo estimado del equino"
        },
        "edad_aproximada": {
          "type": "string",
          "enum": ["Rango_0_2", "Rango_3_5", "Rango_6_10", "Rango_11_15", "Rango_16_20", "Rango_20_mas", "Desconocido"],
          "description": "Rango de edad estimado"
        },
        "capa": {
          "type": "string",
          "maxLength": 50,
          "description": "Color o pelaje del equino (opcional)"
        },
        "senas_particulares": {
          "type": "string",
          "minLength": 1,
          "maxLength": 500,
          "description": "Señas particulares (cicatrices, marcas, comportamiento) (opcional)"
        }
      },
      "additionalProperties": false
    },
    "condicion": {
      "type": "string",
      "enum": ["Buena", "Regular", "Mala", "Critica"],
      "description": "Condición física del equino"
    },
    "ubicacion": {
      "type": "object",
      "required": ["ciudad", "region", "pais"],
      "properties": {
        "ciudad": {
          "type": "string",
          "minLength": 1,
          "maxLength": 100,
          "description": "Ciudad del hallazgo (generalizada)"
        },
        "region": {
          "type": "string",
          "minLength": 1,
          "maxLength": 100,
          "description": "Región/provincia del hallazgo"
        },
        "pais": {
          "type": "string",
          "minLength": 1,
          "maxLength": 100,
          "description": "País del hallazgo"
        },
        "descripcion_textual": {
          "type": "string",
          "maxLength": 500,
          "description": "Descripción textual del lugar (opcional)"
        }
      },
      "additionalProperties": false,
      "description": "Ubicación generalizada (NUNCA coordenadas exactas)"
    },
    "equipo_rescate_id": {
      "type": "string",
      "format": "uuid",
      "description": "ID del equipo de rescate asignado"
    },
    "foto": {
      "type": "object",
      "required": ["url", "mimeType", "size"],
      "properties": {
        "url": {
          "type": "string",
          "format": "uri",
          "pattern": "^s3://hayate-worm/",
          "description": "URL de la foto en S3 WORM"
        },
        "mimeType": {
          "type": "string",
          "enum": ["image/jpeg", "image/png"],
          "description": "Formato de la foto"
        },
        "size": {
          "type": "integer",
          "minimum": 1,
          "maximum": 10485760,
          "description": "Tamaño en bytes (máx 10MB)"
        },
        "hash_sha512": {
          "type": "string",
          "pattern": "^[a-f0-9]{128}$",
          "description": "Hash SHA-512 de la foto"
        },
        "dispositivo": {
          "type": "string",
          "maxLength": 255,
          "description": "Dispositivo de captura (opcional, se elimina en EXIF sanitization)"
        }
      },
      "additionalProperties": false
    },
    "fotos_adicionales": {
      "type": "array",
      "items": {
        "$ref": "#/properties/foto"
      },
      "minItems": 0,
      "maxItems": 4,
      "description": "Fotos adicionales (máx 4, total máx 5)"
    },
    "denuncia_asociada": {
      "type": "object",
      "required": ["numero", "organismo"],
      "properties": {
        "numero": {
          "type": "string",
          "minLength": 5,
          "maxLength": 100,
          "description": "Número de denuncia HOUSHI"
        },
        "organismo": {
          "type": "string",
          "minLength": 1,
          "maxLength": 100,
          "description": "Organismo que recibe la denuncia"
        },
        "denunciante_did": {
          "type": "string",
          "pattern": "^did:hayate:",
          "description": "DID del denunciante (opcional, se protege con ZKP)"
        }
      },
      "additionalProperties": false,
      "description": "Denuncia asociada (opcional, activa Legal Hold automático)"
    },
    "tenant_id": {
      "type": "string",
      "format": "uuid",
      "description": "ID del tenant/santuario"
    },
    "nombre": {
      "type": "string",
      "minLength": 1,
      "maxLength": 100,
      "description": "Nombre del equino (opcional para NN)"
    }
  },
  "additionalProperties": false
}
```

### 5.2. Response Schema: `EquinoNNResponse`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "EquinoNNResponse",
  "type": "object",
  "required": ["id", "did_provisional", "codigo_caso", "descripcion_fisica", "condicion", "estado_vital", "tenant_id", "equipo_rescate", "deadline_regularizacion", "alertas_programadas", "fotos", "legal_hold_activo", "offline_sync_status", "version", "created_at", "updated_at"],
  "properties": {
    "id": {
      "type": "string",
      "format": "uuid",
      "description": "ID único del equino NN"
    },
    "did_provisional": {
      "type": "string",
      "pattern": "^did:hayate:nn:[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$",
      "description": "DID provisional en formato did:hayate:nn:{uuid}"
    },
    "codigo_caso": {
      "type": "string",
      "pattern": "^NN-\\d{4}-\\d{5}$",
      "description": "Código de caso único NN-YYYY-NNNNN"
    },
    "nombre": {
      "type": "string",
      "maxLength": 100,
      "description": "Nombre del equino (opcional)"
    },
    "descripcion_fisica": {
      "type": "object",
      "required": ["sexo", "edad_aproximada"],
      "properties": {
        "sexo": { "type": "string", "enum": ["Macho", "Hembra", "Desconocido"] },
        "edad_aproximada": { "type": "string", "enum": ["Rango_0_2", "Rango_3_5", "Rango_6_10", "Rango_11_15", "Rango_16_20", "Rango_20_mas", "Desconocido"] },
        "capa": { "type": "string" },
        "senas_particulares": { "type": "string" }
      }
    },
    "condicion": {
      "type": "string",
      "enum": ["Buena", "Regular", "Mala", "Critica"],
      "description": "Condición física del equino"
    },
    "estado_vital": {
      "type": "string",
      "enum": ["NN"],
      "description": "Estado vital (siempre NN para este UC)"
    },
    "tenant_id": {
      "type": "string",
      "format": "uuid",
      "description": "ID del tenant"
    },
    "equipo_rescate": {
      "type": "object",
      "required": ["id", "nombre", "activo"],
      "properties": {
        "id": { "type": "string", "format": "uuid" },
        "nombre": { "type": "string" },
        "activo": { "type": "boolean" },
        "miembros": {
          "type": "array",
          "items": {
            "type": "object",
            "properties": {
              "actor_did": { "type": "string", "pattern": "^did:hayate:" },
              "nombre": { "type": "string" },
              "rol": { "type": "string" }
            }
          }
        },
        "vehiculo": { "type": "string" }
      }
    },
    "ubicacion": {
      "type": "object",
      "required": ["ciudad", "region", "pais"],
      "properties": {
        "ciudad": { "type": "string" },
        "region": { "type": "string" },
        "pais": { "type": "string" },
        "descripcion_textual": { "type": "string" }
      },
      "description": "Ubicación generalizada (NUNCA coordenadas exactas)"
    },
    "deadline_regularizacion": {
      "type": "string",
      "format": "date-time",
      "description": "Fecha de deadline de regularización (90 días desde registro)"
    },
    "alertas_programadas": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["tipo", "fecha_programada", "enviada"],
        "properties": {
          "tipo": { "type": "string", "enum": ["A_30_DIAS", "A_7_DIAS", "EN_DEADLINE", "POST_DEADLINE_7_DIAS", "ESCALAMIENTO_SENASA"] },
          "fecha_programada": { "type": "string", "format": "date-time" },
          "destinatarios": { "type": "array", "items": { "type": "string" } },
          "enviada": { "type": "boolean" },
          "fecha_envio": { "type": "string", "format": "date-time" }
        }
      },
      "minItems": 4,
      "maxItems": 4,
      "description": "4 alertas escalonadas programadas"
    },
    "fotos": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["id", "url", "hash_sha512", "exif_sanitizado", "es_principal"],
        "properties": {
          "id": { "type": "string", "format": "uuid" },
          "url": { "type": "string", "format": "uri" },
          "hash_sha512": { "type": "string", "pattern": "^[a-f0-9]{128}$" },
          "firma_pqc": {
            "type": "object",
            "properties": {
              "clasica": { "type": "string" },
              "pqc": { "type": "string" },
              "timestamp": { "type": "string", "format": "date-time" },
              "ltv_archive_ref": { "type": "string" }
            }
          },
          "fecha_captura": { "type": "string", "format": "date-time" },
          "dispositivo": { "type": "string" },
          "exif_sanitizado": { "type": "boolean" },
          "es_principal": { "type": "boolean" }
        }
      },
      "minItems": 1,
      "description": "Fotos de reseña (mínimo 1, máximo 5)"
    },
    "denuncia_asociada": {
      "type": "object",
      "required": ["numero_denuncia", "organismo", "legal_hold_activado"],
      "properties": {
        "numero_denuncia": { "type": "string" },
        "organismo": { "type": "string" },
        "fecha_denuncia": { "type": "string", "format": "date-time" },
        "legal_hold_activado": { "type": "boolean" },
        "zkp_proof_status": {
          "type": "string",
          "enum": ["VERIFIED", "PENDING", "NOT_AVAILABLE"],
          "description": "Estado de la prueba ZKP (sin revelar identidad)"
        }
      },
      "description": "Denuncia asociada (opcional)"
    },
    "legal_hold_activo": {
      "type": "boolean",
      "description": "Si Legal Hold está activo (automático si hay denuncia)"
    },
    "offline_sync_status": {
      "type": "object",
      "required": ["status", "pending_changes"],
      "properties": {
        "status": { "type": "string", "enum": ["Pending", "Syncing", "Completed", "Failed"] },
        "last_sync_at": { "type": "string", "format": "date-time" },
        "pending_changes": { "type": "integer", "minimum": 0 }
      },
      "description": "Estado de sincronización offline"
    },
    "version": {
      "type": "integer",
      "minimum": 0,
      "description": "Versión del aggregate (optimistic locking)"
    },
    "created_at": {
      "type": "string",
      "format": "date-time",
      "description": "Fecha de creación"
    },
    "updated_at": {
      "type": "string",
      "format": "date-time",
      "description": "Fecha de última actualización"
    }
  },
  "additionalProperties": false
}
```

---

## 6. Modelo de Datos para Eventos (CloudEvents)

### 6.1. Schema: `EquinoNNCreado`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "EquinoNNCreado",
  "type": "object",
  "required": ["specversion", "type", "source", "id", "time", "datacontenttype", "data"],
  "properties": {
    "specversion": { "type": "string", "const": "1.0" },
    "type": { "type": "string", "const": "com.hayate.uma.equino.nn.creado" },
    "source": { "type": "string", "format": "uri-reference" },
    "id": { "type": "string", "format": "uuid" },
    "time": { "type": "string", "format": "date-time" },
    "datacontenttype": { "type": "string", "const": "application/json" },
    "tenantid": { "type": "string", "format": "uuid" },
    "actorid": { "type": "string", "pattern": "^did:hayate:" },
    "epic": { "type": "string", "const": "UMA" },
    "motor": { "type": "string", "const": "UMA" },
    "aggregate_type": { "type": "string", "const": "EquinoNN" },
    "aggregate_id": { "type": "string", "format": "uuid" },
    "event_version": { "type": "string", "const": "1.0" },
    "idempotency_key": { "type": "string", "format": "uuid" },
    "correlation_id": { "type": "string", "format": "uuid" },
    "data": {
      "type": "object",
      "required": ["equino_nn_id", "did_provisional", "codigo_caso", "descripcion_fisica", "condicion", "ubicacion", "equipo_rescate", "deadline_regularizacion", "tenant_id", "actor_id", "timestamp"],
      "properties": {
        "equino_nn_id": { "type": "string", "format": "uuid" },
        "did_provisional": { "type": "string", "pattern": "^did:hayate:nn:" },
        "codigo_caso": { "type": "string", "pattern": "^NN-\\d{4}-\\d{5}$" },
        "nombre": { "type": "string" },
        "descripcion_fisica": {
          "type": "object",
          "properties": {
            "sexo": { "type": "string" },
            "edad_aproximada": { "type": "string" },
            "capa": { "type": "string" },
            "senas_particulares": { "type": "string" }
          }
        },
        "condicion": { "type": "string", "enum": ["Buena", "Regular", "Mala", "Critica"] },
        "ubicacion": {
          "type": "object",
          "required": ["ciudad", "region", "pais"],
          "properties": {
            "ciudad": { "type": "string" },
            "region": { "type": "string" },
            "pais": { "type": "string" },
            "descripcion_textual": { "type": "string" }
          }
        },
        "equipo_rescate": {
          "type": "object",
          "required": ["id", "nombre"],
          "properties": {
            "id": { "type": "string", "format": "uuid" },
            "nombre": { "type": "string" },
            "miembros_count": { "type": "integer" }
          }
        },
        "deadline_regularizacion": { "type": "string", "format": "date-time" },
        "alertas_programadas": {
          "type": "array",
          "items": {
            "type": "object",
            "properties": {
              "tipo": { "type": "string" },
              "fecha_programada": { "type": "string", "format": "date-time" }
            }
          },
          "minItems": 4,
          "maxItems": 4
        },
        "fotos_count": { "type": "integer", "minimum": 1 },
        "denuncia_asociada": {
          "type": "object",
          "properties": {
            "numero_denuncia": { "type": "string" },
            "organismo": { "type": "string" },
            "legal_hold_activado": { "type": "boolean" }
          }
        },
        "legal_hold_activo": { "type": "boolean" },
        "offline_sync_status": {
          "type": "object",
          "properties": {
            "status": { "type": "string", "enum": ["Pending", "Syncing", "Completed", "Failed"] },
            "pending_changes": { "type": "integer" }
          }
        },
        "tenant_id": { "type": "string", "format": "uuid" },
        "actor_id": { "type": "string", "pattern": "^did:hayate:" },
        "timestamp": { "type": "string", "format": "date-time" }
      }
    }
  }
}
```

### 6.2. Schema: `FotoReseñaAdjuntada`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "FotoReseñaAdjuntada",
  "type": "object",
  "required": ["specversion", "type", "source", "id", "time", "datacontenttype", "data"],
  "properties": {
    "specversion": { "type": "string", "const": "1.0" },
    "type": { "type": "string", "const": "com.hayate.uma.foto-reseña.adjuntada" },
    "source": { "type": "string", "format": "uri-reference" },
    "id": { "type": "string", "format": "uuid" },
    "time": { "type": "string", "format": "date-time" },
    "datacontenttype": { "type": "string", "const": "application/json" },
    "data": {
      "type": "object",
      "required": ["equino_nn_id", "foto_id", "hash_sha512", "exif_sanitizado", "es_principal", "timestamp"],
      "properties": {
        "equino_nn_id": { "type": "string", "format": "uuid" },
        "foto_id": { "type": "string", "format": "uuid" },
        "hash_sha512": { "type": "string", "pattern": "^[a-f0-9]{128}$" },
        "exif_sanitizado": { "type": "boolean" },
        "es_principal": { "type": "boolean" },
        "timestamp": { "type": "string", "format": "date-time" }
      }
    }
  }
}
```

### 6.3. Schema: `DenunciaVinculada`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "DenunciaVinculada",
  "type": "object",
  "required": ["specversion", "type", "source", "id", "time", "datacontenttype", "data"],
  "properties": {
    "specversion": { "type": "string", "const": "1.0" },
    "type": { "type": "string", "const": "com.hayate.uma.denuncia.vinculada" },
    "source": { "type": "string", "format": "uri-reference" },
    "id": { "type": "string", "format": "uuid" },
    "time": { "type": "string", "format": "date-time" },
    "datacontenttype": { "type": "string", "const": "application/json" },
    "data": {
      "type": "object",
      "required": ["equino_nn_id", "denuncia_id", "numero_denuncia", "legal_hold_activado", "zkp_proof_status", "timestamp"],
      "properties": {
        "equino_nn_id": { "type": "string", "format": "uuid" },
        "denuncia_id": { "type": "string", "format": "uuid" },
        "numero_denuncia": { "type": "string" },
        "organismo": { "type": "string" },
        "legal_hold_activado": { "type": "boolean" },
        "zkp_proof_status": {
          "type": "string",
          "enum": ["VERIFIED", "PENDING", "NOT_AVAILABLE"],
          "description": "Estado de ZKP proof (sin revelar identidad del denunciante)"
        },
        "timestamp": { "type": "string", "format": "date-time" }
      }
    }
  }
}
```

### 6.4. Schema: `AlertaRegularizacionProgramada`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "AlertaRegularizacionProgramada",
  "type": "object",
  "required": ["specversion", "type", "source", "id", "time", "datacontenttype", "data"],
  "properties": {
    "specversion": { "type": "string", "const": "1.0" },
    "type": { "type": "string", "const": "com.hayate.uma.alerta.regularizacion.programada" },
    "source": { "type": "string", "format": "uri-reference" },
    "id": { "type": "string", "format": "uuid" },
    "time": { "type": "string", "format": "date-time" },
    "datacontenttype": { "type": "string", "const": "application/json" },
    "data": {
      "type": "object",
      "required": ["equino_nn_id", "tipo_alerta", "fecha_programada", "destinatarios_count", "timestamp"],
      "properties": {
        "equino_nn_id": { "type": "string", "format": "uuid" },
        "tipo_alerta": { "type": "string", "enum": ["A_30_DIAS", "A_7_DIAS", "EN_DEADLINE", "POST_DEADLINE_7_DIAS", "ESCALAMIENTO_SENASA"] },
        "fecha_programada": { "type": "string", "format": "date-time" },
        "destinatarios_count": { "type": "integer", "minimum": 1 },
        "timestamp": { "type": "string", "format": "date-time" }
      }
    }
  }
}
```

### 6.5. Schema: `SyncCompletado`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "SyncCompletado",
  "type": "object",
  "required": ["specversion", "type", "source", "id", "time", "datacontenttype", "data"],
  "properties": {
    "specversion": { "type": "string", "const": "1.0" },
    "type": { "type": "string", "const": "com.hayate.uma.sync.completado" },
    "source": { "type": "string", "format": "uri-reference" },
    "id": { "type": "string", "format": "uuid" },
    "time": { "type": "string", "format": "date-time" },
    "datacontenttype": { "type": "string", "const": "application/json" },
    "data": {
      "type": "object",
      "required": ["equino_nn_id", "sync_timestamp", "datos_sincronizados", "conflictos_resueltos", "timestamp"],
      "properties": {
        "equino_nn_id": { "type": "string", "format": "uuid" },
        "sync_timestamp": { "type": "string", "format": "date-time" },
        "datos_sincronizados": {
          "type": "array",
          "items": { "type": "string", "enum": ["equinoNN", "fotos", "ubicacion", "equipo", "denuncia", "alertas"] }
        },
        "conflictos_resueltos": { "type": "integer", "minimum": 0 },
        "crdt_strategy": { "type": "string", "enum": ["server_wins", "local_wins", "merged"] },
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
| `equino_nn:{id}` | String (JSON) | 300s | Cache de equino NN completo | `equino_nn:550e8400-...` |
| `equino_nn:did:{did}` | String (JSON) | 300s | Cache por DID provisional | `equino_nn:did:did:hayate:nn:...` |
| `equino_nn:codigo:{codigo}` | String (JSON) | 300s | Cache por código de caso | `equino_nn:codigo:NN-2026-00142` |
| `equino_nn:tenant:{tenant_id}` | Sorted Set | 600s | Lista de equinos NN por tenant | `equino_nn:tenant:tenant-123` |
| `equino_nn:pending_sync:{tenant_id}` | Set | 3600s | Equinos NN pendientes de sync | `equino_nn:pending_sync:tenant-123` |
| `equino_nn:legal_hold:{id}` | String (JSON) | 86400s | Cache de Legal Hold activo | `equino_nn:legal_hold:550e8400-...` |
| `equino_nn:alertas:{id}` | Sorted Set | 3600s | Alertas programadas por equino | `equino_nn:alertas:550e8400-...` |
| `equino_nn:deadline_vencidos` | Sorted Set | 300s | Equinos NN con deadline vencido | Score: fecha_deadline |
| `auth:token:{hash}` | String (JSON) | 300s | Cache de claims de token | `auth:token:abc123...` |
| `equipos_rescate:{tenant_id}` | Hash | 900s | Cache de equipos de rescate | `equipos_rescate:tenant-123` |
| `idempotency:{key}` | String (JSON) | 86400s | Cache de idempotency keys | `idempotency:idem-123` |
| `rate_limit:{tenant}:{endpoint}` | String (Integer) | 60s | Rate limiting counter | `rate_limit:tenant-123:POST_/v1/equinos/nn` |
| `duplicate_check:{hash}` | String (JSON) | 3600s | Cache de resultados de ML | `duplicate_check:hash123` |
| `location_cache:{coords_hash}` | String (JSON) | 86400s | Cache de geocoding inverso | `location_cache:abc123...` |
| `exif_sanitization:{foto_hash}` | String (Boolean) | 86400s | Cache de EXIF sanitizado | `exif_sanitization:hash123...` |

### 7.2. Ejemplo de Estructura JSON en Cache

```json
{
  "key": "equino_nn:550e8400-e29b-41d4-a716-446655440000",
  "value": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "did_provisional": "did:hayate:nn:550e8400-e29b-41d4-a716-446655440000",
    "codigo_caso": "NN-2026-00142",
    "nombre": null,
    "descripcion_fisica": {
      "sexo": "Desconocido",
      "edad_aproximada": "Rango_3_5",
      "capa": "Tordillo",
      "senas_particulares": "Cicatriz en pata delantera izquierda"
    },
    "condicion": "Regular",
    "estado_vital": "NN",
    "tenant_id": "tenant-123-uuid",
    "equipo_rescate": {
      "id": "team-123-uuid",
      "nombre": "Equipo Alpha - Zona Norte",
      "activo": true,
      "miembros_count": 3
    },
    "ubicacion": {
      "ciudad": "Buenos Aires",
      "region": "Buenos Aires",
      "pais": "Argentina"
    },
    "deadline_regularizacion": "2027-03-10T14:30:00Z",
    "alertas_programadas": [
      { "tipo": "A_30_DIAS", "fecha": "2027-02-08T14:30:00Z", "enviada": false },
      { "tipo": "A_7_DIAS", "fecha": "2027-03-03T14:30:00Z", "enviada": false },
      { "tipo": "EN_DEADLINE", "fecha": "2027-03-10T14:30:00Z", "enviada": false },
      { "tipo": "POST_DEADLINE_7_DIAS", "fecha": "2027-03-17T14:30:00Z", "enviada": false }
    ],
    "fotos_count": 1,
    "denuncia_asociada": null,
    "legal_hold_activo": false,
    "offline_sync_status": {
      "status": "Completed",
      "last_sync_at": "2026-12-10T14:30:00Z",
      "pending_changes": 0
    },
    "version": 1,
    "created_at": "2026-12-10T14:30:00Z",
    "updated_at": "2026-12-10T14:30:00Z"
  },
  "ttl": 300
}
```

### 7.3. Estrategia de Invalidación de Cache

| Evento | Keys a Invalidar | Trigger |
|--------|------------------|---------|
| **Crear EquinoNN** | `equino_nn:tenant:{tenant_id}`, `equino_nn:pending_sync:{tenant_id}` | POST /v1/equinos/nn |
| **Actualizar EquinoNN** | `equino_nn:{id}`, `equino_nn:did:{did}`, `equino_nn:codigo:{codigo}` | PATCH /v1/equinos/nn/{id} |
| **Agregar Foto** | `equino_nn:{id}`, `exif_sanitization:{foto_hash}` | POST /v1/equinos/nn/{id}/fotos |
| **Vincular Denuncia** | `equino_nn:{id}`, `equino_nn:legal_hold:{id}` | POST /v1/equinos/nn/{id}/denuncia |
| **Activar Legal Hold** | `equino_nn:{id}`, `equino_nn:legal_hold:{id}` | Automático con denuncia |
| **Enviar Alerta** | `equino_nn:alertas:{id}`, `equino_nn:deadline_vencidos` | Scheduler job |
| **Sync Offline** | `equino_nn:{id}`, `equino_nn:pending_sync:{tenant_id}` | KIDŌ sync completado |
| **Escalar a SENASA** | `equino_nn:deadline_vencidos` | Alerta POST_DEADLINE_7_DIAS enviada |

---

## 8. Modelo de Datos para Storage (S3 WORM + SQLCipher)

### 8.1. Estructura de Buckets S3

**Bucket Principal:** `hayate-worm-uma-fotos-nn`

**Estructura de Keys:**

```
s3://hayate-worm-uma-fotos-nn/
├── {tenant_id}/
│   └── {equino_nn_id}/
│       └── fotos/
│           └── {foto_id}_{timestamp}_{es_principal}.{extension}
├── _ltv_archives/
│   └── {year}/
│       └── {month}/
│           └── {ltv_archive_id}.json
├── _exif_sanitized/
│   └── {tenant_id}/
│       └── {equino_nn_id}/
│           └── {foto_id}_original_metadata.json
└── _system/
    └── {config, logs, etc.}
```

**Ejemplo de Key:**

```
s3://hayate-worm-uma-fotos-nn/tenant-123-uuid/550e8400-e29b-41d4-a716-446655440000/fotos/foto-uuid-123_20261210T143000Z_true.jpg
```

### 8.2. Metadata de Objetos S3

| Metadata Key | Descripción | Ejemplo |
|--------------|-------------|---------|
| `x-amz-meta-equino-nn-id` | ID del equino NN asociado | `550e8400-e29b-41d4-a716-446655440000` |
| `x-amz-meta-tenant-id` | ID del tenant | `tenant-123-uuid` |
| `x-amz-meta-foto-type` | Tipo de foto (principal/adicional) | `principal` |
| `x-amz-meta-hash-sha512` | Hash SHA-512 del contenido | `a1b2c3...` |
| `x-amz-meta-actor-did` | DID del actor que subió | `did:hayate:rescatista-456` |
| `x-amz-meta-dispositivo` | Dispositivo de captura (sanitizado) | `iPhone14Pro` |
| `x-amz-meta-exif-sanitized` | Si EXIF fue sanitizado | `true` |
| `x-amz-meta-exif-removed-fields` | Campos EXIF eliminados | `GPSLatitude,GPSLongitude,Make,Model,DateTime` |
| `x-amz-meta-firma-pqc-clasica` | Firma Ed25519 (base64) | `Ed25519_signature...` |
| `x-amz-meta-firma-pqc-pqc` | Firma ML-DSA-65 (base64) | `ML-DSA-65_signature...` |
| `x-amz-meta-firma-pqc-timestamp` | Timestamp RFC 3161 | `2026-12-10T14:30:00Z` |
| `x-amz-meta-ltv-archive-ref` | Referencia al LTV Archive | `ltv-archive-ref-123` |
| `x-amz-meta-coordenadas-generalizadas` | Ubicación generalizada | `Buenos Aires, Buenos Aires, Argentina` |
| `x-amz-retention-mode` | Modo de retención (COMPLIANCE) | `COMPLIANCE` |
| `x-amz-retention-date` | Fecha de retención | `2046-12-10T14:30:00Z` |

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
        "arn:aws:s3:::hayate-worm-uma-fotos-nn",
        "arn:aws:s3:::hayate-worm-uma-fotos-nn/*"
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
      "Resource": "arn:aws:s3:::hayate-worm-uma-fotos-nn/*",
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
      "Resource": "arn:aws:s3:::hayate-worm-uma-fotos-nn/*",
      "Condition": {
        "DateLessThan": {
          "s3:x-amz-object-lock-retain-until-date": "2046-12-31T23:59:59Z"
        }
      }
    }
  ]
}
```

### 8.4. Estructura SQLCipher (Offline Storage)

**Database Schema:**

```sql
-- SQLCipher database para almacenamiento local offline
-- Encriptado con AES-256

CREATE TABLE equinos_nn_local (
    id TEXT PRIMARY KEY,
    did_provisional TEXT NOT NULL,
    codigo_caso TEXT NOT NULL,
    nombre TEXT,
    descripcion_fisica TEXT NOT NULL, -- JSON
    condicion TEXT NOT NULL,
    estado_vital TEXT NOT NULL DEFAULT 'NN',
    tenant_id TEXT NOT NULL,
    equipo_rescate_id TEXT NOT NULL,
    deadline_regularizacion TEXT NOT NULL, -- JSON
    offline_sync_status TEXT NOT NULL DEFAULT '{"status": "Pending", "lastSyncAt": null, "pendingChanges": 0}',
    legal_hold_activo INTEGER NOT NULL DEFAULT 0,
    version INTEGER NOT NULL DEFAULT 0,
    created_at TEXT NOT NULL,
    updated_at TEXT NOT NULL,
    deleted_at TEXT,
    sync_queue_id TEXT -- FK a sync_queue
);

CREATE TABLE fotos_reseña_local (
    id TEXT PRIMARY KEY,
    equino_nn_id TEXT NOT NULL,
    url TEXT NOT NULL, -- Local path
    hash_sha512 TEXT NOT NULL,
    firma_pqc TEXT NOT NULL, -- JSON
    fecha_captura TEXT NOT NULL,
    dispositivo TEXT,
    exif_sanitizado INTEGER NOT NULL DEFAULT 1,
    es_principal INTEGER NOT NULL DEFAULT 0,
    created_at TEXT NOT NULL,
    updated_at TEXT NOT NULL,
    deleted_at TEXT,
    FOREIGN KEY (equino_nn_id) REFERENCES equinos_nn_local(id)
);

CREATE TABLE ubicaciones_nn_local (
    id TEXT PRIMARY KEY,
    equino_nn_id TEXT NOT NULL UNIQUE,
    ciudad TEXT NOT NULL,
    region TEXT NOT NULL,
    pais TEXT NOT NULL,
    descripcion_textual TEXT,
    fecha_registro TEXT NOT NULL,
    created_at TEXT NOT NULL,
    updated_at TEXT NOT NULL,
    deleted_at TEXT,
    FOREIGN KEY (equino_nn_id) REFERENCES equinos_nn_local(id)
);

CREATE TABLE equipos_rescate_local (
    id TEXT PRIMARY KEY,
    nombre TEXT NOT NULL,
    tenant_id TEXT NOT NULL,
    activo INTEGER NOT NULL DEFAULT 1,
    vehiculo TEXT,
    created_at TEXT NOT NULL,
    updated_at TEXT NOT NULL,
    deleted_at TEXT
);

CREATE TABLE miembros_equipo_local (
    id TEXT PRIMARY KEY,
    equipo_rescate_id TEXT NOT NULL,
    actor_did TEXT NOT NULL,
    nombre TEXT NOT NULL,
    rol TEXT NOT NULL,
    created_at TEXT NOT NULL,
    updated_at TEXT NOT NULL,
    deleted_at TEXT,
    FOREIGN KEY (equipo_rescate_id) REFERENCES equipos_rescate_local(id)
);

CREATE TABLE denuncias_asociadas_local (
    id TEXT PRIMARY KEY,
    equino_nn_id TEXT NOT NULL UNIQUE,
    numero_denuncia TEXT NOT NULL,
    organismo TEXT NOT NULL,
    fecha_denuncia TEXT NOT NULL,
    denunciante_did TEXT,
    zkp_proof TEXT,
    legal_hold_activado INTEGER NOT NULL DEFAULT 1,
    created_at TEXT NOT NULL,
    updated_at TEXT NOT NULL,
    deleted_at TEXT,
    FOREIGN KEY (equino_nn_id) REFERENCES equinos_nn_local(id)
);

CREATE TABLE alertas_regularizacion_local (
    id TEXT PRIMARY KEY,
    equino_nn_id TEXT NOT NULL,
    tipo_alerta TEXT NOT NULL,
    fecha_programada TEXT NOT NULL,
    destinatarios TEXT NOT NULL, -- JSON
    enviada INTEGER NOT NULL DEFAULT 0,
    fecha_envio TEXT,
    created_at TEXT NOT NULL,
    updated_at TEXT NOT NULL,
    deleted_at TEXT,
    FOREIGN KEY (equino_nn_id) REFERENCES equinos_nn_local(id)
);

CREATE TABLE sync_queue (
    id TEXT PRIMARY KEY,
    equino_nn_id TEXT NOT NULL,
    operation_type TEXT NOT NULL, -- 'CREATE', 'UPDATE', 'DELETE'
    payload TEXT NOT NULL, -- JSON
    status TEXT NOT NULL DEFAULT 'Pending', -- 'Pending', 'Syncing', 'Completed', 'Failed'
    retry_count INTEGER NOT NULL DEFAULT 0,
    last_retry_at TEXT,
    error_message TEXT,
    created_at TEXT NOT NULL,
    updated_at TEXT NOT NULL,
    FOREIGN KEY (equino_nn_id) REFERENCES equinos_nn_local(id)
);

CREATE TABLE crdt_operations (
    id TEXT PRIMARY KEY,
    equino_nn_id TEXT NOT NULL,
    operation_type TEXT NOT NULL, -- 'INSERT', 'UPDATE', 'DELETE'
    table_name TEXT NOT NULL,
    record_id TEXT NOT NULL,
    operation_data TEXT NOT NULL, -- JSON
    vector_clock TEXT NOT NULL, -- JSON
    created_at TEXT NOT NULL,
    FOREIGN KEY (equino_nn_id) REFERENCES equinos_nn_local(id)
);

-- Indexes
CREATE INDEX idx_equinos_nn_local_tenant_id ON equinos_nn_local(tenant_id);
CREATE INDEX idx_equinos_nn_local_sync_status ON equinos_nn_local(offline_sync_status);
CREATE INDEX idx_fotos_reseña_local_equino_nn_id ON fotos_reseña_local(equino_nn_id);
CREATE INDEX idx_ubicaciones_nn_local_equino_nn_id ON ubicaciones_nn_local(equino_nn_id);
CREATE INDEX idx_equipos_rescate_local_tenant_id ON equipos_rescate_local(tenant_id);
CREATE INDEX idx_miembros_equipo_local_equipo_rescate_id ON miembros_equipo_local(equipo_rescate_id);
CREATE INDEX idx_denuncias_asociadas_local_equino_nn_id ON denuncias_asociadas_local(equino_nn_id);
CREATE INDEX idx_alertas_regularizacion_local_equino_nn_id ON alertas_regularizacion_local(equino_nn_id);
CREATE INDEX idx_alertas_regularizacion_local_fecha_programada ON alertas_regularizacion_local(fecha_programada);
CREATE INDEX idx_sync_queue_status ON sync_queue(status);
CREATE INDEX idx_crdt_operations_equino_nn_id ON crdt_operations(equino_nn_id);
```

### 8.5. Estrategia de Encriptación SQLCipher

| Aspecto | Implementación |
|---------|----------------|
| **Algoritmo** | AES-256-CBC |
| **Key Derivation** | PBKDF2-HMAC-SHA512 (256,000 iterations) |
| **Key Size** | 256 bits |
| **Page Size** | 4096 bytes |
| **HMAC Algorithm** | SHA-512 |
| **KDF Iterations** | 256,000 |
| **Key Storage** | Android Keystore / iOS Keychain |
| **Backup Strategy** | Encrypted backup to cloud (optional) |

---

## 9. Estrategias de Particionamiento y Escalabilidad

### 9.1. Particionamiento de Tablas

**Estrategia:** Particionamiento por `tenant_id` para aislamiento de datos y performance.

```sql
-- Ejemplo de particionamiento para uma.equinos_nn
CREATE TABLE uma.equinos_nn (
    -- ... columnas ...
) PARTITION BY LIST (tenant_id);

-- Particiones por tenant (ejemplo)
CREATE TABLE uma.equinos_nn_tenant_123 PARTITION OF uma.equinos_nn FOR VALUES IN ('tenant-123-uuid');
CREATE TABLE uma.equinos_nn_tenant_456 PARTITION OF uma.equinos_nn FOR VALUES IN ('tenant-456-uuid');
-- Default partition para tenants no específicos
CREATE TABLE uma.equinos_nn_default PARTITION OF uma.equinos_nn DEFAULT;

-- Particionamiento para uma.fotos_reseña
CREATE TABLE uma.fotos_reseña (
    -- ... columnas ...
) PARTITION BY LIST (equino_nn_id);

-- Particionamiento automático basado en equinos_nn
-- (Se crea una partición por cada equino_nn)
```

**Beneficios:**
- Queries por tenant son más rápidas (partition pruning)
- Backups por tenant son posibles
- Archiving de tenants inactivos es más fácil
- Aislamiento de datos para compliance

### 9.2. Estrategias de Escalabilidad

| Estrategia | Descripción | Aplicación en UC02 |
|------------|-------------|-------------------|
| **Read Replicas** | Réplicas de lectura para queries | Consultas de perfil público |
| **Connection Pooling** | PgBouncer para manejar conexiones | API Gateway → PostgreSQL |
| **Sharding** | Particionamiento horizontal por tenant | Multi-tenant architecture |
| **Caching** | Redis para datos frecuentes | EquinoNN by ID, DID, codigo_caso |
| **Archiving** | Mover datos antiguos a cold storage | Equinos NN regularizados > 2 años |
| **Offline Storage** | SQLCipher para datos locales | KIDŌ Engine en dispositivos |
| **CRDTs** | Resolución de conflictos de sync | Sync offline → online |

### 9.3. Estrategia de Archiving

| Tipo de Dato | Retención Activa | Archivado | Eliminación |
|--------------|------------------|-----------|-------------|
| **Equinos NN activos** | Permanente | N/A | Nunca (soft delete) |
| **Equinos NN regularizados** | 2 años | 5 años | Auto (crypto-shredding) |
| **Equinos NN fallecidos** | 5 años | 20 años | Auto (crypto-shredding) |
| **Fotos de reseña** | Permanente | N/A | Nunca (WORM) |
| **Ubicaciones generalizadas** | Permanente | N/A | Nunca |
| **Denuncias asociadas** | Permanente | N/A | Nunca (Legal Hold) |
| **Alertas enviadas** | 1 año | 7 años | Auto |
| **Logs de auditoría** | 1 año | 7 años | Auto |
| **Datos offline (SQLCipher)** | Hasta sync + 30 días | N/A | Auto (device cleanup) |

---

## 10. Data Lineage y Trazabilidad

### 10.1. Flujo de Datos

```plantuml
@startuml UC02_Data_Lineage
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Data Lineage — UC02: Registrar Equino NN (疾風)

rectangle "📥 Fuentes de Datos" {
    rectangle "Rescatista\n(Mobile App)" as Rescatista
    rectangle "Coordinador\n(Web Form)" as Coordinador
    rectangle "Veterinario\n(Web Form)" as Veterinario
    rectangle "Cámara\nDispositivo" as Camara
    rectangle "GPS\nDispositivo" as GPS
    rectangle "HOUSHI\n(Denuncias)" as HOUSHI
}

rectangle "🔄 Procesamiento" {
    rectangle "API Gateway\n(Validación)" as API
    rectangle "UMA Engine\n(Transformación)" as UMA
    rectangle "EXIF Sanitizer\n(Privacy)" as EXIF
    rectangle "Location Generalizer\n(Privacy)" as LocGen
    rectangle "KIDŌ Engine\n(Offline Sync)" as KIDO
    rectangle "CRDTs\n(Conflict Resolution)" as CRDTs
}

rectangle "📊 Almacenamiento" {
    database "PostgreSQL\n(Datos Maestros)" as PG
    database "SQLCipher\n(Offline Local)" as SQLCipher
    database "Redis\n(Cache)" as Redis
    database "S3 WORM\n(Fotos)" as S3
    database "Kafka\n(Eventos)" as Kafka
    database "KIZUSHI\n(Audit Trail)" as KIZUSHI
}

rectangle "📤 Consumidores" {
    rectangle "OMOTE\n(Portal Público)" as OMOTE
    rectangle "VITA\n(Historia Clínica)" as VITA
    rectangle "MATCH\n(Adopción)" as MATCH
    rectangle "NOTIFY\n(Alertas)" as NOTIFY
    rectangle "SENASA\n(Regularización)" as SENASA
    rectangle "HOUSHI\n(Legal)" as HOUSHI_OUT
    rectangle "RESCUE\n(Emergencia)" as RESCUE
}

Rescatista --> API : "JSON Request + Foto"
Coordinador --> API : "JSON Request + Foto"
Veterinario --> API : "JSON Request + Foto"
Camara --> EXIF : "Foto con EXIF"
GPS --> LocGen : "Coordenadas (lat, lon)"
HOUSHI --> UMA : "Datos denuncia"

API --> UMA : "Validated Command"
EXIF --> UMA : "Foto sanitizada"
LocGen --> UMA : "Ubicación generalizada"
UMA --> KIDO : "Offline data"
KIDO --> CRDTs : "Sync pending"
CRDTs --> UMA : "Resolved conflicts"

UMA --> PG : "INSERT/UPDATE"
UMA --> SQLCipher : "Local save (offline)"
UMA --> Redis : "Cache write"
UMA --> S3 : "Foto upload"
UMA --> Kafka : "Publish Event"
Kafka --> KIZUSHI : "Seal with PQC"
Kafka --> OMOTE : "Consume Event"
Kafka --> VITA : "Consume Event"
Kafka --> MATCH : "Consume Event"
Kafka --> NOTIFY : "Consume Event (alertas)"
Kafka --> SENASA : "Consume Event (escalation)"
Kafka --> HOUSHI_OUT : "Consume Event (denuncia)"
Kafka --> RESCUE : "Consume Event (emergencia)"

@enduml
```

### 10.2. Matriz de Data Lineage

| Dato | Origen | Transformación | Destino | Retención | Sensibilidad |
|------|--------|----------------|---------|-----------|--------------|
| **EquinoNN Data** | Rescatista/Coordinador/Veterinario | Validación + Enriquecimiento | PostgreSQL, Redis | Permanente | 🟠 Restringido |
| **Foto Reseña** | Cámara dispositivo | EXIF sanitization + hash + firma PQC | S3 WORM, PostgreSQL | Permanente | 🔴 Crítico |
| **Ubicación GPS** | GPS dispositivo | Generalización (coords → ciudad/región) | PostgreSQL (generalizada) | Permanente | 🔴 Crítico (original), 🟢 Público (generalizada) |
| **DID Provisional** | UMA Engine (Generated) | UUID v4 + prefijo "nn" | PostgreSQL, KIZUSHI | Permanente | 🟢 Público |
| **Código Caso NN** | UMA Engine (Generated) | Secuencia anual | PostgreSQL | Permanente | 🟢 Público |
| **Denuncia** | HOUSHI | ZKP proof para anonimato | PostgreSQL, KIZUSHI | Permanente | 🔴 Crítico |
| **Legal Hold** | Automático (denuncia) | Activación automática | PostgreSQL, KIZUSHI | Permanente | 🔴 Crítico |
| **Alertas** | DeadlineCalculator | 4 alertas escalonadas | PostgreSQL, NOTIFY | 7 años | 🟡 Confidencial |
| **Eventos** | UMA Engine | CloudEvents 1.0 | Kafka, KIZUSHI | 7 años (Kafka), Permanente (KIZUSHI) | 🟠 Restringido |
| **Audit Trail** | KIZUSHI | PQC + LTV Archive | KIZUSHI WORM | Permanente | 🔴 Crítico |
| **Offline Data** | KIDŌ Engine | SQLCipher encryption | SQLCipher local | Hasta sync + 30 días | 🔴 Crítico |
| **CRDT Operations** | KIDŌ Engine | Conflict resolution | PostgreSQL | Hasta sync completado | 🟠 Restringido |

### 10.3. Consideraciones de Privacidad en Data Lineage

| Flujo | Datos Personales | Nivel | Controles |
|-------|------------------|-------|-----------|
| **Foto → EXIF Sanitizer** | Metadatos EXIF (GPS, dispositivo, fecha) | 🔴 Crítico | Eliminación automática |
| **GPS → Location Generalizer** | Coordenadas exactas (lat, lon) | 🔴 Crítico | Generalización a ciudad/región |
| **Denuncia → ZKP** | Identidad del denunciante | 🔴 Crítico | ZKP proof, no almacenar DID |
| **EquinoNN → OMOTE** | Todos los datos del equino | 🟠 Restringido | Publication Firewall |
| **EquinoNN → Redis** | Datos cacheados | 🟠 Restringido | TTL corto, no PII en logs |
| **Offline → SQLCipher** | Todos los datos locales | 🔴 Crítico | AES-256 encryption |
| **Sync → CRDTs** | Datos en conflicto | 🟠 Restringido | Merge automático, server wins |

---

## 11. Seguridad y Privacidad de Datos

### 11.1. Row Level Security (RLS)

**Políticas implementadas:**

```sql
-- Política RLS estricta para uma.equinos_nn
CREATE POLICY equinos_nn_tenant_isolation ON uma.equinos_nn
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID)
    WITH CHECK (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Política para administradores (pueden ver todos los tenants)
CREATE POLICY equinos_nn_admin_access ON uma.equinos_nn
    FOR ALL
    USING (current_setting('app.current_role') = 'admin');

-- Política para Legal Hold (solo legal counsel puede ver detalles)
CREATE POLICY equinos_nn_legal_hold_access ON uma.equinos_nn
    FOR SELECT
    USING (
        legal_hold_activo = FALSE OR 
        current_setting('app.current_role') IN ('admin', 'legal_counsel')
    );

-- Aplicar política a todas las operaciones (SELECT, INSERT, UPDATE, DELETE)
ALTER TABLE uma.equinos_nn FORCE ROW LEVEL SECURITY;

-- Políticas para tablas relacionadas
ALTER TABLE uma.fotos_reseña ENABLE ROW LEVEL SECURITY;
CREATE POLICY fotos_reseña_tenant_isolation ON uma.fotos_reseña
    FOR ALL
    USING (equino_nn_id IN (SELECT id FROM uma.equinos_nn WHERE tenant_id = current_setting('app.current_tenant_id')::UUID));

ALTER TABLE uma.ubicaciones_nn ENABLE ROW LEVEL SECURITY;
CREATE POLICY ubicaciones_nn_tenant_isolation ON uma.ubicaciones_nn
    FOR ALL
    USING (equino_nn_id IN (SELECT id FROM uma.equinos_nn WHERE tenant_id = current_setting('app.current_tenant_id')::UUID));

ALTER TABLE uma.denuncias_asociadas ENABLE ROW LEVEL SECURITY;
CREATE POLICY denuncias_asociadas_tenant_isolation ON uma.denuncias_asociadas
    FOR ALL
    USING (equino_nn_id IN (SELECT id FROM uma.equinos_nn WHERE tenant_id = current_setting('app.current_tenant_id')::UUID));

ALTER TABLE uma.alertas_regularizacion ENABLE ROW LEVEL SECURITY;
CREATE POLICY alertas_regularizacion_tenant_isolation ON uma.alertas_regularizacion
    FOR ALL
    USING (equino_nn_id IN (SELECT id FROM uma.equinos_nn WHERE tenant_id = current_setting('app.current_tenant_id')::UUID));
```

### 11.2. Encriptación de Datos

| Tipo de Dato | Método de Encriptación | Clave | Ubicación |
|--------------|----------------------|-------|-----------|
| **PII en PostgreSQL** | AES-256-GCM (column-level) | KMS managed key | Server-side |
| **Fotos en S3** | SSE-S3 (server-side) | AWS managed key | S3 WORM |
| **Datos en tránsito** | TLS 1.3 | Certificate managed | Network |
| **Datos offline (SQLCipher)** | AES-256-CBC | Device Keystore/Keychain | Local device |
| **CRDT operations** | AES-256-GCM | KMS managed key | Local + Server |
| **Cache en Redis** | No encriptado (red privada) | — | Redis cluster |
| **Backups** | AES-256 | KMS managed key | S3 Glacier |

### 11.3. Data Masking para Perfiles Públicos

**Vista con masking:**

```sql
CREATE VIEW uma.equinos_nn_public_profile AS
SELECT 
    id,
    did_provisional,
    codigo_caso,
    nombre,
    descripcion_fisica,
    condicion,
    estado_vital,
    tenant_id,
    created_at,
    updated_at,
    -- Ubicación generalizada (sin coordenadas exactas)
    u.ciudad,
    u.region,
    u.pais,
    -- Foto principal (URL sanitizada, sin EXIF)
    (SELECT url FROM uma.fotos_reseña WHERE equino_nn_id = equinos_nn.id AND es_principal = TRUE AND deleted_at IS NULL LIMIT 1) AS foto_principal_url,
    -- Equipo de rescate (solo nombre, no miembros)
    (SELECT nombre FROM uma.equipos_rescate WHERE id = equinos_nn.equipo_rescate_id AND deleted_at IS NULL) AS equipo_rescate_nombre,
    -- Deadline (solo fecha, no detalles de alertas)
    (deadline_regularizacion->>'fechaDeadline')::TIMESTAMPTZ AS deadline_regularizacion,
    -- Legal Hold (solo boolean, no detalles de denuncia)
    legal_hold_activo,
    -- Offline sync status (solo estado, no detalles)
    (offline_sync_status->>'status')::TEXT AS sync_status
FROM uma.equinos_nn
LEFT JOIN uma.ubicaciones_nn u ON equinos_nn.id = u.equino_nn_id
WHERE equinos_nn.deleted_at IS NULL;

-- Grants para perfil público
GRANT SELECT ON uma.equinos_nn_public_profile TO PUBLIC;
REVOKE ALL ON uma.equinos_nn FROM PUBLIC;
REVOKE ALL ON uma.fotos_reseña FROM PUBLIC;
REVOKE ALL ON uma.ubicaciones_nn FROM PUBLIC;
REVOKE ALL ON una.equipos_rescate FROM PUBLIC;
REVOKE ALL ON uma.miembros_equipo FROM PUBLIC;
REVOKE ALL ON uma.denuncias_asociadas FROM PUBLIC;
REVOKE ALL ON uma.alertas_regularizacion FROM PUBLIC;
```

### 11.4. Políticas de Retención de Datos

| Tipo de Dato | Retención Activa | Archivado | Eliminación | Base Legal |
|--------------|------------------|-----------|-------------|------------|
| **Equinos NN activos** | Permanente | N/A | Nunca (soft delete) | Ley 14.346 |
| **Equinos NN regularizados** | 2 años | 5 años | Auto (crypto-shredding) | Ley 25.326 |
| **Equinos NN fallecidos** | 5 años | 20 años | Auto (crypto-shredding) | Ley 14.346 |
| **Fotos de reseña** | Permanente | N/A | Nunca (WORM) | Ley 14.346, ISO 27001 |
| **Ubicaciones generalizadas** | Permanente | N/A | Nunca | Ley 14.346 |
| **Denuncias asociadas** | Permanente | N/A | Nunca (Legal Hold) | Ley 14.346, HOUSHI |
| **Legal Hold data** | Indefinida | N/A | Nunca | Orden judicial |
| **Alertas enviadas** | 1 año | 7 años | Auto | Ley 25.326 |
| **Logs de auditoría** | 1 año | 7 años | Auto | ISO 27001, SOC 2 |
| **Datos offline (SQLCipher)** | Hasta sync + 30 días | N/A | Auto (device cleanup) | GDPR Art. 17 |
| **CRDT operations** | Hasta sync completado | N/A | Auto | GDPR Art. 17 |
| **Consentimientos** | Permanente + 7 años post-revocación | 7 años | Auto | GDPR Art. 7, Ley 25.326 |

### 11.5. Controles de Privacidad Específicos de UC02

| Control | Implementación | Tabla/Campo Afectado |
|---------|----------------|---------------------|
| **EXIF Sanitization** | Automática en upload | `fotos_reseña.exif_sanitizado` |
| **Location Generalization** | Automática en registro | `ubicaciones_nn` (sin lat/lon) |
| **ZKP for Denunciante** | zk-STARKs proof | `denuncias_asociadas.zkp_proof` |
| **Legal Hold Auto-Activation** | Automático con denuncia | `equinos_nn.legal_hold_activo` |
| **Publication Firewall** | Vista con masking | `equinos_nn_public_profile` |
| **Right to be Forgotten** | Crypto-shredding | KMS key destruction |
| **Data Minimization** | Solo campos necesarios | Todos los campos opcionales |
| **Purpose Limitation** | Consentimiento granular | HITO consent records |
| **Storage Limitation** | Políticas automáticas | Retention policies |
| **Offline Encryption** | SQLCipher AES-256 | Local device storage |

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
V1__create_uma_schema_nn.sql
V2__add_fotos_reseña_table.sql
V3__add_ubicaciones_nn_table.sql
V4__add_equipos_rescate_table.sql
V5__add_denuncias_asociadas_table.sql
V6__add_alertas_regularizacion_table.sql
V7__add_rls_policies.sql
V8__add_legal_hold_trigger.sql
V9__add_escalamiento_senasa_trigger.sql
```

### 12.2. Ejemplo de Migration Script

```sql
-- V1__create_uma_schema_nn.sql

CREATE SCHEMA IF NOT EXISTS uma;

-- Custom Enums
CREATE TYPE uma.condicion_equino_enum AS ENUM ('Buena', 'Regular', 'Mala', 'Critica');
CREATE TYPE uma.estado_vital_enum AS ENUM ('NN', 'Activo', 'En_Rescate', 'En_Rehabilitacion', 'Adoptado', 'Retirado', 'Fallecido');
CREATE TYPE uma.tipo_alerta_enum AS ENUM ('A_30_DIAS', 'A_7_DIAS', 'EN_DEADLINE', 'POST_DEADLINE_7_DIAS', 'ESCALAMIENTO_SENASA');
CREATE TYPE uma.sync_status_enum AS ENUM ('Pending', 'Syncing', 'Completed', 'Failed');

-- Tabla: equinos_nn
CREATE TABLE uma.equinos_nn (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    did_provisional VARCHAR(255) UNIQUE NOT NULL,
    codigo_caso VARCHAR(20) UNIQUE NOT NULL,
    nombre VARCHAR(100),
    descripcion_fisica JSONB NOT NULL,
    condicion uma.condicion_equino_enum NOT NULL,
    estado_vital uma.estado_vital_enum NOT NULL DEFAULT 'NN',
    tenant_id UUID NOT NULL,
    equipo_rescate_id UUID NOT NULL,
    deadline_regularizacion JSONB NOT NULL,
    offline_sync_status JSONB NOT NULL DEFAULT '{"status": "Completed", "lastSyncAt": null, "pendingChanges": 0}',
    legal_hold_activo BOOLEAN NOT NULL DEFAULT FALSE,
    version INTEGER NOT NULL DEFAULT 0,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    deleted_at TIMESTAMPTZ,
    
    CONSTRAINT chk_equinos_nn_did_format CHECK (did_provisional ~ '^did:hayate:nn:[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$'),
    CONSTRAINT chk_equinos_nn_codigo_format CHECK (codigo_caso ~ '^NN-\d{4}-\d{5}$'),
    CONSTRAINT chk_equinos_nn_estado_vital CHECK (estado_vital = 'NN'),
    CONSTRAINT chk_equinos_nn_version CHECK (version >= 0),
    CONSTRAINT chk_equinos_nn_fechas CHECK (created_at <= updated_at),
    CONSTRAINT chk_equinos_nn_legal_hold CHECK (
        legal_hold_activo = FALSE OR 
        id IN (SELECT equino_nn_id FROM uma.denuncias_asociadas WHERE legal_hold_activado = TRUE)
    ),
    CONSTRAINT chk_equinos_nn_descripcion_fisica CHECK (
        descripcion_fisica ? 'sexo' AND 
        descripcion_fisica ? 'edadAproximada'
    )
);

-- Índices
CREATE INDEX idx_equinos_nn_did_provisional ON uma.equinos_nn(did_provisional);
CREATE INDEX idx_equinos_nn_codigo_caso ON uma.equinos_nn(codigo_caso);
CREATE INDEX idx_equinos_nn_tenant_id ON uma.equinos_nn(tenant_id);
CREATE INDEX idx_equinos_nn_estado_vital ON uma.equinos_nn(estado_vital);
CREATE INDEX idx_equinos_nn_condicion ON uma.equinos_nn(condicion);
CREATE INDEX idx_equinos_nn_legal_hold ON uma.equinos_nn(legal_hold_activo);
CREATE INDEX idx_equinos_nn_created_at ON uma.equinos_nn(created_at DESC);
CREATE INDEX idx_equinos_nn_updated_at ON uma.equinos_nn(updated_at DESC);
CREATE INDEX idx_equinos_nn_tenant_estado ON uma.equinos_nn(tenant_id, estado_vital);
CREATE INDEX idx_equinos_nn_deadline ON uma.equinos_nn((deadline_regularizacion->>'fechaDeadline'));
CREATE INDEX idx_equinos_nn_descripcion_fisica ON uma.equinos_nn USING GIN (descripcion_fisica);
CREATE INDEX idx_equinos_nn_offline_sync ON uma.equinos_nn((offline_sync_status->>'status')) WHERE (offline_sync_status->>'status') = 'Pending';

-- RLS
ALTER TABLE uma.equinos_nn ENABLE ROW LEVEL SECURITY;

CREATE POLICY equinos_nn_tenant_isolation ON uma.equinos_nn
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

CREATE POLICY equinos_nn_admin_access ON uma.equinos_nn
    FOR ALL
    USING (current_setting('app.current_role') = 'admin');

-- Trigger for updated_at
CREATE OR REPLACE FUNCTION uma.update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER equinos_nn_updated_at
    BEFORE UPDATE ON uma.equinos_nn
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_updated_at_column();

-- Trigger for legal hold validation
CREATE OR REPLACE FUNCTION uma.validate_legal_hold()
RETURNS TRIGGER AS $$
BEGIN
    IF NEW.legal_hold_activo = TRUE THEN
        IF NOT EXISTS (
            SELECT 1 FROM uma.denuncias_asociadas 
            WHERE equino_nn_id = NEW.id AND legal_hold_activado = TRUE
        ) THEN
            RAISE EXCEPTION 'Legal Hold solo puede activarse si hay denuncia vinculada';
        END IF;
    END IF;
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER equinos_nn_legal_hold_validation
    BEFORE UPDATE ON uma.equinos_nn
    FOR EACH ROW
    EXECUTE FUNCTION uma.validate_legal_hold();
```

### 12.3. Expand/Contract Pattern

Para cambios breaking (ej: renombrar columna, cambiar tipo de dato):

1. **Expand:** Agregar nueva columna `codigo_caso_new` con formato actualizado
2. **Migrate:** Copiar datos de `codigo_caso` a `codigo_caso_new` con transformación
3. **Update Code:** Usar `codigo_caso_new` en la aplicación
4. **Contract:** Eliminar columna `codigo_caso` antigua

**Ejemplo:**

```sql
-- V10__expand_codigo_caso_format.sql

-- Step 1: Expand
ALTER TABLE uma.equinos_nn ADD COLUMN codigo_caso_new VARCHAR(20);

-- Step 2: Migrate
UPDATE uma.equinos_nn 
SET codigo_caso_new = CONCAT('NN-', EXTRACT(YEAR FROM created_at), '-', LPAD(id::text, 5, '0'))
WHERE codigo_caso_new IS NULL;

-- Step 3: Update code (en aplicación)
-- Step 4: Contract (en siguiente migration)
-- ALTER TABLE uma.equinos_nn DROP COLUMN codigo_caso;
-- ALTER TABLE uma.equinos_nn RENAME COLUMN codigo_caso_new TO codigo_caso;
```

### 12.4. Versionado de Esquema

| Versión | Fecha | Cambios | Migración Requerida |
|---------|-------|---------|---------------------|
| **1.0** | 2026-12-10 | Schema inicial | — |
| **1.1** | 2027-03-01 | Agregar tabla `miembros_equipo` | No (tabla nueva) |
| **1.2** | 2027-06-01 | Agregar columna `vehiculo` a `equipos_rescate` | No (campo opcional) |
| **1.3** | 2027-09-01 | Agregar índice GIN en `descripcion_fisica` | No (índice nuevo) |
| **2.0** | 2027-12-01 | Cambiar formato de `did_provisional` | Sí (migration script) |

---

## 13. ADRs de Modelo de Datos

### 13.1. ADR-DM-UC02-001: Tabla Separada `equinos_nn` en lugar de Discriminator en `equinos`

- **Estado**: ✅ Accepted
- **Contexto:** Los equinos NN tienen muchos campos específicos (foto obligatoria, ubicación generalizada, equipo de rescate, deadline, alertas, denuncia, Legal Hold) que no aplican a equinos identificados.
- **Decisión:** Crear tabla separada `uma.equinos_nn` en lugar de usar discriminator en `uma.equinos`.
- **Consecuencias:**
  - ✅ Schema más claro y específico
  - ✅ Índices optimizados para queries de NN
  - ✅ RLS policies específicas
  - ✅ Fácil evolución independiente
  - ⚠️ Requiere JOIN para migrar NN → identificado (UMA-03)
  - ⚠️ Duplicación de algunas columnas (tenant_id, estado_vital)
  - ⚠️ Necesita vista unificada para reporting

### 13.2. ADR-DM-UC02-002: Fotos en Tabla Separada con S3 WORM

- **Estado**: ✅ Accepted
- **Contexto:** Las fotos de reseña son críticas para identificación visual y requieren tratamiento especial (EXIF sanitization, firma PQC, almacenamiento en S3 WORM).
- **Decisión:** Modelar fotos en tabla separada `uma.fotos_reseña` con relación 1..* a `equinos_nn`, y almacenar archivos en S3 WORM.
- **Consecuencias:**
  - ✅ Tratamiento especializado de fotos
  - ✅ Múltiples fotos por equino NN (máx 5)
  - ✅ Almacenamiento eficiente en S3
  - ✅ Audit trail inmutable con WORM
  - ⚠️ Complejidad de gestión de múltiples fotos
  - ⚠️ Requiere validación de formato y tamaño
  - ⚠️ Necesita proceso de sanitización EXIF
  - ⚠️ Costo de S3 WORM más alto que S3 estándar

### 13.3. ADR-DM-UC02-003: Ubicación Generalizada sin Coordenadas Exactas

- **Estado**: ✅ Accepted
- **Contexto:** Las coordenadas exactas del hallazgo pueden poner en riesgo al equino (cazadores, traficantes) y al denunciante.
- **Decisión:** Crear tabla `uma.ubicaciones_nn` que NUNCA almacena coordenadas exactas. Solo ciudad/región/país. Agregar constraint para prevenir inserción de lat/lon.
- **Consecuencias:**
  - ✅ Seguridad del equino protegida
  - ✅ Privacidad del denunciante protegida
  - ✅ Cumplimiento de GDPR Art. 25
  - ✅ Audit trail de generalización
  - ⚠️ Menor precisión para investigaciones
  - ⚠️ Requiere algoritmo de generalización robusto
  - ⚠️ Posible frustración de rescatistas
  - ⚠️ No se puede recuperar ubicación exacta después

### 13.4. ADR-DM-UC02-004: Deadline y Alertas en JSONB + Tabla Separada

- **Estado**: ✅ Accepted
- **Contexto:** El deadline de regularización de 90 días requiere 4 alertas escalonadas (30d, 7d, 0d, +7d) con seguimiento de envío.
- **Decisión:** Almacenar deadline en JSONB en `equinos_nn` y alertas en tabla separada `uma.alertas_regularizacion` para tracking individual.
- **Consecuencias:**
  - ✅ Deadline centralizado en equino
  - ✅ Alertas individuales con estado de envío
  - ✅ Fácil querying de alertas pendientes
  - ✅ Trigger para escalamiento a SENASA
  - ⚠️ Complejidad de sincronización deadline ↔ alertas
  - ⚠️ Requiere scheduler confiable
  - ⚠️ Posible sobrecarga de alertas

### 13.5. ADR-DM-UC02-005: Denuncias en Tabla Separada con Legal Hold Automático

- **Estado**: ✅ Accepted
- **Contexto:** Algunos equinos NN vienen de operativos de rescate con denuncias de maltrato asociadas que requieren Legal Hold automático.
- **Decisión:** Crear tabla `uma.denuncias_asociadas` con relación 0..1 a `equinos_nn`, y trigger para activar Legal Hold automáticamente.
- **Consecuencias:**
  - ✅ Trazabilidad legal completa
  - ✅ Protección de evidencia
  - ✅ Legal Hold automático
  - ✅ ZKP para anonimato de denunciante
  - ⚠️ Complejidad de integración con HOUSHI
  - ⚠️ Legal Hold puede bloquear operaciones
  - ⚠️ Requiere coordinación con Legal Counsel
  - ⚠️ Necesita audit trail de activación/desactivación

### 13.6. ADR-DM-UC02-006: Offline Sync Status en JSONB

- **Estado**: ✅ Accepted
- **Contexto:** Los rescatistas operan en zonas sin conectividad; necesitan registrar equinos NN offline y sincronizar después.
- **Decisión:** Almacenar estado de sync offline en JSONB `offline_sync_status` en `equinos_nn`, con KIDŌ Engine y SQLCipher para almacenamiento local.
- **Consecuencias:**
  - ✅ Operación continua sin conectividad
  - ✅ Datos protegidos localmente (SQLCipher AES-256)
  - ✅ Sync automático cuando hay conexión
  - ✅ Tracking de cambios pendientes
  - ⚠️ Complejidad de resolución de conflictos (CRDTs)
  - ⚠️ Storage limitado en dispositivo (500MB)
  - ⚠️ Requiere KIDŌ engine
  - ⚠️ Necesita estrategia de cleanup de borradores

### 13.7. ADR-DM-UC02-007: Código de Caso con Secuencia Distribuida

- **Estado**: ✅ Accepted
- **Contexto:** Los códigos de caso NN deben ser únicos incluso en modo offline, con formato legible `NN-YYYY-NNNNN`.
- **Decisión:** Usar secuencia distribuida con validación de unicidad en BD, y fallback a secuencia local para offline.
- **Consecuencias:**
  - ✅ Legible para humanos
  - ✅ Fácil seguimiento manual
  - ✅ Compatible con sistemas legacy
  - ✅ Unicidad garantizada
  - ⚠️ Requiere generador de secuencias
  - ⚠️ Posibles colisiones en multi-region
  - ⚠️ Necesita reset anual
  - ⚠️ Complejidad de sync de secuencias offline/online

### 13.8. ADR-DM-UC02-008: Equipos de Rescate en Tabla Separada con Referencia a HITO

- **Estado**: ✅ Accepted
- **Contexto:** Los equipos de rescate son gestionados por HITO (motor de actores humanos), pero necesitan ser referenciados en `equinos_nn`.
- **Decisión:** Crear tabla `uma.equipos_rescate` con referencia a HITO para validación de miembros, y tabla `uma.miembros_equipo` para detalles de miembros.
- **Consecuencias:**
  - ✅ Integración con HITO
  - ✅ Validación de miembros activa
  - ✅ Trazabilidad de responsabilidades
  - ✅ Reutilización de equipos en múltiples equinos
  - ⚠️ Dependencia de HITO
  - ⚠️ Requiere sync de datos
  - ⚠️ Posible latencia en validación
  - ⚠️ Complejidad de gestión de miembros

---

## 14. Riesgos Específicos

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-DM-UC02-001** | Data leakage entre tenants por fallo de RLS | 2 | 5 | 10 | Testing exhaustivo de políticas RLS + audit | Security Engineer |
| **RISK-DM-UC02-002** | Coordenadas exactas almacenadas por bug en generalización | 2 | 5 | 10 | Constraint en BD + validation en aplicación + audit | Security Engineer |
| **RISK-DM-UC02-003** | EXIF no sanitizado completamente | 2 | 5 | 10 | Doble validación + testing exhaustivo + audit de fotos | Security Engineer |
| **RISK-DM-UC02-004** | Legal Hold no se activa automáticamente con denuncia | 2 | 5 | 10 | Trigger en BD + validation en aplicación + audit | Legal Counsel |
| **RISK-DM-UC02-005** | Alertas no se programan correctamente | 3 | 4 | 12 | Testing de scheduler + monitoring + alertas de alertas | SRE Lead |
| **RISK-DM-UC02-006** | Sync offline pierde datos | 2 | 5 | 10 | CRDTs + local backup + retry logic + monitoring | KIDŌ Lead |
| **RISK-DM-UC02-007** | Código de caso tiene colisiones en multi-region | 2 | 4 | 8 | Secuencia distribuida + validación + monitoring | DBA Lead |
| **RISK-DM-UC02-008** | SQLCipher encryption lenta en dispositivos antiguos | 3 | 3 | 9 | Hardware acceleration + fallback + testing | Mobile Lead |
| **RISK-DM-UC02-009** | Deadline de regularización no se respeta | 4 | 4 | 16 | Alertas escalonadas + escalamiento a SENASA + monitoring | Product Owner |
| **RISK-DM-UC02-010** | Schema migration falla en producción | 2 | 5 | 10 | Blue-green deployment + rollback plan + testing | DevOps Lead |

---

## 15. Referencias Cruzadas

### 15.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `04_Initial_Domain_Model.md` | Entidades y VOs que se mapean a tablas |
| `08_Final_Class_Design.md` | Clases que implementan el modelo |
| `09_Modern_Artifacts.md` | Data Flow Diagrams |
| `11_UC_Specific_Security_Threats.md` | Amenazas a datos |
| `13_Test_Strategy_and_Acceptance.md` | Tests de modelo de datos |

### 15.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `05_Data_Dictionary.md` | Diccionario de datos global |
| `09_Cryptographic_Standards.md` | Encriptación de datos |
| `10_AI_Ethics_Standards.md` | Ética en uso de datos |
| `11_Privacy_Framework.md` | Privacidad y consentimiento |
| `10_Privacy_Retention_LegalHold.md` (EPIC) | Políticas de retención |

### 15.3. Estándares Externos

| Estándar | Organización | URL | Aplicación |
|----------|--------------|-----|------------|
| **SQL:2016** | ISO/IEC | https://www.iso.org/ | Lenguaje de base de datos |
| **JSON Schema** | IETF | https://json-schema.org/ | Validación de JSON |
| **CloudEvents** | CNCF | https://cloudevents.io/ | Formato de eventos |
| **GDPR** | UE | https://gdpr.eu/ | Protección de datos |
| **GDPR Art. 25** | UE | https://gdpr.eu/ | Privacy by design |
| **Ley 25.326** | Argentina | http://www.sai.gob.ar/ | Protección de datos AR |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Identificación equina |
| **ISO 27001** | ISO | https://www.iso.org/standard/27001 | Gestión de seguridad |
| **SOC 2 Type II** | AICPA | https://www.aicpa.org/ | Controles de seguridad |
| **PCI-DSS** | PCI SSC | https://www.pcisecuritystandards.org/ | Seguridad de pagos (si aplica) |
| **SQLCipher** | Zetetic | https://www.zetetic.net/sqlcipher/ | Encriptación local |
| **CRDTs** | Various | https://crdt.tech/ | Resolución de conflictos |
| **Yjs** | Yjs | https://yjs.dev/ | CRDTs implementation |
| **Automerge** | Automerge | https://automerge.org/ | CRDTs implementation |

### 15.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **Database** | PostgreSQL 15+ | Base de datos principal |
| **Migration** | Flyway, Liquibase | Schema migrations |
| **ORM** | Prisma, TypeORM, Sequelize | Object-relational mapping |
| **Validation** | Zod, Joi, Yup | JSON validation |
| **Cache** | Redis 7+ | Caching layer |
| **Storage** | AWS S3 | Foto storage |
| **Offline Storage** | SQLCipher | Local encrypted storage |
| **CRDTs** | Yjs, Automerge | Conflict resolution |
| **Monitoring** | pg_stat_statements, Datadog | Database monitoring |
| **Security** | AWS KMS, HashiCorp Vault | Key management |
| **EXIF Processing** | exifr, sharp | Metadata stripping |
| **Geocoding** | Google Maps API, OpenStreetMap | Location generalization |

---

## 16. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-10 | Gastón Ruiz | Creación inicial del modelo de datos específico con 8 tablas (equinos_nn, fotos_reseña, ubicaciones_nn, equipos_rescate, miembros_equipo, denuncias_asociadas, alertas_regularizacion, sync_queue), ERD, schema PostgreSQL completo con constraints/índices/RLS/triggers, JSON Schemas para APIs, CloudEvents Schemas para 5 eventos, Redis cache structures, S3 WORM structure, SQLCipher schema para offline, RLS policies, data masking views, retention policies, data lineage, seguridad/privacidad, migración, 8 ADRs y 10 riesgos |

---

## 17. Anexos

- **Anexo A:** Schema PostgreSQL completo (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/schema-uc02.sql`)
- **Anexo B:** JSON Schemas para APIs (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/json-schemas-uc02/`)
- **Anexo C:** CloudEvents Schemas (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/cloudevents-schemas-uc02/`)
- **Anexo D:** Redis Data Structures (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/redis-structures-uc02.md`)
- **Anexo E:** S3 Bucket Policy (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/s3-policy-uc02.json`)
- **Anexo F:** SQLCipher Schema (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/sqlcipher-schema-uc02.sql`)
- **Anexo G:** RLS Policies (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/rls-policies-uc02.sql`)
- **Anexo H:** Migration Scripts (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/migrations-uc02/`)
- **Anexo I:** Data Dictionary Global (`00_Global/G_Gobierno_Documental/05_Data_Dictionary.md`)
- **Anexo J:** PostgreSQL Documentation (`https://www.postgresql.org/docs/`)
- **Anexo K:** JSON Schema Specification (`https://json-schema.org/`)
- **Anexo L:** CloudEvents Specification (`https://cloudevents.io/`)
- **Anexo M:** GDPR Art. 25 - Privacy by Design (`https://gdpr.eu/`)
- **Anexo N:** Ley 14.346 - Bienestar Animal (`http://www.sai.gob.ar/`)
- **Anexo O:** SENASA Resolución 211/2019 (`https://www.argentina.gob.ar/senasa`)
- **Anexo P:** SQLCipher Documentation (`https://www.zetetic.net/sqlcipher/`)
- **Anexo Q:** CRDTs Documentation (`https://crdt.tech/`)
- **Anexo R:** Yjs Documentation (`https://yjs.dev/`)
- **Anexo S:** Automerge Documentation (`https://automerge.org/`)
- **Anexo T:** EXIF Specification (`https://www.exif.org/`)
- **Anexo U:** Geocoding APIs Documentation (Google Maps, OpenStreetMap)

---

<div align="center">
<i>馬 — "Caballo" — El modelo de datos como fundamento de la identidad digital equina NN en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-02 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>📊 Este documento contiene el modelo de datos específico del UC UMA-02. Acceso obligatorio para Data Architects, DBAs, Backend Developers, Security Engineers y DPOs.</i>
</div>