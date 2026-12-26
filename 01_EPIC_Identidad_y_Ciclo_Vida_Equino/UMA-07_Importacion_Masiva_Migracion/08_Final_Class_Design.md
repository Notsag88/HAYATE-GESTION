# 08_Final_Class_Design — Diseño Final de Clases del UC UMA-07: Importación Masiva de Equinos Legacy

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-07 — Importación Masiva de Equinos Legacy  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-26  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Diseño Final de Clases — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Domain Architects, Tech Leads, Senior Developers, Legal Counsel, Compliance Officers, DPOs y auditores de arquitectura  
> **Estándar de Referencia:** DDD (Eric Evans, Vaughn Vernon), UML 2.5, SOLID, GRASP, GoF Patterns, TypeScript Strict Mode, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 25  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodología y Estándares Aplicados](#2-metodología-y-estándares-aplicados)
- [3. Principios de Diseño de Clases](#3-principios-de-diseño-de-clases)
- [4. Arquitectura por Capas](#4-arquitectura-por-capas)
- [5. Diagrama de Clases UML Completo](#5-diagrama-de-clases-uml-completo)
- [6. Domain Layer (Capa de Dominio)](#6-domain-layer-capa-de-dominio)
- [7. Application Layer (Capa de Aplicación)](#7-application-layer-capa-de-aplicación)
- [8. Infrastructure Layer (Capa de Infraestructura)](#8-infrastructure-layer-capa-de-infraestructura)
- [9. Interface Layer (Capa de Interfaz)](#9-interface-layer-capa-de-interfaz)
- [10. Patrones de Diseño Aplicados](#10-patrones-de-diseño-aplicados)
- [11. Relaciones entre Clases](#11-relaciones-entre-clases)
- [12. Invariantes y Reglas de Negocio en Código](#12-invariantes-y-reglas-de-negocio-en-código)
- [13. Ejemplos de Uso (Code Samples)](#13-ejemplos-de-uso-code-samples)
- [14. Consideraciones de Persistencia](#14-consideraciones-de-persistencia)
- [15. Consideraciones de Seguridad y Privacidad](#15-consideraciones-de-seguridad-y-privacidad)
- [16. Consideraciones Regulatorias y Éticas](#16-consideraciones-regulatorias-y-éticas)
- [17. Consideraciones de Performance](#17-consideraciones-de-performance)
- [18. Trazabilidad](#18-trazabilidad)
- [19. ADRs del Diseño](#19-adrs-del-diseño)
- [20. Riesgos Específicos](#20-riesgos-específicos)
- [21. Evolución hacia Implementación](#21-evolución-hacia-implementación)
- [22. Referencias Cruzadas](#22-referencias-cruzadas)
- [23. Historial de Cambios](#23-historial-de-cambios)
- [24. Anexos](#24-anexos)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **Final Class Design** define el **diseño detallado de clases** para el caso de uso **UMA-07: Importación Masiva de Equinos Legacy**, traduciendo los componentes del **Robustness Diagram (BCE)** y los mensajes del **Sequence Diagram** en **clases concretas** organizadas según **Domain-Driven Design (DDD)** con **arquitectura hexagonal (ports & adapters)**.

A diferencia de los UCs anteriores (UMA-01/02 de creación, UMA-03 de regularización, UMA-04 de gestión CRUD, UMA-05 de detección de duplicados, UMA-06 de registro de nacimiento), este UC introduce **nuevas capas de complejidad** específicas del proceso de migración masiva de datos legacy:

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
- **Protección especial** para datos legacy (GDPR Art. 25) con cifrado AES-256-GCM
- **Cumplimiento de estándares** ISO 11784/11785, UELN, SENASA Res. 211/2019, Ley 14.346

### 1.2. Propósito

1. **Definir clases concretas** con responsabilidades claras para importación masiva
2. **Organizar por capas** (Domain, Application, Infrastructure, Interface)
3. **Aplicar patrones DDD** (Aggregate, Entity, VO, Repository, Domain Event, Factory, Service, Specification)
4. **Aplicar principios SOLID** (Single Responsibility, Open/Closed, Liskov, Interface Segregation, Dependency Inversion)
5. **Aplicar patrones GRASP** (Information Expert, Creator, Controller, Low Coupling, High Cohesion)
6. **Documentar relaciones** entre clases (asociación, agregación, composición, dependencia, herencia)
7. **Especificar invariantes** y reglas de negocio en código
8. **Servir como blueprint** para la implementación
9. **Facilitar trazabilidad** desde requisitos hasta código
10. **Permitir testing** unitario y de integración
11. **Garantizar compliance regulatorio y ético** (ISO 11784/11785, UELN, SENASA, Ley 14.346, GDPR Art. 25)
12. **Modelar procesamiento masivo** con bulk operations
13. **Modelar procesamiento asíncrono** con jobs y checkpoints
14. **Modelar integración bidireccional** con UMA-03, UMA-04, UMA-05

### 1.3. Alcance

Este documento cubre:

- ✅ **1 Aggregate Root**: Importacion (con procesamiento asíncrono)
- ✅ **9 Entities**: ImportacionBatch, ImportacionRegistro, ImportacionError, ImportacionLog, ImportacionReporte, MapeoCampos, TransformacionCustom, EquinoImportado, Importacion
- ✅ **12 Value Objects**: ArchivoImportacion, FormatoArchivo, ProgresoImportacion, EstadisticasImportacion, ConfiguracionImportacion, ResultadoValidacion, RegistroLegacy, RegistroTransformado, DuplicadoDetectado, ResolucionDuplicado, JobImportacion, CheckpointImportacion
- ✅ **8 Enumerations**: FormatoArchivoEnum, EstadoImportacion, EstadoBatch, EstadoRegistro, TipoError, ModoImportacion, PrioridadError, EstadoJob
- ✅ **12 Domain Events**: ImportacionIniciada, ImportacionCompletada, ImportacionFallida, ImportacionPausada, ImportacionReanudada, ImportacionCancelada, ImportacionRollback, DuplicadoDetectadoEvent, IdentificadorAsignado, ProgresoActualizado, LoteProcesado, ErrorDetectado
- ✅ **3 Repository Interfaces**: ImportacionRepository, MapeoCamposRepository, TransformacionCustomRepository
- ✅ **28 Application Services**: Coordinators, Validators, Managers, Services
- ✅ **3 Factories**: ImportacionFactory, MapeoCamposFactory, TransformacionCustomFactory
- ✅ **4 Specifications**: ArchivoValido, MapeoCompleto, DatosTransformados, DuplicadosResueltos
- ✅ **6 DTOs**: IniciarImportacionCommand, DryRunCommand, ConfigurarMapeoCommand, ImportacionResponse, ProgresoResponse, ReporteResponse
- ✅ **1 Exception Hierarchy**: DomainException, ValidationException, RegulatoryException, EthicsException, SecurityException, etc.
- ✅ **Diagrama UML de clases** completo
- ✅ **Código TypeScript** de ejemplo para cada clase clave con validaciones, invariantes y manejo de errores
- ✅ **Patrones de diseño** aplicados (Factory, Repository, Specification, Result, Event Sourcing, Strategy, Circuit Breaker, Optimistic Locking, Append-Only, Fallback, Bidirectional Integration, Batch Processing, Checkpointing, Sandbox)
- ✅ **10 ADRs** de diseño
- ✅ **15 riesgos** específicos

### 1.4. No Alcance

- ❌ Implementación completa de código (→ repositorio)
- ❌ Configuración de infraestructura (→ `Integration_Guide.md`)
- ❌ Tests detallados (→ `13_Test_Strategy_and_Acceptance.md`)
- ❌ Deploy y operaciones (→ `Disaster_Recovery_Plan.md`)

### 1.5. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `04_Initial_Domain_Model.md` (UMA-07) | **Evoluciona**: modelo inicial → diseño final |
| `06_Robustness_Diagram.md` (UMA-07) | **Refina**: componentes BCE → clases concretas |
| `07_Sequence_Diagram.md` (UMA-07) | **Refina**: mensajes → métodos |
| `01_Requirements_Specification.md` (UMA-07) | **Implementa**: requisitos en código |
| `05_State_Machine_Diagram.md` (UMA-07) | **Implementa**: máquina de estados |
| `03_Business_Rules_Catalog.md` (EPIC) | **Implementa**: reglas de negocio |
| `10_Privacy_Retention_LegalHold.md` (EPIC) | **Rige**: privacidad (GDPR Art. 25) |

---

## 2. Metodología y Estándares Aplicados

### 2.1. Domain-Driven Design (DDD)

**Patrones aplicados:**

| Patrón | Aplicación en UC07 |
|--------|-------------------|
| **Aggregate Root** | Importacion (controla proceso de importación masiva) |
| **Entity** | ImportacionBatch, ImportacionRegistro, ImportacionError, ImportacionLog, ImportacionReporte, MapeoCampos, TransformacionCustom, EquinoImportado |
| **Value Object** | ArchivoImportacion, FormatoArchivo, ProgresoImportacion, EstadisticasImportacion, ConfiguracionImportacion, ResultadoValidacion, RegistroLegacy, RegistroTransformado, DuplicadoDetectado, ResolucionDuplicado, JobImportacion, CheckpointImportacion |
| **Domain Event** | ImportacionIniciada, ImportacionCompletada, ImportacionFallida, ImportacionPausada, ImportacionReanudada, ImportacionCancelada, ImportacionRollback, DuplicadoDetectadoEvent, IdentificadorAsignado, ProgresoActualizado, LoteProcesado, ErrorDetectado |
| **Repository** | ImportacionRepository, MapeoCamposRepository, TransformacionCustomRepository (interfaces) |
| **Factory** | ImportacionFactory, MapeoCamposFactory, TransformacionCustomFactory |
| **Service (Domain)** | LegacyDataService, BatchDataService, CheckpointService |
| **Service (Application)** | ImportacionCoordinator, FileValidator, MappingConfigurator, DataTransformer, DataValidator, DuplicateDetector, IDAssigner, BatchProcessor, ProgressTracker, RollbackManager, ReportGenerator, FallbackManager, NotificationService, AuditTrailManager, PersistenceManager, EventPublisher, SealingManager, CheckpointManager, ScriptValidator, ResolutionAssistant, ErrorManager, StatisticsCalculator, LegacyDataParser, JobSchedulerService, UMA03Integration, UMA04Integration, UMA05Integration |
| **Specification** | ArchivoValido, MapeoCompleto, DatosTransformados, DuplicadosResueltos |
| **Strategy** | Parsers específicos por formato (CSV, Excel, JSON, XML, Legacy) |
| **Circuit Breaker** | UMA05Integration, UMA04Integration, SENASANotifier, StudBooksNotifier |
| **Observer** | Domain Events → EventPublisher |
| **Unit of Work** | PersistenceManager para transacciones ACID |
| **Optimistic Locking** | VersionManager con campo version |
| **Append-Only** | ImportacionLog con triggers de prevención |
| **Fallback** | FallbackManager para asignación local, detección local, notificación diferida |
| **Bidirectional Integration** | UMA03Integration, UMA04Integration, UMA05Integration |
| **Batch Processing** | BatchProcessor para procesamiento por lotes |
| **Checkpointing** | CheckpointManager para recovery |
| **Sandbox** | ScriptValidator para scripts custom |

### 2.2. Arquitectura Hexagonal (Ports & Adapters)

**Capas:**

| Capa | Responsabilidad | Ejemplos |
|------|-----------------|----------|
| **Domain** | Lógica de negocio pura | Importacion, ImportacionBatch, VOs, Events |
| **Application** | Casos de uso, orquestación | ImportacionCoordinator, FileValidator, BatchProcessor |
| **Infrastructure** | Persistencia, integración, criptografía | PostgreSQLRepository, KafkaPublisher, StudBookClient, SENASAClient |
| **Interface** | API, UI | REST Controller, WebForm Adapter |

### 2.3. Principios SOLID

| Principio | Aplicación |
|-----------|-----------|
| **Single Responsibility** | Cada clase tiene una responsabilidad (FileValidator solo valida archivos, BatchProcessor solo procesa lotes) |
| **Open/Closed** | Extensible por herencia (FileParser con estrategias por formato), cerrado a modificación |
| **Liskov Substitution** | Subtipos reemplazan a supertipos (todos los parsers implementan IFileParser) |
| **Interface Segregation** | Interfaces pequeñas y específicas (IImportacionRepository, IFileParser) |
| **Dependency Inversion** | Depender de abstracciones, no concreciones (Repository interfaces) |

### 2.4. Patrones GRASP

| Patrón | Aplicación |
|--------|-----------|
| **Information Expert** | Importacion conoce sus estados y transiciones |
| **Creator** | ImportacionFactory crea Importacion |
| **Controller** | ImportacionCoordinator coordina UC |
| **Low Coupling** | Interfaces entre capas |
| **High Cohesion** | Clases focadas en una responsabilidad |

### 2.5. Patrones GoF Aplicados

| Patrón | Aplicación |
|--------|-----------|
| **Factory Method** | ImportacionFactory.create(), MapeoCamposFactory.create() |
| **Repository** | ImportacionRepository, MapeoCamposRepository |
| **Specification** | ArchivoValido, MapeoCompleto, DatosTransformados |
| **Result/Either** | Result<T, E> para errores |
| **Observer** | Domain Events |
| **Strategy** | Parsers específicos por formato |
| **Builder** | ImportacionBuilder, ReporteBuilder |
| **Adapter** | Infrastructure adapters (StudBookClient, SENASAClient) |
| **Chain of Responsibility** | Validation chain (Format → Parents → Compatibility → Duplicates) |
| **Template Method** | Abstract validator con hooks específicos |
| **Circuit Breaker** | UMA05Integration, SENASANotifier |
| **Unit of Work** | PersistenceManager para transacciones ACID |
| **Optimistic Locking** | VersionManager con campo version |
| **Append-Only** | ImportacionLog con triggers de prevención |
| **Fallback** | FallbackManager para 3 tipos de fallback |
| **Batch Processing** | BatchProcessor para procesamiento por lotes |
| **Checkpointing** | CheckpointManager para recovery |
| **Sandbox** | ScriptValidator para scripts custom |
| **Retry with Backoff** | JobSchedulerService con exponential backoff |
| **Bidirectional Integration** | UMA03Integration, UMA04Integration, UMA05Integration |

---

## 3. Principios de Diseño de Clases

### 3.1. Los 20 Principios

| # | Principio | Descripción | Implementación |
|---|-----------|-------------|----------------|
| **CD1** | **Domain Purity** | Domain layer sin dependencias externas | No imports de infraestructura |
| **CD2** | **Immutability** | VOs son inmutables | `readonly` en TypeScript |
| **CD3** | **Encapsulation** | Estado privado, métodos públicos | `private` fields |
| **CD4** | **Explicit Invariants** | Invariantes validadas en constructor/métodos | `validate()` en constructor |
| **CD5** | **Self-Validation** | VOs se validan a sí mismos | `ArchivoImportacion.validar()` |
| **CD6** | **Rich Domain Model** | Lógica en entidades, no anémico | Métodos de negocio en Importacion |
| **CD7** | **Event Sourcing Ready** | Entidades emiten eventos | `addEvent()` en Aggregate |
| **CD8** | **Dependency Injection** | Dependencias inyectadas | Constructor injection |
| **CD9** | **Interface Segregation** | Interfaces pequeñas | Repository, Validator interfaces |
| **CD10** | **Result Pattern** | Sin excepciones para control flow | `Result<T, E>` |
| **CD11** | **Type Safety** | Tipos estrictos, no `any` | TypeScript strict mode |
| **CD12** | **Testability** | Clases testeables en aislamiento | Pure functions, mocks |
| **CD13** | **Migration-Aware** | Procesos de migración legacy integrados | LegacyDataParser, DataTransformer |
| **CD14** | **Bulk-Operation-Aware** | Operaciones masivas optimizadas | BatchProcessor, DuplicateDetector |
| **CD15** | **Async-Processing-Aware** | Procesamiento asíncrono con jobs | JobSchedulerService, ProgressTracker |
| **CD16** | **Rollback-Aware** | Estrategias de recovery integradas | RollbackManager, CheckpointManager |
| **CD17** | **Regulatory-Aware** | Cumplimiento con SENASA, stud books, ISO 11784/11785 | SENASANotifier, StudBooksNotifier |
| **CD18** | **Privacy-Aware** | Protección de datos legacy | LegacyDataEncryption, GDPR Art. 25 compliance |
| **CD19** | **Graceful Fallback** | Resiliencia ante fallos externos | FallbackManager con 3 fallbacks |
| **CD20** | **Checkpoint-Aware** | Recovery points para fallos | CheckpointManager, CheckpointImportacion |

### 3.2. Convenciones de Nomenclatura

| Elemento | Convención | Ejemplo |
|----------|-----------|---------|
| **Aggregate Root** | Sustantivo singular | `Importacion` |
| **Entity** | Sustantivo singular | `ImportacionBatch`, `ImportacionRegistro` |
| **Value Object** | Sustantivo singular | `ArchivoImportacion`, `FormatoArchivo` |
| **Domain Event** | Sustantivo + verbo en pasado | `ImportacionIniciada` |
| **Repository** | Entidad + "Repository" | `ImportacionRepository` |
| **Factory** | Entidad + "Factory" | `ImportacionFactory` |
| **Service (App)** | Responsabilidad + "Service/Coordinator/Manager" | `BatchProcessor`, `RollbackManager` |
| **Service (Domain)** | Entidad + "Service/Validator" | `LegacyDataService`, `BatchDataService` |
| **Specification** | Concepto + "Specification" | `ArchivoValidoSpecification` |
| **DTO** | Operación + "DTO/Command/Response" | `IniciarImportacionCommand` |
| **Exception** | Concepto + "Exception" | `ArchivoInvalidoException` |

---

## 4. Arquitectura por Capas

### 4.1. Diagrama de Capas

```plantuml
@startuml UC07_Layered_Architecture
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Arquitectura por Capas — UC07 (疾風)

package "🖥️ Interface Layer" {
    rectangle "REST Controller\n(CRUD importaciones)" as Controller
    rectangle "WebForm Importación Adapter" as WebAdapter
}

package "📦 Application Layer" {
    rectangle "Importacion\nCoordinator" as Coord
    rectangle "AuthenticationValidator" as AuthVal
    rectangle "AuthorizationValidator" as AuthzVal
    rectangle "FileValidator" as FileVal
    rectangle "MappingConfigurator" as MapConfig
    rectangle "DataValidator" as DataVal
    rectangle "DuplicateDetector" as DupDet
    rectangle "IDAssigner" as IDAssign
    rectangle "BatchProcessor" as BatchProc
    rectangle "ProgressTracker" as ProgTrack
    rectangle "RollbackManager" as RollbackMgr
    rectangle "ReportGenerator" as RepGen
    rectangle "FallbackManager" as FallbackMgr
    rectangle "NotificationService" as NotifSvc
    rectangle "AuditTrailManager" as AuditMgr
    rectangle "PersistenceManager" as PersistMgr
    rectangle "EventPublisher" as EventPub
    rectangle "SealingManager" as SealMgr
    rectangle "CheckpointManager" as CheckMgr
    rectangle "ScriptValidator" as ScriptVal
    rectangle "ResolutionAssistant" as ResAssist
    rectangle "ErrorManager" as ErrorMgr
    rectangle "StatisticsCalculator" as StatsCalc
    rectangle "LegacyDataParser" as LegacyParser
    rectangle "JobSchedulerService" as JobSvc
    rectangle "UMA03Integration" as UMA03Int
    rectangle "UMA04Integration" as UMA04Int
    rectangle "UMA05Integration" as UMA05Int
}

package "🎯 Domain Layer" {
    rectangle "Importacion (Aggregate Root)" as Importacion
    rectangle "ImportacionBatch" as Batch
    rectangle "ImportacionRegistro" as Registro
    rectangle "ImportacionError" as Error
    rectangle "ImportacionLog" as Log
    rectangle "ImportacionReporte" as Reporte
    rectangle "MapeoCampos" as Mapeo
    rectangle "TransformacionCustom" as Transform
    rectangle "EquinoImportado" as EquinoImp
    rectangle "Value Objects\n(12 VOs)" as VOs
    rectangle "Domain Events\n(12 Events)" as Events
    rectangle "Repository Ports\n(3 ports)" as RepoPorts
}

package "⚙️ Infrastructure Layer" {
    rectangle "PostgreSQLRepository\n(Adapter)" as PgRepo
    rectangle "KafkaPublisher\n(Adapter)" as KafkaPub
    rectangle "KIZUSHIClient\n(Adapter)" as KizushiClient
    rectangle "SHUGOClient\n(Adapter)" as ShugoClient
    rectangle "HITOClient\n(Adapter)" as HitoClient
    rectangle "NOTIFYClient\n(Adapter)" as NotifyClient
    rectangle "StudBookClient\n(Adapter)" as StudBookClient
    rectangle "SENASAClient\n(Adapter)" as SenasaClient
    rectangle "DNALabClient\n(Adapter)" as DNALabClient
    rectangle "UMA03Client\n(Adapter)" as UMA03Client
    rectangle "UMA04Client\n(Adapter)" as UMA04Client
    rectangle "UMA05Client\n(Adapter)" as UMA05Client
}

Controller --> Coord : "uses"
WebAdapter --> Coord : "uses"

Coord --> AuthVal : "uses"
Coord --> AuthzVal : "uses"
Coord --> FileVal : "uses"
Coord --> MapConfig : "uses"
Coord --> DataVal : "uses"
Coord --> DupDet : "uses"
Coord --> IDAssign : "uses"
Coord --> BatchProc : "uses"
Coord --> ProgTrack : "uses"
Coord --> RollbackMgr : "uses"
Coord --> RepGen : "uses"
Coord --> FallbackMgr : "uses"
Coord --> AuditMgr : "uses"
Coord --> PersistMgr : "uses"
Coord --> EventPub : "uses"
Coord --> SealMgr : "uses"
Coord --> CheckMgr : "uses"
Coord --> ScriptVal : "uses"
Coord --> ResAssist : "uses"
Coord --> ErrorMgr : "uses"
Coord --> StatsCalc : "uses"
Coord --> LegacyParser : "uses"
Coord --> JobSvc : "uses"
Coord --> UMA03Int : "uses"
Coord --> UMA04Int : "uses"
Coord --> UMA05Int : "uses"

DupDet --> UMA05Client : "uses"
IDAssign --> UMA04Client : "uses"
UMA03Int --> UMA03Client : "uses"
UMA04Int --> UMA04Client : "uses"
UMA05Int --> UMA05Client : "uses"
NotifSvc --> SenasaClient : "uses"
NotifSvc --> StudBookClient : "uses"
SealMgr --> KizushiClient : "uses"
PersistMgr --> RepoPorts : "uses (port)"
EventPub --> Events : "publishes"

RepoPorts <|.. PgRepo : "implements"
EventPub <|.. KafkaPub : "implements"

note right of Domain Layer
  **Sin dependencias**
  hacia otras capas
  (Domain Purity)
end note

note right of Infrastructure Layer
  **Implementa ports**
  definidos en Domain
end note

@enduml
```

### 4.2. Reglas de Dependencia entre Capas

| Capa Origen | Capa Destino Permitida | Regla |
|-------------|------------------------|-------|
| **Interface** | Application | ✅ Directa |
| **Interface** | Domain | ❌ Prohibida (solo vía Application) |
| **Application** | Domain | ✅ Directa |
| **Application** | Infrastructure | ❌ Prohibida (solo vía Ports) |
| **Domain** | Application | ❌ Prohibida |
| **Domain** | Infrastructure | ❌ Prohibida |
| **Infrastructure** | Domain | ✅ Implementa Ports |
| **Infrastructure** | Application | ❌ Prohibida |

---

## 5. Diagrama de Clases UML Completo

### 5.1. Diagrama Principal

```plantuml
@startuml UC07_Final_Class_Design
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 7
skinparam classAttributeIconSize 0

title Diseño Final de Clases — UC07: Importación Masiva de Equinos Legacy (疾風)

package "🎯 Domain Layer" {
    
    class Importacion <<Aggregate Root>> {
        - id: UUID
        - archivo: ArchivoImportacion
        - mapeo: MapeoCampos
        - transformacion: TransformacionCustom?
        - configuracion: ConfiguracionImportacion
        - estado: EstadoImportacion
        - progreso: ProgresoImportacion
        - estadisticas: EstadisticasImportacion
        - tenantId: UUID
        - version: number
        - batches: ImportacionBatch[]
        - registros: ImportacionRegistro[]
        - errores: ImportacionError[]
        - logs: ImportacionLog[]
        - reportes: ImportacionReporte[]
        - equinosImportados: EquinoImportado[]
        - domainEvents: DomainEvent[]
        + static load(id: UUID, repo: ImportacionRepository): Promise<Result<Importacion, Error>>
        + iniciarImportacion(): Result<void, Error>
        + procesarLote(batch: ImportacionBatch): Result<void, Error>
        + pausarImportacion(): Result<void, Error>
        + reanudarImportacion(): Result<void, Error>
        + cancelarImportacion(): Result<void, Error>
        + ejecutarRollback(): Result<void, Error>
        + generarReporte(): Result<ImportacionReporte, Error>
        + getEvents(): DomainEvent[]
        + clearEvents(): void
    }
    
    class ImportacionBatch <<Entity>> {
        - id: UUID
        - importacionId: UUID
        - numeroLote: number
        - tamañoLote: number
        - estado: EstadoBatch
        - fechaInicio: DateTime?
        - fechaFin: DateTime?
        - checkpoint: CheckpointImportacion?
        - tenantId: UUID
        + static crear(importacionId: UUID, numeroLote: number, tamaño: number): Result<ImportacionBatch, Error>
        + iniciarProcesamiento(): Result<void, Error>
        + completarProcesamiento(): Result<void, Error>
        + fallarProcesamiento(error: string): Result<void, Error>
        + guardarCheckpoint(checkpoint: CheckpointImportacion): Result<void, Error>
    }
    
    class ImportacionRegistro <<Entity>> {
        - id: UUID
        - importacionId: UUID
        - batchId: UUID
        - numeroRegistro: number
        - datosLegacy: RegistroLegacy
        - datosTransformados: RegistroTransformado?
        - resultadoValidacion: ResultadoValidacion?
        - estado: EstadoRegistro
        - duplicadoDetectado: DuplicadoDetectado?
        - resolucionDuplicado: ResolucionDuplicado?
        - equinoImportadoId: UUID?
        - tenantId: UUID
        + static crear(importacionId: UUID, batchId: UUID, numero: number, datos: RegistroLegacy): Result<ImportacionRegistro, Error>
        + transformarDatos(datos: RegistroTransformado): Result<void, Error>
        + validarDatos(resultado: ResultadoValidacion): Result<void, Error>
        + marcarDuplicado(duplicado: DuplicadoDetectado): Result<void, Error>
        + resolverDuplicado(resolucion: ResolucionDuplicado): Result<void, Error>
        + completarImportacion(equinoId: UUID): Result<void, Error>
        + marcarError(error: string): Result<void, Error>
    }
    
    class ImportacionError <<Entity>> {
        - id: UUID
        - importacionId: UUID
        - registroId: UUID?
        - batchId: UUID?
        - tipoError: TipoError
        - prioridad: PrioridadError
        - mensaje: string
        - detalles: JSONB
        - resuelto: boolean
        - fechaResolucion: DateTime?
        - tenantId: UUID
        + static crear(importacionId: UUID, tipo: TipoError, prioridad: PrioridadError, mensaje: string): Result<ImportacionError, Error>
        + resolver(): Result<void, Error>
        + esCritico(): boolean
    }
    
    class ImportacionLog <<Entity>> {
        - id: UUID
        - importacionId: UUID
        - actorDID: DID
        - accion: string
        - recurso: string
        - fecha: DateTime
        - firmaPQC: FirmaHibrida
        - ltvArchiveRef: string
        - tenantId: UUID
        + static crear(importacionId: UUID, actorDID: DID, accion: string, recurso: string): Result<ImportacionLog, Error>
        + sellar(firma: FirmaHibrida, ltvRef: string): Result<void, Error>
    }
    
    class ImportacionReporte <<Entity>> {
        - id: UUID
        - importacionId: UUID
        - tipo: string
        - fechaGeneracion: DateTime
        - contenido: JSONB
        - firmaPQC: FirmaHibrida?
        - ltvArchiveRef: string?
        - tenantId: UUID
        + static crear(importacionId: UUID, tipo: string, contenido: JSONB): Result<ImportacionReporte, Error>
        + sellar(firma: FirmaHibrida, ltvRef: string): Result<void, Error>
        + exportar(formato: 'JSON' | 'PDF'): Result<ExportedReport, Error>
    }
    
    class MapeoCampos <<Entity>> {
        - id: UUID
        - nombre: string
        - descripcion: string
        - formatoOrigen: FormatoArchivoEnum
        - mapeos: JSONB
        - validaciones: JSONB
        - activo: boolean
        - tenantId: UUID
        - version: number
        + static crear(nombre: string, formato: FormatoArchivoEnum, mapeos: JSONB): Result<MapeoCampos, Error>
        + validar(): Result<void, Error>
        + activar(): Result<void, Error>
        + desactivar(): Result<void, Error>
        + esValido(): boolean
    }
    
    class TransformacionCustom <<Entity>> {
        - id: UUID
        - nombre: string
        - descripcion: string
        - script: string
        - lenguaje: string
        - sandboxConfig: JSONB
        - validado: boolean
        - fechaValidacion: DateTime?
        - tenantId: UUID
        - version: number
        + static crear(nombre: string, script: string, lenguaje: string): Result<TransformacionCustom, Error>
        + validarEnSandbox(): Result<void, Error>
        + ejecutar(datos: JSONB): Result<JSONB, Error>
        + esValido(): boolean
    }
    
    class EquinoImportado <<Entity>> {
        - id: UUID
        - importacionId: UUID
        - registroId: UUID
        - equinoId: UUID
        - datosLegacy: JSONB
        - datosTransformados: JSONB
        - identificadoresAsignados: JSONB
        - regularizacionPendiente: boolean
        - tenantId: UUID
        + static crear(importacionId: UUID, registroId: UUID, equinoId: UUID): Result<EquinoImportado, Error>
        + asignarIdentificadores(ids: JSONB): Result<void, Error>
        + marcarParaRegularizacion(): Result<void, Error>
        + completarRegularizacion(): Result<void, Error>
    }
    
    class ArchivoImportacion <<Value Object>> {
        - nombre: string
        - formato: FormatoArchivoEnum
        - tamaño: number
        - checksum: string
        - fechaSubida: DateTime
        - cifrado: boolean
        + static crear(nombre: string, formato: FormatoArchivoEnum, tamaño: number, checksum: string): Result<ArchivoImportacion, Error>
        + validar(): boolean
        + esCifrado(): boolean
    }
    
    class FormatoArchivo <<Value Object>> {
        - tipo: FormatoArchivoEnum
        - version: string
        - codificacion: string
        + static crear(tipo: FormatoArchivoEnum): Result<FormatoArchivo, Error>
        + validar(): boolean
    }
    
    class ProgresoImportacion <<Value Object>> {
        - totalRegistros: number
        - registrosProcesados: number
        - registrosExitosos: number
        - registrosFallidos: number
        - registrosDuplicados: number
        - porcentaje: number
        - fechaInicio: DateTime
        - fechaUltimaActualizacion: DateTime
        + static crear(total: number): Result<ProgresoImportacion, Error>
        + actualizar(procesados: number, exitosos: number, fallidos: number, duplicados: number): Result<ProgresoImportacion, Error>
        + completar(): boolean
    }
    
    class EstadisticasImportacion <<Value Object>> {
        - totalRegistros: number
        - registrosExitosos: number
        - registrosFallidos: number
        - registrosDuplicados: number
        - registrosOmitidos: number
        - tiempoTotal: number
        - tiempoPromedioPorRegistro: number
        - erroresPorTipo: JSONB
        + static crear(): Result<EstadisticasImportacion, Error>
        + actualizar(stats: JSONB): Result<EstadisticasImportacion, Error>
        + generarReporte(): JSONB
    }
    
    class ConfiguracionImportacion <<Value Object>> {
        - modo: ModoImportacion
        - tamañoLote: number
        - detectarDuplicados: boolean
        - asignarIDs: boolean
        - notificarSENASA: boolean
        - notificarStudBooks: boolean
        - rollbackEnErrorCritico: boolean
        - maxReintentos: number
        + static crear(modo: ModoImportacion): Result<ConfiguracionImportacion, Error>
        + validar(): boolean
    }
    
    class ResultadoValidacion <<Value Object>> {
        - valido: boolean
        - errores: JSONB
        - advertencias: JSONB
        - fechaValidacion: DateTime
        + static crear(valido: boolean, errores: JSONB, advertencias: JSONB): Result<ResultadoValidacion, Error>
        + esValido(): boolean
        + tieneErroresCriticos(): boolean
    }
    
    class RegistroLegacy <<Value Object>> {
        - datosOriginales: JSONB
        - formato: FormatoArchivoEnum
        - numeroLinea: number
        - cifrado: boolean
        + static crear(datos: JSONB, formato: FormatoArchivoEnum, linea: number): Result<RegistroLegacy, Error>
        + validar(): boolean
    }
    
    class RegistroTransformado <<Value Object>> {
        - datosTransformados: JSONB
        - mapeoAplicado: UUID
        - transformacionCustom: UUID?
        - fechaTransformacion: DateTime
        + static crear(datos: JSONB, mapeoId: UUID, transformId: UUID?): Result<RegistroTransformado, Error>
        + validar(): boolean
    }
    
    class DuplicadoDetectado <<Value Object>> {
        - equinoExistenteId: UUID
        - scoreSimilitud: number
        - camposCoincidentes: JSONB
        - fechaDeteccion: DateTime
        + static crear(equinoId: UUID, score: number, campos: JSONB): Result<DuplicadoDetectado, Error>
        + esDuplicadoExacto(): boolean
        + esDuplicadoProbable(): boolean
    }
    
    class ResolucionDuplicado <<Value Object>> {
        - tipoResolucion: string
        - equinoMantenerId: UUID
        - equinoDescartarId: UUID?
        - justificacion: string
        - fechaResolucion: DateTime
        + static crear(tipo: string, mantenerId: UUID, descartarId: UUID?, justificacion: string): Result<ResolucionDuplicado, Error>
        + validar(): boolean
    }
    
    class JobImportacion <<Value Object>> {
        - jobId: UUID
        - tipo: string
        - estado: EstadoJob
        - fechaCreacion: DateTime
        - fechaEjecucion: DateTime?
        - fechaFinalizacion: DateTime?
        - reintentos: number
        - maxReintentos: number
        + static crear(tipo: string): Result<JobImportacion, Error>
        + iniciar(): Result<void, Error>
        + completar(): Result<void, Error>
        + fallar(): Result<void, Error>
        + reintentar(): Result<void, Error>
    }
    
    class CheckpointImportacion <<Value Object>> {
        - batchId: UUID
        - ultimoRegistroProcesado: number
        - estado: JSONB
        - fechaCreacion: DateTime
        + static crear(batchId: UUID, ultimoRegistro: number, estado: JSONB): Result<CheckpointImportacion, Error>
        + restaurar(): Result<void, Error>
    }
    
    class ImportacionIniciada <<Domain Event>> {
        + importacionId: UUID
        + archivo: ArchivoImportacion
        + modo: ModoImportacion
        + timestamp: DateTime
    }
    
    class ImportacionCompletada <<Domain Event>> {
        + importacionId: UUID
        + estadisticas: EstadisticasImportacion
        + timestamp: DateTime
    }
    
    class ImportacionFallida <<Domain Event>> {
        + importacionId: UUID
        + error: string
        + timestamp: DateTime
    }
    
    class ImportacionPausada <<Domain Event>> {
        + importacionId: UUID
        + razon: string
        + timestamp: DateTime
    }
    
    class ImportacionReanudada <<Domain Event>> {
        + importacionId: UUID
        + timestamp: DateTime
    }
    
    class ImportacionCancelada <<Domain Event>> {
        + importacionId: UUID
        + razon: string
        + timestamp: DateTime
    }
    
    class ImportacionRollback <<Domain Event>> {
        + importacionId: UUID
        + razon: string
        + timestamp: DateTime
    }
    
    class DuplicadoDetectadoEvent <<Domain Event>> {
        + importacionId: UUID
        + registroId: UUID
        + duplicado: DuplicadoDetectado
        + timestamp: DateTime
    }
    
    class IdentificadorAsignado <<Domain Event>> {
        + importacionId: UUID
        + equinoImportadoId: UUID
        + identificadores: JSONB
        + timestamp: DateTime
    }
    
    class ProgresoActualizado <<Domain Event>> {
        + importacionId: UUID
        + progreso: ProgresoImportacion
        + timestamp: DateTime
    }
    
    class LoteProcesado <<Domain Event>> {
        + importacionId: UUID
        + batchId: UUID
        + estadisticas: JSONB
        + timestamp: DateTime
    }
    
    class ErrorDetectado <<Domain Event>> {
        + importacionId: UUID
        + errorId: UUID
        + tipoError: TipoError
        + prioridad: PrioridadError
        + timestamp: DateTime
    }
    
    interface ImportacionRepository <<Port>> {
        + save(importacion: Importacion): Promise<Result<void, Error>>
        + findById(id: UUID): Promise<Result<Importacion, Error>>
        + findByArchivoChecksum(checksum: string): Promise<Result<Importacion, Error>>
        + findActivas(): Promise<Result<Importacion[], Error>>
        + findCompletadas(): Promise<Result<Importacion[], Error>>
    }
    
    interface MapeoCamposRepository <<Port>> {
        + save(mapeo: MapeoCampos): Promise<Result<void, Error>>
        + findById(id: UUID): Promise<Result<MapeoCampos, Error>>
        + findByNombre(nombre: string): Promise<Result<MapeoCampos, Error>>
        + findByFormato(formato: FormatoArchivoEnum): Promise<Result<MapeoCampos[], Error>>
    }
    
    interface TransformacionCustomRepository <<Port>> {
        + save(transformacion: TransformacionCustom): Promise<Result<void, Error>>
        + findById(id: UUID): Promise<Result<TransformacionCustom, Error>>
        + findByNombre(nombre: string): Promise<Result<TransformacionCustom, Error>>
    }
}

package "📦 Application Layer" {
    
    class ImportacionCoordinator {
        - importacionRepo: ImportacionRepository
        - mapeoRepo: MapeoCamposRepository
        - transformRepo: TransformacionCustomRepository
        - authVal: AuthenticationValidator
        - authzVal: AuthorizationValidator
        - fileVal: FileValidator
        - mapConfig: MappingConfigurator
        - dataVal: DataValidator
        - dupDet: DuplicateDetector
        - idAssign: IDAssigner
        - batchProc: BatchProcessor
        - progTrack: ProgressTracker
        - rollbackMgr: RollbackManager
        - repGen: ReportGenerator
        - fallbackMgr: FallbackManager
        - auditMgr: AuditTrailManager
        - persistMgr: PersistenceManager
        - eventPub: EventPublisher
        - sealMgr: SealingManager
        - checkMgr: CheckpointManager
        - scriptVal: ScriptValidator
        - resAssist: ResolutionAssistant
        - errorMgr: ErrorManager
        - statsCalc: StatisticsCalculator
        - legacyParser: LegacyDataParser
        - jobSvc: JobSchedulerService
        - uma03Int: UMA03Integration
        - uma04Int: UMA04Integration
        - uma05Int: UMA05Integration
        - uow: UnitOfWork
        + iniciarImportacion(command: IniciarImportacionCommand, actor: ActorContext): Promise<Result<ImportacionResponse, Error>>
        + pausarImportacion(importacionId: UUID, actor: ActorContext): Promise<Result<void, Error>>
        + reanudarImportacion(importacionId: UUID, actor: ActorContext): Promise<Result<void, Error>>
        + cancelarImportacion(importacionId: UUID, actor: ActorContext): Promise<Result<void, Error>>
        + ejecutarRollback(importacionId: UUID, actor: ActorContext): Promise<Result<void, Error>>
        + consultarProgreso(importacionId: UUID, actor: ActorContext): Promise<Result<ProgresoResponse, Error>>
        + consultarLogs(importacionId: UUID, filtros: LogFiltros, actor: ActorContext): Promise<Result<LogResponse, Error>>
        + consultarReporte(importacionId: UUID, actor: ActorContext): Promise<Result<ReporteResponse, Error>>
        + exportarReporte(importacionId: UUID, formato: 'JSON' | 'PDF', actor: ActorContext): Promise<Result<ExportedReport, Error>>
        + consultarAuditTrail(importacionId: UUID, actor: ActorContext): Promise<Result<AuditEntry[], Error>>
        + configurarMapeo(command: ConfigurarMapeoCommand, actor: ActorContext): Promise<Result<MapeoResponse, Error>>
        + subirArchivo(archivo: File, actor: ActorContext): Promise<Result<ArchivoResponse, Error>>
        + ejecutarDryRun(command: DryRunCommand, actor: ActorContext): Promise<Result<DryRunResponse, Error>>
    }
    
    class FileValidator {
        - fileParser: FileParser
        + validateFile(archivo: File): Promise<Result<ArchivoImportacion, Error>>
        + validateFormato(archivo: File): Result<boolean, Error>
        + validateTamaño(archivo: File): Result<boolean, Error>
        + calcularChecksum(archivo: File): Result<string, Error>
    }
    
    class MappingConfigurator {
        - mapeoRepo: MapeoCamposRepository
        + configureMapping(command: ConfigurarMapeoCommand): Promise<Result<MapeoCampos, Error>>
        + validateMapping(mapeo: MapeoCampos): Result<void, Error>
        + getTemplates(): Result<MapeoCampos[], Error>
    }
    
    class DataTransformer {
        - scriptVal: ScriptValidator
        + transformData(datos: DatosParseados, mapeo: MapeoCampos, transformacion?: TransformacionCustom): Promise<Result<DatosTransformados, Error>>
        + applyBaseTransformation(datos: DatosParseados, mapeo: MapeoCampos): Result<DatosTransformados, Error>
        + applyCustomTransformation(datos: DatosParseados, transformacion: TransformacionCustom): Result<DatosTransformados, Error>
    }
    
    class DataValidator {
        + validateData(datos: DatosTransformados): Promise<Result<ResultadoValidacion, Error>>
        + validateEstructura(datos: DatosTransformados): Result<boolean, Error>
        + validateTipos(datos: DatosTransformados): Result<boolean, Error>
        + validateRangos(datos: DatosTransformados): Result<boolean, Error>
        + validateUnicidad(datos: DatosTransformados): Result<boolean, Error>
    }
    
    class DuplicateDetector {
        - uma05Int: UMA05Integration
        - fallbackMgr: FallbackManager
        + detectDuplicates(datos: DatosTransformados): Promise<Result<DuplicadoDetectado[], Error>>
        + detectDuplicatesBulk(datos: DatosTransformados[]): Promise<Result<DuplicadoDetectado[][], Error>>
        + checkExactDuplicates(datos: DatosTransformados): Promise<Result<DuplicadoDetectado[], Error>>
        + checkProbableDuplicates(datos: DatosTransformados): Promise<Result<DuplicadoDetectado[], Error>>
        + pauseIfHighDuplicateRate(duplicados: DuplicadoDetectado[], total: number): Promise<Result<boolean, Error>>
    }
    
    class IDAssigner {
        - uma04Int: UMA04Integration
        - fallbackMgr: FallbackManager
        + assignIDs(datos: DatosTransformados): Promise<Result<EquinoImportado, Error>>
        + assignIDsBulk(datos: DatosTransformados[]): Promise<Result<EquinoImportado[], Error>>
        + assignUELN(datos: DatosTransformados): Promise<Result<UELN, Error>>
        + assignDID(datos: DatosTransformados): Promise<Result<DID, Error>>
        + assignCodigoCaso(datos: DatosTransformados): Promise<Result<CodigoCaso, Error>>
        + checkIDUniqueness(ids: string[]): Promise<Result<boolean, Error>>
    }
    
    class BatchProcessor {
        - checkMgr: CheckpointManager
        - persistMgr: PersistenceManager
        + processBatches(datos: DatosTransformados[]): Promise<Result<void, Error>>
        + processBatch(batch: ImportacionBatch): Promise<Result<void, Error>>
        + pauseBatch(batchId: UUID): Promise<Result<void, Error>>
        + resumeBatch(batchId: UUID): Promise<Result<void, Error>>
        + cancelBatch(batchId: UUID): Promise<Result<void, Error>>
        + saveCheckpoint(batch: ImportacionBatch): Promise<Result<void, Error>>
        + restoreCheckpoint(batchId: UUID): Promise<Result<ImportacionBatch, Error>>
    }
    
    class ProgressTracker {
        + trackProgress(importacion: Importacion): Promise<Result<ProgresoImportacion, Error>>
        + updateProgress(importacion: Importacion, procesados: number, exitosos: number, fallidos: number, duplicados: number): Promise<Result<void, Error>>
        + getProgress(importacionId: UUID): Promise<Result<ProgresoImportacion, Error>>
    }
    
    class RollbackManager {
        - persistMgr: PersistenceManager
        - auditMgr: AuditTrailManager
        - checkMgr: CheckpointManager
        + executeRollback(importacionId: UUID): Promise<Result<void, Error>>
        + executeSelectiveRollback(importacionId: UUID, batches: UUID[]): Promise<Result<void, Error>>
        + createSavepoint(transaction: Transaction): Promise<Result<Savepoint, Error>>
        + restoreSavepoint(savepoint: Savepoint): Promise<Result<void, Error>>
        + logRollback(importacionId: UUID, reason: string): Promise<Result<void, Error>>
    }
    
    class ReportGenerator {
        - statsCalc: StatisticsCalculator
        + generateReport(importacion: Importacion): Promise<Result<ImportacionReporte, Error>>
        + generateSimulationReport(datos: DatosTransformados): Promise<Result<ImportacionReporte, Error>>
        + exportReport(reporte: ImportacionReporte, formato: 'JSON' | 'PDF'): Promise<Result<ExportedReport, Error>>
    }
    
    class FallbackManager {
        - jobSvc: JobSchedulerService
        - dupDet: DuplicateDetector
        - idAssign: IDAssigner
        - notifSvc: NotificationService
        + handleDuplicateDetectionFallback(datos: DatosTransformados): Promise<Result<DuplicadoDetectado[], Error>>
        + handleIDAssignmentFallback(datos: DatosTransformados): Promise<Result<EquinoImportado, Error>>
        + handleSENASAFallback(importacion: Importacion): Promise<Result<void, Error>>
        + handleStudBookFallback(importacion: Importacion): Promise<Result<void, Error>>
        + scheduleRetryJob(jobType: string, data: JSONB, delay: number): Promise<Result<void, Error>>
    }
    
    class NotificationService {
        - senasaClient: SENASAClient
        - studBookClient: StudBookClient
        - notifyClient: NOTIFYClient
        + notifySENASA(importacion: Importacion): Promise<Result<void, Error>>
        + notifyStudBooks(importacion: Importacion): Promise<Result<void, Error>>
        + notifyStakeholders(importacion: Importacion): Promise<Result<void, Error>>
        + scheduleDeferredNotification(importacion: Importacion): Promise<Result<void, Error>>
    }
    
    class AuditTrailManager {
        - auditRepo: AuditEntryRepository
        - kizushiClient: KIZUSHIClient
        + logAuditEntry(actorDID: DID, accion: string, recurso: string): Promise<Result<ImportacionLog, Error>>
        + queryAuditTrail(filtros: AuditFiltros): Promise<Result<ImportacionLog[], Error>>
        + exportAuditTrail(formato: 'JSON' | 'PDF'): Promise<Result<ExportedAudit, Error>>
    }
    
    class PersistenceManager {
        - importacionRepo: ImportacionRepository
        - batchRepo: ImportacionBatchRepository
        - registroRepo: ImportacionRegistroRepository
        - errorRepo: ImportacionErrorRepository
        - logRepo: ImportacionLogRepository
        - reporteRepo: ImportacionReporteRepository
        - mapeoRepo: MapeoCamposRepository
        - transformRepo: TransformacionCustomRepository
        - equinoImpRepo: EquinoImportadoRepository
        - uow: UnitOfWork
        + persistData(importacion: Importacion): Promise<Result<void, Error>>
        + persistBatch(batch: ImportacionBatch): Promise<Result<void, Error>>
        + persistRegistro(registro: ImportacionRegistro): Promise<Result<void, Error>>
        + persistError(error: ImportacionError): Promise<Result<void, Error>>
        + persistLog(log: ImportacionLog): Promise<Result<void, Error>>
        + persistReporte(reporte: ImportacionReporte): Promise<Result<void, Error>>
        + persistMapeo(mapeo: MapeoCampos): Promise<Result<void, Error>>
        + persistTransformacion(transformacion: TransformacionCustom): Promise<Result<void, Error>>
        + persistEquinoImportado(equino: EquinoImportado): Promise<Result<void, Error>>
    }
    
    class EventPublisher {
        - kafkaProducer: KafkaProducer
        + publishEvent(event: DomainEvent): Promise<Result<void, Error>>
        + publishEvents(events: DomainEvent[]): Promise<Result<void, Error>>
    }
    
    class SealingManager {
        - kizushiClient: KIZUSHIClient
        + sealEvent(event: DomainEvent): Promise<Result<LTVArchive, Error>>
        + sealEvents(events: DomainEvent[]): Promise<Result<LTVArchive[], Error>>
    }
    
    class CheckpointManager {
        - redisClient: RedisClient
        + saveCheckpoint(batch: ImportacionBatch): Promise<Result<void, Error>>
        + restoreCheckpoint(batchId: UUID): Promise<Result<ImportacionBatch, Error>>
        + deleteCheckpoint(batchId: UUID): Promise<Result<void, Error>>
        + listCheckpoints(importacionId: UUID): Promise<Result<CheckpointImportacion[], Error>>
    }
    
    class ScriptValidator {
        - sandbox: Sandbox
        + validateScript(script: string, language: string): Promise<Result<void, Error>>
        + executeScript(script: string, language: string, data: JSONB): Promise<Result<JSONB, Error>>
        + checkScriptSecurity(script: string): Promise<Result<void, Error>>
    }
    
    class ResolutionAssistant {
        - dupDet: DuplicateDetector
        + suggestResolutions(duplicados: DuplicadoDetectado[]): Promise<Result<SugerenciaResolucion[], Error>>
        + applyResolution(duplicado: DuplicadoDetectado, resolucion: ResolucionDuplicado): Promise<Result<void, Error>>
        + validateResolution(resolucion: ResolucionDuplicado): Promise<Result<boolean, Error>>
    }
    
    class ErrorManager {
        - errorRepo: ImportacionErrorRepository
        + logError(importacionId: UUID, tipo: TipoError, prioridad: PrioridadError, mensaje: string): Promise<Result<ImportacionError, Error>>
        + resolveError(errorId: UUID): Promise<Result<void, Error>>
        + escalateError(errorId: UUID): Promise<Result<void, Error>>
        + ignoreError(errorId: UUID, justificacion: string): Promise<Result<void, Error>>
    }
    
    class StatisticsCalculator {
        + calculateStatistics(importacion: Importacion): Promise<Result<EstadisticasImportacion, Error>>
        + calculateBatchStatistics(batch: ImportacionBatch): Promise<Result<JSONB, Error>>
        + calculateErrorStatistics(importacionId: UUID): Promise<Result<JSONB, Error>>
    }
    
    class LegacyDataParser {
        - fileParser: FileParser
        + parseFile(archivo: ArchivoImportacion): Promise<Result<DatosParseados, Error>>
        + detectFormat(archivo: ArchivoImportacion): Promise<Result<FormatoArchivoEnum, Error>>
        + extractData(archivo: ArchivoImportacion, formato: FormatoArchivoEnum): Promise<Result<JSONB, Error>>
    }
    
    class JobSchedulerService {
        - scheduler: BullScheduler
        + scheduleRetryJob(jobType: string, data: JSONB, delay: number): Promise<Result<void, Error>>
        + scheduleRecurringJob(jobType: string, cron: string, data: JSONB): Promise<Result<void, Error>>
        + cancelJob(jobId: string): Promise<Result<void, Error>>
    }
    
    class UMA03Integration {
        - uma03Client: UMA03Client
        + registerGenealogy(datos: DatosTransformados): Promise<Result<void, Error>>
        + regularizeEquinos(equinos: EquinoImportado[]): Promise<Result<void, Error>>
    }
    
    class UMA04Integration {
        - uma04Client: UMA04Client
        + assignIDs(datos: DatosTransformados): Promise<Result<EquinoImportado[], Error>>
        + assignIDsBulk(datos: DatosTransformados[]): Promise<Result<EquinoImportado[], Error>>
    }
    
    class UMA05Integration {
        - uma05Client: UMA05Client
        + detectDuplicates(datos: DatosTransformados): Promise<Result<DuplicadoDetectado[], Error>>
        + detectDuplicatesBulk(datos: DatosTransformados[]): Promise<Result<DuplicadoDetectado[][], Error>>
    }
    
    class ImportacionFactory {
        + static create(archivo: ArchivoImportacion, mapeo: MapeoCampos, configuracion: ConfiguracionImportacion): Result<Importacion, Error>
    }
    
    class MapeoCamposFactory {
        + static create(nombre: string, formato: FormatoArchivoEnum, mapeos: JSONB): Result<MapeoCampos, Error>
    }
    
    class TransformacionCustomFactory {
        + static create(nombre: string, script: string, lenguaje: string): Result<TransformacionCustom, Error>
    }
    
    class ArchivoValidoSpecification {
        + isSatisfiedBy(archivo: ArchivoImportacion): boolean
    }
    
    class MapeoCompletoSpecification {
        + isSatisfiedBy(mapeo: MapeoCampos): boolean
    }
    
    class DatosTransformadosSpecification {
        + isSatisfiedBy(datos: DatosTransformados): boolean
    }
    
    class DuplicadosResueltosSpecification {
        + isSatisfiedBy(duplicados: DuplicadoDetectado[]): boolean
    }
    
    class IniciarImportacionCommand <<DTO>> {
        + archivo: File
        + mapeoId: UUID
        + transformacionId?: UUID
        + configuracion: ConfiguracionImportacionDTO
        + modo: ModoImportacion
    }
    
    class DryRunCommand <<DTO>> {
        + archivo: File
        + mapeoId: UUID
        + transformacionId?: UUID
        + configuracion: ConfiguracionImportacionDTO
    }
    
    class ConfigurarMapeoCommand <<DTO>> {
        + nombre: string
        + descripcion: string
        + formatoOrigen: FormatoArchivoEnum
        + mapeos: JSONB
        + validaciones: JSONB
    }
    
    class ImportacionResponse <<DTO>> {
        + id: UUID
        + archivo: ArchivoImportacionDTO
        + mapeo: MapeoCamposDTO
        + estado: EstadoImportacion
        + progreso: ProgresoImportacionDTO
        + estadisticas: EstadisticasImportacionDTO
        + jobId: UUID
        + reporte?: ReporteDTO
    }
    
    class ProgresoResponse <<DTO>> {
        + importacionId: UUID
        + progreso: ProgresoImportacionDTO
        + batchesProcesados: number
        + batchesTotales: number
        + porcentaje: number
    }
    
    class ReporteResponse <<DTO>> {
        + importacionId: UUID
        + tipo: string
        + fechaGeneracion: DateTime
        + contenido: JSONB
        + estadisticas: EstadisticasImportacionDTO
    }
}

package "🖥️ Interface Layer" {
    
    class ImportacionController {
        - coordinator: ImportacionCoordinator
        + post(body: IniciarImportacionDTO, headers: RequestHeaders): Promise<Response>
        + get(id: UUID, headers: RequestHeaders): Promise<Response>
        + list(queryParams: QueryParams, headers: RequestHeaders): Promise<Response>
        + postPausar(id: UUID, headers: RequestHeaders): Promise<Response>
        + postReanudar(id: UUID, headers: RequestHeaders): Promise<Response>
        + postCancelar(id: UUID, headers: RequestHeaders): Promise<Response>
        + postRollback(id: UUID, headers: RequestHeaders): Promise<Response>
        + getProgreso(id: UUID, headers: RequestHeaders): Promise<Response>
        + getLogs(id: UUID, queryParams: QueryParams, headers: RequestHeaders): Promise<Response>
        + getReporte(id: UUID, headers: RequestHeaders): Promise<Response>
        + getExportarReporte(id: UUID, queryParams: QueryParams, headers: RequestHeaders): Promise<Response>
        + getAuditTrail(id: UUID, queryParams: QueryParams, headers: RequestHeaders): Promise<Response>
        + postMapeo(body: ConfigurarMapeoDTO, headers: RequestHeaders): Promise<Response>
        + postArchivo(file: File, headers: RequestHeaders): Promise<Response>
        + postDryRun(body: DryRunDTO, headers: RequestHeaders): Promise<Response>
    }
    
    class IniciarImportacionDTO {
        + archivo_id: string
        + mapeo_id: string
        + transformacion_id?: string
        + configuracion: object
        + modo: string
    }
    
    class DryRunDTO {
        + archivo_id: string
        + mapeo_id: string
        + transformacion_id?: string
        + configuracion: object
    }
    
    class ConfigurarMapeoDTO {
        + nombre: string
        + descripcion: string
        + formato_origen: string
        + mapeos: object
        + validaciones: object
    }
}

package "⚙️ Infrastructure Layer" {
    
    class PostgreSQLImportacionRepository {
        - connection: Pool
        + save(importacion: Importacion): Promise<Result<void, Error>>
        + findById(id: UUID): Promise<Result<Importacion, Error>>
        + findByArchivoChecksum(checksum: string): Promise<Result<Importacion, Error>>
        + findActivas(): Promise<Result<Importacion[], Error>>
        + findCompletadas(): Promise<Result<Importacion[], Error>>
    }
    
    class PostgreSQLMapeoCamposRepository {
        - connection: Pool
        + save(mapeo: MapeoCampos): Promise<Result<void, Error>>
        + findById(id: UUID): Promise<Result<MapeoCampos, Error>>
        + findByNombre(nombre: string): Promise<Result<MapeoCampos, Error>>
        + findByFormato(formato: FormatoArchivoEnum): Promise<Result<MapeoCampos[], Error>>
    }
    
    class PostgreSQLTransformacionCustomRepository {
        - connection: Pool
        + save(transformacion: TransformacionCustom): Promise<Result<void, Error>>
        + findById(id: UUID): Promise<Result<TransformacionCustom, Error>>
        + findByNombre(nombre: string): Promise<Result<TransformacionCustom, Error>>
    }
    
    class KafkaEventPublisher {
        - producer: Producer
        + publishEvent(event: DomainEvent): Promise<Result<void, Error>>
    }
    
    class KIZUSHIClient {
        - grpcChannel: Channel
        + sealEvent(event: DomainEvent): Promise<Result<LTVArchive, Error>>
        + logAudit(entry: ImportacionLog): Promise<Result<void, Error>>
    }
    
    class StudBookClient {
        - httpClient: HttpClient
        + validarGenealogia(importacion: Importacion): Promise<Result<StudBookResponse, Error>>
        + notifyRegistro(importacion: Importacion): Promise<Result<void, Error>>
    }
    
    class SENASAClient {
        - httpClient: HttpClient
        + notifyImportacion(importacion: Importacion): Promise<Result<void, Error>>
    }
    
    class DNALabClient {
        - httpClient: HttpClient
        + processSamples(muestras: MuestrasDNA): Promise<Result<JobId, Error>>
        + receiveResult(jobId: JobId): Promise<Result<ResultadoDNA, Error>>
    }
    
    class UMA03Client {
        - httpClient: HttpClient
        + registerGenealogy(datos: DatosTransformados): Promise<Result<void, Error>>
        + regularizeEquinos(equinos: EquinoImportado[]): Promise<Result<void, Error>>
    }
    
    class UMA04Client {
        - httpClient: HttpClient
        + assignIDs(datos: DatosTransformados): Promise<Result<EquinoImportado[], Error>>
    }
    
    class UMA05Client {
        - httpClient: HttpClient
        + detectDuplicates(datos: DatosTransformados): Promise<Result<DuplicadoDetectado[], Error>>
    }
}

' Relaciones de dominio
Importacion "1" *-- "0..*" ImportacionBatch : "procesa en lotes"
Importacion "1" *-- "0..*" ImportacionRegistro : "registra"
Importacion "1" *-- "0..*" ImportacionError : "logkea errores"
Importacion "1" *-- "0..*" ImportacionLog : "audit trail"
Importacion "1" *-- "0..*" ImportacionReporte : "genera reportes"
Importacion "1" *-- "0..*" EquinoImportado : "importa equinos"
Importacion "1" -- "1" ArchivoImportacion : "archivo"
Importacion "1" -- "1" MapeoCampos : "mapeo"
Importacion "0..1" -- "0..1" TransformacionCustom : "transformación"
Importacion "1" -- "1" ConfiguracionImportacion : "configuración"
Importacion "1" -- "1" ProgresoImportacion : "progreso"
Importacion "1" -- "1" EstadisticasImportacion : "estadísticas"

ImportacionBatch "1" -- "0..1" CheckpointImportacion : "checkpoint"

ImportacionRegistro "1" -- "1" RegistroLegacy : "datos legacy"
ImportacionRegistro "0..1" -- "0..1" RegistroTransformado : "datos transformados"
ImportacionRegistro "0..1" -- "0..1" ResultadoValidacion : "validación"
ImportacionRegistro "0..1" -- "0..1" DuplicadoDetectado : "duplicado"
ImportacionRegistro "0..1" -- "0..1" ResolucionDuplicado : "resolución"

ImportacionError "1" -- "1" TipoError : "tipo"
ImportacionError "1" -- "1" PrioridadError : "prioridad"

ImportacionLog "1" -- "1" FirmaHibrida : "firmado con"

ImportacionReporte "0..1" -- "0..1" FirmaHibrida : "firmado con"

MapeoCampos "1" -- "1" FormatoArchivoEnum : "formato origen"

TransformacionCustom "1" -- "1" JSONB : "sandbox config"

EquinoImportado "1" -- "1" Equino : "equino creado"

Importacion ..> ImportacionIniciada : "emite"
Importacion ..> ImportacionCompletada : "emite"
Importacion ..> ImportacionFallida : "emite"
Importacion ..> ImportacionPausada : "emite"
Importacion ..> ImportacionReanudada : "emite"
Importacion ..> ImportacionCancelada : "emite"
Importacion ..> ImportacionRollback : "emite"
Importacion ..> DuplicadoDetectadoEvent : "emite"
Importacion ..> IdentificadorAsignado : "emite"
Importacion ..> ProgresoActualizado : "emite"
Importacion ..> LoteProcesado : "emite"
Importacion ..> ErrorDetectado : "emite"

' Relaciones de aplicación
ImportacionCoordinator --> AuthenticationValidator
ImportacionCoordinator --> AuthorizationValidator
ImportacionCoordinator --> FileValidator
ImportacionCoordinator --> MappingConfigurator
ImportacionCoordinator --> DataValidator
ImportacionCoordinator --> DuplicateDetector
ImportacionCoordinator --> IDAssigner
ImportacionCoordinator --> BatchProcessor
ImportacionCoordinator --> ProgressTracker
ImportacionCoordinator --> RollbackManager
ImportacionCoordinator --> ReportGenerator
ImportacionCoordinator --> FallbackManager
ImportacionCoordinator --> AuditTrailManager
ImportacionCoordinator --> PersistenceManager
ImportacionCoordinator --> EventPublisher
ImportacionCoordinator --> SealingManager
ImportacionCoordinator --> CheckpointManager
ImportacionCoordinator --> ScriptValidator
ImportacionCoordinator --> ResolutionAssistant
ImportacionCoordinator --> ErrorManager
ImportacionCoordinator --> StatisticsCalculator
ImportacionCoordinator --> LegacyDataParser
ImportacionCoordinator --> JobSchedulerService
ImportacionCoordinator --> UMA03Integration
ImportacionCoordinator --> UMA04Integration
ImportacionCoordinator --> UMA05Integration

FileValidator --> LegacyDataParser
MappingConfigurator --> MapeoCamposRepository
DataTransformer --> ScriptValidator
DataTransformer --> TransformacionCustomRepository
DuplicateDetector --> UMA05Integration
DuplicateDetector --> FallbackManager
IDAssigner --> UMA04Integration
IDAssigner --> FallbackManager
BatchProcessor --> CheckpointManager
BatchProcessor --> PersistenceManager
RollbackManager --> PersistenceManager
RollbackManager --> AuditTrailManager
ReportGenerator --> StatisticsCalculator
FallbackManager --> JobSchedulerService
NotificationService --> SENASAClient
NotificationService --> StudBookClient
NotificationService --> NOTIFYClient
AuditTrailManager --> KIZUSHIClient
SealingManager --> KIZUSHIClient
CheckpointManager --> RedisClient
ScriptValidator --> Sandbox
UMA03Integration --> UMA03Client
UMA04Integration --> UMA04Client
UMA05Integration --> UMA05Client

' Relaciones de interfaz
ImportacionController --> ImportacionCoordinator
ImportacionController --> IniciarImportacionDTO
ImportacionController --> DryRunDTO
ImportacionController --> ConfigurarMapeoDTO

' Relaciones de infraestructura
PostgreSQLImportacionRepository ..|> ImportacionRepository
PostgreSQLMapeoCamposRepository ..|> MapeoCamposRepository
PostgreSQLTransformacionCustomRepository ..|> TransformacionCustomRepository
KafkaEventPublisher ..|> EventPublisher

note right of Importacion
  **Aggregate Root:**
  - Controla proceso completo
  - Valida archivo y mapeo
  - Emite eventos
  - Firma con PQC + LTV
  - Integra con UMA-03/04/05
  - Maneja rollback
  - Procesa asíncronamente
end note

note right of ImportacionBatch
  **Procesamiento por Lotes:**
  - Divide importación en lotes
  - Procesa lotes en paralelo
  - Checkpointing para recovery
end note

note right of ImportacionRegistro
  **Registro Individual:**
  - Un equino importado
  - Estado de procesamiento
  - Datos transformados
  - Detección de duplicados
end note

note right of TransformacionCustom
  **Transformación Custom:**
  - Script configurable
  - Ejecutado en sandbox
  - Validado antes de ejecución
end note

note right of EquinoImportado
  **Equino Importado:**
  - Creado desde datos legacy
  - Vinculado con Importacion
  - Listo para regularización
end note

note right of ImportacionCoordinator
  **Orchestrator Principal:**
  Coordina todas las operaciones
  de importación masiva
  con información legacy
end note

note right of DuplicateDetector
  **Detección de Duplicados:**
  - Integración con UMA-05
  - Procesamiento en bulk
  - Fallback a detección local
end note

note right of IDAssigner
  **Asignación de IDs:**
  - Integración con UMA-04
  - UELN + DID + código caso
  - Fallback a asignación local
end note

note right of BatchProcessor
  **Procesamiento por Lotes:**
  - Divide importación
  - Procesa en paralelo
  - Checkpointing
end note

note right of RollbackManager
  **Rollback Transaccional:**
  - Unit of Work pattern
  - Savepoints de BD
  - Reversión completa
end note

note right of FallbackManager
  **Gestor de Fallbacks:**
  - Asignación local de IDs
  - Detección local de duplicados
  - Notificación diferida
end note

@enduml
```

### 5.2. Resumen de Clases

| Capa | Tipo | Cantidad | Ejemplos |
|------|------|----------|----------|
| **Domain** | Aggregate Root | 1 | Importacion |
| **Domain** | Entity | 9 | ImportacionBatch, ImportacionRegistro, ImportacionError, ImportacionLog, ImportacionReporte, MapeoCampos, TransformacionCustom, EquinoImportado, Importacion |
| **Domain** | Value Object | 12 | ArchivoImportacion, FormatoArchivo, ProgresoImportacion, EstadisticasImportacion, ConfiguracionImportacion, ResultadoValidacion, RegistroLegacy, RegistroTransformado, DuplicadoDetectado, ResolucionDuplicado, JobImportacion, CheckpointImportacion |
| **Domain** | Domain Event | 12 | ImportacionIniciada, ImportacionCompletada, ImportacionFallida, ImportacionPausada, ImportacionReanudada, ImportacionCancelada, ImportacionRollback, DuplicadoDetectadoEvent, IdentificadorAsignado, ProgresoActualizado, LoteProcesado, ErrorDetectado |
| **Domain** | Repository Port | 3 | ImportacionRepository, MapeoCamposRepository, TransformacionCustomRepository |
| **Application** | Coordinator | 1 | ImportacionCoordinator |
| **Application** | Validators | 5 | FileValidator, MappingConfigurator, DataValidator, ScriptValidator, ResolutionAssistant |
| **Application** | Detectors/Assigners | 2 | DuplicateDetector, IDAssigner |
| **Application** | Processors | 3 | BatchProcessor, ProgressTracker, LegacyDataParser |
| **Application** | Managers | 6 | RollbackManager, ReportGenerator, FallbackManager, AuditTrailManager, PersistenceManager, SealingManager, CheckpointManager, ErrorManager, StatisticsCalculator, JobSchedulerService |
| **Application** | Publishers | 2 | EventPublisher, NotificationService |
| **Application** | Integrations | 3 | UMA03Integration, UMA04Integration, UMA05Integration |
| **Application** | Factories | 3 | ImportacionFactory, MapeoCamposFactory, TransformacionCustomFactory |
| **Application** | Specifications | 4 | ArchivoValido, MapeoCompleto, DatosTransformados, DuplicadosResueltos |
| **Application** | DTOs | 6 | IniciarImportacionCommand, DryRunCommand, ConfigurarMapeoCommand, ImportacionResponse, ProgresoResponse, ReporteResponse |
| **Interface** | Controller | 1 | ImportacionController |
| **Interface** | DTOs | 3 | IniciarImportacionDTO, DryRunDTO, ConfigurarMapeoDTO |
| **Infrastructure** | Repository Adapters | 3 | PostgreSQLImportacionRepository, PostgreSQLMapeoCamposRepository, PostgreSQLTransformacionCustomRepository |
| **Infrastructure** | Publisher Adapters | 1 | KafkaEventPublisher |
| **Infrastructure** | Client Adapters | 10 | StudBookClient, SENASAClient, DNALabClient, UMA03Client, UMA04Client, UMA05Client, KIZUSHIClient, SHUGOClient, HITOClient, NOTIFYClient |
| **TOTAL** | — | **~100** | — |

---

## 6. Domain Layer (Capa de Dominio)

### 6.1. Aggregate Root: Importacion (con procesamiento asíncrono)

```typescript
// domain/entities/importacion.entity.ts
import { AggregateRoot } from '../base/aggregate-root';
import { Result } from '../base/result';
import { ArchivoImportacion } from '../value-objects/archivo-importacion.vo';
import { MapeoCampos } from './mapeo-campos.entity';
import { TransformacionCustom } from './transformacion-custom.entity';
import { ConfiguracionImportacion } from '../value-objects/configuracion-importacion.vo';
import { EstadoImportacion } from '../value-objects/estado-importacion.enum';
import { ProgresoImportacion } from '../value-objects/progreso-importacion.vo';
import { EstadisticasImportacion } from '../value-objects/estadisticas-importacion.vo';
import { ImportacionBatch } from './importacion-batch.entity';
import { ImportacionRegistro } from './importacion-registro.entity';
import { ImportacionError } from './importacion-error.entity';
import { ImportacionLog } from './importacion-log.entity';
import { ImportacionReporte } from './importacion-reporte.entity';
import { EquinoImportado } from './equino-importado.entity';
import { ImportacionIniciada } from '../events/importacion-iniciada.event';
import { ImportacionCompletada } from '../events/importacion-completada.event';
import { ImportacionFallida } from '../events/importacion-fallida.event';
import { ImportacionPausada } from '../events/importacion-pausada.event';
import { ImportacionReanudada } from '../events/importacion-reanudada.event';
import { ImportacionCancelada } from '../events/importacion-cancelada.event';
import { ImportacionRollback } from '../events/importacion-rollback.event';

export class Importacion extends AggregateRoot {
  private constructor(props: ImportacionProps) {
    super(props);
    this.validateInvariants();
  }
  
  public static async load(id: UUID, repo: ImportacionRepository): Promise<Result<Importacion, Error>> {
    const importacionResult = await repo.findById(id);
    if (importacionResult.isFailure) return Result.fail(importacionResult.error);
    
    const importacion = importacionResult.value;
    
    // INV-UC07-012: Tenant isolation
    // (Se valida a nivel de aplicación)
    
    return Result.ok(importacion);
  }
  
  public iniciarImportacion(): Result<void, Error> {
    // INV-UC07-001: Archivo válido
    if (!this.archivo.validar()) {
      return Result.fail(new ArchivoInvalidoError(this.archivo.nombre));
    }
    
    // INV-UC07-002: Mapeo completo
    if (!this.mapeo.esValido()) {
      return Result.fail(new MapeoIncompletoError(this.mapeo.id));
    }
    
    // INV-UC07-003: Tamaño de lote válido
    if (this.configuracion.tamañoLote <= 0 || this.configuracion.tamañoLote > 10000) {
      return Result.fail(new TamañoLoteInvalidoError(this.configuracion.tamañoLote));
    }
    
    // Cambiar estado
    this.estado = EstadoImportacion.EnProgreso;
    this.progreso = ProgresoImportacion.crear(0).value;
    this.estadisticas = EstadisticasImportacion.crear().value;
    this.version += 1;
    this.updatedAt = new Date();
    
    // Emitir evento
    this.addEvent(new ImportacionIniciada({
      importacionId: this.id,
      archivo: this.archivo,
      modo: this.configuracion.modo,
      timestamp: new Date(),
    }));
    
    return Result.ok(undefined);
  }
  
  public procesarLote(batch: ImportacionBatch): Result<void, Error> {
    if (this.estado !== EstadoImportacion.EnProgreso) {
      return Result.fail(new EstadoInvalidoError(this.estado, EstadoImportacion.EnProgreso));
    }
    
    batch.iniciarProcesamiento();
    this.version += 1;
    this.updatedAt = new Date();
    
    this.addEvent(new LoteProcesado({
      importacionId: this.id,
      batchId: batch.id,
      estadisticas: {},
      timestamp: new Date(),
    }));
    
    return Result.ok(undefined);
  }
  
  public pausarImportacion(razon: string): Result<void, Error> {
    if (this.estado !== EstadoImportacion.EnProgreso) {
      return Result.fail(new EstadoInvalidoError(this.estado, EstadoImportacion.EnProgreso));
    }
    
    this.estado = EstadoImportacion.Pausada;
    this.version += 1;
    this.updatedAt = new Date();
    
    this.addEvent(new ImportacionPausada({
      importacionId: this.id,
      razon,
      timestamp: new Date(),
    }));
    
    return Result.ok(undefined);
  }
  
  public reanudarImportacion(): Result<void, Error> {
    if (this.estado !== EstadoImportacion.Pausada) {
      return Result.fail(new EstadoInvalidoError(this.estado, EstadoImportacion.Pausada));
    }
    
    this.estado = EstadoImportacion.EnProgreso;
    this.version += 1;
    this.updatedAt = new Date();
    
    this.addEvent(new ImportacionReanudada({
      importacionId: this.id,
      timestamp: new Date(),
    }));
    
    return Result.ok(undefined);
  }
  
  public cancelarImportacion(razon: string): Result<void, Error> {
    if (this.estado === EstadoImportacion.Completada || this.estado === EstadoImportacion.Cancelada) {
      return Result.fail(new EstadoInvalidoError(this.estado, 'no Completada/Cancelada'));
    }
    
    this.estado = EstadoImportacion.Cancelada;
    this.version += 1;
    this.updatedAt = new Date();
    
    this.addEvent(new ImportacionCancelada({
      importacionId: this.id,
      razon,
      timestamp: new Date(),
    }));
    
    return Result.ok(undefined);
  }
  
  public ejecutarRollback(razon: string): Result<void, Error> {
    if (this.estado !== EstadoImportacion.EnProgreso && this.estado !== EstadoImportacion.Pausada) {
      return Result.fail(new EstadoInvalidoError(this.estado, 'EnProgreso/Pausada'));
    }
    
    this.estado = EstadoImportacion.Rollback;
    this.version += 1;
    this.updatedAt = new Date();
    
    this.addEvent(new ImportacionRollback({
      importacionId: this.id,
      razon,
      timestamp: new Date(),
    }));
    
    return Result.ok(undefined);
  }
  
  public completarImportacion(): Result<void, Error> {
    if (this.estado !== EstadoImportacion.EnProgreso) {
      return Result.fail(new EstadoInvalidoError(this.estado, EstadoImportacion.EnProgreso));
    }
    
    this.estado = EstadoImportacion.Completada;
    this.version += 1;
    this.updatedAt = new Date();
    
    this.addEvent(new ImportacionCompletada({
      importacionId: this.id,
      estadisticas: this.estadisticas,
      timestamp: new Date(),
    }));
    
    return Result.ok(undefined);
  }
  
  public fallarImportacion(error: string): Result<void, Error> {
    this.estado = EstadoImportacion.Fallida;
    this.version += 1;
    this.updatedAt = new Date();
    
    this.addEvent(new ImportacionFallida({
      importacionId: this.id,
      error,
      timestamp: new Date(),
    }));
    
    return Result.ok(undefined);
  }
  
  public generarReporte(): Result<ImportacionReporte, Error> {
    if (this.estado !== EstadoImportacion.Completada) {
      return Result.fail(new EstadoInvalidoError(this.estado, EstadoImportacion.Completada));
    }
    
    const reporteResult = ImportacionReporte.crear(
      this.id,
      'Estadísticas de Importación',
      this.estadisticas.generarReporte()
    );
    if (reporteResult.isFailure) return Result.fail(reporteResult.error);
    
    this.reportes.push(reporteResult.value);
    this.version += 1;
    this.updatedAt = new Date();
    
    return Result.ok(reporteResult.value);
  }
  
  private validateInvariants(): void {
    // INV-UC07-001: Archivo válido
    if (!this.archivo.validar()) {
      throw new InvarianteVioladoError(`Archivo inválido: ${this.archivo.nombre}`);
    }
    
    // INV-UC07-002: Mapeo completo
    if (!this.mapeo.esValido()) {
      throw new InvarianteVioladoError(`Mapeo incompleto: ${this.mapeo.id}`);
    }
    
    // INV-UC07-003: Tamaño de lote válido
    if (this.configuracion.tamañoLote <= 0 || this.configuracion.tamañoLote > 10000) {
      throw new InvarianteVioladoError(`Tamaño de lote inválido: ${this.configuracion.tamañoLote}`);
    }
    
    // INV-UC07-004: Progreso consistente
    if (this.progreso.registrosProcesados > this.progreso.totalRegistros) {
      throw new InvarianteVioladoError('Progreso inconsistente: procesados > total');
    }
    
    // INV-UC07-005: Estadísticas consistentes
    if (this.estadisticas.totalRegistros !== this.progreso.totalRegistros) {
      throw new InvarianteVioladoError('Estadísticas inconsistentes con progreso');
    }
    
    // INV-UC07-008: Datos legacy cifrados
    if (!this.archivo.esCifrado()) {
      throw new InvarianteVioladoError('Datos legacy deben estar cifrados');
    }
    
    // INV-UC07-012: Tenant isolation
    if (!this.tenantId) {
      throw new InvarianteVioladoError(`tenantId es obligatorio`);
    }
    
    // INV-UC07-018: Script custom validado
    if (this.transformacion && !this.transformacion.esValido()) {
      throw new InvarianteVioladoError('Script custom debe estar validado');
    }
  }
}
```

### 6.2. Entity: ImportacionBatch

```typescript
// domain/entities/importacion-batch.entity.ts
import { Entity } from '../base/entity';
import { Result } from '../base/result';
import { EstadoBatch } from '../value-objects/estado-batch.enum';
import { CheckpointImportacion } from '../value-objects/checkpoint-importacion.vo';

export class ImportacionBatch extends Entity {
  private constructor(props: BatchProps) {
    super(props);
    this.validateInvariants();
  }
  
  public static crear(
    importacionId: UUID,
    numeroLote: number,
    tamaño: number
  ): Result<ImportacionBatch, Error> {
    // INV-BATCH-001: Tamaño válido
    if (tamaño <= 0 || tamaño > 10000) {
      return Result.fail(new TamañoLoteInvalidoError(tamaño));
    }
    
    const batch = new ImportacionBatch({
      id: uuidv4(),
      importacionId,
      numeroLote,
      tamañoLote: tamaño,
      estado: EstadoBatch.Pendiente,
      fechaInicio: null,
      fechaFin: null,
      checkpoint: null,
      tenantId: uuidv4(),
      createdAt: new Date(),
      updatedAt: new Date(),
    });
    
    return Result.ok(batch);
  }
  
  public iniciarProcesamiento(): Result<void, Error> {
    if (this.estado !== EstadoBatch.Pendiente) {
      return Result.fail(new EstadoInvalidoError(this.estado, EstadoBatch.Pendiente));
    }
    
    this.estado = EstadoBatch.Procesando;
    this.fechaInicio = new Date();
    this.updatedAt = new Date();
    
    return Result.ok(undefined);
  }
  
  public completarProcesamiento(): Result<void, Error> {
    if (this.estado !== EstadoBatch.Procesando) {
      return Result.fail(new EstadoInvalidoError(this.estado, EstadoBatch.Procesando));
    }
    
    this.estado = EstadoBatch.Completado;
    this.fechaFin = new Date();
    this.updatedAt = new Date();
    
    return Result.ok(undefined);
  }
  
  public fallarProcesamiento(error: string): Result<void, Error> {
    this.estado = EstadoBatch.Fallido;
    this.fechaFin = new Date();
    this.updatedAt = new Date();
    
    return Result.ok(undefined);
  }
  
  public guardarCheckpoint(checkpoint: CheckpointImportacion): Result<void, Error> {
    // INV-BATCH-003: Checkpoint si procesando
    if (this.estado !== EstadoBatch.Procesando) {
      return Result.fail(new EstadoInvalidoError(this.estado, EstadoBatch.Procesando));
    }
    
    this.checkpoint = checkpoint;
    this.updatedAt = new Date();
    
    return Result.ok(undefined);
  }
  
  private validateInvariants(): void {
    // INV-BATCH-001: Tamaño válido
    if (this.tamañoLote <= 0 || this.tamañoLote > 10000) {
      throw new InvarianteVioladoError(`Tamaño de lote inválido: ${this.tamañoLote}`);
    }
    
    // INV-BATCH-002: Fechas consistentes
    if (this.fechaFin && this.fechaInicio && this.fechaFin < this.fechaInicio) {
      throw new InvarianteVioladoError('fechaFin debe ser >= fechaInicio');
    }
    
    // INV-BATCH-003: Checkpoint si procesando
    if (this.estado === EstadoBatch.Procesando && !this.checkpoint) {
      throw new InvarianteVioladoError('Batch en procesamiento debe tener checkpoint');
    }
    
    // INV-BATCH-004: Fecha fin si completado
    if (this.estado === EstadoBatch.Completado && !this.fechaFin) {
      throw new InvarianteVioladoError('Batch completado debe tener fecha fin');
    }
  }
}
```

### 6.3. Entity: ImportacionRegistro

```typescript
// domain/entities/importacion-registro.entity.ts
import { Entity } from '../base/entity';
import { Result } from '../base/result';
import { RegistroLegacy } from '../value-objects/registro-legacy.vo';
import { RegistroTransformado } from '../value-objects/registro-transformado.vo';
import { ResultadoValidacion } from '../value-objects/resultado-validacion.vo';
import { EstadoRegistro } from '../value-objects/estado-registro.enum';
import { DuplicadoDetectado } from '../value-objects/duplicado-detectado.vo';
import { ResolucionDuplicado } from '../value-objects/resolucion-duplicado.vo';

export class ImportacionRegistro extends Entity {
  private constructor(props: RegistroProps) {
    super(props);
    this.validateInvariants();
  }
  
  public static crear(
    importacionId: UUID,
    batchId: UUID,
    numero: number,
    datos: RegistroLegacy
  ): Result<ImportacionRegistro, Error> {
    // INV-REG-001: Datos legacy presentes
    if (!datos.validar()) {
      return Result.fail(new DatosLegacyInvalidosError());
    }
    
    const registro = new ImportacionRegistro({
      id: uuidv4(),
      importacionId,
      batchId,
      numeroRegistro: numero,
      datosLegacy: datos,
      datosTransformados: null,
      resultadoValidacion: null,
      estado: EstadoRegistro.Pendiente,
      duplicadoDetectado: null,
      resolucionDuplicado: null,
      equinoImportadoId: null,
      tenantId: uuidv4(),
      createdAt: new Date(),
      updatedAt: new Date(),
    });
    
    return Result.ok(registro);
  }
  
  public transformarDatos(datos: RegistroTransformado): Result<void, Error> {
    if (this.estado !== EstadoRegistro.Pendiente && this.estado !== EstadoRegistro.Validado) {
      return Result.fail(new EstadoInvalidoError(this.estado, 'Pendiente/Validado'));
    }
    
    // INV-REG-002: Datos transformados si transformado
    if (!datos.validar()) {
      return Result.fail(new DatosTransformadosInvalidosError());
    }
    
    this.datosTransformados = datos;
    this.estado = EstadoRegistro.Transformado;
    this.updatedAt = new Date();
    
    return Result.ok(undefined);
  }
  
  public validarDatos(resultado: ResultadoValidacion): Result<void, Error> {
    if (this.estado !== EstadoRegistro.Pendiente) {
      return Result.fail(new EstadoInvalidoError(this.estado, EstadoRegistro.Pendiente));
    }
    
    this.resultadoValidacion = resultado;
    this.estado = resultado.esValido() ? EstadoRegistro.Validado : EstadoRegistro.Error;
    this.updatedAt = new Date();
    
    return Result.ok(undefined);
  }
  
  public marcarDuplicado(duplicado: DuplicadoDetectado): Result<void, Error> {
    if (this.estado !== EstadoRegistro.Transformado) {
      return Result.fail(new EstadoInvalidoError(this.estado, EstadoRegistro.Transformado));
    }
    
    this.duplicadoDetectado = duplicado;
    this.estado = EstadoRegistro.Duplicado;
    this.updatedAt = new Date();
    
    return Result.ok(undefined);
  }
  
  public resolverDuplicado(resolucion: ResolucionDuplicado): Result<void, Error> {
    if (this.estado !== EstadoRegistro.Duplicado) {
      return Result.fail(new EstadoInvalidoError(this.estado, EstadoRegistro.Duplicado));
    }
    
    // INV-REG-005: Resolución si duplicado resuelto
    if (!resolucion.validar()) {
      return Result.fail(new ResolucionDuplicadoInvalidaError());
    }
    
    this.resolucionDuplicado = resolucion;
    this.estado = EstadoRegistro.Importado;
    this.updatedAt = new Date();
    
    return Result.ok(undefined);
  }
  
  public completarImportacion(equinoId: UUID): Result<void, Error> {
    if (this.estado !== EstadoRegistro.Transformado && this.estado !== EstadoRegistro.Duplicado) {
      return Result.fail(new EstadoInvalidoError(this.estado, 'Transformado/Duplicado'));
    }
    
    // INV-REG-006: Equino importado si completado
    this.equinoImportadoId = equinoId;
    this.estado = EstadoRegistro.Importado;
    this.updatedAt = new Date();
    
    return Result.ok(undefined);
  }
  
  public marcarError(error: string): Result<void, Error> {
    this.estado = EstadoRegistro.Error;
    this.updatedAt = new Date();
    
    return Result.ok(undefined);
  }
  
  public esValido(): boolean {
    return this.datosLegacy.validar() &&
           (this.datosTransformados === null || this.datosTransformados.validar()) &&
           (this.resultadoValidacion === null || this.resultadoValidacion.esValido());
  }
  
  private validateInvariants(): void {
    // INV-REG-001: Datos legacy presentes
    if (!this.datosLegacy) {
      throw new InvarianteVioladoError('Datos legacy son obligatorios');
    }
    
    // INV-REG-002: Datos transformados si validado
    if ([EstadoRegistro.Transformado, EstadoRegistro.Duplicado, EstadoRegistro.Importado].includes(this.estado) && !this.datosTransformados) {
      throw new InvarianteVioladoError('Datos transformados son obligatorios en estado Transformado/Duplicado/Importado');
    }
    
    // INV-REG-003: Resultado validación si validado
    if ([EstadoRegistro.Validado, EstadoRegistro.Transformado, EstadoRegistro.Duplicado, EstadoRegistro.Importado].includes(this.estado) && !this.resultadoValidacion) {
      throw new InvarianteVioladoError('Resultado de validación es obligatorio en estado Validado/Transformado/Duplicado/Importado');
    }
    
    // INV-REG-004: Duplicado detectado si estado Duplicado
    if (this.estado === EstadoRegistro.Duplicado && !this.duplicadoDetectado) {
      throw new InvarianteVioladoError('Duplicado detectado es obligatorio en estado Duplicado');
    }
    
    // INV-REG-005: Resolución si duplicado resuelto
    if (this.duplicadoDetectado && !this.resolucionDuplicado && this.estado === EstadoRegistro.Importado) {
      throw new InvarianteVioladoError('Resolución de duplicado es obligatoria si duplicado detectado y estado Importado');
    }
    
    // INV-REG-006: Equino importado si completado
    if (this.estado === EstadoRegistro.Importado && !this.equinoImportadoId) {
      throw new InvarianteVioladoError('Equino importado es obligatorio en estado Importado');
    }
  }
}
```

### 6.4. Entity: ImportacionError

```typescript
// domain/entities/importacion-error.entity.ts
import { Entity } from '../base/entity';
import { Result } from '../base/result';
import { TipoError } from '../value-objects/tipo-error.enum';
import { PrioridadError } from '../value-objects/prioridad-error.enum';

export class ImportacionError extends Entity {
  private constructor(props: ErrorProps) {
    super(props);
    this.validateInvariants();
  }
  
  public static crear(
    importacionId: UUID,
    tipo: TipoError,
    prioridad: PrioridadError,
    mensaje: string
  ): Result<ImportacionError, Error> {
    // INV-ERR-002: Mensaje no vacío
    if (mensaje.length === 0) {
      return Result.fail(new MensajeErrorVacioError());
    }
    
    const error = new ImportacionError({
      id: uuidv4(),
      importacionId,
      registroId: null,
      batchId: null,
      tipoError: tipo,
      prioridad,
      mensaje,
      detalles: {},
      resuelto: false,
      fechaResolucion: null,
      tenantId: uuidv4(),
      createdAt: new Date(),
    });
    
    return Result.ok(error);
  }
  
  public resolver(): Result<void, Error> {
    // INV-ERR-001: Fecha resolución si resuelto
    this.resuelto = true;
    this.fechaResolucion = new Date();
    
    return Result.ok(undefined);
  }
  
  public esCritico(): boolean {
    return this.prioridad === PrioridadError.Critico;
  }
  
  private validateInvariants(): void {
    // INV-ERR-001: Fecha resolución si resuelto
    if (this.resuelto && !this.fechaResolucion) {
      throw new InvarianteVioladoError('Error resuelto debe tener fecha de resolución');
    }
    
    // INV-ERR-002: Mensaje no vacío
    if (this.mensaje.length === 0) {
      throw new InvarianteVioladoError('Mensaje de error no puede estar vacío');
    }
    
    // INV-ERR-003: Detalles válidos
    if (typeof this.detalles !== 'object') {
      throw new InvarianteVioladoError('Detalles de error deben ser un objeto JSON');
    }
  }
}
```

### 6.5. Entity: ImportacionLog (Append-Only)

```typescript
// domain/entities/importacion-log.entity.ts
import { Entity } from '../base/entity';
import { Result } from '../base/result';
import { FirmaHibrida } from '../value-objects/firma-hibrida.vo';

export class ImportacionLog extends Entity {
  private constructor(props: LogProps) {
    super(props);
    this.validateInvariants();
  }
  
  public static crear(
    importacionId: UUID,
    actorDID: DID,
    accion: string,
    recurso: string
  ): Result<ImportacionLog, Error> {
    // INV-LOG-001: Firma PQC válida
    // (Se valida al sellar)
    
    const log = new ImportacionLog({
      id: uuidv4(),
      importacionId,
      actorDID,
      accion,
      recurso,
      fecha: new Date(),
      firmaPQC: null,
      ltvArchiveRef: null,
      tenantId: uuidv4(),
    });
    
    return Result.ok(log);
  }
  
  public sellar(firma: FirmaHibrida, ltvRef: string): Result<void, Error> {
    // INV-LOG-001: Firma PQC válida
    if (!firma.valida()) {
      return Result.fail(new FirmaPQCInvalidaError());
    }
    
    this.firmaPQC = firma;
    this.ltvArchiveRef = ltvRef;
    
    return Result.ok(undefined);
  }
  
  private validateInvariants(): void {
    // INV-LOG-001: Firma PQC válida
    if (this.firmaPQC && !this.firmaPQC.valida()) {
      throw new InvarianteVioladoError('Firma PQC debe ser válida');
    }
    
    // INV-LOG-002: LTV Archive referenciado
    if (this.firmaPQC && !this.ltvArchiveRef) {
      throw new InvarianteVioladoError('LTV Archive debe estar referenciado si firma PQC existe');
    }
    
    // INV-LOG-003: Append-only
    // (Se valida a nivel de BD con triggers)
  }
}

// Nota: Esta entidad es append-only. Los triggers de BD previenen UPDATE y DELETE.
```

### 6.6. Entity: ImportacionReporte

```typescript
// domain/entities/importacion-reporte.entity.ts
import { Entity } from '../base/entity';
import { Result } from '../base/result';
import { FirmaHibrida } from '../value-objects/firma-hibrida.vo';

export class ImportacionReporte extends Entity {
  private constructor(props: ReporteProps) {
    super(props);
    this.validateInvariants();
  }
  
  public static crear(
    importacionId: UUID,
    tipo: string,
    contenido: JSONB
  ): Result<ImportacionReporte, Error> {
    const reporte = new ImportacionReporte({
      id: uuidv4(),
      importacionId,
      tipo,
      fechaGeneracion: new Date(),
      contenido,
      firmaPQC: null,
      ltvArchiveRef: null,
      tenantId: uuidv4(),
    });
    
    return Result.ok(reporte);
  }
  
  public sellar(firma: FirmaHibrida, ltvRef: string): Result<void, Error> {
    // INV-REP-001: Firma PQC válida
    if (!firma.valida()) {
      return Result.fail(new FirmaPQCInvalidaError());
    }
    
    this.firmaPQC = firma;
    this.ltvArchiveRef = ltvRef;
    
    return Result.ok(undefined);
  }
  
  public exportar(formato: 'JSON' | 'PDF'): Result<ExportedReport, Error> {
    // Lógica de exportación
    return Result.ok({
      formato,
      contenido: this.contenido,
      fechaExportacion: new Date(),
    });
  }
  
  private validateInvariants(): void {
    // INV-REP-001: Firma PQC válida
    if (this.firmaPQC && !this.firmaPQC.valida()) {
      throw new InvarianteVioladoError('Firma PQC debe ser válida');
    }
    
    // INV-REP-002: LTV Archive si sellado
    if (this.firmaPQC && !this.ltvArchiveRef) {
      throw new InvarianteVioladoError('LTV Archive debe estar referenciado si firma PQC existe');
    }
    
    // INV-REP-003: Contenido válido
    if (typeof this.contenido !== 'object') {
      throw new InvarianteVioladoError('Contenido debe ser un objeto JSON');
    }
  }
}
```

### 6.7. Entity: MapeoCampos

```typescript
// domain/entities/mapeo-campos.entity.ts
import { Entity } from '../base/entity';
import { Result } from '../base/result';
import { FormatoArchivoEnum } from '../value-objects/formato-archivo.enum';

export class MapeoCampos extends Entity {
  private constructor(props: MapeoProps) {
    super(props);
    this.validateInvariants();
  }
  
  public static crear(
    nombre: string,
    formato: FormatoArchivoEnum,
    mapeos: JSONB
  ): Result<MapeoCampos, Error> {
    // INV-MAP-001: Nombre no vacío
    if (nombre.length === 0) {
      return Result.fail(new NombreMapeoVacioError());
    }
    
    // INV-MAP-002: Mapeos válidos
    if (typeof mapeos !== 'object') {
      return Result.fail(new MapeosInvalidosError());
    }
    
    const mapeo = new MapeoCampos({
      id: uuidv4(),
      nombre,
      descripcion: '',
      formatoOrigen: formato,
      mapeos,
      validaciones: {},
      activo: true,
      tenantId: uuidv4(),
      version: 1,
      createdAt: new Date(),
      updatedAt: new Date(),
    });
    
    return Result.ok(mapeo);
  }
  
  public validar(): Result<void, Error> {
    // INV-MAP-001: Nombre no vacío
    if (this.nombre.length === 0) {
      return Result.fail(new NombreMapeoVacioError());
    }
    
    // INV-MAP-002: Mapeos válidos
    if (typeof this.mapeos !== 'object') {
      return Result.fail(new MapeosInvalidosError());
    }
    
    // INV-MAP-003: Validaciones válidas
    if (typeof this.validaciones !== 'object') {
      return Result.fail(new ValidacionesInvalidasError());
    }
    
    return Result.ok(undefined);
  }
  
  public activar(): Result<void, Error> {
    this.activo = true;
    this.version += 1;
    this.updatedAt = new Date();
    
    return Result.ok(undefined);
  }
  
  public desactivar(): Result<void, Error> {
    this.activo = false;
    this.version += 1;
    this.updatedAt = new Date();
    
    return Result.ok(undefined);
  }
  
  public esValido(): boolean {
    return this.validar().isSuccess && this.activo;
  }
  
  private validateInvariants(): void {
    // INV-MAP-001: Nombre no vacío
    if (this.nombre.length === 0) {
      throw new InvarianteVioladoError('Nombre de mapeo no puede estar vacío');
    }
    
    // INV-MAP-002: Mapeos válidos
    if (typeof this.mapeos !== 'object') {
      throw new InvarianteVioladoError('Mapeos deben ser un objeto JSON');
    }
    
    // INV-MAP-003: Validaciones válidas
    if (typeof this.validaciones !== 'object') {
      throw new InvarianteVioladoError('Validaciones deben ser un objeto JSON');
    }
  }
}
```

### 6.8. Entity: TransformacionCustom

```typescript
// domain/entities/transformacion-custom.entity.ts
import { Entity } from '../base/entity';
import { Result } from '../base/result';

export class TransformacionCustom extends Entity {
  private constructor(props: TransformProps) {
    super(props);
    this.validateInvariants();
  }
  
  public static crear(
    nombre: string,
    script: string,
    lenguaje: string
  ): Result<TransformacionCustom, Error> {
    // INV-TRANS-001: Script no vacío
    if (script.length === 0) {
      return Result.fail(new ScriptVacioError());
    }
    
    // INV-TRANS-002: Lenguaje soportado
    if (!['JavaScript', 'Python'].includes(lenguaje)) {
      return Result.fail(new LenguajeNoSoportadoError(lenguaje));
    }
    
    const transformacion = new TransformacionCustom({
      id: uuidv4(),
      nombre,
      descripcion: '',
      script,
      lenguaje,
      sandboxConfig: {},
      validado: false,
      fechaValidacion: null,
      tenantId: uuidv4(),
      version: 1,
      createdAt: new Date(),
      updatedAt: new Date(),
    });
    
    return Result.ok(transformacion);
  }
  
  public validarEnSandbox(): Result<void, Error> {
    // Validación en sandbox
    this.validado = true;
    this.fechaValidacion = new Date();
    this.version += 1;
    this.updatedAt = new Date();
    
    return Result.ok(undefined);
  }
  
  public ejecutar(datos: JSONB): Result<JSONB, Error> {
    // INV-TRANS-004: Fecha validación si validado
    if (!this.validado) {
      return Result.fail(new ScriptNoValidadoError());
    }
    
    // Ejecutar script en sandbox
    return Result.ok(datos);
  }
  
  public esValido(): boolean {
    return this.validado && this.fechaValidacion !== null;
  }
  
  private validateInvariants(): void {
    // INV-TRANS-001: Script no vacío
    if (this.script.length === 0) {
      throw new InvarianteVioladoError('Script no puede estar vacío');
    }
    
    // INV-TRANS-002: Lenguaje soportado
    if (!['JavaScript', 'Python'].includes(this.lenguaje)) {
      throw new InvarianteVioladoError(`Lenguaje no soportado: ${this.lenguaje}`);
    }
    
    // INV-TRANS-003: Sandbox config válido
    if (typeof this.sandboxConfig !== 'object') {
      throw new InvarianteVioladoError('Sandbox config debe ser un objeto JSON');
    }
    
    // INV-TRANS-004: Fecha validación si validado
    if (this.validado && !this.fechaValidacion) {
      throw new InvarianteVioladoError('Script validado debe tener fecha de validación');
    }
  }
}
```

### 6.9. Entity: EquinoImportado

```typescript
// domain/entities/equino-importado.entity.ts
import { Entity } from '../base/entity';
import { Result } from '../base/result';

export class EquinoImportado extends Entity {
  private constructor(props: EquinoImpProps) {
    super(props);
    this.validateInvariants();
  }
  
  public static crear(
    importacionId: UUID,
    registroId: UUID,
    equinoId: UUID
  ): Result<EquinoImportado, Error> {
    const equino = new EquinoImportado({
      id: uuidv4(),
      importacionId,
      registroId,
      equinoId,
      datosLegacy: {},
      datosTransformados: {},
      identificadoresAsignados: {},
      regularizacionPendiente: true,
      tenantId: uuidv4(),
      createdAt: new Date(),
    });
    
    return Result.ok(equino);
  }
  
  public asignarIdentificadores(ids: JSONB): Result<void, Error> {
    // INV-EQIMP-003: IDs asignados
    if (typeof ids !== 'object' || Object.keys(ids).length === 0) {
      return Result.fail(new IdentificadoresInvalidosError());
    }
    
    this.identificadoresAsignados = ids;
    
    return Result.ok(undefined);
  }
  
  public marcarParaRegularizacion(): Result<void, Error> {
    this.regularizacionPendiente = true;
    
    return Result.ok(undefined);
  }
  
  public completarRegularizacion(): Result<void, Error> {
    this.regularizacionPendiente = false;
    
    return Result.ok(undefined);
  }
  
  private validateInvariants(): void {
    // INV-EQIMP-001: Datos legacy presentes
    if (typeof this.datosLegacy !== 'object' || Object.keys(this.datosLegacy).length === 0) {
      throw new InvarianteVioladoError('Datos legacy deben estar presentes');
    }
    
    // INV-EQIMP-002: Datos transformados presentes
    if (typeof this.datosTransformados !== 'object' || Object.keys(this.datosTransformados).length === 0) {
      throw new InvarianteVioladoError('Datos transformados deben estar presentes');
    }
    
    // INV-EQIMP-003: IDs asignados
    if (typeof this.identificadoresAsignados !== 'object' || Object.keys(this.identificadoresAsignados).length === 0) {
      throw new InvarianteVioladoError('Identificadores deben estar asignados');
    }
  }
}
```

### 6.10. Value Objects Clave

#### **ArchivoImportacion**

```typescript
// domain/value-objects/archivo-importacion.vo.ts
import { ValueObject } from '../base/value-object';
import { Result } from '../base/result';
import { FormatoArchivoEnum } from './formato-archivo.enum';

export class ArchivoImportacion extends ValueObject<ArchivoProps> {
  private constructor(props: ArchivoProps) {
    super(props);
  }
  
  public static crear(
    nombre: string,
    formato: FormatoArchivoEnum,
    tamaño: number,
    checksum: string
  ): Result<ArchivoImportacion, Error> {
    // Validar nombre
    if (nombre.length === 0 || nombre.length > 255) {
      return Result.fail(new NombreArchivoInvalidoError(nombre));
    }
    
    // Validar tamaño
    if (tamaño <= 0 || tamaño > 10 * 1024 * 1024 * 1024) { // 10GB
      return Result.fail(new TamañoArchivoInvalidoError(tamaño));
    }
    
    // Validar checksum
    if (checksum.length !== 64) { // SHA-256
      return Result.fail(new ChecksumInvalidoError(checksum));
    }
    
    return Result.ok(new ArchivoImportacion({
      nombre,
      formato,
      tamaño,
      checksum,
      fechaSubida: new Date(),
      cifrado: true,
    }));
  }
  
  public validar(): boolean {
    return this.props.nombre.length > 0 &&
           this.props.nombre.length <= 255 &&
           this.props.tamaño > 0 &&
           this.props.tamaño <= 10 * 1024 * 1024 * 1024 &&
           this.props.checksum.length === 64 &&
           this.props.cifrado;
  }
  
  public esCifrado(): boolean {
    return this.props.cifrado;
  }
  
  public equals(other: ArchivoImportacion): boolean {
    return this.props.checksum === other.props.checksum;
  }
}
```

#### **ProgresoImportacion**

```typescript
// domain/value-objects/progreso-importacion.vo.ts
import { ValueObject } from '../base/value-object';
import { Result } from '../base/result';

export class ProgresoImportacion extends ValueObject<ProgresoProps> {
  private constructor(props: ProgresoProps) {
    super(props);
  }
  
  public static crear(total: number): Result<ProgresoImportacion, Error> {
    if (total <= 0) {
      return Result.fail(new TotalRegistrosInvalidoError(total));
    }
    
    return Result.ok(new ProgresoImportacion({
      totalRegistros: total,
      registrosProcesados: 0,
      registrosExitosos: 0,
      registrosFallidos: 0,
      registrosDuplicados: 0,
      porcentaje: 0,
      fechaInicio: new Date(),
      fechaUltimaActualizacion: new Date(),
    }));
  }
  
  public actualizar(
    procesados: number,
    exitosos: number,
    fallidos: number,
    duplicados: number
  ): Result<ProgresoImportacion, Error> {
    // INV-UC07-004: Progreso consistente
    if (procesados > this.props.totalRegistros) {
      return Result.fail(new ProgresoInconsistenteError(procesados, this.props.totalRegistros));
    }
    
    const porcentaje = (procesados / this.props.totalRegistros) * 100;
    
    return Result.ok(new ProgresoImportacion({
      ...this.props,
      registrosProcesados: procesados,
      registrosExitosos: exitosos,
      registrosFallidos: fallidos,
      registrosDuplicados: duplicados,
      porcentaje,
      fechaUltimaActualizacion: new Date(),
    }));
  }
  
  public completar(): boolean {
    return this.props.registrosProcesados === this.props.totalRegistros;
  }
  
  public equals(other: ProgresoImportacion): boolean {
    return this.props.registrosProcesados === other.props.registrosProcesados &&
           this.props.totalRegistros === other.props.totalRegistros;
  }
}
```

#### **EstadisticasImportacion**

```typescript
// domain/value-objects/estadisticas-importacion.vo.ts
import { ValueObject } from '../base/value-object';
import { Result } from '../base/result';

export class EstadisticasImportacion extends ValueObject<EstadisticasProps> {
  private constructor(props: EstadisticasProps) {
    super(props);
  }
  
  public static crear(): Result<EstadisticasImportacion, Error> {
    return Result.ok(new EstadisticasImportacion({
      totalRegistros: 0,
      registrosExitosos: 0,
      registrosFallidos: 0,
      registrosDuplicados: 0,
      registrosOmitidos: 0,
      tiempoTotal: 0,
      tiempoPromedioPorRegistro: 0,
      erroresPorTipo: {},
    }));
  }
  
  public actualizar(stats: JSONB): Result<EstadisticasImportacion, Error> {
    // INV-UC07-005: Estadísticas consistentes
    return Result.ok(new EstadisticasImportacion({
      ...this.props,
      ...stats,
    }));
  }
  
  public generarReporte(): JSONB {
    return {
      total: this.props.totalRegistros,
      exitosos: this.props.registrosExitosos,
      fallidos: this.props.registrosFallidos,
      duplicados: this.props.registrosDuplicados,
      omitidos: this.props.registrosOmitidos,
      tiempoTotal: this.props.tiempoTotal,
      tiempoPromedio: this.props.tiempoPromedioPorRegistro,
      erroresPorTipo: this.props.erroresPorTipo,
      tasaExito: (this.props.registrosExitosos / this.props.totalRegistros) * 100,
      tasaError: (this.props.registrosFallidos / this.props.totalRegistros) * 100,
      tasaDuplicados: (this.props.registrosDuplicados / this.props.totalRegistros) * 100,
    };
  }
  
  public equals(other: EstadisticasImportacion): boolean {
    return this.props.totalRegistros === other.props.totalRegistros &&
           this.props.registrosExitosos === other.props.registrosExitosos;
  }
}
```

#### **ConfiguracionImportacion**

```typescript
// domain/value-objects/configuracion-importacion.vo.ts
import { ValueObject } from '../base/value-object';
import { Result } from '../base/result';
import { ModoImportacion } from './modo-importacion.enum';

export class ConfiguracionImportacion extends ValueObject<ConfigProps> {
  private constructor(props: ConfigProps) {
    super(props);
  }
  
  public static crear(modo: ModoImportacion): Result<ConfiguracionImportacion, Error> {
    return Result.ok(new ConfiguracionImportacion({
      modo,
      tamañoLote: 1000,
      detectarDuplicados: true,
      asignarIDs: true,
      notificarSENASA: true,
      notificarStudBooks: true,
      rollbackEnErrorCritico: true,
      maxReintentos: 3,
    }));
  }
  
  public validar(): boolean {
    // INV-UC07-003: Tamaño de lote válido
    return this.props.tamañoLote > 0 &&
           this.props.tamañoLote <= 10000 &&
           this.props.maxReintentos >= 0 &&
           this.props.maxReintentos <= 10;
  }
  
  public equals(other: ConfiguracionImportacion): boolean {
    return this.props.modo === other.props.modo &&
           this.props.tamañoLote === other.props.tamañoLote;
  }
}
```

#### **ResultadoValidacion**

```typescript
// domain/value-objects/resultado-validacion.vo.ts
import { ValueObject } from '../base/value-object';
import { Result } from '../base/result';

export class ResultadoValidacion extends ValueObject<ResultadoValProps> {
  private constructor(props: ResultadoValProps) {
    super(props);
  }
  
  public static crear(
    valido: boolean,
    errores: JSONB,
    advertencias: JSONB
  ): Result<ResultadoValidacion, Error> {
    return Result.ok(new ResultadoValidacion({
      valido,
      errores,
      advertencias,
      fechaValidacion: new Date(),
    }));
  }
  
  public esValido(): boolean {
    return this.props.valido;
  }
  
  public tieneErroresCriticos(): boolean {
    return Object.keys(this.props.errores).some(e => e.prioridad === 'Critico');
  }
  
  public equals(other: ResultadoValidacion): boolean {
    return this.props.valido === other.props.valido &&
           JSON.stringify(this.props.errores) === JSON.stringify(other.props.errores);
  }
}
```

#### **RegistroLegacy**

```typescript
// domain/value-objects/registro-legacy.vo.ts
import { ValueObject } from '../base/value-object';
import { Result } from '../base/result';
import { FormatoArchivoEnum } from './formato-archivo.enum';

export class RegistroLegacy extends ValueObject<RegistroLegacyProps> {
  private constructor(props: RegistroLegacyProps) {
    super(props);
  }
  
  public static crear(
    datos: JSONB,
    formato: FormatoArchivoEnum,
    linea: number
  ): Result<RegistroLegacy, Error> {
    // INV-REG-001: Datos legacy presentes
    if (typeof datos !== 'object' || Object.keys(datos).length === 0) {
      return Result.fail(new DatosLegacyInvalidosError());
    }
    
    if (linea <= 0) {
      return Result.fail(new NumeroLineaInvalidoError(linea));
    }
    
    return Result.ok(new RegistroLegacy({
      datosOriginales: datos,
      formato,
      numeroLinea: linea,
      cifrado: true,
    }));
  }
  
  public validar(): boolean {
    return typeof this.props.datosOriginales === 'object' &&
           Object.keys(this.props.datosOriginales).length > 0 &&
           this.props.numeroLinea > 0 &&
           this.props.cifrado;
  }
  
  public equals(other: RegistroLegacy): boolean {
    return JSON.stringify(this.props.datosOriginales) === JSON.stringify(other.props.datosOriginales) &&
           this.props.numeroLinea === other.props.numeroLinea;
  }
}
```

#### **RegistroTransformado**

```typescript
// domain/value-objects/registro-transformado.vo.ts
import { ValueObject } from '../base/value-object';
import { Result } from '../base/result';

export class RegistroTransformado extends ValueObject<RegistroTransformadoProps> {
  private constructor(props: RegistroTransformadoProps) {
    super(props);
  }
  
  public static crear(
    datos: JSONB,
    mapeoId: UUID,
    transformId?: UUID
  ): Result<RegistroTransformado, Error> {
    // INV-REG-002: Datos transformados presentes
    if (typeof datos !== 'object' || Object.keys(datos).length === 0) {
      return Result.fail(new DatosTransformadosInvalidosError());
    }
    
    return Result.ok(new RegistroTransformado({
      datosTransformados: datos,
      mapeoAplicado: mapeoId,
      transformacionCustom: transformId || null,
      fechaTransformacion: new Date(),
    }));
  }
  
  public validar(): boolean {
    return typeof this.props.datosTransformados === 'object' &&
           Object.keys(this.props.datosTransformados).length > 0;
  }
  
  public equals(other: RegistroTransformado): boolean {
    return JSON.stringify(this.props.datosTransformados) === JSON.stringify(other.props.datosTransformados) &&
           this.props.mapeoAplicado === other.props.mapeoAplicado;
  }
}
```

#### **DuplicadoDetectado**

```typescript
// domain/value-objects/duplicado-detectado.vo.ts
import { ValueObject } from '../base/value-object';
import { Result } from '../base/result';

export class DuplicadoDetectado extends ValueObject<DuplicadoProps> {
  private static readonly UMBRAL_EXACTO = 1.0;
  private static readonly UMBRAL_PROBABLE = 0.8;
  
  private constructor(props: DuplicadoProps) {
    super(props);
  }
  
  public static crear(
    equinoId: UUID,
    score: number,
    campos: JSONB
  ): Result<DuplicadoDetectado, Error> {
    // Validar score
    if (score < 0 || score > 1) {
      return Result.fail(new ScoreSimilitudInvalidoError(score));
    }
    
    return Result.ok(new DuplicadoDetectado({
      equinoExistenteId: equinoId,
      scoreSimilitud: score,
      camposCoincidentes: campos,
      fechaDeteccion: new Date(),
    }));
  }
  
  public esDuplicadoExacto(): boolean {
    return this.props.scoreSimilitud === DuplicadoDetectado.UMBRAL_EXACTO;
  }
  
  public esDuplicadoProbable(): boolean {
    return this.props.scoreSimilitud >= DuplicadoDetectado.UMBRAL_PROBABLE &&
           this.props.scoreSimilitud < DuplicadoDetectado.UMBRAL_EXACTO;
  }
  
  public equals(other: DuplicadoDetectado): boolean {
    return this.props.equinoExistenteId === other.props.equinoExistenteId &&
           this.props.scoreSimilitud === other.props.scoreSimilitud;
  }
}
```

#### **ResolucionDuplicado**

```typescript
// domain/value-objects/resolucion-duplicado.vo.ts
import { ValueObject } from '../base/value-object';
import { Result } from '../base/result';

export class ResolucionDuplicado extends ValueObject<ResolucionProps> {
  private constructor(props: ResolucionProps) {
    super(props);
  }
  
  public static crear(
    tipo: string,
    mantenerId: UUID,
    descartarId: UUID | null,
    justificacion: string
  ): Result<ResolucionDuplicado, Error> {
    // INV-REG-005: Resolución si duplicado resuelto
    if (justificacion.length < 50) {
      return Result.fail(new JustificacionCortaError(justificacion.length));
    }
    
    return Result.ok(new ResolucionDuplicado({
      tipoResolucion: tipo,
      equinoMantenerId: mantenerId,
      equinoDescartarId: descartarId,
      justificacion,
      fechaResolucion: new Date(),
    }));
  }
  
  public validar(): boolean {
    return this.props.justificacion.length >= 50 &&
           this.props.tipoResolucion.length > 0;
  }
  
  public equals(other: ResolucionDuplicado): boolean {
    return this.props.tipoResolucion === other.props.tipoResolucion &&
           this.props.equinoMantenerId === other.props.equinoMantenerId;
  }
}
```

#### **JobImportacion**

```typescript
// domain/value-objects/job-importacion.vo.ts
import { ValueObject } from '../base/value-object';
import { Result } from '../base/result';
import { EstadoJob } from './estado-job.enum';

export class JobImportacion extends ValueObject<JobProps> {
  private constructor(props: JobProps) {
    super(props);
  }
  
  public static crear(tipo: string): Result<JobImportacion, Error> {
    return Result.ok(new JobImportacion({
      jobId: uuidv4(),
      tipo,
      estado: EstadoJob.Pendiente,
      fechaCreacion: new Date(),
      fechaEjecucion: null,
      fechaFinalizacion: null,
      reintentos: 0,
      maxReintentos: 3,
    }));
  }
  
  public iniciar(): Result<void, Error> {
    if (this.props.estado !== EstadoJob.Pendiente) {
      return Result.fail(new EstadoJobInvalidoError(this.props.estado, EstadoJob.Pendiente));
    }
    
    this.props.estado = EstadoJob.Ejecutando;
    this.props.fechaEjecucion = new Date();
    
    return Result.ok(undefined);
  }
  
  public completar(): Result<void, Error> {
    if (this.props.estado !== EstadoJob.Ejecutando) {
      return Result.fail(new EstadoJobInvalidoError(this.props.estado, EstadoJob.Ejecutando));
    }
    
    this.props.estado = EstadoJob.Completado;
    this.props.fechaFinalizacion = new Date();
    
    return Result.ok(undefined);
  }
  
  public fallar(): Result<void, Error> {
    this.props.reintentos += 1;
    
    if (this.props.reintentos >= this.props.maxReintentos) {
      this.props.estado = EstadoJob.Fallido;
      this.props.fechaFinalizacion = new Date();
    } else {
      this.props.estado = EstadoJob.Pendiente;
    }
    
    return Result.ok(undefined);
  }
  
  public reintentar(): Result<void, Error> {
    if (this.props.reintentos >= this.props.maxReintentos) {
      return Result.fail(new MaxReintentosAlcanzadoError(this.props.reintentos, this.props.maxReintentos));
    }
    
    this.props.estado = EstadoJob.Pendiente;
    
    return Result.ok(undefined);
  }
  
  public equals(other: JobImportacion): boolean {
    return this.props.jobId === other.props.jobId &&
           this.props.estado === other.props.estado;
  }
}
```

#### **CheckpointImportacion**

```typescript
// domain/value-objects/checkpoint-importacion.vo.ts
import { ValueObject } from '../base/value-object';
import { Result } from '../base/result';

export class CheckpointImportacion extends ValueObject<CheckpointProps> {
  private constructor(props: CheckpointProps) {
    super(props);
  }
  
  public static crear(
    batchId: UUID,
    ultimoRegistro: number,
    estado: JSONB
  ): Result<CheckpointImportacion, Error> {
    // INV-UC07-010: Checkpoint válido
    if (ultimoRegistro < 0) {
      return Result.fail(new UltimoRegistroInvalidoError(ultimoRegistro));
    }
    
    if (typeof estado !== 'object') {
      return Result.fail(new EstadoCheckpointInvalidoError());
    }
    
    return Result.ok(new CheckpointImportacion({
      batchId,
      ultimoRegistroProcesado: ultimoRegistro,
      estado,
      fechaCreacion: new Date(),
    }));
  }
  
  public restaurar(): Result<void, Error> {
    // Restaurar estado desde checkpoint
    return Result.ok(undefined);
  }
  
  public equals(other: CheckpointImportacion): boolean {
    return this.props.batchId === other.props.batchId &&
           this.props.ultimoRegistroProcesado === other.props.ultimoRegistroProcesado;
  }
}
```

### 6.11. Domain Events

```typescript
// domain/events/importacion-iniciada.event.ts
import { DomainEvent } from '../base/domain-event';

export class ImportacionIniciada extends DomainEvent {
  constructor(
    public readonly importacionId: UUID,
    public readonly archivo: ArchivoImportacion,
    public readonly modo: ModoImportacion,
    public readonly timestamp: DateTime
  ) {
    super();
  }
  
  public toCloudEvent(): CloudEvent {
    return {
      specversion: '1.0',
      type: 'com.hayate.uma.importacion.iniciada',
      source: `/uma/importaciones`,
      id: uuidv4(),
      time: this.timestamp.toISOString(),
      datacontenttype: 'application/json',
      data: {
        importacionId: this.importacionId,
        archivo: {
          nombre: this.archivo.nombre,
          formato: this.archivo.formato,
          tamaño: this.archivo.tamaño,
          checksum: this.archivo.checksum,
        },
        modo: this.modo,
        timestamp: this.timestamp.toISOString(),
      },
    };
  }
}

// domain/events/importacion-completada.event.ts
export class ImportacionCompletada extends DomainEvent {
  constructor(
    public readonly importacionId: UUID,
    public readonly estadisticas: EstadisticasImportacion,
    public readonly timestamp: DateTime
  ) {
    super();
  }
  
  public toCloudEvent(): CloudEvent {
    return {
      specversion: '1.0',
      type: 'com.hayate.uma.importacion.completada',
      source: `/uma/importaciones`,
      id: uuidv4(),
      time: this.timestamp.toISOString(),
      datacontenttype: 'application/json',
      data: {
        importacionId: this.importacionId,
        estadisticas: this.estadisticas.generarReporte(),
        timestamp: this.timestamp.toISOString(),
      },
    };
  }
}

// domain/events/importacion-fallida.event.ts
export class ImportacionFallida extends DomainEvent {
  constructor(
    public readonly importacionId: UUID,
    public readonly error: string,
    public readonly timestamp: DateTime
  ) {
    super();
  }
  
  public toCloudEvent(): CloudEvent {
    return {
      specversion: '1.0',
      type: 'com.hayate.uma.importacion.fallida',
      source: `/uma/importaciones`,
      id: uuidv4(),
      time: this.timestamp.toISOString(),
      datacontenttype: 'application/json',
      data: {
        importacionId: this.importacionId,
        error: this.error,
        timestamp: this.timestamp.toISOString(),
      },
    };
  }
}

// domain/events/importacion-pausada.event.ts
export class ImportacionPausada extends DomainEvent {
  constructor(
    public readonly importacionId: UUID,
    public readonly razon: string,
    public readonly timestamp: DateTime
  ) {
    super();
  }
  
  public toCloudEvent(): CloudEvent {
    return {
      specversion: '1.0',
      type: 'com.hayate.uma.importacion.pausada',
      source: `/uma/importaciones`,
      id: uuidv4(),
      time: this.timestamp.toISOString(),
      datacontenttype: 'application/json',
      data: {
        importacionId: this.importacionId,
        razon: this.razon,
        timestamp: this.timestamp.toISOString(),
      },
    };
  }
}

// domain/events/importacion-reanudada.event.ts
export class ImportacionReanudada extends DomainEvent {
  constructor(
    public readonly importacionId: UUID,
    public readonly timestamp: DateTime
  ) {
    super();
  }
  
  public toCloudEvent(): CloudEvent {
    return {
      specversion: '1.0',
      type: 'com.hayate.uma.importacion.reanudada',
      source: `/uma/importaciones`,
      id: uuidv4(),
      time: this.timestamp.toISOString(),
      datacontenttype: 'application/json',
      data: {
        importacionId: this.importacionId,
        timestamp: this.timestamp.toISOString(),
      },
    };
  }
}

// domain/events/importacion-cancelada.event.ts
export class ImportacionCancelada extends DomainEvent {
  constructor(
    public readonly importacionId: UUID,
    public readonly razon: string,
    public readonly timestamp: DateTime
  ) {
    super();
  }
  
  public toCloudEvent(): CloudEvent {
    return {
      specversion: '1.0',
      type: 'com.hayate.uma.importacion.cancelada',
      source: `/uma/importaciones`,
      id: uuidv4(),
      time: this.timestamp.toISOString(),
      datacontenttype: 'application/json',
      data: {
        importacionId: this.importacionId,
        razon: this.razon,
        timestamp: this.timestamp.toISOString(),
      },
    };
  }
}

// domain/events/importacion-rollback.event.ts
export class ImportacionRollback extends DomainEvent {
  constructor(
    public readonly importacionId: UUID,
    public readonly razon: string,
    public readonly timestamp: DateTime
  ) {
    super();
  }
  
  public toCloudEvent(): CloudEvent {
    return {
      specversion: '1.0',
      type: 'com.hayate.uma.importacion.rollback',
      source: `/uma/importaciones`,
      id: uuidv4(),
      time: this.timestamp.toISOString(),
      datacontenttype: 'application/json',
      data: {
        importacionId: this.importacionId,
        razon: this.razon,
        timestamp: this.timestamp.toISOString(),
      },
    };
  }
}

// domain/events/duplicado-detectado.event.ts
export class DuplicadoDetectadoEvent extends DomainEvent {
  constructor(
    public readonly importacionId: UUID,
    public readonly registroId: UUID,
    public readonly duplicado: DuplicadoDetectado,
    public readonly timestamp: DateTime
  ) {
    super();
  }
  
  public toCloudEvent(): CloudEvent {
    return {
      specversion: '1.0',
      type: 'com.hayate.uma.importacion.duplicado.detectado',
      source: `/uma/importaciones`,
      id: uuidv4(),
      time: this.timestamp.toISOString(),
      datacontenttype: 'application/json',
      data: {
        importacionId: this.importacionId,
        registroId: this.registroId,
        duplicado: {
          equinoExistenteId: this.duplicado.equinoExistenteId,
          scoreSimilitud: this.duplicado.scoreSimilitud,
          camposCoincidentes: this.duplicado.camposCoincidentes,
        },
        timestamp: this.timestamp.toISOString(),
      },
    };
  }
}

// domain/events/identificador-asignado.event.ts
export class IdentificadorAsignado extends DomainEvent {
  constructor(
    public readonly importacionId: UUID,
    public readonly equinoImportadoId: UUID,
    public readonly identificadores: JSONB,
    public readonly timestamp: DateTime
  ) {
    super();
  }
  
  public toCloudEvent(): CloudEvent {
    return {
      specversion: '1.0',
      type: 'com.hayate.uma.importacion.identificador.asignado',
      source: `/uma/importaciones`,
      id: uuidv4(),
      time: this.timestamp.toISOString(),
      datacontenttype: 'application/json',
      data: {
        importacionId: this.importacionId,
        equinoImportadoId: this.equinoImportadoId,
        identificadores: this.identificadores,
        timestamp: this.timestamp.toISOString(),
      },
    };
  }
}

// domain/events/progreso-actualizado.event.ts
export class ProgresoActualizado extends DomainEvent {
  constructor(
    public readonly importacionId: UUID,
    public readonly progreso: ProgresoImportacion,
    public readonly timestamp: DateTime
  ) {
    super();
  }
  
  public toCloudEvent(): CloudEvent {
    return {
      specversion: '1.0',
      type: 'com.hayate.uma.importacion.progreso.actualizado',
      source: `/uma/importaciones`,
      id: uuidv4(),
      time: this.timestamp.toISOString(),
      datacontenttype: 'application/json',
      data: {
        importacionId: this.importacionId,
        progreso: {
          totalRegistros: this.progreso.totalRegistros,
          registrosProcesados: this.progreso.registrosProcesados,
          registrosExitosos: this.progreso.registrosExitosos,
          registrosFallidos: this.progreso.registrosFallidos,
          registrosDuplicados: this.progreso.registrosDuplicados,
          porcentaje: this.progreso.porcentaje,
        },
        timestamp: this.timestamp.toISOString(),
      },
    };
  }
}

// domain/events/lote-procesado.event.ts
export class LoteProcesado extends DomainEvent {
  constructor(
    public readonly importacionId: UUID,
    public readonly batchId: UUID,
    public readonly estadisticas: JSONB,
    public readonly timestamp: DateTime
  ) {
    super();
  }
  
  public toCloudEvent(): CloudEvent {
    return {
      specversion: '1.0',
      type: 'com.hayate.uma.importacion.lote.procesado',
      source: `/uma/importaciones`,
      id: uuidv4(),
      time: this.timestamp.toISOString(),
      datacontenttype: 'application/json',
      data: {
        importacionId: this.importacionId,
        batchId: this.batchId,
        estadisticas: this.estadisticas,
        timestamp: this.timestamp.toISOString(),
      },
    };
  }
}

// domain/events/error-detectado.event.ts
export class ErrorDetectado extends DomainEvent {
  constructor(
    public readonly importacionId: UUID,
    public readonly errorId: UUID,
    public readonly tipoError: TipoError,
    public readonly prioridad: PrioridadError,
    public readonly timestamp: DateTime
  ) {
    super();
  }
  
  public toCloudEvent(): CloudEvent {
    return {
      specversion: '1.0',
      type: 'com.hayate.uma.importacion.error.detectado',
      source: `/uma/importaciones`,
      id: uuidv4(),
      time: this.timestamp.toISOString(),
      datacontenttype: 'application/json',
      data: {
        importacionId: this.importacionId,
        errorId: this.errorId,
        tipoError: this.tipoError,
        prioridad: this.prioridad,
        timestamp: this.timestamp.toISOString(),
      },
    };
  }
}
```

### 6.12. Repository Ports

```typescript
// domain/ports/importacion-repository.port.ts
export interface ImportacionRepository {
  save(importacion: Importacion, tx?: Transaction): Promise<Result<void, Error>>;
  findById(id: UUID): Promise<Result<Importacion, Error>>;
  findByArchivoChecksum(checksum: string): Promise<Result<Importacion, Error>>;
  findActivas(): Promise<Result<Importacion[], Error>>;
  findCompletadas(): Promise<Result<Importacion[], Error>>;
  getVersion(id: UUID): Promise<Result<number, Error>>;
}

// domain/ports/mapeo-campos-repository.port.ts
export interface MapeoCamposRepository {
  save(mapeo: MapeoCampos, tx?: Transaction): Promise<Result<void, Error>>;
  findById(id: UUID): Promise<Result<MapeoCampos, Error>>;
  findByNombre(nombre: string): Promise<Result<MapeoCampos, Error>>;
  findByFormato(formato: FormatoArchivoEnum): Promise<Result<MapeoCampos[], Error>>;
}

// domain/ports/transformacion-custom-repository.port.ts
export interface TransformacionCustomRepository {
  save(transformacion: TransformacionCustom, tx?: Transaction): Promise<Result<void, Error>>;
  findById(id: UUID): Promise<Result<TransformacionCustom, Error>>;
  findByNombre(nombre: string): Promise<Result<TransformacionCustom, Error>>;
}
```

---

## 7. Application Layer (Capa de Aplicación)

### 7.1. ImportacionCoordinator (Orchestrator)

```typescript
// application/services/importacion-coordinator.service.ts
import { Result } from '../../domain/base/result';
import { Importacion } from '../../domain/entities/importacion.entity';
import { ImportacionBatch } from '../../domain/entities/importacion-batch.entity';
import { ImportacionRegistro } from '../../domain/entities/importacion-registro.entity';
import { ImportacionError } from '../../domain/entities/importacion-error.entity';
import { ImportacionReporte } from '../../domain/entities/importacion-reporte.entity';
import { MapeoCampos } from '../../domain/entities/mapeo-campos.entity';
import { TransformacionCustom } from '../../domain/entities/transformacion-custom.entity';
import { EquinoImportado } from '../../domain/entities/equino-importado.entity';
import { ArchivoImportacion } from '../../domain/value-objects/archivo-importacion.vo';
import { ConfiguracionImportacion } from '../../domain/value-objects/configuracion-importacion.vo';
import { ProgresoImportacion } from '../../domain/value-objects/progreso-importacion.vo';
import { EstadisticasImportacion } from '../../domain/value-objects/estadisticas-importacion.vo';
import { DatosParseados } from '../dtos/datos-parseados.dto';
import { DatosTransformados } from '../dtos/datos-transformados.dto';
import { IniciarImportacionCommand } from '../dtos/iniciar-importacion.command';
import { DryRunCommand } from '../dtos/dry-run.command';
import { ConfigurarMapeoCommand } from '../dtos/configurar-mapeo.command';
import { ImportacionResponse } from '../dtos/importacion-response.dto';
import { ProgresoResponse } from '../dtos/progreso-response.dto';
import { ReporteResponse } from '../dtos/reporte-response.dto';

export class ImportacionCoordinator {
  constructor(
    private readonly importacionRepo: ImportacionRepository,
    private readonly mapeoRepo: MapeoCamposRepository,
    private readonly transformRepo: TransformacionCustomRepository,
    private readonly authVal: AuthenticationValidator,
    private readonly authzVal: AuthorizationValidator,
    private readonly fileVal: FileValidator,
    private readonly mapConfig: MappingConfigurator,
    private readonly dataVal: DataValidator,
    private readonly dupDet: DuplicateDetector,
    private readonly idAssign: IDAssigner,
    private readonly batchProc: BatchProcessor,
    private readonly progTrack: ProgressTracker,
    private readonly rollbackMgr: RollbackManager,
    private readonly repGen: ReportGenerator,
    private readonly fallbackMgr: FallbackManager,
    private readonly auditMgr: AuditTrailManager,
    private readonly persistMgr: PersistenceManager,
    private readonly eventPub: EventPublisher,
    private readonly sealMgr: SealingManager,
    private readonly checkMgr: CheckpointManager,
    private readonly scriptVal: ScriptValidator,
    private readonly resAssist: ResolutionAssistant,
    private readonly errorMgr: ErrorManager,
    private readonly statsCalc: StatisticsCalculator,
    private readonly legacyParser: LegacyDataParser,
    private readonly jobSvc: JobSchedulerService,
    private readonly uma03Int: UMA03Integration,
    private readonly uma04Int: UMA04Integration,
    private readonly uma05Int: UMA05Integration,
    private readonly uow: UnitOfWork
  ) {}
  
  public async iniciarImportacion(
    command: IniciarImportacionCommand,
    actor: ActorContext
  ): Promise<Result<ImportacionResponse, Error>> {
    return this.uow.execute(async (tx) => {
      // 1. Validar autenticación
      const authResult = await this.authVal.validateToken(actor.token);
      if (authResult.isFailure) return Result.fail(authResult.error);
      
      // 2. Validar autorización
      const authzResult = await this.authzVal.checkPermission(
        authResult.value,
        'uma:importacion:execute'
      );
      if (authzResult.isFailure) return Result.fail(authzResult.error);
      
      // 3. Validar archivo
      const archivoResult = await this.fileVal.validateFile(command.archivo);
      if (archivoResult.isFailure) return Result.fail(archivoResult.error);
      const archivo = archivoResult.value;
      
      // 4. Cargar mapeo
      const mapeoResult = await this.mapeoRepo.findById(command.mapeoId);
      if (mapeoResult.isFailure) return Result.fail(mapeoResult.error);
      const mapeo = mapeoResult.value;
      
      // 5. Validar mapeo
      const mapeoValidResult = mapeo.validar();
      if (mapeoValidResult.isFailure) return Result.fail(mapeoValidResult.error);
      
      // 6. Cargar transformación custom (si aplica)
      let transformacion: TransformacionCustom | null = null;
      if (command.transformacionId) {
        const transformResult = await this.transformRepo.findById(command.transformacionId);
        if (transformResult.isFailure) return Result.fail(transformResult.error);
        transformacion = transformResult.value;
        
        // Validar script en sandbox
        const scriptValidResult = await this.scriptVal.validateScript(
          transformacion.script,
          transformacion.lenguaje
        );
        if (scriptValidResult.isFailure) return Result.fail(scriptValidResult.error);
      }
      
      // 7. Parsear archivo
      const parseResult = await this.legacyParser.parseFile(archivo);
      if (parseResult.isFailure) return Result.fail(parseResult.error);
      const datosParseados = parseResult.value;
      
      // 8. Transformar datos
      const transformResult = await this.dataTransformer.transformData(
        datosParseados,
        mapeo,
        transformacion || undefined
      );
      if (transformResult.isFailure) return Result.fail(transformResult.error);
      const datosTransformados = transformResult.value;
      
      // 9. Validar datos
      const validarResult = await this.dataVal.validateData(datosTransformados);
      if (validarResult.isFailure) return Result.fail(validarResult.error);
      const resultadoValidacion = validarResult.value;
      
      if (!resultadoValidacion.esValido()) {
        return Result.fail(new DatosInvalidosError(resultadoValidacion.errores));
      }
      
      // 10. Detectar duplicados
      const duplicadosResult = await this.dupDet.detectDuplicates(datosTransformados);
      if (duplicadosResult.isFailure) return Result.fail(duplicadosResult.error);
      const duplicados = duplicadosResult.value;
      
      // 11. Pausar si > 50% duplicados
      const pausaResult = await this.dupDet.pauseIfHighDuplicateRate(
        duplicados,
        datosTransformados.length
      );
      if (pausaResult.isFailure) return Result.fail(pausaResult.error);
      if (pausaResult.value) {
        // Crear importación en estado pausado
        const importacionResult = Importacion.crear(
          archivo,
          mapeo,
          transformacion,
          command.configuracion
        );
        if (importacionResult.isFailure) return Result.fail(importacionResult.error);
        
        const importacion = importacionResult.value;
        importacion.pausarImportacion('Alta tasa de duplicados detectada');
        
        await this.persistMgr.persistData(importacion, tx);
        
        return Result.fail(new AltaTasaDuplicadosError(duplicados.length, datosTransformados.length));
      }
      
      // 12. Resolver duplicados (si hay)
      if (duplicados.length > 0) {
        const sugerenciasResult = await this.resAssist.suggestResolutions(duplicados);
        if (sugerenciasResult.isFailure) return Result.fail(sugerenciasResult.error);
        
        // Esperar resolución manual del DMS
        // (Este paso se realiza en un endpoint separado)
      }
      
      // 13. Asignar IDs
      const idsResult = await this.idAssign.assignIDsBulk(datosTransformados);
      if (idsResult.isFailure) return Result.fail(idsResult.error);
      const equinosImportados = idsResult.value;
      
      // 14. Crear importación
      const importacionResult = Importacion.crear(
        archivo,
        mapeo,
        transformacion,
        command.configuracion
      );
      if (importacionResult.isFailure) return Result.fail(importacionResult.error);
      const importacion = importacionResult.value;
      
      // 15. Iniciar importación
      const iniciarResult = importacion.iniciarImportacion();
      if (iniciarResult.isFailure) return Result.fail(iniciarResult.error);
      
      // 16. Persistir importación
      await this.persistMgr.persistData(importacion, tx);
      
      // 17. Procesar lotes (async)
      const jobResult = await this.jobSvc.scheduleRetryJob(
        'procesar-importacion',
        { importacionId: importacion.id, datos: datosTransformados },
        0 // Ejecutar inmediatamente
      );
      if (jobResult.isFailure) return Result.fail(jobResult.error);
      
      // 18. Emitir eventos
      const eventos = importacion.getEvents();
      await this.eventPub.publishEvents(eventos);
      
      // 19. Sellar eventos con PQC + LTV
      await this.sealMgr.sealEvents(eventos);
      
      // 20. Loggear en audit trail
      await this.auditMgr.logAuditEntry(
        actor.did,
        'ImportacionIniciada',
        importacion.id
      );
      
      // 21. Construir respuesta
      const response: ImportacionResponse = {
        id: importacion.id,
        archivo: {
          nombre: archivo.nombre,
          formato: archivo.formato,
          tamaño: archivo.tamaño,
          checksum: archivo.checksum,
        },
        mapeo: {
          id: mapeo.id,
          nombre: mapeo.nombre,
        },
        estado: importacion.estado,
        progreso: {
          totalRegistros: importacion.progreso.totalRegistros,
          registrosProcesados: importacion.progreso.registrosProcesados,
          porcentaje: importacion.progreso.porcentaje,
        },
        estadisticas: importacion.estadisticas.generarReporte(),
        jobId: jobResult.value,
      };
      
      return Result.ok(response);
    });
  }
  
  public async pausarImportacion(
    importacionId: UUID,
    actor: ActorContext
  ): Promise<Result<void, Error>> {
    return this.uow.execute(async (tx) => {
      // 1. Validar autenticación y permisos
      const authResult = await this.authVal.validateToken(actor.token);
      if (authResult.isFailure) return Result.fail(authResult.error);
      
      const authzResult = await this.authzVal.checkPermission(
        authResult.value,
        'uma:importacion:pause'
      );
      if (authzResult.isFailure) return Result.fail(authzResult.error);
      
      // 2. Cargar importación
      const importacionResult = await this.importacionRepo.findById(importacionId);
      if (importacionResult.isFailure) return Result.fail(importacionResult.error);
      const importacion = importacionResult.value;
      
      // 3. Pausar importación
      const pausarResult = importacion.pausarImportacion('Solicitud manual');
      if (pausarResult.isFailure) return Result.fail(pausarResult.error);
      
      // 4. Persistir cambios
      await this.persistMgr.persistData(importacion, tx);
      
      // 5. Emitir eventos
      const eventos = importacion.getEvents();
      await this.eventPub.publishEvents(eventos);
      
      // 6. Sellar eventos
      await this.sealMgr.sealEvents(eventos);
      
      // 7. Loggear en audit trail
      await this.auditMgr.logAuditEntry(
        actor.did,
        'ImportacionPausada',
        importacionId
      );
      
      return Result.ok(undefined);
    });
  }
  
  public async reanudarImportacion(
    importacionId: UUID,
    actor: ActorContext
  ): Promise<Result<void, Error>> {
    return this.uow.execute(async (tx) => {
      // Similar a pausarImportacion pero con reanudarImportacion()
      // ...
    });
  }
  
  public async cancelarImportacion(
    importacionId: UUID,
    actor: ActorContext
  ): Promise<Result<void, Error>> {
    return this.uow.execute(async (tx) => {
      // Similar a pausarImportacion pero con cancelarImportacion()
      // ...
    });
  }
  
  public async ejecutarRollback(
    importacionId: UUID,
    actor: ActorContext
  ): Promise<Result<void, Error>> {
    return this.uow.execute(async (tx) => {
      // 1. Validar autenticación y permisos
      const authResult = await this.authVal.validateToken(actor.token);
      if (authResult.isFailure) return Result.fail(authResult.error);
      
      const authzResult = await this.authzVal.checkPermission(
        authResult.value,
        'uma:importacion:rollback'
      );
      if (authzResult.isFailure) return Result.fail(authzResult.error);
      
      // 2. Cargar importación
      const importacionResult = await this.importacionRepo.findById(importacionId);
      if (importacionResult.isFailure) return Result.fail(importacionResult.error);
      const importacion = importacionResult.value;
      
      // 3. Ejecutar rollback
      const rollbackResult = await this.rollbackMgr.executeRollback(importacionId);
      if (rollbackResult.isFailure) return Result.fail(rollbackResult.error);
      
      // 4. Marcar importación como fallida
      importacion.fallarImportacion('Rollback ejecutado');
      
      // 5. Persistir cambios
      await this.persistMgr.persistData(importacion, tx);
      
      // 6. Emitir eventos
      const eventos = importacion.getEvents();
      await this.eventPub.publishEvents(eventos);
      
      // 7. Sellar eventos
      await this.sealMgr.sealEvents(eventos);
      
      // 8. Loggear en audit trail
      await this.auditMgr.logAuditEntry(
        actor.did,
        'ImportacionRollback',
        importacionId
      );
      
      return Result.ok(undefined);
    });
  }
  
  public async consultarProgreso(
    importacionId: UUID,
    actor: ActorContext
  ): Promise<Result<ProgresoResponse, Error>> {
    // 1. Validar autenticación y permisos
    const authResult = await this.authVal.validateToken(actor.token);
    if (authResult.isFailure) return Result.fail(authResult.error);
    
    const authzResult = await this.authzVal.checkPermission(
      authResult.value,
      'uma:importacion:read'
    );
    if (authzResult.isFailure) return Result.fail(authzResult.error);
    
    // 2. Cargar importación
    const importacionResult = await this.importacionRepo.findById(importacionId);
    if (importacionResult.isFailure) return Result.fail(importacionResult.error);
    const importacion = importacionResult.value;
    
    // 3. Obtener progreso
    const progresoResult = await this.progTrack.getProgress(importacionId);
    if (progresoResult.isFailure) return Result.fail(progresoResult.error);
    const progreso = progresoResult.value;
    
    // 4. Construir respuesta
    const response: ProgresoResponse = {
      importacionId: importacion.id,
      progreso: {
        totalRegistros: progreso.totalRegistros,
        registrosProcesados: progreso.registrosProcesados,
        porcentaje: progreso.porcentaje,
      },
      batchesProcesados: importacion.batches.filter(b => b.estado === EstadoBatch.Completado).length,
      batchesTotales: importacion.batches.length,
      porcentaje: progreso.porcentaje,
    };
    
    return Result.ok(response);
  }
  
  public async consultarLogs(
    importacionId: UUID,
    filtros: LogFiltros,
    actor: ActorContext
  ): Promise<Result<LogResponse, Error>> {
    // Similar a consultarProgreso pero con logs
    // ...
  }
  
  public async consultarReporte(
    importacionId: UUID,
    actor: ActorContext
  ): Promise<Result<ReporteResponse, Error>> {
    // Similar a consultarProgreso pero con reporte
    // ...
  }
  
  public async exportarReporte(
    importacionId: UUID,
    formato: 'JSON' | 'PDF',
    actor: ActorContext
  ): Promise<Result<ExportedReport, Error>> {
    // Similar a consultarReporte pero con exportación
    // ...
  }
  
  public async consultarAuditTrail(
    importacionId: UUID,
    actor: ActorContext
  ): Promise<Result<AuditEntry[], Error>> {
    // Similar a consultarProgreso pero con audit trail
    // ...
  }
  
  public async configurarMapeo(
    command: ConfigurarMapeoCommand,
    actor: ActorContext
  ): Promise<Result<MapeoResponse, Error>> {
    return this.uow.execute(async (tx) => {
      // 1. Validar autenticación y permisos
      const authResult = await this.authVal.validateToken(actor.token);
      if (authResult.isFailure) return Result.fail(authResult.error);
      
      const authzResult = await this.authzVal.checkPermission(
        authResult.value,
        'uma:importacion:configure'
      );
      if (authzResult.isFailure) return Result.fail(authzResult.error);
      
      // 2. Configurar mapeo
      const mapeoResult = await this.mapConfig.configureMapping(command);
      if (mapeoResult.isFailure) return Result.fail(mapeoResult.error);
      const mapeo = mapeoResult.value;
      
      // 3. Persistir mapeo
      await this.persistMgr.persistMapeo(mapeo, tx);
      
      // 4. Loggear en audit trail
      await this.auditMgr.logAuditEntry(
        actor.did,
        'MapeoConfigurado',
        mapeo.id
      );
      
      // 5. Construir respuesta
      const response: MapeoResponse = {
        id: mapeo.id,
        nombre: mapeo.nombre,
        formato: mapeo.formatoOrigen,
      };
      
      return Result.ok(response);
    });
  }
  
  public async subirArchivo(
    archivo: File,
    actor: ActorContext
  ): Promise<Result<ArchivoResponse, Error>> {
    return this.uow.execute(async (tx) => {
      // 1. Validar autenticación y permisos
      const authResult = await this.authVal.validateToken(actor.token);
      if (authResult.isFailure) return Result.fail(authResult.error);
      
      const authzResult = await this.authzVal.checkPermission(
        authResult.value,
        'uma:importacion:upload'
      );
      if (authzResult.isFailure) return Result.fail(authzResult.error);
      
      // 2. Validar archivo
      const archivoResult = await this.fileVal.validateFile(archivo);
      if (archivoResult.isFailure) return Result.fail(archivoResult.error);
      const archivoValidado = archivoResult.value;
      
      // 3. Loggear en audit trail
      await this.auditMgr.logAuditEntry(
        actor.did,
        'ArchivoSubido',
        archivoValidado.checksum
      );
      
      // 4. Construir respuesta
      const response: ArchivoResponse = {
        nombre: archivoValidado.nombre,
        formato: archivoValidado.formato,
        tamaño: archivoValidado.tamaño,
        checksum: archivoValidado.checksum,
      };
      
      return Result.ok(response);
    });
  }
  
  public async ejecutarDryRun(
    command: DryRunCommand,
    actor: ActorContext
  ): Promise<Result<DryRunResponse, Error>> {
    return this.uow.execute(async (tx) => {
      // 1. Validar autenticación y permisos
      const authResult = await this.authVal.validateToken(actor.token);
      if (authResult.isFailure) return Result.fail(authResult.error);
      
      const authzResult = await this.authzVal.checkPermission(
        authResult.value,
        'uma:importacion:dryrun'
      );
      if (authzResult.isFailure) return Result.fail(authzResult.error);
      
      // 2. Validar archivo
      const archivoResult = await this.fileVal.validateFile(command.archivo);
      if (archivoResult.isFailure) return Result.fail(archivoResult.error);
      const archivo = archivoResult.value;
      
      // 3. Cargar mapeo
      const mapeoResult = await this.mapeoRepo.findById(command.mapeoId);
      if (mapeoResult.isFailure) return Result.fail(mapeoResult.error);
      const mapeo = mapeoResult.value;
      
      // 4. Parsear archivo
      const parseResult = await this.legacyParser.parseFile(archivo);
      if (parseResult.isFailure) return Result.fail(parseResult.error);
      const datosParseados = parseResult.value;
      
      // 5. Transformar datos
      const transformResult = await this.dataTransformer.transformData(
        datosParseados,
        mapeo,
        undefined // Sin transformación custom en dry-run
      );
      if (transformResult.isFailure) return Result.fail(transformResult.error);
      const datosTransformados = transformResult.value;
      
      // 6. Validar datos
      const validarResult = await this.dataVal.validateData(datosTransformados);
      if (validarResult.isFailure) return Result.fail(validarResult.error);
      const resultadoValidacion = validarResult.value;
      
      // 7. Detectar duplicados
      const duplicadosResult = await this.dupDet.detectDuplicates(datosTransformados);
      if (duplicadosResult.isFailure) return Result.fail(duplicadosResult.error);
      const duplicados = duplicadosResult.value;
      
      // 8. Generar reporte de simulación
      const reporteResult = await this.repGen.generateSimulationReport(datosTransformados);
      if (reporteResult.isFailure) return Result.fail(reporteResult.error);
      const reporte = reporteResult.value;
      
      // 9. Construir respuesta
      const response: DryRunResponse = {
        reporte: {
          tipo: reporte.tipo,
          contenido: reporte.contenido,
        },
        estadisticas: {
          total: datosTransformados.length,
          exitosos: datosTransformados.filter(d => resultadoValidacion.esValido()).length,
          fallidos: datosTransformados.filter(d => !resultadoValidacion.esValido()).length,
          duplicados: duplicados.length,
        },
        errores: resultadoValidacion.errores,
        advertencias: resultadoValidacion.advertencias,
      };
      
      return Result.ok(response);
    });
  }
}
```

### 7.2. FileValidator

```typescript
// application/services/file-validator.service.ts
import { Result } from '../../domain/base/result';
import { ArchivoImportacion } from '../../domain/value-objects/archivo-importacion.vo';
import { FormatoArchivoEnum } from '../../domain/value-objects/formato-archivo.enum';

export class FileValidator {
  private readonly MAX_SIZE = 10 * 1024 * 1024 * 1024; // 10GB
  private readonly SUPPORTED_FORMATS = ['csv', 'xlsx', 'xls', 'json', 'xml'];
  
  constructor(
    private readonly fileParser: FileParser,
    private readonly auditLogger: AuditLogger
  ) {}
  
  public async validateFile(archivo: File): Promise<Result<ArchivoImportacion, Error>> {
    // 1. Validar formato
    const formatoResult = this.validateFormato(archivo);
    if (formatoResult.isFailure) return Result.fail(formatoResult.error);
    
    // 2. Validar tamaño
    const tamañoResult = this.validateTamaño(archivo);
    if (tamañoResult.isFailure) return Result.fail(tamañoResult.error);
    
    // 3. Calcular checksum
    const checksumResult = await this.calcularChecksum(archivo);
    if (checksumResult.isFailure) return Result.fail(checksumResult.error);
    
    // 4. Crear ArchivoImportacion
    const archivoResult = ArchivoImportacion.crear(
      archivo.name,
      formatoResult.value,
      archivo.size,
      checksumResult.value
    );
    if (archivoResult.isFailure) return Result.fail(archivoResult.error);
    
    // 5. Loggear en audit trail
    await this.auditLogger.log({
      type: 'ArchivoValidado',
      archivo: archivo.name,
      checksum: checksumResult.value,
      timestamp: new Date(),
    });
    
    return Result.ok(archivoResult.value);
  }
  
  public validateFormato(archivo: File): Result<FormatoArchivoEnum, Error> {
    const extension = archivo.name.split('.').pop()?.toLowerCase();
    
    if (!extension || !this.SUPPORTED_FORMATS.includes(extension)) {
      return Result.fail(new FormatoNoSoportadoError(extension));
    }
    
    switch (extension) {
      case 'csv':
        return Result.ok(FormatoArchivoEnum.CSV);
      case 'xlsx':
      case 'xls':
        return Result.ok(FormatoArchivoEnum.Excel);
      case 'json':
        return Result.ok(FormatoArchivoEnum.JSON);
      case 'xml':
        return Result.ok(FormatoArchivoEnum.XML);
      default:
        return Result.ok(FormatoArchivoEnum.Legacy);
    }
  }
  
  public validateTamaño(archivo: File): Result<boolean, Error> {
    if (archivo.size > this.MAX_SIZE) {
      return Result.fail(new TamañoExcedidoError(archivo.size, this.MAX_SIZE));
    }
    
    return Result.ok(true);
  }
  
  public async calcularChecksum(archivo: File): Promise<Result<string, Error>> {
    try {
      const buffer = await archivo.arrayBuffer();
      const hashBuffer = await crypto.subtle.digest('SHA-256', buffer);
      const hashArray = Array.from(new Uint8Array(hashBuffer));
      const hashHex = hashArray.map(b => b.toString(16).padStart(2, '0')).join('');
      
      return Result.ok(hashHex);
    } catch (error) {
      return Result.fail(new ChecksumCalculationError(error));
    }
  }
}
```

### 7.3. MappingConfigurator

```typescript
// application/services/mapping-configurator.service.ts
import { Result } from '../../domain/base/result';
import { MapeoCampos } from '../../domain/entities/mapeo-campos.entity';
import { MapeoCamposRepository } from '../../domain/ports/mapeo-campos-repository.port';
import { ConfigurarMapeoCommand } from '../dtos/configurar-mapeo.command';

export class MappingConfigurator {
  constructor(
    private readonly mapeoRepo: MapeoCamposRepository,
    private readonly auditLogger: AuditLogger
  ) {}
  
  public async configureMapping(
    command: ConfigurarMapeoCommand
  ): Promise<Result<MapeoCampos, Error>> {
    // 1. Crear mapeo
    const mapeoResult = MapeoCampos.crear(
      command.nombre,
      command.formatoOrigen,
      command.mapeos
    );
    if (mapeoResult.isFailure) return Result.fail(mapeoResult.error);
    const mapeo = mapeoResult.value;
    
    // 2. Actualizar descripción y validaciones
    mapeo.descripcion = command.descripcion;
    mapeo.validaciones = command.validaciones;
    
    // 3. Validar mapeo
    const validarResult = mapeo.validar();
    if (validarResult.isFailure) return Result.fail(validarResult.error);
    
    // 4. Guardar mapeo
    await this.mapeoRepo.save(mapeo);
    
    // 5. Loggear en audit trail
    await this.auditLogger.log({
      type: 'MapeoConfigurado',
      mapeoId: mapeo.id,
      nombre: mapeo.nombre,
      timestamp: new Date(),
    });
    
    return Result.ok(mapeo);
  }
  
  public async validateMapping(mapeo: MapeoCampos): Promise<Result<void, Error>> {
    return mapeo.validar();
  }
  
  public async getTemplates(): Promise<Result<MapeoCampos[], Error>> {
    // Retornar templates predefinidos para formatos comunes
    const templates = [
      MapeoCampos.crear('Template CSV Estándar', FormatoArchivoEnum.CSV, {
        nombre: 'name',
        fecha_nacimiento: 'birth_date',
        sexo: 'gender',
        raza: 'breed',
      }).value,
      MapeoCampos.crear('Template Excel Estándar', FormatoArchivoEnum.Excel, {
        nombre: 'name',
        fecha_nacimiento: 'birth_date',
        sexo: 'gender',
        raza: 'breed',
      }).value,
      MapeoCampos.crear('Template JSON Estándar', FormatoArchivoEnum.JSON, {
        nombre: 'name',
        fecha_nacimiento: 'birth_date',
        sexo: 'gender',
        raza: 'breed',
      }).value,
    ];
    
    return Result.ok(templates);
  }
}
```

### 7.4. DataTransformer

```typescript
// application/services/data-transformer.service.ts
import { Result } from '../../domain/base/result';
import { DatosParseados } from '../dtos/datos-parseados.dto';
import { DatosTransformados } from '../dtos/datos-transformados.dto';
import { MapeoCampos } from '../../domain/entities/mapeo-campos.entity';
import { TransformacionCustom } from '../../domain/entities/transformacion-custom.entity';
import { ScriptValidator } from './script-validator.service';

export class DataTransformer {
  constructor(
    private readonly scriptVal: ScriptValidator,
    private readonly auditLogger: AuditLogger
  ) {}
  
  public async transformData(
    datos: DatosParseados,
    mapeo: MapeoCampos,
    transformacion?: TransformacionCustom
  ): Promise<Result<DatosTransformados, Error>> {
    // 1. Aplicar transformación base
    const baseResult = this.applyBaseTransformation(datos, mapeo);
    if (baseResult.isFailure) return Result.fail(baseResult.error);
    let datosTransformados = baseResult.value;
    
    // 2. Aplicar transformación custom (si existe)
    if (transformacion) {
      const customResult = await this.applyCustomTransformation(datosTransformados, transformacion);
      if (customResult.isFailure) return Result.fail(customResult.error);
      datosTransformados = customResult.value;
    }
    
    // 3. Loggear en audit trail
    await this.auditLogger.log({
      type: 'DatosTransformados',
      totalRegistros: datosTransformados.length,
      transformacionCustom: transformacion?.id || null,
      timestamp: new Date(),
    });
    
    return Result.ok(datosTransformados);
  }
  
  public applyBaseTransformation(
    datos: DatosParseados,
    mapeo: MapeoCampos
  ): Result<DatosTransformados, Error> {
    const transformados: DatosTransformados = [];
    
    for (const registro of datos) {
      const transformado: any = {};
      
      // Aplicar mapeo de campos
      for (const [campoDestino, campoOrigen] of Object.entries(mapeo.mapeos)) {
        if (registro[campoOrigen] !== undefined) {
          transformado[campoDestino] = registro[campoOrigen];
        }
      }
      
      // Aplicar transformaciones estándar
      if (transformado.fecha_nacimiento) {
        transformado.fecha_nacimiento = this.transformarFecha(transformado.fecha_nacimiento);
      }
      
      if (transformado.sexo) {
        transformado.sexo = this.transformarSexo(transformado.sexo);
      }
      
      if (transformado.raza) {
        transformado.raza = this.transformarRaza(transformado.raza);
      }
      
      transformados.push(transformado);
    }
    
    return Result.ok(transformados);
  }
  
  public async applyCustomTransformation(
    datos: DatosTransformados,
    transformacion: TransformacionCustom
  ): Promise<Result<DatosTransformados, Error>> {
    // 1. Validar script en sandbox
    const validarResult = await this.scriptVal.validateScript(
      transformacion.script,
      transformacion.lenguaje
    );
    if (validarResult.isFailure) return Result.fail(validarResult.error);
    
    // 2. Ejecutar script para cada registro
    const transformados: DatosTransformados = [];
    
    for (const registro of datos) {
      const ejecucionResult = await this.scriptVal.executeScript(
        transformacion.script,
        transformacion.lenguaje,
        registro
      );
      if (ejecucionResult.isFailure) return Result.fail(ejecucionResult.error);
      
      transformados.push(ejecucionResult.value);
    }
    
    return Result.ok(transformados);
  }
  
  private transformarFecha(fecha: string): Date {
    // Transformar formatos de fecha comunes a Date
    const formatos = [
      'YYYY-MM-DD',
      'DD/MM/YYYY',
      'MM/DD/YYYY',
      'YYYY/MM/DD',
    ];
    
    for (const formato of formatos) {
      const date = this.parseDate(fecha, formato);
      if (date) return date;
    }
    
    throw new FormatoFechaInvalidoError(fecha);
  }
  
  private transformarSexo(sexo: string): string {
    const mapa: Record<string, string> = {
      'M': 'Macho',
      'm': 'Macho',
      'macho': 'Macho',
      'male': 'Macho',
      'H': 'Hembra',
      'h': 'Hembra',
      'hembra': 'Hembra',
      'female': 'Hembra',
      'C': 'Capon',
      'c': 'Capon',
      'capon': 'Capon',
    };
    
    const normalizado = mapa[sexo.toLowerCase()];
    if (!normalizado) throw new SexoInvalidoError(sexo);
    
    return normalizado;
  }
  
  private transformarRaza(raza: string): string {
    // Normalizar nombres de razas
    const mapa: Record<string, string> = {
      'criollo': 'Criollo',
      'criolla': 'Criollo',
      'cuarto de milla': 'CuartoDeMilla',
      'quarter horse': 'CuartoDeMilla',
      'pura sangre': 'PuraSangre',
      'thoroughbred': 'PuraSangre',
      'árabe': 'Araba',
      'arabian': 'Araba',
      'appaloosa': 'Appaloosa',
      'paint': 'Paint',
      'paint horse': 'Paint',
    };
    
    const normalizado = mapa[raza.toLowerCase()];
    return normalizado || raza;
  }
  
  private parseDate(fecha: string, formato: string): Date | null {
    // Implementación simplificada de parsing de fechas
    try {
      return new Date(fecha);
    } catch {
      return null;
    }
  }
}
```

### 7.5. DataValidator

```typescript
// application/services/data-validator.service.ts
import { Result } from '../../domain/base/result';
import { DatosTransformados } from '../dtos/datos-transformados.dto';
import { ResultadoValidacion } from '../../domain/value-objects/resultado-validacion.vo';

export class DataValidator {
  constructor(
    private readonly auditLogger: AuditLogger
  ) {}
  
  public async validateData(
    datos: DatosTransformados
  ): Promise<Result<ResultadoValidacion, Error>> {
    const errores: any[] = [];
    const advertencias: any[] = [];
    
    // 1. Validar estructura
    const estructuraResult = this.validateEstructura(datos);
    if (estructuraResult.isFailure) {
      errores.push(...estructuraResult.error);
    }
    
    // 2. Validar tipos
    const tiposResult = this.validateTipos(datos);
    if (tiposResult.isFailure) {
      errores.push(...tiposResult.error);
    }
    
    // 3. Validar rangos
    const rangosResult = this.validateRangos(datos);
    if (rangosResult.isFailure) {
      errores.push(...rangosResult.error);
    }
    
    // 4. Validar unicidad
    const unicidadResult = this.validateUnicidad(datos);
    if (unicidadResult.isFailure) {
      errores.push(...unicidadResult.error);
    }
    
    // 5. Crear resultado de validación
    const valido = errores.length === 0;
    const resultado = ResultadoValidacion.crear(
      valido,
      errores,
      advertencias
    );
    
    if (resultado.isFailure) return Result.fail(resultado.error);
    
    // 6. Loggear en audit trail
    await this.auditLogger.log({
      type: 'DatosValidados',
      totalRegistros: datos.length,
      errores: errores.length,
      advertencias: advertencias.length,
      timestamp: new Date(),
    });
    
    return Result.ok(resultado.value);
  }
  
  public validateEstructura(datos: DatosTransformados): Result<void, any[]> {
    const errores: any[] = [];
    
    for (let i = 0; i < datos.length; i++) {
      const registro = datos[i];
      
      // Validar campos obligatorios
      const camposObligatorios = ['nombre', 'fecha_nacimiento', 'sexo', 'raza'];
      for (const campo of camposObligatorios) {
        if (!registro[campo]) {
          errores.push({
            registro: i,
            campo,
            error: 'Campo obligatorio faltante',
          });
        }
      }
    }
    
    if (errores.length > 0) {
      return Result.fail(errores);
    }
    
    return Result.ok(undefined);
  }
  
  public validateTipos(datos: DatosTransformados): Result<void, any[]> {
    const errores: any[] = [];
    
    for (let i = 0; i < datos.length; i++) {
      const registro = datos[i];
      
      // Validar tipos
      if (registro.nombre && typeof registro.nombre !== 'string') {
        errores.push({
          registro: i,
          campo: 'nombre',
          error: 'Tipo inválido: se esperaba string',
        });
      }
      
      if (registro.fecha_nacimiento && !(registro.fecha_nacimiento instanceof Date)) {
        errores.push({
          registro: i,
          campo: 'fecha_nacimiento',
          error: 'Tipo inválido: se esperaba Date',
        });
      }
      
      if (registro.sexo && !['Macho', 'Hembra', 'Capon'].includes(registro.sexo)) {
        errores.push({
          registro: i,
          campo: 'sexo',
          error: 'Tipo inválido: se esperaba Macho/Hembra/Capon',
        });
      }
    }
    
    if (errores.length > 0) {
      return Result.fail(errores);
    }
    
    return Result.ok(undefined);
  }
  
  public validateRangos(datos: DatosTransformados): Result<void, any[]> {
    const errores: any[] = [];
    
    for (let i = 0; i < datos.length; i++) {
      const registro = datos[i];
      
      // Validar rangos
      if (registro.fecha_nacimiento) {
        const fecha = new Date(registro.fecha_nacimiento);
        const hoy = new Date();
        const minFecha = new Date('1950-01-01');
        
        if (fecha > hoy) {
          errores.push({
            registro: i,
            campo: 'fecha_nacimiento',
            error: 'Fecha no puede ser futura',
          });
        }
        
        if (fecha < minFecha) {
          errores.push({
            registro: i,
            campo: 'fecha_nacimiento',
            error: 'Fecha no puede ser anterior a 1950',
          });
        }
      }
      
      if (registro.nombre && registro.nombre.length > 100) {
        errores.push({
          registro: i,
          campo: 'nombre',
          error: 'Nombre no puede exceder 100 caracteres',
        });
      }
    }
    
    if (errores.length > 0) {
      return Result.fail(errores);
    }
    
    return Result.ok(undefined);
  }
  
  public validateUnicidad(datos: DatosTransformados): Result<void, any[]> {
    const errores: any[] = [];
    const vistos = new Set<string>();
    
    for (let i = 0; i < datos.length; i++) {
      const registro = datos[i];
      const clave = `${registro.nombre}-${registro.fecha_nacimiento}-${registro.sexo}`;
      
      if (vistos.has(clave)) {
        errores.push({
          registro: i,
          error: 'Registro duplicado detectado',
        });
      } else {
        vistos.add(clave);
      }
    }
    
    if (errores.length > 0) {
      return Result.fail(errores);
    }
    
    return Result.ok(undefined);
  }
}
```

### 7.6. DuplicateDetector

```typescript
// application/services/duplicate-detector.service.ts
import { Result } from '../../domain/base/result';
import { DatosTransformados } from '../dtos/datos-transformados.dto';
import { DuplicadoDetectado } from '../../domain/value-objects/duplicado-detectado.vo';
import { UMA05Integration } from './uma05-integration.service';
import { FallbackManager } from './fallback-manager.service';

export class DuplicateDetector {
  private readonly UMBRAL_EXACTO = 1.0;
  private readonly UMBRAL_PROBABLE = 0.8;
  private readonly UMBRAL_PAUSA = 0.5; // 50%
  
  constructor(
    private readonly uma05Int: UMA05Integration,
    private readonly fallbackMgr: FallbackManager,
    private readonly auditLogger: AuditLogger
  ) {}
  
  public async detectDuplicates(
    datos: DatosTransformados
  ): Promise<Result<DuplicadoDetectado[], Error>> {
    // 1. Intentar detección con UMA-05
    try {
      const resultado = await this.uma05Int.detectDuplicates(datos);
      
      if (resultado.isFailure) {
        // Fallback a detección local
        return this.detectDuplicatesLocal(datos);
      }
      
      return Result.ok(resultado.value);
    } catch (error) {
      // Fallback a detección local
      return this.detectDuplicatesLocal(datos);
    }
  }
  
  public async detectDuplicatesBulk(
    datos: DatosTransformados[]
  ): Promise<Result<DuplicadoDetectado[][], Error>> {
    const resultados: DuplicadoDetectado[][] = [];
    
    for (const lote of datos) {
      const resultado = await this.detectDuplicates(lote);
      if (resultado.isFailure) return Result.fail(resultado.error);
      resultados.push(resultado.value);
    }
    
    return Result.ok(resultados);
  }
  
  public async checkExactDuplicates(
    datos: DatosTransformados
  ): Promise<Result<DuplicadoDetectado[], Error>> {
    const duplicados = await this.detectDuplicates(datos);
    if (duplicados.isFailure) return Result.fail(duplicados.error);
    
    const exactos = duplicados.value.filter(d => d.esDuplicadoExacto());
    
    return Result.ok(exactos);
  }
  
  public async checkProbableDuplicates(
    datos: DatosTransformados
  ): Promise<Result<DuplicadoDetectado[], Error>> {
    const duplicados = await this.detectDuplicates(datos);
    if (duplicados.isFailure) return Result.fail(duplicados.error);
    
    const probables = duplicados.value.filter(d => d.esDuplicadoProbable());
    
    return Result.ok(probables);
  }
  
  public async pauseIfHighDuplicateRate(
    duplicados: DuplicadoDetectado[],
    total: number
  ): Promise<Result<boolean, Error>> {
    const tasa = duplicados.length / total;
    
    if (tasa > this.UMBRAL_PAUSA) {
      await this.auditLogger.log({
        type: 'AltaTasaDuplicados',
        tasa,
        duplicados: duplicados.length,
        total,
        timestamp: new Date(),
      });
      
      return Result.ok(true);
    }
    
    return Result.ok(false);
  }
  
  private async detectDuplicatesLocal(
    datos: DatosTransformados
  ): Promise<Result<DuplicadoDetectado[], Error>> {
    // Detección local básica (sin ML)
    const duplicados: DuplicadoDetectado[] = [];
    
    for (let i = 0; i < datos.length; i++) {
      for (let j = i + 1; j < datos.length; j++) {
        const score = this.calcularSimilitud(datos[i], datos[j]);
        
        if (score >= this.UMBRAL_PROBABLE) {
          const duplicado = DuplicadoDetectado.crear(
            datos[j].equino_id || uuidv4(),
            score,
            this.getCamposCoincidentes(datos[i], datos[j])
          );
          
          if (duplicado.isFailure) continue;
          
          duplicados.push(duplicado.value);
        }
      }
    }
    
    return Result.ok(duplicados);
  }
  
  private calcularSimilitud(a: any, b: any): number {
    let coincidencias = 0;
    let total = 0;
    
    const campos = ['nombre', 'fecha_nacimiento', 'sexo', 'raza', 'color_capa'];
    
    for (const campo of campos) {
      if (a[campo] && b[campo]) {
        total++;
        if (a[campo] === b[campo]) {
          coincidencias++;
        }
      }
    }
    
    return total > 0 ? coincidencias / total : 0;
  }
  
  private getCamposCoincidentes(a: any, b: any): JSONB {
    const campos: any = {};
    
    const camposComparar = ['nombre', 'fecha_nacimiento', 'sexo', 'raza', 'color_capa'];
    
    for (const campo of camposComparar) {
      if (a[campo] && b[campo] && a[campo] === b[campo]) {
        campos[campo] = a[campo];
      }
    }
    
    return campos;
  }
}
```

### 7.7. IDAssigner

```typescript
// application/services/id-assigner.service.ts
import { Result } from '../../domain/base/result';
import { DatosTransformados } from '../dtos/datos-transformados.dto';
import { EquinoImportado } from '../../domain/entities/equino-importado.entity';
import { UELN } from '../../domain/value-objects/ueln.vo';
import { DID } from '../../domain/value-objects/did.vo';
import { CodigoCaso } from '../../domain/value-objects/codigo-caso.vo';
import { UMA04Integration } from './uma04-integration.service';
import { FallbackManager } from './fallback-manager.service';

export class IDAssigner {
  constructor(
    private readonly uma04Int: UMA04Integration,
    private readonly fallbackMgr: FallbackManager,
    private readonly auditLogger: AuditLogger
  ) {}
  
  public async assignIDs(
    datos: DatosTransformados
  ): Promise<Result<EquinoImportado, Error>> {
    // 1. Intentar asignación con UMA-04
    try {
      const resultado = await this.uma04Int.assignIDs(datos);
      
      if (resultado.isFailure) {
        // Fallback a asignación local
        return this.assignIDsLocal(datos);
      }
      
      return Result.ok(resultado.value);
    } catch (error) {
      // Fallback a asignación local
      return this.assignIDsLocal(datos);
    }
  }
  
  public async assignIDsBulk(
    datos: DatosTransformados[]
  ): Promise<Result<EquinoImportado[], Error>> {
    const resultados: EquinoImportado[] = [];
    
    for (const registro of datos) {
      const resultado = await this.assignIDs(registro);
      if (resultado.isFailure) return Result.fail(resultado.error);
      resultados.push(resultado.value);
    }
    
    return Result.ok(resultados);
  }
  
  public async assignUELN(
    datos: DatosTransformados
  ): Promise<Result<UELN, Error>> {
    // Generar UELN único
    const pais = datos.pais || 'ARG';
    const anio = new Date().getFullYear();
    const secuencia = await this.getNextSecuencia(pais, anio);
    
    return UELN.crear(pais, anio, secuencia);
  }
  
  public async assignDID(
    datos: DatosTransformados
  ): Promise<Result<DID, Error>> {
    // Generar DID único
    const id = uuidv4();
    return DID.crear(`did:hayate:${id}`);
  }
  
  public async assignCodigoCaso(
    datos: DatosTransformados
  ): Promise<Result<CodigoCaso, Error>> {
    // Generar código de caso único
    const anio = new Date().getFullYear();
    const secuencia = await this.getNextSecuenciaCodigoCaso(anio);
    
    return CodigoCaso.crear(anio, secuencia);
  }
  
  public async checkIDUniqueness(
    ids: string[]
  ): Promise<Result<boolean, Error>> {
    // Verificar unicidad de IDs
    const unicos = new Set(ids);
    return Result.ok(unicos.size === ids.length);
  }
  
  private async assignIDsLocal(
    datos: DatosTransformados
  ): Promise<Result<EquinoImportado, Error>> {
    // Asignación local de IDs (fallback)
    const uelnResult = await this.assignUELN(datos);
    if (uelnResult.isFailure) return Result.fail(uelnResult.error);
    
    const didResult = await this.assignDID(datos);
    if (didResult.isFailure) return Result.fail(didResult.error);
    
    const codigoResult = await this.assignCodigoCaso(datos);
    if (codigoResult.isFailure) return Result.fail(codigoResult.error);
    
    const equinoResult = EquinoImportado.crear(
      uuidv4(), // importacionId
      uuidv4(), // registroId
      uuidv4()  // equinoId
    );
    if (equinoResult.isFailure) return Result.fail(equinoResult.error);
    
    equinoResult.value.asignarIdentificadores({
      ueln: uelnResult.value,
      did: didResult.value,
      codigoCaso: codigoResult.value,
    });
    
    // Loggear fallback
    await this.auditLogger.log({
      type: 'IDAssignmentFallback',
      equinoId: equinoResult.value.id,
      timestamp: new Date(),
    });
    
    return Result.ok(equinoResult.value);
  }
  
  private async getNextSecuencia(
    pais: string,
    anio: number
  ): Promise<number> {
    // Obtener siguiente secuencia de Redis o BD
    return Math.floor(Math.random() * 1000000);
  }
  
  private async getNextSecuenciaCodigoCaso(
    anio: number
  ): Promise<number> {
    // Obtener siguiente secuencia de Redis o BD
    return Math.floor(Math.random() * 1000000);
  }
}
```

### 7.8. BatchProcessor

```typescript
// application/services/batch-processor.service.ts
import { Result } from '../../domain/base/result';
import { DatosTransformados } from '../dtos/datos-transformados.dto';
import { ImportacionBatch } from '../../domain/entities/importacion-batch.entity';
import { CheckpointManager } from './checkpoint-manager.service';
import { PersistenceManager } from './persistence-manager.service';

export class BatchProcessor {
  constructor(
    private readonly checkMgr: CheckpointManager,
    private readonly persistMgr: PersistenceManager,
    private readonly auditLogger: AuditLogger
  ) {}
  
  public async processBatches(
    datos: DatosTransformados[]
  ): Promise<Result<void, Error>> {
    // 1. Dividir en lotes
    const batchSize = 1000;
    const batches = this.splitIntoBatches(datos, batchSize);
    
    // 2. Procesar lotes en paralelo
    const resultados = await Promise.all(
      batches.map(batch => this.processBatch(batch))
    );
    
    // 3. Verificar resultados
    const errores = resultados.filter(r => r.isFailure);
    if (errores.length > 0) {
      return Result.fail(new BatchProcessingError(errores.map(e => e.error)));
    }
    
    return Result.ok(undefined);
  }
  
  public async processBatch(
    batch: ImportacionBatch
  ): Promise<Result<void, Error>> {
    // 1. Iniciar procesamiento
    const iniciarResult = batch.iniciarProcesamiento();
    if (iniciarResult.isFailure) return Result.fail(iniciarResult.error);
    
    // 2. Guardar checkpoint
    const checkpointResult = await this.saveCheckpoint(batch);
    if (checkpointResult.isFailure) return Result.fail(checkpointResult.error);
    
    try {
      // 3. Procesar registros del lote
      await this.processBatchRecords(batch);
      
      // 4. Completar procesamiento
      const completarResult = batch.completarProcesamiento();
      if (completarResult.isFailure) return Result.fail(completarResult.error);
      
      // 5. Persistir batch
      await this.persistMgr.persistBatch(batch);
      
      // 6. Loggear en audit trail
      await this.auditLogger.log({
        type: 'BatchProcesado',
        batchId: batch.id,
        numeroLote: batch.numeroLote,
        timestamp: new Date(),
      });
      
      return Result.ok(undefined);
    } catch (error) {
      // 7. Marcar batch como fallido
      batch.fallarProcesamiento(error.message);
      await this.persistMgr.persistBatch(batch);
      
      return Result.fail(error);
    }
  }
  
  public async pauseBatch(
    batchId: UUID
  ): Promise<Result<void, Error>> {
    // Pausar procesamiento de batch
    return Result.ok(undefined);
  }
  
  public async resumeBatch(
    batchId: UUID
  ): Promise<Result<void, Error>> {
    // Reanudar procesamiento de batch
    return Result.ok(undefined);
  }
  
  public async cancelBatch(
    batchId: UUID
  ): Promise<Result<void, Error>> {
    // Cancelar procesamiento de batch
    return Result.ok(undefined);
  }
  
  public async saveCheckpoint(
    batch: ImportacionBatch
  ): Promise<Result<void, Error>> {
    const checkpoint = CheckpointImportacion.crear(
      batch.id,
      0, // último registro procesado
      batch.toJSON()
    );
    
    if (checkpoint.isFailure) return Result.fail(checkpoint.error);
    
    return batch.guardarCheckpoint(checkpoint.value);
  }
  
  public async restoreCheckpoint(
    batchId: UUID
  ): Promise<Result<ImportacionBatch, Error>> {
    const checkpointResult = await this.checkMgr.restoreCheckpoint(batchId);
    if (checkpointResult.isFailure) return Result.fail(checkpointResult.error);
    
    const checkpoint = checkpointResult.value;
    
    // Reconstruir batch desde checkpoint
    const batch = ImportacionBatch.crear(
      checkpoint.batchId,
      0,
      0
    );
    
    if (batch.isFailure) return Result.fail(batch.error);
    
    return Result.ok(batch.value);
  }
  
  private splitIntoBatches(
    datos: DatosTransformados[],
    batchSize: number
  ): ImportacionBatch[] {
    const batches: ImportacionBatch[] = [];
    let numeroLote = 1;
    
    for (let i = 0; i < datos.length; i += batchSize) {
      const lote = datos.slice(i, i + batchSize);
      const batch = ImportacionBatch.crear(
        uuidv4(), // importacionId
        numeroLote,
        lote.length
      );
      
      if (batch.isSuccess) {
        batches.push(batch.value);
        numeroLote++;
      }
    }
    
    return batches;
  }
  
  private async processBatchRecords(
    batch: ImportacionBatch
  ): Promise<void> {
    // Procesar registros del lote
    // (Implementación específica según el caso de uso)
  }
}
```

### 7.9. RollbackManager

```typescript
// application/services/rollback-manager.service.ts
import { Result } from '../../domain/base/result';
import { PersistenceManager } from './persistence-manager.service';
import { AuditTrailManager } from './audit-trail-manager.service';
import { CheckpointManager } from './checkpoint-manager.service';

export class RollbackManager {
  constructor(
    private readonly persistMgr: PersistenceManager,
    private readonly auditMgr: AuditTrailManager,
    private readonly checkMgr: CheckpointManager
  ) {}
  
  public async executeRollback(
    importacionId: UUID
  ): Promise<Result<void, Error>> {
    return this.persistMgr.uow.execute(async (tx) => {
      try {
        // 1. Rollback de equinos importados
        await this.rollbackEquinosImportados(importacionId, tx);
        
        // 2. Rollback de registros
        await this.rollbackRegistros(importacionId, tx);
        
        // 3. Rollback de lotes
        await this.rollbackBatches(importacionId, tx);
        
        // 4. Rollback de importación
        await this.rollbackImportacion(importacionId, tx);
        
        // 5. Commit transacción
        await tx.commit();
        
        // 6. Loggear en audit trail
        await this.auditMgr.logAuditEntry(
          'did:hayate:system',
          'RollbackEjecutado',
          importacionId
        );
        
        return Result.ok(undefined);
      } catch (error) {
        // 7. Rollback en caso de error
        await tx.rollback();
        return Result.fail(error);
      }
    });
  }
  
  public async executeSelectiveRollback(
    importacionId: UUID,
    batches: UUID[]
  ): Promise<Result<void, Error>> {
    return this.persistMgr.uow.execute(async (tx) => {
      try {
        // Rollback selectivo de lotes específicos
        for (const batchId of batches) {
          await this.rollbackBatch(batchId, tx);
        }
        
        await tx.commit();
        
        await this.auditMgr.logAuditEntry(
          'did:hayate:system',
          'RollbackSelectivoEjecutado',
          importacionId
        );
        
        return Result.ok(undefined);
      } catch (error) {
        await tx.rollback();
        return Result.fail(error);
      }
    });
  }
  
  public async createSavepoint(
    transaction: Transaction
  ): Promise<Result<Savepoint, Error>> {
    try {
      const savepoint = await transaction.createSavepoint();
      return Result.ok(savepoint);
    } catch (error) {
      return Result.fail(error);
    }
  }
  
  public async restoreSavepoint(
    savepoint: Savepoint
  ): Promise<Result<void, Error>> {
    try {
      await savepoint.transaction.restoreSavepoint(savepoint);
      return Result.ok(undefined);
    } catch (error) {
      return Result.fail(error);
    }
  }
  
  public async logRollback(
    importacionId: UUID,
    reason: string
  ): Promise<Result<void, Error>> {
    return this.auditMgr.logAuditEntry(
      'did:hayate:system',
      'RollbackLog',
      importacionId,
      { reason }
    );
  }
  
  private async rollbackEquinosImportados(
    importacionId: UUID,
    tx: Transaction
  ): Promise<void> {
    await this.persistMgr.rollbackEquinosImportados(importacionId, tx);
  }
  
  private async rollbackRegistros(
    importacionId: UUID,
    tx: Transaction
  ): Promise<void> {
    await this.persistMgr.rollbackRegistros(importacionId, tx);
  }
  
  private async rollbackBatches(
    importacionId: UUID,
    tx: Transaction
  ): Promise<void> {
    await this.persistMgr.rollbackBatches(importacionId, tx);
  }
  
  private async rollbackImportacion(
    importacionId: UUID,
    tx: Transaction
  ): Promise<void> {
    await this.persistMgr.rollbackImportacion(importacionId, tx);
  }
  
  private async rollbackBatch(
    batchId: UUID,
    tx: Transaction
  ): Promise<void> {
    await this.persistMgr.rollbackBatch(batchId, tx);
  }
}
```

### 7.10. FallbackManager

```typescript
// application/services/fallback-manager.service.ts
import { Result } from '../../domain/base/result';
import { DatosTransformados } from '../dtos/datos-transformados.dto';
import { DuplicadoDetectado } from '../../domain/value-objects/duplicado-detectado.vo';
import { EquinoImportado } from '../../domain/entities/equino-importado.entity';
import { Importacion } from '../../domain/entities/importacion.entity';
import { JobSchedulerService } from './job-scheduler.service';
import { DuplicateDetector } from './duplicate-detector.service';
import { IDAssigner } from './id-assigner.service';
import { NotificationService } from './notification.service';

export class FallbackManager {
  constructor(
    private readonly jobSvc: JobSchedulerService,
    private readonly dupDet: DuplicateDetector,
    private readonly idAssign: IDAssigner,
    private readonly notifSvc: NotificationService,
    private readonly auditLogger: AuditLogger
  ) {}
  
  public async handleDuplicateDetectionFallback(
    datos: DatosTransformados
  ): Promise<Result<DuplicadoDetectado[], Error>> {
    // Fallback a detección local cuando UMA-05 no está disponible
    try {
      const resultado = await this.dupDet.detectDuplicatesLocal(datos);
      
      await this.auditLogger.log({
        type: 'DuplicateDetectionFallback',
        totalDatos: datos.length,
        duplicadosDetectados: resultado.value.length,
        timestamp: new Date(),
      });
      
      return resultado;
    } catch (error) {
      return Result.fail(error);
    }
  }
  
  public async handleIDAssignmentFallback(
    datos: DatosTransformados
  ): Promise<Result<EquinoImportado, Error>> {
    // Fallback a asignación local cuando UMA-04 no está disponible
    try {
      const resultado = await this.idAssign.assignIDsLocal(datos);
      
      await this.auditLogger.log({
        type: 'IDAssignmentFallback',
        datos,
        timestamp: new Date(),
      });
      
      return resultado;
    } catch (error) {
      return Result.fail(error);
    }
  }
  
  public async handleSENASAFallback(
    importacion: Importacion
  ): Promise<Result<void, Error>> {
    // Fallback a notificación diferida cuando SENASA no está disponible
    try {
      const resultado = await this.jobSvc.scheduleRetryJob(
        'notificar-senasa',
        { importacionId: importacion.id },
        60000 // 1 minuto
      );
      
      await this.auditLogger.log({
        type: 'SENASAFallback',
        importacionId: importacion.id,
        jobId: resultado.value,
        timestamp: new Date(),
      });
      
      return Result.ok(undefined);
    } catch (error) {
      return Result.fail(error);
    }
  }
  
  public async handleStudBookFallback(
    importacion: Importacion
  ): Promise<Result<void, Error>> {
    // Fallback a notificación diferida cuando stud books no están disponibles
    try {
      const resultado = await this.jobSvc.scheduleRetryJob(
        'notificar-studbooks',
        { importacionId: importacion.id },
        60000 // 1 minuto
      );
      
      await this.auditLogger.log({
        type: 'StudBookFallback',
        importacionId: importacion.id,
        jobId: resultado.value,
        timestamp: new Date(),
      });
      
      return Result.ok(undefined);
    } catch (error) {
      return Result.fail(error);
    }
  }
  
  public async scheduleRetryJob(
    jobType: string,
    data: JSONB,
    delay: number
  ): Promise<Result<void, Error>> {
    return this.jobSvc.scheduleRetryJob(jobType, data, delay);
  }
}
```

### 7.11. Specifications

```typescript
// application/specifications/archivo-valido.specification.ts
export class ArchivoValidoSpecification {
  public isSatisfiedBy(archivo: ArchivoImportacion): boolean {
    return archivo.validar();
  }
}

// application/specifications/mapeo-completo.specification.ts
export class MapeoCompletoSpecification {
  public isSatisfiedBy(mapeo: MapeoCampos): boolean {
    return mapeo.esValido();
  }
}

// application/specifications/datos-transformados.specification.ts
export class DatosTransformadosSpecification {
  public isSatisfiedBy(datos: DatosTransformados): boolean {
    return datos.every(d => d.validar());
  }
}

// application/specifications/duplicados-resueltos.specification.ts
export class DuplicadosResueltosSpecification {
  public isSatisfiedBy(duplicados: DuplicadoDetectado[]): boolean {
    return duplicados.every(d => d.resolucionDuplicado !== null);
  }
}
```

### 7.12. DTOs

```typescript
// application/dtos/iniciar-importacion.command.ts
export class IniciarImportacionCommand {
  constructor(
    public readonly archivo: File,
    public readonly mapeoId: UUID,
    public readonly transformacionId?: UUID,
    public readonly configuracion: ConfiguracionImportacionDTO = new ConfiguracionImportacionDTO(),
    public readonly modo: ModoImportacion = ModoImportacion.Completo
  ) {}
  
  public static fromDTO(dto: IniciarImportacionDTO, actor: ActorContext): IniciarImportacionCommand {
    return new IniciarImportacionCommand(
      dto.archivo,
      dto.mapeo_id,
      dto.transformacion_id,
      ConfiguracionImportacionDTO.fromDTO(dto.configuracion),
      dto.modo as ModoImportacion
    );
  }
}

// application/dtos/dry-run.command.ts
export class DryRunCommand {
  constructor(
    public readonly archivo: File,
    public readonly mapeoId: UUID,
    public readonly transformacionId?: UUID,
    public readonly configuracion: ConfiguracionImportacionDTO = new ConfiguracionImportacionDTO()
  ) {}
  
  public static fromDTO(dto: DryRunDTO, actor: ActorContext): DryRunCommand {
    return new DryRunCommand(
      dto.archivo,
      dto.mapeo_id,
      dto.transformacion_id,
      ConfiguracionImportacionDTO.fromDTO(dto.configuracion)
    );
  }
}

// application/dtos/configurar-mapeo.command.ts
export class ConfigurarMapeoCommand {
  constructor(
    public readonly nombre: string,
    public readonly descripcion: string,
    public readonly formatoOrigen: FormatoArchivoEnum,
    public readonly mapeos: JSONB,
    public readonly validaciones: JSONB
  ) {}
  
  public static fromDTO(dto: ConfigurarMapeoDTO): ConfigurarMapeoCommand {
    return new ConfigurarMapeoCommand(
      dto.nombre,
      dto.descripcion,
      dto.formato_origen as FormatoArchivoEnum,
      dto.mapeos,
      dto.validaciones
    );
  }
}

// application/dtos/importacion-response.dto.ts
export class ImportacionResponse {
  constructor(
    public readonly id: UUID,
    public readonly archivo: ArchivoImportacionDTO,
    public readonly mapeo: MapeoCamposDTO,
    public readonly estado: EstadoImportacion,
    public readonly progreso: ProgresoImportacionDTO,
    public readonly estadisticas: any,
    public readonly jobId: UUID,
    public readonly reporte?: ReporteDTO
  ) {}
  
  public static fromEntity(importacion: Importacion): ImportacionResponse {
    return new ImportacionResponse(
      importacion.id,
      ArchivoImportacionDTO.fromVO(importacion.archivo),
      MapeoCamposDTO.fromEntity(importacion.mapeo),
      importacion.estado,
      ProgresoImportacionDTO.fromVO(importacion.progreso),
      importacion.estadisticas.generarReporte(),
      importacion.jobId,
      importacion.reporte ? ReporteDTO.fromEntity(importacion.reporte) : undefined
    );
  }
}

// application/dtos/progreso-response.dto.ts
export class ProgresoResponse {
  constructor(
    public readonly importacionId: UUID,
    public readonly progreso: ProgresoImportacionDTO,
    public readonly batchesProcesados: number,
    public readonly batchesTotales: number,
    public readonly porcentaje: number
  ) {}
}

// application/dtos/reporte-response.dto.ts
export class ReporteResponse {
  constructor(
    public readonly importacionId: UUID,
    public readonly tipo: string,
    public readonly fechaGeneracion: DateTime,
    public readonly contenido: JSONB,
    public readonly estadisticas: any
  ) {}
}
```

---

## 8. Infrastructure Layer (Capa de Infraestructura)

### 8.1. Repository Adapters

```typescript
// infrastructure/repositories/postgresql-importacion.repository.ts
import { ImportacionRepository } from '../../domain/ports/importacion-repository.port';
import { Importacion } from '../../domain/entities/importacion.entity';
import { Pool } from 'pg';

export class PostgreSQLImportacionRepository implements ImportacionRepository {
  constructor(private readonly pool: Pool) {}
  
  public async save(importacion: Importacion, tx?: Transaction): Promise<Result<void, Error>> {
    const client = tx || await this.pool.connect();
    
    try {
      const query = `
        INSERT INTO uma.importaciones (
          id, archivo, mapeo_id, transformacion_id, configuracion,
          estado, progreso, estadisticas, tenant_id, version,
          deleted_at, created_at, updated_at
        ) VALUES (
          $1, $2, $3, $4, $5, $6, $7, $8, $9, $10, $11, $12, $13
        )
        ON CONFLICT (id) DO UPDATE SET
          archivo = EXCLUDED.archivo,
          mapeo_id = EXCLUDED.mapeo_id,
          transformacion_id = EXCLUDED.transformacion_id,
          configuracion = EXCLUDED.configuracion,
          estado = EXCLUDED.estado,
          progreso = EXCLUDED.progreso,
          estadisticas = EXCLUDED.estadisticas,
          version = EXCLUDED.version,
          updated_at = NOW()
      `;
      
      await client.query(query, [
        importacion.id,
        JSON.stringify(importacion.archivo),
        importacion.mapeo.id,
        importacion.transformacion?.id || null,
        JSON.stringify(importacion.configuracion),
        importacion.estado,
        JSON.stringify(importacion.progreso),
        JSON.stringify(importacion.estadisticas),
        importacion.tenantId,
        importacion.version,
        importacion.deletedAt,
        importacion.createdAt,
        importacion.updatedAt,
      ]);
      
      return Result.ok(undefined);
    } catch (error) {
      return Result.fail(error);
    } finally {
      if (!tx) client.release();
    }
  }
  
  public async findById(id: UUID): Promise<Result<Importacion, Error>> {
    try {
      const result = await this.pool.query(
        'SELECT * FROM uma.importaciones WHERE id = $1 AND deleted_at IS NULL',
        [id]
      );
      
      if (result.rows.length === 0) {
        return Result.fail(new ImportacionNoEncontradaError(id));
      }
      
      return Result.ok(Importacion.fromPersistence(result.rows[0]));
    } catch (error) {
      return Result.fail(error);
    }
  }
  
  public async findByArchivoChecksum(checksum: string): Promise<Result<Importacion, Error>> {
    try {
      const result = await this.pool.query(
        'SELECT * FROM uma.importaciones WHERE archivo->>\'checksum\' = $1 AND deleted_at IS NULL',
        [checksum]
      );
      
      if (result.rows.length === 0) {
        return Result.fail(new ImportacionNoEncontradaError(checksum));
      }
      
      return Result.ok(Importacion.fromPersistence(result.rows[0]));
    } catch (error) {
      return Result.fail(error);
    }
  }
  
  public async findActivas(): Promise<Result<Importacion[], Error>> {
    try {
      const result = await this.pool.query(
        'SELECT * FROM uma.importaciones WHERE estado IN (\'Iniciada\', \'EnProgreso\', \'Pausada\') AND deleted_at IS NULL'
      );
      
      return Result.ok(result.rows.map(row => Importacion.fromPersistence(row)));
    } catch (error) {
      return Result.fail(error);
    }
  }
  
  public async findCompletadas(): Promise<Result<Importacion[], Error>> {
    try {
      const result = await this.pool.query(
        'SELECT * FROM uma.importaciones WHERE estado = \'Completada\' AND deleted_at IS NULL'
      );
      
      return Result.ok(result.rows.map(row => Importacion.fromPersistence(row)));
    } catch (error) {
      return Result.fail(error);
    }
  }
  
  public async getVersion(id: UUID): Promise<Result<number, Error>> {
    try {
      const result = await this.pool.query(
        'SELECT version FROM uma.importaciones WHERE id = $1',
        [id]
      );
      
      if (result.rows.length === 0) {
        return Result.fail(new ImportacionNoEncontradaError(id));
      }
      
      return Result.ok(result.rows[0].version);
    } catch (error) {
      return Result.fail(error);
    }
  }
}
```

### 8.2. Client Adapters

#### **SENASAClient**

```typescript
// infrastructure/clients/senasa.client.ts
import { Importacion } from '../../domain/entities/importacion.entity';

export class SENASAClient {
  constructor(
    private readonly httpClient: HttpClient,
    private readonly baseUrl: string,
    private readonly apiKey: string
  ) {}
  
  public async notifyImportacion(
    importacion: Importacion
  ): Promise<Result<void, Error>> {
    try {
      const response = await this.httpClient.post(
        `${this.baseUrl}/v1/senasa/importaciones`,
        {
          importacionId: importacion.id,
          archivo: importacion.archivo,
          totalRegistros: importacion.progreso.totalRegistros,
          registrosExitosos: importacion.estadisticas.registrosExitosos,
          timestamp: new Date().toISOString(),
        },
        {
          headers: {
            'Authorization': `Bearer ${this.apiKey}`,
            'Content-Type': 'application/json',
          },
          timeout: 2000,
        }
      );
      
      if (!response.ok) {
        return Result.fail(new SENASANotifyError(response.status));
      }
      
      return Result.ok(undefined);
    } catch (error) {
      return Result.fail(new SENASAClientError(error));
    }
  }
}
```

#### **StudBookClient**

```typescript
// infrastructure/clients/studbook.client.ts
import { Importacion } from '../../domain/entities/importacion.entity';

export class StudBookClient {
  constructor(
    private readonly httpClient: HttpClient,
    private readonly baseUrl: string,
    private readonly apiKey: string
  ) {}
  
  public async notifyImportacion(
    importacion: Importacion
  ): Promise<Result<void, Error>> {
    try {
      const response = await this.httpClient.post(
        `${this.baseUrl}/v1/studbook/importaciones`,
        {
          importacionId: importacion.id,
          archivo: importacion.archivo,
          totalRegistros: importacion.progreso.totalRegistros,
          registrosExitosos: importacion.estadisticas.registrosExitosos,
          timestamp: new Date().toISOString(),
        },
        {
          headers: {
            'Authorization': `Bearer ${this.apiKey}`,
            'Content-Type': 'application/json',
          },
          timeout: 2000,
        }
      );
      
      if (!response.ok) {
        return Result.fail(new StudBookNotifyError(response.status));
      }
      
      return Result.ok(undefined);
    } catch (error) {
      return Result.fail(new StudBookClientError(error));
    }
  }
}
```

#### **UMA05Client**

```typescript
// infrastructure/clients/uma05.client.ts
import { DatosTransformados } from '../../application/dtos/datos-transformados.dto';
import { DuplicadoDetectado } from '../../domain/value-objects/duplicado-detectado.vo';

export class UMA05Client {
  constructor(
    private readonly httpClient: HttpClient,
    private readonly baseUrl: string
  ) {}
  
  public async detectDuplicates(
    datos: DatosTransformados
  ): Promise<Result<DuplicadoDetectado[], Error>> {
    try {
      const response = await this.httpClient.post(
        `${this.baseUrl}/v1/uma05/detectar-duplicados`,
        { datos },
        {
          headers: {
            'Content-Type': 'application/json',
          },
          timeout: 1000,
        }
      );
      
      if (!response.ok) {
        return Result.fail(new UMA05DetectError(response.status));
      }
      
      const duplicados = response.data.map((d: any) => 
        DuplicadoDetectado.crear(d.equinoExistenteId, d.scoreSimilitud, d.camposCoincidentes).value
      );
      
      return Result.ok(duplicados);
    } catch (error) {
      return Result.fail(new UMA05ClientError(error));
    }
  }
}
```

#### **UMA04Client**

```typescript
// infrastructure/clients/uma04.client.ts
import { DatosTransformados } from '../../application/dtos/datos-transformados.dto';
import { EquinoImportado } from '../../domain/entities/equino-importado.entity';

export class UMA04Client {
  constructor(
    private readonly httpClient: HttpClient,
    private readonly baseUrl: string
  ) {}
  
  public async assignIDs(
    datos: DatosTransformados
  ): Promise<Result<EquinoImportado[], Error>> {
    try {
      const response = await this.httpClient.post(
        `${this.baseUrl}/v1/uma04/asignar-ids`,
        { datos },
        {
          headers: {
            'Content-Type': 'application/json',
          },
          timeout: 500,
        }
      );
      
      if (!response.ok) {
        return Result.fail(new UMA04AssignError(response.status));
      }
      
      const equinos = response.data.map((e: any) => 
        EquinoImportado.crear(e.importacionId, e.registroId, e.equinoId).value
      );
      
      return Result.ok(equinos);
    } catch (error) {
      return Result.fail(new UMA04ClientError(error));
    }
  }
}
```

#### **UMA03Client**

```typescript
// infrastructure/clients/uma03.client.ts
import { DatosTransformados } from '../../application/dtos/datos-transformados.dto';
import { EquinoImportado } from '../../domain/entities/equino-importado.entity';

export class UMA03Client {
  constructor(
    private readonly httpClient: HttpClient,
    private readonly baseUrl: string
  ) {}
  
  public async registerGenealogy(
    datos: DatosTransformados
  ): Promise<Result<void, Error>> {
    try {
      const response = await this.httpClient.post(
        `${this.baseUrl}/v1/uma03/registrar-genealogia`,
        { datos },
        {
          headers: {
            'Content-Type': 'application/json',
          },
          timeout: 500,
        }
      );
      
      if (!response.ok) {
        return Result.fail(new UMA03RegisterError(response.status));
      }
      
      return Result.ok(undefined);
    } catch (error) {
      return Result.fail(new UMA03ClientError(error));
    }
  }
  
  public async regularizeEquinos(
    equinos: EquinoImportado[]
  ): Promise<Result<void, Error>> {
    try {
      const response = await this.httpClient.post(
        `${this.baseUrl}/v1/uma03/regularizar-equinos`,
        { equinos },
        {
          headers: {
            'Content-Type': 'application/json',
          },
          timeout: 500,
        }
      );
      
      if (!response.ok) {
        return Result.fail(new UMA03RegularizeError(response.status));
      }
      
      return Result.ok(undefined);
    } catch (error) {
      return Result.fail(new UMA03ClientError(error));
    }
  }
}
```

### 8.3. Event Publisher Adapter

```typescript
// infrastructure/publishers/kafka-event-publisher.service.ts
import { EventPublisher } from '../../domain/ports/event-publisher.port';
import { DomainEvent } from '../../domain/base/domain-event';
import { KafkaProducer } from 'kafkajs';

export class KafkaEventPublisher implements EventPublisher {
  constructor(private readonly producer: KafkaProducer) {}
  
  public async publishEvent(event: DomainEvent): Promise<Result<void, Error>> {
    try {
      const cloudEvent = event.toCloudEvent();
      const topic = this.getTopicForEvent(event);
      
      await this.producer.send({
        topic,
        messages: [
          {
            key: event.aggregateId,
            value: JSON.stringify(cloudEvent),
            headers: {
              'ce-id': cloudEvent.id,
              'ce-type': cloudEvent.type,
              'ce-source': cloudEvent.source,
              'ce-specversion': cloudEvent.specversion,
              'ce-time': cloudEvent.time,
            },
          },
        ],
      });
      
      return Result.ok(undefined);
    } catch (error) {
      return Result.fail(new EventPublishError(error));
    }
  }
  
  private getTopicForEvent(event: DomainEvent): string {
    if (event instanceof ImportacionIniciada) {
      return 'uma.importacion.iniciada';
    } else if (event instanceof ImportacionCompletada) {
      return 'uma.importacion.completada';
    } else if (event instanceof ImportacionFallida) {
      return 'uma.importacion.fallida';
    } else if (event instanceof ImportacionPausada) {
      return 'uma.importacion.pausada';
    } else if (event instanceof ImportacionReanudada) {
      return 'uma.importacion.reanudada';
    } else if (event instanceof ImportacionCancelada) {
      return 'uma.importacion.cancelada';
    } else if (event instanceof ImportacionRollback) {
      return 'uma.importacion.rollback';
    } else if (event instanceof DuplicadoDetectadoEvent) {
      return 'uma.importacion.duplicado.detectado';
    } else if (event instanceof IdentificadorAsignado) {
      return 'uma.importacion.identificador.asignado';
    } else if (event instanceof ProgresoActualizado) {
      return 'uma.importacion.progreso.actualizado';
    } else if (event instanceof LoteProcesado) {
      return 'uma.importacion.lote.procesado';
    } else if (event instanceof ErrorDetectado) {
      return 'uma.importacion.error.detectado';
    }
    
    throw new UnknownEventError(event.constructor.name);
  }
}
```

---

## 9. Interface Layer (Capa de Interfaz)

### 9.1. REST Controller

```typescript
// interface/controllers/importacion.controller.ts
import { Controller, Post, Get, Param, Body, Headers, Query } from '@nestjs/common';
import { ImportacionCoordinator } from '../../application/services/importacion-coordinator.service';
import { IniciarImportacionDTO } from '../dtos/iniciar-importacion.dto';
import { DryRunDTO } from '../dtos/dry-run.dto';
import { ConfigurarMapeoDTO } from '../dtos/configurar-mapeo.dto';
import { ActorContext } from '../common/actor-context';

@Controller('v1/importaciones')
export class ImportacionController {
  constructor(
    private readonly coordinator: ImportacionCoordinator
  ) {}
  
  @Post('iniciar')
  async iniciar(
    @Body() dto: IniciarImportacionDTO,
    @Headers() headers: RequestHeaders
  ): Promise<Response> {
    const command = IniciarImportacionCommand.fromDTO(
      dto,
      ActorContext.fromHeaders(headers)
    );
    
    const result = await this.coordinator.iniciarImportacion(
      command,
      ActorContext.fromHeaders(headers)
    );
    
    if (result.isFailure) {
      return this.mapError(result.error);
    }
    
    return {
      status: 202,
      body: result.value,
      headers: {
        'X-Hayate-Signature': result.value.signature,
        'X-Hayate-PQC-Signature': result.value.pqcSignature,
        'X-Request-Id': headers['X-Request-Id'],
      },
    };
  }
  
  @Get(':id')
  async obtener(
    @Param('id') id: string,
    @Headers() headers: RequestHeaders
  ): Promise<Response> {
    const result = await this.coordinator.consultarProgreso(
      id,
      ActorContext.fromHeaders(headers)
    );
    
    if (result.isFailure) {
      return this.mapError(result.error);
    }
    
    return {
      status: 200,
      body: result.value,
    };
  }
  
  @Get()
  async listar(
    @Query() queryParams: QueryParams,
    @Headers() headers: RequestHeaders
  ): Promise<Response> {
    const filtros = FiltrosImportacion.fromQueryParams(queryParams);
    
    const result = await this.coordinator.listarImportaciones(
      filtros,
      ActorContext.fromHeaders(headers)
    );
    
    if (result.isFailure) {
      return this.mapError(result.error);
    }
    
    return {
      status: 200,
      body: result.value,
    };
  }
  
  @Post(':id/pausar')
  async pausar(
    @Param('id') id: string,
    @Headers() headers: RequestHeaders
  ): Promise<Response> {
    const result = await this.coordinator.pausarImportacion(
      id,
      ActorContext.fromHeaders(headers)
    );
    
    if (result.isFailure) {
      return this.mapError(result.error);
    }
    
    return {
      status: 200,
      body: { status: 'paused' },
    };
  }
  
  @Post(':id/reanudar')
  async reanudar(
    @Param('id') id: string,
    @Headers() headers: RequestHeaders
  ): Promise<Response> {
    const result = await this.coordinator.reanudarImportacion(
      id,
      ActorContext.fromHeaders(headers)
    );
    
    if (result.isFailure) {
      return this.mapError(result.error);
    }
    
    return {
      status: 200,
      body: { status: 'resumed' },
    };
  }
  
  @Post(':id/cancelar')
  async cancelar(
    @Param('id') id: string,
    @Headers() headers: RequestHeaders
  ): Promise<Response> {
    const result = await this.coordinator.cancelarImportacion(
      id,
      ActorContext.fromHeaders(headers)
    );
    
    if (result.isFailure) {
      return this.mapError(result.error);
    }
    
    return {
      status: 200,
      body: { status: 'cancelled' },
    };
  }
  
  @Post(':id/rollback')
  async rollback(
    @Param('id') id: string,
    @Headers() headers: RequestHeaders
  ): Promise<Response> {
    const result = await this.coordinator.ejecutarRollback(
      id,
      ActorContext.fromHeaders(headers)
    );
    
    if (result.isFailure) {
      return this.mapError(result.error);
    }
    
    return {
      status: 200,
      body: { status: 'rolled_back' },
    };
  }
  
  @Get(':id/progreso')
  async progreso(
    @Param('id') id: string,
    @Headers() headers: RequestHeaders
  ): Promise<Response> {
    const result = await this.coordinator.consultarProgreso(
      id,
      ActorContext.fromHeaders(headers)
    );
    
    if (result.isFailure) {
      return this.mapError(result.error);
    }
    
    return {
      status: 200,
      body: result.value,
    };
  }
  
  @Get(':id/logs')
  async logs(
    @Param('id') id: string,
    @Query() queryParams: QueryParams,
    @Headers() headers: RequestHeaders
  ): Promise<Response> {
    const filtros = FiltrosLog.fromQueryParams(queryParams);
    
    const result = await this.coordinator.consultarLogs(
      id,
      filtros,
      ActorContext.fromHeaders(headers)
    );
    
    if (result.isFailure) {
      return this.mapError(result.error);
    }
    
    return {
      status: 200,
      body: result.value,
    };
  }
  
  @Get(':id/reporte')
  async reporte(
    @Param('id') id: string,
    @Headers() headers: RequestHeaders
  ): Promise<Response> {
    const result = await this.coordinator.consultarReporte(
      id,
      ActorContext.fromHeaders(headers)
    );
    
    if (result.isFailure) {
      return this.mapError(result.error);
    }
    
    return {
      status: 200,
      body: result.value,
    };
  }
  
  @Get(':id/reporte/export')
  async exportarReporte(
    @Param('id') id: string,
    @Query() queryParams: QueryParams,
    @Headers() headers: RequestHeaders
  ): Promise<Response> {
    const formato = queryParams.formato as 'JSON' | 'PDF';
    
    const result = await this.coordinator.exportarReporte(
      id,
      formato,
      ActorContext.fromHeaders(headers)
    );
    
    if (result.isFailure) {
      return this.mapError(result.error);
    }
    
    return {
      status: 200,
      body: result.value,
      headers: {
        'Content-Type': formato === 'JSON' ? 'application/json' : 'application/pdf',
        'Content-Disposition': `attachment; filename="reporte-${id}.${formato.toLowerCase()}"`,
      },
    };
  }
  
  @Get(':id/audit-trail')
  async auditTrail(
    @Param('id') id: string,
    @Query() queryParams: QueryParams,
    @Headers() headers: RequestHeaders
  ): Promise<Response> {
    const result = await this.coordinator.consultarAuditTrail(
      id,
      ActorContext.fromHeaders(headers)
    );
    
    if (result.isFailure) {
      return this.mapError(result.error);
    }
    
    return {
      status: 200,
      body: result.value,
    };
  }
  
  @Post('mapeo')
  async configurarMapeo(
    @Body() dto: ConfigurarMapeoDTO,
    @Headers() headers: RequestHeaders
  ): Promise<Response> {
    const command = ConfigurarMapeoCommand.fromDTO(dto);
    
    const result = await this.coordinator.configurarMapeo(
      command,
      ActorContext.fromHeaders(headers)
    );
    
    if (result.isFailure) {
      return this.mapError(result.error);
    }
    
    return {
      status: 201,
      body: result.value,
    };
  }
  
  @Post('archivo')
  async subirArchivo(
    @Body() file: File,
    @Headers() headers: RequestHeaders
  ): Promise<Response> {
    const result = await this.coordinator.subirArchivo(
      file,
      ActorContext.fromHeaders(headers)
    );
    
    if (result.isFailure) {
      return this.mapError(result.error);
    }
    
    return {
      status: 201,
      body: result.value,
    };
  }
  
  @Post('dry-run')
  async dryRun(
    @Body() dto: DryRunDTO,
    @Headers() headers: RequestHeaders
  ): Promise<Response> {
    const command = DryRunCommand.fromDTO(
      dto,
      ActorContext.fromHeaders(headers)
    );
    
    const result = await this.coordinator.ejecutarDryRun(
      command,
      ActorContext.fromHeaders(headers)
    );
    
    if (result.isFailure) {
      return this.mapError(result.error);
    }
    
    return {
      status: 200,
      body: result.value,
    };
  }
  
  private mapError(error: Error): Response {
    if (error instanceof ImportacionNoEncontradaError) {
      return { status: 404, body: { code: 'IMPORTACION_NO_ENCONTRADA', message: error.message } };
    } else if (error instanceof ArchivoInvalidoError) {
      return { status: 400, body: { code: 'ARCHIVO_INVALIDO', message: error.message } };
    } else if (error instanceof MapeoIncompletoError) {
      return { status: 400, body: { code: 'MAPEO_INCOMPLETO', message: error.message } };
    } else if (error instanceof DatosInvalidosError) {
      return { status: 400, body: { code: 'DATOS_INVALIDOS', message: error.message, detalles: error.detalles } };
    } else if (error instanceof AltaTasaDuplicadosError) {
      return { status: 409, body: { code: 'ALTA_TASA_DUPLICADOS', message: error.message } };
    } else if (error instanceof EstadoInvalidoError) {
      return { status: 400, body: { code: 'ESTADO_INVALIDO', message: error.message } };
    } else if (error instanceof AuthenticationError) {
      return { status: 401, body: { code: 'AUTHENTICATION_REQUIRED', message: error.message } };
    } else if (error instanceof AuthorizationError) {
      return { status: 403, body: { code: 'INSUFFICIENT_PERMISSIONS', message: error.message } };
    } else if (error instanceof RateLimitError) {
      return { status: 429, body: { code: 'RATE_LIMIT_EXCEEDED', message: error.message } };
    } else {
      return { status: 500, body: { code: 'INTERNAL_ERROR', message: 'Error interno del servidor' } };
    }
  }
}
```

---

## 10. Patrones de Diseño Aplicados

### 10.1. Resumen de Patrones

| Patrón | Aplicación en UC07 | Beneficio |
|--------|-------------------|-----------|
| **Aggregate Root** | Importacion controla proceso de importación | Consistencia transaccional |
| **Entity** | ImportacionBatch, ImportacionRegistro, etc. | Identidad única y ciclo de vida |
| **Value Object** | ArchivoImportacion, FormatoArchivo, etc. | Inmutabilidad y validación encapsulada |
| **Domain Event** | ImportacionIniciada, ImportacionCompletada, etc. | Desacoplamiento y audit trail |
| **Repository** | ImportacionRepository, MapeoCamposRepository | Abstracción de persistencia |
| **Factory** | ImportacionFactory, MapeoCamposFactory | Creación compleja encapsulada |
| **Service (Domain)** | LegacyDataService, BatchDataService | Lógica de dominio reutilizable |
| **Service (Application)** | ImportacionCoordinator, FileValidator | Orquestación de casos de uso |
| **Specification** | ArchivoValido, MapeoCompleto | Validaciones reutilizables |
| **Strategy** | Parsers específicos por formato | Extensibilidad sin modificación |
| **Circuit Breaker** | UMA05Integration, SENASANotifier | Resiliencia ante fallos externos |
| **Observer** | Domain Events → EventPublisher | Notificaciones asíncronas |
| **Unit of Work** | PersistenceManager para transacciones ACID | Atomicidad |
| **Optimistic Locking** | VersionManager con campo version | Prevención de race conditions |
| **Append-Only** | ImportacionLog con triggers de prevención | Inmutabilidad y audit trail |
| **Builder** | ImportacionBuilder, ReporteBuilder | Construcción compleja |
| **Adapter** | Infrastructure adapters (SENASAClient, StudBookClient) | Integración con sistemas externos |
| **Chain of Responsibility** | Validation chain (Format → Parents → Compatibility → Duplicates) | Validaciones en cascada |
| **Template Method** | Abstract validator con hooks específicos | Reutilización de lógica común |
| **Fallback** | FallbackManager con 3 fallbacks | Resiliencia |
| **Bidirectional Integration** | UMA03Integration, UMA04Integration, UMA05Integration | Integración con otros UCs |
| **Batch Processing** | BatchProcessor para procesamiento por lotes | Control de memoria y performance |
| **Checkpointing** | CheckpointManager para recovery | Recuperación ante fallos |
| **Sandbox** | ScriptValidator para scripts custom | Seguridad en ejecución de código |
| **Retry with Backoff** | JobSchedulerService con exponential backoff | Resiliencia ante fallos transitorios |

### 10.2. Patrones Específicos de UC07

#### **CRUD Managers Pattern**

```typescript
// Patrón específico para separar responsabilidades CRUD
abstract class CRUDManager {
  constructor(
    protected readonly importacionRepo: ImportacionRepository,
    protected readonly auditMgr: AuditTrailManager,
    protected readonly versionMgr: VersionManager
  ) {}
  
  abstract execute(...args: any[]): Promise<Result<any, Error>>;
  
  protected createAuditEntry(
    actorDID: DID,
    accion: string,
    recurso: string
  ): Result<ImportacionLog, Error> {
    return ImportacionLog.crear(actorDID, accion, recurso);
  }
  
  protected incrementVersion(entity: Entity): Result<void, Error> {
    return this.versionMgr.incrementVersion(entity);
  }
}

class FileValidator extends CRUDManager {
  public async execute(archivo: File): Promise<Result<ArchivoImportacion, Error>> {
    // Lógica específica de validación de archivo
  }
}

class MappingConfigurator extends CRUDManager {
  public async execute(command: ConfigurarMapeoCommand): Promise<Result<MapeoCampos, Error>> {
    // Lógica específica de configuración de mapeo
  }
}

class DataTransformer extends CRUDManager {
  public async execute(datos: DatosParseados, mapeo: MapeoCampos, transformacion?: TransformacionCustom): Promise<Result<DatosTransformados, Error>> {
    // Lógica específica de transformación de datos
  }
}
```

#### **Circuit Breaker Pattern**

```typescript
// Circuit Breaker para APIs externas
class CircuitBreaker {
  private state: 'CLOSED' | 'OPEN' | 'HALF_OPEN' = 'CLOSED';
  private failureCount = 0;
  private lastFailureTime = 0;
  
  constructor(
    private readonly threshold: number = 5,
    private readonly timeout: number = 30000,
    private readonly resetTimeout: number = 60000
  ) {}
  
  public async execute<T>(fn: () => Promise<T>): Promise<T> {
    if (this.state === 'OPEN') {
      if (Date.now() - this.lastFailureTime > this.resetTimeout) {
        this.state = 'HALF_OPEN';
      } else {
        throw new CircuitBreakerOpenError();
      }
    }
    
    try {
      const result = await fn();
      this.onSuccess();
      return result;
    } catch (error) {
      this.onFailure();
      throw error;
    }
  }
  
  private onSuccess(): void {
    this.failureCount = 0;
    this.state = 'CLOSED';
  }
  
  private onFailure(): void {
    this.failureCount++;
    this.lastFailureTime = Date.now();
    
    if (this.failureCount >= this.threshold) {
      this.state = 'OPEN';
    }
  }
}
```

#### **Fallback Pattern**

```typescript
// Fallback Manager para manejar fallos graceful
class FallbackManager {
  constructor(
    private readonly jobSvc: JobSchedulerService,
    private readonly dupDet: DuplicateDetector,
    private readonly idAssign: IDAssigner,
    private readonly notifSvc: NotificationService
  ) {}
  
  public async handleDuplicateDetectionFallback(
    datos: DatosTransformados
  ): Promise<Result<DuplicadoDetectado[], Error>> {
    // Fallback a detección local
    return this.dupDet.detectDuplicatesLocal(datos);
  }
  
  public async handleIDAssignmentFallback(
    datos: DatosTransformados
  ): Promise<Result<EquinoImportado, Error>> {
    // Fallback a asignación local
    return this.idAssign.assignIDsLocal(datos);
  }
  
  public async handleSENASAFallback(
    importacion: Importacion
  ): Promise<Result<void, Error>> {
    // Fallback a notificación diferida
    return this.jobSvc.scheduleRetryJob(
      'notificar-senasa',
      { importacionId: importacion.id },
      60000
    );
  }
  
  public async handleStudBookFallback(
    importacion: Importacion
  ): Promise<Result<void, Error>> {
    // Fallback a notificación diferida
    return this.jobSvc.scheduleRetryJob(
      'notificar-studbooks',
      { importacionId: importacion.id },
      60000
    );
  }
}
```

#### **Bidirectional Integration Pattern**

```typescript
// Integración bidireccional con UMA-03, UMA-04, UMA-05
class UMA05Integration {
  constructor(
    private readonly uma05Client: UMA05Client,
    private readonly fallbackMgr: FallbackManager
  ) {}
  
  public async detectDuplicates(
    datos: DatosTransformados
  ): Promise<Result<DuplicadoDetectado[], Error>> {
    try {
      const result = await this.uma05Client.detectDuplicates(datos);
      
      if (result.isFailure) {
        // Fallback a detección local
        return this.fallbackMgr.handleDuplicateDetectionFallback(datos);
      }
      
      return result;
    } catch (error) {
      // Fallback a detección local
      return this.fallbackMgr.handleDuplicateDetectionFallback(datos);
    }
  }
}

class UMA04Integration {
  constructor(
    private readonly uma04Client: UMA04Client,
    private readonly fallbackMgr: FallbackManager
  ) {}
  
  public async assignIDs(
    datos: DatosTransformados
  ): Promise<Result<EquinoImportado[], Error>> {
    try {
      const result = await this.uma04Client.assignIDs(datos);
      
      if (result.isFailure) {
        // Fallback a asignación local
        return this.fallbackMgr.handleIDAssignmentFallback(datos);
      }
      
      return result;
    } catch (error) {
      // Fallback a asignación local
      return this.fallbackMgr.handleIDAssignmentFallback(datos);
    }
  }
}

class UMA03Integration {
  constructor(
    private readonly uma03Client: UMA03Client,
    private readonly fallbackMgr: FallbackManager
  ) {}
  
  public async registerGenealogy(
    datos: DatosTransformados
  ): Promise<Result<void, Error>> {
    try {
      const result = await this.uma03Client.registerGenealogy(datos);
      
      if (result.isFailure) {
        // Bufferizar para reintento
        await this.fallbackMgr.bufferGenealogía(datos);
        return Result.fail(result.error);
      }
      
      return Result.ok(undefined);
    } catch (error) {
      // Bufferizar para reintento
      await this.fallbackMgr.bufferGenealogía(datos);
      return Result.fail(error);
    }
  }
}
```

---

## 11. Relaciones entre Clases

### 11.1. Diagrama de Relaciones

```plantuml
@startuml UC07_Class_Relationships
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Relaciones entre Clases — UC07 (疾風)

Importacion "1" *-- "0..*" ImportacionBatch : "procesa en lotes"
Importacion "1" *-- "0..*" ImportacionRegistro : "registra"
Importacion "1" *-- "0..*" ImportacionError : "logkea errores"
Importacion "1" *-- "0..*" ImportacionLog : "audit trail"
Importacion "1" *-- "0..*" ImportacionReporte : "genera reportes"
Importacion "1" *-- "0..*" EquinoImportado : "importa equinos"

Importacion "1" -- "1" ArchivoImportacion : "archivo"
Importacion "1" -- "1" MapeoCampos : "mapeo"
Importacion "0..1" -- "0..1" TransformacionCustom : "transformación"
Importacion "1" -- "1" ConfiguracionImportacion : "configuración"
Importacion "1" -- "1" ProgresoImportacion : "progreso"
Importacion "1" -- "1" EstadisticasImportacion : "estadísticas"

ImportacionBatch "1" -- "0..1" CheckpointImportacion : "checkpoint"

ImportacionRegistro "1" -- "1" RegistroLegacy : "datos legacy"
ImportacionRegistro "0..1" -- "0..1" RegistroTransformado : "datos transformados"
ImportacionRegistro "0..1" -- "0..1" ResultadoValidacion : "validación"
ImportacionRegistro "0..1" -- "0..1" DuplicadoDetectado : "duplicado"
ImportacionRegistro "0..1" -- "0..1" ResolucionDuplicado : "resolución"

ImportacionError "1" -- "1" TipoError : "tipo"
ImportacionError "1" -- "1" PrioridadError : "prioridad"

ImportacionLog "1" -- "1" FirmaHibrida : "firmado con"

ImportacionReporte "0..1" -- "0..1" FirmaHibrida : "firmado con"

MapeoCampos "1" -- "1" FormatoArchivoEnum : "formato origen"

TransformacionCustom "1" -- "1" JSONB : "sandbox config"

EquinoImportado "1" -- "1" Equino : "equino creado"

ImportacionCoordinator --> AuthenticationValidator
ImportacionCoordinator --> AuthorizationValidator
ImportacionCoordinator --> FileValidator
ImportacionCoordinator --> MappingConfigurator
ImportacionCoordinator --> DataValidator
ImportacionCoordinator --> DuplicateDetector
ImportacionCoordinator --> IDAssigner
ImportacionCoordinator --> BatchProcessor
ImportacionCoordinator --> ProgressTracker
ImportacionCoordinator --> RollbackManager
ImportacionCoordinator --> ReportGenerator
ImportacionCoordinator --> FallbackManager
ImportacionCoordinator --> AuditTrailManager
ImportacionCoordinator --> PersistenceManager
ImportacionCoordinator --> EventPublisher
ImportacionCoordinator --> SealingManager
ImportacionCoordinator --> CheckpointManager
ImportacionCoordinator --> ScriptValidator
ImportacionCoordinator --> ResolutionAssistant
ImportacionCoordinator --> ErrorManager
ImportacionCoordinator --> StatisticsCalculator
ImportacionCoordinator --> LegacyDataParser
ImportacionCoordinator --> JobSchedulerService
ImportacionCoordinator --> UMA03Integration
ImportacionCoordinator --> UMA04Integration
ImportacionCoordinator --> UMA05Integration

FileValidator --> LegacyDataParser
MappingConfigurator --> MapeoCamposRepository
DataTransformer --> ScriptValidator
DataTransformer --> TransformacionCustomRepository
DuplicateDetector --> UMA05Integration
DuplicateDetector --> FallbackManager
IDAssigner --> UMA04Integration
IDAssigner --> FallbackManager
BatchProcessor --> CheckpointManager
BatchProcessor --> PersistenceManager
RollbackManager --> PersistenceManager
RollbackManager --> AuditTrailManager
ReportGenerator --> StatisticsCalculator
FallbackManager --> JobSchedulerService
NotificationService --> SENASAClient
NotificationService --> StudBookClient
NotificationService --> NOTIFYClient
AuditTrailManager --> KIZUSHIClient
SealingManager --> KIZUSHIClient
CheckpointManager --> RedisClient
ScriptValidator --> Sandbox
UMA03Integration --> UMA03Client
UMA04Integration --> UMA04Client
UMA05Integration --> UMA05Client

PersistenceManager --> ImportacionRepository
PersistenceManager --> MapeoCamposRepository
PersistenceManager --> TransformacionCustomRepository
EventPublisher ..|> KafkaEventPublisher

@enduml
```

### 11.2. Tipos de Relaciones

| Relación | Tipo | Cardinalidad | Descripción |
|----------|------|--------------|-------------|
| **Importacion → ImportacionBatch** | Composición | 0..* | Una importación tiene múltiples lotes |
| **Importacion → ImportacionRegistro** | Composición | 0..* | Una importación tiene múltiples registros |
| **Importacion → ImportacionError** | Composición | 0..* | Una importación tiene múltiples errores |
| **Importacion → ImportacionLog** | Composición | 0..* | Una importación tiene múltiples logs |
| **Importacion → ImportacionReporte** | Composición | 0..* | Una importación tiene múltiples reportes |
| **Importacion → EquinoImportado** | Composición | 0..* | Una importación importa múltiples equinos |
| **Importacion → ArchivoImportacion** | Asociación | 1..1 | Una importación tiene un archivo |
| **Importacion → MapeoCampos** | Asociación | 1..1 | Una importación usa un mapeo |
| **Importacion → TransformacionCustom** | Asociación | 0..1 | Una importación puede usar transformación custom |
| **Importacion → ConfiguracionImportacion** | Asociación | 1..1 | Una importación tiene una configuración |
| **Importacion → ProgresoImportacion** | Asociación | 1..1 | Una importación tiene un progreso |
| **Importacion → EstadisticasImportacion** | Asociación | 1..1 | Una importación tiene estadísticas |
| **ImportacionBatch → CheckpointImportacion** | Asociación | 0..1 | Un lote puede tener un checkpoint |
| **ImportacionRegistro → RegistroLegacy** | Asociación | 1..1 | Un registro tiene datos legacy |
| **ImportacionRegistro → RegistroTransformado** | Asociación | 0..1 | Un registro puede tener datos transformados |
| **ImportacionRegistro → ResultadoValidacion** | Asociación | 0..1 | Un registro puede tener resultado de validación |
| **ImportacionRegistro → DuplicadoDetectado** | Asociación | 0..1 | Un registro puede tener duplicado detectado |
| **ImportacionRegistro → ResolucionDuplicado** | Asociación | 0..1 | Un registro puede tener resolución de duplicado |
| **ImportacionError → TipoError** | Asociación | 1..1 | Un error tiene un tipo |
| **ImportacionError → PrioridadError** | Asociación | 1..1 | Un error tiene una prioridad |
| **ImportacionLog → FirmaHibrida** | Asociación | 1..1 | Un log tiene una firma PQC |
| **ImportacionReporte → FirmaHibrida** | Asociación | 0..1 | Un reporte puede tener una firma PQC |
| **MapeoCampos → FormatoArchivoEnum** | Asociación | 1..1 | Un mapeo tiene un formato origen |
| **TransformacionCustom → JSONB** | Asociación | 1..1 | Una transformación tiene configuración de sandbox |
| **EquinoImportado → Equino** | Asociación | 1..1 | Un equino importado referencia un equino |

---

## 12. Invariantes y Reglas de Negocio en Código

### 12.1. Invariantes de Dominio

```typescript
// domain/invariants/uc07-invariants.ts
export class InvarianteUC07 {
  // INV-UC07-001: Archivo válido
  public static asegurarArchivoValido(archivo: ArchivoImportacion): void {
    if (!archivo.validar()) {
      throw new InvarianteVioladoError(`Archivo inválido: ${archivo.nombre}`);
    }
  }
  
  // INV-UC07-002: Mapeo completo
  public static asegurarMapeoCompleto(mapeo: MapeoCampos): void {
    if (!mapeo.esValido()) {
      throw new InvarianteVioladoError('Mapeo incompleto o inválido');
    }
  }
  
  // INV-UC07-003: Tamaño de lote válido
  public static asegurarTamañoLoteValido(configuracion: ConfiguracionImportacion): void {
    if (configuracion.tamañoLote <= 0 || configuracion.tamañoLote > 10000) {
      throw new InvarianteVioladoError(`Tamaño de lote inválido: ${configuracion.tamañoLote}`);
    }
  }
  
  // INV-UC07-004: Progreso consistente
  public static asegurarProgresoConsistente(progreso: ProgresoImportacion): void {
    if (progreso.registrosProcesados > progreso.totalRegistros) {
      throw new InvarianteVioladoError('Progreso inconsistente: procesados > total');
    }
  }
  
  // INV-UC07-005: Estadísticas consistentes
  public static asegurarEstadisticasConsistentes(estadisticas: EstadisticasImportacion, progreso: ProgresoImportacion): void {
    if (estadisticas.totalRegistros !== progreso.totalRegistros) {
      throw new InvarianteVioladoError('Estadísticas inconsistentes con progreso');
    }
  }
  
  // INV-UC07-006: Audit trail completo
  public static asegurarAuditTrailCompleto(logs: ImportacionLog[], operacionesRealizadas: number): void {
    if (logs.length < operacionesRealizadas) {
      throw new InvarianteVioladoError('Audit trail incompleto');
    }
  }
  
  // INV-UC07-007: Eventos sellados
  public static asegurarEventosSellados(logs: ImportacionLog[]): void {
    const sinFirmar = logs.filter(l => !l.firmaPQC || !l.firmaPQC.valida());
    if (sinFirmar.length > 0) {
      throw new InvarianteVioladoError('Todos los logs deben estar sellados con PQC');
    }
  }
  
  // INV-UC07-008: Datos legacy cifrados
  public static asegurarDatosLegacyCifrados(archivo: ArchivoImportacion): void {
    if (!archivo.esCifrado()) {
      throw new InvarianteVioladoError('Datos legacy deben estar cifrados');
    }
  }
  
  // INV-UC07-009: Job único por importación
  public static asegurarJobUnico(jobs: JobImportacion[]): void {
    const ejecutando = jobs.filter(j => j.estado === EstadoJob.Ejecutando);
    if (ejecutando.length > 1) {
      throw new InvarianteVioladoError('Solo un job puede estar ejecutándose a la vez');
    }
  }
  
  // INV-UC07-010: Checkpoint válido
  public static asegurarCheckpointValido(batches: ImportacionBatch[]): void {
    const invalidos = batches.filter(b => b.checkpoint && !b.checkpoint.validar());
    if (invalidos.length > 0) {
      throw new InvarianteVioladoError('Checkpoints inválidos detectados');
    }
  }
  
  // INV-UC07-011: Rollback atómico
  public static asegurarRollbackAtomico(transaccion: Transaction): void {
    // Se valida a nivel de BD con constraints
  }
  
  // INV-UC07-012: Tenant isolation
  public static asegurarTenantIsolation(importacion: Importacion, tenantId: UUID): void {
    if (importacion.tenantId !== tenantId) {
      throw new InvarianteVioladoError('Importación debe pertenecer al mismo tenant');
    }
  }
  
  // INV-UC07-013: Detección duplicados ejecutada
  public static asegurarDeteccionDuplicadosEjecutada(configuracion: ConfiguracionImportacion, registros: ImportacionRegistro[]): void {
    if (configuracion.detectarDuplicados) {
      const sinDeteccion = registros.filter(r => r.duplicadoDetectado === null && r.estado !== EstadoRegistro.Error);
      if (sinDeteccion.length > 0) {
        throw new InvarianteVioladoError('Todos los registros deben pasar por detección de duplicados');
      }
    }
  }
  
  // INV-UC07-014: IDs asignados
  public static asegurarIDsAsignados(configuracion: ConfiguracionImportacion, equinosImportados: EquinoImportado[]): void {
    if (configuracion.asignarIDs) {
      const sinIDs = equinosImportados.filter(e => !e.identificadoresAsignados || Object.keys(e.identificadoresAsignados).length === 0);
      if (sinIDs.length > 0) {
        throw new InvarianteVioladoError('Todos los equinos importados deben tener IDs asignados');
      }
    }
  }
  
  // INV-UC07-015: Notificaciones enviadas
  public static asegurarNotificacionesEnviadas(configuracion: ConfiguracionImportacion, notificacionesSENASA: NotificacionSENASA[]): void {
    if (configuracion.notificarSENASA) {
      const noEnviadas = notificacionesSENASA.filter(n => n.estado !== EstadoNotificacion.Confirmada);
      if (noEnviadas.length > 0) {
        throw new InvarianteVioladoError('Todas las notificaciones a SENASA deben estar confirmadas');
      }
    }
  }
  
  // INV-UC07-016: Reporte generado
  public static asegurarReporteGenerado(importacion: Importacion): void {
    if (importacion.estado === EstadoImportacion.Completada && importacion.reportes.length === 0) {
      throw new InvarianteVioladoError('Importación completada debe tener reporte');
    }
  }
  
  // INV-UC07-017: Logs completos
  public static asegurarLogsCompletos(logs: ImportacionLog[]): void {
    const incompletos = logs.filter(l => !l.actorDID || !l.accion);
    if (incompletos.length > 0) {
      throw new InvarianteVioladoError('Todos los logs deben tener actor y acción');
    }
  }
  
  // INV-UC07-018: Script custom validado
  public static asegurarScriptCustomValidado(transformacion: TransformacionCustom | null): void {
    if (transformacion && !transformacion.esValido()) {
      throw new InvarianteVioladoError('Script custom debe estar validado');
    }
  }
  
  // INV-UC07-019: Resolución duplicados completa
  public static asegurarResolucionDuplicadosCompleta(registros: ImportacionRegistro[]): void {
    const conDuplicadoSinResolver = registros.filter(r => r.duplicadoDetectado !== null && r.resolucionDuplicado === null);
    if (conDuplicadoSinResolver.length > 0) {
      throw new InvarianteVioladoError('Todos los duplicados deben estar resueltos');
    }
  }
  
  // INV-UC07-020: Fallbacks registrados
  public static asegurarFallbacksRegistrados(fallbacks: Fallback[]): void {
    const sinTipo = fallbacks.filter(f => !f.tipo || !f.fechaActivacion);
    if (sinTipo.length > 0) {
      throw new InvarianteVioladoError('Todos los fallbacks deben tener tipo y fecha de activación');
    }
  }
}
```

### 12.2. Reglas de Negocio Aplicadas

```typescript
// application/business-rules/uc07-business-rules.ts
export class ReglasNegocioUC07 {
  // BR-UC07-001: Importación masiva de equinos legacy
  public static async iniciarImportacionMasiva(
    archivo: ArchivoImportacion,
    mapeo: MapeoCampos,
    configuracion: ConfiguracionImportacion,
    importacionRepository: ImportacionRepository
  ): Promise<Result<Importacion, Error>> {
    // Validar invariantes
    InvarianteUC07.asegurarArchivoValido(archivo);
    InvarianteUC07.asegurarMapeoCompleto(mapeo);
    InvarianteUC07.asegurarTamañoLoteValido(configuracion);
    
    // Crear importación
    const importacion = Importacion.crear(archivo, mapeo, null, configuracion);
    if (importacion.isFailure) return Result.fail(importacion.error);
    
    await importacionRepository.save(importacion.value);
    
    return Result.ok(importacion.value);
  }
  
  // BR-UC07-002: Soporte multi-formato
  public static async parsearArchivo(
    archivo: ArchivoImportacion,
    parsers: Map<FormatoArchivoEnum, FileParser>
  ): Promise<Result<DatosParseados, Error>> {
    const parser = parsers.get(archivo.formato);
    if (!parser) {
      return Result.fail(new FormatoNoSoportadoError(archivo.formato));
    }
    
    return parser.parse(archivo);
  }
  
  // BR-UC07-003: Procesamiento asíncrono
  public static async procesarAsincronamente(
    importacion: Importacion,
    jobScheduler: JobSchedulerService
  ): Promise<Result<JobImportacion, Error>> {
    const job = JobImportacion.crear('procesar-importacion');
    if (job.isFailure) return Result.fail(job.error);
    
    await jobScheduler.schedule(job.value);
    
    return Result.ok(job.value);
  }
  
  // BR-UC07-004: Mapeo configurable
  public static async configurarMapeo(
    nombre: string,
    formato: FormatoArchivoEnum,
    mapeos: JSONB,
    mapeoRepository: MapeoCamposRepository
  ): Promise<Result<MapeoCampos, Error>> {
    const mapeo = MapeoCampos.crear(nombre, formato, mapeos);
    if (mapeo.isFailure) return Result.fail(mapeo.error);
    
    await mapeoRepository.save(mapeo.value);
    
    return Result.ok(mapeo.value);
  }
  
  // BR-UC07-005: Transformación de datos legacy
  public static async transformarDatos(
    datos: DatosParseados,
    mapeo: MapeoCampos,
    transformacion: TransformacionCustom | null,
    dataTransformer: DataTransformer
  ): Promise<Result<DatosTransformados, Error>> {
    return dataTransformer.transformData(datos, mapeo, transformacion || undefined);
  }
  
  // BR-UC07-006: Detección de duplicados en bulk
  public static async detectarDuplicadosBulk(
    importacion: Importacion,
    uma05Client: UMA05Client
  ): Promise<Result<DuplicadoDetectado[], Error>> {
    const duplicados: DuplicadoDetectado[] = [];
    
    for (const registro of importacion.registros) {
      const resultado = await uma05Client.detectarDuplicados(registro.datosTransformados);
      
      if (resultado.isFailure) {
        // Fallback a detección local
        const duplicadoLocal = await deteccionLocalService.detectar(registro.datosTransformados);
        if (duplicadoLocal.value) {
          duplicados.push(duplicadoLocal.value);
          await registro.marcarDuplicado(duplicadoLocal.value);
        }
      } else if (resultado.value.duplicadoDetectado) {
        duplicados.push(resultado.value.duplicado);
        await registro.marcarDuplicado(resultado.value.duplicado);
      }
    }
    
    // BR-UC07-019: Pausar si > 50% duplicados
    const porcentajeDuplicados = (duplicados.length / importacion.registros.length) * 100;
    if (porcentajeDuplicados > 50) {
      await importacion.pausarImportacion();
    }
    
    return Result.ok(duplicados);
  }
  
  // BR-UC07-007: Asignación automática de IDs en bulk
  public static async asignarIDsBulk(
    importacion: Importacion,
    uma04Client: UMA04Client
  ): Promise<Result<EquinoImportado[], Error>> {
    const equinosImportados: EquinoImportado[] = [];
    
    for (const registro of importacion.registros) {
      if (registro.estado !== EstadoRegistro.Transformado) continue;
      
      try {
        const resultado = await uma04Client.asignarIDs(registro.datosTransformados);
        
        if (resultado.isFailure) {
          // BR-UC07-016: Fallback a asignación local
          const idsLocales = await asignacionLocalService.asignar(registro.datosTransformados);
          const equinoImportado = await EquinoImportado.crear(
            importacion.id,
            registro.id,
            idsLocales.equinoId
          );
          if (equinoImportado.isFailure) continue;
          
          await equinoImportado.value.asignarIdentificadores(idsLocales.identificadores);
          equinosImportados.push(equinoImportado.value);
        } else {
          const equinoImportado = await EquinoImportado.crear(
            importacion.id,
            registro.id,
            resultado.value.equinoId
          );
          if (equinoImportado.isFailure) continue;
          
          await equinoImportado.value.asignarIdentificadores(resultado.value.identificadores);
          equinosImportados.push(equinoImportado.value);
        }
      } catch (error) {
        // Log error y continuar
        await importacion.logError(new ImportacionError(
          importacion.id,
          registro.id,
          null,
          TipoError.Persistencia,
          PrioridadError.Alto,
          error.message,
          {}
        ));
      }
    }
    
    return Result.ok(equinosImportados);
  }
  
  // BR-UC07-008: Rollback transaccional completo
  public static async ejecutarRollback(
    importacion: Importacion,
    importacionRepository: ImportacionRepository
  ): Promise<Result<void, Error>> {
    return importacionRepository.executeTransaction(async (tx) => {
      // Rollback de equinos importados
      for (const equino of importacion.equinosImportados) {
        await equinoRepository.softDelete(equino.equinoId, tx);
      }
      
      // Rollback de registros
      for (const registro of importacion.registros) {
        registro.estado = EstadoRegistro.Omitido;
        await importacionRepository.saveRegistro(registro, tx);
      }
      
      // Rollback de lotes
      for (const batch of importacion.batches) {
        batch.estado = EstadoBatch.Fallido;
        await importacionRepository.saveBatch(batch, tx);
      }
      
      // Actualizar estado de importación
      importacion.estado = EstadoImportacion.Rollback;
      await importacionRepository.save(importacion, tx);
      
      // Log rollback
      const log = ImportacionLog.crear(
        importacion.id,
        'did:hayate:system',
        'RollbackEjecutado',
        importacion.id
      );
      if (log.isFailure) return Result.fail(log.error);
      
      await importacionRepository.saveLog(log.value, tx);
      
      return Result.ok(undefined);
    });
  }
  
  // BR-UC07-009: Modo dry-run
  public static async ejecutarDryRun(
    archivo: ArchivoImportacion,
    mapeo: MapeoCampos,
    configuracion: ConfiguracionImportacion,
    dataTransformer: DataTransformer,
    dataValidator: DataValidator,
    duplicateDetector: DuplicateDetector
  ): Promise<Result<ImportacionReporte, Error>> {
    // Parsear archivo
    const parseResult = await dataTransformer.parseFile(archivo);
    if (parseResult.isFailure) return Result.fail(parseResult.error);
    
    // Transformar datos
    const transformResult = await dataTransformer.transformData(parseResult.value, mapeo, null);
    if (transformResult.isFailure) return Result.fail(transformResult.error);
    
    // Validar datos
    const validarResult = await dataValidator.validateData(transformResult.value);
    if (validarResult.isFailure) return Result.fail(validarResult.error);
    
    // Detectar duplicados
    const duplicadosResult = await duplicateDetector.detectDuplicates(transformResult.value);
    if (duplicadosResult.isFailure) return Result.fail(duplicadosResult.error);
    
    // Generar reporte de simulación
    const reporte = ImportacionReporte.crear(
      uuidv4(), // importacionId
      'Simulación de Importación',
      {
        totalRegistros: transformResult.value.length,
        registrosValidos: transformResult.value.filter(d => validarResult.value.esValido()).length,
        registrosInvalidos: transformResult.value.filter(d => !validarResult.value.esValido()).length,
        duplicados: duplicadosResult.value.length,
        errores: validarResult.value.errores,
        advertencias: validarResult.value.advertencias,
      }
    );
    
    if (reporte.isFailure) return Result.fail(reporte.error);
    
    return Result.ok(reporte.value);
  }
  
  // BR-UC07-010: Transformación custom
  public static async aplicarTransformacionCustom(
    registro: ImportacionRegistro,
    transformacion: TransformacionCustom
  ): Promise<Result<RegistroTransformado, Error>> {
    // Validar script en sandbox
    const validacion = await transformacion.validarEnSandbox();
    if (validacion.isFailure) return Result.fail(validacion.error);
    
    // Ejecutar script
    const resultado = await transformacion.ejecutar(registro.datosLegacy.datosOriginales);
    if (resultado.isFailure) return Result.fail(resultado.error);
    
    // Crear registro transformado
    const registroTransformado = RegistroTransformado.crear(
      resultado.value,
      registro.datosLegacy.formato,
      transformacion.id
    );
    
    return Result.ok(registroTransformado);
  }
  
  // BR-UC07-011: Resolución asistida de inconsistencias
  public static async resolverInconsistenciasAsistidas(
    registro: ImportacionRegistro,
    sugerencias: SugerenciaResolucion[]
  ): Promise<Result<ResolucionDuplicado, Error>> {
    // Aplicar sugerencia con mayor score
    const mejorSugerencia = sugerencias.sort((a, b) => b.score - a.score)[0];
    
    if (!mejorSugerencia) {
      return Result.fail(new SugerenciaNoEncontradaError());
    }
    
    // Crear resolución
    const resolucion = ResolucionDuplicado.crear(
      mejorSugerencia.tipo,
      mejorSugerencia.equinoMantenerId,
      mejorSugerencia.equinoDescartarId,
      mejorSugerencia.justificacion
    );
    
    if (resolucion.isFailure) return Result.fail(resolucion.error);
    
    // Aplicar resolución
    await registro.resolverDuplicado(resolucion.value);
    
    return Result.ok(resolucion.value);
  }
  
  // BR-UC07-012: Logs detallados con estadísticas
  public static async generarLogsDetallados(
    importacion: Importacion,
    auditTrailManager: AuditTrailManager
  ): Promise<Result<void, Error>> {
    // Log de inicio
    await auditTrailManager.logAuditEntry(
      'did:hayate:system',
      'ImportacionIniciada',
      importacion.id
    );
    
    // Log de cada lote procesado
    for (const batch of importacion.batches) {
      await auditTrailManager.logAuditEntry(
        'did:hayate:system',
        'LoteProcesado',
        batch.id
      );
    }
    
    // Log de cada registro procesado
    for (const registro of importacion.registros) {
      await auditTrailManager.logAuditEntry(
        'did:hayate:system',
        'RegistroProcesado',
        registro.id
      );
    }
    
    // Log de errores
    for (const error of importacion.errores) {
      await auditTrailManager.logAuditEntry(
        'did:hayate:system',
        'ErrorDetectado',
        error.id
      );
    }
    
    // Log de finalización
    await auditTrailManager.logAuditEntry(
      'did:hayate:system',
      'ImportacionCompletada',
      importacion.id
    );
    
    return Result.ok(undefined);
  }
  
  // BR-UC07-013: Integración bidireccional con UMA-03
  public static async integrarConUMA03(
    importacion: Importacion,
    uma03Client: UMA03Client
  ): Promise<Result<void, Error>> {
    // Marcar equinos para regularización
    for (const equino of importacion.equinosImportados) {
      await equino.marcarParaRegularizacion();
    }
    
    // Enviar solicitud de regularización
    const resultado = await uma03Client.regularizarEquinos(importacion.equinosImportados);
    
    if (resultado.isFailure) {
      // Bufferizar para reintento
      await bufferService.buffer(importacion.equinosImportados);
      return Result.fail(resultado.error);
    }
    
    // Marcar como regularizados
    for (const equino of importacion.equinosImportados) {
      await equino.completarRegularizacion();
    }
    
    return Result.ok(undefined);
  }
  
  // BR-UC07-014: Integración bidireccional con UMA-04
  public static async integrarConUMA04(
    importacion: Importacion,
    uma04Client: UMA04Client
  ): Promise<Result<void, Error>> {
    // Asignar IDs
    const resultado = await uma04Client.assignIDsBulk(importacion.registros);
    
    if (resultado.isFailure) {
      // Fallback a asignación local
      const fallbackResult = await asignacionLocalService.asignarBulk(importacion.registros);
      if (fallbackResult.isFailure) return Result.fail(fallbackResult.error);
      
      // Marcar para sincronización posterior
      for (const equino of fallbackResult.value) {
        await equino.marcarParaSincronizacion();
      }
      
      return Result.ok(undefined);
    }
    
    // Asignar IDs a equinos importados
    for (let i = 0; i < importacion.equinosImportados.length; i++) {
      await importacion.equinosImportados[i].asignarIdentificadores(resultado.value[i].identificadoresAsignados);
    }
    
    return Result.ok(undefined);
  }
  
  // BR-UC07-015: Integración bidireccional con UMA-05
  public static async integrarConUMA05(
    importacion: Importacion,
    uma05Client: UMA05Client
  ): Promise<Result<void, Error>> {
    // Detectar duplicados
    const resultado = await uma05Client.detectarDuplicadosBulk(importacion.registros);
    
    if (resultado.isFailure) {
      // Fallback a detección local
      const fallbackResult = await deteccionLocalService.detectarBulk(importacion.registros);
      if (fallbackResult.isFailure) return Result.fail(fallbackResult.error);
      
      // Marcar duplicados
      for (const duplicado of fallbackResult.value) {
        const registro = importacion.registros.find(r => r.id === duplicado.registroId);
        if (registro) {
          await registro.marcarDuplicado(duplicado);
        }
      }
      
      return Result.ok(undefined);
    }
    
    // Marcar duplicados
    for (const duplicado of resultado.value) {
      const registro = importacion.registros.find(r => r.id === duplicado.registroId);
      if (registro) {
        await registro.marcarDuplicado(duplicado);
      }
    }
    
    return Result.ok(undefined);
  }
  
  // BR-UC07-016: Fallback a asignación local
  public static async fallbackAsignacionLocal(
    registros: ImportacionRegistro[]
  ): Promise<Result<EquinoImportado[], Error>> {
    const equinosImportados: EquinoImportado[] = [];
    
    for (const registro of registros) {
      const idsLocales = await asignacionLocalService.asignar(registro.datosTransformados);
      const equinoImportado = await EquinoImportado.crear(
        registro.importacionId,
        registro.id,
        idsLocales.equinoId
      );
      if (equinoImportado.isFailure) continue;
      
      await equinoImportado.value.asignarIdentificadores(idsLocales.identificadores);
      equinosImportados.push(equinoImportado.value);
    }
    
    return Result.ok(equinosImportados);
  }
  
  // BR-UC07-017: Fallback a detección local
  public static async fallbackDeteccionLocal(
    registros: ImportacionRegistro[]
  ): Promise<Result<DuplicadoDetectado[], Error>> {
    const duplicados: DuplicadoDetectado[] = [];
    
    for (const registro of registros) {
      const duplicadoLocal = await deteccionLocalService.detectar(registro.datosTransformados);
      if (duplicadoLocal.value) {
        duplicados.push(duplicadoLocal.value);
      }
    }
    
    return Result.ok(duplicados);
  }
  
  // BR-UC07-018: Fallback a notificación diferida
  public static async fallbackNotificacionDiferida(
    importacion: Importacion,
    jobScheduler: JobSchedulerService
  ): Promise<Result<void, Error>> {
    // Programar reintentos con exponential backoff
    const reintentos = [
      { delay: 60 * 1000, intento: 1 }, // 1 minuto
      { delay: 5 * 60 * 1000, intento: 2 }, // 5 minutos
      { delay: 15 * 60 * 1000, intento: 3 }, // 15 minutos
      { delay: 60 * 60 * 1000, intento: 4 }, // 1 hora
      { delay: 6 * 60 * 60 * 1000, intento: 5 }, // 6 horas
    ];
    
    for (const reintento of reintentos) {
      await jobScheduler.scheduleRetryJob(
        `reintentar-notificacion-senasa-${importacion.id}-${reintento.intento}`,
        { importacionId: importacion.id, intento: reintento.intento },
        reintento.delay
      );
    }
    
    return Result.ok(undefined);
  }
  
  // BR-UC07-019: Pausar importación si > 50% duplicados
  public static async pausarSiAltaTasaDuplicados(
    importacion: Importacion,
    duplicados: DuplicadoDetectado[]
  ): Promise<Result<void, Error>> {
    const porcentajeDuplicados = (duplicados.length / importacion.registros.length) * 100;
    
    if (porcentajeDuplicados > 50) {
      await importacion.pausarImportacion();
    }
    
    return Result.ok(undefined);
  }
  
  // BR-UC07-020: Checkpointing para recovery
  public static async guardarCheckpoint(
    batch: ImportacionBatch,
    checkpointManager: CheckpointManager
  ): Promise<Result<void, Error>> {
    const checkpoint = CheckpointImportacion.crear(
      batch.id,
      batch.ultimoRegistroProcesado,
      batch.toJSON()
    );
    
    if (checkpoint.isFailure) return Result.fail(checkpoint.error);
    
    await checkpointManager.saveCheckpoint(checkpoint.value);
    
    return Result.ok(undefined);
  }
  
  // BR-UC07-021: Protección especial de datos legacy
  public static async protegerDatosLegacy(
    archivo: ArchivoImportacion,
    encryptionService: EncryptionService
  ): Promise<Result<void, Error>> {
    // Cifrar datos legacy con AES-256-GCM
    const encryptedData = await encryptionService.encrypt(archivo.datos);
    if (encryptedData.isFailure) return Result.fail(encryptedData.error);
    
    archivo.datos = encryptedData.value;
    archivo.cifrado = true;
    
    return Result.ok(undefined);
  }
}
```

---

## 13. Ejemplos de Uso (Code Samples)

### 13.1. Ejemplo 1: Importación Completa desde CSV

```typescript
// examples/importacion-completa-csv.ts
import { Importacion } from '../domain/entities/importacion.entity';
import { ArchivoImportacion } from '../domain/value-objects/archivo-importacion.vo';
import { MapeoCampos } from '../domain/entities/mapeo-campos.entity';
import { ConfiguracionImportacion } from '../domain/value-objects/configuracion-importacion.vo';
import { ImportacionCoordinator } from '../application/services/importacion-coordinator.service';

async function ejemploImportacionCompletaCSV() {
  // 1. Crear archivo importación
  const archivo = ArchivoImportacion.crear(
    'equinos_legacy.csv',
    FormatoArchivoEnum.CSV,
    524288000, // 500MB
    'abc123def456...'
  );
  
  if (archivo.isFailure) {
    console.error('Error:', archivo.error.message);
    return;
  }
  
  // 2. Crear mapeo de campos
  const mapeo = MapeoCampos.crear(
    'Mapeo CSV Legacy',
    FormatoArchivoEnum.CSV,
    {
      nombre: 'name',
      fecha_nacimiento: 'birth_date',
      sexo: 'gender',
      raza: 'breed',
      microchip: 'chip_number',
      ueln: 'ueln',
      madre: 'dam_name',
      padre: 'sire_name',
    }
  );
  
  if (mapeo.isFailure) {
    console.error('Error:', mapeo.error.message);
    return;
  }
  
  // 3. Crear configuración
  const configuracion = ConfiguracionImportacion.crear(ModoImportacion.Completo);
  if (configuracion.isFailure) {
    console.error('Error:', configuracion.error.message);
    return;
  }
  
  configuracion.value.tamañoLote = 1000;
  configuracion.value.detectarDuplicados = true;
  configuracion.value.asignarIDs = true;
  configuracion.value.notificarSENASA = true;
  configuracion.value.notificarStudBooks = true;
  configuracion.value.rollbackEnErrorCritico = true;
  configuracion.value.maxReintentos = 3;
  
  // 4. Crear importación
  const importacion = Importacion.crear(
    archivo.value,
    mapeo.value,
    null, // Sin transformación custom
    configuracion.value
  );
  
  if (importacion.isFailure) {
    console.error('Error:', importacion.error.message);
    return;
  }
  
  // 5. Iniciar importación
  const coordinator = container.get<ImportacionCoordinator>('ImportacionCoordinator');
  const actor = new ActorContext('did:hayate:dms-789', 'tenant-123-uuid', 'token');
  
  const command = new IniciarImportacionCommand(
    archivo.value,
    mapeo.value.id,
    null,
    configuracion.value,
    ModoImportacion.Completo
  );
  
  const resultado = await coordinator.iniciarImportacion(command, actor);
  
  if (resultado.isFailure) {
    console.error('Error:', resultado.error.message);
    return;
  }
  
  console.log('Importación iniciada:', resultado.value.id);
  console.log('Job ID:', resultado.value.jobId);
}
```

### 13.2. Ejemplo 2: Importación con Transformación Custom

```typescript
// examples/importacion-transformacion-custom.ts
import { TransformacionCustom } from '../domain/entities/transformacion-custom.entity';
import { ImportacionCoordinator } from '../application/services/importacion-coordinator.service';

async function ejemploImportacionTransformacionCustom() {
  // 1. Crear script custom
  const script = `
    function transform(data) {
      // Convertir fecha de formato legacy a ISO
      data.fecha_nacimiento = convertirFecha(data.birth_date);
      
      // Normalizar nombre de raza
      data.raza = normalizarRaza(data.breed);
      
      // Calcular edad
      data.edad = calcularEdad(data.fecha_nacimiento);
      
      return data;
    }
  `;
  
  const transformacion = TransformacionCustom.crear(
    'Transformación Legacy a HAYATE',
    script,
    'JavaScript'
  );
  
  if (transformacion.isFailure) {
    console.error('Error:', transformacion.error.message);
    return;
  }
  
  // 2. Validar en sandbox
  const validacion = await transformacion.value.validarEnSandbox();
  if (validacion.isFailure) {
    console.error('Error de validación:', validacion.error.message);
    return;
  }
  
  // 3. Iniciar importación con transformación custom
  const coordinator = container.get<ImportacionCoordinator>('ImportacionCoordinator');
  const actor = new ActorContext('did:hayate:dms-789', 'tenant-123-uuid', 'token');
  
  const command = new IniciarImportacionCommand(
    archivo.value,
    mapeo.value.id,
    transformacion.value.id,
    configuracion.value,
    ModoImportacion.Completo
  );
  
  const resultado = await coordinator.iniciarImportacion(command, actor);
  
  if (resultado.isFailure) {
    console.error('Error:', resultado.error.message);
    return;
  }
  
  console.log('Importación con transformación custom iniciada:', resultado.value.id);
}
```

### 13.3. Ejemplo 3: Fallback a Detección Local cuando UMA-05 no está Disponible

```typescript
// examples/fallback-deteccion-local.ts
import { Importacion } from '../domain/entities/importacion.entity';
import { DuplicateDetector } from '../application/services/duplicate-detector.service';

async function ejemploFallbackDeteccionLocal() {
  // 1. Cargar importación
  const importacion = await Importacion.load('importacion-uuid', importacionRepository);
  
  // 2. Intentar detectar duplicados con UMA-05
  const dupDet = container.get<DuplicateDetector>('DuplicateDetector');
  
  const resultado = await dupDet.detectDuplicates(importacion.value.registros.map(r => r.datosTransformados));
  
  if (resultado.isFailure) {
    console.warn('UMA-05 no disponible, activando fallback');
    
    // 3. Fallback a detección local
    const duplicadosLocales = await dupDet.detectDuplicatesLocal(importacion.value.registros.map(r => r.datosTransformados));
    
    for (const duplicado of duplicadosLocales.value) {
      const registro = importacion.value.registros.find(r => r.id === duplicado.registroId);
      if (registro) {
        await registro.marcarDuplicado(duplicado);
      }
    }
    
    console.log('Detección local completada:', duplicadosLocales.value.length, 'duplicados encontrados');
  } else {
    console.log('Detección con UMA-05 completada:', resultado.value.length, 'duplicados encontrados');
  }
}
```

### 13.4. Ejemplo 4: Rollback Transaccional Completo

```typescript
// examples/rollback-transaccional.ts
import { Importacion } from '../domain/entities/importacion.entity';
import { RollbackManager } from '../application/services/rollback-manager.service';

async function ejemploRollbackTransaccional() {
  // 1. Cargar importación
  const importacion = await Importacion.load('importacion-uuid', importacionRepository);
  
  // 2. Detectar error crítico
  const errorCritico = importacion.value.errores.find(e => e.esCritico());
  
  if (errorCritico && importacion.value.configuracion.rollbackEnErrorCritico) {
    console.warn('Error crítico detectado, ejecutando rollback');
    
    // 3. Ejecutar rollback
    const rollbackMgr = container.get<RollbackManager>('RollbackManager');
    const resultado = await rollbackMgr.executeRollback(importacion.value.id);
    
    if (resultado.isFailure) {
      console.error('Error en rollback:', resultado.error.message);
      return;
    }
    
    console.log('Rollback completado exitosamente');
    console.log('Importación en estado:', importacion.value.estado);
  }
}
```

### 13.5. Ejemplo 5: Modo Dry-Run (Prueba sin Persistir)

```typescript
// examples/dry-run.ts
import { ImportacionCoordinator } from '../application/services/importacion-coordinator.service';

async function ejemploDryRun() {
  // 1. Crear command de dry-run
  const coordinator = container.get<ImportacionCoordinator>('ImportacionCoordinator');
  const actor = new ActorContext('did:hayate:dms-789', 'tenant-123-uuid', 'token');
  
  const command = new DryRunCommand(
    archivo.value,
    mapeo.value.id,
    null,
    configuracion.value
  );
  
  // 2. Ejecutar dry-run
  const resultado = await coordinator.ejecutarDryRun(command, actor);
  
  if (resultado.isFailure) {
    console.error('Error:', resultado.error.message);
    return;
  }
  
  console.log('Dry-run completado');
  console.log('Total registros:', resultado.value.estadisticas.total);
  console.log('Exitosos:', resultado.value.estadisticas.exitosos);
  console.log('Fallidos:', resultado.value.estadisticas.fallidos);
  console.log('Duplicados:', resultado.value.estadisticas.duplicados);
  console.log('Errores:', resultado.value.errores);
  console.log('Advertencias:', resultado.value.advertencias);
}
```

### 13.6. Ejemplo 6: Importación Incremental

```typescript
// examples/importacion-incremental.ts
import { ImportacionCoordinator } from '../application/services/importacion-coordinator.service';

async function ejemploImportacionIncremental() {
  // 1. Crear command de importación incremental
  const coordinator = container.get<ImportacionCoordinator>('ImportacionCoordinator');
  const actor = new ActorContext('did:hayate:dms-789', 'tenant-123-uuid', 'token');
  
  const configuracionIncremental = ConfiguracionImportacion.crear(ModoImportacion.Incremental);
  if (configuracionIncremental.isFailure) {
    console.error('Error:', configuracionIncremental.error.message);
    return;
  }
  
  configuracionIncremental.value.marcaTiempo = new Date('2026-01-01'); // Solo registros posteriores a esta fecha
  
  const command = new IniciarImportacionCommand(
    archivo.value,
    mapeo.value.id,
    null,
    configuracionIncremental.value,
    ModoImportacion.Incremental
  );
  
  // 2. Ejecutar importación incremental
  const resultado = await coordinator.iniciarImportacion(command, actor);
  
  if (resultado.isFailure) {
    console.error('Error:', resultado.error.message);
    return;
  }
  
  console.log('Importación incremental iniciada:', resultado.value.id);
  console.log('Job ID:', resultado.value.jobId);
}
```

### 13.7. Ejemplo 7: Integración Bidireccional con UMA-03, UMA-04, UMA-05

```typescript
// examples/integracion-bidireccional.ts
import { Importacion } from '../domain/entities/importacion.entity';
import { UMA03Integration } from '../application/services/uma03-integration.service';
import { UMA04Integration } from '../application/services/uma04-integration.service';
import { UMA05Integration } from '../application/services/uma05-integration.service';

async function ejemploIntegracionBidireccional() {
  // 1. Cargar importación
  const importacion = await Importacion.load('importacion-uuid', importacionRepository);
  
  // 2. Integración con UMA-05 (detección de duplicados)
  const uma05Int = container.get<UMA05Integration>('UMA05Integration');
  const duplicados = await uma05Int.detectDuplicates(importacion.value.registros.map(r => r.datosTransformados));
  
  if (duplicados.isFailure) {
    console.error('Error en UMA-05:', duplicados.error.message);
  } else {
    console.log('Duplicados detectados:', duplicados.value.length);
  }
  
  // 3. Integración con UMA-04 (asignación de IDs)
  const uma04Int = container.get<UMA04Integration>('UMA04Integration');
  const equinosImportados = await uma04Int.assignIDsBulk(importacion.value.registros.map(r => r.datosTransformados));
  
  if (equinosImportados.isFailure) {
    console.error('Error en UMA-04:', equinosImportados.error.message);
  } else {
    console.log('Equinos importados:', equinosImportados.value.length);
  }
  
  // 4. Integración con UMA-03 (regularización posterior)
  const uma03Int = container.get<UMA03Integration>('UMA03Integration');
  for (const equino of equinosImportados.value) {
    await equino.marcarParaRegularizacion();
    await uma03Int.regularizeEquinos([equino]);
  }
  
  console.log('Regularización posterior programada');
  
  // 5. Emitir eventos para otros UCs
  importacion.value.addEvent(new ImportacionCompletada({
    importacionId: importacion.value.id,
    estadisticas: importacion.value.estadisticas,
    timestamp: new Date(),
  }));
  
  await importacionRepository.save(importacion.value);
}
```

### 13.8. Ejemplo 8: Protección Especial de Datos Legacy (GDPR Art. 25)

```typescript
// examples/proteccion-datos-legacy.ts
import { ArchivoImportacion } from '../domain/value-objects/archivo-importacion.vo';
import { EncryptionService } from '../application/services/encryption.service';

async function ejemploProteccionDatosLegacy() {
  // 1. Cargar archivo importación
  const archivo = await ArchivoImportacion.load('archivo-uuid', archivoRepository);
  
  // 2. Cifrar datos legacy con AES-256-GCM
  const encryptionService = container.get<EncryptionService>('EncryptionService');
  const encryptedData = await encryptionService.encrypt(archivo.value.datos);
  
  if (encryptedData.isFailure) {
    console.error('Error cifrando datos:', encryptedData.error.message);
    return;
  }
  
  archivo.value.datos = encryptedData.value;
  archivo.value.cifrado = true;
  
  // 3. Guardar archivo cifrado
  await archivoRepository.save(archivo.value);
  
  // 4. Crear audit entry específico para datos legacy
  const auditEntry = ImportacionLog.crear(
    archivo.value.importacionId,
    'did:hayate:dms-789',
    'DatosLegacyCifrados',
    archivo.value.id
  );
  
  if (auditEntry.isFailure) {
    console.error('Error:', auditEntry.error.message);
    return;
  }
  
  // 5. Firmar audit entry con PQC
  auditEntry.value.firmaPQC = await kizushiClient.signWithPQC(auditEntry.value);
  
  // 6. Guardar audit entry
  await auditRepository.save(auditEntry.value);
  
  console.log('Datos legacy protegidos:', archivo.value.id);
  console.log('Cifrado: AES-256-GCM');
  console.log('Audit entry firmado con PQC');
}
```

---

## 14. Consideraciones de Persistencia

### 14.1. Estrategia de Persistencia

**Event Sourcing + CQRS:**

- **Command Side**: Importacion aggregate con event sourcing
- **Query Side**: Read models optimizados para queries
- **Event Store**: KIZUSHI WORM con PQC + LTV

### 14.2. Mapeo Objeto-Relacional

| Entidad/VO | Tabla PostgreSQL | Estrategia |
|------------|------------------|------------|
| **Importacion** | `uma.importaciones` | Aggregate root table |
| **ImportacionBatch** | `uma.importacion_batches` | Entity table |
| **ImportacionRegistro** | `uma.importacion_registros` | Entity table |
| **ImportacionError** | `uma.importacion_errores` | Entity table |
| **ImportacionLog** | `uma.importacion_logs` | Entity table (append-only) |
| **ImportacionReporte** | `uma.importacion_reportes` | Entity table |
| **MapeoCampos** | `uma.mapeo_campos` | Entity table |
| **TransformacionCustom** | `uma.transformaciones_custom` | Entity table |
| **EquinoImportado** | `uma.equinos_importados` | Entity table |
| **ArchivoImportacion** | Embedded en `importaciones.archivo` | Value object column |
| **FormatoArchivo** | Embedded en `importaciones.archivo_formato` | Value object column |
| **ProgresoImportacion** | Embedded en `importaciones.progreso` | Value object column |
| **EstadisticasImportacion** | Embedded en `importaciones.estadisticas` | Value object column |
| **ConfiguracionImportacion** | Embedded en `importaciones.configuracion` | Value object column |
| **ResultadoValidacion** | Embedded en `importacion_registros.resultado_validacion` | Value object column |
| **RegistroLegacy** | Embedded en `importacion_registros.datos_legacy` | Value object column |
| **RegistroTransformado** | Embedded en `importacion_registros.datos_transformados` | Value object column |
| **DuplicadoDetectado** | Embedded en `importacion_registros.duplicado_detectado` | Value object column |
| **ResolucionDuplicado** | Embedded en `importacion_registros.resolucion_duplicado` | Value object column |
| **JobImportacion** | Embedded en `importaciones.job` | Value object column |
| **CheckpointImportacion** | Embedded en `importacion_batches.checkpoint` | Value object column |
| **AuditEntry** | `uma.audit_entries` | Value object table |
| **FirmaHibrida** | Embedded en `importacion_logs.firma_pqc` | Value object column |

### 14.3. Optimizaciones de Performance

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Connection pooling** | -50% overhead | PgBouncer con 20 conexiones |
| **Prepared statements** | -20% latencia | Queries parametrizadas |
| **Index optimization** | -80% query time | Índices B-Tree en importacion_id, batch_id, registro_id |
| **Batch inserts** | -40% latencia | Múltiples INSERTs en una query |
| **Optimistic locking** | -70% contention | Campo `version` con check atómico |
| **Append-only triggers** | -5% overhead | Triggers optimizados para insert-only |
| **Soft delete filtering** | -30% query time | Partial index `WHERE deleted_at IS NULL` |
| **Partitioning by tenant** | -50% query time | Particionado por tenant_id |

### 14.4. Schema de Base de Datos

```sql
-- Schema completo para UC07
-- Ver documento 10_UC_Specific_Data_Model.md para detalles completos

-- Tablas principales:
-- - uma.importaciones (con optimistic locking)
-- - uma.importacion_batches
-- - uma.importacion_registros
-- - uma.importacion_errores
-- - uma.importacion_logs (append-only)
-- - uma.importacion_reportes
-- - uma.mapeo_campos
-- - uma.transformaciones_custom
-- - uma.equinos_importados
-- - uma.audit_entries (append-only)

-- Índices críticos:
CREATE UNIQUE INDEX idx_importaciones_archivo_checksum 
    ON uma.importaciones(archivo->>'checksum') 
    WHERE deleted_at IS NULL;
CREATE INDEX idx_importaciones_tenant ON uma.importaciones(tenant_id);
CREATE INDEX idx_importaciones_estado ON uma.importaciones(estado);
CREATE INDEX idx_batches_importacion ON uma.importacion_batches(importacion_id);
CREATE INDEX idx_registros_importacion ON uma.importacion_registros(importacion_id);
CREATE INDEX idx_errores_importacion ON uma.importacion_errores(importacion_id);
CREATE INDEX idx_logs_importacion ON uma.importacion_logs(importacion_id);
CREATE INDEX idx_reportes_importacion ON uma.importacion_reportes(importacion_id);
CREATE INDEX idx_mapeo_tenant ON uma.mapeo_campos(tenant_id);
CREATE INDEX idx_transformacion_tenant ON uma.transformaciones_custom(tenant_id);
CREATE INDEX idx_equinos_importados_importacion ON uma.equinos_importados(importacion_id);

-- Triggers append-only:
CREATE TRIGGER importacion_logs_no_update
    BEFORE UPDATE ON uma.importacion_logs
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_importacion_logs_update();

CREATE TRIGGER importacion_logs_no_delete
    BEFORE DELETE ON uma.importacion_logs
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_importacion_logs_update();

-- Triggers de cifrado:
CREATE TRIGGER importaciones_cifrar_datos_legacy
    BEFORE INSERT OR UPDATE OF archivo ON uma.importaciones
    FOR EACH ROW
    EXECUTE FUNCTION uma.cifrar_datos_legacy();

-- Row Level Security:
ALTER TABLE uma.importaciones ENABLE ROW LEVEL SECURITY;
CREATE POLICY importaciones_tenant_isolation ON uma.importaciones
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.importacion_batches ENABLE ROW LEVEL SECURITY;
CREATE POLICY batches_tenant_isolation ON uma.importacion_batches
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.importacion_registros ENABLE ROW LEVEL SECURITY;
CREATE POLICY registros_tenant_isolation ON uma.importacion_registros
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.importacion_errores ENABLE ROW LEVEL SECURITY;
CREATE POLICY errores_tenant_isolation ON uma.importacion_errores
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.importacion_logs ENABLE ROW LEVEL SECURITY;
CREATE POLICY logs_tenant_isolation ON uma.importacion_logs
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.importacion_reportes ENABLE ROW LEVEL SECURITY;
CREATE POLICY reportes_tenant_isolation ON uma.importacion_reportes
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.mapeo_campos ENABLE ROW LEVEL SECURITY;
CREATE POLICY mapeo_tenant_isolation ON uma.mapeo_campos
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.transformaciones_custom ENABLE ROW LEVEL SECURITY;
CREATE POLICY transformacion_tenant_isolation ON uma.transformaciones_custom
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.equinos_importados ENABLE ROW LEVEL SECURITY;
CREATE POLICY equinos_importados_tenant_isolation ON uma.equinos_importados
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);
```

---

## 15. Consideraciones de Seguridad y Privacidad

### 15.1. Seguridad por Capa

| Capa | Controles de Seguridad |
|------|----------------------|
| **Domain** | Invariantes, validación de VOs, encapsulación |
| **Application** | Autenticación, autorización, validación de input, mass assignment prevention |
| **Infrastructure** | Cifrado en reposo, mTLS, secret management, append-only triggers |
| **Interface** | Rate limiting, WAF, input sanitization |

### 15.2. Privacidad por Capa

| Capa | Controles de Privacidad |
|------|------------------------|
| **Domain** | ResultadoValidacion con PII, Publication Firewall |
| **Application** | Consent validation, data minimization, PII masking |
| **Infrastructure** | PII encryption at rest, audit trail inmutable |
| **Interface** | Publication Firewall, ZKP para datos legacy |

### 15.3. Controles Criptográficos

| Control | Implementación | Clase |
|---------|----------------|-------|
| **Firma PQC** | Ed25519 + ML-DSA-65 | FirmaHibrida VO |
| **Hash de integridad** | SHA-512 | ImportacionLog.hashSHA512 |
| **Cifrado en reposo** | AES-256-GCM | PostgreSQL TDE |
| **Cifrado en tránsito** | TLS 1.3 + mTLS | Infrastructure clients |
| **LTV Archive** | RFC 3126 | ImportacionLog |
| **Timestamp** | RFC 3161 | ImportacionLog.timestamp |
| **ZKP para datos legacy** | Zero-Knowledge Proofs | ArchivoImportacion.zkpProof |

### 15.4. Controles de Seguridad Específicos

| Control | Implementación | Amenazas Mitigadas |
|---------|----------------|-------------------|
| **Mass assignment prevention** | DTOs estrictos + @JsonIgnore | Inyección de campos no permitidos |
| **BOLA prevention** | RLS + tenant validation | Acceso a importaciones de otro tenant |
| **Optimistic locking** | Campo `version` | Race conditions |
| **Append-only enforcement** | Triggers en BD | Modificación de audit trail |
| **Justificación obligatoria** | Validación de longitud | Decisiones sin justificación |
| **KYC para DMS** | HITO integration | DMS no identificados |
| **Circuit breakers** | Resilience4j | Cascading failures |
| **Rate limiting** | API Gateway | DoS attacks |
| **Input validation** | JSON Schema + custom | XSS, SQL injection |
| **Audit trail** | KIZUSHI WORM | Repudiación |
| **Legacy data protection** | AES-256-GCM + ZKP | Fuga de datos legacy |
| **Consent tracking** | Granular + versioning | Uso sin consentimiento |
| **Ethics oversight** | Auditoría periódica | Decisiones no éticas |

---

## 16. Consideraciones Regulatorias y Éticas

### 16.1. Cumplimiento de Estándares Internacionales

| Estándar | Requisito | Implementación en Código |
|----------|-----------|--------------------------|
| **ISO 11784/11785** | Formato de microchip (15 dígitos + checksum Luhn) | `ArchivoImportacion.validar()` |
| **UELN Standard** | Formato de UELN (15 caracteres) | `ArchivoImportacion.validar()` |
| **SENASA Res. 211/2019** | Notificación oficial de importaciones | `SENASAClient.notifyImportacion()` |
| **Stud Book Standards** | Notificación oficial de importaciones | `StudBookClient.notifyImportacion()` |
| **W3C DID Core** | Identidad descentralizada | `DIDDefinitivo` VO |
| **RFC 3126** | Long-Term Validation | `FirmaHibrida` con LTV Archive |
| **RFC 3161** | Timestamp | `FirmaHibrida.timestamp` |
| **GDPR Art. 25** | Special categories of data (legacy) | `ArchivoImportacion` con cifrado + consentimiento |
| **GDPR Art. 30** | Privacy by design | ZKP para datos legacy, Publication Firewall |
| **Ley 14.346** | Trazabilidad histórica | `Importacion` entity |
| **Ley 25.326** | Protección de datos | Consentimiento + cifrado |
| **ISO 27001 A.12** | Audit trail inmutable | `ImportacionLog` con triggers |
| **SOC 2 Type II** | Controles de seguridad | Optimistic locking, append-only |

### 16.2. Consideraciones Éticas Específicas

| Principio Ético | Implementación | Clase |
|-----------------|----------------|-------|
| **Privacy (Legacy Data)** | Cifrado AES-256-GCM + ZKP | `ArchivoImportacion` con `EncryptionService` |
| **Consent** | Consentimiento explícito para importación | `ConsentValidator` |
| **Transparency** | Reporte con información completa | `ImportacionReporte` |
| **Accountability** | Audit trail inmutable | `ImportacionLog` con firmas PQC |
| **Data Minimization** | Solo datos necesarios | Todos los VOs |
| **Purpose Limitation** | Solo para migración de datos | Todos los componentes |

### 16.3. Compliance Checklist

| Requisito | Clase | Verificación |
|-----------|-------|--------------|
| **ISO 11784/11785: Formato de microchip** | ArchivoImportacion | Unit test |
| **UELN Standard: Formato de UELN** | ArchivoImportacion | Unit test |
| **SENASA Res. 211/2019: Notificación** | SENASAClient | Integration test |
| **Stud Book Standards: Notificación** | StudBookClient | Integration test |
| **Trazabilidad completa** | ImportacionLog | Compliance audit |
| **GDPR Art. 25: Legacy protegido** | ArchivoImportacion con cifrado | Privacy audit |
| **GDPR Art. 30: Privacy by design** | EncryptionService + ZKPGenerator | Privacy audit |
| **GDPR Art. 30: ROPA** | ImportacionLog, SealingManager | Compliance audit |
| **GDPR Art. 32: Seguridad** | FirmaHibrida, PersistenceManager | Security audit |
| **Ley 14.346: Trazabilidad histórica** | Importacion | Legal audit |
| **RFC 3126: Long-Term Validation** | SealingManager | Crypto audit |
| **RFC 3161: Timestamp** | SealingManager | Crypto audit |
| **ISO 27001: Gestión de seguridad** | Todos | Internal audit |
| **SOC 2 Type II: Controles de seguridad** | Todos | External audit |

---

## 17. Consideraciones de Performance

### 17.1. Performance por Componente

| Componente | p50 | p95 | p99 | SLA |
|------------|-----|-----|-----|-----|
| **ImportacionCoordinator** | 1500ms | 2500ms | 3500ms | < 3500ms |
| **FileValidator** | 50ms | 90ms | 100ms | < 100ms |
| **LegacyDataParser** | 250ms/MB | 450ms/MB | 500ms/MB | < 500ms/MB |
| **MappingConfigurator** | 50ms | 90ms | 100ms | < 100ms |
| **DataTransformer** | 150ms/1000 | 270ms/1000 | 300ms/1000 | < 300ms/1000 |
| **DataValidator** | 100ms/1000 | 180ms/1000 | 200ms/1000 | < 200ms/1000 |
| **DuplicateDetector** | 50ms/registro | 90ms/registro | 100ms/registro | < 100ms/registro |
| **IDAssigner** | 25ms/registro | 45ms/registro | 50ms/registro | < 50ms/registro |
| **BatchProcessor** | 500ms/lote | 900ms/lote | 1000ms/lote | < 1000ms/lote |
| **ProgressTracker** | 25ms | 45ms | 50ms | < 50ms |
| **RollbackManager** | 2500ms | 4500ms | 5000ms | < 5000ms |
| **ReportGenerator** | 500ms | 900ms | 1000ms | < 1000ms |
| **FallbackManager** | 50ms | 90ms | 100ms | < 100ms |
| **NotificationService** | 1000ms | 1800ms | 2000ms | < 2000ms |
| **AuditTrailManager** | 100ms | 180ms | 200ms | < 200ms |
| **PersistenceManager** | 60ms/lote | 75ms/lote | 80ms/lote | < 80ms/lote |
| **EventPublisher** | 10ms | 18ms | 20ms | < 20ms |
| **SealingManager** | 300ms | 450ms | 500ms | < 500ms |
| **CheckpointManager** | 50ms | 90ms | 100ms | < 100ms |
| **ScriptValidator** | 250ms | 450ms | 500ms | < 500ms |
| **ResolutionAssistant** | 500ms | 900ms | 1000ms | < 1000ms |
| **ErrorManager** | 50ms | 90ms | 100ms | < 100ms |
| **StatisticsCalculator** | 250ms | 450ms | 500ms | < 500ms |
| **LegacyDataParser** | 250ms/MB | 450ms/MB | 500ms/MB | < 500ms/MB |
| **JobSchedulerService** | 50ms | 90ms | 100ms | < 100ms |
| **UMA03Integration** | 250ms | 450ms | 500ms | < 500ms |
| **UMA04Integration** | 250ms | 450ms | 500ms | < 500ms |
| **UMA05Integration** | 500ms | 900ms | 1000ms | < 1000ms |

### 17.2. Optimizaciones de Performance

| Optimización | Componente Afectado | Impacto |
|--------------|---------------------|---------|
| **Cache de autenticación** | AuthenticationValidator | -80% latencia |
| **Cache de mapeos** | MappingConfigurator | -50% latencia |
| **Cache de validaciones** | DataValidator | -50% latencia |
| **Cache de scripts** | ScriptValidator | -50% latencia |
| **Batch processing** | BatchProcessor | -60% latencia |
| **Parallel batch processing** | BatchProcessor | -80% latencia |
| **Emisión asíncrona** | EventPublisher | No bloquea |
| **Sellado asíncrono** | SealingManager | No bloquea |
| **Notificaciones asíncronas** | NotificationService | No bloquea |
| **Circuit breakers** | UMA05Integration, UMA04Integration, SENASANotifier | Previene cascading failures |
| **Fallback a asignación local** | FallbackManager | No bloquea |
| **Fallback a detección local** | FallbackManager | No bloquea |
| **Fallback a notificación diferida** | FallbackManager | No bloquea |
| **Checkpointing** | CheckpointManager | Recovery rápido |
| **Distributed workers** | BatchProcessor | -80% tiempo total |
| **ZKP caching** | ScriptValidator | -50% proof generation time |
| **Legacy data compression** | LegacyDataParser | -30% storage |
| **Certificate content caching** | ReportGenerator | -80% generation time |
| **LTV Archive pre-creation** | SealingManager | -30% sealing time |
| **S3 WORM upload optimization** | SealingManager | -40% storage time |

### 17.3. Bottlenecks Identificados

| Bottleneck | Causa | Mitigación | Owner |
|------------|-------|------------|-------|
| **Parseo de archivos grandes** | I/O intensivo | Streaming + chunking | Data Architect |
| **Detección de duplicados** | ML inference intensivo | GPU + caching | ML Engineer |
| **Asignación de IDs** | Contención en secuencias | Distributed locks | Architect |
| **Sellado PQC** | ML-DSA-65 es lento | Parallel operations | Crypto Lead |
| **Notificaciones múltiples** | Múltiples destinos | Batch notifications | Integration Lead |
| **Transformación custom** | Scripts complejos | Sandbox optimization | Data Architect |
| **Generación de reportes** | Agregaciones complejas | Pre-computation | Data Architect |

---

## 18. Trazabilidad

### 18.1. Trazabilidad hacia Atrás

| Clase | Origen |
|-------|--------|
| **Importacion** | `04_Initial_Domain_Model.md` Sección 6 (extendido) |
| **ImportacionBatch** | `04_Initial_Domain_Model.md` Sección 7.1 |
| **ImportacionRegistro** | `04_Initial_Domain_Model.md` Sección 7.2 |
| **ImportacionError** | `04_Initial_Domain_Model.md` Sección 7.3 |
| **ImportacionLog** | `04_Initial_Domain_Model.md` Sección 7.4 |
| **ImportacionReporte** | `04_Initial_Domain_Model.md` Sección 7.5 |
| **MapeoCampos** | `04_Initial_Domain_Model.md` Sección 7.6 |
| **TransformacionCustom** | `04_Initial_Domain_Model.md` Sección 7.7 |
| **EquinoImportado** | `04_Initial_Domain_Model.md` Sección 7.8 |
| **ArchivoImportacion** | `04_Initial_Domain_Model.md` Sección 8.1 |
| **FormatoArchivo** | `04_Initial_Domain_Model.md` Sección 8.2 |
| **ProgresoImportacion** | `04_Initial_Domain_Model.md` Sección 8.3 |
| **EstadisticasImportacion** | `04_Initial_Domain_Model.md` Sección 8.4 |
| **ConfiguracionImportacion** | `04_Initial_Domain_Model.md` Sección 8.5 |
| **ResultadoValidacion** | `04_Initial_Domain_Model.md` Sección 8.6 |
| **RegistroLegacy** | `04_Initial_Domain_Model.md` Sección 8.7 |
| **RegistroTransformado** | `04_Initial_Domain_Model.md` Sección 8.8 |
| **DuplicadoDetectado** | `04_Initial_Domain_Model.md` Sección 8.9 |
| **ResolucionDuplicado** | `04_Initial_Domain_Model.md` Sección 8.10 |
| **JobImportacion** | `04_Initial_Domain_Model.md` Sección 8.11 |
| **CheckpointImportacion** | `04_Initial_Domain_Model.md` Sección 8.12 |
| **ImportacionCoordinator** | `06_Robustness_Diagram.md` C-001 |
| **FileValidator** | `06_Robustness_Diagram.md` C-004 |
| **MappingConfigurator** | `06_Robustness_Diagram.md` C-005 |
| **DataTransformer** | `06_Robustness_Diagram.md` C-006 |
| **DataValidator** | `06_Robustness_Diagram.md` C-007 |
| **DuplicateDetector** | `06_Robustness_Diagram.md` C-008 |
| **IDAssigner** | `06_Robustness_Diagram.md` C-009 |
| **BatchProcessor** | `06_Robustness_Diagram.md` C-010 |
| **ProgressTracker** | `06_Robustness_Diagram.md` C-011 |
| **RollbackManager** | `06_Robustness_Diagram.md` C-012 |
| **ReportGenerator** | `06_Robustness_Diagram.md` C-013 |
| **FallbackManager** | `06_Robustness_Diagram.md` C-014 |
| **NotificationService** | `06_Robustness_Diagram.md` C-015 |
| **AuditTrailManager** | `06_Robustness_Diagram.md` C-016 |
| **PersistenceManager** | `06_Robustness_Diagram.md` C-017 |
| **EventPublisher** | `06_Robustness_Diagram.md` C-018 |
| **SealingManager** | `06_Robustness_Diagram.md` C-019 |
| **CheckpointManager** | `06_Robustness_Diagram.md` C-020 |
| **ScriptValidator** | `06_Robustness_Diagram.md` C-021 |
| **ResolutionAssistant** | `06_Robustness_Diagram.md` C-022 |
| **ErrorManager** | `06_Robustness_Diagram.md` C-023 |
| **StatisticsCalculator** | `06_Robustness_Diagram.md` C-024 |
| **LegacyDataParser** | `06_Robustness_Diagram.md` C-025 |
| **JobSchedulerService** | `06_Robustness_Diagram.md` C-026 |
| **UMA03Integration** | `06_Robustness_Diagram.md` C-027 |
| **UMA04Integration** | `06_Robustness_Diagram.md` C-028 |
| **UMA05Integration** | `06_Robustness_Diagram.md` C-029 |

### 18.2. Trazabilidad hacia Adelante

| Clase | Destino |
|-------|---------|
| **Importacion** | `10_UC_Specific_Data_Model.md` (tabla `uma.importaciones`) |
| **ImportacionBatch** | `10_UC_Specific_Data_Model.md` (tabla `uma.importacion_batches`) |
| **ImportacionRegistro** | `10_UC_Specific_Data_Model.md` (tabla `uma.importacion_registros`) |
| **ImportacionError** | `10_UC_Specific_Data_Model.md` (tabla `uma.importacion_errores`) |
| **ImportacionLog** | `10_UC_Specific_Data_Model.md` (tabla `uma.importacion_logs`) |
| **ImportacionReporte** | `10_UC_Specific_Data_Model.md` (tabla `uma.importacion_reportes`) |
| **MapeoCampos** | `10_UC_Specific_Data_Model.md` (tabla `uma.mapeo_campos`) |
| **TransformacionCustom** | `10_UC_Specific_Data_Model.md` (tabla `uma.transformaciones_custom`) |
| **EquinoImportado** | `10_UC_Specific_Data_Model.md` (tabla `uma.equinos_importados`) |
| **ArchivoImportacion** | `06_API_Contract_OpenAPI.md` (endpoints) |
| **FormatoArchivo** | `06_API_Contract_OpenAPI.md` (endpoints) |
| **ProgresoImportacion** | `08_Final_Class_Design.md` (implementación) |
| **EstadisticasImportacion** | `08_Final_Class_Design.md` (implementación) |
| **ConfiguracionImportacion** | `08_Final_Class_Design.md` (implementación) |
| **ResultadoValidacion** | `08_Final_Class_Design.md` (implementación) |
| **RegistroLegacy** | `09_Cryptographic_Standards.md` (cifrado) |
| **RegistroTransformado** | `08_Final_Class_Design.md` (implementación) |
| **DuplicadoDetectado** | `10_Privacy_Retention_LegalHold.md` (privacidad) |
| **ResolucionDuplicado** | `08_Final_Class_Design.md` (implementación) |
| **JobImportacion** | `08_Final_Class_Design.md` (implementación) |
| **CheckpointImportacion** | `08_Final_Class_Design.md` (implementación) |
| **AuditEntry** | `09_Cryptographic_Standards.md` (PQC + LTV) |
| **FirmaHibrida** | `09_Cryptographic_Standards.md` (PQC) |
| **ImportacionCoordinator** | `13_Test_Strategy_and_Acceptance.md` (tests de integración) |
| **ImportacionController** | `06_API_Contract_OpenAPI.md` (endpoints CRUD) |
| **ImportacionIniciada** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **ImportacionCompletada** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **ImportacionFallida** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **ImportacionPausada** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **ImportacionReanudada** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **ImportacionCancelada** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **ImportacionRollback** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **DuplicadoDetectadoEvent** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **IdentificadorAsignado** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **ProgresoActualizado** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **LoteProcesado** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **ErrorDetectado** | `07_Domain_Events_Contract.md` (evento CloudEvents) |

### 18.3. Matriz de Trazabilidad de Clases

| Clase | RFs | RNFs | Reglas | APIs | Eventos | Tests |
|-------|-----|------|--------|------|---------|-------|
| **Importacion** | RF-001 a RF-091 | RNF-001 a RNF-065 | BR-UMA-154 a BR-UMA-225 | POST/GET /v1/importaciones/* | Todos | UMA-07-T-* |
| **ImportacionBatch** | RF-039 a RF-046 | RNF-001, RNF-014 | BR-UMA-192 a BR-UMA-199 | — | LoteProcesado | UMA-07-T-I-01 |
| **ImportacionRegistro** | RF-009 a RF-031 | RNF-005, RNF-008, RNF-010 | BR-UMA-162 a BR-UMA-184 | POST /v1/importaciones/{id}/registros | DuplicadoDetectadoEvent, IdentificadorAsignado | UMA-07-T-I-02 |
| **ImportacionError** | RF-015, RF-016, RF-052 a RF-055 | RNF-001, RNF-062 | BR-UMA-167 a BR-UMA-169, BR-UMA-205 a BR-UMA-208 | GET /v1/importaciones/{id}/errores | ErrorDetectado | UMA-07-T-I-03 |
| **ImportacionLog** | RF-052 a RF-055, RF-067 a RF-072 | RNF-041, RNF-062 | BR-UMA-205 a BR-UMA-213, BR-UMA-220 a BR-UMA-225 | GET /v1/importaciones/{id}/logs | — | UMA-07-T-I-04 |
| **ImportacionReporte** | RF-056 a RF-060 | RNF-001, RNF-062, RNF-063 | BR-UMA-209 a BR-UMA-213 | GET /v1/importaciones/{id}/reporte | ImportacionCompletada | UMA-07-T-I-05 |
| **MapeoCampos** | RF-018, RF-019 | RNF-031 | BR-UMA-171, BR-UMA-172 | POST/GET/PATCH /v1/importaciones/mapeo | — | UMA-07-T-U-01 |
| **TransformacionCustom** | RF-020 | RNF-031, RNF-036 | BR-UMA-173 | POST/GET/PATCH /v1/importaciones/transformaciones | — | UMA-07-T-U-02 |
| **EquinoImportado** | RF-032 a RF-038, RF-061 a RF-066 | RNF-008, RNF-010 | BR-UMA-185 a BR-UMA-191, BR-UMA-214 a BR-UMA-219 | POST /v1/importaciones/{id}/equinos | IdentificadorAsignado | UMA-07-T-I-06 |
| **ArchivoImportacion** | RF-001 a RF-008 | RNF-031, RNF-036 | BR-UMA-154 a BR-UMA-161 | POST /v1/importaciones/archivo | — | UMA-07-T-U-03 |
| **FormatoArchivo** | RF-001 a RF-005 | RNF-031 | BR-UMA-154 a BR-UMA-158 | POST /v1/importaciones/archivo | — | UMA-07-T-U-04 |
| **ProgresoImportacion** | RF-042, RF-043 | RNF-001 | BR-UMA-195, BR-UMA-196 | GET /v1/importaciones/{id}/progreso | ProgresoActualizado | UMA-07-T-I-07 |
| **EstadisticasImportacion** | RF-057 a RF-059 | RNF-001 | BR-UMA-210 a BR-UMA-212 | GET /v1/importaciones/{id}/estadisticas | — | UMA-07-T-I-08 |
| **ConfiguracionImportacion** | RF-041 | RNF-031 | BR-UMA-194 | POST/GET/PATCH /v1/importaciones/configuracion | — | UMA-07-T-U-05 |
| **ResultadoValidacion** | RF-010 a RF-013 | RNF-031 | BR-UMA-163 a BR-UMA-166 | POST /v1/importaciones/{id}/validar | — | UMA-07-T-U-06 |
| **RegistroLegacy** | RF-009 | RNF-036 | BR-UMA-162 | POST /v1/importaciones/archivo | — | UMA-07-T-U-07 |
| **RegistroTransformado** | RF-017 | RNF-005 | BR-UMA-170 | POST /v1/importaciones/{id}/transformar | — | UMA-07-T-U-08 |
| **DuplicadoDetectado** | RF-025 a RF-031 | RNF-008, RNF-010 | BR-UMA-178 a BR-UMA-184 | POST /v1/importaciones/{id}/duplicados | DuplicadoDetectadoEvent | UMA-07-T-I-09 |
| **ResolucionDuplicado** | RF-030 | RNF-008 | BR-UMA-183 | POST /v1/importaciones/{id}/duplicados/resolver | — | UMA-07-T-I-10 |
| **JobImportacion** | RF-039 | RNF-001, RNF-019 | BR-UMA-192 | POST /v1/importaciones/{id}/jobs | — | UMA-07-T-I-11 |
| **CheckpointImportacion** | RF-047 a RF-051 | RNF-014 | BR-UMA-200 a BR-UMA-204 | POST /v1/importaciones/{id}/checkpoints | — | UMA-07-T-I-12 |
| **AuditEntry** | RF-067 a RF-072 | RNF-041, RNF-062 | BR-UMA-220 a BR-UMA-225 | GET /v1/importaciones/{id}/audit-trail | — | UMA-07-T-I-13 |
| **FirmaHibrida** | RF-075 | RNF-062, RNF-063 | BR-UMA-135 | POST /v1/importaciones/{id}/sell | EventSealed | UMA-07-T-I-14 |
| **ImportacionCoordinator** | RF-001 a RF-091 | RNF-001 a RNF-065 | BR-UMA-154 a BR-UMA-225 | POST/GET /v1/importaciones/* | Todos | UMA-07-T-I-01 |
| **FileValidator** | RF-006, RF-007, RF-008 | RNF-031 | BR-UMA-159 a BR-UMA-161 | POST /v1/importaciones/archivo | — | UMA-07-T-U-03 |
| **MappingConfigurator** | RF-018, RF-019, RF-005 | RNF-031 | BR-UMA-171, BR-UMA-172, BR-UMA-159 | POST/GET/PATCH /v1/importaciones/mapeo | — | UMA-07-T-U-04 |
| **DataTransformer** | RF-017, RF-020 | RNF-005 | BR-UMA-170, BR-UMA-173 | POST /v1/importaciones/iniciar | — | UMA-07-T-I-02 |
| **DataValidator** | RF-011 a RF-013 | RNF-031 | BR-UMA-164 a BR-UMA-166 | POST /v1/importaciones/iniciar | — | UMA-07-T-U-05 |
| **DuplicateDetector** | RF-025 a RF-031 | RNF-008, RNF-018 | BR-UMA-178 a BR-UMA-184 | UMA-05 | DuplicadoDetectadoEvent | UMA-07-T-I-09 |
| **IDAssigner** | RF-032 a RF-038 | RNF-010, RNF-017 | BR-UMA-185 a BR-UMA-191 | UMA-04 | IdentificadorAsignado | UMA-07-T-I-06 |
| **BatchProcessor** | RF-039 a RF-046 | RNF-001, RNF-014 | BR-UMA-192 a BR-UMA-199 | — | LoteProcesado, ProgresoActualizado | UMA-07-T-I-01 |
| **ProgressTracker** | RF-042, RF-043 | RNF-001 | BR-UMA-195, BR-UMA-196 | GET /v1/importaciones/{id}/progreso | ProgresoActualizado | UMA-07-T-I-07 |
| **RollbackManager** | RF-047 a RF-051 | RNF-014 | BR-UMA-200 a BR-UMA-204 | POST /v1/importaciones/{id}/rollback | ImportacionRollback | UMA-07-T-I-09 |
| **ReportGenerator** | RF-056 a RF-060 | RNF-001, RNF-062, RNF-063 | BR-UMA-209 a BR-UMA-213 | GET /v1/importaciones/{id}/reporte | ImportacionCompletada | UMA-07-T-I-05 |
| **FallbackManager** | RF-038, RF-043 | RNF-017, RNF-018, RNF-019 | BR-UMA-191, BR-UMA-143 | — | — | UMA-07-T-I-11 |
| **NotificationService** | RF-039 a RF-042 | RNF-019 | BR-UMA-139 a BR-UMA-142 | SENASA API, Stud Book API | — | UMA-07-T-I-10 |
| **AuditTrailManager** | RF-052 a RF-055, RF-067 a RF-072 | RNF-041, RNF-062 | BR-UMA-205 a BR-UMA-213, BR-UMA-220 a BR-UMA-225 | GET /v1/importaciones/{id}/audit-trail | — | UMA-07-T-I-04 |
| **PersistenceManager** | RF-047 | RNF-008, RNF-014 | — | — | — | UMA-07-T-I-13 |
| **EventPublisher** | RF-073 a RF-083 | RNF-051 | — | Kafka | Todos | UMA-07-T-I-12 |
| **SealingManager** | RF-075 | RNF-062, RNF-063 | BR-UMA-135 | KIZUSHI | EventSealed | UMA-07-T-I-14 |
| **CheckpointManager** | RF-047 a RF-051 | RNF-014 | BR-UMA-200 a BR-UMA-204 | — | — | UMA-07-T-I-12 |
| **ScriptValidator** | RF-020 | RNF-036 | BR-UMA-173 | — | — | UMA-07-T-U-02 |
| **ResolutionAssistant** | RF-030 | RNF-008 | BR-UMA-183 | — | — | UMA-07-T-I-10 |
| **ErrorManager** | RF-015, RF-016 | RNF-019 | BR-UMA-167 a BR-UMA-169 | — | ErrorDetectado | UMA-07-T-I-03 |
| **StatisticsCalculator** | RF-057, RF-058, RF-059 | RNF-001 | BR-UMA-210 a BR-UMA-212 | — | — | UMA-07-T-I-08 |
| **LegacyDataParser** | RF-009 | RNF-001 | BR-UMA-162 | POST /v1/importaciones/archivo | — | UMA-07-T-U-01 |
| **JobSchedulerService** | RF-039 | RNF-001, RNF-019 | BR-UMA-192 | — | — | UMA-07-T-I-11 |
| **UMA03Integration** | RF-061, RF-062 | RNF-008 | BR-UMA-214, BR-UMA-215 | UMA-03 | — | UMA-07-T-I-04 |
| **UMA04Integration** | RF-063, RF-064 | RNF-010 | BR-UMA-216, BR-UMA-217 | UMA-04 | IdentificadorAsignado | UMA-07-T-I-03 |
| **UMA05Integration** | RF-065, RF-066 | RNF-008 | BR-UMA-218, BR-UMA-219 | UMA-05 | DuplicadoDetectadoEvent | UMA-07-T-I-02 |

---

## 19. ADRs del Diseño

### 19.1. ADR-CD-UC07-001: Importacion como Aggregate Root con Procesamiento Asíncrono

- **Estado**: ✅ Accepted
- **Contexto:** UC07 requiere procesamiento asíncrono de miles/millones de registros con dashboard de progreso en tiempo real.
- **Decisión**: Modelar Importacion como aggregate root con procesamiento asíncrono vía jobs en cola.
- **Consecuencias**:
  - ✅ Soporte para grandes volúmenes
  - ✅ No bloquea al usuario
  - ✅ Progreso visible
  - ⚠️ Mayor complejidad de implementación
  - ⚠️ Requiere manejo de estados (iniciado, en progreso, completado, fallido)
  - ⚠️ Necesita mecanismo de cancelación

### 19.2. ADR-CD-UC07-002: ImportacionBatch como Entity para Procesamiento por Lotes

- **Estado**: ✅ Accepted
- **Contexto:** Procesar miles/millones de registros de una vez puede causar problemas de memoria y performance.
- **Decisión**: Modelar ImportacionBatch como entity para dividir la importación en lotes manejables.
- **Consecuencias**:
  - ✅ Control de uso de memoria
  - ✅ Mejor performance
  - ✅ Progreso incremental
  - ⚠️ Mayor complejidad de implementación
  - ⚠️ Requiere manejo de lotes fallidos
  - ⚠️ Necesita checkpointing para recovery

### 19.3. ADR-CD-UC07-003: ImportacionRegistro como Entity para Registro Individual

- **Estado**: ✅ Accepted
- **Contexto:** Cada registro importado requiere trazabilidad individual con estado, datos legacy, datos transformados, validación, duplicados y resolución.
- **Decisión**: Modelar ImportacionRegistro como entity con todos los atributos necesarios para trazabilidad completa.
- **Consecuencias**:
  - ✅ Trazabilidad individual de cada registro
  - ✅ Estados claros de procesamiento
  - ✅ Manejo de duplicados y resolución
  - ⚠️ Mayor storage requerido
  - ⚠️ Queries más complejas
  - ⚠️ Necesita índices optimizados

### 19.4. ADR-CD-UC07-004: ImportacionError como Entity Separada

- **Estado**: ✅ Accepted
- **Contexto:** Los errores de importación pueden estar asociados a registros, lotes o la importación completa, y requieren trazabilidad individual.
- **Decisión**: Modelar ImportacionError como entity separada con tipo, prioridad, mensaje y detalles.
- **Consecuencias**:
  - ✅ Separación clara de errores
  - ✅ Fácil consulta y análisis
  - ✅ Audit trail específico
  - ⚠️ Mayor storage requerido
  - ⚠️ Queries más complejas
  - ⚠️ Necesita índices optimizados

### 19.5. ADR-CD-UC07-005: ImportacionLog como Entity Append-Only

- **Estado**: ✅ Accepted
- **Contexto:** Todas las operaciones de importación deben ser auditables e inmutables para compliance regulatorio y ético.
- **Decisión**: Modelar ImportacionLog como entity append-only con firma PQC + LTV en KIZUSHI WORM.
- **Consecuencias**:
  - ✅ Audit trail inmutable
  - ✅ Validez legal 20+ años
  - ✅ Compliance con ISO 27001, SOC 2
  - ⚠️ Storage adicional
  - ⚠️ Complejidad de PQC
  - ⚠️ Costo de WORM storage

### 19.6. ADR-CD-UC07-006: ImportacionReporte como Entity con Validez Legal

- **Estado**: ✅ Accepted
- **Contexto:** Los reportes estadísticos de importación deben tener validez legal para trámites oficiales.
- **Decisión**: Modelar ImportacionReporte como entity con firma PQC + LTV, almacenado en KIZUSHI WORM con validez de 20+ años.
- **Consecuencias**:
  - ✅ Validez legal del reporte
  - ✅ Inmutabilidad del reporte
  - ✅ Validez a largo plazo (20+ años)
  - ⚠️ Complejidad de PQC + LTV
  - ⚠️ Costo de storage WORM
  - ⚠️ Requiere TSA confiable

### 19.7. ADR-CD-UC07-007: MapeoCampos como Entity Reutilizable

- **Estado**: ✅ Accepted
- **Contexto:** Los mapeos de campos pueden reutilizarse entre múltiples importaciones del mismo formato.
- **Decisión**: Modelar MapeoCampos como entity reutilizable con versionado.
- **Consecuencias**:
  - ✅ Reutilización de mapeos
  - ✅ Reducción de trabajo manual
  - ✅ Versionado de mapeos
  - ⚠️ Requiere gestión de versiones
  - ⚠️ Posible conflicto entre versiones
  - ⚠️ Necesita documentación clara

### 19.8. ADR-CD-UC07-008: TransformacionCustom como Entity con Sandbox

- **Estado**: ✅ Accepted
- **Contexto:** Algunos datos legacy requieren transformación custom que no puede expresarse con mapeo simple.
- **Decisión**: Modelar TransformacionCustom como entity con script ejecutado en sandbox seguro.
- **Consecuencias**:
  - ✅ Flexibilidad para casos complejos
  - ✅ Reutilización de scripts
  - ✅ Automatización de transformaciones
  - ⚠️ Requiere sandbox seguro
  - ⚠️ Riesgo de seguridad en scripts
  - ⚠️ Necesita validación de scripts

### 19.9. ADR-CD-UC07-009: EquinoImportado como Entity con Regularización Posterior

- **Estado**: ✅ Accepted
- **Contexto:** Los equinos importados pueden requerir regularización posterior (UMA-03) para completar su información.
- **Decisión**: Modelar EquinoImportado como entity con flag de regularización pendiente.
- **Consecuencias**:
  - ✅ Trazabilidad de equinos importados
  - ✅ Regularización posterior facilitada
  - ✅ Integración con UMA-03
  - ⚠️ Requiere proceso de regularización
  - ⚠️ Posible inconsistencia temporal
  - ⚠️ Necesita monitoreo de regularización

### 19.10. ADR-CD-UC07-010: ArchivoImportacion como VO Cifrado

- **Estado**: ✅ Accepted
- **Contexto:** Los archivos legacy pueden contener información sensible que requiere protección especial.
- **Decisión**: Modelar ArchivoImportacion como VO con cifrado AES-256-GCM y checksum SHA-512 para integridad.
- **Consecuencias**:
  - ✅ Protección de datos sensibles
  - ✅ Integridad verificada
  - ✅ Cumplimiento de GDPR Art. 25
  - ⚠️ Overhead de cifrado
  - ⚠️ Requiere key management
  - ⚠️ Necesita validación de checksum

---

## 20. Riesgos Específicos

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-CD-UC07-001** | Datos legacy en formatos no documentados | 4 | 4 | 16 | Data profiling + ingeniería inversa + parsers custom | Data Architect |
| **RISK-CD-UC07-002** | Datos legacy inconsistentes | 4 | 3 | 12 | Validación exhaustiva + resolución asistida | QA Lead |
| **RISK-CD-UC07-003** | Volumen de datos mayor al esperado | 3 | 4 | 12 | Capacity planning + auto-scaling + batch processing | SRE Lead |
| **RISK-CD-UC07-004** | SENASA API no disponible | 3 | 4 | 12 | Circuit breaker + notificación diferida | Integration Lead |
| **RISK-CD-UC07-005** | Stud books APIs no disponibles | 3 | 4 | 12 | Circuit breaker + notificación diferida | Integration Lead |
| **RISK-CD-UC07-006** | KIZUSHI no disponible | 2 | 5 | 10 | Buffer + retry + DLQ | SRE Lead |
| **RISK-CD-UC07-007** | UMA-05 no detecta todos los duplicados | 2 | 5 | 10 | Testing exhaustivo + fallback local | QA Lead |
| **RISK-CD-UC07-008** | UMA-04 no asigna IDs correctamente | 2 | 4 | 8 | Testing exhaustivo + fallback local | QA Lead |
| **RISK-CD-UC07-009** | Rollback falla y deja sistema inconsistente | 1 | 5 | 5 | Testing exhaustivo de rollback + monitoring | DBA Lead |
| **RISK-CD-UC07-010** | Datos legacy se filtran | 1 | 5 | 5 | Cifrado + access control + audit | Security Lead |
| **RISK-CD-UC07-011** | Mapeo de campos incorrecto | 3 | 3 | 9 | Validación de mapeo + preview + dry-run | QA Lead |
| **RISK-CD-UC07-012** | Scripts custom de transformación maliciosos | 2 | 4 | 8 | Sandbox seguro + validación de scripts | Security Lead |
| **RISK-CD-UC07-013** | Timeout de procesamiento asíncrono | 3 | 3 | 9 | Monitoring + alertas + reintento automático | SRE Lead |
| **RISK-CD-UC07-014** | Pérdida de progreso en importación | 2 | 4 | 8 | Checkpointing + recovery + audit trail | SRE Lead |
| **RISK-CD-UC07-015** | Consentimiento de propietarios no válido | 2 | 4 | 8 | Consent tracking + versioning | Legal Counsel |

---

## 21. Evolución hacia Implementación

### 21.1. Roadmap de Implementación

| Fase | Duración | Entregable | Criterio de Éxito |
|------|----------|------------|-------------------|
| **Fase 1: Domain Layer** | 2 semanas | Entities, VOs, Events, Repository ports | 100% unit tests passing |
| **Fase 2: Application Layer** | 3 semanas | Services, DTOs, Validators, Managers | Integration tests passing |
| **Fase 3: Infrastructure Layer** | 2 semanas | Repository impl, Publishers, Clients, Circuit breakers | E2E tests passing |
| **Fase 4: Interface Layer** | 1 semana | Controllers, DTOs | API contract tests passing |
| **Fase 5: Integration & Testing** | 2 semanas | Full integration, load tests, regulatory tests, ethics tests | Performance targets met |
| **TOTAL** | **10 semanas** | UC07 listo para producción | All quality gates passed |

### 21.2. Checklist de Implementación

- [ ] Domain Layer implementado con 100% coverage
- [ ] Application Layer implementado con tests de integración
- [ ] Infrastructure Layer implementado con tests de contrato
- [ ] Interface Layer implementado con tests E2E
- [ ] CRUD+Genealogía+Cert+DNA operations validadas (iniciar, pausar, reanudar, cancelar, rollback)
- [ ] Validación regulatoria validada (ISO 11784/11785, UELN, SENASA, Ley 14.346)
- [ ] Fallback graceful validado (3 fallbacks: asignación local, detección local, notificación diferida)
- [ ] Resolución manual validada (duplicados, inconsistencias)
- [ ] Merge atómico validado
- [ ] Verificación DNA validada (opcional con GDPR Art. 25)
- [ ] Emisión de certificado validada (PQC + LTV)
- [ ] Circuit breakers validados
- [ ] Audit trail append-only validado
- [ ] Optimistic locking validado
- [ ] Performance targets cumplidos (p95 < 3500ms)
- [ ] Security audit pasado (0 critical/high vulnerabilities)
- [ ] Privacy audit pasado (DPIA completado)
- [ ] Regulatory audit pasado (ISO 11784/11785, UELN, SENASA, Ley 14.346)
- [ ] Ethics audit pasado (GDPR Art. 25)
- [ ] Accessibility audit pasado (WCAG 2.1 AA)
- [ ] Documentation actualizada (OpenAPI, ADRs)
- [ ] Code review aprobado por 2+ reviewers
- [ ] UAT con 5 santuarios beta completado

### 21.3. Métricas de Calidad de Código

| Métrica | Target | Herramienta |
|---------|--------|-------------|
| **Code coverage** | > 90% domain, > 85% total | Istanbul |
| **Mutation score** | > 80% | Stryker |
| **Cyclomatic complexity** | < 10 por método | SonarQube |
| **Cognitive complexity** | < 15 por método | SonarQube |
| **Code duplication** | < 3% | SonarQube |
| **Technical debt ratio** | < 5% | SonarQube |
| **Type safety** | 100% strict mode | TypeScript compiler |
| **Linting** | 0 errors, < 5 warnings | ESLint |
| **Formatting** | 100% consistent | Prettier |

---

## 22. Referencias Cruzadas

### 22.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-07) | Requisitos implementados |
| `02_Use_Case_Diagram.md` (UMA-07) | Actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-07) | Flujos implementados |
| `04_Initial_Domain_Model.md` (UMA-07) | Modelo inicial evolucionado |
| `05_State_Machine_Diagram.md` (UMA-07) | Estados implementados |
| `06_Robustness_Diagram.md` (UMA-07) | Componentes BCE refinados |
| `07_Sequence_Diagram.md` (UMA-07) | Mensajes implementados como métodos |
| `09_Modern_Artifacts.md` (UMA-07) | C4, event storming |
| `10_UC_Specific_Data_Model.md` (UMA-07) | Modelo de datos específico |
| `13_Test_Strategy_and_Acceptance.md` (UMA-07) | Tests de clases |
| `14_Traceability_Matrix.md` (UMA-07) | Trazabilidad completa |

### 22.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `05_Data_Dictionary.md` | Diccionario de datos global |
| `09_Cryptographic_Standards.md` | Encriptación de datos |
| `10_Privacy_Retention_LegalHold.md` (EPIC) | Políticas de retención |
| `11_Privacy_Framework.md` | Privacidad y consentimiento |
| `Observability_Strategy.md` | Monitoreo y alertas |
| `Compliance_Framework.md` | Marco regulatorio |

### 22.3. Estándares Externos

| Estándar | Organización | URL | Aplicación |
|----------|--------------|-----|------------|
| **DDD** | Eric Evans | https://domainlanguage.com/ | Patrones de dominio |
| **Hexagonal Architecture** | Alistair Cockburn | https://alistair.cockburn.us/ | Ports & adapters |
| **SOLID** | Robert C. Martin | https://en.wikipedia.org/wiki/SOLID | Principios de diseño |
| **GRASP** | Craig Larman | https://en.wikipedia.org/wiki/GRASP_(object-oriented_design) | Patrones de responsabilidad |
| **GoF Patterns** | Gang of Four | https://en.wikipedia.org/wiki/Design_Patterns | Patrones de diseño |
| **TypeScript** | Microsoft | https://www.typescriptlang.org/ | Lenguaje de implementación |
| **Node.js** | OpenJS Foundation | https://nodejs.org/ | Runtime |
| **PostgreSQL** | PostgreSQL | https://www.postgresql.org/ | Base de datos |
| **Kafka** | Apache | https://kafka.apache.org/ | Event streaming |
| **gRPC** | Google | https://grpc.io/ | RPC framework |
| **ISO 11784/11785** | ISO | https://www.iso.org/standard/16416.html | Microchips de animales |
| **UELN** | WAHO | https://www.waho.org/ | Número de vida universal |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Identificación equina |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **GDPR Art. 25** | UE | https://gdpr.eu/article-25 | Special categories of data (legacy) |
| **GDPR** | UE | https://gdpr.eu/ | Protección de datos |
| **ISO 27001** | ISO | https://www.iso.org/standard/27001 | Gestión de seguridad |
| **SOC 2 Type II** | AICPA | https://www.aicpa.org/ | Controles de seguridad |

### 22.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **IDE** | VS Code, WebStorm | Desarrollo |
| **Linter** | ESLint, Prettier | Code quality |
| **Testing** | Jest, Supertest, Playwright | Unit, integration, E2E |
| **Coverage** | Istanbul, Stryker | Coverage, mutation testing |
| **Static Analysis** | SonarQube, TypeScript compiler | Code quality |
| **DI Container** | InversifyJS, TSyringe | Dependency injection |
| **ORM** | Prisma, TypeORM | Database access |
| **Validation** | Zod, class-validator | Input validation |
| **Documentation** | TypeDoc, Swagger | API docs |
| **Version Control** | Git, GitHub | Code management |
| **Circuit Breaker** | Cockatiel, Opossum | Resilience |
| **Event Streaming** | KafkaJS | Event publishing |
| **Job Scheduler** | Bull, Agenda | Periodic tasks |

---

## 23. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-26 | Gastón Ruiz | Creación inicial del Final Class Design con ~100 clases organizadas en 4 capas, diagrama UML completo, código TypeScript de ejemplo, 20+ patrones de diseño aplicados, 10 ADRs, 15 riesgos, roadmap de implementación y referencias cruzadas completas |

---

## 24. Anexos

- **Anexo A:** Diagrama de Clases UML en PlantUML (source code)
- **Anexo B:** Código TypeScript completo de Domain Layer
- **Anexo C:** Código TypeScript completo de Application Layer
- **Anexo D:** Código TypeScript completo de Infrastructure Layer
- **Anexo E:** Código TypeScript completo de Interface Layer
- **Anexo F:** Tests unitarios de ejemplo
- **Anexo G:** Tests de integración de ejemplo
- **Anexo H:** Configuration files (tsconfig.json, .eslintrc, .prettierrc)
- **Anexo I:** DDD Reference (Eric Evans)
- **Anexo J:** Hexagonal Architecture (Alistair Cockburn)
- **Anexo K:** SOLID Principles (Robert C. Martin)
- **Anexo L:** GRASP Patterns (Craig Larman)
- **Anexo M:** GoF Design Patterns
- **Anexo N:** TypeScript Documentation
- **Anexo O:** Node.js Best Practices
- **Anexo P:** PostgreSQL Documentation
- **Anexo Q:** Kafka Documentation
- **Anexo R:** ISO 11784/11785 - Microchips de Animales
- **Anexo S:** UELN Standard (WAHO)
- **Anexo T:** SENASA Resolución 211/2019 - Identificación Equina
- **Anexo U:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo V:** GDPR Art. 25 - Special Categories of Data
- **Anexo W:** GDPR - Protección de Datos
- **Anexo X:** ISO 27001 - Gestión de Seguridad
- **Anexo Y:** SOC 2 Type II - Controles de Seguridad
- **Anexo Z:** Lista de Formatos Legacy Soportados
- **Anexo AA:** Templates de Mapeo de Campos Predefinidos
- **Anexo AB:** Ejemplos de Transformación Custom
- **Anexo AC:** Procedimiento de Resolución Asistida de Duplicados
- **Anexo AD:** Procedimiento de Rollback Transaccional
- **Anexo AE:** Procedimiento de Recuperación ante Fallos
- **Anexo AF:** Procedimiento de Notificación Diferida
- **Anexo AG:** Procedimiento de Dry-Run
- **Anexo AH:** Procedimiento de Importación Incremental
- **Anexo AI:** Procedimiento de Validación de Datos Legacy
- **Anexo AJ:** Procedimiento de Auditoría de Importación

---

<div align="center">
<i>馬 — "Caballo" — El diseño final de clases como blueprint de implementación de la migración legacy en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-07 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🏗️ Este documento contiene el diseño final de clases del UC UMA-07. Acceso obligatorio para Domain Architects, Tech Leads, Data Architects, Legal Counsel, Compliance Officers, DPOs y Senior Developers.</i>
</div>