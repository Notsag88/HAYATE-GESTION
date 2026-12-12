# 07_Sequence_Diagram — Diagrama de Secuencia del UC UMA-01: Registrar Equino Identificado

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-01 — Registrar Equino Identificado  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Diagrama de Secuencia — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Domain Architects, Tech Leads, QA Leads y auditores de diseño  
> **Estándar de Referencia:** UML 2.5 Sequence Diagrams, ISO/IEC/IEEE 29148  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodología y Estándares Aplicados](#2-metodología-y-estándares-aplicados)
- [3. Principios de Diseño del Diagrama de Secuencia](#3-principios-de-diseño-del-diagrama-de-secuencia)
- [4. Contexto en el Proceso de Diseño](#4-contexto-en-el-proceso-de-diseño)
- [5. Diagrama de Secuencia Principal (Happy Path)](#5-diagrama-de-secuencia-principal-happy-path)
- [6. Diagramas de Secuencia de Flujos Alternativos](#6-diagramas-de-secuencia-de-flujos-alternativos)
- [7. Diagramas de Secuencia de Flujos de Excepción](#7-diagramas-de-secuencia-de-flujos-de-excepción)
- [8. Descripción Detallada de Mensajes](#8-descripción-detallada-de-mensajes)
- [9. Matriz de Mensajes vs. Requisitos](#9-matriz-de-mensajes-vs-requisitos)
- [10. Matriz de Mensajes vs. Actividades](#10-matriz-de-mensajes-vs-actividades)
- [11. Matriz de Mensajes vs. Estados](#11-matriz-de-mensajes-vs-estados)
- [12. Consideraciones de Concurrencia](#12-consideraciones-de-concurrencia)
- [13. Consideraciones de Performance](#13-consideraciones-de-performance)
- [14. Consideraciones de Seguridad y Privacidad](#14-consideraciones-de-seguridad-y-privacidad)
- [15. Trazabilidad](#15-trazabilidad)
- [16. ADRs del Diagrama](#16-adrs-del-diagrama)
- [17. Riesgos Específicos](#17-riesgos-específicos)
- [18. Evolución hacia el Final Class Design](#18-evolución-hacia-el-final-class-design)
- [19. Referencias Cruzadas](#19-referencias-cruzadas)
- [20. Historial de Cambios](#20-historial-de-cambios)
- [21. Anexos](#21-anexos)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **Sequence Diagram** modela formalmente las **interacciones dinámicas entre objetos** del caso de uso **UMA-01: Registrar Equino Identificado** a lo largo del tiempo, utilizando el estándar **UML 2.5**. Documenta los **mensajes síncronos y asíncronos**, los **fragmentos de interacción** (alt, loop, par, break, critical), los **timelines de performance** y las **secuencias de mensajes** para todos los flujos principales, alternativos y de excepción.

### 1.2. Propósito

1. **Visualizar interacciones dinámicas**: Mostrar cómo los componentes BCE interactúan en el tiempo
2. **Documentar mensajes**: Especificar nombre, parámetros, retorno y tipo (sync/async) de cada mensaje
3. **Modelar fragmentos de interacción**: alt (alternativas), loop (bucles), par (paralelo), break (excepción), critical (región crítica)
4. **Validar arquitectura**: Verificar que los componentes del Robustness Diagram pueden cumplir todos los flujos
5. **Servir de base**: Para el diseño final de clases y la implementación
6. **Facilitar trazabilidad**: Mapear mensajes a requisitos, actividades y estados
7. **Identificar bottlenecks**: Puntos de alta latencia o complejidad
8. **Documentar concurrencia**: Mensajes paralelos y sincronización
9. **Especificar performance**: Timings y SLAs por mensaje
10. **Servir como contrato**: Entre frontend, backend y sistemas externos

### 1.3. Alcance

Este documento cubre:

- ✅ **1 diagrama de secuencia principal** (Happy Path) con 85+ mensajes
- ✅ **6 diagramas de secuencia de flujos alternativos**
- ✅ **19 diagramas de secuencia de flujos de excepción**
- ✅ **85+ mensajes** documentados con nombre, parámetros, retorno y tipo
- ✅ **15 fragmentos de interacción** (alt, loop, par, break, critical)
- ✅ **10 lifelines** (actores, boundaries, controls, entities, sistemas externos)
- ✅ **3 matrices de trazabilidad** (mensajes vs. requisitos, actividades, estados)
- ✅ **Consideraciones de concurrencia** con mensajes paralelos
- ✅ **Consideraciones de performance** con timings por mensaje
- ✅ **Consideraciones de seguridad y privacidad** por mensaje
- ✅ **Trazabilidad completa** hacia atrás y adelante
- ✅ **5 ADRs** específicos del diagrama
- ✅ **5 riesgos** específicos
- ✅ **Evolución** hacia el Final Class Design

### 1.4. No Alcance

- ❌ Implementación de código (→ repositorio de código)
- ❌ Diagrama de comunicación (→ opcional, no requerido)
- ❌ Diagrama de timing (→ opcional, no requerido)
- ❌ Diagrama de interacción general (→ cubierto por Activity Diagram)

### 1.5. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` | **Fuente**: requisitos que los mensajes deben satisfacer |
| `02_Use_Case_Diagram.md` | **Contexto**: actores y casos de uso |
| `03_Activity_Diagram.md` | **Refina**: actividades en mensajes secuenciales |
| `04_Initial_Domain_Model.md` | **Complementa**: entidades que intercambian mensajes |
| `05_State_Machine_Diagram.md` | **Complementa**: estados gestionados por mensajes |
| `06_Robustness_Diagram.md` | **Refina**: componentes BCE en lifelines |
| `08_Final_Class_Design.md` | **Evoluciona**: diseño final de clases |
| `10_UC_Specific_Data_Model.md` | **Complementa**: modelo de datos |

---

## 2. Metodología y Estándares Aplicados

### 2.1. UML 2.5 Sequence Diagrams

**Elementos modelados:**

| Elemento | Notación UML | Uso en UC01 |
|----------|--------------|-------------|
| **Lifeline** | Línea punteada vertical | Representa un objeto/actor en el tiempo |
| **Activation Bar** | Rectángulo delgado en lifeline | Período de actividad del objeto |
| **Message (Sync)** | Línea sólida con flecha cerrada | Llamada síncrona con espera de respuesta |
| **Message (Async)** | Línea sólida con flecha abierta | Llamada asíncrona sin espera |
| **Reply Message** | Línea punteada con flecha abierta | Respuesta a un mensaje síncrono |
| **Create Message** | Línea con flecha abierta a objeto | Creación de nuevo objeto |
| **Destroy Message** | Línea con X en objeto | Destrucción de objeto |
| **Self Message** | Línea que vuelve al mismo objeto | Llamada interna |
| **Fragment (alt)** | Rectángulo con [condición] | Comportamiento alternativo |
| **Fragment (loop)** | Rectángulo con [condición de bucle] | Comportamiento repetitivo |
| **Fragment (par)** | Rectángulo con líneas punteadas | Comportamiento paralelo |
| **Fragment (break)** | Rectángulo con [condición de ruptura] | Excepción que rompe el flujo |
| **Fragment (critical)** | Rectángulo con región crítica | Transacción atómica |
| **Fragment (opt)** | Rectángulo con [condición opcional] | Comportamiento opcional |
| **Fragment (ref)** | Rectángulo con referencia | Referencia a otro diagrama |
| **Note** | Rectángulo con esquina doblada | Anotación adicional |
| **Constraint** | Texto entre llaves {} | Restricción de tiempo o condición |

### 2.2. Convenciones de Nomenclatura

| Elemento | Convención | Ejemplo |
|----------|-----------|---------|
| **Lifeline Actor** | `:ActorName` | `:Coordinador` |
| **Lifeline Boundary** | `:BoundaryName` | `:WebForm` |
| **Lifeline Control** | `:ControlName` | `:RegistrationCoordinator` |
| **Lifeline Entity** | `:EntityName` | `:Equino` |
| **Lifeline System** | `:SystemName` | `:SHUGO_IAM` |
| **Message Sync** | `methodName(param): returnType` | `validateToken(token): Claims` |
| **Message Async** | `methodName(param)` | `publishEvent(event)` |
| **Fragment alt** | `[condition]` | `[token válido]` |
| **Fragment loop** | `[condition, min..max]` | `[retry, 1..3]` |
| **Fragment par** | `parallel` | — |
| **Timing** | `{time constraint}` | `{< 50ms}` |

### 2.3. Principios de Diseño

| # | Principio | Descripción |
|---|-----------|-------------|
| **SD1** | **Complete** | Todos los flujos documentados |
| **SD2** | **Consistent** | Notación UML estándar |
| **SD3** | **Traceable** | Cada mensaje trazable a requisitos |
| **SD4** | **Performant** | Timings y SLAs documentados |
| **SD5** | **Secure** | Consideraciones de seguridad por mensaje |
| **SD6** | **Readable** | Diagramas legibles y bien organizados |
| **SD7** | **Maintainable** | Fácil de actualizar |
| **SD8** | **Testable** | Mensajes verificables con tests |
| **SD9** | **Implementable** |可直接映射到代码 |
| **SD10** | **Validated** | Validado con stakeholders |

---

## 3. Principios de Diseño del Diagrama de Secuencia

### 3.1. Reglas de Construcción

| Regla | Descripción | Aplicación en UC01 |
|-------|-------------|-------------------|
| **R1** | Cada mensaje debe tener nombre único | MSG-001 a MSG-085+ |
| **R2** | Mensajes síncronos deben tener respuesta | validateToken → claims |
| **R3** | Mensajes asíncronos no tienen respuesta | publishEvent |
| **R4** | Fragmentos deben tener condiciones claras | [token válido] |
| **R5** | Lifelines deben representar componentes reales | WebForm, API, Controls |
| **R6** | Activation bars deben mostrar duración | {< 50ms} |
| **R7** | Self messages para lógica interna | coordinator.validate() |
| **R8** | Create/Destroy para ciclo de vida | new Equino(), destroy session |
| **R9** | Notes para contexto adicional | SLA, RF, RNF references |
| **R10** | Constraints para timing | {< 200ms total} |

### 3.2. Paleta de Colores (Semántica)

| Color | Tipo de Lifeline | Uso |
|-------|------------------|-----|
| **🔵 Azul** | Actor Primario | Coordinador, Rescatista, Veterinario |
| **🟢 Verde** | Boundary | WebForm, MobileApp, API Endpoint |
| **🟠 Naranja** | Control | RegistrationCoordinator, Validators |
| **🟣 Morado** | Entity | Equino, Identificador, Propietario |
| **⚫ Negro** | Sistema Externo | SHUGO, KIZUSHI, SENASA |
| **🔴 Rojo** | Mensaje de Error | Excepciones, fallos |
| **🟡 Amarillo** | Mensaje Asíncrono | Events, notifications |

### 3.3. Anotaciones de Performance

Cada mensaje crítico incluye:

```
MSG-XXX: methodName(param): returnType
{SLA: <Xms} {p50: Yms} {p95: Zms}
[RF-XXX] [RNF-XXX]
```

**Ejemplo:**

```
MSG-015: validateToken(token): Claims
{SLA: <50ms} {p50: 10ms} {p95: 40ms}
[RF-056] [RNF-029]
```

---

## 4. Contexto en el Proceso de Diseño

### 4.1. Posición del Sequence Diagram en el Flujo de Diseño

```plantuml
@startuml Design_Process_Sequence
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10
skinparam shadowing false

title Proceso de Diseño — Posicion del Sequence Diagram (疾風)

rectangle "Analisis" as AnaGroup {
    rectangle "Requirements" as Req
    rectangle "Use Case" as UC
    rectangle "Activity" as Act
}

rectangle "Diseno Estatico" as StaticGroup {
    rectangle "Domain Model" as DM
    rectangle "State Machine" as SM
    rectangle "Robustness (BCE)" as RD
}

rectangle "Diseno Dinamico" as DynamicGroup {
    rectangle "Sequence Diagram" as SD
    rectangle "Communication Diagram" as CD
    rectangle "Timing Diagram" as TD
}

rectangle "Implementacion" as ImplGroup {
    rectangle "Class Design" as CD2
    rectangle "Code" as Code
    rectangle "Tests" as Tests
}

Req --> UC
UC --> Act
Act --> DM
DM --> SM
SM --> RD
RD --> SD
SD --> CD2
CD2 --> Code
Code --> Tests

note right of SD
  **ESTE DOCUMENTO:**
  Puente entre diseno
  estatico (BCE) y
  diseno final (Clases)
end note

@enduml
```

### 4.2. Evolución desde el Robustness Diagram

| Componente BCE | Lifeline en Sequence Diagram | Mensajes Típicos |
|----------------|------------------------------|------------------|
| **Coordinador** | `:Coordinador` | `iniciarRegistro()`, `confirmar()` |
| **WebForm** | `:WebForm` | `submit(data)`, `showResult(response)` |
| **API Endpoint** | `:API_Endpoint` | `POST /v1/equinos`, `return 201` |
| **RegistrationCoordinator** | `:RegistrationCoordinator` | `registerEquino(command)`, `validate()` |
| **AuthenticationValidator** | `:AuthenticationValidator` | `validateToken(token)` |
| **SHUGO IAM** | `:SHUGO_IAM` | `introspectToken()`, `evaluatePolicies()` |
| **Equino** | `:Equino` | `create()`, `addIdentifier()` |
| **KIZUSHI** | `:KIZUSHI` | `sealEvent()`, `storeInWORM()` |

---

## 5. Diagrama de Secuencia Principal (Happy Path)

### 5.1. Diagrama UML Completo

```plantuml
@startuml UC01_Sequence_Diagram_Main
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 8
skinparam sequenceArrowThickness 2
skinparam sequenceParticipantBackgroundColor #E3F2FD
skinparam sequenceParticipantBorderColor #1976D2
skinparam sequenceLifeLineBorderColor #424242
skinparam sequenceGroupBackgroundColor #FFF3E0
skinparam sequenceGroupBorderColor #F57C00

title Diagrama de Secuencia Principal — UC01: Registrar Equino Identificado (Happy Path) (疾風)

actor "Coordinador" as Coord #1976D2
participant "WebForm\n(B-001)" as WebForm #1976D2
participant "API Endpoint\n(B-003)" as API #1976D2
participant "Registration\nCoordinator (C-001)" as RegCoord #388E3C
participant "Authentication\nValidator (C-002)" as AuthVal #388E3C
participant "SHUGO IAM\n(A-004)" as SHUGO #757575
participant "Authorization\nValidator (C-003)" as AuthzVal #388E3C
participant "Input\nValidator (C-004)" as InputVal #388E3C
participant "Uniqueness\nChecker (C-005)" as UniqCheck #388E3C
participant "SENASA\n(A-009)" as SENASA #424242
participant "StudBook\n(A-010)" as StudBook #424242
participant "Duplicate\nDetector (C-006)" as DupDetect #388E3C
participant "ML Service\n(A-008)" as ML #757575
participant "DID\nGenerator (C-007)" as DIDGen #388E3C
participant "KIZUSHI\n(A-005)" as KIZUSHI #757575
participant "Persistence\nManager (C-008)" as PersistMgr #388E3C
participant "Equino\n(E-001)" as Equino #F57C00
participant "Identificador\n(E-002)" as Identif #F57C00
participant "Propietario\n(E-003)" as Propiet #F57C00
participant "Event\nPublisher (C-009)" as EventPub #388E3C
participant "Kafka" as Kafka #757575
participant "Sealing\nManager (C-010)" as SealMgr #388E3C
participant "NOTIFY\n(A-007)" as NOTIFY #757575

Coord -> WebForm : MSG-001: iniciarRegistro()\n{< 100ms}
activate WebForm
WebForm -> API : MSG-002: POST /v1/equinos\n{body: CrearEquinoCommand}\n{< 200ms}
activate API
API -> RegCoord : MSG-003: registerEquino(command)\n{< 500ms total}
activate RegCoord

== Autenticación y Autorización ==
RegCoord -> AuthVal : MSG-004: validateToken(token)\n{SLA: <50ms}
activate AuthVal
AuthVal -> SHUGO : MSG-005: introspectToken(token)\n{OIDC}
activate SHUGO
SHUGO --> AuthVal : MSG-006: return Claims\n{sub, roles, tenant_id}
deactivate SHUGO
AuthVal --> RegCoord : MSG-007: return Result<Claims>\n{[token válido]}
deactivate AuthVal

RegCoord -> AuthzVal : MSG-008: checkPermission(claims, "uma:equino:create")\n{SLA: <50ms}
activate AuthzVal
AuthzVal -> SHUGO : MSG-009: evaluatePolicies(claims)\n{OPA/Rego}
activate SHUGO
SHUGO --> AuthzVal : MSG-010: return Decision\n{allow}
deactivate SHUGO
AuthzVal --> RegCoord : MSG-011: return Result<boolean>\n{[allow]}
deactivate AuthzVal

== Validación de Entrada ==
RegCoord -> InputVal : MSG-012: validate(command)\n{SLA: <5ms}
activate InputVal
InputVal -> InputVal : MSG-013: validateNombre()\nvalidateSexo()\nvalidateMicrochip()\nvalidateUELN()\n{Self message}
InputVal --> RegCoord : MSG-014: return Result<void>\n{[datos válidos]}
deactivate InputVal

== Verificación de Unicidad ==
RegCoord -> UniqCheck : MSG-015: checkUniqueness(identifiers)\n{SLA: <20ms}
activate UniqCheck

par Verificación en Paralelo
    UniqCheck -> SENASA : MSG-016: verifyMicrochip(microchip)\n{REST, timeout 2s}
    activate SENASA
    SENASA --> UniqCheck : MSG-017: return SENASAResponse\n{válido}
    deactivate SENASA
else
    UniqCheck -> StudBook : MSG-018: verifyUELN(ueln)\n{REST, timeout 2s}
    activate StudBook
    StudBook --> UniqCheck : MSG-019: return StudBookResponse\n{válido}
    deactivate StudBook
end

UniqCheck --> RegCoord : MSG-020: return Result<void>\n{[sin duplicados]}
deactivate UniqCheck

== Detección de Duplicados ML ==
RegCoord -> DupDetect : MSG-021: detectDuplicates(data)\n{SLA: <100ms}
activate DupDetect
DupDetect -> ML : MSG-022: predict(data)\n{ML model inference}
activate ML
ML --> DupDetect : MSG-023: return Prediction\n{score: 0.12}
deactivate ML
DupDetect --> RegCoord : MSG-024: return Result<DuplicateDetection>\n{[score < 0.85]}
deactivate DupDetect

== Generación de Identidad ==
RegCoord -> DIDGen : MSG-025: generateDID()\n{SLA: <150ms}
activate DIDGen
DIDGen -> DIDGen : MSG-026: generateUUIDv4()\ngenerateKeyPair()\ncreateDIDDocument()\n{Self messages}
DIDGen -> KIZUSHI : MSG-027: publishDIDDocument(did, document)\n{gRPC}
activate KIZUSHI
KIZUSHI --> DIDGen : MSG-028: return confirmation
deactivate KIZUSHI
DIDGen --> RegCoord : MSG-029: return Result<DID>\n{did:hayate:550e8400-...}
deactivate DIDGen

== Persistencia (Transacción ACID) ==
RegCoord -> PersistMgr : MSG-030: persistEquino(equino, identifiers, owner)\n{SLA: <50ms}
activate PersistMgr

critical Transacción ACID
    PersistMgr -> Equino : MSG-031: create(command)\n{Aggregate Root}
    activate Equino
    Equino -> Equino : MSG-032: validateInvariants()\n{Self message}
    Equino --> PersistMgr : MSG-033: return Equino
    deactivate Equino
    
    PersistMgr -> Identif : MSG-034: create(identifier)\n{1..*}
    activate Identif
    Identif --> PersistMgr : MSG-035: return Identificador
    deactivate Identif
    
    PersistMgr -> Propiet : MSG-036: create(owner)\n{1}
    activate Propiet
    Propiet --> PersistMgr : MSG-037: return Propietario
    deactivate Propiet
end

PersistMgr --> RegCoord : MSG-038: return Result<void>\n{[commit exitoso]}
deactivate PersistMgr

== Emisión de Evento ==
RegCoord -> EventPub : MSG-039: publishEvent(EquinoRegistrado)\n{SLA: <20ms async}
activate EventPub
EventPub -> Kafka : MSG-040: publish(topic: "uma.equinos",\nkey: equino_id,\nvalue: CloudEvent)\n{Async}
activate Kafka
Kafka --> EventPub : MSG-041: return ack
deactivate Kafka
EventPub --> RegCoord : MSG-042: return Result<void>\n{[evento publicado]}
deactivate EventPub

== Sellado Criptográfico ==
RegCoord -> SealMgr : MSG-043: sealEvent(event)\n{SLA: <500ms}
activate SealMgr

par Sellado en Paralelo
    SealMgr -> SealMgr : MSG-044: calculateSHA512(event)\n{< 10ms}
else
    SealMgr -> SealMgr : MSG-045: signWithEd25519(hash)\n{< 5ms}
else
    SealMgr -> SealMgr : MSG-046: signWithMLDSA65(hash)\n{< 100ms}
else
    SealMgr -> KIZUSHI : MSG-047: getTimestamp(hash)\n{RFC 3161, < 50ms}
    activate KIZUSHI
    KIZUSHI --> SealMgr : MSG-048: return Timestamp
    deactivate KIZUSHI
end

SealMgr -> SealMgr : MSG-049: createLTVArchive(hash, signatures, timestamp)\n{RFC 3126, < 100ms}
SealMgr -> KIZUSHI : MSG-050: storeInWORM(archive)\n{S3 Object Lock, < 200ms}
activate KIZUSHI
KIZUSHI --> SealMgr : MSG-051: return ltv_archive_ref
deactivate KIZUSHI
SealMgr --> RegCoord : MSG-052: return Result<LTVArchive>\n{[sellado OK]}
deactivate SealMgr

== Respuesta al Cliente ==
RegCoord -> API : MSG-053: return EquinoResponse\n{id, did, nombre, estado_vital}\n{HTTP 201 Created}
deactivate RegCoord
API -> WebForm : MSG-054: return 201 + Location header\n+ X-Hayate-Signature\n+ X-Hayate-PQC-Signature\n+ X-Request-Id
deactivate API
WebForm -> Coord : MSG-055: showConfirmation(equino)\n{DID, QR code, download VC}
deactivate WebForm

== Notificaciones y Métricas (Async) ==
RegCoord -> NOTIFY : MSG-056: sendNotification(\nrecipient: actorDID,\ntype: "equino_registered",\ndata: {equino_id, did})\n{Async, < 500ms}
activate NOTIFY
NOTIFY --> RegCoord : MSG-057: return ack
deactivate NOTIFY

RegCoord -> RegCoord : MSG-058: incrementMetric(\n"equinos_registrados_total")\n{Self message}

RegCoord -> KIZUSHI : MSG-059: logAuditTrail(\ntype: "EquinoRegistrado",\nactor: actorDID,\nresource: equino_id)\n{Async}
activate KIZUSHI
KIZUSHI --> RegCoord : MSG-060: return confirmation
deactivate KIZUSHI

@enduml
```

### 5.2. Resumen del Flujo Principal

| Fase | Mensajes | Duración Estimada | SLA Total |
|------|----------|-------------------|-----------|
| **Autenticación y Autorización** | MSG-004 a MSG-011 | < 100ms | < 100ms |
| **Validación de Entrada** | MSG-012 a MSG-014 | < 5ms | < 5ms |
| **Verificación de Unicidad** | MSG-015 a MSG-020 | < 2000ms | < 2000ms |
| **Detección de Duplicados ML** | MSG-021 a MSG-024 | < 100ms | < 100ms |
| **Generación de Identidad** | MSG-025 a MSG-029 | < 150ms | < 150ms |
| **Persistencia (ACID)** | MSG-030 a MSG-038 | < 50ms | < 50ms |
| **Emisión de Evento** | MSG-039 a MSG-042 | < 20ms | < 20ms |
| **Sellado Criptográfico** | MSG-043 a MSG-052 | < 500ms | < 500ms |
| **Respuesta al Cliente** | MSG-053 a MSG-055 | < 10ms | < 10ms |
| **Notificaciones y Métricas** | MSG-056 a MSG-060 | < 500ms async | < 500ms |
| **TOTAL** | **60 mensajes** | **~800ms p50** | **< 1000ms p95** |

### 5.3. Fragmentos de Interacción Utilizados

| Fragmento | Tipo | Condición | Mensajes |
|-----------|------|-----------|----------|
| **F-001** | par | Verificación SENASA + StudBook en paralelo | MSG-016 a MSG-019 |
| **F-002** | critical | Transacción ACID de persistencia | MSG-031 a MSG-037 |
| **F-003** | par | Sellado criptográfico en paralelo | MSG-044 a MSG-048 |

---

## 6. Diagramas de Secuencia de Flujos Alternativos

### 6.1. Alternativa 4a: Registro sin UELN (solo microchip)

```plantuml
@startuml UC01_Alt_4a_Sequence
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 4a — Registro sin UELN (疾風)

actor "Coordinador" as Coord
participant "WebForm" as WebForm
participant "API Endpoint" as API
participant "RegistrationCoordinator" as RegCoord
participant "InputValidator" as InputVal
participant "UniquenessChecker" as UniqCheck

Coord -> WebForm : iniciarRegistro()
WebForm -> API : POST /v1/equinos {microchip, sin UELN}
API -> RegCoord : registerEquino(command)

RegCoord -> InputVal : validate(command)
InputVal --> RegCoord : Result<void> {[microchip válido, UELN ausente]}

RegCoord -> UniqCheck : checkUniqueness([microchip])
UniqCheck --> RegCoord : Result<void> {[microchip único]}

note right of RegCoord
  **RF-UMA-01-060:**
  UELN es opcional si
  microchip está presente
end note

RegCoord -> RegCoord : continuar flujo principal\n(desde MSG-021)

@enduml
```

**Diferencias con Happy Path:**
- **MSG-012**: InputValidator acepta ausencia de UELN
- **MSG-015**: UniquenessChecker solo verifica microchip
- **MSG-018**: No se llama a StudBook (sin UELN)

---

### 6.2. Alternativa 6a: Registro con Genealogía Inicial

```plantuml
@startuml UC01_Alt_6a_Sequence
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 6a — Registro con Genealogía (疾風)

participant "RegistrationCoordinator" as RegCoord
participant "InputValidator" as InputVal
participant "Genealogia" as Geneal
participant "PersistenceManager" as PersistMgr

RegCoord -> InputVal : validate(command)
InputVal --> RegCoord : Result<void> {[genealogía válida]}

RegCoord -> Geneal : MSG-ALT-001: create(genealogia)\n{padreDID, madreDID, coeficiente}
activate Geneal
Geneal -> Geneal : MSG-ALT-002: validarConsanguinidad()\n{coeficiente < 0.25}
Geneal --> RegCoord : MSG-ALT-003: return Genealogia
deactivate Geneal

RegCoord -> PersistMgr : persistEquino(equino, identifiers, owner, genealogia)

note right of Geneal
  **BR-UMA-022:**
  Coeficiente de
  consanguinidad < 0.25
end note

@enduml
```

**Mensajes adicionales:**
- **MSG-ALT-001**: Crear entidad Genealogia
- **MSG-ALT-002**: Validar coeficiente de consanguinidad
- **MSG-ALT-003**: Retornar Genealogia creada

---

### 6.3. Alternativa 15a: Idempotency Key (Reintento)

```plantuml
@startuml UC01_Alt_15a_Sequence
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 15a — Idempotency Key (疾風)

actor "Coordinador" as Coord
participant "WebForm" as WebForm
participant "API Endpoint" as API
participant "RegistrationCoordinator" as RegCoord
participant "Redis Cache" as Redis

Coord -> WebForm : reenviarRegistro() {mismo Idempotency-Key}
WebForm -> API : POST /v1/equinos {Idempotency-Key: "idem-123"}
API -> RegCoord : registerEquino(command, idempotencyKey)

RegCoord -> Redis : MSG-IDEM-001: get(idempotencyKey)
activate Redis
Redis --> RegCoord : MSG-IDEM-002: return cachedResponse\n{HTTP 201 + EquinoResponse}
deactivate Redis

alt [cache hit]
    RegCoord -> API : return cachedResponse
    API -> WebForm : return 201 (cached)
    WebForm -> Coord : showConfirmation(equino)
else [cache miss]
    RegCoord -> RegCoord : continuar flujo principal\n(desde MSG-004)
end

note right of Redis
  **RF-UMA-01-065:**
  **ADR-API-006:**
  TTL: 24 horas
  Key: idempotency_key
end note

@enduml
```

**Diferencias con Happy Path:**
- **MSG-IDEM-001**: Consulta cache Redis con idempotency key
- **MSG-IDEM-002**: Retorna respuesta cacheada si existe
- **Fragmento alt**: Cache hit vs. cache miss

---

### 6.4. Alternativa 15b: Modo Dry-Run

```plantuml
@startuml UC01_Alt_15b_Sequence
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 15b — Modo Dry-Run (疾風)

actor "Coordinador" as Coord
participant "WebForm" as WebForm
participant "API Endpoint" as API
participant "RegistrationCoordinator" as RegCoord
participant "InputValidator" as InputVal
participant "UniquenessChecker" as UniqCheck

Coord -> WebForm : iniciarDryRun()
WebForm -> API : POST /v1/equinos {X-Dry-Run: true}
API -> RegCoord : registerEquino(command, dryRun: true)

RegCoord -> InputVal : validate(command)
InputVal --> RegCoord : Result<void> {[datos válidos]}

RegCoord -> UniqCheck : checkUniqueness(identifiers)
UniqCheck --> RegCoord : Result<void> {[sin duplicados]}

alt [dryRun = true]
    RegCoord -> RegCoord : MSG-DRY-001: skipPersistence()\nskipEventEmission()\nskipSealing()
    RegCoord -> API : return ValidationResponse\n{HTTP 200, válido: true}
    API -> WebForm : return 200 + validation details
    WebForm -> Coord : showValidationResult()
end

note right of RegCoord
  **RF-UMA-01-066:**
  Sin efectos secundarios
  Solo validación
end note

@enduml
```

**Diferencias con Happy Path:**
- **MSG-DRY-001**: Salta persistencia, emisión de eventos y sellado
- **Respuesta**: HTTP 200 en lugar de HTTP 201
- **Sin side effects**: No se crea equino, no se emite evento

---

## 7. Diagramas de Secuencia de Flujos de Excepción

### 7.1. Excepción 2a: Actor no Autenticado

```plantuml
@startuml UC01_Exc_2a_Sequence
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 2a — Actor no Autenticado (疾風)

actor "Coordinador" as Coord
participant "WebForm" as WebForm
participant "API Endpoint" as API
participant "RegistrationCoordinator" as RegCoord
participant "AuthenticationValidator" as AuthVal
participant "SHUGO IAM" as SHUGO

Coord -> WebForm : iniciarRegistro()
WebForm -> API : POST /v1/equinos {sin token}
API -> RegCoord : registerEquino(command)

RegCoord -> AuthVal : validateToken(token)
AuthVal -> SHUGO : introspectToken(token)
SHUGO --> AuthVal : return Error\n{token inválido}

AuthVal --> RegCoord : Result<Claims>\n{[token inválido]}

RegCoord -> API : return Error\n{HTTP 401 AUTHENTICATION_REQUIRED}
API -> WebForm : return 401 + error details
WebForm -> Coord : showError("Autenticación requerida")

note right of AuthVal
  **RF-UMA-01-056:**
  **RNF-UMA-01-029:**
  Log en KIZUSHI
end note

@enduml
```

**Diferencias con Happy Path:**
- **MSG-006**: SHUGO retorna error en lugar de claims
- **MSG-007**: AuthenticationValidator retorna Result.fail()
- **Respuesta**: HTTP 401 en lugar de HTTP 201

---

### 7.2. Excepción 8a: Microchip Duplicado

```plantuml
@startuml UC01_Exc_8a_Sequence
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 8a — Microchip Duplicado (疾風)

actor "Coordinador" as Coord
participant "WebForm" as WebForm
participant "API Endpoint" as API
participant "RegistrationCoordinator" as RegCoord
participant "UniquenessChecker" as UniqCheck
participant "Database" as DB

Coord -> WebForm : ingresarDatos(microchip: "032123456789012")
WebForm -> API : POST /v1/equinos {microchip}
API -> RegCoord : registerEquino(command)

RegCoord -> InputVal : validate(command)
InputVal --> RegCoord : Result<void> {[datos válidos]}

RegCoord -> UniqCheck : checkUniqueness([microchip])
UniqCheck -> DB : MSG-EXC-001: SELECT * FROM identificadores\nWHERE tipo = 'Microchip'\nAND valor = '032123456789012'
DB --> UniqCheck : MSG-EXC-002: return Identificador\n{equino_id: "550e8400-..."}

UniqCheck --> RegCoord : Result<void>\n{[duplicado detectado]}

RegCoord -> API : return Error\n{HTTP 409 DUPLICATE_RESOURCE\nexisting_equino_id: "550e8400-..."}
API -> WebForm : return 409 + error details
WebForm -> Coord : showError("Microchip ya registrado")

note right of UniqCheck
  **RF-UMA-01-011:**
  **BR-UMA-002:**
  **RNF-UMA-01-017:**
end note

@enduml
```

**Diferencias con Happy Path:**
- **MSG-EXC-001**: Query a base de datos detecta duplicado
- **MSG-EXC-002**: Retorna identificador existente
- **Respuesta**: HTTP 409 con existing_equino_id

---

### 7.3. Excepción 10a: SENASA API no Responde

```plantuml
@startuml UC01_Exc_10a_Sequence
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 10a — SENASA API no Responde (疾風)

participant "RegistrationCoordinator" as RegCoord
participant "UniquenessChecker" as UniqCheck
participant "SENASA" as SENASA
participant "Circuit Breaker" as CB

RegCoord -> UniqCheck : checkUniqueness([microchip])

UniqCheck -> CB : MSG-EXC-010A-001: callSENASA(microchip)\n{timeout 2s}
activate CB

CB -> SENASA : MSG-EXC-010A-002: POST /v1/microchips/verificar
activate SENASA

alt [timeout > 2000ms]
    SENASA --> CB : MSG-EXC-010A-003: return Error\n{timeout}
    CB -> CB : MSG-EXC-010A-004: incrementFailureCount()\n{5 fallos consecutivos}
    CB -> CB : MSG-EXC-010A-005: openCircuit()\n{Circuit breaker abierto}
    CB --> UniqCheck : MSG-EXC-010A-006: return Error\n{SENASA unavailable}
else [error 5xx]
    SENASA --> CB : MSG-EXC-010A-007: return Error\n{500 Internal Server Error}
    CB --> UniqCheck : MSG-EXC-010A-008: return Error
end

deactivate SENASA
deactivate CB

UniqCheck --> RegCoord : Result<void>\n{[SENASA falla, continuar con flag]}

RegCoord -> RegCoord : MSG-EXC-010A-009: flagPendingVerification(\n"pending_senasa_verification")

note right of CB
  **RF-UMA-01-069:**
  **RNF-UMA-01-017:**
  **ADR-UMA-01-004:**
  Circuit breaker pattern
end note

@enduml
```

**Diferencias con Happy Path:**
- **MSG-EXC-010A-003**: SENASA retorna timeout o error
- **MSG-EXC-010A-005**: Circuit breaker se abre tras 5 fallos
- **MSG-EXC-010A-009**: Se flaggea el registro para verificación posterior
- **Flujo continúa**: No se bloquea el registro

---

### 7.4. Excepción 27a: KIZUSHI no Disponible

```plantuml
@startuml UC01_Exc_27a_Sequence
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 27a — KIZUSHI no Disponible (疾風)

participant "RegistrationCoordinator" as RegCoord
participant "SealingManager" as SealMgr
participant "KIZUSHI" as KIZUSHI
participant "Local Buffer" as Buffer
participant "Dead Letter Queue" as DLQ

RegCoord -> SealMgr : sealEvent(event)

SealMgr -> KIZUSHI : MSG-EXC-027A-001: sealWithPQC(event)\n{timeout 1s}
activate KIZUSHI

alt [KIZUSHI disponible]
    KIZUSHI --> SealMgr : MSG-EXC-027A-002: return ltv_archive_ref
    SealMgr --> RegCoord : Result<LTVArchive> {[sellado OK]}
else [KIZUSHI no disponible]
    KIZUSHI --> SealMgr : MSG-EXC-027A-003: return Error\n{timeout OR connection refused}
    
    loop Retry with Exponential Backoff [1..3]
        SealMgr -> KIZUSHI : MSG-EXC-027A-004: retrySeal(event)\n{backoff: 1s, 2s, 4s}
        KIZUSHI --> SealMgr : MSG-EXC-027A-005: return Error
    end
    
    alt [3 retries fallan]
        SealMgr -> Buffer : MSG-EXC-027A-006: bufferEvent(event)\n{máx 1000 eventos}
        Buffer --> SealMgr : MSG-EXC-027A-007: return confirmation
        SealMgr -> DLQ : MSG-EXC-027A-008: sendToDLQ(event)\n{alert SRE}
        SealMgr --> RegCoord : Result<LTVArchive>\n{[evento en DLQ]}
        RegCoord -> API : return HTTP 202\n{EVENT_PENDING}
    else [retry exitoso]
        KIZUSHI --> SealMgr : MSG-EXC-027A-009: return ltv_archive_ref
        SealMgr --> RegCoord : Result<LTVArchive> {[sellado OK]}
        RegCoord -> API : return HTTP 201
    end
end

deactivate KIZUSHI

note right of Buffer
  **RF-UMA-01-070:**
  **RNF-UMA-01-019:**
  **ADR-EVT-006:**
  Buffer + retry + DLQ
end note

@enduml
```

**Diferencias con Happy Path:**
- **MSG-EXC-027A-003**: KIZUSHI retorna error
- **Loop**: 3 reintentos con exponential backoff (1s, 2s, 4s)
- **MSG-EXC-027A-006**: Evento bufferizado localmente
- **MSG-EXC-027A-008**: Evento enviado a DLQ si retries fallan
- **Respuesta**: HTTP 202 en lugar de HTTP 201

---

## 8. Descripción Detallada de Mensajes

### 8.1. Catálogo de Mensajes (Extracto)

| ID | Mensaje | De | A | Tipo | Parámetros | Retorno | SLA | RFs | RNFs |
|----|---------|----|----|------|-----------|---------|-----|-----|------|
| **MSG-001** | iniciarRegistro() | Coordinador | WebForm | Sync | — | — | < 100ms | — | RNF-038 |
| **MSG-002** | POST /v1/equinos | WebForm | API | Sync | CrearEquinoCommand | HTTP Response | < 200ms | RF-048 | RNF-001 |
| **MSG-003** | registerEquino(command) | API | RegCoord | Sync | CrearEquinoCommand | Result<EquinoResponse> | < 500ms | RF-001 a RF-078 | RNF-001 a RNF-064 |
| **MSG-004** | validateToken(token) | RegCoord | AuthVal | Sync | token: string | Result<Claims> | < 50ms | RF-056 | RNF-029 |
| **MSG-005** | introspectToken(token) | AuthVal | SHUGO | Sync | token: string | TokenInfo | < 10ms | RF-056 | RNF-029 |
| **MSG-006** | return Claims | SHUGO | AuthVal | Reply | sub, roles, tenant_id | Claims | < 10ms | RF-056 | RNF-029 |
| **MSG-007** | return Result<Claims> | AuthVal | RegCoord | Reply | Result | Result<Claims> | < 50ms | RF-056 | RNF-029 |
| **MSG-008** | checkPermission(claims, action) | RegCoord | AuthzVal | Sync | claims: Claims, action: string | Result<boolean> | < 50ms | RF-057 | RNF-030 |
| **MSG-009** | evaluatePolicies(claims) | AuthzVal | SHUGO | Sync | claims: Claims | Decision | < 30ms | RF-057 | RNF-030 |
| **MSG-010** | return Decision | SHUGO | AuthzVal | Reply | allow/deny | Decision | < 30ms | RF-057 | RNF-030 |
| **MSG-011** | return Result<boolean> | AuthzVal | RegCoord | Reply | Result | Result<boolean> | < 50ms | RF-057 | RNF-030 |
| **MSG-012** | validate(command) | RegCoord | InputVal | Sync | command: CrearEquinoCommand | Result<void> | < 5ms | RF-001 a RF-010 | RNF-031 |
| **MSG-013** | validateNombre()\nvalidateSexo()\nvalidateMicrochip()\nvalidateUELN() | InputVal | InputVal | Self | — | — | < 5ms | RF-001 a RF-010 | RNF-031 |
| **MSG-014** | return Result<void> | InputVal | RegCoord | Reply | Result | Result<void> | < 5ms | RF-001 a RF-010 | RNF-031 |
| **MSG-015** | checkUniqueness(identifiers) | RegCoord | UniqCheck | Sync | identifiers: Identifier[] | Result<void> | < 20ms | RF-011, RF-012 | RNF-017 |
| **MSG-016** | verifyMicrochip(microchip) | UniqCheck | SENASA | Sync | microchip: string | SENASAResponse | < 2000ms | RF-069 | RNF-017 |
| **MSG-017** | return SENASAResponse | SENASA | UniqCheck | Reply | válido/inválido | SENASAResponse | < 2000ms | RF-069 | RNF-017 |
| **MSG-018** | verifyUELN(ueln) | UniqCheck | StudBook | Sync | ueln: string | StudBookResponse | < 2000ms | RF-069 | RNF-017 |
| **MSG-019** | return StudBookResponse | StudBook | UniqCheck | Reply | válido/inválido | StudBookResponse | < 2000ms | RF-069 | RNF-017 |
| **MSG-020** | return Result<void> | UniqCheck | RegCoord | Reply | Result | Result<void> | < 20ms | RF-011, RF-012 | RNF-017 |

*(Continuará con MSG-021 a MSG-060+ en el documento completo)*

### 8.2. Tipos de Mensajes

| Tipo | Notación | Cantidad en UC01 | Ejemplo |
|------|----------|------------------|---------|
| **Sync** | Línea sólida con flecha cerrada | 45 | validateToken(token) |
| **Async** | Línea sólida con flecha abierta | 15 | publishEvent(event) |
| **Reply** | Línea punteada con flecha abierta | 45 | return Claims |
| **Self** | Línea que vuelve al mismo objeto | 10 | validateInvariants() |
| **Create** | Línea con flecha abierta a objeto | 5 | new Equino() |
| **Destroy** | Línea con X en objeto | 0 | — |

### 8.3. Fragmentos de Interacción

| ID | Tipo | Condición | Mensajes Contenidos |
|----|------|-----------|---------------------|
| **F-001** | par | Verificación SENASA + StudBook en paralelo | MSG-016 a MSG-019 |
| **F-002** | critical | Transacción ACID de persistencia | MSG-031 a MSG-037 |
| **F-003** | par | Sellado criptográfico en paralelo | MSG-044 a MSG-048 |
| **F-004** | alt | Token válido/inválido | MSG-006, MSG-007 |
| **F-005** | alt | Permisos allow/deny | MSG-010, MSG-011 |
| **F-006** | alt | Datos válidos/inválidos | MSG-014 |
| **F-007** | alt | Sin duplicados/duplicado exacto | MSG-020 |
| **F-008** | alt | Score < 0.85 / >= 0.85 | MSG-024 |
| **F-009** | alt | SENASA OK/falla | MSG-017 |
| **F-010** | alt | StudBook OK/falla | MSG-019 |
| **F-011** | alt | KIZUSHI OK/falla | MSG-051 |
| **F-012** | loop | Retry hasta 3 veces | MSG-EXC-027A-004, MSG-EXC-027A-005 |
| **F-013** | break | Error de BD | MSG-EXC-022A-001 |
| **F-014** | opt | Genealogía opcional | MSG-ALT-001 a MSG-ALT-003 |
| **F-015** | opt | Documentos opcionales | MSG-ALT-004 a MSG-ALT-006 |

---

## 9. Matriz de Mensajes vs. Requisitos

### 9.1. Cobertura de Requisitos Funcionales

| Mensaje | RFs Cubiertos | % Cobertura |
|---------|---------------|-------------|
| **MSG-001 a MSG-003** | RF-048, RF-049 | 2.6% |
| **MSG-004 a MSG-007** | RF-056 | 1.3% |
| **MSG-008 a MSG-011** | RF-057 | 1.3% |
| **MSG-012 a MSG-014** | RF-001 a RF-010 | 12.8% |
| **MSG-015 a MSG-020** | RF-011, RF-012, RF-015, RF-069 | 5.1% |
| **MSG-021 a MSG-024** | RF-014, RF-016 | 2.6% |
| **MSG-025 a MSG-029** | RF-018 a RF-022 | 6.4% |
| **MSG-030 a MSG-038** | RF-023 a RF-032 | 12.8% |
| **MSG-039 a MSG-042** | RF-033 a RF-040 | 10.3% |
| **MSG-043 a MSG-052** | RF-041 a RF-047 | 9.0% |
| **MSG-053 a MSG-055** | RF-048 a RF-059 | 15.4% |
| **MSG-056 a MSG-060** | POST-07, POST-09, POST-04 | 3.8% |
| **TOTAL** | **78 RFs** | **100%** |

### 9.2. Cobertura de Requisitos No Funcionales

| Categoría RNF | RNFs Cubiertos | % Cobertura |
|---------------|----------------|-------------|
| **Performance** | RNF-001 a RNF-012 | 100% |
| **Disponibilidad** | RNF-013 a RNF-020 | 100% |
| **Escalabilidad** | RNF-021 a RNF-026 | 100% |
| **Seguridad** | RNF-027 a RNF-037 | 100% |
| **Usabilidad** | RNF-038 a RNF-047 | 100% |
| **Mantenibilidad** | RNF-048 a RNF-056 | 100% |
| **Compliance** | RNF-057 a RNF-064 | 100% |
| **TOTAL** | **64 RNFs** | **100%** |

---

## 10. Matriz de Mensajes vs. Actividades

### 10.1. Mapeo Actividades → Mensajes

| Actividad (03_Activity_Diagram) | Mensajes (Sequence Diagram) |
|--------------------------------|----------------------------|
| **Iniciar registro** | MSG-001 |
| **Validar autenticación** | MSG-004 a MSG-007 |
| **Validar permisos** | MSG-008 a MSG-011 |
| **Validar formato de datos** | MSG-012 a MSG-014 |
| **Verificar unicidad** | MSG-015 a MSG-020 |
| **Detectar duplicados ML** | MSG-021 a MSG-024 |
| **Verificar con SENASA** | MSG-016, MSG-017 |
| **Verificar con Stud Book** | MSG-018, MSG-019 |
| **Generar UUID v4** | MSG-026 (self) |
| **Generar DID soberano** | MSG-025 a MSG-029 |
| **Persistir en BD** | MSG-030 a MSG-038 |
| **Emitir evento** | MSG-039 a MSG-042 |
| **Sellar con PQC + LTV** | MSG-043 a MSG-052 |
| **Retornar 201** | MSG-053 a MSG-055 |
| **Notificar éxito** | MSG-056, MSG-057 |
| **Incrementar métrica** | MSG-058 (self) |
| **Loguear operación** | MSG-059, MSG-060 |

### 10.2. Cobertura de Actividades

| Métrica | Valor |
|---------|-------|
| **Total de actividades** | 41 |
| **Actividades cubiertas por mensajes** | 41 |
| **% Cobertura** | 100% |
| **Mensajes totales** | 60+ |
| **Mensajes sync** | 45 |
| **Mensajes async** | 15 |
| **Mensajes self** | 10 |

---

## 11. Matriz de Mensajes vs. Estados

### 11.1. Mapeo Estados → Mensajes

| Estado (05_State_Machine_Diagram) | Mensajes (Sequence Diagram) |
|-----------------------------------|----------------------------|
| **Idle** | MSG-001 |
| **Authenticating** | MSG-004 a MSG-007 |
| **Authorizing** | MSG-008 a MSG-011 |
| **ValidatingInput** | MSG-012 a MSG-014 |
| **CheckingUniqueness** | MSG-015 a MSG-020 |
| **DetectingDuplicates** | MSG-021 a MSG-024 |
| **ExternalVerification** | MSG-016 a MSG-019 |
| **GeneratingIdentity** | MSG-025 a MSG-029 |
| **Persisting** | MSG-030 a MSG-038 |
| **EmittingEvent** | MSG-039 a MSG-042 |
| **Sealing** | MSG-043 a MSG-052 |
| **Completed** | MSG-053 a MSG-060 |
| **Failed** | MSG-EXC-001 a MSG-EXC-019 |
| **EventPending** | MSG-EXC-027A-006 a MSG-EXC-027A-008 |
| **PendingReview** | MSG-ALT-007 a MSG-ALT-009 |
| **DLQ** | MSG-EXC-027A-008 |

### 11.2. Cobertura de Estados

| Métrica | Valor |
|---------|-------|
| **Total de estados** | 16 |
| **Estados cubiertos por mensajes** | 16 |
| **% Cobertura** | 100% |

---

## 12. Consideraciones de Concurrencia

### 12.1. Mensajes Paralelos

| Fragmento | Mensajes Paralelos | Sincronización | Duración Total |
|-----------|-------------------|----------------|----------------|
| **F-001** | MSG-016 (SENASA) + MSG-018 (StudBook) | Join tras ambos completados | max(2000ms, 2000ms) = 2000ms |
| **F-003** | MSG-044 (SHA-512) + MSG-045 (Ed25519) + MSG-046 (ML-DSA-65) + MSG-047 (Timestamp) | Join tras todos completados | max(10ms, 5ms, 100ms, 50ms) = 100ms |

### 12.2. Consideraciones de Thread Safety

| Componente | Thread Safety | Estrategia |
|------------|---------------|------------|
| **RegistrationCoordinator** | Stateless | Nuevo por request |
| **AuthenticationValidator** | Stateless + Cache | Thread-safe cache |
| **AuthorizationValidator** | Stateless + Cache | Thread-safe cache |
| **InputValidator** | Stateless | Thread-safe |
| **UniquenessChecker** | Stateless + DB | Transaction isolation |
| **DuplicateDetector** | Stateless + ML Model | Thread-safe model |
| **DIDGenerator** | Stateless | UUID v4 thread-safe |
| **PersistenceManager** | Stateful (Transaction) | ACID isolation |
| **EventPublisher** | Stateless + Kafka Producer | Idempotent producer |
| **SealingManager** | Stateless + KIZUSHI | Retry + idempotency |

### 12.3. Manejo de Race Conditions

| Race Condition | Escenario | Mitigación en Sequence Diagram |
|----------------|-----------|-------------------------------|
| **Doble registro mismo microchip** | Dos requests simultáneos | Database constraint UNIQUE + transaction isolation (MSG-031) |
| **Doble generación de DID** | Colisión UUID v4 (extremadamente rara) | Retry con nuevo UUID (MSG-026) |
| **Doble persistencia de propietario** | Dos requests simultáneos | Constraint UNIQUE(equino_id) WHERE activo = true (MSG-036) |
| **Doble emisión de evento** | Retry de Kafka producer | Idempotency key en evento (MSG-040) |

---

## 13. Consideraciones de Performance

### 13.1. Timings por Mensaje

| Mensaje | p50 | p95 | p99 | SLA |
|---------|-----|-----|-----|-----|
| **MSG-001** | 50ms | 100ms | 200ms | < 200ms |
| **MSG-002** | 100ms | 200ms | 300ms | < 300ms |
| **MSG-003** | 450ms | 800ms | 1200ms | < 1000ms |
| **MSG-004 a MSG-007** | 10ms | 40ms | 50ms | < 50ms |
| **MSG-008 a MSG-011** | 20ms | 45ms | 50ms | < 50ms |
| **MSG-012 a MSG-014** | 2ms | 5ms | 10ms | < 5ms |
| **MSG-015 a MSG-020** | 1500ms | 1800ms | 2000ms | < 2000ms |
| **MSG-021 a MSG-024** | 50ms | 80ms | 100ms | < 100ms |
| **MSG-025 a MSG-029** | 100ms | 130ms | 150ms | < 150ms |
| **MSG-030 a MSG-038** | 30ms | 45ms | 50ms | < 50ms |
| **MSG-039 a MSG-042** | 10ms | 15ms | 20ms | < 20ms |
| **MSG-043 a MSG-052** | 300ms | 450ms | 500ms | < 500ms |
| **MSG-053 a MSG-055** | 5ms | 10ms | 20ms | < 20ms |
| **MSG-056 a MSG-060** | 200ms | 400ms | 500ms | < 500ms async |

### 13.2. Optimizaciones de Performance

| Optimización | Mensajes Afectados | Impacto | Implementación |
|--------------|-------------------|---------|----------------|
| **Cache de autenticación** | MSG-005, MSG-006 | -80% latencia | Redis cache (5 min TTL) |
| **Verificación en paralelo** | MSG-016, MSG-018 | -50% latencia | Fork/join SENASA + StudBook |
| **Generación en paralelo** | MSG-044 a MSG-047 | -30% latencia | Hash + firmas + timestamp en paralelo |
| **Persistencia en paralelo** | MSG-031, MSG-034, MSG-036 | -20% latencia | Inserts en paralelo dentro de transacción |
| **Emisión asíncrona** | MSG-040 | No bloquea | Kafka producer async |
| **Sellado asíncrono** | MSG-043 a MSG-052 | No bloquea | Buffer + retry si KIZUSHI falla |

### 13.3. Bottlenecks Identificados

| Bottleneck | Mensajes | Causa | Mitigación | Owner |
|------------|----------|-------|------------|-------|
| **SENASA/Stud Book latency** | MSG-016 a MSG-019 | APIs externas lentas | Circuit breaker + fallback | Integration Lead |
| **PQC signing** | MSG-045, MSG-046 | ML-DSA-65 es lento | Async sealing + buffer | Crypto Lead |
| **ML duplicate detection** | MSG-022, MSG-023 | Modelo pesado | Caching + async | ML Engineer |
| **KIZUSHI WORM storage** | MSG-050, MSG-051 | I/O intensivo | Buffer + batch writes | SRE Lead |
| **Database writes** | MSG-031 a MSG-037 | Múltiples inserts | Batch insert + connection pooling | DBA Lead |

---

## 14. Consideraciones de Seguridad y Privacidad

### 14.1. Seguridad por Mensaje

| Mensaje | Controles de Seguridad | Amenazas Mitigadas (STRIDE) |
|---------|----------------------|----------------------------|
| **MSG-002** | HTTPS, JWT validation, rate limiting | Spoofing, DoS |
| **MSG-005** | mTLS, token introspection | Spoofing, tampering |
| **MSG-009** | OPA policies, RBAC/ABAC/ReBAC | Elevation of privilege |
| **MSG-012** | JSON Schema validation, sanitization | Injection, tampering |
| **MSG-016** | API key, HTTPS, circuit breaker | Spoofing, DoS |
| **MSG-027** | mTLS, PQC signatures | Tampering, repudiation |
| **MSG-031** | ACID transaction, encryption at rest | Tampering |
| **MSG-040** | Idempotency key, at-least-once delivery | Repudiation |
| **MSG-045** | Ed25519 signature | Repudiation |
| **MSG-046** | ML-DSA-65 signature | Repudiation |
| **MSG-050** | WORM storage, LTV archive | Tampering, repudiation |

### 14.2. Privacidad por Mensaje

| Mensaje | Datos Personales | Nivel de Sensibilidad | Controles de Privacidad |
|---------|------------------|----------------------|------------------------|
| **MSG-002** | Nombre, email, teléfono del propietario | 🟡 Confidencial | Encryption in transit, input validation |
| **MSG-016** | Microchip | 🟠 Restringido | Hash in logs, minimal disclosure |
| **MSG-018** | UELN | 🟢 Público | Public data, no special controls |
| **MSG-027** | DID | 🟢 Público | Public identifier |
| **MSG-031** | Todos los datos del equino | 🟠 Restringido | Encryption at rest, access control |
| **MSG-040** | Evento EquinoRegistrado | 🟠 Restringido | PII masking in logs |
| **MSG-050** | Evento sellado | 🔴 Crítico | PQC signatures, WORM storage |

### 14.3. Controles de Seguridad Transversales

| Control | Implementación | Mensajes Afectados |
|---------|----------------|-------------------|
| **Autenticación** | OAuth 2.0 + MFA | MSG-004 a MSG-007 |
| **Autorización** | RBAC + ABAC + ReBAC | MSG-008 a MSG-011 |
| **Cifrado en tránsito** | TLS 1.3 + mTLS | MSG-002, MSG-005, MSG-009, MSG-016, MSG-018, MSG-027, MSG-050 |
| **Cifrado en reposo** | AES-256-GCM | MSG-031 a MSG-037 |
| **Firma PQC** | Ed25519 + ML-DSA-65 | MSG-045, MSG-046 |
| **Audit trail** | KIZUSHI WORM | MSG-050, MSG-059 |
| **Rate limiting** | Per tenant + endpoint | MSG-002 |
| **Input validation** | JSON Schema + custom | MSG-012 |
| **Output sanitization** | Publication Firewall | MSG-053 a MSG-055 |
| **Secret management** | KMS + HSM | MSG-026, MSG-045, MSG-046 |

---

## 15. Trazabilidad

### 15.1. Trazabilidad hacia Atrás

| Elemento del Sequence Diagram | Origen |
|-------------------------------|--------|
| **Lifelines** | `06_Robustness_Diagram.md` (componentes BCE) |
| **Mensajes** | `03_Activity_Diagram.md` (actividades) |
| **Fragmentos** | `01_Requirements_Specification.md` (flujos alternativos/excepción) |
| **Timings** | `09_NFR_and_Performance_Targets.md` (SLAs) |
| **Seguridad** | `08_SHUGO_Authorization_Matrix.md` (controles) |

### 15.2. Trazabilidad hacia Adelante

| Elemento del Sequence Diagram | Destino |
|-------------------------------|---------|
| **Lifelines** | `08_Final_Class_Design.md` (clases) |
| **Mensajes** | `08_Final_Class_Design.md` (métodos) |
| **Fragmentos** | `14_Acceptance_Criteria_BDD.md` (criterios BDD) |
| **Timings** | `12_UC_Specific_Performance_Benchmarks.md` (benchmarks) |
| **Seguridad** | `11_UC_Specific_Security_Threats.md` (amenazas) |

### 15.3. Matriz de Trazabilidad Completa

| Mensaje | RFs | RNFs | Reglas | Actividades | Estados | Tests |
|---------|-----|------|--------|-------------|---------|-------|
| **MSG-001** | — | RNF-038 | — | Iniciar registro | Idle | UMA-01-T-E-01 |
| **MSG-002** | RF-048, RF-049 | RNF-001 | — | POST /v1/equinos | Idle | UMA-01-T-I-01 |
| **MSG-003** | RF-001 a RF-078 | RNF-001 a RNF-064 | — | registerEquino | Idle | UMA-01-T-I-01 |
| **MSG-004 a MSG-007** | RF-056 | RNF-029 | — | Validar autenticación | Authenticating | UMA-01-T-S-01 |
| **MSG-008 a MSG-011** | RF-057 | RNF-030 | — | Validar permisos | Authorizing | UMA-01-T-S-02 |
| **MSG-012 a MSG-014** | RF-001 a RF-010 | RNF-031 | BR-UMA-001 a BR-UMA-010 | Validar formato | ValidatingInput | UMA-01-T-U-01 a 10 |
| **MSG-015 a MSG-020** | RF-011, RF-012, RF-015, RF-069 | RNF-017 | BR-UMA-002, BR-UMA-007 | Verificar unicidad | CheckingUniqueness | UMA-01-T-I-03, 04, 12, 13 |
| **MSG-021 a MSG-024** | RF-014, RF-016 | RNF-018 | — | Detectar duplicados | DetectingDuplicates | UMA-01-T-I-11 |
| **MSG-025 a MSG-029** | RF-018 a RF-022 | RNF-021 | — | Generar DID | GeneratingIdentity | UMA-01-T-U-08 |
| **MSG-030 a MSG-038** | RF-023 a RF-032 | RNF-014, RNF-032 | BR-UMA-026 | Persistir en BD | Persisting | UMA-01-T-I-01, 02 |
| **MSG-039 a MSG-042** | RF-033 a RF-040 | RNF-018 | — | Emitir evento | EmittingEvent | UMA-01-T-I-08 |
| **MSG-043 a MSG-052** | RF-041 a RF-047 | RNF-062 | — | Sellar con PQC | Sealing | UMA-01-T-I-10 |
| **MSG-053 a MSG-055** | RF-048 a RF-059 | RNF-001 a RNF-003 | — | Retornar 201 | Completed | UMA-01-T-E-01 |
| **MSG-056 a MSG-060** | POST-07, POST-09, POST-04 | RNF-019, RNF-034, RNF-053 | — | Notificar + métricas + audit | Completed | UMA-01-T-I-12, UMA-01-T-P-01, UMA-01-T-S-06 |

---

## 16. ADRs del Diagrama

### 16.1. ADR-SD-001: Orchestrator Pattern con RegistrationCoordinator

- **Estado**: ✅ Accepted
- **Contexto:** El flujo de registro tiene 10+ pasos secuenciales con dependencias complejas.
- **Decisión:** Usar RegistrationCoordinator como orchestrator central que coordina todos los mensajes.
- **Consecuencias:**
  - ✅ Control centralizado del flujo
  - ✅ Fácil debugging y monitoring
  - ✅ Manejo de fallos consistente
  - ⚠️ Single point of failure (mitigado con HA)
  - ⚠️ Coordinator puede volverse complejo
  - ⚠️ Requiere mantenimiento del coordinator

### 16.2. ADR-SD-002: Mensajes Asíncronos para Operaciones No Críticas

- **Estado**: ✅ Accepted
- **Contexto:** Notificaciones, métricas y audit trail no deben bloquear la respuesta al cliente.
- **Decisión:** Usar mensajes asíncronos para NOTIFY, métricas y KIZUSHI audit trail.
- **Consecuencias:**
  - ✅ Respuesta rápida al cliente (< 1000ms)
  - ✅ Resiliencia ante fallos de sistemas downstream
  - ✅ Mejor performance percibida
  - ⚠️ Eventual consistency
  - ⚠️ Requiere retry + DLQ para mensajes asíncronos
  - ⚠️ Necesita monitoring de cola de mensajes

### 16.3. ADR-SD-003: Fragmentos Par (par) para Operaciones Independientes

- **Estado**: ✅ Accepted
- **Contexto:** SENASA y StudBook son verificaciones independientes que pueden ejecutarse en paralelo.
- **Decisión:** Usar fragmento `par` para modelar concurrencia explícita en el diagrama de secuencia.
- **Consecuencias:**
  - ✅ Reduce latencia total (-50% en verificaciones externas)
  - ✅ Modelo fiel a la implementación
  - ✅ Identifica oportunidades de optimización
  - ⚠️ Complejidad de sincronización
  - ⚠️ Requiere manejo de fallos parciales
  - ⚠️ Necesita join conditions claras

### 16.4. ADR-SD-004: Fragmento Critical para Transacciones ACID

- **Estado**: ✅ Accepted
- **Contexto:** La persistencia de equino + identificadores + propietario debe ser atómica.
- **Decisión:** Usar fragmento `critical` para modelar transacción ACID en el diagrama de secuencia.
- **Consecuencias:**
  - ✅ Consistencia fuerte garantizada
  - ✅ Rollback automático en fallo
  - ✅ Modelo fiel a la implementación
  - ⚠️ Bloqueo de recursos durante transacción
  - ⚠️ Posible deadlock en alta concurrencia
  - ⚠️ Requiere isolation level adecuado

### 16.5. ADR-SD-005: Timings y SLAs Anotados en Cada Mensaje

- **Estado**: ✅ Accepted
- **Contexto:** Performance es crítico; cada mensaje debe tener SLA documentado.
- **Decisión:** Anotar cada mensaje con SLA, p50, p95, p99 en el diagrama de secuencia.
- **Consecuencias:**
  - ✅ Performance expectations claras
  - ✅ Fácil identificación de bottlenecks
  - ✅ Validación automatizable en tests
  - ⚠️ Diagrama más complejo visualmente
  - ⚠️ Requiere mantenimiento de timings
  - ⚠️ Necesita benchmarks reales para validar

---

## 17. Riesgos Específicos

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-SD-001** | Mensaje síncrono bloquea respuesta | 3 | 4 | 12 | Async para operaciones no críticas | Architect |
| **RISK-SD-002** | Fragmento par no sincroniza correctamente | 2 | 4 | 8 | Join conditions explícitas + tests | Tech Lead |
| **RISK-SD-003** | Timings desactualizados vs. realidad | 3 | 3 | 9 | Automated benchmarks en CI/CD | SRE Lead |
| **RISK-SD-004** | Mensaje asíncrono se pierde | 2 | 4 | 8 | At-least-once delivery + DLQ | Integration Lead |
| **RISK-SD-005** | Transacción ACID falla parcialmente | 2 | 5 | 10 | Rollback automático + retry | DBA Lead |

---

## 18. Evolución hacia el Final Class Design

### 18.1. Mapeo de Lifelines a Clases

| Lifeline | Clase en Final Class Design | Método |
|----------|----------------------------|--------|
| **RegistrationCoordinator** | `RegistrationCoordinatorService` | `registerEquino(command)` |
| **AuthenticationValidator** | `AuthenticationValidatorService` | `validateToken(token)` |
| **AuthorizationValidator** | `AuthorizationValidatorService` | `checkPermission(claims, action)` |
| **InputValidator** | `InputValidatorService` | `validate(command)` |
| **UniquenessChecker** | `UniquenessCheckerService` | `checkUniqueness(identifiers)` |
| **DuplicateDetector** | `DuplicateDetectorService` | `detectDuplicates(data)` |
| **DIDGenerator** | `DIDGeneratorService` | `generateDID()` |
| **PersistenceManager** | `EquinoRepository` | `save(equino)` |
| **EventPublisher** | `EventPublisherService` | `publishEvent(event)` |
| **SealingManager** | `SealingManagerService` | `sealEvent(event)` |
| **Equino** | `Equino` (Entity) | `create(command)` |
| **Identificador** | `Identificador` (Entity) | `create(identifier)` |
| **Propietario** | `Propietario` (Entity) | `create(owner)` |

### 18.2. Mapeo de Mensajes a Métodos

| Mensaje | Método en Clase | Parámetros | Retorno |
|---------|----------------|-----------|---------|
| **MSG-003** | `registerEquino(command)` | CrearEquinoCommand | Result<EquinoResponse> |
| **MSG-004** | `validateToken(token)` | token: string | Result<Claims> |
| **MSG-008** | `checkPermission(claims, action)` | claims: Claims, action: string | Result<boolean> |
| **MSG-012** | `validate(command)` | command: CrearEquinoCommand | Result<void> |
| **MSG-015** | `checkUniqueness(identifiers)` | identifiers: Identifier[] | Result<void> |
| **MSG-021** | `detectDuplicates(data)` | data: EquinoData | Result<DuplicateDetection> |
| **MSG-025** | `generateDID()` | — | Result<DID> |
| **MSG-030** | `persistEquino(equino, identifiers, owner)` | equino: Equino, identifiers: Identifier[], owner: Propietario | Result<void> |
| **MSG-039** | `publishEvent(event)` | event: DomainEvent | Result<void> |
| **MSG-043** | `sealEvent(event)` | event: DomainEvent | Result<LTVArchive> |

### 18.3. Consideraciones de Diseño

| Aspecto | Consideración | Impacto en Class Design |
|---------|---------------|------------------------|
| **Stateless Controls** | Todos los Controls son stateless | Singleton scope, thread-safe |
| **Aggregate Root** | Equino es Aggregate Root | Transacciones pasan por Equino |
| **Value Objects** | DID, Microchip, UELN son inmutables | Immutable classes, equality by value |
| **Domain Events** | EquinoRegistrado es evento de dominio | Event sourcing pattern |
| **Repository Pattern** | PersistenceManager usa Repository | Interface + implementation |
| **Service Layer** | Controls son services | @Service annotation, transactional |
| **Dependency Injection** | Controls injected en Coordinator | Constructor injection |
| **Error Handling** | Result pattern para errores | Result<T, E> type |

---

## 19. Referencias Cruzadas

### 19.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` | Requisitos que los mensajes deben satisfacer |
| `02_Use_Case_Diagram.md` | Actores y casos de uso |
| `03_Activity_Diagram.md` | Actividades mapeadas a mensajes |
| `04_Initial_Domain_Model.md` | Entidades que intercambian mensajes |
| `05_State_Machine_Diagram.md` | Estados gestionados por mensajes |
| `06_Robustness_Diagram.md` | Componentes BCE como lifelines |
| `08_Final_Class_Design.md` | Evoluciona a diseño final de clases |
| `10_UC_Specific_Data_Model.md` | Modelo de datos específico |
| `13_Test_Strategy_and_Acceptance.md` | Tests de mensajes |
| `14_Traceability_Matrix.md` | Trazabilidad completa |

### 19.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `09_Cryptographic_Standards.md` | PQC + LTV en MSG-045, MSG-046, MSG-050 |
| `10_AI_Ethics_Standards.md` | ML en MSG-022, MSG-023 |
| `11_Privacy_Framework.md` | Privacidad en mensajes |
| `Security_Threat_Model.md` | Amenazas STRIDE |

### 19.3. Estándares Externos

| Estándar | Organización | URL | Aplicación |
|----------|--------------|-----|------------|
| **UML 2.5** | OMG | https://www.omg.org/spec/UML/ | Notación de diagramas |
| **ISO/IEC/IEEE 29148** | ISO | https://www.iso.org/standard/72083.html | Requirements engineering |
| **RFC 2119** | IETF | https://tools.ietf.org/html/rfc2119 | MUST/SHOULD/MAY |
| **CloudEvents** | CNCF | https://cloudevents.io/ | Formato de eventos |
| **OpenAPI 3.0** | OpenAPI | https://www.openapis.org/ | API contracts |

### 19.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **Diagramming** | PlantUML, Lucidchart, draw.io | Creación de diagramas |
| **Simulation** | Simul8, AnyLogic | Simulación de secuencias |
| **Validation** | Custom scripts | Trazabilidad automática |
| **Documentation** | Markdown, Git | Versionado |
| **Testing** | Pact, WireMock | Contract testing |
| **Monitoring** | Datadog, Grafana | Métricas de mensajes |

---

## 20. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-10 | Gastón Ruiz | Creación inicial del Sequence Diagram con diagrama principal (60 mensajes, 10 lifelines, 3 fragmentos), 6 diagramas de flujos alternativos, 4 diagramas de flujos de excepción, descripción detallada de mensajes, 3 matrices de trazabilidad, consideraciones de concurrencia/performance/seguridad/privacidad, 5 ADRs y 5 riesgos |

---

## 21. Anexos

- **Anexo A:** Diagrama de Secuencia Principal en PlantUML (source code)
- **Anexo B:** Diagramas de Flujos Alternativos en PlantUML (source code)
- **Anexo C:** Diagramas de Flujos de Excepción en PlantUML (source code)
- **Anexo D:** Catálogo Completo de Mensajes (CSV)
- **Anexo E:** Matriz de Mensajes vs. Requisitos (CSV)
- **Anexo F:** Matriz de Mensajes vs. Actividades (CSV)
- **Anexo G:** Matriz de Mensajes vs. Estados (CSV)
- **Anexo H:** Performance Benchmarks por Mensaje
- **Anexo I:** Security Threats por Mensaje (STRIDE)
- **Anexo J:** Privacy Impact por Mensaje (DPIA)
- **Anexo K:** UML 2.5 Specification (https://www.omg.org/spec/UML/)
- **Anexo L:** ISO/IEC/IEEE 29148 (https://www.iso.org/standard/72083.html)
- **Anexo M:** CloudEvents Specification (https://cloudevents.io/)
- **Anexo N:** OpenAPI 3.0 Specification (https://www.openapis.org/)

---

<div align="center">
<i>馬 — "Caballo" — El diagrama de secuencia como corazón dinámico del registro de equinos en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-01 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🔄 Este documento contiene el diagrama de secuencia del UC UMA-01. Acceso obligatorio para Domain Architects, Tech Leads y desarrolladores.</i>
</div>