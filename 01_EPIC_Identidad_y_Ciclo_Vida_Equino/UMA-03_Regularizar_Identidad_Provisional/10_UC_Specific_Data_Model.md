# 10_UC_Specific_Data_Model — Modelo de Datos Específico del UC UMA-03: Regularizar Identidad Provisional

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-03 — Regularizar Identidad Provisional  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-16  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Modelo de Datos Específico — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Data Architects, DBAs, Backend Developers, Security Engineers, DPOs, Legal Counsel y auditores de compliance regulatorio  
> **Estándar de Referencia:** SQL:2016, JSON Schema Draft 2020-12, CloudEvents 1.0.2, ISO 11179 (Metadata Registry), Ley 14.346, SENASA Res. 211/2019, GDPR Art. 25, W3C DID Core  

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

Este **UC-Specific Data Model** define la **estructura de datos exacta** necesaria para implementar el caso de uso **UMA-03: Regularizar Identidad Provisional**. A diferencia de los UCs de creación (UMA-01 y UMA-02), este UC se centra en una **operación de actualización compleja y atómica** que implica:

1. **Migración de identidad**: De DID provisional (`did:hayate:nn:{uuid}`) a DID definitivo (`did:hayate:{uuid}`)
2. **Transición de estado vital**: De `NN` a `Activo`
3. **Vinculación de identificadores regulatorios**: Microchip (SENASA) y/o UELN (Stud Book)
4. **Gestión de ciclo de vida administrativo**: Cancelación de alertas y resolución de Legal Hold
5. **Preservación de historial**: Audit trail completo de la migración
6. **Notificaciones regulatorias**: Comunicación automática con SENASA y Stud Books

Este documento traduce el modelo de dominio lógico en esquemas físicos y lógicos específicos para cada tecnología del stack (PostgreSQL, Redis, S3, Kafka), asegurando que los datos se almacenen, consulten y transmitan de manera eficiente, segura, escalable y **regulatoriamente compliant**.

### 1.2. Propósito

1. **Definir el esquema físico** de PostgreSQL para las entidades de UC03
2. **Especificar contratos de datos** para APIs (JSON Schema) y Eventos (CloudEvents)
3. **Diseñar estructuras de cache** en Redis para performance
4. **Establecer políticas de almacenamiento** en S3 WORM para documentos
5. **Garantizar integridad transaccional** mediante ACID y Unit of Work
6. **Garantizar seguridad y privacidad** mediante RLS, encriptación y audit trail
7. **Planificar la escalabilidad** mediante particionamiento
8. **Servir como fuente de verdad** para DBAs y desarrolladores backend
9. **Facilitar la trazabilidad** de datos desde el origen hasta el consumo
10. **Cumplir compliance regulatorio** (Ley 14.346, SENASA Res. 211/2019, GDPR Art. 25, W3C DID Core)

### 1.3. Alcance

Este documento cubre:

- ✅ **Modelo Lógico (ERD)** específico para UC03 con 9 entidades principales
- ✅ **Modelo Físico (DDL)** para PostgreSQL 15+ con 9 tablas, constraints, índices, RLS, triggers
- ✅ **JSON Schemas** para Request/Response de API (RegularizarEquino, EquinoRegularizadoResponse)
- ✅ **CloudEvents Schema** para 5 eventos de dominio (EquinoRegularizado, DIDMigrado, LegalHoldResuelto, AlertasCanceladas, IdentificadoresVinculados)
- ✅ **Redis Data Structures** para cache e idempotencia
- ✅ **S3 Object Structure** para documentos y LTV Archives
- ✅ **Row Level Security (RLS)** para multi-tenancy
- ✅ **Estrategias de particionamiento** y escalabilidad
- ✅ **Data Lineage** y flujos de datos con clasificación de sensibilidad regulatoria
- ✅ **Políticas de encriptación** y privacidad
- ✅ **Estrategia de migración** de esquema
- ✅ **8 ADRs** de modelado de datos específicos de UC03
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
| `04_Initial_Domain_Model.md` (UMA-03) | **Fuente**: entidades y VOs que se mapean a tablas |
| `08_Final_Class_Design.md` (UMA-03) | **Refina**: clases concretas con atributos |
| `09_Modern_Artifacts.md` (UMA-03) | **Complementa**: Data Flow Diagrams |
| `11_UC_Specific_Security_Threats.md` (UMA-03) | **Protege**: amenazas a datos |
| `10_Privacy_Retention_LegalHold.md` (EPIC) | **Rige**: políticas de privacidad y retención |
| `02_Equine_Lifecycle_State_Model.md` (EPIC) | **Complementa**: máquina de estados |

---

## 2. Principios de Modelado de Datos

### 2.1. Los 14 Principios

| # | Principio | Descripción | Implementación en UC03 |
|---|-----------|-------------|----------------------|
| **DM1** | **Single Source of Truth** | Cada dato tiene una única fuente autorizada | `uma.equinos` es la fuente de identidad |
| **DM2** | **Normalization (3NF)** | Minimizar redundancia | Tablas separadas para identificadores, historial, alertas |
| **DM3** | **Immutability for Audit** | Los datos históricos no se modifican | `uma.historial_estados` es append-only |
| **DM4** | **Soft Deletes** | Los datos no se borran físicamente | Columna `deleted_at` en todas las tablas |
| **DM5** | **Multi-Tenancy Isolation** | Datos de tenants aislados | RLS (Row Level Security) por `tenant_id` |
| **DM6** | **Encryption at Rest** | Datos sensibles cifrados | AES-256-GCM para PII |
| **DM7** | **Type Safety** | Tipos de datos estrictos | UUID, TIMESTAMPTZ, ENUMs, CHECK constraints |
| **DM8** | **Performance by Design** | Índices para queries críticos | Índices B-Tree en DID, microchip, UELN |
| **DM9** | **Scalability** | Diseñado para crecer | Particionamiento por `tenant_id` |
| **DM10** | **Privacy by Default** | Minimización de datos expuestos | Vistas con masking para perfiles públicos |
| **DM11** | **Regulatory Compliance by Design** | Cumplimiento normativo integrado | Ley 14.346, SENASA, GDPR Art. 25 |
| **DM12** | **Atomic Identity Migration** | Migración de DID atómica | Transacción ACID compleja |
| **DM13** | **Historical Preservation** | Preservación de DID provisional | `historial_estados.did_provisional_anterior` |
| **DM14** | **Unit of Work Pattern** | Operaciones atómicas agrupadas | Transacción con 6 operaciones en paralelo |

### 2.2. Comparación: Modelo UMA-01 vs. UMA-02 vs. UMA-03

| Aspecto | UMA-01 (Identificado) | UMA-02 (NN) | UMA-03 (Regularización) |
|---------|----------------------|-------------|------------------------|
| **Operación principal** | INSERT | INSERT | **UPDATE + INSERT** |
| **Tabla principal** | `uma.equinos` | `uma.equinos_nn` | `uma.equinos` (update) |
| **DID** | Definitivo desde inicio | Provisional | **Migración** provisional → definitivo |
| **Estado vital** | Activo desde inicio | NN desde inicio | **Transición** NN → Activo |
| **Identificadores** | Obligatorios al crear | Ninguno | **Obligatorios** al regularizar |
| **Tablas nuevas** | 5 | 8 | **3** (+ historial_estados, did_migracion, + updates) |
| **Transacciones** | Simples | Simples | **Complejas** (6 operaciones ACID) |
| **Audit trail** | Básico | Básico | **Exhaustivo** (migración + transición) |
| **Regulatory** | Opcional | Opcional | **Obligatorio** (SENASA, Stud Book) |
| **Legal Hold** | No aplica | Opcional | **Debe resolverse** |
| **Alertas** | No aplica | 4 creadas | **4 canceladas** |
| **Notificaciones** | NOTIFY | NOTIFY | **SENASA + Stud Book + NOTIFY** |

---

## 3. Modelo Lógico de Datos (ERD)

### 3.1. Diagrama Entidad-Relación

```plantuml
@startuml UC03_ERD
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9
skinparam entity {
    BackgroundColor #E3F2FD
    BorderColor #1976D2
}

title Modelo Lógico de Datos (ERD) — UC03 (疾風)

entity "uma.equinos" as equinos {
  * id : UUID <<PK>>
  --
  did_provisional : VARCHAR(255) <<UK>>
  did_definitivo : VARCHAR(255) <<UK>>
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

entity "uma.historial_estados" as historial_estados {
  * id : UUID <<PK>>
  --
  equino_id : UUID <<FK>>
  estado_anterior : estado_vital_enum
  estado_nuevo : estado_vital_enum
  did_provisional_anterior : VARCHAR(255)
  did_definitivo_nuevo : VARCHAR(255)
  razon : VARCHAR(500)
  actor_did : VARCHAR(255)
  fecha_transicion : TIMESTAMPTZ
}

entity "uma.alertas_regularizacion" as alertas {
  * id : UUID <<PK>>
  --
  equino_id : UUID <<FK>>
  tipo_alerta : tipo_alerta_enum
  fecha_programada : TIMESTAMPTZ
  destinatarios : JSONB
  enviada : BOOLEAN
  cancelada : BOOLEAN
  fecha_cancelacion : TIMESTAMPTZ
}

entity "uma.denuncias_asociadas" as denuncias {
  * id : UUID <<PK>>
  --
  equino_id : UUID <<FK, UK>>
  numero_denuncia : VARCHAR(100)
  organismo : VARCHAR(100)
  fecha_denuncia : TIMESTAMPTZ
  denunciante_did : VARCHAR(255)
  zkp_proof : TEXT
  legal_hold_activado : BOOLEAN
}

entity "uma.did_migracion" as did_migracion {
  * id : UUID <<PK>>
  --
  equino_id : UUID <<FK, UK>>
  did_provisional : VARCHAR(255)
  did_definitivo : VARCHAR(255)
  fecha_migracion : TIMESTAMPTZ
  actor_did : VARCHAR(255)
  ltv_archive_ref : VARCHAR(255)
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
}

entity "uma.genealogias" as genealogias {
  * id : UUID <<PK>>
  --
  equino_id : UUID <<FK, UK>>
  padre_did : VARCHAR(255)
  madre_did : VARCHAR(255)
  coeficiente_consanguinidad : DECIMAL(5,4)
}

entity "uma.documentos" as documentos {
  * id : UUID <<PK>>
  --
  equino_id : UUID <<FK>>
  tipo : tipo_documento_enum
  url : TEXT
  hash_sha512 : VARCHAR(128)
  firma_pqc : JSONB
}

equinos ||--o{ identificadores : "tiene 0..*"
equinos ||--o{ historial_estados : "tiene 1..*"
equinos ||--o{ alertas : "tiene 0..*"
equinos ||--o| denuncias : "vinculada 0..1"
equinos ||--o| did_migracion : "migración 0..1"
equinos ||--o{ propietarios : "historial 0..*"
equinos ||--o| genealogias : "tiene 0..1"
equinos ||--o{ documentos : "tiene 0..*"

note right of equinos
  **Aggregate Root**
  - Migración de DID
  - Transición de estado
  - Partitioned by tenant_id
  - RLS enabled
  - Optimistic locking (version)
end note

note right of historial_estados
  **Audit Trail Inmutable:**
  - Append-only
  - Preserva DID provisional
  - Registra transición NN → Activo
end note

note right of did_migracion
  **Migración de Identidad:**
  - DID provisional → definitivo
  - Firma PQC + LTV
  - Trazabilidad completa
end note

note right of denuncias
  **Legal Hold:**
  - Resolución con HOUSHI
  - ZKP para anonimato
  - Bloquea eliminación
end note

@enduml
```

### 3.2. Descripción de Entidades

| Entidad | Tipo | Descripción | Cardinalidad con Equino | Operación en UC03 |
|---------|------|-------------|------------------------|-------------------|
| **equinos** | Aggregate Root | Datos principales del equino (actualización) | 1 | UPDATE (DID, estado, version) |
| **identificadores** | Entity | Identificadores únicos (microchip/UELN) | 0..* | INSERT (nuevos identificadores) |
| **historial_estados** | Entity | Historial de transiciones de estado | 1..* | INSERT (nueva transición NN → Activo) |
| **alertas_regularizacion** | Entity | Alertas de regularización | 0..* | UPDATE (cancelación de pendientes) |
| **denuncias_asociadas** | Entity | Denuncia vinculada (Legal Hold) | 0..1 | UPDATE (resolución de Legal Hold) |
| **did_migracion** | Entity | Registro de migración de DID | 0..1 | INSERT (nueva migración) |
| **propietarios** | Entity | Historial de propietarios | 0..* | UPDATE (verificación de propiedad) |
| **genealogias** | Entity | Árbol genealógico | 0..1 | INSERT (opcional, si se proporciona) |
| **documentos** | Entity | Documentos asociados | 0..* | INSERT (opcional, si se adjuntan) |

### 3.3. Value Objects (Embedded en Tablas)

| Value Object | Tabla | Columna | Tipo | Descripción |
|--------------|-------|---------|------|-------------|
| **DIDProvisional** | equinos | did_provisional | VARCHAR(255) | `did:hayate:nn:{uuid}` (preservado) |
| **DIDDefinitivo** | equinos | did_definitivo | VARCHAR(255) | `did:hayate:{uuid}` (nuevo) |
| **DIDProvisional** | historial_estados | did_provisional_anterior | VARCHAR(255) | Preservado en historial |
| **DIDDefinitivo** | historial_estados | did_definitivo_nuevo | VARCHAR(255) | Registrado en historial |
| **DIDProvisional** | did_migracion | did_provisional | VARCHAR(255) | Registro de migración |
| **DIDDefinitivo** | did_migracion | did_definitivo | VARCHAR(255) | Registro de migración |
| **EstadoVital** | equinos | estado_vital | ENUM | NN → Activo (transición) |
| **EstadoVital** | historial_estados | estado_anterior, estado_nuevo | ENUM | NN, Activo |
| **TransicionEstado** | historial_estados | (implícito) | — | NN → Activo con razón |
| **Microchip** | identificadores | valor | VARCHAR(15) | Si tipo = Microchip |
| **UELN** | identificadores | valor | VARCHAR(15) | Si tipo = UELN |
| **FirmaHibrida** | documentos | firma_pqc | JSONB | Si se adjuntan documentos |

---

## 4. Modelo Físico de Datos (PostgreSQL)

### 4.1. Enumeraciones Personalizadas

```sql
-- Schema creation
CREATE SCHEMA IF NOT EXISTS uma;

-- Custom Enums (reutilizados de UC01/UC02)
CREATE TYPE uma.sexo_enum AS ENUM ('Macho', 'Hembra', 'Capon');
CREATE TYPE uma.estado_vital_enum AS ENUM ('NN', 'Activo', 'En_Rescate', 'En_Rehabilitacion', 'Adoptado', 'Retirado', 'Fallecido', 'NoRegularizado');
CREATE TYPE uma.tipo_identificador_enum AS ENUM ('DID', 'Microchip', 'UELN', 'RegistroSENASA', 'RegistroFEI', 'RegistroStudBook', 'NombreRegistrado', 'Tattoo', 'Otro');
CREATE TYPE uma.tipo_propietario_enum AS ENUM ('Particular', 'Santuario', 'Haras', 'Federacion', 'Estado', 'Otro');
CREATE TYPE uma.tipo_documento_enum AS ENUM ('CertificadoNacimiento', 'CertificadoDefuncion', 'ContratoAdopcion', 'ContratoTransferencia', 'CertificadoSanitario', 'CertificadoVacunacion', 'CertificadoDNA', 'CertificadoCompetencia', 'PasaporteVida', 'Foto', 'Video', 'Otro');
CREATE TYPE uma.tipo_alerta_enum AS ENUM ('A_30_DIAS', 'A_7_DIAS', 'EN_DEADLINE', 'POST_DEADLINE_7_DIAS', 'ESCALAMIENTO_SENASA');
```

### 4.2. Tabla Principal: `uma.equinos` (Actualización)

```sql
-- Actualización de tabla existente para soportar DID definitivo
ALTER TABLE uma.equinos 
ADD COLUMN IF NOT EXISTS did_definitivo VARCHAR(255) UNIQUE;

-- Constraint para validar formato de DID definitivo
ALTER TABLE uma.equinos
ADD CONSTRAINT chk_equinos_did_definitivo_format 
CHECK (did_definitivo IS NULL OR did_definitivo ~ '^did:hayate:[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$');

-- Constraint para validar transición de estado
ALTER TABLE uma.equinos
ADD CONSTRAINT chk_equinos_estado_vital_transition
CHECK (
  -- Solo se permite transición de NN a Activo (o estados posteriores)
  estado_vital IN ('Activo', 'En_Rescate', 'En_Rehabilitacion', 'Adoptado', 'Retirado', 'Fallecido', 'NoRegularizado')
);

-- Índices adicionales para UC03
CREATE INDEX IF NOT EXISTS idx_equinos_did_definitivo ON uma.equinos(did_definitivo);
CREATE INDEX IF NOT EXISTS idx_equinos_estado_vital_nn ON uma.equinos(estado_vital) WHERE estado_vital = 'NN';
CREATE INDEX IF NOT EXISTS idx_equinos_tenant_estado_nn ON uma.equinos(tenant_id, estado_vital) WHERE estado_vital = 'NN';

-- Trigger para auditar cambios de estado vital
CREATE OR REPLACE FUNCTION uma.audit_estado_vital_change()
RETURNS TRIGGER AS $$
BEGIN
  IF OLD.estado_vital IS DISTINCT FROM NEW.estado_vital THEN
    -- Insertar en historial_estados automáticamente
    INSERT INTO uma.historial_estados (
      equino_id,
      estado_anterior,
      estado_nuevo,
      did_provisional_anterior,
      did_definitivo_nuevo,
      razon,
      actor_did,
      fecha_transicion
    ) VALUES (
      NEW.id,
      OLD.estado_vital,
      NEW.estado_vital,
      OLD.did_provisional,
      NEW.did_definitivo,
      'Transición automática por update',
      current_setting('app.current_actor_did', true),
      NOW()
    );
  END IF;
  RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER equinos_estado_vital_audit
  AFTER UPDATE ON uma.equinos
  FOR EACH ROW
  WHEN (OLD.estado_vital IS DISTINCT FROM NEW.estado_vital)
  EXECUTE FUNCTION uma.audit_estado_vital_change();
```

### 4.3. Tabla Nueva: `uma.historial_estados`

```sql
-- Tabla de historial de transiciones de estado (append-only)
CREATE TABLE uma.historial_estados (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    equino_id UUID NOT NULL REFERENCES uma.equinos(id) ON DELETE CASCADE,
    estado_anterior uma.estado_vital_enum NOT NULL,
    estado_nuevo uma.estado_vital_enum NOT NULL,
    did_provisional_anterior VARCHAR(255),
    did_definitivo_nuevo VARCHAR(255),
    razon VARCHAR(500) NOT NULL,
    actor_did VARCHAR(255) NOT NULL,
    fecha_transicion TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints
    CONSTRAINT chk_historial_estados_transicion_valida CHECK (
      -- Solo se permiten transiciones válidas según máquina de estados
      (estado_anterior = 'NN' AND estado_nuevo = 'Activo') OR
      (estado_anterior = 'Activo' AND estado_nuevo IN ('En_Rescate', 'Retirado', 'Fallecido')) OR
      (estado_anterior = 'En_Rescate' AND estado_nuevo IN ('En_Rehabilitacion', 'Fallecido')) OR
      (estado_anterior = 'En_Rehabilitacion' AND estado_nuevo IN ('Activo', 'Adoptado', 'Retirado', 'Fallecido')) OR
      (estado_anterior = 'Adoptado' AND estado_nuevo IN ('Activo', 'Fallecido')) OR
      (estado_anterior = 'Retirado' AND estado_nuevo = 'Fallecido') OR
      (estado_anterior = 'NN' AND estado_nuevo = 'NoRegularizado')
    ),
    CONSTRAINT chk_historial_estados_did_provisional CHECK (
      did_provisional_anterior IS NULL OR 
      did_provisional_anterior ~ '^did:hayate:nn:[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$'
    ),
    CONSTRAINT chk_historial_estados_did_definitivo CHECK (
      did_definitivo_nuevo IS NULL OR 
      did_definitivo_nuevo ~ '^did:hayate:[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$'
    ),
    CONSTRAINT chk_historial_estados_fechas CHECK (
      fecha_transicion <= NOW()
    )
);

-- Índices
CREATE INDEX idx_historial_estados_equino_id ON uma.historial_estados(equino_id);
CREATE INDEX idx_historial_estados_fecha_transicion ON uma.historial_estados(fecha_transicion DESC);
CREATE INDEX idx_historial_estados_estado_anterior ON uma.historial_estados(estado_anterior);
CREATE INDEX idx_historial_estados_estado_nuevo ON uma.historial_estados(estado_nuevo);
CREATE INDEX idx_historial_estados_did_provisional ON uma.historial_estados(did_provisional_anterior);
CREATE INDEX idx_historial_estados_did_definitivo ON uma.historial_estados(did_definitivo_nuevo);
CREATE INDEX idx_historial_estados_actor_did ON uma.historial_estados(actor_did);

-- Constraint para prevenir modificaciones (append-only)
CREATE OR REPLACE FUNCTION uma.prevent_historial_update()
RETURNS TRIGGER AS $$
BEGIN
  RAISE EXCEPTION 'No se permite modificar historial_estados. Tabla es append-only.';
  RETURN NULL;
END;
$$ language 'plpgsql';

CREATE TRIGGER historial_estados_no_update
  BEFORE UPDATE ON uma.historial_estados
  FOR EACH ROW
  EXECUTE FUNCTION uma.prevent_historial_update();

CREATE TRIGGER historial_estados_no_delete
  BEFORE DELETE ON uma.historial_estados
  FOR EACH ROW
  EXECUTE FUNCTION uma.prevent_historial_update();

-- RLS
ALTER TABLE uma.historial_estados ENABLE ROW LEVEL SECURITY;
CREATE POLICY historial_estados_tenant_isolation ON uma.historial_estados
    FOR ALL
    USING (equino_id IN (SELECT id FROM uma.equinos WHERE tenant_id = current_setting('app.current_tenant_id')::UUID));

-- Grant para solo insertar (append-only)
REVOKE UPDATE, DELETE ON uma.historial_estados FROM PUBLIC;
GRANT INSERT, SELECT ON uma.historial_estados TO uma_app_role;
```

### 4.4. Tabla Nueva: `uma.did_migracion`

```sql
-- Tabla de auditoría de migración de DID
CREATE TABLE uma.did_migracion (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    equino_id UUID UNIQUE NOT NULL REFERENCES uma.equinos(id) ON DELETE CASCADE,
    did_provisional VARCHAR(255) NOT NULL,
    did_definitivo VARCHAR(255) NOT NULL,
    fecha_migracion TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    actor_did VARCHAR(255) NOT NULL,
    ltv_archive_ref VARCHAR(255),
    firma_pqc JSONB,
    metadata JSONB DEFAULT '{}',
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints
    CONSTRAINT chk_did_migracion_did_provisional CHECK (
      did_provisional ~ '^did:hayate:nn:[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$'
    ),
    CONSTRAINT chk_did_migracion_did_definitivo CHECK (
      did_definitivo ~ '^did:hayate:[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$'
    ),
    CONSTRAINT chk_did_migracion_diferentes CHECK (
      did_provisional != did_definitivo
    ),
    CONSTRAINT chk_did_migracion_firma_pqc CHECK (
      firma_pqc IS NULL OR (
        firma_pqc ? 'clasica' AND 
        firma_pqc ? 'pqc' AND 
        firma_pqc ? 'timestamp' AND 
        firma_pqc ? 'ltvArchiveRef'
      )
    )
);

-- Índices
CREATE INDEX idx_did_migracion_equino_id ON uma.did_migracion(equino_id);
CREATE INDEX idx_did_migracion_did_provisional ON uma.did_migracion(did_provisional);
CREATE INDEX idx_did_migracion_did_definitivo ON uma.did_migracion(did_definitivo);
CREATE INDEX idx_did_migracion_fecha_migracion ON uma.did_migracion(fecha_migracion DESC);
CREATE INDEX idx_did_migracion_actor_did ON uma.did_migracion(actor_did);
CREATE INDEX idx_did_migracion_ltv_archive_ref ON uma.did_migracion(ltv_archive_ref);

-- RLS
ALTER TABLE uma.did_migracion ENABLE ROW LEVEL SECURITY;
CREATE POLICY did_migracion_tenant_isolation ON uma.did_migracion
    FOR ALL
    USING (equino_id IN (SELECT id FROM uma.equinos WHERE tenant_id = current_setting('app.current_tenant_id')::UUID));

-- Trigger para auditar migraciones
CREATE OR REPLACE FUNCTION uma.audit_did_migracion()
RETURNS TRIGGER AS $$
BEGIN
  -- Log en KIZUSHI (via event publishing)
  -- Implementación en aplicación, no en BD
  RAISE NOTICE 'DID migración registrada para equino: %', NEW.equino_id;
  RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER did_migracion_audit
  AFTER INSERT ON uma.did_migracion
  FOR EACH ROW
  EXECUTE FUNCTION uma.audit_did_migracion();
```

### 4.5. Tabla: `uma.identificadores` (Actualización para UC03)

```sql
-- Actualización de tabla existente para soportar vinculación en regularización
ALTER TABLE uma.identificadores
ADD COLUMN IF NOT EXISTS fecha_vinculacion_regularizacion TIMESTAMPTZ;

ALTER TABLE una.identificadores
ADD COLUMN IF NOT EXISTS organismo_certificador VARCHAR(255);

ALTER TABLE uma.identificadores
ADD COLUMN IF NOT EXISTS fecha_verificacion TIMESTAMPTZ;

-- Constraint para validar formato de microchip
ALTER TABLE uma.identificadores
ADD CONSTRAINT chk_identificadores_microchip_format
CHECK (
  tipo != 'Microchip' OR 
  (valor ~ '^[0-9]{15}$' AND una.identificadores.validar_checksum_luhn(valor))
);

-- Función para validar checksum Luhn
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

-- Constraint para validar formato de UELN
ALTER TABLE uma.identificadores
ADD CONSTRAINT chk_identificadores_ueln_format
CHECK (
  tipo != 'UELN' OR 
  valor ~ '^[A-Z]{3}[A-Z0-9]{3}[0-9]{9}$'
);

-- Índices adicionales para UC03
CREATE INDEX IF NOT EXISTS idx_identificadores_equino_id_tipo ON uma.identificadores(equino_id, tipo);
CREATE INDEX IF NOT EXISTS idx_identificadores_verificado ON uma.identificadores(verificado) WHERE verificado = TRUE;
CREATE INDEX IF NOT EXISTS idx_identificadores_organismo_certificador ON uma.identificadores(organismo_certificador);
```

### 4.6. Tabla: `uma.alertas_regularizacion` (Actualización para UC03)

```sql
-- Actualización de tabla existente para soportar cancelación
ALTER TABLE uma.alertas_regularizacion
ADD COLUMN IF NOT EXISTS cancelada BOOLEAN NOT NULL DEFAULT FALSE;

ALTER TABLE uma.alertas_regularizacion
ADD COLUMN IF NOT EXISTS fecha_cancelacion TIMESTAMPTZ;

ALTER TABLE uma.alertas_regularizacion
ADD COLUMN IF NOT EXISTS motivo_cancelacion VARCHAR(500);

-- Constraint para validar cancelación
ALTER TABLE uma.alertas_regularizacion
ADD CONSTRAINT chk_alertas_cancelacion_fechas
CHECK (
  (cancelada = FALSE AND fecha_cancelacion IS NULL) OR
  (cancelada = TRUE AND fecha_cancelacion IS NOT NULL AND fecha_cancelacion >= created_at)
);

-- Constraint para validar motivo de cancelación
ALTER TABLE uma.alertas_regularizacion
ADD CONSTRAINT chk_alertas_motivo_cancelacion
CHECK (
  cancelada = FALSE OR 
  motivo_cancelacion IN ('Regularización exitosa', 'Equino fallecido', 'Cancelación manual', 'Error de sistema')
);

-- Índices adicionales para UC03
CREATE INDEX IF NOT EXISTS idx_alertas_regularizacion_cancelada ON uma.alertas_regularizacion(cancelada) WHERE cancelada = FALSE;
CREATE INDEX IF NOT EXISTS idx_alertas_regularizacion_fecha_cancelacion ON uma.alertas_regularizacion(fecha_cancelacion);
CREATE INDEX IF NOT EXISTS idx_alertas_regularizacion_motivo ON uma.alertas_regularizacion(motivo_cancelacion);

-- Función para cancelar alertas en batch
CREATE OR REPLACE FUNCTION uma.cancelar_alertas_regularizacion(p_equino_id UUID, p_motivo VARCHAR)
RETURNS INTEGER AS $$
DECLARE
  v_count INTEGER;
BEGIN
  UPDATE uma.alertas_regularizacion
  SET 
    cancelada = TRUE,
    fecha_cancelacion = NOW(),
    motivo_cancelacion = p_motivo
  WHERE 
    equino_id = p_equino_id 
    AND cancelada = FALSE
    AND fecha_programada >= NOW();
  
  GET DIAGNOSTICS v_count = ROW_COUNT;
  RETURN v_count;
END;
$$ language 'plpgsql';
```

### 4.7. Tabla: `uma.denuncias_asociadas` (Actualización para UC03)

```sql
-- Actualización de tabla existente para soportar resolución de Legal Hold
ALTER TABLE uma.denuncias_asociadas
ADD COLUMN IF NOT EXISTS fecha_resolucion TIMESTAMPTZ;

ALTER TABLE uma.denuncias_asociadas
ADD COLUMN IF NOT EXISTS actor_resolucion_did VARCHAR(255);

ALTER TABLE uma.denuncias_asociadas
ADD COLUMN IF NOT EXISTS motivo_resolucion VARCHAR(500);

-- Constraint para validar resolución
ALTER TABLE uma.denuncias_asociadas
ADD CONSTRAINT chk_denuncias_resolucion
CHECK (
  (legal_hold_activado = TRUE AND fecha_resolucion IS NULL) OR
  (legal_hold_activado = FALSE AND fecha_resolucion IS NOT NULL AND actor_resolucion_did IS NOT NULL)
);

-- Función para resolver Legal Hold
CREATE OR REPLACE FUNCTION uma.resolver_legal_hold(p_denuncia_id UUID, p_actor_did VARCHAR)
RETURNS VOID AS $$
BEGIN
  UPDATE uma.denuncias_asociadas
  SET 
    legal_hold_activado = FALSE,
    fecha_resolucion = NOW(),
    actor_resolucion_did = p_actor_did,
    motivo_resolucion = 'Denuncia archivada por autoridad competente'
  WHERE 
    id = p_denuncia_id
    AND legal_hold_activado = TRUE;
  
  IF NOT FOUND THEN
    RAISE EXCEPTION 'No se encontró denuncia activa con ID: %', p_denuncia_id;
  END IF;
END;
$$ language 'plpgsql';
```

### 4.8. Tabla Nueva: `uma.regularizaciones` (Tabla de Auditoría)

```sql
-- Tabla de auditoría de regularizaciones
CREATE TABLE uma.regularizaciones (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    equino_id UUID UNIQUE NOT NULL REFERENCES uma.equinos(id) ON DELETE CASCADE,
    fecha_regularizacion TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    actor_did VARCHAR(255) NOT NULL,
    tenant_id UUID NOT NULL,
    did_provisional_anterior VARCHAR(255) NOT NULL,
    did_definitivo_nuevo VARCHAR(255) NOT NULL,
    estado_anterior uma.estado_vital_enum NOT NULL,
    estado_nuevo uma.estado_vital_enum NOT NULL,
    identificadores_vinculados JSONB NOT NULL DEFAULT '[]',
    alertas_canceladas INTEGER NOT NULL DEFAULT 0,
    legal_hold_resuelto BOOLEAN NOT NULL DEFAULT FALSE,
    senasa_notificado BOOLEAN NOT NULL DEFAULT FALSE,
    studbook_notificado BOOLEAN NOT NULL DEFAULT FALSE,
    ltv_archive_ref VARCHAR(255),
    metadata JSONB DEFAULT '{}',
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints
    CONSTRAINT chk_regularizaciones_did_provisional CHECK (
      did_provisional_anterior ~ '^did:hayate:nn:[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$'
    ),
    CONSTRAINT chk_regularizaciones_did_definitivo CHECK (
      did_definitivo_nuevo ~ '^did:hayate:[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$'
    ),
    CONSTRAINT chk_regularizaciones_transicion CHECK (
      estado_anterior = 'NN' AND estado_nuevo = 'Activo'
    ),
    CONSTRAINT chk_regularizaciones_fechas CHECK (
      fecha_regularizacion <= NOW()
    )
);

-- Índices
CREATE INDEX idx_regularizaciones_equino_id ON uma.regularizaciones(equino_id);
CREATE INDEX idx_regularizaciones_fecha ON uma.regularizaciones(fecha_regularizacion DESC);
CREATE INDEX idx_regularizaciones_actor_did ON uma.regularizaciones(actor_did);
CREATE INDEX idx_regularizaciones_tenant_id ON uma.regularizaciones(tenant_id);
CREATE INDEX idx_regularizaciones_did_definitivo ON uma.regularizaciones(did_definitivo_nuevo);
CREATE INDEX idx_regularizaciones_legal_hold ON uma.regularizaciones(legal_hold_resuelto);
CREATE INDEX idx_regularizaciones_senasa ON uma.regularizaciones(senasa_notificado);
CREATE INDEX idx_regularizaciones_studbook ON uma.regularizaciones(studbook_notificado);

-- RLS
ALTER TABLE uma.regularizaciones ENABLE ROW LEVEL SECURITY;
CREATE POLICY regularizaciones_tenant_isolation ON uma.regularizaciones
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Trigger para auditar regularizaciones
CREATE OR REPLACE FUNCTION uma.audit_regularizacion()
RETURNS TRIGGER AS $$
BEGIN
  -- Log en KIZUSHI (via event publishing)
  RAISE NOTICE 'Regularización registrada para equino: %', NEW.equino_id;
  RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER regularizaciones_audit
  AFTER INSERT ON uma.regularizaciones
  FOR EACH ROW
  EXECUTE FUNCTION uma.audit_regularizacion();

-- Grant para solo insertar (append-only)
REVOKE UPDATE, DELETE ON uma.regularizaciones FROM PUBLIC;
GRANT INSERT, SELECT ON uma.regularizaciones TO uma_app_role;
```

### 4.9. Vistas con Data Masking para Perfiles Públicos

```sql
-- Vista pública de equinos regularizados (sin PII sensible)
CREATE VIEW uma.equinos_regularizados_public_profile AS
SELECT 
    e.id,
    e.did_definitivo,
    e.nombre,
    e.raza,
    e.sexo,
    e.fecha_nacimiento,
    e.capa,
    e.estado_vital,
    e.tenant_id,
    e.created_at,
    e.updated_at,
    -- Identificadores verificados (sanitizados)
    (SELECT ARRAY_AGG(
      CASE 
        WHEN i.tipo = 'Microchip' THEN CONCAT(LEFT(i.valor, 3), '****', RIGHT(i.valor, 3))
        WHEN i.tipo = 'UELN' THEN i.valor
        ELSE NULL
      END
    ) FROM uma.identificadores i WHERE i.equino_id = e.id AND i.verificado = TRUE AND i.activo = TRUE) AS identificadores_publicos,
    -- Fecha de regularización
    (SELECT fecha_regularizacion FROM uma.regularizaciones WHERE equino_id = e.id) AS fecha_regularizacion,
    -- Historial de estados (solo conteo)
    (SELECT COUNT(*) FROM uma.historial_estados WHERE equino_id = e.id) AS total_transiciones,
    -- Legal Hold (solo boolean)
    COALESCE((SELECT legal_hold_activado FROM uma.denuncias_asociadas WHERE equino_id = e.id), FALSE) AS legal_hold_activo
FROM uma.equinos e
WHERE e.deleted_at IS NULL
  AND e.estado_vital != 'NN';

-- Vista para auditores (con detalles completos)
CREATE VIEW uma.equinos_regularizados_audit_view AS
SELECT 
    e.*,
    r.fecha_regularizacion,
    r.actor_did AS regularizador_did,
    r.did_provisional_anterior,
    r.did_definitivo_nuevo,
    r.identificadores_vinculados,
    r.alertas_canceladas,
    r.legal_hold_resuelto,
    r.senasa_notificado,
    r.studbook_notificado,
    r.ltv_archive_ref,
    (SELECT COUNT(*) FROM uma.historial_estados WHERE equino_id = e.id) AS total_transiciones,
    (SELECT ARRAY_AGG(h.estado_anterior || ' → ' || h.estado_nuevo ORDER BY h.fecha_transicion) 
     FROM uma.historial_estados h WHERE h.equino_id = e.id) AS historial_transiciones,
    (SELECT d.numero_denuncia FROM uma.denuncias_asociadas d WHERE d.equino_id = e.id) AS denuncia_numero,
    (SELECT d.legal_hold_activado FROM uma.denuncias_asociadas d WHERE d.equino_id = e.id) AS denuncia_legal_hold
FROM uma.equinos e
LEFT JOIN uma.regularizaciones r ON e.id = r.equino_id
WHERE e.deleted_at IS NULL;

-- Grants
GRANT SELECT ON uma.equinos_regularizados_public_profile TO PUBLIC;
GRANT SELECT ON uma.equinos_regularizados_audit_view TO uma_audit_role;
REVOKE ALL ON uma.regularizaciones FROM PUBLIC;
REVOKE ALL ON uma.historial_estados FROM PUBLIC;
```

---

## 5. Modelo de Datos para APIs (JSON Schemas)

### 5.1. Request Schema: `RegularizarEquinoRequest`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "RegularizarEquinoRequest",
  "type": "object",
  "required": ["equino_id", "identificadores"],
  "properties": {
    "equino_id": {
      "type": "string",
      "format": "uuid",
      "description": "ID del equino NN a regularizar"
    },
    "identificadores": {
      "type": "array",
      "minItems": 1,
      "maxItems": 2,
      "items": {
        "type": "object",
        "required": ["tipo", "valor"],
        "properties": {
          "tipo": {
            "type": "string",
            "enum": ["Microchip", "UELN"],
            "description": "Tipo de identificador"
          },
          "valor": {
            "type": "string",
            "description": "Valor del identificador (15 dígitos para microchip, 15 chars para UELN)"
          },
          "organismo_certificador": {
            "type": "string",
            "description": "Organismo que certificó el identificador (SENASA, Stud Book)"
          }
        },
        "additionalProperties": false
      },
      "description": "Al menos un identificador (microchip y/o UELN)"
    },
    "genealogia": {
      "type": "object",
      "properties": {
        "padre_did": {
          "type": "string",
          "pattern": "^did:hayate:",
          "description": "DID del padre (opcional)"
        },
        "madre_did": {
          "type": "string",
          "pattern": "^did:hayate:",
          "description": "DID de la madre (opcional)"
        },
        "coeficiente_consanguinidad": {
          "type": "number",
          "minimum": 0,
          "maximum": 1,
          "description": "Coeficiente de consanguinidad (0-1)"
        },
        "certificado_dna_id": {
          "type": "string",
          "format": "uuid",
          "description": "ID del certificado DNA (opcional)"
        }
      },
      "additionalProperties": false,
      "description": "Genealogía opcional"
    },
    "documentos": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["tipo", "url", "hash_sha512"],
        "properties": {
          "tipo": {
            "type": "string",
            "enum": ["CertificadoNacimiento", "CertificadoSanitario", "CertificadoDNA", "CertificadoCompetencia", "Foto", "Video", "Otro"]
          },
          "url": {
            "type": "string",
            "format": "uri",
            "pattern": "^s3://hayate-worm/"
          },
          "hash_sha512": {
            "type": "string",
            "pattern": "^[a-f0-9]{128}$"
          },
          "firma_pqc": {
            "type": "object",
            "properties": {
              "clasica": { "type": "string" },
              "pqc": { "type": "string" },
              "timestamp": { "type": "string", "format": "date-time" },
              "ltv_archive_ref": { "type": "string" }
            }
          },
          "organismo_emisor": { "type": "string" },
          "tamano_bytes": { "type": "integer", "minimum": 1 },
          "mime_type": { "type": "string" }
        }
      },
      "maxItems": 10,
      "description": "Documentos adicionales opcionales (máx 10)"
    }
  },
  "additionalProperties": false
}
```

### 5.2. Response Schema: `EquinoRegularizadoResponse`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "EquinoRegularizadoResponse",
  "type": "object",
  "required": ["id", "did_provisional_anterior", "did_definitivo_nuevo", "estado_anterior", "estado_nuevo", "identificadores", "fecha_regularizacion", "alertas_canceladas", "version"],
  "properties": {
    "id": {
      "type": "string",
      "format": "uuid",
      "description": "ID único del equino"
    },
    "did_provisional_anterior": {
      "type": "string",
      "pattern": "^did:hayate:nn:[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$",
      "description": "DID provisional anterior"
    },
    "did_definitivo_nuevo": {
      "type": "string",
      "pattern": "^did:hayate:[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$",
      "description": "DID definitivo nuevo"
    },
    "estado_anterior": {
      "type": "string",
      "enum": ["NN"],
      "description": "Estado vital anterior"
    },
    "estado_nuevo": {
      "type": "string",
      "enum": ["Activo"],
      "description": "Estado vital nuevo"
    },
    "nombre": {
      "type": "string",
      "description": "Nombre del equino"
    },
    "identificadores": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["tipo", "valor", "verificado"],
        "properties": {
          "tipo": { "type": "string", "enum": ["Microchip", "UELN"] },
          "valor": { "type": "string" },
          "verificado": { "type": "boolean" },
          "organismo_certificador": { "type": "string" },
          "fecha_verificacion": { "type": "string", "format": "date-time" }
        }
      },
      "description": "Identificadores vinculados"
    },
    "genealogia": {
      "type": "object",
      "properties": {
        "padre_did": { "type": "string" },
        "madre_did": { "type": "string" },
        "coeficiente_consanguinidad": { "type": "number" }
      },
      "description": "Genealogía (si se proporcionó)"
    },
    "fecha_regularizacion": {
      "type": "string",
      "format": "date-time",
      "description": "Fecha de regularización"
    },
    "alertas_canceladas": {
      "type": "integer",
      "minimum": 0,
      "description": "Número de alertas canceladas"
    },
    "legal_hold_resuelto": {
      "type": "boolean",
      "description": "Si el Legal Hold fue resuelto"
    },
    "senasa_notificado": {
      "type": "boolean",
      "description": "Si se notificó a SENASA"
    },
    "studbook_notificado": {
      "type": "boolean",
      "description": "Si se notificó a Stud Book"
    },
    "ltv_archive_ref": {
      "type": "string",
      "description": "Referencia al LTV Archive del evento sellado"
    },
    "version": {
      "type": "integer",
      "minimum": 0,
      "description": "Versión del aggregate (optimistic locking)"
    },
    "historial_transiciones": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "estado_anterior": { "type": "string" },
          "estado_nuevo": { "type": "string" },
          "fecha": { "type": "string", "format": "date-time" },
          "razon": { "type": "string" }
        }
      },
      "description": "Historial de transiciones de estado"
    }
  },
  "additionalProperties": false
}
```

---

## 6. Modelo de Datos para Eventos (CloudEvents)

### 6.1. Schema: `EquinoRegularizado`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "EquinoRegularizado",
  "type": "object",
  "required": ["specversion", "type", "source", "id", "time", "datacontenttype", "data"],
  "properties": {
    "specversion": { "type": "string", "const": "1.0" },
    "type": { "type": "string", "const": "com.hayate.uma.equino.regularizado" },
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
      "required": ["equino_id", "did_provisional_anterior", "did_definitivo_nuevo", "estado_anterior", "estado_nuevo", "identificadores", "tenant_id", "actor_id", "timestamp"],
      "properties": {
        "equino_id": { "type": "string", "format": "uuid" },
        "did_provisional_anterior": { "type": "string", "pattern": "^did:hayate:nn:" },
        "did_definitivo_nuevo": { "type": "string", "pattern": "^did:hayate:" },
        "estado_anterior": { "type": "string", "enum": ["NN"] },
        "estado_nuevo": { "type": "string", "enum": ["Activo"] },
        "identificadores": {
          "type": "array",
          "items": {
            "type": "object",
            "properties": {
              "tipo": { "type": "string" },
              "valor": { "type": "string" },
              "verificado": { "type": "boolean" }
            }
          }
        },
        "alertas_canceladas": { "type": "integer" },
        "legal_hold_resuelto": { "type": "boolean" },
        "senasa_notificado": { "type": "boolean" },
        "studbook_notificado": { "type": "boolean" },
        "tenant_id": { "type": "string", "format": "uuid" },
        "actor_id": { "type": "string", "pattern": "^did:hayate:" },
        "timestamp": { "type": "string", "format": "date-time" }
      }
    }
  }
}
```

### 6.2. Schema: `DIDMigrado`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "DIDMigrado",
  "type": "object",
  "required": ["specversion", "type", "source", "id", "time", "datacontenttype", "data"],
  "properties": {
    "specversion": { "type": "string", "const": "1.0" },
    "type": { "type": "string", "const": "com.hayate.uma.did.migrado" },
    "source": { "type": "string", "format": "uri-reference" },
    "id": { "type": "string", "format": "uuid" },
    "time": { "type": "string", "format": "date-time" },
    "datacontenttype": { "type": "string", "const": "application/json" },
    "data": {
      "type": "object",
      "required": ["equino_id", "did_provisional", "did_definitivo", "ltv_archive_ref", "timestamp"],
      "properties": {
        "equino_id": { "type": "string", "format": "uuid" },
        "did_provisional": { "type": "string", "pattern": "^did:hayate:nn:" },
        "did_definitivo": { "type": "string", "pattern": "^did:hayate:" },
        "ltv_archive_ref": { "type": "string" },
        "timestamp": { "type": "string", "format": "date-time" }
      }
    }
  }
}
```

### 6.3. Schema: `LegalHoldResuelto`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "LegalHoldResuelto",
  "type": "object",
  "required": ["specversion", "type", "source", "id", "time", "datacontenttype", "data"],
  "properties": {
    "specversion": { "type": "string", "const": "1.0" },
    "type": { "type": "string", "const": "com.hayate.uma.legal.hold.resuelto" },
    "source": { "type": "string", "format": "uri-reference" },
    "id": { "type": "string", "format": "uuid" },
    "time": { "type": "string", "format": "date-time" },
    "datacontenttype": { "type": "string", "const": "application/json" },
    "data": {
      "type": "object",
      "required": ["equino_id", "denuncia_id", "actor_id", "timestamp"],
      "properties": {
        "equino_id": { "type": "string", "format": "uuid" },
        "denuncia_id": { "type": "string", "format": "uuid" },
        "actor_id": { "type": "string", "pattern": "^did:hayate:" },
        "timestamp": { "type": "string", "format": "date-time" }
      }
    }
  }
}
```

### 6.4. Schema: `AlertasCanceladas`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "AlertasCanceladas",
  "type": "object",
  "required": ["specversion", "type", "source", "id", "time", "datacontenttype", "data"],
  "properties": {
    "specversion": { "type": "string", "const": "1.0" },
    "type": { "type": "string", "const": "com.hayate.uma.alertas.canceladas" },
    "source": { "type": "string", "format": "uri-reference" },
    "id": { "type": "string", "format": "uuid" },
    "time": { "type": "string", "format": "date-time" },
    "datacontenttype": { "type": "string", "const": "application/json" },
    "data": {
      "type": "object",
      "required": ["equino_id", "alertas_canceladas_count", "motivo", "timestamp"],
      "properties": {
        "equino_id": { "type": "string", "format": "uuid" },
        "alertas_canceladas_count": { "type": "integer", "minimum": 0 },
        "motivo": { "type": "string", "enum": ["Regularización exitosa", "Equino fallecido", "Cancelación manual", "Error de sistema"] },
        "timestamp": { "type": "string", "format": "date-time" }
      }
    }
  }
}
```

### 6.5. Schema: `IdentificadoresVinculados`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "IdentificadoresVinculados",
  "type": "object",
  "required": ["specversion", "type", "source", "id", "time", "datacontenttype", "data"],
  "properties": {
    "specversion": { "type": "string", "const": "1.0" },
    "type": { "type": "string", "const": "com.hayate.uma.identificadores.vinculados" },
    "source": { "type": "string", "format": "uri-reference" },
    "id": { "type": "string", "format": "uuid" },
    "time": { "type": "string", "format": "date-time" },
    "datacontenttype": { "type": "string", "const": "application/json" },
    "data": {
      "type": "object",
      "required": ["equino_id", "identificadores", "timestamp"],
      "properties": {
        "equino_id": { "type": "string", "format": "uuid" },
        "identificadores": {
          "type": "array",
          "items": {
            "type": "object",
            "properties": {
              "tipo": { "type": "string" },
              "valor": { "type": "string" },
              "verificado": { "type": "boolean" },
              "organismo_certificador": { "type": "string" }
            }
          }
        },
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
| `equino:did_definitivo:{did}` | String (JSON) | 300s | Cache por DID definitivo | `equino:did_definitivo:did:hayate:...` |
| `equino:did_provisional:{did}` | String (JSON) | 300s | Cache por DID provisional | `equino:did_provisional:did:hayate:nn:...` |
| `equino:microchip:{microchip}` | String (JSON) | 600s | Cache por microchip | `equino:microchip:032123456789012` |
| `equino:ueln:{ueln}` | String (JSON) | 600s | Cache por UELN | `equino:ueln:ARG001234567890` |
| `regularizacion:pending:{equino_id}` | String (JSON) | 3600s | Cache de regularización en progreso | `regularizacion:pending:550e8400-...` |
| `regularizacion:idempotency:{key}` | String (JSON) | 86400s | Cache de idempotency keys | `regularizacion:idempotency:idem-123` |
| `auth:token:{hash}` | String (JSON) | 300s | Cache de claims de token | `auth:token:abc123...` |
| `owner:{actor_did}:{equino_id}` | String (Boolean) | 900s | Cache de verificación de propietario | `owner:did:hayate:...:550e8400-...` |
| `deadline:{equino_id}` | String (DateTime) | 3600s | Cache de deadline de regularización | `deadline:550e8400-...` |
| `legal_hold:{equino_id}` | String (Boolean) | 900s | Cache de estado de Legal Hold | `legal_hold:550e8400-...` |
| `alertas_pending:{equino_id}` | Sorted Set | 3600s | Alertas pendientes por equino | `alertas_pending:550e8400-...` |
| `regulatory:senasa:{microchip}` | String (JSON) | 86400s | Cache de validación SENASA | `regulatory:senasa:032123456789012` |
| `regulatory:studbook:{ueln}` | String (JSON) | 86400s | Cache de validación Stud Book | `regulatory:studbook:ARG001234567890` |
| `rate_limit:{tenant}:{endpoint}` | String (Integer) | 60s | Rate limiting counter | `rate_limit:tenant-123:POST_/v1/equinos/nn/{id}/regularizar` |

### 7.2. Ejemplo de Estructura JSON en Cache

```json
{
  "key": "equino:550e8400-e29b-41d4-a716-446655440000",
  "value": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "did_provisional": "did:hayate:nn:550e8400-e29b-41d4-a716-446655440000",
    "did_definitivo": "did:hayate:550e8400-e29b-41d4-a716-446655440000",
    "nombre": "Esperanza",
    "raza": "Criollo",
    "sexo": "Hembra",
    "fecha_nacimiento": "2020-05-15",
    "capa": "Tordillo",
    "estado_vital": "Activo",
    "tenant_id": "tenant-123-uuid",
    "version": 2,
    "created_at": "2026-09-10T14:30:00Z",
    "updated_at": "2026-12-10T14:30:00Z",
    "regularizacion": {
      "fecha": "2026-12-10T14:30:00Z",
      "actor_did": "did:hayate:coordinador-456",
      "identificadores": [
        { "tipo": "Microchip", "valor": "032123456789012", "verificado": true },
        { "tipo": "UELN", "valor": "ARG001234567890", "verificado": true }
      ],
      "alertas_canceladas": 4,
      "legal_hold_resuelto": false,
      "senasa_notificado": true,
      "studbook_notificado": true
    }
  },
  "ttl": 300
}
```

### 7.3. Estrategia de Invalidación de Cache

| Evento | Keys a Invalidar | Trigger |
|--------|------------------|---------|
| **Regularización exitosa** | `equino:{id}`, `equino:did_provisional:{did}`, `equino:did_definitivo:{did}`, `equino:microchip:{microchip}`, `equino:ueln:{ueln}`, `regularizacion:pending:{id}`, `deadline:{id}`, `legal_hold:{id}`, `alertas_pending:{id}` | POST /v1/equinos/nn/{id}/regularizar |
| **Migración de DID** | `equino:did_provisional:{did}`, `equino:did_definitivo:{did}` | DIDMigrado event |
| **Transición de estado** | `equino:{id}`, `equino:did_definitivo:{did}` | EquinoRegularizado event |
| **Cancelación de alertas** | `alertas_pending:{id}` | AlertasCanceladas event |
| **Resolución de Legal Hold** | `legal_hold:{id}` | LegalHoldResuelto event |
| **Validación regulatoria** | `regulatory:senasa:{microchip}`, `regulatory:studbook:{ueln}` | Regulatory validation |
| **Actualización de propietario** | `owner:{actor_did}:{equino_id}` | HITO update |

---

## 8. Modelo de Datos para Storage (S3 WORM)

### 8.1. Estructura de Buckets y Objetos

**Bucket Principal:** `hayate-worm-uma-regularizaciones`

**Estructura de Keys:**

```
s3://hayate-worm-uma-regularizaciones/
├── {tenant_id}/
│   └── {equino_id}/
│       └── regularizacion/
│           └── {fecha_regularizacion}_{actor_did}.json
├── {tenant_id}/
│   └── {equino_id}/
│       └── did_migracion/
│           └── {did_provisional}_{did_definitivo}.json
├── {tenant_id}/
│   └── {equino_id}/
│       └── documentos/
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
s3://hayate-worm-uma-regularizaciones/tenant-123-uuid/550e8400-e29b-41d4-a716-446655440000/regularizacion/20261210T143000Z_did:hayate:coordinador-456.json
```

### 8.2. Metadata de Objetos S3

| Metadata Key | Descripción | Ejemplo |
|--------------|-------------|---------|
| `x-amz-meta-equino-id` | ID del equino | `550e8400-e29b-41d4-a716-446655440000` |
| `x-amz-meta-tenant-id` | ID del tenant | `tenant-123-uuid` |
| `x-amz-meta-did-provisional` | DID provisional anterior | `did:hayate:nn:550e8400-...` |
| `x-amz-meta-did-definitivo` | DID definitivo nuevo | `did:hayate:550e8400-...` |
| `x-amz-meta-actor-did` | DID del actor que regularizó | `did:hayate:coordinador-456` |
| `x-amz-meta-estado-anterior` | Estado vital anterior | `NN` |
| `x-amz-meta-estado-nuevo` | Estado vital nuevo | `Activo` |
| `x-amz-meta-identificadores-count` | Número de identificadores vinculados | `2` |
| `x-amz-meta-alertas-canceladas` | Número de alertas canceladas | `4` |
| `x-amz-meta-legal-hold-resuelto` | Si Legal Hold fue resuelto | `false` |
| `x-amz-meta-senasa-notificado` | Si se notificó a SENASA | `true` |
| `x-amz-meta-studbook-notificado` | Si se notificó a Stud Book | `true` |
| `x-amz-meta-ltv-archive-ref` | Referencia al LTV Archive | `ltv-archive-ref-123` |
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
        "arn:aws:s3:::hayate-worm-uma-regularizaciones",
        "arn:aws:s3:::hayate-worm-uma-regularizaciones/*"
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
      "Resource": "arn:aws:s3:::hayate-worm-uma-regularizaciones/*",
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
      "Resource": "arn:aws:s3:::hayate-worm-uma-regularizaciones/*",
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
-- Ejemplo de particionamiento para uma.equinos
CREATE TABLE uma.equinos (
    -- ... columnas ...
) PARTITION BY LIST (tenant_id);

-- Particiones por tenant (ejemplo)
CREATE TABLE uma.equinos_tenant_123 PARTITION OF uma.equinos FOR VALUES IN ('tenant-123-uuid');
CREATE TABLE uma.equinos_tenant_456 PARTITION OF uma.equinos FOR VALUES IN ('tenant-456-uuid');
-- Default partition para tenants no específicos
CREATE TABLE uma.equinos_default PARTITION OF uma.equinos DEFAULT;

-- Particionamiento para uma.historial_estados
CREATE TABLE uma.historial_estados (
    -- ... columnas ...
) PARTITION BY LIST (equino_id);

-- Particionamiento automático basado en equinos
-- (Se crea una partición por cada equino)
```

**Beneficios:**
- Queries por tenant son más rápidas (partition pruning)
- Backups por tenant son posibles
- Archiving de tenants inactivos es más fácil
- Aislamiento de datos para compliance

### 9.2. Estrategias de Escalabilidad

| Estrategia | Descripción | Aplicación en UC03 |
|------------|-------------|-------------------|
| **Read Replicas** | Réplicas de lectura para queries | Consultas de perfil público |
| **Connection Pooling** | PgBouncer para manejar conexiones | API Gateway → PostgreSQL |
| **Sharding** | Particionamiento horizontal por tenant | Multi-tenant architecture |
| **Caching** | Redis para datos frecuentes | Equino by ID, DID, microchip, UELN |
| **Archiving** | Mover datos antiguos a cold storage | Historial > 5 años |
| **Event Sourcing** | Event Store para audit trail | KIZUSHI WORM |

### 9.3. Estrategia de Archiving

| Tipo de Dato | Retención Activa | Archivado | Eliminación |
|--------------|------------------|-----------|-------------|
| **Equinos regularizados** | Permanente | N/A | Nunca (soft delete) |
| **Historial de estados** | Permanente | N/A | Nunca (append-only) |
| **DID migración** | Permanente | N/A | Nunca (audit trail) |
| **Regularizaciones** | Permanente | N/A | Nunca (audit trail) |
| **Identificadores** | Permanente | N/A | Nunca |
| **Alertas canceladas** | 1 año | 7 años | Auto |
| **Denuncias resueltas** | Permanente | N/A | Nunca (Legal Hold) |
| **Documentos** | Permanente | N/A | Nunca (WORM) |
| **Logs de auditoría** | 1 año | 7 años | Auto |
| **Cache Redis** | 5 minutos | N/A | Auto (TTL) |
| **Eventos Kafka** | 7 días | N/A | Auto (retention policy) |

---

## 10. Data Lineage y Trazabilidad

### 10.1. Flujo de Datos

```plantuml
@startuml UC03_Data_Lineage
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Data Lineage — UC03: Regularizar Identidad Provisional (疾風)

rectangle "📥 Fuentes de Datos" {
    rectangle "Coordinador\n(WebForm)" as Coord
    rectangle "Veterinario\n(WebForm)" as Vet
    rectangle "Propietario\n(Portal)" as Prop
    rectangle "SENASA API" as SENASA
    rectangle "Stud Book API" as StudBook
    rectangle "HOUSHI API" as HOUSHI
}

rectangle "🔄 Procesamiento" {
    rectangle "API Gateway\n(Validación)" as API
    rectangle "UMA Engine\n(Migración)" as UMA
    rectangle "Regulatory Services\n(Validación)" as Reg
    rectangle "DID Resolver\n(Publicación)" as DIDRes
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
    rectangle "HOUSHI\n(Resolución)" as HOUSHI_OUT
}

Coord --> API : "Request regularización"
Vet --> API : "Request regularización"
Prop --> API : "Request regularización"
API --> UMA : "Validated Command"
UMA --> Reg : "Validate identifiers"
Reg --> SENASA : "Validate microchip"
Reg --> StudBook : "Validate UELN"
SENASA --> Reg : "Validation result"
StudBook --> Reg : "Validation result"
UMA --> DIDRes : "Publish DID definitivo"
DIDRes --> KIZUSHI : "DID Document"
UMA --> PG : "UPDATE equinos, INSERT historial, did_migracion, etc."
UMA --> Redis : "Cache invalidation"
UMA --> Kafka : "Publish Events"
Kafka --> KIZUSHI : "Seal with PQC"
Kafka --> OMOTE : "Consume Event"
Kafka --> VITA : "Consume Event"
Kafka --> MATCH : "Consume Event"
Kafka --> NOTIFY : "Consume Event"
Kafka --> SENASA_OUT : "Consume Event"
Kafka --> StudBook_OUT : "Consume Event"
Kafka --> HOUSHI_OUT : "Consume Event"

@enduml
```

### 10.2. Matriz de Data Lineage

| Dato | Origen | Transformación | Destino | Retención | Sensibilidad |
|------|--------|----------------|---------|-----------|--------------|
| **Equino Data** | Coordinador/Vet/Prop | Validación + Migración | PostgreSQL, Redis | Permanente | 🟠 Restringido |
| **DID Provisional** | UMA-02 (creación) | Preservado en historial | PostgreSQL, KIZUSHI | Permanente | 🟢 Público |
| **DID Definitivo** | UMA-03 (generación) | Publicado en resolver | PostgreSQL, KIZUSHI, DID Resolver | Permanente | 🟢 Público |
| **Microchip** | Coordinador/Vet/Prop | Validación SENASA | PostgreSQL, SENASA | Permanente | 🟠 Restringido |
| **UELN** | Coordinador/Vet/Prop | Validación Stud Book | PostgreSQL, Stud Book | Permanente | 🟢 Público |
| **Historial Estados** | UMA-03 (transición) | Append-only | PostgreSQL, KIZUSHI | Permanente | 🟡 Confidencial |
| **DID Migración** | UMA-03 (migración) | Audit trail | PostgreSQL, KIZUSHI, S3 WORM | Permanente | 🔴 Crítico |
| **Regularización** | UMA-03 (proceso) | Audit trail | PostgreSQL, KIZUSHI, S3 WORM | Permanente | 🔴 Crítico |
| **Alertas Canceladas** | UMA-03 (cancelación) | Update | PostgreSQL | 7 años | 🟡 Confidencial |
| **Legal Hold Resuelto** | UMA-03 (resolución) | Update | PostgreSQL, KIZUSHI | Permanente | 🔴 Crítico |
| **Eventos** | UMA Engine | CloudEvents 1.0 | Kafka, KIZUSHI | 7 años (Kafka), Permanente (KIZUSHI) | 🟠 Restringido |
| **Audit Trail** | KIZUSHI | PQC + LTV Archive | KIZUSHI WORM | Permanente | 🔴 Crítico |

### 10.3. Consideraciones de Privacidad en Data Lineage

| Flujo | Datos Personales | Nivel | Controles |
|-------|------------------|-------|-----------|
| **DID Provisional → Historial** | DID provisional | 🟢 Público | Access control |
| **DID Definitivo → DID Resolver** | DID definitivo | 🟢 Público | Public identifier |
| **Microchip → SENASA** | Microchip | 🟠 Restringido | Encryption in transit, hash in logs |
| **UELN → Stud Book** | UELN | 🟢 Público | Public data |
| **Denuncia → HOUSHI** | Denuncia metadata | 🔴 Crítico | ZKP proof, access control |
| **Equino → OMOTE** | Todos los datos del equino | 🟠 Restringido | Publication Firewall |
| **Equino → Redis** | Datos cacheados | 🟠 Restringido | TTL corto, no PII en logs |
| **Eventos → Kafka** | Eventos de dominio | 🟠 Restringido | PII masking in logs |
| **Audit Trail → KIZUSHI** | Todos los cambios | 🔴 Crítico | PQC + LTV, WORM storage |

---

## 11. Seguridad y Privacidad de Datos

### 11.1. Row Level Security (RLS)

**Políticas implementadas:**

```sql
-- Política RLS estricta para uma.equinos
CREATE POLICY equinos_tenant_isolation ON uma.equinos
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID)
    WITH CHECK (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Política para administradores (pueden ver todos los tenants)
CREATE POLICY equinos_admin_access ON uma.equinos
    FOR ALL
    USING (current_setting('app.current_role') = 'admin');

-- Política para auditores (pueden ver historial)
CREATE POLICY equinos_audit_access ON uma.equinos
    FOR SELECT
    USING (current_setting('app.current_role') IN ('admin', 'auditor'));

-- Aplicar política a todas las operaciones
ALTER TABLE uma.equinos FORCE ROW LEVEL SECURITY;

-- Políticas para tablas relacionadas
ALTER TABLE uma.historial_estados ENABLE ROW LEVEL SECURITY;
CREATE POLICY historial_estados_tenant_isolation ON uma.historial_estados
    FOR ALL
    USING (equino_id IN (SELECT id FROM uma.equinos WHERE tenant_id = current_setting('app.current_tenant_id')::UUID));

ALTER TABLE uma.did_migracion ENABLE ROW LEVEL SECURITY;
CREATE POLICY did_migracion_tenant_isolation ON uma.did_migracion
    FOR ALL
    USING (equino_id IN (SELECT id FROM uma.equinos WHERE tenant_id = current_setting('app.current_tenant_id')::UUID));

ALTER TABLE uma.regularizaciones ENABLE ROW LEVEL SECURITY;
CREATE POLICY regularizaciones_tenant_isolation ON uma.regularizaciones
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.alertas_regularizacion ENABLE ROW LEVEL SECURITY;
CREATE POLICY alertas_regularizacion_tenant_isolation ON uma.alertas_regularizacion
    FOR ALL
    USING (equino_id IN (SELECT id FROM uma.equinos WHERE tenant_id = current_setting('app.current_tenant_id')::UUID));

ALTER TABLE uma.denuncias_asociadas ENABLE ROW LEVEL SECURITY;
CREATE POLICY denuncias_asociadas_tenant_isolation ON uma.denuncias_asociadas
    FOR ALL
    USING (equino_id IN (SELECT id FROM uma.equinos WHERE tenant_id = current_setting('app.current_tenant_id')::UUID));
```

### 11.2. Encriptación de Datos

| Tipo de Dato | Método de Encriptación | Clave | Ubicación |
|--------------|----------------------|-------|-----------|
| **PII en PostgreSQL** | AES-256-GCM (column-level) | KMS managed key | Server-side |
| **DID Documents** | No encriptado (público) | — | DID Resolver |
| **Documentos en S3** | SSE-S3 (server-side) | AWS managed key | S3 WORM |
| **Datos en tránsito** | TLS 1.3 | Certificate managed | Network |
| **Cache en Redis** | No encriptado (red privada) | — | Redis cluster |
| **Backups** | AES-256 | KMS managed key | S3 Glacier |
| **LTV Archives** | PQC signatures | HSM managed key | KIZUSHI WORM |

### 11.3. Data Masking para Perfiles Públicos

**Vista con masking:**

```sql
CREATE VIEW uma.equinos_regularizados_public_profile AS
SELECT 
    id,
    did_definitivo,
    nombre,
    raza,
    sexo,
    fecha_nacimiento,
    capa,
    estado_vital,
    tenant_id,
    created_at,
    updated_at,
    -- Identificadores sanitizados
    (SELECT ARRAY_AGG(
      CASE 
        WHEN i.tipo = 'Microchip' THEN CONCAT(LEFT(i.valor, 3), '****', RIGHT(i.valor, 3))
        WHEN i.tipo = 'UELN' THEN i.valor
        ELSE NULL
      END
    ) FROM uma.identificadores i WHERE i.equino_id = equinos.id AND i.verificado = TRUE AND i.activo = TRUE) AS identificadores_publicos,
    -- Fecha de regularización
    (SELECT fecha_regularizacion FROM uma.regularizaciones WHERE equino_id = equinos.id) AS fecha_regularizacion,
    -- Historial (solo conteo)
    (SELECT COUNT(*) FROM uma.historial_estados WHERE equino_id = equinos.id) AS total_transiciones,
    -- Legal Hold (solo boolean)
    COALESCE((SELECT legal_hold_activado FROM uma.denuncias_asociadas WHERE equino_id = equinos.id), FALSE) AS legal_hold_activo
FROM uma.equinos
WHERE deleted_at IS NULL
  AND estado_vital != 'NN';

-- Grants para perfil público
GRANT SELECT ON uma.equinos_regularizados_public_profile TO PUBLIC;
REVOKE ALL ON uma.equinos FROM PUBLIC;
REVOKE ALL ON uma.historial_estados FROM PUBLIC;
REVOKE ALL ON uma.did_migracion FROM PUBLIC;
REVOKE ALL ON uma.regularizaciones FROM PUBLIC;
REVOKE ALL ON uma.alertas_regularizacion FROM PUBLIC;
REVOKE ALL ON uma.denuncias_asociadas FROM PUBLIC;
```

### 11.4. Políticas de Retención de Datos

| Tipo de Dato | Retención Activa | Archivado | Eliminación | Base Legal |
|--------------|------------------|-----------|-------------|------------|
| **Equinos regularizados** | Permanente | N/A | Nunca (soft delete) | Ley 14.346 |
| **Historial de estados** | Permanente | N/A | Nunca (append-only) | ISO 27001, SOC 2 |
| **DID migración** | Permanente | N/A | Nunca (audit trail) | W3C DID Core |
| **Regularizaciones** | Permanente | N/A | Nunca (audit trail) | Ley 14.346, SENASA |
| **Identificadores** | Permanente | N/A | Nunca | ISO 11784/11785, UELN |
| **Alertas canceladas** | 1 año | 7 años | Auto | Ley 25.326 |
| **Denuncias resueltas** | Permanente | N/A | Nunca (Legal Hold) | Ley 14.346 Art. 5 |
| **Documentos** | Permanente | N/A | Nunca (WORM) | Ley 14.346, ISO 27001 |
| **Logs de auditoría** | 1 año | 7 años | Auto | ISO 27001, SOC 2 |
| **Cache Redis** | 5 minutos | N/A | Auto (TTL) | Performance |
| **Eventos Kafka** | 7 días | N/A | Auto (retention policy) | Performance |
| **Consentimientos** | Permanente + 7 años post-revocación | 7 años | Auto | GDPR Art. 7, Ley 25.326 |

### 11.5. Controles de Privacidad Específicos de UC03

| Control | Implementación | Tabla/Campo Afectado |
|---------|----------------|---------------------|
| **DID Provisional Preservation** | Append-only en historial_estados | `historial_estados.did_provisional_anterior` |
| **DID Definitivo Publication** | Publicación en DID Resolver | `equinos.did_definitivo` |
| **Microchip Sanitization** | Hash en logs, minimal disclosure | `identificadores.valor` |
| **UELN Public Data** | Sin controles especiales | `identificadores.valor` |
| **Legal Hold Resolution** | ZKP proof, access control | `denuncias_asociadas.zkp_proof` |
| **Publication Firewall** | Vista con masking | `equinos_regularizados_public_profile` |
| **Right to be Forgotten** | Crypto-shredding | KMS key destruction |
| **Data Minimization** | Solo campos necesarios | Todos los campos opcionales |
| **Purpose Limitation** | Consentimiento granular | HITO consent records |
| **Storage Limitation** | Políticas automáticas | Retention policies |
| **Audit Trail Inmutable** | Append-only tables | `historial_estados`, `did_migracion`, `regularizaciones` |
| **Regulatory Notifications** | Encryption in transit | SENASA, Stud Book APIs |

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
V2__add_did_definitivo_column.sql
V3__create_historial_estados_table.sql
V4__create_did_migracion_table.sql
V5__create_regularizaciones_table.sql
V6__add_cancelacion_columns_to_alertas.sql
V7__add_resolucion_columns_to_denuncias.sql
V8__add_rls_policies.sql
V9__add_audit_triggers.sql
V10__create_public_views.sql
```

### 12.2. Ejemplo de Migration Script

```sql
-- V2__add_did_definitivo_column.sql

-- Agregar columna did_definitivo a tabla equinos
ALTER TABLE uma.equinos 
ADD COLUMN IF NOT EXISTS did_definitivo VARCHAR(255) UNIQUE;

-- Agregar constraint para validar formato
ALTER TABLE uma.equinos
ADD CONSTRAINT chk_equinos_did_definitivo_format 
CHECK (did_definitivo IS NULL OR did_definitivo ~ '^did:hayate:[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$');

-- Agregar índice
CREATE INDEX IF NOT EXISTS idx_equinos_did_definitivo ON uma.equinos(did_definitivo);

-- Agregar índice para estado NN
CREATE INDEX IF NOT EXISTS idx_equinos_estado_vital_nn ON uma.equinos(estado_vital) WHERE estado_vital = 'NN';

-- Agregar índice compuesto para tenant + estado NN
CREATE INDEX IF NOT EXISTS idx_equinos_tenant_estado_nn ON uma.equinos(tenant_id, estado_vital) WHERE estado_vital = 'NN';

-- Comentario
COMMENT ON COLUMN uma.equinos.did_definitivo IS 'DID definitivo generado durante regularización (UMA-03)';
```

```sql
-- V3__create_historial_estados_table.sql

CREATE TABLE uma.historial_estados (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    equino_id UUID NOT NULL REFERENCES uma.equinos(id) ON DELETE CASCADE,
    estado_anterior uma.estado_vital_enum NOT NULL,
    estado_nuevo uma.estado_vital_enum NOT NULL,
    did_provisional_anterior VARCHAR(255),
    did_definitivo_nuevo VARCHAR(255),
    razon VARCHAR(500) NOT NULL,
    actor_did VARCHAR(255) NOT NULL,
    fecha_transicion TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    CONSTRAINT chk_historial_estados_transicion_valida CHECK (
      (estado_anterior = 'NN' AND estado_nuevo = 'Activo') OR
      (estado_anterior = 'Activo' AND estado_nuevo IN ('En_Rescate', 'Retirado', 'Fallecido')) OR
      (estado_anterior = 'En_Rescate' AND estado_nuevo IN ('En_Rehabilitacion', 'Fallecido')) OR
      (estado_anterior = 'En_Rehabilitacion' AND estado_nuevo IN ('Activo', 'Adoptado', 'Retirado', 'Fallecido')) OR
      (estado_anterior = 'Adoptado' AND estado_nuevo IN ('Activo', 'Fallecido')) OR
      (estado_anterior = 'Retirado' AND estado_nuevo = 'Fallecido') OR
      (estado_anterior = 'NN' AND estado_nuevo = 'NoRegularizado')
    ),
    CONSTRAINT chk_historial_estados_did_provisional CHECK (
      did_provisional_anterior IS NULL OR 
      did_provisional_anterior ~ '^did:hayate:nn:[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$'
    ),
    CONSTRAINT chk_historial_estados_did_definitivo CHECK (
      did_definitivo_nuevo IS NULL OR 
      did_definitivo_nuevo ~ '^did:hayate:[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$'
    ),
    CONSTRAINT chk_historial_estados_fechas CHECK (
      fecha_transicion <= NOW()
    )
);

-- Índices
CREATE INDEX idx_historial_estados_equino_id ON uma.historial_estados(equino_id);
CREATE INDEX idx_historial_estados_fecha_transicion ON uma.historial_estados(fecha_transicion DESC);
CREATE INDEX idx_historial_estados_estado_anterior ON uma.historial_estados(estado_anterior);
CREATE INDEX idx_historial_estados_estado_nuevo ON uma.historial_estados(estado_nuevo);
CREATE INDEX idx_historial_estados_did_provisional ON uma.historial_estados(did_provisional_anterior);
CREATE INDEX idx_historial_estados_did_definitivo ON uma.historial_estados(did_definitivo_nuevo);
CREATE INDEX idx_historial_estados_actor_did ON uma.historial_estados(actor_did);

-- RLS
ALTER TABLE uma.historial_estados ENABLE ROW LEVEL SECURITY;
CREATE POLICY historial_estados_tenant_isolation ON uma.historial_estados
    FOR ALL
    USING (equino_id IN (SELECT id FROM uma.equinos WHERE tenant_id = current_setting('app.current_tenant_id')::UUID));

-- Trigger para prevenir modificaciones (append-only)
CREATE OR REPLACE FUNCTION uma.prevent_historial_update()
RETURNS TRIGGER AS $$
BEGIN
  RAISE EXCEPTION 'No se permite modificar historial_estados. Tabla es append-only.';
  RETURN NULL;
END;
$$ language 'plpgsql';

CREATE TRIGGER historial_estados_no_update
  BEFORE UPDATE ON uma.historial_estados
  FOR EACH ROW
  EXECUTE FUNCTION uma.prevent_historial_update();

CREATE TRIGGER historial_estados_no_delete
  BEFORE DELETE ON uma.historial_estados
  FOR EACH ROW
  EXECUTE FUNCTION uma.prevent_historial_update();

-- Grants
REVOKE UPDATE, DELETE ON uma.historial_estados FROM PUBLIC;
GRANT INSERT, SELECT ON uma.historial_estados TO uma_app_role;

-- Comentario
COMMENT ON TABLE uma.historial_estados IS 'Historial de transiciones de estado vital del equino (append-only)';
```

### 12.3. Expand/Contract Pattern

Para cambios breaking (ej: renombrar columna, cambiar tipo de dato):

1. **Expand:** Agregar nueva columna `did_definitivo` con formato actualizado
2. **Migrate:** Copiar datos de `did_provisional` a `did_definitivo` con transformación
3. **Update Code:** Usar `did_definitivo` en la aplicación
4. **Contract:** Eliminar columna `did_provisional` de `equinos` (mantener en historial)

**Ejemplo:**

```sql
-- V2__expand_did_definitivo.sql

-- Step 1: Expand
ALTER TABLE uma.equinos ADD COLUMN did_definitivo VARCHAR(255);

-- Step 2: Migrate (para equinos ya regularizados)
UPDATE uma.equinos 
SET did_definitivo = REPLACE(did_provisional, 'did:hayate:nn:', 'did:hayate:')
WHERE did_provisional LIKE 'did:hayate:nn:%'
  AND estado_vital = 'Activo';

-- Step 3: Update code (en aplicación)
-- Step 4: Contract (en siguiente migration)
-- ALTER TABLE uma.equinos DROP COLUMN did_provisional;
-- ALTER TABLE uma.equinos ALTER COLUMN did_definitivo SET NOT NULL;
```

### 12.4. Versionado de Esquema

| Versión | Fecha | Cambios | Migración Requerida |
|---------|-------|---------|---------------------|
| **1.0** | 2026-09-01 | Schema inicial (UMA-01, UMA-02) | — |
| **2.0** | 2026-12-16 | Agregar `did_definitivo` a `equinos` | Sí (migration script) |
| **3.0** | 2026-12-16 | Crear tabla `historial_estados` | Sí (nueva tabla) |
| **4.0** | 2026-12-16 | Crear tabla `did_migracion` | Sí (nueva tabla) |
| **5.0** | 2026-12-16 | Crear tabla `regularizaciones` | Sí (nueva tabla) |
| **6.0** | 2026-12-16 | Agregar columnas de cancelación a `alertas` | Sí (alter table) |
| **7.0** | 2026-12-16 | Agregar columnas de resolución a `denuncias` | Sí (alter table) |
| **8.0** | 2026-12-16 | Agregar RLS policies | Sí (security) |
| **9.0** | 2026-12-16 | Agregar audit triggers | Sí (audit) |
| **10.0** | 2026-12-16 | Crear vistas públicas | Sí (views) |

---

## 13. ADRs de Modelo de Datos

### 13.1. ADR-DM-UC03-001: Tabla Separada `historial_estados` para Audit Trail

- **Estado**: ✅ Accepted
- **Contexto:** Las transiciones de estado vital deben ser inmutables y auditable, con preservación del DID provisional.
- **Decisión:** Crear tabla `uma.historial_estados` como append-only con triggers que prevengan UPDATE/DELETE.
- **Consecuencias:**
  - ✅ Audit trail inmutable
  - ✅ Preservación de DID provisional
  - ✅ Compliance con ISO 27001, SOC 2
  - ⚠️ Storage adicional para historial
  - ⚠️ Complejidad de queries de historial
  - ⚠️ Requiere documentación clara de migración

### 13.2. ADR-DM-UC03-002: Tabla Separada `did_migracion` para Trazabilidad de Migración

- **Estado**: ✅ Accepted
- **Contexto:** La migración de DID debe ser trazable y auditable, con preservación de ambos DIDs (provisional y definitivo).
- **Decisión:** Crear tabla `uma.did_migracion` con relación 0..1 a `equinos`.
- **Consecuencias:**
  - ✅ Trazabilidad completa de migración
  - ✅ Audit trail de migraciones
  - ✅ Fácil querying de migraciones
  - ⚠️ Storage adicional para migraciones
  - ⚠️ Complejidad de queries de migración
  - ⚠️ Requiere validación de unicidad de DID definitivo

### 13.3. ADR-DM-UC03-003: Tabla Separada `regularizaciones` para Auditoría de Proceso

- **Estado**: ✅ Accepted
- **Contexto:** El proceso de regularización debe ser completamente auditable, con todos los metadatos del proceso.
- **Decisión:** Crear tabla `uma.regularizaciones` como append-only con todos los metadatos de la regularización.
- **Consecuencias:**
  - ✅ Auditoría completa del proceso
  - ✅ Trazabilidad de todas las operaciones
  - ✅ Compliance regulatorio
  - ⚠️ Storage adicional para auditoría
  - ⚠️ Complejidad de queries de auditoría
  - ⚠️ Requiere documentación clara de proceso

### 13.4. ADR-DM-UC03-004: Append-Only Tables con Triggers de Prevención

- **Estado**: ✅ Accepted
- **Contexto:** Las tablas de auditoría (`historial_estados`, `did_migracion`, `regularizaciones`) deben ser inmutables.
- **Decisión:** Implementar triggers que prevengan UPDATE y DELETE en tablas de auditoría.
- **Consecuencias:**
  - ✅ Inmutabilidad garantizada a nivel de BD
  - ✅ Compliance con ISO 27001, SOC 2
  - ✅ Prevención de modificaciones maliciosas
  - ⚠️ Imposibilidad de corregir errores de datos
  - ⚠️ Requiere proceso formal de enmiendas
  - ⚠️ Necesita documentación clara de inmutabilidad

### 13.5. ADR-DM-UC03-005: Unit of Work Pattern para Transacción ACID Compleja

- **Estado**: ✅ Accepted
- **Contexto:** La regularización requiere actualizar múltiples tablas (equinos, identificadores, historial, alertas, denuncias, did_migracion, regularizaciones) de forma atómica.
- **Decisión:** Implementar Unit of Work pattern con transacción ACID que agrupe todas las operaciones.
- **Consecuencias:**
  - ✅ Consistencia fuerte garantizada
  - ✅ Rollback automático si falla
  - ✅ Sin estados intermedios inválidos
  - ⚠️ Transacción más compleja
  - ⚠️ Posible contención en alta concurrencia
  - ⚠️ Requiere isolation level adecuado

### 13.6. ADR-DM-UC03-006: Optimistic Locking con `version` Field

- **Estado**: ✅ Accepted
- **Contexto:** Múltiples coordinadores pueden intentar regularizar el mismo equino simultáneamente.
- **Decisión:** Implementar optimistic locking con campo `version` en `equinos`.
- **Consecuencias:**
  - ✅ Prevención de race conditions
  - ✅ Detección de actualizaciones concurrentes
  - ✅ Mejor performance que pessimistic locking
  - ⚠️ Requiere manejo de conflictos en aplicación
  - ⚠️ Posible retry necesario
  - ⚠️ Necesita documentación clara de versionado

### 13.7. ADR-DM-UC03-007: Fallback Graceful para Validación Regulatoria

- **Estado**: ✅ Accepted
- **Contexto:** Las validaciones con SENASA y Stud Book son obligatorias regulatoriamente, pero las APIs externas pueden fallar.
- **Decisión:** Implementar fallback graceful: si la API falla, continuar con validación local + flag para verificación posterior.
- **Consecuencias:**
  - ✅ Cumplimiento regulatorio cuando APIs disponibles
  - ✅ Resiliencia ante fallos de APIs externas
  - ✅ Regularización no bloqueada
  - ⚠️ Posible regularización sin validación oficial completa
  - ⚠️ Requiere job de reconciliación
  - ⚠️ Necesita circuit breakers

### 13.8. ADR-DM-UC03-008: Vistas Públicas con Data Masking

- **Estado**: ✅ Accepted
- **Contexto:** Los perfiles públicos de equinos regularizados no deben revelar PII sensible ni detalles de auditoría.
- **Decisión:** Crear vistas con data masking para perfiles públicos, con grants específicos.
- **Consecuencias:**
  - ✅ Privacidad de datos sensibles
  - ✅ Cumplimiento de GDPR Art. 25
  - ✅ Publicación Firewall efectivo
  - ⚠️ Complejidad de mantenimiento de vistas
  - ⚠️ Requiere documentación clara de masking
  - ⚠️ Necesita testing de vistas

---

## 14. Riesgos Específicos

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-DM-UC03-001** | Data leakage entre tenants por fallo de RLS | 2 | 5 | 10 | Testing exhaustivo de políticas RLS + audit | Security Engineer |
| **RISK-DM-UC03-002** | Modificación de historial inmutable | 1 | 5 | 5 | Triggers de prevención + audit de BD | DBA Lead |
| **RISK-DM-UC03-003** | Race condition en regularización concurrente | 3 | 4 | 12 | Optimistic locking + testing | Architect |
| **RISK-DM-UC03-004** | Migración de DID deja equino en estado inconsistente | 2 | 5 | 10 | Transacción ACID + rollback automático | Architect |
| **RISK-DM-UC03-005** | SENASA/Stud Book APIs caen durante validación | 3 | 4 | 12 | Circuit breakers + fallbacks + reconciliation job | Integration Lead |
| **RISK-DM-UC03-006** | HOUSHI API no disponible para Legal Hold | 2 | 5 | 10 | Fallback manual + SLA de resolución | Integration Lead |
| **RISK-DM-UC03-007** | Alertas no se cancelan correctamente | 3 | 3 | 9 | Testing exhaustivo + monitoring | SRE Lead |
| **RISK-DM-UC03-008** | Notificaciones regulatorias fallan | 3 | 3 | 9 | Retry + DLQ + monitoring | Integration Lead |
| **RISK-DM-UC03-009** | Schema migration falla en producción | 2 | 5 | 10 | Blue-green deployment + rollback plan | DevOps Lead |
| **RISK-DM-UC03-010** | Performance degradation por transacción compleja | 3 | 3 | 9 | Benchmarking continuo + profiling | DBA Lead |

---

## 15. Referencias Cruzadas

### 15.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `04_Initial_Domain_Model.md` (UMA-03) | Entidades y VOs que se mapean a tablas |
| `08_Final_Class_Design.md` (UMA-03) | Clases que implementan el modelo |
| `09_Modern_Artifacts.md` (UMA-03) | Data Flow Diagrams |
| `11_UC_Specific_Security_Threats.md` (UMA-03) | Amenazas a datos |
| `13_Test_Strategy_and_Acceptance.md` (UMA-03) | Tests de modelo de datos |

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
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Identificación equina |
| **W3C DID Core** | W3C | https://www.w3.org/TR/did-core/ | Identidad descentralizada |
| **ISO 11784/11785** | ISO | https://www.iso.org/ | Microchips de animales |
| **UELN** | WAHO | https://www.waho.org/ | Número de vida universal |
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
| **Regulatory** | SENASA API, Stud Book API, HOUSHI API | Validación regulatoria |
| **DID Resolver** | KIZUSHI, W3C DID Resolver | Publicación de DID |

---

## 16. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-16 | Gastón Ruiz | Creación inicial del modelo de datos específico con 9 tablas (equinos update, identificadores update, historial_estados, alertas update, denuncias update, did_migracion, regularizaciones, propietarios update, genealogias update, documentos update), ERD, schema PostgreSQL completo con constraints/índices/RLS/triggers, JSON Schemas para APIs, 5 CloudEvents Schemas, Redis cache structures, S3 WORM structure, RLS policies, data masking views, retention policies, data lineage, seguridad/privacidad, migración, 8 ADRs y 10 riesgos |

---

## 17. Anexos

- **Anexo A:** Schema PostgreSQL completo (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/schema-uc03.sql`)
- **Anexo B:** JSON Schemas para APIs (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/json-schemas-uc03/`)
- **Anexo C:** CloudEvents Schemas (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/cloudevents-schemas-uc03/`)
- **Anexo D:** Redis Data Structures (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/redis-structures-uc03.md`)
- **Anexo E:** S3 Bucket Policy (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/s3-policy-uc03.json`)
- **Anexo F:** RLS Policies (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/rls-policies-uc03.sql`)
- **Anexo G:** Migration Scripts (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/migrations-uc03/`)
- **Anexo H:** Audit Triggers (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/audit-triggers-uc03.sql`)
- **Anexo I:** Public Views (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/public-views-uc03.sql`)
- **Anexo J:** Data Dictionary Global (`00_Global/G_Gobierno_Documental/05_Data_Dictionary.md`)
- **Anexo K:** PostgreSQL Documentation (`https://www.postgresql.org/docs/`)
- **Anexo L:** JSON Schema Specification (`https://json-schema.org/`)
- **Anexo M:** CloudEvents Specification (`https://cloudevents.io/`)
- **Anexo N:** GDPR Art. 25 - Privacy by Design (`https://gdpr.eu/`)
- **Anexo O:** Ley 14.346 - Bienestar Animal (`http://www.sai.gob.ar/`)
- **Anexo P:** SENASA Resolución 211/2019 (`https://www.argentina.gob.ar/senasa`)
- **Anexo Q:** W3C DID Core Specification (`https://www.w3.org/TR/did-core/`)
- **Anexo R:** ISO 11784/11785 - Microchips (`https://www.iso.org/`)
- **Anexo S:** UELN Standard (WAHO) (`https://www.waho.org/`)
- **Anexo T:** ISO 27001 - Security Management (`https://www.iso.org/standard/27001`)
- **Anexo U:** SOC 2 Type II - Security Controls (`https://www.aicpa.org/`)

---

<div align="center">
<i>馬 — "Caballo" — El modelo de datos como fundamento de la regularización de identidad en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-03 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>📊 Este documento contiene el modelo de datos específico del UC UMA-03. Acceso obligatorio para Data Architects, DBAs, Backend Developers, Security Engineers, Legal Counsel, DPOs y Compliance Officers.</i>
</div>