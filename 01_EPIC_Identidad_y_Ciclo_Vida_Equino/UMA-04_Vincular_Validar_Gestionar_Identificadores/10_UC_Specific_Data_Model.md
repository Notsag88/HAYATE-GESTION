# 10_UC_Specific_Data_Model — Modelo de Datos Específico del UC UMA-04: Vincular, Validar y Gestionar Identificadores

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-04 — Vincular, Validar y Gestionar Identificadores  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-16  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Modelo de Datos Específico — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Data Architects, DBAs, Backend Developers, Security Engineers, DPOs, Legal Counsel, Compliance Officers y auditores de trazabilidad regulatoria  
> **Estándar de Referencia:** SQL:2016, JSON Schema Draft 2020-12, CloudEvents 1.0.2, ISO 11179 (Metadata Registry), ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, FEI Regulations, GDPR Art. 25, Ley 14.346, W3C DID Core  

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

Este **UC-Specific Data Model** define la **estructura de datos exacta** necesaria para implementar el caso de uso **UMA-04: Vincular, Validar y Gestionar Identificadores**. A diferencia de los UCs de creación (UMA-01, UMA-02) y regularización (UMA-03), este UC se centra en una **operación CRUD completa y continua** sobre identificadores ya existentes, con particularidades críticas:

1. **CRUD completo** sobre identificadores (vincular, verificar, actualizar, desvincular, re-verificar, consultar historial)
2. **Validación regulatoria multi-organismo** con SENASA, Stud Book y FEI (con fallback graceful)
3. **Re-verificación periódica** automática cada 12 meses con Job Scheduler
4. **Desvinculación segura** con restricciones estrictas y justificación obligatoria
5. **Historial inmutable** (append-only) de todos los cambios
6. **Optimistic locking** con campo `version` para prevenir race conditions
7. **Soft delete** en lugar de hard delete para desvinculación
8. **Integración con UMA-05** para detección de duplicados fuzzy
9. **6 estados de verificación** del identificador a lo largo de su ciclo de vida
10. **Cumplimiento de estándares** ISO 11784/11785, UELN, SENASA Res. 211/2019, FEI Regulations

### 1.2. Propósito

1. **Definir el esquema físico** de PostgreSQL para las entidades de UC04
2. **Especificar contratos de datos** para APIs (JSON Schema) y Eventos (CloudEvents)
3. **Diseñar estructuras de cache** en Redis para performance
4. **Establecer políticas de almacenamiento** en S3 WORM para documentos y exportaciones
5. **Garantizar integridad transaccional** mediante ACID y Unit of Work
6. **Garantizar inmutabilidad del historial** mediante triggers append-only
7. **Prevenir race conditions** mediante optimistic locking
8. **Garantizar seguridad y privacidad** mediante RLS, encriptación y audit trail
9. **Planificar la escalabilidad** mediante particionamiento
10. **Servir como fuente de verdad** para DBAs y desarrolladores backend
11. **Facilitar la trazabilidad** de datos desde el origen hasta el consumo
12. **Cumplir compliance regulatorio** (ISO 11784/11785, UELN, SENASA, FEI, GDPR Art. 25, Ley 14.346)

### 1.3. Alcance

Este documento cubre:

- ✅ **Modelo Lógico (ERD)** específico para UC04 con 6 entidades principales
- ✅ **Modelo Físico (DDL)** para PostgreSQL 15+ con 5 tablas nuevas, 9 enums, constraints, índices, RLS, triggers append-only, optimistic locking
- ✅ **JSON Schemas** para Request/Response de API (VincularIdentificador, ActualizarIdentificador, DesvincularIdentificador, IdentificadorResponse, HistorialResponse)
- ✅ **CloudEvents Schema** para 5 eventos de dominio (IdentificadorVinculado, Verificado, Actualizado, Desvinculado, ReVerificado)
- ✅ **Redis Data Structures** para cache, optimistic locking, rate limiting, validaciones regulatorias
- ✅ **S3 Object Structure** para documentos, LTV Archives y exportaciones de historial
- ✅ **Row Level Security (RLS)** para multi-tenancy
- ✅ **Triggers append-only** para historial inmutable
- ✅ **Optimistic locking** con campo `version`
- ✅ **Soft delete** con campos `deleted_at` y `activo`
- ✅ **Estrategias de particionamiento** y escalabilidad
- ✅ **Data Lineage** y flujos de datos con clasificación de sensibilidad regulatoria
- ✅ **Políticas de encriptación** y privacidad
- ✅ **Estrategia de migración** de esquema
- ✅ **10 ADRs** de modelado de datos específicos de UC04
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
| `04_Initial_Domain_Model.md` (UMA-04) | **Fuente**: entidades y VOs que se mapean a tablas |
| `08_Final_Class_Design.md` (UMA-04) | **Refina**: clases concretas con atributos |
| `09_Modern_Artifacts.md` (UMA-04) | **Complementa**: Data Flow Diagrams |
| `11_UC_Specific_Security_Threats.md` (UMA-04) | **Protege**: amenazas a datos |
| `10_Privacy_Retention_LegalHold.md` (EPIC) | **Rige**: políticas de privacidad y retención |
| `02_Equine_Lifecycle_State_Model.md` (EPIC) | **Complementa**: estado Activo requerido |
| `04_Identifier_Standards.md` (EPIC) | **Complementa**: estándares de identificación |

---

## 2. Principios de Modelado de Datos

### 2.1. Los 14 Principios

| # | Principio | Descripción | Implementación en UC04 |
|---|-----------|-------------|----------------------|
| **DM1** | **Single Source of Truth** | Cada dato tiene una única fuente autorizada | `uma.identificadores` es la fuente de identidad |
| **DM2** | **Normalization (3NF)** | Minimizar redundancia | Tablas separadas para identificadores, historial, organismos, alertas, solicitudes |
| **DM3** | **Immutability for Audit** | Los datos históricos no se modifican | `uma.historial_identificadores` es append-only |
| **DM4** | **Soft Deletes** | Los datos no se borran físicamente | Columnas `deleted_at` y `activo` en identificadores |
| **DM5** | **Multi-Tenancy Isolation** | Datos de tenants aislados | RLS (Row Level Security) por `tenant_id` |
| **DM6** | **Encryption at Rest** | Datos sensibles cifrados | AES-256-GCM para PII |
| **DM7** | **Type Safety** | Tipos de datos estrictos | UUID, TIMESTAMPTZ, ENUMs, CHECK constraints |
| **DM8** | **Performance by Design** | Índices para queries críticos | Índices B-Tree en tipo+valor, equino_id, estado_verificacion |
| **DM9** | **Scalability** | Diseñado para crecer | Particionamiento por `tenant_id` |
| **DM10** | **Privacy by Default** | Minimización de datos expuestos | Vistas con masking para perfiles públicos |
| **DM11** | **Regulatory Compliance by Design** | Cumplimiento normativo integrado | ISO 11784/11785, UELN, SENASA, FEI |
| **DM12** | **CRUD Lifecycle** | Ciclo de vida completo de identificadores | Estados de verificación + versionado |
| **DM13** | **Optimistic Locking** | Prevención de race conditions | Campo `version` en identificadores |
| **DM14** | **Graceful Fallback** | Resiliencia ante fallos regulatorios | Flag `pending_verification` + metadatos |

### 2.2. Comparación: Modelo UMA-01 vs. UMA-02 vs. UMA-03 vs. UMA-04

| Aspecto | UMA-01 | UMA-02 | UMA-03 | UMA-04 |
|---------|--------|--------|--------|--------|
| **Operación principal** | INSERT | INSERT | UPDATE + INSERT | **CRUD completo** |
| **Tabla principal** | `uma.equinos` | `uma.equinos_nn` | `uma.equinos` (update) | **`uma.identificadores`** (CRUD) |
| **Tablas nuevas** | 5 | 8 | 3 | **5** (+ organismos_certificadores, alertas_reverificacion, solicitudes_reverificacion, + historial_identificadores actualizado) |
| **Enums** | 5 | 4 | 6 | **9** (+ estado_verificacion, organismo_certificador, tipo_cambio_historial, tipo_solicitud_reverificacion, estado_alerta, estado_solicitud, resultado_reverificacion, motivo_desvinculacion) |
| **Transacciones** | Simples | Simples | Complejas (6 ops) | **CRUD con optimistic locking** |
| **Audit trail** | Básico | Básico | Exhaustivo (migración) | **Exhaustivo** (CRUD completo) |
| **Append-only tables** | 0 | 0 | 3 | **2** (historial_identificadores, regularizaciones) |
| **Optimistic locking** | No | No | Sí | **Sí** (version field) |
| **Soft delete** | No | No | No | **Sí** (deleted_at + activo) |
| **Re-verificación** | No | No | No | **Sí** (cada 12 meses) |
| **Fallback regulatorio** | Opcional | Opcional | Obligatoria | **Obligatoria** con flag pending_verification |
| **Duplicados fuzzy** | Opcional | Opcional | No | **Obligatoria** (UMA-05) |

---

## 3. Modelo Lógico de Datos (ERD)

### 3.1. Diagrama Entidad-Relación

```plantuml
@startuml UC04_ERD
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9
skinparam entity {
    BackgroundColor #E3F2FD
    BorderColor #1976D2
}

title Modelo Lógico de Datos (ERD) — UC04 (疾風)

entity "uma.equinos" as equinos {
  * id : UUID <<PK>>
  --
  did_definitivo : VARCHAR(255) <<UK>>
  nombre : VARCHAR(100)
  estado_vital : estado_vital_enum
  tenant_id : UUID <<FK>>
  version : INTEGER
}

entity "uma.identificadores" as identificadores {
  * id : UUID <<PK>>
  --
  equino_id : UUID <<FK>>
  tipo : tipo_identificador_enum
  valor : VARCHAR(255)
  estado_verificacion : estado_verificacion_enum
  organismo_certificador_id : UUID <<FK>>
  fecha_vinculacion : TIMESTAMPTZ
  fecha_verificacion : TIMESTAMPTZ
  fecha_proxima_reverificacion : TIMESTAMPTZ
  es_principal : BOOLEAN
  metadata : JSONB
  version : INTEGER
  activo : BOOLEAN
  deleted_at : TIMESTAMPTZ
}

entity "uma.historial_identificadores" as historial {
  * id : UUID <<PK>>
  --
  equino_id : UUID <<FK>>
  identificador_id : UUID <<FK>>
  tipo_cambio : tipo_cambio_historial_enum
  datos_anteriores : JSONB
  datos_nuevos : JSONB
  justificacion : TEXT
  actor_did : VARCHAR(255)
  fecha_cambio : TIMESTAMPTZ
  firma_pqc : JSONB
}

entity "uma.organismos_certificadores" as organismos {
  * id : UUID <<PK>>
  --
  nombre : VARCHAR(255)
  tipo : organismo_certificador_enum
  pais : CHAR(3)
  api_endpoint : TEXT
  api_version : VARCHAR(50)
  activo : BOOLEAN
  fecha_ultima_verificacion : TIMESTAMPTZ
}

entity "uma.alertas_reverificacion" as alertas {
  * id : UUID <<PK>>
  --
  identificador_id : UUID <<FK>>
  equino_id : UUID <<FK>>
  fecha_programada : TIMESTAMPTZ
  fecha_ejecucion : TIMESTAMPTZ
  estado : estado_alerta_enum
  resultado : resultado_reverificacion_enum
  reintentos : INTEGER
}

entity "uma.solicitudes_reverificacion" as solicitudes {
  * id : UUID <<PK>>
  --
  identificador_id : UUID <<FK>>
  equino_id : UUID <<FK>>
  tipo : tipo_solicitud_reverificacion_enum
  actor_did : VARCHAR(255)
  fecha_solicitud : TIMESTAMPTZ
  fecha_procesamiento : TIMESTAMPTZ
  estado : estado_solicitud_enum
  resultado : resultado_reverificacion_enum
}

equinos ||--o{ identificadores : "tiene 0..*"
equinos ||--o{ historial : "registra 0..*"
equinos ||--o{ alertas : "programa 0..*"
equinos ||--o{ solicitudes : "solicita 0..*"

identificadores ||--o{ historial : "historial 0..*"
identificadores ||--o| organismos : "certificado por 0..1"
identificadores ||--o{ alertas : "alertas 0..*"
identificadores ||--o{ solicitudes : "solicitudes 0..*"

note right of identificadores
  **CRUD Principal:**
  - Vincular (INSERT)
  - Verificar (UPDATE estado)
  - Actualizar (UPDATE datos)
  - Desvincular (soft delete)
  - Re-verificar (UPDATE estado)
  - Optimistic locking (version)
end note

note right of historial
  **Append-Only:**
  - Inmutable
  - Triggers de prevención
  - Compliance ISO 27001
  - Audit trail completo
end note

note right of organismos
  **Catálogo de Organismos:**
  - SENASA
  - Stud Books
  - FEI
  - Veterinarios
  - Laboratorios DNA
end note

@enduml
```

### 3.2. Descripción de Entidades

| Entidad | Tipo | Descripción | Cardinalidad con Equino | Operación en UC04 |
|---------|------|-------------|------------------------|-------------------|
| **equinos** | Aggregate Root | Datos principales del equino (lectura + versionado) | 1 | READ + UPDATE version |
| **identificadores** | Entity principal | Identificadores únicos vinculados al equino | 0..* | **CRUD completo** |
| **historial_identificadores** | Entity audit | Historial inmutable de cambios | 0..* | INSERT (append-only) |
| **organismos_certificadores** | Entity referencia | Organismos externos que certifican | 0..* | READ |
| **alertas_reverificacion** | Entity scheduling | Alertas programadas cada 12 meses | 0..* | INSERT + UPDATE |
| **solicitudes_reverificacion** | Entity on-demand | Solicitudes de re-verificación manual | 0..* | INSERT + UPDATE |

### 3.3. Value Objects (Embedded en Tablas)

| Value Object | Tabla | Columna | Tipo | Descripción |
|--------------|-------|---------|------|-------------|
| **TipoIdentificador** | identificadores | tipo | ENUM | Microchip/UELN/RegistroSENASA/RegistroFEI/RegistroStudBook/NombreRegistrado/Tattoo/Otro |
| **EstadoVerificacion** | identificadores | estado_verificacion | ENUM | Pendiente/Verificado/VerificacionFallida/PendienteReVerificacion/ReVerificacionFallida/Desvinculado |
| **Microchip** | identificadores | valor | VARCHAR(15) | Si tipo = Microchip (ISO 11784/11785) |
| **UELN** | identificadores | valor | VARCHAR(15) | Si tipo = UELN (WAHO Standard) |
| **RegistroSENASA** | identificadores | valor | VARCHAR(14) | Si tipo = RegistroSENASA (SEN-YYYY-NNNNN) |
| **RegistroFEI** | identificadores | valor | VARCHAR(13) | Si tipo = RegistroFEI (FEI-XXX-NNNNN) |
| **RegistroStudBook** | identificadores | valor + metadata | VARCHAR + JSONB | Si tipo = RegistroStudBook |
| **JustificacionDesvinculacion** | historial | justificacion | TEXT | Mínimo 50 caracteres para desvinculación |
| **FirmaHibrida** | historial | firma_pqc | JSONB | Ed25519 + ML-DSA-65 + timestamp + LTV |
| **AtributoVersionado** | identificadores | version | INTEGER | Optimistic locking |

---

## 4. Modelo Físico de Datos (PostgreSQL)

### 4.1. Enumeraciones Personalizadas

```sql
-- Schema creation
CREATE SCHEMA IF NOT EXISTS uma;

-- Enumeraciones existentes (reutilizadas de UCs anteriores)
CREATE TYPE uma.sexo_enum AS ENUM ('Macho', 'Hembra', 'Capon');
CREATE TYPE uma.estado_vital_enum AS ENUM ('NN', 'Activo', 'En_Rescate', 'En_Rehabilitacion', 'Adoptado', 'Retirado', 'Fallecido', 'NoRegularizado');

-- NUEVAS enumeraciones para UC04
CREATE TYPE uma.tipo_identificador_enum AS ENUM (
    'Microchip', 
    'UELN', 
    'RegistroSENASA', 
    'RegistroFEI', 
    'RegistroStudBook', 
    'NombreRegistrado', 
    'Tattoo', 
    'Otro'
);

CREATE TYPE uma.estado_verificacion_enum AS ENUM (
    'Pendiente',
    'Verificado',
    'VerificacionFallida',
    'PendienteReVerificacion',
    'ReVerificacionFallida',
    'Desvinculado'
);

CREATE TYPE uma.organismo_certificador_enum AS ENUM (
    'SENASA',
    'StudBook',
    'FEI',
    'Veterinario',
    'LaboratorioDNA',
    'Otro'
);

CREATE TYPE uma.tipo_cambio_historial_enum AS ENUM (
    'Vinculacion',
    'Verificacion',
    'Actualizacion',
    'Desvinculacion',
    'ReVerificacion',
    'CambioEstado'
);

CREATE TYPE uma.tipo_solicitud_reverificacion_enum AS ENUM (
    'Automatica',
    'Manual',
    'Regulatoria'
);

CREATE TYPE uma.estado_alerta_enum AS ENUM (
    'Pendiente',
    'Ejecutada',
    'Fallida',
    'Cancelada'
);

CREATE TYPE uma.estado_solicitud_enum AS ENUM (
    'Pendiente',
    'Procesada',
    'Fallida',
    'Cancelada'
);

CREATE TYPE uma.resultado_reverificacion_enum AS ENUM (
    'Exitoso',
    'Fallido',
    'OrganismoNoDisponible',
    'Timeout',
    'ErrorTecnico'
);

CREATE TYPE uma.motivo_desvinculacion_enum AS ENUM (
    'ErrorVinculacion',
    'IdentificadorObsoleto',
    'DuplicadoDetectado',
    'SolicitadoPropietario',
    'OrdenJudicial',
    'Otro'
);
```

### 4.2. Tabla Principal: `uma.identificadores` (CRUD Completo)

```sql
-- Tabla principal de identificadores con soporte CRUD completo
CREATE TABLE uma.identificadores (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    equino_id UUID NOT NULL REFERENCES uma.equinos(id) ON DELETE CASCADE,
    tipo uma.tipo_identificador_enum NOT NULL,
    valor VARCHAR(255) NOT NULL,
    estado_verificacion uma.estado_verificacion_enum NOT NULL DEFAULT 'Pendiente',
    organismo_certificador_id UUID REFERENCES uma.organismos_certificadores(id),
    fecha_vinculacion TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    fecha_verificacion TIMESTAMPTZ,
    fecha_proxima_reverificacion TIMESTAMPTZ,
    es_principal BOOLEAN NOT NULL DEFAULT FALSE,
    metadata JSONB DEFAULT '{}',
    version INTEGER NOT NULL DEFAULT 1,
    activo BOOLEAN NOT NULL DEFAULT TRUE,
    deleted_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de formato por tipo
    CONSTRAINT chk_identificadores_valor_microchip CHECK (
        tipo != 'Microchip' OR (
            valor ~ '^[0-9]{15}$' AND 
            uma.validar_checksum_luhn(valor)
        )
    ),
    CONSTRAINT chk_identificadores_valor_ueln CHECK (
        tipo != 'UELN' OR 
        valor ~ '^[A-Z]{3}[A-Z0-9]{3}[0-9]{9}$'
    ),
    CONSTRAINT chk_identificadores_valor_senasa CHECK (
        tipo != 'RegistroSENASA' OR 
        valor ~ '^SEN-[0-9]{4}-[0-9]{5}$'
    ),
    CONSTRAINT chk_identificadores_valor_fei CHECK (
        tipo != 'RegistroFEI' OR 
        valor ~ '^FEI-[A-Z]{3}-[0-9]{5}$'
    ),
    CONSTRAINT chk_identificadores_valor_nombre CHECK (
        tipo != 'NombreRegistrado' OR 
        (LENGTH(valor) BETWEEN 1 AND 100 AND valor ~ '^[a-zA-Z0-9áéíóúÁÉÍÓÚñÑ\s\-\.]+$')
    ),
    
    -- Constraints de fechas
    CONSTRAINT chk_identificadores_fechas_vinculacion CHECK (
        fecha_vinculacion <= NOW()
    ),
    CONSTRAINT chk_identificadores_fechas_verificacion CHECK (
        fecha_verificacion IS NULL OR 
        (fecha_verificacion >= fecha_vinculacion AND fecha_verificacion <= NOW())
    ),
    CONSTRAINT chk_identificadores_fechas_reverificacion CHECK (
        fecha_proxima_reverificacion IS NULL OR 
        fecha_proxima_reverificacion > NOW()
    ),
    
    -- Constraints de versionado
    CONSTRAINT chk_identificadores_version CHECK (version >= 0),
    
    -- Constraints de soft delete
    CONSTRAINT chk_identificadores_soft_delete CHECK (
        (deleted_at IS NULL AND activo = TRUE) OR
        (deleted_at IS NOT NULL AND activo = FALSE)
    ),
    
    -- Constraints de estado
    CONSTRAINT chk_identificadores_estado_reverificacion CHECK (
        estado_verificacion != 'PendienteReVerificacion' OR 
        fecha_proxima_reverificacion IS NOT NULL
    ),
    CONSTRAINT chk_identificadores_estado_desvinculado CHECK (
        estado_verificacion != 'Desvinculado' OR 
        deleted_at IS NOT NULL
    ),
    
    -- Unicidad global (solo para identificadores activos)
    CONSTRAINT uk_identificadores_tipo_valor_activo UNIQUE (tipo, valor, equino_id)
);

-- Función para validar checksum Luhn (ISO 11784/11785)
CREATE OR REPLACE FUNCTION uma.validar_checksum_luhn(numero VARCHAR)
RETURNS BOOLEAN AS $$
DECLARE
    sum INTEGER := 0;
    digit INTEGER;
    is_even BOOLEAN := FALSE;
    i INTEGER;
BEGIN
    FOR i IN REVERSE LENGTH(numero)..1 LOOP
        digit := SUBSTRING(numero FROM i FOR 1)::INTEGER;
        IF is_even THEN
            digit := digit * 2;
            IF digit > 9 THEN
                digit := digit - 9;
            END IF;
        END IF;
        sum := sum + digit;
        is_even := NOT is_even;
    END LOOP;
    RETURN (sum % 10 = 0);
END;
$$ language 'plpgsql' IMMUTABLE;

-- Índices críticos para UC04
CREATE UNIQUE INDEX idx_identificadores_tipo_valor_global 
    ON uma.identificadores(tipo, valor) 
    WHERE deleted_at IS NULL;

CREATE INDEX idx_identificadores_equino_id 
    ON uma.identificadores(equino_id);

CREATE INDEX idx_identificadores_equino_activo 
    ON uma.identificadores(equino_id, activo) 
    WHERE activo = TRUE;

CREATE INDEX idx_identificadores_estado_verificacion 
    ON uma.identificadores(estado_verificacion);

CREATE INDEX idx_identificadores_verificados 
    ON uma.identificadores(equino_id, estado_verificacion) 
    WHERE estado_verificacion = 'Verificado' AND deleted_at IS NULL;

CREATE INDEX idx_identificadores_fecha_proxima_reverificacion 
    ON uma.identificadores(fecha_proxima_reverificacion) 
    WHERE estado_verificacion = 'Verificado' AND deleted_at IS NULL;

CREATE INDEX idx_identificadores_pendientes_reverificacion 
    ON uma.identificadores(equino_id, fecha_proxima_reverificacion) 
    WHERE estado_verificacion IN ('Verificado', 'PendienteReVerificacion') 
    AND fecha_proxima_reverificacion <= NOW()
    AND deleted_at IS NULL;

CREATE INDEX idx_identificadores_organismo_certificador 
    ON uma.identificadores(organismo_certificador_id);

CREATE INDEX idx_identificadores_metadata 
    ON uma.identificadores USING GIN (metadata);

CREATE INDEX idx_identificadores_version 
    ON uma.identificadores(version);

-- Trigger para updated_at
CREATE OR REPLACE FUNCTION uma.update_identificadores_updated_at()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER identificadores_updated_at
    BEFORE UPDATE ON uma.identificadores
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_identificadores_updated_at();

-- Trigger para validar transiciones de estado
CREATE OR REPLACE FUNCTION uma.validar_transicion_estado_verificacion()
RETURNS TRIGGER AS $$
BEGIN
    -- Transiciones válidas según máquina de estados
    IF OLD.estado_verificacion = 'Pendiente' AND NEW.estado_verificacion NOT IN ('Verificado', 'VerificacionFallida', 'Desvinculado') THEN
        RAISE EXCEPTION 'Transición inválida: Pendiente → %', NEW.estado_verificacion;
    END IF;
    
    IF OLD.estado_verificacion = 'Verificado' AND NEW.estado_verificacion NOT IN ('PendienteReVerificacion', 'Desvinculado') THEN
        RAISE EXCEPTION 'Transición inválida: Verificado → %', NEW.estado_verificacion;
    END IF;
    
    IF OLD.estado_verificacion = 'VerificacionFallida' AND NEW.estado_verificacion NOT IN ('Pendiente', 'Desvinculado') THEN
        RAISE EXCEPTION 'Transición inválida: VerificacionFallida → %', NEW.estado_verificacion;
    END IF;
    
    IF OLD.estado_verificacion = 'PendienteReVerificacion' AND NEW.estado_verificacion NOT IN ('Verificado', 'ReVerificacionFallida', 'Desvinculado') THEN
        RAISE EXCEPTION 'Transición inválida: PendienteReVerificacion → %', NEW.estado_verificacion;
    END IF;
    
    IF OLD.estado_verificacion = 'ReVerificacionFallida' AND NEW.estado_verificacion NOT IN ('PendienteReVerificacion', 'Desvinculado') THEN
        RAISE EXCEPTION 'Transición inválida: ReVerificacionFallida → %', NEW.estado_verificacion;
    END IF;
    
    IF OLD.estado_verificacion = 'Desvinculado' THEN
        RAISE EXCEPTION 'No se permite transición desde estado Desvinculado';
    END IF;
    
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER identificadores_validar_transicion_estado
    BEFORE UPDATE OF estado_verificacion ON uma.identificadores
    FOR EACH ROW
    WHEN (OLD.estado_verificacion IS DISTINCT FROM NEW.estado_verificacion)
    EXECUTE FUNCTION uma.validar_transicion_estado_verificacion();

-- Trigger para optimistic locking
CREATE OR REPLACE FUNCTION uma.validar_optimistic_locking_identificadores()
RETURNS TRIGGER AS $$
BEGIN
    -- Si se proporciona versión esperada, validar
    IF NEW.version <= OLD.version THEN
        RAISE EXCEPTION 'Optimistic locking conflict: expected version > %, got %', OLD.version, NEW.version;
    END IF;
    
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER identificadores_optimistic_locking
    BEFORE UPDATE ON uma.identificadores
    FOR EACH ROW
    WHEN (OLD.version IS DISTINCT FROM NEW.version)
    EXECUTE FUNCTION uma.validar_optimistic_locking_identificadores();

-- RLS
ALTER TABLE uma.identificadores ENABLE ROW LEVEL SECURITY;
CREATE POLICY identificadores_tenant_isolation ON uma.identificadores
    FOR ALL
    USING (equino_id IN (SELECT id FROM uma.equinos WHERE tenant_id = current_setting('app.current_tenant_id')::UUID));

-- Grants
GRANT SELECT, INSERT, UPDATE ON uma.identificadores TO uma_app_role;
REVOKE DELETE ON uma.identificadores FROM uma_app_role; -- Solo soft delete
```

### 4.3. Tabla Nueva: `uma.historial_identificadores` (Append-Only)

```sql
-- Tabla de historial inmutable de cambios de identificadores (append-only)
CREATE TABLE uma.historial_identificadores (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    equino_id UUID NOT NULL REFERENCES uma.equinos(id) ON DELETE CASCADE,
    identificador_id UUID NOT NULL REFERENCES uma.identificadores(id) ON DELETE CASCADE,
    tipo_cambio uma.tipo_cambio_historial_enum NOT NULL,
    datos_anteriores JSONB,
    datos_nuevos JSONB NOT NULL,
    justificacion TEXT,
    actor_did VARCHAR(255) NOT NULL,
    fecha_cambio TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    firma_pqc JSONB NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints
    CONSTRAINT chk_historial_fechas CHECK (
        fecha_cambio <= NOW()
    ),
    CONSTRAINT chk_historial_justificacion_desvinculacion CHECK (
        tipo_cambio != 'Desvinculacion' OR 
        (justificacion IS NOT NULL AND LENGTH(justificacion) >= 50)
    ),
    CONSTRAINT chk_historial_justificacion_actualizacion CHECK (
        tipo_cambio != 'Actualizacion' OR 
        (justificacion IS NOT NULL AND LENGTH(justificacion) >= 50)
    ),
    CONSTRAINT chk_historial_firma_pqc CHECK (
        firma_pqc ? 'clasica' AND 
        firma_pqc ? 'pqc' AND 
        firma_pqc ? 'timestamp' AND 
        firma_pqc ? 'ltvArchiveRef'
    ),
    CONSTRAINT chk_historial_datos CHECK (
        (tipo_cambio = 'Vinculacion' AND datos_anteriores IS NULL) OR
        (tipo_cambio != 'Vinculacion' AND datos_anteriores IS NOT NULL)
    )
);

-- Índices
CREATE INDEX idx_historial_identificadores_equino_id 
    ON uma.historial_identificadores(equino_id);
CREATE INDEX idx_historial_identificadores_identificador_id 
    ON uma.historial_identificadores(identificador_id);
CREATE INDEX idx_historial_identificadores_fecha_cambio 
    ON uma.historial_identificadores(fecha_cambio DESC);
CREATE INDEX idx_historial_identificadores_tipo_cambio 
    ON uma.historial_identificadores(tipo_cambio);
CREATE INDEX idx_historial_identificadores_actor_did 
    ON uma.historial_identificadores(actor_did);
CREATE INDEX idx_historial_identificadores_datos_nuevos 
    ON uma.historial_identificadores USING GIN (datos_nuevos);
CREATE INDEX idx_historial_identificadores_equino_tipo_fecha 
    ON uma.historial_identificadores(equino_id, tipo_cambio, fecha_cambio DESC);

-- Triggers para prevenir modificaciones (append-only)
CREATE OR REPLACE FUNCTION uma.prevent_historial_identificadores_update()
RETURNS TRIGGER AS $$
BEGIN
    RAISE EXCEPTION 'No se permite modificar historial_identificadores. Tabla es append-only.';
    RETURN NULL;
END;
$$ language 'plpgsql';

CREATE TRIGGER historial_identificadores_no_update
    BEFORE UPDATE ON uma.historial_identificadores
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_historial_identificadores_update();

CREATE TRIGGER historial_identificadores_no_delete
    BEFORE DELETE ON uma.historial_identificadores
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_historial_identificadores_update();

-- RLS
ALTER TABLE uma.historial_identificadores ENABLE ROW LEVEL SECURITY;
CREATE POLICY historial_identificadores_tenant_isolation ON uma.historial_identificadores
    FOR ALL
    USING (equino_id IN (SELECT id FROM uma.equinos WHERE tenant_id = current_setting('app.current_tenant_id')::UUID));

-- Grants para solo insertar (append-only)
REVOKE UPDATE, DELETE ON uma.historial_identificadores FROM PUBLIC;
GRANT INSERT, SELECT ON uma.historial_identificadores TO uma_app_role;
```

### 4.4. Tabla Nueva: `uma.organismos_certificadores`

```sql
-- Tabla de catálogo de organismos certificadores
CREATE TABLE uma.organismos_certificadores (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    nombre VARCHAR(255) NOT NULL,
    tipo uma.organismo_certificador_enum NOT NULL,
    pais CHAR(3) NOT NULL,
    api_endpoint TEXT,
    api_version VARCHAR(50),
    api_key_ref VARCHAR(255),
    activo BOOLEAN NOT NULL DEFAULT TRUE,
    fecha_ultima_verificacion TIMESTAMPTZ,
    circuit_breaker_estado VARCHAR(20) DEFAULT 'CLOSED',
    circuit_breaker_failure_count INTEGER DEFAULT 0,
    circuit_breaker_last_failure TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    CONSTRAINT chk_organismos_pais CHECK (pais ~ '^[A-Z]{3}$'),
    CONSTRAINT chk_organismos_fechas CHECK (
        fecha_ultima_verificacion IS NULL OR fecha_ultima_verificacion <= NOW()
    ),
    CONSTRAINT chk_organismos_circuit_breaker CHECK (
        circuit_breaker_estado IN ('CLOSED', 'OPEN', 'HALF_OPEN')
    ),
    CONSTRAINT uk_organismos_nombre_tipo UNIQUE (nombre, tipo)
);

-- Índices
CREATE INDEX idx_organismos_tipo ON uma.organismos_certificadores(tipo);
CREATE INDEX idx_organismos_pais ON uma.organismos_certificadores(pais);
CREATE INDEX idx_organismos_activo ON uma.organismos_certificadores(activo);
CREATE INDEX idx_organismos_circuit_breaker ON uma.organismos_certificadores(circuit_breaker_estado);

-- Trigger para updated_at
CREATE TRIGGER organismos_updated_at
    BEFORE UPDATE ON uma.organismos_certificadores
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_identificadores_updated_at();

-- Datos iniciales
INSERT INTO uma.organismos_certificadores (nombre, tipo, pais, api_endpoint, api_version) VALUES
    ('SENASA', 'SENASA', 'ARG', 'https://api.senasa.gov.ar/v1', '1.0'),
    ('Stud Book Argentino', 'StudBook', 'ARG', 'https://api.studbook.org.ar/v1', '1.0'),
    ('FEI', 'FEI', 'SUI', 'https://api.fei.org/v1', '1.0'),
    ('Stud Book Brasilero', 'StudBook', 'BRA', 'https://api.studbook.org.br/v1', '1.0'),
    ('Stud Book Uruguayo', 'StudBook', 'URY', 'https://api.studbook.org.uy/v1', '1.0');

-- RLS
ALTER TABLE uma.organismos_certificadores ENABLE ROW LEVEL SECURITY;
CREATE POLICY organismos_public_read ON uma.organismos_certificadores
    FOR SELECT
    USING (TRUE);

-- Grants
GRANT SELECT ON uma.organismos_certificadores TO PUBLIC;
GRANT INSERT, UPDATE ON uma.organismos_certificadores TO uma_admin_role;
```

### 4.5. Tabla Nueva: `uma.alertas_reverificacion`

```sql
-- Tabla de alertas programadas para re-verificación automática
CREATE TABLE uma.alertas_reverificacion (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    identificador_id UUID NOT NULL REFERENCES uma.identificadores(id) ON DELETE CASCADE,
    equino_id UUID NOT NULL REFERENCES uma.equinos(id) ON DELETE CASCADE,
    fecha_programada TIMESTAMPTZ NOT NULL,
    fecha_ejecucion TIMESTAMPTZ,
    estado uma.estado_alerta_enum NOT NULL DEFAULT 'Pendiente',
    resultado uma.resultado_reverificacion_enum,
    reintentos INTEGER NOT NULL DEFAULT 0,
    max_reintentos INTEGER NOT NULL DEFAULT 3,
    error_message TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    CONSTRAINT chk_alertas_fechas CHECK (
        fecha_programada > NOW() AND
        (fecha_ejecucion IS NULL OR fecha_ejecucion >= fecha_programada)
    ),
    CONSTRAINT chk_alertas_resultado CHECK (
        (estado = 'Ejecutada' AND resultado IS NOT NULL) OR
        (estado != 'Ejecutada' AND resultado IS NULL)
    ),
    CONSTRAINT chk_alertas_reintentos CHECK (
        reintentos >= 0 AND reintentos <= max_reintentos
    )
);

-- Índices
CREATE INDEX idx_alertas_reverificacion_identificador_id 
    ON uma.alertas_reverificacion(identificador_id);
CREATE INDEX idx_alertas_reverificacion_equino_id 
    ON uma.alertas_reverificacion(equino_id);
CREATE INDEX idx_alertas_reverificacion_fecha_programada 
    ON uma.alertas_reverificacion(fecha_programada) 
    WHERE estado = 'Pendiente';
CREATE INDEX idx_alertas_reverificacion_estado 
    ON uma.alertas_reverificacion(estado);
CREATE INDEX idx_alertas_reverificacion_pendientes_ejecucion 
    ON uma.alertas_reverificacion(fecha_programada) 
    WHERE estado = 'Pendiente' AND fecha_programada <= NOW();

-- Trigger para updated_at
CREATE TRIGGER alertas_reverificacion_updated_at
    BEFORE UPDATE ON uma.alertas_reverificacion
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_identificadores_updated_at();

-- Función para ejecutar alertas pendientes
CREATE OR REPLACE FUNCTION uma.ejecutar_alertas_reverificacion_pendientes()
RETURNS INTEGER AS $$
DECLARE
    v_count INTEGER;
BEGIN
    UPDATE uma.alertas_reverificacion
    SET 
        estado = 'Ejecutada',
        fecha_ejecucion = NOW()
    WHERE 
        estado = 'Pendiente' 
        AND fecha_programada <= NOW();
    
    GET DIAGNOSTICS v_count = ROW_COUNT;
    RETURN v_count;
END;
$$ language 'plpgsql';

-- RLS
ALTER TABLE uma.alertas_reverificacion ENABLE ROW LEVEL SECURITY;
CREATE POLICY alertas_reverificacion_tenant_isolation ON uma.alertas_reverificacion
    FOR ALL
    USING (equino_id IN (SELECT id FROM uma.equinos WHERE tenant_id = current_setting('app.current_tenant_id')::UUID));

-- Grants
GRANT SELECT, INSERT, UPDATE ON uma.alertas_reverificacion TO uma_app_role;
GRANT SELECT, INSERT, UPDATE ON uma.alertas_reverificacion TO uma_scheduler_role;
```

### 4.6. Tabla Nueva: `uma.solicitudes_reverificacion`

```sql
-- Tabla de solicitudes de re-verificación on-demand
CREATE TABLE uma.solicitudes_reverificacion (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    identificador_id UUID NOT NULL REFERENCES uma.identificadores(id) ON DELETE CASCADE,
    equino_id UUID NOT NULL REFERENCES uma.equinos(id) ON DELETE CASCADE,
    tipo uma.tipo_solicitud_reverificacion_enum NOT NULL,
    actor_did VARCHAR(255) NOT NULL,
    fecha_solicitud TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    fecha_procesamiento TIMESTAMPTZ,
    estado uma.estado_solicitud_enum NOT NULL DEFAULT 'Pendiente',
    resultado uma.resultado_reverificacion_enum,
    metadata JSONB DEFAULT '{}',
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    CONSTRAINT chk_solicitudes_fechas CHECK (
        fecha_solicitud <= NOW() AND
        (fecha_procesamiento IS NULL OR fecha_procesamiento >= fecha_solicitud)
    ),
    CONSTRAINT chk_solicitudes_resultado CHECK (
        (estado = 'Procesada' AND resultado IS NOT NULL) OR
        (estado != 'Procesada' AND resultado IS NULL)
    )
);

-- Índices
CREATE INDEX idx_solicitudes_reverificacion_identificador_id 
    ON uma.solicitudes_reverificacion(identificador_id);
CREATE INDEX idx_solicitudes_reverificacion_equino_id 
    ON uma.solicitudes_reverificacion(equino_id);
CREATE INDEX idx_solicitudes_reverificacion_actor_did 
    ON uma.solicitudes_reverificacion(actor_did);
CREATE INDEX idx_solicitudes_reverificacion_estado 
    ON uma.solicitudes_reverificacion(estado);
CREATE INDEX idx_solicitudes_reverificacion_tipo 
    ON uma.solicitudes_reverificacion(tipo);
CREATE INDEX idx_solicitudes_reverificacion_fecha_solicitud 
    ON uma.solicitudes_reverificacion(fecha_solicitud DESC);

-- Trigger para updated_at
CREATE TRIGGER solicitudes_reverificacion_updated_at
    BEFORE UPDATE ON uma.solicitudes_reverificacion
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_identificadores_updated_at();

-- RLS
ALTER TABLE uma.solicitudes_reverificacion ENABLE ROW LEVEL SECURITY;
CREATE POLICY solicitudes_reverificacion_tenant_isolation ON uma.solicitudes_reverificacion
    FOR ALL
    USING (equino_id IN (SELECT id FROM uma.equinos WHERE tenant_id = current_setting('app.current_tenant_id')::UUID));

-- Grants
GRANT SELECT, INSERT, UPDATE ON uma.solicitudes_reverificacion TO uma_app_role;
```

### 4.7. Actualización de Tabla Existente: `uma.equinos`

```sql
-- Actualización de tabla existente para soportar optimistic locking
-- (La tabla ya existe desde UC01/UC02/UC03)

-- Agregar constraint para validar estado Activo requerido para UC04
ALTER TABLE uma.equinos
ADD CONSTRAINT chk_equinos_estado_activo_para_identificadores CHECK (
    NOT EXISTS (
        SELECT 1 FROM uma.identificadores i 
        WHERE i.equino_id = equinos.id 
        AND i.deleted_at IS NULL
    ) OR estado_vital = 'Activo'
);

-- Índices adicionales para UC04
CREATE INDEX IF NOT EXISTS idx_equinos_estado_activo 
    ON uma.equinos(estado_vital) 
    WHERE estado_vital = 'Activo';

CREATE INDEX IF NOT EXISTS idx_equinos_tenant_estado_activo 
    ON uma.equinos(tenant_id, estado_vital) 
    WHERE estado_vital = 'Activo';
```

### 4.8. Vistas con Data Masking para Perfiles Públicos

```sql
-- Vista pública de identificadores (sin PII sensible)
CREATE VIEW uma.identificadores_public_profile AS
SELECT 
    i.id,
    i.equino_id,
    i.tipo,
    CASE 
        WHEN i.tipo = 'Microchip' THEN CONCAT(LEFT(i.valor, 3), '****', RIGHT(i.valor, 3))
        WHEN i.tipo = 'UELN' THEN i.valor
        WHEN i.tipo = 'RegistroSENASA' THEN i.valor
        WHEN i.tipo = 'RegistroFEI' THEN i.valor
        ELSE i.valor
    END AS valor_publico,
    i.estado_verificacion,
    oc.nombre AS organismo_certificador,
    i.fecha_vinculacion,
    i.fecha_verificacion,
    i.es_principal,
    i.activo
FROM uma.identificadores i
LEFT JOIN uma.organismos_certificadores oc ON i.organismo_certificador_id = oc.id
WHERE i.deleted_at IS NULL
  AND i.activo = TRUE
  AND i.equino_id IN (SELECT id FROM uma.equinos WHERE estado_vital = 'Activo');

-- Vista de auditoría para identificadores (con todos los detalles)
CREATE VIEW uma.identificadores_audit_view AS
SELECT 
    i.*,
    oc.nombre AS organismo_certificador_nombre,
    oc.tipo AS organismo_certificador_tipo,
    oc.api_endpoint AS organismo_api_endpoint,
    (SELECT COUNT(*) FROM uma.historial_identificadores h WHERE h.identificador_id = i.id) AS total_cambios,
    (SELECT COUNT(*) FROM uma.alertas_reverificacion a WHERE a.identificador_id = i.id) AS total_alertas,
    (SELECT COUNT(*) FROM uma.solicitudes_reverificacion s WHERE s.identificador_id = i.id) AS total_solicitudes,
    (SELECT h.tipo_cambio || ' (' || h.fecha_cambio || ')' 
     FROM uma.historial_identificadores h 
     WHERE h.identificador_id = i.id 
     ORDER BY h.fecha_cambio DESC LIMIT 1) AS ultimo_cambio
FROM uma.identificadores i
LEFT JOIN uma.organismos_certificadores oc ON i.organismo_certificador_id = oc.id;

-- Vista de re-verificaciones pendientes
CREATE VIEW uma.identificadores_pendientes_reverificacion AS
SELECT 
    i.id,
    i.equino_id,
    i.tipo,
    i.valor,
    i.estado_verificacion,
    i.fecha_verificacion,
    i.fecha_proxima_reverificacion,
    oc.nombre AS organismo_certificador,
    e.nombre AS equino_nombre,
    EXTRACT(DAY FROM NOW() - i.fecha_proxima_reverificacion) AS dias_vencidos
FROM uma.identificadores i
LEFT JOIN uma.organismos_certificadores oc ON i.organismo_certificador_id = oc.id
LEFT JOIN uma.equinos e ON i.equino_id = e.id
WHERE i.estado_verificacion IN ('Verificado', 'PendienteReVerificacion')
  AND i.fecha_proxima_reverificacion <= NOW()
  AND i.deleted_at IS NULL
  AND i.activo = TRUE;

-- Grants
GRANT SELECT ON uma.identificadores_public_profile TO PUBLIC;
GRANT SELECT ON uma.identificadores_audit_view TO uma_audit_role;
GRANT SELECT ON uma.identificadores_pendientes_reverificacion TO uma_app_role;
```

---

## 5. Modelo de Datos para APIs (JSON Schemas)

### 5.1. Request Schema: `VincularIdentificadorRequest`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "VincularIdentificadorRequest",
  "type": "object",
  "required": ["tipo", "valor"],
  "properties": {
    "tipo": {
      "type": "string",
      "enum": ["Microchip", "UELN", "RegistroSENASA", "RegistroFEI", "RegistroStudBook", "NombreRegistrado", "Tattoo", "Otro"],
      "description": "Tipo de identificador"
    },
    "valor": {
      "type": "string",
      "description": "Valor del identificador según formato del tipo",
      "minLength": 1,
      "maxLength": 255
    },
    "organismo_certificador": {
      "type": "string",
      "description": "Nombre del organismo certificador",
      "maxLength": 255
    },
    "es_principal": {
      "type": "boolean",
      "description": "Si es el identificador principal",
      "default": false
    },
    "metadata": {
      "type": "object",
      "description": "Metadatos adicionales específicos del tipo",
      "additionalProperties": true
    }
  },
  "allOf": [
    {
      "if": {
        "properties": { "tipo": { "const": "Microchip" } }
      },
      "then": {
        "properties": {
          "valor": {
            "pattern": "^[0-9]{15}$",
            "description": "15 dígitos numéricos (ISO 11784/11785)"
          }
        }
      }
    },
    {
      "if": {
        "properties": { "tipo": { "const": "UELN" } }
      },
      "then": {
        "properties": {
          "valor": {
            "pattern": "^[A-Z]{3}[A-Z0-9]{3}[0-9]{9}$",
            "description": "15 caracteres [País 3][Raza 3][Serial 9]"
          }
        }
      }
    },
    {
      "if": {
        "properties": { "tipo": { "const": "RegistroSENASA" } }
      },
      "then": {
        "properties": {
          "valor": {
            "pattern": "^SEN-[0-9]{4}-[0-9]{5}$",
            "description": "SEN-YYYY-NNNNN"
          }
        }
      }
    },
    {
      "if": {
        "properties": { "tipo": { "const": "RegistroFEI" } }
      },
      "then": {
        "properties": {
          "valor": {
            "pattern": "^FEI-[A-Z]{3}-[0-9]{5}$",
            "description": "FEI-XXX-NNNNN"
          }
        }
      }
    }
  ],
  "additionalProperties": false
}
```

### 5.2. Request Schema: `ActualizarIdentificadorRequest`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "ActualizarIdentificadorRequest",
  "type": "object",
  "required": ["justificacion"],
  "properties": {
    "organismo_certificador": {
      "type": "string",
      "description": "Nuevo organismo certificador",
      "maxLength": 255
    },
    "metadata": {
      "type": "object",
      "description": "Nuevos metadatos",
      "additionalProperties": true
    },
    "es_principal": {
      "type": "boolean",
      "description": "Nuevo estado principal"
    },
    "justificacion": {
      "type": "string",
      "description": "Justificación de la actualización (mínimo 50 caracteres)",
      "minLength": 50,
      "maxLength": 2000
    },
    "version": {
      "type": "integer",
      "description": "Versión actual del identificador (optimistic locking)",
      "minimum": 0
    }
  },
  "additionalProperties": false
}
```

### 5.3. Request Schema: `DesvincularIdentificadorRequest`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "DesvincularIdentificadorRequest",
  "type": "object",
  "required": ["justificacion", "motivo"],
  "properties": {
    "justificacion": {
      "type": "string",
      "description": "Justificación de la desvinculación (mínimo 50 caracteres)",
      "minLength": 50,
      "maxLength": 5000
    },
    "motivo": {
      "type": "string",
      "enum": ["ErrorVinculacion", "IdentificadorObsoleto", "DuplicadoDetectado", "SolicitadoPropietario", "OrdenJudicial", "Otro"],
      "description": "Motivo de la desvinculación"
    },
    "version": {
      "type": "integer",
      "description": "Versión actual del identificador (optimistic locking)",
      "minimum": 0
    }
  },
  "additionalProperties": false
}
```

### 5.4. Response Schema: `IdentificadorResponse`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "IdentificadorResponse",
  "type": "object",
  "required": ["id", "equino_id", "tipo", "valor", "estado_verificacion", "fecha_vinculacion", "version"],
  "properties": {
    "id": {
      "type": "string",
      "format": "uuid",
      "description": "ID único del identificador"
    },
    "equino_id": {
      "type": "string",
      "format": "uuid",
      "description": "ID del equino asociado"
    },
    "tipo": {
      "type": "string",
      "enum": ["Microchip", "UELN", "RegistroSENASA", "RegistroFEI", "RegistroStudBook", "NombreRegistrado", "Tattoo", "Otro"]
    },
    "valor": {
      "type": "string",
      "description": "Valor del identificador"
    },
    "estado_verificacion": {
      "type": "string",
      "enum": ["Pendiente", "Verificado", "VerificacionFallida", "PendienteReVerificacion", "ReVerificacionFallida", "Desvinculado"]
    },
    "organismo_certificador": {
      "type": "object",
      "properties": {
        "id": { "type": "string", "format": "uuid" },
        "nombre": { "type": "string" },
        "tipo": { "type": "string" },
        "pais": { "type": "string" }
      },
      "description": "Organismo certificador (si aplica)"
    },
    "fecha_vinculacion": {
      "type": "string",
      "format": "date-time"
    },
    "fecha_verificacion": {
      "type": "string",
      "format": "date-time",
      "description": "Fecha de última verificación (si aplica)"
    },
    "fecha_proxima_reverificacion": {
      "type": "string",
      "format": "date-time",
      "description": "Fecha de próxima re-verificación programada (si aplica)"
    },
    "es_principal": {
      "type": "boolean"
    },
    "metadata": {
      "type": "object",
      "description": "Metadatos adicionales"
    },
    "version": {
      "type": "integer",
      "minimum": 0,
      "description": "Versión actual (optimistic locking)"
    },
    "activo": {
      "type": "boolean"
    },
    "deleted_at": {
      "type": "string",
      "format": "date-time",
      "description": "Fecha de desvinculación (si aplica)"
    },
    "created_at": {
      "type": "string",
      "format": "date-time"
    },
    "updated_at": {
      "type": "string",
      "format": "date-time"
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
  "required": ["entries", "total", "pagination"],
  "properties": {
    "entries": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["id", "identificador_id", "tipo_cambio", "datos_nuevos", "actor_did", "fecha_cambio"],
        "properties": {
          "id": { "type": "string", "format": "uuid" },
          "identificador_id": { "type": "string", "format": "uuid" },
          "tipo_cambio": { 
            "type": "string",
            "enum": ["Vinculacion", "Verificacion", "Actualizacion", "Desvinculacion", "ReVerificacion", "CambioEstado"]
          },
          "datos_anteriores": { "type": "object" },
          "datos_nuevos": { "type": "object" },
          "justificacion": { "type": "string" },
          "actor_did": { "type": "string", "pattern": "^did:hayate:" },
          "fecha_cambio": { "type": "string", "format": "date-time" },
          "firma_pqc": {
            "type": "object",
            "properties": {
              "clasica": { "type": "string" },
              "pqc": { "type": "string" },
              "timestamp": { "type": "string", "format": "date-time" },
              "ltv_archive_ref": { "type": "string" }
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

### 6.1. Schema: `IdentificadorVinculado`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "IdentificadorVinculado",
  "type": "object",
  "required": ["specversion", "type", "source", "id", "time", "datacontenttype", "data"],
  "properties": {
    "specversion": { "type": "string", "const": "1.0" },
    "type": { "type": "string", "const": "com.hayate.uma.identificador.vinculado" },
    "source": { "type": "string", "format": "uri-reference" },
    "id": { "type": "string", "format": "uuid" },
    "time": { "type": "string", "format": "date-time" },
    "datacontenttype": { "type": "string", "const": "application/json" },
    "tenantid": { "type": "string", "format": "uuid" },
    "actorid": { "type": "string", "pattern": "^did:hayate:" },
    "epic": { "type": "string", "const": "UMA" },
    "motor": { "type": "string", "const": "UMA" },
    "aggregate_type": { "type": "string", "const": "Identificador" },
    "aggregate_id": { "type": "string", "format": "uuid" },
    "event_version": { "type": "string", "const": "1.0" },
    "idempotency_key": { "type": "string", "format": "uuid" },
    "correlation_id": { "type": "string", "format": "uuid" },
    "data": {
      "type": "object",
      "required": ["equino_id", "identificador_id", "tipo", "valor", "fecha_vinculacion", "tenant_id", "actor_id", "timestamp"],
      "properties": {
        "equino_id": { "type": "string", "format": "uuid" },
        "identificador_id": { "type": "string", "format": "uuid" },
        "tipo": { "type": "string", "enum": ["Microchip", "UELN", "RegistroSENASA", "RegistroFEI", "RegistroStudBook", "NombreRegistrado", "Tattoo", "Otro"] },
        "valor": { "type": "string" },
        "organismo_certificador": { "type": "string" },
        "estado_verificacion_inicial": { "type": "string", "enum": ["Pendiente", "Verificado"] },
        "fecha_vinculacion": { "type": "string", "format": "date-time" },
        "tenant_id": { "type": "string", "format": "uuid" },
        "actor_id": { "type": "string", "pattern": "^did:hayate:" },
        "timestamp": { "type": "string", "format": "date-time" }
      }
    }
  }
}
```

### 6.2. Schema: `IdentificadorVerificado`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "IdentificadorVerificado",
  "type": "object",
  "required": ["specversion", "type", "source", "id", "time", "datacontenttype", "data"],
  "properties": {
    "specversion": { "type": "string", "const": "1.0" },
    "type": { "type": "string", "const": "com.hayate.uma.identificador.verificado" },
    "source": { "type": "string", "format": "uri-reference" },
    "id": { "type": "string", "format": "uuid" },
    "time": { "type": "string", "format": "date-time" },
    "datacontenttype": { "type": "string", "const": "application/json" },
    "data": {
      "type": "object",
      "required": ["equino_id", "identificador_id", "organismo", "fecha_verificacion", "fecha_proxima_reverificacion", "actor_id", "timestamp"],
      "properties": {
        "equino_id": { "type": "string", "format": "uuid" },
        "identificador_id": { "type": "string", "format": "uuid" },
        "organismo": {
          "type": "object",
          "properties": {
            "id": { "type": "string", "format": "uuid" },
            "nombre": { "type": "string" },
            "tipo": { "type": "string" },
            "pais": { "type": "string" }
          }
        },
        "fecha_verificacion": { "type": "string", "format": "date-time" },
        "fecha_proxima_reverificacion": { "type": "string", "format": "date-time" },
        "actor_id": { "type": "string", "pattern": "^did:hayate:" },
        "timestamp": { "type": "string", "format": "date-time" }
      }
    }
  }
}
```

### 6.3. Schema: `IdentificadorActualizado`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "IdentificadorActualizado",
  "type": "object",
  "required": ["specversion", "type", "source", "id", "time", "datacontenttype", "data"],
  "properties": {
    "specversion": { "type": "string", "const": "1.0" },
    "type": { "type": "string", "const": "com.hayate.uma.identificador.actualizado" },
    "source": { "type": "string", "format": "uri-reference" },
    "id": { "type": "string", "format": "uuid" },
    "time": { "type": "string", "format": "date-time" },
    "datacontenttype": { "type": "string", "const": "application/json" },
    "data": {
      "type": "object",
      "required": ["equino_id", "identificador_id", "campos_actualizados", "datos_anteriores", "datos_nuevos", "justificacion", "version_anterior", "version_nueva", "actor_id", "timestamp"],
      "properties": {
        "equino_id": { "type": "string", "format": "uuid" },
        "identificador_id": { "type": "string", "format": "uuid" },
        "campos_actualizados": {
          "type": "array",
          "items": { "type": "string", "enum": ["organismo_certificador", "metadata", "es_principal"] }
        },
        "datos_anteriores": { "type": "object" },
        "datos_nuevos": { "type": "object" },
        "justificacion": { "type": "string", "minLength": 50 },
        "version_anterior": { "type": "integer" },
        "version_nueva": { "type": "integer" },
        "actor_id": { "type": "string", "pattern": "^did:hayate:" },
        "timestamp": { "type": "string", "format": "date-time" }
      }
    }
  }
}
```

### 6.4. Schema: `IdentificadorDesvinculado`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "IdentificadorDesvinculado",
  "type": "object",
  "required": ["specversion", "type", "source", "id", "time", "datacontenttype", "data"],
  "properties": {
    "specversion": { "type": "string", "const": "1.0" },
    "type": { "type": "string", "const": "com.hayate.uma.identificador.desvinculado" },
    "source": { "type": "string", "format": "uri-reference" },
    "id": { "type": "string", "format": "uuid" },
    "time": { "type": "string", "format": "date-time" },
    "datacontenttype": { "type": "string", "const": "application/json" },
    "data": {
      "type": "object",
      "required": ["equino_id", "identificador_id", "tipo", "valor", "motivo", "justificacion", "version_anterior", "actor_id", "timestamp"],
      "properties": {
        "equino_id": { "type": "string", "format": "uuid" },
        "identificador_id": { "type": "string", "format": "uuid" },
        "tipo": { "type": "string" },
        "valor": { "type": "string" },
        "motivo": { "type": "string", "enum": ["ErrorVinculacion", "IdentificadorObsoleto", "DuplicadoDetectado", "SolicitadoPropietario", "OrdenJudicial", "Otro"] },
        "justificacion": { "type": "string", "minLength": 50 },
        "version_anterior": { "type": "integer" },
        "organismo_certificador": { "type": "string" },
        "fecha_vinculacion_original": { "type": "string", "format": "date-time" },
        "actor_id": { "type": "string", "pattern": "^did:hayate:" },
        "timestamp": { "type": "string", "format": "date-time" }
      }
    }
  }
}
```

### 6.5. Schema: `IdentificadorReVerificado`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "IdentificadorReVerificado",
  "type": "object",
  "required": ["specversion", "type", "source", "id", "time", "datacontenttype", "data"],
  "properties": {
    "specversion": { "type": "string", "const": "1.0" },
    "type": { "type": "string", "const": "com.hayate.uma.identificador.reverificado" },
    "source": { "type": "string", "format": "uri-reference" },
    "id": { "type": "string", "format": "uuid" },
    "time": { "type": "string", "format": "date-time" },
    "datacontenttype": { "type": "string", "const": "application/json" },
    "data": {
      "type": "object",
      "required": ["equino_id", "identificador_id", "tipo_solicitud", "resultado", "fecha_reverificacion", "fecha_proxima_reverificacion", "actor_id", "timestamp"],
      "properties": {
        "equino_id": { "type": "string", "format": "uuid" },
        "identificador_id": { "type": "string", "format": "uuid" },
        "tipo_solicitud": { "type": "string", "enum": ["Automatica", "Manual", "Regulatoria"] },
        "resultado": { "type": "string", "enum": ["Exitoso", "Fallido", "OrganismoNoDisponible", "Timeout", "ErrorTecnico"] },
        "organismo": {
          "type": "object",
          "properties": {
            "id": { "type": "string", "format": "uuid" },
            "nombre": { "type": "string" },
            "tipo": { "type": "string" }
          }
        },
        "fecha_reverificacion": { "type": "string", "format": "date-time" },
        "fecha_proxima_reverificacion": { "type": "string", "format": "date-time" },
        "solicitud_id": { "type": "string", "format": "uuid" },
        "alerta_id": { "type": "string", "format": "uuid" },
        "actor_id": { "type": "string", "pattern": "^did:hayate:" },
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
| `identificador:{id}` | String (JSON) | 300s | Cache de identificador completo | `identificador:550e8400-...` |
| `identificador:equino:{equino_id}` | Set | 300s | IDs de identificadores por equino | `identificador:equino:550e8400-...` |
| `identificador:tipo_valor:{tipo}:{valor}` | String (UUID) | 600s | Cache de unicidad global | `identificador:tipo_valor:Microchip:032123456789012` |
| `identificador:version:{id}` | String (Integer) | 60s | Cache de versión actual | `identificador:version:550e8400-...` |
| `reverificacion:pending:{identificador_id}` | String (JSON) | 86400s | Flag de verificación pendiente | `reverificacion:pending:550e8400-...` |
| `reverificacion:job:lock` | String | 300s | Lock distribuido para job de re-verificación | `reverificacion:job:lock` |
| `regulatory:senasa:{microchip}` | String (JSON) | 86400s | Cache de validación SENASA | `regulatory:senasa:032123456789012` |
| `regulatory:studbook:{ueln}` | String (JSON) | 86400s | Cache de validación Stud Book | `regulatory:studbook:ARG001234567890` |
| `regulatory:fei:{registro}` | String (JSON) | 86400s | Cache de validación FEI | `regulatory:fei:FEI-ARG-12345` |
| `circuit_breaker:{organismo}` | String (JSON) | 60s | Estado del circuit breaker | `circuit_breaker:SENASA` |
| `uma05:duplicate:{tipo}:{valor}` | String (JSON) | 3600s | Cache de detección de duplicados fuzzy | `uma05:duplicate:Microchip:032123456789012` |
| `historial:equino:{equino_id}:count` | String (Integer) | 60s | Contador de entradas de historial | `historial:equino:550e8400-...:count` |
| `rate_limit:{tenant}:identificadores` | String (Integer) | 60s | Rate limiting counter | `rate_limit:tenant-123:identificadores` |
| `optimistic_lock:{identificador_id}` | String (Integer) | 30s | Lock temporal para optimistic locking | `optimistic_lock:550e8400-...` |

### 7.2. Ejemplo de Estructura JSON en Cache

```json
{
  "key": "identificador:550e8400-e29b-41d4-a716-446655440000",
  "value": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "equino_id": "660e8400-e29b-41d4-a716-446655440001",
    "tipo": "Microchip",
    "valor": "032123456789012",
    "estado_verificacion": "Verificado",
    "organismo_certificador": {
      "id": "org-senasa-uuid",
      "nombre": "SENASA",
      "tipo": "SENASA",
      "pais": "ARG"
    },
    "fecha_vinculacion": "2026-09-10T14:30:00Z",
    "fecha_verificacion": "2026-09-10T14:35:00Z",
    "fecha_proxima_reverificacion": "2027-09-10T14:35:00Z",
    "es_principal": true,
    "metadata": {
      "ubicacion_implante": "Cuello izquierdo",
      "veterinario": "Dr. Carlos Pérez"
    },
    "version": 2,
    "activo": true,
    "deleted_at": null,
    "created_at": "2026-09-10T14:30:00Z",
    "updated_at": "2026-09-10T14:35:00Z"
  },
  "ttl": 300
}
```

### 7.3. Estrategia de Invalidación de Cache

| Evento | Keys a Invalidar | Trigger |
|--------|------------------|---------|
| **Vinculación de identificador** | `identificador:{id}`, `identificador:equino:{equino_id}`, `identificador:tipo_valor:{tipo}:{valor}`, `historial:equino:{equino_id}:count` | POST /v1/equinos/{id}/identificadores |
| **Verificación de identificador** | `identificador:{id}`, `identificador:version:{id}`, `regulatory:{organismo}:{valor}` | POST /v1/equinos/{id}/identificadores/{id}/verify |
| **Actualización de identificador** | `identificador:{id}`, `identificador:version:{id}`, `historial:equino:{equino_id}:count` | PATCH /v1/equinos/{id}/identificadores/{id} |
| **Desvinculación de identificador** | `identificador:{id}`, `identificador:equino:{equino_id}`, `identificador:tipo_valor:{tipo}:{valor}`, `historial:equino:{equino_id}:count` | DELETE /v1/equinos/{id}/identificadores/{id} |
| **Re-verificación exitosa** | `identificador:{id}`, `identificador:version:{id}`, `reverificacion:pending:{id}`, `regulatory:{organismo}:{valor}` | ReVerifyingManager |
| **Re-verificación fallida** | `identificador:{id}`, `identificador:version:{id}` | ReVerifyingManager |
| **Fallback regulatorio** | `reverificacion:pending:{id}`, `regulatory:{organismo}:{valor}` | SENASAValidator/StudBookValidator/FEIValidator |
| **Circuit breaker activado** | `circuit_breaker:{organismo}` | Cualquier validator regulatorio |
| **Detección de duplicados** | `uma05:duplicate:{tipo}:{valor}` | DuplicateDetector |

### 7.4. Circuit Breaker State en Redis

```json
{
  "key": "circuit_breaker:SENASA",
  "value": {
    "state": "OPEN",
    "failure_count": 7,
    "last_failure": "2026-12-16T14:30:00Z",
    "opened_at": "2026-12-16T14:30:05Z",
    "threshold": 5,
    "timeout_ms": 30000,
    "reset_timeout_ms": 60000
  },
  "ttl": 60
}
```

---

## 8. Modelo de Datos para Storage (S3 WORM)

### 8.1. Estructura de Buckets y Objetos

**Bucket Principal:** `hayate-worm-uma-identificadores`

**Estructura de Keys:**

```
s3://hayate-worm-uma-identificadores/
├── {tenant_id}/
│   └── {equino_id}/
│       └── identificadores/
│           └── {identificador_id}/
│               ├── vinculacion/
│               │   └── {fecha_vinculacion}_{actor_did}.json
│               ├── verificacion/
│               │   └── {fecha_verificacion}_{organismo}.json
│               ├── actualizacion/
│               │   └── {fecha_actualizacion}_{actor_did}_v{version}.json
│               ├── desvinculacion/
│               │   └── {fecha_desvinculacion}_{actor_did}.json
│               └── reverificacion/
│                   └── {fecha_reverificacion}_{tipo}_{resultado}.json
├── {tenant_id}/
│   └── {equino_id}/
│       └── historial/
│           └── export/
│               ├── {fecha_export}_json.json
│               └── {fecha_export}_pdf.pdf
├── _ltv_archives/
│   └── {year}/
│       └── {month}/
│           └── {ltv_archive_id}.json
└── _system/
    └── {config, logs, etc.}
```

**Ejemplo de Key:**

```
s3://hayate-worm-uma-identificadores/tenant-123-uuid/550e8400-e29b-41d4-a716-446655440000/identificadores/660e8400-e29b-41d4-a716-446655440001/vinculacion/20261216T143000Z_did:hayate:coordinador-456.json
```

### 8.2. Metadata de Objetos S3

| Metadata Key | Descripción | Ejemplo |
|--------------|-------------|---------|
| `x-amz-meta-equino-id` | ID del equino | `550e8400-e29b-41d4-a716-446655440000` |
| `x-amz-meta-identificador-id` | ID del identificador | `660e8400-e29b-41d4-a716-446655440001` |
| `x-amz-meta-tenant-id` | ID del tenant | `tenant-123-uuid` |
| `x-amz-meta-tipo-identificador` | Tipo de identificador | `Microchip` |
| `x-amz-meta-valor-identificador` | Valor del identificador | `032123456789012` |
| `x-amz-meta-tipo-cambio` | Tipo de cambio en historial | `Vinculacion` |
| `x-amz-meta-actor-did` | DID del actor | `did:hayate:coordinador-456` |
| `x-amz-meta-estado-verificacion` | Estado de verificación | `Verificado` |
| `x-amz-meta-organismo-certificador` | Organismo certificador | `SENASA` |
| `x-amz-meta-version` | Versión del identificador | `2` |
| `x-amz-meta-justificacion` | Justificación del cambio | Hash SHA-256 de la justificación |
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
        "arn:aws:s3:::hayate-worm-uma-identificadores",
        "arn:aws:s3:::hayate-worm-uma-identificadores/*"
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
      "Resource": "arn:aws:s3:::hayate-worm-uma-identificadores/*",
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
      "Resource": "arn:aws:s3:::hayate-worm-uma-identificadores/*",
      "Condition": {
        "DateLessThan": {
          "s3:x-amz-object-lock-retain-until-date": "2046-12-31T23:59:59Z"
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
-- Ejemplo de particionamiento para uma.identificadores
CREATE TABLE uma.identificadores (
    -- ... columnas ...
) PARTITION BY LIST (equino_id);

-- Particiones automáticas basadas en equino_id
-- (Se crea una partición por cada equino)

-- Particionamiento por fecha para historial
CREATE TABLE uma.historial_identificadores (
    -- ... columnas ...
) PARTITION BY RANGE (fecha_cambio);

-- Particiones mensuales para historial
CREATE TABLE uma.historial_identificadores_y2026m01 PARTITION OF uma.historial_identificadores
    FOR VALUES FROM ('2026-01-01') TO ('2026-02-01');
CREATE TABLE uma.historial_identificadores_y2026m02 PARTITION OF uma.historial_identificadores
    FOR VALUES FROM ('2026-02-01') TO ('2026-03-01');
-- ... etc.
```

**Beneficios:**
- Queries por tenant son más rápidas (partition pruning)
- Backups por tenant son posibles
- Archiving de datos antiguos es más fácil
- Aislamiento de datos para compliance

### 9.2. Estrategias de Escalabilidad

| Estrategia | Descripción | Aplicación en UC04 |
|------------|-------------|-------------------|
| **Read Replicas** | Réplicas de lectura para queries | Consultas de historial y perfiles públicos |
| **Connection Pooling** | PgBouncer para manejar conexiones | API Gateway → PostgreSQL |
| **Sharding** | Particionamiento horizontal por tenant | Multi-tenant architecture |
| **Caching** | Redis para datos frecuentes | Identificadores, validaciones regulatorias, circuit breakers |
| **Archiving** | Mover datos antiguos a cold storage | Historial > 2 años |
| **Event Sourcing** | Event Store para audit trail | KIZUSHI WORM |
| **Batch Processing** | Procesamiento batch para re-verificación | Job Scheduler |

### 9.3. Estrategia de Archiving

| Tipo de Dato | Retención Activa | Archivado | Eliminación |
|--------------|------------------|-----------|-------------|
| **Identificadores activos** | Permanente | N/A | Nunca (soft delete) |
| **Identificadores desvinculados** | 2 años | 10 años | Auto |
| **Historial de identificadores** | 2 años | Permanente | Nunca (append-only) |
| **Alertas de re-verificación** | 1 año | 7 años | Auto |
| **Solicitudes de re-verificación** | 1 año | 7 años | Auto |
| **Organismos certificadores** | Permanente | N/A | Nunca |
| **Documentos en S3 WORM** | Permanente | N/A | Nunca |
| **LTV Archives** | Permanente | N/A | Nunca |
| **Logs de auditoría** | 1 año | 7 años | Auto |
| **Cache Redis** | 5 minutos | N/A | Auto (TTL) |
| **Eventos Kafka** | 30 días | N/A | Auto (retention policy) |

---

## 10. Data Lineage y Trazabilidad

### 10.1. Flujo de Datos

```plantuml
@startuml UC04_Data_Lineage
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Data Lineage — UC04: Gestionar Identificadores (疾風)

rectangle "📥 Fuentes de Datos" {
    rectangle "Coordinador\n(WebForm)" as Coord
    rectangle "Veterinario\n(WebForm)" as Vet
    rectangle "Propietario\n(Portal)" as Prop
    rectangle "SENASA API" as SENASA
    rectangle "Stud Book API" as StudBook
    rectangle "FEI API" as FEI
    rectangle "UMA-05\n(Duplicados)" as UMA05
    rectangle "Job Scheduler" as Scheduler
}

rectangle "🔄 Procesamiento" {
    rectangle "API Gateway\n(Validación)" as API
    rectangle "UMA Engine\n(CRUD)" as UMA
    rectangle "CRUD Managers\n(Link/Verify/Update/Unlink/ReVerify)" as CRUD
    rectangle "Regulatory Services\n(Validación)" as Reg
    rectangle "History Manager\n(Append-only)" as Hist
}

rectangle "📊 Almacenamiento" {
    database "PostgreSQL\n(Datos Maestros)" as PG
    database "Redis\n(Cache)" as Redis
    database "S3 WORM\n(Documentos)" as S3
    database "Kafka\n(Eventos)" as Kafka
    database "KIZUSHI\n(Audit Trail)" as KIZUSHI
}

rectangle "📤 Consumidores" {
    rectangle "OMOTE\n(Portal Público)" as OMOTE
    rectangle "VITA\n(Historia Clínica)" as VITA
    rectangle "MATCH\n(Adopción)" as MATCH
    rectangle "NOTIFY\n(Notificaciones)" as NOTIFY
    rectangle "SENASA\n(Notificación)" as SENASA_OUT
    rectangle "Stud Book\n(Notificación)" as StudBook_OUT
    rectangle "FEI\n(Notificación)" as FEI_OUT
}

Coord --> API : "Request vincular/actualizar/desvincular"
Vet --> API : "Request vincular/verificar"
Prop --> API : "Request actualizar"
Scheduler --> CRUD : "Trigger re-verificación"
API --> UMA : "Validated Command"
UMA --> CRUD : "CRUD operations"
CRUD --> Reg : "Validate identifiers"
Reg --> SENASA : "Validate microchip"
Reg --> StudBook : "Validate UELN"
Reg --> FEI : "Validate registro FEI"
SENASA --> Reg : "Validation result"
StudBook --> Reg : "Validation result"
FEI --> Reg : "Validation result"
CRUD --> UMA05 : "Detect duplicates"
UMA05 --> CRUD : "Duplicate detection result"
CRUD --> Hist : "Record changes"
CRUD --> PG : "INSERT/UPDATE identificadores, historial, alertas, solicitudes"
CRUD --> Redis : "Cache invalidation"
CRUD --> Kafka : "Publish Events"
Kafka --> KIZUSHI : "Seal with PQC"
Kafka --> OMOTE : "Consume Event"
Kafka --> VITA : "Consume Event"
Kafka --> MATCH : "Consume Event"
Kafka --> NOTIFY : "Consume Event"
Kafka --> SENASA_OUT : "Consume Event"
Kafka --> StudBook_OUT : "Consume Event"
Kafka --> FEI_OUT : "Consume Event"

@enduml
```

### 10.2. Matriz de Data Lineage

| Dato | Origen | Transformación | Destino | Retención | Sensibilidad |
|------|--------|----------------|---------|-----------|--------------|
| **Identificador Data** | Coordinador/Vet/Prop | Validación + CRUD | PostgreSQL, Redis | Permanente (soft delete) | 🟠 Restringido |
| **Historial de Cambios** | CRUD Managers | Append-only | PostgreSQL, KIZUSHI | Permanente | 🔴 Crítico |
| **Organismos Certificadores** | Catálogo inicial | Reference data | PostgreSQL | Permanente | 🟢 Público |
| **Alertas Re-verificación** | Job Scheduler | Programación | PostgreSQL | 7 años | 🟡 Confidencial |
| **Solicitudes Re-verificación** | Usuarios | On-demand | PostgreSQL | 7 años | 🟡 Confidencial |
| **Validaciones Regulatorias** | SENASA/Stud Book/FEI | API calls | PostgreSQL, Redis | 24h (cache) | 🟠 Restringido |
| **Detección Duplicados** | UMA-05 | ML processing | PostgreSQL, Redis | 1h (cache) | 🟠 Restringido |
| **Eventos de Dominio** | CRUD Managers | CloudEvents | Kafka, KIZUSHI | 30 días (Kafka), Permanente (KIZUSHI) | 🟠 Restringido |
| **LTV Archives** | KIZUSHI | PQC + LTV | S3 WORM | Permanente | 🔴 Crítico |
| **Exportaciones de Historial** | History Manager | JSON/PDF | S3 WORM | Permanente | 🔴 Crítico |

### 10.3. Consideraciones de Privacidad en Data Lineage

| Flujo | Datos Personales | Nivel | Controles |
|-------|------------------|-------|-----------|
| **Identificador → PostgreSQL** | Todos los datos del identificador | 🟠 Restringido | Encryption at rest, RLS |
| **Identificador → Redis** | Datos cacheados | 🟠 Restringido | TTL corto, no PII en logs |
| **Historial → PostgreSQL** | Todos los cambios | 🔴 Crítico | Append-only, access control |
| **Justificación → PostgreSQL** | Texto de justificación | 🔴 Crítico | PII encryption, access control |
| **Validaciones → SENASA/Stud Book/FEI** | Microchip, UELN, Registro | 🟠 Restringido | mTLS, payload signing |
| **Duplicados → UMA-05** | Datos del identificador | 🟠 Restringido | mTLS, minimal disclosure |
| **Eventos → Kafka** | Eventos de dominio | 🟠 Restringido | PII masking in logs |
| **Audit Trail → KIZUSHI** | Todos los cambios | 🔴 Crítico | PQC + LTV, WORM storage |
| **Identificador → OMOTE** | Perfil público | 🟢 Público | Publication Firewall |
| **Notificaciones → NOTIFY** | Email, teléfono | 🟡 Confidencial | Encryption, minimal disclosure |

---

## 11. Seguridad y Privacidad de Datos

### 11.1. Row Level Security (RLS)

**Políticas implementadas:**

```sql
-- RLS para identificadores
ALTER TABLE uma.identificadores ENABLE ROW LEVEL SECURITY;
CREATE POLICY identificadores_tenant_isolation ON uma.identificadores
    FOR ALL
    USING (equino_id IN (SELECT id FROM uma.equinos WHERE tenant_id = current_setting('app.current_tenant_id')::UUID))
    WITH CHECK (equino_id IN (SELECT id FROM uma.equinos WHERE tenant_id = current_setting('app.current_tenant_id')::UUID));

-- RLS para historial
ALTER TABLE uma.historial_identificadores ENABLE ROW LEVEL SECURITY;
CREATE POLICY historial_identificadores_tenant_isolation ON uma.historial_identificadores
    FOR ALL
    USING (equino_id IN (SELECT id FROM uma.equinos WHERE tenant_id = current_setting('app.current_tenant_id')::UUID));

-- RLS para organismos (lectura pública)
ALTER TABLE uma.organismos_certificadores ENABLE ROW LEVEL SECURITY;
CREATE POLICY organismos_public_read ON uma.organismos_certificadores
    FOR SELECT
    USING (TRUE);

-- RLS para alertas
ALTER TABLE uma.alertas_reverificacion ENABLE ROW LEVEL SECURITY;
CREATE POLICY alertas_reverificacion_tenant_isolation ON uma.alertas_reverificacion
    FOR ALL
    USING (equino_id IN (SELECT id FROM uma.equinos WHERE tenant_id = current_setting('app.current_tenant_id')::UUID));

-- RLS para solicitudes
ALTER TABLE uma.solicitudes_reverificacion ENABLE ROW LEVEL SECURITY;
CREATE POLICY solicitudes_reverificacion_tenant_isolation ON uma.solicitudes_reverificacion
    FOR ALL
    USING (equino_id IN (SELECT id FROM uma.equinos WHERE tenant_id = current_setting('app.current_tenant_id')::UUID));

-- Aplicar RLS forzado
ALTER TABLE uma.identificadores FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.historial_identificadores FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.alertas_reverificacion FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.solicitudes_reverificacion FORCE ROW LEVEL SECURITY;
```

### 11.2. Encriptación de Datos

| Tipo de Dato | Método de Encriptación | Clave | Ubicación |
|--------------|----------------------|-------|-----------|
| **PII en PostgreSQL** | AES-256-GCM (column-level) | KMS managed key | Server-side |
| **Justificaciones** | AES-256-GCM | KMS managed key | Server-side |
| **Documentos en S3** | SSE-S3 (server-side) | AWS managed key | S3 WORM |
| **Datos en tránsito** | TLS 1.3 | Certificate managed | Network |
| **Cache en Redis** | No encriptado (red privada) | — | Redis cluster |
| **Backups** | AES-256 | KMS managed key | S3 Glacier |
| **LTV Archives** | PQC signatures | HSM managed key | KIZUSHI WORM |

### 11.3. Data Masking para Perfiles Públicos

**Vista con masking:**

```sql
CREATE VIEW uma.identificadores_public_profile AS
SELECT 
    i.id,
    i.equino_id,
    i.tipo,
    -- Sanitización de valor según tipo
    CASE 
        WHEN i.tipo = 'Microchip' THEN CONCAT(LEFT(i.valor, 3), '****', RIGHT(i.valor, 3))
        WHEN i.tipo = 'UELN' THEN i.valor
        WHEN i.tipo = 'RegistroSENASA' THEN i.valor
        WHEN i.tipo = 'RegistroFEI' THEN i.valor
        ELSE i.valor
    END AS valor_publico,
    i.estado_verificacion,
    oc.nombre AS organismo_certificador,
    i.fecha_vinculacion,
    i.fecha_verificacion,
    i.es_principal,
    i.activo
FROM uma.identificadores i
LEFT JOIN uma.organismos_certificadores oc ON i.organismo_certificador_id = oc.id
WHERE i.deleted_at IS NULL
  AND i.activo = TRUE
  AND i.equino_id IN (SELECT id FROM uma.equinos WHERE estado_vital = 'Activo');

-- Grants para perfil público
GRANT SELECT ON uma.identificadores_public_profile TO PUBLIC;
REVOKE ALL ON uma.identificadores FROM PUBLIC;
REVOKE ALL ON uma.historial_identificadores FROM PUBLIC;
REVOKE ALL ON uma.alertas_reverificacion FROM PUBLIC;
REVOKE ALL ON uma.solicitudes_reverificacion FROM PUBLIC;
```

### 11.4. Políticas de Retención de Datos

| Tipo de Dato | Retención Activa | Archivado | Eliminación | Base Legal |
|--------------|------------------|-----------|-------------|------------|
| **Identificadores activos** | Permanente | N/A | Nunca (soft delete) | ISO 11784/11785, UELN |
| **Identificadores desvinculados** | 2 años | 10 años | Auto | Ley 14.346 |
| **Historial de cambios** | 2 años | Permanente | Nunca (append-only) | ISO 27001, SOC 2 |
| **Alertas de re-verificación** | 1 año | 7 años | Auto | Ley 25.326 |
| **Solicitudes de re-verificación** | 1 año | 7 años | Auto | Ley 25.326 |
| **Organismos certificadores** | Permanente | N/A | Nunca | Catálogo |
| **Documentos en S3** | Permanente | N/A | Nunca (WORM) | Ley 14.346, ISO 27001 |
| **LTV Archives** | Permanente | N/A | Nunca | RFC 3126 |
| **Justificaciones** | Permanente | N/A | Nunca | Ley 14.346 |
| **Logs de auditoría** | 1 año | 7 años | Auto | ISO 27001, SOC 2 |
| **Cache Redis** | 5 minutos | N/A | Auto (TTL) | Performance |
| **Eventos Kafka** | 30 días | N/A | Auto (retention policy) | Performance |
| **Consentimientos** | Permanente + 7 años post-revocación | 7 años | Auto | GDPR Art. 7, Ley 25.326 |

### 11.5. Controles de Privacidad Específicos de UC04

| Control | Implementación | Tabla/Campo Afectado |
|---------|----------------|---------------------|
| **Soft delete preservado** | Campos `deleted_at` + `activo` | `identificadores` |
| **Historial append-only** | Triggers de prevención | `historial_identificadores` |
| **Justificación protegida** | PII encryption, access control | `historial_identificadores.justificacion` |
| **Publication Firewall** | Vista con masking | `identificadores_public_profile` |
| **Optimistic locking** | Campo `version` | `identificadores.version` |
| **Circuit breaker state** | Redis cache | `circuit_breaker:{organismo}` |
| **Fallback regulatorio** | Flag en metadata | `identificadores.metadata.pending_verification` |
| **Data minimization** | Solo campos necesarios | Todos los campos opcionales |
| **Purpose limitation** | Consentimiento granular | HITO consent records |
| **Storage limitation** | Políticas automáticas | Retention policies |
| **Audit trail inmutable** | Append-only + PQC | `historial_identificadores`, KIZUSHI WORM |
| **Regulatory notifications** | Encryption in transit | SENASA, Stud Book, FEI APIs |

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
V11__create_identificadores_table.sql
V12__create_historial_identificadores_table.sql
V13__create_organismos_certificadores_table.sql
V14__create_alertas_reverificacion_table.sql
V15__create_solicitudes_reverificacion_table.sql
V16__add_rls_policies_uc04.sql
V17__add_append_only_triggers.sql
V18__add_optimistic_locking_triggers.sql
V19__add_state_transition_triggers.sql
V20__create_public_views_uc04.sql
V21__insert_initial_organismos.sql
```

### 12.2. Ejemplo de Migration Script

```sql
-- V11__create_identificadores_table.sql

-- Crear tabla principal de identificadores
CREATE TABLE uma.identificadores (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    equino_id UUID NOT NULL REFERENCES uma.equinos(id) ON DELETE CASCADE,
    tipo uma.tipo_identificador_enum NOT NULL,
    valor VARCHAR(255) NOT NULL,
    estado_verificacion uma.estado_verificacion_enum NOT NULL DEFAULT 'Pendiente',
    organismo_certificador_id UUID REFERENCES uma.organismos_certificadores(id),
    fecha_vinculacion TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    fecha_verificacion TIMESTAMPTZ,
    fecha_proxima_reverificacion TIMESTAMPTZ,
    es_principal BOOLEAN NOT NULL DEFAULT FALSE,
    metadata JSONB DEFAULT '{}',
    version INTEGER NOT NULL DEFAULT 1,
    activo BOOLEAN NOT NULL DEFAULT TRUE,
    deleted_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    CONSTRAINT chk_identificadores_valor_microchip CHECK (
        tipo != 'Microchip' OR (
            valor ~ '^[0-9]{15}$' AND 
            uma.validar_checksum_luhn(valor)
        )
    ),
    CONSTRAINT chk_identificadores_valor_ueln CHECK (
        tipo != 'UELN' OR 
        valor ~ '^[A-Z]{3}[A-Z0-9]{3}[0-9]{9}$'
    ),
    CONSTRAINT chk_identificadores_version CHECK (version >= 0),
    CONSTRAINT uk_identificadores_tipo_valor_activo UNIQUE (tipo, valor, equino_id)
);

-- Índices
CREATE UNIQUE INDEX idx_identificadores_tipo_valor_global 
    ON uma.identificadores(tipo, valor) 
    WHERE deleted_at IS NULL;
CREATE INDEX idx_identificadores_equino_id ON uma.identificadores(equino_id);
CREATE INDEX idx_identificadores_estado_verificacion ON uma.identificadores(estado_verificacion);
CREATE INDEX idx_identificadores_fecha_proxima_reverificacion 
    ON uma.identificadores(fecha_proxima_reverificacion) 
    WHERE estado_verificacion = 'Verificado' AND deleted_at IS NULL;

-- RLS
ALTER TABLE uma.identificadores ENABLE ROW LEVEL SECURITY;
CREATE POLICY identificadores_tenant_isolation ON uma.identificadores
    FOR ALL
    USING (equino_id IN (SELECT id FROM uma.equinos WHERE tenant_id = current_setting('app.current_tenant_id')::UUID));

-- Trigger para updated_at
CREATE TRIGGER identificadores_updated_at
    BEFORE UPDATE ON uma.identificadores
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_identificadores_updated_at();

-- Comentario
COMMENT ON TABLE uma.identificadores IS 'Identificadores únicos vinculados a equinos identificados (UC04 - CRUD completo)';
```

### 12.3. Expand/Contract Pattern

Para cambios breaking (ej: agregar columna obligatoria):

1. **Expand:** Agregar nueva columna `nullable`
2. **Migrate:** Copiar datos de columna antigua si aplica
3. **Update Code:** Usar nueva columna en la aplicación
4. **Contract:** Hacer columna `NOT NULL` y eliminar antigua

**Ejemplo:**

```sql
-- V12__expand_identificadores.sql

-- Step 1: Expand
ALTER TABLE uma.identificadores 
ADD COLUMN fecha_proxima_reverificacion TIMESTAMPTZ;

-- Step 2: Migrate (para identificadores ya verificados)
UPDATE uma.identificadores 
SET fecha_proxima_reverificacion = fecha_verificacion + INTERVAL '12 months'
WHERE estado_verificacion = 'Verificado'
  AND fecha_verificacion IS NOT NULL;

-- Step 3: Update code (en aplicación)
-- Step 4: Contract (en siguiente migration)
-- ALTER TABLE uma.identificadores 
-- ALTER COLUMN fecha_proxima_reverificacion SET NOT NULL;
```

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
| **16.0** | 2026-12-16 | Agregar RLS policies UC04 | Sí (security) |
| **17.0** | 2026-12-16 | Agregar append-only triggers | Sí (audit) |
| **18.0** | 2026-12-16 | Agregar optimistic locking triggers | Sí (concurrencia) |
| **19.0** | 2026-12-16 | Agregar state transition triggers | Sí (validación) |
| **20.0** | 2026-12-16 | Crear vistas públicas UC04 | Sí (views) |
| **21.0** | 2026-12-16 | Insertar organismos iniciales | Sí (data) |

---

## 13. ADRs de Modelo de Datos

### 13.1. ADR-DM-UC04-001: Tabla `historial_identificadores` Append-Only para Audit Trail

- **Estado**: ✅ Accepted
- **Contexto:** Todos los cambios de identificadores deben ser trazables e inmutables para compliance regulatorio (ISO 27001, SOC 2).
- **Decisión:** Crear tabla `uma.historial_identificadores` como append-only con triggers que prevengan UPDATE y DELETE.
- **Consecuencias:**
  - ✅ Audit trail inmutable
  - ✅ Compliance con ISO 27001, SOC 2
  - ✅ Trazabilidad legal completa
  - ⚠️ Storage adicional para historial
  - ⚠️ Complejidad de queries de historial
  - ⚠️ Requiere documentación clara de inmutabilidad

### 13.2. ADR-DM-UC04-002: Tabla `organismos_certificadores` como Catálogo de Referencia

- **Estado**: ✅ Accepted
- **Contexto:** Los identificadores son certificados por organismos externos (SENASA, Stud Book, FEI) que deben ser catalogados.
- **Decisión:** Crear tabla `uma.organismos_certificadores` como catálogo de referencia con información de APIs y circuit breakers.
- **Consecuencias:**
  - ✅ Catálogo centralizado de organismos
  - ✅ Fácil extensión a nuevos organismos
  - ✅ Validación de organismos contra catálogo
  - ⚠️ Requiere mantenimiento de catálogo
  - ⚠️ Posible desactualización si organismos cambian
  - ⚠️ Necesita sincronización con sistemas externos

### 13.3. ADR-DM-UC04-003: Tablas `alertas_reverificacion` y `solicitudes_reverificacion` Separadas

- **Estado**: ✅ Accepted
- **Contexto:** La re-verificación puede ser automática (cada 12 meses) o manual (on-demand).
- **Decisión:** Modelar `alertas_reverificacion` (automática) y `solicitudes_reverificacion` (manual) como tablas separadas.
- **Consecuencias:**
  - ✅ Separación clara de responsabilidades
  - ✅ Fácil extensión de tipos de re-verificación
  - ✅ Audit trail separado para cada tipo
  - ⚠️ Dos tablas que mantener
  - ⚠️ Requiere coordinación entre ambas
  - ⚠️ Necesita scheduler confiable para automáticas

### 13.4. ADR-DM-UC04-004: Optimistic Locking con Campo `version`

- **Estado**: ✅ Accepted
- **Contexto:** Múltiples coordinadores pueden intentar gestionar el mismo identificador simultáneamente.
- **Decisión:** Implementar optimistic locking con campo `version` en `identificadores`.
- **Consecuencias:**
  - ✅ Prevención de pérdida de actualizaciones
  - ✅ Mejor performance que pessimistic locking
  - ✅ Detección temprana de conflictos
  - ⚠️ Requiere manejo de errores y reintentos
  - ⚠️ Posible frustración de usuario si hay alta contención
  - ⚠️ Necesita rate limiting per identificador

### 13.5. ADR-DM-UC04-005: Soft Delete con Campos `deleted_at` y `activo`

- **Estado**: ✅ Accepted
- **Contexto:** Los identificadores desvinculados no deben eliminarse físicamente para mantener audit trail.
- **Decisión:** Implementar soft delete con campos `deleted_at` y `activo = false`.
- **Consecuencias:**
  - ✅ Audit trail completo preservado
  - ✅ Posibilidad de restaurar identificadores desvinculados
  - ✅ Compliance con regulaciones de retención
  - ⚠️ Storage adicional para identificadores desvinculados
  - ⚠️ Queries deben filtrar por `activo = true`
  - ⚠️ Necesita proceso de purga periódica

### 13.6. ADR-DM-UC04-006: Estado de Verificación como Enum con 6 Valores

- **Estado**: ✅ Accepted
- **Contexto:** Los identificadores pasan por múltiples estados de verificación a lo largo de su ciclo de vida.
- **Decisión:** Implementar `estado_verificacion` como ENUM con 6 valores: Pendiente, Verificado, VerificacionFallida, PendienteReVerificacion, ReVerificacionFallida, Desvinculado.
- **Consecuencias:**
  - ✅ Máquina de estados explícita
  - ✅ Transiciones validadas a nivel de BD
  - ✅ Fácil extensión de nuevos estados
  - ⚠️ Requiere definición clara de transiciones permitidas
  - ⚠️ Posible complejidad si hay muchos estados
  - ⚠️ Necesita mantenimiento de máquina de estados

### 13.7. ADR-DM-UC04-007: Metadata JSONB para Datos Específicos por Tipo

- **Estado**: ✅ Accepted
- **Contexto:** Diferentes tipos de identificadores requieren datos específicos (ej: ubicación de implante para microchip, stud book para UELN).
- **Decisión:** Usar columna `metadata` JSONB para almacenar datos específicos por tipo.
- **Consecuencias:**
  - ✅ Flexibilidad para diferentes tipos
  - ✅ Sin necesidad de múltiples tablas
  - ✅ Fácil extensión a nuevos tipos
  - ⚠️ Requiere validación de schema a nivel de aplicación
  - ⚠️ Queries sobre JSONB pueden ser lentas
  - ⚠️ Necesita documentación clara de schema por tipo

### 13.8. ADR-DM-UC04-008: Circuit Breaker State en Redis

- **Estado**: ✅ Accepted
- **Contexto:** Las APIs regulatorias (SENASA, Stud Book, FEI) pueden fallar y necesitan circuit breakers.
- **Decisión:** Almacenar estado de circuit breakers en Redis con TTL de 60 segundos.
- **Consecuencias:**
  - ✅ Estado compartido entre instancias
  - ✅ Rápida lectura/escritura
  - ✅ Auto-expiración con TTL
  - ⚠️ Requiere Redis disponible
  - ⚠️ Posible pérdida de estado si Redis cae
  - ⚠️ Necesita fallback a estado por defecto

### 13.9. ADR-DM-UC04-009: Fallback Regulatorio con Flag `pending_verification`

- **Estado**: ✅ Accepted
- **Contexto:** Las APIs de SENASA, Stud Book y FEI pueden fallar, pero la gestión de identificadores no debe bloquearse.
- **Decisión:** Implementar fallback graceful con flag `pending_verification` en metadata cuando la API falla.
- **Consecuencias:**
  - ✅ Cumplimiento regulatorio cuando APIs disponibles
  - ✅ Resiliencia ante fallos de APIs externas
  - ✅ Gestión no bloqueada
  - ⚠️ Posible gestión sin validación oficial completa
  - ⚠️ Requiere job de reconciliación
  - ⚠️ Necesita circuit breakers

### 13.10. ADR-DM-UC04-010: Vistas Públicas con Data Masking

- **Estado**: ✅ Accepted
- **Contexto:** Los perfiles públicos de identificadores no deben revelar PII sensible ni detalles de auditoría.
- **Decisión:** Crear vistas con data masking para perfiles públicos, con grants específicos.
- **Consecuencias:**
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
| **RISK-DM-UC04-001** | Data leakage entre tenants por fallo de RLS | 2 | 5 | 10 | Testing exhaustivo de políticas RLS + audit | Security Engineer |
| **RISK-DM-UC04-002** | Modificación de historial inmutable | 1 | 5 | 5 | Triggers de prevención + audit de BD | DBA Lead |
| **RISK-DM-UC04-003** | Race condition en gestión concurrente | 3 | 4 | 12 | Optimistic locking + testing | Architect |
| **RISK-DM-UC04-004** | SENASA/Stud Book/FEI APIs caen durante validación | 3 | 4 | 12 | Circuit breakers + fallbacks + reconciliation job | Integration Lead |
| **RISK-DM-UC04-005** | Re-verificación periódica no se ejecuta | 2 | 4 | 8 | Monitoring + alerting + manual fallback | SRE Lead |
| **RISK-DM-UC04-006** | Desvinculación insegura por bug | 2 | 5 | 10 | Testing exhaustivo + validation layers | QA Lead |
| **RISK-DM-UC04-007** | Justificación de desvinculación se pierde | 1 | 5 | 5 | Append-only triggers + backup inmutable | DBA Lead |
| **RISK-DM-UC04-008** | Notificaciones regulatorias fallan | 3 | 3 | 9 | Retry + DLQ + monitoring | Integration Lead |
| **RISK-DM-UC04-009** | Schema migration falla en producción | 2 | 5 | 10 | Blue-green deployment + rollback plan | DevOps Lead |
| **RISK-DM-UC04-010** | Performance degradation por transacción compleja | 3 | 3 | 9 | Benchmarking continuo + profiling | DBA Lead |

---

## 15. Referencias Cruzadas

### 15.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `04_Initial_Domain_Model.md` (UMA-04) | Entidades y VOs que se mapean a tablas |
| `08_Final_Class_Design.md` (UMA-04) | Clases que implementan el modelo |
| `09_Modern_Artifacts.md` (UMA-04) | Data Flow Diagrams |
| `11_UC_Specific_Security_Threats.md` (UMA-04) | Amenazas a datos |
| `13_Test_Strategy_and_Acceptance.md` (UMA-04) | Tests de modelo de datos |

### 15.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `05_Data_Dictionary.md` | Diccionario de datos global |
| `09_Cryptographic_Standards.md` | Encriptación de datos |
| `10_AI_Ethics_Standards.md` | Ética en uso de datos |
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
| **Circuit Breaker** | Cockatiel, Opossum | Resilience |
| **Job Scheduler** | Bull, Agenda | Periodic tasks |

---

## 16. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-16 | Gastón Ruiz | Creación inicial del modelo de datos específico con 5 tablas nuevas (identificadores, historial_identificadores, organismos_certificadores, alertas_reverificacion, solicitudes_reverificacion), 9 enums, ERD, schema PostgreSQL completo con constraints/índices/RLS/triggers append-only/optimistic locking, JSON Schemas para APIs, 5 CloudEvents Schemas, Redis cache structures, S3 WORM structure, RLS policies, data masking views, retention policies, data lineage, seguridad/privacidad, migración, 10 ADRs y 10 riesgos |

---

## 17. Anexos

- **Anexo A:** Schema PostgreSQL completo (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/schema-uc04.sql`)
- **Anexo B:** JSON Schemas para APIs (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/json-schemas-uc04/`)
- **Anexo C:** CloudEvents Schemas (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/cloudevents-schemas-uc04/`)
- **Anexo D:** Redis Data Structures (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/redis-structures-uc04.md`)
- **Anexo E:** S3 Bucket Policy (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/s3-policy-uc04.json`)
- **Anexo F:** RLS Policies (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/rls-policies-uc04.sql`)
- **Anexo G:** Migration Scripts (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/migrations-uc04/`)
- **Anexo H:** Append-Only Triggers (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/append-only-triggers-uc04.sql`)
- **Anexo I:** Optimistic Locking Triggers (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/optimistic-locking-triggers-uc04.sql`)
- **Anexo J:** State Transition Triggers (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/state-transition-triggers-uc04.sql`)
- **Anexo K:** Public Views (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/public-views-uc04.sql`)
- **Anexo L:** Data Dictionary Global (`00_Global/G_Gobierno_Documental/05_Data_Dictionary.md`)
- **Anexo M:** PostgreSQL Documentation (`https://www.postgresql.org/docs/`)
- **Anexo N:** JSON Schema Specification (`https://json-schema.org/`)
- **Anexo O:** CloudEvents Specification (`https://cloudevents.io/`)
- **Anexo P:** GDPR Art. 25 - Privacy by Design (`https://gdpr.eu/`)
- **Anexo Q:** Ley 14.346 - Bienestar Animal (`http://www.sai.gob.ar/`)
- **Anexo R:** SENASA Resolución 211/2019 (`https://www.argentina.gob.ar/senasa`)
- **Anexo S:** ISO 11784/11785 - Microchips (`https://www.iso.org/standard/16416.html`)
- **Anexo T:** UELN Standard (WAHO) (`https://www.waho.org/`)
- **Anexo U:** FEI Regulations (`https://inside.fei.org/`)
- **Anexo V:** ISO 27001 - Security Management (`https://www.iso.org/standard/27001`)
- **Anexo W:** SOC 2 Type II - Security Controls (`https://www.aicpa.org/`)

---

<div align="center">
<i>馬 — "Caballo" — El modelo de datos como fundamento del CRUD completo de identificadores en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-04 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>📊 Este documento contiene el modelo de datos específico del UC UMA-04. Acceso obligatorio para Data Architects, DBAs, Backend Developers, Security Engineers, Legal Counsel, Compliance Officers y DPOs.</i>
</div>