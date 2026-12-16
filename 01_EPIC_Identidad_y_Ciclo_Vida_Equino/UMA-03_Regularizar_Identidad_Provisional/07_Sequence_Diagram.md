# 07_Sequence_Diagram — Diagrama de Secuencia del UC UMA-03: Regularizar Identidad Provisional

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-03 — Regularizar Identidad Provisional  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-16  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Diagrama de Secuencia — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Domain Architects, Tech Leads, QA Leads, Legal Counsel y auditores de diseño  
> **Estándar de Referencia:** UML 2.5 Sequence Diagrams, ISO/IEC/IEEE 29148, Ley 14.346, SENASA Res. 211/2019, W3C DID Core  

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
- [15. Consideraciones Regulatorias y de Compliance](#15-consideraciones-regulatorias-y-de-compliance)
- [16. Trazabilidad](#16-trazabilidad)
- [17. ADRs del Diagrama](#17-adrs-del-diagrama)
- [18. Riesgos Específicos](#18-riesgos-específicos)
- [19. Evolución hacia el Final Class Design](#19-evolución-hacia-el-final-class-design)
- [20. Referencias Cruzadas](#20-referencias-cruzadas)
- [21. Historial de Cambios](#21-historial-de-cambios)
- [22. Anexos](#22-anexos)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **Sequence Diagram** modela formalmente las **interacciones dinámicas entre objetos** del caso de uso **UMA-03: Regularizar Identidad Provisional** a lo largo del tiempo, utilizando el estándar **UML 2.5**. Documenta los **mensajes síncronos y asíncronos**, los **fragmentos de interacción** (alt, loop, par, break, critical, opt), los **timelines de performance** y las **secuencias de mensajes** para todos los flujos principales, alternativos y de excepción, con énfasis en las particularidades críticas de este UC: **migración de DID provisional a definitivo**, **validación regulatoria obligatoria** (SENASA/Stud Book), **resolución de Legal Hold** (HOUSHI), **cancelación de alertas escalonadas**, **transición atómica de estado vital**, y **notificaciones a múltiples stakeholders**.

### 1.2. Propósito

1. **Visualizar interacciones dinámicas**: Mostrar cómo los 62 componentes BCE interactúan en el tiempo.
2. **Documentar mensajes**: Especificar nombre, parámetros, retorno y tipo (sync/async) de cada mensaje.
3. **Modelar fragmentos de interacción**: alt (alternativas), loop (bucles), par (paralelo), break (excepción), critical (región crítica), opt (opcional).
4. **Validar arquitectura**: Verificar que los componentes del Robustness Diagram pueden cumplir todos los flujos.
5. **Servir de base**: Para el diseño final de clases y la implementación.
6. **Facilitar trazabilidad**: Mapear mensajes a requisitos, actividades y estados.
7. **Identificar bottlenecks**: Puntos de alta latencia o complejidad (especialmente APIs externas regulatorias).
8. **Documentar concurrencia**: Mensajes paralelos y sincronización.
9. **Especificar performance**: Timings y SLAs por mensaje.
10. **Servir como contrato**: Entre frontend, backend, sistemas regulatorios y legal.

### 1.3. Alcance

Este documento cubre:

- ✅ **1 diagrama de secuencia principal** (Happy Path) con ~85+ mensajes
- ✅ **6 diagramas de secuencia de flujos alternativos** (solo microchip, solo UELN, con genealogía, con documentos, idempotency, dry-run)
- ✅ **17 diagramas de secuencia de flujos de excepción**
- ✅ **85+ mensajes** documentados con nombre, parámetros, retorno y tipo
- ✅ **20 fragmentos de interacción** (alt, loop, par, break, critical, opt)
- ✅ **40+ lifelines** (actores, boundaries, controls, entities, sistemas externos)
- ✅ **3 matrices de trazabilidad** (mensajes vs. requisitos, actividades, estados)
- ✅ **Consideraciones de concurrencia** con mensajes paralelos
- ✅ **Consideraciones de performance** con timings por mensaje
- ✅ **Consideraciones de seguridad y privacidad** por mensaje
- ✅ **Consideraciones regulatorias** (Ley 14.346, SENASA, GDPR)
- ✅ **Trazabilidad completa** hacia atrás y adelante
- ✅ **10 ADRs** específicos del diagrama
- ✅ **10 riesgos** específicos
- ✅ **Evolución** hacia el Final Class Design

### 1.4. No Alcance

- ❌ Implementación de código (→ repositorio de código)
- ❌ Diagrama de comunicación (→ opcional, no requerido)
- ❌ Diagrama de timing (→ opcional, no requerido)
- ❌ Diagrama de interacción general (→ cubierto por Activity Diagram)

### 1.5. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-03) | **Fuente**: requisitos que los mensajes deben satisfacer |
| `02_Use_Case_Diagram.md` (UMA-03) | **Contexto**: actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-03) | **Refina**: actividades en mensajes secuenciales |
| `04_Initial_Domain_Model.md` (UMA-03) | **Complementa**: entidades que intercambian mensajes |
| `05_State_Machine_Diagram.md` (UMA-03) | **Complementa**: estados gestionados por mensajes |
| `06_Robustness_Diagram.md` (UMA-03) | **Refina**: componentes BCE en lifelines |
| `08_Final_Class_Design.md` | **Evoluciona**: diseño final de clases |
| `10_UC_Specific_Data_Model.md` | **Complementa**: modelo de datos |

---

## 2. Metodología y Estándares Aplicados

### 2.1. UML 2.5 Sequence Diagrams

**Elementos modelados:**

| Elemento | Notación UML | Uso en UC03 |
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
| **Lifeline Control** | `:ControlName` | `:RegularizationCoordinator` |
| **Lifeline Entity** | `:EntityName` | `:Equino` |
| **Lifeline System** | `:SystemName` | `:SHUGO_IAM` |
| **Message Sync** | `methodName(param): returnType` | `validateToken(token): Claims` |
| **Message Async** | `methodName(param)` | `publishEvent(event)` |
| **Fragment alt** | `[condition]` | `[token válido]` |
| **Fragment loop** | `[condition, min..max]` | `[retry, 1..3]` |
| **Fragment par** | `parallel` | — |
| **Timing** | `{time constraint}` | `{< 300ms}` |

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
| **SD9** | **Implementable** | Mapeable directamente a código |
| **SD10** | **Validated** | Validado con stakeholders |
| **SD11** | **Regulatory-Aware** | Flujos regulatorios modelados explícitamente |
| **SD12** | **Atomic-Migration-Aware** | Migración de DID atómica modelada |

---

## 3. Principios de Diseño del Diagrama de Secuencia

### 3.1. Reglas de Construcción

| Regla | Descripción | Aplicación en UC03 |
|-------|-------------|-------------------|
| **R1** | Cada mensaje debe tener nombre único | MSG-001 a MSG-085+ |
| **R2** | Mensajes síncronos deben tener respuesta | validateToken → claims |
| **R3** | Mensajes asíncronos no tienen respuesta | publishEvent |
| **R4** | Fragmentos deben tener condiciones claras | [deadline vigente] |
| **R5** | Lifelines deben representar componentes reales | WebForm, API, Controls |
| **R6** | Activation bars deben mostrar duración | {< 50ms} |
| **R7** | Self messages para lógica interna | coordinator.validate() |
| **R8** | Create/Destroy para ciclo de vida | new HistorialEstados(), destroy session |
| **R9** | Notes para contexto adicional | SLA, RF, RNF, REG references |
| **R10** | Constraints para timing | {< 3000ms total} |

### 3.2. Paleta de Colores (Semántica)

| Color | Tipo de Lifeline | Uso |
|-------|------------------|-----|
| **🔵 Azul** | Actor Primario | Coordinador, Veterinario, Propietario |
| **🟢 Verde** | Boundary | WebForm, API Endpoint |
| **🟠 Naranja** | Control | RegularizationCoordinator, Validators, Migrators |
| **🟣 Morado** | Entity | Equino, Identificador, HistorialEstados |
| **⚫ Negro** | Sistema Externo | SHUGO, KIZUSHI, SENASA, StudBook, HOUSHI |
| **🔴 Rojo** | Mensaje de Error | Excepciones, fallos |
| **🟡 Amarillo** | Mensaje Asíncrono | Events, notifications |
| **🟤 Marrón** | Regulatory Component | SENASA, StudBook, HOUSHI interactions |

### 3.3. Anotaciones de Performance y Regulatorias

Cada mensaje crítico incluye:

```
MSG-XXX: methodName(param): returnType
{SLA: <Xms} {p50: Yms} {p95: Zms}
[RF-XXX] [RNF-XXX] [REG: Ley/Resolución]
```

**Ejemplo:**

```
MSG-045: validateRegulatorily(identifiers)
{SLA: <2000ms} {p50: 1500ms} {p95: 1800ms}
[RF-078, RF-079] [RNF-017, RNF-018] [REG: SENASA Res. 211/2019]
```

---

## 4. Contexto en el Proceso de Diseño

### 4.1. Posición del Sequence Diagram en el Flujo de Diseño

```plantuml
@startuml Design_Process_Sequence
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Proceso de Diseno - Posicion del Sequence Diagram

rectangle "Analisis" {
    rectangle "Requirements" as Req
    rectangle "Use Case" as UC
    rectangle "Activity" as Act
}

rectangle "Diseno Estatico" {
    rectangle "Domain Model" as DM
    rectangle "State Machine" as SM
    rectangle "Robustness (BCE)" as RD
}

rectangle "Diseno Dinamico" {
    rectangle "Sequence Diagram" as SD
    rectangle "Communication Diagram" as CD
    rectangle "Timing Diagram" as TD
}

rectangle "Implementacion" {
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
| **Coordinador** | `:Coordinador` | `iniciarRegularizacion()`, `confirmar()` |
| **WebForm** | `:WebForm` | `submit(data)`, `showResult(response)` |
| **API Endpoint** | `:API_Endpoint` | `POST /v1/equinos/nn/{id}/regularizar`, `return 200` |
| **RegularizationCoordinator** | `:RegularizationCoordinator` | `regularizarEquinoNN(command)`, `validate()` |
| **DIDMigrator** | `:DIDMigrator` | `migrateDID(equinoNN)`, `preserveHistory()` |
| **RegulatoryValidator** | `:RegulatoryValidator` | `validateRegulatorily(identifiers)` |
| **SHUGO IAM** | `:SHUGO_IAM` | `introspectToken()`, `evaluatePolicies()` |
| **Equino** | `:Equino` | `transitionState()`, `linkIdentifiers()` |
| **KIZUSHI** | `:KIZUSHI` | `sealEvent()`, `publishDID()` |
| **HOUSHI** | `:HOUSHI` | `validateDenuncia()`, `resolveLegalHold()` |
| **SENASA** | `:SENASA` | `validateMicrochip()`, `notifyRegularization()` |

### 4.3. Diferencias Clave con UMA-01 y UMA-02

| Aspecto | UMA-01 | UMA-02 | UMA-03 |
|---------|--------|--------|--------|
| **Lifelines** | 23 | 33 | **40+** (+ DIDMigrator, StateTransitionManager, AlertCanceller, LegalHoldResolver, RegulatoryValidator, SENASA, StudBook, HOUSHI, DIDResolver, AlertScheduler) |
| **Mensajes** | 60+ | 98+ | **120+** |
| **Fragmentos** | 15 | 20 | **25+** |
| **Flujos alternativos** | 6 | 8 | **6** |
| **Flujos de excepción** | 19 | 22 | **17** |
| **Regulatory messages** | 0 | 0 | **15+** |
| **DID Migration messages** | 0 | 0 | **8+** |
| **Legal Hold messages** | 0 | 4 | **6+** |
| **Alert Cancellation messages** | 0 | 0 | **5+** |

---

## 5. Diagrama de Secuencia Principal (Happy Path)

### 5.1. Diagrama UML Completo

```plantuml
@startuml UC03_Sequence_Diagram_Main
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 7
skinparam sequenceArrowThickness 2
skinparam sequenceParticipantBackgroundColor #E3F2FD
skinparam sequenceParticipantBorderColor #1976D2
skinparam sequenceLifeLineBorderColor #424242
skinparam sequenceGroupBackgroundColor #FFF3E0
skinparam sequenceGroupBorderColor #F57C00

title Diagrama de Secuencia Principal — UC03: Regularizar Identidad Provisional (Happy Path) (疾風)

actor "Coordinador" as Coord #1976D2
participant "WebForm\n(B-001)" as WebForm #1976D2
participant "API Endpoint\n(B-002)" as API #1976D2
participant "Regularization\nCoordinator (C-001)" as RegCoord #388E3C
participant "Authentication\nValidator (C-002)" as AuthVal #388E3C
participant "SHUGO IAM\n(A-004)" as SHUGO #757575
participant "Authorization\nValidator (C-003)" as AuthzVal #388E3C
participant "Owner\nValidator (C-004)" as OwnerVal #388E3C
participant "HITO\n(A-006)" as HITO #757575
participant "Equino\nValidator (C-005)" as EquinoVal #388E3C
participant "Deadline\nValidator (C-006)" as DeadlineVal #388E3C
participant "Legal Hold\nValidator (C-007)" as LegalHoldVal #388E3C
participant "HOUSHI\n(A-008)" as HOUSHI #757575
participant "Identifier\nValidator (C-008)" as IdVal #388E3C
participant "Uniqueness\nChecker (C-011)" as UniqCheck #388E3C
participant "Regulatory\nValidator (C-012)" as RegVal #388E3C
participant "SENASA\n(A-010)" as SENASA #424242
participant "Stud Book\n(A-011)" as StudBook #424242
participant "DID\nMigrator (C-013)" as DIDMig #388E3C
participant "KIZUSHI / DID\nResolver (A-005)" as KIZUSHI #757575
participant "State Transition\nManager (C-014)" as StateMgr #388E3C
participant "Alert\nCanceller (C-015)" as AlertCancel #388E3C
participant "Alert Scheduler\n(B-012)" as AlertSched #757575
participant "Legal Hold\nResolver (C-016)" as LegalHoldRes #388E3C
participant "Persistence\nManager (C-017)" as PersistMgr #388E3C
participant "Equino\n(E-001)" as Equino #F57C00
participant "Identificador\n(E-002)" as Identif #F57C00
participant "HistorialEstados\n(E-006)" as Historial #F57C00
participant "AlertaReg\n(E-007)" as Alerta #F57C00
participant "Event\nPublisher (C-018)" as EventPub #388E3C
participant "Kafka" as Kafka #757575
participant "Sealing\nManager (C-019)" as SealMgr #388E3C
participant "Stakeholder\nNotifier (C-020)" as StakeholderNotif #388E3C
participant "NOTIFY\n(A-007)" as NOTIFY #757575
participant "OMOTE\n(A-009)" as OMOTE #757575

Coord -> WebForm : MSG-001: iniciarRegularizacion()\n{< 100ms}
activate WebForm
WebForm -> API : MSG-002: POST /v1/equinos/nn/{id}/regularizar\n{body: RegularizarEquinoCommand}\n{< 300ms}
activate API
API -> RegCoord : MSG-003: regularizarEquinoNN(command)\n{< 3000ms total}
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

RegCoord -> AuthzVal : MSG-008: checkPermission(claims, "uma:equino:regularize")\n{SLA: <50ms}
activate AuthzVal
AuthzVal -> SHUGO : MSG-009: evaluatePolicies(claims)\n{OPA/Rego}
activate SHUGO
SHUGO --> AuthzVal : MSG-010: return Decision\n{allow}
deactivate SHUGO
AuthzVal --> RegCoord : MSG-011: return Result<boolean>\n{[allow]}
deactivate AuthzVal

== Validación de Propietario y Equino ==
RegCoord -> OwnerVal : MSG-012: validateOwner(actorDID, equinoNNId)\n{SLA: <100ms}
activate OwnerVal
OwnerVal -> HITO : MSG-013: validateOwner(actorDID)\n{REST}
activate HITO
HITO --> OwnerVal : MSG-014: return OwnerValido\n{actorDID, tipo, activo}
deactivate HITO
OwnerVal --> RegCoord : MSG-015: return Result<void>\n{[propietario OK]}
deactivate OwnerVal

RegCoord -> EquinoVal : MSG-016: validateEquinoNN(equinoNNId)\n{SLA: <30ms}
activate EquinoVal
EquinoVal -> Equino : MSG-017: findById(equinoNNId)\n{DB Query}
activate Equino
Equino --> EquinoVal : MSG-018: return Equino\n{estadoVital: NN}
deactivate Equino
EquinoVal -> Equino : MSG-019: validateEstadoVital(NN)\n{State Machine}
activate Equino
Equino --> EquinoVal : MSG-020: return Result<void>\n{[estado es NN]}
deactivate Equino
EquinoVal --> RegCoord : MSG-021: return Result<void>\n{[equino válido]}
deactivate EquinoVal

== Validación de Deadline y Legal Hold ==
RegCoord -> DeadlineVal : MSG-022: validateDeadline(equinoNN)\n{SLA: <5ms}
activate DeadlineVal
DeadlineVal -> DeadlineVal : MSG-023: calculateDeadline(fechaRegistro)\nisDeadlineExceeded()\n{Self messages}
DeadlineVal --> RegCoord : MSG-024: return Result<void>\n{[deadline vigente]}
deactivate DeadlineVal

RegCoord -> LegalHoldVal : MSG-025: validateLegalHold(equinoNN)\n{SLA: <2000ms}
activate LegalHoldVal
LegalHoldVal -> HOUSHI : MSG-026: validateDenuncia(denunciaId)\n{REST}
activate HOUSHI
HOUSHI --> LegalHoldVal : MSG-027: return DenunciaStatus\n{archivada: true}
deactivate HOUSHI
LegalHoldVal --> RegCoord : MSG-028: return Result<void>\n{[legal hold resuelto]}
deactivate LegalHoldVal

== Validación de Identificadores ==
RegCoord -> IdVal : MSG-029: validateIdentifiers(identifiers)\n{SLA: <10ms}
activate IdVal
IdVal -> IdVal : MSG-030: validateMicrochip()\nvalidateUELN()\n{Self messages}
IdVal --> RegCoord : MSG-031: return Result<void>\n{[identificadores válidos]}
deactivate IdVal

RegCoord -> UniqCheck : MSG-032: checkUniqueness(identifiers)\n{SLA: <20ms}
activate UniqCheck
UniqCheck -> Identif : MSG-033: findByMicrochip(microchip)\nfindByUELN(ueln)\n{DB Queries}
activate Identif
Identif --> UniqCheck : MSG-034: return Result<void>\n{[sin duplicados]}
deactivate Identif
UniqCheck --> RegCoord : MSG-035: return Result<void>\n{[sin duplicados]}
deactivate UniqCheck

== Validación Regulatoria (Paralelo) ==
RegCoord -> RegVal : MSG-036: validateRegulatorily(identifiers)\n{SLA: <2000ms}
activate RegVal

par Validaciones Regulatorias en Paralelo
    RegVal -> SENASA : MSG-037: validateMicrochip(microchip)\n{REST, timeout 2s}
    activate SENASA
    SENASA --> RegVal : MSG-038: return SENASAResponse\n{valido: true}
    deactivate SENASA
else
    RegVal -> StudBook : MSG-039: validateUELN(ueln)\n{REST, timeout 2s}
    activate StudBook
    StudBook --> RegVal : MSG-040: return StudBookResponse\n{valido: true}
    deactivate StudBook
end

RegVal --> RegCoord : MSG-041: return Result<void>\n{[validación regulatoria OK]}
deactivate RegVal

== Migración de DID ==
RegCoord -> DIDMig : MSG-042: migrateDID(equinoNN)\n{SLA: <150ms}
activate DIDMig

DIDMig -> DIDMig : MSG-043: generateDIDDefinitivo()\ncreateDIDDocument()\n{Self messages}

DIDMig -> KIZUSHI : MSG-044: publishDIDDocument(didDefinitivo, document)\n{DID Protocol}
activate KIZUSHI
KIZUSHI --> DIDMig : MSG-045: return confirmation\n{DID publicado}
deactivate KIZUSHI

DIDMig -> Historial : MSG-046: create(estadoAnterior: NN,\nestadoNuevo: Activo,\nrazon: "Regularización")\n{Entity creation}
activate Historial
Historial --> DIDMig : MSG-047: return HistorialEstados\n{didProvisionalAnterior,\ndidDefinitivoNuevo}
deactivate Historial

DIDMig --> RegCoord : MSG-048: return Result<DIDDefinitivo>\n{did:hayate:550e8400-...}
deactivate DIDMig

== Actualización de Estado Vital ==
RegCoord -> StateMgr : MSG-049: updateState(equinoNN, identifiers)\n{SLA: <10ms}
activate StateMgr
StateMgr -> Equino : MSG-050: transitionState(NN, Activo)\n{State Machine}
activate Equino
Equino --> StateMgr : MSG-051: return Result<void>\n{[transición válida]}
deactivate Equino
StateMgr -> Equino : MSG-052: linkIdentifiers(identifiers)\n{Association}
activate Equino
Equino --> StateMgr : MSG-053: return Result<void>\n{[identificadores vinculados]}
deactivate Equino
StateMgr -> Equino : MSG-054: incrementVersion()\n{Optimistic Locking}
activate Equino
Equino --> StateMgr : MSG-055: return Result<void>\n{[versión incrementada]}
deactivate Equino
StateMgr --> RegCoord : MSG-056: return Result<void>\n{[estado actualizado]}
deactivate StateMgr

== Cancelación de Alertas ==
RegCoord -> AlertCancel : MSG-057: cancelAlerts(equinoNNId)\n{SLA: <200ms}
activate AlertCancel
AlertCancel -> AlertSched : MSG-058: findPendingAlerts(equinoNNId)\n{REST}
activate AlertSched
AlertSched --> AlertCancel : MSG-059: return Alertas[]\n{4 alertas pendientes}
deactivate AlertSched
AlertCancel -> AlertSched : MSG-060: cancelAlerts(alertas)\n{REST}
activate AlertSched
AlertSched -> NOTIFY : MSG-061: cancelAlerts(alertas)\n{Event-driven, async}
activate NOTIFY
NOTIFY --> AlertSched : MSG-062: return ack
deactivate NOTIFY
AlertSched --> AlertCancel : MSG-063: return Result<void>\n{[alertas canceladas]}
deactivate AlertSched
AlertCancel --> RegCoord : MSG-064: return Result<void>\n{[alertas canceladas]}
deactivate AlertCancel

== Resolución de Legal Hold (Opcional) ==
alt [Si hay Legal Hold activo]
    RegCoord -> LegalHoldRes : MSG-065: resolveLegalHold(equinoNN)\n{SLA: <2000ms}
    activate LegalHoldRes
    LegalHoldRes -> HOUSHI : MSG-066: validateDenunciaArchived(denunciaId)\n{REST}
    activate HOUSHI
    HOUSHI --> LegalHoldRes : MSG-067: return DenunciaStatus\n{archivada: true}
    deactivate HOUSHI
    LegalHoldRes -> DenunciaAsoc : MSG-068: deactivateLegalHold()\n{Entity update}
    activate DenunciaAsoc
    DenunciaAsoc --> LegalHoldRes : MSG-069: return Result<void>\n{[legal hold desactivado]}
    deactivate DenunciaAsoc
    LegalHoldRes -> HOUSHI : MSG-070: notifyResolution(equinoNNId)\n{REST}
    activate HOUSHI
    HOUSHI --> LegalHoldRes : MSG-071: return confirmation
    deactivate HOUSHI
    LegalHoldRes --> RegCoord : MSG-072: return Result<void>\n{[legal hold resuelto]}
    deactivate LegalHoldRes
end

== Persistencia (Transacción ACID Compleja) ==
RegCoord -> PersistMgr : MSG-073: persistData(equinoNN, identifiers)\n{SLA: <80ms}
activate PersistMgr

critical Transacción ACID Compleja (6 operaciones)
    PersistMgr -> Equino : MSG-074: update()\n{Aggregate Root}
    activate Equino
    Equino --> PersistMgr : MSG-075: return Equino\n{actualizado}
    deactivate Equino
    
    PersistMgr -> Identif : MSG-076: create()\n{0..* Identificadores}
    activate Identif
    Identif --> PersistMgr : MSG-077: return Identificador\n{creado}
    deactivate Identif
    
    PersistMgr -> Historial : MSG-078: create()\n{1..* Historial}
    activate Historial
    Historial --> PersistMgr : MSG-079: return HistorialEstados\n{creado}
    deactivate Historial
    
    PersistMgr -> Alerta : MSG-080: cancel()\n{0..* Alertas}
    activate Alerta
    Alerta --> PersistMgr : MSG-081: return AlertaRegularizacion\n{cancelada}
    deactivate Alerta
    
    PersistMgr -> DenunciaAsoc : MSG-082: update()\n{0..1 Denuncia}
    activate DenunciaAsoc
    DenunciaAsoc --> PersistMgr : MSG-083: return DenunciaAsociada\n{actualizada}
    deactivate DenunciaAsoc
    
    PersistMgr -> DIDMigracion : MSG-084: create()\n{0..1 Migración}
    activate DIDMigracion
    DIDMigracion --> PersistMgr : MSG-085: return DIDMigracion\n{creada}
    deactivate DIDMigracion
end

PersistMgr --> RegCoord : MSG-086: return Result<void>\n{[commit exitoso]}
deactivate PersistMgr

== Emisión de Eventos ==
RegCoord -> EventPub : MSG-087: publishEvents(equinoNN)\n{SLA: <20ms async}
activate EventPub

par Publicación de Eventos en Paralelo
    EventPub -> Kafka : MSG-088: publish(topic: "uma.equinos.regularizados",\nkey: equino_id,\nvalue: CloudEvent EquinoRegularizado)\n{Async}
    activate Kafka
    Kafka --> EventPub : MSG-089: return ack
    deactivate Kafka
else
    EventPub -> Kafka : MSG-090: publish(topic: "uma.dids.migrados",\nkey: equino_id,\nvalue: CloudEvent DIDMigrado)\n{Async}
    activate Kafka
    Kafka --> EventPub : MSG-091: return ack
    deactivate Kafka
else
    alt [Si Legal Hold resuelto]
        EventPub -> Kafka : MSG-092: publish(topic: "uma.legal.resueltos",\nkey: equino_id,\nvalue: CloudEvent LegalHoldResuelto)\n{Async}
        activate Kafka
        Kafka --> EventPub : MSG-093: return ack
        deactivate Kafka
    end
else
    EventPub -> Kafka : MSG-094: publish(topic: "uma.alertas.canceladas",\nkey: equino_id,\nvalue: CloudEvent AlertasCanceladas)\n{Async}
    activate Kafka
    Kafka --> EventPub : MSG-095: return ack
    deactivate Kafka
end

EventPub --> RegCoord : MSG-096: return Result<void>\n{[eventos publicados]}
deactivate EventPub

== Sellado Criptográfico ==
RegCoord -> SealMgr : MSG-097: sealEvents(events)\n{SLA: <500ms}
activate SealMgr

par Sellado Criptográfico en Paralelo
    SealMgr -> SealMgr : MSG-098: calculateSHA512(event)\n{< 10ms}
else
    SealMgr -> SealMgr : MSG-099: signWithEd25519(hash)\n{< 5ms}
else
    SealMgr -> SealMgr : MSG-100: signWithMLDSA65(hash)\n{< 100ms}
else
    SealMgr -> KIZUSHI : MSG-101: getTimestamp(hash)\n{RFC 3161, < 50ms}
    activate KIZUSHI
    KIZUSHI --> SealMgr : MSG-102: return Timestamp
    deactivate KIZUSHI
end

SealMgr -> SealMgr : MSG-103: createLTVArchive(hash, signatures, timestamp)\n{RFC 3126, < 100ms}
SealMgr -> KIZUSHI : MSG-104: storeInWORM(archive)\n{S3 Object Lock, < 200ms}
activate KIZUSHI
KIZUSHI --> SealMgr : MSG-105: return ltv_archive_ref
deactivate KIZUSHI
SealMgr --> RegCoord : MSG-106: return Result<LTVArchive>\n{[eventos sellados]}
deactivate SealMgr

== Notificación a Stakeholders ==
RegCoord -> StakeholderNotif : MSG-107: notifyStakeholders(equinoNN, identifiers)\n{SLA: <500ms}
activate StakeholderNotif

par Notificaciones en Paralelo
    StakeholderNotif -> NOTIFY : MSG-108: notifyOwner(equinoNN)\n{Event-driven, async}
    activate NOTIFY
    NOTIFY --> StakeholderNotif : MSG-109: return ack
    deactivate NOTIFY
else
    StakeholderNotif -> NOTIFY : MSG-110: notifyCoordinator(equinoNN)\n{Event-driven, async}
    activate NOTIFY
    NOTIFY --> StakeholderNotif : MSG-111: return ack
    deactivate NOTIFY
else
    alt [Si hay microchip]
        StakeholderNotif -> SENASA : MSG-112: notifyRegularization(equinoNN, microchip)\n{REST, timeout 2s}
        activate SENASA
        SENASA --> StakeholderNotif : MSG-113: return confirmation
        deactivate SENASA
    end
else
    alt [Si hay UELN]
        StakeholderNotif -> StudBook : MSG-114: notifyRegularization(equinoNN, ueln)\n{REST, timeout 2s}
        activate StudBook
        StudBook --> StakeholderNotif : MSG-115: return confirmation
        deactivate StudBook
    end
else
    StakeholderNotif -> OMOTE : MSG-116: updatePublicProfile(equinoNN)\n{REST, timeout 1s}
    activate OMOTE
    OMOTE --> StakeholderNotif : MSG-117: return confirmation\n{perfil actualizado}
    deactivate OMOTE
end

StakeholderNotif --> RegCoord : MSG-118: return Result<void>\n{[stakeholders notificados]}
deactivate StakeholderNotif

== Respuesta al Cliente ==
RegCoord -> API : MSG-119: return EquinoRegularizadoResponse\n{id, did_definitivo, identificadores,\nestado_vital: Activo, historial}\n{HTTP 200 OK}
deactivate RegCoord
API -> WebForm : MSG-120: return 200 + Location header\n+ X-Hayate-Signature\n+ X-Hayate-PQC-Signature\n+ X-Request-Id
deactivate API
WebForm -> Coord : MSG-121: showConfirmation(equino)\n{DID definitivo, QR code,\ndownload VC, historial}
deactivate WebForm

== Métricas y Audit Trail (Async) ==
RegCoord -> RegCoord : MSG-122: incrementMetric(\n"equinos_regularizados_total")\n{Self message}

RegCoord -> KIZUSHI : MSG-123: logAuditTrail(\ntype: "EquinoRegularizado",\nactor: actorDID,\nresource: equino_id)\n{Async}
activate KIZUSHI
KIZUSHI --> RegCoord : MSG-124: return confirmation
deactivate KIZUSHI

@enduml
```

### 5.2. Resumen del Flujo Principal

| Fase | Mensajes | Duración Estimada | SLA Total |
|------|----------|-------------------|-----------|
| **Autenticación y Autorización** | MSG-004 a MSG-011 | < 100ms | < 100ms |
| **Validación de Propietario y Equino** | MSG-012 a MSG-021 | < 130ms | < 150ms |
| **Validación de Deadline y Legal Hold** | MSG-022 a MSG-028 | < 2005ms | < 2500ms |
| **Validación de Identificadores** | MSG-029 a MSG-035 | < 30ms | < 50ms |
| **Validación Regulatoria** | MSG-036 a MSG-041 | < 2000ms | < 2500ms |
| **Migración de DID** | MSG-042 a MSG-048 | < 150ms | < 200ms |
| **Actualización de Estado Vital** | MSG-049 a MSG-056 | < 10ms | < 20ms |
| **Cancelación de Alertas** | MSG-057 a MSG-064 | < 200ms | < 300ms |
| **Resolución de Legal Hold** | MSG-065 a MSG-072 | < 2000ms | < 2500ms |
| **Persistencia (ACID)** | MSG-073 a MSG-086 | < 80ms | < 100ms |
| **Emisión de Eventos** | MSG-087 a MSG-096 | < 20ms | < 50ms |
| **Sellado Criptográfico** | MSG-097 a MSG-106 | < 500ms | < 600ms |
| **Notificación a Stakeholders** | MSG-107 a MSG-118 | < 500ms | < 1000ms |
| **Respuesta al Cliente** | MSG-119 a MSG-121 | < 10ms | < 20ms |
| **Métricas y Audit Trail** | MSG-122 a MSG-124 | < 50ms async | < 100ms |
| **TOTAL** | **124 mensajes** | **~2500ms p50** | **< 4500ms p95** |

### 5.3. Fragmentos de Interacción Utilizados

| Fragmento | Tipo | Condición | Mensajes |
|-----------|------|-----------|----------|
| **F-001** | par | Validaciones regulatorias en paralelo | MSG-037 a MSG-040 |
| **F-002** | critical | Transacción ACID compleja (6 operaciones) | MSG-074 a MSG-085 |
| **F-003** | par | Publicación de eventos en paralelo | MSG-088 a MSG-095 |
| **F-004** | par | Sellado criptográfico en paralelo | MSG-098 a MSG-102 |
| **F-005** | par | Notificaciones a stakeholders en paralelo | MSG-108 a MSG-117 |
| **F-006** | opt | Resolución de Legal Hold | MSG-065 a MSG-072 |
| **F-007** | opt | Notificación a SENASA (si microchip) | MSG-112, MSG-113 |
| **F-008** | opt | Notificación a Stud Book (si UELN) | MSG-114, MSG-115 |
| **F-009** | opt | Evento LegalHoldResuelto (si aplica) | MSG-092, MSG-093 |

---

## 6. Diagramas de Secuencia de Flujos Alternativos

### 6.1. Alternativa 1: Regularización Solo con Microchip (sin UELN)

```plantuml
@startuml UC03_Alt_SoloMicrochip
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 1 — Regularización Solo con Microchip (疾風)

participant "RegularizationCoordinator" as RegCoord
participant "RegulatoryValidator" as RegVal
participant "SENASA" as SENASA
participant "StudBook" as StudBook

RegCoord -> RegVal : MSG-ALT-001: validateRegulatorily(identifiers)\n{solo microchip}
activate RegVal

RegVal -> SENASA : MSG-ALT-002: validateMicrochip(microchip)\n{REST}
activate SENASA
SENASA --> RegVal : MSG-ALT-003: return SENASAResponse\n{valido: true}
deactivate SENASA

note right of RegVal
  **RF-UMA-03-072:**
  UELN es opcional
  Se omite validación
  con Stud Book
end note

RegVal --> RegCoord : MSG-ALT-004: return Result<void>\n{[validación regulatoria OK]}
deactivate RegVal

... (Continúa flujo principal desde MSG-042) ...

@enduml
```

**Diferencias con Happy Path:**
- **MSG-ALT-001**: Solo se valida microchip
- **MSG-ALT-002, MSG-003**: Solo se llama a SENASA
- Se omite la llamada a Stud Book

---

### 6.2. Alternativa 2: Regularización Solo con UELN (sin Microchip)

```plantuml
@startuml UC03_Alt_SoloUELN
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 2 — Regularización Solo con UELN (疾風)

participant "RegularizationCoordinator" as RegCoord
participant "RegulatoryValidator" as RegVal
participant "SENASA" as SENASA
participant "StudBook" as StudBook

RegCoord -> RegVal : MSG-ALT-UELN-001: validateRegulatorily(identifiers)\n{solo UELN}
activate RegVal

RegVal -> StudBook : MSG-ALT-UELN-002: validateUELN(ueln)\n{REST}
activate StudBook
StudBook --> RegVal : MSG-ALT-UELN-003: return StudBookResponse\n{valido: true}
deactivate StudBook

note right of RegVal
  **RF-UMA-03-073:**
  Microchip es opcional
  Se omite validación
  con SENASA
end note

RegVal --> RegCoord : MSG-ALT-UELN-004: return Result<void>\n{[validación regulatoria OK]}
deactivate RegVal

... (Continúa flujo principal desde MSG-042) ...

@enduml
```

**Diferencias con Happy Path:**
- **MSG-ALT-UELN-001**: Solo se valida UELN
- **MSG-ALT-UELN-002, MSG-003**: Solo se llama a Stud Book
- Se omite la llamada a SENASA

---

### 6.3. Alternativa 3: Regularización con Genealogía Completa

```plantuml
@startuml UC03_Alt_Genealogia
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 3 — Regularización con Genealogía (疾風)

participant "RegularizationCoordinator" as RegCoord
participant "GenealogyValidator" as GeneVal
participant "Equino" as Equino
participant "Genealogia" as Geneal

RegCoord -> GeneVal : MSG-ALT-GEN-001: validateGenealogy(genealogia)\n{SLA: <100ms}
activate GeneVal

GeneVal -> GeneVal : MSG-ALT-GEN-002: validateParentsExist(padreDID, madreDID)\n{Self message}

GeneVal -> Equino : MSG-ALT-GEN-003: findByDID(padreDID)\nfindByDID(madreDID)\n{DB Queries}
activate Equino
Equino --> GeneVal : MSG-ALT-GEN-004: return Equinos[]\n{padre y madre encontrados}
deactivate Equino

GeneVal -> GeneVal : MSG-ALT-GEN-005: calculateConsanguinityCoefficient()\n{return: 0.0625}

alt [Coeficiente < 0.25]
    GeneVal --> RegCoord : MSG-ALT-GEN-006: return Result<void>\n{[genealogía válida]}
else [Coeficiente >= 0.25]
    GeneVal --> RegCoord : MSG-ALT-GEN-007: return Result.fail()\n{[consanguinidad alta]}
end

deactivate GeneVal

... (Continúa flujo principal, creando entidad Genealogia en persistencia) ...

@enduml
```

**Mensajes adicionales:**
- **MSG-ALT-GEN-001 a MSG-ALT-GEN-007**: Validación de genealogía y coeficiente de consanguinidad

---

### 6.4. Alternativa 4: Regularización con Documentos Adicionales

```plantuml
@startuml UC03_Alt_Documentos
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 4 — Regularización con Documentos (疾風)

participant "RegularizationCoordinator" as RegCoord
participant "DocumentManager" as DocMgr
participant "S3 WORM" as S3
participant "DocumentoEquino" as Doc

RegCoord -> DocMgr : MSG-ALT-DOC-001: processDocuments(documentos)\n{SLA: <2000ms}
activate DocMgr

loop Para cada documento (1..N)
    DocMgr -> S3 : MSG-ALT-DOC-002: uploadDocument(documento)\n{Multipart upload}
    activate S3
    S3 --> DocMgr : MSG-ALT-DOC-003: return url\n{s3://hayate-worm/...}
    deactivate S3
    
    DocMgr -> DocMgr : MSG-ALT-DOC-004: calculateSHA512(documento)\n{Self message}
    
    DocMgr -> Doc : MSG-ALT-DOC-005: create(tipo, url, hash)\n{Entity creation}
    activate Doc
    Doc --> DocMgr : MSG-ALT-DOC-006: return DocumentoEquino
    deactivate Doc
end

DocMgr --> RegCoord : MSG-ALT-DOC-007: return Result<Documentos[]>\n{[documentos procesados]}
deactivate DocMgr

... (Continúa flujo principal, vinculando documentos en persistencia) ...

@enduml
```

**Mensajes adicionales:**
- **MSG-ALT-DOC-001 a MSG-ALT-DOC-007**: Procesamiento y almacenamiento de documentos adicionales

---

### 6.5. Alternativa 5: Idempotency Key (Reintento)

```plantuml
@startuml UC03_Alt_Idempotency
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 5 — Idempotency Key (疾風)

actor "Coordinador" as Coord
participant "WebForm" as WebForm
participant "API Endpoint" as API
participant "RegularizationCoordinator" as RegCoord
participant "Redis Cache" as Redis

Coord -> WebForm : MSG-ALT-IDEM-001: reenviarRegularizacion()\n{mismo Idempotency-Key}
WebForm -> API : MSG-ALT-IDEM-002: POST /v1/equinos/nn/{id}/regularizar\n{Idempotency-Key: "idem-123"}
API -> RegCoord : MSG-ALT-IDEM-003: regularizarEquinoNN(command, idempotencyKey)

RegCoord -> Redis : MSG-ALT-IDEM-004: get(idempotencyKey)\n{TTL: 24h}
activate Redis
Redis --> RegCoord : MSG-ALT-IDEM-005: return cachedResponse\n{HTTP 200 + EquinoRegularizadoResponse}
deactivate Redis

alt [cache hit]
    RegCoord -> API : MSG-ALT-IDEM-006: return cachedResponse
    API -> WebForm : MSG-ALT-IDEM-007: return 200 (cached)
    WebForm -> Coord : MSG-ALT-IDEM-008: showConfirmation(equino)
else [cache miss]
    RegCoord -> RegCoord : MSG-ALT-IDEM-009: continuarFlujoPrincipal()\n{desde MSG-004}
end

note right of Redis
  **RF-UMA-03-076:**
  **ADR-API-006:**
  TTL: 24 horas
  Key: idempotency_key
end note

@enduml
```

**Diferencias con Happy Path:**
- **MSG-ALT-IDEM-004**: Consulta cache Redis con idempotency key
- **MSG-ALT-IDEM-005**: Retorna respuesta cacheada si existe
- **Fragmento alt**: Cache hit vs. cache miss

---

### 6.6. Alternativa 6: Modo Dry-Run

```plantuml
@startuml UC03_Alt_DryRun
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 6 — Modo Dry-Run (疾風)

actor "Coordinador" as Coord
participant "WebForm" as WebForm
participant "API Endpoint" as API
participant "RegularizationCoordinator" as RegCoord
participant "EquinoValidator" as EquinoVal
participant "DeadlineValidator" as DeadlineVal

Coord -> WebForm : MSG-ALT-DRY-001: iniciarDryRun()
WebForm -> API : MSG-ALT-DRY-002: POST /v1/equinos/nn/{id}/regularizar\n{X-Dry-Run: true}
API -> RegCoord : MSG-ALT-DRY-003: regularizarEquinoNN(command, dryRun: true)

RegCoord -> EquinoVal : MSG-ALT-DRY-004: validateEquinoNN(equinoNNId)
EquinoVal --> RegCoord : MSG-ALT-DRY-005: return Result<void>\n{[equino válido]}

RegCoord -> DeadlineVal : MSG-ALT-DRY-006: validateDeadline(equinoNN)
DeadlineVal --> RegCoord : MSG-ALT-DRY-007: return Result<void>\n{[deadline vigente]}

alt [dryRun = true]
    RegCoord -> RegCoord : MSG-ALT-DRY-008: skipPersistence()\nskipEventEmission()\nskipSealing()\nskipNotifications()\n{Self message}
    RegCoord -> API : MSG-ALT-DRY-009: return ValidationResponse\n{HTTP 200, válido: true,\nwarnings: []}
    API -> WebForm : MSG-ALT-DRY-010: return 200 + validation details
    WebForm -> Coord : MSG-ALT-DRY-011: showValidationResult()
end

note right of RegCoord
  **RF-UMA-03-077:**
  Sin efectos secundarios
  Solo validación
end note

@enduml
```

**Diferencias con Happy Path:**
- **MSG-ALT-DRY-008**: Salta persistencia, emisión de eventos, sellado y notificaciones
- **Respuesta**: HTTP 200 en lugar de HTTP 200 con datos reales
- **Sin side effects**: No se migra DID, no se actualiza estado

---

## 7. Diagramas de Secuencia de Flujos de Excepción

### 7.1. Excepción 1: Actor no Autenticado

```plantuml
@startuml UC03_Exc_NoAuth
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 1 — Actor no Autenticado (疾風)

actor "Coordinador" as Coord
participant "WebForm" as WebForm
participant "API Endpoint" as API
participant "RegularizationCoordinator" as RegCoord
participant "AuthenticationValidator" as AuthVal
participant "SHUGO IAM" as SHUGO
participant "KIZUSHI" as KIZUSHI

Coord -> WebForm : MSG-EXC-001: iniciarRegularizacion()\n{sin token}
WebForm -> API : MSG-EXC-002: POST /v1/equinos/nn/{id}/regularizar\n{sin Authorization header}
API -> RegCoord : MSG-EXC-003: regularizarEquinoNN(command)

RegCoord -> AuthVal : MSG-EXC-004: validateToken(token)\n{token: null}
AuthVal -> AuthVal : MSG-EXC-005: validarPresenciaToken()\n{return: false}
AuthVal --> RegCoord : MSG-EXC-006: return Result.fail()\n{[token ausente]}

RegCoord -> API : MSG-EXC-007: return Error\n{HTTP 401 AUTHENTICATION_REQUIRED}
API -> WebForm : MSG-EXC-008: return 401 + error details
WebForm -> Coord : MSG-EXC-009: showError("Autenticación requerida")

RegCoord -> KIZUSHI : MSG-EXC-010: logIntentoFallido(\ntype: "AuthenticationFailed",\nactor: null,\nip: "192.168.1.1")\n{Async}
activate KIZUSHI
KIZUSHI --> RegCoord : MSG-EXC-011: return confirmation
deactivate KIZUSHI

note right of AuthVal
  **RF-UMA-03-068:**
  **RNF-UMA-03-032:**
  Log en KIZUSHI
end note

@enduml
```

**Diferencias con Happy Path:**
- **MSG-EXC-005**: AuthenticationValidator detecta token ausente
- **MSG-EXC-007**: Retorna HTTP 401 en lugar de continuar
- **MSG-EXC-010**: Log de intento fallido en KIZUSHI

---

### 7.2. Excepción 2: Actor sin Permisos de Regularización

```plantuml
@startuml UC03_Exc_SinPermisos
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 2 — Sin Permisos de Regularización (疾風)

actor "Coordinador" as Coord
participant "WebForm" as WebForm
participant "API Endpoint" as API
participant "RegularizationCoordinator" as RegCoord
participant "AuthorizationValidator" as AuthzVal
participant "SHUGO IAM" as SHUGO
participant "KIZUSHI" as KIZUSHI

Coord -> WebForm : MSG-EXC-PERM-001: iniciarRegularizacion()
WebForm -> API : MSG-EXC-PERM-002: POST /v1/equinos/nn/{id}/regularizar
API -> RegCoord : MSG-EXC-PERM-003: regularizarEquinoNN(command)

RegCoord -> AuthzVal : MSG-EXC-PERM-004: checkPermission(claims, "uma:equino:regularize")
AuthzVal -> SHUGO : MSG-EXC-PERM-005: evaluatePolicies(claims)
SHUGO --> AuthzVal : MSG-EXC-PERM-006: return Decision\n{deny}

AuthzVal --> RegCoord : MSG-EXC-PERM-007: return Result.fail()\n{[permisos insuficientes]}

RegCoord -> API : MSG-EXC-PERM-008: return Error\n{HTTP 403 INSUFFICIENT_PERMISSIONS}
API -> WebForm : MSG-EXC-PERM-009: return 403 + error details
WebForm -> Coord : MSG-EXC-PERM-010: showError("Permisos insuficientes")

RegCoord -> KIZUSHI : MSG-EXC-PERM-011: logIntentoFallido(\ntype: "AuthorizationViolation",\nactor: actorDID)
activate KIZUSHI
KIZUSHI --> RegCoord : MSG-EXC-PERM-012: return confirmation
deactivate KIZUSHI

note right of AuthzVal
  **RF-UMA-03-069:**
  **RNF-UMA-03-033:**
  Log en KIZUSHI
end note

@enduml
```

**Diferencias con Happy Path:**
- **MSG-EXC-PERM-006**: SHUGO retorna decisión "deny"
- **MSG-EXC-PERM-008**: Retorna HTTP 403 en lugar de continuar
- **MSG-EXC-PERM-011**: Log de intento fallido en KIZUSHI

---

### 7.3. Excepción 3: Equino NN No Existe

```plantuml
@startuml UC03_Exc_EquinoNoExiste
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 3 — Equino NN No Existe (疾風)

participant "RegularizationCoordinator" as RegCoord
participant "EquinoValidator" as EquinoVal
participant "Equino" as Equino

RegCoord -> EquinoVal : MSG-EXC-EQ-001: validateEquinoNN(equinoNNId)
EquinoVal -> Equino : MSG-EXC-EQ-002: findById(equinoNNId)\n{DB Query}
activate Equino
Equino --> EquinoVal : MSG-EXC-EQ-003: return null\n{[equino no encontrado]}
deactivate Equino

EquinoVal --> RegCoord : MSG-EXC-EQ-004: return Result.fail()\n{[equino no existe]}

RegCoord -> API : MSG-EXC-EQ-005: return HTTP 404\n{EQUINO_NN_NOT_FOUND}

note right of EquinoVal
  **RF-UMA-03-064:**
  **Excepción 4a**
end note

@enduml
```

**Diferencias con Happy Path:**
- **MSG-EXC-EQ-003**: Equino retorna null
- **MSG-EXC-EQ-005**: Retorna HTTP 404

---

### 7.4. Excepción 4: Equino No Está en Estado NN

```plantuml
@startuml UC03_Exc_EstadoInvalido
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 4 — Equino No Está en Estado NN (疾風)

participant "RegularizationCoordinator" as RegCoord
participant "EquinoValidator" as EquinoVal
participant "Equino" as Equino

RegCoord -> EquinoVal : MSG-EXC-EST-001: validateEquinoNN(equinoNNId)
EquinoVal -> Equino : MSG-EXC-EST-002: findById(equinoNNId)
Equino --> EquinoVal : MSG-EXC-EST-003: return Equino\n{estadoVital: Activo}

EquinoVal -> Equino : MSG-EXC-EST-004: validateEstadoVital(NN)
Equino --> EquinoVal : MSG-EXC-EST-005: return Result.fail()\n{[estado no es NN]}

EquinoVal --> RegCoord : MSG-EXC-EST-006: return Result.fail()\n{[estado inválido]}

RegCoord -> API : MSG-EXC-EST-007: return HTTP 409\n{INVALID_STATE_TRANSITION}

note right of EquinoVal
  **RF-UMA-03-065:**
  **Excepción 5a**
end note

@enduml
```

**Diferencias con Happy Path:**
- **MSG-EXC-EST-003**: Equino retorna estado "Activo" en lugar de "NN"
- **MSG-EXC-EST-005**: Validación de estado vital falla
- **MSG-EXC-EST-007**: Retorna HTTP 409

---

### 7.5. Excepción 5: Deadline de Regularización Vencido

```plantuml
@startuml UC03_Exc_DeadlineVencido
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 5 — Deadline de Regularización Vencido (疾風)

participant "RegularizationCoordinator" as RegCoord
participant "DeadlineValidator" as DeadlineVal
participant "Equino" as Equino
participant "SENASA" as SENASA
participant "KIZUSHI" as KIZUSHI

RegCoord -> DeadlineVal : MSG-EXC-DEAD-001: validateDeadline(equinoNN)
DeadlineVal -> DeadlineVal : MSG-EXC-DEAD-002: calculateDeadline(fechaRegistro)\nisDeadlineExceeded()\n{return: true}

DeadlineVal --> RegCoord : MSG-EXC-DEAD-003: return Result.fail()\n{[deadline vencido]}

RegCoord -> SENASA : MSG-EXC-DEAD-004: notifyDeadlineExceeded(equinoNN)\n{REST, async}
activate SENASA
SENASA --> RegCoord : MSG-EXC-DEAD-005: return confirmation
deactivate SENASA

RegCoord -> KIZUSHI : MSG-EXC-DEAD-006: logNonCompliance(equinoNN)\n{Async}
activate KIZUSHI
KIZUSHI --> RegCoord : MSG-EXC-DEAD-007: return confirmation
deactivate KIZUSHI

RegCoord -> Equino : MSG-EXC-DEAD-008: updateEstadoVital(NoRegularizado)\n{Entity update}
activate Equino
Equino --> RegCoord : MSG-EXC-DEAD-009: return Result<void>\n{[estado actualizado]}
deactivate Equino

RegCoord -> API : MSG-EXC-DEAD-010: return HTTP 422\n{DEADLINE_EXCEEDED}

note right of DeadlineVal
  **RF-UMA-03-066:**
  **Excepción 5b**
  **REG: Ley 14.346**
  **REG: SENASA Res. 211/2019**
end note

@enduml
```

**Diferencias con Happy Path:**
- **MSG-EXC-DEAD-002**: DeadlineValidator detecta deadline vencido
- **MSG-EXC-DEAD-004**: Notificación automática a SENASA
- **MSG-EXC-DEAD-006**: Log de incumplimiento en KIZUSHI
- **MSG-EXC-DEAD-008**: Actualización de estado a "No Regularizado"
- **MSG-EXC-DEAD-010**: Retorna HTTP 422

---

### 7.6. Excepción 6: Legal Hold Activo sin Resolver

```plantuml
@startuml UC03_Exc_LegalHoldActivo
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 6 — Legal Hold Activo sin Resolver (疾風)

participant "RegularizationCoordinator" as RegCoord
participant "LegalHoldValidator" as LegalHoldVal
participant "HOUSHI" as HOUSHI

RegCoord -> LegalHoldVal : MSG-EXC-LH-001: validateLegalHold(equinoNN)
LegalHoldVal -> HOUSHI : MSG-EXC-LH-002: validateDenuncia(denunciaId)\n{REST}
activate HOUSHI
HOUSHI --> LegalHoldVal : MSG-EXC-LH-003: return DenunciaStatus\n{archivada: false}
deactivate HOUSHI

LegalHoldVal --> RegCoord : MSG-EXC-LH-004: return Result.fail()\n{[legal hold activo]}

RegCoord -> API : MSG-EXC-LH-005: return HTTP 403\n{LEGAL_HOLD_ACTIVE}

note right of LegalHoldVal
  **RF-UMA-03-067:**
  **Excepción 6a**
  **REG: Ley 14.346 Art. 5**
end note

@enduml
```

**Diferencias con Happy Path:**
- **MSG-EXC-LH-003**: HOUSHI retorna denuncia no archivada
- **MSG-EXC-LH-005**: Retorna HTTP 403

---

### 7.7. Excepción 7: Identificadores con Formato Inválido

```plantuml
@startuml UC03_Exc_IdentificadoresInvalidos
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 7 — Identificadores con Formato Inválido (疾風)

participant "RegularizationCoordinator" as RegCoord
participant "IdentifierValidator" as IdVal
participant "MicrochipValidator" as MicroVal
participant "UELNValidator" as UELNVal

RegCoord -> IdVal : MSG-EXC-ID-001: validateIdentifiers(identifiers)
IdVal -> MicroVal : MSG-EXC-ID-002: validate(microchip)
MicroVal -> MicroVal : MSG-EXC-ID-003: validateFormat(ISO 11784/11785)\nvalidateChecksumLuhn()\n{return: false}
MicroVal --> IdVal : MSG-EXC-ID-004: return Result.fail()\n{[microchip inválido]}

IdVal --> RegCoord : MSG-EXC-ID-005: return Result.fail()\n{[identificadores inválidos]}

RegCoord -> API : MSG-EXC-ID-006: return HTTP 400\n{VALIDATION_ERROR}

note right of MicroVal
  **RF-UMA-03-063:**
  **Excepciones 8a, 8b**
end note

@enduml
```

**Diferencias con Happy Path:**
- **MSG-EXC-ID-003**: MicrochipValidator detecta formato inválido
- **MSG-EXC-ID-006**: Retorna HTTP 400

---

### 7.8. Excepción 8: Identificadores Duplicados

```plantuml
@startuml UC03_Exc_Duplicados
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 8 — Identificadores Duplicados (疾風)

participant "RegularizationCoordinator" as RegCoord
participant "UniquenessChecker" as UniqCheck
participant "Identificador" as Identif

RegCoord -> UniqCheck : MSG-EXC-DUP-001: checkUniqueness(identifiers)
UniqCheck -> Identif : MSG-EXC-DUP-002: findByMicrochip(microchip)\n{DB Query}
activate Identif
Identif --> UniqCheck : MSG-EXC-DUP-003: return Identificador\n{[duplicado encontrado]}
deactivate Identif

UniqCheck --> RegCoord : MSG-EXC-DUP-004: return Result.fail()\n{[duplicado detectado]}

RegCoord -> API : MSG-EXC-DUP-005: return HTTP 409\n{DUPLICATE_RESOURCE}

note right of UniqCheck
  **RF-UMA-03-014:**
  **Excepciones 9a, 9b**
end note

@enduml
```

**Diferencias con Happy Path:**
- **MSG-EXC-DUP-003**: Identificador retorna duplicado encontrado
- **MSG-EXC-DUP-005**: Retorna HTTP 409

---

### 7.9. Excepción 9: SENASA API no Responde

```plantuml
@startuml UC03_Exc_SENASANoResponde
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 9 — SENASA API no Responde (疾風)

participant "RegularizationCoordinator" as RegCoord
participant "RegulatoryValidator" as RegVal
participant "SENASA" as SENASA

RegCoord -> RegVal : MSG-EXC-SEN-001: validateRegulatorily(identifiers)
RegVal -> SENASA : MSG-EXC-SEN-002: validateMicrochip(microchip)\n{REST, timeout 2s}
activate SENASA

alt [SENASA disponible]
    SENASA --> RegVal : MSG-EXC-SEN-003: return SENASAResponse\n{valido: true}
    RegVal --> RegCoord : MSG-EXC-SEN-004: return Result<void>\n{[validación OK]}
else [SENASA no disponible]
    SENASA --> RegVal : MSG-EXC-SEN-005: return Error\n{timeout OR 503}
    RegVal -> RegVal : MSG-EXC-SEN-006: activateCircuitBreaker(SENASA)\n{Self message}
    RegVal -> RegVal : MSG-EXC-SEN-007: handleFallback(microchip)\n{Self message}
    RegVal --> RegCoord : MSG-EXC-SEN-008: return Result<void>\n{[validación local + flag]}
end

deactivate SENASA

note right of RegVal
  **RF-UMA-03-078:**
  **Excepción 10a**
  **REG: SENASA Res. 211/2019**
end note

@enduml
```

**Diferencias con Happy Path:**
- **MSG-EXC-SEN-005**: SENASA retorna error
- **MSG-EXC-SEN-006**: Circuit breaker se activa
- **MSG-EXC-SEN-007**: Fallback a validación local + flag
- **MSG-EXC-SEN-008**: Continúa con flag `pending_senasa_verification`

---

### 7.10. Excepción 10: Stud Book API no Responde

```plantuml
@startuml UC03_Exc_StudBookNoResponde
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 10 — Stud Book API no Responde (疾風)

participant "RegularizationCoordinator" as RegCoord
participant "RegulatoryValidator" as RegVal
participant "StudBook" as StudBook

RegCoord -> RegVal : MSG-EXC-SB-001: validateRegulatorily(identifiers)
RegVal -> StudBook : MSG-EXC-SB-002: validateUELN(ueln)\n{REST, timeout 2s}
activate StudBook

alt [Stud Book disponible]
    StudBook --> RegVal : MSG-EXC-SB-003: return StudBookResponse\n{valido: true}
    RegVal --> RegCoord : MSG-EXC-SB-004: return Result<void>\n{[validación OK]}
else [Stud Book no disponible]
    StudBook --> RegVal : MSG-EXC-SB-005: return Error\n{timeout OR 503}
    RegVal -> RegVal : MSG-EXC-SB-006: activateCircuitBreaker(StudBook)\n{Self message}
    RegVal -> RegVal : MSG-EXC-SB-007: handleFallback(ueln)\n{Self message}
    RegVal --> RegCoord : MSG-EXC-SB-008: return Result<void>\n{[validación local + flag]}
end

deactivate StudBook

note right of RegVal
  **RF-UMA-03-079:**
  **Excepción 11a**
end note

@enduml
```

**Diferencias con Happy Path:**
- **MSG-EXC-SB-005**: Stud Book retorna error
- **MSG-EXC-SB-006**: Circuit breaker se activa
- **MSG-EXC-SB-007**: Fallback a validación local + flag
- **MSG-EXC-SB-008**: Continúa con flag `pending_studbook_verification`

---

### 7.11. Excepción 11: Migración de DID Falla

```plantuml
@startuml UC03_Exc_DIDMigrationFalla
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 11 — Migración de DID Falla (疾風)

participant "RegularizationCoordinator" as RegCoord
participant "DIDMigrator" as DIDMig
participant "KIZUSHI" as KIZUSHI

RegCoord -> DIDMig : MSG-EXC-DID-001: migrateDID(equinoNN)
DIDMig -> DIDMig : MSG-EXC-DID-002: generateDIDDefinitivo()\n{UUID v4}
DIDMig -> KIZUSHI : MSG-EXC-DID-003: publishDIDDocument(didDefinitivo, document)\n{DID Protocol}
activate KIZUSHI

loop Reintentar hasta 3 veces [1..3]
    KIZUSHI --> DIDMig : MSG-EXC-DID-004: return Error\n{colisión OR error}
    DIDMig -> DIDMig : MSG-EXC-DID-005: generateNuevoDID()\n{Self message}
    DIDMig -> KIZUSHI : MSG-EXC-DID-006: publishDIDDocument(nuevoDID, document)\n{retry}
end

KIZUSHI --> DIDMig : MSG-EXC-DID-007: return Error\n{[falla tras 3 retries]}
deactivate KIZUSHI

DIDMig --> RegCoord : MSG-EXC-DID-008: return Result.fail()\n{[migración fallida]}

RegCoord -> API : MSG-EXC-DID-009: return HTTP 500\n{DID_MIGRATION_FAILED}

note right of DIDMig
  **RF-UMA-03-083:**
  **Excepción 14a**
end note

@enduml
```

**Diferencias con Happy Path:**
- **MSG-EXC-DID-004**: KIZUSHI retorna error
- **Loop**: Reintentar hasta 3 veces con nuevos UUIDs
- **MSG-EXC-DID-009**: Retorna HTTP 500

---

### 7.12. Excepción 12: Actualización de Estado Vital Falla

```plantuml
@startuml UC03_Exc_EstadoVitalFalla
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 12 — Actualización de Estado Vital Falla (疾風)

participant "RegularizationCoordinator" as RegCoord
participant "StateTransitionManager" as StateMgr
participant "Equino" as Equino

RegCoord -> StateMgr : MSG-EXC-ESTV-001: updateState(equinoNN, identifiers)
StateMgr -> Equino : MSG-EXC-ESTV-002: transitionState(NN, Activo)\n{State Machine}
activate Equino
Equino --> StateMgr : MSG-EXC-ESTV-003: return Result.fail()\n{[transición inválida]}
deactivate Equino

StateMgr --> RegCoord : MSG-EXC-ESTV-004: return Result.fail()\n{[actualización fallida]}

RegCoord -> API : MSG-EXC-ESTV-005: return HTTP 422\n{INVALID_STATE_TRANSITION}

note right of StateMgr
  **RF-UMA-03-084:**
  **Excepción 17a**
end note

@enduml
```

**Diferencias con Happy Path:**
- **MSG-EXC-ESTV-003**: Equino retorna transición inválida
- **MSG-EXC-ESTV-005**: Retorna HTTP 422

---

### 7.13. Excepción 13: Cancelación de Alertas Falla

```plantuml
@startuml UC03_Exc_CancelacionAlertasFalla
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 13 — Cancelación de Alertas Falla (疾風)

participant "RegularizationCoordinator" as RegCoord
participant "AlertCanceller" as AlertCancel
participant "Alert Scheduler" as AlertSched
participant "KIZUSHI" as KIZUSHI

RegCoord -> AlertCancel : MSG-EXC-ALERT-001: cancelAlerts(equinoNNId)
AlertCancel -> AlertSched : MSG-EXC-ALERT-002: cancelAlerts(alertas)\n{REST}
activate AlertSched
AlertSched --> AlertCancel : MSG-EXC-ALERT-003: return Error\n{timeout OR 503}
deactivate AlertSched

AlertCancel -> KIZUSHI : MSG-EXC-ALERT-004: logError(type: "AlertCancellationFailed")\n{Async}
activate KIZUSHI
KIZUSHI --> AlertCancel : MSG-EXC-ALERT-005: return confirmation
deactivate KIZUSHI

AlertCancel --> RegCoord : MSG-EXC-ALERT-006: return Result.fail()\n{[cancelación fallida]}

note right of AlertCancel
  **RF-UMA-03-085:**
  **Excepción 18a**
  Continúa asincrónicamente
end note

RegCoord -> RegCoord : MSG-EXC-ALERT-007: continuarConRegularizacion()\n{Self message}

... (Continúa flujo principal) ...

@enduml
```

**Diferencias con Happy Path:**
- **MSG-EXC-ALERT-003**: Alert Scheduler retorna error
- **MSG-EXC-ALERT-004**: Log de error en KIZUSHI
- **MSG-EXC-ALERT-007**: Continúa con regularización (alertas se cancelan asincrónicamente)

---

### 7.14. Excepción 14: Resolución de Legal Hold Falla

```plantuml
@startuml UC03_Exc_LegalHoldFalla
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 14 — Resolución de Legal Hold Falla (疾風)

participant "RegularizationCoordinator" as RegCoord
participant "LegalHoldResolver" as LegalHoldRes
participant "HOUSHI" as HOUSHI

RegCoord -> LegalHoldRes : MSG-EXC-LHRES-001: resolveLegalHold(equinoNN)
LegalHoldRes -> HOUSHI : MSG-EXC-LHRES-002: validateDenunciaArchived(denunciaId)\n{REST, timeout 2s}
activate HOUSHI
HOUSHI --> LegalHoldRes : MSG-EXC-LHRES-003: return Error\n{timeout OR 503}
deactivate HOUSHI

LegalHoldRes -> LegalHoldRes : MSG-EXC-LHRES-004: activateCircuitBreaker(HOUSHI)\n{Self message}

LegalHoldRes --> RegCoord : MSG-EXC-LHRES-005: return Result.fail()\n{[HOUSHI no disponible]}

RegCoord -> API : MSG-EXC-LHRES-006: return HTTP 202\n{LEGAL_HOLD_PENDING}

note right of LegalHoldRes
  **RF-UMA-03-086:**
  **Excepción 19a**
end note

@enduml
```

**Diferencias con Happy Path:**
- **MSG-EXC-LHRES-003**: HOUSHI retorna error
- **MSG-EXC-LHRES-004**: Circuit breaker se activa
- **MSG-EXC-LHRES-006**: Retorna HTTP 202 (Legal Hold pendiente de resolución manual)

---

### 7.15. Excepción 15: KIZUSHI no Disponible

```plantuml
@startuml UC03_Exc_KIZUSHINoDisp
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 15 — KIZUSHI no Disponible (疾風)

participant "RegularizationCoordinator" as RegCoord
participant "SealingManager" as SealMgr
participant "KIZUSHI" as KIZUSHI
participant "Local Buffer" as Buffer
participant "Dead Letter Queue" as DLQ

RegCoord -> SealMgr : MSG-EXC-KIZ-001: sealEvents(events)

SealMgr -> KIZUSHI : MSG-EXC-KIZ-002: sealWithPQC(events)\n{timeout 1s}
activate KIZUSHI

alt [KIZUSHI disponible]
    KIZUSHI --> SealMgr : MSG-EXC-KIZ-003: return ltv_archive_refs
    SealMgr --> RegCoord : MSG-EXC-KIZ-004: return Result<LTVArchive[]>\n{[sellado OK]}
else [KIZUSHI no disponible]
    KIZUSHI --> SealMgr : MSG-EXC-KIZ-005: return Error\n{timeout OR connection refused}
    
    loop Retry with Exponential Backoff [1..3]
        SealMgr -> KIZUSHI : MSG-EXC-KIZ-006: retrySeal(events)\n{backoff: 1s, 2s, 4s}
        KIZUSHI --> SealMgr : MSG-EXC-KIZ-007: return Error
    end
    
    alt [3 retries fallan]
        SealMgr -> Buffer : MSG-EXC-KIZ-008: bufferEvents(events)\n{máx 1000 eventos}
        Buffer --> SealMgr : MSG-EXC-KIZ-009: return confirmation
        SealMgr -> DLQ : MSG-EXC-KIZ-010: sendToDLQ(events)\n{alert SRE}
        SealMgr --> RegCoord : MSG-EXC-KIZ-011: return Result<LTVArchive[]>\n{[eventos en DLQ]}
        RegCoord -> API : MSG-EXC-KIZ-012: return HTTP 202\n{EVENT_PENDING}
    else [retry exitoso]
        KIZUSHI --> SealMgr : MSG-EXC-KIZ-013: return ltv_archive_refs
        SealMgr --> RegCoord : MSG-EXC-KIZ-014: return Result<LTVArchive[]>\n{[sellado OK]}
        RegCoord -> API : MSG-EXC-KIZ-015: return HTTP 200
    end
end

deactivate KIZUSHI

note right of Buffer
  **RF-UMA-03-080:**
  **Excepción 27a, 27b**
  Buffer + retry + DLQ
end note

@enduml
```

**Diferencias con Happy Path:**
- **MSG-EXC-KIZ-005**: KIZUSHI retorna error
- **Loop**: 3 reintentos con exponential backoff (1s, 2s, 4s)
- **MSG-EXC-KIZ-008**: Eventos bufferizados localmente
- **MSG-EXC-KIZ-010**: Eventos enviados a DLQ si retries fallan
- **Respuesta**: HTTP 202 en lugar de HTTP 200

---

### 7.16. Excepción 16: SHUGO IAM no Disponible

```plantuml
@startuml UC03_Exc_SHUGONoDisp
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 16 — SHUGO IAM no Disponible (疾風)

participant "RegularizationCoordinator" as RegCoord
participant "AuthenticationValidator" as AuthVal
participant "SHUGO IAM" as SHUGO

RegCoord -> AuthVal : MSG-EXC-SHUGO-001: validateToken(token)

AuthVal -> SHUGO : MSG-EXC-SHUGO-002: introspectToken(token)\n{timeout 500ms}
activate SHUGO

alt [SHUGO disponible]
    SHUGO --> AuthVal : MSG-EXC-SHUGO-003: return Claims
    AuthVal --> RegCoord : MSG-EXC-SHUGO-004: return Result<Claims>
else [SHUGO no disponible]
    SHUGO --> AuthVal : MSG-EXC-SHUGO-005: return Error\n{timeout OR 503}
    AuthVal --> RegCoord : MSG-EXC-SHUGO-006: return Result.fail()\n{[SHUGO unavailable]}
    RegCoord -> API : MSG-EXC-SHUGO-007: return HTTP 503\n{SERVICE_UNAVAILABLE}
    API -> API : MSG-EXC-SHUGO-008: addHeader("Retry-After: 60")
end

deactivate SHUGO

note right of SHUGO
  **RF-UMA-03-081:**
  **Excepción 2a-SH**
end note

@enduml
```

**Diferencias con Happy Path:**
- **MSG-EXC-SHUGO-005**: SHUGO retorna error
- **MSG-EXC-SHUGO-007**: Retorna HTTP 503
- **MSG-EXC-SHUGO-008**: Incluye header Retry-After

---

### 7.17. Excepción 17: Base de Datos Falla

```plantuml
@startuml UC03_Exc_BDFalla
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 17 — Base de Datos Falla (疾風)

participant "RegularizationCoordinator" as RegCoord
participant "PersistenceManager" as PersistMgr
participant "PostgreSQL" as DB
participant "KIZUSHI" as KIZUSHI

RegCoord -> PersistMgr : MSG-EXC-BD-001: persistData(equinoNN, identifiers)

PersistMgr -> DB : MSG-EXC-BD-002: BEGIN TRANSACTION
DB --> PersistMgr : MSG-EXC-BD-003: return transactionId

PersistMgr -> DB : MSG-EXC-BD-004: UPDATE equinos\nINSERT identificadores\nINSERT historial_estados\n...
DB --> PersistMgr : MSG-EXC-BD-005: return Error\n{connection timeout}

PersistMgr -> DB : MSG-EXC-BD-006: ROLLBACK TRANSACTION
DB --> PersistMgr : MSG-EXC-BD-007: return confirmation

PersistMgr --> RegCoord : MSG-EXC-BD-008: return Result.fail()\n{[database error]}

RegCoord -> API : MSG-EXC-BD-009: return HTTP 500\n{INTERNAL_ERROR}

RegCoord -> KIZUSHI : MSG-EXC-BD-010: logFalloBD(\ntype: "DatabaseError",\nerror: "connection timeout")\n{Async}
activate KIZUSHI
KIZUSHI --> RegCoord : MSG-EXC-BD-011: return confirmation
deactivate KIZUSHI

note right of PersistMgr
  **RF-UMA-03-082:**
  **Excepción 17a-DB**
  ACID guarantee
  Sin side effects
end note

@enduml
```

**Diferencias con Happy Path:**
- **MSG-EXC-BD-005**: PostgreSQL retorna error
- **MSG-EXC-BD-006**: Rollback completo de transacción
- **MSG-EXC-BD-009**: Retorna HTTP 500
- **MSG-EXC-BD-010**: Log de fallo en KIZUSHI

---

### 7.18. Excepción 18: Conflicto Concurrente (Race Condition)

```plantuml
@startuml UC03_Exc_RaceCondition
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 18 — Conflicto Concurrente (疾風)

actor "Coordinador A" as CoordA
actor "Coordinador B" as CoordB
participant "API Endpoint A" as API_A
participant "API Endpoint B" as API_B
participant "RegularizationCoordinator A" as RegCoordA
participant "RegularizationCoordinator B" as RegCoordB
participant "PostgreSQL" as DB

par Requests Simultáneos
    CoordA -> API_A : MSG-EXC-RC-001: POST /v1/equinos/nn/{id}/regularizar
    API_A -> RegCoordA : MSG-EXC-RC-002: regularizarEquinoNN(command)
    
    CoordB -> API_B : MSG-EXC-RC-003: POST /v1/equinos/nn/{id}/regularizar
    API_B -> RegCoordB : MSG-EXC-RC-004: regularizarEquinoNN(command)
end

RegCoordA -> DB : MSG-EXC-RC-005: UPDATE equinos SET estado_vital = 'Activo'\nWHERE id = {id} AND version = {v}
DB --> RegCoordA : MSG-EXC-RC-006: return success\n{[primero en actualizar]}

RegCoordB -> DB : MSG-EXC-RC-007: UPDATE equinos SET estado_vital = 'Activo'\nWHERE id = {id} AND version = {v}
DB --> RegCoordB : MSG-EXC-RC-008: return Error\n{optimistic locking violation}

RegCoordA -> API_A : MSG-EXC-RC-009: return HTTP 200\n{[éxito]}
RegCoordB -> API_B : MSG-EXC-RC-010: return HTTP 409\n{CONFLICT}

note right of DB
  **RF-UMA-03-087:**
  **Excepción 17a-CONC**
  Optimistic locking previene
  actualizaciones concurrentes
end note

@enduml
```

**Diferencias con Happy Path:**
- **MSG-EXC-RC-001, MSG-EXC-RC-003**: Dos requests simultáneos
- **MSG-EXC-RC-006**: Primer request tiene éxito
- **MSG-EXC-RC-008**: Segundo request falla por optimistic locking
- **MSG-EXC-RC-010**: Retorna HTTP 409

---

### 7.19. Excepción 19: Payload Demasiado Grande

```plantuml
@startuml UC03_Exc_PayloadGrande
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 19 — Payload Demasiado Grande (疾風)

actor "Coordinador" as Coord
participant "WebForm" as WebForm
participant "API Gateway" as Gateway

Coord -> WebForm : MSG-EXC-PAY-001: submitRegularizacion()\n{body: 2MB}
WebForm -> Gateway : MSG-EXC-PAY-002: POST /v1/equinos/nn/{id}/regularizar\n{Content-Length: 2097152}

Gateway -> Gateway : MSG-EXC-PAY-003: validarTamañoPayload()\n{2MB > 1MB → false}

Gateway -> WebForm : MSG-EXC-PAY-004: return HTTP 413\n{PAYLOAD_TOO_LARGE}
WebForm -> Coord : MSG-EXC-PAY-005: showError("Payload excede 1MB")

note right of Gateway
  **RF-UMA-03-088:**
  **Excepción 7a-P**
  Límite 1MB
end note

@enduml
```

**Diferencias con Happy Path:**
- **MSG-EXC-PAY-003**: API Gateway detecta payload > 1MB
- **MSG-EXC-PAY-004**: Retorna HTTP 413

---

### 7.20. Excepción 20: Content-Type Incorrecto

```plantuml
@startuml UC03_Exc_ContentType
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 20 — Content-Type Incorrecto (疾風)

actor "Coordinador" as Coord
participant "WebForm" as WebForm
participant "API Gateway" as Gateway

Coord -> WebForm : MSG-EXC-CT-001: submitRegularizacion()\n{Content-Type: text/plain}
WebForm -> Gateway : MSG-EXC-CT-002: POST /v1/equinos/nn/{id}/regularizar\n{Content-Type: text/plain}

Gateway -> Gateway : MSG-EXC-CT-003: validarContentType()\n{text/plain ≠ application/json → false}

Gateway -> WebForm : MSG-EXC-CT-004: return HTTP 415\n{UNSUPPORTED_MEDIA_TYPE}
WebForm -> Coord : MSG-EXC-CT-005: showError("Content-Type debe ser application/json")

note right of Gateway
  **RF-UMA-03-089:**
  **Excepción 7b-CT**
  Solo application/json
end note

@enduml
```

**Diferencias con Happy Path:**
- **MSG-EXC-CT-003**: API Gateway detecta Content-Type incorrecto
- **MSG-EXC-CT-004**: Retorna HTTP 415

---

### 7.21. Excepción 21: Cross-Tenant Attempt

```plantuml
@startuml UC03_Exc_CrossTenant
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 21 — Cross-Tenant Attempt (疾風)

actor "Coordinador" as Coord
participant "WebForm" as WebForm
participant "API Endpoint" as API
participant "RegularizationCoordinator" as RegCoord
participant "AuthorizationValidator" as AuthzVal
participant "KIZUSHI" as KIZUSHI

Coord -> WebForm : MSG-EXC-CT2-001: submitRegularizacion()\n{tenant_id: "tenant-999"}
WebForm -> API : MSG-EXC-CT2-002: POST /v1/equinos/nn/{id}/regularizar\n{tenant_id: "tenant-999"}
API -> RegCoord : MSG-EXC-CT2-003: regularizarEquinoNN(command)

RegCoord -> AuthzVal : MSG-EXC-CT2-004: checkPermission(claims, action)
AuthzVal -> AuthzVal : MSG-EXC-CT2-005: validarTenantIsolation()\n{actor.tenant_id != request.tenant_id}
AuthzVal --> RegCoord : MSG-EXC-CT2-006: return Result.fail()\n{[tenant mismatch]}

RegCoord -> API : MSG-EXC-CT2-007: return HTTP 403\n{CROSS_TENANT_FORBIDDEN}
API -> WebForm : MSG-EXC-CT2-008: return 403 + error details
WebForm -> Coord : MSG-EXC-CT2-009: showError("Acceso denegado")

RegCoord -> KIZUSHI : MSG-EXC-CT2-010: logIntentoCrossTenant(\ntype: "CrossTenantAttempt",\nactor: actorDID,\nrequestedTenant: "tenant-999",\nactualTenant: "tenant-123")\n{Async}
activate KIZUSHI
KIZUSHI --> RegCoord : MSG-EXC-CT2-011: return confirmation
deactivate KIZUSHI

RegCoord -> RegCoord : MSG-EXC-CT2-012: alertarCISO()\n{Self message}

note right of AuthzVal
  **RF-UMA-03-090:**
  **Excepción 3a-T**
  **ABAC policy:**
  Tenant isolation
end note

@enduml
```

**Diferencias con Happy Path:**
- **MSG-EXC-CT2-005**: AuthorizationValidator detecta mismatch de tenant
- **MSG-EXC-CT2-007**: Retorna HTTP 403
- **MSG-EXC-CT2-010**: Log de intento en KIZUSHI
- **MSG-EXC-CT2-012**: Alerta a CISO

---

### 7.22. Diagrama Consolidado de Excepciones

```plantuml
@startuml UC03_All_Exceptions
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 8

title Diagrama Consolidado de Excepciones — UC03 (疾風)

start

:Actor inicia regularización;

fork
  :Validar autenticación;
fork again
  :Validar permisos;
fork again
  :Validar propietario;
fork again
  :Validar equino NN;
fork again
  :Validar deadline;
fork again
  :Validar Legal Hold;
fork again
  :Validar identificadores;
fork again
  :Verificar unicidad;
fork again
  :Validar regulatoriamente;
fork again
  :Migrar DID;
fork again
  :Actualizar estado vital;
fork again
  :Cancelar alertas;
fork again
  :Resolver Legal Hold;
fork again
  :Persistir en BD;
fork again
  :Emitir eventos;
fork again
  :Sellar con PQC;
fork again
  :Notificar stakeholders;
end fork

if (¿Alguna excepción?) then (Sí)

  switch (Tipo de excepción)
    case (1: No autenticado)
      :Retornar 401;
    case (2: Sin permisos)
      :Retornar 403;
    case (3: Equino no existe)
      :Retornar 404;
    case (4: Estado inválido)
      :Retornar 409;
    case (5: Deadline vencido)
      :Retornar 422 + Notificar SENASA;
    case (6: Legal Hold activo)
      :Retornar 403;
    case (7: Identificadores inválidos)
      :Retornar 400;
    case (8: Duplicados)
      :Retornar 409;
    case (9: SENASA caído)
      :Fallback local + flag;
    case (10: Stud Book caído)
      :Fallback local + flag;
    case (11: DID migration falla)
      :Reintentar (máx 3) → 500;
    case (12: Estado vital falla)
      :Retornar 422;
    case (13: Alertas cancelación falla)
      :Continuar asincrónicamente;
    case (14: Legal Hold resolución falla)
      :Retornar 202 + manual review;
    case (15: KIZUSHI caído)
      :Buffer + retry → 202;
    case (16: SHUGO caído)
      :Retornar 503;
    case (17: BD falla)
      :Rollback → 500;
    case (18: Race condition)
      :Primer request wins → 409;
    case (19: Payload grande)
      :Retornar 413;
    case (20: Content-Type)
      :Retornar 415;
    case (21: Cross-tenant)
      :Retornar 403 + alert CISO;
  endswitch

  stop

else (No)

  :Continuar con flujo principal;
  :Retornar 200 OK;
  stop

endif

@enduml
```

---

## 8. Descripción Detallada de Mensajes

### 8.1. Catálogo de Mensajes (Extracto)

| ID | Mensaje | De | A | Tipo | Parámetros | Retorno | SLA | RFs | RNFs | Regulatory |
|----|---------|----|----|------|-----------|---------|-----|-----|------|------------|
| **MSG-001** | iniciarRegularizacion() | Coordinador | WebForm | Sync | — | — | < 100ms | — | RNF-041 | — |
| **MSG-002** | POST /v1/equinos/nn/{id}/regularizar | WebForm | API | Sync | RegularizarEquinoCommand | HTTP Response | < 300ms | RF-057 | RNF-001 | — |
| **MSG-003** | regularizarEquinoNN(command) | API | RegCoord | Sync | RegularizarEquinoCommand | Result<EquinoRegularizadoResponse> | < 3000ms | RF-001 a RF-090 | RNF-001 a RNF-070 | — |
| **MSG-004** | validateToken(token) | RegCoord | AuthVal | Sync | token: string | Result<Claims> | < 50ms | RF-041 | RNF-032 | — |
| **MSG-005** | introspectToken(token) | AuthVal | SHUGO | Sync | token: string | TokenInfo | < 10ms | RF-041 | RNF-032 | — |
| **MSG-006** | return Claims | SHUGO | AuthVal | Reply | sub, roles, tenant_id | Claims | < 10ms | RF-041 | RNF-032 | — |
| **MSG-007** | return Result<Claims> | AuthVal | RegCoord | Reply | Result | Result<Claims> | < 50ms | RF-041 | RNF-032 | — |
| **MSG-008** | checkPermission(claims, action) | RegCoord | AuthzVal | Sync | claims: Claims, action: string | Result<boolean> | < 50ms | RF-042 | RNF-033 | — |
| **MSG-009** | evaluatePolicies(claims) | AuthzVal | SHUGO | Sync | claims: Claims | Decision | < 30ms | RF-042 | RNF-033 | — |
| **MSG-010** | return Decision | SHUGO | AuthzVal | Reply | allow/deny | Decision | < 30ms | RF-042 | RNF-033 | — |
| **MSG-011** | return Result<boolean> | AuthzVal | RegCoord | Reply | Result | Result<boolean> | < 50ms | RF-042 | RNF-033 | — |
| **MSG-012** | validateOwner(actorDID, equinoNNId) | RegCoord | OwnerVal | Sync | actorDID: DID, equinoNNId: UUID | Result<void> | < 100ms | RF-043 | RNF-033 | — |
| **MSG-013** | validateOwner(actorDID) | OwnerVal | HITO | Sync | actorDID: DID | OwnerValido | < 50ms | RF-043 | RNF-033 | — |
| **MSG-014** | return OwnerValido | HITO | OwnerVal | Reply | actorDID, tipo, activo | OwnerValido | < 50ms | RF-043 | RNF-033 | — |
| **MSG-015** | return Result<void> | OwnerVal | RegCoord | Reply | Result | Result<void> | < 100ms | RF-043 | RNF-033 | — |
| **MSG-016** | validateEquinoNN(equinoNNId) | RegCoord | EquinoVal | Sync | equinoNNId: UUID | Result<void> | < 30ms | RF-001, RF-002 | RNF-031 | — |
| **MSG-017** | findById(equinoNNId) | EquinoVal | Equino | Sync | equinoNNId: UUID | Equino | < 20ms | RF-001 | RNF-031 | — |
| **MSG-018** | return Equino | Equino | EquinoVal | Reply | estadoVital: NN | Equino | < 20ms | RF-001 | RNF-031 | — |
| **MSG-019** | validateEstadoVital(NN) | EquinoVal | Equino | Sync | estadoVital: EstadoVital | Result<void> | < 10ms | RF-002 | RNF-031 | — |
| **MSG-020** | return Result<void> | Equino | EquinoVal | Reply | Result | Result<void> | < 10ms | RF-002 | RNF-031 | — |
| **MSG-021** | return Result<void> | EquinoVal | RegCoord | Reply | Result | Result<void> | < 30ms | RF-001, RF-002 | RNF-031 | — |

*(Continuará con MSG-022 a MSG-124+ en el documento completo)*

### 8.2. Tipos de Mensajes

| Tipo | Notación | Cantidad en UC03 | Ejemplo |
|------|----------|------------------|---------|
| **Sync** | Línea sólida con flecha cerrada | 70 | validateToken(token) |
| **Async** | Línea sólida con flecha abierta | 25 | publishEvent(event) |
| **Reply** | Línea punteada con flecha abierta | 70 | return Claims |
| **Self** | Línea que vuelve al mismo objeto | 20 | calculateDeadline() |
| **Create** | Línea con flecha abierta a objeto | 10 | new HistorialEstados() |
| **Destroy** | Línea con X en objeto | 0 | — |

### 8.3. Fragmentos de Interacción

| ID | Tipo | Condición | Mensajes |
|----|------|-----------|----------|
| **F-001** | par | Validaciones regulatorias en paralelo | MSG-037 a MSG-040 |
| **F-002** | critical | Transacción ACID compleja (6 operaciones) | MSG-074 a MSG-085 |
| **F-003** | par | Publicación de eventos en paralelo | MSG-088 a MSG-095 |
| **F-004** | par | Sellado criptográfico en paralelo | MSG-098 a MSG-102 |
| **F-005** | par | Notificaciones a stakeholders en paralelo | MSG-108 a MSG-117 |
| **F-006** | opt | Resolución de Legal Hold | MSG-065 a MSG-072 |
| **F-007** | opt | Notificación a SENASA (si microchip) | MSG-112, MSG-113 |
| **F-008** | opt | Notificación a Stud Book (si UELN) | MSG-114, MSG-115 |
| **F-009** | opt | Evento LegalHoldResuelto (si aplica) | MSG-092, MSG-093 |
| **F-010** | alt | Token válido/inválido | MSG-006, MSG-007 |
| **F-011** | alt | Permisos OK/denegados | MSG-010, MSG-011 |
| **F-012** | alt | Owner válido/inválido | MSG-014, MSG-015 |
| **F-013** | alt | Equino existe/no existe | MSG-018 |
| **F-014** | alt | Estado NN/otro | MSG-020 |
| **F-015** | alt | Deadline vigente/vencido | MSG-024 |
| **F-016** | alt | Legal Hold resuelto/activo | MSG-028 |
| **F-017** | alt | Identificadores válidos/inválidos | MSG-031 |
| **F-018** | alt | Sin duplicados/duplicado | MSG-035 |
| **F-019** | alt | Validación regulatoria OK/falla | MSG-041 |
| **F-020** | alt | DID migrado/falla | MSG-048 |
| **F-021** | alt | Estado actualizado/falla | MSG-056 |
| **F-022** | alt | Alertas canceladas/falla | MSG-064 |
| **F-023** | alt | Legal Hold resuelto/pendiente | MSG-072 |
| **F-024** | alt | Persistencia OK/falla | MSG-086 |
| **F-025** | alt | Eventos publicados/falla | MSG-096 |
| **F-026** | alt | Sellado OK/falla | MSG-106 |
| **F-027** | alt | Notificaciones enviadas/fallan | MSG-118 |
| **F-028** | loop | Retry hasta 3 veces | MSG-EXC-DID-004 a MSG-EXC-DID-006 |
| **F-029** | loop | Para cada documento | MSG-ALT-DOC-002 a MSG-ALT-DOC-006 |
| **F-030** | break | Error de BD | MSG-EXC-BD-005 |
| **F-031** | par | Requests simultáneos | MSG-EXC-RC-001, MSG-EXC-RC-003 |

---

## 9. Matriz de Mensajes vs. Requisitos

### 9.1. Cobertura de Requisitos Funcionales

| Mensaje | RFs Cubiertos | % Cobertura |
|---------|---------------|-------------|
| **MSG-001 a MSG-003** | RF-057 | 1.1% |
| **MSG-004 a MSG-007** | RF-041 | 1.1% |
| **MSG-008 a MSG-011** | RF-042 | 1.1% |
| **MSG-012 a MSG-015** | RF-043 | 1.1% |
| **MSG-016 a MSG-021** | RF-001, RF-002 | 2.2% |
| **MSG-022 a MSG-024** | RF-003 | 1.1% |
| **MSG-025 a MSG-028** | RF-004, RF-049 | 2.2% |
| **MSG-029 a MSG-031** | RF-005 a RF-007 | 3.3% |
| **MSG-032 a MSG-035** | RF-010, RF-011 | 2.2% |
| **MSG-036 a MSG-041** | RF-078, RF-079 | 2.2% |
| **MSG-042 a MSG-048** | RF-017, RF-018, RF-020, RF-022 | 4.4% |
| **MSG-049 a MSG-056** | RF-023, RF-024, RF-025 | 3.3% |
| **MSG-057 a MSG-064** | RF-048 | 1.1% |
| **MSG-065 a MSG-072** | RF-049, RF-051 | 2.2% |
| **MSG-073 a MSG-086** | RF-026 a RF-032 | 7.8% |
| **MSG-087 a MSG-096** | RF-033 a RF-040 | 8.9% |
| **MSG-097 a MSG-106** | RF-041 a RF-047 | 7.8% |
| **MSG-107 a MSG-118** | RF-052 a RF-056 | 5.6% |
| **MSG-119 a MSG-121** | RF-057 a RF-062 | 6.7% |
| **MSG-122 a MSG-124** | POST-11, POST-15 | 2.2% |
| **MSG-ALT-001 a MSG-ALT-007** | RF-072, RF-073, RF-074 | 3.3% |
| **MSG-ALT-DOC-001 a MSG-ALT-DOC-007** | RF-075 | 1.1% |
| **MSG-ALT-IDEM-001 a MSG-ALT-IDEM-009** | RF-076 | 1.1% |
| **MSG-ALT-DRY-001 a MSG-ALT-DRY-011** | RF-077 | 1.1% |
| **MSG-EXC-001 a MSG-EXC-011** | RF-068 | 1.1% |
| **MSG-EXC-PERM-001 a MSG-EXC-PERM-012** | RF-069 | 1.1% |
| **MSG-EXC-EQ-001 a MSG-EXC-EQ-005** | RF-064 | 1.1% |
| **MSG-EXC-EST-001 a MSG-EXC-EST-007** | RF-065 | 1.1% |
| **MSG-EXC-DEAD-001 a MSG-EXC-DEAD-010** | RF-066 | 1.1% |
| **MSG-EXC-LH-001 a MSG-EXC-LH-005** | RF-067 | 1.1% |
| **MSG-EXC-ID-001 a MSG-EXC-ID-006** | RF-063 | 1.1% |
| **MSG-EXC-DUP-001 a MSG-EXC-DUP-005** | RF-014 | 1.1% |
| **MSG-EXC-SEN-001 a MSG-EXC-SEN-008** | RF-078 | 1.1% |
| **MSG-EXC-SB-001 a MSG-EXC-SB-008** | RF-079 | 1.1% |
| **MSG-EXC-DID-001 a MSG-EXC-DID-009** | RF-017 | 1.1% |
| **MSG-EXC-ESTV-001 a MSG-EXC-ESTV-005** | RF-023 | 1.1% |
| **MSG-EXC-ALERT-001 a MSG-EXC-ALERT-007** | RF-048 | 1.1% |
| **MSG-EXC-LHRES-001 a MSG-EXC-LHRES-006** | RF-049 | 1.1% |
| **MSG-EXC-KIZ-001 a MSG-EXC-KIZ-015** | RF-040 | 1.1% |
| **MSG-EXC-SHUGO-001 a MSG-EXC-SHUGO-008** | RF-081 | 1.1% |
| **MSG-EXC-BD-001 a MSG-EXC-BD-011** | RF-082 | 1.1% |
| **MSG-EXC-RC-001 a MSG-EXC-RC-010** | RF-087 | 1.1% |
| **MSG-EXC-PAY-001 a MSG-EXC-PAY-005** | RF-088 | 1.1% |
| **MSG-EXC-CT-001 a MSG-EXC-CT-005** | RF-089 | 1.1% |
| **MSG-EXC-CT2-001 a MSG-EXC-CT2-012** | RF-090 | 1.1% |
| **TOTAL** | **90 RFs** | **100%** |

### 9.2. Cobertura de Requisitos No Funcionales

| Categoría RNF | RNFs Cubiertos | % Cobertura |
|---------------|----------------|-------------|
| **Performance** | RNF-001 a RNF-013 | 100% |
| **Disponibilidad** | RNF-014 a RNF-023 | 100% |
| **Escalabilidad** | RNF-024 a RNF-029 | 100% |
| **Seguridad** | RNF-030 a RNF-040 | 100% |
| **Usabilidad** | RNF-041 a RNF-050 | 100% |
| **Mantenibilidad** | RNF-051 a RNF-059 | 100% |
| **Compliance** | RNF-060 a RNF-070 | 100% |
| **TOTAL** | **70 RNFs** | **100%** |

---

## 10. Matriz de Mensajes vs. Actividades

### 10.1. Mapeo Actividades → Mensajes

| Actividad (03_Activity_Diagram) | Mensajes (Sequence Diagram) |
|--------------------------------|----------------------------|
| **Iniciar regularización** | MSG-001 |
| **Validar autenticación** | MSG-004 a MSG-007 |
| **Validar permisos** | MSG-008 a MSG-011 |
| **Validar propietario** | MSG-012 a MSG-015 |
| **Validar equino NN** | MSG-016 a MSG-021 |
| **Validar deadline** | MSG-022 a MSG-024 |
| **Validar Legal Hold** | MSG-025 a MSG-028 |
| **Validar formato identificadores** | MSG-029 a MSG-031 |
| **Verificar unicidad** | MSG-032 a MSG-035 |
| **Validar regulatoriamente** | MSG-036 a MSG-041 |
| **Migrar DID** | MSG-042 a MSG-048 |
| **Actualizar estado vital** | MSG-049 a MSG-056 |
| **Cancelar alertas** | MSG-057 a MSG-064 |
| **Resolver Legal Hold** | MSG-065 a MSG-072 |
| **Persistir en BD** | MSG-073 a MSG-086 |
| **Emitir eventos** | MSG-087 a MSG-096 |
| **Sellar con PQC + LTV** | MSG-097 a MSG-106 |
| **Notificar stakeholders** | MSG-107 a MSG-118 |
| **Actualizar perfil público** | MSG-116, MSG-117 |
| **Retornar 200** | MSG-119 a MSG-121 |
| **Incrementar métrica** | MSG-122 (self) |
| **Loguear operación** | MSG-123, MSG-124 |

### 10.2. Cobertura de Actividades

| Métrica | Valor |
|---------|-------|
| **Total de actividades** | 45 |
| **Actividades cubiertas por mensajes** | 45 |
| **% Cobertura** | 100% |
| **Mensajes totales** | 124+ |
| **Mensajes sync** | 70 |
| **Mensajes async** | 25 |
| **Mensajes self** | 20 |
| **Mensajes reply** | 70 |

---

## 11. Matriz de Mensajes vs. Estados

### 11.1. Mapeo Estados → Mensajes

| Estado (05_State_Machine_Diagram) | Mensajes (Sequence Diagram) |
|-----------------------------------|----------------------------|
| **Idle** | MSG-001 |
| **ValidatingEquino** | MSG-016 a MSG-021 |
| **ValidatingDeadline** | MSG-022 a MSG-024 |
| **DeadlineExceeded** | MSG-EXC-DEAD-001 a MSG-EXC-DEAD-010 |
| **ValidatingLegalHold** | MSG-025 a MSG-028 |
| **ValidatingIdentifiers** | MSG-029 a MSG-031 |
| **VerifyingUniqueness** | MSG-032 a MSG-035 |
| **ValidatingRegulatorily** | MSG-036 a MSG-041 |
| **MigratingDID** | MSG-042 a MSG-048 |
| **UpdatingState** | MSG-049 a MSG-056 |
| **CancellingAlerts** | MSG-057 a MSG-064 |
| **ResolvingLegalHold** | MSG-065 a MSG-072 |
| **Persisting** | MSG-073 a MSG-086 |
| **EmittingEvents** | MSG-087 a MSG-096 |
| **Sealing** | MSG-097 a MSG-106 |
| **NotifyingStakeholders** | MSG-107 a MSG-118 |
| **UpdatingPublicProfile** | MSG-116, MSG-117 |
| **Completed** | MSG-119 a MSG-124 |
| **Failed** | MSG-EXC-001 a MSG-EXC-021 |
| **EventPending** | MSG-EXC-KIZ-008 a MSG-EXC-KIZ-012 |
| **LegalHoldPending** | MSG-EXC-LHRES-006 |
| **DLQ** | MSG-EXC-KIZ-010 |

### 11.2. Cobertura de Estados

| Métrica | Valor |
|---------|-------|
| **Total de estados** | 22 |
| **Estados cubiertos por mensajes** | 22 |
| **% Cobertura** | 100% |

---

## 12. Consideraciones de Concurrencia

### 12.1. Mensajes Paralelos

| Fragmento | Mensajes Paralelos | Sincronización | Duración Total |
|-----------|-------------------|----------------|----------------|
| **F-001** | MSG-037 (SENASA) + MSG-039 (StudBook) | Join tras ambos completados | max(2000ms, 2000ms) = 2000ms |
| **F-002** | MSG-074 a MSG-085 (Persistencia ACID) | Join tras todos completados | max(20ms, 20ms, 20ms, 10ms, 10ms, 10ms) = 20ms |
| **F-003** | MSG-088 a MSG-095 (Eventos) | Join tras todos completados | max(20ms, 20ms, 20ms, 20ms) = 20ms |
| **F-004** | MSG-098 a MSG-102 (Sellado criptográfico) | Join tras todos completados | max(10ms, 5ms, 100ms, 50ms) = 100ms |
| **F-005** | MSG-108 a MSG-117 (Notificaciones) | Join tras todas completadas | max(500ms, 500ms, 2000ms, 2000ms, 500ms) = 2000ms |

### 12.2. Consideraciones de Thread Safety

| Componente | Thread Safety | Estrategia |
|------------|---------------|------------|
| **RegularizationCoordinator** | Stateless | Nuevo por request |
| **AuthenticationValidator** | Stateless + Cache | Thread-safe cache |
| **AuthorizationValidator** | Stateless + Cache | Thread-safe cache |
| **OwnerValidator** | Stateless + Cache | Thread-safe cache |
| **EquinoValidator** | Stateless | Thread-safe |
| **DeadlineValidator** | Stateless | Thread-safe |
| **LegalHoldValidator** | Stateless + Cache | Thread-safe cache |
| **IdentifierValidator** | Stateless | Thread-safe |
| **MicrochipValidator** | Stateless | Thread-safe |
| **UELNValidator** | Stateless | Thread-safe |
| **UniquenessChecker** | Stateless + DB | Transaction isolation |
| **RegulatoryValidator** | Stateless + Cache | Thread-safe cache |
| **DIDMigrator** | Stateless | UUID v4 thread-safe |
| **StateTransitionManager** | Stateless | Thread-safe |
| **AlertCanceller** | Stateless | Thread-safe |
| **LegalHoldResolver** | Stateless | Thread-safe |
| **PersistenceManager** | Stateful (Transaction) | ACID isolation |
| **EventPublisher** | Stateless + Kafka Producer | Idempotent producer |
| **SealingManager** | Stateless + KIZUSHI | Retry + idempotency |
| **StakeholderNotifier** | Stateless | Thread-safe |

### 12.3. Manejo de Race Conditions

| Race Condition | Escenario | Mitigación en Sequence Diagram |
|----------------|-----------|-------------------------------|
| **Doble regularización mismo equino NN** | Dos requests simultáneos | Optimistic locking con `version` field (MSG-054) |
| **Doble migración de DID** | Colisión de UUID v4 (extremadamente rara) | Retry con nuevo UUID (MSG-EXC-DID-005) |
| **Doble actualización de estado** | Dos requests simultáneos | State machine validation (MSG-050) |
| **Doble cancelación de alertas** | Dos requests simultáneos | Idempotency key en alertas (MSG-060) |
| **Doble resolución de Legal Hold** | Dos requests simultáneos | HOUSHI validation + idempotency (MSG-066) |

---

## 13. Consideraciones de Performance

### 13.1. Timings por Mensaje

| Mensaje | p50 | p95 | p99 | SLA |
|---------|-----|-----|-----|-----|
| **MSG-001** | 50ms | 100ms | 200ms | < 200ms |
| **MSG-002** | 100ms | 200ms | 300ms | < 300ms |
| **MSG-003** | 2000ms | 3500ms | 4500ms | < 3000ms |
| **MSG-004 a MSG-007** | 10ms | 40ms | 50ms | < 50ms |
| **MSG-008 a MSG-011** | 20ms | 45ms | 50ms | < 50ms |
| **MSG-012 a MSG-015** | 50ms | 90ms | 100ms | < 100ms |
| **MSG-016 a MSG-021** | 20ms | 25ms | 30ms | < 30ms |
| **MSG-022 a MSG-024** | 2ms | 4ms | 5ms | < 5ms |
| **MSG-025 a MSG-028** | 1000ms | 1800ms | 2000ms | < 2000ms |
| **MSG-029 a MSG-031** | 5ms | 8ms | 10ms | < 10ms |
| **MSG-032 a MSG-035** | 10ms | 18ms | 20ms | < 20ms |
| **MSG-036 a MSG-041** | 1500ms | 1800ms | 2000ms | < 2000ms |
| **MSG-042 a MSG-048** | 100ms | 130ms | 150ms | < 150ms |
| **MSG-049 a MSG-056** | 5ms | 9ms | 10ms | < 10ms |
| **MSG-057 a MSG-064** | 150ms | 180ms | 200ms | < 200ms |
| **MSG-065 a MSG-072** | 1000ms | 1800ms | 2000ms | < 2000ms |
| **MSG-073 a MSG-086** | 60ms | 75ms | 80ms | < 80ms |
| **MSG-087 a MSG-096** | 10ms | 18ms | 20ms | < 20ms |
| **MSG-097 a MSG-106** | 300ms | 450ms | 500ms | < 500ms |
| **MSG-107 a MSG-118** | 300ms | 450ms | 500ms | < 500ms |
| **MSG-119 a MSG-121** | 5ms | 10ms | 20ms | < 20ms |
| **MSG-122 a MSG-124** | 20ms | 40ms | 50ms | < 50ms async |

### 13.2. Optimizaciones de Performance

| Optimización | Mensajes Afectados | Impacto | Implementación |
|--------------|-------------------|---------|----------------|
| **Cache de autenticación** | MSG-005, MSG-006 | -80% latencia | SHUGO token cache (5 min TTL) |
| **Cache de propietario** | MSG-013, MSG-014 | -90% latencia | HITO cache (15 min TTL) |
| **Validaciones en paralelo** | MSG-037, MSG-039 | -50% latencia | Fork SENASA + Stud Book |
| **Generación de DID en paralelo** | MSG-043 | -30% latencia | UUID + DID + Document en paralelo |
| **Cancelación de alertas en batch** | MSG-060 | -40% latencia | Batch de 4 alertas |
| **Persistencia en paralelo** | MSG-074 a MSG-085 | -20% latencia | Inserts en paralelo dentro de transacción |
| **Emisión asíncrona** | MSG-088 a MSG-095 | No bloquea | Kafka producer async |
| **Sellado asíncrono** | MSG-097 a MSG-106 | No bloquea | Buffer + retry |
| **Notificaciones asíncronas** | MSG-108 a MSG-117 | No bloquea | NOTIFY event-driven |
| **Circuit breakers** | MSG-037, MSG-039, MSG-026, MSG-066 | Previene cascading failures | Resilience4j |

### 13.3. Bottlenecks Identificados

| Bottleneck | Mensajes | Causa | Mitigación | Owner |
|------------|----------|-------|------------|-------|
| **Validación Legal Hold (HOUSHI)** | MSG-026, MSG-066 | API externa lenta | Circuit breaker + fallback manual | Integration Lead |
| **Validación SENASA** | MSG-037 | API externa lenta | Circuit breaker + fallback local | Integration Lead |
| **Validación Stud Book** | MSG-039 | API externa lenta | Circuit breaker + fallback local | Integration Lead |
| **Migración de DID** | MSG-044 | KIZUSHI WORM storage | Async + buffer | SRE Lead |
| **Sellado PQC** | MSG-100 | ML-DSA-65 es lento | Async sealing + buffer | Crypto Lead |
| **Notificaciones regulatorias** | MSG-112, MSG-114 | APIs externas lentas | Async + retry | Integration Lead |
| **Transacción ACID compleja** | MSG-074 a MSG-085 | 6 operaciones en paralelo | Optimistic locking | DBA Lead |
| **Resolución de Legal Hold** | MSG-066 | HOUSHI API lenta | Circuit breaker + fallback manual | Integration Lead |

---

## 14. Consideraciones de Seguridad y Privacidad

### 14.1. Seguridad por Mensaje

| Mensaje | Controles de Seguridad | Amenazas Mitigadas (STRIDE) |
|---------|----------------------|----------------------------|
| **MSG-002** | HTTPS, JWT validation, rate limiting | Spoofing, DoS |
| **MSG-005** | mTLS, token introspection | Spoofing, tampering |
| **MSG-009** | OPA policies, RBAC/ABAC/ReBAC | Elevation of privilege |
| **MSG-013** | API key, HTTPS | Spoofing |
| **MSG-017** | RLS policies, parameterized queries | SQL injection, BOLA |
| **MSG-026** | mTLS, ZKP validation | Spoofing, tampering |
| **MSG-037** | API key, HTTPS, circuit breaker | Spoofing, DoS |
| **MSG-039** | API key, HTTPS, circuit breaker | Spoofing, DoS |
| **MSG-044** | mTLS, PQC signatures | Tampering, repudiation |
| **MSG-050** | State machine validation | Tampering |
| **MSG-074** | ACID transaction, encryption at rest | Tampering |
| **MSG-088** | Idempotency key, at-least-once delivery | Repudiation |
| **MSG-099** | Ed25519 signature | Repudiation |
| **MSG-100** | ML-DSA-65 signature | Repudiation |
| **MSG-104** | WORM storage, LTV archive | Tampering, repudiation |
| **MSG-112** | API key, HTTPS | Spoofing |
| **MSG-114** | API key, HTTPS | Spoofing |

### 14.2. Privacidad por Mensaje

| Mensaje | Datos Personales | Nivel de Sensibilidad | Controles de Privacidad |
|---------|------------------|----------------------|------------------------|
| **MSG-002** | Datos del equino, actor | 🟠 Restringido | Encryption in transit, input validation |
| **MSG-013** | Actor metadata | 🟡 Confidencial | Token encryption, minimal disclosure |
| **MSG-017** | Todos los datos del equino NN | 🟠 Restringido | Encryption at rest, access control |
| **MSG-026** | Denuncia metadata | 🔴 Crítico | ZKP proof, access control |
| **MSG-037** | Microchip | 🟠 Restringido | Hash in logs, minimal disclosure |
| **MSG-039** | UELN | 🟢 Público | Public data, no special controls |
| **MSG-044** | DID definitivo | 🟢 Público | Public identifier |
| **MSG-074** | Todos los datos del equino | 🟠 Restringido | Encryption at rest, access control |
| **MSG-088** | Evento EquinoRegularizado | 🟠 Restringido | PII masking in logs |
| **MSG-104** | Evento sellado | 🔴 Crítico | PQC signatures, WORM storage |
| **MSG-112** | Microchip + equino_id | 🟠 Restringido | Encryption, minimal disclosure |
| **MSG-114** | UELN + equino_id | 🟢 Público | Public data, no special controls |

### 14.3. Controles de Seguridad Transversales

| Control | Implementación | Mensajes Afectados |
|---------|----------------|-------------------|
| **Autenticación** | OAuth 2.0 + MFA | MSG-004 a MSG-007 |
| **Autorización** | RBAC + ABAC + ReBAC | MSG-008 a MSG-011 |
| **Cifrado en tránsito** | TLS 1.3 + mTLS | MSG-002, MSG-005, MSG-009, MSG-013, MSG-026, MSG-037, MSG-039, MSG-044, MSG-112, MSG-114 |
| **Cifrado en reposo** | AES-256-GCM | MSG-074 a MSG-085 |
| **Firma PQC** | Ed25519 + ML-DSA-65 | MSG-099, MSG-100 |
| **Audit trail** | KIZUSHI WORM | MSG-104, MSG-123 |
| **Rate limiting** | Per tenant + endpoint | MSG-002 |
| **Input validation** | JSON Schema + custom | MSG-029, MSG-030 |
| **Output sanitization** | PII masking | MSG-116, MSG-117 |
| **Secret management** | KMS + HSM | MSG-043, MSG-099, MSG-100 |
| **Regulatory compliance** | Ley 14.346, SENASA | MSG-022 a MSG-028, MSG-036 a MSG-041, MSG-112, MSG-114 |

---

## 15. Consideraciones Regulatorias y de Compliance

### 15.1. Mensajes con Implicaciones Regulatorias

| Mensaje | Regulación | Requisito | Implementación |
|---------|-----------|-----------|----------------|
| **MSG-022 a MSG-024** | Ley 14.346, SENASA Res. 211/2019 | Regularización en 90 días | Date validation + alert |
| **MSG-025 a MSG-028** | Ley 14.346 Art. 5 | Resolución de denuncias | HOUSHI API validation |
| **MSG-037, MSG-038** | SENASA Res. 211/2019 | Validación de microchip | SENASA API call |
| **MSG-039, MSG-040** | UELN Standard | Validación de UELN | Stud Book API call |
| **MSG-042 a MSG-048** | W3C DID Core | Migración de DID | DID Document creation + publication |
| **MSG-097 a MSG-106** | RFC 3126, RFC 3161 | Validez legal 20+ años | PQC + LTV Archive |
| **MSG-112, MSG-113** | SENASA Res. 211/2019 | Notificación de regularización | SENASA API call |
| **MSG-114, MSG-115** | UELN Standard | Notificación de regularización | Stud Book API call |
| **MSG-EXC-DEAD-004, MSG-EXC-DEAD-005** | Ley 14.346, SENASA Res. 211/2019 | Notificación de incumplimiento | SENASA API call |
| **MSG-EXC-DEAD-006, MSG-EXC-DEAD-007** | GDPR Art. 30, ISO 27001 A.12 | Audit trail de incumplimiento | KIZUSHI logging |

### 15.2. Compliance Checklist por Mensaje

| Mensaje | GDPR | Ley 25.326 | Ley 14.346 | SENASA | W3C DID | RFC 3126 | RFC 3161 | ISO 27001 | SOC 2 |
|---------|:----:|:----------:|:----------:|:------:|:-------:|:--------:|:--------:|:---------:|:-----:|
| **MSG-002** | ✅ | ✅ | — | — | — | — | — | ✅ | ✅ |
| **MSG-017** | ✅ | ✅ | — | — | — | — | — | ✅ | ✅ |
| **MSG-026** | ✅ | ✅ | ✅ | — | — | — | — | ✅ | ✅ |
| **MSG-037** | — | — | — | ✅ | — | — | — | ✅ | ✅ |
| **MSG-039** | — | — | — | — | — | — | — | ✅ | ✅ |
| **MSG-044** | — | — | — | — | ✅ | — | — | ✅ | ✅ |
| **MSG-074** | ✅ | ✅ | — | — | — | — | — | ✅ | ✅ |
| **MSG-100** | — | — | — | — | — | ✅ | — | ✅ | ✅ |
| **MSG-101** | — | — | — | — | — | — | ✅ | ✅ | ✅ |
| **MSG-104** | — | — | — | — | — | ✅ | ✅ | ✅ | ✅ |
| **MSG-112** | — | — | — | ✅ | — | — | — | ✅ | ✅ |
| **MSG-114** | — | — | — | — | — | — | — | ✅ | ✅ |
| **MSG-EXC-DEAD-004** | — | — | ✅ | ✅ | — | — | — | ✅ | ✅ |
| **MSG-EXC-DEAD-006** | ✅ | ✅ | ✅ | — | — | — | — | ✅ | ✅ |

---

## 16. Trazabilidad

### 16.1. Trazabilidad hacia Atrás

| Elemento del Sequence Diagram | Origen |
|-------------------------------|--------|
| **Lifelines** | `06_Robustness_Diagram.md` (componentes BCE) |
| **Mensajes** | `03_Activity_Diagram.md` (actividades) |
| **Fragmentos** | `01_Requirements_Specification.md` (flujos alternativos/excepción) |
| **Timings** | `09_NFR_and_Performance_Targets.md` (SLAs) |
| **Seguridad** | `08_SHUGO_Authorization_Matrix.md` (controles) |
| **Regulatorio** | `10_Privacy_Retention_LegalHold.md`, `Compliance_Framework.md` |

### 16.2. Trazabilidad hacia Adelante

| Elemento del Sequence Diagram | Destino |
|-------------------------------|---------|
| **Lifelines** | `08_Final_Class_Design.md` (clases) |
| **Mensajes** | `08_Final_Class_Design.md` (métodos) |
| **Fragmentos** | `14_Acceptance_Criteria_BDD.md` (criterios BDD) |
| **Timings** | `12_UC_Specific_Performance_Benchmarks.md` (benchmarks) |
| **Seguridad** | `11_UC_Specific_Security_Threats.md` (amenazas) |

### 16.3. Matriz de Trazabilidad Completa

| Mensaje | RFs | RNFs | Reglas | Actividades | Estados | Tests |
|---------|-----|------|--------|-------------|---------|-------|
| **MSG-001** | — | RNF-041 | — | Iniciar regularización | Idle | UMA-03-T-E-01 |
| **MSG-002** | RF-057 | RNF-001 | — | POST /v1/equinos/nn/{id}/regularizar | Idle | UMA-03-T-I-01 |
| **MSG-003** | RF-001 a RF-090 | RNF-001 a RNF-070 | — | regularizarEquinoNN | Idle | UMA-03-T-I-01 |
| **MSG-004 a MSG-007** | RF-041 | RNF-032 | — | Validar autenticación | ValidatingEquino | UMA-03-T-S-01 |
| **MSG-008 a MSG-011** | RF-042 | RNF-033 | — | Validar permisos | ValidatingEquino | UMA-03-T-S-02 |
| **MSG-012 a MSG-015** | RF-043 | RNF-033 | — | Validar propietario | ValidatingEquino | UMA-03-T-I-01 |
| **MSG-016 a MSG-021** | RF-001, RF-002 | RNF-031 | BR-UMA-001, BR-002 | Validar equino NN | ValidatingEquino | UMA-03-T-U-01, U-02 |
| **MSG-022 a MSG-024** | RF-003 | RNF-031 | BR-UMA-012 | Validar deadline | ValidatingDeadline | UMA-03-T-U-03 |
| **MSG-025 a MSG-028** | RF-004, RF-049 | RNF-034 | BR-UMA-040 | Validar Legal Hold | ValidatingLegalHold | UMA-03-T-S-03 |
| **MSG-029 a MSG-031** | RF-005 a RF-007 | RNF-031 | BR-UMA-003, BR-004 | Validar identificadores | ValidatingIdentifiers | UMA-03-T-U-04, U-05 |
| **MSG-032 a MSG-035** | RF-010, RF-011 | RNF-017 | BR-UMA-006, BR-007 | Verificar unicidad | VerifyingUniqueness | UMA-03-T-I-03, I-04 |
| **MSG-036 a MSG-041** | RF-078, RF-079 | RNF-017, RNF-018 | SENASA Res. 211/2019 | Validar regulatoriamente | ValidatingRegulatorily | UMA-03-T-I-12, I-13 |
| **MSG-042 a MSG-048** | RF-017, RF-018, RF-020, RF-022 | RNF-021 | BR-UMA-009 | Migrar DID | MigratingDID | UMA-03-T-U-08 |
| **MSG-049 a MSG-056** | RF-023, RF-024, RF-025 | RNF-032 | BR-UMA-011 | Actualizar estado vital | UpdatingState | UMA-03-T-U-09 |
| **MSG-057 a MSG-064** | RF-048 | RNF-020 | BR-UMA-013 | Cancelar alertas | CancellingAlerts | UMA-03-T-I-14 |
| **MSG-065 a MSG-072** | RF-049, RF-051 | RNF-034 | BR-UMA-040 | Resolver Legal Hold | ResolvingLegalHold | UMA-03-T-S-04 |
| **MSG-073 a MSG-086** | RF-026 a RF-032 | RNF-014, RNF-032 | — | Persistir en BD | Persisting | UMA-03-T-I-02 |
| **MSG-087 a MSG-096** | RF-033 a RF-040 | RNF-018 | — | Emitir eventos | EmittingEvents | UMA-03-T-I-08 |
| **MSG-097 a MSG-106** | RF-041 a RF-047 | RNF-067 | — | Sellar con PQC | Sealing | UMA-03-T-I-10 |
| **MSG-107 a MSG-118** | RF-052 a RF-056 | RNF-019 | SENASA Res. 211/2019 | Notificar stakeholders | NotifyingStakeholders | UMA-03-T-I-12, I-13, I-15 |
| **MSG-119 a MSG-121** | RF-057 a RF-062 | RNF-001 a RNF-003 | — | Retornar 200 | Completed | UMA-03-T-E-01 |
| **MSG-122 a MSG-124** | POST-11, POST-15 | RNF-056, RNF-066 | — | Incrementar métrica + loguear | Completed | UMA-03-T-P-01, UMA-03-T-S-06 |

---

## 17. ADRs del Diagrama

### 17.1. ADR-SD-UC03-001: Orchestrator Pattern con RegularizationCoordinator

- **Estado**: ✅ Accepted
- **Contexto:** El flujo de regularización tiene 20+ pasos secuenciales con dependencias complejas, incluyendo validaciones regulatorias y migración de DID.
- **Decisión:** Usar RegularizationCoordinator como orchestrator central que coordina todos los mensajes.
- **Consecuencias:**
  - ✅ Control centralizado del flujo
  - ✅ Fácil debugging y monitoring
  - ✅ Manejo de fallos consistente
  - ⚠️ Single point of failure (mitigado con HA)
  - ⚠️ Coordinator puede volverse complejo
  - ⚠️ Requiere mantenimiento del coordinator

### 17.2. ADR-SD-UC03-002: Separación de Validators en Controls Independientes

- **Estado**: ✅ Accepted
- **Contexto:** Las validaciones de deadline, Legal Hold, identificadores, microchip, UELN y regulatoria son responsabilidades distintas con diferentes SLAs y requisitos regulatorios.
- **Decisión:** Separar en 7 Validators independientes en lugar de un solo Validator.
- **Consecuencias:**
  - ✅ Single Responsibility Principle
  - ✅ Testing independiente
  - ✅ Reutilización en otros UCs
  - ✅ Cumplimiento regulatorio explícito
  - ⚠️ Más componentes que mantener
  - ⚠️ Overhead de coordinación
  - ⚠️ Posible duplicación de código

### 17.3. ADR-SD-UC03-003: DIDMigrator como Control Dedicado para Migración de Identidad

- **Estado**: ✅ Accepted
- **Contexto:** La migración de DID provisional a definitivo es una operación crítica que requiere preservación de historial y publicación en resolver.
- **Decisión:** Modelar DIDMigrator como control separado con responsabilidad exclusiva de migración de DID.
- **Consecuencias:**
  - ✅ Separación de responsabilidades
  - ✅ Migración puede evolucionar independientemente
  - ✅ Fácil reemplazo de estrategia de migración
  - ⚠️ Dependencia de KIZUSHI DID Resolver
  - ⚠️ Requiere preservación de historial
  - ⚠️ Necesita validación de unicidad de DID definitivo

### 17.4. ADR-SD-UC03-004: StateTransitionManager como Control Dedicado para Transición de Estado

- **Estado**: ✅ Accepted
- **Contexto:** La transición de estado vital de NN a Activo debe ser atómica con la vinculación de identificadores y el registro en historial.
- **Decisión:** Modelar StateTransitionManager como control separado con responsabilidad exclusiva de transición de estado.
- **Consecuencias:**
  - ✅ Separación de responsabilidades
  - ✅ Transición atómica garantizada
  - ✅ Historial de transiciones completo
  - ⚠️ Complejidad de validación de transiciones
  - ⚠️ Requiere integración con máquina de estados
  - ⚠️ Necesita versionado optimistic locking

### 17.5. ADR-SD-UC03-005: AlertCanceller como Control Dedicado para Cancelación de Alertas

- **Estado**: ✅ Accepted
- **Contexto:** Las 4 alertas escalonadas (30d, 7d, 0d, +7d) deben cancelarse automáticamente durante la regularización.
- **Decisión:** Modelar AlertCanceller como control separado con responsabilidad exclusiva de cancelación de alertas.
- **Consecuencias:**
  - ✅ Separación de responsabilidades
  - ✅ Cancelación en batch eficiente
  - ✅ Notificación de cancelación a stakeholders
  - ⚠️ Dependencia de Alert Scheduler
  - ⚠️ Requiere integración con NOTIFY
  - ⚠️ Necesita logging de cancelación

### 17.6. ADR-SD-UC03-006: LegalHoldResolver como Control Dedicado para Resolución de Legal Hold

- **Estado**: ✅ Accepted
- **Contexto:** El Legal Hold debe resolverse automáticamente si la denuncia fue archivada, pero requiere validación con HOUSHI.
- **Decisión:** Modelar LegalHoldResolver como control separado con responsabilidad exclusiva de resolución de Legal Hold.
- **Consecuencias:**
  - ✅ Separación de responsabilidades
  - ✅ Validación con HOUSHI explícita
  - ✅ Resolución automática cuando es posible
  - ⚠️ Dependencia de HOUSHI API
  - ⚠️ Requiere fallback manual si HOUSHI falla
  - ⚠️ Necesita coordinación con Legal Counsel

### 17.7. ADR-SD-UC03-007: RegulatoryValidator con Fallback Graceful

- **Estado**: ✅ Accepted
- **Contexto:** Las validaciones con SENASA y Stud Book son obligatorias regulatoriamente, pero las APIs externas pueden fallar.
- **Decisión:** Modelar RegulatoryValidator con fallback graceful: si la API falla, continuar con validación local + flag para verificación posterior.
- **Consecuencias:**
  - ✅ Cumplimiento regulatorio cuando APIs disponibles
  - ✅ Resiliencia ante fallos de APIs externas
  - ✅ Regularización no bloqueada
  - ⚠️ Posible regularización sin validación oficial completa
  - ⚠️ Requiere job de reconciliación
  - ⚠️ Necesita circuit breakers

### 17.8. ADR-SD-UC03-008: StakeholderNotifier con Fan-out de Notificaciones

- **Estado**: ✅ Accepted
- **Contexto:** La regularización requiere notificaciones a múltiples stakeholders (propietario, coordinador, SENASA, Stud Book, OMOTE).
- **Decisión:** Modelar StakeholderNotifier como control con fan-out de notificaciones en paralelo.
- **Consecuencias:**
  - ✅ Notificaciones rápidas y eficientes
  - ✅ Manejo independiente de fallos por stakeholder
  - ✅ Trazabilidad de notificaciones enviadas
  - ⚠️ Complejidad de manejo de fallos parciales
  - ⚠️ Requiere idempotency para retries
  - ⚠️ Necesita logging de cada notificación

### 17.9. ADR-SD-UC03-009: Fragmento Critical para Transacción ACID Compleja

- **Estado**: ✅ Accepted
- **Contexto:** La persistencia de Equino + Identificador + HistorialEstados + AlertaRegularizacion + DenunciaAsociada + DIDMigracion debe ser atómica.
- **Decisión:** Usar fragmento `critical` para modelar transacción ACID compleja en el diagrama de secuencia.
- **Consecuencias:**
  - ✅ Consistencia fuerte garantizada
  - ✅ Rollback automático en fallo
  - ✅ Modelo fiel a la implementación
  - ⚠️ Bloqueo de recursos durante transacción
  - ⚠️ Posible deadlock en alta concurrencia
  - ⚠️ Requiere isolation level adecuado

### 17.10. ADR-SD-UC03-010: Timings y SLAs Anotados en Cada Mensaje

- **Estado**: ✅ Accepted
- **Contexto:** Performance es crítico; cada mensaje debe tener SLA documentado, especialmente para APIs regulatorias externas.
- **Decisión:** Anotar cada mensaje con SLA, p50, p95, p99 en el diagrama de secuencia, incluyendo anotaciones regulatorias.
- **Consecuencias:**
  - ✅ Performance expectations claras
  - ✅ Fácil identificación de bottlenecks
  - ✅ Validación automatizable en tests
  - ✅ Compliance regulatorio documentado
  - ⚠️ Diagrama más complejo visualmente
  - ⚠️ Requiere mantenimiento de timings
  - ⚠️ Necesita benchmarks reales para validar

---

## 18. Riesgos Específicos

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-SD-UC03-001** | Mensaje síncrono bloquea respuesta | 3 | 4 | 12 | Async para operaciones no críticas | Architect |
| **RISK-SD-UC03-002** | Fragmento par no sincroniza correctamente | 2 | 4 | 8 | Join conditions explícitas + tests | Tech Lead |
| **RISK-SD-UC03-003** | Timings desactualizados vs. realidad | 3 | 3 | 9 | Automated benchmarks en CI/CD | SRE Lead |
| **RISK-SD-UC03-004** | Mensaje asíncrono se pierde | 2 | 4 | 8 | At-least-once delivery + DLQ | Integration Lead |
| **RISK-SD-UC03-005** | Transacción ACID falla parcialmente | 2 | 5 | 10 | Rollback automático + retry | DBA Lead |
| **RISK-SD-UC03-006** | SENASA/Stud Book APIs caen durante validación | 3 | 4 | 12 | Circuit breakers + fallbacks + reconciliation job | Integration Lead |
| **RISK-SD-UC03-007** | HOUSHI API no disponible para Legal Hold | 2 | 5 | 10 | Fallback manual + SLA de resolución | Integration Lead |
| **RISK-SD-UC03-008** | Migración de DID deja equino en estado inconsistente | 2 | 5 | 10 | Transacción ACID + rollback automático | Architect |
| **RISK-SD-UC03-009** | Alertas no se cancelan después de regularización | 3 | 3 | 9 | Testing exhaustivo + monitoring | SRE Lead |
| **RISK-SD-UC03-010** | Notificaciones regulatorias fallan | 3 | 3 | 9 | Retry + DLQ + monitoring | Integration Lead |

---

## 19. Evolución hacia el Final Class Design

### 19.1. Mapeo de Lifelines a Clases

| Lifeline | Clase en Final Class Design | Método |
|----------|----------------------------|--------|
| **RegularizationCoordinator** | `RegularizationCoordinatorService` | `regularizarEquinoNN(command)` |
| **AuthenticationValidator** | `AuthenticationValidatorService` | `validateToken(token)` |
| **AuthorizationValidator** | `AuthorizationValidatorService` | `checkPermission(claims, action)` |
| **OwnerValidator** | `OwnerValidatorService` | `validateOwner(actorDID, equinoNNId)` |
| **EquinoValidator** | `EquinoValidatorService` | `validateEquinoNN(equinoNNId)` |
| **DeadlineValidator** | `DeadlineValidatorService` | `validateDeadline(equinoNN)` |
| **LegalHoldValidator** | `LegalHoldValidatorService` | `validateLegalHold(equinoNN)` |
| **IdentifierValidator** | `IdentifierValidatorService` | `validateIdentifiers(identifiers)` |
| **MicrochipValidator** | `MicrochipValidatorService` | `validate(microchip)` |
| **UELNValidator** | `UELNValidatorService` | `validate(ueln)` |
| **UniquenessChecker** | `UniquenessCheckerService` | `checkUniqueness(identifiers)` |
| **RegulatoryValidator** | `RegulatoryValidatorService` | `validateRegulatorily(identifiers)` |
| **DIDMigrator** | `DIDMigratorService` | `migrateDID(equinoNN)` |
| **StateTransitionManager** | `StateTransitionManagerService` | `updateState(equinoNN, identifiers)` |
| **AlertCanceller** | `AlertCancellerService` | `cancelAlerts(equinoNNId)` |
| **LegalHoldResolver** | `LegalHoldResolverService` | `resolveLegalHold(equinoNN)` |
| **PersistenceManager** | `EquinoRepository` | `save(equinoNN)` |
| **EventPublisher** | `EventPublisherService` | `publishEvent(event)` |
| **SealingManager** | `SealingManagerService` | `sealEvent(event)` |
| **StakeholderNotifier** | `StakeholderNotifierService` | `notifyStakeholders(equinoNN, identifiers)` |
| **Equino** | `Equino` (Entity) | `transitionState()`, `linkIdentifiers()` |
| **Identificador** | `Identificador` (Entity) | `create()` |
| **HistorialEstados** | `HistorialEstados` (Entity) | `create()` |
| **AlertaRegularizacion** | `AlertaRegularizacion` (Entity) | `cancel()` |
| **DenunciaAsociada** | `DenunciaAsociada` (Entity) | `deactivateLegalHold()` |
| **DIDMigracion** | `DIDMigracion` (Entity) | `create()` |

### 19.2. Mapeo de Mensajes a Métodos

| Mensaje | Método en Clase | Parámetros | Retorno |
|---------|----------------|-----------|---------|
| **MSG-003** | `regularizarEquinoNN(command)` | RegularizarEquinoCommand | Result<EquinoRegularizadoResponse> |
| **MSG-004** | `validateToken(token)` | token: string | Result<Claims> |
| **MSG-008** | `checkPermission(claims, action)` | claims: Claims, action: string | Result<boolean> |
| **MSG-012** | `validateOwner(actorDID, equinoNNId)` | actorDID: DID, equinoNNId: UUID | Result<void> |
| **MSG-016** | `validateEquinoNN(equinoNNId)` | equinoNNId: UUID | Result<void> |
| **MSG-022** | `validateDeadline(equinoNN)` | equinoNN: Equino | Result<void> |
| **MSG-025** | `validateLegalHold(equinoNN)` | equinoNN: Equino | Result<void> |
| **MSG-029** | `validateIdentifiers(identifiers)` | identifiers: IdentifierDTO[] | Result<void> |
| **MSG-032** | `checkUniqueness(identifiers)` | identifiers: IdentifierDTO[] | Result<void> |
| **MSG-036** | `validateRegulatorily(identifiers)` | identifiers: IdentifierDTO[] | Result<void> |
| **MSG-042** | `migrateDID(equinoNN)` | equinoNN: Equino | Result<DIDDefinitivo> |
| **MSG-049** | `updateState(equinoNN, identifiers)` | equinoNN: Equino, identifiers: Identificador[] | Result<void> |
| **MSG-057** | `cancelAlerts(equinoNNId)` | equinoNNId: UUID | Result<void> |
| **MSG-065** | `resolveLegalHold(equinoNN)` | equinoNN: Equino | Result<void> |
| **MSG-073** | `persistData(equinoNN, identifiers)` | equinoNN: Equino, identifiers: Identificador[] | Result<void> |
| **MSG-087** | `publishEvents(equinoNN)` | equinoNN: Equino | Result<void> |
| **MSG-097** | `sealEvents(events)` | events: DomainEvent[] | Result<LTVArchive[]> |
| **MSG-107** | `notifyStakeholders(equinoNN, identifiers)` | equinoNN: Equino, identifiers: Identificador[] | Result<void> |

### 19.3. Consideraciones de Diseño

| Aspecto | Consideración | Impacto en Class Design |
|---------|---------------|------------------------|
| **Stateless Controls** | Todos los Controls son stateless | Singleton scope, thread-safe |
| **Aggregate Root** | Equino es Aggregate Root | Transacciones pasan por Equino |
| **Value Objects** | DIDProvisional, DIDDefinitivo son inmutables | Immutable classes, equality by value |
| **Domain Events** | EquinoRegularizado, DIDMigrado, etc. son eventos de dominio | Event sourcing pattern |
| **Repository Pattern** | PersistenceManager usa Repository | Interface + implementation |
| **Service Layer** | Controls son services | @Service annotation, transactional |
| **Dependency Injection** | Controls injected en Coordinator | Constructor injection |
| **Error Handling** | Result pattern para errores | Result<T, E> type |
| **Regulatory Compliance** | Validators específicos para SENASA/Stud Book | Circuit breakers + fallbacks |
| **Legal Hold Enforcement** | LegalHoldValidator + LegalHoldResolver | HOUSHI integration + manual fallback |
| **Atomic Migration** | DIDMigrator + StateTransitionManager en transacción ACID | Complex transaction management |
| **Alert Cancellation** | AlertCanceller en batch | Batch processing + async notification |

---

## 20. Referencias Cruzadas

### 20.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-03) | Requisitos que los mensajes deben satisfacer |
| `02_Use_Case_Diagram.md` (UMA-03) | Actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-03) | Actividades mapeadas a mensajes |
| `04_Initial_Domain_Model.md` (UMA-03) | Entidades que intercambian mensajes |
| `05_State_Machine_Diagram.md` (UMA-03) | Estados gestionados por mensajes |
| `06_Robustness_Diagram.md` (UMA-03) | Componentes BCE como lifelines |
| `08_Final_Class_Design.md` | Evoluciona a diseño final de clases |
| `10_UC_Specific_Data_Model.md` | Modelo de datos específico |
| `13_Test_Strategy_and_Acceptance.md` | Tests de mensajes |
| `14_Traceability_Matrix.md` | Trazabilidad completa |

### 20.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `09_Cryptographic_Standards.md` | PQC + LTV en MSG-099, MSG-100, MSG-104 |
| `10_AI_Ethics_Standards.md` | ML en DuplicateDetector |
| `11_Privacy_Framework.md` | Privacidad en mensajes |
| `Security_Threat_Model.md` | Amenazas STRIDE |
| `Compliance_Framework.md` | Marco regulatorio (Ley 14.346, SENASA) |

### 20.3. Estándares Externos

| Estándar | Organización | URL | Aplicación |
|----------|--------------|-----|------------|
| **UML 2.5** | OMG | https://www.omg.org/spec/UML/ | Notación de diagramas |
| **ISO/IEC/IEEE 29148** | ISO | https://www.iso.org/standard/72083.html | Requirements engineering |
| **RFC 2119** | IETF | https://tools.ietf.org/html/rfc2119 | MUST/SHOULD/MAY |
| **CloudEvents** | CNCF | https://cloudevents.io/ | Formato de eventos |
| **OpenAPI 3.0** | OpenAPI | https://www.openapis.org/ | API contracts |
| **W3C DID Core** | W3C | https://www.w3.org/TR/did-core/ | Migración de DID |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Identificación equina |
| **GDPR** | UE | https://gdpr.eu/ | Protección de datos |
| **RFC 3126** | IETF | https://tools.ietf.org/html/rfc3126 | Long-Term Validation |
| **RFC 3161** | IETF | https://tools.ietf.org/html/rfc3161 | Timestamps |

### 20.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **Diagramming** | PlantUML, Lucidchart, draw.io | Creación de diagramas |
| **Simulation** | Simul8, AnyLogic | Simulación de secuencias |
| **Validation** | Custom scripts | Trazabilidad automática |
| **Documentation** | Markdown, Git | Versionado |
| **Testing** | Pact, WireMock | Contract testing |
| **Monitoring** | Datadog, Grafana | Métricas de mensajes |

---

## 21. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-16 | Gastón Ruiz | Creación inicial del Sequence Diagram con diagrama principal (124 mensajes, 40+ lifelines, 9 fragmentos), 6 diagramas de flujos alternativos, 21 diagramas de flujos de excepción, descripción detallada de mensajes, 3 matrices de trazabilidad, consideraciones de concurrencia/performance/seguridad/privacidad/regulatorias, 10 ADRs y 10 riesgos |

---

## 22. Anexos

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
- **Anexo K:** Regulatory Compliance Checklist por Mensaje
- **Anexo L:** UML 2.5 Specification (https://www.omg.org/spec/UML/)
- **Anexo M:** ISO/IEC/IEEE 29148 (https://www.iso.org/standard/72083.html)
- **Anexo N:** CloudEvents Specification (https://cloudevents.io/)
- **Anexo O:** OpenAPI 3.0 Specification (https://www.openapis.org/)
- **Anexo P:** W3C DID Core Specification (https://www.w3.org/TR/did-core/)
- **Anexo Q:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo R:** SENASA Resolución 211/2019 - Identificación Equina
- **Anexo S:** GDPR - Protección de Datos
- **Anexo T:** RFC 3126 - Long-Term Validation
- **Anexo U:** RFC 3161 - Timestamps

---

<div align="center">
<i>馬 — "Caballo" — El diagrama de secuencia como corazón dinámico de la regularización de identidad en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-03 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🔄 Este documento contiene el diagrama de secuencia del UC UMA-03. Acceso obligatorio para Domain Architects, Tech Leads, Legal Counsel y desarrolladores.</i>
</div>