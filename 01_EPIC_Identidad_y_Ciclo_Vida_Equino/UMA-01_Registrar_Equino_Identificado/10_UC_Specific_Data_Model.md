# 10_UC_Specific_Data_Model — Modelo de Datos Específico del UC UMA-01: Registrar Equino Identificado

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-01 — Registrar Equino Identificado  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Modelo de Datos Específico — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Data Architects, DBAs, Backend Developers, Security Engineers y DPOs  
> **Estándar de Referencia:** SQL:2016, JSON Schema Draft 2020-12, CloudEvents 1.0.2, ISO 11179 (Metadata Registry)  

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

Este **UC-Specific Data Model** define la **estructura de datos exacta** necesaria para implementar el caso de uso **UMA-01: Registrar Equino Identificado**. Traduce el modelo de dominio lógico en esquemas físicos y lógicos específicos para cada tecnología del stack (PostgreSQL, Redis, S3, Kafka), asegurando que los datos se almacenen, consulten y transmitan de manera eficiente, segura y escalable.

### 1.2. Propósito

1. **Definir el esquema físico** de PostgreSQL para las entidades de UC01
2. **Especificar contratos de datos** para APIs (JSON Schema) y Eventos (CloudEvents)
3. **Diseñar estructuras de cache** en Redis para performance
4. **Establecer políticas de almacenamiento** en S3 WORM para documentos
5. **Garantizar seguridad y privacidad** mediante RLS, encriptación y masking
6. **Planificar la escalabilidad** mediante particionamiento
7. **Servir como fuente de verdad** para DBAs y desarrolladores backend
8. **Facilitar la trazabilidad** de datos desde el origen hasta el consumo

### 1.3. Alcance

Este documento cubre:

- ✅ **Modelo Lógico (ERD)** específico para UC01
- ✅ **Modelo Físico (DDL)** para PostgreSQL 15+
- ✅ **JSON Schemas** para Request/Response de API
- ✅ **CloudEvents Schema** para el evento `EquinoRegistrado`
- ✅ **Redis Data Structures** para cache e idempotencia
- ✅ **S3 Object Structure** para documentos adjuntos
- ✅ **Row Level Security (RLS)** para multi-tenancy
- ✅ **Estrategias de particionamiento** y escalabilidad
- ✅ **Data Lineage** y flujos de datos
- ✅ **Políticas de encriptación** y privacidad
- ✅ **Estrategia de migración** de esquema
- ✅ **6 ADRs** de modelado de datos
- ✅ **5 riesgos** específicos

### 1.4. No Alcance

- ❌ Modelo de datos de otros UCs (→ sus propios documentos)
- ❌ Modelo de datos global del EPIC (→ `05_Data_Dictionary.md`)
- ❌ Configuración de infraestructura de BD (→ `Integration_Guide.md`)
- ❌ Scripts de migración detallados (→ `11_Import_Migration_Strategy.md`)

---

## 2. Principios de Modelado de Datos

### 2.1. Los 10 Principios

| # | Principio | Descripción | Implementación en UC01 |
|---|-----------|-------------|------------------------|
| **DM1** | **Single Source of Truth** | Cada dato tiene una única fuente autorizada | `uma.equinos` es la fuente de identidad |
| **DM2** | **Normalization (3NF)** | Minimizar redundancia | Tablas separadas para identificadores y propietarios |
| **DM3** | **Immutability for Audit** | Los datos históricos no se modifican | `uma.equinos` usa `updated_at`, no overwrite |
| **DM4** | **Soft Deletes** | Los datos no se borran físicamente | Columna `deleted_at` en todas las tablas |
| **DM5** | **Multi-Tenancy Isolation** | Datos de tenants aislados | RLS (Row Level Security) por `tenant_id` |
| **DM6** | **Encryption at Rest** | Datos sensibles cifrados | AES-256-GCM para PII en columnas específicas |
| **DM7** | **Type Safety** | Tipos de datos estrictos | UUID, TIMESTAMPTZ, ENUMs, CHECK constraints |
| **DM8** | **Performance by Design** | Índices para queries críticos | Índices B-Tree en DID, Microchip, UELN |
| **DM9** | **Scalability** | Diseñado para crecer | Particionamiento por `tenant_id` |
| **DM10** | **Privacy by Default** | Minimización de datos expuestos | Vistas con masking para perfiles públicos |

---

## 3. Modelo Lógico de Datos (ERD)

### 3.1. Diagrama Entidad-Relación

```plantuml
@startuml UC01_ERD
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9
skinparam entity {
    BackgroundColor #E3F2FD
    BorderColor #1976D2
}

title Modelo Lógico de Datos (ERD) — UC01 (疾風)

entity "uma.equinos" as equinos {
  * id : UUID <<PK>>
  --
  did : VARCHAR(255) <<UK>>
  nombre : VARCHAR(100)
  raza : VARCHAR(100)
  sexo : sexo_enum
  fecha_nacimiento : DATE
  capa : VARCHAR(50)
  estado_vital : estado_vital_enum
  tenant_id : UUID <<FK>>
  version : INTEGER
  created_at : TIMESTAMPTZ
  updated_at : TIMESTAMPTZ
  deleted_at : TIMESTAMPTZ
}

entity "uma.identificadores" as identificadores {
  * id : UUID <<PK>>
  --
  equino_id : UUID <<FK>>
  tipo : tipo_identificador_enum
  valor : VARCHAR(255)
  verificado : BOOLEAN
  fecha_vinculacion : TIMESTAMPTZ
  organismo_certificador : VARCHAR(255)
  fecha_verificacion : TIMESTAMPTZ
  activo : BOOLEAN
  metadata : JSONB
}

entity "uma.propietarios" as propietarios {
  * id : UUID <<PK>>
  --
  equino_id : UUID <<FK>>
  actor_did : VARCHAR(255)
  tipo : tipo_propietario_enum
  fecha_adquisicion : TIMESTAMPTZ
  fecha_transferencia : TIMESTAMPTZ
  activo : BOOLEAN
  documento_transferencia_id : UUID <<FK>>
  metadata : JSONB
}

entity "uma.genealogias" as genealogias {
  * id : UUID <<PK>>
  --
  equino_id : UUID <<FK, UK>>
  padre_did : VARCHAR(255)
  madre_did : VARCHAR(255)
  abuelo_paterno_did : VARCHAR(255)
  abuela_paterna_did : VARCHAR(255)
  abuelo_materno_did : VARCHAR(255)
  abuela_materna_did : VARCHAR(255)
  certificado_dna_id : UUID <<FK>>
  stud_book : VARCHAR(255)
  numero_registro : VARCHAR(100)
  coeficiente_consanguinidad : DECIMAL(5,4)
  metadata : JSONB
}

entity "uma.documentos" as documentos {
  * id : UUID <<PK>>
  --
  equino_id : UUID <<FK>>
  tipo : tipo_documento_enum
  url : TEXT
  hash_sha512 : VARCHAR(128)
  firma_pqc : JSONB
  fecha_emision : TIMESTAMPTZ
  organismo_emisor : VARCHAR(255)
  ltv_archive_ref : VARCHAR(255)
  tamano_bytes : BIGINT
  mime_type : VARCHAR(100)
  metadata : JSONB
}

equinos ||--o{ identificadores : "tiene 1..*"
equinos ||--o{ propietarios : "historial 0..*"
equinos ||--o| genealogias : "tiene 0..1"
equinos ||--o{ documentos : "tiene 0..*"

note right of equinos
  **Aggregate Root**
  Partitioned by tenant_id
  RLS enabled
end note

note right of identificadores
  **Unique Constraint**
  (equino_id, tipo, valor)
  WHERE activo = true
end note

@enduml
```

### 3.2. Descripción de Entidades

| Entidad | Tipo | Descripción | Cardinalidad con Equino |
|---------|------|-------------|-------------------------|
| **equinos** | Aggregate Root | Datos principales del equino | 1 |
| **identificadores** | Entity | Identificadores únicos (DID, microchip, UELN) | 1..* |
| **propietarios** | Entity | Historial de propietarios | 0..* |
| **genealogias** | Entity | Árbol genealógico | 0..1 |
| **documentos** | Entity | Documentos asociados (certificados, fotos) | 0..* |

---

## 4. Modelo Físico de Datos (PostgreSQL)

### 4.1. Enumeraciones Personalizadas

```sql
-- Schema creation
CREATE SCHEMA IF NOT EXISTS uma;

-- Custom Enums
CREATE TYPE uma.sexo_enum AS ENUM ('Macho', 'Hembra', 'Capon');
CREATE TYPE uma.estado_vital_enum AS ENUM ('NN', 'Activo', 'En_Rescate', 'En_Rehabilitacion', 'Adoptado', 'Retirado', 'Fallecido');
CREATE TYPE uma.tipo_identificador_enum AS ENUM ('DID', 'Microchip', 'UELN', 'RegistroSENASA', 'RegistroFEI', 'RegistroStudBook', 'NombreRegistrado', 'Tattoo', 'Otro');
CREATE TYPE uma.tipo_propietario_enum AS ENUM ('Particular', 'Santuario', 'Haras', 'Federacion', 'Estado', 'Otro');
CREATE TYPE uma.tipo_documento_enum AS ENUM ('CertificadoNacimiento', 'CertificadoDefuncion', 'ContratoAdopcion', 'ContratoTransferencia', 'CertificadoSanitario', 'CertificadoVacunacion', 'CertificadoDNA', 'CertificadoCompetencia', 'PasaporteVida', 'Foto', 'Video', 'Otro');
```

### 4.2. Tabla Principal: `uma.equinos`

```sql
CREATE TABLE uma.equinos (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    did VARCHAR(255) UNIQUE NOT NULL,
    nombre VARCHAR(100) NOT NULL,
    raza VARCHAR(100),
    sexo uma.sexo_enum NOT NULL,
    fecha_nacimiento DATE CHECK (fecha_nacimiento <= CURRENT_DATE AND fecha_nacimiento >= '1950-01-01'),
    capa VARCHAR(50),
    estado_vital uma.estado_vital_enum NOT NULL DEFAULT 'NN',
    tenant_id UUID NOT NULL,
    version INTEGER NOT NULL DEFAULT 0 CHECK (version >= 0),
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    deleted_at TIMESTAMPTZ,
    
    -- Constraints
    CONSTRAINT chk_equinos_nombre_length CHECK (char_length(nombre) >= 1 AND char_length(nombre) <= 100),
    CONSTRAINT chk_equinos_fechas CHECK (created_at <= updated_at)
);

-- Indexes
CREATE INDEX idx_equinos_did ON uma.equinos(did);
CREATE INDEX idx_equinos_tenant_id ON uma.equinos(tenant_id);
CREATE INDEX idx_equinos_estado_vital ON uma.equinos(estado_vital);
CREATE INDEX idx_equinos_sexo ON uma.equinos(sexo);
CREATE INDEX idx_equinos_raza ON uma.equinos(raza);
CREATE INDEX idx_equinos_created_at ON uma.equinos(created_at DESC);
CREATE INDEX idx_equinos_updated_at ON uma.equinos(updated_at DESC);
CREATE INDEX idx_equinos_tenant_estado ON uma.equinos(tenant_id, estado_vital);

-- Partitioning (Optional for large scale)
-- CREATE TABLE uma.equinos PARTITION BY LIST (tenant_id);

-- Row Level Security (RLS)
ALTER TABLE uma.equinos ENABLE ROW LEVEL SECURITY;

CREATE POLICY equinos_tenant_isolation ON uma.equinos
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Trigger for updated_at
CREATE OR REPLACE FUNCTION uma.update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER equinos_updated_at
    BEFORE UPDATE ON uma.equinos
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_updated_at_column();
```

### 4.3. Tabla: `uma.identificadores`

```sql
CREATE TABLE uma.identificadores (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    equino_id UUID NOT NULL REFERENCES uma.equinos(id) ON DELETE CASCADE,
    tipo uma.tipo_identificador_enum NOT NULL,
    valor VARCHAR(255) NOT NULL,
    verificado BOOLEAN NOT NULL DEFAULT FALSE,
    fecha_vinculacion TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    organismo_certificador VARCHAR(255),
    fecha_verificacion TIMESTAMPTZ,
    activo BOOLEAN NOT NULL DEFAULT TRUE,
    metadata JSONB DEFAULT '{}',
    
    -- Constraints
    CONSTRAINT chk_identificadores_valor_length CHECK (char_length(valor) >= 1 AND char_length(valor) <= 255),
    CONSTRAINT chk_identificadores_fechas CHECK (fecha_vinculacion <= COALESCE(fecha_verificacion, fecha_vinculacion)),
    CONSTRAINT uk_identificadores_equino_tipo_valor UNIQUE (equino_id, tipo, valor)
);

-- Partial unique index for active identifiers (prevents duplicate active microchips)
CREATE UNIQUE INDEX idx_identificadores_active_unique 
    ON uma.identificadores(equino_id, tipo) 
    WHERE activo = TRUE;

-- Indexes
CREATE INDEX idx_identificadores_equino_id ON uma.identificadores(equino_id);
CREATE INDEX idx_identificadores_tipo ON uma.identificadores(tipo);
CREATE INDEX idx_identificadores_valor ON uma.identificadores(valor);
CREATE INDEX idx_identificadores_verificado ON uma.identificadores(verificado);
CREATE INDEX idx_identificadores_metadata ON uma.identificadores USING GIN (metadata);

-- RLS
ALTER TABLE uma.identificadores ENABLE ROW LEVEL SECURITY;
CREATE POLICY identificadores_tenant_isolation ON uma.identificadores
    FOR ALL
    USING (equino_id IN (SELECT id FROM uma.equinos WHERE tenant_id = current_setting('app.current_tenant_id')::UUID));
```

### 4.4. Tabla: `uma.propietarios`

```sql
CREATE TABLE uma.propietarios (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    equino_id UUID NOT NULL REFERENCES uma.equinos(id) ON DELETE CASCADE,
    actor_did VARCHAR(255) NOT NULL,
    tipo uma.tipo_propietario_enum NOT NULL,
    fecha_adquisicion TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    fecha_transferencia TIMESTAMPTZ,
    activo BOOLEAN NOT NULL DEFAULT TRUE,
    documento_transferencia_id UUID REFERENCES uma.documentos(id) ON DELETE SET NULL,
    metadata JSONB DEFAULT '{}',
    
    -- Constraints
    CONSTRAINT chk_propietarios_fechas CHECK (fecha_adquisicion <= COALESCE(fecha_transferencia, fecha_adquisicion))
);

-- Partial unique index: only one active owner per equino
CREATE UNIQUE INDEX idx_propietarios_active_unique 
    ON uma.propietarios(equino_id) 
    WHERE activo = TRUE;

-- Indexes
CREATE INDEX idx_propietarios_equino_id ON uma.propietarios(equino_id);
CREATE INDEX idx_propietarios_actor_did ON uma.propietarios(actor_did);
CREATE INDEX idx_propietarios_activo ON uma.propietarios(activo);
CREATE INDEX idx_propietarios_fecha_adquisicion ON uma.propietarios(fecha_adquisicion DESC);

-- RLS
ALTER TABLE uma.propietarios ENABLE ROW LEVEL SECURITY;
CREATE POLICY propietarios_tenant_isolation ON uma.propietarios
    FOR ALL
    USING (equino_id IN (SELECT id FROM uma.equinos WHERE tenant_id = current_setting('app.current_tenant_id')::UUID));
```

### 4.5. Tabla: `uma.genealogias`

```sql
CREATE TABLE uma.genealogias (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    equino_id UUID UNIQUE NOT NULL REFERENCES uma.equinos(id) ON DELETE CASCADE,
    padre_did VARCHAR(255),
    madre_did VARCHAR(255),
    abuelo_paterno_did VARCHAR(255),
    abuela_paterna_did VARCHAR(255),
    abuelo_materno_did VARCHAR(255),
    abuela_materna_did VARCHAR(255),
    certificado_dna_id UUID REFERENCES uma.documentos(id) ON DELETE SET NULL,
    stud_book VARCHAR(255),
    numero_registro VARCHAR(100),
    coeficiente_consanguinidad DECIMAL(5,4) CHECK (coeficiente_consanguinidad >= 0 AND coeficiente_consanguinidad <= 1),
    metadata JSONB DEFAULT '{}',
    
    -- Constraint: padre y madre no pueden ser el mismo equino
    CONSTRAINT chk_genealogias_no_auto_referencia CHECK (padre_did IS NULL OR madre_did IS NULL OR padre_did != madre_did)
);

-- Indexes
CREATE INDEX idx_genealogias_equino_id ON uma.genealogias(equino_id);
CREATE INDEX idx_genealogias_padre_did ON uma.genealogias(padre_did);
CREATE INDEX idx_genealogias_madre_did ON uma.genealogias(madre_did);
CREATE INDEX idx_genealogias_stud_book ON uma.genealogias(stud_book);

-- RLS
ALTER TABLE uma.genealogias ENABLE ROW LEVEL SECURITY;
CREATE POLICY genealogias_tenant_isolation ON uma.genealogias
    FOR ALL
    USING (equino_id IN (SELECT id FROM uma.equinos WHERE tenant_id = current_setting('app.current_tenant_id')::UUID));
```

### 4.6. Tabla: `uma.documentos`

```sql
CREATE TABLE uma.documentos (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    equino_id UUID NOT NULL REFERENCES uma.equinos(id) ON DELETE CASCADE,
    tipo uma.tipo_documento_enum NOT NULL,
    url TEXT NOT NULL,
    hash_sha512 VARCHAR(128) NOT NULL,
    firma_pqc JSONB NOT NULL,
    fecha_emision TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    organismo_emisor VARCHAR(255),
    ltv_archive_ref VARCHAR(255),
    tamano_bytes BIGINT CHECK (tamano_bytes > 0),
    mime_type VARCHAR(100),
    metadata JSONB DEFAULT '{}',
    
    -- Constraints
    CONSTRAINT chk_documentos_hash CHECK (hash_sha512 ~ '^[a-f0-9]{128}$'),
    CONSTRAINT chk_documentos_url CHECK (url ~ '^s3://hayate-worm/')
);

-- Indexes
CREATE INDEX idx_documentos_equino_id ON uma.documentos(equino_id);
CREATE INDEX idx_documentos_tipo ON uma.documentos(tipo);
CREATE INDEX idx_documentos_fecha_emision ON uma.documentos(fecha_emision DESC);
CREATE INDEX idx_documentos_hash_sha512 ON uma.documentos(hash_sha512);
CREATE INDEX idx_documentos_metadata ON uma.documentos USING GIN (metadata);

-- RLS
ALTER TABLE uma.documentos ENABLE ROW LEVEL SECURITY;
CREATE POLICY documentos_tenant_isolation ON uma.documentos
    FOR ALL
    USING (equino_id IN (SELECT id FROM uma.equinos WHERE tenant_id = current_setting('app.current_tenant_id')::UUID));
```

---

## 5. Modelo de Datos para APIs (JSON Schemas)

### 5.1. Request Schema: `CrearEquinoRequest`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "CrearEquinoRequest",
  "type": "object",
  "required": ["nombre", "sexo", "tenant_id"],
  "properties": {
    "nombre": {
      "type": "string",
      "minLength": 1,
      "maxLength": 100,
      "pattern": "^[a-zA-ZáéíóúÁÉÍÓÚñÑ\\s\\-']+$",
      "description": "Nombre del equino"
    },
    "sexo": {
      "type": "string",
      "enum": ["Macho", "Hembra", "Capon"],
      "description": "Sexo biológico"
    },
    "raza": {
      "type": "string",
      "maxLength": 100,
      "description": "Raza del equino (opcional)"
    },
    "fecha_nacimiento": {
      "type": "string",
      "format": "date",
      "description": "Fecha de nacimiento en formato ISO 8601 (YYYY-MM-DD)"
    },
    "capa": {
      "type": "string",
      "maxLength": 50,
      "description": "Color o pelaje del equino"
    },
    "microchip": {
      "type": "string",
      "pattern": "^[0-9]{15}$",
      "description": "Microchip ISO 11784/11785 (15 dígitos)"
    },
    "ueln": {
      "type": "string",
      "pattern": "^[A-Z]{3}[A-Z0-9]{3}[0-9]{9}$",
      "description": "UELN (15 caracteres alfanuméricos)"
    },
    "tenant_id": {
      "type": "string",
      "format": "uuid",
      "description": "ID del tenant/santuario"
    },
    "propietario": {
      "type": "object",
      "required": ["actor_did", "tipo"],
      "properties": {
        "actor_did": {
          "type": "string",
          "pattern": "^did:hayate:[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$"
        },
        "tipo": {
          "type": "string",
          "enum": ["Particular", "Santuario", "Haras", "Federacion", "Estado", "Otro"]
        },
        "metadata": {
          "type": "object",
          "additionalProperties": true
        }
      }
    },
    "genealogia": {
      "type": "object",
      "properties": {
        "padre_did": { "type": "string", "pattern": "^did:hayate:" },
        "madre_did": { "type": "string", "pattern": "^did:hayate:" },
        "coeficiente_consanguinidad": { "type": "number", "minimum": 0, "maximum": 1 }
      }
    }
  },
  "additionalProperties": false
}
```

### 5.2. Response Schema: `EquinoResponse`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "EquinoResponse",
  "type": "object",
  "required": ["id", "did", "nombre", "sexo", "estado_vital", "tenant_id", "version", "created_at", "updated_at"],
  "properties": {
    "id": { "type": "string", "format": "uuid" },
    "did": { "type": "string", "pattern": "^did:hayate:" },
    "nombre": { "type": "string" },
    "raza": { "type": "string" },
    "sexo": { "type": "string", "enum": ["Macho", "Hembra", "Capon"] },
    "fecha_nacimiento": { "type": "string", "format": "date" },
    "capa": { "type": "string" },
    "estado_vital": { "type": "string", "enum": ["NN", "Activo", "En_Rescate", "En_Rehabilitacion", "Adoptado", "Retirado", "Fallecido"] },
    "tenant_id": { "type": "string", "format": "uuid" },
    "version": { "type": "integer", "minimum": 0 },
    "created_at": { "type": "string", "format": "date-time" },
    "updated_at": { "type": "string", "format": "date-time" },
    "identificadores": {
      "type": "array",
      "items": { "$ref": "#/definitions/IdentificadorDTO" }
    },
    "propietario_activo": { "$ref": "#/definitions/PropietarioDTO" },
    "genealogia": { "$ref": "#/definitions/GenealogiaDTO" }
  },
  "definitions": {
    "IdentificadorDTO": {
      "type": "object",
      "required": ["id", "tipo", "valor", "verificado", "fecha_vinculacion", "activo"],
      "properties": {
        "id": { "type": "string", "format": "uuid" },
        "tipo": { "type": "string", "enum": ["DID", "Microchip", "UELN", "RegistroSENASA", "RegistroFEI", "RegistroStudBook", "NombreRegistrado", "Tattoo", "Otro"] },
        "valor": { "type": "string" },
        "verificado": { "type": "boolean" },
        "fecha_vinculacion": { "type": "string", "format": "date-time" },
        "organismo_certificador": { "type": "string" },
        "fecha_verificacion": { "type": "string", "format": "date-time" },
        "activo": { "type": "boolean" },
        "metadata": { "type": "object" }
      }
    },
    "PropietarioDTO": {
      "type": "object",
      "required": ["id", "actor_did", "tipo", "fecha_adquisicion", "activo"],
      "properties": {
        "id": { "type": "string", "format": "uuid" },
        "actor_did": { "type": "string", "pattern": "^did:hayate:" },
        "tipo": { "type": "string", "enum": ["Particular", "Santuario", "Haras", "Federacion", "Estado", "Otro"] },
        "fecha_adquisicion": { "type": "string", "format": "date-time" },
        "fecha_transferencia": { "type": "string", "format": "date-time" },
        "activo": { "type": "boolean" },
        "metadata": { "type": "object" }
      }
    },
    "GenealogiaDTO": {
      "type": "object",
      "required": ["id"],
      "properties": {
        "id": { "type": "string", "format": "uuid" },
        "padre_did": { "type": "string" },
        "madre_did": { "type": "string" },
        "abuelo_paterno_did": { "type": "string" },
        "abuela_paterna_did": { "type": "string" },
        "abuelo_materno_did": { "type": "string" },
        "abuela_materna_did": { "type": "string" },
        "certificado_dna_id": { "type": "string", "format": "uuid" },
        "stud_book": { "type": "string" },
        "numero_registro": { "type": "string" },
        "coeficiente_consanguinidad": { "type": "number" },
        "metadata": { "type": "object" }
      }
    }
  }
}
```

---

## 6. Modelo de Datos para Eventos (CloudEvents)

### 6.1. Schema: `EquinoRegistrado`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "EquinoRegistrado",
  "type": "object",
  "required": ["specversion", "type", "source", "id", "time", "datacontenttype", "data"],
  "properties": {
    "specversion": { "type": "string", "const": "1.0" },
    "type": { "type": "string", "const": "com.hayate.uma.equino.registrado" },
    "source": { "type": "string", "format": "uri-reference" },
    "id": { "type": "string", "format": "uuid" },
    "time": { "type": "string", "format": "date-time" },
    "datacontenttype": { "type": "string", "const": "application/json" },
    "tenantid": { "type": "string", "format": "uuid" },
    "actorid": { "type": "string", "pattern": "^did:hayate:" },
    "epic": { "type": "string", "const": "UMA" },
    "motor": { "type": "string", "const": "UMA" },
    "aggregate_type": { "type": "string", "const": "Equino" },
    "aggregate_id": { "type": "string", "format": "uuid" },
    "event_version": { "type": "string", "const": "1.0" },
    "idempotency_key": { "type": "string", "format": "uuid" },
    "correlation_id": { "type": "string", "format": "uuid" },
    "data": {
      "type": "object",
      "required": ["equino_id", "did", "nombre", "sexo", "estado_vital", "tenant_id", "actor_id", "timestamp"],
      "properties": {
        "equino_id": { "type": "string", "format": "uuid" },
        "did": { "type": "string", "pattern": "^did:hayate:" },
        "nombre": { "type": "string" },
        "raza": { "type": "string" },
        "sexo": { "type": "string", "enum": ["Macho", "Hembra", "Capon"] },
        "fecha_nacimiento": { "type": "string", "format": "date" },
        "capa": { "type": "string" },
        "estado_vital": { "type": "string", "enum": ["NN", "Activo"] },
        "tenant_id": { "type": "string", "format": "uuid" },
        "identificadores": {
          "type": "array",
          "items": {
            "type": "object",
            "required": ["tipo", "valor", "verificado"],
            "properties": {
              "tipo": { "type": "string" },
              "valor": { "type": "string" },
              "verificado": { "type": "boolean" }
            }
          }
        },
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
| `equino:{id}` | String (JSON) | 300s | Cache de equino completo | `equino:550e8400-...` |
| `equino:did:{did}` | String (JSON) | 300s | Cache por DID | `equino:did:did:hayate:...` |
| `equino:microchip:{microchip}` | String (JSON) | 600s | Cache por microchip | `equino:microchip:032123456789012` |
| `equino:ueln:{ueln}` | String (JSON) | 600s | Cache por UELN | `equino:ueln:ARG001234567890` |
| `auth:token:{hash}` | String (JSON) | 300s | Cache de claims de token | `auth:token:abc123...` |
| `idempotency:{key}` | String (JSON) | 86400s | Cache de idempotency keys | `idempotency:idem-123` |
| `rate_limit:{tenant}:{endpoint}` | String (Integer) | 60s | Rate limiting counter | `rate_limit:tenant-123:POST_/v1/equinos` |
| `duplicate_check:{hash}` | String (JSON) | 3600s | Cache de resultados de ML | `duplicate_check:hash123` |

### 7.2. Ejemplo de Estructura JSON en Cache

```json
{
  "key": "equino:550e8400-e29b-41d4-a716-446655440000",
  "value": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "did": "did:hayate:550e8400-e29b-41d4-a716-446655440000",
    "nombre": "Relámpago",
    "raza": "Criollo",
    "sexo": "Macho",
    "fecha_nacimiento": "2020-05-15",
    "capa": "Tordillo",
    "estado_vital": "Activo",
    "tenant_id": "tenant-123-uuid",
    "version": 5,
    "created_at": "2026-12-10T14:30:00Z",
    "updated_at": "2026-12-10T15:00:00Z",
    "identificadores": [
      {
        "tipo": "Microchip",
        "valor": "032123456789012",
        "verificado": true
      }
    ],
    "propietario_activo": {
      "actor_did": "did:hayate:user-123",
      "tipo": "Santuario"
    }
  },
  "ttl": 300
}
```

---

## 8. Modelo de Datos para Storage (S3 WORM)

### 8.1. Estructura de Buckets y Objetos

**Bucket:** `hayate-worm-uma-documents`

**Estructura de Keys:**

```
s3://hayate-worm-uma-documents/
├── {tenant_id}/
│   └── {equino_id}/
│       └── {document_type}/
│           └── {document_id}_{timestamp}.{extension}
├── _ltv_archives/
│   └── {year}/
│       └── {month}/
│           └── {ltv_archive_id}.json
└── _system/
    └── {config, logs, etc.}
```

**Ejemplo de Key:**

```
s3://hayate-worm-uma-documents/tenant-123-uuid/550e8400-e29b-41d4-a716-446655440000/CertificadoNacimiento/doc-uuid-123_20261210T143000Z.pdf
```

### 8.2. Metadata de Objetos S3

| Metadata Key | Descripción | Ejemplo |
|--------------|-------------|---------|
| `x-amz-meta-equino-id` | ID del equino asociado | `550e8400-e29b-41d4-a716-446655440000` |
| `x-amz-meta-document-type` | Tipo de documento | `CertificadoNacimiento` |
| `x-amz-meta-hash-sha512` | Hash SHA-512 del contenido | `a1b2c3...` |
| `x-amz-meta-actor-did` | DID del actor que subió | `did:hayate:user-123` |
| `x-amz-meta-tenant-id` | ID del tenant | `tenant-123-uuid` |
| `x-amz-meta-firma-pqc` | Firma PQC (base64) | `ML-DSA-65_signature...` |
| `x-amz-meta-ltv-ref` | Referencia al LTV Archive | `ltv-archive-ref-123` |
| `x-amz-retention-mode` | Modo de retención (COMPLIANCE) | `COMPLIANCE` |
| `x-amz-retention-date` | Fecha de retención | `2046-12-10T14:30:00Z` |

---

## 9. Estrategias de Particionamiento y Escalabilidad

### 9.1. Particionamiento de Tablas

**Estrategia:** Particionamiento por `tenant_id` para aislamiento de datos y performance.

```sql
-- Ejemplo de particionamiento para uma.equinos
CREATE TABLE uma.equinos (
    -- ... columnas ...
) PARTITION BY LIST (tenant_id);

-- Particiones por tenant (ejemplo)
CREATE TABLE uma.equinos_tenant_123 PARTITION OF uma.equinos FOR VALUES IN ('tenant-123-uuid');
CREATE TABLE uma.equinos_tenant_456 PARTITION OF uma.equinos FOR VALUES IN ('tenant-456-uuid');
-- Default partition para tenants no específicos
CREATE TABLE uma.equinos_default PARTITION OF uma.equinos DEFAULT;
```

**Beneficios:**
- Queries por tenant son más rápidas (partition pruning)
- Backups por tenant son posibles
- Archiving de tenants inactivos es más fácil

### 9.2. Estrategias de Escalabilidad

| Estrategia | Descripción | Aplicación en UC01 |
|------------|-------------|-------------------|
| **Read Replicas** | Réplicas de lectura para queries | Consultas de perfil público |
| **Connection Pooling** | PgBouncer para manejar conexiones | API Gateway → PostgreSQL |
| **Sharding** | Particionamiento horizontal por tenant | Multi-tenant architecture |
| **Caching** | Redis para datos frecuentes | Equino by ID, DID, Microchip |
| **Archiving** | Mover datos antiguos a cold storage | Equinos fallecidos > 5 años |

---

## 10. Data Lineage y Trazabilidad

### 10.1. Flujo de Datos

```plantuml
@startuml UC01_Data_Lineage
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Data Lineage — UC01: Registrar Equino Identificado (疾風)

rectangle "📥 Fuentes de Datos" {
    rectangle "Coordinador\n(WebForm)" as WebForm
    rectangle "Rescatista\n(MobileApp)" as MobileApp
    rectangle "SENASA API" as SENASA
    rectangle "Stud Book API" as StudBook
}

rectangle "🔄 Procesamiento" {
    rectangle "API Gateway\n(Validación)" as API
    rectangle "UMA Engine\n(Transformación)" as UMA
    rectangle "ML Service\n(Detección Duplicados)" as ML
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
}

WebForm --> API : "JSON Request"
MobileApp --> API : "JSON Request"
API --> UMA : "Validated Command"
UM --> ML : "Data for duplicate check"
ML --> UMA : "Duplicate score"
UM --> PG : "INSERT/UPDATE"
UM --> Redis : "Cache write"
UM --> S3 : "Document upload"
UM --> Kafka : "Publish Event"
Kafka --> KIZUSHI : "Seal with PQC"
Kafka --> OMOTE : "Consume Event"
Kafka --> VITA : "Consume Event"
Kafka --> MATCH : "Consume Event"
Kafka --> NOTIFY : "Consume Event"

@enduml
```

### 10.2. Matriz de Data Lineage

| Dato | Origen | Transformación | Destino | Retención |
|------|--------|----------------|---------|-----------|
| **Equino Data** | WebForm/MobileApp | Validación + Enriquecimiento | PostgreSQL, Redis | Permanente |
| **Microchip** | WebForm/MobileApp/SENASA | Validación ISO 11784 | PostgreSQL, SENASA | Permanente |
| **UELN** | WebForm/MobileApp/StudBook | Validación UELN format | PostgreSQL, StudBook | Permanente |
| **DID** | UMA Engine (Generated) | UUID v4 + W3C DID format | PostgreSQL, KIZUSHI | Permanente |
| **Documentos** | WebForm/MobileApp | Hash SHA-512 + PQC Sign | S3 WORM, PostgreSQL | Permanente |
| **Eventos** | UMA Engine | CloudEvents 1.0 format | Kafka, KIZUSHI | 7 años (Kafka), Permanente (KIZUSHI) |
| **Audit Trail** | KIZUSHI | PQC + LTV Archive | KIZUSHI WORM | Permanente |

---

## 11. Seguridad y Privacidad de Datos

### 11.1. Row Level Security (RLS)

**Políticas implementadas:**

```sql
-- Ejemplo de política RLS para uma.equinos
CREATE POLICY equinos_tenant_isolation ON uma.equinos
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Política para administradores (pueden ver todos los tenants)
CREATE POLICY equinos_admin_access ON uma.equinos
    FOR ALL
    USING (current_setting('app.current_role') = 'admin');
```

### 11.2. Encriptación de Datos

| Tipo de Dato | Método de Encriptación | Clave |
|--------------|----------------------|-------|
| **PII en PostgreSQL** | AES-256-GCM (column-level) | KMS managed key |
| **Documentos en S3** | SSE-S3 (server-side) | AWS managed key |
| **Datos en tránsito** | TLS 1.3 | Certificate managed |
| **Cache en Redis** | No encriptado (red privada) | — |
| **Backups** | AES-256 | KMS managed key |

### 11.3. Data Masking para Perfiles Públicos

**Vista con masking:**

```sql
CREATE VIEW uma.equinos_public_profile AS
SELECT 
    id,
    did,
    nombre,
    raza,
    sexo,
    EXTRACT(YEAR FROM fecha_nacimiento) as anio_nacimiento, -- Solo año
    capa,
    estado_vital,
    -- Microchip enmascarado
    CONCAT(LEFT(microchip.valor, 3), '****', RIGHT(microchip.valor, 3)) as microchip_publico,
    -- UELN enmascarado
    CONCAT(LEFT(ueln.valor, 3), '****', RIGHT(ueln.valor, 3)) as ueln_publico,
    -- Ubicación generalizada
    region_general
FROM uma.equinos e
LEFT JOIN uma.identificadores microchip ON e.id = microchip.equino_id AND microchip.tipo = 'Microchip'
LEFT JOIN uma.identificadores ueln ON e.id = ueln.equino_id AND ueln.tipo = 'UELN'
WHERE e.deleted_at IS NULL;
```

### 11.4. Políticas de Retención de Datos

| Tipo de Dato | Retención Activa | Archivado | Eliminación |
|--------------|------------------|-----------|-------------|
| **Equinos activos** | Permanente | N/A | Nunca (soft delete) |
| **Equinos fallecidos** | 5 años | 20 años | Auto (crypto-shredding) |
| **Identificadores** | Permanente | N/A | Nunca |
| **Propietarios** | Duración relación + 7 años | 7 años | Auto |
| **Documentos legales** | Permanente | N/A | Nunca |
| **Logs de auditoría** | 1 año | 7 años | Auto |
| **Cache Redis** | 5 minutos | N/A | Auto (TTL) |
| **Eventos Kafka** | 7 días | N/A | Auto (retention policy) |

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
V1__create_uma_schema.sql
V2__add_capa_column.sql
V3__create_atributos_versionados_table.sql
V4__add_rls_policies.sql
```

### 12.2. Ejemplo de Migration Script

```sql
-- V2__add_capa_column.sql
-- Agregar columna capa a la tabla equinos

ALTER TABLE uma.equinos 
ADD COLUMN IF NOT EXISTS capa VARCHAR(50);

-- Agregar índice para queries frecuentes
CREATE INDEX IF NOT EXISTS idx_equinos_capa ON uma.equinos(capa);

-- Actualizar datos existentes (si es necesario)
-- UPDATE uma.equinos SET capa = 'Desconocida' WHERE capa IS NULL;
```

### 12.3. Expand/Contract Pattern

Para cambios breaking (ej: renombrar columna):

1. **Expand:** Agregar nueva columna `capa_new`
2. **Migrate:** Copiar datos de `capa` a `capa_new`
3. **Update Code:** Usar `capa_new` en la aplicación
4. **Contract:** Eliminar columna `capa` antigua

---

## 13. ADRs de Modelo de Datos

### 13.1. ADR-DM-001: UUID v4 para Primary Keys

- **Estado**: ✅ Accepted
- **Contexto:** Necesidad de IDs únicos globales sin coordinación central.
- **Decisión:** Usar UUID v4 como primary key en todas las tablas.
- **Consecuencias:**
  - ✅ Unicidad global garantizada
  - ✅ No revela información de secuencia
  - ⚠️ 16 bytes vs 4 bytes de integer
  - ⚠️ Indexing menos eficiente que sequential IDs
  - ⚠️ Requiere `gen_random_uuid()` extension

### 13.2. ADR-DM-002: JSONB para Metadatos Flexibles

- **Estado**: ✅ Accepted
- **Contexto:** Diferentes tipos de identificadores y documentos requieren metadatos variables.
- **Decisión:** Usar JSONB para campos de metadatos en lugar de columnas fijas.
- **Consecuencias:**
  - ✅ Flexibilidad para diferentes tipos de datos
  - ✅ Schema evolution sin migrations
  - ✅ Queryable con operadores JSONB
  - ⚠️ Menor performance que columnas fijas
  - ⚠️ Validación de schema debe hacerse en aplicación
  - ⚠️ Indexing más complejo (GIN indexes)

### 13.3. ADR-DM-003: Soft Deletes con `deleted_at`

- **Estado**: ✅ Accepted
- **Contexto:** Los datos de equinos tienen valor histórico y legal; no deben eliminarse físicamente.
- **Decisión:** Implementar soft delete con columna `deleted_at` en todas las tablas.
- **Consecuencias:**
  - ✅ Preservación de datos históricos
  - ✅ Compliance con regulaciones de retención
  - ✅ Posibilidad de restaurar datos
  - ⚠️ Overhead de storage
  - ⚠️ Queries deben filtrar `deleted_at IS NULL`
  - ⚠️ Requiere cleanup periódico de datos muy antiguos

### 13.4. ADR-DM-004: Row Level Security (RLS) para Multi-Tenancy

- **Estado**: ✅ Accepted
- **Contexto:** Múltiples santuarios (tenants) comparten la misma base de datos; los datos deben estar aislados.
- **Decisión:** Implementar RLS en PostgreSQL con políticas basadas en `tenant_id`.
- **Consecuencias:**
  - ✅ Aislamiento de datos a nivel de base de datos
  - ✅ Prevención de fugas de datos entre tenants
  - ✅ Compliance con regulaciones de privacidad
  - ⚠️ Overhead de performance en queries
  - ⚠️ Complejidad de gestión de políticas
  - ⚠️ Requiere `current_setting('app.current_tenant_id')` en cada sesión

### 13.5. ADR-DM-005: Particionamiento por `tenant_id`

- **Estado**: ✅ Accepted
- **Contexto:** El sistema crecerá a miles de santuarios con millones de equinos.
- **Decisión:** Implementar table partitioning por `tenant_id` para mejorar performance y facilitar backups.
- **Consecuencias:**
  - ✅ Mejor performance en queries por tenant
  - ✅ Escalabilidad horizontal
  - ✅ Facilita backup por tenant
  - ⚠️ Complejidad de implementación
  - ⚠️ Requiere PostgreSQL 10+
  - ⚠️ Queries cross-tenant más lentas

### 13.6. ADR-DM-006: Encriptación de Columnas para PII

- **Estado**: ✅ Accepted
- **Contexto:** Datos personales de propietarios (email, teléfono, DNI) requieren protección adicional.
- **Decisión:** Encriptar columnas PII con AES-256-GCM a nivel de aplicación (no TDE).
- **Consecuencias:**
  - ✅ Protección de PII incluso si la BD es comprometida
  - ✅ Compliance con GDPR Art. 32
  - ⚠️ Overhead de CPU para encriptación/desencriptación
  - ⚠️ Complejidad de gestión de claves
  - ⚠️ Queries sobre columnas encriptadas son más lentas

---

## 14. Riesgos Específicos

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-DM-001** | Data leakage entre tenants por fallo de RLS | 2 | 5 | 10 | Testing exhaustivo de políticas RLS + audit | Security Engineer |
| **RISK-DM-002** | Performance degradation por JSONB queries | 3 | 3 | 9 | GIN indexes + query optimization | DBA Lead |
| **RISK-DM-003** | UUID fragmentation en índices | 3 | 2 | 6 | UUIDv7 (time-ordered) en lugar de UUIDv4 | DBA Lead |
| **RISK-DM-004** | Soft deletes acumulan datos innecesarios | 4 | 2 | 8 | Automated cleanup job + archiving strategy | Data Engineer |
| **RISK-DM-005** | Schema migration falla en producción | 2 | 5 | 10 | Blue-green deployment + rollback plan | DevOps Lead |

---

## 15. Referencias Cruzadas

### 15.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `05_Data_Dictionary.md` | Diccionario de datos global |
| `08_Final_Class_Design.md` | Clases que mapean a tablas |
| `09_Modern_Artifacts.md` | Data Flow Diagrams |
| `11_UC_Specific_Security_Threats.md` | Amenazas a datos |
| `13_Test_Strategy_and_Acceptance.md` | Tests de modelo de datos |

### 15.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `09_Cryptographic_Standards.md` | Encriptación de datos |
| `11_Privacy_Framework.md` | Privacidad y retención |
| `Data_Strategy.md` | Estrategia global de datos |

### 15.3. Estándares Externos

| Estándar | Organización | URL | Aplicación |
|----------|--------------|-----|------------|
| **SQL:2016** | ISO/IEC | https://www.iso.org/ | Lenguaje de base de datos |
| **JSON Schema** | IETF | https://json-schema.org/ | Validación de JSON |
| **CloudEvents** | CNCF | https://cloudevents.io/ | Formato de eventos |
| **GDPR** | UE | https://gdpr.eu/ | Protección de datos |
| **PCI-DSS** | PCI SSC | https://www.pcisecuritystandards.org/ | Seguridad de pagos (si aplica) |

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

---

## 16. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-10 | Gastón Ruiz | Creación inicial del modelo de datos específico con ERD, schema PostgreSQL, JSON Schemas, CloudEvents, Redis cache, S3 storage, RLS, particionamiento, data lineage, seguridad/privacidad, migración y 6 ADRs |

---

## 17. Anexos

- **Anexo A:** Schema PostgreSQL completo (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/schema.sql`)
- **Anexo B:** JSON Schemas para APIs (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/json-schemas/`)
- **Anexo C:** CloudEvents Schemas (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/cloudevents-schemas/`)
- **Anexo D:** Redis Data Structures (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/redis-structures.md`)
- **Anexo E:** S3 Bucket Policy (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/s3-policy.json`)
- **Anexo F:** RLS Policies (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/rls-policies.sql`)
- **Anexo G:** Migration Scripts (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/migrations/`)
- **Anexo H:** Data Dictionary Global (`00_Global/G_Gobierno_Documental/05_Data_Dictionary.md`)
- **Anexo I:** PostgreSQL Documentation (`https://www.postgresql.org/docs/`)
- **Anexo J:** JSON Schema Specification (`https://json-schema.org/`)
- **Anexo K:** CloudEvents Specification (`https://cloudevents.io/`)
- **Anexo L:** GDPR Data Protection Guidelines (`https://gdpr.eu/`)

---

<div align="center">
<i>馬 — "Caballo" — El modelo de datos como fundamento de la identidad digital equina en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-01 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>📊 Este documento contiene el modelo de datos específico del UC UMA-01. Acceso obligatorio para Data Architects, DBAs y Backend Developers.</i>
</div>