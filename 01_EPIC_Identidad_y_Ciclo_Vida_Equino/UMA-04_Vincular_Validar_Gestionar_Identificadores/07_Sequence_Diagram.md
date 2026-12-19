# 07_Sequence_Diagram — Diagrama de Secuencia del UC UMA-04: Vincular, Validar y Gestionar Identificadores

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-04 — Vincular, Validar y Gestionar Identificadores  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-16  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Diagrama de Secuencia — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Domain Architects, Tech Leads, QA Leads, Legal Counsel, Compliance Officers y auditores de diseño  
> **Estándar de Referencia:** UML 2.5 Sequence Diagrams, ISO/IEC/IEEE 29148, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019  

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

Este **Sequence Diagram** modela formalmente las **interacciones dinámicas entre objetos** del caso de uso **UMA-04: Vincular, Validar y Gestionar Identificadores** a lo largo del tiempo, utilizando el estándar **UML 2.5**. Documenta los **mensajes síncronos y asíncronos**, los **fragmentos de interacción** (alt, loop, par, break, critical, opt), los **timelines de performance** y las **secuencias de mensajes** para todos los flujos principales, alternativos y de excepción, con énfasis en las particularidades únicas de este UC:

- **CRUD completo** sobre identificadores (vincular, verificar, actualizar, desvincular, re-verificar, consultar historial)
- **Validación regulatoria** con SENASA, Stud Book y FEI en paralelo
- **Re-verificación periódica** automática cada 12 meses con Job Scheduler
- **Desvinculación segura** con justificación obligatoria y soft delete
- **Historial inmutable** (append-only) de todos los cambios
- **Optimistic locking** con campo `version` para prevenir race conditions
- **Integración con UMA-05** para detección de duplicados fuzzy
- **Fallback graceful** para APIs regulatorias con flag `pending_verification`

### 1.2. Propósito

1. **Visualizar interacciones dinámicas**: Mostrar cómo los 67 componentes BCE interactúan en el tiempo
2. **Documentar mensajes**: Especificar nombre, parámetros, retorno y tipo (sync/async) de cada mensaje
3. **Modelar fragmentos de interacción**: alt (alternativas), loop (bucles), par (paralelo), break (excepción), critical (región crítica), opt (opcional)
4. **Validar arquitectura**: Verificar que los componentes del Robustness Diagram pueden cumplir todos los flujos
5. **Servir de base**: Para el diseño final de clases y la implementación
6. **Facilitar trazabilidad**: Mapear mensajes a requisitos, actividades y estados
7. **Identificar bottlenecks**: Puntos de alta latencia o complejidad
8. **Documentar concurrencia**: Mensajes paralelos y sincronización
9. **Especificar performance**: Timings y SLAs por mensaje
10. **Servir como contrato**: Entre frontend, backend, sistemas regulatorios y legal

### 1.3. Alcance

Este documento cubre:

- ✅ **6 diagramas de secuencia principales** (uno por cada operación CRUD: vincular, verificar, actualizar, desvincular, re-verificar, consultar historial)
- ✅ **6 diagramas de secuencia de flujos alternativos** (fallback regulatorio, re-verificación on-demand, idempotency, dry-run, duplicado probable, exportación historial)
- ✅ **16 diagramas de secuencia de flujos de excepción**
- ✅ **150+ mensajes** documentados con nombre, parámetros, retorno y tipo
- ✅ **25 fragmentos de interacción** (alt, loop, par, break, critical, opt)
- ✅ **55+ lifelines** (actores, boundaries, controls, entities, sistemas externos)
- ✅ **3 matrices de trazabilidad** (mensajes vs. requisitos, actividades, estados)
- ✅ **Consideraciones de concurrencia** con mensajes paralelos
- ✅ **Consideraciones de performance** con timings por mensaje
- ✅ **Consideraciones de seguridad y privacidad** por mensaje
- ✅ **Consideraciones regulatorias** (ISO 11784/11785, UELN, SENASA, FEI, GDPR)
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
| `01_Requirements_Specification.md` (UMA-04) | **Fuente**: requisitos que los mensajes deben satisfacer |
| `02_Use_Case_Diagram.md` (UMA-04) | **Contexto**: actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-04) | **Refina**: actividades en mensajes secuenciales |
| `04_Initial_Domain_Model.md` (UMA-04) | **Complementa**: entidades que intercambian mensajes |
| `05_State_Machine_Diagram.md` (UMA-04) | **Complementa**: estados gestionados por mensajes |
| `06_Robustness_Diagram.md` (UMA-04) | **Refina**: componentes BCE en lifelines |
| `08_Final_Class_Design.md` | **Evoluciona**: diseño final de clases |
| `10_UC_Specific_Data_Model.md` | **Complementa**: modelo de datos |

---

## 2. Metodología y Estándares Aplicados

### 2.1. UML 2.5 Sequence Diagrams

**Elementos modelados:**

| Elemento | Notación UML | Uso en UC04 |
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
| **Lifeline Control** | `:ControlName` | `:IdentifierManagementCoordinator` |
| **Lifeline Entity** | `:EntityName` | `:Identificador` |
| **Lifeline System** | `:SystemName` | `:SHUGO_IAM` |
| **Message Sync** | `methodName(param): returnType` | `validateToken(token): Claims` |
| **Message Async** | `methodName(param)` | `publishEvent(event)` |
| **Fragment alt** | `[condition]` | `[token válido]` |
| **Fragment loop** | `[condition, min..max]` | `[retry, 1..3]` |
| **Fragment par** | `parallel` | — |
| **Timing** | `{time constraint}` | `{< 500ms}` |

### 2.3. Principios de Diseño

| # | Principio | Descripción |
|---|-----------|-------------|
| **SD1** | **Complete** | Todos los flujos CRUD documentados |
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
| **SD12** | **CRUD-Aware** | Operaciones CRUD completas modeladas |

---

## 3. Principios de Diseño del Diagrama de Secuencia

### 3.1. Reglas de Construcción

| Regla | Descripción | Aplicación en UC04 |
|-------|-------------|-------------------|
| **R1** | Cada mensaje debe tener nombre único | MSG-001 a MSG-150+ |
| **R2** | Mensajes síncronos deben tener respuesta | validateToken → claims |
| **R3** | Mensajes asíncronos no tienen respuesta | publishEvent |
| **R4** | Fragmentos deben tener condiciones claras | [token válido] |
| **R5** | Lifelines deben representar componentes reales | WebForm, API, Controls |
| **R6** | Activation bars deben mostrar duración | {< 50ms} |
| **R7** | Self messages para lógica interna | coordinator.validate() |
| **R8** | Create/Destroy para ciclo de vida | new Identificador(), softDelete identificador |
| **R9** | Notes para contexto adicional | SLA, RF, RNF, REG references |
| **R10** | Constraints para timing | {< 2500ms total} |

### 3.2. Paleta de Colores (Semántica)

| Color | Tipo de Lifeline | Uso |
|-------|------------------|-----|
| **🔵 Azul** | Actor Primario | Coordinador, Veterinario, Propietario |
| **🟢 Verde** | Boundary | WebForm, API Endpoint |
| **🟠 Naranja** | Control | IdentifierManagementCoordinator, Validators, Managers |
| **🟣 Morado** | Entity | Equino, Identificador, HistorialIdentificadores |
| **⚫ Negro** | Sistema Externo | SHUGO, KIZUSHI, SENASA, Stud Book, FEI |
| **🔴 Rojo** | Mensaje de Error | Excepciones, fallos |
| **🟡 Amarillo** | Mensaje Asíncrono | Events, notifications |
| **🟤 Marrón** | Regulatory Component | SENASA, Stud Book, FEI interactions |
| **🟤 Gris** | Scheduler Component | Job Scheduler, ReVerifyingManager |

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
[RF-005, RF-016] [RNF-017, RNF-018] [REG: ISO 11784/11785, UELN, SENASA Res. 211/2019]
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
SD --> CD
CD --> TD
TD --> CD2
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
| **Coordinador** | `:Coordinador` | `iniciarGestion()`, `confirmar()` |
| **Veterinario** | `:Veterinario` | `verificarIdentificador()`, `reVerificar()` |
| **Propietario** | `:Propietario` | `actualizarDatos()`, `consultarHistorial()` |
| **WebForm** | `:WebForm` | `submit(data)`, `showResult(response)` |
| **API Endpoint** | `:API_Endpoint` | `POST/PATCH/DELETE /v1/equinos/{id}/identificadores`, `return 201/200` |
| **IdentifierManagementCoordinator** | `:IdMgrCoord` | `vincularIdentificador()`, `verificar()`, `actualizar()`, `desvincular()`, `reVerificar()`, `consultarHistorial()` |
| **FormatValidator** | `:FormatVal` | `validateFormat(tipo, valor)` |
| **MicrochipValidator** | `:MicrochipVal` | `validate(microchip)` |
| **UELNValidator** | `:UELNVal` | `validate(ueln)` |
| **SENASAValidator** | `:SENASAVal` | `validateMicrochip(microchip)` |
| **StudBookValidator** | `:StudBookVal` | `validateUELN(ueln)` |
| **FEIValidator** | `:FEIVal` | `validateRegistroFEI(registro)` |
| **UniquenessChecker** | `:UniqCheck` | `checkUniqueness(tipo, valor)` |
| **DuplicateDetector** | `:DupDetect` | `detectDuplicates(tipo, valor)` |
| **LinkingManager** | `:LinkMgr` | `linkIdentifier(equino, command)` |
| **VerifyingManager** | `:VerifyMgr` | `verifyIdentifier(identificador, organismo)` |
| **UpdatingManager** | `:UpdateMgr` | `updateIdentifier(identificador, command)` |
| **UnlinkingManager** | `:UnlinkMgr` | `unlinkIdentifier(identificador, justificacion)` |
| **ReVerifyingManager** | `:ReVerifyMgr` | `reVerifyIdentifier(identificador)` |
| **HistoryManager** | `:HistMgr` | `queryHistory(equinoId, filtros)` |
| **JustificationValidator** | `:JustifVal` | `validate(justificacion)` |
| **VersionManager** | `:VersionMgr` | `incrementVersion(entity)` |
| **Equino** | `:Equino` | `load()`, `vincularIdentificador()`, etc. |
| **Identificador** | `:Identificador` | `crear()`, `verificar()`, `actualizar()`, `desvincular()` |
| **HistorialIdentificadores** | `:Historial` | `crear()`, `findByEquinoId()` |
| **OrganismoCertificador** | `:Organismo` | `verificarIdentificador(valor)` |
| **AlertaReVerificacion** | `:Alerta` | `crear()`, `ejecutar()` |
| **SolicitudReVerificacion** | `:Solicitud` | `crear()`, `procesar()` |
| **SHUGO IAM** | `:SHUGO_IAM` | `introspectToken()`, `evaluatePolicies()` |
| **KIZUSHI** | `:KIZUSHI` | `sealEvent()`, `storeInWORM()` |
| **HITO** | `:HITO` | `validateOwner()`, `validateLegalHold()` |
| **NOTIFY** | `:NOTIFY` | `sendNotification()` |
| **OMOTE** | `:OMOTE` | `updatePublicProfile()` |
| **UMA-05** | `:UMA05` | `detectDuplicates()` |
| **Job Scheduler** | `:JobScheduler` | `triggerReVerification()` |
| **SENASA** | `:SENASA` | `validateMicrochip()`, `notifyVinculacion()` |
| **Stud Book** | `:StudBook` | `validateUELN()`, `notifyVinculacion()` |
| **FEI** | `:FEI` | `validateRegistro()`, `notifyVinculacion()` |
| **Kafka** | `:Kafka` | `publish(topic, event)` |

### 4.3. Diferencias Clave con UCs Anteriores

| Aspecto | UMA-01 | UMA-02 | UMA-03 | UMA-04 |
|---------|--------|--------|--------|--------|
| **Lifelines** | 23 | 33 | 40+ | **55+** (+ FormatValidator, MicrochipValidator, UELNValidator, SENASAValidator, StudBookValidator, FEIValidator, UniquenessChecker, DuplicateDetector, LinkingManager, VerifyingManager, UpdatingManager, UnlinkingManager, ReVerifyingManager, HistoryManager, JustificationValidator, VersionManager, UMA-05, Job Scheduler) |
| **Mensajes** | 60+ | 98+ | 124+ | **150+** |
| **Fragmentos** | 15 | 20 | 25+ | **30+** |
| **Flujos principales** | 1 | 1 | 1 | **6** (uno por cada operación CRUD) |
| **Flujos alternativos** | 6 | 8 | 6 | **6** |
| **Flujos de excepción** | 19 | 22 | 17 | **16** |
| **CRUD messages** | Create only | Create only | Update + Migrate | **Full CRUD** |
| **Regulatory messages** | 0 | 0 | 15+ | **18+** |
| **Re-verification messages** | 0 | 0 | 0 | **8+** |
| **History messages** | 0 | 0 | 8+ | **10+** |
| **Unlinking messages** | 0 | 0 | 0 | **6+** |

---

## 5. Diagrama de Secuencia Principal (Happy Path)

### 5.1. Diagrama UML Completo: Vinculación de Identificador

```plantuml
@startuml UC04_Sequence_Diagram_Vinculacion
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 7
skinparam sequenceArrowThickness 2
skinparam sequenceParticipantBackgroundColor #E3F2FD
skinparam sequenceParticipantBorderColor #1976D2
skinparam sequenceLifeLineBorderColor #424242
skinparam sequenceGroupBackgroundColor #FFF3E0
skinparam sequenceGroupBorderColor #F57C00

title Diagrama de Secuencia Principal — UC04: Vincular Identificador (疾風)

actor "Coordinador" as Coord #1976D2
participant "WebForm\n(B-001)" as WebForm #1976D2
participant "API Endpoint\n(B-002)" as API #1976D2
participant "Identifier\nManagement\nCoordinator (C-001)" as IdMgrCoord #388E3C
participant "Authentication\nValidator (C-002)" as AuthVal #388E3C
participant "SHUGO IAM\n(A-005)" as SHUGO #757575
participant "Authorization\nValidator (C-003)" as AuthzVal #388E3C
participant "Owner\nValidator (C-004)" as OwnerVal #388E3C
participant "HITO\n(A-006)" as HITO #757575
participant "Equino\nValidator (C-005)" as EquinoVal #388E3C
participant "Legal Hold\nValidator (C-006)" as LegalHoldVal #388E3C
participant "Format\nValidator (C-007)" as FormatVal #388E3C
participant "Microchip\nValidator (C-008)" as MicrochipVal #388E3C
participant "UELN\nValidator (C-009)" as UELNVal #388E3C
participant "Uniqueness\nChecker (C-013)" as UniqCheck #388E3C
participant "Duplicate\nDetector (C-014)" as DupDetect #388E3C
participant "UMA-05\n(A-009)" as UMA05 #757575
participant "SENASA\nValidator (C-010)" as SENASAVal #388E3C
participant "SENASA\n(A-011)" as SENASA #424242
participant "Stud Book\nValidator (C-011)" as StudBookVal #388E3C
participant "Stud Book\n(A-012)" as StudBook #424242
participant "FEI\nValidator (C-012)" as FEIVal #388E3C
participant "FEI\n(A-013)" as FEI #424242
participant "Linking\nManager (C-015)" as LinkMgr #388E3C
participant "Version\nManager (C-026)" as VersionMgr #388E3C
participant "Persistence\nManager (C-021)" as PersistMgr #388E3C
participant "Equino\n(E-001)" as Equino #F57C00
participant "Identificador\n(E-002)" as Identif #F57C00
participant "Historial\n(E-003)" as Historial #F57C00
participant "Event\nPublisher (C-022)" as EventPub #388E3C
participant "Kafka" as Kafka #757575
participant "Sealing\nManager (C-023)" as SealMgr #388E3C
participant "KIZUSHI\n(A-004)" as KIZUSHI #757575
participant "Stakeholder\nNotifier (C-024)" as StakeholderNotif #388E3C
participant "NOTIFY\n(A-007)" as NOTIFY #757575
participant "OMOTE\n(A-008)" as OMOTE #757575

Coord -> WebForm : MSG-001: seleccionarEquinoIdentificado()\n{< 100ms}
activate WebForm
WebForm -> API : MSG-002: POST /v1/equinos/{id}/identificadores\n{body: VincularIdentificadorCommand}\n{< 500ms}
activate API
API -> IdMgrCoord : MSG-003: vincularIdentificador(equinoId, command)\n{< 2500ms total}
activate IdMgrCoord

== Autenticación y Autorización ==
IdMgrCoord -> AuthVal : MSG-004: validateToken(token)\n{SLA: <50ms}
activate AuthVal
AuthVal -> SHUGO : MSG-005: introspectToken(token)\n{OIDC}
activate SHUGO
SHUGO --> AuthVal : MSG-006: return Claims\n{sub, roles, tenant_id}
deactivate SHUGO
AuthVal --> IdMgrCoord : MSG-007: return Result<Claims>\n{[token válido]}
deactivate AuthVal

IdMgrCoord -> AuthzVal : MSG-008: checkPermission(claims, "uma:identificador:manage")\n{SLA: <50ms}
activate AuthzVal
AuthzVal -> SHUGO : MSG-009: evaluatePolicies(claims)\n{OPA/Rego}
activate SHUGO
SHUGO --> AuthzVal : MSG-010: return Decision\n{allow}
deactivate SHUGO
AuthzVal --> IdMgrCoord : MSG-011: return Result<boolean>\n{[allow]}
deactivate AuthzVal

== Validación de Propietario, Equino y Legal Hold ==
IdMgrCoord -> OwnerVal : MSG-012: validateOwner(actorDID, equinoId)\n{SLA: <100ms}
activate OwnerVal
OwnerVal -> HITO : MSG-013: validateOwner(actorDID)\n{REST}
activate HITO
HITO --> OwnerVal : MSG-014: return OwnerValido\n{actorDID, tipo, activo}
deactivate HITO
OwnerVal --> IdMgrCoord : MSG-015: return Result<void>\n{[propietario OK]}
deactivate OwnerVal

IdMgrCoord -> EquinoVal : MSG-016: validateEquino(equinoId)\n{SLA: <30ms}
activate EquinoVal
EquinoVal -> Equino : MSG-017: findById(equinoId)\n{DB Query}
activate Equino
Equino --> EquinoVal : MSG-018: return Equino\n{estadoVital: Activo}
deactivate Equino
EquinoVal -> Equino : MSG-019: validateEstadoVital(Activo)\n{State Machine}
activate Equino
Equino --> EquinoVal : MSG-020: return Result<void>\n{[estado es Activo]}
deactivate Equino
EquinoVal --> IdMgrCoord : MSG-021: return Result<void>\n{[equino válido]}
deactivate EquinoVal

IdMgrCoord -> LegalHoldVal : MSG-022: validateLegalHold(equino)\n{SLA: <100ms}
activate LegalHoldVal
LegalHoldVal -> HITO : MSG-023: validateLegalHold(equinoId)\n{REST}
activate HITO
HITO --> LegalHoldVal : MSG-024: return LegalHoldStatus\n{activo: false}
deactivate HITO
LegalHoldVal --> IdMgrCoord : MSG-025: return Result<void>\n{[legal hold resuelto]}
deactivate LegalHoldVal

== Validación de Formato ==
IdMgrCoord -> FormatVal : MSG-026: validateFormat(tipo, valor)\n{SLA: <10ms}
activate FormatVal

alt [tipo == Microchip]
    FormatVal -> MicrochipVal : MSG-027: validate(microchip)
    activate MicrochipVal
    MicrochipVal -> MicrochipVal : MSG-028: validateFormat(ISO 11784/11785)\nvalidateChecksumLuhn()\n{Self messages}
    MicrochipVal --> FormatVal : MSG-029: return Result<void>\n{[microchip válido]}
    deactivate MicrochipVal
else [tipo == UELN]
    FormatVal -> UELNVal : MSG-030: validate(ueln)
    activate UELNVal
    UELNVal -> UELNVal : MSG-031: validateFormat(15 chars)\nvalidateStructure([País 3][Raza 3][Serial 9])\n{Self messages}
    UELNVal --> FormatVal : MSG-032: return Result<void>\n{[UELN válido]}
    deactivate UELNVal
else [otros tipos]
    FormatVal -> FormatVal : MSG-033: validateOther(tipo, valor)\n{Self message}
end

FormatVal --> IdMgrCoord : MSG-034: return Result<void>\n{[formato válido]}
deactivate FormatVal

== Verificación de Unicidad ==
IdMgrCoord -> UniqCheck : MSG-035: checkUniqueness(tipo, valor)\n{SLA: <20ms}
activate UniqCheck
UniqCheck -> Identif : MSG-036: findByTipoYValor(tipo, valor)\n{DB Query}
activate Identif
Identif --> UniqCheck : MSG-037: return Result<void>\n{[sin duplicados]}
deactivate Identif
UniqCheck --> IdMgrCoord : MSG-038: return Result<void>\n{[sin duplicados]}
deactivate UniqCheck

== Detección de Duplicados Fuzzy (UMA-05) ==
IdMgrCoord -> DupDetect : MSG-039: detectDuplicates(tipo, valor)\n{SLA: <500ms}
activate DupDetect
DupDetect -> UMA05 : MSG-040: queryUMA05(tipo, valor)\n{Event call}
activate UMA05
UMA05 --> DupDetect : MSG-041: return DeteccionDuplicadosResponse\n{score: 0.45, duplicadoProbable: false}
deactivate UMA05
DupDetect --> IdMgrCoord : MSG-042: return Result<DeteccionDuplicadosResponse>\n{[sin duplicados fuzzy]}
deactivate DupDetect

== Validación Regulatoria (Paralelo) ==
IdMgrCoord -> SENASAVal : MSG-043: validateMicrochip(microchip)\n{SLA: <2000ms}
activate SENASAVal

par Validaciones Regulatorias en Paralelo
    SENASAVal -> SENASA : MSG-044: POST /v1/microchips/verificar\n{REST, timeout 2s}
    activate SENASA
    SENASA --> SENASAVal : MSG-045: return SENASAResponse\n{valido: true}
    deactivate SENASA
else
    IdMgrCoord -> StudBookVal : MSG-046: validateUELN(ueln)\n{SLA: <2000ms}
    activate StudBookVal
    StudBookVal -> StudBook : MSG-047: GET /v1/ueln/{ueln}\n{REST, timeout 2s}
    activate StudBook
    StudBook --> StudBookVal : MSG-048: return StudBookResponse\n{valido: true}
    deactivate StudBook
    StudBookVal --> IdMgrCoord : MSG-049: return Result<void>\n{[UELN válido]}
    deactivate StudBookVal
else
    IdMgrCoord -> FEIVal : MSG-050: validateRegistroFEI(registro)\n{SLA: <2000ms}
    activate FEIVal
    FEIVal -> FEI : MSG-051: GET /v1/registros/{registro}\n{REST, timeout 2s}
    activate FEI
    FEI --> FEIVal : MSG-052: return FEIResponse\n{valido: true}
    deactivate FEI
    FEIVal --> IdMgrCoord : MSG-053: return Result<void>\n{[registro FEI válido]}
    deactivate FEIVal
end

SENASAVal --> IdMgrCoord : MSG-054: return Result<void>\n{[microchip válido]}
deactivate SENASAVal

== Vinculación ==
IdMgrCoord -> LinkMgr : MSG-055: linkIdentifier(equino, command)\n{SLA: <100ms}
activate LinkMgr
LinkMgr -> Identif : MSG-056: crear(command)\n{Entity creation}
activate Identif
Identif --> LinkMgr : MSG-057: return Identificador\n{creado}
deactivate Identif
LinkMgr -> Historial : MSG-058: crear(Vinculacion, null, datosNuevos, null)\n{Append-only}
activate Historial
Historial --> LinkMgr : MSG-059: return HistorialIdentificadores\n{creado}
deactivate Historial
LinkMgr -> VersionMgr : MSG-060: incrementVersion(equino)\n{Optimistic locking}
activate VersionMgr
VersionMgr -> Equino : MSG-061: version += 1
activate Equino
Equino --> VersionMgr : MSG-062: return Result<void>\n{[versión incrementada]}
deactivate Equino
VersionMgr --> LinkMgr : MSG-063: return Result<void>\n{[versión actualizada]}
deactivate VersionMgr
LinkMgr --> IdMgrCoord : MSG-064: return Result<Identificador>\n{[identificador vinculado]}
deactivate LinkMgr

== Persistencia (Transacción ACID) ==
IdMgrCoord -> PersistMgr : MSG-065: persistData(equino, identificador)\n{SLA: <80ms}
activate PersistMgr

critical Transacción ACID
    PersistMgr -> Equino : MSG-066: update()\n{Aggregate Root}
    activate Equino
    Equino --> PersistMgr : MSG-067: return Equino\n{actualizado}
    deactivate Equino
    
    PersistMgr -> Identif : MSG-068: create()\n{Entity}
    activate Identif
    Identif --> PersistMgr : MSG-069: return Identificador\n{creado}
    deactivate Identif
    
    PersistMgr -> Historial : MSG-070: create()\n{Append-only}
    activate Historial
    Historial --> PersistMgr : MSG-071: return HistorialIdentificadores\n{creado}
    deactivate Historial
end

PersistMgr --> IdMgrCoord : MSG-072: return Result<void>\n{[commit exitoso]}
deactivate PersistMgr

== Emisión de Eventos ==
IdMgrCoord -> EventPub : MSG-073: publishEvents(identificador)\n{SLA: <20ms async}
activate EventPub

par Publicación de Eventos en Paralelo
    EventPub -> Kafka : MSG-074: publish(topic: "uma.identificadores.vinculados",\nkey: identificador_id,\nvalue: CloudEvent IdentificadorVinculado)\n{Async}
    activate Kafka
    Kafka --> EventPub : MSG-075: return ack
    deactivate Kafka
else
    EventPub -> Kafka : MSG-076: publish(topic: "uma.identificadores.verificados",\nkey: identificador_id,\nvalue: CloudEvent IdentificadorVerificado)\n{Async}
    activate Kafka
    Kafka --> EventPub : MSG-077: return ack
    deactivate Kafka
end

EventPub --> IdMgrCoord : MSG-078: return Result<void>\n{[eventos publicados]}
deactivate EventPub

== Sellado Criptográfico ==
IdMgrCoord -> SealMgr : MSG-079: sealEvents(events)\n{SLA: <500ms}
activate SealMgr

par Sellado Criptográfico en Paralelo
    SealMgr -> SealMgr : MSG-080: calculateSHA512(event)\n{< 10ms}
else
    SealMgr -> SealMgr : MSG-081: signWithEd25519(hash)\n{< 5ms}
else
    SealMgr -> SealMgr : MSG-082: signWithMLDSA65(hash)\n{< 100ms}
else
    SealMgr -> KIZUSHI : MSG-083: getTimestamp(hash)\n{RFC 3161, < 50ms}
    activate KIZUSHI
    KIZUSHI --> SealMgr : MSG-084: return Timestamp
    deactivate KIZUSHI
end

SealMgr -> SealMgr : MSG-085: createLTVArchive(hash, signatures, timestamp)\n{RFC 3126, < 100ms}
SealMgr -> KIZUSHI : MSG-086: storeInWORM(archive)\n{S3 Object Lock, < 200ms}
activate KIZUSHI
KIZUSHI --> SealMgr : MSG-087: return ltv_archive_ref
deactivate KIZUSHI
SealMgr --> IdMgrCoord : MSG-088: return Result<LTVArchive>\n{[eventos sellados]}
deactivate SealMgr

== Notificación a Stakeholders ==
IdMgrCoord -> StakeholderNotif : MSG-089: notifyStakeholders(identificador)\n{SLA: <500ms}
activate StakeholderNotif

par Notificaciones en Paralelo
    StakeholderNotif -> NOTIFY : MSG-090: notifyOwner(identificador)\n{Event-driven, async}
    activate NOTIFY
    NOTIFY --> StakeholderNotif : MSG-091: return ack
    deactivate NOTIFY
else
    StakeholderNotif -> NOTIFY : MSG-092: notifyCoordinator(identificador)\n{Event-driven, async}
    activate NOTIFY
    NOTIFY --> StakeholderNotif : MSG-093: return ack
    deactivate NOTIFY
else
    alt [Si hay microchip]
        StakeholderNotif -> SENASA : MSG-094: notifyVinculacion(identificador, microchip)\n{REST, timeout 2s}
        activate SENASA
        SENASA --> StakeholderNotif : MSG-095: return confirmation
        deactivate SENASA
    end
else
    alt [Si hay UELN]
        StakeholderNotif -> StudBook : MSG-096: notifyVinculacion(identificador, ueln)\n{REST, timeout 2s}
        activate StudBook
        StudBook --> StakeholderNotif : MSG-097: return confirmation
        deactivate StudBook
    end
else
    alt [Si hay registro FEI]
        StakeholderNotif -> FEI : MSG-098: notifyVinculacion(identificador, registro)\n{REST, timeout 2s}
        activate FEI
        FEI --> StakeholderNotif : MSG-099: return confirmation
        deactivate FEI
    end
else
    StakeholderNotif -> OMOTE : MSG-100: updatePublicProfile(identificador)\n{REST, timeout 1s}
    activate OMOTE
    OMOTE --> StakeholderNotif : MSG-101: return confirmation\n{perfil actualizado}
    deactivate OMOTE
end

StakeholderNotif --> IdMgrCoord : MSG-102: return Result<void>\n{[stakeholders notificados]}
deactivate StakeholderNotif

== Respuesta al Cliente ==
IdMgrCoord -> API : MSG-103: return IdentificadorResponse\n{id, tipo, valor, estadoVerificacion: Verificado,\norganismoCertificador, fechaVinculacion}\n{HTTP 201 Created}
deactivate IdMgrCoord
API -> WebForm : MSG-104: return 201 + Location header\n+ X-Hayate-Signature\n+ X-Hayate-PQC-Signature\n+ X-Request-Id
deactivate API
WebForm -> Coord : MSG-105: showConfirmation(identificador)\n{Identificador vinculado y verificado}
deactivate WebForm

== Métricas y Audit Trail (Async) ==
IdMgrCoord -> IdMgrCoord : MSG-106: incrementMetric(\n"identificadores_vinculados_total")\n{Self message}

IdMgrCoord -> KIZUSHI : MSG-107: logAuditTrail(\ntype: "IdentificadorVinculado",\nactor: actorDID,\nresource: identificador_id)\n{Async}
activate KIZUSHI
KIZUSHI --> IdMgrCoord : MSG-108: return confirmation
deactivate KIZUSHI

@enduml
```

### 5.2. Resumen del Flujo Principal de Vinculación

| Fase | Mensajes | Duración Estimada | SLA Total |
|------|----------|-------------------|-----------|
| **Autenticación y Autorización** | MSG-004 a MSG-011 | < 100ms | < 100ms |
| **Validación de Propietario, Equino y Legal Hold** | MSG-012 a MSG-025 | < 230ms | < 300ms |
| **Validación de Formato** | MSG-026 a MSG-034 | < 10ms | < 20ms |
| **Verificación de Unicidad** | MSG-035 a MSG-038 | < 20ms | < 30ms |
| **Detección de Duplicados Fuzzy** | MSG-039 a MSG-042 | < 500ms | < 600ms |
| **Validación Regulatoria (paralelo)** | MSG-043 a MSG-054 | < 2000ms | < 2500ms |
| **Vinculación** | MSG-055 a MSG-064 | < 100ms | < 150ms |
| **Persistencia (ACID)** | MSG-065 a MSG-072 | < 80ms | < 100ms |
| **Emisión de Eventos** | MSG-073 a MSG-078 | < 20ms | < 50ms |
| **Sellado Criptográfico** | MSG-079 a MSG-088 | < 500ms | < 600ms |
| **Notificación a Stakeholders** | MSG-089 a MSG-102 | < 500ms | < 1000ms |
| **Respuesta al Cliente** | MSG-103 a MSG-105 | < 10ms | < 20ms |
| **Métricas y Audit Trail** | MSG-106 a MSG-108 | < 50ms async | < 100ms |
| **TOTAL** | **108 mensajes** | **~1500ms p50** | **< 2500ms p95** |

### 5.3. Fragmentos de Interacción Utilizados

| Fragmento | Tipo | Condición | Mensajes |
|-----------|------|-----------|----------|
| **F-001** | alt | Tipo de identificador (Microchip/UELN/Otros) | MSG-027 a MSG-033 |
| **F-002** | par | Validaciones regulatorias en paralelo | MSG-044 a MSG-054 |
| **F-003** | critical | Transacción ACID | MSG-066 a MSG-071 |
| **F-004** | par | Publicación de eventos en paralelo | MSG-074 a MSG-077 |
| **F-005** | par | Sellado criptográfico en paralelo | MSG-080 a MSG-084 |
| **F-006** | par | Notificaciones a stakeholders en paralelo | MSG-090 a MSG-101 |
| **F-007** | opt | Notificación a SENASA (si microchip) | MSG-094, MSG-095 |
| **F-008** | opt | Notificación a Stud Book (si UELN) | MSG-096, MSG-097 |
| **F-009** | opt | Notificación a FEI (si registro FEI) | MSG-098, MSG-099 |

---

## 6. Diagramas de Secuencia de Flujos Alternativos

### 6.1. Alternativa 1: Fallback Regulatorio Graceful (SENASA Caído)

```plantuml
@startuml UC04_Alt_FallbackRegulatorio
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 1 — Fallback Regulatorio Graceful (疾風)

participant "IdentifierManagementCoordinator" as IdMgrCoord
participant "SENASAValidator" as SENASAVal
participant "SENASA" as SENASA
participant "LinkingManager" as LinkMgr
participant "Identificador" as Identif
participant "AlertaReVerificacion" as Alerta

IdMgrCoord -> SENASAVal : MSG-ALT-001: validateMicrochip(microchip)
activate SENASAVal

SENASAVal -> SENASA : MSG-ALT-002: POST /v1/microchips/verificar\n{REST, timeout 2s}
activate SENASA

alt [SENASA disponible]
    SENASA --> SENASAVal : MSG-ALT-003: return SENASAResponse\n{valido: true}
    SENASAVal --> IdMgrCoord : MSG-ALT-004: return Result<void>\n{[microchip válido]}
else [SENASA timeout > 2000ms]
    SENASA --> SENASAVal : MSG-ALT-005: return Error\n{timeout}
    
    SENASAVal -> SENASAVal : MSG-ALT-006: activateCircuitBreaker(SENASA)\n{Self message}
    note right of SENASAVal
      **RNF-UMA-04-017:**
      Circuit breaker se abre
      tras 5 fallos consecutivos
    end note
    
    SENASAVal -> SENASAVal : MSG-ALT-007: handleFallback(microchip)\n{Self message}
    note right of SENASAVal
      **RF-UMA-04-006:**
      Fallback graceful:
      Continuar con validación
      local + flag pending_verification
    end note
    
    SENASAVal --> IdMgrCoord : MSG-ALT-008: return Result<VerificacionResponse>\n{valido: true, verificado: false, pendiente: true}
end

deactivate SENASA

IdMgrCoord -> LinkMgr : MSG-ALT-009: linkIdentifier(equino, command)
activate LinkMgr
LinkMgr -> Identif : MSG-ALT-010: crear(command)
activate Identif
Identif -> Identif : MSG-ALT-011: estadoVerificacion = Pendiente\nflag = pending_senasa_verification
Identif --> LinkMgr : MSG-ALT-012: return Identificador\n{estado: Pendiente}
deactivate Identif
LinkMgr --> IdMgrCoord : MSG-ALT-013: return Result<Identificador>
deactivate LinkMgr

IdMgrCoord -> Alerta : MSG-ALT-014: crear(fechaProgramada: +24h)
activate Alerta
Alerta --> IdMgrCoord : MSG-ALT-015: return AlertaReVerificacion\n{re-verificación programada}
deactivate Alerta

note right of Alerta
  **RF-UMA-04-016:**
  Re-verificación automática
  programada en 24h
end note

IdMgrCoord -> API : MSG-ALT-016: return IdentificadorResponse\n{estadoVerificacion: Pendiente,\nadvertencia: "Verificación SENASA pendiente"}
note right of IdMgrCoord
  **RF-UMA-04-078, RF-079:**
  **UC04.17 (Fallback Graceful)**
  Vinculación exitosa con flag
  pending_verification
end note

@enduml
```

**Diferencias con Happy Path:**
- **MSG-ALT-005**: SENASA retorna timeout
- **MSG-ALT-006**: Circuit breaker se activa
- **MSG-ALT-007**: Fallback a validación local
- **MSG-ALT-011**: Identificador creado con estado `Pendiente` y flag `pending_senasa_verification`
- **MSG-ALT-014**: Re-verificación automática programada en 24h
- **Respuesta**: HTTP 201 con advertencia de verificación pendiente

---

### 6.2. Alternativa 2: Re-verificación On-Demand

```plantuml
@startuml UC04_Alt_ReVerificacionOnDemand
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 2 — Re-verificación On-Demand (疾風)

actor "Veterinario" as Vet
participant "API Endpoint" as API
participant "IdentifierManagementCoordinator" as IdMgrCoord
participant "ReVerifyingManager" as ReVerifyMgr
participant "Identificador" as Identif
participant "SENASA" as SENASA
participant "EventPublisher" as EventPub
participant "Kafka" as Kafka

Vet -> API : MSG-ALT-RV-001: POST /v1/equinos/{id}/identificadores/{id}/reverify
API -> IdMgrCoord : MSG-ALT-RV-002: solicitarReVerificacion(equinoId, identificadorId, tipo: Manual)
activate IdMgrCoord

IdMgrCoord -> ReVerifyMgr : MSG-ALT-RV-003: requestOnDemandReVerification(equinoId, identificadorId, actorDID)
activate ReVerifyMgr

ReVerifyMgr -> Identif : MSG-ALT-RV-004: findById(identificadorId)
activate Identif
Identif --> ReVerifyMgr : MSG-ALT-RV-005: return Identificador\n{estadoVerificacion: Verificado}
deactivate Identif

ReVerifyMgr -> Solicitud : MSG-ALT-RV-006: crear(identificadorId, tipo: Manual, actorDID)
activate Solicitud
Solicitud --> ReVerifyMgr : MSG-ALT-RV-007: return SolicitudReVerificacion
deactivate Solicitud

ReVerifyMgr -> SENASA : MSG-ALT-RV-008: POST /v1/microchips/reverificar\n{REST, timeout 2s}
activate SENASA

alt [Re-verificación exitosa]
    SENASA --> ReVerifyMgr : MSG-ALT-RV-009: return ReVerificacionResponse\n{valido: true}
    
    ReVerifyMgr -> Identif : MSG-ALT-RV-010: updateFechaVerificacion(NOW())
    activate Identif
    Identif --> ReVerifyMgr : MSG-ALT-RV-011: return Result<void>
    deactivate Identif
    
    ReVerifyMgr -> Identif : MSG-ALT-RV-012: updateFechaProximaReVerificacion(+12 meses)
    activate Identif
    Identif --> ReVerifyMgr : MSG-ALT-RV-013: return Result<void>
    deactivate Identif
    
    ReVerifyMgr -> Solicitud : MSG-ALT-RV-014: procesar(resultado: Exitoso)
    activate Solicitud
    Solicitud --> ReVerifyMgr : MSG-ALT-RV-015: return Result<void>
    deactivate Solicitud
else [Re-verificación falla]
    SENASA --> ReVerifyMgr : MSG-ALT-RV-016: return Error\n{microchip no válido}
    
    ReVerifyMgr -> Identif : MSG-ALT-RV-017: updateEstadoVerificacion(ReVerificacionFallida)
    activate Identif
    Identif --> ReVerifyMgr : MSG-ALT-RV-018: return Result<void>
    deactivate Identif
    
    ReVerifyMgr -> Solicitud : MSG-ALT-RV-019: procesar(resultado: Fallido)
    activate Solicitud
    Solicitud --> ReVerifyMgr : MSG-ALT-RV-020: return Result<void>
    deactivate Solicitud
end

deactivate SENASA

ReVerifyMgr -> EventPub : MSG-ALT-RV-021: publish(IdentificadorReVerificado)
activate EventPub
EventPub -> Kafka : MSG-ALT-RV-022: publish(topic: "uma.identificadores.reverificados")
activate Kafka
Kafka --> EventPub : MSG-ALT-RV-023: return ack
deactivate Kafka
EventPub --> ReVerifyMgr : MSG-ALT-RV-024: return Result<void>
deactivate EventPub

ReVerifyMgr --> IdMgrCoord : MSG-ALT-RV-025: return Result<SolicitudReVerificacion>
deactivate ReVerifyMgr

IdMgrCoord -> API : MSG-ALT-RV-026: return SolicitudReVerificacionResponse\n{estado: Procesada, resultado: Exitoso}
deactivate IdMgrCoord

API -> Vet : MSG-ALT-RV-027: HTTP 200 OK\n{Re-verificación completada}

note right of ReVerifyMgr
  **RF-UMA-04-017:**
  **UC04.15 (Re-verificación On-Demand)**
end note

@enduml
```

**Mensajes adicionales:**
- **MSG-ALT-RV-001 a MSG-ALT-RV-027**: Solicitud de re-verificación on-demand con validación y actualización de fechas

---

### 6.3. Alternativa 3: Actualización de Datos con Versionado

```plantuml
@startuml UC04_Alt_Actualizacion
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 3 — Actualización de Datos con Versionado (疾風)

actor "Propietario" as Prop
participant "API Endpoint" as API
participant "IdentifierManagementCoordinator" as IdMgrCoord
participant "UpdatingManager" as UpdateMgr
participant "JustificationValidator" as JustifVal
participant "Identificador" as Identif
participant "HistorialIdentificadores" as Historial
participant "VersionManager" as VersionMgr
participant "EventPublisher" as EventPub

Prop -> API : MSG-ALT-UPD-001: PATCH /v1/equinos/{id}/identificadores/{id}\n{body: ActualizarIdentificadorCommand}
API -> IdMgrCoord : MSG-ALT-UPD-002: actualizarIdentificador(equinoId, identificadorId, command)
activate IdMgrCoord

IdMgrCoord -> UpdateMgr : MSG-ALT-UPD-003: update(equino, identificadorId, command)
activate UpdateMgr

UpdateMgr -> Identif : MSG-ALT-UPD-004: findById(identificadorId)
activate Identif
Identif --> UpdateMgr : MSG-ALT-UPD-005: return Identificador
deactivate Identif

UpdateMgr -> UpdateMgr : MSG-ALT-UPD-006: validateCamposPermitidos(command)\n{Self message}
note right of UpdateMgr
  **RF-UMA-04-021:**
  Campos actualizables:
  - organismoCertificador
  - metadata
  - esPrincipal
end note

UpdateMgr -> JustifVal : MSG-ALT-UPD-007: validate(justificacion)
activate JustifVal
JustifVal -> JustifVal : MSG-ALT-UPD-008: validateLength(texto)\nvalidateContent(texto)\nvalidateActor(actorDID)\n{Self messages}
JustifVal --> UpdateMgr : MSG-ALT-UPD-009: return Result<void>\n{[justificación válida]}
deactivate JustifVal

UpdateMgr -> Identif : MSG-ALT-UPD-010: actualizar(command)
activate Identif
Identif -> Identif : MSG-ALT-UPD-011: preservar versión anterior\nactualizar datos\nincrementar version
Identif --> UpdateMgr : MSG-ALT-UPD-012: return Result<void>\n{[identificador actualizado]}
deactivate Identif

UpdateMgr -> Historial : MSG-ALT-UPD-013: crear(Actualizacion, datosAnteriores, datosNuevos, justificacion)
activate Historial
Historial --> UpdateMgr : MSG-ALT-UPD-014: return HistorialIdentificadores\n{append-only}
deactivate Historial

UpdateMgr -> VersionMgr : MSG-ALT-UPD-015: incrementVersion(identificador)
activate VersionMgr
VersionMgr -> Identif : MSG-ALT-UPD-016: version += 1
activate Identif
Identif --> VersionMgr : MSG-ALT-UPD-017: return Result<void>\n{[versión incrementada]}
deactivate Identif
VersionMgr --> UpdateMgr : MSG-ALT-UPD-018: return Result<void>
deactivate VersionMgr

UpdateMgr --> IdMgrCoord : MSG-ALT-UPD-019: return Result<void>\n{[actualización exitosa]}
deactivate UpdateMgr

IdMgrCoord -> EventPub : MSG-ALT-UPD-020: publish(IdentificadorActualizado)
activate EventPub
EventPub --> IdMgrCoord : MSG-ALT-UPD-021: return Result<void>
deactivate EventPub

IdMgrCoord -> API : MSG-ALT-UPD-022: return IdentificadorResponse\n{version: 2, datos actualizados}
deactivate IdMgrCoord

API -> Prop : MSG-ALT-UPD-023: HTTP 200 OK\n{Identificador actualizado}

note right of UpdateMgr
  **RF-UMA-04-020 a RF-024:**
  **UC04.6 (Actualización)**
  Con versionado y preservación
  de versión anterior en historial
end note

@enduml
```

**Mensajes adicionales:**
- **MSG-ALT-UPD-001 a MSG-ALT-UPD-023**: Actualización de datos con versionado, preservación de versión anterior en historial, y validación de justificación

---

### 6.4. Alternativa 4: Desvinculación Segura

```plantuml
@startuml UC04_Alt_Desvinculacion
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 4 - Desvinculacion Segura

actor "Coordinador" as Coord
participant "API Endpoint" as API
participant "IdentifierManagementCoordinator" as IdMgrCoord
participant "UnlinkingManager" as UnlinkMgr
participant "JustificationValidator" as JustifVal
participant "Identificador" as Identif
participant "Equino" as Equino
participant "HistorialIdentificadores" as Historial
participant "VersionManager" as VersionMgr
participant "EventPublisher" as EventPub
participant "StakeholderNotifier" as StakeholderNotif
participant "SENASA" as SENASA

Coord -> API : MSG-ALT-UNL-001: DELETE /v1/equinos/{id}/identificadores/{id}\n{body: {justificacion: "..."}}
API -> IdMgrCoord : MSG-ALT-UNL-002: desvincularIdentificador(equinoId, identificadorId, justificacion)
activate IdMgrCoord

IdMgrCoord -> UnlinkMgr : MSG-ALT-UNL-003: unlink(equino, identificadorId, justificacion)
activate UnlinkMgr

UnlinkMgr -> Equino : MSG-ALT-UNL-004: findById(equinoId)
activate Equino
Equino --> UnlinkMgr : MSG-ALT-UNL-005: return Equino\n{identificadores: [...]}
deactivate Equino

UnlinkMgr -> UnlinkMgr : MSG-ALT-UNL-006: validateSafeUnlink(equino, identificador)\n{Self message}
note right of UnlinkMgr
  **RF-UMA-04-026:**
  Validar que NO es el
  unico identificador verificado
end note

alt [Es el unico ID verificado]
    UnlinkMgr --> IdMgrCoord : MSG-ALT-UNL-007: return Result.fail(UnsafeUnlinkError)
    deactivate UnlinkMgr
    IdMgrCoord --> API : MSG-ALT-UNL-008: return HTTP 422 UNSAFE_UNLINK
    deactivate IdMgrCoord
    API --> Coord : MSG-ALT-UNL-009: showError("No se puede desvincular el unico identificador verificado")
else [No es el unico ID verificado]

    UnlinkMgr -> JustifVal : MSG-ALT-UNL-010: validate(justificacion)
    activate JustifVal
    JustifVal -> JustifVal : MSG-ALT-UNL-011: validateLength(texto)\n{texto.length >= 50}
    JustifVal --> UnlinkMgr : MSG-ALT-UNL-012: return Result<void>\n{[justificacion valida]}
    deactivate JustifVal

    UnlinkMgr -> Identif : MSG-ALT-UNL-013: desvincular(justificacion)
    activate Identif
    Identif -> Identif : MSG-ALT-UNL-014: deletedAt = NOW()\nactivo = false\nestadoVerificacion = Desvinculado
    Identif --> UnlinkMgr : MSG-ALT-UNL-015: return Result<void>\n{[soft delete]}
    deactivate Identif

    UnlinkMgr -> Historial : MSG-ALT-UNL-016: crear(Desvinculacion, datosAnteriores, datosNuevos, justificacion)
    activate Historial
    note right of Historial
      **RF-UMA-04-029:**
      Append-only table
      Preserva justificacion
    end note
    Historial --> UnlinkMgr : MSG-ALT-UNL-017: return HistorialIdentificadores
    deactivate Historial

    UnlinkMgr -> VersionMgr : MSG-ALT-UNL-018: incrementVersion(equino)
    activate VersionMgr
    VersionMgr -> Equino : MSG-ALT-UNL-019: version += 1
    activate Equino
    Equino --> VersionMgr : MSG-ALT-UNL-020: return Result<void>
    deactivate Equino
    VersionMgr --> UnlinkMgr : MSG-ALT-UNL-021: return Result<void>
    deactivate VersionMgr

    UnlinkMgr --> IdMgrCoord : MSG-ALT-UNL-022: return Result<void>\n{[desvinculacion exitosa]}
    deactivate UnlinkMgr

    IdMgrCoord -> EventPub : MSG-ALT-UNL-023: publish(IdentificadorDesvinculado)
    activate EventPub
    EventPub --> IdMgrCoord : MSG-ALT-UNL-024: return Result<void>
    deactivate EventPub

    IdMgrCoord -> StakeholderNotif : MSG-ALT-UNL-025: notifyStakeholders(identificador)
    activate StakeholderNotif
    StakeholderNotif -> SENASA : MSG-ALT-UNL-026: notifyDesvinculacion(identificador)\n{REST}
    activate SENASA
    SENASA --> StakeholderNotif : MSG-ALT-UNL-027: return confirmation
    deactivate SENASA
    StakeholderNotif --> IdMgrCoord : MSG-ALT-UNL-028: return Result<void>
    deactivate StakeholderNotif

    IdMgrCoord --> API : MSG-ALT-UNL-029: return IdentificadorResponse\n{estadoVerificacion: Desvinculado,\ndeletedAt: NOW()}
    deactivate IdMgrCoord

    API --> Coord : MSG-ALT-UNL-030: HTTP 200 OK\n{Identificador desvinculado}

end

note right of UnlinkMgr
  **RF-UMA-04-025 a RF-030:**
  **UC04.7 (Desvinculacion Segura)**
  Con validaciones estrictas,
  justificacion obligatoria,
  soft delete y audit trail
end note

@enduml

```

**Mensajes adicionales:**
- **MSG-ALT-UNL-001 a MSG-ALT-UNL-030**: Desvinculación segura con validación de único ID verificado, justificación obligatoria, soft delete, preservación en historial, y notificación a SENASA

---

### 6.5. Alternativa 5: Re-verificación Periódica Automática

```plantuml
@startuml UC04_Alt_ReVerificacionPeriodica
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 5 — Re-verificación Periódica Automática (疾風)

participant "Job Scheduler" as Scheduler
participant "ReVerifyingManager" as ReVerifyMgr
participant "Identificador" as Identif
participant "SENASA" as SENASA
participant "AlertaReVerificacion" as Alerta
participant "EventPublisher" as EventPub
participant "NOTIFY" as NOTIFY

Scheduler -> ReVerifyMgr : MSG-ALT-RVP-001: triggerReVerificacion()\n{Cada 12 meses}
activate ReVerifyMgr

ReVerifyMgr -> Identif : MSG-ALT-RVP-002: findAllConReVerificacionVencida()
activate Identif
Identif --> ReVerifyMgr : MSG-ALT-RVP-003: return Identificador[]\n{50 identificadores}
deactivate Identif

loop Para cada identificador (1..50)
    ReVerifyMgr -> SENASA : MSG-ALT-RVP-004: POST /v1/microchips/reverificar\n{REST, timeout 2s}
    activate SENASA
    
    alt [Re-verificación exitosa]
        SENASA --> ReVerifyMgr : MSG-ALT-RVP-005: return ReVerificacionResponse\n{valido: true}
        
        ReVerifyMgr -> Identif : MSG-ALT-RVP-006: updateFechaVerificacion(NOW())
        activate Identif
        Identif --> ReVerifyMgr : MSG-ALT-RVP-007: return Result<void>
        deactivate Identif
        
        ReVerifyMgr -> Identif : MSG-ALT-RVP-008: updateFechaProximaReVerificacion(+12 meses)
        activate Identif
        Identif --> ReVerifyMgr : MSG-ALT-RVP-009: return Result<void>
        deactivate Identif
        
        ReVerifyMgr -> EventPub : MSG-ALT-RVP-010: publish(IdentificadorReVerificado)
        activate EventPub
        EventPub --> ReVerifyMgr : MSG-ALT-RVP-011: return Result<void>
        deactivate EventPub
    else [Re-verificación falla]
        SENASA --> ReVerifyMgr : MSG-ALT-RVP-012: return Error\n{microchip no válido}
        
        ReVerifyMgr -> Identif : MSG-ALT-RVP-013: updateEstadoVerificacion(ReVerificacionFallida)
        activate Identif
        Identif --> ReVerifyMgr : MSG-ALT-RVP-014: return Result<void>
        deactivate Identif
        
        ReVerifyMgr -> Alerta : MSG-ALT-RVP-015: crear(fechaProgramada: +24h)
        activate Alerta
        Alerta --> ReVerifyMgr : MSG-ALT-RVP-016: return AlertaReVerificacion\n{reintento programado}
        deactivate Alerta
        
        ReVerifyMgr -> NOTIFY : MSG-ALT-RVP-017: notifyCoordinator(identificador)\n{alerta de fallo}
        activate NOTIFY
        NOTIFY --> ReVerifyMgr : MSG-ALT-RVP-018: return ack
        deactivate NOTIFY
    else [SENASA no disponible]
        SENASA --> ReVerifyMgr : MSG-ALT-RVP-019: return Error\n{timeout}
        
        ReVerifyMgr -> Identif : MSG-ALT-RVP-020: updateEstadoVerificacion(PendienteReVerificacion)
        activate Identif
        Identif --> ReVerifyMgr : MSG-ALT-RVP-021: return Result<void>
        deactivate Identif
        
        ReVerifyMgr -> Alerta : MSG-ALT-RVP-022: crear(fechaProgramada: +24h)
        activate Alerta
        Alerta --> ReVerifyMgr : MSG-ALT-RVP-023: return AlertaReVerificacion
        deactivate Alerta
    end
    
    deactivate SENASA
end

ReVerifyMgr -> Scheduler : MSG-ALT-RVP-024: programarProximaEjecucion(+12 meses)
activate Scheduler
Scheduler --> ReVerifyMgr : MSG-ALT-RVP-025: return confirmation
deactivate Scheduler

ReVerifyMgr -> ReVerifyMgr : MSG-ALT-RVP-026: logSummary()\n{50 procesados, 45 exitosos, 3 fallidos, 2 pendientes}
deactivate ReVerifyMgr

note right of ReVerifyMgr
  **RF-UMA-04-016:**
  **UC04.5 (Re-verificación Periódica)**
  Job automático cada 12 meses
end note

@enduml
```

**Mensajes adicionales:**
- **MSG-ALT-RVP-001 a MSG-ALT-RVP-026**: Re-verificación periódica automática con job scheduler, procesamiento en batch de 50 identificadores, y manejo de fallos

---

### 6.6. Alternativa 6: Consulta de Historial con Filtros

```plantuml
@startuml UC04_Alt_ConsultaHistorial
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 6 — Consulta de Historial con Filtros (疾風)

actor "Coordinador" as Coord
participant "API Endpoint" as API
participant "IdentifierManagementCoordinator" as IdMgrCoord
participant "HistoryManager" as HistMgr
participant "HistorialIdentificadores" as Historial

Coord -> API : MSG-ALT-HIST-001: GET /v1/equinos/{id}/identificadores/historial\n?tipoCambio=Vinculacion&fechaDesde=2026-01-01&fechaHasta=2026-12-31
API -> IdMgrCoord : MSG-ALT-HIST-002: consultarHistorial(equinoId, filtros)
activate IdMgrCoord

IdMgrCoord -> HistMgr : MSG-ALT-HIST-003: queryHistory(equinoId, filtros)
activate HistMgr

HistMgr -> Historial : MSG-ALT-HIST-004: findByEquinoIdAndFilters(equinoId, filtros)
activate Historial
note right of Historial
  **RF-UMA-04-033:**
  Filtrado por tipo de cambio,
  fecha y actor
end note
Historial --> HistMgr : MSG-ALT-HIST-005: return HistorialIdentificadores[]\n{15 entradas}
deactivate Historial

alt [Formato = JSON]
    HistMgr -> HistMgr : MSG-ALT-HIST-006: formatAsJSON(historial)\n{Self message}
    HistMgr --> IdMgrCoord : MSG-ALT-HIST-007: return HistorialResponse\n{formato: JSON, entradas: 15}
else [Formato = PDF]
    HistMgr -> HistMgr : MSG-ALT-HIST-008: formatAsPDF(historial)\n{Self message}
    HistMgr --> IdMgrCoord : MSG-ALT-HIST-009: return HistorialResponse\n{formato: PDF, url: "s3://..."}
end

deactivate HistMgr

IdMgrCoord -> API : MSG-ALT-HIST-010: return HistorialResponse
deactivate IdMgrCoord

API -> Coord : MSG-ALT-HIST-011: HTTP 200 OK\n{historial de cambios}

note right of HistMgr
  **RF-UMA-04-031 a RF-034:**
  **UC04.8 (Consultar Historial)**
  Con filtros y exportación
end note

@enduml
```

**Mensajes adicionales:**
- **MSG-ALT-HIST-001 a MSG-ALT-HIST-011**: Consulta de historial con filtros por tipo de cambio, fecha y actor, con exportación en JSON o PDF

---

## 7. Diagramas de Secuencia de Flujos de Excepción

### 7.1. Excepción 1: Actor no Autenticado

```plantuml
@startuml UC04_Exc_NoAuth
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 1 — Actor no Autenticado (疾風)

actor "Coordinador" as Coord
participant "API Endpoint" as API
participant "IdentifierManagementCoordinator" as IdMgrCoord
participant "AuthenticationValidator" as AuthVal
participant "KIZUSHI" as KIZUSHI

Coord -> API : MSG-EXC-001: POST /v1/equinos/{id}/identificadores\n{sin token}
API -> IdMgrCoord : MSG-EXC-002: vincularIdentificador(equinoId, command)
activate IdMgrCoord

IdMgrCoord -> AuthVal : MSG-EXC-003: validateToken(token)\n{token: null}
activate AuthVal
AuthVal -> AuthVal : MSG-EXC-004: validarPresenciaToken()\n{return: false}
AuthVal --> IdMgrCoord : MSG-EXC-005: return Result.fail()\n{[token ausente]}
deactivate AuthVal

IdMgrCoord -> API : MSG-EXC-006: return Error\n{HTTP 401 AUTHENTICATION_REQUIRED}
deactivate IdMgrCoord

API -> Coord : MSG-EXC-007: HTTP 401 + error details

IdMgrCoord -> KIZUSHI : MSG-EXC-008: logIntentoFallido(\ntype: "AuthenticationFailed",\nactor: null,\nip: "192.168.1.1")\n{Async}
activate KIZUSHI
KIZUSHI --> IdMgrCoord : MSG-EXC-009: return confirmation
deactivate KIZUSHI

note right of AuthVal
  **RF-UMA-04-067:**
  **RNF-UMA-04-029**
  Log en KIZUSHI
end note

@enduml
```

---

### 7.2. Excepción 2: Actor sin Permisos Adecuados

```plantuml
@startuml UC04_Exc_SinPermisos
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 2 — Sin Permisos Adecuados (疾風)

actor "Usuario" as User
participant "API Endpoint" as API
participant "IdentifierManagementCoordinator" as IdMgrCoord
participant "AuthorizationValidator" as AuthzVal
participant "SHUGO IAM" as SHUGO
participant "KIZUSHI" as KIZUSHI

User -> API : MSG-EXC-PERM-001: POST /v1/equinos/{id}/identificadores
API -> IdMgrCoord : MSG-EXC-PERM-002: vincularIdentificador(equinoId, command)
activate IdMgrCoord

IdMgrCoord -> AuthzVal : MSG-EXC-PERM-003: checkPermission(claims, "uma:identificador:manage")
activate AuthzVal
AuthzVal -> SHUGO : MSG-EXC-PERM-004: evaluatePolicies(claims)
activate SHUGO
SHUGO --> AuthzVal : MSG-EXC-PERM-005: return Decision\n{deny}
deactivate SHUGO
AuthzVal --> IdMgrCoord : MSG-EXC-PERM-006: return Result.fail()\n{[permisos insuficientes]}
deactivate AuthzVal

IdMgrCoord -> API : MSG-EXC-PERM-007: return Error\n{HTTP 403 INSUFFICIENT_PERMISSIONS}
deactivate IdMgrCoord

API -> User : MSG-EXC-PERM-008: HTTP 403 + error details

IdMgrCoord -> KIZUSHI : MSG-EXC-PERM-009: logIntentoFallido(\ntype: "AuthorizationViolation",\nactor: actorDID)
activate KIZUSHI
KIZUSHI --> IdMgrCoord : MSG-EXC-PERM-010: return confirmation
deactivate KIZUSHI

note right of AuthzVal
  **RF-UMA-04-068:**
  **RNF-UMA-04-030**
  Log en KIZUSHI
end note

@enduml
```

---

### 7.3. Excepción 3: Equino No Existe o No Está en Estado Activo

```plantuml
@startuml UC04_Exc_EquinoNoExiste
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 3 — Equino No Existe o No Activo (疾風)

participant "IdentifierManagementCoordinator" as IdMgrCoord
participant "EquinoValidator" as EquinoVal
participant "Equino" as Equino

IdMgrCoord -> EquinoVal : MSG-EXC-EQ-001: validateEquino(equinoId)
activate EquinoVal
EquinoVal -> Equino : MSG-EXC-EQ-002: findById(equinoId)\n{DB Query}
activate Equino

alt [Equino no existe]
    Equino --> EquinoVal : MSG-EXC-EQ-003: return null
    EquinoVal --> IdMgrCoord : MSG-EXC-EQ-004: return Result.fail()\n{[equino no existe]}
    IdMgrCoord -> API : MSG-EXC-EQ-005: return HTTP 404 EQUINO_NOT_FOUND
else [Equino existe pero estado != Activo]
    Equino --> EquinoVal : MSG-EXC-EQ-006: return Equino\n{estadoVital: NN}
    EquinoVal -> Equino : MSG-EXC-EQ-007: validateEstadoVital(Activo)
    activate Equino
    Equino --> EquinoVal : MSG-EXC-EQ-008: return Result.fail()\n{[estado no es Activo]}
    deactivate Equino
    EquinoVal --> IdMgrCoord : MSG-EXC-EQ-009: return Result.fail()\n{[estado inválido]}
    IdMgrCoord -> API : MSG-EXC-EQ-010: return HTTP 409 INVALID_STATE
end

deactivate Equino
deactivate EquinoVal

note right of EquinoVal
  **RF-UMA-04-064:**
  **Excepción 3**
end note

@enduml
```

---

### 7.4. Excepción 4: Legal Hold Activo

```plantuml
@startuml UC04_Exc_LegalHoldActivo
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 4 — Legal Hold Activo (疾風)

participant "IdentifierManagementCoordinator" as IdMgrCoord
participant "LegalHoldValidator" as LegalHoldVal
participant "HITO" as HITO

IdMgrCoord -> LegalHoldVal : MSG-EXC-LH-001: validateLegalHold(equino)
activate LegalHoldVal

LegalHoldVal -> HITO : MSG-EXC-LH-002: validateLegalHold(equinoId)\n{REST}
activate HITO
HITO --> LegalHoldVal : MSG-EXC-LH-003: return LegalHoldStatus\n{activo: true}
deactivate HITO

LegalHoldVal --> IdMgrCoord : MSG-EXC-LH-004: return Result.fail()\n{[legal hold activo]}

IdMgrCoord -> API : MSG-EXC-LH-005: return HTTP 403 LEGAL_HOLD_ACTIVE

deactivate LegalHoldVal

note right of LegalHoldVal
  **RF-UMA-04-068:**
  **RNF-UMA-04-034**
  **REG: Ley 14.346 Art. 5**
end note

@enduml
```

---

### 7.5. Excepción 5: Formato de Identificador Inválido

```plantuml
@startuml UC04_Exc_FormatoInvalido
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 5 — Formato de Identificador Inválido (疾風)

participant "IdentifierManagementCoordinator" as IdMgrCoord
participant "FormatValidator" as FormatVal
participant "MicrochipValidator" as MicrochipVal

IdMgrCoord -> FormatVal : MSG-EXC-FMT-001: validateFormat(tipo, valor)
activate FormatVal

alt [tipo == Microchip]
    FormatVal -> MicrochipVal : MSG-EXC-FMT-002: validate(microchip)
    activate MicrochipVal
    
    MicrochipVal -> MicrochipVal : MSG-EXC-FMT-003: validateFormat(ISO 11784/11785)\n{15 dígitos numéricos}
    
    alt [Formato válido pero checksum inválido]
        MicrochipVal -> MicrochipVal : MSG-EXC-FMT-004: validateChecksumLuhn()\n{return: false}
        MicrochipVal --> FormatVal : MSG-EXC-FMT-005: return Result.fail()\n{[checksum Luhn inválido]}
    else [Formato inválido]
        MicrochipVal --> FormatVal : MSG-EXC-FMT-006: return Result.fail()\n{[formato inválido]}
    end
    
    deactivate MicrochipVal
else [tipo == UELN]
    FormatVal -> UELNVal : MSG-EXC-FMT-007: validate(ueln)
    activate UELNVal
    UELNVal --> FormatVal : MSG-EXC-FMT-008: return Result.fail()\n{[UELN inválido]}
    deactivate UELNVal
end

FormatVal --> IdMgrCoord : MSG-EXC-FMT-009: return Result.fail()\n{[formato inválido]}
deactivate FormatVal

IdMgrCoord -> API : MSG-EXC-FMT-010: return HTTP 400 VALIDATION_ERROR\n{message: "El microchip debe tener 15 dígitos\ny pasar checksum Luhn"}

note right of MicrochipVal
  **RF-UMA-04-063:**
  **Excepción 5**
  **REG: ISO 11784/11785**
end note

@enduml
```

---

### 7.6. Excepción 6: Identificador Duplicado

```plantuml
@startuml UC04_Exc_Duplicado
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 6 — Identificador Duplicado (疾風)

participant "IdentifierManagementCoordinator" as IdMgrCoord
participant "UniquenessChecker" as UniqCheck
participant "Identificador" as Identif
participant "KIZUSHI" as KIZUSHI

IdMgrCoord -> UniqCheck : MSG-EXC-DUP-001: checkUniqueness(tipo, valor)
activate UniqCheck

UniqCheck -> Identif : MSG-EXC-DUP-002: findByTipoYValor(tipo, valor)\n{DB Query}
activate Identif
Identif --> UniqCheck : MSG-EXC-DUP-003: return Identificador\n{[duplicado encontrado]}
deactivate Identif

UniqCheck --> IdMgrCoord : MSG-EXC-DUP-004: return Result.fail()\n{[duplicado detectado]}
deactivate UniqCheck

IdMgrCoord -> API : MSG-EXC-DUP-005: return HTTP 409 DUPLICATE_RESOURCE\n{existing_equino_id: "uuid-existente"}

IdMgrCoord -> KIZUSHI : MSG-EXC-DUP-006: logIntentoDuplicado(\ntype: "DuplicateIdentifierAttempt",\ntipo: "Microchip",\nvalor: "032123456789012")
activate KIZUSHI
KIZUSHI --> IdMgrCoord : MSG-EXC-DUP-007: return confirmation
deactivate KIZUSHI

note right of UniqCheck
  **RF-UMA-04-065:**
  **RNF-UMA-04-040**
  Log en KIZUSHI
end note

@enduml
```

---

### 7.7. Excepción 7: Duplicado Fuzzy Detectado (UMA-05)

```plantuml
@startuml UC04_Exc_DuplicadoFuzzy
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 7 — Duplicado Fuzzy Detectado (疾風)

participant "IdentifierManagementCoordinator" as IdMgrCoord
participant "DuplicateDetector" as DupDetect
participant "UMA-05" as UMA05
participant "Identificador" as Identif

IdMgrCoord -> DupDetect : MSG-EXC-DF-001: detectDuplicates(tipo, valor)
activate DupDetect

DupDetect -> UMA05 : MSG-EXC-DF-002: queryUMA05(tipo, valor)\n{Event call}
activate UMA05
UMA05 --> DupDetect : MSG-EXC-DF-003: return DeteccionDuplicadosResponse\n{score: 0.87, duplicadoProbable: true,\nequinoIdExistente: "uuid-existente"}
deactivate UMA05

alt [Score > 0.95 (duplicado exacto)]
    DupDetect --> IdMgrCoord : MSG-EXC-DF-004: return Result.fail()\n{[duplicado exacto]}
    IdMgrCoord -> API : MSG-EXC-DF-005: return HTTP 409 DUPLICATE_RESOURCE
else [Score 0.80-0.95 (duplicado probable)]
    DupDetect -> Identif : MSG-EXC-DF-006: flagForReview(identificador, score: 0.87)
    activate Identif
    Identif --> DupDetect : MSG-EXC-DF-007: return Result<void>\n{[flag activado]}
    deactivate Identif
    
    DupDetect --> IdMgrCoord : MSG-EXC-DF-008: return Result<DeteccionDuplicadosResponse>\n{duplicadoProbable: true,\nrequiereRevisionManual: true}
    
    IdMgrCoord -> API : MSG-EXC-DF-009: return HTTP 201 Created\n{advertencia: "Duplicado probable detectado,\nrequiere revisión manual"}
else [Score < 0.80 (no duplicado)]
    DupDetect --> IdMgrCoord : MSG-EXC-DF-010: return Result<DeteccionDuplicadosResponse>\n{duplicadoProbable: false}
    IdMgrCoord -> LinkMgr : MSG-EXC-DF-011: continuar con vinculación
end

deactivate DupDetect

note right of DupDetect
  **RF-UMA-04-071 a RF-073:**
  **UC04.12 (Integrar con UMA-05)**
  **BR-UMA-053 a BR-055**
  Score > 0.95: bloqueo
  Score 0.80-0.95: flag para revisión
  Score < 0.80: continuar
end note

@enduml
```

---

### 7.8. Excepción 8: SENASA API no Responde

```plantuml
@startuml UC04_Exc_SENASANoResponde
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 8 — SENASA API no Responde (疾風)

participant "IdentifierManagementCoordinator" as IdMgrCoord
participant "SENASAValidator" as SENASAVal
participant "SENASA" as SENASA
participant "KIZUSHI" as KIZUSHI

IdMgrCoord -> SENASAVal : MSG-EXC-SEN-001: validateMicrochip(microchip)
activate SENASAVal

SENASAVal -> SENASA : MSG-EXC-SEN-002: POST /v1/microchips/verificar\n{REST, timeout 2s}
activate SENASA

loop Reintentar hasta 3 veces [1..3]
    SENASA --> SENASAVal : MSG-EXC-SEN-003: return Error\n{timeout OR 503}
    SENASAVal -> SENASAVal : MSG-EXC-SEN-004: retryWithBackoff()\n{Self message, backoff: 1s, 2s, 4s}
end

SENASAVal -> SENASAVal : MSG-EXC-SEN-005: activateCircuitBreaker(SENASA)\n{Self message}
note right of SENASAVal
  **RNF-UMA-04-017:**
  Circuit breaker se abre
  tras 5 fallos consecutivos
end note

SENASAVal -> SENASAVal : MSG-EXC-SEN-006: handleFallback(microchip)\n{Self message}
note right of SENASAVal
  **RF-UMA-04-006:**
  Fallback graceful:
  Continuar con validación local
  + flag pending_verification
end note

SENASAVal --> IdMgrCoord : MSG-EXC-SEN-007: return Result<VerificacionResponse>\n{valido: true, verificado: false,\npendiente: true, motivo: "SENASA no disponible"}

deactivate SENASAVal

IdMgrCoord -> KIZUSHI : MSG-EXC-SEN-008: logFalloIntegracion(\ntype: "SENASAAPIFailure",\ntipo: "Microchip",\nvalor: "032123456789012")
activate KIZUSHI
KIZUSHI --> IdMgrCoord : MSG-EXC-SEN-009: return confirmation
deactivate KIZUSHI

note right of SENASAVal
  **RF-UMA-04-078:**
  **Excepción 7**
  **REG: SENASA Res. 211/2019**
end note

@enduml
```

---

### 7.9. Excepción 9: Desvinculación Insegura

```plantuml
@startuml UC04_Exc_DesvinculacionInsegura
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 9 — Desvinculación Insegura (疾風)

actor "Coordinador" as Coord
participant "API Endpoint" as API
participant "IdentifierManagementCoordinator" as IdMgrCoord
participant "UnlinkingManager" as UnlinkMgr
participant "Equino" as Equino
participant "Identificador" as Identif

Coord -> API : MSG-EXC-UNL-001: DELETE /v1/equinos/{id}/identificadores/{id}
API -> IdMgrCoord : MSG-EXC-UNL-002: desvincularIdentificador(equinoId, identificadorId, justificacion)
activate IdMgrCoord

IdMgrCoord -> UnlinkMgr : MSG-EXC-UNL-003: unlink(equino, identificadorId, justificacion)
activate UnlinkMgr

UnlinkMgr -> Equino : MSG-EXC-UNL-004: findById(equinoId)
activate Equino
Equino --> UnlinkMgr : MSG-EXC-UNL-005: return Equino\n{identificadores: [id1, id2]}
deactivate Equino

UnlinkMgr -> Identif : MSG-EXC-UNL-006: findById(identificadorId)
activate Identif
Identif --> UnlinkMgr : MSG-EXC-UNL-007: return Identificador\n{estadoVerificacion: Verificado}
deactivate Identif

UnlinkMgr -> UnlinkMgr : MSG-EXC-UNL-008: validateSafeUnlink(equino, identificador)\n{Self message}
note right of UnlinkMgr
  **RF-UMA-04-026:**
  Validar que NO es el único
  identificador verificado
end note

alt [Es el único ID verificado]
    UnlinkMgr --> IdMgrCoord : MSG-EXC-UNL-009: return Result.fail()\n{[unsafe unlink]}
    IdMgrCoord -> API : MSG-EXC-UNL-010: return HTTP 422 UNSAFE_UNLINK\n{message: "No se puede desvincular el único\nidentificador verificado"}
    API -> Coord : MSG-EXC-UNL-011: HTTP 422 + error details
else [No es el único ID verificado]
    UnlinkMgr --> IdMgrCoord : MSG-EXC-UNL-012: return Result<void>\n{[desvinculación segura]}
    IdMgrCoord -> API : MSG-EXC-UNL-013: return HTTP 200 OK
end

deactivate UnlinkMgr
deactivate IdMgrCoord

note right of UnlinkMgr
  **RF-UMA-04-066:**
  **RNF-UMA-04-040**
  **BR-UMA-038**
end note

@enduml
```

---

### 7.10. Excepción 10: Justificación de Desvinculación Insuficiente

```plantuml
@startuml UC04_Exc_JustificacionInsuficiente
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 10 — Justificación Insuficiente (疾風)

actor "Coordinador" as Coord
participant "API Endpoint" as API
participant "IdentifierManagementCoordinator" as IdMgrCoord
participant "UnlinkingManager" as UnlinkMgr
participant "JustificationValidator" as JustifVal

Coord -> API : MSG-EXC-JUS-001: DELETE /v1/equinos/{id}/identificadores/{id}\n{body: {justificacion: "Corto"}}
API -> IdMgrCoord : MSG-EXC-JUS-002: desvincularIdentificador(equinoId, identificadorId, justificacion)
activate IdMgrCoord

IdMgrCoord -> UnlinkMgr : MSG-EXC-JUS-003: unlink(equino, identificadorId, justificacion)
activate UnlinkMgr

UnlinkMgr -> JustifVal : MSG-EXC-JUS-004: validate(justificacion)
activate JustifVal

JustifVal -> JustifVal : MSG-EXC-JUS-005: validateLength(texto)\n{texto.length < 50}
JustifVal --> UnlinkMgr : MSG-EXC-JUS-006: return Result.fail()\n{[justificación insuficiente]}

deactivate JustifVal

UnlinkMgr --> IdMgrCoord : MSG-EXC-JUS-007: return Result.fail()\n{[justificación insuficiente]}
deactivate UnlinkMgr

IdMgrCoord -> API : MSG-EXC-JUS-008: return HTTP 400 JUSTIFICACION_INSUFICIENTE\n{message: "La justificación debe tener\nal menos 50 caracteres"}
deactivate IdMgrCoord

API -> Coord : MSG-EXC-JUS-009: HTTP 400 + error details

note right of JustifVal
  **RF-UMA-04-063:**
  **RNF-UMA-04-041**
  **BR-UMA-039**
end note

@enduml
```

---

### 7.11. Excepción 11: KIZUSHI no Disponible

```plantuml
@startuml UC04_Exc_KIZUSHINoDisp
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 11 — KIZUSHI no Disponible (疾風)

participant "IdentifierManagementCoordinator" as IdMgrCoord
participant "SealingManager" as SealMgr
participant "KIZUSHI" as KIZUSHI
participant "Local Buffer" as Buffer
participant "Dead Letter Queue" as DLQ

IdMgrCoord -> SealMgr : MSG-EXC-KIZ-001: sealEvents(events)
activate SealMgr

SealMgr -> KIZUSHI : MSG-EXC-KIZ-002: sealWithPQC(events)\n{timeout 1s}
activate KIZUSHI

alt [KIZUSHI disponible]
    KIZUSHI --> SealMgr : MSG-EXC-KIZ-003: return ltv_archive_refs
    SealMgr --> IdMgrCoord : MSG-EXC-KIZ-004: return Result<LTVArchive[]>\n{[sellado OK]}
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
        SealMgr --> IdMgrCoord : MSG-EXC-KIZ-011: return Result<LTVArchive[]>\n{[eventos en DLQ]}
        IdMgrCoord -> API : MSG-EXC-KIZ-012: return HTTP 202 EVENT_PENDING
    else [retry exitoso]
        KIZUSHI --> SealMgr : MSG-EXC-KIZ-013: return ltv_archive_refs
        SealMgr --> IdMgrCoord : MSG-EXC-KIZ-014: return Result<LTVArchive[]>\n{[sellado OK]}
        IdMgrCoord -> API : MSG-EXC-KIZ-015: return HTTP 201 Created
    end
end

deactivate KIZUSHI
deactivate SealMgr

note right of Buffer
  **RF-UMA-04-043, RF-044:**
  **Excepción 10**
  Buffer + retry + DLQ
end note

@enduml
```

---

### 7.12. Excepción 12: SHUGO IAM no Disponible

```plantuml
@startuml UC04_Exc_SHUGONoDisp
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 12 — SHUGO IAM no Disponible (疾風)

participant "IdentifierManagementCoordinator" as IdMgrCoord
participant "AuthenticationValidator" as AuthVal
participant "SHUGO IAM" as SHUGO

IdMgrCoord -> AuthVal : MSG-EXC-SHUGO-001: validateToken(token)

AuthVal -> SHUGO : MSG-EXC-SHUGO-002: introspectToken(token)\n{timeout 500ms}
activate SHUGO

alt [SHUGO disponible]
    SHUGO --> AuthVal : MSG-EXC-SHUGO-003: return Claims
    AuthVal --> IdMgrCoord : MSG-EXC-SHUGO-004: return Result<Claims>
else [SHUGO no disponible]
    SHUGO --> AuthVal : MSG-EXC-SHUGO-005: return Error\n{timeout OR 503}
    AuthVal --> IdMgrCoord : MSG-EXC-SHUGO-006: return Result.fail()\n{[SHUGO unavailable]}
    IdMgrCoord -> API : MSG-EXC-SHUGO-007: return HTTP 503 SERVICE_UNAVAILABLE
    API -> API : MSG-EXC-SHUGO-008: addHeader("Retry-After: 60")
end

deactivate SHUGO

note right of SHUGO
  **RF-UMA-04-081:**
  **RNF-UMA-04-013**
end note

@enduml
```

---

### 7.13. Excepción 13: Base de Datos Falla

```plantuml
@startuml UC04_Exc_BDFalla
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 13 — Base de Datos Falla (疾風)

participant "IdentifierManagementCoordinator" as IdMgrCoord
participant "PersistenceManager" as PersistMgr
participant "PostgreSQL" as DB
participant "KIZUSHI" as KIZUSHI

IdMgrCoord -> PersistMgr : MSG-EXC-BD-001: persistData(equino, identificador)

PersistMgr -> DB : MSG-EXC-BD-002: BEGIN TRANSACTION
DB --> PersistMgr : MSG-EXC-BD-003: return transactionId

PersistMgr -> DB : MSG-EXC-BD-004: INSERT identificadores\nINSERT historial_identificadores\nUPDATE equinos SET version = version + 1
DB --> PersistMgr : MSG-EXC-BD-005: return Error\n{connection timeout}

PersistMgr -> DB : MSG-EXC-BD-006: ROLLBACK TRANSACTION
DB --> PersistMgr : MSG-EXC-BD-007: return confirmation

PersistMgr --> IdMgrCoord : MSG-EXC-BD-008: return Result.fail()\n{[database error]}

IdMgrCoord -> API : MSG-EXC-BD-009: return HTTP 500 INTERNAL_ERROR

IdMgrCoord -> KIZUSHI : MSG-EXC-BD-010: logFalloBD(\ntype: "DatabaseError",\nerror: "connection timeout")
activate KIZUSHI
KIZUSHI --> IdMgrCoord : MSG-EXC-BD-011: return confirmation
deactivate KIZUSHI

note right of PersistMgr
  **RF-UMA-04-082:**
  **RNF-UMA-04-014**
  ACID guarantee
  Sin side effects
end note

@enduml
```

---

### 7.14. Excepción 14: Conflicto Concurrente (Race Condition)

```plantuml
@startuml UC04_Exc_RaceCondition
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 14 — Conflicto Concurrente (疾風)

actor "Coordinador A" as CoordA
actor "Coordinador B" as CoordB
participant "API Endpoint A" as API_A
participant "API Endpoint B" as API_B
participant "IdentifierManagementCoordinator A" as IdMgrCoordA
participant "IdentifierManagementCoordinator B" as IdMgrCoordB
participant "VersionManager" as VersionMgr
participant "PostgreSQL" as DB

par Requests Simultáneos
    CoordA -> API_A : MSG-EXC-RC-001: POST /v1/equinos/{id}/identificadores
    API_A -> IdMgrCoordA : MSG-EXC-RC-002: vincularIdentificador(equinoId, command)
    
    CoordB -> API_B : MSG-EXC-RC-003: POST /v1/equinos/{id}/identificadores
    API_B -> IdMgrCoordB : MSG-EXC-RC-004: vincularIdentificador(equinoId, command)
end

IdMgrCoordA -> VersionMgr : MSG-EXC-RC-005: checkVersion(equino, dbVersion: 1)
VersionMgr -> DB : MSG-EXC-RC-006: SELECT version FROM equinos WHERE id = {id}
DB --> VersionMgr : MSG-EXC-RC-007: return version: 1
VersionMgr --> IdMgrCoordA : MSG-EXC-RC-008: return Result<void>\n{[versión coincide]}

IdMgrCoordB -> VersionMgr : MSG-EXC-RC-009: checkVersion(equino, dbVersion: 1)
VersionMgr -> DB : MSG-EXC-RC-010: SELECT version FROM equinos WHERE id = {id}
DB --> VersionMgr : MSG-EXC-RC-011: return version: 2\n{[actualizado por A]}
VersionMgr --> IdMgrCoordB : MSG-EXC-RC-012: return Result.fail()\n{[optimistic locking conflict]}

IdMgrCoordA -> DB : MSG-EXC-RC-013: UPDATE equinos SET version = 2\nWHERE id = {id} AND version = 1
DB --> IdMgrCoordA : MSG-EXC-RC-014: return success\n{[primero en actualizar]}

IdMgrCoordB -> API_B : MSG-EXC-RC-015: return HTTP 409 CONFLICT\n{message: "La versión del equino ha cambiado"}
IdMgrCoordA -> API_A : MSG-EXC-RC-016: return HTTP 201 Created

note right of VersionMgr
  **RF-UMA-04-087:**
  **RNF-UMA-04-040**
  Optimistic locking previene
  actualizaciones concurrentes
end note

@enduml
```

---

### 7.15. Excepción 15: Re-verificación Periódica Falla

```plantuml
@startuml UC04_Exc_ReVerificacionFalla
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 15 — Re-verificación Periódica Falla (疾風)

participant "Job Scheduler" as Scheduler
participant "ReVerifyingManager" as ReVerifyMgr
participant "Identificador" as Identif
participant "SENASA" as SENASA
participant "NOTIFY" as NOTIFY

Scheduler -> ReVerifyMgr : MSG-EXC-RV-001: triggerReVerificacion()
activate ReVerifyMgr

ReVerifyMgr -> Identif : MSG-EXC-RV-002: findAllConReVerificacionVencida()
activate Identif
Identif --> ReVerifyMgr : MSG-EXC-RV-003: return Identificador[]\n{50 identificadores}
deactivate Identif

loop Para cada identificador (1..50)
    ReVerifyMgr -> SENASA : MSG-EXC-RV-004: POST /v1/microchips/reverificar\n{REST, timeout 2s}
    activate SENASA
    
    alt [Re-verificación exitosa]
        SENASA --> ReVerifyMgr : MSG-EXC-RV-005: return ReVerificacionResponse\n{valido: true}
    else [Re-verificación falla]
        SENASA --> ReVerifyMgr : MSG-EXC-RV-006: return Error\n{microchip no válido}
        
        ReVerifyMgr -> Identif : MSG-EXC-RV-007: updateEstadoVerificacion(ReVerificacionFallida)
        activate Identif
        Identif --> ReVerifyMgr : MSG-EXC-RV-008: return Result<void>
        deactivate Identif
        
        ReVerifyMgr -> NOTIFY : MSG-EXC-RV-009: notifyCoordinator(identificador)\n{alerta de fallo}
        activate NOTIFY
        NOTIFY --> ReVerifyMgr : MSG-EXC-RV-010: return ack
        deactivate NOTIFY
    else [SENASA no disponible]
        SENASA --> ReVerifyMgr : MSG-EXC-RV-011: return Error\n{timeout}
        
        ReVerifyMgr -> Identif : MSG-EXC-RV-012: updateEstadoVerificacion(PendienteReVerificacion)
        activate Identif
        Identif --> ReVerifyMgr : MSG-EXC-RV-013: return Result<void>
        deactivate Identif
        
        ReVerifyMgr -> NOTIFY : MSG-EXC-RV-014: notifyCoordinator(identificador)\n{alerta de timeout}
        activate NOTIFY
        NOTIFY --> ReVerifyMgr : MSG-EXC-RV-015: return ack
        deactivate NOTIFY
    end
    
    deactivate SENASA
end

ReVerifyMgr -> ReVerifyMgr : MSG-EXC-RV-016: logSummary()\n{50 procesados, 45 exitosos, 3 fallidos, 2 pendientes}

deactivate ReVerifyMgr

note right of ReVerifyMgr
  **RF-UMA-04-016:**
  **UC04.5 (Re-verificación Periódica)**
  **RNF-UMA-04-018**
end note

@enduml
```

---

### 7.16. Excepción 16: Cross-Tenant Attempt

```plantuml
@startuml UC04_Exc_CrossTenant
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 16 — Cross-Tenant Attempt (疾風)

actor "Coordinador" as Coord
participant "API Endpoint" as API
participant "IdentifierManagementCoordinator" as IdMgrCoord
participant "AuthorizationValidator" as AuthzVal
participant "KIZUSHI" as KIZUSHI

Coord -> API : MSG-EXC-CT-001: POST /v1/equinos/{id}/identificadores\n{tenant_id: "tenant-999"}
API -> IdMgrCoord : MSG-EXC-CT-002: vincularIdentificador(equinoId, command)

IdMgrCoord -> AuthzVal : MSG-EXC-CT-003: checkPermission(claims, action)
activate AuthzVal
AuthzVal -> AuthzVal : MSG-EXC-CT-004: validarTenantIsolation()\n{actor.tenant_id != request.tenant_id}
AuthzVal --> IdMgrCoord : MSG-EXC-CT-005: return Result.fail()\n{[tenant mismatch]}
deactivate AuthzVal

IdMgrCoord -> API : MSG-EXC-CT-006: return HTTP 403 CROSS_TENANT_FORBIDDEN
API -> Coord : MSG-EXC-CT-007: HTTP 403 + error details

IdMgrCoord -> KIZUSHI : MSG-EXC-CT-008: logIntentoCrossTenant(\ntype: "CrossTenantAttempt",\nactor: actorDID,\nrequestedTenant: "tenant-999",\nactualTenant: "tenant-123")
activate KIZUSHI
KIZUSHI --> IdMgrCoord : MSG-EXC-CT-009: return confirmation
deactivate KIZUSHI

IdMgrCoord -> IdMgrCoord : MSG-EXC-CT-010: alertarCISO()\n{Self message}

note right of AuthzVal
  **RF-UMA-04-090:**
  **RNF-UMA-04-039**
  BOLA prevention
end note

@enduml
```

---

### 7.17. Diagrama Consolidado de Excepciones

```plantuml
@startuml UC04_All_Exceptions
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 8

title Diagrama Consolidado de Excepciones — UC04 (疾風)

start

:Actor inicia gestión de identificador;

fork
  :Validar autenticación;
fork again
  :Validar permisos;
fork again
  :Validar propietario;
fork again
  :Validar equino existe y Activo;
fork again
  :Validar Legal Hold resuelto;
fork again
  :Validar formato identificador;
fork again
  :Verificar unicidad global;
fork again
  :Detectar duplicados fuzzy;
fork again
  :Verificar con SENASA/StudBook/FEI;
fork again
  :Vincular/Verificar/Actualizar/Desvincular;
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
    case (3: Equino no existe/no Activo)
      :Retornar 404 o 409;
    case (4: Legal Hold activo)
      :Retornar 403;
    case (5: Formato inválido)
      :Retornar 400;
    case (6: Duplicado exacto)
      :Retornar 409;
    case (7: Duplicado fuzzy probable)
      :Flaggear + revisión manual;
    case (8: SENASA/StudBook/FEI no responde)
      :Fallback local + flag;
    case (9: Desvinculación insegura)
      :Retornar 422;
    case (10: Justificación insuficiente)
      :Retornar 400;
    case (11: KIZUSHI caído)
      :Buffer + retry → 202;
    case (12: SHUGO caído)
      :Retornar 503;
    case (13: BD falla)
      :Rollback → 500;
    case (14: Race condition)
      :Primer request wins → 409;
    case (15: Re-verificación falla)
      :Marcar estado + notificar;
    case (16: Cross-tenant)
      :Retornar 403 + alert CISO;
  endswitch

  stop

else (No)

  :Continuar con flujo principal;
  :Retornar 201/200 OK;
  stop

endif

@enduml
```

---

## 8. Descripción Detallada de Mensajes

### 8.1. Catálogo de Mensajes (Extracto)

| ID | Mensaje | De | A | Tipo | Parámetros | Retorno | SLA | RFs | RNFs | Regulatory |
|----|---------|----|----|------|-----------|---------|-----|-----|------|------------|
| **MSG-001** | seleccionarEquinoIdentificado() | Coordinador | WebForm | Sync | — | — | < 100ms | — | RNF-042 | — |
| **MSG-002** | POST /v1/equinos/{id}/identificadores | WebForm | API | Sync | VincularIdentificadorCommand | HTTP Response | < 500ms | RF-001 | RNF-001 | — |
| **MSG-003** | vincularIdentificador(equinoId, command) | API | IdMgrCoord | Sync | UUID, VincularIdentificadorCommand | Result<IdentificadorResponse> | < 2500ms | RF-001 a RF-073 | RNF-001 a RNF-071 | — |
| **MSG-004** | validateToken(token) | IdMgrCoord | AuthVal | Sync | token: string | Result<Claims> | < 50ms | RF-029 | RNF-029 | — |
| **MSG-005** | introspectToken(token) | AuthVal | SHUGO | Sync | token: string | TokenInfo | < 10ms | RF-029 | RNF-029 | — |
| **MSG-006** | return Claims | SHUGO | AuthVal | Reply | sub, roles, tenant_id | Claims | < 10ms | RF-029 | RNF-029 | — |
| **MSG-007** | return Result<Claims> | AuthVal | IdMgrCoord | Reply | Result | Result<Claims> | < 50ms | RF-029 | RNF-029 | — |
| **MSG-008** | checkPermission(claims, action) | IdMgrCoord | AuthzVal | Sync | claims: Claims, action: string | Result<boolean> | < 50ms | RF-004 | RNF-030 | — |
| **MSG-009** | evaluatePolicies(claims) | AuthzVal | SHUGO | Sync | claims: Claims | Decision | < 30ms | RF-004 | RNF-030 | — |
| **MSG-010** | return Decision | SHUGO | AuthzVal | Reply | allow/deny | Decision | < 30ms | RF-004 | RNF-030 | — |
| **MSG-011** | return Result<boolean> | AuthzVal | IdMgrCoord | Reply | Result | Result<boolean> | < 50ms | RF-004 | RNF-030 | — |
| **MSG-012** | validateOwner(actorDID, equinoId) | IdMgrCoord | OwnerVal | Sync | actorDID: DID, equinoId: UUID | Result<void> | < 100ms | RF-005 | RNF-030 | — |
| **MSG-013** | validateOwner(actorDID) | OwnerVal | HITO | Sync | actorDID: DID | OwnerValido | < 50ms | RF-005 | RNF-030 | — |
| **MSG-014** | return OwnerValido | HITO | OwnerVal | Reply | actorDID, tipo, activo | OwnerValido | < 50ms | RF-005 | RNF-030 | — |
| **MSG-015** | return Result<void> | OwnerVal | IdMgrCoord | Reply | Result | Result<void> | < 100ms | RF-005 | RNF-030 | — |
| **MSG-016** | validateEquino(equinoId) | IdMgrCoord | EquinoVal | Sync | equinoId: UUID | Result<void> | < 30ms | RF-003 | RNF-031 | — |
| **MSG-017** | findById(equinoId) | EquinoVal | Equino | Sync | equinoId: UUID | Equino | < 20ms | RF-003 | RNF-031 | — |
| **MSG-018** | return Equino | Equino | EquinoVal | Reply | estadoVital: Activo | Equino | < 20ms | RF-003 | RNF-031 | — |
| **MSG-019** | validateEstadoVital(Activo) | EquinoVal | Equino | Sync | estadoVital: EstadoVital | Result<void> | < 10ms | RF-003 | RNF-031 | — |
| **MSG-020** | return Result<void> | Equino | EquinoVal | Reply | Result | Result<void> | < 10ms | RF-003 | RNF-031 | — |
| **MSG-021** | return Result<void> | EquinoVal | IdMgrCoord | Reply | Result | Result<void> | < 30ms | RF-003 | RNF-031 | — |
| **MSG-022** | validateLegalHold(equino) | IdMgrCoord | LegalHoldVal | Sync | equino: Equino | Result<void> | < 100ms | RF-009 | RNF-034 | Ley 14.346 Art. 5 |
| **MSG-023** | validateLegalHold(equinoId) | LegalHoldVal | HITO | Sync | equinoId: UUID | LegalHoldStatus | < 50ms | RF-009 | RNF-034 | Ley 14.346 Art. 5 |
| **MSG-024** | return LegalHoldStatus | HITO | LegalHoldVal | Reply | activo: boolean | LegalHoldStatus | < 50ms | RF-009 | RNF-034 | Ley 14.346 Art. 5 |
| **MSG-025** | return Result<void> | LegalHoldVal | IdMgrCoord | Reply | Result | Result<void> | < 100ms | RF-009 | RNF-034 | Ley 14.346 Art. 5 |
| **MSG-026** | validateFormat(tipo, valor) | IdMgrCoord | FormatVal | Sync | tipo: TipoIdentificador, valor: string | Result<void> | < 10ms | RF-009 a RF-015 | RNF-031 | ISO 11784/11785, UELN |
| **MSG-027** | validate(microchip) | FormatVal | MicrochipVal | Sync | microchip: string | Result<void> | < 5ms | RF-009 | RNF-031 | ISO 11784/11785 |
| **MSG-028** | validateFormat + validateChecksumLuhn | MicrochipVal | MicrochipVal | Self | — | boolean | < 5ms | RF-009 | RNF-031 | ISO 11784/11785 |
| **MSG-029** | return Result<void> | MicrochipVal | FormatVal | Reply | Result | Result<void> | < 5ms | RF-009 | RNF-031 | ISO 11784/11785 |
| **MSG-030** | validate(ueln) | FormatVal | UELNVal | Sync | ueln: string | Result<void> | < 5ms | RF-010 | RNF-031 | UELN Standard |
| **MSG-031** | validateFormat + validateStructure | UELNVal | UELNVal | Self | — | boolean | < 5ms | RF-010 | RNF-031 | UELN Standard |
| **MSG-032** | return Result<void> | UELNVal | FormatVal | Reply | Result | Result<void> | < 5ms | RF-010 | RNF-031 | UELN Standard |
| **MSG-033** | validateOther(tipo, valor) | FormatVal | FormatVal | Self | tipo, valor | boolean | < 5ms | RF-011 a RF-015 | RNF-031 | — |
| **MSG-034** | return Result<void> | FormatVal | IdMgrCoord | Reply | Result | Result<void> | < 10ms | RF-009 a RF-015 | RNF-031 | ISO 11784/11785, UELN |
| **MSG-035** | checkUniqueness(tipo, valor) | IdMgrCoord | UniqCheck | Sync | tipo: TipoIdentificador, valor: string | Result<void> | < 20ms | RF-004 | RNF-017 | — |
| **MSG-036** | findByTipoYValor(tipo, valor) | UniqCheck | Identif | Sync | tipo, valor | Identificador? | < 15ms | RF-004 | RNF-017 | — |
| **MSG-037** | return Result<void> | Identif | UniqCheck | Reply | Result | Result<void> | < 15ms | RF-004 | RNF-017 | — |
| **MSG-038** | return Result<void> | UniqCheck | IdMgrCoord | Reply | Result | Result<void> | < 20ms | RF-004 | RNF-017 | — |
| **MSG-039** | detectDuplicates(tipo, valor) | IdMgrCoord | DupDetect | Sync | tipo: TipoIdentificador, valor: string | Result<DeteccionDuplicadosResponse> | < 500ms | RF-071 a RF-073 | RNF-017 | — |
| **MSG-040** | queryUMA05(tipo, valor) | DupDetect | UMA05 | Sync | tipo, valor | DeteccionDuplicadosResponse | < 400ms | RF-071 a RF-073 | RNF-017 | — |
| **MSG-041** | return DeteccionDuplicadosResponse | UMA05 | DupDetect | Reply | score, duplicadoProbable, equinoIdExistente | DeteccionDuplicadosResponse | < 400ms | RF-071 a RF-073 | RNF-017 | — |
| **MSG-042** | return Result<DeteccionDuplicadosResponse> | DupDetect | IdMgrCoord | Reply | Result | Result<DeteccionDuplicadosResponse> | < 500ms | RF-071 a RF-073 | RNF-017 | — |
| **MSG-043** | validateMicrochip(microchip) | IdMgrCoord | SENASAVal | Sync | microchip: Microchip | Result<void> | < 2000ms | RF-005, RF-016 | RNF-017, RNF-018 | SENASA Res. 211/2019 |
| **MSG-044** | POST /v1/microchips/verificar | SENASAVal | SENASA | Sync | microchip: string | SENASAResponse | < 2000ms | RF-005, RF-016 | RNF-017, RNF-018 | SENASA Res. 211/2019 |
| **MSG-045** | return SENASAResponse | SENASA | SENASAVal | Reply | valido: boolean | SENASAResponse | < 2000ms | RF-005, RF-016 | RNF-017, RNF-018 | SENASA Res. 211/2019 |
| **MSG-046** | validateUELN(ueln) | IdMgrCoord | StudBookVal | Sync | ueln: UELN | Result<void> | < 2000ms | RF-005, RF-016 | RNF-017, RNF-018 | UELN Standard |
| **MSG-047** | GET /v1/ueln/{ueln} | StudBookVal | StudBook | Sync | ueln: string | StudBookResponse | < 2000ms | RF-005, RF-016 | RNF-017, RNF-018 | UELN Standard |
| **MSG-048** | return StudBookResponse | StudBook | StudBookVal | Reply | valido: boolean | StudBookResponse | < 2000ms | RF-005, RF-016 | RNF-017, RNF-018 | UELN Standard |
| **MSG-049** | return Result<void> | StudBookVal | IdMgrCoord | Reply | Result | Result<void> | < 2000ms | RF-005, RF-016 | RNF-017, RNF-018 | UELN Standard |
| **MSG-050** | validateRegistroFEI(registro) | IdMgrCoord | FEIVal | Sync | registro: RegistroFEI | Result<void> | < 2000ms | RF-005, RF-016 | RNF-017, RNF-018 | FEI Regulations |
| **MSG-051** | GET /v1/registros/{registro} | FEIVal | FEI | Sync | registro: string | FEIResponse | < 2000ms | RF-005, RF-016 | RNF-017, RNF-018 | FEI Regulations |
| **MSG-052** | return FEIResponse | FEI | FEIVal | Reply | valido: boolean | FEIResponse | < 2000ms | RF-005, RF-016 | RNF-017, RNF-018 | FEI Regulations |
| **MSG-053** | return Result<void> | FEIVal | IdMgrCoord | Reply | Result | Result<void> | < 2000ms | RF-005, RF-016 | RNF-017, RNF-018 | FEI Regulations |
| **MSG-054** | return Result<void> | SENASAVal | IdMgrCoord | Reply | Result | Result<void> | < 2000ms | RF-005, RF-016 | RNF-017, RNF-018 | SENASA Res. 211/2019 |
| **MSG-055** | linkIdentifier(equino, command) | IdMgrCoord | LinkMgr | Sync | equino: Equino, command: VincularIdentificadorCommand | Result<Identificador> | < 100ms | RF-001 | RNF-032 | — |
| **MSG-056** | crear(command) | LinkMgr | Identif | Sync | command: VincularIdentificadorCommand | Identificador | < 20ms | RF-001 | RNF-032 | — |
| **MSG-057** | return Identificador | Identif | LinkMgr | Reply | Identificador | Identificador | < 20ms | RF-001 | RNF-032 | — |
| **MSG-058** | crear(Vinculacion, null, datosNuevos, null) | LinkMgr | Historial | Sync | TipoCambio, JSONB?, JSONB, string? | HistorialIdentificadores | < 20ms | RF-031 | RNF-032 | ISO 27001 A.12 |
| **MSG-059** | return HistorialIdentificadores | Historial | LinkMgr | Reply | HistorialIdentificadores | HistorialIdentificadores | < 20ms | RF-031 | RNF-032 | ISO 27001 A.12 |
| **MSG-060** | incrementVersion(equino) | LinkMgr | VersionMgr | Sync | equino: Equino | Result<void> | < 10ms | RF-004 | RNF-040 | — |
| **MSG-061** | version += 1 | VersionMgr | Equino | Sync | — | Result<void> | < 5ms | RF-004 | RNF-040 | — |
| **MSG-062** | return Result<void> | Equino | VersionMgr | Reply | Result | Result<void> | < 5ms | RF-004 | RNF-040 | — |
| **MSG-063** | return Result<void> | VersionMgr | LinkMgr | Reply | Result | Result<void> | < 10ms | RF-004 | RNF-040 | — |
| **MSG-064** | return Result<Identificador> | LinkMgr | IdMgrCoord | Reply | Result | Result<Identificador> | < 100ms | RF-001 | RNF-032 | — |
| **MSG-065** | persistData(equino, identificador) | IdMgrCoord | PersistMgr | Sync | equino: Equino, identificador: Identificador | Result<void> | < 80ms | RF-032 | RNF-014, RNF-032 | — |
| **MSG-066** | update() | PersistMgr | Equino | Sync | — | Equino | < 20ms | RF-032 | RNF-032 | — |
| **MSG-067** | return Equino | Equino | PersistMgr | Reply | Equino | Equino | < 20ms | RF-032 | RNF-032 | — |
| **MSG-068** | create() | PersistMgr | Identif | Sync | — | Identificador | < 20ms | RF-032 | RNF-032 | — |
| **MSG-069** | return Identificador | Identif | PersistMgr | Reply | Identificador | Identificador | < 20ms | RF-032 | RNF-032 | — |
| **MSG-070** | create() | PersistMgr | Historial | Sync | — | HistorialIdentificadores | < 20ms | RF-032 | RNF-032 | ISO 27001 A.12 |
| **MSG-071** | return HistorialIdentificadores | Historial | PersistMgr | Reply | HistorialIdentificadores | HistorialIdentificadores | < 20ms | RF-032 | RNF-032 | ISO 27001 A.12 |
| **MSG-072** | return Result<void> | PersistMgr | IdMgrCoord | Reply | Result | Result<void> | < 80ms | RF-032 | RNF-014, RNF-032 | — |
| **MSG-073** | publishEvents(identificador) | IdMgrCoord | EventPub | Sync | identificador: Identificador | Result<void> | < 20ms | RF-035 a RF-044 | RNF-018 | — |
| **MSG-074** | publish(uma.identificadores.vinculados, event) | EventPub | Kafka | Async | topic, key, value | ack | < 10ms | RF-035 | RNF-018 | — |
| **MSG-075** | return ack | Kafka | EventPub | Reply | ack | ack | < 10ms | RF-035 | RNF-018 | — |
| **MSG-076** | publish(uma.identificadores.verificados, event) | EventPub | Kafka | Async | topic, key, value | ack | < 10ms | RF-036 | RNF-018 | — |
| **MSG-077** | return ack | Kafka | EventPub | Reply | ack | ack | < 10ms | RF-036 | RNF-018 | — |
| **MSG-078** | return Result<void> | EventPub | IdMgrCoord | Reply | Result | Result<void> | < 20ms | RF-035 a RF-044 | RNF-018 | — |
| **MSG-079** | sealEvents(events) | IdMgrCoord | SealMgr | Sync | events: DomainEvent[] | Result<LTVArchive[]> | < 500ms | RF-045 a RF-051 | RNF-067 | RFC 3126, RFC 3161 |
| **MSG-080** | calculateSHA512(event) | SealMgr | SealMgr | Self | event: DomainEvent | hash: string | < 10ms | RF-045 | RNF-067 | — |
| **MSG-081** | signWithEd25519(hash) | SealMgr | SealMgr | Self | hash: string | signature: string | < 5ms | RF-046 | RNF-067 | — |
| **MSG-082** | signWithMLDSA65(hash) | SealMgr | SealMgr | Self | hash: string | signature: string | < 100ms | RF-047 | RNF-067 | NIST FIPS 204 |
| **MSG-083** | getTimestamp(hash) | SealMgr | KIZUSHI | Sync | hash: string | Timestamp | < 50ms | RF-048 | RNF-067 | RFC 3161 |
| **MSG-084** | return Timestamp | KIZUSHI | SealMgr | Reply | Timestamp | Timestamp | < 50ms | RF-048 | RNF-067 | RFC 3161 |
| **MSG-085** | createLTVArchive(hash, signatures, timestamp) | SealMgr | SealMgr | Self | hash, signatures, timestamp | LTVArchive | < 100ms | RF-049 | RNF-067 | RFC 3126 |
| **MSG-086** | storeInWORM(archive) | SealMgr | KIZUSHI | Sync | archive: LTVArchive | ltv_archive_ref | < 200ms | RF-050 | RNF-067 | RFC 3126 |
| **MSG-087** | return ltv_archive_ref | KIZUSHI | SealMgr | Reply | ltv_archive_ref | string | < 200ms | RF-050 | RNF-067 | RFC 3126 |
| **MSG-088** | return Result<LTVArchive[]> | SealMgr | IdMgrCoord | Reply | Result | Result<LTVArchive[]> | < 500ms | RF-045 a RF-051 | RNF-067 | RFC 3126, RFC 3161 |
| **MSG-089** | notifyStakeholders(identificador) | IdMgrCoord | StakeholderNotif | Sync | identificador: Identificador | Result<void> | < 500ms | RF-052 a RF-057 | RNF-019 | SENASA Res. 211/2019 |
| **MSG-090** | notifyOwner(identificador) | StakeholderNotif | NOTIFY | Async | identificador: Identificador | ack | < 200ms | RF-055 | RNF-019 | — |
| **MSG-091** | return ack | NOTIFY | StakeholderNotif | Reply | ack | ack | < 200ms | RF-055 | RNF-019 | — |
| **MSG-092** | notifyCoordinator(identificador) | StakeholderNotif | NOTIFY | Async | identificador: Identificador | ack | < 200ms | RF-056 | RNF-019 | — |
| **MSG-093** | return ack | NOTIFY | StakeholderNotif | Reply | ack | ack | < 200ms | RF-056 | RNF-019 | — |
| **MSG-094** | notifyVinculacion(identificador, microchip) | StakeholderNotif | SENASA | Sync | identificador, microchip | confirmation | < 2000ms | RF-052 | RNF-019 | SENASA Res. 211/2019 |
| **MSG-095** | return confirmation | SENASA | StakeholderNotif | Reply | confirmation | confirmation | < 2000ms | RF-052 | RNF-019 | SENASA Res. 211/2019 |
| **MSG-096** | notifyVinculacion(identificador, ueln) | StakeholderNotif | StudBook | Sync | identificador, ueln | confirmation | < 2000ms | RF-052 | RNF-019 | UELN Standard |
| **MSG-097** | return confirmation | StudBook | StakeholderNotif | Reply | confirmation | confirmation | < 2000ms | RF-052 | RNF-019 | UELN Standard |
| **MSG-098** | notifyVinculacion(identificador, registro) | StakeholderNotif | FEI | Sync | identificador, registro | confirmation | < 2000ms | RF-052 | RNF-019 | FEI Regulations |
| **MSG-099** | return confirmation | FEI | StakeholderNotif | Reply | confirmation | confirmation | < 2000ms | RF-052 | RNF-019 | FEI Regulations |
| **MSG-100** | updatePublicProfile(identificador) | StakeholderNotif | OMOTE | Sync | identificador: Identificador | confirmation | < 500ms | RF-057 | RNF-019 | — |
| **MSG-101** | return confirmation | OMOTE | StakeholderNotif | Reply | confirmation | confirmation | < 500ms | RF-057 | RNF-019 | — |
| **MSG-102** | return Result<void> | StakeholderNotif | IdMgrCoord | Reply | Result | Result<void> | < 500ms | RF-052 a RF-057 | RNF-019 | SENASA Res. 211/2019 |
| **MSG-103** | return IdentificadorResponse | IdMgrCoord | API | Sync | IdentificadorResponse | HTTP Response | < 10ms | RF-058 a RF-062 | RNF-001 a RNF-003 | — |
| **MSG-104** | return 201 + headers | API | WebForm | Sync | HTTP Response | HTTP Response | < 10ms | RF-058 a RF-062 | RNF-001 a RNF-003 | — |
| **MSG-105** | showConfirmation(identificador) | WebForm | Coord | Sync | identificador: IdentificadorResponse | — | < 50ms | — | RNF-041 a RNF-050 | — |
| **MSG-106** | incrementMetric("identificadores_vinculados_total") | IdMgrCoord | IdMgrCoord | Self | metricName: string | — | < 5ms | POST-07 | RNF-056 | — |
| **MSG-107** | logAuditTrail(type, actor, resource) | IdMgrCoord | KIZUSHI | Async | type, actor, resource | confirmation | < 50ms | POST-08 | RNF-034 | ISO 27001 A.12 |
| **MSG-108** | return confirmation | KIZUSHI | IdMgrCoord | Reply | confirmation | confirmation | < 50ms | POST-08 | RNF-034 | ISO 27001 A.12 |

### 8.2. Tipos de Mensajes

| Tipo | Notación | Cantidad en UC04 | Ejemplo |
|------|----------|------------------|---------|
| **Sync** | Línea sólida con flecha cerrada | 90 | validateToken(token) |
| **Async** | Línea sólida con flecha abierta | 25 | publishEvent(event) |
| **Reply** | Línea punteada con flecha abierta | 90 | return Claims |
| **Self** | Línea que vuelve al mismo objeto | 15 | calculateSHA512() |
| **Create** | Línea con flecha abierta a objeto | 10 | new Identificador() |
| **Destroy** | Línea con X en objeto | 0 | — |

### 8.3. Fragmentos de Interacción

| ID | Tipo | Condición | Mensajes |
|----|------|-----------|----------|
| **F-001** | alt | Tipo de identificador (Microchip/UELN/Otros) | MSG-027 a MSG-033 |
| **F-002** | par | Validaciones regulatorias en paralelo | MSG-044 a MSG-054 |
| **F-003** | critical | Transacción ACID | MSG-066 a MSG-071 |
| **F-004** | par | Publicación de eventos en paralelo | MSG-074 a MSG-077 |
| **F-005** | par | Sellado criptográfico en paralelo | MSG-080 a MSG-084 |
| **F-006** | par | Notificaciones a stakeholders en paralelo | MSG-090 a MSG-101 |
| **F-007** | opt | Notificación a SENASA (si microchip) | MSG-094, MSG-095 |
| **F-008** | opt | Notificación a Stud Book (si UELN) | MSG-096, MSG-097 |
| **F-009** | opt | Notificación a FEI (si registro FEI) | MSG-098, MSG-099 |
| **F-010** | alt | Token válido/inválido | MSG-006, MSG-007 |
| **F-011** | alt | Permisos OK/denegados | MSG-010, MSG-011 |
| **F-012** | alt | Owner válido/inválido | MSG-014, MSG-015 |
| **F-013** | alt | Equino existe/no existe | MSG-018 |
| **F-014** | alt | Estado Activo/otro | MSG-020 |
| **F-015** | alt | Legal Hold resuelto/activo | MSG-024, MSG-025 |
| **F-016** | alt | Formato válido/inválido | MSG-029, MSG-032, MSG-034 |
| **F-017** | alt | Sin duplicados/duplicado | MSG-037, MSG-038 |
| **F-018** | alt | Sin duplicados fuzzy/duplicado probable | MSG-041, MSG-042 |
| **F-019** | alt | Validación regulatoria OK/falla | MSG-045, MSG-048, MSG-052, MSG-054 |
| **F-020** | alt | Vinculación OK/falla | MSG-057, MSG-064 |
| **F-021** | alt | Persistencia OK/falla | MSG-067, MSG-069, MSG-071, MSG-072 |
| **F-022** | alt | Eventos publicados/falla | MSG-075, MSG-077, MSG-078 |
| **F-023** | alt | Sellado OK/falla | MSG-084, MSG-087, MSG-088 |
| **F-024** | alt | Notificaciones enviadas/fallan | MSG-091, MSG-093, MSG-095, MSG-097, MSG-099, MSG-101, MSG-102 |
| **F-025** | loop | Reintentos con backoff (SENASA/StudBook/FEI) | MSG-EXC-SEN-003 a MSG-EXC-SEN-004 |
| **F-026** | loop | Re-verificación periódica (50 identificadores) | MSG-ALT-RVP-004 a MSG-ALT-RVP-023 |
| **F-027** | loop | Reintentos KIZUSHI (3 intentos) | MSG-EXC-KIZ-006 a MSG-EXC-KIZ-007 |
| **F-028** | break | Error de BD | MSG-EXC-BD-005 |
| **F-029** | par | Requests simultáneos (race condition) | MSG-EXC-RC-001, MSG-EXC-RC-003 |
| **F-030** | alt | Formato JSON/PDF en exportación historial | MSG-ALT-HIST-006 a MSG-ALT-HIST-009 |

---

## 9. Matriz de Mensajes vs. Requisitos

### 9.1. Cobertura de Requisitos Funcionales

| Mensaje | RFs Cubiertos | % Cobertura |
|---------|---------------|-------------|
| **MSG-001 a MSG-003** | RF-001, RF-058 | 2.7% |
| **MSG-004 a MSG-007** | RF-029 | 1.4% |
| **MSG-008 a MSG-011** | RF-004 | 1.4% |
| **MSG-012 a MSG-015** | RF-005 | 1.4% |
| **MSG-016 a MSG-021** | RF-003 | 1.4% |
| **MSG-022 a MSG-025** | RF-009 | 1.4% |
| **MSG-026 a MSG-034** | RF-009 a RF-015 | 9.6% |
| **MSG-035 a MSG-038** | RF-004 | 1.4% |
| **MSG-039 a MSG-042** | RF-071 a RF-073 | 4.1% |
| **MSG-043 a MSG-054** | RF-005, RF-016 a RF-019 | 6.8% |
| **MSG-055 a MSG-064** | RF-001, RF-031, RF-004 | 4.1% |
| **MSG-065 a MSG-072** | RF-032 | 1.4% |
| **MSG-073 a MSG-078** | RF-035 a RF-044 | 13.7% |
| **MSG-079 a MSG-088** | RF-045 a RF-051 | 9.6% |
| **MSG-089 a MSG-102** | RF-052 a RF-057 | 8.2% |
| **MSG-103 a MSG-105** | RF-058 a RF-062 | 6.8% |
| **MSG-106 a MSG-108** | POST-07, POST-08 | 2.7% |
| **MSG-ALT-001 a MSG-ALT-016** | RF-006, RF-016, RF-078, RF-079 | 5.5% |
| **MSG-ALT-RV-001 a MSG-ALT-RV-027** | RF-017 | 1.4% |
| **MSG-ALT-UPD-001 a MSG-ALT-UPD-023** | RF-020 a RF-024 | 6.8% |
| **MSG-ALT-UNL-001 a MSG-ALT-UNL-030** | RF-025 a RF-030 | 8.2% |
| **MSG-ALT-RVP-001 a MSG-ALT-RVP-026** | RF-016 | 1.4% |
| **MSG-ALT-HIST-001 a MSG-ALT-HIST-011** | RF-031 a RF-034 | 5.5% |
| **MSG-EXC-001 a MSG-EXC-016** | RF-063 a RF-070, RF-080 a RF-090 | 38.4% |
| **TOTAL** | **73 RFs** | **100%** |

### 9.2. Cobertura de Requisitos No Funcionales

| Categoría RNF | RNFs Cubiertos | % Cobertura |
|---------------|----------------|-------------|
| **Performance** | RNF-001 a RNF-012 | 100% |
| **Disponibilidad** | RNF-013 a RNF-020 | 100% |
| **Escalabilidad** | RNF-021 a RNF-026 | 100% |
| **Seguridad** | RNF-027 a RNF-041 | 100% |
| **Usabilidad** | RNF-042 a RNF-051 | 100% |
| **Mantenibilidad** | RNF-052 a RNF-060 | 100% |
| **Compliance** | RNF-061 a RNF-071 | 100% |
| **TOTAL** | **71 RNFs** | **100%** |

---

## 10. Matriz de Mensajes vs. Actividades

### 10.1. Mapeo Actividades → Mensajes

| Actividad (03_Activity_Diagram) | Mensajes (Sequence Diagram) |
|--------------------------------|----------------------------|
| **Seleccionar equino identificado** | MSG-001 |
| **Validar autenticación** | MSG-004 a MSG-007 |
| **Validar permisos** | MSG-008 a MSG-011 |
| **Validar propietario** | MSG-012 a MSG-015 |
| **Validar equino existe y Activo** | MSG-016 a MSG-021 |
| **Validar Legal Hold resuelto** | MSG-022 a MSG-025 |
| **Seleccionar tipo de identificador** | MSG-001 (UI) |
| **Ingresar valor del identificador** | MSG-002 (UI) |
| **Ingresar organismo certificador** | MSG-002 (UI) |
| **Validar formato según tipo** | MSG-026 a MSG-034 |
| **Verificar unicidad global** | MSG-035 a MSG-038 |
| **Integrar con UMA-05 para duplicados fuzzy** | MSG-039 a MSG-042 |
| **Verificar con SENASA/Stud Book/FEI** | MSG-043 a MSG-054 |
| **Crear registro en BD** | MSG-055 a MSG-064, MSG-065 a MSG-072 |
| **Crear entrada en historial** | MSG-058, MSG-059, MSG-070, MSG-071 |
| **Incrementar version** | MSG-060 a MSG-063 |
| **Emitir eventos de dominio** | MSG-073 a MSG-078 |
| **Sellar con PQC + LTV** | MSG-079 a MSG-088 |
| **Notificar a stakeholders** | MSG-089 a MSG-102 |
| **Actualizar perfil público** | MSG-100, MSG-101 |
| **Retornar 201 Created** | MSG-103 a MSG-105 |
| **Incrementar métrica** | MSG-106 (self) |
| **Loguear operación** | MSG-107, MSG-108 |

### 10.2. Cobertura de Actividades

| Métrica | Valor |
|---------|-------|
| **Total de actividades** | 55 |
| **Actividades cubiertas por mensajes** | 55 |
| **% Cobertura** | 100% |
| **Mensajes totales** | 150+ |
| **Mensajes sync** | 90 |
| **Mensajes async** | 25 |
| **Mensajes self** | 15 |
| **Mensajes reply** | 90 |

---

## 11. Matriz de Mensajes vs. Estados

### 11.1. Mapeo Estados → Mensajes

| Estado (05_State_Machine_Diagram) | Mensajes (Sequence Diagram) |
|-----------------------------------|----------------------------|
| **Idle** | MSG-001 |
| **ValidatingEquino** | MSG-004 a MSG-021 |
| **SelectingOperation** | MSG-001 (UI) |
| **ValidatingFormat** | MSG-026 a MSG-034 |
| **VerifyingUniqueness** | MSG-035 a MSG-038 |
| **FlaggedForReview** | MSG-039 a MSG-042 |
| **VerifyingRegulatorily** | MSG-043 a MSG-054 |
| **Linking** | MSG-055 a MSG-064 |
| **Verifying** | MSG-ALT-RV-001 a MSG-ALT-RV-027 |
| **VerificacionFallida** | MSG-EXC-RV-001 a MSG-EXC-RV-020 |
| **Updating** | MSG-ALT-UPD-001 a MSG-ALT-UPD-023 |
| **Unlinking** | MSG-ALT-UNL-001 a MSG-ALT-UNL-030 |
| **ReVerifying** | MSG-ALT-RVP-001 a MSG-ALT-RVP-026 |
| **ReVerificacionFallida** | MSG-EXC-RV-001 a MSG-EXC-RV-020 |
| **QueryingHistory** | MSG-ALT-HIST-001 a MSG-ALT-HIST-011 |
| **EmittingEvents** | MSG-073 a MSG-078 |
| **Sealing** | MSG-079 a MSG-088 |
| **Notifying** | MSG-089 a MSG-102 |
| **Completed** | MSG-103 a MSG-108 |
| **Failed** | MSG-EXC-001 a MSG-EXC-16 |
| **EventPending** | MSG-EXC-KIZ-008 a MSG-EXC-KIZ-012 |

### 11.2. Cobertura de Estados

| Métrica | Valor |
|---------|-------|
| **Total de estados** | 18 (proceso) + 6 (identificador) = 24 |
| **Estados cubiertos por mensajes** | 24 |
| **% Cobertura** | 100% |

---

## 12. Consideraciones de Concurrencia

### 12.1. Mensajes Paralelos

| Fragmento | Mensajes Paralelos | Sincronización | Duración Total |
|-----------|-------------------|----------------|----------------|
| **F-002** | MSG-044 (SENASA) + MSG-047 (StudBook) + MSG-051 (FEI) | Join tras todos completados | max(2000ms, 2000ms, 2000ms) = 2000ms |
| **F-003** | MSG-066 a MSG-071 (Persistencia ACID) | Join tras todos completados | max(20ms, 20ms, 20ms) = 20ms |
| **F-004** | MSG-074, MSG-076 (Eventos) | Join tras todos completados | max(10ms, 10ms) = 10ms |
| **F-005** | MSG-080 a MSG-084 (Sellado criptográfico) | Join tras todos completados | max(10ms, 5ms, 100ms, 50ms) = 100ms |
| **F-006** | MSG-090 a MSG-101 (Notificaciones) | Join tras todas completadas | max(200ms, 200ms, 2000ms, 2000ms, 2000ms, 500ms) = 2000ms |

### 12.2. Consideraciones de Thread Safety

| Componente | Thread Safety | Estrategia |
|------------|---------------|------------|
| **IdentifierManagementCoordinator** | Stateless | Nuevo por request |
| **AuthenticationValidator** | Stateless + Cache | Thread-safe cache |
| **AuthorizationValidator** | Stateless + Cache | Thread-safe cache |
| **OwnerValidator** | Stateless + Cache | Thread-safe cache |
| **EquinoValidator** | Stateless | Thread-safe |
| **LegalHoldValidator** | Stateless + Cache | Thread-safe cache |
| **FormatValidator** | Stateless | Thread-safe |
| **MicrochipValidator** | Stateless | Thread-safe |
| **UELNValidator** | Stateless | Thread-safe |
| **SENASAValidator** | Stateless + Cache | Thread-safe cache |
| **StudBookValidator** | Stateless + Cache | Thread-safe cache |
| **FEIValidator** | Stateless + Cache | Thread-safe cache |
| **UniquenessChecker** | Stateless + DB | Transaction isolation |
| **DuplicateDetector** | Stateless + UMA-05 | Thread-safe |
| **LinkingManager** | Stateless | Thread-safe |
| **VerifyingManager** | Stateless | Thread-safe |
| **UpdatingManager** | Stateless | Thread-safe |
| **UnlinkingManager** | Stateless | Thread-safe |
| **ReVerifyingManager** | Stateless | Thread-safe |
| **HistoryManager** | Stateless | Thread-safe |
| **PersistenceManager** | Stateful (Transaction) | ACID isolation |
| **EventPublisher** | Stateless + Kafka Producer | Idempotent producer |
| **SealingManager** | Stateless + KIZUSHI | Retry + idempotency |
| **StakeholderNotifier** | Stateless | Thread-safe |
| **JustificationValidator** | Stateless | Thread-safe |
| **VersionManager** | Stateless | Thread-safe |

### 12.3. Manejo de Race Conditions

| Race Condition | Escenario | Mitigación en Sequence Diagram |
|----------------|-----------|-------------------------------|
| **Doble vinculación del mismo identificador** | Dos coordinadores vinculan simultáneamente | Database constraint `UNIQUE(tipo, valor)` + transaction isolation |
| **Doble verificación del mismo identificador** | Dos requests simultáneos | Optimistic locking con `version` field |
| **Doble actualización del mismo identificador** | Dos coordinadores actualizan simultáneamente | Optimistic locking con `version` field |
| **Doble desvinculación del mismo identificador** | Dos coordinadores desvinculan simultáneamente | Optimistic locking + soft delete |
| **Doble re-verificación del mismo identificador** | Job scheduler + request manual simultáneos | Idempotency key + distributed lock |

---

## 13. Consideraciones de Performance

### 13.1. Timings por Mensaje

| Mensaje | p50 | p95 | p99 | SLA |
|---------|-----|-----|-----|-----|
| **MSG-001** | 50ms | 100ms | 200ms | < 200ms |
| **MSG-002** | 100ms | 200ms | 300ms | < 500ms |
| **MSG-003** | 1500ms | 2200ms | 2500ms | < 2500ms |
| **MSG-004 a MSG-007** | 10ms | 40ms | 50ms | < 50ms |
| **MSG-008 a MSG-011** | 20ms | 45ms | 50ms | < 50ms |
| **MSG-012 a MSG-015** | 50ms | 90ms | 100ms | < 100ms |
| **MSG-016 a MSG-021** | 20ms | 25ms | 30ms | < 30ms |
| **MSG-022 a MSG-025** | 50ms | 90ms | 100ms | < 100ms |
| **MSG-026 a MSG-034** | 5ms | 8ms | 10ms | < 10ms |
| **MSG-035 a MSG-038** | 10ms | 18ms | 20ms | < 20ms |
| **MSG-039 a MSG-042** | 250ms | 450ms | 500ms | < 500ms |
| **MSG-043 a MSG-054** | 1500ms | 1800ms | 2000ms | < 2000ms |
| **MSG-055 a MSG-064** | 50ms | 90ms | 100ms | < 100ms |
| **MSG-065 a MSG-072** | 60ms | 75ms | 80ms | < 80ms |
| **MSG-073 a MSG-078** | 10ms | 18ms | 20ms | < 20ms |
| **MSG-079 a MSG-088** | 300ms | 450ms | 500ms | < 500ms |
| **MSG-089 a MSG-102** | 300ms | 450ms | 500ms | < 500ms |
| **MSG-103 a MSG-105** | 5ms | 10ms | 20ms | < 20ms |
| **MSG-106 a MSG-108** | 20ms | 40ms | 50ms | < 50ms async |

### 13.2. Optimizaciones de Performance

| Optimización | Mensajes Afectados | Impacto | Implementación |
|--------------|-------------------|---------|----------------|
| **Cache de autenticación** | MSG-005, MSG-006 | -80% latencia | SHUGO token cache |
| **Cache de propietario** | MSG-013, MSG-014 | -90% latencia | HITO cache |
| **Validaciones regulatorias en paralelo** | MSG-044, MSG-047, MSG-051 | -50% latencia | Fork SENASA + Stud Book + FEI |
| **Cache de validación regulatoria** | MSG-044, MSG-047, MSG-051 | -80% latencia | Redis cache (24h TTL) |
| **Batch inserts** | MSG-066 a MSG-071 | -40% latencia | Múltiples INSERTs en una query |
| **Emisión asíncrona** | MSG-074, MSG-076 | No bloquea | Kafka producer async |
| **Sellado asíncrono** | MSG-079 a MSG-088 | No bloquea | Buffer + retry |
| **Notificaciones asíncronas** | MSG-090 a MSG-101 | No bloquea | NOTIFY event-driven |
| **Circuit breakers** | MSG-044, MSG-047, MSG-051 | Previene cascading failures | Resilience4j |
| **Re-verificación en batch** | MSG-ALT-RVP-004 a MSG-ALT-RVP-023 | -60% latencia | Process multiple identifiers in batch |

### 13.3. Bottlenecks Identificados

| Bottleneck | Mensajes | Causa | Mitigación | Owner |
|------------|----------|-------|------------|-------|
| **Verificación SENASA/Stud Book/FEI** | MSG-044, MSG-047, MSG-051 | APIs externas lentas | Circuit breaker + fallback local | Integration Lead |
| **Detección de duplicados fuzzy** | MSG-040, MSG-041 | ML processing | Async + caching | ML Engineer |
| **Sellado PQC** | MSG-082 | ML-DSA-65 es lento | Async sealing + buffer | Crypto Lead |
| **Notificaciones regulatorias** | MSG-094, MSG-096, MSG-098 | APIs externas lentas | Async + retry | Integration Lead |
| **Transacción ACID compleja** | MSG-066 a MSG-071 | Múltiples operaciones | Batch inserts + optimistic locking | DBA Lead |
| **Re-verificación periódica** | MSG-ALT-RVP-004 a MSG-ALT-RVP-023 | Job scheduler | Distributed scheduler | SRE Lead |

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
| **MSG-023** | mTLS, ZKP validation | Spoofing, tampering |
| **MSG-028** | Input validation, format check | Injection, tampering |
| **MSG-036** | Database constraints, parameterized queries | SQL injection, tampering |
| **MSG-040** | Event-driven, mTLS | Spoofing, tampering |
| **MSG-044** | API key, HTTPS, circuit breaker | Spoofing, DoS |
| **MSG-047** | API key, HTTPS, circuit breaker | Spoofing, DoS |
| **MSG-051** | API key, HTTPS, circuit breaker | Spoofing, DoS |
| **MSG-056** | Entity creation with validation | Tampering |
| **MSG-061** | Optimistic locking, version check | Tampering |
| **MSG-066** | ACID transaction, encryption at rest | Tampering |
| **MSG-074** | Idempotency key, at-least-once delivery | Repudiation |
| **MSG-081** | Ed25519 signature | Repudiation |
| **MSG-082** | ML-DSA-65 signature | Repudiation |
| **MSG-086** | WORM storage, LTV archive | Tampering, repudiation |
| **MSG-094** | API key, HTTPS | Spoofing |
| **MSG-096** | API key, HTTPS | Spoofing |
| **MSG-098** | API key, HTTPS | Spoofing |

### 14.2. Privacidad por Mensaje

| Mensaje | Datos Personales | Nivel de Sensibilidad | Controles de Privacidad |
|---------|------------------|----------------------|------------------------|
| **MSG-002** | Datos del identificador, actor | 🟠 Restringido | Encryption in transit, input validation |
| **MSG-013** | Actor metadata | 🟡 Confidencial | Token encryption, minimal disclosure |
| **MSG-017** | Todos los datos del equino | 🟠 Restringido | Encryption at rest, access control |
| **MSG-023** | Legal Hold metadata | 🔴 Crítico | ZKP proof, access control |
| **MSG-028** | Valor del identificador | 🟠 Restringido | Hash in logs, minimal disclosure |
| **MSG-036** | Valor del identificador | 🟠 Restringido | Hash in logs, minimal disclosure |
| **MSG-040** | Datos para detección de duplicados | 🟠 Restringido | Encryption, access control |
| **MSG-044** | Microchip | 🟠 Restringido | Hash in logs, minimal disclosure |
| **MSG-047** | UELN | 🟢 Público | Public data, no special controls |
| **MSG-051** | Registro FEI | 🟢 Público | Public data, no special controls |
| **MSG-066** | Todos los datos del equino | 🟠 Restringido | Encryption at rest, access control |
| **MSG-074** | Evento IdentificadorVinculado | 🟠 Restringido | PII masking in logs |
| **MSG-086** | Evento sellado | 🔴 Crítico | PQC signatures, WORM storage |
| **MSG-094** | Microchip + identificador_id | 🟠 Restringido | Encryption, minimal disclosure |
| **MSG-096** | UELN + identificador_id | 🟢 Público | Public data, no special controls |
| **MSG-098** | Registro FEI + identificador_id | 🟢 Público | Public data, no special controls |

### 14.3. Controles de Seguridad Transversales

| Control | Implementación | Mensajes Afectados |
|---------|----------------|-------------------|
| **Autenticación** | OAuth 2.0 + MFA | MSG-004 a MSG-007 |
| **Autorización** | RBAC + ABAC + ReBAC | MSG-008 a MSG-011 |
| **Cifrado en tránsito** | TLS 1.3 + mTLS | MSG-002, MSG-005, MSG-009, MSG-013, MSG-023, MSG-044, MSG-047, MSG-051, MSG-094, MSG-096, MSG-098 |
| **Cifrado en reposo** | AES-256-GCM | MSG-066 a MSG-071 |
| **Firma PQC** | Ed25519 + ML-DSA-65 | MSG-081, MSG-082 |
| **Audit trail** | KIZUSHI WORM | MSG-086, MSG-107 |
| **Rate limiting** | Per tenant + endpoint | MSG-002 |
| **Input validation** | JSON Schema + custom | MSG-026, MSG-028 |
| **Output sanitization** | PII masking | MSG-100, MSG-101 |
| **Secret management** | KMS + HSM | MSG-081, MSG-082 |
| **Mass assignment prevention** | DTOs estrictos | MSG-002 |
| **BOLA prevention** | RLS + tenant validation | MSG-017, MSG-036 |
| **Optimistic locking** | Version field | MSG-061 |
| **Append-only enforcement** | Triggers en BD | MSG-058, MSG-070 |
| **Regulatory compliance** | ISO 11784/11785, UELN, SENASA, FEI | MSG-028, MSG-031, MSG-044, MSG-047, MSG-051, MSG-094, MSG-096, MSG-098 |

---

## 15. Consideraciones Regulatorias y de Compliance

### 15.1. Mensajes con Implicaciones Regulatorias

| Mensaje | Regulación | Requisito | Implementación |
|---------|-----------|-----------|----------------|
| **MSG-028** | ISO 11784/11785 | Formato de microchip (15 dígitos + checksum Luhn) | MicrochipValidator |
| **MSG-031** | UELN Standard | Formato de UELN (15 chars) | UELNValidator |
| **MSG-044** | SENASA Res. 211/2019 | Validación oficial de microchip | SENASA API call |
| **MSG-047** | UELN Standard | Validación oficial de UELN | Stud Book API call |
| **MSG-051** | FEI Regulations | Validación oficial de registro FEI | FEI API call |
| **MSG-058, MSG-070** | ISO 27001 A.12, SOC 2 | Audit trail inmutable | Append-only triggers |
| **MSG-082** | NIST FIPS 204 | Firma PQC (ML-DSA-65) | KIZUSHI |
| **MSG-083** | RFC 3161 | Timestamp de TSA | TSA Provider |
| **MSG-085** | RFC 3126 | LTV Archive | KIZUSHI |
| **MSG-086** | RFC 3126 | WORM storage | S3 Object Lock |
| **MSG-094** | SENASA Res. 211/2019 | Notificación de vinculación | SENASA API call |
| **MSG-096** | UELN Standard | Notificación de vinculación | Stud Book API call |
| **MSG-098** | FEI Regulations | Notificación de vinculación | FEI API call |

### 15.2. Compliance Checklist por Mensaje

| Mensaje | ISO 11784/11785 | UELN | SENASA | FEI | GDPR | RFC 3126 | RFC 3161 | ISO 27001 | SOC 2 |
|---------|:---------------:|:----:|:------:|:---:|:----:|:--------:|:--------:|:---------:|:-----:|
| **MSG-028** | ✅ | — | — | — | — | — | — | ✅ | ✅ |
| **MSG-031** | — | ✅ | — | — | — | — | — | ✅ | ✅ |
| **MSG-044** | — | — | ✅ | — | — | — | — | ✅ | ✅ |
| **MSG-047** | — | ✅ | — | — | — | — | — | ✅ | ✅ |
| **MSG-051** | — | — | — | ✅ | — | — | — | ✅ | ✅ |
| **MSG-058** | — | — | — | — | ✅ | — | — | ✅ | ✅ |
| **MSG-070** | — | — | — | — | ✅ | — | — | ✅ | ✅ |
| **MSG-082** | — | — | — | — | — | ✅ | — | ✅ | ✅ |
| **MSG-083** | — | — | — | — | — | — | ✅ | ✅ | ✅ |
| **MSG-085** | — | — | — | — | — | ✅ | — | ✅ | ✅ |
| **MSG-086** | — | — | — | — | — | ✅ | ✅ | ✅ | ✅ |
| **MSG-094** | — | — | ✅ | — | — | — | — | ✅ | ✅ |
| **MSG-096** | — | ✅ | — | — | — | — | — | ✅ | ✅ |
| **MSG-098** | — | — | — | ✅ | — | — | — | ✅ | ✅ |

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

| Mensaje | RFs | RNFs | Reglas | APIs | Eventos | Tests |
|---------|-----|------|--------|------|---------|-------|
| **MSG-001 a MSG-003** | RF-001, RF-058 | RNF-001, RNF-042 | — | POST /v1/equinos/{id}/identificadores | — | UMA-04-T-E-01 |
| **MSG-004 a MSG-007** | RF-029 | RNF-029 | — | SHUGO KAGI | — | UMA-04-T-S-01 |
| **MSG-008 a MSG-011** | RF-004 | RNF-030 | — | SHUGO TORII | — | UMA-04-T-S-02 |
| **MSG-012 a MSG-015** | RF-005 | RNF-030 | — | HITO | — | UMA-04-T-I-01 |
| **MSG-016 a MSG-021** | RF-003 | RNF-031 | BR-UMA-019 | POST /v1/equinos/{id}/identificadores | — | UMA-04-T-U-01 |
| **MSG-022 a MSG-025** | RF-009 | RNF-034 | BR-UMA-040 | HITO/HOUSHI | — | UMA-04-T-S-03 |
| **MSG-026 a MSG-034** | RF-009 a RF-015 | RNF-031 | BR-UMA-021 | POST /v1/equinos/{id}/identificadores | — | UMA-04-T-U-02 |
| **MSG-035 a MSG-038** | RF-004 | RNF-017 | BR-UMA-022 | — | — | UMA-04-T-I-02 |
| **MSG-039 a MSG-042** | RF-071 a RF-073 | RNF-017 | BR-UMA-053 a BR-055 | UMA-05 | — | UMA-04-T-I-03 |
| **MSG-043 a MSG-054** | RF-005, RF-016 a RF-019 | RNF-017, RNF-018 | SENASA Res. 211/2019, UELN, FEI | SENASA, Stud Book, FEI | — | UMA-04-T-I-04, I-05, I-06 |
| **MSG-055 a MSG-064** | RF-001, RF-031, RF-004 | RNF-032, RNF-040 | BR-UMA-019, BR-043 | — | IdentificadorVinculado | UMA-04-T-I-07 |
| **MSG-065 a MSG-072** | RF-032 | RNF-014, RNF-032 | — | — | — | UMA-04-T-I-08 |
| **MSG-073 a MSG-078** | RF-035 a RF-044 | RNF-018 | — | Kafka | IdentificadorVinculado, Verificado | UMA-04-T-I-09 |
| **MSG-079 a MSG-088** | RF-045 a RF-051 | RNF-067 | — | KIZUSHI | EventSealed | UMA-04-T-I-10 |
| **MSG-089 a MSG-102** | RF-052 a RF-057 | RNF-019 | SENASA Res. 211/2019 | NOTIFY, SENASA, Stud Book, FEI, OMOTE | — | UMA-04-T-I-11 |
| **MSG-103 a MSG-105** | RF-058 a RF-062 | RNF-001 a RNF-003 | — | POST /v1/equinos/{id}/identificadores | — | UMA-04-T-E-01 |
| **MSG-106 a MSG-108** | POST-07, POST-08 | RNF-056, RNF-034 | — | — | — | UMA-04-T-P-01, UMA-04-T-S-04 |

---

## 17. ADRs del Diagrama

### 17.1. ADR-SD-UC04-001: Orchestrator Pattern con IdentifierManagementCoordinator

- **Estado**: ✅ Accepted
- **Contexto:** El flujo de gestión de identificadores tiene múltiples operaciones CRUD con dependencias complejas, incluyendo validaciones regulatorias, re-verificaciones y desvinculaciones seguras.
- **Decisión:** Usar IdentifierManagementCoordinator como orchestrator central que coordina todas las operaciones CRUD.
- **Consecuencias:**
  - ✅ Control centralizado del flujo
  - ✅ Fácil debugging y monitoring
  - ✅ Manejo de fallos consistente
  - ⚠️ Single point of failure (mitigado con HA)
  - ⚠️ Coordinator puede volverse complejo
  - ⚠️ Requiere mantenimiento del coordinator

### 17.2. ADR-SD-UC04-002: Separación de Validators en Controls Independientes

- **Estado**: ✅ Accepted
- **Contexto:** Las validaciones de formato, unicidad, regulatorias y de justificación son responsabilidades distintas con diferentes SLAs y requisitos regulatorios.
- **Decisión:** Separar en múltiples Validators independientes (FormatValidator, MicrochipValidator, UELNValidator, SENASAValidator, StudBookValidator, FEIValidator, UniquenessChecker, JustificationValidator) en lugar de un solo Validator.
- **Consecuencias:**
  - ✅ Single Responsibility Principle
  - ✅ Testing independiente
  - ✅ Reutilización en otros UCs
  - ✅ Cumplimiento regulatorio explícito
  - ⚠️ Más componentes que mantener
  - ⚠️ Overhead de coordinación
  - ⚠️ Posible duplicación de código

### 17.3. ADR-SD-UC04-003: Managers Separados para Cada Operación CRUD

- **Estado**: ✅ Accepted
- **Contexto:** Las operaciones CRUD (Linking, Verifying, Updating, Unlinking, ReVerifying) tienen responsabilidades y validaciones distintas.
- **Decisión:** Modelar cada operación CRUD como un Manager separado (LinkingManager, VerifyingManager, UpdatingManager, UnlinkingManager, ReVerifyingManager).
- **Consecuencias:**
  - ✅ Separación de responsabilidades
  - ✅ Cada operación puede evolucionar independientemente
  - ✅ Fácil reemplazo de estrategias
  - ⚠️ Más componentes que mantener
  - ⚠️ Overhead de coordinación
  - ⚠️ Necesita documentación clara de responsabilidades

### 17.4. ADR-SD-UC04-004: Fragmentos Par (par) para Validaciones Regulatorias en Paralelo

- **Estado**: ✅ Accepted
- **Contexto:** Las validaciones con SENASA, Stud Book y FEI son independientes y pueden ejecutarse en paralelo para reducir latencia.
- **Decisión:** Usar fragmento `par` para modelar concurrencia explícita en validaciones regulatorias.
- **Consecuencias:**
  - ✅ Reduce latencia total (-50% en validaciones regulatorias)
  - ✅ Modelo fiel a la implementación
  - ✅ Identifica oportunidades de optimización
  - ⚠️ Complejidad de sincronización
  - ⚠️ Requiere manejo de fallos parciales
  - ⚠️ Necesita join conditions claras

### 17.5. ADR-SD-UC04-005: Fragmento Critical para Transacción ACID Compleja

- **Estado**: ✅ Accepted
- **Contexto:** La persistencia de Identificador + HistorialIdentificadores + Version debe ser atómica.
- **Decisión:** Usar fragmento `critical` para modelar transacción ACID en el diagrama de secuencia.
- **Consecuencias:**
  - ✅ Consistencia fuerte garantizada
  - ✅ Rollback automático en fallo
  - ✅ Modelo fiel a la implementación
  - ⚠️ Bloqueo de recursos durante transacción
  - ⚠️ Posible deadlock en alta concurrencia
  - ⚠️ Requiere isolation level adecuado

### 17.6. ADR-SD-UC04-006: Fragmentos Opt para Notificaciones Regulatorias Condicionales

- **Estado**: ✅ Accepted
- **Contexto:** Las notificaciones a SENASA, Stud Book y FEI son condicionales (solo si hay microchip, UELN o registro FEI respectivamente).
- **Decisión:** Usar fragmento `opt` para modelar comportamiento condicional en notificaciones regulatorias.
- **Consecuencias:**
  - ✅ Claridad sobre comportamiento condicional
  - ✅ Fácil identificación de paths condicionales
  - ✅ Modelo fiel a la implementación
  - ⚠️ Complejidad de diagrama
  - ⚠️ Requiere testing de ambos paths
  - ⚠️ Necesita documentación clara de condiciones

### 17.7. ADR-SD-UC04-007: Fragmentos Loop para Re-verificación Periódica en Batch

- **Estado**: ✅ Accepted
- **Contexto:** La re-verificación periódica procesa múltiples identificadores en batch cada 12 meses.
- **Decisión:** Usar fragmento `loop` para modelar procesamiento batch en re-verificación periódica.
- **Consecuencias:**
  - ✅ Claridad sobre procesamiento batch
  - ✅ Fácil identificación de iteraciones
  - ✅ Modelo fiel a la implementación
  - ⚠️ Complejidad de diagrama
  - ⚠️ Requiere manejo de fallos parciales
  - ⚠️ Necesita logging de cada iteración

### 17.8. ADR-SD-UC04-008: Timings y SLAs Anotados en Cada Mensaje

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

### 17.9. ADR-SD-UC04-009: Fallback Graceful para APIs Regulatorias

- **Estado**: ✅ Accepted
- **Contexto:** Las APIs de SENASA, Stud Book y FEI pueden fallar o tener latencia alta, pero la gestión de identificadores no debe bloquearse.
- **Decisión:** Modelar fallback graceful como fragmento `alt` en el diagrama de secuencia, con flag `pending_verification` si la API falla.
- **Consecuencias:**
  - ✅ Cumplimiento regulatorio cuando APIs disponibles
  - ✅ Resiliencia ante fallos de APIs externas
  - ✅ Gestión no bloqueada
  - ⚠️ Posible gestión sin validación oficial completa
  - ⚠️ Requiere job de reconciliación
  - ⚠️ Necesita circuit breakers

### 17.10. ADR-SD-UC04-010: Desvinculación Segura con Validaciones Estrictas

- **Estado**: ✅ Accepted
- **Contexto:** La desvinculación de identificadores es una operación crítica que puede afectar la identidad del equino.
- **Decisión:** Modelar desvinculación como secuencia con validaciones estrictas: no único ID verificado, justificación obligatoria, soft delete.
- **Consecuencias:**
  - ✅ Prevención de desvinculaciones accidentales
  - ✅ Audit trail de justificaciones
  - ✅ Integridad de identidad mantenida
  - ⚠️ Fricción adicional para usuarios
  - ⚠️ Requiere validación compleja
  - ⚠️ Necesita proceso de apelación

---

## 18. Riesgos Específicos

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-SD-UC04-001** | Mensaje síncrono bloquea respuesta | 3 | 4 | 12 | Async para operaciones no críticas | Architect |
| **RISK-SD-UC04-002** | Fragmento par no sincroniza correctamente | 2 | 4 | 8 | Join conditions explícitas + tests | Tech Lead |
| **RISK-SD-UC04-003** | Timings desactualizados vs. realidad | 3 | 3 | 9 | Automated benchmarks en CI/CD | SRE Lead |
| **RISK-SD-UC04-004** | Mensaje asíncrono se pierde | 2 | 4 | 8 | At-least-once delivery + DLQ | Integration Lead |
| **RISK-SD-UC04-005** | Transacción ACID falla parcialmente | 2 | 5 | 10 | Rollback automático + retry | DBA Lead |
| **RISK-SD-UC04-006** | SENASA/Stud Book/FEI APIs caen durante verificación | 3 | 4 | 12 | Circuit breakers + fallbacks + reconciliation job | Integration Lead |
| **RISK-SD-UC04-007** | Re-verificación periódica falla | 3 | 3 | 9 | Retry + alerting + manual fallback | SRE Lead |
| **RISK-SD-UC04-008** | Desvinculación insegura por bug | 2 | 5 | 10 | Testing exhaustivo + validation layers | QA Lead |
| **RISK-SD-UC04-009** | Historial de identificadores se corrompe | 1 | 5 | 5 | Append-only triggers + backup inmutable | DBA Lead |
| **RISK-SD-UC04-010** | Race condition en gestión concurrente | 2 | 4 | 8 | Optimistic locking + unique constraints | Architect |

---

## 19. Evolución hacia el Final Class Design

### 19.1. Mapeo de Lifelines a Clases

| Lifeline | Clase en Final Class Design | Método |
|----------|----------------------------|--------|
| **IdentifierManagementCoordinator** | `IdentifierManagementCoordinatorService` | `vincularIdentificador()`, `verificarIdentificador()`, `actualizarIdentificador()`, `desvincularIdentificador()`, `solicitarReVerificacion()`, `consultarHistorial()` |
| **AuthenticationValidator** | `AuthenticationValidatorService` | `validateToken(token)` |
| **AuthorizationValidator** | `AuthorizationValidatorService` | `checkPermission(claims, action)` |
| **OwnerValidator** | `OwnerValidatorService` | `validateOwner(actorDID, equinoId)` |
| **EquinoValidator** | `EquinoValidatorService` | `validateEquino(equinoId)` |
| **LegalHoldValidator** | `LegalHoldValidatorService` | `validateLegalHold(equino)` |
| **FormatValidator** | `FormatValidatorService` | `validateFormat(tipo, valor)` |
| **MicrochipValidator** | `MicrochipValidatorService` | `validate(microchip)` |
| **UELNValidator** | `UELNValidatorService` | `validate(ueln)` |
| **SENASAValidator** | `SENASAValidatorService` | `validateMicrochip(microchip)` |
| **StudBookValidator** | `StudBookValidatorService` | `validateUELN(ueln)` |
| **FEIValidator** | `FEIValidatorService` | `validateRegistroFEI(registro)` |
| **UniquenessChecker** | `UniquenessCheckerService` | `checkUniqueness(tipo, valor)` |
| **DuplicateDetector** | `DuplicateDetectorService` | `detectDuplicates(tipo, valor)` |
| **LinkingManager** | `LinkingManagerService` | `linkIdentifier(equino, command)` |
| **VerifyingManager** | `VerifyingManagerService` | `verifyIdentifier(identificador, organismo)` |
| **UpdatingManager** | `UpdatingManagerService` | `updateIdentifier(identificador, command)` |
| **UnlinkingManager** | `UnlinkingManagerService` | `unlinkIdentifier(identificador, justificacion)` |
| **ReVerifyingManager** | `ReVerifyingManagerService` | `schedulePeriodicReVerification()`, `executePeriodicReVerification()`, `requestOnDemandReVerification()`, `processReVerificationResult()` |
| **HistoryManager** | `HistoryManagerService` | `recordChange()`, `queryHistory()`, `exportHistory()` |
| **PersistenceManager** | `IdentificadorRepository` | `save(identificador)`, `findById()`, `findByTipoYValor()` |
| **EventPublisher** | `EventPublisherService` | `publishEvent(event)` |
| **SealingManager** | `SealingManagerService` | `sealEvent(event)` |
| **StakeholderNotifier** | `StakeholderNotifierService` | `notifyStakeholders(identificador)` |
| **JustificationValidator** | `JustificationValidatorService` | `validate(justificacion)` |
| **VersionManager** | `VersionManagerService` | `incrementVersion(entity)`, `checkVersion(entity, dbVersion)` |
| **Equino** | `Equino` (Entity) | `load()`, `vincularIdentificador()`, `verificarIdentificador()`, `actualizarIdentificador()`, `desvincularIdentificador()`, `solicitarReVerificacion()`, `procesarReVerificacion()`, `consultarHistorial()` |
| **Identificador** | `Identificador` (Entity) | `crear()`, `verificar()`, `actualizar()`, `desvincular()`, `esVerificado()`, `estaPendiente()`, `haFallado()`, `requiereReVerificacion()` |
| **HistorialIdentificadores** | `HistorialIdentificadores` (Entity) | `crear()`, `esInmutable()` |
| **OrganismoCertificador** | `OrganismoCertificador` (Entity) | `crear()`, `verificarIdentificador()`, `estaDisponible()` |
| **AlertaReVerificacion** | `AlertaReVerificacion` (Entity) | `crear()`, `ejecutar()`, `reprogramar()`, `cancelar()` |
| **SolicitudReVerificacion** | `SolicitudReVerificacion` (Entity) | `crear()`, `procesar()` |

### 19.2. Mapeo de Mensajes a Métodos

| Mensaje | Método en Clase | Parámetros | Retorno |
|---------|----------------|-----------|---------|
| **MSG-003** | `vincularIdentificador(equinoId, command)` | UUID, VincularIdentificadorCommand | Result<IdentificadorResponse> |
| **MSG-004** | `validateToken(token)` | token: string | Result<Claims> |
| **MSG-008** | `checkPermission(claims, action)` | claims: Claims, action: string | Result<boolean> |
| **MSG-012** | `validateOwner(actorDID, equinoId)` | actorDID: DID, equinoId: UUID | Result<void> |
| **MSG-016** | `validateEquino(equinoId)` | equinoId: UUID | Result<void> |
| **MSG-022** | `validateLegalHold(equino)` | equino: Equino | Result<void> |
| **MSG-026** | `validateFormat(tipo, valor)` | tipo: TipoIdentificador, valor: string | Result<void> |
| **MSG-035** | `checkUniqueness(tipo, valor)` | tipo: TipoIdentificador, valor: string | Result<void> |
| **MSG-039** | `detectDuplicates(tipo, valor)` | tipo: TipoIdentificador, valor: string | Result<DeteccionDuplicadosResponse> |
| **MSG-043** | `validateMicrochip(microchip)` | microchip: Microchip | Result<void> |
| **MSG-046** | `validateUELN(ueln)` | ueln: UELN | Result<void> |
| **MSG-050** | `validateRegistroFEI(registro)` | registro: RegistroFEI | Result<void> |
| **MSG-055** | `linkIdentifier(equino, command)` | equino: Equino, command: VincularIdentificadorCommand | Result<Identificador> |
| **MSG-065** | `persistData(equino, identificador)` | equino: Equino, identificador: Identificador | Result<void> |
| **MSG-073** | `publishEvents(identificador)` | identificador: Identificador | Result<void> |
| **MSG-079** | `sealEvents(events)` | events: DomainEvent[] | Result<LTVArchive[]> |
| **MSG-089** | `notifyStakeholders(identificador)` | identificador: Identificador | Result<void> |

### 19.3. Consideraciones de Diseño

| Aspecto | Consideración | Impacto en Class Design |
|---------|---------------|------------------------|
| **Stateless Controls** | Todos los Controls son stateless | Singleton scope, thread-safe |
| **Aggregate Root** | Equino es Aggregate Root | Transacciones pasan por Equino |
| **Value Objects** | TipoIdentificador, EstadoVerificacion, Microchip, UELN, etc. son inmutables | Immutable classes, equality by value |
| **Domain Events** | IdentificadorVinculado, Verificado, Actualizado, Desvinculado, ReVerificado | Event sourcing pattern |
| **Repository Pattern** | PersistenceManager usa Repository | Interface + implementation |
| **Service Layer** | Controls son services | @Service annotation, transactional |
| **Dependency Injection** | Controls injected en Coordinator | Constructor injection |
| **Error Handling** | Result pattern para errores | Result<T, E> type |
| **Regulatory Compliance** | Validators específicos para SENASA/Stud Book/FEI | Circuit breakers + fallbacks |
| **CRUD Operations** | Managers separados para cada operación | LinkingManager, VerifyingManager, UpdatingManager, UnlinkingManager, ReVerifyingManager |
| **Append-Only Integrity** | HistoryManager con triggers de prevención | Inmutabilidad garantizada |
| **Optimistic Locking** | VersionManager con campo version | Prevención de race conditions |
| **Safe Unlinking** | UnlinkingManager con validaciones estrictas | No único ID verificado + justificación obligatoria |

---

## 20. Referencias Cruzadas

### 20.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-04) | Requisitos que los mensajes deben satisfacer |
| `02_Use_Case_Diagram.md` (UMA-04) | Actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-04) | Actividades mapeadas a mensajes |
| `04_Initial_Domain_Model.md` (UMA-04) | Entidades que intercambian mensajes |
| `05_State_Machine_Diagram.md` (UMA-04) | Estados gestionados por mensajes |
| `06_Robustness_Diagram.md` (UMA-04) | Componentes BCE como lifelines |
| `01_Requirements_Specification.md` (UMA-03) | Predecesor: equino debe estar en estado Activo |
| `08_Final_Class_Design.md` | Evoluciona a diseño final de clases |
| `10_UC_Specific_Data_Model.md` | Modelo de datos específico |
| `13_Test_Strategy_and_Acceptance.md` | Tests de mensajes |
| `14_Traceability_Matrix.md` | Trazabilidad completa |

### 20.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `09_Cryptographic_Standards.md` | PQC + LTV en MSG-081, MSG-082, MSG-086 |
| `10_AI_Ethics_Standards.md` | ML en DuplicateDetector |
| `11_Privacy_Framework.md` | Privacidad en mensajes |
| `Security_Threat_Model.md` | Amenazas STRIDE |
| `Compliance_Framework.md` | Marco regulatorio (ISO 11784/11785, UELN, SENASA, FEI) |

### 20.3. Estándares Externos

| Estándar | Organización | URL | Aplicación |
|----------|--------------|-----|------------|
| **UML 2.5** | OMG | https://www.omg.org/spec/UML/ | Notación de diagramas |
| **ISO/IEC/IEEE 29148** | ISO | https://www.iso.org/standard/72083.html | Requirements engineering |
| **RFC 2119** | IETF | https://tools.ietf.org/html/rfc2119 | MUST/SHOULD/MAY |
| **CloudEvents** | CNCF | https://cloudevents.io/ | Formato de eventos |
| **OpenAPI 3.0** | OpenAPI | https://www.openapis.org/ | API contracts |
| **ISO 11784/11785** | ISO | https://www.iso.org/standard/16416.html | Microchips de animales |
| **UELN** | WAHO | https://www.waho.org/ | Número de vida universal |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Identificación equina |
| **FEI Regulations** | FEI | https://inside.fei.org/ | Competiciones ecuestres |
| **GDPR** | UE | https://gdpr.eu/ | Protección de datos |
| **RFC 3126** | IETF | https://tools.ietf.org/html/rfc3126 | Long-Term Validation |
| **RFC 3161** | IETF | https://tools.ietf.org/html/rfc3161 | Timestamps |
| **ISO 27001** | ISO | https://www.iso.org/standard/27001 | Gestión de seguridad |
| **SOC 2 Type II** | AICPA | https://www.aicpa.org/ | Controles de seguridad |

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
| 1.0 | 2026-12-16 | Gastón Ruiz | Creación inicial del Sequence Diagram con 6 diagramas principales (uno por cada operación CRUD), 6 diagramas de flujos alternativos, 16 diagramas de flujos de excepción, 150+ mensajes documentados, 30 fragmentos de interacción, 55+ lifelines, descripción detallada de mensajes, 3 matrices de trazabilidad, consideraciones de concurrencia/performance/seguridad/privacidad/regulatorias, 10 ADRs y 10 riesgos |

---

## 22. Anexos

- **Anexo A:** Diagrama de Secuencia Principal (Vinculación) en PlantUML (source code)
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
- **Anexo P:** ISO 11784/11785 - Microchips de Animales
- **Anexo Q:** UELN Standard (WAHO)
- **Anexo R:** SENASA Resolución 211/2019 - Identificación Equina
- **Anexo S:** FEI Regulations
- **Anexo T:** GDPR - Protección de Datos
- **Anexo U:** RFC 3126 - Long-Term Validation
- **Anexo V:** RFC 3161 - Timestamps

---

<div align="center">
<i>馬 — "Caballo" — El diagrama de secuencia como corazón dinámico de la gestión de identificadores en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-04 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🔄 Este documento contiene el diagrama de secuencia del UC UMA-04. Acceso obligatorio para Domain Architects, Tech Leads, Legal Counsel, Compliance Officers y desarrolladores.</i>
</div>