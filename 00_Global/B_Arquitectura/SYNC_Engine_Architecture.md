# SYNC Engine Architecture — Motor de Sincronización (DEPRECATED)

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **Categoría:** B_Arquitectura  
> **Motor:** SYNC — Sincronización (DEPRECADO)  
> **EPIC:** 00_Global (Motor Transversal — Legacy)  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0 (Deprecación)  
> **Fecha:** 2026-12-10  
> **Estado:** ⚠️ DEPRECADO — Reemplazado por KIDŌ (稼働)  
> **Clasificación:** Documento Arquitectónico de Motor — Registro Histórico  
> **Auditoría:** Documento de referencia para migración y trazabilidad histórica  

---

## 📋 Tabla de Contenidos

- [1. Propósito del Motor (Histórico)](#1-propósito-del-motor-histórico)
- [2. Estado de Deprecación y Migración](#2-estado-de-deprecación-y-migración)
- [3. Modelo de Dominio Legacy](#3-modelo-de-dominio-legacy)
- [4. APIs Legacy y Equivalencias](#4-apis-legacy-y-equivalencias)
- [5. Máquina de Estados de Migración](#5-máquina-de-estados-de-migración)
- [6. Integración con KIDŌ](#6-integración-con-kidō)
- [7. Consideraciones de Migración](#7-consideraciones-de-migración)
- [8. ADRs del Motor (Históricos)](#8-adrs-del-motor-históricos)
- [9. Referencias Cruzadas](#9-referencias-cruzadas)

---

## 1. Propósito del Motor (Histórico)

### 1.1. ¿Qué fue el Motor SYNC?

**SYNC** fue el motor original de **Sincronización y Conectividad** de HAYATE, diseñado en las primeras fases del proyecto para gestionar la sincronización de datos entre dispositivos móviles y el servidor central. Su propósito inicial era garantizar que los rescatistas y veterinarios en campo pudieran trabajar con datos actualizados y que sus cambios se propagaran correctamente al sistema central.

### 1.2. Responsabilidades Originales

| Responsabilidad | Descripción | Estado Actual |
|-----------------|-------------|---------------|
| **Sincronización Bidireccional** | Envío y recepción de cambios entre cliente y servidor | ✅ Migrado a KIDŌ |
| **Resolución de Conflictos** | Manejo de conflictos cuando múltiples dispositivos modifican los mismos datos | ✅ Migrado a KIDŌ (CRDTs) |
| **Cola de Sincronización** | Almacenamiento temporal de cambios pendientes | ✅ Migrado a KIDŌ |
| **Detección de Conectividad** | Monitoreo del estado de conexión del dispositivo | ✅ Migrado a KIDŌ |
| **Sincronización de Multimedia** | Subida de fotos/videos capturados offline | ✅ Migrado a KIDŌ |
| **Optimización de Ancho de Banda** | Compresión y delta sync para reducir tráfico | ✅ Migrado a KIDŌ |

### 1.3. Razones de la Deprecación

El motor SYNC fue deprecado en favor de **KIDŌ (稼働)** por las siguientes razones:

1. **Alcance Insuficiente**: SYNC solo gestionaba sincronización básica, pero no abordaba offline-first completo, resiliencia, edge computing ni modo emergencia.
2. **Falta de CRDTs**: La resolución de conflictos de SYNC era manual y propensa a errores; KIDŌ implementa CRDTs (Yjs, Automerge) para convergencia automática.
3. **Sin Edge AI**: SYNC no soportaba inferencia de modelos ML en dispositivo; KIDŌ integra TensorFlow Lite para detección de lesiones offline.
4. **Seguridad Limitada**: SYNC usaba cifrado básico; KIDŌ implementa SQLCipher + TEE/Secure Enclave + PQC.
5. **Resiliencia Incompleta**: SYNC no tenía failover multi-región, chaos engineering ni modo emergencia; KIDŌ los incluye nativamente.
6. **Naming Inconsistente**: "SYNC" no seguía la convención de nombres japoneses de los otros motores; "KIDŌ" (稼働 — "Operación/Funcionamiento") mantiene la coherencia cultural del proyecto.

---

## 2. Estado de Deprecación y Migración

### 2.1. Timeline de Deprecación

| Fecha | Evento |
|-------|--------|
| **2026-12-09** | Creación de KIDŌ como reemplazo oficial de SYNC |
| **2026-12-10** | SYNC marcado como DEPRECATED en documentación |
| **2027-01-15** | Fin de soporte para nuevas integraciones con SYNC |
| **2027-03-01** | Migración obligatoria de todos los clientes a KIDŌ |
| **2027-06-01** | SYNC retirado completamente del código base |

### 2.2. Estado Actual de los Componentes

| Componente SYNC | Estado | Equivalente en KIDŌ |
|-----------------|--------|---------------------|
| `SyncService` | ⚠️ Deprecated | `KIDOService` (offline-first + CRDTs) |
| `ConflictResolver` | ❌ Eliminado | `CRDTEngine` (Yjs/Automerge) |
| `SyncQueue` | ⚠️ Deprecated | `SyncQueue` (con backoff exponencial + DLQ) |
| `ConnectivityMonitor` | ⚠️ Deprecated | `ConnectivityState` (con feedback visual) |
| `MultimediaUploader` | ⚠️ Deprecated | `MultimediaCapture` (con compresión inteligente) |
| `BandwidthOptimizer` | ❌ Eliminado | `DeltaSync` (con Protobuf + vector clocks) |
| `LocalDatabase` | ⚠️ Deprecated | `SQLCipherStorage` (con TEE + AES-256-GCM) |

### 2.3. Guía de Migración Rápida

```typescript
// ANTES (SYNC)
import { SyncService } from '@hayate/sync';

const sync = new SyncService({
  endpoint: 'https://api.hayate.io/sync',
  auth: token
});

await sync.push(changes);
await sync.pull();

// DESPUÉS (KIDŌ)
import { KIDOService } from '@hayate/kido';

const kido = new KIDOService({
  endpoint: 'https://api.hayate.io/kido',
  auth: token,
  encryption: {
    type: 'SQLCipher',
    keyLocation: 'SecureEnclave'
  },
  crdt: {
    type: 'Yjs',
    conflictResolution: 'automatic'
  }
});

await kido.sync(); // Incluye push + pull + CRDT merge
```

---

## 3. Modelo de Dominio Legacy

### 3.1. Entidades Originales de SYNC

```plantuml
@startuml SYNC_Legacy_Domain_Model
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Modelo de Dominio Legacy — Motor SYNC (Deprecado)

entity "SyncRecord" as Record {
    * id: UUID
    --
    table_name: string
    record_id: UUID
    operation: enum(Create, Update, Delete)
    payload: JSONB
    timestamp: datetime
    device_id: UUID
    synced: boolean
    sync_timestamp: datetime
    conflict: boolean
    resolved: boolean
}

entity "SyncSession" as Session {
    * id: UUID
    --
    device_id: UUID
    start_time: datetime
    end_time: datetime
    records_pushed: integer
    records_pulled: integer
    conflicts_detected: integer
    conflicts_resolved: integer
    status: enum(Active, Completed, Failed)
    error_message: text
}

entity "Device" as Device {
    * id: UUID
    --
    name: string
    platform: enum(iOS, Android, Web)
    last_sync: datetime
    connectivity_status: enum(Online, Offline, Unstable)
    pending_changes: integer
}

entity "Conflict" as Conflict {
    * id: UUID
    --
    record_id: UUID
    device_a_id: UUID
    device_b_id: UUID
    version_a: JSONB
    version_b: JSONB
    resolution_strategy: enum(LastWriteWins, Manual, Merge)
    resolved_version: JSONB
    resolved_by: UUID
    resolution_timestamp: datetime
}

' Relaciones (LEGACY)
Device ||--o{ SyncRecord : "genera"
Device ||--o{ SyncSession : "inicia"
SyncRecord ||--o{ Conflict : "puede generar"

note right of SyncRecord
  ⚠️ DEPRECATED
  Usar KIDŌ.CRDTDocument
end note

note right of Conflict
  ❌ ELIMINADO
  KIDŌ usa CRDTs automáticos
end note

@enduml
```

### 3.2. Mapeo de Entidades SYNC → KIDŌ

| Entidad SYNC | Entidad KIDŌ | Notas de Migración |
|--------------|--------------|---------------------|
| `SyncRecord` | `ColaSincronizacion` + `CRDTDocument` | Los records ahora son CRDTs con vector clocks |
| `SyncSession` | Eliminada | KIDŌ hace sync continuo, no por sesiones |
| `Device` | `Dispositivo` | Ampliado con TEE, Edge AI, backups |
| `Conflict` | Eliminada | CRDTs resuelven conflictos automáticamente |

---

## 4. APIs Legacy y Equivalencias

### 4.1. Endpoints de SYNC (Deprecados)

```yaml
# ⚠️ DEPRECATED — Usar KIDŌ API v2

openapi: 3.0.3
info:
  title: SYNC Engine API (DEPRECATED)
  description: Motor de Sincronización — Reemplazado por KIDŌ
  version: 1.0.0 (Legacy)

paths:
  /api/v1/sync/push:
    post:
      summary: ⚠️ DEPRECATED — Usar KIDŌ /api/v2/sincronizacion/delta
      operationId: pushChanges
      tags: [Sync]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/PushDTO'
      responses:
        '200':
          description: Cambios sincronizados (legacy)

  /api/v1/sync/pull:
    get:
      summary: ⚠️ DEPRECATED — Usar KIDŌ /api/v2/sincronizacion/delta
      operationId: pullChanges
      tags: [Sync]
      responses:
        '200':
          description: Cambios del servidor (legacy)

  /api/v1/sync/conflicts:
    get:
      summary: ⚠️ DEPRECATED — KIDŌ resuelve conflictos automáticamente con CRDTs
      operationId: listConflicts
      tags: [Conflictos]
      responses:
        '200':
          description: Lista de conflictos pendientes (legacy)

components:
  schemas:
    PushDTO:
      type: object
      required: [device_id, changes]
      properties:
        device_id:
          type: string
          format: uuid
        changes:
          type: array
          items:
            $ref: '#/components/schemas/SyncRecord'
```

### 4.2. Tabla de Equivalencias de APIs

| Endpoint SYNC (v1) | Endpoint KIDŌ (v2) | Mejoras |
|--------------------|---------------------|---------|
| `POST /sync/push` | `POST /sincronizacion/delta` | Delta sync con vector clocks, CRDTs, compresión Protobuf |
| `GET /sync/pull` | `POST /sincronizacion/delta` (bidireccional) | Sync bidireccional en una sola llamada |
| `GET /sync/conflicts` | ❌ Eliminado | CRDTs resuelven conflictos automáticamente |
| `GET /sync/status` | `GET /dispositivos/{id}/estado` | Estado completo del dispositivo (batería, storage, sync) |
| `POST /sync/multimedia` | `POST /multimedia/captura` | Captura offline con compresión inteligente |

---

## 5. Máquina de Estados de Migración

### 5.1. Estados de Migración de SYNC a KIDŌ

```plantuml
@startuml SYNC_Migration_State_Machine
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 11

title Máquina de Estados — Migración de SYNC a KIDŌ

[*] --> SYNC_Activo : "Sistema original\ncon SYNC"

SYNC_Activo --> MigracionPlanificada : "KIDŌ creado\nplan de migración definido"

MigracionPlanificada --> MigracionEnCurso : "Clientes actualizados\na KIDŌ SDK"

MigracionEnCurso --> Coexistencia : "SYNC y KIDŌ operando\nen paralelo"

Coexistencia --> SYNC_Degradado : "SYNC solo lectura\nKIDŌ primario"

SYNC_Degradado --> SYNC_Archivado : "SYNC retirado\ndatos migrados a KIDŌ"

SYNC_Archivado --> [*] : "SYNC eliminado\ndel código base"

note right of SYNC_Activo
  Sistema legacy
  Sin CRDTs, sin Edge AI,
  sin PQC
end note

note right of Coexistencia
  Período de transición
  Ambos motores operativos
  Monitoreo intensivo
end note

note right of SYNC_Archivado
  Solo logs históricos
  en KIZUSHI WORM
  Sin operación activa
end note

@enduml
```

### 5.2. Transiciones de Migración

| Estado Origen | Estado Destino | Evento Disparador | Guarda | Acción Requerida |
|---------------|----------------|-------------------|--------|------------------|
| **SYNC_Activo** | MigracionPlanificada | KIDOCreado | Plan de migración documentado, recursos asignados | Comunicación a equipos de desarrollo |
| **MigracionPlanificada** | MigracionEnCurso | SDK_KIDO_Disponible | SDK de KIDŌ publicado, documentación de migración lista | Actualizar dependencias en clientes |
| **MigracionEnCurso** | Coexistencia | Clientes_Migrados | >80% de clientes usando KIDŌ | Monitoreo de ambos sistemas |
| **Coexistencia** | SYNC_Degradado | Estabilidad_KIDO | KIDŌ operando 30 días sin incidentes críticos | Desactivar escrituras en SYNC |
| **SYNC_Degradado** | SYNC_Archivado | Datos_Migrados | Todos los datos de SYNC migrados a KIDŌ, verificación de integridad | Archivar logs en KIZUSHI WORM |

---

## 6. Integración con KIDŌ

### 6.1. Arquitectura de Transición

```plantuml
@startuml SYNC_to_KIDO_Integration
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Integración SYNC → KIDŌ — Arquitectura de Transición

package "Sistema Legacy (SYNC)" {
    rectangle "SYNC Service\n(Deprecated)" as SYNC
    rectangle "SyncRecord\n(Legacy DB)" as SyncDB
    rectangle "Conflict Resolver\n(Manual)" as ConflictResolver
}

package "Sistema Nuevo (KIDŌ)" {
    rectangle "KIDŌ Service\n(Production)" as KIDO
    rectangle "CRDT Engine\n(Yjs/Automerge)" as CRDT
    rectangle "SQLCipher\n(AES-256-GCM)" as SQLCipher
    rectangle "Edge AI\n(TensorFlow Lite)" as EdgeAI
}

package "Migración" {
    rectangle "Data Migrator\n(SYNC → KIDŌ)" as Migrator
    rectangle "Dual-Write Adapter" as DualWrite
    rectangle "Verification Service" as Verify
}

' Flujo de migración
SYNC --> DualWrite : "1. Escrituras duplicadas\n(a SYNC y KIDŌ)"
DualWrite --> KIDO : "2. Datos en KIDŌ\n(CRDTs + SQLCipher)"
DualWrite --> SYNC : "3. Datos en SYNC\n(legacy)"

Migrator --> SyncDB : "4. Lee datos históricos\nde SYNC"
Migrator --> CRDT : "5. Transforma a CRDTs\ncon vector clocks"
Migrator --> SQLCipher : "6. Almacena en KIDŌ\ncon cifrado"

Verify --> SyncDB : "7. Verifica integridad\nde datos legacy"
Verify --> SQLCipher : "8. Verifica integridad\nde datos migrados"
Verify --> Verify : "9. Compara hashes\n(SHA-512)"

note right of DualWrite
  Período de coexistencia
  Ambas bases de datos
  actualizadas simultáneamente
end note

note right of Migrator
  Migración batch
  con validación de integridad
  y rollback automático
end note

@enduml
```

### 6.2. Contrato de Migración de Datos

**Transformación de SyncRecord a CRDTDocument:**

```typescript
// ANTES (SYNC)
interface SyncRecord {
  id: UUID;
  table_name: string;
  record_id: UUID;
  operation: 'Create' | 'Update' | 'Delete';
  payload: JSONB;
  timestamp: datetime;
  device_id: UUID;
  synced: boolean;
}

// DESPUÉS (KIDŌ)
interface CRDTDocument {
  id: UUID;
  aggregate_id: UUID; // Era record_id
  aggregate_type: string; // Era table_name
  tipo_crdt: 'LWW_Register' | 'OR_Set' | 'Yjs' | 'Automerge';
  contenido: JSONB; // Era payload
  vector_clock: { [device_id: string]: number }; // Nuevo
  version: integer; // Incremental
  dispositivo_id: UUID; // Era device_id
  fecha_creacion: datetime; // Era timestamp
  fecha_actualizacion: datetime; // Nuevo
}

// Función de migración
function migrateSyncRecordToCRDT(record: SyncRecord): CRDTDocument {
  return {
    id: record.id,
    aggregate_id: record.record_id,
    aggregate_type: record.table_name,
    tipo_crdt: inferCRDTType(record.operation),
    contenido: record.payload,
    vector_clock: { [record.device_id]: 1 }, // Inicial
    version: 1,
    dispositivo_id: record.device_id,
    fecha_creacion: record.timestamp,
    fecha_actualizacion: record.timestamp
  };
}
```

---

## 7. Consideraciones de Migración

### 7.1. Estrategias de Migración

| Estrategia | Descripción | Riesgo | Mitigación |
|------------|-------------|--------|------------|
| **Big Bang** | Migración completa en un fin de semana | Alto (downtime) | Rollback plan, backups completos |
| **Dual-Write** | Escribir en SYNC y KIDŌ simultáneamente | Medio (complejidad) | Verification service, monitoreo |
| **Strangler Fig** | Migrar funcionalidad por funcionalidad | Bajo (gradual) | Coexistencia prolongada |
| **Parallel Run** | Ambos sistemas operando en paralelo | Bajo (costo) | Comparación de resultados |

**Estrategia Seleccionada**: **Strangler Fig + Dual-Write** para minimizar riesgo y permitir rollback.

### 7.2. Plan de Migración Detallado

**Fase 1: Preparación (2 semanas)**
- [ ] Crear KIDŌ SDK y publicar en repositorios internos
- [ ] Documentar guía de migración con ejemplos de código
- [ ] Configurar Dual-Write Adapter en entorno de staging
- [ ] Ejecutar migración de datos históricos en staging
- [ ] Validar integridad de datos migrados

**Fase 2: Coexistencia (4 semanas)**
- [ ] Desplegar KIDŌ en producción junto a SYNC
- [ ] Activar Dual-Write para nuevas escrituras
- [ ] Monitorear métricas de ambos sistemas
- [ ] Migrar clientes gradualmente (10% → 25% → 50% → 80% → 100%)
- [ ] Resolver incidentes de migración

**Fase 3: Degradación de SYNC (2 semanas)**
- [ ] Desactivar escrituras en SYNC (solo lectura)
- [ ] Migrar datos restantes de SYNC a KIDŌ
- [ ] Verificar que KIDŌ opera correctamente sin SYNC
- [ ] Comunicar a equipos que SYNC está en modo lectura

**Fase 4: Archivado (1 semana)**
- [ ] Archivar logs de SYNC en KIZUSHI WORM
- [ ] Eliminar código de SYNC del repositorio
- [ ] Actualizar documentación para referenciar solo KIDŌ
- [ ] Cerrar tickets de migración

### 7.3. Objetivos de Rendimiento Post-Migración

| Métrica | SYNC (Legacy) | KIDŌ (Nuevo) | Mejora |
|---------|---------------|--------------|--------|
| **Latencia de sync** | 2-5s | < 500ms | 4-10x más rápido |
| **Resolución de conflictos** | Manual (30min+) | Automática (<1s) | 1800x más rápido |
| **Consumo de batería** | Alto (sync frecuente) | Optimizado (batch + edge) | 60% reducción |
| **Ancho de banda** | Alto (sync completo) | Delta sync + compresión | 80% reducción |
| **Seguridad** | Cifrado básico | SQLCipher + TEE + PQC | Enterprise-grade |
| **Offline capabilities** | Limitado | 100% offline-first | Completo |
| **Edge AI** | No soportado | TensorFlow Lite | Nueva capacidad |

---

## 8. ADRs del Motor (Históricos)

### 8.1. ADR-SYNC-001: Sincronización Bidireccional con Resolución Manual de Conflictos

- **Estado**: ❌ Rechazado (Reemplazado por ADR-KID-001)
- **Contexto Original**: Los dispositivos en campo necesitan sincronizar datos con el servidor central, y a veces múltiples dispositivos modifican los mismos datos.
- **Decisión Original**: Implementar sync bidireccional con detección de conflictos y resolución manual por el usuario.
- **Razones del Rechazo**:
  - ❌ Resolución manual no escala (cientos de conflictos por día)
  - ❌ Experiencia de usuario pobre (intervención constante)
  - ❌ Propenso a errores humanos (pérdida de datos)
  - ✅ **Reemplazado por**: CRDTs con convergencia automática (ADR-KID-001)

### 8.2. ADR-SYNC-002: Sincronización por Sesiones Discretas

- **Estado**: ❌ Rechazado (Reemplazado por ADR-KID-002)
- **Contexto Original**: Los dispositivos tienen conectividad intermitente; se necesita sincronizar cuando hay conexión.
- **Decisión Original**: Implementar sesiones de sync discretas (push/pull) activadas manualmente o por timer.
- **Razones del Rechazo**:
  - ❌ Latencia alta (espera a próxima sesión)
  - ❌ No soporta sync continuo en background
  - ❌ Complejidad de gestión de sesiones
  - ✅ **Reemplazado por**: Sync continuo con delta sync y vector clocks (ADR-KID-002)

### 8.3. ADR-SYNC-003: Cifrado Básico de Datos en Dispositivo

- **Estado**: ❌ Rechazado (Reemplazado por ADR-KID-002)
- **Contexto Original**: Los dispositivos pueden perderse o ser robados; los datos deben estar protegidos.
- **Decisión Original**: Usar cifrado AES-256 básico para la base de datos local.
- **Razones del Rechazo**:
  - ❌ Claves almacenadas en el sistema operativo (vulnerables)
  - ❌ No soporta TEE/Secure Enclave
  - ❌ Sin firma PQC para validez legal
  - ✅ **Reemplazado por**: SQLCipher + TEE/Secure Enclave + PQC (ADR-KID-002)

### 8.4. ADR-SYNC-004: Decisión de Deprecación a Favor de KIDŌ

- **Estado**: ✅ Aceptado
- **Contexto**: SYNC tiene limitaciones arquitectónicas significativas que no pueden resolverse con mejoras incrementales.
- **Decisión**: Deprecar SYNC y reemplazarlo completamente con KIDŌ, que aborda offline-first, CRDTs, Edge AI, resiliencia y seguridad de forma integral.
- **Consecuencias**:
  - ✅ Arquitectura moderna y escalable
  - ✅ Capacidades avanzadas (Edge AI, Chaos Engineering, Multi-Region Failover)
  - ✅ Coherencia de naming con otros motores japoneses
  - ⚠️ Esfuerzo de migración (4-8 semanas)
  - ⚠️ Período de coexistencia con complejidad operativa
  - ⚠️ Requiere actualización de documentación y capacitación de equipos

---

## 9. Referencias Cruzadas

### 9.1. Documentos Relacionados

| Documento | Ubicación | Relación |
|-----------|-----------|----------|
| **KIDŌ Engine Architecture** | `00_Global/B_Arquitectura/KIDO_Engine_Architecture.md` | Motor reemplazo de SYNC |
| **System Architecture Overview** | `00_Global/B_Arquitectura/System_Architecture_Overview.md` | Arquitectura general (actualizada a KIDŌ) |
| **Motor Registry** | `00_Global/G_Gobierno_Documental/03_Motor_Registry.md` | Registro de motores (SYNC marcado como deprecado) |
| **Migration Guide** | `00_Global/B_Arquitectura/SYNC_to_KIDO_Migration_Guide.md` | Guía detallada de migración |
| **Changelog** | `00_Global/CHANGELOG.md` | Registro de cambios del proyecto |

### 9.2. UCs Legacy de SYNC (Mapeo a KIDŌ)

| UC ID (SYNC) | Nombre Legacy | UC ID (KIDŌ) | Nombre Reemplazo | Estado |
|--------------|---------------|--------------|-------------------|--------|
| **SYNC-01** | Sincronizar Datos Bidireccionalmente | **KID-02** | Ejecutar Sincronización Delta Bidireccional | ✅ Migrado |
| **SYNC-02** | Resolver Conflictos de Datos | **KID-03** | Resolver Conflictos de Datos (CRDTs) | ✅ Migrado |
| **SYNC-03** | Gestionar Cola de Sincronización | **KID-04** | Gestionar Cola de Sincronización | ✅ Migrado |
| **SYNC-04** | Monitorear Estado de Conectividad | **KID-05** | Gestionar Estado de Conectividad | ✅ Migrado |
| **SYNC-05** | Sincronizar Multimedia | **KID-06** | Gestionar Captura y Cola de Multimedia | ✅ Migrado |
| **SYNC-06** | Optimizar Ancho de Banda | **KID-02** | Sincronización Delta (incluye optimización) | ✅ Migrado |
| **SYNC-07** | Gestionar Almacenamiento Local | **KID-01** | Gestionar Almacenamiento Local Encriptado | ✅ Migrado (mejorado) |

### 9.3. Motores Relacionados

| Motor | Relación con SYNC (Legacy) | Relación con KIDŌ (Actual) |
|-------|---------------------------|---------------------------|
| **KIZUSHI** | Recibía eventos de sync para sellado | Recibe eventos de sync con PQC + LTV |
| **Todos los Motores** | Usaban SYNC para sincronización | Usan KIDŌ para offline-first + resiliencia |

---

## 📝 Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-09 | Gastón Ruiz | Creación inicial del motor SYNC |
| 1.1 | 2026-12-10 | Gastón Ruiz | Marcado como DEPRECATED, creado KIDŌ como reemplazo |
| 1.0 (Deprecación) | 2026-12-10 | Gastón Ruiz | Documento de deprecación con guía de migración a KIDŌ |

---

## ⚠️ Aviso de Deprecación

**Este motor está DEPRECADO y será eliminado el 2027-06-01.**

Todos los equipos deben migrar a **KIDŌ (稼働)** siguiendo la guía de migración en:
- `00_Global/B_Arquitectura/SYNC_to_KIDO_Migration_Guide.md`

Para soporte durante la migración, contactar al equipo de arquitectura:
- Slack: `#hayate-architecture`
- Email: `architecture@hayate.io`

---

## 📎 Anexos

- **Anexo A:** Guía completa de migración SYNC → KIDŌ (`00_Global/B_Arquitectura/SYNC_to_KIDO_Migration_Guide.md`)
- **Anexo B:** Changelog de deprecación (`00_Global/CHANGELOG.md`)
- **Anexo C:** Arquitectura de KIDŌ (`00_Global/B_Arquitectura/KIDO_Engine_Architecture.md`)
- **Anexo D:** Registro de motores (`00_Global/G_Gobierno_Documental/03_Motor_Registry.md`)

---

<div align="center">
<i>⚠️ SYNC — DEPRECADO — Reemplazado por KIDŌ (稼働)</i>
</div>

<div align="center">
<i>Documento histórico del proyecto HAYATE — Nivel: Legacy</i>
</div>