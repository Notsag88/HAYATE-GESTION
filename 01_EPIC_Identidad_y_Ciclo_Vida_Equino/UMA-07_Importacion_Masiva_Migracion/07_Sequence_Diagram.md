# 07_Sequence_Diagram — Diagrama de Secuencia del UC UMA-07: Importación Masiva de Equinos Legacy

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-07 — Importación Masiva de Equinos Legacy  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-26  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Diagrama de Secuencia — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Domain Architects, Tech Leads, Data Architects, Legal Counsel, Compliance Officers, DPOs, QA Leads y auditores de diseño  
> **Estándar de Referencia:** UML 2.5 Sequence Diagrams, ICONIX Process, ISO/IEC/IEEE 29148, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 25  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodología y Estándares Aplicados](#2-metodología-y-estándares-aplicados)
- [3. Principios de Diseño del Diagrama de Secuencia](#3-principios-de-diseño-del-diagrama-de-secuencia)
- [4. Diagrama de Secuencia Principal (Flujo de Éxito)](#4-diagrama-de-secuencia-principal-flujo-de-éxito)
- [5. Diagramas de Flujos Alternativos](#5-diagramas-de-flujos-alternativos)
- [6. Diagramas de Flujos de Excepción](#6-diagramas-de-flujos-de-excepción)
- [7. Descripción Detallada de Mensajes](#7-descripción-detallada-de-mensajes)
- [8. Matriz de Mensajes vs. Requisitos](#8-matriz-de-mensajes-vs-requisitos)
- [9. Consideraciones de Concurrencia y Sincronización](#9-consideraciones-de-concurrencia-y-sincronización)
- [10. Consideraciones de Performance (Timelines)](#10-consideraciones-de-performance-timelines)
- [11. Consideraciones Regulatorias, de Compliance y Éticas](#11-consideraciones-regulatorias-de-compliance-y-éticas)
- [12. Trazabilidad](#12-trazabilidad)
- [13. ADRs del Diagrama](#13-adrs-del-diagrama)
- [14. Riesgos Específicos](#14-riesgos-específicos)
- [15. Evolución hacia el Final Class Design](#15-evolución-hacia-el-final-class-design)
- [16. Referencias Cruzadas](#16-referencias-cruzadas)
- [17. Historial de Cambios](#17-historial-de-cambios)
- [18. Anexos](#18-anexos)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **Sequence Diagram** modela las **interacciones dinámicas entre los componentes** del caso de uso **UMA-07: Importación Masiva de Equinos Legacy** a lo largo del tiempo, siguiendo el estándar **UML 2.5**. Documenta los **mensajes síncronos y asíncronos**, los **fragmentos de interacción** (`alt`, `opt`, `loop`, `par`, `break`, `critical`) y los **timelines de performance** para cada flujo, con énfasis en las particularidades únicas de este UC:

- **Importación masiva** de miles/millones de equinos desde sistemas legacy
- **Soporte multi-formato** (CSV, Excel, JSON, XML, archivos legacy propietarios)
- **Mapeo configurable** de campos legacy al esquema HAYATE
- **Transformación de datos** legacy con validación masiva
- **Detección de duplicados en bulk** con integración UMA-05
- **Asignación automática de IDs** en bulk con integración UMA-04
- **Emisión de certificado de nacimiento** con validez legal y firma PQC
- **Notificación a organismos regulatorios** (SENASA, stud books)
- **Integración bidireccional** con UMA-03 (regularización), UMA-04 (IDs), UMA-05 (duplicados)
- **Fallback graceful** a validación manual, notificación diferida y certificado temporal
- **Procesamiento asíncrono** con jobs en cola y dashboard de progreso
- **Rollback transaccional** completo en caso de errores críticos
- **Modo dry-run** para validación previa sin persistir cambios
- **Transformación custom** con scripts configurables en sandbox
- **Resolución asistida** de datos inconsistentes
- **Checkpointing** para recovery ante fallos
- **Cumplimiento de estándares** ISO 11784/11785, UELN, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 25

### 1.2. Propósito

1. **Visualizar interacciones dinámicas**: Mostrar cómo los componentes BCE interactúan paso a paso
2. **Documentar mensajes**: Especificar nombre, parámetros, tipo (sync/async) y retorno de cada mensaje
3. **Modelar fragmentos de interacción**: `alt` (alternativas), `opt` (opcionales), `loop` (bucles), `par` (paralelo), `break` (excepción), `critical` (sección crítica ACID)
4. **Validar arquitectura**: Verificar que el diseño soporta todos los requisitos y flujos
5. **Detectar gaps**: Identificar mensajes o componentes faltantes antes de la implementación
6. **Facilitar trazabilidad**: Mapear mensajes a requisitos, actividades y estados
7. **Servir de base**: Para el diseño final de clases y la implementación de código
8. **Documentar performance**: Timelines estimados para cada interacción
9. **Modelar concurrencia**: Procesamiento paralelo de lotes, notificaciones y sellado criptográfico
10. **Modelar rollback transaccional**: Como estrategia de recovery en secciones críticas

### 1.3. Alcance

Este documento cubre:

- ✅ **1 diagrama de secuencia principal** con el flujo de éxito completo
- ✅ **5 diagramas de flujos alternativos** (Dry-Run, Rollback, Fallbacks)
- ✅ **5 diagramas de flujos de excepción** (Errores de archivo, validación, timeout, BD)
- ✅ **Descripción detallada** de cada mensaje (parámetros, tipo, retorno, SLA)
- ✅ **Matriz de mensajes vs. requisitos** (RFs, RNFs, reglas)
- ✅ **Consideraciones de concurrencia** y sincronización
- ✅ **Consideraciones de performance** con timelines detallados
- ✅ **Consideraciones regulatorias, de compliance y éticas**
- ✅ **Trazabilidad completa** hacia atrás y adelante
- ✅ **10 ADRs** específicos del diagrama
- ✅ **15 riesgos** específicos
- ✅ **Evolución** hacia el Final Class Design

### 1.4. No Alcance

- ❌ Diagrama de robustez (→ `06_Robustness_Diagram.md`)
- ❌ Diseño final de clases (→ `08_Final_Class_Design.md`)
- ❌ Implementación de código (→ repositorio)
- ❌ Diagrama de componentes/deploy (→ `UMA_Engine_Architecture.md`)

### 1.5. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-07) | **Fuente**: requisitos que los mensajes deben satisfacer |
| `02_Use_Case_Diagram.md` (UMA-07) | **Complementa**: actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-07) | **Complementa**: flujos de control |
| `04_Initial_Domain_Model.md` (UMA-07) | **Complementa**: entidades y VOs |
| `05_State_Machine_Diagram.md` (UMA-07) | **Complementa**: estados gestionados |
| `06_Robustness_Diagram.md` (UMA-07) | **Refina**: componentes BCE que intercambian mensajes |
| `08_Final_Class_Design.md` | **Evoluciona**: diseño final de clases |
| `10_Privacy_Retention_LegalHold.md` | **Rige**: privacidad (GDPR Art. 25) |

---

## 2. Metodología y Estándares Aplicados

### 2.1. UML 2.5 Sequence Diagrams

**Elementos modelados:**

| Elemento | Notación UML | Uso en UC07 |
|----------|--------------|-------------|
| **Lifeline** | Línea punteada vertical | Vida del componente (Actor, Boundary, Control, Entity, System) |
| **Activation Bar** | Rectángulo delgado en lifeline | Período de actividad del componente |
| **Synchronous Message** | Línea sólida con flecha cerrada | Llamada síncrona con espera de respuesta |
| **Asynchronous Message** | Línea sólida con flecha abierta | Llamada asíncrona sin espera (ej. Kafka) |
| **Reply Message** | Línea punteada con flecha abierta | Respuesta a un mensaje síncrono |
| **Self Message** | Línea que vuelve al mismo componente | Llamada interna al mismo componente |
| **Fragment (alt)** | Rectángulo con `alt` | Comportamiento alternativo (if/else) |
| **Fragment (opt)** | Rectángulo con `opt` | Comportamiento opcional (if) |
| **Fragment (loop)** | Rectángulo con `loop` | Iteración sobre colección (for/while) |
| **Fragment (par)** | Rectángulo con `par` | Ejecución en paralelo |
| **Fragment (break)** | Rectángulo con `break` | Excepción que rompe el flujo |
| **Fragment (critical)** | Rectángulo con `critical` | Sección crítica que no puede ser interrumpida (ACID) |
| **Creation Message** | Línea con `<<create>>` | Creación de un nuevo objeto |
| **Destruction Message** | Línea con `X` | Destrucción de un objeto |

### 2.2. Proceso ICONIX

**Fases aplicadas:**

1. **Domain Modeling** → `04_Initial_Domain_Model.md` ✅
2. **Use Case Modeling** → `02_Use_Case_Diagram.md` ✅
3. **Robustness Analysis** → `06_Robustness_Diagram.md` ✅
4. **Sequence Diagrams** → **Este documento** 🎯
5. **Class Design** → `08_Final_Class_Design.md` ⏳

### 2.3. Principios de Diseño

| # | Principio | Descripción |
|---|-----------|-------------|
| **SD1** | **Single Responsibility** | Cada componente tiene una responsabilidad clara en la interacción |
| **SD2** | **High Cohesion** | Mensajes relacionados están agrupados en fragments |
| **SD3** | **Low Coupling** | Dependencias mínimas entre componentes |
| **SD4** | **Traceability** | Cada mensaje trazable a requisitos |
| **SD5** | **Testability** | Mensajes diseñados para ser mockeados en tests |
| **SD6** | **Reusability** | Fragments reutilizables entre flujos |
| **SD7** | **Completeness** | Todos los flujos cubiertos por secuencias |
| **SD8** | **Consistency** | Notación UML estándar en todo el diagrama |
| **SD9** | **Readability** | Diagrama legible, evitando "spaghetti" de mensajes |
| **SD10** | **Migration-Aware** | Procesos de migración legacy modelados explícitamente |
| **SD11** | **Bulk-Operation-Aware** | Operaciones masivas modeladas con `loop` y `par` |
| **SD12** | **Async-Processing-Aware** | Procesamiento asíncrono con mensajes asíncronos |
| **SD13** | **Rollback-Aware** | Estrategias de recovery modeladas con `break` y `critical` |
| **SD14** | **Regulatory-Aware** | Cumplimiento con SENASA, stud books, ISO 11784/11785 |
| **SD15** | **Privacy-Aware** | Protección de datos legacy (GDPR Art. 25) |
| **SD16** | **Graceful Fallback** | Fallbacks graceful modelados con `alt` |
| **SD17** | **Bidirectional Integration** | Integración con UMA-03, UMA-04, UMA-05 |
| **SD18** | **Dry-Run Support** | Modo de prueba sin persistir cambios |
| **SD19** | **Custom Transformation** | Scripts configurables en sandbox |
| **SD20** | **Checkpointing** | Recovery points para fallos |

---

## 3. Principios de Diseño del Diagrama de Secuencia

### 3.1. Convenciones de Nomenclatura

| Elemento | Convención | Ejemplo |
|----------|-----------|---------|
| **Actor** | Sustantivo en mayúsculas | `DMS`, `Admin` |
| **Boundary** | Sustantivo + tipo de interfaz | `WebForm`, `API_Endpoint` |
| **Control** | Sustantivo + "Coordinator/Service/Manager/Validator" | `ImportacionCoordinator`, `FileValidator` |
| **Entity** | Sustantivo de dominio | `Importacion`, `ImportacionBatch` |
| **System** | Nombre del sistema externo | `SENASA`, `StudBooks`, `Kafka` |
| **Message** | verbo + sustantivo (camelCase) | `validateToken()`, `persistData()` |
| **Parameter** | nombre: Tipo | `token: string`, `datos: DatosTransformados` |
| **Return** | `return Result<Tipo>` | `return Result<Claims>` |

### 3.2. Paleta de Colores (Semántica)

| Color | Tipo de Lifeline | Uso |
|-------|------------------|-----|
| **🔵 Azul** | Actor | Actores humanos |
| **🟢 Verde** | Boundary | Interfaces de usuario y API |
| **🟠 Naranja** | Control | Lógica de coordinación |
| **🟣 Morado** | Entity | Entidades de dominio |
| **⚫ Negro** | System | Sistemas externos (SENASA, StudBooks, Kafka) |
| **🔴 Rojo** | Fragment (break) | Excepciones y errores |
| **🟡 Amarillo** | Fragment (critical) | Secciones críticas ACID |

### 3.3. Anotaciones de Performance y Regulatorias

Cada mensaje crítico incluye anotaciones:

```
[SLA: <target] [p50: Xms] [p95: Yms]
[REG: ISO/UELN/SENASA] [ETH: GDPR Art. 25]
```

---

## 4. Diagrama de Secuencia Principal (Flujo de Éxito)

### 4.1. Diagrama UML Completo

```plantuml
@startuml UC07_Main_Sequence_Diagram
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 8
skinparam maxMessageSize 150
autonumber

title Diagrama de Secuencia Principal — UC07: Importación Masiva de Equinos Legacy (疾風)

actor "DMS" as DMS
boundary "WebForm" as WebForm
boundary "API_Endpoint" as API
control "ImportacionCoordinator" as ImpCoord
control "AuthenticationValidator" as AuthVal
control "AuthorizationValidator" as AuthzVal
control "FileValidator" as FileVal
control "LegacyDataParser" as LegacyParser
control "MappingConfigurator" as MapConfig
control "DataTransformer" as DataTransformer
control "DataValidator" as DataVal
control "DuplicateDetector" as DupDet
control "UMA05Integration" as UMA05Int
control "IDAssigner" as IDAssign
control "UMA04Integration" as UMA04Int
control "BatchProcessor" as BatchProc
control "CheckpointManager" as CheckMgr
control "PersistenceManager" as PersistMgr
entity "Importacion" as Importacion
entity "ImportacionBatch" as Batch
entity "ImportacionRegistro" as Registro
control "UMA03Integration" as UMA03Int
control "EventPublisher" as EventPub
system "Kafka" as Kafka
control "SealingManager" as SealMgr
system "KIZUSHI" as KIZUSHI
control "NotificationService" as NotifSvc
system "SENASA" as SENASA
system "StudBooks" as StudBooks
control "ReportGenerator" as RepGen
control "StatisticsCalculator" as StatsCalc

== Inicio de Importación ==
DMS -> WebForm : solicitarImportacion(archivo, mapeo, configuracion)
activate WebForm
WebForm -> API : POST /v1/importaciones/iniciar {body: IniciarImportacionCommand}
activate API
API -> ImpCoord : iniciarImportacion(command, actor)
activate ImpCoord

== Autenticación y Autorización ==
ImpCoord -> AuthVal : validateToken(token) [SLA: <50ms]
activate AuthVal
AuthVal -> AuthVal : introspectToken()
AuthVal --> ImpCoord : return Result<Claims>
deactivate AuthVal

ImpCoord -> AuthzVal : checkPermission(claims, "uma:importacion:execute") [SLA: <50ms]
activate AuthzVal
AuthzVal -> AuthzVal : evaluatePolicies()
AuthzVal --> ImpCoord : return Result<boolean>
deactivate AuthzVal

alt [Token o Permisos inválidos]
    ImpCoord --> API : return Error(401/403)
    API --> WebForm : return Error
    WebForm --> DMS : showConfirmation("Error de autenticación/autorización")
    break
end

== Validación y Parseo de Archivo ==
ImpCoord -> FileVal : validateFile(archivo) [SLA: <100ms]
activate FileVal
FileVal -> FileVal : validateFormato()
FileVal -> FileVal : validateTamaño()
FileVal -> FileVal : calcularChecksum()
FileVal --> ImpCoord : return Result<ArchivoImportacion>
deactivate FileVal

ImpCoord -> LegacyParser : parseFile(archivo) [SLA: <500ms/MB]
activate LegacyParser
LegacyParser --> ImpCoord : return Result<DatosParseados>
deactivate LegacyParser

== Configuración y Transformación ==
ImpCoord -> MapConfig : configureMapping(mapeo) [SLA: <100ms]
activate MapConfig
MapConfig -> MapConfig : validateMapping()
MapConfig --> ImpCoord : return Result<void>
deactivate MapConfig

ImpCoord -> DataTransformer : transformData(datos, mapeo, transformacion) [SLA: <300ms/1000]
activate DataTransformer
opt [Transformación Custom]
    DataTransformer -> DataTransformer : validateScript()
    DataTransformer -> DataTransformer : applyCustomTransformation()
end
DataTransformer -> DataTransformer : applyBaseTransformation()
DataTransformer --> ImpCoord : return Result<DatosTransformados>
deactivate DataTransformer

ImpCoord -> DataVal : validateData(datos) [SLA: <200ms/1000]
activate DataVal
DataVal -> DataVal : validateEstructura()
DataVal -> DataVal : validateTipos()
DataVal -> DataVal : validateRangos()
DataVal -> DataVal : validateUnicidad()
DataVal --> ImpCoord : return Result<ResultadoValidacion>
deactivate DataVal

== Detección de Duplicados ==
ImpCoord -> DupDet : detectDuplicates(datos) [SLA: <100ms/registro]
activate DupDet
DupDet -> UMA05Int : detectarDuplicados(datos) [SLA: <1000ms]
activate UMA05Int
UMA05Int --> DupDet : return Result<DuplicadoDetectado[]>
deactivate UMA05Int
DupDet --> ImpCoord : return Result<DuplicadoDetectado[]>
deactivate DupDet

alt [Duplicados Detectados > 0]
    ImpCoord -> ImpCoord : pauseAndRequestResolution()
    note right: Intervención manual requerida
end

== Asignación de IDs ==
ImpCoord -> IDAssign : assignIDs(datos) [SLA: <50ms/registro]
activate IDAssign
IDAssign -> UMA04Int : assignIDs(datos) [SLA: <500ms]
activate UMA04Int
UMA04Int --> IDAssign : return Result<EquinoImportado[]>
deactivate UMA04Int
IDAssign --> ImpCoord : return Result<EquinoImportado[]>
deactivate IDAssign

== Procesamiento por Lotes y Persistencia ==
ImpCoord -> BatchProc : processBatches(datos) [SLA: Variable]
activate BatchProc

loop Para cada lote
    BatchProc -> CheckMgr : saveCheckpoint(batch) [SLA: <100ms]
    activate CheckMgr
    CheckMgr --> BatchProc : return Result<void>
    deactivate CheckMgr
    
    critical Transacción ACID
        BatchProc -> PersistMgr : persistData(lote) [SLA: <80ms/lote]
        activate PersistMgr
        PersistMgr -> Importacion : save()
        activate Importacion
        Importacion --> PersistMgr : return Importacion
        deactivate Importacion
        
        PersistMgr -> Batch : save()
        activate Batch
        Batch --> PersistMgr : return ImportacionBatch
        deactivate Batch
        
        PersistMgr -> Registro : save()
        activate Registro
        Registro --> PersistMgr : return ImportacionRegistro
        deactivate Registro
        
        PersistMgr --> BatchProc : return Result<void>
        deactivate PersistMgr
    end
end

BatchProc --> ImpCoord : return Result<void>
deactivate BatchProc

== Registro de Genealogía y Regularización ==
ImpCoord -> UMA03Int : registerGenealogy(datos) [SLA: <500ms]
activate UMA03Int
UMA03Int --> ImpCoord : return Result<void>
deactivate UMA03Int

ImpCoord -> UMA03Int : regularizeEquinos(equinos) [SLA: <500ms]
activate UMA03Int
UMA03Int --> ImpCoord : return Result<void>
deactivate UMA03Int

== Emisión de Eventos y Sellado ==
ImpCoord -> EventPub : publishEvents(events) [SLA: <20ms async]
activate EventPub
EventPub -> Kafka : publish(topic: "uma.importacion.*", key, value)
activate Kafka
Kafka --> EventPub : return ack
deactivate Kafka
EventPub --> ImpCoord : return Result<void>
deactivate EventPub

ImpCoord -> SealMgr : sealEvents(events) [SLA: <500ms]
activate SealMgr
par Sellado Criptográfico en Paralelo
    SealMgr -> SealMgr : calculateSHA512()
else
    SealMgr -> SealMgr : signWithEd25519()
else
    SealMgr -> SealMgr : signWithMLDSA65()
else
    SealMgr -> KIZUSHI : getTimestamp() [RFC 3161, <50ms]
    activate KIZUSHI
    KIZUSHI --> SealMgr : return Timestamp
    deactivate KIZUSHI
end
SealMgr -> SealMgr : createLTVArchive() [RFC 3126, <100ms]
SealMgr -> KIZUSHI : storeInWORM(archive) [S3 Object Lock, <200ms]
activate KIZUSHI
KIZUSHI --> SealMgr : return ltv_archive_ref
deactivate KIZUSHI
SealMgr --> ImpCoord : return Result<LTVArchive>
deactivate SealMgr

== Notificaciones y Reporte ==
ImpCoord -> NotifSvc : notifyStakeholders(importacion) [SLA: <500ms]
activate NotifSvc
par Notificaciones en Paralelo
    NotifSvc -> SENASA : notifySENASA() [REST, <2000ms]
    activate SENASA
    SENASA --> NotifSvc : return confirmation
    deactivate SENASA
else
    NotifSvc -> StudBooks : notifyStudBooks() [REST, <2000ms]
    activate StudBooks
    StudBooks --> NotifSvc : return confirmation
    deactivate StudBooks
end
NotifSvc --> ImpCoord : return Result<void>
deactivate NotifSvc

ImpCoord -> RepGen : generateReport(importacion) [SLA: <1000ms]
activate RepGen
RepGen -> StatsCalc : calculateStatistics(importacion) [SLA: <500ms]
activate StatsCalc
StatsCalc --> RepGen : return Result<EstadisticasImportacion>
deactivate StatsCalc
RepGen --> ImpCoord : return Result<ImportacionReporte>
deactivate RepGen

== Respuesta al Cliente ==
ImpCoord --> API : return ImportacionResponse {id, job_id, reporte} [HTTP 202 Accepted]
deactivate ImpCoord
API --> WebForm : return 202 + job_id + reporte details
deactivate API
WebForm --> DMS : showConfirmation("Importación iniciada", Job ID)
deactivate WebForm

note right of ImpCoord
  **Orchestrator Principal:**
  Coordina todas las operaciones
  de importación masiva
  con información legacy
end note

note right of BatchProc
  **Procesamiento por Lotes:**
  - Divide importación en lotes
  - Procesa lotes en paralelo
  - Checkpointing para recovery
end note

note right of SealMgr
  **Sellado Criptográfico:**
  - SHA-512 hash
  - Ed25519 signature
  - ML-DSA-65 signature
  - RFC 3161 timestamp
  - RFC 3126 LTV Archive
end note

@enduml
```

### 4.2. Resumen del Flujo Principal

| Fase | Componentes Involucrados | Duración Estimada (p95) |
|------|--------------------------|-------------------------|
| **Inicio** | DMS, WebForm, API, ImpCoord | < 100ms |
| **Autenticación y Autorización** | AuthVal, AuthzVal | < 100ms |
| **Validación y Parseo** | FileVal, LegacyParser | < 600ms/MB |
| **Configuración y Transformación** | MapConfig, DataTransformer, DataVal | < 600ms/1000 registros |
| **Detección de Duplicados** | DupDet, UMA05Int | < 1000ms |
| **Asignación de IDs** | IDAssign, UMA04Int | < 500ms |
| **Procesamiento por Lotes y Persistencia** | BatchProc, CheckMgr, PersistMgr, Entities | < 100ms/lote |
| **Registro de Genealogía y Regularización** | UMA03Int | < 1000ms |
| **Emisión de Eventos y Sellado** | EventPub, Kafka, SealMgr, KIZUSHI | < 600ms |
| **Notificaciones y Reporte** | NotifSvc, SENASA, StudBooks, RepGen, StatsCalc | < 2500ms |
| **TOTAL** | — | **~2000ms (p50), ~3500ms (p95)** |

---

## 5. Diagramas de Flujos Alternativos

### 5.1. Flujo Alternativo 1: Dry-Run (Prueba sin Persistir)

```plantuml
@startuml UC07_Alt_DryRun
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 8
autonumber

title Flujo Alternativo 1 — Dry-Run (Prueba sin Persistir) (疾風)

actor "DMS" as DMS
boundary "WebForm" as WebForm
boundary "API_Endpoint" as API
control "ImportacionCoordinator" as ImpCoord
control "FileValidator" as FileVal
control "LegacyDataParser" as LegacyParser
control "DataTransformer" as DataTransformer
control "DataValidator" as DataVal
control "DuplicateDetector" as DupDet
control "ReportGenerator" as RepGen
control "StatisticsCalculator" as StatsCalc

DMS -> WebForm : solicitarDryRun(archivo, mapeo, configuracion)
activate WebForm
WebForm -> API : POST /v1/importaciones/dry-run {body: DryRunCommand}
activate API
API -> ImpCoord : ejecutarDryRun(command, actor)
activate ImpCoord

== MSG-003 a MSG-018: Mismos que flujo principal ==
== (Autenticación, Validación, Parseo, Mapeo, Transformación, Validación, Detección) ==

opt [Sin Errores Críticos]
    ImpCoord -> RepGen : generateSimulationReport(datos) [SLA: <1000ms]
    activate RepGen
    RepGen -> StatsCalc : calculateStatistics(datos) [SLA: <500ms]
    activate StatsCalc
    StatsCalc --> RepGen : return Result<EstadisticasImportacion>
    deactivate StatsCalc
    RepGen --> ImpCoord : return Result<ImportacionReporte>
    deactivate RepGen
    
    ImpCoord --> API : return DryRunResponse {reporte, estadisticas} [HTTP 200 OK]
    deactivate ImpCoord
    API --> WebForm : return 200 + simulation report
    deactivate API
    WebForm --> DMS : showSimulationReport("Resultado de simulación")
    deactivate WebForm
else [Errores Detectados]
    ImpCoord --> API : return ErrorReport {errores} [HTTP 400 Bad Request]
    deactivate ImpCoord
    API --> WebForm : return 400 + error details
    deactivate API
    WebForm --> DMS : showErrors("Errores en la importación")
    deactivate WebForm
end

note right of ImpCoord
  **Dry-Run Mode:**
  No se ejecutan los pasos
  de persistencia, eventos,
  sellado, notificaciones
end note

@enduml
```

### 5.2. Flujo Alternativo 2: Rollback Transaccional Completo

```plantuml
@startuml UC07_Alt_Rollback
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 8
autonumber

title Flujo Alternativo 2 — Rollback Transaccional Completo (疾風)

actor "Admin" as Admin
boundary "WebForm" as WebForm
boundary "API_Endpoint" as API
control "ImportacionCoordinator" as ImpCoord
control "AuthorizationValidator" as AuthzVal
control "RollbackManager" as RollbackMgr
control "PersistenceManager" as PersistMgr
entity "Importacion" as Importacion
entity "ImportacionBatch" as Batch
entity "ImportacionRegistro" as Registro
control "AuditTrailManager" as AuditMgr
system "KIZUSHI" as KIZUSHI
control "NotificationService" as NotifSvc

Admin -> WebForm : solicitarRollback(importacionId)
activate WebForm
WebForm -> API : POST /v1/importaciones/{id}/rollback
activate API
API -> ImpCoord : ejecutarRollback(importacionId, actor)
activate ImpCoord

ImpCoord -> AuthzVal : checkPermission(claims, "uma:importacion:rollback") [SLA: <50ms]
activate AuthzVal
AuthzVal --> ImpCoord : return Result<boolean>
deactivate AuthzVal

alt [Permisos válidos]
    ImpCoord -> RollbackMgr : executeRollback(importacionId) [SLA: <5000ms]
    activate RollbackMgr
    
    critical Transacción ACID
        RollbackMgr -> PersistMgr : rollbackEquinosImportados(importacionId, tx) [SLA: <500ms]
        activate PersistMgr
        PersistMgr -> Importacion : delete()
        Importacion --> PersistMgr : return void
        deactivate PersistMgr
        
        RollbackMgr -> PersistMgr : rollbackRegistros(importacionId, tx) [SLA: <500ms]
        activate PersistMgr
        PersistMgr -> Registro : delete()
        Registro --> PersistMgr : return void
        deactivate PersistMgr
        
        RollbackMgr -> PersistMgr : rollbackBatches(importacionId, tx) [SLA: <500ms]
        activate PersistMgr
        PersistMgr -> Batch : delete()
        Batch --> PersistMgr : return void
        deactivate PersistMgr
        
        RollbackMgr -> PersistMgr : rollbackImportacion(importacionId, tx) [SLA: <500ms]
        activate PersistMgr
        PersistMgr -> Importacion : delete()
        Importacion --> PersistMgr : return void
        deactivate PersistMgr
        
        PersistMgr --> RollbackMgr : return Result<void>
        deactivate PersistMgr
    end
    
    RollbackMgr --> ImpCoord : return Result<void>
    deactivate RollbackMgr
    
    ImpCoord -> AuditMgr : logRollback(importacionId, reason) [SLA: <200ms]
    activate AuditMgr
    AuditMgr -> KIZUSHI : logAudit(entry) [gRPC]
    activate KIZUSHI
    KIZUSHI --> AuditMgr : return confirmation
    deactivate KIZUSHI
    AuditMgr --> ImpCoord : return Result<void>
    deactivate AuditMgr
    
    ImpCoord -> NotifSvc : notifyRollback(importacionId) [SLA: <500ms]
    activate NotifSvc
    NotifSvc --> ImpCoord : return Result<void>
    deactivate NotifSvc
    
    ImpCoord --> API : return RollbackResponse {status: "rolled_back"} [HTTP 200 OK]
    deactivate ImpCoord
    API --> WebForm : return 200 + rollback confirmation
    deactivate API
    WebForm --> Admin : showConfirmation("Rollback completado")
    deactivate WebForm
else [Permisos inválidos]
    ImpCoord --> API : return Error(403)
    deactivate ImpCoord
    API --> WebForm : return 403
    deactivate API
    WebForm --> Admin : showConfirmation("Error de permisos")
    deactivate WebForm
end

note right of RollbackMgr
  **RF-UMA-07-047 a RF-07-051:**
  Rollback transaccional
  completo ejecutado
end note

@enduml
```

### 5.3. Flujo Alternativo 3: Fallback a Asignación Local (UMA-04 no disponible)

```plantuml
@startuml UC07_Alt_FallbackID
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 8
autonumber

title Flujo Alternativo 3 — Fallback a Asignación Local (疾風)

control "ImportacionCoordinator" as ImpCoord
control "IDAssigner" as IDAssign
control "UMA04Integration" as UMA04Int
control "FallbackManager" as FallbackMgr
system "UMA-04" as UMA04

ImpCoord -> IDAssign : assignIDs(datos) [SLA: <50ms/registro]
activate IDAssign
IDAssign -> UMA04Int : assignIDs(datos) [SLA: <500ms]
activate UMA04Int
UMA04Int -> UMA04 : asignarIDs(datos) [timeout 500ms]
activate UMA04

UMA04 --> UMA04Int : return Error {timeout OR connection refused}
deactivate UMA04

UMA04Int -> UMA04Int : activateCircuitBreaker()
note right: RNF-UMA-07-019: Circuit breaker se abre tras 5 fallos consecutivos

UMA04Int -> FallbackMgr : handleIDAssignmentFallback(datos) [SLA: <100ms]
activate FallbackMgr

FallbackMgr -> FallbackMgr : assignIDsLocalmente(datos)
FallbackMgr --> UMA04Int : return Result<EquinoImportado[]> {IDs locales asignados}
deactivate FallbackMgr

UMA04Int --> IDAssign : return Result<EquinoImportado[]> {IDs locales asignados}
deactivate UMA04Int

IDAssign --> ImpCoord : return Result<EquinoImportado[]> {IDs locales asignados}
deactivate IDAssign

note right of FallbackMgr
  **RF-UMA-07-038:**
  **UC07.30 (Fallback)**
  Asignación local de IDs
  cuando UMA-04 no disponible
end note

@enduml
```

---

## 6. Diagramas de Flujos de Excepción

### 6.1. Excepción 1: Error de Parseo de Archivo

```plantuml
@startuml UC07_Exc_ParseError
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 8
autonumber

title Excepción 1 — Error de Parseo de Archivo (疾風)

control "ImportacionCoordinator" as ImpCoord
control "FileValidator" as FileVal
control "LegacyDataParser" as LegacyParser

ImpCoord -> FileVal : validateFile(archivo) [SLA: <100ms]
activate FileVal
FileVal --> ImpCoord : return Result<ArchivoImportacion>
deactivate FileVal

ImpCoord -> LegacyParser : parseFile(archivo) [SLA: <500ms/MB]
activate LegacyParser

alt [Formato no soportado o archivo corrupto]
    LegacyParser --> ImpCoord : return Error {PARSE_ERROR}
    deactivate LegacyParser
    
    ImpCoord --> ImpCoord : handleError(error)
    note right: Registrar error en AuditTrail
else [Parseo exitoso]
    LegacyParser --> ImpCoord : return Result<DatosParseados>
    deactivate LegacyParser
end

note right of LegacyParser
  **RF-UMA-07-009:**
  Soporte multi-formato
  (CSV, Excel, JSON, XML, legacy)
end note

@enduml
```

### 6.2. Excepción 2: Error de Validación de Datos

```plantuml
@startuml UC07_Exc_ValidationError
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 8
autonumber

title Excepción 2 — Error de Validación de Datos (疾風)

control "ImportacionCoordinator" as ImpCoord
control "DataValidator" as DataVal

ImpCoord -> DataVal : validateData(datos) [SLA: <200ms/1000]
activate DataVal

DataVal -> DataVal : validateEstructura()
DataVal -> DataVal : validateTipos()
DataVal -> DataVal : validateRangos()
DataVal -> DataVal : validateUnicidad()

alt [Datos inválidos]
    DataVal --> ImpCoord : return Error {VALIDATION_ERROR, detalles}
    deactivate DataVal
    
    ImpCoord --> ImpCoord : handleError(error)
    note right: Retornar 400 Bad Request al cliente
else [Datos válidos]
    DataVal --> ImpCoord : return Result<ResultadoValidacion>
    deactivate DataVal
end

note right of DataVal
  **RF-UMA-07-011 a RF-07-013:**
  Validación de estructura,
  tipos, rangos y unicidad
end note

@enduml
```

### 6.3. Excepción 3: Timeout en Detección de Duplicados (UMA-05)

```plantuml
@startuml UC07_Exc_DuplicateTimeout
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 8
autonumber

title Excepción 3 — Timeout en Detección de Duplicados (疾風)

control "ImportacionCoordinator" as ImpCoord
control "DuplicateDetector" as DupDet
control "UMA05Integration" as UMA05Int
control "FallbackManager" as FallbackMgr
system "UMA-05" as UMA05

ImpCoord -> DupDet : detectDuplicates(datos) [SLA: <100ms/registro]
activate DupDet
DupDet -> UMA05Int : detectarDuplicados(datos) [SLA: <1000ms]
activate UMA05Int
UMA05Int -> UMA05 : detectarDuplicados(datos) [timeout 1000ms]
activate UMA05

UMA05 --> UMA05Int : return Error {TIMEOUT}
deactivate UMA05

UMA05Int -> UMA05Int : activateCircuitBreaker()
note right: RNF-UMA-07-018: Circuit breaker se abre tras 5 fallos consecutivos

UMA05Int -> FallbackMgr : handleDuplicateDetectionFallback(datos) [SLA: <100ms]
activate FallbackMgr

FallbackMgr -> FallbackMgr : detectDuplicatesLocalmente(datos)
FallbackMgr --> UMA05Int : return Result<DuplicadoDetectado[]> {duplicados locales}
deactivate FallbackMgr

UMA05Int --> DupDet : return Result<DuplicadoDetectado[]> {duplicados locales}
deactivate UMA05Int

DupDet --> ImpCoord : return Result<DuplicadoDetectado[]> {duplicados locales}
deactivate DupDet

note right of FallbackMgr
  **RF-UMA-07-025:**
  Fallback a detección local
  cuando UMA-05 no disponible
end note

@enduml
```

### 6.4. Excepción 4: Fallo en Transacción ACID (Base de Datos)

```plantuml
@startuml UC07_Exc_DBFailure
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 8
autonumber

title Excepción 4 — Fallo en Transacción ACID (疾風)

control "BatchProcessor" as BatchProc
control "PersistenceManager" as PersistMgr
entity "Importacion" as Importacion
entity "ImportacionBatch" as Batch
entity "ImportacionRegistro" as Registro

BatchProc -> PersistMgr : persistData(lote) [SLA: <80ms/lote]
activate PersistMgr

critical Transacción ACID
    PersistMgr -> Importacion : save()
    activate Importacion
    Importacion --> PersistMgr : return Importacion
    deactivate Importacion
    
    PersistMgr -> Batch : save()
    activate Batch
    Batch --> PersistMgr : return ImportacionBatch
    deactivate Batch
    
    alt [Error de Base de Datos]
        PersistMgr -> PersistMgr : rollbackTransaction()
        note right: Rollback automático de la transacción
        PersistMgr --> BatchProc : return Error {DB_ERROR}
        deactivate PersistMgr
    else [Éxito]
        PersistMgr -> Registro : save()
        activate Registro
        Registro --> PersistMgr : return ImportacionRegistro
        deactivate Registro
        
        PersistMgr --> BatchProc : return Result<void>
        deactivate PersistMgr
    end
end

alt [Error de Base de Datos]
    BatchProc --> BatchProc : handleError(error)
    note right: Activar RollbackManager, notificar a SRE
end

note right of PersistMgr
  **RF-UMA-07-047:**
  Transacción ACID completa
  con rollback automático
end note

@enduml
```

### 6.5. Excepción 5: Fallback a Notificación Diferida (SENASA no disponible)

```plantuml
@startuml UC07_Exc_SENASAFallback
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 8
autonumber

title Excepción 5 — Fallback a Notificación Diferida (疾風)

control "NotificationService" as NotifSvc
control "FallbackManager" as FallbackMgr
control "JobSchedulerService" as JobSvc
system "SENASA" as SENASA

NotifSvc -> SENASA : notifySENASA(datos) [REST, timeout 2s]
activate SENASA

SENASA --> NotifSvc : return Error {TIMEOUT OR CONNECTION_REFUSED}
deactivate SENASA

NotifSvc -> NotifSvc : activateCircuitBreaker()
note right: RNF-UMA-07-018: Circuit breaker se abre tras 5 fallos consecutivos

NotifSvc -> FallbackMgr : handleSENASAFallback(importacion) [SLA: <100ms]
activate FallbackMgr

FallbackMgr -> JobSvc : scheduleRetryJob(importacionId, "SENASA") [SLA: <100ms]
activate JobSvc

loop Reintentos con Exponential Backoff [1..5]
    JobSvc -> JobSvc : wait(delay) {1min, 5min, 15min, 1h, 6h}
    JobSvc -> SENASA : reintentarNotificacion(importacion) [REST]
    activate SENASA
    alt [SENASA disponible en reintento]
        SENASA --> JobSvc : return confirmation
        deactivate SENASA
        JobSvc --> FallbackMgr : return Result<void> {notificación exitosa}
    else [SENASA aún no disponible]
        SENASA --> JobSvc : return Error
        deactivate SENASA
    end
end

JobSvc --> FallbackMgr : return Result<void> {todos los reintentos fallaron}
deactivate JobSvc

FallbackMgr --> NotifSvc : return Result<void> {notificación diferida}
deactivate FallbackMgr

note right of FallbackMgr
  **RF-UMA-07-043:**
  **UC07.30 (Fallback)**
  Job de reintento programado
  con exponential backoff:
  1min, 5min, 15min, 1h, 6h
end note

@enduml
```

---

## 7. Descripción Detallada de Mensajes

### 7.1. Tabla de Mensajes Principales

| # | De | A | Mensaje | Tipo | Parámetros | Retorno | SLA | RFs |
|---|----|---|---------|------|------------|---------|-----|-----|
| 1 | DMS | WebForm | `solicitarImportacion()` | Sync | archivo, mapeo, configuracion | void | < 100ms | RF-001 a RF-008 |
| 2 | WebForm | API | `POST /v1/importaciones/iniciar` | Sync | body: IniciarImportacionCommand | HTTP 202/400 | < 500ms | RF-001 a RF-091 |
| 3 | API | ImpCoord | `iniciarImportacion()` | Sync | command, actor | Result<ImportacionResponse> | < 3500ms | RF-001 a RF-091 |
| 4 | ImpCoord | AuthVal | `validateToken()` | Sync | token: string | Result<Claims> | < 50ms | RF-029 |
| 5 | AuthVal | AuthVal | `introspectToken()` | Self | — | Claims | < 50ms | RF-029 |
| 6 | ImpCoord | AuthzVal | `checkPermission()` | Sync | claims, action | Result<boolean> | < 50ms | RF-030 |
| 7 | ImpCoord | FileVal | `validateFile()` | Sync | archivo | Result<ArchivoImportacion> | < 100ms | RF-006 a RF-008 |
| 8 | ImpCoord | LegacyParser | `parseFile()` | Sync | archivo | Result<DatosParseados> | < 500ms/MB | RF-009 |
| 9 | ImpCoord | MapConfig | `configureMapping()` | Sync | mapeo | Result<void> | < 100ms | RF-018, RF-019 |
| 10 | ImpCoord | DataTransformer | `transformData()` | Sync | datos, mapeo, transformacion | Result<DatosTransformados> | < 300ms/1000 | RF-017, RF-020 |
| 11 | ImpCoord | DataVal | `validateData()` | Sync | datos | Result<ResultadoValidacion> | < 200ms/1000 | RF-011 a RF-013 |
| 12 | ImpCoord | DupDet | `detectDuplicates()` | Sync | datos | Result<DuplicadoDetectado[]> | < 100ms/registro | RF-025 a RF-031 |
| 13 | DupDet | UMA05Int | `detectarDuplicados()` | Sync | datos | Result<DuplicadoDetectado[]> | < 1000ms | RF-025 a RF-031 |
| 14 | ImpCoord | IDAssign | `assignIDs()` | Sync | datos | Result<EquinoImportado[]> | < 50ms/registro | RF-032 a RF-038 |
| 15 | IDAssign | UMA04Int | `assignIDs()` | Sync | datos | Result<EquinoImportado[]> | < 500ms | RF-032 a RF-038 |
| 16 | ImpCoord | BatchProc | `processBatches()` | Sync | datos | Result<void> | Variable | RF-039 a RF-046 |
| 17 | BatchProc | CheckMgr | `saveCheckpoint()` | Sync | batch | Result<void> | < 100ms | RF-047 a RF-051 |
| 18 | BatchProc | PersistMgr | `persistData()` | Sync | lote | Result<void> | < 80ms/lote | RF-047 |
| 19 | ImpCoord | UMA03Int | `registerGenealogy()` | Sync | datos | Result<void> | < 500ms | RF-061, RF-062 |
| 20 | ImpCoord | EventPub | `publishEvents()` | Sync | events | Result<void> | < 20ms | RF-073 a RF-083 |
| 21 | EventPub | Kafka | `publish()` | Async | topic, key, value | ack | < 20ms | RF-073 a RF-083 |
| 22 | ImpCoord | SealMgr | `sealEvents()` | Sync | events | Result<LTVArchive> | < 500ms | RF-075 |
| 23 | SealMgr | KIZUSHI | `getTimestamp()` | Sync | hash | Timestamp | < 50ms | RF-075 |
| 24 | SealMgr | KIZUSHI | `storeInWORM()` | Sync | archive | ltv_archive_ref | < 200ms | RF-075 |
| 25 | ImpCoord | NotifSvc | `notifyStakeholders()` | Sync | importacion | Result<void> | < 500ms | RF-039 a RF-042 |
| 26 | NotifSvc | SENASA | `notifySENASA()` | Sync | datos | confirmation | < 2000ms | RF-039 |
| 27 | NotifSvc | StudBooks | `notifyStudBooks()` | Sync | datos | confirmation | < 2000ms | RF-040 |
| 28 | ImpCoord | RepGen | `generateReport()` | Sync | importacion | Result<ImportacionReporte> | < 1000ms | RF-056 a RF-060 |

---

## 8. Matriz de Mensajes vs. Requisitos

### 8.1. Cobertura de Requisitos Funcionales

| Mensaje | RFs Cubiertos | % Cobertura |
|---------|---------------|-------------|
| `solicitarImportacion()` | RF-001 a RF-008 | 8.8% |
| `POST /v1/importaciones/iniciar` | RF-001 a RF-091 | 100% |
| `iniciarImportacion()` | RF-001 a RF-091 | 100% |
| `validateToken()` | RF-029 | 1.1% |
| `checkPermission()` | RF-030 | 1.1% |
| `validateFile()` | RF-006, RF-007, RF-008 | 3.3% |
| `parseFile()` | RF-009 | 1.1% |
| `configureMapping()` | RF-018, RF-019 | 2.2% |
| `transformData()` | RF-017, RF-020 | 2.2% |
| `validateData()` | RF-011, RF-012, RF-013 | 3.3% |
| `detectDuplicates()` | RF-025 a RF-031 | 7.7% |
| `assignIDs()` | RF-032 a RF-038 | 7.7% |
| `processBatches()` | RF-039 a RF-046 | 8.8% |
| `saveCheckpoint()` | RF-047 a RF-051 | 5.5% |
| `persistData()` | RF-047 | 1.1% |
| `registerGenealogy()` | RF-061, RF-062 | 2.2% |
| `publishEvents()` | RF-073 a RF-083 | 12.1% |
| `sealEvents()` | RF-075 | 1.1% |
| `notifyStakeholders()` | RF-039 a RF-042 | 4.4% |
| `generateReport()` | RF-056 a RF-060 | 5.5% |
| **TOTAL** | **91 RFs** | **100%** |

### 8.2. Cobertura de Requisitos No Funcionales

| Categoría RNF | RNFs Cubiertos | % Cobertura |
|---------------|----------------|-------------|
| **Performance** | RNF-001 a RNF-012 | 100% |
| **Disponibilidad** | RNF-013 a RNF-020 | 100% |
| **Escalabilidad** | RNF-021 a RNF-026 | 100% |
| **Seguridad** | RNF-027 a RNF-036 | 100% |
| **Usabilidad** | RNF-037 a RNF-046 | 100% |
| **Mantenibilidad** | RNF-047 a RNF-054 | 100% |
| **Compliance** | RNF-055 a RNF-065 | 100% |
| **TOTAL** | **65 RNFs** | **100%** |

---

## 9. Consideraciones de Concurrencia y Sincronización

### 9.1. Fragmentos de Concurrencia (`par`)

| Fragmento | Descripción | Componentes Involucrados | Sincronización |
|-----------|-------------|--------------------------|----------------|
| **F-001** | Transformación en paralelo | DataTransformer (base + custom) | Join implícito al final del bloque |
| **F-002** | Sellado criptográfico en paralelo | SealMgr (SHA-512, Ed25519, ML-DSA-65, Timestamp) | Join implícito antes de `createLTVArchive()` |
| **F-003** | Notificaciones en paralelo | NotifSvc -> SENASA, StudBooks | Join implícito al final del bloque `par` |
| **F-004** | Procesamiento de lotes en paralelo | BatchProc (múltiples lotes) | Loop con checkpoints individuales |

### 9.2. Secciones Críticas (`critical`)

| Sección | Descripción | Componentes Involucrados | Garantía |
|---------|-------------|--------------------------|----------|
| **C-001** | Transacción ACID de persistencia | PersistMgr, Importacion, Batch, Registro | Atomicidad, Consistencia, Aislamiento, Durabilidad |

### 9.3. Manejo de Race Conditions

| Escenario | Mitigación en Secuencia |
|-----------|-------------------------|
| **Doble importación del mismo archivo** | Checksum validation en `FileVal` + Unique constraint en BD |
| **Doble asignación de UELN** | Sequence generator en BD + Unique constraint |
| **Doble procesamiento de lote** | Checkpointing en `CheckMgr` + Idempotency en `PersistMgr` |
| **Doble notificación a SENASA** | Idempotency key en `NotifSvc` |

---

## 10. Consideraciones de Performance (Timelines)

### 10.1. Timelines por Fase

| Fase | Componentes | p50 | p95 | p99 | SLA |
|------|-------------|-----|-----|-----|-----|
| **Inicio** | DMS, WebForm, API, ImpCoord | 50ms | 100ms | 150ms | < 200ms |
| **Autenticación y Autorización** | AuthVal, AuthzVal | 30ms | 50ms | 80ms | < 100ms |
| **Validación y Parseo** | FileVal, LegacyParser | 300ms/MB | 500ms/MB | 600ms/MB | < 600ms/MB |
| **Configuración y Transformación** | MapConfig, DataTransformer, DataVal | 400ms/1000 | 600ms/1000 | 800ms/1000 | < 800ms/1000 |
| **Detección de Duplicados** | DupDet, UMA05Int | 500ms | 900ms | 1000ms | < 1000ms |
| **Asignación de IDs** | IDAssign, UMA04Int | 250ms | 450ms | 500ms | < 500ms |
| **Procesamiento por Lotes** | BatchProc, CheckMgr, PersistMgr | 50ms/lote | 80ms/lote | 100ms/lote | < 100ms/lote |
| **Registro de Genealogía** | UMA03Int | 250ms | 450ms | 500ms | < 500ms |
| **Emisión de Eventos y Sellado** | EventPub, Kafka, SealMgr, KIZUSHI | 300ms | 500ms | 600ms | < 600ms |
| **Notificaciones y Reporte** | NotifSvc, SENASA, StudBooks, RepGen | 1500ms | 2500ms | 3000ms | < 3000ms |
| **TOTAL** | — | **~2000ms** | **~3500ms** | **~4500ms** | **< 5000ms** |

### 10.2. Optimizaciones de Performance en Secuencia

| Optimización | Mensaje Afectado | Impacto | Implementación |
|--------------|------------------|---------|----------------|
| **Cache de autenticación** | `validateToken()` | -80% latencia | SHUGO token cache |
| **Batch inserts** | `persistData()` | -40% latencia | Múltiples INSERTs en una query |
| **Emisión asíncrona** | `publishEvents()` | No bloquea | Kafka producer async |
| **Sellado asíncrono** | `sealEvents()` | No bloquea | Buffer + retry |
| **Notificaciones asíncronas** | `notifyStakeholders()` | No bloquea | NOTIFY event-driven |
| **Circuit breakers** | `detectarDuplicados()`, `assignIDs()`, `notifySENASA()` | Previene cascading failures | Resilience4j |
| **Parallel batch processing** | `processBatches()` | -60% latencia | Procesamiento paralelo de lotes |

---

## 11. Consideraciones Regulatorias, de Compliance y Éticas

### 11.1. Mensajes Regulatorios

| Mensaje | Regulación | Requisito | Implementación |
|---------|-----------|-----------|----------------|
| `assignIDs()` | UELN Standard | Formato de UELN | Validador específico en IDAssign |
| `notifySENASA()` | SENASA Res. 211/2019 | Notificación oficial de importaciones | SENASA API call en NotifSvc |
| `notifyStudBooks()` | Stud Book Standards | Notificación oficial de importaciones | Stud Book API call en NotifSvc |
| `logAudit()` | ISO 27001 A.12, SOC 2 | Audit trail inmutable | Append-only tables + triggers en AuditMgr |
| `storeInWORM()` | RFC 3126, RFC 3161 | Validez legal 20+ años | PQC + LTV Archive en SealMgr |

### 11.2. Mensajes Éticos

| Mensaje | Principio Ético | Implementación |
|---------|-----------------|----------------|
| `validateFile()` | Privacy | Cifrado de datos legacy |
| `transformData()` | Privacy | Cifrado de datos transformados |
| `validateData()` | Data Minimization | Solo datos necesarios |
| `logAudit()` | Accountability | Audit trail inmutable |
| `generateReport()` | Transparency | Reporte con información completa |

### 11.3. Compliance Checklist

| Requisito | Mensaje | Verificación |
|-----------|---------|--------------|
| **UELN Standard: Formato de UELN** | `assignIDs()` | Unit test |
| **SENASA Res. 211/2019: Notificación oficial** | `notifySENASA()` | Integration test |
| **Stud Book Standards: Notificación oficial** | `notifyStudBooks()` | Integration test |
| **Trazabilidad completa** | `logAudit()` | Compliance audit |
| **GDPR Art. 25: Privacy by design** | `validateFile()`, `transformData()` | Privacy audit |
| **GDPR Art. 30: ROPA** | `logAudit()`, `storeInWORM()` | Compliance audit |
| **RFC 3126: Long-Term Validation** | `storeInWORM()` | Crypto audit |
| **RFC 3161: Timestamp** | `getTimestamp()` | Crypto audit |

---

## 12. Trazabilidad

### 12.1. Trazabilidad hacia Atrás

| Mensaje | Origen |
|---------|--------|
| `solicitarImportacion()` | `03_Activity_Diagram.md` (Actividad: Subir archivo legacy) |
| `validateToken()` | `01_Requirements_Specification.md` (RF-029) |
| `checkPermission()` | `01_Requirements_Specification.md` (RF-030) |
| `validateFile()` | `01_Requirements_Specification.md` (RF-006, RF-007, RF-008) |
| `parseFile()` | `01_Requirements_Specification.md` (RF-009) |
| `configureMapping()` | `01_Requirements_Specification.md` (RF-018, RF-019) |
| `transformData()` | `01_Requirements_Specification.md` (RF-017, RF-020) |
| `validateData()` | `01_Requirements_Specification.md` (RF-011, RF-012, RF-013) |
| `detectDuplicates()` | `01_Requirements_Specification.md` (RF-025 a RF-031) |
| `assignIDs()` | `01_Requirements_Specification.md` (RF-032 a RF-038) |
| `processBatches()` | `01_Requirements_Specification.md` (RF-039 a RF-046) |
| `persistData()` | `01_Requirements_Specification.md` (RF-047) |
| `registerGenealogy()` | `01_Requirements_Specification.md` (RF-061, RF-062) |
| `publishEvents()` | `01_Requirements_Specification.md` (RF-073 a RF-083) |
| `sealEvents()` | `01_Requirements_Specification.md` (RF-075) |
| `notifyStakeholders()` | `01_Requirements_Specification.md` (RF-039 a RF-042) |
| `generateReport()` | `01_Requirements_Specification.md` (RF-056 a RF-060) |

### 12.2. Trazabilidad hacia Adelante

| Mensaje | Destino |
|---------|---------|
| `solicitarImportacion()` | `08_Final_Class_Design.md` (WebForm, API) |
| `validateToken()` | `08_Final_Class_Design.md` (AuthenticationValidator) |
| `checkPermission()` | `08_Final_Class_Design.md` (AuthorizationValidator) |
| `validateFile()` | `08_Final_Class_Design.md` (FileValidator) |
| `parseFile()` | `08_Final_Class_Design.md` (LegacyDataParser) |
| `configureMapping()` | `08_Final_Class_Design.md` (MappingConfigurator) |
| `transformData()` | `08_Final_Class_Design.md` (DataTransformer) |
| `validateData()` | `08_Final_Class_Design.md` (DataValidator) |
| `detectDuplicates()` | `08_Final_Class_Design.md` (DuplicateDetector, UMA05Integration) |
| `assignIDs()` | `08_Final_Class_Design.md` (IDAssigner, UMA04Integration) |
| `processBatches()` | `08_Final_Class_Design.md` (BatchProcessor) |
| `persistData()` | `08_Final_Class_Design.md` (PersistenceManager, Entities) |
| `registerGenealogy()` | `08_Final_Class_Design.md` (UMA03Integration) |
| `publishEvents()` | `08_Final_Class_Design.md` (EventPublisher, Kafka) |
| `sealEvents()` | `08_Final_Class_Design.md` (SealingManager, KIZUSHI) |
| `notifyStakeholders()` | `08_Final_Class_Design.md` (NotificationService) |
| `generateReport()` | `08_Final_Class_Design.md` (ReportGenerator, StatisticsCalculator) |

---

## 13. ADRs del Diagrama

### 13.1. ADR-SD-UC07-001: Orchestrator Pattern con ImportacionCoordinator

- **Estado**: ✅ Accepted
- **Contexto:** El flujo de importación masiva tiene múltiples operaciones (registro, validación, transformación, detección, asignación, persistencia, notificación) con dependencias complejas, incluyendo integración con UMA-03, UMA-04, UMA-05.
- **Decisión**: Usar ImportacionCoordinator como orchestrator central que coordina todas las operaciones en secuencia.
- **Consecuencias**:
  - ✅ Control centralizado del flujo
  - ✅ Fácil debugging y monitoring
  - ✅ Manejo de fallos consistente
  - ⚠️ Single point of failure (mitigado con HA)
  - ⚠️ Coordinator puede volverse complejo
  - ⚠️ Requiere mantenimiento del coordinator

### 13.2. ADR-SD-UC07-002: Secciones Críticas (`critical`) para Transacciones ACID

- **Estado**: ✅ Accepted
- **Contexto:** La persistencia de lotes de importación requiere garantías fuertes de atomicidad, consistencia, aislamiento y durabilidad.
- **Decisión**: Usar fragmentos `critical` en el diagrama de secuencia para denotar secciones que no pueden ser interrumpidas y deben ejecutarse como una transacción ACID.
- **Consecuencias**:
  - ✅ Garantía de integridad de datos
  - ✅ Rollback automático en caso de fallo
  - ✅ Claridad en el diseño para desarrolladores
  - ⚠️ Posible bloqueo de recursos durante la transacción
  - ⚠️ Requiere manejo adecuado de timeouts
  - ⚠️ Necesita monitoreo de transacciones largas

### 13.3. ADR-SD-UC07-003: Fragmentos Paralelos (`par`) para Operaciones Independientes

- **Estado**: ✅ Accepted
- **Contexto:** Operaciones como el sellado criptográfico (SHA-512, Ed25519, ML-DSA-65, Timestamp) y las notificaciones a múltiples stakeholders (SENASA, StudBooks) son independientes y pueden ejecutarse en paralelo.
- **Decisión**: Usar fragmentos `par` en el diagrama de secuencia para modelar concurrencia explícita.
- **Consecuencias**:
  - ✅ Reduce latencia total (-40% en sellado, -60% en notificaciones)
  - ✅ Modelo fiel a la implementación
  - ✅ Manejo explícito de fallos parciales
  - ⚠️ Complejidad de sincronización
  - ⚠️ Requiere join conditions claras
  - ⚠️ Posible overhead de coordinación

### 13.4. ADR-SD-UC07-004: Fallbacks Graceful con Fragmentos `alt`

- **Estado**: ✅ Accepted
- **Contexto:** UC07 tiene 3 fallbacks específicos: asignación local (UMA-04), detección local (UMA-05), notificación diferida (SENASA).
- **Decisión**: Modelar fallbacks como fragmentos `alt` en el diagrama de secuencia para mostrar claramente el flujo alternativo cuando el servicio principal no está disponible.
- **Consecuencias**:
  - ✅ Resiliencia ante fallos de servicios externos
  - ✅ Continuidad del servicio
  - ✅ Claridad en el diseño para desarrolladores
  - ⚠️ Menor calidad de servicio durante fallback
  - ⚠️ Requiere mantenimiento de lógica de fallback
  - ⚠️ Necesita monitoring de uso de fallbacks

### 13.5. ADR-SD-UC07-005: Bucles (`loop`) para Procesamiento por Lotes

- **Estado**: ✅ Accepted
- **Contexto:** El procesamiento de miles/millones de registros requiere división en lotes para control de memoria y performance.
- **Decisión**: Usar fragmentos `loop` en el diagrama de secuencia para modelar el procesamiento iterativo de lotes.
- **Consecuencias**:
  - ✅ Control de uso de memoria
  - ✅ Mejor performance
  - ✅ Progreso incremental
  - ⚠️ Requiere CheckpointManager
  - ⚠️ Complejidad de manejo de lotes fallidos
  - ⚠️ Necesita monitoring de progreso

### 13.6. ADR-SD-UC07-006: Mensajes Asíncronos para Eventos y Notificaciones

- **Estado**: ✅ Accepted
- **Contexto:** La emisión de eventos de dominio y las notificaciones a stakeholders no deben bloquear el flujo principal de importación.
- **Decisión**: Usar mensajes asíncronos (flecha abierta) para `publishEvents()` y `notifyStakeholders()`.
- **Consecuencias**:
  - ✅ No bloquea el flujo principal
  - ✅ Mejor performance percibida
  - ✅ Resiliencia ante fallos de consumidores
  - ⚠️ Requiere manejo de mensajes perdidos (DLQ)
  - ⚠️ Complejidad de debugging de flujos asíncronos
  - ⚠️ Necesita monitoring de colas

### 13.7. ADR-SD-UC07-007: Dry-Run Mode sin Persistencia

- **Estado**: ✅ Accepted
- **Contexto:** Los usuarios necesitan validar la importación antes de ejecutarla realmente para evitar errores costosos.
- **Decisión**: Modelar un flujo alternativo de Dry-Run que ejecuta las mismas validaciones y transformaciones, pero omite la persistencia, eventos, sellado y notificaciones.
- **Consecuencias**:
  - ✅ Validación previa de importación
  - ✅ Reducción de errores
  - ✅ Mayor confianza del usuario
  - ⚠️ Duplicación de lógica de validación
  - ⚠️ Overhead de performance en modo dry-run
  - ⚠️ Necesita UI de visualización de resultados

### 13.8. ADR-SD-UC07-008: Rollback Transaccional Completo

- **Estado**: ✅ Accepted
- **Contexto:** Un error crítico durante la importación debe permitir revertir todos los cambios para mantener la consistencia del sistema.
- **Decisión**: Modelar un flujo alternativo de Rollback que revierte equinos importados, registros, lotes y la importación principal en una transacción ACID.
- **Consecuencias**:
  - ✅ Integridad de datos garantizada
  - ✅ Sin estados intermedios inválidos
  - ✅ Recuperación ante fallos
  - ⚠️ Complejidad de implementación
  - ⚠️ Overhead de performance en rollback
  - ⚠️ Requiere isolation level adecuado

### 13.9. ADR-SD-UC07-009: Circuit Breakers en Integraciones Externas

- **Estado**: ✅ Accepted
- **Contexto:** Las APIs externas (UMA-04, UMA-05, SENASA, Stud Books) pueden fallar o tener latencia alta, causando cascading failures.
- **Decisión**: Modelar la activación de circuit breakers en el diagrama de secuencia cuando se detectan fallos consecutivos.
- **Consecuencias**:
  - ✅ Prevención de cascading failures
  - ✅ Fail-fast para el usuario
  - ✅ Tiempo de recuperación para el servicio externo
  - ⚠️ Requiere configuración de umbrales
  - ⚠️ Necesita monitoring de estado del circuit breaker
  - ⚠️ Necesita lógica de fallback asociada

### 13.10. ADR-SD-UC07-010: Checkpointing para Recovery

- **Estado**: ✅ Accepted
- **Contexto:** El procesamiento asíncrono de grandes volúmenes requiere checkpoints para recovery ante fallos sin perder el progreso.
- **Decisión**: Modelar la llamada a `saveCheckpoint()` dentro del bucle de procesamiento de lotes.
- **Consecuencias**:
  - ✅ Recovery ante fallos
  - ✅ Progreso preservado
  - ✅ Mejor resiliencia
  - ⚠️ Requiere storage adicional
  - ⚠️ Complejidad de gestión de checkpoints
  - ⚠️ Necesita monitoring de checkpoints

---

## 14. Riesgos Específicos

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-SD-UC07-001** | ImportacionCoordinator se vuelve demasiado complejo | 4 | 3 | 12 | Refactorizar en sub-coordinators si crece | Architect |
| **RISK-SD-UC07-002** | SENASA API no disponible | 3 | 4 | 12 | Circuit breaker + notificación diferida | Integration Lead |
| **RISK-SD-UC07-003** | Stud Books APIs no disponibles | 3 | 4 | 12 | Circuit breaker + notificación diferida | Integration Lead |
| **RISK-SD-UC07-004** | KIZUSHI no disponible | 2 | 5 | 10 | Buffer + retry + DLQ | SRE Lead |
| **RISK-SD-UC07-005** | UMA-05 no detecta todos los duplicados | 2 | 5 | 10 | Testing exhaustivo + fallback local | QA Lead |
| **RISK-SD-UC07-006** | UMA-04 no asigna IDs correctamente | 2 | 4 | 8 | Testing exhaustivo + fallback local | QA Lead |
| **RISK-SD-UC07-007** | Rollback falla y deja sistema inconsistente | 1 | 5 | 5 | Testing exhaustivo de rollback + monitoring | DBA Lead |
| **RISK-SD-UC07-008** | Datos legacy se filtran | 1 | 5 | 5 | Cifrado + access control + audit | Security Lead |
| **RISK-SD-UC07-009** | Scripts custom maliciosos | 2 | 4 | 8 | Sandbox seguro + validación | Security Lead |
| **RISK-SD-UC07-010** | Timeout de procesamiento asíncrono | 3 | 3 | 9 | Monitoring + alertas + reintento automático | SRE Lead |
| **RISK-SD-UC07-011** | Pérdida de progreso en importación | 2 | 4 | 8 | Checkpointing + recovery + audit trail | SRE Lead |
| **RISK-SD-UC07-012** | Performance degradation por archivo grande | 3 | 3 | 9 | Streaming + chunking + batch processing | Data Architect |
| **RISK-SD-UC07-013** | Resolución manual no se completa en 24h | 3 | 3 | 9 | Escalado automático + alertas | Operations Lead |
| **RISK-SD-UC07-014** | Checkpoint corrupto tras fallo | 1 | 4 | 4 | Validation de checkpoints + fallback a Idle | SRE Lead |
| **RISK-SD-UC07-015** | Transición ambigua por guardas solapadas | 2 | 4 | 8 | Guardas mutuamente excluyentes + tests | QA Lead |

---

## 15. Evolución hacia el Final Class Design

### 15.1. Mapeo de Mensajes a Métodos de Clase

| Mensaje en Secuencia | Clase Destino | Método Destino |
|----------------------|---------------|----------------|
| `solicitarImportacion()` | `WebFormController` | `solicitarImportacion()` |
| `POST /v1/importaciones/iniciar` | `ImportacionAPI` | `iniciarImportacion()` |
| `iniciarImportacion()` | `ImportacionCoordinator` | `iniciarImportacion()` |
| `validateToken()` | `AuthenticationValidator` | `validateToken()` |
| `checkPermission()` | `AuthorizationValidator` | `checkPermission()` |
| `validateFile()` | `FileValidator` | `validateFile()` |
| `parseFile()` | `LegacyDataParser` | `parseFile()` |
| `configureMapping()` | `MappingConfigurator` | `configureMapping()` |
| `transformData()` | `DataTransformer` | `transformData()` |
| `validateData()` | `DataValidator` | `validateData()` |
| `detectDuplicates()` | `DuplicateDetector` | `detectDuplicates()` |
| `assignIDs()` | `IDAssigner` | `assignIDs()` |
| `processBatches()` | `BatchProcessor` | `processBatches()` |
| `saveCheckpoint()` | `CheckpointManager` | `saveCheckpoint()` |
| `persistData()` | `PersistenceManager` | `persistData()` |
| `registerGenealogy()` | `UMA03Integration` | `registerGenealogy()` |
| `publishEvents()` | `EventPublisher` | `publishEvents()` |
| `sealEvents()` | `SealingManager` | `sealEvents()` |
| `notifyStakeholders()` | `NotificationService` | `notifyStakeholders()` |
| `generateReport()` | `ReportGenerator` | `generateReport()` |

### 15.2. Mapeo de Entidades a Clases

| Entidad en Secuencia | Clase Destino |
|----------------------|---------------|
| `Importacion` | `Importacion` (Aggregate Root) |
| `ImportacionBatch` | `ImportacionBatch` (Entity) |
| `ImportacionRegistro` | `ImportacionRegistro` (Entity) |

---

## 16. Referencias Cruzadas

### 16.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-07) | Requisitos que los mensajes deben satisfacer |
| `02_Use_Case_Diagram.md` (UMA-07) | Actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-07) | Flujos de control |
| `04_Initial_Domain_Model.md` (UMA-07) | Entidades que intercambian mensajes |
| `05_State_Machine_Diagram.md` (UMA-07) | Estados gestionados por los componentes |
| `06_Robustness_Diagram.md` (UMA-07) | Componentes BCE que intercambian mensajes |
| `08_Final_Class_Design.md` | Evoluciona a diseño final de clases |
| `10_UC_Specific_Data_Model.md` | Modelo de datos específico |
| `13_Test_Strategy_and_Acceptance.md` | Tests de componentes |
| `14_Traceability_Matrix.md` | Trazabilidad completa |

### 16.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `09_Cryptographic_Standards.md` | PQC + LTV en SealingManager |
| `10_Privacy_Framework.md` | Privacidad en datos legacy |
| `Security_Threat_Model.md` | Amenazas STRIDE |
| `Compliance_Framework.md` | Marco regulatorio (ISO 11784/11785, UELN, SENASA, Ley 14.346, GDPR Art. 25) |

### 16.3. Estándares Externos

| Estándar | Organización | URL | Aplicación |
|----------|--------------|-----|------------|
| **UML 2.5** | OMG | https://www.omg.org/spec/UML/ | Notación de diagramas |
| **ICONIX Process** | ICONIX | https://www.iconixprocess.com/ | Proceso de diseño |
| **ISO 11784/11785** | ISO | https://www.iso.org/standard/16416.html | Microchips de animales |
| **UELN** | WAHO | https://www.waho.org/ | Número de vida universal |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Identificación equina |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **GDPR Art. 25** | UE | https://gdpr.eu/article-25 | Privacy by design |
| **GDPR** | UE | https://gdpr.eu/ | Protección de datos |
| **ISO 27001** | ISO | https://www.iso.org/standard/27001 | Gestión de seguridad |
| **SOC 2 Type II** | AICPA | https://www.aicpa.org/ | Controles de seguridad |

### 16.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **Diagramming** | PlantUML, Lucidchart, draw.io | Creación de diagramas |
| **Code Generation** | OpenAPI Generator, Swagger Codegen | Generación de código |
| **Testing** | Jest, Pytest, WireMock | Tests de componentes |
| **Documentation** | Markdown, Git | Versionado |
| **Monitoring** | Datadog, Grafana | Métricas de componentes |

---

## 17. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-26 | Gastón Ruiz | Creación inicial del Diagrama de Secuencia con 1 diagrama principal, 5 diagramas alternativos, 5 diagramas de excepción, descripción detallada de mensajes, matrices de trazabilidad, consideraciones de concurrencia/performance/regulatorias/éticas, 10 ADRs y 15 riesgos |

---

## 18. Anexos

- **Anexo A:** Diagrama de Secuencia Principal en PlantUML (source code)
- **Anexo B:** Diagramas de Flujos Alternativos en PlantUML (source code)
- **Anexo C:** Diagramas de Flujos de Excepción en PlantUML (source code)
- **Anexo D:** Matriz de Mensajes vs. Requisitos (CSV)
- **Anexo E:** Mapeo de Mensajes a Métodos de Clase (CSV)
- **Anexo F:** Performance Timelines por Mensaje
- **Anexo G:** Regulatory Compliance Checklist (ISO 11784/11785, UELN, SENASA, Ley 14.346)
- **Anexo H:** Ethics Compliance Checklist (GDPR Art. 25)
- **Anexo I:** UML 2.5 Sequence Diagram Specification
- **Anexo J:** ICONIX Process Documentation
- **Anexo K:** ISO 11784/11785 - Microchips de Animales
- **Anexo L:** UELN Standard (WAHO)
- **Anexo M:** SENASA Resolución 211/2019 - Identificación Equina
- **Anexo N:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo O:** GDPR Art. 25 - Privacy by Design
- **Anexo P:** GDPR - Protección de Datos
- **Anexo Q:** ISO 27001 - Gestión de Seguridad
- **Anexo R:** SOC 2 Type II - Controles de Seguridad
- **Anexo S:** Lista de Formatos Legacy Soportados
- **Anexo T:** Templates de Mapeo de Campos Predefinidos
- **Anexo U:** Ejemplos de Transformación Custom
- **Anexo V:** Procedimiento de Resolución Asistida
- **Anexo W:** Procedimiento de Rollback Transaccional
- **Anexo X:** Procedimiento de Recuperación ante Fallos
- **Anexo Y:** Procedimiento de Notificación Diferida
- **Anexo Z:** Procedimiento de Asignación Local de IDs

---

<div align="center">
<i>馬 — "Caballo" — El diagrama de secuencia como corazón de las interacciones dinámicas de la migración legacy en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-07 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>⏱️ Este documento contiene el diagrama de secuencia del UC UMA-07. Acceso obligatorio para Domain Architects, Tech Leads, Data Architects, Legal Counsel, Compliance Officers, DPOs y desarrolladores.</i>
</div>