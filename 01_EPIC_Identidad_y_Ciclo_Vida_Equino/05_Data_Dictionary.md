# 05_Data_Dictionary — Diccionario de Datos del EPIC 01: UMA (馬)

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Diccionario de Datos — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Data Architects, DBAs, Desarrolladores Backend, QA Leads y auditores de datos  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Principios del Diccionario de Datos](#2-principios-del-diccionario-de-datos)
- [3. Entidades Principales](#3-entidades-principales)
- [4. Value Objects](#4-value-objects)
- [5. Enumeraciones](#5-enumeraciones)
- [6. Relaciones entre Entidades](#6-relaciones-entre-entidades)
- [7. Esquema de Base de Datos](#7-esquema-de-base-de-datos)
- [8. Contratos de API (DTOs)](#8-contratos-de-api-dtos)
- [9. Ejemplos de Datos](#9-ejemplos-de-datos)
- [10. Reglas de Validación](#10-reglas-de-validación)
- [11. Consideraciones de Seguridad y Privacidad](#11-consideraciones-de-seguridad-y-privacidad)
- [12. Migración y Versionado de Schema](#12-migración-y-versionado-de-schema)
- [13. ADRs de Datos](#13-adrs-de-datos)
- [14. Referencias Cruzadas](#14-referencias-cruzadas)
- [15. Historial de Cambios](#15-historial-de-cambios)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **Data Dictionary** es el **diccionario de datos completo y canónico** del motor UMA (馬) en el ecosistema HAYATE. Define todas las **entidades**, **value objects**, **atributos**, **tipos de datos**, **validaciones**, **relaciones** y **restricciones** que conforman el modelo de datos del dominio de identidad y ciclo de vida equino.

### 1.2. Propósito

1. **Fuente única de verdad** para la estructura de datos del dominio UMA
2. **Contrato entre negocio y tecnología** que garantiza consistencia de datos
3. **Referencia para desarrolladores** al implementar entidades, APIs y persistencia
4. **Base para DBAs** al diseñar schemas de base de datos
5. **Guía para QA** al validar estructuras de datos y payloads
6. **Documentación para auditores** de compliance y seguridad de datos

### 1.3. Alcance

Este diccionario cubre:

- ✅ **Entidades principales**: Equino, Identificador, Propietario, Genealogía, DocumentoEquino
- ✅ **Value Objects**: DID, Microchip, UELN, EstadoVital, Visibilidad, FirmaHibrida, AtributoVersionado
- ✅ **Enumeraciones**: TipoIdentificador, TipoPropietario, TipoDocumento, NivelVisibilidad
- ✅ **Relaciones** entre entidades con cardinalidades
- ✅ **Schema de base de datos** PostgreSQL con tipos, constraints, índices
- ✅ **DTOs de API** para requests y responses
- ✅ **Ejemplos de datos** en JSON
- ✅ **Reglas de validación** técnicas y de negocio
- ✅ **Consideraciones de seguridad** y privacidad
- ✅ **Estrategia de migración** y versionado de schema

### 1.4. No Alcance

- ❌ Datos de historia clínica (→ **VITA**)
- ❌ Datos de operativos de rescate (→ **RESCUE**)
- ❌ Datos de rehabilitación (→ **KAIFUKU**)
- ❌ Datos de adopción (→ **MATCH**)
- ❌ Datos de actores humanos (→ **HITO**)
- ❌ Datos de eventos sellados (→ **KIZUSHI**)

### 1.5. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `01_EPIC_Domain_Model.md` | **Implementa**: este diccionario define la estructura de datos del modelo |
| `04_Identifier_Standards.md` | **Complementa**: este diccionario usa los estándares de identificadores |
| `06_API_Contract_OpenAPI.md` | **Expone**: los DTOs de este diccionario se exponen en APIs |
| `03_Business_Rules_Catalog.md` | **Valida**: las reglas de negocio validan los datos de este diccionario |

---

## 2. Principios del Diccionario de Datos

### 2.1. Los 10 Principios

| # | Principio | Descripción | Implementación |
|---|-----------|-------------|----------------|
| **DD1** | **Single Source of Truth** | Cada dato tiene una única fuente autorizada | Aggregate Roots |
| **DD2** | **Type Safety** | Todos los datos tienen tipos explícitos | TypeScript, PostgreSQL types |
| **DD3** | **Validation at Boundary** | Los datos se validan al entrar al sistema | DTOs, API validation |
| **DD4** | **Immutability by Default** | Los datos históricos no se modifican | Event Sourcing, WORM |
| **DD5** | **Privacy by Design** | Los datos sensibles están protegidos | Encryption, ZKP, hashing |
| **DD6** | **Auditability** | Todos los cambios se registran | KIZUSHI WORM + PQC |
| **DD7** | **Interoperability** | Compatible con estándares externos | W3C, ISO, FEI |
| **DD8** | **Scalability** | Diseñado para crecer | Indexing, partitioning |
| **DD9** | **Consistency** | Datos consistentes en todo el sistema | Transactions, constraints |
| **DD10** | **Documentation** | Todo está documentado | Este diccionario |

### 2.2. Comparación: Diccionario Tradicional vs. HAYATE

| Aspecto | Tradicional | HAYATE |
|---------|-------------|--------|
| **Formato** | Excel o Word | Markdown en Git |
| **Actualización** | Manual, esporádica | Versionado con código |
| **Validación** | Manual | Automatizada en CI/CD |
| **Privacidad** | No considerada | ZKP, encryption, hashing |
| **Audit** | Logs básicos | KIZUSHI WORM + PQC |
| **Interoperabilidad** | Propietario | Estándares W3C, ISO |
| **Inmutabilidad** | No garantizada | Event Sourcing + WORM |

---

## 3. Entidades Principales

### 3.1. Equino (Aggregate Root)

**Descripción:** Representa un equino individual con su identidad completa, ciclo de vida y todos los datos asociados.

**Tabla:** `equinos`

| Atributo | Tipo | Obligatorio | Único | Descripción | Validación | Ejemplo |
|----------|------|-------------|-------|-------------|------------|---------|
| `id` | UUID | ✅ | ✅ | Identificador interno | UUID v4 | `550e8400-e29b-41d4-a716-446655440000` |
| `did` | VARCHAR(255) | ✅ | ✅ | DID W3C | `did:hayate:{uuid}` | `did:hayate:550e8400-e29b-41d4-a716-446655440000` |
| `nombre` | VARCHAR(100) | ✅ | ❌ | Nombre del equino | 1-100 chars, letras/espacios/guiones | `Relámpago` |
| `raza` | VARCHAR(100) | ❌ | ❌ | Raza del equino | Máximo 100 chars | `Criollo` |
| `sexo` | VARCHAR(10) | ✅ | ❌ | Sexo biológico | `Macho`, `Hembra`, `Capon` | `Macho` |
| `fecha_nacimiento` | DATE | ❌ | ❌ | Fecha de nacimiento | Fecha válida, no futura | `2020-05-15` |
| `capa` | VARCHAR(50) | ❌ | ❌ | Color/pelaje | Máximo 50 chars | `Tordillo` |
| `estado_vital` | VARCHAR(50) | ✅ | ❌ | Estado en ciclo de vida | Ver EstadoVital enum | `Activo` |
| `tenant_id` | UUID | ✅ | ❌ | Identificador de santuario/organización | UUID v4 | `tenant-123-uuid` |
| `version` | INTEGER | ✅ | ❌ | Versión del aggregate (optimistic locking) | >= 0 | `5` |
| `created_at` | TIMESTAMP WITH TIME ZONE | ✅ | ❌ | Fecha de creación | Auto-generado | `2026-12-10T14:30:00Z` |
| `updated_at` | TIMESTAMP WITH TIME ZONE | ✅ | ❌ | Fecha de última actualización | Auto-generado | `2026-12-10T15:00:00Z` |
| `deleted_at` | TIMESTAMP WITH TIME ZONE | ❌ | ❌ | Fecha de eliminación (soft delete) | Null si no eliminado | `null` |

**Constraints:**

```sql
ALTER TABLE equinos ADD CONSTRAINT pk_equinos PRIMARY KEY (id);
ALTER TABLE equinos ADD CONSTRAINT uk_equinos_did UNIQUE (did);
ALTER TABLE equinos ADD CONSTRAINT uk_equinos_tenant_nombre UNIQUE (tenant_id, nombre);
ALTER TABLE equinos ADD CONSTRAINT chk_equinos_sexo CHECK (sexo IN ('Macho', 'Hembra', 'Capon'));
ALTER TABLE equinos ADD CONSTRAINT chk_equinos_estado_vital CHECK (estado_vital IN ('NN', 'Activo', 'En_Rescate', 'En_Rehabilitacion', 'Adoptado', 'Retirado', 'Fallecido'));
ALTER TABLE equinos ADD CONSTRAINT chk_equinos_version CHECK (version >= 0);
ALTER TABLE equinos ADD CONSTRAINT chk_equinos_fechas CHECK (created_at <= updated_at);
```

**Índices:**

```sql
CREATE INDEX idx_equinos_did ON equinos(did);
CREATE INDEX idx_equinos_tenant_id ON equinos(tenant_id);
CREATE INDEX idx_equinos_estado_vital ON equinos(estado_vital);
CREATE INDEX idx_equinos_sexo ON equinos(sexo);
CREATE INDEX idx_equinos_raza ON equinos(raza);
CREATE INDEX idx_equinos_created_at ON equinos(created_at DESC);
CREATE INDEX idx_equinos_updated_at ON equinos(updated_at DESC);
```

**Ejemplo JSON:**

```json
{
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
  "deleted_at": null
}
```

---

### 3.2. Identificador

**Descripción:** Representa un identificador único vinculado al equino (microchip, UELN, registro SENASA, etc.).

**Tabla:** `identificadores`

| Atributo | Tipo | Obligatorio | Único | Descripción | Validación | Ejemplo |
|----------|------|-------------|-------|-------------|------------|---------|
| `id` | UUID | ✅ | ✅ | Identificador único del registro | UUID v4 | `id-uuid-123` |
| `equino_id` | UUID | ✅ | ❌ | FK a equino | UUID v4 válido | `550e8400-e29b-41d4-a716-446655440000` |
| `tipo` | VARCHAR(50) | ✅ | ❌ | Tipo de identificador | Ver TipoIdentificador enum | `Microchip` |
| `valor` | VARCHAR(255) | ✅ | ❌ | Valor del identificador | Según tipo (ver Identifier Standards) | `032123456789012` |
| `verificado` | BOOLEAN | ✅ | ❌ | Si fue verificado por organismo certificador | Default: false | `true` |
| `fecha_vinculacion` | TIMESTAMP WITH TIME ZONE | ✅ | ❌ | Fecha en que se vinculó al equino | No futura | `2026-12-10T14:30:00Z` |
| `organismo_certificador` | VARCHAR(255) | ❌ | ❌ | Organismo que certificó el identificador | Máximo 255 chars | `SENASA Argentina` |
| `fecha_verificacion` | TIMESTAMP WITH TIME ZONE | ❌ | ❌ | Fecha de verificación | No futura, >= fecha_vinculacion | `2026-12-11T10:00:00Z` |
| `activo` | BOOLEAN | ✅ | ❌ | Si el identificador está activo | Default: true | `true` |
| `metadata` | JSONB | ❌ | ❌ | Metadatos adicionales | JSON válido | `{"lector": "Allflex RS320"}` |

**Constraints:**

```sql
ALTER TABLE identificadores ADD CONSTRAINT pk_identificadores PRIMARY KEY (id);
ALTER TABLE identificadores ADD CONSTRAINT fk_identificadores_equino FOREIGN KEY (equino_id) REFERENCES equinos(id) ON DELETE CASCADE;
ALTER TABLE identificadores ADD CONSTRAINT uk_identificadores_equino_tipo_valor UNIQUE (equino_id, tipo, valor);
ALTER TABLE identificadores ADD CONSTRAINT chk_identificadores_tipo CHECK (tipo IN ('DID', 'Microchip', 'UELN', 'RegistroSENASA', 'RegistroFEI', 'RegistroStudBook', 'NombreRegistrado', 'Tattoo', 'Otro'));
ALTER TABLE identificadores ADD CONSTRAINT chk_identificadores_fechas CHECK (fecha_vinculacion <= COALESCE(fecha_verificacion, fecha_vinculacion));
```

**Índices:**

```sql
CREATE INDEX idx_identificadores_equino_id ON identificadores(equino_id);
CREATE INDEX idx_identificadores_tipo ON identificadores(tipo);
CREATE INDEX idx_identificadores_valor ON identificadores(valor);
CREATE INDEX idx_identificadores_verificado ON identificadores(verificado);
CREATE UNIQUE INDEX idx_identificadores_equino_tipo ON identificadores(equino_id, tipo) WHERE activo = true;
```

**Ejemplo JSON:**

```json
{
  "id": "id-uuid-123",
  "equino_id": "550e8400-e29b-41d4-a716-446655440000",
  "tipo": "Microchip",
  "valor": "032123456789012",
  "verificado": true,
  "fecha_vinculacion": "2026-12-10T14:30:00Z",
  "organismo_certificador": "SENASA Argentina",
  "fecha_verificacion": "2026-12-11T10:00:00Z",
  "activo": true,
  "metadata": {
    "lector": "Allflex RS320",
    "ubicacion_implantacion": "Cuello izquierdo"
  }
}
```

---

### 3.3. Propietario

**Descripción:** Representa la relación de propiedad entre un actor humano (DID) y el equino, con historial de transferencias.

**Tabla:** `propietarios`

| Atributo | Tipo | Obligatorio | Único | Descripción | Validación | Ejemplo |
|----------|------|-------------|-------|-------------|------------|---------|
| `id` | UUID | ✅ | ✅ | Identificador único del registro | UUID v4 | `prop-uuid-123` |
| `equino_id` | UUID | ✅ | ❌ | FK a equino | UUID v4 válido | `550e8400-e29b-41d4-a716-446655440000` |
| `actor_did` | VARCHAR(255) | ✅ | ❌ | DID del propietario (referencia a HITO) | `did:hayate:{uuid}` | `did:hayate:user-123` |
| `tipo` | VARCHAR(50) | ✅ | ❌ | Tipo de propietario | Ver TipoPropietario enum | `Particular` |
| `fecha_adquisicion` | TIMESTAMP WITH TIME ZONE | ✅ | ❌ | Fecha de inicio de propiedad | No futura | `2026-12-10T14:30:00Z` |
| `fecha_transferencia` | TIMESTAMP WITH TIME ZONE | ❌ | ❌ | Fecha de fin de propiedad (si aplica) | >= fecha_adquisicion | `2027-06-15T10:00:00Z` |
| `activo` | BOOLEAN | ✅ | ❌ | Si es el propietario actual | Default: true | `true` |
| `documento_transferencia_id` | UUID | ❌ | ✅ | FK a documento de transferencia | UUID válido si existe | `doc-uuid-456` |
| `metadata` | JSONB | ❌ | ❌ | Metadatos adicionales | JSON válido | `{"contrato": "contrato-123.pdf"}` |

**Constraints:**

```sql
ALTER TABLE propietarios ADD CONSTRAINT pk_propietarios PRIMARY KEY (id);
ALTER TABLE propietarios ADD CONSTRAINT fk_propietarios_equino FOREIGN KEY (equino_id) REFERENCES equinos(id) ON DELETE CASCADE;
ALTER TABLE propietarios ADD CONSTRAINT fk_propietarios_documento FOREIGN KEY (documento_transferencia_id) REFERENCES documentos(id) ON DELETE SET NULL;
ALTER TABLE propietarios ADD CONSTRAINT chk_propietarios_tipo CHECK (tipo IN ('Particular', 'Santuario', 'Haras', 'Federacion', 'Estado', 'Otro'));
ALTER TABLE propietarios ADD CONSTRAINT chk_propietarios_fechas CHECK (fecha_adquisicion <= COALESCE(fecha_transferencia, fecha_adquisicion));
ALTER TABLE propietarios ADD CONSTRAINT chk_propietarios_activo_unico UNIQUE (equino_id) WHERE activo = true;
```

**Índices:**

```sql
CREATE INDEX idx_propietarios_equino_id ON propietarios(equino_id);
CREATE INDEX idx_propietarios_actor_did ON propietarios(actor_did);
CREATE INDEX idx_propietarios_activo ON propietarios(activo);
CREATE INDEX idx_propietarios_fecha_adquisicion ON propietarios(fecha_adquisicion DESC);
```

**Ejemplo JSON:**

```json
{
  "id": "prop-uuid-123",
  "equino_id": "550e8400-e29b-41d4-a716-446655440000",
  "actor_did": "did:hayate:user-123",
  "tipo": "Santuario",
  "fecha_adquisicion": "2026-12-10T14:30:00Z",
  "fecha_transferencia": null,
  "activo": true,
  "documento_transferencia_id": null,
  "metadata": {
    "santuario_nombre": "Refugio Los Aromos",
    "santuario_registro": "SENASA-12345"
  }
}
```

---

### 3.4. Genealogía

**Descripción:** Representa el árbol genealógico del equino, con referencias a ascendientes y certificado de DNA.

**Tabla:** `genealogias`

| Atributo | Tipo | Obligatorio | Único | Descripción | Validación | Ejemplo |
|----------|------|-------------|-------|-------------|------------|---------|
| `id` | UUID | ✅ | ✅ | Identificador único | UUID v4 | `gen-uuid-123` |
| `equino_id` | UUID | ✅ | ✅ | FK a equino (1:1) | UUID v4 válido | `550e8400-e29b-41d4-a716-446655440000` |
| `padre_did` | VARCHAR(255) | ❌ | ❌ | DID del padre | `did:hayate:{uuid}` o null | `did:hayate:padre-uuid` |
| `madre_did` | VARCHAR(255) | ❌ | ❌ | DID de la madre | `did:hayate:{uuid}` o null | `did:hayate:madre-uuid` |
| `abuelo_paterno_did` | VARCHAR(255) | ❌ | ❌ | DID del abuelo paterno | `did:hayate:{uuid}` o null | `did:hayate:abuelo-p-uuid` |
| `abuela_paterna_did` | VARCHAR(255) | ❌ | ❌ | DID de la abuela paterna | `did:hayate:{uuid}` o null | `did:hayate:abuela-p-uuid` |
| `abuelo_materno_did` | VARCHAR(255) | ❌ | ❌ | DID del abuelo materno | `did:hayate:{uuid}` o null | `did:hayate:abuelo-m-uuid` |
| `abuela_materna_did` | VARCHAR(255) | ❌ | ❌ | DID de la abuela materna | `did:hayate:{uuid}` o null | `did:hayate:abuela-m-uuid` |
| `certificado_dna_id` | UUID | ❌ | ✅ | FK a documento de certificado DNA | UUID válido si existe | `doc-dna-uuid` |
| `stud_book` | VARCHAR(255) | ❌ | ❌ | Registro en Stud Book oficial | Máximo 255 chars | `Stud Book Argentino - Tomo XLV` |
| `numero_registro` | VARCHAR(100) | ❌ | ❌ | Número de registro en Stud Book | Máximo 100 chars | `SB-2020-12345` |
| `coeficiente_consanguinidad` | DECIMAL(5,4) | ❌ | ❌ | Coeficiente de consanguinidad (0-1) | 0.0000 - 1.0000 | `0.0625` |
| `metadata` | JSONB | ❌ | ❌ | Metadatos adicionales | JSON válido | `{"verificado": true}` |

**Constraints:**

```sql
ALTER TABLE genealogias ADD CONSTRAINT pk_genealogias PRIMARY KEY (id);
ALTER TABLE genealogias ADD CONSTRAINT fk_genealogias_equino FOREIGN KEY (equino_id) REFERENCES equinos(id) ON DELETE CASCADE;
ALTER TABLE genealogias ADD CONSTRAINT fk_genealogias_certificado_dna FOREIGN KEY (certificado_dna_id) REFERENCES documentos(id) ON DELETE SET NULL;
ALTER TABLE genealogias ADD CONSTRAINT uk_genealogias_equino UNIQUE (equino_id);
ALTER TABLE genealogias ADD CONSTRAINT chk_genealogias_coeficiente CHECK (coeficiente_consanguinidad >= 0 AND coeficiente_consanguinidad <= 1);
ALTER TABLE genealogias ADD CONSTRAINT chk_genealogias_no_auto_referencia CHECK (
  padre_did IS NULL OR padre_did != (SELECT did FROM equinos WHERE id = equino_id)
);
```

**Índices:**

```sql
CREATE INDEX idx_genealogias_equino_id ON genealogias(equino_id);
CREATE INDEX idx_genealogias_padre_did ON genealogias(padre_did);
CREATE INDEX idx_genealogias_madre_did ON genealogias(madre_did);
CREATE INDEX idx_genealogias_stud_book ON genealogias(stud_book);
```

**Ejemplo JSON:**

```json
{
  "id": "gen-uuid-123",
  "equino_id": "550e8400-e29b-41d4-a716-446655440000",
  "padre_did": "did:hayate:padre-uuid",
  "madre_did": "did:hayate:madre-uuid",
  "abuelo_paterno_did": "did:hayate:abuelo-p-uuid",
  "abuela_paterna_did": null,
  "abuelo_materno_did": null,
  "abuela_materna_did": "did:hayate:abuela-m-uuid",
  "certificado_dna_id": "doc-dna-uuid",
  "stud_book": "Stud Book Argentino - Tomo XLV",
  "numero_registro": "SB-2020-12345",
  "coeficiente_consanguinidad": 0.0625,
  "metadata": {
    "verificado": true,
    "laboratorio": "LabGenética Argentina",
    "fecha_certificado": "2026-11-15"
  }
}
```

---

### 3.5. DocumentoEquino

**Descripción:** Representa un documento asociado al equino (certificados, contratos, imágenes), con firma PQC y LTV para validez legal.

**Tabla:** `documentos`

| Atributo | Tipo | Obligatorio | Único | Descripción | Validación | Ejemplo |
|----------|------|-------------|-------|-------------|------------|---------|
| `id` | UUID | ✅ | ✅ | Identificador único | UUID v4 | `doc-uuid-123` |
| `equino_id` | UUID | ✅ | ❌ | FK a equino | UUID v4 válido | `550e8400-e29b-41d4-a716-446655440000` |
| `tipo` | VARCHAR(100) | ✅ | ❌ | Tipo de documento | Ver TipoDocumento enum | `CertificadoNacimiento` |
| `url` | TEXT | ✅ | ❌ | Ubicación del documento (S3 WORM) | URL válida | `s3://hayate-worm/docs/doc-uuid-123.pdf` |
| `hash_sha512` | VARCHAR(128) | ✅ | ❌ | Hash SHA-512 del contenido | 128 chars hex | `a1b2c3...` |
| `firma_pqc` | JSONB | ✅ | ❌ | Firma criptográfica híbrida | JSON con estructura FirmaHibrida | `{...}` |
| `fecha_emision` | TIMESTAMP WITH TIME ZONE | ✅ | ❌ | Fecha de emisión | No futura | `2026-12-10T14:30:00Z` |
| `organismo_emisor` | VARCHAR(255) | ❌ | ❌ | Organismo que emitió el documento | Máximo 255 chars | `SENASA Argentina` |
| `ltv_archive_ref` | VARCHAR(255) | ❌ | ❌ | Referencia al archivo LTV | Máximo 255 chars | `ltv-archive-ref-123` |
| `metadatos` | JSONB | ❌ | ❌ | Metadatos adicionales (EXIF, etc.) | JSON válido | `{"pages": 2}` |
| `tamano_bytes` | BIGINT | ❌ | ❌ | Tamaño del documento en bytes | > 0 | `2048576` |
| `mime_type` | VARCHAR(100) | ❌ | ❌ | Tipo MIME del documento | MIME válido | `application/pdf` |
| `metadata` | JSONB | ❌ | ❌ | Metadatos adicionales | JSON válido | `{"pages": 2}` |

**Constraints:**

```sql
ALTER TABLE documentos ADD CONSTRAINT pk_documentos PRIMARY KEY (id);
ALTER TABLE documentos ADD CONSTRAINT fk_documentos_equino FOREIGN KEY (equino_id) REFERENCES equinos(id) ON DELETE CASCADE;
ALTER TABLE documentos ADD CONSTRAINT chk_documentos_tipo CHECK (tipo IN ('CertificadoNacimiento', 'CertificadoDefuncion', 'ContratoAdopcion', 'ContratoTransferencia', 'CertificadoSanitario', 'CertificadoVacunacion', 'CertificadoDNA', 'CertificadoCompetencia', 'PasaporteVida', 'Foto', 'Video', 'Otro'));
ALTER TABLE documentos ADD CONSTRAINT chk_documentos_hash CHECK (hash_sha512 ~ '^[a-f0-9]{128}$');
ALTER TABLE documentos ADD CONSTRAINT chk_documentos_tamano CHECK (tamano_bytes > 0);
```

**Índices:**

```sql
CREATE INDEX idx_documentos_equino_id ON documentos(equino_id);
CREATE INDEX idx_documentos_tipo ON documentos(tipo);
CREATE INDEX idx_documentos_fecha_emision ON documentos(fecha_emision DESC);
CREATE INDEX idx_documentos_hash_sha512 ON documentos(hash_sha512);
```

**Ejemplo JSON:**

```json
{
  "id": "doc-uuid-123",
  "equino_id": "550e8400-e29b-41d4-a716-446655440000",
  "tipo": "CertificadoNacimiento",
  "url": "s3://hayate-worm/docs/doc-uuid-123.pdf",
  "hash_sha512": "a1b2c3d4e5f6...",
  "firma_pqc": {
    "clasica": "Ed25519_signature_base64...",
    "pqc": "ML-DSA-65_signature_base64...",
    "timestamp": "2026-12-10T14:30:00Z",
    "ltv_archive_ref": "ltv-archive-ref-123"
  },
  "fecha_emision": "2026-12-10T14:30:00Z",
  "organismo_emisor": "SENASA Argentina",
  "ltv_archive_ref": "ltv-archive-ref-123",
  "metadatos": {
    "pages": 2,
    "issuer_did": "did:hayate:senasa-argentina"
  },
  "tamano_bytes": 2048576,
  "mime_type": "application/pdf"
}
```

---

## 4. Value Objects

### 4.1. DID (Decentralized Identifier)

**Descripción:** Identificador descentralizado según estándar W3C DID Core.

**Tipo:** `VARCHAR(255)`

**Formato:** `did:hayate:{uuid-v4}`

**Validación:**

```typescript
const DID_REGEX = /^did:hayate:[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$/i;
```

**Ejemplo:**

```json
"did:hayate:550e8400-e29b-41d4-a716-446655440000"
```

---

### 4.2. Microchip

**Descripción:** Identificador físico según ISO 11784/11785.

**Tipo:** `VARCHAR(15)`

**Formato:** 15 dígitos numéricos `[País 3][Fabricante 4][Serial 8]`

**Validación:**

```typescript
const MICROCHIP_REGEX = /^[0-9]{15}$/;
```

**Ejemplo:**

```json
"032123456789012"
```

---

### 4.3. UELN (Universal Equine Life Number)

**Descripción:** Número de vida universal para équidos.

**Tipo:** `VARCHAR(15)`

**Formato:** `[País 3][Raza 3][Número 9]`

**Validación:**

```typescript
const UELN_REGEX = /^[A-Z]{3}[A-Z0-9]{3}[0-9]{9}$/;
```

**Ejemplo:**

```json
"ARG001234567890"
```

---

### 4.4. EstadoVital

**Descripción:** Estado del equino en el ciclo de vida.

**Tipo:** `VARCHAR(50)`

**Valores:**

| Valor | Descripción |
|-------|-------------|
| `NN` | No Identificado |
| `Activo` | Identificado y operativo |
| `En_Rescate` | En operativo de rescate |
| `En_Rehabilitacion` | En rehabilitación |
| `Adoptado` | En familia adoptiva |
| `Retirado` | Retirado del servicio |
| `Fallecido` | Fallecido (estado final) |

**Ejemplo:**

```json
"Activo"
```

---

### 4.5. Visibilidad

**Descripción:** Controla qué campos del perfil del equino son visibles públicamente.

**Tipo:** `JSONB`

**Estructura:**

```typescript
interface Visibilidad {
  nivel: 'Publico' | 'Restringido' | 'Privado' | 'Anonimo';
  campos_ocultos: string[];
  zkp_proof?: string;
}
```

**Ejemplo:**

```json
{
  "nivel": "Publico",
  "campos_ocultos": ["propietario", "ubicacion_exacta", "documentos_legales"],
  "zkp_proof": "zkp_proof_base64..."
}
```

---

### 4.6. FirmaHibrida

**Descripción:** Firma criptográfica híbrida (clásica + post-cuántica) con LTV.

**Tipo:** `JSONB`

**Estructura:**

```typescript
interface FirmaHibrida {
  clasica: string; // Ed25519 signature (base64)
  pqc: string; // ML-DSA-65 signature (base64)
  timestamp: string; // RFC 3161 timestamp
  ltv_archive_ref: string; // Reference to LTV archive
}
```

**Ejemplo:**

```json
{
  "clasica": "Ed25519_signature_base64...",
  "pqc": "ML-DSA-65_signature_base64...",
  "timestamp": "2026-12-10T14:30:00Z",
  "ltv_archive_ref": "ltv-archive-ref-123"
}
```

---

### 4.7. AtributoVersionado

**Descripción:** Representa un cambio en un atributo del equino, con versionado y audit trail.

**Tipo:** `JSONB` (almacenado en tabla `atributos_versionados`)

**Estructura:**

```typescript
interface AtributoVersionado {
  nombre: string;
  valor: any;
  version: number;
  fecha_cambio: string;
  actor_did: string;
  justificacion: string;
}
```

**Ejemplo:**

```json
{
  "nombre": "peso",
  "valor": 450,
  "version": 5,
  "fecha_cambio": "2026-12-10T14:30:00Z",
  "actor_did": "did:hayate:veterinario-123",
  "justificacion": "Control mensual de peso"
}
```

---

## 5. Enumeraciones

### 5.1. TipoIdentificador

| Valor | Descripción | Formato | Ejemplo |
|-------|-------------|---------|---------|
| `DID` | Decentralized Identifier | `did:hayate:{uuid}` | `did:hayate:550e8400-...` |
| `Microchip` | Microchip ISO 11784/11785 | 15 dígitos | `032123456789012` |
| `UELN` | Universal Equine Life Number | 15 chars alfanuméricos | `ARG001234567890` |
| `RegistroSENASA` | Registro SENASA | Variable | `SEN-2020-12345` |
| `RegistroFEI` | Registro FEI | Variable | `FEI-ARG-12345` |
| `RegistroStudBook` | Registro Stud Book | Variable | `SB-ARG-12345` |
| `NombreRegistrado` | Nombre oficial registrado | Texto | `Relámpago del Sur` |
| `Tattoo` | Tatuaje identificador | Alfanumérico | `TAT-12345` |
| `Otro` | Otro tipo de identificador | Variable | `CUSTOM-123` |

---

### 5.2. TipoPropietario

| Valor | Descripción | Ejemplo |
|-------|-------------|---------|
| `Particular` | Persona física | Juan Pérez |
| `Santuario` | Organización de rescate | Refugio Los Aromos |
| `Haras` | Establecimiento de cría | Haras El Paraíso |
| `Federacion` | Federación ecuestre | Federación Ecuestre Argentina |
| `Estado` | Entidad gubernamental | SENASA |
| `Otro` | Otro tipo | ONG Animal Welfare |

---

### 5.3. TipoDocumento

| Valor | Descripción | Retención | Requiere PQC |
|-------|-------------|-----------|--------------|
| `CertificadoNacimiento` | Certificado de nacimiento | Permanente | ✅ Sí |
| `CertificadoDefuncion` | Certificado de defunción | Permanente | ✅ Sí |
| `ContratoAdopcion` | Contrato de adopción | 20 años | ✅ Sí |
| `ContratoTransferencia` | Contrato de transferencia | 20 años | ✅ Sí |
| `CertificadoSanitario` | Certificado sanitario | 10 años | ✅ Sí |
| `CertificadoVacunacion` | Certificado de vacunación | 5 años | ❌ No |
| `CertificadoDNA` | Certificado de parentesco DNA | Permanente | ✅ Sí |
| `CertificadoCompetencia` | Certificado de competición | 10 años | ❌ No |
| `PasaporteVida` | Pasaporte de Vida (VC consolidado) | Permanente | ✅ Sí |
| `Foto` | Fotografía del equino | 5 años | ❌ No |
| `Video` | Video del equino | 5 años | ❌ No |
| `Otro` | Otro tipo de documento | Variable | Según caso |

---

### 5.4. NivelVisibilidad

| Valor | Descripción | Acceso |
|-------|-------------|--------|
| `Publico` | Visible para todos | Sin autenticación |
| `Restringido` | Solo usuarios autorizados | Autenticación + autorización |
| `Privado` | Solo propietario y autoridades | Autenticación + ownership |
| `Anonimo` | Identidad protegida con ZKP | ZKP verification |

---

## 6. Relaciones entre Entidades

### 6.1. Diagrama de Relaciones

```plantuml
@startuml Entity_Relationships
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Relaciones entre Entidades — UMA (疾風)

entity "Equino" as Equino {
  * id: UUID
  * did: DID
  --
  nombre: VARCHAR(100)
  estado_vital: EstadoVital
}

entity "Identificador" as Identificador {
  * id: UUID
  * equino_id: UUID
  --
  tipo: TipoIdentificador
  valor: VARCHAR(255)
}

entity "Propietario" as Propietario {
  * id: UUID
  * equino_id: UUID
  --
  actor_did: DID
  tipo: TipoPropietario
}

entity "Genealogia" as Genealogia {
  * id: UUID
  * equino_id: UUID
  --
  padre_did: DID
  madre_did: DID
}

entity "Documento" as Documento {
  * id: UUID
  * equino_id: UUID
  --
  tipo: TipoDocumento
  url: TEXT
}

entity "AtributoVersionado" as Atributo {
  * id: UUID
  * equino_id: UUID
  --
  nombre: VARCHAR(100)
  valor: JSONB
  version: INTEGER
}

Equino ||--o{ Identificador : "tiene 1..*"
Equino ||--o{ Propietario : "historial 0..*"
Equino ||--o| Genealogia : "tiene 0..1"
Equino ||--o{ Documento : "tiene 0..*"
Equino ||--o{ Atributo : "versiona 0..*"

note right of Equino
  **Aggregate Root**
  Controla todas las
  transacciones
end note

note right of Identificador
  **Unique per type**
  Solo un identificador
  activo por tipo
end note

note right of Propietario
  **Single active**
  Solo un propietario
  activo a la vez
end note

@enduml
```

### 6.2. Tabla de Relaciones

| Entidad Origen | Entidad Destino | Tipo | Cardinalidad | Descripción |
|----------------|-----------------|------|--------------|-------------|
| **Equino** | **Identificador** | Composición | 1..* | Un equino tiene uno o más identificadores |
| **Equino** | **Propietario** | Agregación | 0..* | Historial de propietarios (solo uno activo) |
| **Equino** | **Genealogía** | Composición | 0..1 | Genealogía opcional |
| **Equino** | **Documento** | Agregación | 0..* | Documentos asociados |
| **Equino** | **AtributoVersionado** | Composición | 0..* | Historial de cambios de atributos |
| **Propietario** | **Documento** | Asociación | 0..1 | Documento de transferencia |
| **Genealogía** | **Documento** | Asociación | 0..1 | Certificado DNA |

---

## 7. Esquema de Base de Datos

### 7.1. Schema Completo PostgreSQL

```sql
-- Schema: uma
-- Descripción: Esquema para el motor UMA (Identidad Equina)

CREATE SCHEMA IF NOT EXISTS uma;

-- Tabla: equinos
CREATE TABLE uma.equinos (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    did VARCHAR(255) UNIQUE NOT NULL,
    nombre VARCHAR(100) NOT NULL,
    raza VARCHAR(100),
    sexo VARCHAR(10) NOT NULL,
    fecha_nacimiento DATE,
    capa VARCHAR(50),
    estado_vital VARCHAR(50) NOT NULL DEFAULT 'NN',
    tenant_id UUID NOT NULL,
    version INTEGER NOT NULL DEFAULT 0,
    created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    deleted_at TIMESTAMP WITH TIME ZONE,
    
    CONSTRAINT chk_equinos_sexo CHECK (sexo IN ('Macho', 'Hembra', 'Capon')),
    CONSTRAINT chk_equinos_estado_vital CHECK (estado_vital IN ('NN', 'Activo', 'En_Rescate', 'En_Rehabilitacion', 'Adoptado', 'Retirado', 'Fallecido')),
    CONSTRAINT chk_equinos_version CHECK (version >= 0),
    CONSTRAINT chk_equinos_fechas CHECK (created_at <= updated_at)
);

CREATE INDEX idx_equinos_did ON uma.equinos(did);
CREATE INDEX idx_equinos_tenant_id ON uma.equinos(tenant_id);
CREATE INDEX idx_equinos_estado_vital ON uma.equinos(estado_vital);
CREATE INDEX idx_equinos_sexo ON uma.equinos(sexo);
CREATE INDEX idx_equinos_raza ON uma.equinos(raza);
CREATE INDEX idx_equinos_created_at ON uma.equinos(created_at DESC);
CREATE INDEX idx_equinos_updated_at ON uma.equinos(updated_at DESC);

-- Tabla: identificadores
CREATE TABLE uma.identificadores (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    equino_id UUID NOT NULL,
    tipo VARCHAR(50) NOT NULL,
    valor VARCHAR(255) NOT NULL,
    verificado BOOLEAN NOT NULL DEFAULT false,
    fecha_vinculacion TIMESTAMP WITH TIME ZONE NOT NULL,
    organismo_certificador VARCHAR(255),
    fecha_verificacion TIMESTAMP WITH TIME ZONE,
    activo BOOLEAN NOT NULL DEFAULT true,
    metadata JSONB,
    
    CONSTRAINT fk_identificadores_equino FOREIGN KEY (equino_id) REFERENCES uma.equinos(id) ON DELETE CASCADE,
    CONSTRAINT uk_identificadores_equino_tipo_valor UNIQUE (equino_id, tipo, valor),
    CONSTRAINT chk_identificadores_tipo CHECK (tipo IN ('DID', 'Microchip', 'UELN', 'RegistroSENASA', 'RegistroFEI', 'RegistroStudBook', 'NombreRegistrado', 'Tattoo', 'Otro')),
    CONSTRAINT chk_identificadores_fechas CHECK (fecha_vinculacion <= COALESCE(fecha_verificacion, fecha_vinculacion))
);

CREATE INDEX idx_identificadores_equino_id ON uma.identificadores(equino_id);
CREATE INDEX idx_identificadores_tipo ON uma.identificadores(tipo);
CREATE INDEX idx_identificadores_valor ON uma.identificadores(valor);
CREATE INDEX idx_identificadores_verificado ON uma.identificadores(verificado);
CREATE UNIQUE INDEX idx_identificadores_equino_tipo ON uma.identificadores(equino_id, tipo) WHERE activo = true;

-- Tabla: propietarios
CREATE TABLE una.propietarios (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    equino_id UUID NOT NULL,
    actor_did VARCHAR(255) NOT NULL,
    tipo VARCHAR(50) NOT NULL,
    fecha_adquisicion TIMESTAMP WITH TIME ZONE NOT NULL,
    fecha_transferencia TIMESTAMP WITH TIME ZONE,
    activo BOOLEAN NOT NULL DEFAULT true,
    documento_transferencia_id UUID,
    metadata JSONB,
    
    CONSTRAINT fk_propietarios_equino FOREIGN KEY (equino_id) REFERENCES uma.equinos(id) ON DELETE CASCADE,
    CONSTRAINT fk_propietarios_documento FOREIGN KEY (documento_transferencia_id) REFERENCES uma.documentos(id) ON DELETE SET NULL,
    CONSTRAINT chk_propietarios_tipo CHECK (tipo IN ('Particular', 'Santuario', 'Haras', 'Federacion', 'Estado', 'Otro')),
    CONSTRAINT chk_propietarios_fechas CHECK (fecha_adquisicion <= COALESCE(fecha_transferencia, fecha_adquisicion)),
    CONSTRAINT chk_propietarios_activo_unico UNIQUE (equino_id) WHERE activo = true
);

CREATE INDEX idx_propietarios_equino_id ON una.propietarios(equino_id);
CREATE INDEX idx_propietarios_actor_did ON una.propietarios(actor_did);
CREATE INDEX idx_propietarios_activo ON una.propietarios(activo);
CREATE INDEX idx_propietarios_fecha_adquisicion ON una.propietarios(fecha_adquisicion DESC);

-- Tabla: genealogias
CREATE TABLE una.genealogias (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    equino_id UUID NOT NULL,
    padre_did VARCHAR(255),
    madre_did VARCHAR(255),
    abuelo_paterno_did VARCHAR(255),
    abuela_paterna_did VARCHAR(255),
    abuelo_materno_did VARCHAR(255),
    abuela_materna_did VARCHAR(255),
    certificado_dna_id UUID,
    stud_book VARCHAR(255),
    numero_registro VARCHAR(100),
    coeficiente_consanguinidad DECIMAL(5,4),
    metadata JSONB,
    
    CONSTRAINT fk_genealogias_equino FOREIGN KEY (equino_id) REFERENCES una.equinos(id) ON DELETE CASCADE,
    CONSTRAINT fk_genealogias_certificado_dna FOREIGN KEY (certificado_dna_id) REFERENCES una.documentos(id) ON DELETE SET NULL,
    CONSTRAINT uk_genealogias_equino UNIQUE (equino_id),
    CONSTRAINT chk_genealogias_coeficiente CHECK (coeficiente_consanguinidad >= 0 AND coeficiente_consanguinidad <= 1)
);

CREATE INDEX idx_genealogias_equino_id ON una.genealogias(equino_id);
CREATE INDEX idx_genealogias_padre_did ON una.genealogias(padre_did);
CREATE INDEX idx_genealogias_madre_did ON una.genealogias(madre_did);
CREATE INDEX idx_genealogias_stud_book ON una.genealogias(stud_book);

-- Tabla: documentos
CREATE TABLE una.documentos (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    equino_id UUID NOT NULL,
    tipo VARCHAR(100) NOT NULL,
    url TEXT NOT NULL,
    hash_sha512 VARCHAR(128) NOT NULL,
    firma_pqc JSONB NOT NULL,
    fecha_emision TIMESTAMP WITH TIME ZONE NOT NULL,
    organismo_emisor VARCHAR(255),
    ltv_archive_ref VARCHAR(255),
    metadatos JSONB,
    tamano_bytes BIGINT,
    mime_type VARCHAR(100),
    
    CONSTRAINT fk_documentos_equino FOREIGN KEY (equino_id) REFERENCES una.equinos(id) ON DELETE CASCADE,
    CONSTRAINT chk_documentos_tipo CHECK (tipo IN ('CertificadoNacimiento', 'CertificadoDefuncion', 'ContratoAdopcion', 'ContratoTransferencia', 'CertificadoSanitario', 'CertificadoVacunacion', 'CertificadoDNA', 'CertificadoCompetencia', 'PasaporteVida', 'Foto', 'Video', 'Otro')),
    CONSTRAINT chk_documentos_hash CHECK (hash_sha512 ~ '^[a-f0-9]{128}$'),
    CONSTRAINT chk_documentos_tamano CHECK (tamano_bytes > 0)
);

CREATE INDEX idx_documentos_equino_id ON una.documentos(equino_id);
CREATE INDEX idx_documentos_tipo ON una.documentos(tipo);
CREATE INDEX idx_documentos_fecha_emision ON una.documentos(fecha_emision DESC);
CREATE INDEX idx_documentos_hash_sha512 ON una.documentos(hash_sha512);

-- Tabla: atributos_versionados
CREATE TABLE una.atributos_versionados (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    equino_id UUID NOT NULL,
    nombre VARCHAR(100) NOT NULL,
    valor JSONB NOT NULL,
    version INTEGER NOT NULL,
    fecha_cambio TIMESTAMP WITH TIME ZONE NOT NULL,
    actor_did VARCHAR(255) NOT NULL,
    justificacion TEXT,
    
    CONSTRAINT fk_atributos_equino FOREIGN KEY (equino_id) REFERENCES una.equinos(id) ON DELETE CASCADE,
    CONSTRAINT chk_atributos_version CHECK (version >= 1)
);

CREATE INDEX idx_atributos_equino_id ON una.atributos_versionados(equino_id);
CREATE INDEX idx_atributos_nombre ON una.atributos_versionados(nombre);
CREATE INDEX idx_atributos_version ON una.atributos_versionados(version DESC);
CREATE INDEX idx_atributos_fecha_cambio ON una.atributos_versionados(fecha_cambio DESC);
```

---

## 8. Contratos de API (DTOs)

### 8.1. Request DTOs

#### CrearEquinoRequest

```typescript
interface CrearEquinoRequest {
  nombre: string; // 1-100 chars
  raza?: string; // Máximo 100 chars
  sexo: 'Macho' | 'Hembra' | 'Capon';
  fecha_nacimiento?: string; // ISO 8601 date
  capa?: string; // Máximo 50 chars
  microchip?: string; // 15 dígitos (ISO 11784/11785)
  ueln?: string; // 15 chars (UELN format)
  tenant_id: string; // UUID
}
```

**Ejemplo:**

```json
{
  "nombre": "Relámpago",
  "raza": "Criollo",
  "sexo": "Macho",
  "fecha_nacimiento": "2020-05-15",
  "capa": "Tordillo",
  "microchip": "032123456789012",
  "ueln": "ARG001234567890",
  "tenant_id": "tenant-123-uuid"
}
```

#### ActualizarEquinoRequest

```typescript
interface ActualizarEquinoRequest {
  nombre?: string;
  raza?: string;
  capa?: string;
  fecha_nacimiento?: string;
  justificacion: string; // Requerido para auditar cambios
}
```

#### AgregarIdentificadorRequest

```typescript
interface AgregarIdentificadorRequest {
  tipo: 'Microchip' | 'UELN' | 'RegistroSENASA' | 'RegistroFEI' | 'RegistroStudBook' | 'NombreRegistrado' | 'Tattoo' | 'Otro';
  valor: string;
  organismo_certificador?: string;
  metadata?: Record<string, any>;
}
```

### 8.2. Response DTOs

#### EquinoResponse

```typescript
interface EquinoResponse {
  id: string; // UUID
  did: string; // DID
  nombre: string;
  raza?: string;
  sexo: string;
  fecha_nacimiento?: string;
  capa?: string;
  estado_vital: string;
  tenant_id: string;
  version: number;
  created_at: string; // ISO 8601
  updated_at: string;
  identificadores: IdentificadorResponse[];
  propietario_activo?: PropietarioResponse;
  genealogia?: GenealogiaResponse;
}
```

**Ejemplo:**

```json
{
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
      "id": "id-uuid-123",
      "tipo": "Microchip",
      "valor": "032123456789012",
      "verificado": true,
      "fecha_vinculacion": "2026-12-10T14:30:00Z",
      "organismo_certificador": "SENASA Argentina"
    }
  ],
  "propietario_activo": {
    "id": "prop-uuid-123",
    "actor_did": "did:hayate:user-123",
    "tipo": "Santuario",
    "fecha_adquisicion": "2026-12-10T14:30:00Z"
  },
  "genealogia": {
    "id": "gen-uuid-123",
    "padre_did": "did:hayate:padre-uuid",
    "madre_did": "did:hayate:madre-uuid",
    "stud_book": "Stud Book Argentino - Tomo XLV",
    "numero_registro": "SB-2020-12345"
  }
}
```

#### IdentificadorResponse

```typescript
interface IdentificadorResponse {
  id: string;
  tipo: string;
  valor: string;
  verificado: boolean;
  fecha_vinculacion: string;
  organismo_certificador?: string;
  fecha_verificacion?: string;
  activo: boolean;
  metadata?: Record<string, any>;
}
```

#### PropietarioResponse

```typescript
interface PropietarioResponse {
  id: string;
  actor_did: string;
  tipo: string;
  fecha_adquisicion: string;
  fecha_transferencia?: string;
  activo: boolean;
  metadata?: Record<string, any>;
}
```

#### GenealogiaResponse

```typescript
interface GenealogiaResponse {
  id: string;
  padre_did?: string;
  madre_did?: string;
  abuelo_paterno_did?: string;
  abuela_paterna_did?: string;
  abuelo_materno_did?: string;
  abuela_materna_did?: string;
  certificado_dna_id?: string;
  stud_book?: string;
  numero_registro?: string;
  coeficiente_consanguinidad?: number;
  metadata?: Record<string, any>;
}
```

---

## 9. Ejemplos de Datos

### 9.1. Equino Completo (Ejemplo Realista)

```json
{
  "equino": {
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
    "updated_at": "2026-12-10T15:00:00Z"
  },
  "identificadores": [
    {
      "id": "id-uuid-123",
      "tipo": "DID",
      "valor": "did:hayate:550e8400-e29b-41d4-a716-446655440000",
      "verificado": true,
      "fecha_vinculacion": "2026-12-10T14:30:00Z",
      "organismo_certificador": "HAYATE System",
      "activo": true
    },
    {
      "id": "id-uuid-124",
      "tipo": "Microchip",
      "valor": "032123456789012",
      "verificado": true,
      "fecha_vinculacion": "2026-12-10T14:35:00Z",
      "organismo_certificador": "SENASA Argentina",
      "fecha_verificacion": "2026-12-11T10:00:00Z",
      "activo": true,
      "metadata": {
        "lector": "Allflex RS320",
        "ubicacion_implantacion": "Cuello izquierdo"
      }
    },
    {
      "id": "id-uuid-125",
      "tipo": "UELN",
      "valor": "ARG001234567890",
      "verificado": true,
      "fecha_vinculacion": "2026-12-10T14:40:00Z",
      "organismo_certificador": "Federación Gaucha Argentina",
      "fecha_verificacion": "2026-12-12T09:00:00Z",
      "activo": true
    }
  ],
  "propietarios": [
    {
      "id": "prop-uuid-123",
      "actor_did": "did:hayate:user-123",
      "tipo": "Santuario",
      "fecha_adquisicion": "2026-12-10T14:30:00Z",
      "activo": true,
      "metadata": {
        "santuario_nombre": "Refugio Los Aromos",
        "santuario_registro": "SENASA-12345"
      }
    }
  ],
  "genealogia": {
    "id": "gen-uuid-123",
    "padre_did": "did:hayate:padre-uuid",
    "madre_did": "did:hayate:madre-uuid",
    "abuelo_paterno_did": "did:hayate:abuelo-p-uuid",
    "abuela_paterna_did": null,
    "abuelo_materno_did": null,
    "abuela_materna_did": "did:hayate:abuela-m-uuid",
    "certificado_dna_id": "doc-dna-uuid",
    "stud_book": "Stud Book Argentino - Tomo XLV",
    "numero_registro": "SB-2020-12345",
    "coeficiente_consanguinidad": 0.0625,
    "metadata": {
      "verificado": true,
      "laboratorio": "LabGenética Argentina",
      "fecha_certificado": "2026-11-15"
    }
  },
  "documentos": [
    {
      "id": "doc-uuid-123",
      "tipo": "CertificadoNacimiento",
      "url": "s3://hayate-worm/docs/doc-uuid-123.pdf",
      "hash_sha512": "a1b2c3d4e5f6...",
      "firma_pqc": {
        "clasica": "Ed25519_signature_base64...",
        "pqc": "ML-DSA-65_signature_base64...",
        "timestamp": "2026-12-10T14:30:00Z",
        "ltv_archive_ref": "ltv-archive-ref-123"
      },
      "fecha_emision": "2026-12-10T14:30:00Z",
      "organismo_emisor": "SENASA Argentina",
      "ltv_archive_ref": "ltv-archive-ref-123",
      "tamano_bytes": 2048576,
      "mime_type": "application/pdf"
    }
  ],
  "atributos_versionados": [
    {
      "id": "attr-uuid-123",
      "nombre": "peso",
      "valor": 450,
      "version": 5,
      "fecha_cambio": "2026-12-10T14:30:00Z",
      "actor_did": "did:hayate:veterinario-123",
      "justificacion": "Control mensual de peso"
    },
    {
      "id": "attr-uuid-124",
      "nombre": "capa",
      "valor": "Tordillo",
      "version": 1,
      "fecha_cambio": "2026-12-10T14:30:00Z",
      "actor_did": "did:hayate:veterinario-123",
      "justificacion": "Registro inicial"
    }
  ]
}
```

---

## 10. Reglas de Validación

### 10.1. Tabla de Validaciones

| Entidad | Atributo | Regla | Tipo | Mensaje de Error |
|---------|----------|-------|------|------------------|
| **Equino** | `did` | Formato DID válido | Formato | "DID debe tener formato did:hayate:{uuid}" |
| **Equino** | `nombre` | 1-100 caracteres, solo letras/espacios/guiones | Formato | "Nombre debe tener 1-100 caracteres válidos" |
| **Equino** | `sexo` | Uno de: Macho, Hembra, Capon | Enum | "Sexo debe ser Macho, Hembra o Capon" |
| **Equino** | `estado_vital` | Uno de: NN, Activo, En_Rescate, etc. | Enum | "Estado vital inválido" |
| **Equino** | `version` | >= 0 | Rango | "Versión debe ser >= 0" |
| **Identificador** | `tipo` | Uno de: DID, Microchip, UELN, etc. | Enum | "Tipo de identificador inválido" |
| **Identificador** | `valor` | Según tipo (ver Identifier Standards) | Formato | "Valor de identificador inválido" |
| **Identificador** | `equino_id + tipo + valor` | Único (si activo) | Unicidad | "Ya existe este identificador para el equino" |
| **Propietario** | `actor_did` | Formato DID válido | Formato | "DID de actor inválido" |
| **Propietario** | `tipo` | Uno de: Particular, Santuario, etc. | Enum | "Tipo de propietario inválido" |
| **Propietario** | `equino_id` | Solo uno activo | Negocio | "Ya existe un propietario activo para este equino" |
| **Genealogía** | `coeficiente_consanguinidad` | 0.0000 - 1.0000 | Rango | "Coeficiente debe estar entre 0 y 1" |
| **Genealogía** | `equino_id` | Único (1:1) | Unicidad | "Ya existe genealogía para este equino" |
| **Documento** | `hash_sha512` | 128 chars hex | Formato | "Hash SHA-512 inválido" |
| **Documento** | `tamano_bytes` | > 0 | Rango | "Tamaño debe ser > 0" |
| **Documento** | `tipo` | Uno de: CertificadoNacimiento, etc. | Enum | "Tipo de documento inválido" |

### 10.2. Validación en Código

```typescript
// validation.ts
import { z } from 'zod';

const CrearEquinoSchema = z.object({
  nombre: z.string().min(1).max(100).regex(/^[a-zA-ZáéíóúÁÉÍÓÚñÑ\s\-']+$/),
  raza: z.string().max(100).optional(),
  sexo: z.enum(['Macho', 'Hembra', 'Capon']),
  fecha_nacimiento: z.string().regex(/^\d{4}-\d{2}-\d{2}$/).optional(),
  capa: z.string().max(50).optional(),
  microchip: z.string().regex(/^[0-9]{15}$/).optional(),
  ueln: z.string().regex(/^[A-Z]{3}[A-Z0-9]{3}[0-9]{9}$/).optional(),
  tenant_id: z.string().uuid()
});

const AgregarIdentificadorSchema = z.object({
  tipo: z.enum(['Microchip', 'UELN', 'RegistroSENASA', 'RegistroFEI', 'RegistroStudBook', 'NombreRegistrado', 'Tattoo', 'Otro']),
  valor: z.string().min(1).max(255),
  organismo_certificador: z.string().max(255).optional(),
  metadata: z.record(z.any()).optional()
});

// Usage
const result = CrearEquinoSchema.safeParse(request.body);
if (!result.success) {
  return res.status(400).json({
    error: {
      code: 'VALIDATION_ERROR',
      message: 'Datos de entrada inválidos',
      details: result.error.issues
    }
  });
}
```

---

## 11. Consideraciones de Seguridad y Privacidad

### 11.1. Clasificación de Datos

| Dato | Clasificación | Tratamiento |
|------|---------------|-------------|
| **DID** | Público | Visible en perfiles públicos |
| **Microchip** | Confidencial | Hash en APIs públicas, completo en APIs autorizadas |
| **UELN** | Público | Visible en perfiles públicos |
| **Nombre** | Público | Visible en perfiles públicos |
| **Propietario DID** | Restringido | Solo para usuarios autorizados |
| **Documentos legales** | Restringido | Solo para propietario y autoridades |
| **Genealogía** | Público | Visible en perfiles públicos |
| **Atributos versionados** | Restringido | Solo para usuarios autorizados |

### 11.2. Encriptación

| Dato | Encriptación | Método |
|------|--------------|--------|
| **Datos en reposo** | AES-256-GCM | PostgreSQL TDE |
| **Datos en tránsito** | TLS 1.3 + hybrid KEM | HTTPS |
| **Microchips en logs** | Hash SHA-512 | Anonimización |
| **DIDs de propietarios** | Hash SHA-512 | Anonimización en logs |

### 11.3. Control de Acceso

| Rol | Lectura | Escritura | Eliminación |
|-----|---------|-----------|-------------|
| **Propietario** | ✅ Completa | ✅ Sus datos | ❌ No (soft delete) |
| **Veterinario autorizado** | ✅ Perfil completo | ✅ Datos clínicos | ❌ No |
| **Santuario (tenant)** | ✅ Equinos del tenant | ✅ Equinos del tenant | ❌ No (soft delete) |
| **Público** | ✅ Perfil público sanitizado | ❌ No | ❌ No |
| **Administrador** | ✅ Completa | ✅ Completa | ✅ Soft delete |
| **Auditores** | ✅ Completa (read-only) | ❌ No | ❌ No |

---

## 12. Migración y Versionado de Schema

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
```

### 12.2. Ejemplo de Migration Script

```sql
-- V1__create_uma_schema.sql

CREATE SCHEMA IF NOT EXISTS uma;

CREATE TABLE uma.equinos (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    did VARCHAR(255) UNIQUE NOT NULL,
    nombre VARCHAR(100) NOT NULL,
    raza VARCHAR(100),
    sexo VARCHAR(10) NOT NULL,
    fecha_nacimiento DATE,
    capa VARCHAR(50),
    estado_vital VARCHAR(50) NOT NULL DEFAULT 'NN',
    tenant_id UUID NOT NULL,
    version INTEGER NOT NULL DEFAULT 0,
    created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    deleted_at TIMESTAMP WITH TIME ZONE,
    
    CONSTRAINT chk_equinos_sexo CHECK (sexo IN ('Macho', 'Hembra', 'Capon')),
    CONSTRAINT chk_equinos_estado_vital CHECK (estado_vital IN ('NN', 'Activo', 'En_Rescate', 'En_Rehabilitacion', 'Adoptado', 'Retirado', 'Fallecido')),
    CONSTRAINT chk_equinos_version CHECK (version >= 0),
    CONSTRAINT chk_equinos_fechas CHECK (created_at <= updated_at)
);

-- Índices
CREATE INDEX idx_equinos_did ON uma.equinos(did);
CREATE INDEX idx_equinos_tenant_id ON uma.equinos(tenant_id);
CREATE INDEX idx_equinos_estado_vital ON uma.equinos(estado_vital);
```

### 12.3. Versionado de Schema

| Versión | Fecha | Cambios | Migración Requerida |
|---------|-------|---------|---------------------|
| **1.0** | 2026-12-10 | Schema inicial | — |
| **1.1** | 2027-03-01 | Agregar columna `capa` | No (campo opcional) |
| **1.2** | 2027-06-01 | Agregar tabla `atributos_versionados` | No (tabla nueva) |
| **2.0** | 2027-12-01 | Cambiar enum `estado_vital` (agregar `En_Adopcion`) | Sí (migration script) |

---

## 13. ADRs de Datos

### 13.1. ADR-DATA-001: PostgreSQL como Base de Datos Principal

- **Estado**: Aceptado
- **Contexto:** Necesidad de ACID compliance, JSONB support, y extensibilidad.
- **Decisión:** Usar PostgreSQL 15+ como base de datos principal.
- **Consecuencias:**
  - ✅ ACID compliance para transacciones críticas
  - ✅ JSONB para datos semi-estructurados
  - ✅ Extensibilidad (custom types, functions)
  - ⚠️ Requiere DBA especializado
  - ⚠️ Costo de licencias (si enterprise)
  - ⚠️ Curva de aprendizaje para equipo

### 13.2. ADR-DATA-002: Soft Delete en lugar de Hard Delete

- **Estado**: Aceptado
- **Contexto:** Los datos de equinos tienen valor histórico y legal; no deben eliminarse físicamente.
- **Decisión:** Implementar soft delete con columna `deleted_at`.
- **Consecuencias:**
  - ✅ Preservación de datos históricos
  - ✅ Compliance con regulaciones de retención
  - ✅ Posibilidad de restaurar datos
  - ⚠️ Overhead de storage
  - ⚠️ Queries deben filtrar `deleted_at IS NULL`
  - ⚠️ Requiere cleanup periódico de datos muy antiguos

### 13.3. ADR-DATA-003: JSONB para Metadatos Flexibles

- **Estado**: Aceptado
- **Contexto:** Diferentes tipos de identificadores y documentos requieren metadatos variables.
- **Decisión:** Usar JSONB para campos de metadatos en lugar de columnas fijas.
- **Consecuencias:**
  - ✅ Flexibilidad para diferentes tipos de datos
  - ✅ Schema evolution sin migrations
  - ✅ Queryable con operadores JSONB
  - ⚠️ Menor performance que columnas fijas
  - ⚠️ Validación de schema debe hacerse en aplicación
  - ⚠️ Indexing más complejo

### 13.4. ADR-DATA-004: Optimistic Locking con Versión

- **Estado**: Aceptado
- **Contexto:** Múltiples usuarios pueden modificar el mismo equino simultáneamente.
- **Decisión:** Implementar optimistic locking con columna `version`.
- **Consecuencias:**
  - ✅ Prevención de lost updates
  - ✅ Sin locks de base de datos
  - ✅ Mejor performance en lectura
  - ⚠️ Requiere manejo de conflictos en aplicación
  - ⚠️ Usuarios pueden ver errores de "versión desactualizada"
  - ⚠️ Incrementa complejidad de código

### 13.5. ADR-DATA-005: Partitioning por Tenant para Escalabilidad

- **Estado**: Aceptado
- **Contexto:** El sistema crecerá a miles de santuarios con millones de equinos.
- **Decisión:** Implementar table partitioning por `tenant_id` para mejorar performance.
- **Consecuencias:**
  - ✅ Mejor performance en queries por tenant
  - ✅ Escalabilidad horizontal
  - ✅ Facilita backup por tenant
  - ⚠️ Complejidad de implementación
  - ⚠️ Requiere PostgreSQL 10+
  - ⚠️ Queries cross-tenant más lentas

### 13.6. ADR-DATA-006: Event Sourcing para Audit Trail Completo

- **Estado**: Aceptado
- **Contexto:** Necesidad de trazabilidad completa de todos los cambios en datos de equinos.
- **Decisión:** Implementar event sourcing con KIZUSHI WORM para audit trail inmutable.
- **Consecuencias:**
  - ✅ Audit trail completo e inmutable
  - ✅ Capacidad de replay de eventos
  - ✅ Compliance con regulaciones
  - ⚠️ Complejidad de implementación
  - ⚠️ Storage adicional para eventos
  - ⚠️ Requiere event sourcing framework

### 13.7. ADR-DATA-007: Multi-Region Replication para Resiliencia

- **Estado**: Aceptado
- **Contexto:** El sistema debe estar disponible 99.99% incluso ante caídas de región.
- **Decisión:** Implementar multi-region replication con RDS Aurora Global Database.
- **Consecuencias:**
  - ✅ Alta disponibilidad (99.99%)
  - ✅ Resiliencia ante caídas de región
  - ✅ Menor latencia para usuarios globales
  - ⚠️ Costo 2-3x vs. single-region
  - ⚠️ Complejidad de replicación
  - ⚠️ Requiere manejo de conflictos en writes

---

## 14. Referencias Cruzadas

### 14.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `00_README.md` | Índice del EPIC |
| `01_EPIC_Domain_Model.md` | Modelo de dominio (entidades y value objects) |
| `04_Identifier_Standards.md` | Estándares de identificadores |
| `06_API_Contract_OpenAPI.md` | APIs que exponen estos datos |
| `10_UC_Specific_Data_Model.md` | Modelos de datos específicos por UC |

### 14.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `09_Cryptographic_Standards.md` | Firmas PQC para documentos |
| `11_Privacy_Framework.md` | Privacidad y consentimiento |
| `02_Naming_Conventions.md` | Convenciones de nombres |

### 14.3. Estándares Externos

| Estándar | Organización | URL | Aplicación |
|----------|--------------|-----|------------|
| **W3C DID Core** | W3C | https://www.w3.org/TR/did-core/ | Identidad descentralizada |
| **ISO 11784/11785** | ISO | https://www.iso.org/ | Microchips de animales |
| **UELN** | WAHO | https://www.waho.org/ | Número de vida universal |
| **PostgreSQL** | PostgreSQL | https://www.postgresql.org/ | Base de datos |
| **JSON Schema** | IETF | https://json-schema.org/ | Validación de JSON |
| **OpenAPI 3.0** | OpenAPI | https://www.openapis.org/ | Documentación de APIs |

### 14.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **Database** | PostgreSQL 15+ | Base de datos principal |
| **Migration** | Flyway, Liquibase | Schema migrations |
| **ORM** | Prisma, TypeORM, Sequelize | Object-relational mapping |
| **Validation** | Zod, Joi, Yup | Data validation |
| **Documentation** | Swagger, Redoc | API documentation |
| **Monitoring** | pg_stat_statements, Datadog | Database monitoring |
| **Backup** | pg_dump, AWS RDS snapshots | Data backup |
| **Replication** | RDS Aurora Global Database | Multi-region replication |

---

## 15. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-10 | Gastón Ruiz | Creación inicial del diccionario de datos con 5 entidades principales, 7 value objects, 4 enumeraciones, schema PostgreSQL completo, DTOs de API, ejemplos de datos, validaciones, seguridad/privacidad, migración y 7 ADRs |

---

## 📎 Anexos

- **Anexo A:** Schema SQL completo (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/schema.sql`)
- **Anexo B:** Migration scripts (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/migrations/`)
- **Anexo C:** JSON Schemas para validación (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/json-schemas/`)
- **Anexo D:** Ejemplos de datos de prueba (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/test-data.json`)
- **Anexo E:** Diagrama ER completo (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/er-diagram.png`)
- **Anexo F:** PostgreSQL Documentation (`https://www.postgresql.org/docs/`)
- **Anexo G:** W3C DID Core Specification (`https://www.w3.org/TR/did-core/`)
- **Anexo H:** ISO 11784/11785 Standard (`https://www.iso.org/standard/16416.html`)
- **Anexo I:** UELN Standard (`https://www.waho.org/`)
- **Anexo J:** JSON Schema Specification (`https://json-schema.org/`)
- **Anexo K:** OpenAPI 3.0 Specification (`https://www.openapis.org/`)
- **Anexo L:** Flyway Documentation (`https://flywaydb.org/documentation/`)

---

<div align="center">
<i>馬 — "Caballo" — El diccionario de datos como base de la identidad digital equina</i>
</div>

<div align="center">
<i>Documento perteneciente al EPIC 01 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>📊 Este documento contiene el diccionario de datos del motor UMA. Acceso obligatorio para desarrolladores, DBAs y arquitectos de datos.</i>
</div>