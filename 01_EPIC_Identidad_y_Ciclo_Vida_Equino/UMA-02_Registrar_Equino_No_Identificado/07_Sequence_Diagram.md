# 07_Sequence_Diagram — Diagrama de Secuencia del UC UMA-02: Registrar Equino No Identificado (NN)

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-02 — Registrar Equino No Identificado (NN)  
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
- [15. Consideraciones Offline-First (KIDŌ)](#15-consideraciones-offline-first-kidō)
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

Este **Sequence Diagram** modela formalmente las **interacciones dinámicas entre objetos** del caso de uso **UMA-02: Registrar Equino No Identificado (NN)** a lo largo del tiempo, utilizando el estándar **UML 2.5**. Documenta los **mensajes síncronos y asíncronos**, los **fragmentos de interacción** (alt, loop, par, break, critical, opt), los **timelines de performance** y las **secuencias de mensajes** para todos los flujos principales, alternativos y de excepción, con énfasis en las particularidades de este UC: **foto obligatoria con EXIF sanitization**, **ubicación generalizada**, **DID provisional**, **código de caso NN**, **deadline de regularización con 4 alertas escalonadas**, **offline-first con KIDŌ**, y **vinculación opcional con denuncias**.

### 1.2. Propósito

1. **Visualizar interacciones dinámicas**: Mostrar cómo los 62 componentes BCE interactúan en el tiempo
2. **Documentar mensajes**: Especificar nombre, parámetros, retorno y tipo (sync/async) de cada mensaje
3. **Modelar fragmentos de interacción**: alt (alternativas), loop (bucles), par (paralelo), break (excepción), critical (región crítica), opt (opcional)
4. **Validar arquitectura**: Verificar que los componentes del Robustness Diagram pueden cumplir todos los flujos
5. **Servir de base**: Para el diseño final de clases y la implementación
6. **Facilitar trazabilidad**: Mapear mensajes a requisitos, actividades y estados
7. **Identificar bottlenecks**: Puntos de alta latencia o complejidad
8. **Documentar concurrencia**: Mensajes paralelos y sincronización
9. **Especificar performance**: Timings y SLAs por mensaje
10. **Servir como contrato**: Entre frontend, backend y sistemas externos

### 1.3. Alcance

Este documento cubre:

- ✅ **1 diagrama de secuencia principal** (Happy Path) con ~85+ mensajes
- ✅ **6 diagramas de secuencia de flujos alternativos** (offline, denuncia, condición crítica, idempotency, dry-run, múltiples fotos)
- ✅ **22 diagramas de secuencia de flujos de excepción**
- ✅ **85+ mensajes** documentados con nombre, parámetros, retorno y tipo
- ✅ **20 fragmentos de interacción** (alt, loop, par, break, critical, opt)
- ✅ **33 lifelines** (actores, boundaries, controls, entities, sistemas externos)
- ✅ **3 matrices de trazabilidad** (mensajes vs. requisitos, actividades, estados)
- ✅ **Consideraciones de concurrencia** con mensajes paralelos
- ✅ **Consideraciones de performance** con timings por mensaje
- ✅ **Consideraciones de seguridad y privacidad** por mensaje
- ✅ **Consideraciones offline-first** con KIDŌ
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

| Elemento | Notación UML | Uso en UC02 |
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
| **Lifeline Actor** | `:ActorName` | `:Rescatista` |
| **Lifeline Boundary** | `:BoundaryName` | `:MobileApp` |
| **Lifeline Control** | `:ControlName` | `:RegistrationCoordinator` |
| **Lifeline Entity** | `:EntityName` | `:EquinoNN` |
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
| **SD11** | **Offline-Aware** | Flujos offline modelados explícitamente |
| **SD12** | **Privacy-Aware** | Mensajes de privacidad documentados |

---

## 3. Principios de Diseño del Diagrama de Secuencia

### 3.1. Reglas de Construcción

| Regla | Descripción | Aplicación en UC02 |
|-------|-------------|-------------------|
| **R1** | Cada mensaje debe tener nombre único | MSG-001 a MSG-085+ |
| **R2** | Mensajes síncronos deben tener respuesta | validateToken → claims |
| **R3** | Mensajes asíncronos no tienen respuesta | publishEvent |
| **R4** | Fragmentos deben tener condiciones claras | [token válido] |
| **R5** | Lifelines deben representar componentes reales | MobileApp, API, Controls |
| **R6** | Activation bars deben mostrar duración | {< 50ms} |
| **R7** | Self messages para lógica interna | coordinator.validate() |
| **R8** | Create/Destroy para ciclo de vida | new EquinoNN(), destroy session |
| **R9** | Notes para contexto adicional | SLA, RF, RNF references |
| **R10** | Constraints para timing | {< 800ms total} |

### 3.2. Paleta de Colores (Semántica)

| Color | Tipo de Lifeline | Uso |
|-------|------------------|-----|
| **🔵 Azul** | Actor Primario | Rescatista, Coordinador, Veterinario |
| **🟢 Verde** | Boundary | MobileApp, WebForm, API Endpoint |
| **🟠 Naranja** | Control | RegistrationCoordinator, Validators |
| **🟣 Morado** | Entity | EquinoNN, FotoReseña, UbicacionGeneralizada |
| **⚫ Negro** | Sistema Externo | SHUGO, KIZUSHI, SENASA |
| **🔴 Rojo** | Mensaje de Error | Excepciones, fallos |
| **🟡 Amarillo** | Mensaje Asíncrono | Events, notifications |
| **🟤 Marrón** | Offline Component | KIDŌ, SQLCipher |

### 3.3. Anotaciones de Performance

Cada mensaje crítico incluye:

```
MSG-XXX: methodName(param): returnType
{SLA: <Xms} {p50: Yms} {p95: Zms}
[RF-XXX] [RNF-XXX] [OFFLINE: yes/no]
```

**Ejemplo:**

```
MSG-015: validateToken(token): Claims
{SLA: <50ms} {p50: 10ms} {p95: 40ms}
[RF-056] [RNF-031] [OFFLINE: no]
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

title Proceso de Diseno — Posicion del Sequence Diagram (疾風)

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
| **Rescatista** | `:Rescatista` | `iniciarRegistroNN()`, `confirmar()` |
| **MobileApp** | `:MobileApp` | `submit(data)`, `showResult(response)` |
| **API Endpoint** | `:API_Endpoint` | `POST /v1/equinos/nn`, `return 201` |
| **RegistrationCoordinator** | `:RegistrationCoordinator` | `registerEquinoNN(command)`, `validate()` |
| **PhotoValidator** | `:PhotoValidator` | `validatePhoto(photo)` |
| **EXIFSanitizer** | `:EXIFSanitizer` | `sanitizeEXIF(photo)` |
| **LocationGeneralizer** | `:LocationGeneralizer` | `generalize(coords)` |
| **SHUGO IAM** | `:SHUGO_IAM` | `introspectToken()`, `evaluatePolicies()` |
| **EquinoNN** | `:EquinoNN` | `create()`, `addFotoReseña()` |
| **KIZUSHI** | `:KIZUSHI` | `sealEvent()`, `storeInWORM()` |
| **KIDŌ** | `:KIDO` | `syncPendingData()`, `resolveConflicts()` |

### 4.3. Diferencias Clave con UMA-01

| Aspecto | UMA-01 | UMA-02 |
|---------|--------|--------|
| **Lifelines** | 23 | 33 (+ Cámara, GPS, KIDŌ, HOUSHI, RESCUE, PhotoValidator, EXIFSanitizer, LocationGeneralizer, CodigoCasoGenerator, DeadlineCalculator, AlertScheduler, SyncManager, DenunciaLinker) |
| **Mensajes** | 60+ | 85+ |
| **Fragmentos** | 15 | 20 |
| **Flujos alternativos** | 6 | 6 |
| **Flujos de excepción** | 19 | 22 |
| **Offline messages** | 0 | 12 |
| **Alert scheduling messages** | 0 | 8 |
| **EXIF sanitization messages** | 0 | 4 |
| **Location generalization messages** | 0 | 4 |

---

## 5. Diagrama de Secuencia Principal (Happy Path)

### 5.1. Diagrama UML Completo

```plantuml
@startuml UC02_Sequence_Diagram_Main
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 7
skinparam sequenceArrowThickness 2
skinparam sequenceParticipantBackgroundColor #E3F2FD
skinparam sequenceParticipantBorderColor #1976D2
skinparam sequenceLifeLineBorderColor #424242
skinparam sequenceGroupBackgroundColor #FFF3E0
skinparam sequenceGroupBorderColor #F57C00

title Diagrama de Secuencia Principal — UC02: Registrar Equino NN (Happy Path) (疾風)

actor "Rescatista" as Resc #1976D2
participant "MobileApp\n(B-001)" as MobileApp #1976D2
participant "Camera API\n(B-004)" as Camera #424242
participant "GPS API\n(B-005)" as GPS #424242
participant "API Endpoint\n(B-003)" as API #1976D2
participant "Registration\nCoordinator (C-001)" as RegCoord #388E3C
participant "Authentication\nValidator (C-002)" as AuthVal #388E3C
participant "SHUGO IAM\n(A-006)" as SHUGO #757575
participant "Authorization\nValidator (C-003)" as AuthzVal #388E3C
participant "Photo\nValidator (C-004)" as PhotoVal #388E3C
participant "EXIF\nSanitizer (C-005)" as EXIFSan #388E3C
participant "Location\nGeneralizer (C-006)" as LocGen #388E3C
participant "Descripcion\nValidator (C-007)" as DescVal #388E3C
participant "Equipo\nValidator (C-008)" as EquipoVal #388E3C
participant "HITO\n(A-007)" as HITO #757575
participant "Condicion\nValidator (C-009)" as CondVal #388E3C
participant "DID\nGenerator (C-010)" as DIDGen #388E3C
participant "KIZUSHI\n(A-005)" as KIZUSHI #757575
participant "CodigoCaso\nGenerator (C-011)" as CodigoGen #388E3C
participant "Deadline\nCalculator (C-012)" as DeadlineCalc #388E3C
participant "Alert\nScheduler (C-013)" as AlertSched #388E3C
participant "NOTIFY\n(A-008)" as NOTIFY #757575
participant "Persistence\nManager (C-014)" as PersistMgr #388E3C
participant "EquinoNN\n(E-001)" as EquinoNN #F57C00
participant "FotoReseña\n(E-002)" as Foto #F57C00
participant "Ubicacion\nGeneralizada (E-003)" as Ubicacion #F57C00
participant "EquipoRescate\n(E-004)" as Equipo #F57C00
participant "Event\nPublisher (C-015)" as EventPub #388E3C
participant "Kafka" as Kafka #757575
participant "Sealing\nManager (C-016)" as SealMgr #388E3C
participant "Denuncia\nLinker (C-018)" as DenunciaLink #388E3C
participant "HOUSHI\n(A-009)" as HOUSHI #757575
participant "RESCUE\n(A-010)" as RESCUE #757575

Resc -> MobileApp : MSG-001: iniciarRegistroNN()\n{< 100ms}
activate MobileApp
MobileApp -> Camera : MSG-002: solicitarCaptura()\n{< 50ms}
activate Camera
Camera -> Resc : MSG-003: solicitarPermisos()
Resc -> Camera : MSG-004: confirmarPermisos()
Camera -> Camera : MSG-005: capturarFoto()\n{< 500ms}
Camera --> MobileApp : MSG-006: return foto\n{JPG/PNG, < 10MB}
deactivate Camera

MobileApp -> PhotoVal : MSG-007: validarFoto(foto)\n{SLA: <50ms}
activate PhotoVal
PhotoVal --> MobileApp : MSG-008: return Result<void>\n{[foto válida]}
deactivate PhotoVal

MobileApp -> EXIFSan : MSG-009: sanitizarEXIF(foto)\n{SLA: <100ms}
activate EXIFSan
EXIFSan -> EXIFSan : MSG-010: removeGPSData()\nremoveDeviceData()\nremoveDateTime()\n{Self messages}
EXIFSan -> EXIFSan : MSG-011: calculateSHA512(foto)\n{< 10ms}
EXIFSan --> MobileApp : MSG-012: return fotoSanitizada\n{hash: "a1b2c3..."}
deactivate EXIFSan

MobileApp -> GPS : MSG-013: solicitarUbicacion()\n{< 50ms}
activate GPS
GPS -> Resc : MSG-014: solicitarPermisosGPS()
Resc -> GPS : MSG-015: confirmarPermisos()
GPS -> GPS : MSG-016: obtenerCoordenadas()\n{< 100ms}
GPS --> MobileApp : MSG-017: return coordenadas\n{lat, lon, precision}
deactivate GPS

MobileApp -> LocGen : MSG-018: generalizarUbicacion(coords)\n{SLA: <50ms}
activate LocGen
LocGen -> LocGen : MSG-019: convertCoordsToCity()\nconvertCoordsToRegion()\nconvertCoordsToCountry()\n{Self messages}
LocGen --> MobileApp : MSG-020: return UbicacionGeneralizada\n{ciudad, region, pais}
deactivate LocGen

MobileApp -> RegCoord : MSG-021: submitRegistroNN(command)\n{foto, ubicacion, descripcion,\nequipo, condicion}\n{< 800ms total}
activate RegCoord

== Autenticación y Autorización ==
RegCoord -> AuthVal : MSG-022: validateToken(token)\n{SLA: <50ms}
activate AuthVal
AuthVal -> SHUGO : MSG-023: introspectToken(token)\n{OIDC}
activate SHUGO
SHUGO --> AuthVal : MSG-024: return Claims\n{sub, roles, tenant_id}
deactivate SHUGO
AuthVal --> RegCoord : MSG-025: return Result<Claims>\n{[token válido]}
deactivate AuthVal

RegCoord -> AuthzVal : MSG-026: checkPermission(claims, "uma:equino:create")\n{SLA: <50ms}
activate AuthzVal
AuthzVal -> SHUGO : MSG-027: evaluatePolicies(claims)\n{OPA/Rego}
activate SHUGO
SHUGO --> AuthzVal : MSG-028: return Decision\n{allow}
deactivate SHUGO
AuthzVal --> RegCoord : MSG-029: return Result<boolean>\n{[allow]}
deactivate AuthzVal

== Validación de Foto y EXIF ==
RegCoord -> PhotoVal : MSG-030: validatePhoto(foto)\n{SLA: <50ms}
activate PhotoVal
PhotoVal --> RegCoord : MSG-031: return Result<void>\n{[foto válida]}
deactivate PhotoVal

RegCoord -> EXIFSan : MSG-032: verifyEXIFSanitized(foto)\n{SLA: <10ms}
activate EXIFSan
EXIFSan --> RegCoord : MSG-033: return Result<boolean>\n{[EXIF sanitizado]}
deactivate EXIFSan

== Validación de Descripción ==
RegCoord -> DescVal : MSG-034: validateDescripcion(desc)\n{SLA: <10ms}
activate DescVal
DescVal -> DescVal : MSG-035: validateSexo()\nvalidateEdad()\nvalidateCapa()\n{Self messages}
DescVal --> RegCoord : MSG-036: return Result<void>\n{[descripción válida]}
deactivate DescVal

== Validación de Ubicación ==
RegCoord -> LocGen : MSG-037: verifyLocationGeneralized(ubicacion)\n{SLA: <10ms}
activate LocGen
LocGen --> RegCoord : MSG-038: return Result<boolean>\n{[ubicación generalizada]}
deactivate LocGen

== Validación de Equipo ==
RegCoord -> EquipoVal : MSG-039: validateEquipo(equipoId)\n{SLA: <100ms}
activate EquipoVal
EquipoVal -> HITO : MSG-040: validateEquipo(equipoId)\n{REST}
activate HITO
HITO --> EquipoVal : MSG-041: return EquipoValido\n{nombre, miembros, activo}
deactivate HITO
EquipoVal --> RegCoord : MSG-042: return Result<void>\n{[equipo válido]}
deactivate EquipoVal

== Validación de Condición ==
RegCoord -> CondVal : MSG-043: validateCondicion(condicion)\n{SLA: <5ms}
activate CondVal
CondVal --> RegCoord : MSG-044: return Result<void>\n{[condición válida]}
deactivate CondVal

== Generación de Identidad ==
RegCoord -> DIDGen : MSG-045: generateDIDProvisional()\n{SLA: <150ms}
activate DIDGen
DIDGen -> DIDGen : MSG-046: generateUUIDv4()\ngenerateKeyPair()\ncreateDIDDocument()\n{Self messages}
DIDGen -> KIZUSHI : MSG-047: publishDIDDocument(did, document)\n{gRPC}
activate KIZUSHI
KIZUSHI --> DIDGen : MSG-048: return confirmation
deactivate KIZUSHI
DIDGen --> RegCoord : MSG-049: return Result<DIDProvisional>\n{did:hayate:nn:550e8400-...}
deactivate DIDGen

RegCoord -> CodigoGen : MSG-050: generateCodigoCaso()\n{SLA: <10ms}
activate CodigoGen
CodigoGen -> CodigoGen : MSG-051: getNextSequence(anio)\n{Self message}
CodigoGen --> RegCoord : MSG-052: return Result<CodigoCasoNN>\n{NN-2026-00142}
deactivate CodigoGen

== Cálculo de Deadline y Alertas ==
RegCoord -> DeadlineCalc : MSG-053: calculateDeadline(fechaRegistro)\n{SLA: <50ms}
activate DeadlineCalc
DeadlineCalc -> DeadlineCalc : MSG-054: calculateFechaDeadline()\ncalculateAlertas()\n{Self messages}
DeadlineCalc --> RegCoord : MSG-055: return Result<DeadlineRegularizacion>\n{fechaDeadline: 2027-03-10}
deactivate DeadlineCalc

RegCoord -> AlertSched : MSG-056: scheduleAlerts(alertas)\n{SLA: <200ms}
activate AlertSched
AlertSched -> NOTIFY : MSG-057: programarAlerta(alerta1)\n{30 días}
activate NOTIFY
NOTIFY --> AlertSched : MSG-058: return ack
deactivate NOTIFY
AlertSched -> NOTIFY : MSG-059: programarAlerta(alerta2)\n{7 días}
activate NOTIFY
NOTIFY --> AlertSched : MSG-060: return ack
deactivate NOTIFY
AlertSched -> NOTIFY : MSG-061: programarAlerta(alerta3)\n{en deadline}
activate NOTIFY
NOTIFY --> AlertSched : MSG-062: return ack
deactivate NOTIFY
AlertSched -> NOTIFY : MSG-063: programarAlerta(alerta4)\n{+7 días}
activate NOTIFY
NOTIFY --> AlertSched : MSG-064: return ack
deactivate NOTIFY
AlertSched --> RegCoord : MSG-065: return Result<void>\n{[4 alertas programadas]}
deactivate AlertSched

== Persistencia (Transacción ACID) ==
RegCoord -> PersistMgr : MSG-066: persistEquinoNN(equinoNN, foto, ubicacion, equipo)\n{SLA: <50ms}
activate PersistMgr

critical Transacción ACID
    PersistMgr -> EquinoNN : MSG-067: create(command)\n{Aggregate Root}
    activate EquinoNN
    EquinoNN -> EquinoNN : MSG-068: validateInvariants()\n{Self message}
    EquinoNN --> PersistMgr : MSG-069: return EquinoNN
    deactivate EquinoNN
    
    PersistMgr -> Foto : MSG-070: create(foto)\n{1..*}
    activate Foto
    Foto --> PersistMgr : MSG-071: return FotoReseña
    deactivate Foto
    
    PersistMgr -> Ubicacion : MSG-072: create(ubicacion)\n{1}
    activate Ubicacion
    Ubicacion --> PersistMgr : MSG-073: return UbicacionGeneralizada
    deactivate Ubicacion
    
    PersistMgr -> Equipo : MSG-074: create(equipo)\n{1}
    activate Equipo
    Equipo --> PersistMgr : MSG-075: return EquipoRescate
    deactivate Equipo
end

PersistMgr --> RegCoord : MSG-076: return Result<void>\n{[commit exitoso]}
deactivate PersistMgr

== Emisión de Evento ==
RegCoord -> EventPub : MSG-077: publishEvent(EquinoNNCreado)\n{SLA: <20ms async}
activate EventPub
EventPub -> Kafka : MSG-078: publish(topic: "uma.equinos.nn",\nkey: equinoNN_id,\nvalue: CloudEvent)\n{Async}
activate Kafka
Kafka --> EventPub : MSG-079: return ack
deactivate Kafka
EventPub --> RegCoord : MSG-080: return Result<void>\n{[evento publicado]}
deactivate EventPub

== Sellado Criptográfico ==
RegCoord -> SealMgr : MSG-081: sealEvent(event)\n{SLA: <500ms}
activate SealMgr

par Sellado en Paralelo
    SealMgr -> SealMgr : MSG-082: calculateSHA512(event)\n{< 10ms}
else
    SealMgr -> SealMgr : MSG-083: signWithEd25519(hash)\n{< 5ms}
else
    SealMgr -> SealMgr : MSG-084: signWithMLDSA65(hash)\n{< 100ms}
else
    SealMgr -> KIZUSHI : MSG-085: getTimestamp(hash)\n{RFC 3161, < 50ms}
    activate KIZUSHI
    KIZUSHI --> SealMgr : MSG-086: return Timestamp
    deactivate KIZUSHI
end

SealMgr -> SealMgr : MSG-087: createLTVArchive(hash, signatures, timestamp)\n{RFC 3126, < 100ms}
SealMgr -> KIZUSHI : MSG-088: storeInWORM(archive)\n{S3 Object Lock, < 200ms}
activate KIZUSHI
KIZUSHI --> SealMgr : MSG-089: return ltv_archive_ref
deactivate KIZUSHI
SealMgr --> RegCoord : MSG-090: return Result<LTVArchive>\n{[sellado OK]}
deactivate SealMgr

== Respuesta al Cliente ==
RegCoord -> API : MSG-091: return EquinoNNResponse\n{id, did_provisional, codigo_caso,\nnombre, condicion, estado_vital}\n{HTTP 201 Created}
deactivate RegCoord
API -> MobileApp : MSG-092: return 201 + Location header\n+ X-Hayate-Signature\n+ X-Hayate-PQC-Signature\n+ X-Request-Id
deactivate API
MobileApp -> Resc : MSG-093: showConfirmation(equinoNN)\n{DID provisional, código caso,\nQR code, deadline}
deactivate MobileApp

== Notificaciones y Métricas (Async) ==
RegCoord -> NOTIFY : MSG-094: sendNotification(\nrecipient: actorDID,\ntype: "equino_nn_registered",\ndata: {equinoNN_id, did_provisional,\ncodigo_caso, deadline})\n{Async, < 500ms}
activate NOTIFY
NOTIFY --> RegCoord : MSG-095: return ack
deactivate NOTIFY

RegCoord -> RegCoord : MSG-096: incrementMetric(\n"equinos_nn_registrados_total")\n{Self message}

RegCoord -> KIZUSHI : MSG-097: logAuditTrail(\ntype: "EquinoNNCreado",\nactor: actorDID,\nresource: equinoNN_id)\n{Async}
activate KIZUSHI
KIZUSHI --> RegCoord : MSG-098: return confirmation
deactivate KIZUSHI

@enduml
```

### 5.2. Resumen del Flujo Principal

| Fase | Mensajes | Duración Estimada | SLA Total |
|------|----------|-------------------|-----------|
| **Captura de Foto** | MSG-002 a MSG-012 | < 700ms | < 700ms |
| **Captura de Ubicación** | MSG-013 a MSG-020 | < 200ms | < 200ms |
| **Autenticación y Autorización** | MSG-022 a MSG-029 | < 100ms | < 100ms |
| **Validaciones** | MSG-030 a MSG-044 | < 175ms | < 200ms |
| **Generación de Identidad** | MSG-045 a MSG-052 | < 160ms | < 200ms |
| **Cálculo de Deadline y Alertas** | MSG-053 a MSG-065 | < 450ms | < 500ms |
| **Persistencia (ACID)** | MSG-066 a MSG-076 | < 50ms | < 50ms |
| **Emisión de Evento** | MSG-077 a MSG-080 | < 20ms | < 20ms |
| **Sellado Criptográfico** | MSG-081 a MSG-090 | < 500ms | < 500ms |
| **Respuesta al Cliente** | MSG-091 a MSG-093 | < 10ms | < 10ms |
| **Notificaciones y Métricas** | MSG-094 a MSG-098 | < 500ms async | < 500ms |
| **TOTAL** | **98 mensajes** | **~1200ms p50** | **< 2000ms p95** |

### 5.3. Fragmentos de Interacción Utilizados

| Fragmento | Tipo | Condición | Mensajes |
|-----------|------|-----------|----------|
| **F-001** | par | Sellado criptográfico en paralelo | MSG-082 a MSG-086 |
| **F-002** | critical | Transacción ACID de persistencia | MSG-067 a MSG-075 |
| **F-003** | par | 4 alertas programadas en paralelo | MSG-057 a MSG-064 |
| **F-004** | opt | Denuncia asociada (opcional) | MSG-099 a MSG-105 |
| **F-005** | opt | Condición crítica (opcional) | MSG-106 a MSG-108 |

---

## 6. Diagramas de Secuencia de Flujos Alternativos

### 6.1. Alternativa 1: Registro Offline (KIDŌ)

```plantuml
@startuml UC02_Alt_Offline_Sequence
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 1 — Registro Offline con KIDŌ (疾風)

actor "Rescatista" as Resc
participant "MobileApp" as MobileApp
participant "KIDŌ Engine" as KIDO
participant "SQLCipher" as SQLCipher
participant "CRDTs" as CRDTs
participant "RegistrationCoordinator" as RegCoord
participant "KIZUSHI" as KIZUSHI

Resc -> MobileApp : MSG-ALT-001: iniciarRegistroNN()\n{sin conectividad}
MobileApp -> KIDO : MSG-ALT-002: detectarConectividad()\n{return: false}
KIDO --> MobileApp : MSG-ALT-003: return modoOffline

MobileApp -> KIDO : MSG-ALT-004: submitRegistroNN(command)\n{offline}
KIDO -> KIDO : MSG-ALT-005: validarTokenCache()\n{device certificate}
KIDO -> KIDO : MSG-ALT-006: generarDIDProvisional()\n{UUID v4 local}
KIDO -> KIDO : MSG-ALT-007: generarCodigoCaso()\n{secuencia local}

KIDO -> SQLCipher : MSG-ALT-008: guardarDatosLocales(equinoNN)\n{AES-256 encryption}
SQLCipher --> KIDO : MSG-ALT-009: return confirmation

KIDO -> MobileApp : MSG-ALT-010: return confirmacionLocal\n{DID provisional, código caso}
MobileApp -> Resc : MSG-ALT-011: showConfirmationOffline()

note right of KIDO
  **Datos almacenados localmente:**
  - Foto (encrypted)
  - Descripción física
  - Ubicación (generalizada)
  - Equipo de rescate
  - DID provisional
  - Código de caso
end note

... (Cuando hay conectividad) ...

KIDO -> KIDO : MSG-ALT-012: detectarConectividad()\n{return: true}
KIDO -> CRDTs : MSG-ALT-013: iniciarSync()\n{pending events}
CRDTs -> RegCoord : MSG-ALT-014: syncPendingData(equinoNN)\n{conflict resolution}

alt [Sin conflictos]
    RegCoord -> RegCoord : MSG-ALT-015: completarRegistro()\n{persistir, emitir evento, sellar}
    RegCoord -> KIZUSHI : MSG-ALT-016: sellarEvento(event)
    KIZUSHI --> RegCoord : MSG-ALT-017: return ltv_archive_ref
    RegCoord --> CRDTs : MSG-ALT-018: return syncExitoso
    CRDTs --> KIDO : MSG-ALT-019: return confirmation
    KIDO -> MobileApp : MSG-ALT-020: notificarSyncExitoso()
    MobileApp -> Resc : MSG-ALT-021: showSyncConfirmation()
else [Con conflictos]
    CRDTs -> CRDTs : MSG-ALT-022: resolverConflictos()\n{CRDT merge}
    CRDTs -> RegCoord : MSG-ALT-023: syncResolvedData()
    RegCoord --> CRDTs : MSG-ALT-024: return syncExitoso
end

note right of CRDTs
  **RF-UMA-02-011, RF-012:**
  **ADR-UMA-02-005:**
  CRDTs para resolución
  automática de conflictos
end note

@enduml
```

**Diferencias con Happy Path:**
- **MSG-ALT-002**: KIDŌ detecta modo offline
- **MSG-ALT-005 a MSG-007**: Generación local de DID y código
- **MSG-ALT-008**: Almacenamiento en SQLCipher
- **MSG-ALT-012 a MSG-024**: Sync cuando hay conectividad con CRDTs

---

### 6.2. Alternativa 2: Con Denuncia Asociada

```plantuml
@startuml UC02_Alt_Denuncia_Sequence
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 2 — Con Denuncia Asociada (疾風)

participant "RegistrationCoordinator" as RegCoord
participant "DenunciaLinker" as DenunciaLink
participant "HOUSHI" as HOUSHI
participant "DenunciaAsociada" as Denuncia
participant "EquinoNN" as EquinoNN
participant "KIZUSHI" as KIZUSHI

RegCoord -> DenunciaLink : MSG-ALT-DEN-001: linkDenuncia(equinoNN, denuncia)\n{SLA: <2000ms}
activate DenunciaLink

DenunciaLink -> HOUSHI : MSG-ALT-DEN-002: validateDenuncia(numeroDenuncia)\n{REST}
activate HOUSHI
HOUSHI --> DenunciaLink : MSG-ALT-DEN-003: return DenunciaValida\n{numero, organismo, fecha}
deactivate HOUSHI

alt [Denuncia válida]
    DenunciaLink -> Denuncia : MSG-ALT-DEN-004: create(numero, organismo)\n{Entity creation}
    activate Denuncia
    Denuncia --> DenunciaLink : MSG-ALT-DEN-005: return DenunciaAsociada
    deactivate Denuncia
    
    DenunciaLink -> Denuncia : MSG-ALT-DEN-006: protegerIdentidadDenunciante()\n{ZKP proof}
    activate Denuncia
    Denuncia -> Denuncia : MSG-ALT-DEN-007: generateZKPProof(denuncianteDID)\n{Self message}
    Denuncia --> DenunciaLink : MSG-ALT-DEN-008: return zkpProof
    deactivate Denuncia
    
    DenunciaLink -> EquinoNN : MSG-ALT-DEN-009: vincularDenuncia(denuncia)\n{Association}
    activate EquinoNN
    EquinoNN --> DenunciaLink : MSG-ALT-DEN-010: return confirmation
    deactivate EquinoNN
    
    DenunciaLink -> EquinoNN : MSG-ALT-DEN-011: activarLegalHold()\n{Automatic activation}
    activate EquinoNN
    EquinoNN --> DenunciaLink : MSG-ALT-DEN-012: return confirmation\n{legalHoldActivo: true}
    deactivate EquinoNN
    
    DenunciaLink -> KIZUSHI : MSG-ALT-DEN-013: logLegalHoldActivation()\n{Audit trail}
    activate KIZUSHI
    KIZUSHI --> DenunciaLink : MSG-ALT-DEN-014: return confirmation
    deactivate KIZUSHI
    
    DenunciaLink -> HOUSHI : MSG-ALT-DEN-015: notificarVinculacion(equinoNN_id, denuncia_id)\n{REST}
    activate HOUSHI
    HOUSHI --> DenunciaLink : MSG-ALT-DEN-016: return ack
    deactivate HOUSHI
    
    DenunciaLink --> RegCoord : MSG-ALT-DEN-017: return Result<void>\n{[denuncia vinculada, Legal Hold activo]}
else [Denuncia inválida]
    HOUSHI --> DenunciaLink : MSG-ALT-DEN-018: return DenunciaInvalida
    DenunciaLink --> RegCoord : MSG-ALT-DEN-019: return Result.fail()\n{[denuncia no encontrada]}
end

deactivate DenunciaLink

note right of Denuncia
  **RF-UMA-02-076 a RF-080:**
  **BR-UMA-040:**
  Identidad de denunciante
  protegida con ZKP
end note

note right of EquinoNN
  **Legal Hold automático:**
  - Bloquea eliminación
  - Bloquea modificación
  - Requiere autorización legal
end note

@enduml
```

**Mensajes adicionales:**
- **MSG-ALT-DEN-001 a MSG-ALT-DEN-019**: Vinculación de denuncia con Legal Hold automático

---

### 6.3. Alternativa 3: Condición Crítica

```plantuml
@startuml UC02_Alt_CondicionCritica_Sequence
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 3 — Condición Crítica (疾風)

participant "CondicionValidator" as CondVal
participant "RegistrationCoordinator" as RegCoord
participant "RESCUE" as RESCUE
participant "NOTIFY" as NOTIFY

CondVal -> CondVal : MSG-ALT-CRIT-001: esCritica(condicion)\n{return: true}
CondVal --> RegCoord : MSG-ALT-CRIT-002: return Result<void>\n{[condición crítica]}

RegCoord -> RESCUE : MSG-ALT-CRIT-003: crearTicketEmergencia(equinoNN_id)\n{Event-driven, async}
activate RESCUE
RESCUE --> RegCoord : MSG-ALT-CRIT-004: return ack\n{ticket creado}
deactivate RESCUE

RegCoord -> NOTIFY : MSG-ALT-CRIT-005: enviarAlertaCritica(miembrosEquipo)\n{Event-driven, async}
activate NOTIFY
NOTIFY --> RegCoord : MSG-ALT-CRIT-006: return ack\n{alertas enviadas}
deactivate NOTIFY

RegCoord -> RegCoord : MSG-ALT-CRIT-007: bypassValidacionesNoCriticas()\n{Self message}

note right of RESCUE
  **RF-UMA-02-075:**
  Ticket de emergencia
  creado automáticamente
end note

note right of NOTIFY
  **Alertas enviadas a:**
  - Veterinario jefe
  - Coordinador de santuario
  - Equipo de rescate
end note

@enduml
```

**Diferencias con Happy Path:**
- **MSG-ALT-CRIT-003**: Creación de ticket de emergencia en RESCUE
- **MSG-ALT-CRIT-005**: Alertas críticas enviadas a NOTIFY
- **MSG-ALT-CRIT-007**: Bypass de validaciones no críticas

---

### 6.4. Alternativa 4: Idempotency Key (Reintento)

```plantuml
@startuml UC02_Alt_Idempotency_Sequence
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 4 — Idempotency Key (疾風)

actor "Rescatista" as Resc
participant "MobileApp" as MobileApp
participant "API Endpoint" as API
participant "RegistrationCoordinator" as RegCoord
participant "Redis Cache" as Redis

Resc -> MobileApp : MSG-ALT-IDEM-001: reenviarRegistro()\n{mismo Idempotency-Key}
MobileApp -> API : MSG-ALT-IDEM-002: POST /v1/equinos/nn\n{Idempotency-Key: "idem-123"}
API -> RegCoord : MSG-ALT-IDEM-003: registerEquinoNN(command, idempotencyKey)

RegCoord -> Redis : MSG-ALT-IDEM-004: get(idempotencyKey)\n{TTL: 24h}
activate Redis
Redis --> RegCoord : MSG-ALT-IDEM-005: return cachedResponse\n{HTTP 201 + EquinoNNResponse}
deactivate Redis

alt [cache hit]
    RegCoord -> API : MSG-ALT-IDEM-006: return cachedResponse
    API -> MobileApp : MSG-ALT-IDEM-007: return 201 (cached)
    MobileApp -> Resc : MSG-ALT-IDEM-008: showConfirmation(equinoNN)
else [cache miss]
    RegCoord -> RegCoord : MSG-ALT-IDEM-009: continuarFlujoPrincipal()\n{desde MSG-022}
end

note right of Redis
  **RF-UMA-02-076:**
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

### 6.5. Alternativa 5: Modo Dry-Run

```plantuml
@startuml UC02_Alt_DryRun_Sequence
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 5 — Modo Dry-Run (疾風)

actor "Rescatista" as Resc
participant "MobileApp" as MobileApp
participant "API Endpoint" as API
participant "RegistrationCoordinator" as RegCoord
participant "PhotoValidator" as PhotoVal
participant "LocationGeneralizer" as LocGen

Resc -> MobileApp : MSG-ALT-DRY-001: iniciarDryRun()
MobileApp -> API : MSG-ALT-DRY-002: POST /v1/equinos/nn\n{X-Dry-Run: true}
API -> RegCoord : MSG-ALT-DRY-003: registerEquinoNN(command, dryRun: true)

RegCoord -> PhotoVal : MSG-ALT-DRY-004: validatePhoto(photo)
PhotoVal --> RegCoord : MSG-ALT-DRY-005: return Result<void>\n{[foto válida]}

RegCoord -> LocGen : MSG-ALT-DRY-006: generalizeLocation(coords)
LocGen --> RegCoord : MSG-ALT-DRY-007: return UbicacionGeneralizada

alt [dryRun = true]
    RegCoord -> RegCoord : MSG-ALT-DRY-008: skipPersistence()\nskipEventEmission()\nskipSealing()\nskipAlertScheduling()\n{Self message}
    RegCoord -> API : MSG-ALT-DRY-009: return ValidationResponse\n{HTTP 200, válido: true,\nwarnings: []}
    API -> MobileApp : MSG-ALT-DRY-010: return 200 + validation details
    MobileApp -> Resc : MSG-ALT-DRY-011: showValidationResult()
end

note right of RegCoord
  **RF-UMA-02-077:**
  Sin efectos secundarios
  Solo validación
end note

@enduml
```

**Diferencias con Happy Path:**
- **MSG-ALT-DRY-008**: Salta persistencia, emisión de eventos, sellado y alertas
- **Respuesta**: HTTP 200 en lugar de HTTP 201
- **Sin side effects**: No se crea equino, no se emite evento

---

### 6.6. Alternativa 6: Múltiples Fotos

```plantuml
@startuml UC02_Alt_MultiplesFotos_Sequence
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 6 — Múltiples Fotos (疾風)

actor "Rescatista" as Resc
participant "MobileApp" as MobileApp
participant "Camera API" as Camera
participant "PhotoValidator" as PhotoVal
participant "EXIFSanitizer" as EXIFSan
participant "PersistenceManager" as PersistMgr
participant "FotoReseña" as Foto

Resc -> MobileApp : MSG-ALT-FOTO-001: capturarMultiplesFotos()\n{1 principal + 4 adicionales}

loop Para cada foto (1..5)
    MobileApp -> Camera : MSG-ALT-FOTO-002: capturarFoto(i)\n{< 500ms}
    Camera --> MobileApp : MSG-ALT-FOTO-003: return foto_i
    MobileApp -> PhotoVal : MSG-ALT-FOTO-004: validatePhoto(foto_i)
    PhotoVal --> MobileApp : MSG-ALT-FOTO-005: return Result<void>\n{[foto_i válida]}
    MobileApp -> EXIFSan : MSG-ALT-FOTO-006: sanitizeEXIF(foto_i)
    EXIFSan --> MobileApp : MSG-ALT-FOTO-007: return foto_i_sanitizada
end

MobileApp -> PersistMgr : MSG-ALT-FOTO-008: persistirMultiplesFotos(fotos[])\n{SLA: <200ms}

par Persistencia en Paralelo
    PersistMgr -> Foto : MSG-ALT-FOTO-009: create(foto_1)\n{esPrincipal: true}
    Foto --> PersistMgr : MSG-ALT-FOTO-010: return FotoReseña
else
    PersistMgr -> Foto : MSG-ALT-FOTO-011: create(foto_2)\n{esPrincipal: false}
    Foto --> PersistMgr : MSG-ALT-FOTO-012: return FotoReseña
else
    PersistMgr -> Foto : MSG-ALT-FOTO-013: create(foto_3)\n{esPrincipal: false}
    Foto --> PersistMgr : MSG-ALT-FOTO-014: return FotoReseña
else
    PersistMgr -> Foto : MSG-ALT-FOTO-015: create(foto_4)\n{esPrincipal: false}
    Foto --> PersistMgr : MSG-ALT-FOTO-016: return FotoReseña
else
    PersistMgr -> Foto : MSG-ALT-FOTO-017: create(foto_5)\n{esPrincipal: false}
    Foto --> PersistMgr : MSG-ALT-FOTO-018: return FotoReseña
end

PersistMgr --> MobileApp : MSG-ALT-FOTO-019: return Result<void>\n{[5 fotos persistidas]}

note right of Foto
  **RF-UMA-02-005:**
  Hasta 5 fotos adicionales
  (1 principal + 4 extra)
end note

@enduml
```

**Mensajes adicionales:**
- **MSG-ALT-FOTO-001 a MSG-ALT-FOTO-019**: Captura, validación, sanitización y persistencia de múltiples fotos

---

## 7. Diagramas de Secuencia de Flujos de Excepción

### 7.1. Excepción 1: Actor no Autenticado

```plantuml
@startuml UC02_Exc_NoAuth_Sequence
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 1 — Actor no Autenticado (疾風)

actor "Rescatista" as Resc
participant "MobileApp" as MobileApp
participant "API Endpoint" as API
participant "RegistrationCoordinator" as RegCoord
participant "AuthenticationValidator" as AuthVal
participant "SHUGO IAM" as SHUGO
participant "KIZUSHI" as KIZUSHI

Resc -> MobileApp : MSG-EXC-001: iniciarRegistroNN()\n{sin token}
MobileApp -> API : MSG-EXC-002: POST /v1/equinos/nn\n{sin Authorization header}
API -> RegCoord : MSG-EXC-003: registerEquinoNN(command)

RegCoord -> AuthVal : MSG-EXC-004: validateToken(token)\n{token: null}
AuthVal -> AuthVal : MSG-EXC-005: validarPresenciaToken()\n{return: false}
AuthVal --> RegCoord : MSG-EXC-006: return Result.fail()\n{[token ausente]}

RegCoord -> API : MSG-EXC-007: return Error\n{HTTP 401 AUTHENTICATION_REQUIRED}
API -> MobileApp : MSG-EXC-008: return 401 + error details
MobileApp -> Resc : MSG-EXC-009: showError("Autenticación requerida")

RegCoord -> KIZUSHI : MSG-EXC-010: logIntentoFallido(\ntype: "AuthenticationFailed",\nactor: null,\nip: "192.168.1.1")\n{Async}
activate KIZUSHI
KIZUSHI --> RegCoord : MSG-EXC-011: return confirmation
deactivate KIZUSHI

note right of AuthVal
  **RF-UMA-02-072:**
  **RNF-UMA-02-031:**
  Log en KIZUSHI
end note

@enduml
```

**Diferencias con Happy Path:**
- **MSG-EXC-005**: AuthenticationValidator detecta token ausente
- **MSG-EXC-007**: Retorna HTTP 401 en lugar de continuar
- **MSG-EXC-010**: Log de intento fallido en KIZUSHI

---

### 7.2. Excepción 2: Foto No Proporcionada

```plantuml
@startuml UC02_Exc_SinFoto_Sequence
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 2 — Foto No Proporcionada (疾風)

actor "Rescatista" as Resc
participant "MobileApp" as MobileApp
participant "API Endpoint" as API
participant "RegistrationCoordinator" as RegCoord
participant "PhotoValidator" as PhotoVal

Resc -> MobileApp : MSG-EXC-FOTO-001: submitRegistroNN()\n{sin foto}
MobileApp -> API : MSG-EXC-FOTO-002: POST /v1/equinos/nn\n{foto: null}
API -> RegCoord : MSG-EXC-FOTO-003: registerEquinoNN(command)

RegCoord -> PhotoVal : MSG-EXC-FOTO-004: validatePhoto(foto)\n{foto: null}
PhotoVal -> PhotoVal : MSG-EXC-FOTO-005: validarPresenciaFoto()\n{return: false}
PhotoVal --> RegCoord : MSG-EXC-FOTO-006: return Result.fail()\n{[foto obligatoria]}

RegCoord -> API : MSG-EXC-FOTO-007: return Error\n{HTTP 400 VALIDATION_ERROR}
API -> MobileApp : MSG-EXC-FOTO-008: return 400 + error details\n{field: "foto",\nmessage: "La foto de reseña\ngráfica es obligatoria"}
MobileApp -> Resc : MSG-EXC-FOTO-009: showError("Foto obligatoria")

note right of PhotoVal
  **RF-UMA-02-071:**
  **BR-UC02-001:**
  Foto obligatoria para NN
end note

@enduml
```

**Diferencias con Happy Path:**
- **MSG-EXC-FOTO-005**: PhotoValidator detecta foto ausente
- **MSG-EXC-FOTO-007**: Retorna HTTP 400 en lugar de continuar

---

### 7.3. Excepción 3: Foto con EXIF Malicioso

```plantuml
@startuml UC02_Exc_EXIFMalicioso_Sequence
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 3 — Foto con EXIF Malicioso (疾風)

actor "Rescatista" as Resc
participant "MobileApp" as MobileApp
participant "EXIFSanitizer" as EXIFSan
participant "KIZUSHI" as KIZUSHI

Resc -> MobileApp : MSG-EXC-EXIF-001: capturarFoto()\n{con EXIF malicioso}
MobileApp -> EXIFSan : MSG-EXC-EXIF-002: sanitizarEXIF(foto)

EXIFSan -> EXIFSan : MSG-EXC-EXIF-003: detectarEXIF()\n{GPS: lat=-34.6037, lon=-58.3816}
EXIFSan -> EXIFSan : MSG-EXC-EXIF-004: removeGPSData()\nremoveDeviceData()\nremoveDateTime()
EXIFSan -> EXIFSan : MSG-EXC-EXIF-005: calculateSHA512(fotoSanitizada)

EXIFSan -> KIZUSHI : MSG-EXC-EXIF-006: logSanitizacion(\ntype: "EXIFSanitized",\noriginalEXIF: {GPS, device},\nsanitizedEXIF: {})\n{Async}
activate KIZUSHI
KIZUSHI --> EXIFSan : MSG-EXC-EXIF-007: return confirmation
deactivate KIZUSHI

EXIFSan --> MobileApp : MSG-EXC-EXIF-008: return fotoSanitizada\n{hash: "a1b2c3..."}

note right of EXIFSan
  **RF-UMA-02-004:**
  **RP-UMA-02-016:**
  **RNF-UMA-02-040:**
  Sanitización automática
end note

@enduml
```

**Diferencias con Happy Path:**
- **MSG-EXC-EXIF-003**: EXIFSanitizer detecta metadatos sensibles
- **MSG-EXC-EXIF-004**: Eliminación automática de GPS, dispositivo, fecha
- **MSG-EXC-EXIF-006**: Log de sanitización en KIZUSHI

---

### 7.4. Excepción 4: Ubicación con Coordenadas Exactas

```plantuml
@startuml UC02_Exc_UbicacionExacta_Sequence
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 4 — Ubicación con Coordenadas Exactas (疾風)

participant "GPS API" as GPS
participant "LocationGeneralizer" as LocGen
participant "KIZUSHI" as KIZUSHI

GPS -> LocGen : MSG-EXC-UBI-001: generalizarUbicacion(coords)\n{lat: -34.603722, lon: -58.381592}

LocGen -> LocGen : MSG-EXC-UBI-002: detectarCoordenadasExactas()\n{precision > 3 decimales}
LocGen -> LocGen : MSG-EXC-UBI-003: generalizarAutomaticamente()\n{lat: -34.60, lon: -58.38}
LocGen -> LocGen : MSG-EXC-UBI-004: convertToCityRegion()\n{city: "Buenos Aires",\nregion: "Buenos Aires",\ncountry: "Argentina"}

LocGen -> KIZUSHI : MSG-EXC-UBI-005: logGeneralizacion(\ntype: "LocationGeneralized",\noriginalCoords: {lat, lon},\ngeneralizedLocation: {city, region, country})\n{Async}
activate KIZUSHI
KIZUSHI --> LocGen : MSG-EXC-UBI-006: return confirmation
deactivate KIZUSHI

LocGen --> GPS : MSG-EXC-UBI-007: return UbicacionGeneralizada\n{ciudad, region, pais}

note right of LocGen
  **RF-UMA-02-017:**
  **RP-UMA-02-017:**
  **ADR-UMA-02-003:**
  Nunca almacenar coords exactas
end note

@enduml
```

**Diferencias con Happy Path:**
- **MSG-EXC-UBI-002**: LocationGeneralizer detecta coordenadas exactas
- **MSG-EXC-UBI-003**: Generalización automática
- **MSG-EXC-UBI-005**: Log de generalización en KIZUSHI

---

### 7.5. Excepción 5: KIZUSHI no Disponible

```plantuml
@startuml UC02_Exc_KIZUSHINoDisp_Sequence
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 5 — KIZUSHI no Disponible (疾風)

participant "RegistrationCoordinator" as RegCoord
participant "SealingManager" as SealMgr
participant "KIZUSHI" as KIZUSHI
participant "Local Buffer" as Buffer
participant "Dead Letter Queue" as DLQ

RegCoord -> SealMgr : MSG-EXC-KIZ-001: sealEvent(event)

SealMgr -> KIZUSHI : MSG-EXC-KIZ-002: sealWithPQC(event)\n{timeout 1s}
activate KIZUSHI

alt [KIZUSHI disponible]
    KIZUSHI --> SealMgr : MSG-EXC-KIZ-003: return ltv_archive_ref
    SealMgr --> RegCoord : MSG-EXC-KIZ-004: return Result<LTVArchive>\n{[sellado OK]}
else [KIZUSHI no disponible]
    KIZUSHI --> SealMgr : MSG-EXC-KIZ-005: return Error\n{timeout OR connection refused}
    
    loop Retry with Exponential Backoff [1..3]
        SealMgr -> KIZUSHI : MSG-EXC-KIZ-006: retrySeal(event)\n{backoff: 1s, 2s, 4s}
        KIZUSHI --> SealMgr : MSG-EXC-KIZ-007: return Error
    end
    
    alt [3 retries fallan]
        SealMgr -> Buffer : MSG-EXC-KIZ-008: bufferEvent(event)\n{máx 1000 eventos}
        Buffer --> SealMgr : MSG-EXC-KIZ-009: return confirmation
        SealMgr -> DLQ : MSG-EXC-KIZ-010: sendToDLQ(event)\n{alert SRE}
        SealMgr --> RegCoord : MSG-EXC-KIZ-011: return Result<LTVArchive>\n{[evento en DLQ]}
        RegCoord -> API : MSG-EXC-KIZ-012: return HTTP 202\n{EVENT_PENDING}
    else [retry exitoso]
        KIZUSHI --> SealMgr : MSG-EXC-KIZ-013: return ltv_archive_ref
        SealMgr --> RegCoord : MSG-EXC-KIZ-014: return Result<LTVArchive>\n{[sellado OK]}
        RegCoord -> API : MSG-EXC-KIZ-015: return HTTP 201
    end
end

deactivate KIZUSHI

note right of Buffer
  **RF-UMA-02-049:**
  **RNF-UMA-02-019:**
  **ADR-EVT-006:**
  Buffer + retry + DLQ
end note

@enduml
```

**Diferencias con Happy Path:**
- **MSG-EXC-KIZ-005**: KIZUSHI retorna error
- **Loop**: 3 reintentos con exponential backoff (1s, 2s, 4s)
- **MSG-EXC-KIZ-008**: Evento bufferizado localmente
- **MSG-EXC-KIZ-010**: Evento enviado a DLQ si retries fallan
- **Respuesta**: HTTP 202 en lugar de HTTP 201

---

### 7.6. Excepción 6: Base de Datos Falla

```plantuml
@startuml UC02_Exc_BDFalla_Sequence
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 6 — Base de Datos Falla (疾風)

participant "RegistrationCoordinator" as RegCoord
participant "PersistenceManager" as PersistMgr
participant "PostgreSQL" as DB
participant "KIZUSHI" as KIZUSHI

RegCoord -> PersistMgr : MSG-EXC-BD-001: persistEquinoNN(equinoNN)

PersistMgr -> DB : MSG-EXC-BD-002: BEGIN TRANSACTION
DB --> PersistMgr : MSG-EXC-BD-003: return transactionId

PersistMgr -> DB : MSG-EXC-BD-004: INSERT INTO equinos_nn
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
  **RF-UMA-02-041:**
  **RNF-UMA-02-014:**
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

### 7.7. Excepción 7: Cross-Tenant Attempt

```plantuml
@startuml UC02_Exc_CrossTenant_Sequence
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 7 — Cross-Tenant Attempt (疾風)

actor "Rescatista" as Resc
participant "MobileApp" as MobileApp
participant "API Endpoint" as API
participant "RegistrationCoordinator" as RegCoord
participant "AuthorizationValidator" as AuthzVal
participant "KIZUSHI" as KIZUSHI

Resc -> MobileApp : MSG-EXC-CT-001: submitRegistroNN()\n{tenant_id: "tenant-999"}
MobileApp -> API : MSG-EXC-CT-002: POST /v1/equinos/nn\n{tenant_id: "tenant-999"}
API -> RegCoord : MSG-EXC-CT-003: registerEquinoNN(command)

RegCoord -> AuthzVal : MSG-EXC-CT-004: checkPermission(claims, action)
AuthzVal -> AuthzVal : MSG-EXC-CT-005: validarTenantIsolation()\n{actor.tenant_id != request.tenant_id}
AuthzVal --> RegCoord : MSG-EXC-CT-006: return Result.fail()\n{[tenant mismatch]}

RegCoord -> API : MSG-EXC-CT-007: return HTTP 403\n{CROSS_TENANT_FORBIDDEN}
API -> MobileApp : MSG-EXC-CT-008: return 403 + error details
MobileApp -> Resc : MSG-EXC-CT-009: showError("Acceso denegado")

RegCoord -> KIZUSHI : MSG-EXC-CT-010: logIntentoCrossTenant(\ntype: "CrossTenantAttempt",\nactor: actorDID,\nrequestedTenant: "tenant-999",\nactualTenant: "tenant-123")\n{Async}
activate KIZUSHI
KIZUSHI --> RegCoord : MSG-EXC-CT-011: return confirmation
deactivate KIZUSHI

RegCoord -> RegCoord : MSG-EXC-CT-012: alertarCISO()\n{Self message}

note right of AuthzVal
  **RF-UMA-02-075:**
  **RNF-UMA-02-032:**
  **ABAC policy:**
  Tenant isolation
end note

@enduml
```

**Diferencias con Happy Path:**
- **MSG-EXC-CT-005**: AuthorizationValidator detecta mismatch de tenant
- **MSG-EXC-CT-007**: Retorna HTTP 403
- **MSG-EXC-CT-010**: Log de intento en KIZUSHI
- **MSG-EXC-CT-012**: Alerta a CISO

---

### 7.8. Excepción 8: Código de Caso NN Duplicado

```plantuml
@startuml UC02_Exc_CodigoDuplicado_Sequence
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 8 — Código de Caso NN Duplicado (疾風)

participant "RegistrationCoordinator" as RegCoord
participant "CodigoCasoGenerator" as CodigoGen
participant "PostgreSQL" as DB

RegCoord -> CodigoGen : MSG-EXC-COD-001: generateCodigoCaso()

CodigoGen -> CodigoGen : MSG-EXC-COD-002: getNextSequence(anio)\n{return: 142}
CodigoGen -> CodigoGen : MSG-EXC-COD-003: generateCodigo()\n{return: "NN-2026-00142"}

CodigoGen -> DB : MSG-EXC-COD-004: verificarUnicidad(codigo)\n{SELECT * FROM equinos_nn WHERE codigo_caso = 'NN-2026-00142'}
DB --> CodigoGen : MSG-EXC-COD-005: return EquinoNN\n{codigo existe}

CodigoGen -> CodigoGen : MSG-EXC-COD-006: generateNuevoCodigo()\n{secuencia: 143}
CodigoGen -> CodigoGen : MSG-EXC-COD-007: generateCodigo()\n{return: "NN-2026-00143"}

CodigoGen -> DB : MSG-EXC-COD-008: verificarUnicidad(codigo)\n{SELECT * FROM equinos_nn WHERE codigo_caso = 'NN-2026-00143'}
DB --> CodigoGen : MSG-EXC-COD-009: return null\n{codigo único}

CodigoGen --> RegCoord : MSG-EXC-COD-010: return Result<CodigoCasoNN>\n{NN-2026-00143}

note right of CodigoGen
  **RF-UMA-02-027:**
  **Excepción 25a:**
  Reintentar con siguiente
  número secuencial
end note

@enduml
```

**Diferencias con Happy Path:**
- **MSG-EXC-COD-005**: Base de datos retorna código existente
- **MSG-EXC-COD-006**: Generación de nuevo código con siguiente número
- **MSG-EXC-COD-009**: Verificación de unicidad exitosa

---

### 7.9. Excepción 9: DID Provisional Duplicado

```plantuml
@startuml UC02_Exc_DIDDuplicado_Sequence
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 9 — DID Provisional Duplicado (疾風)

participant "RegistrationCoordinator" as RegCoord
participant "DIDGenerator" as DIDGen
participant "KIZUSHI" as KIZUSHI

RegCoord -> DIDGen : MSG-EXC-DID-001: generateDIDProvisional()

DIDGen -> DIDGen : MSG-EXC-DID-002: generateUUIDv4()\n{return: "550e8400-..."}
DIDGen -> DIDGen : MSG-EXC-DID-003: createDIDProvisional()\n{return: "did:hayate:nn:550e8400-..."}

DIDGen -> KIZUSHI : MSG-EXC-DID-004: verificarUnicidadDID(did)\n{gRPC}
activate KIZUSHI
KIZUSHI --> DIDGen : MSG-EXC-DID-005: return DIDExistente\n{[colisión detectada]}
deactivate KIZUSHI

loop Reintentar hasta 3 veces [1..3]
    DIDGen -> DIDGen : MSG-EXC-DID-006: generateNuevoUUIDv4()\n{retry attempt}
    DIDGen -> DIDGen : MSG-EXC-DID-007: createDIDProvisional()
    DIDGen -> KIZUSHI : MSG-EXC-DID-008: verificarUnicidadDID(did)
    KIZUSHI --> DIDGen : MSG-EXC-DID-009: return null\n{[DID único]}
end

DIDGen --> RegCoord : MSG-EXC-DID-010: return Result<DIDProvisional>\n{did:hayate:nn:550e8401-...}

note right of DIDGen
  **RF-UMA-02-025:**
  **Excepción 26a:**
  Reintentar con nuevo UUID
  (extremadamente raro)
end note

@enduml
```

**Diferencias con Happy Path:**
- **MSG-EXC-DID-005**: KIZUSHI detecta colisión de DID
- **Loop**: Reintentar hasta 3 veces con nuevos UUIDs
- **MSG-EXC-DID-009**: Verificación de unicidad exitosa

---

### 7.10. Excepción 10: Cuota de Tenant Excedida

```plantuml
@startuml UC02_Exc_CuotaExcedida_Sequence
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 10 — Cuota de Tenant Excedida (疾風)

participant "RegistrationCoordinator" as RegCoord
participant "PostgreSQL" as DB

RegCoord -> DB : MSG-EXC-CUOTA-001: contarEquinosNN(tenant_id)\n{SELECT COUNT(*) FROM equinos_nn WHERE tenant_id = $1 AND estado_vital = 'NN'}
DB --> RegCoord : MSG-EXC-CUOTA-002: return count\n{1000}

RegCoord -> DB : MSG-EXC-CUOTA-003: obtenerCuotaMaxima(tenant_id)\n{SELECT cuota_maxima_nn FROM tenants WHERE id = $1}
DB --> RegCoord : MSG-EXC-CUOTA-004: return cuota\n{1000}

RegCoord -> RegCoord : MSG-EXC-CUOTA-005: validarCuota()\n{1000 >= 1000 → false}

RegCoord -> API : MSG-EXC-CUOTA-006: return HTTP 403\n{QUOTA_EXCEEDED}

note right of RegCoord
  **RF-UMA-02-030:**
  **Excepción 30a:**
  Límite 20% equinos NN
end note

@enduml
```

**Diferencias con Happy Path:**
- **MSG-EXC-CUOTA-002**: Base de datos retorna count = 1000
- **MSG-EXC-CUOTA-005**: Validación de cuota falla
- **MSG-EXC-CUOTA-006**: Retorna HTTP 403

---

### 7.11. Excepción 11: SHUGO IAM no Disponible

```plantuml
@startuml UC02_Exc_SHUGONoDisp_Sequence
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 11 — SHUGO IAM no Disponible (疾風)

participant "RegistrationCoordinator" as RegCoord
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
  **RF-UMA-02-058:**
  **Excepción 2a-SH:**
  Token cache como fallback
end note

@enduml
```

**Diferencias con Happy Path:**
- **MSG-EXC-SHUGO-005**: SHUGO retorna error
- **MSG-EXC-SHUGO-007**: Retorna HTTP 503
- **MSG-EXC-SHUGO-008**: Incluye header Retry-After

---

### 7.12. Excepción 12: Equipo de Rescate No Existe

```plantuml
@startuml UC02_Exc_EquipoInvalido_Sequence
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 12 — Equipo de Rescate No Existe (疾風)

participant "RegistrationCoordinator" as RegCoord
participant "EquipoValidator" as EquipoVal
participant "HITO" as HITO

RegCoord -> EquipoVal : MSG-EXC-EQ-001: validateEquipo(equipoId)

EquipoVal -> HITO : MSG-EXC-EQ-002: getEquipo(equipoId)\n{REST}
activate HITO
HITO --> EquipoVal : MSG-EXC-EQ-003: return null\n{[equipo no encontrado]}
deactivate HITO

EquipoVal --> RegCoord : MSG-EXC-EQ-004: return Result.fail()\n{[equipo no existe]}

RegCoord -> API : MSG-EXC-EQ-005: return HTTP 400\n{VALIDATION_ERROR}

note right of EquipoVal
  **RF-UMA-02-021, RF-022:**
  **Excepción 16a:**
  Equipo debe existir y
  estar activo
end note

@enduml
```

**Diferencias con Happy Path:**
- **MSG-EXC-EQ-003**: HITO retorna equipo no encontrado
- **MSG-EXC-EQ-005**: Retorna HTTP 400

---

### 7.13. Excepción 13: Fecha de Hallazgo Futura

```plantuml
@startuml UC02_Exc_FechaFutura_Sequence
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 13 — Fecha de Hallazgo Futura (疾風)

participant "RegistrationCoordinator" as RegCoord
participant "DescripcionValidator" as DescVal

RegCoord -> DescVal : MSG-EXC-FECHA-001: validateFechaHallazgo(fecha)\n{fecha: "2027-01-01"}

DescVal -> DescVal : MSG-EXC-FECHA-002: validarNoFutura(fecha)\n{fecha > today → false}
DescVal --> RegCoord : MSG-EXC-FECHA-003: return Result.fail()\n{[fecha futura]}

RegCoord -> API : MSG-EXC-FECHA-004: return HTTP 400\n{VALIDATION_ERROR}

note right of DescVal
  **RF-UMA-02-019:**
  **Excepción 14a:**
  Fecha no puede ser futura
end note

@enduml
```

**Diferencias con Happy Path:**
- **MSG-EXC-FECHA-002**: DescripcionValidator detecta fecha futura
- **MSG-EXC-FECHA-004**: Retorna HTTP 400

---

### 7.14. Excepción 14: Conflicto Concurrente (Race Condition)

```plantuml
@startuml UC02_Exc_RaceCondition_Sequence
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 14 — Conflicto Concurrente (疾風)

actor "Rescatista A" as RescA
actor "Rescatista B" as RescB
participant "API Endpoint A" as API_A
participant "API Endpoint B" as API_B
participant "RegistrationCoordinator A" as RegCoordA
participant "RegistrationCoordinator B" as RegCoordB
participant "PostgreSQL" as DB

par Requests Simultáneos
    RescA -> API_A : MSG-EXC-RC-001: POST /v1/equinos/nn\n{codigo: "NN-2026-00142"}
    API_A -> RegCoordA : MSG-EXC-RC-002: registerEquinoNN(command)
    
    RescB -> API_B : MSG-EXC-RC-003: POST /v1/equinos/nn\n{codigo: "NN-2026-00142"}
    API_B -> RegCoordB : MSG-EXC-RC-004: registerEquinoNN(command)
end

RegCoordA -> DB : MSG-EXC-RC-005: INSERT INTO equinos_nn\ncodigo_caso = 'NN-2026-00142'
DB --> RegCoordA : MSG-EXC-RC-006: return success\n{[primero en insertar]}

RegCoordB -> DB : MSG-EXC-RC-007: INSERT INTO equinos_nn\ncodigo_caso = 'NN-2026-00142'
DB --> RegCoordB : MSG-EXC-RC-008: return Error\n{UNIQUE constraint violation}

RegCoordA -> API_A : MSG-EXC-RC-009: return HTTP 201\n{[éxito]}
RegCoordB -> API_B : MSG-EXC-RC-010: return HTTP 409\n{CONFLICT}

note right of DB
  **RF-UMA-02-027:**
  **Excepción 22b:**
  UNIQUE constraint previene
  duplicados
end note

@enduml
```

**Diferencias con Happy Path:**
- **MSG-EXC-RC-001, MSG-EXC-RC-003**: Dos requests simultáneos
- **MSG-EXC-RC-006**: Primer request tiene éxito
- **MSG-EXC-RC-008**: Segundo request falla por UNIQUE constraint
- **MSG-EXC-RC-010**: Retorna HTTP 409

---

### 7.15. Excepción 15: Payload Demasiado Grande

```plantuml
@startuml UC02_Exc_PayloadGrande_Sequence
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 15 — Payload Demasiado Grande (疾風)

actor "Rescatista" as Resc
participant "MobileApp" as MobileApp
participant "API Gateway" as Gateway

Resc -> MobileApp : MSG-EXC-PAY-001: submitRegistroNN()\n{body: 20MB}
MobileApp -> Gateway : MSG-EXC-PAY-002: POST /v1/equinos/nn\n{Content-Length: 20971520}

Gateway -> Gateway : MSG-EXC-PAY-003: validarTamañoPayload()\n{20MB > 15MB → false}

Gateway -> MobileApp : MSG-EXC-PAY-004: return HTTP 413\n{PAYLOAD_TOO_LARGE}
MobileApp -> Resc : MSG-EXC-PAY-005: showError("Payload excede 15MB")

note right of Gateway
  **RF-UMA-02-060:**
  **Excepción 4a-P:**
  Límite 15MB
end note

@enduml
```

**Diferencias con Happy Path:**
- **MSG-EXC-PAY-003**: API Gateway detecta payload > 15MB
- **MSG-EXC-PAY-004**: Retorna HTTP 413

---

### 7.16. Excepción 16: Content-Type Incorrecto

```plantuml
@startuml UC02_Exc_ContentType_Sequence
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 16 — Content-Type Incorrecto (疾風)

actor "Rescatista" as Resc
participant "MobileApp" as MobileApp
participant "API Gateway" as Gateway

Resc -> MobileApp : MSG-EXC-CT-001: submitRegistroNN()\n{Content-Type: text/plain}
MobileApp -> Gateway : MSG-EXC-CT-002: POST /v1/equinos/nn\n{Content-Type: text/plain}

Gateway -> Gateway : MSG-EXC-CT-003: validarContentType()\n{text/plain ≠ application/json → false}

Gateway -> MobileApp : MSG-EXC-CT-004: return HTTP 415\n{UNSUPPORTED_MEDIA_TYPE}
MobileApp -> Resc : MSG-EXC-CT-005: showError("Content-Type debe ser application/json")

note right of Gateway
  **RF-UMA-02-061:**
  **Excepción 4b-CT:**
  Solo application/json
end note

@enduml
```

**Diferencias con Happy Path:**
- **MSG-EXC-CT-003**: API Gateway detecta Content-Type incorrecto
- **MSG-EXC-CT-004**: Retorna HTTP 415

---

### 7.17. Excepción 17: Cámara No Disponible

```plantuml
@startuml UC02_Exc_CamaraNoDisp_Sequence
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 17 — Cámara No Disponible (疾風)

actor "Rescatista" as Resc
participant "MobileApp" as MobileApp
participant "Camera API" as Camera
participant "RegistrationCoordinator" as RegCoord

Resc -> MobileApp : MSG-EXC-CAM-001: iniciarRegistroNN()
MobileApp -> Camera : MSG-EXC-CAM-002: solicitarCaptura()

Camera -> Camera : MSG-EXC-CAM-003: verificarDisponibilidad()\n{return: false}
Camera --> MobileApp : MSG-EXC-CAM-004: return Error\n{[cámara no disponible]}

alt [Fallback habilitado]
    MobileApp -> MobileApp : MSG-EXC-CAM-005: activarFallbackTextual()\n{Self message}
    MobileApp -> Resc : MSG-EXC-CAM-006: solicitarDescripcionTextual()
    Resc -> MobileApp : MSG-EXC-CAM-007: ingresarDescripcion()\n{textual detallada}
    MobileApp -> RegCoord : MSG-EXC-CAM-008: submitRegistroNN()\n{sin foto, con descripción}
    RegCoord -> RegCoord : MSG-EXC-CAM-009: flaggearPendienteFoto()\n{Self message}
else [Fallback no habilitado]
    MobileApp -> Resc : MSG-EXC-CAM-010: showError("Cámara obligatoria para registro NN")
end

note right of Camera
  **RISK-UMA02-008:**
  Fallback para no bloquear
  registros urgentes
end note

@enduml
```

**Diferencias con Happy Path:**
- **MSG-EXC-CAM-003**: Camera API reporta no disponible
- **MSG-EXC-CAM-005**: Fallback a descripción textual
- **MSG-EXC-CAM-009**: Flag de "pendiente de foto"

---

### 7.18. Excepción 18: GPS No Disponible

```plantuml
@startuml UC02_Exc_GPSNoDisp_Sequence
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 18 — GPS No Disponible (疾風)

actor "Rescatista" as Resc
participant "MobileApp" as MobileApp
participant "GPS API" as GPS
participant "LocationGeneralizer" as LocGen

Resc -> MobileApp : MSG-EXC-GPS-001: solicitarUbicacion()
MobileApp -> GPS : MSG-EXC-GPS-002: obtenerCoordenadas()

GPS -> GPS : MSG-EXC-GPS-003: verificarDisponibilidad()\n{return: false}
GPS --> MobileApp : MSG-EXC-GPS-004: return Error\n{[GPS no disponible]}

MobileApp -> Resc : MSG-EXC-GPS-005: solicitarInputManual()\n{ciudad, región, país}
Resc -> MobileApp : MSG-EXC-GPS-006: ingresarUbicacionManual()\n{ciudad: "Buenos Aires",\nregión: "Buenos Aires",\npaís: "Argentina"}

MobileApp -> LocGen : MSG-EXC-GPS-007: validarUbicacionManual(ubicacion)
LocGen --> MobileApp : MSG-EXC-GPS-008: return Result<void>\n{[ubicación válida]}

note right of GPS
  **RNF-UMA-02-050:**
  Fallback para zonas
  sin GPS
end note

@enduml
```

**Diferencias con Happy Path:**
- **MSG-EXC-GPS-003**: GPS API reporta no disponible
- **MSG-EXC-GPS-005**: Solicita input manual
- **MSG-EXC-GPS-007**: Validación de ubicación manual

---

### 7.19. Excepción 19: Sync Offline Falla

```plantuml
@startuml UC02_Exc_SyncOfflineFalla_Sequence
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 19 — Sync Offline Falla (疾風)

participant "KIDŌ Engine" as KIDO
participant "SyncManager" as SyncMgr
participant "RegistrationCoordinator" as RegCoord
participant "PostgreSQL" as DB

KIDO -> SyncMgr : MSG-EXC-SYNC-001: syncPendingData()

SyncMgr -> RegCoord : MSG-EXC-SYNC-002: submitRegistroNN(command)
RegCoord -> DB : MSG-EXC-SYNC-003: INSERT INTO equinos_nn
DB --> RegCoord : MSG-EXC-SYNC-004: return Error\n{connection timeout}

RegCoord --> SyncMgr : MSG-EXC-SYNC-005: return Result.fail()\n{[database error]}

loop Retry with Exponential Backoff [1..5]
    SyncMgr -> RegCoord : MSG-EXC-SYNC-006: retrySync(command)\n{backoff: 1s, 2s, 4s, 8s, 16s}
    RegCoord -> DB : MSG-EXC-SYNC-007: INSERT INTO equinos_nn
    DB --> RegCoord : MSG-EXC-SYNC-008: return Error
end

SyncMgr -> KIDO : MSG-EXC-SYNC-009: notificarSyncFallido()\n{mantener en cola local}
KIDO -> KIDO : MSG-EXC-SYNC-010: reintentarAutomaticamente()\n{Self message}

note right of KIDO
  **RISK-UMA02-005:**
  **RNF-UMA-02-022:**
  CRDTs + local backup
  + retry logic
end note

@enduml
```

**Diferencias con Happy Path:**
- **MSG-EXC-SYNC-004**: PostgreSQL retorna error
- **Loop**: 5 reintentos con exponential backoff
- **MSG-EXC-SYNC-009**: Mantiene datos en cola local
- **MSG-EXC-SYNC-010**: Reintento automático

---

### 7.20. Excepción 20: Deadline de Regularización Vencido

```plantuml
@startuml UC02_Exc_DeadlineVencido_Sequence
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 20 — Deadline de Regularización Vencido (疾風)

participant "DeadlineCalculator" as DeadlineCalc
participant "AlertScheduler" as AlertSched
participant "NOTIFY" as NOTIFY
participant "SENASA API" as SENASA

DeadlineCalc -> DeadlineCalc : MSG-EXC-DEAD-001: verificarDeadline()\n{fechaDeadline < today}
DeadlineCalc -> AlertSched : MSG-EXC-DEAD-002: activarAlertaPostDeadline()

AlertSched -> NOTIFY : MSG-EXC-DEAD-003: enviarAlertaVencimiento()\n{tipo: POST_DEADLINE_7_DIAS}
NOTIFY --> AlertSched : MSG-EXC-DEAD-004: return ack

AlertSched -> SENASA : MSG-EXC-DEAD-005: notificarEquinoNNNoRegularizado()\n{codigo_caso, equinoNN_id}
activate SENASA
SENASA --> AlertSched : MSG-EXC-DEAD-006: return ack
deactivate SENASA

note right of AlertSched
  **RF-UMA-02-063:**
  **BR-UMA-012:**
  Escalamiento a SENASA
  tras 90 días
end note

@enduml
```

**Diferencias con Happy Path:**
- **MSG-EXC-DEAD-001**: DeadlineCalculator detecta deadline vencido
- **MSG-EXC-DEAD-005**: Notificación a SENASA

---

### 7.21. Diagrama Consolidado de Excepciones

```plantuml
@startuml UC02_All_Exceptions
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 8

title Diagrama Consolidado de Excepciones — UC02 (疾風)

start

:Actor inicia registro NN;

fork
  :Validar autenticación;
fork again
  :Validar permisos;
fork again
  :Capturar foto;
fork again
  :Sanitizar EXIF;
fork again
  :Validar descripción;
fork again
  :Generalizar ubicación;
fork again
  :Validar equipo;
fork again
  :Validar condición;
fork again
  :Generar DID provisional;
fork again
  :Generar código caso NN;
fork again
  :Calcular deadline;
fork again
  :Persistir en BD;
fork again
  :Emitir evento;
fork again
  :Sellar con PQC;
fork again
  :Programar alertas;
end fork

if (¿Alguna excepción?) then (Sí)

  switch (Tipo de excepción)
    case (1: No autenticado)
      :Retornar 401;
    case (2: Sin permisos)
      :Retornar 403;
    case (3: Sin foto)
      :Retornar 400;
    case (4: Foto inválida)
      :Retornar 400;
    case (5: EXIF malicioso)
      :Sanitizar y continuar;
    case (6: Descripción incompleta)
      :Retornar 400;
    case (7: Ubicación exacta)
      :Generalizar y continuar;
    case (8: Equipo inválido)
      :Retornar 400;
    case (9: Condición inválida)
      :Retornar 400;
    case (10: DID duplicado)
      :Reintentar (máx 3);
    case (11: Código duplicado)
      :Reintentar con nuevo código;
    case (12: Cuota excedida)
      :Retornar 403;
    case (13: KIZUSHI caído)
      :Buffer + retry → 202;
    case (14: SHUGO caído)
      :Retornar 503;
    case (15: BD falla)
      :Rollback → 500;
    case (16: Race condition)
      :Primer request wins → 409;
    case (17: Payload grande)
      :Retornar 413;
    case (18: Content-Type)
      :Retornar 415;
    case (19: Cámara no disponible)
      :Fallback textual;
    case (20: GPS no disponible)
      :Input manual;
    case (21: Sync offline falla)
      :Reintentar automáticamente;
    case (22: Deadline vencido)
      :Escalar a SENASA;
  endswitch

  stop

else (No)

  :Continuar con flujo principal;
  :Retornar 201 Created;
  stop

endif

@enduml
```

---

## 8. Descripción Detallada de Mensajes

### 8.1. Catálogo de Mensajes (Extracto)

| ID | Mensaje | De | A | Tipo | Parámetros | Retorno | SLA | RFs | RNFs | Offline |
|----|---------|----|----|------|-----------|---------|-----|-----|------|---------|
| **MSG-001** | iniciarRegistroNN() | Rescatista | MobileApp | Sync | — | — | < 100ms | — | RNF-042 | ✅ |
| **MSG-002** | solicitarCaptura() | MobileApp | Camera | Sync | — | — | < 50ms | — | RNF-050 | ✅ |
| **MSG-003** | solicitarPermisos() | Camera | Rescatista | Sync | — | — | — | — | — | ✅ |
| **MSG-004** | confirmarPermisos() | Rescatista | Camera | Sync | — | — | — | — | — | ✅ |
| **MSG-005** | capturarFoto() | Camera | Camera | Self | — | — | < 500ms | — | RNF-050 | ✅ |
| **MSG-006** | return foto | Camera | MobileApp | Reply | JPG/PNG, < 10MB | ImageFile | < 500ms | RF-001 a RF-003 | RNF-040 | ✅ |
| **MSG-007** | validarFoto(foto) | MobileApp | PhotoVal | Sync | foto: ImageFile | Result<void> | < 50ms | RF-001 a RF-003 | RNF-040 | ✅ |
| **MSG-008** | return Result<void> | PhotoVal | MobileApp | Reply | Result | Result<void> | < 50ms | RF-001 a RF-003 | RNF-040 | ✅ |
| **MSG-009** | sanitizarEXIF(foto) | MobileApp | EXIFSan | Sync | foto: ImageFile | ImageFile | < 100ms | RF-004 | RNF-040 | ✅ |
| **MSG-010** | removeGPSData()\nremoveDeviceData()\nremoveDateTime() | EXIFSan | EXIFSan | Self | — | — | < 50ms | RF-004 | RNF-040 | ✅ |
| **MSG-011** | calculateSHA512(foto) | EXIFSan | EXIFSan | Self | foto: ImageFile | hash: string | < 10ms | RF-007 | RNF-040 | ✅ |
| **MSG-012** | return fotoSanitizada | EXIFSan | MobileApp | Reply | foto: ImageFile, hash: string | ImageFile | < 100ms | RF-004 | RNF-040 | ✅ |
| **MSG-013** | solicitarUbicacion() | MobileApp | GPS | Sync | — | — | < 50ms | — | RNF-050 | ✅ |
| **MSG-014** | solicitarPermisosGPS() | GPS | Rescatista | Sync | — | — | — | — | — | ✅ |
| **MSG-015** | confirmarPermisos() | Rescatista | GPS | Sync | — | — | — | — | — | ✅ |
| **MSG-016** | obtenerCoordenadas() | GPS | GPS | Self | — | coords: {lat, lon} | < 100ms | — | RNF-050 | ✅ |
| **MSG-017** | return coordenadas | GPS | MobileApp | Reply | coords: {lat, lon, precision} | CoordenadasGPS | < 100ms | RF-016 | RNF-041 | ✅ |
| **MSG-018** | generalizarUbicacion(coords) | MobileApp | LocGen | Sync | coords: CoordenadasGPS | UbicacionGeneralizada | < 50ms | RF-017 | RNF-041 | ✅ |
| **MSG-019** | convertCoordsToCity()\nconvertCoordsToRegion()\nconvertCoordsToCountry() | LocGen | LocGen | Self | coords: CoordenadasGPS | — | < 30ms | RF-017 | RNF-041 | ✅ |
| **MSG-020** | return UbicacionGeneralizada | LocGen | MobileApp | Reply | ubicacion: UbicacionGeneralizada | UbicacionGeneralizada | < 50ms | RF-016, RF-017 | RNF-041 | ✅ |

*(Continuará con MSG-021 a MSG-098+ en el documento completo)*

### 8.2. Tipos de Mensajes

| Tipo | Notación | Cantidad en UC02 | Ejemplo |
|------|----------|------------------|---------|
| **Sync** | Línea sólida con flecha cerrada | 60 | validateToken(token) |
| **Async** | Línea sólida con flecha abierta | 20 | publishEvent(event) |
| **Reply** | Línea punteada con flecha abierta | 60 | return Claims |
| **Self** | Línea que vuelve al mismo objeto | 15 | validateInvariants() |
| **Create** | Línea con flecha abierta a objeto | 8 | new EquinoNN() |
| **Destroy** | Línea con X en objeto | 0 | — |

### 8.3. Fragmentos de Interacción

| ID | Tipo | Condición | Mensajes |
|----|------|-----------|----------|
| **F-001** | par | Sellado criptográfico en paralelo | MSG-082 a MSG-086 |
| **F-002** | critical | Transacción ACID de persistencia | MSG-067 a MSG-075 |
| **F-003** | par | 4 alertas programadas en paralelo | MSG-057 a MSG-064 |
| **F-004** | opt | Denuncia asociada | MSG-ALT-DEN-001 a MSG-ALT-DEN-019 |
| **F-005** | opt | Condición crítica | MSG-ALT-CRIT-001 a MSG-ALT-CRIT-007 |
| **F-006** | alt | Token válido/inválido | MSG-024, MSG-025 |
| **F-007** | alt | Permisos allow/deny | MSG-028, MSG-029 |
| **F-008** | alt | Foto válida/inválida | MSG-008 |
| **F-009** | alt | EXIF sanitizado/con datos sensibles | MSG-012 |
| **F-010** | alt | Descripción válida/inválida | MSG-036 |
| **F-011** | alt | GPS disponible/no disponible | MSG-017 |
| **F-012** | alt | Equipo válido/inválido | MSG-042 |
| **F-013** | alt | Condición válida/inválida | MSG-044 |
| **F-014** | alt | DID único/duplicado | MSG-049 |
| **F-015** | alt | Código único/duplicado | MSG-052 |
| **F-016** | alt | KIZUSHI OK/falla | MSG-089 |
| **F-017** | loop | Retry hasta 3 veces | MSG-EXC-KIZ-006, MSG-EXC-KIZ-007 |
| **F-018** | loop | Para cada foto (1..5) | MSG-ALT-FOTO-002 a MSG-ALT-FOTO-007 |
| **F-019** | break | Error de BD | MSG-EXC-BD-005 |
| **F-020** | par | Requests simultáneos | MSG-EXC-RC-001, MSG-EXC-RC-003 |

---

## 9. Matriz de Mensajes vs. Requisitos

### 9.1. Cobertura de Requisitos Funcionales

| Mensaje | RFs Cubiertos | % Cobertura |
|---------|---------------|-------------|
| **MSG-001 a MSG-006** | RF-001 a RF-003 | 3.75% |
| **MSG-007 a MSG-012** | RF-004 | 1.25% |
| **MSG-013 a MSG-020** | RF-016, RF-017 | 2.5% |
| **MSG-021** | RF-001 a RF-080 | 100% |
| **MSG-022 a MSG-025** | RF-056 | 1.25% |
| **MSG-026 a MSG-029** | RF-057 | 1.25% |
| **MSG-030 a MSG-031** | RF-001 a RF-003 | 3.75% |
| **MSG-032 a MSG-033** | RF-004 | 1.25% |
| **MSG-034 a MSG-036** | RF-009 a RF-015 | 8.75% |
| **MSG-037 a MSG-038** | RF-016, RF-017 | 2.5% |
| **MSG-039 a MSG-042** | RF-021, RF-022 | 2.5% |
| **MSG-043 a MSG-044** | RF-013 | 1.25% |
| **MSG-045 a MSG-049** | RF-025 a RF-029 | 6.25% |
| **MSG-050 a MSG-052** | RF-026, RF-027 | 2.5% |
| **MSG-053 a MSG-055** | RF-032 | 1.25% |
| **MSG-056 a MSG-065** | RF-057 a RF-063 | 8.75% |
| **MSG-066 a MSG-076** | RF-034 a RF-041 | 10% |
| **MSG-077 a MSG-080** | RF-042 a RF-049 | 10% |
| **MSG-081 a MSG-090** | RF-050 a RF-056 | 8.75% |
| **MSG-091 a MSG-093** | RF-064 a RF-070 | 8.75% |
| **MSG-094 a MSG-098** | POST-10 a POST-12 | 3.75% |
| **MSG-ALT-001 a MSG-ALT-024** | RF-011, RF-012, RF-073 | 3.75% |
| **MSG-ALT-DEN-001 a MSG-ALT-DEN-019** | RF-076 a RF-080 | 6.25% |
| **MSG-ALT-CRIT-001 a MSG-ALT-CRIT-007** | RF-075 | 1.25% |
| **MSG-ALT-IDEM-001 a MSG-ALT-IDEM-009** | RF-076 | 1.25% |
| **MSG-ALT-DRY-001 a MSG-ALT-DRY-011** | RF-077 | 1.25% |
| **MSG-ALT-FOTO-001 a MSG-ALT-FOTO-019** | RF-078 | 1.25% |
| **MSG-EXC-001 a MSG-EXC-011** | RF-072 | 1.25% |
| **MSG-EXC-FOTO-001 a MSG-EXC-FOTO-009** | RF-071 | 1.25% |
| **MSG-EXC-EXIF-001 a MSG-EXC-EXIF-008** | RF-004 | 1.25% |
| **MSG-EXC-UBI-001 a MSG-EXC-UBI-007** | RF-017 | 1.25% |
| **MSG-EXC-KIZ-001 a MSG-EXC-KIZ-015** | RF-049 | 1.25% |
| **MSG-EXC-BD-001 a MSG-EXC-BD-011** | RF-041 | 1.25% |
| **MSG-EXC-CT-001 a MSG-EXC-CT-012** | RF-075 | 1.25% |
| **MSG-EXC-COD-001 a MSG-EXC-COD-010** | RF-027 | 1.25% |
| **MSG-EXC-DID-001 a MSG-EXC-DID-010** | RF-025 | 1.25% |
| **MSG-EXC-CUOTA-001 a MSG-EXC-CUOTA-006** | RF-030 | 1.25% |
| **MSG-EXC-SHUGO-001 a MSG-EXC-SHUGO-008** | RF-058 | 1.25% |
| **MSG-EXC-EQ-001 a MSG-EXC-EQ-005** | RF-022 | 1.25% |
| **MSG-EXC-FECHA-001 a MSG-EXC-FECHA-004** | RF-019 | 1.25% |
| **MSG-EXC-RC-001 a MSG-EXC-RC-010** | RF-027 | 1.25% |
| **MSG-EXC-PAY-001 a MSG-EXC-PAY-005** | RF-060 | 1.25% |
| **MSG-EXC-CT-001 a MSG-EXC-CT-005** | RF-061 | 1.25% |
| **MSG-EXC-CAM-001 a MSG-EXC-CAM-010** | RF-001 | 1.25% |
| **MSG-EXC-GPS-001 a MSG-EXC-GPS-008** | RF-016 | 1.25% |
| **MSG-EXC-SYNC-001 a MSG-EXC-SYNC-010** | RF-011, RF-012 | 2.5% |
| **MSG-EXC-DEAD-001 a MSG-EXC-DEAD-006** | RF-063 | 1.25% |
| **TOTAL** | **80 RFs** | **100%** |

### 9.2. Cobertura de Requisitos No Funcionales

| Categoría RNF | RNFs Cubiertos | % Cobertura |
|---------------|----------------|-------------|
| **Performance** | RNF-001 a RNF-012 | 100% |
| **Disponibilidad** | RNF-013 a RNF-022 | 100% |
| **Escalabilidad** | RNF-023 a RNF-028 | 100% |
| **Seguridad** | RNF-029 a RNF-041 | 100% |
| **Usabilidad** | RNF-042 a RNF-052 | 100% |
| **Mantenibilidad** | RNF-053 a RNF-061 | 100% |
| **Compliance** | RNF-062 a RNF-071 | 100% |
| **TOTAL** | **71 RNFs** | **100%** |

---

## 10. Matriz de Mensajes vs. Actividades

### 10.1. Mapeo Actividades → Mensajes

| Actividad (03_Activity_Diagram) | Mensajes (Sequence Diagram) |
|--------------------------------|----------------------------|
| **Iniciar registro NN** | MSG-001 |
| **Validar autenticación** | MSG-022 a MSG-025 |
| **Validar permisos** | MSG-026 a MSG-029 |
| **Capturar foto de reseña** | MSG-002 a MSG-006 |
| **Validar formato de foto** | MSG-007, MSG-008 |
| **Sanitizar EXIF** | MSG-009 a MSG-012 |
| **Obtener ubicación GPS** | MSG-013 a MSG-017 |
| **Generalizar ubicación** | MSG-018 a MSG-020 |
| **Ingresar descripción física** | MSG-021 (parte del command) |
| **Validar descripción** | MSG-034 a MSG-036 |
| **Seleccionar equipo de rescate** | MSG-021 (parte del command) |
| **Validar equipo** | MSG-039 a MSG-042 |
| **Indicar condición** | MSG-021 (parte del command) |
| **Validar condición** | MSG-043, MSG-044 |
| **Indicar denuncia (opcional)** | MSG-ALT-DEN-001 a MSG-ALT-DEN-019 |
| **Revisar resumen** | MSG-021 (parte del command) |
| **Confirmar registro** | MSG-021 (parte del command) |
| **Generar UUID v4** | MSG-046 (self) |
| **Generar DID provisional** | MSG-045 a MSG-049 |
| **Generar código de caso NN** | MSG-050 a MSG-052 |
| **Crear DID Document** | MSG-046 (self) |
| **Calcular deadline** | MSG-053 a MSG-055 |
| **Programar alertas** | MSG-056 a MSG-065 |
| **Persistir en BD** | MSG-066 a MSG-076 |
| **Almacenar foto en S3** | MSG-070, MSG-071 |
| **Emitir evento** | MSG-077 a MSG-080 |
| **Sellar con PQC + LTV** | MSG-081 a MSG-090 |
| **Retornar 201** | MSG-091 a MSG-093 |
| **Notificar éxito** | MSG-094, MSG-095 |
| **Incrementar métrica** | MSG-096 (self) |
| **Loguear operación** | MSG-097, MSG-098 |

### 10.2. Cobertura de Actividades

| Métrica | Valor |
|---------|-------|
| **Total de actividades** | 51 |
| **Actividades cubiertas por mensajes** | 51 |
| **% Cobertura** | 100% |
| **Mensajes totales** | 98+ |
| **Mensajes sync** | 60 |
| **Mensajes async** | 20 |
| **Mensajes self** | 15 |
| **Mensajes reply** | 60 |

---

## 11. Matriz de Mensajes vs. Estados

### 11.1. Mapeo Estados → Mensajes

| Estado (05_State_Machine_Diagram) | Mensajes (Sequence Diagram) |
|-----------------------------------|----------------------------|
| **Idle** | MSG-001 |
| **CapturandoFoto** | MSG-002 a MSG-008 |
| **SanitizandoEXIF** | MSG-009 a MSG-012 |
| **IngresandoDatos** | MSG-013 a MSG-021 |
| **ValidandoDescripcion** | MSG-034 a MSG-036 |
| **GeneralizandoUbicacion** | MSG-018 a MSG-020, MSG-037, MSG-038 |
| **ValidandoEquipo** | MSG-039 a MSG-042 |
| **GenerandoIdentidad** | MSG-045 a MSG-052 |
| **CalculandoDeadline** | MSG-053 a MSG-055 |
| **ProgramandoAlertas** | MSG-056 a MSG-065 |
| **Persistiendo** | MSG-066 a MSG-076 |
| **EmitiendoEvento** | MSG-077 a MSG-080 |
| **Sellando** | MSG-081 a MSG-090 |
| **Completed** | MSG-091 a MSG-098 |
| **Failed** | MSG-EXC-001 a MSG-EXC-022 |
| **EventPending** | MSG-EXC-KIZ-008 a MSG-EXC-KIZ-012 |
| **OfflineIdle** | MSG-ALT-001 |
| **OfflineCapturando** | MSG-ALT-002 a MSG-ALT-004 |
| **OfflineIngresando** | MSG-ALT-005 a MSG-ALT-007 |
| **OfflineGenerando** | MSG-ALT-008 a MSG-ALT-010 |
| **OfflinePending** | MSG-ALT-011 |
| **Syncing** | MSG-ALT-012 a MSG-ALT-024 |
| **DLQ** | MSG-EXC-KIZ-010 |

### 11.2. Cobertura de Estados

| Métrica | Valor |
|---------|-------|
| **Total de estados** | 23 |
| **Estados cubiertos por mensajes** | 23 |
| **% Cobertura** | 100% |

---

## 12. Consideraciones de Concurrencia

### 12.1. Mensajes Paralelos

| Fragmento | Mensajes Paralelos | Sincronización | Duración Total |
|-----------|-------------------|----------------|----------------|
| **F-001** | MSG-082 a MSG-086 (Sellado criptográfico) | Join tras todos completados | max(10ms, 5ms, 100ms, 50ms) = 100ms |
| **F-002** | MSG-067 a MSG-075 (Persistencia ACID) | Join tras todos completados | max(20ms, 20ms, 20ms, 5ms) = 20ms |
| **F-003** | MSG-057 a MSG-064 (4 alertas) | Join tras todas programadas | max(50ms, 50ms, 50ms, 50ms) = 50ms |
| **F-004** | MSG-ALT-FOTO-009 a MSG-ALT-FOTO-018 (5 fotos) | Join tras todas persistidas | max(20ms × 5) = 100ms |
| **F-005** | MSG-EXC-RC-001 a MSG-EXC-RC-004 (2 requests) | Race condition | Depende de DB |

### 12.2. Consideraciones de Thread Safety

| Componente | Thread Safety | Estrategia |
|------------|---------------|------------|
| **RegistrationCoordinator** | Stateless | Nuevo por request |
| **PhotoValidator** | Stateless | Thread-safe |
| **EXIFSanitizer** | Stateless | Thread-safe |
| **LocationGeneralizer** | Stateless | Thread-safe |
| **DescripcionValidator** | Stateless | Thread-safe |
| **EquipoValidator** | Stateless + Cache | Thread-safe cache |
| **CondicionValidator** | Stateless | Thread-safe |
| **DIDGenerator** | Stateless | UUID v4 thread-safe |
| **CodigoCasoGenerator** | Stateful (sequence) | Database sequence |
| **DeadlineCalculator** | Stateless | Thread-safe |
| **AlertScheduler** | Stateful (scheduler) | Job queue |
| **PersistenceManager** | Stateful (Transaction) | ACID isolation |
| **EventPublisher** | Stateless + Kafka Producer | Idempotent producer |
| **SealingManager** | Stateless + KIZUSHI | Retry + idempotency |
| **SyncManager** | Stateful (queue) | FIFO + CRDTs |
| **DenunciaLinker** | Stateless | Thread-safe |

### 12.3. Manejo de Race Conditions

| Race Condition | Escenario | Mitigación en Sequence Diagram |
|----------------|-----------|-------------------------------|
| **Doble registro mismo código NN** | Dos rescatistas simultáneos | Database constraint UNIQUE + transaction isolation (MSG-EXC-RC-008) |
| **Doble generación de DID** | Colisión UUID v4 (extremadamente rara) | Retry con nuevo UUID (MSG-EXC-DID-006) |
| **Doble persistencia de equipo** | Dos requests simultáneos | Constraint UNIQUE(equipo_id) WHERE activo = true |
| **Doble emisión de evento** | Retry de Kafka producer | Idempotency key en evento (MSG-078) |
| **Doble programación de alertas** | Retry de scheduler | Idempotency key en alertas |

---

## 13. Consideraciones de Performance

### 13.1. Timings por Mensaje

| Mensaje | p50 | p95 | p99 | SLA |
|---------|-----|-----|-----|-----|
| **MSG-001** | 50ms | 100ms | 200ms | < 200ms |
| **MSG-002 a MSG-006** | 300ms | 450ms | 500ms | < 500ms |
| **MSG-007, MSG-008** | 20ms | 40ms | 50ms | < 50ms |
| **MSG-009 a MSG-012** | 50ms | 90ms | 100ms | < 100ms |
| **MSG-013 a MSG-017** | 50ms | 90ms | 100ms | < 100ms |
| **MSG-018 a MSG-020** | 30ms | 45ms | 50ms | < 50ms |
| **MSG-021** | 100ms | 200ms | 300ms | < 300ms |
| **MSG-022 a MSG-025** | 10ms | 40ms | 50ms | < 50ms |
| **MSG-026 a MSG-029** | 20ms | 45ms | 50ms | < 50ms |
| **MSG-030 a MSG-031** | 20ms | 40ms | 50ms | < 50ms |
| **MSG-032 a MSG-033** | 5ms | 8ms | 10ms | < 10ms |
| **MSG-034 a MSG-036** | 5ms | 8ms | 10ms | < 10ms |
| **MSG-037 a MSG-038** | 5ms | 8ms | 10ms | < 10ms |
| **MSG-039 a MSG-042** | 50ms | 90ms | 100ms | < 100ms |
| **MSG-043 a MSG-044** | 2ms | 4ms | 5ms | < 5ms |
| **MSG-045 a MSG-049** | 100ms | 130ms | 150ms | < 150ms |
| **MSG-050 a MSG-052** | 5ms | 8ms | 10ms | < 10ms |
| **MSG-053 a MSG-055** | 30ms | 45ms | 50ms | < 50ms |
| **MSG-056 a MSG-065** | 150ms | 180ms | 200ms | < 200ms |
| **MSG-066 a MSG-076** | 30ms | 45ms | 50ms | < 50ms |
| **MSG-077 a MSG-080** | 10ms | 15ms | 20ms | < 20ms |
| **MSG-081 a MSG-090** | 300ms | 450ms | 500ms | < 500ms |
| **MSG-091 a MSG-093** | 5ms | 10ms | 20ms | < 20ms |
| **MSG-094 a MSG-098** | 200ms | 400ms | 500ms | < 500ms async |

### 13.2. Optimizaciones de Performance

| Optimización | Mensajes Afectados | Impacto | Implementación |
|--------------|-------------------|---------|----------------|
| **Cache de autenticación** | MSG-023, MSG-024 | -80% latencia | SHUGO token cache (5 min TTL) |
| **Cache de equipos** | MSG-040, MSG-041 | -90% latencia | HITO equipos cache (15 min TTL) |
| **EXIF sanitization async** | MSG-009 a MSG-012 | No bloquea | Web Worker |
| **Location caching** | MSG-018 a MSG-020 | -50% latencia | Cache de ubicaciones frecuentes |
| **Generación en paralelo** | MSG-046, MSG-051 | -30% latencia | UUID + DID + código en paralelo |
| **Alertas en batch** | MSG-057 a MSG-064 | -40% latencia | Batch de 4 alertas |
| **Persistencia en paralelo** | MSG-067 a MSG-075 | -20% latencia | Inserts en paralelo dentro de transacción |
| **Emisión asíncrona** | MSG-078 | No bloquea | Kafka producer async |
| **Sellado asíncrono** | MSG-081 a MSG-090 | No bloquea | Buffer + retry si KIZUSHI falla |
| **Foto upload async** | MSG-070, MSG-071 | No bloquea | S3 multipart upload |

### 13.3. Bottlenecks Identificados

| Bottleneck | Mensajes | Causa | Mitigación | Owner |
|------------|----------|-------|------------|-------|
| **Captura de foto** | MSG-005 | Cámara lenta en dispositivos antiguos | Fallback a galería, compression | UX Lead |
| **EXIF sanitization** | MSG-010 | Librería pesada | Web Worker, async processing | Security Engineer |
| **HOUSHI validation** | MSG-ALT-DEN-002 | API externa lenta | Circuit breaker + fallback | Integration Lead |
| **SENASA/StudBook APIs** | MSG-039 a MSG-042 | APIs externas lentas | Circuit breaker + fallback | Integration Lead |
| **PQC signing** | MSG-083, MSG-084 | ML-DSA-65 es lento | Async sealing + buffer | Crypto Lead |
| **KIZUSHI WORM storage** | MSG-088 | I/O intensivo | Buffer + batch writes | SRE Lead |
| **Database writes** | MSG-067 a MSG-075 | Múltiples inserts | Batch insert + connection pooling | DBA Lead |
| **Alert scheduling** | MSG-057 a MSG-064 | 4 alertas en paralelo | Batch scheduling | SRE Lead |

---

## 14. Consideraciones de Seguridad y Privacidad

### 14.1. Seguridad por Mensaje

| Mensaje | Controles de Seguridad | Amenazas Mitigadas (STRIDE) |
|---------|----------------------|----------------------------|
| **MSG-002** | HTTPS, JWT validation, rate limiting | Spoofing, DoS |
| **MSG-023** | mTLS, token introspection | Spoofing, tampering |
| **MSG-027** | OPA policies, RBAC/ABAC/ReBAC | Elevation of privilege |
| **MSG-030** | Input validation, format check | Injection, tampering |
| **MSG-039** | API key, HTTPS, circuit breaker | Spoofing, DoS |
| **MSG-047** | mTLS, PQC signatures | Tampering, repudiation |
| **MSG-067** | ACID transaction, encryption at rest | Tampering |
| **MSG-078** | Idempotency key, at-least-once delivery | Repudiation |
| **MSG-083** | Ed25519 signature | Repudiation |
| **MSG-084** | ML-DSA-65 signature | Repudiation |
| **MSG-088** | WORM storage, LTV archive | Tampering, repudiation |

### 14.2. Privacidad por Mensaje

| Mensaje | Datos Personales | Nivel de Sensibilidad | Controles de Privacidad |
|---------|------------------|----------------------|------------------------|
| **MSG-006** | Foto con EXIF | 🟠 Restringido | EXIF sanitization (MSG-010) |
| **MSG-017** | Coordenadas GPS | 🔴 Crítico | Generalization (MSG-018) |
| **MSG-020** | Ubicación generalizada | 🟢 Público | City/region only |
| **MSG-049** | DID provisional | 🟢 Público | Public identifier |
| **MSG-067** | Todos los datos del equino NN | 🟠 Restringido | Encryption at rest, access control |
| **MSG-078** | Evento EquinoNNCreado | 🟠 Restringido | PII masking in logs |
| **MSG-088** | Evento sellado | 🔴 Crítico | PQC signatures, WORM storage |
| **MSG-ALT-DEN-007** | Identidad de denunciante | 🔴 Crítico | ZKP proof |

### 14.3. Controles de Seguridad Transversales

| Control | Implementación | Mensajes Afectados |
|---------|----------------|-------------------|
| **Autenticación** | OAuth 2.0 + MFA | MSG-022 a MSG-025 |
| **Autorización** | RBAC + ABAC + ReBAC | MSG-026 a MSG-029 |
| **Cifrado en tránsito** | TLS 1.3 + mTLS | MSG-002, MSG-023, MSG-027, MSG-039, MSG-047, MSG-088 |
| **Cifrado en reposo** | AES-256-GCM | MSG-067 a MSG-075 |
| **Cifrado local (offline)** | SQLCipher | MSG-ALT-008 |
| **Firma PQC** | Ed25519 + ML-DSA-65 | MSG-083, MSG-084 |
| **Audit trail** | KIZUSHI WORM | MSG-088, MSG-097 |
| **Rate limiting** | Per tenant + endpoint | MSG-002 |
| **Input validation** | JSON Schema + custom | MSG-030, MSG-034 |
| **Output sanitization** | EXIF stripping, location generalization | MSG-010, MSG-019 |
| **Secret management** | KMS + HSM | MSG-046, MSG-083, MSG-084 |

---

## 15. Consideraciones Offline-First (KIDŌ)

### 15.1. Mensajes Offline

| Mensaje | Componente | Descripción | Sync Strategy |
|---------|-----------|-------------|---------------|
| **MSG-ALT-001** | Rescatista → MobileApp | Iniciar registro offline | — |
| **MSG-ALT-002** | MobileApp → KIDŌ | Detectar conectividad | — |
| **MSG-ALT-003** | KIDŌ → MobileApp | Confirmar modo offline | — |
| **MSG-ALT-004** | MobileApp → KIDŌ | Submit registro offline | — |
| **MSG-ALT-005** | KIDŌ → KIDŌ | Validar token cache | Local validation |
| **MSG-ALT-006** | KIDŌ → KIDŌ | Generar DID provisional | Local UUID generation |
| **MSG-ALT-007** | KIDŌ → KIDŌ | Generar código caso | Local sequence |
| **MSG-ALT-008** | KIDŌ → SQLCipher | Guardar datos locales | AES-256 encryption |
| **MSG-ALT-009** | SQLCipher → KIDŌ | Confirmación de guardado | — |
| **MSG-ALT-010** | KIDŌ → MobileApp | Confirmación local | — |
| **MSG-ALT-011** | MobileApp → Rescatista | Mostrar confirmación offline | — |
| **MSG-ALT-012** | KIDŌ → KIDŌ | Detectar conectividad | — |
| **MSG-ALT-013** | KIDŌ → CRDTs | Iniciar sync | CRDT merge |
| **MSG-ALT-014** | CRDTs → RegCoord | Sync pending data | Conflict resolution |
| **MSG-ALT-015** | RegCoord → RegCoord | Completar registro | Online processing |
| **MSG-ALT-016** | RegCoord → KIZUSHI | Sellar evento | Online sealing |
| **MSG-ALT-017** | KIZUSHI → RegCoord | Confirmación de sellado | — |
| **MSG-ALT-018** | RegCoord → CRDTs | Sync exitoso | — |
| **MSG-ALT-019** | CRDTs → KIDŌ | Confirmación | — |
| **MSG-ALT-020** | KIDŌ → MobileApp | Notificar sync exitoso | — |
| **MSG-ALT-021** | MobileApp → Rescatista | Mostrar confirmación sync | — |

### 15.2. Estrategia de Sync con CRDTs

| Aspecto | Estrategia | Implementación |
|---------|------------|----------------|
| **Conflictos de datos** | CRDTs (Yjs/Automerge) | Merge automático |
| **Conflictos de DID** | Server wins | DID provisional local reemplazado |
| **Conflictos de código** | Server wins | Código local reemplazado |
| **Conflictos de foto** | Local wins (si no existe) | Upload diferido |
| **Conflictos de ubicación** | Server wins | Ubicación local descartada |
| **Retry strategy** | Exponential backoff | 1s, 2s, 4s, 8s, 16s, 32s |
| **Max retries** | 5 intentos | Luego manual trigger |
| **Queue size** | Máx 1000 eventos | FIFO |
| **Storage limit** | 500MB local | Oldest-first eviction |

### 15.3. Consideraciones de Seguridad Offline

| Control | Implementación | Mensajes Afectados |
|---------|----------------|-------------------|
| **SQLCipher encryption** | AES-256 para datos locales | MSG-ALT-008 |
| **Device certificate** | mTLS para sync | MSG-ALT-014 |
| **Token cache** | JWT con TTL corto (1h) | MSG-ALT-005 |
| **Biometric auth** | FaceID/TouchID para app | MSG-ALT-001 |
| **Remote wipe** | Capacidad de borrar datos remotos | MSG-ALT-008 |
| **Jailbreak detection** | Detección de dispositivo comprometido | MSG-ALT-001 |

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
| **MSG-001** | — | RNF-042 | — | Iniciar registro | Idle | UMA-02-T-E-01 |
| **MSG-002 a MSG-006** | RF-001 a RF-003 | RNF-040, RNF-050 | BR-UMA-008 | Capturar foto | CapturandoFoto | UMA-02-T-U-01 |
| **MSG-007 a MSG-008** | RF-001 a RF-003 | RNF-040 | BR-UMA-008 | Validar foto | CapturandoFoto | UMA-02-T-U-01 |
| **MSG-009 a MSG-012** | RF-004 | RNF-040 | BR-UMA-034 | Sanitizar EXIF | SanitizandoEXIF | UMA-02-T-S-03 |
| **MSG-013 a MSG-017** | RF-016 | RNF-041, RNF-050 | — | Obtener ubicación | GeneralizandoUbicacion | UMA-02-T-S-04 |
| **MSG-018 a MSG-020** | RF-017 | RNF-041 | BR-UMA-036 | Generalizar ubicación | GeneralizandoUbicacion | UMA-02-T-S-04 |
| **MSG-021** | RF-001 a RF-080 | RNF-001 a RNF-071 | — | Submit registro | IngresandoDatos | UMA-02-T-I-01 |
| **MSG-022 a MSG-025** | RF-056 | RNF-031 | — | Validar autenticación | Idle | UMA-02-T-S-01 |
| **MSG-026 a MSG-029** | RF-057 | RNF-032 | — | Validar permisos | Idle | UMA-02-T-S-02 |
| **MSG-030 a MSG-031** | RF-001 a RF-003 | RNF-040 | BR-UMA-008 | Validar foto | CapturandoFoto | UMA-02-T-U-01 |
| **MSG-032 a MSG-033** | RF-004 | RNF-040 | BR-UMA-034 | Verificar EXIF | SanitizandoEXIF | UMA-02-T-S-03 |
| **MSG-034 a MSG-036** | RF-009 a RF-015 | RNF-031 | BR-UMA-008 a BR-013 | Validar descripción | ValidandoDescripcion | UMA-02-T-U-02 a 10 |
| **MSG-037 a MSG-038** | RF-016, RF-017 | RNF-041 | BR-UMA-036 | Verificar ubicación | GeneralizandoUbicacion | UMA-02-T-S-04 |
| **MSG-039 a MSG-042** | RF-021, RF-022 | RNF-028 | — | Validar equipo | ValidandoEquipo | UMA-02-T-I-01 |
| **MSG-043 a MSG-044** | RF-013 | RNF-031 | BR-UC02-006 | Validar condición | IngresandoDatos | UMA-02-T-U-03 |
| **MSG-045 a MSG-049** | RF-025 a RF-029 | RNF-021 | — | Generar DID | GenerandoIdentidad | UMA-02-T-U-04 |
| **MSG-050 a MSG-052** | RF-026, RF-027 | RNF-021 | BR-UC02-007 | Generar código | GenerandoIdentidad | UMA-02-T-U-05 |
| **MSG-053 a MSG-055** | RF-032 | RNF-020 | BR-UC02-003 | Calcular deadline | CalculandoDeadline | UMA-02-T-U-06 |
| **MSG-056 a MSG-065** | RF-057 a RF-063 | RNF-020 | BR-UC02-004 | Programar alertas | ProgramandoAlertas | UMA-02-T-I-06 |
| **MSG-066 a MSG-076** | RF-034 a RF-041 | RNF-014, RNF-041 | — | Persistir en BD | Persistiendo | UMA-02-T-I-02 |
| **MSG-077 a MSG-080** | RF-042 a RF-049 | RNF-018 | — | Emitir evento | EmitiendoEvento | UMA-02-T-I-04 |
| **MSG-081 a MSG-090** | RF-050 a RF-056 | RNF-068 | — | Sellar con PQC | Sellando | UMA-02-T-I-05 |
| **MSG-091 a MSG-093** | RF-064 a RF-070 | RNF-001 a RNF-003 | — | Retornar 201 | Completed | UMA-02-T-E-01 |
| **MSG-094 a MSG-098** | POST-10 a POST-12 | RNF-019, RNF-036, RNF-058 | — | Notificar + métricas + audit | Completed | UMA-02-T-I-06, UMA-02-T-P-01, UMA-02-T-S-06 |

---

## 17. ADRs del Diagrama

### 17.1. ADR-SD-UC02-001: Orchestrator Pattern con RegistrationCoordinator

- **Estado**: ✅ Accepted
- **Contexto:** El flujo de registro NN tiene 16+ pasos secuenciales con dependencias complejas, incluyendo offline-first.
- **Decisión:** Usar RegistrationCoordinator como orchestrator central que coordina todos los mensajes.
- **Consecuencias:**
  - ✅ Control centralizado del flujo
  - ✅ Fácil debugging y monitoring
  - ✅ Manejo de fallos consistente
  - ⚠️ Single point of failure (mitigado con HA)
  - ⚠️ Coordinator puede volverse complejo
  - ⚠️ Requiere mantenimiento del coordinator

### 17.2. ADR-SD-UC02-002: Mensajes Asíncronos para Operaciones No Críticas

- **Estado**: ✅ Accepted
- **Contexto:** Notificaciones, métricas, alertas y audit trail no deben bloquear la respuesta al cliente.
- **Decisión:** Usar mensajes asíncronos para NOTIFY, métricas, KIZUSHI audit trail y alert scheduling.
- **Consecuencias:**
  - ✅ Respuesta rápida al cliente (< 2000ms)
  - ✅ Resiliencia ante fallos de sistemas downstream
  - ✅ Mejor performance percibida
  - ⚠️ Eventual consistency
  - ⚠️ Requiere retry + DLQ para mensajes asíncronos
  - ⚠️ Necesita monitoring de cola de mensajes

### 17.3. ADR-SD-UC02-003: Fragmentos Par (par) para Operaciones Independientes

- **Estado**: ✅ Accepted
- **Contexto:** El sellado criptográfico, la persistencia y las alertas son operaciones independientes que pueden ejecutarse en paralelo.
- **Decisión:** Usar fragmento `par` para modelar concurrencia explícita en el diagrama de secuencia.
- **Consecuencias:**
  - ✅ Reduce latencia total (-40% en sellado, -20% en persistencia, -40% en alertas)
  - ✅ Modelo fiel a la implementación
  - ✅ Identifica oportunidades de optimización
  - ⚠️ Complejidad de sincronización
  - ⚠️ Requiere manejo de fallos parciales
  - ⚠️ Necesita join conditions claras

### 17.4. ADR-SD-UC02-004: Fragmento Critical para Transacciones ACID

- **Estado**: ✅ Accepted
- **Contexto:** La persistencia de EquinoNN + FotoReseña + UbicacionGeneralizada + EquipoRescate debe ser atómica.
- **Decisión:** Usar fragmento `critical` para modelar transacción ACID en el diagrama de secuencia.
- **Consecuencias:**
  - ✅ Consistencia fuerte garantizada
  - ✅ Rollback automático en fallo
  - ✅ Modelo fiel a la implementación
  - ⚠️ Bloqueo de recursos durante transacción
  - ⚠️ Posible deadlock en alta concurrencia
  - ⚠️ Requiere isolation level adecuado

### 17.5. ADR-SD-UC02-005: Timings y SLAs Anotados en Cada Mensaje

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

### 17.6. ADR-SD-UC02-006: Fragmentos Opt para Comportamiento Opcional

- **Estado**: ✅ Accepted
- **Contexto:** La vinculación con denuncias y la condición crítica son comportamientos opcionales que no siempre ocurren.
- **Decisión:** Usar fragmento `opt` para modelar comportamiento opcional en el diagrama de secuencia.
- **Consecuencias:**
  - ✅ Claridad sobre comportamiento opcional
  - ✅ Fácil identificación de paths opcionales
  - ✅ Modelo fiel a la implementación
  - ⚠️ Complejidad de diagrama
  - ⚠️ Requiere testing de ambos paths
  - ⚠️ Necesita documentación clara de condiciones

### 17.7. ADR-SD-UC02-007: Offline-First con KIDŌ como Flujo Alternativo

- **Estado**: ✅ Accepted
- **Contexto:** El 40% de los registros NN ocurren en zonas sin conectividad; necesitan registrarse offline.
- **Decisión:** Modelar el flujo offline como un camino alternativo completo con sync diferido.
- **Consecuencias:**
  - ✅ Operación continua sin conectividad
  - ✅ Datos protegidos localmente (SQLCipher)
  - ✅ Sync automático cuando hay conexión
  - ⚠️ Complejidad de resolución de conflictos (CRDTs)
  - ⚠️ Storage limitado en dispositivo
  - ⚠️ Requiere KIDŌ engine

### 17.8. ADR-SD-UC02-008: EXIF Sanitization como Paso Obligatorio

- **Estado**: ✅ Accepted
- **Contexto:** Los metadatos EXIF de las fotos pueden contener ubicación exacta y otros datos sensibles.
- **Decisión:** Modelar EXIF sanitization como paso obligatorio en el flujo principal, no como opcional.
- **Consecuencias:**
  - ✅ Privacidad máxima
  - ✅ Prevención de Information Disclosure
  - ✅ Cumplimiento de GDPR Art. 25
  - ⚠️ Overhead de procesamiento (~100ms)
  - ⚠️ Requiere librería de EXIF processing
  - ⚠️ Posible pérdida de información útil (fecha exacta)

### 17.9. ADR-SD-UC02-009: Location Generalization como Paso Obligatorio

- **Estado**: ✅ Accepted
- **Contexto:** Las coordenadas exactas del hallazgo pueden poner en riesgo al equino (cazadores, traficantes) y al denunciante.
- **Decisión:** Modelar location generalization como paso obligatorio en el flujo principal, no como opcional.
- **Consecuencias:**
  - ✅ Seguridad del equino protegida
  - ✅ Privacidad del denunciante protegida
  - ✅ Cumplimiento de GDPR Art. 25
  - ⚠️ Menor precisión para investigaciones
  - ⚠️ Requiere algoritmo de generalización
  - ⚠️ Posible frustración de rescatistas

### 17.10. ADR-SD-UC02-010: Alert Scheduling como Paso Obligatorio

- **Estado**: ✅ Accepted
- **Contexto:** El deadline de regularización de 90 días requiere alertas escalonadas para cumplir con Ley 14.346 y SENASA.
- **Decisión:** Modelar alert scheduling como paso obligatorio en el flujo principal, con 4 alertas programadas en paralelo.
- **Consecuencias:**
  - ✅ Cumplimiento regulatorio
  - ✅ Presión para regularización
  - ✅ Trazabilidad de incumplimientos
  - ⚠️ Complejidad de scheduler
  - ⚠️ Requiere monitoreo de alertas enviadas
  - ⚠️ Posible sobrecarga de notificaciones

---

## 18. Riesgos Específicos

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-SD-UC02-001** | Mensaje síncrono bloquea respuesta | 3 | 4 | 12 | Async para operaciones no críticas | Architect |
| **RISK-SD-UC02-002** | Fragmento par no sincroniza correctamente | 2 | 4 | 8 | Join conditions explícitas + tests | Tech Lead |
| **RISK-SD-UC02-003** | Timings desactualizados vs. realidad | 3 | 3 | 9 | Automated benchmarks en CI/CD | SRE Lead |
| **RISK-SD-UC02-004** | Mensaje asíncrono se pierde | 2 | 4 | 8 | At-least-once delivery + DLQ | Integration Lead |
| **RISK-SD-UC02-005** | Transacción ACID falla parcialmente | 2 | 5 | 10 | Rollback automático + retry | DBA Lead |
| **RISK-SD-UC02-006** | EXIF sanitization no elimina todos los metadatos | 2 | 5 | 10 | Doble validación + testing exhaustivo | Security Engineer |
| **RISK-SD-UC02-007** | Location generalization revela ubicación exacta | 2 | 5 | 10 | Algoritmo robusto + audit | Security Engineer |
| **RISK-SD-UC02-008** | Sync offline pierde datos | 2 | 5 | 10 | CRDTs + local backup + retry | KIDŌ Lead |
| **RISK-SD-UC02-009** | Alertas no se programan correctamente | 3 | 4 | 12 | Testing de scheduler + monitoring | SRE Lead |
| **RISK-SD-UC02-010** | Legal Hold no se activa automáticamente | 2 | 5 | 10 | Invariante + testing + audit | Legal Counsel |

---

## 19. Evolución hacia el Final Class Design

### 19.1. Mapeo de Lifelines a Clases

| Lifeline | Clase en Final Class Design | Método |
|----------|----------------------------|--------|
| **RegistrationCoordinator** | `RegistrationCoordinatorService` | `registerEquinoNN(command)` |
| **AuthenticationValidator** | `AuthenticationValidatorService` | `validateToken(token)` |
| **AuthorizationValidator** | `AuthorizationValidatorService` | `checkPermission(claims, action)` |
| **PhotoValidator** | `PhotoValidatorService` | `validatePhoto(photo)` |
| **EXIFSanitizer** | `EXIFSanitizerService` | `sanitizeEXIF(photo)` |
| **LocationGeneralizer** | `LocationGeneralizerService` | `generalize(coords)` |
| **DescripcionValidator** | `DescripcionValidatorService` | `validateDescripcion(desc)` |
| **EquipoValidator** | `EquipoValidatorService` | `validateEquipo(equipoId)` |
| **CondicionValidator** | `CondicionValidatorService` | `validateCondicion(condicion)` |
| **DIDGenerator** | `DIDGeneratorService` | `generateDIDProvisional()` |
| **CodigoCasoGenerator** | `CodigoCasoGeneratorService` | `generateCodigoCaso()` |
| **DeadlineCalculator** | `DeadlineCalculatorService` | `calculateDeadline(fechaRegistro)` |
| **AlertScheduler** | `AlertSchedulerService` | `scheduleAlerts(alertas)` |
| **PersistenceManager** | `EquinoNNRepository` | `save(equinoNN)` |
| **EventPublisher** | `EventPublisherService` | `publishEvent(event)` |
| **SealingManager** | `SealingManagerService` | `sealEvent(event)` |
| **SyncManager** | `SyncManagerService` | `syncPendingData()` |
| **DenunciaLinker** | `DenunciaLinkerService` | `linkDenuncia(equinoNN, denuncia)` |
| **EquinoNN** | `EquinoNN` (Entity) | `create(command)` |
| **FotoReseña** | `FotoReseña` (Entity) | `create(foto)` |
| **UbicacionGeneralizada** | `UbicacionGeneralizada` (Entity) | `create(ubicacion)` |
| **EquipoRescate** | `EquipoRescate` (Entity) | `create(equipo)` |
| **DenunciaAsociada** | `DenunciaAsociada` (Entity) | `create(denuncia)` |

### 19.2. Mapeo de Mensajes a Métodos

| Mensaje | Método en Clase | Parámetros | Retorno |
|---------|----------------|-----------|---------|
| **MSG-021** | `registerEquinoNN(command)` | CrearEquinoNNCommand | Result<EquinoNNResponse> |
| **MSG-022** | `validateToken(token)` | token: string | Result<Claims> |
| **MSG-026** | `checkPermission(claims, action)` | claims: Claims, action: string | Result<boolean> |
| **MSG-030** | `validatePhoto(photo)` | photo: ImageFile | Result<void> |
| **MSG-032** | `verifyEXIFSanitized(photo)` | photo: ImageFile | Result<boolean> |
| **MSG-034** | `validateDescripcion(desc)` | desc: DescripcionFisica | Result<void> |
| **MSG-037** | `verifyLocationGeneralized(ubicacion)` | ubicacion: UbicacionGeneralizada | Result<boolean> |
| **MSG-039** | `validateEquipo(equipoId)` | equipoId: UUID | Result<void> |
| **MSG-043** | `validateCondicion(condicion)` | condicion: CondicionEquino | Result<void> |
| **MSG-045** | `generateDIDProvisional()` | — | Result<DIDProvisional> |
| **MSG-050** | `generateCodigoCaso()` | — | Result<CodigoCasoNN> |
| **MSG-053** | `calculateDeadline(fechaRegistro)` | fechaRegistro: Date | Result<DeadlineRegularizacion> |
| **MSG-056** | `scheduleAlerts(alertas)` | alertas: AlertaRegularizacion[] | Result<void> |
| **MSG-066** | `persistEquinoNN(equinoNN, foto, ubicacion, equipo)` | equinoNN: EquinoNN, foto: FotoReseña, ubicacion: UbicacionGeneralizada, equipo: EquipoRescate | Result<void> |
| **MSG-077** | `publishEvent(event)` | event: DomainEvent | Result<void> |
| **MSG-081** | `sealEvent(event)` | event: DomainEvent | Result<LTVArchive> |
| **MSG-ALT-DEN-001** | `linkDenuncia(equinoNN, denuncia)` | equinoNN: EquinoNN, denuncia: DenunciaAsociada | Result<void> |

### 19.3. Consideraciones de Diseño

| Aspecto | Consideración | Impacto en Class Design |
|---------|---------------|------------------------|
| **Stateless Controls** | Todos los Controls son stateless | Singleton scope, thread-safe |
| **Aggregate Root** | EquinoNN es Aggregate Root | Transacciones pasan por EquinoNN |
| **Value Objects** | DIDProvisional, CodigoCasoNN son inmutables | Immutable classes, equality by value |
| **Domain Events** | EquinoNNCreado es evento de dominio | Event sourcing pattern |
| **Repository Pattern** | PersistenceManager usa Repository | Interface + implementation |
| **Service Layer** | Controls son services | @Service annotation, transactional |
| **Dependency Injection** | Controls injected en Coordinator | Constructor injection |
| **Error Handling** | Result pattern para errores | Result<T, E> type |
| **Offline-First** | SyncManager maneja offline | CRDTs + SQLCipher |
| **Privacy by Design** | EXIFSanitizer, LocationGeneralizer | Automatic sanitization |

---

## 20. Referencias Cruzadas

### 20.1. Documentos del EPIC 01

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

### 20.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `09_Cryptographic_Standards.md` | PQC + LTV en MSG-083, MSG-084, MSG-088 |
| `10_AI_Ethics_Standards.md` | ML en DuplicateDetector |
| `11_Privacy_Framework.md` | Privacidad en mensajes |
| `Security_Threat_Model.md` | Amenazas STRIDE |

### 20.3. Estándares Externos

| Estándar | Organización | URL | Aplicación |
|----------|--------------|-----|------------|
| **UML 2.5** | OMG | https://www.omg.org/spec/UML/ | Notación de diagramas |
| **ISO/IEC/IEEE 29148** | ISO | https://www.iso.org/standard/72083.html | Requirements engineering |
| **RFC 2119** | IETF | https://tools.ietf.org/html/rfc2119 | MUST/SHOULD/MAY |
| **CloudEvents** | CNCF | https://cloudevents.io/ | Formato de eventos |
| **OpenAPI 3.0** | OpenAPI | https://www.openapis.org/ | API contracts |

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
| 1.0 | 2026-12-10 | Gastón Ruiz | Creación inicial del Sequence Diagram con diagrama principal (98 mensajes, 33 lifelines, 5 fragmentos), 6 diagramas de flujos alternativos, 20 diagramas de flujos de excepción, descripción detallada de mensajes, 3 matrices de trazabilidad, consideraciones de concurrencia/performance/seguridad/privacidad/offline-first, 10 ADRs y 10 riesgos |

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
- **Anexo K:** Offline-First Sync Strategy
- **Anexo L:** CRDTs Conflict Resolution Algorithm
- **Anexo M:** UML 2.5 Specification (https://www.omg.org/spec/UML/)
- **Anexo N:** ISO/IEC/IEEE 29148 (https://www.iso.org/standard/72083.html)
- **Anexo O:** CloudEvents Specification (https://cloudevents.io/)
- **Anexo P:** OpenAPI 3.0 Specification (https://www.openapis.org/)

---

<div align="center">
<i>馬 — "Caballo" — El diagrama de secuencia como corazón dinámico del registro de equinos NN en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-02 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🔄 Este documento contiene el diagrama de secuencia del UC UMA-02. Acceso obligatorio para Domain Architects, Tech Leads y desarrolladores.</i>
</div>