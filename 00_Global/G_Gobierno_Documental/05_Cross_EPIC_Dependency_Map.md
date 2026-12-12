# 05_Cross_EPIC_Dependency_Map — Mapa de Dependencias Cross-EPIC HAYATE (疾風)

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **Categoría:** G_Gobierno_Documental  
> **Motor Transversal:** —  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Mapa de Dependencias — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Chief Architect, Tech Leads, Product Owners y auditores de arquitectura  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Principios de Mapeo de Dependencias](#2-principios-de-mapeo-de-dependencias)
- [3. Mapa Visual de Dependencias](#3-mapa-visual-de-dependencias)
- [4. Matriz de Dependencias por EPIC](#4-matriz-de-dependencias-por-epic)
- [5. Tipos de Dependencias](#5-tipos-de-dependencias)
- [6. Puntos de Integración Críticos](#6-puntos-de-integración-críticos)
- [7. Análisis de Riesgos y Mitigaciones](#7-análisis-de-riesgos-y-mitigaciones)
- [8. Métricas de Acoplamiento](#8-métricas-de-acoplamiento)
- [9. Gobernanza del Mapa](#9-gobernanza-del-mapa)
- [10. ADRs de Dependencias](#10-adrs-de-dependencias)
- [11. Referencias Cruzadas](#11-referencias-cruzadas)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **Cross EPIC Dependency Map** es el **mapa canónico de dependencias e interacciones** entre los 15 EPICs del ecosistema HAYATE. Documenta cómo los motores se relacionan, qué datos comparten, qué eventos se propagan, y cuáles son los puntos de integración críticos que requieren coordinación especial durante el desarrollo y la operación.

### 1.2. Alcance

Este mapa cubre:

- ✅ **15 EPICs** con sus motores responsables
- ✅ **Dependencias directas** (integraciones explícitas)
- ✅ **Dependencias indirectas** (a través de motores transversales)
- ✅ **Dependencias críticas** (bloqueantes para MVP)
- ✅ **Flujos de datos** entre motores
- ✅ **Eventos de dominio** compartidos
- ✅ **APIs de integración** entre motores
- ✅ **Riesgos de acoplamiento** y mitigaciones
- ✅ **Métricas de cohesión y acoplamiento**

### 1.3. No Alcance

Este mapa **NO** cubre:

- ❌ Dependencias internas dentro de un EPIC (ver documentos de arquitectura de motor)
- ❌ Dependencias de infraestructura (ver `Integration_Guide.md`)
- ❌ Dependencias de terceros externos (ver `TSUNAGU_Engine_Architecture.md`)
- ❌ Trazabilidad de requisitos a UCs (ver `06_Master_Traceability_Matrix.md`)

### 1.4. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `03_Motor_Registry.md` | **Complementario**: este mapea dependencias; aquel registra motores |
| `04_Master_UC_Registry.md` | **Complementario**: este mapea dependencias entre EPICs; aquel registra UCs |
| `06_Master_Traceability_Matrix.md` | **Subordinado**: este es fuente de datos para trazabilidad |
| `[MOTOR]_Engine_Architecture.md` | **Referenciado**: cada motor documenta sus interfaces |

---

## 2. Principios de Mapeo de Dependencias

### 2.1. Los 10 Principios de Dependencias HAYATE

| # | Principio | Descripción | Implementación |
|---|-----------|-------------|----------------|
| **DEP1** | **Explicit over Implicit** | Todas las dependencias deben estar documentadas explícitamente | Matriz de dependencias |
| **DEP2** | **Minimize Coupling** | Reducir acoplamiento entre EPICs siempre que sea posible | Interfaces bien definidas |
| **DEP3** | **Maximize Cohesion** | Alta cohesión dentro de cada EPIC | Bounded contexts claros |
| **DEP4** | **Unidirectional Dependencies** | Preferir dependencias unidireccionales | Arquitectura en capas |
| **DEP5** | **Event-Driven over Direct Calls** | Usar eventos asíncronos cuando sea posible | Event Sourcing con KIZUSHI |
| **DEP6** | **Critical Path Identification** | Identificar dependencias críticas para MVP | Matriz de criticidad |
| **DEP7** | **Risk-Aware** | Evaluar riesgos de cada dependencia | Análisis de riesgos |
| **DEP8** | **Versioned Interfaces** | Interfaces versionadas para evolución independiente | API versioning |
| **DEP9** | **Contract-First** | Contratos de integración definidos antes de implementar | API contracts |
| **DEP10** | **Continuously Updated** | Mapa actualizado con cada cambio | Git PR obligatorio |

### 2.2. Comparación: Mapeo Tradicional vs. HAYATE

| Aspecto | Tradicional | HAYATE |
|---------|-------------|--------|
| **Documentación** | Diagramas estáticos en Wiki | Mapa vivo en Git |
| **Actualización** | Esporádica | Obligatoria en PRs |
| **Granularidad** | Solo dependencias directas | Directas, indirectas y críticas |
| **Visualización** | Diagramas manuales | PlantUML + matrices |
| **Riesgos** | No evaluados | Análisis sistemático |
| **Métricas** | No medidas | Acoplamiento y cohesión medidos |
| **Gobernanza** | Sin owner claro | Chief Architect responsable |

---

## 3. Mapa Visual de Dependencias

### 3.1. Diagrama de Dependencias Principal

```plantuml
@startuml Cross_EPIC_Dependency_Map
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Mapa de Dependencias Cross-EPIC — HAYATE (疾風) v1.0

package "🔴 Ciclo de Vida del Equino" {
    rectangle "EPIC 01: UMA\n(Identidad)" as UMA
    rectangle "EPIC 02: VAL\n(Vida Activa)" as VAL
    rectangle "EPIC 08: MEMORIA\n(Fallecimiento)" as MEMORIA
}

package "🟠 Operaciones de Campo" {
    rectangle "EPIC 03: RESCUE\n(Rescate)" as RESCUE
    rectangle "EPIC 15: KIDŌ\n(Offline-First)" as KIDO
}

package "🟡 Salud y Bienestar" {
    rectangle "EPIC 04: KAIFUKU\n(Rehabilitación)" as KAIFUKU
    rectangle "EPIC 07: VITA\n(Veterinaria)" as VITA
}

package "🟢 Adopción y Retiro" {
    rectangle "EPIC 05: SHŪTEN\n(Retiro)" as SHUTEN
    rectangle "EPIC 06: MATCH\n(Adopción)" as MATCH
}

package "🔵 Instalaciones y Actores" {
    rectangle "EPIC 09: TENPO\n(Instalaciones)" as TENPO
    rectangle "EPIC 10: HITO\n(Actores)" as HITO
}

package "🟣 Legal y Trazabilidad" {
    rectangle "EPIC 11: HOUSHI\n(Legal)" as HOUSHI
    rectangle "EPIC 12: KIZUSHI\n(Auditoría)" as KIZUSHI
}

package "🟤 Portal e Integraciones" {
    rectangle "EPIC 13: OMOTE\n(Portal)" as OMOTE
    rectangle "EPIC 14: TSUNAGU\n(Integraciones)" as TSUNAGU
}

' Dependencias de Ciclo de Vida
UMA --> VAL : "Historial de vida"
UMA --> RESCUE : "Identidad del equino"
UMA --> MEMORIA : "Cambio de estado vital"
VAL --> SHUTEN : "Trigger de retiro"
MEMORIA --> KIZUSHI : "Sellado de expediente"

' Dependencias de Operaciones
RESCUE --> KAIFUKU : "Equino rescatado"
RESCUE --> KIDO : "Operación offline"
RESCUE --> HOUSHI : "Evidencia legal"
KIDO --> KIZUSHI : "Eventos sincronizados"

' Dependencias de Salud
VITA --> KAIFUKU : "Plan terapéutico"
VITA --> MEMORIA : "Certificación fallecimiento"
VITA --> VAL : "Antidoping"
KAIFUKU --> MATCH : "Aptitud post-rehab"
KAIFUKU --> SHUTEN : "Evaluación geriátrica"

' Dependencias de Adopción
MATCH --> OMOTE : "Perfil público"
MATCH --> HITO : "Verificación adoptante"
MATCH --> TENPO : "Visita pre-adopción"
SHUTEN --> TENPO : "Traslado"
SHUTEN --> MATCH : "Consulta historial"

' Dependencias de Instalaciones y Actores
TENPO --> RESCUE : "Cuarentena física"
TENPO --> VITA : "Farmacia física"
HITO --> SHUGO : "Identidad técnica"
HITO --> MATCH : "Workflow adoptante"
HITO --> OMOTE : "Consentimientos"

' Dependencias Legales
HOUSHI --> MEMORIA : "Expediente judicial"
HOUSHI --> HITO : "Registro inhabilitados"
HOUSHI --> OMOTE : "Reportes legales"
KIZUSHI --> TODOS : "Sella eventos PQC"

' Dependencias de Portal e Integraciones
OMOTE --> KIZUSHI : "Métricas verificadas"
OMOTE --> HITO : "Preferencias donantes"
TSUNAGU --> SHUGO : "APIs oficiales"
TSUNAGU --> OMOTE : "Pasarelas de pago"
TSUNAGU --> TENPO : "IoT data"

note right of KIZUSHI
  **Motor Transversal Crítico**
  Todos los motores envían
  eventos a KIZUSHI para
  sellado criptográfico
end note

note right of HITO
  **Vinculación con SHUGO**
  HITO gestiona actores
  humanos y se integra
  con SHUGO IAM
end note

@enduml
```

### 3.2. Diagrama de Flujo de Datos Principal

```plantuml
@startuml Data_Flow_Diagram
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo de Datos Principal — HAYATE (疾風)

actor "Rescatista" as Rescatista
actor "Veterinario" as Veterinario
actor "Coordinador" as Coordinador
actor "Adoptante" as Adoptante
actor "Donante" as Donante

database "UMA\n(Identidad Equina)" as UMA
database "VITA\n(Historia Clínica)" as VITA
database "KIZUSHI\n(Audit Trail)" as KIZUSHI
database "MATCH\n(Adopciones)" as MATCH
database "OMOTE\n(Portal Público)" as OMOTE

Rescatista --> UMA : "1. Registra equino NN"
UMA --> KIZUSHI : "2. Evento: EquinoRegistrado"
Rescatista --> VITA : "3. Triage veterinario"
VITA --> KIZUSHI : "4. Evento: HistoriaClinicaCreada"

Veterinario --> VITA : "5. Actualiza historia clínica"
VITA --> UMA : "6. Consulta identidad"
VITA --> KIZUSHI : "7. Evento: HistoriaClinicaActualizada"

Coordinador --> MATCH : "8. Gestiona adopción"
MATCH --> UMA : "9. Consulta aptitud"
MATCH --> VITA : "10. Consulta historial"
MATCH --> KIZUSHI : "11. Evento: AdopcionCompletada"

Adoptante --> OMOTE : "12. Ve perfil público"
OMOTE --> MATCH : "13. Consulta disponibilidad"
OMOTE --> KIZUSHI : "14. Métricas verificadas"

Donante --> OMOTE : "15. Realiza donación"
OMOTE --> KIZUSHI : "16. Evento: DonacionRecibida"
KIZUSHI --> OMOTE : "17. Dashboard transparencia"

note right of KIZUSHI
  **Event Store Central**
  Todos los eventos se sellan
  con PQC + LTV para
  trazabilidad inmutable
end note

@enduml
```

---

## 4. Matriz de Dependencias por EPIC

### 4.1. Matriz Completa de Dependencias

| EPIC Origen | EPIC Destino | Tipo de Dependencia | Criticidad | Datos Compartidos | Eventos | APIs |
|-------------|--------------|---------------------|------------|-------------------|---------|------|
| **01 - UMA** | 02 - VAL | Directa | 🔴 Alta | Identidad, genealogía | EquinoRegistrado | GET /equinos/{id} |
| **01 - UMA** | 03 - RESCUE | Directa | 🔴 Alta | Identidad NN | EquinoNNCreado | POST /equinos/nn |
| **01 - UMA** | 08 - MEMORIA | Directa | 🔴 Alta | Estado vital | EstadoVitalCambiado | PATCH /equinos/{id}/estado |
| **01 - UMA** | 12 - KIZUSHI | Directa | 🔴 Alta | Todos los eventos | Todos | POST /eventos |
| **02 - VAL** | 05 - SHŪTEN | Directa | 🟡 Media | Rendimiento, fatiga | SugerenciaRetiro | GET /equinos/{id}/rendimiento |
| **02 - VAL** | 07 - VITA | Directa | 🔴 Alta | Fármacos, antidoping | PrescripcionEmitida | POST /antidoping/verificar |
| **03 - RESCUE** | 04 - KAIFUKU | Directa | 🔴 Alta | Equino rescatado | RescateCompletado | POST /rehabilitaciones |
| **03 - RESCUE** | 11 - HOUSHI | Directa | 🔴 Alta | Evidencia legal | EvidenciaCargada | POST /evidencia |
| **03 - RESCUE** | 15 - KIDŌ | Directa | 🔴 Alta | Datos offline | SincronizacionOffline | POST /sync/delta |
| **04 - KAIFUKU** | 06 - MATCH | Directa | 🔴 Alta | Aptitud post-rehab | CertificadoEmitido | GET /equinos/{id}/aptitud |
| **04 - KAIFUKU** | 07 - VITA | Directa | 🟡 Media | Plan terapéutico | PlanCreado | POST /planes |
| **05 - SHŪTEN** | 06 - MATCH | Directa | 🟡 Media | Historial de retiro | ConsultaHistorial | GET /equinos/{id}/retiro |
| **05 - SHŪTEN** | 09 - TENPO | Directa | 🔴 Alta | Traslado | TrasladoSolicitado | POST /traslados |
| **06 - MATCH** | 10 - HITO | Directa | 🔴 Alta | Verificación adoptante | AdoptanteVerificado | GET /actores/{id}/verificacion |
| **06 - MATCH** | 13 - OMOTE | Directa | 🟡 Media | Perfil público | PerfilPublicado | POST /perfiles |
| **07 - VITA** | 08 - MEMORIA | Directa | 🔴 Alta | Certificación fallecimiento | FallecimientoCertificado | POST /certificados-defuncion |
| **09 - TENPO** | 03 - RESCUE | Directa | 🟡 Media | Cuarentena física | CuarentenaSolicitada | POST /cuarentenas |
| **10 - HITO** | 06 - MATCH | Directa | 🔴 Alta | Workflow adoptante | PostulacionIniciada | POST /postulaciones |
| **11 - HOUSHI** | 08 - MEMORIA | Directa | 🟡 Media | Expediente judicial | ExpedienteCreado | POST /expedientes |
| **13 - OMOTE** | 12 - KIZUSHI | Directa | 🔴 Alta | Métricas verificadas | MetricaPublicada | GET /metricas |

### 4.2. Dependencias por Tipo

**Dependencias Directas (Integración explícita):**

| EPIC | Dependencias Directas | Count |
|------|----------------------|-------|
| **01 - UMA** | VAL, RESCUE, MEMORIA, KIZUSHI | 4 |
| **02 - VAL** | SHŪTEN, VITA | 2 |
| **03 - RESCUE** | KAIFUKU, HOUSHI, KIDŌ | 3 |
| **04 - KAIFUKU** | MATCH, VITA | 2 |
| **05 - SHŪTEN** | MATCH, TENPO | 2 |
| **06 - MATCH** | HITO, OMOTE | 2 |
| **07 - VITA** | MEMORIA | 1 |
| **08 - MEMORIA** | — | 0 |
| **09 - TENPO** | RESCUE | 1 |
| **10 - HITO** | MATCH | 1 |
| **11 - HOUSHI** | MEMORIA | 1 |
| **12 - KIZUSHI** | — (recibe de todos) | 0 |
| **13 - OMOTE** | KIZUSHI | 1 |
| **14 - TSUNAGU** | — (integraciones externas) | 0 |
| **15 - KIDŌ** | RESCUE | 1 |

**Dependencias Indirectas (a través de motores transversales):**

| EPIC | Motor Transversal | Dependencia Indirecta |
|------|-------------------|----------------------|
| **Todos** | KIZUNA (ReBAC) | Autorización basada en relaciones |
| **Todos** | NOTIFY | Notificaciones multi-canal |
| **Todos** | SHUGO IAM | Identidad técnica y autenticación |

---

## 5. Tipos de Dependencias

### 5.1. Clasificación de Dependencias

| Tipo | Descripción | Ejemplo | Criticidad |
|------|-------------|---------|------------|
| **Directa** | Integración explícita entre dos EPICs | UMA → VITA (consulta identidad) | 🔴 Alta |
| **Indirecta** | A través de motor transversal | Todos → KIZUNA (autorización) | 🟡 Media |
| **Crítica** | Bloqueante para MVP | RESCUE → UMA (crear identidad) | 🔴 Crítica |
| **Importante** | Necesaria para funcionalidad completa | MATCH → HITO (verificación) | 🟡 Alta |
| **Deseable** | Mejora experiencia pero no bloqueante | OMOTE → Analytics | 🟢 Media |
| **Síncrona** | Llamada directa con respuesta inmediata | API REST | 🔴 Alta |
| **Asíncrona** | Evento con procesamiento diferido | Event Sourcing | 🟡 Media |

### 5.2. Patrones de Dependencia

**Patrón 1: Consulta de Identidad**

```plantuml
@startuml Pattern_Identity_Query
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Patrón: Consulta de Identidad

participant "Motor Consultante" as Consultante
participant "UMA" as UMA
participant "KIZUSHI" as KIZUSHI

Consultante -> UMA : "GET /equinos/{id}"
UMA -> KIZUSHI : "Evento: IdentidadConsultada"
UMA --> Consultante : "Datos de identidad"
KIZUSHI -> KIZUSHI : "Sella evento con PQC"

note right of UMA
  **Single Source of Truth**
  para identidad equina
end note

@enduml
```

**Patrón 2: Propagación de Eventos**

```plantuml
@startuml Pattern_Event_Propagation
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Patrón: Propagación de Eventos

participant "Motor Origen" as Origen
participant "KIZUSHI" as KIZUSHI
participant "Motores Destino" as Destinos

Origen -> KIZUSHI : "Evento: EquinoRegistrado"
KIZUSHI -> KIZUSHI : "Sella con PQC + LTV"
KIZUSHI -> Destinos : "Notifica evento"
Destinos -> Destinos : "Procesan evento"

note right of KIZUSHI
  **Event Store Central**
  Garantiza trazabilidad
  inmutable
end note

@enduml
```

**Patrón 3: Integración con SHUGO IAM**

```plantuml
@startuml Pattern_SHUGO_Integration
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Patrón: Integración con SHUGO IAM

participant "Motor HAYATE" as Motor
participant "HITO" as HITO
participant "SHUGO IAM" as SHUGO
participant "KIZUNA" as KIZUNA

Motor -> HITO : "Consulta identidad actor"
HITO -> SHUGO : "OIDC introspection"
SHUGO --> HITO : "Token válido + claims"
HITO -> KIZUNA : "Evalúa relación ReBAC"
KIZUNA --> HITO : "Relación válida"
HITO --> Motor : "Actor autorizado"

note right of SHUGO
  **Identity Provider**
  central para todo
  el ecosistema
end note

@enduml
```

---

## 6. Puntos de Integración Críticos

### 6.1. Top 10 Integraciones Críticas

| # | Integración | EPICs Involucrados | Criticidad | Riesgo | Mitigación |
|---|-------------|-------------------|------------|--------|------------|
| 1 | **Identidad Equina** | UMA ↔ Todos | 🔴 Crítica | Single point of failure | Cache distribuido + fallback offline |
| 2 | **Event Sourcing** | Todos ↔ KIZUSHI | 🔴 Crítica | Pérdida de trazabilidad | Triple replicación + WORM |
| 3 | **Autenticación** | Todos ↔ SHUGO | 🔴 Crítica | Imposibilidad de login | Multi-region auth + token caching |
| 4 | **Historia Clínica** | VITA ↔ UMA, KAIFUKU, MEMORIA | 🔴 Alta | Datos clínicos inconsistentes | FHIR + event sourcing |
| 5 | **Adopción** | MATCH ↔ UMA, VITA, HITO | 🔴 Alta | Adopciones bloqueadas | Circuit breakers + colas |
| 6 | **Rescate Offline** | RESCUE ↔ KIDŌ, UMA | 🔴 Alta | Pérdida de datos en campo | CRDTs + sync diferido |
| 7 | **Antidoping** | VAL ↔ VITA | 🔴 Alta | Competiciones ilegales | Validación en tiempo real |
| 8 | **Evidencia Legal** | RESCUE ↔ HOUSHI | 🔴 Alta | Cadena de custodia rota | PQC + WORM + hash chain |
| 9 | **Portal Público** | OMOTE ↔ MATCH, KIZUSHI | 🟡 Media | Información desactualizada | Cache + invalidación |
| 10 | **Notificaciones** | NOTIFY ↔ Todos | 🟡 Media | Usuarios no notificados | Multi-canal + retry |

### 6.2. Análisis de Puntos Únicos de Falla (SPOF)

| SPOF | Impacto | Probabilidad | Mitigación | Estado |
|------|---------|--------------|------------|--------|
| **UMA Database** | No se puede crear/consultar identidad | Media | Multi-AZ + read replicas | ✅ Mitigado |
| **KIZUSHI Event Store** | Pérdida de trazabilidad | Baja | Triple replicación + WORM | ✅ Mitigado |
| **SHUGO IAM** | Imposibilidad de autenticar | Media | Multi-region + token caching | ✅ Mitigado |
| **VITA FHIR Server** | Historias clínicas inaccesibles | Media | Cache + fallback a papel | ✅ Mitigado |
| **KIDŌ Sync Service** | Datos offline no se sincronizan | Alta | CRDTs + retry con backoff | ✅ Mitigado |

---

## 7. Análisis de Riesgos y Mitigaciones

### 7.1. Matriz de Riesgos de Dependencias

| Riesgo | Probabilidad | Impacto | Nivel de Riesgo | Mitigación | Owner |
|--------|--------------|---------|-----------------|------------|-------|
| **UMA caído bloquea todos los motores** | Media | Crítico | 🔴 Alto | Cache distribuido + modo offline | UMA Team |
| **KIZUSHI no puede sellar eventos** | Baja | Crítico | 🟡 Medio | Buffer local + retry | KIZUSHI Team |
| **SHUGO IAM caído** | Media | Crítico | 🔴 Alto | Token caching + fallback auth | SHUGO Team |
| **VITA FHIR incompatible** | Media | Alto | 🟡 Medio | Adaptadores + versioning | VITA Team |
| **Eventos duplicados** | Media | Medio | 🟡 Medio | Idempotency keys | KIZUSHI Team |
| **Dependencias circulares** | Baja | Alto | 🟢 Bajo | Arquitectura en capas | Chief Architect |
| **API breaking changes** | Media | Alto | 🟡 Medio | Versioning + deprecation policy | API Guild |
| **Latencia en integraciones** | Alta | Medio | 🟡 Medio | Circuit breakers + timeouts | SRE Team |

### 7.2. Estrategias de Mitigación

**Estrategia 1: Circuit Breakers**

```typescript
// Ejemplo de circuit breaker para integración UMA
class UmaCircuitBreaker {
  private state: 'closed' | 'open' | 'half-open' = 'closed';
  private failureCount = 0;
  private lastFailureTime = 0;
  
  async callUmaApi(endpoint: string, params: any): Promise<any> {
    if (this.state === 'open') {
      if (Date.now() - this.lastFailureTime > 60000) {
        this.state = 'half-open';
      } else {
        throw new Error('UMA service unavailable (circuit open)');
      }
    }
    
    try {
      const result = await umaClient[endpoint](params);
      this.onSuccess();
      return result;
    } catch (error) {
      this.onFailure();
      throw error;
    }
  }
  
  private onSuccess() {
    this.failureCount = 0;
    this.state = 'closed';
  }
  
  private onFailure() {
    this.failureCount++;
    this.lastFailureTime = Date.now();
    if (this.failureCount >= 5) {
      this.state = 'open';
    }
  }
}
```

**Estrategia 2: Cache Distribuido**

```typescript
// Ejemplo de cache para identidad equina
class EquinoIdentityCache {
  private cache: Redis;
  private ttl = 300; // 5 minutos
  
  async getEquino(equinoId: string): Promise<Equino | null> {
    const cached = await this.cache.get(`equino:${equinoId}`);
    if (cached) {
      return JSON.parse(cached);
    }
    
    const equino = await umaRepository.findById(equinoId);
    if (equino) {
      await this.cache.set(`equino:${equinoId}`, JSON.stringify(equino), this.ttl);
    }
    
    return equino;
  }
  
  async invalidateCache(equinoId: string): Promise<void> {
    await this.cache.del(`equino:${equinoId}`);
  }
}
```

**Estrategia 3: Fallback Offline**

```typescript
// Ejemplo de fallback offline para operaciones críticas
class OfflineFallback {
  private localDB: SQLCipher;
  
  async createEquinoOffline(equinoData: any): Promise<string> {
    // Guardar localmente
    const localId = await this.localDB.save('pending_equinos', equinoData);
    
    // Encolar para sync
    await syncQueue.enqueue({
      type: 'create_equino',
      localId,
      data: equinoData,
      timestamp: new Date()
    });
    
    return localId;
  }
  
  async syncPending(): Promise<void> {
    const pending = await this.localDB.getAll('pending_equinos');
    
    for (const item of pending) {
      try {
        await umaClient.createEquino(item.data);
        await this.localDB.delete('pending_equinos', item.id);
      } catch (error) {
        console.error('Sync failed, will retry later', error);
      }
    }
  }
}
```

---

## 8. Métricas de Acoplamiento

### 8.1. Métricas por EPIC

| EPIC | Dependencias Salientes | Dependencias Entrantes | Acoplamiento | Cohesión |
|------|----------------------|----------------------|--------------|----------|
| **01 - UMA** | 4 | 12 | Alto | Alto |
| **02 - VAL** | 2 | 3 | Medio | Alto |
| **03 - RESCUE** | 3 | 2 | Medio | Alto |
| **04 - KAIFUKU** | 2 | 3 | Medio | Alto |
| **05 - SHŪTEN** | 2 | 3 | Medio | Alto |
| **06 - MATCH** | 2 | 4 | Medio | Alto |
| **07 - VITA** | 1 | 6 | Bajo | Alto |
| **08 - MEMORIA** | 0 | 4 | Muy Bajo | Alto |
| **09 - TENPO** | 1 | 3 | Bajo | Alto |
| **10 - HITO** | 1 | 5 | Bajo | Alto |
| **11 - HOUSHI** | 1 | 2 | Bajo | Alto |
| **12 - KIZUSHI** | 0 | 15 | Muy Bajo | Alto |
| **13 - OMOTE** | 1 | 3 | Bajo | Medio |
| **14 - TSUNAGU** | 0 | 2 | Muy Bajo | Medio |
| **15 - KIDŌ** | 1 | 1 | Bajo | Alto |

### 8.2. Interpretación de Métricas

**Acoplamiento:**

| Nivel | Rango | Interpretación | Acción |
|-------|-------|----------------|--------|
| **Muy Bajo** | 0-1 dependencias | Excelente aislamiento | Mantener |
| **Bajo** | 2-3 dependencias | Buen aislamiento | Monitorear |
| **Medio** | 4-6 dependencias | Acoplamiento aceptable | Evaluar reducción |
| **Alto** | 7+ dependencias | Acoplamiento preocupante | Refactorizar |

**Cohesión:**

| Nivel | Descripción | Interpretación |
|-------|-------------|----------------|
| **Alto** | Todas las responsabilidades están relacionadas | Excelente diseño |
| **Medio** | Algunas responsabilidades no relacionadas | Evaluar split |
| **Bajo** | Múltiples responsabilidades no relacionadas | Refactorizar |

### 8.3. Dashboard de Métricas

```typescript
// dependency-metrics-dashboard.ts
interface DependencyMetrics {
  epic: string;
  outgoingDependencies: number;
  incomingDependencies: number;
  coupling: 'very-low' | 'low' | 'medium' | 'high';
  cohesion: 'high' | 'medium' | 'low';
  criticalDependencies: number;
  riskLevel: 'low' | 'medium' | 'high' | 'critical';
}

const metrics: DependencyMetrics[] = [
  {
    epic: '01 - UMA',
    outgoingDependencies: 4,
    incomingDependencies: 12,
    coupling: 'high',
    cohesion: 'high',
    criticalDependencies: 3,
    riskLevel: 'high'
  },
  {
    epic: '12 - KIZUSHI',
    outgoingDependencies: 0,
    incomingDependencies: 15,
    coupling: 'very-low',
    cohesion: 'high',
    criticalDependencies: 1,
    riskLevel: 'medium'
  }
  // ... más EPICs
];

function calculateRiskLevel(metrics: DependencyMetrics): string {
  if (metrics.criticalDependencies >= 3) return 'critical';
  if (metrics.coupling === 'high' && metrics.cohesion === 'low') return 'high';
  if (metrics.coupling === 'medium') return 'medium';
  return 'low';
}

console.log('Dependency Metrics Dashboard:', metrics);
```

---

## 9. Gobernanza del Mapa

### 9.1. Responsabilidades

| Rol | Responsabilidades | Frecuencia |
|-----|-------------------|------------|
| **Chief Architect** | Mantenimiento del mapa, aprobación de nuevas dependencias | Trimestral |
| **Motor Owners** | Actualizar dependencias de su motor | Por cambio |
| **Tech Leads** | Validar que nuevas integraciones sigan patrones | Por PR |
| **SRE Team** | Monitorear salud de integraciones | Continuo |

### 9.2. Proceso de Gestión de Dependencias

```plantuml
@startuml Dependency_Management_Process
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Proceso de Gestión de Dependencias — HAYATE (疾風)

start

:Motor Owner identifica\nnueva dependencia;

:Documenta en arquitectura\ndel motor;

:Chief Architect revisa\nimpacto en mapa;

if (¿Dependencia crítica\no de alto acoplamiento?) then (Sí)
    :Architecture Review Board\n(ARB) evalúa;
    
    if (¿Aprobada?) then (Sí)
        :Actualiza Cross EPIC\nDependency Map;
        :Notifica a motores\nafectados;
    else (No)
        :Busca alternativa\ncon menor acoplamiento;
        stop
    endif
else (No)
    :Actualiza mapa\nen PR;
    :Notifica a motores\nafectados;
endif

:SRE Team configura\nmonitoreo de integración;

:QA Team valida\ncontract testing;

stop

@enduml
```

### 9.3. Criterios de Aprobación de Nuevas Dependencias

**Una nueva dependencia debe cumplir:**

1. ✅ **Justificación clara**: Por qué es necesaria
2. ✅ **Alternativas evaluadas**: Por qué no se puede evitar
3. ✅ **Impacto analizado**: Qué motores se ven afectados
4. ✅ **Contrato definido**: API contract o event schema
5. ✅ **SLA acordado**: Latencia, disponibilidad, throughput
6. ✅ **Fallback planificado**: Qué pasa si la dependencia falla
7. ✅ **Monitoreo configurado**: Métricas y alertas
8. ✅ **Documentación actualizada**: Mapa de dependencias actualizado

---

## 10. ADRs de Dependencias

### 10.1. ADR-DEP-001: Event Sourcing para Desacoplamiento Temporal

- **Estado**: Aceptado
- **Contexto**: Las integraciones síncronas crean acoplamiento fuerte y puntos únicos de falla.
- **Decisión**: Usar Event Sourcing con KIZUSHI para comunicaciones asíncronas entre motores.
- **Consecuencias**:
  - ✅ Desacoplamiento temporal (productor no espera consumidor)
  - ✅ Trazabilidad completa de eventos
  - ✅ Resiliencia ante fallos de consumidores
  - ⚠️ Complejidad de consistencia eventual
  - ⚠️ Requiere infraestructura de event store
  - ⚠️ Debugging más complejo

### 10.2. ADR-DEP-002: UMA como Single Source of Truth para Identidad

- **Estado**: Aceptado
- **Contexto**: Múltiples motores necesitan datos de identidad equina; duplicación genera inconsistencias.
- **Decisión**: UMA es la única fuente autorizada de identidad; todos los demás motores consultan.
- **Consecuencias**:
  - ✅ Consistencia de identidad garantizada
  - ✅ Single point of update
  - ✅ Facilita auditoría
  - ⚠️ UMA se convierte en SPOF crítico
  - ⚠️ Requiere alta disponibilidad de UMA
  - ⚠️ Latencia adicional en consultas

### 10.3. ADR-DEP-003: Circuit Breakers para Todas las Integraciones Externas

- **Estado**: Aceptado
- **Contexto**: Fallos en integraciones externas pueden cascada y afectar todo el sistema.
- **Decisión**: Implementar circuit breakers en todas las llamadas entre motores y servicios externos.
- **Consecuencias**:
  - ✅ Aislamiento de fallos
  - ✅ Fallback automático
  - ✅ Prevención de cascada
  - ⚠️ Complejidad de configuración
  - ⚠️ Requiere monitoreo de estados
  - ⚠️ Posibles falsos positivos

### 10.4. ADR-DEP-004: Cache Distribuido para Consultas Frecuentes

- **Estado**: Aceptado
- **Contexto**: Consultas frecuentes a motores como UMA generan carga innecesaria y latencia.
- **Decisión**: Implementar cache distribuido (Redis) con TTL para consultas de identidad y datos maestros.
- **Consecuencias**:
  - ✅ Reducción de latencia (p95 < 50ms)
  - ✅ Menor carga en motores fuente
  - ✅ Mejor experiencia de usuario
  - ⚠️ Consistencia eventual (stale data)
  - ⚠️ Complejidad de invalidación
  - ⚠️ Costo de infraestructura de cache

### 10.5. ADR-DEP-005: Offline-First para Operaciones Críticas en Campo

- **Estado**: Aceptado
- **Contexto**: Operaciones de rescate no pueden depender de conectividad constante.
- **Decisión**: KIDŌ permite operación 100% offline con sync diferido cuando hay conectividad.
- **Consecuencias**:
  - ✅ Resiliencia ante caídas de red
  - ✅ Operación continua en campo
  - ✅ Datos protegidos localmente
  - ⚠️ Complejidad de sync y resolución de conflictos
  - ⚠️ Storage limitado en dispositivo
  - ⚠️ Requiere CRDTs para merge

### 10.6. ADR-DEP-006: API Versioning para Evolución Independiente

- **Estado**: Aceptado
- **Contexto**: Los motores evolucionan a diferente velocidad; breaking changes no pueden bloquear a otros.
- **Decisión**: Implementar versionado semántico de APIs con deprecation policy de 12 meses.
- **Consecuencias**:
  - ✅ Evolución independiente de motores
  - ✅ Backwards compatibility garantizada
  - ✅ Migración planificada
  - ⚠️ Costo de mantener múltiples versiones
  - ⚠️ Complejidad de routing
  - ⚠️ Requiere documentación clara de cambios

### 10.7. ADR-DEP-007: Contract Testing para Validación de Integraciones

- **Estado**: Aceptado
- **Contexto**: Cambios en APIs de un motor pueden romper consumidores sin detectarse en tests unitarios.
- **Decisión**: Implementar contract testing (Pact) para todas las integraciones entre motores.
- **Consecuencias**:
  - ✅ Detección temprana de breaking changes
  - ✅ Confianza en integraciones
  - ✅ Documentación viva de contratos
  - ⚠️ Overhead de mantenimiento de contratos
  - ⚠️ Requiere cultura de contract-first
  - ⚠️ Complejidad de setup inicial

---

## 11. Referencias Cruzadas

### 11.1. Documentos Relacionados en G_Gobierno_Documental

| Documento | Ubicación | Relación |
|-----------|-----------|----------|
| **03_Motor_Registry** | `00_Global/G_Gobierno_Documental/03_Motor_Registry.md` | Registro de motores |
| **04_Master_UC_Registry** | `00_Global/G_Gobierno_Documental/04_Master_UC_Registry.md` | Registro de UCs |
| **06_Master_Traceability_Matrix** | `00_Global/G_Gobierno_Documental/06_Master_Traceability_Matrix.md` | Trazabilidad de requisitos |

### 11.2. Documentos de Arquitectura de Motores

| Motor | Documento | Sección Relevante |
|-------|-----------|-------------------|
| **UMA** | `UMA_Engine_Architecture.md` | Sección 2: Fronteras y Solapamientos |
| **VITA** | `VITA_Engine_Architecture.md` | Sección 6: Integración con SHUGO |
| **KIZUSHI** | `KIZUSHI_Engine_Architecture.md` | Sección 4: APIs y Eventos Públicos |
| **KIDŌ** | `KIDO_Engine_Architecture.md` | Sección 3: Arquitectura de Sincronización |
| **TSUNAGU** | `TSUNAGU_Engine_Architecture.md` | Sección 2: Fronteras y Solapamientos |

### 11.3. Estándares y Frameworks Externos

| Estándar/Framework | Organización | URL | Aplicación |
|--------------------|--------------|-----|------------|
| **Domain-Driven Design** | Eric Evans | https://domainlanguage.com/ | Bounded contexts |
| **Microservices Patterns** | Chris Richardson | https://microservices.io/ | Integration patterns |
| **Event Sourcing** | Martin Fowler | https://martinfowler.com/eaaDev/EventSourcing.html | Event-driven architecture |
| **Circuit Breaker** | Michael Nygard | https://martinfowler.com/bliki/CircuitBreaker.html | Resilience patterns |
| **Contract Testing** | Pact Foundation | https://docs.pact.io/ | API contract validation |
| **API Versioning** | Microsoft | https://docs.microsoft.com/ | API evolution |

### 11.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **Dependency Mapping** | Structurizr, ArchiMate | Visualización de dependencias |
| **Contract Testing** | Pact, Spring Cloud Contract | API contract validation |
| **Circuit Breakers** | Resilience4j, Polly | Fault tolerance |
| **Caching** | Redis, Memcached | Performance optimization |
| **Event Streaming** | Apache Kafka, RabbitMQ | Async communication |
| **Monitoring** | Prometheus, Grafana | Integration health |
| **Documentation** | PlantUML, Mermaid | Diagram generation |

---

## 📝 Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-10 | Gastón Ruiz | Creación inicial del Cross EPIC Dependency Map con 15 EPICs, matriz de dependencias, tipos de dependencias, puntos de integración críticos, análisis de riesgos, métricas de acoplamiento, gobernanza y 7 ADRs |

---

## 📎 Anexos

- **Anexo A:** Detalle de APIs de integración (`00_Global/G_Gobierno_Documental/Integration_APIs/`)
- **Anexo B:** Contract tests por integración (`00_Global/G_Gobierno_Documental/Contract_Tests/`)
- **Anexo C:** Circuit breaker configurations (`00_Global/G_Gobierno_Documental/Circuit_Breaker_Configs/`)
- **Anexo D:** Cache strategies por motor (`00_Global/G_Gobierno_Documental/Cache_Strategies/`)
- **Anexo E:** Event schemas (`00_Global/G_Gobierno_Documental/Event_Schemas/`)
- **Anexo F:** SLA agreements por integración (`00_Global/G_Gobierno_Documental/Integration_SLAs.md`)
- **Anexo G:** Domain-Driven Design Reference (`https://domainlanguage.com/`)
- **Anexo H:** Microservices Patterns (`https://microservices.io/`)
- **Anexo I:** Event Sourcing Guide (`https://martinfowler.com/eaaDev/EventSourcing.html`)
- **Anexo J:** Circuit Breaker Pattern (`https://martinfowler.com/bliki/CircuitBreaker.html`)

---

<div align="center">
<i>疾風 — "Viento veloz" — Mapa de dependencias como pilar de arquitectura en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al proyecto HAYATE — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🗺️ Este documento contiene el mapa de dependencias cross-EPIC. Acceso obligatorio para arquitectos y tech leads.</i>
</div>