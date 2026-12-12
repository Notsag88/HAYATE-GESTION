# 07_Domain_Events_Contract — Contrato de Eventos de Dominio del EPIC 01: UMA (馬)

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Contrato de Eventos — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Domain Architects, Integration Specialists, SREs y auditores de trazabilidad  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Principios de Event-Driven Architecture](#2-principios-de-event-driven-architecture)
- [3. Catálogo de Eventos de Dominio](#3-catálogo-de-eventos-de-dominio)
- [4. CloudEvents Standard](#4-cloudevents-standard)
- [5. Event Schemas y Validación](#5-event-schemas-y-validación)
- [6. Productores y Consumidores](#6-productores-y-consumidores)
- [7. Garantías de Entrega](#7-garantías-de-entrega)
- [8. Ordenamiento e Idempotencia](#8-ordenamiento-e-idempotencia)
- [9. Integración con KIZUSHI (Audit Trail)](#9-integración-con-kizushi-audit-trail)
- [10. Event Versioning y Evolution](#10-event-versioning-y-evolution)
- [11. Dead Letter Queue y Error Handling](#11-dead-letter-queue-y-error-handling)
- [12. Event Replay y Time Travel](#12-event-replay-y-time-travel)
- [13. Testing de Eventos](#13-testing-de-eventos)
- [14. Monitoreo y Observabilidad](#14-monitoreo-y-observabilidad)
- [15. ADRs de Eventos](#15-adrs-de-eventos)
- [16. Referencias Cruzadas](#16-referencias-cruzadas)
- [17. Historial de Cambios](#17-historial-de-cambios)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **Domain Events Contract** define el **contrato completo de eventos de dominio** emitidos por el motor UMA (馬) en el ecosistema HAYATE. Establece los **schemas, productores, consumidores, garantías de entrega, ordenamiento y mecanismos de integración** con otros motores (VITA, RESCUE, KAIFUKU, MATCH, SHŪTEN, MEMORIA, KIZUSHI, HITO, NOTIFY, OMOTE).

### 1.2. Propósito

1. **Contrato formal** entre productores y consumidores de eventos
2. **Documentación viva** de todos los eventos de dominio del motor UMA
3. **Base para event sourcing** y reconstructión de estado
4. **Referencia para integration testing** y contract testing
5. **Especificación para event streaming** (Apache Kafka, RabbitMQ)
6. **Guía para desarrolladores** de integraciones con otros motores

### 1.3. Alcance

Este contrato cubre:

- ✅ **20 eventos de dominio** principales del motor UMA
- ✅ **CloudEvents standard** (CNCF) para interoperabilidad
- ✅ **Event schemas** con validación JSON Schema
- ✅ **Productores y consumidores** de cada evento
- ✅ **Garantías de entrega** (at-least-once, exactly-once)
- ✅ **Ordenamiento** y idempotencia
- ✅ **Integración con KIZUSHI** para audit trail con PQC + LTV
- ✅ **Event versioning** y evolution
- ✅ **Dead letter queue** y error handling
- ✅ **Event replay** y time travel
- ✅ **Testing** de eventos (unit, integration, contract)
- ✅ **Monitoreo** y observabilidad

### 1.4. No Alcance

- ❌ Eventos de otros motores (VITA, RESCUE, etc.) — tienen sus propios contratos
- ❌ Implementación de message brokers (ver `Integration_Guide.md`)
- ❌ Event sourcing pattern completo (ver `02_Equine_Lifecycle_State_Model.md`)

### 1.5. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `01_EPIC_Domain_Model.md` | **Emite**: eventos desde aggregate roots |
| `02_Equine_Lifecycle_State_Model.md` | **Dispara**: eventos en transiciones de estado |
| `03_Business_Rules_Catalog.md` | **Valida**: reglas antes de emitir eventos |
| `06_API_Contract_OpenAPI.md` | **Expone**: eventos via webhooks |
| `KIZUSHI_Engine_Architecture.md` | **Sella**: eventos con PQC + LTV |

---

## 2. Principios de Event-Driven Architecture

### 2.1. Los 10 Principios

| # | Principio | Descripción | Implementación |
|---|-----------|-------------|----------------|
| **EVT1** | **Domain-Driven** | Eventos representan cambios de negocio significativos | Ubiquitous language |
| **EVT2** | **Immutable** | Eventos son inmutables una vez emitidos | Append-only event store |
| **EVT3** | **Chronological** | Eventos tienen timestamp preciso | NTP sync, vector clocks |
| **EVT4** | **Idempotent** | Procesamiento repetido no causa efectos secundarios | Idempotency keys |
| **EVT5** | **Ordered** | Eventos del mismo aggregate están ordenados | Partition key = aggregate ID |
| **EVT6** | **Self-Contained** | Cada evento contiene toda la información necesaria | No joins requeridos |
| **EVT7** | **Standardized** | Formato CloudEvents para interoperabilidad | CNCF CloudEvents spec |
| **EVT8** | **Auditable** | Todos los eventos se sellan con PQC + LTV | KIZUSHI integration |
| **EVT9** | **Observable** | Eventos son monitoreados y trazables | OpenTelemetry traces |
| **EVT10** | **Evolvable** | Eventos pueden evolucionar sin breaking changes | Schema versioning |

### 2.2. Comparación: Eventos Tradicionales vs. HAYATE

| Aspecto | Tradicional | HAYATE |
|---------|-------------|--------|
| **Formato** | JSON custom | CloudEvents standard |
| **Inmutabilidad** | No garantizada | Append-only + WORM |
| **Auditoría** | Logs básicos | PQC signatures + LTV |
| **Ordenamiento** | No garantizado | Partition key + sequence |
| **Idempotencia** | Manual | Built-in idempotency keys |
| **Versioning** | Breaking changes frecuentes | Schema evolution backward-compatible |
| **Delivery** | At-most-once | At-least-once con deduplication |
| **Observability** | Logs dispersos | OpenTelemetry traces + metrics |

---

## 3. Catálogo de Eventos de Dominio

### 3.1. Tabla Maestra de Eventos

| # | Event ID | Nombre | Descripción | Aggregate | Estado Origen | Estado Destino |
|---|----------|--------|-------------|-----------|---------------|----------------|
| 1 | `EVT-UMA-001` | **EquinoRegistrado** | Nuevo equino registrado en el sistema | Equino | — | NN/Activo |
| 2 | `EVT-UMA-002` | **EstadoVitalCambiado** | Transición de estado vital | Equino | Cualquier | Cualquier |
| 3 | `EVT-UMA-003` | **IdentificadorVinculado** | Nuevo identificador vinculado | Equino | — | — |
| 4 | `EVT-UMA-004` | **IdentificadorDesvinculado** | Identificador removido | Equino | — | — |
| 5 | `EVT-UMA-005` | **IdentificadorVerificado** | Identificador verificado por organismo | Equino | — | — |
| 6 | `EVT-UMA-006` | **PropietarioAsignado** | Primer propietario asignado | Equino | — | — |
| 7 | `EVT-UMA-007` | **PropietarioTransferido** | Transferencia de propiedad | Equino | — | — |
| 8 | `EVT-UMA-008` | **GenealogiaRegistrada** | Genealogía registrada | Equino | — | — |
| 9 | `EVT-UMA-009` | **GenealogiaActualizada** | Genealogía modificada | Equino | — | — |
| 10 | `EVT-UMA-010` | **DocumentoAdjuntado** | Documento asociado al equino | Equino | — | — |
| 11 | `EVT-UMA-011` | **DocumentoEliminado** | Documento removido | Equino | — | — |
| 12 | `EVT-UMA-012` | **AtributoActualizado** | Atributo versionado modificado | Equino | — | — |
| 13 | `EVT-UMA-013` | **PasaporteVidaEmitido** | VC consolidado generado | Equino | — | — |
| 14 | `EVT-UMA-014` | **DuplicadoDetectado** | Posible duplicado identificado | Equino | — | — |
| 15 | `EVT-UMA-015` | **DuplicadoResuelto** | Duplicado resuelto (merge) | Equino | — | — |
| 16 | `EVT-UMA-016` | **NNRegularizado** | Equino NN identificado completamente | Equino | NN | Activo |
| 17 | `EVT-UMA-017` | **EquinoArchivado** | Equino archivado (soft delete) | Equino | Cualquier | — |
| 18 | `EVT-UMA-018` | **EquinoRestaurado** | Equino restaurado de archivo | Equino | — | Activo |
| 19 | `EVT-UMA-019` | **LegalHoldActivado** | Retención legal activada | Equino | — | — |
| 20 | `EVT-UMA-020` | **LegalHoldLiberado** | Retención legal removida | Equino | — | — |

### 3.2. Diagrama de Flujo de Eventos

```plantuml
@startuml Domain_Events_Flow
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Flujo de Eventos de Dominio — UMA (疾風)

actor "Rescatista" as Rescatista
actor "Veterinario" as Veterinario
actor "Propietario" as Propietario

participant "UMA API" as API
participant "Equino Aggregate" as Aggregate
participant "Event Store" as EventStore
participant "KIZUSHI" as KIZUSHI
participant "Message Broker" as Broker

Rescatista -> API : "1. POST /v1/equinos"
API -> Aggregate : "2. crearEquino(command)"
Aggregate -> Aggregate : "3. Validar reglas de negocio"
Aggregate -> EventStore : "4. Append: EquinoRegistrado"
EventStore -> KIZUSHI : "5. Sellar con PQC + LTV"
EventStore -> Broker : "6. Publish event"
Broker --> Veterinario : "7. Notify (VITA)"
Broker --> Propietario : "8. Notify (NOTIFY)"

Veterinario -> API : "9. PATCH /v1/equinos/{id}/estado-vital"
API -> Aggregate : "10. cambiarEstadoVital(command)"
Aggregate -> Aggregate : "11. Validar transición"
Aggregate -> EventStore : "12. Append: EstadoVitalCambiado"
EventStore -> KIZUSHI : "13. Sellar con PQC + LTV"
EventStore -> Broker : "14. Publish event"
Broker --> Rescatista : "15. Notify (RESCUE)"
Broker --> Propietario : "16. Notify (NOTIFY)"

note right of KIZUSHI
  **Audit Trail:**
  - Hash SHA-512
  - Firma PQC (Ed25519 + ML-DSA-65)
  - LTV Archive (RFC 3126)
  - WORM Storage
end note

note right of Broker
  **Message Broker:**
  - Apache Kafka
  - Partition by equino_id
  - At-least-once delivery
  - Idempotency keys
end note

@enduml
```

---

## 4. CloudEvents Standard

### 4.1. Especificación CloudEvents

**Referencia:** https://cloudevents.io/

**Formato base:**

```json
{
  "specversion": "1.0",
  "type": "com.hayate.uma.equino.registrado",
  "source": "/tenants/tenant-123/equinos/550e8400-e29b-41d4-a716-446655440000",
  "id": "event-abc123-def456",
  "time": "2026-12-10T14:30:00Z",
  "datacontenttype": "application/json",
  "tenantid": "tenant-123",
  "actorid": "user-456",
  "epic": "UMA",
  "data": {
    "equino_id": "550e8400-e29b-41d4-a716-446655440000",
    "did": "did:hayate:550e8400-e29b-41d4-a716-446655440000",
    "nombre": "Relámpago",
    "estado_vital": "Activo"
  }
}
```

### 4.2. Atributos Requeridos

| Atributo | Tipo | Descripción | Ejemplo |
|----------|------|-------------|---------|
| `specversion` | string | Versión de CloudEvents spec | `"1.0"` |
| `type` | string | Tipo de evento (reverse domain notation) | `"com.hayate.uma.equino.registrado"` |
| `source` | URI | Origen del evento | `"/tenants/tenant-123/equinos/550e8400"` |
| `id` | string | ID único del evento (UUID) | `"event-abc123-def456"` |
| `time` | timestamp | Timestamp del evento (ISO 8601) | `"2026-12-10T14:30:00Z"` |
| `datacontenttype` | string | Content type del data | `"application/json"` |

### 4.3. Atributos de Extensión (HAYATE)

| Atributo | Tipo | Descripción | Ejemplo |
|----------|------|-------------|---------|
| `tenantid` | string | ID del tenant | `"tenant-123"` |
| `actorid` | string | DID del actor que disparó el evento | `"did:hayate:user-456"` |
| `epic` | string | EPIC responsable | `"UMA"` |
| `motor` | string | Motor responsable | `"UMA"` |
| `aggregate_type` | string | Tipo de aggregate | `"Equino"` |
| `aggregate_id` | string | ID del aggregate | `"550e8400-e29b-41d4-a716-446655440000"` |
| `event_version` | string | Versión del schema del evento | `"1.0"` |
| `idempotency_key` | string | Key para idempotencia | `"idem-key-789"` |
| `correlation_id` | string | ID de correlación (trace) | `"trace-abc123"` |
| `causation_id` | string | ID del evento causante | `"event-xyz789"` |

---

## 5. Event Schemas y Validación

### 5.1. EVT-UMA-001: EquinoRegistrado

**Descripción:** Emitido cuando un nuevo equino se registra en el sistema.

**Schema:**

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "EquinoRegistrado",
  "type": "object",
  "required": ["equino_id", "did", "nombre", "sexo", "estado_vital", "tenant_id", "actor_id", "timestamp"],
  "properties": {
    "equino_id": {
      "type": "string",
      "format": "uuid",
      "description": "UUID del equino"
    },
    "did": {
      "type": "string",
      "pattern": "^did:hayate:[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$",
      "description": "DID W3C del equino"
    },
    "nombre": {
      "type": "string",
      "minLength": 1,
      "maxLength": 100,
      "description": "Nombre del equino"
    },
    "raza": {
      "type": "string",
      "maxLength": 100,
      "description": "Raza del equino (opcional)"
    },
    "sexo": {
      "type": "string",
      "enum": ["Macho", "Hembra", "Capon"],
      "description": "Sexo biológico"
    },
    "fecha_nacimiento": {
      "type": "string",
      "format": "date",
      "description": "Fecha de nacimiento (opcional)"
    },
    "capa": {
      "type": "string",
      "maxLength": 50,
      "description": "Color/pelaje (opcional)"
    },
    "estado_vital": {
      "type": "string",
      "enum": ["NN", "Activo"],
      "description": "Estado vital inicial"
    },
    "tenant_id": {
      "type": "string",
      "format": "uuid",
      "description": "ID del tenant/santuario"
    },
    "identificadores": {
      "type": "array",
      "items": {
        "$ref": "#/definitions/Identificador"
      },
      "description": "Identificadores iniciales (microchip, UELN)"
    },
    "actor_id": {
      "type": "string",
      "pattern": "^did:hayate:",
      "description": "DID del actor que registró"
    },
    "timestamp": {
      "type": "string",
      "format": "date-time",
      "description": "Timestamp del evento"
    }
  },
  "definitions": {
    "Identificador": {
      "type": "object",
      "required": ["tipo", "valor"],
      "properties": {
        "tipo": {
          "type": "string",
          "enum": ["DID", "Microchip", "UELN", "RegistroSENASA", "RegistroFEI", "RegistroStudBook", "NombreRegistrado", "Tattoo", "Otro"]
        },
        "valor": {
          "type": "string",
          "maxLength": 255
        },
        "verificado": {
          "type": "boolean",
          "default": false
        }
      }
    }
  }
}
```

**Ejemplo:**

```json
{
  "specversion": "1.0",
  "type": "com.hayate.uma.equino.registrado",
  "source": "/tenants/tenant-123/equinos/550e8400-e29b-41d4-a716-446655440000",
  "id": "event-abc123-def456",
  "time": "2026-12-10T14:30:00Z",
  "datacontenttype": "application/json",
  "tenantid": "tenant-123",
  "actorid": "did:hayate:user-456",
  "epic": "UMA",
  "motor": "UMA",
  "aggregate_type": "Equino",
  "aggregate_id": "550e8400-e29b-41d4-a716-446655440000",
  "event_version": "1.0",
  "idempotency_key": "idem-key-789",
  "correlation_id": "trace-abc123",
  "data": {
    "equino_id": "550e8400-e29b-41d4-a716-446655440000",
    "did": "did:hayate:550e8400-e29b-41d4-a716-446655440000",
    "nombre": "Relámpago",
    "raza": "Criollo",
    "sexo": "Macho",
    "fecha_nacimiento": "2020-05-15",
    "capa": "Tordillo",
    "estado_vital": "Activo",
    "tenant_id": "tenant-123",
    "identificadores": [
      {
        "tipo": "DID",
        "valor": "did:hayate:550e8400-e29b-41d4-a716-446655440000",
        "verificado": true
      },
      {
        "tipo": "Microchip",
        "valor": "032123456789012",
        "verificado": true
      },
      {
        "tipo": "UELN",
        "valor": "ARG001234567890",
        "verificado": true
      }
    ],
    "actor_id": "did:hayate:user-456",
    "timestamp": "2026-12-10T14:30:00Z"
  }
}
```

---

### 5.2. EVT-UMA-002: EstadoVitalCambiado

**Descripción:** Emitido cuando el estado vital del equino cambia (transición de máquina de estados).

**Schema:**

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "EstadoVitalCambiado",
  "type": "object",
  "required": ["equino_id", "estado_anterior", "estado_nuevo", "razon", "actor_id", "timestamp"],
  "properties": {
    "equino_id": {
      "type": "string",
      "format": "uuid"
    },
    "did": {
      "type": "string",
      "pattern": "^did:hayate:"
    },
    "estado_anterior": {
      "type": "string",
      "enum": ["NN", "Activo", "En_Rescate", "En_Rehabilitacion", "Adoptado", "Retirado", "Fallecido"]
    },
    "estado_nuevo": {
      "type": "string",
      "enum": ["NN", "Activo", "En_Rescate", "En_Rehabilitacion", "Adoptado", "Retirado", "Fallecido"]
    },
    "razon": {
      "type": "string",
      "minLength": 10,
      "maxLength": 1000,
      "description": "Justificación del cambio de estado"
    },
    "documento_soporte_id": {
      "type": "string",
      "format": "uuid",
      "description": "UUID de documento que soporta el cambio (opcional)"
    },
    "metadata": {
      "type": "object",
      "additionalProperties": true,
      "description": "Metadatos adicionales del cambio"
    },
    "actor_id": {
      "type": "string",
      "pattern": "^did:hayate:"
    },
    "timestamp": {
      "type": "string",
      "format": "date-time"
    }
  }
}
```

**Ejemplo:**

```json
{
  "specversion": "1.0",
  "type": "com.hayate.uma.estado-vital.cambiado",
  "source": "/tenants/tenant-123/equinos/550e8400-e29b-41d4-a716-446655440000",
  "id": "event-def456-ghi789",
  "time": "2026-12-15T10:00:00Z",
  "datacontenttype": "application/json",
  "tenantid": "tenant-123",
  "actorid": "did:hayate:veterinario-789",
  "epic": "UMA",
  "motor": "UMA",
  "aggregate_type": "Equino",
  "aggregate_id": "550e8400-e29b-41d4-a716-446655440000",
  "event_version": "1.0",
  "idempotency_key": "idem-key-790",
  "correlation_id": "trace-def456",
  "causation_id": "event-abc123-def456",
  "data": {
    "equino_id": "550e8400-e29b-41d4-a716-446655440000",
    "did": "did:hayate:550e8400-e29b-41d4-a716-446655440000",
    "estado_anterior": "Activo",
    "estado_nuevo": "En_Rescate",
    "razon": "Reporte de maltrato validado por HOUSHI. Equino encontrado en condiciones de desnutrición severa.",
    "documento_soporte_id": "doc-uuid-456",
    "metadata": {
      "reporte_id": "rep-789",
      "equipo_rescate": "rescate-team-alpha",
      "ubicacion_rescate": "Ruta 5, km 120 (generalizada)"
    },
    "actor_id": "did:hayate:veterinario-789",
    "timestamp": "2026-12-15T10:00:00Z"
  }
}
```

---

### 5.3. EVT-UMA-013: PasaporteVidaEmitido

**Descripción:** Emitido cuando se genera un Pasaporte de Vida (Verifiable Credential) para un equino.

**Schema:**

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "PasaporteVidaEmitido",
  "type": "object",
  "required": ["equino_id", "vc_id", "vc_type", "actor_id", "timestamp"],
  "properties": {
    "equino_id": {
      "type": "string",
      "format": "uuid"
    },
    "did": {
      "type": "string",
      "pattern": "^did:hayate:"
    },
    "vc_id": {
      "type": "string",
      "description": "ID del Verifiable Credential"
    },
    "vc_type": {
      "type": "string",
      "enum": ["PasaporteVida", "CertificadoNacimiento", "CertificadoDefuncion", "CertificadoAdopcion"],
      "description": "Tipo de VC emitido"
    },
    "vc_jwt": {
      "type": "string",
      "description": "VC en formato JWT (compact serialization)"
    },
    "vc_json": {
      "type": "object",
      "description": "VC en formato JSON-LD",
      "additionalProperties": true
    },
    "firma_pqc": {
      "type": "object",
      "required": ["clasica", "pqc", "timestamp"],
      "properties": {
        "clasica": {
          "type": "string",
          "description": "Firma Ed25519 (base64)"
        },
        "pqc": {
          "type": "string",
          "description": "Firma ML-DSA-65 (base64)"
        },
        "timestamp": {
          "type": "string",
          "format": "date-time",
          "description": "Timestamp RFC 3161"
        },
        "ltv_archive_ref": {
          "type": "string",
          "description": "Referencia al archivo LTV"
        }
      }
    },
    "fecha_emision": {
      "type": "string",
      "format": "date-time"
    },
    "fecha_expiracion": {
      "type": "string",
      "format": "date-time",
      "description": "Fecha de expiración (null = indefinido)"
    },
    "actor_id": {
      "type": "string",
      "pattern": "^did:hayate:"
    },
    "timestamp": {
      "type": "string",
      "format": "date-time"
    }
  }
}
```

**Ejemplo:**

```json
{
  "specversion": "1.0",
  "type": "com.hayate.uma.pasaporte-vida.emitido",
  "source": "/tenants/tenant-123/equinos/550e8400-e29b-41d4-a716-446655440000",
  "id": "event-ghi789-jkl012",
  "time": "2026-12-20T15:30:00Z",
  "datacontenttype": "application/json",
  "tenantid": "tenant-123",
  "actorid": "did:hayate:system-uma",
  "epic": "UMA",
  "motor": "UMA",
  "aggregate_type": "Equino",
  "aggregate_id": "550e8400-e29b-41d4-a716-446655440000",
  "event_version": "1.0",
  "idempotency_key": "idem-key-791",
  "correlation_id": "trace-ghi789",
  "data": {
    "equino_id": "550e8400-e29b-41d4-a716-446655440000",
    "did": "did:hayate:550e8400-e29b-41d4-a716-446655440000",
    "vc_id": "vc-uuid-123",
    "vc_type": "PasaporteVida",
    "vc_jwt": "eyJhbGciOiJFZERTQSIsInR5cCI6IkpXVCJ9...",
    "vc_json": {
      "@context": ["https://www.w3.org/2018/credentials/v1"],
      "type": ["VerifiableCredential", "PasaporteVida"],
      "issuer": "did:hayate:system-uma",
      "issuanceDate": "2026-12-20T15:30:00Z",
      "credentialSubject": {
        "id": "did:hayate:550e8400-e29b-41d4-a716-446655440000",
        "nombre": "Relámpago",
        "raza": "Criollo",
        "sexo": "Macho",
        "fechaNacimiento": "2020-05-15",
        "microchip": "032123456789012",
        "ueln": "ARG001234567890"
      }
    },
    "firma_pqc": {
      "clasica": "Ed25519_signature_base64...",
      "pqc": "ML-DSA-65_signature_base64...",
      "timestamp": "2026-12-20T15:30:00Z",
      "ltv_archive_ref": "ltv-archive-ref-123"
    },
    "fecha_emision": "2026-12-20T15:30:00Z",
    "fecha_expiracion": null,
    "actor_id": "did:hayate:system-uma",
    "timestamp": "2026-12-20T15:30:00Z"
  }
}
```

---

## 6. Productores y Consumidores

### 6.1. Matriz de Productores y Consumidores

| Evento | Productor | Consumidores |
|--------|-----------|--------------|
| **EquinoRegistrado** | UMA API | KIZUSHI, NOTIFY, OMOTE, VITA |
| **EstadoVitalCambiado** | UMA API | KIZUSHI, VITA, RESCUE, KAIFUKU, MATCH, SHŪTEN, MEMORIA, NOTIFY, OMOTE |
| **IdentificadorVinculado** | UMA API | KIZUSHI, TSUNAGU (SENASA/FEI sync) |
| **IdentificadorDesvinculado** | UMA API | KIZUSHI |
| **IdentificadorVerificado** | UMA API | KIZUSHI, NOTIFY |
| **PropietarioAsignado** | UMA API | KIZUSHI, NOTIFY, HITO |
| **PropietarioTransferido** | UMA API | KIZUSHI, NOTIFY, MATCH, OMOTE |
| **GenealogiaRegistrada** | UMA API | KIZUSHI, VAL (competencias) |
| **GenealogiaActualizada** | UMA API | KIZUSHI |
| **DocumentoAdjuntado** | UMA API | KIZUSHI, OMOTE (si público) |
| **DocumentoEliminado** | UMA API | KIZUSHI |
| **AtributoActualizado** | UMA API | KIZUSHI |
| **PasaporteVidaEmitido** | UMA API | KIZUSHI, OMOTE, TSUNAGU (Stud Books) |
| **DuplicadoDetectado** | UMA ML Service | KIZUSHI, NOTIFY (alerta a admin) |
| **DuplicadoResuelto** | UMA API | KIZUSHI, NOTIFY |
| **NNRegularizado** | UMA API | KIZUSHI, NOTIFY, SENASA (via TSUNAGU) |
| **EquinoArchivado** | UMA API | KIZUSHI |
| **EquinoRestaurado** | UMA API | KIZUSHI, NOTIFY |
| **LegalHoldActivado** | HOUSHI API | KIZUSHI, UMA (bloquear deletion) |
| **LegalHoldLiberado** | HOUSHI API | KIZUSHI, UMA (permitir deletion) |

### 6.2. Diagrama de Suscripciones

```plantuml
@startuml Event_Subscriptions
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Suscripciones de Eventos — UMA (疾風)

rectangle "📤 Productor: UMA API" as Producer

rectangle "📥 Consumidores" {
    rectangle "KIZUSHI\n(Audit Trail)" as KIZUSHI
    rectangle "NOTIFY\n(Notificaciones)" as NOTIFY
    rectangle "OMOTE\n(Portal Público)" as OMOTE
    rectangle "VITA\n(Veterinaria)" as VITA
    rectangle "RESCUE\n(Rescate)" as RESCUE
    rectangle "KAIFUKU\n(Rehabilitación)" as KAIFUKU
    rectangle "MATCH\n(Adopción)" as MATCH
    rectangle "SHŪTEN\n(Retiro)" as SHUTEN
    rectangle "MEMORIA\n(Fallecimiento)" as MEMORIA
    rectangle "HITO\n(Actores)" as HITO
    rectangle "TSUNAGU\n(Integraciones)" as TSUNAGU
    rectangle "VAL\n(Vida Activa)" as VAL
}

Producer --> KIZUSHI : "Todos los eventos"
Producer --> NOTIFY : "EquinoRegistrado, EstadoVitalCambiado, PropietarioTransferido, NNRegularizado"
Producer --> OMOTE : "EquinoRegistrado, EstadoVitalCambiado, PasaporteVidaEmitido"
Producer --> VITA : "EquinoRegistrado, EstadoVitalCambiado"
Producer --> RESCUE : "EstadoVitalCambiado (→ En_Rescate)"
Producer --> KAIFUKU : "EstadoVitalCambiado (→ En_Rehabilitacion)"
Producer --> MATCH : "EstadoVitalCambiado (→ Adoptado), PropietarioTransferido"
Producer --> SHUTEN : "EstadoVitalCambiado (→ Retirado)"
Producer --> MEMORIA : "EstadoVitalCambiado (→ Fallecido)"
Producer --> HITO : "PropietarioAsignado, PropietarioTransferido"
Producer --> TSUNAGU : "IdentificadorVinculado, PasaporteVidaEmitido"
Producer --> VAL : "GenealogiaRegistrada"

note right of KIZUSHI
  **Audit Trail:**
  Todos los eventos se sellan
  con PQC + LTV en WORM storage
end note

note right of NOTIFY
  **Notificaciones:**
  Envía notificaciones a
  propietarios y stakeholders
end note

@enduml
```

---

## 7. Garantías de Entrega

### 7.1. Niveles de Garantía

| Nivel | Descripción | Implementación | Uso en HAYATE |
|-------|-------------|----------------|---------------|
| **At-most-once** | Mensaje se entrega 0 o 1 vez | Fire-and-forget | No usado (riesgo de pérdida) |
| **At-least-once** | Mensaje se entrega 1 o más veces | Ack + retry | **Default** para todos los eventos |
| **Exactly-once** | Mensaje se entrega exactamente 1 vez | Idempotency keys + deduplication | Para eventos financieros y legales |

### 7.2. Implementación de At-Least-Once

```typescript
// event-publisher.ts
class EventPublisher {
  private kafka: Kafka;
  private producer: Producer;
  
  constructor() {
    this.kafka = new Kafka({
      clientId: 'hayate-uma',
      brokers: ['kafka-1:9092', 'kafka-2:9092', 'kafka-3:9092']
    });
    this.producer = this.kafka.producer();
  }
  
  public async publish(event: CloudEvent): Promise<void> {
    try {
      await this.producer.connect();
      
      const topic = this.getTopicForEvent(event.type);
      const partitionKey = event.aggregate_id; // Partition by aggregate
      
      await this.producer.send({
        topic,
        messages: [{
          key: partitionKey,
          value: JSON.stringify(event),
          headers: {
            'idempotency_key': event.idempotency_key,
            'correlation_id': event.correlation_id,
            'event_type': event.type,
            'aggregate_type': event.aggregate_type,
            'aggregate_id': event.aggregate_id
          }
        }]
      });
      
      // Log en KIZUSHI
      await kizushiService.logEvent({
        type: 'EventPublished',
        event: event,
        timestamp: new Date()
      });
      
    } catch (error) {
      // Retry logic with exponential backoff
      await this.retryWithBackoff(event, error);
    } finally {
      await this.producer.disconnect();
    }
  }
  
  private getTopicForEvent(eventType: string): string {
    const topicMap: Record<string, string> = {
      'com.hayate.uma.equino.registrado': 'uma.equinos',
      'com.hayate.uma.estado-vital.cambiado': 'uma.estados',
      'com.hayate.uma.identificador.vinculado': 'uma.identificadores',
      'com.hayate.uma.propietario.transferido': 'uma.propietarios',
      'com.hayate.uma.pasaporte-vida.emitido': 'uma.pasaportes'
    };
    
    return topicMap[eventType] || 'uma.events';
  }
  
  private async retryWithBackoff(event: CloudEvent, error: Error, maxRetries = 3): Promise<void> {
    for (let attempt = 1; attempt <= maxRetries; attempt++) {
      const delay = Math.pow(2, attempt) * 1000; // Exponential backoff
      await new Promise(resolve => setTimeout(resolve, delay));
      
      try {
        await this.publish(event);
        return; // Success
      } catch (retryError) {
        if (attempt === maxRetries) {
          // Send to dead letter queue
          await this.sendToDeadLetterQueue(event, retryError);
        }
      }
    }
  }
}
```

### 7.3. Exactly-Once con Idempotency Keys

```typescript
// idempotency-handler.ts
class IdempotencyHandler {
  private redis: Redis;
  
  constructor() {
    this.redis = new Redis(process.env.REDIS_URL);
  }
  
  public async isDuplicate(idempotencyKey: string): Promise<boolean> {
    const exists = await this.redis.exists(`idempotency:${idempotencyKey}`);
    return exists === 1;
  }
  
  public async markAsProcessed(idempotencyKey: string, ttl = 86400): Promise<void> {
    // TTL: 24 horas (window de deduplicación)
    await this.redis.set(`idempotency:${idempotencyKey}`, 'processed', 'EX', ttl);
  }
  
  public async processEvent(event: CloudEvent, handler: (event: CloudEvent) => Promise<void>): Promise<void> {
    // Check if already processed
    if (await this.isDuplicate(event.idempotency_key)) {
      console.log(`Event ${event.id} already processed (duplicate)`);
      return;
    }
    
    try {
      // Process event
      await handler(event);
      
      // Mark as processed
      await this.markAsProcessed(event.idempotency_key);
      
    } catch (error) {
      // Don't mark as processed if failed (allow retry)
      throw error;
    }
  }
}

// Usage
const idempotencyHandler = new IdempotencyHandler();

await idempotencyHandler.processEvent(event, async (event) => {
  // Process event here
  await updateDatabase(event);
  await sendNotification(event);
});
```

---

## 8. Ordenamiento e Idempotencia

### 8.1. Ordenamiento de Eventos

**Estrategia:** Partition key = `aggregate_id` (equino_id)

**Garantías:**

1. **Orden total dentro del mismo aggregate:** Eventos del mismo equino están ordenados por `timestamp` + `sequence_number`
2. **Orden parcial entre aggregates:** Eventos de diferentes equinos no tienen orden garantizado
3. **Vector clocks:** Para detectar causalidad entre eventos concurrentes

**Implementación:**

```typescript
// event-ordering.ts
interface OrderedEvent extends CloudEvent {
  sequence_number: number;
  vector_clock: Record<string, number>;
}

class EventOrdering {
  private sequenceCounter: Map<string, number> = new Map();
  
  public assignSequenceNumber(aggregateId: string): number {
    const current = this.sequenceCounter.get(aggregateId) || 0;
    const next = current + 1;
    this.sequenceCounter.set(aggregateId, next);
    return next;
  }
  
  public updateVectorClock(event: OrderedEvent): Record<string, number> {
    const aggregateId = event.aggregate_id;
    const currentClock = event.vector_clock || {};
    currentClock[aggregateId] = (currentClock[aggregateId] || 0) + 1;
    return currentClock;
  }
  
  public isCausallyRelated(event1: OrderedEvent, event2: OrderedEvent): boolean {
    // event1 happened before event2 if all components of event1's vector clock <= event2's
    const clock1 = event1.vector_clock;
    const clock2 = event2.vector_clock;
    
    const allKeys = new Set([...Object.keys(clock1), ...Object.keys(clock2)]);
    
    let allLessOrEqual = true;
    let atLeastOneLess = false;
    
    for (const key of allKeys) {
      const val1 = clock1[key] || 0;
      const val2 = clock2[key] || 0;
      
      if (val1 > val2) {
        allLessOrEqual = false;
        break;
      }
      if (val1 < val2) {
        atLeastOneLess = true;
      }
    }
    
    return allLessOrEqual && atLeastOneLess;
  }
}
```

### 8.2. Idempotencia

**Estrategia:** `idempotency_key` único por evento

**Reglas:**

1. **Generación:** El productor genera un UUID único para cada evento
2. **Validación:** El consumidor verifica si ya procesó ese `idempotency_key`
3. **Deduplicación:** Si ya fue procesado, el evento se ignora
4. **TTL:** Las keys de idempotencia expiran después de 24 horas

**Implementación:** Ver sección 7.3 (IdempotencyHandler)

---

## 9. Integración con KIZUSHI (Audit Trail)

### 9.1. Sellado de Eventos con PQC + LTV

**Flujo:**

```plantuml
@startuml KIZUSHI_Integration
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Integración con KIZUSHI — Sellado de Eventos (疾風)

participant "UMA API" as UMA
participant "Event Store" as EventStore
participant "KIZUSHI" as KIZUSHI
participant "WORM Storage" as WORM

UMA -> EventStore : "1. Append event"
EventStore -> EventStore : "2. Calculate SHA-512 hash"
EventStore -> KIZUSHI : "3. Request PQC signature"
KIZUSHI -> KIZUSHI : "4. Sign with Ed25519 + ML-DSA-65"
KIZUSHI -> KIZUSHI : "5. Create LTV Archive (RFC 3126)"
KIZUSHI -> WORM : "6. Store in WORM storage"
KIZUSHI --> EventStore : "7. Return signature + LTV ref"
EventStore -> EventStore : "8. Update event with signature"
EventStore --> UMA : "9. Confirm event stored"

note right of KIZUSHI
  **Sellado Criptográfico:**
  - Hash SHA-512 del evento
  - Firma híbrida PQC
  - LTV Archive para 20+ años
  - WORM storage inmutable
end note

@enduml
```

**Implementación:**

```typescript
// kizushi-integration.ts
class KizushiIntegration {
  public async sealEvent(event: CloudEvent): Promise<SealedEvent> {
    // 1. Calculate hash
    const eventJson = JSON.stringify(event);
    const hash = await calculateSHA512(eventJson);
    
    // 2. Sign with PQC (hybrid)
    const classicalSignature = await signWithEd25519(hash);
    const pqcSignature = await signWithMLDSA65(hash);
    
    // 3. Get timestamp from TSA
    const timestamp = await tsaClient.timestamp(hash);
    
    // 4. Create LTV Archive
    const ltvArchive = await ltvService.createArchive({
      documentHash: hash,
      signature: {
        classical: classicalSignature,
        pqc: pqcSignature,
        timestamp: timestamp
      }
    });
    
    // 5. Store in WORM
    await wormStorage.store(`events/${event.id}`, {
      event,
      hash,
      signatures: {
        classical: classicalSignature,
        pqc: pqcSignature
      },
      timestamp,
      ltvArchiveRef: ltvArchive.id
    });
    
    return {
      ...event,
      hash,
      signatures: {
        classical: classicalSignature,
        pqc: pqcSignature
      },
      timestamp,
      ltvArchiveRef: ltvArchive.id
    };
  }
  
  public async verifyEvent(sealedEvent: SealedEvent): Promise<boolean> {
    // 1. Verify hash
    const eventJson = JSON.stringify(sealedEvent);
    const hash = await calculateSHA512(eventJson);
    
    if (hash !== sealedEvent.hash) {
      return false;
    }
    
    // 2. Verify classical signature
    const classicalValid = await verifyWithEd25519(hash, sealedEvent.signatures.classical);
    
    // 3. Verify PQC signature
    const pqcValid = await verifyWithMLDSA65(hash, sealedEvent.signatures.pqc);
    
    // 4. Verify LTV Archive
    const ltvValid = await ltvService.verifyArchive(sealedEvent.ltvArchiveRef);
    
    return classicalValid && pqcValid && ltvValid;
  }
}
```

---

## 10. Event Versioning y Evolution

### 10.1. Estrategia de Versioning

**Schema Versioning:**

```json
{
  "specversion": "1.0",
  "type": "com.hayate.uma.equino.registrado",
  "event_version": "1.0",
  "data": { ... }
}
```

**Reglas:**

1. **Major version (1.0 → 2.0):** Breaking changes (remover campos, cambiar tipos)
2. **Minor version (1.0 → 1.1):** Non-breaking changes (agregar campos opcionales)
3. **Patch version (1.0.0 → 1.0.1):** Bug fixes en documentación

### 10.2. Schema Evolution

**Ejemplo: Agregar campo opcional**

```typescript
// v1.0
interface EquinoRegistradoV1 {
  equino_id: string;
  did: string;
  nombre: string;
  sexo: string;
  estado_vital: string;
}

// v1.1 (backward compatible)
interface EquinoRegistradoV1_1 extends EquinoRegistradoV1 {
  capa?: string; // Nuevo campo opcional
}

// v2.0 (breaking change)
interface EquinoRegistradoV2 {
  equino_id: string;
  did: string;
  nombre: string;
  sexo: 'Macho' | 'Hembra' | 'Capon'; // Tipo más estricto
  estado_vital: EstadoVital; // Enum en lugar de string
  capa?: string;
  tenant_id: string; // Campo requerido nuevo
}
```

### 10.3. Migration Strategy

**Para consumers:**

1. **Support multiple versions:** Consumers deben soportar v1.0 y v1.1 simultáneamente
2. **Deprecation notice:** Anunciar deprecación de v1.0 con 6 meses de anticipación
3. **Migration period:** Consumers migran a v1.1 durante el período de deprecación
4. **Removal:** v1.0 se remove después del período de deprecación

---

## 11. Dead Letter Queue y Error Handling

### 11.1. Dead Letter Queue (DLQ)

**Propósito:** Almacenar eventos que no pudieron procesarse después de múltiples reintentos.

**Implementación:**

```typescript
// dead-letter-queue.ts
class DeadLetterQueue {
  private kafka: Kafka;
  private producer: Producer;
  
  constructor() {
    this.kafka = new Kafka({
      clientId: 'hayate-uma-dlq',
      brokers: ['kafka-1:9092', 'kafka-2:9092', 'kafka-3:9092']
    });
    this.producer = this.kafka.producer();
  }
  
  public async sendToDLQ(event: CloudEvent, error: Error, retryCount: number): Promise<void> {
    await this.producer.connect();
    
    await this.producer.send({
      topic: 'uma.dlq',
      messages: [{
        key: event.id,
        value: JSON.stringify({
          original_event: event,
          error: {
            message: error.message,
            stack: error.stack,
            timestamp: new Date().toISOString()
          },
          retry_count: retryCount,
          dlq_timestamp: new Date().toISOString()
        }),
        headers: {
          'original_event_type': event.type,
          'original_event_id': event.id,
          'error_type': error.name
        }
      }]
    });
    
    await this.producer.disconnect();
    
    // Alertar al equipo
    await alertService.sendAlert({
      severity: 'high',
      message: `Event ${event.id} sent to DLQ after ${retryCount} retries`,
      metadata: {
        event_id: event.id,
        event_type: event.type,
        error: error.message
      }
    });
  }
}
```

### 11.2. Error Handling Strategy

| Error Type | Acción | Reintentos | DLQ |
|------------|--------|------------|-----|
| **Validation Error** | Rechazar evento | 0 | ✅ Sí |
| **Schema Mismatch** | Rechazar evento | 0 | ✅ Sí |
| **Database Error** | Reintentar | 3 | ✅ Sí (después de 3) |
| **Network Error** | Reintentar | 5 | ✅ Sí (después de 5) |
| **Timeout** | Reintentar | 3 | ✅ Sí (después de 3) |
| **Duplicate Event** | Ignorar (idempotencia) | 0 | ❌ No |

---

## 12. Event Replay y Time Travel

### 12.1. Event Replay

**Propósito:** Reconstruir estado del aggregate desde eventos históricos.

**Casos de uso:**

1. **Debugging:** Reproducir bug en ambiente de staging
2. **Migration:** Migrar a nuevo schema de aggregate
3. **Analytics:** Calcular métricas históricas
4. **Disaster Recovery:** Reconstruir estado después de fallo

**Implementación:**

```typescript
// event-replay.ts
class EventReplay {
  private eventStore: EventStore;
  
  public async replayAggregate(aggregateId: string, fromSequence = 0): Promise<AggregateState> {
    const events = await this.eventStore.getEventsByAggregate(aggregateId, fromSequence);
    
    let state: AggregateState = {
      aggregate_id: aggregateId,
      version: 0,
      data: {}
    };
    
    for (const event of events) {
      state = this.applyEvent(state, event);
    }
    
    return state;
  }
  
  private applyEvent(state: AggregateState, event: CloudEvent): AggregateState {
    switch (event.type) {
      case 'com.hayate.uma.equino.registrado':
        return {
          ...state,
          version: state.version + 1,
          data: {
            ...state.data,
            equino: event.data
          }
        };
      
      case 'com.hayate.uma.estado-vital.cambiado':
        return {
          ...state,
          version: state.version + 1,
          data: {
            ...state.data,
            estado_vital: event.data.estado_nuevo,
            historial_estados: [
              ...(state.data.historial_estados || []),
              {
                estado: event.data.estado_nuevo,
                fecha: event.data.timestamp,
                razon: event.data.razon
              }
            ]
          }
        };
      
      // ... otros casos
      
      default:
        console.warn(`Unknown event type: ${event.type}`);
        return state;
    }
  }
}
```

### 12.2. Time Travel

**Propósito:** Consultar estado del aggregate en un punto específico del tiempo.

**Implementación:**

```typescript
// time-travel.ts
class TimeTravel {
  private eventReplay: EventReplay;
  
  public async getStateAtTime(aggregateId: string, timestamp: Date): Promise<AggregateState> {
    // Get all events up to timestamp
    const events = await this.eventReplay.getEventsByAggregateAndTime(aggregateId, timestamp);
    
    // Replay events to reconstruct state
    let state: AggregateState = {
      aggregate_id: aggregateId,
      version: 0,
      data: {},
      as_of: timestamp
    };
    
    for (const event of events) {
      state = this.eventReplay.applyEvent(state, event);
    }
    
    return state;
  }
}

// Usage
const timeTravel = new TimeTravel();
const state = await timeTravel.getStateAtTime(
  '550e8400-e29b-41d4-a716-446655440000',
  new Date('2026-12-15T00:00:00Z')
);
console.log(state.data.estado_vital); // Estado en esa fecha
```

---

## 13. Testing de Eventos

### 13.1. Unit Testing de Eventos

```typescript
// equino-registrado.spec.ts
import { EquinoRegistrado } from './equino-registrado.event';

describe('EquinoRegistrado', () => {
  it('should create valid event', () => {
    const event = new EquinoRegistrado({
      equino_id: '550e8400-e29b-41d4-a716-446655440000',
      did: 'did:hayate:550e8400-e29b-41d4-a716-446655440000',
      nombre: 'Relámpago',
      sexo: 'Macho',
      estado_vital: 'Activo',
      tenant_id: 'tenant-123',
      actor_id: 'did:hayate:user-456',
      timestamp: new Date()
    });
    
    expect(event.validate()).toBe(true);
    expect(event.type).toBe('com.hayate.uma.equino.registrado');
  });
  
  it('should reject invalid DID', () => {
    const event = new EquinoRegistrado({
      equino_id: '550e8400-e29b-41d4-a716-446655440000',
      did: 'invalid-did',
      nombre: 'Relámpago',
      sexo: 'Macho',
      estado_vital: 'Activo',
      tenant_id: 'tenant-123',
      actor_id: 'did:hayate:user-456',
      timestamp: new Date()
    });
    
    expect(event.validate()).toBe(false);
  });
});
```

### 13.2. Integration Testing con Kafka

```typescript
// kafka-integration.spec.ts
import { Kafka } from 'kafkajs';
import { EventPublisher } from './event-publisher';
import { EventConsumer } from './event-consumer';

describe('Kafka Integration', () => {
  let kafka: Kafka;
  let publisher: EventPublisher;
  let consumer: EventConsumer;
  
  beforeAll(async () => {
    kafka = new Kafka({
      clientId: 'test',
      brokers: ['localhost:9092']
    });
    
    publisher = new EventPublisher(kafka);
    consumer = new EventConsumer(kafka);
    
    await consumer.connect();
  });
  
  afterAll(async () => {
    await consumer.disconnect();
  });
  
  it('should publish and consume event', async () => {
    const event = {
      specversion: '1.0',
      type: 'com.hayate.uma.equino.registrado',
      source: '/test',
      id: 'test-event-123',
      time: new Date().toISOString(),
      data: {
        equino_id: '550e8400-e29b-41d4-a716-446655440000',
        did: 'did:hayate:550e8400-e29b-41d4-a716-446655440000',
        nombre: 'Test Horse',
        sexo: 'Macho',
        estado_vital: 'Activo'
      }
    };
    
    const consumedEvents: CloudEvent[] = [];
    
    consumer.subscribe('uma.equinos', async (event) => {
      consumedEvents.push(event);
    });
    
    await publisher.publish(event);
    
    // Wait for event to be consumed
    await new Promise(resolve => setTimeout(resolve, 1000));
    
    expect(consumedEvents).toHaveLength(1);
    expect(consumedEvents[0].data.equino_id).toBe('550e8400-e29b-41d4-a716-446655440000');
  });
});
```

### 13.3. Contract Testing con Pact

```typescript
// uma-provider.spec.ts
import { PactV3 } from '@pact-foundation/pact';

const provider = new PactV3({
  consumer: 'VITA',
  provider: 'UMA'
});

describe('UMA Event Provider', () => {
  it('should emit EquinoRegistrado event', async () => {
    await provider.addInteraction({
      state: 'equino is registered',
      uponReceiving: 'a request to register an equino',
      withRequest: {
        method: 'POST',
        path: '/v1/equinos',
        body: {
          nombre: 'Relámpago',
          sexo: 'Macho'
        }
      },
      willRespondWith: {
        status: 201,
        body: {
          id: Matchers.string('550e8400-e29b-41d4-a716-446655440000'),
          did: Matchers.string('did:hayate:550e8400-e29b-41d4-a716-446655440000')
        }
      }
    });
    
    await provider.executeTest(async (mockserver) => {
      const response = await fetch(`${mockserver.url}/v1/equinos`, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ nombre: 'Relámpago', sexo: 'Macho' })
      });
      
      expect(response.status).toBe(201);
    });
  });
});
```

---

## 14. Monitoreo y Observabilidad

### 14.1. Métricas de Eventos

| Métrica | Descripción | Target | Alerta |
|---------|-------------|--------|--------|
| **Event publish rate** | Eventos publicados por segundo | > 100/s | < 10/s |
| **Event consume rate** | Eventos consumidos por segundo | > 100/s | < 10/s |
| **Event latency p95** | Latencia de publish a consume | < 500ms | > 1s |
| **Event latency p99** | Latencia de publish a consume | < 1s | > 2s |
| **DLQ rate** | Eventos en dead letter queue | 0 | > 5/hora |
| **Duplicate rate** | Eventos duplicados detectados | < 1% | > 5% |
| **Schema validation errors** | Eventos con schema inválido | 0 | > 10/hora |
| **Idempotency hits** | Eventos duplicados ignorados | Variable | — |

### 14.2. Dashboard de Eventos

```typescript
// events-dashboard.ts
interface EventsDashboard {
  publishMetrics: {
    totalPublished24h: number;
    averageLatency: number; // ms
    p95Latency: number;
    p99Latency: number;
    errorRate: number; // percentage
  };
  consumeMetrics: {
    totalConsumed24h: number;
    averageLatency: number;
    p95Latency: number;
    p99Latency: number;
    errorRate: number;
  };
  dlqMetrics: {
    totalInDLQ: number;
    addedLast24h: number;
    processedFromDLQ: number;
  };
  topEvents: Array<{
    eventType: string;
    count24h: number;
    averageLatency: number;
  }>;
  alerts: Array<{
    type: string;
    severity: 'low' | 'medium' | 'high' | 'critical';
    message: string;
    timestamp: Date;
  }>;
  lastUpdated: Date;
}
```

### 14.3. Alerting

**Reglas de alerta:**

```yaml
# alerting-rules.yaml
groups:
  - name: uma-events
    rules:
      - alert: HighDLQRate
        expr: rate(uma_events_dlq_total[1h]) > 5
        for: 5m
        labels:
          severity: high
        annotations:
          summary: "High rate of events in DLQ"
          description: "{{ $value }} events/second in DLQ for last hour"
      
      - alert: HighEventLatency
        expr: histogram_quantile(0.95, rate(uma_event_latency_bucket[5m])) > 1
        for: 10m
        labels:
          severity: medium
        annotations:
          summary: "High event latency p95"
          description: "p95 latency is {{ $value }}s"
      
      - alert: SchemaValidationErrors
        expr: rate(uma_schema_validation_errors_total[1h]) > 10
        for: 5m
        labels:
          severity: high
        annotations:
          summary: "High rate of schema validation errors"
          description: "{{ $value }} errors/second"
```

---

## 15. ADRs de Eventos

### 15.1. ADR-EVT-001: CloudEvents Standard para Interoperabilidad

- **Estado**: Aceptado
- **Contexto:** Necesidad de interoperabilidad entre motores y sistemas externos.
- **Decisión:** Adoptar CloudEvents (CNCF) como estándar para todos los eventos de dominio.
- **Consecuencias:**
  - ✅ Interoperabilidad con sistemas externos
  - ✅ Tooling maduro (SDKs, validators)
  - ✅ Consistencia en formato de eventos
  - ⚠️ Overhead de metadata en cada evento
  - ⚠️ Requiere adaptación de sistemas legacy
  - ⚠️ Curva de aprendizaje para equipo

### 15.2. ADR-EVT-002: At-Least-Once Delivery con Idempotencia

- **Estado**: Aceptado
- **Contexto:** Exactly-once es difícil de garantizar en sistemas distribuidos; at-most-once risk de pérdida de eventos.
- **Decisión:** Implementar at-least-once delivery con idempotency keys para deduplicación.
- **Consecuencias:**
  - ✅ Garantía de no pérdida de eventos
  - ✅ Deduplicación con idempotency keys
  - ✅ Simplicidad de implementación
  - ⚠️ Posible procesamiento duplicado (mitigado con idempotencia)
  - ⚠️ Overhead de storage para idempotency keys
  - ⚠️ Requiere consumers idempotentes

### 15.3. ADR-EVT-003: Partition Key = Aggregate ID para Ordenamiento

- **Estado**: Aceptado
- **Contexto:** Eventos del mismo aggregate deben estar ordenados para reconstructión de estado.
- **Decisión:** Usar `aggregate_id` (equino_id) como partition key en Kafka.
- **Consecuencias:**
  - ✅ Orden total dentro del mismo aggregate
  - ✅ Parallel processing entre aggregates
  - ✅ Event sourcing eficiente
  - ⚠️ Hot partition si un aggregate tiene muchos eventos
  - ⚠️ Requiere balancing de partitions
  - ⚠️ No orden entre diferentes aggregates

### 15.4. ADR-EVT-004: KIZUSHI Integration para Audit Trail con PQC

- **Estado**: Aceptado
- **Contexto:** Eventos críticos requieren audit trail inmutable con validez legal 20+ años.
- **Decisión:** Integrar con KIZUSHI para sellar todos los eventos con PQC + LTV en WORM storage.
- **Consecuencias:**
  - ✅ Audit trail inmutable y verificable
  - ✅ Validez legal 20+ años
  - ✅ Compliance con regulaciones
  - ⚠️ Overhead de firma PQC en cada evento
  - ⚠️ Costo de WORM storage
  - ⚠️ Latencia adicional de sellado

### 15.5. ADR-EVT-005: Schema Versioning con Backward Compatibility

- **Estado**: Aceptado
- **Contexto:** Los schemas de eventos evolucionan; breaking changes deben manejarse cuidadosamente.
- **Decisión:** Implementar schema versioning con backward compatibility (agregar campos opcionales, no remover).
- **Consecuencias:**
  - ✅ Evolution sin breaking changes
  - ✅ Consumers pueden soportar múltiples versiones
  - ✅ Migration gradual
  - ⚠️ Acumulación de campos deprecated
  - ⚠️ Complejidad de validación de múltiples versiones
  - ⚠️ Requiere documentación clara de cambios

### 15.6. ADR-EVT-006: Dead Letter Queue para Eventos Problemáticos

- **Estado**: Aceptado
- **Contexto:** Algunos eventos no pueden procesarse (validation errors, schema mismatches) y no deben bloquear el sistema.
- **Decisión:** Implementar DLQ para almacenar eventos problemáticos con alerting y retry manual.
- **Consecuencias:**
  - ✅ Sistema no se bloquea por eventos problemáticos
  - ✅ Visibilidad de errores
  - ✅ Retry manual o automático
  - ⚠️ Overhead de storage para DLQ
  - ⚠️ Requiere monitoreo y alerting
  - ⚠️ Necesita proceso de resolución de DLQ

### 15.7. ADR-EVT-007: Event Replay para Debugging y Migration

- **Estado**: Aceptado
- **Contexto:** Necesidad de reconstruir estado de aggregates desde eventos históricos para debugging y migration.
- **Decisión:** Implementar event replay con time travel para consultar estado en cualquier punto del tiempo.
- **Consecuencias:**
  - ✅ Debugging de bugs complejos
  - ✅ Migration a nuevos schemas
  - ✅ Disaster recovery
  - ⚠️ Requiere storage de todos los eventos históricos
  - ⚠️ Performance de replay para aggregates con muchos eventos
  - ⚠️ Complejidad de implementación de time travel

---

## 16. Referencias Cruzadas

### 16.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `00_README.md` | Índice del EPIC |
| `01_EPIC_Domain_Model.md` | Aggregate roots que emiten eventos |
| `02_Equine_Lifecycle_State_Model.md` | Transiciones de estado que disparan eventos |
| `03_Business_Rules_Catalog.md` | Reglas que validan antes de emitir eventos |
| `06_API_Contract_OpenAPI.md` | Endpoints que publican eventos |
| `13_Test_Strategy_and_Acceptance.md` | Testing de eventos |

### 16.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `KIZUSHI_Engine_Architecture.md` | Sellado de eventos con PQC + LTV |
| `09_Cryptographic_Standards.md` | Firmas PQC para eventos |
| `11_Privacy_Framework.md` | Privacidad en eventos (PII masking) |
| `05_Cross_EPIC_Dependency_Map.md` | Dependencias entre motores via eventos |

### 16.3. Estándares Externos

| Estándar | Organización | URL | Aplicación |
|----------|--------------|-----|------------|
| **CloudEvents** | CNCF | https://cloudevents.io/ | Formato de eventos |
| **Apache Kafka** | Apache | https://kafka.apache.org/ | Message broker |
| **Event Sourcing** | Martin Fowler | https://martinfowler.com/eaaDev/EventSourcing.html | Pattern |
| **CQRS** | Microsoft | https://docs.microsoft.com/ | Command Query Responsibility Segregation |
| **JSON Schema** | IETF | https://json-schema.org/ | Validación de schemas |
| **OpenTelemetry** | CNCF | https://opentelemetry.io/ | Observability de eventos |

### 16.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **Message Broker** | Apache Kafka, RabbitMQ | Event streaming |
| **Event Store** | EventStoreDB, Kafka Streams | Event sourcing |
| **Schema Registry** | Confluent Schema Registry | Schema versioning |
| **DLQ** | Kafka DLQ, RabbitMQ DLX | Dead letter queue |
| **Monitoring** | Prometheus, Grafana | Event metrics |
| **Tracing** | Jaeger, Zipkin | Event tracing |
| **Testing** | Pact, Testcontainers | Contract testing |
| **Validation** | AJV, JSON Schema Validator | Schema validation |

---

## 17. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-10 | Gastón Ruiz | Creación inicial del Domain Events Contract con 20 eventos, CloudEvents standard, schemas, productores/consumidores, garantías de entrega, ordenamiento, integración KIZUSHI, versioning, DLQ, event replay, testing, monitoreo y 7 ADRs |

---

## 📎 Anexos

- **Anexo A:** CloudEvents Specification (`https://cloudevents.io/`)
- **Anexo B:** Apache Kafka Documentation (`https://kafka.apache.org/documentation/`)
- **Anexo C:** Event Sourcing Pattern (`https://martinfowler.com/eaaDev/EventSourcing.html`)
- **Anexo D:** JSON Schema Specification (`https://json-schema.org/`)
- **Anexo E:** OpenTelemetry Specification (`https://opentelemetry.io/docs/`)
- **Anexo F:** Pact Contract Testing (`https://docs.pact.io/`)
- **Anexo G:** Confluent Schema Registry (`https://docs.confluent.io/platform/current/schema-registry/index.html`)
- **Anexo H:** Event Catalog Template (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/event-catalog.json`)
- **Anexo I:** DLQ Processing Runbook (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/dlq-runbook.md`)
- **Anexo J:** Event Replay Guide (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/event-replay-guide.md`)

---

<div align="center">
<i>馬 — "Caballo" — Eventos de dominio como sistema nervioso del ecosistema HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al EPIC 01 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>📡 Este documento contiene el contrato de eventos de dominio del motor UMA. Acceso obligatorio para desarrolladores de integración, SREs y arquitectos.</i>
</div>